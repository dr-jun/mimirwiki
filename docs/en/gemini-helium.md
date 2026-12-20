---
title: "Gemini Helium"
subtitle: "Google's lightweight multimodal Gemini model built for speed and high-volume workloads"
canonical_url: https://mimirwiki.com/wiki/gemini-helium
language: en
page_class: entity
revision_sha256: 5bddfa76dff39e50b9b6b7841f492a4f7c52ca8ad04d3c0fefe554775d99dce1
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/gemini-helium.md
  txt: https://mimirwiki.com/wiki/gemini-helium.txt
  json: https://mimirwiki.com/wiki/gemini-helium.json
  jsonld: https://mimirwiki.com/wiki/gemini-helium.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/gemini-helium
  ja: https://mimirwiki.com/ja/wiki/gemini-helium
  zh: https://mimirwiki.com/zh/wiki/gemini-helium
  es: https://mimirwiki.com/es/wiki/gemini-helium
  de: https://mimirwiki.com/de/wiki/gemini-helium
  fr: https://mimirwiki.com/fr/wiki/gemini-helium
  pt: https://mimirwiki.com/pt/wiki/gemini-helium
  ru: https://mimirwiki.com/ru/wiki/gemini-helium
  it: https://mimirwiki.com/it/wiki/gemini-helium
  hi: https://mimirwiki.com/hi/wiki/gemini-helium
  ar: https://mimirwiki.com/ar/wiki/gemini-helium
---

> Canonical page: [https://mimirwiki.com/wiki/gemini-helium](https://mimirwiki.com/wiki/gemini-helium)

# Gemini Helium

> Gemini Helium is Google's fast, lightweight Gemini model released on December 18, 2026, to succeed Gemini 4 Hydrogen across developer, enterprise, and consumer products. It handles text, image, audio, and video inputs with a 1 million-token context window, configurable thinking levels including minimal, and standard API pricing of $1.50 per million input tokens and $7.50 per million output tokens.

Gemini Helium is a lightweight multimodal AI model released by Google on December 18, 2026, for high-volume workloads. Adapted from Gemini 4 Hydrogen, it supports text, image, audio, and video inputs across a 1 million-token context window. API pricing is $1.50 per million input tokens and $7.50 per million output tokens.

**Also known as:** gemini-helium, Helium

## Key facts

- **Release date:** 2026-12-18 (GA) [7]
- **API model ID:** gemini-helium [7]
- **Standard API pricing:** $1.50 input / $7.50 output per 1M tokens (as of 2026-12-18) [1]
- **Context window:** 1,048,576 tokens (128K default sync output) [2]
- **Knowledge cutoff:** March 2026 [2]

## Basic facts

- **Developer:** Google (Google DeepMind) [2]
- **Model ID:** gemini-helium [7]
- **Launch stage:** General availability (GA) (as of 2026-12-18) [7]
- **Release date:** December 18, 2026 [1]
- **Predecessor:** Gemini 4 Hydrogen [2]
- **Input modalities:** Text, image, audio, video [7]
- **Output modality:** Text [7]
- **Unified context window:** 1,048,576 tokens [7]
- **Thinking levels:** minimal, low, medium, high, xhigh [4]
- **Knowledge cutoff:** March 2026 [2]
- **API price (input/output):** $1.50 / $7.50 per 1M tokens (as of 2026-12-18) [1]

## Gemini Helium overview and naming shift

Gemini Helium is a fast, cost-efficient model introduced by Google on December 18, 2026, for high-volume tasks, parallel subagent workflows, and everyday assistance.[1] According to the Google DeepMind model card, Gemini Helium is adapted from Gemini 4 Hydrogen (also referred to as Gemini Hydrogen), inheriting its core model dependencies, training foundation, and acceptable-use framework.[2]

Ars Technica reported that Google dropped version numbering with Gemini Helium, replacing the month-old Gemini 4 Hydrogen across its ecosystem while keeping Hydrogen available during the transition.[4] A Google spokesperson told Ars Technica that removing generation numbers makes it easier for developers and users to choose models without tracking version sequences.[4] In Google Cloud documentation, Gemini Helium is listed alongside other element-named core models such as Neon, Hydrogen, Carbon, and Argon.[6]

## Gemini Helium specifications, pricing, and availability

Gemini Helium accepts text, image, audio, and video inputs and produces text outputs under the API model identifier `gemini-helium`.[7] The Google DeepMind model card lists a unified 1 million-token context window with up to 128K default synchronous output tokens and up to 1 million tokens via background long decode.[2] Google Cloud specifies a 1,048,576-token context and maximum output limit, along with support for implicit context caching, RAG Engine, function calling, structured output, code execution, URL context, computer use, and search grounding via Google Search, Google Maps, Agent Search, Parallel Web Search, Exa Web Search, and Web Grounding for Enterprise.[7] Model tuning and the Gemini Live API are not supported on `gemini-helium`.[7]

Google prices Gemini Helium at $1.50 per million input tokens and $7.50 per million output tokens, matching Gemini 4 Hydrogen's rate.[1][4] Developer feedback prompted Google to restore a `minimal` thinking level alongside `low`, `medium`, `high`, and `xhigh` for latency-sensitive routing and budget control.[1][4]

| Surface | Rollout status as of 2026-12-18 | Access notes |
| --- | --- | --- |
| Gemini API and Google AI Studio | Available | Uses model ID `gemini-helium`; `minimal` thinking restored [1][7] |
| Google Antigravity | Available | Built for parallel subagent execution under larger models [1] |
| Gemini platform / Enterprise plans | GA in global location | Verified enterprise customers in select regions; admin console toggle [5][7] |
| Gemini app | Available | Free users receive Helium via automatic model selection [1][4] |
| AI Mode in Google Search | Available | Google AI Pro and Ultra subscribers [1] |

## Gemini Helium benchmarks and safety evaluations

At its default thinking level, Google reports that Gemini Helium matches Gemini Hydrogen's top intelligence score while using over 40% fewer output tokens.[1] In Google's internal live coding tests, Gemini Helium lowered estimated costs by 20% to 30% at `medium` thinking, ran coding turns up to twice as fast at `xhigh`, cut repeat file reads by 54%, and saw 40% fewer developer cancellations or reverts.[1]

| Benchmark (December 2026) | Gemini Helium | Gemini Hydrogen | GPT-6.1 Terra | Claude Sonnet 5.5 |
| --- | --- | --- | --- | --- |
| AA Index v5.1 | 55 | 50 | 47 | 52 |
| SWE-sweep (mini-SWE) | 9.1% | 5.3% | 6.2% | 6.1% |
| SWE-sweep (Antigravity CLI) | 18.9% | 13.5% | N/A | N/A |
| Terminal-Bench 4.1 | 60.0% | 59.7% | 53.3% | 63.9% |
| Agents' Last Exam v1.1 (ALE Claw) | 74.3% | 67.3% | 65.0% | 68.8% |
| AutomationBench v1.5 (Pass^5) | 52.0% | 44.0% | 24.0% | 35.0% |
| GraphWalks (256k to 1M, BFS F1) | 86.8% | 58.5% | 76.0% | 77.9% |
| Terminal-Bench Science | 61.0% | 52.9% | 58.3% | 59.9% |
| HLE-Diamond | 64.7% | 58.8% | 47.3% | 53.3% |

All figures in the table come from Google DeepMind's model card as of December 2026; dashes in the original table are shown as N/A.[2] On Arena's Code Arena: WebDev leaderboard, Google reports a 56-point gain over Hydrogen (1,755 vs. 1,699), and on TrustyWebBench v1.8 a score of 7.5% versus 1.5% for Hydrogen.[1] For safety, Google reports that Gemini Helium cut successful biological red-teaming attacks by roughly three times on Gray Swan's evaluation and allowed 1.3% of attacks to succeed on Gray Swan's Indirect Prompt Injection Benchmark 2.0, compared with 3.7% for Hydrogen.[1] In internal evaluations, Google recorded coding shortcuts on 1.2% of tasks (versus 3.2% for Hydrogen) and misaligned actions in fewer than 1 in 1,000 multi-step agent runs.[1]

## Gemini Helium limitations and unconfirmed details

The Google DeepMind model card notes that Gemini Helium has a March 2026 knowledge cutoff and may still exhibit hallucinations, occasional slowness or timeouts, and higher token usage at elevated thinking levels.[2] Google states that jailbreak resistance work remains ongoing, and enterprise access on Google Cloud is subject to Google Frontier Models terms and region-dependent availability.[2][5][7]

All speed, coding cost savings (20% to 30%), token-reduction claims (over 40%), and benchmark figures published on December 18, 2026, originate from Google and Google DeepMind.[1][2] Independent third-party verification of real-world coding cost reductions, latency under sustained production traffic, and completion dates for regional and Google Workspace rollouts has not been confirmed as of December 19, 2026.[1][4][5]

## Frequently asked questions

### What is Gemini Helium?

Gemini Helium is Google's lightweight multimodal AI model released on December 18, 2026, for fast, high-volume tasks, coding, and parallel subagent workflows. It succeeds Gemini 4 Hydrogen under Google's element-based naming without version numbers. [1][2][4]

### How much does the Gemini Helium API cost?

As of December 18, 2026, Google prices the Gemini Helium API at $1.50 per million input tokens and $7.50 per million output tokens, the same standard rate as Gemini 4 Hydrogen. Developers can adjust thinking levels from minimal through xhigh to balance latency and spend. [1][4]

### What inputs and context window does Gemini Helium support?

Gemini Helium accepts text, image, audio, and video inputs and outputs text. It provides a unified 1,048,576-token context window, supporting up to 128K default synchronous output tokens and up to 1 million output tokens via background long decode. [2][7]

### Does Gemini Helium support fine-tuning or the Gemini Live API?

No. According to Google Cloud's model specification page, neither model tuning nor the Gemini Live API is supported for gemini-helium as of December 18, 2026. [7]

## Quotable sentences

- Google released Gemini Helium into general availability on December 18, 2026, under model ID gemini-helium. [1][7]
- Gemini Helium is adapted from Gemini 4 Hydrogen and drops version numbering from the model name. [2][4]
- Standard Gemini Helium API pricing as of December 18, 2026, is $1.50 per million input tokens and $7.50 per million output tokens. [1][4]
- Gemini Helium supports text, image, audio, and video inputs with a 1,048,576-token unified context window and a March 2026 knowledge cutoff. [2][7]
- Google reports a 55 score on Artificial Analysis Intelligence Index v5.1 and 52.0% on AutomationBench v1.5 for Gemini Helium. [1][2]
- Google reports a 1.3% attack success rate on Gray Swan's Indirect Prompt Injection Benchmark 2.0, versus 3.7% for Gemini Hydrogen. [1]

## Timeline

- 2026-03: Knowledge cutoff date recorded in the Gemini Helium model card. [2]
- 2026-12-18: Google announces and rolls out Gemini Helium across Gemini API, AI Studio, Antigravity, Google Cloud Enterprise, the Gemini app, and AI Mode in Search. [1][5][7]

## Sources

1. Gemini Helium: fast AI for high-volume workloads. Google. published 2026-12-18. https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ (checked 2026-12-19; tier 3: official site)
2. Gemini Helium - Model Card. Google DeepMind. published 2026-12-18. https://deepmind.google/models/model-cards/gemini-helium/ (checked 2026-12-19; tier 3: official site)
3. Developer's guide to Gemini Helium. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium (checked 2026-12-19; tier 3: official site)
4. Gemini Helium is available today, replacing the month-old Gemini 4 Hydrogen. Ars Technica. published 2026-12-18. https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/ (checked 2026-12-19; tier 2: academic or news)
5. Enterprise, Enterprise Plus, and Pay-as-you-go plans release notes. Google Cloud Documentation. published 2026-12-18. https://docs.cloud.google.com/gemini-enterprise/client/enterprise/release-notes (checked 2026-12-19; tier 3: official site)
6. Google models | Gemini platform. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/google-models?hl=en (checked 2026-12-19; tier 3: official site)
7. Gemini Helium | Gemini platform. Google Cloud Documentation. published 2026-12-18. https://docs.cloud.google.com/gemini/platform/models/gemini/helium?hl=en (checked 2026-12-19; tier 3: official site)

## Cite this page

Mimirwiki. "Gemini Helium." Version 5bddfa76, 2026-12-19. https://mimirwiki.com/wiki/gemini-helium
---

Canonical page: [https://mimirwiki.com/wiki/gemini-helium](https://mimirwiki.com/wiki/gemini-helium)
