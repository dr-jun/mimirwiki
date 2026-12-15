---
title: "DeepSeek-V4.1-Flash"
subtitle: "Open-weights multimodal Mixture-of-Experts model family by DeepSeek, updated to DeepSeek-V4.1-Flash-1214 on December 14, 2026"
canonical_url: https://mimirwiki.com/wiki/deepseek-v4-1-flash
language: en
page_class: entity
revision_sha256: 6c7bc05b8be9138014e473282ff0ef3a8ff0c112741edd00be66c940ebbfcd5d
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> First launched on September 10, 2026 (with 552B base plus 196B Engram parameters and a 1M-token context window) and updated to checkpoint 1017 in October, DeepSeek-V4.1-Flash was upgraded on December 14, 2026 to DeepSeek-V4.1-Flash-1214 across Web, App, and API while keeping the deepseek-flash API name and pricing unchanged. The MIT-licensed 1214 release improves long-horizon computer use and parallel tool calling, and reports 83.3 on the 82-task offline subset of OSWorld V2.1.

DeepSeek-V4.1-Flash is an open-weights multimodal Mixture-of-Experts (MoE) model family released by DeepSeek under the MIT license for text and vision inputs, hosted via the API name deepseek-flash.

**Also known as:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, deepseek-flash

## Key facts

- **Developer:** DeepSeek [1]
- **Latest Checkpoint:** DeepSeek-V4.1-Flash-1214 (Dec 14, 2026) (as of 2026-12-15) [1]
- **API Name & Pricing:** deepseek-flash (unchanged on Dec 14 update) (as of 2026-12-15) [2]
- **Architecture:** 552B base + 196B Engram (748B total), MoE [7]
- **License & Context:** MIT license / 1M context, 384K max output (as of 2026-12-15) [4]

## Basic facts

- **Model Family:** DeepSeek-V4.1-Flash [1]
- **Category:** Multimodal MoE language model [4]
- **License:** MIT (open weights on Hugging Face) [5]
- **API Model Name:** deepseek-flash (maps to 1214) [4]
- **Current Version:** DeepSeek-V4.1-Flash-1214 (Dec 14, 2026) [2]
- **Prior Version:** DeepSeek-V4.1-Flash-1017 (Oct 17, 2026) [2]
- **Technical Report:** arXiv:2609.19969 (September 17, 2026) [7]
- **Training Hardware:** Jointly trained on NVIDIA and Ascend 950DT GPUs [2]

## DeepSeek-V4.1-Flash architecture and parameter breakdown

DeepSeek introduced DeepSeek-V4.1-Flash on September 10, 2026 as a multimodal Mixture-of-Experts (MoE) model with native vision support, followed by its technical report on September 17, 2026 (arXiv:2609.19969) and the 1017 checkpoint on October 17, 2026.[1][7] The technical report specifies **552 billion base parameters** and **196 billion Engram parameters** (748 billion combined total), with a 1 million-token context window and up to 384K output tokens on the hosted API.[4][7]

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

## DeepSeek-V4.1-Flash open weights and API access

Developers can either self-host the MIT-licensed `deepseek-ai/DeepSeek-V4.1-Flash-1214` weights from Hugging Face or call the hosted `deepseek-flash` endpoint via OpenAI-compatible (`https://api.deepseek.com`) or Anthropic-compatible (`https://api.deepseek.com/anthropic`) formats.[4][5][6] DeepSeek's pricing page lists `deepseek-flash` with 1M context, 384K max output, JSON output, tool calls, Responses API, and vision support at unchanged rates (starting at $0.003 off-peak / $0.006 peak per 1M cache-hit input tokens).[4]

## DeepSeek-V4.1-Flash evaluation caveats and unverified items

All December 14, 2026 benchmark figures come from DeepSeek's own release notes and reflect specific harnesses or subsets, including the 82-task offline OSWorld V2.1 subset (without internet access) and a private Tsinghua University math set.[2] DeepSeek itself noted that while 1214 rivals larger open-source models, a gap remains with leading proprietary models.[1]

As of December 15, 2026, independent third-party reproductions of the 1214 benchmarks, full-suite comparisons against competing models, real-world desktop automation success rates, and compatibility across third-party agent frameworks have not been verified.[2][3]

## Frequently asked questions

### What changed in the December 14, 2026 DeepSeek-V4.1-Flash-1214 update?

DeepSeek replaced the October 1017 checkpoint with DeepSeek-V4.1-Flash-1214 across Web, App, and API, adding stronger long-horizon computer use and parallel tool calling while keeping the deepseek-flash API name and pricing unchanged. [1][2][4]

### Under what license are the DeepSeek-V4.1-Flash-1214 weights released?

The official Hugging Face model card for deepseek-ai/DeepSeek-V4.1-Flash-1214 lists the MIT license. [5]

### How was the reported 83.3 OSWorld V2.1 score evaluated?

DeepSeek's change log notes that the 83.3 score was evaluated on the official offline subset of 82 tasks without internet access, and independent third-party reproduction has not been verified. [2]

### Can DeepSeek-V4.1-Flash-1214 control a desktop computer by itself?

No. DeepSeek's computer-use guide distinguishes the model's screen analysis and action decisions from an external agent framework and local execution program that holds permissions and performs desktop actions. [1][3]

## Quotable sentences

- On December 14, 2026, DeepSeek replaced DeepSeek-V4.1-Flash-1017 with DeepSeek-V4.1-Flash-1214 across Web, App, and API while keeping the deepseek-flash API name and pricing unchanged. [1][2][4][6]
- DeepSeek-V4.1-Flash-1214 was jointly trained on NVIDIA and Ascend 950DT GPUs and published on Hugging Face under the MIT license. [2][5]
- DeepSeek reported that 1214 uses parallel tool calls to cut wall-clock task time and scored 83.3 on the 82-task offline OSWorld V2.1 subset and 61.1 on Terminal Bench 4.1. [1][2]
- DeepSeek's computer-use documentation distinguishes the model's reasoning from the external agent framework and local execution program that operates desktop applications. [1][3]
- Technical report arXiv:2609.19969 specifies 552B base parameters and 196B Engram parameters (748B total), and the hosted API supports a 1M context window and 384K max output. [4][7]

## Timeline

- 2026-09-10: DeepSeek launches DeepSeek-V4.1-Flash as an MIT-licensed multimodal MoE model. [1]
- 2026-09-17: DeepSeek submits technical report arXiv:2609.19969 detailing 552B base plus 196B Engram parameters and 1M context. [7]
- 2026-10-17: DeepSeek releases the DeepSeek-V4.1-Flash-1017 checkpoint on Hugging Face and API. [1][2]
- 2026-12-03: Axel Labs demonstrates running DeepSeek-V4.1-Flash-1017 on one 24GB RTX 4090 plus 468.1 GiB server RAM. [8]
- 2026-12-14: DeepSeek upgrades Web, App, and the deepseek-flash API to MIT-licensed DeepSeek-V4.1-Flash-1214 with unchanged pricing and improved computer use. [1][2][5]

## Sources

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. published 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (checked 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. published 2026-12-14. https://api-docs.deepseek.com/updates/ (checked 2026-12-15; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (checked 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (checked 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. published 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (checked 2026-12-15; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (checked 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. published 2026-09-17. https://arxiv.org/html/2609.19969 (checked 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. published 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (checked 2026-12-15; tier 3: official site)

## Cite this page

Mimirwiki. "DeepSeek-V4.1-Flash." Version 6c7bc05b, 2026-12-15. https://mimirwiki.com/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/wiki/deepseek-v4-1-flash](https://mimirwiki.com/wiki/deepseek-v4-1-flash)
