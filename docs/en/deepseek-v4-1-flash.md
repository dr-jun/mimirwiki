---
title: "DeepSeek-V4.1-Flash"
subtitle: "Open-weights multimodal Mixture-of-Experts model family by DeepSeek, updated to DeepSeek-V4.1-Flash-1214 and leading OpenRouter open-weight volume and Fireworks DeepSWE v1.1 in December 2026"
canonical_url: https://mimirwiki.com/wiki/deepseek-v4-1-flash
language: en
page_class: entity
revision_sha256: 9cc1aa2eaf59f6d15e1078a7f62275ce7601281766df658c19f3a70631d0bba8
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 14
alternates:
  md: https://mimirwiki.com/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/wiki/deepseek-v4-1-flash.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/wiki/deepseek-v4-1-flash](https://mimirwiki.com/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> Launched on September 10, 2026 (552B base plus 196B Engram parameters, 1M context) and updated to 1017 in October, DeepSeek-V4.1-Flash was upgraded to DeepSeek-V4.1-Flash-1214 on December 14, 2026 with unchanged deepseek-flash API pricing. OpenRouter's State of AI 2026 report (3.13 quadrillion tokens) shows V4.1 Flash 1017 handled 33% of software-implementation tokens from October 1 to November 30, 2026 while Claude Opus 5.5 took 3.5% of tokens and 27% of spend. On Fireworks' December 16 DeepSWE v1.1 leaderboard, 1214 ranked first at 80.0% ($0.16 per task).

DeepSeek-V4.1-Flash is an open-weights multimodal Mixture-of-Experts (MoE) model family released by DeepSeek under the MIT license for text and vision inputs, hosted via the API name deepseek-flash.

**Also known as:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, DeepSeek-V4.1-Flash-1017, deepseek-flash

## Key facts

- **Developer:** DeepSeek [1]
- **Latest Checkpoint:** DeepSeek-V4.1-Flash-1214 (Dec 14, 2026) (as of 2026-12-26) [1]
- **API Name & Pricing:** deepseek-flash (unchanged on Dec 14 update) (as of 2026-12-26) [2]
- **Architecture:** 552B base + 196B Engram (748B total); CED 8B input / 16B output active (OpenRouter) [7]
- **OpenRouter Share (Oct 1 to Nov 30, 2026):** V4.1 Flash 1017 led 29 of 37 tasks; 33% of software-implementation tokens (as of 2026-12-26) [9]
- **Fireworks DeepSWE v1.1 (Dec 16, 2026):** #1 DeepSeek V4.1 Flash (1214): 80.0% avg@3 at $0.16/task (as of 2026-12-26) [10]

## Basic facts

- **Model Family:** DeepSeek-V4.1-Flash [1]
- **Category:** Multimodal MoE language model (CED) [12]
- **License:** MIT (open weights on Hugging Face) [5]
- **API Model Name:** deepseek-flash (maps to 1214) [4]
- **Current Version:** DeepSeek-V4.1-Flash-1214 (Dec 14, 2026) [2]
- **Prior Version:** DeepSeek-V4.1-Flash-1017 (Oct 17, 2026) [2]
- **Technical Report:** arXiv:2609.19969 (September 17, 2026) [7]
- **Training Hardware:** Jointly trained on NVIDIA and Ascend 950DT GPUs [2]

## DeepSeek-V4.1-Flash architecture and parameter breakdown

DeepSeek introduced DeepSeek-V4.1-Flash on September 10, 2026 as a multimodal Mixture-of-Experts (MoE) model with native vision support, followed by its technical report on September 17, 2026 (arXiv:2609.19969) and the 1017 checkpoint on October 17, 2026.[1][7] The technical report specifies **552 billion base parameters** and **196 billion Engram parameters** (748 billion combined total), with a 1 million-token context window and up to 384K output tokens on the hosted API.[4][7] OpenRouter's model listings further describe the family as DeepSeek's first built on a Causal Encoder-Decoder (CED) architecture that activates **8B parameters on input and 16B on output** from the 552B backbone, paired with compressed KV caching.[12][13]

In early December 2026, Axel Labs also demonstrated running the 1017 weights (748B combined parameters in original FP8 + MXFP4 precision) on a single 24GB RTX 4090 GPU paired with an AMD EPYC 9534 CPU and 468.1 GiB of resident host RAM.[8]

## DeepSeek-V4.1-Flash-1214 update, benchmarks, and computer use

On December 14, 2026, DeepSeek replaced the 1017 version with `DeepSeek-V4.1-Flash-1214` across Web, App, and API, noting that the model was jointly trained on NVIDIA and Ascend 950DT GPUs and published under the MIT license on Hugging Face.[1][2][5] API callers continue to use `deepseek-flash` with unchanged pricing and support for both thinking (default) and non-thinking modes, vision, and tool calls.[2][4][6]

| Benchmark (Company Reported) | DeepSeek-V4.1-Flash-1214 | Reported Test Condition | Source |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | Coding agent scores obtained with Claude Code harness | [2] |
| Terminal Bench Science 0.1 | 46.5 | DeepSeek Dec 14 change log | [2] |
| SWE-sweep | 13.1 | Coding agent scores obtained with Claude Code harness | [2] |
| OSWorld V2.1 | 83.3 | Official offline subset (82 tasks, no internet access) | [2] |
| THU-ResearchMath | 65.7 | Private 65-problem set from Tsinghua University | [2] |

DeepSeek stated that `1214` reduces end-to-end wall-clock time via parallel tool calling at comparable output lengths and strengthens long-horizon computer use.[1][2] DeepSeek's computer-use guide explicitly separates the model's screen reasoning and action planning from the external agent framework and local executor that holds permissions and performs actual desktop actions.[1][3]

## 2026 usage scale and agentic share on OpenRouter

OpenRouter's *State of AI 2026* report (covering **3.13 quadrillion tokens** and **209 billion requests** from December 2025 through November 2026) documents a sharp shift toward autonomous agents and low-cost open-weight models.[9] Weekly platform volume climbed from **5.4 trillion tokens** (week of December 1, 2025) to **250 trillion tokens** (last full week of November 2026), while paid tokens grew **52x**, paid spend grew **8.4x**, and the average price per million paid tokens fell **84%** from **$0.88 to $0.14**.[9] Agentic API keys overtook human tokens during the week of **February 2, 2026** (with **February 6** marking the first single day agents exceeded humans), reaching **79% of tokens**, **54% of spend**, and **21% of requests** in November (up from 19% of tokens in December 2025).[9] Cache reads for agentic input tokens climbed from **55%** in the week of December 1, 2025 to **91%** by the week of November 9, 2026 (versus 20% to 27% for human keys).[9]

Open-weight models expanded from **31%** of OpenRouter tokens (week of December 1, 2025) to **73%** (week of November 9) and **78%** (week of November 23).[9] DeepSeek reached **65%** of all open-weight tokens by November, with **V4.1 Flash 1017** alone handling nearly half of open-weight tokens in the week of November 9.[9] From **October 1 to November 30, 2026**, `V4.1 Flash 1017` led token volume in **29 of 37 tasks** even though it launched partway through the window, while `Claude Opus 5.5` led spend in 18 tasks.[9] In software implementation (the largest task by spend), `V4.1 Flash 1017` processed **33% of tokens**, whereas `Claude Opus 5.5` accounted for **3.5% of tokens and 27% of spend**.[9]

Reporting on the same study, Dong-A Ilbo on December 26, 2026 highlighted how agentic loops consume tokens differently from human chats: in October 2026, agents averaged **112 messages per session** (versus 6 for humans), waited a median **8.5 seconds** between requests (versus 47 seconds), and used **99%** of tokens to read input context rather than generate answers.[11]

## Fireworks DeepSWE v1.1 results and benchmark verifier caveats

On Fireworks AI's *DeepSWE v1.1* leaderboard (last updated December 16, 2026; **26 models**, multi-layer debugging tasks scored by `avg@3`), `DeepSeek V4.1 Flash (1214)` ranked first ahead of higher-cost proprietary models.[10]

| Rank | Model | Score (avg@3) | Cost (USD / task) | Duration (s / task) |
| --- | --- | --- | --- | --- |
| 1 | **DeepSeek V4.1 Flash (1214)** | **80.0%** | **$0.16** | **695** |
| 2 | GPT-6.3 Astra | 77.8% | $6.98 | 1,242 |
| 3 | Gemini 4 Carbon | 76.4% | $7.90 | 3,970 |
| 4 | MiniMax M3.1 Flash | 73.2% | $0.35 | 1,260 |
| 10 | DeepSeek V4.1 Flash (1017) | 69.6% | $0.17 | 505 |
| 14 | Claude Opus 5.5 | 68.4% | $13.16 | 3,110 |

Independent benchmark-grading research calls for caution when reading leaderboard gaps. In a December 6, 2026 audit of roughly **50,000 agent rollouts** from **17 frontier models** across **20 benchmarks**, Fidian found that official verifiers averaged **79.2% precision** and **68.5% recall** (only **7 of 20** benchmarks cleared 80% on both metrics), suppressing scores on `Terminal-Bench 4.1` (**73% recall**) and `Harvey LAB` (**29% recall**).[14] Fidian also noted that flawed verifiers can inflate weaker models by up to **8 spots** on `DeepSWE 1.1` and allow Best-of-n optimization to post over **+30 percentage points** of apparent pass-rate gains while true performance stays flat.[14]

## DeepSeek-V4.1-Flash open weights and API access

Developers can either self-host the MIT-licensed `deepseek-ai/DeepSeek-V4.1-Flash-1214` weights from Hugging Face or call the hosted `deepseek-flash` endpoint via OpenAI-compatible (`https://api.deepseek.com`) or Anthropic-compatible (`https://api.deepseek.com/anthropic`) formats.[4][5][6] Third-party routing is also offered on OpenRouter for both `deepseek/deepseek-v4.1-flash` and the pinned `deepseek/deepseek-v4.1-flash-1017` snapshot.[12][13] DeepSeek's pricing page lists `deepseek-flash` with 1M context, 384K max output, JSON output, tool calls, Responses API, and vision support at unchanged rates (starting at $0.003 off-peak / $0.006 peak per 1M cache-hit input tokens).[4]

## DeepSeek-V4.1-Flash evaluation caveats and unverified items

DeepSeek's December 14, 2026 benchmark table reflects company-reported figures bound to specific harnesses or subsets, including the 82-task offline OSWorld V2.1 subset (without internet access) and a private Tsinghua University math set.[2] DeepSeek itself noted that while 1214 rivals larger open-source models, a gap remains with leading proprietary models.[1] Although Fireworks' December 16 `DeepSWE v1.1` board supplies a third-party debugging ranking, Fidian's December 6 verifier audit demonstrates that automated grading errors can shift rankings across frontier agent benchmarks.[10][14]

OpenRouter usage figures represent traffic routed through OpenRouter rather than the entire AI market.[9] As of December 26, 2026, independent third-party reproductions of DeepSeek's other December 14 benchmarks, real-world desktop automation success rates, and unverified third-party claims comparing `1214` directly against `Claude Opus 5.6` remain unconfirmed.[2][3]

## Frequently asked questions

### What changed in the December 14, 2026 DeepSeek-V4.1-Flash-1214 update?

DeepSeek replaced the October 1017 checkpoint with DeepSeek-V4.1-Flash-1214 across Web, App, and API, improving long-horizon computer use and parallel tool calling while keeping the deepseek-flash API name and pricing unchanged. [1][2][4]

### How widely was DeepSeek V4.1 Flash 1017 used on OpenRouter in late 2026?

Very widely by token volume. OpenRouter's State of AI 2026 report shows that from October 1 to November 30, 2026, V4.1 Flash 1017 led token volume in 29 of 37 tasks and handled 33% of software-implementation tokens, while Claude Opus 5.5 handled 3.5% of tokens and 27% of spend. [9][11]

### Where did DeepSeek-V4.1-Flash-1214 rank on Fireworks' DeepSWE v1.1 leaderboard?

First out of 26 models. In the December 16, 2026 update, 1214 scored 80.0% (avg@3) at $0.16 and 695 seconds per task, ahead of GPT-6.3 Astra (77.8%, $6.98) and Gemini 4 Carbon (76.4%, $7.90). [10]

### Are agent benchmark scores like DeepSWE v1.1 completely error-free?

No. Fidian's December 6, 2026 audit of roughly 50,000 rollouts across 20 agent benchmarks found average verifier accuracy of 79.2% precision and 68.5% recall, with flawed verifiers able to shift weaker models up to 8 spots on DeepSWE 1.1. [14]

### Under what license are the DeepSeek-V4.1-Flash-1214 weights released?

The official Hugging Face model card for deepseek-ai/DeepSeek-V4.1-Flash-1214 lists the MIT license. [5]

### Can DeepSeek-V4.1-Flash-1214 control a desktop computer by itself?

No. DeepSeek's computer-use guide distinguishes the model's screen analysis and action decisions from an external agent framework and local execution program that holds permissions and performs desktop actions. [1][3]

## Quotable sentences

- On December 14, 2026, DeepSeek replaced DeepSeek-V4.1-Flash-1017 with DeepSeek-V4.1-Flash-1214 across Web, App, and API while keeping the deepseek-flash API name and pricing unchanged. [1][2][4][6]
- Technical report arXiv:2609.19969 lists 552B base plus 196B Engram parameters (748B total), and OpenRouter describes CED asymmetric activation of 8B input and 16B output parameters. [7][12][13]
- OpenRouter's State of AI 2026 report (3.13 quadrillion tokens, Dec 2025 to Nov 2026) found that from October 1 to November 30, 2026, DeepSeek V4.1 Flash 1017 led token volume in 29 of 37 tasks and took 33% of software-implementation tokens versus 3.5% of tokens and 27% of spend for Claude Opus 5.5. [9][11]
- On Fireworks AI's DeepSWE v1.1 leaderboard (updated December 16, 2026; 26 models, avg@3), DeepSeek V4.1 Flash (1214) ranked #1 at 80.0% ($0.16 per task, 695 seconds), ahead of GPT-6.3 Astra at 77.8% ($6.98). [10]
- Fidian's December 6, 2026 verifier audit (~50,000 rollouts, 17 models, 20 benchmarks) reported that only 7 of 20 benchmarks cleared 80% on both precision and recall and flagged potential rank inflation of up to 8 spots on DeepSWE 1.1. [14]
- DeepSeek's computer-use documentation distinguishes the model's reasoning from the external agent framework and local execution program that operates desktop applications. [1][3]

## Timeline

- 2026-02-06: On OpenRouter, autonomous agentic API keys surpass human users in single-day token volume for the first time (crossing during the week of February 2). [9][11]
- 2026-09-10: DeepSeek launches DeepSeek-V4.1-Flash as an MIT-licensed multimodal MoE model. [1]
- 2026-09-17: DeepSeek submits technical report arXiv:2609.19969 detailing 552B base plus 196B Engram parameters and 1M context. [7]
- 2026-10-17: DeepSeek releases the DeepSeek-V4.1-Flash-1017 checkpoint on Hugging Face and API. [1][2][13]
- 2026-12-03: Axel Labs demonstrates running DeepSeek-V4.1-Flash-1017 on one 24GB RTX 4090 plus 468.1 GiB server RAM. [8]
- 2026-12-06: Fidian publishes an audit of ~50,000 rollouts across 20 agent benchmarks, flagging grading recall and precision errors including DeepSWE 1.1 rank shifts. [14]
- 2026-12-14: DeepSeek upgrades Web, App, and the deepseek-flash API to MIT-licensed DeepSeek-V4.1-Flash-1214 with unchanged pricing and improved computer use. [1][2][5]
- 2026-12-16: Fireworks AI updates its DeepSWE v1.1 leaderboard with DeepSeek V4.1 Flash (1214) ranked #1 at 80.0% avg@3 ($0.16 per task). [10]
- 2026-12-26: Dong-A Ilbo reports on OpenRouter's State of AI 2026 findings highlighting agentic token growth and DeepSeek V4.1 Flash 1017's 33% software-implementation token share. [9][11]

## Sources

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. published 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (checked 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. published 2026-12-14. https://api-docs.deepseek.com/updates/ (checked 2026-12-26; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (checked 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (checked 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. published 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (checked 2026-12-26; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (checked 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. published 2026-09-17. https://arxiv.org/html/2609.19969 (checked 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. published 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (checked 2026-12-15; tier 3: official site)
9. State of AI 2026. OpenRouter. https://openrouter.ai/state-of-ai/2026 (checked 2026-12-26; tier 2: academic or news)
10. DeepSWE v1.1 leaderboard | Fireworks Specialized Intelligence Index. Fireworks AI. published 2026-12-16. https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1 (checked 2026-12-26; tier 2: academic or news)
11. AI 부리는 최대 큰손은 AI 에이전트… 토큰 사용량 79% 차지. Dong-A Ilbo. published 2026-12-26. https://www.donga.com/news/Economy/article/all/20261225/135267578/2 (checked 2026-12-26; tier 2: academic or news)
12. DeepSeek: DeepSeek V4.1 Flash. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash (checked 2026-12-26; tier 2: academic or news)
13. DeepSeek: DeepSeek V4.1 Flash 1017. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017 (checked 2026-12-26; tier 2: academic or news)
14. Benchmarking the benchmarks. Fidian. published 2026-12-06. https://fidian.ai/blog/benchmarking-the-benchmarks/ (checked 2026-12-26; tier 2: academic or news)

## Cite this page

Mimirwiki. "DeepSeek-V4.1-Flash." Version 9cc1aa2e, 2026-12-26. https://mimirwiki.com/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/wiki/deepseek-v4-1-flash](https://mimirwiki.com/wiki/deepseek-v4-1-flash)
