---
title: "CloudflareのRust製推論エンジンInfireの仕組みと採用判断の軸"
emoji: "🦀"
type: "tech"
topics: ["Cloudflare", "Rust", "LLM", "GPU", "CUDA"]
published: false
---

Cloudflare は 2026 年 12 月 11 日、Rust と CUDA で実装した大規模言語モデル（LLM）向け推論エンジン **Infire** を、Apache License 2.0 の参照実装として公開しました（[Open-sourcing Infire](https://blog.cloudflare.com/open-sourcing-infire/)）。この記事では、Infire の構成と分離 prefill/decode の仕組み、公開ベンチマークを読む際の注意点、そしてモデルの大きさ・入力長・バッチサイズ・遅延要件・ハードウェア費用を組み合わせて推論基盤を選ぶ実務上の判断基準を整理します。なお、公開されている速度比較はいずれも Cloudflare の自己申告であり、2026 年 12 月 14 日時点で同条件の第三者再現は確認されていません。

![記事の全体像](/images/cloudflare-rust-infire-gpu-p6_20261214/overview.png)
*この記事の全体像。以下、順に解説します。*

## Infireとは

Infire は、Cloudflare が GPU 上の LLM 推論を自前で実装したエンジンです。モデルの重みを GPU に載せ、リクエストをまとめてバッチ処理し、KV キャッシュ（推論時に過去のトークンの計算結果を保持して再計算を避けるキャッシュ）を管理しながら、出力トークンを計算します。実装言語は Rust で、計算カーネルは CUDA で書かれており、2026 年 12 月 11 日に参照実装として GitHub リポジトリ [cloudflareresearch/infire](https://github.com/cloudflareresearch/infire)（main `eab00796`、2026 年 12 月 10 日コミット）で公開されました。Cloudflare の効率改善の取り組み全体の中では、Infire とは別に、モデルの配置を扱う **Omni** と重みのメモリを扱う **Unweight** も同じ流れに位置付けられています。

### 基本構成と対応環境

Infire の役割は、HTTP サーバ、バッチ処理、推論エンジン本体の 3 つに分かれています（2025 年 8 月 27 日の Cloudflare ブログで示された構成を、2026 年 12 月 11 日の公開記事でも踏襲しています）。リポジトリの仕様と実行環境は次のとおりです。

- **対応モデル**: README に記載されている対応モデルは、Llama 3.1、実験的な Llama 4、Kimi K2 のテキストモデルです（重みファイルは同梱されません）。コード上は `model_type` として `llama`、`llama4_text`、`mistral`、`kimi_k2` を受け付けますが、README の対応一覧に Mistral の記載はありません。重みの `torch_dtype` は `bfloat16`（16 ビット浮動小数点形式）のときだけ組み立てられます。
- **ビルド・実行環境**: 推論サーバの既定待受は `127.0.0.1:3000` です。CUDA toolkit は 13.0 以上、Rust は edition 2024 を使用し、workspace の版表示は `2025.4.0`（パッケージレジストリへの公開対象外を示す `publish = false`）です。
- **HTTP API と Python バインディング**: HTTP 側では、モデル同梱のチャットテンプレートをテンプレートエンジンの `minijinja` で適用します。非ストリーム時の成功 JSON は OpenAI 互換の `choices` ではなく、`response` と `usage.completion_tokens` を返します。Python バインディングは Python 3.13 以上（開発状態 Alpha）で、生テキストをそのまま渡しチャットテンプレートは適用しません。また、同時に poll できる生成ストリームは 1 本に限られます。
- **公開状況**: 2026 年 12 月 14 日時点でスター数は約 90（92）、アーカイブはされておらず、main の先端は 2026 年 12 月 10 日の Initial commit で、Pull Request はありません。

### 分離 prefill/decode の仕組みと制約

LLM の推論は、入力プロンプト全体を一括処理して KV キャッシュと最初の出力トークンを作る **prefill** 工程と、その後に 1 トークンずつ続きを生成する **decode** 工程に分かれます。分離しない通常構成では、1 プロセスが同じ GPU 群で prefill と decode の両方を行います。

一方、Infire はビルド時の feature フラグ `disagg-pd` を有効にしたときだけ **分離 prefill/decode（Disaggregated Prefill/Decode）** を組み込み、ルーター、prefill、decode の 3 プロセス構成になります。KV キャッシュは、GPU 間の転送を担う **Mooncake** の Transfer Engine を使い、CPU メモリを経由せず GPU メモリ間を **RDMA（Remote Direct Memory Access）** で直接転送します。この分離経路で保存される KV キャッシュのデータ形式は **FP8 E4M3**（8 ビット浮動小数点形式）のみです。

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Router as "Router"
    participant Prefill as "Prefill"
    participant Decode as "Decode"
    Client->>Router: "HTTP completion"
    Router->>Prefill: "same request_id"
    Router->>Decode: "same request_id"
    Decode->>Prefill: "PUT destination pages"
    Prefill->>Decode: "KV over RDMA and y0"
    Decode->>Router: "token stream"
    Router->>Client: "token stream"
```

分離構成での処理の流れは次のとおりです。

1. ルーターが OpenAI に似た形式の HTTP リクエストを受け取り、同じ `request_id` を prefill と decode の両方へ渡します。
2. decode は必要な KV キャッシュのページ数を計算し、転送先の GPU メモリアドレスを prefill の私設ポート（bootstrap ポート）へ `PUT` で通知します。
3. prefill はプロンプトの KV キャッシュを作成し、最初の出力トークン `y0` をサンプルします。プロンプトのトークン ID 列から計算したダイジェストとメモリレイアウトが一致するときだけ、RDMA で KV キャッシュと `y0` を decode へ送信します。
4. decode はプロンプトを再計算せず、受け取った `y0` を出力してから続きのトークンを生成し、ルーター経由でクライアントへ返します。宛先通知が届かない完了済みキャッシュは、最大 300 秒で解放されます。

Kimi K2.7 Code の文書（`docs/disagg-pd.md`）にある FP8（1 要素 1 バイト）のページ設計では、1 ページあたり 64 トークン・行幅 576（1 トークン・1 層あたりのキャッシュ要素数）・層数 61 として decode 側の 1 ページが 2,248,704 バイト（64 × 576 × 61）になります。prefill 側が **TP4/PP2**（テンソル並列 4 × パイプライン並列 2 で計 8 GPU を使う構成。TP は 1 層の計算を複数 GPU に分割し、PP はモデルの層を複数段に分ける並列化）のとき、61 層は 0–29（30 層）と 30–60（31 層）の 2 段に分かれ、各段とも 31 層分のスロットを確保するため、転送元のストライド（メモリ上の間隔）は 1,142,784 バイト（64 × 576 × 31）です。

また、Kimi モデルの起動にはハードウェアと並列構成の厳格な許可条件があります。

- **GPU 条件**: GPU 名に `H200` を含み、CUDA の compute capability（GPU アーキテクチャ世代の指標）が 9.0 である必要があります。
- **許可される並列・最大バッチトークン数の組**: prefill で許可されるのは、`(TP, PP, 最大バッチトークン数)` の組で `(TP8, PP1, 49152)`、`(TP8, PP1, 50176)`、`(TP4, PP2, 16384)`、`(TP4, PP2, 32768)` の 4 通りだけです（最大バッチトークン数は環境変数 `INFIRE_MAX_BATCH_TOKENS` に対応します）。decode は `(TP8, PP1, 4096)` のみ許可されます。既定の実行モードは decode のため、フラグなしで Kimi を起動すると `(TP8, PP1, 4096)` 以外は起動時に拒否されます。
- **分離起動時の追加制限**: Mooncake の転送先を指定した分離起動では、さらに prefill が `PP2`、decode が `PP1` でなければ拒否されます。その結果、分離時に残る prefill の構成は `(TP4, PP2, 16384)` と `(TP4, PP2, 32768)` の 2 通りだけです。
- **検証済み構成とエンドポイント**: `docs/disagg-pd.md` が Kimi K2.7 Code で検証済みとする構成は、prefill が TP4/PP2（`INFIRE_MAX_BATCH_TOKENS=16384`）、decode が TP8/PP1（`4096`）で、各側 8 基ずつの H200 を用います。`/v1/completions` は配備済みですが、`/v1/chat/completions` の end-to-end 動作は未確立と明記されています。

## 注意点

Infire の公開記事や過去のブログには複数の性能数値が登場しますが、計測条件・比較対象のバージョン・対象エンジンがそれぞれ異なります。数値をそのまま現行環境へ当てはめる前に、以下の制約と前提を確認する必要があります。

### 1. 「44% / 14% 高速」の条件と SGLang のバージョン差

2026 年 12 月 11 日の記事本文で示された速度比較は、次の条件に限られます。Kimi K2.7 Code を各マシン 8 基の H200 上の本番に近い隔離環境で計測し、**高い並列度**に注目した場合、Infire はオープンソース推論エンジン **SGLang 0.5.18** より prefill が最大約 44%、decode が最大約 14% 速いという自己申告です。

このグラフを読む際には次の点に注意が必要です。

- **条件と最大値の限定**: グラフのキャプション条件は、prefill と TTFT（Time To First Token: 最初のトークンが返るまでの時間）が入力 8k トークン・出力 50 トークン・TP4/PP2・`fp8_e4m3`・`INFIRE_MAX_BATCH_TOKENS=16384`、decode が入力 50 トークン・出力 4096 トークン・TP8/PP1・同じ dtype・バッチ 4096 です。44% と 14% は異なる入出力長と並列度における「最大値」であり、低並列を含む全領域の代表値ではありません。
- **グラフの符号の向き**: 記事に数値表はなく、グラフの凡例は prefill と decode が「正の値が Infire の方が速い」である一方、TTFT は「負の値が Infire の方が良い」と符号が逆です。グラフ上では、低並列側（左端）で prefill・decode がゼロ線の下、TTFT がゼロ線の上に位置しており、高並列側（右端）で逆転する傾向が見えます。
- **比較相手の古さと重みの未確認事項**: 比較対象の SGLang 0.5.18 は 2026 年 8 月 22 日のリリースです。グラフの日付である 2026 年 10 月 7 日時点の最新は v0.5.21（2026 年 10 月 2 日）、記事公開日の 2026 年 12 月 11 日時点の最新は v1.0.0（2026 年 12 月 4 日）であり、後続版でも各種改善が行われています。また、グラフ内のモデル ID は Infire 側が `@cf/moonshotai/kimi-2.7-code-infire`、SGLang 側が `@cf/moonshotai/kimi-2.7-code` となっており、同一のチェックポイントかは本文に説明がありません。したがって「最新の SGLang より 44% 速い」とは読み替えられません。
- **再現手順の不在**: リポジトリの `infire-py/examples/benchmark.py` は Llama 3.1 8B のローカル実行例であり、H200 8 基での SGLang 比較手順ではありません。

### 2. 過去の Cloudflare ブログの数値との混同

複数の時期のブログに別の数値が載っていますが、対象エンジンや条件が異なります。

- **p90 トークン間隔の「約 3 倍短縮」**: 2026 年 12 月 11 日の記事は、分離サービングへの本番トラフィック移行で p90（90 パーセンタイル）のトークン間隔が約 3 倍短くなったと述べ、2026 年 4 月 16 日の記事（約 100 ms から 20–30 ms へ短縮）を引用しています。しかし、両記事ともこの 3 倍短縮を「公開された Infire バイナリによる測定」とは書いておらず、測定エンジン名も明示していません。一方で 2026 年 8 月 3 日の記事は Kimi と GLM の実験・本番を SGLang で回したと記し、2026 年 10 月 26 日の記事も GLM-5.3 の本番は SGLang の分離構成と明記しています。Unite.AI などの二次報道ではこの 3 倍を Infire の成果としてまとめていますが、一次情報の文面より広い解釈です。
- **2026 年 4 月 16 日の自己申告**: Llama 4 Scout を H200 2 基で動かし KV キャッシュ用に 56 GiB 超（120 万トークン超）が残る、Kimi K2.5 を H100 8 基で動かし 30 GiB 超が残る、Kimi K2.5 の起動が 20 秒未満（上限はディスク速度）、「制約のない系」（具体的な条件やモデル名・GPU・比較した vLLM の版は記事中で未指定）でトークン毎秒（TPS）が最大 20% 高い、といった記述があります。いずれも当時の vLLM との対比ですが、現行環境へそのまま当てはめる前提情報は揃っていません。
- **2025 年 8 月 27 日の比較表**: ShareGPT v3（4,000 プロンプト、並列 200、H100 NVL）の条件で、Infire は 40.91 req/s・17,224.21 tok/s・CPU 負荷 25%、vLLM 0.10.0 ベアメタルは 38.38 req/s・16,164.41 tok/s・CPU 140%（gVisor 経由は 37.13 req/s・CPU 250%、CPU 1 コア制限時は 22.04 req/s）でした。tok/s の差は約 6.6%（本文表現で「最大 7%」）であり、2026 年の 44% とは全く別条件の数値です。
- **KV キャッシュの理論転送時間**: Kimi K2.7 Code の BF16 キャッシュ（8k プロンプトで約 4.50 GB、256k で 144 GB、H200 8 基合計）を 400 Gb/s の InfiniBand 8 本（合計 400 GB/s）で使い切った場合の理論値は 11.2 ms と 360 ms と計算されています（4.50 GB ÷ 400 GB/s = 11.25 ms）。分離経路は FP8 のみのためサイズと理想時間は半分になると続きますが、実測値ではなく他の要因にも依存します。

### 3. セキュリティ境界・運用事故の教訓・ビルド構成の注意点

分離 prefill/decode を動かすうえでは、参照実装ならではの境界と、別エンジンで実際に起きた事故の教訓を押さえておく必要があります。

- **アプリ層認証の不在**: Infire の分離構成にはアプリ層の認証がありません。未知の `request_id` は身元確認ではなくプロトコルエラーとして扱われます。bootstrap の既定待受は `0.0.0.0:8998`、ルーターの既定待受は `0.0.0.0:3000` であり、制御メッセージは生の GPU アドレスを運びます。文書では私設網と Kubernetes 等の NetworkPolicy による隔離が要求されています。公開直後に立てられた [cloudflareresearch/infire#1](https://github.com/cloudflareresearch/infire/issues/1) では認可が対象範囲か問われていますが、2026 年 12 月 14 日時点で未回答です。
- **2026 年 10 月 26 日の KV キャッシュ露出事故との関係**: Cloudflare Workers AI の GLM-5.3 で 2026 年 8 月 27 日〜9 月 9 日に発生したクロスリクエストの KV キャッシュ露出（コンテキスト長 1,048,576 トークンに対し prefill の KV プールが 681,280 トークンだったため、超過プロンプトへの応答 155 件に他顧客の内容が混入し得た事故）は、**SGLang の分離構成で起きた事象であり、Infire の欠陥ではありません**（CVE 番号なし）。ただし、Cloudflare 自身が「量子化や並列数、CUDA graph の大きさ、将来のモデルでプールサイズは変わるため、容量だけに頼る対策は脆い」と指摘しており、分離構成全般の運用教訓として重要です。同社は prefill と decode の各ノードで KV プールをコンテキスト長と比較すること（修正後の GLM-5.3 では約 204 万トークン＝コンテキスト長の約 2 倍を確保）、プロキシの拒否だけに頼らないこと、SGLang なら修正（#36988・#38935）を含む v0.5.22 以降へ上げてハンドオフ（prefill から decode への引き渡し）前に長さ超過を拒否すること、KV 解放の遅延と Mooncake 転送バッチの上限設定を推奨しています。なお、Infire の比較対象だった SGLang 0.5.18 はこの修正より前の版です。
- **起動例と依存 pin の読み違い**: ブログの Kimi 起動例（`--model-path`、`--listen-ip 127.0.0.1`、`--listen-port 1234`、`--tensor-parallel-size 8`）は、既定モードである decode の許可組には合いますが、記事で解説されている prefill（TP4/PP2、最大バッチトークン数 16384、FP8）の起動例ではありません。また、リポジトリでは Rust バインディング（`mooncake-rs`）と Dockerfile 内のネイティブライブラリ構築（`make mooncake`）で異なる git リビジョンを pin していますが、どちらも下層の `deps/mooncake` は同一リビジョンを参照しています。どちらか一方を選ぶ排他的な設定ではなく、役割別に取得元が分かれている構成です。

### 4. エージェント業務全体の所要時間に対する誤解

2026 年 12 月 11 日の記事では、エージェントは結果を返す前に複数回のモデル呼び出しとツール呼び出しを行うため、モデルの遅延の一部が体感から隠れる一方、推論の高速化自体には意味があると定性的に述べています。ただし、Cloudflare の記事には所要時間の内訳割合は示されていません。

別の一次論文では、限定された業務での内訳が報告されています。コーディングエージェント（FreeInference）の 3.7 か月分のセッションを分析した [arXiv:2612.11778](https://arxiv.org/abs/2612.11778)（2026 年 11 月 20 日）では、セッション時間の平均内訳がユーザー待ち 50.3%、ツール実行 21.7%、decode 18.1%、prefill 9.9% でした。同論文は外部へ振り分けた Kimi K2.7 Code などで純粋な prefill は通常 0.1 秒未満であり、TTFT の中央値約 4 秒の大半は待ち時間などの処理と推定しています。ユーザー待ちを除きツール待ちを 15 分で頭打ちにした試算では、ツール時間を半減させると 1.38 倍の加速になるのに対し、prefill 半減は 1.09 倍、decode 半減は 1.16 倍にとどまります。また、逐次ベンチマーク再生を測った [arXiv:2609.19947](https://arxiv.org/abs/2609.19947)（v2、2026 年 10 月 12 日）では、コーディング 3 種の所要時間のうちローカルツールが平均 39% を占めています。これらはいずれも特定の調査対象での値であり、自社のエージェント業務の割合そのものではない点に注意が必要です。

## 推論基盤を選ぶための5つの軸と3選択肢の比較

Cloudflare の 2026 年 12 月 11 日の記事は、推論性能は計算カーネルの速さだけでは決まらないとし、次の **5 つの軸（五つ組）** を提示しています。最新の GPU が常に最適とは限らない点も強調されています。

1. モデルの大きさ
2. コンテキスト長（入力長）
3. バッチサイズ
4. 遅延の要件
5. ハードウェア費用

この 5 つの軸と検証・安全境界で、「Infire を新規配備する」「現行の SGLang か vLLM で構成を選ぶ」「自前エンジンを新たに育てる」の 3 選択肢を整理すると、次のようになります。

| 観点 | Infire を新規配備する | 現行の SGLang / vLLM で構成を選ぶ | 自前エンジンを新たに育てる |
|---|---|---|---|
| モデルを載せる | Kimi は H200 かつ許可された TP/PP/バッチのみ。分離時 prefill は TP4/PP2 限定（Llama 系には同許可リストなし） | 2026 年 8 月以降の Cloudflare 本番記述は SGLang。新モデル追従はコミュニティが担う | 2026 年 4 月時点で vLLM が起動に苦労した配置（Scout を H200 2 基、K2.5 を H100 8 基）を載せられた自己申告はある |
| 入力長とバッチ | 公開の 44% 差は入力 8k・出力 50・高並列、14% 差は入力 50・出力 4096 に限定。低並列の代表値ではない | 現行版（SGLang v1.0.0 以降等）で同条件を再計測した公開結果は未確認 | 5 軸を固定しないと正確な比較にならない。過去の 0.5.18 との差は現行比較に使えない |
| 応答時間 | prefill が速いと TTFT が下がる傾向は示されているが、数値表は非公開 | トークン間隔 3 倍短縮は分離サービングへの移行結果だが、測定エンジン名は未明示 | エージェントの壁時計時間（開始から完了までの実経過時間）に対する推論比率は業務ごとに測る必要がある |
| 費用と保守 | 参照実装自体は無料だが、文書どおりの Kimi 分離には CUDA 13 と H200 8 基 × 2 組が必要 | 既存 GPU に合わせて構成を組み、載らないときだけハードウェアを見直す | 新モデルが出るたびに人間のレビュー、テスト、配備、監視のコストが継続発生する |
| 検証と境界 | 同条件の第三者再現は未確認。分離経路に認証がなく、`/v1/chat/completions` の end-to-end も未確立 | 分離構成は SGLang v0.5.22 以降とハンドオフ前の長さ拒否、十分な KV プール確認が必要 | 参照実装の握手設計（ダイジェスト、レイアウト互換、300 秒保持、私設網）は学べるが製品 SLA はない |

モデル追従コストの重さは、Kimi K2.5 から Kimi K3.1 Pro（2026 年 11 月 2 日公開）への変化にも表れています。Hugging Face のモデルカード上、Total Parameters は 1T から 2.8T、活性化パラメータは 32B から 104B へ増加し、注意機構の方式（MLA から KDA・Gated DSA へ）や量子化形式（Native INT4 から MXFP4 の重み・MXFP8 の活性化へ）も世代ごとに刷新されています。Cloudflare は、こうした対応作業は自社の AI エージェントにとって定型化できるかもしれないとしつつも、直後に「人間の依頼、レビュー、テスト、配備、監視は残る」と明言しています。

## Infireを新規本番に採用すべきか

結論として、公開された **Infire は新規の本番推論エンジンとして採用する対象ではありません**。実務で活かせるのは、上述の 5 つの軸で既存エンジン（SGLang や vLLM）の構成を比較する手順と、分離 prefill/decode における RDMA 転送の参照実装としての設計知見です。

この結論を支える根拠は次のとおりです。

- Cloudflare 自身が 2026 年 12 月 11 日の記事で「新しいモデル配備に Infire を使う予定はない」と明記しています。理由は、モデルとサービング手法の更新に人の時間が取られる一方、SGLang と vLLM には貢献者コミュニティがあるためです。
- リポジトリの README でも、本番向けではなく新しいモデルや機能には追従しきらないとされています。
- 44% / 14% の優位性は高並列かつ H200 8 基 × SGLang 0.5.18 という限定条件の自己申告であり、2026 年 8 月・10 月の Cloudflare 本番環境の記事でも SGLang が使われています。
- Kimi の分離起動は H200 と特定の並列組に固定され、分離経路にアプリ層認証がなく、チャットエンドポイントの end-to-end も未確立です。

一方で、判断の範囲を過度に広げないための留保条件も 2 点残ります。

- 2026 年 4 月 16 日の記事にある「当時の vLLM では起動にも苦労する配置（Llama 4 Scout を H200 2 基、Kimi K2.5 を H100 8 基）を Infire で動かした」という自己申告は、時点が違うだけで否定されたわけではありません。既存エンジンで物理的に起動できないケースでは、メモリ配置やエンジン内製の検討余地が残ります。
- AI エージェントによる実装補助が進めば、新モデル対応のコード記述自体は定型化し得ます。保守負荷を「毎回ゼロから人間が手書きする」とだけ捉えるのは実態より強く、ボトルネックとして残るのは人間のレビュー・テスト・配備・監視の工数です。

なお、公開情報の範囲では「グラフ各点の TPS・TTFT の数値表」「Infire 側と SGLang 側のモデルチェックポイントの同一性」「SGLang v1.0.0 以降での同条件再計測」「Workers AI の Llama 3.1 8B が 2026 年 12 月時点でも Infire で稼働しているか」は確認できていません。

## 自社の推論基盤とエージェント最適化で優先して確認すべき3点

Infire の公開知見を自社の推論基盤選定やエージェント性能改善へ活かす場合、まずは次の 3 点を順に確認するのが現実的です。

1. **自社エージェントのトレースで所要時間を分解する**
   モデル呼び出し時間、ツール実行時間、待ち時間を実測で切り分け、TTFT も「キュー等の待ち時間」と「純粋な prefill 時間」に分けます。モデル呼び出しが短くツール待ちや複数ラウンドが支配的な経路では、推論エンジンを高速化しても業務全体の壁時計時間は同率では縮みません。prefill や decode が完了時間の大きな割合を占めることを確認してから、推論層の最適化へ投資します。
2. **5 つの軸を固定し、現行の SGLang または vLLM で起動・計測する**
   対象モデルのパラメータ数、入力長、同時実行数、遅延要件、GPU メモリを固定したうえで、まずは現行版の SGLang または vLLM で起動できるか検証します。比較基準を古い SGLang 0.5.18 のままにせず、現行版で実測します。自前エンジンの検討へ進む条件は、現行エンジンで対象モデルが起動できないこと（例: 2026 年 4 月記事のような高密度配置）を自分で確認し、かつモデル追従のレビュー・配備・監視コストを継続負担できる場合に限ります。
3. **分離 prefill/decode を採用する際の安全・運用チェックを行う**
   Infire を使うかどうかにかかわらず、分離構成を運用する場合は次を確認します。
   - **KV プールの容量と二重防御**: prefill・decode 各ノードの KV プールがコンテキスト長以上であることを確認し、足りなければコンテキスト長をプールに合わせます。プロキシ側の拒否だけに頼らず、SGLang の分離構成なら v0.5.22 以降へ上げてハンドオフ前に長さ超過を拒否する設定を有効にします。
   - **ネットワーク隔離**: 制御メッセージが GPU アドレスを扱う構成では、私設網と NetworkPolicy で厳格に隔離し、外部へ露出させません。
   - **参照実装の設計チェック項目**: 自前で分離転送を設計・監査する場合は、Infire の参照実装にある「トークン列ダイジェスト照合」「レイアウト互換確認」「未完了キャッシュの 300 秒上限解放」「CPU 非経由の RDMA 転送」を照合項目として活用できます。

## まとめ

Cloudflare が公開した Rust 製推論エンジン Infire は、新規の本番導入向けエンジンではなく、分離 prefill/decode の RDMA 転送設計を学べる参照実装です。公開されている「prefill 最大 44%・decode 最大 14% 高速」という数値は、H200 8 基・高並列・SGLang 0.5.18 に対する自己申告であり、現行エンジンとの単純比較や、エージェント業務全体の同率短縮を意味するものではありません。まずは自社エージェントのトレースで推論時間が占める割合を測り、モデルの大きさ・入力長・バッチ・遅延要件・ハードウェア費用の 5 軸を固定したうえで、現行の SGLang や vLLM の構成選定と分離構成の安全対策を進めるのが堅実です。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Open-sourcing Infire: Lessons from building an inference engine in Rust — Cloudflare Blog (2026-12-11)](https://blog.cloudflare.com/open-sourcing-infire/)
- [cloudflareresearch/infire — GitHub (Apache-2.0, main `eab00796`)](https://github.com/cloudflareresearch/infire)
- [cloudflareresearch/infire#1 — GitHub Issue (2026-12-11)](https://github.com/cloudflareresearch/infire/issues/1)
- [How we built the most efficient inference engine for Cloudflare's network — Cloudflare Blog (2025-08-27)](https://blog.cloudflare.com/cloudflares-most-efficient-ai-inference-engine/)
- [Building the foundation for running extra-large language models — Cloudflare Blog (2026-04-16)](https://blog.cloudflare.com/high-performance-llms/)
- [Smaller, faster, safer: running Kimi and GLM at scale — Cloudflare Blog (2026-08-03)](https://blog.cloudflare.com/smaller-faster-safer-models/)
- [Cross-request KV cache exposure in the GLM-5.3 Workers AI model, and our remediation with SGLang — Cloudflare Blog (2026-10-26)](https://blog.cloudflare.com/kv-cache-exposure-remediation/)
- [sgl-project/sglang Releases (v0.5.18 / v1.0.0) — GitHub](https://github.com/sgl-project/sglang/releases)
- [Cloudflare Open-Sources Infire as a Research Reference Implementation — Unite.AI (2026-12-11)](https://www.unite.ai/cloudflare-open-sources-infire-as-a-research-reference-implementation/)
- [From Requests to Sessions: A Large-Scale Characterization of Human-Driven Agentic Workloads — arXiv:2612.11778 (2026-11-20)](https://arxiv.org/abs/2612.11778)
- [Not All AI Agents Are Equal — arXiv:2609.19947 (2026-10-12)](https://arxiv.org/abs/2609.19947)
- その他の参照資料: `cloudflareresearch/infire` リポジトリ内 `docs/disagg-pd.md`, `README.md`, `docs/DEVELOPING.md`, `docs/PYTHON_API.md` / `sgl-project/sglang` #30233, #36988 / Hugging Face モデルカード `moonshotai/Kimi-K2.5`, `moonshotai/Kimi-K3.1-Pro`
