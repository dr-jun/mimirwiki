---
title: "Lyria 4"
subtitle: "Google DeepMind generative music model for planning, creating, and editing tracks from text and audio inputs"
canonical_url: https://mimirwiki.com/wiki/lyria-4
language: en
page_class: entity
revision_sha256: 245fcaa620cde6b366073bf22f36aba422260770113e1ebad55893cd9657a792
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/lyria-4.md
  txt: https://mimirwiki.com/wiki/lyria-4.txt
  json: https://mimirwiki.com/wiki/lyria-4.json
  jsonld: https://mimirwiki.com/wiki/lyria-4.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/lyria-4
  ja: https://mimirwiki.com/ja/wiki/lyria-4
  zh: https://mimirwiki.com/zh/wiki/lyria-4
  es: https://mimirwiki.com/es/wiki/lyria-4
  de: https://mimirwiki.com/de/wiki/lyria-4
  fr: https://mimirwiki.com/fr/wiki/lyria-4
  pt: https://mimirwiki.com/pt/wiki/lyria-4
  ru: https://mimirwiki.com/ru/wiki/lyria-4
  it: https://mimirwiki.com/it/wiki/lyria-4
  hi: https://mimirwiki.com/hi/wiki/lyria-4
  ar: https://mimirwiki.com/ar/wiki/lyria-4
---

> Canonical page: [https://mimirwiki.com/wiki/lyria-4](https://mimirwiki.com/wiki/lyria-4)

# Lyria 4

> Announced on December 15, 2026 as the successor to Lyria 3.5, Lyria 4 supports generating and editing audio tracks from 45 seconds up to approximately 5 minutes (with a default output duration of up to 3 minutes) and embeds Google's SynthID watermark. It rolled out across Google Flow Music, the Gemini API, Google AI Studio, the Gemini app for eligible Google AI Ultra subscribers, and Gemini for business in private preview.

Lyria 4 is a generative music model developed by Google DeepMind that creates and edits music tracks from text prompts and audio inputs. Unlike single-shot clip generators, it maps out a structured song outline before synthesis so users can revise specific sections or instrument stems without regenerating an entire track.

**Also known as:** Google DeepMind Lyria 4, Google Lyria 4

## Key facts

- **Developer:** Google DeepMind (trained on TPUs with JAX and ML Pathways) [2]
- **Release Date:** December 15, 2026 (as of 2026-12-16) [1]
- **Track Duration:** 45 seconds to ~5 minutes (default up to 3 minutes) (as of 2026-12-16) [2]
- **Supported Inputs:** Text and audio only (no image or video input) [2]
- **Watermarking:** SynthID embedded in generated audio [2]

## Basic facts

- **Model Name:** Lyria 4 [1]
- **Developer:** Google DeepMind [1]
- **Announcement Date:** December 15, 2026 [1]
- **Predecessor:** Lyria 3.5 (July 2026) [2]
- **Input Modalities:** Text and audio (hummed melodies, vocals, riffs) [2]
- **Output Duration:** 45 seconds to ~5 minutes (default up to 3 minutes) [2]
- **Distribution Channels:** Google Flow Music, Gemini API, AI Studio, Gemini app [2]

## Lyria 4 song planning, audio input, and targeted editing

Google DeepMind introduced Lyria 4 on December 15, 2026, framing it as a shift from one-shot music generation toward iterative studio co-production.[1][4] Before synthesizing audio, Lyria 4 constructs a structured, timestamped song outline covering intro, build-up, verse, chorus, bridge, and outro along with tempo (BPM), instrumentation, style, and lyrics.[1][5]

Because generation is anchored to that structure, users can upload their own hummed melodies, vocal takes, drum loops, or instrument riffs and build full arrangements around them.[1][3][5][6] Lyria 4 also supports targeted section inpainting, stem generation and swapping (such as replacing drums, bass, keys, or vocals), and cross-language lyric translation or genre adaptation without regenerating the full track.[1][3][6]

## Model card specifications, training stack, and safety controls

According to Google DeepMind's official Lyria 4 Model Card, the model was trained on Google Tensor Processing Units (TPUs) using JAX and ML Pathways.[2] In internal human and automated evaluations against Lyria 3.5, DeepMind reported improvements in overall preference, audio fidelity, and cohesiveness, alongside fewer vocal hallucinations and pronunciation issues.[2]

| Specification | Official Model Card Detail | Source |
| --- | --- | --- |
| Track Length | 45 seconds to approximately 5 minutes (default output up to 3 minutes) | [2] |
| Input Modalities | Text and audio only (image and video not currently supported) | [2] |
| Vocal Upload Policy | Human vocal uploads may be restricted by region and safety rules, including minor-voice restrictions | [2] |
| Provenance | SynthID watermarking for generated audio identification | [2] |

## Rollout across Google Flow Music, Gemini, and developer APIs

At launch on December 15, 2026, Google began rolling out Lyria 4 across five channels: Google Flow Music (accompanied by a product redesign), the Gemini API, Google AI Studio, the Gemini app for eligible Google AI Ultra subscribers, and Gemini for business in private preview via API.[1][2][3][5] Independent coverage by 9to5Google and Android Authority noted the rapid cadence following Lyria 3 Pro in March 2026 and Lyria 3.5 in July 2026, highlighting audio-anchored creation and stem editing as the primary changes.[5][6]

## Lyria 4 scope and unverified items

This article relies on Google DeepMind's December 15, 2026 announcement, official Lyria 4 Model Card, product overview, Google Labs Flow Music announcement, and independent reporting by 9to5Google and Android Authority.[1][2][3][4][5][6]

As of December 16, 2026, exact regional rollout coverage per Google product, independent third-party blind listening benchmarks, and real-world section or stem editing success rates remain unconfirmed.[1][2]

## Frequently asked questions

### How long are the songs Lyria 4 can generate?

According to Google DeepMind's model card, Lyria 4 supports generating and editing tracks between 45 seconds and approximately 5 minutes in length, with a default output duration of up to 3 minutes. [2][5]

### What makes Lyria 4 different from earlier Lyria versions?

Lyria 4 plans a timestamped song outline before generating audio, accepts user audio recordings such as hummed melodies or riffs, and supports targeted inpainting and instrument stem replacement without regenerating the whole song. [1][5][6]

### Where is Lyria 4 available?

At its December 15, 2026 launch, Lyria 4 rolled out in Google Flow Music, the Gemini API, Google AI Studio, the Gemini app for eligible Google AI Ultra subscribers, and Gemini for business in private preview. [1][2][3]

### What inputs and safety restrictions apply to Lyria 4?

Lyria 4 accepts text and audio inputs only (not image or video), embeds SynthID watermarking, and restricts human vocal uploads depending on region and safety policies including protections against minor voices. [2]

## Quotable sentences

- On December 15, 2026, Google DeepMind announced Lyria 4, a music generation and co-production model that plans a structured song outline before synthesizing audio. [1][5]
- Google DeepMind's model card states that Lyria 4 generates and edits audio tracks between 45 seconds and approximately 5 minutes, with a default output duration of up to 3 minutes. [2]
- Lyria 4 supports audio-reference inputs such as hummed melodies or vocal recordings, targeted section inpainting, stem replacement, and cross-language lyric translation without regenerating an entire track. [1][3][6]
- Lyria 4 was trained on Google TPUs using JAX and ML Pathways, embeds SynthID watermarks, and accepts text and audio inputs only. [2]
- At launch, Lyria 4 began rolling out across Google Flow Music, the Gemini API, Google AI Studio, the Gemini app for eligible Google AI Ultra subscribers, and Gemini for business in private preview. [1][2][3]

## Timeline

- 2026-07: Google launches Lyria 3.5 in Google Flow Music as the predecessor to Lyria 4. [5][6]
- 2026-12-15: Google DeepMind and Google Labs release Lyria 4 with song planning, audio input, and stem editing across Flow Music, Gemini API, AI Studio, and the Gemini app. [1][2][3][5][6]

## Sources

1. Lyria 4: Evolving music generation into co-production. Google DeepMind (The Keyword). published 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/ (checked 2026-12-16; tier 3: official site)
2. Lyria 4 - Model Card. Google DeepMind. published 2026-12-15. https://deepmind.google/models/model-cards/lyria-4/ (checked 2026-12-16; tier 3: official site)
3. Introducing Lyria 4 in Google Flow Music. Google Labs (The Keyword). published 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/ (checked 2026-12-16; tier 3: official site)
4. Lyria 4. Google DeepMind. https://deepmind.google/models/lyria/ (checked 2026-12-16; tier 3: official site)
5. Lyria 4 lets you start songs with hummed melody, vocal sample as Google Flow Music gets redesign. 9to5Google. published 2026-12-15. https://9to5google.com/2026/12/15/lyria-4-music/ (checked 2026-12-16; tier 2: academic or news)
6. Google's new Lyria 4 lets you turn an audio sample into a full song. Android Authority. published 2026-12-15. https://www.androidauthority.com/google-lyria-4-released-flow-music-3746731/ (checked 2026-12-16; tier 2: academic or news)

## Cite this page

Mimirwiki. "Lyria 4." Version 245fcaa6, 2026-12-16. https://mimirwiki.com/wiki/lyria-4
---

Canonical page: [https://mimirwiki.com/wiki/lyria-4](https://mimirwiki.com/wiki/lyria-4)
