---
title: "DeepSeek-V4.1-Flash"
subtitle: "DeepSeek推出的开放权重多模态混合专家（MoE）模型系列，于2026年12月更新至DeepSeek-V4.1-Flash-1214，并在OpenRouter开放权重调用量与Fireworks DeepSWE v1.1榜单中位居首位"
canonical_url: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
language: zh
page_class: entity
revision_sha256: bee3d2dbf3f87f6d7e8a5202cd8ff77b287d3754a07a6e33114e0bf54f01d8e3
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 14
alternates:
  md: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash](https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> DeepSeek-V4.1-Flash于2026年9月10日发布（含5520亿基础参数与1960亿Engram参数，上下文窗口达100万token），10月更新至1017版本，并于2026年12月14日升级至DeepSeek-V4.1-Flash-1214，同时保持deepseek-flash的API定价不变。OpenRouter《2026年AI现状》（State of AI 2026）报告（涵盖3130万亿token）显示，在2026年10月1日至11月30日期间，V4.1 Flash 1017处理了33%的软件实现类token，而Claude Opus 5.5占3.5%的token消耗与27%的支出。在Fireworks于12月16日更新的DeepSWE v1.1排行榜上，1214版本以80.0%的成绩（单次任务成本0.16美元）位列第一。

DeepSeek-V4.1-Flash是DeepSeek基于MIT许可证发布的开放权重多模态混合专家（MoE）模型系列，支持文本与视觉输入，并通过API名称deepseek-flash提供托管服务。

**别名:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, DeepSeek-V4.1-Flash-1017, deepseek-flash

## 关键事实

- **开发商:** DeepSeek [1]
- **最新检查点:** DeepSeek-V4.1-Flash-1214（2026年12月14日） (截至 2026-12-26) [1]
- **API名称与定价:** deepseek-flash（12月14日更新后价格不变） (截至 2026-12-26) [2]
- **架构:** 552B基础参数 + 196B Engram参数（共748B）；CED架构输入激活8B / 输出激活16B（OpenRouter） [7]
- **OpenRouter份额（2026年10月1日至11月30日）:** V4.1 Flash 1017在37项任务中的29项领跑；占软件实现类token的33% (截至 2026-12-26) [9]
- **Fireworks DeepSWE v1.1（2026年12月16日）:** 第1名 DeepSeek V4.1 Flash (1214)：80.0% avg@3，单任务成本0.16美元 (截至 2026-12-26) [10]

## 事实摘要

- **模型系列:** DeepSeek-V4.1-Flash [1]
- **类别:** 多模态MoE语言模型（CED） [12]
- **许可证:** MIT（权重在Hugging Face开源） [5]
- **API模型名称:** deepseek-flash（指向1214版本） [4]
- **当前版本:** DeepSeek-V4.1-Flash-1214（2026年12月14日） [2]
- **上一版本:** DeepSeek-V4.1-Flash-1017（2026年10月17日） [2]
- **技术报告:** arXiv:2609.19969（2026年9月17日） [7]
- **训练硬件:** 基于NVIDIA与昇腾（Ascend）950DT GPU联合训练 [2]

## DeepSeek-V4.1-Flash架构与参数构成

DeepSeek于2026年9月10日推出支持原生视觉能力的多模态混合专家（MoE）模型DeepSeek-V4.1-Flash，随后于2026年9月17日发布技术报告（arXiv:2609.19969），并于2026年10月17日发布1017检查点版本。[1][7] 技术报告指出，该模型包含**5520亿（552B）基础参数**与**1960亿（196B）Engram参数**（合计7480亿参数），具备100万（1M）token上下文窗口，托管API最高支持384K输出token。[4][7] OpenRouter的模型页面进一步介绍称，该系列是DeepSeek首个基于因果编码器-解码器（Causal Encoder-Decoder，简称CED）架构构建的模型，从552B主干网络中**在输入端激活8B参数、在输出端激活16B参数**，并配合压缩KV缓存技术。[12][13]

2026年12月初，Axel Labs还展示了在单张24GB RTX 4090 GPU搭配AMD EPYC 9534 CPU与468.1 GiB常驻主机内存的环境下，以原始FP8 + MXFP4精度运行1017版本权重（合计748B参数）。[8]

## DeepSeek-V4.1-Flash-1214更新、基准测试与计算机操控

2026年12月14日，DeepSeek在网页端、App端与API端全面以`DeepSeek-V4.1-Flash-1214`替换了1017版本，并说明该模型在NVIDIA与昇腾（Ascend）950DT GPU上联合训练完成，权重已基于MIT许可证发布至Hugging Face。[1][2][5] API调用方继续使用`deepseek-flash`，定价维持不变，同时支持思考模式（默认）与非思考模式、视觉输入以及工具调用。[2][4][6]

| 基准测试（官方公布） | DeepSeek-V4.1-Flash-1214 | 公布的测试条件 | 来源 |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | 使用Claude Code测试框架获得的编程智能体得分 | [2] |
| Terminal Bench Science 0.1 | 46.5 | DeepSeek 12月14日更新日志 | [2] |
| SWE-sweep | 13.1 | 使用Claude Code测试框架获得的编程智能体得分 | [2] |
| OSWorld V2.1 | 83.3 | 官方离线子集（82项任务，无互联网连接） | [2] |
| THU-ResearchMath | 65.7 | 清华大学65题非公开数学测试集 | [2] |

DeepSeek表示，`1214`在相近输出长度下通过并行工具调用缩短了端到端实际耗时，并强化了长程计算机操控（computer use）能力。[1][2] DeepSeek的计算机操控指南明确将模型的屏幕推理与动作规划能力，同外部智能体框架以及持有权限并执行实际桌面操作的本地执行程序区分开来。[1][3]

## 2026年OpenRouter使用规模与智能体占比

OpenRouter发布的《2026年AI现状》（*State of AI 2026*）报告（涵盖2025年12月至2026年11月间的**3130万亿token**与**2090亿次请求**）记录了市场向自主智能体与低成本开放权重模型的显著转向。[9] 平台周调用量从2025年12月1日当周的**5.4万亿token**攀升至2026年11月最后一个完整周的**250万亿token**；同期付费token增长**52倍**，付费支出增长**8.4倍**，每百万付费token的平均价格则从**0.88美元降至0.14美元**，降幅达**84%**。[9] 智能体（Agentic）API密钥的token消耗量在**2026年2月2日**当周超越人类用户（其中**2月6日**为智能体单日消耗首次超过人类），到11月已占**总token的79%**、**总支出的54%**以及**总请求的21%**（2025年12月token占比仅为19%）。[9] 智能体输入token的缓存读取比例从2025年12月1日当周的**55%**上升至2026年11月9日当周的**91%**（同期人类密钥的这一比例为20%至27%）。[9]

开放权重模型在OpenRouter总token中的占比从**31%**（2025年12月1日当周）扩大至**73%**（11月9日当周）和**78%**（11月23日当周）。[9] 到11月，DeepSeek占所有开放权重token的**65%**，仅**V4.1 Flash 1017**一款模型在11月9日当周就处理了近一半的开放权重token。[9] 在**2026年10月1日至11月30日**期间，尽管`V4.1 Flash 1017`在该统计窗口中途才发布，仍在**37项任务中的29项**上位居token调用量第一，而`Claude Opus 5.5`则在18项任务上领跑支出额。[9] 在按支出计最大的软件实现（software implementation）任务中，`V4.1 Flash 1017`处理了**33%的token**，而`Claude Opus 5.5`占**3.5%的token与27%的支出**。[9]

《东亚日报》（Dong-A Ilbo）于2026年12月26日报道同一研究时指出，智能体循环消耗token的方式与人类对话截然不同：2026年10月，智能体平均每次会话包含**112条消息**（人类为6条），两次请求间隔中位数为**8.5秒**（人类为47秒），且**99%**的token用于读取输入上下文而非生成回答。[11]

## Fireworks DeepSWE v1.1成绩与基准验证器局限

在Fireworks AI的*DeepSWE v1.1*排行榜（最后更新于2026年12月16日；涵盖**26款模型**，针对多层调试任务按`avg@3`计分）上，`DeepSeek V4.1 Flash (1214)`排名第一，领先于多款高成本闭源专有模型。[10]

| 排名 | 模型 | 得分 (avg@3) | 成本（美元 / 任务） | 耗时（秒 / 任务） |
| --- | --- | --- | --- | --- |
| 1 | **DeepSeek V4.1 Flash (1214)** | **80.0%** | **$0.16** | **695** |
| 2 | GPT-6.3 Astra | 77.8% | $6.98 | 1,242 |
| 3 | Gemini 4 Carbon | 76.4% | $7.90 | 3,970 |
| 4 | MiniMax M3.1 Flash | 73.2% | $0.35 | 1,260 |
| 10 | DeepSeek V4.1 Flash (1017) | 69.6% | $0.17 | 505 |
| 14 | Claude Opus 5.5 | 68.4% | $13.16 | 3,110 |

独立的基准评分研究提示，在解读榜单分差时需保持谨慎。Fidian在2026年12月6日发布的一项审计中，对**17款前沿模型**在**20项基准测试**中产生的约**50,000次智能体执行轨迹（rollouts）**进行了核查，发现官方验证器的平均**精确率（precision）为79.2%**、平均**召回率（recall）为68.5%**（20项基准中仅有**7项**在两项指标上均超过80%），这压低了`Terminal-Bench 4.1`（**召回率73%**）和`Harvey LAB`（**召回率29%**）的得分。[14] Fidian还指出，存在缺陷的验证器在`DeepSWE 1.1`上最多可将较弱模型的排名虚高**8个名次**，并使Best-of-n优化在真实性能原地踏步的情况下呈现出超过**+30个百分点**的表面通过率提升。[14]

## DeepSeek-V4.1-Flash开放权重与API接入

开发者既可以从Hugging Face下载采用MIT许可证的`deepseek-ai/DeepSeek-V4.1-Flash-1214`权重进行私有化部署，也可以通过兼容OpenAI格式（`https://api.deepseek.com`）或兼容Anthropic格式（`https://api.deepseek.com/anthropic`）的接口调用托管的`deepseek-flash`端点。[4][5][6] OpenRouter也提供第三方路由服务，同时支持`deepseek/deepseek-v4.1-flash`与固定快照版本`deepseek/deepseek-v4.1-flash-1017`。[12][13] DeepSeek定价页面显示，`deepseek-flash`支持1M上下文、384K最大输出、JSON输出、工具调用、Responses API以及视觉能力，且费率维持不变（缓存命中输入token低峰期0.003美元/百万token起，高峰期0.006美元/百万token起）。[4]

## DeepSeek-V4.1-Flash评测局限与待核实事项

DeepSeek于2026年12月14日公布的基准测试表反映的是特定测试框架或测试子集下的企业自报数据，其中包括无互联网连接的82题OSWorld V2.1离线子集以及清华大学非公开数学测试集。[2] DeepSeek官方亦指出，尽管1214版本可媲美参数规模更大的开源模型，但与领先的闭源专有模型相比仍存在差距。[1] 虽然Fireworks在12月16日更新的`DeepSWE v1.1`榜单提供了第三方代码调试排名，但Fidian于12月6日发布的验证器审计表明，自动评分误差可能会改变前沿智能体基准测试中的名次排序。[10][14]

OpenRouter的使用数据仅代表经由OpenRouter路由的流量，而非整个AI市场的全貌。[9] 截至2026年12月26日，针对DeepSeek在12月14日公布的其他基准测试的独立第三方复现结果、真实桌面自动化场景下的成功率，以及将`1214`与`Claude Opus 5.6`直接对比的未经核实第三方说法，均尚未得到确认。[2][3]

## 常见问题

### 2026年12月14日的DeepSeek-V4.1-Flash-1214更新有哪些变化？

DeepSeek在网页端、App端与API端以DeepSeek-V4.1-Flash-1214替换了10月发布的1017检查点版本，改进了长程计算机操控与并行工具调用能力，同时保持deepseek-flash的API名称与定价不变。 [1][2][4]

### 2026年末DeepSeek V4.1 Flash 1017在OpenRouter上的使用有多广泛？

按token调用量计极为广泛。OpenRouter《2026年AI现状》报告显示，2026年10月1日至11月30日期间，V4.1 Flash 1017在37项任务中的29项领跑token调用量，并处理了33%的软件实现类token；相比之下，Claude Opus 5.5占3.5%的token调用量与27%的支出。 [9][11]

### DeepSeek-V4.1-Flash-1214在Fireworks的DeepSWE v1.1排行榜上排名第几？

在26款模型中排名第一。在2026年12月16日的更新中，1214取得了80.0%（avg@3）的得分，单任务成本0.16美元、耗时695秒，领先于GPT-6.3 Astra（77.8%，6.98美元）和Gemini 4 Carbon（76.4%，7.90美元）。 [10]

### 像DeepSWE v1.1这样的智能体基准测试得分是否完全没有误差？

不是。Fidian于2026年12月6日针对20项智能体基准测试约50,000次执行轨迹的审计发现，验证器平均精确率为79.2%、平均召回率为68.5%，存在缺陷的验证器最多可在DeepSWE 1.1上使较弱模型的排名偏移8个名次。 [14]

### DeepSeek-V4.1-Flash-1214权重基于什么许可证发布？

Hugging Face上deepseek-ai/DeepSeek-V4.1-Flash-1214的官方模型卡标明其采用MIT许可证。 [5]

### DeepSeek-V4.1-Flash-1214能否独立控制桌面计算机？

不能。DeepSeek的计算机操控指南将模型的屏幕分析与动作决策能力，同外部智能体框架以及持有权限并执行桌面操作的本地执行程序明确区分开来。 [1][3]

## 可引用的句子

- 2026年12月14日，DeepSeek在网页端、App端与API端以DeepSeek-V4.1-Flash-1214替换了DeepSeek-V4.1-Flash-1017，同时保持deepseek-flash的API名称与定价不变。 [1][2][4][6]
- 技术报告arXiv:2609.19969列明模型包含552B基础参数与196B Engram参数（合计748B），OpenRouter则描述其采用输入激活8B参数、输出激活16B参数的CED非对称激活架构。 [7][12][13]
- OpenRouter《2026年AI现状》报告（涵盖2025年12月至2026年11月的3130万亿token）发现，2026年10月1日至11月30日期间，DeepSeek V4.1 Flash 1017在37项任务中的29项领跑token调用量，并占软件实现类token的33%，而Claude Opus 5.5占3.5%的token与27%的支出。 [9][11]
- 在Fireworks AI的DeepSWE v1.1排行榜（2026年12月16日更新；共26款模型，按avg@3计分）上，DeepSeek V4.1 Flash (1214)以80.0%的成绩（单任务成本0.16美元，耗时695秒）位居第1名，领先于得分77.8%（6.98美元）的GPT-6.3 Astra。 [10]
- Fidian于2026年12月6日发布的验证器审计（约50,000次执行轨迹、17款模型、20项基准）报告称，20项基准中仅有7项在精确率与召回率上同时超过80%，并指出DeepSWE 1.1上存在最高达8个名次的潜在排名虚高。 [14]
- DeepSeek的计算机操控文档将模型的推理过程与外部智能体框架及操作桌面应用程序的本地执行程序区分开来。 [1][3]

## 时间线

- 2026-02-06: 在OpenRouter平台上，自主智能体API密钥的单日token消耗量首次超越人类用户（该跨越发生于2月2日当周）。 [9][11]
- 2026-09-10: DeepSeek发布采用MIT许可证的多模态MoE模型DeepSeek-V4.1-Flash。 [1]
- 2026-09-17: DeepSeek提交技术报告arXiv:2609.19969，详细披露552B基础参数加196B Engram参数的设计与1M上下文窗口。 [7]
- 2026-10-17: DeepSeek在Hugging Face与API端发布DeepSeek-V4.1-Flash-1017检查点版本。 [1][2][13]
- 2026-12-03: Axel Labs展示使用单张24GB RTX 4090搭配468.1 GiB服务器内存运行DeepSeek-V4.1-Flash-1017。 [8]
- 2026-12-06: Fidian发布针对20项智能体基准测试约50,000次执行轨迹的审计报告，指出包括DeepSWE 1.1排名偏移在内的评分召回率与精确率误差。 [14]
- 2026-12-14: DeepSeek将网页端、App端及deepseek-flash API升级至采用MIT许可证的DeepSeek-V4.1-Flash-1214，定价保持不变并提升计算机操控能力。 [1][2][5]
- 2026-12-16: Fireworks AI更新DeepSWE v1.1排行榜，DeepSeek V4.1 Flash (1214)以80.0% avg@3的成绩（单任务成本0.16美元）位列第1名。 [10]
- 2026-12-26: 《东亚日报》报道OpenRouter《2026年AI现状》研究结果，重点关注智能体token增长以及DeepSeek V4.1 Flash 1017在软件实现任务中高达33%的token份额。 [9][11]

## 来源

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. 发布于 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (访问于 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. 发布于 2026-12-14. https://api-docs.deepseek.com/updates/ (访问于 2026-12-26; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (访问于 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (访问于 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. 发布于 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (访问于 2026-12-26; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (访问于 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. 发布于 2026-09-17. https://arxiv.org/html/2609.19969 (访问于 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. 发布于 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (访问于 2026-12-15; tier 3: official site)
9. State of AI 2026. OpenRouter. https://openrouter.ai/state-of-ai/2026 (访问于 2026-12-26; tier 2: academic or news)
10. DeepSWE v1.1 leaderboard | Fireworks Specialized Intelligence Index. Fireworks AI. 发布于 2026-12-16. https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1 (访问于 2026-12-26; tier 2: academic or news)
11. AI 부리는 최대 큰손은 AI 에이전트… 토큰 사용량 79% 차지. Dong-A Ilbo. 发布于 2026-12-26. https://www.donga.com/news/Economy/article/all/20261225/135267578/2 (访问于 2026-12-26; tier 2: academic or news)
12. DeepSeek: DeepSeek V4.1 Flash. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash (访问于 2026-12-26; tier 2: academic or news)
13. DeepSeek: DeepSeek V4.1 Flash 1017. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017 (访问于 2026-12-26; tier 2: academic or news)
14. Benchmarking the benchmarks. Fidian. 发布于 2026-12-06. https://fidian.ai/blog/benchmarking-the-benchmarks/ (访问于 2026-12-26; tier 2: academic or news)

## 引用本页

Mimirwiki. "DeepSeek-V4.1-Flash." 版本 bee3d2db, 2026-12-26. https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash](https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash)
