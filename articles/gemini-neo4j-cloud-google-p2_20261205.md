---
title: "Gemini のコンテキスト層に Neo4j の知識グラフを足す公式構成"
emoji: "🧭"
type: "tech"
topics: ["Neo4j", "Gemini", "GoogleCloud", "KnowledgeGraph", "AIAgent"]
published: false
---

2026年12月5日、Google Cloud Blog は [Add knowledge graphs to your context layer in Gemini with the Neo4j Agent](https://cloud.google.com/blog/products/ai-machine-learning/add-knowledge-graphs-to-your-context-layer-in-gemini-with-the-neo4j-agent/) を公開しました。ページの構造化データ（JSON-LD）の `datePublished` は 2026-12-05 です。画面に出る日付は、取得条件によって December 4, 2026 になることがあります。著者は Dr. Ali Arsanjani（Sr. Director, Applied AI Engineering）と Ben Lackey（Sr. Director, Partner Architecture, Neo4j）です。

Gemini Enterprise に、Google Cloud Marketplace の業務エージェントをすでに接続している組織が、その並びに Neo4j Agent を足すときの構成を整理します。知識グラフは、口座、人、システムといった実体と、そのあいだの関係を持つデータです。コンテキスト層は、エージェントが作業を編成する前に参照する、共有の関係の層です。

この記事を読むと、共有層に何が載るか、ブログが引用する論文の表がどの条件の数字か、購読の前に書き手と辺の寿命をどう分けるかが分かります。

![記事の全体像](/images/gemini-neo4j-cloud-google-p2_20261205/overview.png)
*この記事の全体像。以下、順に解説します。*

## Gemini Enterprise の Neo4j Agent とは

Gemini Enterprise は、Google Cloud Marketplace のサードパーティエージェントを一つの場所に並べ、まとめて問いかけるための製品です。Marketplace は、サードパーティ製品を契約する Google Cloud のカタログです。ブログは、Gemini が複数のエージェントを一つの場所で使える一方、各エージェントは他システムの実体どうしの関係を知らない、と書きます。Neo4j Agent は、その関係のグラフを共有のコンテキスト層として渡す Marketplace 上のエージェントです。

ブログが挙げる理由は三つです。システムをまたぐ関係を把握すること、複数システムをまたいで推論すること、複数のサードパーティエージェントを編成することです。Neo4j は、先に書いた知識グラフを表すのに向いたグラフデータベースで、ブログが併記するコンテキストのグラフも、この関係を表すやり方であり別製品ではありません。

### Marketplace の掲載

掲載の種別は AI Agent as a Service です。これは、エージェントをサービスとして並べる Marketplace の区分です。掲載抜粋は、Gemini Enterprise のエージェントを Neo4j AuraDB に接続し、自然言語でグラフを query、explore、update すると書きます。AuraDB は、掲載抜粋が接続先として書く Neo4j のデータベースです。対応インターフェースは A2A と Gemini Enterprise です。A2A は Agent-to-Agent プロトコルの略で、エージェント同士が委任し合うためのインターフェースです。この略称の展開は、Neo4j Labs の参照実装が書くものです。Neo4j Labs は実験的な（experimental）プロジェクトで、掲載エージェントの製品本体ではありません。Console の掲載ページは [neo4j-agent](https://console.cloud.google.com/marketplace/product/neo4j-mp-public/neo4j-agent) です。顧客が渡すデータベースは、掲載抜粋では Neo4j AuraDB です。Labs の顧客ガイドは、その参照実装が示す、購読後に接続情報を渡す手順です。

謝辞は、Nithin Reddy Cheruku（Principal Applied AI Architect, Google Cloud）が、マルチエージェントの ARD オーケストレーションに寄与したと書きます。ARD は Agentic Resource Discovery の略で、利用できるエージェントを見つける Google の仕組みです。ブログは、ARD と Neo4j の知識グラフを併用すると、Gemini が利用できるエージェントを見つけ、システムをまたぐ関係を解決し、複数システムの作業を編成できると説明します。

### 複数エージェントの例

ブログの例は、Agentforce エージェントに次を尋ねます。Agentforce は、この例で Salesforce 側の口座の一覧を返すエージェントです。

> Return a list of accounts including sales regions and sub-regions. Give the account owner for each.

その結果を Neo4j Agent へ渡し、地域と口座の階層を知識グラフにします。プロンプトの例は次です。

> Convert the information provided by the Agentforce agent to a knowledge graph showing the hierarchy of regions and accounts.

応用として、Workday の報告関係を重ね、口座の割り当てと組織構造の差分を検出できる、とブログは続けます。利用者は、その差分を AI との往復で解消します。元の口座と報告関係は Salesforce や Workday 側に残ります。グラフ側には、階層の材料が置かれます。

ブログの前半は、すでに作られた関係を Gemini が先に読む、という共有層です。例では、Agentforce の回答を Neo4j Agent がグラフへ書きます。グラフは、複数のエージェントから参照される共有層です。

### 実行の流れ

ブログが文章で示す実行時の流れは、次のとおりです。

```mermaid
flowchart TD
  person["利用者"] --> gemini["Gemini<br/>Enterprise"]
  gemini -->|"ARD を併用するとき"| ard["ARD で<br/>エージェントを探す"]
  gemini --> neo["Neo4j Agent"]
  neo --> kg["顧客の<br/>Neo4j グラフ"]
  gemini --> other["他の Marketplace<br/>エージェント"]
  other --> src["業務システム"]
  other -->|"結果を渡す"| neo
```

### 隣に並ぶ層

同じ判断の中に、役割の違う層が並びます。ベクトル RAG は、文書を区切った埋め込みを、質問のたびに検索する方式です。zero-shot は、追加検索をせず、モデルが学習時に持った知識だけで答える方式です。

Agent Memory Bank は、Gemini Enterprise Agent Platform の機能です。Gemini Enterprise Agent Platform は、Memory Bank の公式文書が使う製品名で、12月5日のブログの Gemini Enterprise と同一だと確認した記述はありません。会話から抽出した事実を、見える範囲を示す scope 付きで持ち、後続のセッションで読みます。公式の説明は、RAG の知識は静的な外部の知識ベースで、Memory Bank は会話に応じて更新される、と対比します。

Knowledge Catalog は、業務の語の意味を書いた定義と、システムをまたぐ文脈を持つカタログで、グラフデータベースは必須ではありません。同じ週の [Google Cloud Blog](https://cloud.google.com/blog/products/data-analytics/from-borderless-data-to-borderless-context)（2026-12-01）は、Gemini Enterprise の BigQuery フェデレーションクエリモード（Preview）で、このカタログを参照する例を書きます。フェデレーションクエリは、BigQuery から他のデータを問い合わせるモードです。可視の日付は、取得条件で 12月1日または 12月2日と出ます。

| 層 | 何を持つか | いつ読むか | 誰が更新するか |
|---|---|---|---|
| 都度のベクトル RAG | 文書チャンクの埋め込み | 質問のたび | 索引の再構築 |
| Neo4j Agent のグラフ | 口座、人、システムの関係。掲載文は AuraDB への query、explore、update | ブログでは編成の前に共有層として参照する。デモでは他エージェントの結果を書き戻す | ブログは書き戻しを実演する |
| モデル自身の知識 | 学習時に入った事実 | 追加検索なしの zero-shot | モデルの学習 |
| Agent Memory Bank | 会話から抽出した事実。scope 付き | 後続セッション | プラットフォームが会話から更新する |
| Knowledge Catalog | セマンティックな定義と、システムをまたぐ文脈 | Gemini Enterprise が BigQuery の前に業務文脈を引く、と当該記事が書く | カタログ側の定義 |

## 注意点

### 効率の段落と論文の表

ブログの効率の段落は、関係のある部分グラフだけを取る、と書きます。部分グラフは、グラフのうち、その問いに関係する範囲です。引用すると、次の一文です。

> This reduces context token overhead by over 70%, lowers inference costs by up to 4x and slashes latency in multi-turn flows.

直後の別の文は、arXiv:2606.05901 へのリンクを置き、次のように書きます。

> A recent NICD and Neo4j study also showed that grounding agentic flows with knowledge graphs halves hallucinated responses and doubles task success rates, eliminating wasteful retries.

70%、4倍、レイテンシ低下は、論文の Table 2 と Table 3 のどの列にも対応するセルがありません。引用中の task success rates の倍増と wasteful retries に対応するセルも、確認した表にはありません。レイテンシは、論文がデプロイ依存として測定対象外と書いています。この三つを、引用論文の結果として読みません。70% と 4倍の測定条件を書いた、論文以外の付録は、確認した範囲では見つかっていません。

論文は arXiv:2606.05901v2［cs.CL］、2026年7月22日です。著者は Christopher J. Wedge、Joshua Stutter、Danny Dixon、Jacek Cała で、所属は全員 National Innovation Centre for Data（Newcastle University。略称 NICD）です。ヘッダに Neo4j 所属の共著者はいません。会議採録の記載はありません。ライセンスは CC BY-NC-SA 4.0 です。

実験は、英語 Wikipedia のタイトル、節、段落、リンクからなる単純な文書グラフと、手書きの Cypher ツールです。Cypher は、Neo4j に送る問い合わせ文です。より豊かな GraphRAG と、LLM が構築した知識グラフは “beyond the scope of this study” と書かれています。GraphRAG は、グラフを検索に使う、この実験より広い構成です。評価は 510 問、単一の推論モデル、各シナリオ 3 回の中央値です。この表を、Gemini Enterprise と Marketplace エージェントの業務グラフの成績として転用しません。

Table 2 の中央値です。列は vector RAG、vector+graph、zero-shot の順です。括弧は最小から最大です。coarse truthfulness は、誤答を無回答より重く数える点数です。fine-grained truthfulness は、回答の中身をより細かく数える点数です。35 や 63 の 1 点の単位は、確認した記述にはありません。表の precision は factual correctness precision の行で、後文の precision はこの行です。0.15 から 0.36 は完全正解の件数とは別の割合で、何件を割ったかは確認した記述にありません。recall の行と answer relevancy の行は、採用判断には使いません。answer relevancy が何を測るかも、確認した記述にはありません。

| 指標 | vector RAG | vector+graph | zero-shot |
|---|---:|---:|---:|
| factual correctness precision の平均 | 0.15（0.14から0.18） | 0.36（0.34から0.38） | 0.43（0.42から0.45） |
| recall の平均 | 0.13（0.11から0.15） | 0.33（0.32から0.35） | 0.39（0.38から0.41） |
| answer relevancy | 0.35（0.31から0.36） | 0.61（0.61から0.62） | 0.80（0.80から0.81） |
| coarse truthfulness | -31 | -49 | -127 |
| fine-grained truthfulness | 35（25から43） | 63（56から73） | 40.5（39から45） |
| total tokens | 41694 | 45695 | 1108 |

precision の評価件数の中央値は 499、recall は 467 です。長い回答で一部の評価が落ちた、と表注があります。input tokens の中央値は 40094、43652、490 です。論文は、total token は vector の方がわずかに少なく、graph は modest increase だと書きます。45695 は 41694 より約 1 割多いです。

表の -31、-49、-127 は coarse truthfulness の点数で、列の順は vector RAG、vector+graph、zero-shot です。-31 は Table 3 の件数の引き算では再現できず、点数の式は確認した記述にはありません。0.16、0.37、0.59 は、同じ Table 2 の別集計 any-wrong / all の中央値で、同じ順です。この別集計は掲載した表の行ではなく、定義式も、高い方が良いかも、確認した記述にはありません。採用判断には使いません。論文は、coarse の定義での最高は vector RAG だと書きます。

Table 3 は coarse の件数です。中央値で、分母は 510 です。-1 は不正解、0 は無回答、+1 は完全正解です。

| シナリオ | -1 | 0 | +1 |
|---|---:|---:|---:|
| vector RAG | 84 | 363 | 58 |
| vector+graph | 191 | 177 | 142 |
| zero-shot | 301 | 35 | 174 |

論文本文は、vector が答えたのは約 142 件（28.1%）で完全正解は 58 件（11.4%）、vector+graph が答えたのは約 333 件（65.3%）で完全正解は 142 件（28.5%）、zero-shot の完全正解は 174 件（34.1%）で不正解は 301 件（59%）と書きます。28.1% と 28.5% は論文本文の表記です。Table 3 の中央値 142 を 510 で割ると約 27.8% になり、本文の百分率とは一致しません。各区分の中央値を足しても 510 に戻りません。vector の 84、363、58 の和は 505 です。中央値は、実行ごとの合計ではありません。

要旨は、グラフのツールが “can halve the number of hallucinated answers” と書きます。これは、ブログの「幻覚が半減」に対応する著者の文言です。Table 3 の不正解（-1）は、vector の 84 から vector+graph の 191 へ増えます。zero-shot の 301 から 191 への減少は約 37% です。序論の “more than halved” は、安全に拒否するよう促したエージェントが拒否した問いの割合であり、件数では 363 から 177 です。完全正解の 58 から 142 は、vector 比では約 2.4 倍で、zero-shot の 174 より少ないです。fine-grained truthfulness の 35 から 63 は、この指標に限ると 80% 増です。NICD の解説は “Increased AI truthfulness scores by approximately 80%” と書きます。これは二次情報です。一致を見るなら、この fine-grained の中央値です。precision の 0.15 から 0.36 は約 2.4 倍であり、80% 増とは別の計算です。

zero-shot の完全正解 174 は、graph の 142 より多いです。論文は、Wikipedia が学習データに含まれるためだと限定し、非公開の知識ベースではこうならないと書きます。逆に、この表を非公開の業務データへそのまま外挿することも、論文の限定が拒みます。実験のグラフは、業務の口座と人の関係を写したグラフではありません。

### 書き込みと辺の寿命

ブログの例は書き戻しです。掲載抜粋も update を含みます。ただし掲載抜粋の update は、検索索引の抜粋としての確認であり、画面の写しではありません。

知識グラフの辺を TTL で落とす公式スイッチは、ブログ、掲載抜粋、Labs の Marketplace 参照実装、Labs の `mcp-neo4j-cypher` の README、および Neo4j ドキュメントを TTL と関係の expire で見た範囲では、見当たりません。TTL は、データを期限で落とす有効期限です。見つかった近縁は、Cypher の時間型、Getting Started の `validFrom` と `validTo` というモデル例、HTTP トランザクションのアイドル期限、非アクティブな組織メンバーの削除、削除した Aura プロジェクトの 30 日復旧です。これらは、辺の自動失効スイッチではありません。

Memory Bank のセットアップ例では、`memory_revision_default_ttl` が 365 日です。リビジョンは、この期限が付く Memory Bank 側の記憶です。365 日は未設定時の期限であり、グラフの辺の期限ではありません。Memory Bank の文書が書く注意と、この TTL を、Neo4j の辺にも付いていると読む根拠は、2026年12月5日のブログにはありません。

### 参照実装を掲載製品の既定にしない

ここからの環境変数とコードの数値は、Labs または製品版のツールサーバの README と参照実装のものです。掲載エージェントの既定として写しません。MCP は Model Context Protocol の略で、モデルが外部ツールを呼ぶためのプロトコルです。掲載製品が Labs 版または製品版の MCP を同梱するか、同梱するならどの版かは未確認です。

Neo4j Labs の `neo4j-contrib/mcp-neo4j` に含まれる `mcp-neo4j-cypher` の README では、`write_neo4j_cypher` は `--read-only` または `NEO4J_READ_ONLY=true` で無効化します。環境変数表の `NEO4J_READ_ONLY` の既定は false で、未設定時は書き込みクエリを許すと README が書きます。read のタイムアウト既定は 30 秒、スキーマサンプル既定は 1000、応答トークン上限の既定は none です。製品版 `neo4j/mcp` の README は別で、`write-cypher` は `NEO4J_MCP_READ_ONLY=true` で無効になると書きます。`write-cypher` は製品版 README の書き込みツール名で、Labs 版の `write_neo4j_cypher` とは別の名前です。

Labs のリポジトリ先頭は、experimental な Labs プロジェクトであり、Neo4j のサポート対象製品ではないと書きます。Marketplace 向けのパス `3-a2a-ge-marketplace` は参照実装です。Labs は、この参照実装を Monolithic（All-in-one。機能を一つにまとめた形）と書き、公式 MCP のラッパーとは別だと書きます。掲載製品の内部構成ではありません。

参照実装の `execute_cypher` は、生成された Cypher を `driver.execute_query` し、読み書きのフラグを持ちません。`guardrail_check` は、ツール呼び出しの前に、ユーザー発話の文字列へ `drop database`、`detach delete`、`merge (` などの正規表現をかけます。生成後の Cypher の検査でも、辺の古さの検査でもありません。`get_schema` のスキーマ採取は `apoc.meta.schema` の sample 100 です。この 100 は参照実装の値で、README のスキーマサンプル 1000 とは別の実装の数です。何件を数えるかの単位は、確認した記述にありません。APOC は、Neo4j の拡張手続き群です。関数は、採取した全レコードを整形して返します。プロパティは型、関係は方向とラベルになります。`execute_cypher` はクエリ結果を全件受け取ったあと、ツールの応答には先頭 50 件までを返します。`MAX_QUERY_LENGTH` は 2000 です。`DAILY_TOKEN_LIMIT` のコード既定は 50000 ですが、`TRACK_TOKEN_USAGE` の既定は false なので、フラグを立てない限りこの上限は効きません。顧客向けの文は、日次上限に達したことだけを返し、数値は顧客ガイドにありません。`GEMINI_MODEL` のコード既定は `gemini-flash-latest` で、README の設定例は `gemini-2.5-pro` です。掲載製品がどちらのモデルをピンするかは未確認です。

資格の取消は、参照実装の README が `ENTITLEMENT_CANCELLED` で OAuth クライアントを失効させ、対象データベースの資格情報を消すと書きます。同じ実装の `handle_marketplace_event` は、このイベントで追跡用 Order の status を CANCELED にし、`is_active` を false にします。顧客 Aura 上のノードと辺の削除は、その関数の範囲では見当たりません。README の文とコードの差分は、掲載製品の仕様ではありません。日次トークン上限はクエリを拒むだけで、辺の正しさとは別です。

CVE-2026-35402（CVE Record とベンダー advisory [GHSA-x3cv-r3g3-fpg9](https://github.com/neo4j-contrib/mcp-neo4j/security/advisories/GHSA-x3cv-r3g3-fpg9)）は、`mcp-neo4j-cypher` の 0.6.0 未満に限ります。read_only が APOC の CALL で迂回され、書き込み、またはサーバに意図しない外部通信をさせる問題（SSRF）になり得ます。深刻度のスコア CVSS 4.0 は 2.3 で、区分は LOW です。修正バージョンは 0.6.0 です。ベンダーは、サーバの動作を保証する方法はデータベース資格情報の権限を絞ることだと書きます。この CVE を、Marketplace の Neo4j Agent の脆弱性としては確認できていません。SKU の同梱は未確認です。

オープンな報告として、[neo4j-contrib/mcp-neo4j#296](https://github.com/neo4j-contrib/mcp-neo4j/issues/296)（open、2026-07-08）は、0.6.0 の読み取り検査を `apoc.load.json` が通るという主張です。`apoc.load.json` は APOC の手続き名です。この主張が書き込みなのか外部通信なのかは、公開 advisory としては確認していません。[#298](https://github.com/neo4j-contrib/mcp-neo4j/issues/298)（open、2026-08-04）は、HTTP トランスポートが Authorization 無しで session と tools/list に 200 を返すという主張です。どちらも公開 advisory ではなく、SKU の不具合としての確認は取っていません。#296 が参照する GHSA-2rgm-qm78-ggx5 は、NVD、CVE Program、ベンダー advisory としては見つかっていません。再検証が要ります。#209 は 2026-02-02 に完了で閉じられ、フラグが true のとき write ツールは登録されないと、報告者が訂正しています。

### 別入口の数字と混ぜない

2026年2月18日の Gemini CLI 向け Neo4j 拡張は、`neo4j-contrib/mcp-neo4j` の 4 つの MCP サーバを束ねます。そのうち `mcp-neo4j-memory` で、想起、更新、忘却を行う別の入口です。製品版 `neo4j/mcp` ではありません。共著者に Ben Lackey がいます。Marketplace の Neo4j Agent と同じ製品としては書きません。

2026年4月15日の Neo4j の記事（Gemini Enterprise、ADK、公式 MCP、neo4j-agent-memory）と、Glance のコンサルティング事例は、12月の Marketplace 掲載エージェントの測定値ではありません。ADK は Agent Development Kit の略で、エージェントを実装する開発キットです。neo4j-agent-memory はその4月の記事が扱う名前で、Glance は別の事例の名前です。Agent Memory Bank や `mcp-neo4j-memory` と同じものとしては書きません。

### 確認できた限界と、確認できなかったもの

AuraDB の SLA は、Agent の SLA ではありません。SLA は、可用性の目標と、未達のときのクレジットを書く契約です。[neo4j-sla](https://neo4j.com/legal-terms/neo4j-sla/)（Last Updated: October 24, 2025）では、AuraDB Free と AuraDB Professional の Availability Target は Not Offered です。AuraDB Business Critical と AuraDB Virtual Dedicated Cloud は 99.95%（マルチ AZ）です。月間稼働率が 99.95% 未満かつ 99.0% 以上のクレジットは月額の 10%、99.0% 未満は 25% と、この契約が書きます。2026年12月5日のブログと、同日の掲載抜粋には、Agent 自身の SLA、提供リージョン、データレジデンシーはありません。未確認です。Aura のリージョンはインスタンス作成時の選択であり、Agent のレジデンシー保証としては書かれていません。購読料に Aura のコンピュートが含まれるとは、掲載抜粋には書かれていません。

検索索引に出る最終製品更新は 7/15/26 です。2026年12月5日時点では、Console とは別の Marketplace 公開ミラーが Page Not Found と表示し、HTTP ステータスは 200 でした。未確認なのは、索引に出る最終製品更新 7/15/26 です。

掲載抜粋は “There is no usage fee for this product” と “Your subscription fee is billed every month” を併記します。月額の数値は抜粋に無く、価格表の全行は未取得です。金額は断定しません。Labs の Marketplace 向け参照実装の README が書く token-based billing は、掲載抜粋の併記とは別の説明です。参照実装の語を掲載価格に使いません。

製品の RPM、TPM、同時接続、クォータ申請、公開のクライアント SDK、この Agent 向けの Colab、購入者向け IAM の読み書き分離、エラーコード一覧は、確認した一次文書には見当たりません。RPM は分あたりの要求数、TPM は分あたりのトークン数です。Labs のゲートウェイ例は、Cloud Run の `us-central1` を例示します。これはデプロイ例であり、製品の提供リージョンではありません。発行者サービスアカウントの IAM 例（Vertex AI User、Commerce Partner Editor など）は、発行者側の例です。

同じ週の Knowledge Catalog の記事は、カタログ本体の全機能が Preview だと書いているわけではありません。グラフデータベースを必須とも書いていません。役割は、Neo4j Agent の共有層と重なります。

未確認のまま残る項目は、次のとおりです。

- 掲載画面の月額、トークンの販売単位、Aura コンピュートとの合算
- 掲載エージェントの書き込みが既定で有効か
- 辺の由来、更新時刻、失効を製品が持つか。確認した公開文書の範囲では見当たらなかった
- Agent の SLA、リージョン、データレジデンシー
- 製品がピンするモデルと、その廃止日
- ブログは ARD 併用時に可能な動作を説明する。デモで ARD を実際に使用したか、購入者向けにいつ一般提供されたか
- 70% と 4倍の測定条件
- 掲載製品が Labs 版 `mcp-neo4j-cypher` または製品版 `neo4j/mcp` を同梱するか。同梱するならどの版か

## 採用の理由を効率の段落に置かない

現時点の結論は、この構成を、常時参照する知識層を足せばトークンと幻覚が減る、という理由では採用しない、です。システムをまたぐ関係を一箇所に置くという問題設定は、ブログの前半がそのために書かれています。採用するなら、書き手と、古い辺を事実として使うのを止める人を、購読の前に名付けます。

支持になる事実は、次のとおりです。

- ブログは、エージェントが他システムの実体関係を知らないことを問題にし、Neo4j のグラフを共有層にすると書きます
- ブログは、Agentforce の出力から地域と口座の階層グラフを作る例を文章で示します。Workday の報告関係を重ねて差分を検出できる、という応用を続けて書きます
- 掲載抜粋は、自然言語での query、explore、update を製品の説明に含めます
- 論文は、文書グラフ、専用ツール、プロンプトを組み合わせた構成が、vector RAG 単独より完全正解の件数（58 から 142）と precision（0.15 から 0.36）を増やし、拒否（363 から 177）を減らすことを、この Wikipedia の 510 問で示しています。比較単位は構成全体であり、グラフを足した効果だけを分けた測定ではありません

結論を弱める事実は、次のとおりです。

- 70%、4倍、レイテンシ低下は、引用論文の表にありません
- 「幻覚が半減」は、論文が半減と書いた拒否件数とも、Table 3 の不正解件数とも一致しません。不正解は vector より増えます
- zero-shot の完全正解 174 は、graph の 142 より多いです。論文の限定は、Wikipedia が学習データに含まれる場合の話であり、非公開の業務データへの外挿も拒みます
- 実験のグラフは、業務の口座と人の関係を写したグラフではありません
- 書き戻しのデモでは、他エージェントの出力が次の読みの前提になります。辺の失効主体は、製品要件として確認できませんでした
- 同じ週の Knowledge Catalog の例は、グラフデータベースを必須と書いていません。役割は重なります

## 購読の前に分ける三つの置き場

三つの置き場を分けます。

1. デモでグラフに置いた地域と口座の階層とは別に、残高や在籍のように元システムが正本である事実は、Salesforce や Workday に残します。
2. グラフに置くのは、業務で使う語と、システムをまたぐ関係だけにします。誰が辺を書いてよいか、どの遅れまでを真実として使うか、誰が辺を消すかまたは期限を付けるかを、文章の要件にします。製品文書にそのスイッチは確認できませんでした。
3. プロンプトに残すのは、どの層をどの順で見るかという判断手順だけにします。

書き戻しを許可するまでは、接続先データベースの資格情報を読み取り専用にします。使えるなら、書き込みツールも外します。Labs の `mcp-neo4j-cypher` を自分でホストする場合のスイッチは `NEO4J_READ_ONLY=true` です。製品版 `neo4j/mcp` の README が書くスイッチは `NEO4J_MCP_READ_ONLY=true` です。ツール一覧だけを見て、書き込み可能な資格情報を渡したまま、読み取り専用だとは判断しません。CVE-2026-35402 のベンダー advisory は、サーバの動作を保証する方法はデータベース資格情報の権限を絞ることだと書きます。掲載エージェントの画面に同じスイッチがあるかは未確認です。

ブログの例を再現するなら、書き戻しは明示的な許可です。書き込んだ主体と、元データの時刻を辺に残すルールを、グラフの外で先に決めます。

## 効果は自社の質問集合で測る

この 510 問では、文書グラフ、専用ツール、プロンプトを組み合わせた構成で、vector RAG 単独より完全正解が 58 から 142 に増えました。これは構成全体の成績であり、グラフを足した単独の効果ではありません。質問が複数ホップだと同じ改善が出る、という読みは、表からは測れません。複数ホップは、関係を二つ以上たどる質問です。自社の質問集合で確かめる仮説として扱います。

合いにくいのは、次の三つです。

- この構成は、誤答が無回答より高いコストのときに合いにくいです。論文の coarse の定義では誤答の方が重く、その定義での最高は vector RAG です。不正解の件数は 84 から 191 に増えます
- 事実がモデルの学習データにすでにあり、zero-shot の完全正解 174 が、この構成の 142 より多いとき
- 辺に更新主体がいないとき。最後の条件は、論文が測定した範囲の外にあります。業務グラフへ拡張するときの解釈です

## まとめ

購読の判断材料にするなら、効率の段落は外します。残る問いは、システムをまたぐ関係を共有グラフに置く価値が、書き戻しと古い辺のコストを上回るかです。上回る場合だけ、読み取りから始め、書き手と失効の責任者を要件にしたうえで update を開きます。上回るか測れていない間は、都度の検索か、会話に閉じた Memory Bank か、グラフを必須としない Knowledge Catalog の側に、その事実を残します。Memory Bank は公式文書の Gemini Enterprise Agent Platform 上の機能で、ブログの Gemini Enterprise と同一とは確認できていません。

直近の確認は三つに限ります。

1. Console の掲載ページで、価格の数値、読み書き、リージョンを画面から写します。索引抜粋のまま金額を決裁しません。
2. 書き込む人、元システムとの許容遅れ、辺を消す人を、接続の前に 1 枚の要件にします。
3. 効果を見るなら、自社の質問集合で測ります。510 問の Wikipedia の中央値を、自社の削減率として使いません。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- Google Cloud Blog（2026-12-05、JSON-LD の `datePublished`）: [Add knowledge graphs to your context layer in Gemini with the Neo4j Agent](https://cloud.google.com/blog/products/ai-machine-learning/add-knowledge-graphs-to-your-context-layer-in-gemini-with-the-neo4j-agent/)
- Marketplace の Console（2026-12-05 の公開ミラーは Page Not Found を表示し、HTTP ステータスは 200）: [neo4j-agent](https://console.cloud.google.com/marketplace/product/neo4j-mp-public/neo4j-agent)
- 論文 PDF（v2、2026-07-22）: [arXiv:2606.05901](https://arxiv.org/pdf/2606.05901)
- NICD 解説（二次情報）: [nicd.org.uk の解説](https://nicd.org.uk/knowledge-hub/graph-powered-ai-reduces-hallucinations-and-boosts-answer-accuracy)
- Labs 版 Cypher MCP の README（`NEO4J_READ_ONLY`）: [mcp-neo4j-cypher](https://github.com/neo4j-contrib/mcp-neo4j/blob/main/servers/mcp-neo4j-cypher/README.md)
- 製品版 MCP の README（`NEO4J_MCP_READ_ONLY`）: [neo4j/mcp](https://github.com/neo4j/mcp#readme)
- CVE Record: [CVE-2026-35402](https://www.cve.org/CVERecord?id=CVE-2026-35402)
- ベンダー advisory: [GHSA-x3cv-r3g3-fpg9](https://github.com/neo4j-contrib/mcp-neo4j/security/advisories/GHSA-x3cv-r3g3-fpg9)
- Issue: [mcp-neo4j#296](https://github.com/neo4j-contrib/mcp-neo4j/issues/296)
- Issue: [mcp-neo4j#298](https://github.com/neo4j-contrib/mcp-neo4j/issues/298)
- Labs リポジトリ: [neo4j-agent-integrations](https://github.com/neo4j-labs/neo4j-agent-integrations)
- Labs の Marketplace README: [3-a2a-ge-marketplace](https://github.com/neo4j-labs/neo4j-agent-integrations/blob/main/google-gemini-enterprise/3-a2a-ge-marketplace/README.md)
- Aura の SLA（Last Updated October 24, 2025）: [neo4j-sla](https://neo4j.com/legal-terms/neo4j-sla/)
- Agent Memory Bank: [Memory Bank](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank)
- Memory Bank のセットアップ（revision の既定 TTL 365 日は、未設定時のリビジョン期限）: [setup](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/setup)
- Knowledge Catalog の文脈を書く Google Cloud Blog（2026-12-01）: [Google Cloud Blog](https://cloud.google.com/blog/products/data-analytics/from-borderless-data-to-borderless-context)
