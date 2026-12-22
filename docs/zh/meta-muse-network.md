---
title: "Meta Muse 网络（Meta Muse Network）"
subtitle: "Meta 为其 Muse AI 提供的加密智能体间协调层，以及 Muse 的共享空间（Shared Spaces）"
canonical_url: https://mimirwiki.com/zh/wiki/meta-muse-network
language: zh
page_class: entity
revision_sha256: f076d0acac83d24c1b9752c6a363bb8fc929ce405f02ce2bc914966a569f0e29
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/zh/wiki/meta-muse-network.md
  txt: https://mimirwiki.com/zh/wiki/meta-muse-network.txt
  json: https://mimirwiki.com/zh/wiki/meta-muse-network.json
  jsonld: https://mimirwiki.com/zh/wiki/meta-muse-network.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse-network
  ko: https://mimirwiki.com/ko/wiki/meta-muse-network
  ja: https://mimirwiki.com/ja/wiki/meta-muse-network
  es: https://mimirwiki.com/es/wiki/meta-muse-network
  de: https://mimirwiki.com/de/wiki/meta-muse-network
  fr: https://mimirwiki.com/fr/wiki/meta-muse-network
  pt: https://mimirwiki.com/pt/wiki/meta-muse-network
  ru: https://mimirwiki.com/ru/wiki/meta-muse-network
  it: https://mimirwiki.com/it/wiki/meta-muse-network
  hi: https://mimirwiki.com/hi/wiki/meta-muse-network
  ar: https://mimirwiki.com/ar/wiki/meta-muse-network
---

> Canonical page: [https://mimirwiki.com/zh/wiki/meta-muse-network](https://mimirwiki.com/zh/wiki/meta-muse-network)

# Meta Muse 网络（Meta Muse Network）

> Muse 网络在 Muse 可用的所有地区全球推出，WhatsApp 支持已在计划中。连接需要 Facebook 好友或 Instagram 互相关注者双方互相同意。每个 Muse 都运行在各自的 Muse Secure 虚拟机中，通过 Meta 后端无法访问的临时加密密钥交换简短回复（如“周四可以”）。另有独立审核器依据用户共享规则检查外发消息，用户也可以实时查看对话记录。

Meta Muse 网络是 Meta 于 2026 年 12 月 21 日为其个人 AI 智能体 Muse 推出的智能体间协作功能。已连接用户的 Muse 可通过虚拟机对虚拟机（VM-to-VM）的加密通道直接通信，以协调日程、项目和共享空间，无需暴露完整的私人日历或敏感数据。

**别名:** Muse 网络, Meta Muse 共享空间

## 关键事实

- **推出日期:** 2026 年 12 月 21 日 (截至 2026-12-21) [1]
- **连接规则:** Facebook 好友或 Instagram 互相关注，并需用户主动选择加入 [2]
- **加密模型:** 虚拟机对虚拟机直连，使用临时密钥 [2]
- **可用范围:** Muse 运营的所有地区；WhatsApp 即将支持 [1]
- **配套功能:** 共享空间（Shared Spaces，用于行程或项目协作） [1]

## 事实摘要

- **功能:** Meta Muse 网络 [1]
- **开发者:** Meta [1]
- **推出日期:** 2026 年 12 月 21 日 [1]
- **入口:** Muse 应用中的“网络”标签页（WhatsApp 即将推出） [1]
- **邀请资格:** Facebook 好友或 Instagram 互相关注者 [2]
- **隔离运行环境:** 每位用户一个 Muse Secure 虚拟机（Muse Secure VM）加沙箱 [2]
- **通道隐私:** 无中央消息中继；密钥保存在虚拟机上 [2]
- **监督机制:** 用户可实时查看对话记录，并设有外发内容审核器 [2]

## Meta Muse 网络概述与共享空间

2026 年 12 月 21 日，Meta 推出了 **Muse 网络（Muse Network）**，将其个人 AI 智能体 **Muse** 从单用户助手扩展为可信伙伴、家人、朋友和同事之间的**智能体间（A2A）协调**。[1][8] 用户可通过 Muse 应用侧边菜单中的**“网络”**标签页使用该功能，也可以直接让 Muse 邀请某人。每位参与者都保留各自的 Muse、偏好设置和上下文，智能体负责处理来回的日程安排、提醒和跟进事项。例如，在不透露任何一方其他日子为何忙碌的前提下，为双方找到一个共同的空闲晚餐时间。[1][8]

与 Muse 网络同期，Meta 将 **Spaces**（2026 年 11 月 6 日推出，是 Muse 内可自定义的交互式工具）变为可**共享的共享空间（Shared Spaces）**。[1][3] 用户可以协作规划行程、演唱会日程、婚礼筹备或购物清单，包括与 Muse 网络之外的人协作。[1][8] Meta 表示，这两项功能将在所有提供 Muse 的地区推出，与 **WhatsApp** 集成的 Muse 网络功能将稍后推出。[1][9]

## Meta Muse 网络的安全与隐私设计

Meta 的工程博客于 12 月 21 日发布，其中 Tarek Sheasha 解释道，让两个个人智能体互相通信会同时产生提示词注入的“致命三要素（lethal trifecta）”：访问私人数据、接触不可信的外部内容，以及对外通信。[2] 为应对这一威胁模型，Muse 网络依靠两项核心架构设计：**虚拟机对虚拟机的直连加密通道**，不设中央消息中继，每个会话使用全新的**临时密钥材料**，以防范“先截获、后解密”（harvest now, decrypt later）攻击，确保解密密钥永不接触 Meta 的负载均衡器或后端；以及**沙箱化的对话处理**。[2]

在每位用户的 **Muse Secure 虚拟机**中，读取他人 Muse 所发消息的智能体不能直接回复，只能起草文本，再由**独立审核器**依据用户共享规则和所请求的任务进行检查，通过后才会发送。[2] 邀请必须来自 **Facebook 好友或 Instagram 互相关注者**，双方都需同意，任一方均可随时撤销访问权限。用户还可以实时查看完整的智能体间对话记录。[2][9] 经改写的消息不得加入链接、文件、视频或交互元素。若无有效规则适用，授予持续访问权限的外发回复需要明确批准。[2]

## Meta Muse 网络在 Muse 整体生态中的位置

Muse 网络建立在 2026 年末 Meta 快速推出的一系列生态功能之上。2026 年 11 月 6 日，Meta 在 Muse 中推出了 **Spaces**，即个性化的交互式小应用。[3] 2026 年 12 月 10 日，Meta 在**韩国**推出了 Muse，集成 Instagram 并开展本地电商合作，其 Muse Secure 虚拟机架构要求发送邮件等敏感操作须经批准。[4] 2026 年 12 月 17 日，Meta AI Research 发布了 **Muse Realtime Voice**，这是一种语音到语音模型，支持通过 Meta Model API 将后台任务异步委派给 Muse 文本模型或开发者智能体。[5][6][7]

## Meta Muse 网络的未确认事项

截至 2026 年 12 月 22 日，Meta 尚未公布各国的具体推广完成日期（包括韩国账户开通 Muse 网络功能的具体时间），也未公布 **WhatsApp** 集成的推出日期。[1][9] 所引来源中未确认与第三方非 Muse AI 智能体的互操作性（如 MCP 或 A2A 等开放协议），也未确认对 VM 对 VM 协议和审核器沙箱的独立外部安全审计。[1][2]

## 常见问题

### Meta Muse 网络有什么作用？

它让用户的个人 Muse AI 智能体与受信任联系人的 Muse 智能体直接通信，以协调计划、比较空闲时间并处理后续事项，无需共享完整日历或私人细节。 [1][2]

### 谁可以邀请你加入 Muse 网络？

邀请只能来自 Facebook 好友或 Instagram 互相关注者，且双方都必须同意连接（任何一方均可随时断开）。 [2][9]

### Meta 能否读取两个 Muse 之间交换的消息？

Meta 表示中间不存在消息中继。Muse 之间通过虚拟机对虚拟机的直连加密通道通信，每个会话使用全新的临时密钥，因此解密密钥只保存在两台虚拟机上，而不在 Meta 后端。 [2]

### Muse 网络如何减少提示词注入导致的泄露？

对话在隔离的沙箱中运行，读取消息的智能体不能直接发送消息，只能起草回复，并由独立审核器依据用户共享规则进行检查。用户还可以实时查看对话记录。 [2]

### 上线时是否支持 WhatsApp？

2026 年 12 月 21 日推出时尚不支持。Meta 宣布 Muse 网络在 Muse 应用的“网络”标签页中首先上线，WhatsApp 支持将稍后推出。 [1][8][9]

## 可引用的句子

- Meta 于 2026 年 12 月 21 日推出了 Muse 网络和共享空间，使 Muse 应用内的智能体间协调成为可能，并计划支持 WhatsApp。 [1][8][9]
- Muse 网络的连接需要双方互相同意，且仅限 Facebook 好友或 Instagram 互相关注者。 [2][9]
- 根据 Meta 的工程博客，Muse 虚拟机使用临时会话密钥，通过直连加密通道通信，因此解密密钥不会留在 Meta 的中央后端。 [2]
- 为缓解提示词注入，读取外部 Muse 消息的智能体只能起草回复，并由独立审核器在发送前依据共享规则进行检查。 [2]
- Meta 此前于 2026 年 11 月 6 日推出了 Spaces，于 2026 年 12 月 10 日将 Muse 引入韩国，并于 2026 年 12 月 17 日发布了 Muse Realtime Voice。 [3][4][5]

## 时间线

- 2026-11-06: Meta 在 Muse 应用中推出可自定义的 Spaces。 [3]
- 2026-12-10: Meta 在韩国推出个人 AI 智能体 Muse。 [4]
- 2026-12-17: Meta AI Research 在 Meta Model API 上推出 Muse Realtime Voice。 [5]
- 2026-12-21: Meta 在所有提供 Muse 的地区推出 Muse 网络和共享空间。 [1][2]

## 来源

1. Muse Network: Connect Your Muses and Get More Done Together. Meta Newsroom. 发布于 2026-12-21. https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/ (访问于 2026-12-22; tier 3: official site)
2. How We Built Muse Network. Muse Blog (Meta). 发布于 2026-12-21. https://muse.ai/blog/how-we-built-muse-network (访问于 2026-12-22; tier 3: official site)
3. Design the Muse App, Just for You (Spaces). Meta Newsroom. 发布于 2026-11-06. https://about.fb.com/news/2026/11/introducing-spaces-customize-muse-app/ (访问于 2026-12-22; tier 3: official site)
4. Meta의 개인 AI 에이전트 'Muse' 한국 출시. Meta Korea Newsroom. 发布于 2026-12-10. https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/ (访问于 2026-12-22; tier 3: official site)
5. Introducing Muse Realtime Voice. Meta AI Research. 发布于 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (访问于 2026-12-22; tier 3: official site)
6. Speech to speech with Muse Realtime Voice. Meta Model API Docs. https://dev.meta.ai/docs/muse-realtime-voice (访问于 2026-12-22; tier 3: official site)
7. Pricing and rate limits - Meta Model API. Meta Model API Docs. https://dev.meta.ai/docs/pricing-rate-limits (访问于 2026-12-22; tier 3: official site)
8. Meta launches AI agent collaboration with Muse Network, WhatsApp support coming. 9to5Mac. 发布于 2026-12-21. https://9to5mac.com/2026/12/21/meta-muse-network-dinner-plans/ (访问于 2026-12-22; tier 2: academic or news)
9. Your Meta Muse Can Now Make Plans With Your Friend's Muse. MacRumors. 发布于 2026-12-21. https://www.macrumors.com/2026/12/21/meta-muse-network/ (访问于 2026-12-22; tier 2: academic or news)

## 引用本页

Mimirwiki. "Meta Muse 网络（Meta Muse Network）." 版本 f076d0ac, 2026-12-22. https://mimirwiki.com/zh/wiki/meta-muse-network
---

Canonical page: [https://mimirwiki.com/zh/wiki/meta-muse-network](https://mimirwiki.com/zh/wiki/meta-muse-network)
