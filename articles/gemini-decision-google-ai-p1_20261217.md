---
title: "Gemini Decision 2の仕組みと導入判断 出力トークン0の判断専用モデル"
emoji: "🧭"
type: "tech"
topics: ["Gemini", "GoogleCloud", "LLM", "AI", "AIAgent"]
published: false
---

Googleが2026年12月15日に公開した判断専用モデル「Gemini Decision 2」について、APIの仕組み、3つの質問型、料金とレート制限、注意点、そして実務システムへの組み込み基準を整理します。本記事の価格・順位・仕様は2026年12月17日時点の公開ドキュメントおよび公開ベンチマークに基づくものであり、SDKやAPIの実機実行は行っていません。

![記事の全体像](/images/gemini-decision-google-ai-p1_20261217/overview.png)
*この記事の全体像。以下、順に解説します。*

## Gemini Decision 2とは

Gemini Decision 2（モデルID: `gemini-decision-2`）は、Googleが2026年12月15日にDecisions API（`v1beta`）へ公開した判断専用モデルです。Google DeepMindのPrincipal ScientistであるFelix Yu氏とProduct ManagerのSarah McCarthy氏の連名ブログで発表されました。

自由文生成を主目的とする汎用LLM（大規模言語モデル）とは役割を分け、入力データに対して「真偽（yes/no）」「選択肢の分類」「評価基準に沿ったスコア」といった閉じた問いに、確率と信頼度つきで答えることに特化しています。

### 3つの質問型と出力トークン0の構造

入力はテキスト・画像・音声・動画・PDFを1つの共有入力として受け取り、1回のAPI呼び出しで最大1,000個の閉じた問いに回答できます。返答の `usage.total_output_tokens` は構造上0であり、公式のchangelogでも "zero output tokens" と明記されています。

利用できる質問型は次の3つです。

- **`noul`（二値判定）**: 肯定形の質問に対し、yesである確率を `[0, 1]` の範囲で返します。信頼度は `max(noul, 1-noul)` で算出され、`[0.5, 1.0]` の範囲を取ります。
- **`choice`（多肢選択）**: 2〜255個の閉じた選択肢の中から、合計が1になる確率分布と最上位の選択肢IDを返します。
- **`score`（順序尺度スコア）**: 2〜255段階（推奨は2〜10段階）のルーブリック（段階ごとの評価基準表）に基づき、期待値を返します。期待値であるため、段階の中間値も取り得ます。Decision 2における `score` の信頼度は、確率の最大値ではなく「期待値の周りへの確率の集まり方（0〜1）」で表されます。

1リクエスト内では、共有入力が1回だけプレフィル（入力を事前処理して内部表現を作る工程）され、その上で各質問が互いに参照（attend）せず独立に評価されます。判断理由の説明文が必要なケースは、公式の使い分け表で自由文生成やツール呼び出しを担うInteractions API側に位置づけられています。

```mermaid
flowchart TD
  doc["共有入力<br/>テキスト・画像・音声・動画・PDF"]
  prefill["1回のプレフィル"]
  noul["noul<br/>yesの確率と信頼度"]
  choice["choice<br/>選択肢IDと確率分布"]
  score["score<br/>期待値・確率分布・信頼度"]
  answers["回答オブジェクト answers<br/>出力トークン数は0"]
  reason["説明文が必要なとき<br/>Interactions APIを利用"]
  doc --> prefill
  prefill --> noul
  prefill --> choice
  prefill --> score
  noul --> answers
  choice --> answers
  score --> answers
  answers -.-> reason
```

`choice` 型では、各選択肢を識別するためのキーが評価前にUTF-8バイト順で並び替えられ、確率が同点の場合はアルファベット順の先頭キーが選ばれます。モデル自体はキー文字列を見ません。また、`none_of_the_above`（上記のいずれでもない）のような位置に依存するキーは避けるよう公式ドキュメントに記載があります。どの選択肢も入力に合致しない場合でも、確率はいずれかの選択肢の上に分配されます。

### 主な仕様・API・料金とレート制限

コンテキスト上限は、共有入力と質問を合わせて262,144トークンです。質問数は1〜1,000個で、質問の指示文はテキストのみ指定できます。質問キーは `[A-Za-z0-9_-]+` の1〜64文字、選択肢キーは1〜128文字かつ最大512 UTF-8バイト、JSONの入れ子は最大100段です。

利用経路はGoogle AI Studio側のDeveloper APIと、Google Cloud側の2系統が用意されています。

- **Developer API**: エンドポイントは `POST https://generativelanguage.googleapis.com/v1beta/decisions`（認証ヘッダ `x-goog-api-key`）。Python向けSDKでは `google-genai` 3.2以降の `client.decisions.create` が案内されています（実行未確認）。
- **Google Cloud**: モデルIDは同じく `gemini-decision-2` で、エンドポイントは `global`・`us`・`eu` の3つです。呼び出しには `aiplatform.endpoints.predict` 権限（事前定義ロール `roles/aiplatform.user`）、Cloud Storage上の `gs://` オブジェクト参照には `storage.objects.get` 権限が必要です。消費オプションとして通常の従量課金であるStandard PayGoと、優先処理枠を使うPriority PayGo（リクエストヘッダ `X-Vertex-AI-LLM-Shared-Request-Type: priority`）が用意されています。

2026年12月17日時点のDeveloper API価格表では、有料枠の入力単価はテキスト・画像・動画・音声・PDFいずれも100万トークンあたり0.10ドルです。出力行は "Not applicable (0 output tokens)"、コンテキストキャッシュは "Not available" と記載されています。共有入力はリクエストあたり1回だけ計上され、各質問の指示文（`instructions`）・評価基準（`criteria`）・内部の整形用トークンが入力トークンに加算されます。無料枠は入力無料で、データは製品改善に利用されます（有料枠は製品改善に利用されません）。

Developer APIのレート制限（2026年12月17日時点、[rate limits](https://aistudio.google.com/docs/rate-limits) 本文）はプロジェクト単位で設定されており、1日あたりリクエスト数（RPD）は太平洋時間の深夜にリセットされます。なお、ページの一般節には「記載値は保証されない」と明記されています。

| ティア | RPM（1分あたり） | TPM（1分あたりトークン） | RPD（1日あたり） |
|---|---:|---:|---|
| Free | 200 | 50,000 | 10,000 |
| Tier 1 | 4,500 | 3,000,000 | 150,000 |
| Tier 2 | 15,000 | 12,000,000 | Unlimited |
| Tier 3 | 90,000 | 60,000,000 | Unlimited |

公式の入口としては、[Decisions APIドキュメント](https://aistudio.google.com/docs/decisions-api)、[学習ページ](https://aistudio.google.com/learn/getting-started-with-gemini-decisions-api)、[Cloud開発者ガイド](https://docs.cloud.google.com/gemini-platform/models/capabilities/decisions/developer-guide)に加え、[Google Gemini Cookbookのノートブック](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_started_decisions.ipynb)（[Colab版](https://colab.research.google.com/github/google-gemini/cookbook/blob/main/quickstarts/Get_started_decisions.ipynb)）および[GoogleCloudPlatformの入門ノートブック](https://github.com/GoogleCloudPlatform/generative-ai/blob/main/gemini/decisions/intro_decisions_api.ipynb)が公開されています（ノートブック内のモデルID指定は未確認）。

## 注意点と誇張されやすいポイント

公開直後の発表や報道では、ベンチマーク順位やコスト・機能の範囲が広く解釈されやすい箇所があります。公開資料の定義と条件を踏まえ、誤読を避けるべき7点を整理します。

### 1. 「首位タイの79」というベンチマーク表記

Googleの公式ブログは、第三者ベンチマークであるArtificial Analysis（AA）のDecision Index（全閾値にわたる平均利得を集計した指標）でスコア79を記録し「首位タイ」と紹介しています。一方、2026年12月17日時点の[AAのDecision 2ページ](https://artificialanalysis.ai/decision-models/gemini-decision-2)では、整数表示は79ながら順位は34モデル中2位となっています。1位は同じく整数表示79の[GLiDE v1.3](https://artificialanalysis.ai/decision-models/glide-v1-3)です。

整数表示が同じでも順位が1位と2位に分かれており、小数点以下の差や評価項目別の点数はチャート表示のみで本文テキストには掲載されていません。また、Decision Indexは全閾値の平均利得を測る指標であり、特定のカットオフ値でエージェント評価をそのまま置き換えてよいという検証には当たりません。さらにタスク単価の表示では、Decision 2が100万タスクあたり341ドル（29位）であるのに対し、GLiDE v1.3は142ドル（入力単価0.04ドル/100万トークン）となっています。

### 2. 「約4割短縮」の出典

Google公式ブログに記載されたエンドツーエンドのレイテンシは120〜170msという幅で示されています。一方、一部の報道（[ITmedia 2026年12月16日](https://www.itmedia.co.jp/aiplus/article/2612/16/2000004066/)）で見られる「約4割短縮」という表現は、AAが計測するTime per Taskにおいて前世代モデルのDecision 1の211msからDecision 2の123msへ縮んだ変化率（約41.7%）を言い換えたものです。同記事の「66→79」「341ドル対142ドル（約2.4倍）」もAA表示の言い換えです。[PC Watch（2026年12月16日）](https://pc.watch.impress.co.jp/docs/news/2165421.html)は「約4割」を使わず120〜170msを引用し、入力0.10ドルを約16円（1ドル約162円換算）と紹介しています。

### 3. 費用単位は「判定1回の定額」ではない

「出力トークンが0」という特徴から、判定回数ごとの定額課金と誤解しがちですが、公式の請求単位は入力トークンのままです。出力価格が "Not applicable" なのは生成文が無料だからではなく、出力トークン数そのものが0だからです。

質問文や評価基準（`criteria`）が長くなれば、その分だけ入力トークンが増えます。PDFを扱う場合も、既定では「ページ画像」と「抽出テキスト」の両方がコンテキストと課金対象に入ります。Decisions APIドキュメントによると、ページ画像は解像度 `low` で1ページあたり約266トークン、`medium` で約520トークンを消費します。どちらか一方に絞りたい場合はPDFの入力層を指定する `content_layers` で削減できます。なお、動画とPDFに `ultra_high` を指定するとHTTP 400エラーになります。

### 4. 「0.10ドル均一」が成り立つ経路は限られる

100万トークンあたり0.10ドルという単価が当てはまるのは、Developer APIの有料枠と、Google CloudのStandard PayGoにおけるGlobal入力です。2026年12月17日時点の[Cloud価格ページ](https://cloud.google.com/model-garden/pricing)には、Gemini Decision 2 (Preview) の入力単価として以下の2つの表（StandardタブとPriorityタブ）が掲載されています。

| 消費オプション | Global入力（100万トークン） | 非グローバル入力（100万トークン） |
|---|---:|---:|
| Standard PayGo | 0.10ドル | 0.11ドル |
| Priority PayGo | 0.18ドル | 0.198ドル |

長文プレミアムはなく256Kトークンまで均一単価で、HTTP 200の応答のみが課金対象（4xx/5xxは非課金）という一般規則が適用されます。なお、Developer APIにPriorityオプションはありません。トークンの端数丸め仕様は未確認です。

### 5. クラスタリングや順位付けは専用エンドポイントではない

[Vercelのchangelog（2026年12月15日）](https://vercel.com/changelog/gemini-decision-2-now-available-on-ai-gateway)は、Gemini Decision 2の用途としてclassification、routing、clustering、ranking、rubric-based scoringを挙げています。しかしAPIが提供している型はあくまで `noul` / `choice` / `score` の3種類のみであり、クラスタリングや順位付けの専用エンドポイントがあるわけではありません。

Cloudドキュメントが "clustering score" と呼ぶのは、データ群を自動分割する機能ではなく、`score` の期待値周りに確率がどれだけ集中しているかを示すスカラー値（信頼度）のことです。順位付けを行いたい場合は、アプリケーション側で各アイテムの `score` を比較して並べ替える必要があります。

また、Vercel AI Gateway経由（モデルID: `google/gemini-decision-2`）では、利用する呼び出しインターフェースによって対応モダリティが異なります。AI SDK 7経由はテキスト・画像・動画・音声・複数ページPDFに対応しますが、OpenAI互換のDecisions APIおよびTypeSafe互換インターフェースはゲートウェイ上でテキストと画像のみという制限があります。これはゲートウェイ側の制限であり、Google API全体の制限ではありません。

### 6. デモ数値と社内利用事例の前提

公式ブログには「100件のPDFを1秒未満で処理」「2,330判定を9.7秒で処理」「音声の課金分類」「YouTube推薦」「Shoppingで10超の選好を1つの決定に集約」といった事例が挙げられています。これらはいずれもGoogleの自己申告であり、PDFのページ数・解像度・同時実行数などの再現条件はブログ本文に記載されていません。

なお、AAのDecision 2要約欄では対応モダリティがtext・image・audio・videoとなっておりPDFの記載がありませんが、Google公式ドキュメントはPDF対応を明記しています。AA要約欄の欠落をPDF非対応と解釈しないよう注意が必要です。

### 7. 兄弟質問による数値の微差と未確認仕様

同じリクエスト内で複数質問を束ねる場合、質問同士は互いを参照しませんが、複数質問をまとめて処理する内部バッチの都合（unaligned batch packing）により、同一リクエスト内の兄弟質問の増減で返る数値がわずかにずれることが公式のcalibration節に記されています。

また、2026年12月17日時点で以下の仕様は公式ページ上で確認できていません。

- Google CloudにおけるDecision 2専用のRPM・TPM上限（Standard PayGoのティア表はPreviewモデル非適用とされ、Priority一覧にもDecisionのTPM数値記載がない）
- 課金トークンの丸め規則、音声の長さ上限、動画のデフォルトfps、質問文単体の文字数上限、同時接続数、Decision 2専用のタイムアウト秒数
- Developer APIのレートページ一般節にある「10分あたり支出上限（Tier 1は10ドル、Tier 2・3は200ドル）」がDecision 2にもそのまま適用されるか

## Decision 1からの変化と移行時の判断

Gemini Decision 2は、2026年11月11日に公開されたDecision 1と並行して提供されています。2026年12月17日時点で、両モデルとも廃止日は未掲載であり、Decision 1からの乗り換え期限は公告されていません。

| 項目 | Decision 1 | Decision 2 |
|---|---|---|
| 公開日・廃止予定 | 2026年11月11日。廃止日未掲載 | 2026年12月15日。廃止日未掲載 |
| 入力単価（Developer API） | 0.10ドル / 100万トークン | 0.10ドル / 100万トークン |
| 出力 | Not applicable（0 output tokens） | Not applicable（0 output tokens） |
| `noul` の範囲 | 0.01〜0.99 にクリップ | `[0, 1]` |
| `score` の信頼度 | `max(probabilities)`（最大確率） | 期待値周りへの確率の集まり（0〜1） |
| Developer APIのレート表 | Decision 2と同じ4段 | Free〜Tier 3の4段 |
| 公式ブログのe2e遅延 | 150〜250ms（公開時主張） | 120〜170ms（公開時主張） |
| AA表示（2026年12月17日） | 指数66（24位）、211ms（19位）、100万タスク345ドル（31位） | 指数79（2位）、123ms（7位）、100万タスク341ドル（29位） |

Decision 1からDecision 2へ切り替える際に最も重要なのは、**閾値をそのまま持ち込めない**点です。`noul` のクリップ有無や `score` の信頼度定義が変わっており、公式のcalibration節でも「質問型ごとに、本番と同じ質問バッチ構成で、ラベル付きトラフィックを見て閾値を切り直すこと」を求めています。ドキュメント内のサンプルコードにある `0.9` や `0.6` といった数値は例示に過ぎず、推奨運用値ではありません。

## Developer APIとCloud（Preview）の選び方

導入経路としてDeveloper APIとGoogle Cloud（Preview）のどちらを選ぶかは、認証・ストレージ連携・エラー処理・データ保持要件で決まります。

| 項目 | Developer API | Google Cloud（Preview） |
|---|---|---|
| 認証 | APIキー（`x-goog-api-key`） | Bearerトークン（`roles/aiplatform.user`） |
| `gs://` 参照 | 直接不可（Google AI側のFiles API / YouTube URL / HTTPS / インライン） | 呼び出し元に `storage.objects.get` があれば可（us/euのリージョン外はHTTP 400） |
| Priority処理 | 非対応 | Priority PayGo対応（Global 0.18ドル、非グローバル 0.198ドル） |
| Batch / 予約帯域 | Batch非対応 | Batch・Provisioned Throughput（予約帯域）・Deferred（遅延実行）・Fixed quota（固定クォータ）等の商用向け実行オプション非対応 |
| レート制限の明示 | RPM / TPM / RPDを表で公開 | Decision 2専用のRPM / TPM行なし（未確認） |
| 安全フィルタで答えが無いとき | HTTP 400（回答オブジェクト `answers` は返らない） | HTTPエラーにせず `answers` が空または欠落（理由を返す `prompt_feedback` フィールドに記載） |
| データ所在地 | 数値SLA・確約の記載見当たらず | Preview中は所在地の確約なし。単一リージョン非対応 |
| SLA | 確認した範囲に数値SLA表なし | 通常の生成用メソッド（`generateContent` / `streamGenerateContent`）のオンライン推論99.5%のみ。`decisions` は対象列になく、pre-GAは除外 |

特にGoogle Cloud（Preview）でマルチモーダル入力を扱う場合は、データ保持とセキュリティ制約を事前に確認する必要があります。

- **Preview中のキャッシュ保持**: 画像・音声から導出したトークンはプロジェクト単位でメモリに最大24時間保持され、キャッシュ無効化設定（`cacheConfig.disableCache`）を指定してもPreview中は無効化できません。
- **過去のディスク残存とゼロ保持要件**: 2026年12月16日 12:00 AM PSTより前に処理した画像・音声・動画・PDFのコピーは、`eu` と `global` でディスクに最大28日残る可能性があります（テキストのみは対象外）。公式ドキュメントは、ゼロ保持（データ非保持）が必須の要件ではマルチモーダル入力にDecisions APIを使わないよう明記しています。
- **規制・鍵管理・ネットワーク境界**: ITAR（米国国際武器取引規則）やIL5（米国防総省の機密影響レベル5）の環境ではHTTP 400 `FAILED_PRECONDITION` となります。CMEK（顧客管理の暗号鍵）はPreviewで非対応です。VPC-SC（VPC Service Controlsによるネットワーク境界制御）には対応しますが、境界内の `http(s)` メディアURL指定はHTTP 400になります。

## エージェント評価・実務システムへの組み込み基準

ここまでの仕様と制約を踏まえると、Gemini Decision 2は「閉じた判定と閾値制御」を切り出す用途に向いており、理由文や構造化抽出を含む生成処理の全面置換には向いていません。実務システムやAIエージェントの評価基盤に組み込む際は、次の5つの基準で設計を分けるのが堅実です。

### 1. 期待値の型を先に分け、閾値はアプリ側で版管理する

「指示を守ったか（yes/no）」「固定カテゴリへの振り分け」「定義済みルーブリックによる採点」といった閉じた問いだけを `noul` / `choice` / `score` へ切り出します。公式プロダクトには閾値一覧や変更履歴を管理する機能が見当たらないため、閾値・同点時の扱い・低信頼度時の人手フォールバックはアプリケーション側の設定台帳で版管理します。兄弟質問の構成変更でも数値がわずかに揺れるため、**モデルID × 質問型 × 本番の質問バッチ形**の単位で版を残す設計が安全です。

### 2. 理由文・項目抽出・ツール引数は生成API側に残す

「なぜその判定になったのか」という説明文、文書からの項目抽出、引数つきツール呼び出しの妥当性検証は、引き続きInteractions APIなど別の生成呼び出し側で扱います。`score` の閾値だけで評価全体を置き換えると、原因追跡や引数検証の精度を落とすリスクがあります。

### 3. 共有入力の利点と追加トークンを合算して試算する

長い文書や動画・PDFに対して多数の独立したチェック項目を一度に走らせる構成は、共有入力のプレフィルがリクエストあたり1回で済むため相性がよい設計です。見積もり時は、共有入力だけでなく各質問の基準文（`instructions` / `criteria`）、PDFの解像度設定と `content_layers` の有無、Cloud利用時の非グローバル単価（0.11ドル）やPriority単価（0.18〜0.198ドル）を合算します。また、AAの100万タスク試算ではDecision 2（341ドル）がGLiDE v1.3（142ドル）より高くなっており、入力単価0.10ドルであってもタスク単位で最安とは限らない点も比較軸に入れます。

### 4. 高額執行の保護と安全フィルタ欠落の分離

公式のベストプラクティスでも、高額な支払い・払い戻し・権限変更といった影響の大きい操作は、確率が閾値を超えても自動執行せず、人手または第二の確認を挟むよう求められています。

また、安全フィルタによって回答オブジェクト（`answers`）が返らない経路は「不合格（低スコア）」とは別の状態として扱います。Developer APIではHTTP 400、Cloudでは空または欠落した `answers` と `prompt_feedback` というように呼び出し経路によって挙動が異なるため、経路に合わせた分岐実装が必要です。

### 5. コンプライアンス・SLA必須の業務はPreview対象外にする

データ所在地の確約、CMEK、マルチモーダル入力でのゼロ保持、あるいは99.5%以上の数値SLAが契約上必須となる業務は、現時点（Preview）のDecisions APIの対象外として線引きします。

なお、これらの判断を見直す転換点としては、①公式が閾値の版管理を製品機能として提供したとき、②`decisions` がSLA対象列に追加されたとき、③価格体系が判定回数の定額制へ変わったとき、の3点が挙げられます（いずれも2026年12月17日時点では未確認）。

## まとめ

Gemini Decision 2は、テキストから動画・PDFまでの共有入力を1回プレフィルし、出力トークン0で最大1,000個の閉じた問い（`noul` / `choice` / `score`）を確率・信頼度つきで返せる判断専用モデルです。Developer API有料枠およびCloud StandardのGlobal入力で100万トークンあたり0.10ドルという分かりやすい単価の一方、請求単位は入力トークンのままであり、PDFの解像度設定やCloudの非グローバル・Priority単価、さらにPreview特有のキャッシュ保持・SLA対象外という制約を正しく織り込む必要があります。

導入にあたっては、閉じた判定だけをDecisions APIへ切り出し、説明文や抽出・ツール呼び出しは生成API側に残す役割分担が基本になります。閾値はDecision 1から持ち込まず、本番と同じ質問バッチ構成で校正したうえでアプリ側の台帳で版管理し、安全フィルタによる欠落や高額執行の保護経路を明示的に設計しておくと安全に運用できます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Gemini Decision 2（Google公式ブログ、2026年12月15日）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)
- [Decisions API ドキュメント（Google AI for Developers）](https://aistudio.google.com/docs/decisions-api)
- [gemini-decision-2 モデルページ](https://aistudio.google.com/docs/models/gemini-decision-2)
- [Getting started with Gemini Decisions API（学習ページ）](https://aistudio.google.com/learn/getting-started-with-gemini-decisions-api)
- [Developer API 料金表](https://aistudio.google.com/docs/pricing)
- [Developer API レート制限](https://aistudio.google.com/docs/rate-limits)
- [Gemini API Changelog（2026年12月15日）](https://aistudio.google.com/docs/changelog)
- [Gemini API Deprecations](https://aistudio.google.com/docs/deprecations)
- [Gemini Decision 1 公開ブログ（2026年11月11日）](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/)
- [Google Cloud Gemini Decision モデルページ](https://docs.cloud.google.com/gemini/platform/models/gemini/decision)
- [Google Cloud Decisions 概要](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions)
- [Google Cloud Decisions 開発者ガイド](https://docs.cloud.google.com/gemini-platform/models/capabilities/decisions/developer-guide)
- [Google Cloud Model Garden 料金表](https://cloud.google.com/model-garden/pricing)
- [Vertex AI Gemini Online Inference SLA](https://cloud.google.com/vertex-ai/generative-ai/sla)
- [Google Gemini Cookbook: Get_started_decisions.ipynb](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_started_decisions.ipynb)
- [GoogleCloudPlatform: intro_decisions_api.ipynb](https://github.com/GoogleCloudPlatform/generative-ai/blob/main/gemini/decisions/intro_decisions_api.ipynb)
- [Vercel Changelog: Gemini Decision 2 on AI Gateway（2026年12月15日）](https://vercel.com/changelog/gemini-decision-2-now-available-on-ai-gateway)
- [Artificial Analysis: Gemini Decision 2](https://artificialanalysis.ai/decision-models/gemini-decision-2)
- [Artificial Analysis: Gemini Decision 1](https://artificialanalysis.ai/decision-models/gemini-decision-1)
- [Artificial Analysis: GLiDE v1.3](https://artificialanalysis.ai/decision-models/glide-v1-3)
- [Artificial Analysis: Decision Index Methodology](https://artificialanalysis.ai/methodology/decision-index)
- [ITmedia AI+ 報道記事（2026年12月16日）](https://www.itmedia.co.jp/aiplus/article/2612/16/2000004066/)
- [PC Watch 報道記事（2026年12月16日）](https://pc.watch.impress.co.jp/docs/news/2165421.html)
