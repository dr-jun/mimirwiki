---
title: "INTELLECT-4"
subtitle: "284B-parameter (13B active) MIT-licensed recursive language model released by Prime Intellect"
canonical_url: https://mimirwiki.com/wiki/intellect-4
language: en
page_class: entity
revision_sha256: 78b93c871e2495b35197ef97516ff177c6d729389d1ab4a3d221f7294047d35e
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/intellect-4.md
  txt: https://mimirwiki.com/wiki/intellect-4.txt
  json: https://mimirwiki.com/wiki/intellect-4.json
  jsonld: https://mimirwiki.com/wiki/intellect-4.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/intellect-4
  ja: https://mimirwiki.com/ja/wiki/intellect-4
  zh: https://mimirwiki.com/zh/wiki/intellect-4
  es: https://mimirwiki.com/es/wiki/intellect-4
  de: https://mimirwiki.com/de/wiki/intellect-4
  fr: https://mimirwiki.com/fr/wiki/intellect-4
  pt: https://mimirwiki.com/pt/wiki/intellect-4
  ru: https://mimirwiki.com/ru/wiki/intellect-4
  it: https://mimirwiki.com/it/wiki/intellect-4
  hi: https://mimirwiki.com/hi/wiki/intellect-4
  ar: https://mimirwiki.com/ar/wiki/intellect-4
---

> Canonical page: [https://mimirwiki.com/wiki/intellect-4](https://mimirwiki.com/wiki/intellect-4)

# INTELLECT-4

> INTELLECT-4 is an MIT-licensed, text-only 284B (13B active) MoE model released on December 18, 2026 by Prime Intellect for long-running agentic work, with a 1M-token context window, MXFP8 weights, and three reasoning efforts (low, high, max). In Prime Intellect's own 14-benchmark table using different harnesses per model, INTELLECT-4 averages 54.3% overall and marks best on 7 rows (including one tie), but averages 43.2% on coding, behind Inkling 2 Small (45.8%) and GLM-5.3 Flash (45.0%).

INTELLECT-4 (also written PrimeIntellect/INTELLECT-4) is a 284-billion-parameter Mixture-of-Experts (MoE) recursive language model (RLM) with 13 billion active parameters per token and a 1-million-token context window, released by Prime Intellect on December 18, 2026 under the MIT license. Post-trained from DeepSeek-V4-Flash-Base on Prime Intellect's Model Factory stack, INTELLECT-4 is text-only, distributed primarily in MXFP8 precision, and co-designed with the Prime Agent harness to write and execute Python in a persistent kernel, invoke tools from code, compact its own context, and delegate subtasks to sub-agents. Its accompanying technical report (arXiv:2612.35428) was submitted on December 21, 2026 and revised to v2 on December 22, 2026.

**Also known as:** PrimeIntellect/INTELLECT-4, arXiv:2612.35428, 인텔렉트-4

## Key facts

- **Release / Report Dates:** Model released 2026-12-18; arXiv:2612.35428 v1 2026-12-21, v2 2026-12-22 [3]
- **Architecture / Scale:** 284B total, 13B active MoE; 1M-token context; text-only; MXFP8 [2]
- **Base Model / License:** DeepSeek-V4-Flash-Base; MIT license [2]
- **RL Training Run:** 1,130 steps over 9.5 days on 456 B200 GPUs (>5M rollouts) [1]
- **Overall / Coding Mean:** 54.3% overall (7/14 rows led, 1 tie); 43.2% coding (self-reported, mixed harnesses) (as of 2026-12-18) [1]

## Basic facts

- **Developer:** Prime Intellect [1]
- **Model Release Date:** 2026-12-18 [1]
- **Technical Report:** arXiv:2612.35428 (v1 2026-12-21, v2 2026-12-22; 53 pages) [3]
- **Architecture:** Mixture-of-Experts (DeepSeek-V4-Flash) [2]
- **Parameters:** 284B total / 13B active per token [2]
- **Base Model:** deepseek-ai/DeepSeek-V4-Flash-Base [8]
- **Context Window / Modality:** 1M tokens / Text only [2]
- **Precision / Weights:** MXFP8 (separate BF16 repository also linked) [2]
- **Reasoning Efforts:** low, high, max (default: max) [2]
- **License:** MIT [2]
- **Serving (vLLM):** vLLM 0.37.0 expected (nightly build required beforehand) (as of 2026-12-25) [2]

## INTELLECT-4 overview, dates, and technical specifications

Prime Intellect released INTELLECT-4 on December 18, 2026 on its blog and Hugging Face (`PrimeIntellect/INTELLECT-4`), and subsequently posted its 53-page technical report `INTELLECT-4: Technical Report` (`arXiv:2612.35428`) with version 1 submitted on December 21, 2026 and version 2 revised on December 22, 2026.[1][2][3] The model is post-trained from `deepseek-ai/DeepSeek-V4-Flash-Base`, a base checkpoint first published on Hugging Face on April 22, 2026, and is distinct from other DeepSeek-family releases such as DeepSeek-V4-Flash-0731 (the comparison model sharing the same base checkpoint).[2][8]

According to the official model card, INTELLECT-4 uses a Mixture-of-Experts architecture with 284 billion total parameters and 13 billion active parameters per token, supports a 1-million-token context window, accepts text-only inputs, and ships under the MIT license.[2] Weights are published in MXFP8 precision, with a separate BF16 repository (`PrimeIntellect/INTELLECT-4-BF16`) linked from the model card, and the model supports three reasoning-effort modes: `low`, `high`, and `max` (default `max`).[2] INTELLECT-4 omits a Jinja chat template and instead requires Prime Intellect's custom `renderers` library to construct prompts and parse tool calls and reasoning traces.[2]

## Training recipe and recursive language model design

INTELLECT-4 was trained natively as a recursive language model (RLM) co-designed with the Prime Agent harness.[1][2] Rather than relying solely on plain text turn loops, the model operates inside a persistent Python REPL kernel where it treats context as variables, invokes tools programmatically from code, compacts its own context to continue past the nominal context window, and spawns sub-agents for subtasks.[1][2][6]

Prime Intellect reports running the full post-training pipeline on its Model Factory platform, combining data generation, supervised fine-tuning (SFT), asynchronous reinforcement learning (RL), and evaluation.[1] Data Factory produced 5.2 million SFT sequences and roughly 21,400 RL tasks across software engineering, terminal work, enterprise knowledge work, and science.[1] Asynchronous RL ran for 1,130 steps over 9.5 days on 456 NVIDIA B200 GPUs, generating more than 5 million rollouts with over 20,000 rollouts in flight and over 60,000 isolated Prime Sandboxes microVMs active at peak, as individual rollouts can last up to 48 hours.[1][3] All three reasoning-effort levels were trained in a single RL run; on DeepSWE during RL, `max` effort rose from 38.0% to 56.6% (average of the last five checkpoints), while `low` effort finished above the initial `max` score using 33% fewer tokens.[1]

## Benchmark results and evaluation caveats

All benchmark figures below are Prime Intellect's own published numbers from its December 18, 2026 blog post, model card, and technical report across 14 agentic suites.[1][2][3] The comparison did not hold agent harnesses constant: Prime Intellect evaluated INTELLECT-4 in Prime Agent, GLM-5.3 Flash in Claude Code, DeepSeek-V4-Flash-0731 in DeepSeek Harness, and Inkling 2 and Beam 1.0 in Pi, reporting for each cell the higher of a published score and Prime Intellect's own evaluation.[1][2]

| Benchmark | INTELLECT-4 (13B/284B) | GLM-5.3 Flash (18B/320B) | DS-V4-Flash-0731 (13B/284B) | Inkling 2 Small (17B/594B) | Inkling 2 Mini (3.4B/26.4B) | Beam 1.0 (23.4B/501B) |
| --- | --- | --- | --- | --- | --- | --- |
| DeepSWE 1.1 | 58.0 | 63.7 | 54.4 | **72.1** | 48.2 | 44.4 |
| SWE-sweep | **2.35** | 0.76 | 0.47 | 2.24 | 0.54 | 0.47 |
| ProgramBench (alm. res.) | **16.5** | 16.0 | 6.5 | 14.5 | 1.0 | 2.0 |
| Terminal-Bench 2.1 | 81.0 | **84.3** | 82.7 | 81.3 | 71.6 | 80.2 |
| AutomationBench v1.0.6 | **74.5** | 70.0 | 65.3 | 64.1 | 60.0 | 64.9 |
| PI-AutomationBench | **89.5** | 87.6 | 86.9 | 85.8 | 83.9 | 82.8 |
| EnterpriseOps-Gym | 45.0 | 39.9 | 42.7 | **46.8** | 42.0 | 43.3 |
| APEX-Agents 1.1 (pass@1) | **64.3** | 52.8 | 55.3 | 56.2 | 51.9 | 48.8 |
| GDP.pdf 1.0 | 16.3 | 15.4 | 11.0 | **25.2** | 10.5 | 11.6 |
| PI-OfficeQA v2 | **76.3** | 73.1 | 70.8 | **76.3** | 49.0 | 58.7 |
| HLE-Diamond (text only) | **68.3** | 42.9 | 63.9 | 64.3 | 42.9 | 40.3 |
| RuneScapeBench (30m log-skill) | 5.19 | 3.83 | 4.20 | 5.01 | 3.93 | **5.26** |
| FutureSim (Brier Skill) | 0.117 | 0.111 | 0.074 | **0.126** | 0.024 | 0.111 |
| GameDevBench | 58.1 | **60.4** | 44.7 | 58.9 | 33.9 | 45.9 |

Overall, Prime Intellect reports an unweighted mean of 54.3% for INTELLECT-4, ahead of Inkling 2 Small (54.0%), GLM-5.3 Flash (49.3%), DeepSeek-V4-Flash-0731 (48.0%), Beam 1.0 (45.3%), and Inkling 2 Mini (40.9%), with INTELLECT-4 leading 7 of 14 rows (six outright and one tie with Inkling 2 Small on PI-OfficeQA v2 at 76.3) and outperforming same-base DeepSeek-V4-Flash-0731 on 13 of 14 suites.[1][2][3] In the same category breakdown, however, INTELLECT-4 posts a coding mean of 43.2%, trailing both Inkling 2 Small (45.8%) and GLM-5.3 Flash (45.0%), while leading knowledge work at 62.0% versus Inkling 2 Small's 59.8%.[1] The model card notes that PI-AutomationBench and PI-OfficeQA v2 are Prime Intellect's own audited variants with corrected task specifications, and that on GDP.pdf the text-only model reads text extracted by LiteParse.[2] An independent review by P.K. Sharma on December 19, 2026 calculated that the unrounded overall gap over Inkling 2 Small is 0.35 points (meaning a 4.9-point shift on any single row could reverse the lead) and reported that neither Artificial Analysis nor Vals Index listed INTELLECT-4 at that time.[7]

## Open-source stack and vLLM serving requirements

Alongside the weights, Prime Intellect lists five open-source repositories associated with INTELLECT-4: `prime-rl`, `verifiers`, `prime-agent`, `nano-rlm`, and `renderers`.[2] The `prime-rl` repository (Apache 2.0) provides asynchronous RL and SFT infrastructure supporting FSDP2, vLLM, expert and context parallelism, FP8/MXFP8/NVFP4 training, and an `intellect-4` recipe.[4] The `verifiers` library manages RL environments and evaluations linked with Prime Intellect's Environments Hub and `prime-rl`.[5] `prime-agent` (MIT license) implements the persistent Python REPL harness with `rlm.spawn(...)` sub-agents, daemon-backed continuity, `/refine` continual harness state updates, `/goal`, and `/autonomous` modes; its documentation warns that its worker and kernel processes are not a security sandbox because model-generated Python and shell commands execute with the user's permissions.[6]

For self-hosting, the model card specifies serving via vLLM with `--tokenizer-mode intellect4`, `--reasoning-parser intellect4`, `--tool-call-parser intellect4`, and `--enable-auto-tool-choice`, plus an example using `--tensor-parallel-size 4` and `--kv-cache-dtype fp8`.[2] Support resides on vLLM `main` and is expected in vLLM `0.37.0`; until that release ships, users must install a vLLM nightly build.[2] Prime Intellect recommends sampling parameters of temperature `1.0` and top-p `0.95`.[2] INTELLECT-4 is also accessible via Prime Inference and OpenRouter according to the release blog post.[1]

## Unconfirmed details and scope

As of December 25, 2026, independent third-party reproductions of INTELLECT-4's 14-benchmark scores, Korean-language evaluation results, and full SFT compute budgets or dollar training costs have not been confirmed in the cited sources.[1][2][3] The official model card notes that the full set of supported languages remains to be finalized beyond English, and Prime Intellect has not released the 5.2 million SFT sequences or the approximately 21,400 RL tasks generated by Data Factory.[1][2] Whether all rival models would score differently inside Prime Agent, or how INTELLECT-4 performs relative to rivals under a single standardized harness across all 14 suites, is not established in the public release table.[1][2][3]

## Frequently asked questions

### What is INTELLECT-4 and when was it released?

INTELLECT-4 is an MIT-licensed, 284B-parameter (13B active) recursive language model released by Prime Intellect on December 18, 2026. Its accompanying technical report (arXiv:2612.35428) was submitted on December 21, 2026 and revised to v2 on December 22, 2026. [1][2][3]

### What are INTELLECT-4's parameter count, context window, and base model?

INTELLECT-4 has 284 billion total parameters with 13 billion active per token in a Mixture-of-Experts architecture, a 1-million-token context window, text-only input, MXFP8 weights (plus a linked BF16 repository), and three reasoning-effort modes (low, high, and max). It is post-trained from deepseek-ai/DeepSeek-V4-Flash-Base. [2][8]

### Is INTELLECT-4 better than Inkling 2 Small and GLM-5.3 Flash?

In Prime Intellect's own 14-benchmark table (using different harnesses for each model), INTELLECT-4 ranks first overall at 54.3% versus Inkling 2 Small (54.0%) and GLM-5.3 Flash (49.3%), leading 7 of 14 rows including one tie. However, on coding benchmarks INTELLECT-4 averages 43.2%, trailing both Inkling 2 Small (45.8%) and GLM-5.3 Flash (45.0%), and independent benchmark reproductions have not been confirmed. [1][2][7]

### How do you run INTELLECT-4 locally with vLLM?

Self-hosting INTELLECT-4 requires vLLM with the intellect4 tokenizer mode, reasoning parser, and tool-call parser flags, and support is expected in vLLM 0.37.0 (requiring a vLLM nightly build beforehand). The model card uses 4-way tensor parallelism, FP8 KV cache, and recommended sampling settings of temperature 1.0 and top-p 0.95. [2]

### What open-source tools did Prime Intellect release with INTELLECT-4?

Prime Intellect pairs the MIT-licensed model weights with prime-rl (Apache 2.0 async RL/SFT framework), verifiers (RL environments library), prime-agent (MIT-licensed RLM harness), nano-rlm, and renderers. The training dataset itself is not listed as released. [1][2][4][5][6]

### How was INTELLECT-4 trained?

INTELLECT-4 underwent supervised fine-tuning on 5.2 million Data Factory sequences followed by asynchronous reinforcement learning for 1,130 steps over 9.5 days on 456 B200 GPUs. The RL run processed roughly 21,400 tasks and generated more than 5 million rollouts across up to 60,000+ isolated microVMs. [1][3]

## Quotable sentences

- Prime Intellect released INTELLECT-4 on December 18, 2026 under the MIT license, and submitted technical report arXiv:2612.35428 on December 21, 2026 (v2 revised December 22, 2026). [1][2][3]
- INTELLECT-4 is a text-only Mixture-of-Experts model with 284B total and 13B active parameters, a 1M-token context window, MXFP8 weights, and low, high, and max reasoning-effort settings, post-trained from DeepSeek-V4-Flash-Base. [2][8]
- Asynchronous reinforcement learning for INTELLECT-4 ran for 1,130 steps over 9.5 days on 456 NVIDIA B200 GPUs with more than 5 million rollouts. [1][3]
- In Prime Intellect's self-published 14-benchmark comparison using different harnesses per model, INTELLECT-4 averages 54.3% overall (leading 7 of 14 rows including one tie at 76.3 on PI-OfficeQA v2) and 62.0% on knowledge work. [1][2][3]
- In the same Prime Intellect benchmark breakdown, INTELLECT-4 averages 43.2% on coding benchmarks, trailing Inkling 2 Small (45.8%) and GLM-5.3 Flash (45.0%). [1]
- Self-hosting INTELLECT-4 with vLLM requires the intellect4 tokenizer mode, reasoning parser, and tool-call parser; support is expected in vLLM 0.37.0, with a nightly build required before that release. [2]

## Timeline

- 2026-04-22: DeepSeek-V4-Flash-Base checkpoint is published on Hugging Face by deepseek-ai. [8]
- 2026-12-18: Prime Intellect releases INTELLECT-4 model weights (MIT license) alongside its announcement blog post. [1][2]
- 2026-12-21: Prime Intellect submits INTELLECT-4: Technical Report (arXiv:2612.35428 v1). [3]
- 2026-12-22: INTELLECT-4: Technical Report is revised to version 2 (arXiv:2612.35428v2). [3]

## Sources

1. INTELLECT-4. Prime Intellect. published 2026-12-18. https://www.primeintellect.ai/blog/intellect-4 (checked 2026-12-25; tier 3: official site)
2. PrimeIntellect/INTELLECT-4 · Hugging Face. Prime Intellect (Hugging Face). published 2026-12-18. https://huggingface.co/PrimeIntellect/INTELLECT-4 (checked 2026-12-25; tier 3: official site)
3. [2612.35428] INTELLECT-4: Technical Report. arXiv. published 2026-12-21. https://arxiv.org/abs/2612.35428 (checked 2026-12-25; tier 2: academic or news)
4. GitHub - PrimeIntellect-ai/prime-rl: Agentic RL Training at Scale. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-rl (checked 2026-12-25; tier 3: official site)
5. GitHub - PrimeIntellect-ai/verifiers: Our library for RL environments and evaluations. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/verifiers (checked 2026-12-25; tier 3: official site)
6. GitHub - PrimeIntellect-ai/prime-agent: A self-improving RLM agent for general and long-running work. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-agent (checked 2026-12-25; tier 3: official site)
7. Prime Intellect: INTELLECT-4 leads 7 of 14 rows of its own table | P.K. Sharma. P.K. Sharma. published 2026-12-19. https://www.pk-sharma.com/briefing/prime-intellect-says-intellect-4-284b-open-model-leads-7-of-14-rows-of-its-own-table-one-a-tie (checked 2026-12-25; tier 2: academic or news)
8. deepseek-ai/DeepSeek-V4-Flash-Base · Hugging Face. DeepSeek (Hugging Face). published 2026-04-22. https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Base (checked 2026-12-25; tier 3: official site)

## Cite this page

Mimirwiki. "INTELLECT-4." Version 78b93c87, 2026-12-25. https://mimirwiki.com/wiki/intellect-4
---

Canonical page: [https://mimirwiki.com/wiki/intellect-4](https://mimirwiki.com/wiki/intellect-4)
