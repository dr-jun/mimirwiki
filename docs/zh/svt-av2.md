---
title: "SVT-AV2（面向 AV2 的可扩展视频技术，Scalable Video Technology for AV2）"
subtitle: "面向 AOMedia AV2 视频格式的开源 BSD-3-Clause-Clear 软件编码器，于 2026 年 12 月发布首个正式版本 v0.1"
canonical_url: https://mimirwiki.com/zh/wiki/svt-av2
language: zh
page_class: entity
revision_sha256: f202648705e597f83848228bd3ae655dbab90ea8138e5ce93c8bc8af067d560d
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/zh/wiki/svt-av2.md
  txt: https://mimirwiki.com/zh/wiki/svt-av2.txt
  json: https://mimirwiki.com/zh/wiki/svt-av2.json
  jsonld: https://mimirwiki.com/zh/wiki/svt-av2.jsonld
translations:
  en: https://mimirwiki.com/wiki/svt-av2
  ko: https://mimirwiki.com/ko/wiki/svt-av2
  ja: https://mimirwiki.com/ja/wiki/svt-av2
  es: https://mimirwiki.com/es/wiki/svt-av2
  de: https://mimirwiki.com/de/wiki/svt-av2
  fr: https://mimirwiki.com/fr/wiki/svt-av2
  pt: https://mimirwiki.com/pt/wiki/svt-av2
  ru: https://mimirwiki.com/ru/wiki/svt-av2
  it: https://mimirwiki.com/it/wiki/svt-av2
  hi: https://mimirwiki.com/hi/wiki/svt-av2
  ar: https://mimirwiki.com/ar/wiki/svt-av2
---

> Canonical page: [https://mimirwiki.com/zh/wiki/svt-av2](https://mimirwiki.com/zh/wiki/svt-av2)

# SVT-AV2（面向 AV2 的可扩展视频技术，Scalable Video Technology for AV2）

> 继 AOMedia 于 2026 年 5 月 28 日发布 AV2 v1.0.0 规范与 libavm 参考代码后，SVT-AV2 代码仓库（创建于 2026 年 3 月 26 日）于 2026 年 12 月开放公众测试，并打上了首个正式版本标签 v0.1（提交哈希 3864e44），标签日期为 2026 年 12 月 22 日，于 2026 年 12 月 25 日（01:19 UTC）在 GitHub 正式发布。SVT-AV2 v0.1 支持 8 位与 10 位 YUV/Y4M 输入的随机访问（VOD，视频点播）编码、从 MRS（-2）到 M5 的预设档位（默认为 M5）以及多视角编码（2 至 4 视角），可生成经 libavm v1.0.0 逐位精确（bit-exact）验证的 IVF 或原始 OBU 输出。截至 2026 年 12 月 26 日，该仓库在 GitHub 上拥有 250 颗星（stars）、18 次分支（forks）及 27 个未决问题（open issues）；胶片颗粒合成、HDR 元数据、实时模式与无损编码等功能暂未支持。独立的 BD-rate 与编码速度基准测试结果仍有待确认。

SVT-AV2（Scalable Video Technology for AV2，面向 AV2 的可扩展视频技术）是一款针对开放媒体联盟（Alliance for Open Media，AOMedia）AV2 视频编码规范的开源软件视频编码器，由 AOMedia 软件实现工作组（Software Implementation Working Group，SIWG）负责开发。该项目以 BSD 三条款清晰许可证（BSD 3-Clause Clear License）分发，基于 SVT-AV1 架构构建，并提供均命名为 svtav2 的编码器库与命令行工具。

**别名:** 面向 AV2 的可扩展视频技术（Scalable Video Technology for AV2）, svtav2, AOMediaCodec/SVT-AV2, AV2 编码器

## 关键事实

- **所属工作组:** AOMedia 软件实现工作组（SIWG） [5]
- **开源许可:** BSD 3-Clause Clear License + AOMedia 专利许可证 1.0（AOMedia Patent License 1.0） [6]
- **首个正式版本:** v0.1（2026 年 12 月 22 日打标；2026 年 12 月 25 日 01:19 UTC 发布；提交 3864e44） [3]
- **二进制 / 库名称:** svtav2（命令行工具与编码器库） [1]
- **GitHub 指标:** 250 stars、18 forks、27 个未决问题（截至 2026 年 12 月 26 日） (截至 2026-12-26) [2]
- **底层编解码规范:** AV2 v1.0.0（由 AOMedia 于 2026 年 5 月 28 日发布） [8]

## 事实摘要

- **名称:** SVT-AV2 (svtav2) [5]
- **所属组织:** 开放媒体联盟（Alliance for Open Media，SIWG） [5]
- **主要语言:** C（含 x86-64 与 AArch64 SIMD 优化） [2]
- **许可证:** BSD 3-Clause Clear License [6]
- **仓库创建时间:** 2026 年 3 月 26 日 [2]
- **最新版本:** v0.1（标签日期 2026-12-22；发布日期 2026-12-25） [4]
- **码流参考标准:** libavm v1.0.0（AV2 规范） [5]
- **支持平台（CI）:** Linux、macOS、Windows（64 位 x86-64 与 AArch64） [7]

## 与 SVT-AV1 及 AV2 规范的关系

SVT-AV2 基于继承自 SVT-AV1（由英特尔联合 Netflix 创立，并于 2020 年 8 月被 AOMedia SIWG 采纳）的多线程、基于进程的可扩展视频技术（Scalable Video Technology，SVT）架构，实现了 AOMedia 的下一代 **AV2** 视频编码格式。[5] AOMedia 于 **2026 年 5 月 28 日**发布了 **AV2 码流与解码过程规范 v1.0.0**（AV2 Bitstream & Decoding Process Specification v1.0.0）及其 `avm` 参考软件，重点强调了更高压缩效率、流媒体传输、广播电视、视频会议、AR/VR、分屏传输以及增强屏幕内容处理等目标。[8][9]

SVT-AV2 面向生产级视频点播（VOD）、实时通信（RTC）、直播流媒体及静态图像应用，其编码器库与命令行应用程序均以 `svtav2` 命名发布。[5] 科技媒体 Phoronix 的独立报道指出，英特尔（Intel）与合作伙伴机构作为正式的 AOMedia 项目主导了该开发工作，并将其定位为 SVT-AV1 的演进继任路线。[10][11]

## 2026 年 12 月 v0.1 版本发布与当前功能范围

继 2026 年 12 月 19 日报道的 `v0.1-rc2` 等早期候选发布版之后，`AOMediaCodec/SVT-AV2` 推出了首个正式版本 **`v0.1`**，该版本于 2026 年 12 月 22 日打上标签（提交哈希 `3864e44`，经 Christopher Degawa GPG 签名验证），并于 2026 年 12 月 25 日 01:19 UTC 在 GitHub 正式发布。[3][4][11] `v0.1` 的完整更新日志包括：

- **编码器（Encoder）**：单遍可变码率（One-pass VBR）根据大帧码率超调（overshoot）幅度扩大了最大量化参数（q）范围（#609）；优化了利用 U/V 系数相关性的跨分量变换（Cross-component transform，CCTX）以及帧间二次变换（Inter Secondary Transform，IST）（#612）。[4]
- **Arm 平台**：为光流细化（optical-flow refinement）新增了高位深双三次梯度插值的 Neon 指令集实现（#611）。[4]
- **构建与持续集成（Build and CI）**：从 `avm` 重新导入了 `PATENTS` 文件，并将 `PATENTS.md` 重命名为 `PATENTS`（#610）；派生仓库（fork）的拉取请求构建改为检出精确的 PR 头部提交（head commit），并在圆锥模式（cone mode）下定位编译操作（#613）。[4]

根据仓库 README 文档，`v0.1` 已通过针对 `libavm v1.0.0` 的逐位精确重建验证，支持 **随机访问（VOD）** 编码，提供 **MRS（-2）、MR（-1）、M0 至 M5**（默认 M5）预设档位；码率控制支持 CRF（默认）、CQP、受限 CRF（capped CRF）以及单遍/双遍 VBR（CBR 仅在实验性低延迟模式下可用）；支持 **8 位/10 位**原始 YUV 或 Y4M 输入（4:2:0、4:2:2、4:4:4）、**2 至 4 路多视角流**，以及 IVF 或原始 OBU 输出。[5] **暂未支持**的功能包括胶片颗粒合成（film grain synthesis）、HDR 元数据、色彩描述信令（color description signaling）、缩放/参考帧缩放（resize/reference scaling）、切换帧（switch frames）、无损编码、分割（`--aq-mode 1`、ROI 映射图）以及实时（`--rtc`）模式；上游 FFmpeg、GStreamer、HandBrake 与 libavif 尚未集成 SVT-AV2（仓库 `ffmpeg_plugin/` 目录中提供了一套针对 FFmpeg n9.0 的补丁系列）。[5][11]

## 构建要求、SIMD 支持与许可协议

SVT-AV2 使用 CMake 构建，且仅限 64 位平台（不支持 32 位目标平台）；在 x86-64 平台上构建还需安装 NASM。[5][7] 持续集成测试覆盖了 **Linux x86-64**（GCC、Clang）、基于 Apple Silicon 与 x86-64 的 **macOS**（Apple Clang）以及 **Windows x86-64**（Visual Studio 2019、MinGW-w64 GCC）。[7]

运行时 CPU 调度会自动选择硬件支持的最快 SIMD 实现：在 x86-64 上支持 **SSE2、SSSE3、SSE4.1、AVX2 与 AVX-512**；在 AArch64 上支持 **Neon**（含 RDM、DotProd、I8MM）、**SVE** 与 **SVE2**。[7] 官方文档建议使用多核处理器并配合 AVX2 或 Neon 指令集，同时指出根据分辨率、前瞻（lookahead）帧数及并行级别（`--lp`，0 至 6）的不同，MRS 至 M0 预设即使在处理短小视频片段时也可能消耗超过 1 GB 内存。[7]

该编码器采用 **BSD 三条款清晰许可证（BSD 3-Clause Clear License）**（版权所有 2021，Alliance for Open Media）授权，允许在保留声明的前提下进行商业再分发，但在该 BSD 许可文件内部明确声明**不授予任何明示或暗示的专利许可**；仓库 README 指出该项目同时搭配 **开放媒体联盟专利许可证 1.0（Alliance for Open Media Patent License 1.0）** 使用。[5][6]

## 仓库动态与待确认事项

截至 2026 年 12 月 26 日，`AOMediaCodec/SVT-AV2` 的 GitHub API 快照记录为 **250 颗星（stars）**、**18 次分支（forks）**、**14 名关注者（watchers）** 以及 **27 个未决问题（open issues）**（创建于 2026 年 3 月 26 日；主要语言为 C）。[2] 此外，`README.md` 指出该项目目前最多同时保持 10 个处于开启状态的拉取请求（pull requests），并在遵循 AOMedia 相关政策的前提下欢迎经过严格审查的 AI 辅助代码贡献。[5]

截至 2026 年 12 月 26 日，尚无已公开发表的对比 SVT-AV2 `v0.1` 与 SVT-AV1 或 `libavm` 的**独立 BD-rate 压缩效率或编码速度基准测试**（Phoronix 指出初步的 CPU 测试于 12 月 25 日才刚刚启动），且所引述的资料中也尚未确认**商用硬件 AV2 解码器的推出时间表**。[5][10]

## 常见问题

### SVT-AV2 与 SVT-AV1 有何不同？AV2 规范是何时发布的？

SVT-AV2 针对 AOMedia 更新一代的 AV2 视频编解码标准，同时复用了由 SVT-AV1 引入的多线程 SVT 架构。AOMedia 于 2026 年 5 月 28 日发布了 AV2 v1.0.0 规范及参考软件。 [5][8]

### 首个正式版本 SVT-AV2 v0.1 有哪些更新内容？

SVT-AV2 v0.1（2026 年 12 月 22 日打标）针对大幅码率超调扩大了单遍 VBR 的最大量化参数（q）范围（#609），优化了 CCTX 与 IST 变换（#612），新增了 Arm Neon 高位深双三次梯度插值（#611），导入了 avm 的专利文件并将 PATENTS.md 重命名为 PATENTS（#610），同时修复了派生仓库（fork）PR 的持续集成检出问题（#613）。 [4]

### SVT-AV2 可以包含在商业流媒体软件中吗？

可以。依据 BSD 3-Clause Clear License 条款（以及 README 中提及的 AOMedia Patent License 1.0），只要保留版权声明与免责声明即可用于商业软件。但需注意 v0.1 属于早期版本，其命令行选项、输出及 API 可能会在不同代码提交之间发生变动。 [5][6]

### SVT-AV2 的编码器库和命令行工具名称是什么？

其编码器库与命令行可执行文件均命名为 svtav2。 [1][5]

### v0.1 版本支持哪些平台、CPU 和功能，又缺少哪些功能？

SVT-AV2 支持在 64 位 Linux、macOS 和 Windows 上构建，并支持 x86-64（最高至 AVX-512，需 NASM）与 AArch64（Neon、SVE、SVE2）SIMD 指令集。目前已支持随机访问（VOD）8/10 位编码与 2 至 4 路多视角流；暂未包含胶片颗粒合成、HDR 元数据、无损编码、分割、实时模式，也尚未获得上游 FFmpeg 或 HandBrake 的原生集成支持。 [5][7]

## 可引用的句子

- SVT-AV2 v0.1（提交哈希 3864e44，2026 年 12 月 22 日打标，2026 年 12 月 25 日发布）是 AOMedia SIWG 软件 AV2 编码器的首个正式发布版本。 [3][4]
- AOMedia 于 2026 年 5 月 28 日发布了 AV2 v1.0.0 规范与 libavm 参考代码。 [8]
- SVT-AV2 基于 BSD 三条款清晰许可证（声明不授予专利许可）分发，并配合 README 中引用的 AOMedia 专利许可证 1.0 使用。 [5][6]
- 截至 2026 年 12 月 26 日，AOMediaCodec/SVT-AV2 在 GitHub 上拥有 250 颗星、18 次分支和 27 个未决问题；独立的 BD-rate 与速度基准测试结果尚未确认。 [2][10]

## 时间线

- 2020-08: 前代项目 SVT-AV1 被 AOMedia 软件实现工作组（SIWG）正式采纳。 [5]
- 2026-03-26: AOMediaCodec/SVT-AV2 GitHub 代码仓库创建。 [2]
- 2026-05-28: AOMedia 发布 AV2 码流与解码过程规范 v1.0.0 及 AVM 参考代码。 [8]
- 2026-12-19: Phoronix 报道 SVT-AV2 以候选发布版 v0.1-rc2 早期公开可用。 [11]
- 2026-12-22: SVT-AV2 v0.1（提交 3864e44）打上首个正式版本标签。 [3]
- 2026-12-25: SVT-AV2 v0.1 在 GitHub Releases 正式发布（01:19 UTC），并获 Phoronix 报道。 [4][10]

## 来源

1. AOMediaCodec/SVT-AV2 GitHub Repository. GitHub / Alliance for Open Media. https://github.com/AOMediaCodec/SVT-AV2 (访问于 2026-12-26; tier 3: official site)
2. AOMediaCodec/SVT-AV2 GitHub REST API Metadata. GitHub. https://api.github.com/repos/AOMediaCodec/SVT-AV2 (访问于 2026-12-26; tier 3: official site)
3. SVT-AV2 Release [v0.1] - 2026-12-22. GitHub / Alliance for Open Media. 发布于 2026-12-22. https://github.com/AOMediaCodec/SVT-AV2/releases/tag/v0.1 (访问于 2026-12-26; tier 3: official site)
4. SVT-AV2 v0.1 Release JSON (GitHub API). GitHub. 发布于 2026-12-25. https://api.github.com/repos/AOMediaCodec/SVT-AV2/releases/tags/v0.1 (访问于 2026-12-26; tier 3: official site)
5. SVT-AV2 README.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/README.md (访问于 2026-12-26; tier 3: official site)
6. SVT-AV2 LICENSE.md (BSD 3-Clause Clear License). GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/LICENSE.md (访问于 2026-12-26; tier 3: official site)
7. SVT-AV2 System-Requirements.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/Docs/System-Requirements.md (访问于 2026-12-26; tier 3: official site)
8. AV2 Specification v1.0.0. Alliance for Open Media. 发布于 2026-05-28. https://av2.aomedia.org/ (访问于 2026-12-26; tier 3: official site)
9. Alliance for Open Media Official Website. Alliance for Open Media. https://aomedia.org/ (访问于 2026-12-26; tier 3: official site)
10. SVT-AV2 v0.1 Tagged As First Official Release. Phoronix. 发布于 2026-12-25. https://www.phoronix.com/news/SVT-AV2-0.1 (访问于 2026-12-26; tier 2: academic or news)
11. SVT-AV2 Available For Testing As First Open-Source AV2 Encoder. Phoronix. 发布于 2026-12-19. https://www.phoronix.com/news/SVT-AV2-Available (访问于 2026-12-26; tier 2: academic or news)

## 引用本页

Mimirwiki. "SVT-AV2（面向 AV2 的可扩展视频技术，Scalable Video Technology for AV2）." 版本 f2026487, 2026-12-26. https://mimirwiki.com/zh/wiki/svt-av2
---

Canonical page: [https://mimirwiki.com/zh/wiki/svt-av2](https://mimirwiki.com/zh/wiki/svt-av2)
