---
title: "FlyGate"
subtitle: "连接上市前药物结合预测与上市后不良事件审查的开源人工智能智能体工作流"
canonical_url: https://mimirwiki.com/zh/wiki/flygate
language: zh
page_class: entity
revision_sha256: 4afa237b0c0d2e916332d74d8d1b5e1268151ddb98523b500eaecbd5568eee00
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/flygate.md
  txt: https://mimirwiki.com/zh/wiki/flygate.txt
  json: https://mimirwiki.com/zh/wiki/flygate.json
  jsonld: https://mimirwiki.com/zh/wiki/flygate.jsonld
translations:
  en: https://mimirwiki.com/wiki/flygate
  ko: https://mimirwiki.com/ko/wiki/flygate
  ja: https://mimirwiki.com/ja/wiki/flygate
  es: https://mimirwiki.com/es/wiki/flygate
  de: https://mimirwiki.com/de/wiki/flygate
  fr: https://mimirwiki.com/fr/wiki/flygate
  pt: https://mimirwiki.com/pt/wiki/flygate
  ru: https://mimirwiki.com/ru/wiki/flygate
  it: https://mimirwiki.com/it/wiki/flygate
  hi: https://mimirwiki.com/hi/wiki/flygate
  ar: https://mimirwiki.com/ar/wiki/flygate
---

> Canonical page: [https://mimirwiki.com/zh/wiki/flygate](https://mimirwiki.com/zh/wiki/flygate)

# FlyGate

> FlyGate 是一项基于 Apache-2.0 许可证的开源 AI 智能体工作流，将上市前结合预测（FlyDiscovery）、上市后美国 FDA FAERS 不良事件分诊（FlyVigilance）与三阶段结论校验机制相结合。Team FlyGate 在 2026 年 11 月与 AI Day Seoul 同期举办的黑客松中夺冠，获赠 NVIDIA DGX Spark 系统。根据项目资料，其评估指标均为已存结果的自主回放测试，不涉及实时患者监测或临床诊疗建议。

FlyGate（Project-FlyGate）是在韩国开发的开源（Apache-2.0）代理式人工智能（Agentic AI）软件项目，将上市前药物-靶点结合预测（FlyDiscovery）与上市后不良事件审查（FlyVigilance）整合至单一工作流中，旨在拦截超出支持证据范围的结论。其源代码与文档公开于 GitHub，通过 flygate.kr 提供网页仪表盘，并配备需要 NVIDIA API 密钥的本地命令行界面（CLI）。

**别名:** Project-FlyGate, FlyDiscovery, FlyVigilance

## 关键事实

- **开源许可证:** Apache-2.0（开源） [5]
- **核心模块:** FlyDiscovery（上市前）+ FlyVigilance（上市后） [5]
- **黑客松奖项:** AI Day Seoul 2026 黑客松冠军（获赠 NVIDIA DGX Spark；决赛于 2026 年 11 月 10 日举行） (截至 2026-11-15) [1]
- **FAERS 数据范围（项目自报）:** 2012 年第 4 季度至 2026 年第 2 季度（共 55 个季度；17,585,242 例独立个案） (截至 2026-09-28) [6]
- **运行环境要求:** macOS、Linux 或 Windows WSL；Python 3.10+；NVIDIA API 密钥（TypeSafe 密钥可选） [5]

## 事实摘要

- **项目名称:** FlyGate (Project-FlyGate) [5]
- **组成部分:** FlyDiscovery（上市前）与 FlyVigilance（上市后） [5]
- **许可证:** Apache-2.0 [5]
- **团队构成:** 由药物研发与医疗 AI 研究人员及一名执业药师组成的 5 人团队 [2]
- **所获奖项:** 黑客松冠军、NVIDIA DGX Spark 获得者（AI Day Seoul 2026） (截至 2026-11-15) [1]
- **核心技术:** NVIDIA Nemotron、BioNeMo NIM、Agent Skills、NemoClaw/OpenShell/OpenClaw、TypeSafe AI Jev [7]
- **官方网站:** https://flygate.kr/ [4]
- **代码仓库:** github.com/Team-FlyGate/Project-FlyGate [5]

## FlyGate 概述、团队构成与 2026 年黑客松奖项

**FlyGate**（`Project-FlyGate`）是一个开源（Apache-2.0）人工智能智能体项目，将上市前候选药物结合分析与上市后不良事件审查连接为统一工作流，并通过校验层（critic layer）拦截超出引用证据范围的结论。[4][5] 据 Digital Insight（2026 年 11 月 11 日）报道，Team FlyGate 由药物研发及医疗 AI 研究人员与一名执业药师共 5 人组成；项目文档进一步说明，成员背景涵盖生物数据分析、单细胞与空间组学、病理与影像 AI 研究、医院数据科学以及药学领域审查。[2][5]

2026 年 11 月，FlyGate 在由 [NVIDIA](https://mimirwiki.com/zh/wiki/nvidia) 与 Fastcampus（Day1Company）联合主办的黑客松中夺冠，该赛事决赛于 2026 年 11 月 10 日在首尔 COEX 举办的 NVIDIA AI Day Seoul 2026 期间举行。[1][2] 根据 NVIDIA 官方博客（页面标注日期为 2026 年 11 月 15 日）和 Blockchain.News（2026 年 11 月 16 日）的报道，入围决赛的五支团队均基于 OpenShell 运行时构建了智能体，获胜团队 FlyGate 获赠一台 NVIDIA DGX Spark 系统。[1][3]

不同来源对该场黑客松赛事使用了不同名称：[1][2][3][4] - **NVIDIA 官方博客**（2026 年 11 月 15 日）与 **Blockchain.News**（2026 年 11 月 16 日）：称为“Hangul Day hackathon”（韩文日黑客松，与 Fastcampus 联合主办）。[1][3] - **Digital Insight**（2026 年 11 月 11 日）：称为“Agentic AI 해커톤”（Agentic AI Hackathon），作为 NVIDIA AI Day Seoul 2026 中 Agentic AI 10x Bootcamp Community Day 议程的一部分举办。[2] - **项目官网与代码仓库**（`flygate.kr`、GitHub README）：称为“NVIDIA Korea Agentic AI Hackathon 2026”（获奖图表中亦使用“NVIDIA Agentic AI Hackathon 2026”）。[4][5]

## FlyGate 两阶段架构与 NVIDIA 技术栈

根据项目架构文档（`ARCHITECTURE.md`，v3.0.0，标注日期为 2026 年 9 月 28 日），FlyGate 在 **NVIDIA NemoClaw**、**OpenClaw** 与 **OpenShell** 部署环境中，采用 **NVIDIA Agent Skills** 封装规范，通过 `flygate` CLI 组合两大模块。[5][7] 无需语言生成的核查由确定性规则与 SQL 查询处理；非自回归判定模型（TypeSafe AI 开发的 **Jev**）通过单次前向推理返回固定问题的概率；**NVIDIA Nemotron** 语言模型则负责撰写评估备忘录、韩国国内报告表格结构化以及安全检查。[5][7]

- **第一阶段：FlyDiscovery（上市前）**：以已获批的 PARP1 抑制剂**尼拉帕利（niraparib）**作为演示案例，依次调用 **NVIDIA BioNeMo NIM** 模型：**MSA-Search**（多序列比对）、**OpenFold3**（蛋白质-配体结构预测）、**DiffDock**（结合构象对接）与 **Boltz-2**（结合亲和力预测），随后由基于 **NVIDIA Nemotron 3 Super** 的三阶段校验器执行结论核查。[5][7]
- **第二阶段：FlyVigilance（上市后）**：处理来自美国食品药品监督管理局不良事件报告系统（**FAERS**；项目数据仓库涵盖 **2012 年第 4 季度至 2026 年第 2 季度**，共 55 个季度、17,585,242 例独立个案）的不良事件报告。[5][6] 系统按规则核查 ICH 四项最低报告要素（报告人、患者、怀疑药品、不良事件），通过 openFDA 查询 FDA 批准的药品说明书（在统计说明书已列不良反应时排除禁忌证章节），执行七问判定调用，并应用带有**欧洲药品管理局指定医学事件（EMA Designated Medical Events, DME，包含 62 个 MedDRA 首选术语）**安全网的决策策略。[7][8] 不成比例性分析统计量（**PRR**、**ROR**、**IC025**，以及三重标准信号检测阈值 **SDR**：Evans 标准加 ROR025 > 1 与 IC025 > 0）均在 SQL 中计算，防止模型篡改数值。[7] 审查优先级以**药物警戒分类（PV class，即说明书状态 × SDR）**配合黑框警告、报告偏倚及文献支持等标记呈现，而非仅用单一字母等级表示。[7][8]
- **韩国模式与校验层**：包含韩国国内报告表格结构化（韩国食品医药品安全处 MFDS 告示第 2023-057 号）、韩国因果关系评估算法 2.0 版，以及韩国 15 日报告规则模式（针对无法排除因果关系的严重药品不良反应）。[7][8] 由 **Nemotron 3 Super**（配备 Ultra 550B 与 3.5 Lightning 30B 作为回退模型）撰写的升级版系统 2（System-2）备忘录需经过三阶段校验器：（T1）证据 ID 存在性检查、（T2）数值预言机核对（与源数据相比容差为 ±1.1%），以及（T3）13 条过度解读规则，并结合 **Nemotron Safety Guard 8B v3** 与 **Nemotron 3.5 Content Safety**（自定义药物警戒策略）逐条审查结论。[5][6][7]
- **连接组可视化**：仪表盘包含一个黑腹果蝇（Drosophila）**MaleCNS v1.0** 连接组视图（49,244 个神经元，CC-BY 4.0），仅用于可视化智能体路由拓扑结构，不作为临床证据。[4][5][7]

## FlyGate 自报评估结果与测试条件

发表在 `flygate.kr` 和 `EVALUATION.md`（标注日期为 2026 年 9 月 28 日）中的所有性能数据均为通过代码仓库内脚本生成的**项目自主评估**，目前尚未经独立的第三方基准审计验证。[4][5][6] 根据项目资料，各项测量是在以下条件下进行的：[4][5][6]

| 评估领域（项目资料） | 评估条件 | 报告结果 |
| --- | --- | --- |
| 上市后分诊（FlyVigilance） | 440 例真实 FAERS 2026Q2 个案（250 例严重，190 例非严重），**隐去结局代码（outcome codes masked）**；对比向同一判定模型仅提单个问题 | 247/250 例严重个案进入审查（对照组为 234/250；McNemar p = 0.0044）；人工优先队列从 302 例降至 138 例（p = 3.6e-48）；非严重个案升级数从 68 例降至 3 例 [6][8] |
| 反射判定延迟 | 七问判定（TypeSafe AI Jev）对比 Nemotron 3.5 Lightning 自回归生成（27 例）；仪表盘同时报告 n=440 的中位数 | 中位延迟 296 ms 对比 2,286 ms（27 例）；仪表盘记录中位数为 295.7 ms（n=440） [4][6] |
| 公共参考数据集（知识模式） | OMOP（387 对可评估组合）与 EU-ADR（93 对组合），药品与不良反应名称可见 | AUC 分别为 0.960（OMOP）与 0.983（EU-ADR），对比最佳传统统计指标 0.815 与 0.919 [6] |
| 前瞻性 SDR 检验（Harpaz） | 2013 年前的早期 AERS 报告（2004Q1 至 2012Q3；57 例阳性，70 例阴性） | 三重标准 SDR 检出 21/57 例说明书变更，误报为 1/70（阳性预测值 PPV 0.95） [6] |
| 过度解读校验器注入测试 | 8 例真实严重个案，人为植入错误声明与有效对照声明 | 31/31 条错误声明被拦截；6/6 条有效对照通过（来自通过校验器的 6/8 份备忘录） [6] |
| 独立药物警戒策略防护层 | 50 个手写句子（未用于微调策略）；Safety Guard 8B v3 对比 Content Safety + 药物警戒策略 | 准确率从 0.58 提升至 0.84；在注入声明测试中，检出 7/7 条将 PRR 等同于因果关系的错误及 8/8 条虚构发生率（有效对照出现 1/6 例假阳性） [6] |
| 文献阅读与重排序 | 598 篇 PubMed 论文（对比 MEDLINE 标引）；用于 Nemotron 重排序器的 30 对组合共 575 篇论文 | 研究设计一致性达 92.0%；前 6 篇相关论文占比从 0.650 提升至 0.850 [6] |
| 上市前预测（FlyDiscovery） | PARP1 PDB `4R6E` A 链 + 尼拉帕利（350 个 CA 原子）；39 种 ChEMBL 化合物 | OpenFold3 CA RMSD 1.0 Å；DiffDock 重对接 0.71 Å；Boltz-2 Spearman 相关系数 0.767 [4][5] |

项目资料同时披露了表现较弱的初步测试结果：在 **SIDER 4.1** 预试验（31 种药物、64,796 对组合、2015 年说明书数据）中，Evans 标准的灵敏度仅为 **0.304**（超过半数已载入说明书的组合未触发 SDR）；在 **Open Targets 26.09** 预试验（17,472 对映射组合）中，靶点-疾病关联评分的 AUC 为 **0.559**，且 68.4% 的条目得分为零。[6]

## FlyGate 安装配置、药师审查记录与声明的局限性

FlyGate 的源代码在 `github.com/Team-FlyGate/Project-FlyGate` 以 **Apache-2.0** 许可证分发。[5] 项目资料列出的运行环境要求包括 macOS、Linux 或 Windows WSL、Python 3.10+ 以及 **NVIDIA API 密钥**（TypeSafe 密钥列为可选）。[5] 文档说明可通过 `./scripts/install_flygate.sh` 完成安装，从而启用支持交互式与脚本化调用的 `flygate` CLI（包含 `discover`、`signals`、`grade`、`triage`、`critic`、`kr-causality` 和 `watch` 命令）。[5] 在其 OpenShell 沙盒策略（`agent/policy/flygate.yaml`）内，出站网络连接默认拒绝，未开放通往电子邮件、即时通讯、监管门户网站或 GitHub 的外部报告提交通道，且智能体以非 root 的 `sandbox` 用户身份运行。[5][7]

根据 `PHARMACIST_REVIEW.md`（标注日期为 2026 年 9 月 28 日），项目吸纳了一名执业药师提出的 15 项审查意见，包括：将黑框警告的严重程度与证据确定性分离、在统计说明书不良反应时排除禁忌证章节、增设包含 62 个术语的 EMA DME 安全网、标记报告偏倚（例如指出 FAERS 中 2012Q4 至 2026Q2 期间异维 A 酸与炎症性肠病报告的 94.9% 来自律师），以及在隐去结局代码的前提下测量分诊表现。[8]

`flygate.kr` 与项目文档均明确列出了运行局限性：[4][5][7][8] - **保存结果回放而非实时监测**：网页仪表盘回放的是已保存的评估结果，**并非**实时患者监测系统。[4] - **非临床或监管权威机构**：FlyGate 是研究与决策支持工具，**不能替代临床诊断或监管决策**。[4] - **人工最终判定**：系统不存在自动化的外部报告提交通道，最终报告提交与因果关系判定均由人工完成。[4][5][7] - **尚未整合韩国本土说明书**：项目文档指出，由于韩国食品医药品安全处（MFDS）公共门户网站拦截自动化爬虫，系统目前尚无法自动查询韩国国内药品说明书，因此国内说明书状态均标记为未核实。[8]

## 常见问题

### 什么是 FlyGate？FlyDiscovery 与 FlyVigilance 有何区别？

FlyGate 是基于 NVIDIA 工具构建的 Apache-2.0 开源 AI 智能体工作流。FlyDiscovery 负责上市前阶段，利用 BioNeMo NIM 模型执行靶点结构预测、分子对接和结合亲和力评估（以尼拉帕利和 PARP1 为演示案例）；FlyVigilance 则负责上市后阶段，涵盖美国 FDA FAERS 不良事件分诊、说明书查询、不成比例性统计分析、文献阅读以及结论校验。 [5][7]

### FlyGate 能否用于临床诊断、患者监测或向监管机构提交报告？

不能。FlyGate 官方网站声明，其仪表盘仅回放已保存的评估结果，并不执行实时患者监测；FlyGate 属于研究与决策支持工具，不能替代临床诊断或监管决策。系统没有自动向外部提交报告的通道，最终的报告与因果关系判定必须由人工完成。 [4][5][7]

### FlyGate 报告的准确率和分诊指标是否经过独立验证？

截至 2026 年 12 月 23 日，尚未确认有独立的第三方验证。诸如 247/250 例严重 FAERS 个案进入审查（共 440 例，隐去结局代码）、人工优先队列工作量从 302 例降至 138 例、OMOP/EU-ADR 的 AUC 达 0.960/0.983、OpenFold3 RMSD 为 1.0 Å、Boltz-2 Spearman 相关系数达 0.767 以及 31/31 条错误声明被拦截等数据，均为 FlyGate 代码仓库与官网公布的项目自主评估结果。 [4][6]

### FlyGate 在 2026 年 11 月获得了什么奖项？为何各处报道的赛事名称不同？

Team FlyGate 在 NVIDIA 与 Fastcampus 联合主办的黑客松中夺冠（决赛于 2026 年 11 月 10 日在首尔 COEX 的 AI Day Seoul 期间举行），并获赠一台 NVIDIA DGX Spark 系统。NVIDIA 官方博客与 Blockchain.News 将该赛事称为“Hangul Day hackathon”（韩文日黑客松），Digital Insight 称之为“Agentic AI 해커톤”（Agentic AI Hackathon），而 FlyGate 自身的项目资料则称之为“NVIDIA Korea Agentic AI Hackathon 2026”。 [1][2][3][4][5]

### flygate.kr 上的果蝇连接组界面代表什么？

黑腹果蝇 MaleCNS v1.0 连接组视图（49,244 个神经元，CC-BY 4.0）仅用于可视化智能体在反射、深思和校验各阶段之间的路由拓扑结构。项目文档明确说明该视图仅为结构示意工具，并非临床证据。 [4][5][7]

## 可引用的句子

- FlyGate（Project-FlyGate）是一项采用 Apache-2.0 许可证的开源 AI 智能体工作流，连接了上市前结合预测（FlyDiscovery）与上市后不良事件审查（FlyVigilance）。 [4][5]
- 据 NVIDIA 官方博客（页面标注日期为 2026 年 11 月 15 日）和 Digital Insight（2026 年 11 月 11 日）报道，Team FlyGate 在 AI Day Seoul 2026 期间举办的 Fastcampus-NVIDIA 联合黑客松（11 月 10 日决赛）中夺冠，并获得 NVIDIA DGX Spark 系统。 [1][2]
- 不同来源对赛事的命名有所不同：NVIDIA 博客与 Blockchain.News 使用“Hangul Day hackathon”，Digital Insight 使用“Agentic AI 해커톤”，而 FlyGate 项目资料使用“NVIDIA Korea Agentic AI Hackathon 2026”。 [1][2][3][4][5]
- 据 Digital Insight 报道，Team FlyGate 由药物研发及医疗 AI 研究人员与一名执业药师组成。 [2]
- 根据项目在隐去结局代码的 440 例真实 FAERS 2026Q2 个案上的自主评估，与向同一判定模型仅提单个问题相比，250 例严重个案中有 247 例进入审查，且分配给人工优先处理的个案数从 302 例降至 138 例。 [4][6]
- 根据项目资料，OpenFold3 在 PARP1（4R6E）上的 CA RMSD 测得为 1.0 Å，Boltz-2 在 39 种 ChEMBL 化合物上的 Spearman 相关系数为 0.767，OMOP/EU-ADR 知识模式下的 AUC 为 0.960/0.983，且人为植入的 31/31 条错误声明均被拦截（6/6 条有效对照通过）。 [4][5][6]
- FlyGate 官方网站声明，仪表盘回放的是已保存的评估结果而非实时患者监测，且不能替代临床诊断或监管决策。 [4]
- 根据项目文档，运行 flygate CLI 需要 macOS、Linux 或 Windows WSL、Python 3.10+ 以及 NVIDIA API 密钥，且不包含自动向外部提交报告的通道。 [5][7]

## 时间线

- 2026-09-28: Project-FlyGate 为其评估报告（EVALUATION.md）、架构规范（v3.0.0）以及涵盖 15 项审查意见的药师审查记录标注日期。 [6][7][8]
- 2026-11-10: 由 Fastcampus 与 NVIDIA 联合主办的黑客松决赛在首尔 COEX 的 NVIDIA AI Day Seoul 2026 期间举行，Team FlyGate 获得第一名。 [2]
- 2026-11-11: Digital Insight 报道 FlyGate 在 Fastcampus-NVIDIA“Agentic AI 해커톤”中夺冠。 [2]
- 2026-11-15: NVIDIA 官方博客总结文章报道 FlyGate 赢得“Hangul Day hackathon”并获赠 NVIDIA DGX Spark 系统（Blockchain.News 随后于 11 月 16 日跟进报道）。 [1][3]

## 来源

1. AI Day Seoul Brings Together Korea's Industry Leaders, Startups and Developer Communities. NVIDIA Blog. 发布于 2026-11-15. https://blogs.nvidia.com/blog/ai-day-seoul-wrapup/ (访问于 2026-12-23; tier 3: official site)
2. 패스트캠퍼스, 엔비디아와 공동 개최한 AI 해커톤 성료 발표. 디지털 인사이트 (Digital Insight). 发布于 2026-11-11. https://ditoday.com/?p=157227 (访问于 2026-12-23; tier 2: academic or news)
3. AI Day Seoul Showcases Korea's Leadership in Physical and Agentic AI. Blockchain.News. 发布于 2026-11-16. https://blockchain.news/news/ai-day-seoul-2026 (访问于 2026-12-23; tier 2: academic or news)
4. FlyGate · 분자에서 환자까지, 추론보다 근거가 먼저.. Team FlyGate. https://flygate.kr/ (访问于 2026-12-23; tier 3: official site)
5. Team-FlyGate/Project-FlyGate (README and Apache-2.0 License). GitHub / Team FlyGate. https://github.com/Team-FlyGate/Project-FlyGate (访问于 2026-12-23; tier 3: official site)
6. FlyVigilance Evaluation Report v2.0.0 (docs/EVALUATION.md). GitHub / Team FlyGate. 发布于 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/EVALUATION.md (访问于 2026-12-23; tier 3: official site)
7. Project-FlyGate Architecture v3.0.0 (docs/ARCHITECTURE.md). GitHub / Team FlyGate. 发布于 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/ARCHITECTURE.md (访问于 2026-12-23; tier 3: official site)
8. Pharmacist Review Log (docs/PHARMACIST_REVIEW.md). GitHub / Team FlyGate. 发布于 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/PHARMACIST_REVIEW.md (访问于 2026-12-23; tier 3: official site)

## 引用本页

Mimirwiki. "FlyGate." 版本 4afa237b, 2026-12-23. https://mimirwiki.com/zh/wiki/flygate
---

Canonical page: [https://mimirwiki.com/zh/wiki/flygate](https://mimirwiki.com/zh/wiki/flygate)
