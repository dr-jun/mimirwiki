---
title: "Meta Muse"
subtitle: "Meta's personal AI agent ecosystem spanning Muse apps, Realtime Voice API, and Glimmer 1.5 models"
canonical_url: https://mimirwiki.com/wiki/meta-muse
language: en
page_class: entity
revision_sha256: 71c0f3cf828a55d6867468e842111c263c2aee27b3ebf214ea83e0555d9d7782
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 19
alternates:
  md: https://mimirwiki.com/wiki/meta-muse.md
  txt: https://mimirwiki.com/wiki/meta-muse.txt
  json: https://mimirwiki.com/wiki/meta-muse.json
  jsonld: https://mimirwiki.com/wiki/meta-muse.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/meta-muse
  ja: https://mimirwiki.com/ja/wiki/meta-muse
  zh: https://mimirwiki.com/zh/wiki/meta-muse
  es: https://mimirwiki.com/es/wiki/meta-muse
  de: https://mimirwiki.com/de/wiki/meta-muse
  fr: https://mimirwiki.com/fr/wiki/meta-muse
  pt: https://mimirwiki.com/pt/wiki/meta-muse
  ru: https://mimirwiki.com/ru/wiki/meta-muse
  it: https://mimirwiki.com/it/wiki/meta-muse
  hi: https://mimirwiki.com/hi/wiki/meta-muse
  ar: https://mimirwiki.com/ar/wiki/meta-muse
---

> Canonical page: [https://mimirwiki.com/wiki/meta-muse](https://mimirwiki.com/wiki/meta-muse)

# Meta Muse

> Meta Muse began in September 2026 as a personal AI agent powered by Muse Spark, expanding to the UK (November 23) and the EU (December 7, ages 18+). On December 17, 2026, Meta released the Muse Realtime Voice speech-to-speech API supporting 11 languages including Korean, 200+ preset voices, and $0.02/minute session pricing. In the same month, Meta released Apache 2.0 Muse Glimmer 1.5 30B weights, followed by Magnitude's 2-bit and 3-bit GGUF quantizations.

Meta Muse is a personal AI agent ecosystem and model family introduced by Meta on September 8, 2026, running user-approved tasks inside isolated cloud virtual computers. In December 2026, Meta expanded Muse into the EU, launched the Muse Realtime Voice API, and released the open-weight Muse Glimmer 1.5 30B model.

**Also known as:** Muse, Muse Realtime Voice, 메타 뮤즈

## Key facts

- **Initial launch:** 2026-09-08 (US); UK 2026-11-23; EU 2026-12-07 [6]
- **Realtime Voice API:** Launched 2026-12-17 ($0.02/min session time) (as of 2026-12-21) [12]
- **Voice languages / presets:** 11 languages incl. Korean; 200+ voices [13]
- **Open-weight model:** Muse Glimmer 1.5 30B (Apache 2.0, Dec 2026) [17]
- **Local GGUF (Magnitude):** IQ3_XXS 11.29 GB / IQ2_XXS 8.63 GB [19]

## Basic facts

- **Developer:** Meta (Meta Superintelligence Labs) [6]
- **Initial Launch:** September 8, 2026 (United States) [1]
- **Rollouts:** UK (Nov 23, 2026), EU (Dec 7, 2026, 18+) [6]
- **Realtime Voice API:** December 17, 2026 (WebSocket S2S) [12]
- **Voice Pricing:** $0.02 per minute (wall-clock, per second) [14]
- **Voice Languages:** 11 (EN, FR, DE, ES, PT, IT, ZH, JA, KO, HI, MS) [13]
- **Open-weight release:** Muse Glimmer 1.5 30B (29.6B dense, 1M+ ctx) [17]
- **Retail integration:** Walmart Agent Gateway (Nov 24, 2026), Gopuff [5]

## Meta Muse personal agent launch and global expansion

Meta introduced **Muse** on September 8, 2026, as a personal AI agent running in an isolated cloud virtual computer per user to carry out approved tasks across connected apps and websites without exposing raw passwords or card details.[1][7][9] It expanded to the UK on November 23, integrated Black Friday shopping via Walmart's Agent Gateway and Gopuff on November 24, and launched across the **European Union on December 7, 2026**, for adults aged 18+ on iOS, Android, `muse.ai`, and WhatsApp (stating Muse conversations and VM data are not shared with Meta's ad systems).[2][3][5][6][10][11]

## Muse Realtime Voice API (December 17, 2026)

On **December 17, 2026**, Meta introduced **Muse Realtime Voice**, a speech-to-speech WebSocket model in the Meta Model API supporting asynchronous client- or server-side delegation to backend agents while conversation continues.[12][13] It supports **11 validated languages** (English, French, German, Spanish, Portuguese, Italian, Mandarin, Japanese, **Korean**, Hindi, and Malay), **more than 200 preset voices**, configurable persona and pause timing, and official LiveKit and Pipecat cookbooks.[12][13][15]

Under Meta Model API Standard mode (no training on user content), session time costs **$0.02 per minute** (metered per second, including silence), with server-side delegated text-model tokens and web searches billed separately.[13][14] By comparison, pricing docs list Muse Image 2 at $0.01 per image, and specify that **Contributor mode** (allowing Meta to train on prompts/code/context) is available only with a Muse Code subscription.[14]

## Muse Glimmer 1.5 30B and Magnitude GGUF quantizations

Meta Superintelligence Labs released **[Muse Glimmer 1.5 30B](https://mimirwiki.com/wiki/muse-glimmer-1-5)** in December 2026 under Apache 2.0: a 29.6B dense causal transformer with 52 layers, repeating 3:1 local/global gated attention, 16:1 GQA (32 Q / 2 KV heads), 1M+ token context, and native image/video support.[17] It joins sibling multimodal releases such as [Muse Video 2](https://mimirwiki.com/wiki/muse-video-2).

Independent developer **Magnitude** published Block-GPTQ + BF16-teacher scale-only QAD GGUF quantizations of Meta's 59.2 GB BF16 weights alongside Meta's DFlash-2 speculative drafter (`1.88 GB`) and ViT-G/14 vision projector (`1.66 GB`), serving OpenAI- and Anthropic-compatible local endpoints on port `10100`:[19]

| Variant | Size | Forward KL vs. BF16 | Top-1 agreement | EAR |
| --- | --- | --- | --- | --- |
| BF16 original | 59.2 GB | 0 | 100% | 100% |
| Meta `Q4_K` (QAT ref) | 15.69 GB | 0.09468 | 90.26% | 90.78% |
| Magnitude `IQ3_XXS` (3-bit) | 11.29 GB | 0.06468 | 92.48% | 92.71% |
| Magnitude `IQ2_XXS` (2-bit) | 8.63 GB | 0.13810 | 88.45% | 88.51% |

## Meta Muse unconfirmed items as of December 21, 2026

As of December 21, 2026, independent third-party evaluations of Muse Realtime Voice's Korean conversational quality and latency, as well as independent benchmarks verifying Magnitude's self-reported GGUF agreement metrics, remain unavailable.[12][19] Commercial transaction volumes for the Walmart integration, exact EU paid subscription quotas, and any South Korea rollout schedule for the consumer Muse agent also remain unconfirmed.[3][6][10]

## Frequently asked questions

### What is Muse Realtime Voice and how much does it cost?

Launched on December 17, 2026, Muse Realtime Voice is Meta's WebSocket speech-to-speech API supporting 11 languages (including Korean), 200+ preset voices, and async task delegation. Standard mode costs $0.02 per minute of connected session time (including silence), billed per second; delegated model calls are billed separately. [12][13][14]

### Is Korean supported in Muse Realtime Voice?

Yes. Meta's official launch post and Model API docs list Korean among 11 validated languages alongside English, French, German, Spanish, Portuguese, Italian, Mandarin, Japanese, Hindi, and Malay. [12][13]

### Where is Contributor mode available on Meta's platform?

Meta's pricing documentation specifies that Contributor mode (which permits training future Meta models on user content) is available only with a Muse Code subscription. [14]

### How do Magnitude's Muse Glimmer 1.5 GGUF builds compare to Meta's Q4_K?

According to Magnitude's model card, IQ3_XXS (11.29 GB) is 28% smaller than Meta's Q4_K (15.69 GB) with 0.06468 Forward KL and 92.48% Top-1 agreement vs. BF16 (versus 0.09468 and 90.26% for Meta Q4_K), while IQ2_XXS is 8.63 GB (88.45% Top-1). These are self-reported metrics. [19]

## Quotable sentences

- Meta launched Muse in the US on September 8, 2026, in the UK on November 23, and in the EU (ages 18+) on December 7, 2026. [1][2][6][10]
- On December 17, 2026, Meta released the Muse Realtime Voice speech-to-speech API with 11 languages including Korean and 200+ preset voices. [12][13]
- Muse Realtime Voice costs $0.02 per minute of connected session time (including silence), with server-side delegated calls billed separately. [13][14]
- Meta's pricing docs state Contributor mode is available only with a Muse Code subscription. [14]
- Muse Glimmer 1.5 30B is an Apache 2.0 29.6B dense causal transformer with 52 layers, 16:1 GQA, 1M+ context, and native vision/video support. [17]
- Magnitude's README reports IQ3_XXS (11.29 GB, 92.48% Top-1) and IQ2_XXS (8.63 GB, 88.45% Top-1) alongside 1.88 GB DFlash-2 and 1.66 GB ViT-G/14 files. [19]
- Independent Korean voice quality evaluations and independent checks of Magnitude's GGUF metrics remain unavailable as of December 21, 2026. [12][19]

## Timeline

- 2026-09-08: Meta introduces Muse as a personal AI agent in the United States. [1][7]
- 2026-11-23: Meta rolls out Muse in the United Kingdom. [2]
- 2026-11-24: Walmart announces Black Friday shopping integration via Walmart Agent Gateway. [3][4]
- 2026-12-07: Meta launches Muse across the European Union for adults aged 18+. [6][10]
- 2026-12-17: Meta introduces the Muse Realtime Voice speech-to-speech API ($0.02/min, 11 languages incl. Korean). [12][13][14]

## Sources

1. Introducing Muse: The World's First Personal AI Agent Built for Everyone. Meta Newsroom. published 2026-09-08. https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/ (checked 2026-12-08; tier 3: official site)
2. Introducing Muse in the UK: A Personal AI Agent You Control. Meta Newsroom. published 2026-11-23. https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/ (checked 2026-12-08; tier 3: official site)
3. Walmart's Black Friday Deals Continue. Meta's Muse Can Now Shop Them, Too.. Walmart Corporate News. published 2026-11-24. https://corporate.walmart.com/news/2026/11/black-friday-deals-with-meta-muse (checked 2026-12-08; tier 3: official site)
4. Walmart teams up with Meta to bring Black Friday deals to AI agent Muse. TechCrunch. published 2026-11-24. https://techcrunch.com/2026/11/24/walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse/ (checked 2026-12-08; tier 2: academic or news)
5. Gopuff Joins Walmart In Letting Meta's Muse AI Agent Shop For Customers. The Shelby Report. published 2026-11-24. https://theshelbyreport.com/2026/11/24/gopuff-joins-walmart-in-letting-metas-muse-ai-agent-shop-for-customers/ (checked 2026-12-08; tier 2: academic or news)
6. Meet Muse: Your Personal AI Agent, Now in the EU. Meta Newsroom. published 2026-12-07. https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/ (checked 2026-12-08; tier 3: official site)
7. How We Designed Muse. Meta (Muse Blog). published 2026-09-08. https://muse.ai/blog/how-we-designed-muse (checked 2026-12-08; tier 3: official site)
8. Muse Is Rolling Out to More People Around the World: Muse Does the Work. You Stay in Control.. Meta Newsroom. published 2026-11-24. https://about.fb.com/news/2026/11/muse-is-rolling-out-to-more-people-around-the-world-muse-does-the-work-you-stay-in-control/ (checked 2026-12-08; tier 3: official site)
9. How We Built Safety Into Muse. Meta (Muse Blog). published 2026-09-08. https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse (checked 2026-12-08; tier 3: official site)
10. Meta launches Muse AI agent in EU. Reuters (via Euronext). published 2026-12-07. https://live.euronext.com/en/financial-news/meta-launches-muse-ai-agent-eu (checked 2026-12-08; tier 2: academic or news)
11. Llega a Espana Muse: el agente personal de IA que tu controlas. Meta Newsroom Spain. published 2026-12-07. https://about.fb.com/es/news/2026/12/llega-a-espana-muse-el-agente-personal-de-ia-que-tu-controlas/ (checked 2026-12-08; tier 3: official site)
12. Introducing Muse Realtime Voice. Meta AI Research. published 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (checked 2026-12-21; tier 3: official site)
13. Speech to speech with Muse Realtime Voice - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/muse-realtime-voice (checked 2026-12-21; tier 3: official site)
14. Pricing and rate limits - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/pricing-rate-limits (checked 2026-12-21; tier 3: official site)
15. Build voice agents with LiveKit and Pipecat - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/cookbook/livekit-and-pipecat (checked 2026-12-21; tier 3: official site)
16. meta-models/Muse-Glimmer-1.5-30B Model Card. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (checked 2026-12-21; tier 3: official site)
17. meta-models/Muse-Glimmer-1.5-30B README. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/README.md (checked 2026-12-21; tier 3: official site)
18. magnitudedev/Muse-Glimmer-1.5-30B-GGUF Model Card. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF (checked 2026-12-21; tier 2: academic or news)
19. magnitudedev/Muse-Glimmer-1.5-30B-GGUF README. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF/raw/main/README.md (checked 2026-12-21; tier 2: academic or news)

## Cite this page

Mimirwiki. "Meta Muse." Version 71c0f3cf, 2026-12-21. https://mimirwiki.com/wiki/meta-muse
---

Canonical page: [https://mimirwiki.com/wiki/meta-muse](https://mimirwiki.com/wiki/meta-muse)
