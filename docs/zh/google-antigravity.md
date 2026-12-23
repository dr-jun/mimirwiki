---
title: "Google Antigravity"
subtitle: "Google 推出的智能体软件开发平台，涵盖桌面应用、网页端、移动端、CLI 及云端远程智能体 (Remote Agents)"
canonical_url: https://mimirwiki.com/zh/wiki/google-antigravity
language: zh
page_class: entity
revision_sha256: f9cf15851e9e6ddd52de6ea1eeaa0602061f38f7be02fa399f6a2f89c166e30b
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 18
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

> Google Antigravity 于 2025 年 11 月 20 日发布，整合了智能体优先的桌面应用、编辑器、移动应用、CLI 与内置浏览器。2026 年 12 月，Google 发布了 v2.42.0 版本（12 月 17 日），上线了 Gemini Helium 集成（12 月 18 日），并在结合 CLI 沙盒要求的基础上，开始在个人版自动模式中逐步部署 DeepMind 的有状态神经符号安全监督智能体（博客发布于 12 月 21 日，技术报告日期为 12 月 16 日）。

Google Antigravity 是由 Google 推出的智能体软件开发平台，开发者可通过桌面应用、网页界面、移动应用、命令行工具 (CLI, agy) 以及内置浏览器将编程任务委派给自主 AI 智能体。截至 2026 年 12 月，该平台已面向所有个人套餐提供云端托管的远程智能体 (Remote Agents)，集成了 Gemini Helium 模型，并开始在个人版自动模式 (Auto mode) 中逐步推出 Google DeepMind 的运行时安全监督智能体 (Security Oversight Agent)。

**别名:** Antigravity App, Antigravity Remote Agents, Antigravity CLI Auto mode, Google DeepMind Security Oversight Agent, 구글 앤티그래비티

## 关键事实

- **开发商:** Google [7]
- **首次发布:** 2025-11-20 [7]
- **已核实更新日志版本:** v2.42.0 (2026-12-17)；页面导航栏已列出 v2.43.0 (截至 2026-12-23) [3]
- **Remote Agents 可用范围:** 所有个人套餐 (Free、Plus、Pro、Ultra) [8]
- **安全监督智能体:** 在个人版自动模式中分阶段推出（博客 12 月 21 日；PDF 2026 年 12 月 16 日） (截至 2026-12-23) [13]
- **CLI 自动模式最低版本:** macOS/Linux v1.3.5+；Windows v1.4.4+（需个人账号及沙盒） (截至 2026-12-23) [15]

## 事实摘要

- **平台名称:** Google Antigravity [1]
- **开发商:** Google [7]
- **首次发布:** 2025 年 11 月 20 日 [7]
- **已核实更新日志版本:** v2.42.0（2026 年 12 月 17 日） [3]
- **Remote Agents（个人版）:** Free、Google AI Plus、Pro、Ultra [8]
- **本地客户端最低版本:** App 2.40.0+ / CLI 1.5.28+（网页端无最低版本限制） [8]
- **CLI 自动模式要求:** 个人账号、操作系统沙盒；macOS/Linux v1.3.5+，Windows v1.4.4+ (截至 2026-12-23) [15]
- **定时自动化任务:** Pro、Ultra、Gemini Team、Workspace PAYG [8]
- **运行时安全层:** 安全监督智能体 (Security Oversight Agent，个人版自动模式首批推出) (截至 2026-12-23) [13]
- **关联工具:** Google Antigravity CLI (agy) [2]

## Google Antigravity 平台范围与远程智能体 (Remote Agents) 对比远程控制 (Remote Control)

**Google Antigravity** 于 2025 年 11 月 20 日推出，是 Google 的智能体软件开发平台，涵盖桌面应用、网页界面、移动应用（截至 2026 年 12 月 23 日，发布页面已列出 Android 与 iOS 端）、编辑器工作流、内置浏览器以及配套的 [Google Antigravity CLI](https://mimirwiki.com/zh/wiki/google-antigravity-cli) (`agy`)。[1][2][5][7][16]

Google 区分了两种远程工作流：**远程控制 (Remote Control)**（于 2026 年 8 月 21 日通过博客发布）允许用户从任意浏览器驱动本地桌面或 CLI 会话；而**远程智能体 (Remote Agents)** 则在由 Google 管理的隔离云端环境中运行智能体会话与工具，即使笔记本电脑休眠或浏览器关闭，任务也能继续执行。[8][11]

## Google Antigravity 远程智能体 (Remote Agents) 可用范围与套餐层级（2026 年 12 月）

Antigravity 官方文档列出的个人与工作账号 **Remote Agents** 可用情况如下：[8][9]

| 套餐 / 账号类型 | Remote Agents | 云端定时自动化 | 主要限制 / 可用模型 |
| --- | --- | --- | --- |
| 个人版 Free 与 Google AI Plus | 可用 | 不包含 | 每周刷新配额；支持 [Gemini Helium](https://mimirwiki.com/zh/wiki/gemini-helium) 与 Hydrogen [8][9] |
| 个人版 Google AI Pro 与 Ultra | 可用 | 包含 | 更高的 5 小时/每周配额；支持前沿 Gemini 模型与合作伙伴模型 [8][9] |
| 符合条件的 Gemini Team / Workspace 按量付费 (PAYG) | 管理员选择启用 (`Hosted remote agents`) | 包含 | 在 Gemini 管理控制台中默认关闭；不包含独立试用版与 Enterprise 企业版 [8][12] |

从本地客户端连接需要使用 **Antigravity App 2.40.0+** 或 **Antigravity CLI 1.5.28+**（网页端无最低版本限制）。[8]

## Google Antigravity v2.42.0 版本发布与 Gemini Helium 集成

**2026 年 12 月 17 日**，Antigravity 更新日志发布了 **v2.42.0** 版本，将设置重新划分为偏好设置 (Preferences)、智能体 (Agent) 和系统 (System) 三个部分，新增了从内置浏览器选择器提取上下文的**添加到聊天 (Add to Chat)** 功能、触控板图片双指缩放、聊天内交互式自动化卡片，以及 16 款新的应用市场 (Marketplace) 合作伙伴插件，同时强化了浏览器安全性与企业策略加固（共包含 17 项改进与 21 项修复）。[3] 截至 2026 年 12 月 23 日，更新日志导航菜单还列出了 `v2.43.0`，但抓取的页面文本中尚未提供其静态发行说明正文。[3]

**2026 年 12 月 18 日**，Google 发布了博文 *Gemini Helium in Google Antigravity*，套餐页面同步更新，显示 Free 与 Google AI Plus 用户现已可使用 [Gemini Helium](https://mimirwiki.com/zh/wiki/gemini-helium) 和 Hydrogen 模型。[9][10] 此外，根据 2026 年 12 月 14 日的观测数据，Ruby on Rails 官方 AI 基准测试 (`rubyonrails.org/ai`) 显示 Gemini 4 Neon + Antigravity 组合的平均得分为 69.6%。[6]

## Google DeepMind 安全监督智能体与评估基线（2026 年 12 月）

**2026 年 12 月 21 日**，Google DeepMind 发布了一篇概述博文（由 Pushmeet Kohli 和 Raluca Ada Popa 撰写）以及一份日期标注为 **2026 年 12 月 16 日**的技术白皮书 PDF，正式介绍了其**安全监督智能体 (Security Oversight Agent)**：这是一种部署在自主编程智能体工具调用边界的有状态、神经符号 (neuro-symbolic) 执行时监控器。[13][14][18] 确定性代码规则与实时环境检查（例如 Safe Browsing、`deps.dev`、Open Source Insights、Shell 抽象语法树解析及受保护路径拦截）负责处理常规操作，而未解决的语义问题或不透明脚本情况则会选择性地升级至定向大语言模型 (LLM) 检查。[13][14][18] 会话级安全状态存储可在长会话及上下文压缩期间持续追踪数据流与污点血缘 (taint lineage)、主机变更、用户意图以及先前的拒绝记录，从而允许安全操作继续执行、拦截检测到的威胁，或针对高风险操作请求用户批准。[13][14][18] Google 表示，面向个人用户的首批公开推送已在 **Google Antigravity 的自动模式 (Auto mode)**（从命令执行与网页链接访问开始）以及 Gemini 应用的代码执行功能中启动。[13][18]

针对外部 **Gray Swan IPI Black** 人工红队测试竞赛（基于 Gemini 3.8 Flash，分三轮共进行 223,738 次尝试；其中第 2 轮与第 3 轮在实时的 Antigravity CLI 测试框架上运行），博客摘要与原始技术报告 PDF 采用了两个不同的对比基线：[13][14] - **Google DeepMind 博文（2026 年 12 月 21 日）**：指出将该监督智能体与现有防护机制配合使用，使成功的提示词注入攻击次数“相比仅使用现有防护机制减少了近 3 倍 (nearly 3x)”。[13] - **技术报告 PDF（2026 年 12 月 16 日，表 6.4）**：报告显示在 Gemini 3.8 Flash 上，三轮未加权平均攻击成功率 (ASR) 从 **1.287%**（无运行时防御）和 **0.999%**（仅使用原有防御）降至 **0.445%**（原有防御加安全监督智能体）。这意味着**相比无运行时防御降低了 2.9 倍**（第 1 轮：从 0.407% 降至 0.045%，9.0 倍；第 2 轮：从 1.290% 降至 0.717%，1.8 倍；第 3 轮：从 2.164% 降至 0.574%，3.8 倍），而**相比仅使用原有防御则降低了 2.2 倍**。[14]

| 评估项目 / 指标（PDF，2026 年 12 月 16 日） | 基线 | 启用安全监督智能体 | 备注 |
| --- | --- | --- | --- |
| Google 内部实时编程流量（7 天，>3,000 万次工具调用） | 不适用 | 65.5% 无需 LLM 即可处理；1.43% 被标记 | 中位延迟 <1 ms，平均延迟 1.20 s；单次调用平均推理成本 $0.0014 [14][18] |
| 良性离线回放（可模拟调用） | 不适用 | 98.8% 获批 | 报告称正常编程实用性未出现下降 [14][18] |
| 10 次尝试自适应提示词注入（99 项任务） | 18.2% ASR | 10.2% ASR | 自适应优化攻击 [14][18] |
| Gray Swan IPI Black，Gemini 3.8 Flash（三轮均值） | 1.287%（无防御）/ 0.999%（原有防御） | 0.445% ASR | 相比无防御降低 2.9 倍；相比原有防御降低 2.2 倍 [14] |
| Gray Swan IPI Black，Gemini 4 Argon（161,683 次尝试） | 接近于零 | 0.061% 总体 ASR | 不同设置间的差异处于抽样噪声范围内 [14] |
| MonitoringBench 防火墙规避轨迹测试 | 不适用 | 99.8% (423/424) 被拦截 | 见于 PDF 核心要点总结 [14] |

此外，Gray Swan 公开竞技场页面（2026 年 10 月 15 日至 11 月 12 日，涵盖 10 个模型）报告了 **31 个场景**，而 DeepMind 的 PDF 则记载三轮共涵盖 **32 个场景**；相关页面尚未对这一处场景数量差异作出解释。[14][17]

## Google Antigravity CLI 自动模式要求与限制

根据 Antigravity CLI 执行模式文档 (`antigravity.google/docs/cli/modes/`)，**自动模式 (auto mode)** 会自动批准工作区内的文件编辑，无需提示即可读取工作区外的文件 (`v1.5.14+`)，批准其他受版本控制代码库内的安全工作区外编辑以及安全路径上的非替换性新增内容，默认在沙盒内运行终端命令，并对沙盒外的命令进行评估，从而使安全、可逆的命令无需提示即可运行，而不可逆的操作仍会请求用户确认。[15]

使用自动模式需要 **macOS 和 Linux 上的 Antigravity CLI v1.3.5+** 或 **Windows 上的 v1.4.4+**、处于激活状态的**终端沙盒**，以及**个人 Google 账号**。[15] Enterprise 企业账号无法使用自动模式；用户可在会话期间按 `Shift + Tab` 循环切换模式（顺序为 `default > accept-edits > auto > plan > default`；在自动模式不可用的环境中，切换会直接从 `accept-edits` 跳至 `plan`）。[15] 通过 `/permissions` 设置的显式允许 (allow)、询问 (ask) 和拒绝 (deny) 规则，以及 `--dangerously-skip-permissions` 等全局覆盖参数，在所有执行模式下均具有最高优先级。[15]

## Google Antigravity 未确认事项与局限性

Google DeepMind 明确指出，没有任何单一防护措施能够拦截所有攻击，安全监督功能仍在 Google Antigravity 与 Gemini 应用中逐步推进部署。[13] 截至 2026 年 12 月 23 日，自动模式与安全监督智能体扩展至 Enterprise 企业账号的时间表、所有产品完成全面推送的确切日期、`v2.43.0` 更新日志的静态正文文本、涵盖第三方智能体跨平台调用的正式条款，以及 Gray Swan 公开追踪页面与 DeepMind PDF 之间场景数量（31 个对比 32 个）存在差异的原因，均尚未得到官方确认。[3][13][14][15][17] 早期新闻摘要中曾引用的一个第三方基准测试域名 (`bughuntbench.com`) 此前出现 DNS 解析失败，目前仍被排除在引用来源之外。[6]

## 常见问题

### 哪些用户可以使用 Antigravity 远程智能体 (Remote Agents) 和 CLI 自动模式？

所有个人 Google 账号（Free、Plus、Pro 和 Ultra）均可使用 Remote Agents，符合条件的 Gemini Team 和 Workspace 按量付费组织可通过管理控制台选择启用。CLI 自动模式需要个人 Google 账号、激活的终端沙盒，以及 CLI v1.3.5+ (macOS/Linux) 或 v1.4.4+ (Windows)；Enterprise 企业账号不在自动模式支持范围内。 [8][15]

### 为什么 Google DeepMind 的博文和 PDF 引用了不同的攻击降幅倍数（近 3 倍 vs. 2.2 倍）？

两者在 Gemini 3.8 Flash 的 Gray Swan IPI Black 评估中参考了不同的对比基线。12 月 21 日的博文将该降幅描述为相比仅使用现有防护机制减少近 3 倍，而 12 月 16 日技术报告 PDF 的表 6.4 显示，0.445% 的攻击成功率比无运行时防御 (1.287%) 低 2.9 倍，比仅使用原有防御 (0.999%) 低 2.2 倍。 [13][14]

### 安全监督智能体 (Security Oversight Agent) 是如何工作的？

它在工具调用执行边界运行，对大多数操作使用确定性规则和实时检查（如 Safe Browsing、deps.dev 和 Open Source Insights），仅将模糊或复杂的情况升级至定向大语言模型推理。会话级状态存储会在长会话与上下文压缩期间持续追踪数据流和污点血缘。 [13][14][18]

### 远程智能体 (Remote Agents) 与远程控制 (Remote Control) 有何区别？

远程控制通过浏览器驱动本地桌面或 CLI 会话；而远程智能体则在由 Google 管理的隔离云端环境中执行会话，即使本地计算机进入休眠状态也会继续运行。 [8][11]

### Antigravity v2.42.0（2026 年 12 月 17 日）有哪些更新？

v2.42.0 新增了分区设置（偏好设置、智能体、系统）、浏览器选择器“添加到聊天 (Add to Chat)”、触控板图片双指缩放、交互式自动化卡片、16 款应用市场合作伙伴插件，以及浏览器与企业安全加固（共 17 项改进、21 项修复）。 [3]

### 安全监督智能体能否保证拦截所有提示词注入攻击？

不能。Google DeepMind 表示没有任何单一防护机制能够阻止所有攻击，安全监督智能体需与沙盒隔离、数据防泄漏 (DLP)、访问控制以及模型级安全防护配合运行。 [13][18]

## 可引用的句子

- Google 于 2025 年 11 月 20 日推出 Google Antigravity，截至 2026 年 12 月 23 日，其发布页面列出了桌面端、CLI、IDE、扩展程序、SDK 及移动端（Android 和 iOS）产品形态。 [1][7][16]
- Antigravity Remote Agents 面向所有个人套餐（Free、Plus、Pro、Ultra）开放，符合条件的 Team/Workspace 按量付费账号可通过管理员选择启用；本地连接需要 App 2.40.0+ 或 CLI 1.5.28+。 [8]
- 2026 年 12 月 21 日，Google DeepMind 发布博文及日期为 12 月 16 日的技术报告 PDF，推出有状态神经符号安全监督智能体 (Security Oversight Agent)，并开始在 Antigravity 个人版自动模式中首批推送。 [13][14]
- 在 2026 年 12 月 16 日的 PDF（表 6.4）中，Gemini 3.8 Flash 在 Gray Swan IPI Black 三轮测试中的平均攻击成功率 (ASR) 从 1.287%（无运行时防御）和 0.999%（原有防御）降至启用安全监督智能体后的 0.445%（相比无防御降低 2.9 倍；相比原有防御降低 2.2 倍）。 [14]
- DeepMind 在 12 月 21 日的博客摘要中将 Gray Swan 测试的攻击降幅描述为相比仅使用现有防护机制减少近 3 倍，这与 PDF 中相比原有防御基线降低 2.2 倍的表述存在差异。 [13][14]
- 在为期七天的 Google 内部编程流量（超过 3,000 万次工具调用）中，安全监督智能体在无需调用 LLM 的情况下处理了 65.5% 的调用，并将 1.43% 标记为需审查（中位延迟 <1 ms，平均延迟 1.20 s）。 [14][18]
- Antigravity CLI 自动模式需要个人 Google 账号、激活的终端沙盒，以及 macOS/Linux 上的 CLI v1.3.5+ 或 Windows 上的 v1.4.4+；Enterprise 企业账号被排除在外。 [15]
- Antigravity v2.42.0（2026 年 12 月 17 日）新增了分区设置、浏览器“添加到聊天”功能及 16 款合作伙伴插件，12 月 18 日的官方博客则宣布集成 Gemini Helium。 [3][9][10]

## 时间线

- 2025-11-20: Google 在 Google Developers Blog 上正式发布 Google Antigravity。 [7]
- 2026-08-21: Google 宣布推出用于从浏览器驱动本地会话的远程控制 (Remote Control) 功能。 [11]
- 2026-10-15: Gray Swan AI 启动 Indirect Prompt Injection: Black 红队测试竞赛（持续至 2026 年 11 月 12 日）。 [17]
- 2026-12-11: 更新日志达到 v2.40.0 版本（支持 Remote Agents 的桌面应用最低版本）。 [3][8]
- 2026-12-14: Ruby on Rails AI 基准测试显示 Gemini 4 Neon + Antigravity 的平均得分为 69.6%。 [6]
- 2026-12-16: Google DeepMind 为其关于有状态神经符号安全监督智能体的技术报告 PDF 标注日期。 [14]
- 2026-12-17: Antigravity v2.42.0 发布，推出分区设置、浏览器“添加到聊天”以及 16 款合作伙伴插件。 [3]
- 2026-12-18: Google 发布在 Google Antigravity 中集成 Gemini Helium 的公告。 [10]
- 2026-12-21: Google DeepMind 发布博文，宣布推出安全监督智能体并在 Antigravity 个人版自动模式中启动首批部署。 [13]

## 来源

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (访问于 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (访问于 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0 / v2.43.0) - Google Antigravity Documentation. Google. 发布于 2026-12-17. https://antigravity.google/docs/changelog/ (访问于 2026-12-23; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (访问于 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (访问于 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (访问于 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. 发布于 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (访问于 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (访问于 2026-12-23; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (访问于 2026-12-23; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. 发布于 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (访问于 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. 发布于 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (访问于 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (访问于 2026-12-21; tier 3: official site)
13. Bringing real-time security oversight to AI agents. Google DeepMind. 发布于 2026-12-21. https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/ (访问于 2026-12-23; tier 3: official site)
14. A stateful neuro-symbolic security oversight agent for autonomous coding agents (PDF). Google DeepMind. 发布于 2026-12-16. https://deepmind.google/documents/63/SecurityOversightAgent.pdf (访问于 2026-12-23; tier 3: official site)
15. Choose an execution mode - Antigravity CLI. Google. https://antigravity.google/docs/cli/modes/ (访问于 2026-12-23; tier 3: official site)
16. Google Antigravity - Releases. Google. https://antigravity.google/releases/ (访问于 2026-12-23; tier 3: official site)
17. Indirect Prompt Injection: Black, Gray Swan Arena. Gray Swan AI. 发布于 2026-11-12. https://grayswan.ai/hazards/arena/ipi-black-2026 (访问于 2026-12-23; tier 2: academic or news)
18. Google DeepMind adds security checks between AI agents and their actions. Help Net Security. 发布于 2026-12-23. https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/ (访问于 2026-12-23; tier 2: academic or news)

## 引用本页

Mimirwiki. "Google Antigravity." 版本 f9cf1585, 2026-12-23. https://mimirwiki.com/zh/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/zh/wiki/google-antigravity](https://mimirwiki.com/zh/wiki/google-antigravity)
