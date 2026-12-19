---
title: "先收集后解密（Harvest now, decrypt later）"
subtitle: "推动即时后量子密码迁移的长期网络安全威胁模型"
canonical_url: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later
language: zh
page_class: concept
revision_sha256: 59368d9e4f8a945ba9329f8063cb1223aef2b80d406fa2378bfb399b29d7d200
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later.md
  txt: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later.txt
  json: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later.json
  jsonld: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later.jsonld
translations:
  en: https://mimirwiki.com/wiki/harvest-now-decrypt-later
  ko: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later
  ja: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later
  es: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later
  de: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later
  fr: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later
  pt: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later
  ru: https://mimirwiki.com/ru/wiki/harvest-now-decrypt-later
  it: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later
  hi: https://mimirwiki.com/hi/wiki/harvest-now-decrypt-later
  ar: https://mimirwiki.com/ar/wiki/harvest-now-decrypt-later
---

> Canonical page: [https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later](https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later)

# 先收集后解密（Harvest now, decrypt later）

> 与需要立即破解加密的攻击不同，HNDL 只需要截获或窃取数据、廉价存储和耐心，因此健康记录、国家机密和知识产权等长期敏感信息今天就面临风险。NIST IR 8547（2026年10月）将 HNDL 列为美国联邦机构面临严格后量子迁移期限（密钥建立为2030年12月31日，数字签名为2031年12月31日）的核心原因之一；2026年12月关于 Cloudflare 遭入侵的传言仍未得到证实。

先收集后解密（Harvest now, decrypt later，HNDL），也称先存储后解密（store now, decrypt later，SNDL）或追溯解密（retrospective decryption），是一种网络安全威胁模型：攻击者现在收集加密数据并保存，待足够强大的解密技术（例如具备密码分析能力的量子计算机）出现后再进行解密。

**别名:** HNDL, 先存储后解密（Store now, decrypt later）, SNDL, 追溯解密（Retrospective decryption）

## 关键事实

- **替代名称:** 先存储后解密（SNDL），追溯解密（retrospective decryption） [1]
- **NIST 后量子密码标准:** FIPS 203（ML-KEM）、FIPS 204（ML-DSA）、FIPS 205（SLH-DSA） [6]
- **美国联邦期限:** 密钥建立：2030年12月31日；数字签名：2031年12月31日；总体目标：2035年 [6]
- **纽约州公用事业目标:** 关键系统后量子方案的目标日期为2027年3月15日 [2]
- **Cloudflare 状态（2026年12月）:** 73%的人类流量已采用后量子加密；2027年完整套件目标；否认遭入侵 [5]

## 事实摘要

- **类别:** 长期密码学威胁模型 [1]
- **别名:** HNDL、SNDL、追溯解密 [1]
- **主要目标:** 保护长期机密的公钥加密流量 [1]
- **主要防御:** 后量子密码学（PQC）密钥协商 [4]
- **关键美国指南:** NIST IR 8547（2026年10月）；NSA 通告（2026年12月2日） [6]
- **未经证实:** 实际量子解密的时间点 [1]

## 威胁模型的运作方式

HNDL 攻击在今天无需量子计算机。攻击者只需要能够访问加密网络流量或被盗密文、低成本存储，以及等待未来解密技术突破的耐心（通常被称为 Q-Day）。[1] 因此，核心风险问题并不严格取决于量子解密何时到来，而在于今天传输或归档的数据在那时是否仍然敏感。[1]

NIST IR 8547 指出，用于在公共网络上建立共享密钥的公钥算法，易受未来具备密码分析能力的量子计算机运行 Shor 算法的攻击。[6] 由于医疗记录、国家机密、知识产权和长期凭证可能数十年保持价值，保护这些数据需要在攻击者解密已存储的截获数据之前迁移至后量子密码学（PQC）。[1][6]

## 过渡标准与监管期限

2024年，NIST 最终确定了首批三项后量子密码标准：FIPS 203（ML-KEM，用于密钥封装）、FIPS 204（ML-DSA，用于数字签名）和 FIPS 205（SLH-DSA，用于无状态基于哈希的签名）。[3][6] 由于历史上的密码迁移需要10至20年才能完成，NIST IR 8547（2026年10月）敦促立即开展密码清单盘点并尽早部署。[6]

| 机构 / 指令 | 里程碑 / 期限 | 范围 |
| --- | --- | --- |
| NSM-10（美国联邦） | 2035年 | 美国联邦整体迁移至 PQC [6] |
| EO 14412 / OMB M-26-15 | 2030年12月31日 | 最敏感系统的密钥建立 [6] |
| EO 14412 / OMB M-26-15 | 2031年12月31日 | 最敏感系统的数字签名 [6] |
| 纽约州 PSC 命令（2026年12月11日） | 2027年3月15日 | 纽约州电力、燃气和蒸汽公用事业公司最关键系统的目标 [2] |
| Cloudflare 路线图 | 2027年（由2029年提前） | 产品套件的全面后量子覆盖 [4][5] |

## 2026年12月的进展与未经证实的传言

2026年12月，随着一系列研究公告、政府通告和病毒式传播的社交媒体说法出现，公众关注度急剧上升。[2][5][7] 区分已验证的密码学状况与猜测至关重要：

- **理论格密码研究（2026年11月30日）：** Anthropic 发表了四篇附带 Lean 形式化验证的数学论文，提出了与 Module-LWE 和 Module-SIS 相关的理论量子策略。Cloudflare 于12月1日发布的密码学评估强调，这项工作纯属理论性质，并不会损害已部署的 ML-KEM 或 ML-DSA 系统。[5]
- **政府通告（2026年12月2日和12月11日）：** NSA 建议国家安全系统的运营方和供应商立即加速 PQC 迁移，而 CISA 和国家网络总监办公室指出，AI 的进展并不意味着会立即造成运营层面的突破。[1][2][7] 12月11日，纽约州公用事业委员会（New York Public Service Commission）责令关键公用事业公司审查 NSA 通告，并参照 NIST IR 8547 起草 PQC 方案。[2]
- **Cloudflare 遭入侵传言（2026年12月8日至9日）：** X 平台上的加密货币账号声称 Cloudflare 遭到入侵，起因是讽刺 CEO Matthew Prince 关于 AI 与密码学的警告。Cloudflare 否认发生任何入侵，称“我们运营正常”（“We are operating normally”），CFO Thomas Seifert 表示“我们未遭入侵”（“We have not been compromised”）。不过，其股价在12月9日下跌了7%。[7]

## 今天已部署的实际防御措施

针对 HNDL 的主要技术防御，是在敏感数据穿越不可信网络之前，在 TLS 连接中部署后量子密钥协商，通常采用将经典算法与后量子算法相结合的混合模式。[1][4] Cloudflare 于2026年12月1日报告称，其网络上73%的人类流量已采用后量子加密，并于2026年12月18日更新了其 SSL/TLS 后量子文档。[4][5]

管理长期记录的组织通常从密码清单盘点、按风险排序的迁移计划，以及在遗留设备无法立即升级时采取补偿性控制措施入手，这在 NIST IR 8547 和纽约州 PSC 公用事业命令中均有规定。[2][6] 实际量子解密的时间线仍不确定，而这些技术来源并未确定2026年12月17日维基百科浏览量激增的具体触发原因。

## 常见问题

### HNDL 与一般的后量子密码学（PQC）有何不同？

HNDL 是一种威胁模型，指现在窃取加密数据、待将来再行解密；PQC 则是一类抗量子算法（例如 ML-KEM 和 ML-DSA），旨在抵御这种威胁以及未来的量子攻击。 [1][6]

### Anthropic 2026年11月30日发表的论文是否破解了已部署的加密？

没有。Cloudflare 于12月1日发布的密码学评估指出，这些论文是针对格问题（Module-LWE 和 Module-SIS）的纯理论研究，不影响已部署密码系统的安全性。 [5]

### 2026年12月 Cloudflare 是否遭到入侵？

目前没有经证实的可靠入侵事件。Cloudflare 于12月8日公开否认了 X 平台上的病毒式传言，CFO Thomas Seifert 在12月9日的巴克莱（Barclays）会议上重申，Cloudflare 未遭入侵。 [7]

### 既然实际量子解密没有确定的时间，为什么要关注2030年和2031年的期限？

因为历史上的密码迁移需要10至20年，而今天收集的长期加密数据，在解密技术成熟时仍可能保持敏感。 [1][6]

## 可引用的句子

- 先收集后解密（HNDL），也称先存储后解密（SNDL）或追溯解密，指现在存储加密数据，待未来的解密能力成熟后再进行解密。 [1]
- NIST IR 8547（2026年10月）将 HNDL 列为推动 PQC 迁移的主要动因，并将 FIPS 203（ML-KEM）、FIPS 204（ML-DSA）和 FIPS 205（SLH-DSA）列为首批三项 PQC 标准。 [6]
- 根据 EO 14412 和 OMB M-26-15，美国最敏感的联邦系统须在2030年12月31日前采用 PQC 进行密钥建立，并在2031年12月31日前采用数字签名，而 NSM-10 将2035年保留为整体目标。 [6]
- 2026年12月1日，Cloudflare 将 Anthropic 2026年11月30日的格密码学论文描述为纯理论性质，并报告称其网络上73%的人类流量已采用后量子加密。 [5]
- 2026年12月3日，Cloudflare 将其完整后量子路线图的目标由2029年提前至2027年。 [4][5]
- 2026年12月11日，纽约州公用事业委员会责令关键电力、燃气和蒸汽公用事业公司审查2026年12月2日的 NSA 通告，并以2027年3月15日为目标，在其最关键系统上采用 PQC。 [2]
- Cloudflare 否认了2026年12月8日在社交媒体上疯传的入侵指控，称其运营正常，并未遭入侵。 [7]

## 时间线

- 2024-08-13: NIST 发布其首批最终确定的后量子密码标准概览。 [3]
- 2026-10-21: NIST IR 8547 发布，列出联邦 PQC 过渡期限（2030年、2031年、2035年）。 [6]
- 2026-11-30: Anthropic 发表四篇关于基于格的密码学的理论数学论文。 [5]
- 2026-12-01: Cloudflare 发布评估，确认已部署的 PQC 仍然安全（73%的人类流量已采用后量子加密）。 [5]
- 2026-12-02: NSA 发布通告，敦促立即加速 PQC 迁移。 [2][7]
- 2026-12-03: Cloudflare 将其完整套件的后量子目标由2029年提前至2027年。 [5]
- 2026-12-08: 加密货币账号散布未经证实的 Cloudflare 入侵传言，Cloudflare 对此予以否认。 [7]
- 2026-12-11: 纽约州 PSC 发布 PQC 命令，以2027年3月15日为关键公用事业系统的目标日期。 [2]

## 来源

1. What Is A Harvest Now Decrypt Later Attack?. IBM Think. 发布于 2026-12-10. https://www.ibm.com/think/topics/harvest-now-decrypt-later (访问于 2026-12-18; tier 3: official site)
2. Order Directing Critical Utilities to Take Appropriate Actions in Response to Recent and Ongoing Developments in Cryptography. New York State Public Service Commission. 发布于 2026-12-11. https://content.govdelivery.com/attachments/NYSDPSPO/2026/12/11/file_attachments/3894671/pr%2026115%20PSC%20Order%20Regarding%20Cybersecurity%20and%20AI%20Developments%20in%20Cryptography.pdf (访问于 2026-12-18; tier 2: academic or news)
3. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). 发布于 2024-08-13. https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (访问于 2026-12-18; tier 1: government or public registry)
4. Post-quantum cryptography (PQC) - Cloudflare SSL/TLS docs. Cloudflare. 发布于 2026-12-18. https://developers.cloudflare.com/ssl/post-quantum-cryptography/ (访问于 2026-12-18; tier 3: official site)
5. Post-quantum cryptography is still safe. Cloudflare Blog. 发布于 2026-12-01. https://blog.cloudflare.com/pq-is-still-safe/ (访问于 2026-12-18; tier 3: official site)
6. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). 发布于 2026-10-21. https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf (访问于 2026-12-18; tier 1: government or public registry)
7. Cloudflare denies it has been hacked after cryptobros spread rumors online. TechRadar. 发布于 2026-12-11. https://www.techradar.com/pro/ai-has-many-scaremongers-and-naysayers-but-i-didnt-have-cryptobros-spreading-cloudflare-hack-rumors-on-my-bingo-card-for-2026 (访问于 2026-12-18; tier 2: academic or news)

## 引用本页

Mimirwiki. "先收集后解密（Harvest now, decrypt later）." 版本 59368d9e, 2026-12-18. https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later
---

Canonical page: [https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later](https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later)
