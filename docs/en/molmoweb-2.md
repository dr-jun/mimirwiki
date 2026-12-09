---
title: "MolmoWeb 2"
subtitle: "Open-recipe visual web agent family trained with reinforcement learning by Ai2"
canonical_url: https://mimirwiki.com/wiki/molmoweb-2
language: en
page_class: entity
revision_sha256: f008eb6cc7f32a4df3fff4dc75224134e4c25d006fec36c20ce55514d63e3f65
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/molmoweb-2.md
  txt: https://mimirwiki.com/wiki/molmoweb-2.txt
  json: https://mimirwiki.com/wiki/molmoweb-2.json
  jsonld: https://mimirwiki.com/wiki/molmoweb-2.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/molmoweb-2
  ja: https://mimirwiki.com/ja/wiki/molmoweb-2
  zh: https://mimirwiki.com/zh/wiki/molmoweb-2
  es: https://mimirwiki.com/es/wiki/molmoweb-2
  de: https://mimirwiki.com/de/wiki/molmoweb-2
  fr: https://mimirwiki.com/fr/wiki/molmoweb-2
  pt: https://mimirwiki.com/pt/wiki/molmoweb-2
  ru: https://mimirwiki.com/ru/wiki/molmoweb-2
  it: https://mimirwiki.com/it/wiki/molmoweb-2
  hi: https://mimirwiki.com/hi/wiki/molmoweb-2
  ar: https://mimirwiki.com/ar/wiki/molmoweb-2
---

> Canonical page: [https://mimirwiki.com/wiki/molmoweb-2](https://mimirwiki.com/wiki/molmoweb-2)

# MolmoWeb 2

> MolmoWeb 2 is an open visual web agent family in 4B, 9B, and 27B sizes released by the Allen Institute for AI (Ai2) on December 2, 2026 under the Apache-2.0 license. Built on Qwen3.5 and Qwen3.6 multimodal backbones with two-stage supervised fine-tuning and live-website reinforcement learning, it releases weights, datasets, training code, and evaluation tools.

MolmoWeb 2 is a family of open-recipe visual web agents released by the Allen Institute for AI (Ai2) on December 2, 2026 in 4B, 9B, and 27B parameter sizes. Given a natural-language task, a MolmoWeb 2 agent observes browser screenshots and outputs browser actions such as clicking, typing, scrolling, and navigating as structured tool calls.

**Also known as:** MolmoWeb2, 몰모웹 2

## Key facts

- **Developer:** Allen Institute for AI (Ai2) [1]
- **Release date:** 2026-12-02 [1]
- **Model sizes:** 4B, 9B, and 27B parameters [2]
- **License:** Apache-2.0 (as of 2026-12-07) [3]

## Basic facts

- **Developer:** Allen Institute for AI (Ai2), with UW and CMU co-authors [2]
- **Release date:** 2026-12-02 [1]
- **Predecessor:** MolmoWeb (released 2026-03-24) [6]
- **Model sizes:** 4B (Qwen3.5-4B), 9B (Qwen3.5-9B), 27B (Qwen3.6-27B) [5]
- **Input modality:** Task text, last 30 text steps, current screenshot [5]
- **Output format:** Thought plus one computer_use tool call (0-1000 coords) [5]
- **License:** Apache-2.0 (as of 2026-12-07) [3]
- **Repository:** github.com/allenai/molmoweb [5]

## MolmoWeb 2 overview and release lineage

MolmoWeb 2 was announced by the Allen Institute for AI (Ai2) on December 2, 2026 as the successor to the original MolmoWeb open visual web agent introduced on March 24, 2026 (whose full codebase followed on April 10, 2026).[1][6] Whereas the first MolmoWeb release focused on learning browser automation from demonstrations, MolmoWeb 2 adds live-website reinforcement learning (RL) and expanded safety training while keeping the entire training recipe open.[1][2]

Ai2 released model weights for three sizes (4B, 9B, and 27B), intermediate Stage 1 and Stage 2 checkpoints on Hugging Face, training datasets, data-generation pipelines, training scripts, and an evaluation harness in the `allenai/molmoweb` GitHub repository under the Apache-2.0 license.[1][3][4][5] The earlier MolmoWeb 1 code remains frozen at tag `v1.0` and branch `molmoweb1`.[5]

## MolmoWeb 2 architecture, data, and reinforcement learning

MolmoWeb 2 models are built on Qwen multimodal base models: MolmoWeb2-4B uses Qwen3.5-4B, MolmoWeb2-9B uses Qwen3.5-9B, and MolmoWeb2-27B uses Qwen3.6-27B.[5] At each step during execution, the agent receives the natural-language task, the previous 30 steps as text, and the current browser screenshot, then emits a thought followed by one `computer_use` tool call with click coordinates normalized to a 0-1000 scale.[5]

Training proceeds in three stages: supervised fine-tuning (SFT) Stage 1, SFT Stage 2, and asynchronous reinforcement learning on live websites.[2][5] The released SFT datasets comprise MolmoWebMix2 (62K web trajectories covering long-tail sites, multi-website tasks, and safety refusals), MolmoWebMix2-Grounding (71K pointing and web element grounding examples), and MolmoWebMix2-VQA (71K screenshot question-answering examples).[5] In the technical report, the authors state that an asynchronous RL loop paired with a single-call LLM judge reward runs about 3x faster per step and accounts for the largest benchmark gains.[2]

## MolmoWeb 2 benchmark evaluations and conditions

MolmoWeb 2 evaluations reported by Ai2 use the Browser Use environment with a 1280x720 viewport, up to 100 steps per task, sampling temperature 0.7, and `top_p` 0.8, with each benchmark run once and judged three times to report an average.[5] For MolmoWeb2-27B (RL), the Online-Mind2Web and Odysseys results were judged by the respective benchmark authors for official leaderboards.[5]

| Model (RL) | WebVoyager | Online-Mind2Web | DeepShop | WebTailBench2 (proc / out) | Odysseys (avg / perfect) |
| --- | --- | --- | --- | --- | --- |
| MolmoWeb2-4B | 89.1% | 60.3% | 62.4% | 55.3% / 34.2% | 55.3% / 30.5% |
| MolmoWeb2-9B | 88.5% | 66.8% | 65.8% | 52.7% / 34.5% | 63.2% / 38.5% |
| MolmoWeb2-27B | 94.2% | 75.3% | 68.4% | 67.2% / 41.6% | 73.3% / 46.0% |

On the 27B model, RL raised Online-Mind2Web success from 64.8% (SFT Stage 2) to 75.3% and Odysseys perfect task completion from 37.8% to 46.0%.[2][5] Ai2 reports that MolmoWeb2-27B outperforms prior open-recipe web agents on these benchmarks and is competitive with GLM-5.3-Flash, Gemini 2.5 Computer Use, GPT-5.4, and Claude Opus 4.6's reported 44.5% on Odysseys; independent third-party reproduction across other live websites remains outside the release documents.[1][2]

## MolmoWeb 2 safety training and software requirements

MolmoWeb 2 incorporates refusal training examples during SFT so the agent declines harmful requests such as facilitating fraud or spreading misinformation.[1][2] According to the technical report, adding refusal data increased MolmoWeb2-27B's refusal rate on WebTailBench-Refusals from 61.9% to 95.5% and raised its SafeArena safety score from 38.3 to 55.8.[2]

Local execution of the `allenai/molmoweb` codebase requires Python 3.10 to 3.12 (`>=3.10,<3.13`), `uv`, and Playwright Chromium for browser control.[5] Ai2 notes that serving the model weights on a GPU machine uses vLLM (tested with vLLM 0.19.1 and `transformers` 5.18.0 as of the repository documentation).[5]

## Frequently asked questions

### What is MolmoWeb 2?

MolmoWeb 2 is an open-recipe family of visual web agents in 4B, 9B, and 27B parameter sizes released by the Allen Institute for AI (Ai2) on December 2, 2026. It automates multi-step web browsing by reading screenshots and issuing structured browser tool calls. [1][3]

### How does MolmoWeb 2 interact with web pages?

At each step, MolmoWeb 2 takes the natural-language goal, the last 30 steps as text, and the current browser screenshot, then outputs a thought and one computer_use tool call using 0-1000 normalized screen coordinates for actions like clicking, typing, scrolling, or visiting URLs. [3][5]

### What role did reinforcement learning play in MolmoWeb 2?

According to Ai2's technical report, asynchronous reinforcement learning on live websites with a single-call LLM judge reward sped up training by about 3x per step and lifted MolmoWeb2-27B from 64.8% to 75.3% on Online-Mind2Web and from 37.8% to 46.0% perfect completion on Odysseys. [2]

### Are MolmoWeb 2 weights and training datasets open source?

Yes. Ai2 released the 4B, 9B, and 27B weights, intermediate SFT checkpoints, training datasets (MolmoWebMix2, Grounding, and VQA), training code, and evaluation harness under the Apache-2.0 license on Hugging Face and GitHub. [1][3][4][5]

## Quotable sentences

- Ai2 released MolmoWeb 2 on December 2, 2026 in 4B, 9B, and 27B parameter sizes under the Apache-2.0 license. [1][3]
- MolmoWeb2-4B, MolmoWeb2-9B, and MolmoWeb2-27B are based on Qwen3.5-4B, Qwen3.5-9B, and Qwen3.6-27B, respectively. [5]
- Ai2 reports that MolmoWeb2-27B (RL) achieves 94.2% on WebVoyager, 75.3% on Online-Mind2Web, 68.4% on DeepShop, and 46.0% perfect task completion on Odysseys. [2][5]
- Asynchronous reinforcement learning on live websites raised MolmoWeb2-27B from 64.8% to 75.3% on Online-Mind2Web and from 37.8% to 46.0% perfect completion on Odysseys. [2]
- Adding refusal data during SFT raised MolmoWeb2-27B's WebTailBench-Refusals rate from 61.9% to 95.5% and its SafeArena score from 38.3 to 55.8. [2]

## Timeline

- 2026-03-24: Ai2 releases the first-generation MolmoWeb open visual web agent. [6]
- 2026-04-10: Ai2 releases the full MolmoWeb 1 codebase, annotation tool, and evaluation harness. [6]
- 2026-12-02: Ai2 announces MolmoWeb 2 in 4B, 9B, and 27B sizes along with its technical report, datasets, and code. [1][2][4]
- 2026-12-05: Ai2 updates the MolmoWeb2-4B model card on Hugging Face with full training and evaluation details. [3]

## Sources

1. Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning. Allen Institute for AI (Ai2). published 2026-12-02. https://allenai.org/blog/molmoweb2 (checked 2026-12-07; tier 3: official site)
2. MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning. Allen Institute for AI (Ai2), University of Washington, Carnegie Mellon University. published 2026-12. https://allenai.org/papers/molmoweb2 (checked 2026-12-07; tier 2: academic or news)
3. allenai/molmoweb2_4B model card. Allen Institute for AI (via Hugging Face). published 2026-12-05. https://huggingface.co/allenai/molmoweb2_4B (checked 2026-12-07; tier 3: official site)
4. MolmoWeb2 Hugging Face model collection. Allen Institute for AI (via Hugging Face). published 2026-12-02. https://huggingface.co/collections/allenai/molmoweb2 (checked 2026-12-07; tier 3: official site)
5. allenai/molmoweb GitHub repository. Allen Institute for AI (via GitHub). https://github.com/allenai/molmoweb (checked 2026-12-07; tier 3: official site)
6. MolmoWeb: An open agent for automating web tasks. Allen Institute for AI (Ai2). published 2026-03-24. https://allenai.org/blog/MolmoWeb (checked 2026-12-07; tier 3: official site)

## Cite this page

Mimirwiki. "MolmoWeb 2." Version f008eb6c, 2026-12-07. https://mimirwiki.com/wiki/molmoweb-2
---

Canonical page: [https://mimirwiki.com/wiki/molmoweb-2](https://mimirwiki.com/wiki/molmoweb-2)
