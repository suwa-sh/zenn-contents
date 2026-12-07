# AWS Continuum for agentsの概要と3クラウドAIエージェント管理の注意点

元記事: [本文を読む](../../../../../articles/aws-continuum-azure-google-p2_20261203.md)

## ひとことで言うと

AWS Continuum for agentsは、3クラウドのAIエージェントを台帳化し過剰アクセスを検知します。

## 核心ポイント

- 事前登録やコード変更なしで3クラウドのAIエージェントを台帳化し、身元・権限・モデル・ツールを根拠付きで示します。
- 担当は台帳化と過剰アクセス検知までです。実行停止、資格情報の検疫、通信検査は別のAWS機能が担います。
- 発表は読み取り専用と説明しますが、EBSスナップショットの作成・削除と復号権限が付与されます。
- AWS上のEKSで見つかったエージェントはAWS Agent Registry（エージェント管理台帳）へ公開されます。

## メンタルモデル

![AIエージェント管理の役割分担](images/structure.png)

左の枠が発見と台帳化、中央がAWS側の防御機能です。EKS検出分は台帳公開のみで、図のRuntime（AgentCore実行環境）停止とは別経路です。

## 具体例

ディスク閲覧を拒否する除外タグ（`ContinuumForAgentsExcluded=true`）の設定例です。EBSボリューム単体への付与は作成拒否になりません。

| 付与先 | 拒否される操作 |
|---|---|
| EC2インスタンス | 新規スナップショット作成 |
| スナップショット | ブロック読み取り |
| KMSキー | 暗号化ボリュームの復号 |

## 適用と判断

向く場面:
- 限定プレビューの3クラウド台帳を評価環境で試す場面です。
- 発見と執行の担当を分けて管理体制を組む場面です。

確認項目:
- 除外タグをEC2・スナップショット・KMSキーへ設計しましたか。
- 規約上あり得るサービス改善向けリージョン外保存を拒否設定しましたか。
- 評価アカウントから機微データを切り分けましたか。
- 実行停止とIAM権限削除の手順を別々に決めましたか。

## 限界・注意点

- 限定プレビューはSLA対象外で一般提供の保証もなく、機微データ処理は推奨されません。
- Agent Registryのセッション停止は資格情報を失効させません。対象も図のRuntimeの自動検出分だけです。
- スナップショット取得はHDD系EBSや同一ボリュームでの複数同時取得時に性能低下を起こし得ます。
- Azure・Google Cloudの権限手順、過剰アクセス判定規則、料金は未公開です。
- ローカル端末で動くエージェントが対象かは明記されていません。

## 参考

- [元記事: AWS Continuum for agentsの概要と3クラウドAIエージェント管理の注意点](../../../../../articles/aws-continuum-azure-google-p2_20261203.md)
- [Introducing AWS Continuum for agents (Gated Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-agents-gated-preview/)
- [AWSContinuumForAgentsServiceRolePolicy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSContinuumForAgentsServiceRolePolicy.html)
- [AWS Service Terms (2.1–2.6, 50.3)](https://aws.amazon.com/service-terms/)
- [Quarantining workloads in AWS Agent Registry](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-quarantining-records.html)
