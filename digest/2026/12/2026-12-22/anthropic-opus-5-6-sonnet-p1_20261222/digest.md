# Claude Opus 5.6とSonnet 5.6を既定にする前の確認列

元記事: [Claude Opus 5.6とSonnet 5.6を既定にする前の確認列](../../../../../articles/anthropic-opus-5-6-sonnet-p1_20261222.md)

## ひとことで言うと

Claude Opus 5.6とSonnet 5.6は標準単価が前世代と同じで、切替時は費用やデータ保持も見ます。

## 核心ポイント

- 標準の入出力単価は、2026-12-22の料金ページで前世代の同じ系統と同じです。
- 思考は常時オンです。Anthropic APIはオフを拒否し、Gatewayは低い設定で動かします。
- アプリでは、安全判定で止めた要求のあと前のモデルで続き得ます。APIは別モデルで答えさせる設定まで止まります。
- Opus 5.6は、送ったデータを原則30日残す条件が付きます。Sonnet 5.6はその指定一覧にありません。
- 発表のMainの割合は、思考の強さを最高にした値です。外部の測定値とは混ぜません。

## メンタルモデル

![標準単価の横に別の確認列を置く](images/structure.png)

左は標準単価です。右はタスク費用、作業の種類、答えの出方、データ保持、精度です。

## 具体例

Claude Codeの既定をSonnet 5.6にすると、ツールを多く読むため費用が約10%増えます。

## 適用と判断

向く場面:

- 既定の呼び出し先を5.6に替えるときです。
- APIで止めた要求の行き先を決めるときです。
- Opus 5.6のデータ保持を決めるときです。

確認項目:

- 標準単価が前世代と同じことを確かめましたか。
- 呼び出しがAPI直か、アプリか、Gatewayかを分けましたか。
- 別のモデルで答えさせる設定を付けるかを決めましたか。
- Opusなら、自分の面が30日保持か保持なしかを確かめましたか。
- 作業の種類を分けていますか。

## 限界・注意点

- Opus 5.6が止めた要求を、種類ごとにどのモデルへ回すかは未確認です。
- Google管理で使うときの高速利用の額は未確認です。
- 発表の性能の数字は自己申告で、外部評価者はブログ本文を見ていません。
- サイバー関連で任せてよい作業の範囲は、資料ごとに違います。
- 契約ごとの稼働率の数字は、公開のプラン表にありません。

## 参考

- [元記事: Claude Opus 5.6とSonnet 5.6を既定にする前の確認列](../../../../../articles/anthropic-opus-5-6-sonnet-p1_20261222.md)
- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Server-side fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback)
- [Covered Models](https://support.claude.com/en/articles/15425695-covered-models)
- [Claude Opus 5.6 and Claude Sonnet 5.6 system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card)
