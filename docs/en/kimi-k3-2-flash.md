---
title: "Kimi K3.2 Flash"
subtitle: "Lightweight multimodal AI model by Moonshot AI built for speed, cost efficiency, and a 1M-token context window"
canonical_url: https://mimirwiki.com/wiki/kimi-k3-2-flash
language: en
page_class: entity
revision_sha256: 258c5989b3c4f0fb22d9fb040611ec8e9be52e0a3d2c9321fc2cbb1273c4bbea
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/kimi-k3-2-flash.md
  txt: https://mimirwiki.com/wiki/kimi-k3-2-flash.txt
  json: https://mimirwiki.com/wiki/kimi-k3-2-flash.json
  jsonld: https://mimirwiki.com/wiki/kimi-k3-2-flash.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/kimi-k3-2-flash
  ja: https://mimirwiki.com/ja/wiki/kimi-k3-2-flash
  zh: https://mimirwiki.com/zh/wiki/kimi-k3-2-flash
  es: https://mimirwiki.com/es/wiki/kimi-k3-2-flash
  de: https://mimirwiki.com/de/wiki/kimi-k3-2-flash
  fr: https://mimirwiki.com/fr/wiki/kimi-k3-2-flash
  pt: https://mimirwiki.com/pt/wiki/kimi-k3-2-flash
  ru: https://mimirwiki.com/ru/wiki/kimi-k3-2-flash
  it: https://mimirwiki.com/it/wiki/kimi-k3-2-flash
  hi: https://mimirwiki.com/hi/wiki/kimi-k3-2-flash
  ar: https://mimirwiki.com/ar/wiki/kimi-k3-2-flash
---

> Canonical page: [https://mimirwiki.com/wiki/kimi-k3-2-flash](https://mimirwiki.com/wiki/kimi-k3-2-flash)

# Kimi K3.2 Flash

> Released by Moonshot AI on December 22, 2026, Kimi K3.2 Flash is its first Flash-tier model, immediately available on Kimi.com, mobile apps, Kimi Work, and Kimi Code, with API access ($0.30/MTok input, $1.20/MTok output) and model weights announced as upcoming. Moonshot claims optimization on Huawei and Alibaba chips without quality loss, while Artificial Analysis scores it 43 with high token verbosity (277k output tokens per task).

Kimi K3.2 Flash is a lightweight, native multimodal large language model introduced by Chinese AI company Moonshot AI on December 22, 2026, focused on speed and cost efficiency for everyday, coding, and agentic workloads. It features a 1-million-token context window (1,048,576 tokens on K3-series API docs) and launched in Kimi apps and tools while API access and model weights were announced for upcoming weeks.

**Also known as:** Moonshot AI K3.2 Flash, Kimi Flash, kimi-k3.2-flash

## Key facts

- **Developer:** Moonshot AI (China) [1]
- **Announced:** 2026-12-22 [1]
- **Context window:** 1M tokens (1,048,576 tokens across K3 series) [2]
- **API status (as of Dec. 23):** Not yet publicly available; announced for coming weeks (contact sales) (as of 2026-12-23) [2]
- **Announced API pricing:** $0.30/MTok input, $1.20/MTok output, $0.006/MTok cache hit (as of 2026-12-23) [2]
- **Artificial Analysis Index:** 43 (v5.1, Max effort); 277k output tokens/task (as of 2026-12-23) [5]

## Basic facts

- **Model Name:** Kimi K3.2 Flash (API ID: kimi-k3.2-flash) [2]
- **Developer:** Moonshot AI [1]
- **Release Date:** December 22, 2026 (consumer/app rollout) [1]
- **Input Modalities:** Text, image, video (Moonshot blog); text and image listed on Artificial Analysis [1]
- **Context Window:** 1M tokens (1,048,576 tokens in K3 series docs) [2]
- **Availability:** Kimi.com, mobile apps (iOS/Android/HarmonyOS), Kimi Work, Kimi Code (as of 2026-12-22) [1]
- **API & Weights Status:** Upcoming (announced for coming weeks; not yet on public API) (as of 2026-12-23) [3]
- **Announced API Rates:** $0.30/MTok input; $1.20/MTok output; $0.006/MTok cache hit (as of 2026-12-23) [2]

## Kimi K3.2 Flash overview and positioning

**Kimi K3.2 Flash** is Moonshot AI's first smaller "Flash" model, announced on **December 22, 2026** with a focus on speed and cost efficiency for everyday tasks, coding, reasoning, document processing, information extraction, and browser automation.[1] Moonshot AI states that the model supports a **1-million-token context window** (listed as **1,048,576 tokens** for K3-series models in API documentation), tool calling, and **native image and video inputs** alongside text.[1][2][3] (As of December 23, 2026, Artificial Analysis's summary page lists text and image input modalities, with text output.)[5]

Moonshot AI explicitly positions Kimi K3.2 Flash below its flagship **Kimi K3.1 Pro** on demanding tasks, acknowledging that a performance gap also remains relative to other frontier models.[1] Moonshot AI recommends pairing K3.1 Pro as an orchestrator with K3.2 Flash as parallel subagents for codebase exploration, testing, and verification.[1] As noted by Neurohive, Moonshot AI has not disclosed K3.2 Flash's parameter count, architecture, or generation speed in tokens per second.[8]

## Kimi K3.2 Flash availability and announced API pricing

On December 22, 2026, Moonshot AI began rolling out Kimi K3.2 Flash in **Kimi.com**, Kimi mobile apps (iOS, Android, and HarmonyOS), **Kimi Work** (Windows and macOS), and **Kimi Code** (selectable via `/model`), stating rollout to all users could take up to 12 hours.[1] However, **API general availability and open model weights are announced as upcoming only**: Moonshot AI's blog states both will follow "in the coming weeks," and both the Kimi API pricing and quickstart pages explicitly note that `kimi-k3.2-flash` "isn't available on the Kimi API Platform yet" (directing interested users to contact sales).[1][2][3] Artificial Analysis likewise marks the model as having "No publicly available API" and labels it proprietary as of December 23, 2026.[5]

Published Kimi API Platform documentation lists the following announced rates for `kimi-k3.2-flash` alongside K3.1 Pro (rate-limit quotas vary by recharge tier under API limits documentation):[2][4]

| Model ID | Input | Output | Cache Hit | Cache Write (5m) | Cache Write (1h) |
| --- | --- | --- | --- | --- | --- |
| `kimi-k3.2-flash` (announced) | $0.30 / MTok | $1.20 / MTok | $0.006 / MTok | $0.30 / MTok | $0.60 / MTok [2] |
| `kimi-k3.1-pro` | $2.00 / MTok | $10.00 / MTok | $0.20 / MTok | $2.00 / MTok | $4.00 / MTok [2] |

Cache hit input pricing for K3.2 Flash reflects a 98% discount compared to uncached input.[1][5]

## Kimi K3.2 Flash domestic Chinese chip optimization claims

Moonshot AI stated in its December 22, 2026 tech blog and press statements reported by AFP and *The Straits Times* that Kimi K3.2 Flash was adapted and optimized to run on a variety of accelerators, including **Huawei's Ascend 950DT** and **Alibaba T-Head's Zhenwu M890**.[1][6] Moonshot AI **claims** this optimization leverages those chips' compute capacities to generate tokens efficiently **"without any loss in model quality."**[1][6]

The announcement coincided with tightening U.S. semiconductor export restrictions, including the U.S. Congress's December 21 passage of the [Export Controls Modernization Act of 2026 (S. 6088)](https://mimirwiki.com/wiki/export-controls-modernization-act) (awaiting presidential action as of December 22).[6] As noted by *i-SCOOP*, no independent third-party audit verifying the domestic-chip "no quality loss" claim had been published as of December 22-23, 2026.[7]

## Kimi K3.2 Flash benchmarks, token verbosity, and known limitations

Public evaluations combine **independent testing by Artificial Analysis** and **self-reported benchmarks from Moonshot AI** reported by tech media:[5][7][8] - **Independent Artificial Analysis Intelligence Index v5.1 (Max reasoning effort)**: Kimi K3.2 Flash scores **43** (well above the 26 median among compared models in the $0.15-$1 blended price class, and matching K3.1 Pro's 43 as reported by *i-SCOOP* and Neurohive, 5 points above [DeepSeek-V4.1-Flash](https://mimirwiki.com/wiki/deepseek-v4-1-flash)).[5][7][8] However, Artificial Analysis measures **277k output tokens per task** (median: 135k; input tokens per task: **45.4M**; weighted average cost: **$1.54 per task**).[5] *i-SCOOP* calculates that against K3.1 Pro's 81,000 output tokens per task, Flash generates roughly **3.4 times as many output tokens**, narrowing an 88% lower output-token rate to roughly a 59% lower output bill on hard tasks.[7] - **Moonshot AI's self-reported benchmark claims (reported by Neurohive and i-SCOOP)**: Moonshot AI states K3.2 Flash beats DeepSeek-V4.1-Flash-1214 on **29 of 33 benchmarks** at Max effort (trailing on four, including Terminal-Bench 4.1 at 60.6 vs. 61.1 and OSWorld v2.1 at 82.1 vs. 83.3) and trails MiniMax-M4 only on HLE-Diamond (39.0 vs. 43.7).[7][8] Reported scores include AutomationBench-AA **76.0**, GDP.pdf v1.1 **49.0**, SWE-Marathon v1.2 **48.3**, and APEX-Agents **76.2**.[8]

Moonshot AI also documents three **known limitations** in its launch blog:[1] - **Over-explaining**: responses can be verbose ("Sometimes you ask for a sentence and get an essay"); specifying desired length or format helps keep answers concise.[1] - **Overthinking**: at Max reasoning effort, the model tends to overthink; Moonshot recommends **Low or High** effort for everyday use and reserves Max for the hardest tasks.[1] - **Scope overreach**: the model may explore files or directories outside task scope; Moonshot advises setting explicit boundaries in prompts or `AGENTS.md` alongside sandboxing, directory permissions, or approval controls.[1]

## Frequently asked questions

### Are Kimi K3.2 Flash's API and model weights available now?

No. As of December 23, 2026, Kimi K3.2 Flash is available in Kimi.com, mobile apps (iOS, Android, HarmonyOS), Kimi Work, and Kimi Code. Moonshot AI announced API access and open weights for the coming weeks, and official API docs explicitly state kimi-k3.2-flash is not yet available on the platform. [1][2][3]

### What is the announced API price for Kimi K3.2 Flash?

Kimi API Platform documentation lists announced prices of $0.30 per million input tokens, $1.20 per million output tokens, and $0.006 per million cache-hit input tokens (a 98% discount), plus $0.30 (5m) and $0.60 (1h) per million tokens for cache writes. [1][2]

### Is the claim that Kimi K3.2 Flash runs on Huawei and Alibaba chips with 'no quality loss' independently verified?

No. Optimization for Huawei Ascend 950DT and Alibaba T-Head Zhenwu M890 without loss in model quality is Moonshot AI's own claim in its tech blog and statements reported by AFP and The Straits Times. Independent third-party verification has not been published as of December 23, 2026. [1][6][7]

### How does Kimi K3.2 Flash score on Artificial Analysis, and why does token volume matter?

Artificial Analysis reports a score of 43 on its Intelligence Index v5.1 (Max effort) with an average cost of $1.54 per task, but measures high verbosity at 277k output tokens per task (median: 135k). i-SCOOP notes this is roughly 3.4 times K3.1 Pro's 81,000 output tokens, reducing the real-world bill gap compared with raw per-token rates. [5][7]

### What limitations did Moonshot AI disclose for Kimi K3.2 Flash?

Moonshot AI disclosed three limitations: over-explaining (verbose replies), overthinking at Max reasoning effort (recommending Low or High for everyday tasks), and scope overreach when inspecting files or directories (advising explicit boundaries and sandboxing). [1]

## Quotable sentences

- Moonshot AI introduced Kimi K3.2 Flash on December 22, 2026 as its first lightweight Flash model with a 1-million-token context window (1,048,576 tokens in K3-series docs). [1][2]
- As of December 23, 2026, Kimi K3.2 Flash is live in Kimi.com, mobile apps, Kimi Work, and Kimi Code, while API access and model weights remain announced for upcoming weeks and are not yet publicly available. [1][2][3][5]
- Official Kimi API documentation lists announced pricing for kimi-k3.2-flash at $0.30/MTok input, $1.20/MTok output, and $0.006/MTok cache-hit input. [2]
- Moonshot AI claims Kimi K3.2 Flash is optimized for chips including Huawei Ascend 950DT and Alibaba T-Head Zhenwu M890 with no loss in model quality; no independent audit of this claim is confirmed. [1][6][7]
- On the independent Artificial Analysis Intelligence Index v5.1, Kimi K3.2 Flash (Max) scores 43 while generating 277k output tokens per task ($1.54 per task; 45.4M input tokens). [5]
- According to i-SCOOP's comparison of Artificial Analysis metrics, Kimi K3.2 Flash generates about 3.4 times as many output tokens per task as Kimi K3.1 Pro (277,000 vs. 81,000). [7]
- According to Neurohive and i-SCOOP citing Moonshot AI's own test runs, K3.2 Flash leads DeepSeek-V4.1-Flash-1214 on 29 of 33 benchmarks at Max effort. [7][8]
- As of December 23, 2026, Moonshot AI has not disclosed K3.2 Flash's parameter count, model architecture, weights release date, open-source license, or public API launch date. [1][2][8]

## Timeline

- 2026-12-22: Moonshot AI announces Kimi K3.2 Flash, launching it in Kimi.com, mobile apps, Kimi Work, and Kimi Code while previewing API access, pricing, and future open weights. [1][6]
- 2026-12-22: Independent benchmark analyses from i-SCOOP and Neurohive publish comparisons citing Artificial Analysis scores and Moonshot AI's 33-benchmark table. [7][8]

## Sources

1. Kimi K3.2 Flash Tech Blog: Cost-Efficient and Fast AI. Moonshot AI / Kimi. published 2026-12-22. https://www.kimi.com/en/blog/kimi-k3-2-flash (checked 2026-12-23; tier 3: official site)
2. Model Inference Pricing - Kimi API Platform. Moonshot AI / Kimi API Platform. https://platform.kimi.ai/docs/pricing/chat (checked 2026-12-23; tier 3: official site)
3. Kimi K3.2 Flash Quickstart - Kimi API Platform. Moonshot AI / Kimi API Platform. https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart (checked 2026-12-23; tier 3: official site)
4. Recharge and Rate Limiting - Kimi API Platform. Moonshot AI / Kimi API Platform. https://platform.kimi.ai/docs/pricing/limits (checked 2026-12-23; tier 3: official site)
5. Kimi K3.2 Flash - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/kimi-k3-2-flash (checked 2026-12-23; tier 2: academic or news)
6. China's Moonshot AI says new model can run on domestic chips. The Straits Times (AFP). published 2026-12-22. https://www.straitstimes.com/asia/east-asia/chinas-moonshot-ai-says-new-model-can-run-on-domestic-chips (checked 2026-12-23; tier 2: academic or news)
7. Kimi K3.2 Flash matches Kimi K3.1 Pro at a fraction of the price, but it writes 3.4 times as much. i-SCOOP. published 2026-12-22. https://www.i-scoop.eu/kimi-k3-2-flash/ (checked 2026-12-23; tier 2: academic or news)
8. Kimi K3.2 Flash: Beats DeepSeek V4.1 Flash at the Same Price. Neurohive. published 2026-12-22. https://neurohive.io/en/news/kimi-k3-2-flash-moonshot-benchmarks-pricing/ (checked 2026-12-23; tier 2: academic or news)

## Cite this page

Mimirwiki. "Kimi K3.2 Flash." Version 258c5989, 2026-12-23. https://mimirwiki.com/wiki/kimi-k3-2-flash
---

Canonical page: [https://mimirwiki.com/wiki/kimi-k3-2-flash](https://mimirwiki.com/wiki/kimi-k3-2-flash)
