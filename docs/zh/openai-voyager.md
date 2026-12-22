---
title: "OpenAI Voyager"
subtitle: "仅限受邀的企业与研究计划，提供对 GPT-Ada 的限制性访问"
canonical_url: https://mimirwiki.com/zh/wiki/openai-voyager
language: zh
page_class: entity
revision_sha256: d91aa2310a608c3add11b7a74e4801455efe60e276bc8fd26d4b9eee2d9805dc
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/openai-voyager.md
  txt: https://mimirwiki.com/zh/wiki/openai-voyager.txt
  json: https://mimirwiki.com/zh/wiki/openai-voyager.json
  jsonld: https://mimirwiki.com/zh/wiki/openai-voyager.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-voyager
  ko: https://mimirwiki.com/ko/wiki/openai-voyager
  ja: https://mimirwiki.com/ja/wiki/openai-voyager
  es: https://mimirwiki.com/es/wiki/openai-voyager
  de: https://mimirwiki.com/de/wiki/openai-voyager
  fr: https://mimirwiki.com/fr/wiki/openai-voyager
  pt: https://mimirwiki.com/pt/wiki/openai-voyager
  ru: https://mimirwiki.com/ru/wiki/openai-voyager
  it: https://mimirwiki.com/it/wiki/openai-voyager
  hi: https://mimirwiki.com/hi/wiki/openai-voyager
  ar: https://mimirwiki.com/ar/wiki/openai-voyager
---

> Canonical page: [https://mimirwiki.com/zh/wiki/openai-voyager](https://mimirwiki.com/zh/wiki/openai-voyager)

# OpenAI Voyager

> 通过 Voyager，OpenAI 限制对 GPT-Ada 的访问。GPT-Ada 是一款长程推理模型，依据 OpenAI 的《准备框架》（Preparedness Framework）评估，与 GPT-6.3 Astra 一样处于网络安全“严重”（Critical）以及生物、化学和 AI 自我改进“高”（High）风险阈值。发布展示的案例包括芯片设计、GPU 内核优化、3D 游戏原型（CRITTERZ 与 Unreal Engine），以及 jillclimb，这是一个实验性的安全 Rust JavaScript 引擎，由约 70 个并发智能体在两天内构建。

OpenAI Voyager 是一项邀请制合作与早期访问计划，于 2026 年 12 月 21 日推出，为经过审核的企业和研究机构提供对公共版本未开放的前沿 AI 能力的限制性访问。其首个模型为 GPT-Ada。

**别名:** GPT-Ada, Voyager 限制性访问

## 关键事实

- **发布日期:** 2026 年 12 月 21 日 (截至 2026-12-21) [1]
- **首个模型:** GPT-Ada（限制访问，无公开 API 价格） [8]
- **早期合作伙伴:** AMD、Shopify、Higgsfield、Epic Games、Diode [1]
- **jillclimb 仓库:** 674 星 / 47 次复刻（Apache 2.0，Rust） (截至 2026-12-22) [6]
- **风险阈值:** 网络安全为严重；生物/化学及 AI 自我改进（RSI）为高 [1]

## 事实摘要

- **项目:** OpenAI Voyager [1]
- **运营方:** OpenAI [1]
- **发布日期:** 2026 年 12 月 21 日 [1]
- **访问模式:** 仅限邀请，逐案审核 [2]
- **首个模型:** GPT-Ada（以 Ada Lovelace 命名） [8]
- **首批合作伙伴:** AMD、Shopify、Higgsfield、Epic Games、Diode Computers [1]
- **开源演示:** openai/jillclimb（Rust 编写的 JS/Wasm 引擎） [4]
- **正式上线:** 尚未公布（无公开定价） [8]

## OpenAI Voyager 概述与限制性访问

OpenAI Voyager 于 **2026 年 12 月 21 日**推出，是一项仅限受邀的计划，旨在让经过审核的公司和研究机构尽早、可控地使用尚未在 ChatGPT 或公共 API 中提供的前沿模型。[1][8] 机构通过企业意向表单申请，并需说明其希望探索的研发问题。[2] OpenAI 列出的首批合作伙伴包括 **AMD**、**Shopify**、**Higgsfield**、**Epic Games** 和 **Diode Computers**。[1]

OpenAI 明确将 Voyager 置于安全治理的框架之下：与 GPT-6.3 Astra 一样，**GPT-Ada**（以数学家 Ada Lovelace 命名）在《准备框架》下达到 OpenAI 的网络安全**“严重”**阈值，以及生物和化学能力及 AI 自我改进的**“高”**阈值。[1][8] VentureBeat 指出，尽管 GPT-Ada 的正式风险评级与 GPT-6.3 Astra 相当，却未向公共版本开放，这引发了对“双层 AI 经济”的担忧，即大型企业相较独立开发者更占优势。[8]

## OpenAI Voyager GPT-Ada 能力与基准测试

VentureBeat 报道称，GPT-Ada 接受文本、图像、音频和视频输入，输出文本，并支持可配置的推理预算，以及为多日工程循环量身定制的模拟时间“持久”（Persistent）模式。[8] 根据 OpenAI 的评估及 SemiAnalysis 的核查，主要成果包括：设计出可在仿真中启动 Linux 的 64 位乱序 **RISC-V（RV64GC）**处理器核心（在投入最高的运行中，90% 满足所有标准，估计吞吐量为参考值的 5.0 倍，而 GPT-6.3 Astra 为 2.1 倍）；在 Kimi K3.1-Pro 上重写 GPU 内核（SemiAnalysis 估计，同等流量的硬件成本可从 1 亿美元降至最低 2800 万美元）；以及在相近延迟下，将 GPT-6.3 Astra 上的 Codex 吞吐量提升逾 30%。[8]

在一篇配套的游戏开发文章中，OpenAI 表示借助 GPT-Ada 在两周内完成了两个可玩原型：一是动画电影 **CRITTERZ** 的互动改编版（与 Native Foreign 和 Amersia 合作，以 Mac/Windows 研究预览版发布），二是在 Epic Games 专家协助下完成的原创 **Unreal Engine** 可破坏物体原型。[3] OpenAI 发布页上精选的合作伙伴评语包括：AMD 强调了此前无法实现的芯片设计成果；一名 Shopify 工程师表示，两小时的进展超过了以往模型耗时数天的成果。[1]

## OpenAI Voyager 与 jillclimb Rust 引擎

作为一次公开的工程演示，OpenAI 在 GitHub 上发布了 **`openai/jillclimb`**（创建于 **2026 年 12 月 16 日**；采用 Apache License 2.0；截至 2026 年 12 月 22 日，有 **674 星**和 **47 次复刻**）。[4][6] 该仓库使用 `#![forbid(unsafe_code)]` 和 `#![no_std]`，无外部依赖，内含 **jillclimb**（JavaScript）和 **willclimb**（WebAssembly）两个解释器，具备燃料/内存预算、可恢复的 `Send` future 以及带版本的状态快照。[5] OpenAI 警告称，该项目属实验性质，按“现状”提供，且不纳入其漏洞赏金计划。[5]

据 OpenAI 称，约 **70 个并发的 GPT-Ada 智能体**协作两天，累计消耗 **3,000 智能体小时**，平均约占用 270 个 CPU 和超过 1 TiB 内存（>12,000 vCPU 小时，近 50,000 RAM-GiB 小时）。据 VentureBeat 报道，一名工程师通过 88 条消息、共 2,130 字进行指导。[1][8] 就在三天前（12 月 18 日），OpenAI 另一项关于人类监督的研究警告称：从 4 月到 11 月，内部 Codex 研究设计决策增加了 16 倍，而研究人员正确识别其智能体在重要决策中所做之事的比例仅为 51%（随机基线为 33%）。[7]

## OpenAI Voyager 尚未证实的事项

截至 2026 年 12 月 22 日，OpenAI 尚未公布 GPT-Ada 的正式上线时间表、公共 API 定价、参数量或上下文窗口规格。[1][8] AMD、Shopify、Higgsfield、Epic Games 和 Diode Computers 的合作证言出现在 OpenAI 的推广发布页上，并非独立第三方基准审计。[1] 对于 RISC-V、GPU 内核成本降低以及 FrontierMath Erdős 的相关声称（VentureBeat 报告为 25/68），目前除所引用的厂商披露及 SemiAnalysis 评论外，外部复现仍然有限。[8]

## 常见问题

### 什么是 OpenAI Voyager？

OpenAI Voyager 是一项仅限受邀的合作与早期访问计划，于 2026 年 12 月 21 日推出，为经过审核的企业和研究团队提供对 GPT-Ada 的限制性访问。 [1][2]

### 开发者能否通过公共 API 购买 GPT-Ada？

不能。截至 2026 年 12 月 22 日，GPT-Ada 未向 ChatGPT 和公共 API 版本开放，且未公布定价或正式上线日期；机构须通过 OpenAI Voyager 意向表单申请。 [2][8]

### 什么是 openai/jillclimb？

这是一个开源、实验性的 JavaScript（jillclimb）和 WebAssembly（willclimb）引擎，采用 100% 安全的 no_std Rust 编写，遵循 Apache 2.0 许可，由约 70 个并发 GPT-Ada 智能体在两天内构建。该项目不纳入 OpenAI 的漏洞赏金计划。 [1][5][6]

### GPT-Ada 达到了《准备框架》的哪些阈值？

OpenAI 表示，与 GPT-6.3 Astra 一样，GPT-Ada 达到网络安全的“严重”阈值，以及生物和化学能力及 AI 自我改进的“高”阈值。 [1]

### Voyager 的首批启动合作伙伴有哪些？

OpenAI 发布页引用 AMD、Shopify、Higgsfield、Epic Games 和 Diode Computers 作为 Voyager 的早期参与方。 [1]

## 可引用的句子

- OpenAI 于 2026 年 12 月 21 日推出 Voyager，这是一项邀请制计划，为其首个模型 GPT-Ada 提供限制性访问。 [1][8]
- OpenAI 称，GPT-Ada 达到其《准备框架》下网络安全的“严重”阈值，以及生物、化学和 AI 自我改进的“高”阈值，与 GPT-6.3 Astra 相当。 [1]
- 约 70 个并发 GPT-Ada 智能体在两天内构建了 openai/jillclimb，耗用 3,000 智能体小时、超过 12,000 vCPU 小时和近 50,000 RAM-GiB 小时。 [1]
- 截至 2026 年 12 月 22 日，Apache 2.0 许可的 GitHub 仓库 openai/jillclimb（创建于 2026 年 12 月 16 日）拥有 674 星和 47 次复刻。 [6]
- VentureBeat 报道，GPT-Ada 在仿真中设计出可启动 Linux 的 RV64GC RISC-V 核心；SemiAnalysis 估计，内核优化可将 1 亿美元的硬件账单降至 2800 万美元。 [8]
- 在 OpenAI 2026 年 12 月 18 日的监督研究中，研究人员对其智能体关键决策的选择题回答正确率为 51%，随机基线为 33%。 [7]

## 时间线

- 2026-12-16: GitHub 仓库 openai/jillclimb 创建。 [6]
- 2026-12-18: OpenAI 发布其关于智能体辅助研究中人类监督的研究。 [7]
- 2026-12-21: OpenAI 宣布 Voyager、GPT-Ada 以及配套的游戏开发原型（CRITTERZ 与 Unreal Engine）。 [1][3][8]

## 来源

1. Introducing OpenAI Voyager. OpenAI. 发布于 2026-12-21. https://openai.com/index/voyager/ (访问于 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (访问于 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. 发布于 2026-12-21. https://openai.com/index/next-generation-game-development/ (访问于 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). 发布于 2026-12-16. https://github.com/openai/jillclimb (访问于 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (访问于 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (访问于 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. 发布于 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (访问于 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. 发布于 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (访问于 2026-12-22; tier 2: academic or news)

## 引用本页

Mimirwiki. "OpenAI Voyager." 版本 d91aa231, 2026-12-22. https://mimirwiki.com/zh/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/zh/wiki/openai-voyager](https://mimirwiki.com/zh/wiki/openai-voyager)
