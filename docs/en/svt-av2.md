---
title: "SVT-AV2 (Scalable Video Technology for AV2)"
subtitle: "Open-source BSD-3-Clause-Clear software encoder for the AOMedia AV2 video format, shipping its first official v0.1 release in December 2026"
canonical_url: https://mimirwiki.com/wiki/svt-av2
language: en
page_class: entity
revision_sha256: ddd98dac7f7f237b37fbfa9cbd6ef5588119facb1b78decb80492bbf259c9fd5
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/wiki/svt-av2.md
  txt: https://mimirwiki.com/wiki/svt-av2.txt
  json: https://mimirwiki.com/wiki/svt-av2.json
  jsonld: https://mimirwiki.com/wiki/svt-av2.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/svt-av2
  ja: https://mimirwiki.com/ja/wiki/svt-av2
  zh: https://mimirwiki.com/zh/wiki/svt-av2
  es: https://mimirwiki.com/es/wiki/svt-av2
  de: https://mimirwiki.com/de/wiki/svt-av2
  fr: https://mimirwiki.com/fr/wiki/svt-av2
  pt: https://mimirwiki.com/pt/wiki/svt-av2
  ru: https://mimirwiki.com/ru/wiki/svt-av2
  it: https://mimirwiki.com/it/wiki/svt-av2
  hi: https://mimirwiki.com/hi/wiki/svt-av2
  ar: https://mimirwiki.com/ar/wiki/svt-av2
---

> Canonical page: [https://mimirwiki.com/wiki/svt-av2](https://mimirwiki.com/wiki/svt-av2)

# SVT-AV2 (Scalable Video Technology for AV2)

> Following AOMedia's release of the AV2 v1.0.0 specification and libavm reference code on May 28, 2026, the SVT-AV2 repository (created March 26, 2026) became publicly testable in December 2026 and tagged its first official release, v0.1 (commit 3864e44), dated December 22, 2026 and published on GitHub on December 25, 2026 (01:19 UTC). SVT-AV2 v0.1 supports random-access (VOD) encoding with 8-bit and 10-bit YUV/Y4M input, presets MRS (-2) through M5 (default M5), and multi-view coding (2 to 4 views), producing IVF or raw OBU output verified bit-exactly against libavm v1.0.0. As of December 26, 2026, it held 250 GitHub stars, 18 forks, and 27 open issues; features such as film grain synthesis, HDR metadata, real-time mode, and lossless coding are not yet supported. Independent BD-rate and speed benchmarks remain unconfirmed.

SVT-AV2 (Scalable Video Technology for AV2) is an open-source software video encoder for the Alliance for Open Media's (AOMedia) AV2 video coding specification, developed under the AOMedia Software Implementation Working Group (SIWG). Distributed under the BSD 3-Clause Clear License, it builds on the SVT-AV1 architecture and provides both an encoder library and command-line tool named svtav2.

**Also known as:** Scalable Video Technology for AV2, svtav2, AOMediaCodec/SVT-AV2, AV2 encoder

## Key facts

- **Working Group:** AOMedia Software Implementation Working Group (SIWG) [5]
- **License:** BSD 3-Clause Clear License + AOMedia Patent License 1.0 [6]
- **First Official Release:** v0.1 (tagged Dec 22, 2026; published Dec 25, 2026 01:19 UTC; commit 3864e44) [3]
- **Binary / Library Name:** svtav2 (CLI and encoder library) [1]
- **GitHub Metrics:** 250 stars, 18 forks, 27 open issues (as of Dec 26, 2026) (as of 2026-12-26) [2]
- **Underlying Codec Spec:** AV2 v1.0.0 (released May 28, 2026 by AOMedia) [8]

## Basic facts

- **Name:** SVT-AV2 (svtav2) [5]
- **Organization:** Alliance for Open Media (SIWG) [5]
- **Primary Language:** C (with x86-64 and AArch64 SIMD) [2]
- **License:** BSD 3-Clause Clear License [6]
- **Repo Created:** March 26, 2026 [2]
- **Latest Release:** v0.1 (tag 2026-12-22; published 2026-12-25) [4]
- **Bitstream Reference:** libavm v1.0.0 (AV2 specification) [5]
- **Platforms (CI):** Linux, macOS, Windows (64-bit x86-64 and AArch64) [7]

## Relationship to SVT-AV1 and the AV2 specification

SVT-AV2 implements AOMedia's next-generation **AV2** video coding format on the multi-threaded, process-based Scalable Video Technology (SVT) architecture inherited from SVT-AV1 (founded by Intel with Netflix and adopted by AOMedia SIWG in August 2020).[5] AOMedia released the **AV2 Bitstream & Decoding Process Specification v1.0.0** and its `avm` reference software on **May 28, 2026**, highlighting goals around higher compression efficiency, streaming, broadcasting, video conferencing, AR/VR, split-screen delivery, and improved screen content handling.[8][9]

Targeting production VOD, real-time communication (RTC), live streaming, and still images, SVT-AV2 ships both its encoder library and command-line application under the name `svtav2`.[5] Independent tech coverage by Phoronix noted that Intel and partner organizations lead development as a formal AOMedia project, framing it as the successor path to SVT-AV1.[10][11]

## December 2026 v0.1 release and current feature scope

Following earlier release candidates such as `v0.1-rc2` reported on December 19, 2026, `AOMediaCodec/SVT-AV2` published its first official release, **`v0.1`**, tagged December 22, 2026 (commit `3864e44`, GPG-verified by Christopher Degawa) and released on GitHub on December 25, 2026 at 01:19 UTC.[3][4][11] The complete `v0.1` changelog lists:

- **Encoder**: One-pass VBR widens the maximum q range according to the size of a large frame overshoot (#609); optimizations for Cross-component transform (CCTX) using U/V coefficient correlation and Inter Secondary Transform (IST) (#612).[4]
- **Arm**: Added a Neon implementation of high-bit-depth bicubic gradient interpolation for optical-flow refinement (#611).[4]
- **Build and CI**: Re-imported `PATENTS` from `avm` and renamed `PATENTS.md` to `PATENTS` (#610); fork pull request builds check out the exact PR head commit and locate the compile action in cone mode (#613).[4]

According to the repository README, `v0.1` verifies bit-exact reconstruction against `libavm v1.0.0`, supports **random-access (VOD)** encoding with presets **MRS (-2), MR (-1), M0 to M5** (default M5), rate control via CRF (default), CQP, capped CRF, and 1/2-pass VBR (CBR only in experimental low delay), **8-bit/10-bit** raw YUV or Y4M input (4:2:0, 4:2:2, 4:4:4), **2 to 4 multi-view streams**, and IVF or raw OBU output.[5] Features **not yet supported** include film grain synthesis, HDR metadata, color description signaling, resize/reference scaling, switch frames, lossless coding, segmentation (`--aq-mode 1`, ROI maps), and real-time (`--rtc`) mode; upstream FFmpeg, GStreamer, HandBrake, and libavif do not yet integrate SVT-AV2 (a patch series exists in `ffmpeg_plugin/` for FFmpeg n9.0).[5][11]

## Build requirements, SIMD support, and licensing

SVT-AV2 builds with CMake on 64-bit platforms only (32-bit targets are unsupported); x86-64 builds also require NASM.[5][7] Continuous integration covers **Linux x86-64** (GCC, Clang), **macOS** on Apple Silicon and x86-64 (Apple Clang), and **Windows x86-64** (Visual Studio 2019, MinGW-w64 GCC).[7]

Runtime CPU dispatch selects the fastest SIMD implementation supported: **SSE2, SSSE3, SSE4.1, AVX2, and AVX-512** on x86-64, and **Neon** (including RDM, DotProd, I8MM), **SVE**, and **SVE2** on AArch64.[7] The documentation recommends many cores plus AVX2 or Neon, noting presets MRS through M0 can consume over 1 GB of memory even on small clips depending on resolution, lookahead, and parallelism level (`--lp`, 0 to 6).[7]

The encoder is licensed under the **BSD 3-Clause Clear License** (copyright 2021, Alliance for Open Media), which permits commercial redistribution with notice requirements while explicitly granting **no express or implied patent license** inside the BSD file itself; the repository README notes pairing with the **Alliance for Open Media Patent License 1.0**.[5][6]

## Repository activity and unconfirmed items

As of December 26, 2026, the GitHub API snapshot for `AOMediaCodec/SVT-AV2` recorded **250 stars**, **18 forks**, **14 watchers**, and **27 open issues** (created March 26, 2026; primary language C).[2] Notice that `README.md` states the project currently keeps at most 10 pull requests open and welcomes carefully reviewed AI-assisted contributions under AOMedia's policy.[5]

As of December 26, 2026, **no independent BD-rate compression efficiency or encoding-speed benchmarks** comparing SVT-AV2 `v0.1` against SVT-AV1 or `libavm` had been published (Phoronix noted preliminary CPU testing was just beginning on December 25), and **commercial hardware AV2 decoder rollout timelines** remain unconfirmed in the cited sources.[5][10]

## Frequently asked questions

### How is SVT-AV2 different from SVT-AV1, and when was the AV2 specification released?

SVT-AV2 targets AOMedia's newer AV2 video codec while reusing the multi-threaded SVT architecture introduced by SVT-AV1. AOMedia released the AV2 v1.0.0 specification and reference software on May 28, 2026. [5][8]

### What changed in the first official SVT-AV2 v0.1 release?

SVT-AV2 v0.1 (tagged December 22, 2026) widened the one-pass VBR maximum q range for large overshoots (#609), optimized CCTX and IST transforms (#612), added Arm Neon high-bit-depth bicubic gradient interpolation (#611), renamed PATENTS.md to PATENTS from avm (#610), and fixed fork PR CI checkouts (#613). [4]

### Can SVT-AV2 be included in commercial streaming software?

Yes under the BSD 3-Clause Clear License terms (plus the AOMedia Patent License 1.0 noted in the README), provided copyright and disclaimer notices are preserved. Note that v0.1 is an early release whose CLI options, output, and API may change between commits. [5][6]

### What are the library and command-line tool names for SVT-AV2?

Both the encoder library and the command-line executable are named svtav2. [1][5]

### Which platforms, CPUs, and features are supported or missing in v0.1?

SVT-AV2 builds on 64-bit Linux, macOS, and Windows with x86-64 (up to AVX-512, requires NASM) and AArch64 (Neon, SVE, SVE2) SIMD. Random-access (VOD) 8/10-bit encoding and 2-to-4 multi-view streams work, while film grain synthesis, HDR metadata, lossless coding, segmentation, real-time mode, and upstream FFmpeg/HandBrake support are not yet included. [5][7]

## Quotable sentences

- SVT-AV2 v0.1 (commit 3864e44, tagged December 22, 2026 and published December 25, 2026) is the first official release of the AOMedia SIWG software AV2 encoder. [3][4]
- AOMedia released the AV2 v1.0.0 specification and libavm reference code on May 28, 2026. [8]
- SVT-AV2 is distributed under the BSD 3-Clause Clear License (which disclaims patent grants) alongside the AOMedia Patent License 1.0 referenced in the README. [5][6]
- As of December 26, 2026, AOMediaCodec/SVT-AV2 had 250 stars, 18 forks, and 27 open issues on GitHub; independent BD-rate and speed benchmarks remain unconfirmed. [2][10]

## Timeline

- 2020-08: Predecessor SVT-AV1 is adopted by the AOMedia Software Implementation Working Group. [5]
- 2026-03-26: The AOMediaCodec/SVT-AV2 GitHub repository is created. [2]
- 2026-05-28: AOMedia releases the AV2 Bitstream & Decoding Process Specification v1.0.0 and AVM reference code. [8]
- 2026-12-19: Phoronix reports early public availability of SVT-AV2 at release candidate v0.1-rc2. [11]
- 2026-12-22: SVT-AV2 v0.1 (commit 3864e44) is tagged as the first official release. [3]
- 2026-12-25: SVT-AV2 v0.1 is published on GitHub Releases (01:19 UTC) and covered by Phoronix. [4][10]

## Sources

1. AOMediaCodec/SVT-AV2 GitHub Repository. GitHub / Alliance for Open Media. https://github.com/AOMediaCodec/SVT-AV2 (checked 2026-12-26; tier 3: official site)
2. AOMediaCodec/SVT-AV2 GitHub REST API Metadata. GitHub. https://api.github.com/repos/AOMediaCodec/SVT-AV2 (checked 2026-12-26; tier 3: official site)
3. SVT-AV2 Release [v0.1] - 2026-12-22. GitHub / Alliance for Open Media. published 2026-12-22. https://github.com/AOMediaCodec/SVT-AV2/releases/tag/v0.1 (checked 2026-12-26; tier 3: official site)
4. SVT-AV2 v0.1 Release JSON (GitHub API). GitHub. published 2026-12-25. https://api.github.com/repos/AOMediaCodec/SVT-AV2/releases/tags/v0.1 (checked 2026-12-26; tier 3: official site)
5. SVT-AV2 README.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/README.md (checked 2026-12-26; tier 3: official site)
6. SVT-AV2 LICENSE.md (BSD 3-Clause Clear License). GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/LICENSE.md (checked 2026-12-26; tier 3: official site)
7. SVT-AV2 System-Requirements.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/Docs/System-Requirements.md (checked 2026-12-26; tier 3: official site)
8. AV2 Specification v1.0.0. Alliance for Open Media. published 2026-05-28. https://av2.aomedia.org/ (checked 2026-12-26; tier 3: official site)
9. Alliance for Open Media Official Website. Alliance for Open Media. https://aomedia.org/ (checked 2026-12-26; tier 3: official site)
10. SVT-AV2 v0.1 Tagged As First Official Release. Phoronix. published 2026-12-25. https://www.phoronix.com/news/SVT-AV2-0.1 (checked 2026-12-26; tier 2: academic or news)
11. SVT-AV2 Available For Testing As First Open-Source AV2 Encoder. Phoronix. published 2026-12-19. https://www.phoronix.com/news/SVT-AV2-Available (checked 2026-12-26; tier 2: academic or news)

## Cite this page

Mimirwiki. "SVT-AV2 (Scalable Video Technology for AV2)." Version ddd98dac, 2026-12-26. https://mimirwiki.com/wiki/svt-av2
---

Canonical page: [https://mimirwiki.com/wiki/svt-av2](https://mimirwiki.com/wiki/svt-av2)
