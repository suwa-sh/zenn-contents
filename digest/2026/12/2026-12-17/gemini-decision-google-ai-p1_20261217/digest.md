# Gemini Decision 2の仕組みと導入判断

元記事: [Gemini Decision 2の仕組みと導入判断 出力トークン0の判断専用モデル](../../../../../articles/gemini-decision-google-ai-p1_20261217.md)

## ひとことで言うと

Googleの判断専用モデルGemini Decision 2の仕組みと、生成APIと分ける導入判断です。

## 核心ポイント

- 文書や動画などの共有入力を1回読み込み、最大1,000個の独立した問いへ出力トークン0で確率と信頼度を返します。
- 質問の型は二値判定・多肢選択・段階評価の3つです。
- 課金は入力トークン単位で、質問文やPDFのページ画像も加算されます。
- 前世代と確率や信頼度の定義が異なり、同一リクエスト内の質問の増減でも値が揺れます。
- 安全フィルタで回答が欠落した場合は、低スコアとは別の状態として処理します。

## メンタルモデル

![役割分担](images/structure.png)

左の入力を判断専用と生成の2経路へ分け、判定後はアプリ側の版管理を経て人手確認へつなぐ構成です。

## 具体例

2つの導入経路の主な違いは次のとおりです。

| 経路 | 入力単価（100万トークン） | 安全フィルタ欠落時の挙動 |
|---|---|---|
| Developer API | 有料枠 0.10ドル | HTTP 400で回答なし |
| Google Cloud（Preview） | 通常枠 0.10ドル〜 / 優先枠 0.18ドル〜 | 空の回答と理由を返す |

## 適用と判断

向く場面:

- 長い文書や動画へ独立した判定を多数走らせるときです。
- 判定結果の確率や信頼度で処理を分岐したいときです。

確認項目:

- 理由文やツール呼び出しを生成API側に残しましたか。
- 質問文とPDF画像を含めた入力費用を試算しましたか。
- 本番と同じ質問の組み合わせで閾値を校正しましたか。
- 支払い・返金など影響の大きい操作に人手確認を挟みましたか。
- 数値SLAが契約上必須の業務を対象外にしましたか。

## 限界・注意点

- 第三者試算の判定あたりのコストは競合より高く、入力単価だけでは最安になりません。
- CloudのPreview中は画像・音声キャッシュが最大24時間残り、マルチモーダル入力のデータ非保持に非対応です。
- クラスタリングや順位付けの専用機能はなく、並び替えはアプリ側で実装します。
- 公式ブログの高速処理事例は再現条件が未記載の自己申告です。
- Cloudの専用レート上限、音声長上限、同時接続数などは未確認です。

## 参考

- [元記事: Gemini Decision 2の仕組みと導入判断 出力トークン0の判断専用モデル](../../../../../articles/gemini-decision-google-ai-p1_20261217.md)
- [Gemini Decision 2（Google公式ブログ、2026年12月15日）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)
- [Decisions API ドキュメント（Google AI for Developers）](https://aistudio.google.com/docs/decisions-api)
- [Google Cloud Decisions 開発者ガイド](https://docs.cloud.google.com/gemini-platform/models/capabilities/decisions/developer-guide)
- [Artificial Analysis: Gemini Decision 2](https://artificialanalysis.ai/decision-models/gemini-decision-2)
