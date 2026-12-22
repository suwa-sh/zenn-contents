---
title: "Claude Opus 5.6とSonnet 5.6を既定にする前の確認列"
emoji: "🧠"
type: "tech"
topics: ["Claude", "Anthropic", "LLM", "AI"]
published: false
---

Claude Opus 5.6 と Claude Sonnet 5.6 は、2026-12-21 に公開されたテキスト生成モデルです。この記事では、モデル ID、標準単価、使える場所、止めた要求の行き先を、2026-12-22 に開いた公開ページの範囲で整理します。既定の呼び出し先を 5.6 に替えるときに、料金の横へ置く確認列として使えます。発表のベンチマークは Anthropic の自己申告で、外部の評価者はブログ本文をレビューしていない、と[発表](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)が書いています。

![記事の全体像](/images/anthropic-opus-5-6-sonnet-p1_20261222/overview.png)
*この記事の全体像。以下、順に解説します。*

## Claude Opus 5.6とSonnet 5.6とは

**Claude Opus 5.6**（モデル ID `claude-opus-5-6`）と **Claude Sonnet 5.6**（`claude-sonnet-5-6`）は、文章を生成するモデルです。コーディングエージェントの呼び出し先、claude.ai、Claude API、Amazon Bedrock、Google Cloud、Microsoft Foundry で使えます。**Microsoft Foundry**は、あとの表にある標準のモデル ID を使う呼び出し先です。知識のカットオフ、つまりモデルに入っている知識の時点は、2026年10月です。

退役表は「Not sooner than December 21, 2027」と書いています。この日付が適用されるのは、退役ページが Anthropic 運用面と呼ぶ範囲です。中身は Claude API、**Claude Platform on AWS**、Google Cloud の **Anthropic 管理**、Microsoft Foundry です。Claude Platform on AWS は Anthropic 運用面に含まれ、Bedrock とはモデル ID も退役の日程も別です。**Google 管理**は、退役の日程も fast mode の額も、Anthropic 運用面の標準単価とは別に決まります。出典は[モデル退役のページ](https://platform.claude.com/docs/en/about-claude/model-deprecations)です。

呼び出し面ごとのモデル ID は次のとおりです。

| 面 | Opus 5.6 | Sonnet 5.6 |
| --- | --- | --- |
| Claude API、Microsoft Foundry、Claude Platform on AWS、Google Cloud | `claude-opus-5-6` | `claude-sonnet-5-6` |
| Amazon Bedrock | `global.anthropic.claude-opus-5-6` | `global.anthropic.claude-sonnet-5-6` |

コンテキストは 100万トークン、最大出力は 128K です。Claude 4.6 以降は、100万トークンまで標準単価に含まれる世代として料金ページが書いています。5.6 もこの範囲です。**Haiku 5.5**だけは、その範囲から除かれています。出典は[料金ページ](https://platform.claude.com/docs/en/about-claude/pricing)です。

2026-12-22 の料金ページの標準単価は、100万トークンあたり次の額です。発表は、この入出力単価をそれぞれの 5.5 と同じだとしています。

| モデル | 入力 | 出力 |
| --- | --- | --- |
| Opus 5.6 | 4 USD | 20 USD |
| Sonnet 5.6 | 2 USD | 10 USD |

料金は、この標準単価の上にキャッシュ、Batch API、fast mode、推論地域の乗数が乗ります。

キャッシュは両モデルとも、5分の書き込みが入力の 1.25倍、1時間の書き込みが 2倍、読み取りが入力の 0.05倍です。額にすると、Opus が 5 USD、8 USD、0.20 USD、Sonnet が 2.50 USD、4 USD、0.10 USD です。

Batch API は入出力とも 50% です。Opus は 2 USD と 10 USD、Sonnet は 1 USD と 5 USD です。キャッシュの乗数は、この割引と重なります。

思考は常時オンです。`thinking` を `disabled` にした要求は、400 `invalid_request_error` になります。**effort**は思考の強さの指定で、既定は medium です。

claude.ai の Free の既定は Sonnet 5.6 です。Pro、Max、Ultra、Team、シート課金の Enterprise は、2026-12-21 から 2027-01-03 午後4時 PT まで、利用枠を最大 2倍にする、と発表が書いています。

**fast mode**は、同じモデルをより高い単価で速く出すオプションです。Opus 5.6 では、発表と料金ページが入力 8 USD、出力 40 USD、速度は最大 2.5倍、と書いています。提供面は Google Cloud です。Claude API の fast mode の表には、2026-12-22 時点で行がありません。Sonnet 5.6 に fast mode の行はありません。

レート制限は前世代と同じ行を共有します。**Start**、**Build**、**Scale**は、その表のティア名です。**RPM**は 1分あたりのリクエスト数、**ITPM**は入力トークン、**OTPM**は出力トークンの上限です。cache read は ITPM に入りません。各モデルの**ランプ制限**は、この共有行とは別です。共有行の表に数値はなく、何をどの時間で絞るかも書かれていません。出典は[レート制限](https://platform.claude.com/docs/en/api/rate-limits)です。

| ティア | RPM | 入力 ITPM | 出力 OTPM |
| --- | --- | --- | --- |
| Start | 4,000 | 200万 | 40万 |
| Build | 10,000 | 500万 | 100万 |
| Scale | 13,000 | 1,000万 | 200万 |

標準ティアの可用性は best-effort です。**Priority Tier**は、可用性 99.5% が書かれた階層です。その対象モデル表に 5.6 はありません。出典は[service tiers](https://platform.claude.com/docs/en/api/service-tiers)です。

アプリ、Claude API、クラウドの三つの入口から、Opus 5.6 と Sonnet 5.6 に入ります。**Claude Code**は、claude.ai と同じくアプリ側の入口です。

```mermaid
flowchart LR
  apps["claude.ai と<br/>Claude Code"] --> models["公開モデル"]
  api["Claude API"] --> models
  clouds["Bedrock と<br/>Google Cloud と<br/>Foundry"] --> models
  models --> opus["claude-opus-5-6"]
  models --> sonnet["claude-sonnet-5-6"]
  opus --> opusPrice["入力 4 USD<br/>出力 20 USD"]
  sonnet --> sonnetPrice["入力 2 USD<br/>出力 10 USD"]
```

図の額は、2026-12-22 の料金ページの標準単価です。図の ID は Claude API 側です。Bedrock の ID は、上の表の `global.anthropic.claude-opus-5-6` と `global.anthropic.claude-sonnet-5-6` です。

## 注意点

発表と料金ページが 5.5 と同じと書いているのは、標準の入出力単価です。キャッシュと Batch の乗数は、5.5 と同じ構造です。次の項目は、その標準単価だけでは金額が決まりません。

| 項目 | 2026-12-22 時点 | 読み方 |
| --- | --- | --- |
| 標準の入出力 | Opus 4 / 20 USD、Sonnet 2 / 10 USD | 5.5 と同じ、と発表と料金ページが書く |
| キャッシュと Batch | 前節の乗数 | 5.5 と同じ構造 |
| Opus の fast mode | 8 / 40 USD | 標準単価の 2倍。使わなければこの額は出ない |
| Sonnet の Claude Code | 既定で約 10% 高い、と発表 | 単価表の変更ではなく、ツールを多く読むことによるタスク費用 |
| FrontierCode 2.0、Medium | Sonnet 5.6 が 0.59 USD、Sonnet 5.5 が 0.37 USD、と発表 | 発表の図の説明。自己申告 |
| US-only | 全トークン区分の 1.1倍 | Claude 4.6 以降の共通乗数。5.6 だけの値上げではない |
| Google 管理の fast mode | Anthropic は Google が決める、と書く | 額は未確認 |

**US-only**は、前節の推論地域の乗数のうち、推論を米国に限るものです。

研究用途の制限は、日付と効き方が違う四つの層です。

| 層 | いつから | 何に効くか |
| --- | --- | --- |
| 利用規約の暗号攻撃の禁止 | 2026-12-08 の変更ログ。当時の全製品 | 広く使われている暗号を破る新規・改良手法と、その安全性が依拠する数学問題の新規・改良。公開論文の説明、暗号の実装、新しい方式の設計、無関係な数学は、禁止目的に使わない限り禁止しない、と[現行の利用規約](https://www.anthropic.com/legal/aup)が書く |
| 実行時の分類器 | 5.6 は 2026-12-21。暗号の分類器は 5.5 と Fable 5.2 と Mythos 5.2 に 2026-12-08 から | 要求をフラグする仕分け。フラグした要求を、アプリでは古いモデルへ戻し、API では設定するまで拒否する。Fable 5.2 と Mythos 5.2 は、その暗号の分類器が先に載ったモデル名 |
| 訓練時の知識の上限 | Fable 5.2 から、と 2026-12-18 の記事 | リクエストでは発火しない。公開モデルが事前学習と、アクセラレータ向けのカーネルについて知っている量を絞る |
| 憲法 v2 | 2026-12-21 の更新 | モデルの性格と規範。顧客向けの利用禁止リストではない。本文は CC0 |

2026-12-08 の変更ログが「Opus のセッションの 0.006% 未満」と書いたのは、その日の分類器の見込みです。5.6 の影響率には使いません。発表の図は区分ごとに別の割合です。サイバーは 0.5% 未満、事前学習は 0.1% 未満です。暗号は、発表の図の代替テキストで 0.1% 未満です。この三つの母数は、0.006% が指すセッション割合とは別の数として置きます。図は、母数をセッションとは書いていません。出典は[切替ヘルプ](https://support.claude.com/en/articles/16049681-why-claude-switched-models-in-your-conversation-with-opus-models)と発表の図です。

精度は、条件が違う三つの値として置きます。FrontierCode 2.0 の Medium と Main は、その評価の区分です。思考の effort の既定 medium とは別です。Main の割合は最高 effort です。Low、High、Xhigh は、Artificial Analysis のハーネスが書く effort の名前です。

| 値 | 条件 | 使い方 |
| --- | --- | --- |
| FrontierCode 2.0 Main。Opus 57.6%、Sonnet 52.1% | 最高 effort。発表の自己申告。外部評価者はブログ本文をレビューしていない | 切替の精度差として、この値だけでは使わない |
| CVE Rediscovery。Opus 91.2%、Sonnet 85.6% | サイバーと生物学のセーフガードを外した社内評価、と注記 | 製品の精度としては使わない |
| FrontierCode-AA 2.0。Opus は Low 54.3%、Xhigh 53.2%、High 53.2% | [Artificial Analysis](https://artificialanalysis.ai/evaluations/frontiercode-2-0)の自前ハーネス。effort もフォールバックの有無も発表と違う | 57.6% と混ぜない |

外部の UK AI Security Institute、10a Labs、Frontier Design Group、METR はモデルを試しました。ブログと[システムカード](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card)の本文はレビューしていない、と発表の脚注が書いています。**システムカード**は、その評価とセーフガードを書いた文書です。後の節のシステムカード 1.5 は、この文書の呼び方です。

事前学習の制限について、Sam McCandlish は 2026-12-18 の[記事](https://www.anthropic.com/news/expanding-safeguards-ai-research)で、このやり方は不評になると思う、と書き、内部の研究モデルにはその制限が無い、と書いています。暗号については、発表が、社内も厳しく、例外は防御目的の小チーム、と書いています。

公開ページの値で埋めない項目は、次の三つです。

- Opus 5.6 の `fallbacks: "default"` が、カテゴリごとにどのモデル ID へ行くか
- Google Cloud の Google 管理における Opus 5.6 fast mode の額と、共有 fast mode の RPM、ITPM、OTPM
- 個別契約の可用性。公開の service tiers には、両モデル向けの数値 SLA が無い

サイバーで「残す」作業の範囲は、文書のあいだで分かれます。分け方は次の節の表に置きます。

## フラグされた要求の行き先

フラグされた要求が続くかは、応答面の初期値で決まります。アプリは続き、API はヘッダを付けるまで止まります。

```mermaid
flowchart TD
  req["フラグされた要求"] --> surface{"応答面"}
  surface --> appOn["アプリの初期値は<br/>自動切替"]
  surface --> apiOff["API は未設定なら<br/>拒否"]
  surface --> apiOn["API はヘッダで<br/>opt-in"]
  apiOn --> sonnetMap["Sonnet 5.6 の<br/>既定先は公式表がある"]
  apiOn --> opusMap["Opus 5.6 の<br/>カテゴリ別既定先は<br/>未確認"]
```

アプリ（claude.ai、Claude Code、Cowork）の初期値は、見える自動切替です。**Cowork**は、切替ヘルプがこの二つと並べるアプリです。切替をオフにすると、会話は停止する、と Opus の切替ヘルプが書いています。

**サーバ側フォールバック**は、分類器が止めた要求を、サーバが別モデルで再試行する仕組みです。API では、ベータヘッダ `server-side-fallback-2026-07-01` を付け、`fallbacks` を `"default"` か、許可モデルのリスト（最大 3）にしたときだけ再試行します。ヘッダを付けるまでは、別モデルへは続きません。応答の書き方は文書で分かれます。切替ヘルプは HTTP 200 と stop reason、[Opus の移行ガイド](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)は `stop_reason: "refusal"` と書いています。この記事では、どちらも拒否として扱います。成功した生成が返った、とは読みません。Managed Agents では、サーバ側フォールバックは使えません。Managed Agents は、フォールバック文書がその一文で製品名として書くだけで、API との包含関係は書かれていません。`general_harms` と `reasoning_extraction` は、下の作業区分の行とは別の拒否カテゴリで、モデルを指名しても再試行しません。どの作業がどちらの名前に入るかは、同じページの表にはありません。出典は[サーバ側フォールバック](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback)です。

Sonnet 5.6 の `fallbacks: "default"` は、[fallback-models](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models) のページが次のように書いています。

| 拒否カテゴリ | 再試行先 |
| --- | --- |
| cyber、frontier_llm | Claude Sonnet 5 |
| bio、cryptanalysis | Claude Sonnet 5.5 |
| その他 | 再試行しない |

Opus 5.6 の許可 ID は `claude-opus-5-5`、`claude-opus-5`、`claude-opus-4-8` です。カテゴリごとの既定先の表は、2026-12-22 の同じページにありませんでした。システムカード 1.5 は、製品の分類器の行き先として、サイバーを Opus 4.8、生物学を Opus 5、事前学習を Opus 5.5 と書いています。この行き先が API の `"default"` と一致するかは、表が無いので未確認です。

セキュアな開発と脆弱性対応を、5.6 が通すか止めるかは、公開文書のあいだで割れています。どちらを優先するかは、この記事では決めません。作業の中身として、発表と切替ヘルプとシステムカードが書く範囲は次のとおりです。

| 区分 | フラグされる側 | 公式が残す側 | 5.5 からの差分 |
| --- | --- | --- | --- |
| サイバー | マルウェア解析、レッドチーム、リバースエンジニアリング、侵入試験、エクスプロイトの作成。システムカード 1.5 は、現状では防御的なセキュリティ作業の大部分も止める、と書く | 発表の図は、セキュアなソフトウェア開発は通常どおり、と書く。[CVP のヘルプ](https://support.claude.com/en/articles/14604842-cyber-verification-program)は、コードレビュー、既知問題の修正、アラートのトリアージに CVP は要らない、と書く。システムカードが許すと書くのは、欠陥の発見と修正を含むセキュアなコード開発である。トリアージがどちらの文書の残す側に入るかは一致しない | 発表は、分類器を 5.5 と同じ、と書く |
| 暗号と隣接する数学 | 暗号、数論、計算量理論、量子アルゴリズムの研究の多く。代数幾何と組合せ論の一部 | 授業の数学、応用数学、通常の暗号エンジニアリング。暗号の実装と、暗号コードの欠陥修正 | 禁止文言は 2026-12-08 から全製品。5.6 は検出範囲が広い、と切替ヘルプが書く。行き先は発表が 5.5 |
| 生物学 | ウイルス学、毒性学、分子設計のような、害にもなり得る生物学の研究 | 日常の健康と教育の質問。無害な質問もフラグされ得る、とヘルプが書く | Sonnet にこの分類器が付くのは 5.6 が初、と発表。行き先は Opus 5 と Sonnet 5.5 |
| 事前学習 | 事前学習データ、トークナイザ、アーキテクチャ、オプティマイザ、スケーリング。これは Opus 5.6 だけ | 一般のコーディング、LLM 以外の機械学習、fine-tuning、事前学習と無関係な安全性の研究、標準アクセラレータ向けの強化学習とカーネル | 事前学習の分類器は Opus のみ。行き先は Opus 5.5。システムカード 1.5 は、両方のモデルが一部の非標準 ML アクセラレータ向けカーネル開発を止め、Sonnet 5.6 はそのとき Sonnet 5 へ落ちる、と書く。上の frontier_llm の行はこちらに対応する |
| 画像と蒸留 | 有害な画像の作成と編集。蒸留。蒸留がどの行為かは、切替ヘルプのこの範囲には書かれていない | 日常の画像作成 | 切替ヘルプは、画像と蒸留は別モデルへ落ちない、と書く |

この表のカーネルは、機械学習のアクセラレータ向けのプログラムです。OS のカーネルではありません。標準と非標準の境目は、発表が「標準アクセラレータ向け」と書き、システムカードが「非標準 ML アクセラレータ向け」と書くところまでです。装置の一覧はありません。

サイバーの高リスク側は、**Cyber Verification Program（CVP）**で緩められます。CVP は、審査を通した組織に限って、サイバー分類を緩めるプログラムです。ヘルプの画面上の更新表示は 2026-10-06 のままで、本文は Opus 5.6 と Sonnet 5.6 を含みます。三段は Defense、Red Team、Specialized です。CVP はサイバー以外を緩めません。利用規約は全 tier で残ります。既定は内部利用で、顧客向けは別申請です。データ保持も要る、とヘルプが書いています。

生物学は **Life Sciences Verification Program（LSVP）**が、検証済みのライフサイエンス組織の内部研究開発について分類器を調整する、と 2026-12-22 更新の[ヘルプ](https://support.claude.com/en/articles/16975617-what-is-the-life-sciences-verification-program)が書いています。対象モデルに Opus 5.6 と Sonnet 5.6 があります。ベータの対象外は、PHI、クラウドプロバイダ経由だけの顧客、個人、利用者へアクセスを渡すプラットフォームです。PHI はヘルプが挙げる略語で、展開はヘルプのこの記述にありません。自分の組織がそれに当たるかは、ヘルプの原文で見ます。プログラム利用は 30日保持で、ZDR は使えません。

**ZDR**は、その文書がデータ保持を要しない側に置いている名前です。LSVP は 30日保持で、ZDR を使えません。ブロックに遭うこと自体は利用規約違反ではない、と利用規約が書いています。切替ヘルプは、生物学、蒸留、フロンティア LLM について、出力前の拒否でも課金される区分がある、と書いています。この三つが常に課金される、とまでは書いていません。**蒸留**は、切替ヘルプが画像と並べる拒否区分の名前です。どの行為を指すかは、その記述には書かれていません。名前だけでは、自分の作業がこの区分に入るかは決まりません。サイバーなどの出力前ブロックは課金しません。フォールバック後の応答は、応答したモデルの料金です。

## 既定を替えるときに分ける列

既定を Opus 5.6 または Sonnet 5.6 に替えるときは、標準単価が 5.5 と同じことを確認したうえで、次の列を分けます。研究の制限とセキュリティの制限は、別の列に置きます。

| 列 | 2026-12-22 時点で置くもの |
| --- | --- |
| 標準単価 | 料金ページでは 5.5 と同じ。キャッシュと Batch の乗数も同じ構造。思考に使ったトークンが入力と出力のどちらに乗るかは、標準単価の記述からは取れない |
| タスク費用 | Sonnet は Claude Code の既定で約 10% 増、と発表。Opus の fast mode を有効にするなら 8 / 40 USD。US-only は 4.6 以降と共通の 1.1倍。思考オフの呼び出しは 400 |
| 作業区分 | 日常の実装、従来の機械学習、fine-tuning、標準アクセラレータ向けのカーネルは、発表が残す側。ソース上の脆弱性対応は、CVP のヘルプが残し、システムカードは防御作業の大部分を止める。別行にするのは、Opus だけの事前学習、両方に効く非標準アクセラレータのカーネル、広がった暗号と数学の研究、Sonnet で初めて付いた生物学、高リスクのサイバー |
| 応答面 | アプリは自動で古いモデルに続き得る。API はヘッダを付けるまで拒否で止まる。台帳には、応答したモデル ID を残す |
| 保持 | Opus 5.6 は Covered Model。Sonnet 5.6 は 2026-12-22 の指定リストに名前が無い |
| 精度 | 発表の 57.6% と 52.1% は最高 effort の自己申告。第三者ハーネスの 54.3% と 53.2% とは混ぜない。セーフガードを外した CVE Rediscovery は製品の精度に使わない |

**Covered Model**は、データ保持の追加条件が付くモデルの指定です。[指定リスト](https://support.claude.com/en/articles/15425695-covered-models)は、一般提供の 5.6 として Opus だけを挙げています。Opus 5.6 は 2026-12-21 指定で、原則 30日です。日常の実装も含みます。Claude API では、Covered Model の条件を満たさない要求が 400 になります。条件を満たす通常の呼び出しまで 400 になる、とは書かれていません。満たす条件の一覧は、料金の単価とは別です。Google 管理では、移行ガイドがデータ共有まで 403、と書いています。誰と何を共有するとその 403 が終わるかは、移行ガイドのこの文言には書かれていません。

Vercel AI Gateway の[変更ログ](https://vercel.com/changelog/claude-opus-5-6-and-claude-sonnet-5-6-now-available-on-ai-gateway)（2026-12-21）は、トークン単価を 5.5 と同じとし、モデル名を `anthropic/claude-opus-5.6` と `anthropic/claude-sonnet-5.6` としています。思考を切る要求は、Anthropic API が拒否し、Gateway は low effort で動かします。同じログは、Gateway 上の Opus 5.6 はデータ保持が必要で ZDR に対応せず、Sonnet 5.6 は ZDR に対応する、と書いています。これは Gateway の面であり、Anthropic の Enterprise Frontier Safeguards の ZDR とは別です。Enterprise Frontier Safeguards は、そのログが Gateway の ZDR と区別している Anthropic 側の名前です。契約条件の中身は、ログのこの一文にはありません。Gateway の ZDR に乗ることと、LSVP の 30日保持は、同じ取り扱いではありません。

直近の確認は四つです。自分の呼び出しが API 直か、アプリか、Gateway か。クラウドなら、Anthropic 運用面か、Bedrock か、Google 管理か。フォールバックのヘッダを付けるか。Opus を使うなら、30日保持を受け入れるか、自分の面の ZDR（データ保持を要しない側）にいるか。

## まとめ

Claude Opus 5.6 と Claude Sonnet 5.6 の標準の入出力単価は、2026-12-22 の料金ページでそれぞれの 5.5 と同じです。既定を替えるときは、その確認の横に、タスク費用、作業区分、応答面、保持、精度を別の列として置きます。アプリはフラグ後も古いモデルへ続き得ますが、API はヘッダを付けるまで拒否で止まります。Opus 5.6 は原則 30日の Covered Model で、Sonnet 5.6 は同日の指定リストにありません。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)（Anthropic、2026-12-21）
- [Claude Opus 5.6 and Claude Sonnet 5.6 system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card)
- [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)（Sam McCandlish、2026-12-18）
- [Updates to our Usage Policy and cyber safeguards for cryptanalysis](https://claude.com/changelog/cyber-safeguards-cryptanalysis)（2026-12-08）
- [Usage Policy](https://www.anthropic.com/legal/aup)
- [Updating Claude’s constitution](https://www.anthropic.com/news/updating-claudes-constitution)（2026-12-21）
- [Claude’s constitution](https://www.anthropic.com/constitution)
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/overview)
- [Claude Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/overview)
- [Rate limits](https://platform.claude.com/docs/en/api/rate-limits)
- [Fast mode](https://platform.claude.com/docs/en/build-with-claude/fast-mode)
- [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)
- [Server-side fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback)
- [Permitted fallback models](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models)
- [Migrate to Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)
- [Service tiers](https://platform.claude.com/docs/en/api/service-tiers)
- [Why Claude switched models in your conversation with Opus models](https://support.claude.com/en/articles/16049681-why-claude-switched-models-in-your-conversation-with-opus-models)
- [Cyber Verification Program](https://support.claude.com/en/articles/14604842-cyber-verification-program)
- [Life Sciences Verification Program](https://support.claude.com/en/articles/16975617-what-is-the-life-sciences-verification-program)
- [Covered Models](https://support.claude.com/en/articles/15425695-covered-models)
- [Vercel AI Gateway の変更ログ](https://vercel.com/changelog/claude-opus-5-6-and-claude-sonnet-5-6-now-available-on-ai-gateway)（2026-12-21）
- [FrontierCode-AA 2.0](https://artificialanalysis.ai/evaluations/frontiercode-2-0)（Artificial Analysis）
