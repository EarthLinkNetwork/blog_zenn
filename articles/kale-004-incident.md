---
title: "Google Cloudの利用料金が合わない。BigQueryの2ページ目を取り忘れていた"
emoji: "📝"
type: "tech"
topics: ["bigquery", "googlecloud", "gcp", "typescript"]
published: true
---

<!-- このファイルは gen-publish.mjs が生成した発行用スケルトン。翻訳(海外媒体)は Claude が en.md 経由で行う。 -->
<!-- gen-publish:src-sha256=08418d1afd231ba2d3c7116d2c786719f7effe2d3cc81dd10065ec1168c46071 -->

上原正吉（EarthLink Network Co., Ltd. 代表）

<!-- TODO(Claude): この zenn 版は媒体トーン定義（/docs/platform-tone）に合わせてトーン・長さを調整する。方向性: 技術・実装重視。設計判断と数字を厚く。開発者向け。 以下は基となる本文。調整後にこのコメントを消す。 -->

# Google Cloudの利用料金が合わない。BigQueryの2ページ目を取り忘れていた

![Google Cloudの利用料金が合わない。BigQueryの2ページ目を取り忘れていた](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/kale-004/hero-ogp.png)

Google Cloudの利用料金を集計します。Cloud Storageが1.11ドル、BigQueryが2.22ドル。合わせて3.33ドルです。

ところが、最初の応答だけを足すと1.11ドルになります。BigQueryから返ってきたのは「200 OK」です。残りの2.22ドルはどこへ行ったのでしょうか。

これは、私たちがテスト用に用意した2ページのデータです。2.22ドルは2ページ目にあります。最初に書いたプログラムは、1ページ目しか読んでいませんでした。

この処理は、Google Cloudの課金データをBigQueryから取得するために書きました。その日のうちにコードを点検して、結果の続きを取得するように直しました。

## 結論

- BigQueryの処理が終わるのを待ち、次のページを示すpageTokenがなくなるまで結果を取得してから集計します。
- `jobComplete: false` は処理中です。`jobs.getQueryResults` で完了を確かめます。完了後も `pageToken` があれば、続きがあります。
- 最後まで読めないときは、途中までの金額を合計として返さず、集計を止めます。

## REST を直接呼ぶと、待ちと続きの取得は自分で書く

この処理は、サービスアカウントの認証情報で署名した JWT でアクセストークンを取り、BigQuery の REST を直接呼ぶ形で書きました。問い合わせは `POST .../projects/<project>/queries`（`jobs.query`）で送り、結果の続きは `GET .../projects/<project>/queries/<jobId>`（`jobs.getQueryResults`）で取ります。

REST を直接呼ぶと、「問い合わせが終わるまで待つ」ことと「分かれた結果を全部取る」ことは、呼ぶ側の仕事になります。最初の実装はこの 2 つを書いていませんでした。`POST .../queries` の応答を受け取ると、その `rows` をそのまま 1 行ずつのコストの値に変えていました。

最初の応答で処理が終わり、行が全部収まった場合は、このままでも正しい金額が出ます。そこで私たちは、処理が終わっていない場合と、結果が2ページに分かれる場合をテストに加えました。

## jobs.query の応答は 3 つの形

`jobs.query` の正常な応答のうち、今回の処理で扱う3つの例を見ます。

1. **終わっていて、1 ページに収まった**: `jobComplete: true` で `pageToken` が無い。`rows` に全部の行が入っている
2. **まだ終わっていない**: `jobComplete: false`。`rows` はまだ無い。`jobReference`（`projectId`・`jobId`・`location`）を使って `jobs.getQueryResults` で結果を待つ
3. **終わっているが、続きがある**: `jobComplete: true` で `pageToken` がある。`rows` は最初のページだけ。`pageToken` を付けて `jobs.getQueryResults` で次のページを取る

![jobs.query の応答の 3 つの形と、それぞれ次に呼ぶもの](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/kale-004/three-states.png)

2 と 3 は続けて起きます。待った末に終わった応答にも `pageToken` が付いていることがあります。続きのページを取りに行った応答が `jobComplete: false` で返った場合にも備えて、そこでも待ち直せるようにしておきます。「待つ」と「続きを取る」を別々に 1 回ずつ書くのではなく、どの応答に対しても同じように確かめる必要があります。

1 の形だけを考えた実装は、2 と 3 の形を受け取っても止まりません。2 では `rows` が無いので 0 行として、3 では最初のページの行だけで、処理が最後まで進みます。

## 黙って欠けると、何が起きるか

最初の実装が 2 の形を受け取った時の流れを、応答の形で書くと次のようになります（ログの写しではなく、形を示すための例です）。

```
POST /bigquery/v2/projects/<project>/queries  → 200 OK
  jobComplete: false
  rows: (無い)            ← 初回の応答だけを読み、ここで終えていた
→ 行をコストの値に変える: 0 行
→ その日の Google Cloud のコスト = 0 として返す
```

例外は出ません。HTTP の 4xx も 5xx も返りません。呼ぶ側から見ると、成功した問い合わせで、その日のコストが 0 だった、という結果になります。

3 の形でも同じです。私たちのテストで使っている偽の応答で言うと、1 ページ目に Cloud Storage の 1.11 USD、2 ページ目に BigQuery の 2.22 USD の行があります。初回の応答だけを読むと、Cloud Storage の 1 行だけが残り、BigQuery の行は無かったことになります。

![初回の応答だけを読む実装と、最後まで読む実装で残る行の違い](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/kale-004/silent-loss.png)

コストを集める処理にとって、これはコストが急に増えるより見つけにくい失敗です。増えたコストは目に付きますが、欠けたコストは「少なく見える」だけで、誰も疑いません。予算の判断や、使いすぎの知らせが、欠けた数字を元に動いてしまいます。

## 未完了の間は jobs.getQueryResults で待つ

直した実装では、初回の応答を受け取った後、`collectQueryRows` という関数で 3 つの形を全部扱います。以下の 2 つのコードは、この関数の中身を前半と後半に分けて載せたものです（改行だけ詰めています）。まず、`jobComplete: false` の間は `jobs.getQueryResults` を呼び続けます。

```typescript
const rows = [...(initialResponse.rows ?? [])];
let currentResponse = initialResponse;
let jobReference: ResolvedBigQueryJobReference | undefined;
let pollCount = 0;

if (currentResponse.jobComplete === false || currentResponse.pageToken) {
  jobReference = this.resolveJobReference(currentResponse, config);
}

while (currentResponse.jobComplete === false) {
  pollCount += 1;
  if (pollCount > MAX_QUERY_RESULT_POLLS) {
    throw new Error('BigQuery query did not complete within polling limit');
  }
  if (!jobReference) {
    jobReference = this.resolveJobReference(currentResponse, config);
  }
  currentResponse = await this.fetchQueryResults(jobReference, accessToken);
  rows.push(...(currentResponse.rows ?? []));
}
```

`jobReference` は初回の応答の `jobReference` から取ります。初回の応答が未完了の時だけでなく、終わっていても `pageToken` がある時（3 の形）にも、ループに入る前に取っておきます。`jobId` が無ければ結果を取りに行けないので、その時点で例外にします。`projectId` と `location` が応答に無い時は、設定の値を使います。

`fetchQueryResults` は `GET .../queries/<jobId>` に `timeoutMs` と `maxResults`（どちらも 10000）、`location`、続きを取る時は `pageToken` を付けて呼びます。

`timeoutMs` を付けているので、BigQuery の側で結果が出るまで少し待ってから応答が返ります。

## pageToken が無くなるまで続きを取る

待ち終わったら、次は `pageToken` を追います。

```typescript
const seenPageTokens = new Set<string>();
let pageToken = currentResponse.pageToken;

while (pageToken) {
  if (seenPageTokens.has(pageToken)) {
    throw new Error('BigQuery query returned a repeated pageToken');
  }
  seenPageTokens.add(pageToken);
  if (!jobReference) {
    jobReference = this.resolveJobReference(currentResponse, config);
  }

  let pageResponse = await this.fetchQueryResults(jobReference, accessToken, pageToken);
  while (pageResponse.jobComplete === false) {
    pollCount += 1;
    if (pollCount > MAX_QUERY_RESULT_POLLS) {
      throw new Error('BigQuery query did not complete within polling limit');
    }
    pageResponse = await this.fetchQueryResults(jobReference, accessToken, pageToken);
  }

  rows.push(...(pageResponse.rows ?? []));
  pageToken = pageResponse.pageToken;
}
return rows;
```

続きのページを取った応答が `jobComplete: false` で返った時も、同じ `pageToken` で待ち直します。この時の待った回数は、最初の待ちと同じ `pollCount` に足しています。ページごとに数え直すと、ページが多い時に待つ回数の合計が上限を超えてしまうためです。

行は、最初のページ・待った後の応答・続きのページの順に、同じ配列に足していきます。全部の `pageToken` を使い切った時だけ、行の配列を返します。同じ変更を、Next.js のアプリ側と Lambda 側の 2 つの取得の処理に同じ形で入れました。

## 読み切れない時は、止める

最後まで読む書き方にすると、今度は「終わらない」場合を考える必要があります。止める条件は 2 つ置きました。

![待ちと続きの取得のループと、例外で止める 2 つの条件](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/kale-004/loop-stops.png)

1. **待った回数が 10 回を超えた**: `MAX_QUERY_RESULT_POLLS = 10`。超えたら `BigQuery query did not complete within polling limit` の例外にする
2. **同じ `pageToken` が 2 度返った**: 使った `pageToken` を `Set` に入れておき、同じものが来たら `BigQuery query returned a repeated pageToken` の例外にする。

止めないと、同じページを取り続けて終わらない

どちらの場合も、それまでに集めた行を返しません。コストを集める処理では、欠けた合計を成功として返すより、失敗として止めて知らせる方が害が小さいからです。例外になれば、呼ぶ側は「その日の値が取れていない」と分かり、取り直すことができます。欠けた合計が返ると、取り直す理由が見えません。

問い合わせで読み取るデータ量には、別に上限を設けています。`maximumBytesBilled` を必ず送り、既定は 100MB、アプリ側で受け付ける上限は 1GB です。上限を超える値や 0 は、トークンを取りに行く前に例外にします。「全部の行を読む」ことと「読む量に上限を置く」ことは、別々に決めておくものです。

## テストで2ページ分の料金明細がそろうか確かめる

直した時に、偽の応答を使うテストを 2 つ置きました。BigQuery を呼ばずに、2 と 3 の形を作れます。

- `waits for incomplete BigQuery jobs and includes the completed rows`: 初回の応答を `jobComplete: false` にして、待った後の応答の行が結果に入ることを確かめる
- `fetches all BigQuery result pages when a pageToken is present`: 初回の応答に `pageToken: 'page_2'` と 1 行目を入れ、`jobs.getQueryResults` の偽の応答に 2 行目を入れる

2 つ目のテストの確かめ方は次のとおりです。

```typescript
expect(costs).toEqual([
  { date: '2026-06-01', amount: 1.11, resource: 'Cloud Storage', serviceName: 'Cloud Storage', region: 'us', currency: 'USD' },
  { date: '2026-06-01', amount: 2.22, resource: 'BigQuery', serviceName: 'BigQuery', region: 'us', currency: 'USD' },
]);
expect(mockedGet.mock.calls[0][1]?.params).toMatchObject({
  pageToken: 'page_2',
  location: 'US',
});
```

結果に 2 行とも入っていることと、2 ページ目を取りに行った呼び出しに `pageToken` と `location` が付いていることを確かめています。初回の応答の `rows` だけを読む実装では、結果が Cloud Storage の 1 行だけになるので、このテストは落ちます。

また、上限を超える値と 0 を、トークンを取りに行く前に断るテストを置いています。

## 自分のコードを確かめる時の見どころ

BigQuery の REST を直接呼んでいるコードがあれば、次の 4 つを見ると、同じ欠け方をしていないか分かります。

1. `jobs.query` の応答の `rows` を、`jobComplete` を見ずに使っていないか
2. `pageToken` を見ているか。見ているなら、無くなるまで続けているか（1 回だけ次のページを取って終えていないか）
3. 続きのページの応答が `jobComplete: false` の時に、待ち直しているか
4. 待つ回数と、同じ `pageToken` の繰り返しに、止める条件があるか。止めた時に、途中までの行を成功として返していないか

テストの側では、偽の応答が「1 回で全部の行が返る」形しか無いと、この欠け方は見つかりません。`jobComplete: false` の応答と、`pageToken` 付きの応答を、それぞれ 1 つずつ作っておくと、直す前の書き方に戻った時に落ちるテストになります。

## 用語

- **jobs.query**: BigQuery に問い合わせを送る REST の呼び出し。終わっていれば行を返し、終わっていなければ `jobComplete: false` を返す
- **jobs.getQueryResults**: 問い合わせの結果を、ジョブの ID を指定して取る REST の呼び出し。待つ時と、続きのページを取る時に使う
- **jobComplete**: 問い合わせが終わったかを表す応答の値。`false` の間は行がまだそろっていない
- **pageToken**: 結果が 1 ページに収まらない時に付く、次のページを取るための値
- **jobReference**: 問い合わせのジョブを指す値（`projectId`・`jobId`・`location`）
- **maximumBytesBilled**: 1 回の問い合わせで課金の対象として読んでよいデータの量の上限
- **JWT**: 署名を付けたトークンの形式。サービスアカウントの認証情報で署名し、アクセストークンと引き換える
- **課金データのエクスポート**: Google Cloud の利用料の明細を BigQuery の表に書き出す仕組み

この取得の処理は、複数のクラウドのコストを毎日集めて監視する Costwary の、Google Cloud のコストの取得に入っています。

## 筆者について

上原正吉（EarthLink Network Co., Ltd. 代表）
