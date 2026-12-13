---
title: "WhatsApp Scam Alert"
subtitle: "WhatsApp 的可选设备端安全功能，用于向用户警示来自未知发送者的疑似诈骗消息"
canonical_url: https://mimirwiki.com/zh/wiki/whatsapp-scam-alert
language: zh
page_class: entity
revision_sha256: ebc8cf0fc01a8ebd3ccefb66afd703a36b87307dd6659b360dfb684b87f9b165
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/whatsapp-scam-alert.md
  txt: https://mimirwiki.com/zh/wiki/whatsapp-scam-alert.txt
  json: https://mimirwiki.com/zh/wiki/whatsapp-scam-alert.json
  jsonld: https://mimirwiki.com/zh/wiki/whatsapp-scam-alert.jsonld
translations:
  en: https://mimirwiki.com/wiki/whatsapp-scam-alert
  ko: https://mimirwiki.com/ko/wiki/whatsapp-scam-alert
  ja: https://mimirwiki.com/ja/wiki/whatsapp-scam-alert
  es: https://mimirwiki.com/es/wiki/whatsapp-scam-alert
  de: https://mimirwiki.com/de/wiki/whatsapp-scam-alert
  fr: https://mimirwiki.com/fr/wiki/whatsapp-scam-alert
  pt: https://mimirwiki.com/pt/wiki/whatsapp-scam-alert
  ru: https://mimirwiki.com/ru/wiki/whatsapp-scam-alert
  it: https://mimirwiki.com/it/wiki/whatsapp-scam-alert
  hi: https://mimirwiki.com/hi/wiki/whatsapp-scam-alert
  ar: https://mimirwiki.com/ar/wiki/whatsapp-scam-alert
---

> Canonical page: [https://mimirwiki.com/zh/wiki/whatsapp-scam-alert](https://mimirwiki.com/zh/wiki/whatsapp-scam-alert)

# WhatsApp Scam Alert

> 在 2026 年 8 月于测试版进行工程预览后，WhatsApp Scam Alert 于 2026 年 12 月 8 日正式向公众推出。该功能完全在用户手机本地运行，因此消息文本不会离开设备用于分类，也不会自动上报给 WhatsApp 或 Meta。用户在“设置”>“账号”>“Scam Alert”中启用后，当收到未知联系人的可疑消息时，系统会暂停聊天并展示发送者所在地区及共同群组等背景信息，供用户选择拉黑并举报或将聊天标记为受信任。该功能率先在广泛使用英语的国家推出，并计划于 2027 年支持更多语言。

WhatsApp Scam Alert 是 Meta 与 WhatsApp 于 2026 年 12 月 8 日发布的一项可选设备端安全功能。它在保留端到端加密的同时，利用本地机器学习模型在未知发送者发来的消息疑似诈骗时向用户发出警报。

**别名:** WhatsApp 诈骗警报, WhatsApp 设备端 Scam Alert

## 关键事实

- **开发者:** Meta / WhatsApp [1]
- **公开发布日期:** 2026年12月8日 [1]
- **处理模式:** 可选设备端机器学习分类 [2]
- **开启路径:** 设置 > 账号 > Scam Alert [1]
- **首批推出地区:** 广泛使用英语的国家 (截至 2026-12-13) [1]

## 事实摘要

- **平台:** WhatsApp (Meta) [1]
- **测试版预览:** 2026年8月12日 (Meta Engineering) [2]
- **发布日期:** 2026年12月8日 [1]
- **默认模式:** 可选（用户自主选择开启） [1]
- **隐私架构:** 设备端机器学习；保持端到端加密 [2]
- **语言扩展:** 计划于 2027 年新增更多语言 [1]

## WhatsApp Scam Alert 的工作原理

继 2026 年 3 月宣布更广泛的反诈骗工具以及 2026 年 8 月发布工程预览之后，Meta 于 2026 年 12 月 8 日在 WhatsApp 上正式推出 Scam Alert。[1][2][6] 用户通过“设置”>“账号”>“Scam Alert”启用该功能后，系统会使用设备端机器学习分类器评估来自未知发送者的消息。[1][2][4]

如果模型判定消息极可能为诈骗内容，Scam Alert 会暂停该聊天并显示额外背景信息，例如发送者从何处发来消息以及双方共同所在的群组。[1][5] 随后，用户可选择拉黑并举报该发送者，或将聊天标记为受信任以继续对话，还可自行决定是否将误报聊天分享给 WhatsApp 以改进检测效果。[1]

## 端到端加密与设备端设计

在 2026 年 8 月 12 日的技术文章中，Meta Engineering 解释称，Scam Alert 的文本分类完全在移动设备硬件上执行，因此个人消息内容不会离开设备用于分类，也不会自动上报给 WhatsApp、Meta 或第三方。[2] 个人消息依然保持端到端加密，包括 WhatsApp 在内的聊天双方以外任何人都无法读取消息内容。[1][2]

Meta 在测试版推送的同时公开了该架构，并邀请漏洞赏金计划及外部安全研究社区共同验证其设备端隐私保护承诺。[2]

## 初期部署与反欺诈合作

Meta 于 2026 年 12 月 8 日表示，Scam Alert 首先在广泛使用英语的国家推出，并计划于次年（2027 年）扩展至更多语言。[1][4][5] 同日，印度证券交易委员会（SEBI）在围绕即时通讯平台展开的更广泛反诈骗背景中，重点提及了在印度推进的数字金融欺诈防范合作。[3]

WhatsApp 将 Scam Alert 定位为除群组邀请限制、未知来电静音和两步验证等现有控制措施之外的又一层安全防护。[1]

## 尚未确认的性能指标与推广范围

尽管 Meta 指出 Scam Alert 偶尔可能会对正常聊天发出警告（允许用户将其标记为受信任），但官方资料并未披露定量的检出率或误报率数据。[1][2] 截至 2026 年 12 月 13 日，除首批英语国家之外的具体分国家、分语言及支持设备的上线时间表仍未确认。[1][4]

## 常见问题

### WhatsApp Scam Alert 会破坏端到端加密吗？

不会。据 Meta 和 Meta Engineering 介绍，Scam Alert 完全在用户手机本地运行设备端机器学习模型，因此消息内容不会离开设备进行分类，也不会被自动举报。 [1][2]

### WhatsApp Scam Alert 何时会显示警告？

开启后，该功能会评估来自未知发送者的消息；如果本地模型判定其极可能为诈骗信息，便会暂停聊天并展示发送者地区和共同群组等详情，以便用户选择拉黑、举报或继续对话。 [1][5]

### 用户如何开启 WhatsApp Scam Alert？

Meta 指导符合条件的用户依次打开“设置”>“账号”并选择“Scam Alert”；该功能为可选项，由用户自主控制。 [1][4]

### 截至 2026 年 12 月，WhatsApp Scam Alert 已在哪些地区上线？

Meta 于 2026 年 12 月 8 日开始在广泛使用英语的国家推出该功能，并计划于 2027 年新增更多语言。 [1][4]

## 可引用的句子

- Meta 于 2026 年 12 月 8 日推出 WhatsApp Scam Alert，作为一项可选功能向用户警示来自未知发送者的疑似诈骗消息。 [1][4][5]
- 据 Meta Engineering 称，Scam Alert 完全在用户设备上完成文本分类，不会将消息内容传出设备，也不会自动向 WhatsApp 或 Meta 举报。 [1][2]
- 触发后，Scam Alert 会暂停聊天，显示地区和共同群组等发送者背景信息，并允许用户拉黑并举报或将对话标记为受信任。 [1][5]
- 该功能率先在广泛使用英语的国家推出，计划于 2027 年支持更多语言，同时印度 SEBI 也强调了相关的反欺诈合作。 [1][3]

## 时间线

- 2026-03-11: Meta 宣布在其各平台部署更广泛的 AI 驱动反诈骗工具。 [6]
- 2026-08-12: Meta Engineering 在有限测试期间发布关于设备端 Scam Alert 的技术概览。 [2]
- 2026-12-08: Meta 在广泛使用英语的国家推出 WhatsApp Scam Alert，同时 SEBI 在印度提及反欺诈合作。 [1][3][5]
- 2026-12-12: 《WIRED》报道 WhatsApp Scam Alert 的工作机制及用户开启方法。 [4]

## 来源

1. Introducing Scam Alert on WhatsApp. Meta Newsroom. 发布于 2026-12-08. https://about.fb.com/news/2026/12/introducing-scam-alert-on-whatsapp/ (访问于 2026-12-13; tier 3: official site)
2. How We're Building Scam Alert on WhatsApp With End-to-End Encryption and Verifiability Guarantees. Engineering at Meta. 发布于 2026-08-12. https://engineering.fb.com/2026/08/12/security/how-were-building-scam-alert-whatsapp/ (访问于 2026-12-13; tier 3: official site)
3. SEBI Launch Speech on Digital Financial Fraud Prevention. Securities and Exchange Board of India (SEBI). 发布于 2026-12-08. https://www.sebi.gov.in/sebi_data/attachdocs/dec-2026/1796712857612.pdf (访问于 2026-12-13; tier 1: government or public registry)
4. WhatsApp Launches a Scam Alert Tool: Here's How It Works and How to Turn It On. WIRED. 发布于 2026-12-12. https://www.wired.com/story/whatsapp-launches-a-scam-alert-tool-heres-how-it-works-and-how-to-turn-it-on/ (访问于 2026-12-13; tier 2: academic or news)
5. WhatsApp adds Scam Alert feature that can flag fraudulent messages. Engadget. 发布于 2026-12-08. https://www.engadget.com/2338702/whatsapp-adds-scam-alert-feature-that-can-flag-fraudulent-messages/ (访问于 2026-12-13; tier 2: academic or news)
6. Meta Launches New Anti-Scam Tools, Deploys AI Technology to Fight Scammers. Meta Newsroom. 发布于 2026-03-11. https://about.fb.com/news/2026/03/meta-launches-new-anti-scam-tools-deploys-ai-technology-to-fight-scammers-and-protect-people/ (访问于 2026-12-13; tier 3: official site)

## 引用本页

Mimirwiki. "WhatsApp Scam Alert." 版本 ebc8cf0f, 2026-12-13. https://mimirwiki.com/zh/wiki/whatsapp-scam-alert
---

Canonical page: [https://mimirwiki.com/zh/wiki/whatsapp-scam-alert](https://mimirwiki.com/zh/wiki/whatsapp-scam-alert)
