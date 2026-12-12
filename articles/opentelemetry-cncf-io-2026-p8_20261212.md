---
title: "成功したエージェント作業に残る二重実行をOpenTelemetryで追う"
emoji: "🔭"
type: "tech"
topics: ["OpenTelemetry", "AIAgent", "Observability", "Tracing", "GenerativeAI"]
published: false
---

2026年12月11日、CNCF ブログに Atlassian の Prasanna Bableshwar による「How to trace multi-stage AI agent workflows with OpenTelemetry」が載りました。計画、実装、レビューの多段で動く AI エージェントのワークフローを、OpenTelemetry で追う手順を公開サンプルとともに示した記事です。

レビューで差し戻されて実装をやり直しても、最後に「完了」すれば、そのジョブは成功として記録されます。この記事のテーマは、成功の中に埋もれた二重作業を、トレースとメトリクスでどう見えるようにするかです。

この記事では、ブログが指す公開サンプル、OpenTelemetry の GenAI 意味規約、関連する Issue を突き合わせ、次の3点を整理します。OpenTelemetry の意味規約（semantic conventions）は、スパン名や属性名とその意味を標準として決めたもので、準拠するとバックエンドが共通の名前で解釈できます。GenAI 意味規約は、その生成 AI 向けの部分です。

- サンプルがどんなトレースを作り、差し戻しと失敗をどう区別して記録するか
- 何を「やり直し」として数え、何を数えないか
- 成功したジョブのトークン予算（ジョブが使うトークン量の上限の目安）と差し戻しの頻度を、どの信号で監視するか

なお、サンプルはモデルを呼ばない決定的なデモで、トレースの形を再現するためのものです。

![記事の全体像](/images/opentelemetry-cncf-io-2026-p8_20261212/overview.png)
*この記事の全体像。以下、順に解説します。*

## otel-agent-workflows サンプルとは

サンプルの実体は、Atlassian Labs の公開リポジトリ `agentic-development-starter-kit` にある `examples/otel-agent-workflows` です。モデル呼び出しの代わりに待ち時間と固定の結果を使い、計画、実装、レビュー、完了の4段階を順に動かします。

OpenTelemetry の用語を先に確認しておきます。トレースは1回の処理全体の記録で、スパンはその中の1区間の処理の記録です。スパンは親子関係を持ち、名前、属性（キーと値の組）、イベント、status（成功かエラーか）を持ちます。

### トレースの3層

1回の実行は1本のトレースになります。スパンは次の3層です。

| 層 | スパン名 | 中身 |
|---|---|---|
| ルート | `agentic.workflow.run` | ワークフロー1回の実行 |
| 子 | `agentic.stage.{段階キー}` | 段階の1回の試行（plan、execute、review、done） |
| 孫 | `agentic.tool` | ツール呼び出し。種別は属性 `agentic.tool.name` |

ツールの種別は `repository.read`、`source.edit`、`tests.run`、`review.inspect` の4つです。

差し戻しが1回ある実行は、次の木になります。段階スパンはすべてワークフローの直接の子で、2回目の実装は1回目のスパンを開き直さず、別の span ID を持つ新しいスパンになります。

```mermaid
flowchart TD
  run["agentic.workflow.run"]
  plan["agentic.stage.plan attempt 1"]
  ex1["agentic.stage.execute attempt 1"]
  rv1["agentic.stage.review attempt 1"]
  ex2["agentic.stage.execute attempt 2"]
  rv2["agentic.stage.review attempt 2"]
  done["agentic.stage.done attempt 1"]
  run --> plan
  run --> ex1
  run --> rv1
  run --> ex2
  run --> rv2
  run --> done
  plan --> tread["agentic.tool repository.read"]
  ex1 --> tedit1["agentic.tool source.edit"]
  ex1 --> ttest1["agentic.tool tests.run"]
  rv1 --> trev1["agentic.tool review.inspect"]
  ex2 --> tedit2["agentic.tool source.edit"]
  ex2 --> ttest2["agentic.tool tests.run"]
  rv2 --> trev2["agentic.tool review.inspect"]
```

### 差し戻しと失敗の記録の仕方

このサンプルでの差し戻し（bounce）は、レビュー段階が判定 `bounce` を返し、ランナー（ワークフローの段階を順に進めるプログラム）が実装段階へ戻ることを指します。レビューの判定には、`bounce` のほかに `escalate` もあります。差し戻しと、ツールの例外による失敗は、別の形で記録されます。

| 出来事 | 段階スパン | ルートスパン | 実行の結果 |
|---|---|---|---|
| 差し戻し | `agentic.review.verdict=bounce`。status はエラーにしない | イベント `agentic.workflow.bounce` を追加。`agentic.bounce.count` が増える | 続行。最後は `agentic.workflow.outcome=complete` |
| ツールの例外 | `error.type` と status ERROR | 同じく `error.type` と status ERROR | `failed` で停止。再実行しない |
| 差し戻しの上限超え | — | — | `escalated` で停止 |

属性 `agentic.stage.attempt` は、同じ段階キーが何回目かを数えます。差し戻しのデモでは、execute の attempt が 1 と 2 になり、ルートの `agentic.bounce.count` は 1、outcome は `complete` です。失敗のデモでは、テストの失敗が `error.type=TestCommandError` になり、outcome は `failed` です。

ワークフロー定義 `plan-execute-review` は、差し戻しの上限 `bounce_limit` を 3 にしています。ランナーは差し戻しの回数がこの値を超えると、outcome を `escalated` にしてループを止めます。

### スパンに載るもの、載らないもの

スパンに載るのは、段階キー、試行番号、ツール種別、判定、成果物の文字数、実行 ID です。プロンプト本文、成果物本文、ファイルパス、例外メッセージは載りません。

サンプルのテストは、これを2方向から確かめています。

- 直列化したスパン属性に、レビュー指摘の文字列 `MUST_FIX`、計画の見出し `# Plan`、テスト失敗の文言が含まれないこと
- 送信を拒否する偽の exporter（テレメトリを外部へ送る部品）を使っても outcome が `complete` のままで、テレメトリの終了処理 `shutdown()` が返す送信成否 `ok` が false になり、診断と shutdown の JSON に拒否メッセージ `secret-value` が含まれないこと。このテストはスパン属性を見ていません

### 送信先と実行環境

ワークフロー CLI が選べる exporter は `console` と `otlp` だけです。OTLP は OpenTelemetry 標準の送信プロトコルです。インメモリの exporter は、テストとローカル診断がオブジェクトとして注入します。OTLP の既定の送信先は `http://localhost:4318/v1/traces` です。

同梱の OpenTelemetry Collector（テレメトリを受けて加工・転送する中継プロセス）は、スパンをまとめて送る batch processor を通したあと、受け取った内容をログへ出す debug exporter と、Jaeger へ送ります。Jaeger はトレースを保存して UI で見るためのバックエンドで、Collector からは OTLP/gRPC で受け取ります。

依存の固定値は次のとおりです。

| 対象 | バージョン |
|---|---|
| `@opentelemetry/api` | 1.9.1 |
| OTLP HTTP exporter | 0.223.0 |
| trace SDK | 2.12.0 |
| `@opentelemetry/semantic-conventions` | 1.38.0（サービス名とバージョン属性に使用） |
| Collector 画像 | `otel/opentelemetry-collector-contrib:0.162.0` |
| Jaeger 画像 | `jaegertracing/jaeger:2.22.0` |

公開ポートは 4318（OTLP HTTP）と 16686（Jaeger UI）です。サンプル直下の `engines` は Node.js `>=18` ですが、lockfile に入った `@opentelemetry/sdk-trace-base@2.12.0` の `engines` は `^18.19.0 || >=20.6.0` です。ブログは Node.js 24 でコマンドを試したと書いています。

### 親子関係のつけ方

親の決め方は `telemetry.js` の `startSpan` にあります。親スパンがあるとき、`trace.setSpan` で作ったコンテキストを `tracer.startSpan` の第3引数に渡します。このコンテキストは、その後の処理の active context（その時点で「現在のスパン」として参照される文脈）にはなりません。

自動計装は、アプリのコードを書き換えずに、HTTP クライアントや DB ドライバなどのライブラリ側がスパンを作る仕組みです。自動計装のスパンを段階スパンの下にぶら下げたいなら、呼び出しのあいだコンテキストを active にする必要があります。プロセスをまたぐなら、トレースコンテキストを注入します。ブログも同じ区別を書いています。`@opentelemetry/api` での違いは次のとおりです。

```js
import { trace, context } from '@opentelemetry/api';

const tracer = trace.getTracer('my-runner');

// 親を明示して子を作るだけ。active context は変わらない
const parentCtx = trace.setSpan(context.active(), workflowSpan);
const stageSpan = tracer.startSpan(
  'agentic.stage.execute',
  { attributes: { 'agentic.stage.attempt': 2 } },
  parentCtx,
);

// 自動計装のスパンも段階の下に入れたいときは、処理のあいだ active にする
await context.with(trace.setSpan(context.active(), stageSpan), async () => {
  await callTool();
});
stageSpan.end();
```

### GenAI 意味規約との対応

属性名 `agentic.*` はプロジェクト独自のもので、OpenTelemetry の GenAI 意味規約とは別物だと、サンプルの README と ADR（設計判断の記録）が書いています。

GenAI 意味規約の側で対応する単位は、開発中の `gen_ai.invoke_agent.internal` です。同じプロセスの中で動くエージェントやワークフローの呼び出しを表すスパンです。属性 `gen_ai.operation.name` は、アプリケーションが制御フローを決めるときは `invoke_workflow`、LLM がツール呼び出しで制御するときは `invoke_agent` にします。計画段階の操作名には定義済みの値 `plan` があり、計画スパンで使うことが SHOULD（推奨）です。ただし計装する側が明示しないと付きません。`execute` や `review` という段階名は、定義済みの値の一覧にありません。

サンプルの3層に当てはめると、ルートのワークフロー実行には `invoke_workflow`、計画段階には `plan` を付けられます。実装とレビューの段階には、対応する定義済みの値がありません。

## 注意点

### デモであり、生産性の主張ではない

サンプルの設計判断を記録した ADR-011（status は PROPOSED、日付は 2026-10-14）は、計装が生産性を上げたとは主張しない、と書いています。サンプルには、モデル呼び出しも、ワークフローのメトリクス発行もありません。`@opentelemetry/sdk-metrics@2.12.0` は lockfile 上にありますが、`@opentelemetry/otlp-transformer` 経由の間接依存で、サンプル自身は Meter（メトリクスを作る入口）を作りません。`examples/otel-agent-workflows` を `gen_ai`、`addLink`、`Meter`、`notify` で code search すると、2026-12-12 時点で該当は0件でした。

属性名をコピーしても、本番の予算計装にはなりません。メトリクスとトークンの計測は自分で足す必要があります。

### ADR の図と実装がずれている

ブログの手順図は実装と合っています。一方、ADR の図は提案段階のもので、ツールスパンの名前を `agentic.tool.test` のように描いています。実装のスパン名は常に `agentic.tool` で、種別は属性で区別します。人間の確認も、ADR は別のスパン名で描いていますが、実装は段階の属性 `agentic.checkpoint.human` で、既定の4段階はどれも false です。

### エスカレーションしても通知は送られない

ワークフロー JSON の `escalation_action` は `notify_human` ですが、ランナーはこのフィールドを読みません。4回目の差し戻しで outcome を `escalated` にして止まるだけで、通知は送りません。ブログも、通知も人への連絡も無い、と書いています。

### 段階の outcome 属性は失敗を表さない

段階属性 `agentic.stage.outcome` は、bounce 以外をすべて `complete` にします。例外で抜けた段階にはこの属性が付かず、status と `error.type` が失敗を表します。レビューの判定が `escalate` の段階も、outcome 属性は `complete` のままで、判定の属性だけが `escalate` になります。段階の成否を集計するときは、outcome 属性ではなく status と判定を見ます。

### 同梱の Jaeger は信頼できる開発機向け

ブログは、ローカルの Jaeger はインメモリで、コンテナを作り直すとトレースが消える、と書いています。compose ファイルにデータ用のボリュームはありません。公開ポートをループバックに縛る記述も無く、Collector から Jaeger への gRPC は `tls.insecure: true` です。ブログは、信頼できる開発機で使い、共有ホストではポート制限と認証と保管を別に足すよう書いています。

### GenAI 意味規約はまだ Development

GenAI 意味規約の status は Development です。規約はリポジトリ `open-telemetry/semantic-conventions-genai` へ移り、旧ドキュメントの URL は移転の案内になっています。このリポジトリの release `v0.1.0` は 2026-11-21 に公開され、main の最新コミットは 2026-12-11 です。サンプルの `agentic.*` を、そのまま GenAI 規約としてバックエンドが解釈してくれると期待しないでください。

サンプルを含む starter kit も小規模です。2026-12-12 時点で star は一桁で、otel 例の最終変更は 2026-10-14 の追加コミットです。

## トレースの親は1回の実行か、エージェントのターンか

同一プロセスで1回起動するランナーなら、親はエージェントのターン（エージェントへの1回の依頼と、その応答が返るまでの処理全体）ではなく、ワークフローの実行にします。その子に段階の試行を置きます。こうすると、完了したトレースを開いたとき、1回目の実装と2回目の実装が並んで見えます。ターンを唯一の親にすると、レビューの往復がそのターンの内側に入り、成功という結果だけが残りやすくなります。

### プロセスをまたぐレビュー

トレースが1本に続くかどうかは、プロセスの境界とは別の条件で決まります。送信側が W3C Trace Context（トレース ID と親スパン ID を HTTP ヘッダなどで次のプロセスへ渡す標準形式）を注入し、受信側が抽出して親に使えば、レビューは同じトレースに残ります。注入しなければ、レビューは別のトレースとして始まります。

サンプルの `agentic.bounce.count` は、判定を処理したランナーが、その実行のルートへ書く回数です。レビュー担当のプロセスが別でも、呼び出し元が `bounce` を受け取れば回数は増えます。GenAI 規約のルートフラグ `gen_ai.agent.invocation.root` は、同一プロセス内の別の invocation（エージェントやワークフローの1回の呼び出し）の中で動いていないときだけ true にする、と属性の説明が書いています。別のプロセスに親の呼び出しがあっても、そのプロセスで最も外側の invocation なら true になりえます。つまり、このフラグはプロセスの中での最も外側を示すだけで、プロセスをまたいだ作業全体の起点を示すものではありません。

### 独立して始まった実行をどう結ぶか

独立して始まった複数のトレースを後から結ぶには、作業項目の ID が要ります。これを規約に入れる案が `open-telemetry/semantic-conventions-genai#37`（題名は Generative AI Tasks、2026-12-12 時点で open）にあります。2026-09-01 のコメントは、外部タスク `org/repo#123` について triage、実装、レビューがそれぞれ別のトレースに分かれ、各スパンに `gen_ai.task.id` を載せる、という図を示しています。

同じコメントは、`gen_ai.conversation.id` はメッセージのまとまりで外部タスクの寿命とは限らず、`gen_ai.workflow.name` は定義名でインスタンスではない、とも書いています。2026-06-27 のコメントは、ブランチ名、PR 文、コミットの形から作業項目を復元すると、squash、rebase、detached HEAD、複数 issue、PR 前の失敗で壊れる、と書いています。

ここから次の判断になります。

- 作業項目 ID は、計装対象（issue やチケット）が既に持っているときだけ付ける。持っていなければ空のままにする
- トレース ID、ブランチ名、リクエストのハッシュから作業項目 ID を作らない。git の SHA を作業項目 ID とは別の内容属性として残すことまでは、上のコメントは禁じていない
- 作業項目 ID はスパン属性として伝播し、メトリクスのラベルにはしない。1作業項目が1系列になり、系列数が作業の数だけ増えるため

2026-12-12 に main の `docs/registry/attributes/gen-ai.md` を `gen_ai.task` で検索すると該当はなく、独立したトレースを結ぶ作業項目 ID は、まだ規約の属性ではありません。なお、会話 ID を workflow スパンへ載せる提案 `#409` は 2026-08-07 に completed で閉じ、同日に PR #410 が merged になっています。現行の内部スパンの属性表には `gen_ai.conversation.id` があります。ただし上のとおり、会話 ID はタスク ID の代わりにはなりません。

## 何を「やり直し」として数えるか

このサンプルが「やり直し」として残すのは、レビューの判定が `bounce` のときだけです。ランナーは `bounce_target`（この定義では `execute`）へ段階を戻し、その段階の attempt を増やし、新しいスパンを始めます。

次の2つは、やり直しとして数えません。

- **テストコマンドの失敗**: 例外でワークフロー全体が `failed` になり、2回目の execute は始まりません
- **同じ差分への再実行**: 同じ変更内容に対してもう一度実行した場合です。成果物はプロセス内の変数に残り、スパンに出るのは文字数だけなので、属性からは判別できません

やり直しの定義は、レビューが bounce を返したこと、またはランナーが `bounce_target` へ戻したこと、に置きます。テストの失敗や、ファイル内容が同じことには置きません。

### プロバイダ SDK の自動リトライは第三の種類

GenAI 規約の client inference スパン（モデル推論の呼び出しを表すスパン）は、呼び出し側から見た論理操作を、自動リトライを含めて応答完了か失敗まで1スパンにすることが SHOULD です、と `client-inference.md` が書いています。`gen_ai.invoke_agent.internal` も同じ文を持ちます。メトリクス `gen_ai.invoke_agent.inference_calls` は、論理推論1回を、リトライ回数やプロバイダへのリクエスト数に関係なく1と数えます。論理的な回数は見えますが、再送が何回あったかはその1スパンからは戻りません。

Google GenAI の Python 計装の README は、別の例を書いています。experimental と断ったうえで、SDK が1回の `interactions.create` を自動で複数のリクエストに分けて続ける（自動継続する）とスパンは1つになり、`gen_ai.usage.input_tokens` は各リクエストで再送されたプロンプトを含む、とあります。1本のスパンの入力トークンが、再送分を含んだ値になるということです。これは失敗時のリトライではなく自動継続ですが、この層でも `agentic.stage.attempt` は増えません。

```mermaid
flowchart LR
  bounce["review verdict bounce"]
  fail["tool exception"]
  auto["provider automatic retry"]
  bounce --> spans["new stage span in the same trace"]
  fail --> stop["ERROR on that span and stop the run"]
  auto --> fold["one inference span hides the retry count"]
```

レビューの差し戻しを、この自動リトライと同じ1スパンに畳まないでください。差し戻しは、アプリケーションが次の段階を始めた別の論理操作です。自動リトライの規定は論理操作の中の再送を隠すためのもので、段階の子スパンを禁じる文ではありません。子スパンを切らない実装にすると、成功した二重作業は親スパンの所要時間に溶けてしまいます。

## 成功したジョブの予算アラートをどう組むか

トークンの予算と差し戻しの回数は、別の信号にします。理由は、トークンのカウンタでは差し戻しを切り分けられないからです。

### トークンは GenAI の usage カウンタで数える

トークンは `gen_ai.client.inference.usage.input_tokens` と `output_tokens` を使います。規約の文書は、このカウンタはトレースのサンプリングの影響を受けない、と書いています。成功した推論と失敗した推論の両方について、取得できた既知の正の使用量を記録することが SHOULD です。使用量が返らなかった失敗から、消費ゼロを推定してはいけません。請求対象と消費対象の両方をプロバイダが返すときは、請求対象を記録します。

### 二重計上を避ける

二重計上には二つの経路があります。

- **スパン属性を足すとき**: agent スパン（`invoke_agent` などエージェント呼び出しのスパン）と inference スパンの両方に同じトークンが載ることがあり、全スパンの `gen_ai.usage.*` を足すと二度入ります。`gen_ai.operation.name` を `chat` や `generate_content` などの推論操作に絞ります
- **usage カウンタを足すとき**: 同じ推論を複数のサービスが報告することがあります。操作名を `chat` に絞っても、アプリと推論プロキシの両方が残ります。計上元の `service.name` を決めて絞ります

### カウンタの属性では差し戻しを切れない

usage カウンタの属性は、操作名、プロバイダ、モダリティ、条件付きの `error.type`、条件付きの `gen_ai.agent.name`、モデル、サーバ、推奨の `gen_ai.response.service_tier` です。`error.type` は、その推論操作がエラーで終わったときだけ付き、ジョブの成否や差し戻しは表しません。成功、差し戻し、attempt、会話、タスクは属性にありません。したがって「完了したジョブのうち、差し戻しがあったもの」のトークンだけを、このカウンタのラベルで切り出すことはできません。

`gen_ai.agent.name` は推論を要求したエージェントの名前で、ネストしているときは最も内側のエージェント名です。低カーディナリティ（値の種類が少ないこと）が必須で、`StateGraph` のような型名は非推奨、意味のある短い名前が無ければ付けません。安定しているからという理由だけで、ワークフローキー `plan-execute-review` をこの属性に載せるのは用途が違います。ワークフロー別の集計は、オーケストレータ側のメトリクスに持たせます。

### 差し戻しの頻度はオーケストレータが別に出す

差し戻しの頻度は、ワークフローを進めるランナー（オーケストレータ）が別のメトリクスとして出します。

- 段階ごとの差し戻し件数は、ワークフローキーと段階キーだけをラベルにしたカウンタで見る
- 完了ジョブのうち差し戻しがあった割合は、終了時にランナーが持つ `outcome` と `bounceCount` から、ジョブごとに1回だけ記録する。`complete` のとき、`had_bounce` を `bounceCount > 0` の真偽にしてカウンタを増やす
- 同じ期間の `had_bounce=true` を全完了数で割れば、`run_id` をラベルにせずに割合が出る。差分ハッシュもラベルにしない

`@opentelemetry/api` で書くと、たとえば次の形になります。メトリクス名は例です。MeterProvider を SDK で登録していないと、これらの呼び出しは何も記録しません。

```js
import { metrics } from '@opentelemetry/api';

const meter = metrics.getMeter('my-runner');
const stageBounces = meter.createCounter('workflow.stage.bounces');
const runsCompleted = meter.createCounter('workflow.runs.completed');

// レビューの判定が bounce のたびに
stageBounces.add(1, { workflow: 'plan-execute-review', stage: 'review' });

// 実行の終了時に1回だけ
if (outcome === 'complete') {
  runsCompleted.add(1, {
    workflow: 'plan-execute-review',
    had_bounce: bounceCount > 0,
  });
}
```

サンプルの Collector は batch のあと debug exporter と Jaeger へ送るだけで、スパン属性をメトリクスへ変える connector はありません。Jaeger にトレースが見えても、アラート用の時系列は別に作る必要があります。

### 尾部サンプリングで成功した差し戻しを捨てない

尾部サンプリング（tail sampling）は、トレースのスパンが揃うのを待ってから、残すか捨てるかを決める方式です。これを ERROR のトレースだけ残す設定にすると、差し戻しをエラーにしていない成功トレースは残りません。同梱の Collector の processor は batch だけで、尾部サンプリングはありません。導入するなら、`agentic.bounce.count` などの差し戻し属性や、ワークフロー名で残す規則を足します。

`tailsamplingprocessor` の README（main、2026-12-12 時点）によると、`status_code` には `ERROR` だけを指定できます。既定値は次のとおりです。

| 設定 | 既定値 | 意味 |
|---|---|---|
| `decision_wait` | 30 秒 | 判定まで待つ時間 |
| `num_traces` | 50000 | メモリに保持するトレース数 |
| `block_on_overflow` | false | 満杯だと判定前に古いトレースを捨てる |
| 判定キャッシュのサイズ | 0 | 判定済みトレースの記憶 |

判定がメモリ上の循環バッファに残っているあいだは、遅れて届いたスパンも元の判定を継承します。判定がバッファから消え、キャッシュが 0 のときだけ、改めて判定されます。別に判定されると、同じトレースのスパンの一部だけが残り、残りが捨てられることがあります。

スパンは終わった順に送られるので、実行が長いと、後の段階のスパンが判定の後に届くことがあります。サンプルの CLI は OTLP を batch で送り、デモの待ち時間はハンドラ内のミリ秒単位で、Collector への到着時刻とは別物です。attempt 2 のスパンが別に判定されるかは、Collector で見た到着の時間差と、判定がまだバッファに残っているかで決まります。`decision_wait` を長くするだけでは、遅延スパンが再判定されるとは限りません。設定は、差し戻しで残す規則を足したうえで、Collector に届くスパンの時間差を実際に見て決めます。

### エクスポートの失敗をワークフローの成否と分ける

前述のとおり、サンプルのテストは、送信を拒否されても outcome が `complete` のままで、`shutdown()` が返す `ok` が false になることを確認しています。一方、CLI は `shutdown()` の戻り値を捨てます。プロセスの終了コード 0 は、Jaeger がトレースを受け取った証明にはなりません。ブログも、サンプルの CLI は戻り値を見ない、と書いています。エクスポートの成否は、ワークフローの成否とは別に監視します。

### サンプルでは人の承認待ちのあいだスパンが開いたまま

同一プロセスでは、カスタムのハンドラが人の承認を待つ処理 `humanCheckpoint` を await するあいだ、段階スパンとワークフロースパンは開いたままです。処理をスパンで囲む補助関数 `inSpan` がスパンを終えるのは、処理のあとの finally だからです。待ち時間はそのまま段階とワークフローの所要時間に入ります。既定の4段階に人の承認はありません。

サンプルに欠けているのは、承認状態の永続化、タイムアウト、プロセス再起動後の再開、span link（別のトレースのスパンを参照する仕組み）です。ブログは、承認状態を保存し、元のトレースへリンクした新しいトレースで再開し、待ち時間をツールの実行時間と分けて報告する、と書いています。コードに span link を作る呼び出しは、code search では見つかりませんでした。プロセスの再起動や長い待ちがありうるランナーでは、スパンを開いたまま待たず、ブログの書くとおり状態を保存して新しいトレースで再開します。

## 自分のランナーに入れるときの手順

ここまでを、自分のエージェントランナーに入れるときの手順にまとめます。

1. 1プロセスのランナーでは、ワークフローを親、段階の試行を子、ツールを孫にする。差し戻しで最初の段階スパンを開き直さず、新しいスパンを始める
2. スパン名を GenAI 規約へ寄せるなら、ルートの `gen_ai.operation.name` を `invoke_workflow` にする。`review` と `execute` は定義済みの値に無いので、独自名だと文書に書く。`plan` は定義済みの値だが、自分で付ける。attempt と判定は規約外の追加属性として残す
3. 差し戻しは span status の ERROR にしない。ハンドラが投げた例外には ERROR と `error.type` を付ける
4. トークン予算は `gen_ai.client.inference.usage.*` を、計上元の `service.name` と推論の操作名で絞って見る。agent スパンの usage とは足さない。複数の層を比べるときはサービス別にし、同じ使用量を再合算しない
5. 差し戻しの頻度は、ワークフローキーと段階キーだけのカウンタで見る。差し戻しがあった完了ジョブの割合は、終了時に `had_bounce` を1回だけ記録する。実行 ID と差分ハッシュはラベルにしない
6. レビューを同じトレースに残すなら、W3C Trace Context を注入し、受信側で抽出して親にする。独立して始まる実行を結ぶときだけ、アプリが既に持つ作業項目 ID をスパン属性へ載せる。ブランチ名や差分から作業項目 ID を作らない
7. 尾部サンプリングで ERROR だけを残しているなら、差し戻しのあったトレースを残す規則を足す
8. エクスポートの `ok` を、ワークフローの成否と別に監視する。終了コード 0 をトレース到達の確認にしない
9. プロンプト、差分、例外メッセージはスパンに出さない。GenAI 規約が定めるプロンプトや応答本文の記録は、明示的に有効にしたときだけ動く opt-in の機能なので、そのままにし、予算アラートの条件には使わない
10. 共有ホストで同梱の compose をそのまま公開しない。ポート、認証、保管は別に用意する

逆に、段階スパンが要らない場合もあります。見たいものがプロバイダ SDK の論理推論1回の所要時間と、報告された使用量だけなら、1本の inference スパンと usage カウンタで足ります。ただし、再送の有無や回数は、その1スパンと論理回数からは戻りません。見たいものがマージ後の修正の有無だけなら、トレースではなくマージ後の変更履歴を数えます。この計装はその代わりにはなりません。

## まだ決まっていないこと

- `gen_ai.task.id` が採用されたとき、アプリ固有の属性名をどの名前へ移すか。レジストリに入る前の名前は固まっていないので、後で移す前提で文書に残しておく
- 段階別の差し戻し件数と、完了時の `had_bounce` の割合を、どの閾値で予算アラートにするか
- プロバイダの自動リトライで再送されたトークンを、差し戻しのトークンと予算上で分ける必要があるか。現行の usage カウンタには、その区別のラベルがない
- 承認待ちのあと新しいトレースへリンクするとき、リンク先を元のルートにするか、差し戻した段階にするか。サンプルは未実装

## まとめ

- CNCF ブログのサンプルは、ワークフロー実行をルート、段階の試行を子、ツールを孫にした3層のトレースを作ります。差し戻しは別の span ID の新しい段階スパンと `agentic.bounce.count` で残り、outcome は `complete` のままです
- 差し戻しは status ERROR にせず、ツールの例外だけを ERROR にして止めます。プロバイダ SDK の自動リトライは1本の推論スパンに畳まれる別の種類で、差し戻しと同じ扱いにしません
- トークンは GenAI の usage カウンタを計上元と操作名で絞って数え、差し戻しの頻度はオーケストレータが別のカウンタで出します。usage カウンタの属性では差し戻しを切れないためです
- サンプルはモデルを呼ばない決定的なデモで、属性 `agentic.*` は GenAI 規約ではなく、メトリクスも通知もありません。GenAI 規約自体もまだ Development です
- ERROR だけを残す尾部サンプリングは成功した差し戻しを捨て、終了コード 0 はトレースの到達を保証しません。監視するなら、どちらも別に手当てします

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- CNCF Blog, Prasanna Bableshwar (Atlassian), 2026-12-11. [How to trace multi-stage AI agent workflows with OpenTelemetry](https://www.cncf.io/blog/2026/12/11/how-to-trace-multi-stage-ai-agent-workflows-with-opentelemetry/)
- Atlassian Labs. [examples/otel-agent-workflows](https://github.com/atlassian-labs/agentic-development-starter-kit/tree/main/examples/otel-agent-workflows)
- Atlassian Labs. [workflows/plan-execute-review.json](https://github.com/atlassian-labs/agentic-development-starter-kit/blob/main/workflows/plan-execute-review.json)
- Atlassian Labs. [ADR-011](https://github.com/atlassian-labs/agentic-development-starter-kit/blob/main/docs/adr/ADR-011-opentelemetry-workflow-tracing.md)
- OpenTelemetry GenAI semantic conventions. [client inference](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/client-inference.md)
- OpenTelemetry GenAI semantic conventions. [agent spans](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md)
- OpenTelemetry GenAI semantic conventions. [metrics](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-metrics.md)
- OpenTelemetry GenAI semantic conventions. [token metrics](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-token-metrics.md)
- OpenTelemetry GenAI semantic conventions. [attribute registry gen-ai.md](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/registry/attributes/gen-ai.md)
- [semantic-conventions-genai#37 Generative AI Tasks](https://github.com/open-telemetry/semantic-conventions-genai/issues/37)
- [semantic-conventions-genai#409](https://github.com/open-telemetry/semantic-conventions-genai/issues/409) / [PR #410](https://github.com/open-telemetry/semantic-conventions-genai/pull/410)
- [Google GenAI Python instrumentation README](https://github.com/open-telemetry/opentelemetry-python-genai/blob/main/instrumentation/opentelemetry-instrumentation-google-genai/README.rst)
- [Tail sampling processor README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/tailsamplingprocessor/README.md)
