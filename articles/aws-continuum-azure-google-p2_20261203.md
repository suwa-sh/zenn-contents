---
title: "AWS Continuum for agentsの概要と3クラウドAIエージェント管理の注意点"
emoji: "🧭"
type: "tech"
topics: ["AWS", "AIAgent", "Security", "MultiCloud", "Governance"]
published: false
---

2026年12月1日、AWSはマルチクラウド環境で動くAIエージェントを自動検出して台帳化する「AWS Continuum for agents」を限定プレビューとして発表しました。本記事では、2026年12月3日時点のAWS公式発表・ドキュメント・IAMポリシー定義に基づき、AWS Continuum for agentsの機能と全体像、利用前に押さえておくべき注意点、そして実務で評価・導入する際の体制設計と判断基準を整理します。

![記事の全体像](/images/aws-continuum-azure-google-p2_20261203/overview.png)
*この記事の全体像。以下、順に解説します。*

## AWS Continuum for agentsとは

AWS Continuum for agentsは、AWSのセキュリティ・ガバナンス基盤である「AWS Continuum」を構成する一つのケイパビリティ（機能単位）です。AWS・Microsoft Azure・Google Cloudの3クラウド上で稼働しているAIエージェントの一覧（在庫）を自動で作成し、各エージェントの身元・権限・利用モデル・接続ツールとその裏づけとなる根拠を可視化します。

中央の台帳へ事前登録されていないエージェントも検出対象に含まれ、各エージェントが「意図した仕事を超えるアクセス権限」を持っていないかを判定してフラグを立てます。2026年12月1日時点では限定プレビューとして提供されており、利用可能なAWSリージョンは米国東部（バージニア北部）、米国西部（オレゴン）、欧州（フランクフルト）、欧州（アイルランド）の4つです。

### 主な特徴と仕組み

AWSの公式発表（What's NewおよびAbout Amazon）と、公開されているサービスリンクロール用IAMマネージドポリシー（AWSサービスが顧客アカウント内のリソースへアクセスするために使用する専用ロールの権限定義）から確認できる主な特徴は次のとおりです。

- **事前準備不要での在庫作成**: 開発者によるタグ付け、事前登録、コード変更を行わずに最新のエージェント在庫を作成します。
- **根拠付きの可視化**: 在庫の各項目について、エージェントの身元、権限、モデル、ツールと、それらを裏づける証拠を示します。
- **検出アプローチ**: Amazonの発表文では、コードの読み取り、エージェントが動作する仮想マシンの検出、接続先データソースの特定を通じて発見すると説明しています。
- **AWS Agent Registryへの公開**: AWS上では、Amazon EKSで動くエージェントを「AWS Agent Registry」（AWSのAIエージェント実行・管理基盤であるAmazon Bedrock AgentCoreの一機能で、エージェントの一覧表示や所有者の引き取り、一部ワークロードの検疫を担う台帳機能）へ公開し、所有者が引き取れる仕組みを持ちます。
- **サービスリンクロールの権限構成**: 2026年11月25日（UTC）に作成されたマネージドポリシー `AWSContinuumForAgentsServiceRolePolicy` は、EC2・ECS・EKS・Lambda・Bedrock・AgentCore・SageMaker・QuickSightなどのリソース列挙とIAMポリシーの読み取りを許可しています。加えて、EC2インスタンスとEBSボリュームへのスナップショット作成（`ec2:CreateSnapshots`）、`ContinuumForAgentsPurpose` タグキー限定のタグ付与（`ec2:CreateTags`）、同タグキーを持つスナップショットの削除（`ec2:DeleteSnapshot`）、スナップショットブロックの読み取り、条件付きでの `kms:Decrypt`、Amazon ECRからのコンテナイメージ取得、および `lambda:GetFunction` を許可しています。
- **除外タグによる拒否制御**: 同ポリシー内には `ContinuumForAgentsExcluded=true` タグによる拒否ルールが定義されています。EC2インスタンスへの付与はそのインスタンスの `ec2:CreateSnapshots` を、スナップショット自身への付与はそのブロック読み取りを、KMSキーへの付与はそのキーの `kms:Decrypt` をそれぞれ拒否します。
- **AWS側ポリシーの境界**: 同ポリシーの範囲には、AzureやGoogle CloudのAPI呼び出し、EC2インスタンスの停止、IAMアクセスキーの削除、請求先の変更といった操作は含まれていません。
- **料金と公開APIの現況**: AWS Continuumの価格ページでは、単価が記載されている対象はコード脆弱性、侵入テスト、ソフトウェア供給網（プレビュー）に限られており、2026年12月3日時点でagentsの単価と無料枠の記載はありません。また、2026年12月2日公開のAPIリファレンス（表題はAWS Continuum for Code Vulnerabilities）の操作一覧にも、操作名にAgentを含む在庫用APIは掲載されていません。

### 隣接機能を含めた概念構造

AWS Continuumの機能ページでは、複数のケイパビリティが一つのContinuum上に並び、それぞれが「環境の一つの共有理解」をもとに独自のループを走らせると説明しています。2026年12月1日にはagentsと並んで、侵害されたAWS資格情報の検疫やEC2隔離を担う「Continuum for threats」と、接続した導入経路でのパッケージ評価を担う「Continuum for software supply chain」も発表されました。また、2026年11月23日には、AIエージェントがツールと接続するプロトコルであるMCP（Model Context Protocol）やエージェント間通信プロトコルのA2A（Agent2Agent）、LLMの公開エンドポイント通信を検査する「AWS WAFのAI Security」が一般提供されています。さらに、AgentCoreの実行環境であるAgentCore Runtime上のワークロードについては、AWS Agent Registryが検疫機能を担います。

それぞれの役割分担を整理すると、次の構造になります。

```mermaid
flowchart TD
  subgraph continuum ["AWS Continuum"]
    agentsCap["Continuum for agents"]
    threatsCap["Continuum for threats"]
    supplyCap["Continuum for<br/>software supply chain"]
  end
  clouds["AWS・Azure・<br/>Google Cloudの実行環境"]
  agentsCap --> clouds
  agentsCap --> inventory["身元・権限・<br/>モデル・ツールの在庫"]
  agentsCap --> eksPub["EKS上のエージェントを<br/>Registryへ公開"]
  registry["AWS Agent Registry<br/>表示と所有者の引き取り"]
  eksPub --> registry
  runtimeRec["Registry内のAgentCore<br/>Runtime自動検出レコード"]
  runtimeRec --> quarantine["新規呼び出し拒否と<br/>実行中セッション停止"]
  threatsCap --> creds["侵害IAM資格情報の検疫と<br/>EC2隔離"]
  supplyCap --> install["接続済み導入経路での<br/>パッケージ評価"]
  waf["AWS WAF AI Security"]
  waf --> edge["API Gateway・ALB・<br/>CloudFrontのLLM/MCP/A2A"]
```

上段の `Continuum for agents` が担うのは「在庫の作成と過剰アクセスのフラグ」です。侵害時の資格情報検疫やEC2隔離は `Continuum for threats`、パッケージ導入時の遮断は `Continuum for software supply chain`、AgentCore Runtime上のセッション停止は `AWS Agent Registry`、公開エンドポイントの通信検査は `AWS WAF AI Security` と、それぞれ別の主体に分かれています。

## 注意点

発表直後の限定プレビューという性質上、見出しの表現やマーケティング資料の記述と、公式ドキュメント・IAMポリシー・利用規約の実態との間にはいくつか確認すべき差分があります。導入や評価を検討する前に、以下の5点を押さえておく必要があります。

### 1. 二次報道などの強い表現と公式発表の範囲の差

2026年12月3日のPublickeyの記事では「野良AIエージェントを許さず」「すべてのAIエージェントを自動的に検出」といった強い表現が見出しに使われています。しかし、AWS公式のWhat's Newが明記している範囲は、3クラウド上のエージェントを検出し、未登録のものを含めて一覧化し、意図を超えるアクセスをフラグするところまでです。

「許さない」に相当する自動停止や資格情報の失効は、agentsのWhat's Newには記載がありません。「すべて」の検出を保証する文言も、What's New、機能ページ、AWS News Blog（Matt Wood氏の記事）、About Amazonのいずれにも見当たりません（About Amazonでは、むしろ既存の課題として「すべてを見つける拡張可能な方法が無い」と述べています）。また、Publickeyの記事では、二次報道として「AWS Greenlight」という製品名によるAWS上エージェントのポリシー作成支援に触れていますが、公開されているAWS公式のWhat's New・AWS News Blog・About Amazonではagentsの文脈にGreenlightの製品名は登場しておらず、一次情報では確認できていません。

### 2. 「read-only」の表記とIAMポリシーの書き込み権限の乖離

AWS News Blogでは、Continuum for agentsを「read-onlyで、インストールするセンサーは不要」と説明しています。センサーのインストールが不要である点は変わりませんが、先述のサービスリンクロール `AWSContinuumForAgentsServiceRolePolicy` には、次の書き込み・削除系の権限が含まれています。

- `ec2:CreateSnapshots`（スナップショット作成）
- `ec2:CreateTags`（`ContinuumForAgentsPurpose` タグキー限定）
- `ec2:DeleteSnapshot`（タグキー `ContinuumForAgentsPurpose` が存在するスナップショットの削除）

このほか、スナップショットブロックの読み取り、暗号化ボリューム文脈での `kms:Decrypt`、ECRイメージやLambda関数コードの取得も許可されています。したがって、付与権限ベースで見ると「read-only」という表現とは字義どおりには揃いません。なお、`ec2:DeleteSnapshot` の条件はタグキー `ContinuumForAgentsPurpose` の存在だけであり、タグの値や作成者は条件に含まれていません。

また、除外タグ `ContinuumForAgentsExcluded=true` による拒否は、EC2インスタンス・スナップショット・KMSキーごとに個別の拒否文として書かれており、EBSボリューム自身に付けたタグはポリシー上の作成拒否には含まれていません。

プレビュー環境で実際にスナップショットが作成されるのか、作成頻度や本番I/Oへの影響がどの程度かは公開資料からは確認できません。ただし、Amazon EBSの一般的な仕様として、スループット最適化HDD（`st1`）やコールドHDD（`sc1`）ではスナップショット取得中に性能がベースラインまで低下し得ること、同一ボリュームで `pending` 状態のスナップショットが複数あると性能低下が起こり得ることがEBS利用者ガイドに記載されています。

### 3. AWS Agent Registryへの自動公開範囲とラベル要件

About Amazonの記事では、AWS上で動くエージェントを顧客のエージェントレジストリへ自動で追加し、アクセスポリシーやプロンプト保護、ガバナンスツールへつなぐと広く表現しています。一方、What's Newと機能ページが公開対象として名指ししているのは「Amazon EKS上で見つかったエージェント」であり、EKS以外の実行環境をContinuumがAWS Agent Registryへ自動公開するかは確認できていません。

さらに、AWS Agent Registry自身のEKS自動検出機能は、Kubernetes Deploymentの `metadata.labels` に `agent-registry.amazonaws.com/workload-type`（値は `AGENT` または `MCP`）が付いているものに限られます。未登録のEKSワークロードを一覧に表示する経路は、組織全体のエージェントを集約表示する機能であるfleet viewのWhat's Newでも「Continuum連携のプレビュー機能」として通常の自動検出と明確に分けられています。「タグなしでEKSの全ワークロードがRegistryの通常自動検出に入る」と解釈すると、公式ドキュメントの仕様と食い違います。

### 4. 限定プレビューにおけるSLA対象外とデータ保護・オプトアウト規約

AWS ContinuumのSLAページ（2026年10月22日最終更新）では、SLAが適用される場合の月間稼働率に応じたサービスクレジット（99.0%以上99.9%未満で10%、95.0%以上99.0%未満で25%、95.0%未満で100%。障害後の2回目の請求サイクル終了までにAWS Support Centerへ申請が必要）が定められています。

しかし、AWS Service Terms 2.1は「preview」とラベル付けされた機能をBeta Serviceと定義しており、2.2でBeta ServiceおよびBeta RegionにはSLAを適用しないとしています。さらに、2.4では別段の通知がない限りBeta Serviceを評価用途とし機微データの処理に使うべきではないこと、2.6では一般提供（GA）になる保証がないことが明記されています。Continuum for agentsの限定プレビューも、規約上はSLA対象外の評価機能という位置づけです。

データ保護についても確認が必要です。AWS Service Terms 50.3は、侵入テスト（旧AWS Security Agent）を除くAWS ContinuumのAI Contentについて、サービス改善のため利用リージョンの外へ保存し得ることに顧客の同意を求めています。これを拒否するオプトアウト手段は、AWS OrganizationsのAI services opt-out policyです。50.3の条文上、agentsを名指しで対象外とする除外規定はありません。

一方、User Guideのデータ保護ページはAWS Continuum全体に適用されるとしつつも、クロスリージョン推論はコード脆弱性と侵入テスト、オプトアウト説明はコード脆弱性、と節ごとに注記の範囲が分かれており、agentsの保存リージョンは記載されていません。同ガイドには「現時点ではサービス改善のためにAWS Continuum Contentを収集も保存もしていないが、将来収集し得る」と書かれています（なお、agentsにおいてどのデータがAI ContentやAWS Continuum Contentに該当するかの詳細範囲は、同規約およびガイド上では明記されていません）。

### 5. 現時点で未公開・未確認の仕様

2026年12月3日時点の公開一次情報では、次の事項が確認できていません。

- **Azure・Google Cloudの権限設定手順**: User GuideのIAM章には、顧客がAzureやGoogle Cloud側へ渡す読み取り権限の公式手順は掲載されていません。また、提供先の4リージョンはAWS側の提供リージョンであり、他クラウドの検出対象地理の上限や全拠点網羅の保証は明記されていません。
- **過剰アクセスの判定規則**: コード・モデル・フレームワーク・データアクセス権限を調べることはAbout Amazonに記載がありますが、「意図した仕事」の基準、比較規則、しきい値、偽陽性の定義は未公開です。
- **単価・クォータ・GA日程**: 料金体系、APIレート制限、エラーカタログ、一般提供の時期は未掲載です。
- **除外タグの運用手順**: `ContinuumForAgentsExcluded=true` の挙動はIAMマネージドポリシーのJSONから読み取れるものの、手順書としての解説は見当たりません。
- **ローカル端末の扱い**: 開発者のノートパソコン上で動くコーディングエージェントが在庫の対象内か対象外かは明記されていません（サービスロールに含まれるのはAWS APIのみで端末を列挙するAPIはありませんが、対象外と公式が保証しているわけでもありません）。
- **既知の脆弱性（CVE）**: 2026年12月3日にNVDのCVE検索APIをキーワード `AWS Continuum` で検索した結果は0件でした（ただし旧称や別名までは網羅していません）。

## 「見つける」と「止める」は別の主体が担う

マルチクラウド上の野良エージェント対策を考えるとき、最も重要なのは「在庫に載ってフラグが立つこと」と「実行を止める・権限を奪うこと」が別々のサービス・権限に分かれている点です。各操作の主体と公式が明記している範囲を比較すると、次のとおり整理できます。

| 操作 | 主体 | 公式が書く範囲 | 提供状態 |
|---|---|---|---|
| 在庫作成と意図を超えるアクセスのフラグ | Continuum for agents | AWS・Azure・Google Cloud。Registryへの公開対象として名指しされているのはEKS上のエージェント（EKS以外は未確認） | 限定プレビュー（AWSの4リージョン） |
| 侵害されたIAM資格情報の検疫とEC2隔離 | Continuum for threats | AWS環境。各対応種別はlearn mode（人がアクションを承認するモード）から始まり、種別ごとにenforce modeへ移行可能 | 限定プレビュー（バージニア北部・オレゴン・フランクフルト。アイルランドは記載なし） |
| 新規呼び出しの拒否と実行中セッションの停止 | AWS Agent Registryの検疫 | 自動検出がAgentCore Runtimeから作成したエージェントレコードのみ。自作レコードや他リソース種別は対象外 | fleet viewはRegistry対応リージョンで一般提供（検疫到達に5分超かかる場合あり） |
| 接続した導入経路でのパッケージ評価と遮断 | Continuum for software supply chain | 対応エコシステムのオープンソースパッケージ、MCPサーバ（What's New）、エージェントスキル（About Amazon）。接続済み導入経路のみ監視 | プレビュー |
| 公開エンドポイント上のLLM・MCP・A2A発見と検査 | AWS WAF AI SecurityとAPI GatewayのAPI Portal（公開エンドポイントの発見・検査） | AWS組織。API Gateway・ALB・CloudFront配下。MCP認識バージョンは `2025-06-18`・`2025-11-25`・`2026-07-28`、A2Aは1.0のみ | 2026-11-23に一般提供 |

実務上、次の3つの境界を見落とさないことが大切です。

1. **Registryの検疫は資格情報を失効させない**: AWS Agent Registryの検疫ドキュメントは、検疫が実行ロールや資格情報を失効させず、すでに他サービスへ送信済みの呼び出しも取り消さないと明記しています。侵害されたエージェントを確実に閉じ込めるには、実行ロールから権限を外す操作が別途必要です。
2. **費用表示は推定値であり、付け替え機能ではない**: 組織スコープのAgent RegistryにあるObservabilityタブでは、AgentCoreがスパンに記録した推定コスト・トークン・セッションを確認できます（対象はモデル推論と、AgentCoreの各機能であるRuntime・Memory・Gateway・Browser・Code Interpreter・評価）。しかし公式ドキュメントは「推定でありAWSの請求書ではないため、請求額はCost ExplorerやCost and Usage Reportを使うこと」と明記しており、タブを開くとAWS Agent Registryを管理するアカウントにCloudWatch Logs Insightsのクエリ料金が発生します。この機能自体もプレビューであり、他クラウドの請求や予算の付け替えを行うものではありません。
3. **過剰アクセスフラグだけで自動失効は組めない**: 過剰アクセスを判定する規則や偽陽性の定義が公開されていないため、フラグが上がっても「本当に過剰権限なのか、誤検知なのか」を一次情報の仕様だけで機械的に切り分けることは現時点ではできません。

## コーディングエージェントとMCPの権限管理はどこまで任せられるか

開発現場で使われるコーディングエージェントや、MCP・A2Aといったエージェント連携プロトコルのセキュリティ対策は、Continuum for agents単体に吸収できるものではありません。公式仕様に基づくと、防御の層は明確に分かれています。

- **導入前（サプライチェーン層）**: `Continuum for software supply chain` が、Continuumに接続した導入経路において悪意あるパッケージやMCPサーバ、エージェントスキルを評価し、拒否判定ならインストール前に遮断します。ただし、接続していない経路からの導入は監視対象外です。
- **通信境界（エッジ層）**: `AWS WAF AI Security` が、API Gateway・ALB・CloudFrontを通じて公開されたLLM・MCP・A2Aエンドポイントの通信を検査します。なお、Amazon Bedrock自身の `Converse` や `InvokeModel` APIはこのルールグループの認識対象外であるとWAFのドキュメントに明記されています。
- **稼働中の棚卸し（在庫層）**: `Continuum for agents` が、クラウド上の実行環境からエージェントの在庫を作り、どのツールや権限を持っているかを記録します。
- **実行隔離（サンドボックス層）**: エージェントプロセス自体の環境隔離をContinuumの在庫機能が代行するという公式記述はありません。プロセス隔離は既存のコンテナやサンドボックス機構で担保する必要があります。

このように、MCPの権限境界も「導入前の悪性検証（供給網）」「公開エンドポイントのメッセージ検査（WAF）」「稼働中エージェントのツール棚卸し（在庫）」「実行プロセスの隔離（サンドボックス）」という4つの異なる問いとして分けて設計する必要があります。

## 導入・評価に向けた実務上の判断基準と体制設計

現時点のAWS Continuum for agentsは、「執行を自動化するツール」ではなく「執行の前提となる台帳を先に整えるツール」として位置づけるのが妥当です。限定プレビューの評価や今後の導入を見据える場合、在庫と執行の担当を分けたうえで、次の6点を先に決めておくと安全に進められます。

1. **ディスク閲覧の可否と除外タグ設計をプレビュー参加前に決める**
   既定では除外されず、サービスリンクロールにスナップショット作成権限が付与されます。新規スナップショット作成を拒否したいEC2インスタンス、既存スナップショットのブロック読み取りを拒否したいスナップショット自身、復号を拒否したいKMSキーのそれぞれに `ContinuumForAgentsExcluded=true` を付与する運用を事前に定義します（EBSボリューム単体への付与ではポリシー上の作成拒否にならない点に注意してください）。
2. **サービス改善へのオプトアウト設定と機微データの切り分けを確認する**
   AWS Service Terms 50.3のリージョン外保存同意と、2.4の「Beta Serviceに機微データを載せるべきではない」という規約を踏まえ、エージェントのコードやディスク内容をサービス改善に使わせない場合はAWS OrganizationsのAI services opt-out policyを確認したうえで、評価対象アカウントを限定します。
3. **セッション停止担当と実行ロール権限剥奪担当を分ける**
   Agent Registryの検疫はAgentCore Runtimeの自動検出レコードのみを対象とし、資格情報の失効までは行いません。EKSや他クラウドのエージェントは検疫対象外であるため、「実行停止」と「IAMロールからの権限削除」の責任者を分けて手順化します。
4. **IAM資格情報の検疫はContinuum for threatsの承認フローへ寄せる**
   侵害されたAWS IAM資格情報の検疫は `Continuum for threats` の領域であり、`Continuum for agents` の過剰アクセスフラグそのものを自動執行する仕組みではありません。threats側のlearn modeを承認する担当者を明確にし、提供リージョンがagentsの4リージョン（アイルランドを含む）と一致しない点も踏まえて設計します。
5. **費用の付け替えを在庫導入の前提条件に置かない**
   RegistryのObservabilityタブはAgentCore利用の推定表示であり、AzureやGoogle Cloudの請求統合や請求先変更の機能ではありません。野良エージェントのコストをどの部門の予算へ計上するかは、在庫ツールの外側のガバナンスルールとして別途決めます。
6. **コーディングエージェントの隔離とMCP権限管理は層を分けたまま運用する**
   導入前検査は供給網機能、公開エンドポイントはWAF、クラウド実行主体の棚卸しはContinuum for agents、プロセス隔離は既存のサンドボックスという役割分担を維持し、在庫機能へ過度に期待を寄せない構成にします。

### 体制分割を見直す条件（逆転条件）

上記の担当分割は2026年12月3日時点の限定プレビュー仕様に基づいています。今後、次のいずれかが公式ドキュメントで明記されたタイミングで、運用体制と自動化の範囲を見直すとよいでしょう。

- Continuum for agentsの公式文書において、在庫の過剰アクセスフラグをトリガーに資格情報の失効やセッション停止を行う機能が明記されたとき
- AzureおよびGoogle Cloudの接続・権限設定手順と、在庫対象となる実行形態の網羅的な一覧がUser Guideに掲載されたとき
- 過剰アクセスを判定する具体的な規則・しきい値・偽陽性の扱いが公開されたとき

## まとめ

AWS Continuum for agentsは、AWS・Azure・Google Cloudの3クラウドに分散するAIエージェントの身元・権限・モデル・ツールを、事前登録やコード変更なしで台帳化し、過剰アクセスにフラグを立てる限定プレビュー機能です。

一方で、公式一次資料とIAMポリシーを確認すると、次の前提を押さえておく必要があります。

- **在庫と執行は分離されている**: セッション停止はAWS Agent Registry（AgentCore Runtimeのみ）、資格情報検疫はContinuum for threats、導入前遮断はContinuum for software supply chain、公開端点検査はAWS WAF AI Securityがそれぞれ担います。
- **権限と規約の事前確認が不可欠**: サービスリンクロールにはスナップショットの作成・削除や `kms:Decrypt` が含まれるため除外タグ設計が重要であり、限定プレビューはSLA対象外かつService Terms 50.3のオプトアウト確認対象です。
- **未公開仕様を前提に小さく評価する**: 過剰アクセスの判定規則、Azure/Google Cloudの公式接続手順、料金体系は未公開のため、まずは機微データを避けた評価アカウントで「執行の土台となる在庫」として検証するのが現実的です。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Introducing AWS Continuum for agents (Gated Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-agents-gated-preview/) (AWS What's New, 2026-12-01)
- [AWS is making a higher standard of security possible](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/) (Matt Wood, AWS News Blog, 2026-12-01)
- [AWS Continuum now provides end-to-end security for AI agents and software at machine speed](https://www.aboutamazon.com/news/aws/aws-continuum-end-to-end-security-ai-agents) (Chet Kapoor, About Amazon, 2026-12-01)
- [AWS Continuum Features](https://aws.amazon.com/continuum/features/)
- [AWS Continuum Pricing](https://aws.amazon.com/continuum/pricing/)
- [AWS Continuum FAQs](https://aws.amazon.com/continuum/faqs/)
- [AWS Continuum Service Level Agreement](https://aws.amazon.com/continuum/sla/) (Last Updated 2026-10-22)
- [AWS Service Terms](https://aws.amazon.com/service-terms/) (2.1–2.6, 50.3)
- [AWSContinuumForAgentsServiceRolePolicy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSContinuumForAgentsServiceRolePolicy.html)
- [Introducing AWS Continuum for threats (Gated Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-threats-gated-preview/) (AWS What's New, 2026-12-01)
- [Introducing AWS Continuum for software supply chain (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/) (AWS What's New, 2026-12-01)
- [AWS Agent Registry now includes fleet view for centralized agent governance](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/) (AWS What's New, 2026-12-01)
- [Quarantining workloads in AWS Agent Registry](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-quarantining-records.html)
- [Supported resource types for auto-detection](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-auto-detection-resource-types.html)
- [Viewing agent fleet cost and usage in AWS Agent Registry](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-cost-observability.html)
- [AWS WAF announces automated discovery and protection for LLM, MCP, and A2A endpoints](https://aws.amazon.com/about-aws/whats-new/2026/11/waf-ai-endpoint-discovery-protection/) (AWS What's New, 2026-11-23)
- [AWS WAF AI Security](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-ai-security.html)
- [Data protection in AWS Continuum](https://docs.aws.amazon.com/continuum/latest/userguide/data-protection.html)
- [AWS Continuum quotas](https://docs.aws.amazon.com/continuum/latest/userguide/quotas.html)
- [AWS Continuum for Code Vulnerabilities API Reference - Welcome](https://docs.aws.amazon.com/continuum/latest/APIReference/Welcome.html) (Last Published 2026-12-02)
- [AWS Continuum for Code Vulnerabilities API Reference - Actions](https://docs.aws.amazon.com/continuum/latest/APIReference/API_Operations.html)
- [Using service-linked roles for AWS Continuum](https://docs.aws.amazon.com/continuum/latest/userguide/using-service-linked-roles.html)
- [Software supply chain in AWS Continuum](https://docs.aws.amazon.com/continuum/latest/userguide/software-supply-chain.html)
- [Amazon EBS volume performance](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-performance.html)
- [Create a snapshot of an EBS volume](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-snapshot.html)
- [野良AIエージェントを許さず…](https://www.publickey1.jp/blog/26/aiawsazuregoogle_cloudaiaws_continuum_for_agents.html) (Publickey, 2026-12-03, 二次情報)
