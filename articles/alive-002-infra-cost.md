---
title: "AWS CDK が自動で作った NAT Gateway を外し、月 64 ドルの NAT コストを 0 ドルにした"
emoji: "📝"
type: "tech"
topics: ["AWS CDK", "Amazon ECS", "AWS Fargate", "NAT Gateway", "FinOps"]
published: true
---

<!-- このファイルは gen-publish.mjs が生成した発行用スケルトン。翻訳(海外媒体)は Claude が en.md 経由で行う。 -->
<!-- gen-publish:src-sha256=745f982f818b37dee0a97209f4fe30f4a6c3aaa687651fb3a7d846a57eeffe6e -->

上原正吉（EarthLink Network Co., Ltd. 代表）

<!-- TODO(Claude): この zenn 版は媒体トーン定義（/docs/platform-tone）に合わせてトーン・長さを調整する。方向性: 技術・実装重視。設計判断と数字を厚く。開発者向け。 以下は基となる本文。調整後にこのコメントを消す。 -->

# AWS CDK が自動で作った NAT Gateway を外し、月 64 ドルの NAT コストを 0 ドルにした

![AWS CDK が自動で作った NAT Gateway を外し、月 64 ドルの NAT コストを 0 ドルにした](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/alive-002/hero-ogp.png)

私たちのブラウザ監視の開発環境で、NAT Gateway のコストを、発見時の概算の月 64 ドルから 0 ドルに減らしました。この NAT Gateway は私たちが書いたものではなく、AWS CDK がデフォルトで作ったものです。task が止まっている時間も含めて、2 基が毎時間課金されていました。

この削減の結果と考え方は、以前の記事 [AWSの小さな課金を、100倍になった時を想像して下げた](https://zenn.dev/chooser/articles/series-002-infra-cost) の節の 1 つで短く書きました。この記事では、NAT Gateway がどういう時にできるか、何に使われているか、私たちの環境でどう使われていたか、どう外してコストを 0 ドルにしたかを順に書きます。

## 結論

- 原因: 書いた覚えのない NAT Gateway は、`ecs.Cluster` に `vpc` を渡さずに作った時に、CDK がデフォルトで AZ ごとに 1 基ずつ作るものです。private subnet の task の出口で、task が動かない時間も課金されます。
- 解決: 固定の送信元 IP が要らないなら、`natGateways: 0` の VPC と task ごとの public IPv4 に替えて NAT を外し、NAT のコストを 0 ドルにします。
- 結果: 私たちの環境では 2 基で月 64 ドル（発見時の概算）だった NAT のコストが、削除の翌日から 1 日 0 ドルになりました。代わりの public IPv4 は月約 0.07 ドルの見積もりです。
- 再発防止: CDK の test に `resourceCountIs("AWS::EC2::NatGateway", 0)` を書き、NAT が戻る変更を CI で止めます。

## NAT Gateway はどういう時にできるか

私たちのコードには、NAT Gateway を書いた行が 1 つもありませんでした。cluster は名前だけを指定して作っていました。

```ts
// 削減前（cluster に VPC を渡していない）
this.cluster = new ecs.Cluster(this, "BrowserCluster", {
  clusterName: `${envName}-browser`,
});
```

`ecs.Cluster` は `vpc` を省くと、VPC を自分で作ります。その VPC は 2 つの AZ に public subnet と private subnet を持ち、`ec2.Vpc` のデフォルトで AZ ごとに NAT Gateway を 1 基置きます。これで 2 基です。ドキュメントにあるデフォルトの動きです。

`ec2.Vpc` のデフォルトが AZ ごとに 1 基なので、VPC を自分で書く時も、private subnet を持たせるなら `natGateways` の数を明示します。何が作られるかは、`new ecs.Cluster(...)` の 3 行からは読み取れません。`cdk synth` で合成した template か、AWS 上のリソースの一覧で確かめます。

## NAT Gateway は何に使われているか

NAT Gateway は、private subnet の中のサーバーがインターネットへ出る時の出口です。private subnet は外から直接つながらない subnet で、中のサーバーは public IP を持ちません。外へ出る通信は NAT Gateway を通り、NAT Gateway に付いた Elastic IP を送信元にして出ていきます。送信元の IP が 1 つに決まるので、相手の許可リストに IP を登録する使い方ができます。

私たちの環境では、ブラウザ監視の task がこの出口を使っていました。監視は、Web サイトをブラウザで開いてログインやクリックをたどるものです。Playwright を入れた Fargate の task を確認の時刻に 1 件ずつ起動し、操作を終えたら止めます。task は 2 つの private subnet に置かれ、public IP を付ける設定は無効でした。外部の URL へ出る道は NAT だけです。

## 私たちの環境での使われ方と月のコスト

task は確認の時刻にだけ動き、数十秒で止まります。常駐する service ではないので、監視を動かさなければ Fargate のコストはほとんど出ない作りです。一方の NAT Gateway は、置いているだけで時間あたりの料金がかかります。task が 1 回も動かない時間にも、2 基分の料金が毎時間かかっていました。

![監視の task は確認の時刻にだけ動き、NAT Gateway 2 基は 24 時間ずっと時間料金がかかることを示した図](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/alive-002/nat-fixed-cost.png)

月のコストの数字は 2 つあります。出し方が違うので、分けて書きます。

| 数字 | 出し方 |
|---|---|
| 月 64 ドル | 発見時に 1 基約 32 ドルと丸め、2 基分を足した概算 |
| 月 65.70 ドル | 当時の us-east-1 の時間単価 0.045 ドル × 730 時間 × 2 基 |

結論に書いた 64 ドルは、発見時の概算です。2 基を 1 か月まるごと動かした時の時間料金は、65.70 ドルの式で出ます。どちらも単価から出した見積もりの数字です。NAT Gateway には時間料金のほかに、通ったデータの量に応じた料金もかかります。「残したら毎月いくらか」の下限は単価の式で、「今いくら払っているか」は請求の行で見ます。

単価は region で変わります。東京（ap-northeast-1）は 1 時間 0.062 ドルなので、同じ式で 2 基なら月約 90 ドル、1 基なら月約 45 ドルです。自分の環境の region の単価で計算し直してください。

### どうやって見つけたか

NAT Gateway は、AWS 上のリソースの見直しで見つけました。`aws ec2 describe-nat-gateways` で一覧すると、ブラウザ監視専用の VPC に 2 基ありました。VPC の tag と CDK のパスを照らし、ほかの製品と共有しているリソースではなく、この監視の環境のものだと確かめました。そのうえで、上の CDK のコードと、請求の NAT Gateway の行をつなぎました。

請求の行が示すのは NAT Gateway の金額までで、どの VPC の、どの製品のための NAT かはリソースの一覧とコードで決まります。リソースとコードを先に見ていたので、この 2 基を消すと何が止まるかを、消す前に把握できました。請求の行から始める時も、リソースの一覧と CDK のコードまでたどってから、消す NAT を決めます。

![AWS 上のリソースの一覧で見つけた 2 基の NAT から、VPC を渡していない CDK のコード、請求の行と単価の式へつなぎ、natGateways 0 の VPC へ直すまでの流れの図](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/alive-002/trace-bill-to-source.png)

## 削減の 4 案を比べた

| 案 | 月のコスト | 任意の外部 URL | 固定の送信元 IP | 判断 |
|---|---:|---|---|---|
| NAT を 2 基のまま | 月約 66 ドル | 出られる | ある | 使っていない機能にコストを払い続ける |
| NAT を 1 基に減らす | 月約 33 ドル | 出られる | ある | コストが半分残り、1 つの AZ に頼る |
| VPC Endpoint に寄せる | endpoint ごと | 出られない | ない | AWS の service 向けの通信だけに使える |
| public subnet + task の public IP | task の実行中だけ | 出られる | ない | 当時の要件に合う |

表の月のコストは、私たちの環境の us-east-1 の時間単価 0.045 ドルで出しています。

VPC Endpoint は、コンテナの image の取得など、AWS の中の通信に使う出口です。利用者が登録する任意の公開 URL へは、インターネットへの出口が要ります。監視の相手は任意の公開 URL で、相手の許可リストに送信元 IP を登録する運用もしていませんでした。固定の送信元 IP を使わないなら、NAT を 1 基残す案は、要らないコストを半分残すだけです。

選んだのは public subnet と task ごとの public IPv4 です。変更を決めた時の見積もりでは、過去 30 日で 953 task、1 task 約 50 秒として、public IPv4 の料金は月約 0.07 ドルでした。

式は単純です。public IPv4 は 1 個 1 時間 0.005 ドルで、task が動いている間だけかかります。953 task × 約 50 秒は合わせて約 13 時間で、0.005 ドルを掛けると約 0.07 ドルです。NAT の 2 基には 1 か月で 1,460 時間分（730 時間 × 2 基）の料金がかかるのに対し、public IPv4 は task が動いた約 13 時間分だけです。料金の数え方が「置いている時間」から「動いた時間」に変わったことが、コストの差の元です。

この案で手放すものもあります。task ごとに IP が変わるので、送信元 IP を固定で求める監視先には NAT を使います。また public subnet に置くので、security group の受信の rule を空にしておくことが前提です。

## 削減したコード

VPC を明示し、NAT を 0 基にしました。subnet は public だけです。

```ts
// 削減後（NAT を置かない VPC を明示して cluster に渡す）
this.vpc = new ec2.Vpc(this, "BrowserVpc", {
  maxAzs: 2,
  natGateways: 0,
  subnetConfiguration: [
    { name: "public", subnetType: ec2.SubnetType.PUBLIC, cidrMask: 20 },
  ],
});

// 外へ出る通信だけを許し、受信の rule を持たない security group
this.securityGroup = new ec2.SecurityGroup(this, "BrowserWorkerSecurityGroup", {
  vpc: this.vpc,
  allowAllOutbound: true,
});

this.cluster = new ecs.Cluster(this, "BrowserCluster", {
  clusterName: `${envName}-browser`,
  vpc: this.vpc,
});
```

task を起動する側（`RunTaskCommand` に渡す引数の一部）では、public IP の割り当てをデフォルトで有効にしました。

```ts
networkConfiguration: {
  awsvpcConfiguration: {
    subnets: config.subnets,
    securityGroups: config.securityGroups,
    assignPublicIp: config.assignPublicIp ?? "ENABLED",
  },
},
```

NAT が戻った時にすぐ気づけるように、CDK の test に NAT の数を書きました。

```ts
import { Template } from "aws-cdk-lib/assertions";

// stack は監視の環境の stack（App と stack を作る行は省いています）
const template = Template.fromStack(stack);
template.resourceCountIs("AWS::EC2::VPC", 1);
template.resourceCountIs("AWS::EC2::NatGateway", 0);
template.resourceCountIs("AWS::EC2::InternetGateway", 1);
```

`resourceCountIs` は、合成した template の中のリソースの数を数えます。InternetGateway の 1 は、この stack の中の VPC が 1 つだけの時の数です。誰かが cluster から `vpc` を外すと、CDK が NAT を 2 基持つ VPC を作るので、この test が落ちます。コストのかかるリソースの数を test に書いておくと、コードのレビューで見落としやすい構成の変化を CI で止められます。

![private subnet から 2 基の NAT を通っていた削減前と、public subnet で task ごとに public IPv4 を持つ削減後を比べた図](https://raw.githubusercontent.com/EarthLinkNetwork/blog_public/main/images/alive-002/network-before-after.png)

## 削減の後に確かめたこと

template の差分が正しくても、task が外へ出られなければ監視は動きません。deploy の後に、次の順で確かめました。

1. **リソースの数**: 古い VPC、2 つの private subnet、2 基の NAT、2 つの Elastic IP が消え、`describe-nat-gateways` で使える状態の NAT が 0 件になりました。
2. **実 task の接続**: scheduler の時刻を待たずに確かめるため、既存の 10 step の監視を手で queue に入れ、queue に入れてから Fargate の task が起動して止まるまでを通しました。task は新しい public subnet で public IPv4 を持って起動し、外部の URL を開いて 10 step を最後まで進み、終了コード 0 で約 43 秒で止まりました。監視の結果は UP でした。worker の記録では結果は success、latency は 15,409 ミリ秒、通知の送信の失敗は 0 件でした。
3. **test**: 当時の変更で、基盤の test 327 件とブラウザの worker の test 348 件が通りました。
4. **コスト**: 後日、1 日ごとのコストを見直すと、アカウント全体の NAT の項目（時間料金とデータ処理の料金）は削除の前の 2 日まで残り、削除の翌日からは 0 ドルでした。

4 つ目は、見る場所を選びます。月の途中の Cost Explorer には、その月のうち削除までの日のコストが「NAT Gateway」の行として残ります（私たちの場合は月の初めの 2 日分）。この行の金額は、削除までに使った分です。リソースが消えたかはリソースの一覧で、コストが止まったかは 1 日ごとのコストで見ます。

## NAT を外す前に確かめること

同じ直し方が合うかは、Fargate の task の使い方で決まります。外す前に、次の順で確かめます。

1. 請求の NAT Gateway の行を、VPC・subnet・route・task まで結び付ける。
2. 固定の送信元 IP、private subnet、閉じたネットワークへの接続が要件にあるか書き出す。
3. NAT を 0 基・1 基・AZ ごとにした時の、AZ が止まった時の影響と月のコストを比べる。
4. AWS の service 向けの通信と、任意のインターネット向けの通信を分ける。
5. public IP にするなら、受信の rule・task の動く時間・image と秘密の扱いを確かめる。
6. template の差分に加えて、実 task から相手の URL に接続して確かめる。
7. 変更の後に、リソースの数と 1 日ごとのコストを見直す。

固定の IP を求める監視先があるなら、NAT を残すのが正しい選択です。長く動く task が大量にあるなら、public IPv4 の料金も計算し直します。public subnet に替えるかは、固定の IP が要るか・受信の rule・task の数と動く時間で決めます。私たちの監視は 2 基の NAT が持つ固定の IP を使っていなかったので、NAT を外して、NAT のコストを 0 ドルにしました。

## 用語

- **AWS CDK**: AWS の構成を TypeScript などのコードで書き、CloudFormation の template に変換して deploy する開発キット。
- **VPC**: AWS の中に作る自分専用のネットワーク。中を subnet に分ける。
- **public subnet / private subnet**: インターネットへ直接出入りできる subnet と、できない subnet。private から外へ出るには NAT Gateway などの出口が要る。
- **NAT Gateway**: private subnet のサーバーがインターネットへ出る時の出口。置いているだけで時間あたりの料金がかかる。
- **Elastic IP**: AWS で同じ public IPv4 アドレスを持ち続けるための仕組み。NAT Gateway の送信元の IP になる。
- **Availability Zone（AZ）**: AWS の 1 つの地域の中で、建物ごとに分かれた区画。
- **ECS / Fargate**: コンテナを動かす AWS の仕組みと、サーバーを用意せずにコンテナを動かす実行の方式。

この記事のブラウザ監視は、私たちの稼働監視サービス alive365 の機能です。

## 筆者について

上原正吉（EarthLink Network Co., Ltd. 代表）

