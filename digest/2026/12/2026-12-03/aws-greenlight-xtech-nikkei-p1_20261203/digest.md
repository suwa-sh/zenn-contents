# AWS Greenlightの自動推論と実行時ゲートで決める禁止ルールの置き場

元記事: [AWS Greenlightの自動推論と実行時ゲートで決める禁止ルールの置き場](../../../../../articles/aws-greenlight-xtech-nikkei-p1_20261203.md)

## ひとことで言うと
AWS Greenlight はエージェントの禁止規則を自動推論（形式論理の検証）で検査し、実行時に制御します。

## 核心ポイント
- 案作成はコーディングエージェント、有効化前の自動推論検査は Greenlight、実行時の許否は実行時ゲートが担います。
- 遮断の単位はツール呼び出し要求です。スキーマ上の引数と同一セッションの過去履歴で許否を決めます。
- 引数や履歴で表せる禁止は実行時ゲートを正本にします。SQL 等の自由文やエージェントの自己申告はツールの構造化や人の確認へ残します。
- 2026年12月時点は東京リージョン未対応、SLA なし、機微データ非推奨のため、本番の金融規制用途は見送りです。

## メンタルモデル
![AWS Greenlightの有効化前検査と実行時制御の分離](images/structure.png)

上の枠は有効化前の作成から承認まで、下の枠は実行時のツール呼び出し制御です。

## 具体例
「500 ドル超の返金は同一セッション内の管理者承認まで拒否する」規則が公式例です。有効化前に承認なし返金の経路を自動推論で探索し、実行時は金額引数と承認履歴で判定します。

## 適用と判断
向く場面:
- 金額や回数を引数とセッション履歴で判定できる場合に向きます。
- 評価用アカウントで非機微データを試す場合に向きます。
- 観察モードを持つゲートで誤遮断を確認後に強制したい場合に向きます。

確認項目:
- 禁止条件をツール引数とセッション履歴で表せますか。
- 拒否時は承認ツールなど後続の呼び出しで業務を再開できますか。
- ゲート外からの直接 API 呼び出しを IAM で防げますか。
- 対応リージョンで使えますか。

## 限界・注意点
- 自動推論はポリシーとスキーマの前提だけを見ます。SQL 等の自由文の意味や、エージェントの申告ねつ造は防げません。
- 拒否された呼び出しをボタン一つで再開する機能はありません。
- ゲート外の直接通信は制御外です。セッション ID を変えると過去履歴が初期化されます。
- 実行時ゲートの一部では比較前に金額が小数 4 桁へ丸められます。境界のずれを防ぐには以上条件や整数を使います。
- プレビュー版のため単価、SLA、クォータ、GA 時期は未公表です。実行時に自動推論が再実行されるかも未確認です。

## 参考
- [元記事: AWS Greenlightの自動推論と実行時ゲートで決める禁止ルールの置き場](../../../../../articles/aws-greenlight-xtech-nikkei-p1_20261203.md)
- [AWS Documentation: What is AWS Greenlight for Agents?](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html)
- [AWS Documentation: Limitations (AWS Greenlight)](https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html)
- [AWS Service Terms](https://aws.amazon.com/service-terms/)
- [IEEE Spectrum: AWS Greenlight formal logic agents (2026-12-01)](https://spectrum.ieee.org/aws-greenlight-formal-logic-agents)
