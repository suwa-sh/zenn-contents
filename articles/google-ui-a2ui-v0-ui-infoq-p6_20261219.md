---
title: "A2UIはカタログの型とデータを送り描画はクライアントに残す"
emoji: "🧩"
type: "tech"
topics: ["A2UI", "UI", "JSON", "Google"]
published: false
---

A2UI（Agent-to-User Interface）は、エージェントが画面の意図を JSON で宣言し、クライアントが自分の部品で描く仕様です。送るのは部品の型、プロパティ、データであり、HTML や実行可能なスクリプトではありません。描画の実装は Web、モバイル、デスクトップの各クライアントに残ります。

カタログは、エージェントが選べる型と関数の契約を書いた JSON Schema です。読者は、v0.9 のメッセージ、そのカタログが固定する境界、画面を足す前に揃える検証と版を、このページで追えます。InfoQ の「本番の安定版は v0.9.1、サイト上の v1.0 はリリース候補」という語は、2026-07-03 の英語記事時点の記述です。

![記事の全体像](/images/google-ui-a2ui-v0-ui-infoq-p6_20261219/overview.png)
*この記事の全体像。以下、順に解説します。*

## A2UIとは

Google Developers Blog は 2026-04-17 に v0.9 を公開しました。InfoQ Japan は 2026-12-18 に、2026-07-03 の英語記事の訳として報じています。公式ドキュメントの版表（v1.0 仕様ページ、Last Updated Dec 15, 2026）では、現行は v1.0 で、v0.9 は Previous / Closed です。ここから先のメッセージの形は、閉じた版である v0.9 のものです。

v0.9 でサーバーからクライアントへ送るメッセージは、次の 4 種です。メッセージの版フィールド（封筒）は `"version": "v0.9"` です。

| メッセージ | 役割 |
|---|---|
| `createSurface` | 描画面（surface）を作る。`surfaceId` と `catalogId` が必須 |
| `updateComponents` | 部品の型と、子を指す ID を更新する |
| `updateDataModel` | JSON Pointer でデータを更新する |
| `deleteSurface` | その surface を消す |

**surface** は、エージェントが宣言した 1 枚の描画面です。`createSurface` で一度決めた `catalogId` は、その surface が生きているあいだ固定です。変えるには削除して作り直します。`catalogId` は合意した識別子であり、解決できる URL である必要はありません。

部品は木を入れ子では送らず、フラットな隣接リストです。各要素は `id` と `component`（型名）を持ち、子は ID で参照します。木の根は `id: "root"` が 1 つです。

データ束縛は JSON Pointer です。v0.9 の記法は `{ "path": "/..." }` と `{ "call": "関数名", "args": { ... } }` です。`path` はデータモデル上の位置、`call` はカタログに名前で登録した関数の呼び出しです。

**カタログ** は JSON Schema です。エージェントが選べる型と関数の契約を、ここに書きます。Basic catalog（旧称 Standard）は 18 コンポーネントと 14 関数を持ちます。関数は名前で登録し、実装はクライアントが持ちます。

クライアントは、トランスポートのメタデータ `a2uiClientCapabilities` で `supportedCatalogIds` を広告します。任意で `inlineCatalogs`（クライアントが定義を同梱する入口）を載せられます。サーバー側は `acceptsInlineCatalogs` で、それを受け取るかを示せます。`updateDataModel` は、データを更新するメッセージそのものです。それとは別に、能力の交渉とデータモデルの同期は、v0.9 では第一級のメッセージにせず、トランスポートのメタデータに載せます。メタデータとして特定できる項目は、カタログ広告の `supportedCatalogIds`、任意の `inlineCatalogs`、サーバー側の `acceptsInlineCatalogs` です。

公開リポジトリ [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) の説明は、React、Angular、Lit、Flutter、SwiftUI、Jetpack Compose のネイティブ部品で描く、と書いています。2026-12-19 時点でアーカイブされておらず、star は約 2.0 万です。同じ日のレジストリでは、PyPI の Python パッケージ `a2ui-agent-sdk` が 0.14.1、Web 向け参照実装の npm パッケージ `@a2ui/web_core` が 0.18.0 です。

エージェントは、カタログに含まれる型と、名前で呼ぶ関数だけを選びます。クライアントは、その型に対応する自前の部品で描きます。

```mermaid
sequenceDiagram
    participant Agent as "エージェント"
    participant Client as "クライアント"
    Agent->>Client: "createSurface で catalogId を固定"
    Agent->>Client: "updateComponents で型と子 ID"
    Agent->>Client: "updateDataModel で JSON Pointer"
    Client->>Client: "カタログの型を部品で描く"
    Client->>Agent: "action または error"
```

Basic catalog の内訳（[catalogs](https://a2ui.org/concepts/catalogs/)）は次のとおりです。

| 区分 | 個数 | 名前 |
|---|---|---|
| Layout | 7 | Row, Column, List, Card, Tabs, Modal, Divider |
| Display | 5 | Text, Image, Icon, Video, AudioPlayer |
| Inputs | 6 | Button, TextField, CheckBox, ChoicePicker, Slider, DateTimeInput |
| Functions | 14 | required, regex, length, numeric, email, formatString, formatNumber, formatCurrency, formatDate, pluralize, openUrl, and, or, not |

クライアントからサーバーへは `action` と `error` があります。`error.code` が `VALIDATION_FAILED` のとき、`surfaceId`、`path`、`message` を返します。

## 注意点

### 記事の版の地位は、2026-12 の公式版表と並ばない

InfoQ Japan（2026-12-18）は、英語 InfoQ（2026-07-03）を訳しています。その本文は、本番の安定版は v0.9.1 で、サイト上の v1.0 はリリース候補、と書きます。公式の [v1.0 仕様](https://a2ui.org/specification/v1.0-a2ui/) は Status: Current、Created Jun 8, 2026、Last Updated Dec 15, 2026 です。[v0.9.1](https://a2ui.org/specification/v0.9.1-a2ui/) は Status: Closed、v0.9 を supersede し、Last Updated Dec 3, 2025 です。[llms.txt](https://a2ui.org/llms.txt) と [roadmap](https://a2ui.org/roadmap/) の版表も、v1.0 を Current、v0.9.1 と v0.9 を Previous、v0.8 を Deprecated とします。InfoQ の RC という語は、2026-07-03 の記事時点の記述として読みます。

版の文字列も層で違います。送るときの版フィールドの例は `"v0.9"` です。v1.0 の定数は `"1.0"` です。カタログ定義の `protocolVersion` は、省略時の既定が `"0.9"`（先頭の `v` が無い）です。新規に読む正本は v1.0 です。前半の 4 メッセージ、隣接リスト、surface 生存中の `catalogId` 固定は v0.9 の説明です。v1.0 との差としてここで確認できるのは、版の文字列（`"v0.9"` と `"1.0"`）、データ束縛のキー名（v0.9 は `path`、v1.0 は `@path`。`@path` の書き方の中身はキー名までです）、theme の削除、コンポーネントごとの `@catalogId`、`callRendererFunction` の有無です。両者のワイヤ（送るメッセージの形）は互換ではありません。theme は v1.0 で削除された項目です。付いていた場所の中身は、削除されたことまでです。v1.0 では、未知のプロパティを strict では拒否し、relaxed では捨てます。この strict と relaxed はプロパティの扱いであり、コンポーネント型の `STRICT_VALIDATION`（アプリが `allowUnknownElements: false` を渡す設定）とは別です。

### 未知の部品の拒否は、検証を有効にしたときだけ成り立つ

v0.9 仕様の検証ループは、LLM の出力を封筒とカタログのスキーマで検査し、失敗なら `VALIDATION_FAILED` を返す、と書きます。これは検証が走るときの話です。

参照実装 `@a2ui/web_core` の main（commit `1ff5fda`、committer 2026-12-19T02:37:46Z）では、次の 2 段になります。

- `MessageProcessor` は、`validationConfig` を渡さないと `validationConfig` を `undefined` のままにします。
- `PayloadValidator` は、config が無いとき内部フラグ `allowUnknown` を true にします。検証していない呼び出しでは未知要素を通し、未知型でも例外にせず `ComponentModel` を追加します。
- アプリが渡す設定は `validationConfig` の `allowUnknownElements` です。`allowUnknown` とは別の名前です。`allowUnknownElements` が false のとき（`STRICT_VALIDATION`）は、`Unknown component type '…' not found in catalog '…'` を投げます。`RELAXED_VALIDATION` は `allowUnknownElements: true` です。

適合テストも分かれています。`conformance/core/validator_v0_9.yaml` の `test_v09_unknown_component_type` は、`UnknownWidget` に対して `VALIDATION_FAILED` を期待します。`conformance/core/node_resolution.yaml` の `unknown_component_type_placeholder` は、`CustomUnknownWidget` を残し、ノード状態を `unknown-type` / `UNKNOWN_COMPONENT_TYPE` とします。描かないことと、メッセージを拒否することは別です。

[Issue #2297](https://github.com/a2ui-project/a2ui/issues/2297) は 2026-12-19 時点で OPEN（起票 2026-08-17）です。起票者は、`@a2ui/web_core` 0.10.6 の当時の v0.9 経路が、カタログに無い型をエラーにせず components model へ入れ、3 つの描画器は何も描かなかった、と書いています。現行プロセッサは `typescript/core/web_core/src/processing/message-processor.ts` で、config 無しなら未知型を通す点は上のソースと一致します。

### 任意コードを載せないことは、関数の実行リスクがゼロという意味ではない

ペイロードに実行可能コードを載せない、という仕様の文と、クライアントが登録した関数を名前で実行する、という仕組みは両立します。関数はユーザー操作以外でも走り得ます。プロパティ束縛は、部品のプロパティに束縛した関数が描画時に走る経路で、データ更新の `updateDataModel` とは別です。ほかに、検証と、エージェントからの要求でも走り得ます。v0.9.1 は、エージェント側に置いた関数をクライアントから遠隔で呼ぶこと、エージェントから描画器へ関数の実行を要求すること（v0.9 のメッセージ型に `callRendererFunction` は無い）、誰が呼べるかの許可設定（`allowedCallers`）をサポートしません。

v0.9 基本カタログ（commit `1ff5fda` の `catalogs/basic/v0_9/catalog.json`）の `functions.openUrl` は、`call`、`args.url`、`returnType: "void"` だけで、`requiresUserActivation` も `allowedCallers` もありません。現行 main の `executeOpenUrl` は `http:`、`https:`、`mailto:`、`tel:` だけを許し、それ以外のスキームは `A2uiExpressionError` を投げます。`window.open` には `noopener,noreferrer` を付けます。`types.ts` の `requiresUserActivation` は任意で、実行時はフラグが無いと操作チェックを素通りします。

[CVE-2026-10032](https://nvd.nist.gov/vuln/detail/CVE-2026-10032) は、この `openUrl` の過去の実装です。NVD（掲載 2026-08-04、更新 2026-10-23）の CPE（影響を受ける版の識別子）は `@a2ui/web_core` の 0.9.0 以上 0.10.2 未満です。内容は、エージェントが渡した URL をスキーム検査なしで `window.open` に渡し、Button のクリックで `javascript:` がそのオリジンのスクリプトになる、というものです。NVD の説明文は Critical と書きます。スコアは CVSS 4.0 が 6.1 MEDIUM（出典 `cve-coordination@google.com`）、CVSS 3.1 が 6.1 MEDIUM（出典 `nvd@nist.gov`）です。採用で使うのは版の範囲です。説明文の Critical とスコアの MEDIUM は、出典が両方書いており、一方には寄せません。ベンダー advisory [GHSA-72qq-p3r5-f7wq](https://github.com/a2ui-project/a2ui/security/advisories/GHSA-72qq-p3r5-f7wq) は 2026-08-03 公開、severity は critical です。修正 PR [#1707](https://github.com/a2ui-project/a2ui/pull/1707) は 2026-06-19 に MERGED です。2026-12-19 の npm latest 0.18.0 は、この CPE の範囲の外です。0.18.0 の実行確認はしていません。別件の有無は、採用前に NVD と GitHub advisory を見ます。

[Issue #2296](https://github.com/a2ui-project/a2ui/issues/2296) は 2026-11-02 に CLOSED です。プロパティ束縛の `openUrl` が描画時に走る、という報告で、close が指すのは v1.0 基本カタログを足した PR [#2859](https://github.com/a2ui-project/a2ui/pull/2859)（MERGED 2026-10-01）です。v0.9 のカタログ JSON に操作フラグが無いことは、上の `1ff5fda` で確認しています。v1 カタログ JSON の同フラグは、概念ページの既定と、採用するカタログ JSON の実値を別に見ます。概念ページでは既定は false で、true にするときは `allowedCallers` が `rendererOnly` である必要があります。

v1.0 の `callRendererFunction` は、カタログが `allowedCallers` を `agentOnly` または `rendererOrAgent` にした関数を、ユーザー操作なしで呼べます。`requiresUserActivation: true` かつ `rendererOnly` 以外は、カタログ読込時に拒否する、と仕様にあります。v0.9 のメッセージ型に `callRendererFunction` はありません。

Text のスキーマ説明は、単純な Markdown を許し、HTML、画像、リンクは含まない、と description に書きます。描画器が除去するかは、この説明文だけでは決まりません。採用前に描画器の実装を確認します。描画器が本番向けかは、このページでは断定しません。採用する描画器のページの表記で判断します。

### リポジトリの活発さは、star の整数では読まない

star は約 2.0 万（2026-12-19 時点）です。`pushedAt` は 2026-12-19T03:12:13Z で、これは任意ブランチへの push です。default branch `main` の committer date は 2026-12-19T02:37:46Z です。

## 許可する部品をどう宣言するか

デザインシステムとエージェントの境界はカタログです。部品を増やす承認は、クライアントを出荷するチームが持ちます。エージェントに、カタログに無い意図をその場の HTML で埋めさせません。

許可する部品は、次の 3 つが揃って初めてエージェントが使えます。

1. カタログ JSON Schema に、型と関数の契約を書きます。`catalogId` と、スキーマ自身の識別子である `$id` は同じ文字列にします。手順でいう版付きの `catalogId` は、その識別子で版が分かることまでで、文字列の形は採用するカタログの `$id` に合わせます。
2. クライアントが、その型のネイティブ部品と、関数名の実装を出荷します。
3. クライアントが `supportedCatalogIds` でその `catalogId` を広告し、エージェントは広告された ID だけを `createSurface` に使います。

`inlineCatalogs` は、クライアントが定義を同梱する任意の入口です。サーバーが受け取るかは `acceptsInlineCatalogs` です。これは、明示して開く追加の承認スイッチです。カタログに無い意図を既定で通す入口にはしません。v0.9 では 1 surface に 1 catalogId で、生存中は変えません。

v1.0 では、コンポーネントごとの `@catalogId` で複数カタログを混ぜられます。明示の `@catalogId` も surface の `catalogId` も無いエントリは、`supportedCatalogIds` へフォールバックせずエラーになります。

未知の型が来たときの仕様上の拒否は、スキーマ検証が失敗したときの `VALIDATION_FAILED` です。参照実装でそれを既定にするには、アプリが `validationConfig` を渡し、`allowUnknownElements: false` にします。検証を渡さないコンストラクタは、未知型をモデルに入れます。

catalogs ページは、Basic をそのまま使うことも、見た目だけ変えることも、ドメインのカタログと併用することも、置き換えることもできる、と書きます。契約になるのは、そのとき選んだカタログです。Google Developers Blog（2026-04-17）は、開発者は既にデザインシステムを持っているのでエージェントは既存のフロントエンドの部品を使う、という理由で Standard を Basic に改称した、と書きます。

この境界は、仕様の意図としては維持できます。実装が検証を既定で掛ける、という読みは維持できません。`acceptsInlineCatalogs` を有効にすると、広告済みカタログの外に定義を受け取る入口ができます。

## 近い仕様と何が違うか

公式の [when-to-use](https://a2ui.org/when-to-use-a2ui/) と [concepts/overview](https://a2ui.org/concepts/overview/) に沿う対比です。

| 基準 | A2UI | MCP Apps | json-render | AG-UI |
|---|---|---|---|---|
| 送るもの | 自分のカタログのレイアウトデータとデータ | 事前に組んだ HTML へのリンク（`ui://`） | 自分のカタログから組んだ JSON spec | UI の中身ではなく、A2UI を運ぶ経路の一つ |
| 誰が描くか | アプリがネイティブ部品で描く | ホストがサンドボックスの iframe または webview で描く | json-render の描画器 | トランスポートであり、描画仕様ではない |
| 公式の位置 | 宣言データとして UI を渡す | 第三者が組んだ Web アプリを iframe に載せる | カタログ由来の JSON spec を描画器が描く | A2UI を運ぶ経路の名前であり、描画仕様ではない |

overview は、A2UI の輸送の名前として AG-UI、A2A、MCP、WebSockets を挙げます。表の AG-UI 列はそのうちの一つで、描画仕様ではありません。A2A と WebSockets は表の外の輸送名です。MCP Apps は、MCP という名前とは別に、事前に組んだ HTML を iframe または webview に載せる方式です。when-to-use（公開表記 2026-12-04）は、MCP Apps を iframe または webview の中の Web アプリとし、A2UI はネイティブに組む、と書きます。同時に、両者は併用できる、とも書きます。MCP overview は、A2UI の surface に MCP Apps の `ui://` HTML を埋め込む経路と、MCP Apps ホストの `ui://` の中に A2UI 描画器を包む経路を分けて案内します。A2UI のメッセージが HTML を iframe で渡す方式ではない、という対比と、併用の経路は分けて読みます。`/introduction/what-is-a2ui/` は 2026-12-19 時点で `/concepts/overview/` へリダイレクトし、overview 本文に "No iframes" という句はありません。

Google Developers Blog（2026-04-17）は "Vercel's json-renderer" が A2UI を proof of concept としてサポートする、と書きます。when-to-use の表は列名を json-render とし、送るものを「カタログの部品から組んだ JSON spec」とします。ブログの json-renderer と、2026-12 の比較表の json-render が同一プロダクトかは、名前の対応までしか分かっていません。

ホストが部品を持たず、サーバーが組んだ HTML をサンドボックスで出したいなら、公式の対比どおり MCP Apps 側の問題になります。A2UI のカタログ承認では足りません。

## 新規の画面で固定する順序

新規にエージェントの画面を足すときは、次の順で境界を固定します。

1. 正本は v1.0（Status Current、Last Updated Dec 15, 2026）を読みます。v0.9 は閉じた版として、ワイヤの差（`"v0.9"` と `"1.0"`、`path` と `@path`）を併記します。InfoQ の RC という語は 2026-07-03 の記事時点に限ります。
2. 部品の追加承認は、クライアントを出荷するチームが持ちます。足すときは、版付きの `catalogId` と、その型のネイティブ部品を同じリリースに入れます。エージェントには広告した ID だけを渡します。
3. カタログに無い意図は、その場の HTML で埋めません。`acceptsInlineCatalogs` は、明示して開く追加スイッチとして扱います。
4. 描画側は `validationConfig` を渡し、`allowUnknownElements: false` にします。既定の `MessageProcessor` は未知型をモデルに入れます。何も描かないことと、メッセージを拒否することは別です。
5. `@a2ui/web_core` は CVE-2026-10032 の範囲（0.9.0 以上 0.10.2 未満）を使いません。2026-12-19 の npm latest 0.18.0 はその CPE の外です。実行確認はしていません。
6. v0.9 の `openUrl` スキーマにユーザー操作フラグはありません。現行 main の `executeOpenUrl` は `javascript:` を拒否します。#2296 の close は v1.0 カタログを足した #2859 を指すので、v0.9 のカタログに操作フラグが付いたとは読みません。採用する版のカタログ JSON で、`openUrl` のフラグの有無を見ます。

## まとめ

A2UI は、エージェントがカタログ内の型とデータだけを JSON で渡し、描画はクライアントの部品に残す仕様です。v0.9 のサーバー向けメッセージは `createSurface`、`updateComponents`、`updateDataModel`、`deleteSurface` の 4 種で、surface の `catalogId` は生存中固定です。

2026-12-15 更新の公式版表では現行は v1.0 です。InfoQ の RC という語は 2026-07-03 時点の記述に限ります。未知の型を拒否するのは、検証を有効にし `allowUnknownElements: false` にしたときです。ペイロードにコードを載せないことと、クライアントが名前で関数を実行することは両立します。`@a2ui/web_core` は 0.9.0 以上 0.10.2 未満を使わないでください。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [A2UI v0.9: The New Standard for Portable, Framework-Agnostic Generative UI](https://developers.googleblog.com/a2ui-v0-9-generative-ui/)（Google Developers Blog、ページ上の日付 APRIL 17, 2026）
- [InfoQ Japan（2026年12月18日。原文は 2026-07-03）](https://www.infoq.com/jp/news/2026/12/google-a2ui-genui/)
- [InfoQ 英語原文](https://www.infoq.com/news/2026/07/google-a2ui-genui/)
- [v0.9 protocol（Status Closed、pin `1ff5fda`）](https://raw.githubusercontent.com/a2ui-project/a2ui/1ff5fdafe9b0d2d8ea310ef5e7ebc7742e12bd9d/specification/v0_9/docs/a2ui_protocol.md)
- [v0.9.1](https://a2ui.org/specification/v0.9.1-a2ui/)
- [v1.0（Status Current）](https://a2ui.org/specification/v1.0-a2ui/)
- [Catalogs](https://a2ui.org/concepts/catalogs/)
- [Messages](https://a2ui.org/concepts/messages/)
- [Actions, Events and Functions](https://a2ui.org/concepts/actions-and-functions/)
- [Overview](https://a2ui.org/concepts/overview/)
- [When to use A2UI](https://a2ui.org/when-to-use-a2ui/)
- [Roadmap](https://a2ui.org/roadmap/)
- [llms.txt](https://a2ui.org/llms.txt)
- [Evolution guide（pin `1ff5fda`）](https://raw.githubusercontent.com/a2ui-project/a2ui/1ff5fdafe9b0d2d8ea310ef5e7ebc7742e12bd9d/specification/v1_0/docs/evolution_guide.md)
- [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)
- [Issue #2297](https://github.com/a2ui-project/a2ui/issues/2297)
- [Issue #2296](https://github.com/a2ui-project/a2ui/issues/2296)
- [PR #1707](https://github.com/a2ui-project/a2ui/pull/1707)
- [PR #2859](https://github.com/a2ui-project/a2ui/pull/2859)
- [CVE-2026-10032](https://nvd.nist.gov/vuln/detail/CVE-2026-10032)
- [GHSA-72qq-p3r5-f7wq](https://github.com/a2ui-project/a2ui/security/advisories/GHSA-72qq-p3r5-f7wq)
