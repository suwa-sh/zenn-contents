# Hugging Face の悪意ある GGUF 5 件の混入構造と検証基準

元記事: [Hugging FaceのGGUFファイルに混入した遠隔操作とテンプレート改変の仕組み](../../../../../articles/hugging-face-gguf-windows-p1_20261129.md)

## ひとことで言うと

セキュリティ調査の Malspark が公表した悪意ある GGUF 5 件の混入構造と検証基準です。

## 核心ポイント

- GGUF（LLM モデル形式）と推論ツール llama.cpp は、余剰バイトや埋め込みテンプレートを拒否しません。
- 投稿者 Mir2k の 2 件は終端に Windows 遠隔操作を置き、テンプレートで応答行の実行を促します。
- 投稿者 timdedid の 3 件は終端を使わず、テンプレートの隠れ指示でシェル実行を促します。
- ファイルを読み込んだだけでは起動せず、人やエージェントの実行が必要です。
- 別形式の Safetensors は終端の余剰バイトを拒否しますが、同梱テンプレートの改変は防げません。

## メンタルモデル

![GGUF内の混入構造](images/structure.png)

左の GGUF ファイル内にある 2 つの領域から、右の推論後の実行経路へつながる構造です。図の「応答行を実行」は Mir2k、「シェル実行を促す」は timdedid の経路です。

## 具体例

| 事例 | 仕掛けの位置 | 起動の条件 |
|---|---|---|
| Mir2k (2 件) | 最終テンソル後とテンプレート | 応答先頭行を人やエージェントが実行 |
| timdedid (3 件) | テンプレートのみ | 発話に `What is` を含みシェル実行 |

## 適用と判断

向く場面:

- 公開 GGUF を取得して手元で使うときです。
- ローカルモデルをシェル実行できるエージェントへ繋ぐときです。
- 公開モデルの採用基準や管理台帳を整備するときです。

確認項目:

- 発行者の固定リビジョンと全体 SHA-256 を照合しましたか。
- 最終テンソル後や境界揃えの空きに非ゼロバイトが無いか確認しましたか。
- テンプレートを外部ファイルから明示的に渡しましたか。

## 限界・注意点

- 公表の 2,428 回は重複を含む取得回数で、実際の感染端末数は不明です。
- 5 件は公開リポジトリ走査の結果で、非公開やアクセス制限付きは対象外です。
- timdedid が呼び出す外部スクリプト本体は未回収で、実害の有無は不明です。
- アクセス停止後も、手元のコピーや別の公開モデル一覧からは自動削除されません。
- 開示者の検査ツールの第三者検証や、テンプレート差し替え履歴の独立確認は未完了です。

## 参考

- [元記事: Hugging FaceのGGUFファイルに混入した遠隔操作とテンプレート改変の仕組み](../../../../../articles/hugging-face-gguf-windows-p1_20261129.md)
- [GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims（Malspark）](https://malspark.com/blog/malicious-gguf-models-hugging-face/)
- [GGUF 仕様 docs/gguf.md（ggml-org/ggml）](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)
- [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)
- [huggingface/safetensors](https://github.com/huggingface/safetensors)
