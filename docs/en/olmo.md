---
title: "Olmo (Open Language Model, OLMo)"
subtitle: "Allen Institute for AI's open language model family releasing weights, training data, and code"
canonical_url: https://mimirwiki.com/wiki/olmo
language: en
page_class: entity
revision_sha256: 9fe2541033c9c03c39e746134f6849512791ba4b473c944a71c577b3be53a517
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/olmo.md
  txt: https://mimirwiki.com/wiki/olmo.txt
  json: https://mimirwiki.com/wiki/olmo.json
  jsonld: https://mimirwiki.com/wiki/olmo.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/olmo
  ja: https://mimirwiki.com/ja/wiki/olmo
  zh: https://mimirwiki.com/zh/wiki/olmo
  es: https://mimirwiki.com/es/wiki/olmo
  de: https://mimirwiki.com/de/wiki/olmo
  fr: https://mimirwiki.com/fr/wiki/olmo
  pt: https://mimirwiki.com/pt/wiki/olmo
  ru: https://mimirwiki.com/ru/wiki/olmo
  it: https://mimirwiki.com/it/wiki/olmo
  hi: https://mimirwiki.com/hi/wiki/olmo
  ar: https://mimirwiki.com/ar/wiki/olmo
---

> Canonical page: [https://mimirwiki.com/wiki/olmo](https://mimirwiki.com/wiki/olmo)

# Olmo (Open Language Model, OLMo)

> First introduced in a February 2024 research paper, the Olmo family is developed by Ai2 with open weights, Dolma training data, and training code. On December 10, 2026, at NeurIPS, Ai2 and Google Cloud shared an early look at the next-generation Olmo, a 72.6B-total / 4.1B-active mixture-of-experts model pretrained on 14 trillion tokens in 17.8 days using 3,072 Google Cloud TPU v4 chips, with post-training underway and an early-2027 release targeted.

Olmo (Open Language Model, originally styled OLMo) is a family of open language models developed by the Allen Institute for AI (Ai2) that releases model weights together with training data, training code, and evaluation recipes to support reproducible language-model science.

**Also known as:** Olmo, OLMo, Open Language Model

## Key facts

- **Developer:** Allen Institute for AI (Ai2) [1]
- **First Paper:** February 1, 2024 (arXiv:2402.00838) [4]
- **Next-Gen Architecture:** 72.6B total / 4.1B active MoE (as of 2026-12-10) [1]
- **TPU Pretraining Run:** 14T tokens in 17.8 days (3,072 TPU v4) [1]
- **Target Release:** Early 2027 (post-training underway) (as of 2026-12-13) [1]

## Basic facts

- **Developer:** Allen Institute for AI (Ai2) [1]
- **Initial Release:** February 2024 (OLMo paper) [4]
- **Open Artifacts:** Weights, Dolma data, training code [1]
- **Next-Gen Parameters:** 72.6B total / 4.1B active per token [1]
- **Training Hardware:** 3,072 Google Cloud TPU v4 chips [1]
- **Current Stage:** Post-training (early 2027 target) (as of 2026-12-13) [1]

## Open-Science Mission and Model Lineage

The Allen Institute for AI (Ai2) introduced OLMo (Open Language Model) in a February 1, 2024 paper (`arXiv:2402.00838`) to counter the growing closure of commercial language models by releasing weights alongside training data (Dolma), training code, and evaluation suites.[1][3][4] Every Olmo release since February 2024 has included those artifacts so external researchers can audit data, reproduce runs, and study model behavior directly.[1][3]

Before training a new generation on TPUs, Google Cloud demonstrated in September 2026 that it could reproduce the pretraining and mid-training of Olmo 3 7B on Cloud TPUs using MaxText, matching Ai2's original PyTorch results and validating the portability of the Olmo recipe.[1][7]

## December 2026 Next-Generation MoE Architecture

On December 10, 2026, at NeurIPS in Atlanta, Ai2 and Google Cloud shared preliminary details of the next version of Olmo.[1][2][6] The model uses a mixture-of-experts (MoE) architecture with 72.6 billion total parameters and 4.1 billion active parameters per token: each MoE layer routes each token to 8 of 256 routed experts plus one shared expert that processes every token.[1]

Building on Olmo Hybrid, the architecture combines two attention mechanisms in a 7:1 hybrid attention ratio in which every eighth layer applies full attention over prior tokens.[1] In preliminary Ai2 evaluations, the pretrained model performed on par with or better than Olmo 3 32B while using roughly 70% less training compute.[1]

## Google Cloud TPU v4 Pretraining Run

Ai2 designed the model architecture, Dolma training data, recipe, and evaluations, while Google Cloud supplied TPU v4 hardware and collaborated on hardware-aware co-design across JAX, MaxText, Cloud Pathways (single-controller across 768 hosts), Pallas custom kernels, and Google Kubernetes Engine (GKE).[1][5]

Using a single slice of 3,072 Google Cloud TPU v4 chips, the team pretrained the model on 14 trillion tokens in 17.8 days (422 wall-clock hours).[1] Of those 422 hours, 406.5 hours (96.3%) went to training steps, 7.0 hours (1.7%) to checkpointing and evaluation, and 8.4 hours (2.0%) to recovery from unplanned restarts, with peak model FLOPs utilization (MFU) reaching about 30%.[1]

## Release Timeline and Unconfirmed Details

Ai2 completed pretraining in November 2026 and reported on December 10, 2026, that post-training was still underway, with a target release window of early 2027.[1][6]

As of December 13, 2026, the next-generation model's final name, exact release date, and completed post-trained benchmark performance have not been confirmed, and the roughly 70% training-compute reduction figure reflects Ai2's preliminary internal comparison against Olmo 3 32B.[1][6]

## Frequently asked questions

### What distinguishes Olmo from open-weight-only models?

Since its first release in February 2024, Ai2's Olmo family releases not only model weights but also training data (Dolma), training code, and evaluation recipes so researchers can reproduce and audit the full pipeline. [1][3][4]

### What are the parameter counts of the next-generation Olmo announced in December 2026?

It is a mixture-of-experts model with 72.6 billion total parameters and 4.1 billion active parameters per token, routing each token to 8 of 256 routed experts plus one shared expert. [1]

### How was the next-generation Olmo pretrained?

Ai2 and Google Cloud pretrained it on 14 trillion tokens in 17.8 days (422 hours) using a single slice of 3,072 Google Cloud TPU v4 chips running JAX, MaxText, Cloud Pathways, Pallas, and GKE. [1][5]

### Is the next-generation Olmo model already released?

No. As of December 13, 2026, post-training is still underway; early 2027 is Ai2's target release window, and the final model name and completed evaluation scores are not yet confirmed. [1][6]

## Quotable sentences

- Ai2 first introduced OLMo in a February 1, 2024 paper (arXiv:2402.00838) and has released weights, Dolma training data, and training code across the Olmo family. [1][3][4]
- On December 10, 2026, Ai2 unveiled early pretraining results for its next-generation Olmo mixture-of-experts model with 72.6 billion total parameters and 4.1 billion active parameters per token. [1][2][6]
- The next-generation Olmo was pretrained on 14 trillion tokens in 17.8 days using 3,072 Google Cloud TPU v4 chips with JAX, MaxText, and Cloud Pathways. [1][5]
- In preliminary evaluations, Ai2 reported performance on par with or better than Olmo 3 32B using roughly 70% less training compute, while post-training continues toward an early-2027 target. [1][6]

## Timeline

- 2024-02-01: Ai2 publishes the original OLMo paper (arXiv:2402.00838), launching its open language model family with weights, data, and code. [4]
- 2026-09-24: Google Cloud publishes a case study reproducing Olmo 3 7B pretraining and mid-training on TPUs using MaxText. [7]
- 2026-12-10: Ai2 and Google Cloud share early results at NeurIPS for the next-generation 72.6B/4.1B MoE Olmo pretrained on 14 trillion tokens across 3,072 TPU v4 chips. [1][2][6]

## Sources

1. Training the next Olmo with Google Cloud TPUs. Allen Institute for AI (Ai2). published 2026-12-10. https://allenai.org/blog/google-cloud-neurips (checked 2026-12-13; tier 2: academic or news)
2. Google at NeurIPS 2026 Atlanta. Google Research. https://research.google/conferences-and-events/google-at-neurips-2026-atlanta/ (checked 2026-12-13; tier 3: official site)
3. Olmo Open Language Models. Allen Institute for AI (Ai2). https://allenai.org/olmo (checked 2026-12-13; tier 2: academic or news)
4. OLMo: Accelerating the Science of Language Models (arXiv:2402.00838). arXiv (Allen Institute for AI et al.). published 2024-02-01. https://arxiv.org/abs/2402.00838 (checked 2026-12-13; tier 2: academic or news)
5. TPU v4 Architecture Documentation. Google Cloud Documentation. published 2026-12-03. https://docs.cloud.google.com/tpu/docs/v4 (checked 2026-12-13; tier 3: official site)
6. Ai2 discloses next-generation Olmo training on Google Cloud TPUs. Data Phoenix. published 2026-12-10. https://dataphoenix.info/news/ai2-olmo-google-cloud-tpu-training-disclosure (checked 2026-12-13; tier 2: academic or news)
7. Reproducing Olmo 3 7B pre-training in MaxText: Case study of large-scale training on TPUs. Google Developers Blog. published 2026-09-24. https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/ (checked 2026-12-13; tier 3: official site)

## Cite this page

Mimirwiki. "Olmo (Open Language Model, OLMo)." Version 9fe25410, 2026-12-13. https://mimirwiki.com/wiki/olmo
---

Canonical page: [https://mimirwiki.com/wiki/olmo](https://mimirwiki.com/wiki/olmo)
