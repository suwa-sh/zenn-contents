# Gemini のコンテキスト層に Neo4j の知識グラフを足す公式構成

元記事: [Gemini のコンテキスト層に Neo4j の知識グラフを足す公式構成](../../../../../articles/gemini-neo4j-cloud-google-p2_20261205.md)

## ひとことで言うと

Google Cloud の Gemini 用 Neo4j Agent は、関係共有と更新体制が揃う場合だけ採用します。

## 核心ポイント

- Neo4j Agent を足すと、複数エージェント間でシステム横断の関係を共有できます。
- 公式ブログが挙げるトークン 70% 減・コスト 4 倍減・遅延低下は、引用論文の表に根拠がありません。
- 論文の Wikipedia 実験では、グラフを含む構成全体で完全正解が検索単独の約 2.4 倍に増えます。一方で不正解も 84 件から 191 件へ増えます。
- 公式ブログの例は他エージェントの結果をグラフへ書き戻します。元の業務データは業務システム側に残ります。

## メンタルモデル

![Gemini Enterprise と Neo4j 共有層の構成](images/structure.png)

左の利用者から、各エージェントを束ねる Gemini Enterprise を経由し、2 つの枠へ分かれる図です。業務システム側の取得結果が共有コンテキスト層へ書き戻される流れをたどれます。

## 具体例

Salesforce 側エージェントから地域・口座・担当者を取得し、Neo4j Agent で階層グラフを作ります。さらに Workday の報告関係を重ね、口座割り当てと組織構造の差分を検出します。

## 適用と判断

向く場面:
- 複数システムにまたがる関係を、複数エージェントで共有したいときです。
- 関係共有の価値が、書き戻しと更新管理のコストを上回るときです。

確認項目:
- Marketplace の製品画面で価格・読み書き・提供地域を確認しましたか。
- 書き込む主体、許容遅れ、古い関係の削除担当者を要件化しましたか。
- 書き戻しを許すまで、接続先 DB を読み取り専用権限に絞りましたか。
- 自社の質問集合で、既存方式と精度・コストを比べて確認しましたか。

## 限界・注意点

- 誤答が無回答より重い業務では、不正解が増えるグラフ併用は合いにくいです。
- 同じ共有文脈の役割は、グラフ DB 不要の Knowledge Catalog（用語と業務文脈のカタログ）と重なります。
- Neo4j 公開の実験用実装にある設定既定や脆弱性が、製品版に当てはまるかは未確認です。
- 製品版の月額、Agent 本体の SLA、提供地域、既定の書き込み可否は未確認です。
- 古い関係を期限で自動削除する公式スイッチは未確認です。

## 参考

- [元記事: Gemini のコンテキスト層に Neo4j の知識グラフを足す公式構成](../../../../../articles/gemini-neo4j-cloud-google-p2_20261205.md)
- [Google Cloud Blog: Add knowledge graphs to your context layer in Gemini with the Neo4j Agent](https://cloud.google.com/blog/products/ai-machine-learning/add-knowledge-graphs-to-your-context-layer-in-gemini-with-the-neo4j-agent/)
- [Google Cloud Marketplace: neo4j-agent](https://console.cloud.google.com/marketplace/product/neo4j-mp-public/neo4j-agent)
- [論文: arXiv:2606.05901v2](https://arxiv.org/pdf/2606.05901)
- [Google Cloud Blog: From borderless data to borderless context](https://cloud.google.com/blog/products/data-analytics/from-borderless-data-to-borderless-context)
