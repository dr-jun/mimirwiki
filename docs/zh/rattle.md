---
title: "Rattle"
subtitle: "Anthropic 推出的研究预览版编程语言，用于对 x86-64 Linux 二进制文件进行形式化验证"
canonical_url: https://mimirwiki.com/zh/wiki/rattle
language: zh
page_class: entity
revision_sha256: e8d0ef4c2479ed441b2f38771d6d732c5dea610652475e11fd316c3d06d3d480
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/rattle.md
  txt: https://mimirwiki.com/zh/wiki/rattle.txt
  json: https://mimirwiki.com/zh/wiki/rattle.json
  jsonld: https://mimirwiki.com/zh/wiki/rattle.jsonld
translations:
  en: https://mimirwiki.com/wiki/rattle
  ko: https://mimirwiki.com/ko/wiki/rattle
  ja: https://mimirwiki.com/ja/wiki/rattle
  es: https://mimirwiki.com/es/wiki/rattle
  de: https://mimirwiki.com/de/wiki/rattle
  fr: https://mimirwiki.com/fr/wiki/rattle
  pt: https://mimirwiki.com/pt/wiki/rattle
  ru: https://mimirwiki.com/ru/wiki/rattle
  it: https://mimirwiki.com/it/wiki/rattle
  hi: https://mimirwiki.com/hi/wiki/rattle
  ar: https://mimirwiki.com/ar/wiki/rattle
---

> Canonical page: [https://mimirwiki.com/zh/wiki/rattle](https://mimirwiki.com/zh/wiki/rattle)

# Rattle

> Rattle 是 Anthropic 的 Apache 2.0 研究预览版语言与验证工具链，于 2026 年 12 月 17 日在 GitHub 发布。它将类 Rust 语法与 AnTT 数学证明及形式化的 x86/Linux 模型相结合。其已验证的后端证明了从中间表示（MIR）到 x86-64 Linux 二进制文件的语义保持，但从源码到 MIR 的前端仍属受信任部分，且该项目未经生产环境安全审计。

Rattle 是 Anthropic 于 2026 年 12 月以研究预览版形式发布的开源、类 Rust、支持依赖类型的编程语言，用于验证 x86-64 Linux 二进制文件。它包含 Rattle 编译器、AnTT 证明助手，以及形式化的 x86 和 Linux 进程模型。Anthropic 警告称，Rattle 已不再维护，也未经过安全审计。

**别名:** anthropics/rattle, AnTT

## 关键事实

- **仓库发布:** 2026-12-17（Apache-2.0） (截至 2026-12-19) [1]
- **发布状态:** 研究预览版，已停止维护，未经审计 [1]
- **支持目标:** 仅限 x86-64 Linux [2]
- **证明助手:** AnTT（笛卡尔立方类型论） [3]
- **验证边界:** 从 MIR 到 x86-64 二进制文件（前端受信任） [1]

## 事实摘要

- **开发者:** Anthropic PBC [1]
- **仓库:** github.com/anthropics/rattle [1]
- **发布于 GitHub:** 2026年12月17日 [8]
- **许可证:** Apache License 2.0 [1]
- **状态:** 研究预览版（不再维护） [1]
- **目标平台:** x86-64 Linux（不依赖 glibc） [1]
- **语法渊源:** 类 Rust，采用 Polonius 风格的借用检查器 [1]
- **证明系统:** AnTT（笛卡尔立方类型论） [3]
- **机器模型:** x86 与 Linux 进程（基于 Lean 与 AnTT） [4]
- **GitHub 星标:** 约 2.01 万 Star，约 1.4k 个 Fork（截至 2026-12-19） (截至 2026-12-19) [1]
- **安全审计:** 无（不适用于生产环境） [1]

## Rattle 概述与研究背景

Rattle 是一种实验性系统编程语言，于 2026 年 12 月 17 日以 Apache License 2.0 许可证发布在 `anthropics/rattle` GitHub 仓库中。[1][8] Anthropic 表示，之所以开发 Rattle，是因为当大型语言模型编写大部分代码时，形式化验证将成为软件正确性与安全性的核心，而更强的模型可以将证明过程机械化，以应对日益复杂的程序。[1]

两个月前，即 2026 年 10 月 22 日，Anthropic 的前沿红队（Frontier Red Team）与 Theorem 发表研究，展示了 Claude 为 100 多个开源库生成汇编级 RISC-V 安全证明，并发现了此前未被检测到的漏洞。[6] 与早前的 RISC-V 库研究相比，Rattle 打包了一套完整的研究工具链，并明确标注为已停止维护、不接受贡献、未经安全审计。[1] 该仓库还附带两个采用 Agent Skills 格式的 AI 智能体技能文件。[1]

## Rattle 架构：编译器、AnTT 与 x86 模型

`anthropics/rattle` 仓库将项目组织为三个主要组成部分。[1]

| 目录 | 作用 | 关键细节 |
| --- | --- | --- |
| `rattle/` | 语言、编译器、标准库、示例 | 类 Rust 语法，`requires`/`ensures` 契约，自托管 O3 后端 [1][2] |
| `antt/` | 证明助手（AnTT） | 谓词式笛卡尔立方类型论，并行缓存检查，Rust 库 [3] |
| `x86-model/` | 处理器与 Linux 进程模型 | 在 Lean 与 AnTT 中定义 x86 与 Linux 进程的操作语义 [4] |

Rattle 函数使用以 AnTT 编写的 `requires` 与 `ensures` 子句标注前置条件和后置条件。[1] 例如，`Vec::at` 访问器省略了运行时边界检查，因为调用方必须在编译期证明索引位于边界之内。[1] 即便是 `unsafe` 代码块，也会与安全代码一同进行验证。[2] 要从源码编译自托管的 Rattle 编译器，Cargo 会先构建 AnTT（用 Rust 编写），AnTT 随后运行一个用 AnTT 编写的较小参考版 Rattle 编译器，编译器再重新编译自身，最终生成两个必须逐字节一致的 O3 构建产物。[2] Anthropic 将调试构建速度比 Rust 快 10 倍，以及增量重建低于 100 毫秒列为设计目标。[1][8]

## Rattle 演示与仓库产物

Rattle 仓库的 README 展示了覆盖三个组成部分的演示。[1]

- **已验证的 `zlib`：** 三种实现均满足同一份 500 行规范，其中包括手写的内联 AVX-512 汇编。[1] Anthropic 在初步基准测试中报告，整文件解压速度约为 `libdeflate` 的 1.5 倍；TokenPost 指出，这一结果来自针对单颗 AMD 芯片调优的初始自测。[1][7]
- **已验证的表达式编译器与光线追踪器：** 包括一个小型表达式语言编译器，它相对于解释器做了端到端证明；以及一个光线追踪器，从真实数物理一直验证到浮点 SIMD 与线程层面。[1]
- **AnTT 大规模证明：** Anthropic 报告已翻译并检查了 Lean 的 Mathlib 中超过 230,000 条定理，并给出广义黎曼猜想（Generalized Riemann Hypothesis）Lean 证明的 1.4 GB AnTT 翻译版本，同时明确指出该证明尚未经过同行评审。[1]
- **可执行的 x86 处理器模型：** 该形式化模型以 Lean 构建（`x86-run`），能够在四个虚拟处理器上从复位启动 Linux 直至 shell，并运行用户空间软件，包括 GCC、Python、带 JIT 的 Java、nginx 和 Doom。[1][4]

## Rattle 验证边界、威胁模型与未确认事项

Rattle 在其中级中间表示（MIR）上定义了形式语义，其已验证的后端证明了将 MIR 降级为 x86-64 Linux 可执行文件的过程保持程序语义。[1][2] 然而，表层语言目前缺乏形式语义，因此从 Rattle 源码到 MIR 的前端编译属于**受信任而非经过验证**的部分。[1][5] 正如 TokenPost 所强调的，该第一步编译中的错误可能导致证明实际适用于与开发者意图不同的程序。[7]

威胁模型列出了其他受信任组件及已知限制：AnTT 的快速内核与精化器尚未经过人工逐行审阅；自举过程信任未经验证的 AnTT Rust 构建，并将 AnTT 与 musl 静态链接进 `rattle` 可执行文件（不过后端证明仅由 AnTT 单独重新检查）；x86 与 Linux 模型是通过与硬件对照测试来验证的，并未证明其与物理处理器或内核等价。[1][2][5] Rattle 假定不存在调试器、恶意构建文件或共享缓存，也不存在对 `/proc` 自身内存的修改；并且不对栈或堆的中止、时序侧信道，或在无证明情况下运行的构建提供任何保证。[1][5] 截至 2026 年 12 月 19 日，从表层源码到机器字节的端到端验证、独立安全审计、非 Linux 或非 x86-64 目标平台，以及任何生产路线图均仍未得到确认。[1][2][5]

## 常见问题

### Rattle 是什么？

Rattle 是 Anthropic 于 2026 年 12 月以研究预览版形式发布的开源、类 Rust、支持依赖类型的系统编程语言。它将代码与 AnTT 中的数学契约及证明相结合，旨在依据形式化的 x86 与 Linux 模型验证二进制文件。 [1][3][4]

### Rattle 能否从源码到可执行文件进行端到端的形式化验证？

不能。Rattle 的已验证后端证明了从其中间表示（MIR）到 x86-64 Linux 二进制文件的语义保持，但将表层 Rattle 源码转换为 MIR 的前端步骤仍属受信任且未经验证的部分。 [1][5][7]

### 目前能否将 Rattle 用于生产环境？

不能。Anthropic 明确警告，Rattle 是已停止维护的研究预览版，Rattle 与 AnTT 中均存在已知缺陷，且未经过安全审计，不应用于生产部署或不受信任的代码。 [1][5]

### Rattle 仓库中的 AnTT 是什么？

AnTT 是 Anthropic 的证明助手，实现了谓词式笛卡尔立方类型论，受 Cubical Agda 和 cooltt 启发。它用于检查 Rattle 的契约与证明，并在该仓库中被用于检查超过 230,000 条翻译自 Lean Mathlib 的定理。 [1][3]

## 可引用的句子

- Anthropic 于 2026 年 12 月 17 日在 GitHub 上以 Apache License 2.0 许可证发布了 anthropics/rattle 仓库。 [1][8]
- Rattle 包含三个核心目录：rattle 编译器与标准库、AnTT 证明助手，以及用于 x86 和 Linux 进程的 x86-model。 [1]
- Rattle 的已验证后端证明了从 MIR 到 x86-64 Linux 可执行文件的语义保持，而从源码到 MIR 的前端仍受信任且未经验证。 [1][2][7]
- Anthropic 将 Rattle 标注为已停止维护、未经审计的研究预览版，存在已知漏洞，并建议不要用于生产环境。 [1][5]
- 仓库演示包括：在初步自测中约比 libdeflate 快 1.5 倍的已验证 zlib，以及在 AnTT 中检查的超过 230,000 条 Mathlib 定理。 [1][7]
- Rattle 目前仅支持不依赖 glibc 的 x86-64 Linux。 [1][2]

## 时间线

- 2026-10-22: Anthropic 前沿红队发布研究，展示了使用 Claude 对 100 多个开源库进行汇编级 RISC-V 形式化验证。 [6]
- 2026-12-17: Anthropic 在 GitHub 上以 Apache License 2.0 许可证发布 anthropics/rattle 研究预览版仓库。 [1][8]

## 来源

1. GitHub - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle (访问于 2026-12-19; tier 3: official site)
2. rattle/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/README.md (访问于 2026-12-19; tier 3: official site)
3. antt/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/antt/README.md (访问于 2026-12-19; tier 3: official site)
4. x86-model/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/x86-model/README.md (访问于 2026-12-19; tier 3: official site)
5. rattle/docs/THREAT_MODEL.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md (访问于 2026-12-19; tier 3: official site)
6. LLMs are making formal software verification feasible at a much larger scale. Anthropic. 发布于 2026-10-22. https://www.anthropic.com/research/formal-verification (访问于 2026-12-19; tier 3: official site)
7. Anthropic’s Rattle Preview Verifies Only the Second Compilation Step. TokenPost. 发布于 2026-12-19. https://www.tokenpost.com/news/technology/78715 (访问于 2026-12-19; tier 2: academic or news)
8. Anthropic's Rattle: A Language for Proven AI Code. CellCog. 发布于 2026-12-18. https://cellcog.ai/blog/anthropic-rattle-language/ (访问于 2026-12-19; tier 2: academic or news)

## 引用本页

Mimirwiki. "Rattle." 版本 e8d0ef4c, 2026-12-19. https://mimirwiki.com/zh/wiki/rattle
---

Canonical page: [https://mimirwiki.com/zh/wiki/rattle](https://mimirwiki.com/zh/wiki/rattle)
