---
title: "Gemini Decision 2"
subtitle: "Google DeepMind multimodal decision model outputting single-pass probability and rubric scores across text, images, audio, video, and PDFs"
canonical_url: https://mimirwiki.com/wiki/gemini-decision-2
language: en
page_class: entity
revision_sha256: 4a486133d16e146fd72197102503b1bd0244bfde07d711802d7fe1881b4785f3
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/gemini-decision-2.md
  txt: https://mimirwiki.com/wiki/gemini-decision-2.txt
  json: https://mimirwiki.com/wiki/gemini-decision-2.json
  jsonld: https://mimirwiki.com/wiki/gemini-decision-2.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/gemini-decision-2
  ja: https://mimirwiki.com/ja/wiki/gemini-decision-2
  zh: https://mimirwiki.com/zh/wiki/gemini-decision-2
  es: https://mimirwiki.com/es/wiki/gemini-decision-2
  de: https://mimirwiki.com/de/wiki/gemini-decision-2
  fr: https://mimirwiki.com/fr/wiki/gemini-decision-2
  pt: https://mimirwiki.com/pt/wiki/gemini-decision-2
  ru: https://mimirwiki.com/ru/wiki/gemini-decision-2
  it: https://mimirwiki.com/it/wiki/gemini-decision-2
  hi: https://mimirwiki.com/hi/wiki/gemini-decision-2
  ar: https://mimirwiki.com/ar/wiki/gemini-decision-2
---

> Canonical page: [https://mimirwiki.com/wiki/gemini-decision-2](https://mimirwiki.com/wiki/gemini-decision-2)

# Gemini Decision 2

> Announced on December 15, 2026 as the successor to Gemini Decision 1 (launched November 11, 2026), Gemini Decision 2 supports three question types (yes/no, multiple choice, and rubric scoring) at $0.10 per 1 million input tokens and $0 output-token fees. Available via the Gemini Decisions API in Google AI Studio, Gemini for business (public preview), and gateways such as Vercel AI Gateway, it requires developers to recalibrate probability thresholds when upgrading.

Gemini Decision 2 is a multimodal AI decision model released by Google DeepMind that evaluates a shared input (text, image, audio, video, or PDF) against user-defined classification or rubric questions and returns structured probability scores in a single pass without generating free-form text.

**Also known as:** Google Gemini Decision 2, google/gemini-decision-2

## Key facts

- **Developer:** Google DeepMind [1]
- **Release Date:** December 15, 2026 (as of 2026-12-17) [1]
- **Supported Inputs:** Native text, image, audio, video, and PDF [1]
- **API Pricing:** $0.10 per 1M input tokens; $0 output-token fees (as of 2026-12-16) [1]
- **Question Types:** Yes/no (boolean), multiple choice, and rubric scoring [6]

## Basic facts

- **Model Name:** Gemini Decision 2 [1]
- **Developer:** Google DeepMind [1]
- **Release Date:** December 15, 2026 [1]
- **Predecessor:** Gemini Decision 1 (November 11, 2026) [6]
- **Output Type:** Single-pass probability and rubric scores (no prose) [6]
- **Pricing:** $0.10 / 1M input tokens; $0 output tokens (free tier in AI Studio) [6]
- **Availability:** Google AI Studio, Gemini for business (preview), Vercel AI Gateway [1]

## Single-pass probabilistic scoring vs. generative chatbots

Unlike conversational chatbots that generate replies token by token, Gemini Decision 2 reads a shared input (text, image, audio, video, or PDF) alongside a fixed set of user-defined questions and outputs structured probability scores for every option in one pass.[1][4][6] The Decisions API supports three question formats: binary yes/no judgments, multiple-choice routing (`choice`), and numeric rubric scoring (`score`).[4][5][6]

In its December 15, 2026 launch post, Google DeepMind reported that Gemini Decision 2 gained 13 points over Gemini Decision 1 on the Artificial Analysis Decision Index while running faster, and noted that more than 30 billion decisions had been scored through the Gemini Decisions API since Decision 1 launched on November 11, 2026.[1][6]

## Pricing model, platform availability, and threshold recalibration

Gemini Decision 2 retains Gemini Decision 1's pricing of $0.10 per 1 million input tokens with $0 output-token charges (plus a no-cost tier in Google AI Studio), billing shared input tokens once per request regardless of how many questions are attached; batch processing and context caching are not supported.[1][6]

| Integration / Aspect | Documented Behavior | Source |
| --- | --- | --- |
| Google Platforms | Available in Google AI Studio and in public preview via Gemini for business / Google Cloud | [1][2][3] |
| Third-Party Gateways | Supported via Vercel AI Gateway (`google/gemini-decision-2`), OpenRouter, LangChain, LiteLLM, Pydantic AI, and others | [5][6] |
| Threshold Calibration | Vercel notes Boolean probabilities now span the full 0-1 range and Score confidence reflects prediction clustering, so upgrading teams must recheck existing thresholds | [5] |

## Independent technical evaluation notes

A December 16, 2026 technical review by NYU Shanghai's Research IT Services highlighted Gemini Decision 2 tying the top score on the Decision Index at 123 ms latency, while noting that at $0.10 per million input tokens it costs roughly 2.4 times as much as a competing model tied at the same benchmark score.[6] Both Google documentation and third-party analyses emphasize that probability calibration and decision thresholds depend on each deployment's error tolerance.[4][5]

## Gemini Decision 2 scope and unverified items

This article is based on Google DeepMind's December 15, 2026 announcement, Google Cloud Gemini Decision 2 and Decisions API documentation and release notes, Vercel's December 15 changelog, and NYU Shanghai RITS's December 16 technical analysis.[1][2][3][4][5][6]

As of December 17, 2026, domain-specific real-world error rates across high-stakes production deployments, independent long-term benchmark audits, and pricing or modality differences across third-party API gateways remain unconfirmed.[5][6]

## Frequently asked questions

### How does Gemini Decision 2 differ from a standard Gemini chatbot?

Instead of generating word-by-word text replies, Gemini Decision 2 evaluates a shared input against fixed yes/no, multiple-choice, or rubric questions and returns probability scores in a single pass with no output-token fees. [1][6]

### What inputs and pricing apply to Gemini Decision 2?

It natively supports text, image, audio, video, and PDF inputs at $0.10 per 1 million input tokens and $0 output-token charges (with a free tier in Google AI Studio); shared input tokens are billed once per request. [1][6]

### What should developers check when upgrading from Gemini Decision 1?

Vercel's changelog notes that although the request format is unchanged, Boolean probabilities now span the full 0 to 1 range and Score confidence reflects prediction clustering, so existing probability and confidence thresholds should be rechecked. [5]

### Where is Gemini Decision 2 available?

It is available via the Gemini Decisions API in Google AI Studio, in public preview on Gemini for business / Google Cloud, and through third-party integrations including Vercel AI Gateway, LangChain, and OpenRouter. [1][3][5][6]

## Quotable sentences

- On December 15, 2026, Google DeepMind released Gemini Decision 2, a multimodal decision model supporting native text, image, audio, video, and PDF inputs. [1][2]
- Gemini Decision 2 evaluates shared inputs against fixed yes/no, multiple-choice, or rubric-scoring questions in a single pass at $0.10 per 1 million input tokens and $0 output-token fees. [1][4][6]
- Google DeepMind reported a 13-point gain on the Artificial Analysis Decision Index over Gemini Decision 1 and stated over 30 billion decisions had been scored since the Decisions API launched on November 11, 2026. [1][6]
- Vercel added google/gemini-decision-2 to AI Gateway on December 15, 2026 and advised developers to recheck existing probability and confidence thresholds when migrating from Decision 1. [5]
- As of December 17, 2026, production error rates across specialized domains and independent verification across third-party deployment gateways remain unconfirmed. [5][6]

## Timeline

- 2026-11-11: Google launches the Gemini Decisions API with Gemini Decision 1. [6]
- 2026-12-15: Google DeepMind releases Gemini Decision 2 in Google AI Studio and Gemini for business (public preview), with simultaneous availability on Vercel AI Gateway. [1][3][5]

## Sources

1. Gemini Decision 2: A frontier decision model. Google DeepMind (The Keyword). published 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ (checked 2026-12-17; tier 3: official site)
2. Gemini Decision 2 Model Documentation. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/gemini/decision (checked 2026-12-17; tier 3: official site)
3. Gemini Platform Release Notes. Google Cloud. published 2026-12-15. https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes (checked 2026-12-17; tier 3: official site)
4. Decisions API Overview. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions (checked 2026-12-17; tier 3: official site)
5. Gemini Decision 2 now available on AI Gateway. Vercel. published 2026-12-15. https://vercel.com/changelog/gemini-decision-2-now-available-on-ai-gateway (checked 2026-12-17; tier 3: official site)
6. Gemini Decision 2 Ties the Top of the Decision Index at 123 ms. NYU Shanghai Research IT Services. published 2026-12-16. https://rits.shanghai.nyu.edu/ai/gemini-decision-2-ties-the-top-of-the-decision-index-at-123-ms/ (checked 2026-12-17; tier 2: academic or news)

## Cite this page

Mimirwiki. "Gemini Decision 2." Version 4a486133, 2026-12-17. https://mimirwiki.com/wiki/gemini-decision-2
---

Canonical page: [https://mimirwiki.com/wiki/gemini-decision-2](https://mimirwiki.com/wiki/gemini-decision-2)
