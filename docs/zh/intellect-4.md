---
title: "INTELLECT-4"
subtitle: "由 Prime Intellect 发布的基于 MIT 许可证的 2840 亿参数（130 亿激活参数）递归语言模型"
canonical_url: https://mimirwiki.com/zh/wiki/intellect-4
language: zh
page_class: entity
revision_sha256: 551cb51358274f16cab21fb7591975d9447c3aad39ed0ba5920e7509d0a114ac
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/intellect-4.md
  txt: https://mimirwiki.com/zh/wiki/intellect-4.txt
  json: https://mimirwiki.com/zh/wiki/intellect-4.json
  jsonld: https://mimirwiki.com/zh/wiki/intellect-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/intellect-4
  ko: https://mimirwiki.com/ko/wiki/intellect-4
  ja: https://mimirwiki.com/ja/wiki/intellect-4
  es: https://mimirwiki.com/es/wiki/intellect-4
  de: https://mimirwiki.com/de/wiki/intellect-4
  fr: https://mimirwiki.com/fr/wiki/intellect-4
  pt: https://mimirwiki.com/pt/wiki/intellect-4
  ru: https://mimirwiki.com/ru/wiki/intellect-4
  it: https://mimirwiki.com/it/wiki/intellect-4
  hi: https://mimirwiki.com/hi/wiki/intellect-4
  ar: https://mimirwiki.com/ar/wiki/intellect-4
---

> Canonical page: [https://mimirwiki.com/zh/wiki/intellect-4](https://mimirwiki.com/zh/wiki/intellect-4)

# INTELLECT-4

> INTELLECT-4 是 Prime Intellect 于 2026 年 12 月 18 日在 MIT 许可证下发布的纯文本 2840 亿总参数（130 亿激活参数）混合专家（MoE）模型，面向长时智能体任务，配备 100 万词元上下文窗口、MXFP8 权重及三档推理强度（low、high、max）。在 Prime Intellect 自行发布的 14 项基准测试表（各模型使用不同运行框架）中，INTELLECT-4 总体平均得分为 54.3%，在 7 项测试中排名第一（含 1 项并列），但其编程平均得分为 43.2%，落后于 Inkling 2 Small（45.8%）和 GLM-5.3 Flash（45.0%）。

INTELLECT-4（亦写作 PrimeIntellect/INTELLECT-4）是由 Prime Intellect 于 2026 年 12 月 18 日在 MIT 许可证下发布的混合专家（MoE）递归语言模型（RLM），总参数量为 2840 亿，每个词元（token）的激活参数量为 130 亿，拥有 100 万词元的上下文窗口。INTELLECT-4 基于 DeepSeek-V4-Flash-Base 在 Prime Intellect 的 Model Factory 技术栈上进行后训练，仅支持纯文本，主要以 MXFP8 精度分发，并与 Prime Agent 运行框架（harness）协同设计，可在持久化内核中编写并执行 Python 代码、从代码中调用工具、压缩自身上下文，以及将子任务委派给子智能体。其配套技术报告（arXiv:2612.35428）于 2026 年 12 月 21 日提交，并于 2026 年 12 月 22 日修订为 v2 版本。

**别名:** PrimeIntellect/INTELLECT-4, arXiv:2612.35428, 인텔렉트-4

## 关键事实

- **发布与报告日期:** 模型发布于 2026-12-18；arXiv:2612.35428 v1 提交于 2026-12-21，v2 修订于 2026-12-22 [3]
- **架构与规模:** 总参数 284B、激活参数 13B 的 MoE 架构；100 万词元上下文；纯文本；MXFP8 精度 [2]
- **基座模型与许可证:** DeepSeek-V4-Flash-Base；MIT 许可证 [2]
- **强化学习训练规模:** 在 456 块 B200 GPU 上运行 9.5 天、共 1,130 步（超过 500 万次轨迹采样） [1]
- **总体与编程平均分:** 总体 54.3%（14 项中 7 项领先，含 1 项并列）；编程 43.2%（官方自测，混合运行框架） (截至 2026-12-18) [1]

## 事实摘要

- **开发机构:** Prime Intellect [1]
- **模型发布日期:** 2026-12-18 [1]
- **技术报告:** arXiv:2612.35428（v1 2026-12-21，v2 2026-12-22；共 53 页） [3]
- **模型架构:** 混合专家模型（Mixture-of-Experts，DeepSeek-V4-Flash） [2]
- **参数规模:** 总计 284B / 每词元激活 13B [2]
- **基座模型:** deepseek-ai/DeepSeek-V4-Flash-Base [8]
- **上下文窗口 / 模态:** 100 万词元（1M tokens） / 纯文本 [2]
- **精度 / 权重:** MXFP8（另附独立 BF16 仓库链接） [2]
- **推理强度:** low、high、max（默认：max） [2]
- **许可证:** MIT [2]
- **推理部署（vLLM）:** 预计于 vLLM 0.37.0 支持（此前需使用每夜构建版 nightly build） (截至 2026-12-25) [2]

## INTELLECT-4 概览、重要日期与技术规格

Prime Intellect 于 2026 年 12 月 18 日在其官方博客与 Hugging Face（`PrimeIntellect/INTELLECT-4`）上发布了 INTELLECT-4，随后公布了长达 53 页的技术报告《INTELLECT-4: Technical Report》（`arXiv:2612.35428`），其第 1 版于 2026 年 12 月 21 日提交，第 2 版于 2026 年 12 月 22 日修订。[1][2][3] 该模型基于 `deepseek-ai/DeepSeek-V4-Flash-Base`（于 2026 年 4 月 22 日首次在 Hugging Face 发布的基座检查点）进行后训练，并有别于 DeepSeek 系列的其他发布版本，例如同样基于该检查点的对比模型 DeepSeek-V4-Flash-0731。[2][8]

根据官方模型卡说明，INTELLECT-4 采用混合专家（Mixture-of-Experts，MoE）架构，总参数量为 2840 亿，每个词元的激活参数量为 130 亿，支持 100 万词元的上下文窗口，仅接受纯文本输入，并采用 MIT 许可证发布。[2] 模型权重以 MXFP8 精度发布，模型卡中还链接了独立的 BF16 权重仓库（`PrimeIntellect/INTELLECT-4-BF16`）；模型支持三种推理强度模式：`low`、`high` 与 `max`（默认为 `max`）。[2] INTELLECT-4 未提供 Jinja 聊天模板，而是需要使用 Prime Intellect 定制的 `renderers` 库来构建提示词以及解析工具调用和推理轨迹。[2]

## 训练方案与递归语言模型设计

INTELLECT-4 原生作为递归语言模型（RLM）进行训练，并与 Prime Agent 运行框架（harness）协同设计。[1][2] 该模型并非仅依赖纯文本的多轮对话循环，而是在持久化的 Python REPL 内核中运行：它将上下文视作变量，从代码中以编程方式调用工具，自主压缩上下文以突破标称上下文窗口的限制继续执行任务，并为子任务派生子智能体。[1][2][6]

据 Prime Intellect 报告，完整的后训练流水线运行在其 Model Factory 平台上，整合了数据生成、监督微调（SFT）、异步强化学习（RL）和评估流程。[1] Data Factory 生成了 520 万条 SFT 序列以及约 21,400 个涵盖软件工程、终端操作、企业知识工作和科学领域的 RL 任务。[1] 异步强化学习在 456 块 NVIDIA B200 GPU 上持续运行了 9.5 天、共计 1,130 步，生成了超过 500 万次轨迹采样（rollouts）；由于单次轨迹采样最长可持续 48 小时，峰值时有超过 20,000 个并发采样任务在运行，并同时激活了超过 60,000 个隔离的 Prime Sandboxes 微虚拟机（microVM）。[1][3] 全部三个推理强度级别均在同一次强化学习运行中完成训练；在强化学习期间的 DeepSWE 测试中，`max` 档得分从 38.0% 提升至 56.6%（最后五个检查点的平均值），而 `low` 档在减少 33% 词元消耗的情况下，最终得分超过了 `max` 档的初始分数。[1]

## 基准测试结果与评估注意事项

以下所有基准测试数据均来自 Prime Intellect 在 2026 年 12 月 18 日博客文章、模型卡及技术报告中自行公布的 14 项智能体评测套件结果。[1][2][3] 该对比评测并未固定使用相同的智能体运行框架（harness）：Prime Intellect 在 Prime Agent 中评估 INTELLECT-4，在 Claude Code 中评估 GLM-5.3 Flash，在 DeepSeek Harness 中评估 DeepSeek-V4-Flash-0731，在 Pi 中评估 Inkling 2 与 Beam 1.0，且表格中每个单元格均取公开已发表分数与 Prime Intellect 自测分数中的较高值。[1][2]

| 基准测试 | INTELLECT-4 (13B/284B) | GLM-5.3 Flash (18B/320B) | DS-V4-Flash-0731 (13B/284B) | Inkling 2 Small (17B/594B) | Inkling 2 Mini (3.4B/26.4B) | Beam 1.0 (23.4B/501B) |
| --- | --- | --- | --- | --- | --- | --- |
| DeepSWE 1.1 | 58.0 | 63.7 | 54.4 | **72.1** | 48.2 | 44.4 |
| SWE-sweep | **2.35** | 0.76 | 0.47 | 2.24 | 0.54 | 0.47 |
| ProgramBench (alm. res.) | **16.5** | 16.0 | 6.5 | 14.5 | 1.0 | 2.0 |
| Terminal-Bench 2.1 | 81.0 | **84.3** | 82.7 | 81.3 | 71.6 | 80.2 |
| AutomationBench v1.0.6 | **74.5** | 70.0 | 65.3 | 64.1 | 60.0 | 64.9 |
| PI-AutomationBench | **89.5** | 87.6 | 86.9 | 85.8 | 83.9 | 82.8 |
| EnterpriseOps-Gym | 45.0 | 39.9 | 42.7 | **46.8** | 42.0 | 43.3 |
| APEX-Agents 1.1 (pass@1) | **64.3** | 52.8 | 55.3 | 56.2 | 51.9 | 48.8 |
| GDP.pdf 1.0 | 16.3 | 15.4 | 11.0 | **25.2** | 10.5 | 11.6 |
| PI-OfficeQA v2 | **76.3** | 73.1 | 70.8 | **76.3** | 49.0 | 58.7 |
| HLE-Diamond（纯文本） | **68.3** | 42.9 | 63.9 | 64.3 | 42.9 | 40.3 |
| RuneScapeBench (30m log-skill) | 5.19 | 3.83 | 4.20 | 5.01 | 3.93 | **5.26** |
| FutureSim (Brier Skill) | 0.117 | 0.111 | 0.074 | **0.126** | 0.024 | 0.111 |
| GameDevBench | 58.1 | **60.4** | 44.7 | 58.9 | 33.9 | 45.9 |

总体而言，Prime Intellect 报告 INTELLECT-4 的未加权平均分为 54.3%，领先于 Inkling 2 Small（54.0%）、GLM-5.3 Flash（49.3%）、DeepSeek-V4-Flash-0731（48.0%）、Beam 1.0（45.3%）和 Inkling 2 Mini（40.9%）；其中 INTELLECT-4 在 14 项测试中取得 7 项第一（6 项独占第一，并在 PI-OfficeQA v2 上以 76.3 分与 Inkling 2 Small 并列第一），同时在 14 项测试套件中的 13 项上优于同基座的 DeepSeek-V4-Flash-0731。[1][2][3] 然而，在同一分类拆解中，INTELLECT-4 的编程类平均得分为 43.2%，落后于 Inkling 2 Small（45.8%）和 GLM-5.3 Flash（45.0%），而在知识工作类测试中则以 62.0% 领先于 Inkling 2 Small 的 59.8%。[1] 模型卡指出，PI-AutomationBench 和 PI-OfficeQA v2 是经 Prime Intellect 自行审计并修正了任务规范的变体版本；此外，在 GDP.pdf 测试中，该纯文本模型读取的是由 LiteParse 提取的文本。[2] P.K. Sharma 于 2026 年 12 月 19 日发表的独立评述计算指出，INTELLECT-4 领先 Inkling 2 Small 的未四舍五入总体分差仅为 0.35 分（意味着任意单项测试出现 4.9 分的波动即可扭转排名），并报告称当时 Artificial Analysis 与 Vals Index 均未收录 INTELLECT-4。[7]

## 开源技术栈与 vLLM 部署要求

除模型权重外，Prime Intellect 还列出了与 INTELLECT-4 相关的五个开源代码仓库：`prime-rl`、`verifiers`、`prime-agent`、`nano-rlm` 和 `renderers`。[2] `prime-rl` 仓库（Apache 2.0 许可证）提供异步强化学习与监督微调基础设施，支持 FSDP2、vLLM、专家并行与上下文并行、FP8/MXFP8/NVFP4 训练以及 `intellect-4` 训练配方。[4] `verifiers` 库用于管理与 Prime Intellect 的 Environments Hub 及 `prime-rl` 联动的强化学习环境和评估流程。[5] `prime-agent`（MIT 许可证）实现了持久化的 Python REPL 运行框架，支持 `rlm.spawn(...)` 子智能体派生、守护进程支持的连续运行、`/refine` 持续框架状态更新、`/goal` 以及 `/autonomous` 模式；其文档同时警告称，由于模型生成的 Python 代码和 shell 命令均以当前用户权限直接执行，其工作进程和内核进程并非安全沙箱。[6]

在本地私有化部署方面，模型卡说明需通过 vLLM 提供服务，并启用 `--tokenizer-mode intellect4`、`--reasoning-parser intellect4`、`--tool-call-parser intellect4` 和 `--enable-auto-tool-choice` 参数，同时给出了使用 `--tensor-parallel-size 4` 与 `--kv-cache-dtype fp8` 的配置示例。[2] 相关支持代码已合并至 vLLM `main` 分支，预计将随 vLLM `0.37.0` 正式发布；在该版本发布前，用户必须安装 vLLM 每夜构建版（nightly build）。[2] Prime Intellect 建议将采样参数设置为温度（temperature）`1.0` 和 top-p `0.95`。[2] 根据发布博客介绍，用户也可通过 Prime Inference 和 OpenRouter 访问 INTELLECT-4。[1]

## 未确认细节与适用范围

截至 2026 年 12 月 25 日，在所引用的资料中，针对 INTELLECT-4 的 14 项基准测试成绩的独立第三方复现结果、韩语评估表现，以及完整的监督微调（SFT）算力预算或美元训练成本均未得到确认。[1][2][3][7] 官方模型卡指出，除英语之外的完整支持语言列表仍有待最终敲定；同时，Prime Intellect 尚未公开由 Data Factory 生成的 520 万条 SFT 序列或约 21,400 个 RL 任务数据集。[1][2] 此外，公开的发布成绩表也未明确所有竞争模型在 Prime Agent 中运行是否会取得不同分数，或 INTELLECT-4 与各竞争模型在全部 14 项测试套件中使用单一标准化运行框架时的相对表现如何。[1][2][3]

## 常见问题

### 什么是 INTELLECT-4，它是什么时候发布的？

INTELLECT-4 是由 Prime Intellect 于 2026 年 12 月 18 日在 MIT 许可证下发布的 2840 亿参数（130 亿激活参数）递归语言模型。其配套技术报告（arXiv:2612.35428）于 2026 年 12 月 21 日提交，并于 2026 年 12 月 22 日修订至 v2 版本。 [1][2][3]

### INTELLECT-4 的参数规模、上下文窗口和基座模型分别是什么？

INTELLECT-4 采用混合专家（MoE）架构，总参数量为 2840 亿，每词元激活参数量为 130 亿；具备 100 万词元上下文窗口，仅支持纯文本输入，提供 MXFP8 权重（另附 BF16 仓库链接）以及三种推理强度模式（low、high 和 max）。该模型基于 deepseek-ai/DeepSeek-V4-Flash-Base 进行后训练。 [2][8]

### INTELLECT-4 比 Inkling 2 Small 和 GLM-5.3 Flash 更强吗？

在 Prime Intellect 自行发布的 14 项基准测试表（各模型采用不同运行框架）中，INTELLECT-4 以 54.3% 的总体平均分排名第一，高于 Inkling 2 Small（54.0%）和 GLM-5.3 Flash（49.3%），并在 14 项测试中领先 7 项（含 1 项并列）。但在编程基准测试中，INTELLECT-4 的平均分为 43.2%，落后于 Inkling 2 Small（45.8%）和 GLM-5.3 Flash（45.0%），且目前尚无经确认的独立第三方基准复现结果。 [1][2][7]

### 如何使用 vLLM 在本地运行 INTELLECT-4？

使用 vLLM 自托管部署 INTELLECT-4 时，需开启 intellect4 分词器模式（tokenizer mode）、推理解析器（reasoning parser）和工具调用解析器（tool-call parser）参数；官方支持预计包含在 vLLM 0.37.0 中（在此之前需安装 vLLM 每夜构建版）。模型卡示例采用了 4 路张量并行和 FP8 KV 缓存，推荐采样参数为 temperature 1.0 与 top-p 0.95。 [2]

### Prime Intellect 随 INTELLECT-4 发布了哪些开源工具？

除采用 MIT 许可证的模型权重外，Prime Intellect 还配套发布了 prime-rl（Apache 2.0 异步 RL/SFT 框架）、verifiers（RL 环境库）、prime-agent（MIT 许可证 RLM 运行框架）、nano-rlm 和 renderers。训练数据集本身则未列为公开资源。 [1][2][4][5][6]

### INTELLECT-4 是如何训练出来的？

INTELLECT-4 先在 520 万条 Data Factory 序列上进行了监督微调（SFT），随后在 456 块 B200 GPU 上运行了 9.5 天、共 1,130 步的异步强化学习（RL）。该强化学习阶段处理了约 21,400 个任务，并在峰值超过 60,000 个隔离微虚拟机中生成了超过 500 万次轨迹采样。 [1][3]

## 可引用的句子

- Prime Intellect 于 2026 年 12 月 18 日在 MIT 许可证下发布了 INTELLECT-4，并于 2026 年 12 月 21 日提交了技术报告 arXiv:2612.35428（2026 年 12 月 22 日修订为 v2）。 [1][2][3]
- INTELLECT-4 是一款基于 DeepSeek-V4-Flash-Base 后训练的纯文本混合专家（MoE）模型，拥有 2840 亿总参数和 130 亿激活参数、100 万词元上下文窗口、MXFP8 权重，以及 low、high 和 max 三档推理强度设置。 [2][8]
- INTELLECT-4 的异步强化学习在 456 块 NVIDIA B200 GPU 上运行了 9.5 天、共 1,130 步，轨迹采样超过 500 万次。 [1][3]
- 在 Prime Intellect 自行发布的 14 项基准测试对比（各模型采用不同运行框架）中，INTELLECT-4 总体平均得分为 54.3%（在 14 项中领先 7 项，含在 PI-OfficeQA v2 上以 76.3 分并列第一），知识工作类平均得分为 62.0%。 [1][2][3]
- 在 Prime Intellect 的同一基准测试分类统计中，INTELLECT-4 在编程基准测试上的平均得分为 43.2%，落后于 Inkling 2 Small（45.8%）和 GLM-5.3 Flash（45.0%）。 [1]
- 使用 vLLM 部署 INTELLECT-4 需要指定 intellect4 分词器模式、推理解析器和工具调用解析器；相关支持预计于 vLLM 0.37.0 提供，在此之前需使用每夜构建版（nightly build）。 [2]

## 时间线

- 2026-04-22: deepseek-ai 在 Hugging Face 上发布 DeepSeek-V4-Flash-Base 检查点。 [8]
- 2026-12-18: Prime Intellect 发布 INTELLECT-4 模型权重（MIT 许可证）并同步发表官方发布博客。 [1][2]
- 2026-12-21: Prime Intellect 提交《INTELLECT-4: Technical Report》技术报告（arXiv:2612.35428 v1）。 [3]
- 2026-12-22: 《INTELLECT-4: Technical Report》修订至第 2 版（arXiv:2612.35428v2）。 [3]

## 来源

1. INTELLECT-4. Prime Intellect. 发布于 2026-12-18. https://www.primeintellect.ai/blog/intellect-4 (访问于 2026-12-25; tier 3: official site)
2. PrimeIntellect/INTELLECT-4 · Hugging Face. Prime Intellect (Hugging Face). 发布于 2026-12-18. https://huggingface.co/PrimeIntellect/INTELLECT-4 (访问于 2026-12-25; tier 3: official site)
3. [2612.35428] INTELLECT-4: Technical Report. arXiv. 发布于 2026-12-21. https://arxiv.org/abs/2612.35428 (访问于 2026-12-25; tier 2: academic or news)
4. GitHub - PrimeIntellect-ai/prime-rl: Agentic RL Training at Scale. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-rl (访问于 2026-12-25; tier 3: official site)
5. GitHub - PrimeIntellect-ai/verifiers: Our library for RL environments and evaluations. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/verifiers (访问于 2026-12-25; tier 3: official site)
6. GitHub - PrimeIntellect-ai/prime-agent: A self-improving RLM agent for general and long-running work. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-agent (访问于 2026-12-25; tier 3: official site)
7. Prime Intellect: INTELLECT-4 leads 7 of 14 rows of its own table | P.K. Sharma. P.K. Sharma. 发布于 2026-12-19. https://www.pk-sharma.com/briefing/prime-intellect-says-intellect-4-284b-open-model-leads-7-of-14-rows-of-its-own-table-one-a-tie (访问于 2026-12-25; tier 2: academic or news)
8. deepseek-ai/DeepSeek-V4-Flash-Base · Hugging Face. DeepSeek (Hugging Face). 发布于 2026-04-22. https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Base (访问于 2026-12-25; tier 3: official site)

## 引用本页

Mimirwiki. "INTELLECT-4." 版本 551cb513, 2026-12-25. https://mimirwiki.com/zh/wiki/intellect-4
---

Canonical page: [https://mimirwiki.com/zh/wiki/intellect-4](https://mimirwiki.com/zh/wiki/intellect-4)
