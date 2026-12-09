---
title: "Little Snitch 7"
subtitle: "Objective Development 推出的 macOS 应用防火墙和网络监控工具，新增按需使用的研究助手"
canonical_url: https://mimirwiki.com/zh/wiki/little-snitch-7
language: zh
page_class: entity
revision_sha256: 818b175044d3f66d0fdcf3fb57e79a3bfaa60c48d5dc2f85962a215cadcd4f20
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/little-snitch-7.md
  txt: https://mimirwiki.com/zh/wiki/little-snitch-7.txt
  json: https://mimirwiki.com/zh/wiki/little-snitch-7.json
  jsonld: https://mimirwiki.com/zh/wiki/little-snitch-7.jsonld
translations:
  en: https://mimirwiki.com/wiki/little-snitch-7
  ko: https://mimirwiki.com/ko/wiki/little-snitch-7
  ja: https://mimirwiki.com/ja/wiki/little-snitch-7
  es: https://mimirwiki.com/es/wiki/little-snitch-7
  de: https://mimirwiki.com/de/wiki/little-snitch-7
  fr: https://mimirwiki.com/fr/wiki/little-snitch-7
  pt: https://mimirwiki.com/pt/wiki/little-snitch-7
  ru: https://mimirwiki.com/ru/wiki/little-snitch-7
  it: https://mimirwiki.com/it/wiki/little-snitch-7
  hi: https://mimirwiki.com/hi/wiki/little-snitch-7
  ar: https://mimirwiki.com/ar/wiki/little-snitch-7
---

> Canonical page: [https://mimirwiki.com/zh/wiki/little-snitch-7](https://mimirwiki.com/zh/wiki/little-snitch-7)

# Little Snitch 7

> Little Snitch 7（版本 7.0，构建号 8100）是 Objective Development 于 2026 年 12 月 7 日发布的 macOS 应用防火墙，支持 macOS 15.4 至 27。它在连接警报中加入按需使用的研究助手，通过位于欧盟的代理服务器解释陌生的连接目标，仅在没有缓存时查询 Anthropic。新版还以交互式控制中心取代原有的状态菜单。

Little Snitch 7 是 Objective Development 面向 macOS 开发的应用防火墙和网络监控工具的第七个主要版本，于 2026 年 12 月 7 日发布。它显示应用的网络连接，并允许用户通过自定义规则放行或阻止网络流量。

**别名:** Little Snitch 7.0, Objective Development 的 Little Snitch

## 关键事实

- **开发商:** Objective Development（奥地利） [1]
- **发布日期:** 2026-12-07（版本 7.0，构建号 8100） (截至 2026-12-08) [2]
- **支持的 macOS 版本:** macOS 15.4 至 27（计划支持至 macOS 30） (截至 2026-12-08) [3]
- **安全更新:** 计划提供至 2031 年 12 月底 (截至 2026-12-08) [3]
- **升级政策:** 2026 年 4 月 1 日起购买的许可证可免费升级 (截至 2026-12-08) [3]

## 事实摘要

- **开发商:** Objective Development [1]
- **平台:** macOS（15.4 至 27） [3]
- **最新版本:** 7.0（构建号 8100，2026-12-07） [2]
- **类别:** 应用防火墙与网络监控工具 [1]
- **警报新增功能:** 按需使用的研究助手 [2]
- **替代原界面的功能:** 交互式控制中心 [2]
- **试用与演示:** 30 天全功能试用，可重复使用的 3 小时演示模式 [3]
- **官方页面:** obdev.at/products/littlesnitch [1]

## Little Snitch 7 的发布与兼容性

Objective Development 于 2026 年 12 月 7 日发布 Little Snitch 7（版本 7.0，构建号 8100），接替 Little Snitch 6。[2][6] 它监控 macOS 上的出站和入站网络活动，在应用尝试建立陌生连接时显示连接警报，并允许用户创建长期有效或临时生效的放行和阻止规则。[1][2]

根据 Objective Development 的下载页面，Little Snitch 7.0 可在 macOS 27 Golden Gate 上运行，支持 macOS 15.4 至 27，计划支持至 macOS 30，并计划提供安全更新至 2031 年 12 月底。[3] 自 2026 年 4 月 1 日起购买的许可证包含 Little Snitch 7，此前购买许可证的用户可以付费升级。软件内置 30 天全功能试用，升级或降级时会保留现有规则。[2][3]

## 研究助手与数据传输政策

如果触发连接警报的应用没有由开发者提供的互联网访问策略（Internet Access Policy），Little Snitch 7 会提供一个可选的研究助手（Research Assistant）按钮，快捷键为 `H` 或 `?`。该助手会说明发起连接的进程、该进程可能访问指定服务器的原因，以及阻止连接可能带来的后果。[2][5] 用户仍需另行手动决定是否放行连接，也可以在高级设置中完全禁用研究助手按钮。[5]

根据 Objective Development 于 2026 年 10 月 28 日更新的《研究助手隐私声明》，研究助手不会自动运行，也不会在后台运行。发送前，用户可通过“将传输哪些数据？”预览查看具体会发送的字段。[4][5] 每个请求仅传输单条连接的技术元数据，包括进程名称及代码签名标识符（用于识别冒充行为的代码 ID 和团队 ID）、服务器主机名或 IP 地址、端口、传输层协议、连接方向、发出请求的组件，以及由两个字母组成的语言代码。文件路径、用户名、许可证密钥、设备标识符和网络流量内容均不会发送。[2][4] 请求通过加密连接发送到 Objective Development 位于欧盟的服务器。该服务器仅在没有缓存时查询外部 AI 服务提供商（目前为 Anthropic），因此用户的 Mac 不会直接联系该提供商。[2][4]

## 控制中心与网络过滤更新

Little Snitch 7 以重新开发的交互式控制中心取代早期版本的状态菜单。[2] 用户可在控制中心临时放行最近被阻止的连接（例如恢复停滞的下载）、临时阻止近期活跃的进程、暂停网络过滤五分钟、直接跳转到网络监控器中的某条连接或规则列表中的对应规则，并与实时流量图表交互。[2]

## 评估范围与待确认事项

截至 2026 年 12 月 8 日，尚无公开的独立第三方评估说明研究助手对鲜为人知或新近注册的域名所作解释的准确性，也没有公开的独立评估说明缓存中的服务器说明覆盖了哪些服务器。[2][4]

## 常见问题

### Little Snitch 7 的研究助手会自动发送连接数据吗？

不会。根据 Objective Development 的文档，研究助手不会自动运行，也不会在后台运行。只有在用户主动请求时，它才会发送单条连接的数据，且用户可在发送前查看数据内容。 [2][4][5]

### 研究助手会传输哪些数据？这些数据会发往哪里？

它仅将技术元数据（进程名称及代码签名标识符、主机名或 IP 地址、端口、协议、连接方向、发出请求的组件及语言代码）发送到 Objective Development 位于欧盟的服务器。该服务器仅在没有缓存时查询 Anthropic。传输内容不包括文件路径、用户名、许可证密钥、设备标识符或网络流量内容。 [2][4]

### Little Snitch 7 支持哪些 macOS 版本？

Little Snitch 7.0 支持 macOS 15.4 至 macOS 27 Golden Gate，计划支持至 macOS 30，并计划提供安全更新至 2031 年 12 月底。 [3]

### Little Snitch 7 的控制中心与之前的状态菜单有何区别？

控制中心是重新开发的交互式界面。用户可以临时放行最近被阻止的连接、临时阻止活跃进程、暂停网络过滤五分钟，以及查看实时流量图表或跳转到相应规则。 [2]

## 可引用的句子

- Objective Development 于 2026 年 12 月 7 日发布了适用于 macOS 的 Little Snitch 7.0（构建号 8100）。 [2]
- Little Snitch 7.0 支持 macOS 15.4 至 macOS 27 Golden Gate，计划提供安全更新至 2031 年 12 月底。 [3]
- Little Snitch 7 的研究助手仅在用户主动请求时运行，将连接的技术元数据发送到 Objective Development 位于欧盟的服务器。该服务器仅在没有缓存时查询 Anthropic。 [2][4]
- Objective Development 的隐私声明明确指出，研究助手不会传输文件路径、用户名、许可证密钥、设备标识符或网络流量内容。 [4]
- Little Snitch 7 以交互式控制中心取代原有状态菜单，支持临时放行或阻止操作，并可暂停网络过滤五分钟。 [2]

## 时间线

- 2026-04-01: 自该日起购买的 Little Snitch 许可证包含 Little Snitch 7，无需额外付费。 [2][3]
- 2026-10-28: Objective Development 更新《研究助手隐私声明》，详细说明欧盟代理服务器如何处理请求，以及哪些个人数据不会被传输。 [4]
- 2026-12-07: Objective Development 发布 Little Snitch 7.0（构建号 8100），引入研究助手和重新设计的控制中心。 [2]

## 来源

1. Little Snitch: Network Monitor and Application Firewall for macOS. Objective Development. https://www.obdev.at/products/littlesnitch/index.html (访问于 2026-12-08; tier 3: official site)
2. Release Notes - Little Snitch (7.0, build 8100). Objective Development. 发布于 2026-12-07. https://www.obdev.at/products/littlesnitch/releasenotes.html (访问于 2026-12-08; tier 3: official site)
3. Download Little Snitch 7.0. Objective Development. https://www.obdev.at/products/littlesnitch/download.html (访问于 2026-12-08; tier 3: official site)
4. Objective Development: Research Assistant Privacy Statement. Objective Development. 发布于 2026-10-28. https://www.obdev.at/privacy/research-assistant-privacy-statement.html (访问于 2026-12-08; tier 3: official site)
5. Connection Alert - Research Assistant (Little Snitch 7 Help). Objective Development. https://help.obdev.at/littlesnitch7/alert-research-assistant (访问于 2026-12-08; tier 3: official site)
6. What's new in Little Snitch 6. Objective Development. https://www.obdev.at/products/littlesnitch/whatsnew.html (访问于 2026-12-08; tier 3: official site)

## 引用本页

Mimirwiki. "Little Snitch 7." 版本 818b1750, 2026-12-08. https://mimirwiki.com/zh/wiki/little-snitch-7
---

Canonical page: [https://mimirwiki.com/zh/wiki/little-snitch-7](https://mimirwiki.com/zh/wiki/little-snitch-7)
