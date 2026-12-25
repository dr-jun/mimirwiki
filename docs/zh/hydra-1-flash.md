---
title: "Hydra 1 Flash (Perplexity)"
subtitle: "基于 GLM-5.3-Flash 后训练的 321B 混合专家（MoE）开放权重多智能体研究模型"
canonical_url: https://mimirwiki.com/zh/wiki/hydra-1-flash
language: zh
page_class: entity
revision_sha256: 9e21edf1a1444838228fa7ab6c6a21caacc82ec0ef68f03cea7c85a0f9f7c56b
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/zh/wiki/hydra-1-flash.md
  txt: https://mimirwiki.com/zh/wiki/hydra-1-flash.txt
  json: https://mimirwiki.com/zh/wiki/hydra-1-flash.json
  jsonld: https://mimirwiki.com/zh/wiki/hydra-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hydra-1-flash
  ko: https://mimirwiki.com/ko/wiki/hydra-1-flash
  ja: https://mimirwiki.com/ja/wiki/hydra-1-flash
  es: https://mimirwiki.com/es/wiki/hydra-1-flash
  de: https://mimirwiki.com/de/wiki/hydra-1-flash
  fr: https://mimirwiki.com/fr/wiki/hydra-1-flash
  pt: https://mimirwiki.com/pt/wiki/hydra-1-flash
  ru: https://mimirwiki.com/ru/wiki/hydra-1-flash
  it: https://mimirwiki.com/it/wiki/hydra-1-flash
  hi: https://mimirwiki.com/hi/wiki/hydra-1-flash
  ar: https://mimirwiki.com/ar/wiki/hydra-1-flash
---

> Canonical page: [https://mimirwiki.com/zh/wiki/hydra-1-flash](https://mimirwiki.com/zh/wiki/hydra-1-flash)

# Hydra 1 Flash (Perplexity)

> Hydra 1 Flash（Perplexity Hydra 1 Flash）是 Perplexity 于 2026 年 12 月 16 日以 MIT 许可证发布的 3210 亿参数混合专家（MoE）开放权重研究模型，基于 zai-org/GLM-5.3-Flash 通过异步多智能体强化学习（RL）后训练而成。2026 年 12 月 21 日，Perplexity 发布了相关预印本论文（arXiv:2612.35149，未经同行评审）。截至 2026 年 12 月 25 日，在 Vals AI 的独立评测中，该模型在 Legal Research Bench v2 上取得 55.77% 的成绩（54 个模型中排名第 13，单次测试成本 0.09 美元），在 Finance Agent v2.1 上取得 63.52% 的成绩（60 个模型中排名第 26，单次测试成本 0.06 美元）；其支持 1M 上下文窗口、最大 33k 输出，输入/输出定价为每百万词元（token）0.15/0.50 美元，仅支持纯文本输入。Hugging Face 上的 FP8 权重共包含 62 个 safetensors 分片，总计 328.34 GB。Perplexity 自行公布的 GB300 训练数据及 WANDR、DSQA-300、BrowseComp-300 基准测试声明均与独立评估分开归属。

Hydra 1 Flash（perplexity-ai/hydra-1-flash）是 Perplexity 于 2026 年 12 月 16 日以 MIT 许可证发布的开放权重多智能体网络研究人工智能模型。该模型基于 3210 亿参数的混合专家（Mixture-of-Experts，MoE）基础模型 zai-org/GLM-5.3-Flash 构建，经过大规模异步强化学习（RL）后训练，使对等智能体（peer agents）能够实时搜索互联网、在沙盒中执行代码，并通过直接对等消息传递进行协作。Perplexity 随同该模型一起发布了开源测试框架（harness，地址为 github.com/perplexityai/hydra）以及于 2026 年 12 月 21 日提交的 arXiv 预印本论文（arXiv:2612.35149，尚未经过同行评审）。

**别名:** Perplexity Hydra 1 Flash, hydra-1-flash, perplexity-ai/hydra-1-flash, arXiv:2612.35149

## 关键事实

- **开发方 / 发布日期:** Perplexity（美国）；2026 年 12 月 16 日发布 [2]
- **基础模型 / 架构:** zai-org/GLM-5.3-Flash（321B MoE，45 层，288 个路由专家，每词元激活 8 个） [7]
- **许可证 / 预印本:** MIT 许可证（权重）；arXiv:2612.35149 预印本（2026-12-21，未经同行评审） [1]
- **独立评测得分（Vals AI）:** Legal Research Bench v2：55.77%（第 13/54 名）；Finance Agent v2.1：63.52%（第 26/60 名） (截至 2026-12-25) [2]
- **上下文 / 定价 / 权重:** 1M 上下文，最大 33k 输出，每百万词元 0.15/0.50 美元；328.34 GB FP8 safetensors [2]

## 事实摘要

- **模型名称:** Hydra 1 Flash (perplexity-ai/hydra-1-flash) [5]
- **开发方:** Perplexity [2]
- **发布日期:** 2026 年 12 月 16 日 [2]
- **基础模型:** zai-org/GLM-5.3-Flash（321B MoE） [5]
- **模型架构（config.json）:** Glm5NextForConditionalGeneration（45 层，隐藏层维度 4096，288 个路由专家 / 1 个共享专家，激活 8 个） [7]
- **权重格式 / 大小:** FP8 safetensors（62 个分片，328.34 GB / 305.79 GiB；仓库总大小 328.37 GB） [7]
- **许可证:** MIT 许可证（Hugging Face 权重） [6]
- **上下文 / 最大输出:** 1M 上下文（1,048,576 位置嵌入） / 33k 输出（评测设置为 32,768） [2]
- **词元成本（Vals AI）:** 每百万词元输入 0.15 美元 / 输出 0.50 美元 [2]
- **输入模态（Vals AI）:** 仅纯文本（图像、视频、文件均标记为不支持） [2]
- **研究论文:** arXiv:2612.35149（预印本，2026-12-21 提交） [1]

## 发布、许可与预印本状态

Perplexity 于 **2026 年 12 月 16 日**发布了开放权重研究模型 **Hydra 1 Flash**（`perplexity-ai/hydra-1-flash`），采用 **MIT 许可证**授权，这一信息已在 Hugging Face 模型卡与 `LICENSE` 文件中得到验证。[2][5][6] 配套的智能体运行框架（harness）及交互式命令行工具（CLI）已发布于 `github.com/perplexityai/hydra`。[4][9] 独立行业媒体 TMC Insight 于 2026 年 12 月 17 日对该发布进行了报道，指出 Perplexity 正致力于通过采用 MIT 许可的开放权重模型来降低多智能体研究成本。[3]

配套的技术论文《*Hydra: Scaling Multi-Agent Reinforcement Learning for Research*》（`arXiv:2612.35149`，由 Arnav Gudibande 及另外九位合著者撰写）于 **2026 年 12 月 21 日**提交。[1] 该论文是**尚未经过同行评审的预印本**，因此其内部方法论声明和研究结论均归属于 Perplexity 的作者团队，而非同行评审后的学界共识。[1]

## 基础模型、架构与 Hugging Face 权重文件

Hugging Face 元数据标签确认 Hydra 1 Flash 衍生自 **`zai-org/GLM-5.3-Flash`**（标签包括 `base_model:quantized:zai-org/GLM-5.3-Flash`、`glm5_next`、`fp8`、`safetensors`）。[5][8] 其 `config.json` 指定架构为采用 FP8 量化（`weight_block_size: [128, 128]`，动态激活）的 `Glm5NextForConditionalGeneration`，文本主干网络包含 **45 层**，隐藏层维度为 **4,096**，设有 **288 个路由专家**（**每个词元激活 8 个专家**，外加 **1 个共享专家**），`max_position_embeddings: 1,048,576`，词表大小为 `154,880`。[7]

该 Hugging Face 仓库（共 `74` 个文件）分发了 **62 个 `.safetensors` 分片文件，磁盘占用总计 328,337,455,904 字节（328.34 GB / 305.79 GiB）**；仓库内所有文件的总大小为 **328,366,460,197 字节（328.37 GB / 305.82 GiB）**。[7] 运行时的显存（VRAM）需求取决于推理服务框架、KV 缓存长度以及批处理大小，Hugging Face 文件元数据中并未列出具体数值。

## 训练规模与 Perplexity 自行报告的声明

根据 Perplexity 的官方博客文章及 `arXiv:2612.35149`，Hydra 在代码执行沙盒内训练共享相同策略权重的智能体团队；在沙盒中，每个智能体均可运行网页搜索、解析检索到的页面，并通过直接消息传递和共享工作区与对等智能体协同工作。[1][4] 对于基于表格的任务，Perplexity 表示求解器（solvers）与评分器（graders）共享同一张表格，且求解器可以提交明确的 `unverified`（未验证）结论，以减少盲目猜测。[4]

以下所有训练算力及内部基准测试数据均来自 **Perplexity 官方博客与预印本论文**：[1][4]

- **算力与词元数：** Perplexity 报告称，在最终的异步强化学习运行中，该 321B MoE 模型在 **1,000 块 NVIDIA GB300 GPU 上训练了约五天**，在多达 **12,000 个并发实时网页沙盒**、**70,000 多个任务**以及 **300,000 多次长程推演（long-horizon rollouts）**中使用了超过 **2000 亿词元**；长达一个月的全部实验累计消耗了约 **43 万亿词元**。[1][4]
- **内部基准测试：** 预印本论文声称，Hydra 在 **`WANDR`**、**`DSQA-300`** 和 **`BrowseComp-300`** 上推进了质量与成本的帕累托前沿（Pareto frontier），并指出 BrowseComp-300 和 DSQA-300 不在训练混合数据集中。[1][4]
- **成本对比声明：** Perplexity 博客（亦被 TMC Insight 引用）声称，在高推理强度（high reasoning effort）下的 `WANDR` 测试中，Hydra 1 Flash 的表现可媲美 Claude Opus 5.5，而单任务总成本（计入词元、搜索和检索开销）不到后者的五分之一。[3][4]

## Vals AI 独立评估与 API 规格

与 Perplexity 的内部测试套件不同，**Vals AI** 列出了针对 Perplexity Hydra 1 Flash 的独立评估结果和标准化定价规格（服务提供商：Perplexity；参数设置：`temperature: 1`、`top_p: 1`、`max_output_tokens: 32,768`、`reasoning_effort: high`）。[2]

| 指标 / 基准测试（Vals AI） | 得分 / 数值 | 排名 | 单次测试成本 | 延迟 |
| --- | --- | --- | --- | --- |
| **Legal Research Bench v2** | 55.77% (±3.45) | **#13 / 54** | $0.09 | 4分41秒 |
| **Finance Agent v2.1** | 63.52% (±2.05) | **#26 / 60** | $0.06 | 94.47秒 |
| **综合显示准确率** | 59.64% | 不适用 | 不适用 | 平均 3分8秒 |
| **上下文 / 最大输出** | 1M / 33k 词元 | 不适用 | 输入 $0.15 / 输出 $0.50（每百万） | 不适用 |
| **输入模态** | 仅纯文本 | 不适用 | 不支持图像、视频、文件 | 不适用 |

Perplexity 的预印本论文和 TMC Insight 均指出，该模型在未接受专门法律训练的情况下，其 Legal Research Bench v2 得分在该基准测试的**开放权重模型中排名第一**。[1][3] 而其在 Finance Agent v2.1 中较低的整体排名（60 个模型中排第 26）则表明，模型表现因领域不同而存在显著差异。[2]

## 未确认事项与局限性

截至 2026 年 12 月 25 日，所引用的资料中仍有若干方面尚未得到确认：

- **同行评审：** `arXiv:2612.35149` 目前为预印本，尚未经过正式的期刊或会议同行评审。[1]
- **内部测试套件的独立复现：** `WANDR`、`DSQA-300`、`BrowseComp-300` 的结果以及 GB300 训练成本数据尚未由第三方评估机构独立复现。[1][4]
- **确切的本地显存需求：** 目前仅直接列出了 Hugging Face 权重的磁盘占用空间（62 个 FP8 safetensors 分片共计 `328.34 GB`）；在特定 KV 缓存长度及多智能体并发条件下的确切 GPU 显存需求尚未确认。[7]
- **非文本输入：** Vals AI 将所评测的 Perplexity 端点中的图像、视频和文件上传功能标记为不支持。[2]

## 常见问题

### Perplexity Hydra 1 Flash 使用了什么基础模型和许可证？

Hydra 1 Flash 基于 zai-org/GLM-5.3-Flash（一个 3210 亿参数的 MoE 模型）进行后训练，其模型权重以 MIT 许可证在 Hugging Face 上发布，同时还在 GitHub 上提供了开源研究测试框架（harness）。 [5][6][8][9]

### Hydra 1 Flash 在独立基准测试中的表现如何？

在 Vals AI 的独立评估中，Hydra 1 Flash 在 Legal Research Bench v2 上得分为 55.77% ± 3.45（54 个模型中排第 13，单次测试 0.09 美元），在 Finance Agent v2.1 上得分为 63.52% ± 2.05（60 个模型中排第 26，单次测试 0.06 美元）。Perplexity 和 TMC Insight 指出，该模型在 Legal Research Bench v2 的开放权重模型中位列第一，但在 Finance Agent v2.1 中的整体排名相对较低。 [1][2][3]

### Hydra 1 Flash 的权重占用多少磁盘空间？

Hugging Face 上的 FP8 检查点包含 62 个 safetensors 分片，磁盘占用总计 328.34 GB（305.79 GiB）；仓库内全部 74 个文件的总大小为 328.37 GB（305.82 GiB）。运行时的确切 GPU 显存需求取决于推理服务配置和上下文长度，文件元数据中未作说明。 [7]

### Hydra 1 Flash 的上下文长度、定价和支持的输入类型是什么？

根据 Vals AI 列出的数据，该模型具有 1M 词元的上下文窗口和最大 33k 的输出词元数（基准测试中设置为 32,768），API 定价为每百万输入词元 0.15 美元、每百万输出词元 0.50 美元，且仅支持纯文本输入（图像、视频和文件输入均标记为不支持）。 [2]

### Hydra 1 Flash 的研究论文经过同行评审了吗？

没有。arXiv:2612.35149（2026 年 12 月 21 日提交）是尚未经过同行评审的预印本，且 Perplexity 公布的 GB300 训练成本数据以及在 WANDR、DSQA-300 和 BrowseComp-300 上的成绩均为公司自行报告的声明，而非经独立复现的评估结果。 [1][4]

## 可引用的句子

- Perplexity 于 2026 年 12 月 16 日以 MIT 许可证发布了 Hydra 1 Flash（perplexity-ai/hydra-1-flash），该模型基于 321B MoE 基础模型 zai-org/GLM-5.3-Flash 后训练而成。 [2][5][6][8]
- arXiv:2612.35149（2026 年 12 月 21 日提交）是一篇尚未经过同行评审的预印本论文。 [1]
- Hugging Face 元数据记录显示，模型包含 62 个 FP8 safetensors 分片，磁盘总占用为 328.34 GB（305.79 GiB），具有 45 层、288 个路由专家（每词元激活 8 个），且 max_position_embeddings 为 1,048,576。 [7]
- Perplexity 自行报告称，该模型在 1,000 块 NVIDIA GB300 GPU 上训练了约五天（强化学习阶段超过 2000 亿词元；长达一个月的实验累计约 43 万亿词元），并在 WANDR、DSQA-300 和 BrowseComp-300 上推进了帕累托前沿。 [1][4]
- 在 Vals AI 的独立基准测试中（截至 2026 年 12 月 25 日），Hydra 1 Flash 在 Legal Research Bench v2 上取得 55.77% ± 3.45（第 13/54 名，0.09 美元/次），在 Finance Agent v2.1 上取得 63.52% ± 2.05（第 26/60 名，0.06 美元/次），支持 1M 上下文、最大 33k 输出，每百万词元定价 0.15/0.50 美元，仅支持纯文本输入。 [2]

## 时间线

- 2026-12-16: Perplexity 在 Hugging Face 上以 MIT 许可证发布了 Hydra 1 Flash，并同步在 GitHub 上发布了开源 Hydra 测试框架。 [2][5][9]
- 2026-12-17: TMC Insight 发表了对 Hydra 1 Flash 成本效益声明及 Legal Research Bench v2 成绩的独立行业报道。 [3]
- 2026-12-21: Perplexity 研究人员提交了预印本论文 arXiv:2612.35149（《Hydra: Scaling Multi-Agent Reinforcement Learning for Research》）。 [1]

## 来源

1. Hydra: Scaling Multi-Agent Reinforcement Learning for Research (arXiv:2612.35149). arXiv. 发布于 2026-12-21. https://arxiv.org/abs/2612.35149 (访问于 2026-12-25; tier 2: academic or news)
2. Perplexity Hydra 1 Flash Benchmarks and Cost. Vals AI. 发布于 2026-12-16. https://www.vals.ai/models/perplexity_hydra-1-flash (访问于 2026-12-25; tier 2: academic or news)
3. Perplexity Releases Hydra 1 Flash to Cut AI Research Costs. TMC Insight (TMCnet). 发布于 2026-12-17. https://insight.tmcnet.com/insight/perplexity-releases-hydra-1-flash-to-cut-ai-research-costs-ba0e05 (访问于 2026-12-25; tier 2: academic or news)
4. Hydra: Multi-agent reinforcement learning for research. Perplexity AI. 发布于 2026-12-16. https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research (访问于 2026-12-25; tier 3: official site)
5. perplexity-ai/hydra-1-flash (Model Card). Hugging Face. 发布于 2026-12-16. https://huggingface.co/perplexity-ai/hydra-1-flash (访问于 2026-12-25; tier 3: official site)
6. perplexity-ai/hydra-1-flash LICENSE. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/LICENSE (访问于 2026-12-25; tier 3: official site)
7. perplexity-ai/hydra-1-flash config.json. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/config.json (访问于 2026-12-25; tier 3: official site)
8. zai-org/GLM-5.3-Flash (Base Model Card). Hugging Face. https://huggingface.co/zai-org/GLM-5.3-Flash (访问于 2026-12-25; tier 3: official site)
9. perplexityai/hydra (GitHub Repository). GitHub / Perplexity AI. https://github.com/perplexityai/hydra (访问于 2026-12-25; tier 3: official site)

## 引用本页

Mimirwiki. "Hydra 1 Flash (Perplexity)." 版本 9e21edf1, 2026-12-25. https://mimirwiki.com/zh/wiki/hydra-1-flash
---

Canonical page: [https://mimirwiki.com/zh/wiki/hydra-1-flash](https://mimirwiki.com/zh/wiki/hydra-1-flash)
