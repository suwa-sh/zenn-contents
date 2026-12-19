# Gemini Heliumの仕様と並列サブエージェントへの割り当て

元記事: [Gemini Heliumの仕様と並列サブエージェントへの割り当て](../../../../../articles/google-gemini-helium-google-p1_20261219.md)

## ひとことで言うと

GoogleのGemini Heliumは、大量処理と並列の作業役向けのモデルです。

## 核心ポイント

- 標準単価は、100万トークンあたり入力1.50ドル、出力7.50ドルで、Hydrogenと同じです。
- 並列の調査と閉じた修正は、Heliumの既定に置きます。
- 広い設計と込み入ったデバッグは、NeonかCarbonに残します。
- 節約とみなすのは、既定の推論の強さのまま課金トークンが減ったときだけです。
- 事実の事故になる編集では、lowとminimalを既定にしません。

## メンタルモデル

![計画と作業役の割り当て](images/structure.png)

図の閉じた修正は、Heliumへ向かいます。eu必須は、データ所在をeuに限る呼び出しです。

## 具体例

| 比較 | 読み方 |
|---|---|
| Heliumの既定 | Hydrogenの最も強い推論より、タスク費用が約37%低いです。 |
| 同じ強さ | 同じ強さでは、この比較の範囲で出力も費用も減りません。 |

## 適用と判断

向く場面:

- 並列の調査を実行役へ分けたいときです。
- リスト価格を上げずに実行役を替えたいときです。

確認項目:

- 実行役の推論の強さは既定のままですか。
- 遅延が厳しい対話的な修正だけmediumですか。
- データ所在をeuに限る呼び出しですか。
- 仕様を書く前にツール結果を確かめていますか。
- SWE-benchでHeliumがHydrogenを明確に下回っていますか。

## 限界・注意点

- Googleのコーディング評価の多くは、自己計測です。
- 幻覚率は、Hydrogenが8%、Heliumのxhighが18%です。
- 同期の既定出力は、文書によって65,536と最大128Kに割れます。
- euに限る呼び出しは、HydrogenかNeonのままにします。
- Antigravityの実行役をHeliumにできるのは、有料のProとUltraだけです。

## 参考

- [元記事: Gemini Heliumの仕様と並列サブエージェントへの割り当て](../../../../../articles/google-gemini-helium-google-p1_20261219.md)
- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [Developer's guide to Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)
- [Gemini Helium（Artificial Analysis）](https://artificialanalysis.ai/articles/gemini-helium)
- [Gemini Helium model card](https://deepmind.google/models/model-cards/gemini-helium/)
