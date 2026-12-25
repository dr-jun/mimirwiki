---
title: "Hydra 1 Flash (Perplexity)"
subtitle: "Open-weight 321B MoE multi-agent research model post-trained from GLM-5.3-Flash"
canonical_url: https://mimirwiki.com/wiki/hydra-1-flash
language: en
page_class: entity
revision_sha256: 0ffa39eada433808cea9d2a1d9c56f287fa12ac165b66b51c036d1b44d70c474
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/wiki/hydra-1-flash.md
  txt: https://mimirwiki.com/wiki/hydra-1-flash.txt
  json: https://mimirwiki.com/wiki/hydra-1-flash.json
  jsonld: https://mimirwiki.com/wiki/hydra-1-flash.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/hydra-1-flash
  ja: https://mimirwiki.com/ja/wiki/hydra-1-flash
  zh: https://mimirwiki.com/zh/wiki/hydra-1-flash
  es: https://mimirwiki.com/es/wiki/hydra-1-flash
  de: https://mimirwiki.com/de/wiki/hydra-1-flash
  fr: https://mimirwiki.com/fr/wiki/hydra-1-flash
  pt: https://mimirwiki.com/pt/wiki/hydra-1-flash
  ru: https://mimirwiki.com/ru/wiki/hydra-1-flash
  it: https://mimirwiki.com/it/wiki/hydra-1-flash
  hi: https://mimirwiki.com/hi/wiki/hydra-1-flash
  ar: https://mimirwiki.com/ar/wiki/hydra-1-flash
---

> Canonical page: [https://mimirwiki.com/wiki/hydra-1-flash](https://mimirwiki.com/wiki/hydra-1-flash)

# Hydra 1 Flash (Perplexity)

> Hydra 1 Flash (Perplexity Hydra 1 Flash) is a 321B-parameter MoE open-weight research model released by Perplexity on December 16, 2026 (MIT license), post-trained from zai-org/GLM-5.3-Flash with asynchronous multi-agent RL. On December 21, 2026, Perplexity posted a preprint (arXiv:2612.35149, not peer-reviewed). In independent Vals AI testing (as of December 25, 2026), it scored 55.77% (#13 of 54, $0.09/test) on Legal Research Bench v2 and 63.52% (#26 of 60, $0.06/test) on Finance Agent v2.1, with a 1M context window, 33k max output, $0.15/$0.50 per 1M input/output tokens, and text-only input. FP8 weights on Hugging Face total 328.34 GB across 62 safetensors shards. Perplexity's own GB300 training figures and WANDR/DSQA-300/BrowseComp-300 benchmark claims are attributed separately from independent evaluations.

Hydra 1 Flash (perplexity-ai/hydra-1-flash) is an open-weight multi-agent web research AI model released by Perplexity on December 16, 2026 under the MIT license. Built on the 321-billion-parameter Mixture-of-Experts base model zai-org/GLM-5.3-Flash, it is post-trained with large-scale asynchronous reinforcement learning (RL) so peer agents can search the live web, execute code in sandboxes, and coordinate via direct peer messaging. Perplexity accompanied the release with an open-source harness (github.com/perplexityai/hydra) and a December 21, 2026 arXiv preprint (arXiv:2612.35149, prior to peer review).

**Also known as:** Perplexity Hydra 1 Flash, hydra-1-flash, perplexity-ai/hydra-1-flash, arXiv:2612.35149

## Key facts

- **Developer / Release:** Perplexity (US); released December 16, 2026 [2]
- **Base Model / Architecture:** zai-org/GLM-5.3-Flash (321B MoE, 45 layers, 288 routed experts, 8 active/token) [7]
- **License / Preprint:** MIT license (weights); arXiv:2612.35149 preprint (2026-12-21, not peer-reviewed) [1]
- **Independent Scores (Vals AI):** Legal Research Bench v2: 55.77% (#13/54); Finance Agent v2.1: 63.52% (#26/60) (as of 2026-12-25) [2]
- **Context / Pricing / Weights:** 1M context, 33k max output, $0.15/$0.50 per 1M tokens; 328.34 GB FP8 safetensors [2]

## Basic facts

- **Model Name:** Hydra 1 Flash (perplexity-ai/hydra-1-flash) [5]
- **Developer:** Perplexity [2]
- **Release Date:** December 16, 2026 [2]
- **Base Model:** zai-org/GLM-5.3-Flash (321B MoE) [5]
- **Architecture (config.json):** Glm5NextForConditionalGeneration (45 layers, hidden 4096, 288 routed / 1 shared expert, 8 active) [7]
- **Weight Format / Size:** FP8 safetensors (62 shards, 328.34 GB / 305.79 GiB; repo total 328.37 GB) [7]
- **License:** MIT License (Hugging Face weights) [6]
- **Context / Max Output:** 1M context (1,048,576 pos. embeddings) / 33k output (32,768 eval setting) [2]
- **Token Cost (Vals AI):** $0.15 input / $0.50 output per 1M tokens [2]
- **Input Modalities (Vals AI):** Text only (image, video, file marked unsupported) [2]
- **Research Paper:** arXiv:2612.35149 (preprint, submitted 2026-12-21) [1]

## Release, licensing, and preprint status

Perplexity released **Hydra 1 Flash** (`perplexity-ai/hydra-1-flash`) on **December 16, 2026** as an open-weight research model licensed under the **MIT License**, verified in the Hugging Face model card and `LICENSE` file.[2][5][6] The accompanying agent harness and interactive CLI are published at `github.com/perplexityai/hydra`.[4][9] Independent trade publication TMC Insight covered the release on December 17, 2026, noting Perplexity's push to reduce multi-agent research costs with an open-weight MIT model.[3]

Its accompanying technical paper, *Hydra: Scaling Multi-Agent Reinforcement Learning for Research* (`arXiv:2612.35149`, authored by Arnav Gudibande and nine co-authors), was submitted on **December 21, 2026**.[1] The paper is a **preprint prior to peer review**, so its internal methodology claims and research findings are attributed to Perplexity's authors rather than peer-reviewed consensus.[1]

## Base model, architecture, and Hugging Face weight files

Hugging Face metadata tags confirm Hydra 1 Flash is derived from **`zai-org/GLM-5.3-Flash`** (`base_model:quantized:zai-org/GLM-5.3-Flash`, `glm5_next`, `fp8`, `safetensors`).[5][8] Its `config.json` specifies `Glm5NextForConditionalGeneration` with FP8 quantization (`weight_block_size: [128, 128]`, dynamic activations) and a text backbone containing **45 layers**, hidden size **4,096**, **288 routed experts** (**8 active experts per token** plus **1 shared expert**), `max_position_embeddings: 1,048,576`, and vocabulary size `154,880`.[7]

The Hugging Face repository (`74` files total) distributes **62 `.safetensors` shard files totaling 328,337,455,904 bytes (328.34 GB / 305.79 GiB)** on disk; total repository size across all files is **328,366,460,197 bytes (328.37 GB / 305.82 GiB)**.[7] Runtime VRAM requirements depend on serving framework, KV-cache length, and batch size and are not listed in the Hugging Face file metadata.

## Training scale and Perplexity's self-reported claims

According to Perplexity's blog post and `arXiv:2612.35149`, Hydra trains teams of agents sharing the same policy weights inside code-execution sandboxes where each agent runs web searches, parses retrieved pages, and coordinates with peers through direct messaging and a shared workspace.[1][4] For table-based tasks, Perplexity states that solvers and graders share the same table and solvers can submit an explicit `unverified` verdict to discourage guessing.[4]

All training-compute and internal-benchmark figures below come from **Perplexity's own blog and preprint**:[1][4]

- **Compute and tokens:** Perplexity reports training the 321B MoE model in its final asynchronous RL run on **1,000 NVIDIA GB300 GPUs for roughly five days**, using more than **200 billion tokens** across up to **12,000 concurrent live-web sandboxes**, **70,000+ tasks**, and **300,000+ long-horizon rollouts**; total experimentation across a month consumed roughly **43 trillion tokens**.[1][4]
- **Internal benchmarks:** The preprint claims Hydra advances the quality-cost Pareto frontier on **`WANDR`**, **`DSQA-300`**, and **`BrowseComp-300`** (stating BrowseComp-300 and DSQA-300 were outside the training mixture).[1][4]
- **Cost-comparison claim:** Perplexity's blog (also cited by TMC Insight) claims that on `WANDR` at high reasoning effort, Hydra 1 Flash matches Claude Opus 5.5 at under one-fifth the total per-task cost (counting tokens, search, and retrieval).[3][4]

## Independent Vals AI evaluation and API specifications

Unlike Perplexity's internal suites, **Vals AI** lists independent evaluations and standardized pricing specifications for Perplexity Hydra 1 Flash (provider: Perplexity; `temperature: 1`, `top_p: 1`, `max_output_tokens: 32,768`, `reasoning_effort: high`).[2]

| Metric / Benchmark (Vals AI) | Score / Value | Rank | Cost per test | Latency |
| --- | --- | --- | --- | --- |
| **Legal Research Bench v2** | 55.77% (±3.45) | **#13 / 54** | $0.09 | 4m 41s |
| **Finance Agent v2.1** | 63.52% (±2.05) | **#26 / 60** | $0.06 | 94.47s |
| **Overall displayed accuracy** | 59.64% | N/A | N/A | 3m 8s avg. |
| **Context / Max Output** | 1M / 33k tokens | N/A | $0.15 in / $0.50 out (per 1M) | N/A |
| **Input modalities** | Text only | N/A | Image, video, file unsupported | N/A |

Perplexity's preprint and TMC Insight note that its Legal Research Bench v2 score placed **first among open-weight models** on that benchmark without specialized legal training.[1][3] Its lower overall ranking on Finance Agent v2.1 (#26 of 60) indicates performance varies substantially across domains.[2]

## Unconfirmed items and limitations

As of December 25, 2026, several aspects remain unconfirmed in the cited sources:

- **Peer review:** `arXiv:2612.35149` is a preprint and has not undergone formal journal or conference peer review.[1]
- **Independent reproduction of internal suites:** `WANDR`, `DSQA-300`, `BrowseComp-300`, and the GB300 training-cost figures have not been independently reproduced by third-party evaluators.[1][4]
- **Exact local VRAM requirements:** Only the Hugging Face disk footprint (`328.34 GB` across 62 FP8 safetensors shards) is directly listed; exact GPU VRAM needed under specific KV-cache lengths and multi-agent concurrency is unconfirmed.[7]
- **Non-text inputs:** Vals AI lists image, video, and file uploads as unsupported in the evaluated Perplexity endpoint.[2]

## Frequently asked questions

### What base model and license does Perplexity Hydra 1 Flash use?

Hydra 1 Flash is post-trained from zai-org/GLM-5.3-Flash (a 321B-parameter MoE model) and its model weights are released on Hugging Face under the MIT license, alongside an open-source research harness on GitHub. [5][6][8][9]

### How does Hydra 1 Flash perform on independent benchmarks?

On Vals AI's independent evaluations, Hydra 1 Flash scored 55.77% ± 3.45 (#13 of 54, $0.09 per test) on Legal Research Bench v2 and 63.52% ± 2.05 (#26 of 60, $0.06 per test) on Finance Agent v2.1. Perplexity and TMC Insight note it ranked first among open-weight models on Legal Research Bench v2, while its broader rank on Finance Agent v2.1 was lower. [1][2][3]

### How much disk space do the Hydra 1 Flash weights take?

The FP8 Hugging Face checkpoint contains 62 safetensors shards totaling 328.34 GB (305.79 GiB) on disk, or 328.37 GB (305.82 GiB) across all 74 repository files. Exact runtime GPU VRAM requirements depend on serving setup and context length and are not stated in the file metadata. [7]

### What are Hydra 1 Flash's context length, pricing, and supported inputs?

Vals AI lists a 1M token context window, 33k max output tokens (32,768 in benchmark settings), API pricing of $0.15 per 1M input tokens and $0.50 per 1M output tokens, and text-only input (image, video, and file inputs are marked unsupported). [2]

### Is the Hydra 1 Flash research paper peer-reviewed?

No. arXiv:2612.35149 (submitted December 21, 2026) is a preprint prior to peer review, and Perplexity's GB300 training-cost figures and WANDR, DSQA-300, and BrowseComp-300 results are company-reported claims rather than independently reproduced evaluations. [1][4]

## Quotable sentences

- Perplexity released Hydra 1 Flash (perplexity-ai/hydra-1-flash) on December 16, 2026 under the MIT license, post-trained from the 321B MoE base model zai-org/GLM-5.3-Flash. [2][5][6][8]
- arXiv:2612.35149 (submitted December 21, 2026) is a preprint prior to peer review. [1]
- Hugging Face metadata records 62 FP8 safetensors shards totaling 328.34 GB (305.79 GiB) on disk, with 45 layers, 288 routed experts (8 active/token), and max_position_embeddings of 1,048,576. [7]
- Perplexity self-reports training on 1,000 NVIDIA GB300 GPUs for roughly five days (>200B RL tokens; ~43T tokens across a month of experiments) and advancing the Pareto frontier on WANDR, DSQA-300, and BrowseComp-300. [1][4]
- On independent Vals AI benchmarks (as of December 25, 2026), Hydra 1 Flash scored 55.77% ± 3.45 (#13/54, $0.09/test) on Legal Research Bench v2 and 63.52% ± 2.05 (#26/60, $0.06/test) on Finance Agent v2.1, with 1M context, 33k max output, $0.15/$0.50 per 1M tokens, and text-only input. [2]

## Timeline

- 2026-12-16: Perplexity released Hydra 1 Flash (MIT license) on Hugging Face alongside the open-source Hydra harness on GitHub. [2][5][9]
- 2026-12-17: TMC Insight published independent industry coverage of Hydra 1 Flash's cost-efficiency claims and Legal Research Bench v2 result. [3]
- 2026-12-21: Perplexity researchers submitted the preprint arXiv:2612.35149 ('Hydra: Scaling Multi-Agent Reinforcement Learning for Research'). [1]

## Sources

1. Hydra: Scaling Multi-Agent Reinforcement Learning for Research (arXiv:2612.35149). arXiv. published 2026-12-21. https://arxiv.org/abs/2612.35149 (checked 2026-12-25; tier 2: academic or news)
2. Perplexity Hydra 1 Flash Benchmarks and Cost. Vals AI. published 2026-12-16. https://www.vals.ai/models/perplexity_hydra-1-flash (checked 2026-12-25; tier 2: academic or news)
3. Perplexity Releases Hydra 1 Flash to Cut AI Research Costs. TMC Insight (TMCnet). published 2026-12-17. https://insight.tmcnet.com/insight/perplexity-releases-hydra-1-flash-to-cut-ai-research-costs-ba0e05 (checked 2026-12-25; tier 2: academic or news)
4. Hydra: Multi-agent reinforcement learning for research. Perplexity AI. published 2026-12-16. https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research (checked 2026-12-25; tier 3: official site)
5. perplexity-ai/hydra-1-flash (Model Card). Hugging Face. published 2026-12-16. https://huggingface.co/perplexity-ai/hydra-1-flash (checked 2026-12-25; tier 3: official site)
6. perplexity-ai/hydra-1-flash LICENSE. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/LICENSE (checked 2026-12-25; tier 3: official site)
7. perplexity-ai/hydra-1-flash config.json. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/config.json (checked 2026-12-25; tier 3: official site)
8. zai-org/GLM-5.3-Flash (Base Model Card). Hugging Face. https://huggingface.co/zai-org/GLM-5.3-Flash (checked 2026-12-25; tier 3: official site)
9. perplexityai/hydra (GitHub Repository). GitHub / Perplexity AI. https://github.com/perplexityai/hydra (checked 2026-12-25; tier 3: official site)

## Cite this page

Mimirwiki. "Hydra 1 Flash (Perplexity)." Version 0ffa39ea, 2026-12-25. https://mimirwiki.com/wiki/hydra-1-flash
---

Canonical page: [https://mimirwiki.com/wiki/hydra-1-flash](https://mimirwiki.com/wiki/hydra-1-flash)
