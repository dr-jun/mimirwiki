---
title: "后量子密码学"
subtitle: "旨在抵御传统计算机和未来量子计算机攻击的密码算法"
canonical_url: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
language: zh
page_class: concept
revision_sha256: 97d993a7b4b3e9ca4ff69a861b25ad9c6f9592c334e6355214bf4e4d307058c9
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/zh/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/zh/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/zh/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/zh/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

> Canonical page: [https://mimirwiki.com/zh/wiki/post-quantum-cryptography](https://mimirwiki.com/zh/wiki/post-quantum-cryptography)

# 后量子密码学

> 后量子密码学（PQC）涵盖旨在抵御传统计算机和未来量子计算机攻击的加密和数字签名算法。NIST 于2024年8月正式发布主要标准 FIPS 203（ML-KEM）、FIPS 204（ML-DSA）和 FIPS 205（SLH-DSA），并于2026年10月发布迁移报告 NIST IR 8547。2026年12月，NIST 重申对其后量子密码标准安全性的信心，并着手加快淘汰易受量子攻击的标准。OpenAI 和 Anthropic 将各自的迁移目标提前至2027年上半年。

后量子密码学（PQC）是一类旨在保护电子信息免受传统计算机和未来大规模量子计算机攻击的密码算法。它包括用于建立共享密钥的密钥封装机制，以及用于验证数据和签名者真实性的数字签名方案。2024年8月13日，美国国家标准与技术研究院（NIST）正式发布了首批三项后量子密码标准 FIPS 203、FIPS 204 和 FIPS 205。

**别名:** PQC, 抗量子密码学

## 关键事实

- **NIST 首批标准:** FIPS 203、FIPS 204、FIPS 205（2024年8月13日） [1]
- **NIST 迁移报告:** NIST IR 8547（2026年10月27日） [2]
- **NIST 2026年12月指引:** 修订淘汰时间表，优先处理高风险系统 (截至 2026-12-03) [3]
- **OpenAI 和 Anthropic 的迁移目标:** 2027年上半年（关键系统更早完成） (截至 2026-12-05) [6]
- **主要功能:** 密钥封装和数字签名 [1]

## 事实摘要

- **缩写:** PQC [1]
- **类别:** 公钥密码学 [1]
- **标准制定机构:** 美国国家标准与技术研究院（NIST） [1]
- **密钥封装:** FIPS 203（ML-KEM） [1]
- **基于格的签名:** FIPS 204（ML-DSA） [1]
- **基于哈希的签名:** FIPS 205（SLH-DSA） [1]
- **迁移指引:** NIST IR 8547（2026年10月） [2]
- **威胁模型:** 经典计算攻击、人工智能辅助攻击和未来的量子计算攻击 [3]

## 后量子密码学概述与威胁模型

后量子密码学（PQC）旨在应对这样一种风险：未来的大规模量子计算机或先进的密码分析方法可能破解 RSA 和椭圆曲线密码等已广泛部署的公钥密码系统。[1][10] 向后量子密码迁移，需要在网络、软件签名和基础设施中系统性地替换原有的密钥交换和数字签名机制。[1][2]

安全机构还指出了“先收集，后解密”的威胁：攻击者现在收集加密数据，等到出现更强的计算手段或数学方法后再进行解密。[9] NIST 与产业界、学术界和各国政府合作，协调国际标准化工作，推动替换各类产品和协议中易受量子攻击的算法。[1]

## NIST 后量子密码标准

2024年8月13日，NIST 正式发布了首批三项面向后量子密码的《联邦信息处理标准》（FIPS）：FIPS 203（ML-KEM，一种用于建立共享秘密的模格密钥封装机制）、FIPS 204（ML-DSA，一项基于模格的数字签名标准）和 FIPS 205（SLH-DSA，一项基于哈希的无状态数字签名标准）。[1]

2026年10月，NIST 发布最终报告 NIST IR 8547（《向后量子密码标准过渡》），指导各组织从易受量子攻击的算法迁移至标准化的后量子密码算法。[2] 2026年12月3日，NIST 在评估近期研究后重申对其已正式发布的后量子密码标准安全性的信心，同时宣布正在重新评估易受量子攻击的标准，并将公布修订后的时间表，以更快淘汰这些标准，优先处理高风险系统和关键系统。[3]

## 2026年12月美国政府指引与行业声明

2026年12月2日，白宫就密码技术和网络安全能力的近期进展发布联合声明。美国国家安全局（NSA）、美国国家网络总监办公室（ONCD）和美国网络安全和基础设施安全局（CISA）评估认为，近期人工智能的进展尚未对已部署的密码技术构成即刻且广泛的威胁。NSA 同时敦促加快向后量子密码升级。[4][8][9][10] 同日，九家主要科技公司（亚马逊、Anthropic、苹果、Cloudflare、谷歌、Meta、微软、OpenAI 和甲骨文）发表联合声明，支持美国政府关于加快迁移至 NIST 后量子密码标准的指引。[5]

2026年12月5日，OpenAI 和 Anthropic 发布了内容相同的联合声明，披露两家公司的研究团队在测试尚未发布的模型时，各自独立发现了用于保护互联网的部分密码技术中早已存在的数学弱点，并迅速向美国政府报告。美国政府已于12月2日提及这些发现。[6][7] 两家公司评估认为，这些发现不影响 NIST 的后量子密码标准，与 Anthropic 近期发表的格密码学论文无关，也不对公众构成即刻威胁。[6][7] 两家研究机构宣布，将各自原定数年后完成的系统迁移提前至2027年上半年，关键系统将更早完成迁移。两家机构同时限制对研究发现的访问，并暂不公开攻击方法和发现过程的时间线。[6][7][8]

## 截至2026年12月6日尚未确认的技术细节

截至2026年12月6日，美国相关机构、OpenAI 和 Anthropic 均未公开指出所报告的数学弱点具体影响哪些传统密码算法，也未公布确切的发现日期或所涉及的方法。[6][7][8] 这些发现不影响 NIST 后量子密码标准、也不对公众构成即刻威胁的判断，来自相关研究机构和政府部门的声明。各组织的具体系统是否实际完成迁移，仍有待逐一确认。[3][6]

## 常见问题

### 什么是后量子密码学？

后量子密码学（PQC）是一类公钥密码算法，旨在保护密钥交换和数字签名，使其能够抵御传统计算机和未来大规模量子计算机的攻击。 [1][9]

### NIST 已正式发布哪些后量子密码标准？

2024年8月13日，NIST 正式发布了 FIPS 203（用于密钥封装的 ML-KEM）、FIPS 204（用于模格数字签名的 ML-DSA）和 FIPS 205（用于基于哈希的无状态数字签名的 SLH-DSA）。 [1]

### OpenAI 和 Anthropic 于2026年12月5日宣布了什么？

两家公司在联合声明中表示，各自的研究团队在测试尚未发布的模型时，独立发现了部分互联网密码技术中早已存在的数学弱点，并向美国政府报告。两家公司评估认为，这些发现不影响 NIST 的后量子密码标准，也不对公众构成即刻威胁，并将各自的后量子密码迁移目标提前至2027年上半年。 [6][7]

### NIST 如何回应2026年12月的密码学研究报告？

2026年12月3日，NIST 重申对其后量子密码标准安全性的信心，敦促各组织优先处理高风险系统和关键系统，并宣布将很快公布修订后的时间表，以更快淘汰易受量子攻击的算法。 [3]

## 可引用的句子

- 2024年8月13日，NIST 正式发布首批三项后量子密码标准：FIPS 203（ML-KEM）、FIPS 204（ML-DSA）和 FIPS 205（SLH-DSA）。 [1]
- 2026年10月，NIST 发布最终报告 NIST IR 8547，详细说明如何迁移至后量子密码标准。 [2]
- 2026年12月3日，NIST 重申对其后量子密码标准安全性的信心，并宣布计划修订时间表，以更快淘汰易受量子攻击的标准。 [3]
- 2026年12月2日，九家科技公司（亚马逊、Anthropic、苹果、Cloudflare、谷歌、Meta、微软、OpenAI 和甲骨文）支持美国政府关于加快迁移至 NIST 后量子密码标准的指引。 [5]
- 2026年12月5日，OpenAI 和 Anthropic 联合宣布，将各自的后量子密码迁移目标提前至2027年上半年，关键系统将更早完成迁移。 [6][7]

## 时间线

- 2024-08-13: NIST 正式发布首批三项后量子密码标准：FIPS 203（ML-KEM）、FIPS 204（ML-DSA）和 FIPS 205（SLH-DSA）。 [1]
- 2026-10-27: NIST 发布关于向后量子密码标准过渡的最终报告 IR 8547。 [2]
- 2026-12-02: 白宫就密码技术进展发布联合声明，九家科技公司支持加快迁移至 NIST 后量子密码标准。 [4][5]
- 2026-12-03: NIST 重申对其后量子密码标准安全性的信心，并宣布即将公布修订后的时间表，以加快淘汰易受量子攻击的标准。 [3]
- 2026-12-05: OpenAI 和 Anthropic 披露各自在测试尚未发布的模型时独立发现了数学弱点，并将各自的后量子密码迁移目标提前至2027年上半年。 [6][7][8]

## 来源

1. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). 发布于 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (访问于 2026-12-06; tier 1: government or public registry)
2. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). 发布于 2026-10-27. https://csrc.nist.gov/pubs/ir/8547/final (访问于 2026-12-06; tier 1: government or public registry)
3. NIST Statement on Implications of Recent Research on Cryptographic Security. National Institute of Standards and Technology (NIST). 发布于 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (访问于 2026-12-06; tier 1: government or public registry)
4. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. 发布于 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (访问于 2026-12-06; tier 1: government or public registry)
5. Joint statement on transition to post-quantum cryptography. OpenAI. 发布于 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (访问于 2026-12-06; tier 3: official site)
6. Joint statement from OpenAI and Anthropic on recent advances in cryptography. OpenAI. 发布于 2026-12-05. https://openai.com/index/joint-statement-recent-advances-cryptography/ (访问于 2026-12-06; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. 发布于 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (访问于 2026-12-06; tier 3: official site)
8. OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'. TechCrunch. 发布于 2026-12-05. https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/ (访问于 2026-12-06; tier 2: academic or news)
9. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. 发布于 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (访问于 2026-12-06; tier 2: academic or news)
10. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. 发布于 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (访问于 2026-12-06; tier 2: academic or news)

## 引用本页

Mimirwiki. "后量子密码学." 版本 97d993a7, 2026-12-06. https://mimirwiki.com/zh/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/zh/wiki/post-quantum-cryptography](https://mimirwiki.com/zh/wiki/post-quantum-cryptography)
