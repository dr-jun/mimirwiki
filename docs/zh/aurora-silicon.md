---
title: "Aurora Silicon"
subtitle: "适用于 M1 至 M6 Mac 及 MacBook Neo 的 Linux 测试版"
canonical_url: https://mimirwiki.com/zh/wiki/aurora-silicon
language: zh
page_class: entity
revision_sha256: fe7d49c7d32dfac6464d74aef13d4926605f4a05ccfbea01b3d6a339cba4aacc
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/zh/wiki/aurora-silicon.md
  txt: https://mimirwiki.com/zh/wiki/aurora-silicon.txt
  json: https://mimirwiki.com/zh/wiki/aurora-silicon.json
  jsonld: https://mimirwiki.com/zh/wiki/aurora-silicon.jsonld
translations:
  en: https://mimirwiki.com/wiki/aurora-silicon
  ko: https://mimirwiki.com/ko/wiki/aurora-silicon
  ja: https://mimirwiki.com/ja/wiki/aurora-silicon
  es: https://mimirwiki.com/es/wiki/aurora-silicon
  de: https://mimirwiki.com/de/wiki/aurora-silicon
  fr: https://mimirwiki.com/fr/wiki/aurora-silicon
  pt: https://mimirwiki.com/pt/wiki/aurora-silicon
  ru: https://mimirwiki.com/ru/wiki/aurora-silicon
  it: https://mimirwiki.com/it/wiki/aurora-silicon
  hi: https://mimirwiki.com/hi/wiki/aurora-silicon
  ar: https://mimirwiki.com/ar/wiki/aurora-silicon
---

> Canonical page: [https://mimirwiki.com/zh/wiki/aurora-silicon](https://mimirwiki.com/zh/wiki/aurora-silicon)

# Aurora Silicon

> Aurora Silicon 是于 2026 年 12 月 22 日发布的开源测试版程序，可在大多数 M1 至 M6 Mac 及 MacBook Neo 上安装与 macOS 并存的 Linux。它要求使用 macOS 27.2 或更高版本，完整保留原有 macOS，并允许用户在开机时选择操作系统。受支持的功能因 Mac 型号而异，因此用户需要先查阅该项目的硬件验证看板。

Aurora Silicon 是一款开源程序，可在搭载 Apple M1 至 M6 芯片的 Mac 以及 MacBook Neo 上安装与 macOS 并存的 Linux。Linux 是一种运行计算机的操作系统，类似于 Windows 或 macOS。该程序于 2026 年 12 月 22 日发布公开测试版，在保留原有 macOS 的同时，让用户自行选择要启动的系统。

**别名:** Aurora Linux, 오로라 실리콘, 오로라 리눅스, Omarchy Mac

## 关键事实

- **发布状态:** 2026 年 12 月 22 日发布公开测试版 (截至 2026-12-29) [1]
- **目标硬件:** 大多数 M1 至 M6 Mac 及 MacBook Neo（因型号而异） (截至 2026-12-29) [1]
- **最低 macOS 版本:** macOS 27.2 或更高版本 (截至 2026-12-29) [1]
- **双系统启动机制:** 保留原有 macOS；按住电源键选择系统 (截至 2026-12-29) [9]
- **Linux 发行版选择:** 6 个发行版：Omarchy（旗舰版）、Fedora、Arch ARM、Debian、NixOS、基于 Ubuntu 的版本 (截至 2026-12-29) [9]
- **独立测试:** Phoronix（2026 年 12 月 28 日）测得 M6 Mac mini 上的 Linux 运行速度可与 macOS 27.3.1 媲美 (截至 2026-12-29) [8]

## 事实摘要

- **名称:** Aurora Silicon [1]
- **类型:** 适用于 Apple Silicon Mac 的开源 Linux 安装程序与平台 [1]
- **测试版发布日期:** 2026 年 12 月 22 日 [1]
- **目标芯片:** Apple M1 至 M6 Mac 及 MacBook Neo [1]
- **所需 macOS 版本:** macOS 27.2 或更高版本 [1]
- **旗舰发行版:** Omarchy（另提供 Fedora、Arch Linux ARM、Debian、NixOS、基于 Ubuntu 的版本） [9]
- **双系统启动:** 支持（不会删除 macOS） [9]
- **Windows 驱动项目:** Glass（开发中，尚未发布） [5]
- **硬件验证看板:** github.com/aurora-silicon/hardware-validation [3]
- **官方网站:** aurorasilicon.org [1]

## 什么是 Aurora Silicon

Aurora Silicon 是一个开源项目，可将 Linux 引入 Apple Silicon Mac 并与 macOS 并存。[1][2] Linux 是类似于 Windows 或 macOS 的计算机操作系统。[1] Aurora Silicon 于 2026 年 12 月 22 日发布测试版，成为继另外两个项目之后第三个为搭载 Apple 芯片的 Mac 提供 Linux 支持的项目。[7][9][11]

| 项目 | 列出的支持芯片 | 状态（2026 年 12 月） |
| --- | --- | --- |
| Asahi Linux | M1、M2、M3 | 已提供官方安装程序 |
| Gravity Linux | M4、MacBook Neo | 2026 年 12 月 13 日宣布支持 M4 |
| Aurora Silicon | M1 至 M6、MacBook Neo | 2026 年 12 月 22 日发布测试版 |

每个项目覆盖不同的 Apple 硬件范围，并采用各自的开发方式。[7][9][11]

## 哪些 Mac 已通过测试

Aurora Silicon 面向大多数 M1 至 M6 Mac 及 MacBook Neo，要求系统为 macOS 27.2 或更高版本。[1][2] 由于不同型号的硬件支持程度差异显著，该项目发布了一个实时验证看板，多家科技媒体在 2026 年 12 月下旬对其进行了汇总。[3][9][10]

| Mac 型号 | 验证状态 |
| --- | --- |
| MacBook Neo | 31 项功能正常，3 项部分可用 |
| M6 Mac mini | 安装程序已测试 |
| 13 英寸 M5 MacBook Air | 安装程序已测试 |
| 14 英寸 M6 MacBook Pro | 尚未测试 |
| M6 iMac | 未测试（实验性） |

建议用户在安装前前往硬件验证看板核对自己的具体型号。[3][10]

## 安装机制

安装 Aurora Silicon 时，用户需先升级至 macOS 27.2 或更高版本，备份 Mac 数据，然后打开从 `aurorasilicon.org` 下载的安装程序。[1][4][9][10] 原有的 macOS 会保留在设备中，用户可在开机时按住电源键，在 macOS 和 Linux 之间进行选择。[9] 现有的 Asahi Linux 用户只需运行一条命令即可切换，无需重新安装。[1][10]

该安装程序提供六个共用同一内核的 Linux 发行版。[1][9]

- Omarchy（旗舰选项）
- Fedora
- Arch Linux ARM
- Debian
- NixOS
- 基于 Ubuntu 的版本

## 已公布的功能与独立测试

在测试版发布公告中，该项目列出了多项受支持的功能，具体可用情况因 Mac 型号而异。[1][9][10]

- 定制的 Vulkan 1.4 和 OpenGL 4.6 图形驱动程序
- Steam 与 Windows 游戏支持
- 120Hz 显示屏与 HDR
- Touch ID、Thunderbolt 以及硬件视频解码

上述所有功能均来自该项目自身的测试版公告，且取决于具体的 Mac 型号。[1][10] Aurora Silicon 旗下另一个名为 `Glass` 的独立驱动项目旨在让 Apple Silicon Mac 直接启动 Windows，但目前尚未发布。[5][9]

发布后不久，独立媒体便展开了测试。[8] 2026 年 12 月 28 日，Phoronix 在一台配备 16GB 内存的 12 核 M6 Mac mini 上对 Aurora Silicon 与 macOS 27.3.1 进行了对比。[8] 该媒体称其 Linux 性能极具竞争力。[8] 此外，该项目的一名开发者报告称，在针对一台调低屏幕亮度的 16 英寸 M4 Max MacBook Pro 进行的单机测试中，其待机电池续航时间最长可达原来的 2.8 倍。[6]

## 测试版局限性与 AI 开发政策

由于 Aurora Silicon 仍处于测试阶段，开发者提醒系统中会出现程序错误，且少数 Mac 可能无法启动 Linux。[1] gHacks 还指出，建议在合上笔记本电脑屏幕前保存已打开的文件。[10]

Aurora Silicon 的开发者表示，他们大量使用 AI 编程工具，同时由人工引导、审查并测试输出结果。[10] 项目规则禁止向 Asahi Linux 提交错误报告或代码贡献，因为这两个项目对 AI 辅助编写的代码实行不同的政策。[10]

## 常见问题

### 哪些 Mac 可以运行 Aurora Silicon？

Aurora Silicon 面向运行 macOS 27.2 或更高版本的大多数 Apple M1 至 M6 Mac 以及 MacBook Neo。功能支持因机型而异，因此用户应前往该项目的硬件验证看板查询自己的型号。 [1][2][3]

### Aurora Silicon 与 Asahi Linux 有何不同？

Asahi Linux 为 M1、M2 和 M3 Mac 提供官方安装程序，而 Aurora Silicon 提供面向 M1 至 M6 Mac 及 MacBook Neo 的测试版。此外，这两个项目在 AI 辅助代码方面也实行不同的政策。 [7][9][10]

### 如何安装 Aurora Silicon？

将 macOS 更新至 27.2 或更高版本，备份文件，然后运行从 aurorasilicon.org 下载的安装程序。现有的 Asahi Linux 用户只需一条命令即可切换，无需重新安装。 [1][4][9][10]

### Aurora Silicon 会删除 macOS 吗？

不会。Aurora Silicon 以双系统启动方式安装与 macOS 并存的 Linux，开机时按住电源键即可选择要加载的操作系统。 [1][9]

### Aurora Silicon 能运行 Windows 游戏或 Windows 系统本身吗？

该项目表示，借助专为 Rosetta 设计的 CPU 特性，Linux 上可以运行 Steam 和 Windows 游戏，具体取决于 Mac 型号。通过该项目的 Glass 驱动程序直接启动 Windows 系统本身的功能仍在开发中，尚未发布。 [1][5][9]

### Aurora Silicon 作为主力系统使用安全吗？

Aurora Silicon 目前是测试版，存在已知风险，包括程序错误以及极少数情况下 Linux 无法在 Mac 上启动的问题。项目方建议先备份数据，gHacks 也建议在合上笔记本电脑屏幕前保存工作内容。 [1][10]

## 可引用的句子

- Aurora Silicon 于 2026 年 12 月 22 日发布公开测试版，面向搭载 macOS 27.2 或更高版本的大多数 Apple M1 至 M6 Mac 及 MacBook Neo。 [1][2]
- Aurora Silicon 在不删除 macOS 的前提下安装与 macOS 并存的 Linux，用户在开机时按住电源键即可选择操作系统。 [1][9]
- 该安装程序提供六个发行版：Omarchy、Fedora、Arch Linux ARM、Debian、NixOS 以及基于 Ubuntu 的版本，并允许 Asahi Linux 用户通过一条命令完成切换。 [1][9][10]
- 根据新闻报道汇总的该项目验证看板信息，MacBook Neo 有 31 项功能正常、3 项部分可用，而 14 英寸 M6 MacBook Pro 和 M6 iMac 仍未经过测试。 [3][9][10]
- 2026 年 12 月 28 日，Phoronix 在配备 16GB 内存的 12 核 M6 Mac mini 上测试了 Aurora Silicon 并与 macOS 27.3.1 进行对比，称其 Linux 性能极具竞争力。 [8]
- 该项目的一名开发者在一台调低屏幕亮度的 16 英寸 M4 Max MacBook Pro 上测得最长可达原来 2.8 倍的待机电池续航时间。 [6]
- Aurora Silicon 用于在 Apple Silicon Mac 上直接启动 Windows 的 Glass 驱动程序仍在开发中，且由于 AI 政策不同，项目规则禁止向 Asahi Linux 提交程序错误或代码。 [5][9][10]

## 时间线

- 2026-12-13: 独立项目 Gravity Linux 宣布支持 M4 Mac 和 MacBook Neo。 [11]
- 2026-12-22: Aurora Silicon 发布适用于 M1 至 M6 Mac 和 MacBook Neo 的公开测试版。 [1][2][7]
- 2026-12-28: Phoronix 发布独立的 M6 Mac mini 评测，将 Aurora Silicon 与 macOS 27.3.1 进行对比。 [8]

## 来源

1. The Aurora Beta is here. Aurora Silicon. 发布于 2026-12-22. https://aurorasilicon.org/blog/aurora-beta/ (访问于 2026-12-29; tier 3: official site)
2. Hello World, Hello Neo ft. Linux. Aurora Silicon. 发布于 2026-12-22. https://aurorasilicon.org/blog/hello-neo/ (访问于 2026-12-29; tier 3: official site)
3. aurora-silicon/hardware-validation. Aurora Silicon. https://github.com/aurora-silicon/hardware-validation (访问于 2026-12-29; tier 3: official site)
4. aurora-silicon/aurora-installer. Aurora Silicon. https://github.com/aurora-silicon/aurora-installer (访问于 2026-12-29; tier 3: official site)
5. aurora-silicon/Glass. Aurora Silicon. https://github.com/aurora-silicon/Glass (访问于 2026-12-29; tier 3: official site)
6. M4 Max on Linux: up to 2.8x the battery life. Aurora Silicon contributor (aurora-feed). 发布于 2026-12. https://axxzywastaken.github.io/aurora-feed/ (访问于 2026-12-29; tier 3: official site)
7. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. 发布于 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (访问于 2026-12-29; tier 2: academic or news)
8. Linux Performance Very Competitive To macOS On Apple M6 With Aurora Silicon. Phoronix. 发布于 2026-12-28. https://www.phoronix.com/review/apple-m6-macos-linux (访问于 2026-12-29; tier 2: academic or news)
9. New open-source beta brings Linux to M6 Macs and the MacBook Neo, with Steam gaming in tow. Notebookcheck. 发布于 2026-12-23. https://www.notebookcheck.net/New-open-source-beta-brings-Linux-to-M6-Macs-and-the-MacBook-Neo-with-Steam-gaming-in-tow.1486892.0.html (访问于 2026-12-29; tier 2: academic or news)
10. Aurora Silicon Beta Puts Linux on Apple's M1 to M6 Macs and the MacBook Neo. gHacks. 发布于 2026-12-24. https://www.ghacks.net/2026/12/24/aurora-silicon-linux-apple-silicon-macs-beta/ (访问于 2026-12-29; tier 2: academic or news)
11. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. 发布于 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (访问于 2026-12-29; tier 2: academic or news)

## 引用本页

Mimirwiki. "Aurora Silicon." 版本 fe7d49c7, 2026-12-29. https://mimirwiki.com/zh/wiki/aurora-silicon
---

Canonical page: [https://mimirwiki.com/zh/wiki/aurora-silicon](https://mimirwiki.com/zh/wiki/aurora-silicon)
