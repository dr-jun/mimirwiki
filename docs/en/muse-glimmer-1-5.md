---
title: "Muse Glimmer 1.5"
subtitle: "Meta's 30B Apache 2.0 open-weights multimodal model built for local agentic and coding workflows"
canonical_url: https://mimirwiki.com/wiki/muse-glimmer-1-5
language: en
page_class: entity
revision_sha256: c6cb316c73b937d38cb0e63ff079cc538dcb24b72ea2a3ab8ed3d218360820ab
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/muse-glimmer-1-5.md
  txt: https://mimirwiki.com/wiki/muse-glimmer-1-5.txt
  json: https://mimirwiki.com/wiki/muse-glimmer-1-5.json
  jsonld: https://mimirwiki.com/wiki/muse-glimmer-1-5.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
  ja: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
  zh: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
  es: https://mimirwiki.com/es/wiki/muse-glimmer-1-5
  de: https://mimirwiki.com/de/wiki/muse-glimmer-1-5
  fr: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
  pt: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
  ru: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
  it: https://mimirwiki.com/it/wiki/muse-glimmer-1-5
  hi: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
  ar: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
---

> Canonical page: [https://mimirwiki.com/wiki/muse-glimmer-1-5](https://mimirwiki.com/wiki/muse-glimmer-1-5)

# Muse Glimmer 1.5

> Meta released Muse Glimmer 1.5 on Hugging Face and dev.meta.ai in BF16 full precision (59.6 GB) alongside quantization-aware-trained 4-bit checkpoints (GGUF, NVFP4, INT4), ExecuTorch exports, and DFlash-2 speculative-decoding drafters, plus the open-source muse-inference engine. Accepting text, image, and video inputs with controllable reasoning effort (low to xhigh), it fits a 1-million-token context window in 32 GB of RAM with 4-bit KV-cache quantization, though real-world speeds across diverse consumer machines await broader independent testing.

Muse Glimmer 1.5 is a 30-billion-parameter dense multimodal open-weights language model released by Meta on December 18, 2026, under the Apache 2.0 license for local coding and multi-step agentic workflows on consumer hardware.

**Also known as:** Muse-Glimmer-1.5-30B, Meta Muse Glimmer 1.5

## Key facts

- **Release date:** December 18, 2026 [1]
- **Architecture & size:** 30B dense multimodal (text, image, video) [1]
- **License:** Apache 2.0 (open weights) [1]
- **Context & memory:** 1M tokens in ~21.8-22.1 GiB (weights + 4-bit KV cache) [1]
- **Local runtimes:** muse-inference, llama.cpp, ExecuTorch, vLLM, SGLang [1]

## Basic facts

- **Developer:** Meta [1]
- **Release date:** December 18, 2026 [1]
- **Parameters:** 30 billion (dense) [1]
- **Modalities:** Text, image, video input [8]
- **License:** Apache 2.0 [1]
- **Quantization formats:** BF16, GGUF Q4_K, NVFP4, INT4, ExecuTorch [8]
- **Speculative drafter:** DFlash-2 (assistant checkpoints) [8]

## Model design and release scope

Introduced on December 18, 2026, Muse Glimmer 1.5 retains the same 30-billion-parameter dense architecture as Muse Glimmer 1.0 while substantially upgrading coding, reasoning, and multi-step agentic capabilities.[1][6] It accepts native text, image, and video inputs, supports adjustable reasoning effort from `low` to `xhigh`, and keeps scaffold and harness compatibility with Muse Glimmer 1.0.[1][8]

Meta released the weights under the permissive Apache 2.0 license on Hugging Face and `dev.meta.ai`, together with `muse-inference`, an open-source local inference engine built on PyTorch, ExecuTorch, and Helion.[1] Meta states the model was evaluated under the Meta Superintelligence Scaling Framework and met release thresholds prior to publication.[1]

## Distribution formats and hardware memory

Meta published eight repositories in the Muse Glimmer 1.5 collection so developers can select a format matching their runtime and GPU.[8]

| Checkpoint | Format | Size (model + DFlash-2 drafter) | Primary use case |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | GGUF (`Q4_K` + `mmproj`) | 17.4 GB + 1.9 GB | `llama.cpp` on Apple Silicon, CPUs, AMD/Intel, pre-Blackwell GPUs [4][8] |
| `Muse-Glimmer-1.5-30B-NVFP4` | NVIDIA ModelOpt safetensors | 17.4 GB + 1.9 GB | `SGLang` / `vLLM` on NVIDIA Blackwell+ GPUs [3][8] |
| `Muse-Glimmer-1.5-30B-INT4` | Packed INT4 safetensors | 16.0 GB + 1.8 GB | Engine authors & custom converters (not standard direct load) [5][8] |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | ExecuTorch export | Varies by target | `muse-inference` local deployment [8] |
| `Muse-Glimmer-1.5-30B` | BF16 safetensors | 59.6 GB + 5.5 GB | Full-precision research and fine-tuning [2][8] |

According to Meta's quantization table, weights plus a 1-million-token 4-bit KV cache occupy about 22.1 GiB in INT4 (2.0% average accuracy degradation across 16 benchmarks) and 21.8 GiB in NVFP4 (1.3% degradation), excluding roughly 2.5 to 3.5 GiB of runtime compute and activation buffers.[1] Meta notes that 24 GiB GPUs fit 512K context, or 1M context when offloading the vision encoder to CPU, while 32 GB of RAM accommodates the full 1M context.[1]

## Reported benchmark scores

At the `xhigh` reasoning setting, Meta reported sharp gains over Muse Glimmer 1.0 (`high`) across agentic, coding, multimodal, and multilingual evaluations.[1][6]

| Benchmark | Muse Glimmer 1.5 (`xhigh`) | Muse Glimmer 1.0 (`high`) | Qwen4-35B-A3B (`xhigh`) |
| --- | --- | --- | --- |
| DeepSWE v1.1 (coding) | 74.1 | 4.4 | 63.0 |
| Terminal-Bench 4.1-AA | 34.9 | 0.5 | 21.2 |
| FrontierCode-AA 2.0 | 26.2 | 1.3 | 16.1 |
| AutomationBench-AA | 65.0 | 6.8 | 57.9 |
| Agents' Last Exam v1.1 | 39.7 | 13.2 | 28.9 |
| AA-Briefcase v1.1 (Elo) | 1,547 | 480 | 1,485 |
| OSWorld v2.1 (multimodal) | 32.1 | 1.9 | 17.2 |
| VideoMME v2 | 66.0 | 52.3 | 62.8 |

Meta's evaluation methodology note states that third-party models were evaluated with common settings not specifically tuned for each provider, so scores may not reflect provider-optimized performance.[7] On Artificial Analysis's published Intelligence Index, Meta's blog cited v5.0.2 scores (34 at 88.65M output tokens), while TestingCatalog quoted Artificial Analysis reporting a score of 31 on v5.1.[1][6]

## Throughput claims and unverified limits

Meta published prefill and decode throughput curves across NVIDIA RTX 5090 (NVFP4 and INT4), A100, AMD MI300X, and Apple M5 Max, showing RTX 5090 (NVFP4) reaching 258.6 decode tok/s at 128 input tokens and 12.9K prefill tok/s at 2K input tokens.[1] However, Meta's `GETTING_STARTED.md` cautions that upstream support across inference engines is still landing via draft pull requests, so users should not expect optimal speeds until those changes merge.[8]

Real-world speed, sustained memory usage, and tool-use reliability across diverse consumer laptops, older GPUs, and CPU-only setups remain unverified outside Meta's published benchmarks.

## Frequently asked questions

### What license does Muse Glimmer 1.5 use?

Meta released Muse Glimmer 1.5 under the Apache 2.0 open-weights license. [1][6]

### Which Hugging Face checkpoint should consumer users pick?

Meta recommends Muse-Glimmer-1.5-30B-GGUF (17.4 GB + 1.9 GB bundled drafter) for llama.cpp on Apple Silicon, CPUs, AMD/Intel, and pre-Blackwell GPUs, and NVFP4 for SGLang or vLLM on NVIDIA Blackwell+ GPUs. The INT4 checkpoint is intended for engine authors and custom converters. [3][4][5][8]

### How much memory is needed for a 1-million-token context?

With 4-bit KV-cache quantization, weights plus a 1M KV cache take ~21.8 GiB (NVFP4) to ~22.1 GiB (INT4), excluding ~2.5-3.5 GiB of runtime buffers. Meta says 32 GB of RAM fits 1M context, while 24 GiB GPUs fit 512K context or 1M with vision encoder CPU offloading. [1]

### Are independent hardware benchmarks already available?

Not yet in these release-day sources; Meta also notes that upstream engine integrations are still in progress and speeds may improve once those changes land. [8]

## Quotable sentences

- On December 18, 2026, Meta released Muse Glimmer 1.5, a 30-billion-parameter dense multimodal model (text, image, video) under the Apache 2.0 license. [1][8]
- Meta distributes five primary variants: BF16 (59.6 GB), GGUF Q4_K (17.4 GB), NVFP4 (17.4 GB), packed INT4 (16.0 GB), and ExecuTorch, paired with DFlash-2 speculative-decoding drafters. [2][3][4][5][8]
- With 4-bit KV-cache quantization, weights plus 1M context take about 21.8 GiB (NVFP4, 1.3% degradation) or 22.1 GiB (INT4, 2.0% degradation), excluding ~2.5-3.5 GiB runtime buffers. [1]
- At xhigh reasoning effort, Meta reports DeepSWE v1.1 at 74.1, Terminal-Bench 4.1-AA at 34.9, and AutomationBench-AA at 65.0. [1]
- Meta's evaluation methodology notes third-party baselines used common settings not specifically tuned for each provider. [7]
- Meta cautions in GETTING_STARTED.md that upstream engine support is still landing and optimal speeds should not be expected yet. [8]

## Timeline

- 2026-12-04: Meta sourced Artificial Analysis Intelligence Index v5.0.2 scores used in its release comparison chart. [7]
- 2026-12-18: Meta released Muse Glimmer 1.5 weights (BF16, GGUF, NVFP4, INT4, ExecuTorch), DFlash-2 drafters, and muse-inference under Apache 2.0. [1][2][8]

## Sources

1. Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models. Meta AI Research. published 2026-12-18. https://research.meta.ai/blog/muse-glimmer-1-5 (checked 2026-12-19; tier 3: official site)
2. meta-models/Muse-Glimmer-1.5-30B. Hugging Face (Meta). published 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (checked 2026-12-19; tier 3: official site)
3. meta-models/Muse-Glimmer-1.5-30B-NVFP4. Hugging Face (Meta). published 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 (checked 2026-12-19; tier 3: official site)
4. meta-models/Muse-Glimmer-1.5-30B-GGUF. Hugging Face (Meta). published 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF (checked 2026-12-19; tier 3: official site)
5. meta-models/Muse-Glimmer-1.5-30B-INT4. Hugging Face (Meta). published 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 (checked 2026-12-19; tier 3: official site)
6. Meta releases Muse Glimmer 1.5 for local coding and ai agents. TestingCatalog. published 2026-12-18. https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ (checked 2026-12-19; tier 2: academic or news)
7. Muse Glimmer 1.5 Evaluation Methodology. Meta AI Research. https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (checked 2026-12-19; tier 3: official site)
8. Running Muse Glimmer 1.5: Getting Started. Hugging Face (Meta). published 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md (checked 2026-12-19; tier 3: official site)

## Cite this page

Mimirwiki. "Muse Glimmer 1.5." Version c6cb316c, 2026-12-19. https://mimirwiki.com/wiki/muse-glimmer-1-5
---

Canonical page: [https://mimirwiki.com/wiki/muse-glimmer-1-5](https://mimirwiki.com/wiki/muse-glimmer-1-5)
