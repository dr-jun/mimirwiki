---
title: "Kanana-2-o-1.3b"
subtitle: "Kakao's compact on-device omnimodal AI model processing text, images, and audio into text responses"
canonical_url: https://mimirwiki.com/wiki/kanana-2-o-1-3b
language: en
page_class: entity
revision_sha256: c2a213f06fef0a02275073d5912b1bf5306b619d1e9071aa3ecebd2eb1c564b2
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/kanana-2-o-1-3b.md
  txt: https://mimirwiki.com/wiki/kanana-2-o-1-3b.txt
  json: https://mimirwiki.com/wiki/kanana-2-o-1-3b.json
  jsonld: https://mimirwiki.com/wiki/kanana-2-o-1-3b.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b
  ja: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b
  zh: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b
  es: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b
  de: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b
  fr: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b
  pt: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b
  ru: https://mimirwiki.com/ru/wiki/kanana-2-o-1-3b
  it: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b
  hi: https://mimirwiki.com/hi/wiki/kanana-2-o-1-3b
  ar: https://mimirwiki.com/ar/wiki/kanana-2-o-1-3b
---

> Canonical page: [https://mimirwiki.com/wiki/kanana-2-o-1-3b](https://mimirwiki.com/wiki/kanana-2-o-1-3b)

# Kanana-2-o-1.3b

> Kanana-2-o-1.3b is Kakao's lightweight on-device omnimodal model published on December 11, 2026 alongside a 4-bit quantized W4A16 variant and a DFlash2 speculative decoding draft model. Built from Kakao's 1.29B language model with tiny vision and audio encoders (1.53B total parameters), it supports streaming Korean-English speech transcription and translation, multi-speaker diarization for up to 7 speakers and 20 minutes, and tool calling under the Kanana Open License.

Kanana-2-o-1.3b is a compact on-device omnimodal AI model released by Kakao on December 11, 2026 on Hugging Face under the Kanana Open License. Totaling about 1.53 billion parameters across language, vision, and audio components, it accepts combined text, image, and audio inputs in Korean and English and produces text outputs.

**Also known as:** kanana-2-o-1.3b, Kakao Kanana-2-o-1.3b

## Key facts

- **Developer:** Kakao Corp. [1]
- **Release Date:** 2026-12-11 (Hugging Face) [1]
- **Total Parameters:** 1.53B (1.29B LLM + vision/audio encoders) [3]
- **Modalities:** Text, image, and audio input; text output [3]
- **License:** Kanana Open License (conditional commercial) [4]

## Basic facts

- **Model Name:** Kanana-2-o-1.3b [3]
- **Developer:** Kakao Corp. [1]
- **Release Date:** 2026-12-11 [1]
- **Languages:** Korean, English [3]
- **Total Parameters:** 1.53 billion (LLM 1.29B, encoders 238.5M) [3]
- **Released Variants:** Base (BF16), W4A16 4-bit, DFlash2 draft [1]
- **Multi-Speaker ASR:** Up to 7 speakers, up to 20 minutes [3]
- **License:** Kanana Open License (dated 2025-07-17) [4]
- **Repository:** huggingface.co/kakaocorp/kanana-2-o-1.3b [3]

## Kanana-2-o-1.3b architecture and released variants

Following its October 2026 if(kakao)26 roadmap and earlier standalone releases of its vision encoder (October 2026) and audio encoder (December 2026), Kakao released Kanana-2-o-1.3b on December 11, 2026 on Hugging Face.[1][2][3] Designed for local execution on smartphones and resource-constrained devices without transmitting photos or voice recordings to external servers, the model combines five modules totaling 1.53 billion parameters.[1][3]

| Component | Module Name | Parameters |
| --- | --- | --- |
| Language model | kanana-2-1.3b-instruct | 1.29B |
| Vision encoder | kanana-2-vision-encoder-tiny | 98.7M |
| Vision projector | 2x2 patch merger (MLP) | 6.8M |
| Audio encoder | kanana-2-audio-encoder-tiny | 122M |
| Audio projector | 1-D C-Abstractor | 11M |
| Total | Kanana-2-o-1.3b | 1.53B |

Alongside the base BF16 weights, Kakao published a 4-bit quantized branch (`w4a16`) that reduces memory usage to roughly one-third and an auxiliary `dflash2` branch providing a speculative decoding draft model to accelerate generation.[1][3][5][6]

## Kanana-2-o-1.3b omnimodal capabilities and speech features

Kanana-2-o-1.3b processes text, images, and audio together within a single request and generates text responses in Korean and English.[1][3] For example, a user can supply a photograph of a notice alongside a spoken question so the model interprets both visual and spoken inputs jointly, or issue typed instructions referencing an audio clip.[1][3]

According to the official Hugging Face model card, Kanana-2-o-1.3b supports streaming speech-to-text (STT) transcription and Korean-English translation that emits text in short blocks while audio is still arriving, multi-speaker automatic speech recognition (ASR) with speaker labels and timestamps for up to 7 speakers and up to 20 minutes of audio, and function or tool calling triggered from either typed or spoken requests through the OpenAI tools interface.[3] The model can be loaded via Hugging Face Transformers (`trust_remote_code=True`) or deployed with vLLM.[3]

## Kanana-2-o-1.3b evaluation results and Korean speech benchmarks

In its December 11, 2026 release announcement, Kakao reported evaluating Kanana-2-o-1.3b across 52 benchmarks grouped into 6 domains, stating that the model achieved average scores of 74.1 in Korean image understanding (13.1 points above Naver's HyperCLOVAX-SEED-Omni-8B in Kakao's comparison) and 65.6 in Korean audio understanding (0.3 points above Krafton's Raon-Speech-9B).[1]

The official model card cites two Korean speech evaluation papers: KVoiceBench, KOpenAudioBench, and KMMAU (arXiv:2605.27984, 12,345 samples across Korean SpokenQA and audio understanding) and KoALa-Bench (arXiv:2604.19782, published at EMNLP 2026 covering six tasks on Korean speech understanding, faithfulness, and Korean cultural and CSAT listening questions).[3][7][8]

## Kanana-2-o-1.3b license terms and unconfirmed areas

Kanana-2-o-1.3b is distributed under the Kanana Open License Agreement (dated July 17, 2025), which grants a non-exclusive, worldwide, royalty-free limited license to use, modify, and redistribute the model subject to Kakao's Guidelines for Responsible AI, notice preservation, modification marking, and displaying "Powered by Kanana" on related interfaces or documentation.[4] Under Section 4.1 of the license, a separate commercial license from Kakao is required to offer or resell third-party access via API or cloud services, embed the model in third-party system integration or on-premise solutions, or offer or resell it embedded in third-party on-device products; outside those Section 4.1 cases, Section 4.2 permits using the model to develop and operate one's own services without a separate commercial license.[4] Kakao claims no rights over generated outputs.[4]

As of December 12, 2026, independent measurements of per-device inference speed, memory footprint, and battery consumption across smartphones, real-world quality on long recordings and regional Korean dialects, and case-by-case commercial licensing determinations for specific business models remain unverified.[1][3][4]

## Frequently asked questions

### What inputs and outputs does Kanana-2-o-1.3b support?

Kanana-2-o-1.3b accepts text, images, and audio individually or combined in a single request across Korean and English, and responds in text. It supports document and photo understanding, streaming speech transcription and translation, multi-speaker transcription, and typed or spoken tool calling. [1][3]

### How is Kanana-2-o-1.3b packaged for on-device deployment?

Along with the 1.53B-parameter base BF16 weights, Kakao released a 4-bit quantized W4A16 branch that cuts memory use to about one-third and a DFlash2 speculative decoding draft model branch for faster generation. [1][5][6]

### What are the limits of Kanana-2-o-1.3b's multi-speaker transcription?

According to Kakao's official model card, Kanana-2-o-1.3b handles multi-speaker automatic speech recognition with speaker labels and timestamps for conversations of up to 7 speakers and up to 20 minutes. [3]

### Can Kanana-2-o-1.3b be used commercially under the Kanana Open License?

Yes, with conditions. Section 4.2 allows using Kanana-2-o-1.3b to build and operate your own services without a separate commercial license if you follow attribution and responsible AI rules, while Section 4.1 requires a separate Kakao commercial license to resell or offer it to third parties via API/cloud, system integration/on-premise solutions, or embedded on-device products. [4]

### What benchmarks were cited for Kanana-2-o-1.3b's Korean audio evaluation?

Kakao reported evaluating 52 benchmarks across 6 domains (scoring 74.1 in Korean image and 65.6 in Korean audio) and cited KVoiceBench, KOpenAudioBench, KMMAU (arXiv:2605.27984) and KoALa-Bench (arXiv:2604.19782) on its Hugging Face model card. [1][3][7][8]

## Quotable sentences

- Kakao released Kanana-2-o-1.3b on Hugging Face on December 11, 2026 as an on-device omnimodal model accepting text, image, and audio inputs and generating text outputs. [1][3]
- Kanana-2-o-1.3b has 1.53 billion total parameters, combining the 1.29B kanana-2-1.3b-instruct language model with tiny vision (98.7M) and audio (122M) encoders and projectors. [3]
- Alongside the BF16 base weights, Kakao published a W4A16 4-bit quantized branch reducing memory use to roughly one-third and a DFlash2 draft model branch for speculative decoding. [1][5][6]
- Kanana-2-o-1.3b supports streaming Korean-English speech transcription and translation as well as multi-speaker diarization for up to 7 speakers and up to 20 minutes. [3]
- In Kakao's 52-benchmark evaluation across 6 domains, Kanana-2-o-1.3b averaged 74.1 in Korean image understanding and 65.6 in Korean audio understanding. [1]
- Under the Kanana Open License, operating one's own service is permitted without a separate commercial license, whereas offering or reselling the model to third parties via API, cloud, SI/on-premise, or embedded on-device products requires a separate Kakao commercial license. [4]

## Timeline

- 2025-07-17: Kakao dates the Kanana Open License Agreement governing Kanana model releases. [4]
- 2026-10: Kakao outlines its omnimodal open-source roadmap at if(kakao)26 and releases its vision encoder. [1]
- 2026-12: Kakao releases its standalone audio encoder prior to the integrated omnimodal model. [1]
- 2026-12-11: Kakao releases Kanana-2-o-1.3b (BF16, W4A16, and DFlash2 branches) on Hugging Face alongside a technical blog post. [1][2][3]

## Sources

1. 카카오, 온디바이스 옴니모달 AI 모델 오픈소스 공개…기기에서 텍스트·이미지·음성 이해. Kakao Corp.. published 2026-12-11. https://www.kakaocorp.com/page/detail/12224?lang=KOR (checked 2026-12-12; tier 3: official site)
2. 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기. Kakao Tech. published 2026-12-11. https://tech.kakao.com/posts/853 (checked 2026-12-12; tier 3: official site)
3. kakaocorp/kanana-2-o-1.3b Model Card. Kakao Corp. (Hugging Face). published 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b (checked 2026-12-12; tier 3: official site)
4. Kanana Open License Agreement. Kakao Corp.. published 2025-07-17. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/raw/main/LICENSE (checked 2026-12-12; tier 3: official site)
5. kakaocorp/kanana-2-o-1.3b (w4a16 branch). Kakao Corp. (Hugging Face). published 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/w4a16 (checked 2026-12-12; tier 3: official site)
6. kakaocorp/kanana-2-o-1.3b (dflash2 branch). Kakao Corp. (Hugging Face). published 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/dflash2 (checked 2026-12-12; tier 3: official site)
7. KVoiceBench, KOpenAudioBench, and KMMAU: Agent-Driven Korean Speech Benchmarks for Evaluating SpeechLMs. arXiv. published 2026-05-27. https://arxiv.org/abs/2605.27984 (checked 2026-12-12; tier 2: academic or news)
8. KoALa-Bench: Evaluating Large Audio Language Models on Korean Speech Understanding and Faithfulness. arXiv. published 2026-03-30. https://arxiv.org/abs/2604.19782 (checked 2026-12-12; tier 2: academic or news)

## Cite this page

Mimirwiki. "Kanana-2-o-1.3b." Version c2a213f0, 2026-12-12. https://mimirwiki.com/wiki/kanana-2-o-1-3b
---

Canonical page: [https://mimirwiki.com/wiki/kanana-2-o-1-3b](https://mimirwiki.com/wiki/kanana-2-o-1-3b)
