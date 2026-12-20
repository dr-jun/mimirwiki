---
title: "NASA开放科学数据存储库"
subtitle: "NASA整合GeneLab和ALSDA的公开档案库，收录与航天飞行相关的生物和环境数据"
canonical_url: https://mimirwiki.com/zh/wiki/nasa-open-science-data-repository
language: zh
page_class: entity
revision_sha256: 669cc2745614b8acdaf37cc52583eac1e935b895f4ff3ced7e02bd00168a1c98
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/nasa-open-science-data-repository.md
  txt: https://mimirwiki.com/zh/wiki/nasa-open-science-data-repository.txt
  json: https://mimirwiki.com/zh/wiki/nasa-open-science-data-repository.json
  jsonld: https://mimirwiki.com/zh/wiki/nasa-open-science-data-repository.jsonld
translations:
  en: https://mimirwiki.com/wiki/nasa-open-science-data-repository
  ko: https://mimirwiki.com/ko/wiki/nasa-open-science-data-repository
  ja: https://mimirwiki.com/ja/wiki/nasa-open-science-data-repository
  es: https://mimirwiki.com/es/wiki/nasa-open-science-data-repository
  de: https://mimirwiki.com/de/wiki/nasa-open-science-data-repository
  fr: https://mimirwiki.com/fr/wiki/nasa-open-science-data-repository
  pt: https://mimirwiki.com/pt/wiki/nasa-open-science-data-repository
  ru: https://mimirwiki.com/ru/wiki/nasa-open-science-data-repository
  it: https://mimirwiki.com/it/wiki/nasa-open-science-data-repository
  hi: https://mimirwiki.com/hi/wiki/nasa-open-science-data-repository
  ar: https://mimirwiki.com/ar/wiki/nasa-open-science-data-repository
---

> Canonical page: [https://mimirwiki.com/zh/wiki/nasa-open-science-data-repository](https://mimirwiki.com/zh/wiki/nasa-open-science-data-repository)

# NASA开放科学数据存储库

> NASA开放科学数据存储库（OSDR）于2021年由GeneLab与艾姆斯生命科学数据档案库（ALSDA）整合而成，提供航天飞行和模拟太空环境实验的开放生物与环境数据。2026年12月14日，NASA另行启动总奖金为38万美元的“从数据到发现”挑战赛，征集利用现有OSDR数据研究航天员精准健康和太空作物的方案，提交截止日期为2027年2月23日。

NASA开放科学数据存储库（OSDR）是由美国国家航空航天局（NASA）生物与物理科学部管理的公开档案库，整合了GeneLab和艾姆斯生命科学数据档案库（ALSDA）。该库于2021年扩建，开放共享来自航天飞行和地面研究的组学、生理、成像及环境遥测数据。

**别名:** OSDR, NASA OSDR, GeneLab, ALSDA

## 关键事实

- **运营部门:** NASA生物与物理科学部（BPS） [3]
- **整合年份:** 2021年（GeneLab与ALSDA） [3]
- **访问政策:** 开放访问，AWS镜像数据的使用不受限制 [7]
- **近期挑战赛:** “从数据到发现”挑战赛（2026年12月14日） [1]
- **挑战赛总奖金:** 38万美元（方案提交截止日期为2027年2月23日） [2]

## 事实摘要

- **存储库名称:** NASA开放科学数据存储库（OSDR） [3]
- **管理机构:** NASA（艾姆斯研究中心／生物与物理科学部） [6]
- **整合的核心档案库:** GeneLab（组学数据）和ALSDA（生理数据） [3]
- **扩建年份:** 2021年 [3]
- **云端镜像:** AWS开放数据注册表（通过S3或命令行界面访问） [7]
- **许可（AWS开放数据注册表）:** 使用不受限制 [7]
- **进行中的挑战赛:** “从数据到发现”挑战赛（总奖金38万美元） [2]
- **方案提交截止日期:** 2027年2月23日 [2]

## NASA开放科学数据存储库的起源与结构

**NASA开放科学数据存储库（OSDR）**于**2021年**在NASA生物与物理科学部（BPS）管理下，以GeneLab为基础扩建，纳入**艾姆斯生命科学数据档案库（ALSDA）**。[3][6] 它与[NASA PUNCH](https://mimirwiki.com/zh/wiki/nasa-punch)和[NASA DART](https://mimirwiki.com/zh/wiki/nasa-dart)等NASA任务及公共科学项目共同构成NASA科学任务局开放数据基础设施的一部分。[6]

| 组成部分 | 主要数据范围 | 来源 |
| --- | --- | --- |
| **GeneLab** | 来自微生物、植物、果蝇、啮齿动物、人类细胞培养物和商业航天员的多组学数据，包括转录组学、宏基因组学、表观基因组学、蛋白质组学和代谢组学数据 | AWS开放数据注册表 [7] |
| **ALSDA** | 涵盖组织、器官和完整生物体的非人类生物表型、生理、行为、生物成像及视频数据，以及环境遥测数据 | NASA科学网站、AWS开放数据注册表 [3][7] |
| **配套工具与资源集合** | 可视化门户、BIOdata-API、RadLab、环境数据应用（Environmental Data Application）、SPLASH硬件数据库、NBISC生物组织样本库、SMCC微生物保藏库 | NASA科学网站 [3] |

## NASA开放科学数据存储库的访问方式、API与培训

OSDR使用统一的本体和元数据格式组织数据集，以便比较、合并和重新分析来自不同实验的研究数据。[1] 用户可通过OSDR的数据检索门户、提交门户和应用程序接口（API）访问数据集，也可通过S3或命令行界面（CLI）访问**AWS开放数据注册表**中的镜像。该注册表注明数据使用不受限制。[3][7]

为促进数据再利用，NASA组织**分析工作组（AWGs）**，提供免费、可按需学习的职业技能培训（生物信息学课程GL4U和面向太空生物学的机器学习课程），开展面向中学生的GeneLab项目（GeneLab for High Schools），并与欧洲航天局的载人和机器人探测数据档案库合作共享数据。[3] NASA科学任务局于2026年3月20日发布《2024财年科学数据存储库指标报告》（`NASA/SP-20260001965`，DOI `10.64631/FYSV7532`），其中跟踪记录了OSDR及NASA其他科学档案库的指标。[6]

## NASA“从数据到发现”挑战赛（2026年12月）

NASA于2026年12月14日宣布举办限时的**“从数据到发现”挑战赛（Data to Discovery Challenge）**。该赛事独立于长期运行的OSDR档案库，**总奖金为38万美元**，研究方案提交截止日期为**2027年2月23日**。[1][2] 挑战赛分三个阶段，面向职业生涯各阶段的研究人员，以及独立研究者和公民科学参与者。参赛者需挖掘和整合**现有**OSDR数据，产出可发表的新研究成果，为阿耳忒弥斯计划及未来的月球或火星任务提供参考。[1][2]

- **赛道A（精准健康）：** 寻找生物标志物、建立预测模型或确定防护干预靶点，以改进航天飞行期间的个体风险评估并增强航天员的适应能力。[1][2]
- **赛道B（太空作物）：** 从遗传、环境或系统层面获得新认识，以提高长时间任务中作物栽培的可靠性、作物营养价值或产量。[1][2]

## NASA开放科学数据存储库相关的待确认事项

截至2026年12月20日，“从数据到发现”挑战赛刚开始接收方案，提交期为2026年12月至2027年2月23日。[2] 获奖团队、基于竞赛分析成果发表的同行评审论文，以及相关成果是否会应用于实际运行的航天器健康保障或食品系统，均尚未确认。[1][2]

## 常见问题

### OSDR、GeneLab和ALSDA有何区别？

OSDR是NASA于2021年整合GeneLab和ALSDA后建立的统一存储库。GeneLab收录航天飞行相关的多组学数据，例如转录组学和蛋白质组学数据。ALSDA收录生理、表型、行为、成像和环境遥测数据。 [3][7]

### NASA的OSDR数据可以免费访问和再利用吗？

可以。OSDR提供开放的网页门户、API和AWS开放数据注册表镜像。镜像所列的数据许可明确规定，数据使用不受限制。 [3][7]

### NASA于2026年12月14日宣布的“从数据到发现”挑战赛是什么？

这是一项单独举办的限时竞赛，总奖金为38万美元，邀请研究人员和公民科学参与者分析现有OSDR数据。竞赛设精准健康和太空作物两个赛道，分别关注航天员的适应能力，以及作物栽培的可靠性、作物营养价值和产量。 [1][2]

### “从数据到发现”挑战赛的方案提交截止日期是什么时候？

根据“从数据到发现”挑战赛官方网站，方案提交截止日期为2027年2月23日。 [2]

## 可引用的句子

- NASA于2021年在GeneLab的基础上纳入艾姆斯生命科学数据档案库（ALSDA），扩建为OSDR。 [3]
- OSDR收录多模态空间生命科学数据，包括组学、生理、表型、行为、生物成像及环境遥测记录。 [3][7]
- OSDR数据在AWS开放数据注册表上提供镜像，数据使用不受限制。 [7]
- NASA于2026年3月20日发布的《2024财年科学数据存储库指标报告》（NTRS 20260001965）将OSDR列在艾姆斯研究中心的生物与物理科学部门下。 [6]
- 2026年12月14日，NASA宣布举办总奖金为38万美元的“从数据到发现”挑战赛，邀请参赛团队在精准健康和太空作物两个赛道重新分析现有OSDR数据。 [1][2]
- 挑战赛方案提交截止日期为2027年2月23日。截至2026年12月20日，获奖研究成果及其是否会通过同行评审或获航天任务采用仍未确认。 [1][2]

## 时间线

- 2021: NASA在GeneLab的基础上纳入ALSDA，扩建为开放科学数据存储库（OSDR）。 [3]
- 2025-09-04: NASA科学网站发布现行的OSDR概览页面。 [3]
- 2026-03-20: NASA发布《2024财年科学数据存储库指标报告》（NTRS 20260001965）。 [6]
- 2026-12-14: NASA宣布举办基于现有OSDR数据集的“从数据到发现”挑战赛，总奖金为38万美元。 [1][2]
- 2027-02-23: “从数据到发现”挑战赛预定的方案提交截止日期。 [2]

## 来源

1. NASA Data to Discovery Challenge. NASA. 发布于 2026-12-14. https://www.nasa.gov/directorates/stmd/prizes-challenges-crowdsourcing-program/nasa-data-to-discovery-challenge/ (访问于 2026-12-20; tier 1: government or public registry)
2. Data to Discovery: Advancing space crops & astronaut health. NASA Data to Discovery Challenge. https://osdr.datatodiscoverychallenge.com/ (访问于 2026-12-20; tier 3: official site)
3. About OSDR - NASA Science. NASA Science. 发布于 2025-09-04. https://science.nasa.gov/biological-physical/data/osdr/ (访问于 2026-12-20; tier 1: government or public registry)
4. OSDR - FAQ - Frequently Asked Questions - NASA Science. NASA Science. https://science.nasa.gov/reference/osdr-faq/ (访问于 2026-12-20; tier 1: government or public registry)
5. Data Repository Portal Login - NASA Science. NASA Science. 发布于 2025-09-25. https://science.nasa.gov/biological-physical/data/osdr/data-repository-portal-login/ (访问于 2026-12-20; tier 1: government or public registry)
6. NASA Science Mission Directorate's FY2024 Science Data Repository Metrics Report. NASA Technical Reports Server (NTRS). 发布于 2026-03-20. https://ntrs.nasa.gov/citations/20260001965 (访问于 2026-12-20; tier 1: government or public registry)
7. NASA Space Biology Open Science Data Repository (OSDR) - Registry of Open Data on AWS. AWS Open Data Registry. https://registry.opendata.aws/nasa-osdr/ (访问于 2026-12-20; tier 2: academic or news)

## 引用本页

Mimirwiki. "NASA开放科学数据存储库." 版本 669cc274, 2026-12-20. https://mimirwiki.com/zh/wiki/nasa-open-science-data-repository
---

Canonical page: [https://mimirwiki.com/zh/wiki/nasa-open-science-data-repository](https://mimirwiki.com/zh/wiki/nasa-open-science-data-repository)
