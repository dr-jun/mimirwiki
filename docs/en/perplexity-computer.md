---
title: "Perplexity Computer"
subtitle: "Perplexity's multi-step AI agent product suite spanning cloud orchestration and local-first Portable Computer execution"
canonical_url: https://mimirwiki.com/wiki/perplexity-computer
language: en
page_class: entity
revision_sha256: a9e19fdfabd13939b48bb5a3728c0e3bff6cbb657a206dcc9af152e205343b8d
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/perplexity-computer.md
  txt: https://mimirwiki.com/wiki/perplexity-computer.txt
  json: https://mimirwiki.com/wiki/perplexity-computer.json
  jsonld: https://mimirwiki.com/wiki/perplexity-computer.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/perplexity-computer
  ja: https://mimirwiki.com/ja/wiki/perplexity-computer
  zh: https://mimirwiki.com/zh/wiki/perplexity-computer
  es: https://mimirwiki.com/es/wiki/perplexity-computer
  de: https://mimirwiki.com/de/wiki/perplexity-computer
  fr: https://mimirwiki.com/fr/wiki/perplexity-computer
  pt: https://mimirwiki.com/pt/wiki/perplexity-computer
  ru: https://mimirwiki.com/ru/wiki/perplexity-computer
  it: https://mimirwiki.com/it/wiki/perplexity-computer
  hi: https://mimirwiki.com/hi/wiki/perplexity-computer
  ar: https://mimirwiki.com/ar/wiki/perplexity-computer
---

> Canonical page: [https://mimirwiki.com/wiki/perplexity-computer](https://mimirwiki.com/wiki/perplexity-computer)

# Perplexity Computer

> In December 2026, NVIDIA published a corporate blog post detailing its internal deployment of Perplexity Computer on NVIDIA accelerated computing and Nemotron open models, reporting thousands of employee sign-ups within four days. While cloud Perplexity Computer routes complex queries across multiple models in data centers, Portable Computer (released for Windows on September 14, 2026) runs locally with approval-gated escalation to 15+ cloud models or web search.

Perplexity Computer is a multi-step AI task-agent product line developed by Perplexity that combines web research, file handling, and connected app workflows. It comprises cloud-hosted Perplexity Computer and Portable Computer, a local-first desktop agent that runs models and orchestration on supported Windows and Linux machines.

**Also known as:** Perplexity Portable Computer, Portable Computer

## Key facts

- **Developer:** Perplexity [1]
- **Product Editions:** Perplexity Computer (cloud); Portable Computer (local) [1]
- **Local OS Support:** Windows and Linux (Windows launched Sep 14, 2026) [2]
- **Hardware Stack:** NVIDIA cloud GPUs; DGX Spark, RTX Spark, RTX GPUs (as of 2026-12-15) [5]
- **Local Models:** PPLX 27B, Qwen 27B locally; Nemotron integration (as of 2026-12-15) [2]

## Basic facts

- **Product Suite:** Perplexity Computer [1]
- **Developer:** Perplexity [1]
- **Category:** Multi-step AI task agent [1]
- **Local Edition:** Portable Computer (Windows, Linux) [2]
- **Windows Launch:** September 14, 2026 [3]
- **Cloud Escalation:** Approval-gated routing to 15+ cloud models [2]
- **Compute Partner:** NVIDIA (Dynamo, FlashInfer, CuTeDSL, Nemotron) [5]

## Perplexity Computer cloud mode versus Portable Computer local-first design

Perplexity Computer extends [Perplexity](https://mimirwiki.com/wiki/perplexity) from single-turn search into multi-step task agents capable of coordinating web research, local files, connected apps, and scheduled workflows.[1][2] Its architecture splits data processing between cloud-hosted execution and the local-first **Portable Computer** edition (launched for Windows on September 14, 2026 alongside Linux support).[2][3][6]

| Dimension | Perplexity Computer (Cloud) | Portable Computer (Local-First) | Source |
| --- | --- | --- | --- |
| Execution Environment | Perplexity cloud on NVIDIA GPUs (Dynamo, FlashInfer, CuTeDSL) | Supported Windows or Linux machine (e.g., DGX Spark, RTX Spark, RTX GPUs) | [2][5][6] |
| Model Execution | Multi-model routing across cloud models | Runs agent harness, orchestrator, planner, and PPLX 27B or Qwen 27B locally | [2][5] |
| Data Privacy & Escalation | Cloud-managed enterprise access controls | Keeps files and steps local by default; asks user approval before web search or routing to 15+ cloud models | [2][5] |
| Recurring Automation | Cloud task orchestration | Supports scheduled recurring local tasks on the user's machine | [2] |

## NVIDIA internal deployment and accelerated computing stack

In a December 2026 corporate blog post, NVIDIA detailed how Perplexity Computer runs on NVIDIA accelerated computing and NVIDIA Nemotron open models across both cloud and desktop tiers, and disclosed that NVIDIA adopted the platform internally across field operations, executive strategy, compliance, and automation workflows.[5] NVIDIA reported that a global internal kickoff drove thousands of employee sign-ups within four days.[5]

For local-first teams handling sensitive workloads on premises, NVIDIA noted that running Portable Computer on DGX Spark and RTX Spark hardware supports zero-marginal-cost local inference with optional hybrid escalation to cloud models when broader research is needed.[5][6]

## Perplexity Computer model routing and Skills Marketplace updates

Perplexity's September 21, 2026 changelog introduced Effort Mode, GPT-6 Astra support, and a Skills Marketplace alongside ongoing agent updates.[4] Within Portable Computer, the local orchestrator requests explicit user approval (`Allow` or `Deny`) whenever a single step needs to leave the device, such as posting a summary to Slack or querying live web search, returning the result back to the local run with receipts.[2]

## Perplexity Computer reporting scope and unverified items

This article is based on Perplexity's official product documentation and changelog alongside NVIDIA's September and December 2026 corporate blog posts.[1][2][3][4][5][6]

As of December 15, 2026, independent third-party reproduction of NVIDIA's internal productivity claims, account-level eligibility and pricing tiers across regions, and independent local-inference benchmarks across different consumer GPU configurations remain unconfirmed.[2][5]

## Frequently asked questions

### How does data processing differ between Perplexity Computer and Portable Computer?

Cloud Perplexity Computer runs multi-model inference on Perplexity's NVIDIA-backed cloud infrastructure, whereas Portable Computer runs the agent harness, orchestrator, and 27B-class models locally on Windows or Linux and asks user approval before calling external web search or cloud models. [2][5]

### Which local models and operating systems does Portable Computer support?

Perplexity's product page lists Windows (launched September 14, 2026) and Linux support, running local PPLX 27B or Qwen 27B models with Nemotron integration and optional escalation to 15+ cloud models. [2][3][6]

### How is NVIDIA using Perplexity Computer internally?

In December 2026, NVIDIA reported deploying Perplexity Computer internally across operations, strategy, compliance, and automation teams on NVIDIA cloud GPUs and local DGX Spark/RTX Spark systems, recording thousands of employee sign-ups within four days. [5]

### Can Portable Computer access the web or external apps like Slack?

Yes, on an approval-gated basis: the local orchestrator pauses and asks the user to allow or deny any individual step that sends data to external apps or runs live web search, keeping other steps on the local device. [2]

## Quotable sentences

- Perplexity Computer is Perplexity's multi-step AI task-agent product line comprising cloud-hosted execution and the local-first Portable Computer desktop agent. [1][2]
- Portable Computer launched on Windows on September 14, 2026 alongside Linux support, running local 27B models and orchestration with approval-gated escalation to 15+ cloud models. [2][3][6]
- NVIDIA reported in December 2026 that Perplexity Computer runs on NVIDIA accelerated computing and Nemotron open models and drew thousands of internal NVIDIA employee sign-ups within four days. [5]
- Perplexity's September 21, 2026 changelog added Effort Mode, GPT-6 Astra support, and a Skills Marketplace. [4]

## Timeline

- 2026-09-14: Perplexity and NVIDIA announce Portable Computer availability for Windows PCs powered by NVIDIA RTX. [3][6]
- 2026-09-21: Perplexity releases Effort Mode, GPT-6 Astra integration, and the Skills Marketplace in its product changelog. [4]
- 2026-12-08: NVIDIA publishes a blog post detailing Perplexity Computer's NVIDIA accelerated computing stack and internal deployment at NVIDIA. [5]

## Sources

1. Perplexity Computer: The AI agent that handles any task. Perplexity. https://www.perplexity.ai/hub/products/computer (checked 2026-12-15; tier 3: official site)
2. Portable Computer: Local-First AI. Perplexity. https://www.perplexity.ai/en-GB/hub/products/portable-computer (checked 2026-12-15; tier 3: official site)
3. Portable Computer for Windows is here. Perplexity. published 2026-09-14. https://www.perplexity.ai/en-GB/hub/blog/portable-computer-for-windows-is-here (checked 2026-12-15; tier 3: official site)
4. Effort Mode, GPT-6 Astra & Skills Marketplace. Perplexity. published 2026-09-21. https://www.perplexity.ai/changelog/effort-mode-gpt-6-astra-and-skills-marketplace (checked 2026-12-15; tier 3: official site)
5. Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA. NVIDIA Blog. published 2026-12-08. https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/ (checked 2026-12-15; tier 3: official site)
6. Perplexity Portable Computer Is Now Available on Windows, Powered by NVIDIA RTX. NVIDIA Blog. published 2026-09-14. https://blogs.nvidia.com/blog/local-ai-perplexity-windows-pcs/ (checked 2026-12-15; tier 3: official site)

## Cite this page

Mimirwiki. "Perplexity Computer." Version a9e19fdf, 2026-12-15. https://mimirwiki.com/wiki/perplexity-computer
---

Canonical page: [https://mimirwiki.com/wiki/perplexity-computer](https://mimirwiki.com/wiki/perplexity-computer)
