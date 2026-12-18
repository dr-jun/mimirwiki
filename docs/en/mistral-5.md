---
title: "Mistral 5"
subtitle: "Mistral AI's NemoChonk open-weight multimodal MoE model family, previewed with Nano and Flash"
canonical_url: https://mimirwiki.com/wiki/mistral-5
language: en
page_class: entity
revision_sha256: 0348b4d727634554c29a5844832c3e38e5196b6e4e3b8f589ab24d714d7f9d0a
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/mistral-5.md
  txt: https://mimirwiki.com/wiki/mistral-5.txt
  json: https://mimirwiki.com/wiki/mistral-5.json
  jsonld: https://mimirwiki.com/wiki/mistral-5.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/mistral-5
  ja: https://mimirwiki.com/ja/wiki/mistral-5
  zh: https://mimirwiki.com/zh/wiki/mistral-5
  es: https://mimirwiki.com/es/wiki/mistral-5
  de: https://mimirwiki.com/de/wiki/mistral-5
  fr: https://mimirwiki.com/fr/wiki/mistral-5
  pt: https://mimirwiki.com/pt/wiki/mistral-5
  ru: https://mimirwiki.com/ru/wiki/mistral-5
  it: https://mimirwiki.com/it/wiki/mistral-5
  hi: https://mimirwiki.com/hi/wiki/mistral-5
  ar: https://mimirwiki.com/ar/wiki/mistral-5
---

> Canonical page: [https://mimirwiki.com/wiki/mistral-5](https://mimirwiki.com/wiki/mistral-5)

# Mistral 5

> Jointly pretrained with NVIDIA through the Nemotron Coalition, both preview models accept text and image inputs, produce text outputs, support a 1 million token context window, and offer tunable reasoning effort (low, high, max). Mistral 5 Nano packs 95.2B total and 6.7B active parameters to run on a single H100 or H200 GPU, while Mistral 5 Flash scales to 422.1B total and 24.1B active parameters. Both use the Mistral 5 Ecosystem Open-Weight License, requiring a separate commercial agreement for Model-as-a-Service providers or organizations exceeding $1 billion in consecutive 12-month revenue.

Mistral 5 (also nicknamed the NemoChonks) is a family of open-weight multimodal mixture-of-experts (MoE) AI models unveiled in preview by French AI company Mistral AI on December 17, 2026, starting with Mistral 5 Nano and Mistral 5 Flash.

**Also known as:** Mistral 5, NemoChonks, Mistral 5 Nano, Mistral 5 Flash, 미스트랄 5

## Key facts

- **Developer:** Mistral AI (jointly pretrained with NVIDIA via Nemotron Coalition) [2]
- **Preview Release Date:** December 17, 2026 (Nano and Flash previews) [1]
- **Mistral 5 Nano Size:** 95.2B total / 6.7B active parameters (1x H100 or H200) [2]
- **Mistral 5 Flash Size:** 422.1B total / 24.1B active parameters (8x H100 / 4x H200 / 2x B200 or B300) [3]
- **Context & Modalities:** 1M-token context window; text and image input, text output [2]

## Basic facts

- **Developer:** Mistral AI (with NVIDIA) [1]
- **Preview Date:** December 17, 2026 [1]
- **Models Previewed:** Mistral 5 Nano (95.2B/6.7B), Mistral 5 Flash (422.1B/24.1B) [2]
- **Architecture:** Mixture-of-Experts (MoE), n4-v6 tokenizer (~262k vocab) [2]
- **Context Window:** 1,000,000 tokens [2]
- **License:** Mistral 5 Ecosystem Open-Weight License (modified MIT) [4]

## Overview and December 2026 Preview

On December 17, 2026, French AI lab Mistral AI announced the preview of its Mistral 5 model family, officially nicknamed the NemoChonks, releasing open weights for Mistral 5 Nano and Mistral 5 Flash.[1][6] Both models were jointly pretrained with NVIDIA through the Nemotron Coalition and are designed to deliver frontier-class reasoning and coding capabilities at smaller active parameter footprints than competing open-weight frontier models.[1][2][3] Independent reporting by TechCrunch quoted Mistral VP of Science Pierre Stock stating that the release arrives four months after Mistral Flash 4 and targets open-weight competition against major Chinese AI labs including DeepSeek.[6]

## Model Architecture and Specifications

Both Mistral 5 preview variants use a sparse mixture-of-experts (MoE) architecture with the n4-v6 tokenizer (approximately 262,000 vocabulary), accept text and image inputs to produce text outputs, support a 1 million token context window, and expose per-request reasoning effort controls (low, high, and max, defaulting to high).[2][3] Mistral 5 Nano Preview (NemoChonk-Nano-95B-A7B-Preview) contains 95.2 billion total parameters with 6.7 billion active parameters in MXFP4 precision and is sized to serve on a single NVIDIA H100 or H200 GPU.[2] Mistral 5 Flash Preview (NemoChonk-Flash-422B-A24B-Preview) scales to 422.1 billion total parameters with 24.1 billion active parameters, targeting agentic and multi-step coding workloads on 8x H100, 4x H200, 2x B200, or 2x B300 hardware.[3] Mistral also published a dedicated GitHub repository supporting self-hosted deployment of both preview checkpoints.[5]

## Mistral 5 Ecosystem Open-Weight License

Unlike permissive Apache 2.0 releases, the Mistral 5 previews are distributed under the Mistral 5 Ecosystem Open-Weight License, a modified version of the MIT license.[4] The license permits free use, modification, fine-tuning, and distribution for most developers, but requires a separate commercial license from Mistral before any use if the licensee or its affiliates either operate a Model-as-a-Service business (exposing the model via API or hosted endpoints where third parties control inputs, parameters, or training data) or generate more than $1 billion in aggregate revenue over any consecutive 12-month period.[4] The license excludes end-user products with model capabilities solely embedded in specific features from the Model-as-a-Service definition and allows use through Mistral's own hosted services under their separate terms.[4]

## Unconfirmed Details and Open Questions

As of December 18, 2026, Mistral AI has not announced a general availability release date for final post-preview Mistral 5 checkpoints.[1][2][3] Independent third-party benchmark measurements across diverse hardware configurations and organization-specific legal determinations under the modified open-weight license remain unconfirmed.[4][6]

## Frequently asked questions

### What is the difference between Mistral 5 Nano and Mistral 5 Flash?

Mistral 5 Nano has 95.2B total and 6.7B active parameters and fits on a single H100 or H200 GPU, while Mistral 5 Flash has 422.1B total and 24.1B active parameters aimed at heavier agentic and coding workloads across multi-GPU setups. [2][3]

### What inputs and context length do Mistral 5 preview models support?

Both Mistral 5 Nano and Mistral 5 Flash accept text and image inputs, generate text outputs, support a 1 million token context window, and allow low, high, or max reasoning effort per request. [2][3]

### Who collaborated with Mistral AI on Mistral 5 pretraining?

Mistral AI jointly pretrained both Mistral 5 Nano Preview and Mistral 5 Flash Preview with NVIDIA through the Nemotron Coalition. [1][2][3]

### Can any company self-host Mistral 5 for free?

Most developers can use and modify the weights freely under the Mistral 5 Ecosystem Open-Weight License, but Model-as-a-Service providers and organizations with over $1 billion in consecutive 12-month aggregate revenue must obtain a separate commercial license from Mistral. [4]

## Quotable sentences

- Mistral AI unveiled the Mistral 5 (NemoChonk) preview family on December 17, 2026 with open weights for Mistral 5 Nano and Mistral 5 Flash, jointly pretrained with NVIDIA through the Nemotron Coalition. [1][2][3]
- Mistral 5 Nano Preview has 95.2B total and 6.7B active parameters and runs on one H100 or H200 GPU, while Mistral 5 Flash Preview has 422.1B total and 24.1B active parameters. [2][3]
- Both preview models support a 1M-token context window, text and image input with text output, the n4-v6 tokenizer (~262k vocabulary), and tunable low/high/max reasoning effort. [2][3]
- The Mistral 5 Ecosystem Open-Weight License is a modified MIT license requiring a separate commercial agreement for Model-as-a-Service providers or licensees exceeding $1 billion in consecutive 12-month aggregate revenue. [4]

## Timeline

- 2026-12-17: Mistral AI announces Mistral 5 Nano and Mistral 5 Flash previews (NemoChonks) on its blog, Hugging Face, and GitHub. [1][2][3][5][6]

## Sources

1. Mistral 5. Nano and Flash. Mistral AI. published 2026-12-17. https://mistral.ai/news/mistral-5/ (checked 2026-12-18; tier 3: official site)
2. Mistral 5 Nano - NemoChonk 95B (Preview) Model Card. Mistral AI (Hugging Face). published 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md (checked 2026-12-18; tier 3: official site)
3. Mistral 5 Flash Preview (NemoChonk 422B) Model Card. Mistral AI (Hugging Face). published 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/README.md (checked 2026-12-18; tier 3: official site)
4. Mistral 5 Ecosystem Open-Weight License. Mistral AI (Hugging Face). https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md (checked 2026-12-18; tier 3: official site)
5. Mistral5-NemoChonk-Preview Official Repository. Mistral AI (GitHub). https://github.com/mistral/Mistral5-NemoChonk-Preview (checked 2026-12-18; tier 3: official site)
6. Mistral takes aim at China's open AI dominance with two new models. TechCrunch. published 2026-12-17. https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ (checked 2026-12-18; tier 2: academic or news)

## Cite this page

Mimirwiki. "Mistral 5." Version 0348b4d7, 2026-12-18. https://mimirwiki.com/wiki/mistral-5
---

Canonical page: [https://mimirwiki.com/wiki/mistral-5](https://mimirwiki.com/wiki/mistral-5)
