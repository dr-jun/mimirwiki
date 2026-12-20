---
title: "Gemini Helium"
subtitle: "谷歌推出的轻量级多模态 Gemini 模型，专为速度与高吞吐量工作负载设计"
canonical_url: https://mimirwiki.com/zh/wiki/gemini-helium
language: zh
page_class: entity
revision_sha256: 01b217a416db438b05d31b42a339efd52e1d32a87a5c389ec552c516b3a3908a
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/gemini-helium.md
  txt: https://mimirwiki.com/zh/wiki/gemini-helium.txt
  json: https://mimirwiki.com/zh/wiki/gemini-helium.json
  jsonld: https://mimirwiki.com/zh/wiki/gemini-helium.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-helium
  ko: https://mimirwiki.com/ko/wiki/gemini-helium
  ja: https://mimirwiki.com/ja/wiki/gemini-helium
  es: https://mimirwiki.com/es/wiki/gemini-helium
  de: https://mimirwiki.com/de/wiki/gemini-helium
  fr: https://mimirwiki.com/fr/wiki/gemini-helium
  pt: https://mimirwiki.com/pt/wiki/gemini-helium
  ru: https://mimirwiki.com/ru/wiki/gemini-helium
  it: https://mimirwiki.com/it/wiki/gemini-helium
  hi: https://mimirwiki.com/hi/wiki/gemini-helium
  ar: https://mimirwiki.com/ar/wiki/gemini-helium
---

> Canonical page: [https://mimirwiki.com/zh/wiki/gemini-helium](https://mimirwiki.com/zh/wiki/gemini-helium)

# Gemini Helium

> Gemini Helium 是谷歌快速、轻量的 Gemini 模型，于 2026 年 12 月 18 日发布，用以接替 Gemini 4 Hydrogen，覆盖开发者、企业和消费者产品。它支持文本、图像、音频和视频输入，上下文窗口为 100 万 token，可配置思考级别（包括 minimal），标准 API 定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元。

Gemini Helium 是谷歌于 2026 年 12 月 18 日发布的轻量级多模态 AI 模型，面向高吞吐量工作负载。它改编自 Gemini 4 Hydrogen，支持文本、图像、音频和视频输入，上下文窗口为 100 万 token。API 定价为每百万输入 token 1.50 美元，每百万输出 token 7.50 美元。

**别名:** gemini-helium, Helium

## 关键事实

- **发布日期:** 2026-12-18（正式发布，GA） [7]
- **API 模型 ID:** gemini-helium [7]
- **标准 API 定价:** 每百万 token 输入 1.50 美元 / 输出 7.50 美元 (截至 2026-12-18) [1]
- **上下文窗口:** 1,048,576 个 token（默认同步输出 128K） [2]
- **知识截止日期:** 2026 年 3 月 [2]

## 事实摘要

- **开发商:** 谷歌（Google DeepMind） [2]
- **模型 ID:** gemini-helium [7]
- **发布阶段:** 正式发布（GA） (截至 2026-12-18) [7]
- **发布日期:** 2026 年 12 月 18 日 [1]
- **前代模型:** Gemini 4 Hydrogen [2]
- **输入模态:** 文本、图像、音频、视频 [7]
- **输出模态:** 文本 [7]
- **统一上下文窗口:** 1,048,576 个 token [7]
- **思考级别:** minimal、low、medium、high、xhigh [4]
- **知识截止日期:** 2026 年 3 月 [2]
- **API 价格（输入/输出）:** 每百万 token 1.50 美元 / 7.50 美元 (截至 2026-12-18) [1]

## Gemini Helium 概述与命名变化

Gemini Helium 是谷歌于 2026 年 12 月 18 日推出的快速、低成本模型，面向高吞吐量任务、并行子智能体（subagent）工作流以及日常辅助场景。[1] 据 Google DeepMind 模型卡（model card）所述，Gemini Helium 改编自 Gemini 4 Hydrogen（也称 Gemini Hydrogen），继承了其核心模型依赖、训练基础和可接受使用框架。[2]

《Ars Technica》报道称，谷歌在推出 Gemini Helium 时取消了版本编号，在过渡期间保留 Hydrogen 可用的同时，由 Helium 取代刚发布一个月的 Gemini 4 Hydrogen，并在其整个生态中推行。[4] 谷歌发言人告诉《Ars Technica》，去掉代数编号可以让开发者和用户无需追踪版本序列即可更便捷地选择模型。[4] 在 Google Cloud 文档中，Gemini Helium 与 Neon、Hydrogen、Carbon、Argon 等同样以元素命名的核心模型并列列出。[6]

## Gemini Helium 规格、定价与可用性

Gemini Helium 接受文本、图像、音频和视频输入，输出文本，API 模型标识符为 `gemini-helium`。[7] Google DeepMind 模型卡列出其统一上下文窗口为 100 万 token，默认同步输出最多 128K token，通过后台长解码（background long decode）最多可输出 100 万 token。[2] Google Cloud 规定上下文与最大输出限制为 1,048,576 个 token，并支持隐式上下文缓存（implicit context caching）、RAG Engine、函数调用、结构化输出、代码执行、URL 上下文、计算机使用（computer use），以及通过 Google 搜索、Google 地图、Agent Search、Parallel Web Search、Exa Web Search 和面向企业的 Web Grounding 实现的搜索落地（search grounding）。[7] `gemini-helium` 不支持模型微调（model tuning）和 Gemini Live API。[7]

谷歌为 Gemini Helium 定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元，与 Gemini 4 Hydrogen 的费率一致。[1][4] 在开发者反馈推动下，谷歌恢复了 `minimal` 思考级别，与 `low`、`medium`、`high`、`xhigh` 并列，便于应对对延迟敏感的路由及预算控制。[1][4]

| 渠道 | 截至 2026-12-18 的推出状态 | 访问说明 |
| --- | --- | --- |
| Gemini API 与 Google AI Studio | 可用 | 使用模型 ID `gemini-helium`；已恢复 `minimal` 思考 [1][7] |
| Google Antigravity | 可用 | 专为较大模型下的并行子智能体执行而构建 [1] |
| Gemini 平台 / 企业版方案 | 全球范围正式发布（GA） | 在部分地区向已验证的企业客户开放；管理控制台开关 [5][7] |
| Gemini 应用 | 可用 | 免费用户通过自动模型选择获得 Helium [1][4] |
| Google 搜索中的 AI 模式 | 可用 | Google AI Pro 和 Ultra 订阅用户 [1] |

## Gemini Helium 基准测试与安全评估

在默认思考级别下，谷歌称 Gemini Helium 的智能综合得分与 Gemini Hydrogen 的最高分持平，同时输出 token 减少 40% 以上。[1] 在谷歌内部的实时编程测试中，Gemini Helium 在 `medium` 思考级别下将估算成本降低 20% 至 30%，在 `xhigh` 下编程轮次速度最高提升至两倍，重复读取文件次数减少 54%，开发者取消或回滚操作减少 40%。[1]

| 基准测试（2026 年 12 月） | Gemini Helium | Gemini Hydrogen | GPT-6.1 Terra | Claude Sonnet 5.5 |
| --- | --- | --- | --- | --- |
| AA Index v5.1 | 55 | 50 | 47 | 52 |
| SWE-sweep（mini-SWE） | 9.1% | 5.3% | 6.2% | 6.1% |
| SWE-sweep（Antigravity CLI） | 18.9% | 13.5% | N/A | N/A |
| Terminal-Bench 4.1 | 60.0% | 59.7% | 53.3% | 63.9% |
| Agents' Last Exam v1.1（ALE Claw） | 74.3% | 67.3% | 65.0% | 68.8% |
| AutomationBench v1.5（Pass^5） | 52.0% | 44.0% | 24.0% | 35.0% |
| GraphWalks（256k 至 1M，BFS F1） | 86.8% | 58.5% | 76.0% | 77.9% |
| Terminal-Bench Science | 61.0% | 52.9% | 58.3% | 59.9% |
| HLE-Diamond | 64.7% | 58.8% | 47.3% | 53.3% |

表中所有数据均来自 Google DeepMind 截至 2026 年 12 月的模型卡；原表中的破折号以 N/A 表示。[2] 在 Arena 的 Code Arena: WebDev 排行榜上，谷歌报告 Gemini Helium 比 Hydrogen 高出 56 分（1,755 对 1,699）；在 TrustyWebBench v1.8 上得分为 7.5%，而 Hydrogen 为 1.5%。[1] 在安全方面，谷歌报告称，在 Gray Swan 的评估中，Gemini Helium 将成功的生物红队攻击减少到约三分之一，并在 Gray Swan 间接提示注入基准 2.0（Indirect Prompt Injection Benchmark 2.0）上使 1.3% 的攻击成功，而 Hydrogen 为 3.7%。[1] 在内部评估中，谷歌记录到 Gemini Helium 在 1.2% 的任务中出现编码捷径（Hydrogen 为 3.2%），并且在不到千分之一的多步智能体运行中出现未对齐行为。[1]

## Gemini Helium 局限性与未经确认的信息

Google DeepMind 模型卡指出，Gemini Helium 的知识截止日期为 2026 年 3 月，并且仍可能出现幻觉、偶发的速度变慢或超时，以及在较高思考级别下 token 用量更高的情况。[2] 谷歌表示，抗越狱能力的相关工作仍在进行中；在 Google Cloud 上的企业访问受 Google 前沿模型条款约束，且取决于地区可用性。[2][5][7]

截至 2026 年 12 月 18 日公布的所有速度、编码成本节省（20% 至 30%）、token 减少（40% 以上）及基准测试数据均来自谷歌和 Google DeepMind。[1][2] 截至 2026 年 12 月 19 日，尚未确认第三方独立验证真实编程场景下的成本降低幅度、持续生产流量下的延迟，以及各地区和 Google Workspace 推出的完成时间。[1][4][5]

## 常见问题

### 什么是 Gemini Helium？

Gemini Helium 是谷歌于 2026 年 12 月 18 日发布的轻量级多模态 AI 模型，面向快速、高吞吐量任务、编程以及并行子智能体工作流。它在谷歌基于元素的无版本号命名方式下接替 Gemini 4 Hydrogen。 [1][2][4]

### Gemini Helium API 的价格是多少？

截至 2026 年 12 月 18 日，谷歌对 Gemini Helium API 的定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元，与 Gemini 4 Hydrogen 的标准费率相同。开发者可以在 minimal 到 xhigh 之间调整思考级别，以平衡延迟与开支。 [1][4]

### Gemini Helium 支持哪些输入与上下文窗口？

Gemini Helium 接受文本、图像、音频和视频输入，输出文本。它提供统一的 1,048,576 个 token 上下文窗口，支持默认同步输出最多 128K token，并可通过后台长解码输出最多 100 万个 token。 [2][7]

### Gemini Helium 是否支持微调或 Gemini Live API？

不支持。根据 Google Cloud 模型规格页面，截至 2026 年 12 月 18 日，gemini-helium 既不支持模型调优，也不支持 Gemini Live API。 [7]

## 可引用的句子

- 谷歌于 2026 年 12 月 18 日以模型 ID gemini-helium 将 Gemini Helium 推向正式发布（GA）。 [1][7]
- Gemini Helium 改编自 Gemini 4 Hydrogen，并在模型名称中去掉了版本编号。 [2][4]
- 截至 2026 年 12 月 18 日，Gemini Helium 标准 API 定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元。 [1][4]
- Gemini Helium 支持文本、图像、音频和视频输入，统一上下文窗口为 1,048,576 个 token，知识截止日期为 2026 年 3 月。 [2][7]
- 谷歌报告 Gemini Helium 在 Artificial Analysis Intelligence Index v5.1 上得分为 55，在 AutomationBench v1.5 上得分为 52.0%。 [1][2]
- 谷歌报告 Gemini Helium 在 Gray Swan 间接提示注入基准 2.0 上的攻击成功率为 1.3%，而 Gemini Hydrogen 为 3.7%。 [1]

## 时间线

- 2026-03: Gemini Helium 模型卡中记录的知识截止日期。 [2]
- 2026-12-18: 谷歌宣布并在 Gemini API、AI Studio、Antigravity、Google Cloud 企业版、Gemini 应用以及搜索中的 AI 模式中推出 Gemini Helium。 [1][5][7]

## 来源

1. Gemini Helium: fast AI for high-volume workloads. Google. 发布于 2026-12-18. https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ (访问于 2026-12-19; tier 3: official site)
2. Gemini Helium - Model Card. Google DeepMind. 发布于 2026-12-18. https://deepmind.google/models/model-cards/gemini-helium/ (访问于 2026-12-19; tier 3: official site)
3. Developer's guide to Gemini Helium. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium (访问于 2026-12-19; tier 3: official site)
4. Gemini Helium is available today, replacing the month-old Gemini 4 Hydrogen. Ars Technica. 发布于 2026-12-18. https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/ (访问于 2026-12-19; tier 2: academic or news)
5. Enterprise, Enterprise Plus, and Pay-as-you-go plans release notes. Google Cloud Documentation. 发布于 2026-12-18. https://docs.cloud.google.com/gemini-enterprise/client/enterprise/release-notes (访问于 2026-12-19; tier 3: official site)
6. Google models | Gemini platform. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/google-models?hl=en (访问于 2026-12-19; tier 3: official site)
7. Gemini Helium | Gemini platform. Google Cloud Documentation. 发布于 2026-12-18. https://docs.cloud.google.com/gemini/platform/models/gemini/helium?hl=en (访问于 2026-12-19; tier 3: official site)

## 引用本页

Mimirwiki. "Gemini Helium." 版本 01b217a4, 2026-12-19. https://mimirwiki.com/zh/wiki/gemini-helium
---

Canonical page: [https://mimirwiki.com/zh/wiki/gemini-helium](https://mimirwiki.com/zh/wiki/gemini-helium)
