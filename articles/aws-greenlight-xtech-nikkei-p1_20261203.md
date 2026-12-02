---
title: "AWS Greenlightの自動推論と実行時ゲートで決める禁止ルールの置き場"
emoji: "🚦"
type: "tech"
topics: ["AWS", "AIAgent", "Bedrock", "Security", "Cedar"]
published: false
---

AIエージェントに実務を委任するとき、禁止ルールをプロンプトやスキル本文（エージェントへの指示書）に書くだけでは、モデルの解釈揺れや見落としを完全には防げません。2026年12月1日（米国時間）にAWSがプレビュー発表した**AWS Greenlight**（ドキュメント上の製品名は **AWS Greenlight for Agents**）は、ルール案の作成・有効化前の自動推論による検査・実行時のツール呼び出し制御を組み合わせ、エージェントの行動境界をモデルの外側へ切り出す仕組みです。

本記事では、AWSの公式ユーザーガイドや発表資料に基づき、AWS Greenlightの仕組み、発表表現と仕様の間にある注意点、遮断の単位と検証主体の切り分け、そしてスキル本文と実行時ゲートのどちらに禁止ルールを置くべきかの判断基準を整理します。

:::message
本記事は2026年12月3日時点のプレビュー公開資料に基づいています。仕様・提供リージョン・利用条件は今後変更される可能性があります。
:::

![記事の全体像](/images/aws-greenlight-xtech-nikkei-p1_20261203/overview.png)
*この記事の全体像。以下、順に解説します。*

## AWS Greenlightとは

AWS Greenlightは、コーディングエージェントに手順書や自然言語のルール、記録済みのツール呼び出し履歴を渡してポリシー案を作成させ、有効化前に**自動推論（Automated Reasoning）**で検査し、人が承認したポリシーを実行時の制御基盤へ適用するプレビューサービスです。

ここで登場する主な用語とコンポーネントは次のとおりです。

- **Dogwood**: AWSのオープンな認可ポリシー言語であるCedarを拡張し、同一セッション内の過去イベントなど履歴に依存する条件を記述できるようにしたポリシー言語です。
- **自動推論（Automated Reasoning）**: ポリシーとツールスキーマを形式論理へ変換し、ソルバを使って「ルールに反するツール呼び出し列が成立しないか」を数学的に探索する検証手法です。
- **Amazon Bedrock AgentCore Gateway**: AIエージェントからのツール呼び出しを仲介し、搭載されたポリシーエンジンで各要求を許可または拒否（deny）するマネージドなゲートウェイです。
- **Strands Box**: シェルコマンドやツール呼び出しといったエージェントの各アクションを仲介し、Dogwoodポリシーに基づいて実行時に許可・拒否を決定する実行環境です。
- **AWS Context**: AWSアカウント内の知識ベースや設定情報を検索する仕組みで、Greenlightではポリシー案を作る際の入力元として利用できます。

### 全体構造と処理の流れ

AWS Greenlightでは、「有効化前のポリシー作成・検査」と「実行時の許否判定」が別の役割として分離されています。

```mermaid
flowchart TD
  sources["手順書・自然文・<br/>記録済みツール呼び出し"] --> draft["コーディングエージェントが<br/>Dogwood案を作成"]
  draft --> checks["Greenlightサービスによる<br/>有効化前の自動推論検査"]
  checks --> human["人が版を承認"]
  human --> mode["適用モードを選択<br/>Gateway: log only / enforce<br/>Strands Box: enforce"]
  mode --> gw["AgentCore Gateway<br/>ポリシーエンジン"]
  mode --> box["Strands Box"]
  agent["AIエージェント"] --> req["ツール呼び出し要求"]
  req --> gw
  req --> box
  gw --> decision["要求を許可またはdeny"]
  box --> decision
```

ポリシー案を書くのはコーディングエージェント上のLLMであり、自動推論の検査を実行するのがAWS側のGreenlightサービスです。実行時にツール呼び出しを許可するかdenyするかを決めるのは、ポリシーが適用された先のAgentCore GatewayポリシーエンジンまたはStrands Boxです。そのため、Greenlightサービス自体が停止しても、すでにポリシーが適用されたエンジン上のエージェントは動作を継続します。

### 入力・対応環境と6段階のワークフロー

ポリシー作成の入力には、文書化された手順書、平易な英語の指示、記録済みのツール呼び出し履歴、アカウントがAWS Contextを利用している場合はその検索結果を使います。開始時のプロンプト例は `govern my agent` で、対応するコーディングエージェントは **Kiro**、**Claude Code**、**Codex** です。

Dogwoodのポリシー案を書く推奨モデルとして、公式のセットアップガイドでは **Claude Opus 5.5**、**OpenAI GPT-6.1 Sol**、**Claude Sonnet 5.5**、**OpenAI GPT-6.1 Terra** が挙げられています。

作業は対象エージェントの指定から入力元・確認事項・方針決定を経て承認・適用へ進む6段階（**Agent → Sources → Clarifications → Decisions → Approval → Enforcement**）で進みます。Approval（承認）はポリシーの版を保存する操作であり、エンジンを拒否モード（enforce）へ切り替える操作は別に行います。公式ガイドでは、コーディングエージェントの一括自動許可オプション（Kiroの `--trust-all-tools`、Claudeの `dontAsk` / `bypassPermissions`、Codexの `--yolo` / `--approve-for-me`）は使わず、承認と適用を必ず人が確認する手順が示されています。

### 有効化前の5種類の検査と判定ステータス

作成したポリシーは、有効化する前に最大5種類の検査にかけられます。

| 検査種別 | 内容と上限 |
|---|---|
| **Validation** | ツールスキーマとの整合性チェック |
| **Simulation** | 記録済みツール呼び出しの再生（記録がある場合。対象が元から持つ分を含め同時最大40ポリシー） |
| **Analysis** | ポリシー集合全体を対象とした自動推論による分析 |
| **Property checks** | 記録に無い呼び出し列も含めた性質の検査（ポリシー間の重複検査と合わせ、対象が元から持つ分を含め最大200ポリシー。ツール数が多い対象では減少） |
| **Test cases** | 履歴に依存するポリシー向けの例示セッション2件による確認 |

ポリシー1件の長さ上限は10,000文字で、上限を超えるポリシー集合は送信前に拒否されます。

検査の結果は次の6種類のステータスで返されます。

- `Verified`: 検証済み
- `Verified assuming`: ポリシー・スキーマ・記録上の前提を置いたうえで検証済み
- `Verified not replayed`: 記録済み呼び出しの再生なしに検証済み
- `Holds only for these spellings`: 完全一致や `like` で指定した綴りのみで成立
- `Not verified`: 未検証
- `Inconclusive`: 合格でも失敗でもない判定

公式の例では、「USD 500.00を超える返金は、同一セッション内で管理者承認の呼び出しが完了するまで拒否する」というポリシーが示されています。ソルバは有効化前に、管理者承認なしに返金が通ってしまう呼び出し列がセッション内に存在しないかを探索します。Gatewayにおけるセッションの識別には、HTTPヘッダ `x-amzn-bedrock-agentcore-policy-session-id` が使われます。

### 実行時モード・提供リージョン・データ取り扱い

AgentCore Gatewayにはポリシー単位のモードとエンジン全体のモードがあり、`log only`（拒否したであろう呼び出しを記録する観察モード）と `enforce`（違反する呼び出しをdenyする強制モード）を使い分けられます。また、製品ページでは新規エージェントについて、利用者が承認していないツールとネットワーク接続先を持たない設計（deny-by-default）と説明されています。

その他の運用仕様は次のとおりです。

- **対応リージョン**: `us-east-1`、`us-east-2`、`us-west-2`、`eu-central-1`、`eu-west-1`、`eu-north-1`、`ap-southeast-2` の7リージョン（2026年12月1日発表時点）。
- **費用**: 公式ガイドに記載されている費用は、AgentCore Gateway、CloudWatch Logs、Amazon S3など利用するAWSリソース分です。GatewayごとにCloudWatchダッシュボード `PolicyBuilder-gateway-id` が1つ作成され、アカウント内の4個目以降のダッシュボードはCloudWatchの課金対象になります。
- **データの取り扱い**: 記録済み呼び出し・ポリシー・ツールスキーマは検査のたびにプロジェクトリージョンのGreenlightサービスへ送信されますが、サービス側には保存されないと公式のdata-handlingガイドに記載されています。自由文はコーディングエージェントのモデルに渡す前にプレースホルダへ置換される一方、識別子に見える値は記録どおり渡されます。文書本文はコーディングエージェントのモデル提供者へ送信され、AWS Context検索は `us-east-1` のAWS ContextとBedrock knowledge basesへ送信されます。シミュレーション結果用のS3バケットは同一アカウント・同一リージョンに配置され、新規作成時は `greenlight-results-account-id-region` が提案されます（既存バケットも利用可能）。

## 注意点

AWSの発表文や報道では強い表現が使われる一方、公式ユーザーガイドの制約事項や契約条件と照らし合わせると、保証される範囲には明確な境界があります。

### 発表表現・報道と一次仕様のギャップ

| 発表・報道での表現 | 一次資料が裏付ける範囲 |
|---|---|
| **first-of-its-kind（この種では初めて）** | 2026年12月1日のAbout Amazon記事がプレビューの自動推論サービスとして記述。ただしAWS社内でも2025年12月にAgentCore Policy（AgentCore Gatewayのポリシー機能）のドキュメント追加、2026年3月にGA、2026年9月30日にDogwood Local Engine（Dogwoodポリシーをローカルで評価するエンジン）のブログ公開がある。他社製品を含めた世界初であるかは未確認 |
| **mathematical certainty / absolute certainty / 誤解釈の余地なし** | 検査結果には `Verified assuming`、`Holds only for these spellings`、`Inconclusive` がある。アナライザが見るのはポリシー・スキーマ・記録上の前提のみ。実際にエージェントが送る引数、実ディレクトリ、IAM、ツールの実戻り値、ポリシー外の制御は見ない。自動推論が示す呼び出し列の例（トレース）は「ポリシーがその列を止めない」意味であり「実際に起きる」意味ではない。セッションは履歴なしで始まると仮定する |
| **数時間、場合によっては数分で導入可能** | 初回案の作成はGetting startedガイドで約10分、ヘルプデスクのサンプルはSetting upガイドで約7分に加え初回ログ取得に最大15分。ただし、その時間内に検査が必ず `Verified` になるとは限らない |
| **17社が利用中** | About Amazon記事で挙げられた17社（Accenture、Datadog、Delta Air Lines、Salesforce、ServiceNowなど）は `already looking to use`（利用を検討中）の文脈。個社ではDeltaが `plans to use`、LoanLogicsが `planning to use` / `will verify`、Paylocityが `exploring`。現在形で利用中と書かれているのはSalesforce（自社AIエージェント基盤Agentforceの規則を数学的に検査するために利用中）のみ |
| **LoanLogicsの95%短縮** | 製品ページの顧客引用にある数値だが、主語はAmazon Bedrockと自動推論による「ガイドライン変更から本番ルール化までの時間」。Greenlightについては `Next ... can verify` と未来形で述べられており、Greenlight単体の実績ではない |
| **ハーネスの外でルールを適用** | 2026年12月1日の発表群は「エージェントの推論ループの外」に強制を置く意味で使用。一方、2026年9月30日のDogwood Local Engineブログは「ツール呼び出しを仲介してallow/denyを実行する層」をharnessと呼んでいる。同じ語が逆向きの層を指しているため、固定のアーキテクチャ用語として扱わない方が安全 |
| **自然言語を自動推論が検証し実行時に照合** | 二次報道（ITmedia NEWSなど）の冒頭要約では有効性検証と実行時照合が一文に圧縮されている。一次ガイドでは「LLMによる案作成」「有効化前の自動推論検査」「人の承認」「エンジンによる実行時の決定的評価」が明確に分かれている |

### 形式手法そのものの限界

IEEE Spectrum（2026年12月1日）の報道では、形式手法の研究者であるAndré Platzer氏が「非形式の英語から形式仕様への正しい翻訳自体は形式的に保証できない」「形式手法が証明するのは仕様に違反しないことであり、仕様が本当に望む振る舞いであることではない」「結果は完全無欠（airtight）ではない」と指摘しています。同記事では、AWSのCami Novelli-Killeen氏も「ポリシー策定は一度で終わる作業ではない」と述べています。

### プレビュー契約と未確認事項

公式ガイドの各ページでは、AWS GreenlightはAWS Service Terms上のPreview（Beta Service）に位置づけられています。AWS Service Terms（2026年11月30日更新版）では、Beta Service一般に次の条件が適用されます。

- SLAは適用されない（2.2節）
- 別途通知がない限り評価目的の提供であり、機微なデータの処理には使用すべきでない（should not）（2.4節）
- 現状有姿（AS IS）での提供であり、一般提供（GA）は保証されない（2.6節）

また、2026年12月3日時点で以下の項目は公式ページが存在しない（HTTP 404）か非公開であり未確認です。

- Greenlight自体の単価、SLAページ、クォータ、APIリファレンス（`pricing`、`sla`、`quotas.html`、`APIReference` 各URLはHTTP 404）
- 一般提供（GA）時期、RPM上限、`greenlight:` のIAMアクション一覧
- 実行時のライブ呼び出し内部でソルバが再実行されるか（ガイドは有効化前の検査として記述）
- 日経クロステック記事の会員限定本文（公開見出しとリードのみ確認）

## 遮断の単位と検証主体の切り分け

実務でGreenlightのような仕組みを評価する際は、「何が遮断の単位か」「誰が何を検証しているか」「どこに抜け道が残るか」を分解して見る必要があります。

### 遮断の単位はツール呼び出し要求とアクション

AgentCore Gatewayにおける遮断の単位は、ツール名だけでも会話全体でもなく、**ツール呼び出しの要求**です。ツールスキーマに定義された引数と、同一セッション内に記録された過去の呼び出し履歴が判定条件に入ります。Strands Boxでは、シェルコマンドやツール呼び出しといった各アクションが単位になります。

先述の返金ポリシーであれば、「返金ツールの金額引数」と「同一セッション内に管理者承認ツールの呼び出し履歴があるか」という構造化された事実が判定対象になります。

### 自然言語の検証は3つの主体に分かれる

公式ガイドは「ソルバが自然言語の文を直接検証する」とは書いていません。処理は次の3主体に分かれます。

1. **ポリシー案の生成（コーディングエージェント上のLLM）**: 手順書、自然言語の指示、記録済みの呼び出し履歴からDogwoodポリシー案を書く。
2. **有効化前の性質検査（Greenlightサービスの自動推論ソルバ）**: ポリシーを形式論理へ変換し、セッション内の呼び出し列にルール違反の経路がないかを探索する。人が承認すると版が保存される。
3. **実行時の許可・拒否判定（Gatewayポリシーエンジン／Strands Box）**: 適用済みポリシーに基づき、各ツール呼び出しを実行前に決定的に評価する。製品ページやWhat's Newでは主語をGreenlightに寄せて「すべての呼び出しを決定的にチェックする」と表現していますが、ユーザーガイド上の実行主体はポリシーエンジンとStrands Boxです。

### ゲートで閉じられない領域と数値比較の罠

ゲートが構造化された事実として観測できない規則は、要件整理の段階で `Not enforceable` に残ります。代表例は、必要な事実を示すツール呼び出しが存在しない場合や、SQL・コマンドラインなど自由文の意味に依存する場合です。公式ガイドでも、SQLの「データを変更しない」という規則はクエリ文字列の検査だけでは信頼できないとし、読み取り専用のデータベースユーザーを使う対策を提案しています。

また、Clarifications（確認段階）で「エージェントの申告を信じる（Trust the agent）」を選ぶと、たとえばレシート番号が空欄の呼び出しは止められても、エージェントが番号をねつ造した呼び出しは止まりません（該当ポリシーには `Trusts the agent` が付与されます）。`Holds only for these spellings` の場合も、完全一致や `like` で指定した綴りに対してしか成立しません。

数値比較にも公式が明記する落とし穴があります。

- **Gatewayの小数4桁丸め**: 判定中リクエストの金額は比較前に小数4桁へ丸められます。そのため `more than 500.0` と書くと `500.00004` が通過します。公式の回避策は「500.0以上（`>= 500.0`）」と書くか、セント単位の整数フィールドを使うことです。過去の呼び出し履歴とツール出力は丸められません。
- **指数表記の扱い**: `1e-6` のような指数表記を含む呼び出しは、安全側に倒れて拒否（fail closed）されます。
- **Strands Boxとの差異と上限値**: Strands Boxは金額を64-bit浮動小数として扱うため、Gatewayの4桁丸めは起きません。一方、大きすぎる上限値（Strands Boxや後続ポリシーが読むツール出力では `92,233.7204` 以上、Gatewayのツール応答では `274,877,906,944` 以上）は `Verified` になりません。

### 拒否後の再開とエンジン迂回経路

公式ガイドには、denyされた同一のツール呼び出しを人がボタン一つで再開（resume）する機能は記載されていません。拒否後にガイドが示す操作は、コーディングエージェントへ `what did it deny?` や `what would it have denied?` と尋ねてログを確認し、ポリシーを修正して再承認することです。Dogwood Local Engineの解説でも、deny時はツールが実行されずレスポンスイベントも返らないとされています。人が承認して続行する業務フローを組む場合は、同一呼び出しの再送ではなく「承認ツールの呼び出し」などの後続アクションとして設計する必要があります。

さらに、ポリシーエンジンを経由しない経路や履歴の分断は、この強制の外側に残ります。

- **IAM権限による直接呼び出し**: エージェントの実行ロールがGateway外からAWS APIへ直接アクセスできる場合、ポリシーを迂回できます。Greenlightの権限検査は、指定した**AgentCore Runtime**（エージェント本体を実行する環境）とGatewayの実行ロールを推奨権限と比較するだけで、別Gatewayへの到達可否やリソースベースポリシー、権限境界、AWS Organizationsのポリシー制御（サービス制御ポリシーのSCP、リソース制御ポリシーのRCP）、他アカウントは見ません。Greenlight自身がIAM権限や認証情報を書き換えることもありません。
- **ネットワークの迂回**: AgentCore Runtimeがインターネットへ直接出られる構成はGateway迂回の原因となるため、公開ネットワークモードは検査で不合格になります。ただしネットワーク検査が確認するのは推奨VPCエンドポイントの有無までであり、意図したGatewayへ繋がっているか、エンドポイントポリシーの内容、IPv6、TCP/UDP以外の通信は見ません。
- **raw HTTPパススルー**: 生のHTTPリクエストをそのまま中継する経路（例: AgentCore Runtimeのraw HTTPパススルー）にはツール名も構造化入力もありません。enforce後に利用者が明示的な許可ポリシーを足さない限りGatewayは拒否しますが、許可を足すと引数条件のない経路が開きます。
- **セッションIDの付け替え**: 呼び出し側が `x-amzn-bedrock-agentcore-policy-session-id` を新しい値に変えても要求自体はポリシーエンジンを通りますが、回数制限や先行承認が参照する履歴は新しいセッションとして初期化されます。
- **Strands Boxの履歴保存と更新タイミング**: Strands Boxは履歴を約1秒に1回まとめて保存するため、クラッシュや停止で直近イベントを失うと回数制限などの過去依存ポリシーが後続を通す可能性があります。また、ポリシー更新後の時間条件に更新前のイベントは遡って入りません。
- **プラットフォーム変更の非検知**: 検査が置く前提は特定時点のプラットフォーム仕様に基づいており、その後のプラットフォーム変更をGreenlightは自動検知しません。

## スキル本文と実行時ゲートの役割分担と採用判断

ここまでの仕様と限界を踏まえると、エージェント運用の設計では「禁止ルールをすべてプロンプトから消す」「すべてゲートに任せる」という二択ではなく、規則の性質ごとに正本を切り分けるのが現実的です。

### 規則の種類ごとの置き場

| 規則の種類 | 正本とする場所 | スキル本文（プロンプト）に書くこと |
|---|---|---|
| **ツール名・スキーマ上の引数・同一セッションの過去履歴で表現できる禁止** | AgentCore Gatewayや同等の実行時ゲートのポリシー | 禁止の文面自体は二重管理を避けるため置かない。代わりに、拒否された後に許可される次の呼び出し（人の承認ツールなど）と、それがポリシー上どの事実を満たすかを書く |
| **自由文の意味（SQL、シェルの中身、規制文言の解釈）** | ツール側の構造化（読み取り専用DBユーザー、整数セント、列挙フィールド）または人の確認 | 「ゲートが証明した」とは書かない。構造化された事実だけをゲートの条件として扱う |
| **エージェントの自己申告（ツールが返さない識別子）** | 実在確認を返す専用ツールを追加するまでは、ゲートでもスキルでも閉じない領域として扱う | `Trust the agent` ではねつ造を防げない前提を明記し、実在確認が必要な識別子はツール設計で担保する |

同じ禁止文をスキル本文と実行時ポリシーの両方に書くと、片方だけを修正したときに乖離する二重管理が起きます。Gatewayで導入を進める際は、まず `log only` モードで「実際に何が拒否されるはずだったか」を観察してから `enforce` へ切り替える段階運用が安全です（Strands Boxには `log only` がないため、観察フェーズはGateway側の手順になります）。

### 金融規制ワークロードと採用見送り条件

金額上限・承認の有無・実行回数・宛先のようにスキーマへ落とせるルールは、実行時ゲートのポリシーを正本にできます。一方で、解釈が分かれる規制ガイドライン本文そのものは構造化・人の判断に残り、ゲートの `Verified` ステータスを「規制要件を満たした証明」とみなすべきではありません。

また、2026年12月3日時点の条件では、**本番の金融規制ワークロードへのAWS Greenlight採用は見送る**判断が妥当です。見送りの根拠は次の4点です。

1. 対応リージョンに東京リージョン（`ap-northeast-1`）が含まれていない
2. プレビュー（Beta Service）でありSLAが適用されない
3. AWS Service Terms 2.4節で、別途通知がない限り評価目的であり機微データの処理には使うべきでないとされている
4. Greenlight自体の単価が未公表（価格ページがHTTP 404）である

現時点では、評価用アカウント・非機微データを用いて、自社のツールスキーマのうちどこまでが `Verified` になり、どこが `Not enforceable` に落ちるかを検証する用途にとどめるのが安全です。

### 判断を見直す逆転条件

今後、以下のいずれかが公式仕様として変わった場合は、スキル本文と実行時ゲートの境界を引き直す価値があります。

- 公式ガイドが「実行時のライブ呼び出しごとにソルバが証明する」仕様へ更新された場合
- 拒否された同一のツール呼び出しを人が承認して再開する公式操作が提供された場合
- `Not enforceable` の定義から自由文が外れ、クエリやコマンドの意味検証が正式サポートされた場合
- 東京リージョン対応、GA化、単価・SLAの公開が揃った場合（本番採用の再検討）

## まとめ

AWS Greenlightは、コーディングエージェントにDogwoodポリシー案を書かせ、有効化前に自動推論で検査し、人の承認を経てAgentCore GatewayやStrands Boxで実行時にツール呼び出しを強制する仕組みです。

ただし、自動推論が検査するのは有効化前のポリシーとスキーマの範囲に限られ、自由文の意味・エージェントのねつ造申告・IAMやネットワークの迂回経路・セッションIDの付け替えまでは閉じられません。スキーマと履歴に落ちる禁止ルールは実行時ゲートへ寄せてスキル本文との二重管理を避け、自由文や規制解釈はツールの構造化と人の判断に残す切り分けが実務上の鍵になります。プレビュー期間中は評価環境での境界検証にとどめ、GA化と料金・SLAの公開を待って本番採用を判断するのが安全です。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [日経クロステック: AWS、AIエージェントの逸脱動作を「自動推論」で制御 ハーネス外でルール適用（公開見出し・リード）](https://xtech.nikkei.com/atcl/nxt/column/18/03840/120200002/)
- [AWS Documentation: What is AWS Greenlight for Agents?](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html)
- [AWS Documentation: Getting started with AWS Greenlight](https://docs.aws.amazon.com/greenlight/latest/userguide/getting-started.html)
- [AWS Documentation: Limitations (AWS Greenlight)](https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html)
- [AWS Documentation: Setting up AWS Greenlight](https://docs.aws.amazon.com/greenlight/latest/userguide/setting-up.html)
- [AWS Documentation: Data handling (AWS Greenlight)](https://docs.aws.amazon.com/greenlight/latest/userguide/data-handling.html)
- [AWS Documentation: Troubleshooting (AWS Greenlight)](https://docs.aws.amazon.com/greenlight/latest/userguide/troubleshooting.html)
- [AWS Greenlight 製品ページ](https://aws.amazon.com/greenlight/)
- [AWS Greenlight FAQs](https://aws.amazon.com/greenlight/faqs/)
- [AWS What's New: AWS Greenlight (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/)
- [About Amazon: AWS Greenlight automated reasoning for AI agents](https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents)
- [AWS Open Source Blog: Introducing the Dogwood Local Engine](https://aws.amazon.com/blogs/opensource/introducing-the-dogwood-local-engine-temporal-governance-for-agent-actions/)
- [AWS Documentation: Amazon Bedrock AgentCore Policy](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html)
- [AWS Service Terms](https://aws.amazon.com/service-terms/)
- [Cedar Policy Documentation: Data types](https://docs.cedarpolicy.com/policies/syntax-datatypes.html)
- [ITmedia NEWS (2026-12-02)](https://www.itmedia.co.jp/news/article/2612/02/2000003614/)
- [IEEE Spectrum: AWS Greenlight formal logic agents (2026-12-01)](https://spectrum.ieee.org/aws-greenlight-formal-logic-agents)
