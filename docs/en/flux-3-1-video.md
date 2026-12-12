---
title: "FLUX 3.1 Video"
subtitle: "Reference-based multimodal AI video generation and editing model by Black Forest Labs"
canonical_url: https://mimirwiki.com/wiki/flux-3-1-video
language: en
page_class: entity
revision_sha256: 4d0a461432b535920c19b31c68b30213cd1aaed6b10f6338df3c9262b1567cc5
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/flux-3-1-video.md
  txt: https://mimirwiki.com/wiki/flux-3-1-video.txt
  json: https://mimirwiki.com/wiki/flux-3-1-video.json
  jsonld: https://mimirwiki.com/wiki/flux-3-1-video.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-video
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-video
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-video
  es: https://mimirwiki.com/es/wiki/flux-3-1-video
  de: https://mimirwiki.com/de/wiki/flux-3-1-video
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-video
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-video
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-video
  it: https://mimirwiki.com/it/wiki/flux-3-1-video
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-video
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-video
---

> Canonical page: [https://mimirwiki.com/wiki/flux-3-1-video](https://mimirwiki.com/wiki/flux-3-1-video)

# FLUX 3.1 Video

> FLUX 3.1 Video is Black Forest Labs' AI video model released on December 9, 2026, following FLUX 3 Video (August 2026) and distinct from FLUX 3.1 Image. Through one endpoint, it supports reference-to-video (up to 8 combined image, video, and audio inputs), text-to-video, image-to-video, driving-video motion transfer, and prompt-based video editing. Every output includes sound, with API pricing starting at $0.05 per second during a launch discount through December 23, 2026.

FLUX 3.1 Video is a reference-based multimodal AI video generation and editing model released by Black Forest Labs on December 9, 2026. It accepts combinations of images, video clips, and audio tracks in a single request to generate 5-to-20-second videos with synchronized sound at resolutions from 720p up to 4K.

**Also known as:** Black Forest Labs FLUX 3.1 Video, FLUX 3.1 Video API

## Key facts

- **Developer:** Black Forest Labs [1]
- **Release Date:** 2026-12-09 [5]
- **Clip Length & Resolution:** 5 to 20 seconds; 720p, 1080p, 1440p/2K, 4K [2]
- **Reference Inputs:** Up to 8 combined images, video clips, and audio [2]
- **API Pricing (Promo):** $0.05 to $0.22/sec (50% off through 2026-12-23) (as of 2026-12-11) [2]

## Basic facts

- **Model Name:** FLUX 3.1 Video [1]
- **Developer:** Black Forest Labs [1]
- **Release Date:** 2026-12-09 [5]
- **Predecessor:** FLUX 3 Video (released 2026-08-04) [4]
- **Input Modalities:** Text, image, video, audio (up to 8 references) [2]
- **Output Format:** MP4 video with sound (5 to 20 seconds) [2]
- **Supported Resolutions:** 720p, 1080p, 1440p/2K, 4K [2]
- **Aspect Ratios:** 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1, 9:21 [3]
- **Distribution Channels:** BFL API, fal, OpenRouter, Havincy [2]
- **Audio Generation:** Always included (cannot be turned off on Havincy) [6]

## FLUX 3.1 Video release and product lineage

FLUX 3.1 Video was released by Black Forest Labs on December 9, 2026 across its API and partner platforms including fal, OpenRouter, and Havincy.[1][2][5][6] It follows the August 4, 2026 general availability of FLUX 3 Video, which introduced 20-second text-to-video and image-to-video generation with native audio, and is a separate product from [FLUX 3.1 Image](https://mimirwiki.com/wiki/flux-3-1-image).[4][6]

Rather than splitting generation and editing into separate endpoints, FLUX 3.1 Video exposes a single endpoint whose task is determined by the provided inputs.[1][2] Supported workflows include multi-reference video generation, text-to-video, image-to-video, virtual try-on for e-commerce catalogs, driving-video motion transfer, and prompt-based video editing.[1][2]

## FLUX 3.1 Video reference inputs and technical specifications

FLUX 3.1 Video accepts up to 8 combined reference inputs (images, video clips, and audio tracks) in one request, allowing prompts to refer directly to assets such as image 1, video 1, or audio 1.[2][6] Black Forest Labs states that the model preserves character faces, clothing, and product appearance across shots, and can extract motion and timing from a driving video clip while replacing the performer or setting with subjects from reference images.[1][2]

Generated clips run from 5 to 20 seconds in 1-second increments across eight aspect ratios (21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1, and 9:21) and resolutions of 720p, 1080p, 1440p (2K), and 4K.[2][3] Partner documentation on Havincy notes that 1080p and 4K outputs are generated at 720p and finished with an upscaler, only the first 20 seconds of each reference video clip are used, and audio generation is always included.[6]

## FLUX 3.1 Video pricing and vendor-reported performance

On fal and OpenRouter as of December 11, 2026, FLUX 3.1 Video is billed per second of output video with no separate charge for reference images, clips, or audio, and carries a 50% launch discount on fal through December 23, 2026.[2][3] Standard list prices on fal range from $0.10 to $0.44 per second depending on task, mode, and resolution.[2][6]

| Mode and Task | 720p (Promo / List) | 1080p (Promo / List) | 1440p / 2K (Promo / List) | 4K (Promo / List) |
| --- | --- | --- | --- | --- |
| Text or Image to Video (Fast) | $0.05 / $0.10 | $0.10 / $0.20 | $0.13 / $0.26 | $0.195 / $0.39 |
| Text or Image to Video (Quality) | $0.06 / $0.12 | $0.11 / $0.22 | $0.14 / $0.28 | $0.205 / $0.41 |
| Reference to Video (Fast) | $0.055 / $0.11 | $0.105 / $0.21 | $0.14 / $0.28 | $0.21 / $0.42 |
| Reference to Video (Quality) | $0.065 / $0.13 | $0.115 / $0.23 | $0.15 / $0.30 | $0.22 / $0.44 |

On Havincy, clips start at 90 credits for 5 seconds at 720p.[6] In its launch post, Black Forest Labs reported that FLUX 3.1 Video debuted at #1 on both reference-to-video leaderboards on Design Arena by Intelligence as of December 9, 2026, generating a 5-second 720p video from two reference images in 28.1 seconds in quality mode, which the company described as more than 2.4 times faster than the average model.[1]

## FLUX 3.1 Video API terms and unconfirmed details

In a December 10, 2026 briefing, the European Generative Film Association (EuGFA) noted that reference-to-video workflows require uploading production stills, footage, or recorded voices, and pointed to Section 2(b) of Black Forest Labs' EU API Service Terms (revised August 26, 2026), which grants the company a perpetual, irrevocable, worldwide, non-exclusive, sublicensable license to inputs and outputs, including the right to train and improve its AI models.[5] EuGFA also observed that the launch page did not specify how outputs are marked as AI-generated under Article 50 of the EU AI Act, whereas OpenRouter lists "No prompt training: Yes" for its routed API comparison entry.[3][5]

While Black Forest Labs states that companies can license FLUX weights for fine-tuning, public documentation as of December 11, 2026 does not detail self-hosted weight availability or commercial licensing terms for FLUX 3.1 Video, and independent reproducible quality benchmarks beyond the vendor-cited Design Arena ranking have not been published.[1][5]

## Frequently asked questions

### What inputs can FLUX 3.1 Video combine in one request?

FLUX 3.1 Video can combine up to 8 reference inputs across images, video clips, and audio tracks in a single request, alongside text prompts referencing each input as image 1, video 1, or audio 1. [1][2]

### How much does FLUX 3.1 Video cost per second?

As of December 11, 2026, launch promotional pricing on fal and OpenRouter ranges from $0.05 per second (fast 720p text- or image-to-video) to $0.22 per second (quality 4K reference-to-video), reflecting 50% off standard list prices of $0.10 to $0.44 per second through December 23, 2026. [2][3]

### How is FLUX 3.1 Video different from FLUX 3 Video and FLUX 3.1 Image?

FLUX 3.1 Video succeeds FLUX 3 Video (released August 4, 2026) by adding unified multi-reference video generation, driving-video motion transfer, video editing, and 4K upscaled output on one endpoint, and is a separate video model from FLUX 3.1 Image. [1][4][6]

### What did EuGFA note about Black Forest Labs' EU API terms for FLUX 3.1 Video?

EuGFA reported on December 10, 2026 that Section 2(b) of Black Forest Labs' EU API Service Terms (revised August 26, 2026) permits the company to use uploaded inputs and outputs to train and improve its AI models, with no opt-out mentioned in those EU terms. [5]

## Quotable sentences

- Black Forest Labs released FLUX 3.1 Video on December 9, 2026 as a unified reference-to-video, text-to-video, image-to-video, and video-editing model. [1][5]
- FLUX 3.1 Video accepts up to 8 combined image, video, and audio reference inputs per request and outputs 5-to-20-second videos with sound at 720p up to 4K. [2][6]
- On fal as of December 11, 2026, FLUX 3.1 Video is priced per output second at $0.05 to $0.22 during a 50% launch discount running through December 23, 2026, with list prices of $0.10 to $0.44 per second. [2]
- Black Forest Labs reported that FLUX 3.1 Video ranked #1 on Design Arena reference-to-video leaderboards as of December 9, 2026 and generated a 5-second 720p clip from two references in 28.1 seconds. [1]
- EuGFA highlighted that Black Forest Labs' August 26, 2026 EU API Service Terms grant a license to use uploaded inputs and outputs for AI model training. [5]

## Timeline

- 2026-08-04: Black Forest Labs makes FLUX 3 Video generally available for text-to-video and image-to-video generation with native audio. [4]
- 2026-08-26: Black Forest Labs revises its EU API Service Terms, later cited by EuGFA in connection with FLUX 3.1 Video reference uploads. [5]
- 2026-12-09: Black Forest Labs releases FLUX 3.1 Video on its API and partner platforms including fal. [5][6]
- 2026-12-10: EuGFA publishes a briefing on FLUX 3.1 Video pricing and EU API terms, and Havincy announces FLUX 3.1 Video availability in its video studio. [5][6]

## Sources

1. FLUX 3.1 Video: Ranked #1 for reference-to-video | Black Forest Labs. Black Forest Labs. https://bfl.ai/blog/flux-3-1-video (checked 2026-12-11; tier 3: official site)
2. FLUX 3.1 AI Video Generator by Black Forest Labs | fal. fal. https://fal.ai/flux-3.1-video (checked 2026-12-11; tier 3: official site)
3. FLUX 3.1 Video vs FLUX Video Edit - AI Model Comparison | OpenRouter. OpenRouter. https://openrouter.ai/compare/black-forest-labs/flux-3-1-video/black-forest-labs/flux-video-edit (checked 2026-12-11; tier 3: official site)
4. FLUX 3 Video, Part 1: Generation | Black Forest Labs. Black Forest Labs. published 2026-08-04. https://bfl.ai/blog/flux-3-video (checked 2026-12-11; tier 3: official site)
5. Black Forest Labs' FLUX 3.1 Video builds shots from makers' own references. EuGFA. published 2026-12-10. https://eugfa.org/briefing/flux-3-1-video-terms (checked 2026-12-11; tier 2: academic or news)
6. FLUX 3.1 Video is live on Havincy: Black Forest Labs' newest. Havincy. published 2026-12-10. https://havincy.com/blog/flux-3-1-video-live-on-havincy (checked 2026-12-11; tier 3: official site)

## Cite this page

Mimirwiki. "FLUX 3.1 Video." Version 4d0a4614, 2026-12-11. https://mimirwiki.com/wiki/flux-3-1-video
---

Canonical page: [https://mimirwiki.com/wiki/flux-3-1-video](https://mimirwiki.com/wiki/flux-3-1-video)
