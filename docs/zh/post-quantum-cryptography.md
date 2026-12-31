---
title: "后量子密码学"
subtitle: "哪些加密算法正在退役、具体时间表及其替代方案"
canonical_url: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
language: zh
page_class: concept
revision_sha256: 637464b77a6f5f80663d07e07657f3594d8dc2a80e3c1387fe229f1772b6894b
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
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

> 后量子密码学（PQC）是旨在抵御量子计算机攻击的加密技术。根据 NIST 于 2026 年 12 月 30 日发布的时间表，广泛使用的 P-256 和 Ed25519 椭圆曲线仅允许在 2027 年 12 月 31 日前用于新增用途。NIST 计划在 2028 年 12 月 31 日后弃用 RSA，并在 2032 年 12 月 31 日后禁用易受量子攻击的公钥加密算法。替代标准为 ML-KEM、ML-DSA 和 SLH-DSA。该时间表取代了 2026 年 10 月公布的 2030 年和 2035 年节点。各类机构仍可继续使用 AES。

后量子密码学（PQC）是一套加密与数字签名方法，旨在抵御来自现有计算机以及未来量子计算机的攻击。公钥密码学允许两台计算机协商共享密钥或进行相互身份验证，而 PQC 用于替代未来量子计算机可能破解的旧式公钥方法。美国联邦标准机构美国国家标准与技术研究院（NIST）已于 2024 年 8 月发布了首批三项最终 PQC 标准。

**别名:** PQC, 抗量子密码学, NIST PQC

## 关键事实

- **首批 NIST PQC 标准:** ML-KEM (FIPS 203)、ML-DSA (FIPS 204)、SLH-DSA (FIPS 205)，2024 年 8 月 13 日 [4]
- **P-256 与 Ed25519 新增用途截止日期:** 2027 年 12 月 31 日后禁用（2026 年 12 月已弃用） (截至 2026-12-30) [1]
- **RSA 弃用日期:** 2028 年 12 月 31 日后弃用（2048 位及以上） (截至 2026-12-30) [2]
- **全面退役目标:** 计划于 2032 年 12 月 31 日后禁用 (截至 2026-12-30) [1]
- **AES 与 SHA-2 状态:** AES 以及 SHA-256、SHA-384 和 SHA-512 仍保持可用 (截至 2026-12-30) [10]
- **联邦机构优先迁移期限:** 密钥交换截至 2030 年 12 月 31 日；数字签名截至 2031 年 12 月 31 日（第 14412 号行政命令） [6]

## 事实摘要

- **缩写:** PQC [1]
- **标准制定机构:** 美国国家标准与技术研究院 (NIST) [4]
- **密钥交换标准:** ML-KEM (FIPS 203) [1]
- **基于格的签名标准:** ML-DSA (FIPS 204) [1]
- **基于哈希的签名标准:** SLH-DSA (FIPS 205) [1]
- **首批标准发布日期:** 2024 年 8 月 13 日 [4]
- **NIST 修订时间表日期:** 2026 年 12 月 30 日 [1]
- **立即弃用:** 低于 384 位的椭圆曲线（包括 P-256 和 Ed25519） (截至 2026-12-30) [1]
- **立即禁用:** DSA 签名；采用 FIPS 186 类参数的有限域 Diffie-Hellman (截至 2026-12-30) [10]
- **P-256 与 Ed25519 禁用时间:** 2027 年 12 月 31 日后（遗留验证除外） (截至 2026-12-30) [1]
- **RSA 与 P-384+ 弃用时间:** 2028 年 12 月 31 日后 (截至 2026-12-30) [1]
- **计划全面禁用时间:** 2032 年 12 月 31 日后 (截至 2026-12-30) [1]
- **未变更的加密算法:** AES (FIPS 197) 在所有用途中仍保持可用 (截至 2026-12-30) [2]
- **浏览器密钥交换支持:** Chrome 131+、Edge 131+、Firefox 132+（桌面版）、Safari 26+ (截至 2026-06-24) [11]

## 什么是后量子密码学

后量子密码学（PQC）可保护数字消息与账户免受现有计算机以及未来量子计算机的攻击。[5]日常网络安全依赖于公钥密码学。[5]公钥密码学可让两台计算机在首次建立连接时协商出一个共享密钥，或相互确认身份。[5]

常见的公钥方法包括 RSA 和椭圆曲线密码学，后者涵盖了广泛使用的 P-256 和 Ed25519 曲线。[1]网站和应用程序还使用数字签名，这类数值用于证明数据的发送方身份并表明内容保持完整未遭篡改。[5]

研究人员警告称，未来的量子计算机求解 RSA 和椭圆曲线加密底层数学难题的速度将远超普通计算机。[1][5]安全机构还指出了“现在窃取、日后解密”（harvest now, decrypt later）攻击，即攻击者在当下保存加密数据，待日后利用量子计算机予以解锁。[5][6]为提前做好准备，美国联邦标准机构美国国家标准与技术研究院（NIST）于 2024 年 8 月 13 日发布了首批三项最终 PQC 标准。[4]

## NIST 后量子密码学过渡时间表

2026 年 12 月 30 日，NIST 更新了其“密码算法过渡”（Cryptographic Algorithm Transitions）页面，公布了加快淘汰易受量子攻击的公钥加密算法的时间表。[1][2]下表汇总了截至 2026 年 12 月 30 日的 NIST 算法状态与时间节点。[1][2][10]

| 时间节点 | 算法 | 状态 |
| --- | --- | --- |
| 即日起（2026 年 12 月） | 低于 384 位的椭圆曲线密码学（包括 P-256 和 Ed25519） | 已弃用（Deprecated） |
| 即日起（2026 年 12 月） | DSA 数字签名 | 已禁用（Disallowed） |
| 即日起（2026 年 12 月） | 采用 FIPS 186 类参数的有限域 Diffie-Hellman | 已禁用（Disallowed） |
| 2027 年 12 月 31 日后 | 低于 384 位的椭圆曲线密码学 | 已禁用（遗留验证及读取早期受保护数据除外） |
| 2028 年 12 月 31 日后 | RSA（2048 位及以上）与 384 位及以上的椭圆曲线（P-384 及以上） | 已弃用（Deprecated） |
| 2032 年 12 月 31 日后 | 所有易受量子攻击的公钥加密算法 | 计划禁用（Planned to be disallowed） |

NIST 在其过渡指南中对每种状态均作出了严谨界定。[2]“已弃用”（Deprecated）表示机构仍可使用该算法，但该算法存在需由使用方自行评估的安全风险。[2]“已禁用”（Disallowed）表示机构不得再将该算法用于对应用途。[2]“遗留使用”（Legacy use）允许仅针对系统早期保护的数据验证旧签名或重新计算密钥。[2]

这份 12 月 30 日发布的时间表取代了 2026 年 10 月 27 日 NIST 内部报告（IR）8547 中的旧方案。[1][9]那份 10 月的报告原定于 2030 年后弃用 RSA 和椭圆曲线密码学，并于 2035 年后将其禁用。[9]NIST 在 2026 年 12 月 30 日声明，其过渡页面上的状态与日期优先于 SP 800-131A 和 NIST IR 8547 中的指导准则。[1]

## 后量子密码学中替代传统加密算法的标准

NIST 于 2024 年 8 月 13 日发布了三项最终后量子标准，以替代易受量子攻击的密钥交换和数字签名算法。[4]下表将常见的安全任务与旧算法及其 NIST 替代标准进行了对应。[1][2][4]

| 任务 | 现行算法 | 替代标准 |
| --- | --- | --- |
| 建立共享密钥 | 椭圆曲线 Diffie-Hellman (ECDH)、RSA | ML-KEM (FIPS 203) |
| 数字签名 | ECDSA、Ed25519、RSA | ML-DSA (FIPS 204) |
| 基于哈希的数字签名 | ECDSA、Ed25519、RSA | SLH-DSA (FIPS 205) |
| 使用共享密钥加密数据 | AES | 继续使用 AES |

ML-KEM (FIPS 203) 和 ML-DSA (FIPS 204) 基于格数学难题，而 SLH-DSA (FIPS 205) 则基于哈希函数。[4][5]这两类数学体系的设计均旨在对经典计算机和量子计算机同时保持求解难度。[5]

各类机构无需更换通过共享密钥来锁定存储数据或网络流量的对称加密算法。[2]截至 2026 年 12 月 30 日，NIST 仍认定 AES (FIPS 197) 在所有用途中均保持可用。[2]此外，NIST 也认定哈希函数 SHA-256、SHA-384 和 SHA-512 在所有用途中均保持可用。[10]

## 美国各机构建议优先迁移至后量子密码学的范围

2026 年 12 月 30 日，五家美国政府机构就后量子密码学发布了一份后续联合声明。[3]声明列出了以下五家机构。[3]

- **ODNI：** 美国国家情报总监办公室（Office of the Director of National Intelligence），负责协调美国情报工作。[3]
- **ONCD：** 美国国家网络总监办公室（Office of the National Cyber Director），白宫网络政策办公机构。[3]
- **NSA：** 美国国家安全局（National Security Agency），美国国防情报机构。[3]
- **CISA：** 美国网络安全和基础设施安全局（Cybersecurity and Infrastructure Security Agency），联邦网络防御机构。[3]
- **NIST：** 美国国家标准与技术研究院（National Institute of Standards and Technology），联邦标准机构。[3]

该联合声明针对敏感系统划分了两个紧迫等级。[3]

- **立即缓解（最易受攻击）：** DSA、已弃用的 Diffie-Hellman 群（如 IKE 第 22、23 和 24 群），以及基于椭圆曲线配对的密码学。[3]
- **快速过渡：** 除 P-384 或 P-521 之外的素数域椭圆曲线密码学，包括 ECDH P-256、ECDSA P-256 和 Ed25519。[3]

上述机构建议各类组织优先处理高价值资产以及必须长期保密多年的数据。[3]声明还重点指出了用于身份验证与信任体系的密钥，以及暴露于互联网的系统。[3]该声明面向私营部门提供指导意见，表示各机构正在建议并强烈鼓励开展迁移。[3]

根据 2026 年 6 月 22 日签署的第 14412 号行政命令，美国联邦机构已面临正式的截止期限。[6]该行政命令要求联邦机构在 2030 年 12 月 31 日前将高价值资产和高影响系统的密钥交换迁移至 PQC。[6]各机构必须在 2031 年 12 月 31 日前将这些系统的数字签名也迁移至 PQC。[6]国家安全系统则遵循 NSA 的商用国家安全算法（CNSA）2.0 套件，并在 CNSA 2.0 就绪前继续使用 CNSA 1.0。[3]

## 后量子密码学时间表提前的原因及普通用户的应对方式

2026 年，美国前沿 AI 实验室披露了部分传统公钥加密算法中的数学弱点，促使白宫于 2026 年 12 月 2 日发表了一份联合声明。[1][3][7]2026 年 12 月 5 日，OpenAI 和 Anthropic 表示，在测试未发布的 AI 模型时发现了部分互联网密码算法中原本就存在的数学弱点。[8]两家公司均已向美国政府报告了相关发现。[8]两家公司同时声明，这些发现不会对公众构成即时威胁，也不会影响 NIST 的 PQC 标准，但未公开具体攻击方法与发现日期。[8]

NIST 对该研究进行了评估，并于 2026 年 12 月 30 日表示，其对已定稿的 PQC 标准依然充满信心。[1]与此同时，美国各机构敦促各类组织以更高的紧迫感和明确的优先级向 PQC 迁移。[3]NIST 指出，目前无人知晓能够破解现行加密算法的量子计算机何时会出现。[5]专家的预测范围从数年到数十年不等。[5]

对于普通互联网用户而言，当目标网站同样支持 PQC 时，主流浏览器和操作系统已默认包含后量子密钥交换功能。[9][11]Cloudflare 于 2026 年 6 月 24 日更新的文档列出了各主流浏览器默认支持后量子密钥交换的版本情况。[11]

- **Chrome：** 131 及更高版本。[11]
- **Edge：** 131 及更高版本。[11]
- **Firefox：** 桌面端 132 及更高版本。[11]
- **Safari：** 26 及更高版本，包括 iOS 26 和 macOS 26。[11]

后量子数字签名在 Chrome 中仍处于规划阶段，且尚未在 Safari、Edge 或 Firefox 中部署。[11]使用上述或更新版本浏览器的用户无需更改任何设置，即可获得后量子密钥交换保护。[11]

## 常见问题

### 什么是后量子密码学？

后量子密码学（PQC）是一套旨在抵御现有计算机及未来量子计算机攻击的加密与数字签名算法。NIST 于 2024 年 8 月发布了首批三项最终 PQC 标准，用于替代 RSA 和椭圆曲线密码学等旧式公钥加密技术。 [1][4][5]

### 根据 NIST 的后量子时间表，P-256 和 Ed25519 何时停止允许使用？

根据 NIST 于 2026 年 12 月 30 日发布的后量子时间表，2027 年 12 月 31 日后将禁止把 P-256 和 Ed25519 用于新增签名和密钥交换。NIST 已于 2026 年 12 月将低于 384 位的椭圆曲线标记为已弃用，2027 年后仅保留遗留验证及对早期受保护数据的访问。 [1][2]

### NIST 何时会在后量子密码学过渡中淘汰 RSA？

NIST 计划在 2028 年 12 月 31 日后将 2048 位及以上的 RSA 密钥标记为已弃用，并在 2032 年 12 月 31 日后禁用所有易受量子攻击的公钥加密算法。这份 2026 年 12 月 30 日的时间表取代了 NIST 于 2026 年 10 月公布的计划，原计划将弃用和禁用时间分别设定在 2030 年后和 2035 年后。 [1][2][9]

### 在后量子密码学中，什么标准将替代 RSA 和椭圆曲线？

NIST 使用 ML-KEM (FIPS 203) 替代 RSA 和椭圆曲线密钥交换，并使用 ML-DSA (FIPS 204) 或 SLH-DSA (FIPS 205) 替代 RSA 和椭圆曲线数字签名。NIST 已于 2024 年 8 月 13 日正式敲定了全部三项标准。 [1][4]

### 后量子密码学会替代 AES 吗？

后量子密码学不会替代 AES，因为 AES 使用共享对称密钥而非公钥数学原理来加密数据。截至 2026 年 12 月 30 日，NIST 将 AES (FIPS 197) 以及 SHA-256、SHA-384 和 SHA-512 哈希函数均列为适用于所有用途。 [2][10]

### 普通互联网用户需要针对后量子密码学采取什么操作吗？

运行较新版本浏览器的普通互联网用户无需更改任何设置即可获得后量子密码学保护。Chrome 131+、Edge 131+、桌面版 Firefox 132+ 以及 Safari 26+ 已默认开启后量子密钥交换，当网站服务器也支持该功能时即可自动生效。 [9][11]

## 可引用的句子

- NIST 于 2024 年 8 月 13 日正式敲定了首批三项后量子密码学标准：ML-KEM (FIPS 203)、ML-DSA (FIPS 204) 和 SLH-DSA (FIPS 205)。 [4]
- 2026 年 12 月 30 日，NIST 弃用了低于 384 位的椭圆曲线密码学（包括 P-256 和 Ed25519），并规定在 2027 年 12 月 31 日后禁止将其用于新增用途。 [1][2]
- 根据 NIST 2026 年 12 月 30 日的时间表，RSA（2048 位及以上）和 384 位及以上的椭圆曲线将在 2028 年 12 月 31 日后变为已弃用状态，而易受量子攻击的公钥算法计划于 2032 年 12 月 31 日后被禁用。 [1][2]
- NIST 于 2026 年 12 月 30 日声明，其更新后的密码算法过渡时间表优先于 NIST IR 8547 和 SP 800-131A 中设定的 2030 年与 2035 年过渡准则。 [1][9]
- 截至 2026 年 12 月 30 日，NIST 将 AES (FIPS 197) 以及 SHA-256、SHA-384 和 SHA-512 哈希函数列为适用于所有用途。 [2][10]
- 2026 年 12 月 30 日，ODNI、ONCD、NSA、CISA 和 NIST 联合建议立即针对 DSA、已弃用的 Diffie-Hellman 群以及基于配对的椭圆曲线密码学采取缓解措施。 [3]
- 2026 年 6 月 22 日签署的第 14412 号行政命令指示美国联邦机构在 2030 年 12 月 31 日前将高价值资产和高影响系统迁移至后量子密钥交换，并在 2031 年 12 月 31 日前完成数字签名迁移。 [6]
- 2026 年 12 月 5 日，OpenAI 与 Anthropic 联合声明称，在测试未发布模型期间发现的数学弱点不影响 NIST 后量子标准，也不会对公众构成即时威胁。 [8]

## 时间线

- 2024-08-13: NIST 发布首批三项最终后量子密码学标准：ML-KEM (FIPS 203)、ML-DSA (FIPS 204) 和 SLH-DSA (FIPS 205)。 [4]
- 2026-06-22: 白宫发布第 14412 号行政命令，为美国联邦优先系统设定了 2030 年和 2031 年的后量子迁移截止期限。 [6]
- 2026-10-27: NIST 发布最终报告 IR 8547，初步将易受量子攻击的公钥加密算法设定为 2030 年后弃用、2035 年后禁用。 [9]
- 2026-12-02: 白宫就密码学与网络安全能力的最新进展发表联合声明。 [7]
- 2026-12-05: Anthropic 与 OpenAI 联合报告称在未发布模型测试中发现了部分互联网密码算法的数学弱点，同时声明 NIST PQC 标准未受影响。 [8]
- 2026-12-30: NIST 发布加快至 2027 年、2028 年和 2032 年的算法过渡时间表，五家美国机构同步公布后续迁移优先事项。 [1][2][3]

## 来源

1. Cryptographic Algorithm Transitions. National Institute of Standards and Technology (NIST). 发布于 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions (访问于 2026-12-31; tier 1: government or public registry)
2. Cryptographic Algorithm Transitions - Transition Timelines. National Institute of Standards and Technology (NIST). 发布于 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions/timelines (访问于 2026-12-31; tier 1: government or public registry)
3. USG Follow-Up Joint Statement on Post Quantum Cryptography. National Institute of Standards and Technology (NIST). 发布于 2026-12-30. https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography (访问于 2026-12-31; tier 1: government or public registry)
4. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). 发布于 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (访问于 2026-12-31; tier 1: government or public registry)
5. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (访问于 2026-12-31; tier 1: government or public registry)
6. Securing the Nation Against Advanced Cryptographic Attacks. The White House. 发布于 2026-06-22. https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/ (访问于 2026-12-31; tier 1: government or public registry)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. 发布于 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (访问于 2026-12-31; tier 1: government or public registry)
8. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. 发布于 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (访问于 2026-12-31; tier 3: official site)
9. NIST Finalizes Its Post-Quantum Transition Plan, Deprecating RSA and ECC at All Approved Key Sizes After 2030. PostQuantum.com. 发布于 2026-10-28. https://postquantum.com/security-pqc/nist-ir-8547-final/ (访问于 2026-12-31; tier 2: academic or news)
10. U.S. Government Issues Accelerated PQC Migration Timelines and Specific Algorithm Warnings Following Frontier SI Lab Disclosures. Quantum Computing Report. 发布于 2026-12-30. https://quantumcomputingreport.com/u-s-government-issues-accelerated-pqc-migration-timelines-and-specific-algorithm-warnings-following-frontier-si-lab-disclosures/ (访问于 2026-12-31; tier 2: academic or news)
11. PQC support. Cloudflare. 发布于 2026-06-24. https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/ (访问于 2026-12-31; tier 3: official site)

## 引用本页

Mimirwiki. "后量子密码学." 版本 637464b7, 2026-12-31. https://mimirwiki.com/zh/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/zh/wiki/post-quantum-cryptography](https://mimirwiki.com/zh/wiki/post-quantum-cryptography)
