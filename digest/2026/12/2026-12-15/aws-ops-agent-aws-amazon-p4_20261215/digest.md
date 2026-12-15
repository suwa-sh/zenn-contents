# AWS Ops Agent for FinOpsの組織横断コスト分析と権限設計

元記事: [本文を読む](../../../../../articles/aws-ops-agent-aws-amazon-p4_20261215.md)

## ひとことで言うと

AWS Ops Agent for FinOpsの回答範囲は、データ取得ロールとData Hubで決まります。

## 核心ポイント

- 専用Webアプリと運用向けAWS Ops Agentの2入口があり、会話用とデータ取得のロールを分けて動かします。
- 質問者の請求権限は回答範囲に効きません。データ取得ロールとData Hub（請求明細のSQL分析層）の作成元で決まります。
- 組織横断は全メンバーが対象で除外できません。AWS管理ロールで読むため、SCP（組織の権限制御）も効きません。
- Data Hub有効時はリソース単位、無効時はCost Explorerのサービス・アカウント単位で答えます。
- 操作者はCloudTrail、会話は製品内履歴、SQL履歴はData Hubに分けて残ります。

## メンタルモデル

![ロールとデータの構造図](images/structure.png)

左から会話用のオペレーターロールとデータ取得ロールを経て参照データへ進みます。右の2枠で範囲と粒度をたどれます。

## 具体例

| 構成 | 使うロール | 回答範囲 |
|---|---|---|
| メンバー単体＋Data Hub有効 | 顧客エージェントロール | 自アカウントの明細 |
| 管理アカウント単体＋Data Hub有効 | 顧客エージェントロール | 組織全体の明細 |
| 組織横断＋Data Hub無効 | サービスリンクロール | 全メンバーのサービス別 |

## 適用と判断

向く場面:
- 複数AWSアカウントのコスト調査を自然言語で進めたいときです。
- AWS Ops Agent経由のコスト照会で権限を分けたいときです。

確認項目:
- 管理アカウントにData Hubのデータセットがあるか。
- 開発者のAWS Ops Agentが組織横断に繋がっていないか。
- 会話ロールの信頼ポリシーに`sts:SetSourceIdentity`があるか。

## 限界・注意点

- 呼び出し元別の費用はBedrock推論かつ有効化時のみです。
- 自動実行は承認なしでJiraを起票し、サービスリンクロールはEventBridgeルールを作れます。
- プレビュー中はAWSコンプライアンス対象外です。
- 回答は確率的なため確定値とせず、コンソールと突き合わせる必要があります。
- AWS Ops Agent経由の課金有無と操作者ID記録の有無は、公式文書で未確定です。

## 参考

- [元記事: AWS Ops Agent for FinOpsの組織横断コスト分析と権限設計](../../../../../articles/aws-ops-agent-aws-amazon-p4_20261215.md)
- [AWS Ops Agent for FinOps, preview (AWS News Blog, 2026-12-14)](https://aws.amazon.com/blogs/aws/aws-ops-agent-for-finops-preview-analyze-costs-across-your-organization-in-aws-organizations-and-ask-cost-questions-from-aws-ops-agent/)
- [Setting up IAM - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/setting-up.html)
- [Organization-wide access - AWS Ops Agent for FinOps](https://docs.aws.amazon.com/finops-agent/latest/userguide/setting-up-organization-access.html)
- [Billing and Cost Management Data Hub](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/data-hub.html)
