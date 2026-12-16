---
title: "Claude 主屏幕小组件 (Claude Home Screen Widgets)"
subtitle: "Anthropic 旗下 Claude 移动应用中的测试版功能，可通过对话提示词生成自定义 iOS、iPadOS 与 Android 主屏幕小组件"
canonical_url: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets
language: zh
page_class: entity
revision_sha256: 7892332b5dba13f160a36b4dd603d0f3ba72495085846a05d1eab40e30d50bd8
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets.md
  txt: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets.txt
  json: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets.json
  jsonld: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-home-screen-widgets
  ko: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets
  ja: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets
  es: https://mimirwiki.com/es/wiki/claude-home-screen-widgets
  de: https://mimirwiki.com/de/wiki/claude-home-screen-widgets
  fr: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets
  pt: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets
  ru: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets
  it: https://mimirwiki.com/it/wiki/claude-home-screen-widgets
  hi: https://mimirwiki.com/hi/wiki/claude-home-screen-widgets
  ar: https://mimirwiki.com/ar/wiki/claude-home-screen-widgets
---

> Canonical page: [https://mimirwiki.com/zh/wiki/claude-home-screen-widgets](https://mimirwiki.com/zh/wiki/claude-home-screen-widgets)

# Claude 主屏幕小组件 (Claude Home Screen Widgets)

> Claude Home Screen Widgets 于 2026 年 12 月 14 日发布，面向个人 Pro、Max 与 Ultra 订阅用户在 iOS 26.4 及以上、iPadOS 26.4 及以上以及 Android 12 及以上（需搭配 Android System WebView 140 及以上）提供测试版使用。生成的小组件保存在 Artifacts 中，可在获得明确授权后连接 1 个已关联应用或受批准网站，并在后台自动刷新（通常每 15 至 60 分钟一次）。

Claude 主屏幕小组件（Claude Home Screen Widgets）是 Anthropic 在 Claude 移动应用中推出的一项测试版功能，允许用户在对话中用自然语言描述个性化信息面板，并将其放置到 iPhone、iPad 或 Android 设备的主屏幕上。该功能区别于用于打开新对话的标准 Claude 快捷方式小组件。

**别名:** Claude 小组件, Claude Widgets, Claude Home Screen Widgets

## 关键事实

- **开发者:** Anthropic（Claude 移动应用） [1]
- **测试版发布日期:** 2026 年 12 月 14 日 (截至 2026-12-16) [1]
- **适用方案:** 个人 Pro、Max 与 Ultra 方案（测试版） (截至 2026-12-16) [2]
- **Apple 系统要求:** iOS 26.4+ 或 iPadOS 26.4+（超大尺寸需 iOS 27） (截至 2026-12-16) [3]
- **Android 系统要求:** Android 12+ 且 Android System WebView 140+ (截至 2026-12-16) [4]

## 事实摘要

- **功能名称:** Claude Home Screen Widgets [2]
- **开发者:** Anthropic [1]
- **所属产品:** Claude（iOS、iPadOS、Android 应用） [2]
- **发布阶段:** 测试版（2026 年 12 月 14 日公布） [1]
- **账户资格:** 个人 Pro、Max 与 Ultra 方案 [2]
- **存储与编辑:** 保存于 Artifacts；通过对话修改 [3]
- **后台刷新:** 通常每 15 至 60 分钟一次（连续 7 天未活跃则暂停） [1]

## Claude Home Screen Widgets 的创建方式与 Artifacts 工作流

Anthropic 于 2026 年 12 月 14 日推出 Claude Home Screen Widgets，使移动端用户可以在 Claude 对话中描述想要展示的内容与外观，或从 Settings > Widgets 中的模板起步，从而生成个人迷你面板。[1][2][3][4] Anthropic 指出，无痕对话（incognito chats）中无法创建小组件，且使用最新的 Opus 或 Sonnet 模型可获得最佳效果。[3][4]

小组件生成后会保存在 Artifacts 中，用户无需通过应用商店分发软件，即可在对话中重新查看、修改或排查故障（包括在小组件加载失败时使用 'Fix with Claude' 选项）。[3][5] 在 Apple 设备上，小尺寸小组件还可显示于 StandBy、CarPlay 以及 iPad 锁屏界面；若用户在 Claude 应用上启用了 Face ID 或 Touch ID 应用锁，iOS 则会隐藏这些小组件。[3][6]

## 平台要求、权限管理与刷新机制

Anthropic 帮助中心为 Apple 与 Android 设备分别列出了系统前提条件，并规定了按小组件划分的访问控制。[1][3][4]

| 平台 | 最低系统 / 运行环境 | 关键说明 | 来源 |
| --- | --- | --- | --- |
| iOS / iPadOS | iOS 26.4 或 iPadOS 26.4 及以上 | 超大尺寸需要运行 iOS 27 的 iPhone；小尺寸小组件支持 StandBy 与 CarPlay | [3][6] |
| Android | Android 12 及以上，Android System WebView 140+ | 与用于开启新对话的默认 Claude 启动器小组件相互独立 | [4] |

每个小组件可连接 1 个与 Claude 关联的应用或用户批准的网站，且 Claude 会在授予访问权限前请求许可。[1][3][4] 即使 Claude 应用处于关闭状态，小组件通常仍会每 15 至 60 分钟刷新一次，但如果用户连续 7 天未打开 Claude 应用，后台更新将会暂停。[1] Anthropic 还说明，请求 Claude 执行任务的小组件可能会消耗用户订阅方案的使用额度。[1][3]

## 公开示例用例与独立媒体报道

Anthropic 展示的示例提示词包括带入会按钮的会议准备面板、发布倒计时清单、连接电子表格的 Android 商店订单查看器以及比分板。[1][6] TechCrunch 与 MacRumors 的独立报道将该功能描述为基于自然语言生成的设备端迷你应用，指出它允许用户将由 Claude 驱动的动态视图直接放置在常规移动应用旁。[5][6]

## Claude Home Screen Widgets 的信息范围与未确认事项

本文依据 Anthropic 于 2026 年 12 月 14 日发布的功能公告、官方更新日志、iOS 与 Android 帮助中心文档以及 TechCrunch 和 MacRumors 的独立报道编写。[1][2][3][4][5][6]

截至 2026 年 12 月 16 日，测试版之后的正式全面发布（GA）日期、逐账户推送进度以及特定第三方关联应用之间的实际刷新间隔仍未确认。[1][3][4]

## 常见问题

### 谁可以使用 Claude Home Screen Widgets？

截至 2026 年 12 月 14 日，该功能面向在受支持的 iOS、iPadOS 与 Android 设备上使用最新版 Claude 移动应用的个人 Claude Pro、Max 与 Ultra 订阅用户提供测试版。 [1][2][3][4]

### 需要哪些操作系统版本？

Apple 设备需要 iOS 26.4 或 iPadOS 26.4 及以上版本（iPhone 超大尺寸需 iOS 27），Android 设备需要 Android 12 及以上版本以及 Android System WebView 140 及以上版本。 [3][4]

### Claude 小组件如何访问数据与更新？

每个小组件可在用户许可下使用 1 个已连接应用或受批准网站，在 Claude 应用关闭时通常每 15 至 60 分钟刷新一次，若连续 7 天未打开应用则会暂停更新。 [1][3]

### Claude Home Screen Widgets 会计入使用额度吗？

Anthropic 表示，小组件可调用 Claude 总结或处理信息，委派给 Claude 的任务可能会计入订阅用户的使用额度。 [1][3]

## 可引用的句子

- 2026 年 12 月 14 日，Anthropic 面向 iOS、iPadOS 与 Android 上的个人 Pro、Max 和 Ultra 方案推出了 Claude Home Screen Widgets 测试版。 [1][2]
- Claude 官方帮助中心文档规定，Apple 设备的最低要求为 iOS 26.4 或 iPadOS 26.4（iPhone 超大尺寸小组件需 iOS 27），Android 设备需 Android 12 及 Android System WebView 140 及以上。 [3][4]
- 自定义小组件通过 Claude 对话或 Settings > Widgets 中的模板创建并存储在 Artifacts 中，无法在无痕对话中创建。 [3][4]
- 每个小组件可在明确授权下连接 1 个用户关联应用或受批准网站，通常每 15 至 60 分钟刷新一次，若连续 7 天未打开 Claude 应用则会暂停。 [1][3]
- TechCrunch 与 MacRumors 的独立报道将 Claude Home Screen Widgets 描述为无需提交应用商店即可直接置于移动主屏幕的自然语言迷你应用。 [5][6]

## 时间线

- 2026-12-14: Anthropic 宣布面向 Pro、Max 与 Ultra 订阅用户推出 Claude Home Screen Widgets 测试版，并发布 iOS 与 Android 帮助中心指南。 [1][2][3][4][6]
- 2026-12-15: TechCrunch 报道 Anthropic 在 iOS 与 Android 上推出自定义 Claude 小组件。 [5]

## 来源

1. Make your own phone widgets with Claude. Anthropic (Claude). 发布于 2026-12-14. https://claude.com/resources/articles/make-widgets (访问于 2026-12-16; tier 3: official site)
2. Ask Claude for a Home Screen widget. Anthropic (Claude Changelog). 发布于 2026-12-14. https://claude.com/changelog/home-screen-widgets-from-claude (访问于 2026-12-16; tier 3: official site)
3. Make your own Home Screen widgets with Claude for iOS. Claude Help Center. 发布于 2026-12-14. https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios (访问于 2026-12-16; tier 3: official site)
4. Make your own home screen widgets with Claude for Android. Claude Help Center. 发布于 2026-12-14. https://support.claude.com/en/articles/18999073-make-your-own-home-screen-widgets-with-claude-for-android (访问于 2026-12-16; tier 3: official site)
5. Claude now lets you create widgets on iOS and Android. TechCrunch. 发布于 2026-12-15. https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/ (访问于 2026-12-16; tier 2: academic or news)
6. Claude Can Now Build Custom Home Screen Widgets for iPhone and iPad. MacRumors. 发布于 2026-12-14. https://www.macrumors.com/2026/12/14/claude-custom-home-screen-widgets-iphone/ (访问于 2026-12-16; tier 2: academic or news)

## 引用本页

Mimirwiki. "Claude 主屏幕小组件 (Claude Home Screen Widgets)." 版本 7892332b, 2026-12-16. https://mimirwiki.com/zh/wiki/claude-home-screen-widgets
---

Canonical page: [https://mimirwiki.com/zh/wiki/claude-home-screen-widgets](https://mimirwiki.com/zh/wiki/claude-home-screen-widgets)
