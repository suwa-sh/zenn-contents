---
title: "成功で終わる差し戻しをOpenTelemetryの子スパンに残す"
emoji: "🔭"
type: "tech"
topics: ["OpenTelemetry", "Observability", "GenAI"]
published: false
---

2026-12-11 の CNCF（Cloud Native Computing Foundation）のブログは、計画、実装、レビューの多段ワークフローを OpenTelemetry で追う手順を示します。OpenTelemetry は、処理の区間を記録する枠組みです。実装例は Atlassian Labs の [agentic-development-starter-kit](https://github.com/atlassian-labs/agentic-development-starter-kit/tree/main/examples/otel-agent-workflows) にある `examples/otel-agent-workflows` です。パスの otel は、OpenTelemetry の略称です。モデル呼び出しの代わりに、待ち時間と固定結果を使います。手順の根拠は、待ちと固定結果で形が揃うデモと [ADR-011](https://github.com/atlassian-labs/agentic-development-starter-kit/blob/main/docs/adr/ADR-011-opentelemetry-workflow-tracing.md)（日付は 2026-10-14）です。ADR は設計上の決定を残す文書で、PROPOSED はその文書の状態です。この文書の status は、このあと出るスパンの終了状態とは別です。

この記事では、1回の実行を1本のトレースにし、差し戻しを別の子スパンとして残す切り方を整理します。

## 多段ワークフローのトレースとは

**トレース**は、1回のワークフロー実行を親子のスパンで表した木です。**スパン**は、開始から終了までの1区間の作業記録です。サンプルでは、1回の実行が1本のトレースになります。ルートがワークフロー、その子が段階の試行、孫がツール呼び出しです。

スパン名は3層です。

| 層 | スパン名 | 中身 |
|---|---|---|
| ワークフロー | `agentic.workflow.run` | 実行全体 |
| 段階 | `agentic.stage.{段階キー}` | その段階の1回の試行 |
| ツール | `agentic.tool` | ツール1回。種別は属性 `agentic.tool.name` |

**属性**は、スパンに付く名前と値です。名前はプロジェクト独自の `agentic.*` です。**GenAI 意味規約**は、生成 AI 向けの属性名を定める OpenTelemetry の文書です。README と ADR は、`agentic.*` をその規約とは別物だと書いています。ツール種別は `repository.read`、`source.edit`、`tests.run`、`review.inspect` です。`agentic.stage.attempt` は、同じ段階キーの何回目かを数えます。差し戻しのデモでは、execute の attempt が 1 と 2 になります。ここでの **bounce** は、レビューが実装へ差し戻す判定 `agentic.review.verdict=bounce` です。

差し戻しが1回ある実行は、次の木になります。段階スパンはどれもワークフローの直接の子です。2回目の実装は、1回目のスパンを開き直しません。

```mermaid
flowchart TD
  run["agentic.workflow.run"]
  plan["agentic.stage.plan<br/>attempt 1"]
  ex1["agentic.stage.execute<br/>attempt 1"]
  rv1["agentic.stage.review<br/>attempt 1"]
  ex2["agentic.stage.execute<br/>attempt 2"]
  rv2["agentic.stage.review<br/>attempt 2"]
  done["agentic.stage.done<br/>attempt 1"]
  run --> plan
  run --> ex1
  run --> rv1
  run --> ex2
  run --> rv2
  run --> done
  plan --> tread["agentic.tool<br/>repository.read"]
  ex1 --> tedit1["agentic.tool<br/>source.edit"]
  ex1 --> ttest1["agentic.tool<br/>tests.run"]
  rv1 --> trev1["agentic.tool<br/>review.inspect"]
  ex2 --> tedit2["agentic.tool<br/>source.edit"]
  ex2 --> ttest2["agentic.tool<br/>tests.run"]
  rv2 --> trev2["agentic.tool<br/>review.inspect"]
```

差し戻しと失敗は、終了状態の付け方が違います。**status** はスパンの終了状態です。ADR の PROPOSED や、意味規約の Development（文書が開発中であることを示す状態）とは別の言葉です。サンプルは、ツールが例外を投げたときだけ ERROR にします。表のイベントは、属性とは別に、その時点で起きたことを残す印です。

| 起きること | status | 残る印 |
|---|---|---|
| レビューの verdict が `bounce` | エラーにしない | 段階属性 `agentic.review.verdict=bounce`。ルートのイベント `agentic.workflow.bounce`。ルート属性 `agentic.workflow.outcome=complete` と `agentic.bounce.count=1` |
| ツールが例外を投げる | ツール、段階、ワークフローが ERROR | `error.type`。デモのテスト失敗は `TestCommandError`。outcome は `failed`。この経路は再実行しない |
| bounce 回数が上限を超える | エラーにしない | outcome を `escalated` にしてループを止める |

ワークフロー定義 `plan-execute-review` の `bounce_limit` は 3 です。**ランナー**は、この定義に沿って段階を実行するプログラムです。ランナーは、bounce の回数がこの値を超えると、実行全体の outcome を `escalated` にしてループを止めます。`escalated` は人への通知ではありません。

スパンに載るのは、段階キー、試行番号、ツール種別、判定、成果物の文字数、実行 ID です。プロンプト本文、成果物本文、ファイルパス、例外メッセージは載りません。テストは、直列化したスパン属性に、プロンプトや計画の見本である `MUST_FIX` と `# Plan`、それにテスト失敗の文言が無いことを確認します。

**exporter** は、トレースの送り先です。ワークフロー CLI の exporter は `console` と `otlp` だけです。インメモリ exporter は、テストとローカル診断がオブジェクトを注入します。**OTLP** は、トレースをコレクタへ送る OpenTelemetry のプロトコルです。**コレクタ**は、受け取ったトレースを次の送り先へ渡すプロセスです。既定 URL は `http://localhost:4318/v1/traces` です。同梱コレクタは **batch**（複数件をまとめて送る処理）のあと、debug exporter と Jaeger へ送ります。debug exporter は、中身を確認するための送り先です。Jaeger は、受け取ったトレースを見ておくための同梱の置き場です。Jaeger への送信は OTLP/gRPC です。gRPC は、HTTP の OTLP とは別の通信手順です。

依存の固定値は次のとおりです。`semantic-conventions` は、サービス名とバージョンの属性に使っています。

| 対象 | 値 |
|---|---|
| `@opentelemetry/api` | 1.9.1 |
| OTLP HTTP exporter | 0.223.0 |
| trace SDK | 2.12.0 |
| `semantic-conventions` | 1.38.0 |
| サンプル直下の engines | Node.js 18 以上 |
| lockfile の `@opentelemetry/sdk-trace-base@2.12.0` | `^18.19.0 \|\| >=20.6.0` |
| コレクタのコンテナイメージ | `otel/opentelemetry-collector-contrib:0.162.0` |
| Jaeger のコンテナイメージ | `jaegertracing/jaeger:2.22.0` |
| 公開ポート | 4318（上の OTLP URL と同じ番号）と 16686 |

ブログは、Node.js 24 でコマンドを試したと書きます。default branch の先端は 2026-10-17 で、otel 例の最終変更は 2026-10-14 の追加コミットです。`pushedAt` は、どこかのブランチへ最後に push した時刻です。その値の 2026-12-10 は、default branch の先端とは限りません。

親の決め方は `telemetry.js` の `startSpan` にあります。親スパンがあるとき、`trace.setSpan` で作ったコンテキストを `tracer.startSpan` の第3引数に渡します。このコンテキストは、その後の処理の **active context**（後続が「いまのスパン」として読む状態）にはなりません。**自動計装**は、アプリが書かなくても HTTP や DB の区間を足す仕組みです。それを子にぶら下げるには、呼び出しのあいだコンテキストを active にするか、プロセスをまたぐならトレースコンテキストを注入します。注入は、親を表す情報を送り先へ載せることで、次の節の W3C Trace Context がそれにあたります。ブログも、同じ区別を書いています。

GenAI 意味規約側の内部スパン名は、開発中の `gen_ai.invoke_agent.internal` です。これはサンプルのスパン名 `agentic.workflow.run` へ改名する指定ではありません。この文書の status は Development で、開発中であることを示します。スパンの終了状態でも、ADR の PROPOSED でもありません。アプリケーションが制御フローを決めるときは、その内部スパンの操作名属性 `gen_ai.operation.name` を `invoke_workflow` にします。LLM（この記事のモデル）がツール呼び出しで次の段階を決めるときは、同じ属性を `invoke_agent` にします。計画段階の操作名には、定義済みの値 `plan` があります。計画スパンで使うことが SHOULD です。**SHOULD** は規約上の推奨で、未指定のときに自動では付きません。`execute` と `review` は、この定義済みの値の一覧にはありません。

## 注意点

このサンプルは、待ちと固定結果でトレースの形を揃えるデモです。ADR-011 は、計装が生産性を上げたとは主張しない、と書きます。**計装**は、区間や使用量を記録として残すことです。**メトリクス**は、回数や使用量のように時間で集計する数値です。モデル呼び出しも、ワークフローのメトリクス発行もありません。`@opentelemetry/sdk-metrics@2.12.0` は、サンプルが直接依存するパッケージではなく、依存を固定した一覧（lockfile）の上で `@opentelemetry/otlp-transformer` 経由に入る版です。**Meter** はメトリクスを発行する API です。サンプル自身は Meter を作りません。2026-12-12 時点の `examples/otel-agent-workflows` に、`gen_ai`、スパンを結ぶ `addLink`、`Meter`、通知の `notify` という識別子はありません。

ブログの手順図は実装と合います。ADR の図は提案で、ツールスパンの名前を `agentic.tool.test` のように描きます。実装のスパン名は、常に `agentic.tool` です。人間の確認も、ADR は別スパン名で描きます。実装は段階属性 `agentic.checkpoint.human` で、既定の4段階はどれも false です。

ワークフロー JSON の `escalation_action` は `notify_human` です。ランナーはこのフィールドを読みません。4回目の bounce で実行全体の outcome を `escalated` にして止まります。通知は送りません。ブログも、通知も人への連絡も無い、と書きます。

段階属性 `agentic.stage.outcome` の代入は、bounce 以外を `complete` にします。例外で抜けた段階には、この属性は付きません。失敗は status と `error.type` が表します。段階の判定 `escalate` は、実行全体の `escalated` とは別です。verdict が `escalate` の段階は、outcome 属性が `complete` のまま、verdict 属性だけが `escalate` になります。`notify_human` は、そのどちらでも人を呼びません。

ローカルの Jaeger はインメモリです。compose ファイルは、コレクタと Jaeger をまとめて起動する定義です。そこにデータ用ボリュームは無く、コンテナを作り直すとトレースは消えます。公開ポートをループバック（そのマシン自身からだけ届く縛り）に縛る記述は無く、コレクタから Jaeger への gRPC は `tls.insecure: true` です。これは、その通信で TLS の検証をしない設定です。ブログは、信頼できる開発機で使い、共有ホストではポート制限、認証、保管を別に足せ、と書きます。

Node.js の下限は、サンプル直下の engines と `sdk-trace-base` の engines で違います。サンプル直下の「18 以上」だけを満たす版は、lockfile 側の 18.19.0 未満になり得ます。

GenAI 意味規約の release `v0.1.0` は 2026-11-21 に公開され、2026-12-12 に読んだ main の先端コミットは 2026-12-11 です。旧ドキュメント URL は、リポジトリ [open-telemetry/semantic-conventions-genai](https://github.com/open-telemetry/semantic-conventions-genai) へ移った案内になっています。`agentic.*` を、GenAI 規約の属性としてバックエンドへ期待すると、名前が合いません。

`had_bounce` は、完了したジョブで bounce が1回以上あったことを、終了時に1回だけ数えるための真偽です。サンプルの属性名ではありません。まだ規約になっていないものは、次の置き方にしておきます。

| 未固定のこと | いま置けること |
|---|---|
| `gen_ai.task.id` が採用されたときの移し先 | 属性レジストリ（意味規約が定める属性名の一覧）に入る前の名前は未固定。アプリ固有の属性名のまま残し、後で移す前提を文書に書く |
| 段階別の bounce 件数と、完了時の `had_bounce` の閾値 | 割合は終了時のカウンタで、`run_id` なしに出せる。閾値の数値は資料に無い |
| プロバイダ（モデルを呼ぶ SDK）の自動リトライで再送されたトークンと、レビュー差し戻しのトークン | トークンは、入力と出力の使用量の単位。現行の usage カウンタには、その区別のラベルが無い |
| 承認待ちを新しいトレースへリンクするときのリンク先 | 元のルートか、差し戻した段階か。サンプルは未実装 |

## 親はワークフロー実行にする

同一プロセスの1回の起動では、親をエージェント（ここではモデル）のターン（1回の応答）ではなく、ワークフロー実行にします。子に段階の試行を置きます。完了したトレースを開くと、1回目の実装と2回目の実装が並びます。ターンを唯一の親にすると、レビューの往復はその1回の応答の内側に入り、1回目と2回目は別の子として並びません。開いて見えるのは、その応答の成功結果です。

GenAI 規約のルートフラグ `gen_ai.agent.invocation.root` は、同一プロセス内の別 invocation（そのプロセスで始まった呼び出し）の中で動いていないときだけ true にします。属性説明はそう書きます。遠隔に親があっても、そのプロセスの最外の invocation なら true になり得ます。サンプルの `agentic.bounce.count` は、verdict を処理したランナーが、その実行のルートへ書く回数です。レビュー担当のプロセスが別でも、呼び出し元が `bounce` を受け取れば回数は増えます。

ルートの操作名は、親をワークフロー実行にしたことと揃えます。スパン名 `agentic.workflow.run` はそのまま残し、操作名属性 `gen_ai.operation.name` を `invoke_workflow` にします。段階の操作名 `review` と `execute` は定義済みの値に無いので、独自名だと文書に書きます。`plan` は定義済みの値で、未指定のときに自動では付きません。`agentic.stage.attempt` と `agentic.review.verdict` は、規約外の追加属性として残します。

トレースが1本に続くかは、プロセスの境界とは別の条件です。**W3C Trace Context** は、送信側が注入し、受信側が抽出して親に使う、プロセスをまたぐ親の伝え方です。注入すれば、レビューは同じトレースに残ります。注入が無ければ、レビューは別のトレースとして始まります。そのとき、作業項目 ID が、独立して始まった複数の実行を後から結びます。

この結び方の案が [semantic-conventions-genai#37](https://github.com/open-telemetry/semantic-conventions-genai/issues/37) です。2026-12-12 時点で open で、題名は Generative AI Tasks です。2026-09-01 のコメントは、外部タスク `org/repo#123` に対して triage、実装、レビューがトレース aaa、bbb、ccc に分かれ、`gen_ai.task.id` を各スパンへ載せる、と図にしています。`gen_ai.conversation.id` はメッセージのまとまりで、外部タスクの寿命とは限りません。`gen_ai.workflow.name` は定義名で、インスタンスではありません。識別子は、計装対象が既に持っているときだけ付けます。トレース ID、ブランチ名、リクエストのハッシュから作業項目 ID は作りません。2026-06-27 のコメントも、ブランチ名、PR 文、コミットの形から作業項目を復元するのは、squash（複数コミットを1つにまとめる）、rebase（コミットの付け替え）、detached HEAD（ブランチから離れた作業コピー）、複数 issue、PR 前の失敗で壊れる、と書いています。git の SHA を、作業項目 ID とは別の内容属性として残すことまでは、このコメントは禁じていません。

同じトレースに乗せる親の伝え方は、上の W3C Trace Context です。作業項目 ID 用の `gen_ai.task.id` は、2026-12-12 時点の main の属性レジストリには `gen_ai.task` として載っていません。アプリが issue やチケットの ID を持っているなら、スパン属性として伝播できます。メトリクスのラベルにはしません。1作業項目が1系列（ラベルの組み合わせごとに分かれる集計の列）になり、列の数が作業の数だけ増えるためです。

[#409](https://github.com/open-telemetry/semantic-conventions-genai/issues/409)（conversation id を workflow スパンへ載せる件）は 2026-08-07 に completed で閉じ、同じ日に [PR #410](https://github.com/open-telemetry/semantic-conventions-genai/pull/410) が merged になっています。現行の内部スパン属性表には `gen_ai.conversation.id` があります。会話 ID は、タスク ID の代わりにはなりません。

## やり直しとして残すのは bounce だけ

このサンプルがやり直しとして残すのは、レビューの verdict が `bounce` のときだけです。ランナーは `bounce_target`（この定義では `execute`）へインデックスを戻し、その段階の attempt を増やし、新しいスパンを始めます。

テストコマンドの失敗は、やり直しではありません。例外でワークフロー全体が `failed` になり、2回目の execute は始まりません。同一差分への再実行は、属性にありません。成果物はプロセス内の変数に残り、スパンに出るのは文字数だけです。差分ハッシュや git の SHA から作業項目 ID を作ることは、Issue 37 のコメントが避けます。SHA を、作業項目 ID とは別の内容属性として残すことまでは禁じていません。やり直しの定義は、レビューが `bounce` を返したこと、またはランナーが `bounce_target` へ戻したことに置きます。テスト失敗や、ファイル内容が同じことには置きません。

プロバイダ SDK（モデルを呼ぶ SDK）の自動リトライは、第三の種類です。GenAI の client inference スパンは、アプリから見た1回のモデル呼び出しです。規約は、その論理操作を、自動リトライを含めて応答完了か失敗まで1スパンにすることが SHOULD だと書きます。[client-inference.md](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/client-inference.md) がそう書きます。`gen_ai.invoke_agent.internal` も同じ文を持ちます。`gen_ai.invoke_agent.inference_calls` は、論理推論1回を、リトライ回数やプロバイダへのリクエスト数に関係なく 1 として数えます。論理的な回数は見えます。再送が何回あったかは、その1スパンからは戻りません。

[Google GenAI の Python 計装 README](https://github.com/open-telemetry/opentelemetry-python-genai/blob/main/instrumentation/opentelemetry-instrumentation-google-genai/README.rst) は、別の具体例を書きます。`interactions` 系は experimental だと断ったうえで、SDK が `interactions.create` を複数リクエストへ自動継続するとスパンは1つになり、`gen_ai.usage.input_tokens` は各リクエストで再送されたプロンプトを含む、とあります。この名前はスパンに付く使用量で、集計用の `gen_ai.client.inference.usage.*` とは別の記録です。これは失敗時の再送一般ではなく、1回の作成呼び出しを複数リクエストへ分けて続けることです。この層では `agentic.stage.attempt` は増えません。

レビューの差し戻しを、この自動リトライと同じ1スパンに畳みません。差し戻しは、アプリケーションが次の段階を始めた別の論理操作です。自動リトライの規定は、その論理操作の中の再送を隠すためのものです。段階の子スパンを禁止する文ではありません。子を切らない実装にすると、成功した二重作業は親の所要時間に溶けます。

```mermaid
flowchart LR
  bounce["review verdict bounce"]
  fail["tool exception"]
  auto["provider automatic retry"]
  bounce --> spans["new stage span<br/>same trace"]
  fail --> stop["ERROR on that span<br/>stop the run"]
  auto --> fold["one inference span<br/>hides retry count"]
```

## 成功したジョブの予算は二つの信号に分ける

トークンの予算と、差し戻しの回数は、別の信号にします。

トークンは、モデルが扱った入力と出力の使用量の単位です。集計に使う名前は `gen_ai.client.inference.usage.input_tokens` と `output_tokens` です。これはスパンに付く `gen_ai.usage.*` とは別の、使用量カウンタです。サンプルはモデルを呼ばないので、どちらもサンプルのトレースには出ません。**サンプリング**は、記録の一部だけを残すことです。文書は、このカウンタがトレースのサンプリングの影響を受けない、と書きます。成功した推論と失敗した推論の両方について、取得できた既知の正の使用量を記録することが SHOULD です。使用量が返らなかった失敗から、消費ゼロは推定しません。請求対象と消費対象の両方をプロバイダが返すときは、請求対象を記録します。

二重計上には二つの経路があります。

| 経路 | 切れ目 |
|---|---|
| スパン属性 `gen_ai.usage.*` を足す | `gen_ai.operation.name` を `chat` や `generate_content` などに絞る。agent スパンと inference スパンの両方に同じトークンが載ることがあり、全スパンを足すと二度入る |
| usage カウンタ | 同じ推論を複数のサービスが報告し得る。計上元の `service.name` を決めて絞る。操作名だけを `chat` にしても、アプリと推論プロキシの両方が残る |

このカウンタの属性は、操作名、プロバイダ、モダリティ、条件付きの `error.type`、条件付きの `gen_ai.agent.name`、モデル、サーバ、推奨の `gen_ai.response.service_tier` です。`error.type` は、その推論操作がエラーで終わったときだけ付きます。ジョブの成否や bounce は表しません。成功、bounce、attempt、会話、タスクは属性にありません。したがって「完了したジョブのうち、差し戻しがあったもの」のトークンだけを、このカウンタのラベルでは切れません。`gen_ai.agent.name` は、推論を要求したエージェントの名前で、ネスト時は最内のエージェント名です。載せてよいのは、値の種類が少ない名前だけです。`StateGraph` のような型名は非推奨です。意味のある短い名前が無ければ付けません。安定しているという理由だけで、ワークフローキー `plan-execute-review` をこの属性に載せる対象ではありません。ワークフロー別の集計は、ランナーが出す別のメトリクスに持たせます。

差し戻しの頻度は、ランナーが別に出します。段階ごとの bounce 件数は、ワークフローキーと段階キーだけのカウンタで見ます。完了ジョブのうち差し戻しがあった割合は、終了時にランナーがメモリ上に持っている `outcome` と `bounceCount`（スパン属性の名前ではありません）から、ジョブごとに1回だけ記録します。`complete` のとき `had_bounce` を `bounceCount > 0` の真偽にして増やします。同じ期間の true を全完了で割れば、`run_id` をラベルにせず割合が出ます。差分ハッシュもラベルにしません。

サンプルのコレクタは batch のあと、debug exporter と Jaeger へ送ります。**connector** は、スパンをメトリクスへ変えるコレクタの部品です。同梱コレクタに、その connector はありません。Jaeger にトレースが見えても、アラート用の時系列は別に作ります。

**尾部サンプリング**は、トレースが終わるまで待ってから残すか捨てるかを決めるコレクタの処理です。ERROR だけにすると、bounce をエラーにしていない成功トレースは残りません。残すなら、bounce の付いたトレースを残す規則を足します。同梱コレクタの **processor**（送り出す前にトレースへかける処理）は batch だけで、尾部サンプリングはありません。足したあとも、同じ実行の遅い区間は先の決定を引き継ぐことがあります。[tailsamplingprocessor の README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/tailsamplingprocessor/README.md)（main、2026-12-12 に取得）では、`status_code` に `ERROR` だけを指定できます。`decision_wait` は決定まで待つ時間で、既定は 30 秒です。`num_traces` は、そのあいだ保持するトレース数の上限で、既定は 50000 です。`block_on_overflow` の既定は false で、満杯だと決定前に古いトレースを捨てます。決定キャッシュの既定サイズは 0 です。決定が循環バッファに残っているあいだ、遅れて届いたスパンは元の決定を継承します。決定がバッファから消え、キャッシュが 0 のときだけ、改めて判定します。デモの待ちはハンドラ（段階の処理を実行する関数）内のミリ秒で、コレクタへの到着時刻ではありません。OTLP の CLI は batch 送信を使います。attempt 2 が別判定になるかは、到着の時間差と、決定がまだバッファに残っているかで決まります。コーディング作業が常に 30 秒を超える、という実測は、この資料にはありません。

エクスポートの失敗は、ワークフローの成功と分けます。偽の exporter を使ったテストは、拒否しても outcome が `complete` のままで、`shutdown().ok` が false になることを確認します。見ているのは診断と shutdown の JSON で、そこに拒否メッセージとして渡した文字列 `secret-value` がありません。スパン属性は見ていません。CLI は `shutdown()` の戻りを捨てます。プロセスの終了コード 0 は、Jaeger がトレースを受け取った証明にはなりません。ブログも、サンプル CLI は戻りを見ない、と書きます。

**span link** は、別のトレースへの参照です。同一プロセスでは、カスタムハンドラが `humanCheckpoint` を await するあいだ、段階スパンとワークフロースパンは開いたままです。`humanCheckpoint` は、人間の確認を待つ処理です。`inSpan` がスパンを終えるのは、処理のあとの finally です。既定の4段階に人間承認はありません。サンプルに無いのは、承認状態の永続化、タイムアウト、プロセス再起動後の再開、span link です。ブログは、承認状態を保存し、元のトレースへリンクした新しいトレースで再開し、待ち時間をツール実行と分けて報告する、と書きます。2026-12-12 時点のサンプルコードに、span link の呼び出しはありません。

## まとめ

1プロセスのランナーでは、ワークフローを親、段階の試行を子、ツールを孫にします。差し戻しは最初のスパンを開き直さず、新しい子スパンに残します。回数そのものは、サンプルの `agentic.bounce.count` に残ります。完了ジョブのうち差し戻しがあった割合は、サンプルには無い `had_bounce` を、終了時に自分で1回だけ足して数えます。span status の ERROR は、ハンドラが投げた例外に付けます。デモではテスト失敗が `TestCommandError` になります。`escalated` はループを止めた印で、人への通知ではありません。

トークン予算は `gen_ai.client.inference.usage.*` を、計上元の `service.name` と inference の操作名で絞って見ます。agent スパンの usage とは足しません。差し戻しの頻度は、ワークフローキーと段階キーだけのカウンタで見ます。実行 ID と差分ハッシュはラベルにしません。

同じトレースにレビューを残すなら、W3C Trace Context を注入し、受信側が抽出して親にします。独立して始まる実行を結ぶときだけ、アプリが既に持つ作業項目 ID をスパン属性へ載せます。持っていなければ空のままにします。ブランチ名や差分からは作りません。尾部サンプリングで ERROR だけを残しているなら、bounce の付いたトレースを残す規則を足します。エクスポートの `ok` は、ワークフローの成否と別に見ます。プロンプト、差分、例外メッセージはスパンに出さず、共有ホストで同梱 compose をそのまま公開しません。

見たいものがプロバイダ SDK の論理推論1回の所要時間と、報告された使用量だけなら、段階スパンは足さず、1本の inference スパンと usage カウンタで足ります。再送の有無や回数は、その1スパンと論理回数からは戻りません。見たいものがマージ後の修正有無だけなら、数えるのはトレースではなく、マージ後の変更履歴です。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- CNCF Blog, Prasanna Bableshwar, Atlassian, 2026-12-11. [How to trace multi-stage AI agent workflows with OpenTelemetry](https://www.cncf.io/blog/2026/12/11/how-to-trace-multi-stage-ai-agent-workflows-with-opentelemetry/)
- サンプル。 [examples/otel-agent-workflows](https://github.com/atlassian-labs/agentic-development-starter-kit/tree/main/examples/otel-agent-workflows)。追加コミットは 2026-10-14。ワークフロー定義は [plan-execute-review.json](https://github.com/atlassian-labs/agentic-development-starter-kit/blob/main/workflows/plan-execute-review.json)
- [ADR-011](https://github.com/atlassian-labs/agentic-development-starter-kit/blob/main/docs/adr/ADR-011-opentelemetry-workflow-tracing.md)。status は PROPOSED、日付は 2026-10-14
- OpenTelemetry GenAI semantic conventions。 [client inference](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/client-inference.md)、[agent spans](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md)、[metrics](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-metrics.md)、[token metrics](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-token-metrics.md)。main を 2026-12-12 に読んだ。release v0.1.0 は 2026-11-21。文書 status は Development
- 属性レジストリ。 [gen-ai.md](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/registry/attributes/gen-ai.md)
- [semantic-conventions-genai#37](https://github.com/open-telemetry/semantic-conventions-genai/issues/37) は 2026-12-12 時点で open。[#409](https://github.com/open-telemetry/semantic-conventions-genai/issues/409) は 2026-08-07 に completed で closed。会話 ID を workflow スパンへ載せる [PR #410](https://github.com/open-telemetry/semantic-conventions-genai/pull/410) は同日 merged
- [Google GenAI Python instrumentation README](https://github.com/open-telemetry/opentelemetry-python-genai/blob/main/instrumentation/opentelemetry-instrumentation-google-genai/README.rst)
- [Tail sampling processor README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/tailsamplingprocessor/README.md)
