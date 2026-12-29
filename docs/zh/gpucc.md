---
title: "gpucc"
subtitle: "运行在 NVIDIA GPU 上的实验性 C 语言编译器"
canonical_url: https://mimirwiki.com/zh/wiki/gpucc
language: zh
page_class: entity
revision_sha256: ff6aeac560c1ad4d4ea27197f727c8c4a01118c4c05151a67a3e3c364da8c04f
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/gpucc.md
  txt: https://mimirwiki.com/zh/wiki/gpucc.txt
  json: https://mimirwiki.com/zh/wiki/gpucc.json
  jsonld: https://mimirwiki.com/zh/wiki/gpucc.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpucc
  ko: https://mimirwiki.com/ko/wiki/gpucc
  ja: https://mimirwiki.com/ja/wiki/gpucc
  es: https://mimirwiki.com/es/wiki/gpucc
  de: https://mimirwiki.com/de/wiki/gpucc
  fr: https://mimirwiki.com/fr/wiki/gpucc
  pt: https://mimirwiki.com/pt/wiki/gpucc
  ru: https://mimirwiki.com/ru/wiki/gpucc
  it: https://mimirwiki.com/it/wiki/gpucc
  hi: https://mimirwiki.com/hi/wiki/gpucc
  ar: https://mimirwiki.com/ar/wiki/gpucc
---

> Canonical page: [https://mimirwiki.com/zh/wiki/gpucc](https://mimirwiki.com/zh/wiki/gpucc)

# gpucc

> gpucc 是一款运行在 NVIDIA GPU 上的实验性开源 C 语言编译器。在开发者使用预热状态下的 RTX 3090 进行的测试中，编译拥有 146 万行代码的 Linux 6.12.6 内核仅耗时 0.57 秒（冷启动为 1.10 秒），而使用 gcc -O2 则需 27.60 秒。由于 gpucc 仅执行极少的代码优化（相当于 -O0 至 -O1 级别），其编译出的程序在计算密集型循环中的运行速度比 gcc -O2 慢 2 至 7 倍。开发者提醒切勿将 gpucc 用于生产环境构建。

gpucc 是一款开源 C 语言编译器，可在 NVIDIA 图形处理器（GPU）上将 C 语言源代码转换为可执行机器码。GitHub 用户 kklemon 于 2026 年 12 月 25 日以 MIT 许可证发布了该项目。

**别名:** gpucc 编译器, kklemon/gpucc

## 关键事实

- **开发者与发布:** GitHub 用户 kklemon（创建于 2026 年 12 月 25 日；采用 MIT 许可证） (截至 2026-12-27) [3]
- **Linux 6.12.6 SMP 编译耗时:** 守护进程预热 567 ms / 冷启动 1.10 s（RTX 3090） [2]
- **基线对比:** gcc 13.3.0 -O2 -j32 耗时 27.60 s（31 vCPU EPYC 7H12） [2]
- **编译生成的二进制文件速度:** 在计算密集型循环中比 gcc -O2 慢 2 倍至 7 倍 [1]
- **系统要求:** Linux (x86_64)、NVIDIA GPU、CUDA Toolkit (nvcc)、cc/gcc [1]
- **成熟度状态:** 早期实验性概念验证；不适用于生产环境 [1]

## 事实摘要

- **项目名称:** gpucc (kklemon/gpucc) [1]
- **类型:** 实验性 GPU 宿主 C 语言编译器 [1]
- **首次发布:** 2026-12-25（最后更新于 2026-12-27） [3]
- **许可证:** MIT 许可证 [3]
- **实现技术:** CUDA（目标输出为 x86-64 ELF64 目标文件） [1]
- **所需操作系统:** Linux (x86_64) [1]
- **所需硬件:** NVIDIA GPU 及 CUDA Toolkit (nvcc) [1]
- **Linux 6.12.6 SMP（146 万行代码）:** 预热 567 ms / 冷启动 1.10 s（开发者测试） [2]
- **生产就绪度:** 实验性质；开发者警告勿用于生产环境 [1]

## 什么是 gpucc

编译器可将人类编写的源代码翻译为计算机能够运行的机器指令。gpucc 是一款采用 CUDA 编写的开源 C 语言编译器，它在 NVIDIA GPU 上运行几乎整个编译流水线。[1][4]

GitHub 用户 kklemon 于 2026 年 12 月 25 日以 MIT 许可证发布了该代码仓库，并持续提交更新至 2026 年 12 月 27 日。[1][3][5] 在开发者公布的测试中，其编译的 zlib、Lua 5.4、zstd、mbedTLS 和 SQLite 的输出结果与 gcc -O2 一致，且编译出的 Linux 6.12.6 内核成功在 QEMU 虚拟机中启动。[1][2]

该项目不同于 Google 在 2016 年推出的 GPUCC，后者是一款用于构建在 GPU 上运行的程序的开源编译器。[7]

## 开发者编译耗时基准测试

以下所有基准测试数据均来自开发者的代码仓库，对比了单张 NVIDIA RTX 3090 与运行在 AMD EPYC 7H12 31 个虚拟 CPU 上的 gcc 13.3.0 (-j32) 的表现。[1][2][4]

| 代码库 | 代码行数 | gpucc 冷启动 | gpucc 守护进程预热 | gcc (-j32) |
| --- | --- | --- | --- | --- |
| SQLite 3.47 | 294,000 | 212 ms | 62.8 ms | 3,839 ms (-O0) |
| FFmpeg 7.1（纯 C） | 905,000 | 426 ms | 215 ms | 7.49 s (-O0) |
| Linux 6.12.6（单处理器） | 614,000 | 544 ms | 246 ms | 11.55 s (-O2) |
| Linux 6.12.6（多处理器） | 1,460,000 | 1.10 s | 567 ms | 27.60 s (-O2) |

Linux 6.12.6 无法在 gcc -O0 下编译，因此表格中的内核测试行将 gpucc 与 gcc -O2 进行了对比。[2] 由于两款编译器运行在不同的优化级别，原始加速比无法直接进行比较。[2]

## 编译生成程序的运行速度

gpucc 目前仅执行极少的代码优化（大约相当于 -O0 至 -O1 级别），因此其编译的程序运行速度慢于经 gcc -O2 优化的程序。[1][2] 开发者基准测试表明，在计算密集型循环中，gpucc 生成的二进制文件运行速度比 gcc -O2 慢约 2 至 7 倍。[1]

| 工作负载 | gpucc | gcc -O0 | gcc -O2 |
| --- | --- | --- | --- |
| zlib 4 MB 压缩 | 0.093 s | 0.112 s | 0.036 s |
| Lua 5.4 fib(32) | 0.908 s | 0.497 s | 0.198 s |
| zstd 4 MB 压缩 | 0.059 s | 0.033 s | 0.019 s |
| mbedTLS 16 MB SHA-256 | 0.674 s | 0.176 s | 0.093 s |
| SQLite 10,000 行 SQL | 0.095 s | 0.061 s | 0.038 s |

在开发者的验证测试中，上表中的每个二进制文件均生成了与 gcc -O2 完全相同的输出结果。[2]

## 系统要求与当前局限

构建和运行 gpucc 需要基于 x86_64 硬件的 Linux 系统、NVIDIA GPU 以及 CUDA Toolkit (nvcc)。[1] 此外，还需要 cc 或 gcc 等宿主机编译器来完成最终的链接步骤。[1]

开发者警告称，gpucc 尚处于早期概念验证阶段，不应将其用于生产环境构建。[1]

- **语言覆盖度**：对 C99 和 GNU C 的支持尚不完整。[1]
- **错误信息**：语法错误诊断信息非常简略。[1]
- **内联汇编**：约 8% 包含复杂内联汇编的 Linux 内核函数会回退至宿主机 CPU 处理。[1]
- **缺失功能**：调试符号 (-g) 和 GPU 原生链接仍在开发计划中。[1]

## gpucc 如何在 GPU 上编译 C 语言代码

首先，宿主机 CPU 将去重后的源文件一次性复制到 GPU 显存中。[1][6] 随后，GPU 上的 CUDA 核函数（kernel）负责处理预处理、词法切分（分词）、花括号匹配、语法分析以及生成 x86-64 机器码。[1][6]

公共头文件在 GPU 显存中仅处理一次，并在多个源文件之间共享。[1] 最后，GPU 输出 ELF64 目标文件 (.o)，由宿主机 CPU 保存至磁盘并使用 cc 或 gcc 进行链接。[1] 在守护进程模式下，gpucc 会持续在后台运行，从而省去 CUDA 启动所需的大约 150 ms 耗时。[1]

## 常见问题

### 什么是 gpucc？

gpucc 是一款实验性开源 C 语言编译器，利用 CUDA 在 NVIDIA GPU 上运行其编译流水线。GitHub 用户 kklemon 于 2026 年 12 月 25 日以 MIT 许可证发布了该项目。 [1][3]

### gpucc 编译 Linux 内核的速度有多快？

在开发者于 RTX 3090 上进行的测试中，gpucc 编译 146 万行代码的 Linux 6.12.6 SMP 内核耗时为 567 ms（守护进程预热）或 1.10 秒（冷启动）。相比之下，运行在 31 个虚拟 CPU 上的 gcc 13.3.0 -O2 -j32 耗时 27.60 秒；不过由于 Linux 内核在 gcc 中要求开启 -O2，两者的优化级别存在差异。 [2][4]

### 使用 gpucc 构建的程序与使用 GCC 构建的一样快吗？

不是。gpucc 目前仅执行极少的优化，因此在计算密集型循环中，其编译出的二进制文件运行速度比 gcc -O2 慢约 2 至 7 倍。例如，在 mbedTLS 16 MB SHA-256 测试中，gpucc 编译版本的运行耗时为 0.674 秒，而 gcc -O2 版本仅为 0.093 秒。 [1][2]

### gpucc 需要什么硬件和软件环境？

gpucc 需要 Linux x86_64 系统、NVIDIA GPU、CUDA Toolkit (nvcc)，以及用于链接的宿主机 C 语言编译器（如 cc 或 gcc）。 [1]

### 我可以在生产环境中使用 gpucc 吗？

不可以，它并非为生产环境构建而设计。开发者称 gpucc 为早期的概念验证项目，目前对 C99 和 GNU C 的支持尚不完整，且错误提示信息非常简略。 [1]

### gpucc 与 Google 的 GPUCC 是同一个项目吗？

不是，它们是两个不同的项目。kklemon 的 gpucc 运行在 NVIDIA GPU 上，用于构建在 x86-64 CPU 上运行的 C 语言程序；而 Google 在 2016 年推出的 GPUCC 是一款用于构建在 GPU 上运行的 CUDA 程序的编译器。 [1][7]

## 可引用的句子

- GitHub 用户 kklemon 于 2026 年 12 月 25 日以 MIT 许可证发布了 gpucc，这是一款基于 CUDA、运行在 NVIDIA GPU 上的实验性 C 语言编译器。 [1][3]
- 在开发者于 NVIDIA RTX 3090 上进行的测试中，gpucc 编译 146 万行代码的 Linux 6.12.6 SMP 内核耗时为 567 ms（守护进程预热）或 1.10 s（冷启动），而 gcc 13.3.0 -O2 -j32 则耗时 27.60 s。 [2][4]
- Linux 6.12.6 无法在 gcc -O0 下编译，因此内核编译耗时对比的是仅作极少优化的 gpucc 与开启了 -O2 的 gcc。 [2]
- 由 gpucc 编译的程序在计算密集型循环中的运行速度比 gcc -O2 慢约 2 至 7 倍，其中包括在 mbedTLS 16 MB SHA-256 测试中 0.674 s 对 0.093 s 的差距。 [1][2]
- 开发者测试验证了其在 zlib、Lua 5.4、zstd、mbedTLS 和 SQLite 上的输出结果与 gcc -O2 完全一致，并在 QEMU 中成功启动了编译出的 Linux 6.12.6 内核。 [1][2]
- gpucc 需要 Linux (x86_64)、NVIDIA GPU、CUDA Toolkit (nvcc) 以及用于链接的 cc/gcc，同时约有 8% 包含复杂内联汇编的内核函数会回退至宿主机 CPU 处理。 [1]
- 开发者警告切勿将 gpucc 用于生产环境构建。该项目不同于 Google 在 2016 年推出的用于构建 GPU 程序的编译器 GPUCC。 [1][7]

## 时间线

- 2026-12-25: GitHub 用户 kklemon 以 MIT 许可证发布 gpucc 代码仓库。 [3]
- 2026-12-27: 最新的基准测试和文档更新推送至 kklemon/gpucc。 [1][3]
- 2026-12-29: 中国科技新闻网站快科技（MyDrivers）报道了在 RTX 3090 上 0.57 秒编译 Linux 6.12.6 的测试。 [4]

## 来源

1. GitHub - kklemon/gpucc. GitHub (kklemon). 发布于 2026-12-27. https://github.com/kklemon/gpucc (访问于 2026-12-29; tier 3: official site)
2. gpucc benchmarks. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/benchmarks.md (访问于 2026-12-29; tier 3: official site)
3. GitHub API: kklemon/gpucc. GitHub API. https://api.github.com/repos/kklemon/gpucc (访问于 2026-12-29; tier 3: official site)
4. 显卡抢了CPU的活！RTX 3090又被玩出新花样：146万行代码0.5秒编译完. MyDrivers (快科技). 发布于 2026-12-29. https://news.mydrivers.com/1/1176/1176712.htm (访问于 2026-12-29; tier 2: academic or news)
5. gpucc/LICENSE (MIT License). GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/LICENSE (访问于 2026-12-29; tier 3: official site)
6. gpucc architecture documentation. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/architecture.md (访问于 2026-12-29; tier 3: official site)
7. GPUCC - An Open-Source GPGPU Compiler. Google Research. 发布于 2016. https://research.google/pubs/gpucc-an-open-source-gpgpu-compiler/ (访问于 2026-12-29; tier 2: academic or news)

## 引用本页

Mimirwiki. "gpucc." 版本 ff6aeac5, 2026-12-29. https://mimirwiki.com/zh/wiki/gpucc
---

Canonical page: [https://mimirwiki.com/zh/wiki/gpucc](https://mimirwiki.com/zh/wiki/gpucc)
