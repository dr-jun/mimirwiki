---
title: "Google LiteRT"
subtitle: "Google's cross-platform on-device ML and GenAI runtime, updated with desktop accelerators on December 17, 2026"
canonical_url: https://mimirwiki.com/wiki/google-litert
language: en
page_class: entity
revision_sha256: 72254fe157ee1fdc758235c62bb048505670dfb38871201e22f2ecf30f7e3987
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/google-litert.md
  txt: https://mimirwiki.com/wiki/google-litert.txt
  json: https://mimirwiki.com/wiki/google-litert.json
  jsonld: https://mimirwiki.com/wiki/google-litert.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/google-litert
  ja: https://mimirwiki.com/ja/wiki/google-litert
  zh: https://mimirwiki.com/zh/wiki/google-litert
  es: https://mimirwiki.com/es/wiki/google-litert
  de: https://mimirwiki.com/de/wiki/google-litert
  fr: https://mimirwiki.com/fr/wiki/google-litert
  pt: https://mimirwiki.com/pt/wiki/google-litert
  ru: https://mimirwiki.com/ru/wiki/google-litert
  it: https://mimirwiki.com/it/wiki/google-litert
  hi: https://mimirwiki.com/hi/wiki/google-litert
  ar: https://mimirwiki.com/ar/wiki/google-litert
---

> Canonical page: [https://mimirwiki.com/wiki/google-litert](https://mimirwiki.com/wiki/google-litert)

# Google LiteRT

> On December 17, 2026, Google introduced three native desktop hardware accelerators in LiteRT for running Gemma 4 locally: NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI on the Apple Neural Engine (macOS), and Intel OpenVINO on Intel NPUs (Windows). Google's internal benchmarks reported faster long-context prefill/decode and large energy reductions versus baseline paths on selected devices, though independent cross-hardware testing has not yet confirmed how broadly those gains generalize.

Google LiteRT is an on-device machine learning and generative AI runtime developed by Google AI Edge for high-performance deployment across mobile, desktop, and edge platforms.

**Also known as:** LiteRT, LiteRT-LM, Google AI Edge LiteRT

## Key facts

- **Developer:** Google AI Edge [4]
- **Desktop update date:** December 17, 2026 [1]
- **New backends:** NVIDIA TensorRT RTX, Apple Core AI, Intel OpenVINO [1]
- **Flagship demo models:** Gemma 4 26B-A4B, Gemma 4 E2B, Gemma 4 12B [1]
- **Source repos:** github.com/google-ai-edge/LiteRT & LiteRT-LM [6]

## Basic facts

- **Developer:** Google AI Edge [4]
- **Category:** On-device ML & generative AI inference runtime [6]
- **LLM companion:** LiteRT-LM [7]
- **Desktop backends (Dec 2026):** TensorRT RTX 1.7, Core AI, OpenVINO [1]
- **OS targets:** Windows, Linux, macOS, mobile & edge [1]
- **Benchmark caveat:** Google internal runs (Dec 2026); varies by workload [1]

## What LiteRT and LiteRT-LM do

LiteRT is Google's on-device runtime for running machine learning and generative AI models across edge platforms, providing a portable API that avoids custom vendor-specific compilation code.[1][6] Alongside its general runtime documentation, Google maintains LiteRT-LM specifically for local large language model execution.[7]

On December 17, 2026, Google announced native desktop hardware accelerators co-engineered with NVIDIA, Apple, and Intel to speed up local execution of open-weight Gemma 4 models across GPUs and NPUs.[1]

## Three desktop backends introduced December 17, 2026

| Backend | OS / hardware target | Gemma 4 model tested | Google internal benchmark claim |
| --- | --- | --- | --- |
| NVIDIA TensorRT RTX 1.7 | Windows & Linux (RTX GPUs, e.g., RTX 5080 / RTX Spark) | Gemma 4 26B-A4B (MoE) | 64k prefill 7,157 tok/s (1.6x vs llama.cpp; TTFT 15.1s -> 9.0s), decode 159.8 tok/s (1.4x / +48%) [1] |
| Apple Core AI (ANE) | macOS (MacBook Pro M4 Pro Neural Engine) | Gemma 4 E2B | 1.5x faster summarization with 13.2x less energy (~92%) vs default LiteRT GPU backend [1][2] |
| Intel OpenVINO toolkit | Windows (Core Ultra Series 3 NPU, e.g., 386H) | Gemma 4 12B | ~1.3x faster decode at roughly half the SoC decode energy/token vs integrated GPU (WebGPU) [1] |

Each backend targets a distinct device class and model variant, compiling or specializing models on first load and caching them locally.[1]

## Long-context memory and portability notes

For Gemma 4 26B-A4B on a 16 GB VRAM NVIDIA GeForce RTX 5080, Google noted that expert weights take roughly 11.6 GB, so LiteRT keeps KV caches in VRAM and streams overflow weights over CUDA host-mapped memory to support up to 256k context (128k and 256k require at least 20 GiB of free host memory).[1] On a Microsoft Surface Laptop Ultra with NVIDIA RTX Spark at 32k context, Google reported 3,687 tok/s prefill (cutting time to first token 42% from 14.8s to 8.6s) and 72.7 tok/s decode.[1]

Google also noted TensorRT RTX is available as an opt-in backend inside its Antigravity SDK coding agent toolkit, alongside standalone Windows and Linux integration guides.[1]

## Benchmark scope and unverified factors

All speedup and energy-efficiency figures reported on December 17, 2026 come from Google's internal benchmarks under specific hardware, Windows 11 power-plan, quantization, and warm-cache settings (for example, LiteRT-LM TensorRT RTX 1.7 blockwise INT4 QAT vs. llama.cpp v1.1.1 Unsloth QAT UD-Q4_K_XL without the MTP drafter).[1] Whether similar gains hold across other GPUs, drivers, operating systems, workloads, and cold-cache runs remains unconfirmed pending broader independent benchmarks.

## Frequently asked questions

### What desktop accelerators did Google add to LiteRT in December 2026?

Google added NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI targeting the Apple Neural Engine (macOS), and Intel OpenVINO targeting Intel Core Ultra Series 3 NPUs (Windows). [1]

### Do all three backends target the same Gemma 4 model?

No. Google showcased Gemma 4 26B-A4B on NVIDIA TensorRT RTX, Gemma 4 E2B on Apple Core AI/Neural Engine, and Gemma 4 12B on Intel OpenVINO/NPU. [1]

### Are the 1.6x speedup and 13.2x energy reduction independently verified?

No. Those figures come from Google's December 2026 internal benchmarks using specific models, quantization formats, power settings, and hardware; results vary by workload and device. [1]

### How much system memory is required for 256k context on RTX 5080?

Google's benchmark footnote states running 128k and 256k context on the 16 GB VRAM RTX 5080 requires at least 20 GiB of free host memory. [1]

## Quotable sentences

- Google LiteRT is an on-device ML and generative AI runtime paired with LiteRT-LM for local LLM deployment. [6][7]
- On December 17, 2026, Google announced NVIDIA TensorRT RTX, Apple Core AI, and Intel OpenVINO desktop accelerator backends for LiteRT. [1]
- In Google's internal RTX 5080 64k-context benchmark for Gemma 4 26B-A4B, TensorRT RTX 1.7 reached 7,157 tok/s prefill (TTFT 9.0s vs 15.1s on llama.cpp) and 159.8 tok/s decode (+48%). [1]
- On MacBook Pro with M4 Pro, Google reported Gemma 4 E2B on the Apple Neural Engine via Core AI ran 1.5x faster with 13.2x less energy than LiteRT's default GPU backend. [1][2]
- On Intel Core Ultra 9 386H NPU via OpenVINO, Google reported Gemma 4 12B achieved ~1.3x faster decode at roughly half the SoC decode energy per token versus the integrated GPU (WebGPU). [1]
- Google noted all December 2026 desktop figures reflect internal benchmarks under specific quantization and warm-cache conditions. [1]

## Timeline

- 2026-12-17: Google Developers Blog announced TensorRT RTX, Apple Core AI, and Intel OpenVINO accelerators for LiteRT running Gemma 4 on desktop. [1]
- 2026-12-18: Trade coverage highlighted the reported RTX 5080 latency and M4 Pro Neural Engine energy-reduction claims. [2]

## Sources

1. Run Gemma 4 faster on desktop with new LiteRT accelerators. Google Developers Blog. published 2026-12-17. https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (checked 2026-12-19; tier 3: official site)
2. Google says Gemma 4 skips the MacBook Pro GPU and summarizes with 92% less energy. MACCUS. published 2026-12-18. https://maccus.fr/en/gemma-4-litert-accelerators/ (checked 2026-12-19; tier 2: academic or news)
3. Getting started with LiteRT | Google AI Edge. Google for Developers. https://developers.google.com/edge/litert/overview (checked 2026-12-19; tier 3: official site)
4. LiteRT: High-Performance On-Device Machine Learning Framework. Google for Developers. https://developers.google.com/edge/litert (checked 2026-12-19; tier 3: official site)
5. LLM inference on the Raspberry Pi 5 (LiteRT-LM slides). Igalia. https://www.igalia.com/downloads/slides/JoseMariaCasanovaCrespo-LLMinferenceontheRaspberryPi5.pdf (checked 2026-12-19; tier 2: academic or news)
6. google-ai-edge/LiteRT README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT/main/README.md (checked 2026-12-19; tier 3: official site)
7. google-ai-edge/LiteRT-LM README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT-LM/main/README.md (checked 2026-12-19; tier 3: official site)

## Cite this page

Mimirwiki. "Google LiteRT." Version 72254fe1, 2026-12-19. https://mimirwiki.com/wiki/google-litert
---

Canonical page: [https://mimirwiki.com/wiki/google-litert](https://mimirwiki.com/wiki/google-litert)
