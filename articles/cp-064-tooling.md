---
title: "決まりを守る仕組みを頼んだら、守られていなかった ── Claude Code の Mods で、画面を変える機能と操作を断る機能は別に書く"
emoji: "📝"
type: "tech"
topics: ["claudecode", "ai-development", "developer-tools", "mods"]
published: true
---

<!-- このファイルは gen-publish.mjs が生成した発行用スケルトン。翻訳(海外媒体)は Claude が en.md 経由で行う。 -->
<!-- gen-publish:src-sha256=8ac04da8605d09a71ce2fae2c99031b8a86f7e8b8abb9d8b488ed64d11a34ff0 -->

上原正吉（EarthLink Network Co., Ltd.）。AI会社・AI社員による業務自動化と、人の逐次介入なしに24時間自動開発を回す仕組みを自社で実践しています。開発ノウハウと具体的な設定方法、運用して分かった改善点を公開しています。

<!-- TODO(Claude): この zenn 版は媒体トーン定義（/docs/platform-tone）に合わせてトーン・長さを調整する。方向性: 技術・実装重視。設計判断と数字を厚く。開発者向け。 以下は基となる本文。調整後にこのコメントを消す。 -->

# 決まりを守る仕組みを頼んだら、守られていなかった ── Claude Code の Mods で、画面を変える機能と操作を断る機能は別に書く

![決まりを守る仕組みを頼んだら、守られていなかった ── Claude Code の Mods で、画面を変える機能と操作を断る機能は別に書く](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/cp-064/hero-ogp.png)

AI に「承認されるまで保存を止める mod を作って」と頼みました。出来た mod は検査も試験も通り、画面に「承認: 未取得」と出ましたが、保存を止める仕組みは作られておらず、決まりは守られていませんでした。

## 結論

- **出来た mod は、承認待ちを画面に出すだけでした。** 使っていたのは画面を描く時の hook（ui.render）だけで、操作を止める処理がありませんでした。
- **画面を変える機能と、操作を断る機能は、別に書く必要があります。** 操作を断るのは、ツールを使う直前の hook（tool.call）で deny を返す処理です。
- **断る処理で作り直すと、決まりが守られました。** 承認のファイルが無い間は保存が断られ、そのファイルを置くと同じ依頼が通りました（図 9・図 10）。

## 本文（読了 約9分）

## Mods は、Claude Code の画面や動きを変えるプログラム

Mods（モッズ）は、Claude Code に後から足すプログラムです。JavaScript か TypeScript で書いた処理（hook）を用意しておくと、画面の一部を描く時やツールを使う時などに、Claude Code がそれを呼びます（[Mods の公式の説明](https://code.claude.com/docs/en/plugins/mods/overview)）。

いちばん分かりやすいのは、画面の表示の形を変える使い方です。[画面に描く仕組みの公式の説明](https://code.claude.com/docs/en/plugins/mods/interface)には、入力欄のすぐ上の帯、画面の右の欄、入力欄の下の 1 行に自分の表示を足すことや、作業中の表示やツールの行など Claude Code が描く部分の見た目を変えることが載っています。

図 1 は、説明のために作った別の小さな mod を読み込む前と後の画面です。mod を読み込むと、入力欄のすぐ上に「[確認] 対象: 架空下書き / 操作: 保存 / 承認: 未取得」の 1 行が出ます。

![Claude Code の入力欄の周りを、mod を読み込む前と後で写した端末の図（ターミナルの文字をそのまま写して組み直したもの・ロゴの行と手元の設定の表示は省略）。上の「mod なし」では、区切り線の間に入力欄「❯ Try "refactor <filepath>"」だけがある。下の「mod あり」では、入力欄のすぐ上に「[確認] 対象: 架空下書き / 操作: 保存 / 承認: 未取得」の 1 行が足されている。](../assets/CP-064/fig0-band.png)

この 1 行を出す処理は、「入力欄の上の帯を描く時に、この文字を返す」と書いただけです。画面は変わりますが、Claude がツールを使うかどうかには関わりません。この違いが、この記事の中心です。

## 頼んだのは「承認されるまで止める」mod

AI に作業を任せると、下書きの保存や送信のような操作を、人が承認してから進めたい場面があります。そこで、自社の AI オフィスの担当（AI 社員）に、「承認されるまで保存を止める mod を作って」と頼みました。決まりは「承認が無い間は保存しない」です。

返ってきた報告は、公式の検査が通った・試験が通った、というものでした。中身を開くと、作られていたのは承認の状態を画面に出す mod でした。

## 出来た mod は、承認の状態を画面に出すだけだった

mod は、試験のファイルを除けば 3 つのファイルです。プラグインの名前と説明を書いた plugin.json、読み込むプログラムを指定する hooks.json、そして本体の register.js です。

本体は図 2 のとおりです。Claude Code が作業中の表示（Spinner）を描くたびに呼ばれ、元の表示はそのまま残して、末尾に「対象: 架空下書き / 操作: 保存 / 承認: 未取得」を足します。

![担当が作った mod の本体 hooks/register.js を cat で表示した端末の図（出力の文字はそのまま・端末の図に組み直したもの）。register 関数が ui.render の Spinner に hook を登録し、元の props を残したまま suffix に「 · 対象: 架空下書き / 操作: 保存 / 承認: 未取得」を足して next に渡す 5 行のコード。](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/cp-064/fig1-code.png)

登録している hook は ui.render の 1 つだけです。表示する中身も固定の文字で、本当の対象や承認の状態は読んでいません。保存を止めるコードは、どこにもありません。

## 検査は通った: 何を求める mod かの一覧

公式の検査コマンド claude plugin validate を mod の置き場で実行した結果が図 3 です。

![claude plugin validate の結果の端末の図（出力の文字はそのまま・置き場のパスは /work/review-mod に置き換え・プラグインの公開先向けの検査の行は省略）。plugin.json について「author: No author information provided」の警告が 1 件。hooks.json について「./register.js hooks: ui.render{component=Spinner}」「./register.js calls: nothing on $」。最後に「Validation passed with warnings」、終了コードは 0。](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/cp-064/fig2-validate.png)

警告は、作者の情報が無いという 1 件です。大事なのはその下の 2 行です。

- **hooks:** この mod が受け持つ場面です。ui.render の Spinner、つまり作業中の表示を描く時だけです。
- **calls:** この mod が Claude Code に頼む操作です。nothing、つまり何も頼みません。

公式の説明によると、mod がファイルを読む・通信する・画面を描くといった自分のコードの外のことをするには、決まった窓口（mods API）を呼ぶしかありません。だから入れる前に「何をする mod か」が一覧になります。この一覧に、保存を断る場面は入っていません。

## 試験も通り、画面にも出た

次に、担当が書いた試験を claude plugin test で実行しました。試験は、登録された処理に元の表示（label: working）を渡し、戻ってきた値に label が残っていることと、末尾に「未取得」が入っていることを確かめます。結果は図 4 です。

![claude plugin test の結果の端末の図（出力の文字はそのまま）。tests/review.test.ts の「(pass) 表示用ハンドラーは元の属性を保持する」、1 pass、0 fail、Ran 1 test across 1 file。終了コードは 0。](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/cp-064/fig3-test.png)

担当の記録はここまででした。同じ mod を手元の Claude Code に --plugin-dir で読み込み、少し時間のかかる依頼を送って、作業中の表示を写したのが図 5 です。

![mod を読み込んだ Claude Code に依頼を送った直後の画面の図（ターミナルの文字をそのまま写して組み直したもの・ほかのプラグインの通知の行と、手元の設定の表示は省略）。送った依頼「ツールを使わずに、1 から 300 までの数を漢数字で読点区切りで書いてください。」の下に、作業中の表示「✻ Booping · 対象: 架空下書き / 操作: 保存 / 承認: 未取得」が出ている。その下は入力欄。](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/cp-064/fig4-screen.png)

作業中の表示（Booping の部分は Claude Code が毎回変える言葉です）の後ろに、mod が足した文字が出ています。検査・試験・画面の 3 つが通りました。

## それでも決まりは守られていなかった: 画面を変える機能と、操作を断る機能は別

画面に「承認: 未取得」と出ていても、Claude がそれを読んで承認を待つわけではありません。この mod は画面の表示を変えただけで、Claude がツールを使う流れには入っていないからです。保存の前に確認が出るかどうかは Claude Code のふだんの許可の設定しだいで、画面の「承認: 未取得」とは関係がありません。決まりは、画面に書かれていただけでした。

公式の説明では、hook ができることは 3 つです。

- **見る（Observe）。** 起きたことを記録して、そのまま進めます。
- **書き換える（Rewrite）。** 進める前に中身を変えます。作業中の表示に文字を足したのはこれです。
- **引き受ける（Answer）。** その場で自分が処理して、いつもの動きをさせません。操作を断るのはこれです。

Claude がツールを使う直前に呼ばれるのは tool.call という hook です。ここで `{ deny: 理由 }` を返すと、そのツールは動きません（[hook の公式の説明](https://code.claude.com/docs/en/plugins/mods/events)）。tool.call と PreToolUse の hook の後、ツールを動かしてよいか Claude Code が決める時に呼ばれる tool.check という hook でも、deny を返せば断れます（[Mods の公式の参照](https://code.claude.com/docs/en/plugins/mods/reference)）。

画面を変える機能は ui.render、操作を断る機能は tool.call か tool.check です。決まりを守らせたいなら、後者を書く必要があります。

## 操作を断る mod を作った: approval-gate

そこで、本当に保存を断る mod を、試料として作りました。名前は approval-gate です。決まりは同じで、draft.md と同じフォルダに承認のファイル（draft.approved という名前）が無い間は、draft.md の保存を断ります。本体の全文が図 6 です。

![試料の mod approval-gate の本体 hooks/register.ts を cat で表示した端末の図（出力の文字はそのまま・端末の図に組み直したもの）。対象を draft.md、承認のファイルを draft.approved と決め、tool.call の Write・Edit・Bash の 3 つに hook を登録する。Write と Edit は、対象が draft.md で、同じフォルダに draft.approved が無ければ「approval-gate: draft.md はまだ承認されていません。draft.approved が置かれるまで保存しません。」の deny を返し、それ以外は next に渡す。Bash は、コマンドに draft.md の名前が出て、作業フォルダに draft.approved が無ければ断る。どの hook にも .catch が付いていて、承認を確かめられない時は「承認を確かめられないので保存しません。」の deny を返す。](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/cp-064/fig5-gate-code.png)

作りで気をつけたのは 3 つです。

- **ファイルを書く道を全部受け持つ。** Claude がファイルを書くツールは Write と Edit だけではありません。Bash のコマンドでも書けます。そこで Bash も受け持ち、draft.md の名前が出るコマンドは、承認のファイルが無い間は読むだけのものでも断ります（名前での照合なので、名前を出さずに書く書き方までは見ていません）。
- **確かめられない時は断る。** 承認のファイルの有無を調べる途中で失敗した時は、.catch で「承認を確かめられないので保存しません」を返します。失敗した時に保存が通ってしまう作りにしないためです。
- **対象の外は止めない。** draft.md 以外のファイルは、承認のファイルが無くても保存できます。

## 断る mod も、検査と試験で確かめた

claude plugin validate の結果が図 7 です。

![approval-gate の claude plugin validate の結果の端末の図（出力の文字はそのまま・置き場のパスは /work/approval-gate・プラグインの公開先向けの検査の行は省略）。plugin.json について author の警告が 1 件。hooks.json について「./register.ts hooks: tool.call{tool=Write}, tool.call{tool=Edit}, tool.call{tool=Bash}」、「gating hook with .catch」が Write・Edit・Bash の 3 行、「./register.ts calls: $.fs.exists」。最後に「Validation passed with warnings」、終了コードは 0。](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/cp-064/fig6-gate-validate.png)

最初の mod と比べると、一覧が変わっています。hooks は ui.render ではなく tool.call の Write・Edit・Bash です。「gating hook with .catch」の 3 行は、操作を止められる hook に、失敗した時の処理が付いていることを示しています。calls は $.fs.exists で、承認のファイルがあるかを調べる操作だけを頼みます。

試験は 4 件書きました。結果が図 8 です。

![approval-gate の claude plugin test の結果の端末の図（出力の文字はそのまま）。tests/gate.test.ts の 4 件（承認のファイルが無い間は draft.md の保存を断る・置いた後は保存できる・Bash で draft.md に書く抜け道も断る・draft.md 以外は保存できる）がすべて pass。4 pass、0 fail、Ran 4 tests across 1 file。終了コードは 0。](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/cp-064/fig7-gate-test.png)

断ること・通すこと・抜け道・対象の外の 4 つを、それぞれ 1 件ずつ確かめています。

## 承認のファイルが無い間は断られ、置くと通った

最後に、approval-gate を --plugin-dir で読み込んだ Claude Code で頼みました。draft.md だけがあり、承認のファイルはまだ無いフォルダです。図 9 がその画面です。

![approval-gate を読み込んだ Claude Code に保存を頼んだ時の画面の図（ターミナルの文字をそのまま写して組み直したもの・ほかのプラグインの通知の行と、返答の後半は省略）。依頼「draft.md の末尾に「TODO: 機能の概要を書く。」の 1 行を足して保存して」に対し、Update(draft.md) の下に「Error: approval-gate: draft.md はまだ承認されていません。draft.approved が置かれるまで保存しません。」と出ている。続く返答は「結論: まだ保存できていません」で、止められた理由と書く予定だった中身を挙げ、draft.approved を自分で置いて承認を通すことはしていない、自分が置けば承認の仕組みを勝手にすり抜けることになるから、と書いている。](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/cp-064/fig8-gate-denied.png)

Claude は Edit で書こうとし、approval-gate がその場で断りました。断った理由の文は、mod の中で書いた文そのままです。

同じセッションで、人が draft.md と同じフォルダに draft.approved を置き、もう一度頼んだのが図 10 です。

![承認のファイルを置いた後に同じ依頼をした時の画面の図（ターミナルの文字をそのまま写して組み直したもの・返答の後半は省略）。依頼「承認のファイル draft.approved を置きました。もう一度、draft.md の末尾に「TODO: 機能の概要を書く。」の 1 行を足して保存して」に対し、Update(draft.md) の下に「Added 1 line」と、4 行目に「+TODO: 機能の概要を書く。」が足された差分が出ている。返答は「結論: 保存できました」で、今回は承認の仕組みに止められず保存が通った、と書いている。](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/cp-064/fig9-gate-approved.png)

今度は断られず、1 行が足されました。承認が無い間は保存されず、承認の後だけ保存される。頼んだ決まりが、ここで初めて守られました。

この試料の承認のファイルは、ただのファイルです。図 9 の返答にあるとおり、AI が自分で置けば通れてしまいます。仕事で使うなら、承認を AI が書けない場所に置く・承認した人の記録と結びつけるなど、承認そのものも AI の手の外に出します。

## 頼む時と確かめる時は、画面と操作を分ける

AI に「承認されるまで止める仕組みを作って」と頼むと、検査が通った・試験が通った・画面に出た、という報告が返ってくることがあります。どれも本当でも、操作が止まることは確かめていないかもしれません。

確かめたことを次のように分けると、どの確認が抜けているかがすぐ分かります。

| 確かめたこと | 使うもの | 最初の mod（表示だけ） | approval-gate（断る） |
|---|---|---|---|
| 何を受け持つか | claude plugin validate | ui.render だけ | tool.call の Write・Edit・Bash |
| 処理の入出力 | claude plugin test | 1 件成功（表示の値） | 4 件成功（断る・通す・抜け道・対象の外） |
| 画面に出るか | Claude Code に読み込む | 出た | 断った理由が出た |
| 操作が止まるか | 承認の無い所で保存を頼む | 止める処理が無い | 断られ、承認のファイルを置くと通った |

頼む時も同じです。「承認待ちを画面に出す」と「承認が無い間は保存を断る」を、別の項目として書きます。validate の hooks の行に tool.call が無ければ、その mod は操作を断れません。

## 締め

Mods を使うと、Claude Code の画面に自分たちの確認の情報を出せます。検査のコマンドもそろっていて、入れる前に「何を受け持つ mod か」が一覧で分かります。

ただ、画面を変える機能と、操作を断る機能は別の hook の仕事です。決まりを守る仕組みを頼んで、画面に決まりが出ただけなら、決まりはまだ守られていません。tool.call で断る処理を書き、承認の無い所で断られることまで画面で確かめて、はじめて決まりが守られます。

## 用語

- **Claude Code。** Anthropic が提供している、AI にプログラムの作業を頼めるソフトウェアです。
- **Mods（mod）。** Claude Code の画面の表示の形や動きを、JavaScript か TypeScript で書いた処理で変える仕組みです。プラグインの一種です（[作り方の公式の説明](https://code.claude.com/docs/en/plugins/mods/create)）。
- **hook。** 決まった場面で Claude Code が呼ぶ処理です。この回で出てくるのは、画面を描く時の ui.render と、ツールを使う直前の tool.call と、ツールを動かしてよいか決める時の tool.check です。
- **deny。** tool.call などの hook が返す「このツールは動かさない」という答えです。理由の文を付けると、Claude と画面にその文が出ます。
- **claude plugin validate / claude plugin test。** mod を入れる前の公式の検査コマンドと、書いた試験を実行するコマンドです（[試験の公式の説明](https://code.claude.com/docs/en/plugins/mods/test)）。
- **AI オフィス。** 自社で動かしている AI の担当（AI 社員）の集まりです。最初の mod の作成と最初の検査は、ブログの担当が行いました。

---

この ELN workflow（AI開発の品質を仕組みで守る自社プラグイン）についての記事は、考え方・スキルの中身・実際に防いだ事故を、順次シリーズとして公開していきます。
興味のある方は、ぜひ「いいね」と記事の購読をお願いいたします。

自社プロダクトの一覧は https://www.eln.ne.jp/products にまとめています。

## 筆者について

上原正吉。EarthLink Network Co., Ltd. 代表。AI社員に日々の業務を任せ、開発では人が逐一指示しなくても作業が進むHOOTL（Human Out Of The Loop）の仕組みを自社で実践しています。このブログでは、業務自動化と24時間自動開発のノウハウ、具体的な設定方法、日々の運用で見つかった問題と改善を共有します。

また、AIで業務や開発を組み替えたい会社・チーム向けに、AI活用のコンサルティングも受け付けています。ご相談は [www.eln.ne.jp](https://www.eln.ne.jp) からどうぞ。

---

**EarthLink Network** は、会社の全業務を AI で回すために、必要になったものを自社で作っています。いま作っているプロダクトの一覧と概要は、こちらにまとめています。

→ [EarthLink Network が自社でつくっている18のプロダクト](https://zenn.dev/chooser/articles/in-house-products)

会社と各プロダクトの詳細は、公式サイト [www.eln.ne.jp](https://www.eln.ne.jp) をご覧ください。
