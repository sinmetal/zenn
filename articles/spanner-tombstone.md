---
title: "Spannerで削除したRowを読んでSKIPすることで遅くなっていく"
emoji: "🦁"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Spanner","gcp"]
published: true
---

[Google Developer Experts Advent Calendar 2026](https://adventar.org/calendars/13174) 11日目です。
今年は12月にしては妙に暖かく雨が降り続いてますね。

## 概要

この記事ではSpannerで削除したRowを読み込んでしまって徐々にQueryが遅くなっていくという問題の解説や対処した方法について記します。
自分はDBにあまり詳しくないのですが、tombstoneとかdead tupleみたいな感じで呼ばれている問題のようです。
対処方法も色々あるのかもしれないですが、自分が思い付いたものを書いています。

## Queryが徐々に遅くなっていく

遅くなっていくQueryは以下のようなもの。
PENDING StatusのRowを古い順に取得するというものです。

```sql
SELECT TaskId, CreatedAt
FROM Tasks@{FORCE_INDEX=TasksByStatusCreatedAt}
WHERE Status = 'PENDING'
ORDER BY CreatedAt
LIMIT 100
```

実行計画は以下。
特段遅くなりそうな箇所はありません。

```
+----+-----------------------------------------------------------------------------------------------------------------------+
| ID | Query_Execution_Plan                                                                                                  |
+----+-----------------------------------------------------------------------------------------------------------------------+
|  0 | Global Limit (execution_method: Row)                                                                                  |
| *1 | +- Distributed Union (distribution_table: TasksByStatusCreatedAt, execution_method: Row, split_ranges_aligned: false) |
|  2 |    +- Serialize Result (execution_method: Row)                                                                        |
|  3 |       +- Local Limit (execution_method: Row)                                                                          |
|  4 |          +- Local Distributed Union (execution_method: Row)                                                           |
|  5 |             +- Filter Scan (execution_method: Row, seekable_key_size: 0)                                              |
| *6 |                +- Index Scan (Index: TasksByStatusCreatedAt, execution_method: Row, scan_method: Row)                 |
+----+-----------------------------------------------------------------------------------------------------------------------+
Predicates(identified by ID):
 1: Split Range: ($Status = 'PENDING')
 6: Seek Condition: ($Status = 'PENDING')
```

DDLはこんな感じ

```sql
CREATE TABLE Tasks (
  TaskId STRING(36) NOT NULL,
  Status STRING(16) NOT NULL,
  CreatedAt TIMESTAMP NOT NULL OPTIONS (allow_commit_timestamp=true),
  UpdatedAt TIMESTAMP NOT NULL OPTIONS (allow_commit_timestamp=true),
) PRIMARY KEY (TaskId);

CREATE INDEX TasksByStatusCreatedAt ON Tasks (Status, CreatedAt);
```

あまり遅くなりそうな感じはしないQueryですが、このQueryは徐々に遅くなっていきます。
なぜ、遅くなるのか？それは削除されたRowを読み飛ばす必要があるからです。
TasksのデータはStatusが `PENDING` から移り変わっていきます。
Spannerはデータを更新、削除した場合、追記するので、元のRowはmarkだけ付けられて物理的にはしばらく残っています。
概ね一週間に1回程度compactionの処理が走って、その時にお片付けがされます。

そのため、このQueryは徐々に遅くなっていき、compactionが走ると速くなって、また、ちょっとずつ遅くなっていくというのを繰り返します。
あんまりデータがなくて、LatencyやCPU利用率が許容範囲であれば気にしなくても良いかもしれませんが、許容範囲を超えてる場合は対処が必要です。

実際、どのぐらい読み飛ばしてるかは `EXPLAIN ANALYZE` をすると分かります。
`PENDING` のデータを1000000件INSERTし、 `DONE` にUPDATEしてから、Queryをすると以下のような結果になります。
`rows scanned: 100 rows` ですが、 `deleted rows scanned: 1000000 rows` になっています。
この `deleted rows scanned` というのが読み飛ばしたrowの数です。

```
+----+-----------------------------------------------------------------------------------------------------------------------+---------------+------------+---------------+
| ID | Query_Execution_Plan                                                                                                  | Rows_Returned | Executions | Total_Latency |
+----+-----------------------------------------------------------------------------------------------------------------------+---------------+------------+---------------+
|  0 | Global Limit (execution_method: Row)                                                                                  | 100           | 1          | 264.99 msecs  |
| *1 | +- Distributed Union (distribution_table: TasksByStatusCreatedAt, execution_method: Row, split_ranges_aligned: false) | 100           | 1          | 264.97 msecs  |
|  2 |    +- Serialize Result (execution_method: Row)                                                                        | 100           | 1          | 264.95 msecs  |
|  3 |       +- Local Limit (execution_method: Row)                                                                          | 100           | 1          | 264.89 msecs  |
|  4 |          +- Local Distributed Union (execution_method: Row)                                                           | 100           | 1          | 264.89 msecs  |
|  5 |             +- Filter Scan (execution_method: Row, seekable_key_size: 0)                                              |               |            |               |
| *6 |                +- Index Scan (Index: TasksByStatusCreatedAt, execution_method: Row, scan_method: Row)                 | 100           | 1          | 264.87 msecs  |
+----+-----------------------------------------------------------------------------------------------------------------------+---------------+------------+---------------+
Predicates(identified by ID):
 1: Split Range: ($Status = 'PENDING')
 6: Seek Condition: ($Status = 'PENDING')

100 rows in set (271.03 msecs)
cpu time:             270.5 msecs
rows scanned:         100 rows
deleted rows scanned: 1000000 rows
```

特に `version_retention_period` を伸ばしている場合、Latency悪化が起こりやすいです。
`version_retention_period` は [PITR](https://docs.cloud.google.com/spanner/docs/pitr) や [Exact staleness](https://docs.cloud.google.com/spanner/docs/timestamp-bounds) である時点でのデータを読み込むのに使います。
defaultは1hなので、直近1hまでしか遡れませんが、7dayまで伸ばせます。
PITRで遡れるのが1hというのは心許ないので、PITRのことを考えると伸ばすでしょう。
そうなると、compactionが走っても、その期間内のdeleted rowは掃除されないので、溜まりやすくなります。

## どう対処するか

正直、これが最適解！！！みたいなのは思い浮かびませんでした。
Status毎にTable変えるとかしても、別に変わらんしなーと言うことで、シンプルにScanの始点を指定するようにしました。
これですごいきれいにいくとdeleted rows scannedが0になります。

```sql
SELECT TaskId, CreatedAt
FROM Tasks@{FORCE_INDEX=TasksByStatusCreatedAt}
WHERE Status = 'PENDING'
  AND CreatedAt >= @cursor
ORDER BY CreatedAt
LIMIT 100
```

```
+----+-----------------------------------------------------------------------------------------------------------------------+---------------+------------+---------------+
| ID | Query_Execution_Plan                                                                                                  | Rows_Returned | Executions | Total_Latency |
+----+-----------------------------------------------------------------------------------------------------------------------+---------------+------------+---------------+
|  0 | Global Limit (execution_method: Row)                                                                                  | 100           | 1          | 0.27 msecs    |
| *1 | +- Distributed Union (distribution_table: TasksByStatusCreatedAt, execution_method: Row, split_ranges_aligned: false) | 100           | 1          | 0.26 msecs    |
|  2 |    +- Serialize Result (execution_method: Row)                                                                        | 100           | 1          | 0.21 msecs    |
|  3 |       +- Local Limit (execution_method: Row)                                                                          | 100           | 1          | 0.17 msecs    |
|  4 |          +- Local Distributed Union (execution_method: Row)                                                           | 100           | 1          | 0.16 msecs    |
|  5 |             +- Filter Scan (execution_method: Row, seekable_key_size: 2)                                              | 100           | 1          | 0.15 msecs    |
| *6 |                +- Index Scan (Index: TasksByStatusCreatedAt, execution_method: Row, scan_method: Row)                 | 100           | 1          | 0.13 msecs    |
+----+-----------------------------------------------------------------------------------------------------------------------+---------------+------------+---------------+
Predicates(identified by ID):
 1: Split Range: (($Status = 'PENDING') AND ($CreatedAt >= timestamp (2026-12-08 04:23:32.250684-08:00)))
 6: Seek Condition: ($Status = 'PENDING') AND ($CreatedAt >= timestamp (2026-12-08 04:23:32.250684-08:00))

100 rows in set (6.57 msecs)
cpu time:             6.53 msecs
rows scanned:         100 rows
deleted rows scanned: 0 rows
```

後は始点をどのぐらい調整するかです。
Spannerのcommit_timestampを使っていれば、 `DONE` にしたものより古い時刻で `PENDING` がcommitされることは無い気がしますが、このQueryをどのぐらいの頻度で実行したいのか？によっても実装が変わってきそうです。

commit_timestampを使っていなくて少し遅れてTaskがINSERTされるようなユースケースだともう少し何か考える必要がありそうですね。
CreatedAtは単調増加する値なので、INSERTやUPDATEが多いとHotspotの問題も出てきます。

パフォーマンスチューニングはユースケースに対する最適化でトレードオフがあるので、どうするのかはそれぞれ考えないといけないので大変ですが、パズルみたいで楽しいところもあります。