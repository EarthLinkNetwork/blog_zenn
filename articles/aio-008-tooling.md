---
title: "pgvector の近似検索のテストで 3 行中 1 行しか返らない時は、結果・index の使用・recall の 3 つに分けて書く"
emoji: "📝"
type: "tech"
topics: ["PostgreSQL", "pgvector", "Testcontainers", "Vector Search", "Testing"]
published: false
---

<!-- このファイルは gen-publish.mjs が生成した発行用スケルトン。翻訳(海外媒体)は Claude が en.md 経由で行う。 -->
<!-- gen-publish:src-sha256=0c4af157c9b620a0fc93ac82c96a0bb219695b7233dddb9f506028c5b9d9d337 -->

上原正吉（EarthLink Network Co., Ltd. 代表）

<!-- TODO(Claude): この zenn 版は媒体トーン定義（/docs/platform-tone）に合わせてトーン・長さを調整する。方向性: 技術・実装重視。設計判断と数字を厚く。開発者向け。 以下は基となる本文。調整後にこのコメントを消す。 -->

# pgvector の近似検索のテストで 3 行中 1 行しか返らない時は、結果・index の使用・recall の 3 つに分けて書く

![pgvector の近似検索のテストで 3 行中 1 行しか返らない時は、結果・index の使用・recall の 3 つに分けて書く](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/aio-008/hero-ogp.png)

pgvector の近似検索（IVFFlat）を使う機能に、3 行の fixture でテストを書いたとします。3 行入れて、距離が近い順に 10 件を求めます。返ってくるのは 1 行だけで、テストは落ちます。`ivfflat.probes` を 100 にすると 3 行返り、テストは通ります。

では、このテストで近似検索を確かめたことになるのか。`probes = 100` の時、Postgres は Seq Scan で全部の行を読み、距離で並べ替えています。このテストが確かめているのは、並べ替えの結果です。

問題は、このテストが本番の検索を一度も動かさないことです。本番は `probes` が既定の 1 のまま、index を使って検索します。`probes = 1` の検索は近い行を取りこぼすことがあり、その割合はデータで決まります（手元の 20,000 行で、recall@10 は乱数のデータで 0.13〜0.17、まとまりのあるデータで 0.73〜0.83）。`probes = 100` で通したテストは、この取りこぼしを見逃します。テストは結果（厳密検索）・`EXPLAIN` での index の使用・recall の 3 つに分けて書き、本番の `probes` は recall を測って決めます。

この記事では、testcontainers で起動した Postgres でこの動きを再現し、テストの出力と `EXPLAIN` を並べて、理由とテストの書き方を書きます。

## 結論

- 3 行中 1 行しか返らない理由は、index を作った時にテーブルが空だったことです。空のテーブルに `lists = 100` の index を作ると、list の中心は乱数で決まり、3 行は別々の list に入りやすくなります。既定の `probes = 1` は 1 個の list だけを調べるので、手元の再現では 1 行だけが返りました。
- `probes = 100` にすると 3 行返りますが、クエリプランは Seq Scan と Sort に変わります。このテストは本番の検索（`probes = 1` で index を使う）を動かさず、近い行の取りこぼしを見逃します。
- テストを結果（厳密検索）・`EXPLAIN` での index の使用・recall の 3 つに分け、testcontainers で起動した `pgvector/pgvector` の image で書きます。
- 本番の `probes` は、recall のテストで測った値から決めます。

## テストの Postgres は container で動かす

再現の前に、テストを動かす Postgres を決めます。pg-mem は、Node.js のプロセスの中で Postgres の SQL を真似るライブラリです。container も port も要りません。普通のテーブルへの insert や select のテストなら、速く回せます。

pgvector は、Postgres に C で足すエクステンションです。pg-mem 3.0.14 に 3 つの SQL を別々に渡すと、結果は次のとおりでした。

| 渡した SQL | pg-mem の結果 |
|---|---|
| `CREATE EXTENSION vector` | `Extension does not exist: vector` |
| `CREATE TABLE t (v vector(3))` | `type "vector(3)" does not exist` |
| `SELECT '[1,0,0]'::vector <=> '[0,1,0]'::vector` | `Your query failed to parse.` |

`vector` という名前だけを pg-mem に登録して先へ進む方法もあります。それをすると、距離の計算、index、planner、次元数の検査を、自分で書いた別のものに置き換えることになります。テストで確かめるものと、本番で動くものが違ってしまいます。

そこで、pgvector 入りの Postgres をテストの間だけ起動します。

## testcontainers で pgvector 入りの Postgres を起動する

testcontainers は、Docker の container の起動、接続先の取得、停止をテストのコードから扱うライブラリです。Node.js では `@testcontainers/postgresql` を使います。次のコードは、手元で `node --test` で動かしたものです（`@testcontainers/postgresql` 11.14.0、`pg` 8.23.1、Node.js 24）。

```js
import { test, before, after } from 'node:test';
import { PostgreSqlContainer } from '@testcontainers/postgresql';
import pg from 'pg';

let container, client;

before(async () => {
  container = await new PostgreSqlContainer('pgvector/pgvector:pg16').start();
  client = new pg.Client({ connectionString: container.getConnectionUri() });
  await client.connect();
  await client.query('CREATE EXTENSION vector');
  // 本番と同じ migration を流す
  await client.query(`CREATE TABLE docs (
    id serial PRIMARY KEY,
    site text NOT NULL,
    embedding vector(3) NOT NULL)`);
  await client.query(`CREATE INDEX docs_vec ON docs
    USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100)`);
  // テストの fixture は 3 行
  await client.query(`INSERT INTO docs (site, embedding) VALUES
    ('a', '[1,0,0]'), ('b', '[0,1,0]'), ('a', '[0,0,1]')`);
});

after(async () => {
  await client?.end();
  await container?.stop();
});
```

`pgvector/pgvector:pg16` は pgvector の公式の image で、Postgres 16 に pgvector が入っています。image を取得済みの手元では、container の起動から最初の query まで約 3 秒でした。

大事なのは、本番の migration をそのまま流すことです。テーブルや index の定義は本番と同じものを使います。この例の `CREATE INDEX` も、本番の migration にある定義と同じだとします。テーブルを作った直後に index を作るので、index ができる時点のテーブルは空です。

## 3 行入れても 1 行しか返らない理由

IVFFlat は ANN（近い vector を速く探す近似の検索）の index です。vector を list というグループに分けておき、検索の時は query に近い list だけを調べます。何個の list を調べるかを決めるのが `ivfflat.probes` で、既定は 1 です。

index を作る時、pgvector はテーブルにあるデータから各 list の中心を決めます。空のテーブルで作ると、使えるデータが無いので、pgvector は中心を乱数で決めます（pgvector 0.8.7 のソースの `ivfkmeans.c` で、サンプルが 0 件の時は `RandomCenters` を呼びます）。そこへ 3 行入れると、3 行はそれぞれどれかの list に入ります。`probes = 1` では、query に近い 1 個の list しか調べません。中心は乱数なので、ほかの行が同じ list に入るかどうか（返る行の数）は、ソースの上では index を作るたびに変わりえます。

query を `[1,0,0]` にして、距離が近い順に 10 件を求めます。

```sql
SET ivfflat.probes = 1;
SELECT id FROM docs ORDER BY embedding <=> '[1,0,0]' LIMIT 10;
-- 返った行: 1 行（query と同じ [1,0,0] の行）

EXPLAIN (COSTS OFF) SELECT id FROM docs ORDER BY embedding <=> '[1,0,0]' LIMIT 10;
-- Limit
--   ->  Index Scan using docs_vec on docs
--         Order By: (embedding <=> '[1,0,0]'::vector)
```

3 行あるのに、1 行しか返りません。テストの期待が「3 行が距離順に並ぶ」なら、ここで落ちます。クエリプランは `Index Scan using docs_vec` で、index は使われています。index が調べた 1 個の list に、1 行しか入っていなかったということです。

[pgvector の README](https://github.com/pgvector/pgvector/blob/master/README.md#ivfflat) は、IVFFlat で recall を出すための 3 つの条件を挙げています。

- テーブルにデータが入ってから index を作る。
- 行数に合った list の数にする（100 万行までは `rows / 1000` から始める）。
- recall に合った probes を選ぶ（`sqrt(lists)` から始める）。

同じ README の troubleshooting にも、IVFFlat の index を足した後に返る行が減るのは、list の数に対してデータが少なすぎる時に index を作ったからだろう、と書かれています。100 個の list に 3 行は、この条件から大きく外れています。

本番でも同じことが起きます。行の少ないうちは、この 3 行の例と同じく、返る行が `LIMIT` に足りないことがあります。行が増えても、`probes = 1` は 1 個の list しか調べないので、近い行を取りこぼすことがあります。どれだけ取りこぼすかはデータで決まるので、後の recall の節のように自分のデータで測ります。

## probes を 100 にすると、Postgres は全部の行を並べ替える

テストを通すために、`before` の中で `SET ivfflat.probes = 100` にしたとします。list の数と同じなので、全部の list を調べることになります。

```sql
SET ivfflat.probes = 100;
SELECT id FROM docs ORDER BY embedding <=> '[1,0,0]' LIMIT 10;
-- 返った行: 3 行

EXPLAIN (COSTS OFF) SELECT id FROM docs ORDER BY embedding <=> '[1,0,0]' LIMIT 10;
-- Limit
--   ->  Sort
--         Sort Key: ((embedding <=> '[1,0,0]'::vector))
--         ->  Seq Scan on docs
```

3 行返り、テストは通ります。ところが、クエリプランから `docs_vec` が消えています。テーブルを全部読んで、距離で並べ替えています。

これは README に書かれた動きです。README の probes の説明には、probes を list の数と同じにすると厳密検索（exact search）になり、その時は planner が index を使わない、と書かれています。全部の list を調べるなら、index を通す意味が無いからです。

![probes 1、probes 100、先頭に CASE がある並び順で、返る行の数とクエリプランがどう変わるか](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/aio-008/probe-plan-comparison.png)

つまり、このテストが確かめたのは「Postgres が距離の順に正しく並べること」です。「IVFFlat の index で近い行が取れること」を確かめるには、別のテストが要ります。テストの名前に ivfflat と書いてあっても、このテストで動いているのは Seq Scan と Sort です。前の節の本番の取りこぼしは、このテストでは見えなくなります。

pgvector 0.8.0 からは、index を使ったまま返る行の不足を補う設定もあります。`ivfflat.iterative_scan = relaxed_order` にすると、足りない分だけ次の list を調べに行きます。同じ 3 行で `probes = 1` のまま試すと、3 行が返り、クエリプランは `Index Scan using docs_vec` のままでした。ただし relaxed_order は、名前のとおり距離の順が少し崩れることを許す設定です。結果の順を厳密に確かめるテストには、次の節の厳密検索を使います。

## アプリの並び順を足す時は、SQL を内側と外側に分ける

アプリの検索では、距離の前に別の並び順を置くことがよくあります。例えば「対象のサイトの資料を先に、その中で距離が近い順」です。この SQL も、`probes` に関係なく全部の行を並べ替えます。

```sql
SET ivfflat.probes = 1;
EXPLAIN (COSTS OFF)
SELECT id FROM docs
ORDER BY (CASE WHEN site = 'a' THEN 0 ELSE 1 END), embedding <=> '[1,0,0]'
LIMIT 10;
-- Limit
--   ->  Sort
--         Sort Key: (CASE WHEN (site = 'a'::text) THEN 0 ELSE 1 END), ((embedding <=> '[1,0,0]'::vector))
--         ->  Seq Scan on docs
```

`probes = 1` のままでも 3 行返り、Postgres は Seq Scan で全部の行を読みます。IVFFlat の index が出せるのは「距離が近い順」の並びだけです。先頭に CASE があるとその並びをそのまま使えないので、planner はテーブルを全部読んで並べ替えます。

この並び順は、アプリに要るものです。ただ、この SQL の速さは全部の行を読んで並べ替える速さです。行が増えた時の速さは、本番に近い行数のデータで測って確かめます。

近似検索を使いながらアプリの並び順も保つなら、SQL を内側と外側に分けます。内側で距離の順に候補を多めに取り（ここで index を使う）、外側でアプリの順に並べ替えます。

```sql
SET ivfflat.probes = 10;
EXPLAIN (COSTS OFF)
SELECT id FROM (
  SELECT id, site, embedding <=> (SELECT embedding FROM qs WHERE id = 1) AS d
  FROM big
  ORDER BY embedding <=> (SELECT embedding FROM qs WHERE id = 1)
  LIMIT 200
) c
ORDER BY (CASE WHEN site = 'a' THEN 0 ELSE 1 END), d
LIMIT 10;
-- Limit
--   ->  Sort
--         Sort Key: (CASE WHEN (c.site = 'a'::text) THEN 0 ELSE 1 END), c.d
--         ->  Subquery Scan on c
--               ->  Limit
--                     InitPlan 1 (returns $0)
--                       ->  Index Scan using qs_pkey on qs
--                             Index Cond: (id = 1)
--                     ->  Index Scan using big_vec on big
--                           Order By: (embedding <=> $0)
```

手元で試しました。`big` は 32 次元の乱数の行を 20,000 件入れ、1 割を site 'a' にしたテーブル（下の index のテストの `big` に `site text` の列を足したもの）、`qs` は query に使う乱数の vector を 100 個入れたテーブルです。行を入れてから `lists = 100` の index を作り、`probes = 10` で、内側の候補の数を変えて、index を使わない、先頭に CASE を置いた元の SQL の上位 10 件と比べました。内側は `Index Scan using big_vec` のままで、recall@10 は候補 20 件で 0.20、200 件で 0.45、1,000 件でも 0.45 でした。候補の数が少ないと、対象のサイトの資料を落とします。候補を増やしても 0.45 から上がらないのは、`probes = 10` で調べる list に入っている行しか候補にならないからです。候補の数と probes を一緒に決め、速さだけでなく、最後に残る行の recall も測ります。

## テストを結果・index・recall の 3 つに分ける

ここまでの結果から、テストを目的ごとに 3 つに分けます。同じ「本番と同じ Postgres でのテスト」でも、確かめられる範囲は違います。

![pg-mem、probes を 100 にしたテスト、行を入れてから index を作るテストで、確かめられる範囲の違い](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/aio-008/test-scope-matrix.png)

### 結果を確かめるテスト（厳密検索）

3 行の fixture のテストは、これに当たります。距離の順、次元数、制約、更新、削除を、毎回同じ結果で確かめます。`probes` を list の数と同じにするか、`SET LOCAL enable_indexscan = off` で厳密検索にします。テストの名前には「厳密検索」と書き、何を確かめたテストかを名前で分かるようにします。

### index を使うかを EXPLAIN で確かめるテスト

行を先に入れてから index を作り、`ANALYZE` した後に `EXPLAIN` で index の名前を確かめます。probes は list の数より小さくします。`client` は、上の testcontainers の節の `before` で作ったものを使います。

```js
import assert from 'node:assert/strict';

test('index を使う（EXPLAIN）', async () => {
  await client.query(`CREATE TABLE big (id serial PRIMARY KEY, embedding vector(32) NOT NULL)`);
  // WHERE g > 0 は外の g を参照させて、行ごとに別の乱数にするための条件（消すと全部の行が同じ vector になりうる）
  await client.query(`INSERT INTO big (embedding)
    SELECT (SELECT array_agg(random())::real[] FROM generate_series(1, 32) WHERE g > 0)::vector
    FROM generate_series(1, 20000) g`);
  // 行を入れてから index を作る
  await client.query(`CREATE INDEX big_vec ON big
    USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100)`);
  await client.query('ANALYZE big');
  await client.query('SET ivfflat.probes = 10');

  const plan = (await client.query(`EXPLAIN (COSTS OFF)
    SELECT id FROM big ORDER BY embedding <=> (SELECT embedding FROM big WHERE id = 1) LIMIT 10`))
    .rows.map((r) => r['QUERY PLAN']).join('\n');
  assert.match(plan, /Index Scan using big_vec/);
});
```

手元では、32 次元の行を 20,000 件入れてから `lists = 100` の index を作ると、`probes = 1` と `probes = 10` のどちらでも、クエリプランは `Index Scan using big_vec` になりました。最後の `assert.match` のように、`EXPLAIN` の出力にこの index の名前が含まれることを確かめます。

### recall を測るテスト

同じ query を、index を使う検索と使わない検索で実行し、上位 10 件のうち何件が一致するかを数えます。

```js
test('recall@10 を測る', async () => {
  const q = (id) => `SELECT id FROM big
    ORDER BY embedding <=> (SELECT embedding FROM big WHERE id = ${id}) LIMIT 10`;
  let hits = 0;
  for (let id = 1; id <= 100; id += 1) {
    await client.query('SET ivfflat.probes = 10');
    const approx = (await client.query(q(id))).rows.map((r) => r.id);
    await client.query('BEGIN');
    await client.query('SET LOCAL enable_indexscan = off'); // 厳密検索
    const exact = (await client.query(q(id))).rows.map((r) => r.id);
    await client.query('COMMIT');
    hits += exact.filter((x) => approx.includes(x)).length;
  }
  console.log('recall@10', hits / 1000);
});
```

一様な乱数の 20,000 行のまま index を 4 回作り直し、そのたびに 100 個の query の平均を測りました。`probes = 1` は 0.23〜0.26、`probes = 10` は 0.65〜0.68 でした。

この query はテーブルにある行の vector なので、どの query でも自分自身の行が上位 10 件に入り、recall@10 に 0.1 が上乗せされます。テーブルに無い乱数の vector 100 個を query にして同じように 4 回測ると、`probes = 1` は 0.13〜0.17、`probes = 10` は 0.58〜0.63 で、どちらも低く出ました。本番の値に近づけるなら、テーブルに無い query で測ります。この 0.13〜0.17 は一様な乱数のデータの値で、IVFFlat にとっては list の中心がうまく決まらない、いちばん厳しい場合です。50 個のまとまりの周りに置いた 20,000 行では、`probes = 1` の recall@10 は 0.73〜0.83 でした。多くの埋め込みベクトルのように近い vector がまとまっているデータでは、recall はもっと高く出ます。本番の probes は、自分のデータで recall を測って決めます。

![行を入れてから作った index は使われ、recall@10 は probes 1 で 0.23〜0.26、probes 10 で 0.65〜0.68](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/aio-008/recall-by-probes.png)

数字そのものより、ここから分かることが 2 つあります。probes で recall が大きく変わること。同じデータでも、index を作り直すと値が揺れること（index を作る時に、pgvector は中心を決めるための行をランダムに選びます。`ivfbuild.c` の reservoir sampling です）。許容する recall は 1 回の値ではなく幅で決め、pgvector を上げた時にも同じテストで比べます。

### Docker が無い CI の job は失敗にする

Docker が無い環境ではテスト全体を skip する、という書き方はよくあります。手元では便利です。でも CI の runner に Docker が無いと、テストは失敗せずに通ってしまいます。Postgres のテストが一度も動いていないのに、CI の結果は成功のままです。

CI の job では、Docker が無ければ失敗にします。環境変数で「この job は Docker が必須」と分ければ、手元の skip も残せます。skip は、container を起動する `before` と一緒に `describe` へ掛けます。`test` にだけ掛けると、外側の `before` は動いて container を起動しようとします。

```js
import { describe, test, before, after } from 'node:test';
import { execSync } from 'node:child_process';

const dockerAvailable = () => {
  try { execSync('docker info', { stdio: 'ignore', timeout: 5000 }); return true; }
  catch { return false; }
};

const required = process.env.PG_DOCKER_REQUIRED === '1';
const hasDocker = dockerAvailable(); // docker info は 1 度だけ実行する
if (required && !hasDocker) throw new Error('Docker が必要な job で Docker が使えません');
const skip = !required && !hasDocker; // 手元で Docker が無い時だけ skip する

describe('pgvector の検索', { skip }, () => {
  before(async () => { /* 上の container の起動と migration */ });
  after(async () => { /* client と container の停止 */ });
  test('距離の順に返る（厳密検索）', async () => { /* ... */ });
});
```

### image の pgvector のバージョンを固定する

`pgvector/pgvector:pg16` は、Postgres の major バージョンだけを決める tag です。pgvector のバージョンは tag の外で変わります。手元の再現では pgvector 0.8.7 で、同じ tag で以前に試した時は 0.8.6 でした。同じテストのコードでも、取得した時期によって別の pgvector で動きます。

`pgvector/pgvector:0.8.7-pg16` のように pgvector のバージョンを含む tag か、image の digest を指定します。pgvector を上げる時は、クエリプランと recall のテストの結果を見比べてから上げます。

## 用語

- **pgvector**: Postgres に vector の列、距離のオペレーター、近似検索の index を足すエクステンションです。
- **IVFFlat**: pgvector の近似検索の index の一つです。vector を list というグループに分け、query に近い list だけを調べます。
- **probes**: IVFFlat で、1 回の検索で調べる list の数です（`ivfflat.probes`・既定は 1）。list の数と同じにすると厳密検索になり、Postgres は Seq Scan で全部の行を読みます。
- **recall**: 近似検索が、厳密検索の上位の行をどれだけ取りこぼさずに返したかの割合です。
- **testcontainers**: Docker の container の起動と停止をテストのコードから扱うライブラリです。
- **クエリプラン**（PostgreSQL の日本語のドキュメントでは実行計画）: Postgres が SQL をどう実行するかの手順です。`EXPLAIN` を付けて SQL を実行すると見られます。

弊社では、SEO の改善の提案を作るサービス AIO Helper を提供しています。

## 筆者について

上原正吉（EarthLink Network Co., Ltd. 代表）
