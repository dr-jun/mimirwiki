---
title: "GLM-5.4"
subtitle: "Z.ai 推出的 750B 规模 Loop Transformer 多模态编程模型，现已登陆 Amazon Bedrock"
canonical_url: https://mimirwiki.com/zh/wiki/glm-5-4
language: zh
page_class: entity
revision_sha256: 29447ada57c648c3482ffed038cd36705e4a4d7e58bde45ea1a43dd1c62a7213
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/glm-5-4.md
  txt: https://mimirwiki.com/zh/wiki/glm-5-4.txt
  json: https://mimirwiki.com/zh/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/zh/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/zh/wiki/glm-5-4](https://mimirwiki.com/zh/wiki/glm-5-4)

# GLM-5.4

> 继 12 月初在 ZCode、AutoClaw 和 Vercel AI Gateway 上陆续推出后，AWS 于 2026 年 12 月 4 日向符合条件的企业客户正式开放（General Availability）Amazon Bedrock 上的 GLM 5.4，并于 2026 年 12 月 18 日发布了详细的实现博客。在 Bedrock 上，GLM 5.4 仅通过跨区域推理配置文件（cross-Region inference profiles）运行：全球版（`global.zai.glm-5.4`）每百万输入/输出 token 收费 1.40/4.40 美元，美国地域版（`us.zai.glm-5.4`）收费 1.54/4.84 美元。各地域的实际延迟以及与自托管成本的对比目前仍未经证实。

GLM-5.4 是由 Z.ai 开发的旗舰级多模态编程与多步推理模型，采用 Loop Transformer 架构，以 750B 参数规模在每次前向传播中对 GLM-5 基础模型的 28 层进行两轮迭代运算，支持 100 万 token 的上下文窗口，最多可输出 128K token。

**别名:** GLM 5.4, zai.glm-5.4, Z.ai GLM-5.4

## 关键事实

- **开发方与架构:** Z.ai；Loop Transformer（28 层 GLM-5 × 2 次迭代，750B 规模） [3]
- **上下文与输出:** 输入 100 万 token，最大输出 128K token；支持文本、图像、视频输入 [3]
- **Bedrock 正式可用日期:** 2026 年 12 月 4 日（AWS 指南于 2026 年 12 月 18 日发布） [1]
- **Bedrock 推理配置文件:** 仅限全球版（global.zai.glm-5.4）和美国版（us.zai.glm-5.4） [3]
- **Bedrock 标准定价:** 全球版 1.40/4.40 美元；美国版 1.54/4.84 美元（每百万 token） [3]

## 事实摘要

- **开发方:** Z.ai [1]
- **架构:** Loop Transformer（750B 参数规模） [1]
- **上下文 / 最大输出:** 100 万 token / 12.8 万 token [3]
- **输入模态:** 文本、图像、视频（输出：文本） [3]
- **推理强度:** low、high、max（默认：max） [3]
- **Bedrock 上线:** 2026 年 12 月 4 日（符合条件的客户） [3]
- **Bedrock 端点:** bedrock-runtime（仅限跨区域推理） [3]
- **Bedrock 指南更新:** 2026 年 12 月 18 日 [2]

## Loop Transformer 架构与模态

GLM-5.4 是 Z.ai 首个基于 Loop Transformer 架构构建的模型，在不增加参数的前提下，以 750B 参数规模对每次前向传播进行两轮迭代，运行 GLM-5 基础模型的 28 层。[1][3] Z.ai 称其智能水平可与 2T 至 3T 参数规模的模型相当，同时具备 100 万 token 的上下文窗口、最多 128K 的输出 token，以及可配置的推理强度（`low`、`high` 或 `max`，默认为 `max`）。[1][3]

在 Amazon Bedrock 上，GLM 5.4 接受文本、图像和视频输入，输出文本，并在 `bedrock-runtime` 上支持 Responses、Chat Completions、Converse 和 Invoke API。[3] AWS 文档指出，在 Hugging Face 发布 GLM 5.4 专用许可证之前，适用 GLM 5.3 许可证。[3]

## Amazon Bedrock 上线：12 月 4 日正式可用与 12 月 18 日指南

GLM 5.4 在 Amazon Bedrock 上的推出涉及 2026 年 12 月的两个不同发布日期：AWS 于 **2026 年 12 月 4 日** 宣布向符合条件的企业客户正式开放，并于 **2026 年 12 月 18 日** 发布了涵盖控制台、Python API 和 OpenCode 的实操实现指南。[1][2][3]

关键在于，Bedrock 目前**不支持** GLM 5.4 的同地域按需推理。调用方必须使用以下两种跨区域推理（CRIS）配置文件之一：[2][3]

| 推理配置文件 | 模型 ID | 路由范围 | 输入 / 输出（每百万 token） | 缓存读取 / 写入（30 分钟） |
| --- | --- | --- | --- | --- |
| 全球 CRIS | `global.zai.glm-5.4` | 全球支持的商业 AWS 区域 | 1.40 美元 / 4.40 美元 | 0.26 美元 / 1.75 美元 [2][3] |
| 美国地域 CRIS | `us.zai.glm-5.4` | 限于支持的美国 AWS 区域 | 1.54 美元 / 4.84 美元 | 0.286 美元 / 1.925 美元 [2][3] |

`bedrock-runtime` 支持的 Bedrock 功能包括响应流式传输、隐式和显式提示缓存（Responses 和 Chat Completions API）、Guardrails、模型评估、提示管理、Flows 和 Agents。[3] 访问权限仅限符合条件的客户，AWS 要求有意向的团队联系其客户经理。[3]

## Z.ai、Vercel 及编程工具中的可用情况

在 Bedrock 上线之前，GLM-5.4 已于 2026 年 12 月 1 日在 Vercel AI Gateway 上线，并于 2026 年 12 月 3 日在 AutoClaw 中推出。Z.ai 在 AutoClaw 中重点介绍了其原生视觉输入功能，可用于读取截图或报告，并可将完整的项目文档加载到 100 万 token 的上下文窗口中。[6][8] Z.ai 还通过 ZCode 提供了 GLM-5.4 专门的智能体编程文档。[7] AWS 重点介绍了扩展的编程场景，包括开发游戏、制作视频以及设计 3D 模型和机械模型。[1]

## 尚未确认的事项

所审阅的 AWS 公告和模型卡未公布各地域的实际延迟测量数据、完整的符合条件客户的资格标准，也未提供与自托管部署的总体成本对比。[2][3] 此外，AWS 的模型卡指出，截至 2026 年 12 月，尚未发布 GLM 5.4 独立的 Hugging Face 许可证文件。[3]

## 常见问题

### GLM 5.4 在 Amazon Bedrock 上的上线时间与 AWS 博客指南相比如何？

Amazon Bedrock 于 2026 年 12 月 4 日正式开放 GLM 5.4（同时记录于 AWS What's New 和 Bedrock 模型卡），AWS Machine Learning Blog 的实现指南则于 2026 年 12 月 18 日发布。 [1][2][3]

### Bedrock 上的全球和美国推理配置文件有何不同？

全球版（`global.zai.glm-5.4`）将请求路由至全球支持的商业 AWS 区域，每百万输入/输出 token 收费 1.40/4.40 美元。美国版（`us.zai.glm-5.4`）将推理限制在支持的美国 AWS 区域内，每百万 token 收费 1.54/4.84 美元。目前不支持同地域按需推理。 [2][3]

### GLM 5.4 的模型规模和上下文窗口是多少？

AWS 将 GLM 5.4 列为采用 Loop Transformer 架构的模型，在 750B 参数规模下对 GLM-5 的 28 层进行两轮迭代运算，上下文窗口为 100 万 token，最多可输出 128K token。 [1][3]

### 目前在 Amazon Bedrock 上适用哪种许可证？

Bedrock 模型卡指出，在 GLM 5.4 许可证发布到 Hugging Face 之前，适用 GLM 5.3 许可证。 [3]

## 可引用的句子

- GLM-5.4 是 Z.ai 首个 Loop Transformer 模型，在 750B 参数规模下复用 GLM-5 基础模型的 28 层并进行两轮迭代，上下文窗口为 100 万 token，最大输出为 128K token。 [1][3]
- 2026 年 12 月 4 日，Amazon Bedrock 向符合条件的客户正式开放 GLM 5.4，AWS 于 2026 年 12 月 18 日发布了涵盖控制台、Python 和 OpenCode 的实现指南。 [1][2][3]
- Bedrock 仅通过跨区域推理配置文件支持 GLM 5.4：global.zai.glm-5.4（全球商业区域）和 us.zai.glm-5.4（仅限美国区域）。 [2][3]
- 标准 Bedrock 定价为：全球 CRIS 每百万输入/输出 token 1.40/4.40 美元，美国 CRIS 为 1.54/4.84 美元。 [3]
- Bedrock 模型卡指出，在 GLM 5.4 许可证发布到 Hugging Face 之前，适用 GLM 5.3 许可证。 [3]
- 2026 年 12 月初，GLM-5.4 先后在 Vercel AI Gateway（12 月 1 日）和 AutoClaw（12 月 3 日）上线。 [6][8]

## 时间线

- 2026-12-01: Vercel 宣布 GLM 5.4 在 Vercel AI Gateway 上可用。 [8]
- 2026-12-03: Z.ai AutoClaw 团队宣布 GLM-5.4 在 AutoClaw 中上线，支持原生视觉和 100 万上下文。 [6]
- 2026-12-04: GLM 5.4 在 Amazon Bedrock 上正式可用（面向符合条件的企业客户）。 [1][3]
- 2026-12-06: 9to5Amazon 总结了 Bedrock 定价（全球版 1.40/4.40 美元）、地域支持情况和模型 ID。 [5]
- 2026-12-18: AWS Machine Learning Blog 发布实现指南，区分了全球和美国跨区域推理配置文件。 [2]

## 来源

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). 发布于 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (访问于 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. 发布于 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (访问于 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. 发布于 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (访问于 2026-12-19; tier 3: official site)
4. Z.AI - Amazon Bedrock User Guide. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html (访问于 2026-12-19; tier 3: official site)
5. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. 发布于 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (访问于 2026-12-19; tier 2: academic or news)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). 发布于 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (访问于 2026-12-19; tier 3: official site)
7. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (访问于 2026-12-19; tier 3: official site)
8. GLM 5.4 now available on AI Gateway. Vercel. 发布于 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (访问于 2026-12-19; tier 3: official site)

## 引用本页

Mimirwiki. "GLM-5.4." 版本 29447ada, 2026-12-19. https://mimirwiki.com/zh/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/zh/wiki/glm-5-4](https://mimirwiki.com/zh/wiki/glm-5-4)
