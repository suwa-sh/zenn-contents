# OpenSSL 3.5で始める耐量子暗号とCrypto Agilityの移行実践

元記事: [本文を読む](../../../../../articles/pqc-crypto-agility_20261205.md)

## ひとことで言うと

OpenSSL 3.5とNIST・IETF規格をもとに、耐量子暗号の移行先と交換可能な台帳運用を整理します。

## 核心ポイント

- 量子計算機に弱い公開鍵暗号の置き換え先が耐量子暗号、次の切替も止めない能力がCrypto Agilityです。
- NIST承認方式は鍵確立がML-KEM、署名がML-DSAとSLH-DSAです。鍵確立の既定はML-KEM-768です。
- 従来の承認済み公開鍵暗号は2030年より後に非推奨、2035年より後に使用不可です。米国連邦の重要システムはより早い期限です。
- TLS 1.3の入口は従来方式と併用するハイブリッドです。RFC 10024の一般推奨はX25519MLKEM768だけです。
- OpenSSL 3.5は設定でTLS鍵確立の候補順と、秘密鍵を再生成用シードか展開鍵のどちらで持つかを切り替えられます。

## メンタルモデル

![4層構造](images/structure.png)

規格・プロトコル・ライブラリ・台帳の4層を上下2枠にまとめ、運用循環を示します。運用者が台帳で交渉結果や導入在庫を見て、グループ列（鍵確立の候補順）と鍵形式を差し替える流れです。

## 具体例

同一サービスでも鍵確立と証明書署名は行を分けます。

| 資産 | 観測した値 | 移行状態 |
|---|---|---|
| TLS鍵確立 | X25519MLKEM768 | ハイブリッド暫定 |
| 証明書の発行者署名 | ecdsa-with-SHA256 | 未移行 |

## 適用と判断

向く場面:
- OpenSSL 3.5以上でTLS 1.3の耐量子対応を始めるときです。
- 公開鍵暗号の棚卸し台帳と移行計画を作るときです。
- 将来の方式切替に耐える設定運用を整えるときです。

確認項目:
- TLS 1.3の第一候補にX25519MLKEM768を置きましたか。
- 鍵確立と証明書署名の行を台帳で分けましたか。
- 秘密鍵をシードと展開鍵のどちらで持つか設定で固定しましたか。
- 米国連邦の重要系など別期限の対象か確認しましたか。

## 限界・注意点

- ハイブリッドは暫定措置です。最終的に純粋な耐量子方式へ進む二段目の移行が要ります。
- ドラフト版の旧方式Kyberは最終版ML-KEMと非互換で廃止扱いです。
- OpenSSL 3.5のハイブリッドはTLS専用で、TLS外の単独利用には使えません。
- 未承認の鍵確立候補HQCや署名候補FN-DSAの公開時期、ML-KEMとML-DSAの改訂時期は未確定です。

## 参考

- [元記事: OpenSSL 3.5で始める耐量子暗号とCrypto Agilityの移行実践](../../../../../articles/pqc-crypto-agility_20261205.md)
- [NIST IR 8547 Final](https://csrc.nist.gov/pubs/ir/8547/final)
- [NIST CSWP 39 (Crypto Agility)](https://www.nist.gov/publications/considerations-achieving-crypto-agility-strategies-and-practices-0)
- [RFC 10024 PQ/T Hybrid Key Agreement for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024.html)
- [OpenSSL 3.5 EVP_PKEY-ML-KEM](https://docs.openssl.org/3.5/man7/EVP_PKEY-ML-KEM/)
