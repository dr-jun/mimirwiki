---
title: "Tinker Serving"
subtitle: "Thinking Machines Lab 为在 Tinker 上微调的自定义模型提供的托管式无服务器推理服务"
canonical_url: https://mimirwiki.com/zh/wiki/tinker-serving
language: zh
page_class: entity
revision_sha256: 193f74cb53c80c48152efe9aab620d49196de3960f5c0d6902089ed5d6a4cc36
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/tinker-serving.md
  txt: https://mimirwiki.com/zh/wiki/tinker-serving.txt
  json: https://mimirwiki.com/zh/wiki/tinker-serving.json
  jsonld: https://mimirwiki.com/zh/wiki/tinker-serving.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinker-serving
  ko: https://mimirwiki.com/ko/wiki/tinker-serving
  ja: https://mimirwiki.com/ja/wiki/tinker-serving
  es: https://mimirwiki.com/es/wiki/tinker-serving
  de: https://mimirwiki.com/de/wiki/tinker-serving
  fr: https://mimirwiki.com/fr/wiki/tinker-serving
  pt: https://mimirwiki.com/pt/wiki/tinker-serving
  ru: https://mimirwiki.com/ru/wiki/tinker-serving
  it: https://mimirwiki.com/it/wiki/tinker-serving
  hi: https://mimirwiki.com/hi/wiki/tinker-serving
  ar: https://mimirwiki.com/ar/wiki/tinker-serving
---

> Canonical page: [https://mimirwiki.com/zh/wiki/tinker-serving](https://mimirwiki.com/zh/wiki/tinker-serving)

# Tinker Serving

> Tinker Serving 是 Thinking Machines Lab 面向 Tinker 自定义模型的托管式生产推理服务，于 2026 年 12 月 9 日启动公开测试。该服务在美国的预配置端点上运行，与突发性训练负载隔离，支持兼容 OpenAI 和 Anthropic 的 API 以及底层流式推理 SDK。上线时支持 7 个上下文窗口为 256K 的模型，公开测试期间的可用率目标为至少 99.9%。

Tinker Serving 是 Thinking Machines Lab 于 2026 年 12 月 9 日推出公开测试版的托管式无服务器推理服务，用于部署和调用在 Tinker 平台上微调的自定义模型。开发者可以通过专用端点将生产请求路由至已保存的 LoRA 检查点，无需导出模型权重或管理部署基础设施。

**别名:** Tinker Serving 公开测试版

## 关键事实

- **开发方:** Thinking Machines Lab [1]
- **公开测试启动日期:** 2026-12-09（无需加入候补名单） [1]
- **公开测试支持的模型:** 7 个模型（推理上下文窗口均为 256K） (截至 2026-12-11) [1]
- **公开测试可用率目标:** 至少 99.9%（目标值，非服务级别协议承诺） (截至 2026-12-11) [1]
- **部署地区:** 美国（US） (截至 2026-12-11) [2]

## 事实摘要

- **服务名称:** Tinker Serving [1]
- **服务提供方:** Thinking Machines Lab [1]
- **发布状态:** 公开测试（于 2026-12-09 启动） (截至 2026-12-11) [1]
- **所属平台:** Tinker（于 2025-10-01 公布） [6]
- **推理服务端点:** https://serving.thinkingmachines.dev [3]
- **兼容接口:** OpenAI API、Anthropic Messages API、推理 SDK（Inference SDK） [1]
- **计费方式:** 预填充和采样分别按每百万词元计费 (截至 2026-12-11) [4]
- **服务地区:** 美国 (截至 2026-12-11) [2]
- **SDK 代码仓库:** github.com/thinking-machines-lab/tinker（Apache-2.0） [5]

## Tinker Serving 的背景与公开测试

Thinking Machines Lab 于 2025 年 10 月 1 日首次公布 Tinker。该托管式 API 支持在共享计算集群上使用低秩适配（LoRA）微调开放权重语言模型，并配套提供采用 Apache-2.0 许可证发布的开源 Python SDK。[5][6] 2026 年 12 月 9 日，Thinking Machines Lab 启动 Tinker Serving 公开测试，已有 Tinker API 密钥的用户无需加入候补名单即可使用。[1]

Tinker Serving 将后训练流程直接接入应用推理，使团队能够用自定义检查点提供推理服务，无需导出权重或运维独立的推理集群。[1] BottleCap AI 等外部开发者也发布了经过后训练的开放权重模型，例如 Qwen4-35B-A3B，该模型是 Tinker Serving 公开测试支持的七个基础模型之一。[1][7]

## Tinker Serving 的架构、API 与检查点使用流程

Tinker Serving 通过专用推理端点将生产推理与训练任务分开，为端点预先配置优先使用的算力，并实时监控运行状况。[1] Thinking Machines Lab 表示，生产推理针对缩短首词元延迟（TTFT）进行了优化，并与训练负载的突发峰值隔离。公开测试期间的可用率目标为至少 99.9%。[1]

开发者在兼容推理服务的基础模型上训练得到 LoRA 检查点，使用 `save_weights_for_sampler` 保存权重，然后等待训练会话结束，再调用 `https://serving.thinkingmachines.dev`。[3] 请求中的模型字符串由推理服务模型 ID 和 `tinker://` 检查点路径组成，两者以分号分隔。[3] Tinker Serving 支持兼容 OpenAI 的端点（在 `/prod/oai/api/v1` 下提供 `/chat/completions` 和 `/completions`）、兼容 Anthropic 的端点（在 `/prod/anthropic/api` 下提供 `/v1/messages` 和 `/v1/messages/count_tokens`），以及提供原始词元和完整对数概率（logprobs）的底层流式推理 SDK。[1][3]

## Tinker Serving 支持的模型与公开测试定价

公开测试期间，Tinker Serving 推理与 Tinker 常规采样采用相同的每百万词元费率，命中缓存的预填充输入词元享受较低费率。[1][4] 截至 2026 年 12 月 11 日，Tinker Serving 提供七个模型，每个模型均支持 256K 的推理上下文窗口。同一基础模型的 LoRA 权重可在不同上下文长度下使用。[4]

| 模型 | 上下文窗口 | 预填充（美元/百万词元） | 缓存预填充（美元/百万词元） | 采样（美元/百万词元） |
| --- | --- | --- | --- | --- |
| Inkling 2 Small | 256K | $0.30 | $0.03 | $1.00 |
| Inkling 2 Mini | 256K | $0.15 | $0.015 | $0.50 |
| GLM-5.3 | 256K | $3.78 | $0.756 | $12.15 |
| GLM-5.3-Flash | 256K | $0.60 | $0.12 | $1.40 |
| DeepSeek-V4.1-Flash-1017 | 256K | $0.35 | $0.035 | $1.40 |
| Qwen4-35B-A3B | 256K | $0.12 | $0.012 | $0.96 |
| Qwen3.8-27B | 256K | $0.50 | $0.10 | $3.50 |

用户须先接受《Tinker Serving 补充条款》并配置计费，方可发送推理请求。检查点可随时下载。[3][4]

## Tinker Serving 的数据处理与公开测试限制

根据 Tinker Serving 文档，Thinking Machines Lab 不会使用客户的提示词、输出或检查点来训练或微调其模型。通过兼容 OpenAI 的 API、兼容 Anthropic 的 API 或推理 SDK 发起的请求处理完毕后，提示词和输出均不予保留。[2] 信任与安全（Trust and Safety）审查属于例外。自动安全分类器会抽查部分请求，检查其是否违反可接受使用政策。被标记的内容将保留 30 天，如法律要求，则保留更长时间。企业客户可通过电子邮件咨询如何选择退出。[2]

截至 2026 年 12 月 11 日，Tinker Serving 在美国地区运行，公开测试期间开放的功能有限，并设有默认并发上限，以保障服务可靠性。[1][2] 独立测得的可用率、正式的合同服务级别保证、公开测试结束日期，以及支持更多模型或扩展至其他地区的安排均未公布。[1][2]

## 常见问题

### Tinker Serving 与 Tinker 的训练服务有何区别？

Tinker 的训练服务执行 LoRA 更新等微调任务。Tinker Serving 在独立的专用推理端点上运行，预先配置算力以缩短首词元延迟，并与突发性训练流量隔离。 [1][6]

### 应用可以通过哪些 API 调用 Tinker Serving？

应用可通过兼容 OpenAI 的路由（/chat/completions 和 /completions）、兼容 Anthropic Messages 的路由（/v1/messages 和 /v1/messages/count_tokens），或提供原始词元和完整对数概率的底层流式推理 SDK 调用 Tinker Serving。 [1][3]

### Tinker Serving 公开测试支持哪些模型？

2026 年 12 月 9 日启动公开测试时，Tinker Serving 支持七个上下文窗口为 256K 的模型：Inkling 2 Small、Inkling 2 Mini、GLM-5.3、GLM-5.3-Flash、DeepSeek-V4.1-Flash-1017、Qwen3.8-27B 和 Qwen4-35B-A3B。 [1][4]

### 99.9% 的可用率是实测结果还是公开测试目标？

Thinking Machines Lab 将至少 99.9% 的可用率列为公开测试期间的目标。该数字并非历史实测结果，也不构成正式合同保证。 [1][2]

### Thinking Machines Lab 会使用 Tinker Serving 的提示词或输出来训练模型吗？

不会。Tinker Serving 文档指出，提示词、输出和检查点不会用于训练或微调模型，也不会在请求处理完毕后保留。如果某条抽查请求被自动安全分类器标记，相关内容会保留 30 天。 [2]

## 可引用的句子

- Thinking Machines Lab 于 2026 年 12 月 9 日启动 Tinker Serving 公开测试，已有 Tinker API 密钥的用户无需加入候补名单。 [1]
- Tinker Serving 在预先配置算力的专用推理端点上运行，与突发性训练负载隔离，公开测试期间的可用率目标为至少 99.9%。 [1]
- Tinker Serving 支持兼容 OpenAI 的 API、兼容 Anthropic Messages 的 API，以及提供原始词元和完整对数概率的底层流式推理 SDK。 [1][3]
- 公开测试启动时，Tinker Serving 支持七个上下文窗口为 256K 的模型，按每百万词元计费，费率与 Tinker 常规采样相同。 [1][4]
- Tinker Serving 在美国地区运行，不会使用客户的提示词、输出或检查点来训练 Thinking Machines Lab 的模型。 [2]
- 要在 Tinker Serving 上部署微调模型，开发者须通过 save_weights_for_sampler 保存 LoRA 权重，并在训练会话结束后传入以分号分隔的推理服务模型 ID 和检查点路径。 [3]

## 时间线

- 2025-10-01: Thinking Machines Lab 宣布启动 Tinker 封闭测试，提供用于微调开放权重模型的托管式 LoRA API。 [6]
- 2026-12-08: Thinking Machines Lab 将 Qwen4-35B-A3B 加入 Tinker 的模型列表。 [1]
- 2026-12-09: Thinking Machines Lab 启动 Tinker Serving 公开测试，支持七个模型，并提供兼容 OpenAI 和 Anthropic 的 API 以及流式推理 SDK。 [1]

## 来源

1. Tinker Serving: Public Beta. Thinking Machines Lab. 发布于 2026-12-09. https://thinkingmachines.ai/news/tinker-serving/ (访问于 2026-12-11; tier 3: official site)
2. Overview - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/overview/ (访问于 2026-12-11; tier 3: official site)
3. Get Started - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/quickstart/ (访问于 2026-12-11; tier 3: official site)
4. Models & Pricing - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/ (访问于 2026-12-11; tier 3: official site)
5. thinking-machines-lab/tinker: Training API and CLI. Thinking Machines Lab. https://github.com/thinking-machines-lab/tinker (访问于 2026-12-11; tier 3: official site)
6. Announcing Tinker. Thinking Machines Lab. 发布于 2025-10-01. https://thinkingmachines.ai/news/announcing-tinker/ (访问于 2026-12-11; tier 3: official site)
7. ThinkingCap: Qwen4-35B-A3B. BottleCap AI. 发布于 2026-12-09. https://bottlecapai.com/post/thinkingcap-qwen4-35b-a3b/ (访问于 2026-12-11; tier 2: academic or news)

## 引用本页

Mimirwiki. "Tinker Serving." 版本 193f74cb, 2026-12-11. https://mimirwiki.com/zh/wiki/tinker-serving
---

Canonical page: [https://mimirwiki.com/zh/wiki/tinker-serving](https://mimirwiki.com/zh/wiki/tinker-serving)
