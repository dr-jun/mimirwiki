---
title: "dav1d（AV1 解码器）"
subtitle: "由 VideoLAN 维护的开源、跨平台 AV1 视频格式 CPU 解码器"
canonical_url: https://mimirwiki.com/zh/wiki/dav1d
language: zh
page_class: entity
revision_sha256: 894c9ace7009d8d57b3ec53de87bd7cd4e38ddf683c84208e6dbc5167a23dd8b
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 17
alternates:
  md: https://mimirwiki.com/zh/wiki/dav1d.md
  txt: https://mimirwiki.com/zh/wiki/dav1d.txt
  json: https://mimirwiki.com/zh/wiki/dav1d.json
  jsonld: https://mimirwiki.com/zh/wiki/dav1d.jsonld
translations:
  en: https://mimirwiki.com/wiki/dav1d
  ko: https://mimirwiki.com/ko/wiki/dav1d
  ja: https://mimirwiki.com/ja/wiki/dav1d
  es: https://mimirwiki.com/es/wiki/dav1d
  de: https://mimirwiki.com/de/wiki/dav1d
  fr: https://mimirwiki.com/fr/wiki/dav1d
  pt: https://mimirwiki.com/pt/wiki/dav1d
  ru: https://mimirwiki.com/ru/wiki/dav1d
  it: https://mimirwiki.com/it/wiki/dav1d
  hi: https://mimirwiki.com/hi/wiki/dav1d
  ar: https://mimirwiki.com/ar/wiki/dav1d
---

> Canonical page: [https://mimirwiki.com/zh/wiki/dav1d](https://mimirwiki.com/zh/wiki/dav1d)

# dav1d（AV1 解码器）

> dav1d 是一款由 VideoLAN、VLC 和 FFmpeg 贡献者在 AOMedia 支持下构建的免费开源 AV1 软件解码器。它可在 Firefox 和 Chrome 等浏览器、VLC 和 FFmpeg 等媒体工具、Android 12 及以上版本设备，以及 Meta 和 Netflix 的应用程序中实现基于 CPU 的快速 AV1 播放。1.6.0 版本（“Concorde”，2026-12-26）引入了基本无锁的调度器，在开发者测试中使 64 线程 1080p 解码速度提升了约 40%。

dav1d 是一款面向 AV1 视频格式的开源、跨平台软件解码器，由 VideoLAN、VLC 和 FFmpeg 社区在开放媒体联盟（Alliance for Open Media，简称 AOMedia）的赞助下共同开发。其名称是“dav1d is an AV1 decoder”（dav1d 是一款 AV1 解码器）的递归缩写。dav1d 采用 C99 和手工调优的汇编语言编写，可在缺乏专用硬件解码能力时，在桌面、移动和嵌入式设备的通用 CPU 上解码 AV1 视频。2026年12月26日发布的 1.6.0 版本（代号“Concorde”）重构了任务调度器，以减少高核心数处理器上的线程争用。

**别名:** libdav1d, dav1d 解码器

## 关键事实

- **最新版本:** 1.6.0（“Concorde”），2026-12-26 (截至 2026-12-27) [1]
- **许可证:** BSD 2-Clause（二条款 BSD 许可证） [4]
- **编程语言与构建工具:** C99 与汇编语言；Meson 与 Ninja [4]
- **1.6.0 版 64 线程 1080p 解码性能:** 采用新调度器后速度提升约 40%（开发者实测） (截至 2026-12-26) [1]
- **后续项目:** dav2d（AV2 解码器，2026-05-31 公布） [12]

## 事实摘要

- **全称:** dav1d is an AV1 decoder [3]
- **开发者:** VideoLAN、VLC 和 FFmpeg 社区（AOMedia 赞助） [3]
- **首次公布:** 2018-10-01 [3]
- **首个正式版本:** 0.1.0（“Gazelle”），2018-12-11 [16]
- **最新版本:** 1.6.0（“Concorde”），2026-12-26 (截至 2026-12-27) [1]
- **上一版本:** 1.5.5（“Sonic”），2026-11-27 [2]
- **许可证:** BSD 2-Clause（二条款 BSD 许可证） [4]
- **编程语言:** C99 与 SIMD 汇编语言 [4]
- **构建系统:** Meson 与 Ninja [4]
- **格式支持范围:** 全部 AV1 特性；8、10 和 12 位色深；4:2:0、4:2:2、4:4:4 及单色（monochrome） [16]
- **已修复漏洞:** CVE-2024-1580（于 1.4.0 版本修复） [2]

## dav1d 在 AV1 视频播放中的作用

AV1 是由开放媒体联盟（Alliance for Open Media）发布的免版税视频编解码器，dav1d 可直接在设备的 CPU 上对其进行解码。[3][5] VideoLAN 主席让-巴蒂斯特·肯普夫（Jean-Baptiste Kempf）于 2018年10月1日介绍了该项目，并指出 AV1 的参考解码器只是一个研究性质的代码库，存在大量有待改进之处。[3] VideoLAN、VLC 和 FFmpeg 背后的社区将 dav1d 打造为一款体积小巧、运行快速、具备良好多线程支持，且可跨操作系统与处理器架构移植的解码器。[3][4]

在 AV1 格式问世之初，许多设备都没有配备 AV1 硬件解码器，尤其是中低端手机至今仍常缺乏此类硬件支持，因此浏览器和视频应用需要依靠软件在 CPU 上解码 AV1。[5][8] dav1d 支持完整的 AV1 规范，涵盖 8 位、10 位和 12 位色深，以及 4:2:0、4:2:2、4:4:4 和单色配置（profile）。[16] 该软件采用 C99 编写并包含针对特定架构的汇编优化，使用 Meson 和 Ninja 构建，并以宽松的二条款 BSD 许可证（BSD 2-Clause）分发，便于开源软件和专有软件将其嵌入其中。[3][4]

## dav1d 的应用范围

dav1d 在主流网页浏览器、移动操作系统、媒体框架和流媒体应用中担任默认或内置的软件 AV1 解码器。[5][8][9] 在 2026年7月17日发布的 1.5.4 版本公告中，开发者让-巴蒂斯特·肯普夫估计 dav1d“可能正运行在数十亿台设备上”。[15] AOMedia 同样将 Google Chrome、Safari、Mozilla Firefox、Microsoft Edge、Android、iOS、Windows、macOS、Linux、FFmpeg 和 VLC 列为使用该代码库的平台与工具。[5]

| 软件或平台 | dav1d 的作用 | 启用或报道日期 |
| --- | --- | --- |
| Mozilla Firefox | 自 Firefox 67 起成为桌面端（Windows、macOS、Linux）默认的 AV1 解码器 | 2019年5月[9] |
| Netflix Android 应用 | 支持 10 位视频流的软件 AV1 播放 | 2020-02-05[11] |
| Meta（Facebook 与 Instagram Reels） | 经基准测试评估后选定，用作 iOS 和 Android 视频播放器中的 AV1 解码器 | 2023-02-21[10] |
| Android 12 及更高版本 | 通过 2024年3月的 Google Play 系统更新推送；初期需由应用主动选择启用 | 2024-04-19 报道[8] |
| Chrome、Safari、Firefox、Edge | 网页浏览器 AV1 播放（据 AOMedia 概览） | 2026-04-29 概览[5] |
| VLC | AV1 播放（据 AOMedia 概览） | 2026-04-29 概览[5] |
| FFmpeg | `libdav1d` 解码器，可在构建时通过 `--enable-libdav1d` 启用 | FFmpeg 文档，核实于 2026-12-27[17] |

## dav1d 1.6.0 Concorde 的变更与性能表现

代号为“Concorde”的 dav1d 1.6.0 于 2026年12月26日发布，是 Concorde 系列的首个版本。[1][2] 该版本包含来自 8 位贡献者的 137 次提交，其中超过 100 次由亨里克·格拉姆纳（Henrik Gramner）编写。[1] 其核心工程变更是将原有的任务调度器替换为基本无锁（mostly lock-free）的设计：采用显式内存顺序（memory ordering）来追踪进度，使用无锁的待处理任务栈，取消了逐帧互斥锁（per-frame mutex），并且仅在任务就绪时才发送线程唤醒信号。[1][2] 根据版本发布公告，这些改进使 64 线程下的线程上下文切换次数降至原先的二十分之一。[1]

此次更新还改为在重建阶段（reconstruction pass）而非熵解码阶段（entropy-decoding pass）构建环路滤波掩码（loop filter masks），从而使下一帧能够更早开始处理。[1][2] 两个阶段之间保留的块信息现在被紧凑打包为每块 8、16 或 24 字节，使该缓冲区的体积缩小为原来的四分之一。[1] 结合体积更小的调色板、环路滤波级别和概率表，在开启帧级多线程（即同时解码多个帧）的情况下，1080p 视频解码的峰值内存占用降低了 6% 至 17%；在开发者的测试中，AMD Ryzen 7950X 上的解码速度也提升了 2% 至 3%。[1] 其他优化还涵盖 x86 AVX2 胶片颗粒（film grain）处理、AArch64 胶片颗粒及高色深预测与运动代码、空掩码环路滤波跳过、受限方向增强滤波器（CDEF）跳过，以及命令行界面（CLI）参数处理。[2]

下表中的速度提升数据来自 dav1d 开发者在使用新调度器前后对一段 1080p 视频片段的解码测试；Phoronix 和 Linuxiac 也报道了相同的数据。[1][6][7] 在使用旧调度器时，解码速度在超过 12 线程后几乎停止增长，并在超过 32 线程后出现下降。[1] 发布公告指出，在其他设备上测试所得的数值会有所不同。[1]

| 线程数 | 采用新调度器后的速度提升（1080p 片段） | 测试方 |
| --- | --- | --- |
| 4 或 8 线程 | 速度提升约 2% 至 3% | dav1d 开发者[1] |
| 32 线程 | 速度提升约 12% | dav1d 开发者[1] |
| 64 线程 | 速度提升约 40%，上下文切换减少至原来的二十分之一 | dav1d 开发者[1] |

## dav1d 版本发布历史

继 2018年10月1日对外公布后，dav1d 于 2018年12月11日迎来了首个正式版本 0.1.0（代号“Gazelle”），完整支持最高 12 位色深的 AV1 规范。[3][16] 在代号为“Sonic”的 1.5.x 分支开发期间，工作重点主要集中在可移植性、对 RISC-V 等较新指令集架构的支持，以及对 ARM 和 x86 平台的持续维护。[15] 1.5.4 版本于 2026年7月17日发布，1.5.5 版本于 2026年11月27日推出，紧接着便是 2026年12月26日发布的 1.6.0 版本。[1][2][15]

截至 2026年12月27日，VideoLAN 项目页面列出的最新版本仍为 1.5.4，而源代码仓库中的 `NEWS` 更新日志则已收录了 1.5.5 和 1.6.0 的内容。[2][4] 1.6.0 版本中的错误修复还解决了空间层（spatial layer）输出、解码错误报告、负步长（negative strides）导致的越界访问、x86-32 架构下栈未对齐引发的崩溃，以及对超大帧尺寸和无效分块组（tile groups）的拒绝处理等问题。[2]

## 安全更新、rav1d 与后续项目 dav2d

复杂的视频解码器需要处理不受信任的媒体流，因此其内存安全漏洞一直受到密切追踪。[14] CVE-2024-1580 记录了 dav1d 中的一个整数溢出漏洞，该漏洞由帧尺寸极大的视频触发，可能导致内存损坏。[13] dav1d 更新日志显示该问题已在 1.4.0 版本中修复，美国国家漏洞数据库（NVD）中的条目也建议用户升级至 1.4.0 以上版本。[2][13] NVD 上针对该漏洞的 CVSS 3.1 基础评分因评估机构而异：美国国家标准与技术研究院（NIST）评分为 8.8（高危），而报告该漏洞的 Google 则评分为 5.9（中危）。[13]

有两个相关项目衍生自 dav1d。[12][14] 其一，互联网安全研究小组（ISRG）旗下的 Prossimo 计划与 Immunant 共同创建了 **rav1d**，这是一个内存安全的 Rust 移植版本，它将 dav1d 的 C 语言代码转写为 Rust，同时复用了现有的手工调优汇编例程。[14] 其二，VideoLAN 于 2026年5月31日公布了 **dav2d**，这是一个面向下一代 AV2 视频编解码器的独立开源解码器，采用相同风格的 BSD 许可证。[12] 肯普夫在 1.6.0 版本的发布公告中写道，目前大部分开发精力已转向 dav2d，但 dav1d 仍会继续保留，因为 AV1“还将存在很长一段时间”。[1]

## 常见问题

### 什么是 dav1d？

dav1d 是一款针对 AV1 视频格式的免费开源软件解码器，由 VideoLAN、VLC 和 FFmpeg 社区在开放媒体联盟（Alliance for Open Media）赞助下采用 C99 和汇编语言编写。它遵循二条款 BSD 许可证（BSD 2-Clause）在 CPU 上运行，可在桌面设备、手机和各类应用程序中实现快速的 AV1 视频播放。 [3][4]

### 哪些程序和操作系统使用了 dav1d？

dav1d 被应用于 VLC、FFmpeg（通过其 `libdav1d` 解码器）、桌面版 Firefox（自 2019年5月发布的 Firefox 67 起成为默认解码器）、Android 12 及更新版本的设备（自 2024年3月 Google Play 系统更新起）、Meta 旗下的 Facebook 和 Instagram Reels 应用，以及 Netflix Android 应用。此外，AOMedia 列出的采用方还包括 Chrome、Safari、Edge、iOS、Windows、macOS 和 Linux。 [5][8][9][10][11][17]

### dav1d 1.6.0 的速度提升了多少？

在开发者自身针对一段 1080p 视频片段进行的测试中，dav1d 1.6.0 的新调度器使 64 线程下的解码速度提升了约 40%，32 线程下提升了约 12%，4 或 8 线程下提升了 2% 至 3%。在开启帧级多线程时，1080p 解码的峰值内存占用下降了 6% 至 17%。开发者同时指出，不同机器上的实测数据会有所差异。 [1]

### 没有 AV1 硬件解码器的手机也能播放 AV1 视频吗？

可以。没有 AV1 硬件解码器的手机可以借助 dav1d 等软件解码器，通过 CPU 解码 AV1 视频。Android 12 及更新版本的设备已通过 2024年3月的 Google Play 系统更新获得了 dav1d；据 9to5Google 报道，大多数此类设备可通过这种方式以每秒 30 帧的速度播放至少 720p 的视频，不过初期需要应用程序主动选择启用该功能。 [5][8]

### dav1d 与 dav2d 有何不同？

dav1d 用于解码 2018年定稿的 AV1 视频格式，而 dav2d 是 VideoLAN 于 2026年5月31日公布的新项目，旨在解码开放媒体联盟推出的下一代编解码器 AV2。两者均采用 BSD 风格的开源许可证，且在开发 dav2d 的同时，dav1d 仍将继续得到维护。 [1][12]

## 可引用的句子

- dav1d 是一款采用 C99 和汇编语言编写、遵循二条款 BSD 许可证（BSD 2-Clause）的开源 AV1 软件解码器。 [4]
- dav1d 1.6.0（“Concorde”）于 2026年12月26日发布，包含来自 8 位贡献者的 137 次提交，其中超过 100 次由亨里克·格拉姆纳（Henrik Gramner）提交。 [1]
- 在开发者对 1080p 视频片段的测试中，dav1d 1.6.0 引入的新调度器在 64 线程下使速度提升了约 40%，并将上下文切换次数减少至原来的二十分之一。 [1]
- dav1d 1.6.0 在开启帧级多线程时将 1080p 下的峰值内存占用降低了 6% 至 17%，并将其块信息缓冲区缩小为原来的四分之一。 [1]
- 2019年5月，Firefox 67 在 Windows、macOS 和 Linux 桌面平台上默认启用了 dav1d。 [9]
- Android 12 及更新版本的设备通过 2024年3月的 Google Play 系统更新获得了 dav1d，使大多数设备得以实现 720p30 软件解码。 [8]
- CVE-2024-1580 是一个在处理极大 AV1 帧尺寸时触发的整数溢出漏洞，已在 dav1d 1.4.0 版本中修复；该漏洞在 CVSS 3.1 下的评分分别为 NIST 给出的 8.8 分和 Google 给出的 5.9 分。 [2][13]
- VideoLAN 于 2026年5月31日公布了开源 AV2 解码器 dav2d，延续了自 dav1d 开启的开发工作。 [12]

## 时间线

- 2018-10-01: 让-巴蒂斯特·肯普夫（Jean-Baptiste Kempf）代表 VideoLAN、VLC 和 FFmpeg 社区公开介绍 dav1d。 [3]
- 2018-12-11: 首个正式版本 dav1d 0.1.0（“Gazelle”）发布，全面支持包括 12 位色深在内的 AV1 规范。 [16]
- 2019-05: Firefox 67 在桌面平台上将 dav1d 设为默认 AV1 解码器。 [9]
- 2020-02-05: Netflix 开始在 Android 端使用 dav1d 播放 10 位 AV1 流媒体视频。 [11]
- 2023-02-21: Meta 详细介绍了将 dav1d 部署为 Facebook 和 Instagram Reels 应用级 AV1 解码器的过程。 [10]
- 2024-02-19: 已在 dav1d 1.4.0 中修复的整数溢出漏洞 CVE-2024-1580 在 NVD 上公布。 [2][13]
- 2024-04-19: 9to5Google 报道 dav1d 通过 2024年3月的 Google Play 系统更新推送至 Android 12 及更高版本设备。 [8]
- 2024-09-09: ISRG Prossimo 发表了关于 rav1d（将 dav1d 的 C 代码移植至 Rust 的项目）的首篇技术文章。 [14]
- 2026-05-31: VideoLAN 公布面向 AV2 的开源解码器 dav2d。 [12]
- 2026-07-17: dav1d 1.5.4 发布，包含针对 RISC-V 和 ARM 的优化。 [15]
- 2026-11-27: dav1d 1.5.5（“Sonic”）发布，包含针对 CDEF 和运动矢量的优化。 [2]
- 2026-12-26: dav1d 1.6.0（“Concorde”）推出，配备基本无锁的任务调度器。 [1]

## 来源

1. dav1d 1.6.0 Concorde. Jean-Baptiste Kempf Blog. 发布于 2026-12-26. https://jbkempf.com/blog/2026/dav1d-1.6.0/ (访问于 2026-12-27; tier 3: official site)
2. NEWS. VideoLAN (GitHub mirror of dav1d). https://github.com/videolan/dav1d/blob/master/NEWS (访问于 2026-12-27; tier 3: official site)
3. Introducing dav1d: a new AV1 decoder. Jean-Baptiste Kempf Blog. 发布于 2018-10-01. https://jbkempf.com/blog/Introducing-dav1d/ (访问于 2026-12-27; tier 3: official site)
4. dav1d is an AV1 decoder. VideoLAN. https://www.videolan.org/projects/dav1d.html (访问于 2026-12-27; tier 3: official site)
5. What is dav1d - and Why it Matters. Alliance for Open Media. 发布于 2026-04-29. https://aomedia.org/blog%20posts/What-is-dav1d-and-Why-it-Matters/ (访问于 2026-12-27; tier 3: official site)
6. Dav1d 1.6 Released With Much Greater Scalability For Today's High Core Count CPUs. Phoronix. 发布于 2026-12-27. https://www.phoronix.com/news/dav1d-1.6-Released (访问于 2026-12-27; tier 2: academic or news)
7. VideoLAN Releases dav1d 1.6 With Faster AV1 Decoding. Linuxiac. 发布于 2026-12-27. https://linuxiac.com/videolan-releases-dav1d-1-6-with-faster-av1-decoding/ (访问于 2026-12-27; tier 2: academic or news)
8. Android adds new software-based AV1 decoder to most devices, YouTube uses it. 9to5Google. 发布于 2024-04-19. https://9to5google.com/2024/04/19/android-av1-software-decoder/ (访问于 2026-12-27; tier 2: academic or news)
9. Firefox brings you smooth video playback with the world's fastest AV1 decoder. Mozilla Hacks. 发布于 2019-05-23. https://hacks.mozilla.org/2019/05/firefox-brings-you-smooth-video-playback-with-the-worlds-fastest-av1-decoder/ (访问于 2026-12-27; tier 3: official site)
10. How Meta brought AV1 to Reels. Engineering at Meta. 发布于 2023-02-21. https://engineering.fb.com/2023/02/21/video-engineering/av1-codec-facebook-instagram-reels/ (访问于 2026-12-27; tier 3: official site)
11. Netflix Now Streaming AV1 on Android. Netflix TechBlog. 发布于 2020-02-05. https://netflixtechblog.com/netflix-now-streaming-av1-on-android-d5264a515202 (访问于 2026-12-27; tier 3: official site)
12. Let dav2d be. Jean-Baptiste Kempf Blog. 发布于 2026-05-31. https://jbkempf.com/blog/2026/dav2d/ (访问于 2026-12-27; tier 3: official site)
13. CVE-2024-1580 Detail. NIST National Vulnerability Database. 发布于 2024-02-19. https://nvd.nist.gov/vuln/detail/CVE-2024-1580 (访问于 2026-12-27; tier 1: government or public registry)
14. Porting C to Rust for a Fast and Safe AV1 Media Decoder. ISRG Prossimo. 发布于 2024-09-09. https://www.memorysafety.org/blog/porting-c-to-rust-for-av1/ (访问于 2026-12-27; tier 3: official site)
15. dav1d 1.5.4. Jean-Baptiste Kempf Blog. 发布于 2026-07-17. https://jbkempf.com/blog/2026/dav1d-1.5.4/ (访问于 2026-12-27; tier 3: official site)
16. First release of dav1d, the AV1 decoder. Jean-Baptiste Kempf Blog. 发布于 2018-12-11. https://jbkempf.com/blog/First-release-of-dav1d/ (访问于 2026-12-27; tier 3: official site)
17. FFmpeg Codecs Documentation (libdav1d). FFmpeg. https://ffmpeg.org/ffmpeg-codecs.html (访问于 2026-12-27; tier 3: official site)

## 引用本页

Mimirwiki. "dav1d（AV1 解码器）." 版本 894c9ace, 2026-12-27. https://mimirwiki.com/zh/wiki/dav1d
---

Canonical page: [https://mimirwiki.com/zh/wiki/dav1d](https://mimirwiki.com/zh/wiki/dav1d)
