---
title: "Etched"
subtitle: "US AI chip startup designing specialized inference ASICs and rack-scale clusters"
canonical_url: https://mimirwiki.com/wiki/etched
language: en
page_class: entity
revision_sha256: 8d42bff6ac95a17df70b5540df4ae03b08de36c0a6ad3f1e10a496dfd66d4b23
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/etched.md
  txt: https://mimirwiki.com/wiki/etched.txt
  json: https://mimirwiki.com/wiki/etched.json
  jsonld: https://mimirwiki.com/wiki/etched.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/etched
  ja: https://mimirwiki.com/ja/wiki/etched
  zh: https://mimirwiki.com/zh/wiki/etched
  es: https://mimirwiki.com/es/wiki/etched
  de: https://mimirwiki.com/de/wiki/etched
  fr: https://mimirwiki.com/fr/wiki/etched
  pt: https://mimirwiki.com/pt/wiki/etched
  ru: https://mimirwiki.com/ru/wiki/etched
  it: https://mimirwiki.com/it/wiki/etched
  hi: https://mimirwiki.com/hi/wiki/etched
  ar: https://mimirwiki.com/ar/wiki/etched
---

> Canonical page: [https://mimirwiki.com/wiki/etched](https://mimirwiki.com/wiki/etched)

# Etched

> Etched is a US AI chip startup headquartered in San Jose, California, developing TSMC N4P inference silicon (Sohu) and rack-scale frontier inference clusters. Backed by Jane Street, Sequoia, and SK hynix across financings reaching a $21 billion valuation in August 2026, Etched drew attention on December 18, 2026, when OpenAI reported its models tuned a Kimi-K3 Gated MLA kernel on Etched hardware to 97% of roofline in 28 hours.

Etched is a San Jose-based AI semiconductor company founded in 2022 that designs specialized inference chips and rack-scale systems. It shipped its first rack to Jane Street and announced a $700 million round at a $21 billion valuation in August 2026. On December 18, 2026, OpenAI reported automated kernel optimization results on Etched hardware.

**Also known as:** Etched.ai, Sohu

## Key facts

- **Founded / HQ:** 2022 / San Jose, California [4]
- **First rack shipment:** 2026-08-18 (Jane Street) [4]
- **Latest disclosed valuation:** $21B ($700M round, Aug 2026) (as of 2026-08-18) [4]
- **Silicon node:** TSMC N4P (4nm) [5]
- **Dec 18 Kimi-K3 kernel result:** 97% of roofline in 28 hours (as of 2026-12-18) [1]

## Basic facts

- **Company:** Etched [5]
- **Founded:** 2022 [6]
- **Founders:** Gavin Uberti, Chris Zhu, Robert Wachen [7]
- **Headquarters:** 3155 Olsen Dr, San Jose, CA [4]
- **Product focus:** Frontier inference clusters & ASICs (Sohu) [5]
- **Process node:** TSMC N4P (4nm) [5]
- **Team size:** 400+ engineers (as of 2026-12-20) [5]
- **Valuation (Aug 2026):** $21 billion ($700M led by Jane Street) (as of 2026-08-18) [4]
- **Key customer / investor:** Jane Street, Sequoia, a16z, SK hynix [6]

## Etched background and inference hardware focus

Etched was founded in 2022 by Gavin Uberti, Chris Zhu, and Robert Wachen (joined by former Cypress Semiconductor CTO Mark Ross) and is headquartered at 3155 Olsen Drive in San Jose, California.[4][6][7] Its flagship ASIC, named Sohu, originally targeted transformer inference on TSMC's 4nm (`N4P`) process.[5][7]

In July 2026, co-founder and COO Robert Wachen told TechCrunch that Etched sells full rack-scale systems rather than standalone chips and that those systems run Mixture of Experts models such as DeepSeek and Qwen as well as non-transformer designs like Mamba.[6] On its official site, Etched reports returning A0 silicon from TSMC N4P earlier in 2026, employing more than 400 engineers from [NVIDIA](https://mimirwiki.com/wiki/nvidia), Google TPUs, Broadcom, [SK hynix](https://mimirwiki.com/wiki/sk-hynix), and TSMC, and validating rack-scale products to fulfill $1 billion in customer demand.[5]

## Etched funding rounds and first rack shipment

Etched scaled rapidly across several disclosed financing rounds between 2024 and 2026.[4][6][7]

| Date | Disclosed milestone | Amount / Valuation | Lead / notable investors |
| --- | --- | --- | --- |
| 2024-06-25 | Series A | $120M ($125.36M total raised) | Primary Venture Partners, Positive Sum [7] |
| 2025-12 | Later financing | $500M / $5B valuation | Reported by TechCrunch [6] |
| 2026-07-23 | Series C | $300M / $10.3B valuation | Sequoia (with a16z, SK hynix, Jane Street) [6] |
| 2026-08-18 | First rack shipped to Jane Street | $700M / $21B valuation | Jane Street (with Kleiner Perkins, Sequoia, a16z, Blackstone) [4] |

Separately, Etched's homepage also notes $800 million raised across four unannounced financings including a strategic investment from VentureTech Alliance.[5]

## Etched and OpenAI December 2026 kernel optimization results

On December 18, 2026, [OpenAI](https://mimirwiki.com/wiki/openai) and Etched announced a collaboration in which OpenAI models automatically wrote and tuned low-level inference kernels for Etched hardware using only documentation of Etched's architecture and programming model, which were absent from the models' training data.[1][2]

| Workload / kernel (Dec 18, 2026) | Reported result | Time / numerical accuracy |
| --- | --- | --- |
| Kimi-K3 Gated MLA kernel (from scratch) | 97% of roofline | 28 hours; >0.999 cosine similarity [1] |
| Kimi-K3 2.8T prefill throughput per chip | +14.21% vs. engineer-optimized | 30 hours; >0.999 cosine similarity [1] |
| [DeepSeek](https://mimirwiki.com/wiki/deepseek)-V3.1 671B decode | +27% (C=1), +49% (C=16), +116% (C=256) | KL divergence <= 0.015 [1] |
| Kimi KDA Decode kernel (C=8) | +21.25% vs. engineer baseline | Relative to engineer baseline [1] |

Roofline estimates the theoretical upper performance bound of a specific workload given a chip's compute and memory-bandwidth limits.[1][2] TokenPost noted that Moonshot AI's Kimi-K3 (released July 2026) has 2.8 trillion parameters, and emphasized that the 97% figure applies to one kernel, one model, and one chip architecture.[2]

## Etched experiment limits and unconfirmed items

The December 18, 2026 OpenAI-Etched disclosures report vendor-measured kernel optimizations on early first-generation hardware rather than full end-to-end model throughput benchmarks.[1][2] As of December 20, 2026, independent third-party reproduction, generalization to other operators beyond those reported, and mass-production commercial performance remain unconfirmed.[1][2][3]

## Frequently asked questions

### What does Etched make?

Etched designs specialized AI inference ASICs (originally named Sohu, built on TSMC N4P) and full rack-scale frontier inference clusters. Although early coverage focused on transformers, Etched says its systems also run Mixture of Experts models and non-transformer architectures like Mamba. [5][6][7]

### What did OpenAI and Etched announce on December 18, 2026?

OpenAI reported that its models read Etched's documentation (absent from training data) to write a Kimi-K3 Gated MLA kernel reaching 97% of roofline in 28 hours, boost Kimi-K3 2.8T prefill throughput by 14.21% in 30 hours, and accelerate DeepSeek-V3.1 671B decode by 27% to 116% depending on concurrency. [1][2]

### Does 97% of roofline mean full-model speed is 97% of peak?

No. Roofline is the theoretical ceiling for a specific operation given compute and memory-bandwidth limits. The reported 97% figure applies to one Gated MLA kernel for Kimi-K3 on Etched hardware, not end-to-end throughput for an entire model. [1][2]

### What is Etched's latest disclosed funding and shipment milestone?

On August 18, 2026, Etched announced it shipped its first rack to Jane Street and raised $700 million at a $21 billion valuation led by Jane Street, following a $300 million Series C at a $10.3 billion valuation reported in July 2026. [4][6]

## Quotable sentences

- Etched was founded in 2022 and is headquartered in San Jose, California, developing TSMC N4P inference chips and rack-scale clusters. [4][5][6]
- On August 18, 2026, Etched shipped its first rack to Jane Street and raised $700 million at a $21 billion valuation. [4]
- In July 2026, TechCrunch reported Etched closed a $300 million Series C led by Sequoia at a $10.3 billion valuation with SK hynix and Jane Street participating. [6]
- On December 18, 2026, OpenAI reported its models created a Kimi-K3 Gated MLA kernel for Etched hardware reaching 97% of roofline in 28 hours. [1][2]
- OpenAI reported a 14.21% prefill throughput increase on engineer-optimized Kimi-K3 2.8T in 30 hours and DeepSeek-V3.1 671B decode gains of 27% (C=1), 49% (C=16), and 116% (C=256). [1]
- The 97% roofline result applies to a single Gated MLA kernel experiment and does not establish independent reproduction or full-model production throughput. [1][2]

## Timeline

- 2022: Etched is founded to build specialized AI inference chips. [6][7]
- 2024-06-25: Etched closes a $120 million Series A to build its Sohu transformer ASIC on TSMC 4nm. [7]
- 2026-07-23: Etched closes a $300 million Series C at a $10.3 billion valuation led by Sequoia. [6]
- 2026-08-18: Etched ships its first rack to Jane Street and raises $700 million at a $21 billion valuation. [4]
- 2026-12-18: OpenAI and Etched report automated kernel optimization results reaching 97% of roofline on a Kimi-K3 Gated MLA kernel. [1][2]

## Sources

1. From better models to faster inference with Etched. OpenAI. published 2026-12-18. https://openai.com/index/faster-inference-with-etched/ (checked 2026-12-20; tier 3: official site)
2. OpenAI Says Models Tuned Kimi-K3 Kernel to 97% of Roofline. TokenPost. published 2026-12-18. https://www.tokenpost.com/news/technology/78607 (checked 2026-12-20; tier 2: academic or news)
3. OpenAI models tune an Etched chip kernel to 97% of peak in 28 hours. Dealroom News. published 2026-12-19. https://dealroom.co/news/183494-openai-models-tune-an-etched-chip-kernel-to-97-of-peak-in-28-hours/ (checked 2026-12-20; tier 2: academic or news)
4. From Zero to One. Etched. published 2026-08-18. https://www.etched.com/progress/from-zero-to-one (checked 2026-12-20; tier 3: official site)
5. Etched. Etched. https://www.etched.com/ (checked 2026-12-20; tier 3: official site)
6. AI chip startup Etched defies skeptics, hits $10.3B valuation from big-name investors. TechCrunch. published 2026-07-23. https://techcrunch.com/2026/07/23/ai-chip-startup-etched-defies-skeptics-hits-10-3b-valuation-from-big-name-investors/ (checked 2026-12-20; tier 2: academic or news)
7. Etched is building an AI chip that only runs one type of model. TechCrunch. published 2024-06-25. https://techcrunch.com/2024/06/25/etched-is-building-an-ai-chip-that-only-runs-transformer-models/ (checked 2026-12-20; tier 2: academic or news)

## Cite this page

Mimirwiki. "Etched." Version 8d42bff6, 2026-12-20. https://mimirwiki.com/wiki/etched
---

Canonical page: [https://mimirwiki.com/wiki/etched](https://mimirwiki.com/wiki/etched)
