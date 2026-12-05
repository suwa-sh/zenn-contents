---
title: "Software Factoryの仕組みを比べる"
emoji: "🏭"
type: "idea"
topics: ["ClaudeCode", "GitHub", "AI"]
published: false
---

Marc Köhlbrugge さんは自分の開発工程を Claude に図示させ、ほかの人にも共有を呼びかけました。元投稿と返信にある6人の工程に、引用投稿で紹介された試用向けの構成を加え、AI の作業環境と人が判断する場面を比較します。[元投稿と図](https://x.com/marckohlbrugge/status/2128590853317026109)

![作業環境、全件レビュー、条件付きマージとスマホへの通知の比較](/images/software-factory-thread-variatio_20261204/overview.png)

## Software factory とは

ここでいう software factory は、変更の依頼を受け取り、AI が作業し、人が判断し、変更を届けるまでの仕組みです。同じテストに通った PR（プルリクエスト）でも、Steven Irby さんは全件を自分でレビューしてマージします。Jankees さんは、影響が広い変更や元に戻しにくい変更のマージを自分で引き受け、承認と検査を通った通常の PR のマージを自動化しています。

## 7例の特徴

図を追うときは「AI がどんな環境・分担で作業するか」「どの判断が人に戻るか」の2列を見ると、似た形の図でも運用の違いが見えてきます。

| 投稿者・関係 | AI の作業環境・分担 | 人が引き受ける判断・操作 |
|---|---|---|
| [Marc Köhlbrugge](https://x.com/marckohlbrugge/status/2128590853317026109)・元投稿 | 課題を受け取った Claude Code のセッション | 請求、認証、利用者へのメール、データ損失に関わる変更を承認 |
| [Jankees](https://x.com/jankeesvw/status/2128604789709647950)・返信 | 使い捨ての仮想マシン。PR にコメントが付くか検査が失敗すると、新しい環境で作業 | 影響が広い変更や元に戻しにくい変更は手でマージ。通常の PR は承認済み・検査成功・マージ可能なら、休日を除く平日9〜16時に自動マージ |
| [Steven Irby](https://x.com/StevenIrby/status/2128630604895842559)・返信 | 隔離環境で動く1ジョブ | 全 PR をレビューしてマージ。コメントで担当に差し戻す。棚上げ機能は実装予定 |
| [Chuck Blake](https://x.com/chuckblake/status/2128641306050380034)・返信 | Git の作業ディレクトリ（worktree）ごとに変更を実装 | 変更の範囲が定まらなければ質問に回答。検査済みの変更を自動マージする経路があり、デプロイは本人が担当 |
| [Dan Peguine](https://x.com/danpeguine/status/2128646329354113325)・返信 | 仕事を受け取り、実装担当に振り分ける5つのセッション | 署名・送信・支出・リリースで停止。判断に必要な情報をまとめたカードがスマホに届く |
| [Cameron Duff](https://x.com/Camerxnduff/status/2128650141179752639)・返信、本文のみ | 1台のマシンで複数の Grok を動かす | クレーンの運転席からスマホで危険を伴う案件の可否を決める |
| [Aaron Delasy](https://x.com/aarondelasy/status/2128617781490770252)・引用投稿で試用向けの構成を紹介 | 振り分け役が、課題対応・レビューなどの担当エージェントにつなぐ | 添付図には人の承認箇所の記載なし |

## 開発工程の構造

各投稿の原図に続く簡略図は、本文で取り上げた工程を抜き出したものです。

### Marc さんの工程の位置づけと出荷後の確認

![Marc Köhlbrugge さんの開発工程図。課題の受け付けから本番反映までの流れと、本人の判断を待つ箇所が描かれている。](/images/software-factory-thread-variatio_20261204/marc-software-factory.jpg)
*Marc Köhlbrugge さんが Claude で可視化した自身の開発工程。[原寸の図](https://pbs.twimg.com/media/HYpGB2VWsAAeDP-.jpg?name=orig) ／ [X の元投稿](https://x.com/marckohlbrugge/status/2128590853317026109)*

Marc さんの例では、顧客や監視サービスから届いた報告が作業の起点です。本番に出したあとにも、後日ログを確認する課題を作れます。出荷後の観察までが次の仕事につながります。

```mermaid
flowchart TD
  request["顧客や監視サービスからの報告"] --> issue["課題"]
  issue -->|本人が割り当てる| queue["Bridge の待ち行列"]
  follow -->|確認期日が来る| queue
  queue --> session["Claude Code"]
  session --> pr["PR"]
  pr --> prod["本番"]
  prod --> follow["後日確認する課題"]
```

### Jankees さんの作業環境の構成要素と修正の引き継ぎ

![WBSO.ai の工程図。課題ごとに仮想マシンを用意し、レビューを経てマージする。](/images/software-factory-thread-variatio_20261204/jankees.jpg)
*[原寸の図](https://pbs.twimg.com/media/HYpSxFjXQAAcltp.jpg?name=orig) ／ [X の返信](https://x.com/jankeesvw/status/2128604789709647950)*

原図の PR から仮想マシンへ戻る矢印に注目してください。Jankees さんの例では、PR にコメントが付いたり検査が失敗したりすると、新しい仮想マシンが続きを担当します。引き継ぎの中心にあるのは PR です。

```mermaid
flowchart LR
  pending["待機中の課題"] --> vm["使い捨ての仮想マシン"]
  vm --> pr["PR"]
  pr -->|コメント・検査失敗| next["新しい仮想マシン"]
  next --> pr
```

### Steven さんのレビューのパイプラインと質問への回答

![Build Lane の工程図。隔離環境で実装した変更を本人がレビューしてマージする。](/images/software-factory-thread-variatio_20261204/steven-irby.jpg)
*[原寸の図](https://pbs.twimg.com/media/HYpqCOOXwAEIPSp.jpg?name=orig) ／ [X の返信](https://x.com/StevenIrby/status/2128630604895842559)*

Steven さんの工程では、人が返す答えによって作業の行き先が変わります。質問への回答と再実行は実線で描かれています。本人が戻すまで課題への再着手を止める棚上げ機能には、実装予定を示す「NEXT」が付いています。

```mermaid
flowchart TD
  question["実装担当からの質問"] --> answer["ダッシュボードで回答"]
  answer --> retry["再実行"]
  question -.-> shelf["棚上げ（実装予定）"]
  pr["PR を人が読む"] --> merge["マージ"]
  pr --> comment["コメントで実装担当へ"]
```

### Chuck Blake さんはマージとデプロイを別の担当にする

![作業ディレクトリごとに実装を進め、検査後のマージと本人によるデプロイを分けた工程図。](/images/software-factory-thread-variatio_20261204/chuck-blake.jpg)
*[原寸の図](https://pbs.twimg.com/media/HYpz-kpXEAApqf1.jpg?name=orig) ／ [X の返信](https://x.com/chuckblake/status/2128641306050380034)*

原図では、検査済みの変更を取り込む「Verified merge」と、本番に届ける「Release and deploy」が別の段階です。前者を自動で進める経路でも、デプロイは Chuck さんが引き受けます。

```mermaid
flowchart TD
  checks["検査に通る"] --> merge["ランナーがマージ"]
  merge --> release["タグを push"]
  release --> deploy["本人がデプロイ"]
```

### Dan Peguine さんは取り消せない操作の前で判断する

![Button Box OS の工程図。担当セッションへの振り分けと、判断が必要なときのスマホ通知を示す。](/images/software-factory-thread-variatio_20261204/dan-peguine.jpg)
*[原寸の図](https://pbs.twimg.com/media/HYp4ZDpWMAAskNf.jpg?name=orig) ／ [X の返信](https://x.com/danpeguine/status/2128646329354113325)*

原図で人に判断が戻る条件は、操作を取り消せるかどうかです。署名・送信・支出・リリースでは作業が止まり、本人はスマホに届いたカードから返答できます。

```mermaid
flowchart TD
  task["次の操作"] -->|取り消せる| go["そのまま進める"]
  task -->|署名・送信・支出・リリース| card["判断カードをスマホに通知"]
  card --> reply["本人が回答"]
```

### Cameron Duff さんは運転席から可否を返す（本文のみ）

Cameron さんは、1台のマシンで複数の Grok を動かし、リスクのある案件をクレーンの運転席からスマホで承認すると説明しています。下図はその投稿文をもとにした要約です。[X の返信](https://x.com/Camerxnduff/status/2128650141179752639)

```mermaid
flowchart TD
  grok["1台のマシンで複数の Grok が作業"] --> risk["リスクのある案件が判断を待つ"]
  risk --> phone["本人がスマホで可否を返す"]
```

### Aaron Delasy さんの引用投稿は担当の分け方を示す

![引用投稿で紹介された構成図。中央の振り分け役から課題対応やレビューの担当につながる。](/images/software-factory-thread-variatio_20261204/aaron-delasy.jpg)
*[原寸の図](https://pbs.twimg.com/media/HYpREVFWAAA-jJN.jpg?name=orig) ／ [X の引用投稿](https://x.com/aarondelasy/status/2128617781490770252)*

試用向けの構成を紹介したこの図では、中央の Dispatcher が振り分け役です。左右の担当のうち、下図には課題対応と PR レビューの2役を抜き出しました。人がいつ承認するかは原図からは読み取れません。

```mermaid
flowchart TD
  dispatcher["Dispatcher（振り分け役）"] --> worker["Issue Worker（課題対応）"]
  dispatcher --> reviewer["PR Reviewer（レビュー）"]
```

## 図のデータをどう読むか

### 概念モデル

各例の出典は、投稿本文、添付図、投稿が紹介する外部ページに分かれます。Cameron さんのように、図がなくても本文に作業者と承認者の説明があれば、この2つの役割を比較できます。

```mermaid
flowchart LR
  post["投稿"] --> body["本文"]
  post --> image["添付図がある例"]
  image --> task["作業の箱"]
  task --> label["件数や条件"]
  post --> page["紹介された外部ページ"]
```

### 情報モデル

件数を読むときは「どの図の、どの箱に、いつの、何の件数が載っているか」をセットにします。たとえば Steven さんの図の「待機中24件」と「直近7日で完了33ジョブ」は、集計の期間も対象も違います。

```mermaid
flowchart LR
  author["Steven Irby"] --> figure["12月3日付の図"]
  figure --> waiting["判断を待つ項目"]
  waiting --> snapshot["その時点で24件"]
  figure --> finished["完了したジョブ"]
  finished --> period["直近7日で33件"]
```

## 構築時に決める作業の単位

作業をどこで再開するかによって、保存しておく情報が変わります。Jankees さんのように毎回新しい環境で修正するなら、次の担当が参照できる場所にコメントと検査結果が必要です。Chuck さんのように worktree を分ける構成では、同時に進める変更に別々の作業場所を割り当てられます。

## 利用時に人が返す答え

Dan さんのカードには、質問、選択肢、リスク、取り消し方法がまとまっています。本人はチャットで数語返すか、カードをタップして答えます。判断をスマホに届けたい場合は、通知を増やす前に、受け取った人がその場で答えられるだけの情報があるかを確かめられます。

## 運用で先に詰まる場所

Jankees さんの12月3日付の図では、開いている PR は10件、レビュー枠は上限10件のうち9件が埋まっています。例外対応とセキュリティ対応の PR はレビュー上限の対象外です。レビュー欄とは別に、オープンな PR が10件に達したときには、新しいバックログ作業の着手を止める規則もあります。実装を並列化しても、人がレビューする速さに合わせて新規着手を絞れる設計です。

## 自分の工程に取り入れるときの実践指針

自分の直近の PR を1つ選び、テストが通ったあとに誰が何を確認したかを図にすると、7例と比較できます。全件を読んでいるなら Steven さん、変更の影響範囲で切り替えるなら Jankees さん、外部への送信や支出の直前で判断するなら Dan さんの図が参考になります。

## 注意点

2026年12月4日に確認できた返信は、直接返信9件と、その下の返信1件です。元投稿の返信表示は取得中に14件から16件に変わりました。ここで比較した7例は、工程を読み取れた元投稿1件、直接返信5件、引用投稿1件です。図は6枚です。Aaron さんの添付図には人の承認を表す箱がありませんが、実際の運用で人が関わるかは図から確定できません。

## トラブルシューティング

作業が止まったら、誰のどの操作で再開するかを見ます。Steven さんの例では、実装担当からの質問には本人がダッシュボードで答えて再送します。Jankees さんの例で PR に付いた修正コメントは、新しい仮想マシンでの作業につながります。同じ「待ち」でも、前者で必要なのは人の回答、後者で必要なのは次の実行環境です。

## まとめ

7例を自分の開発工程と照らすなら、「テストが通った PR を誰がマージするか」と「人が答えるまで何を止めるか」を書き出すと違いがはっきりします。マージと本番へのデプロイも別の判断です。Chuck さんの図には、その2つを異なる担当にする具体例があります。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Marc Köhlbrugge さんが開発工程の図を募ったスレッド](https://x.com/marckohlbrugge/status/2128590853317026109)
- [Steven Irby さんの手動レビューの説明と図](https://x.com/StevenIrby/status/2128630604895842559)
- [Jankees さんの WBSO.ai の工程図](https://x.com/jankeesvw/status/2128604789709647950)
- [Dan Peguine さんの判断カードを含む工程図](https://x.com/danpeguine/status/2128646329354113325)
