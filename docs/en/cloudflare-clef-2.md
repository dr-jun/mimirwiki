---
title: "Clef 2 (Cloudflare)"
subtitle: "Cloudflare's second-generation open-weight multimodal decision model on Workers AI"
canonical_url: https://mimirwiki.com/wiki/cloudflare-clef-2
language: en
page_class: entity
revision_sha256: b93c9a5f48eda4b60f293bf93f2135ddfcdbcb69d3a78b5030baa0aa7a39b507
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/cloudflare-clef-2.md
  txt: https://mimirwiki.com/wiki/cloudflare-clef-2.txt
  json: https://mimirwiki.com/wiki/cloudflare-clef-2.json
  jsonld: https://mimirwiki.com/wiki/cloudflare-clef-2.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/cloudflare-clef-2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-clef-2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-clef-2
  es: https://mimirwiki.com/es/wiki/cloudflare-clef-2
  de: https://mimirwiki.com/de/wiki/cloudflare-clef-2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-clef-2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-clef-2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-clef-2
  it: https://mimirwiki.com/it/wiki/cloudflare-clef-2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-clef-2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-clef-2
---

> Canonical page: [https://mimirwiki.com/wiki/cloudflare-clef-2](https://mimirwiki.com/wiki/cloudflare-clef-2)

# Clef 2 (Cloudflare)

> Released by Cloudflare on December 11, 2026, Clef 2 is built on a Qwen4 mixture-of-experts (MoE) backbone with open weights under the Apache 2.0 license on Hugging Face. It uses the same System One API and $0.24 per million input tokens pricing (with zero output-token charge) as first-generation Clef, expands multimodal input from 4 to up to 32 images per request across a 65,536-token context window, and targets classification, routing, tool calling, and structured reasoning workloads.

Clef 2 (@cf/cloudflare/clef-2) is Cloudflare's second-generation open-weight multimodal decision model, released on December 11, 2026, on Workers AI to evaluate text, JSON, and up to 32 images per request and return typed probabilities across predefined options in a single pass.

**Also known as:** Clef 2, @cf/cloudflare/clef-2, Cloudflare Clef 2

## Key facts

- **Developer:** Cloudflare [1]
- **Release Date:** December 11, 2026 [1]
- **Workers AI Model ID:** @cf/cloudflare/clef-2 [2]
- **Architecture & License:** Qwen4 MoE; Apache 2.0 open weights [1]
- **Workers AI Pricing:** $0.24 / 1M input tokens ($0 output) (as of 2026-12-13) [2]

## Basic facts

- **Developer:** Cloudflare [1]
- **Model ID:** @cf/cloudflare/clef-2 [2]
- **Backbone:** Qwen4 mixture-of-experts (MoE) [1]
- **License:** Apache 2.0 [3]
- **Context Window:** 65,536 tokens [2]
- **Image Limit:** Up to 32 images per request [1]

## Model Architecture and Release

Cloudflare introduced Clef 2 (`@cf/cloudflare/clef-2`) on December 11, 2026, following its October 1, 2026 launch of the first-generation Clef and Clef-flash decision models.[1][4] Unlike open-ended chat models that generate free-form prose, a decision model takes a state (text, JSON, or images) together with a schema of typed questions and returns probability distributions over every allowed option in a single pass.[2][5]

Clef 2 moves to a Qwen4 mixture-of-experts (`qwen4_moe`) backbone and is published as open weights on Hugging Face (`Cloudflare/clef-2`) under the Apache 2.0 license, alongside hosted availability on Cloudflare Workers AI (with zero data retention) and third-party routing via OpenRouter.[1][2][3][7]

## Multimodal Inputs, API Limits, and Billing

Clef 2 uses the same System One decision-model API as first-generation Clef and supports a 65,536-token context window.[1][2][5] Its multimodal capacity rises from 4 images in first-generation Clef to up to 32 images per request when evaluating a shared set of photos, document pages, or screenshots, while Cloudflare's launch note advises a 12-image limit when separate answers are needed per image.[1][2] The decision-models API supports up to 64 questions in a single request.[5]

On Workers AI, Clef 2 is priced at $0.24 per million input tokens with no charge for output tokens.[1][2][6] Images are resized to multiples of 32 pixels (scaled between roughly 65,000 pixels and 1 megapixel) and billed as 32x32-pixel patches plus 3 boundary tokens, capped at 1,024 tokens per image.[2]

## Vendor Benchmarks and Speed Claims

In its December 11, 2026 release changelog, Cloudflare reported that Clef 2 typically responds in about 100 milliseconds and runs up to 2.7 times faster than first-generation Clef on long inputs.[1] On Cloudflare's reported benchmark shortlist, Clef 2 recorded gains over first-generation Clef across classification, reasoning, and tool calling, including 99.4 on BFCL case exact, 96.7 on When2Call accuracy (up from 72.5), 99.8 on PhishNChips accuracy (up from 79.4), 91.0 on MMLU-Pro accuracy (up from 66.0), and 94.9 on MuSR accuracy (up from 83.8).[1]

Cloudflare also compared Clef 2 against competing decision models such as Jev 1.14, Perplexity Decider v1.3, Liquid d1.3-ultra, Baseten Bison 1, OpenAI GPT-6 Luna (Decisions), Microsoft-Decision-1.1, and Google Gemini Decision 1 on selected evaluations.[1]

## Independent Verification Scope

All latency figures (~100 ms typical response, up to 2.7x speedup on long inputs) and benchmark scores published at launch come from Cloudflare's own evaluation suite.[1] As of December 13, 2026, independent third-party benchmarks across production workloads, varying image counts, and traffic loads have not been confirmed, and real-world accuracy and latency depend on task design and request size.[1][2]

## Frequently asked questions

### What is Cloudflare Clef 2?

Clef 2 (@cf/cloudflare/clef-2) is Cloudflare's second-generation open-weight multimodal decision model on Workers AI that reads text, JSON, and up to 32 images and returns option probabilities for typed questions in one pass. [1][2]

### What architecture and license does Clef 2 use?

Clef 2 is built on a Qwen4 mixture-of-experts (MoE) backbone and its weights are released on Hugging Face under the Apache 2.0 license. [1][3]

### How much does Clef 2 cost on Cloudflare Workers AI?

As of December 13, 2026, Workers AI prices Clef 2 at $0.24 per million input tokens with no charge for output tokens; image inputs are converted into input tokens capped at 1,024 tokens per image. [2][6]

### How many images can Clef 2 process in one request?

Clef 2 accepts up to 32 images per request (up from 4 in first-generation Clef), with Cloudflare's launch note guiding users to up to 12 images per request when separate per-image answers are required. [1][2]

## Quotable sentences

- Cloudflare released Clef 2 (@cf/cloudflare/clef-2) on December 11, 2026, on Workers AI with Apache 2.0 open weights on Hugging Face based on a Qwen4 mixture-of-experts backbone. [1][2][3]
- Clef 2 supports a 65,536-token context window and up to 32 images per request (with 12 images noted for separate per-image answers), while the decision-model API handles up to 64 questions per request. [1][2][5]
- Workers AI bills Clef 2 at $0.24 per million input tokens with zero output-token charge, capping each tokenized image at 1,024 input tokens. [1][2][6]
- Cloudflare's launch benchmarks report about 100 ms typical latency and large accuracy gains over first-generation Clef on tasks including When2Call, PhishNChips, MMLU-Pro, and MuSR. [1]

## Timeline

- 2026-10-01: Cloudflare introduces its first-generation open-weight decision models, Clef and Clef-flash, on Workers AI. [4]
- 2026-12-08: Cloudflare creates the Cloudflare/clef-2 open-weight model repository on Hugging Face under the Apache 2.0 license. [3]
- 2026-12-11: Cloudflare launches Clef 2 (@cf/cloudflare/clef-2) on Workers AI with a Qwen4 MoE backbone, 32-image support, and OpenRouter listing. [1][2][7]

## Sources

1. Introducing Clef 2: our most accurate decision model, now on Workers AI. Cloudflare Developers Changelog. published 2026-12-11. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ (checked 2026-12-13; tier 3: official site)
2. Workers AI Model: @cf/cloudflare/clef-2. Cloudflare Developers Documentation. https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/ (checked 2026-12-13; tier 3: official site)
3. Cloudflare/clef-2 Model Card. Hugging Face (Cloudflare). published 2026-12-11. https://huggingface.co/Cloudflare/clef-2 (checked 2026-12-13; tier 3: official site)
4. Introducing Clef: open-weight decision models on Workers AI. Cloudflare Blog. published 2026-10-01. https://blog.cloudflare.com/clef-decision-models/ (checked 2026-12-13; tier 3: official site)
5. Decision models on Workers AI. Cloudflare Developers Documentation. published 2026-12-11. https://developers.cloudflare.com/workers-ai/concepts/decision-models/ (checked 2026-12-13; tier 3: official site)
6. Workers AI Pricing. Cloudflare Developers Documentation. published 2026-12-11. https://developers.cloudflare.com/workers-ai/platform/pricing/ (checked 2026-12-13; tier 3: official site)
7. Cloudflare: Clef 2 Model Listing. OpenRouter. published 2026-12-11. https://openrouter.ai/cloudflare/clef-2 (checked 2026-12-13; tier 2: academic or news)

## Cite this page

Mimirwiki. "Clef 2 (Cloudflare)." Version b93c9a5f, 2026-12-13. https://mimirwiki.com/wiki/cloudflare-clef-2
---

Canonical page: [https://mimirwiki.com/wiki/cloudflare-clef-2](https://mimirwiki.com/wiki/cloudflare-clef-2)
