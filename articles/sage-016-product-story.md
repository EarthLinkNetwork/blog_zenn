---
title: "ログイン後、iPhoneアプリにどう戻す？ HTTPSしか登録できなかった私たちの選択"
emoji: "📝"
type: "tech"
topics: ["oidc", "oauth", "reactnative", "ios", "認証"]
published: true
---

<!-- このファイルは gen-publish.mjs が生成した発行用スケルトン。翻訳(海外媒体)は Claude が en.md 経由で行う。 -->
<!-- gen-publish:src-sha256=6f1c35c13cc0af328cfbf2a974ffb82afc3a51556bc1dcd6c0ce74f65aab0a17 -->

上原正吉（EarthLink Network Co., Ltd. 代表）

<!-- TODO(Claude): この zenn 版は媒体トーン定義（/docs/platform-tone）に合わせてトーン・長さを調整する。方向性: 技術・実装重視。設計判断と数字を厚く。開発者向け。 以下は基となる本文。調整後にこのコメントを消す。 -->

# ログイン後、iPhoneアプリにどう戻す？ HTTPSしか登録できなかった私たちの選択

![ログイン後、iPhoneアプリにどう戻す？ HTTPSしか登録できなかった私たちの選択](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/sage-016/hero-ogp.png)

iPhoneでログインすると、ブラウザが閉じて元のアプリに戻ります。私たちが困ったのは、この最後の一歩でした。アプリを開くURLを、社内の認証サービスに登録できなかったのです。

## 結論

- ログイン後にiPhoneアプリへ戻すには、登録したHTTPSのURLで認可コードとstateを受け取り、HTTPの302であらかじめ決めたアプリのURLへ転送します。私たちはこの方法で社内の認証サービスの設定を緩めずに済みました
- アプリでログインを始めたときの値と戻ってきたstateを照合し、認可コードを交換するときはPKCEで検証します
- 302で転送するだけでは、受け手がどのアプリかを確認できません。今から作るなら、まずHTTPSのまま戻せるUniversal Linksを検討します

## 本文（読了 約 10 分）

### 戻り先に https しか登録できなかった

作っていたのは、React Native（Expo）の iPhone アプリのログインです。ログインは、社内の認証サービス（IdP）に、OpenID Connect（OIDC）という仕組みで任せています。

スマホアプリの OIDC では、ログインの画面をシステムのブラウザで開き、IdP が認可コードを戻り先へ返したところで、アプリに戻ってきます。アプリを開く方法の一つが、独自の名前で始まるURLを端末に登録する方法です。この先頭の部分をカスタムURLスキームと呼びます。

ところが、私たちの IdP は戻り先を登録する時の検査で https しか受け付けませんでした。アプリのスキームは戻り先として登録できません。

IdP を直す案もありました。ただ、その IdP は社内の全製品のログインに使っているので、検査を緩めた時の影響を見切れませんでした。そこで IdP には手を入れず、すでにある Web アプリの側で受けることにしました。

### Webで受けてから、アプリに戻す

認証サービスが戻す先と、ブラウザが最後に開く先を分けました。途中のWebサーバーが「次はこちらへ」とブラウザに伝える応答が302です。図の `sage` は当時の実装の名前です。短い名前をそのまま採用する前に、後半の注意点を読んでください。

1. アプリが PKCE の検証値と state を作り、IdP の認可の画面をシステムのブラウザで開く。戻り先には Web アプリの `https://<Web アプリ>/auth/mobile-callback` を指定する
2. 利用者が IdP でログインする
3. IdP が認可コードと state を付けて、Web アプリの `/auth/mobile-callback` へ戻す
4. `/auth/mobile-callback` は、受けた code と state を付けて、アプリのスキーム `sage://auth/callback` へ 302 で返す
5. アプリは戻ってきた state を自分の持つ値と比べ、code と検証値を Web のサーバーの `/api/mobile-auth/token` へ送る
6. Web のサーバーが client_secret を使って IdP でトークンに換え、アプリへ返す。アプリはトークンを Keychain に保存する

![スマホアプリ・Web アプリの中継の経路・Web のサーバー・IdP の 4 者の間で、認可の要求から 302 での戻り、トークンの交換までの6つの手順を並べた図。中継の経路は code と state を返すだけで、client_secret はサーバーだけが使う](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/sage-016/fig1-flow.png)

アプリの側では、認可の画面を `expo-web-browser` の `openAuthSessionAsync` で開いています。iOS では `ASWebAuthenticationSession` が使われ、指定したスキーム（ここでは `sage://auth/callback`）へ移ったところでブラウザが閉じ、戻ってきた URL をアプリが受け取ります。

```ts
// 処理の順を示すためにアプリ側を簡略化。verifier と state はアプリが作って持つ
const verifier = await randomBase64Url(32)
const challenge = await computePkceChallenge(verifier) // S256
const state = await randomBase64Url(16)
const redirectUri = `${brokerUrl}/auth/mobile-callback` // IdP に登録した https

const result = await WebBrowser.openAuthSessionAsync(authorizeUrl, 'sage://auth/callback')
if (result.type !== 'success') throw new Error('ログインを中断')
const params = parseQueryParams(result.url)
if (params.error || !params.code) throw new Error('ログインに失敗')
if (params.state !== state) throw new Error('state 不一致')
const tokenSet = await brokerPost('/api/mobile-auth/token', { code: params.code, codeVerifier: verifier })
```

### 中継の経路は、受けた値を返すだけ

中継の経路（Next.js）の処理を、説明に必要な部分に絞りました。

```ts
// GET /auth/mobile-callback（抜粋）
const MOBILE_CALLBACK_URI = 'sage://auth/callback'

export function GET(request: NextRequest): NextResponse {
  const { searchParams } = request.nextUrl
  const params = new URLSearchParams()

  const error = searchParams.get('error')
  if (error) {
    params.set('error', error) // IdP のエラーもそのままアプリへ返す
    const desc = searchParams.get('error_description')
    if (desc) params.set('error_description', desc)
    return NextResponse.redirect(`${MOBILE_CALLBACK_URI}?${params}`, 302)
  }

  const code = searchParams.get('code')
  if (!code) {
    params.set('error', 'invalid_request')
    return NextResponse.redirect(`${MOBILE_CALLBACK_URI}?${params}`, 302)
  }

  params.set('code', code)
  const state = searchParams.get('state')
  if (state) params.set('state', state) // state の検証はアプリがする
  return NextResponse.redirect(`${MOBILE_CALLBACK_URI}?${params}`, 302)
}
```

決めたことは 3 つです。

- 返す先はアプリのスキームに固定し、問い合わせの値から返す先を決めない。どこへでも飛ばせる経路にしないためです
- cookie もセッションも触らない。この経路は Web アプリのログインとは無関係にしておきます
- 中継側でのstateの照合はしない。比べるための元の値を持っているのはアプリだけだからです

IdP のエラーも、そのままアプリへ返します。利用者が IdP の画面で断った時などに、アプリが IdP で断られたことを知って、ログインを止められるようにするためです。

### 誰が何を持つか

この形で大事なのは、302 で返すことそのものより、秘密と検証値の置き場所です。

![スマホアプリ・中継の経路・Web のサーバー・業務 API の 4 者が、code_verifier・state・client_secret・トークンのそれぞれを持つか持たないかを並べた表。中継の経路はstateを転送し、検証値やトークンは受け取らない](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/sage-016/fig2-who-holds-what.png)

- **アプリ**: PKCE の検証値と state を作って持つ。トークンは Keychain（`expo-secure-store`）に保存する。client_secret は持たない
- **中継の経路**: 検証値もクライアントの秘密情報も保存しない。受けた code と state を返すだけ
- **Web のサーバー**: client_secret を持ち、code と検証値をトークンに換える（`/api/mobile-auth/token`）。トークンの更新も同じ形で受ける（`/api/mobile-auth/refresh`）
- **業務 API**: client_secret を読まない。アプリが送る Bearer のトークンを検証するだけ

Web のサーバーの交換の経路では、redirect_uri をサーバー側で固定し、アプリからの指定は受け付けません。応答には `Cache-Control: no-store` を付け、IdP に断られた時は、IdP が返した理由を出さず、401 と `exchange_failed` という短い名前だけを返します。

業務 API への道も分けました。Web のドメインの `/api` は、Web アプリのサーバーが cookie のセッションを前提に受けているので、Bearer のトークンを持つアプリには合いません。アプリの業務 API は、API Gateway の URL へ直接つないでいます。認証の交換は Web のサーバー、業務の呼び出しは API へ直接、という 2 つの道です。

### 302で戻せても、受け手を証明したことにはならない

たとえば、戻り先を呼び出し元が自由に指定できると、認可コードを意図しない場所へ送ってしまいます。私たちの中継先はコードの中で固定しました。[RFC 9700の2.1節](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.1)でも、外から渡された任意のURLへ転送する仕組みを禁じています。

では、宛先が固定なら十分でしょうか。ここで、次の三つを分けて考えます。

| 確かめたいこと | どこで確かめるか |
| --- | --- |
| 戻ってきたのは、今始めたログインへの応答か | 成功時にアプリが、最初に作った乱数と戻ってきた `state` を比べます。違えば交換に進みません |
| 途中で認可コードだけが漏れても、交換を防げるか | 認証サービスがPKCEの検証値を照合します。最初に送った値に対応する検証値がなければ交換できません |
| そのURLを受け取るのは自分のアプリか | 独自の名前は別のアプリも登録できます。名前を決めただけでは受け手を証明できません |

この三つ目が、実機でログインできても残る問題です。PKCEが守るのはコードの交換です。どのアプリがURLを開くかは、OSとログインに使った仕組みが扱います。

私たちがiPhoneで使ったのは [ASWebAuthenticationSession](https://developer.apple.com/documentation/authenticationservices/aswebauthenticationsession) です。Appleの説明では、同じスキームを複数のアプリが登録していても、この認証の応答を受け取るのは、呼び出したアプリのセッションだけです。

つまり、私たちの例で受け手を限定しているのは、iOSの認証セッションです。メールに書かれたリンクをタップしてアプリを開く場合にまで、この保証が及ぶわけではありません。

また、中継の処理がデータを保存しなくても、認可コードやstateはURLを通ります。アクセスログやエラーの記録にURLを丸ごと残さないかは別に確認が必要です。掲載したコードで、ログの設定まで保証できるわけではありません。

### 確かめた順

確かめる順は、端末なしで確かめられる所を先に、端末が要る所を最後にしました。

![5つの確認項目を順に並べた表。IdP の登録（登録した戻り先 307・登録していない戻り先 400）、中継の 302、偽の認可コードで交換を試したときの401と、別に確認した更新時の401、端末なしの本番の認証の流れ 15 項目、実機のログイン](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/sage-016/fig3-checks.png)

1. **IdP の登録**: 戻り先を足した後、登録した戻り先への認可の要求は 307 で受け付けられ、登録していない戻り先は 400 で断られることを比べました。登録は元に戻せる手順で行っています
2. **中継の経路**: 本番の Web に出した後、`/auth/mobile-callback?code=x&state=y` が 302 で `sage://auth/callback?code=x&state=y` を返すことを確かめました
3. **交換の経路**: 偽の code を送ると `/api/mobile-auth/token` が 401 の `exchange_failed` を返しました。交換に失敗したときの外から見える応答です。この経路は別の例外でも同じ401を返すので、これだけで失敗の原因までは分かりません。更新の `/api/mobile-auth/refresh` も 401 の `refresh_failed` でした
4. **端末なしの本番の流れ**: スクリプトで、認可の要求 → テスト用の利用者で IdP にログイン → 中継の 302 で `sage://auth/callback?code=…` を捕まえる → state の検証 → トークンの交換 → 業務 API に Bearer で 200 → WebSocket への参加 → トークンの更新、までを本番で通しました。15 項目すべて通っています。ブラウザからアプリへ戻る部分は、次の実機確認に残しました。
5. **実機**: TestFlight で配った版で、実機のログインを確かめました

### 今なら、まずUniversal Linksを検討する

HTTPSしか登録できないのなら、HTTPSのままアプリに戻れないか。ここから調べます。

iOSの[Universal Links](https://developer.apple.com/documentation/xcode/supporting-universal-links-in-your-app)では、アプリに対象のドメインを指定し、Webサイトにも、どのアプリのどの経路を開くかを書いたファイルを置きます。iOSが両者の対応を確かめます。ログインに使うOSの機能やライブラリがそのHTTPSの戻り先を扱えるなら、独自スキームへもう一度転送する必要がなくなります。対象のOSとライブラリで、認証画面からアプリに戻れるかまで確かめます。

[RFC 8252の7.2節](https://www.rfc-editor.org/rfc/rfc8252.html#section-7.2)は、アプリとの対応を確認できるHTTPSの戻り先が使えれば、それを優先するよう勧めています。一方、[7.1節](https://www.rfc-editor.org/rfc/rfc8252.html#section-7.1)で独自スキームを認可の戻り先にするときは、自分で管理するドメイン名を逆順にした名前を使うよう求めています。たとえば、管理しているドメインが `app.example.com` なら `com.example.app:/oauth2redirect` です。それでも、名前だけでアプリの所有者を確認できるわけではありません。

私たちが認証サービスに登録したのはHTTPSのURLです。その後にWebから短い名前の `sage://` に中継した部分は、私たちの実装です。この中継を規格が推奨しているわけではありません。

## まとめ

実機でログインできたことと、その戻り先をほかのアプリでも使ってよいかは、別の話です。私なら、まずHTTPSのまま戻せるかを調べます。中継が必要なら、転送先を誰が決めるのか、誰がそのURLを開けるのか、認可コードを誰が交換できるのかを順に確かめます。

この形は、私たちが作っている usesources（散らばった情報源を 1 つにまとめるワークスペース）のスマホアプリのログインで使っています。

## 用語

- **IdP**: ログインを受け持つ側のサービス（Identity Provider）。アプリはここにログインを任せる
- **OIDC**: OpenID Connect。OAuth 2.0 の上に、ログインした人が誰かを伝える仕組みを足した決まり
- **redirect_uri（戻り先）**: IdP がログインの後に認可コードを付けて戻す URL。IdP にあらかじめ登録した URL にしか戻さない
- **カスタム URL スキーム**: `myapp://` のような、アプリが自分で決めて端末に登録する URL の形
- **PKCE**: 認可コードを横取りされてもトークンに換えられないようにする仕組み。アプリが作った検証値（code_verifier）のハッシュを先に送り、交換の時に元の値を出す
- **state**: ログインを始めた時にアプリが作る乱数。戻ってきた値と比べて、自分が始めたログインの結果かを確かめる
- **302**: HTTP の「別の URL へ移ってください」という応答。ここではアプリのスキームへ移すために使う

## 筆者について

上原正吉（EarthLink Network Co., Ltd. 代表）
