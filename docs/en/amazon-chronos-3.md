---
title: "Amazon Chronos-3"
subtitle: "Amazon's Apache 2.0 probabilistic time series foundation model family"
canonical_url: https://mimirwiki.com/wiki/amazon-chronos-3
language: en
page_class: entity
revision_sha256: e503ee2bbed15dfe8b7a4bd5588ebe21a1019aca7a0159df93e38310b4d6d528
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/amazon-chronos-3.md
  txt: https://mimirwiki.com/wiki/amazon-chronos-3.txt
  json: https://mimirwiki.com/wiki/amazon-chronos-3.json
  jsonld: https://mimirwiki.com/wiki/amazon-chronos-3.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/amazon-chronos-3
  ja: https://mimirwiki.com/ja/wiki/amazon-chronos-3
  zh: https://mimirwiki.com/zh/wiki/amazon-chronos-3
  es: https://mimirwiki.com/es/wiki/amazon-chronos-3
  de: https://mimirwiki.com/de/wiki/amazon-chronos-3
  fr: https://mimirwiki.com/fr/wiki/amazon-chronos-3
  pt: https://mimirwiki.com/pt/wiki/amazon-chronos-3
  ru: https://mimirwiki.com/ru/wiki/amazon-chronos-3
  it: https://mimirwiki.com/it/wiki/amazon-chronos-3
  hi: https://mimirwiki.com/hi/wiki/amazon-chronos-3
  ar: https://mimirwiki.com/ar/wiki/amazon-chronos-3
---

> Canonical page: [https://mimirwiki.com/wiki/amazon-chronos-3](https://mimirwiki.com/wiki/amazon-chronos-3)

# Amazon Chronos-3

> Available in five sizes from chronos-3-tiny (25M) to chronos-3-large (1.5B), Chronos-3 performs zero-shot univariate, multivariate, and covariate-informed forecasting. Compared with Chronos-2, it expands maximum context length from 8,192 to 32,768 steps and quantile output from 21 to 103 levels (0.001 to 0.999). It adds natural-language steering via a separate LLM that converts event descriptions into structured text, plus direct aggregate distribution forecasts (sum, max, min). The blog, GitHub v3.0.0 tag, PyPI 3.0.0, and Hugging Face cards are dated December 4, 2026, while the README News entry is dated December 6, 2026.

Amazon Chronos-3 is an open-weight probabilistic time series foundation model (TSFM) family released by Amazon Science in December 2026 under the Apache 2.0 license.

**Also known as:** Chronos-3, amazon/chronos-3-base, amazon/chronos-3-large

## Key facts

- **Developer:** Amazon Science [1]
- **Release Date:** Dec 4, 2026 (README News Dec 6) [2]
- **License:** Apache 2.0 [2]
- **Model Sizes:** 5 sizes (25M, 46M, 156M, 473M, 1.5B) [2]
- **Max Context:** 32,768 steps [5]
- **Quantile Levels:** 103 levels (0.001 to 0.999) [1]

## Basic facts

- **Developer:** Amazon Science [1]
- **Initial Release:** December 4, 2026 (v3.0.0) [3]
- **Predecessor:** Chronos (2024), Chronos-2 [7]
- **Model Sizes:** tiny (25M) to large (1.5B) [2]
- **Context Length:** Up to 32,768 steps [5]
- **Quantiles:** 103 levels (0.001 to 0.999) [1]
- **License:** Apache 2.0 [2]

## Overview and Release Dates

Building on the original Chronos time series framework introduced on arXiv in March 2024 (arXiv:2403.07815) and its successor Chronos-2, Amazon Science released Chronos-3 as an Apache 2.0 open-weight model family.[1][7] The Amazon Science announcement blog, the `chronos-forecasting` GitHub `v3.0.0` release tag, PyPI package `3.0.0`, and Hugging Face model cards are dated December 4, 2026, while the GitHub repository's README News section carries a December 6, 2026 date.[1][2][3][4][5][6]

## Model Lineup and Expanded Specifications

Chronos-3 ships in five parameter scales to cover edge through data-center deployment: `chronos-3-tiny` (25M parameters, 49.5 MB), `chronos-3-mini` (46M, 92.9 MB), `chronos-3-small` (156M, 311 MB), `chronos-3-base` (473M, 947 MB), and `chronos-3-large` (1.5B, 3.02 GB).[2][5][6] The models support zero-shot univariate, multivariate, and covariate-informed probabilistic forecasting. Relative to Chronos-2, Chronos-3 quadruples the maximum context window from 8,192 to 32,768 time steps and expands probabilistic output granularity from 21 quantiles to 103 quantile levels spanning 0.001 to 0.999.[1][2][5]

## Natural-Language Steering and Aggregate Forecasts

Chronos-3 introduces two major functional additions. First, natural-language steering allows practitioners to incorporate qualitative context such as holidays, promotions, or supply disruptions; in Amazon's pipeline, a separate large language model converts free-form event descriptions into structured text representations that Chronos-3 consumes alongside numerical history.[1][2]

Second, direct aggregate forecasts enable the model to predict probability distributions over summary statistics such as horizon sum, maximum, or minimum directly, rather than requiring post-hoc Monte Carlo aggregation over step-by-step samples.[1][2][5]

## Current Limitations and Open Questions

At launch, Amazon's documentation lists fine-tuning support for Chronos-3 as 'coming soon,' leaving zero-shot inference as the primary supported workflow in `chronos-forecasting` v3.0.0.[2][3] Because natural-language steering relies on an external LLM to structure domain notes before passing them to Chronos-3, real-world production accuracy, end-to-end latency and cost, sensitivity to LLM conversion errors, and the exact timeline for fine-tuning support remain unconfirmed as of December 7, 2026.[1][2]

## Frequently asked questions

### How does natural-language steering work in Chronos-3?

A separate LLM translates free-form descriptions of events such as holidays or promotions into structured text, which Chronos-3 then processes alongside the numeric time series to adjust its probabilistic forecast. [1][2]

### Can Chronos-3 be fine-tuned in version 3.0.0?

Not yet. Amazon's launch documentation lists fine-tuning support as coming soon, so version 3.0.0 focuses on zero-shot univariate, multivariate, and covariate-informed forecasting. [2][3]

### What model sizes are included in the Chronos-3 family?

Chronos-3 is available in five Apache 2.0 checkpoints: tiny (25M, 49.5 MB), mini (46M, 92.9 MB), small (156M, 311 MB), base (473M, 947 MB), and large (1.5B, 3.02 GB). [2][5][6]

### How does Chronos-3 improve on Chronos-2?

Chronos-3 expands maximum context length from 8,192 to 32,768 steps, increases quantile resolution from 21 to 103 levels (0.001 to 0.999), and adds natural-language steering and direct aggregate forecasts. [1][2][5]

## Quotable sentences

- Amazon Chronos-3 is released under Apache 2.0 in five sizes: tiny (25M), mini (46M), small (156M), base (473M), and large (1.5B). [2][5][6]
- Chronos-3 expands maximum context length to 32,768 steps (from 8,192 in Chronos-2) and outputs 103 quantile levels from 0.001 to 0.999 (from 21 in Chronos-2). [1][2][5]
- Chronos-3 adds natural-language steering using an external LLM to convert event descriptions into structured text, as well as direct aggregate forecasts (sum, max, min). [1][2]
- Production accuracy under external LLM conversion errors, end-to-end serving cost, and the release date for Chronos-3 fine-tuning remain unconfirmed as of December 7, 2026. [1][2]

## Timeline

- 2024-03-12: Amazon researchers publish the original Chronos paper (arXiv:2403.07815) on pretrained language-model architectures for time series forecasting. [7]
- 2026-12-04: Amazon Science publishes the Chronos-3 blog post, GitHub release v3.0.0, PyPI package 3.0.0, and five Apache 2.0 model checkpoints on Hugging Face. [1][3][4][5][6]
- 2026-12-06: The chronos-forecasting GitHub README News section posts the Chronos-3 release announcement entry. [2]

## Sources

1. Introducing Chronos-3: Steering forecasts with natural language. Amazon Science. published 2026-12-04. https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language (checked 2026-12-07; tier 3: official site)
2. amazon-science/chronos-forecasting GitHub Repository. Amazon Science (GitHub). published 2026-12-06. https://github.com/amazon-science/chronos-forecasting (checked 2026-12-07; tier 3: official site)
3. chronos-forecasting Release v3.0.0. Amazon Science (GitHub). published 2026-12-04. https://github.com/amazon-science/chronos-forecasting/releases/tag/v3.0.0 (checked 2026-12-07; tier 3: official site)
4. chronos-forecasting 3.0.0 on PyPI. Python Package Index (PyPI). published 2026-12-04. https://pypi.org/project/chronos-forecasting/ (checked 2026-12-07; tier 2: academic or news)
5. amazon/chronos-3-base Model Card. Amazon (Hugging Face). published 2026-12-04. https://huggingface.co/amazon/chronos-3-base (checked 2026-12-07; tier 3: official site)
6. amazon/chronos-3-large Model Card. Amazon (Hugging Face). published 2026-12-04. https://huggingface.co/amazon/chronos-3-large (checked 2026-12-07; tier 3: official site)
7. Chronos: Learning the Language of Time Series (arXiv:2403.07815). arXiv. published 2024-03-12. https://arxiv.org/abs/2403.07815 (checked 2026-12-07; tier 2: academic or news)

## Cite this page

Mimirwiki. "Amazon Chronos-3." Version e503ee2b, 2026-12-07. https://mimirwiki.com/wiki/amazon-chronos-3
---

Canonical page: [https://mimirwiki.com/wiki/amazon-chronos-3](https://mimirwiki.com/wiki/amazon-chronos-3)
