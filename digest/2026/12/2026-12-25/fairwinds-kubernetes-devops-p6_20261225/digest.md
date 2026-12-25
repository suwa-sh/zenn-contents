# Fairwindsの事例に見るKubernetesのCVE対応と更新単位

元記事: [Fairwindsの事例に見るKubernetesのCVE対応と更新単位](../../../../../articles/fairwinds-kubernetes-devops-p6_20261225.md)

## ひとことで言うと

この記事は、Fairwindsの記録から件数と更新を分け、待ちを2種類に分けます。

## 核心ポイント

- 更新単位は、実際に展開するリリースや成果物です。
- Envoyの複数件は、1つのセキュリティリリースに入ります。
- 修正待ちは公開か配布経路への到着までで、展開待ちは入手後の検証や承認です。
- 待機を外すのは、悪用確認、ネット露出、悪用手順の公開に限ります。
- 開示された、修正を適用したクラスタの割合は、分母が無いので目標値にしません。

## メンタルモデル

![CVEの件数と更新単位を分け、待ちを2つに分ける](images/structure.png)

左から右へ、検知から更新単位、展開へ進みます。

## 具体例

| 形 | 代表 | 作業 |
|---|---|---|
| 多対一 | EnvoyのCVE 13件 | 1つのセキュリティリリースに入る |
| 一対多 | 中間認証局の鍵の危殆化 | ノード更新とイメージ再ビルドに分かれる |

## 適用と判断

向く場面:

- 複数のKubernetesクラスタで、CVE対応の作業量を見積もるときです。
- 依存更新のプルリクエストを束ねるか決めるときです。
- 開示された適用の割合を、自組織の目標にするか決めるときです。

確認項目:

- 作業を更新単位で数えていますか。
- 監査用に、CVEごとの期限を残していますか。
- 修正待ちと展開待ちを、別の値で記録していますか。
- 通常更新に、3日から7日の待機を入れていますか。
- 緊急更新で、回帰テストを通していますか。

## 限界・注意点

- Fairwindsの寄稿で、成功した展開が中心です。障害とロールバックの詳細は不明です。
- Fairwindsの記録では、完了件数と表のCVE件数の差は定義されていません。
- Envoyの未展開分の理由は不明です。
- クラスタ数、ダウンタイム、工数は不明です。
- 平均の適用の割合は、残りの環境の危険の低さを保証しません。

## 参考

- [元記事: Fairwindsの事例に見るKubernetesのCVE対応と更新単位](../../../../../articles/fairwinds-kubernetes-devops-p6_20261225.md)
- [Remediating CVEs across the stack（CNCF Blog）](https://www.cncf.io/blog/2026/12/23/remediating-cves-across-the-stack/)
- [CISA BOD 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk)
- [Dependabot の設定](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file)
- [Renovate の設定](https://docs.renovatebot.com/configuration-options/)
