---
title: "AI inference energy and water use"
subtitle: "Electricity and water consumed when running a trained AI model on user prompts"
canonical_url: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use
language: en
page_class: concept
revision_sha256: aa09a6132dc82fea170d8ea58a3a62183ce30ae7f55514ed667455e4b1b63d12
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use.md
  txt: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use.txt
  json: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use.json
  jsonld: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use
  ja: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use
  zh: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use
  es: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use
  de: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use
  fr: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use
  pt: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use
  ru: https://mimirwiki.com/ru/wiki/ai-inference-energy-and-water-use
  it: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use
  hi: https://mimirwiki.com/hi/wiki/ai-inference-energy-and-water-use
  ar: https://mimirwiki.com/ar/wiki/ai-inference-energy-and-water-use
---

> Canonical page: [https://mimirwiki.com/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/wiki/ai-inference-energy-and-water-use)

# AI inference energy and water use

> AI inference energy and water use measures the electricity and water needed to run a trained AI model on user requests. In a technical report dated 2026-12-09 analyzing a 0.1% sample of July 2026 ChatGPT and Codex requests with facility data from three cloud providers, OpenAI estimated per-request electricity at 0.33 Wh median (2.9 Wh mean), direct facility water at 0.002 mL median (0.97 mL mean), and indirect power-generation water at 0.91 mL median (11 mL mean). Because usage is skewed toward heavy tasks, median and mean answer different questions, and cross-company comparisons require matching measurement boundaries.

AI inference energy and water use refers to the electricity and water consumed when a trained AI model processes a user input and computes an output. Compute demand varies widely by task, so a short query and a long coding session consume different resources even though each counts as one request.

**Also known as:** AI inference energy consumption, AI inference water footprint

## Key facts

- **Electricity per request:** 0.33 Wh median / 2.9 Wh mean (OpenAI Jul 2026 est.) (as of 2026-12-09) [2]
- **Direct water per request:** 0.002 mL median / 0.97 mL mean (facility) (as of 2026-12-09) [2]
- **Indirect water per request:** 0.91 mL median / 11 mL mean (U.S. power est.) (as of 2026-12-09) [2]
- **Sample basis:** 0.1% of July 2026 ChatGPT & Codex requests (as of 2026-12-09) [2]

## Basic facts

- **Category:** AI infrastructure & sustainability metric [1]
- **Scope:** Operational model inference (runtime) [2]
- **OpenAI report date:** 2026-12-09 [2]
- **Electricity (median / mean):** 0.33 Wh / 2.9 Wh per request (as of 2026-12-09) [2]
- **Direct water (median / mean):** 0.002 mL / 0.97 mL per request (as of 2026-12-09) [2]
- **Indirect water (median / mean):** 0.91 mL / 11 mL per request (as of 2026-12-09) [2]
- **Facility data coverage:** 3 cloud providers (>25% of OpenAI inference) (as of 2026-12-09) [2]

## AI inference energy and water use definition

AI inference energy and water use describes the electricity and water required during the inference stage, when an already trained AI model receives a user prompt and computes a response.[1][2] Even though two interactions each count as a single request, a brief text lookup and a long-running coding workflow require very different amounts of computation.[1][3]

Water consumption in data centers is typically separated into direct water used on site for facility cooling and indirect water associated with generating the electricity that powers the servers.[1][6] According to U.S. Department of Energy guidance on federal data centers, the choice of cooling architecture significantly changes how much direct water a facility consumes.[6]

## OpenAI July 2026 per-request estimates

In a technical report and explainer dated 2026-12-09, OpenAI published per-request energy and water estimates for July 2026 ChatGPT and Codex usage.[1][2] According to Table 1 on page 11 of the report, electricity use was estimated at a median of 0.33 Wh and a mean of 2.9 Wh per request, while direct facility water consumption was estimated at a median of 0.002 mL and a mean of 0.97 mL per request.[2]

Indirect water consumption from electricity generation was estimated separately using U.S. power-sector data, yielding a median of 0.91 mL and a mean of 11 mL per request.[2] Because the distribution of compute across requests is heavily skewed by intensive workloads, the median reflects a typical light prompt whereas the mean captures the upward pull of heavy requests, meaning the two statistics answer different questions.[1][3]

## Measurement methodology and comparison boundaries

OpenAI's researchers analyzed a 0.1% sample of July 2026 ChatGPT and Codex requests and combined those telemetry records with facility data from three cloud providers representing more than one-quarter of OpenAI's inference capacity.[2] The figures focus on operational inference and do not include API traffic or full lifecycle impacts such as hardware manufacturing and data center construction, while pre-training estimates are treated separately in the report.[2]

External methodology commentary from Watershed and earlier inference measurement research published by Google researchers (arXiv:2508.15734, August 2025) highlight that provider statistics cannot be compared directly without aligning system boundaries.[4][5] Key boundary differences include which request types are sampled, how idle server capacity is allocated, which cooling systems are used, and whether indirect power-generation water is counted.[4][5][6]

## Unverified scope and open questions

As of 2026-12-11, several aggregate and verification questions remain outside public disclosure. OpenAI's report does not disclose company-wide total electricity or water consumption, a point also noted in independent reporting by WIRED.[2][3]

In addition, how representative the July 2026 ChatGPT and Codex sample is for other time periods or other AI products, and whether independent researchers can reproduce the figures from raw operational data, remain unverified.[2][4]

## Frequently asked questions

### Why are the median and mean values so different for AI inference energy and water use?

Request workloads are heavily skewed: most prompts are short and lightweight, while complex coding or reasoning tasks require far more compute. The median represents a typical request, whereas the mean is pulled upward by compute-intensive requests. [1][2][3]

### What is the difference between direct and indirect water use in AI inference?

Direct water is consumed on site at the data center facility, primarily for cooling systems. Indirect water is consumed off site during electricity generation that supplies power to the data center. [1][2][6]

### What does OpenAI's December 2026 inference report exclude?

The per-request estimates cover operational inference for a 0.1% sample of July 2026 ChatGPT and Codex requests. They exclude API traffic, hardware manufacturing, and facility construction, and pre-training is handled separately. [2]

### Can per-request figures from different AI companies be compared directly?

Not without checking measurement boundaries. Comparisons depend on request types, whether idle capacity is included, local cooling technology, and whether indirect water from power generation is counted. [4][5][6]

## Quotable sentences

- OpenAI's 2026-12-09 report (p. 11, Table 1) estimated July 2026 ChatGPT and Codex per-request electricity at 0.33 Wh median and 2.9 Wh mean. [1][2]
- The same report estimated direct facility water use at 0.002 mL median and 0.97 mL mean per request, and indirect power-generation water (using U.S. data) at 0.91 mL median and 11 mL mean. [1][2]
- OpenAI based its analysis on a 0.1% sample of July 2026 requests combined with facility data from three cloud providers representing over one-quarter of its inference capacity. [2]
- The OpenAI per-request estimates cover operational inference only and exclude API traffic, hardware manufacturing, and facility construction, while pre-training is addressed separately. [2]
- Cross-company comparisons of AI inference energy and water metrics require aligning boundaries such as request mix, idle capacity, cooling systems, and indirect power-generation water. [4][5][6]

## Timeline

- 2025-08-21: Google researchers publish arXiv:2508.15734 detailing a measurement methodology and scope for production AI inference energy and water use. [5]
- 2026-12-09: OpenAI publishes its explainer and technical report 'Inference Water and Energy Use' estimating July 2026 ChatGPT and Codex per-request consumption; WIRED and Watershed publish independent coverage and methodology analysis. [1][2][3][4]

## Sources

1. How much water and electricity does AI use?. OpenAI. published 2026-12-09. https://openai.com/index/how-much-water-and-electricity-does-ai-use/ (checked 2026-12-11; tier 3: official site)
2. Inference Water and Energy Use. OpenAI. published 2026-12-09. https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf (checked 2026-12-11; tier 3: official site)
3. OpenAI power users water and energy use report. WIRED. published 2026-12-09. https://www.wired.com/story/openai-power-users-water-and-energy-use/ (checked 2026-12-11; tier 2: academic or news)
4. Methodology analysis of OpenAI emissions and inference metrics. Watershed. published 2026-12-09. https://watershed.com/blog/openai-emissions (checked 2026-12-11; tier 2: academic or news)
5. Measuring the environmental impact of delivering AI at Google scale (arXiv:2508.15734). Google Researchers / arXiv. published 2025-08-21. https://arxiv.org/abs/2508.15734 (checked 2026-12-11; tier 2: academic or news)
6. Cooling Water Efficiency Opportunities for Federal Data Centers. U.S. Department of Energy. https://www.energy.gov/cmei/femp/cooling-water-efficiency-opportunities-federal-data-centers (checked 2026-12-11; tier 1: government or public registry)

## Cite this page

Mimirwiki. "AI inference energy and water use." Version aa09a613, 2026-12-11. https://mimirwiki.com/wiki/ai-inference-energy-and-water-use
---

Canonical page: [https://mimirwiki.com/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/wiki/ai-inference-energy-and-water-use)
