---
title: "必要なファイルだけ取り出しコストを削減する ── 3.39 GB が 10 MB に"
emoji: "📝"
type: "tech"
topics: ["ai", "aiエージェント", "git", "開発基盤"]
published: false
---

<!-- このファイルは gen-publish.mjs が生成した発行用スケルトン。翻訳(海外媒体)は Claude が en.md 経由で行う。 -->
<!-- gen-publish:src-sha256=a2c2313b77d455c6fabb2737951c2c85a6f61703ddd7f13e8f3a5d829c189f4b -->

上原正吉（EarthLink Network Co., Ltd.）。AI会社・AI社員による業務自動化と、人の逐次介入なしに24時間自動開発を回す仕組みを自社で実践しています。開発ノウハウと具体的な設定方法、運用して分かった改善点を公開しています。

<!-- TODO(Claude): この zenn 版は媒体トーン定義（/docs/platform-tone）に合わせてトーン・長さを調整する。方向性: 技術・実装重視。設計判断と数字を厚く。開発者向け。 以下は基となる本文。調整後にこのコメントを消す。 -->

# 必要なファイルだけ取り出しコストを削減する ── 3.39 GB が 10 MB に

![必要なファイルだけ取り出しコストを削減する ── 3.39 GB が 10 MB に](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/lc-080/hero-ogp.png)

複数の Claude などの AI エージェントに同時に作業してもらう時は、branch を切り替えるのではなく、worktree で作業場所を分けるのが普通だと思います（branch だけだと作業場所が 1 つで、エージェント同士が取り合います）。ただ worktree は、何も指定しなければ全ファイルを取り出すので、並行する job の数だけ、リポジトリの全ファイルの大きさのディスクを使います。

## 結論

- **worktree で作業場所を分ける目的は、全部を取り出さなくても保てます。** 作業場所が分かれていれば、取り出すファイルが少なくても、エージェント同士はファイルを取り合いません。
- **取り出す物が前もって分かる仕事ほど効きます。** このブログの記事の仕事に要る物だけなら、リポジトリ全体の 3.39 GB が 10.0 MB（約 1/347）になりました。
- **何を読むか前もって分からない仕事では、まず構造の整理が先です。** 触る場所がフォルダで分かれていれば、取り出す範囲を決められます。

## 本文（読了 約 3 分）

## 全部が取り出される理由

要るファイルだけを取り出す指定（sparse-checkout）は、git の既定ではありません。`git worktree add` は、使う側が指定しない限り、リポジトリの全ファイルを取り出します。

指定しなければ、AI に作業場所を渡す仕組みでも全部が取り出されます。たとえば、社内で AI に開発を渡す仕組み local-commander は job ごとに `git worktree add` で作業場所を作るので（全体像は[以前の記事](https://zenn.dev/chooser/articles/run-ai-subscription-24h)）、並行する job の数だけ、リポジトリ全体を取り出した作業場所ができます。

![ターミナルの画面。local-commander の src/executor/worktree.ts を grep -nE '"clone", "--mirror"|"worktree", "add"' で検索した出力。372・389・398 行目に "worktree", "add" の呼び出しが 3 つ、1161 行目に "clone", "--mirror" の呼び出しがある。sparse-checkout の指定は無い。](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/lc-080/3-worktree.png)

このブログのリポジトリは記事の画像も同じ場所に置いているので、全部を取り出すと 13,930 ファイル・3.39 GB になります。

## 要るファイルだけを取り出す手順

3 つのコマンドで作ります。

```bash
git worktree add --no-checkout -b <branch> <dir> origin/main
git -C <dir> sparse-checkout set --no-cone <要るファイル>...
git -C <dir> checkout
```

`--no-checkout` で、ファイルをまだ取り出さずに worktree だけを作ります。次に `sparse-checkout set` で取り出すファイルを指定し、最後の `checkout` で、指定したファイルだけが取り出されます。`--no-cone` は、フォルダだけでなく `/*.md` のようなファイルの形でも指定できるようにする指定です。フォルダ単位で足りる時は、`--no-cone` を付けない既定の形（cone）の方が git の勧める形で、一番上の階のファイル（CLAUDE.md など）も自動で取り出されます。`--no-cone` の時は、AI エージェントが読む CLAUDE.md なども指定に入れます。

このブログの記事の仕事なら、取り出すのは記事・記事の画像・公開先ごとの原稿の 3 つです。

```bash
git -C <dir> sparse-checkout set --no-cone \
  /content/articles/LC-080.md /content/assets/LC-080/ /content/publish/LC-080/
```

![ターミナルの画面。git worktree add --no-checkout で worktree を作り、git -C job sparse-checkout set --no-cone /content/articles/LC-080.md /content/assets/LC-080/ /content/publish/LC-080/、git -C job checkout を流すと、取り出されたファイルは 29。sparse-checkout list には /content/articles/LC-080.md・/content/assets/LC-080/・/content/publish/LC-080/ の 3 行が出る。](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/lc-080/2-howto.png)

## 試した結果

同じ commit で、リポジトリ全体と、記事の仕事に要る物だけを取り出した worktree を比べました。大きさは、同じ commit のファイルの大きさの合計です。

- **リポジトリ全体**: 13,930 ファイル・3.39 GB です。
- **記事の仕事に要る物（記事・画像・原稿）**: 29 ファイル・10.0 MB です。worktree の用意は 0.13 秒でした。
- **記事 1 件だけ**: 1 ファイル・22.2 KB です。

記事の仕事に要る物だけなら、リポジトリ全体の約 1/347 です。worktree 同士は git の履歴（objects）を共有しているので、減るのは worktree ごとに取り出すファイルの分です。

![ターミナルの画面。bash sparse-trial.sh の出力。基点 2891bf227。全部（リポジトリ全体）13930 ファイル 3.39 GB。記事 1 件だけ 1 ファイル 22.2 KB。記事の仕事に要る物（記事・画像・原稿）の用意 29 ファイル 10.0 MB 0.13 秒 全部の 1/347。](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/lc-080/1-trial.png)

## 足りない時は後から取り出せる

足りないファイルは `git sparse-checkout add <取り出すファイル>` で後から取り出せます。

## 向く物・向かない物

ブログの記事のように、1 件ずつフォルダが分かれている物には特に効きます。記事の ID が決まれば、取り出すファイルも決まるからです。

プログラムのコードでも、階層がきちんと分かれていれば（DDD のようにドメインごとに分かれ、触る場所が分かる）非常に有効です。整理されていないと、AI がどこを読むか前もって分からないので、この節約はあまり役に立たないかもしれません。その場合は、取り出す範囲を決める前に、まず構造の整理が先です。

## まとめ

worktree で作業場所を分けるのは、エージェント同士が同じファイルを取り合わないためです。この目的は、全部を取り出さなくても保てます。取り出す物が前もって分かる仕事なら、worktree を作る時の 3 つのコマンドで始められます。

## 用語

- **worktree**: 1 つのリポジトリから、別の作業場所としてファイルを取り出す git の機能です。
- **branch**: 変更の流れを分けるための git の名前です。branch を切り替えても、作業場所は 1 つのままです。
- **sparse-checkout**: リポジトリの一部のファイルだけを取り出す git の機能です。
- **commit**: ある時点のファイルの状態を記録したものです。
- **job**: AI エージェントに渡す 1 回分の仕事です。
- **原稿**: このブログで、公開先（会社ブログ・Zenn など）ごとに書き出した記事のファイルです。
- **DDD**: ドメイン駆動設計。業務の領域（ドメイン）ごとにコードを分けて組み立てる設計の考え方です。

---

このシリーズでは、AI エージェントや LLM の使い方で増える AI コストを、実測の数字をもとに 1 つずつ抑えていきます。
興味のある方は、ぜひ「いいね」と記事の購読をお願いいたします。

自社プロダクトは https://www.eln.ne.jp/products にまとめています。

## 筆者について

上原正吉。EarthLink Network Co., Ltd. 代表。AI社員に日々の業務を任せ、開発では人が逐一指示しなくても作業が進むHOOTL（Human Out Of The Loop）の仕組みを自社で実践しています。このブログでは、業務自動化と24時間自動開発のノウハウ、具体的な設定方法、日々の運用で見つかった問題と改善を共有します。

また、AIで業務や開発を組み替えたい会社・チーム向けに、AI活用のコンサルティングも受け付けています。ご相談は [www.eln.ne.jp](https://www.eln.ne.jp) からどうぞ。

---

**EarthLink Network** は、会社の全業務を AI で回すために、必要になったものを自社で作っています。いま作っているプロダクトの一覧と概要は、こちらにまとめています。

→ [EarthLink Network が自社でつくっている18のプロダクト](https://zenn.dev/chooser/articles/in-house-products)

会社と各プロダクトの詳細は、公式サイト [www.eln.ne.jp](https://www.eln.ne.jp) をご覧ください。
