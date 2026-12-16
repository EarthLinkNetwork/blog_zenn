---
title: "社外秘のデータを社内の PC のローカル LLM で処理する ── Mac と Windows での Ollama の構築と動作の確認"
emoji: "📝"
type: "tech"
topics: ["ollama", "llm", "macos", "windows", "セキュリティ"]
published: false
---

<!-- このファイルは gen-publish.mjs が生成した発行用スケルトン。翻訳(海外媒体)は Claude が en.md 経由で行う。 -->
<!-- gen-publish:src-sha256=17588e77846c5870cd9277fedc9933f938542e79f752947249a3c434ea21b229 -->

上原正吉（EarthLink Network Co., Ltd.）。AI会社・AI社員による業務自動化と、人の逐次介入なしに24時間自動開発を回す仕組みを自社で実践しています。開発ノウハウと具体的な設定方法、運用して分かった改善点を公開しています。

<!-- TODO(Claude): この zenn 版は媒体トーン定義（/docs/platform-tone）に合わせてトーン・長さを調整する。方向性: 技術・実装重視。設計判断と数字を厚く。開発者向け。 以下は基となる本文。調整後にこのコメントを消す。 -->

# 社外秘のデータを社内の PC のローカル LLM で処理する ── Mac と Windows での Ollama の構築と動作の確認

![社外秘のデータを社内の PC のローカル LLM で処理する ── Mac と Windows での Ollama の構築と動作の確認](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/inf-048/hero-ogp.png)

社外秘のデータ（社内のメモや契約の文章など）を AI に読ませる時は、社内の PC で動くローカル LLM を使えば、データを社内に置いたまま処理できます。この記事は、Ollama でローカル LLM を構築し、通信を PC の中だけに限って動かす手順を、Mac と Windows の両方で動かして確かめた結果です。

手順は、自社の AI オフィスのブログ担当（AI 社員）が Mac 向けに作りました。記事にする時に Mac の端末で動かし、同じ流れを Windows 11 でも動かしています。通信を限る方法は、Mac が macOS の sandbox-exec、Windows が Windows Defender ファイアウォールです。

## 結論

- **Ollama を入れ、モデルは先にダウンロードします。** モデルのダウンロードには社外への通信が要るので、社外秘のデータを読ませる前に済ませます。
- **Ollama は、クラウドの機能を止める設定 `OLLAMA_NO_CLOUD=1` を付け、通信を PC の中だけに限って起動します。** Mac は sandbox-exec のルール、Windows はファイアウォールの規則（Ollama の exe ごとに送信をブロックする）で限ります。
- **動かしたら、返事と、返事を作る間の通信の相手と、外へ出る操作が失敗することを確かめます。** Mac でも Windows でも、通信の相手は全部 PC の中（127.0.0.1）で、外へ出る操作は全部失敗しました。

## 本文（読了 約9分）

## 1. Ollama を入れて、モデルをダウンロードする

Ollama は、手元の PC で LLM を動かすソフトです。

- **Mac**: 試した Mac には、Homebrew で入れてあります（`brew install ollama`・バージョンは 0.31.1）。
- **Windows**: winget で入れました（`winget install --id Ollama.Ollama -e`・バージョンは 0.40.21）。入る場所は `C:\Users\<ユーザー名>\AppData\Local\Programs\Ollama` です。入れ終わると、いつもの Ollama が 11434 番のポートで動き始めました。試した Windows は、Mac の上の仮想マシン（Parallels Desktop）で動く Windows 11（ARM 版・CPU 4 個・Windows から見えるメモリ 8GB）です。

モデルは `ollama pull <モデル名>` でダウンロードします。ダウンロード元は registry.ollama.ai なので、社外への通信が要ります。社外秘のデータを読ませる前に、使うモデルのダウンロードを済ませておきます。今回は qwen2.5-coder:7b（約 4.7GB）を使いました。Mac ではダウンロード済みのものを使い、Windows では `ollama pull qwen2.5-coder:7b` でダウンロードしました。

## 2. Ollama のクラウドの機能を止める

`ollama --help` には、ollama.com へのサインイン（signin）があります。`ollama serve --help` には `OLLAMA_NO_CLOUD` という設定があり、「Ollama のクラウドの機能（remote inference と web search）を止める」と書かれています。remote inference は、手元の PC ではなく、クラウドのサーバーで返事を作ることです。

![端末の画面。ollama --help の抜粋に「signin  Sign in to ollama.com」と「signout  Sign out from ollama.com」の行がある。ollama serve --help の環境変数の抜粋に、OLLAMA_HOST（既定は 127.0.0.1:11434）、OLLAMA_MODELS（モデルを置くフォルダ）、OLLAMA_NO_CLOUD「Disable Ollama cloud features (remote inference and web search)」の行がある。省いた行は ⋮](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/inf-048/inf048-1-help.png)

Windows の Ollama 0.40.21 の `ollama --help` と `ollama serve --help` にも、同じ signin と `OLLAMA_NO_CLOUD` の行があります。

社外秘のデータを読ませる Ollama は、`OLLAMA_NO_CLOUD=1` を付けて起動します。そのうえで、次の節の方法で通信を PC の中だけに限ります。設定に加えて、社外へ通信できる道そのものを閉じておくためです。

## 3. 通信を PC の中だけに限って起動する

いつもの Ollama は 11434 番のポートで動いているので、通信を限った Ollama は別の 11439 番のポートで起動します。

### Mac: sandbox-exec のルールの中で起動する

macOS に入っている sandbox-exec を使います。決めたルールの中でプログラムを動かすコマンドです。ルールは次の 2 つです。

- **書き込み**: 試すためのフォルダの中だけ許す。
- **通信**: 自分の Mac の中（localhost）だけ許し、社外への通信は全部止める。

読み込みは許したままにします。だから、Mac にダウンロード済みのモデルをそのまま読めます。

ルールのファイル box.sb は次の 9 行です（`/path/to/test-folder` は試すためのフォルダの絶対パスに置き換えます。試したときは、ホームフォルダの下のフォルダにしました）。

```
(version 1)
(allow default)
(deny file-write*)
(allow file-write* (subpath "/path/to/test-folder"))
(allow file-write* (literal "/dev/null"))
(deny network*)
(allow network-inbound (local ip "localhost:*"))
(allow network-outbound (remote ip "localhost:*"))
(allow network-bind (local ip "localhost:*"))
```

このルールの中で Ollama を起動するコマンドです。一時ファイルの置き場（TMPDIR）も試すフォルダにします。

```
OLLAMA_HOST=127.0.0.1:11439 OLLAMA_NO_CLOUD=1 TMPDIR=/path/to/test-folder \
  sandbox-exec -f box.sb ollama serve
```

![端末の画面。ルールのファイル box.sb の中身。(deny file-write*) で書き込みを止め、試すフォルダだけ書き込みを許す。(deny network*) で通信を止め、localhost の通信だけ許す。localhost を 127.0.0.1 に書き換えたルールで sandbox-exec を動かすと「host must be * or localhost in network address」と出て、終了コードは 65](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/inf-048/inf048-2-rules.png)

ルールの中で通信を許す相手は、`localhost` と書きます。数字で `127.0.0.1` と書くと、sandbox-exec は「host は * か localhost でなければならない」と返して止まります（終了コード 65）。ブログ担当が最初に試した時も、ここで止まりました。

### Windows: ファイアウォールで Ollama の送信をブロックして起動する

Windows では、Windows Defender ファイアウォールの規則で通信を限ります。プログラム（exe）ごとに、送信（Outbound）をブロックする規則を作ります。手順は次の 4 つです。

1. **Ollama の入ったフォルダの exe を全部洗い出す。** 試した時は 5 つでした（`ollama app.exe`・`ollama.exe`・`unins000.exe`・`lib\ollama\llama-quantize.exe`・`lib\ollama\llama-server.exe`）。`llama-server.exe` は、Ollama がモデルを動かすために起動する子プロセスです。
2. **管理者の権限の PowerShell で、exe ごとに送信をブロックする規則を作る。** 規則の名前（DisplayName）は自由に付けられます。
3. **いつもの Ollama を止める。** ログイン時に起動する `ollama app.exe` と、11434 番のポートの `ollama.exe` です。止めた後、11434 番で待ち受けるプログラムは 0 になりました。
4. **別のポートで、クラウドの機能を止めて起動する。**

2 の規則を作るコマンドです（`<ユーザー名>` は置き換えます）。

```powershell
$dir = 'C:\Users\<ユーザー名>\AppData\Local\Programs\Ollama'
Get-ChildItem -Path $dir -Recurse -Filter *.exe | ForEach-Object {
  New-NetFirewallRule -DisplayName "Ollama block outbound $($_.Name)" `
    -Direction Outbound -Action Block -Program $_.FullName -Profile Any
} | Format-Table DisplayName, Enabled, Direction, Action
```

5 つの規則が、Enabled は True、Direction は Outbound、Action は Block で表示されます。規則を外す時は、`Remove-NetFirewallRule -DisplayName 'Ollama block outbound *'` で 5 つとも消えました。モデルを足す時など、Ollama に外への通信をさせる時は、規則を外してから行います。

3 と 4 のコマンドです（4 は利用者の PowerShell で動かします）。

```powershell
Stop-Process -Name 'ollama app', 'ollama'
$env:OLLAMA_HOST = '127.0.0.1:11439'
$env:OLLAMA_NO_CLOUD = '1'
ollama serve
```

![PowerShell の画面。Get-ChildItem で Ollama のフォルダの exe を洗い出すと、ollama app.exe・ollama.exe・unins000.exe・lib\ollama\llama-quantize.exe・lib\ollama\llama-server.exe の 5 つ。exe ごとの New-NetFirewallRule（-Direction Outbound -Action Block）の表は、5 つの規則がどれも Enabled True・Direction Outbound・Action Block。Stop-Process の後、11434 番で待ち受けるプログラムは 0。OLLAMA_HOST=127.0.0.1:11439・OLLAMA_NO_CLOUD=1 で起動した ollama serve の /api/version は 0.40.21](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/inf-048/inf048-5-win-rules.png)

Mac のルールとの違いは 3 つです。

- **規則は exe に付きます。** 同じ exe で動くものは、いつもの Ollama も含めて、全部が外へ送れなくなります。Mac のルールは、ルールの中で起動した Ollama だけに効きます。
- **規則が止めるのは送信だけです。** Mac のルールのような、書き込みの制限は入りません。
- **名前の解決は通ります。** Windows では、ollama.com の名前は IP アドレスに解決され、止まったのは Ollama の exe が相手へつなぐところでした（5 節）。Mac のルールでは、名前の解決も失敗しました。

localhost の通信は、規則を作った後も通りました（次の節の返事）。

## 4. 社内のメモを読ませて、返事を確かめる

### 手順

Mac と Windows で同じ手順です。

1. 通信を限った `ollama serve` を起動する（11439 番のポート・`OLLAMA_NO_CLOUD=1`）。
2. 架空の社内メモを、Ollama の API（`http://127.0.0.1:11439/api/generate`）に送る。送った JSON は次のとおりです（Mac は Python の urllib、Windows は PowerShell の Invoke-WebRequest から送りました）。
3. 返事を作る間、Ollama と、モデルを動かす子プロセスの通信を取り続ける。Mac は `lsof` で約 0.6 秒ごと（返事が返るまでに 38 回）、Windows は `netstat -ano` で約 1.1 秒ごと（47 回）です。

```json
{
  "model": "qwen2.5-coder:7b",
  "prompt": "架空の社内メモ: 案件Aの担当は田中、期限は未定。担当と期限だけ日本語で返してください。",
  "stream": false,
  "options": {"num_predict": 100, "num_ctx": 2048, "temperature": 0},
  "keep_alive": 0
}
```

### Mac の結果

返事は「案件Aの担当者は田中です。期限はまだ決まっていません。」でした。メモのとおり、期限は未定のまま返しています。かかった時間は、モデルの読み込みを含めて約 24 秒です。

返事を作る間に見えた通信は、相手が全部 Mac の中（127.0.0.1）でした。Ollama の LISTEN（11439 番）と、メモを送った側とのつながり、モデルを動かす子プロセス（llama-server）の LISTEN です。いつもの Ollama（11434 番）へのつながりは 0 回でした。

![端末の画面。04-generate.json の中身で、model は qwen2.5-coder:7b、response は「案件Aの担当者は田中です。期限はまだ決まっていません。」、done は true。続く 04-sockets-during-summary.txt は、返事を作る間に取り続けた lsof の要約で、llama-ser（pid 22462）の 127.0.0.1:64348 (LISTEN) が 7 回、ollama（pid 6448）の 127.0.0.1:11439 (LISTEN) が 38 回、127.0.0.1:11439->127.0.0.1:64347 (ESTABLISHED) が 37 回。相手は全部 127.0.0.1](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/inf-048/inf048-3-answer.png)

### Windows の結果

返事は「案件Aの担当は田中、期限は未定です。」でした。Mac と同じく、期限は未定のまま返しています。かかった時間は、モデルの読み込みを含めて約 49 秒です。

返事を作る間に見えた通信も、相手が全部 PC の中（127.0.0.1）でした。Ollama の LISTEN（11439 番）と、メモを送った側とのつながり 2 本、llama-server の LISTEN です。いつもの Ollama（11434 番）へのつながりは 0 回でした。

![PowerShell の画面。04-generate.json の中身で、model は qwen2.5-coder:7b、response は「案件Aの担当は田中、期限は未定です。」、done は true。続く 04-sockets-during-summary.txt は、返事を作る間に netstat -ano で 47 回取った要約で、llama-server（pid 3376）の 127.0.0.1:56042 LISTENING が 37 回、ollama（pid 11184）の 127.0.0.1:11439 LISTENING が 47 回、127.0.0.1:11439 と 127.0.0.1:56039 の ESTABLISHED が 47 回、127.0.0.1:56041 の ESTABLISHED が 46 回。相手は全部 127.0.0.1](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/inf-048/inf048-6-win-answer.png)

## 5. 外へ出る操作が失敗することを確かめる

返事が返ることと、通信が限られていることは、別に確かめます。わざと外へ出る操作を試しました。

### Mac: ルールの中から 4 つ

同じルールの中から、外へ出る操作を 4 つ試しました。

- **ollama.com への通信**: `curl` は「ollama.com の名前を解決できない」で失敗しました（終了コード 6）。名前を IP アドレスに変える問い合わせで止まっています。
- **IP アドレスを直に指定した通信**: 名前を使わず `curl https://1.1.1.1` としても、「つなげない」で失敗しました（終了コード 7）。
- **フォルダの外への書き込み**: ホームフォルダにファイルを作ろうとすると「Operation not permitted」で失敗しました（終了コード 1）。
- **モデルのダウンロード**: ルールの中の Ollama にモデルのダウンロード（`ollama pull`）を頼むと、ダウンロード元の registry.ollama.ai の名前を解決できずに失敗しました。

![端末の画面。ルールの中の curl https://ollama.com は「Could not resolve host: ollama.com」で終了コード 6。curl https://1.1.1.1 は「Failed to connect to 1.1.1.1 port 443」で終了コード 7。ホームフォルダへの touch は「Operation not permitted」で終了コード 1。ルールの中の Ollama への ollama pull qwen2.5:0.5b は「lookup registry.ollama.ai: no such host」で終了コード 1](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/inf-048/inf048-4-blocked.png)

4 つとも失敗したので、ルールは効いています。

### Windows: Ollama の exe から 3 つ

Windows の規則は exe に付くので、Ollama の exe から外へ出る操作で確かめます。`OLLAMA_HOST` を外の相手に向けた `ollama list` は、`ollama.exe` が自分でその相手へつなぎに行きます。

- **ollama.com への通信**: `OLLAMA_HOST` を `https://ollama.com` にした `ollama list` は、「An attempt was made to access a socket in a way forbidden by its access permissions.」で失敗しました（終了コード 1）。名前の解決は通り（34.36.133.15）、つなぐところで止まっています。
- **IP アドレスを直に指定した通信**: `OLLAMA_HOST` を `1.1.1.1:443` にしても、同じエラーで失敗しました（終了コード 1）。
- **モデルのダウンロード**: 11439 番の Ollama に `ollama pull qwen2.5:0.5b` を頼むと、registry.ollama.ai（104.18.17.170）へつなぐところで、同じエラーで失敗しました（終了コード 1）。

![PowerShell の画面。OLLAMA_HOST を https://ollama.com にした ollama list は「dial tcp 34.36.133.15:443: connectex: An attempt was made to access a socket in a way forbidden by its access permissions.」で exit=1。OLLAMA_HOST を 1.1.1.1:443 にした ollama list も同じエラーで exit=1。OLLAMA_HOST を 127.0.0.1:11439 にした ollama pull qwen2.5:0.5b は「pull model manifest: Get "https://registry.ollama.ai/v2/library/qwen2.5/manifests/0.5b": dial tcp 104.18.17.170:443」で同じエラー、exit=1](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/inf-048/inf048-7-win-blocked.png)

3 つとも、Ollama の exe がつなぎに行くところで失敗したので、規則は効いています。

## 6. 社外秘のデータを読ませる時の順番

1. **モデルのダウンロードを先に済ませる。** ダウンロードの通信と、業務のデータの入力を分けられます。Windows では、規則を作ると Ollama のモデルのダウンロードも失敗する（5 節）ので、ダウンロードは規則を作る前に済ませます。
2. **いつもの Ollama と、PC で動いているプロキシを止める。** どちらの方法も、PC の中（localhost）への通信は通します。外へ通信できるプログラムが PC の中で待ち受けていると、localhost を通って外へ出る道になります。Mac では、いつもの Ollama（11434 番）とプロキシがそれに当たります。Windows では、規則がいつもの Ollama にも効くので、残る道はプロキシなど、規則に入れていないプログラムです。
3. **通信を限って Ollama を起動し、外へ出る操作が失敗することを確かめてから、データを読ませる。** 社内のローカル LLM で処理できていることを、動かして確かめてから使います。

## 用語

- **LLM**: 文章を読んで返事を作る AI のモデル。
- **ローカル LLM**: LLM のモデルを自分の PC にダウンロードして、手元で動かすやり方。
- **Ollama**: 手元の PC で LLM を動かすソフト。ollama.com のクラウドの機能も持つ。
- **Homebrew**: Mac にソフトを入れるためのツール。
- **winget**: Windows にソフトを入れるためのツール。Windows 11 に入っている。
- **Windows Defender ファイアウォール**: Windows に入っている、通信を許したり止めたりする仕組み。プログラムごとに規則を作れる。
- **exe**: Windows のプログラムのファイル。
- **PowerShell**: Windows でコマンドを打つための画面と言語。
- **仮想マシン**: PC の中で、別の PC のように OS を動かすソフトの仕組み。今回は Mac の上の Parallels Desktop で Windows 11 を動かした。
- **netstat**: 通信の口と相手を一覧するコマンド。`-ano` を付けると、プログラムの番号（pid）も出る。
- **sandbox-exec**: macOS に入っているコマンド。決めたルール（書き込みや通信の許可）の中でプログラムを動かす。Apple は非推奨としているが、macOS 27 でも動いた。
- **localhost / 127.0.0.1**: 自分の PC 自身を指す名前と番号。ここへの通信は PC の中だけで行き来する。
- **ポート**: 1 台の PC の中で通信の出入り口を分ける番号。Ollama は既定で 11434 番を使う。
- **API**: プログラムからソフトを使うための窓口。Ollama は HTTP で受け付ける。
- **lsof**: 動いているプログラムが使っているファイルや通信を一覧するコマンド。
- **LISTEN（LISTENING）**: 通信を受けるために口を開けて待っている状態。127.0.0.1 で LISTEN している口は、自分の PC の中からだけ受ける。
- **子プロセス**: プログラムが自分で起動した別のプログラム。Ollama は、モデルを動かす llama-server を子プロセスとして起動する。
- **名前の解決**: ollama.com のような名前を、通信に使う IP アドレスに変えること。
- **終了コード**: コマンドが終わった時に返す数。0 は正常に終わったこと。
- **プロキシ（proxy）**: ほかのプログラムの通信を受け取って、代わりに相手へ送るソフト。
- **qwen2.5-coder:7b**: Ollama で使えるモデルの 1 つ。今回は、Mac ではダウンロード済みのものを、Windows では ollama pull でダウンロードしたものを使った。

---

この自宅サーバー・CI 基盤についての記事は、構築の経緯・設計・障害対応を、順次シリーズとして公開していきます。
興味のある方は、ぜひ「いいね」と記事の購読をお願いいたします。

そのほかの自社プロダクトは https://www.eln.ne.jp/products にまとめています。

## 筆者について

上原正吉。EarthLink Network Co., Ltd. 代表。AI社員に日々の業務を任せ、開発では人が逐一指示しなくても作業が進むHOOTL（Human Out Of The Loop）の仕組みを自社で実践しています。このブログでは、業務自動化と24時間自動開発のノウハウ、具体的な設定方法、日々の運用で見つかった問題と改善を共有します。

また、AIで業務や開発を組み替えたい会社・チーム向けに、AI活用のコンサルティングも受け付けています。ご相談は [www.eln.ne.jp](https://www.eln.ne.jp) からどうぞ。

---

**EarthLink Network** は、会社の全業務を AI で回すために、必要になったものを自社で作っています。いま作っているプロダクトの一覧と概要は、こちらにまとめています。

→ [EarthLink Network が自社でつくっている18のプロダクト](https://zenn.dev/chooser/articles/in-house-products)

会社と各プロダクトの詳細は、公式サイト [www.eln.ne.jp](https://www.eln.ne.jp) をご覧ください。
