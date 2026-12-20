# 共有グラフはクローンしていない依存を渡すなら置ける

元記事: [Spanner code graphでエージェントの再読込を共有索引にする](../../../../../articles/google-cloud-spanner-graph-p3_20261220.md)

## ひとことで言うと

クローンしていない他リポジトリの依存を渡すなら、共有グラフを置けます。

## 核心ポイント

- 共有グラフは、索引したコミットのシンボルと呼出関係です。
- 基盤側が一度書き、各開発者のエージェントが読みます。
- 未コミットの変更は、シンボルと呼出関係に入りません。
- Google Cloud のブログのトークン削減率は、公開リポジトリでの社内比較の上限です。
- 索引が新しいかの表示は、いまの最新コミットとの一致ではありません。

## メンタルモデル

![索引したコミットを共有グラフで渡す](images/structure.png)

左のプラットフォームは基盤側、囲みは共有グラフの置き場です。

## 具体例

開いている1リポジトリの修正なら、ファイル検索かそのチェックアウトの言語サーバで足ります。

## 適用と判断

向く場面:

- クローンしていない複数リポジトリの依存を渡すときです。

確認項目:

- ソース本文を、共有グラフと同じ場所に置きますか。
- 鮮度の責任を基盤側に置きましたか。
- 同じ課題でエージェントのトークンと呼出回数を測りましたか。
- 索引の道具を更新したあと、シンボルが残っているか見ましたか。

## 限界・注意点

- Google Cloud のブログのトークン削減率は、自組織の目標値にしません。
- 約6,500ファイルへの問い合わせは、一度に2〜4分かかります。Cloud Spanner では測っていません。
- ある版の試験では、差分の反映が成功してもグラフが空になりました。
- 開いている1リポジトリだけなら、共有側の固定費がそのリポジトリのトークンより先に立ちます。
- ブログの対象リポジトリ名と試行数は、公開されていません。

## 参考

- [元記事: Spanner code graphでエージェントの再読込を共有索引にする](../../../../../articles/google-cloud-spanner-graph-p3_20261220.md)
- [Google Cloud Blog（2026-12-19）](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner/)
- [cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg)
- [Codelab](https://codelabs.developers.google.com/spannercg-code-graphs-ai-agents)
- [Issue #25](https://github.com/cloudspannerecosystem/spannercg/issues/25)
