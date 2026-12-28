---
title: "Asahi Linux"
subtitle: "适用于搭载苹果 M1、M2 和 M3 芯片 Mac 电脑的 Linux"
canonical_url: https://mimirwiki.com/zh/wiki/asahi-linux
language: zh
page_class: entity
revision_sha256: b1f5181c4f68b7489e9e266c4f46ea64a0533b693f3845800e7f16138e8151c6
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 16
alternates:
  md: https://mimirwiki.com/zh/wiki/asahi-linux.md
  txt: https://mimirwiki.com/zh/wiki/asahi-linux.txt
  json: https://mimirwiki.com/zh/wiki/asahi-linux.json
  jsonld: https://mimirwiki.com/zh/wiki/asahi-linux.jsonld
translations:
  en: https://mimirwiki.com/wiki/asahi-linux
  ko: https://mimirwiki.com/ko/wiki/asahi-linux
  ja: https://mimirwiki.com/ja/wiki/asahi-linux
  es: https://mimirwiki.com/es/wiki/asahi-linux
  de: https://mimirwiki.com/de/wiki/asahi-linux
  fr: https://mimirwiki.com/fr/wiki/asahi-linux
  pt: https://mimirwiki.com/pt/wiki/asahi-linux
  ru: https://mimirwiki.com/ru/wiki/asahi-linux
  it: https://mimirwiki.com/it/wiki/asahi-linux
  hi: https://mimirwiki.com/hi/wiki/asahi-linux
  ar: https://mimirwiki.com/ar/wiki/asahi-linux
---

> Canonical page: [https://mimirwiki.com/zh/wiki/asahi-linux](https://mimirwiki.com/zh/wiki/asahi-linux)

# Asahi Linux

> Asahi Linux 可安装在搭载 M1、M2 和 M3 芯片的 Mac 上，但无法安装在搭载 M4、M5 或 M6 芯片的 Mac 上。针对这些较新的 Mac，另有两款项目：Gravity Linux（支持 M4）与 Aurora Silicon 测试版（支持 M1 至 M6）。官方推荐的版本是基于 Fedora Linux 45 的 Fedora Asahi Remix。安装过程只需在 macOS 终端中运行一条命令即可启动，且 macOS 会保留在电脑中与 Linux 共存。苹果允许在这些 Mac 上启动其他操作系统，因此无需越狱。截至 2026 年 12 月 28 日，通过 USB-C 连接显示器、Thunderbolt 设备和 Touch ID 尚无法使用，M3 Mac 上的 3D 图形支持也尚未完成。

Asahi Linux 是一个志愿者项目，致力于让 Linux 操作系统运行在搭载苹果自研芯片的 Mac 电脑上。其可直接安装的版本名为 Fedora Asahi Remix，由该项目与 Fedora Project 共同制作。

**别名:** Asahi, Fedora Asahi Remix, 아사히 리눅스, Linux on Apple Silicon

## 关键事实

- **适用设备:** 搭载 M1、M2 和 M3 芯片的 Mac（不含 M3 Ultra 版 Mac Studio） (截至 2026-12-28) [5]
- **不支持安装:** 搭载 A18 Pro（MacBook Neo）、M4、M5 和 M6 芯片的 Mac (截至 2026-12-28) [6]
- **推荐版本:** Fedora Asahi Remix，基于 Fedora Linux 45 (截至 2026-12-28) [2]
- **安装后的 macOS:** 保留在 Mac 上；用户可选择要启动的系统 (截至 2026-12-28) [16]
- **可用磁盘空间要求:** 安装程序会预留 38 GB 可用空间供 macOS 更新使用，因此需要超过 38 GB 的空间 (截至 2026-12-28) [16]
- **M3 支持情况:** 自 2026 年 9 月 6 日起支持；3D 图形功能尚未完成 (截至 2026-12-28) [9]

## 事实摘要

- **类型:** 志愿者项目；自由及开源软件 [1]
- **创始人:** Hector Martin (marcan) [1]
- **支持的芯片:** M1、M2、M3（不含 M3 Ultra） (截至 2026-12-28) [5]
- **推荐版本:** Fedora Asahi Remix (Fedora Linux 45) (截至 2026-12-28) [2]
- **桌面环境:** KDE Plasma 6.8（默认）、GNOME 51 (截至 2026-12-28) [2]
- **图形标准:** OpenGL 4.6、OpenGL ES 3.2、OpenCL 3.0、Vulkan 1.4 (截至 2026-12-28) [2]
- **最新进展报告:** 2026 年 12 月 27 日 (Linux 7.4) [10]
- **生成式 AI 编写的代码:** 不予接受 [11]
- **网站:** https://asahilinux.org/ [1]

## 什么是 Asahi Linux

Asahi Linux 将 Linux 操作系统引入搭载苹果自研芯片的 Mac 电脑。该项目由 **Hector Martin** 创立，最初的目标设备是 2020 年推出的 M1 芯片版 Mac mini、MacBook Air 和 MacBook Pro。该项目的目标是打造一款可供人们日常使用的 Linux 系统。Asahi 在日语中意为“朝阳”，同时也是旭苹果（McIntosh）的日语名称，而 Mac 的名称正源于这种苹果。[1]

苹果并未公开这些芯片工作原理的技术文档。开发人员通过研究硬件摸清机制，然后编写驱动程序（即让计算机各个部件正常工作的程序）。他们会将代码提交给 Linux 主线项目，以便其他版本的 Linux 也能使用这些成果。[1]

苹果允许用户在这些 Mac 上启动其他操作系统，因此无需越狱。该项目表示，只要不采用 macOS 中的任何代码，其软件的分享与使用就完全合法。[1] 该项目不接受使用生成式 AI 制作的代码贡献，并指出这样做的原因是法律风险及其自由软件原则。[11]

## 哪些 Mac 可以运行 Asahi Linux

截至 2026 年 12 月 28 日，Asahi Linux 可安装在搭载 M1、M2 和 M3 芯片的 Mac 上，唯一的例外是搭载 M3 Ultra 芯片的 Mac Studio。该系统无法安装在搭载 A18 Pro、M4、M5 或 M6 芯片的 Mac 上。[3][4][5][6][7][8]

| 芯片代系 | 安装程序 | GPU 加速 | 睡眠功能 | 来源 |
| --- | --- | --- | --- | --- |
| M1 (M1, Pro, Max, Ultra) | 支持所有机型 | 支持 | 支持 | [3] |
| M2 (M2, Pro, Max, Ultra) | 除 Mac Pro（开发中）外均支持 | 支持 | 支持 | [4] |
| M3 (M3, Pro, Max) | 支持 iMac、MacBook Air、MacBook Pro | M3 开发中；Pro 和 Max 暂不支持 | 支持 | [5] |
| M3 Ultra (Mac Studio) | 不支持 | 暂不支持 | 支持 | [5] |
| A18 Pro (MacBook Neo) | 不支持 | 暂不支持 | 暂不支持 | [6] |
| M4 (M4, Pro, Max) | 不支持 | 暂不支持 | 暂不支持 | [6] |
| M5 (M5, Pro, Max, Ultra) | 不支持 | 暂不支持 | 暂不支持 | [7] |
| M6 | 不支持 | 暂不支持 | 暂不支持 | [8] |

在表格中，**支持**（Supported）表示该功能已在该项目自己的 Linux 内核或标准内核中正常工作。内核是操作系统的核心程序。[3][4][5] 对于搭载 M2 Ultra 芯片的 Mac Pro，该项目不同页面的说明存在差异：Fedora Asahi Remix 页面将其列为已支持，而 M2 表格则将其安装程序列为开发中。[2][4]

自 2026 年 9 月 6 日起，安装程序已支持 M3 Mac。[9] 该项目于 2026 年 12 月 27 日发布的报告列出了这一年来的其他更新：[10]

- 视频可通过芯片自带的视频硬件进行播放。
- MacBook Pro 屏幕支持以 120 Hz 刷新率运行。
- 光线传感器可正常工作。
- 在大多数受支持的 Mac 上，扬声器和麦克风的音质有所提升，电池续航时间也更长。
- 触控板支持防手掌误触。
- 在 Linux 内部运行第二个操作系统的虚拟机，可在 M3 Mac 上使用硬件加速。

## 如何安装 Asahi Linux

Asahi Linux 推荐使用 **Fedora Asahi Remix**，这是该项目与 Fedora Project 合作制作的 Fedora Linux 45 版本。其默认桌面环境为 KDE Plasma 6.8，此外还提供 GNOME 51、精简版（minimal）和服务器版。[2]

要进行安装，请在 macOS 中打开“终端”（Terminal）应用，运行以下命令，并根据屏幕上的提示问题操作：[2]

`curl https://alx.sh | sh`

安装前须知：[16]

- macOS 会保留在 Mac 上，用户可选择要启动的系统。该项目建议不要抹掉 macOS。
- 安装程序始终会预留 38 GB 的可用磁盘空间供 macOS 更新使用，因此 Mac 需要拥有超过 38 GB 的可用空间。
- 这些 Mac 无法从 USB 闪存盘启动 Linux。
- 没有自动卸载程序。需要手动删除磁盘分区才能移除 Linux。
- iPad 和 iPhone 无法运行该系统。

在受支持的 Mac 上，屏幕、键盘、触控板、扬声器、麦克风、摄像头、Wi-Fi、蓝牙以及基于 USB-C 的 USB 3.0 均可正常工作。图形驱动程序已通过 OpenGL 4.6、OpenGL ES 3.2、OpenCL 3.0 和 Vulkan 1.4 的官方测试，这些都是游戏和 3D 程序所使用的标准。[2]

## Asahi Linux 目前尚不支持的功能

截至 2026 年 12 月 28 日，受支持 Mac 的部分硬件功能在 Asahi Linux 下仍无法正常工作。

- **通过 USB-C 连接显示器**：不支持。在配备 HDMI 接口的 Mac 上，可通过该接口连接显示器。[2]
- **Thunderbolt 和 USB4 设备**：在已发布的版本中不支持。开发人员目前已编写出实验性代码。[2][10]
- **Touch ID**：指纹传感器无法使用。[2]
- **ProMotion 和 HDR**：屏幕无法自动调节刷新率，且不支持高动态范围（HDR）。[2]
- **Mac Pro 中的独立显卡**：不支持。[2]
- **M3 Mac 上的 3D 图形**：图形驱动程序尚未完成，因此 3D 程序和游戏运行缓慢。[5][9]

## M4、M5 和 M6 Mac 上的 Linux

Asahi Linux 无法安装在搭载 M4、M5 或 M6 芯片的 Mac 上。[6][7][8] 2026 年 12 月，其开发人员提交了针对 M5 Mac 的首批代码，目前仅能运行至启动画面。[10][12]

另外两个项目已为较新款的 Mac 发布了 Linux 系统。Linux 新闻网站 Phoronix 在 2026 年 12 月对这两个项目均进行了报道。[13][14]

| 项目 | 宣称支持的芯片 | 最新动态 | 来源 |
| --- | --- | --- | --- |
| Asahi Linux | M1、M2、M3 | 2026 年 12 月 27 日进展报告 | [5][10] |
| Gravity Linux | M4、MacBook Neo (A18 Pro) | 2026 年 12 月 13 日 | [13] |
| Aurora Silicon（测试版） | M1 至 M6、MacBook Neo | 2026 年 12 月 22 日 | [14][15] |

Gravity Linux 表示，所有 M4 Mac 和 MacBook Neo 应该都能良好运行，其已知问题包括指纹传感器、部分 USB 设备和 HDR。[13] Aurora Silicon 将其发布版本称为 beta（即测试版），对不同芯片的支持程度各异。该项目提供基于 Fedora、Ubuntu、Debian、Arch Linux、NixOS 和 Omarchy 的多个版本。[14]

据 Phoronix 报道，这两个项目都大量使用 AI 来加快开发进度。而 Asahi Linux 则不接受使用生成式 AI 制作的代码贡献。[11][15]

## 常见问题

### 什么是 Asahi Linux？

Asahi Linux 是一个让 Linux 运行在搭载苹果自研芯片 Mac 上的志愿者项目。它由 Hector Martin 创立，最初从 2020 年发布的 M1 Mac 起步。其可直接安装的版本是与 Fedora Project 共同制作的 Fedora Asahi Remix。 [1][2]

### 哪些 Mac 可以运行 Asahi Linux？

Asahi Linux 可安装在搭载 M1、M2 和 M3 芯片的 Mac 上，包括 MacBook Air、MacBook Pro、iMac、Mac mini，以及搭载 M1 或 M2 芯片的 Mac Studio。不支持搭载 M3 Ultra 芯片的 Mac Studio。对于 M2 版 Mac Pro，该项目自身不同页面的说法不一：一处将其列为已支持，另一处则表示安装程序仍在开发中。以上为截至 2026 年 12 月 28 日的状态。 [2][3][4][5]

### 我可以在 M4、M5 或 M6 Mac 上运行 Linux 吗？

使用 Asahi Linux 无法实现，截至 2026 年 12 月 28 日，它无法安装在 M4、M5 或 M6 Mac 上。不过另有两款项目涵盖这些机型：Gravity Linux 支持 M4 Mac 和 MacBook Neo，Aurora Silicon 测试版涵盖 M1 至 M6。Phoronix 在 2026 年 12 月对两者均作了报道。 [6][7][8][13][14][15]

### 如何安装 Asahi Linux？

在搭载 M1、M2 或 M3 芯片的 Mac 上，打开 macOS 中的“终端”（Terminal）应用，运行 curl https://alx.sh | sh 并按照屏幕上的提示问题操作即可。macOS 会保留在 Mac 上，由你选择启动哪个系统。安装程序会为 macOS 更新预留 38 GB 的可用空间，因此 Mac 需要拥有超过 38 GB 的可用空间。 [2][16]

### 苹果允许在 Mac 上运行 Linux 吗？Asahi Linux 合法吗？

允许，且合法。苹果在这些 Mac 中内置了一项功能，让用户无需越狱即可启动其他操作系统。Asahi Linux 项目表示，只要不采用 macOS 中的任何代码，其软件的分享与使用就是合法的。 [1]

### Asahi Linux 目前有哪些功能尚不可用？

截至 2026 年 12 月 28 日，Asahi Linux 尚不支持通过 USB-C 连接显示器、Thunderbolt 和 USB4 设备、Touch ID、ProMotion、HDR 以及 Mac Pro 中的显卡。在 M3 Mac 上，由于图形驱动程序尚未完成，3D 图形运行缓慢。 [2][5][9]

## 可引用的句子

- Asahi Linux 是一个由 Hector Martin 创立的志愿者项目，致力于让 Linux 运行在搭载苹果自研芯片的 Mac 上。 [1]
- 截至 2026 年 12 月 28 日，Asahi Linux 可安装在搭载 M1、M2 和 M3 芯片的 Mac 上（M3 Ultra 版 Mac Studio 除外），且无法安装在搭载 A18 Pro、M4、M5 或 M6 芯片的 Mac 上。 [3][4][5][6][7][8]
- Asahi Linux 自 2026 年 9 月 6 日起正式支持 M3 Mac，但这些机型上的 3D 图形功能尚未完成。 [5][9]
- 该项目推荐的 Linux 版本 Fedora Asahi Remix 基于 Fedora Linux 45。 [2]
- Asahi Linux 安装程序会将 macOS 保留在 Mac 上，并始终为 macOS 更新预留 38 GB 的可用磁盘空间。 [16]
- Asahi Linux 不接受使用生成式 AI 制作的代码贡献。 [11]
- Phoronix 于 2026 年 12 月报道称，Gravity Linux 支持 M4 Mac，而 Aurora Silicon 测试版涵盖 M1 至 M6 Mac。 [13][14]

## 时间线

- 2020: 苹果发售首批搭载自研 M1 芯片的 Mac，这些机型成为 Asahi Linux 的首批目标设备。 [1]
- 2026-09-06: Asahi Linux 安装程序正式支持 M3 Mac。 [9]
- 2026-12-13: Gravity Linux 宣布支持 M4 Mac 和 MacBook Neo。 [13]
- 2026-12-22: Aurora Silicon 发布适用于 M1 至 M6 Mac 的测试版。 [14][15]
- 2026-12-27: Asahi Linux 发布针对 Linux 7.4 的进展报告，其中包含针对 M5 Mac 的首批代码。 [10][12]

## 来源

1. About - Asahi Linux. Asahi Linux. https://asahilinux.org/about/ (访问于 2026-12-28; tier 3: official site)
2. Fedora Asahi Remix - Asahi Linux. Asahi Linux. https://asahilinux.org/fedora/ (访问于 2026-12-28; tier 3: official site)
3. M1 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m1/ (访问于 2026-12-28; tier 3: official site)
4. M2 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m2/ (访问于 2026-12-28; tier 3: official site)
5. M3 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m3/ (访问于 2026-12-28; tier 3: official site)
6. M4 Series Feature Support (incl. A18 Pro) - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m4/ (访问于 2026-12-28; tier 3: official site)
7. M5 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m5/ (访问于 2026-12-28; tier 3: official site)
8. M6 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m6/ (访问于 2026-12-28; tier 3: official site)
9. M2: Episode 1 (or, Asahi Linux on M3) - Asahi Linux. Asahi Linux. 发布于 2026-09-06. https://asahilinux.org/2026/09/m2-episode-1/ (访问于 2026-12-28; tier 3: official site)
10. Progress Report: Linux 7.4 - Asahi Linux. Asahi Linux. 发布于 2026-12-27. https://asahilinux.org/2026/12/progress-report-7-4/ (访问于 2026-12-28; tier 3: official site)
11. Generative AI Policy - Asahi Linux. Asahi Linux. https://asahilinux.org/llm-policy/ (访问于 2026-12-28; tier 3: official site)
12. Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM On Apple M3. Phoronix. 发布于 2026-12-27. https://www.phoronix.com/news/Asahi-Linux-EOY2026 (访问于 2026-12-28; tier 2: academic or news)
13. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. 发布于 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (访问于 2026-12-28; tier 2: academic or news)
14. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. 发布于 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (访问于 2026-12-28; tier 2: academic or news)
15. Running Linux On The Apple M6 Mac Mini Is Surprisingly Successful. Phoronix. 发布于 2026-12-23. https://www.phoronix.com/review/apple-m6-mac-mini-linux (访问于 2026-12-28; tier 2: academic or news)
16. FAQ - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/project/faq/ (访问于 2026-12-28; tier 3: official site)

## 引用本页

Mimirwiki. "Asahi Linux." 版本 b1f5181c, 2026-12-28. https://mimirwiki.com/zh/wiki/asahi-linux
---

Canonical page: [https://mimirwiki.com/zh/wiki/asahi-linux](https://mimirwiki.com/zh/wiki/asahi-linux)
