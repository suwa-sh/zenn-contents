# 露出した攻撃者エージェントの会話と約30ドルの推論コスト

元記事: [露出した攻撃者エージェントの会話と約30ドルの推論コスト](../../../../../articles/microsoft-itmedia-co-jp-2612-p4_20261226.md)

## ひとことで言うと

Microsoftは攻撃者側の露出サーバーの利用統計から、推論費用を約30ドルと推定しました。

## 核心ポイント

- 約30ドルは、入力の約95%を再利用分として安く数えた、安い料金のモデルによる推論APIの推定です。
- この金額に、サーバー運用、初期アクセス、人の確認、後始末は入りません。
- 被害組織のログからは、攻撃者側の会話は原則読めません。侵害ホストが推論APIへ出した通信だけ残ります。
- 監査は、エラー直後の再試行、短い時間に並ぶ偵察から横展開、全額移動、大量抽出、直後の取消です。
- 急増の検知より先に、正規スキャナ、レッドチーム、CI、自組織のエージェントを識別します。

## メンタルモデル

![防御側が見るのは外に出た操作](images/structure.png)

上段の矢印は、設定不備で露出した会話です。下段の矢印は、外に出た操作から被害組織のログへ向かいます。

## 具体例

ある攻撃者側の会話では、100%確かめてから移すよう指示した人へ、エージェントが加盟店の残高全額の移動を報告しました。指示した人は、少額で試さなかったことを咎めました。100%確かめる指示は、残高の全額移動として読まれました。

## 適用と判断

向く場面:

- 約30ドルを侵入の総費用として読むかを判断するときです。
- 攻撃者の内部会話を自社ログで探そうとするときです。
- 人がアラートを仕分ける前提の監査を見直すときです。

確認項目:

- 約30ドルを攻撃の総費用にしていませんか。
- 正規スキャナ、レッドチーム、CI、自組織のエージェントを台帳化しましたか。
- エラー直後の再試行をログに残していますか。
- 資金の一括移動の直後の取消を監査していますか。
- 確度の高い検知からアカウント隔離まで自動化していますか。

## 限界・注意点

- 分析対象は、設定不備で出ていた攻撃者側のサーバー数百台です。短命のインフラは入りにくいです。
- 記録に出た金融機関のホスト名25件は、侵入成功件数ではありません。
- 約30ドルが推論APIの閑散時間帯とピーク時間帯のどちらで積まれたかは不明です。
- Microsoftの調査公開から数日で、第三者による再検証はまだ薄いです。
- その数百台のうち、犯罪、実験、演習、ハニーポットの割合は不明です。

## 参考

- [元記事: 露出した攻撃者エージェントの会話と約30ドルの推論コスト](../../../../../articles/microsoft-itmedia-co-jp-2612-p4_20261226.md)
- [Microsoft Security Blog 2026-12-23](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/)
- [Microsoft Security Blog 2026-12-21](https://www.microsoft.com/en-us/security/blog/2026/12/21/beyond-artex-what-cyberstrikeai-teaches-defenders-about-agentic-offensive-frameworks/)
- [Microsoft Tech Community 2026-12-17](https://techcommunity.microsoft.com/blog/microsoftthreatprotectionblog/protect-against-agentic-offensive-frameworks-with-microsoft-defender-and-microso/4583399)
- [ITmedia NEWS 2026-12-25](https://www.itmedia.co.jp/news/article/2612/25/2000004400/)
