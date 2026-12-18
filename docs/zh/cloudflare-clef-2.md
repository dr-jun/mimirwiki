---
title: "Clef 2（Cloudflare）"
subtitle: "Cloudflare 在 Workers AI 上发布的第二代开放权重多模态决策模型"
canonical_url: https://mimirwiki.com/zh/wiki/cloudflare-clef-2
language: zh
page_class: entity
revision_sha256: 154cf77815ec873fba2f1cf621a1e5a9115cffe1187ba73670f2837da9f3bb66
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/cloudflare-clef-2.md
  txt: https://mimirwiki.com/zh/wiki/cloudflare-clef-2.txt
  json: https://mimirwiki.com/zh/wiki/cloudflare-clef-2.json
  jsonld: https://mimirwiki.com/zh/wiki/cloudflare-clef-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-clef-2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-clef-2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-clef-2
  es: https://mimirwiki.com/es/wiki/cloudflare-clef-2
  de: https://mimirwiki.com/de/wiki/cloudflare-clef-2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-clef-2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-clef-2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-clef-2
  it: https://mimirwiki.com/it/wiki/cloudflare-clef-2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-clef-2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-clef-2
---

> Canonical page: [https://mimirwiki.com/zh/wiki/cloudflare-clef-2](https://mimirwiki.com/zh/wiki/cloudflare-clef-2)

# Clef 2（Cloudflare）

> Cloudflare 于 2026 年 12 月 11 日发布的 Clef 2 基于 Qwen4 混合专家（MoE）主干架构，并在 Hugging Face 上以 Apache 2.0 许可证开放权重。该模型沿用了与初代 Clef 相同的 System One API 和每百万输入词元 0.24 美元（输出词元免费）的定价方式，在 65,536 词元的上下文窗口内将单次请求的多模态图像上限从 4 张提升至最多 32 张，主要面向分类、路由、工具调用和结构化推理等工作负载。

Clef 2（@cf/cloudflare/clef-2）是 Cloudflare 于 2026 年 12 月 11 日在 Workers AI 上发布的第二代开放权重多模态决策模型，可在单次前向推理中评估文本、JSON 以及每次请求最多 32 张图像，并返回预定义选项的类型化概率。

**别名:** Clef 2, @cf/cloudflare/clef-2, Cloudflare Clef 2

## 关键事实

- **开发商:** Cloudflare [1]
- **发布日期:** 2026年12月11日 [1]
- **Workers AI 模型 ID:** @cf/cloudflare/clef-2 [2]
- **架构与许可证:** Qwen4 MoE；Apache 2.0 开放权重 [1]
- **Workers AI 定价:** 每百万输入词元 0.24 美元（输出 0 美元） (截至 2026-12-13) [2]

## 事实摘要

- **开发商:** Cloudflare [1]
- **模型 ID:** @cf/cloudflare/clef-2 [2]
- **主干架构:** Qwen4 混合专家（MoE） [1]
- **许可证:** Apache 2.0 [3]
- **上下文窗口:** 65,536 词元 [2]
- **图像数量上限:** 每次请求最多 32 张图像 [1]

## 模型架构与发布

继 2026 年 10 月 1 日推出初代 Clef 和 Clef-flash 决策模型之后，Cloudflare 于 2026 年 12 月 11 日发布了 Clef 2（`@cf/cloudflare/clef-2`）。[1][4] 与生成自由文本的开放式对话模型不同，决策模型接收状态输入（文本、JSON 或图像）及类型化问题模式，并在单次推理中返回所有允许选项的概率分布。[2][5]

Clef 2 升级为 Qwen4 混合专家（`qwen4_moe`）主干架构，在 Hugging Face（`Cloudflare/clef-2`）以 Apache 2.0 许可证提供开放权重，同时可在 Cloudflare Workers AI（支持零数据保留）上托管运行，并通过 OpenRouter 提供第三方路由访问。[1][2][3][7]

## 多模态输入、API 限制与计费

Clef 2 使用与初代 Clef 相同的 System One 决策模型 API，支持 65,536 词元的上下文窗口。[1][2][5] 在联合评估一组照片、文档页面或屏幕截图时，其多模态处理能力从初代 Clef 的 4 张提升至每次请求最多 32 张图像；若需要针对每张图像分别给出答案，Cloudflare 的发布说明建议将单次请求控制在 12 张图像以内。[1][2] 决策模型 API 单次请求最多支持 64 个问题。[5]

在 Workers AI 上，Clef 2 按每百万输入词元 0.24 美元计费，输出词元不收费。[1][2][6] 系统会将图像调整为 32 像素的倍数（缩放在约 65,000 像素至 100 万像素之间），并按 32x32 像素分块加上 3 个边界词元计费，每张图像最多计为 1,024 个词元。[2]

## 官方基准测试与速度表现

在 2026 年 12 月 11 日的发布更新日志中，Cloudflare 报告称 Clef 2 的典型响应时间约为 100 毫秒，在长输入场景下的运行速度最高可达初代 Clef 的 2.7 倍。[1] 在 Cloudflare 公布的基准测试精选列表中，Clef 2 在分类、推理和工具调用多项任务上均较初代 Clef 有所提升，包括 BFCL case exact 达到 99.4、When2Call 准确率达到 96.7（高于初代的 72.5）、PhishNChips 准确率达到 99.8（高于 79.4）、MMLU-Pro 准确率达到 91.0（高于 66.0）以及 MuSR 准确率达到 94.9（高于 83.8）。[1]

Cloudflare 还在选定评测集上将 Clef 2 与 Jev 1.14、Perplexity Decider v1.3、Liquid d1.3-ultra、Baseten Bison 1、OpenAI GPT-6 Luna (Decisions)、Microsoft-Decision-1.1 和 Google Gemini Decision 1 等同类决策模型进行了对比。[1]

## 独立验证范围

发布时公开的所有延迟数据（典型响应约 100 毫秒、长输入最高 2.7 倍加速）及基准测试分数均源自 Cloudflare 自有的评测套件。[1] 截至 2026 年 12 月 13 日，尚无在生产工作负载、不同图像数量及真实流量压力下经确认的独立第三方基准测试结果，实际准确率与延迟表现取决于具体任务设计和请求规模。[1][2]

## 常见问题

### 什么是 Cloudflare Clef 2？

Clef 2（@cf/cloudflare/clef-2）是 Cloudflare 在 Workers AI 上发布的第二代开放权重多模态决策模型，可读取文本、JSON 和最多 32 张图像，并在单次推理中返回类型化问题的选项概率。 [1][2]

### Clef 2 采用什么架构和许可证？

Clef 2 基于 Qwen4 混合专家（MoE）主干架构构建，其模型权重依据 Apache 2.0 许可证发布在 Hugging Face 上。 [1][3]

### Clef 2 在 Cloudflare Workers AI 上的价格是多少？

截至 2026 年 12 月 13 日，Workers AI 对 Clef 2 的定价为每百万输入词元 0.24 美元，输出词元不计费；图像输入会转换为输入词元，每张图像上限为 1,024 个词元。 [2][6]

### Clef 2 单次请求可以处理多少张图像？

Clef 2 每次请求最多支持 32 张图像（初代 Clef 为 4 张）；根据 Cloudflare 发布说明的指引，当需要为每张图像单独返回答案时，每次请求最多支持 12 张图像。 [1][2]

## 可引用的句子

- Cloudflare 于 2026 年 12 月 11 日在 Workers AI 上发布了基于 Qwen4 混合专家主干架构的 Clef 2（@cf/cloudflare/clef-2），并在 Hugging Face 上以 Apache 2.0 许可证开放权重。 [1][2][3]
- Clef 2 支持 65,536 词元的上下文窗口以及每次请求最多 32 张图像（针对逐图独立作答建议上限为 12 张），同时决策模型 API 每次请求最多可处理 64 个问题。 [1][2][5]
- Workers AI 对 Clef 2 按每百万输入词元 0.24 美元计费且不收取输出词元费用，每张经词元化处理的图像上限为 1,024 个输入词元。 [1][2][6]
- Cloudflare 发布的基准测试报告显示，Clef 2 的典型延迟约为 100 毫秒，并在 When2Call、PhishNChips、MMLU-Pro 和 MuSR 等任务上较初代 Clef 取得了显著的准确率提升。 [1]

## 时间线

- 2026-10-01: Cloudflare 在 Workers AI 上推出初代开放权重决策模型 Clef 和 Clef-flash。 [4]
- 2026-12-08: Cloudflare 在 Hugging Face 上以 Apache 2.0 许可证创建 Cloudflare/clef-2 开放权重模型仓库。 [3]
- 2026-12-11: Cloudflare 在 Workers AI 上正式推出采用 Qwen4 MoE 主干并支持 32 张图像的 Clef 2（@cf/cloudflare/clef-2），同步上线 OpenRouter 列表。 [1][2][7]

## 来源

1. Introducing Clef 2: our most accurate decision model, now on Workers AI. Cloudflare Developers Changelog. 发布于 2026-12-11. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ (访问于 2026-12-13; tier 3: official site)
2. Workers AI Model: @cf/cloudflare/clef-2. Cloudflare Developers Documentation. https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/ (访问于 2026-12-13; tier 3: official site)
3. Cloudflare/clef-2 Model Card. Hugging Face (Cloudflare). 发布于 2026-12-11. https://huggingface.co/Cloudflare/clef-2 (访问于 2026-12-13; tier 3: official site)
4. Introducing Clef: open-weight decision models on Workers AI. Cloudflare Blog. 发布于 2026-10-01. https://blog.cloudflare.com/clef-decision-models/ (访问于 2026-12-13; tier 3: official site)
5. Decision models on Workers AI. Cloudflare Developers Documentation. 发布于 2026-12-11. https://developers.cloudflare.com/workers-ai/concepts/decision-models/ (访问于 2026-12-13; tier 3: official site)
6. Workers AI Pricing. Cloudflare Developers Documentation. 发布于 2026-12-11. https://developers.cloudflare.com/workers-ai/platform/pricing/ (访问于 2026-12-13; tier 3: official site)
7. Cloudflare: Clef 2 Model Listing. OpenRouter. 发布于 2026-12-11. https://openrouter.ai/cloudflare/clef-2 (访问于 2026-12-13; tier 2: academic or news)

## 引用本页

Mimirwiki. "Clef 2（Cloudflare）." 版本 154cf778, 2026-12-13. https://mimirwiki.com/zh/wiki/cloudflare-clef-2
---

Canonical page: [https://mimirwiki.com/zh/wiki/cloudflare-clef-2](https://mimirwiki.com/zh/wiki/cloudflare-clef-2)
