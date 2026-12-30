---
title: "MiniCPM-o 5.5"
subtitle: "能够同时聆听、观看与对话的开源 AI 模型"
canonical_url: https://mimirwiki.com/zh/wiki/minicpm-o-5-5
language: zh
page_class: entity
revision_sha256: b8ddbfb752538a17e17311844197fb807b114f7f53f3de8a636d795f50ad66e9
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/minicpm-o-5-5.md
  txt: https://mimirwiki.com/zh/wiki/minicpm-o-5-5.txt
  json: https://mimirwiki.com/zh/wiki/minicpm-o-5-5.json
  jsonld: https://mimirwiki.com/zh/wiki/minicpm-o-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/minicpm-o-5-5
  ko: https://mimirwiki.com/ko/wiki/minicpm-o-5-5
  ja: https://mimirwiki.com/ja/wiki/minicpm-o-5-5
  es: https://mimirwiki.com/es/wiki/minicpm-o-5-5
  de: https://mimirwiki.com/de/wiki/minicpm-o-5-5
  fr: https://mimirwiki.com/fr/wiki/minicpm-o-5-5
  pt: https://mimirwiki.com/pt/wiki/minicpm-o-5-5
  ru: https://mimirwiki.com/ru/wiki/minicpm-o-5-5
  it: https://mimirwiki.com/it/wiki/minicpm-o-5-5
  hi: https://mimirwiki.com/hi/wiki/minicpm-o-5-5
  ar: https://mimirwiki.com/ar/wiki/minicpm-o-5-5
---

> Canonical page: [https://mimirwiki.com/zh/wiki/minicpm-o-5-5](https://mimirwiki.com/zh/wiki/minicpm-o-5-5)

# MiniCPM-o 5.5

> MiniCPM-o 5.5 是一款能够同时聆听与说话的开源 AI 模型，其采用 Apache 2.0 许可证的免费模型权重于 2026 年 12 月 29 日发布。当用户打断或更改请求时，MiniCPM-o 5.5 能立即作出反应，并可在说话的同时调用搜索等工具。该模型拥有 350 亿总参数（经学习得到的内部数值），每次激活约 30 亿参数。开发者表示，MiniCPM-o 5.5 可在配备 M4 芯片的 iPad 上本地运行。其官方语言标签仅列出了英语和中文。

MiniCPM-o 5.5 是一款开源 AI 模型，能够在说话和调用外部工具的同时，持续处理实时摄像头视频与音频。清华大学自然语言处理实验室（THUNLP）的研究人员与中国 AI 企业面壁智能（ModelBest）共同开发了 MiniCPM-o 5.5，作为 MiniCPM-o 系列的新版本。面壁智能于 2026 年 12 月 23 日率先开放 API 访问，OpenBMB 随后于 2026 年 12 月 29 日以 Apache License 2.0 许可证发布了可下载的模型权重。

**别名:** MiniCPM-o-5_5, OpenBMB MiniCPM-o, 面壁智能 MiniCPM-o 5.5, 미니CPM-o 5.5

## 关键事实

- **API 发布时间:** 2026 年 12 月 23 日 [1]
- **模型权重发布时间:** 2026 年 12 月 29 日（Hugging Face 与魔搭社区 ModelScope） [1]
- **开源协议:** Apache License 2.0（免费代码与模型权重） [2]
- **模型规模:** 总参数 350 亿，每步激活约 30 亿参数（35B-A3B MoE） [6]
- **官方语言标签:** 仅限英语与中文 (截至 2026-12-30) [2]
- **权重格式:** BF16、GGUF、GPTQ、AWQ 及 INT4 [2]

## 事实摘要

- **开发者:** 清华大学 THUNLP 与面壁智能（ModelBest / OpenBMB） [6]
- **API 发布日期:** 2026-12-23 [1]
- **模型权重发布日期:** 2026-12-29 [1]
- **开源协议:** Apache License 2.0 [2]
- **架构:** 35B-A3B 混合专家模型（Mixture-of-Experts，MoE） [1]
- **总参数量:** 350 亿 [6]
- **激活参数量:** 每次推理步骤约 30 亿 [6]
- **上下文窗口:** 256K 词元（tokens，据新浪报道） [7]
- **官方语言标签:** 英语、中文 [2]
- **发布格式:** BF16、GGUF、GPTQ、AWQ、INT4 [2]
- **端侧内存占用目标:** 优化后为 7.58 GiB（由 42.4 GiB 降低，开发者数据） [1]
- **配套桌面应用:** CPM-o Desktop（Apache 2.0） [5]

## 什么是 MiniCPM-o 5.5

MiniCPM-o 5.5 是一款开源多模态 AI 模型，能够同时观看实时视频、聆听音频、进行语音对话并调用外部工具。[1][2] 清华大学自然语言处理实验室（THUNLP）与中国 AI 企业面壁智能（ModelBest）在 OpenBMB 项目下共同构建了这一模型。[1][6] 开发者将 MiniCPM-o 5.5 称为全球首个原生全双工全模态智能体模型。[1][6]

面壁智能于 2026 年 12 月 23 日在 TechDay 活动上推出了 MiniCPM-o 5.5，并向开发者开放了在线演示与 API。[1][6] 六天后的 2026 年 12 月 29 日，OpenBMB 开源了可下载的模型权重、文档及部署指南。[1] 在可下载文件公开之前，Pandaily 与新浪于 12 月 24 日发布的早期报道已对 API 上线进行了介绍。[6][7] 下表汇总了截至 2026 年 12 月 30 日 OpenBMB 在 GitHub、Hugging Face 以及媒体报道中公布的核心规格。[1][2][6]

| 项目 | 详情 |
| --- | --- |
| API 发布时间 | 2026 年 12 月 23 日 |
| 模型权重发布时间 | 2026 年 12 月 29 日 |
| 开源协议 | Apache 2.0 |
| 模型规模 | 总参数 350 亿，每次激活约 30 亿参数 |
| 标明支持语言 | 英语、中文 |
| 文件格式 | BF16、GGUF、GPTQ、AWQ、INT4 |

参数是 AI 模型用于理解输入并生成回复的经学习内部数值。[6] MiniCPM-o 5.5 采用混合专家（Mixture-of-Experts，MoE）架构设计，总计存储 350 亿参数，但在每个步骤中仅激活约 30 亿参数。[6][7] 据新浪报道，MiniCPM-o 5.5 支持 256K 词元（token）的上下文窗口，该窗口决定了模型能够保持活跃的对话历史长度。[7]

## MiniCPM-o 5.5 如何聆听、对话与执行动作

MiniCPM-o 5.5 采用全双工交互，这是一种类似电话通话的双向通信模式，双方可以同时说话和倾听。[1][2] 早期的语音系统通常需要等待用户停止说话后才开始处理回复。[2][7] 而 MiniCPM-o 5.5 即使在说话或运行外部工具的同时，也能持续读取实时摄像头画面和麦克风音频。[1][2]

OpenBMB 解释称，MiniCPM-o 5.5 运行在名为 OmniAgent-Flow 的框架之上。[1][2] OmniAgent-Flow 采用时分复用（time-division multiplexing，TDM）调度技术，将每一秒划分为高速时间片，分别用于处理视频、音频、语音、推理和工具调用。[1][2] 由于所有数据流共享同一条时间轴，当用户打断或更改指令时，模型能够立即作出调整。[1][2] Pandaily 指出，此前的 MiniCPM-o 4.5 模型已能同时观看、聆听与说话，而 MiniCPM-o 5.5 在此基础上新增了实时推理和对话中途调用工具的能力。[6]

开发者还可以通过名为 DuFlex 的定制层对 MiniCPM-o 5.5 进行个性化配置。[1][2] DuFlex 允许开发者设定模型在视频或屏幕画面中监控的内容、保持静默的时机，以及将回复呈现为语音还是可视化卡片。[2][6] 针对耗时较长的任务，OpenBMB 发布了一款名为 CPM-o Desktop 的开源应用程序。[5] CPM-o Desktop 让 MiniCPM-o 5.5 在前台持续处理实时对话，同时将长耗时任务发送至后台执行。[1][5] 通过名为 AgentBus 的消息总线，该应用能够协调 Codex 和 Claude Code 等后台编程工具。[1][5]

## 在本地设备或服务器上运行 MiniCPM-o 5.5

OpenBMB 将 MiniCPM-o 5.5 设计为既可在本地设备上运行，也可在服务器推理引擎上运行。[1][2] 量化（quantization）是一种压缩方法，通过以较低精度存储模型的数值，使模型占用更少内存并加快运行速度。[2][3] OpenBMB 表示，其前瞻专家调度 2.0（Lookahead Expert Scheduling 2.0，LES 2.0）软件与量化优化技术将端侧内存占用降低了 82%，从 42.4 GiB 降至 7.58 GiB。[1][2]

OpenBMB 报告称，这些优化将 P95 决策延迟（即最慢的 5% 帧决策所需的时间）从 2.28 秒降低至 0.88 秒。[1][2] 基于这些改进，OpenBMB 表示 MiniCPM-o 5.5 可以在配备 M4 芯片的 iPad 上本地运行实时全双工交互。[1][2] 对于搭载 Apple Silicon 芯片的 Mac 设备，CPM-o Desktop 代码库提供了一键式本地 Q4_K_M 部署方案，建议配备 32 GB 统一内存并预留约 23 GiB 的下载空间。[5] Hugging Face 的 GGUF 代码库列出了多种压缩文件，例如 4 位 Q4_K_M 版本为 21.2 GB，8 位 Q8_0 版本为 36.9 GB。[3] 未压缩的 16 位 F16 文件大小则为 69.4 GB。[3]

对于运行本地或云端服务器的开发者，OpenBMB 列出了对 vLLM、vLLM-Omni、SGLang-Omni、llama.cpp、llama.cpp-omni 以及 Hugging Face Transformers 的支持。[1][2] 在 vLLM 官方支持模型页面上，openbmb/MiniCPM-o-5_5 列于 MiniCPMO 架构下，并附有支持文本输出的说明。[4] OpenBMB 还表示，该模型自发布首日起便已在华为昇腾（Huawei Ascend）、Intel、AMD、沐曦（MetaX）、后摩智能（Houmo AI）和算能/计图相关芯片（Calculet）上运行，并通过 FlagOS 支持更多芯片。[1]

## 开发者公布的 MiniCPM-o 5.5 测试成绩

OpenBMB 在其 GitHub 和 Hugging Face 页面上公布了 MiniCPM-o 5.5 的基准测试成绩。[1][2] 下表中的每一项分数均由开发者直接测量并报告，OpenBMB 将这些结果描述为 1000 亿参数以下全模态模型中的业界领先水平（state-of-the-art）。[1][2]

| 测试项目 | MiniCPM-o 5.5 | 对比模型 |
| --- | --- | --- |
| Omni-StreamingEval | 76.6 | Doubao-Seed-Realtime-1.0 61.5 |
| FDB v1.5 | 86.4 | GPT-Live-1 80.1 |
| FDB v3 | 60.0 | Gemini 4 Live 59.0 |

此前在面壁智能 12 月 23 日 TechDay 活动上展示的分数在两项基准测试中略有不同。[6][7] 据 Pandaily 和新浪报道，TechDay 演示中公布的数据为：Omni-StreamingEval 得分 75.1，FDB v1.5 得分 88.3，以及 FDB v3 得分 60%。[6][7] Pandaily 还报道了开发者的其他测试成绩：在面壁智能自研的实时流工具调用测试 OmniLiveAct 中得分为 37，在语音智能体测试 tau-Voice 中得分为 87.7。[6]

新浪还报道了面壁智能将 MiniCPM-o 5.5 与视觉语言模型 MiniCPM-V 4.7 35B-A3B 进行对比的补充评测数据。[7] 在这些开发者测试中，MiniCPM-o 5.5 在视觉理解任务上的平均得分为 70.8，在语言任务上的平均得分为 79.4。[7] 面壁智能展示这些结果是为了证明，加入实时语音能力并未削弱模型核心的文本与图像处理能力。[7]

## MiniCPM-o 5.5 的许可证、下载与语言支持

OpenBMB 以 Apache License 2.0 许可证分发 MiniCPM-o 5.5 的代码与模型权重。[1][2] 软件许可证规定了使用代码或模型文件的法律条款，而 Apache 2.0 允许在保留署名的前提下免费用于个人、科研及商业用途。[1][2] OpenBMB 配套的 CPM-o Desktop 应用程序同样以 Apache License 2.0 许可证发布。[5]

用户可以从 Hugging Face 和魔搭社区（ModelScope）下载 MiniCPM-o 5.5 文件，相关文档与部署代码则托管在 GitHub 上。[1][2] OpenBMB 在 Hugging Face 和魔搭社区提供了五种权重格式：用于全精度的 BF16，以及 GGUF、GPTQ、AWQ 和 INT4 量化版本。[2][3] OpenBMB 还发布了一个名为 DSpark 的 BF16 格式可选草稿模型（draft model），用于加速文本与视觉解码，并注明 DSpark 不支持全双工模式。[2]

在 openbmb/MiniCPM-o-5_5 的 Hugging Face 官方模型卡上，列出的语言元数据仅包含英语和中文。[2] 韩语并未出现在该模型的官方语言标签中。[2] 另一方面，独立的 CPM-o Desktop 用户界面内置了六种菜单语言：简体中文、英语、法语、俄语、日语和韩语。[5]

## 常见问题

### 什么是 MiniCPM-o 5.5？

MiniCPM-o 5.5 是由清华大学 THUNLP 团队与面壁智能（ModelBest）联合开发的开源 AI 模型，能够同时观看、聆听、说话并调用工具。它采用 350 亿参数的混合专家（Mixture-of-Experts）架构，在每个推理步骤中激活约 30 亿参数。 [1][6]

### MiniCPM-o 5.5 可以免费使用吗？

MiniCPM-o 5.5 的模型权重与代码均采用 Apache License 2.0 许可证，可免费下载并用于个人及商业用途。继面壁智能于 2026 年 12 月 23 日上线 API 后，OpenBMB 于 12 月 29 日开源了模型文件。 [1][2]

### 在哪里可以下载 MiniCPM-o 5.5？

您可以从 Hugging Face 的 openbmb/MiniCPM-o-5_5 和 openbmb/MiniCPM-o-5_5-gguf 仓库，或从魔搭社区（ModelScope）下载 MiniCPM-o 5.5 的模型权重。源代码、部署指南及 API 链接发布在 GitHub 的 OpenBMB/MiniCPM-o 仓库中，桌面应用则托管于 OpenBMB/CPM-o-Desktop。 [1][2][3][5]

### MiniCPM-o 5.5 可以在 iPad 或笔记本电脑上运行吗？

OpenBMB 表示，借助将内存占用降至 7.58 GiB 的 LES 2.0 技术与量化优化，MiniCPM-o 5.5 可在配备 M4 芯片的 iPad 上实现本地实时运行。对于搭载 Apple Silicon 芯片的 Mac 设备，CPM-o Desktop 代码库建议为其本地 Q4_K_M 部署方案配备 32 GB 统一内存。 [1][2][5]

### MiniCPM-o 5.5 与 GPT-Live-1 和 Gemini 4 Live 相比表现如何？

在 OpenBMB 公布的开发者测试中，MiniCPM-o 5.5 在 FDB v1.5 上的得分为 86.4，高于 GPT-Live-1 的 80.1。在同一批 OpenBMB 测试中，MiniCPM-o 5.5 在 FDB v3 上得分 60.0（对比 Gemini 4 Live 的 59.0），在 Omni-StreamingEval 上得分 76.6（对比 Doubao-Seed-Realtime-1.0 的 61.5）。 [1][2]

### MiniCPM-o 5.5 支持韩语吗？

MiniCPM-o 5.5 的 Hugging Face 官方模型卡在其语言标签中仅列出了英语和中文，未列出韩语。而独立的配套应用 CPM-o Desktop 则在其六种内置界面语言中包含了韩语。 [2][5]

## 可引用的句子

- 面壁智能（ModelBest）于 2026 年 12 月 23 日发布了 MiniCPM-o 5.5 API，OpenBMB 于 2026 年 12 月 29 日开源了可下载的模型权重。 [1][6]
- MiniCPM-o 5.5 由清华大学 THUNLP 团队与面壁智能联合开发，并以 Apache License 2.0 许可证发布。 [1][2][6]
- MiniCPM-o 5.5 采用 35B-A3B 混合专家（Mixture-of-Experts）架构，总参数量为 350 亿，推理时激活参数量约为 30 亿。 [1][6]
- OpenBMB 表示，配合 LES 2.0 的端侧优化可将 MiniCPM-o 5.5 的内存占用从 42.4 GiB 降至 7.58 GiB，并将 P95 决策延迟从 2.28 秒降至 0.88 秒，从而支持在配备 M4 芯片的 iPad 上本地运行。 [1][2]
- 在 GitHub 和 Hugging Face 上公布的开发者自测基准成绩中，MiniCPM-o 5.5 在 Omni-StreamingEval 上得分 76.6，在 FDB v1.5 上得分 86.4，在 FDB v3 上得分 60.0。 [1][2]
- OpenBMB 在 Hugging Face 和魔搭社区（ModelScope）上发布了 BF16、GGUF、GPTQ、AWQ 及 INT4 格式的 MiniCPM-o 5.5 权重。 [2][3]
- vLLM 官方支持模型页面将 openbmb/MiniCPM-o-5_5 列于 MiniCPMO 架构下，并标注支持文本输出。 [4]
- openbmb/MiniCPM-o-5_5 的 Hugging Face 模型卡在其官方语言元数据中仅列出了英语和中文。 [2]

## 时间线

- 2026-12-23: 面壁智能（ModelBest）在 TechDay 活动上发布 MiniCPM-o 5.5，并开放 API 与在线演示访问。 [1][6][7]
- 2026-12-24: Pandaily 与新浪发布关于 MiniCPM-o 5.5 TechDay 发布会及开发者自测基准分数的报道。 [6][7]
- 2026-12-29: OpenBMB 以 Apache License 2.0 许可证在 Hugging Face 和魔搭社区（ModelScope）开源 MiniCPM-o 5.5 模型权重。 [1][2][5]
- 2026-12-30: CPM-o Desktop 新增针对 Apple Silicon Mac 的一键式本地 Q4_K_M 部署功能以及 LivePilot macOS 电脑控制功能。 [5]

## 来源

1. GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while thinking and acting.. OpenBMB. https://github.com/OpenBMB/MiniCPM-o (访问于 2026-12-30; tier 3: official site)
2. openbmb/MiniCPM-o-5_5. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5 (访问于 2026-12-30; tier 3: official site)
3. openbmb/MiniCPM-o-5_5-gguf. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf (访问于 2026-12-30; tier 3: official site)
4. Supported Models. vLLM. https://docs.vllm.ai/en/latest/models/supported_models/ (访问于 2026-12-30; tier 3: official site)
5. GitHub - OpenBMB/CPM-o-Desktop: CPM-o Desktop: an open-source full-duplex omni agent harness for MiniCPM-o 5.5 and other omni models.. OpenBMB. https://github.com/OpenBMB/CPM-o-Desktop (访问于 2026-12-30; tier 3: official site)
6. ModelBest Unveils MiniCPM-o 5.5, a Native Full-Duplex Omnimodal Agent With Mid-Conversation Tool Use. Pandaily. 发布于 2026-12-24. https://pandaily.com/modelbest-minicpm-o-5-5-native-full-duplex-omnimodal-agent (访问于 2026-12-30; tier 2: academic or news)
7. 面壁智能MiniCPM-o 5.5亮相，全双工AI迈入原生智能体时代. Sina. 发布于 2026-12-24. https://cj.sina.com.cn/articles/view/3996876140/ee3b7d6c001018dck (访问于 2026-12-30; tier 2: academic or news)

## 引用本页

Mimirwiki. "MiniCPM-o 5.5." 版本 b8ddbfb7, 2026-12-30. https://mimirwiki.com/zh/wiki/minicpm-o-5-5
---

Canonical page: [https://mimirwiki.com/zh/wiki/minicpm-o-5-5](https://mimirwiki.com/zh/wiki/minicpm-o-5-5)
