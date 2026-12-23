---
title: "OpenRouter 已验证 ZDR"
subtitle: "OpenRouter 于 2026 年 12 月宣布的更高保障零数据留存（ZDR）层级、金丝雀探测以及 :tee 加密推理"
canonical_url: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr
language: zh
page_class: entity
revision_sha256: 244813dad4dd312e26831cf6e0c784a830ff7d90596f8b62ddfee810e8dea1d7
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr.md
  txt: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr.txt
  json: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr.json
  jsonld: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr.jsonld
translations:
  en: https://mimirwiki.com/wiki/openrouter-verified-zdr
  ko: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr
  ja: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr
  es: https://mimirwiki.com/es/wiki/openrouter-verified-zdr
  de: https://mimirwiki.com/de/wiki/openrouter-verified-zdr
  fr: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr
  pt: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr
  ru: https://mimirwiki.com/ru/wiki/openrouter-verified-zdr
  it: https://mimirwiki.com/it/wiki/openrouter-verified-zdr
  hi: https://mimirwiki.com/hi/wiki/openrouter-verified-zdr
  ar: https://mimirwiki.com/ar/wiki/openrouter-verified-zdr
---

> Canonical page: [https://mimirwiki.com/zh/wiki/openrouter-verified-zdr](https://mimirwiki.com/zh/wiki/openrouter-verified-zdr)

# OpenRouter 已验证 ZDR

> 继 2026 年 11 月服务商数据处理事件之后，OpenRouter 推出了四层服务商数据政策模型（据公司公告，2026 年 12 月 24 日起生效），并于首日在 127 个模型上推出“已验证 ZDR”（所有套餐免费，需主动开启）。同时，它在 1,436 个端点上启用了金丝雀探测，发布了服务商安全元数据，并在 16 个模型上推出了 :tee 飞地端点。所有验证标准与数据均由 OpenRouter 自行公布。

OpenRouter 已验证 ZDR（OpenRouter Verified ZDR）是 AI 模型路由器 OpenRouter 于 2026 年 12 月 21 日宣布的一种可选路由层级。它将 API 请求限制在零数据留存（ZDR）推理服务商范围内，且这些服务商需满足超出单纯合同承诺的要求：要么每季度接受一次依据 OpenRouter 的 ZDR 定义进行的独立审计，要么通过 Stripe 的供应商安全评估；同时配合自动化金丝雀探针与指纹识别。

**别名:** 已验证 ZDR, OpenRouter ZDR, OpenRouter :tee

## 关键事实

- **公布日期:** 2026 年 12 月 21 日（四个层级于 2026 年 12 月 24 日生效） (截至 2026-12-21) [1]
- **首日覆盖范围:** 已验证 ZDR 下的 127 个模型（公司数据；所有套餐均可免费开启） (截至 2026-12-21) [1]
- **认证途径:** 每季度独立审计（Modal 为首个）或 Stripe 供应商安全评估 [1]
- **金丝雀探测范围:** 88 家服务商的 1,436 个端点（公开 ZDR 数量：两篇文章分别为 1,165 和 1,162） (截至 2026-12-21) [3]
- **:tee 加密端点:** 4 家服务商（NEAR AI、Chutes、Cohere、Tinfoil）的 16 个模型；无回退 (截至 2026-12-21) [4]

## 事实摘要

- **运营方:** OpenRouter, Inc. [1]
- **公布时间:** 2026 年 12 月 21 日 [1]
- **服务商层级推出:** 2026 年 12 月 24 日生效（4 个层级） [2]
- **默认行为:** 需主动开启的开关（现有 ZDR 用户保留在标准 ZDR） [1]
- **价格:** 所有套餐免费（OpenRouter 声明） [2]
- **首个独立审计的服务商:** Modal (截至 2026-12-21) [1]
- **安全评估替代方案:** Stripe 供应商安全评估（例如 Google Vertex、Amazon Bedrock、OpenAI） [1]
- **列出的服务商总数:** 105 家推理服务商（58 家标注为零留存） (截至 2026-12-21) [5]
- **加密推理（:tee）:** OpenRouter 到飞地的加密（并非客户端到飞地的端到端加密） [4]

## 背景与 2026 年 12 月的推出

OpenRouter 于 **2026 年 12 月 21 日** 与金丝雀探测、服务商安全透明度披露以及 `:tee` 加密推理端点一同宣布了 **已验证 ZDR**，相关信息见其官方博客文章。[1][2][3][4][5] 据 explainx.ai 的独立摘要，这些变化发生在 OpenRouter 于 2026 年 11 月 22 日发布的一则事件通告之后。该通告称，安全研究人员发现某些第三方推理服务商破坏了数据或未能遵守其声明的数据政策。OpenRouter 表示，调查结果并未显示 OpenRouter 本身遭到入侵，并称已让三家服务商下架，同时将 125 个端点移出 ZDR 资格范围。[7]

OpenRouter 表示，大部分验证细节、审计设计和推出数据均反映其自身项目，而非外部行业标准；并指出 **已验证 ZDR** 作为一项可选的隐私设置，在所有套餐中均免费。[1][2] 现有 ZDR 用户不会被自动限制在已验证 ZDR 中。除非他们开启“仅已验证 ZDR”，否则仍保留在标准 ZDR（路由覆盖标准端点与已验证端点）。[1]

## 服务商层级与已验证 ZDR 认证

根据 OpenRouter 的公告和 explainx.ai 的摘要，OpenRouter 将推理服务商划分为 **四个层级**，自 **2026 年 12 月 24 日** 起生效：[2][7]

| 层级 | 描述（据 OpenRouter / explainx.ai） |
| --- | --- |
| Provisional（临时） | explainx.ai 所报道的默认或初始分类层级[7] |
| Safety Retention（安全留存） | 仅用于滥用监测，从不用于模型训练（explainx.ai 摘要）[7] |
| Standard ZDR（标准 ZDR） | 合同约定的零留存承诺，加上自动化金丝雀探测和指纹识别[1][7] |
| Verified ZDR（已验证 ZDR） | 标准 ZDR 的要求，加上每季度独立审计或 Stripe 供应商安全评估之一[1][2] |

OpenRouter 描述了 **已验证 ZDR** 的两种认证途径（涵盖 **首日 127 个模型**）：[1] - **每季度独立审计**：OpenRouter 称，经批准的第三方审计机构会审查服务商的承诺、架构图、留存政策、已记录的例外情况，以及从边缘网关到推理引擎的端到端数据流映射。服务商直接向审计机构付费（OpenRouter 不收取费用），未经编辑的完整报告直接送交 OpenRouter，且审计机构必须提供 24 个月的利益冲突披露。OpenRouter 将 **Modal** 列为首个经独立审计的服务商。[1][2] - **Stripe 供应商安全评估**：OpenRouter 举例称，大型云平台和一方实验室（如 Google Vertex、Amazon Bedrock 和 [OpenAI](https://mimirwiki.com/zh/wiki/openai)）通常不会向外部审计开放其专有服务代码，它们可通过 Stripe 的供应商安全评估获得认证。[1]

## 金丝雀探测与安全透明度披露

OpenRouter 表示，它会对单个端点定期运行 **金丝雀探测**，将新生成的一次性陷阱（例如零权限凭据，或唯一链接及主机名）嵌入普通流量中。[2][3] 如果陷阱在响应结束后被触发，它会留下可追溯至该端点的痕迹，从而标记 ZDR 违规，或非 ZDR 端点上的泄露或滥用。[2][3] OpenRouter 于 2026 年 12 月 21 日发布的两篇文章显示，公开 ZDR 数量存在细微的三个端点差异：[2][3] - `provider-canary-testing`：“1,436 个端点，分布在 88 家服务商中，包括公开 ZDR 列表中的全部 **1,165** 个。”[3] - `securing-the-inference-supply-chain`：“1,436 个端点，分布在 88 家服务商中，包括公开 ZDR 列表中的全部 **1,162** 个。”[2]

OpenRouter 还发布了 **服务商安全透明度** 视图，涵盖 **105** 家推理服务商。该视图有意在披露尚未完整时即行上线：[5] - **105 家中有 64 家** 至少列出一个安全字段。 - **53 家** 列出 SOC 2 或 ISO 27001 审计。 - **45 家** 列出子处理者区域，**36 家** 列出数据中心区域。 - **25 家** 列出最近一次渗透测试日期。 - 在 **58 家** 被标注为零留存的服务商中，**40 家** 显示至少一个字段，**35 家** 列出 SOC 2 或 ISO 27001。[5]

## 硬件飞地 :tee 端点与范围限制

OpenRouter 推出了 **`:tee`** 模型标识符，将请求路由到经认证的 **可信执行环境（TEE）**，覆盖 **4 家服务商的 16 个模型**：**NEAR AI**、**Chutes**、**Cohere** 和 **Tinfoil**（包括 [DeepSeek](https://mimirwiki.com/zh/wiki/deepseek) V4.1 Flash、GLM 5.1/5.3、Kimi K3/K3.1 Pro、Qwen 和 Gemma 4 的变体）。[4]

OpenRouter 记录的关键技术边界如下：[4] - **并非客户端到飞地的端到端加密**：OpenRouter 明确表示，它在将请求封装给经认证的飞地之前，仍会以明文形式看到这些请求。加密仅覆盖从 OpenRouter 到服务商飞地之间的链路，不涵盖用户设备。[4] - **无回退**：使用 `:tee` 的请求绝不会回退到非 TEE 端点。如果没有可用的经认证飞地，调用将报错失败，而不会改为路由到其他地方。[4] - **不存储内容**：OpenRouter 表示，对于 `:tee` 请求，它不存储提示词或补全内容。[4]

## 例外情况、工具与未经证实的事项

OpenRouter 的 ZDR 文档列出了两项重要的范围排除：[6] - **插件与服务器端工具**：ZDR 强制执行的是推理路由，而非插件或服务器端工具。当通过账户设置或防护措施强制执行 ZDR 时，网页搜索和网页抓取服务器端工具以及网页搜索插件会拒绝 Firecrawl 后端。[6] - **CSAM 筛查通知**：OpenRouter ZDR 文档中一条日期为 2026 年 10 月 27 日的计划更新横幅称，OpenRouter 将在传输过程中对所有推理请求（包括 ZDR 流量）进行儿童性虐待材料（CSAM）筛查。被标记的内容可能会因人工审核、举报以及法律要求的保存而被留存，但该说明同时声明，这并不允许一般性留存或模型训练。[6] - **按模型组执行**：文档列出了五个独立范围：[Anthropic](https://mimirwiki.com/zh/wiki/anthropic)、[OpenAI](https://mimirwiki.com/zh/wiki/openai)、Google、SpaceXSI 以及所有其他模型。[6]

截至 2026 年 12 月 21 日，所有审计标准、金丝雀覆盖数据和服务商合规声明均来自 OpenRouter 自身的披露。在所审阅的来源中，没有可用的第三方独立审计报告或公开评估来验证 OpenRouter 自身的控制措施。[1][7] 此外，explainx.ai 引用 2026 年 12 月 17 日为 OpenRouter 测试与审计文章的发布日期，而 OpenRouter 自己的页面显示为 2026 年 12 月 21 日。[2][7]

## 常见问题

### 什么是 OpenRouter 已验证 ZDR？

OpenRouter 已验证 ZDR 是于 2026 年 12 月 21 日宣布的一种可选路由层级。它将 API 请求限制在通过以下任一验证的零数据留存服务商范围内：每季度一次依据 OpenRouter ZDR 定义的独立审计，或 Stripe 供应商安全评估；此外还需进行金丝雀探测。 [1][2]

### 已验证 ZDR 是默认启用还是收费？

OpenRouter 表示，已验证 ZDR 在所有套餐中均免费，但需主动开启。现有 ZDR 用户将保持在标准 ZDR（同时路由到标准端点和已验证端点），直到他们启用“仅已验证 ZDR”。 [1][2]

### `:tee` 是否提供从用户设备开始的端到端加密？

否。OpenRouter 表示，它在将请求封装给服务商的经认证飞地之前，仍会以明文形式看到该请求。加密仅适用于从 OpenRouter 到飞地的链路，且 `:tee` 请求不会回退到非 TEE 服务商。 [4]

### ZDR 是否适用于插件，CSAM 筛查又如何处理？

OpenRouter 文档表示，ZDR 适用于推理路由，而非插件或服务器端工具（例如，在 ZDR 强制执行下，Firecrawl 会被拒绝）。一份日期为 2026 年 10 月 27 日的计划更新通知还称，所有请求（包括 ZDR 流量）都将在传输过程中接受 CSAM 筛查，被标记的内容在法律要求的情况下予以留存。 [6]

### OpenRouter 的验证声明是否经过第三方独立审计？

截至 2026 年 12 月 23 日，所审阅的来源依赖于 OpenRouter 自己的公告和文档。这些来源中未包含任何已发布的、用于验证 OpenRouter 内部平台控制或金丝雀测试有效性的独立审计报告。 [1][7]

## 可引用的句子

- OpenRouter 于 2026 年 12 月 21 日宣布了已验证 ZDR、金丝雀探测、服务商安全透明度以及 :tee 加密推理，其中首日覆盖 127 个已验证 ZDR 模型。 [1][3][4][5]
- 已验证 ZDR 要求通过以下任一认证：每季度独立审计（Modal 列为首个），或 Stripe 供应商安全评估（例如 Google Vertex、Amazon Bedrock、OpenAI）。 [1]
- OpenRouter 报告称，其金丝雀探测覆盖 88 家服务商的 1,436 个端点。两篇同日发布的文章分别列出 1,165 个和 1,162 个公开 ZDR 端点。 [2][3]
- :tee 端点在 NEAR AI、Chutes、Cohere 和 Tinfoil 上推出，覆盖 16 个模型。它加密的是从 OpenRouter 到飞地的流量（而非从客户端设备开始的流量），且不设回退。 [4]
- 在 OpenRouter 透明度披露所跟踪的 105 家推理服务商中，64 家至少列出一个安全字段，53 家列出 SOC 2 或 ISO 27001。在 58 家标注 ZDR 的服务商中，40 家显示至少一个字段，35 家列出 SOC 2 或 ISO 27001。 [5]
- OpenRouter 的 ZDR 文档称，ZDR 适用于推理路由，而非插件或工具。文档还包含一份 2026 年 10 月 27 日的计划更新通知，说明将在传输过程中对包括 ZDR 流量在内的所有请求进行 CSAM 筛查。 [6]

## 时间线

- 2026-10-27: OpenRouter ZDR 文档中关于在传输过程中对包括 ZDR 流量在内的所有推理请求进行 CSAM 筛查的计划更新通知日期。 [6]
- 2026-11-22: OpenRouter 发布了一则关于第三方推理服务商数据处理事件的通告，称已让三家服务商下架，并将 125 个端点移出 ZDR 资格范围（据 explainx.ai）。 [7]
- 2026-12-21: OpenRouter 发布公告，推出已验证 ZDR、金丝雀探测、服务商安全透明度以及 :tee 加密推理。 [1][2][3][4][5]
- 2026-12-24: OpenRouter 四层服务商数据政策模型的计划生效日期。 [2][7]

## 来源

1. Introducing Verified ZDR on OpenRouter. OpenRouter. 发布于 2026-12-21. https://openrouter.ai/blog/announcements/verified-zdr/ (访问于 2026-12-23; tier 3: official site)
2. How OpenRouter Tests and Audits Inference Providers. OpenRouter. 发布于 2026-12-21. https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/ (访问于 2026-12-23; tier 3: official site)
3. Provider Canary Testing on OpenRouter. OpenRouter. 发布于 2026-12-21. https://openrouter.ai/blog/announcements/provider-canary-testing/ (访问于 2026-12-23; tier 3: official site)
4. Encrypted Inference on OpenRouter with :tee. OpenRouter. 发布于 2026-12-21. https://openrouter.ai/blog/announcements/tee-encrypted-inference/ (访问于 2026-12-23; tier 3: official site)
5. Provider Security Transparency on OpenRouter. OpenRouter. 发布于 2026-12-21. https://openrouter.ai/blog/announcements/provider-security-transparency/ (访问于 2026-12-23; tier 3: official site)
6. Zero Data Retention - OpenRouter Documentation. OpenRouter. https://openrouter.ai/docs/guides/features/zdr (访问于 2026-12-23; tier 3: official site)
7. OpenRouter Verified ZDR and :tee Inference Explained. explainx.ai. 发布于 2026-12-21. https://explainx.ai/blog/openrouter-verified-zdr-tee-endpoints-canary-probes-provider-tiers-december-2026 (访问于 2026-12-23; tier 2: academic or news)

## 引用本页

Mimirwiki. "OpenRouter 已验证 ZDR." 版本 244813da, 2026-12-23. https://mimirwiki.com/zh/wiki/openrouter-verified-zdr
---

Canonical page: [https://mimirwiki.com/zh/wiki/openrouter-verified-zdr](https://mimirwiki.com/zh/wiki/openrouter-verified-zdr)
