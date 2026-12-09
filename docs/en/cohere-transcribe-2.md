---
title: "Cohere Transcribe 2"
subtitle: "Open-weight Apache 2.0 automatic speech recognition model family from Cohere with word-level timestamps"
canonical_url: https://mimirwiki.com/wiki/cohere-transcribe-2
language: en
page_class: entity
revision_sha256: 76d035fe25436b096b9888590476c9691828580e70e7e48af192e17733b6ab52
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/cohere-transcribe-2.md
  txt: https://mimirwiki.com/wiki/cohere-transcribe-2.txt
  json: https://mimirwiki.com/wiki/cohere-transcribe-2.json
  jsonld: https://mimirwiki.com/wiki/cohere-transcribe-2.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/cohere-transcribe-2
  ja: https://mimirwiki.com/ja/wiki/cohere-transcribe-2
  zh: https://mimirwiki.com/zh/wiki/cohere-transcribe-2
  es: https://mimirwiki.com/es/wiki/cohere-transcribe-2
  de: https://mimirwiki.com/de/wiki/cohere-transcribe-2
  fr: https://mimirwiki.com/fr/wiki/cohere-transcribe-2
  pt: https://mimirwiki.com/pt/wiki/cohere-transcribe-2
  ru: https://mimirwiki.com/ru/wiki/cohere-transcribe-2
  it: https://mimirwiki.com/it/wiki/cohere-transcribe-2
  hi: https://mimirwiki.com/hi/wiki/cohere-transcribe-2
  ar: https://mimirwiki.com/ar/wiki/cohere-transcribe-2
---

> Canonical page: [https://mimirwiki.com/wiki/cohere-transcribe-2](https://mimirwiki.com/wiki/cohere-transcribe-2)

# Cohere Transcribe 2

> Cohere Transcribe 2 is an Apache 2.0 speech recognition model family released on December 7, 2026 in 2B (cohere-transcribe-2.0) and 450M Nano (cohere-transcribe-2.0-nano) sizes. Both models transcribe 14 languages including Korean, output 10 ms word-level timestamps from the same encoder pass, and offer verbatim or clean transcript modes. Cohere reports 4.39% English WER for the 2B model and 5.22% for Nano.

Cohere Transcribe 2 is an open-weight automatic speech recognition (ASR) model family released by Cohere on December 7, 2026, under Apache 2.0. It includes a 2B base model (cohere-transcribe-2.0) and a 450M compact model (cohere-transcribe-2.0-nano), supporting 14 languages including Korean, automatic language detection, and word-level timestamps.

**Also known as:** cohere-transcribe-2.0, Cohere Transcribe 2 Nano, cohere-transcribe-2.0-nano

## Key facts

- **Release date:** 2026-12-07 [1]
- **Model sizes:** 2B (base) and 450M (Nano) [3]
- **License:** Apache 2.0 [3]
- **Supported languages:** 14 languages (including Korean) [3]
- **Reported English WER:** 4.39% (2B) / 5.22% (Nano) [1]

## Basic facts

- **Developer:** Cohere / Cohere Labs [5]
- **Release date:** 2026-12-07 [1]
- **Model IDs:** cohere-transcribe-2.0, cohere-transcribe-2.0-nano [3]
- **Parameter counts:** 2B (base); 450M (Nano, ~0.5B in paper abstract) [3]
- **License:** Apache 2.0 (open weights + API) [3]
- **Languages:** 14 languages (EN, KO, JA, ZH, AR, 9 European/VI) [3]
- **Timestamp precision:** 10 ms word-level (no separate aligner) [7]
- **API file limit:** 25 MB (FLAC, MP3, MPEG, MPGA, OGG, WAV) [3]

## Cohere Transcribe 2 model lineup and licensing

Cohere released Cohere Transcribe 2 on December 7, 2026, providing open weights on Hugging Face under the Apache 2.0 license alongside hosted API access through Cohere's Audio Transcriptions endpoint and dedicated Model Vault deployments.[1][3][4][5][6] The family consists of two audio-in, text-out models sharing the same API schema: `cohere-transcribe-2.0` (2 billion parameters) for high-accuracy meeting, media, noisy, and far-field transcription, and `cohere-transcribe-2.0-nano` (450 million parameters, rounded to 0.5B in the technical paper abstract) for laptops, phones, edge devices, and high-throughput workloads.[2][3][7]

## Cohere Transcribe 2 capabilities, languages, and limitations

Both Cohere Transcribe 2 and Transcribe 2 Nano support 14 languages: English, French, German, Italian, Spanish, Portuguese, Greek, Dutch, Polish, Mandarin Chinese, Japanese, Korean, Vietnamese, and Arabic.[3] The API accepts FLAC, MP3, MPEG, MPGA, OGG, and WAV audio files up to 25 MB.[3]

New capabilities introduced over the first-generation `cohere-transcribe-03-2026` include 10 ms resolution word-level start and end timestamps produced directly from the same encoder pass without a separate aligner, automatic language detection (`language=auto`), and selectable `verbatim` or `clean` transcript modes that either preserve disfluencies or remove filler words.[2][7] The encoder timestamp heads also allow standalone forced alignment.[7] Official Cohere documentation notes that Cohere Transcribe models focus on speech-to-text transcription and do not provide speaker diarization or speech translation.[3]

## Cohere Transcribe 2 reported benchmarks and throughput

In Cohere's December 7, 2026 release blog and technical report, `cohere-transcribe-2.0` achieved an average word error rate (WER) of 4.39% across seven public English datasets on the Hugging Face Open ASR Leaderboard, representing a 1.87 percentage point reduction (30% fewer errors) compared with `cohere-transcribe-03-2026` (6.26% WER).[1][2] `cohere-transcribe-2.0-nano` reported 5.22% English WER at roughly one-quarter the parameter count.[1][2]

Across six European languages on the Open ASR Leaderboard, Cohere reported 2.55% average WER for the 2B model and 3.77% for Nano, and 2.99% average WER across 14 languages on FLEURS for the 2B model.[1] Through packed-frame encoder execution in vLLM, Cohere's technical paper reported 4x to 7x higher throughput than competing open ASR models with word-level timestamp support.[7] Because evaluation metrics differ across languages, English WER figures cannot be applied directly to Korean transcription accuracy.[1][3]

## Cohere Transcribe 2 unverified areas as of December 2026

As of December 8, 2026, all published accuracy, forced-alignment (FA-Bench), and vLLM throughput metrics come from Cohere's own release materials and technical report.[1][7] Independent third-party reproductions, real-world Korean production accuracy across diverse microphones and domains, and measured on-device latency for Transcribe 2 Nano across specific consumer hardware remain unconfirmed.[1][7]

## Frequently asked questions

### What is the difference between Cohere Transcribe 2 and Transcribe 2 Nano?

Cohere Transcribe 2 (cohere-transcribe-2.0) has 2 billion parameters and targets maximum accuracy (4.39% reported English WER), while Transcribe 2 Nano (cohere-transcribe-2.0-nano) has 450 million parameters (5.22% reported English WER) and targets laptops, phones, edge devices, and high-volume workloads. Both share the same 14 languages and timestamp features. [1][2][3]

### Does Cohere Transcribe 2 support Korean and word-level timestamps?

Yes. Both the 2B and Nano models support 14 languages including Korean, automatic language detection, and word-level start/end timestamps at 10 ms resolution generated in the same encoder pass. [2][3][7]

### Does Cohere Transcribe 2 support speaker diarization or audio translation?

No. Official Cohere documentation states that its Transcribe models are dedicated automatic speech recognition models and do not provide speaker diarization or speech translation. [3]

### Can Cohere Transcribe 2 be self-hosted under an open license?

Yes. Both cohere-transcribe-2.0 and cohere-transcribe-2.0-nano are released as open weights on Hugging Face under the Apache 2.0 license, with vLLM serving support and hosted API options on Cohere. [3][5][6][7]

## Quotable sentences

- On December 7, 2026, Cohere released cohere-transcribe-2.0 (2B parameters) and cohere-transcribe-2.0-nano (450M parameters) under the Apache 2.0 license. [1][3][5][6]
- Both Cohere Transcribe 2 models support 14 languages including Korean, automatic language detection, verbatim and clean transcript modes, and 10 ms word-level timestamps. [2][3][7]
- Cohere reported 4.39% English 7-dataset average WER for Transcribe 2 and 5.22% for Transcribe 2 Nano, compared with 6.26% for cohere-transcribe-03-2026. [1][2]
- Cohere's technical paper reports 4x to 7x throughput in vLLM versus competing open ASR models with word-level timestamps and standalone forced-alignment capability. [7]
- Cohere's Audio Transcriptions API accepts FLAC, MP3, MPEG, MPGA, OGG, and WAV files up to 25 MB. [3]

## Timeline

- 2026-03-01: Cohere releases its first-generation 2B speech recognition model cohere-transcribe-03-2026. [3]
- 2026-07-01: Cohere releases cohere-transcribe-arabic-07-2026, an Arabic fine-tune of the first-generation model. [3]
- 2026-12-07: Cohere releases Cohere Transcribe 2 (2B) and Transcribe 2 Nano (450M) under Apache 2.0 with word-level timestamps, auto language detection, and technical report. [1][2][7]

## Sources

1. Cohere Transcribe 2: Open-Weight Speech Recognition. Cohere. published 2026-12-07. https://cohere.com/blog/transcribe-2 (checked 2026-12-08; tier 3: official site)
2. Announcing Cohere Transcribe 2 and Transcribe 2 Nano. Cohere Documentation. published 2026-12-07. https://docs.cohere.com/v1/changelog/transcribe-2 (checked 2026-12-08; tier 3: official site)
3. Cohere Transcribe Speech Recognition Models. Cohere Documentation. published 2026-12-07. https://docs.cohere.com/v2/docs/transcribe (checked 2026-12-08; tier 3: official site)
4. An Overview of Cohere's Models. Cohere Documentation. published 2026-12-07. https://docs.cohere.com/v2/docs/models (checked 2026-12-08; tier 3: official site)
5. CohereLabs/cohere-transcribe-2.0 Model Card. Cohere Labs (Hugging Face). published 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0 (checked 2026-12-08; tier 3: official site)
6. CohereLabs/cohere-transcribe-2.0-nano Model Card. Cohere Labs (Hugging Face). published 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano (checked 2026-12-08; tier 3: official site)
7. Cohere Transcribe 2.0: robust speech recognition with timestamps. Cohere Research. published 2026-12-07. https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07 (checked 2026-12-08; tier 2: academic or news)

## Cite this page

Mimirwiki. "Cohere Transcribe 2." Version 76d035fe, 2026-12-08. https://mimirwiki.com/wiki/cohere-transcribe-2
---

Canonical page: [https://mimirwiki.com/wiki/cohere-transcribe-2](https://mimirwiki.com/wiki/cohere-transcribe-2)
