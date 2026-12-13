# 機械速度のアカウント乗っ取りに備えるGoogle Cloudの防御手順と制御範囲

元記事: [本文を読む](../../../../../articles/google-cloud-cloud-google-p10_20261213.md)

## ひとことで言うと

Google Cloudの乗っ取り対策は、事前の資格情報縮小を主防御とし、各制御の適用範囲を補って設計します。

## 核心ポイント

- 高速な自動操作では、盗まれた鍵を承認待ちで止める主防御は成り立ちません。
- 新規鍵を止める組織ポリシーは既存分へ遡及せず、既存鍵と広い権限の棚卸しが対で要ります。
- ブラウザのセッション保護はローカル開発資格情報とgcloudの更新トークンを覆わず、別に管理します。
- 費用暴走は予算上限が効く一部サービスとGPU VMのカスタムクォータで分けて制限します。
- 人間の承認は高影響権限の発行直前とアカウント回復の2か所に残します。

## メンタルモデル

![Google Cloudの乗っ取り防御と制御の役割分担](images/structure.png)

左の4つの侵害入口と右の3つの防御の対応を示しています。

## 具体例

| 場面 | 避ける構成 | 推奨する構成 |
|---|---|---|
| エージェント | 開発者の資格情報や広い編集権限を渡す | 専用の最小権限IDを割り当てる |
| 高影響権限 | 常設の管理者権限を残す | 発行直前だけ一時昇格で人間が承認する |
| 侵害時の初動 | アカウントや鍵を即削除する | 無効化にとどめ残留経路を点検する |

## 適用と判断

向く場面:
- 鍵作成停止が自動適用されていない既存組織の場合です。
- 開発端末やAIエージェントからAPIを呼ぶ場合です。
- LLMやサーバレスの不正課金を防ぎたい場合です。

確認項目:
- 既存の鍵と広いロールを棚卸ししましたか。
- Google Cloud SDKも特権セッション制限の対象にしましたか。
- GPU VMにカスタムクォータを設けましたか。
- エージェントへ開発者資格情報を渡していませんか。
- 一時昇格の承認者を人間に固定しましたか。

## 限界・注意点

- 既定の鍵作成停止は2024年5月3日以降の新規組織が中心で、既存組織には自動で入りません。
- 予算上限はGeminiやCloud Runなど4サービス限定です。即時発動せず永続課金も止まりません。
- AIモデルの利用許可リストはVertex AI上のカタログ限定で、別のGemini API経路は個別に制限します。
- Security Command Centerのログ脅威検知と休眠アカウント検知は上位契約限定です。
- 一時昇格で申請者が自己承認できない制約など、ブログ記述の一部は個別製品文書で未確認です。

## 参考

- [機械速度のアカウント乗っ取りに備えるGoogle Cloudの防御手順と制御範囲（元記事）](../../../../../articles/google-cloud-cloud-google-p10_20261213.md)
- [Practical steps to harden your cloud against machine-speed account takeover（Google Cloud Blog）](https://cloud.google.com/blog/products/identity-security/practical-steps-to-harden-your-cloud-against-machine-speed-account-takeover/)
- [Cloud Threat Horizons Report H1 2026（Google Cloud）](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h1-2026)
