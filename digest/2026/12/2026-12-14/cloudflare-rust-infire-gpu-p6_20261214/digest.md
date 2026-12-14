# CloudflareのRust製推論エンジンInfireの仕組みと採用判断の軸

元記事: [CloudflareのRust製推論エンジンInfireの仕組みと採用判断の軸](../../../../../articles/cloudflare-rust-infire-gpu-p6_20261214.md)

## ひとことで言うと

Cloudflareの推論エンジンInfireは参照実装で、新規本番には現行のSGLangやvLLMを選びます。

## 核心ポイント

- Cloudflare自身も新規の本番配備にInfireを使わない方針です。新モデル追従のレビューや監視に人の工数がかかるためです。
- 分離構成では入力処理と生成を別プロセスに分けます。計算済みキャッシュをGPU間で直接転送する設計が学べます。
- 推論性能は、モデル規模・入力長・バッチ・遅延・費用の5軸の組合せで決まります。
- エージェント業務はツール実行や待ち時間が長くなりがちです。推論を速くしても全体の所要時間は同率で縮みません。

## メンタルモデル

![Infireの分離処理（Prefill/Decode）の流れ](images/behavior.png)

図では上から下へ処理が進みます。枠内の入力処理（Prefill）と生成処理（Decode）が同じIDを受け取り、キャッシュを直接渡します。

## 具体例

コーディングエージェントでユーザー待ちを除いた試算では、ツール半減で1.38倍速くなります。入力処理の半減は1.09倍、生成の半減は1.16倍にとどまります。

## 適用と判断

向く場面:
- 自社エージェントの推論基盤を選ぶ場面です。
- 分離構成の直接転送や安全対策を設計・監査する場面です。
- 公開ベンチマークを自社要件へ当てる前に検証する場面です。

確認項目:
- エージェントの所要時間で推論時間の割合を測りましたか。
- 推論基盤を選ぶ5軸の条件を固定しましたか。
- 現行版のSGLangかvLLMで起動と性能を実測しましたか。
- 分離構成で各ノードのキャッシュ容量が入力上限以上ですか。
- 分離経路の制御ポートを私設網で外部から隔離しましたか。

## 限界・注意点

- 公開ベンチマークの高速化は古いSGLang 0.5.18との高並列・自己申告で、第三者再現はありません。
- 分離経路にアプリ層認証がなく、チャット用エンドポイントの通し動作も未確立です。
- 一部対応モデルの分離起動はH200と特定の並列構成に限られ、汎用配備には使えません。
- 分離構成によるトークン間隔の大幅短縮も測定エンジン名が未明示で、Infire単独の成果とは断定できません。
- 公開ベンチマークの元数値、比較対象の重みの同一性、SGLang v1.0.0以降での再計測は未確認です。

## 参考

- [CloudflareのRust製推論エンジンInfireの仕組みと採用判断の軸](../../../../../articles/cloudflare-rust-infire-gpu-p6_20261214.md)
- [Open-sourcing Infire — Cloudflare Blog](https://blog.cloudflare.com/open-sourcing-infire/)
- [cloudflareresearch/infire — GitHub](https://github.com/cloudflareresearch/infire)
- [KV cache exposure remediation — Cloudflare Blog](https://blog.cloudflare.com/kv-cache-exposure-remediation/)
- [From Requests to Sessions — arXiv:2612.11778](https://arxiv.org/abs/2612.11778)
