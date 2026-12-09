---
title: "耐量子計算機暗号"
subtitle: "従来型コンピューターと将来の量子コンピューターの双方からの攻撃に耐えるよう設計された暗号アルゴリズム"
canonical_url: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
language: ja
page_class: concept
revision_sha256: ab00de01f799aaf868536ffc1308e8cfbe14cf602e2b890c6f534ef317bdae20
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/ja/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/ja/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/ja/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/ja/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

> Canonical page: [https://mimirwiki.com/ja/wiki/post-quantum-cryptography](https://mimirwiki.com/ja/wiki/post-quantum-cryptography)

# 耐量子計算機暗号

> 耐量子計算機暗号（PQC）は、従来型コンピューターと将来の量子コンピューターによる攻撃に耐えるよう設計された暗号化およびデジタル署名のアルゴリズムである。NISTは2024年8月に主要標準のFIPS 203（ML-KEM）、FIPS 204（ML-DSA）、FIPS 205（SLH-DSA）を確定し、2026年10月に移行に関する報告書NIST IR 8547を公表した。2026年12月、NISTはPQC標準の安全性に対する信頼を改めて表明し、既存標準の廃止を前倒しする日程の策定を進めた。OpenAIとAnthropicは自社システムのPQC移行目標を2027年上半期に前倒しした。

耐量子計算機暗号（PQC）は、従来型コンピューターと将来の大規模量子コンピューターの双方による攻撃から電子情報を保護するために設計された暗号アルゴリズムの総称である。共有秘密鍵を確立するための鍵カプセル化メカニズムと、データの真正性や署名者の身元を確認するためのデジタル署名方式が含まれる。米国国立標準技術研究所（NIST）は2024年8月13日、初のPQC標準となるFIPS 203、FIPS 204、FIPS 205の3件を確定した。

**別名:** PQC, 耐量子暗号

## 主要な事実

- **NIST初のPQC標準:** FIPS 203、FIPS 204、FIPS 205（2024年8月13日） [1]
- **NISTの移行報告書:** NIST IR 8547（2026年10月27日） [2]
- **NISTの2026年12月の指針:** 廃止日程を見直し、リスクの高いシステムを優先 (時点 2026-12-03) [3]
- **OpenAIとAnthropicの移行目標:** 2027年上半期（重要システムは先行） (時点 2026-12-05) [6]
- **主な機能:** 鍵カプセル化とデジタル署名 [1]

## ファクトシート

- **略称:** PQC [1]
- **分類:** 公開鍵暗号 [1]
- **標準化機関:** 米国国立標準技術研究所（NIST） [1]
- **鍵カプセル化:** FIPS 203（ML-KEM） [1]
- **格子ベースの署名:** FIPS 204（ML-DSA） [1]
- **ハッシュベースの署名:** FIPS 205（SLH-DSA） [1]
- **移行指針:** NIST IR 8547（2026年10月） [2]
- **脅威モデル:** 従来型コンピューターを用いる攻撃、AIを活用した攻撃、将来の量子コンピューターによる攻撃 [3]

## 耐量子計算機暗号の概要と脅威モデル

耐量子計算機暗号（PQC）は、将来の大規模量子コンピューターや高度な暗号解析手法によって、RSAや楕円曲線暗号など広く普及している公開鍵暗号方式が破られるリスクに対処するものである。[1][10] PQCへの移行では、ネットワーク、ソフトウェアの署名、インフラで使われる従来の鍵交換方式とデジタル署名方式を計画的に置き換える。[1][2]

安全保障機関は、攻撃者が暗号化データを今のうちに収集し、より強力な計算手段や数学的手法が利用可能になってから復号する「今収集し、後で復号する（Harvest Now, Decrypt Later）」という脅威も指摘している。[9] NISTは、製品やプロトコルに使われる量子攻撃に脆弱なアルゴリズムを置き換えるため、産業界、学術界、各国政府と連携して国際的な標準化を進めている。[1]

## NISTの耐量子計算機暗号標準

2024年8月13日、NISTは耐量子計算機暗号に関する初の米国連邦情報処理標準（FIPS）3件の最終版を公表した。FIPS 203（ML-KEM）は共有秘密を確立するためのモジュール格子ベースの鍵カプセル化メカニズム、FIPS 204（ML-DSA）はモジュール格子ベースのデジタル署名標準、FIPS 205（SLH-DSA）はステートレスなハッシュベースのデジタル署名標準である。[1]

2026年10月、NISTは、量子攻撃に脆弱なアルゴリズムから標準化されたPQCへの移行を組織に案内するため、最終報告書NIST IR 8547（*Transition to Post-Quantum Cryptography Standards*）を公表した。[2] 2026年12月3日、NISTは最近の研究を評価したうえで、確定済みのPQC標準の安全性に対する信頼を改めて表明した。同時に、量子攻撃に脆弱な標準を再評価しており、リスクの高いシステムや重要システムを優先し、廃止時期を前倒しする改訂日程を公表すると発表した。[3]

## 2026年12月の米国政府の指針と業界の声明

2026年12月2日、ホワイトハウスは暗号技術とサイバーセキュリティ能力の最近の進展に関する共同声明を公表した。米国の安全保障機関（NSA、ONCD、CISA）は、最近のAIの進展が現在利用されている暗号技術に対する差し迫った広範な脅威には当たらないと評価し、NSAはPQCへの移行を加速するよう促した。[4][8][9][10] 同日、大手テクノロジー企業9社（Amazon、Anthropic、Apple、Cloudflare、Google、Meta、Microsoft、OpenAI、Oracle）は、NISTのPQC標準への移行を加速するよう求める米国政府の指針を支持する共同声明を発表した。[5]

2026年12月5日、OpenAIとAnthropicは同一内容の共同声明を公表した。両社の研究チームは、未公開モデルのテスト中に、インターネットを保護する一部の暗号技術に以前から存在していた数学的な弱点をそれぞれ独立に発見し、速やかに米国政府へ報告した。米国政府は12月2日にその知見に言及していた。[6][7] 両社の評価によれば、この知見はNISTのPQC標準に影響せず、Anthropicが最近発表した格子暗号に関する論文とも無関係で、一般利用者に差し迫った脅威をもたらすものではない。[6][7] 両社は、自社システムの移行目標を数年先から2027年上半期に前倒しし、重要システムの移行をそれに先立って完了する方針を発表した。また、知見へのアクセスを制限し、攻撃手法や発見に至る時系列は公表していない。[6][7][8]

## 2026年12月6日時点で未確認の技術的詳細

2026年12月6日時点で、米国の関係機関、OpenAI、Anthropicはいずれも、報告された数学的な弱点の影響を受ける具体的な従来型暗号アルゴリズム、正確な発見日、用いられた手法を公表していない。[6][7][8] この知見がNISTのPQC標準に影響せず、一般利用者に差し迫った脅威をもたらさないとの評価は、関係する研究組織と政府機関の声明に基づく。各組織で個々のシステムの移行が実際に完了したかどうかは、確認されていない。[3][6]

## よくある質問

### 耐量子計算機暗号とは何か？

耐量子計算機暗号（PQC）は、従来型コンピューターと将来の大規模量子コンピューターの双方による攻撃から鍵交換とデジタル署名を保護するために設計された公開鍵アルゴリズムの総称である。 [1][9]

### NISTはどの耐量子計算機暗号標準を確定したか？

NISTは2024年8月13日、FIPS 203（鍵カプセル化用のML-KEM）、FIPS 204（モジュール格子ベースのデジタル署名用のML-DSA）、FIPS 205（ステートレスなハッシュベースのデジタル署名用のSLH-DSA）を確定した。 [1]

### OpenAIとAnthropicは2026年12月5日に何を発表したか？

両社は共同声明で、未公開モデルのテスト中に、インターネットで使われる一部の暗号技術に以前から存在していた数学的な弱点をそれぞれ独立に発見し、米国政府に報告したと述べた。両社は、NISTのPQC標準に影響はなく、一般利用者に差し迫った脅威はないと評価し、自社システムのPQC移行目標を2027年上半期に前倒しした。 [6][7]

### NISTは2026年12月の暗号研究に関する報告にどう対応したか？

2026年12月3日、NISTはPQC標準の安全性に対する信頼を改めて表明し、リスクの高いシステムや重要システムを優先するよう各組織に促した。また、量子攻撃に脆弱なアルゴリズムの廃止時期を前倒しする改訂日程を近く公表すると発表した。 [3]

## 引用できる文

- NISTは2024年8月13日、初の耐量子計算機暗号標準となるFIPS 203（ML-KEM）、FIPS 204（ML-DSA）、FIPS 205（SLH-DSA）の最終版を公表した。 [1]
- NISTは2026年10月、耐量子計算機暗号標準への移行について詳述した最終報告書NIST IR 8547を公表した。 [2]
- 2026年12月3日、NISTはPQC標準の安全性に対する信頼を改めて表明し、量子攻撃に脆弱な標準の廃止時期を前倒しする改訂日程を公表する方針を示した。 [3]
- 2026年12月2日、テクノロジー企業9社（Amazon、Anthropic、Apple、Cloudflare、Google、Meta、Microsoft、OpenAI、Oracle）は、NISTのPQC標準への移行を加速するよう求める米国政府の指針を支持した。 [5]
- 2026年12月5日、OpenAIとAnthropicは、自社システムのPQC移行目標を2027年上半期に前倒しし、重要システムの移行はそれに先立って完了すると共同で発表した。 [6][7]

## 年表

- 2024-08-13: NISTが初のPQC標準となるFIPS 203（ML-KEM）、FIPS 204（ML-DSA）、FIPS 205（SLH-DSA）を確定した。 [1]
- 2026-10-27: NISTが耐量子計算機暗号標準への移行に関する最終報告書IR 8547を公表した。 [2]
- 2026-12-02: ホワイトハウスが暗号技術の進展に関する共同声明を公表し、テクノロジー企業9社がNISTのPQC標準への移行加速を支持した。 [4][5]
- 2026-12-03: NISTがPQC標準の安全性に対する信頼を改めて表明し、廃止時期を前倒しする改訂日程を公表すると発表した。 [3]
- 2026-12-05: OpenAIとAnthropicが、未公開モデルのテスト中に数学的な弱点をそれぞれ独立に発見したと公表し、自社システムのPQC移行目標を2027年上半期に前倒しした。 [6][7][8]

## 出典

1. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). 公開 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (閲覧 2026-12-06; tier 1: government or public registry)
2. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). 公開 2026-10-27. https://csrc.nist.gov/pubs/ir/8547/final (閲覧 2026-12-06; tier 1: government or public registry)
3. NIST Statement on Implications of Recent Research on Cryptographic Security. National Institute of Standards and Technology (NIST). 公開 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (閲覧 2026-12-06; tier 1: government or public registry)
4. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. 公開 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (閲覧 2026-12-06; tier 1: government or public registry)
5. Joint statement on transition to post-quantum cryptography. OpenAI. 公開 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (閲覧 2026-12-06; tier 3: official site)
6. Joint statement from OpenAI and Anthropic on recent advances in cryptography. OpenAI. 公開 2026-12-05. https://openai.com/index/joint-statement-recent-advances-cryptography/ (閲覧 2026-12-06; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. 公開 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (閲覧 2026-12-06; tier 3: official site)
8. OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'. TechCrunch. 公開 2026-12-05. https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/ (閲覧 2026-12-06; tier 2: academic or news)
9. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. 公開 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (閲覧 2026-12-06; tier 2: academic or news)
10. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. 公開 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (閲覧 2026-12-06; tier 2: academic or news)

## このページを引用する

Mimirwiki. "耐量子計算機暗号." 版 ab00de01, 2026-12-06. https://mimirwiki.com/ja/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/ja/wiki/post-quantum-cryptography](https://mimirwiki.com/ja/wiki/post-quantum-cryptography)
