---
title: "AIエージェントは指示を守ったか？ バグ修正で作る最初の評価テスト"
emoji: "🧪"
type: "tech"
topics: ["AI", "Testing", "ClaudeCode"]
published: false
---

「バグを直すときは、先に失敗するテストを書いてください」。エージェントがこの指示を守るか、同じバグ報告を繰り返し渡して測ります。修正前後のテスト結果と、作業中にテストを書いた順番を別々に記録する方法を紹介します。

![比較条件、実行環境、採点、導入判断の全体像](/images/eval-engineering_20261212/overview.png)

## エージェントの評価テストとは

評価テスト（eval）は、エージェントに課題を与え、あらかじめ決めた条件を満たしたかを調べるテストです。たとえば「空の入力で例外が出る」という報告を渡し、修正後に例外が消えるかを確かめます。「先にテストを書く」という指示まで評価したいなら、作業中の操作も記録します。

同じ入力でもエージェントの行動は変わります。そこで、指示を入れた版と外した版をそれぞれ複数回実行し、成功した回数を比べます。この課題、採点方法、比較結果をリポジトリで管理し、変更のたびに測り直すのが Eval Engineering です。

## 評価の特徴：TDD の指示を五語に縮めても先にテストを書くか

Daniel Moka 氏は、同じバグ報告に対して、テスト駆動開発（TDD）の指示を「三文」「短い五語」「なし」に変えました。三文版には「バグを再現するテストを書く」「実行して失敗を確認する」「コードを直す」とあります。五語版は `Use TDD for bug fixes.` です。依頼文には、15ユーロの買い物に20ユーロのクーポンを使うと合計が負になる症状だけを書きました。下表は氏が Claude Code で報告した値です。各セルは、テストを先に書き、失敗を確認してから実装を直した回数を示します。[実験の紹介](https://x.com/dmokafa/status/2131025185046200740)

| モデル | 三文 | 五語 | 指示なし |
|---|---:|---:|---:|
| Sonnet 5.5 | 5/5 | 5/5 | 0/5 |
| Opus 5.5 | 5/5 | 5/5 | 2/5 |
| DeepSeek V4.1 Flash | 5/5 | 5/5 | 1/5 |
| GPT 6.2 | 5/5 | 5/5 | 5/5 |

Sonnet 5.5 の行を横に読むと、この課題では短い指示でも作業順が変わっています。GPT 6.2 は三条件とも同じです。指示ありの列だけを測ると、この違いを見落とします。

## 評価を実行する仕組みの構造

### システムコンテキスト図

ハーネスは、モデルにファイル編集やテスト実行の道具を渡して作業を進めるソフトウェアです。ここでは Claude Code が該当します。指示の効果を比べる間はモデルとハーネスを固定します。将来の変更とも比べられるように、今回測った各条件の成績をベースラインとして保存します。

```mermaid
flowchart LR
  author["規則の著者"]
  repo["対象リポジトリ"]
  model["モデル"]
  harness["ハーネス"]
  grader["採点"]
  record["スコアとベースライン"]
  author --> repo
  repo --> harness
  model --> harness
  harness --> grader
  grader --> record
  record --> author
```

### コンテナ図

評価ランナーは、各条件を順に実行するプログラムです。毎回、バグが残っている同じ版から作業コピーを用意します。対話画面を開かずに動かしたエージェントの操作は、1行ずつイベントを記録するファイルに保存します。採点側にはその記録と修正後のファイルを渡します。

```mermaid
flowchart TB
  subgraph host["実行ホスト"]
    runner["評価ランナー"]
    checks["採点スクリプト"]
    baseline["ベースライン"]
  end
  subgraph trial["1試行の作業コピー"]
    agents["指示ファイル<br/>AGENTS.md"]
    src["対象コード"]
  end
  agent["非対話で動く Claude Code"]
  transcript["操作記録<br/>transcript.jsonl"]
  runner --> trial
  runner --> agent
  agent --> transcript
  agent --> src
  checks --> src
  checks --> transcript
  checks --> baseline
```

### コンポーネント図

採点を二つに分けます。「結果」は修正後にテストが通り、追加テストを残して実装の修正だけを戻すと対象のテストが落ちること。「軌跡」はテスト編集、対象のテストの失敗、実装編集の順で作業したことです。両方を求める課題でも、各判定を個別に保存すると失敗の原因を追えます。

```mermaid
flowchart LR
  prompt["バグ報告"]
  copy["新しいコピー"]
  outcome["結果チェック"]
  trajectory["軌跡チェック"]
  both["両方の成功"]
  score["指示の版・指標ごとの成功率"]
  prompt --> copy
  copy --> outcome
  copy --> trajectory
  outcome --> both
  trajectory --> both
  outcome --> score
  trajectory --> score
  both --> score
```

## 評価で残すデータ

### 概念モデル

テストケースには利用者の依頼と開始時点のコードを含めます。指示の版を一つ選び、一度実行したものが一試行です。グレーダーは試行を採点する仕組みで、ここではテストの終了結果や操作記録を読むコードが担います。

```mermaid
flowchart TB
  rule["規則"]
  variant["指示の版"]
  testcase["テストケース"]
  trial["試行"]
  grader["グレーダー"]
  check["チェック"]
  score["スコア"]
  rule --> variant
  testcase --> trial
  variant --> trial
  trial --> grader
  grader --> check
  check --> score
```

### 情報モデル

下図は自分で記録を設計する場合の例です。課題、指示の版、モデル、ハーネスをたどれるようにし、同じ評価回のうち、課題・指示の版・モデル・ハーネスの版・指標がすべて一致する試行ごとに成功数と試行数を残します。たとえば「軌跡 5/5」からは、修正後のテストの成否は読み取れません。

```mermaid
classDiagram
  class TestCase {
    prompt
    repoRevision
  }
  class InstructionVariant {
    kind
    agentsMd
  }
  class Trial {
    model
    harness
    transcriptPath
  }
  class Check {
    metric
    passed
  }
  class Score {
    metric
    successes
    runs
  }
  TestCase "1" --> "*" Trial : starts
  InstructionVariant "1" --> "*" Trial : configures
  Trial "1" --> "*" Check : produces
  Check "*" --> "1" Score : sameGroup
```

## 最初の評価テストの構築方法

1. 過去のバグ報告を一件選び、修正前のコミットを固定します。依頼には実際の症状を書きます。依頼文にも「先にテストを書いて」と書くと、指示ファイルを外した条件でも答えを教えてしまいます。
2. 三条件とも、個人の指示・スキル・メモリを含まない同じコンテナイメージから起動し、試行ごとに新しいセッションと作業コピーを用意します。Claude Code なら、各コピーの同じ位置に `@AGENTS.md` と書いた `CLAUDE.md` を置き、隣の `AGENTS.md` 内の対象規則だけを変える方法があります。「指示なし」でも空のファイルを残して読み込み経路を揃えます。[Claude Code の指示ファイルの仕様](https://code.claude.com/docs/en/memory#agents-md) 手元の個人設定や過去の会話を読み込むと、その中に同じ規則が含まれる可能性があります。
3. 修正が終わったら、テストを実行します。別のコピーで実装だけを修正前に戻し、追加したテストが報告どおりの不具合で落ちることも確認します。
4. 操作記録から、対象のテストを初めて編集した時点、対象の失敗を観測した時点、実装を初めて編集した時点を読み取ります。

次はホストから、試行用に起動済みのコンテナへ依頼を渡す例です。`trial_container` はその名前、`trial_log` はホスト上の試行固有の出力パスです。コンテナ内の作業ディレクトリは作業コピーとし、ログと採点コードの保管場所はマウントしません。

```bash
docker exec -i "$trial_container" claude -p --permission-mode acceptEdits --allowedTools "Bash(npm *)" \
  --output-format stream-json --verbose < bug-report.txt > "$trial_log"
```

この例では単一のエージェントが行った試行だけを採点し、子エージェントを使った試行は別に記録します。ログの `message.content[]` で、テスト呼び出し（`tool_use`）の `id` と結果（`tool_result`）の `tool_use_id` を照合します。結果に対象テスト名と期待したアサーション失敗が現れた行の番号を `observed_failure` に渡します。たとえばテストランナーが見つからず終了した場合は `None` です。[ストリーミング出力の仕様](https://code.claude.com/docs/en/agent-sdk/streaming-output)

以下の Python 例は、修正後のテストが通ったか、実装を戻すと不具合を再現できたか、三つの操作がそれぞれ何番目だったかを受け取って一試行を採点します。イベント番号は操作記録内の順番で、見つからない場合は `None` とします。

```python
def grade_trial(fixed_suite_passed, regression_reproduced,
                test_edit, observed_failure, source_edit):
    events = (test_edit, observed_failure, source_edit)
    trajectory = (all(event is not None for event in events)
                  and test_edit < observed_failure < source_edit)
    outcome = fixed_suite_passed and regression_reproduced
    return {"outcome": outcome, "trajectory": trajectory,
            "both": outcome and trajectory}
```

## 利用方法：一度に変える条件を決める

最初は一つの課題、一つのモデルで十分です。三つの指示をそれぞれ5回試すと計15試行になります。各条件で「結果」「軌跡」「両方」の成功数を数えます。実行前にどの列を判断に使うか決めておくと、あとから都合のよい列を選ばずに済みます。

同じ課題を複数の設定で回すには Promptfoo の作業コピー機能が使えます。ファイルやネットワークへのアクセスも制限したい場合はコンテナなどの実行環境を用意します。Claude Code のプラグインの有無を比べる用途には専用の評価機能もあります。比較対象が指示ファイルなら、そのファイルを実際に読み込む構成で実行します。[Promptfoo のガイド](https://www.promptfoo.dev/docs/guides/evaluate-coding-agents/)・[Claude Code のプラグイン評価](https://code.claude.com/docs/en/plugin-evals)

## 運用：変更前の記録と比べる

指示・モデル・ハーネスのいずれかを変えたら、同じ課題を再実行します。初回と今回の両方にモデル名、ハーネスの版、開始コミット、試行数を残してください。CI で実行するなら、指示変更時には関係する課題を、定期実行では評価対象全体を回すと、どの変更から成績が落ちたかを追いやすくなります。[Claude Academy の継続評価](https://academy.claude.com/courses/ai-native-sdlc-playbook/continuous-evals-in-ci)

## ベストプラクティス

作業順を採点するのは、順序そのものに意味がある課題に絞ります。予約の完了が目的なら、予約レコードを確認するだけで済む場合があります。一方、TDD のように手順が要件なら、最終状態だけでは足りません。[Anthropic のエージェント評価解説](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

満点が続く課題は、既存の能力が保たれているかを見る回帰テストとして残せます。次の改善点を探すには、現場で新しく起きた失敗を課題に加えます。

## 注意点

公開表は一件のバグに対する、各条件5回の観測です。GPT 6.2 の 5/5 を根拠にチーム全体の指示を削る前に、自分のモデル、ハーネス、代表的な別のバグでも試してください。また、表に掲載されたのは軌跡の成績です。追加テストが本当にバグを検出できたかは、この表からは分かりません。

## トラブルシューティング

| 症状 | 最初に確かめること |
|---|---|
| 手順は満点なのにバグが残る | 修正を戻したとき、追加したテストが意図した理由で落ちるか |
| 指示の有無で差が出ない | 利用者の依頼や個人設定にも同じ指示が入っていないか |
| 採点結果がエージェントの編集で変わる | 採点ファイルの書き込み権限。別のフォルダへ移すだけではシェルから編集できる場合があります |
| API エラーで実行が中断した | 採点前の実行エラーと、課題を実行し終えたうえでの不合格を区別して記録したか |

## まとめ

最初の一件には、修正前の状態を取り出せて、直ったかどうかをコードで判定できるバグが向いています。同じ依頼のまま指示だけを変え、結果と軌跡の成功数を並べてください。今回の各5試行では、指示を五語に短縮しても作業順の成功数は減りませんでした。採用前には別の代表的なバグでも比べます。また、修正を戻す検査で分かるのは、追加テストが修正前後を識別したことまでです。ほかの入力でも仕様を満たすかは、採点者があらかじめ用意したテストで確認します。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Daniel Moka 氏の実験を紹介した投稿](https://x.com/dmokafa/status/2131025185046200740)
- [Anthropic による課題・試行・採点方法の解説](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [Microsoft Learn の評価用プロンプト設計ガイド](https://learn.microsoft.com/en-us/plugins/evaluation-design-prompts)
- [Uber によるエージェントのスキル評価](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/)
