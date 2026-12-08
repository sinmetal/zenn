---
title: "Spanner Tiered Storage利用時に気を付けること"
emoji: "🦁"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Spanner","gcp"]
published: true
---

[Google Developer Experts Advent Calendar 2026](https://adventar.org/calendars/13174) 8日目です。
今年は12月にしては妙に暖かく雨が降り続いてますね。

## Tiered Storageとは？

SpannerにはデータをHDDに移す [Tiered Storage](https://docs.cloud.google.com/spanner/docs/tiered-storage) があります。
読み書きしなくなった古いデータをHDDに移して、ストレージコストを安くするために使います。
HDDに移っても劇的に遅くなるわけではないので、たまに読み出されることがあるが多少遅くても構わないぐらいのデータであればHDDに移しても困ることは少ないです。
しかし、意図せずHDDにあるデータを読み込んでしまい遅くなってしまうケースがあるので、注意ポイントをまとめておきます。

ポイントは以下の3つです。

* Base TableはPK以外のColumnだけHDDに移そう！
* UNIQUE INDEXはHDDに移すな！
* Residual ConditionやTable Full Scanに気を付けろ！

それでは詳しく見ていきましょう。

## 古いデータを意図せず読んでしまうケース

### Table全体をHDDに移した結果、INSERTが遅くなる

HDDに移るのは古いデータなので、INSERTが遅くなることは無さそうですが、実際にはあります。
これはINSERTをする時にPrimary Keyが重複していないか存在チェックを行うためです。
[Key behavior details](https://docs.cloud.google.com/spanner/docs/tiered-storage?hl=en#behavior-details) の `Write operations and uniqueness checks on cold data` を読むと、以下の操作が遅くなる可能性があると書いてあります。

* `INSERT`
* `INSERT OR IGNORE`
* `ON CONFLICT DO NOTHING`
* `ON CONFLICT DO UPDATE`
* `ON CONFLICT DO UPDATE`
* `UNIQUE INDEX` (UNIQUEであるか存在チェックする必要があるから)

#### PK以外のColumnだけHDDに移そう！

Table全体をHDDに移すとPrimary Keyの存在チェックでHDDを読んでしまうため、Table自体はSSDのまま（デフォルトの `default` Locality Group、または明示的なSSD専用のLocality Group）にしておき、PK以外のColumnにだけTiered Storage用のLocality Groupを設定します。
例えば、以下のような感じです。

```sql
-- 100日後にSSDからHDDへ移行するLocality Group
CREATE LOCALITY GROUP hdd_after_100d
OPTIONS (
  storage = 'ssd',
  ssd_to_hdd_spill_timespan = '100d'
);

-- PK以外のColumnにのみLocality Groupを指定
CREATE TABLE Samples (
  SampleID STRING(36) NOT NULL,
  Title STRING(MAX) NOT NULL OPTIONS (locality_group = 'hdd_after_100d'),
  Body STRING(MAX) OPTIONS (locality_group = 'hdd_after_100d'),
  CreatedAt TIMESTAMP NOT NULL OPTIONS (
    allow_commit_timestamp = true,
    locality_group = 'hdd_after_100d'
  ),
) PRIMARY KEY (SampleID);
```

#### INDEXはUNIQUE INDEX以外のものだけHDDに移そう！

INDEXはColumn単位とかないので、まるごといくしかないです。
UNIQUE INDEXはHDDにするとINSERTが遅くなるので、使い所は限られます。
通常のINDEXをHDDにするサンプルは以下です。

```sql
-- INDEX作成時にLocality Groupを指定
CREATE INDEX SamplesByCreatedAt
ON Samples (CreatedAt DESC)
OPTIONS (locality_group = 'hdd_after_100d');
```

### Residual ConditionやTable Full Scanで古いデータまで読んでしまう

Residual ConditionやTable Full Scanがあると読む範囲を予想するのが難しくなるので、 [Query Statistics](https://docs.cloud.google.com/spanner/docs/introspection/query-statistics) を確認して対象のTableやINDEXを利用しているQueryでResidual ConditionやTable Full Scanの有無をチェックしておくと良いです。

