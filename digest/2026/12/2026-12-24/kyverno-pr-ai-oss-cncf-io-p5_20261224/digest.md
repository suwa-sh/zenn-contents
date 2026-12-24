# KyvernoのPR洪水対策は自動化を先に、AIは隔離サンドボックスに置く

元記事: [KyvernoのPR洪水対策は自動化を先に、AIは隔離サンドボックスに置く](../../../../../articles/kyverno-pr-ai-oss-cncf-io-p5_20261224.md)

## ひとことで言うと

Kyverno（方針を検査する仕組み）は、PRの状態を先に機械で分け、端末のAIは隔離した箱に置きます。

## 核心ポイント

- 処理は3段です。規約とレビュー、GitHub上の状態ラベル、端末での優先度の提案です。
- GitHub上のPRのラベル付けは、モデルも秘密情報も使いません。
- 衝突や依存はコードが先に計算します。モデルは優先度を提案し、人が決めます。
- マージはモデルでは通りません。箱の外で止めます。
- 減った作業時間は公開されていません。PRの数は作業時間ではありません。

## メンタルモデル

![自動化を先に置き、AIは隔離してマージを止める](images/behavior.png)

左から右へ進みます。図の入口の品質は規約とレビュー、仕分けは状態ラベル、事実の計算は衝突と依存です。

## 具体例

2026-12-24の未完了PRは288件です。フォークのActions承認待ちは230件、レビューに回せるものは10件です。

## 適用と判断

向く場面:

- 大量のPRとIssueを捌く公開リポジトリを見るときです。
- 外部の文章を読むAIを自分の端末へ載せるか決めるときです。
- ラベル付けまでで止めるか、隔離した箱まで入れるか選ぶときです。

確認項目:

- 未完了のPRが100件を超えていますか。
- 専任で直す人の余力がありますか。
- コード補完の資格情報が箱の中に残ることを確認しましたか。
- イメージを固定値で取れますか。
- イメージの署名を確かめられますか。

## 限界・注意点

- 作業時間、完了までの日数、離脱率の前後比較は公開されていません。
- フォークのActions承認待ちが増えた原因は不明です。
- 脆弱性報告を使い捨てクラスタで再現する部分は、まだ計画です。
- コード補完の資格情報は、隔離した箱の中に残ります。
- 公式の取得手順は、動く名前のイメージを確認なしで取り、ホストで動かします。

## 参考

- [元記事: KyvernoのPR洪水対策は自動化を先に、AIは隔離サンドボックスに置く](../../../../../articles/kyverno-pr-ai-oss-cncf-io-p5_20261224.md)
- [CNCF Blog: Fighting maintainer fatigue in Kyverno](https://www.cncf.io/blog/2026/12/23/fighting-maintainer-fatigue-in-kyverno-automation-first-ai-second-and-an-openshell-sandbox-around-it-all/)
- [kyverno/assistant README](https://github.com/kyverno/assistant/blob/main/README.md)
- [docs/sandbox-security.md](https://github.com/kyverno/assistant/blob/main/docs/sandbox-security.md)
