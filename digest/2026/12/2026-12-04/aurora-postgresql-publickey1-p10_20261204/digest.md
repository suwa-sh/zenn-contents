# Aurora PostgreSQLデータベースブランチの仕組みとプレビュー版の制約

元記事: [Aurora PostgreSQLデータベースブランチの仕組みとプレビュー版の制約](../../../../../articles/aurora-postgresql-publickey1-p10_20261204.md)

## ひとことで言うと

Amazon Aurora PostgreSQL のブランチは、時点を指定しない短命テスト向けです。

## 核心ポイント

- 作成直後は親のデータを共有し、変更した分だけを別に持ちます。
- 実行環境の大きさは、負荷に応じて増減するだけです。
- 2026年12月4日時点の対象は、PostgreSQL 17以上と Ohio、Frankfurt、Mumbai です。
- ブランチは期限が来ると自動で削除されます。親から作るときの指定は1時間から90日で、もう一段作ったものは親の残り期限です。
- データベースに入る利用者は親と同じで、親のネットワークの中に作られます。

## メンタルモデル

![作成直後は親のデータを共有し、変更分と実行環境と期限はブランチが持つ](images/structure.png)

上から下へ、親クラスタ、共有するデータ、データベースブランチの順に読みます。「実行環境と接続先」は、読み書きの入口を含む箱です。

## 具体例

| 欲しい環境 | 選ぶ手段 |
| --- | --- |
| 時点指定なしの短命テスト | データベースブランチ |
| 最新の復元可能時点の長期検証 | 消すまで残る別環境 |
| 指定した過去時刻 | その時刻の丸ごとの復元 |

## 適用と判断

確認項目:

- 親は利用可能ですか。
- テストを動かす側に、本番の接続情報を残していませんか。
- 完了時に削除する手順を入れましたか。
- 作る前に、匿名化したデータをブランチの元にするか決めましたか。

## 限界・注意点

- 2026年12月4日時点のプレビューで、本番の利用は推奨されません。
- 作成時点が一貫した取引の境界か、異常終了直後相当かは未確認です。
- 親の障害や削除がブランチへ与える影響は未確認です。
- 取り出した結果の見え方を変えても、保存された個人情報は残ります。
- 本番切替の予行は、Blue/Green の手続きを使います。

## 参考

- [元記事: Aurora PostgreSQLデータベースブランチの仕組みとプレビュー版の制約](../../../../../articles/aurora-postgresql-publickey1-p10_20261204.md)
- [AWS What's New: database branching for Amazon Aurora PostgreSQL (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/)
- [How database branches work](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-how-it-works.html)
- [Choosing among branches, Blue/Green Deployments, and clones](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-choosing.html)
- [CreateBranch API](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CreateBranch.html)
