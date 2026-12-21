---
title: "Perplexity Guardian 1 Decider"
subtitle: "Cybersecurity decision model scoring logs and AI agent sessions for policy violations"
canonical_url: https://mimirwiki.com/wiki/perplexity-guardian-1-decider
language: en
page_class: entity
revision_sha256: 194160eff9a51f50b17a91375f2189a5fcc5a7e3cf0261935479244b420a9ab6
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/perplexity-guardian-1-decider.md
  txt: https://mimirwiki.com/wiki/perplexity-guardian-1-decider.txt
  json: https://mimirwiki.com/wiki/perplexity-guardian-1-decider.json
  jsonld: https://mimirwiki.com/wiki/perplexity-guardian-1-decider.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
  ja: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
  zh: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
  es: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
  de: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
  fr: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
  pt: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
  ru: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
  it: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
  hi: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
  ar: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
---

> Canonical page: [https://mimirwiki.com/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/wiki/perplexity-guardian-1-decider)

# Perplexity Guardian 1 Decider

> Released in mid-December 2026 (API changelog: December 15; public announcement coverage: December 16), Guardian 1 Decider screens logs, agent sessions, endpoint activity, phishing messages, and prompt-injection risks over a 262,144-token context window. It costs $0.02 per million input tokens with free output tokens and runs on POST /v1/decisions or the asynchronous Batch API. Self-reported evaluations show 0.9229 AUPRC on a 5,463-case internal set and 0.8136 mean AUPRC across 48 external benchmarks, with no outside pre-release tester named.

Perplexity Guardian 1 Decider (model ID: guardian-1-decider) is a cybersecurity decision model served via Perplexity's Decisions API. Instead of generating text, it evaluates logs, AI agent sessions, or untrusted content against plain-English policy questions and returns calibrated probabilities.

**Also known as:** guardian-1-decider, guardian-decider-latest, Perplexity Guardian

## Key facts

- **Model ID & alias:** guardian-1-decider / guardian-decider-latest [1]
- **API release dates:** Dec 15, 2026 (changelog); Dec 16 (press coverage) (as of 2026-12-16) [2]
- **Pricing:** $0.02 per 1M input tokens (output free) [1]
- **Context window:** 262,144 tokens (256K) [1]
- **SecDetect-based eval:** 0.9229 AUPRC (5,463 cases, self-reported) [8]

## Basic facts

- **Name:** Guardian 1 Decider [1]
- **Developer:** Perplexity AI [1]
- **Model ID:** guardian-1-decider [1]
- **Rolling alias:** guardian-decider-latest [1]
- **Endpoint:** POST /v1/decisions (live & Batch API) [1]
- **Context window:** 262,144 tokens (state + 1 question) [1]
- **Question types:** noul, choice (≤255), score (≤10); no locate [1]
- **Price:** $0.02 / 1M input tokens; output free [1]

## Perplexity Guardian 1 Decider overview and release

Perplexity Guardian 1 Decider is the first model in the Perplexity Guardian cybersecurity family and runs on Perplexity's Decisions API (`POST /v1/decisions`).[1][8] Perplexity's API changelog lists `guardian-1-decider` support starting December 15, 2026, while VentureBeat and TMC Insight report Perplexity's public announcement on December 16, 2026.[2][7][8] Unlike generative chat models, a decision model returns typed numeric scores rather than prose, allowing software pipelines to compare probabilities against fixed thresholds.[1][3]

Its primary documented uses cover five security screening tasks: prompt injection checks on web pages or tool outputs, AI agent session auditing against policy statements, cloud and identity audit logs, endpoint process trees and shell commands, and inbound phishing checks.[1] Perplexity advises teams deploying threshold-based gates to pin `guardian-1-decider` instead of the rolling `guardian-decider-latest` alias, because probability distributions can shift across versions.[1] VentureBeat noted that among six AI security releases reviewed in late 2026, Guardian was the only one offered through a self-serve API.[7]

## Perplexity Guardian 1 Decider API, pricing, and deployment

Guardian 1 Decider accepts strings, JSON objects, or arrays as `state`, including images, up to a **262,144-token (256K)** context window covering the state and one question; requests above that limit fail with HTTP 400.[1] Supported question formats are `noul` (yes/no probability from 0 to 1), `choice` (up to 255 options), and `score` (up to 10 ordered levels).[1][3] It does not support `locate` span-extraction questions, returning HTTP 400 with `"Locate is not enabled for this model"` when requested.[1][2] Live calls accept `mode: "web_grounding"`, while standard Decision API quickstart patterns apply.[1][4]

Hosted pricing is **$0.02 per million input tokens** with free output tokens and no per-request fee, matching `pplx-decider-v1.3`.[1][8] For asynchronous jobs such as log backfills or nightly session audits, the Batch API accepts JSONL files of up to 50,000 `/v1/decisions` requests (768,000 bytes per line excluding inline images) targeting 24-hour completion, with `mode` unsupported in batch mode and a documented rate limit of 10 requests per second.[1][2][5] By contrast, Perplexity's local menu-bar tool **Decider for Mac** runs the general-purpose 4B model `pplx-decider-flash-v1.2` on `http://127.0.0.1:8080/v1/decisions` rather than Guardian 1 Decider (and `pplx-decider-flash-v1.2` on the hosted API is scheduled to sunset on December 28, 2026).[2][6]

## Perplexity Guardian 1 Decider benchmarks and screening economics

In Perplexity's self-reported evaluation of 5,463 cases containing 2,342 policy violations, Guardian 1 Decider achieved **0.9229 AUPRC** (area under the precision-recall curve), ahead of `pplx-decider-v1.3` (0.8736) and Jev 1.14 (0.8164).[8] Perplexity's blog post referred to the entire 5,463-case set as SecDetect, but a company spokesperson told VentureBeat it combines 4,463 internal SecDetect cases with 1,000 BrowseSafe++ cases.[7] With false positives capped at 1%, Guardian detected 806 of 2,342 violations (34.4%); at a 5% false-positive rate, it detected 1,759 (75.1%).[7][8] Across 48 external security benchmarks run by Perplexity, results were much closer: Guardian averaged **0.8136 AUPRC**, compared with 0.8120 for Claude Haiku 5.5 and 0.8063 for Decider v1.3.[7][8]

Perplexity also published internal 30-day screening cost projections based on nearly 11 billion input tokens across almost 460,000 offline requests run between November 10 and December 3, 2026: **$136** for Decider Flash v1.3, **$272** for Guardian 1 Decider and Decider v1.3, **$572** for Jev 1.14, **$1,362** for Claude Haiku 5.5, and **$27,235** for Claude Sonnet 5.5 (excluding human review and downstream investigation costs).[8] Perplexity stated that screening more than 250,000 agent sessions would cost roughly $217, and that its internal triage flagged 14,513 calls leading to 225 merged detection-rule updates, cutting alert volume on its noisiest rule by 90%.[8]

## Perplexity Guardian 1 Decider limitations and unconfirmed items

Independent reviewers highlighted transparency gaps around testing and deployment governance. VentureBeat reported that although a Perplexity spokesperson said outside advisors, partners, and collaborators tested Guardian before launch, Perplexity did not name any external pre-release tester, and its internal SecDetect benchmark has no announced publication date.[7] TMC Insight also cautioned that low inference pricing does not account for analyst triage costs and advised security leaders to review sensitive log handling (such as tokens, passwords, and personal data) before transmitting production logs to a hosted API.[8]

As of December 21, 2026, the underlying base-model architecture, parameter count, training-data composition, and independent third-party reproductions of Perplexity's benchmark scores have not been disclosed in the documentation and news sources reviewed here.[1][7][8]

## Frequently asked questions

### What is Perplexity Guardian 1 Decider?

It is a cybersecurity decision model offered through Perplexity's Decisions API (POST /v1/decisions) that evaluates logs, AI agent sessions, or untrusted content against plain-English yes/no, choice, or scoring questions and returns probabilities rather than generated text. [1][3]

### How much does Guardian 1 Decider cost and what is its context limit?

It costs $0.02 per million input tokens with free output tokens and no per-request fee. Its context window is 262,144 tokens (256K) covering the state input plus one question. [1]

### Does Guardian 1 Decider support locate questions or run in Decider for Mac?

No to both. Guardian 1 Decider returns HTTP 400 for locate span-extraction questions, and Decider for Mac runs the separate 4B model pplx-decider-flash-v1.2 locally rather than Guardian 1 Decider. [1][6]

### How did Guardian 1 Decider perform on benchmarks?

In Perplexity's self-run evaluations, it scored 0.9229 AUPRC on a 5,463-case set (4,463 SecDetect plus 1,000 BrowseSafe++ cases per a spokesperson cited by VentureBeat) and 0.8136 mean AUPRC across 48 external benchmarks, closely matching Claude Haiku 5.5 at 0.8120. [7][8]

### Were Guardian 1 Decider's evaluations independently verified?

No named external pre-release tester or third-party reproduction was reported by VentureBeat as of December 18, 2026, and SecDetect has no announced public release date. [7]

## Quotable sentences

- Perplexity's API changelog added guardian-1-decider support as of December 15, 2026, while VentureBeat and TMC Insight reported its public announcement on December 16, 2026. [2][7][8]
- Guardian 1 Decider is priced at $0.02 per million input tokens with free output tokens and has a 262,144-token context window. [1]
- Guardian 1 Decider answers noul, choice (up to 255 options), and score (up to 10 levels) questions, and rejects locate questions with HTTP 400. [1][2]
- On Perplexity's 5,463-case evaluation (2,342 violations), Guardian 1 Decider achieved 0.9229 AUPRC, catching 34.4% of violations at 1% FPR and 75.1% at 5% FPR. [7][8]
- Across 48 external security benchmarks run by Perplexity, Guardian 1 Decider averaged 0.8136 AUPRC versus 0.8120 for Claude Haiku 5.5. [7][8]
- Perplexity did not name an external pre-release tester for Guardian 1 Decider, and SecDetect has no announced publication date. [7]

## Timeline

- 2026-11-10: Start of Perplexity's internal offline screening workload window (through December 3) used for cost projections. [8]
- 2026-12-15: Perplexity API changelog lists guardian-1-decider availability on the Decisions API. [2]
- 2026-12-16: VentureBeat and TMC Insight report Perplexity's public announcement of Guardian 1 Decider. [7][8]
- 2026-12-18: VentureBeat publishes comparative audit of six AI security models noting Guardian's self-serve API and unnamed testers. [7]
- 2026-12-28: Scheduled sunset date for hosted pplx-decider-flash-v1.2 (unrelated to Guardian 1 Decider). [2]

## Sources

1. Guardian - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/guardian (checked 2026-12-21; tier 3: official site)
2. Changelog - Perplexity API Documentation. Perplexity AI. published 2026-12-15. https://docs.perplexity.ai/docs/resources/changelog (checked 2026-12-21; tier 3: official site)
3. Decisions - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decisions (checked 2026-12-21; tier 3: official site)
4. Decisions Quickstart - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/quickstart (checked 2026-12-21; tier 3: official site)
5. Batch API - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/agent-api/batch (checked 2026-12-21; tier 3: official site)
6. Decider for Mac - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decider-for-mac (checked 2026-12-21; tier 3: official site)
7. Perplexity, Google, Anthropic and others are releasing AI security models. Their testing records reveal gaps buyers need to investigate. VentureBeat. published 2026-12-18. https://venturebeat.com/security/perplexity-google-anthropic-and-others-are-releasing-ai-security-models-their-testing-records-reveal-gaps-buyers-need-to-investigate (checked 2026-12-21; tier 2: academic or news)
8. Perplexity Launches Guardian 1 Decider for Security Logs. TMC Insight. published 2026-12-16. https://insight.tmcnet.com/insight/perplexity-launches-guardian-1-decider-for-security-logs-9d8d8d (checked 2026-12-21; tier 2: academic or news)

## Cite this page

Mimirwiki. "Perplexity Guardian 1 Decider." Version 194160ef, 2026-12-21. https://mimirwiki.com/wiki/perplexity-guardian-1-decider
---

Canonical page: [https://mimirwiki.com/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/wiki/perplexity-guardian-1-decider)
