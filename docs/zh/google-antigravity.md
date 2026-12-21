---
title: "Google Antigravity"
subtitle: "Google 推出的智能体软件开发平台，包含桌面应用、网页端、CLI 以及云端远程代理（Remote Agents）"
canonical_url: https://mimirwiki.com/zh/wiki/google-antigravity
language: zh
page_class: entity
revision_sha256: 4c162255f2084e39e8963aeac15027cf06f2e6c94e99d7c77ae3bd4fbbfc3f1b
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/zh/wiki/google-antigravity.md
  txt: https://mimirwiki.com/zh/wiki/google-antigravity.txt
  json: https://mimirwiki.com/zh/wiki/google-antigravity.json
  jsonld: https://mimirwiki.com/zh/wiki/google-antigravity.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity
  ko: https://mimirwiki.com/ko/wiki/google-antigravity
  ja: https://mimirwiki.com/ja/wiki/google-antigravity
  es: https://mimirwiki.com/es/wiki/google-antigravity
  de: https://mimirwiki.com/de/wiki/google-antigravity
  fr: https://mimirwiki.com/fr/wiki/google-antigravity
  pt: https://mimirwiki.com/pt/wiki/google-antigravity
  ru: https://mimirwiki.com/ru/wiki/google-antigravity
  it: https://mimirwiki.com/it/wiki/google-antigravity
  hi: https://mimirwiki.com/hi/wiki/google-antigravity
  ar: https://mimirwiki.com/ar/wiki/google-antigravity
---

> Canonical page: [https://mimirwiki.com/zh/wiki/google-antigravity](https://mimirwiki.com/zh/wiki/google-antigravity)

# Google Antigravity

> Google Antigravity 于 2025 年 11 月 20 日首次发布，将以智能体为核心的桌面应用、编辑器、CLI 与集成浏览器结合在一起。2026 年 12 月 17 日，Google 发布 v2.42.0；12 月 18 日，发布 Gemini Helium 集成的相关博客文章；并确认远程代理面向所有个人套餐（免费版、Google AI Plus、Pro 和 Ultra）开放，符合条件的 Gemini Team 及 Google Workspace 按量付费组织也可使用。

Google Antigravity 是 Google 推出的智能体软件开发平台，允许开发者通过桌面应用、网页界面、命令行工具（CLI，`agy`）以及内置浏览器，将编程任务委派给自主运行的 AI 智能体。截至 2026 年 12 月，该平台运行 v2.42.0 版本，已集成 Gemini Helium，并向所有个人 Google 套餐开放云端托管的远程代理（Remote Agents）。

**别名:** Antigravity 应用, Antigravity 远程代理, 구글 앤티그래비티

## 关键事实

- **开发者:** Google [7]
- **首次公布:** 2025-11-20 [7]
- **最新更新日志:** v2.42.0（2026-12-17） (截至 2026-12-21) [3]
- **远程代理访问范围:** 所有个人套餐（免费版、Plus、Pro、Ultra） [8]
- **近期模型集成:** Gemini Helium（2026-12-18 博客） [10]

## 事实摘要

- **平台名称:** Google Antigravity [1]
- **开发者:** Google [7]
- **首次发布:** 2025 年 11 月 20 日 [7]
- **更新日志版本:** v2.42.0（2026 年 12 月 17 日） [3]
- **远程代理（个人套餐）:** 免费版、Google AI Plus、Pro、Ultra [8]
- **本地客户端最低版本:** App 2.40.0+ / CLI 1.5.28+（网页端无要求） [8]
- **云端定时自动化:** Pro、Ultra、Gemini Team、Workspace 按量付费 [8]
- **相关工具:** Google Antigravity CLI（agy） [2]

## Google Antigravity 的范围，以及远程代理与远程控制的区别

2025 年 11 月 20 日推出的 **Google Antigravity** 是 Google 的智能体软件开发平台，涵盖桌面应用、网页界面、编辑器工作流、集成浏览器，以及配套的 [Google Antigravity CLI](https://mimirwiki.com/zh/wiki/google-antigravity-cli)（`agy`）。[1][2][5][7]

Google 区分了两种远程工作流：**远程控制（Remote Control）**（2026 年 8 月 21 日在博客中公布）可从任意浏览器驱动本地桌面或 CLI 会话；**远程代理（Remote Agents）**则在 Google 管理的隔离云端环境中运行智能体会话和工具，因此即使笔记本电脑休眠或浏览器关闭，任务仍能持续运行。[8][11]

## 远程代理的可用性与套餐层级（2026 年 12 月）

Antigravity 官方文档列出了个人账户与工作账户中 **远程代理（Remote Agents）** 的可用情况如下：[8][9]

| 套餐 / 账户类型 | 远程代理 | 云端定时自动化 | 主要限制 / 模型 |
| --- | --- | --- | --- |
| 个人免费版与 Google AI Plus | 可用 | 不包含 | 每周刷新的配额；[Gemini Helium](https://mimirwiki.com/zh/wiki/gemini-helium) 和 Hydrogen [8][9] |
| 个人 Google AI Pro 与 Ultra | 可用 | 包含 | 更高的 5 小时及每周配额；前沿 Gemini 及合作伙伴模型 [8][9] |
| 符合条件的 Gemini Team / Workspace 按量付费 | 管理员可选择启用（`Hosted remote agents`） | 包含 | 在 Gemini 管理控制台中默认关闭；不包括独立 Team 试用版和 Enterprise [8][12] |

从本地客户端连接需要 **Antigravity App 2.40.0+** 或 **Antigravity CLI 1.5.28+**（网页端无最低版本要求）。[8]

## v2.42.0 版本发布（12 月 17 日）与 Gemini Helium 集成

2026 年 12 月 17 日，Antigravity 更新日志发布了 **v2.42.0**。该版本将设置重新整理为「偏好设置」「智能体」和「系统」三部分，新增内置浏览器选择器中的 **添加到聊天（Add to Chat）** 上下文功能、图片的触控板捏合缩放、聊天内可交互的自动化卡片，以及 16 个新的 Marketplace 合作伙伴插件，同时加强了浏览器安全和企业策略（17 项改进，21 项修复）。[3]

2026 年 12 月 18 日，Google 发布博客文章《Gemini Helium in Google Antigravity》，说明 [Gemini Helium](https://mimirwiki.com/zh/wiki/gemini-helium) 和 Hydrogen 已在免费版与 Google AI Plus 用户的套餐页面上线。[9][10] 另外，Ruby on Rails 官方 AI 基准测试（`rubyonrails.org/ai`）在 2026 年 12 月 14 日所见的页面上显示，Gemini 4 Neon + Antigravity 组合的平均得分为 69.6%。[6]

## Google Antigravity 未经确认的事项

截至 2026 年 12 月 21 日，韩国新闻摘要中提及的一个第三方错误修复基准（`bughuntbench.com`）在核验时域名解析失败，因此未列入本文引用。免费试用层级相对付费 Google AI Pro 的确切模型配额、移动应用的发布时间，以及涵盖第三方智能体相互调用的正式条款，在官方一手文档中仍未得到确认。[9][6]

## 常见问题

### 哪些人可以使用 Antigravity 远程代理？

所有个人 Google 账户（免费版、Google AI Plus、Pro 和 Ultra）均可使用远程代理。符合条件的 Gemini Team 及 Google Workspace 按量付费组织可通过 Gemini 管理控制台启用该功能（默认关闭）；独立 Team 免费试用版和 Gemini Enterprise 不在范围内。 [8]

### 远程代理与远程控制有何不同？

远程控制从浏览器驱动本地桌面或 CLI 会话；远程代理则在 Google 管理的隔离云端环境中执行会话，即使您的电脑休眠，会话仍会继续。 [8][11]

### Antigravity v2.42.0（2026 年 12 月 17 日）有哪些变化？

v2.42.0 新增了分区设置（偏好设置、智能体、系统）、浏览器选择器中的「添加到聊天」、图片的触控板捏合缩放、可交互的自动化卡片、16 个 Marketplace 合作伙伴插件，以及浏览器和企业安全加固（17 项改进，21 项修复）。 [3]

### 免费版和 Google AI Plus 套餐包含哪些模型？

Google 的套餐文档列出，免费版和 Google AI Plus 套餐提供 Gemini Helium 和 Gemini Hydrogen，并设有每周刷新的配额（与 12 月 18 日的 Gemini Helium 博客文章相对应）。 [9][10]

## 可引用的句子

- Google 于 2025 年 11 月 20 日推出 Google Antigravity，涵盖桌面应用、编辑器、终端和集成浏览器。 [1][5][7]
- Antigravity 远程代理可用于所有个人套餐（免费版、Plus、Pro、Ultra），以及符合条件的 Team/Workspace 按量付费账户（需管理员选择启用）。 [8]
- 云端定时自动化需要 Pro、Ultra、符合条件的 Gemini Team 或 Workspace 按量付费套餐；本地远程代理客户端需要 App 2.40.0+ 或 CLI 1.5.28+。 [8][12]
- Antigravity v2.42.0（2026 年 12 月 17 日）引入了分区设置、浏览器「添加到聊天」功能、16 个合作伙伴插件、17 项改进和 21 项修复。 [3]
- 2026 年 12 月 18 日，Google 发布《Gemini Helium in Google Antigravity》，套餐文档列出免费版和 Plus 用户可用的 Gemini Helium 与 Hydrogen。 [9][10]
- 截至 2026 年 12 月 21 日，独立移动应用的定时功能以及第三方智能体相互调用的官方条款仍未得到确认。 [9]

## 时间线

- 2025-11-20: Google 在 Google Developers Blog 上介绍 Google Antigravity。 [7]
- 2026-08-21: Google 宣布远程控制功能，可从浏览器驱动本地会话。 [11]
- 2026-12-11: 更新日志发布 v2.40.0（远程代理所需的最低桌面应用版本）。 [3][8]
- 2026-12-14: Ruby on Rails AI 基准测试显示 Gemini 4 Neon + Antigravity 的平均得分为 69.6%。 [6]
- 2026-12-17: Antigravity v2.42.0 发布分区设置、浏览器「添加到聊天」功能以及 16 个合作伙伴插件。 [3]
- 2026-12-18: Google 发布《Gemini Helium in Google Antigravity》。 [10]

## 来源

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (访问于 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (访问于 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0) - Google Antigravity Documentation. Google. 发布于 2026-12-17. https://antigravity.google/docs/changelog/ (访问于 2026-12-21; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (访问于 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (访问于 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (访问于 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. 发布于 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (访问于 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (访问于 2026-12-21; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (访问于 2026-12-21; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. 发布于 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (访问于 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. 发布于 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (访问于 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (访问于 2026-12-21; tier 3: official site)

## 引用本页

Mimirwiki. "Google Antigravity." 版本 4c162255, 2026-12-21. https://mimirwiki.com/zh/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/zh/wiki/google-antigravity](https://mimirwiki.com/zh/wiki/google-antigravity)
