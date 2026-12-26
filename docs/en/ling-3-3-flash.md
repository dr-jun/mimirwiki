---
title: "Ling-3.3-flash"
subtitle: "MIT-licensed 560B-parameter (25B active) native multimodal MoE language model from Ant Group's inclusionAI with a 1M-token context window"
canonical_url: https://mimirwiki.com/wiki/ling-3-3-flash
language: en
page_class: entity
revision_sha256: 9083a77bcabd55956b7f48e57da9ac7e806bbb601c1cf18398b4b64209dad785
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/ling-3-3-flash.md
  txt: https://mimirwiki.com/wiki/ling-3-3-flash.txt
  json: https://mimirwiki.com/wiki/ling-3-3-flash.json
  jsonld: https://mimirwiki.com/wiki/ling-3-3-flash.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/ling-3-3-flash
  ja: https://mimirwiki.com/ja/wiki/ling-3-3-flash
  zh: https://mimirwiki.com/zh/wiki/ling-3-3-flash
  es: https://mimirwiki.com/es/wiki/ling-3-3-flash
  de: https://mimirwiki.com/de/wiki/ling-3-3-flash
  fr: https://mimirwiki.com/fr/wiki/ling-3-3-flash
  pt: https://mimirwiki.com/pt/wiki/ling-3-3-flash
  ru: https://mimirwiki.com/ru/wiki/ling-3-3-flash
  it: https://mimirwiki.com/it/wiki/ling-3-3-flash
  hi: https://mimirwiki.com/hi/wiki/ling-3-3-flash
  ar: https://mimirwiki.com/ar/wiki/ling-3-3-flash
---

> Canonical page: [https://mimirwiki.com/wiki/ling-3-3-flash](https://mimirwiki.com/wiki/ling-3-3-flash)

# Ling-3.3-flash

> Released on December 24, 2026 under the MIT license, Ling-3.3-flash succeeds Ling-3.2-flash (December 7, 2026) at the same parameter scale with compressed sparse attention, a 72-layer MoE backbone (512 routed experts, 8 active), and optional DSpark speculative decoding. In the developer's model card, self-reported scores rose sharply over Ling-3.2-flash on Artificial Analysis Intelligence Index v5.1.1 (30 to 41), Terminal-Bench-Science 0.1 (19.1% to 39.0%), HLE Diamond (18.5 to 37.1), and AutomationBench-AA (64.4 to 78.7). Official vLLM and SGLang serving recipes cover H200, B200, B300, and GB300 GPUs.

Ling-3.3-flash is an open-weight native multimodal Mixture-of-Experts (MoE) language model released by inclusionAI (Ant Group) on December 24, 2026 under the MIT license, with 560B total parameters (described as ~564B in SGLang documentation) and 25B active per token. It accepts text, image, and video inputs across a 1,048,576-token context window in block-FP8 weights.

**Also known as:** inclusionAI/Ling-3.3-flash, Ling 3.3 Flash

## Key facts

- **Developer & License:** inclusionAI (Ant Group), MIT license [3]
- **Release Date:** December 24, 2026 (17 days after Ling-3.2-flash) [3]
- **Parameters:** 560B total (~564B per SGLang), 25B active per token [5]
- **Context & Modalities:** 1,048,576 tokens; text, image, and video input [4]
- **Model Card Benchmark Highlights:** AAII v5.1.1: 41 (+11 vs 3.2-flash); AutomationBench-AA: 78.7 (self-reported) [5]
- **SGLang 4× GB300 DSpark Gain:** 1.36× geomean streaming speedup (1K c=1: 124.9 to 201.7 tok/s) (as of 2026-12-25) [2]

## Basic facts

- **Model ID:** inclusionAI/Ling-3.3-flash [3]
- **Architecture:** BailingMoeV3VLForConditionalGeneration (bailing_moe_v3_vl) [4]
- **Backbone Specs:** 72 layers, 512 experts (8 active), 1 shared expert, hidden 4,096 [4]
- **Vision Encoder:** qwen3_moe_vit (27 layers, hidden 1,152, out 4,608) [4]
- **Weight Format:** FP8 (e4m3, 128×128 block size), ~567 GB disk [2]
- **License:** MIT [3]
- **Predecessor:** inclusionAI/Ling-3.2-flash (December 7, 2026) [6]
- **Hugging Face Activity:** 1,283 downloads, 293 likes (as of Dec 26, 2026) [3]

## Ling-3.3-flash architecture and parameter configuration

Published on Hugging Face on December 24, 2026 under the **MIT license** (`en`, `zh`, `image-text-to-text`), `inclusionAI/Ling-3.3-flash` arrives 17 days after `Ling-3.2-flash` (December 7, 2026) at the same nominal parameter scale.[3][6] Its model card states **560B total parameters** and **25B active parameters per token**, while SGLang's December 25 deployment documentation cites approximately **564B total parameters** and roughly **567 GB** of disk space for the weights.[2][5]

The official `config.json` defines `BailingMoeV3VLForConditionalGeneration` (`bailing_moe_v3_vl`) combining a `bailing_hybrid` text backbone (**72 layers**, 4 initial dense layers, **hidden size 4,096**, **512 routed experts** with **8 active per token** plus 1 shared expert, vocabulary **157,184**, and **1,048,576-token** context) with a `qwen3_moe_vit` vision encoder (**27 layers**, hidden size 1,152, output hidden size 4,608).[4] Weights use dynamic **block-FP8** (`e4m3`, `[128, 128]` blocks), leaving visual layers, embeddings, `lm_head`, and selected indexer/router projections unquantized.[4] Because the multimodal processor (`BailingMM2Processor`) ships as custom code, both vLLM and SGLang recipes pass `--trust-remote-code`.[1][2]

## Self-reported benchmark gains over Ling-3.2-flash

All accuracy and reasoning comparisons published as of December 26, 2026 come from inclusionAI's official `Ling-3.3-flash` model card (`README.md`) rather than verified third-party leaderboard pages.[5]

| Benchmark (Model Card Self-Report) | Ling-3.2-flash | Ling-3.3-flash | Change |
| --- | --- | --- | --- |
| Artificial Analysis Intelligence Index v5.1.1 | 30 | **41** | +11 pts |
| Terminal-Bench-Science 0.1 | 19.1% | **39.0%** | +19.9 pp |
| HLE Diamond | 18.5 | **37.1** | +18.6 pts |
| AutomationBench-AA | 64.4 | **78.7** | +14.3 pts |
| GDP.pdf (all requirements met) | 24.8% | **38.0%** | +13.2 pp |
| AA-Omniscience hallucination rate (lower is better) | 34.7% | **20.8%** | -40% rel. |
| AA-Omniscience accuracy | 31.8% | **34.0%** | +2.2 pp |

The README notes custom harness adjustments on some secondary evaluations listed in the model card (for example, refining rubrics or environments on subsets of `SkillsBench` and `Toolathlon`, and running `ProgramBench`, `SWE-Marathon v1.2`, and `FrontierSWE v2` with Claude Code).[5]

## vLLM and SGLang serving recipes and DSpark decoding

Both major open-source inference engines released dedicated deployment recipes right after launch.[1][2]

- **vLLM Recipes**: Targets **8× H200** GPUs with Tensor + Expert Parallelism on `vllm` nightly, supporting compressed sparse attention, block-FP8 weights, image/video inputs, prefix caching, chunked prefill, and optional DSpark speculative decoding.[1]
- **SGLang Cookbook (updated December 25, 2026)**: Supplies Docker image `lmsysorg/sglang:ling-3.3-flash` covering NVIDIA **GB300, B300, B200, and H200** GPUs, automatic `ling3` reasoning and tool-call parsers, HiCache, prefill/decode disaggregation, and optional **DSpark** speculative decoding using the separate draft checkpoint `inclusionAI/Ling-3.3-flash-dspark`.[2]

## SGLang 4× GB300 (TP4) throughput and GSM8K measurements

SGLang's December 25 documentation reports single-node measurements on **4× NVIDIA GB300** GPUs at tensor parallelism 4 (TP4), comparing standard decoding against **DSpark** (512 generated tokens, zero cached input tokens).[2]

| Input tokens | Concurrent clients | Target (output tok/s) | DSpark (output tok/s) | Speedup |
| --- | --- | --- | --- | --- |
| 1K | 1 | 124.9 | **201.7** | 1.61× |
| 1K | 8 | 729.1 | **925.5** | 1.27× |
| 1K | 16 | 1,163.4 | **1,438.0** | 1.24× |
| 1K | 32 | 1,776.0 | **2,105.6** | 1.19× |
| 8K | 1 | 122.1 | **204.4** | 1.67× |
| 8K | 4 | 365.4 | **495.7** | 1.36× |
| 32K | 1 | 103.0 | **151.6** | 1.47× |
| 32K | 4 | 236.6 | **279.5** | 1.18× |

Across those eight workloads, DSpark posted a **1.36× geometric-mean speedup**.[2] On GSM8K (greedy decoding, thinking off, 32 concurrent requests, 768-token cap), standard decoding scored **1,275/1,319 (96.66%)** and DSpark scored **1,273/1,319 (96.51%)**.[2]

## Verification status and unconfirmed items

As of December 26, 2026, **independent third-party leaderboard verification** (such as on Artificial Analysis itself) for `Ling-3.3-flash`'s reported v5.1.1, `AutomationBench-AA`, `GDP.pdf`, `AA-Omniscience`, and `HLE Diamond` scores has not been confirmed, and all model-card benchmarks remain developer self-reports.[5] No peer-reviewed paper or standalone technical report URL accompanied the release.[3][5]

Users enabling DSpark speculative decoding must check access to the separate draft repository `inclusionAI/Ling-3.3-flash-dspark`, and SGLang explicitly notes that non-default Playground overrides outside its two verified single-node GB300 recipes are unverified.[2] Note also that the `Ling-3.3-flash` README describes 560B total parameters while SGLang's cookbook rounds the parameter count to approximately 564B.[2][5]

## Frequently asked questions

### What are Ling-3.3-flash's parameter counts and license?

Its model card states 560B total parameters (SGLang docs note ~564B) with 25B active per token, released on December 24, 2026 under the permissive MIT license in block-FP8 weights (~567 GB on disk). [2][3][5]

### How much did Ling-3.3-flash improve over Ling-3.2-flash?

According to the developer's self-reported model card, Ling-3.3-flash rose from 30 to 41 on Artificial Analysis Intelligence Index v5.1.1, 19.1% to 39.0% on Terminal-Bench-Science 0.1, 18.5 to 37.1 on HLE Diamond, 64.4 to 78.7 on AutomationBench-AA, and 24.8% to 38.0% on GDP.pdf, while cutting AA-Omniscience hallucinations from 34.7% to 20.8%. Independent verification has not been confirmed. [5]

### What GPUs are supported in official vLLM and SGLang recipes?

vLLM's nightly recipe defaults to 8× H200 with Tensor + Expert Parallelism, while SGLang's December 25 cookbook covers NVIDIA GB300, B300, B200, and H200 GPUs (with verified single-node benchmarks on 4× GB300 at TP4). [1][2]

### What is DSpark in Ling-3.3-flash?

DSpark is an optional speculative decoding setup using the separate draft checkpoint inclusionAI/Ling-3.3-flash-dspark. On 4× GB300 GPUs, SGLang measured a 1.36× geometric-mean streaming speedup across eight workloads with nearly identical GSM8K accuracy (96.51% vs 96.66%). [2]

### Can Ling-3.3-flash handle images and long video inputs?

Yes. It is a native multimodal model combining a 27-layer vision encoder with a 1,048,576-token context window, supporting text, image, and video inputs (requiring --trust-remote-code for BailingMM2Processor). [2][4][5]

## Quotable sentences

- inclusionAI (Ant Group) released Ling-3.3-flash on December 24, 2026 under the MIT license for text, image, and video inputs with a 1,048,576-token context window. [3][4][5]
- The config.json defines a 72-layer bailing_hybrid MoE backbone (512 experts, 8 active per token, hidden size 4,096) with block-FP8 (e4m3, 128×128) quantization and a 27-layer qwen3_moe_vit vision encoder. [4]
- The model card self-reports gains over Ling-3.2-flash on Artificial Analysis Intelligence Index v5.1.1 (30 to 41), Terminal-Bench-Science 0.1 (19.1% to 39.0%), HLE Diamond (18.5 to 37.1), AutomationBench-AA (64.4 to 78.7), and AA-Omniscience hallucination rate (34.7% to 20.8%). [5]
- On 4× NVIDIA GB300 GPUs at TP4, SGLang reports DSpark speculative decoding achieved a 1.36× geometric-mean streaming speedup across eight workloads (rising from 124.9 to 201.7 output tokens/s at 1K input, concurrency 1). [2]
- vLLM Recipes provides a nightly serving configuration for 8× H200 GPUs using Tensor + Expert Parallelism, FP8, compressed sparse attention, and optional DSpark decoding. [1]

## Timeline

- 2026-12-07: inclusionAI publishes Ling-3.2-flash on Hugging Face. [6]
- 2026-12-24: inclusionAI releases Ling-3.3-flash on Hugging Face under the MIT license with 560B/25B MoE specs and 1M context. [3][4][5]
- 2026-12-25: SGLang updates its Ling-3.3-flash cookbook with 4× GB300 TP4 throughput and GSM8K benchmarks alongside DSpark support. [2]

## Sources

1. inclusionAI/Ling-3.3-flash | vLLM Recipes. vLLM. https://recipes.vllm.ai/inclusionAI/Ling-3.3-flash (checked 2026-12-26; tier 2: academic or news)
2. Ling-3.3-flash - SGLang Documentation. SGLang. published 2026-12-25. https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash (checked 2026-12-26; tier 2: academic or news)
3. inclusionAI/Ling-3.3-flash on Hugging Face. inclusionAI (Hugging Face). published 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash (checked 2026-12-26; tier 3: official site)
4. Ling-3.3-flash config.json. inclusionAI (Hugging Face). published 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/config.json (checked 2026-12-26; tier 3: official site)
5. Ling-3.3-flash README.md (Model Card). inclusionAI (Hugging Face). published 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/README.md (checked 2026-12-26; tier 3: official site)
6. inclusionAI/Ling-3.2-flash on Hugging Face. inclusionAI (Hugging Face). published 2026-12-07. https://huggingface.co/inclusionAI/Ling-3.2-flash (checked 2026-12-26; tier 3: official site)

## Cite this page

Mimirwiki. "Ling-3.3-flash." Version 9083a77b, 2026-12-26. https://mimirwiki.com/wiki/ling-3-3-flash
---

Canonical page: [https://mimirwiki.com/wiki/ling-3-3-flash](https://mimirwiki.com/wiki/ling-3-3-flash)
