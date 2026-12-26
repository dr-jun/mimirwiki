---
title: "Tencent Hy4.1 Flash"
subtitle: "Open-weight 220B MoE multimodal model with 63.5B Engram memory and 1M context by Tencent Hunyuan"
canonical_url: https://mimirwiki.com/wiki/hy4-1-flash
language: en
page_class: entity
revision_sha256: a05cd6ce1e046175497d97597f18e17aad9383df214df1e2026f651d1a4146f1
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/wiki/hy4-1-flash.md
  txt: https://mimirwiki.com/wiki/hy4-1-flash.txt
  json: https://mimirwiki.com/wiki/hy4-1-flash.json
  jsonld: https://mimirwiki.com/wiki/hy4-1-flash.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/hy4-1-flash
  ja: https://mimirwiki.com/ja/wiki/hy4-1-flash
  zh: https://mimirwiki.com/zh/wiki/hy4-1-flash
  es: https://mimirwiki.com/es/wiki/hy4-1-flash
  de: https://mimirwiki.com/de/wiki/hy4-1-flash
  fr: https://mimirwiki.com/fr/wiki/hy4-1-flash
  pt: https://mimirwiki.com/pt/wiki/hy4-1-flash
  ru: https://mimirwiki.com/ru/wiki/hy4-1-flash
  it: https://mimirwiki.com/it/wiki/hy4-1-flash
  hi: https://mimirwiki.com/hi/wiki/hy4-1-flash
  ar: https://mimirwiki.com/ar/wiki/hy4-1-flash
---

> Canonical page: [https://mimirwiki.com/wiki/hy4-1-flash](https://mimirwiki.com/wiki/hy4-1-flash)

# Tencent Hy4.1 Flash

> Tencent Hy4.1 Flash (Hy4.1-flash) is an open-weight multimodal MoE model released by Tencent Hunyuan on December 24, 2026, targeting office editing, frontend development, and computer-use tasks. It totals ~220B parameters (155.5B language backbone, 63.5B Engram table, 0.43B ViT, 0.85B DFly2.1 drafter) with ~12B active per token and a 1,048,576-token context window (65,536 max output on OpenRouter). Standard API list pricing on OpenRouter is $0.07 input, $0.281 output, and $0.003 cached read per 1M tokens. Tencent self-reports a 74.9% OSWorld 2.1 success rate (+6.8 points over Hy4 flash), which has not been independently verified. It uses Tencent Hy License 1.0 (not Apache-2.0): MaaS businesses exceeding US$50M annual revenue or 100M MAU need a separate commercial license, except solely internal use.

Tencent Hy4.1 Flash (tencent/Hy4.1-flash) is an open-weight multimodal Mixture-of-Experts (MoE) AI model released by Tencent Hunyuan on December 24, 2026. Accepting text and image inputs to produce text, it totals roughly 220 billion parameters (including 63.5B Engram n-gram memory parameters) with about 12B active parameters per token and a 1M-token context window, licensed under the custom Tencent Hy License, Version 1.0.

**Also known as:** Hy4.1 Flash, Hy4.1-flash, tencent/Hy4.1-flash, 텐센트 Hy4.1 플래시

## Key facts

- **Developer / Release:** Tencent Hunyuan; December 24, 2026 [7]
- **Architecture:** 220B MoE (155.5B backbone + 63.5B Engram + 0.43B ViT + 0.85B DFly2.1); ~12B active [5]
- **Context / Max Output:** 1M tokens (1,048,576); 65,536 max completion (OpenRouter) [3]
- **API List Price (OpenRouter):** $0.07 input / $0.281 output / $0.003 cached read per 1M tokens (as of 2026-12-26) [3]
- **License:** Tencent Hy License 1.0 (MaaS >$50M rev or >100M MAU requires separate license) [6]

## Basic facts

- **Model Name:** Tencent Hy4.1 Flash (tencent/Hy4.1-flash) [7]
- **Developer:** Tencent Hunyuan [4]
- **Release Date:** December 24, 2026 [3]
- **Modalities:** Text & image input -> text output [5]
- **Parameter Breakdown:** 155.5B MoE + 63.5B Engram + 0.43B ViT + 0.85B DFly2.1 (~220B total) [5]
- **Active Parameters:** 11.3B text + 0.43B vision (~12B/token; 16 of 512 routed + 1 shared) [5]
- **Context Window:** 1,048,576 tokens (vLLM recipe tests 131,072 tokens) [1]
- **API List Pricing:** $0.07 in / $0.281 out / $0.003 cached read per 1M tokens [3]
- **Official Quantization:** BF16 & INT4 (tencent/Hy4.1-flash-INT4); AngelSlim GGUF builds [8]
- **License:** Tencent Hy License, Version 1.0 (custom; not Apache-2.0) [6]

## Release, modalities, and deployment ecosystem

Tencent Hunyuan released **Tencent Hy4.1 Flash** (`tencent/Hy4.1-flash`) on **December 24, 2026**, updating the prior Hy4 flash model for everyday office editing, frontend development, and computer-use tasks (web navigation, form filling, and file organization).[3][5][7][10] It natively accepts text and image inputs, outputs text, and supports toggling reasoning on or off alongside tool calling and structured outputs.[3][5]

Alongside BF16 and official INT4 weights (`tencent/Hy4.1-flash-INT4`) on Hugging Face, Tencent and community builders published GGUF builds (`AngelSlim/Hy4.1-flash-GGUF`), a **vLLM** serving recipe, and an **SGLang** cookbook.[1][2][8][9]

## Architecture, Engram memory, and local serving requirements

According to the official GitHub `README.md` and `config.json`, Hy4.1 Flash retains a **42-layer language backbone** (1 dense feed-forward layer + 41 MoE layers, hidden size 3,072, vocabulary size 120,832) connected via identity Hyper-Connections (`iHC`).[5][10] Compared with Hy4, Tencent lists three key design elements: **hybrid attention** (IndexPool compressed sparse attention interleaved 1:3 with sliding-window attention), **LatentMoE** (**16 active of 512 routed experts** plus 1 shared expert), and **Engram n-gram embeddings** retrieved via multi-head hash lookups.[5]

| Component | Reported Parameters | Role / Note |
| --- | --- | --- |
| **Language backbone (MoE)** | 155.5B | 42 layers (1 dense + 41 MoE); **11.3B active** per token [5] |
| **Engram n-gram memory** | 63.5B | Rounded as 64B in README intro; **~127 GB tables** kept in host RAM by default in vLLM [1][5] |
| **Vision encoder (ViT)** | 0.43B | Adapted from `SigLIP2-So400m-Patch16-Res512` (active for vision inputs) [5] |
| **DFly2.1 drafter** | 0.85B | Built-in 5-layer speculative-decoding drafter reusing KV cache & sparse indices [5] |

Although the checkpoint supports a **1,048,576-token** context window (`config.json` and OpenRouter), the **vLLM recipe** notes that `131,072` tokens is the longest context tested in its serving example, that **a dedicated `vllm/vllm-openai:hy41-flash` Docker image** is required (no released vLLM wheel supports the model yet), and that the **127 GB Engram tables** reside in **host RAM by default** in addition to GPU memory.[1][10] For local quantization, `AngelSlim/Hy4.1-flash-GGUF` lists `Q4_K_M` (`156.79 GiB`, 6.05 bpw total / 5.27 bpw excl. Engram), `SPARK-4Bit` (`151.3 GiB`), `SPARK-4Bit-Fast` (`148.6 GiB`), `Q3_K` (`144.70 GiB`), and `IQ2-AH` (`125.73 GiB`).[9]

## API pricing and company-reported benchmarks

On **OpenRouter** (checked December 26, 2026), standard list API pricing for `tencent/hy4.1-flash` matches Hy4 flash: **$0.07 per 1M input tokens**, **$0.281 per 1M output tokens**, and **$0.003 per 1M cached input read tokens** (with temporary promotional discounts listed by providers, such as Tencent Cloud at `$0.035 / $0.1405 / $0.0015` and DeepInfra at `$0.056 / $0.2248 / $0.0024`).[3][11] OpenRouter lists a `1,048,576`-token context window and up to **`65,536` completion tokens**.[3]

In its GitHub `README.md`, **Tencent self-reports** integrating the `WorkBuddy` harness into reinforcement learning and achieving a **`74.9%` task success rate on `OSWorld 2.1`**, described as **+6.8 percentage points** above Hy4 flash.[5][11] Independent third-party benchmark reproductions (such as Vals AI or Artificial Analysis evaluations) have not been confirmed yet.[11]

## Tencent Hy License, Version 1.0 (not Apache-2.0)

Hy4.1 Flash is **not** released under Apache-2.0 or MIT. Its `LICENSE` file states explicitly that **`Tencent Hy License, Version 1.0`** "is not the Apache License, Version 2.0, and is not endorsed by or affiliated with the Apache Software Foundation."[6]

Under **Section 10 (Additional Commercial Terms)**, operators of a **Model-as-a-Service (MaaS)** business (giving third parties remote access to inference or fine-tuning, e.g., via API) must obtain a **separate written license** from Tencent (`hy_partners@tencent.com`) before using or continuing to use the model or derivative works if **either** threshold is met:[6]

- **Revenue threshold (Sec. 10.2(a)):** Aggregate worldwide gross revenue exceeds **US$50 million** (or equivalent) in any consecutive 12-month period, regardless of whether derived from the model.[6]
- **User threshold (Sec. 10.2(b)):** Any product or service provided by the operator has more than **100 million monthly active users (MAU)** in any calendar month.[6]

**Section 10.3 (Internal Use)** exempts solely internal use where neither the model, derivative works, nor their outputs are made available to third parties.[6]

## Unconfirmed items

As of December 26, 2026, the following items remain unconfirmed in the cited sources:

- **Independent benchmarks:** `OSWorld 2.1` (`74.9%`), frontend development claims, and DFly2.1 speedups come solely from Tencent's own release materials; no independent leaderboard score is confirmed yet.[5][11]
- **Exact 1M-context serving hardware:** While the model advertises 1M context, vLLM's published recipe tests up to `131,072` tokens; memory and latency profiles at full 1M context are unconfirmed.[1]
- **Promotional pricing duration:** Duration of the temporary OpenRouter provider discounts (50% off Tencent Cloud, 20% off DeepInfra) is not stated in the cited summary.[3]

## Frequently asked questions

### Is Tencent Hy4.1 Flash released under Apache-2.0 or MIT?

No. It uses the custom Tencent Hy License, Version 1.0, which explicitly states it is not Apache-2.0. Section 10 requires a separate written license for MaaS providers exceeding US$50 million in 12-month worldwide gross revenue or 100 million monthly active users, except for solely internal use (Section 10.3). [6]

### How much does Tencent Hy4.1 Flash cost via API?

Standard API list pricing on OpenRouter is $0.07 per million input tokens, $0.281 per million output tokens, and $0.003 per million cached read tokens, unchanged from Hy4 flash. Some providers listed temporary promotional discounts on OpenRouter as of December 26, 2026. [3][11]

### What is the parameter count and context length of Hy4.1 Flash?

It has roughly 220B total parameters (155.5B MoE backbone, 63.5B Engram memory, 0.43B ViT, and 0.85B DFly2.1 drafter) with about 12B active per token (11.3B text + 0.43B vision). It supports a 1M-token (1,048,576) context window, though vLLM's published serving recipe tests 131,072 tokens. [1][5][10]

### What hardware memory is needed to run Hy4.1 Flash locally?

In vLLM's default setup, the 127 GB Engram tables stay in host RAM separately from GPU memory, and a dedicated Docker image (vllm/vllm-openai:hy41-flash) is required. Community GGUF builds range from 125.73 GiB (IQ2-AH) to 156.79 GiB (Q4_K_M). [1][9]

### Is the 74.9% OSWorld 2.1 score independently verified?

No. The 74.9% task success rate on OSWorld 2.1 (+6.8 points over Hy4 flash) is a company-reported figure from Tencent's GitHub README; independent third-party benchmark evaluations are not yet confirmed. [5][11]

## Quotable sentences

- Tencent Hunyuan released Hy4.1 Flash (tencent/Hy4.1-flash) on December 24, 2026 as an open-weight multimodal MoE model (~220B total: 155.5B backbone, 63.5B Engram, 0.43B ViT, 0.85B DFly2.1; ~12B active per token) with 1,048,576-token context. [5][7][10]
- OpenRouter lists standard API pricing of $0.07 input, $0.281 output, and $0.003 cached read per 1M tokens (max 65,536 completion tokens), matching Hy4 flash rates. [3][11]
- Tencent self-reports a 74.9% OSWorld 2.1 task success rate (+6.8 percentage points over Hy4 flash); independent benchmark reproduction is not yet confirmed. [5][11]
- The vLLM recipe notes Hy4.1 Flash requires the dedicated vllm/vllm-openai:hy41-flash Docker image, tests up to 131,072 context tokens, and keeps 127 GB Engram tables in host RAM by default. [1]
- Tencent Hy License, Version 1.0 (not Apache-2.0) requires a separate commercial license for MaaS businesses exceeding US$50 million in 12-month global gross revenue or 100 million MAU, with an exemption for solely internal use. [6]

## Timeline

- 2026-12-24: Tencent Hunyuan released open-weight Hy4.1 Flash (BF16 and INT4) on Hugging Face and GitHub under Tencent Hy License 1.0. [3][6][7][8]
- 2026-12-26: OpenRouter listed standard API rates ($0.07/$0.281/$0.003) and serving recipes (vLLM, SGLang, AngelSlim GGUF) were published. [1][2][3][9]

## Sources

1. tencent/Hy4.1-flash vLLM Recipe. vLLM Recipes. https://recipes.vllm.ai/tencent/Hy4.1-flash (checked 2026-12-26; tier 2: academic or news)
2. Hy4.1-flash Cookbook. SGLang Documentation. https://docs.sglang.io/cookbook/autoregressive/Tencent/Hy4.1-flash (checked 2026-12-26; tier 2: academic or news)
3. Tencent: Hy4.1 flash - API Pricing & Providers. OpenRouter. published 2026-12-24. https://openrouter.ai/tencent/hy4.1-flash (checked 2026-12-26; tier 2: academic or news)
4. Tencent-Hunyuan/Hy4.1-flash (GitHub Repository). GitHub (Tencent Hunyuan). https://github.com/Tencent-Hunyuan/Hy4.1-flash (checked 2026-12-26; tier 3: official site)
5. Tencent-Hunyuan/Hy4.1-flash README.md. GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/README.md (checked 2026-12-26; tier 3: official site)
6. Tencent-Hunyuan/Hy4.1-flash LICENSE (Tencent Hy License, Version 1.0). GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/LICENSE (checked 2026-12-26; tier 3: official site)
7. tencent/Hy4.1-flash (Model Card). Hugging Face (Tencent). published 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash (checked 2026-12-26; tier 3: official site)
8. tencent/Hy4.1-flash-INT4 (Model Card). Hugging Face (Tencent). published 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash-INT4 (checked 2026-12-26; tier 3: official site)
9. AngelSlim/Hy4.1-flash-GGUF (Quantized GGUF Builds). Hugging Face (AngelSlim). https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF (checked 2026-12-26; tier 3: official site)
10. tencent/Hy4.1-flash config.json. Hugging Face (Tencent). https://huggingface.co/tencent/Hy4.1-flash/raw/main/config.json (checked 2026-12-26; tier 3: official site)
11. Tencent gives developers a new office AI model at the same usage prices. Superpower Daily. published 2026-12-24. https://superpowerdaily.com/posts/tencent-gives-developers-a-new-office-ai-model-at-the-same-usage-prices (checked 2026-12-26; tier 2: academic or news)

## Cite this page

Mimirwiki. "Tencent Hy4.1 Flash." Version a05cd6ce, 2026-12-26. https://mimirwiki.com/wiki/hy4-1-flash
---

Canonical page: [https://mimirwiki.com/wiki/hy4-1-flash](https://mimirwiki.com/wiki/hy4-1-flash)
