# 1件ずつは無害に見える連続探査を捉えるCloudflare Autonomous WAF

元記事: [1件ずつは無害に見える連続探査を捉えるCloudflare Autonomous WAF](../../../../../articles/cloudflare-waf-cloudflare-p2_20261223.md)

## ひとことで言うと

CloudflareのAutonomous WAFは、時間をまたぐ探索を登録範囲で見つけ、今は通知とルール案だけです。

## 核心ポイント

- シグネチャ型のWAFは、1件のリクエストにある既知の攻撃文字列を照合します。
- Autonomous WAFは、登録範囲全体を約10分ごとに集計し、その範囲の履歴と比べます。
- ルール案はクライアントIPを使わず、TLSの特徴やIPの割当元、パスなどを組み合わせます。
- ルール案を出す前に、過去7日間のログへそのルール案を当てて検証します。
- 2026年12月22日時点のClosed Betaは、通知とルール案だけを出します。

## メンタルモデル

![1件の検査の上で、連続探査のルール案だけ出す](images/structure.png)

左から右へ、上段がその場の検査、下段があとからの集計です。図の「ゾーン」と「連続探査」は、登録範囲と時間をまたぐ探索です。

## 具体例

隠しAPIへの連続アクセスの例です。単発では正規のリクエストと同じに見えます。未公開のAPIや、データの取り出し先へ、続けて来ます。

## 適用と判断

向く場面:

- Cloudflare Enterpriseで、時間をまたぐ探索を補うときです。
- 既存WAFの1件検査を残したまま足すときです。
- Closed Betaを観測と推奨だけで試すときです。

確認項目:

契約の種類を問わず、先に終える確認です。

- 非本番を認証ゲートの下へ移しましたか。
- トークンとセッションの単位でレートを制限していますか。
- Managed Rulesはブロックになっていますか。
- ルール案を判定し、適用し、戻す手順はありますか。
- 説明とSLAと実績がそろうまで、自動ブロックを見送りますか。

## 限界・注意点

- 誤報ゼロは、約30時間の静かな通常トラフィックでの初期結果です。
- 約10分周期に人手の承認を足すと、数分で終わる侵入のあとになることがあります。
- ボディを見ないため、同じパス内の改ざんや権限外の読み取りは区別しにくいです。
- 登録範囲の外や公開元への直通の非本番と隠しAPIは、対象の外です。
- 盗まれた正規トークンの低頻度アクセスは、基準に溶け込みます。

## 参考

- [元記事: 1件ずつは無害に見える連続探査を捉えるCloudflare Autonomous WAF](../../../../../articles/cloudflare-waf-cloudflare-p2_20261223.md)
- [Cloudflare Blog: Introducing Autonomous WAF](https://blog.cloudflare.com/autonomous-waf/)
- [Cloudflare Blog: Defending against AI-powered cyber attacks](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/)
