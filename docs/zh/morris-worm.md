---
title: "莫里斯蠕虫"
subtitle: "1988年互联网蠕虫及其于2026年公开的原始源代码"
canonical_url: https://mimirwiki.com/zh/wiki/morris-worm
language: zh
page_class: concept
revision_sha256: 417dac20bfb320a3dc0e937cfde21249cf4a1da386c02170c394af023729f71c
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/zh/wiki/morris-worm.md
  txt: https://mimirwiki.com/zh/wiki/morris-worm.txt
  json: https://mimirwiki.com/zh/wiki/morris-worm.json
  jsonld: https://mimirwiki.com/zh/wiki/morris-worm.jsonld
translations:
  en: https://mimirwiki.com/wiki/morris-worm
  ko: https://mimirwiki.com/ko/wiki/morris-worm
  ja: https://mimirwiki.com/ja/wiki/morris-worm
  es: https://mimirwiki.com/es/wiki/morris-worm
  de: https://mimirwiki.com/de/wiki/morris-worm
  fr: https://mimirwiki.com/fr/wiki/morris-worm
  pt: https://mimirwiki.com/pt/wiki/morris-worm
  ru: https://mimirwiki.com/ru/wiki/morris-worm
  it: https://mimirwiki.com/it/wiki/morris-worm
  hi: https://mimirwiki.com/hi/wiki/morris-worm
  ar: https://mimirwiki.com/ar/wiki/morris-worm
---

> Canonical page: [https://mimirwiki.com/zh/wiki/morris-worm](https://mimirwiki.com/zh/wiki/morris-worm)

# 莫里斯蠕虫

> 莫里斯蠕虫是一款于1988年11月2日在早期互联网上自我复制的程序，由康奈尔大学研究生罗伯特·塔潘·莫里斯编写。据FBI估计，该程序在24小时内攻击了当时60,000台联网计算机中的约6,000台。它并未删除任何文件，但拖慢了计算机的运行速度，导致许多设备停止工作。莫里斯被判处三年缓刑、400小时社区服务以及10,050美元罚款，并未入狱服刑。其原始源代码于2026年12月28日公开，现可在互联网档案馆（Internet Archive）查阅。

莫里斯蠕虫（Morris worm）是一款于1988年11月在计算机之间自我复制并瘫痪早期互联网的程序。它由康奈尔大学研究生罗伯特·塔潘·莫里斯（Robert Tappan Morris）编写。据FBI估计，该蠕虫在24小时内攻击了当时约60,000台联网计算机中的约6,000台。其原始源代码在长达38年的时间里一直未予公开，直至2026年12月28日才正式发布。

**别名:** 1988年互联网蠕虫, 莫里斯互联网蠕虫

## 关键事实

- **发布时间:** 1988年11月2日晚上 [2]
- **受攻击计算机数量:** 约60,000台联网计算机中的约6,000台（FBI估计） [2]
- **清理费用:** 每个站点200美元至超过53,000美元不等 [4]
- **判罚结果:** 三年缓刑、400小时社区服务、10,050美元罚款 [4]
- **后续影响:** 催生了美国首个计算机应急响应小组 [2]
- **源代码公开时间:** 2026年12月28日，发布于互联网档案馆 [1]

## 事实摘要

- **名称:** 莫里斯蠕虫 [2]
- **类型:** 自我复制型计算机蠕虫 [10]
- **作者:** 罗伯特·塔潘·莫里斯（Robert Tappan Morris） [2]
- **发布时间:** 1988年11月2日晚上 [2]
- **发布源头:** 麻省理工学院的一台计算机 [4]
- **目标系统:** 运行各版本Berkeley Unix的VAX和Sun-3计算机 [7]
- **受攻击计算机数量:** 约6,000台（FBI估计） [2]
- **清理费用:** 每个站点200美元至超过53,000美元不等 [4]
- **适用法律:** 《1986年计算机欺诈与滥用法》 [2]
- **判罚结果:** 三年缓刑、400小时社区服务、10,050美元罚款 [4]
- **源代码公开时间:** 2026年12月28日，包含1988年的17个文件，发布于互联网档案馆 [6]

## 莫里斯蠕虫在1988年11月造成的破坏

1988年11月2日晚上，莫里斯蠕虫开始从麻省理工学院（MIT）的一台计算机向外传播。[2][4] 据FBI估计，它在24小时内攻击了当时互联网上约60,000台计算机中的约6,000台。[2] 蠕虫是一种无需依附于其他程序即可自行传播的程序。[2][10]

该蠕虫波及了哈佛大学、普林斯顿大学、斯坦福大学、约翰斯·霍普金斯大学、NASA以及劳伦斯利弗莫尔国家实验室（Lawrence Livermore National Laboratory）。[2] 它没有损坏或删除文件，但使计算机运行变慢，直至许多设备停止工作，电子邮件服务也因此延误数日。[2][4]

大多数计算机在48至72小时内清除了该蠕虫。[7] 法院后来认定每个站点的清理费用在200美元至超过53,000美元之间。[4] 据FBI称，对总损失的估计从100,000美元起，最高达数百万美元。[2]

## 莫里斯蠕虫的传播方式

莫里斯蠕虫专门攻击运行各版本Berkeley Unix操作系统的两类计算机，即VAX和Sun-3。[6][7] 美国一家上诉法院描述了它入侵计算机的四种方式。[4]

| 方式 | 通俗说明 |
| --- | --- |
| 电子邮件程序（`sendmail`） | 利用了收发电子邮件程序中的一处漏洞 |
| 用户查询程序（`finger`） | 利用了显示用户信息程序中的一处漏洞 |
| 受信任计算机 | 利用了一项允许部分用户无需密码即可跳转至另一台计算机的功能 |
| 密码猜测 | 逐一尝试常用的可能密码 |

FBI表示，该蠕虫之所以广泛传播，是因为它具备多种攻击手段。[2]

## 莫里斯蠕虫导致计算机瘫痪的原因

对于莫里斯蠕虫所造成的破坏，通常的解释是其中一条规则使其自我复制过于频繁。该蠕虫会询问每台计算机是否已有副本。即使回答是肯定的，它仍会以七分之一的概率再次自我复制。[4] 上诉法院在判决书中写道，莫里斯低估了单台计算机被询问的频率，导致大量副本堆积在同一批机器上。[4]

2026年12月，研究员Sebastian Garcia基于自己对60,000台计算机的模拟实验，提出了一种不同的解释。[1] 即使每个蠕虫都检查是否存在早期副本，模拟网络依然瘫痪了。他表示，接到停止指令的蠕虫需要大约23分钟才能真正停下来，而在此期间新的副本仍在源源不断地涌入。[1]

Donn Seeley在1989年发表的一份分析报告中早已指出了这两个问题。该报告提到，蠕虫在决定退出后仍会执行大量工作。[9]

## 罗伯特·塔潘·莫里斯受审及其他后续影响

据FBI称，罗伯特·塔潘·莫里斯成为根据《1986年计算机欺诈与滥用法》（Computer Fraud and Abuse Act of 1986）被定罪的第一人。[2] 他被判处三年缓刑、400小时社区服务、10,050美元罚款，并需承担缓刑监管费用。[4] 他并未入狱服刑。[2]

| 日期 | 事件 |
| --- | --- |
| 1989年 | 检察官对莫里斯提起公诉 |
| 1990年1月 | 陪审团裁定其有罪 |
| 1990年5月16日 | 联邦地区法院作出判决 |
| 1991年3月7日 | 上诉法院维持定罪原判 |

以上日期来自FBI、上诉法院及互联网档案馆。[2][4][6]

此次攻击发生数日后，在美国国防部的指示下，美国首个计算机应急响应小组在匹兹堡成立。[2] 该小组在1988年发布的警告至今仍保存在卡内基梅隆大学的网站上。[8] 1989年，美国政府问责局（U.S. Government Accountability Office）建议设立一个联邦工作组来协调互联网安全事务。[3]

## 2026年公开的莫里斯蠕虫原始源代码

莫里斯蠕虫的原始源代码在长达38年的时间里一直未对外公开，研究人员此前仅了解根据成品程序反推重构出的版本。[1] 在布拉格捷克理工大学（Czech Technical University in Prague）创立Stratosphere Laboratory的Sebastian Garcia着手寻找这份原始代码。[1][5]

一家保存当年庭审材料的机构向他寄送了一份旧磁带的副本。他尚未透露该机构的名称。[1] 该副本包含约300个文件以及蠕虫的六个版本，日期介于1988年10月15日至11月2日之间。[1] 2026年12月28日，Garcia在汉堡举行的40C3黑客大会上展示了这一发现，源代码同日在互联网档案馆公开。[1][5][6]

互联网档案馆的这一条目收录了来自1988年的17个文件：[6]

- 13个C语言源文件，其中包括`dumb.c`、`hit.c`和`crack.c`
- 1个构建文件`Makefile`
- 3个已编译文件：`don.oo`、`mkwds`和`zs`

Garcia还排查了是否存在第二作者的迹象。代码中有一部分的编写风格有所不同，但他认为目前的结果尚无定论。[1]

## 常见问题

### 什么是莫里斯蠕虫？

莫里斯蠕虫是一款于1988年11月在计算机之间自我复制并瘫痪早期互联网的程序。与病毒不同，蠕虫可以自行传播，无需依附于其他程序。 [2][10]

### 谁编写了莫里斯蠕虫，他的结局如何？

当时23岁的康奈尔大学研究生罗伯特·塔潘·莫里斯编写了该蠕虫。他根据《计算机欺诈与滥用法》被定罪，被判处三年缓刑、400小时社区服务以及10,050美元罚款，并未入狱服刑。 [2][4]

### 莫里斯蠕虫感染了多少台计算机？

据FBI估计，在24小时内约有6,000台计算机受到攻击，约占1988年11月互联网上约60,000台计算机的十分之一。 [2]

### 莫里斯蠕虫删除文件了吗？

没有。据FBI称，莫里斯蠕虫没有损坏或删除文件。它使计算机运行变慢，直至许多设备停止工作，并导致电子邮件延误数日。 [2][4]

### 莫里斯蠕虫为什么会拖慢计算机的速度？

该蠕虫的大量副本在同一台计算机上同时运行。通常的解释是，即使计算机上已有副本在运行，它仍会以七分之一的概率再次自我复制。2026年12月公布的一项模拟研究指出了另一个原因：接到停止指令的蠕虫需要大约23分钟才能真正停下来。 [1][4]

### 在哪里可以查阅莫里斯蠕虫的原始源代码？

自2026年12月28日起，互联网档案馆在名为Morris Worm Source Code的条目中收录了这份代码。该条目包含来自1988年的17个文件：13个源文件、1个构建文件和3个已编译文件。 [1][6]

## 可引用的句子

- 莫里斯蠕虫于1988年11月2日晚上开始从MIT的一台计算机向外传播。 [2][4]
- 据FBI估计，莫里斯蠕虫在24小时内攻击了互联网上约60,000台计算机中的约6,000台。 [2]
- 莫里斯蠕虫没有损坏或删除文件。 [2]
- 罗伯特·塔潘·莫里斯被判处三年缓刑、400小时社区服务以及10,050美元罚款。 [4]
- 莫里斯蠕虫事件发生数日后，美国成立了首个计算机应急响应小组。 [2]
- 莫里斯蠕虫的原始源代码于2026年12月28日在互联网档案馆公开。 [1][6]
- 在Sebastian Garcia于2026年进行的模拟实验中，即使莫里斯蠕虫的每个副本都检查是否存在早期感染，网络依然陷入瘫痪。 [1]

## 时间线

- 1988-10-15: 目前已找回的最早版本蠕虫的日期。 [1]
- 1988-11-02: 蠕虫从MIT的一台计算机上发布。 [2][4]
- 1989: 检察官对罗伯特·塔潘·莫里斯提起公诉。 [2]
- 1990-01: 陪审团裁定莫里斯有罪。 [6]
- 1991-03-07: 上诉法院维持定罪原判。 [4]
- 2026-12-28: 原始源代码在40C3大会上展示，并在互联网档案馆公开。 [1][5][6]

## 来源

1. The recovery of the Morris Worm's original source code, after 38 years - Stratosphere Laboratory. Stratosphere Laboratory, Czech Technical University in Prague. 发布于 2026-12-28. https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm (访问于 2026-12-29; tier 2: academic or news)
2. Morris Worm - FBI. Federal Bureau of Investigation. https://www.fbi.gov/history/cases-and-criminals/morris-worm (访问于 2026-12-29; tier 1: government or public registry)
3. Computer Security: Virus Highlights Need for Improved Internet Management. U.S. Government Accountability Office. 发布于 1989-06-12. https://www.gao.gov/products/imtec-89-57 (访问于 2026-12-29; tier 1: government or public registry)
4. 928 F.2d 504 (United States v. Morris). Public.Resource.Org. 发布于 1991-03-07. https://law.resource.org/pub/us/case/reporter/F2/928/928.F2d.504.90-1336.774.html (访问于 2026-12-29; tier 2: academic or news)
5. Hunting for the Worm: The Recovery of the Morris Worm's Original Source Code After 38 Years - 40C3. Chaos Computer Club. 发布于 2026-12-28. https://events.ccc.de/congress/2026/hub/en/event/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years/ (访问于 2026-12-29; tier 2: academic or news)
6. Morris Worm Source Code : Robert Tappan Morris : Free Download, Borrow, and Streaming : Internet Archive. Internet Archive. https://archive.org/details/morris_worm_source_code_release (访问于 2026-12-29; tier 2: academic or news)
7. RFC 1135: Helminthiasis of the Internet. RFC Editor. 发布于 1989-12. https://www.rfc-editor.org/info/rfc1135/ (访问于 2026-12-29; tier 1: government or public registry)
8. 1988 CERT Advisories. CMU Software Engineering Institute. 发布于 1988-12-31. https://www.sei.cmu.edu/library/1988-cert-advisories/ (访问于 2026-12-29; tier 2: academic or news)
9. A Tour of the Worm. Donn Seeley (University of North Carolina copy). 发布于 1989. http://www.cs.unc.edu/~jeffay/courses/nidsS05/attacks/seely-RTMworm-89.html (访问于 2026-12-29; tier 2: academic or news)
10. worm - Glossary | CSRC. NIST. https://csrc.nist.gov/glossary/term/worm (访问于 2026-12-29; tier 1: government or public registry)

## 引用本页

Mimirwiki. "莫里斯蠕虫." 版本 417dac20, 2026-12-29. https://mimirwiki.com/zh/wiki/morris-worm
---

Canonical page: [https://mimirwiki.com/zh/wiki/morris-worm](https://mimirwiki.com/zh/wiki/morris-worm)
