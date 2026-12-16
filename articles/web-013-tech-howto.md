---
title: "Next.js と 1 つの Amplify アプリで、複数のドメインのサイトを配信する方法"
emoji: "📝"
type: "tech"
topics: ["nextjs", "マルチテナント", "aws", "amplify", "設計"]
published: false
---

<!-- このファイルは gen-publish.mjs が生成した発行用スケルトン。翻訳(海外媒体)は Claude が en.md 経由で行う。 -->
<!-- gen-publish:src-sha256=d6fffadab4be8bc9aef5dec8a66e5e3c49e053805e1d023bcc1aeca5949bb156 -->

上原正吉（EarthLink Network Co., Ltd. 代表）

<!-- TODO(Claude): この zenn 版は媒体トーン定義（/docs/platform-tone）に合わせてトーン・長さを調整する。方向性: 技術・実装重視。設計判断と数字を厚く。開発者向け。 以下は基となる本文。調整後にこのコメントを消す。 -->

# Next.js と 1 つの Amplify アプリで、複数のドメインのサイトを配信する方法

![Next.js と 1 つの Amplify アプリで、複数のドメインのサイトを配信する方法](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/web-013/hero-ogp.png)

会社のサイトと製品のサイトを合わせて 10 を超えるサイトを、1 つの AWS Amplify アプリと Next.js（Next.js 15.5・App Router）で配信しています。この記事は、その作り方を実装の形でまとめたものです。

## 結論

- 1 つの Amplify アプリに全サイトのドメインを足し、Next.js がリクエストの `Host` ヘッダでサイトを選ぶ
- キャッシュ・エラー・エラー画面・リダイレクトは、どのサイトのリクエストかを見て返す
- Lambda のインスタンスが長く生きる前提で、AWS のクレデンシャルを読み直す
- 既にあるドメインの下のサイトは DNS 1 行と DB 1 行で足し、既存のサイトは 1 つずつ移す

## サイトごとに Amplify アプリを作っていた時の課題

最初は、同じコードを `SITE_ID` という環境変数だけ変えて、サイトの数だけ Amplify アプリとしてデプロイしていました。サイトの中身は実行時に DynamoDB から読んでいて、ビルドに焼き込んでいたのは「どのサイトか」だけです。

この形だと、main に push するたびに、全サイトのアプリが同時にビルドされます。テンプレートを 1 行直しても、サイトの数だけ Next.js のフルビルドが走り、その分のビルド時間に課金されます。

アプリの数にも上限があります。Amplify アプリの数はリージョンごとにデフォルト 25 で、超えるには上限の引き上げを申請します。1 時間に作れるアプリの数は 25 で固定です。サイトごとに 1 アプリだと、サイトが増えるたびに申請が近づき、アプリ・ブランチ・ビルド・ドメイン・実行用のロールを作る手間もサイトの数だけ増えます。

そこで、「どのサイトか」だけをビルドから外し、1 つの Amplify アプリで全サイトを配信する形に変えました。

## 全体の形: 1 つのアプリに全サイトのドメインを集める

形は次のとおりです。

- Amplify アプリは 1 つにする。このアプリに、全サイトのドメインとワイルドカードのサブドメインを関連付ける
- サイトの中身と、「どのドメインがどのサイトか」のマッピングは DynamoDB に置く
- Next.js は、リクエストの `Host` ヘッダからマッピングを引いてサイトの ID を決め、そのサイトの中身をレンダリングする
- ビルドは全サイトで 1 回にする

既にあるドメインの下にサイトを足す作業は、DNS のレコード 1 行と、DB のマッピングの 1 行です。アプリの作成もビルドも要りません。新しいドメインのサイトなら、アプリにそのドメインを足す作業も要ります。1 つのアプリに足せるドメインの数はデフォルト 5 で、引き上げを申請できます。私たちは申請して引き上げました。1 つのドメインに付けられるサブドメインの数は 50 で固定です。

ここから先は、この形で決めた 7 つの実装です。

## 1. リクエストの Host ヘッダでサイトを選ぶ

リクエストの `Host` ヘッダからサイトの ID を引きます。マッピングは DynamoDB に `DOMAIN#<ドメイン>` と `SUB#<サブドメイン>` のキーで持っていて、サブドメインを管理するテーブルをそのまま使うので、新しいテーブルは要りません。

```ts
import { headers } from "next/headers";
import { notFound } from "next/navigation";

export async function resolveSiteId(): Promise<string> {
  let host: string;
  try {
    const h = await headers();
    host = h.get("host") ?? h.get("x-forwarded-host") ?? "";
  } catch {
    // ビルド時など headers() が使えない時は環境変数で決める
    return process.env.SITE_ID || "default";
  }

  if (isFallbackHost(host)) {
    return process.env.SITE_ID || "default";
  }

  const resolved = await getSiteIdByHost(host); // DynamoDB の Get 1 回
  if (resolved) return resolved;

  // マッピングに行の無い host: 本番は 404。dev / staging は SITE_ID で決める
  if (process.env.DEPLOY_STAGE === "prod") notFound();
  return process.env.SITE_ID || "default";
}
```

コードは実装を短くしたものです。

`localhost` と Amplify のプレビューの URL（`*.amplifyapp.com`）は、環境変数の `SITE_ID` で決めます。手元の開発とプレビューは、これまでどおり 1 つのサイトとして動きます。

マッピングに行の無いホストは、本番では 404 にします。デフォルトのサイトを返す形にすると、ワイルドカードの DNS で届いた登録の無いホストにも、別のサイトの中身が 200 で返ります。dev と staging はマッピングに行の無いホストで配信しているので、`SITE_ID` で決めます。デプロイ先の環境（`DEPLOY_STAGE`）が読めない時も `SITE_ID` で決めます。

ホストをドメインとサブドメインに分ける所には、テストを厚く置きました。`.ne.jp` のような 2 つの部分から成る末尾では、`lp.web.example.ne.jp` を `example.ne.jp` と `lp.web` に分けます。ポートが付いたホスト（`:3000` など）はポートを外し、大文字は小文字にそろえてから引きます。どれも、分け方を誤ると別のサイトの行を引く所です。

## 2. DB を引くのはページの側だけにする

Next.js の middleware で `Host` からサイトを決める形も考えましたが、DB を引くのはページの側の `resolveSiteId()` だけにしました。Next.js 15.5 の middleware は、指定が無ければ Edge のランタイムで動きます。middleware は、Edge で動いても安全なように、ヘッダの受け渡しだけにしています。なお Next.js 16 では、middleware は proxy という名前に変わりました。

middleware の役目は、パスとクエリをヘッダに載せて root layout へ渡すことです。root layout はルートの params を受け取れませんが、`headers()` は読めます。パスは `<html lang>` をパスの言語に合わせるのに使い、クエリは www の付かないドメインへまとめる 308 のリダイレクトで、クエリを保つために使います。

```ts
export function middleware(request: NextRequest) {
  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("x-eln-pathname", request.nextUrl.pathname);
  requestHeaders.set("x-eln-search", request.nextUrl.search);
  return NextResponse.next({ request: { headers: requestHeaders } });
}

export const config = {
  matcher: [
    "/((?!api(?:/|$)|_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|css|js|xml|txt)$).*)",
  ],
};
```

matcher では、`/api`・Next.js の内部のパス・拡張子のある静的ファイルを外しています。コードでは、外すパスと拡張子の列は短くしてあります。

どのサイトかは、各ページの Server Component と Route Handler の中で `resolveSiteId()` を呼んで決めます。

## 3. ページはリクエストごとにレンダリングする

layout・ページ・sitemap のすべてに `export const dynamic = "force-dynamic"` を付けて、リクエストごとにレンダリングしています。最初は `revalidate = 60` を付けていましたが、外しました。

理由は 2 つです。

- ISR のキャッシュは、パスをキーにする。同じ `/about` でもサイトごとに中身が違うので、キャッシュが別のサイトの中身を返す恐れがある
- Amplify Hosting では、ISR のバックグラウンドの revalidate が動かず、古い中身が残り続けた（実機で確認）。on-demand の revalidate も使えない

中身はリクエストごとに DynamoDB から読んで配信しています。

## 4. 「未登録」は null、「DB の失敗」は例外で返す

`getSiteIdByHost()` は、テーブルに無いホストなら `null` を返し、DB が失敗したら例外を投げます。呼ぶ側も、この 2 つを分けて扱います。

```ts
// 失敗も null になる書き方: DB が一瞬失敗しただけで「未登録」の扱いになる
const resolved = await getSiteIdByHost(host).catch(() => null);

// 採用した書き方: null の時だけ「未登録」として扱い、例外はそのまま投げる
const resolved = await getSiteIdByHost(host);
```

`.catch(() => null)` で例外を null に変えると、DynamoDB の throttle やネットワークの失敗が「未登録」と同じ扱いになります。すると、本番では実在するサイトが 404 になり、dev と staging では別のサイトの中身が返ります。実在するページを 200 のまま空で返すこともあります。どれも 5xx にならないので、監視からは障害に見えません。

ページの中身も同じで、「未公開」は `null`、「DB の失敗」は例外、という読み込みの決まりをそのまま使います。例外はそのまま投げ、`error.tsx` の画面で受けます。

ただし、HTTP のステータスを 500 にできるのは、レスポンスを送り始める前に例外が起きた時だけです。`loading.tsx` や `<Suspense>` で先に一部を送ったあとに例外が起きると、`error.tsx` の画面は出ても、ステータスは 200 のままです（[Next.js の説明](https://nextjs.org/docs/15/app/api-reference/file-conventions/loading#status-codes)）。私たちのテンプレートは、`loading.tsx` も `<Suspense>` も使わずに作っています。

## 5. エラー画面はサイトごとに自前で出す

`not-found.tsx`・`error.tsx`・`global-error.tsx` の 3 つを必ず置きます。Next.js のデフォルトの画面は、どのサイトのアクセスかを知りません。マルチテナントでは、サイトの名前やロゴの代わりに、内部の ID が `<title>` などに出ることがあります。

- `not-found.tsx` は async の Server Component にし、`resolveSiteId()` でサイトの名前・ロゴ・ホームへのリンクを出す。サイトの情報を取れなかった時は、どのサイトにも合う中立の画面にする
- `error.tsx` は `reset()` とホームへのリンクだけを出す。表示するのは digest だけにして、スタックトレースは画面の外に置く
- `global-error.tsx` は root layout の例外を受ける唯一の場所なので、自分で `<html><body>` を持つ最小の画面にする

本文と metadata で、言語のフォールバックの順もそろえました。順がずれると、metadata は解決できるのに本文は見つからず、title だけ正しい 404 ができます。

## 6. サイト専用のリダイレクトは host の条件を付ける

1 つのアプリなので、`next.config` の `redirects()` は全サイトに効きます。あるサイトにだけ要るリダイレクトは、`has` に host の条件を付けます。

```ts
const SITE_A = { type: "host", value: "www.example.com" } as const;

const nextConfig: NextConfig = {
  async redirects() {
    return [
      { source: "/ja/news", destination: "/news", permanent: true, has: [SITE_A] },
    ];
  },
};
```

もう 1 つ気を付けているのは、`redirects()` がファイルのルートより先に評価されることです。新しいページを作っても、同じパスのリダイレクトが残っていると、そのページには届きません。ページを差し替える時は、リダイレクトを外すところまでを 1 つの作業にしています。

あるサイトにしか無いページ（例: 会社のサイトだけにある製品の一覧）は、ページの最初で `resolveSiteId()` を確かめ、対象のサイトでなければ `notFound()` を返します。

## 7. インスタンスが長く生きる前提で、クレデンシャルを読み直す

Amplify の SSR は、実体が Lambda です。AWS のクレデンシャルは、起動時に環境変数で渡される一時的なものです。サイトごとのアプリならアクセスがまばらで、インスタンスは期限の前に回収されます。全サイトを 1 つに集めると、アクセスが途切れず、インスタンスが期限を越えて生き続けます。

そこで、DynamoDB のクライアントには、クレデンシャルを読み直す provider を渡す形に変えました。以前は、モジュールの読み込み時に固定した値を渡していました。

- provider は、呼ぶたびに `process.env` を読み直し、`expiration` を 5 分後に付ける。SDK は期限が近づくと provider を呼び直す
- それでも `ExpiredTokenException` が返ったら、ログを出して `process.exit(1)` でインスタンスを終わらせる。次のリクエストは、新しいクレデンシャルを持つインスタンスで受ける

1 つのアプリにまとめると、アクセスの量も、インスタンスが動き続ける時間も、全サイトの合計になります。サイトごとのアプリの時には出なかった期限切れは、この合計から出てきました。

## サイトを足す時は、同じ名前の DNS レコードを先に確かめる

サイトを足す時は、サブドメインの CNAME を DNS（Cloudflare）に足します。この時、同じ名前のレコードが既にあれば、足すのを断ります。メールの MX やほかのアプリの A レコードが同じ名前で使われていることがあるからです。

- 検索は、名前が完全に一致するレコードを、種類を問わず引く。CNAME だけを見ると、A や MX を見落とす
- 既にあるレコードが、この仕組みで足したもの（マッピングに同じサイトの行がある）なら更新する。それ以外は断る
- 管理画面に返すのは「足せるか」と理由だけにする
- 管理画面に出す一覧は、この仕組みで足したサブドメインだけにする

サイトを足すのが管理画面のボタン 1 つになると、既存のレコードを上書きする操作も 1 クリックで起きうるようになります。足す手間を減らす時は、既存のレコードを守る決まりも一緒に入れます。

## 1 回のビルドを dev・staging・本番へ順にデプロイする

1 つのアプリにすると、コードの不具合は全サイトに同時に出ます。ただ、サイトごとのアプリでも main に push すれば全サイトが同時にビルドされていたので、同時に出るのは前と同じです。変わったのは、止めて確かめる場所を 1 か所に置けるようになったことです。

ビルドは 1 回だけ行い、そのアーティファクトを dev・staging・本番へ順にデプロイします。本番に出るのは、staging で確かめた物と同じアーティファクトです。

## 既存のサイトは 1 つずつ移す

最初は、新しく作るドキュメントのサイトを、はじめから Host でサイトを選ぶ形で出しました。既存のサイトの DNS はそのままにして、Host でのルーティングを本番で確かめるためです。

既存のサイトは、1 つずつ移しました。

1. 移すサイトの中身を、新しいアプリに入れる
2. 試し用のサブドメインで新しいアプリに向け、旧サイトと見比べる。見えている文字が一致するか、PC とスマホで画面が同じか、メニューの開閉が同じかを確かめる
3. 一致したら、本来のドメインを新しいアプリに切り替える
4. 旧アプリはドメインを外した状態で残し、戻す時の材料にする

apex（`example.com` のような一番上のドメイン）では、Amplify のドメインの検証（verification）が Cloudflare の CNAME flattening とうまく合いません。先に `www` などのサブドメインを移し、apex はその後に同じドメインの設定へ足す順にしています。

## まとめ

1 つの Amplify アプリで複数のドメインのサイトを配信するには、アプリに全サイトのドメインを足し、Next.js がリクエストの `Host` ヘッダでサイトを選ぶように作ります。そのうえで、キャッシュ・エラー・エラー画面・リダイレクトを、どのサイトのリクエストかを見て返すように作ります。1 つにまとめると、アクセスの量とインスタンスが動き続ける時間が全サイトの合計になるので、クレデンシャルも読み直す形にしました。

この形で配信しているのが、マルチテナントの CMS の Plovant（https://plovant.com ）です。管理画面の側は [10のサイトを1つの管理画面で運用する](https://qiita.com/chooser/items/e274f5193543174421c1) に書きました。

## 用語

- マルチテナント: 1 つのアプリで、複数の利用者（ここでは複数のサイト）を受け持つこと
- ISR: Next.js で、レンダリングした結果をキャッシュし、決めた間隔で作り直す仕組み
- apex: `www` などが付かない、一番上のドメイン（例: `example.com`）
- クレデンシャル: AWS の API を呼ぶ時に使うキーとトークン

## 筆者について

上原正吉（EarthLink Network Co., Ltd. 代表）
