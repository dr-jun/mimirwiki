---
title: "RepurAgent"
subtitle: "用于寻找现有药物新用途的 AI 智能体系统"
canonical_url: https://mimirwiki.com/zh/wiki/repuragent
language: zh
page_class: entity
revision_sha256: d7399ae74d57741a092c63bdd921c2ffaa39e9eb4dad4096ed42641fb182b097
date_modified: 2026-12-29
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

> RepurAgent 是乌普萨拉大学开发的药物重定位 AI 系统。在 2026 年 12 月 23 日发表于 npj Digital Medicine 的论文中，该系统针对一种罕见病，从 5,159 种化合物中筛选出 81 种高置信度候选药物。系统由六个专用 AI 智能体分工执行研究任务，并在执行前由人类科学家审批每份计划。在急性髓系白血病盲测中，RepurAgent 推荐的候选药物中有 18% 同时具备新颖性与合理性，而标准语言模型仅为 3%。在已发表的 COVID-19 筛选数据上，其排序结果与专家选择高度吻合（AUC-ROC 达 0.987，1 代表完全一致）。这些候选药物仍需通过新的实验室实验加以验证。在本地计算机上运行 RepurAgent 的代码基于 MIT 许可证免费开源。

RepurAgent 是一套开源 AI 系统，旨在帮助科学家为已获批药物寻找新的医疗用途（即药物重定位，drug repurposing）。瑞典乌普萨拉大学（Uppsala University）的研究人员与欧洲 REMEDi4ALL 联盟合作开发了 RepurAgent。

**别名:** Repuragent, 药物重定位智能体系统 (Drug Repurposing Agentic System)

## 关键事实

- **开发机构:** 乌普萨拉大学与欧洲 REMEDi4ALL 联盟 [1]
- **同行评审论文:** 2026 年 12 月 23 日发表于 npj Digital Medicine [1]
- **智能体架构:** 6 个协同工作的 AI 智能体，执行前须经人工审批计划 [1]
- **白血病测试结果:** 18% 的候选药物兼具新颖性与合理性，GPT-5.2 为 3% [1]
- **罕见病筛选:** 针对 MSD 从 5,159 种化合物中选出 81 种高置信度候选物 [1]
- **许可与访问:** 本地代码采用免费 MIT 许可证；网页端应用需审批注册 [6]

## 事实摘要

- **系统名称:** RepurAgent（药物重定位智能体系统，Drug Repurposing Agentic System） [5]
- **开发机构:** 乌普萨拉大学（药物生物信息学系，Pharmaceutical Bioinformatics）与 REMEDi4ALL [1]
- **期刊发表:** npj Digital Medicine（2026 年 12 月 23 日） [1]
- **DOI:** 10.1038/s41746-026-03749-1 [1]
- **系统架构:** 6 个智能体（规划、主管、研究、预测、数据、报告） [1]
- **人工监督:** 执行前须由科学家审批明确的计划 [1]
- **AML 测试（新颖且合理）:** RepurAgent 18%，GPT-5.2 3%，Google Co-Scientist 12.5% [1]
- **COVID-19 排序（AUC-ROC）:** 无预设规则时为 0.987；有预设规则时为 1.00 [1]
- **MSD 优先级排序:** 从 5,159 种化合物中选出 81 种高置信度候选物 [1]
- **许可证:** MIT 许可证（GitHub 上的本地代码） [6]
- **托管网页应用:** repuragent.serve.scilifelab.se（人工审批账号） [5]

## 什么是 RepurAgent

RepurAgent 是一套开源多智能体 AI 系统，旨在支持药物重定位，即为已获批药物寻找新的医疗用途。[1][5]瑞典乌普萨拉大学的研究人员利用欧洲 REMEDi4ALL 联盟提供的工具、数据集和标准操作规程开发了 RepurAgent。[1][8]

许多计算工具在生成初步候选药物列表后便停止工作。[2]乌普萨拉大学将 RepurAgent 设计为可辅助更广泛研究周期的系统，涵盖文献检索、安全性预测、实验数据分析以及基于证据的报告生成。[1][2]

作者于 2026 年 4 月 22 日在 bioRxiv 上发布了预印本第 1 版，并于 2026 年 8 月 13 日进行了更新。[3][4]随后，Dinh Long Huynh 于 2026 年 12 月 13 日在巴黎举行的 NeurIPS 2026 研讨会上展示了 RepurAgent。[2]同行评审期刊 npj Digital Medicine 于 2026 年 12 月 17 日接收了该论文，并于 2026 年 12 月 23 日正式发表。[1]

## 六个 AI 智能体与人工审核的工作机制

RepurAgent 将一项研究请求分配给六个 AI 智能体，这些智能体是能够自主决定下一步操作并调用工具完成任务的程序。[1][5]在智能体运行任何分析之前，人类科学家会先审核、编辑并批准一份明确的计划。[1]

| 智能体 | 主要职责 |
| --- | --- |
| 规划（Planning） | 依据实验规程和过往运行记录，将用户请求拆分为可执行步骤 |
| 主管（Supervisor） | 将各个步骤分配给专门的智能体，检查输出并跟踪进度 |
| 研究（Research） | 检索论文并构建连接基因、蛋白质、通路和药物的知识图谱 |
| 预测（Prediction） | 运行预训练模型，评估药物在体内的代谢分布及潜在毒性 |
| 数据分析（Data analysis） | 合并实验表格，为化合物打分并对候选药物进行排序 |
| 报告（Report） | 汇编与所收集证据直接关联的最终总结报告 |

在本地代码库第 2 版中，主管智能体会将当前工作流保存在计划文件中，并隔离每个专用智能体的上下文。[5]该系统还会存储早期成功运行的情景记忆（episodic memory），并检索 11 份 REMEDi4ALL 标准操作规程文档。[5]

## 针对三种疾病的已发表评估结果

2026 年 12 月 23 日发表于 npj Digital Medicine 的论文在三种疾病场景下评估了 RepurAgent，涵盖假设生成与实验数据分析。[1]

| 疾病 | 任务 | 报告结果 |
| --- | --- | --- |
| 急性髓系白血病（血液癌症） | 专家在不知晓来源系统的情况下对候选药物进行盲评打分 | 兼具新颖性与合理性的推荐比例：RepurAgent 18%，GPT-5.2 3%，Google Co-Scientist 12.5% |
| COVID-19 | 重新分析已发表的抗病毒筛选数据集 | 无预设规则时与专家选择高度吻合（AUC-ROC 0.987），有预设规则时完全一致（1.00） |
| 多种硫酸酯酶缺乏症（超罕见遗传病） | 按重定位潜力对 5,159 种化合物进行排序 | 标记出 81 种高置信度候选物；外部专家独立印证了其中 1 种颇具前景的候选物 |

在白血病评估中，标准语言模型（GPT-5.2）在合理性（0.79 对比 0.57）和可开发性（0.58 对比 0.40）上的得分高于 RepurAgent。[1]作者解释称，该标准模型排名前列的推荐中有 37% 是已用于治疗急性髓系白血病的药物，而 RepurAgent 的这一比例仅为 7%。[1]

研究人员无法在外部重新运行 Google Co-Scientist，因此仅将 RepurAgent 与 Co-Scientist 已发表的单一候选集进行了对比。[1]论文指出，这一对比不足以判定系统的整体优劣。[1]AUC-ROC 以 0 到 1 的标度衡量排序的准确性。论文报告称，人工分析需要数周才能完成的专家级排序，RepurAgent 在几分钟内便得以重现。[1]

## 研究局限性与利益冲突

论文指出，对所推荐的药物开展实验室测试是最重要的下一步工作。[1]白血病候选药物尚未经过实验测试，而 COVID-19 案例则是对已发表数据的重新分析。[1]

针对多种硫酸酯酶缺乏症（multiple sulfatase deficiency），外部专家从 81 种候选物中挑选出一种具有前景的化合物。受知识产权限制，论文未公开该化合物的名称。[1]RepurAgent 提出的建议仍属于有待验证的科学假设。[1]

在论文的伦理声明中，两位作者（Jordi Carreras Puigvert 和 Ola Spjuth）披露其持有瑞典公司 Pixl Bio AB 的股份。[1]

## 研究人员如何获取与运行 RepurAgent

乌普萨拉大学基于 MIT 许可证在 GitHub 上发布了本地单用户版 RepurAgent，支持免费下载与本地运行。[5][6]在本地运行 RepurAgent 需要安装 Docker Desktop，或者安装 Python 3.12 及以上版本并配备用于 CPSign 预测模型的 Java 运行环境，同时还需要提供 OpenAI API 密钥。[5]

本地运行时会将对话、上传的文件和数据库直接存储在用户的计算机上，且仅在本机提供工作区服务。[5]乌普萨拉大学还在 repuragent.serve.scilifelab.se 托管了无需本地安装的浏览器版本，但工作人员会对新账号申请进行人工核验与审批。[1][5]开发者可以在 GitHub 上独立的 pharmbio/repuragent-web 代码库中查看托管网页版的源代码。[1][5][7]

## 常见问题

### 什么是 RepurAgent？

RepurAgent 是由乌普萨拉大学和 REMEDi4ALL 联盟开发的开源多智能体 AI 系统，旨在帮助科学家寻找现有药物的新医疗用途。在人工监督下，六个专用智能体分别负责规划、文献研究、安全性预测、数据分析和报告生成。 [1][5][8]

### RepurAgent 是否已经发现新药？

没有。RepurAgent 仅对候选药物进行了排序，目前尚无任何候选物成为正式疗法。针对多种硫酸酯酶缺乏症，它将 5,159 种化合物缩小至 81 种候选物，论文指出仍需开展实验室实验进行验证。 [1]

### RepurAgent 是否发表在同行评审期刊上？

是的，同行评审期刊 npj Digital Medicine 于 2026 年 12 月 17 日接收了 RepurAgent 研究论文，并于 2026 年 12 月 23 日正式发表。此前，作者曾于 2026 年 4 月和 8 月在 bioRxiv 上发布过两个版本的预印本。 [1][3][4]

### RepurAgent 与 Google Co-Scientist 相比表现如何？

在急性髓系白血病评估中，盲评专家认定 RepurAgent 推荐的候选药物中有 18% 同时具备新颖性与合理性，而 Google Co-Scientist 为 12.5%，GPT-5.2 为 3%。作者指出，他们仅基于单一已发表的候选列表对 Co-Scientist 进行了评估，因此该对比不能决定系统的整体优劣。 [1]

### RepurAgent 可以免费使用吗？

乌普萨拉大学基于 MIT 许可证免费提供 RepurAgent 的本地源代码，但本地用户需自行准备 OpenAI API 密钥。研究人员也可以申请使用托管在 SciLifeLab 的网页版本，账号需经工作人员人工审批。 [5][6][7]

### RepurAgent 需要人工参与吗？

需要，RepurAgent 在每项任务开始时都要求人工监督。在六个 AI 智能体执行检索、预测或数据分析之前，科学家必须审核并批准一份明确的执行计划。 [1][5]

## 可引用的句子

- 乌普萨拉大学研究人员撰写的 RepurAgent 同行评审论文于 2026 年 12 月 17 日获接收后，于 2026 年 12 月 23 日发表在 npj Digital Medicine 上。 [1]
- RepurAgent 采用六个专用 AI 智能体，并要求人类科学家在执行任务前批准明确的执行计划。 [1][5]
- 在急性髓系白血病盲测中，18% 的 RepurAgent 候选药物被评为兼具新颖性与合理性，而 GPT-5.2 为 3%，Google Co-Scientist 为 12.5%。 [1]
- GPT-5.2 在整体合理性（0.79 对比 0.57）和可开发性（0.58 对比 0.40）上的得分高于 RepurAgent，主要原因是 GPT-5.2 的推荐中有 37% 为已知白血病药物，而 RepurAgent 仅为 7%。 [1]
- 在回顾性 COVID-19 筛选数据上，RepurAgent 与专家化合物排序的吻合度在无预设规则时达到 AUC-ROC 0.987，有预设规则时达到 1.00。 [1]
- 针对多种硫酸酯酶缺乏症，RepurAgent 将 5,159 种化合物缩小至 81 种高置信度候选物，外部专家印证了其中一种颇具前景的候选物，但出于知识产权原因未公开其名称。 [1]
- 乌普萨拉大学基于 MIT 许可证发布 RepurAgent 的本地代码，并提供经人工审批使用的托管网页版，该网页版的源代码也已发布在 GitHub 上。 [5][6][7]

## 时间线

- 2026-04-22: 乌普萨拉大学研究人员在 bioRxiv 上发布了 RepurAgent 预印本第 1 版。 [4]
- 2026-08-13: 作者在 bioRxiv 上发布了 RepurAgent 预印本第 2 版。 [3]
- 2026-12-13: Dinh Long Huynh 在巴黎举行的 NeurIPS 2026 ML4Molecules 研讨会上展示了 RepurAgent。 [2]
- 2026-12-17: 同行评审期刊 npj Digital Medicine 接收了 RepurAgent 论文手稿。 [1]
- 2026-12-23: npj Digital Medicine 在线发表了经同行评审的 RepurAgent 论文，DOI 为 10.1038/s41746-026-03749-1。 [1]

## 来源

1. Human-supervised agentic AI for hypothesis generation and experimental assistance in drug repurposing. npj Digital Medicine. 发布于 2026-12-23. https://www.nature.com/articles/s41746-026-03749-1 (访问于 2026-12-29; tier 2: academic or news)
2. RepurAgent presented at NeurIPS 2026 in Paris. Uppsala University. 发布于 2026-12-13. https://pharmb.io/news/2026-12-13-repuragent-neurips-2026/ (访问于 2026-12-29; tier 3: official site)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. 发布于 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (访问于 2026-12-29; tier 2: academic or news)
4. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. 发布于 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (访问于 2026-12-29; tier 2: academic or news)
5. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (访问于 2026-12-29; tier 3: official site)
6. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (访问于 2026-12-29; tier 3: official site)
7. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (访问于 2026-12-29; tier 3: official site)
8. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (访问于 2026-12-29; tier 2: academic or news)

## 引用本页

Mimirwiki. "RepurAgent." 版本 d7399ae7, 2026-12-29. https://mimirwiki.com/zh/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/zh/wiki/repuragent](https://mimirwiki.com/zh/wiki/repuragent)
