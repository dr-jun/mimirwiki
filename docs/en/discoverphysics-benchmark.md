---
title: "DiscoverPhysics"
subtitle: "The test that asks AI models to find the laws of made-up worlds"
canonical_url: https://mimirwiki.com/wiki/discoverphysics-benchmark
language: en
page_class: entity
revision_sha256: f806f73ecc13bbc9a9bd7540047aaf64f140263e09f1eb83aacfaf00720e16bb
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/discoverphysics-benchmark.md
  txt: https://mimirwiki.com/wiki/discoverphysics-benchmark.txt
  json: https://mimirwiki.com/wiki/discoverphysics-benchmark.json
  jsonld: https://mimirwiki.com/wiki/discoverphysics-benchmark.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/discoverphysics-benchmark
  ja: https://mimirwiki.com/ja/wiki/discoverphysics-benchmark
  zh: https://mimirwiki.com/zh/wiki/discoverphysics-benchmark
  es: https://mimirwiki.com/es/wiki/discoverphysics-benchmark
  de: https://mimirwiki.com/de/wiki/discoverphysics-benchmark
  fr: https://mimirwiki.com/fr/wiki/discoverphysics-benchmark
  pt: https://mimirwiki.com/pt/wiki/discoverphysics-benchmark
  ru: https://mimirwiki.com/ru/wiki/discoverphysics-benchmark
  it: https://mimirwiki.com/it/wiki/discoverphysics-benchmark
  hi: https://mimirwiki.com/hi/wiki/discoverphysics-benchmark
  ar: https://mimirwiki.com/ar/wiki/discoverphysics-benchmark
---

> Canonical page: [https://mimirwiki.com/wiki/discoverphysics-benchmark](https://mimirwiki.com/wiki/discoverphysics-benchmark)

# DiscoverPhysics

> DiscoverPhysics is a test that asks AI models to find the hidden laws of 22 made-up worlds by running experiments. On the leaderboard of November 7, 2026, Claude Fable 5 and Claude Opus 5.5 share first place. Each passes 72.7% of the worlds within five tries. Claude Sonnet 5.5 follows with 59.1%, Claude Opus 4.7 with 50.0%, GPT-5.5 with 36.4% and GLM-5.2 with 27.3%. Even the best models fail in worlds that hide something, such as invisible particles or extra dimensions.

DiscoverPhysics is a test for AI models. Each model runs experiments in a computer-made world whose physics differs from ours, and it must work out the hidden law. Researchers released it in May 2026 to see whether AI reasons about new situations or only repeats what it has learned.

**Also known as:** DiscoverPhysics benchmark, DiscoverPhysics leaderboard, AI physics discovery benchmark, arXiv:2605.26087

## Key facts

- **Simulated worlds:** 22 (11 public, 11 private) (as of 2026-12-28) [2]
- **Best result within five tries:** 72.7%: Claude Fable 5 and Claude Opus 5.5 (as of 2026-11-07) [3]
- **Best result in one try:** 57.5%: Claude Fable 5 (as of 2026-11-07) [3]
- **Pass mark:** Prediction error below 0.1 and explanation score of at least 0.9 (as of 2026-12-28) [2]
- **Paper:** arXiv 2605.26087, first posted May 25, 2026, revised December 10, 2026 (as of 2026-12-28) [1]
- **License:** MIT (code and leaderboard site) (as of 2026-12-28) [3]

## Basic facts

- **Name:** DiscoverPhysics [1]
- **Type:** Benchmark for AI models [1]
- **Authors:** Matt L. Wiemann, Lindsay M. Smith, Peter Melchior, Siddharth Mishra-Sharma, Andrew Gordon Wilson, Pavel Izmailov, Carolina Cuesta-Lázaro [1]
- **First released:** May 25, 2026 (arXiv) [1]
- **Latest paper revision:** December 10, 2026 (version 3) [1]
- **Leaderboard update:** November 7, 2026, 16 models [3]
- **Worlds:** 22 (11 public, 11 private) [2]
- **Rounds of experiments:** Up to 16 [2]
- **Pass mark:** Prediction error below 0.1 and explanation score of at least 0.9 [2]
- **License:** MIT License (benchmark code and leaderboard site) [3]

## What DiscoverPhysics is

DiscoverPhysics is a test for large language models, the AI systems behind chatbots.[1] These models already do well on physics questions. It is hard to tell whether they reason or only recall what they have learned.[1] DiscoverPhysics uses 22 computer-made worlds whose physics differs from ours, so a memorized textbook law does not give the answer.[1][2]

Seven researchers wrote the paper, which appeared on arXiv on May 25, 2026.[1][5] The arXiv page lists it under the Evaluations and Datasets track of NeurIPS 2026, an AI research conference.[1] Eleven worlds are public, and eleven stay private to keep the test valid.[2] These are examples of the public ones:

| World | What is different |
| --- | --- |
| gravity | A plain pull in a flat, two-dimensional world[2] |
| yukawa | A pull that fades very quickly with distance[2] |
| dark matter | Invisible particles that also pull[2] |
| three species | Three hidden kinds of particles, one of which pushes away[2] |
| hubble | An extra push outward that depends on position[2][4] |
| ether | An extra drift in one direction[2][4] |
| oscillator | A pull that turns into a push and back over time[2][4] |

## How the test works

The AI model has to plan its own experiments. It is not told the name or the law of the world.[2][3] One test runs like this: 1. The model chooses where particles start and how fast they move.[2] 2. A simulator returns the paths of the particles, with 5% noise added.[2] 3. The model studies the result and plans the next experiment. It has up to 16 rounds.[2] 4. The model submits a written explanation and Python code for the law it found.[2]

Two checks decide the result. The code must predict the paths of new particles with an error below 0.1.[2][3] The written explanation must score at least 0.9 out of 1.[2][3] Another AI model, Claude Opus 4.6, gives that score with a grading guide written by experts.[2] A world counts as passed only when both conditions are met.[2][3]

The leaderboard shows the share of worlds passed in one try (pass@1) and within five tries (pass@5).[3]

## Scores of 16 AI models

The official leaderboard listed 16 models on November 7, 2026, and the table below gives its figures.[3] By calculation, 72.7% equals 16 of the 22 worlds. The explanation score is an average from 0 to 1.[3]

| Model | Passed in one try (%) | Passed within five tries (%) | Explanation score |
| --- | --- | --- | --- |
| Claude Fable 5 | 57.5 | 72.7 | 0.83 |
| Claude Opus 5.5 | 48.6 | 72.7 | 0.78 |
| Claude Sonnet 5.5 | 35.1 | 59.1 | 0.74 |
| Claude Opus 4.7 | 26.4 | 50.0 | 0.61 |
| GPT-5.5 | 21.7 | 36.4 | 0.59 |
| GLM-5.2 | 16.5 | 27.3 | 0.62 |
| Claude Opus 4.8 | 14.7 | 27.3 | 0.58 |
| Qwen3.5-397B-A17B | 4.5 | 9.1 | 0.33 |
| Kimi-K2.5 | 2.6 | 9.1 | 0.29 |
| Claude Sonnet 4.6 | 1.8 | 9.1 | 0.27 |
| GPT-5.4 | 0.9 | 4.5 | 0.29 |
| Qwen3-235B-A22B | 0.9 | 4.5 | 0.23 |
| Claude Haiku 4.5 | 0.0 | 0.0 | 0.23 |
| gpt-oss-120b | 0.0 | 0.0 | 0.22 |
| gpt-oss-20b | 0.0 | 0.0 | 0.14 |
| Llama 3.3 70B | 0.0 | 0.0 | 0.10 |

The paper's main table, revised on December 10, 2026, covers 13 models.[2] GLM-5.2, gpt-oss and Llama 3.3 are among the open models, whose files anyone can download.[2] The authors found that open models lag well behind commercial ones.[1] GPT-5.5 and Claude Opus 4.7 ran at their default settings, so higher settings could raise their scores.[2]

## Where AI models fail

Even the best models fail in worlds that hide something.[1] The leaderboard shows how well Claude Fable 5, the model with the highest average explanation score, explained each public world.[3]

| World | Explanation score of Claude Fable 5 |
| --- | --- |
| gravity | 1.00[3] |
| yukawa (pull that fades quickly) | 1.00[3] |
| hubble (push outward) | 1.00[3] |
| coulomb | 0.98[3] |
| three species | 0.94[3] |
| oscillator | 0.92[3] |
| ether | 0.90[3] |
| circle | 0.70[3] |
| dark matter (invisible particles) | 0.56[3] |
| extra dimensions | 0.50[3] |
| fractional (unusual change with distance) | 0.48[3] |

A good prediction does not always come with a good explanation.[1] GPT-5.5 had one of the lowest prediction errors but usually did not get the highest explanation scores.[2] The authors read this as fitting the data without fully understanding it.[2]

## Limits of the test and how to try it

The authors name these limits of DiscoverPhysics:[2] - The worlds are small, contain few particles and were designed by people.[2] - The pass marks of 0.1 and 0.9 are somewhat arbitrary.[2] - Training that raises the score may not help with scientific discovery in general.[2]

An AI model also grades the explanations. The authors graded all 1,481 stored explanations again with three other AI models, and the ranking stayed almost the same.[2] Claude Fable 5 came first with every judge.[2] In a smaller check, a human expert gave slightly lower scores than the AI judges.[2]

The code is on GitHub under the MIT license and runs in Python.[4] The full set with the private worlds is available on request.[2][3] An earlier test, NewtonBench, has 324 tasks in 12 areas of physics and changes known laws.[2][6] The DiscoverPhysics authors say NewtonBench keeps the general form of those laws.[2]

## Frequently asked questions

### What is DiscoverPhysics?

DiscoverPhysics is a test for AI models that was released in May 2026. A model runs experiments in a computer-made world and must work out its hidden law of motion. The laws differ from real physics, so the model cannot simply recall a textbook answer. [1][2]

### Which AI model does best on DiscoverPhysics?

Claude Fable 5 and Claude Opus 5.5 share first place on the DiscoverPhysics leaderboard of November 7, 2026. Each passes 72.7% of the worlds within five tries. In a single try, Claude Fable 5 passes 57.5% and Claude Opus 5.5 passes 48.6%. [3]

### How many worlds are in DiscoverPhysics?

DiscoverPhysics has 22 worlds. Eleven are public, such as gravity, dark matter and extra dimensions. The other eleven are private to keep the test valid. [2][3]

### How is DiscoverPhysics scored?

DiscoverPhysics uses two checks. The model's code must predict the paths of new particles with an error below 0.1. Its written explanation must score at least 0.9 out of 1 from an AI judge that follows a guide written by experts. [2][3]

### What do AI models get wrong on DiscoverPhysics?

AI models most often fail in DiscoverPhysics worlds that hide something. Examples are invisible particles and extra dimensions. Some models also predict the motion well but explain the law poorly. [1][2][3]

### Is DiscoverPhysics open source?

Yes. The DiscoverPhysics code and the 11 public worlds are on GitHub under the MIT license. The 11 private worlds are not public, and researchers can request access to the full set. [2][3][4]

## Quotable sentences

- DiscoverPhysics is a test for AI models with 22 simulated worlds (11 public, 11 private). Its paper was posted on arXiv on May 25, 2026. [1][2]
- On the DiscoverPhysics leaderboard of November 7, 2026, Claude Fable 5 and Claude Opus 5.5 share first place, each passing 72.7% of the worlds within five tries. [3]
- A model passes a DiscoverPhysics world only when its prediction error is below 0.1 and its explanation score is at least 0.9. [2][3]
- On DiscoverPhysics, Claude Fable 5 scored 1.00 for explaining gravity, 0.56 for dark matter, 0.50 for extra dimensions and 0.48 for the fractional world. [3]
- The DiscoverPhysics authors found that a good prediction does not guarantee a good explanation. [1][2]
- GLM-5.2 is the best open model on the DiscoverPhysics leaderboard of November 7, 2026, passing 27.3% of the worlds within five tries. [1][3]
- The DiscoverPhysics code and leaderboard site use the MIT license, and the 11 private worlds are available only on request. [2][3][4]

## Timeline

- 2025-10-08: NewtonBench, an earlier test of whether AI can find physical laws, is posted on arXiv. [6]
- 2026-05-25: The first version of the DiscoverPhysics paper is posted on arXiv. [1]
- 2026-11-07: The leaderboard is updated and covers 16 models. [3]
- 2026-12-10: The third version of the paper reports results for 13 models in its main table. [1][2]

## Sources

1. [2605.26087] DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. arXiv. published 2026-05-25. https://arxiv.org/abs/2605.26087 (checked 2026-12-28; tier 2: academic or news)
2. DiscoverPhysics: Benchmarking LLMs for out-of-the-box scientific thinking. arXiv. published 2026-12-10. https://arxiv.org/html/2605.26087v3 (checked 2026-12-28; tier 2: academic or news)
3. DiscoverPhysics - Benchmarking LLMs for scientific discovery. DiscoverPhysics Leaderboard. published 2026-11-07. https://sampsonml.github.io/DiscoverPhysicsLeaderboard/ (checked 2026-12-28; tier 3: official site)
4. GitHub - SampsonML/DiscoverPhysics. GitHub. https://github.com/SampsonML/DiscoverPhysics (checked 2026-12-28; tier 3: official site)
5. Paper page - DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. Hugging Face Papers. published 2026-05-25. https://huggingface.co/papers/2605.26087 (checked 2026-12-28; tier 3: official site)
6. [2510.07172] NewtonBench: Benchmarking Generalizable Scientific Law Discovery in LLM Agents. arXiv. published 2025-10-08. https://arxiv.org/abs/2510.07172 (checked 2026-12-28; tier 2: academic or news)

## Cite this page

Mimirwiki. "DiscoverPhysics." Version f806f73e, 2026-12-28. https://mimirwiki.com/wiki/discoverphysics-benchmark
---

Canonical page: [https://mimirwiki.com/wiki/discoverphysics-benchmark](https://mimirwiki.com/wiki/discoverphysics-benchmark)
