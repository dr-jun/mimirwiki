---
title: "Perplexity Guardian 1 Decider"
subtitle: "网络安全决策模型，用于对日志和 AI 智能体会话进行政策违规评分"
canonical_url: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
language: zh
page_class: entity
revision_sha256: c42ace74b7558910fd6e2a6abe428cad2e72f2ef176e15cb436a2112d3872f74
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider.md
  txt: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider.txt
  json: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider.json
  jsonld: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-guardian-1-decider
  ko: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
  ja: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
  es: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
  de: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
  fr: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
  pt: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
  ru: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
  it: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
  hi: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
  ar: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
---

> Canonical page: [https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider)

# Perplexity Guardian 1 Decider

> Guardian 1 Decider 于 2026 年 12 月中旬发布（API 更新日志标注为 12 月 15 日，公开报道标注为 12 月 16 日）。它可筛查日志、智能体会话、终端活动、钓鱼消息和提示注入风险，上下文窗口为 262,144 个 token。每百万输入 token 收费 0.02 美元，输出免费，可通过 POST /v1/decisions 或异步 Batch API 调用。厂商自报的评测显示，在 5,463 个案例的内部数据集上 AUPRC 为 0.9229，在 48 个外部基准上的平均 AUPRC 为 0.8136；报道中未点名任何外部发布前测试方。

Perplexity Guardian 1 Decider（模型 ID：guardian-1-decider）是一款网络安全决策模型，通过 Perplexity 的 Decisions API 提供服务。它不生成文本，而是依据以平实英语表述的政策问题，评估日志、AI 智能体会话或不可信内容，并返回经过校准的概率。

**别名:** guardian-1-decider, guardian-decider-latest, Perplexity Guardian

## 关键事实

- **模型 ID 与别名:** guardian-1-decider / guardian-decider-latest [1]
- **API 发布日期:** 2026 年 12 月 15 日（更新日志）；12 月 16 日（媒体报道） (截至 2026-12-16) [2]
- **定价:** 每百万输入 token 0.02 美元（输出免费） [1]
- **上下文窗口:** 262,144 个 token（256K） [1]
- **基于 SecDetect 的评测:** AUPRC 0.9229（5,463 个案例，厂商自报） [8]

## 事实摘要

- **名称:** Guardian 1 Decider [1]
- **开发者:** Perplexity AI [1]
- **模型 ID:** guardian-1-decider [1]
- **滚动别名:** guardian-decider-latest [1]
- **端点:** POST /v1/decisions（实时调用与 Batch API） [1]
- **上下文窗口:** 262,144 个 token（状态 + 1 个问题） [1]
- **问题类型:** noul、choice（不超过 255 个选项）、score（不超过 10 个等级）；不支持 locate [1]
- **价格:** 每百万输入 token 0.02 美元；输出免费 [1]

## Perplexity Guardian 1 Decider 概述与发布

Perplexity Guardian 1 Decider 是 Perplexity Guardian 网络安全系列中的首款模型，运行于 Perplexity 的 Decisions API（`POST /v1/decisions`）之上。[1][8] Perplexity 的 API 更新日志显示，`guardian-1-decider` 自 2026 年 12 月 15 日起支持；VentureBeat 和 TMC Insight 则报道称，Perplexity 于 2026 年 12 月 16 日公开宣布了该模型。[2][7][8] 与生成式聊天模型不同，决策模型返回的是类型化的数值分数而非散文，使软件流水线能够将概率与固定阈值进行比较。[1][3]

其主要记录的用途涵盖五类安全筛查任务：检查网页或工具输出中的提示注入；依据政策声明审计 AI 智能体会话；审计云和身份日志；分析终端进程树和 shell 命令；检查入站钓鱼邮件。[1] 对于采用阈值门控的团队，Perplexity 建议固定使用 `guardian-1-decider`，而非滚动别名 `guardian-decider-latest`，因为不同版本之间的概率分布可能发生变化。[1] VentureBeat 指出，在其审阅的 2026 年底六款 AI 安全产品中，Guardian 是唯一通过自助 API 提供的产品。[7]

## Perplexity Guardian 1 Decider API、定价与部署

Guardian 1 Decider 接受字符串、JSON 对象或数组作为 `state`，也支持图像。状态与一个问题合计的上下文窗口上限为 **262,144 个 token（256K）**，超出该上限的请求将返回 HTTP 400。[1] 支持的问题格式包括 `noul`（0 到 1 之间的是/否概率）、`choice`（最多 255 个选项）和 `score`（最多 10 个有序等级）。[1][3] 它不支持 `locate` 片段抽取类问题，若请求此类问题，将返回 HTTP 400 错误及 `"Locate is not enabled for this model"` 提示。[1][2] 实时调用接受 `mode: "web_grounding"`，标准 Decision API 快速入门的用法同样适用。[1][4]

托管定价为**每百万输入 token 0.02 美元**，输出 token 免费，无单次请求费用，与 `pplx-decider-v1.3` 一致。[1][8] 对于日志回填或每夜会话审计等异步任务，Batch API 接受 JSONL 文件，每个文件最多包含 50,000 个 `/v1/decisions` 请求（每行不超过 768,000 字节，不含内联图像），目标完成时间为 24 小时。批处理模式不支持 `mode` 参数，文档记载的速率限制为每秒 10 个请求。[1][2][5] 相比之下，Perplexity 的本地菜单栏工具 **Decider for Mac** 运行的是通用 4B 模型 `pplx-decider-flash-v1.2`，地址为 `http://127.0.0.1:8080/v1/decisions`，而非 Guardian 1 Decider；托管 API 上的 `pplx-decider-flash-v1.2` 计划于 2026 年 12 月 28 日下线。[2][6]

## Perplexity Guardian 1 Decider 基准测试与筛查经济性

在 Perplexity 自报的评测中，数据集包含 5,463 个案例，其中 2,342 个为政策违规。Guardian 1 Decider 取得 **0.9229 AUPRC**（precision-recall 曲线下面积），高于 `pplx-decider-v1.3`（0.8736）和 Jev 1.14（0.8164）。[8] Perplexity 的博客文章将整个 5,463 个案例的数据集称为 SecDetect，但一位公司发言人告诉 VentureBeat，该数据集由 4,463 个内部 SecDetect 案例与 1,000 个 BrowseSafe++ 案例组合而成。[7] 将误报率限制在 1% 时，Guardian 检出 806 个违规（占 2,342 个的 34.4%）；误报率为 5% 时，检出 1,759 个（75.1%）。[7][8] 在 Perplexity 运行的 48 个外部安全基准上，结果差距明显缩小：Guardian 的平均 AUPRC 为 **0.8136**，而 Claude Haiku 5.5 为 0.8120，Decider v1.3 为 0.8063。[7][8]

Perplexity 还基于 2026 年 11 月 10 日至 12 月 3 日期间运行的近 46 万次离线请求、约 110 亿个输入 token，发布了内部 30 天筛查成本预测：Decider Flash v1.3 为 **136 美元**，Guardian 1 Decider 与 Decider v1.3 为 **272 美元**，Jev 1.14 为 **572 美元**，Claude Haiku 5.5 为 **1,362 美元**，Claude Sonnet 5.5 为 **27,235 美元**（不含人工复核和后续调查成本）。[8] Perplexity 表示，筛查超过 25 万个智能体会话的成本约为 217 美元。其内部分诊标记了 14,513 次调用，促成 225 条检测规则更新合并，并使噪声最大的一条规则的告警量下降了 90%。[8]

## Perplexity Guardian 1 Decider 的局限性与未经证实的事项

独立评论者指出，测试与部署治理方面的透明度存在不足。VentureBeat 报道称，尽管 Perplexity 发言人表示外部顾问、合作伙伴和协作者在发布前测试过 Guardian，但 Perplexity 并未点名任何外部发布前测试方，其内部 SecDetect 基准也没有公布发布日期。[7] TMC Insight 还提醒，较低的推理价格并未计入分析人员的分诊成本，并建议安全负责人在将生产日志发送至托管 API 之前，审查令牌、密码和个人数据等敏感日志的处理方式。[8]

截至 2026 年 12 月 21 日，本文所审阅的文档和新闻来源中均未披露底层基础模型的架构、参数量和训练数据构成，也没有独立第三方复现 Perplexity 的基准分数。[1][7][8]

## 常见问题

### 什么是 Perplexity Guardian 1 Decider？

它是通过 Perplexity Decisions API（POST /v1/decisions）提供的网络安全决策模型，可依据以平实英语表述的是/否、选择或评分问题，评估日志、AI 智能体会话或不可信内容，返回概率而非生成文本。 [1][3]

### Guardian 1 Decider 的费用是多少，上下文上限是多少？

每百万输入 token 收费 0.02 美元，输出免费，无单次请求费用。上下文窗口为 262,144 个 token（256K），包括状态输入与一个问题。 [1]

### Guardian 1 Decider 是否支持 locate 问题，或能否在 Decider for Mac 中运行？

两者均不支持。Guardian 1 Decider 对 locate 片段抽取问题返回 HTTP 400。Decider for Mac 则在本地运行另一款 4B 模型 pplx-decider-flash-v1.2，而非 Guardian 1 Decider。 [1][6]

### Guardian 1 Decider 的基准表现如何？

在 Perplexity 自行运行的评测中，它在 5,463 个案例的数据集上取得 0.9229 AUPRC（据 VentureBeat 引述的发言人说明，该数据集包含 4,463 个 SecDetect 案例和 1,000 个 BrowseSafe++ 案例），在 48 个外部基准上的平均 AUPRC 为 0.8136，与 Claude Haiku 5.5 的 0.8120 非常接近。 [7][8]

### Guardian 1 Decider 的评测是否经过独立验证？

截至 2026 年 12 月 18 日，VentureBeat 未报道任何具名的外部发布前测试方或第三方复现。SecDetect 也没有公布的公开发布日期。 [7]

## 可引用的句子

- Perplexity 的 API 更新日志显示，自 2026 年 12 月 15 日起支持 guardian-1-decider；VentureBeat 和 TMC Insight 报道称，Perplexity 于 2026 年 12 月 16 日公开宣布了该模型。 [2][7][8]
- Guardian 1 Decider 的定价为每百万输入 token 0.02 美元，输出免费，上下文窗口为 262,144 个 token。 [1]
- Guardian 1 Decider 可回答 noul、choice（最多 255 个选项）和 score（最多 10 个等级）类问题，并对 locate 问题返回 HTTP 400。 [1][2]
- 在 Perplexity 的 5,463 个案例评测（其中 2,342 个为违规）中，Guardian 1 Decider 取得 0.9229 AUPRC，在 1% FPR 下检出 34.4% 的违规，在 5% FPR 下检出 75.1%。 [7][8]
- 在 Perplexity 运行的 48 个外部安全基准上，Guardian 1 Decider 的平均 AUPRC 为 0.8136，而 Claude Haiku 5.5 为 0.8120。 [7][8]
- Perplexity 未点名 Guardian 1 Decider 的任何外部发布前测试方，且 SecDetect 没有公布的发布日期。 [7]

## 时间线

- 2026-11-10: Perplexity 内部离线筛查工作负载的起始时间窗口（截至 12 月 3 日），用于成本预测。 [8]
- 2026-12-15: Perplexity API 更新日志列出 guardian-1-decider 已在 Decisions API 上可用。 [2]
- 2026-12-16: VentureBeat 和 TMC Insight 报道 Perplexity 公开发布 Guardian 1 Decider。 [7][8]
- 2026-12-18: VentureBeat 发布对六款 AI 安全模型的比较审阅，指出 Guardian 提供自助 API 且测试方未具名。 [7]
- 2026-12-28: 托管版 pplx-decider-flash-v1.2 的计划下线日期（与 Guardian 1 Decider 无关）。 [2]

## 来源

1. Guardian - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/guardian (访问于 2026-12-21; tier 3: official site)
2. Changelog - Perplexity API Documentation. Perplexity AI. 发布于 2026-12-15. https://docs.perplexity.ai/docs/resources/changelog (访问于 2026-12-21; tier 3: official site)
3. Decisions - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decisions (访问于 2026-12-21; tier 3: official site)
4. Decisions Quickstart - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/quickstart (访问于 2026-12-21; tier 3: official site)
5. Batch API - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/agent-api/batch (访问于 2026-12-21; tier 3: official site)
6. Decider for Mac - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decider-for-mac (访问于 2026-12-21; tier 3: official site)
7. Perplexity, Google, Anthropic and others are releasing AI security models. Their testing records reveal gaps buyers need to investigate. VentureBeat. 发布于 2026-12-18. https://venturebeat.com/security/perplexity-google-anthropic-and-others-are-releasing-ai-security-models-their-testing-records-reveal-gaps-buyers-need-to-investigate (访问于 2026-12-21; tier 2: academic or news)
8. Perplexity Launches Guardian 1 Decider for Security Logs. TMC Insight. 发布于 2026-12-16. https://insight.tmcnet.com/insight/perplexity-launches-guardian-1-decider-for-security-logs-9d8d8d (访问于 2026-12-21; tier 2: academic or news)

## 引用本页

Mimirwiki. "Perplexity Guardian 1 Decider." 版本 c42ace74, 2026-12-21. https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
---

Canonical page: [https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider)
