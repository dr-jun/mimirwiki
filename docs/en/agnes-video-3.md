---
title: "Agnes Video 3.0 Preview"
subtitle: "Text-to-video generation preview model by Agnes AI supporting 1080p audio-video output via API"
canonical_url: https://mimirwiki.com/wiki/agnes-video-3
language: en
page_class: entity
revision_sha256: 4c2643d6df16276a1376081af37e3cb3418f75e025290a00ee9ade62620b5dc3
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/agnes-video-3.md
  txt: https://mimirwiki.com/wiki/agnes-video-3.txt
  json: https://mimirwiki.com/wiki/agnes-video-3.json
  jsonld: https://mimirwiki.com/wiki/agnes-video-3.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/agnes-video-3
  ja: https://mimirwiki.com/ja/wiki/agnes-video-3
  zh: https://mimirwiki.com/zh/wiki/agnes-video-3
  es: https://mimirwiki.com/es/wiki/agnes-video-3
  de: https://mimirwiki.com/de/wiki/agnes-video-3
  fr: https://mimirwiki.com/fr/wiki/agnes-video-3
  pt: https://mimirwiki.com/pt/wiki/agnes-video-3
  ru: https://mimirwiki.com/ru/wiki/agnes-video-3
  it: https://mimirwiki.com/it/wiki/agnes-video-3
  hi: https://mimirwiki.com/hi/wiki/agnes-video-3
  ar: https://mimirwiki.com/ar/wiki/agnes-video-3
---

> Canonical page: [https://mimirwiki.com/wiki/agnes-video-3](https://mimirwiki.com/wiki/agnes-video-3)

# Agnes Video 3.0 Preview

> In December 2026, Agnes AI announced that Agnes Video 3.0 Preview ranked first on the Artificial Analysis AA-Video-T2V v2.1 text-to-video leaderboard with an Elo rating of 1,178 across 6,362 blind pairwise votes. Official API documentation lists 1080p text-to-video generation at USD 0.08 per second ($4.80 per minute), while independent developer analyses note operational constraints such as asynchronous polling and rate limits.

Agnes Video 3.0 Preview (model ID: agnes-video-3.0-preview) is a text-to-video generation preview model developed by Agnes AI that produces 1080p video with synchronized audio from text prompts through an asynchronous API.

**Also known as:** agnes-video-3.0-preview, Agnes Video 3.0

## Key facts

- **Developer:** Agnes AI [1]
- **API Model ID:** agnes-video-3.0-preview [1]
- **Resolution & List Price:** 1080p at USD 0.08 per second [1]
- **Reported Benchmark Rank:** #1 on AA-Video-T2V v2.1 (Elo 1,178) [2]
- **Modality:** Text-to-video with audio [2]

## Basic facts

- **Model Name:** Agnes Video 3.0 Preview [1]
- **Model ID:** agnes-video-3.0-preview [1]
- **Developer:** Agnes AI [1]
- **Output Format:** 1080p video with sound (up to 15s) [4]
- **List Pricing:** USD 0.08/sec (USD 4.80/min) [1]
- **Announcement:** December 2026 [2]

## Model Capabilities and API Specification

Agnes Video 3.0 Preview (API identifier `agnes-video-3.0-preview`) is Agnes AI's preview-stage text-to-video model generating 1080p video with sound from text prompts.[1][2] Official documentation lists a list price of USD 0.08 per second (equivalent to USD 0.40 for a 5-second clip or USD 4.80 per minute), with priority access provided via Agent Plan credits converted from the list price.[1][4][6]

The API operates asynchronously: developers submit a text-to-video creation task and poll for completion to retrieve the generated video output.[1] Agnes AI's release materials state the model generates up to 15 seconds of video with audio, while independent technical reviews note that the preview API supports text-to-video only.[4][5]

## Artificial Analysis Leaderboard Result

In a December 11, 2026 press release distributed via PR Newswire, Agnes AI stated that on December 9, 2026, Agnes Video 3.0 Preview ranked first on the Artificial Analysis AA-Video-T2V v2.1 text-to-video leaderboard with an Elo rating of 1,178 based on 6,362 blind pairwise votes.[2][3] In that benchmark, evaluators compare two videos generated with sound from the same text prompt without seeing model names.[2]

Agnes AI reported that the model scored six Elo points ahead of both Utopai X and Wan 3.0 at the time of announcement and placed first in Lighting & Materials, Audio Synchronization, and four of ten evaluated use-case categories.[2] Because the Artificial Analysis leaderboard is updated continuously as new models and votes arrive, published rankings represent a snapshot at the time of measurement.[3]

## Production Constraints and Developer Reviews

Independent developer analyses published on December 10 and December 12, 2026, examined differences between benchmark rankings and production API behavior.[4][6] Reviews highlighted narrow Elo margins at the top of the leaderboard, per-category ranking variance, API rate limits (reported at 2 to 5 requests per minute depending on tier), asynchronous polling timeouts, and credit-conversion billing under Agent Plan terms.[1][4][6]

## Unconfirmed General Availability and Long-Term Terms

As of December 13, 2026, independent reproducibility across external video evaluation suites, the end date of the preview phase, and post-preview pricing, rate limits, and feature expansion (such as image-to-video support) have not been confirmed by Agnes AI.[1][4]

## Frequently asked questions

### What does Agnes Video 3.0 Preview generate and how is it priced?

Agnes Video 3.0 Preview generates 1080p video with synchronized audio from text prompts via the agnes-video-3.0-preview API, priced at USD 0.08 per second ($0.40 for 5 seconds) at list price. [1][4]

### What did the Artificial Analysis leaderboard measure?

The AA-Video-T2V v2.1 leaderboard uses blind human pairwise comparisons of text-to-video outputs with audio. Agnes AI reported an Elo score of 1,178 from 6,362 votes in December 2026. [2][3]

### How do production API conditions differ from leaderboard rankings?

While the leaderboard measures blind pairwise visual and audio preference, production API usage is subject to asynchronous task polling, rate limits, Agent Plan credit rules, and text-to-video-only input constraints. [1][4][6]

### When will Agnes Video 3.0 leave preview?

As of December 13, 2026, Agnes AI has not announced a preview end date or finalized post-preview pricing and availability. [1][4]

## Quotable sentences

- Agnes Video 3.0 Preview (agnes-video-3.0-preview) is Agnes AI's 1080p text-to-video preview model priced at USD 0.08 per second in official API documentation. [1][4]
- Agnes AI announced that Agnes Video 3.0 Preview ranked first on the Artificial Analysis AA-Video-T2V v2.1 leaderboard with an Elo rating of 1,178 across 6,362 blind votes. [2][3]
- In the reported AA-Video-T2V v2.1 snapshot, Agnes Video 3.0 Preview led Utopai X and Wan 3.0 by six Elo points and ranked first in Lighting & Materials and Audio Synchronization. [2]
- Independent developer reviews noted that production use involves asynchronous polling, API rate limits, Agent Plan credit conversion, and text-to-video-only support. [1][4][6]

## Timeline

- 2026-12-09: Agnes AI announces Agnes Video 3.0 Preview reaching #1 on the Artificial Analysis text-to-video leaderboard (Elo 1,178). [2]
- 2026-12-10: Tech outlets and developer publications review Agnes Video 3.0 Preview's API parameters, pricing ($0.08/sec), and rate limits. [5][6]
- 2026-12-11: Agnes AI distributes a PR Newswire release detailing the 6,362-vote AA-Video-T2V v2.1 benchmark breakdown. [2]
- 2026-12-12: Nureta publishes an independent breakdown of Agnes Video 3.0 Preview API pricing, limits, and content policy terms. [4]

## Sources

1. Agnes Video 3.0 Preview - Agnes-Ai Docs. Agnes AI. https://wiki.agnes-ai.com/en/docs/agnes-video-30-preview (checked 2026-12-13; tier 3: official site)
2. Agnes Video 3.0 Preview Ranks #1 on the Artificial Analysis Text-to-Video Leaderboard. PR Newswire APAC (Agnes AI). published 2026-12-11. https://en.prnasia.com/releases/apac/agnes-video-3-0-preview-ranks-1-on-the-artificial-analysis-text-to-video-leaderboard-560292.shtml (checked 2026-12-13; tier 3: official site)
3. Text-to-Video Leaderboard. Artificial Analysis. https://artificialanalysis.ai/video/leaderboard/text-to-video (checked 2026-12-13; tier 2: academic or news)
4. Agnes Video 3.0 API: Price, Limits and Content Rules. Nureta Developer. published 2026-12-12. https://developer.nureta.ai/blog/agnes-video-3-api (checked 2026-12-13; tier 2: academic or news)
5. Agnes Video 3.0 Preview Release Coverage. ITHome. published 2026-12-10. https://www.ithome.com/1/039/640.htm (checked 2026-12-13; tier 2: academic or news)
6. Agnes Video 3.0 Takes #1 in Text-to-Video AI, With 5 API Catches. Developers Codex. published 2026-12-10. https://developerscodex.com/agnes-video-3-0-preview/ (checked 2026-12-13; tier 2: academic or news)

## Cite this page

Mimirwiki. "Agnes Video 3.0 Preview." Version 4c2643d6, 2026-12-13. https://mimirwiki.com/wiki/agnes-video-3
---

Canonical page: [https://mimirwiki.com/wiki/agnes-video-3](https://mimirwiki.com/wiki/agnes-video-3)
