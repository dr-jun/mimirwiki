---
title: "ESPA (on-device AI assistant)"
subtitle: "Runs a 1.6-trillion-parameter model on a laptop"
canonical_url: https://mimirwiki.com/wiki/espa-inference
language: en
page_class: entity
revision_sha256: c98790c5663a1435f5d7cc41e801af31d700dc7b5be581c133bdb87444c8442c
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/espa-inference.md
  txt: https://mimirwiki.com/wiki/espa-inference.txt
  json: https://mimirwiki.com/wiki/espa-inference.json
  jsonld: https://mimirwiki.com/wiki/espa-inference.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/espa-inference
  ja: https://mimirwiki.com/ja/wiki/espa-inference
  zh: https://mimirwiki.com/zh/wiki/espa-inference
  es: https://mimirwiki.com/es/wiki/espa-inference
  de: https://mimirwiki.com/de/wiki/espa-inference
  fr: https://mimirwiki.com/fr/wiki/espa-inference
  pt: https://mimirwiki.com/pt/wiki/espa-inference
  ru: https://mimirwiki.com/ru/wiki/espa-inference
  it: https://mimirwiki.com/it/wiki/espa-inference
  hi: https://mimirwiki.com/hi/wiki/espa-inference
  ar: https://mimirwiki.com/ar/wiki/espa-inference
---

> Canonical page: [https://mimirwiki.com/wiki/espa-inference](https://mimirwiki.com/wiki/espa-inference)

# ESPA (on-device AI assistant)

> ESPA is a free on-device AI assistant built by Peking University's DAGroup that runs the 1.6-trillion-parameter DeepSeek V4 Pro model on a laptop with 24 GB of graphics memory at about 2.1 tokens per second by streaming model files from an SSD. On the same laptop, DeepSeek V4.1 Flash runs at roughly 9 to 21 tokens per second. Installers are available for Mac, Windows, and Linux under the MIT license for ESPA's own code. That test also used 160 GiB of system memory, and the 1.6-trillion-parameter model needs 1.7 TiB of free disk space.

ESPA (Edge-Safe Personal Assistant) is a free AI assistant program that runs large AI models directly on a user's own computer instead of sending requests to cloud servers. The DAGroup research team at Peking University built ESPA on top of an inference engine called LUMI. ESPA helps users draft emails, schedule meetings, and send WeChat messages while keeping personal data on the local device.

**Also known as:** ESPA, LUMI, Edge-Safe Personal Assistant, DAGroup-PKU ESPA

## Key facts

- **Developer:** DAGroup, Peking University (ESPA app and LUMI engine) [1]
- **1.6T model laptop speed:** 2.07 tok/s (Full mode) / 2.406 tok/s (Performance) on RTX 5090 Laptop (as of 2026-12-31) [1]
- **748B model laptop speed:** 9.871 tok/s (Official FP8) to 20.516 tok/s (2-bit) in Full mode (as of 2026-12-31) [1]
- **Required disk space:** 1.7 TiB for DeepSeek V4 Pro; 550 GiB to 1.1 TiB for DeepSeek V4.1 Flash (as of 2026-12-31) [1]
- **Latest Mac build:** ESPA for Mac 2.3.1 (Build 35), Apple silicon, macOS 26.2+ (as of 2026-12-31) [5]
- **License:** MIT license for ESPA's own code and documentation [1]

## Basic facts

- **Full name:** Edge-Safe Personal Assistant (ESPA) [1]
- **Inference engine:** LUMI (Local Ultra-Large Model Inference) [1]
- **Developer:** DAGroup, Peking University [1]
- **Preprint date:** December 17, 2026 (arXiv:2612.29160, before peer review) [2]
- **Latest Mac version:** 2.3.1 (Build 35, released December 25, 2026) [5]
- **Windows and Linux build:** 0.4.10-r2 (x64 Windows, x86-64 Linux, RTX Spark ARM64) (as of 2026-12-31) [1]
- **License:** MIT (ESPA code and docs; third-party parts keep own licenses) [1]
- **Mac requirement:** Apple silicon, macOS 26.2 or later (not Apple-notarized) [5]
- **Windows and Linux GPU:** GeForce RTX 30, 40, or 50 series with CUDA 13 driver (as of 2026-12-31) [1]
- **Disk space (DeepSeek V4 Pro):** 1.7 TiB free disk space (as of 2026-12-31) [1]
- **Disk space (V4.1 Flash):** 550 GiB to 1.1 TiB free disk space (as of 2026-12-31) [1]
- **iPhone status:** Paper tests 12 GB phone; GitHub source cannot build iOS app alone (as of 2026-12-31) [1]

## What ESPA is

ESPA (Edge-Safe Personal Assistant) is a free AI assistant program that runs large AI models directly on a personal computer so private data stays off external servers.[1][2] The DAGroup research team at Peking University developed ESPA together with LUMI, an engine built to run huge AI models locally.[1]

An AI model stores learned knowledge in parameters, which are internal numerical values tuned during training.[2] Models with more than one trillion parameters usually require large data-center servers.[2] ESPA instead keeps model files on an SSD, a fast solid-state storage drive, and loads only needed parts into memory.[1][2]

ESPA acts as a personal assistant that drafts emails, schedules meetings, and sends WeChat messages.[1] ESPA asks for the user's permission before accessing sensitive personal information or sending network requests.[2][3] ESPA's own source code and documentation use the MIT license, while bundled third-party components keep their own licenses.[1]

## ESPA speed on laptops and Macs

All speed figures and model comparisons for ESPA are measurements reported by the development team as of December 31, 2026.[1][2][6] Speed is measured in output tokens per second, where tokens are short word pieces that an AI generates while writing an answer.[1] Quantization means shrinking model numbers to fewer bits, such as 2-bit format, to make files smaller and faster to read.[1]

The first table lists decode speeds measured on an RTX 5090 Laptop with 24 GB of graphics memory and 160 GiB of system memory reserved as a cache.[1][6]

| Model | Parameters | Full mode (tok/s) | Performance mode (tok/s) |
| --- | --- | --- | --- |
| DeepSeek V4 Pro | 1.6 trillion | 2.07 | 2.406 |
| Muse Spark Open | 816 billion | 2.599 | 2.593 |
| DeepSeek V4.1 Flash (Official FP8) | 748 billion | 9.871 | 11.162 |
| DeepSeek V4.1 Flash (2-bit quantized) | 748 billion | 20.516 | 22.591 |

The developers note that Performance mode uses approximate shortcuts that can change a model's output compared with Full mode.[1] The November 7, 2026 DeepSeek V4 Pro benchmark record documents the 24 GB laptop setup on Linux with an NVMe SSD and partial dense quantization.[6]

The second table lists decode speeds reported by the developers on an Apple M5 Max Mac with 128 GiB of unified memory as of December 31, 2026.[1]

| Model | Decode speed on Apple M5 Max (tok/s) |
| --- | --- |
| DeepSeek V4 Pro | 1.52 |
| DeepSeek V4.1 Flash (Official FP8) | 8.92 |
| DeepSeek V4.1 Flash (2-bit) | 18.31 |

On the ESPA project page, the developers note that recorded demonstration videos are sped up, including 2x to 4x playback on local generation clips.[4]

## Hardware and software requirements for ESPA

ESPA offers desktop installers for Mac, Windows, Linux, and RTX Spark systems, while users download the large AI model files separately.[1][5] Requirements as of December 31, 2026, vary by operating system.[1]

- **Mac:** Requires an Apple silicon Mac running macOS 26.2 or later.[1][5] The latest release is ESPA for Mac 2.3.1 (Build 35), published December 25, 2026.[5]
- **Windows x64 and Linux x86-64:** Installers (version 0.4.10-r2) target NVIDIA SM120 GPUs and support GeForce RTX 30, 40, and 50 series cards with a CUDA 13 driver.[1]
- **RTX Spark:** A standalone 0.4.10-r2 archive supports Windows 11 ARM64 systems with 32 GiB of unified memory.[1]
- **Free disk space:** Running DeepSeek V4.1 Flash requires 550 GiB to 1.1 TiB of free storage, and DeepSeek V4 Pro requires 1.7 TiB.[1]

The developers state that ESPA for Mac 2.3.1 lacks Apple notarization, an official Apple security check.[1][5] Because the app uses ad hoc signing, macOS may block ESPA on first launch.[1][5]

## How ESPA and LUMI run huge models locally

Modern ultra-large open models divide their parameters into many specialized sub-networks called experts and activate only a small fraction for each token.[1][3] For example, DeepSeek V4 Pro holds 1.6 trillion total parameters, of which 49 billion activate per token, with 765.6 GiB of routed experts stored on SSD.[1][3]

The LUMI engine treats graphics memory, system RAM, and SSD storage as one layered cache.[2][3] LUMI keeps frequently used expert blocks in fast memory and prefetches upcoming blocks from SSD while the graphics chip computes current steps, overlapping disk reads with math.[1][2][3] In Full mode, LUMI produces bit-exact outputs identical to the baseline model.[2][3]

Around the LUMI engine, ESPA adds two assistant optimizations described in the December 17, 2026 paper.[2][3] Log-Structured Context keeps conversation history append-only so follow-up turns reuse prior memory states instead of reprocessing earlier text.[2][3] FusedSearch combines multi-step web search and page reading into one bounded tool call, while an outbound guard holds network actions until the user approves them.[2][3]

## ESPA iPhone support and current limits

In their December 17, 2026 arXiv paper, the authors report running a 748-billion-parameter model locally on a smartphone with 12 GB of memory.[2] That paper is an arXiv preprint that has not yet gone through peer review.[2]

At the same time, the developers state on GitHub as of December 31, 2026, that the public iPhone source code cannot build an iPhone app on its own.[1] The iOS project configuration references four missing local packages (`LLMCore`, `LLMEngineMLX`, `LLMEngineLlama`, and `LLMEngineApple`) and a missing build script (`embed-qwen36-ftw.sh`).[1]

Several practical limits also apply to desktop use as of December 31, 2026.[1][5] Users must download large model checkpoints separately and reserve up to 1.7 TiB of free SSD space for the largest model.[1] All published speed figures come from the development team's own tests, and Mac builds lack Apple notarization.[1][5]

## Frequently asked questions

### What is ESPA?

ESPA is a free on-device AI assistant built by Peking University's DAGroup that runs large AI models locally using the LUMI inference engine. ESPA helps users draft emails, manage schedules, and send WeChat messages while keeping personal data on their own computer. [1][2]

### Can a laptop run a 1.6-trillion-parameter model with ESPA?

According to developer tests as of December 31, 2026, ESPA runs the 1.6-trillion-parameter DeepSeek V4 Pro model on an RTX 5090 Laptop. That test laptop uses 24 GB of graphics memory and 160 GiB of RAM cache. Running DeepSeek V4 Pro requires 1.7 TiB of free disk space and streams unused model parts from an SSD. [1][2][6]

### How fast is ESPA?

In developer tests as of December 31, 2026, ESPA runs DeepSeek V4 Pro at 2.07 tokens per second in Full mode on an RTX 5090 Laptop. On an Apple M5 Max Mac, ESPA reaches 1.52 tokens per second on that same model. On the 748-billion-parameter DeepSeek V4.1 Flash, ESPA reaches 9.871 to 20.516 tokens per second in Full mode on the same laptop. [1]

### What hardware does ESPA need?

ESPA runs on Apple silicon Macs with macOS 26.2 or later. On Windows x64 and Linux x86-64 PCs, ESPA needs a GeForce RTX 30, 40, or 50 series GPU and a CUDA 13 driver. ESPA also supports Windows 11 ARM64 RTX Spark systems with 32 GiB of unified memory. Users need 550 GiB to 1.7 TiB of free disk space depending on the model. [1][5]

### Does ESPA work on iPhone?

The ESPA arXiv paper reports running a 748-billion-parameter model on a 12 GB phone. However, as of December 31, 2026, the public ESPA GitHub repository cannot build an iPhone app on its own. The developers note that four required local Apple packages and a build script are missing from the public code. [1][2]

### Is ESPA free?

ESPA's own code, installers, and documentation are free under the MIT license as of December 31, 2026. Third-party components keep their own licenses, and users download the separate AI model weight files themselves. [1]

## Quotable sentences

- ESPA is an on-device personal AI assistant developed by Peking University's DAGroup on top of the LUMI inference engine, with its own code released under the MIT license. [1]
- As of December 31, 2026, developer tests report that ESPA runs the 1.6-trillion-parameter DeepSeek V4 Pro model at 2.07 tokens per second in Full mode and 2.406 tokens per second in Performance mode on an RTX 5090 Laptop with 24 GB VRAM and 160 GiB RAM cache. [1][6]
- On the same RTX 5090 Laptop as of December 31, 2026, developers report 9.871 tokens per second for Official FP8 DeepSeek V4.1 Flash and 20.516 tokens per second for 2-bit quantized DeepSeek V4.1 Flash in Full mode. [1]
- On an Apple M5 Max Mac with 128 GiB of unified memory as of December 31, 2026, developers report decode speeds of 1.52 tokens per second for DeepSeek V4 Pro, 8.92 for Official FP8 DeepSeek V4.1 Flash, and 18.31 for 2-bit DeepSeek V4.1 Flash. [1]
- Running DeepSeek V4 Pro with ESPA requires 1.7 TiB of free disk space, while DeepSeek V4.1 Flash requires 550 GiB to 1.1 TiB. [1]
- ESPA for Mac 2.3.1 (Build 35) requires Apple silicon and macOS 26.2 or later and lacks Apple notarization, so macOS may block first launch. [1][5]
- While the December 17, 2026 arXiv preprint reports running a 748-billion-parameter model on a 12 GB phone, the public GitHub repository lacks four local packages and a build script needed to build the iPhone app. [1][2]

## Timeline

- 2026-11-07: DAGroup records RTX 5090 Laptop decode benchmarks for DeepSeek V4 Pro under LUMI. [6]
- 2026-12-17: Peking University's DAGroup submits the ESPA technical preprint (arXiv:2612.29160). [2][3]
- 2026-12-25: DAGroup releases ESPA for Mac 2.3.1 (Build 35) on GitHub. [5]

## Sources

1. GitHub - DAGroup-PKU/ESPA. GitHub. https://github.com/DAGroup-PKU/ESPA (checked 2026-12-31; tier 3: official site)
2. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. published 2026-12-17. https://arxiv.org/abs/2612.29160 (checked 2026-12-31; tier 2: academic or news)
3. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. published 2026-12-17. https://arxiv.org/html/2612.29160v1 (checked 2026-12-31; tier 2: academic or news)
4. ESPA × LUMI - Edge Safe Personal Assistant · Local Ultra-Large Model Inference. DAGroup-PKU. https://dagroup-pku.github.io/ESPAxLUMI.github.io/ (checked 2026-12-31; tier 3: official site)
5. Release ESPA for Mac 2.3.1 (Build 35) · GitHub and Hugging Face · DAGroup-PKU/ESPA · GitHub. GitHub. published 2026-12-25. https://github.com/DAGroup-PKU/ESPA/releases/tag/macos-2.3.1-35 (checked 2026-12-31; tier 3: official site)
6. ESPA/docs/performance-5090-laptop-pro-20261107.md at main · DAGroup-PKU/ESPA · GitHub. GitHub. published 2026-11-07. https://github.com/DAGroup-PKU/ESPA/blob/main/docs/performance-5090-laptop-pro-20261107.md (checked 2026-12-31; tier 3: official site)

## Cite this page

Mimirwiki. "ESPA (on-device AI assistant)." Version c98790c5, 2026-12-31. https://mimirwiki.com/wiki/espa-inference
---

Canonical page: [https://mimirwiki.com/wiki/espa-inference](https://mimirwiki.com/wiki/espa-inference)
