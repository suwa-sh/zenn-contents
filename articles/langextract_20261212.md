---
title: "LangExtractの仕組みと使い方：LLMが抽出した語句を原文で確かめる"
emoji: "🔎"
type: "tech"
topics: ["Python", "LLM", "Gemini", "NLP"]
published: false
---

議事録から人名を取り出すとき、名前の一覧に加えて「どこに書いてあったか」も残せると、同姓の人物やモデルの読み違いを人が確かめられます。Google が公開している Python ライブラリ LangExtract を使い、抽出結果から元の一文に戻るまでをたどります。

![記事の全体像](/images/langextract_20261212/overview.png)
*この記事の全体像。以下、順に解説します。*

## LangExtractとは

LangExtract は、何を取り出すかを指示と入出力例で示すと、言語モデルが選んだ語句を原文の文字位置に対応付けるライブラリです。たとえば「田中さんが大阪に出張した」の「大阪」を地名として抽出できた場合、文字区間は開始位置5、終了位置7です。Python で原文の `text[5:7]` を読むと「大阪」を取り出せます。

次の図は、診療記録から抽出した3件がすべて原文に完全一致した例です。

![診療記録中の薬剤名・疾患名・症状を原文の対応箇所と線で結んだ例](/images/langextract_20261212/extraction.png)

## 特徴

モデルに任せるのは語句の選択と分類です。位置を求めるのは Python 側で、モデルの出力と原文の語を照合します。原文上に置けなかった結果も返るため、「抽出された件数」と「本文で位置を確認できる件数」を別々に数えられます。長文は小さなまとまり（チャンク）に分けて処理します。

## 構造

### システムコンテキスト図

利用者の Python プロセスから、推論の実行先（プロバイダ）へ文書の一部と抽出例を送ります。Gemini や OpenAI のほか、ローカルでモデルを動かす Ollama も選べます。Cloud Storage が関わるのは Vertex AI のバッチ推論を使う場合です。

```mermaid
flowchart LR
  User["利用者"]
  LX["LangExtract"]
  Gemini["Gemini API<br/>AI Studio または Vertex"]
  OpenAI["OpenAI API"]
  Ollama["Ollama<br/>ローカル HTTP"]
  Plugin["コミュニティ<br/>provider"]
  GCS["Cloud Storage<br/>Vertex バッチ"]
  WebText["HTTP(S) URL の本文"]
  User --> LX
  LX --> Gemini
  LX --> OpenAI
  LX --> Ollama
  LX --> Plugin
  LX --> GCS
  LX -->|"fetch_urls=True のとき取得"| WebText
```

### コンテナ図

図の箱は Python パッケージ内の役割です。`lx.extract` がモデルを選び、Annotator がチャンクごとの作業を進めます。QAPromptGenerator は指示・例・対象文を組み立てます。Resolver は応答を解析し、WordAligner が原文に対応する箇所を探します。最後に呼び出し側が結果を保存または可視化します。

```mermaid
flowchart TB
  Extract["lx.extract"]
  Factory["factory.create_model<br/>router.resolve"]
  Annotator["Annotator"]
  Chunk["ChunkIterator"]
  Prompt["QAPromptGenerator"]
  Resolver["Resolver"]
  Aligner["WordAligner"]
  IO["io と visualize"]
  Extract --> Factory
  Extract --> Annotator
  Annotator --> Chunk
  Annotator --> Prompt
  Annotator --> Resolver
  Resolver --> Aligner
  Extract -->|"抽出結果を返す"| Caller["呼び出し側"]
  Caller --> IO
```

### コンポーネント図

1パスとは、対象文書のチャンクをひととおり処理することです。整列（抽出語句を原文に対応付ける処理）では、まず動的計画法で語の一致を探し、配置できなかった語句について連続して一致する語を探します。さらに残った候補には、語順を保った共通部分列によるあいまい一致を試します。複数パスでは先のパスの区間を優先し、後のパスから重ならない候補を足します。文字区間が付かなかった候補は重複判定の対象外なので、同じ語句がパスごとに残る場合があります。

```mermaid
flowchart TB
  subgraph pass ["1 パスの処理"]
    Split["SentenceIterator<br/>と ChunkIterator"]
    Build["チャンクごとの<br/>プロンプトを組み立てる"]
    Infer["BaseLanguageModel.infer"]
    Parse["FormatHandler<br/>と Resolver"]
  end
  subgraph align ["整列"]
    Exact["動的計画法で一致を探す"]
    Blocks["連続して一致する語を探す"]
    Fuzzy["未配置の語句を<br/>最長共通部分列で照合"]
  end
  subgraph merge ["複数パス"]
    First["先のパスを採用<br/>非重複は追加"]
  end
  Split --> Build
  Build --> Infer
  Infer --> Parse
  Parse --> Exact
  Exact --> Blocks
  Blocks -->|"まだ未配置"| Fuzzy
  Fuzzy --> First
```

## データ

### 概念モデル

入力には二種類のテキストがあります。`ExampleData` は期待する分類と語句を教える見本、`Document` は実際に処理する文書です。結果の `AnnotatedDocument` は原文と抽出結果を一緒に持つので、元ファイルを再取得せずに根拠を表示できます。

```mermaid
flowchart TB
  subgraph task ["抽出タスク"]
    Prompt["prompt_description"]
    Example["ExampleData"]
    Schema["モデル応答の形式<br/>output_schema"]
  end
  subgraph source ["入力文書"]
    Doc["Document"]
    Tokens["TokenizedText"]
  end
  subgraph outcome ["抽出結果"]
    Ann["AnnotatedDocument"]
    Ext["Extraction"]
    Span["CharInterval"]
    Status["AlignmentStatus"]
  end
  subgraph runtime ["モデル選択"]
    Config["ModelConfig"]
    Provider["LanguageModel"]
  end
  Example --> Ext
  Prompt --> Ann
  Schema --> Provider
  Doc --> Tokens
  Doc --> Ann
  Ann --> Ext
  Ext --> Span
  Ext --> Status
  Config --> Provider
  Provider --> Ann
```

### 情報モデル

結果1件を表す `Extraction` には分類名、モデルが返した語句、文字区間、照合の状態が入ります。`char_interval` の開始位置は区間に含み、終了位置は含みません。位置が付いていてもあいまい一致の場合があります。状態値の `match_exact` は小文字化したトークン列の完全一致を表します。大文字・小文字まで原文どおりの文字列が必要な用途では、区間から切り出した値とモデルが返した語句を比較します。

```mermaid
classDiagram
  class Document {
    text str
    document_id str
    additional_context str
  }
  class ExampleData {
    text str
    extractions list
  }
  class AnnotatedDocument {
    document_id str
    text str
    extractions list
  }
  class Extraction {
    extraction_class str
    extraction_text str
    char_interval CharInterval
    alignment_status AlignmentStatus
    extraction_index int
    group_index int
    description str
    attributes map
  }
  class CharInterval {
    start_pos int
    end_pos int
  }
  class TokenInterval {
    start_index int
    end_index int
  }
  class ModelConfig {
    model_id str
    provider str
    provider_kwargs map
  }
  ExampleData "1" --> "many" Extraction : 例に含む
  AnnotatedDocument "1" --> "many" Extraction : 結果に含む
  Extraction "1" --> "0..1" CharInterval : 原文中の文字区間を指す
  Extraction "1" --> "0..1" TokenInterval : 内部区間
```

## 構築方法

この記事の対象は LangExtract 1.7.2 です。Python 3.10 以上の仮想環境に導入します。以下の例は Gemini を利用するので、実行前に API キーを環境変数 `LANGEXTRACT_API_KEY` に設定してください。

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install "langextract==1.7.2"
```

## 利用方法

日本語は語の間に空白がないため、UnicodeTokenizer で文字のまとまりを分けて照合します。地名を抽出する例です。見本に「京都」を渡し、別の文章の「大阪」を抽出対象にします。`extraction_class` は利用者が決める分類名、`extraction_text` はその分類に属する原文の表記です。

```python
import langextract as lx
from langextract.core.tokenizer import UnicodeTokenizer

example = lx.data.ExampleData(
    text="佐藤さんは京都を訪れた。",
    extractions=[lx.data.Extraction(extraction_class="place", extraction_text="京都")],
)
text = "田中さんが大阪に出張した"
result = lx.extract(
    text_or_documents=text,
    prompt_description="本文にある地名を、原文どおりの表記で抽出してください。",
    examples=[example],
    tokenizer=UnicodeTokenizer(),
    model_id="gemini-3.5-flash",
)
for item in result.extractions or []:
    span = item.char_interval
    if span is None:
        print("位置を特定できず", item.extraction_text)
        continue
    print(item.extraction_class, item.extraction_text, text[span.start_pos:span.end_pos], span)
```

モデルが「大阪」を返す場合の応答例は `{"extractions":[{"place":"大阪"}]}` です。この段階では文字位置を含みません。1.7.2 の整列処理にこの語句を渡すと、開始位置5、終了位置7で完全一致し、`text[5:7]` は「大阪」になります。保存後の JSONL では次のフィールドを確認できます（抽出1件の抜粋）。

```json
{"extraction_class":"place","extraction_text":"大阪","char_interval":{"start_pos":5,"end_pos":7},"alignment_status":"match_exact"}
```

結果を人が確認するなら、文書ごとに JSONL（1行につき1件の JSON）で保存できます。通常の Python スクリプトで次の処理を続ければ、原文上の抽出箇所をブラウザで確認できます。

```python
from pathlib import Path

lx.io.save_annotated_documents([result], output_name="places.jsonl", output_dir=".")
Path("places.html").write_text(lx.visualize(result), encoding="utf-8")
```

## 運用

抽出漏れは、あらかじめ正解として記録した出現箇所を何件拾えたかで測ります。同じ文書を複数回処理する `extraction_passes` を増やすと、追加候補を拾える一方で推論量も増えます。オンライン推論で同時に扱える件数は、プロバイダによって変わります。

| 設定 | 何が変わるか |
|---|---|
| `max_char_buffer` | 1チャンクの文字数の目安。小さくすると文脈が短くなり、チャンク数が増えます |
| `batch_length` | 1回に推論側へ渡すチャンク数の上限 |
| `max_workers` | Gemini・OpenAI のオンライン推論で同時実行できる件数の上限。Ollama の組み込み実装は逐次処理です |
| `context_window_chars` | 同じ文書の直前のチャンク末尾から、次のプロンプトに引き継ぐ文字数 |

## ベストプラクティス

抽出例には、実際の本文からそのまま切り出した表記を使います。略称の展開や表記の正規化が必要なら、照合に使う原文の語句を残したうえで属性を持たせます。代表的な短い文書で、抽出漏れ、区間の有無、区間から切り出した本文を確認してから長文に広げると、指示とチャンク幅のどちらを見直すか判断できます。

## 注意点

`.env` ファイルを置いた場合は、呼び出し側で環境変数に読み込んでください。また、長文向けの公式例で指定している `max_workers=20` に対し、`batch_length` の既定値は10です。20件を同時に処理するには、対応プロバイダを使い、バッチ幅と実際のチャンク数も20件以上にする必要があります。

## トラブルシューティング

| 症状 | 確認する箇所 |
|---|---|
| 抽出件数に比べて HTML の強調表示が少ない | 可視化の対象は文字区間の両端がそろった結果です。保存したデータの `char_interval` を確認します |
| JSONL に複数文書を保存したのに1件しか表示されない | JSONL パスを渡したときに表示されるのは先頭文書です。対象の `AnnotatedDocument` を直接渡します |
| モデル応答の解析に失敗しても処理が続く | 欠落を検知してジョブを止めたい場合は `resolver_params={"suppress_parse_errors": False}` を指定します |

## まとめ

LangExtract は、人名や地名などの候補と、その根拠を同じ文書に保存したいときに使えます。最初の動作確認では、分類の正しさと文字区間の正しさを分けて見てください。「大阪」が地名に分類されたことと、原文の該当箇所を正しく指していることは、それぞれ確認できます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [langextract README](https://github.com/google/langextract/blob/main/README.md)
- [langextract/extraction.py](https://github.com/google/langextract/blob/main/langextract/extraction.py)
- [langextract/core/data.py](https://github.com/google/langextract/blob/main/langextract/core/data.py)
- [langextract/visualization.py](https://github.com/google/langextract/blob/main/langextract/visualization.py)
- [Romeo and Juliet full text example](https://github.com/google/langextract/blob/main/docs/examples/longer_text_example.md)
- [Release v1.7.2](https://github.com/google/langextract/releases/tag/v1.7.2)
- [公式の日本語抽出例](https://github.com/google/langextract/blob/v1.7.2/docs/examples/japanese_extraction.md)
