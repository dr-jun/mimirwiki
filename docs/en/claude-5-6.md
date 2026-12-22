---
title: "Claude Opus 5.6 and Claude Sonnet 5.6"
subtitle: "Anthropic's flagship and mid-tier language models released at unchanged API token prices"
canonical_url: https://mimirwiki.com/wiki/claude-5-6
language: en
page_class: entity
revision_sha256: 07ebcbe4ba707768a6e33f210c34ebeecdcf92e3b0f7357bf7511d770c30cac9
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/claude-5-6.md
  txt: https://mimirwiki.com/wiki/claude-5-6.txt
  json: https://mimirwiki.com/wiki/claude-5-6.json
  jsonld: https://mimirwiki.com/wiki/claude-5-6.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/claude-5-6
  ja: https://mimirwiki.com/ja/wiki/claude-5-6
  zh: https://mimirwiki.com/zh/wiki/claude-5-6
  es: https://mimirwiki.com/es/wiki/claude-5-6
  de: https://mimirwiki.com/de/wiki/claude-5-6
  fr: https://mimirwiki.com/fr/wiki/claude-5-6
  pt: https://mimirwiki.com/pt/wiki/claude-5-6
  ru: https://mimirwiki.com/ru/wiki/claude-5-6
  it: https://mimirwiki.com/it/wiki/claude-5-6
  hi: https://mimirwiki.com/hi/wiki/claude-5-6
  ar: https://mimirwiki.com/ar/wiki/claude-5-6
---

> Canonical page: [https://mimirwiki.com/wiki/claude-5-6](https://mimirwiki.com/wiki/claude-5-6)

# Claude Opus 5.6 and Claude Sonnet 5.6

> Launched on December 21, 2026 across Anthropic platforms, Claude Duet, and AWS Bedrock, Opus 5.6 and Sonnet 5.6 offer a 1-million-token context window at flat standard per-token pricing ($4/$20 and $2/$10 per MTok; 50% off via Batch API). Sonnet 5.6 became the default model on claude.ai's Free plan. Both enforce preserved thinking, Opus 5.6 falls under 30-day Covered Model data retention, and conservative request-redirect safeguards cover cybersecurity, cryptography, and LLM pretraining research.

Claude Opus 5.6 and Claude Sonnet 5.6 are Anthropic's flagship and mid-tier large language models released on December 21, 2026. They keep the prior 5.5 generation's standard API pricing ($4/$20 and $2/$10 per million tokens) while expanding coding, scientific research, spatial reasoning, and safety safeguards.

**Also known as:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6

## Key facts

- **Release date:** December 21, 2026 (as of 2026-12-21) [1]
- **Opus 5.6 API price:** $4 input / $20 output per MTok [3]
- **Sonnet 5.6 API price:** $2 input / $10 output per MTok [3]
- **AAII v5.1 (AI Times):** Opus 5.6: 65 (#1) / Sonnet 5.6: 59 (as of 2026-12-22) [7]
- **Context window:** 1M tokens at standard pricing [3]

## Basic facts

- **Models:** Claude Opus 5.6 & Claude Sonnet 5.6 [1]
- **Developer:** Anthropic [1]
- **Release date:** December 21, 2026 [1]
- **AWS Bedrock IDs:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Opus 5.6 fast mode:** $8 / $40 per MTok (up to 2.5x speed, GCP) [1]
- **Batch API discount:** 50% off input and output tokens [3]
- **Opus 5.6 retention:** 30-day Covered Model safety retention [6]
- **Free plan default:** Claude Sonnet 5.6 on claude.ai [1]

## Claude Opus 5.6 and Claude Sonnet 5.6 overview and release

On December 21, 2026, Anthropic simultaneously released **Claude Opus 5.6** (flagship) and **Claude Sonnet 5.6** (mid-tier) across claude.ai, the Claude Platform API, **Claude Duet**, and Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` and `global.anthropic.claude-sonnet-5-6`).[1][2] Anthropic made **Sonnet 5.6** the new default model for the claude.ai **Free plan** and introduced **Claude 3D Builds**, a new artifact type that leverages improved spatial reasoning to create and refine 3D models from natural language prompts.[1][7]

Alongside the launch, Anthropic announced a holiday promotion offering up to double usage limits on eligible Pro, Max, Ultra, Team, and seat-based Enterprise plans from December 21, 2026 through January 3, 2027 at 4 p.m. PT (for accounts created before December 21 at 10 a.m. PT), plus a one-time free usage reset redeemable through December 24.[1]

## Claude 5.6 pricing, retention, and API changes

Standard API token prices remain unchanged from the 5.5 generation, including across the full **1-million-token context window** (billed at the same per-token rate above 200K tokens).[3][7] **Claude Opus 5.6** costs **$4 per million input tokens** and **$20 per million output tokens**, while **Claude Sonnet 5.6** costs **$2 input** and **$10 output**.[3] The asynchronous **Batch API** applies a **50% discount** to both input and output tokens.[3] An optional **fast mode** for Opus 5.6 runs up to 2.5x faster at **$8 input / $40 output per million tokens** (available on Google Cloud at launch and coming to the native Claude Platform; incompatible with Batch API).[1][3]

Two technical migration details affect developers. First, Anthropic's **migration guide** for `claude-sonnet-5-6` notes that thinking cannot be disabled, default effort shifts from `high` to `medium`, and edits to earlier conversation turns return errors by default, alongside **preserved thinking** checks on earlier thinking blocks.[4][5] Second, Anthropic designates **Claude Opus 5.6** as a **Covered Model** under its June 9, 2026 safety policy, requiring **30-day retention** of prompts and outputs across all platforms (consumer web/desktop/mobile plans were already retained and are unaffected).[6]

## Claude 5.6 benchmarks and capabilities

In benchmark reporting cited by AI Times (referencing Artificial Analysis Intelligence Index, **AAII v5.1**, at max reasoning effort), **Claude Opus 5.6** ranked first with **65 points**, ahead of Claude Fable 5.2 (62), GPT-6.3 Astra (61), and Opus 5.5 (55).[7] **Claude Sonnet 5.6** rose 7 points from Sonnet 5.5 (52) to **59 points**, tying Google Gemini 4 Neon.[7] AI Times also reported that Opus 5.6 led the Artificial Analysis coding agent index (60 points vs. 59 for Gemini 4 Neon and 58 for Opus 5.5), raised **FrontierPhysics** from 24% to 34%, and reduced **AA-Omniscience** hallucinations from 50% to 31%, while trailing Gemini 4 Neon on AutomationBench 1.5 (63% vs. 71%).[7]

On Anthropic's published tables, Opus 5.6 scored **73.0%** on Terminal-Bench 4.1 and **79.3%** on Terminal-Bench-Science 0.1 (up from 58.7%, edging past GPT-6.3 Astra at 78.9%).[1][7] Anthropic noted that in Claude Code, Opus 5.6 can cost roughly 10% more at default settings because it pulls more tools into context, while Sonnet 5.6 at Low effort lowers cost while outperforming Sonnet 5.5.[1] AI Times added that Sonnet 5.6 caught 94% of intentionally planted errors in a 540-page document test (up from 65% for its predecessor).[7]

## Claude 5.6 safeguards and unconfirmed items

Building on a **December 18, 2026** policy post by Co-Founder and Responsible Scaling Officer Sam McCandlish, Anthropic applies expanded safeguards blocking **large language model (LLM) pretraining research** starting with Opus 5.6, alongside training adjustments since Fable 5.2 intended to keep LLM R&D capabilities from advancing substantially beyond Opus 5.5.[8] Ordinary software engineering and non-LLM machine learning (such as recommendation systems or fraud prevention) are not targeted.[8] At launch, Anthropic noted that safeguards covering cybersecurity, restricted AI research, and cryptography generally **redirect certain requests to an earlier model** and acknowledged they are conservative and may trigger false positives initially.[1]

As of December 22, 2026, direct access to Artificial Analysis's original release article returned HTTP 404 during verification, so AAII v5.1 and task-cost comparisons rely on AI Times's report citing Artificial Analysis.[7] Real-world false-positive rates for the LLM pretraining block on borderline fine-tuning or research tasks, plus the exact date fast mode launches on the native Claude Platform, remain unconfirmed in the cited sources.[1][8]

## Frequently asked questions

### When were Claude Opus 5.6 and Claude Sonnet 5.6 released?

Anthropic released both models simultaneously on December 21, 2026 across claude.ai, the Claude Platform API, Claude Duet, and AWS Bedrock. [1][2]

### How much do Claude Opus 5.6 and Sonnet 5.6 cost on the API?

Standard prices are unchanged from 5.5: Opus 5.6 costs $4 per million input tokens and $20 per million output tokens, and Sonnet 5.6 costs $2 input and $10 output across the full 1M-token context window. The Batch API offers a 50% discount on both input and output tokens. [3]

### What is the default model on claude.ai's Free plan now?

Claude Sonnet 5.6 is the new default model on claude.ai's Free plan. [1]

### Does Claude Opus 5.6 require 30-day data retention on the API?

Yes. Anthropic designates Claude Opus 5.6 as a Covered Model under its June 9, 2026 safety policy, requiring 30-day prompt and output retention on every platform where it is offered. [6]

### What AI research safeguards apply to Opus 5.6?

Starting with Opus 5.6, Anthropic blocks LLM pretraining research and redirects certain requests in cybersecurity, restricted AI research, and cryptography to an earlier model. General coding and non-LLM machine learning are not targeted. [1][8]

## Quotable sentences

- Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 on December 21, 2026 across Anthropic platforms, Claude Duet, and AWS Bedrock. [1][2]
- Standard API pricing is $4/$20 per million tokens for Opus 5.6 and $2/$10 for Sonnet 5.6 across the full 1M-token context window, with 50% off via the Batch API. [3]
- Opus 5.6 fast mode runs up to 2.5x faster at $8 input and $40 output per million tokens on Google Cloud. [1]
- According to AI Times citing AAII v5.1, Opus 5.6 scored 65 (#1) and Sonnet 5.6 scored 59, tying Gemini 4 Neon. [7]
- Claude Opus 5.6 is designated a Covered Model subject to 30-day safety retention of prompts and outputs across all platforms. [6]
- Starting with Opus 5.6, Anthropic applies safeguards blocking LLM pretraining research and redirecting flagged cybersecurity, cryptography, and AI research requests to an earlier model. [1][8]

## Timeline

- 2026-06-09: Anthropic's 30-day data retention policy for Covered Models takes effect. [6]
- 2026-12-18: Anthropic announces expanded safeguards blocking LLM pretraining research starting with the next Opus model. [8]
- 2026-12-21: Claude Opus 5.6 and Claude Sonnet 5.6 launch on Anthropic, Claude Duet, and AWS Bedrock. [1][2]
- 2027-01-03: Scheduled end of Anthropic's holiday double-usage-limit promotion (4 p.m. PT). [1]

## Sources

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. published 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (checked 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. published 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (checked 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (checked 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (checked 2026-12-22; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (checked 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (checked 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). published 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (checked 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. published 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (checked 2026-12-22; tier 3: official site)

## Cite this page

Mimirwiki. "Claude Opus 5.6 and Claude Sonnet 5.6." Version 07ebcbe4, 2026-12-22. https://mimirwiki.com/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/wiki/claude-5-6](https://mimirwiki.com/wiki/claude-5-6)
