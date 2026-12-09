---
title: "MiniMax M4"
subtitle: "Natively multimodal Mixture-of-Experts foundation model released by MiniMax in December 2026"
canonical_url: https://mimirwiki.com/wiki/minimax-m4
language: en
page_class: entity
revision_sha256: 1b3748716c25ace1490b168ce29d9e32e55a1ec090cfe812d55ce0b5ccdee34e
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/minimax-m4.md
  txt: https://mimirwiki.com/wiki/minimax-m4.txt
  json: https://mimirwiki.com/wiki/minimax-m4.json
  jsonld: https://mimirwiki.com/wiki/minimax-m4.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/minimax-m4
  ja: https://mimirwiki.com/ja/wiki/minimax-m4
  zh: https://mimirwiki.com/zh/wiki/minimax-m4
  es: https://mimirwiki.com/es/wiki/minimax-m4
  de: https://mimirwiki.com/de/wiki/minimax-m4
  fr: https://mimirwiki.com/fr/wiki/minimax-m4
  pt: https://mimirwiki.com/pt/wiki/minimax-m4
  ru: https://mimirwiki.com/ru/wiki/minimax-m4
  it: https://mimirwiki.com/it/wiki/minimax-m4
  hi: https://mimirwiki.com/hi/wiki/minimax-m4
  ar: https://mimirwiki.com/ar/wiki/minimax-m4
---

> Canonical page: [https://mimirwiki.com/wiki/minimax-m4](https://mimirwiki.com/wiki/minimax-m4)

# MiniMax M4

> MiniMax M4 is a natively multimodal Mixture-of-Experts (MoE) flagship model unveiled by MiniMax on December 3, 2026. It uses 2.74 trillion total parameters with 66 billion active parameters per token and a 1-million-token context window, engineered to run across heterogeneous chip ecosystems under compute constraints. As of December 6, 2026, it is accessible via the MiniMax API ($0.80 input / $3.10 output per million tokens), M Plan, and MiniMax Code, with open weights announced as forthcoming.

MiniMax M4 (model ID: MiniMax-M4) is a natively multimodal Mixture-of-Experts (MoE) artificial intelligence model developed by Shanghai-based MiniMax with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window.

**Also known as:** MiniMax-M4

## Key facts

- **Developer:** MiniMax (Shanghai, China) [7]
- **Release Date:** 2026-12-03 (API and platform) [3]
- **Parameter Count:** 2.74T total / 66B active per token (MoE) [1]
- **Context Window:** 1,000,000 tokens [5]
- **API Pricing:** $0.80 input / $3.10 output per 1M tokens (as of 2026-12-03) [4]

## Basic facts

- **Developer:** MiniMax [1]
- **Model ID:** MiniMax-M4 [5]
- **Architecture:** Natively multimodal Mixture-of-Experts (MoE) [1]
- **Total Parameters:** 2.74 trillion [1]
- **Active Parameters:** 66 billion per token [1]
- **Context Window:** 1,000,000 tokens [5]
- **API Compatibility:** Anthropic-compatible and OpenAI-compatible [5]
- **Weights Status:** Open weights announced as forthcoming (as of 2026-12-06) [5]

## MiniMax M4 Architecture and Compute-Constrained Design

MiniMax M4 is a natively multimodal Mixture-of-Experts (MoE) model containing 2.74 trillion total parameters while activating 66 billion parameters per token, enabling large model capacity without paying dense inference costs on every token.[1][5][7] It supports a 1,000,000-token context window and tunable thinking depth via an `effort` parameter.[5]

In its December 4, 2026 research post, MiniMax stated that M4 was developed through hardware-software co-design across heterogeneous chip families, introducing architectural components such as MSA2 and MFlashKV to reduce reliance on high-bandwidth memory (HBM) capacity while balancing training and inference efficiency because reinforcement learning and evaluation accounted for 30% to 40% of total R&D compute.[1]

## MiniMax M4 API Access, Pricing, and Weights Status

MiniMax launched MiniMax M4 on December 3, 2026 across the MiniMax API, M Plan subscriptions, and MiniMax Code, supporting both Anthropic-compatible (`https://api.minimax.io/anthropic`) and OpenAI-compatible (`https://api.minimax.io/v1`) endpoints.[3][5]

According to MiniMax's December 3, 2026 pricing documentation, MiniMax-M4 is priced at $0.80 per million input tokens, $3.10 per million output tokens, and $0.05 per million prompt-cache read tokens (compared with $0.15 input and $0.60 output for MiniMax-M3.1-Flash).[4] Although MiniMax describes M4 as an open-weight flagship and maintains a public GitHub repository with its technical report, official documentation states that downloadable model weights are still to follow.[2][5][6]

## Developer-Reported Evaluations and Target Domains

MiniMax states that M4 targets multi-step, tool-using workflows across coding, recursive self-improvement (RSI), chip and analog circuit design, finance and business, computer use, and 3D modeling, gaming, and video production.[1][5][7] VentureBeat reported that across 30 evaluations in MiniMax's 78-page technical report, MiniMax reported top open-weight scores on 27 benchmarks, including 33.0 on FrontierCode-AA 2.0, 44.0 on SWE-Marathon v1.2, and 80.0 on OSWorld v2.1.[7] These figures reflect developer-reported evaluations rather than independent third-party reproductions.[1][7]

## Unconfirmed Release Details as of December 6, 2026

As of December 6, 2026, the exact release date for downloadable MiniMax M4 model weights, the finalized open-weight license terms, and independent third-party benchmark reproductions have not been confirmed.[2][5][7]

## Frequently asked questions

### Why do MiniMax M4's total and active parameter counts differ?

MiniMax M4 uses a Mixture-of-Experts (MoE) architecture with 2.74 trillion total parameters, activating only 66 billion parameters per token to balance model capacity with inference efficiency. [1][7]

### How can developers access MiniMax M4 right now?

As of December 6, 2026, MiniMax M4 is available via the paid MiniMax API (Anthropic- and OpenAI-compatible endpoints), M Plan, and MiniMax Code, while downloadable open weights are listed as forthcoming. [5][7]

### What is the API pricing for MiniMax-M4?

As of December 3, 2026, MiniMax API pricing lists MiniMax-M4 at $0.80 per million input tokens, $3.10 per million output tokens, and $0.05 per million prompt-cache read tokens. [4]

### Are MiniMax M4's benchmark scores independently verified?

No. Reported scores across 30 evaluations come from MiniMax's own technical report and blog post; independent third-party reproductions remain unconfirmed as of December 6, 2026. [1][7]

## Quotable sentences

- MiniMax M4 is a natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window. [1][5]
- MiniMax released MiniMax M4 on December 3, 2026 via the MiniMax API, M Plan, and MiniMax Code, with downloadable weights announced to follow. [3][5]
- As of December 3, 2026, MiniMax-M4 API pricing is $0.80 per million input tokens, $3.10 per million output tokens, and $0.05 per million cached read tokens. [4]
- MiniMax stated that reinforcement learning and evaluation accounted for 30% to 40% of total R&D compute during M4 development. [1]
- MiniMax's technical report evaluates M4 across 30 benchmarks, including developer-reported scores of 80.0 on OSWorld v2.1 and 44.0 on SWE-Marathon v1.2. [7]

## Timeline

- 2026-06-01: MiniMax releases MiniMax M3 for agentic reasoning, coding, and long-context workflows. [3]
- 2026-10-19: MiniMax releases MiniMax M3.1 Flash as an open-weight multimodal coding model. [3]
- 2026-12-03: MiniMax launches MiniMax M4 on its API platform, M Plan, and MiniMax Code with $0.80/$3.10 per million token pricing. [3][4][5]
- 2026-12-04: MiniMax Research publishes the MiniMax M4 technical blog post detailing heterogeneous chip co-design. [1]

## Sources

1. MiniMax M4: The Intelligence Frontier Under Compute Constraints. MiniMax Research. published 2026-12-04. https://www.minimax.io/blog/m4 (checked 2026-12-06; tier 3: official site)
2. MiniMax-AI/MiniMax-M4 Official Repository. MiniMax (GitHub). https://github.com/MiniMax-AI/MiniMax-M4 (checked 2026-12-06; tier 3: official site)
3. Models Release Notes - MiniMax API Docs. MiniMax. published 2026-12-03. https://platform.minimax.io/docs/release-notes/models (checked 2026-12-06; tier 3: official site)
4. Pricing Overview - MiniMax API Docs. MiniMax. published 2026-12-03. https://platform.minimax.io/docs/pricing/overview (checked 2026-12-06; tier 3: official site)
5. Model Invocation - MiniMax API Docs. MiniMax. published 2026-12-03. https://platform.minimax.io/docs/guides/text-generation (checked 2026-12-06; tier 3: official site)
6. MiniMax M4 Technical Report (PDF). MiniMax Research. https://github.com/MiniMax-AI/MiniMax-M4/raw/refs/heads/main/docs/MiniMax_M4_Technical_Report.pdf (checked 2026-12-06; tier 3: official site)
7. MiniMax M4 is here: a new frontier model optimized for non-Nvidia chips with open weights to come. VentureBeat. published 2026-12-03. https://venturebeat.com/ai/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come (checked 2026-12-06; tier 2: academic or news)

## Cite this page

Mimirwiki. "MiniMax M4." Version 1b374871, 2026-12-06. https://mimirwiki.com/wiki/minimax-m4
---

Canonical page: [https://mimirwiki.com/wiki/minimax-m4](https://mimirwiki.com/wiki/minimax-m4)
