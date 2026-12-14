---
title: "AWS Ops Agent for FinOpsの組織横断コスト分析と権限設計"
emoji: "🧾"
type: "tech"
topics: ["AWS", "FinOps", "IAM", "Organizations", "CostManagement"]
published: false
---

AWS のコストと使用量を自然言語で調べられる公開プレビュー機能として、AWS Ops Agent for FinOps が提供されています。管理アカウントや委任管理者から AWS Organizations 全体のコストを横断的に分析でき、エンジニア向けの AWS Ops Agent からも同じエージェントへ質問できるようになりました。

この記事では、2026年12月14日の [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-ops-agent-for-finops-preview-analyze-costs-across-your-organization-in-aws-organizations-and-ask-cost-questions-from-aws-ops-agent/) および公式ドキュメントに基づき、AWS Ops Agent for FinOps の仕組みと、導入前に押さえるべき注意点、権限・データ範囲・監査の設計ポイントを整理します。誰が質問を開け、回答にどのアカウントのどの粒度が入るかを設計する立場に向けて書いています。なお、対象は公開プレビュー段階の機能であり、一部の仕様や課金条件は変更される可能性があります。

![記事の全体像](/images/aws-ops-agent-aws-amazon-p4_20261215/overview.png)
*この記事の全体像。以下、順に解説します。*

## AWS Ops Agent for FinOps とは

AWS Ops Agent for FinOps は、AWS のコストと使用量を自然言語で質問できる公開プレビューのエージェントです。2026年12月2日の [What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-finops/) で AWS FinOps Agent から改名されましたが、IAM のマネージドポリシー名、サービスリンクロール名、`finops-agent` のアクション接頭辞は従来のまま残っています。

このエージェントは、AWS Organizations の管理アカウント、または組織横断管理を委任された 1 つのメンバーアカウント（委任管理者）から、組織内アカウントのコスト、使用量、CloudWatch メトリクス、CloudTrail のアクティビティを読み取ります。さらに、AWS 管理の SQL 分析層である Billing and Cost Management Data Hub（以下 Data Hub）を接続すると、リソース、タグ、IAM プリンシパルの単位で質問できます。2026年12月14日のアップデートでは、Savings Plans の推奨と購入分析もスキルとして追加されました。

### 2 つの利用面とエージェントの接続構造

利用者が質問を送る入口は 2 つあります。

- **FinOps 自身のコンソールと Web アプリ**: チャット、自動化、定期レポート、Jira 連携、Slack 連携を扱う専用面です。
- **AWS Ops Agent の FinOps スペシャリスト**: エンジニアが運用作業に使う AWS Ops Agent の作業単位である Agent Space に、FinOps 専用の連携機能（FinOps スペシャリスト）を接続して質問する面です。

1 つの Agent Space は、FinOps 側の実行・管理単位である FinOps エージェントスペースを 1 つだけ接続できます。複数の Agent Space から同じ FinOps エージェントスペースを共有することも可能です。ただし接続は同一アカウントかつ `us-east-1` リージョン内に限られます。

### 質問の実行とデータ取得のロール構造

AWS Ops Agent for FinOps では、質問を開ける主体と、実際の請求・運用データを読む主体が分離されています。人がチャットを送ると、まずサービス側が会話処理用の「オペレーターロール」を引き受けます。そのうえで、データ取得にはエージェントの種類に応じた別のロールが使われます。

- **アカウント単位のエージェント**: 顧客が作成する IAM ロール（信頼先は `finops-agent.amazonaws.com`、マネージドポリシーは `FinOpsAgentAgentPolicy`）を使用します。
- **組織横断のエージェント**: データアクセスに AWS 管理のサービスリンクロール `AWSServiceRoleForFinOpsAgent`（ポリシーは `AWSFinOpsAgentServiceRolePolicy`）を使用します。顧客作成のエージェントロールは渡しませんが、オペレーターロールは別途必要です。

また、Data Hub をそのエージェントで有効にしている場合はリソース単位の行が回答に使われ、無効にしている場合は Cost Explorer API によるサービスとアカウントの粒度になります。AWS Ops Agent のチャットから質問した場合も、接続先の FinOps エージェントスペースの設定に従います。

```mermaid
flowchart TD
    dev["開発者"] --> opsChat["Ops Agent のチャット"]
    finopsUser["FinOps 担当"] --> webApp["FinOps の Web アプリ"]
    opsChat --> turn["質問送信（CreateTurn）"]
    webApp --> turn
    turn --> operator["オペレーターロール"]
    operator --> kind{"エージェントの種類"}
    kind --> customerRole["顧客のエージェントロール<br/>（アカウント単位）"]
    kind --> slr["サービスリンクロール<br/>（組織横断）"]
    customerRole --> explorer["Cost Explorer など"]
    slr --> explorer
    customerRole --> hub{"Data Hub 有効"}
    slr --> hub
    hub --> rows["リソース単位の行"]
    explorer --> coarse["サービスとアカウントの粒度"]
```

### Data Hub とデータ保存・推論の前提

Data Hub は、AWS の詳細な請求データ形式である CUR 2.0（Cost and Usage Report 2.0）の辞書に従うスキーマ `cost_usage` を SQL で照会できるマネージド層です。アカウントごとに作成できるデータセットは 1 つです。プレビュー中に対象となる請求ビュー（アカウントごとに参照できる請求データのまとまり）は、作成アカウントの既定の請求ビュー（primary billing view）に限られます。

データセットを管理アカウントで作成すると、後から組織に参加するアカウントも含めて組織全体が対象になります。一方、メンバーアカウントで作成したデータセットはそのアカウントだけを覆います。アカウント単位のエージェントは自アカウントのデータセットを読み、組織横断のエージェントは信頼されたアクセス（trusted access）を通じてデータセットを持つアカウントの `AWSServiceRoleForFinOpsAgent` を引き受けて読み取ります。

履歴の保持期間は当月と直前 12 か月分で、粒度は時間単位・リソース単位です。制御プレーン、およびコンテキスト（エージェントに渡すファイル等）・会話・成果物などの状態データの保存先は `us-east-1` であり、商用リージョンの分析を行います。推論には Amazon Bedrock のクロスリージョン推論が使われ、リクエストは米国の地理的範囲の外には出ません。

### 利用者ポリシーと承認の境界

各利用面に必要な権限と、操作時の承認ルールは次のとおりです。

- **Web アプリの利用者**: [Setting up IAM](https://docs.aws.amazon.com/finops-agent/latest/userguide/setting-up.html) ガイドに載っている利用者向けサンプルポリシー（サンプル名 `FinOpsAgentWebAppPolicy`、AWS マネージドポリシーとしては存在しません）を基にしたポリシーを付与します。内容はエージェントの表示とワンタイムのログインセッション取得が中心で、エージェントの作成・削除は含まれません。
- **Ops Agent の Agent Space ロール**: 接続先 FinOps エージェントスペースに対する `finops-agent:CreateConversation`、`CreateTurn`、`GetTurn`、`CancelTurn` の 4 アクションを付与します。Data Hub 関連のアクションはこのロールには不要です。
- **操作時の承認要否**: 読み取りクエリやチャット起点の Slack 投稿は承認なしで実行されます。チャットおよび都度実行（オンデマンド）からの Jira チケット作成・コメントには承認が必要ですが、スケジュールやイベント駆動の自動化ではチケットごとの承認は求められません。

## 注意点

公式ブログやガイドには、導入判断の前に範囲や前提を確かめておくべき点が複数あります。

### 利用実績の数値は定義のない自己申告

2026年12月14日の [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-ops-agent-for-finops-preview-analyze-costs-across-your-organization-in-aws-organizations-and-ask-cost-questions-from-aws-ops-agent/) は、6月のプレビュー開始以降に 1.5 万超の「agent spaces」（原文表記）と数十万件の自動タスクがあったと記載しています。ただし、これは 2026年12月14日時点の AWS の自己申告であり、Ops Agent 側と FinOps 側の区別を含む集計定義、削除済みを含むか、顧客数との対応関係は示されていません。What's New や [Quotas](https://docs.aws.amazon.com/finops-agent/latest/userguide/quotas.html) には同じ記載はなく、Quotas の既定値（アカウントとリージョンあたりエージェント 1 つ、引き上げは Support ケース）からも内訳は読み取れません。

### IAM プリンシパル単位の分析は Bedrock 推論に限定される

同じ News Blog には「cost by resource, by tag, or by IAM principal」との記述があります。しかし [CUR 2.0 辞書](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html) の `line_item_iam_principal` 列は、Amazon Bedrock のモデル推論を実行したプリンシパルの IAM ARN を記録する列であり、CUR 2.0 の export で IAM principal data を有効にした場合にのみ値が入ります。2026年11月20日の [Cloud Financial Management ブログ](https://aws.amazon.com/blogs/aws-cloud-financial-management/ask-aws-finops-agent-resource-level-cost-questions-with-aws-billing-and-cost-management-data-hub-preview/) も、Data Hub スキーマ内の同列が Bedrock のモデル推論かつ有効化時のみであることを明記しています。

一方で Data Hub 自体は顧客が作成した CUR export を読み込まない仕様であり、CUR 2.0 export で追加列を含めるための `INCLUDE` 設定が Data Hub の列を直接埋めるのかは [Data Hub ユーザーガイド](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/data-hub.html) に明記されていません。ブログの一文だけを見て「全 AWS サービスの呼び出し元 IAM ARN が常に返る」と解釈しないよう注意が必要です。

### 料金は 3 層に分かれ、スペシャリスト経路の扱いが未確定

料金は次の 3 つに分かれます。

1. **FinOps 側・Data Hub 側**: ユーザーガイド上、AWS Ops Agent for FinOps と Data Hub はいずれもパブリックプレビュー中は無償とされています。
2. **下流の AWS API**: エージェントが呼び出す AWS API には通常のリクエスト単価がかかります。なお [ユースケースと料金の注記](https://docs.aws.amazon.com/finops-agent/latest/userguide/chatting-with-finops-agent.html) によると、Cost Anomaly Detection、Cost Optimization Hub、Compute Optimizer、CloudTrail Event History に追加料金はかかりません。
3. **Ops Agent のスペシャリスト経路**: News Blog では「スタンドアロンのコンソールはプレビュー中課金しないが、Ops Agent の FinOps スペシャリストとして使う場合は [Ops Agent の料金ページ](https://aws.amazon.com/ops-agent/pricing/) を参照する」と書かれています。Ops Agent の料金ページは運用タスクに使った時間を秒単位で課金すると説明していますが、プレビュー中の FinOps スペシャリストのチャットがこの秒課金に含まれるのか、FinOps 専用の単価行があるのかは、ユーザーガイドの無償表記と並立しており確定できません。

### 「読み取り専用」の範囲と回答の確率的性質

「読み取り専用」とは、顧客のアプリケーションやインフラを変更しないという意味に留まります。実際には、サービスリンクロールは自身が所有する EventBridge ルールを作成でき、スケジュールやイベント駆動の自動化は承認なしで Jira チケットを作成できます。

また、エージェントの回答は確率的であり、期間、粒度、フィルタ条件の違いによってコンソール表示と食い違うことがあります。[Guardrails](https://docs.aws.amazon.com/finops-agent/latest/userguide/agent-guardrail-control.html) でも、回答を確定値として扱わず、異常の根本原因も確定結論ではなく調査の起点と位置づけるよう案内されています。

### プロフォーマ請求とポリシー名・アカウント範囲の誤解

Data Hub の作成アカウントにおける primary billing view が AWS Billing Conductor の請求グループや請求管理を移管する billing transfer の対象である場合、データセットに入るのは Billing Conductor が整形した見込み額（プロフォーマ）であり、AWS への最終請求額そのものではありません。プレビューには請求ビューを切り替えるセレクタがなく、質問文で請求ビューを名指しする別ワークフローはあっても、Data Hub の行が自動で実額ラベルを持つわけではありません。

また、[AWS managed policies](https://docs.aws.amazon.com/finops-agent/latest/userguide/security-iam-awsmanpol.html) では、顧客ロール用の `FinOpsAgentAgentPolicy` がサービスリンクロール用ポリシーのアクションを含むと記載されています。しかし「呼べるアクションの種類が同じ」ことと「読めるアカウント範囲が同じ」ことは別問題です。アカウント範囲を広げるのは、組織横断アクセスの有効化と、Data Hub データセットを作成したアカウントです。

### 監査・データ保護・未確認の仕様差

プレビュー段階の制約およびドキュメント間で未確定の挙動として、以下を押さえておく必要があります。

- **会話履歴と CloudTrail**: 会話本文、推論過程、ツール呼び出しは CloudTrail には記録されず、製品内の記録（内部ジャーナルや会話履歴）に保存されます。プレビュー中は会話の個別削除ができず、消去するにはエージェント自体を削除する必要があります。
- **監査属性と権限引き継ぎの未記載**: Ops Agent 経由のチャットで人間の `sourceIdentity`（元の操作者を CloudTrail に残す識別子）が付与されるかは文書化されていません。また、[IAM 機能表](https://docs.aws.amazon.com/finops-agent/latest/userguide/security_iam_service-with-iam.html) では呼び出し元権限を引き継ぐ FAS（Forward Access Sessions）が Yes となっていますが、どのデータ読み取り API に適用されるかは未記載です。
- **組織横断を無効化した後の挙動の食い違い**: [Organization-wide access](https://docs.aws.amazon.com/finops-agent/latest/userguide/setting-up-organization-access.html) では、組織横断を無効化または委任管理者を解除すると組織横断エージェントが非活性になり、Web アプリで新しい会話を始められず自動化もキャンセルされる（アカウント単位への自動フォールバックなし）と説明されています。一方、[Data Hub trusted access](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/setup-trusted.html) では、同種の解除後に組織横断エージェントが管理アカウントのデータセットを読めなくなり、サービスとアカウントの粒度で答えると書かれています。新会話自体が止まるのか粒度低下に留まるのかは、公式文書だけでは決着しません。
- **対象外リージョンとコンプライアンス**: News Blog によると、GovCloud（US）と中国（北京・寧夏）のデータは Data Hub に含まれません。また [Security](https://docs.aws.amazon.com/finops-agent/latest/userguide/security.html) には、プレビュー中の AWS Ops Agent for FinOps は AWS のコンプライアンスプログラムの対象外であると明記されています。
- **サービス改善へのデータ利用のオプトアウト**: [Service improvement](https://docs.aws.amazon.com/finops-agent/latest/userguide/service-improvement.html) では、AWS Organizations の AI services opt-out ポリシーでオプトアウトする案内があり、対応 AI サービス全体に適用されると書かれています。[Organizations の構文](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_ai-opt-out_syntax.html) には個別サービスキー `finopsagent` も存在しますが、FinOps コンソール単体のオンオフスイッチとは書かれていません。

## 既存の請求データ閲覧と何が違うのか

AWS Ops Agent for FinOps を導入するとき、従来の請求閲覧手段と「誰の権限で」「どの粒度を」読むかがどう異なるかを整理しておくと、設計時の混同を防げます。

| 見方 | 誰の権限で読むか | 粒度 | AWS Ops Agent for FinOps との関係 |
|---|---|---|---|
| コンソールの請求閲覧 | 人間の請求権限（現行は `billing:GetBillingData` などの細かいアクション。`aws-portal:ViewBilling` は 2023年7月に標準サポート終了） | 画面のビューによる | エージェントの回答範囲には引き継がれない |
| Cost Explorer API | アカウント単位は顧客ロール、組織横断はサービスリンクロール | サービスとアカウント（Data Hub オフ時の回答粒度） | エージェントが自身のロールで呼び出す |
| 顧客の CUR / Data Exports | 顧客が export を作成して管理 | `INCLUDE RESOURCES` 付き export の `line_item_resource_id`（転送、API リクエスト、割引、クレジット、税などは空になりうる） | Data Hub はこの export を読まず変更もしない。Data Hub のデータは CUR 2.0 辞書に従う AWS 管理データセット |
| Data Hub | データセット作成者の `bcm-data-hub` 権限と、エージェントロールまたはサービスリンクロールのクエリ権限 | 当月と直前 12 か月、時間単位、リソース単位（一覧は 1 クエリ 10,000 行上限） | エージェントが SQL で照会。集計は全行を対象とし、一覧が 10,000 行で切れた場合はその旨を伝える |
| Bedrock の IAM principal 列 | CUR 2.0 export で有効化した際に辞書へ入る | Bedrock モデル推論の呼び出し元 ARN（ロールセッションはロールに集約） | LLM 利用料の按分単位であり、EC2 等のリソース行とは別系統 |

Data Hub には運用上のクエリ仕様もあります。組織全体を覆うデータセットを作成できるのは管理アカウントだけです。アカウントあたりの同時クエリ上限は 15、クエリ結果の保持期間は完了から 24 時間であり、同じ質問を再実行すると新しいクエリとして実行されます。

データセットのプロビジョニングには最大 24 時間かかり、状態は `Provisioning`、`Active`、`Failed` の 3 種類です。一度 `Active` になったデータセットが再び `Provisioning` に戻ると、`Active` に戻るまでクエリは拒否されます。2026年11月20日の [What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/data-hub-billing-cost-management-preview/) ではデータが毎日更新されると記載されていますが、上限表に更新間隔の定義や SLA はなく、画面上の `Last refreshed` で確認する形になります。

## 回答範囲は人間の請求権限では絞られない

設計上もっとも重要な点は、**既存の請求閲覧ロールの権限がそのままエージェントの回答範囲には適用されない**ことです。

[Setting up IAM](https://docs.aws.amazon.com/finops-agent/latest/userguide/setting-up.html) が明記するとおり、エージェントを利用する人の IAM ではなく、そのエージェントに紐づくオペレーターロールとエージェントロール（組織横断ならサービスリンクロール）で処理が動きます。管理者の `CreateAgentSpace` などの管理操作は管理者自身の IAM で CloudTrail に残りますが、質問者の請求閲覧権限や他アカウントと共有された請求ビュー（共有 billing view）で回答が狭まる一次記述はありません。

さらに、組織横断アクセスと Data Hub の組み合わせには次の性質があります。

- **組織横断は全メンバーが対象**: 個別アカウントを除外する機能はなく、後から組織に参加したアカウントも自動で対象に含まれます。
- **SCP・RCP ではサービスリンクロールを止められない**: AWS Organizations の [SCP（Service Control Policy）](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) も [RCP（Resource Control Policy）](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html) も、サービスリンクロールの呼び出しには適用されません。SCP は管理アカウント自体にも効きません。[Data Hub の IAM・SCP ガイド](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/security-iam.html) に載っている SCP 例は、メンバーアカウントが独自に `bcm-data-hub:CreateDataset` するのを拒否するものであり、`bcm-data-hub:*` を拒否してもサービスリンクロールによる組織横断の読み取りは止まりません。
- **管理アカウントの Data Hub を使うとアカウント単位でも組織全体が見える**: 管理アカウントに Data Hub データセットを作成し、管理アカウントで動くアカウント単位エージェントからそれを参照すると、リソース単位の行は組織全体を含みます。「アカウント単位エージェント」という名称だけでは対象範囲が単一アカウントに閉じない点に注意してください。
- **Data Hub を切っても他 API の参照は残る**: ガイドでは、コスト回答の粒度をサービスとアカウントに戻すエージェント単位の唯一の設定が Data Hub のオフだと説明されています。ただし `FinOpsAgentAgentPolicy` には `ce:GetCostAndUsageWithResources` やタグ参照の権限が含まれているため、他の分析でリソース ID やタグが出ないことまではこの設定だけでは保証されません。

## 有効化前に分けて設計する 3 つの領域

以上を踏まえ、有効化の前段階で「質問を開ける人」「回答に入りうるデータ」「監査に残るもの」の 3 つを同じロールにまとめず、分けて設計します。

### 1. 質問を開ける権限を面ごとに分ける

FinOps 担当者が Web アプリを使う権限と、開発者が Ops Agent から質問する権限は別の IAM 設計にします。

- **FinOps Web アプリ向け**: 利用者には Setting up IAM ガイドの利用者向けサンプルポリシー（`FinOpsAgentWebAppPolicy` の例）をベースにしたポリシーを付けます。同じ画面で Cost Explorer と突き合わせるための `ce` 参照権限は任意であり、Web アプリを開く必須条件ではありません。
- **開発者の Ops Agent 向け**: スペシャリストの追加・削除を行う担当者には、AWS Ops Agent 側の IAM アクションである `aidevops:ListAssociations`、`AssociateService`、`DisassociateService` に加え、[FinOps specialist ガイド](https://docs.aws.amazon.com/devopsagent/latest/userguide/specialists-finops.html) が要求する `finops-agent:ListAgentSpaces` と `GetAgentSpace` を付けます。
- **Agent Space ロールの最小権限**: Agent Space ロールには会話用の 4 アクション（`CreateConversation`、`CreateTurn`、`GetTurn`、`CancelTurn`）だけを付与します。これにより、Ops Agent 側から FinOps エージェントスペースの作成や自動化、コンテキスト、外部連携を勝手に作られるのを防げます。
- **接続先スペースの分離**: 開発者向けの Agent Space が、組織横断の FinOps エージェントスペースや管理アカウントの Data Hub に繋がったスペースを指している場合、開発者個人の請求権限とは無関係に組織全体のコストが回答に含まれます。見せたい範囲に合わせて接続先スペースを分けてください。

### 2. 回答に入りうるデータ範囲を構造で制御する

回答に含まれるアカウントと粒度は、次の 4 軸の組み合わせで決めます。

1. **単一アカウントに留める場合**: 組織横断アクセスを有効にせず、対象のメンバーアカウント内に Data Hub データセットを作成します。そのアカウントで動くアカウント単位エージェントは自アカウントのデータセットのみを読みます。
2. **組織全体を対象にする場合**: 管理アカウントで Data Hub データセットを作成します。組織横断アクセスを有効にするとメンバーの除外はできず、SCP でもサービスリンクロールを止められない前提で運用ルールを組みます。
3. **粒度をサービス・アカウント単位に抑える場合**: そのエージェントの Data Hub をオフにします。あわせて、プロフォーマ請求を返す Billing Conductor や billing transfer の primary billing view を使っている場合は、Data Hub の金額を最終請求額と並べて扱わない運用にします。
4. **Bedrock の利用者別コストを見る場合**: LLM 利用料の按分に必要な `line_item_iam_principal` は、IAM principal data の有効化とコスト配分タグの設計を、クラウド請求全体のリソース行とは別作業として進めます。

### 3. 監査経路と運用上限を事前に押さえる

監査は「誰が質問したか」「何を尋ねて何を得たか」「どの SQL が走ったか」で保存先が異なるため、別々に設計します。

- **Web アプリの操作者追跡**: Web アプリからサービスが引き受けるロール（オペレーターロール側）の信頼ポリシー（trust policy）に `sts:SetSourceIdentity` を含めると、CloudTrail の `userIdentity.sessionContext.sourceIdentity` に呼び出し元の IAM 一意 ID が記録されます。このアクションが無いと引き受け自体は成功しても `sourceIdentity` が残らないため、設定漏れに注意してください。なお下流の `ce:GetCostAndUsage` や `cloudtrail:LookupEvents` は、引き受けたエージェントロールの通常の CloudTrail イベントとして残ります。
- **会話内容の保管**: 質問文と回答文は CloudTrail ではなく製品内の会話履歴に保存され、プレビュー中は会話単位での削除ができません。
- **Data Hub のクエリ履歴**: そのアカウントで直近 24 時間に実行されたクエリと SQL は、呼び出し元を問わず `bcm-data-hub:ListQueryExecutions` で参照できます。
- **Ops Agent 経路の扱い**: Ops Agent 経由の `CreateTurn` で人間の `sourceIdentity` が付与されるかは公式文書に明記がないため、厳格な操作者監査が必要な業務の主経路にはしません。

あわせて、プレビュー段階の主な運用上限も確認しておきます。

| 項目 | 上限・仕様 |
|---|---|
| 委任管理者 | 同時に 1 アカウント（登録自体は人のサインイン権限ではない。組織横断の有効化は FinOps コンソールで行い、Organizations の trusted access のみでは完了しない） |
| 組織横断アクセス時のロール配布 | 通常数分、大規模組織では最大 24 時間 |
| Web アプリのセッション時間 | プレビュー中は 30 分 |
| チャット 1 メッセージの上限 | 1,000 文字 |
| コンテキストの容量 | 1 ファイル 10 MB（引き上げ不可）、エージェントあたり合計 100 MB（既定、引き上げ可） |
| エージェント数 | 既定はアカウントとリージョンあたり 1（プレビュー中の引き上げは Support ケース） |
| RPM / TPM / エラーコード / SLA / GA 日 | 公開ガイドに未記載 |

### 自分の環境で最初に確認する 3 点

これから検証や導入を始める場合、まず次の 3 点を確認すると手戻りを防げます。

1. 管理アカウントに Data Hub のデータセットが既に作成されているか
2. AWS Ops Agent の Agent Space が、どの FinOps エージェントスペースを指しているか（または指す予定か）
3. Web アプリからサービスが引き受けるロールの trust policy に `sts:SetSourceIdentity` が含まれているか

## まとめ

AWS Ops Agent for FinOps は、専用 Web アプリと AWS Ops Agent の 2 つの入口から、組織横断のコストやリソース単位の明細を自然言語で照会できる公開プレビュー機能です。一方で、回答範囲は質問者の請求閲覧権限ではなく、接続先エージェントのロール、組織横断アクセスの有無、Data Hub データセットの作成アカウント、および primary billing view の種別によって決まります。

導入前に既存の請求閲覧ロールの流用を避け、質問を開ける権限（Web アプリと Ops Agent の分離）、回答に入りうるデータ範囲、監査経路（CloudTrail の `sourceIdentity`、製品内会話履歴、24 時間の Data Hub クエリ一覧）を分けて設計しておくことが安全です。プレビュー段階の回答は調査の起点として活用し、確定値として扱う前にコンソール上の数値と期間・粒度・フィルタを突き合わせてください。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [AWS Ops Agent for FinOps, preview: Analyze costs across your organization (AWS News Blog, 2026-12-14)](https://aws.amazon.com/blogs/aws/aws-ops-agent-for-finops-preview-analyze-costs-across-your-organization-in-aws-organizations-and-ask-cost-questions-from-aws-ops-agent/)
- [What's New: AWS Ops Agent for FinOps (2026-12-02)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-finops/)
- [What's New: Data Hub (2026-11-20)](https://aws.amazon.com/about-aws/whats-new/2026/11/data-hub-billing-cost-management-preview/)
- [Ask resource-level cost questions with Data Hub (AWS Cloud Financial Management Blog, 2026-11-20)](https://aws.amazon.com/blogs/aws-cloud-financial-management/ask-aws-finops-agent-resource-level-cost-questions-with-aws-billing-and-cost-management-data-hub-preview/)
- [What is AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/what-is.html)
- [Setting up IAM - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/setting-up.html)
- [Organization-wide access - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/setting-up-organization-access.html)
- [Connect to AWS Ops Agent - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/connecting-to-ops-agent.html)
- [AWS managed policies - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/security-iam-awsmanpol.html)
- [Monitoring - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/monitoring-overview.html)
- [Data protection - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/data-protection.html)
- [Guardrails - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/agent-guardrail-control.html)
- [Quotas - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/quotas.html)
- [Service improvement - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/service-improvement.html)
- [Use cases and pricing notes - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/chatting-with-finops-agent.html)
- [Billing view relationships - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/billing-view-relationships.html)
- [Security - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/security.html)
- [IAM with AWS services - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/security_iam_service-with-iam.html)
- [FinOps specialist - AWS Ops Agent](https://docs.aws.amazon.com/devopsagent/latest/userguide/specialists-finops.html)
- [AWS Ops Agent pricing](https://aws.amazon.com/ops-agent/pricing/)
- [Billing and Cost Management Data Hub](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/data-hub.html)
- [Data Hub trusted access](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/setup-trusted.html)
- [Data Hub IAM and SCP](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/security-iam.html)
- [Data Hub quotas](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-limits.html#limits-datahub)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)
- [AI services opt-out syntax - AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_ai-opt-out_syntax.html)
- [SCP evaluation - AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [RCP evaluation - AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)
