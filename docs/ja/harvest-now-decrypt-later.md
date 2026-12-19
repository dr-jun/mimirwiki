---
title: "今収集し、後で復号する（Harvest now, decrypt later）"
subtitle: "耐量子暗号（PQC）への即時移行を促す、長期的なサイバーセキュリティの脅威モデル"
canonical_url: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later
language: ja
page_class: concept
revision_sha256: e419883d9301560acd90ccebd041f1c91a44217bf25b318c7b105a99f3418b51
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later.md
  txt: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later.txt
  json: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later.json
  jsonld: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later.jsonld
translations:
  en: https://mimirwiki.com/wiki/harvest-now-decrypt-later
  ko: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later
  zh: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later
  es: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later
  de: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later
  fr: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later
  pt: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later
  ru: https://mimirwiki.com/ru/wiki/harvest-now-decrypt-later
  it: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later
  hi: https://mimirwiki.com/hi/wiki/harvest-now-decrypt-later
  ar: https://mimirwiki.com/ar/wiki/harvest-now-decrypt-later
---

> Canonical page: [https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later](https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later)

# 今収集し、後で復号する（Harvest now, decrypt later）

> HNDLは、暗号を即座に破る必要がある攻撃とは異なり、データの傍受または窃取、低コストの保管、そして長期的な待機があれば成立する。そのため、医療記録、国家機密、知的財産などの長期間の機密性が求められる情報は、今日すでに脅威にさらされている。NIST IR 8547（2026年10月）は、HNDLを連邦政府機関が厳格な耐量子暗号移行期限（鍵確立は2030年12月31日、デジタル署名は2031年12月31日）に直面する主要な理由として挙げている。一方、2026年12月に流布したCloudflareへの侵害の噂は、裏付けられていない。

今収集し、後で復号する（Harvest now, decrypt later、略称HNDL）は、今日暗号化されたデータを収集して保管し、十分な能力を持つ復号技術（暗号解読に有効な量子コンピュータ（cryptanalytically relevant quantum computer）など）が実用化された時点で復号することを狙う、サイバーセキュリティの脅威モデルである。今保存し、後で復号する（Store now, decrypt later、SNDL）や遡及的復号（Retrospective decryption）とも呼ばれる。

**別名:** HNDL, 今保存し、後で復号する（Store now, decrypt later）, SNDL, 遡及的復号（Retrospective decryption）

## 主要な事実

- **別名:** 今保存し、後で復号する（SNDL）、遡及的復号 [1]
- **NIST耐量子暗号標準:** FIPS 203（ML-KEM）、FIPS 204（ML-DSA）、FIPS 205（SLH-DSA） [6]
- **米連邦政府の期限:** 鍵確立は2030年12月31日、デジタル署名は2031年12月31日、全体としては2035年 [6]
- **NY PSCの電力会社向け目標:** 重要システムの耐量子暗号計画の目標期日は2027年3月15日 [2]
- **Cloudflareの状況（2026年12月）:** 人間によるトラフィックの73%が耐量子暗号で保護済み。2027年の全製品スイート対応を目標とし、侵害は否定 [5]

## ファクトシート

- **分類:** 長期的な暗号の脅威モデル [1]
- **別名:** HNDL、SNDL、遡及的復号 [1]
- **主な標的:** 長期間の機密性を守る、公開鍵で暗号化された通信 [1]
- **主な防御策:** 耐量子暗号（PQC）による鍵合意 [4]
- **米国の主要ガイダンス:** NIST IR 8547（2026年10月）、NSAアドバイザリ（2026年12月2日） [6]
- **未確認事項:** 実用的な量子復号が実現する時期 [1]

## 脅威モデルの仕組み

HNDL攻撃には、今日の時点で量子コンピュータは必要ない。攻撃者に必要なのは、暗号化されたネットワークトラフィックまたは窃取した暗号文へのアクセス、低コストの保管場所、そして将来の復号技術の進展を待つ忍耐だけである（この将来の時点は、しばしばQ-Dayと呼ばれる）。[1] したがって、中心的なリスクの問いは、厳密には量子復号がいつ到来するかではなく、今日送信または保管されたデータが、その時点でもなお機密性を保っているかどうかである。[1]

NIST IR 8547は、公開ネットワーク上で共有秘密鍵を確立するために使われる公開鍵アルゴリズムが、将来の暗号解読に有効な量子コンピュータ上でショアのアルゴリズム（Shor's algorithm）に対して脆弱であると説明している。[6] 医療記録、国家機密、知的財産、そして長期間有効な認証情報は数十年にわたって価値を保ちうるため、保存された通信の復号を攻撃者が行う前に耐量子暗号（PQC）へ移行することが、これらを守るために必要である。[1][6]

## 移行標準と規制上の期限

2024年、NISTは最初の3つのPQC標準を最終化した。すなわち、鍵カプセル化用のML-KEM（FIPS 203）、デジタル署名用のML-DSA（FIPS 204）、ステートレスなハッシュベース署名用のSLH-DSA（FIPS 205）である。[3][6] 過去の暗号移行は完了までに10〜20年を要してきたため、NIST IR 8547（2026年10月）は、暗号資産の棚卸しと早期の導入を直ちに行うよう求めている。[6]

| 機関・指令 | 節目・期限 | 対象範囲 |
| --- | --- | --- |
| NSM-10（米連邦政府） | 2035年 | 連邦政府全体のPQC移行 [6] |
| EO 14412 / OMB M-26-15 | 2030年12月31日 | 最も機密性の高いシステムにおける鍵確立 [6] |
| EO 14412 / OMB M-26-15 | 2031年12月31日 | 最も機密性の高いシステムにおけるデジタル署名 [6] |
| NY PSC命令（2025年12月11日） | 2027年3月15日 | ニューヨーク州の電力・ガス・スチーム事業者の最重要システムに関する目標 [2] |
| Cloudflareのロードマップ | 2027年（2029年から前倒し） | 製品スイート全体での耐量子暗号の全面対応 [4][5] |

## 2026年12月の動向と未確認の噂

2026年12月には、一連の研究発表、政府のアドバイザリ、そして拡散したソーシャルメディア上の主張を受けて、一般の関心が急激に高まった。[2][5][7] 暗号の状況について検証された事実と、憶測を区別することが不可欠である。

- **理論的な格子暗号研究（2026年11月30日）:** Anthropicは、Module-LWEおよびModule-SISに関連する理論的な量子戦略を提案する、Lean による形式化を伴う数学論文4本を公表した。2026年12月1日のCloudflareによる暗号レビューは、この研究が純粋に理論的なものであり、導入済みのML-KEMやML-DSAのシステムを危険にさらすものではないと強調した。[5]
- **政府のアドバイザリ（2026年12月2日および12月11日）:** NSAは、国家安全保障システムの運用者およびベンダーに対し、耐量子暗号への移行を直ちに加速するよう勧告した。また、CISAと国家サイバーディレクター室（Office of the National Cyber Director）は、AIの進展が直ちに運用上の破綻を意味するものではないと指摘した。[1][2][7] 12月11日には、ニューヨーク州公益事業委員会（New York Public Service Commission）が、重要な事業者に対し、NSAアドバイザリを検討し、NIST IR 8547を参照した耐量子暗号計画を策定するよう命じた。[2]
- **Cloudflareの侵害の噂（2026年12月8日〜9日）:** Xの暗号資産関連アカウントは、CEOのマシュー・プリンスによるAIと暗号に関する警告を風刺した投稿を受けて、Cloudflareがハッキングされたと主張した。Cloudflareは侵害を否定し（「現在も通常どおり稼働しています」、CFOのトーマス・ザイフェルトは「侵害は受けていません」と述べた）、株価は12月9日に7%下落した。[7]

## 今日導入されている実践的な防御策

HNDLに対する主要な技術的防御策は、機密データが信頼できないネットワークを通過する前に、TLS接続において耐量子鍵合意を導入することである。多くの場合、従来型アルゴリズムと耐量子アルゴリズムを組み合わせたハイブリッド方式が用いられる。[1][4] Cloudflareは2026年12月1日、同社ネットワークへの人間によるトラフィックの73%がすでに耐量子暗号で保護されていると報告し、2026年12月18日にはSSL/TLSの耐量子暗号に関するドキュメントを更新した。[4][5]

長期間の記録を管理する組織は一般に、NIST IR 8547とNY PSCの電力会社向け命令の両方が示すとおり、暗号資産の棚卸し、リスクの優先順位に基づく移行計画、そして古い機器をすぐにアップグレードできない場合の代替統制から着手する。[2][6] 実用的な量子復号の時期はいまだ不確実であり、2026年12月17日のWikipediaの閲覧数急増の正確な要因は、これらの技術的な情報源では特定されていない。

## よくある質問

### HNDLは、一般的な耐量子暗号（PQC）とどう違うのか。

HNDLは、暗号化されたデータを今盗み、将来復号するという脅威モデルである。一方PQCは、この脅威や将来の量子攻撃から守るために設計された耐量子アルゴリズム群（ML-KEMやML-DSAなど）を指す。 [1][6]

### Anthropicの2026年11月30日の論文は、導入済みの暗号を破ったのか。

いいえ。2026年12月1日のCloudflareの暗号レビューは、これらの論文は格子問題（Module-LWEおよびModule-SIS）に関する純粋に理論的な研究であり、導入済みの暗号システムの安全性には影響しないと述べている。 [5]

### Cloudflareは2026年12月にハッキングされたのか。

信頼できる侵害の事実は確認されていない。Cloudflareは2026年12月8日にXで拡散した噂を公に否定し、CFOのトーマス・ザイフェルトは12月9日のBarclaysの会議でも、侵害を受けていないと改めて述べた。 [7]

### 実用的な量子復号の日付が確定していないのに、なぜ2030年と2031年の期限に注目するのか。

暗号の移行には10〜20年かかってきた歴史があり、今日収集された長期間の暗号化データは、復号技術が成熟した時点でもなお機密性を保っている可能性があるためである。 [1][6]

## 引用できる文

- 今収集し、後で復号する（HNDL）は、今保存し、後で復号する（SNDL）や遡及的復号とも呼ばれ、将来復号能力が成熟した時点で復号するために、今暗号化されたデータを保存することを含む。 [1]
- NIST IR 8547（2026年10月）は、HNDLをPQC移行の主要な推進要因として挙げ、最初の3つのPQC標準としてFIPS 203（ML-KEM）、FIPS 204（ML-DSA）、FIPS 205（SLH-DSA）を示している。 [6]
- EO 14412およびOMB M-26-15の下で、最も機密性の高い米連邦政府システムは、鍵確立については2030年12月31日までに、デジタル署名については2031年12月31日までにPQCを採用しなければならず、NSM-10は全体の目標として2035年を維持している。 [6]
- 2026年12月1日、Cloudflareは11月30日のAnthropicの格子暗号論文を純粋に理論的なものと位置づけ、Cloudflare上の人間によるトラフィックの73%が耐量子暗号で保護されていると報告した。 [5]
- 2026年12月3日、Cloudflareは耐量子暗号の全面対応の目標を2029年から2027年に前倒しした。 [4][5]
- 2026年12月11日、ニューヨーク州公益事業委員会は、重要な電力・ガス・スチーム事業者に対し、2026年12月2日のNSAアドバイザリを検討し、最重要システムでのPQC導入を2027年3月15日までに目標とするよう指示した。 [2]
- Cloudflareは、2026年12月8日に拡散したハッキングされたとする根拠のないソーシャルメディア上の噂を否定し、通常どおり稼働しており侵害は受けていないと述べた。 [7]

## 年表

- 2024-08-13: NISTが、最初に最終化された耐量子暗号標準の概要を公表した。 [3]
- 2026-10-21: NIST IR 8547が公表され、連邦政府のPQC移行期限（2030年、2031年、2035年）が示された。 [6]
- 2026-11-30: Anthropicが、格子ベース暗号に関する理論的な数学論文4本を公表した。 [5]
- 2026-12-01: Cloudflareが、導入済みのPQCは引き続き安全であるとの評価を公表した（人間によるトラフィックの73%が耐量子暗号で保護）。 [5]
- 2026-12-02: NSAが、耐量子暗号への移行を直ちに加速するよう求めるアドバイザリを発出した。 [2][7]
- 2026-12-03: Cloudflareが、製品スイート全体の耐量子暗号目標を2029年から2027年に前倒しした。 [5]
- 2026-12-08: 暗号資産関連アカウントが根拠のないCloudflareの侵害の噂を拡散し、Cloudflareはこれを否定した。 [7]
- 2026-12-11: ニューヨーク州公益事業委員会が、重要な公益事業システムを2027年3月15日までに対象とするPQC命令を発出した。 [2]

## 出典

1. What Is A Harvest Now Decrypt Later Attack?. IBM Think. 公開 2026-12-10. https://www.ibm.com/think/topics/harvest-now-decrypt-later (閲覧 2026-12-18; tier 3: official site)
2. Order Directing Critical Utilities to Take Appropriate Actions in Response to Recent and Ongoing Developments in Cryptography. New York State Public Service Commission. 公開 2026-12-11. https://content.govdelivery.com/attachments/NYSDPSPO/2026/12/11/file_attachments/3894671/pr%2026115%20PSC%20Order%20Regarding%20Cybersecurity%20and%20AI%20Developments%20in%20Cryptography.pdf (閲覧 2026-12-18; tier 2: academic or news)
3. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). 公開 2024-08-13. https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (閲覧 2026-12-18; tier 1: government or public registry)
4. Post-quantum cryptography (PQC) - Cloudflare SSL/TLS docs. Cloudflare. 公開 2026-12-18. https://developers.cloudflare.com/ssl/post-quantum-cryptography/ (閲覧 2026-12-18; tier 3: official site)
5. Post-quantum cryptography is still safe. Cloudflare Blog. 公開 2026-12-01. https://blog.cloudflare.com/pq-is-still-safe/ (閲覧 2026-12-18; tier 3: official site)
6. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). 公開 2026-10-21. https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf (閲覧 2026-12-18; tier 1: government or public registry)
7. Cloudflare denies it has been hacked after cryptobros spread rumors online. TechRadar. 公開 2026-12-11. https://www.techradar.com/pro/ai-has-many-scaremongers-and-naysayers-but-i-didnt-have-cryptobros-spreading-cloudflare-hack-rumors-on-my-bingo-card-for-2026 (閲覧 2026-12-18; tier 2: academic or news)

## このページを引用する

Mimirwiki. "今収集し、後で復号する（Harvest now, decrypt later）." 版 e419883d, 2026-12-18. https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later
---

Canonical page: [https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later](https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later)
