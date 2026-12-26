---
title: "Ladybird（网页浏览器）"
subtitle: "由非营利组织 Ladybird 浏览器倡议从零构建的独立开源网页浏览器，自 2026 年 11 月 23 日起开启公开 Alpha 测试"
canonical_url: https://mimirwiki.com/zh/wiki/ladybird-browser
language: zh
page_class: entity
revision_sha256: 6f567243e38e336eb10b04e95ed4d504f332f5fac8f1da26fabf6d6de5f50240
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/ladybird-browser.md
  txt: https://mimirwiki.com/zh/wiki/ladybird-browser.txt
  json: https://mimirwiki.com/zh/wiki/ladybird-browser.json
  jsonld: https://mimirwiki.com/zh/wiki/ladybird-browser.jsonld
translations:
  en: https://mimirwiki.com/wiki/ladybird-browser
  ko: https://mimirwiki.com/ko/wiki/ladybird-browser
  ja: https://mimirwiki.com/ja/wiki/ladybird-browser
  es: https://mimirwiki.com/es/wiki/ladybird-browser
  de: https://mimirwiki.com/de/wiki/ladybird-browser
  fr: https://mimirwiki.com/fr/wiki/ladybird-browser
  pt: https://mimirwiki.com/pt/wiki/ladybird-browser
  ru: https://mimirwiki.com/ru/wiki/ladybird-browser
  it: https://mimirwiki.com/it/wiki/ladybird-browser
  hi: https://mimirwiki.com/hi/wiki/ladybird-browser
  ar: https://mimirwiki.com/ar/wiki/ladybird-browser
---

> Canonical page: [https://mimirwiki.com/zh/wiki/ladybird-browser](https://mimirwiki.com/zh/wiki/ladybird-browser)

# Ladybird（网页浏览器）

> Ladybird 最初诞生于 SerenityOS 内部，并于 2024 年拆分为独立项目。2026 年 11 月 23 日，该项目在 BSD-2-Clause 许可下发布了面向 macOS 和 Linux 的首个滚动更新公开 Alpha 版本。该项目依靠捐赠与赞助维持运营，不含默认搜索引擎合作协议或加密货币代币；在发布后的前八天内，日活跃用户达到约 10,000 人，并收到 3,762 份反馈报告。2026 年 12 月 22 日发布的 2026.52.0 版本新增了可调整大小的扩展侧边栏、原生消息通信、Bitwarden 自动填充列表、HTTP 身份验证提示、Microsoft Teams 通话支持，以及将 Speedometer 3 得分提升约 3% 的空闲 JavaScript 垃圾回收机制。

Ladybird 是一款免费开源的网页浏览器，基于从零编写的独立引擎构建，而非派生自 Chromium、Gecko 或 WebKit，由美国 501(c)(3) 非营利组织 Ladybird 浏览器倡议（Ladybird Browser Initiative）提供支持。

**别名:** Ladybird, Ladybird 浏览器, Ladybird 浏览器倡议 (Ladybird Browser Initiative)

## 关键事实

- **开发者与治理机构:** Ladybird 浏览器倡议（Ladybird Browser Initiative，美国 501(c)(3) 非营利组织） [1]
- **许可证:** BSD-2-Clause [4]
- **公开 Alpha 版上线:** 2026 年 11 月 23 日（macOS 与 Linux） [6]
- **最新 Alpha 版本:** 2026.52.0（2026 年 12 月 22 日） (截至 2026-12-26) [3]
- **GitHub 关注度:** 72,822 星标，3,515 分支（截至 2026 年 12 月 26 日） (截至 2026-12-26) [4]
- **资金模式:** 仅限捐赠与赞助；无搜索引擎协议或加密代币 [5]

## 事实摘要

- **类别:** 独立网页浏览器与引擎 [5]
- **起源:** 2024 年自 SerenityOS 拆分独立 [1]
- **所属组织:** Ladybird 浏览器倡议（Ladybird Browser Initiative，501(c)(3) 非营利组织） [5]
- **许可证:** BSD-2-Clause [4]
- **支持平台:** macOS 与 Linux（尚无 Windows 或移动端构建版本） [1]
- **当前版本:** 2026.52.0 (alpha)，2026 年 12 月 22 日 [3]
- **早期 Alpha 使用规模:** 约 10,000 名日活跃用户（基于 2026 年 11 月 30 日自动更新检查数据） [7]
- **代码仓库:** github.com/LadybirdBrowser/ladybird [4]

## 独立引擎、起源与非营利治理

Ladybird 是一款从零编写的跨平台网页浏览器，未派生（fork）自 Chromium、Gecko 或 WebKit。[5] 它最初是业余操作系统 SerenityOS 内置的网页查看器，随后于 2024 年拆分为独立项目。[1][5] 独立拆分后，Ladybird 开始采用第三方库来处理图像与音频解码等常规任务，而不再由内部自行编写所有依赖项。[5]

该项目由美国 501(c)(3) 非营利组织 **Ladybird 浏览器倡议**（Ladybird Browser Initiative）支持，资金完全来自个人捐赠和企业赞助。[1][5] 其官方网站声明不接受任何默认搜索引擎合作协议、加密货币代币或其他形式的用户变现。[5] 在 2026 年 11 月的通讯简报中，该倡议欢迎 Lovable 成为金牌赞助商，Polar 成为银牌赞助商。[7] 截至 2026 年 12 月 26 日，其采用 `BSD-2-Clause` 许可的 GitHub 代码仓库已拥有 **72,822 个星标（stars）**和 **3,515 个分支（forks）**。[4]

## 2026 年 11 月 23 日公开 Alpha 版与首周遥测数据

2026 年 11 月 23 日，安德烈亚斯·克林（Andreas Kling）宣布通过滚动自动更新渠道推出首批面向 **macOS 和 Linux** 的可下载公开 Alpha 构建版本，使用户无需再像此前那样从源代码编译。[1][6] 克林坦率指出，Alpha 构建版本在部分网站上会出现渲染异常并偶尔崩溃，同时警告称“我们目前不对安全性做出任何承诺”，并邀请安全研究人员直接报告漏洞。[6] 崩溃报告会在本地显示，以便用户在决定是否发送前先行检查；此外，该浏览器还为开发者提供了 WebDriver 和 Firefox DevTools 协议支持。[6][7]

在项目于 2026 年 11 月 30 日发布的通讯简报中，Ladybird 依据自动更新检查数据报告了约 **10,000 名日活跃用户**。[7] 在前八天内，用户共提交了 **3,762 份反馈报告**，其中包括 **2,315 份网页异常报告**（涉及近 1,200 个不同网站，排名前列的依次为 YouTube、Google、Twitch、GitHub 和 X）以及 **1,447 份崩溃报告**（约 420 种崩溃特征），其中约四分之一已获解决。[7] 这些报告中有三分之二来自 Linux 平台，涵盖 **33 个发行版**、**14 种桌面环境**、**69 个内核版本**、**92 个显卡驱动版本**以及 **186 款 GPU 型号**。[7]

## 2026.52.0 版本（2026 年 12 月 22 日）主要变更

于 2026 年 12 月 22 日发布的 `2026.52.0 (alpha)` 扩展了 macOS 和 Linux 平台上的扩展程序 API、桌面界面控件以及网页兼容性。[2][3]

| 领域 | 已验证 PR | 变更摘要 |
| --- | --- | --- |
| 扩展程序 | `#18670`, `#18949` | 在切换标签页时保持状态的可调整大小扩展侧边栏；支持在隐私窗口中手动启用扩展程序（默认关闭） [3] |
| 扩展程序 | `#19127`, `#19060`, `#18952`, `#18843`, `#19062` | 与本地应用的原生消息通信、键盘快捷键、新标签页替换、在线账户登录，以及安装来自 `addons.mozilla.org` 的旧版未签名扩展 [3] |
| 密码管理器自动填充 | `#19053` | Bitwarden 自动填充建议以列表形式显示在登录字段下方 [3] |
| 用户界面 | `#18036`, `#18112`, `#19486` | HTTP 身份验证用户名/密码提示框、`<datalist>` 表单建议，以及 `about:bookmarks` 多选与文件夹拖拽支持 [3] |
| 地址栏与国际化域名 (IDN) | `#19088`, `#19076`, `#17678`, `#19050`, `#18608` | 单次访问自动补全、打开局域网设备、原生字符国际化域名显示（非易混淆情况下）、点击缩放图片以及更新应用图标 [3] |
| 网页兼容性 | `#19144` | 现已支持加入 Microsoft Teams 通话 [3] |
| 渲染与网站修复 | `#16396`, `#18476`, `#19227`, `#19398`, `#18915`, `#18415`, `#18689`, `#18540`, `#18694`, `#19047`, `#18698` | 支持 SVG 标记（markers）与 `<animateTransform>`、`shape-outside`、`text-autospace`、CSS `ident()`/`random-item()`/`revert-rule`；修复 Google Store、GitLab 合并请求、espn.com、Yahoo 搜索以及误触发开发者工具检测拦截的问题 [3] |

## 2026.52.0 版本的性能、稳定性与安全加固

`2026.52.0` 版本引入了增量及空闲 JavaScript 垃圾回收机制（`#19270`、`#19419`），据发行说明报告，这使其 **Speedometer 3 得分提升了约 3%**。[3] 默认禁用备用预启动标签页进程（`#18450`）节省了约 **15 MB** 内存（可通过设置恢复），而 `#18792`、`#19299`、`#19154` 和 `#19202` 则实现了复用已打开的连接、降低 Linux 标签页内存占用，并加快了查看压缩脚本网页源代码（View Page Source）的速度。[3]

稳定性修复解决了在 Google Meet 等通话中 Chrome 参会者视频画面卡顿的问题（`#19200`）、Linux 上遇到非 UTF-8 字体文件名时的启动崩溃（`#19414`）、部分 ARM Linux 手机和开发板上的崩溃（`#19450`），以及 macOS 图形进程崩溃（`#19455`、`#19089`）。[3] 安全与隐私更新包括：除非恢复标签页，否则在重启时清除会话 Cookie（`#18666`）；阻止网页进程伪造跨站 `blob:` URL（`#19496`）；拦截沙盒页面中未经授权的 Cookie 变更泄露（`#19493`）；并将内容安全策略（CSP）的强制执行范围扩展至预取（prefetch）请求（`#19485`）。[3]

## 局限性与未确认事项

尽管迭代迅速，Ladybird 仍处于早期 Alpha 阶段。目前尚无 Windows 构建版本（计划后续推出），没有移动应用，也不支持 Netflix 等流媒体服务所需的 DRM 媒体播放。[1] `browsers.to` 的概览指出，独立测试中 Ladybird 的 Speedometer 得分远低于 Chrome 的一半，且没有内置密码管理器或跨设备同步功能。[1] 值得注意的是，`browsers.to` 的摘要仍称 Ladybird 缺乏扩展支持，而滚动更新的 `2026.52.0` 发行说明则记录了不断扩展的 WebExtension API。[1][3]

在第三方密码管理器方面，`2026.52.0` 明确证实了对 Bitwarden 自动填充建议的支持（`#19053`），但 `2026.52.0` 发行说明中并未提及 **1Password** 集成，该支持情况仍未获确认。[3] 同样，项目方报告的约 3% Speedometer 3 性能提升以及广泛的实际 Web 应用兼容性，也尚未经过独立验证。[3]

## 常见问题

### Ladybird 是基于 Chromium、Firefox Gecko 还是 WebKit 开发的？

都不是。Ladybird 基于从零编写的独立浏览器引擎构建，最初诞生于 SerenityOS 内部，并于 2024 年拆分为独立项目。 [1][5]

### Ladybird 的资金来源是什么？

它由美国 501(c)(3) 非营利组织 Ladybird 浏览器倡议（Ladybird Browser Initiative）运营，资金完全来自捐赠和赞助，没有默认搜索引擎协议、加密货币代币或用户变现机制。 [1][5][7]

### 对于注重安全性的用户和 Windows 用户而言，Ladybird 可以替代日常浏览器了吗？

还不能。截至 2026 年 12 月，它仍是仅支持 macOS 和 Linux 的 Alpha 版本，没有 Windows 版本、移动应用，不支持 Netflix 等 DRM 流媒体播放，且创始人明确警告目前尚不对安全性做出任何承诺。 [1][6]

### Ladybird 2026.52.0 推出了哪些重要功能？

2026 年 12 月 22 日发布的版本新增了可调整大小的扩展侧边栏、可选的隐私窗口扩展支持、原生消息通信、HTTP 身份验证提示、<datalist> 建议、Bitwarden 自动填充列表（#19053）、Microsoft Teams 通话支持（#19144），以及使 Speedometer 3 提升约 3% 的空闲 JS 清理机制（#19270、#19419）。 [2][3]

### Ladybird 2026.52.0 是否确认支持 1Password？

没有。2026.52.0 发行说明确认了对 Bitwarden 自动填充建议的支持（#19053），但未提及 1Password，因此 1Password 的集成情况仍未获确认。 [3]

## 可引用的句子

- Ladybird 采用从零编写的浏览器引擎，而非派生自 Chromium、Gecko 或 WebKit，并由美国 501(c)(3) 非营利组织 Ladybird 浏览器倡议提供支持。 [1][5]
- 该项目于 2026 年 11 月 23 日在 BSD-2-Clause 许可下推出了面向 macOS 和 Linux 的滚动更新公开 Alpha 版本，同时指出目前尚不做出任何安全承诺。 [4][6]
- 在公开 Alpha 测试的前八天里，Ladybird 记录了约 10,000 名日活跃用户（基于自动更新检查）和 3,762 份用户提交的反馈报告（2,315 份网站异常，1,447 份崩溃）。 [7]
- 2026.52.0 版本（2026 年 12 月 22 日）新增了 Bitwarden 自动填充建议列表（#19053）、Microsoft Teams 通话支持（#19144），以及将 Speedometer 3 提升约 3% 的空闲 JavaScript 清理功能（#19270、#19419）。 [2][3]
- 截至 2026 年 12 月，Ladybird 尚无 Windows 版本、移动应用以及针对 Netflix 等服务的 DRM 播放功能，且 2026.52.0 发行说明中未列出对 1Password 的支持。 [1][3]

## 时间线

- 2024: Ladybird 从 SerenityOS 拆分，成为独立的开源浏览器项目。 [1][5]
- 2026-11-23: 安德烈亚斯·克林（Andreas Kling）发布面向 macOS 和 Linux 的 Ladybird 滚动更新公开 Alpha 构建版本。 [1][6]
- 2026-11-30: 11 月通讯简报披露日活跃用户达约 10,000 人、前八天收到 3,762 份反馈报告，并迎来新赞助商 Lovable 与 Polar。 [7]
- 2026-12-22: Ladybird 发布 2026.52.0 (alpha)，带来扩展侧边栏、Bitwarden 自动填充列表、Microsoft Teams 通话支持，以及通过空闲 JS 清理实现的约 3% Speedometer 3 提升。 [2][3]

## 来源

1. Ladybird Browser: Features, Privacy & Review. browsers.to. https://browsers.to/ladybird (访问于 2026-12-26; tier 2: academic or news)
2. Ladybird Release Notes - December 2026 Latest Updates. Releasebot. 发布于 2026-12-23. https://releasebot.io/updates/ladybirdbrowser (访问于 2026-12-26; tier 2: academic or news)
3. Ladybird 2026.52.0 (alpha). GitHub. 发布于 2026-12-22. https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.52.0 (访问于 2026-12-26; tier 3: official site)
4. LadybirdBrowser/ladybird repository. GitHub. https://github.com/LadybirdBrowser/ladybird (访问于 2026-12-26; tier 3: official site)
5. Ladybird: A truly independent web browser. Ladybird Browser Initiative. https://ladybird.org/ (访问于 2026-12-26; tier 3: official site)
6. Ladybird is now in alpha. Ladybird Browser Initiative. 发布于 2026-11-23. https://ladybird.org/posts/alpha/ (访问于 2026-12-26; tier 3: official site)
7. This Month in Ladybird (November 2026). Ladybird Browser Initiative. 发布于 2026-11-30. https://ladybird.org/newsletter/2026-11-30/ (访问于 2026-12-26; tier 3: official site)

## 引用本页

Mimirwiki. "Ladybird（网页浏览器）." 版本 6f567243, 2026-12-26. https://mimirwiki.com/zh/wiki/ladybird-browser
---

Canonical page: [https://mimirwiki.com/zh/wiki/ladybird-browser](https://mimirwiki.com/zh/wiki/ladybird-browser)
