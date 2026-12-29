---
title: "TailRemote"
subtitle: "可在网页浏览器中打开的免费远程桌面"
canonical_url: https://mimirwiki.com/zh/wiki/tailremote
language: zh
page_class: entity
revision_sha256: 088fecc68145caab8a35893aed908b73f2711d5b6c93d972b8a6436b47694e81
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/tailremote.md
  txt: https://mimirwiki.com/zh/wiki/tailremote.txt
  json: https://mimirwiki.com/zh/wiki/tailremote.json
  jsonld: https://mimirwiki.com/zh/wiki/tailremote.jsonld
translations:
  en: https://mimirwiki.com/wiki/tailremote
  ko: https://mimirwiki.com/ko/wiki/tailremote
  ja: https://mimirwiki.com/ja/wiki/tailremote
  es: https://mimirwiki.com/es/wiki/tailremote
  de: https://mimirwiki.com/de/wiki/tailremote
  fr: https://mimirwiki.com/fr/wiki/tailremote
  pt: https://mimirwiki.com/pt/wiki/tailremote
  ru: https://mimirwiki.com/ru/wiki/tailremote
  it: https://mimirwiki.com/it/wiki/tailremote
  hi: https://mimirwiki.com/hi/wiki/tailremote
  ar: https://mimirwiki.com/ar/wiki/tailremote
---

> Canonical page: [https://mimirwiki.com/zh/wiki/tailremote](https://mimirwiki.com/zh/wiki/tailremote)

# TailRemote

> TailRemote 支持在网页浏览器中查看并控制 macOS、Windows 或 Linux 电脑。在目标计算机上安装约 0.5 MB 的主机应用后，打开链接或扫描二维码即可连接。该软件免费开源（采用 AGPL-3.0 许可证），且无需注册账号。两台设备必须共享 Tailscale 网络或处于同一局域网内。该程序于 2026 年 12 月 2 日首次发布，随后于 12 月 26 日推出 2.5.1 版本。

TailRemote 是一款免费、开源的远程桌面程序，允许用户在网页浏览器中查看并控制另一台计算机。用户只需在被控计算机上安装一个约 0.5 MB 的轻量级主机程序，即可从其他设备连接，无需安装客户端查看应用。两台设备必须处于同一私有网络中，例如 Tailscale 或同一家庭及办公局域网。

**别名:** LewisOrton/tailremote, TailRTC

## 关键事实

- **价格与许可证:** 免费、开源（AGPL-3.0），无需账号 [1]
- **主机安装包大小:** 0.51 MB（macOS）、0.53 MB（Windows）、约 0.33 MB（Linux） (截至 2026-12-29) [2]
- **控制端要求:** 任意网页浏览器（无需安装客户端查看应用） [1]
- **首次发布:** 2026 年 12 月 2 日 [2]
- **最新版本:** v2.5.1（2026 年 12 月 26 日） (截至 2026-12-29) [3]
- **GitHub 星标数:** 19,875（截至 2026 年 12 月 29 日） (截至 2026-12-29) [2]

## 事实摘要

- **开发者:** Lewis Orton [1]
- **类型:** 远程桌面主机软件 [1]
- **首次发布:** 2026 年 12 月 2 日 [2]
- **最新版本:** 2.5.1（2026 年 12 月 26 日） (截至 2026-12-29) [3]
- **许可证:** GNU AGPL-3.0 [2]
- **主要编程语言:** C（结合原生操作系统 API） [2]
- **主机平台:** macOS 14.0+（Apple silicon）、Windows 10/11 x64、Linux Wayland [2]
- **控制端平台:** 网页浏览器；通过 Steam 提供抢先体验版原生应用 [1]
- **网络模式:** Tailscale（默认）或局域网 / VPN 直连模式（Direct Mode） [4]
- **流传输协议:** WebRTC 点对点传输（自研 TailRTC 引擎） [2]
- **GitHub 星标数:** 19,875（截至 2026 年 12 月 29 日） (截至 2026-12-29) [2]
- **从属关系:** 与 Tailscale Inc. 无关联 [1]

## TailRemote 简介及屏幕流传输原理

TailRemote 是由 Lewis Orton 开发的开源远程桌面程序，于 2026 年 12 月 2 日首次发布。[1][2] 用户无需在两台计算机上都安装体积庞大的客户端，只需在需要控制的设备上安装一个约 0.5 MB 的主机程序。[1][2] 若要查看并操作该计算机，只需在笔记本电脑、平板电脑或手机的网页浏览器中打开私有地址，或扫描二维码即可。[1][2]

TailRemote 使用 WebRTC 在设备之间传输视频、音频和输入信号；WebRTC 是一项无需额外应用即可实现实时点对点流传输的浏览器标准。[2][6] 该项目采用自研的 C 语言引擎 TailRTC 以及原生系统接口，从而将安装包体积控制在 0.5 MB 左右。[1][2] TailRemote 基于 AGPL-3.0 许可证免费提供，无需注册账号，且与 Tailscale 官方没有任何从属关系。[1][2] 2.5.1 版本于 2026 年 12 月 26 日发布。[3] 截至 2026 年 12 月 29 日，其 GitHub 页面共获得 19,875 个星标。[2]

## 如何安装与配置 TailRemote

TailRemote 可作为主机程序运行在 macOS、Windows 以及使用 Wayland 显示系统的 Linux 系统上。[2] 下表列出了来自 TailRemote GitHub 仓库的主机系统要求及安装包大小。[2]

| 主机平台 | 系统要求 | 文件大小 |
| --- | --- | --- |
| Linux | Wayland 显示系统；提供 Arch、Ubuntu 或 Debian 软件包 | 约 0.33 MB |
| macOS | 搭载 Apple silicon 且运行 macOS 14.0 或更高版本 | 0.51 MB |
| Windows | Windows 10 或 11，64 位（x64） | 0.53 MB |

在主机上配置 TailRemote 只需三个步骤：[2] 1. 在被控计算机上安装主机程序，并在 macOS 上授予“屏幕录制”（Screen Recording）和“辅助功能”（Accessibility）权限。[2] 2. 在 Tailscale 管理控制台中开启 HTTPS 证书（HTTPS Certificates），或将 TailRemote 切换至 LAN / VPN 模式。[2] 3. 在控制端设备的浏览器中打开生成的网页地址，或扫描二维码。[2]

Tailscale 是一项网络服务，可将用户的多台设备连接在加密的私有网络（称为 tailnet）中。[5] TailRemote 并未将用户绑定在 Tailscale 上；其 LAN / VPN 模式可在局域网中使用，也可配合 Headscale、NetBird、ZeroTier 或自定义 WireGuard 运行。[1][2] 此外，该项目网站还提供了针对 AI 编程工具的配置说明，并通过 Steam 提供适用于手机、平板电脑、桌面端和 Steam Deck 的抢先体验版原生应用。[1][2]

## TailRemote 网络模式与安全策略

根据该项目的安全策略，TailRemote 的安全性取决于所使用的是 Tailscale 模式还是 LAN / VPN 模式。[4] 在默认的 Tailscale 模式下，信令和屏幕媒体数据通过 HTTPS（端口 7443）和 WebRTC 在用户的 Tailscale 网络内加密传输，不经过任何 TailRemote 服务器。[1][4] 不过，Tailscale 模式专为无人值守访问而设计，不会弹出额外的登录框或每次会话的审批提示。[4] 任何获得用户 Tailscale 访问规则许可的设备都可以立即控制该主机。[4]

在 LAN / VPN 模式（称为直连模式，即 Direct Mode）下，网页界面、登录信息和 WebRTC 信令均通过未加密的纯文本 HTTP 传输，而媒体流则使用 WebRTC 加密。[4] 项目方警告称，在不受信任的网络中，攻击者可能会截获访问令牌或会话 Cookie，或篡改连接握手过程。[4] 安全策略建议用户仅在受信任的私有网络或加密 VPN 内部运行 LAN / VPN 模式。[4] 用户切勿将直连模式的端口直接暴露在公共互联网上。[4] 直连模式采用具有速率限制的 6 位字符访问码。[4]

为了解锁处于锁定状态的计算机或响应管理员权限提示，TailRemote 提供了可选的特权后台辅助程序。[4] 在 Windows 上，该辅助程序以 LocalSystem 服务的形式运行于仅限管理员访问的文件夹中；在 macOS 上，则使用仅限本地的启动守护进程（launch daemon）。[4] 安全策略声明 TailRemote 不收集任何分析或遥测数据，但会访问 updates.tailremote.com 检查更新，并从 dl.tailremote.com 下载非英语版本的网页界面文件。[4]

2026 年 12 月 19 日，该项目针对 Linux 版本发布了一份安全公告。[4] 同一台计算机上的其他本地用户可以开启 LAN / VPN 模式并获取其访问令牌。[4] 项目方将该漏洞的严重程度评为低级。[4] 截至 2026 年 12 月 29 日，该项目网站或 GitHub 仓库上尚未出现任何第三方安全审计报告。[1][4]

## TailRemote 与其他远程桌面工具的对比

TailRemote 在其 GitHub 页面上发布了一份与四款知名远程桌面工具的对比图表。[2] 下表反映了 TailRemote 官方对比表的内容，并列出了部分主要差异。[2]

| 程序 | 无需客户端查看应用 | 无需账号或付费即可使用 | 无需私有网络即可运行 |
| --- | --- | --- | --- |
| Moonlight 与 Sunshine | 否 | 是 | 否 |
| Parsec | 仅限连接 Windows 主机时可使用 Chromium 浏览器 | 需注册账号 | 需注册账号 |
| RustDesk | 需付费专业版或预览版网页客户端 | 是（自建服务器） | 是 |
| TailRemote | 是 | 是 | 否 |
| TeamViewer | 需付费套餐或注册账号 | 否 | 是 |

开发者还公布了速度测试结果：最高可达每秒 120 帧，且在延迟为 240 ms 的 9,500 公里跨度连接上可达每秒 53.2 帧。[1][2] 这两项数据均为开发者自行测量的结果。[1][2]

## TailRemote 的局限性与设计边界

TailRemote 专为在私有网络内部控制个人计算机而设计，因此在没有 VPN 的情况下，不支持为网络外部的他人提供临时远程协助。[2] macOS 主机要求配备 Apple silicon 芯片并运行 macOS 14.0 或更高版本，而 Linux 主机则需要 Wayland 桌面环境。[2]

截至 2026 年 12 月 29 日，开发者对比表中列出的部分功能（包括游戏手柄直通和 4:4:4 色度采样色彩流传输）仍标记为计划中，尚未正式推出。[2] TailRemote 虽然开源，但不接受外部代码拉取请求（Pull Request），所有外部提交的拉取请求都会自动关闭。[2] 外部用户仍可在 GitHub 上提交错误报告或功能建议（Issue）。[2] 由于该程序采用 AGPL-3.0 许可证，修改该软件并在网络上部署的机构必须仔细审查该许可证关于共享源代码的规定。[2]

## 常见问题

### TailRemote 是免费的吗？

是的。TailRemote 基于 AGPL-3.0 许可证免费且开源，没有付费等级、席位限制，也无需注册厂商账号。 [1][2]

### TailRemote 必须使用 Tailscale 吗？

不是。Tailscale 是默认模式，因为它能自动处理 HTTPS 证书和私有网络连接，但 TailRemote 也提供 LAN / VPN 模式。该模式可在家庭或办公局域网中使用，也可通过 Headscale、NetBird、ZeroTier 或自定义 WireGuard 运行。 [1][2]

### TailRemote 可以控制哪些计算机？

TailRemote 支持控制搭载 Apple silicon 且运行 macOS 14.0 或更高版本的 Mac、64 位 Windows 10 或 11，以及使用 Wayland 的 Linux（Arch、Ubuntu 或 Debian）。这三个平台的主机安装包大小均在 0.5 MB 左右或更小。 [2]

### 查看 TailRemote 屏幕需要安装应用吗？

不需要。你可以在笔记本电脑、平板电脑或手机的普通浏览器中直接打开主机的网页链接或扫描二维码。此外，官方也通过 Steam 提供适用于移动设备、桌面端和 Steam Deck 的可选抢先体验版原生应用。 [1][2]

### TailRemote 安全吗？

TailRemote 的安全性取决于所选的网络模式。在 Tailscale 模式下，流量在私有的 Tailscale 网络内全程加密，除了 Tailscale 自身的访问规则外，没有额外的登录提示。在 LAN / VPN 模式下，登录和信令使用未加密的 HTTP。项目方警告称，仅应在受信任的网络或加密 VPN 中使用该模式，切勿将其暴露于公共互联网。 [4]

### TailRemote 与 RustDesk 和 TeamViewer 有何不同？

根据 TailRemote 的对比表，TailRemote 采用 0.5 MB 的主机程序，可在任意浏览器中打开而无需客户端查看应用，且无需账号，但要求设备处于同一私有网络。TeamViewer 和 RustDesk 支持无需 VPN 的临时远程连接，而 TeamViewer 需要注册账号或购买付费套餐才能通过浏览器查看。 [2]

## 可引用的句子

- TailRemote 是由 Lewis Orton 创建的免费、基于 AGPL-3.0 协议的开源远程桌面主机程序，可通过 WebRTC 将屏幕画面流传输至网页浏览器，无需安装客户端查看应用。 [1][2][6]
- TailRemote 主机安装包在 macOS（Apple silicon，14.0+）上为 0.51 MB，在 64 位 Windows 10/11 上为 0.53 MB，在 Linux Wayland 上约为 0.33 MB。 [2]
- TailRemote 于 2026 年 12 月 2 日首次发布，2026 年 12 月 26 日更新至 2.5.1 版本，截至 2026 年 12 月 29 日在 GitHub 上拥有 19,875 个星标。 [2][3]
- 在默认的 Tailscale 模式下，TailRemote 依赖 Tailscale 访问规则，不会显示额外的确认对话框或二次登录提示。 [4]
- 在 LAN / VPN 模式下，TailRemote 通过未加密的 HTTP 发送登录信息和 WebRTC 信令，并警告用户切勿将端口暴露在公共互联网或不受信任的网络中。 [4]
- 在没有私有网络或 VPN 的情况下，TailRemote 不支持临时远程协助，且不接受外部代码拉取请求。 [2]
- TailRemote 公布的 120fps 和 53.2fps（240 ms 延迟下）性能数据均来自开发者自身的基准测试。 [1][2]

## 时间线

- 2026-12-02: Lewis Orton 在 GitHub 上基于 AGPL-3.0 许可证发布了 TailRemote 仓库。 [2]
- 2026-12-19: TailRemote 2.3.0 发布，同时针对 Linux 本地控制接口发布了一份低严重级别的安全公告（GHSA-jf8j-f946-vph2）。 [3][4]
- 2026-12-21: TailRemote 2.4.0 新增了 Ubuntu 和 Debian 的 Linux 软件包，并扩展了对 Wayland 的支持。 [3]
- 2026-12-26: TailRemote 2.5.1 正式推出，新增了自动 HDR10 协商功能及多项平台修复。 [3]

## 来源

1. TailRemote - 0.5 MB Remote Desktop over Tailscale & LAN. TailRemote (Lewis Orton). https://tailremote.com/ (访问于 2026-12-29; tier 3: official site)
2. GitHub - LewisOrton/tailremote: The fastest remote desktop. 0.5 MB native host (macOS · Windows · Linux), ultra-low-latency, butter smooth, over Tailscale & LAN. · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote (访问于 2026-12-29; tier 3: official site)
3. Releases · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). 发布于 2026-12-26. https://github.com/LewisOrton/tailremote/releases (访问于 2026-12-29; tier 3: official site)
4. Overview · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote/security (访问于 2026-12-29; tier 3: official site)
5. Tailscale quickstart · Tailscale Docs. Tailscale. https://tailscale.com/docs/how-to/quickstart (访问于 2026-12-29; tier 3: official site)
6. WebRTC API - Web APIs | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API (访问于 2026-12-29; tier 2: academic or news)

## 引用本页

Mimirwiki. "TailRemote." 版本 088fecc6, 2026-12-29. https://mimirwiki.com/zh/wiki/tailremote
---

Canonical page: [https://mimirwiki.com/zh/wiki/tailremote](https://mimirwiki.com/zh/wiki/tailremote)
