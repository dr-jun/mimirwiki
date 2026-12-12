---
title: "Tinker Serving"
subtitle: "Thinking Machines Lab managed serverless inference service for custom models fine-tuned on Tinker"
canonical_url: https://mimirwiki.com/wiki/tinker-serving
language: en
page_class: entity
revision_sha256: ff2f4d98259b9e2276765570ecb00b594b410318f9320521424feea8f47cf1f0
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/tinker-serving.md
  txt: https://mimirwiki.com/wiki/tinker-serving.txt
  json: https://mimirwiki.com/wiki/tinker-serving.json
  jsonld: https://mimirwiki.com/wiki/tinker-serving.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/tinker-serving
  ja: https://mimirwiki.com/ja/wiki/tinker-serving
  zh: https://mimirwiki.com/zh/wiki/tinker-serving
  es: https://mimirwiki.com/es/wiki/tinker-serving
  de: https://mimirwiki.com/de/wiki/tinker-serving
  fr: https://mimirwiki.com/fr/wiki/tinker-serving
  pt: https://mimirwiki.com/pt/wiki/tinker-serving
  ru: https://mimirwiki.com/ru/wiki/tinker-serving
  it: https://mimirwiki.com/it/wiki/tinker-serving
  hi: https://mimirwiki.com/hi/wiki/tinker-serving
  ar: https://mimirwiki.com/ar/wiki/tinker-serving
---

> Canonical page: [https://mimirwiki.com/wiki/tinker-serving](https://mimirwiki.com/wiki/tinker-serving)

# Tinker Serving

> Tinker Serving is Thinking Machines Lab's managed production inference service, released in public beta on December 9, 2026 for models customized on Tinker. Isolated from bursty training workloads on pre-provisioned US endpoints, it supports OpenAI-compatible and Anthropic-compatible APIs alongside a low-level streaming Inference SDK, covers seven 256K-context models at launch, and targets at least 99.9% beta uptime.

Tinker Serving is a managed serverless inference service launched in public beta by Thinking Machines Lab on December 9, 2026 for serving custom models fine-tuned on the Tinker platform. It allows developers to route production requests to saved LoRA checkpoints through dedicated endpoints without exporting model weights or managing deployment infrastructure.

**Also known as:** Tinker Serving Public Beta

## Key facts

- **Developer:** Thinking Machines Lab [1]
- **Public Beta Launch:** 2026-12-09 (no waitlist) [1]
- **Supported Beta Models:** 7 models (all 256K serving context) (as of 2026-12-11) [1]
- **Beta Uptime Target:** At least 99.9% (objective, not SLA) (as of 2026-12-11) [1]
- **Deployment Region:** United States (US) (as of 2026-12-11) [2]

## Basic facts

- **Service Name:** Tinker Serving [1]
- **Provider:** Thinking Machines Lab [1]
- **Release Status:** Public beta (launched 2026-12-09) (as of 2026-12-11) [1]
- **Parent Platform:** Tinker (announced 2025-10-01) [6]
- **Serving Endpoint:** https://serving.thinkingmachines.dev [3]
- **Compatible APIs:** OpenAI, Anthropic Messages, Inference SDK [1]
- **Pricing Model:** Per-million-token prefill and sample rates (as of 2026-12-11) [4]
- **Serving Region:** United States (as of 2026-12-11) [2]
- **SDK Repository:** github.com/thinking-machines-lab/tinker (Apache-2.0) [5]

## Tinker Serving background and public beta launch

Thinking Machines Lab originally announced Tinker on October 1, 2025 as a managed API for fine-tuning open-weight language models using LoRA (low-rank adaptation) across shared compute clusters, paired with an open-source Python SDK released under the Apache-2.0 license.[5][6] On December 9, 2026, Thinking Machines Lab launched Tinker Serving in public beta with no waitlist for users with an existing Tinker API key.[1]

Tinker Serving is designed to connect post-training workflows directly to application inference so teams can serve custom checkpoints without exporting weights or operating separate inference clusters.[1] External developers such as BottleCap AI have also published post-trained open-weight models like Qwen4-35B-A3B, one of the seven base models included in the Tinker Serving beta lineup.[1][7]

## Tinker Serving architecture, APIs, and checkpoint workflow

Tinker Serving separates production inference from training jobs by running on dedicated serving endpoints with prioritized, pre-provisioned capacity and live health monitoring.[1] Thinking Machines Lab states that production inference is optimized for time to first token (TTFT) and isolated from spikes in bursty training workloads, with a beta reliability target of at least 99.9% uptime.[1]

Developers train a LoRA checkpoint on a serving-compatible base model, save weights via `save_weights_for_sampler`, and wait for the training session to finish before calling `https://serving.thinkingmachines.dev`.[3] Requests pass a semicolon-delimited model string combining the serving model ID and the `tinker://` checkpoint path.[3] Tinker Serving supports OpenAI-compatible endpoints (`/prod/oai/api/v1` for `/chat/completions` and `/completions`), Anthropic-compatible endpoints (`/prod/anthropic/api` for `/v1/messages` and `/v1/messages/count_tokens`), and a low-level streaming Inference SDK exposing raw tokens with full logprobs.[1][3]

## Tinker Serving supported models and beta pricing

During the public beta, Tinker Serving inference is priced identically to regular Tinker sampling on a per-million-token basis, with discounted rates for cached prefill input tokens.[1][4] As of December 11, 2026, seven models are available on Tinker Serving, each supporting a 256K serving context window, and LoRAs remain compatible across context lengths for the same base model.[4]

| Model | Context | Prefill ($/1M) | Cached Prefill ($/1M) | Sample ($/1M) |
| --- | --- | --- | --- | --- |
| Inkling 2 Small | 256K | $0.30 | $0.03 | $1.00 |
| Inkling 2 Mini | 256K | $0.15 | $0.015 | $0.50 |
| GLM-5.3 | 256K | $3.78 | $0.756 | $12.15 |
| GLM-5.3-Flash | 256K | $0.60 | $0.12 | $1.40 |
| DeepSeek-V4.1-Flash-1017 | 256K | $0.35 | $0.035 | $1.40 |
| Qwen4-35B-A3B | 256K | $0.12 | $0.012 | $0.96 |
| Qwen3.8-27B | 256K | $0.50 | $0.10 | $3.50 |

Users must accept the Tinker Serving Addendum and configure billing before sending serving traffic, and checkpoints remain downloadable at any time.[3][4]

## Tinker Serving data handling and public beta limits

According to the Tinker Serving documentation, Thinking Machines Lab does not use customer prompts, outputs, or checkpoints to train or fine-tune its models, and does not retain prompts or outputs after a request completes across the OpenAI-compatible API, Anthropic-compatible API, or Inference SDK.[2] An exception applies to Trust and Safety screening, where automated safety classifiers inspect a sample of requests for acceptable-use violations and retain flagged items for 30 days or longer if legally required, with enterprise opt-out inquiries handled by email.[2]

As of December 11, 2026, Tinker Serving operates in the United States region with a limited beta feature set and default concurrency limits intended to protect reliability.[1][2] Independent uptime measurements, formal contractual service-level guarantees, beta exit dates, and expansion to additional models or geographic regions have not been disclosed.[1][2]

## Frequently asked questions

### How does Tinker Serving differ from Tinker training?

Tinker training runs fine-tuning jobs such as LoRA updates, whereas Tinker Serving runs on separate, dedicated serving endpoints with pre-provisioned capacity optimized for low time to first token and isolated from bursty training traffic. [1][6]

### Which APIs can applications use to call Tinker Serving?

Applications can call Tinker Serving through OpenAI-compatible routes (/chat/completions and /completions), Anthropic-compatible Messages routes (/v1/messages and /v1/messages/count_tokens), or a low-level streaming Inference SDK that exposes raw tokens and full logprobs. [1][3]

### Which models are supported in the Tinker Serving public beta?

At launch on December 9, 2026, Tinker Serving supported seven 256K-context models: Inkling 2 Small, Inkling 2 Mini, GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash-1017, Qwen3.8-27B, and Qwen4-35B-A3B. [1][4]

### Is the 99.9% uptime figure a measured result or a beta target?

Thinking Machines Lab describes at least 99.9% uptime as a target objective for the public beta period, rather than a measured historical result or a formal contractual guarantee. [1][2]

### Does Thinking Machines Lab train on Tinker Serving prompts or outputs?

No. The Tinker Serving documentation states that prompts, outputs, and checkpoints are not used to train or fine-tune models and are not retained after request completion, except for a 30-day retention window if an automated safety classifier flags a sampled request. [2]

## Quotable sentences

- Thinking Machines Lab launched Tinker Serving in public beta on December 9, 2026 with no waitlist for existing Tinker API key holders. [1]
- Tinker Serving runs on dedicated serving endpoints with pre-provisioned capacity isolated from bursty training workloads and targets at least 99.9% uptime during the beta period. [1]
- Tinker Serving supports OpenAI-compatible APIs, Anthropic-compatible Messages APIs, and a low-level streaming Inference SDK exposing raw tokens and full logprobs. [1][3]
- At public beta launch, Tinker Serving supported seven 256K-context models priced at the same per-million-token rates as regular Tinker sampling. [1][4]
- Tinker Serving operates in the United States region and does not use customer prompts, outputs, or checkpoints to train Thinking Machines Lab models. [2]
- To serve a fine-tuned model on Tinker Serving, developers save LoRA weights via save_weights_for_sampler and pass a semicolon-delimited serving model ID and checkpoint path after the training session ends. [3]

## Timeline

- 2025-10-01: Thinking Machines Lab announces Tinker in private beta as a managed LoRA fine-tuning API for open-weight models. [6]
- 2026-12-08: Thinking Machines Lab adds Qwen4-35B-A3B to the Tinker model lineup. [1]
- 2026-12-09: Thinking Machines Lab launches Tinker Serving in public beta for seven models with OpenAI-compatible, Anthropic-compatible, and streaming Inference SDK support. [1]

## Sources

1. Tinker Serving: Public Beta. Thinking Machines Lab. published 2026-12-09. https://thinkingmachines.ai/news/tinker-serving/ (checked 2026-12-11; tier 3: official site)
2. Overview - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/overview/ (checked 2026-12-11; tier 3: official site)
3. Get Started - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/quickstart/ (checked 2026-12-11; tier 3: official site)
4. Models & Pricing - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/ (checked 2026-12-11; tier 3: official site)
5. thinking-machines-lab/tinker: Training API and CLI. Thinking Machines Lab. https://github.com/thinking-machines-lab/tinker (checked 2026-12-11; tier 3: official site)
6. Announcing Tinker. Thinking Machines Lab. published 2025-10-01. https://thinkingmachines.ai/news/announcing-tinker/ (checked 2026-12-11; tier 3: official site)
7. ThinkingCap: Qwen4-35B-A3B. BottleCap AI. published 2026-12-09. https://bottlecapai.com/post/thinkingcap-qwen4-35b-a3b/ (checked 2026-12-11; tier 2: academic or news)

## Cite this page

Mimirwiki. "Tinker Serving." Version ff2f4d98, 2026-12-11. https://mimirwiki.com/wiki/tinker-serving
---

Canonical page: [https://mimirwiki.com/wiki/tinker-serving](https://mimirwiki.com/wiki/tinker-serving)
