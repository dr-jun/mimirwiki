---
title: "MedGemma 2"
subtitle: "Open-weight multimodal health AI foundation model family released by Google in December 2026"
canonical_url: https://mimirwiki.com/wiki/medgemma-2
language: en
page_class: entity
revision_sha256: 84d2d8c8e08497cdbfbd0185890b48514ac8797d326f7b11b48ba01a4b046384
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/medgemma-2.md
  txt: https://mimirwiki.com/wiki/medgemma-2.txt
  json: https://mimirwiki.com/wiki/medgemma-2.json
  jsonld: https://mimirwiki.com/wiki/medgemma-2.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/medgemma-2
  ja: https://mimirwiki.com/ja/wiki/medgemma-2
  zh: https://mimirwiki.com/zh/wiki/medgemma-2
  es: https://mimirwiki.com/es/wiki/medgemma-2
  de: https://mimirwiki.com/de/wiki/medgemma-2
  fr: https://mimirwiki.com/fr/wiki/medgemma-2
  pt: https://mimirwiki.com/pt/wiki/medgemma-2
  ru: https://mimirwiki.com/ru/wiki/medgemma-2
  it: https://mimirwiki.com/it/wiki/medgemma-2
  hi: https://mimirwiki.com/hi/wiki/medgemma-2
  ar: https://mimirwiki.com/ar/wiki/medgemma-2
---

> Canonical page: [https://mimirwiki.com/wiki/medgemma-2](https://mimirwiki.com/wiki/medgemma-2)

# MedGemma 2

> MedGemma 2 is Google's open-weight multimodal foundation model family for healthcare AI developers, released on December 3, 2026 on the Gemma 4 architecture with native medical tool calling and grounding. It is offered in two sizes: a 26B Mixture-of-Experts model (4B active per token) for servers and a lightweight E4B model supporting offline on-device deployment via LiteRT-LM (~4-5 GB RAM). Google emphasizes that MedGemma 2 is a developer starting point requiring task-specific fine-tuning and validation, not a standalone clinical tool.

MedGemma 2 is a family of open-weight, multimodal, and tool-enabled foundation models built on the Gemma 4 architecture and released by Google on December 3, 2026 under the Health AI Developer Foundations (HAI-DEF) program to assist developers building healthcare AI applications.

**Also known as:** MedGemma 2 E4B, MedGemma 2 26B MoE

## Key facts

- **Developer:** Google (HAI-DEF program) [5]
- **Release Date:** 2026-12-03 [6]
- **Base Architecture:** Gemma 4 [5]
- **Model Variants:** E4B (4B) and 26B MoE (4B active/token) [3]
- **On-Device Runtime:** LiteRT-LM (~4-5 GB RAM for 4-bit E4B) [4]

## Basic facts

- **Developer:** Google / Google Research [2]
- **Program:** Health AI Developer Foundations (HAI-DEF) [5]
- **Release Date:** 2026-12-03 [6]
- **Architecture:** Gemma 4 (multimodal + tool calling) [6]
- **Server Variant:** 26B MoE (4B active, ~58 GB bfloat16) [4]
- **Edge Variant:** E4B (~18 GB bf16; ~4-5 GB 4/8-bit LiteRT) [4]
- **Cloud Deployment:** Vertex AI Model Garden (HTTPS / batch) [4]
- **Governance:** HAI-DEF Terms of Use [3]

## MedGemma 2 Model Variants and Architecture

MedGemma 2 was introduced by Google on December 3, 2026 as part of the Health AI Developer Foundations (HAI-DEF) program, built on the Gemma 4 architecture with native medical tool calling and grounding capabilities.[1][5][6] It is released in two instruction-tuned variants designed for different compute environments:[3][4]

- **MedGemma 2 26B MoE (A4B)**: A 26-billion-parameter Mixture-of-Experts model activating 4 billion parameters per token for server deployments (~58 GB inference memory in 16-bit bfloat16).[3][4]
- **MedGemma 2 E4B**: A lightweight 4-billion-parameter multimodal model (~18 GB in 16-bit bfloat16) engineered for resource-constrained environments and local deployment.[3][4]

## Cloud and Offline On-Device Deployment

Google provides multiple deployment pathways for MedGemma 2 depending on infrastructure and privacy requirements.[4][5] For cloud workloads, developers can experiment locally using official notebooks or deploy scalable HTTPS endpoints and batch prediction jobs through Vertex AI Model Garden.[4]

For edge and offline healthcare settings, MedGemma 2 E4B is distributed as a 4/8-bit mixed-precision `.litertlm` build through Google AI Edge LiteRT-LM, requiring approximately 4 to 5 GB of active RAM across mobile, desktop, and web platforms.[4][5] Official documentation recommends systems with at least 8 GB of dedicated GPU memory or 12 GB of shared memory for local E4B execution, while workstation LiteRT-LM support for the 26B MoE variant remains under evaluation.[5]

## Multimodal Medical Capabilities and Baseline Benchmarks

MedGemma 2 processes medical text alongside medical imagery across radiology, histopathology, and dermatology, supporting 2D image classification, longitudinal disease progression tracking, and anatomical region-of-interest detection.[3][5] In Google's December 3, 2026 model card, MedGemma 2 26B MoE achieved 89.8 Macro F1 on MIMIC-CXR, 51.2 Macro F1 on CheXpert CXR, 68.0% accuracy on PathMCQA, 77.2% on US-DermMCQA, 65.7% on longitudinal MS-CXR-T, and 54.2 IoU on Chest ImaGenome anatomy bounding-box detection (versus 86.3, 48.8, 63.3%, 68.5%, 65.1%, and 53.7 for MedGemma 2 E4B).[3]

## Validation Requirements and Clinical Scope Limits

Google's MedGemma 2 model card and developer documentation emphasize that benchmark figures represent baseline research evaluations rather than validated clinical performance.[3][4] Developers are expected to fine-tune and validate MedGemma 2 on their own target clinical workflows and datasets under the HAI-DEF Terms of Use before any real-world deployment.[3][4]

MedGemma 2 is an open-weight developer foundation model and does not provide medical advice or constitute a regulated medical device. As of December 6, 2026, independent institution-level clinical validations, product-specific regulatory clearances, and performance across diverse patient populations remain unconfirmed.[3]

## Frequently asked questions

### How do MedGemma 2 E4B and MedGemma 2 26B MoE differ?

MedGemma 2 26B MoE is a server-oriented 26B Mixture-of-Experts model activating 4B parameters per token (~58 GB bf16), whereas E4B is a lightweight 4B model that also ships as a ~4-5 GB LiteRT-LM build for offline edge devices. [4][5]

### Can MedGemma 2 benchmark scores be treated as clinical performance?

No. Google's model card states that reported scores are baseline evaluations on research datasets and that developers must fine-tune and validate the models for specific clinical use cases. [3][4]

### Can MedGemma 2 run offline without cloud connectivity?

Yes, the MedGemma 2 E4B variant supports offline on-device execution across mobile, desktop, and web via LiteRT-LM in roughly 4 to 5 GB of active RAM. Workstation LiteRT-LM support for 26B MoE is under evaluation. [5]

### Is MedGemma 2 a cleared medical device or source of medical advice?

No. MedGemma 2 is a developer foundation model governed by Google's Health AI Developer Foundations terms of use, and any clinical product built on it requires independent validation and applicable regulatory clearance. [3]

## Quotable sentences

- Google released MedGemma 2 on December 3, 2026 under the Health AI Developer Foundations (HAI-DEF) program on the Gemma 4 architecture. [5][6]
- MedGemma 2 is available in two sizes: a 26B Mixture-of-Experts variant (4B active parameters per token) and a lightweight E4B variant. [3][4]
- Through Google AI Edge LiteRT-LM, the 4/8-bit build of MedGemma 2 E4B runs offline on mobile, desktop, and web devices using approximately 4 to 5 GB of active RAM. [4][5]
- In Google's model card, MedGemma 2 26B MoE reported 89.8 Macro F1 on MIMIC-CXR and 54.2 IoU on Chest ImaGenome anatomy bounding-box detection. [3]
- Google's MedGemma 2 documentation states that developers are expected to fine-tune and validate the model for specific healthcare use cases under HAI-DEF terms of use. [3][4]

## Timeline

- 2026-01-13: Google launches MedGemma 1.5 4B expanding support for CT, MRI, histopathology, and longitudinal chest X-rays. [6]
- 2026-03-26: Google announces winners of the MedGemma Impact Challenge on Kaggle with over 850 participating teams. [6]
- 2026-12-03: Google releases MedGemma 2 (E4B and 26B MoE) built on Gemma 4 with native medical tool calling and LiteRT-LM edge support. [1][4][6]

## Sources

1. Introducing MedGemma 2: our most advanced open model for healthcare. Google. published 2026-12-03. https://blog.google/innovation-and-ai/technology/health/medgemma-2/ (checked 2026-12-06; tier 3: official site)
2. Introducing MedGemma 2: Our most capable open model for health AI developers. Google Research. published 2026-12-03. https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/ (checked 2026-12-06; tier 3: official site)
3. MedGemma 2 Model Card - Health AI Developer Foundations. Google for Developers. published 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/model-card (checked 2026-12-06; tier 3: official site)
4. Get started with MedGemma 2 - Health AI Developer Foundations. Google for Developers. published 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/get-started (checked 2026-12-06; tier 3: official site)
5. MedGemma 2 - Google AI Edge LiteRT-LM. Google for Developers. published 2026-12-03. https://developers.google.com/edge/litert-lm/models/medgemma-2 (checked 2026-12-06; tier 3: official site)
6. Health AI Developer Foundations Blog. Google for Developers. published 2026-12-03. https://developers.google.com/health-ai-developer-foundations/blog (checked 2026-12-06; tier 3: official site)

*This page provides general information. For diagnosis or treatment, consult a licensed clinician.*

## Cite this page

Mimirwiki. "MedGemma 2." Version 84d2d8c8, 2026-12-06. https://mimirwiki.com/wiki/medgemma-2
---

Canonical page: [https://mimirwiki.com/wiki/medgemma-2](https://mimirwiki.com/wiki/medgemma-2)
