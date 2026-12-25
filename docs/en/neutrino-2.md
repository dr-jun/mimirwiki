---
title: "Neutrino-2"
subtitle: "Compressed derivative of Inkling-2-Mini released by Fermion Research in December 2026"
canonical_url: https://mimirwiki.com/wiki/neutrino-2
language: en
page_class: entity
revision_sha256: dfa5a289219e2fa280b00ffaa9db806fe16f573c232eda3e992b552e1f8a6e4f
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/neutrino-2.md
  txt: https://mimirwiki.com/wiki/neutrino-2.txt
  json: https://mimirwiki.com/wiki/neutrino-2.json
  jsonld: https://mimirwiki.com/wiki/neutrino-2.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/neutrino-2
  ja: https://mimirwiki.com/ja/wiki/neutrino-2
  zh: https://mimirwiki.com/zh/wiki/neutrino-2
  es: https://mimirwiki.com/es/wiki/neutrino-2
  de: https://mimirwiki.com/de/wiki/neutrino-2
  fr: https://mimirwiki.com/fr/wiki/neutrino-2
  pt: https://mimirwiki.com/pt/wiki/neutrino-2
  ru: https://mimirwiki.com/ru/wiki/neutrino-2
  it: https://mimirwiki.com/it/wiki/neutrino-2
  hi: https://mimirwiki.com/hi/wiki/neutrino-2
  ar: https://mimirwiki.com/ar/wiki/neutrino-2
---

> Canonical page: [https://mimirwiki.com/wiki/neutrino-2](https://mimirwiki.com/wiki/neutrino-2)

# Neutrino-2

> Neutrino-2 is not trained from scratch; it is a compressed version of Thinking Machines Lab's 26.4B-parameter looped reasoning model Inkling-2-Mini, released by Fermion Research on 2026-12-23. Its weights measure 4.80 GB (NVIDIA) or 4.84 GB (Apple Silicon), and commercial use without a separate license is limited to registered organizations under $1 million in both revenue and total funding.

Neutrino-2 is a compressed, quantized derivative of Thinking Machines Lab's Inkling-2-Mini (a 26.4-billion-parameter looped reasoning model), rather than a model trained from scratch. Released by Fermion Research on 2026-12-23, its weight files measure 4.80 GB for NVIDIA GPUs and 4.84 GB for Apple Silicon, designed to fit local laptop memory while running a 131K-token context in 6.3 GB of RAM with Fermion-KV. All speed, memory, and benchmark figures published for Neutrino-2 are developer self-measurements; independent verification has not been confirmed. Unlike its Apache-2.0 base model, Neutrino-2 is governed by the Fermion Community License 1.1, which restricts free commercial use to registered organizations below $1 million in both recent annual revenue and cumulative funding.

**Also known as:** FermionResearch/Neutrino-2

## Key facts

- **Origin / Base model:** Compressed derivative of Inkling-2-Mini (26.4B, Apache-2.0) [1]
- **Release date:** 2026-12-23 (Fermion Research) [4]
- **Weight file size:** 4.80 GB (NVIDIA) / 4.84 GB (Apple Silicon) [1]
- **131K context runtime RAM:** 6.3 GB (with Fermion-KV, developer-reported) [1]
- **License:** Fermion Community License 1.1 (free commercial <$1M rev & <$1M funding, registered) [2]

## Basic facts

- **Model name:** Neutrino-2 [1]
- **Publisher:** Fermion Research [1]
- **Base model:** thinkingmachines/Inkling-2-Mini (2026-11-20, Apache-2.0) [7]
- **Architecture:** 26.4B-parameter looped reasoning model (compressed derivative) [4]
- **Release date:** 2026-12-23 [4]
- **Weight file sizes:** 4.80 GB (NVIDIA, 4,795,427,584 B) / 4.84 GB (Apple, 4,841,920,896 B) [1]
- **Runtime RAM (131K context):** 6.3 GB on 16 GB MacBook Air (with Fermion-KV; self-measured) [1]
- **Speed (with / without 131 MB draft head):** 102.1 tok/s / 44.4 tok/s (M5 MacBook Air; self-measured) [1]
- **9-benchmark average:** 86.97% vs. 88.01% base (self-measured) [1]
- **License:** Fermion Community License 1.1 (not Apache-2.0) [2]
- **Governing law:** State of Delaware, USA [2]

## Origin, base model, and file footprint

Neutrino-2 was not trained from scratch. It is a quantized, compressed derivative of Thinking Machines Lab's **Inkling-2-Mini**, a 26.4-billion-parameter looped reasoning model announced on 2026-11-20 under the Apache-2.0 license [6][7]. Fermion Research released Neutrino-2 on 2026-12-23 alongside its `fermion-research` runtime and `Fermion-KV` KV-cache compression tooling [1][4][5].

Weight file sizes differ by hardware target and are distinct from runtime memory consumption [1]:

- **NVIDIA GPU weight file**: 4,795,427,584 bytes (**4.80 GB**) [1].
- **Apple Silicon weight file**: 4,841,920,896 bytes (**4.84 GB**) [1].
- **Compression ratios (developer-reported)**: 10.87× smaller than 52.14 GB 16-bit weights and 4.07× smaller than the official 19.53 GB release of Inkling-2-Mini [1].
- **Runtime RAM at 131K context**: **6.3 GB** on a 16 GB Apple M5 MacBook Air when using `Fermion-KV` (do not conflate this runtime memory footprint with the 4.80 GB or 4.84 GB weight files) [1].
- **Optional speculative decoding draft head**: Distributed separately as a **131 MB** add-on repository (`FermionResearch/Neutrino-2-Draft`) [1].

## Developer-reported speed measurements

All decoding speeds reported for Neutrino-2 are self-measurements published by Fermion Research, and no independent third-party reproduction has been confirmed [1][3]. Speeds depend heavily on whether the optional 131 MB speculative decoding draft head is attached [1]:

| Hardware / configuration | Developer-reported speed | Notes |
| --- | --- | --- |
| Fanless 16 GB Apple M5 MacBook Air **with** 131 MB draft head | 102.1 tok/s sustained | Peak single steps up to 150 tok/s; 98.9 tok/s at 32K with Fermion-KV [1][3] |
| Fanless 16 GB Apple M5 MacBook Air **without** draft head | 44.4 tok/s | Base model standalone speed [1][3] |
| Single NVIDIA H100 (batch size 288) | 2,073 tok/s | Server-side developer measurement [1][3] |

## Developer-reported benchmark accuracy

Fermion Research compared Neutrino-2 (4.80 GB) against the official 19.53 GB Inkling-2-Mini release across nine benchmarks (total 11,689 prompts, prompt-strict IFEval, code execution sandbox) [1]. Across all nine benchmarks, Fermion Research reports an average of **86.97%** versus **88.01%** for Inkling-2-Mini (98.8% retained), while noting the sharpest drop occurred on graduate-level science reasoning benchmark **GPQA-Diamond** (**78.79%** vs. **85.61%**) [1][3]. Independent verification of these scores has not been confirmed.

| Benchmark (items) | Neutrino-2 (4.80 GB) | Inkling-2-Mini (19.53 GB) | Retained (%) |
| --- | --- | --- | --- |
| MATH-500 (500) | 98.40% | 98.40% | 100.0% [1] |
| GSM8K (1,319) | 96.36% | 96.44% | 99.9% [1] |
| HumanEval+ (164) | 93.29% | 92.68% | 100.7% [1] |
| MGSM (11 languages, 2,750) | 89.78% | 89.38% | 100.4% [1] |
| IFEval (prompt-strict, 541) | 89.65% | 92.98% | 96.4% [1] |
| MMLU-Pro (2,000) | 82.20% | 84.05% | 97.8% [1] |
| **GPQA-Diamond (396)** | **78.79%** | **85.61%** | **92.0%** [1] |
| BFCL (single-turn, 3,641) | 78.06% | 76.13% | 102.5% [1] |
| MBPP+ (378) | 76.19% | 76.46% | 99.6% [1] |
| **Average** | **86.97%** | **88.01%** | **98.8%** [1] |

## Fermion Community License 1.1 terms

Although upstream base model Inkling-2-Mini carries an Apache-2.0 license [6], Neutrino-2 itself is distributed under the **Fermion Community License 1.1** rather than an unrestricted license [2]. Key conditions in the repository's `LICENSE.md` include [2]:

- **Free commercial use threshold**: Permitted only for organizations with **both** less than **US$1,000,000** in total gross revenue in the most recent fiscal year **and** less than **US$1,000,000** in cumulative funding raised (counting equity, convertible notes, SAFEs, and similar instruments) [2].
- **Registration requirement**: Eligible organizations must register prior to commercial use at `fermionresearch.com/phonon/register` [2].
- **Evaluation period**: Any organization may evaluate Neutrino-2 for up to **30 days** [2]. Organizations exceeding the revenue or funding threshold require a separate commercial license [2].
- **Governing law**: State of Delaware, USA (excluding conflict-of-law rules) [2].

## Industry background and unconfirmed items

Neutrino-2 arrived amid broader research into running capable reasoning models on consumer laptops. In a `2026-12-22` data insight, **Epoch AI** reported that since January 2024, the strongest open-weight models small enough to fit on a 48 GB MacBook have lagged frontier models by roughly 11 months [8]. That Epoch AI analysis serves strictly as **industry background** and does not evaluate or verify Neutrino-2 [8].

Several items remain unconfirmed: Fermion Research's physical headquarters address (only the Delaware governing-law clause is stated in the license) [2]; independent third-party benchmark and speed reproductions for Neutrino-2; and Korean-language evaluation results (Korean is absent from the published MGSM note and model metadata) [1].

## Frequently asked questions

### Was Neutrino-2 trained from scratch?

No. It is a compressed, quantized derivative of Thinking Machines Lab's Inkling-2-Mini (a 26.4B-parameter looped reasoning model originally released on 2026-11-20 under Apache-2.0). [1][7]

### Why are both 102.1 tok/s and 44.4 tok/s listed for speed?

Both are developer self-measurements on a fanless 16 GB Apple M5 MacBook Air. 102.1 tok/s sustained (up to 150 peak) includes the separate 131 MB speculative decoding draft head; 44.4 tok/s is the speed without the draft head. [1][3]

### Is 6.3 GB the model's download size?

No. The weight files are 4.80 GB (NVIDIA) and 4.84 GB (Apple Silicon). 6.3 GB is the developer-reported runtime RAM required to run a 131K-token context using Fermion-KV on a 16 GB MacBook Air. [1]

### How does Neutrino-2 compare to Inkling-2-Mini on benchmarks?

In Fermion Research's self-reported 9-benchmark comparison, Neutrino-2 averaged 86.97% versus 88.01% for Inkling-2-Mini. Its largest drop was on GPQA-Diamond (78.79% vs. 85.61%, 92.0% retained). No independent verification has been confirmed. [1][3]

### Who can use Neutrino-2 commercially for free?

Under the Fermion Community License 1.1, only organizations with both under $1,000,000 in most recent annual gross revenue and under $1,000,000 in cumulative funding raised may use it commercially for free, and they must register first. All organizations may evaluate it for up to 30 days. [2]

## Quotable sentences

- Neutrino-2, released on 2026-12-23 by Fermion Research, is a compressed derivative of Thinking Machines Lab's 26.4B-parameter Inkling-2-Mini rather than a model trained from scratch. [1][4][7]
- Neutrino-2 weight files are 4.80 GB (NVIDIA) and 4.84 GB (Apple Silicon), while 131K-context execution with Fermion-KV uses a reported 6.3 GB of RAM. [1]
- On a fanless 16 GB M5 MacBook Air, Fermion Research reports 102.1 tok/s sustained with the 131 MB speculative decoding draft head and 44.4 tok/s without it. [1][3]
- In developer self-measurements across nine benchmarks, Neutrino-2 averages 86.97% versus 88.01% for Inkling-2-Mini, with GPQA-Diamond dropping from 85.61% to 78.79%. [1][3]
- Under Fermion Community License 1.1, free commercial use requires both under US$1,000,000 recent annual gross revenue and under US$1,000,000 cumulative funding raised plus registration; all organizations receive a 30-day evaluation window. [2]
- Epoch AI's 2026-12-22 analysis finding an ~11-month lag for laptop-sized open models behind frontier models provides industry background and does not test Neutrino-2. [8]

## Timeline

- 2026-11-20: Thinking Machines Lab introduces Inkling-2-Mini, the 26.4B looped reasoning base model under Apache-2.0. [6][7]
- 2026-12-22: Epoch AI publishes background research estimating laptop-sized open-weight models trail frontier models by roughly 11 months. [8]
- 2026-12-23: Fermion Research releases Neutrino-2 (4.80 GB NVIDIA / 4.84 GB Apple Silicon) under the Fermion Community License 1.1. [1][2][4]

## Sources

1. FermionResearch/Neutrino-2 (Model Card). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2 (checked 2026-12-25; tier 3: official site)
2. LICENSE.md (Fermion Community License 1.1). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2/blob/main/LICENSE.md (checked 2026-12-25; tier 3: official site)
3. Neutrino-2: Frontier 26B Reasoning in 4.8 GB. Fermion Research. https://www.fermionresearch.com/research/neutrino-2/ (checked 2026-12-25; tier 3: official site)
4. Neutrino-2: 26.4B looped reasoning model in 4.80 GB. Fermion Research. published 2026-12-23. https://www.fermionresearch.com/models/neutrino-2/ (checked 2026-12-25; tier 3: official site)
5. Changelog | Fermion Research. Fermion Research. https://www.fermionresearch.com/changelog/ (checked 2026-12-25; tier 3: official site)
6. thinkingmachines/Inkling-2-Mini (Base Model Card). Thinking Machines Lab (Hugging Face). https://huggingface.co/thinkingmachines/Inkling-2-Mini (checked 2026-12-25; tier 3: official site)
7. Introducing Inkling 2 Mini. Thinking Machines Lab. published 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (checked 2026-12-25; tier 3: official site)
8. Laptop-sized open models match frontier 11 months later. Epoch AI. published 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (checked 2026-12-25; tier 2: academic or news)

## Cite this page

Mimirwiki. "Neutrino-2." Version dfa5a289, 2026-12-25. https://mimirwiki.com/wiki/neutrino-2
---

Canonical page: [https://mimirwiki.com/wiki/neutrino-2](https://mimirwiki.com/wiki/neutrino-2)
