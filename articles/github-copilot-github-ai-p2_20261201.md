---
title: "GitHub Copilot code review は指摘を揃えてからノイズを捨てる"
emoji: "🔎"
type: "tech"
topics: ["GitHubCopilot", "CodeReview", "AIAgent", "LLM"]
published: false
---

GitHub Copilot code review は、pull request に複数の AI レビュアーを走らせ、指摘を 1 件のレビューにまとめます。2026-11-30 の GitHub Blog「[More agents, fewer blind spots](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)」は、effort を Lite、Balanced、Max の 3 段に分け、段ごとのレビュアー数と、指摘をまとめる手順を説明しています。同じ記事は、その日のモデル構成を、その時点のスナップショットだと述べています。

この記事では、指摘役を複数にしたときにどの入力を共有し、どの段階で指摘を捨てるかを、そのブログと製品ドキュメントから整理します。製品の操作と料金の記述は、2026-12-01 時点のドキュメントに沿っています。

![記事の全体像](/images/github-copilot-github-ai-p2_20261201/overview.png)
*この記事の全体像。以下、順に解説します。*

## GitHub Copilot code review とは

GitHub Copilot code review は、1 つの pull request に対して複数の AI レビュアーを走らせ、残った指摘を 1 件のレビューとして出します。利用者は GitHub.com か、対応する IDE からレビューを頼みます。残った指摘は、人が採用するか、別の cloud agent に修正を書かせます。ここでの cloud agent は、指摘文を出すレビュアーとは別に、修正そのものを書くエージェントです。

### effort の 3 段

effort は、レビュアーの数と、指摘を 1 件にまとめる手順を切り替える設定です。段は Lite、Balanced、Max の 3 つです。3 段は、同じツールと同じレビュープロンプトを使います。リポジトリの規約、許される例外、繰り返し見つかる誤りは、何を探すかの設定として全段に入ります。ブログはそう説明しています。どのファイルやメモリから入るかは、記事から特定できません。

Lite は、同じモデルの複数実行を投票でまとめます。投票は、重複を除いたうえで票を数え、必要な票数に届かない指摘を落とします。その票数がいくつかは、記事と 2026-12-01 時点の仕様には数値がありません。記事は、この重複除去を、費用を抑えた一度の LLM による処理だと書いています。

Balanced と Max は、候補が出たあとのエージェントが指摘を突き合わせます。ここでの候補は、指摘を出すレビュアーです。照合役が受け取るのは、そのレビュアーが出した指摘です。この照合役は、pull request が変更していないファイルも読めます。記事は、照合が食い違いを解消し、正確さを確認し、偽陽性と重大度の低い nit を落とす、と説明しています。偽陽性は、欠陥ではないコードを、欠陥だと指摘したものです。nit は、レビューでいう細かい指摘です。

Adaptive は公開プレビューです。公開プレビューは、一般提供の前に利用者が試せる段階を指します。Adaptive は、pull request 全体について、設定した上限を超えない範囲で Lite、Balanced、Max のいずれかを選びます。明示しなければ既定は Balanced です。選ぶ単位は、pull request 全体の 1 段です。上限の単位と、どの条件で段を選ぶかは、記事に書かれていません。

ブログ末尾の dynamic review は、pull request の部分へ、指摘役の役割（ペルソナ）を割り当てる将来の作業として書かれています。Adaptive と dynamic review は、別の機構です。Adaptive の公開は、[2026-11-17 の changelog](https://github.blog/changelog/2026-11-17-copilot-code-review-adaptive-effort-secret-detection-and-more/) にあります。Lite と Balanced の一般提供は、[2026-08-07 の changelog](https://github.blog/changelog/2026-08-07-copilot-code-review-effort-levels-are-generally-available/) にあります。

### 2026-11-30 の記事が示した構成

記事が示した候補と、そのあとのまとめ役は次のとおりです。記事自身が、この内訳をその日のスナップショットだと述べています。

| 段 | 候補 | まとめ方 |
|---|---|---|
| Lite | GPT-5.6 Luna が 4 体 | 投票 |
| Balanced | GPT-6.1 Sol が 3 体 | GPT-6 Astra が照合 |
| Max | GPT-6.1 Sol が 4 体、Claude Opus 5.5 が 2 体、GPT-6 Astra が 2 体 | GPT-6.1 Sol が照合 |

Balanced の候補 3 体は、すべて GPT-6.1 Sol です。候補の側でモデルの族を混ぜているのは、この表では Max だけです。

### すべての段が読むもの

指示は、pull request の head ブランチから読みます。head ブランチは、その pull request が変更を提案している側の先端です。対象は次です。

- `.github/copilot-instructions.md`
- `.github/instructions/**/*.instructions.md`
- リポジトリ直下の `AGENTS.md`、`CLAUDE.md`、`GEMINI.md`、`REVIEW.md`
- `.github/skills` にある skills
- 有効な MCP

MCP は Model Context Protocol の略です。ドキュメントは、有効な MCP を、指示を読む対象の 1 つに含めています。skills と MCP からレビューが何を読むかの仕様は、この一覧以上には書かれていません。

### 指摘が残ったあとの操作

レビューコメントには、suggested change を付けられます。suggested change は、コメントに付ける修正案です。[操作手順](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/copilot-code-review) は、数クリックで適用する、と書いています。適用すると、1 件の提案でもまとめた提案でも、compare ブランチへ 1 コミットになります。compare ブランチは、指示を読む head ブランチと同じ、変更を提案している側のブランチです。手順の出典は、[提案の適用](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/incorporating-feedback-in-your-pull-request) です。

指摘を cloud agent に渡す機能は、公開プレビューです。code review と cloud agent の両方が有効なとき、Fix with Copilot は、同じ pull request へのコミットか、別の pull request の作成を選ばせます。Fix with Copilot は、残った指摘をその cloud agent へ渡す操作の名前です。

承認機能を有効にすると、同じ Copilot レビューが、required reviews に数える Approve を出せます。required reviews は、ブランチ保護でマージ前に求められる承認の数です。新しいコミットは、その承認を取り消します。

修正を書く役の隣に、名前が近い別機能があります。code scanning の Autofix は、code scanning のアラート向けだと、[そのドキュメント](https://docs.github.com/en/code-security/concepts/code-scanning/autofix-for-code-scanning) が書いています。code review の指摘を直す役とは別です。

### レビューを頼む入口

レビュー要求の REST は、次のパスです。ドキュメント例の API バージョンは `2026-03-10`、`review_effort` の例は `balanced` です。出典は [REST の説明](https://docs.github.com/en/rest/pulls/copilot-code-review) です。

```text
POST /repos/{owner}/{repo}/pulls/{pull_number}/copilot-code-review
```

GraphQL は `requestCopilotCodeReview` です。effort の enum は `LITE`、`BALANCED`、`MAX`、`ADAPTIVE` です。

### 見える単位は候補生成と 1 つの統合

利用者から見える単位は、段ごとの候補生成と、そのあとの 1 つの統合です。Adaptive を使う場合も、選ぶのは pull request 全体の段です。

```mermaid
flowchart TD
  diff["Pull request の差分"] --> shared["共有のレビュー契約"]
  rules["リポジトリの規約と指示"] --> shared
  shared --> choose["effort の選択"]
  choose --> lite["Lite"]
  choose --> bal["Balanced"]
  choose --> mx["Max"]
  lite --> luna["GPT-5.6 Luna が 4 体"]
  luna --> vote["投票"]
  bal --> sol3["GPT-6.1 Sol が 3 体"]
  sol3 --> astra["GPT-6 Astra が照合"]
  mx --> mix["Sol が 4 体<br/>Opus 5.5 が 2 体<br/>Astra が 2 体"]
  mix --> solAgg["GPT-6.1 Sol が照合"]
  vote --> review["1 件のレビュー"]
  astra --> review
  solAgg --> review
  review --> person["人が提案を適用する"]
  review --> fix["Fix with Copilot"]
  review --> approve["承認が有効なら<br/>同じレビューが Approve"]
  fix --> agent["cloud agent が<br/>同じ PR か別 PR に書く"]
```

図のモデル名と体数は、2026-11-30 の記事が示したその日の構成です。図の共有のレビュー契約は、その pull request の差分と、書いて置く規約・指示の両方です。Lite、Balanced、Max は同時には走らず、選んだ 1 段だけが走ります。人の適用、Fix with Copilot、Approve は取り得る操作であり、Approve は承認機能を有効にしたときだけです。投票も照合も、候補の指摘が揃ったあとにあります。

## 注意点

ブログの見出しに近い「より多くのバグ、より少ないノイズ」は、1 つの規則の名前ではありません。Lite は票のしきい値でノイズを落とします。しきい値を上げると、真の指摘も落ちます。Balanced と Max は、票の一致を必須にするとは書かず、後段のエージェントが落とします。

ブログは、実験では照合側の品質が投票より高かった、と書いています。費用は投票より高い、とも書いています。この「品質」は、次の測定の定義に縛られます。precision が段とともに上がる、という意味にはなっていません。

### 独立性の計算例

記事の計算例は、1 体が確率 0.6 でバグを見つけるとき、独立な 2 体で 84%、3 体で 94% です。`1-(1-0.6)^2` は 0.84、`1-0.4^3` は 0.936 であり、3 体の 94% は記事の丸めと一致します。費用は体数に比例する、と記事は書いています。待ち時間は、最も遅いレビュアーの完了を待つため、穏やかに増えることがある、とも書いています。同じモデルの反復は 3 回を超えると収穫が落ち、残る見落としはモデル固有だ、とも書いています。この費用の比例と、待ち時間が穏やかに増えるという記述と、3 回を超えると収穫が落ちるという記述は、この計算例の文です。段ごとの実測費用・実測時間や、Lite の 4 体、Max の Sol 4 体という構成とは別です。

統計的な独立を測定した、という記述は記事にありません。各実行が実際に同じコンテキストを読んだかも、記事には書かれていません。記事が述べているのは、プロンプトとツールを同じにする設計です。

### 説明用の投票表

記事は、架空の pull request で投票を説明しています。キャッシュ TTL の単位違いを A・B・C が指摘します。リネーム後の古いキャッシュを A と C が指摘します。存在しない製品でのクラッシュを C だけが指摘します。最後の 1 件は、差分の外の `src/api/products.py` が既に 404 を返すため、偽陽性だという例です。TTL は、キャッシュを無効にするまでの時間です。

| しきい値 | 真の指摘 | 偽陽性 | precision | recall |
|---|---|---|---|---|
| 1 | 2 | 1 | 67% | 100% |
| 2 | 2 | 0 | 100% | 100% |
| 3 | 1 | 0 | 100% | 50% |

本文は、しきい値を 3 にすると真のバグが 1 件落ちる、と書いています。この例の真の指摘はどちらも 2 票以上なので、単独の真の指摘を残す手順の実演にはなっていません。本番の Lite が何票を必要とするかは、記事と 2026-12-01 時点の仕様の範囲では数値がありません。説明用の 2 票や 3 票を、運用規則として写す根拠はありません。

記事の “which can vary between pull requests” は、しきい値選びが pull request によって難しくなり得る、という文脈です。本番が pull request ごとに票数を変える、と明記した文ではありません。

### オンライン実験の数値と定義

段の比較表では、画像の alt が数値の正本です。alt は、画像の代替テキストです。本文は概数だけを書いています。Lite、Balanced、Max の順です。

| 指標 | Lite | Balanced | Max |
|---|---|---|---|
| precision | 69% | 75% | 73% |
| recall | 57% | 61% | 67% |
| F1 | 62 | 67 | 69 |
| レビューあたりの指摘数 | 1.24 | 1.14 | 2.01 |
| うち high | 0.58 | 0.41 | 0.75 |
| 費用の中央値 | $0.19 | $1.18 | $7.90 |
| 費用の平均 | $0.27 | $1.50 | $9.27 |
| 時間の中央値 | 3.8 分 | 3.9 分 | 12.4 分 |
| 時間の 90 パーセンタイル | 7.3 分 | 7.8 分 | 20.0 分 |

F1 の alt に、百分率記号はありません。積み上げ alt の medium と low は、Lite が 0.47 と 0.18、Balanced が 0.65 と 0.08、Max が 1.09 と 0.17 です。high と足すと、Balanced は 1.14、Max は 2.01 で指摘数と一致します。Lite は 1.23 で、指摘数 1.24 と 0.01 違います。表示の丸めと読めます。

Max の precision は、Balanced より低いです。対応率は、マージまでに直った指摘の割合です。recall、指摘数、対応率が高いことと、precision が段の順に上がることは、別の話です。指摘数が 1.14 から 2.01 に増えることを、ノイズが減ったこととしては読めません。

重大度は、別のエージェントが付けます。記事の本文は critical、moderate、low を定義し、積み上げ図の alt は high、medium、low、画面のドキュメントは High、Medium、Low です。critical、moderate、low と、high、medium、low と、High、Medium、Low を一段ずつ対応させる定義文は、記事にありません。同じ図を見ている可能性はありますが、明示の対応表ではないので、high の件数と critical の対応率を同じ段の数としては結びません。

記事の “How we measure” は、重大度、対応済み、無視を別のエージェントが見る、と測定手順を書いています。その節は、レビューを生成して利用者に出す経路の一部だとは書いていません。recall は、レビュー時点の他のエージェントや人間のコメント、issue と比べた推定です。誰も書いていない見落としは、分母に入りません。addressed は、マージまでに直ったかをエージェントが見ます。false positive は、利用者が明示的に誤りとマークしたものだけです。黙って無視した偽陽性は、この定義では偽陽性に入りません。

critical の対応率は、Lite、Balanced、Max の順で 59.9%、70.0%、76.3% です。moderate も同じ順で 63.3%、67.7%、74.4% です。ignored と false positive の割合は、この alt に数値がありません。

費用の中央値 $0.19、$1.18、$7.90 の隣り合う比は、約 6.2 倍と約 6.7 倍です。本文の「段ごとに目標費用がおよそ 6 倍」は、この比と同じ桁です。比較表の alt は、時間の中央値を 4 分、4 分、12 分と丸めます。本文の “about four minutes”、Max の “about 12” 分、90 パーセンタイルの “20” 分は、この丸めと一致します。

このオンライン実験の窓は、本文では “September 16–October 7” の 140 万 pull request（外部を含む）と、Max を設計・試験した “October 2–7” の GitHub と Microsoft 内部 3 万レビューです。どちらの文にも年はありません。2026-10-28 の changelog が Max の公開プレビューを知らせているので、2026 年と読むのは推定であり、記事の本文ではありません。2 つの母集団は違います。段の差から、モデル構成だけの効果や、外部リポジトリでの Max の性能は分離できません。

### 料金表の計画値

2026-12-01 時点の [料金表](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing) の計画用推定は、1 レビューあたり次のとおりです。

| 段 | 範囲 | 平均 |
|---|---|---|
| Lite | およそ $0.05 から $1 | $0.25 |
| Balanced | $0.25 から $5 | $1.50 |
| Max | $1.50 から $25 | $10 |

推定は GitHub Actions の minutes を含みません。モデル更新や pull request の大きさ、カスタム指示で、範囲の外にも出る、と表は書いています。組織と Enterprise の課金では、1 AI credit は 0.01 米ドルです。出典は [組織と Enterprise の課金](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing) です。

ブログの中央値 $0.19、$1.18、$7.90 や、平均 $0.27、$1.50、$9.27 を、この計画値と同じ測定だとは、記事も料金表も書いていません。Balanced の平均がどちらも $1.50 でも、同一の測定にはなりません。Adaptive に独立した平均はありません。選ばれた段の推定に従います。

操作手順の “usually takes less than 30 seconds” は、条件を書いていません。ブログの分単位の中央値と同じ待ち時間としては読めません。

### カタログにあるモデル名

2026-12-01 の [対応モデル一覧](https://docs.github.com/en/copilot/reference/ai-models/supported-models) に、GPT-5.6 Luna、GPT-6.1 Sol、GPT-6 Astra、Claude Opus 5.5 の文字列はあります。料金ページは、code review のモデルは自動で選ばれ、開示されない、と書いています。Chat 用のモデル設定は、レビューが使うモデルを決める画面ではありません。

記事の 4 体、3 体、8 体という内訳を、利用者向けの固定の顔ぶれとして、ドキュメントは掲載していません。レビュー専用のバージョン固定や、廃止予告の期間も、2026-12-01 時点のドキュメントにはありません。カタログに名前があることは、そのレビューでその体数が走った証明にはなりません。

### ReviewBench の百分率

[ReviewBench](https://github.blog/ai-and-ml/github-copilot/reviewbench-an-open-benchmark-for-ai-code-review/) は、2026-10-05 のオフラインのベンチマークです。11 月 30 日の段表の precision や recall に、この百分率を足すことはできません。

ReviewBench の記事は、1 億 390 万の GitHub pull request を分析した、と書いています。公開コーパスは 219 本、187 の公開リポジトリ、19 言語です。正解集合は、人間のレビュアー、フロンティア LLM、決定的な解析ツール、著者の後続コミットから作り、意味で重複を除きます。複数ソースの一致が件数を膨らませない、という方針です。真の指摘は、正しく、関連があり、自明ではない指摘だけです。

採点は Claude Sonnet 5 です。ルーブリックと判定役は公開しています。セットを作っていないシニアエンジニアが全正解を付け直し、真偽の一致は 96.6% だった、と記事は書いています。固定の正解集合は、いずれ不完全になる、とも書いています。横断比較の主指標は grounded recall です。grounded recall は、用意した正解集合に照らして、根拠のある指摘をどれだけ拾ったかです。augmented recall は、判定役が新たに認めた指摘で、分母がエージェントごとに膨らみます。

同じ記事の別実験は、マルチモデルのアンサンブルレビューについて、対応率 8.0% 増、recall 13.6% 増、コメント量 61% 増、1 レビューの費用 8.0% 減、と書いています。ここでの recall は、人間の追加レビューがまだどれだけ要るか、という定義です。11 月 30 日の記事の recall とは別です。critical コメントは、予測 227% 増に対しオンライン 262% 増、とも書いています。この実験を、11 月 30 日の Lite（Luna 4 体の投票）と同一構成だとは、どちらの記事も書いていません。

モデル混合の図は、ReviewBench 上で GPT-6.1 Sol（high reasoning）と Claude Opus 5.5（high reasoning）を比べたオフラインの図です。本文は、1 pull request あたり $3 で、critical bugs の割合が 4.9 ポイント上がり、61.3% から 66.2% になる、と書いています。high reasoning は、その図がモデル名に付けている表記です。通常の設定との差は、記事に書かれていません。同じ図の alt は、約 61% と約 66%、estimated gain of 4.70 percentage points と書いています。4.9 と 4.70 のどちらが正しい差かは、同じ一次ページの中で未確認です。一方だけを採りません。この指標は critical grounded recall であり、オンライン precision の 69%、75%、73% ではありません。

LangChain の別ベンチマークも ReviewBench という名を持ちます。GitHub の 219 本とは別物です。

### 同じ誤指摘が残る条件

操作手順は、Resolve や thumbs-down のあとでも、再レビューが同じコメントを繰り返し得る、と書いています。Copilot のレビュースレッドへの人間の返信は、他の人には見えるが Copilot には見えない、とも書いています。

[Discussion #190754](https://github.com/orgs/community/discussions/190754) は、2026-12-01 時点の表示が Unanswered です。2026-03-27 の投稿は、当てはまらない理由を書いたあとに再レビューを頼むと、同じ誤った提案が繰り返される、と述べています。投稿は 11 月 30 日の記事より前で、effort は不明です。新しい Max の集約が失敗した件数には数えません。

[Discussion #211010](https://github.com/orgs/community/discussions/211010) の本文は、投稿者の告知です。Max は時間がかかり、AI credits を多く使う、と書いています。同じ内容は [2026-10-28 の changelog](https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/) にあります。確認したコメントに、公式の回答は付いていません。確認した範囲では、利用者による Max 固有の遅延苦情は見つかっていません。新しい構成の前後でノイズが増えた、という比較も見つかっていません。

“mistakes your reviewers keep catching” を、カスタム指示として渡しているのか、Copilot Memory なのか、別の機構なのかは、記事から特定できません。操作手順が言っているのは、レビュースレッド上の人間の返信が Copilot に渡らない、という事実までです。

## 自分のレビューに写す配置

設計の説明は、一次資料で足ります。共有する契約、段ごとの統合、修正を書く役の分離です。「段を上げれば precision もノイズも改善する」という読みは、precision の並びと測定の定義が支えません。票数やモデル名を、自分のフローへそのまま写すことも、仕様に数値が無いことと、スナップショットの構成が妨げます。

「独立した複数エージェント」という見出しだけを読むと、差分や規約を担当ごとに崩すように見えます。公開された設計は逆です。差分、規約、指示は、担当のあいだで共有します。過去の指摘を、レビュースレッドの返信としてレビュアーへ渡さないことは、現行の操作手順に近いです。統合する役と、採用して直す役を分けることは、投票または照合と、人の適用または cloud agent という分かれ方と一致します。承認を有効にしたときだけ、統合と Approve が同じレビューに戻ります。

採る配置は、次の 6 つです。

1. 差分、規約、繰り返し見つかる誤りを含む指示は、すべての指摘役に同じものを渡します。担当ごとに崩すと、投票も照合も、同じ指摘を数えているかが分からなくなります。
2. 独立にしたいときは、同じ契約での反復にします。モデルの族を混ぜるのは、記事の表では Max の候補側だけです。Balanced の 3 体は同じモデルです。
3. ノイズは、指摘が揃ったあとに捨てます。費用の低い経路は票のしきい値です。説明用の表では、3 票そろいを必須にすると真のバグも落ちます。費用の高い経路は、前に書いた照合役です。差分の外を読めます。本番の票数は仕様に数値が無いので、2 票や 3 票を規則として写しません。
4. 修正を書く役は、指摘役の外に置きます。人が提案を適用するか、別のエージェントにパッチを書かせます。code scanning の Autofix は、その代わりにはしません。
5. ポリシーとしての承認は、指摘の採用とは別に置きます。GitHub は承認設定を入れると、同じレビューが Approve を出せます。その束ねを、自分の流れの既定にはしません。
6. 過去に却下した指摘を止めたいなら、照合役か後段に、その却下の理由を渡します。レビュースレッド上の返信は、現行の Copilot には渡らない、と操作手順が書いています。

直近で置ける規則は、規約と指示を 1 本に書き、指摘役はそれを共有することです。差分は、その pull request から同じものを渡します。捨てる規則は、票の数を仮置きしません。照合役が差分の外と却下理由を読んだうえで落とすか、公開された票数が出るまで単独の指摘は人が見るか、のどちらかにします。

この配置が覆る条件は、次の 3 つです。

- 本番の投票しきい値が公開され、単独の真の指摘を残すと仕様が書いたとき。そのときは、一致を必須にする説明を、その仕様に合わせます。
- ある段の候補が、記事のスナップショットと違うモデル構成だと、レビュー単位で開示されたとき。カタログに名前があることだけでは、そのレビューの構成は分かりません。
- 外部リポジトリだけで、Max の precision が Balanced 以上だと、定義を揃えた測定が出たとき。いまの段表は、その主張を支えません。

## ドキュメントが数値を置いていない項目

次は、2026-11-30 の記事と、2026-12-01 時点で当たったドキュメントの範囲で、数値が無いか、年や差が特定できない項目です。空欄を、説明用の表で埋めません。

- 本番の Lite が、何票未満を落とすか。
- “September 16–October 7” と “October 2–7” が何年か。本文には年がありません。
- モデル混合の改善が 4.9 ポイントか、4.70 ポイントか。両方とも同じ一次ページにあります。
- 各実行が、設計どおり同じコンテキストを読んだか。
- 繰り返し見つかる誤りが、どのファイルやメモリからレビューへ入るか。
- ignored と false positive の割合。対応率以外では、alt にありません。
- レビュー要求の 429 は、アクター単位とオーナー単位の制限があるとドキュメントが書いています。レビュー専用の 1 分あたり回数、pull request をまたぐ同時数、増枠の手順は、確認したページにはありませんでした。503 専用の再送間隔もありません。REST 共通では、`retry-after`、残りが 0 なら `x-ratelimit-reset`、それ以外は少なくとも 1 分です。
- code review の完了時間についてのサービス水準は、確認した Online Services SLA の範囲では見つかっていません。データレジデンシーを強制したとき、[2026-04-13 の changelog](https://github.blog/changelog/2026-04-13-copilot-data-residency-in-us-eu-and-fedramp-compliance-now-available/) は一般提供の code review を対象に含み、ドキュメントは米国と EU のモデル端点へ送る、と書いています。データレジデンシーは、データを決められた地域に置く設定です。

## まとめ

GitHub Copilot code review は、複数の指摘役に同じ差分、同じ規約、同じ指示を渡し、候補が揃ったあとに 1 件のレビューへまとめます。Lite は票のしきい値で落とし、Balanced と Max は差分の外も読める照合役が落とします。Adaptive は pull request 全体の段を 1 つ選び、部分ごとの dynamic review とは別です。

オンラインの比較では、Max の recall、指摘数、critical の対応率は Lite と Balanced より高いです。precision は 69%、75%、73% で、Max は Balanced より低いです。費用の中央値は $0.19、$1.18、$7.90 です。測定の recall は、誰も書いていない見落としを分母に入れません。false positive は、利用者が明示的に誤りとマークしたものだけです。140 万件と内部 3 万件は、母集団が違います。

説明用の投票表の 2 票や 3 票、および 2026-11-30 時点のモデル内訳は、自分の規則へ写しません。修正を書く役は指摘役の外に置き、ポリシーの承認は指摘の採用と分けます。承認機能を有効にすると、同じレビューが Approve も出します。却下した理由を止めたいなら、スレッド上の返信ではなく、照合役が読める場所へ渡します。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [More agents, fewer blind spots: inside GitHub Copilot code review](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)（GitHub Blog、2026-11-30）
- [ReviewBench: an open benchmark for AI code review](https://github.blog/ai-and-ml/github-copilot/reviewbench-an-open-benchmark-for-ai-code-review/)（GitHub Blog、2026-10-05）
- [Copilot code review の概念](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review)
- [Copilot code review の操作](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/copilot-code-review)
- [モデルと料金](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
- [対応モデル一覧](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [組織と Enterprise の AI credits](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing)
- [REST: Copilot code review の要求](https://docs.github.com/en/rest/pulls/copilot-code-review)
- [changelog（2026-11-17）Adaptive effort](https://github.blog/changelog/2026-11-17-copilot-code-review-adaptive-effort-secret-detection-and-more/)
- [changelog（2026-10-28）Max と承認](https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/)
- [changelog（2026-08-07）Lite と Balanced の一般提供](https://github.blog/changelog/2026-08-07-copilot-code-review-effort-levels-are-generally-available/)
- [changelog（2026-04-13）データレジデンシー](https://github.blog/changelog/2026-04-13-copilot-data-residency-in-us-eu-and-fedramp-compliance-now-available/)
- [提案の適用](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/incorporating-feedback-in-your-pull-request)
- [code scanning の Autofix](https://docs.github.com/en/code-security/concepts/code-scanning/autofix-for-code-scanning)
- [Discussion #190754](https://github.com/orgs/community/discussions/190754)
- [Discussion #211010](https://github.com/orgs/community/discussions/211010)
