---
title: "OpenSSL 3.5で始める耐量子暗号とCrypto Agilityの移行実践"
emoji: "🔐"
type: "tech"
topics: ["PQC", "OpenSSL", "TLS", "Security", "Cryptography"]
published: true
published_at: 2026-12-10
---

量子計算機の実用化に備えて、公開鍵暗号を置き換える準備が規格の上でも具体的になってきました。この記事では、耐量子暗号（PQC）と Crypto Agility の 2 つを、NIST の規格、IETF の TLS 規格、OpenSSL 3.5 の実装の 3 方向から整理します。PQC は量子計算機に弱い公開鍵暗号の置き換え先で、Crypto Agility は次の置き換えでも止まらずに暗号を交換できる能力です。置き換え先のアルゴリズム、バイト長、期限、OpenSSL のコマンド、運用と台帳の作り方までを一続きで確認できます。ここでいう台帳は、暗号資産（鍵、証明書、プロトコル設定、ファームウェア署名など、暗号を使う部品。仮想通貨のことではありません）を一覧にした棚卸し表です。

情報は 2026年12月5日時点のものです。コマンド例は OpenSSL 3.5 のマニュアルにある形に合わせています。

![記事の全体像](/images/pqc-crypto-agility_20261205/overview.png)
*この記事の全体像。以下、順に解説します。*

## 耐量子暗号とCrypto Agilityとは

耐量子暗号（Post-Quantum Cryptography、PQC）は、大規模な量子計算機が実用化したあとも安全性の根拠が残る公開鍵暗号です。NIST は 2024年8月13日に 3 本の FIPS（米国連邦情報処理標準）を公開しました。

| 用途 | 規格 | アルゴリズム |
|---|---|---|
| 鍵確立 | FIPS 203 | ML-KEM |
| 署名 | FIPS 204 | ML-DSA |
| 署名（ハッシュベース） | FIPS 205 | SLH-DSA |

ML-KEM は KEM（Key Encapsulation Mechanism、鍵カプセル化方式）です。KEM では、送信者が相手の公開鍵を使って共有秘密と暗号文を生成し、暗号文だけを送ります。受信者は自分の秘密鍵とその暗号文から同じ共有秘密を得ます。

Crypto Agility（暗号の敏捷性）は、プロトコル、アプリケーション、ソフトウェア、ハードウェア、ファームウェア、基盤の暗号アルゴリズムを、安全性と継続運用を保ったまま交換・適応する能力です。この定義は NIST Cybersecurity White Paper（CSWP）39 が置いています。初版は 2025年12月19日、更新版 CSWP 39upd1 は 2026年6月29日の公開です。

2 つの役割は違います。

- PQC は「今の置き換え先のアルゴリズム」です。
- Crypto Agility は「次の置き換えでも止まらない仕組み」です。

移行の対象アルゴリズムと期限は、NIST IR 8547（2026年10月27日、Final）が NIST 規格の側から定めています。

## 特徴

- 鍵確立で NIST が承認した耐量子の公開鍵方式は、IR 8547 の時点で ML-KEM だけです。HQC は標準化対象に選ばれていますが、FIPS は作成中です。
- ML-KEM の既定パラメータセットは ML-KEM-768 です。IR 8547 は、十分な安全余裕と妥当な性能の組み合わせとしてこれを推奨しています。パラメータセットは、鍵や暗号文の長さと強度を決める設定値の組です。
- 署名の一般用途は格子ベースの ML-DSA です。安全性をハッシュ関数だけに置きたい用途は SLH-DSA です。状態を持つハッシュ署名（署名のたびに使用済みの状態を管理する必要があるハッシュ署名）の LMS/HSS と XMSS/XMSSMT は、引き続き SP 800-208 で規定されます。
- TLS 1.3 の実用的な入口はハイブリッド鍵合意です。ハイブリッドは、ML-KEM と従来の楕円曲線 DH（ECDHE）を同時に使い、両方の共有秘密を連結する方式です。RFC 10024（2026年8月、Standards Track）が X25519MLKEM768、SecP256r1MLKEM768、SecP384r1MLKEM1024 の 3 グループを定義しています。
- IETF が一般利用向けに Recommended: Y としたのは X25519MLKEM768 だけです。残る 2 つは同じ RFC で Recommended: N です。
- 量子計算機に弱い公開鍵方式（RSA、ECDSA、EdDSA、有限体および楕円曲線の DH/MQV）のうち、現在 NIST が承認している強度（RSA・ECDSA・DH/MQV は古典強度 112 ビット以上、EdDSA は 128 ビット以上）のものは、NIST 規格の下で 2030年より後に deprecated、2035年より後に disallowed になります。NIST の移行用語では、deprecated はリスクを受け入れたうえで使用できる段階、disallowed は使用できない段階です。IR 8547 は、新たに保護をかける使用と、既に保護された情報を処理する legacy use を区別しています。台帳では鍵長と用途を確認してから期限を割り当てます。
- 上の期限は NIST 規格の区分です。米国連邦の調達と運用には、さらに次の期限が課されます。連邦の高価値資産、高影響システム、および OMB Memorandum M-26-15 が同じ優先度を課す高感度システムは、より早い期限を持ちます。鍵確立は 2030年12月31日、デジタル署名は 2031年12月31日です。根拠は Executive Order 14412 と M-26-15 で、IR 8547 が引用しています。
- 対称暗号は別枠です。古典強度（従来の計算機に対する強度）128 ビット以上の NIST 承認対称プリミティブは、PQC 評価の Category 1 以上とみなされます。Category（セキュリティカテゴリ）は、NIST が PQC の強度を 1〜5 の段階で表す区分です。112 ビット水準の対称暗号は 2030年に disallowed です。
- ハイブリッドは、どちらか片方の方式が破られずに残っていれば、導出鍵の安全性も残すための暫定手段です。IR 8547 は、複雑さが増えることと、最終的には純粋な耐量子方式へ進む二段目の移行が要ることを併記しています。
- 実装で扱う単位はアルゴリズム名ではありません。パラメータセット、鍵形式、プロトコル上の連結順、台帳上の資産種別です。
- 名前には系譜があります。要点は、ドラフト時代の Kyber 実装は最終版の ML-KEM と互換が無いため置き換えが必要なことです。FIPS 203 は、ML-KEM を選定アルゴリズム CRYSTALS-KYBER から導いた規格だと書いています。付録 C は、第三ラウンド提出と ML-KEM では KeyGen、Encaps、Decaps の入出力が異なると書いています。RFC 10024 第7節は、登録する識別子を FIPS 203 の最終版に使い、実験用コードポイント 25497 と 25498 を obsolete にしています。
- ML-DSA は CRYSTALS-Dilithium に、SLH-DSA は SPHINCS+ に基づきます。Falcon は FN-DSA として FIPS 206 の作成対象で、2026年12月時点で最終 FIPS は確認できていません。
- Crypto Agility の文書上の範囲は二段です。RFC 7696（2015年11月、BCP 201）は、IETF プロトコルがアルゴリズム識別子を持ち、必須実装アルゴリズムを時間とともに移し、交渉を完全性保護してダウングレードを避けるための指針です。CSWP 39 は、対象を組織の置き換え能力へ広げ、ソフトウェアに加えてハードウェア、ファームウェア、基盤を含めています。

置き換え先の位置づけを用途別にまとめます。

| 用途 | 今の NIST 承認の置き換え先 | まだ FIPS になっていない候補 | 向く場面 |
|---|---|---|---|
| 鍵確立 | ML-KEM（FIPS 203） | HQC（選定済み、FIPS 作成中） | セッション鍵、KEM-DEM |
| 汎用署名 | ML-DSA（FIPS 204） | FN-DSA（FIPS 206 は未公開） | 証明書、認証 |
| ステートレスなハッシュベース署名 | SLH-DSA（FIPS 205） | なし | 署名者の状態管理を避けたい署名 |
| 状態を持つハッシュベース署名 | LMS/HSS、XMSS/XMSSMT（SP 800-208） | なし | ファームウェア署名など。一回署名鍵の再使用を防げる署名基盤が前提 |

NIST は追加署名ラウンドで、格子や多変数多項式など異なる安全性仮定を持つ署名方式も評価しています。

アルゴリズム以外の実装対象は、根拠文書の種類が違うため別にまとめます。

| 実装対象 | 根拠文書 | 運用で決めること | 向く場面 |
|---|---|---|---|
| 通信の移行期 | RFC 10024 の PQ/T ハイブリッド（耐量子方式と従来方式の組み合わせ） | 許可するグループ列。単独 ML-KEM グループは別ドラフト | TLS 1.3 |
| 長期の交換可能性 | CSWP 39 の Crypto Agility | 台帳の項目と交換手順 | アルゴリズムを固定したくない基盤 |

## 構造

耐量子暗号と Crypto Agility は単一の製品ではありません。ここでは、規格、プロトコル、ライブラリ、台帳の 4 層として構造を読みます。

### システムコンテキスト図

```mermaid
graph LR
  actor["利用者と<br/>運用者"]
  core["耐量子暗号と<br/>Crypto Agility"]
  nist["NIST 規格<br/>FIPS と IR"]
  ietf["IETF<br/>TLS ハイブリッド"]
  lib["暗号ライブラリ<br/>OpenSSL 3.5"]
  ledger["暗号資産の台帳"]
  actor --> core
  core --> nist
  core --> ietf
  core --> lib
  core --> ledger
```

| 要素名 | 説明 |
|---|---|
| 利用者と運用者 | 鍵、証明書、プロトコル設定、台帳を更新する主体 |
| 耐量子暗号と Crypto Agility | アルゴリズムの選択と、交換できる状態を同時に維持する対象 |
| NIST 規格 | 承認パラメータセットと、deprecated / disallowed の期限 |
| IETF | TLS 1.3 におけるハイブリッドの連結順とコードポイント |
| 暗号ライブラリ | FIPS 203/204/205 の演算と、TLS グループ名の実装 |
| 暗号資産の台帳 | どの資産がどのパラメータセットに依存するかを記録する側 |

### コンテナ図

```mermaid
graph TB
  policy["移行方針<br/>IR 8547"]
  kem["鍵確立<br/>ML-KEM"]
  sig["署名<br/>ML-DSA と SLH-DSA"]
  hybrid["ハイブリッド<br/>RFC 10024"]
  agility["敏捷性の機構<br/>設定と台帳"]
  policy --> kem
  policy --> sig
  kem --> hybrid
  sig --> agility
  kem --> agility
  hybrid --> agility
```

| 要素名 | 説明 |
|---|---|
| 移行方針 | 2030年と 2035年、および高影響システム向けのより早い期限 |
| 鍵確立 | 公開チャネルで 32 バイトの共有秘密を確立する KEM |
| 署名 | 格子ベースの ML-DSA と、ハッシュベースの SLH-DSA |
| ハイブリッド | ML-KEM と ECDHE を同時に使い、共有秘密を連結する |
| 敏捷性の機構 | グループ名、鍵形式、台帳を差し替え可能にする設定面 |

### コンポーネント図

```mermaid
graph TB
  mlkem768["ML-KEM-768<br/>既定パラメータ"]
  mldsa65["ML-DSA-65<br/>カテゴリ 3"]
  slh["SLH-DSA<br/>12 パラメータ系"]
  x25519h["X25519MLKEM768<br/>Recommended Y"]
  p256h["SecP256r1MLKEM768<br/>Recommended N"]
  p384h["SecP384r1MLKEM1024<br/>Recommended N"]
  mlkem1024["ML-KEM-1024<br/>カテゴリ 5"]
  seed64["ML-KEM シード<br/>64バイト"]
  seed32["ML-DSA シード<br/>32バイト"]
  groups["TLS Groups 列<br/>OpenSSL 3.5"]
  mlkem768 --> x25519h
  mlkem768 --> p256h
  mlkem1024 --> p384h
  seed64 --> mlkem768
  seed64 --> mlkem1024
  seed32 --> mldsa65
  x25519h --> groups
  p256h --> groups
  p384h --> groups
```

| 要素名 | 説明 |
|---|---|
| ML-KEM-768 | IR 8547 が既定に推奨する鍵確立パラメータセット。X25519MLKEM768 と SecP256r1MLKEM768 の ML-KEM 側 |
| ML-KEM-1024 | カテゴリ 5。SecP384r1MLKEM1024 だけがこのパラメータセットを使う |
| ML-DSA-65 | 古典強度 192 ビット、セキュリティカテゴリ 3 の署名 |
| SLH-DSA | SHA2 と SHAKE、128/192/256、small と fast の組み合わせで 12 パラメータセット |
| X25519MLKEM768 | コードポイント 4588。クライアント共有は 1216 バイト |
| SecP256r1MLKEM768 | コードポイント 4587。FIPS 曲線と ML-KEM-768 の組み合わせ |
| SecP384r1MLKEM1024 | コードポイント 4589。共有秘密は 80 バイト |
| ML-KEM シード | PKCS#8 の seed は d と z を連結した 64 バイト。ML-KEM-768 と ML-KEM-1024 の両方に使う |
| ML-DSA シード | JOSE（JWT などの JSON 署名形式）と COSE（その CBOR 版）の秘密鍵は 32 バイトのシード。JWK では `priv` に base64url 文字列（43 文字）、COSE_Key ではラベル `-2` にバイト列で入る。ML-KEM の 64 バイトシードとは別物 |
| TLS Groups 列 | OpenSSL 3.5 のグループ名の並び。DEFAULT は X25519MLKEM768 を key share 候補に含む |

TLS のグループは、鍵交換に使う方式の組み合わせに付けた名前です。コードポイントは、TLS でグループを識別する番号です。シードは秘密鍵を再生成できる短い値で、展開鍵はシードから計算した完全な秘密鍵です。

## データ

### 概念モデル

```mermaid
graph TB
  subgraph suite["承認スイート"]
    param["パラメータセット"]
    kemop["KEM 演算"]
    sigop["署名演算"]
  end
  subgraph wire["プロトコル上の値"]
    share["鍵共有"]
    secret["共有秘密"]
    signature["署名値"]
  end
  subgraph ops["運用データ"]
    asset["暗号資産"]
    deadline["移行期限"]
    format["鍵形式"]
  end
  param --> kemop
  param --> sigop
  kemop --> share
  kemop --> secret
  sigop --> signature
  asset --> param
  asset --> deadline
  asset --> format
```

| 要素名 | 説明 |
|---|---|
| パラメータセット | ML-KEM-512/768/1024、ML-DSA-44/65/87、SLH-DSA の各バリアント |
| KEM 演算 | KeyGen、Encaps、Decaps。出力は暗号文と 32 バイトの共有秘密 |
| 署名演算 | メッセージ本体への署名。OpenSSL 3.5 の ML-DSA は事前ハッシュしない |
| 鍵共有 | TLS 1.3 の key_exchange。ハイブリッドは固定長の連結 |
| 共有秘密 | ハイブリッドでは成分の連結。順序はグループごとに異なる |
| 署名値 | ML-DSA はパラメータセットごとに固定長 |
| 暗号資産 | 鍵、証明書、プロトコル設定、ファームウェア署名の記録単位 |
| 移行期限 | deprecated、disallowed、高影響システム向けの日付 |
| 鍵形式 | seed-only、priv-only、seed と展開鍵の両方 |

### 情報モデル

```mermaid
classDiagram
  class ParameterSet {
    string name
    string family
    int securityCategory
    int classicalStrengthBits
    string standard
  }
  class KemParameterSet {
    string kemName
  }
  class SignatureParameterSet {
    string signatureName
  }
  class MLKEM768 {
    string parameterName
  }
  class MLKEM1024 {
    string parameterName
  }
  class KemMaterial {
    string parameterSet
    int encapsulationKeyBytes
    int decapsulationKeyBytes
    int ciphertextBytes
    int sharedSecretBytes
    int seedBytes
  }
  class SignatureMaterial {
    string parameterSet
    int expandedPrivateKeyBytes
    int seedBytes
    int publicKeyBytes
    int signatureBytes
  }
  class HybridGroup {
    string name
    int codePoint
    string recommended
    int clientShareBytes
    int serverShareBytes
    int sharedSecretBytes
    string concatenationOrder
  }
  class X25519MLKEM768
  class SecP256r1MLKEM768
  class SecP384r1MLKEM1024
  class CryptoAsset {
    string assetId
    string assetType
    string parameterSet
    string protocol
    string keyFormat
    string migrationState
  }
  class TransitionRule {
    string algorithmFamily
    string statusAfter2030
    string statusAfter2035
    string highImpactDate
  }
  ParameterSet <|-- KemParameterSet
  ParameterSet <|-- SignatureParameterSet
  KemParameterSet <|-- MLKEM768
  KemParameterSet <|-- MLKEM1024
  KemParameterSet "1" --> "1" KemMaterial
  SignatureParameterSet "1" --> "1" SignatureMaterial
  HybridGroup <|-- X25519MLKEM768
  HybridGroup <|-- SecP256r1MLKEM768
  HybridGroup <|-- SecP384r1MLKEM1024
  MLKEM768 "1" --> "1" X25519MLKEM768
  MLKEM768 "1" --> "1" SecP256r1MLKEM768
  MLKEM1024 "1" --> "1" SecP384r1MLKEM1024
  CryptoAsset "many" --> "1" ParameterSet
  CryptoAsset "many" --> "1" TransitionRule
```

| 要素名 | 説明 |
|---|---|
| ParameterSet | 共通属性の親。KEM 用と署名用で別の子を持つ |
| KemParameterSet | ML-KEM のパラメータセット。KemMaterial だけを持つ |
| SignatureParameterSet | ML-DSA と SLH-DSA のパラメータセット。SignatureMaterial だけを持つ |
| MLKEM768 | X25519MLKEM768 と SecP256r1MLKEM768 の 2 グループへ接続する |
| MLKEM1024 | SecP384r1MLKEM1024 だけへ接続する |
| KemMaterial | FIPS 203 Table 3 のバイト長。共有秘密は 32 バイト、PKCS#8 シードは 64 バイト。ML-KEM-512 は RFC 10024 のハイブリッドが無いため図では省略 |
| SignatureMaterial | RFC 9964 が FIPS 204 Table 2 を再掲したバイト長。JOSE のシードは 32 バイト |
| HybridGroup | RFC 10024 の 3 グループ。Recommended は Y または N |
| CryptoAsset | 台帳の 1 行。アルゴリズム名だけでは移行状態を表現しない |
| TransitionRule | 2030年より後 deprecated、2035年より後 disallowed。高影響システムは別の日付 |

ML-KEM のバイト長です。公開鍵、展開されたデカプセル化鍵、暗号文、共有秘密は FIPS 203 Table 3、カテゴリと古典強度は IR 8547 Table 5 によります。公開鍵長 800、1184、1568 は RFC 9935 のカプセル化鍵長とも一致します。

| パラメータセット | カテゴリ | 古典強度 | 公開鍵 | 展開秘密鍵 | 暗号文 | 共有秘密 |
|---|---|---|---|---|---|---|
| ML-KEM-512 | 1 | 128 ビット | 800 | 1632 | 768 | 32 |
| ML-KEM-768 | 3 | 192 ビット | 1184 | 2400 | 1088 | 32 |
| ML-KEM-1024 | 5 | 256 ビット | 1568 | 3168 | 1568 | 32 |

ML-DSA のバイト長です。出典は RFC 9964 Table 1（FIPS 204 Table 2 の再掲）です。表の展開秘密鍵は展開後の鍵で、JOSE/COSE の秘密鍵は復号後 32 バイトのシードです（JWK の `priv` は base64url 文字列、COSE_Key はラベル `-2` のバイト列）。

| パラメータセット | カテゴリ | 古典強度 | 展開秘密鍵 | 公開鍵 | 署名 |
|---|---|---|---|---|---|
| ML-DSA-44 | 2 | 128 ビット | 2560 | 1312 | 2420 |
| ML-DSA-65 | 3 | 192 ビット | 4032 | 1952 | 3309 |
| ML-DSA-87 | 5 | 256 ビット | 4896 | 2592 | 4627 |

ハイブリッドのバイト長です。出典は RFC 10024 です。

| グループ | 値 | Recommended | クライアント共有 | サーバ共有 | 共有秘密 | 連結の先頭 |
|---|---|---|---|---|---|---|
| X25519MLKEM768 | 4588 | Y | 1216 | 1120 | 64 | ML-KEM |
| SecP256r1MLKEM768 | 4587 | N | 1249 | 1153 | 64 | ECDHE |
| SecP384r1MLKEM1024 | 4589 | N | 1665 | 1665 | 80 | ECDHE |

X25519MLKEM768 の内訳は次のとおりです。

- クライアント共有: ML-KEM-768 のカプセル化鍵 1184 バイト + X25519 の 32 バイト
- サーバ共有: ML-KEM-768 の暗号文 1088 バイト + X25519 の 32 バイト
- 共有秘密: ML-KEM の 32 バイトのあとに X25519 の 32 バイト

SecP384r1MLKEM1024 の共有秘密は、ECDHE の x 座標 48 バイトのあとに ML-KEM の 32 バイトです。

## 構築方法

ここからのコマンドは OpenSSL 3.5 のマニュアルにある形です。OpenSSL 4 系で追加されたグループは使いません。

### 前提バージョン

- ライブラリは OpenSSL 3.5 以上にします。ML-KEM、ML-DSA、SLH-DSA と 3 種類のハイブリッドグループは 3.5 で追加されました。
- 鍵確立のアルゴリズム名は `ML-KEM-512`、`ML-KEM-768`、`ML-KEM-1024` です。
- 署名のアルゴリズム名は `ML-DSA-44`、`ML-DSA-65`、`ML-DSA-87` と、FIPS 205 の SLH-DSA 12 パラメータセットです。`pkeyutl` のマニュアルの例は `SLH-DSA-SHA2-128s` です。
- TLS のグループ名は、3.5 以降は大文字小文字を区別しません。

```bash
openssl version
openssl list -kem-algorithms
openssl list -signature-algorithms
openssl list -tls-groups -tls1_3
```

### 導入後の確認

- `openssl list -kem-algorithms` に ML-KEM の 3 セットが出ることを確認します。
- `openssl list -tls-groups -tls1_3` に `X25519MLKEM768`、`SecP256r1MLKEM768`、`SecP384r1MLKEM1024` と、単独の `MLKEM512`、`MLKEM768`、`MLKEM1024` が出ることを確認します。
- 単独 ML-KEM グループは、OpenSSL が実装していても、RFC 10024 が一般利用に推奨したグループではありません。既定の交渉相手はハイブリッドにします。
- DEFAULT のグループ列は、予測 key share の一つとして X25519MLKEM768 を選びます。出典は OpenSSL 3.5 の `SSL_CTX_set1_curves` です。key share は、TLS 1.3 の ClientHello に先回りで載せる鍵交換の値です。

```bash
openssl list -public-key-algorithms
openssl list -all-tls-groups -tls1_3
```

### プロバイダ設定

- ML-KEM と ML-DSA は、default プロバイダと FIPS プロバイダの両方に実装があります。プロバイダは、OpenSSL 3 系でアルゴリズム実装を差し込む単位です。
- 秘密鍵の入出力形式は、プロバイダパラメータで絞ります。キー名は `ml-kem.input_formats` と `ml-kem.output_formats` です。
- 指定できる形式名は `seed-priv`、`seed-only`、`priv-only`、`oqskeypair`、`bare-seed`、`bare-priv` です。
- 既定の出力順は、シードが分かるときは `seed-priv`、分からないときは `priv-only` です。

3 つの設定の役割は次のとおりです。

| 設定 | 制御する内容 |
|---|---|
| `retain_seed` | 鍵を生成・読み込みしたあとにシードを保持し続けるか |
| `prefer_seed` | シードと展開鍵が両方あるとき、シードから鍵を再生成するか |
| `output_formats` | 書き出すときの形式の優先順 |

次の断片は、シードがあるときにシードだけを優先して書き出す例です。`output_formats` は形式の優先順だけを決め、シードを捨てるかどうかは決めません。シードを捨てる変換は、後述の `ml-kem.retain_seed=no` で行います。既定のまま使うときは `output_formats` を書きません。

```text
openssl_conf = openssl_init

[openssl_init]
providers = providers_sect

[ml_kem_sect]
prefer_seed = yes
retain_seed = yes
input_formats = seed-priv, seed-only, priv-only
output_formats = seed-only, priv-only

[providers_sect]
default = default_sect

[default_sect]
ml-kem = ml_kem_sect
```

### 鍵形式の初期方針

- 新規の ML-KEM 鍵は、まずシードを保持する既定のまま生成します。
- 展開鍵だけを配りたいときは、生成時に `ml-kem.retain_seed=no` を渡します。
- 展開鍵だけをインポートしたときは、pairwise consistency test（公開鍵と秘密鍵が対応するかの自己検査）が既定で走ります。無効化は `ml-kem.import_pct_type=none` ですが、試験以外では既定のままにします。
- ハイブリッドの ECDHE と ML-KEM を TLS の外で `pkeyutl` に渡す標準の公開鍵形式は、OpenSSL 3.5 にはありません。ハイブリッドは TLS のグループとして使います。

```bash
openssl genpkey -algorithm ML-KEM-768 -out mlkem768.pem
openssl genpkey -provparam ml-kem.retain_seed=no \
  -algorithm ML-KEM-768 -out mlkem768-dk-only.pem
```

## 利用方法

### ML-KEM の鍵生成とカプセル化

- カプセル化は相手の公開鍵に対して行い、暗号文と共有秘密の 2 ファイルを同時に出します。
- 共有秘密の出力先 `-secret` は必須です。暗号文は `-out` でファイルに書き出します。
- 試験用のカプセル化乱数は `-pkeyopt hexikme:` で指定できます。既知の値を本番に残すと共有秘密が予測できるため、マニュアルは試験専用と書いています。
- 公開鍵のバイト列は FIPS 203 の `ek`、秘密鍵の展開形は `dk` です。

```bash
openssl genpkey -algorithm ML-KEM-768 -out mlkem768.pem
openssl pkey -in mlkem768.pem -pubout -out mlkem768_pub.pem
openssl pkeyutl -encap -inkey mlkem768_pub.pem -pubin \
  -out ciphertext -secret shared_secret.bin
```

### ML-KEM のデカプセル化

- デカプセル化は、自分の秘密鍵と相手が作った暗号文から、同じ共有秘密を復元します。
- 入力の暗号文は `-in`、共有秘密の出力は `-secret` です。
- 長さがパラメータセットと違う暗号文は失敗します。
- 長さが同じ不正な暗号文は、エラーにならず、代わりの 32 バイト値を返します。デカプセル化は内部で暗号文を作り直して照合し、一致しなければ、秘密鍵内の値 `z` と受信した暗号文から決定的に導いた値を返します。FIPS 203 Algorithm 18 の暗黙拒否です。拒否したかどうかのフラグは出ないため、成功終了や出力値だけでは相手と共有秘密が一致したか判定できません。

```bash
openssl pkeyutl -decap -inkey mlkem768.pem \
  -in ciphertext -secret decapsulated_secret.bin
```

### ML-DSA の署名と検証

- OpenSSL 3.5 の `pkeyutl -sign` は、ML-DSA の入力を事前ハッシュしません。ファイル全体がメッセージです。
- `-digest` は ML-DSA と SLH-DSA には使えません。3.5 以降、この鍵種では `-rawin` も不要です。
- 任意の文脈文字列（context string）は `-pkeyopt context-string:` で渡します。文脈文字列は、署名の用途を区別するために署名と検証の両方へ入れる短いバイト列です。検証側も同じ文字列を渡します。
- JOSE と COSE のアルゴリズム登録（RFC 9964）では、`ctx` は空文字列です。この登録に載せる署名には、例示用の context-string を付けません。
- 決定的署名 `deterministic:1` と `hextest-entropy` は試験用です。マニュアルは、本番の乱数の代わりに使わない前提で記載しています。

```bash
openssl genpkey -algorithm ML-DSA-65 -out mldsa65.pem
openssl pkeyutl -sign -in file.txt -inkey mldsa65.pem -out sig \
  -pkeyopt context-string:example
openssl pkeyutl -verify -in file.txt -inkey mldsa65.pem -sigfile sig \
  -pkeyopt context-string:example
```

### SLH-DSA の署名

- 小さな署名が要る汎用用途の第一候補は ML-DSA です。SLH-DSA は、安全性をハッシュ関数に帰着させることを優先するときの選択肢です。
- OpenSSL 3.5 の `pkeyutl` が例示するパラメータセット名には `SLH-DSA-SHA2-128s` があります。
- SLH-DSA も事前ハッシュなしのワンショット署名です。大きな入力はメモリに載る前提で扱います。

```bash
openssl genpkey -algorithm SLH-DSA-SHA2-128s -out slh-dsa.pem
openssl pkeyutl -sign -in file.txt -inkey slh-dsa.pem -out sig
openssl pkeyutl -verify -in file.txt -inkey slh-dsa.pem -sigfile sig
```

### TLS 1.3 のグループ指定

- グループ列の文法は `SSL_CTX_set1_curves` のリストです。コロン区切りが同一タプル、スラッシュがタプル境界です。サーバは同じタプル内のグループを同じ優先度として扱い、既定ではクライアントの選好と送信済みの key share に従って選びます。左端のグループが選ばれる保証はありません。
- 名前の前の `*` は、そのグループの key share を ClientHello に載せる指定です。`*` が一つも無いときは、左端の有効グループだけを送ります。
- `DEFAULT` は組み込みの既定列です。先頭にグループを足すと、既定列の先頭タプルへ追加されます。
- 一般向けの第一候補は `X25519MLKEM768` です。従来の X25519 を後ろに残すと、相手がハイブリッド未対応でも交渉が続きます。

次の断片は、OpenSSL の設定ファイル（openssl.cnf）の system_default セクションに `Groups` を書く例です。OpenSSL の既定設定を読むアプリケーションに効きます。アプリケーションが独自にグループを指定している場合は、そちらの設定が使われます。

```text
openssl_conf = openssl_init

[openssl_init]
ssl_conf = ssl_sect

[ssl_sect]
system_default = system_default_sect

[system_default_sect]
Groups = *X25519MLKEM768:*X25519:P-256
```

FIPS 140 は暗号モジュールの認証制度で、アルゴリズム規格の FIPS 203〜205 とは別物です。承認方式は、FIPS 140 の認証で認められたアルゴリズムです。FIPS 140 認証済みモジュールが求められる環境で古典側も承認方式にしたいときは、X25519 ではなく NIST 曲線側のグループを使います。RFC 10024 は、SecP256r1MLKEM768 と SecP384r1MLKEM1024 では ECDHE の共有秘密を先頭に置くことで、先頭成分を承認方式にできると説明しています。X25519MLKEM768 では先頭が ML-KEM なので、FIPS 140 の認証対象は ML-KEM 実装側です。その要件が無い環境では X25519MLKEM768 を使います。

## 運用

### 交渉グループの確認

- サーバとクライアントの両方が、意図したグループを列の左に置いているかを定期的に確認します。
- 観測の単位は「ハンドシェイクが成功したこと」ではなく、交渉されたグループ名です。
- ハイブリッド導入の初期は、単独の `MLKEM768` が選ばれていないかを確認します。
- 実験用コードポイント `X25519Kyber768Draft00`（25497）と `SecP256r1Kyber768Draft00`（25498）は、RFC 10024 が obsolete にしています。Recommended は D（Discouraged、使うべきでない）です。

次の `s_client` は、指定した候補でサーバと接続できるかを試す例です。試験用クライアントが提示するグループを限定するため、本番クライアントが実際に交渉したグループは分かりません。運用での確認には、本番の TLS 終端で `SSL_get_negotiated_group()` 相当の値を記録し、台帳の許可グループと照合します。

```bash
openssl list -tls-groups -tls1_3
openssl s_client -connect example.invalid:443 -tls1_3 \
  -groups X25519MLKEM768:X25519
```

### シード保持の切替

- 既存の PKCS#8 がシードと展開鍵の両方を持つとき、OpenSSL は既定でシードから鍵を再生成し、同居する展開鍵は無視します。
- 展開鍵を正にして読み込むときは、`ml-kem.prefer_seed=no` を使います。
- 出力からシードを外すのは `ml-kem.retain_seed=no` です。シードを残したくない保管庫へ移すときは、これで変換します。`prefer_seed=no` で読む場合も、展開鍵だけを書き出すなら両方を指定します。
- シードと展開鍵の両方を含む鍵を受け入れるときは、シードから再生成した展開鍵と、受け取った展開鍵を全バイトで照合し、不一致なら拒否します（RFC 9935 第8節）。公開鍵の比較だけでは、暗黙拒否に使う値 `z` だけが違う鍵を検出できません。
- 変換の前後で公開鍵のバイト列が同一であることは、`openssl pkey -pubout` の出力比較で確認します。これは、変換後も同じ公開鍵を配布できることの確認です。

次の例は、同じ `seed-priv.pem` をシード優先と展開鍵優先で別々に読み、どちらも展開鍵だけの形式で書き出して比較します。一致した場合だけ保管先へ移します。

```bash
openssl pkey -provparam ml-kem.retain_seed=no \
  -in seed-priv.pem -out from-seed.pem
openssl pkey -provparam ml-kem.prefer_seed=no \
  -provparam ml-kem.retain_seed=no \
  -in seed-priv.pem -out from-priv.pem
cmp from-seed.pem from-priv.pem && cp from-priv.pem priv-only.pem
```

### 在庫コマンドの定期実行

- 下のスクリプトは、このホストの OpenSSL がハイブリッドに対応しているかを定期的に記録する例です。台帳の「ライブラリ」側の棚卸しに使います。
- IR 8547 は、移行の開始点として、暗号の棚卸し、移行計画、PQC 対応製品の早期導入を挙げています。
- 台帳の 1 行には、資産種別、パラメータセット、プロトコル、鍵形式、移行状態を持たせます。
- `openssl list -tls-groups` の取得の成否と、グループ名の有無を分けて記録します。`-kem-algorithms` の出力にも `X25519MLKEM768` が出ることがあるため、TLS グループの一覧だけを対象に完全一致で探します。
- 112 ビット水準の対象となる対称方式は、2030年に disallowed です。公開鍵方式とは別の期限として台帳に記録し、台帳の列を公開鍵だけにしないでください。

```bash
set -u
out="${INVENTORY_OUT:-./crypto-inventory.txt}"
{
  date -u +%Y-%m-%dT%H:%M:%SZ
  openssl version
  openssl list -kem-algorithms
  openssl list -signature-algorithms
} > "$out"
if groups="$(openssl list -tls-groups -tls1_3)"; then
  if printf '%s\n' "$groups" | tr ':' '\n' | tr -d ' \t' | grep -qx X25519MLKEM768; then
    echo "tls-groups: X25519MLKEM768 あり" >> "$out"
  else
    echo "tls-groups: 取得成功・X25519MLKEM768 なし" >> "$out"
  fi
else
  echo "tls-groups: 取得失敗" >> "$out"
fi
```

### パラメータセットの切替

- 下の Groups 行は、ML-KEM 側にカテゴリ 5 を必須とする場合の例です。ほかのグループを並べると、同じタプル内で ML-KEM-768 や X25519 が選ばれ得るため、SecP384r1MLKEM1024 だけを許可します。フォールバックを許すなら別の設定にし、実際に交渉したグループを記録します。
- 既定からの逸脱は、サイズか安全余裕の要件が先にあり、そのあとでパラメータセットを変えます。
- IR 8547 は、既定の ML-KEM-768 が非実用的なとき、またはより高い強度が要るときに、他のパラメータセットを使ってよいと書いています。768 が大きすぎるなら ML-KEM-512、カテゴリ 5 が要るなら ML-KEM-1024 です。サイズの判断は FIPS 203 Table 3 のバイト長で行います。
- ML-DSA-44 は、192 ビット未満の RBG（乱数ビット生成器）を使うとセキュリティカテゴリが 1 になります（IR 8547 注記 2）。カテゴリ 2 の前提で使うなら、RBG を 192 ビット以上にします。
- 署名アルゴリズムを ML-DSA から SLH-DSA へ変えるときは、証明書と検証側の許容サイズを先に測ります。

```text
Groups = SecP384r1MLKEM1024
```

## ベストプラクティス

### 既定はハイブリッドと ML-KEM-768

- インターネット向け TLS の第一 key share は X25519MLKEM768 にします。RFC 10024 が Recommended: Y としたグループです。
- 鍵確立のパラメータは、サイズ制約が無い限り ML-KEM-768 に揃えます。IR 8547 の既定推奨です。
- ハイブリッドを恒久構成とは扱いません。IR 8547 はハイブリッドを最終形へ進む前の措置として書いています。台帳には「暫定」の状態を残します。
- ドラフト時代の Kyber コードポイントは残しません。RFC 10024 が obsolete にした値です。

### 台帳は資産ごとにパラメータセットと鍵形式まで分けて持つ

- 資産ごとに、ファミリ名、パラメータセット、使用プロトコル、鍵形式、期限区分を別フィールドにします。
- 同一製品の中に TLS、証明書、ファームウェア署名が同居するときは、行を分けます。高影響システムでは、鍵確立（TLS）が 2030年12月31日、署名（証明書・ファームウェア）が 2031年12月31日と期限が違い、それ以外は NIST 規格の 2035年が基準になるためです。
- 次は同じサービスの記入例です。鍵確立が移行済みでも、サービス全体を移行済みにはしません。

| 資産 | 観測した値 | 移行状態 | 次の作業 |
|---|---|---|---|
| TLS 鍵確立 | 交渉グループ `X25519MLKEM768` | ハイブリッド（暫定） | 純粋な耐量子方式への移行を追跡 |
| サーバ証明書の発行者署名 | `ecdsa-with-SHA256` | 未移行（従来方式） | 証明書プロファイルの耐量子署名への切替を計画 |

- 交換手順は、設定のグループ列、証明書プロファイル、保管庫の PKCS#8 形式の 3 つを、別の変更としてレビューします。
- CSWP 39 の対象は、プロトコルだけでなくハードウェアとファームウェアを含みます。台帳の assetType にその区別を残します。

### 対称暗号は公開鍵移行と分ける

- 古典強度 128 ビット以上の NIST 承認対称プリミティブは、IR 8547 が Category 1 以上とみなす側に残します。SHA-224 は、衝突耐性を必要とする用途では古典強度 112 ビットで、この側に入りません（原像耐性は 224 ビット）。台帳にはハッシュ関数名と合わせて、その用途で要求する性質を記録します。
- 112 ビットの対称暗号は 2030年の disallow 対象です。PQC の公開鍵移行の完了判定には含めません。
- 事前ハッシュ版の ML-DSA と SLH-DSA を使うときは、ダイジェストの古典強度をパラメータセット以上にします。IR 8547 が FIPS 204/205 の説明を再掲しています。
- FIPS 203 の 32 バイト共有秘密は、そのまま対称鍵にできます。IR 8547 は、追加の鍵導出を要しない共有秘密鍵だと書いています。TLS のようにプロトコルが HKDF を定めるときは、その導出に渡します。KEM 自体でメッセージを暗号化はしません。

### 署名の文脈文字列は用途で固定する

- プロトコルが `ctx` を空と定めるときは、空のままにします。RFC 9964 の JOSE/COSE 登録がこの例です。
- アプリケーション独自の署名では、用途名を context-string に固定し、検証側とバイト単位で一致させます。
- 試験用の `deterministic` と `hextest-entropy` を本番設定へコピーしません。OpenSSL のマニュアルも試験用として分けています。
- シードを残す保管と展開鍵だけを残す保管を環境ごとに決め、`retain_seed` と `output_formats` の設定で機械的に固定します。

## 注意点

| 対象 | よくある読み方 | 一次資料の記載 | 読者への影響 |
|---|---|---|---|
| ハイブリッドの Recommended | 一部のドラフトと解説は 3 グループすべてを Recommended Y と書く | RFC 10024 の IANA 登録では X25519MLKEM768 だけが Y。SecP256r1MLKEM768 と SecP384r1MLKEM1024 は N | ポリシー文に「RFC が 3 つとも推奨」と書くと一次情報とずれる |
| ハイブリッドの期間 | 導入後の構成を最終形と読める | IR 8547 は、ハイブリッドを純粋な耐量子方式へ進む前の暫定措置として書く。片方の成分が残れば安全性は残るが、複雑さは増える | 台帳の移行状態を暫定のまま残し、恒久構成として固定しない |
| シード保持 | 既定の retain_seed と prefer_seed を全環境の正解と読める | OpenSSL 3.5 は、シードが同居するとき既定でシードから再生成し、展開鍵を無視する。2 つのプロバイダパラメータで、シードを残すか展開鍵を正とするかを切り替える | 環境ごとにどちらの形式を正とするかを決め、別環境の既定を前提にしない |
| 連結順 | グループ名からは X25519 が先に読める | RFC 10024 は、X25519MLKEM768 の共有が ML-KEM のあと X25519 であり、RFC 9954（TLS 1.3 のハイブリッド鍵交換の枠組み）の命名順と逆だと明記している。NIST 曲線側は ECDHE が先 | 自前の連結処理を組むときに、順序を名前から推測すると共有秘密が一致しない |
| 共有秘密の先頭と FIPS 140 | どのハイブリッドも同じ結合だと読める | X25519MLKEM768 は ML-KEM が先頭。SecP256r1MLKEM768 と SecP384r1MLKEM1024 は ECDHE が先頭。RFC 10024 第5節は、先頭を承認方式にするための配置だと説明する | FIPS 検証の対象実装がグループごとに入れ替わる |
| OpenSSL の概算サイズ | OpenSSL 3.5 の `SSL_CONF_cmd` は、前の 2 グループを約 1200 バイト、SecP384r1MLKEM1024 を 1700 バイト近いと書く | RFC 10024 の正確な値は 1216/1120、1249/1153、1665/1665 | バッファ設計には RFC の固定長を使う |
| ML-KEM マニュアルの規格番号 | OpenSSL 3.5 の `EVP_PKEY-ML-KEM` は、`bare-seed` と `bare-priv` の説明で FIPS 204 のシードおよびデカプセル化鍵と書いている | 同じページの ASN.1 長 1632、2400、3168 は ML-KEM の展開秘密鍵長と一致する。FIPS 204 は ML-DSA の規格 | 説明文の規格番号は引用せず、サイズと FIPS 203 を正にする |
| 版の差 | master のマニュアルは OpenSSL 4.0 の `curveSM2MLKEM768` と 4.2 の `MLKEM512X25519`、`SecP256r1MLKEM512` を書く | 3.5 のマニュアルが書くハイブリッドは 3 グループ。本記事の手順は 3.5 に合わせている | 4 系のグループ名を 3.5 の設定へ書くと未知のグループになる |
| ハイブリッドの単独利用 | API としてハイブリッド KEM のカプセル化に触れる記述がある | `openssl-pkeyutl` は、標準の公開鍵・秘密鍵形式が無いため、TLS の外へ鍵材料を渡せないと書く | `pkeyutl -encap` の例は純粋な ML-KEM に限る |
| ML-DSA-44 のカテゴリ | 表のカテゴリは 2 | IR 8547 注記 2 は、192 ビット未満の RBG ではカテゴリ 1 になると書く | RBG の強度を書かずにカテゴリ 2 と固定しない |
| FIPS 本文の改訂予告 | FIPS 203/204 を最終版として固定実装しがち | CSRC は FIPS 203 に 2025年11月17日、FIPS 204 に 2026年7月31日の planning note を置き、将来の改訂で正誤を反映すると書く | バイト長は現行 PDF と RFC の再掲を使い、正誤表の更新は別に追跡する |
| HQC と FN-DSA | 選定ニュースを「もう承認済み」と要約しがち | IR 8547 は、承認済みの耐量子鍵確立は ML-KEM だけで、HQC の FIPS は作成中だと書く。FIPS 206 は 2026年12月時点で最終公開を確認できていない | 製品の必須アルゴリズムへ HQC や FN-DSA を入れない |
| JOSE の ctx | OpenSSL の例は context-string を付けられる | RFC 9964 は ML-DSA-44/65/87 の `ctx` を空文字列にすると MUST で書く | JWS とアプリ独自署名で同じコマンド例を共用しない |
| 国家安全保障系の期限 | CNSA 2.0 の 2027年や 2031年を IR 8547 の期限と同一視しがち | この記事で扱う期限は、IR 8547 に書かれた NIST 規格と EO 14412 / M-26-15 の日付。CNSA 2.0 は別文書 | 適用先が国家安全保障システムなら、NSA の現行 FAQ を別に確認する |

## トラブルシューティング

### ハンドシェイクが従来曲線だけになる

- 症状: 接続は成功するが、交渉グループが X25519 や P-256 のまま。
- 原因: 相手がハイブリッドに未対応、グループ列にハイブリッドが無い、または同じタプル内でクライアントの選好により従来グループが選ばれた。初回の key share にハイブリッドが無くても、双方が対応していれば HelloRetryRequest で選ばれ得る。
- 対処: `*X25519MLKEM768` を列の左に置き、key share を最初から送る。先に `openssl list -tls-groups -tls1_3` で、実装がその名前を知っていることを確認する。

| 症状 | 原因 | 対処 |
|---|---|---|
| 従来グループだけが選ばれる | 相手が未対応、またはタプル内の選好で従来グループが選ばれた | 双方のグループ列を確認し、交渉されたグループ名を記録する |
| 未知グループで起動に失敗する | 3.5 未満、または 4 系だけにある名前 | `openssl version` と `openssl list -tls-groups` を確認する |
| ドラフトの Kyber だけが一致する | 25497 や 25498 が残っている | 25497 は 4588、25498 は 4587 へ替える。一般利用の第一候補は 4588 |
| サーバが illegal_parameter で切断する | クライアントから受けたカプセル化鍵が FIPS 203 第7.2節の検査（長さと係数）に失敗、または ECDHE の妥当性検査の失敗 | サーバはカプセル化鍵の長さと係数を確認する。鍵の検査と点の検査を分けて見る |
| クライアントが illegal_parameter で切断する | サーバから受けた暗号文の長さが選択グループと一致しない、または ECDHE の妥当性検査の失敗 | クライアントは暗号文の長さを確認する。768 と 1024 を混在させない |
| 両端が illegal_parameter で切断する | X25519 の共有秘密が全ゼロ | RFC 10024 第4.3節の全ゼロ検査。長さ不一致とは分けて見る |
| クライアントが internal_error で切断する | 長さ以外の理由で ML-KEM のデカプセル化が失敗した | 長さ検査の illegal_parameter と混同しない |

### カプセル化とデカプセル化の共有秘密が一致しない

- 症状: `shared_secret.bin` と `decapsulated_secret.bin` のバイト列が違う。
- 原因: デカプセル化コマンド自体が失敗したなら、暗号文の長さかパラメータセットの違い。成功したのに値が違うなら、同じパラメータセット内での鍵対や暗号文ファイルの取り違え、または改変された暗号文が暗黙拒否の値を返した。
- 対処: 失敗した場合はパラメータセットと暗号文の長さを確認する。値だけが違う場合は、同じ鍵対と同じ暗号文ファイルで `-encap` と `-decap` をやり直す。

### JOSE で ML-DSA の検証が失敗する

- 症状: OpenSSL のローカル検証は成功するが、JWS の検証器が拒否する。
- 原因: RFC 9964 が空と定める `ctx` に context-string を入れた。または、署名したバイト列が JWS Signing Input（保護ヘッダーとペイロードをそれぞれ base64url 化して `.` で連結した ASCII 列）と一致していない。
- 対処: JWS では context-string を渡さない。署名・検証に渡すバイト列が JWS Signing Input と一致しているかを確認する。独自プロトコルで文字列を使うときは、両端の仕様に同じ文字列を書く。

### 鍵の読み込みに失敗する

- 症状: PKCS#8 の ML-KEM 秘密鍵を、`openssl pkey` が形式違いで読めない。
- 原因: `input_formats` から `seed-only` や `priv-only` を外した。または OQS 由来の `oqskeypair` を受け取ったのに、形式リストへ入れていない。
- 対処: 受け取る形式を `input_formats` に明示する。本番ではレガシー形式を恒久的に許可せず、読み取り専用の変換工程に限定する。

## まとめ

- 耐量子暗号の置き換え先は、鍵確立が ML-KEM（FIPS 203）、署名が ML-DSA（FIPS 204）と SLH-DSA（FIPS 205）です。HQC と FN-DSA はまだ承認済みではありません。
- TLS 1.3 の入口は RFC 10024 のハイブリッドで、一般向けの第一候補は Recommended: Y の X25519MLKEM768 です。ハイブリッドは暫定措置として台帳に記録します。
- 量子計算機に弱い公開鍵方式は 2030年より後に deprecated、2035年より後に disallowed です。高影響システムはより早い期限を持ちます。
- Crypto Agility は「次の置き換えでも止まらない仕組み」です。パラメータセット、鍵形式、連結順、資産種別を台帳で別々に持ち、OpenSSL 3.5 のグループ列とプロバイダ設定で差し替えられる状態にしておきます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

### 一次規格

- [FIPS 203 ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [FIPS 203 PDF](https://doi.org/10.6028/NIST.FIPS.203)
- [FIPS 204 説明資料（CRYSTALS-Dilithium）](https://csrc.nist.gov/csrc/media/Presentations/2024/fips-204/images-media/perlner-fips-204-pqc2024.pdf)
- [FIPS 204 ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 205 SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)
- [NIST IR 8547 Final](https://csrc.nist.gov/pubs/ir/8547/final)
- [NIST IR 8547 公開告知](https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547)
- [CSWP 39 公開告知](https://www.nist.gov/news-events/news/2025/12/nist-publishes-cswp-39-considerations-achieving-crypto-agility)
- [CSWP 39 書誌](https://www.nist.gov/publications/considerations-achieving-crypto-agility-strategies-and-practices-0)
- [SP 800-227 KEM 推奨](https://doi.org/10.6028/NIST.SP.800-227)

### プロトコル

- [RFC 10024 PQ/T Hybrid Key Agreement for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024.html)
- [RFC 9954 Hybrid Key Exchange in TLS 1.3](https://www.rfc-editor.org/rfc/rfc9954.html)
- [RFC 9794 Terminology for PQ/T Hybrid Schemes](https://www.rfc-editor.org/rfc/rfc9794.html)
- [RFC 9935 ML-KEM の X.509 識別子](https://www.rfc-editor.org/rfc/rfc9935.html)
- [RFC 9964 ML-DSA for JOSE and COSE](https://www.rfc-editor.org/rfc/rfc9964.txt)
- [RFC 9881 ML-DSA の X.509 識別子](https://www.rfc-editor.org/rfc/rfc9881.html)
- [RFC 7696 Cryptographic Algorithm Agility](https://www.rfc-editor.org/rfc/rfc7696)

### 実装マニュアル

- [OpenSSL 3.5 EVP_PKEY-ML-KEM](https://docs.openssl.org/3.5/man7/EVP_PKEY-ML-KEM/)
- [OpenSSL 3.5 openssl-pkeyutl](https://docs.openssl.org/3.5/man1/openssl-pkeyutl/)
- [OpenSSL 3.5 SSL_CTX_set1_curves](https://docs.openssl.org/3.5/man3/SSL_CTX_set1_curves/)
- [OpenSSL 3.5 SSL_CONF_cmd](https://docs.openssl.org/3.5/man3/SSL_CONF_cmd/)
- [OpenSSL 3.5 openssl-list](https://docs.openssl.org/3.5/man1/openssl-list/)
- [OpenSSL 3.5 EVP_PKEY-ML-DSA](https://docs.openssl.org/3.5/man7/EVP_PKEY-ML-DSA/)
