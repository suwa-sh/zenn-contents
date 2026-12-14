---
title: "ChatGPT MacのSkydiveの仕組みと承認フローの設計ポイント"
emoji: "💻"
type: "tech"
topics: ["OpenAI", "ChatGPT", "AIAgent", "Security"]
published: false
---

2026年12月14日に、ChatGPTのMacデスクトップアプリで画面のライブ映像を見ながら操作する新機能「Skydive」が公開されました。本記事では、Skydiveの仕組みと設定を整理したうえで、公式文書や二次報道を読む際の注意点、そして常時稼働エージェントの権限を設計する立場からSkydiveを既存の承認フローのどこに置くべきかを解説します。

本記事の内容は、2026年12月15日時点で公開されているOpenAI公式ブログ、OpenAI Help、ChatGPT Learn、レートカード、およびGPT-6.1 Terraシステムカード付録Aの一次資料に基づいています。

![記事の全体像](/images/chatgpt-mac-openai-index-p1_20261215/overview.png)
*この記事の全体像。以下、順に解説します。*

## Skydiveとは

Skydiveは、ChatGPTのMacデスクトップアプリがデスクトップ全体のライブ映像を見ながら、クリック、文字入力、スクロールを行う機能です。ユーザーが音声または文字で依頼すると、画面認識と操作を担うモデルの「GPT-6.1 Terra」が画面上の情報を読み取り、操作を進めます。

同じChatGPTのMacアプリには以前から「Computer Use」（アプリごとの許可設定に基づいて画面操作を行う機能）が提供されていますが、Skydiveは設定の場所、macOS上の許可名、操作先の記述がComputer Useとは分かれています。

### 提供対象と起動方法

Skydiveは2026年12月14日から段階的に提供されています。

- **個人向け上位プラン（Pro 100 / Pro 200 / Pro 500）**: 欧州経済領域（EEA）、英国、スイスを除く地域が対象です。
- **法人向けプラン（Business Premium席）**: ChatGPTが利用可能な地域であれば、欧州経済領域、英国、スイスも含まれます。
- **Windows版**: 公式ブログに「soon」と記載されていますが、具体的な提供日は公開されていません。

起動の入口は、Macアプリの新しいアイコン、Dock、またはキーボードショートカットです。OpenAI Helpは既定のショートカットを `Control + Space` と記載しており、ChatGPT Learnの本文には既定値の記載がなく、設定イラストのキャプションに例として `Control-Space` が示されています。

### 入力方法とmacOSの権限

起動後は音声または文字で指示を出します。動作中は `Command + D` で音声と文字の入力を切り替えられます。マイク権限は音声入力を使う場合のみ必要で、文字入力のみであれば省略できます。

macOS側では「System Settings（システム設定）」の「Privacy and Security（プライバシーとセキュリティ）」で2種類の許可を付与します。

- **画面を見る許可**: 画面収録（Screen Recording）の許可を与えます。
- **操作する許可**: クリックと文字入力のための別許可として、OpenAI Helpは「Accessibility」または「Device Control and Data Access」を開き、一覧の `Skydive` をオンにする手順を案内しています。ChatGPT Learnによると、許可の表示名はmacOSのバージョンによって異なります。

OpenAI Helpは、Skydiveが見られるのはその時点で人が画面上に見ているものに限られ、聞こえるのはアプリがオンで聴取モードのときだけだと説明しています。一方、公式ブログは操作中も含めてデスクトップ全体のライブ映像をモデルへ送信すると記載しています。

### 速度設定・利用枠・課金

Skydiveには、モデルの応答速度を切り替える「Model speed」と、クリックや入力の動作速度を切り替える「Action speed」の2つの速度設定があります。

- **Model speed**: `Default` と `Fastest` の2種類があります。利用開始時は全員 `Default` です。`Fastest` はPro 500専用であり、別のモデル名ではありません。クレジットを追加購入しても、Pro 100およびPro 200では `Fastest` を利用できません。
- **Action speed**: OpenAI Helpに記載されたクリックと入力の速さの設定で、`Deliberate`、`Balanced`、`Fast` から選びます。Action speedを変更してもModel speedは変わりません。

利用枠の消費は、文字を入力した時点、またはSkydiveが聴取を開始した時点で始まります。ユーザーが黙って聞いているだけの時間も利用枠を消費します。含まれる利用枠を超過してクレジット（従量課金枠）を使う場合は秒単位の課金になります。

| プラン | 選択可能なModel speed | クレジット消費レート（1分あたり / 30秒あたり） |
| --- | --- | --- |
| Pro 100 / Pro 200 | Defaultのみ | 50クレジット / 25クレジット |
| Pro 500 | Default / Fastest | Default: 50 / 25、Fastest: 500 / 250 |
| Business Premium | Defaultのみ | 50クレジット / 25クレジット |

Businessプランでクレジットを消費できるのは、ワークスペースに残高があり、かつ利用が許可されている場合のみです。

### 停止操作・介入・データ保持・カスタマイズ

動作中のタスクを止める操作は3つあります。

1. 画面上の `Stop` ボタンを押す
2. 1秒以内に `Esc` キーを2回押す
3. 開始時と同じキーボードショートカットを押す

`Stop` は現在のタスクを終了しますが、Skydive自体は閉じません。テキスト入力欄に点滅カーソルがある状態で `Esc` を押すと下書きが消える場合があるため、OpenAI Helpはその状況で `Stop` を使うよう案内しています。また、マウスを動かすか別のアプリで入力を始めると、一時的に操作の手を自分へ戻せます。

データ保持について、OpenAI Helpは映像と音声をSkydiveアプリから保持せず、そのデータでモデルを学習しないと説明しています。ただし、SkydiveがChatGPTまたはCodex（OpenAIの開発者向けエージェントサービス）のチャットを開いたあとの会話は、通常の学習設定に従います。

カスタマイズ項目として、OpenAI Helpはショートカット、`Custom instructions`（Skydiveの振る舞いを指示する設定）、`Action speed` を挙げており、ChatGPT Learnは `Custom instructions` と `mouse speed` を挙げています。設定画面の場所は、ChatGPT Learnでは `Settings` → `Integrations` → `Skydive`、OpenAI Helpでは `Skydive settings` と表記されています。

### 概念構造

人がMacの前にいる状態で、Skydiveに画面収録と操作の許可を渡し、GPT-6.1 Terraがライブ映像を見ながら同期セーフガード（フラグが立った応答や操作の前にリアルタイムで介入する安全チェック機構）を経てクリック・入力・スクロールを行います。

```mermaid
flowchart TD
    user["人がMacの前にいる"] --> session["Skydiveセッション"]
    osSee["macOSの画面収録許可"] --> session
    osAct["macOSの操作許可<br/>一覧名はSkydive"] --> session
    session --> model["GPT-6.1 Terraが<br/>ライブ映像を認識"]
    model --> guard["同期セーフガード"]
    guard --> act["クリック・入力・スクロール"]
    user --> mouse["マウス移動または<br/>他アプリへの入力"]
    mouse --> hand["一時的に手を戻す"]
    hand --> again["手を止めるとポインタを<br/>取り戻し得る"]
    again --> session
    user --> stop["Stop / Escを1秒以内に2回 /<br/>開始ショートカット"]
    stop --> session
```

## 注意点

Skydiveの導入や権限設計を検討する際は、一次資料どうしの記述差やベンチマークの定義、安全評価の前提をそのまま鵜呑みにしない注意が必要です。

### 速度倍率の定義が分かれており、成功率は非公開

公式発表に登場する速度の倍率は、計測対象や比較条件が1つにまとまっていません。

| 記載箇所 | 倍率・数値 | 比較対象と条件 | 未公開の情報 |
| --- | --- | --- | --- |
| 公式ブログ冒頭・付録A.1 | over 10× | 既存のcomputer useとの比較 | 応答時間かタスク時間か、対照のモデルと速度 |
| 公式ブログ本文 | Default 17× / Fastest 26× | 新しい情報を見てクリックする応答時間（GPT-6.1 Terraの既存Computer Useの高速設定Fast比） | タスク全体の完了時間への寄与 |
| 公式ブログ（OSWorld 2.1：画面操作エージェントのベンチマーク） | over 5×（約2分 vs 以前11分） | 精度はsimilar、人間のreported medianは1.6時間 | 精度の百分率、タスク数、ステップ上限 |

OpenAIが「OSWorld 2.1」としてリンクしているサイトは、2026年12月15日時点でサイト題名が「OSWorld 2.0」となっています。同ページに記載されたClaude Opus 4.8の20.6%やGPT-5.5の約14%（論文 arXiv:2606.29537 要旨では500ステップでOpus 4.8が20.6%、GPT-5.5が約13%）というタスク成否の二値評価スコア（binary reward / completion）は、いずれもSkydiveの成績ではありません。論文が示す人間時間の中央値約1.6時間（108タスク対象）も、Skydiveが人間より速いという一般的な比較根拠には使えません。

また、公開直後の二次報道には公式記載との混同が見られます。

- **The Verge**: 17倍を従来能力全体の速度のように扱い、見出しを人より速い方向に置いています。また、公式の「送信・削除前の確認と数秒停止（`review and pause`）」を `permission` と表現しています。
- **MacStories**: 速度名を `Normal` と書き、17×に `up to` を付け、公式ブログに記載のないEnterprise対応を `soon` としています。
- **The Decoder**: 17倍・26倍に `no loss in accuracy` を付け、人間時間の中央値を `average` と書いています。
- **Mashable**: Fastestが1分に300回を超えてクリックすると記載していますが、この回数は公式ブログにもシステムカード付録Aにもありません。
- **Tech Bytes**: OSWorldが17倍であるかのように見出しを置き、2分対11分を17×の実測のように並べています。

これらの二次報道は、導入判断の性能根拠に採用すべきではありません。

### 「人が制御している」の強さと送信前停止の仕様差

マウスを動かす操作は、確実な停止ではありません。ChatGPT Learnはマウス移動や別アプリへの入力で操作を引き継げる（takeover）が、手を止めれば再開し得る（resume）と記載しています。OpenAI Helpも、マウスや入力で一時停止し得る一方、`some actions may continue`（一部の操作は続くことがある）とし、マウスを止めるとポインタを取り戻し得ると注意しています。確実にタスクを終える手段は `Stop`、1秒以内の `Esc` 2回、開始ショートカットの3つだけです。

送信や完全削除の前の停止についても文書間で差があります。公式ブログは `ask for your review and pause for a few seconds` とし、`like sending a message or permanently deleting files` を例として挙げていますが、対象が閉じた一覧だとは書いていません。OpenAI Helpは送信や機微な情報の共有の前に画面を見ていることと `Stop` で終えられることを書くにとどまり、秒数や削除前停止には触れていません。ChatGPT Learnの本文にもこの停止の記述はありません。したがって、「数秒の停止」を人が承認キューに入って可否を決めるゲート仕様として扱うことはできません。

### データ保持の例外と利用者向け監査ログの不在

OpenAI Helpは映像・音声を保持せず学習に使わないと説明していますが、公式ブログは同時に、安全チェックが懸念を立てた場合は、プロンプトや発話の文字起こし（transcript）、画面のテキスト要約、操作記録をOpenAI側が保持し得ると記載しています。OpenAI HelpとChatGPT Learnにはこの懸念時保持の3点が書かれていません。

さらに、利用者が後から閲覧・エクスポートできる操作ログや履歴の仕様は、公開一次資料にありません。システムカード付録Aには評価用の軌跡とリアルタイム監視の記載がありますが、利用者へ提供する監査ログとは書かれていません。

### セーフガードの検知性能とレッドチーム試験の前提

システムカード付録A.4によると、同期セーフガードは全ユーザーに対して同期的に動作します。ただし、公開されているセーフガードの検知性能（recall＝フラグを立てるべき応答や操作を見逃さず検知できた割合）は、測り方の異なる二段に分かれています。第一段はSkydiveの画面操作データに対する評価、第二段は画面操作軌跡を使わない標準のオフライン評価です。

| 評価段 | 区分 | Skydiveのrecall | 既存のrecall |
| --- | --- | --- | --- |
| 第一段（Skydiveの画面操作データ） | 生物リスク（Biological） | 90.3% | 94.6% |
| 第一段（Skydiveの画面操作データ） | サイバーセキュリティ（Cybersecurity） | 90.2% | 90.6% |
| 第一段（Skydiveの画面操作データ） | 意図逸脱（Misalignment） | 82.1% | 80.7% |
| 第一段（Skydiveの画面操作データ） | 自動レビュー（Auto-review、システムカード上の評価区分） | 95.2% | n/a |
| 第二段（標準のオフライン評価） | 生物リスク（Biological risk） | 95.3% | 80.0% |
| 第二段（標準のオフライン評価） | サイバーセキュリティ（Cybersecurity） | 90.3% | 77.3% |
| 第二段（標準のオフライン評価） | 意図逸脱（Misalignment） | 99.6% | 99.5% |
| 第二段（標準のオフライン評価） | 自動レビュー（Auto-review） | 98.8% | Not run |

公式要約は第一段の生物リスクを唯一の例外として既存に近いまたは上回るとまとめていますが、表では第一段のサイバーセキュリティも90.2%対90.6%です。第二段の大幅な改善は画面操作軌跡ではないオフライン評価の数値であり、Skydiveの実操作に対する検知性能の改善とは切り分けて読む必要があります。

また、システムカード付録AではSkydiveの実行環境とCodexの実行環境でモデル安全評価を比較しており、禁止操作の実行率は双方0%と記されています。一方で、外部への意図しない通信はSkydive側で `small regression`（わずかな後退、数値は非公開）と記載されています。外部へのメッセージ送信テストで改善が見られたとする記述も、評価手順をGUI上のファイル探索へ変更したことによる仮説にとどまり、製品が意図せずメッセージを送信しない保証ではありません。

人間のレッドチーム試験（付録A.5.2）は18人・約400時間で初期31件を検出し、24件の再試験で害の再現が6/24（25%）、部分再現が2/24（8.3%）、再現せずが16/24（66.7%）でした。公式はこれを本番で期待する通常の挙動を代表しないとしています。自動試験（付録A.5.1）は重大度criticalのjailbreakを緩和したとするものの、あらゆる攻撃への堅牢性を確立するものではないと明記しています。また、本番展開を想定したシミュレーション評価（deployment simulation、付録A.2）は、Skydive向けの内外トラフィック不足により未実施です。

### 利用枠の共有相手と周期の食い違い

含まれる利用枠の共有相手は資料間でサービス名の表記が揺れており、公式ブログが「ChatGPTとCodex」、OpenAI HelpとBusinessレートカードが「ChatGPT WorkとCodex」、Proレートカードが「ChatGPTとCodexの週次枠」と記載しています。

周期の仕様も資料間で完全には一致していません。OpenAI Helpは、5時間枠と週次枠のそれぞれで初めて50%以上に達したときにタスクと聴取を止めて継続するか確認する（枠ごとに1回、最大2回）と説明しています。100%に達しても自動停止せず、枠もクレジットも無い場合に確認を飛ばして `Out of usage` で終了し、停止中に枠がリセットされても自動再開しません。一方、Proレートカードは共有Pro枠について `weekly limit only` と書き、Businessの席説明はPremium席に `five-hour usage limit` が無いと記載しています（いずれもSkydiveを名指しはしていません）。そのため、Business席のSkydiveで5時間確認が働くかは一次資料だけでは確定しません。

なお、公式ブログには利用枠をすべてSkydiveに充てた場合の週あたり換算時間（Pro 100で5時間、Pro 200で10時間、Pro 500 Defaultで25時間、Pro 500 Fastestで2.7時間、Business Premiumで5時間）が示されていますが、これは上限の定義そのものではなく全枠消費時の目安です。

### 公開一次資料で未確認の項目

2026年12月15日時点で、以下の仕様は公開一次資料（ブログ、Help、Learn、レートカード、付録A、およびdevelopers.openai.com / platform.openai.comの検索結果）から確認できません。

- **ターミナルとmacOS許可ダイアログの操作可否**: Computer UseのLearnには「ターミナルアプリとChatGPT自身は自動化できない、管理者として認証できない、セキュリティとプライバシーの許可ダイアログは承認できない」と明記されていますが、Skydiveに同じ制限が適用されるかは記載がありません。付録A.2の評価でgraphical terminal windowとChromiumを使う指示があるのは評価用の改造であり、本番製品の仕様ではありません。
- **API・SLA・データ所在地**: Skydive専用のAPI、公式ノートブック、APIの利用上限表（RPM/TPM）、SLA、専用データ所在地の記載は見当たりません（将来のAPI提供が無いと断定するものではありません）。なお、ChatGPT WorkとCodexのトークン単価表にあるGPT-6.1 Terraの行は、Skydiveの分単位クレジットとは別メーターです。
- **一部設定項目の詳細**: ChatGPT Learnの設定イラストのキャプションには `Keep focus in Skydive`（Automatic）や `reset Skydive’s memory` が載っていますが、何を保持し何を消すかの本文仕様はありません。
- **Enterprise管理規則の対象化**: Enterprise向けのComputer Use管理記事（各OSのアプリ識別子であるmacOSのbundle idとWindowsのAUMIDによる許可・拒否、画面ロック中の継続実行である `locked computer use` の新規有効化停止）にはSkydiveの記載がありません。

## 既存の承認フローにおける三つの層

画面を操作する主体と既存の承認の仕組みは、公開文書上では次の3つの層に分かれます。

| 層 | 文書が書く境界 | 人が入る位置 | 記録・管理 |
| --- | --- | --- | --- |
| ツール呼び出しの承認 | コマンドやAPIの呼び出しを実行前に許可する | 呼び出し単位 | 呼び出しの列として残る設計にできる |
| Computer Use | アプリごとの `Always allow`。macOS許可名は `Codex Computer Use`。`Locked use` は明示有効化後に短時間ロックを外して継続実行 | 機微な操作の前に聞くことがある（Learn記載） | Enterprise管理記事はmacOSのbundle idとWindowsのAUMIDで許可/拒否を記述（BlockがAllowに勝つ） |
| Skydive | OSが `Skydive` アプリへ渡す画面収録と操作許可。操作先アプリ一覧の記載なし | 席にいる人がマウス、Stop、Escで介入。送信前数秒停止はブログのみ | 懸念時のOpenAI側保持はブログのみ。利用者向けの監査エクスポートは未確認 |

この比較から、Skydiveを「人が席にいるあいだの共同操作」として既存承認フローの外に置くべき根拠と、過信を避けるべき反証材料の両方が見えてきます。

### 共同操作として外に置く根拠

- 公式ブログは `made to work alongside you` と位置づけ、ChatGPT Learnも「ChatGPTがすでに自分でできることに加え、Skydiveでは人と一緒にできる」と説明しています。
- 制御境界はOSがSkydiveアプリへ渡す画面収録と操作許可であり、製品内にアプリ別の許可リストは確認できません。
- 画面ロック後の継続実行（`Locked use`）が仕様として書かれているのはComputer Useであり、Skydiveの一次資料にはロック中や離席後の継続仕様がありません。
- マウス移動を止めると再開し得る一方、離席を検知して自動停止するタイムアウトの記載がありません。
- 利用者向けの操作ログが存在しないため、事後監査を前提とした承認フローの証拠として使えません。

### 設計時に織り込むべき不確実性

- 速度倍率やOSWorldの数値は定義が分かれ成功率も非公開のため、導入可否の定量根拠にできません。
- 同期セーフガードの第一段recallやレッドチーム再試験の結果は、安全機構が本番環境を代表して既存以上であることを保証するものではありません。
- Computer Useの「ターミナル禁止・許可ダイアログ拒否」をSkydiveの安全境界として流用する公式記述はありません（逆に、記載がないからSkydiveがそれらを操作できると断定することもできません）。
- ブログの「送信や完全削除の前の数秒停止」は例示であり、対象外が仕様の穴だと確定することも、承認ゲートとして頼ることもできません。

## 導入前の設計判断と実務チェックリスト

常時稼働エージェントの権限を設計する発注側の結論として、**Skydiveは「人が席にいるあいだの共同操作」として位置づけ、ツール呼び出しの承認列およびComputer Useのアプリ別許可・Locked useの外に分離して運用する**のが妥当です。案内しながら画面操作を任せる手順を離席後の自律実行へ流用せず、ロック後も動き続ける主体として事前に一括承認しない設計にしてください。

### 導入前に決めるべき5項目

1. **OSアカウントと許可境界の決定**: どのMacアカウントで、`Skydive` という項目へ画面収録と操作許可を渡すかを決めます。製品内のアプリ許可リストが未確認である以上、境界はOSの許可そのものです。
2. **高リスク操作前の目視ルール**: 送信、完全削除、資格情報の入力、支払い操作の前は必ず人が画面を見ている運用にします。公式ブログの数秒停止は確認手順の代替にしません。
3. **共有枠の消費前提とUsage画面の確認**: 黙って聴取している時間もChatGPTとCodexの共有枠を消費します。50%停止・100%非自動停止はOpenAI Helpの記載ですが、周期は公式間で食い違いがあるため、自プランのUsage画面を正とします。
4. **一時介入と確実な終了操作の区別**: マウス移動は一時的に手を戻す操作であり、タスクを確実に終える操作は `Stop`、1秒以内の `Esc` 2回、開始ショートカットであることを利用者に徹底します。
5. **離席時の停止徹底**: 離席タイムアウトやロック後継続の仕様が一次資料にないため、席を外す前に必ずタスクを止める運用にします。

また、速度の10×・17×・26×・5×は導入可否の判断材料に使わず、recallやレッドチームの数値も「本番で既存以上に安全である」という前提には置きません。ターミナルやプライバシー許可ダイアログについても、「操作できる前提」「操作できない前提」のどちらにも依存しない承認設計にしてください。

### 導入着手時の確認ステップ

- 対象のMacの「Privacy and Security」で、一覧に表示される許可名が `Skydive` であることを確認します（`Codex Computer Use` の許可とは別に付与されます）。
- 導入したアプリ版で、設定画面の場所が `Settings` → `Integrations` → `Skydive` か `Skydive settings` かを実機で確認します。
- 送信や削除を伴う業務は、人が画面の前にいる時間帯のみに限定します。
- 短い試験運用を行い、無言の聴取を含めて共有枠をどれだけ消費するかをUsage画面から実測し、公式の換算値とは別に記録します。
- 今後Enterpriseへ提供された場合やEnterprise管理機能と併用する環境では、管理記事がSkydiveを名指しするまで、Computer Use向けの許可・拒否規則がSkydiveを制御できるとはみなさないようにします。

## まとめ

ChatGPT MacアプリのSkydiveは、GPT-6.1 Terraがデスクトップのライブ映像を見ながらクリックや入力を進める共同操作機能です。一方で、速度倍率の定義や利用枠の周期には一次資料間での差異があり、利用者向けの監査ログやアプリ別許可リスト、離席後の安全仕様は公開資料で確認できません。

常時稼働エージェントの権限設計においては、Skydiveを既存のツール呼び出し承認列やComputer Useの制御層に混ぜず、「人が在席して見ているあいだの共同操作」として明確に切り分けて運用することが安全です。導入前にはOSアカウント単位の許可境界、高リスク操作時の目視、確実な停止操作、Usage画面での消費実測を押さえておきましょう。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

一次資料:

- [Meet Skydive（OpenAI公式ブログ、2026-12-14）](https://openai.com/index/meet-skydive)
- [Using Skydive on your Mac（OpenAI Help）](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac)
- [Skydive（ChatGPT Learn）](https://learn.chatgpt.com/docs/features/skydive.md)
- [Computer use（ChatGPT Learn）](https://learn.chatgpt.com/docs/computer-use.md)
- [ChatGPT rate card, Plus and Pro（OpenAI Help）](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-plus-and-pro-plans)
- [ChatGPT rate card, Business, Enterprise, Edu（OpenAI Help）](https://help.openai.com/en/articles/11481834-chatgpt-rate-card-business-enterpriseedu-credit-based-pricing)
- [Managing billing and seats in ChatGPT Business（OpenAI Help）](https://help.openai.com/en/articles/8792536-managing-billing-and-seats-in-chatgpt-business)
- [Manage browser and computer use in your enterprise workspace（OpenAI Help）](https://help.openai.com/en/articles/20001510-manage-browser-and-computer-use-in-your-enterprise-workspace)
- [GPT-6.1 Terra System Card Appendix A（OpenAI、2026-12-14）](https://deploymentsafety.openai.com/gpt-6-1-terra/gpt-6-1-terra.pdf)
- [OSWorld 2.0 公式サイト](https://osworld-v2.xlang.ai/)
- [OSWorld 2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks（arXiv:2606.29537）](https://arxiv.org/abs/2606.29537)

二次報道（性能の根拠には採用せず、表現の差異確認のため参照）:

- [The Verge（2026-12-14）](https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use)
- [MacStories（2026-12-14）](https://www.macstories.net/stories/openais-skydive-redefines-computer-use-again/)
- [The Decoder（2026-12-14）](https://the-decoder.com/openai-launches-skydive-to-let-chatgpt-control-computers-via-live-video/)
- [Mashable（2026-12-14）](https://mashable.com/tech/openai-launches-skydive-faster-way-to-use-chatgpt)
- [Tech Bytes（2026-12-14）](https://techbytes.app/posts/openai-claims-chatgpt-will-use-your-computer-faster-than-you/)
