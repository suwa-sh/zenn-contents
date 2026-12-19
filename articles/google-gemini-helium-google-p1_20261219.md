---
title: "Gemini Heliumの仕様と並列サブエージェントへの割り当て"
emoji: "🤖"
type: "tech"
topics: ["Gemini", "LLM", "AIAgent", "GoogleAI"]
published: false
---

Gemini Helium は、2026年12月18日に Google が公開した、大量処理と並列の作業役向けのモデルです。この記事では、モデル ID、単価、コンテキスト窓、Hydrogen との仕様差を先に置き、そのあとで発表値の読み方と、コーディングエージェントへの割り当てを書きます。性能差の多くは、発表者自身の計測です。

![記事の全体像](/images/google-gemini-helium-google-p1_20261219/overview.png)
*この記事の全体像。以下、順に解説します。*

## Gemini Heliumとは

**Gemini Helium** は、Gemini API のモデル ID が `gemini-helium` です。**Vercel AI Gateway** は、Vercel がモデル API を中継する入口で、ここでのモデル ID は `google/gemini-helium` です。標準の有料単価は、入力 100 万トークンあたり 1.50 ドル、出力 100 万トークンあたり 7.50 ドルです。**思考トークン**（回答の前にモデルが内部で使うトークン）は、出力の単価に含まれます。

**サブエージェント**は、親の計画モデルから並列に呼ばれる作業役です。**計画モデル**は、作業を分けて実行役に渡す側です。**Gemini platform** は、Google Cloud 上の Gemini の開発者向け API です。その開発者ガイドは、日常の修正と並列の作業役に Helium を置き、長い設計や込み入ったデバッグは Gemini Neon（`gemini-4-neon`）または Gemini Carbon（`gemini-4-carbon`）に残す構成を例にしています。**Gemini Hydrogen**（`gemini-4-hydrogen`）は、同じリスト価格の先行モデルで、一般提供のままです。

知識カットオフは、DeepMind のモデルカードが 2026年3月と書き、分野によってはそれより古い、と留保しています。

### どこで使えるか

安定版 ID `gemini-helium` は、2026年12月18日から次の面へ展開されています。

| 面 | 入り方 |
|---|---|
| Gemini API | GenerateContent と Interactions API |
| Google AI Studio | モデルとして選択 |
| Google Antigravity | app、CLI、IDE 拡張。ロールアウト中 |
| Gemini for business | 企業向けの入口。API とエージェントへ展開 |
| Gemini アプリ | 全ユーザー向け。無料の個人利用は、プロンプトに合うときの自動モデル選択経由 |
| Search の AI Mode | Google AI Pro と Ultra |
| Gemini アプリの新しい Gemini agent | 公開ブログが、このアプリ上のエージェントの既定モデルにすると書いている |

公開ブログは、Gemini アプリの無料利用について、自動モデル選択がプロンプトに合うときだけ Helium に入る、と脚注で書いています。

### 入出力とツール

| 区分 | 内容 |
|---|---|
| 入力 | テキスト、コード、画像、音声、動画、PDF、Microsoft Office、OpenDocument |
| 出力 | テキスト |
| 載らない機能 | 画像生成、音声生成、Live API、教師あり微調整 |
| ツール | 関数呼び出し、構造化出力、コード実行、コンピュータ使用、Google 検索と Maps のグラウンディング、ファイル検索、URL コンテキスト |
| ツール検索 | Preview |

GenerateContent は、会話の状態を呼び出し側が持つ API です。Interactions API は、サーバ側に会話を保持できる API です。コンピュータ使用は、隔離した環境でのブラウザと UI の操作です。グラウンディングは、Google 検索や Maps の結果を回答の根拠に足すことです。

動画の処理指定を省くと、既定は `auto` です。**static** は短い動画を single-pass で一度に処理するモード、**agentic** は長い動画に使うモードで、開発者ガイドは `auto` がこの二つに振り分ける、と書いています。Hydrogen と Neon の既定は static です。動画の `background` を true にして処理指定を省くと、static に戻ります。この `background` は動画の処理指定であり、後述の long decode の出力長とは別の話です。

PDF の既定は、288 DPI のページ画像だけを送り、埋め込みテキストは重ねない、という取り込み方です。1 ページのトークンは、画素の縦横ではなく、文書処理のページが書く resolution の段で見ます。low が約 280、medium（既定）が約 560、high が約 1,120 トークン/ページです。この段の数字は Gemini 4 のページ画像の説明です。Helium の 288 DPI がどの段に当たるかは、両ページを合わせた対応としては置かれていないので、見積は medium の約 560 を仮に置き、呼ぶ面のトークン数で合わせます。

関数呼び出しは対応します。**thought signature** は、関数呼び出しのターンに付く署名です。**Part** は、リクエストを構成する一つ一つの部品です。後続の GenerateContent では、署名を元の Part のまま送り返します。有効な functionCall の署名が欠けるか、署名を書き換えると、Gemini platform は HTTP 400 を返します。

### 思考の段

API の思考は 5 段です。Antigravity の画面は 4 段で、`minimal` は出しません。

| 段 | API | Antigravity | ガイドが置く仕事 |
|---|---|---|---|
| `minimal` | あり | なし | 低遅延の大量呼び出し。動画や多段のプロンプトでは精度を見る |
| `low` | あり | Low | 素直なターン、振り分け、要約 |
| `medium` | あり | Medium | 対話的なエージェント、範囲の閉じた編集。platform ガイドは、Hydrogen の MEDIUM より少し高い精度へ較正されている、と書く |
| `high` | 既定 | High | 日常のコーディング、複数段のツール、文書の分析 |
| `xhigh` | あり | Extra High | 複雑なデバッグ、複数文書、遅延を問わない報告 |

`thinking_budget` は、Gemini platform で HTTP 400 になります。temperature、top_p、top_k は platform では無視され、固定値です。AI Studio の what's new は、範囲内は無視、範囲外は 400、Interactions API の top_k は値によらず 400、と書いています。

### コンテキスト窓と単価

**コンテキスト窓**は、入力、思考、出力が共有するトークン予算です。Gemini platform の開発者ガイドでは 1,048,576 トークンで、1 リクエストの既定出力上限は 65,536 トークンです。**long decode** は、`max_output_tokens` を 65,536 より大きくしたときの出力で、上限は 1,048,576 です。DeepMind のモデルカードは、同じ 1M の共有窓に対し、同期の既定出力を最大 128K、long decode で最大 1M と書いています。Antigravity のモデル文書は、Helium の窓を最大 512K と書き、同じページの Neon も最大 512K です。どの数を予算にするかは、呼ぶ面ごとに後の「文書で割れる数値」で分けます。

```mermaid
flowchart LR
  window["共有窓<br/>1048576 トークン"] --> inputTok["入力"]
  window --> think["思考"]
  window --> outputTok["出力<br/>既定上限 65536"]
```

思考を深くするほど、同じ共有予算のなかで出力に残る枠は減ります。

単価の単位は、100 万トークンあたりのドルです。標準の 1.50 / 7.50 は global の価格です。**Non-global** は、価格表が global 以外に付ける単価で、Helium は 1.65 / 8.25 です。価格表（2026年12月19日）では、Hydrogen も同額です。Batch、Flex、Priority は、同じ価格表の消費オプションの名前です。標準の比較は global の 1.50 / 7.50 で足ります。

| 区分 | 入力 | 出力 |
|---|---|---|
| 標準（global） | 1.50 | 7.50 |
| Non-global の標準 | 1.65 | 8.25 |
| Batch と Flex | 0.75 | 3.75 |
| Non-global の半額表 | 0.825 | 4.125 |
| Priority | 2.70 | 13.50 |
| Non-global の 1.8 倍表 | 2.97 | 14.85 |

キャッシュは暗黙のみです。4,096 トークン以上の共有プレフィックスで、読み取りは 95% 引きです。AI Studio の表示は、100 万トークンあたり 0.075 ドルです。明示の `cachedContents` は作れません。価格表には、キャッシュ書き込み 1.875 ドルが 2027年1月12日から、とあります。この行は価格表の項目であり、明示キャッシュが作れるという意味ではありません。Non-global のキャッシュ読みは 0.0825 ドルです。

Batch の enqueue 上限は Hydrogen と同じです。Tier 1 が 300 万、Tier 2 が 4 億、Tier 3 が 10 億トークンです。ここでの **Tier** は、Gemini API の利用量に応じた階層です。

API のリージョンは `global` と `us` です。`us` が価格表の Non-global の行かは、リージョン一覧と価格表を同じ行では結んでいません。見積は、呼ぶ location の価格を見ます。

Vercel AI Gateway は、2026年12月18日の更新で `google/gemini-helium` を追加し、プロバイダ価格に markup もプラットフォーム手数料も無い、と書いています。ページ上の単価は入力 1.50 ドル、出力 7.50 ドルです。Gateway の無料枠には入りません。

### 計画と実行の分かれ方

**Google Antigravity** は、計画モデルと実行モデルを 1 つの会話で分ける開発環境です。この分かれ方を **Orchestrator** と呼びます。計画の既定は Neon、実行役の既定は Hydrogen です。有料の Pro と Ultra では、その実行役を Helium に選べます。実行が詰まると、計画側が状態を見て再開します。

会話の既定モデルは、Orchestrator の実行役とは別の指定です。Free、Google AI Plus、通常の Google AI Pro トライアルでは、会話の既定モデルが Helium です。通常の Google AI Pro トライアルは、有料の Pro より低い枠です。Hydrogen も全プランに残ります。

2026年12月18日の Antigravity ブログは、計画に Neon または Carbon、実行に Helium を使える、と書いています。使える、は選択できるという意味です。2026年12月19日のモデル文書どおり、既定の実行役は Hydrogen のままです。

**Gemini for business** は、API とエージェントへ Helium が展開される企業向けの入口です。**Gemini Enterprise** は、Antigravity の管理側です。その Orchestrator は、Carbon の High と Hydrogen の High だけで、実行役を Helium に替えられません。入口で Helium が使えることと、Enterprise の実行役が Helium に替わることは、同じ設定ではありません。

```mermaid
flowchart TD
  planner["計画<br/>個人は Neon<br/>Enterprise は Carbon"] --> executor["実行役"]
  executor --> hydrogen["既定は<br/>Hydrogen"]
  hydrogen --> paid["有料 Pro と Ultra<br/>は Helium を選べる"]
  hydrogen --> handback["詰まったら<br/>計画側へ戻す"]
  paid --> handback
  handback --> planner
```

### Hydrogenとの仕様差

コンテキスト長と標準単価は同じです。割り当てを変える材料は、思考の段、動画と PDF の既定、リージョン、Antigravity 上の作業役としての位置です。

| 項目 | Helium | Hydrogen |
|---|---|---|
| モデル ID | `gemini-helium` | `gemini-4-hydrogen` |
| 段階 | GA | GA。Antigravity のベースラインにも残る |
| 標準単価 | global が 1.50 / 7.50。Non-global は 1.65 / 8.25 | 同額 |
| コンテキスト | platform は 1,048,576 の共有。モデルカードの同期出力は最大 128K。Antigravity は最大 512K | platform は同じ 1,048,576 |
| 既定出力 | 65,536。long decode で共有上限まで | 同じ |
| 思考 | `minimal` がある。既定は high。xhigh がある | `minimal` は無い。既定は high。xhigh がある |
| Antigravity の思考画面 | 4 段。`minimal` は無い | 4 段 |
| 動画の既定 | `auto` | static |
| PDF の既定 | ページ画像のみ | 埋め込みテキストも重ねる、と Helium の what's new が書く |
| 明示キャッシュ | 作れない | 作れない（platform の比較表） |
| API リージョン | `global`、`us` | `global`、`us`、`eu` |

## 注意点

公開ブログの性能差は、独立した再測定として読む前に、誰がどの努力水準で測ったかを分けます。

### トークンが減ったときだけ安くなる

リスト価格は Hydrogen と同じ 1.50 ドル / 7.50 ドルです。請求が減る条件は、同じ仕事で課金トークンが減ることだけです。

Google は、既定の思考で Hydrogen の最高知能スコアに一致しつつ、出力トークンが 40% 超少ない、と書いています。社内ライブコーディングでは、medium の推定コストが 20% から 30% 下がり、xhigh ではターンが最大 2 倍速い、とも書いています。いずれも発表者の計測です。

**Artificial Analysis** は、Google とは別の評価記事です。**Intelligence Index** は、その記事がモデルを横断して付ける点数です。2026年12月18日の記事は、v5.1 の 55（Helium の xhigh）と 50（Hydrogen の xhigh）をブログと一致させます。同時に、同じ努力水準では出力トークンが揃っているとし、xhigh では Helium 約 166K、Hydrogen 約 169K と書いています。Index のタスク費用は、xhigh で Helium 3.80 ドル、Hydrogen 3.61 ドルと、Helium の方が高いです。

既定の high の Helium は 50 点、タスク 2.28 ドルで、Hydrogen の xhigh（3.61 ドル）より約 37% 低い、という交差比較が、「40% 少ない出力で最高スコアに並ぶ」に対応します。xhigh 同士に揃えると、Artificial Analysis の記事の範囲ではトークンも費用も減りません。

### コーディング評価の差

Google のモデル評価 PDF（December 2026）では、**SWE-sweep**（リポジトリ上のバグ修正を解く割合）の mini-SWE が Helium 9.1%、Hydrogen 5.3% です。Antigravity CLI の並列設定では、Helium 18.9%、Hydrogen 13.5% です。**mini-SWE** は、SWE-sweep の測定のしかたの一つです。方法の注は、Antigravity CLI の両者は自己計測、mini-SWE の Helium も自己計測、Hydrogen などの最大努力は公開リーダーボード由来、と書き分けています。絶対値は、リポジトリ全体のバグが解ける割合としては小さいです。**SWE-bench** は、これとは別の公開リーダーボードです。2026年12月19日時点のその表には、Helium の行が見当たりません。後の戻す条件は、この公開表を見ます。本文の 9.1% 対 5.3% とは別です。

**Terminal-Bench**（端末操作の課題を解く割合）4.1 は、同じ PDF で Helium 60.0%、Hydrogen 59.7% とほぼ同点です。どちらも Antigravity CLI の自己計測で、タスクあたり 5 試行です。

Artificial Analysis は別のプロトコルで、Terminal-Bench 4.1 を Helium の xhigh 62%、Hydrogen の xhigh 55% と書いています。同じ名前のベンチでも、差の大きさは一致しません。コーディング品質の大きな差の根拠には、Google の自己計測の 60.0% 対 59.7% は使えません。

### 幻覚率

**AA-Omniscience** は、Artificial Analysis が知識の正確さと、根拠のない記述の割合を見る評価です。同じ記事は、幻覚率を Hydrogen 8% から Helium の xhigh 18% へ上げ、精度は 50% から 56% へ上がる、と書いています。low の幻覚率は 30%、minimal の幻覚率は 59% です。xhigh の 18% は、その記事の範囲では Gemini 4 の最高努力のなかで最も高いです。Claude Opus 5.5（max、幻覚率 50%）や GPT-6.2 Sol（max、幻覚率 55%）よりは低い、とも書いています。ここの max は、それらのモデルの努力の名前であり、Helium の xhigh と同じ段ではありません。

閉じた編集でも、ツール結果を確かめずに仕様や API を書く経路では、この差が残ります。思考を下げてトークンだけ削る割り当ては、事実の作り込みが事故になる編集からは外します。

### 利用枠の単位

Antigravity の枠は、回数の上限表として予算を切るとずれます。plans（2026年12月19日の本文）は、レートが容量と乱用防止で決まり、エージェントの作業量と相関する、と書いています。簡単なタスクほど、プロンプト数は増えます。回数の上限表もトークンの上限表も、このページには置かれていません。

2026年5月19日の Antigravity ブログは残っています。モデルの Gemini Flash と Gemini Pro を別枠にするのをやめ、API 価格に比例して減る単一の枠にした、と書いています。この Flash と Pro、および脚注の Flash-Lite はモデル名であり、有料プランの Google AI Pro とは別です。例は、Pro で X トークンなら、8 倍安い Flash では 8X トークン、です。plans ページは、このブログを廃止とは書いていません。CLI の usage 文書は、残りを percentage または count と表示しうる、と書くだけで、count の単位は定義しません。

Kevin Hou（@kevinhou22、Antigravity の product eng）の 2026年12月18日 20:39 GMT の投稿は、「全ユーザーに今日から使える。Hydrogen より速く、quota efficient」と書いています。比率も単位もありません。

Enterprise の従量は別です。席料金なしの pay-as-you-go は、トークン消費で課金されます。個人プランの作業量、2026年5月のトークン比例、Enterprise のトークン課金は、同じ語の枠ではありません。

2026年5月19日のブログは、月 100 ドルの Ultra が月 20 ドルの Pro の 5 倍、月 200 ドルの Ultra が同 Pro の 20 倍のトークン枠、と書いています。この倍率が 2026年12月の個人プランと同じかは、現行の plans からは確定できません。利用枠の見積は、倍率表ではなく作業量連動で切ります。

インタラクティブな RPM と TPM の公開表は、AI Studio の rate limits ページにはプロジェクト横断の表として置かれていません。上限はプロジェクト画面で見ます。

### 全ユーザーの範囲

Antigravity ブログは、app、CLI、IDE 拡張へ、Gemini for business を含む全ユーザーへロールアウト中、と書いています。plans は、Free と Google AI Plus にも Helium と Hydrogen を含めます。有料 Pro のトライアルは、有料 Pro より低い枠と狭いモデル集合で、容量次第、とも書いています。Workspace のサブスクリプション自体は、Antigravity の利用枠を含みません。

Gemini アプリの無料は、自動選択経由です。脚注が指すアンカー文は、多くのプロンプトが Flash-Lite、推論が要るプロンプトは Flash か Pro、と書かれたままで、本文の Helium と語が揃っていません。無料の Gemini アプリで、毎回 Helium が選ばれる、とは読めません。

### 文書で割れる数値

次の項目は、呼ぶ面の表示を見ます。出力が減っても、入力と思考の側で請求が減らないことがあります。

| 項目 | 並んでいる記述 | 読むときの扱い |
|---|---|---|
| 同期の既定出力 | 開発者ガイドは 65,536。モデルカードは最大 128K | どちらが返るかは、呼ぶエンドポイントで確認する |
| Gateway の最大出力 | 1,048,576 とあり、同期の既定 65,536 とは区別されていない | 長い出力を前提にしない |
| キャッシュ入力 | AI Studio は 0.075 ドル。Gateway の表示は 0.08 ドル | Gateway 経由の見積は、ページの表示を使う |
| PDF | 既定は 288 DPI のページ画像のみ。抽出テキストは重ねない | 大量の PDF は入力トークンが増える |
| 長い動画 | 既定の `auto` は agentic。Hydrogen と Neon は static | 処理指定を省くと、入力側の仕事が増える |
| リージョン | `global` と `us`。`eu` は ML 処理のリージョンとして載らない | データ所在を `eu` にする呼び出しは、Hydrogen または Neon のままにする |

## 作業役の割り当て

コーディングエージェントの割当は、次の 4 行で足ります。

### 閉じた編集と並列の調査

並列サブエージェント、範囲の閉じた編集、バグ修正、UI の反復、ファイル調査は Helium に置きます。API は `gemini-helium`、Gateway は `google/gemini-helium` です。思考は既定の `high` です。遅延が厳しい対話的な修正だけ、`medium` にします。

platform ガイドは、日常の修正と並列サブエージェントを Helium の HIGH または MEDIUM としています。Vercel の更新は、対象を targeted edits、bug fixes、UI iteration、並列のツール呼び出しとし、大きい推論モデルが過剰なとき、と書いています。公開ブログは、Neon が計画し、Helium が並列の調査、参照、実装を担える、と書いています。

標準単価は Hydrogen と同じです。作業役を Helium に移しても、リスト価格は上がりません。既定の high を Hydrogen の最高努力の代わりに使う交差比較では、発表者の計測と Artificial Analysis の両方が、費用の低下を示します。

### 広い設計

広い設計、複数リポジトリの方針、品質が遅延より重要なデバッグは、Neon または Carbon に残します。残す理由は性能の測定ではなく、platform ガイドが長い設計と込み入ったデバッグをこの二つにしているためです。Helium が詰まったら、計画モデルへ戻します。

Antigravity の Orchestrator はこの分業を選べます。既定の実行役は Hydrogen です。Enterprise の Orchestrator は、Carbon と Hydrogen に固定されます。

### スウォームの既定

**スウォーム**は、並列に並ぶ作業役の集まりです。その既定を Neon や Carbon にはしません。リスト価格は Hydrogen と同じなので、節約は既定の思考のままトークンが減ったときにだけ起きます。思考の Extra High を全員の既定にすると、Artificial Analysis の同じ努力の比較では、節約が消えます。Neon や Carbon を選ぶことと、思考を Extra High にすることは、別の設定です。

### 事実の作り込み

事実の作り込みが事故になる編集では、`low` と `minimal` を既定にしません。AA-Omniscience では、その二つの幻覚率が xhigh より高いです。結果を確かめる別モデルか、ツール結果の突き合わせを残します。データ所在を `eu` にする呼び出しは、Hydrogen または Neon のままにします。

### 枠の切り方

Antigravity の枠は、回数の上限として予算を切りません。現行の plans は作業量連動で、2026年5月のブログはトークン比例です。短い修正を Helium に寄せると、同じ利用枠のなかでプロンプト数が増える、という plans の文言とは整合します。何倍増えるかは、公式の数値がありません。

### 既定を戻す条件

公開の SWE-bench で Helium が Hydrogen を明確に下回る、または同じ努力水準の独立計測で費用も品質も Hydrogen より悪い、となったら、作業役の既定を戻します。`eu` が必須の契約では、最初から移しません。

## まとめ

Helium は、リスト価格が Hydrogen と同じ作業役です。並列の調査と範囲の閉じた修正は既定の `high` に置き、広い設計は Neon か Carbon に残します。節約は、既定の思考でトークンが減ったときにだけ読みます。xhigh 同士の比較と、幻覚率は、別の数字として扱います。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)（Google 公開ブログ、2026年12月18日）
- [Gemini Helium のモデルページ](https://aistudio.google.com/docs/models/gemini-helium)（Google AI Studio）
- [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium)（Google AI Studio）
- [Rate limits](https://aistudio.google.com/docs/rate-limits)（Google AI Studio）
- [Developer's guide to Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)（Gemini platform、最終更新 2026年12月18日 UTC）
- [Gemini Helium model evaluation (PDF)](https://storage.googleapis.com/deepmind-media/gemini/gemini_helium_model_evaluation.pdf)（December 2026）
- [Gemini Helium in Google Antigravity](https://antigravity.google/blog/gemini-helium-in-google-antigravity)（2026年12月18日）
- [Antigravity plans](https://antigravity.google/docs/plans)
- [Changes to Antigravity plans](https://antigravity.google/blog/changes-to-antigravity-plans/)（2026年5月19日）
- [Kevin Hou の投稿](https://x.com/kevinhou22/status/2134025694737043874)（2026年12月18日 20:39 GMT）
- [Gemini Helium on AI Gateway](https://vercel.com/changelog/gemini-helium-now-available-on-ai-gateway)（Vercel changelog、2026年12月18日）
- [google/gemini-helium](https://vercel.com/ai-gateway/models/google/gemini-helium)（Vercel AI Gateway）
- [Gemini Helium](https://artificialanalysis.ai/articles/gemini-helium)（Artificial Analysis、2026年12月18日）
- [Gemini Helium model card](https://deepmind.google/models/model-cards/gemini-helium/)（DeepMind、Published 18 December 2026）
- [Models](https://antigravity.google/docs/models/)（Antigravity、2026年12月19日に本文を確認）
- [Document processing](https://aistudio.google.com/docs/document-processing)（Google AI Studio）
- [Model Garden pricing](https://cloud.google.com/model-garden/pricing)（Gemini platform、2026年12月19日に本文を確認）
