---
title: "RepurAgent"
subtitle: "用于计算药物重定位研究的人工监督多智能体人工智能系统"
canonical_url: https://mimirwiki.com/zh/wiki/repuragent
language: zh
page_class: entity
revision_sha256: 257a3d09f1b7a61b330692d858586a156f9882874652142d620b8ad848caaa6e
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/repuragent.md
  txt: https://mimirwiki.com/zh/wiki/repuragent.txt
  json: https://mimirwiki.com/zh/wiki/repuragent.json
  jsonld: https://mimirwiki.com/zh/wiki/repuragent.jsonld
translations:
  en: https://mimirwiki.com/wiki/repuragent
  ko: https://mimirwiki.com/ko/wiki/repuragent
  ja: https://mimirwiki.com/ja/wiki/repuragent
  es: https://mimirwiki.com/es/wiki/repuragent
  de: https://mimirwiki.com/de/wiki/repuragent
  fr: https://mimirwiki.com/fr/wiki/repuragent
  pt: https://mimirwiki.com/pt/wiki/repuragent
  ru: https://mimirwiki.com/ru/wiki/repuragent
  it: https://mimirwiki.com/it/wiki/repuragent
  hi: https://mimirwiki.com/hi/wiki/repuragent
  ar: https://mimirwiki.com/ar/wiki/repuragent
---

> Canonical page: [https://mimirwiki.com/zh/wiki/repuragent](https://mimirwiki.com/zh/wiki/repuragent)

# RepurAgent

> RepurAgent 是由乌普萨拉大学与 REMEDi4ALL 合作团队开发的开源、人在回路（human-in-the-loop）多智能体人工智能框架，用于药物重定位研究。该系统记录于 bioRxiv 预印本（最新为2026年8月13日发布的第2版），尚未确认在《自然》（Nature）发表；其报告的白血病、2019冠状病毒病（COVID-19）及罕见病结果均为研究人员报告的计算与回顾性评估，而非经确认的临床疗法。

RepurAgent（在其源码仓库中也写作 Repuragent）是一种分层式、受人工监督的多智能体人工智能系统，旨在支持从假设生成到实验分析的计算药物重定位研究。该系统由乌普萨拉大学（Uppsala University）药物生物信息学研究团队与欧盟资助的 REMEDi4ALL 联盟内的欧洲合作机构研究人员共同开发，将一个规划智能体和一个监督智能体与四个分别负责研究、预测、数据分析和报告生成的专用子智能体相结合。截至2026年12月23日，该项目记录于一篇 bioRxiv 预印本中（第1版发布于2026年4月22日；第2版发布于2026年8月13日），尚未确认有经同行评审的期刊发表记录。其本地单用户代码库以 MIT 许可证在 GitHub 上分发，而配套的 Web 代码库未包含许可证文件。

**别名:** Repuragent, 药物重定位智能体系统, 레퍼에이전트

## 关键事实

- **预印本 DOI:** 10.64898/2026.04.20.719538（bioRxiv 第1版与第2版） [1]
- **最新预印本版本:** 第2版（2026-08-13 发布） [1]
- **本地代码库许可证:** MIT 许可证（pharmbio/repuragent） [5]
- **Web 代码库许可证:** 无许可证文件（pharmbio/repuragent-web） (截至 2026-12-23) [6]

## 事实摘要

- **开发者:** 药物生物信息学研究团队（乌普萨拉大学）及 REMEDi4ALL 合作者 [2]
- **预印本状态:** bioRxiv 预印本（v1：2026-04-22；v2：2026-08-13）；尚未确认经同行评审的发表记录 [1]
- **通讯作者:** 奥拉·斯普尤特（Ola Spjuth，乌普萨拉大学） [2]
- **系统架构:** 规划智能体、监督智能体及4个子智能体（研究、预测、数据、报告） [1]
- **本地代码库许可证:** MIT 许可证（Copyright 2026 pharmb.io） [5]
- **Web 代码库许可证:** 未检测到 [6]
- **所属联盟背景:** REMEDi4ALL（“欧洲地平线”计划资助号 101057442） [1]
- **托管基础设施:** SciLifeLab Serve（需人工审核批准账户） [4]

## RepurAgent 概述与研究背景

RepurAgent 由乌普萨拉大学药物生物科学系与生命科学实验室（Science for Life Laboratory，简称 SciLifeLab）牵头的多机构研究团队创建，合作方包括卡罗林斯卡学院（Karolinska Institutet）、瑞典化学生物学联盟（Chemical Biology Consortium Sweden）、弗劳恩霍夫转化医学与药理学研究所（Fraunhofer ITMP）、赫尔辛基大学芬兰分子医学研究所（FIMM）、哥廷根大学医学中心（University Medical Centre Göttingen）以及 Pixl Bio AB。[1][2] SciLifeLab 是由卡罗林斯卡学院、瑞典皇家理工学院（KTH Royal Institute of Technology）、斯德哥尔摩大学（Stockholm University）和乌普萨拉大学于2010年联合创立的瑞典国家生命科学研究基础设施。[8] 该项目建立在欧盟资助的药物重定位平台 REMEDi4ALL（由“欧洲地平线”计划 Horizon Europe 资助，资助号 101057442）所开发的工具、数据和标准操作规程（SOP）基础之上。[1][7]

在两版 bioRxiv 预印本的利益冲突声明中，两位作者（霍尔迪·卡雷拉斯·普伊格韦特 Jordi Carreras Puigvert 与奥拉·斯普尤特 Ola Spjuth）声明持有 Pixl Bio AB 的所有权权益。[1][2] 项目文档将 RepurAgent 描述为一个概念验证框架，旨在人在回路的监督下编排多步骤计算工作流，而非取代人类科学家或充当完全自主的药物发现模型。[1][4]

## RepurAgent 多智能体架构与第2版更新

根据 bioRxiv 预印本和 GitHub 仓库的 README 文档，RepurAgent 采用分层多智能体设计，由一个规划智能体、一个监督智能体和四个专用子智能体组成。[1][4]

| 组件 | 文档记载职责 |
| --- | --- |
| 规划智能体（Planning agent） | 利用 SOP、文献和过往执行记录，将请求分解为可执行的工作流 |
| 监督智能体（Supervisor agent） | 编写步骤简报、向子智能体分配任务、检查输出并跟踪 `plan.md` |
| 研究智能体（Research agent） | 执行文献检索、SOP 检索、疾病 ID 解析及知识图谱挖掘（OpenTargets、ChEMBL、UniProt、Reactome、KEGG、GWAS） |
| 预测智能体（Prediction agent） | 运行预训练的 CPSign ADMET 模型（CYP 抑制、hERG、Ames、P-gp、PAMPA、血脑屏障 BBB、溶解度、亲脂性） |
| 数据智能体（Data agent） | 检查上传的数据表、对候选物进行评分和排序、运行统计分析并绘制图表 |
| 报告智能体（Report agent） | 将运行输出汇编为带有证据链接的最终总结 |

README 指出，第2版引入了基于文件的计划跟踪（`plan.md`）、持久化用户界面任务监视器、监督智能体与子智能体之间的上下文隔离，以及一种结合 BM25 与稠密父文档（ParentDocument）检索的集成 SOP 检索器，检索范围涵盖11份 REMEDi4ALL SOP 文档（由原先的4份扩展而来）。[4] 情景记忆仅在用户明确选择“记住此计划”（"Remember this plan"）时才存储成功的计划，对话状态则在 SQLite 中进行检查点保存。[4] 托管的多用户 Web 实例运行于 SciLifeLab Serve 上，需经人工审批账户；而本地单用户应用程序可通过 Docker 或 Python 3.12+ 运行，并需要配置 OpenAI API 密钥和 Java 运行时环境（供 CPSign 使用）。[4]

## RepurAgent 研究人员报告的案例研究（预印本第1版与第2版）

两版 bioRxiv 预印本均报告了针对三种疾病场景的评估结果，而在第1版（2026年4月22日发布）与第2版（2026年8月13日发布）之间，相关表述与评估指标有所修订和更新。[1][2] 以下所有数据均为预印本中研究人员报告的计算、回顾性或专家评估结果，并非经确认的临床疗效或获批疗法。[1][2]

- **急性髓系白血病（AML）：** 在第1版中（乌普萨拉团队的出版物页面亦有镜像记录），研究人员报告在60分钟内复现了 Google Co-Scientist 所识别疾病相关通路的最高达97%。[2][3] 在第2版中，摘要将该结论替换为一项盲法专家评估，指出与基础大语言模型（vanilla LLM）基线相比，RepurAgent 生成了更具新颖性且机制上更可信的候选药物。[1]
- **2019冠状病毒病（COVID-19）抗病毒筛选（回顾性）：** 研究人员报告了自适应实验协作能力，可在无预设阈值的情况下对化合物进行优先级排序，并标记出人工审查遗漏的混杂因素；受试者工作特征曲线下面积（AUC-ROC）在第1版中报告最高达0.98，第2版中最高达0.99。[1][2]
- **多发性硫酸酯酶缺乏症（MSD）：** 研究人员报告从5,000种化合物的数据集中筛选出高置信度优先候选物，第1版为82种，第2版为81种，并描述这些结果得到了领域专家的印证。[1][2]

在第2版的修订脚注中，作者明确收窄了研究结论，删去了暗示端到端自主发现的表述，并阐明若干评估终点仅作为替代指标（proxies），而非临床转化的证明。[1]

## RepurAgent 发表状态、许可协议与待确认事项

截至2026年12月23日，通过直接访问确认的 RepurAgent 主要科学记录为 bioRxiv 预印本 `10.64898/2026.04.20.719538`（第1版发布于2026年4月22日；第2版发布于2026年8月13日），bioRxiv 将其列为采用知识共享署名 4.0 国际许可协议（CC-BY 4.0 International）。[1][2] 在2026年12月23日的信源核查中，未确认存在经同行评审的《自然》（Nature）期刊论文或 Nature DOI；因此本词条仅依据 bioRxiv 预印本与代码仓库记录编写。[1][2][3]

截至2026年12月23日，对 GitHub 代码仓库的直接核查显示两者许可状态不同：本地单用户仓库 `pharmbio/repuragent` 包含 `LICENSE` 文件，采用 **MIT 许可证**（`Copyright (c) 2026 pharmb.io`），而配套的 Web 仓库 `pharmbio/repuragent-web` 未包含 `LICENSE` 文件。[4][5][6] 在已核查的信源中，独立的第三方基准复现、优先候选药物的前瞻性湿实验临床验证以及同行评审状态均尚未得到确认。[1][2]

## 常见问题

### RepurAgent 是否已在《自然》（Nature）期刊发表？

在2026年12月23日核查的信源中，未确认任何经同行评审的《自然》（Nature）发表记录或 Nature DOI。目前已核实的科学记录为 bioRxiv 预印本 10.64898/2026.04.20.719538（第1版发布于2026年4月22日；第2版发布于2026年8月13日）。 [1][2][3]

### RepurAgent 在急性髓系白血病（AML）、COVID-19 或多发性硫酸酯酶缺乏症（MSD）上的发现是否证明了临床疗效？

不是。所报告的急性髓系白血病、回顾性 COVID-19 筛选和多发性硫酸酯酶缺乏症结果，均为作者在预印本中报告的计算、回顾性或经专家印证的评估结果，而非临床试验或经确认的医疗方案。 [1][2]

### GitHub 上的 RepurAgent 采用何种软件许可证？

本地单用户仓库 pharmbio/repuragent 以 MIT 许可证（Copyright 2026 pharmb.io）分发。截至2026年12月23日，配套的 Web 仓库 pharmbio/repuragent-web 未包含许可证文件。 [5][6]

### bioRxiv 预印本第1版与第2版有何不同？

第2版（2026年8月13日）收窄了关于自主药物发现的声明，阐明部分评估终点仅为替代指标，针对 AML 补充了非智能体基线和盲法专家评估，并将 COVID-19 的报告最高 AUC-ROC 从0.98更新为0.99，将 MSD 的优先候选药物数量从82种更新为81种。 [1][2]

## 可引用的句子

- RepurAgent 记录于 bioRxiv 预印本 10.64898/2026.04.20.719538（v1 发布于2026年4月22日；v2 发布于2026年8月13日），截至2026年12月23日尚未确认有经同行评审的《自然》（Nature）发表记录。 [1][2]
- RepurAgent 在人在回路的监督下运行，采用一个规划智能体、一个监督智能体以及四个专用子智能体（研究、预测、数据和报告）。 [1][4]
- 截至2026年12月23日，本地代码库 pharmbio/repuragent 采用 MIT 许可证授权，而 pharmbio/repuragent-web 未附带许可证文件。 [5][6]
- RepurAgent 调用了来自欧盟资助的 REMEDi4ALL 联盟（“欧洲地平线”计划资助号 101057442）的数据、工具及11份标准操作规程。 [1][4][7]
- 在 bioRxiv 第2版预印本中，研究人员报告 COVID-19 回顾性筛选的 AUC-ROC 最高达0.99，并从5,000种化合物中筛选出81种 MSD 优先候选物（第1版分别为0.98和82种）。 [1][2]
- 所有报告的疾病案例研究结果均为作者在预印本中报告的评估，而非经确认的临床疗法。 [1][2]

## 时间线

- 2026-04-22: bioRxiv 预印本第1版（10.64898/2026.04.20.719538v1）发布。 [2]
- 2026-08-13: bioRxiv 预印本第2版（10.64898/2026.04.20.719538v2）发布，收窄了研究结论并修订了验证指标。 [1]

## 来源

1. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. 发布于 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (访问于 2026-12-23; tier 2: academic or news)
2. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. 发布于 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (访问于 2026-12-23; tier 2: academic or news)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing. Pharmaceutical Bioinformatics Research Group (Uppsala University). 发布于 2026-04-20. https://pharmb.io/publication/2026-repuragent/ (访问于 2026-12-23; tier 3: official site)
4. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (访问于 2026-12-23; tier 3: official site)
5. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (访问于 2026-12-23; tier 3: official site)
6. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (访问于 2026-12-23; tier 3: official site)
7. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (访问于 2026-12-23; tier 2: academic or news)
8. SciLifeLab. Science for Life Laboratory (SciLifeLab). https://www.scilifelab.se/ (访问于 2026-12-23; tier 2: academic or news)

## 引用本页

Mimirwiki. "RepurAgent." 版本 257a3d09, 2026-12-23. https://mimirwiki.com/zh/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/zh/wiki/repuragent](https://mimirwiki.com/zh/wiki/repuragent)
