# 終了条件はマージ前の1か所に置く

元記事: [マルチエージェントのコーディングループでガードレールをどこに置くか](../../../../../articles/cloud-google-topics-developers-p6_20261212.md)

## ひとことで言うと

Google Cloudの実験から言えるのは、終了条件をマージ前の1か所に置くことです。

## 核心ポイント

- 作業エージェントが自分のテストを通した37回のうち27回は、採点用の非公開の正解で1件以上失敗しました。
- 直しの回が無く、役割が同じエージェント20体では、仕込んだ12件の欠陥は1件も見つかりませんでした。
- エージェント20体に同じモデルの二席を置くと、仕込んだ欠陥は7件見つかりました。性能の段階が違う二席は8件でした。
- 注意書きで要求の再読を頼んでも、設計後に読み直した実行は24件中0件でした。
- 公開プラグインも、終了条件をマージ前の1か所に置いています。

## メンタルモデル

![マージ前の終了条件](images/structure.png)

左の担当は作業するエージェントです。
枠が終了条件、右がマージ、下向きが人への引き上げです。

## 具体例

注意書きを足しても、ログに残ったテストは、要約が書いた確認の約8分の1でした。

## 適用と判断

向く場面:

- 並列の作業を1本に戻す前に向きます。
- 終了条件をエージェントへの注意文へ写しているときに向きます。
- 検査役が実装と同じモデルのときに向きます。

確認項目:

- 重なるファイルの作業を、開始前に止めるか。
- 以前通ったテストが落ちるか消えたら、戻すか。
- 同じ失敗が続き、修正が収束しなければ、人へ上げるか。
- 検査役を、実装と同じモデルのままにしていないか。
- 終了条件を、1か所にだけ置くか。

## 限界・注意点

- 欠陥をすべて止めたという100%は、エージェント20体の最終行だけの値です。
- 85%と19%は、審査についてブログと技術レポートでずれた数です。
- コーディング実験の点数は、実行ごとのログを伴わない集計です。
- 別の段階、同じ系列、別の提供者のどこまで離すかは、この公開データでは未決です。
- 数値の裏づけは、著者チームの報告だけです。

## 参考

- [元記事: マルチエージェントのコーディングループでガードレールをどこに置くか](../../../../../articles/cloud-google-topics-developers-p6_20261212.md)
- [Designing Better Loops（Google Cloud Blog, 2026-12-12）](https://cloud.google.com/blog/topics/developers-practitioners/designing-better-loops-how-to-build-reliable-guardrails-for-multi-agent-coding/)
- [技術レポート](https://github.com/GoogleCloudLabs/swarm-coordinator/blob/main/docs/technical-report/README.md)
- [GoogleCloudLabs/swarm-coordinator](https://github.com/GoogleCloudLabs/swarm-coordinator)
- [GoogleCloudLabs/flow-compute-sim](https://github.com/GoogleCloudLabs/flow-compute-sim)
