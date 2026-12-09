---
title: "ビットコイン"
subtitle: "プルーフ・オブ・ワークとデジタル署名で保護される分散型のピアツーピア決済ネットワークと、その固有のデジタル資産"
canonical_url: https://mimirwiki.com/ja/wiki/bitcoin
language: ja
page_class: concept
revision_sha256: be3128cdefacdafd8f09eb5cc630cd6303806abebf3d932cbcfd48d5c270fa73
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/bitcoin.md
  txt: https://mimirwiki.com/ja/wiki/bitcoin.txt
  json: https://mimirwiki.com/ja/wiki/bitcoin.json
  jsonld: https://mimirwiki.com/ja/wiki/bitcoin.jsonld
translations:
  en: https://mimirwiki.com/wiki/bitcoin
  ko: https://mimirwiki.com/ko/wiki/bitcoin
  zh: https://mimirwiki.com/zh/wiki/bitcoin
  es: https://mimirwiki.com/es/wiki/bitcoin
  de: https://mimirwiki.com/de/wiki/bitcoin
  fr: https://mimirwiki.com/fr/wiki/bitcoin
  pt: https://mimirwiki.com/pt/wiki/bitcoin
  ru: https://mimirwiki.com/ru/wiki/bitcoin
  it: https://mimirwiki.com/it/wiki/bitcoin
  hi: https://mimirwiki.com/hi/wiki/bitcoin
  ar: https://mimirwiki.com/ar/wiki/bitcoin
---

> Canonical page: [https://mimirwiki.com/ja/wiki/bitcoin](https://mimirwiki.com/ja/wiki/bitcoin)

# ビットコイン

> ビットコイン（BTC）は、2008年に発表された分散型のピアツーピア決済ネットワークおよびデジタル資産である。ハッシュに基づくプルーフ・オブ・ワークで二重支払いを防ぎ、楕円曲線secp256k1上のデジタル署名（ECDSAおよびBIP 340のシュノア署名）で支出の正当性を確認する。2026年12月、AIが発見した暗号技術上の弱点への懸念が市場に広がり、ビットコインは急落した。OpenAIとAnthropicはいずれもビットコインの署名方式を影響対象として挙げておらず、開発者はBIP 360などのソフトフォークによる対策案を引き続き議論している。

ビットコイン（BTC）は、分散型のピアツーピア電子決済ネットワークと、そのネットワーク固有のデジタル資産を指す。中央の発行主体や信頼できる仲介者を介さずにオンラインで直接取引できるよう、サトシ・ナカモトが2008年10月31日付のホワイトペーパーで提唱した。

**別名:** BTC, ビットコインネットワーク

## 主要な事実

- **ホワイトペーパー公開日:** 2008年10月31日（サトシ・ナカモト） [1]
- **コンセンサス方式:** ハッシュに基づくプルーフ・オブ・ワーク [1]
- **署名方式:** ECDSAおよびBIP 340のシュノア署名（secp256k1） [3]
- **Taprootの規格:** BIP 341（SegWit v1、導入済み） [4]
- **量子コンピューターへの対策案:** BIP 360 P2MR（草案、2024年12月18日に番号付与） [5]

## ファクトシート

- **ティッカー／単位:** BTC（補助単位：サトシ） [2]
- **原著者:** サトシ・ナカモト [1]
- **ホワイトペーパーの日付:** 2008年10月31日 [1]
- **取引記録モデル:** 未使用トランザクション出力（UTXO） [2]
- **楕円曲線:** secp256k1 [3]
- **導入済みの署名関連BIP:** BIP 340（シュノア署名）、BIP 341（Taproot） [3]
- **対策を提案するBIP草案:** BIP 360（Pay-to-Merkle-Root、P2MR） [5]
- **アップグレード手順:** BIPで規定するコンセンサスルールのソフトフォーク [4]

## ビットコインの構成、プルーフ・オブ・ワーク、UTXOモデル

ビットコインは、金融仲介機関を介さず、暗号学的な証明に基づいて動作するピアツーピア電子現金システムとして、2008年10月31日にサトシ・ナカモトが提唱した。[1] 中央管理者なしで二重支払いを防ぐため、ネットワークは取引に時刻を付与し、ハッシュに基づくプルーフ・オブ・ワークで生成したブロックの連鎖に記録する。この記録を改変するには、計算作業をやり直す必要がある。[1]

プロトコル上、ビットコインの取引では、過去の未使用トランザクション出力（UTXO）を入力として消費することでサトシを支出し、支出条件を定める公開鍵スクリプトでロックされた新たな出力を作成する。[2] 支出者は、支出条件を満たす有効な署名スクリプトを提示して出力のロックを解除する。また、4バイトの取引バージョン番号により、以前の取引を無効にすることなく新しい検証ルールを導入できる。[2]

## ビットコインの楕円曲線署名とTaprootのルール

ビットコインでは従来、SHA-256ハッシュと、楕円曲線secp256k1上のECDSA署名を用いて取引の正当性を確認してきた。[3] 証明可能な安全性、署名の非可鍛性、効率を向上させるため、ビットコイン改善提案（Bitcoin Improvement Proposal、BIP）340は、secp256k1上の64バイトのシュノア署名を標準化した。BIP 340は2020年1月19日に番号が付与され、導入済みである。[3]

BIP 341（Taproot、導入済み）は、コンセンサスルールのソフトフォークを通じてSegWitバージョン1の支出ルールを導入した。BIP 340のシュノア署名とマークル木の枝を組み合わせることで、取引出力の支出条件についてオンチェーンで開示される情報を最小限に抑える。[4]

## コンセンサスルールの更新とBIP 360（Pay-to-Merkle-Root）

ビットコインの支出ルールや暗号方式に関するルールを変更するには、ネットワーク全体のコンセンサスルールを更新する必要がある。通常は、ビットコイン改善提案（BIP）で規定するソフトフォークとして実施される。[4][5] 将来、暗号解読に実用的な量子コンピューター（Cryptographically Relevant Quantum Computer、CRQC）が登場すれば、ショアのアルゴリズムで楕円曲線離散対数問題を解き、露出した公開鍵から秘密鍵を導出できる可能性がある。このため、開発者はBIP 360（Pay-to-Merkle-Root、P2MR）を起草した。同提案は2024年12月18日に番号が付与され、現在は草案段階にある。[5]

BIP 360は、Pay-to-Taproot（P2TR）に似た出力形式をソフトフォークで導入する提案である。鍵パスによる支出を省き、オンチェーンで露出した楕円曲線公開鍵に対する「長時間露出攻撃」の防止を目指す。[5] BIP 360の草案には、取引がメンプールで承認を待つ間の「短時間露出攻撃」は防げないこと、また提案自体は耐量子デジタル署名を導入せず、その導入には将来、別の提案が必要であることが明記されている。[5]

## 2026年12月の急落と暗号技術の安全性をめぐる未確認情報

2026年12月上旬、米国の安全保障機関やAI研究機関が暗号技術の安全性について公に警告した時期にビットコイン価格が急落し、市場の関心が高まった。[6][7] 2026年12月5日、NPRは、AIの進歩が暗号資産に使われる暗号技術を脅かすとの懸念が広がる中、ビットコイン価格が10月の水準からほぼ半減したことについて、ブルームバーグ・ニュースの記者デービッド・パンにインタビューした。また、Bitcoin Magazineは、同日付のOpenAIとAnthropicの共同声明を受け、ビットコインが一時4万5,000ドル近くまで反発したと報じた。[6][7]

OpenAIとAnthropicはいずれも、影響を受ける暗号アルゴリズムを特定せず、ビットコインのsecp256k1楕円曲線署名に影響があるとも述べていない。[7] 2026年12月6日時点で、非公表の暗号技術上の弱点とビットコインの署名方式との直接的な関連、暗号技術の安全性への懸念が12月の急落にどの程度影響したか、BIP 360の採用時期はいずれも確認されていない。[5][7]

## よくある質問

### ビットコインはどのデジタル署名アルゴリズムを使用していますか？

ビットコインは従来、SHA-256と楕円曲線secp256k1上のECDSAを用いてきた。導入済みの規格であるBIP 340とBIP 341（Taproot）により、secp256k1上の64バイトのシュノア署名にも対応している。 [3][4]

### OpenAIとAnthropicは、2026年12月にビットコインの暗号が破られたと発表しましたか？

いいえ。2026年12月5日の共同声明で、両社は影響を受けるアルゴリズムの名前を挙げず、ビットコインの楕円曲線署名が関係しているかどうかにも言及しなかった。また、この発見が一般の人々に差し迫った脅威をもたらすものではないと説明した。 [7]

### BIP 360（Pay-to-Merkle-Root）とは何ですか？ ビットコインに導入されていますか？

BIP 360は、Taprootの鍵パスによる支出を省くことで、公開鍵に対する長時間露出攻撃を緩和するソフトフォークの草案である。2024年12月18日に番号が付与された。まだ導入されておらず、この提案自体で耐量子署名が追加されるわけではない。 [5]

### ビットコインの暗号方式や支出ルールはどのように変更されますか？

ビットコインの取引検証ルールを変更するには、ビットコイン改善提案（BIP）で規定されたコンセンサスルールの更新が必要になる。BIP 341（Taproot）を有効化したソフトフォークがその一例である。 [4][5]

## 引用できる文

- サトシ・ナカモトは2008年10月31日にビットコインのホワイトペーパーを公開し、ハッシュに基づくプルーフ・オブ・ワークを用いるピアツーピア電子現金システムを提案した。 [1]
- ビットコインの取引では、未使用トランザクション出力（UTXO）を消費し、楕円曲線secp256k1上のデジタル署名を検証してサトシを支出する。 [2][3]
- 導入済みの規格であるBIP 340とBIP 341により、64バイトのシュノア署名とTaproot（SegWitバージョン1）の支出ルールがソフトフォークを通じて導入された。 [3][4]
- BIP 360（Pay-to-Merkle-Root）は、楕円曲線公開鍵に対する長時間露出攻撃の緩和に重点を置くソフトフォークの草案であり、耐量子署名を全面的に実装するものではない。 [5]
- 2026年12月5日、Bitcoin Magazineは、暗号技術に関する共同声明でOpenAIとAnthropicのいずれもビットコインの楕円曲線署名を影響対象として挙げなかったと報じた。 [7]

## 年表

- 2008-10-31: サトシ・ナカモトがビットコインのホワイトペーパーを公開し、ピアツーピア電子現金システムを提案した。 [1]
- 2020-01-19: BIP 340（secp256k1上のシュノア署名）とBIP 341（TaprootのSegWit v1支出ルール）に提案番号が付与された。 [3][4]
- 2024-12-18: 楕円曲線鍵に対する長時間露出攻撃に対処する草案に、BIP 360（Pay-to-Merkle-Root、P2MR）の番号が付与された。 [5]
- 2026-12-05: NPRとBitcoin Magazineは、暗号技術の安全性への懸念が広がる中でのビットコインの急落と、OpenAIとAnthropicの共同声明後に4万5,000ドル近くまで反発した動きを報じた。 [6][7]

## 出典

1. Bitcoin: A Peer-to-Peer Electronic Cash System. Satoshi Nakamoto (bitcoin.org). 公開 2008-10-31. https://bitcoin.org/bitcoin.pdf (閲覧 2026-12-06; tier 3: official site)
2. Transactions - Bitcoin Developer Guide. Bitcoin.org Developer Documentation. https://developer.bitcoin.org/devguide/transactions.html (閲覧 2026-12-06; tier 3: official site)
3. BIP 340: Schnorr Signatures for secp256k1. Bitcoin Improvement Proposals (bips.dev). 公開 2020-01-19. https://bips.dev/340/ (閲覧 2026-12-06; tier 2: academic or news)
4. BIP 341: Taproot: SegWit version 1 spending rules. Bitcoin Improvement Proposals (bips.dev). 公開 2020-01-19. https://bips.dev/341/ (閲覧 2026-12-06; tier 2: academic or news)
5. BIP 360: Pay-to-Merkle-Root (P2MR). Bitcoin Improvement Proposals (bips.dev). 公開 2024-12-18. https://bips.dev/360/ (閲覧 2026-12-06; tier 2: academic or news)
6. Bloomberg News' David Pan on Bitcoin's crash and AI threats to crypto security. NPR. 公開 2026-12-05. https://www.npr.org/2026/12/05/nx-s1-6064065/bloomberg-news-david-pan-on-bitcoins-crash-and-ai-threats-to-crypto-security (閲覧 2026-12-06; tier 2: academic or news)
7. Anthropic, OpenAI Say AI-Found Encryption Flaws Pose No Immediate Threat. Bitcoin Magazine. 公開 2026-12-05. https://bitcoinmagazine.com/news/anthropic-openai-encryption-no-threat (閲覧 2026-12-06; tier 2: academic or news)

## このページを引用する

Mimirwiki. "ビットコイン." 版 be3128cd, 2026-12-06. https://mimirwiki.com/ja/wiki/bitcoin
---

Canonical page: [https://mimirwiki.com/ja/wiki/bitcoin](https://mimirwiki.com/ja/wiki/bitcoin)
