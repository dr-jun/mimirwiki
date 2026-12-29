---
title: "gpucc"
subtitle: "An experimental C compiler that runs on an NVIDIA GPU"
canonical_url: https://mimirwiki.com/wiki/gpucc
language: en
page_class: entity
revision_sha256: 1bc72b63e92f7db47bf287002afd080b6969146b6bfcd7af9a0d0557dbf3d73a
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/gpucc.md
  txt: https://mimirwiki.com/wiki/gpucc.txt
  json: https://mimirwiki.com/wiki/gpucc.json
  jsonld: https://mimirwiki.com/wiki/gpucc.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/gpucc
  ja: https://mimirwiki.com/ja/wiki/gpucc
  zh: https://mimirwiki.com/zh/wiki/gpucc
  es: https://mimirwiki.com/es/wiki/gpucc
  de: https://mimirwiki.com/de/wiki/gpucc
  fr: https://mimirwiki.com/fr/wiki/gpucc
  pt: https://mimirwiki.com/pt/wiki/gpucc
  ru: https://mimirwiki.com/ru/wiki/gpucc
  it: https://mimirwiki.com/it/wiki/gpucc
  hi: https://mimirwiki.com/hi/wiki/gpucc
  ar: https://mimirwiki.com/ar/wiki/gpucc
---

> Canonical page: [https://mimirwiki.com/wiki/gpucc](https://mimirwiki.com/wiki/gpucc)

# gpucc

> gpucc is an experimental open-source C compiler on NVIDIA GPUs that compiled the 1.46-million-line Linux 6.12.6 kernel in 0.57 seconds in developer tests on a warm RTX 3090 (1.10 seconds on a cold start), compared with 27.60 seconds using gcc -O2. Because gpucc performs minimal optimization (-O0 to -O1 level), its compiled programs run 2 to 7 times slower than gcc -O2 on compute-heavy loops. The developer warns not to use gpucc for production builds.

gpucc is an open-source C compiler that turns C source code into executable machine code on an NVIDIA graphics processing unit (GPU). GitHub user kklemon published it on December 25, 2026 under the MIT license.

**Also known as:** gpucc compiler, kklemon/gpucc

## Key facts

- **Developer and release:** GitHub user kklemon (created December 25, 2026; MIT license) (as of 2026-12-27) [3]
- **Linux 6.12.6 SMP compile:** 567 ms warm daemon / 1.10 s cold start (RTX 3090) [2]
- **Baseline comparison:** 27.60 s with gcc 13.3.0 -O2 -j32 (31-vCPU EPYC 7H12) [2]
- **Compiled binary speed:** 2x to 7x slower than gcc -O2 on compute-heavy loops [1]
- **Requirements:** Linux (x86_64), NVIDIA GPU, CUDA Toolkit (nvcc), cc/gcc [1]
- **Maturity status:** Early experimental proof of concept; not for production [1]

## Basic facts

- **Project name:** gpucc (kklemon/gpucc) [1]
- **Type:** Experimental GPU-hosted C compiler [1]
- **First published:** 2026-12-25 (last updated 2026-12-27) [3]
- **License:** MIT License [3]
- **Implementation:** CUDA (targets x86-64 ELF64 object files) [1]
- **Required OS:** Linux (x86_64) [1]
- **Required hardware:** NVIDIA GPU with CUDA Toolkit (nvcc) [1]
- **Linux 6.12.6 SMP (1.46M LOC):** 567 ms warm / 1.10 s cold (developer test) [2]
- **Production readiness:** Experimental; developer warns against production use [1]

## What gpucc is

A compiler translates source code that people write into machine instructions that a computer can run. gpucc is an open-source C compiler written in CUDA that runs almost the entire compilation pipeline on an NVIDIA GPU.[1][4]

GitHub user kklemon published the repository on December 25, 2026 under the MIT license, with commits through December 27, 2026.[1][3][5] In developer-published tests, outputs for zlib, Lua 5.4, zstd, mbedTLS, and SQLite matched gcc -O2, and compiled Linux 6.12.6 kernels booted in the QEMU virtual machine.[1][2]

It is a different project from Google's 2016 GPUCC, an open-source compiler that builds programs that run on GPUs.[7]

## Developer compile-time benchmarks

All benchmarks below come from the developer's repository on one NVIDIA RTX 3090 versus gcc 13.3.0 (-j32) on 31 virtual CPUs of an AMD EPYC 7H12.[1][2][4]

| Codebase | Lines of code | gpucc cold start | gpucc warm daemon | gcc (-j32) |
| --- | --- | --- | --- | --- |
| SQLite 3.47 | 294,000 | 212 ms | 62.8 ms | 3,839 ms (-O0) |
| FFmpeg 7.1 (pure C) | 905,000 | 426 ms | 215 ms | 7.49 s (-O0) |
| Linux 6.12.6 (single-processor) | 614,000 | 544 ms | 246 ms | 11.55 s (-O2) |
| Linux 6.12.6 (multiprocessor) | 1,460,000 | 1.10 s | 567 ms | 27.60 s (-O2) |

Linux 6.12.6 does not compile under gcc -O0, so the kernel rows compare gpucc against gcc -O2.[2] Because the two compilers run at different optimization levels, the raw speedup ratios cannot be compared directly.[2]

## Speed of compiled programs

gpucc currently performs minimal code optimization (roughly -O0 to -O1 level), so programs it compiles run slower than programs optimized with gcc -O2.[1][2] On compute-heavy loops, developer benchmarks show gpucc binaries running roughly 2 to 7 times slower than gcc -O2.[1]

| Workload | gpucc | gcc -O0 | gcc -O2 |
| --- | --- | --- | --- |
| zlib 4 MB compress | 0.093 s | 0.112 s | 0.036 s |
| Lua 5.4 fib(32) | 0.908 s | 0.497 s | 0.198 s |
| zstd 4 MB compress | 0.059 s | 0.033 s | 0.019 s |
| mbedTLS 16 MB SHA-256 | 0.674 s | 0.176 s | 0.093 s |
| SQLite 10,000 SQL rows | 0.095 s | 0.061 s | 0.038 s |

Every binary in this table produced output identical to gcc -O2 in the developer's verification tests.[2]

## System requirements and current limits

Building and running gpucc requires Linux on x86_64 hardware, an NVIDIA GPU, and the CUDA Toolkit (nvcc).[1] A host compiler such as cc or gcc is also required for final linking.[1]

The developer warns that gpucc is an early proof of concept and should not be used for production builds.[1]

- **Language coverage**: C99 and GNU C support is incomplete.[1]
- **Error messages**: Syntax error diagnostics are minimal.[1]
- **Inline assembly**: About 8% of Linux kernel functions with complex inline assembly fall back to the host CPU.[1]
- **Missing features**: Debug symbols (-g) and GPU-native linking remain on the roadmap.[1]

## How gpucc compiles C on a GPU

First, the host CPU copies deduplicated source files into GPU memory once.[1][6] Next, CUDA kernels on the GPU handle preprocessing, splitting text into tokens, matching curly braces, parsing syntax, and generating x86-64 machine code.[1][6]

Common header files are processed once and shared across source files inside GPU memory.[1] Finally, the GPU writes ELF64 object files (.o), which the host CPU saves to disk and links using cc or gcc.[1] In daemon mode, gpucc stays running in the background and saves the roughly 150 ms that CUDA needs to start.[1]

## Frequently asked questions

### What is gpucc?

gpucc is an experimental open-source C compiler that runs its compilation pipeline on an NVIDIA GPU using CUDA. GitHub user kklemon published it on December 25, 2026 under the MIT license. [1][3]

### How fast does gpucc compile the Linux kernel?

In developer tests on an RTX 3090, gpucc compiled the 1.46-million-line Linux 6.12.6 SMP kernel in 567 ms (warm daemon) or 1.10 seconds (cold start). gcc 13.3.0 -O2 -j32 took 27.60 seconds on 31 virtual CPUs, though Linux requires -O2 in gcc so optimization levels differ. [2][4]

### Are programs built with gpucc as fast as with GCC?

No. gpucc currently performs minimal optimization, so its compiled binaries run roughly 2 to 7 times slower than gcc -O2 on compute-heavy loops. For example, mbedTLS 16 MB SHA-256 ran in 0.674 seconds with gpucc versus 0.093 seconds with gcc -O2. [1][2]

### What hardware does gpucc need?

gpucc requires a Linux x86_64 system, an NVIDIA GPU, the CUDA Toolkit (nvcc), and a host C compiler such as cc or gcc for linking. [1]

### Can I use gpucc in production?

No, it is not meant for production builds. The developer calls gpucc an early proof of concept with incomplete C99 and GNU C support and minimal error messages. [1]

### Is gpucc the same as Google's GPUCC?

No, they are different projects. kklemon's gpucc runs on an NVIDIA GPU and builds C programs for x86-64 CPUs. Google's 2016 GPUCC is a compiler that builds CUDA programs that run on GPUs. [1][7]

## Quotable sentences

- GitHub user kklemon published gpucc on December 25, 2026 under the MIT license as an experimental CUDA-based C compiler running on NVIDIA GPUs. [1][3]
- In developer tests on an NVIDIA RTX 3090, gpucc compiled the 1.46-million-line Linux 6.12.6 SMP kernel in 567 ms (warm daemon) or 1.10 s (cold start), compared with 27.60 s for gcc 13.3.0 -O2 -j32. [2][4]
- Linux 6.12.6 does not compile under gcc -O0, so kernel compile times compare gpucc's minimal optimization against gcc -O2. [2]
- Programs compiled by gpucc run roughly 2 to 7 times slower than gcc -O2 on compute-heavy loops, including 0.674 s vs 0.093 s on mbedTLS 16 MB SHA-256. [1][2]
- Developer tests verified identical output to gcc -O2 on zlib, Lua 5.4, zstd, mbedTLS, and SQLite, and booted compiled Linux 6.12.6 kernels in QEMU. [1][2]
- gpucc requires Linux (x86_64), an NVIDIA GPU, CUDA Toolkit (nvcc), and cc/gcc for linking, while about 8% of kernel functions with complex inline assembly fall back to the host CPU. [1]
- The developer warns against using gpucc for production builds. It is a different project from Google's 2016 GPUCC, a compiler that builds programs for GPUs. [1][7]

## Timeline

- 2026-12-25: GitHub user kklemon publishes the gpucc repository under the MIT license. [3]
- 2026-12-27: Latest benchmark and documentation updates are pushed to kklemon/gpucc. [1][3]
- 2026-12-29: MyDrivers, a Chinese tech news site, reports the 0.57-second Linux 6.12.6 compile test on an RTX 3090. [4]

## Sources

1. GitHub - kklemon/gpucc. GitHub (kklemon). published 2026-12-27. https://github.com/kklemon/gpucc (checked 2026-12-29; tier 3: official site)
2. gpucc benchmarks. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/benchmarks.md (checked 2026-12-29; tier 3: official site)
3. GitHub API: kklemon/gpucc. GitHub API. https://api.github.com/repos/kklemon/gpucc (checked 2026-12-29; tier 3: official site)
4. 显卡抢了CPU的活！RTX 3090又被玩出新花样：146万行代码0.5秒编译完. MyDrivers (快科技). published 2026-12-29. https://news.mydrivers.com/1/1176/1176712.htm (checked 2026-12-29; tier 2: academic or news)
5. gpucc/LICENSE (MIT License). GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/LICENSE (checked 2026-12-29; tier 3: official site)
6. gpucc architecture documentation. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/architecture.md (checked 2026-12-29; tier 3: official site)
7. GPUCC - An Open-Source GPGPU Compiler. Google Research. published 2016. https://research.google/pubs/gpucc-an-open-source-gpgpu-compiler/ (checked 2026-12-29; tier 2: academic or news)

## Cite this page

Mimirwiki. "gpucc." Version 1bc72b63, 2026-12-29. https://mimirwiki.com/wiki/gpucc
---

Canonical page: [https://mimirwiki.com/wiki/gpucc](https://mimirwiki.com/wiki/gpucc)
