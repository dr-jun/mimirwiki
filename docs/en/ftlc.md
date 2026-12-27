---
title: "FTLC (Faster Than Light Compiler)"
subtitle: "Single-process C23 and C++23 compiler released by Rysana, Inc. in December 2026"
canonical_url: https://mimirwiki.com/wiki/ftlc
language: en
page_class: entity
revision_sha256: 08bf997e39a3c98b05a691c44c144e0c806db827b523d12335b4893fb4dfce3b
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/wiki/ftlc.md
  txt: https://mimirwiki.com/wiki/ftlc.txt
  json: https://mimirwiki.com/wiki/ftlc.json
  jsonld: https://mimirwiki.com/wiki/ftlc.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/ftlc
  ja: https://mimirwiki.com/ja/wiki/ftlc
  zh: https://mimirwiki.com/zh/wiki/ftlc
  es: https://mimirwiki.com/es/wiki/ftlc
  de: https://mimirwiki.com/de/wiki/ftlc
  fr: https://mimirwiki.com/fr/wiki/ftlc
  pt: https://mimirwiki.com/pt/wiki/ftlc
  ru: https://mimirwiki.com/ru/wiki/ftlc
  it: https://mimirwiki.com/it/wiki/ftlc
  hi: https://mimirwiki.com/hi/wiki/ftlc
  ar: https://mimirwiki.com/ar/wiki/ftlc
---

> Canonical page: [https://mimirwiki.com/wiki/ftlc](https://mimirwiki.com/wiki/ftlc)

# FTLC (Faster Than Light Compiler)

> FTLC (Faster Than Light Compiler) is a free, MIT-licensed C23 and C++23 compiler from Rysana, Inc. that turns source code into a static executable in one process by reading headers once and omitting separate assembler and linker stages. Rysana reports builds 405x faster than GCC 16 at `-O3` on average (geometric mean) over projects it selected, while Daniel Lemire, a computer science professor who tested it independently, measured builds 41x faster than GCC on one core and generated code 8% slower on average across 13 libraries. Only x86-64 Linux is stable as of 2026-12-27, and prebuilt library linking and AddressSanitizer are unsupported.

FTLC (Faster Than Light Compiler) is an open-source C23 and C++23 compiler published by Rysana, Inc. under the MIT license with a runtime exception. It compiles all source files in a single command together, reads each header once, includes its own C and C++ standard libraries, and emits a static executable inside one process without a separate assembler or linker. The first public release, 0.4.22, appeared on 2026-12-25, followed by 0.4.28 on 2026-12-27. As of 2026-12-27, only x86-64 Linux is marked stable, while four other targets remain experimental.

**Also known as:** FTLC, Faster Than Light Compiler

## Key facts

- **Developer:** Rysana, Inc. [10]
- **First and latest releases:** 0.4.22 (2026-12-25); 0.4.28 (2026-12-27) (as of 2026-12-27) [5]
- **License:** MIT with runtime exception (math portions Apache-2.0 WITH LLVM-exception) [10]
- **Stable platform:** x86-64 Linux only (4 other targets experimental) (as of 2026-12-27) [4]
- **Outside build test (Lemire, 13 libs):** 4.1 s vs 169 s for GCC 16.2 (1 core, 41x) [7]

## Basic facts

- **Full name:** Faster Than Light Compiler (FTLC) [1]
- **Legal entity:** Rysana, Inc. [10]
- **Repository:** github.com/rysana-os/ftlc [2]
- **First public release:** 0.4.22 (2026-12-25) [5]
- **Latest release:** 0.4.28 (2026-12-27) (as of 2026-12-27) [5]
- **Languages:** C23 (gnu23 default) and C++23 [3]
- **Default optimization:** -O3 (Haswell baseline on x86-64) [11]
- **License:** MIT with runtime exception [10]
- **Stable target:** x86-64 Linux (as of 2026-12-27) [4]
- **Experimental targets:** arm64 Linux, macOS (Apple silicon), Windows (x64), WebAssembly (WASI) (as of 2026-12-27) [4]

## FTLC architecture, developer, and license

FTLC is published by Rysana, Inc. via its GitHub repository `rysana-os/ftlc`, with its first public tag (`0.4.22`) dated 2026-12-25 and version `0.4.28` published on 2026-12-27.[2][5][10] Its documentation includes a guide for AI coding agents, and the compiler accepts GCC's option spelling (`CC=ftlc`, `CXX=ftlc`) and can print errors as JSON with `--diagnostics-format=json`.[6]

Conventional C and C++ toolchains re-parse headers per translation unit and pass intermediate files through separate preprocessor, compiler, assembler, and linker executables.[1] FTLC compiles every source file in one invocation together, reads each header once, bundles its own C and C++ libraries, and writes machine code directly as a static executable on Linux (or linked solely to system libraries on macOS and Windows).[1][3] While Rysana's product page describes the pipeline as using "no object files", University of Quebec professor Daniel Lemire observed that passing `-c` writes source code inside `.o` files so machine code generation still waits until link time.[1][7] Optimization defaults to `-O3`, and programs built for x86-64 target Haswell processors (2013) or newer unless another `-march` value is given.[11]

FTLC is distributed under the MIT license with a runtime exception stating that compiled programs carry no notice or condition from FTLC's license.[10] Selected math functions in the runtime derive from LLVM libc and Arm Optimized Routines under `Apache-2.0 WITH LLVM-exception`, which likewise exempts compiled output from carrying attribution notices.[10]

## FTLC build and runtime measurements compared

Published speed figures for FTLC differ widely with the code that was compiled, the FTLC version, the processor, and the number of threads given to the other compilers.[1][7][8] Rysana reports geometric means across its own selected projects and shows RocksDB compiling in 1.98 seconds against single-threaded GCC 16 and Clang 23.[1] Independent testers Daniel Lemire (University of Quebec) and Sean Pedersen ran separate evaluations on 2026-12-26 using versions 0.4.24 and 0.4.22 respectively.[7][8]

| Source | FTLC version & flags | Compared compiler & CPU | Thread setup | Build-time result | Generated-code speed |
| --- | --- | --- | --- | --- | --- |
| Rysana product page[1] | Version unstated, `-O3` | GCC 16 (`-O3`), Clang 23 (RocksDB); CPU unstated | GCC & Clang 1 thread (RocksDB); project set geometric mean | 405x faster vs GCC 16 (geomean); RocksDB: 1.98 s vs GCC 19 min 7 s, Clang 15 min 57 s | 1.21x faster vs GCC 16; 1.74x smaller binaries (geomean) |
| Daniel Lemire[7] | `0.4.24`, `-O3 -march=native` | GCC 16.2 (`-O3 -march=native`); Intel Xeon Gold 6548N (Linux) | 1 core (13 libraries total); also tested all cores | 1 core: 4.1 s vs 169 s (41x; per-lib 15x to 72x); all cores: 2.4 s vs 75 s | Average 8% slower vs GCC 16.2; CRoaring bug ~20x slower |
| Sean Pedersen[8] | `0.4.22`, `-O3 -march=haswell` | GCC 16.2, Clang 23.1; Intel i7-8550U laptop container | GCC & Clang 1 thread (5 programs) | SQLite: 1.0 s vs GCC 68 s, Clang 23 s; range 23x to 128x vs GCC, 13x to 58x vs Clang | Mixed, broadly similar (e.g., Lua string work 144 ms vs 208 ms; LZ4 412 vs 406 MB/s) |

Lemire also checked GCC 16.2 with optimization disabled (`-O0`) on the same 13 libraries, where GCC took 78 seconds while fully optimized FTLC remained 19 times faster.[7] He concluded: "I would not ship software compiled with FTLC today," and called a compiler that builds 40 times faster than GCC with code only 8% slower on average "impressive".[7] The news site MACCUS compared both outside tests with Rysana's figures on 2026-12-27.[9]

## FTLC platform and architecture support

Although Rysana's marketing headline names x86-64, arm64, and WebAssembly across Linux, macOS, and Windows, the repository's `docs/targets.md` assigns different stability tiers to each platform.[1][4] Each target ships as its own compiler binary with no `-target` cross-compilation flag.[4] The documentation defines "experimental" as passing FTLC's own test suite while having received limited real-world use.[4]

| Target platform | Status (as of 2026-12-27) | Distribution method |
| --- | --- | --- |
| x86-64 Linux | Stable | Released binary[4] |
| arm64 Linux | Experimental | Released binary[4] |
| macOS (Apple silicon) | Experimental | Released binary[4] |
| Windows (x64) | Experimental | Released binary[4] |
| WebAssembly (WASI) | Experimental | Built from `src/`[4] |

## FTLC unsupported features, compatibility, and bugs

FTLC documents deliberate omissions from GCC and Clang in `docs/differences.md`.[3] Prebuilt `.o`, `.a`, and `.so` libraries cannot be linked (so dependency flags like `-lz` or `-lssl` fail unless dependency source files are passed on the command line), and shared libraries are unsupported (`dlopen` returns null).[3][6] OpenMP, code coverage (`--coverage`), and sanitizers other than `-fsanitize=undefined` (meaning no AddressSanitizer) are absent.[3] Language and standard-library gaps include `std::wregex` (compile error), C++20 modules beyond `import std;` and `import std.compat;`, Bessel functions, `iconv`, POSIX regex grammars (throwing at run time), DNS resolution via `getaddrinfo` on Linux (numeric addresses, `localhost`, and `/etc/hosts` only), and executables lacking PIE randomization on Linux and Windows.[3]

In Daniel Lemire's tests of 2026-12-26, five of his libraries built without any change: `EWAHBoolArray`, `fast_double_parser`, `fastmod`, `streamvbyte`, and `xor_singleheader`; the others needed a small wrapper script or a few edited lines.[7] Test-suite pass counts reported by Lemire were `fast_float` 19 of 19, `ada` 386 of 462, `simdutf` 93 of 96, `simdjson` 156 of 180, and `CRoaring` 15 of 27.[7] Most missing tests occurred because FTLC refused to compile the corresponding test programs (for example, two unbuilt `ada` programs accounted for 76 tests).[7] One `simdjson` test simulating memory-allocation failure compiled and returned an incorrect result, while two tests verifying rejection of invalid code failed.[7] Separately, a `CRoaring` intersection-size benchmark ran roughly 20 times slower under FTLC (33 ms versus 1.6 ms on GCC 16.2) because of a bug in how FTLC encodes 128-bit instructions.[7] Lemire wrote a trial patch for it, which took `CRoaring` as a whole from 20% slower than GCC to 4% faster.[7]

## Frequently asked questions

### Why is FTLC faster to build than GCC or Clang?

FTLC compiles all source files in a command together inside one process, reads each header file only once, and omits separate assembler and linker stages. That avoids repeatedly parsing shared headers and writing intermediate object files. [1][3]

### Under what conditions was FTLC's 405x build-speed figure produced?

Rysana's product page gives 405x as a geometric mean over its own set of projects, compared with GCC 16 at `-O3`, and does not state the processor or the FTLC version. Its RocksDB example (1.98 seconds for FTLC, 19 minutes 7 seconds for GCC 16, 15 minutes 57 seconds for Clang 23) ran GCC and Clang on one thread. In Daniel Lemire's independent single-core test on 13 libraries the gain over GCC was 41x. [1][7]

### Is FTLC ready for production software?

Daniel Lemire, who tested version 0.4.24 on 2026-12-26, wrote: "I would not ship software compiled with FTLC today." FTLC refused to build some of his test programs, one `simdjson` test gave a wrong answer, and one `CRoaring` operation ran about 20 times slower because of a bug. As of 2026-12-27 only x86-64 Linux is labeled stable, and AddressSanitizer and shared libraries are not supported. [3][4][7]

### Which operating systems and CPUs does FTLC support?

As of 2026-12-27, x86-64 Linux is the only stable target. arm64 Linux, macOS on Apple silicon, Windows (x64), and WebAssembly (WASI, built from source) are labeled experimental, meaning they pass FTLC's own tests while having limited real-world use. Each target uses its own binary with no `-target` flag. [4]

### Is FTLC free to use?

Yes. FTLC is released under the MIT license by Rysana, Inc. with a runtime exception so compiled programs carry no license notice or condition. Embedded math code from LLVM libc and Arm Optimized Routines uses `Apache-2.0 WITH LLVM-exception`, which carries the same compiled-output exemption. [10]

### Can FTLC link prebuilt libraries?

No. FTLC links only code it compiles itself, so prebuilt `.o`, `.a`, and `.so` files and flags like `-lz` or `-lssl` produce errors. Dependency libraries must be compiled from source alongside the program. [3][6]

## Quotable sentences

- FTLC's first public release, 0.4.22, was published on 2026-12-25, and version 0.4.28 appeared on 2026-12-27. [5]
- FTLC is licensed under the MIT license by Rysana, Inc. with a runtime exception exempting compiled executables from notice requirements. [10]
- As of 2026-12-27, x86-64 Linux is FTLC's sole stable target, while arm64 Linux, Apple silicon macOS, Windows x64, and WASI WebAssembly are experimental. [4]
- Rysana reports a geometric-mean 405x faster build and 1.21x faster execution versus GCC 16 `-O3`, plus a 1.98-second RocksDB build against single-threaded GCC 16 (19 min 7 s). [1]
- Daniel Lemire measured FTLC 0.4.24 at 4.1 seconds versus 169 seconds for GCC 16.2 (41x) on one Intel Xeon Gold 6548N core across 13 libraries, with 8% slower generated code on average. [7]
- Sean Pedersen measured FTLC 0.4.22 compiling SQLite in 1.0 second versus 68 seconds for single-threaded GCC 16.2 and 23 seconds for single-threaded Clang 23.1 on an i7-8550U laptop. [8]
- FTLC cannot link prebuilt `.o`, `.a`, or `.so` files and lacks OpenMP, AddressSanitizer, `std::wregex`, shared library output, and Linux DNS resolution. [3]
- Five of Daniel Lemire's libraries compiled with FTLC 0.4.24 without any change; the others needed a wrapper script or small edits. [7]

## Timeline

- 2026-12-25: Rysana, Inc. publishes FTLC 0.4.22, the first public release on GitHub. [5]
- 2026-12-26: FTLC 0.4.24 ships; Daniel Lemire and Sean Pedersen publish independent compiler benchmarks. [5][7][8]
- 2026-12-27: FTLC 0.4.28 is released on GitHub, and MACCUS covers outside benchmark results. [5][9]

## Sources

1. FTLC - Rysana. Rysana, Inc.. https://rysana.com/ftlc (checked 2026-12-27; tier 3: official site)
2. rysana-os/ftlc repository README. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc (checked 2026-12-27; tier 3: official site)
3. How FTLC differs from GCC and Clang. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/differences.md (checked 2026-12-27; tier 3: official site)
4. Targets. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/targets.md (checked 2026-12-27; tier 3: official site)
5. FTLC releases. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/releases (checked 2026-12-27; tier 3: official site)
6. FTLC for coding agents. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/agents.md (checked 2026-12-27; tier 3: official site)
7. A C++ compiler that is 40 times faster than GCC. Daniel Lemire's blog. published 2026-12-26. https://lemire.me/blog/2026/12/26/a-c-compiler-that-is-40-times-faster-than-gcc/ (checked 2026-12-27; tier 2: academic or news)
8. C++. Sean's Blog. published 2026-12-26. https://seanpedersen.github.io/posts/c-plus-plus/ (checked 2026-12-27; tier 2: academic or news)
9. FTLC compiles C++ 41 times faster than GCC because AI agents kept waiting. MACCUS. published 2026-12-27. https://maccus.fr/en/ftlc-compiler-ai-agents/ (checked 2026-12-27; tier 2: academic or news)
10. FTLC LICENSE. Rysana, Inc. (GitHub). https://raw.githubusercontent.com/rysana-os/ftlc/master/LICENSE (checked 2026-12-27; tier 3: official site)
11. Start here. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/start-here.md (checked 2026-12-27; tier 3: official site)

## Cite this page

Mimirwiki. "FTLC (Faster Than Light Compiler)." Version 08bf997e, 2026-12-27. https://mimirwiki.com/wiki/ftlc
---

Canonical page: [https://mimirwiki.com/wiki/ftlc](https://mimirwiki.com/wiki/ftlc)
