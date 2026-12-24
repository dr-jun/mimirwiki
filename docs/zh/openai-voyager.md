---
title: "OpenAI Voyager"
subtitle: "为受邀企业与科研机构提供 GPT-Ada 受控访问权限的计划"
canonical_url: https://mimirwiki.com/zh/wiki/openai-voyager
language: zh
page_class: entity
revision_sha256: c0ff3276d8e38dc565c00c649b13b34153cae0bb336ad809c115c71923b0721f
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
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

> 通过 Voyager 计划，OpenAI 对长周期推理模型 GPT-Ada 实施访问限制；在 OpenAI 的准备度框架（Preparedness Framework）下，该模型与 GPT-6.3 Astra 一样，在网络安全方面达到“危急”（Critical）级别，在生物、化学及 AI 自我改进方面达到“高”（High）级别。目前已公布的展示案例涵盖芯片设计、GPU 内核优化、可玩游戏原型（12 月 21 日）、实验性 Rust 引擎 jillclimb，以及《Animating worlds》中的可编辑 3D 动画研究（12 月 23 日），目前均未公布公开定价或全面开放时间。

OpenAI Voyager 是于 2026 年 12 月 21 日推出的仅限受邀者的合作与抢先体验计划，旨在向通过审核的企业和研究机构提供尚未向公众开放的前沿人工智能能力受控访问权限。该计划的首款模型为 GPT-Ada。

**别名:** GPT-Ada, Voyager 受控访问计划

## 关键事实

- **发布日期:** 2026 年 12 月 21 日 (截至 2026-12-21) [1]
- **最新展示:** Animating worlds（2026 年 12 月 23 日，人工辅助） (截至 2026-12-23) [9]
- **首款模型:** GPT-Ada（受控访问，无公开 API 定价） [8]
- **早期合作伙伴:** AMD、Shopify、Higgsfield、Epic Games、Diode [1]
- **jillclimb 代码库:** 674 星标 / 47 分叉（Apache 2.0 许可证，Rust 语言） (截至 2026-12-22) [6]

## 事实摘要

- **计划名称:** OpenAI Voyager [1]
- **运营方:** OpenAI [1]
- **发布日期:** 2026 年 12 月 21 日 [1]
- **访问模式:** 仅限受邀，逐案审核 [2]
- **首款模型:** GPT-Ada（以阿达·洛夫莱斯 Ada Lovelace 命名） [8]
- **首批合作伙伴:** AMD、Shopify、Higgsfield、Epic Games、Diode Computers [1]
- **动画预览:** Animating worlds（2026 年 12 月 23 日） [9]
- **开源演示:** openai/jillclimb（Rust 语言编写的 JS/Wasm 引擎） [4]
- **全面开放状态:** 未公布（无公开定价） [8]

## OpenAI Voyager 概述与受控访问

**OpenAI Voyager** 于 **2026 年 12 月 21 日**推出，是一项仅限受邀者的计划，旨在为通过审核的企业和研究机构提供早期且受控的前沿模型访问权限，这些模型尚未在 ChatGPT 或公开 API 中提供。[1][8] 相关机构可通过企业意向表单提交申请，并说明其希望攻克的研发课题。[2] OpenAI 引述的首批合作伙伴包括 **AMD**、**Shopify**、**Higgsfield**、**Epic Games** 和 **Diode Computers**。[1]

OpenAI 明确围绕安全治理来构建 Voyager 计划：与 GPT-6.3 Astra 一样，**GPT-Ada**（以数学家阿达·洛夫莱斯 Ada Lovelace 命名）在准备度框架（Preparedness Framework）下达到了网络安全领域的**危急**（Critical）阈值，以及生物与化学能力和 AI 自我改进领域的**高**（High）阈值。[1][8] VentureBeat 指出，尽管 GPT-Ada 的正式风险评级与 GPT-6.3 Astra 相同，OpenAI 仍不向公众层级开放该模型，这引发了业界对偏袒大型企业而压缩独立开发者空间的双轨制 AI 经济的担忧。[8]

## OpenAI Voyager GPT-Ada 的能力与基准测试

据 VentureBeat 报道，GPT-Ada 支持文本、图像、音频和视频输入并输出文本，可在可配置的推理预算下运行，同时提供专为跨多日工程闭环打造的模拟时间持久模式（Persistent mode）。[8] OpenAI 的评估与 SemiAnalysis 的核查所披露的亮点包括：设计一款可在仿真环境中启动 Linux 的 64 位乱序执行 **RISC-V (RV64GC)** 处理器核心（在最大推理力度运行中，90% 满足全部标准，预估吞吐量达参考基准的 5.0 倍，而 GPT-6.3 Astra 为 2.1 倍）；在 Kimi K3.1-Pro 上重写 GPU 内核（SemiAnalysis 估计同等流量下的硬件成本可从 1 亿美元降至最低 2800 万美元）；以及在延迟相近的情况下将 GPT-6.3 Astra 上的 Codex 吞吐量提升超过 30%。[8]

在 2026 年 12 月 21 日同步发布的一篇游戏开发博文中，OpenAI 介绍了使用 GPT-Ada 在两周内构建的两个可玩原型：动画电影 **CRITTERZ** 的互动改编版（与 Native Foreign 和 Amersia 合作开发，已作为 Mac/Windows 研究预览版发布），以及在 Epic Games 专家指导下开发的原创**虚幻引擎（Unreal Engine）**可破坏物体原型（据 CellCog 报道名为 **Bite Size Town**）。[3][11] OpenAI 发布页面摘录的合作伙伴评价包括：AMD 强调其取得了此前无法实现的芯片设计成果，而 Shopify 的一名资深工程师则表示两小时的进展就超过了以往模型数天的工作量。[1]

## OpenAI Voyager 与 jillclimb Rust 引擎

作为公开工程演示，OpenAI 在 GitHub 上发布了 **`openai/jillclimb`**（创建于 **2026 年 12 月 16 日**；采用 Apache License 2.0 许可证；截至 2026 年 12 月 22 日拥有 **674 个星标**和 **47 个分叉**）。[4][6] 该代码库使用 `#![forbid(unsafe_code)]` 和 `#![no_std]` 构建，无任何外部依赖，内置了 **jillclimb**（JavaScript）和 **willclimb**（WebAssembly）解释器，支持燃料（执行步数）与内存预算控制、可恢复的 `Send` future 以及版本化状态快照。[5] OpenAI 提醒该项目属于实验性质，按“原样”（as is）提供，且不纳入其漏洞赏金计划。[5]

据 OpenAI 介绍，约 **70 个并发的 GPT-Ada 智能体**协作了两天，累计消耗 **3,000 智能体小时**、平均约 270 个 CPU 和超过 1 TiB 的内存（总计超过 12,000 vCPU 小时和近 50,000 RAM-GiB 小时）；据 VentureBeat 报道，整个过程由一名工程师通过 88 条消息发送共 2,130 个英文单词进行引导。[1][8] 就在三天前（12 月 18 日），OpenAI 发布的另一项监督研究警告称，内部由 Codex 制定的研究设计决策数量从 4 月到 11 月增长了 16 倍，而研究人员在重要决策上准确识别出智能体实际行为的比例仅为 51%（随机基线为 33%）。[7]

## OpenAI Voyager《Animating worlds》预览（2026 年 12 月 23 日）

**2026 年 12 月 23 日**，OpenAI 发布了独立于 12 月 21 日游戏开发展示的研究预览项目 **Animating worlds**，并在 X 平台上附带发布了一段两分钟的视频。[9][10] 该页面在开头明确提示：“您即将看到的内容是由人类使用我们的一款 Voyager 模型创作的”，将这些场景定位为人类与模型协作的成果，而非单条提示词自动生成的产物。[9][10] GPT-Ada 并非仅返回一段扁平的成品视频片段，而是通过编写代码并操作专业 3D 工具，将角色、环境、灯光和摄影机路径构建为可独立编辑的元素，供艺术家通过对话或手动方式进行修改。[9][11]

页面展示的动画短片研究包括：一段连续布料物理模拟，展现一条红围巾从集市摊位被风吹到山羊角上的过程（被 Inven Global 称为“Provenance”；CellCog 报道其包含 7,488 个模拟点）；冰城下方跨越 **900 万个网格单元**的水下洋流模拟，包含玻璃表面的反射与折射效果（“Linea”）；以 **0.14 毫米**分辨率模拟雨滴从叶片滑落时的重力、表面张力与风力弯曲；在一台生锈机器内部使用**四种模拟纤维**建模的鸟巢；以及一座坠落的空间站（“Fall”），其中 GPT-Ada 计算了超过 **1200 万条模拟光线路径**来渲染闪电照亮云层的效果，并计算了帆板脱离时的速度与旋转。[9][10][11] 另一段序列通过 **11 个迭代步骤**将恐龙场景从日落山谷和暴风雨逐步演进至羽冠、弯角、眼部特写及金属装甲；此外还有一项音频研究（**The Manta Express**，时长 30 秒），将音效与画面时序及物理效果相匹配，以便后续手动微调。[9][10]

## OpenAI Voyager 未确认事项

截至 2026 年 12 月 24 日，OpenAI 尚未公布 GPT-Ada 的全面开放时间表、公开 API 定价、参数规模或上下文窗口规格，也未确定加入 Voyager 计划的最终公开资格标准。[1][8][9] 无论是 12 月 21 日的游戏原型（其可下载预览版独立于 GPT-Ada 模型访问权限），还是 12 月 23 日的 **Animating worlds** 场景，均为 OpenAI 精选的人工引导研究预览，而非独立的第三方评估；在产出已发布镜头前所耗费的艺术家总工时及模型失败率均未披露。[3][9][11] 合作伙伴的证言以及早期的基准测试声明（包括 RISC-V 设计、GPU 内核成本估算，以及 VentureBeat 报道的 FrontierMath Erdős 测试中取得 25/68 的成绩）同样缺乏广泛的外部复现。[1][8]

## 常见问题

### 什么是 OpenAI Voyager？

OpenAI Voyager 是一项于 2026 年 12 月 21 日推出的仅限受邀者的合作与抢先体验计划，为通过审核的企业和研究团队提供 GPT-Ada 的受控访问权限。 [1][2]

### OpenAI 在 2026 年 12 月 23 日的《Animating worlds》中展示了什么？

《Animating worlds》预览了艺术家如何与 GPT-Ada 协作构建 3D 场景、物理模拟和定时音效，同时保持角色、灯光、摄影机和音频可通过手动或后续提示词进行独立编辑。 [9][10]

### 《Animating worlds》中的场景是通过单条提示词自动生成的吗？

不是。OpenAI 明确表示，预览场景是由人类使用其一款 Voyager 模型创作的，艺术家可以通过对话或手动编辑来修改各个独立元素。 [9]

### 开发者可以通过公开 API 购买使用 GPT-Ada 吗？

不可以。截至 2026 年 12 月 24 日，GPT-Ada 尚未在 ChatGPT 和公开 API 层级中开放，也没有公布定价或全面开放日期；相关机构必须通过 OpenAI 的 Voyager 意向表单提交申请。 [2][8][9]

### 什么是 openai/jillclimb？

这是一个基于 Apache 2.0 许可证开源的实验性 JavaScript（jillclimb）和 WebAssembly（willclimb）引擎，采用 100% 安全且无标准库（no_std）的 Rust 编写，由约 70 个并发的 GPT-Ada 智能体在两天内构建完成。该项目不纳入 OpenAI 的漏洞赏金计划。 [1][5][6]

### GPT-Ada 达到了准备度框架（Preparedness Framework）中的哪些风险阈值？

OpenAI 表示，与 GPT-6.3 Astra 一样，GPT-Ada 在网络安全方面达到了“危急”（Critical）阈值，在生物与化学能力及 AI 自我改进方面达到了“高”（High）阈值。 [1]

## 可引用的句子

- OpenAI 于 2026 年 12 月 21 日推出仅限受邀者的 Voyager 计划，为其首款模型 GPT-Ada 提供受控访问权限。 [1][8]
- OpenAI 表示，在准备度框架（Preparedness Framework）下，GPT-Ada 在网络安全方面达到“危急”阈值，在生物、化学和 AI 自我改进方面达到“高”阈值，与 GPT-6.3 Astra 一致。 [1]
- 2026 年 12 月 23 日，OpenAI 发布《Animating worlds》，展示了 GPT-Ada 通过代码和 3D 工具构建可编辑 3D 场景、物理模拟及定时音效的能力。 [9][10]
- 《Animating worlds》页面明确指出其场景由人类使用 OpenAI 的一款 Voyager 模型创作，同时未披露公开定价或全面开放时间。 [9][11]
- 约 70 个并发的 GPT-Ada 智能体在两天内构建了 openai/jillclimb，累计消耗 3,000 智能体小时、超过 12,000 vCPU 小时和近 50,000 RAM-GiB 小时。 [1]
- 截至 2026 年 12 月 22 日，采用 Apache 2.0 许可证的 GitHub 代码库 openai/jillclimb（创建于 2026 年 12 月 16 日）已获得 674 个星标和 47 个分叉。 [6]
- VentureBeat 报道称 GPT-Ada 在仿真中设计了可启动 Linux 的 RV64GC RISC-V 核心，且 SemiAnalysis 估计其内核优化可将 1 亿美元的硬件成本降至 2800 万美元。 [8]
- 在 OpenAI 于 2026 年 12 月 18 日发布的监督研究中，研究人员在关于其智能体关键决策的多项选择题上答对率为 51%，而随机基线为 33%。 [7]

## 时间线

- 2026-12-16: GitHub 代码库 openai/jillclimb 创建。 [6]
- 2026-12-18: OpenAI 发布关于智能体辅助研究的人类监督研究报告。 [7]
- 2026-12-21: OpenAI 宣布推出 Voyager、GPT-Ada 以及配套的游戏开发原型（CRITTERZ 与虚幻引擎项目）。 [1][3][8]
- 2026-12-23: OpenAI 发布《Animating worlds》，预览使用 GPT-Ada 进行人工辅助的可编辑 3D 动画与音效研究。 [9][10]

## 来源

1. Introducing OpenAI Voyager. OpenAI. 发布于 2026-12-21. https://openai.com/index/voyager/ (访问于 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (访问于 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. 发布于 2026-12-21. https://openai.com/index/next-generation-game-development/ (访问于 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). 发布于 2026-12-16. https://github.com/openai/jillclimb (访问于 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (访问于 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (访问于 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. 发布于 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (访问于 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. 发布于 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (访问于 2026-12-22; tier 2: academic or news)
9. Animating worlds. OpenAI. 发布于 2026-12-23. https://openai.com/index/animating-worlds/ (访问于 2026-12-24; tier 3: official site)
10. "Make the dinosaur mechanical": OpenAI shows how GPT-Ada animates editable worlds. Inven Global. 发布于 2026-12-23. https://www.invenglobal.com/articles/30422/make-the-dinosaur-mechanical-openai-shows-how-gpt-ada-animates-editable-worlds (访问于 2026-12-24; tier 2: academic or news)
11. GPT-Ada Makes Films You Can Still Edit. CellCog. 发布于 2026-12-23. https://cellcog.ai/blog/gpt-ada-animation-film/ (访问于 2026-12-24; tier 2: academic or news)

## 引用本页

Mimirwiki. "OpenAI Voyager." 版本 c0ff3276, 2026-12-24. https://mimirwiki.com/zh/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/zh/wiki/openai-voyager](https://mimirwiki.com/zh/wiki/openai-voyager)
