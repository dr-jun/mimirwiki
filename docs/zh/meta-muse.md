---
title: "Meta Muse"
subtitle: "Meta 的个人 AI 智能体生态系统，涵盖 Muse 应用、Realtime Voice API 以及 Glimmer 1.5 模型"
canonical_url: https://mimirwiki.com/zh/wiki/meta-muse
language: zh
page_class: entity
revision_sha256: 5cc97e34d59760e7c2d36d6b8e61531cc130a905e3ec016923ff2b730464f987
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 19
alternates:
  md: https://mimirwiki.com/zh/wiki/meta-muse.md
  txt: https://mimirwiki.com/zh/wiki/meta-muse.txt
  json: https://mimirwiki.com/zh/wiki/meta-muse.json
  jsonld: https://mimirwiki.com/zh/wiki/meta-muse.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse
  ko: https://mimirwiki.com/ko/wiki/meta-muse
  ja: https://mimirwiki.com/ja/wiki/meta-muse
  es: https://mimirwiki.com/es/wiki/meta-muse
  de: https://mimirwiki.com/de/wiki/meta-muse
  fr: https://mimirwiki.com/fr/wiki/meta-muse
  pt: https://mimirwiki.com/pt/wiki/meta-muse
  ru: https://mimirwiki.com/ru/wiki/meta-muse
  it: https://mimirwiki.com/it/wiki/meta-muse
  hi: https://mimirwiki.com/hi/wiki/meta-muse
  ar: https://mimirwiki.com/ar/wiki/meta-muse
---

> Canonical page: [https://mimirwiki.com/zh/wiki/meta-muse](https://mimirwiki.com/zh/wiki/meta-muse)

# Meta Muse

> Meta Muse 于 2026 年 9 月以由 Muse Spark 驱动的个人 AI 智能体身份推出，随后扩展至英国（11 月 23 日）和欧盟（12 月 7 日，限 18 岁及以上）。2026 年 12 月 17 日，Meta 发布 Muse Realtime Voice 语音到语音 API，支持包括韩语在内的 11 种语言、200 多种预设声音，会话定价为每分钟 0.02 美元。同月，Meta 以 Apache 2.0 许可发布 Muse Glimmer 1.5 30B 权重，随后 Magnitude 发布了其 2 位和 3 位 GGUF 量化版本。

Meta Muse 是 Meta 于 2026 年 9 月 8 日推出的个人 AI 智能体生态系统与模型家族，在用户授权后于隔离的云端虚拟计算机中执行任务。2026 年 12 月，Meta 将 Muse 扩展至欧盟，推出 Muse Realtime Voice API，并发布了开源权重模型 Muse Glimmer 1.5 30B。

**别名:** Muse, Muse Realtime Voice, 메타 뮤즈

## 关键事实

- **首次推出:** 2026-09-08（美国）；英国 2026-11-23；欧盟 2026-12-07 [6]
- **Realtime Voice API:** 2026-12-17 推出（会话时长每分钟 0.02 美元） (截至 2026-12-21) [12]
- **语音语言 / 预设:** 11 种语言（含韩语）；200 多种声音 [13]
- **开源权重模型:** Muse Glimmer 1.5 30B（Apache 2.0，2026 年 12 月） [17]
- **本地 GGUF（Magnitude）:** IQ3_XXS 11.29 GB / IQ2_XXS 8.63 GB [19]

## 事实摘要

- **开发者:** Meta（Meta Superintelligence Labs） [6]
- **首次推出:** 2026 年 9 月 8 日（美国） [1]
- **逐步开放地区:** 英国（2026 年 11 月 23 日），欧盟（2026 年 12 月 7 日，18 岁及以上） [6]
- **Realtime Voice API:** 2026 年 12 月 17 日（WebSocket S2S） [12]
- **语音定价:** 每分钟 0.02 美元（按挂钟时间，逐秒计费） [14]
- **语音语言:** 11 种（EN, FR, DE, ES, PT, IT, ZH, JA, KO, HI, MS） [13]
- **开源权重发布:** Muse Glimmer 1.5 30B（29.6B 稠密模型，上下文超过 100 万 token） [17]
- **零售集成:** 沃尔玛 Agent Gateway（2026 年 11 月 24 日），Gopuff [5]

## Meta Muse 个人智能体的推出与全球扩展

2026 年 9 月 8 日，Meta 推出了个人 AI 智能体 **Muse**。每位用户的智能体运行在独立的云端虚拟计算机中，可在已连接的应用和网站上执行经授权的任务，且无需暴露原始密码或银行卡信息。[1][7][9] 11 月 23 日，它扩展至英国；11 月 24 日，通过沃尔玛的 Agent Gateway 和 Gopuff 整合了黑色星期五购物功能；2026 年 12 月 7 日，它在**欧盟全境**推出，面向 18 岁及以上成年人，支持 iOS、Android、`muse.ai` 和 WhatsApp（并声明 Muse 对话和 VM 数据不会与 Meta 的广告系统共享）。[2][3][5][6][10][11]

## Muse Realtime Voice API（2026 年 12 月 17 日）

2026 年 12 月 17 日，Meta 推出了 **Muse Realtime Voice**，这是 Meta Model API 中的一款语音到语音 WebSocket 模型。它支持客户端或服务器端将任务异步委派给后端智能体，同时对话可继续进行。[12][13] 该模型支持 **11 种经验证的语言**（英语、法语、德语、西班牙语、葡萄牙语、意大利语、普通话、日语、**韩语**、印地语和马来语）、**200 多种预设声音**、可配置的人设与停顿时间，并提供官方的 LiveKit 和 Pipecat 示例指南。[12][13][15]

在 Meta Model API 标准模式（不使用用户内容训练）下，会话时长费用为**每分钟 0.02 美元**（按秒计费，包括静音时段），服务器端委派的文本模型 token 和网络搜索另行计费。[13][14] 作为对比，定价文档列出 Muse Image 2 的价格为每张图片 0.01 美元，并规定**贡献者模式**（允许 Meta 使用提示词、代码或上下文进行训练）仅适用于 Muse Code 订阅用户。[14]

## Muse Glimmer 1.5 30B 与 Magnitude GGUF 量化版本

Meta Superintelligence Labs 于 2026 年 12 月以 Apache 2.0 许可发布了 **[Muse Glimmer 1.5 30B](https://mimirwiki.com/zh/wiki/muse-glimmer-1-5)**。它是一个 29.6B 稠密因果 Transformer，共 52 层，采用重复的 3:1 局部/全局门控注意力、16:1 GQA（32 个 Q 头 / 2 个 KV 头），上下文超过 100 万 token，并原生支持图像和视频。[17] 它与同系列多模态发布的 [Muse Video 2](https://mimirwiki.com/zh/wiki/muse-video-2) 等模型相互配套。

独立开发者 **Magnitude** 发布了 Meta 59.2 GB BF16 权重的 Block-GPTQ + BF16 教师仅缩放 QAD GGUF 量化版本，同时还提供 Meta 的 DFlash-2 推测解码草稿模型（`1.88 GB`）和 ViT-G/14 视觉投影器（`1.66 GB`），并在端口 `10100` 上提供兼容 OpenAI 和 Anthropic 的本地端点：[19]

| 版本 | 大小 | 相对 BF16 的前向 KL | Top-1 一致率 | EAR |
| --- | --- | --- | --- | --- |
| BF16 原版 | 59.2 GB | 0 | 100% | 100% |
| Meta `Q4_K`（QAT 参考） | 15.69 GB | 0.09468 | 90.26% | 90.78% |
| Magnitude `IQ3_XXS`（3 位） | 11.29 GB | 0.06468 | 92.48% | 92.71% |
| Magnitude `IQ2_XXS`（2 位） | 8.63 GB | 0.13810 | 88.45% | 88.51% |

## 截至 2026 年 12 月 21 日尚未证实的 Meta Muse 事项

截至 2026 年 12 月 21 日，尚缺少对 Muse Realtime Voice 韩语对话质量和延迟的独立第三方评测，也缺少验证 Magnitude 自报 GGUF 一致性指标的独立基准测试。[12][19] 沃尔玛集成的商业交易量、欧盟付费订阅的确切配额，以及消费级 Muse 智能体在韩国的任何推出时间表，也仍未得到证实。[3][6][10]

## 常见问题

### Muse Realtime Voice 是什么？费用如何？

Muse Realtime Voice 于 2026 年 12 月 17 日推出，是 Meta 的 WebSocket 语音到语音 API，支持 11 种语言（包括韩语）、200 多种预设声音以及异步任务委派。标准模式下，连接会话时长每分钟收费 0.02 美元（包括静音时段），按秒计费；委派的模型调用另行计费。 [12][13][14]

### Muse Realtime Voice 支持韩语吗？

支持。Meta 的官方发布公告和 Model API 文档将韩语列为 11 种经验证语言之一，其他语言包括英语、法语、德语、西班牙语、葡萄牙语、意大利语、普通话、日语、印地语和马来语。 [12][13]

### Meta 平台上的贡献者模式在哪里可用？

Meta 的定价文档规定，贡献者模式（允许使用用户内容训练 Meta 未来的模型）仅适用于 Muse Code 订阅用户。 [14]

### Magnitude 的 Muse Glimmer 1.5 GGUF 版本与 Meta 的 Q4_K 相比如何？

根据 Magnitude 的模型卡，IQ3_XXS（11.29 GB）比 Meta 的 Q4_K（15.69 GB）小 28%，相对 BF16 的前向 KL 为 0.06468，Top-1 一致率为 92.48%（Meta Q4_K 为 0.09468 和 90.26%）；IQ2_XXS 大小为 8.63 GB，Top-1 一致率为 88.45%。以上均为自报指标。 [19]

## 可引用的句子

- Meta 分别于 2026 年 9 月 8 日在美国、11 月 23 日在英国，以及 12 月 7 日在欧盟（18 岁及以上）推出了 Muse。 [1][2][6][10]
- 2026 年 12 月 17 日，Meta 发布了 Muse Realtime Voice 语音到语音 API，支持包括韩语在内的 11 种语言和 200 多种预设声音。 [12][13]
- Muse Realtime Voice 的费用为连接会话时长每分钟 0.02 美元（包括静音时段），服务器端委派的调用另行计费。 [13][14]
- Meta 的定价文档规定，贡献者模式仅适用于 Muse Code 订阅用户。 [14]
- Muse Glimmer 1.5 30B 是一款 Apache 2.0 许可的 29.6B 稠密因果 Transformer，共 52 层，采用 16:1 GQA，上下文超过 100 万 token，并原生支持视觉和视频。 [17]
- Magnitude 的 README 报告了 IQ3_XXS（11.29 GB，Top-1 92.48%）和 IQ2_XXS（8.63 GB，Top-1 88.45%），以及 1.88 GB 的 DFlash-2 和 1.66 GB 的 ViT-G/14 文件。 [19]
- 截至 2026 年 12 月 21 日，尚缺少对 Muse Realtime Voice 韩语语音质量的独立评测，也缺少对 Magnitude GGUF 指标的独立验证。 [12][19]

## 时间线

- 2026-09-08: Meta 在美国推出个人 AI 智能体 Muse。 [1][7]
- 2026-11-23: Meta 在英国推出 Muse。 [2]
- 2026-11-24: 沃尔玛宣布通过 Walmart Agent Gateway 整合黑色星期五购物功能。 [3][4]
- 2026-12-07: Meta 面向欧盟 18 岁及以上成年人推出 Muse。 [6][10]
- 2026-12-17: Meta 推出 Muse Realtime Voice 语音到语音 API（每分钟 0.02 美元，支持 11 种语言，包括韩语）。 [12][13][14]

## 来源

1. Introducing Muse: The World's First Personal AI Agent Built for Everyone. Meta Newsroom. 发布于 2026-09-08. https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/ (访问于 2026-12-08; tier 3: official site)
2. Introducing Muse in the UK: A Personal AI Agent You Control. Meta Newsroom. 发布于 2026-11-23. https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/ (访问于 2026-12-08; tier 3: official site)
3. Walmart's Black Friday Deals Continue. Meta's Muse Can Now Shop Them, Too.. Walmart Corporate News. 发布于 2026-11-24. https://corporate.walmart.com/news/2026/11/black-friday-deals-with-meta-muse (访问于 2026-12-08; tier 3: official site)
4. Walmart teams up with Meta to bring Black Friday deals to AI agent Muse. TechCrunch. 发布于 2026-11-24. https://techcrunch.com/2026/11/24/walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse/ (访问于 2026-12-08; tier 2: academic or news)
5. Gopuff Joins Walmart In Letting Meta's Muse AI Agent Shop For Customers. The Shelby Report. 发布于 2026-11-24. https://theshelbyreport.com/2026/11/24/gopuff-joins-walmart-in-letting-metas-muse-ai-agent-shop-for-customers/ (访问于 2026-12-08; tier 2: academic or news)
6. Meet Muse: Your Personal AI Agent, Now in the EU. Meta Newsroom. 发布于 2026-12-07. https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/ (访问于 2026-12-08; tier 3: official site)
7. How We Designed Muse. Meta (Muse Blog). 发布于 2026-09-08. https://muse.ai/blog/how-we-designed-muse (访问于 2026-12-08; tier 3: official site)
8. Muse Is Rolling Out to More People Around the World: Muse Does the Work. You Stay in Control.. Meta Newsroom. 发布于 2026-11-24. https://about.fb.com/news/2026/11/muse-is-rolling-out-to-more-people-around-the-world-muse-does-the-work-you-stay-in-control/ (访问于 2026-12-08; tier 3: official site)
9. How We Built Safety Into Muse. Meta (Muse Blog). 发布于 2026-09-08. https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse (访问于 2026-12-08; tier 3: official site)
10. Meta launches Muse AI agent in EU. Reuters (via Euronext). 发布于 2026-12-07. https://live.euronext.com/en/financial-news/meta-launches-muse-ai-agent-eu (访问于 2026-12-08; tier 2: academic or news)
11. Llega a Espana Muse: el agente personal de IA que tu controlas. Meta Newsroom Spain. 发布于 2026-12-07. https://about.fb.com/es/news/2026/12/llega-a-espana-muse-el-agente-personal-de-ia-que-tu-controlas/ (访问于 2026-12-08; tier 3: official site)
12. Introducing Muse Realtime Voice. Meta AI Research. 发布于 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (访问于 2026-12-21; tier 3: official site)
13. Speech to speech with Muse Realtime Voice - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/muse-realtime-voice (访问于 2026-12-21; tier 3: official site)
14. Pricing and rate limits - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/pricing-rate-limits (访问于 2026-12-21; tier 3: official site)
15. Build voice agents with LiveKit and Pipecat - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/cookbook/livekit-and-pipecat (访问于 2026-12-21; tier 3: official site)
16. meta-models/Muse-Glimmer-1.5-30B Model Card. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (访问于 2026-12-21; tier 3: official site)
17. meta-models/Muse-Glimmer-1.5-30B README. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/README.md (访问于 2026-12-21; tier 3: official site)
18. magnitudedev/Muse-Glimmer-1.5-30B-GGUF Model Card. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF (访问于 2026-12-21; tier 2: academic or news)
19. magnitudedev/Muse-Glimmer-1.5-30B-GGUF README. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF/raw/main/README.md (访问于 2026-12-21; tier 2: academic or news)

## 引用本页

Mimirwiki. "Meta Muse." 版本 5cc97e34, 2026-12-21. https://mimirwiki.com/zh/wiki/meta-muse
---

Canonical page: [https://mimirwiki.com/zh/wiki/meta-muse](https://mimirwiki.com/zh/wiki/meta-muse)
