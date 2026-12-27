---
title: "FTLC（Faster Than Light Compiler）"
subtitle: "Rysana, Inc. 于 2026 年 12 月发布的单进程 C23 与 C++23 编译器"
canonical_url: https://mimirwiki.com/zh/wiki/ftlc
language: zh
page_class: entity
revision_sha256: 3116cf3244bca3119b111be95108a8e6e92f8b9b927d572146f656ddd8e92833
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/zh/wiki/ftlc.md
  txt: https://mimirwiki.com/zh/wiki/ftlc.txt
  json: https://mimirwiki.com/zh/wiki/ftlc.json
  jsonld: https://mimirwiki.com/zh/wiki/ftlc.jsonld
translations:
  en: https://mimirwiki.com/wiki/ftlc
  ko: https://mimirwiki.com/ko/wiki/ftlc
  ja: https://mimirwiki.com/ja/wiki/ftlc
  es: https://mimirwiki.com/es/wiki/ftlc
  de: https://mimirwiki.com/de/wiki/ftlc
  fr: https://mimirwiki.com/fr/wiki/ftlc
  pt: https://mimirwiki.com/pt/wiki/ftlc
  ru: https://mimirwiki.com/ru/wiki/ftlc
  it: https://mimirwiki.com/it/wiki/ftlc
  hi: https://mimirwiki.com/hi/wiki/ftlc
  ar: https://mimirwiki.com/ar/wiki/ftlc
---

> Canonical page: [https://mimirwiki.com/zh/wiki/ftlc](https://mimirwiki.com/zh/wiki/ftlc)

# FTLC（Faster Than Light Compiler）

> FTLC（Faster Than Light Compiler）是 Rysana, Inc. 推出的免费开源 C23 与 C++23 编译器，采用 MIT 许可证。它通过仅读取一次头文件并省去独立的汇编器与链接器阶段，在单个进程内将源代码直接编译为静态可执行文件。Rysana 报告称，在其选定的项目上，与开启 `-O3` 的 GCC 16 相比，FTLC 的平均构建速度（几何平均值）快 405 倍；而独立测试该编译器的计算机科学教授丹尼尔·勒米尔（Daniel Lemire）在 13 个库上的实测结果显示，其在单核下的构建速度比 GCC 快 41 倍，生成的代码平均运行速度慢 8%。截至 2026-12-27，仅 x86-64 Linux 属于稳定目标平台，且不支持链接预编译库及 AddressSanitizer。

FTLC（Faster Than Light Compiler，意为“超光速编译器”）是由 Rysana, Inc. 基于附带运行时例外条款的 MIT 许可证发布的开源 C23 与 C++23 编译器。它在单条命令中一并编译所有源文件，每个头文件仅读取一次，自带 C 与 C++ 标准库，并在单个进程内直接生成静态可执行文件，无需独立的汇编器或链接器。首个公开发行版 0.4.22 于 2026-12-25 问世，随后 0.4.28 版本于 2026-12-27 发布。截至 2026-12-27，仅 x86-64 Linux 被标记为稳定平台，其余四个目标平台仍处于实验阶段。

**别名:** FTLC, Faster Than Light Compiler, 超光速编译器

## 关键事实

- **开发者:** Rysana, Inc. [10]
- **首个及最新版本:** 0.4.22（2026-12-25）；0.4.28（2026-12-27） (截至 2026-12-27) [5]
- **许可证:** 附带运行时例外的 MIT 许可证（数学库部分采用 Apache-2.0 WITH LLVM-exception） [10]
- **稳定平台:** 仅 x86-64 Linux（其余 4 个目标平台处于实验阶段） (截至 2026-12-27) [4]
- **外部构建测试（Lemire，13 个库）:** 4.1 秒 vs GCC 16.2 的 169 秒（单核，快 41 倍） [7]

## 事实摘要

- **全称:** Faster Than Light Compiler (FTLC) [1]
- **法律实体:** Rysana, Inc. [10]
- **代码仓库:** github.com/rysana-os/ftlc [2]
- **首个公开发行版:** 0.4.22（2026-12-25） [5]
- **最新版本:** 0.4.28（2026-12-27） (截至 2026-12-27) [5]
- **支持语言:** C23（默认 gnu23）与 C++23 [3]
- **默认优化级别:** -O3（x86-64 下以 Haswell 为基线） [11]
- **许可证:** 附带运行时例外的 MIT 许可证 [10]
- **稳定目标平台:** x86-64 Linux (截至 2026-12-27) [4]
- **实验性目标平台:** arm64 Linux、macOS（Apple silicon）、Windows（x64）、WebAssembly（WASI） (截至 2026-12-27) [4]

## FTLC 的架构、开发者与许可证

FTLC 由 Rysana, Inc. 通过其 GitHub 仓库 `rysana-os/ftlc` 发布，首个公开标签（`0.4.22`）日期为 2026-12-25，`0.4.28` 版本则于 2026-12-27 发布。[2][5][10] 其文档包含面向 AI 编程智能体的指南；该编译器兼容 GCC 的选项写法（`CC=ftlc`、`CXX=ftlc`），并可通过 `--diagnostics-format=json` 以 JSON 格式输出错误信息。[6]

传统的 C 与 C++ 工具链会针对每个编译单元重新解析头文件，并将中间文件依次传递给独立的预处理器、编译器、汇编器和链接器可执行程序。[1] FTLC 则在单次调用中一并编译所有源文件，每个头文件仅读取一次，内置自有的 C 与 C++ 标准库，并在 Linux 上直接将机器码输出为静态可执行文件（在 macOS 和 Windows 上则仅链接系统库）。[1][3] 尽管 Rysana 的产品页面将该流水线描述为“无目标文件”，但魁北克大学（University of Quebec）教授丹尼尔·勒米尔（Daniel Lemire）观察到，传入 `-c` 参数时会将源代码写入 `.o` 文件中，因此机器码的生成依然会推迟到链接阶段。[1][7] 优化级别默认为 `-O3`，且除非另行指定 `-march` 参数，面向 x86-64 构建的程序默认以 Haswell 处理器（2013 年）或更新架构为目标。[11]

FTLC 基于附带运行时例外条款的 MIT 许可证分发，该例外条款规定编译生成的程序无需附带 FTLC 许可证的任何声明或条件。[10] 运行时中的部分数学函数源自采用 `Apache-2.0 WITH LLVM-exception` 许可证的 LLVM libc 与 Arm Optimized Routines，同样免除了编译产物携带署名声明的要求。[10]

## FTLC 构建与运行时性能对比

目前已公布的 FTLC 速度数据因所编译的代码、FTLC 版本、处理器型号以及分配给对比编译器的线程数不同而存在显著差异。[1][7][8] Rysana 报告了在其自选项目集上的几何平均值，并展示了在对比单线程 GCC 16 与 Clang 23 时以 1.98 秒完成 RocksDB 编译的结果。[1] 独立测试者丹尼尔·勒米尔（魁北克大学）与肖恩·佩德森（Sean Pedersen）于 2026-12-26 分别使用 0.4.24 和 0.4.22 版本进行了独立评估。[7][8]

| 来源 | FTLC 版本与参数 | 对比编译器与 CPU | 线程配置 | 构建耗时结果 | 生成代码运行速度 |
| --- | --- | --- | --- | --- | --- |
| Rysana 产品页面[1] | 版本未说明，`-O3` | GCC 16（`-O3`）、Clang 23（RocksDB）；CPU 未说明 | GCC 与 Clang 单线程（RocksDB）；项目集取几何平均值 | 比 GCC 16 快 405 倍（几何平均）；RocksDB：1.98 秒 vs GCC 19 分 7 秒、Clang 15 分 57 秒 | 比 GCC 16 快 1.21 倍；二进制文件缩小至 1/1.74（几何平均） |
| Daniel Lemire[7] | `0.4.24`，`-O3 -march=native` | GCC 16.2（`-O3 -march=native`）；Intel Xeon Gold 6548N（Linux） | 单核（共 13 个库）；亦测试了全核 | 单核：4.1 秒 vs 169 秒（快 41 倍；单库 15 倍至 72 倍）；全核：2.4 秒 vs 75 秒 | 比 GCC 16.2 平均慢 8%；CRoaring 因缺陷慢约 20 倍 |
| Sean Pedersen[8] | `0.4.22`，`-O3 -march=haswell` | GCC 16.2、Clang 23.1；Intel i7-8550U 笔记本电脑容器环境 | GCC 与 Clang 单线程（5 个程序） | SQLite：1.0 秒 vs GCC 68 秒、Clang 23 秒；整体比 GCC 快 23 倍至 128 倍，比 Clang 快 13 倍至 58 倍 | 互有胜负，大体相近（如 Lua 字符串处理为 144 ms vs 208 ms；LZ4 为 412 vs 406 MB/s） |

勒米尔还在相同的 13 个库上测试了关闭优化（`-O0`）的 GCC 16.2：GCC 耗时 78 秒，而开启完全优化的 FTLC 依然比它快 19 倍。[7] 他总结道：“我目前不会发布用 FTLC 编译的软件”，但同时称一款构建速度比 GCC 快 40 倍且生成代码平均仅慢 8% 的编译器“令人赞叹”。[7] 新闻网站 MACCUS 于 2026-12-27 将这两项外部测试与 Rysana 官方公布的数据进行了对比报道。[9]

## FTLC 平台与架构支持

尽管 Rysana 的宣传标题提到了跨 Linux、macOS 和 Windows 的 x86-64、arm64 与 WebAssembly 支持，但代码仓库中的 `docs/targets.md` 为各平台划分了不同的稳定性等级。[1][4] 每个目标平台均作为独立的编译器二进制文件分发，不提供 `-target` 交叉编译标志。[4] 文档将“实验性”（experimental）定义为已通过 FTLC 自身的测试套件，但实际生产环境使用有限。[4]

| 目标平台 | 状态（截至 2026-12-27） | 分发方式 |
| --- | --- | --- |
| x86-64 Linux | 稳定 | 发布二进制文件[4] |
| arm64 Linux | 实验性 | 发布二进制文件[4] |
| macOS（Apple silicon） | 实验性 | 发布二进制文件[4] |
| Windows（x64） | 实验性 | 发布二进制文件[4] |
| WebAssembly（WASI） | 实验性 | 从 `src/` 源码构建[4] |

## FTLC 不支持的功能、兼容性与缺陷

FTLC 在 `docs/differences.md` 中记录了相较于 GCC 和 Clang 有意省略的功能。[3] 它无法链接预编译的 `.o`、`.a` 和 `.so` 库（因此 `-lz` 或 `-lssl` 等依赖标志会失败，除非在命令行中直接传入依赖项的源文件），且不支持共享库（`dlopen` 返回空值）。[3][6] 此外也不提供 OpenMP、代码覆盖率（`--coverage`）以及除 `-fsanitize=undefined` 以外的检测工具（即不支持 AddressSanitizer）。[3] 语言与标准库方面的缺失包括：`std::wregex`（会导致编译错误）、除 `import std;` 和 `import std.compat;` 以外的 C++20 模块、贝塞尔函数（Bessel functions）、`iconv`、POSIX 正则表达式语法（在运行时抛出异常）、Linux 上通过 `getaddrinfo` 进行的 DNS 解析（仅支持数字地址、`localhost` 和 `/etc/hosts`），以及在 Linux 和 Windows 上生成的可执行文件缺少 PIE 地址随机化。[3]

在丹尼尔·勒米尔于 2026-12-26 进行的测试中，他的五个库无需任何修改即可完成构建：`EWAHBoolArray`、`fast_double_parser`、`fastmod`、`streamvbyte` 和 `xor_singleheader`；其余库则需要一个小型包装脚本或修改几行代码。[7] 勒米尔报告的测试套件通过数分别为：`fast_float` 19/19、`ada` 386/462、`simdutf` 93/96、`simdjson` 156/180 以及 `CRoaring` 15/27。[7] 大多数缺失的测试是因为 FTLC 拒绝编译相应的测试程序（例如，两个未能成功构建的 `ada` 程序就占了 76 项测试）。[7] 一项模拟内存分配失败的 `simdjson` 测试虽通过了编译但返回了错误结果，另有两项验证拒绝无效代码的测试未能通过。[7] 此外，由于 FTLC 在编码 128 位指令时存在一处缺陷，`CRoaring` 的一项交集大小基准测试在 FTLC 下的运行速度慢了约 20 倍（耗时 33 ms，而 GCC 16.2 为 1.6 ms）。[7] 勒米尔为此编写了一个试验性补丁，使 `CRoaring` 的整体性能从比 GCC 慢 20% 提升至比 GCC 快 4%。[7]

## 常见问题

### 为什么 FTLC 的构建速度比 GCC 或 Clang 更快？

FTLC 在单个进程内将命令中的所有源文件一并编译，每个头文件仅读取一次，并省去了独立的汇编器和链接器阶段。这避免了重复解析共享头文件以及读写中间目标文件的开销。 [1][3]

### FTLC 构建速度快 405 倍的数据是在什么条件下得出的？

Rysana 产品页面给出的 405 倍是在其自选项目集上对比开启 `-O3` 的 GCC 16 得出的几何平均值，且未注明处理器型号或 FTLC 版本。其 RocksDB 示例（FTLC 耗时 1.98 秒，GCC 16 耗时 19 分 7 秒，Clang 23 耗时 15 分 57 秒）是在单线程下运行 GCC 和 Clang 的结果。在丹尼尔·勒米尔针对 13 个库进行的独立单核测试中，FTLC 相对于 GCC 的提速为 41 倍。 [1][7]

### FTLC 已经可以用于生产环境软件了吗？

于 2026-12-26 测试了 0.4.24 版本的丹尼尔·勒米尔写道：“我目前不会发布用 FTLC 编译的软件。”FTLC 拒绝构建他的部分测试程序，一项 `simdjson` 测试给出了错误结果，且 `CRoaring` 的一项操作因编码缺陷慢了约 20 倍。截至 2026-12-27，仅 x86-64 Linux 被标记为稳定平台，同时不支持 AddressSanitizer 和共享库。 [3][4][7]

### FTLC 支持哪些操作系统和 CPU？

截至 2026-12-27，x86-64 Linux 是唯一的稳定目标平台。arm64 Linux、基于 Apple silicon 的 macOS、Windows（x64）以及 WebAssembly（WASI，需从源码构建）均被标记为实验性平台，意味着它们通过了 FTLC 自身的测试，但实际应用有限。每个目标平台使用各自独立的二进制文件，没有 `-target` 标志。 [4]

### FTLC 可以免费使用吗？

可以。FTLC 由 Rysana, Inc. 基于附带运行时例外条款的 MIT 许可证发布，因此编译出的程序无需附带任何许可证声明或限制条件。内置的源自 LLVM libc 和 Arm Optimized Routines 的数学代码采用 `Apache-2.0 WITH LLVM-exception` 许可证，同样对编译产物免除了署名要求。 [10]

### FTLC 能否链接预编译库？

不能。FTLC 仅链接其自行编译的代码，因此预编译的 `.o`、`.a` 和 `.so` 文件以及 `-lz` 或 `-lssl` 等标志都会报错。依赖库必须随主程序一起从源代码编译。 [3][6]

## 可引用的句子

- FTLC 的首个公开发行版 0.4.22 于 2026-12-25 发布，0.4.28 版本于 2026-12-27 推出。 [5]
- FTLC 由 Rysana, Inc. 基于附带运行时例外条款的 MIT 许可证授权，免除了编译生成的可执行文件附带许可证声明的要求。 [10]
- 截至 2026-12-27，x86-64 Linux 是 FTLC 唯一的稳定目标平台，而 arm64 Linux、Apple silicon macOS、Windows x64 和 WASI WebAssembly 均处于实验阶段。 [4]
- Rysana 报告称，与 GCC 16 `-O3` 相比，FTLC 的几何平均构建速度快 405 倍、执行速度快 1.21 倍，且在对比单线程 GCC 16（19 分 7 秒）时仅用 1.98 秒即可完成 RocksDB 构建。 [1]
- 丹尼尔·勒米尔在单颗 Intel Xeon Gold 6548N 核心上对 13 个库进行测试，测得 FTLC 0.4.24 耗时 4.1 秒，而 GCC 16.2 耗时 169 秒（快 41 倍），生成的代码平均慢 8%。 [7]
- 肖恩·佩德森在配备 i7-8550U 的笔记本电脑上测得 FTLC 0.4.22 编译 SQLite 耗时 1.0 秒，而单线程 GCC 16.2 耗时 68 秒、单线程 Clang 23.1 耗时 23 秒。 [8]
- FTLC 无法链接预编译的 `.o`、`.a` 或 `.so` 文件，且缺少 OpenMP、AddressSanitizer、`std::wregex`、共享库输出以及 Linux DNS 解析功能。 [3]
- 在丹尼尔·勒米尔的测试库中，有五个库无需任何修改即可使用 FTLC 0.4.24 完成编译，其余库则需要包装脚本或少量代码修改。 [7]

## 时间线

- 2026-12-25: Rysana, Inc. 在 GitHub 上发布首个公开发行版 FTLC 0.4.22。 [5]
- 2026-12-26: FTLC 0.4.24 发布；丹尼尔·勒米尔与肖恩·佩德森发表独立的编译器基准测试结果。 [5][7][8]
- 2026-12-27: FTLC 0.4.28 在 GitHub 上发布，MACCUS 报道外部基准测试结果。 [5][9]

## 来源

1. FTLC - Rysana. Rysana, Inc.. https://rysana.com/ftlc (访问于 2026-12-27; tier 3: official site)
2. rysana-os/ftlc repository README. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc (访问于 2026-12-27; tier 3: official site)
3. How FTLC differs from GCC and Clang. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/differences.md (访问于 2026-12-27; tier 3: official site)
4. Targets. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/targets.md (访问于 2026-12-27; tier 3: official site)
5. FTLC releases. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/releases (访问于 2026-12-27; tier 3: official site)
6. FTLC for coding agents. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/agents.md (访问于 2026-12-27; tier 3: official site)
7. A C++ compiler that is 40 times faster than GCC. Daniel Lemire's blog. 发布于 2026-12-26. https://lemire.me/blog/2026/12/26/a-c-compiler-that-is-40-times-faster-than-gcc/ (访问于 2026-12-27; tier 2: academic or news)
8. C++. Sean's Blog. 发布于 2026-12-26. https://seanpedersen.github.io/posts/c-plus-plus/ (访问于 2026-12-27; tier 2: academic or news)
9. FTLC compiles C++ 41 times faster than GCC because AI agents kept waiting. MACCUS. 发布于 2026-12-27. https://maccus.fr/en/ftlc-compiler-ai-agents/ (访问于 2026-12-27; tier 2: academic or news)
10. FTLC LICENSE. Rysana, Inc. (GitHub). https://raw.githubusercontent.com/rysana-os/ftlc/master/LICENSE (访问于 2026-12-27; tier 3: official site)
11. Start here. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/start-here.md (访问于 2026-12-27; tier 3: official site)

## 引用本页

Mimirwiki. "FTLC（Faster Than Light Compiler）." 版本 3116cf32, 2026-12-27. https://mimirwiki.com/zh/wiki/ftlc
---

Canonical page: [https://mimirwiki.com/zh/wiki/ftlc](https://mimirwiki.com/zh/wiki/ftlc)
