# 公開してよいファイルは提出し、止める条件は自分で書く

元記事: [エージェントのスキルと指示を検疫の列に載せる](../../../../../articles/cloud-google-products-identity-p4_20261212.md)

## ひとことで言うと

VirusTotal Skills Scan はスキル（ファイルかパッケージ）の判定を返し、止める条件は書きません。

## 核心ポイント

- Skills Scan は、VirusTotal の通常の提出の結果を画面と API に出します。
- Wiz は、露出と権限とデータで、フラグが付いたスキルを優先します。
- 通常の提出は、出した内容をコミュニティから見えるようにします。
- 12月11日のブログに、CI の失敗条件と実行の拒否条件はありません。
- 人が残す指示を同じ検査に載せるなら、受け入れる側の方針として書きます。

## メンタルモデル

![公開スキルは提出して判定を残し、止める条件は自分で書く](images/structure.png)

上の枠の通常の提出は、VirusTotal へ出す操作です。下の枠の自分のゲートは、実行前に落とす条件です。

## 具体例

10月21日の標本は、見えない文字で、検査役へ偽陽性として承認せよと指示しています。この標本は悪意あるスキルとして名付けられています。

## 適用と判断

向く場面:

- 公開してよいスキルの判定を残すときに向きます。
- 私有の手順を実行前に落とすときに向きます。
- フラグが付いたスキルを、露出で優先するときに向きます。

確認項目:

- 公開してよいファイルだけを通常提出へ出しますか。
- 提出の受付と日付を台帳に残しますか。
- 実行前に落とす条件を自分で書きましたか。
- Wiz で、フラグが付いたスキルを優先しますか。

## 限界・注意点

- Skills Scan の偽陽性を戻す専用の列は、公開文書で確認できていません。
- 組織の外へ出さない提出で Skills Scan が動くかは、見た公開ページにありません。
- 10月の検出 81.3% と偽陽性 7.7% は、製品の約束ではありません。
- この標本は、検査が指示に従った例には使えません。

## 参考

- [元記事: エージェントのスキルと指示を検疫の列に載せる](../../../../../articles/cloud-google-products-identity-p4_20261212.md)
- [Google Cloud Blog（2026-12-11）](https://cloud.google.com/blog/products/identity-security/securing-the-ai-supply-chain-with-virustotal-and-wiz/)
- [VirusTotal: How some malicious AI skills hide（2026-10-21）](https://blog.virustotal.com/2026/10/how-some-malicious-ai-skills-hide.html)
- [VirusTotal: Upload a file](https://docs.virustotal.com/reference/files-scan)
- [VirusTotal: False positive](https://docs.virustotal.com/docs/false-positive)
