# GitHub Copilot code review は指摘を揃えてからノイズを捨てる

元記事: [本文](../../../../../articles/github-copilot-github-ai-p2_20261201.md)

## ひとことで言うと

GitHub Copilot code review は同じ入力で複数指摘を出し、投票か照合でノイズを捨てます。

## 核心ポイント

- すべての指摘役は差分と規約や指示の同じ入力を受け取ります。条件を揃えないと後段で同じ指摘をまとめられません。
- 3 段の設定で指摘役の数と絞り方を変えます。Lite は投票、Balanced と Max は差分の外も読める照合役で絞ります。
- 段を上げると recall と費用が上がります。ただし precision は Max が Balanced より低いです。
- 修正役は指摘役の外に置きます。残った指摘は人が適用するか別エージェントに任せます。
- 承認機能を有効にすると、同じ Copilot レビューが承認も出せます。

## メンタルモデル

![指摘生成と絞り込みの流れ](images/behavior.png)

左から右へ、共通入力、複数指摘、選んだ1段の絞り込み、1件のレビュー、採用と修正の順で進みます。

## 具体例

オンライン実験での 1 レビューあたり 3 段の比較です。

| 段 | まとめ方 | precision / recall | 費用の中央値 |
|---|---|---|---|
| Lite | 投票 | 69% / 57% | $0.19 |
| Balanced | 照合役 | 75% / 61% | $1.18 |
| Max | 照合役 | 73% / 67% | $7.90 |

## 適用と判断

向く場面:

- 見落とし削減とノイズ抑制を両立したい場面です。
- 費用や待ち時間に応じて深さを切り替えたい場面です。

確認項目:

- 規約と指示を1か所に揃え、全指摘役へ渡せますか。
- 費用増に見合う見落とし削減を上位段に求めますか。
- 却下した誤指摘の理由を、次回のレビュー入力へ渡せますか。
- 指摘の採用と承認を分けて運用しますか。

## 限界・注意点

- レビュースレッドへの人間の返信は Copilot に渡りません。却下後も同じ誤指摘が繰り返され得ます。
- 利用モデルと構成は本番で自動選択され非開示です。特定のモデル固定を前提にした設計はできません。
- 実験の recall は既存指摘との比較推定です。未発見の見落としや無視された偽陽性は測定に入りません。
- 表の Max は開発元の内部試験で、外部リポジトリを含む全体実験と母集団が異なります。外部での Max の性能は分離できません。
- 本番 Lite の投票しきい値とレート制限上限は公式資料に明記がありません。

## 参考

- [元記事: GitHub Copilot code review は指摘を揃えてからノイズを捨てる](../../../../../articles/github-copilot-github-ai-p2_20261201.md)
- [More agents, fewer blind spots: inside GitHub Copilot code review](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)（GitHub Blog、2026-11-30）
- [ReviewBench: an open benchmark for AI code review](https://github.blog/ai-and-ml/github-copilot/reviewbench-an-open-benchmark-for-ai-code-review/)（GitHub Blog、2026-10-05）
- [Copilot code review の操作](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/copilot-code-review)
- [モデルと料金](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
