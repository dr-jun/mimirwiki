---
title: "Qwen4-35B-A3B"
subtitle: "Alibaba Qwen Team's open-weight multimodal hybrid-attention MoE model"
canonical_url: https://mimirwiki.com/wiki/qwen4-35b-a3b
language: en
page_class: entity
revision_sha256: faf62df39192cd8426417ef9e5349ab807d32c22be44beb065603e0a7f5c8a42
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/wiki/qwen4-35b-a3b.md
  txt: https://mimirwiki.com/wiki/qwen4-35b-a3b.txt
  json: https://mimirwiki.com/wiki/qwen4-35b-a3b.json
  jsonld: https://mimirwiki.com/wiki/qwen4-35b-a3b.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
  ja: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
  zh: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
  es: https://mimirwiki.com/es/wiki/qwen4-35b-a3b
  de: https://mimirwiki.com/de/wiki/qwen4-35b-a3b
  fr: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
  pt: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
  ru: https://mimirwiki.com/ru/wiki/qwen4-35b-a3b
  it: https://mimirwiki.com/it/wiki/qwen4-35b-a3b
  hi: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b
  ar: https://mimirwiki.com/ar/wiki/qwen4-35b-a3b
---

> Canonical page: [https://mimirwiki.com/wiki/qwen4-35b-a3b](https://mimirwiki.com/wiki/qwen4-35b-a3b)

# Qwen4-35B-A3B

> Released across Hugging Face, GitHub, and QwenCloud, Qwen4-35B-A3B accepts text, image, and video inputs with a 1-million-token native context window. Its 40-layer hybrid architecture pairs 30 Gated DeltaNet layers with 10 Qwen Sparse Attention layers and 256 routed experts (8 active) plus 1 shared expert. Community projects have published 16 GB GPU GGUF builds (ISTA-DASLab) and demonstrated claimed 2-bit local iPhone 16 Pro execution via flash offloading (Atomic Chat).

Qwen4-35B-A3B is an open-weight, natively multimodal Mixture-of-Experts (MoE) language model released by Alibaba's Qwen Team on December 4, 2026, under the Apache 2.0 license.

**Also known as:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## Key facts

- **Developer:** Alibaba Qwen Team [1]
- **Release Date:** 2026-12-04 [2]
- **License:** Apache 2.0 [2]
- **Context Window:** 1,000,000 tokens (native) [2]
- **API Pricing:** $0.06 input / $0.36 output per 1M (as of 2026-12-08) [5]

## Basic facts

- **Developer:** Alibaba Qwen Team [1]
- **Initial Release:** 2026-12-04 [2]
- **Architecture:** Gated DeltaNet + Qwen Sparse Attention MoE [4]
- **Parameters (Official):** ~35B main (~3B active) + 20B n-gram + 2B MTP [2]
- **Experts:** 256 routed (8 active) + 1 shared [2]
- **Modalities:** Text, image, video input; text output [2]
- **License:** Apache 2.0 [3]
- **On-device demos:** ISTA-DASLab 16 GB GPU GGUF; Atomic Chat iPhone demo [7]

## Qwen4-35B-A3B overview and release

Alibaba's Qwen Team introduced Qwen4-35B-A3B on December 4, 2026, publishing open weights in standard and FP8 formats on Hugging Face alongside the `QwenLM/Qwen4` GitHub repository and managed API endpoints on QwenCloud.[1][2][3][6] Licensed under Apache 2.0, Qwen4-35B-A3B is a natively multimodal foundation model that processes text, images, and video inputs to produce text outputs, supporting both standard generation and extended thinking mode.[2][5]

## Qwen4-35B-A3B architecture and parameter accounting

Qwen4-35B-A3B uses a 40-layer hybrid attention layout arranged in a 3:1 ratio: 30 layers of Gated DeltaNet linear attention interleaved with 10 layers of Qwen Sparse Attention (QSA), enabling a native 1-million-token context window.[1][2][4] Each MoE block routes tokens across 256 experts with 8 active routed experts and 1 shared expert per token.[2]

Parameter totals are reported with different accounting boundaries across official channels. The Hugging Face model card and QwenCloud listing describe roughly 35 billion main parameters (about 3 billion active) plus 20 billion n-gram embedding parameters and 2 billion multi-token prediction (MTP) parameters, whereas the Hugging Face technical blog cites approximately 3.8 billion active parameters, 20.5 billion per-layer embedding (PLE) parameters, and roughly 56 billion total parameters.[2][4][5]

## Qwen4-35B-A3B deployment and API pricing

For self-hosted inference of Qwen4-35B-A3B, Alibaba provides standard weights and an official `Qwen4-35B-A3B-FP8` checkpoint on Hugging Face, with serving support documented across vLLM and SGLang.[2][3] On QwenCloud's managed API as of December 8, 2026, the model supports a maximum input length of 991,000 tokens, a standard maximum output of 128,000 tokens, and a maximum thinking output of 256,000 tokens, priced at $0.06 per million input tokens, $0.36 per million output tokens, and $0.003 per million cached input tokens.[5][6]

## Qwen4-35B-A3B community quantizations and on-device demonstrations

On December 6, 2026, ISTA-DASLab published low-bit GGUF quantizations of Qwen4-35B-A3B using its GSQ-RCO method, including `IQ2_S`, `Q2_K_XL`, `IQ3_XXS`, and `IQ3_S` variants.[7] In the `IQ3_XXS` configuration, GPU-resident weights occupy 14.03 GB while token and n-gram embeddings are offloaded to system RAM for 16 GB consumer GPUs; the live model card lists 100.2% five-task average recovery, though independent third-party reproducibility remains unconfirmed.[7]

Separately, on December 6, 2026 (18:41 UTC), the Atomic Chat team posted a video demonstration claiming to run Qwen4-35B-A3B locally on an iPhone 16 Pro.[8][9] According to Atomic Chat's post, its developers quantized the model to a 24 GB 2-bit GGUF build claiming 80% of original accuracy and ran it within an 8 GB RAM budget by offloading expert weights and a 12 GB Engram table to flash storage.[8] There is no evidence that Atomic Chat's demonstration file is the same checkpoint as ISTA-DASLab's GGUF release, and as of December 8, 2026, the claimed 80% accuracy methodology, public download availability of the demo file, token throughput, thermal and battery behavior, and broader device compatibility have not been independently verified.[7][8]

## Frequently asked questions

### Why do different sources list 35B or 56B parameters for Qwen4-35B-A3B?

Alibaba's model card and QwenCloud list about 35B main parameters (~3B active) separately from 20B n-gram embedding and 2B multi-token prediction parameters, while the Hugging Face blog sums the main parameters and 20.5B per-layer embeddings into roughly 56B total parameters (~3.8B active). [2][4][5]

### Can Qwen4-35B-A3B run on a 16 GB consumer GPU?

Yes, via low-bit GGUF quantizations such as ISTA-DASLab's IQ3_XXS build, which keeps 14.03 GB of weights on the GPU while offloading token and n-gram embeddings to system RAM. Independent quality verification across workloads remains limited. [7]

### How did Atomic Chat claim to run Qwen4-35B-A3B locally on an iPhone 16 Pro?

In a December 6, 2026 X post, Atomic Chat's developers stated they used a 24 GB 2-bit GGUF quantization and offloaded expert weights plus a 12 GB Engram table to flash storage to fit within 8 GB of RAM. The claimed 80% accuracy, speed, and file availability have not been independently verified. [8][9]

### What license and QwenCloud API pricing apply to Qwen4-35B-A3B?

Both Qwen4-35B-A3B and Qwen4-35B-A3B-FP8 use the Apache 2.0 license. QwenCloud lists API pricing at $0.06 input, $0.36 output, and $0.003 cached input per million tokens. [2][3][5][6]

## Quotable sentences

- Qwen4-35B-A3B uses 40 layers combining 30 Gated DeltaNet linear-attention layers and 10 Qwen Sparse Attention layers in a 3:1 pattern with a 1M-token native context window. [1][2][4]
- Official documentation lists ~35B main (~3B active) plus 20B n-gram embedding and 2B MTP parameters, while the Hugging Face blog counts ~3.8B active and ~56B total parameters. [2][4][5]
- QwenCloud lists Qwen4-35B-A3B API pricing at $0.06 input, $0.36 output, and $0.003 cached input per million tokens. [5][6]
- ISTA-DASLab's IQ3_XXS GGUF build places 14.03 GB of weights on GPU with embeddings in system RAM and lists 100.2% 5-task average recovery on its model card. [7]
- On December 6, 2026, Atomic Chat claimed to run a 24 GB 2-bit GGUF build of Qwen4-35B-A3B on an iPhone 16 Pro within 8 GB RAM by offloading experts and a 12 GB Engram table to flash memory; accuracy and performance remain developer claims. [8][9]

## Timeline

- 2026-12-04: Alibaba Qwen Team releases Qwen4-35B-A3B and Qwen4-35B-A3B-FP8 under Apache 2.0 on Hugging Face, GitHub, and QwenCloud. [1][2][3][6]
- 2026-12-04: Hugging Face publishes a technical overview detailing the 40-layer Gated DeltaNet and Qwen Sparse Attention architecture. [4]
- 2026-12-06: ISTA-DASLab releases GSQ-RCO GGUF quantizations fitting 14.03 GB GPU weights on 16 GB cards with embeddings in system RAM. [7]
- 2026-12-06: Atomic Chat posts a demonstration claiming local execution of a 24 GB 2-bit GGUF build of Qwen4-35B-A3B on iPhone 16 Pro via flash offloading. [8]

## Sources

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). published 2026-12-04. https://github.com/QwenLM/Qwen4 (checked 2026-12-08; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. published 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (checked 2026-12-08; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. published 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (checked 2026-12-08; tier 3: official site)
4. Welcome Qwen 4: Cutting-edge intelligence on-device. Hugging Face Blog. published 2026-12-04. https://huggingface.co/blog/qwen4 (checked 2026-12-08; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. published 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (checked 2026-12-08; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. published 2026-12-04. https://docs.qwencloud.com/changelog/models (checked 2026-12-08; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). published 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (checked 2026-12-08; tier 3: official site)
8. Atomic Chat X Post: Qwen 4 35B-A3B running locally on iPhone 16 Pro. Atomic Chat (X). published 2026-12-06. https://x.com/atomic_chat_hq/status/2129647464882098436 (checked 2026-12-08; tier 3: official site)
9. Atomic Chat: Free Local AI Chat for Mac, Windows & iPhone. Atomic Chat. published 2026-12-08. https://atomic.chat/ (checked 2026-12-08; tier 3: official site)

## Cite this page

Mimirwiki. "Qwen4-35B-A3B." Version faf62df3, 2026-12-08. https://mimirwiki.com/wiki/qwen4-35b-a3b
---

Canonical page: [https://mimirwiki.com/wiki/qwen4-35b-a3b](https://mimirwiki.com/wiki/qwen4-35b-a3b)
