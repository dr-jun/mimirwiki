---
title: "GPT-6.3 Astra"
subtitle: "OpenAI general-purpose AI model adding native video and audio understanding and beta persistent reasoning"
canonical_url: https://mimirwiki.com/wiki/gpt-6-3-astra
language: en
page_class: entity
revision_sha256: cede22fbcf4ca4c4be69608d8d163c90d597e7fc104beb4df4e16b0a941a9e34
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/gpt-6-3-astra.md
  txt: https://mimirwiki.com/wiki/gpt-6-3-astra.txt
  json: https://mimirwiki.com/wiki/gpt-6-3-astra.json
  jsonld: https://mimirwiki.com/wiki/gpt-6-3-astra.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/gpt-6-3-astra
  ja: https://mimirwiki.com/ja/wiki/gpt-6-3-astra
  zh: https://mimirwiki.com/zh/wiki/gpt-6-3-astra
  es: https://mimirwiki.com/es/wiki/gpt-6-3-astra
  de: https://mimirwiki.com/de/wiki/gpt-6-3-astra
  fr: https://mimirwiki.com/fr/wiki/gpt-6-3-astra
  pt: https://mimirwiki.com/pt/wiki/gpt-6-3-astra
  ru: https://mimirwiki.com/ru/wiki/gpt-6-3-astra
  it: https://mimirwiki.com/it/wiki/gpt-6-3-astra
  hi: https://mimirwiki.com/hi/wiki/gpt-6-3-astra
  ar: https://mimirwiki.com/ar/wiki/gpt-6-3-astra
---

> Canonical page: [https://mimirwiki.com/wiki/gpt-6-3-astra](https://mimirwiki.com/wiki/gpt-6-3-astra)

# GPT-6.3 Astra

> GPT-6.3 Astra is OpenAI's flagship AI model introduced on December 11, 2026 across ChatGPT, Codex, and the OpenAI API as gpt-6.3-astra. It adds native video and audio understanding, raises usage limits 3x over GPT-6.2 Astra for Plus, Pro, and Business users, and introduces beta persistent reasoning with a 24-hour deadline in the Responses API. Base API pricing remains $8 per million input tokens and $40 per million output tokens below 272K input tokens.

GPT-6.3 Astra is a general-purpose artificial intelligence model released by OpenAI on December 11, 2026 for coding, visual design, and professional workflows. It introduces direct motion and sound understanding for uploaded video and audio files alongside a beta persistent reasoning mode supporting up to 24-hour API task deadlines.

**Also known as:** gpt-6.3-astra, OpenAI GPT-6.3 Astra

## Key facts

- **Developer:** OpenAI [1]
- **Release Date:** 2026-12-11 [1]
- **API Model ID:** gpt-6.3-astra [1]
- **API Pricing (<272K Input):** $8 input / $0.40 cached / $40 output per 1M (as of 2026-12-12) [1]
- **Persistent Mode Deadline:** 24h (beta, Responses API) (as of 2026-12-12) [4]

## Basic facts

- **Model Name:** GPT-6.3 Astra [1]
- **Developer:** OpenAI [1]
- **Release Date:** 2026-12-11 [1]
- **Predecessor:** GPT-6.2 Astra [1]
- **API Identifier:** gpt-6.3-astra [1]
- **ChatGPT / Codex Plans:** Plus, Pro, Business, Edu, Enterprise (as of 2026-12-11) [1]
- **Media Analysis:** Video (MP4/WebM up to 512 MB) and audio (as of 2026-12-12) [5]
- **Long-Horizon Mode:** Persistent reasoning (beta, 24h deadline) (as of 2026-12-12) [4]
- **Tiered API Pricing:** $8/$40 (<272K); $16/$60 (>272K input) (as of 2026-12-11) [7]

## GPT-6.3 Astra release, rollout, and API pricing

OpenAI introduced GPT-6.3 Astra on December 11, 2026, beginning a rollout in ChatGPT and Codex for Plus, Pro, Business, Edu, and Enterprise plans alongside API availability under the identifier `gpt-6.3-astra`.[1][2][8] Compared with [GPT-6.2](https://mimirwiki.com/wiki/gpt-6-2) Astra on equivalent plans, OpenAI stated that it tripled usage allowances for ChatGPT Plus, Pro, and Business users and increased API serving speeds by 25% in both standard and fast modes.[1]

In the OpenAI API, base pricing for GPT-6.3 Astra remains unchanged from GPT-6.2 Astra at $8 per million input tokens, $0.40 per million cached input tokens, and $40 per million output tokens for requests below 272K input tokens.[1][7] According to Artificial Analysis, GPT-6.3 Astra uses tiered long-context pricing in which requests exceeding 272K input tokens are billed at $16 per million input tokens and $60 per million output tokens across the full request.[7]

## GPT-6.3 Astra video and audio understanding

GPT-6.3 Astra is the first Astra release able to perceive motion and sound directly, enabling analysis of speech, background audio, and visual action together rather than relying solely on transcripts or still frames.[1] Developers can access video and audio understanding through the Responses API and Agents API, while end users access both features in ChatGPT Work and Codex.[1][5][6]

According to OpenAI Help Center documentation, Video Understanding and Audio Understanding are available to Plus, Pro, Business, and Enterprise users in ChatGPT Work and Codex, though actual availability can differ between Work and Codex on the same account and depends on managed workspace settings.[5][6] Video Understanding accepts MP4 or WebM uploads up to 512 MB and is unavailable in Temporary Chat or while Lockdown Mode is active.[5] OpenAI notes that timestamps, speech recognition, quiet or overlapping sounds, and speaker identification can be incomplete or inaccurate, advising users to verify critical details against original recordings.[5][6]

## GPT-6.3 Astra persistent reasoning mode

Alongside the model launch, OpenAI introduced persistent reasoning (also called persistent mode in Codex settings) as a beta feature allowing GPT-6.3 Astra to spend extended time on complex multi-step tasks such as code migrations, game development, or monitoring long-running jobs.[1][2][4]

In the Responses API, persistent reasoning replaces standard effort levels and runs in background mode with the hosted `clock` tool enabled and `reasoning.experimental.persistent.deadline` set to `"24h"`, which OpenAI documents as the only supported deadline value during beta.[4][7] OpenAI notes that the beta API specification may change.[4]

## GPT-6.3 Astra benchmark evaluations and unconfirmed areas

OpenAI and independent evaluator Artificial Analysis published benchmark results for GPT-6.3 Astra on December 11, 2026.[1][7] At maximum reasoning effort, Artificial Analysis recorded an Intelligence Index v5.0.2 score of 64 for GPT-6.3 Astra (up 2 points from GPT-6.2 Astra), placing it second behind Claude Fable 5.2 (65) and ahead of Gemini 4 Neon (62), at $6.13 per task compared with $26.54 for Claude Fable 5.2.[1][7]

| Benchmark | GPT-6.3 Astra | Comparison Context | Source |
| --- | --- | --- | --- |
| AA Intelligence Index v5.0.2 (max effort) | 64.0 | $6.13/task vs. Claude Fable 5.2 (64.8 / 65, $26.54/task) | [1][7] |
| Terminal-Bench 4.1 (agentic coding) | 67.3% | $4.40/task vs. Claude Fable 5.2 (65.8%, $49.98/task) | [1] |
| FrontierCode-AA 2.0 | 48.4% | 1 point behind Claude Fable 5.2 (48.8%) | [1][7] |
| AA Intelligence Index (persistent mode) | 63 | Between xhigh and max effort, at 3x max-effort cost | [7] |
| AA-Omniscience hallucination rate | 64% | Up 5 points vs. GPT-6.2 Astra and Claude Fable 5.2 (59%) | [7] |

Artificial Analysis also reported that GPT-6.3 Astra reached 83% on Terminal-Bench-Science 0.1 and an AA-Briefcase Elo of 1755, while slipping 1 point to 76% on AutomationBench-AA and posting a higher 64% hallucination rate on AA-Omniscience.[7] Exact rollout activation timing per individual account or region, typical real-world completion rates and costs for multi-hour persistent jobs, and independent reproduction of video and audio accuracy have not been verified as of December 12, 2026.[1][5][7]

## Frequently asked questions

### Where can users access GPT-6.3 Astra and its video and audio features?

OpenAI began rolling out GPT-6.3 Astra on December 11, 2026 in ChatGPT and Codex for Plus, Pro, Business, Edu, and Enterprise users and in the API as gpt-6.3-astra. Video and audio understanding are documented for Plus, Pro, Business, and Enterprise users in ChatGPT Work and Codex, subject to workspace settings and excluding Temporary Chat or Lockdown Mode for video. [1][5][6]

### What is GPT-6.3 Astra persistent reasoning mode and what are its limits?

Persistent reasoning is a beta mode in Codex and the Responses API that replaces standard reasoning effort settings so GPT-6.3 Astra can work on long tasks for up to 24 hours. In the Responses API, it requires background execution, the hosted clock tool, and a 24h deadline parameter, and the API may change during beta. [4][7]

### How much does GPT-6.3 Astra cost in the OpenAI API?

For requests below 272K input tokens, GPT-6.3 Astra costs $8 per million input tokens, $0.40 per million cached input tokens, and $40 per million output tokens. Requests above 272K input tokens use tiered pricing of $16 per million input tokens and $60 per million output tokens for the full request. [1][7]

### How did GPT-6.3 Astra perform in independent evaluations?

Artificial Analysis scored GPT-6.3 Astra at 64 on the Intelligence Index v5.0.2 at maximum effort (second overall behind Claude Fable 5.2 at 65, at roughly 4x lower cost per task) and 63 in persistent reasoning mode at 3x the cost of maximum effort. It also noted a 64% hallucination rate on AA-Omniscience, up 5 points from GPT-6.2 Astra. [7]

### How did usage limits change compared with GPT-6.2 Astra?

OpenAI announced that it increased GPT-6.3 Astra usage allowances by 3x compared with GPT-6.2 Astra for ChatGPT Plus, Pro, and Business users, and raised API serving speeds by 25% across standard and fast modes. [1]

## Quotable sentences

- OpenAI released GPT-6.3 Astra on December 11, 2026 in ChatGPT and Codex for Plus, Pro, Business, Edu, and Enterprise plans and in the API as gpt-6.3-astra. [1][2]
- GPT-6.3 Astra introduces native video and audio understanding in ChatGPT Work, Codex, the Responses API, and the Agents API, supporting MP4 or WebM video uploads up to 512 MB in Work and Codex. [1][5][6]
- OpenAI tripled GPT-6.3 Astra usage allowances compared with GPT-6.2 Astra for ChatGPT Plus, Pro, and Business users and increased API serving speeds by 25%. [1]
- GPT-6.3 Astra is priced in the API at $8 per million input tokens, $0.40 cached input, and $40 output below 272K input tokens, and $16 input / $60 output above 272K input tokens. [1][7]
- GPT-6.3 Astra's beta persistent reasoning mode in the Responses API accepts a 24h deadline parameter alongside background execution and the hosted clock tool. [4]
- In Artificial Analysis testing, GPT-6.3 Astra scored 64 on the Intelligence Index v5.0.2 at maximum effort ($6.13 per task) and 63 in persistent reasoning mode, while its AA-Omniscience hallucination rate rose to 64%. [7]

## Timeline

- 2026-12-11: OpenAI releases GPT-6.3 Astra across ChatGPT, Codex, and the OpenAI API with video and audio understanding and beta persistent reasoning. [1][2]
- 2026-12-11: Artificial Analysis publishes independent Intelligence Index v5.0.2 results placing GPT-6.3 Astra second at 64 points (max effort) and 63 points (persistent mode). [7]

## Sources

1. Introducing GPT-6.3 Astra. OpenAI. published 2026-12-11. https://openai.com/index/introducing-gpt-6-3-astra/ (checked 2026-12-12; tier 3: official site)
2. Changelog - OpenAI API. OpenAI. published 2026-12-11. https://developers.openai.com/api/docs/changelog (checked 2026-12-12; tier 3: official site)
3. GPT-6.3 Astra Model - OpenAI API. OpenAI. https://developers.openai.com/api/docs/models/gpt-6.3-astra (checked 2026-12-12; tier 3: official site)
4. Persistent reasoning - OpenAI API. OpenAI. https://developers.openai.com/api/docs/guides/persistent-reasoning (checked 2026-12-12; tier 3: official site)
5. Analyze uploaded videos with Video Understanding. OpenAI. https://help.openai.com/en/articles/20001708-analyze-uploaded-videos-with-video-understanding (checked 2026-12-12; tier 3: official site)
6. Analyze uploaded audio with Audio Understanding. OpenAI. https://help.openai.com/en/articles/20001743-analyze-uploaded-audio-with-audio-understanding (checked 2026-12-12; tier 3: official site)
7. OpenAI's GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task. Artificial Analysis. published 2026-12-11. https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence (checked 2026-12-12; tier 2: academic or news)
8. OpenAI unveils GPT-6.3 Astra as it seeks to keep pace with Anthropic. Channel NewsAsia (Reuters). published 2026-12-12. https://www.channelnewsasia.com/business/openai-chatgpt-gpt-astra-new-ai-model-6711276 (checked 2026-12-12; tier 2: academic or news)

## Cite this page

Mimirwiki. "GPT-6.3 Astra." Version cede22fb, 2026-12-12. https://mimirwiki.com/wiki/gpt-6-3-astra
---

Canonical page: [https://mimirwiki.com/wiki/gpt-6-3-astra](https://mimirwiki.com/wiki/gpt-6-3-astra)
