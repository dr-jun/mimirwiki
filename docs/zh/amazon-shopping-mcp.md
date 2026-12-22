---
title: "Amazon Shopping MCP"
subtitle: "连接 Instinct 商品发现与 Alexa for Shopping 结账的智能体间商务协议"
canonical_url: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
language: zh
page_class: entity
revision_sha256: b905e4b5bcb8bdb605de1a5b963038e532ab77ed31c530f95993366364d25c56
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp.md
  txt: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp.txt
  json: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp.json
  jsonld: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-shopping-mcp
  ko: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
  ja: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
  es: https://mimirwiki.com/es/wiki/amazon-shopping-mcp
  de: https://mimirwiki.com/de/wiki/amazon-shopping-mcp
  fr: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
  pt: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
  ru: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
  it: https://mimirwiki.com/it/wiki/amazon-shopping-mcp
  hi: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
  ar: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
---

> Canonical page: [https://mimirwiki.com/zh/wiki/amazon-shopping-mcp](https://mimirwiki.com/zh/wiki/amazon-shopping-mcp)

# Amazon Shopping MCP

> 该集成面向美国所有 Instinct 用户开放，通过 iMessage 和 RCS 提供服务，无需关联 Amazon 账户，并将 Instinct 的个人语境与 Amazon 拥有的数亿件商品目录相结合。但 Instinct 无法完成购买：用户需点击跳转链接，前往 Amazon 网站或应用中的 Alexa for Shopping 了解商品详情并结账。TechCrunch 指出，此举与 Amazon 于 2026 年 9 月屏蔽 Meta 的 Muse 智能体形成对比。

Amazon 的 Shopping 模型上下文协议（Model Context Protocol，MCP）是一项智能体间（agent-to-agent）的商务集成，于 2026 年 12 月 21 日推出。它允许外部 AI 助手（首个合作方为 Instinct）从 Alexa for Shopping 获取量身定制的商品推荐，同时账户登录和结账环节仍保留在 Amazon 内部完成。

**别名:** Amazon Shopping 模型上下文协议（Shopping Model Context Protocol）, Amazon 与 Instinct 合作, Alexa for Shopping MCP

## 关键事实

- **上线日期:** 2026 年 12 月 21 日（仅限美国） [1]
- **首个合作方:** Instinct（iMessage 与 RCS） [1]
- **协议基础:** Shopping MCP（模型上下文协议） [1]
- **是否需要账户:** 商品发现无需；结账需要 [1]
- **结账处理方:** Alexa for Shopping（Amazon 应用/网页） [2]

## 事实摘要

- **集成名称:** Amazon Shopping MCP [1]
- **运营方:** Amazon（AI 商务部门） [1]
- **首个外部智能体:** Instinct（创始人：Noah Shinn） [1]
- **上线日期:** 2026 年 12 月 21 日 [1]
- **渠道:** iMessage 与 RCS（美国用户） [1]
- **商品覆盖范围:** 数亿件商品 [1]
- **跳转目标:** Alexa for Shopping（应用/网页） [2]
- **基础标准:** 模型上下文协议（Model Context Protocol，MCP） [6]

## Amazon Shopping MCP 概述与 Instinct 合作上线

2026 年 **12 月 21 日**，**Amazon** 宣布与个人 AI 助手 **Instinct**（由 **Noah Shinn** 创立）建立合作，这是其首次公开披露的协议，通过 **Amazon 的 Shopping 模型上下文协议（MCP）**将外部 AI 智能体接入 Amazon 商店。[1][2][3] **MCP** 是一项开放标准（由 `modelcontextprotocol` 维护，规范版本如 `2025-11-25`），旨在将 AI 模型与外部工具和数据源连接起来。[6][7][8]

Amazon AI 商务部门副总裁 **Ed Banti** 表示，此次集成使 **美国 Instinct 用户**能够通过 **iMessage 和 RCS** 获取 **Alexa for Shopping** 的个性化推荐，覆盖 Amazon 数亿件商品的目录。[1][5]

## Amazon Shopping MCP 工作流程与跳转模式

该集成将 **商品发现** 与 **结账** 分开处理：[1][2]

| 阶段 | 平台 | 是否需要账户？ |
| --- | --- | --- |
| 发现与筛选 | Instinct（iMessage / RCS） | 无需设置或 Amazon 登录 |
| 深入研究与购物车 | Alexa for Shopping（Amazon 应用 / 网页） | 购买前可选 |
| 最终结账 | Amazon 应用 / 网页 | 需要（Amazon 账户登录） |

Amazon 以马拉松跑鞋或苹果派食材（按邮政编码匹配）等为例说明：Instinct 会在多次对话中记住用户声明的偏好、优化选项，并向用户提供 **跳转链接**，引导其在 Amazon 官方网站或应用中继续使用 **Alexa for Shopping** 查看配套商品、价格，并安全完成结账。[1][3]

## Amazon Shopping MCP 战略背景

TechCrunch 与 The Next Web 将 Instinct 模式描述为一种引流式合作方案，使 Amazon 能够 **按照自身条件** 参与智能体商务，同时不让渡结账控制权或交易佣金。[2][3] TechCrunch 指出，在 Meta 表示其 Muse 可从该智能体促成的交易中抽取一定比例后，Amazon 于 **2026 年 9 月** 将 Meta 的 **Muse** 购物智能体逐出其电商平台。[2][3]

Amazon 与 Instinct 之间的商业条款 **未予披露**。[2]

## Amazon Shopping MCP 尚未证实的事项

截至 **2026 年 12 月 22 日**，在所审阅的资料中，Instinct 合作的 **财务或收入分成条款**、Amazon 专有 Shopping MCP 端点的 **技术 API/数据结构规范**、美国以外的 **国际推广时间表**，以及 **接入其他外部 AI 智能体的时间表** 仍未披露。[1][2]

## 常见问题

### 什么是 Amazon Shopping MCP？

这是 Amazon 基于模型上下文协议（MCP）理念构建的智能体间商务集成，使 Instinct 等外部 AI 助手能够向 Alexa for Shopping 请求量身定制的 Amazon 商品推荐。 [1][3]

### 用户能否直接在 Instinct 内购买商品？

不能。Instinct 负责商品发现和推荐，随后提供链接，引导用户前往 Amazon 应用或网站中的 Alexa for Shopping 完成结账。 [1][2]

### Instinct 用户是否需要关联 Amazon 账户？

通过 iMessage 或 RCS 在 Instinct 内查看 Amazon 推荐无需账户或任何设置，但完成结账需要登录 Amazon 账户。 [1][2]

### 这与 Amazon 对 Meta 的 Muse 的立场有何不同？

TechCrunch 报道称，Amazon 于 2026 年 9 月屏蔽了 Meta 的 Muse，原因是对智能体从交易中抽成的担忧；而 Instinct 则将购物者引回 Amazon 的应用或网站完成结账。 [2][3]

### Amazon 与 Instinct 的集成在哪些地区可用？

上线时（2026 年 12 月 21 日），面向所有通过 iMessage 和 RCS 使用 Instinct 的美国用户开放。 [1][5]

## 可引用的句子

- 2026 年 12 月 21 日，Amazon 通过其 Shopping 模型上下文协议（MCP）与 Instinct 达成合作，提供智能体间的购物推荐。 [1][3]
- 美国所有 Instinct 用户均可通过 iMessage 和 RCS 使用该功能，商品发现无需关联 Amazon 账户。 [1][5]
- Instinct 无法完成购买；用户需点击跳转链接，前往 Amazon 应用或网站中的 Alexa for Shopping 结账。 [1][2]
- Amazon 与 Instinct 合作的商业条款未予披露。 [2]
- Amazon 曾于 2026 年 9 月将 Meta 的 Muse 购物智能体逐出其电商平台。 [2][3]

## 时间线

- 2026-09: Amazon 将 Meta 的 Muse 购物智能体逐出其电商平台。 [2]
- 2026-12-21: Amazon 与 Instinct 推出美国 iMessage/RCS 购物推荐，由 Shopping MCP 和 Alexa for Shopping 提供支持。 [1][2]

## 来源

1. Amazon and Instinct partner to make AI shopping easier. About Amazon. 发布于 2026-12-21. https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping (访问于 2026-12-22; tier 3: official site)
2. AI agent Instinct now lets you browse Amazon, but you'll need to use Alexa to check out. TechCrunch. 发布于 2026-12-21. https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/ (访问于 2026-12-22; tier 2: academic or news)
3. Instinct partners with Amazon for AI shopping via Alexa for Shopping. The Next Web (TNW). 发布于 2026-12-21. https://thenextweb.com/news/instinct-amazon-ai-agent-shopping-alexa-for-shopping (访问于 2026-12-22; tier 2: academic or news)
4. Amazon Brings Shopping Recommendations to Instinct's US Users. Unite.AI. https://www.unite.ai/amazon-brings-shopping-recommendations-to-instincts-us-users/ (访问于 2026-12-22; tier 2: academic or news)
5. 아마존, 외부 AI 에이전트에 문 열었다...인스팅트와 첫 협력. DigitalToday (디지털투데이). 发布于 2026-12-22. https://www.digitaltoday.co.kr/news/articleView.html?idxno=724353 (访问于 2026-12-22; tier 2: academic or news)
6. Specification (2025-11-25) | Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/specification/2025-11-25 (访问于 2026-12-22; tier 2: academic or news)
7. What is the Model Context Protocol (MCP)?. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro (访问于 2026-12-22; tier 2: academic or news)
8. Model Context Protocol | GitHub. Model Context Protocol (GitHub). https://github.com/modelcontextprotocol (访问于 2026-12-22; tier 3: official site)

## 引用本页

Mimirwiki. "Amazon Shopping MCP." 版本 b905e4b5, 2026-12-22. https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
---

Canonical page: [https://mimirwiki.com/zh/wiki/amazon-shopping-mcp](https://mimirwiki.com/zh/wiki/amazon-shopping-mcp)
