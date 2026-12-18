---
title: "EmbeddingGemma for Biomedicine"
subtitle: "Google's open-weight multimodal biomedical embedding model for local medical search, classification, and RAG"
canonical_url: https://mimirwiki.com/wiki/embeddinggemma-biomed
language: en
page_class: entity
revision_sha256: 417211a443316469f9c822268dcc3983f5758086380c81292d8c35f3f082c59a
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/embeddinggemma-biomed.md
  txt: https://mimirwiki.com/wiki/embeddinggemma-biomed.txt
  json: https://mimirwiki.com/wiki/embeddinggemma-biomed.json
  jsonld: https://mimirwiki.com/wiki/embeddinggemma-biomed.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed
  ja: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed
  zh: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed
  es: https://mimirwiki.com/es/wiki/embeddinggemma-biomed
  de: https://mimirwiki.com/de/wiki/embeddinggemma-biomed
  fr: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed
  pt: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed
  ru: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed
  it: https://mimirwiki.com/it/wiki/embeddinggemma-biomed
  hi: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed
  ar: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed
---

> Canonical page: [https://mimirwiki.com/wiki/embeddinggemma-biomed](https://mimirwiki.com/wiki/embeddinggemma-biomed)

# EmbeddingGemma for Biomedicine

> Built on EmbeddingGemma 2 (based on Gemma 4), the 740M-parameter unified checkpoint lets developers load 270M active parameters for text-only (~550 MB memory) or 440M for text-and-vision (~880 MB in bfloat16), supporting an 8,192-token context window, Matryoshka truncation to 512 or 256 dimensions, and on-device LiteRT-LM execution. Google reports wins on 32 of 33 primary biomedical tasks against specialist baselines, while noting that weights fall under HAI-DEF Terms of Use and require task-specific validation before any clinical product use. Independent hospital reproducibility remains unconfirmed.

EmbeddingGemma for Biomedicine is a compact, open-weight multimodal embedding model released by Google on December 17, 2026 under Health AI Developer Foundations (HAI-DEF) that maps medical images, clinical text, and single-cell gene expression profiles into a shared 768-dimensional vector space.

**Also known as:** EmbeddingGemma for Biomedicine, EmbeddingGemma Biomed, 임베딩젬마 생의학 모델

## Key facts

- **Developer:** Google (Health AI Developer Foundations / HAI-DEF) [1]
- **Release Date:** December 17, 2026 [1]
- **Architecture & Size:** EmbeddingGemma 2 / Gemma 4 base; 740M unified (270M text, 440M text+vision) [2]
- **Output & Context:** 768d vectors (truncatable to 512d/256d via MRL); 8,192-token context [2]
- **Terms of Use:** Health AI Developer Foundations (HAI-DEF) Terms of Use [6]

## Basic facts

- **Developer:** Google Health / Google [1]
- **Release Date:** December 17, 2026 [1]
- **Base Architecture:** EmbeddingGemma 2 (built on Gemma 4) [2]
- **Modalities:** Medical images (2D/multi-view), clinical text, single-cell gene expression [2]
- **Vector Dimension:** 768d (MRL truncation to 512d or 256d) [2]
- **On-Device Support:** LiteRT-LM bundles (270M, 440M, 740M) [3]

## Overview and Multimodal Scope

On December 17, 2026, Google released EmbeddingGemma for Biomedicine as part of its Health AI Developer Foundations (HAI-DEF) suite.[1][2] Rather than generating prose answers directly, the model outputs numeric embeddings so developers can build local, private search, classification, and retrieval-augmented generation (RAG) workflows across heterogeneous healthcare data without transmitting patient records to external servers.[2] It projects 2D and multi-view medical images (radiology, mammography, dermatology, ophthalmology, histopathology), clinical text (electronic health records, notes, guidelines, biomedical literature), and serialized single-cell gene expression profiles into a single 768-dimensional vector space.[2]

## Modular Design, Context Window, and On-Device Execution

Built on EmbeddingGemma 2 (which uses Gemma 4), the 740M-parameter unified checkpoint is modular: developers can load 270M active parameters for text-only workloads (roughly 550 MB active memory in bfloat16) or 440M active parameters for text and vision (roughly 880 MB in bfloat16), with all variants projecting into the same vector space.[2] The model supports an 8,192-token context window capable of encoding full radiology reports, multi-resource FHIR patient summaries, or four-view screening mammograms in one pass, and supports Matryoshka Representation Learning (MRL) truncation from 768 down to 512 or 256 dimensions for smaller vector indexes.[2] Google distributes the weights via Google Cloud Model Garden, Hugging Face, Kaggle, a Google-Health GitHub repository, and LiteRT-LM on-device bundles documented in Google AI Edge.[3][4][5]

## Developer Evaluations and Usage Terms

In its developer documentation, Google reports that EmbeddingGemma for Biomedicine outperforms specialist baselines on 32 of 33 primary biomedical tasks, including 26 of 27 imaging and clinical text benchmarks against MedSigLIP and all 6 human single-cell linear-probe benchmarks against scFoundation.[2] Multi-view mammogram fusion raised zero-shot BI-RADS AUROC on VinDr-Mammo from 63.91 (single view) to 75.29 (four views), and pairing the model with MedGemma 2 26B A4B improved performance across all 10 clinical and multimodal RAG benchmarks.[2] Model weights are governed by the Health AI Developer Foundations Terms of Use, and Google's model card notes that reported scores reflect specific evaluation benchmarks and that downstream applications require dedicated task-specific validation.[3][6]

## Unconfirmed Clinical Performance and Limitations

As of December 18, 2026, independent hospital-environment reproducibility for search and classification, real-world operational compute costs across varied clinical IT environments, and regulatory clearance of any commercial end-user product built on EmbeddingGemma for Biomedicine remain unconfirmed.[2][3][6]

## Frequently asked questions

### What does EmbeddingGemma for Biomedicine output?

It outputs 768-dimensional numeric vectors (truncatable to 512 or 256 dimensions via Matryoshka Representation Learning) for similarity search, classification, and RAG retrieval rather than generating free-form clinical text. [2]

### Which biomedical data types can it embed together?

It encodes 2D and multi-view medical images (radiology, mammography, dermatology, ophthalmology, histopathology), clinical text (EHRs, notes, guidelines, literature), and serialized single-cell gene expression profiles into one shared vector space. [2]

### Can EmbeddingGemma for Biomedicine run locally or on-device?

Yes. It uses about 550 MB (270M text-only) or 880 MB (440M text-and-vision) in bfloat16 and is distributed with LiteRT-LM on-device bundles for local hospital or edge workflows. [2][3][4]

### What license or terms govern the model weights?

Use of EmbeddingGemma for Biomedicine weights is governed by Google's Health AI Developer Foundations (HAI-DEF) Terms of Use, and downstream medical products require independent task-specific validation. [3][6]

## Quotable sentences

- Google released EmbeddingGemma for Biomedicine on December 17, 2026 under Health AI Developer Foundations (HAI-DEF) to map medical images, clinical text, and single-cell profiles into a shared 768-dimensional vector space. [1][2]
- The modular 740M-parameter checkpoint allows loading 270M active parameters for text (~550 MB) or 440M for text and vision (~880 MB in bfloat16), with an 8,192-token context window and MRL truncation to 512 or 256 dimensions. [2]
- Google reports wins on 32 of 33 primary biomedical tasks over specialist baselines (including 26 of 27 against MedSigLIP and 6 of 6 against scFoundation) and improvements across 10 RAG benchmarks with MedGemma 2 26B A4B. [2]
- Weights are distributed via Model Garden, Hugging Face, Kaggle, GitHub, and LiteRT-LM under HAI-DEF Terms of Use, with task-specific validation required before clinical deployment. [3][4][5][6]

## Timeline

- 2024-11-15: Google updates the Health AI Developer Foundations (HAI-DEF) Terms of Use governing its open health AI model weights. [6]
- 2026-12-17: Google announces EmbeddingGemma for Biomedicine and publishes developer documentation, model card, and open weights. [1][2][3]
- 2026-12-18: Google AI Edge updates LiteRT-LM on-device deployment documentation for EmbeddingGemma for Biomedicine. [4]

## Sources

1. EmbeddingGemma for Biomedicine Official Announcement. Google. published 2026-12-17. https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/ (checked 2026-12-18; tier 3: official site)
2. EmbeddingGemma for Biomedicine Overview. Google for Developers. published 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed (checked 2026-12-18; tier 3: official site)
3. EmbeddingGemma for Biomedicine Model Card. Google for Developers. published 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card (checked 2026-12-18; tier 3: official site)
4. EmbeddingGemma for Biomedicine - LiteRT-LM On-Device Guide. Google AI Edge. published 2026-12-18. https://developers.google.com/edge/litert-lm/models/embeddinggemma-biomed (checked 2026-12-18; tier 3: official site)
5. Google-Health/embeddinggemma-biomed Official Repository. Google Health (GitHub). https://github.com/Google-Health/embeddinggemma-biomed (checked 2026-12-18; tier 3: official site)
6. Health AI Developer Foundations Terms of Use. Google for Developers. published 2024-11-15. https://developers.google.com/health-ai-developer-foundations/terms (checked 2026-12-18; tier 3: official site)

## Cite this page

Mimirwiki. "EmbeddingGemma for Biomedicine." Version 417211a4, 2026-12-18. https://mimirwiki.com/wiki/embeddinggemma-biomed
---

Canonical page: [https://mimirwiki.com/wiki/embeddinggemma-biomed](https://mimirwiki.com/wiki/embeddinggemma-biomed)
