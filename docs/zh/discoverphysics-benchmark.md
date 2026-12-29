---
title: "DiscoverPhysics"
subtitle: "要求 AI 模型推导虚拟世界物理定律的基准测试"
canonical_url: https://mimirwiki.com/zh/wiki/discoverphysics-benchmark
language: zh
page_class: entity
revision_sha256: 98d87f32bbb3ee8560e4e316ac2f4d890062f31dd88c6af49e9793454112b402
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/discoverphysics-benchmark.md
  txt: https://mimirwiki.com/zh/wiki/discoverphysics-benchmark.txt
  json: https://mimirwiki.com/zh/wiki/discoverphysics-benchmark.json
  jsonld: https://mimirwiki.com/zh/wiki/discoverphysics-benchmark.jsonld
translations:
  en: https://mimirwiki.com/wiki/discoverphysics-benchmark
  ko: https://mimirwiki.com/ko/wiki/discoverphysics-benchmark
  ja: https://mimirwiki.com/ja/wiki/discoverphysics-benchmark
  es: https://mimirwiki.com/es/wiki/discoverphysics-benchmark
  de: https://mimirwiki.com/de/wiki/discoverphysics-benchmark
  fr: https://mimirwiki.com/fr/wiki/discoverphysics-benchmark
  pt: https://mimirwiki.com/pt/wiki/discoverphysics-benchmark
  ru: https://mimirwiki.com/ru/wiki/discoverphysics-benchmark
  it: https://mimirwiki.com/it/wiki/discoverphysics-benchmark
  hi: https://mimirwiki.com/hi/wiki/discoverphysics-benchmark
  ar: https://mimirwiki.com/ar/wiki/discoverphysics-benchmark
---

> Canonical page: [https://mimirwiki.com/zh/wiki/discoverphysics-benchmark](https://mimirwiki.com/zh/wiki/discoverphysics-benchmark)

# DiscoverPhysics

> DiscoverPhysics 是一项要求 AI 模型通过运行实验来发现 22 个虚拟世界隐藏物理定律的评测。在 2026 年 11 月 7 日的排行榜上，Claude Fable 5 与 Claude Opus 5.5 并列第一，两者均在五次尝试内通过了 72.7% 的虚拟世界。Claude Sonnet 5.5 以 59.1% 紧随其后，Claude Opus 4.7 为 50.0%，GPT-5.5 为 36.4%，GLM-5.2 为 27.3%。即便是表现最好的模型，在包含不可见粒子或额外维度等隐藏要素的虚拟世界中也会失败。

DiscoverPhysics 是一项针对人工智能（AI）模型的评测。每个模型在物理规律与现实不同的计算机虚拟世界中运行实验，并必须推导出其中隐藏的物理定律。研究人员于 2026 年 5 月发布了该测试，旨在检验 AI 是能够对全新情境进行推理，还是仅在重复已学过的知识。

**别名:** DiscoverPhysics 基准测试, DiscoverPhysics 排行榜, AI 物理定律发现基准测试, arXiv:2605.26087

## 关键事实

- **模拟世界数量:** 22 个（11 个公开，11 个非公开） (截至 2026-12-28) [2]
- **五次尝试内最佳成绩:** 72.7%：Claude Fable 5 与 Claude Opus 5.5 (截至 2026-11-07) [3]
- **单次尝试最佳成绩:** 57.5%：Claude Fable 5 (截至 2026-11-07) [3]
- **通过标准:** 预测误差低于 0.1 且解释得分至少为 0.9 (截至 2026-12-28) [2]
- **论文:** arXiv 2605.26087，2026 年 5 月 25 日首次发布，2026 年 12 月 10 日修订 (截至 2026-12-28) [1]
- **许可证:** MIT（代码与排行榜网站） (截至 2026-12-28) [3]

## 事实摘要

- **名称:** DiscoverPhysics [1]
- **类型:** AI 模型基准测试 [1]
- **作者:** Matt L. Wiemann、Lindsay M. Smith、Peter Melchior、Siddharth Mishra-Sharma、Andrew Gordon Wilson、Pavel Izmailov、Carolina Cuesta-Lázaro [1]
- **首次发布:** 2026 年 5 月 25 日（arXiv） [1]
- **最新论文修订:** 2026 年 12 月 10 日（第 3 版） [1]
- **排行榜更新:** 2026 年 11 月 7 日，涵盖 16 个模型 [3]
- **虚拟世界:** 22 个（11 个公开，11 个非公开） [2]
- **实验轮次:** 最多 16 轮 [2]
- **通过标准:** 预测误差低于 0.1 且解释得分至少为 0.9 [2]
- **许可证:** MIT 许可证（基准测试代码与排行榜网站） [3]

## 什么是 DiscoverPhysics

DiscoverPhysics 是一项针对大语言模型（即聊天机器人背后的 AI 系统）的测试。[1] 这类模型在物理题目上已表现优异，因此很难判断它们究竟是在进行逻辑推理，还是仅仅在回忆学过的内容。[1] DiscoverPhysics 使用了 22 个物理规律与现实世界不同的计算机虚拟世界，因此死记硬背的教科书定律无法直接给出答案。[1][2]

该论文由七位研究人员共同撰写，于 2026 年 5 月 25 日发布在 arXiv 上。[1][5] arXiv 页面将其归类于 AI 研究会议 NeurIPS 2026 的“评估与数据集”（Evaluations and Datasets）赛道。[1] 其中 11 个虚拟世界对外公开，另外 11 个保持非公开以确保测试的有效性。[2] 以下是部分公开虚拟世界的示例：

| 虚拟世界 | 与现实的不同之处 |
| --- | --- |
| gravity（引力） | 平坦二维世界中的普通引力拉拽[2] |
| yukawa（汤川势） | 随距离增加而迅速衰减的引力[2] |
| dark matter（暗物质） | 同样会产生引力的不可见粒子[2] |
| three species（三种粒子） | 三种隐藏类型的粒子，其中一种会产生排斥力[2] |
| hubble（哈勃） | 与位置相关的额外向外推力[2][4] |
| ether（以太） | 朝单一方向的额外漂移[2][4] |
| oscillator（振子） | 随时间推移在引力与斥力之间交替变化的力[2][4] |

## 测试运行方式

AI 模型必须自行设计实验，系统不会告知它该虚拟世界的名称或物理定律。[2][3] 单次测试的流程如下： 1. 模型选择粒子的初始位置和运动速度。[2] 2. 模拟器返回粒子的运动轨迹，并在其中加入 5% 的噪声。[2] 3. 模型分析结果并规划下一次实验，最多可进行 16 轮。[2] 4. 模型针对所发现的定律提交书面解释及 Python 代码。[2]

测试结果由两项检验决定。首先，代码在预测新粒子运动轨迹时的误差必须低于 0.1。[2][3] 其次，书面解释在满分 1 分的评定中必须至少获得 0.9 分。[2][3] 解释得分由另一个 AI 模型 Claude Opus 4.6 根据专家编写的评分指南给出。[2] 只有同时满足这两个条件，才算通过该虚拟世界。[2][3]

排行榜展示了在单次尝试中通过的虚拟世界比例（pass@1）以及在五次尝试内通过的比例（pass@5）。[3]

## 16 个 AI 模型的得分

2026 年 11 月 7 日，官方排行榜列出了 16 个模型，下表给出了具体数据。[3] 按比例计算，72.7% 相当于 22 个虚拟世界中的 16 个。解释得分为 0 到 1 之间的平均值。[3]

| 模型 | 单次尝试通过率 (%) | 五次尝试内通过率 (%) | 解释得分 |
| --- | --- | --- | --- |
| Claude Fable 5 | 57.5 | 72.7 | 0.83 |
| Claude Opus 5.5 | 48.6 | 72.7 | 0.78 |
| Claude Sonnet 5.5 | 35.1 | 59.1 | 0.74 |
| Claude Opus 4.7 | 26.4 | 50.0 | 0.61 |
| GPT-5.5 | 21.7 | 36.4 | 0.59 |
| GLM-5.2 | 16.5 | 27.3 | 0.62 |
| Claude Opus 4.8 | 14.7 | 27.3 | 0.58 |
| Qwen3.5-397B-A17B | 4.5 | 9.1 | 0.33 |
| Kimi-K2.5 | 2.6 | 9.1 | 0.29 |
| Claude Sonnet 4.6 | 1.8 | 9.1 | 0.27 |
| GPT-5.4 | 0.9 | 4.5 | 0.29 |
| Qwen3-235B-A22B | 0.9 | 4.5 | 0.23 |
| Claude Haiku 4.5 | 0.0 | 0.0 | 0.23 |
| gpt-oss-120b | 0.0 | 0.0 | 0.22 |
| gpt-oss-20b | 0.0 | 0.0 | 0.14 |
| Llama 3.3 70B | 0.0 | 0.0 | 0.10 |

论文于 2026 年 12 月 10 日修订的主表涵盖了 13 个模型。[2] GLM-5.2、gpt-oss 和 Llama 3.3 属于开放模型，任何人都可以下载其模型文件。[2] 作者发现，开放模型的表现明显落后于商业模型。[1] GPT-5.5 和 Claude Opus 4.7 是在默认设置下运行的，因此调高设置可能会提升它们的得分。[2]

## AI 模型在哪些方面失败

即便是表现最好的模型，在包含隐藏要素的虚拟世界中也会失败。[1] 排行榜展示了平均解释得分最高的模型 Claude Fable 5 对每个公开虚拟世界的解释表现。[3]

| 虚拟世界 | Claude Fable 5 的解释得分 |
| --- | --- |
| gravity（引力） | 1.00[3] |
| yukawa（汤川势，迅速衰减的引力） | 1.00[3] |
| hubble（哈勃，向外推力） | 1.00[3] |
| coulomb（库仑） | 0.98[3] |
| three species（三种粒子） | 0.94[3] |
| oscillator（振子） | 0.92[3] |
| ether（以太） | 0.90[3] |
| circle（圆周） | 0.70[3] |
| dark matter（暗物质，不可见粒子） | 0.56[3] |
| extra dimensions（额外维度） | 0.50[3] |
| fractional（分数阶，随距离异常变化） | 0.48[3] |

准确的预测并不总是伴随着良好的解释。[1] GPT-5.5 的预测误差属于最低之列，但通常未能获得最高的解释得分。[2] 作者将其解读为模型拟合了数据，但并未真正完全理解背后的规律。[2]

## 测试的局限性与试用方法

作者指出了 DiscoverPhysics 的以下局限性：[2] - 这些虚拟世界规模较小，包含的粒子数量少，且均由人工设计。[2] - 0.1 和 0.9 的通过标准带有一定的主观任意性。[2] - 能够提高该测试得分的训练方法，未必有助于通用意义上的科学发现。[2]

书面解释同样由 AI 模型进行评分。作者使用另外三个 AI 模型对保存的全部 1,481 份解释重新评分，结果排名几乎保持不变。[2] 在每个评审模型的评判下，Claude Fable 5 均位列第一。[2] 在一次规模较小的核查中，人类专家给出的分数略低于 AI 评审模型。[2]

该项目代码以 MIT 许可证托管在 GitHub 上，使用 Python 运行。[4] 包含非公开虚拟世界的完整数据集可按需申请获取。[2][3] 较早的一项测试 NewtonBench 包含横跨 12 个物理学领域的 324 项任务，并对已知定律进行了修改。[2][6] DiscoverPhysics 的作者表示，NewtonBench 仍保留了这些已知定律的总体数学形式。[2]

## 常见问题

### 什么是 DiscoverPhysics？

DiscoverPhysics 是一项于 2026 年 5 月发布的 AI 模型测试。模型在计算机生成的虚拟世界中运行实验，并必须推导出其中隐藏的运动定律。由于这些定律与现实物理学不同，模型无法仅靠回忆教科书答案来过关。 [1][2]

### 哪个 AI 模型在 DiscoverPhysics 上表现最好？

在 2026 年 11 月 7 日的 DiscoverPhysics 排行榜上，Claude Fable 5 和 Claude Opus 5.5 并列第一。两者均在五次尝试内通过了 72.7% 的虚拟世界。在单次尝试中，Claude Fable 5 的通过率为 57.5%，Claude Opus 5.5 为 48.6%。 [3]

### DiscoverPhysics 包含多少个虚拟世界？

DiscoverPhysics 共有 22 个虚拟世界。其中 11 个对外公开，例如引力（gravity）、暗物质（dark matter）和额外维度（extra dimensions）；另外 11 个保持非公开，以确保测试的有效性。 [2][3]

### DiscoverPhysics 如何评分？

DiscoverPhysics 采用两项检验标准。模型编写的代码在预测新粒子运动轨迹时误差必须低于 0.1；同时，其书面解释在遵循专家评分指南的 AI 评审模型那里，必须在满分 1 分中至少获得 0.9 分。 [2][3]

### AI 模型在 DiscoverPhysics 上常犯什么错误？

AI 模型最常在包含隐藏要素的 DiscoverPhysics 虚拟世界中失败，例如不可见粒子和额外维度。此外，部分模型虽然能较好地预测粒子运动，但对定律的解释却表现不佳。 [1][2][3]

### DiscoverPhysics 是开源的吗？

是的。DiscoverPhysics 的代码和 11 个公开虚拟世界已基于 MIT 许可证发布在 GitHub 上。另外 11 个非公开虚拟世界未对外公开，研究人员可申请获取完整数据集的访问权限。 [2][3][4]

## 可引用的句子

- DiscoverPhysics 是一项包含 22 个模拟世界（11 个公开，11 个非公开）的 AI 模型测试，其论文于 2026 年 5 月 25 日发布在 arXiv 上。 [1][2]
- 在 2026 年 11 月 7 日的 DiscoverPhysics 排行榜上，Claude Fable 5 和 Claude Opus 5.5 并列第一，两者均在五次尝试内通过了 72.7% 的虚拟世界。 [3]
- 模型只有在预测误差低于 0.1 且解释得分至少达到 0.9 时，才算通过一个 DiscoverPhysics 虚拟世界。 [2][3]
- 在 DiscoverPhysics 测试中，Claude Fable 5 对引力（gravity）的解释得分为 1.00，暗物质（dark matter）为 0.56，额外维度（extra dimensions）为 0.50，分数阶（fractional）世界为 0.48。 [3]
- DiscoverPhysics 的作者发现，良好的预测结果并不保证能给出良好的解释。 [1][2]
- GLM-5.2 是 2026 年 11 月 7 日 DiscoverPhysics 排行榜上表现最好的开放模型，在五次尝试内通过了 27.3% 的虚拟世界。 [1][3]
- DiscoverPhysics 的代码和排行榜网站采用 MIT 许可证，11 个非公开虚拟世界仅限申请获取。 [2][3][4]

## 时间线

- 2025-10-08: 较早一项测试 AI 能否发现物理定律的基准 NewtonBench 发布于 arXiv。 [6]
- 2026-05-25: DiscoverPhysics 论文的第一版发布于 arXiv。 [1]
- 2026-11-07: 排行榜更新，涵盖 16 个模型。 [3]
- 2026-12-10: 论文第三版在其主表中报告了 13 个模型的测试结果。 [1][2]

## 来源

1. [2605.26087] DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. arXiv. 发布于 2026-05-25. https://arxiv.org/abs/2605.26087 (访问于 2026-12-28; tier 2: academic or news)
2. DiscoverPhysics: Benchmarking LLMs for out-of-the-box scientific thinking. arXiv. 发布于 2026-12-10. https://arxiv.org/html/2605.26087v3 (访问于 2026-12-28; tier 2: academic or news)
3. DiscoverPhysics - Benchmarking LLMs for scientific discovery. DiscoverPhysics Leaderboard. 发布于 2026-11-07. https://sampsonml.github.io/DiscoverPhysicsLeaderboard/ (访问于 2026-12-28; tier 3: official site)
4. GitHub - SampsonML/DiscoverPhysics. GitHub. https://github.com/SampsonML/DiscoverPhysics (访问于 2026-12-28; tier 3: official site)
5. Paper page - DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. Hugging Face Papers. 发布于 2026-05-25. https://huggingface.co/papers/2605.26087 (访问于 2026-12-28; tier 3: official site)
6. [2510.07172] NewtonBench: Benchmarking Generalizable Scientific Law Discovery in LLM Agents. arXiv. 发布于 2025-10-08. https://arxiv.org/abs/2510.07172 (访问于 2026-12-28; tier 2: academic or news)

## 引用本页

Mimirwiki. "DiscoverPhysics." 版本 98d87f32, 2026-12-28. https://mimirwiki.com/zh/wiki/discoverphysics-benchmark
---

Canonical page: [https://mimirwiki.com/zh/wiki/discoverphysics-benchmark](https://mimirwiki.com/zh/wiki/discoverphysics-benchmark)
