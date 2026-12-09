---
title: "MiniMax M4"
subtitle: "MiniMax 于 2026 年 12 月发布的原生多模态混合专家基础模型"
canonical_url: https://mimirwiki.com/zh/wiki/minimax-m4
language: zh
page_class: entity
revision_sha256: e56c836fd70e504eff7a64fef70cdcd2a07f73c4c531ac6086bfe3de42416c37
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/minimax-m4.md
  txt: https://mimirwiki.com/zh/wiki/minimax-m4.txt
  json: https://mimirwiki.com/zh/wiki/minimax-m4.json
  jsonld: https://mimirwiki.com/zh/wiki/minimax-m4.jsonld
translations:
  en: https://mimirwiki.com/wiki/minimax-m4
  ko: https://mimirwiki.com/ko/wiki/minimax-m4
  ja: https://mimirwiki.com/ja/wiki/minimax-m4
  es: https://mimirwiki.com/es/wiki/minimax-m4
  de: https://mimirwiki.com/de/wiki/minimax-m4
  fr: https://mimirwiki.com/fr/wiki/minimax-m4
  pt: https://mimirwiki.com/pt/wiki/minimax-m4
  ru: https://mimirwiki.com/ru/wiki/minimax-m4
  it: https://mimirwiki.com/it/wiki/minimax-m4
  hi: https://mimirwiki.com/hi/wiki/minimax-m4
  ar: https://mimirwiki.com/ar/wiki/minimax-m4
---

> Canonical page: [https://mimirwiki.com/zh/wiki/minimax-m4](https://mimirwiki.com/zh/wiki/minimax-m4)

# MiniMax M4

> MiniMax M4 是 MiniMax 于 2026 年 12 月 3 日推出的原生多模态混合专家（MoE）旗舰模型。它拥有 2.74 万亿个参数，每个词元激活 660 亿个参数，上下文窗口为 100 万个词元，设计目标是在算力受限的条件下跨异构芯片生态运行。截至 2026 年 12 月 6 日，可通过 MiniMax API、M Plan 和 MiniMax Code 使用。API 每百万词元的输入和输出价格分别为 0.80 美元和 3.10 美元，官方已宣布后续将开放模型权重。

MiniMax M4（模型 ID：MiniMax-M4）是总部位于中国上海的 MiniMax 开发的原生多模态混合专家（MoE）人工智能模型，总参数量为 2.74 万亿，每个词元激活 660 亿个参数，上下文窗口为 100 万个词元。

**别名:** MiniMax-M4

## 关键事实

- **开发者:** MiniMax（中国上海） [7]
- **发布日期:** 2026-12-03（API 和平台） [3]
- **参数量:** 总计 2.74 万亿，每个词元激活 660 亿（MoE） [1]
- **上下文窗口:** 100 万个词元 [5]
- **API 定价:** 每百万词元：输入 0.80 美元，输出 3.10 美元 (截至 2026-12-03) [4]

## 事实摘要

- **开发者:** MiniMax [1]
- **模型 ID:** MiniMax-M4 [5]
- **架构:** 原生多模态混合专家（MoE） [1]
- **总参数量:** 2.74 万亿 [1]
- **激活参数量:** 每个词元 660 亿 [1]
- **上下文窗口:** 100 万个词元 [5]
- **API 兼容性:** 兼容 Anthropic 和 OpenAI 的 API [5]
- **权重开放状态:** 已宣布后续开放权重 (截至 2026-12-06) [5]

## MiniMax M4 的架构与面向算力约束的设计

MiniMax M4 是原生多模态混合专家（MoE）模型，总参数量为 2.74 万亿，每个词元激活 660 亿个参数，因而能在保持较大模型容量的同时，避免为每个词元承担稠密推理的计算开销。[1][5][7] 该模型支持 100 万个词元的上下文窗口，并可通过 `effort` 参数调节推理深度。[5]

MiniMax 在 2026 年 12 月 4 日发布的研究博文中表示，M4 针对不同系列的异构芯片采用了软硬件协同设计。由于强化学习和评估占研发总算力的 30% 至 40%，模型引入 MSA2 和 MFlashKV 等架构组件，以降低对高带宽内存（HBM）容量的依赖，同时兼顾训练与推理效率。[1]

## MiniMax M4 的 API 接入、定价与权重开放状态

MiniMax 于 2026 年 12 月 3 日通过 MiniMax API、M Plan 订阅和 MiniMax Code 推出 MiniMax M4，提供兼容 Anthropic（`https://api.minimax.io/anthropic`）和 OpenAI（`https://api.minimax.io/v1`）的 API 端点。[3][5]

根据 MiniMax 于 2026 年 12 月 3 日发布的定价文档，MiniMax-M4 每百万输入词元收费 0.80 美元，每百万输出词元收费 3.10 美元，每百万从提示词缓存读取的词元收费 0.05 美元。相比之下，MiniMax-M3.1-Flash 每百万输入和输出词元的价格分别为 0.15 美元和 0.60 美元。[4] MiniMax 将 M4 定位为开放权重的旗舰模型，并在 GitHub 上维护一个包含技术报告的公开仓库。官方文档显示，可下载的模型权重将于后续发布。[2][5][6]

## 开发者公布的评估结果与目标应用领域

据 MiniMax 介绍，M4 面向需要调用工具的多步骤工作流程，涵盖编程、递归式自我改进（RSI）、芯片与模拟电路设计、金融与商业、计算机操作，以及 3D 建模、游戏和视频制作。[1][5][7] 据 VentureBeat 报道，MiniMax 在其长达 78 页的技术报告中列出 30 项评估，并报告称 M4 在其中 27 项基准测试中取得开放权重模型中的最高分，包括 FrontierCode-AA 2.0 的 33.0 分、SWE-Marathon v1.2 的 44.0 分和 OSWorld v2.1 的 80.0 分。[7] 这些分数来自开发者自行公布的评估，尚无独立第三方复现结果得到确认。[1][7]

## 截至 2026 年 12 月 6 日尚未确认的发布细节

截至 2026 年 12 月 6 日，MiniMax M4 可下载模型权重的具体发布日期、开放权重许可证的最终条款，以及独立第三方对基准测试结果的复现情况均尚未确认。[2][5][7]

## 常见问题

### 为什么 MiniMax M4 的总参数量与激活参数量不同？

MiniMax M4 采用混合专家（MoE）架构，总参数量为 2.74 万亿，每个词元仅激活 660 亿个参数，以兼顾模型容量和推理效率。 [1][7]

### 开发者目前可以通过哪些渠道使用 MiniMax M4？

截至 2026 年 12 月 6 日，可通过付费的 MiniMax API（提供兼容 Anthropic 和 OpenAI 的端点）、M Plan 和 MiniMax Code 使用 MiniMax M4。官方文档显示，可下载的开放权重将于后续发布。 [5][7]

### MiniMax-M4 的 API 如何收费？

截至 2026 年 12 月 3 日，MiniMax API 的定价为每百万输入词元 0.80 美元、每百万输出词元 3.10 美元、每百万从提示词缓存读取的词元 0.05 美元。 [4]

### MiniMax M4 的基准测试分数经过独立验证了吗？

尚未经过已确认的独立验证。已公布的 30 项评估分数来自 MiniMax 自己的技术报告和博文。截至 2026 年 12 月 6 日，独立第三方的复现结果仍未得到确认。 [1][7]

## 可引用的句子

- MiniMax M4 是原生多模态混合专家模型，总参数量为 2.74 万亿，每个词元激活 660 亿个参数，上下文窗口为 100 万个词元。 [1][5]
- MiniMax 于 2026 年 12 月 3 日通过 MiniMax API、M Plan 和 MiniMax Code 发布 MiniMax M4，并宣布后续将提供可下载的模型权重。 [3][5]
- 截至 2026 年 12 月 3 日，MiniMax-M4 API 每百万输入词元收费 0.80 美元，每百万输出词元收费 3.10 美元，每百万从缓存读取的词元收费 0.05 美元。 [4]
- MiniMax 表示，在 M4 开发期间，强化学习和评估占研发总算力的 30% 至 40%。 [1]
- MiniMax 的技术报告使用 30 项基准测试评估 M4，其中开发者公布的分数包括 OSWorld v2.1 的 80.0 分和 SWE-Marathon v1.2 的 44.0 分。 [7]

## 时间线

- 2026-06-01: MiniMax 发布 MiniMax M3，面向智能体推理、编程和长上下文工作流程。 [3]
- 2026-10-19: MiniMax 发布开放权重的多模态编程模型 MiniMax M3.1 Flash。 [3]
- 2026-12-03: MiniMax 在其 API 平台、M Plan 和 MiniMax Code 上推出 MiniMax M4，每百万词元的输入和输出价格分别为 0.80 美元和 3.10 美元。 [3][4][5]
- 2026-12-04: MiniMax Research 发布 MiniMax M4 技术博文，详细介绍面向异构芯片的协同设计。 [1]

## 来源

1. MiniMax M4: The Intelligence Frontier Under Compute Constraints. MiniMax Research. 发布于 2026-12-04. https://www.minimax.io/blog/m4 (访问于 2026-12-06; tier 3: official site)
2. MiniMax-AI/MiniMax-M4 Official Repository. MiniMax (GitHub). https://github.com/MiniMax-AI/MiniMax-M4 (访问于 2026-12-06; tier 3: official site)
3. Models Release Notes - MiniMax API Docs. MiniMax. 发布于 2026-12-03. https://platform.minimax.io/docs/release-notes/models (访问于 2026-12-06; tier 3: official site)
4. Pricing Overview - MiniMax API Docs. MiniMax. 发布于 2026-12-03. https://platform.minimax.io/docs/pricing/overview (访问于 2026-12-06; tier 3: official site)
5. Model Invocation - MiniMax API Docs. MiniMax. 发布于 2026-12-03. https://platform.minimax.io/docs/guides/text-generation (访问于 2026-12-06; tier 3: official site)
6. MiniMax M4 Technical Report (PDF). MiniMax Research. https://github.com/MiniMax-AI/MiniMax-M4/raw/refs/heads/main/docs/MiniMax_M4_Technical_Report.pdf (访问于 2026-12-06; tier 3: official site)
7. MiniMax M4 is here: a new frontier model optimized for non-Nvidia chips with open weights to come. VentureBeat. 发布于 2026-12-03. https://venturebeat.com/ai/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come (访问于 2026-12-06; tier 2: academic or news)

## 引用本页

Mimirwiki. "MiniMax M4." 版本 e56c836f, 2026-12-06. https://mimirwiki.com/zh/wiki/minimax-m4
---

Canonical page: [https://mimirwiki.com/zh/wiki/minimax-m4](https://mimirwiki.com/zh/wiki/minimax-m4)
