---
title: "Upstage Solar Mini 4.5"
subtitle: "Upstage's 34B-total, 3B-active MoE language model (GA December 3, 2026)"
canonical_url: https://mimirwiki.com/wiki/upstage-solar-mini-4-5
language: en
page_class: entity
revision_sha256: 39055c42c022dc60590d2fb6b476fc0509699647c9202a9f1ac58b47c51f1c32
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/upstage-solar-mini-4-5.md
  txt: https://mimirwiki.com/wiki/upstage-solar-mini-4-5.txt
  json: https://mimirwiki.com/wiki/upstage-solar-mini-4-5.json
  jsonld: https://mimirwiki.com/wiki/upstage-solar-mini-4-5.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5
  ja: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5
  zh: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5
  es: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5
  de: https://mimirwiki.com/de/wiki/upstage-solar-mini-4-5
  fr: https://mimirwiki.com/fr/wiki/upstage-solar-mini-4-5
  pt: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5
  ru: https://mimirwiki.com/ru/wiki/upstage-solar-mini-4-5
  it: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5
  hi: https://mimirwiki.com/hi/wiki/upstage-solar-mini-4-5
  ar: https://mimirwiki.com/ar/wiki/upstage-solar-mini-4-5
---

> Canonical page: [https://mimirwiki.com/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/wiki/upstage-solar-mini-4-5)

# Upstage Solar Mini 4.5

> Following its November 23, 2026 preview (then listed as 35B/3B), Upstage launched Solar Mini 4.5 GA on December 3, 2026, with documented specifications of 34B total and 3B active parameters, a 512K context window (524K on OpenRouter), 128K max output, an August 2026 cutoff, and EN/KO/JA support. Requests to solar-mini-4-5-preview and solar-mini-4 auto-route to solar-mini-4-5-261203, while pinned solar-mini-4-260922 remains callable until December 30, 2026 (KST). A 90% launch discount ($0.01 in / $0.04 out per 1M tokens) runs through December 15, 2026 (UTC).

Upstage Solar Mini 4.5 (solar-mini-4-5-261203) is a 34B-total, 3B-active Mixture-of-Experts language model released into general availability by Upstage on December 3, 2026.

**Also known as:** Solar Mini 4.5, solar-mini-4-5, solar-mini-4-5-261203, solar-mini-4-5-preview

## Key facts

- **Developer:** Upstage [1]
- **GA Release Date:** December 3, 2026 (preview Nov 23) [3]
- **Parameters (GA):** 34B total / 3B active MoE [2]
- **Context / Output:** 512K (524K OpenRouter) / 128K out [2]
- **Promo Pricing:** $0.01 in / $0.04 out (to Dec 15 UTC) [1]
- **List Pricing:** $0.10 in / $0.40 out / $0.01 cached [2]

## Basic facts

- **Developer:** Upstage [1]
- **Preview Release:** November 23, 2026 [3]
- **GA Release:** December 3, 2026 (solar-mini-4-5-261203) [3]
- **Parameters:** 34B total / 3B active (preview listed 35B) [2]
- **Context Window:** 512K tokens (524K on OpenRouter) [5]
- **Languages:** English, Korean, Japanese [2]
- **Knowledge Cutoff:** August 2026 [2]

## Transition from Preview to General Availability

Upstage initially unveiled Solar Mini 4.5 as `solar-mini-4-5-preview` on November 23, 2026, when preview materials described a 35B-total, 3B-active MoE model.[1][3] On December 3, 2026, Upstage promoted the model to general availability under the versioned identifier `solar-mini-4-5-261203` and alias `solar-mini-4-5`.[2][3]

Official GA documentation specifies 34 billion total parameters with 3 billion active parameters per token, a 512K-token context window (listed as 524K on OpenRouter), a 128K maximum output length, an August 2026 knowledge cutoff, and support for English, Korean, and Japanese.[2][5] Upstage states that the model fits on a single NVIDIA A100 80GB GPU in FP8 precision.[1]

## API Routing, Reasoning Controls, and Deprecations

With the GA launch, Upstage deprecated `solar-mini-4-5-preview` and configured both `solar-mini-4-5-preview` and the legacy `solar-mini-4` alias to route automatically to `solar-mini-4-5-261203`.[3] Customers requiring the previous snapshot can still call the pinned identifier `solar-mini-4-260922` directly until its full deprecation on December 30, 2026 (KST).[3] In the chat and reasoning APIs, Upstage restored support for `reasoning_effort='minimal'` alongside `'none'` to disable extended reasoning, and documented structured tool-calling support.[4][6][7]

## Pricing and Launch Promotion

Standard list pricing for Solar Mini 4.5 is $0.10 per million input tokens, $0.40 per million output tokens, and $0.01 per million cached input tokens.[2] To mark the GA release, Upstage and OpenRouter are offering a 90% promotional discount through December 15, 2026 (UTC), reducing rates to $0.01 per million input tokens, $0.04 per million output tokens, and $0.001 per million cached input tokens.[1][2][5]

## Reported Benchmarks and Pending Disclosures

In its December 3, 2026 GA blog post, Upstage reported a Terminal-Bench 2.1 score of 82.4 and noted that the earlier preview ranked first among models with 100B or fewer parameters on Artificial Analysis Intelligence Index v5.0.1.[1] However, Upstage stated that final GA benchmark scores and a detailed architecture breakdown are scheduled for release on December 8, 2026.[1] As of December 7, 2026, those final GA benchmark tables and full architectural details remain unpublished and unconfirmed.

## Frequently asked questions

### Why does GA documentation list 34B parameters when the preview listed 35B?

Upstage's November 23 preview materials described the model as 35B total / 3B active, whereas the December 3 GA documentation specifies 34B total / 3B active parameters for solar-mini-4-5-261203. [1][2]

### What happens to existing API calls using solar-mini-4 or solar-mini-4-5-preview?

Both aliases automatically route to solar-mini-4-5-261203. Applications that still need the older model must explicitly call solar-mini-4-260922, which remains available until December 30, 2026 (KST). [3]

### How long does the 90% launch discount for Solar Mini 4.5 last?

The 90% discount ($0.01 input, $0.04 output, and $0.001 cached input per million tokens) runs through December 15, 2026 (UTC) on Upstage Console and OpenRouter, after which standard list pricing applies. [1][2][5]

### Are the final GA benchmarks for Solar Mini 4.5 published yet?

Upstage shared a Terminal-Bench 2.1 score of 82.4 at launch, while full GA benchmark scores and a detailed architecture breakdown are scheduled for release on December 8, 2026. [1]

## Quotable sentences

- Upstage released Solar Mini 4.5 into general availability on December 3, 2026 as solar-mini-4-5-261203 with 34B total and 3B active parameters (updated from the preview's 35B figure). [1][2][3]
- Both solar-mini-4-5-preview and the solar-mini-4 alias auto-route to solar-mini-4-5-261203, while pinned solar-mini-4-260922 remains callable until December 30, 2026 (KST). [3]
- Upstage Console and OpenRouter offer a 90% promotional discount ($0.01 input / $0.04 output / $0.001 cached per 1M tokens) through December 15, 2026 (UTC). [1][2][5]
- Final GA benchmark scores and full architecture details scheduled by Upstage for December 8, 2026 remain unconfirmed as of December 7, 2026. [1]

## Timeline

- 2026-11-23: Upstage launches solar-mini-4-5-preview (then listed as 35B total / 3B active MoE). [1][3]
- 2026-12-03: Upstage releases Solar Mini 4.5 GA (solar-mini-4-5-261203) at 34B/3B with 512K context, auto-routing preview and solar-mini-4 aliases, and a 90% discount through December 15 (UTC). [1][2][3][5]
- 2026-12-30: Scheduled full deprecation date (KST) for the pinned legacy snapshot solar-mini-4-260922. [3]

## Sources

1. Solar Mini 4.5 Official Release Blog. Upstage. published 2026-12-03. https://www.upstage.ai/blog/en/solar-mini-4-5 (checked 2026-12-07; tier 3: official site)
2. Solar Mini 4.5 Model Documentation. Upstage Console Docs. published 2026-12-03. https://console.upstage.ai/docs/models/solar-mini-4-5 (checked 2026-12-07; tier 3: official site)
3. Upstage Console Changelog. Upstage Console Docs. published 2026-12-03. https://console.upstage.ai/docs/resources/changelog (checked 2026-12-07; tier 3: official site)
4. Upstage Chat Generation API Documentation. Upstage Console Docs. published 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/chat (checked 2026-12-07; tier 3: official site)
5. Upstage: Solar Mini 4.5 on OpenRouter. OpenRouter. published 2026-12-03. https://openrouter.ai/upstage/solar-mini-4-5 (checked 2026-12-07; tier 2: academic or news)
6. Upstage Reasoning Capabilities Documentation. Upstage Console Docs. published 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/reasoning (checked 2026-12-07; tier 3: official site)
7. Upstage Tool Calling Documentation. Upstage Console Docs. published 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/tool-calling (checked 2026-12-07; tier 3: official site)

## Cite this page

Mimirwiki. "Upstage Solar Mini 4.5." Version 39055c42, 2026-12-07. https://mimirwiki.com/wiki/upstage-solar-mini-4-5
---

Canonical page: [https://mimirwiki.com/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/wiki/upstage-solar-mini-4-5)
