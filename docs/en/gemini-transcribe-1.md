---
title: "Gemini Transcribe 1"
subtitle: "Google automatic speech recognition model family for recorded and live audio"
canonical_url: https://mimirwiki.com/wiki/gemini-transcribe-1
language: en
page_class: entity
revision_sha256: 699a5190f4ab4eea63c0e774b006f79202f9532bb0657fefaa34af0a977a9ec1
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/gemini-transcribe-1.md
  txt: https://mimirwiki.com/wiki/gemini-transcribe-1.txt
  json: https://mimirwiki.com/wiki/gemini-transcribe-1.json
  jsonld: https://mimirwiki.com/wiki/gemini-transcribe-1.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/gemini-transcribe-1
  ja: https://mimirwiki.com/ja/wiki/gemini-transcribe-1
  zh: https://mimirwiki.com/zh/wiki/gemini-transcribe-1
  es: https://mimirwiki.com/es/wiki/gemini-transcribe-1
  de: https://mimirwiki.com/de/wiki/gemini-transcribe-1
  fr: https://mimirwiki.com/fr/wiki/gemini-transcribe-1
  pt: https://mimirwiki.com/pt/wiki/gemini-transcribe-1
  ru: https://mimirwiki.com/ru/wiki/gemini-transcribe-1
  it: https://mimirwiki.com/it/wiki/gemini-transcribe-1
  hi: https://mimirwiki.com/hi/wiki/gemini-transcribe-1
  ar: https://mimirwiki.com/ar/wiki/gemini-transcribe-1
---

> Canonical page: [https://mimirwiki.com/wiki/gemini-transcribe-1](https://mimirwiki.com/wiki/gemini-transcribe-1)

# Gemini Transcribe 1

> Gemini Transcribe 1 is Google's automatic speech recognition (ASR) model family launched on 2026-12-10 (17:00 UTC), pairing Gemini Transcribe 1 for recorded audio (up to 8 hours per input, word-level timestamps, 93 languages) with Gemini Transcribe Live 1 for real-time streaming audio (up to 10 minutes per connection with session resumption, 88 languages). Speaker diarization supports up to 8 speakers on short clips under documented limits.

Gemini Transcribe 1 is an automatic speech recognition (ASR) model family announced by Google on 2026-12-10 at 17:00 UTC. Gemini Transcribe 1 transcribes pre-recorded audio up to 8 hours per input with word-level timestamps, while Gemini Transcribe Live 1 streams interim and final transcripts for live audio. The models support 93 recorded and 88 live languages, including Korean.

**Also known as:** Gemini Transcribe Live 1, Google Gemini Transcribe 1

## Key facts

- **Developer:** Google / Google DeepMind [1]
- **Release date:** 2026-12-10 17:00 UTC (12-11 02:00 KST) [1]
- **Max input length:** 8 hours (recorded); 10 min/conn (live) (as of 2026-12-11) [2]
- **Language coverage:** 93 recorded / 88 live (incl. Korean) (as of 2026-12-11) [3]

## Basic facts

- **Model family:** Gemini Transcribe 1 / Live 1 [1]
- **Developer:** Google / Google DeepMind [3]
- **Task:** Automatic speech recognition (ASR) [1]
- **Announced:** 2026-12-10 17:00 UTC [1]
- **Recorded input limit:** Up to 8 hours per input (as of 2026-12-11) [2]
- **Live connection limit:** Up to 10 minutes per connection (as of 2026-12-11) [2]
- **Languages supported:** 93 (recorded), 88 (live) (as of 2026-12-11) [3]
- **Distribution channels:** Google Cloud and Gemini API [7]

## Gemini Transcribe 1 overview

Gemini Transcribe 1 is Google's automatic speech recognition (ASR) model family announced on 2026-12-10 at 17:00 UTC (2026-12-11 at 02:00 KST).[1][7] The family consists of two specialized variants: Gemini Transcribe 1 for pre-recorded audio files and Gemini Transcribe Live 1 for real-time streaming speech.[1][7]

Google distributes the models through Google Cloud and the Gemini API, with separate documentation governing platform availability, model identifiers, and API audio-input and text-output pricing.[2][4][7]

## Gemini Transcribe 1 recorded audio and speaker diarization

Gemini Transcribe 1 processes single recorded audio inputs up to 8 hours long and generates word-level timestamps.[2] According to Google's model card and documentation, the recorded model supports 93 languages including Korean, though a subset of languages remains experimental.[2][3]

Speaker diarization (separating utterances by speaker) supports up to 8 speakers on short recordings only.[1][2][3] Google's launch post and model card describe this limit as under 15 minutes, while Google Cloud documentation specifies up to 15 minutes and marks diarization for three or more speakers as an experimental feature.[1][2][3]

## Gemini Transcribe Live 1 real-time transcription

Gemini Transcribe Live 1 transcribes ongoing speech in real time, returning both interim and finalized transcript results as speakers talk.[1][2] The live model supports 88 languages including Korean, with some languages designated as experimental.[3]

Google Cloud documentation specifies a maximum duration of 10 minutes per streaming connection along with session resumption requirements for longer real-time sessions.[2]

## Gemini Transcribe 1 external evaluation and unverified scope

Independent benchmarking tracker Artificial Analysis lists Gemini Transcribe 1 on its non-streaming speech-to-text leaderboard and publishes its speech-to-text evaluation methodology, including word error rate (WER) testing scopes.[5][6]

As of 2026-12-11, real-world transcription accuracy across all languages, accents, and telephony conditions, as well as actual customer billing totals across deployment paths, cannot be generalized solely from benchmark datasets or list pricing assumptions.[4][6]

## Frequently asked questions

### What is the difference between Gemini Transcribe 1 and Gemini Transcribe Live 1?

Gemini Transcribe 1 transcribes pre-recorded audio up to 8 hours per input with word-level timestamps across 93 languages, whereas Gemini Transcribe Live 1 handles live streaming audio with interim and final results across 88 languages. [1][2][3]

### What are the limits on speaker diarization in Gemini Transcribe 1?

Speaker diarization for up to 8 speakers applies only to short recordings (under 15 minutes in the blog post and model card; up to 15 minutes in Google Cloud docs), and diarization for three or more speakers is labeled experimental in Cloud documentation. [1][2][3]

### How long can a Gemini Transcribe Live 1 streaming connection run?

Google Cloud documentation specifies up to 10 minutes per connection, with session resumption requirements for continuing beyond that window. [2]

### Does Gemini Transcribe 1 support Korean?

Yes. Korean is included among the 93 languages supported by Gemini Transcribe 1 and the 88 languages supported by Gemini Transcribe Live 1, though some supported languages are experimental. [3]

## Quotable sentences

- Google announced the Gemini Transcribe 1 and Gemini Transcribe Live 1 automatic speech recognition models on 2026-12-10 at 17:00 UTC. [1][7]
- Gemini Transcribe 1 supports up to 8 hours of recorded audio per single input with word-level timestamps across 93 languages including Korean. [2][3]
- Speaker diarization for up to 8 speakers applies only to short clips (under 15 minutes in the model card, up to 15 minutes in Cloud docs), with 3+ speakers marked experimental in Cloud docs. [1][2][3]
- Gemini Transcribe Live 1 returns interim and final streaming transcripts across 88 languages, with Google Cloud documenting a 10-minute per-connection limit and session resumption rules. [2][3]
- Artificial Analysis lists Gemini Transcribe 1 on its non-streaming speech-to-text leaderboard under its published ASR evaluation methodology. [5][6]

## Timeline

- 2026-12-10: Google announces Gemini Transcribe 1 and Gemini Transcribe Live 1 at 17:00 UTC and updates Google Cloud docs and Gemini API changelog. [1][2][7]

## Sources

1. Gemini Transcribe 1 launch announcement. Google. published 2026-12-10. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/ (checked 2026-12-11; tier 3: official site)
2. Gemini Transcribe 1 model documentation. Google Cloud. published 2026-12-10. https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1 (checked 2026-12-11; tier 3: official site)
3. Gemini Transcribe 1 Model Card. Google DeepMind. https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf (checked 2026-12-11; tier 3: official site)
4. Gemini API Pricing. Google AI Studio. https://aistudio.google.com/docs/pricing.md (checked 2026-12-11; tier 3: official site)
5. Non-Streaming Speech-to-Text Leaderboard. Artificial Analysis. https://artificialanalysis.ai/speech-to-text/non-streaming (checked 2026-12-11; tier 2: academic or news)
6. Speech-to-Text Evaluation Methodology. Artificial Analysis. https://artificialanalysis.ai/methodology/speech-to-text (checked 2026-12-11; tier 2: academic or news)
7. Gemini API Changelog (2026-12-10). Google AI Studio. published 2026-12-10. https://aistudio.google.com/docs/changelog (checked 2026-12-11; tier 3: official site)

## Cite this page

Mimirwiki. "Gemini Transcribe 1." Version 699a5190, 2026-12-11. https://mimirwiki.com/wiki/gemini-transcribe-1
---

Canonical page: [https://mimirwiki.com/wiki/gemini-transcribe-1](https://mimirwiki.com/wiki/gemini-transcribe-1)
