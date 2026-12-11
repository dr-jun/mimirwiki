---
title: "제미나이 트랜스크라이브 1 (Gemini Transcribe 1)"
subtitle: "저장 녹음과 실시간 음성을 텍스트로 변환하는 구글의 자동 음성 인식(ASR) 모델군"
canonical_url: https://mimirwiki.com/ko/wiki/gemini-transcribe-1
language: ko
page_class: entity
revision_sha256: 40201c27a52992ef2c243009b93ed052efe4cbdd64a9930ae97c37fde6e2eeac
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/gemini-transcribe-1.md
  txt: https://mimirwiki.com/ko/wiki/gemini-transcribe-1.txt
  json: https://mimirwiki.com/ko/wiki/gemini-transcribe-1.json
  jsonld: https://mimirwiki.com/ko/wiki/gemini-transcribe-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-transcribe-1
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

> Canonical page: [https://mimirwiki.com/ko/wiki/gemini-transcribe-1](https://mimirwiki.com/ko/wiki/gemini-transcribe-1)

# 제미나이 트랜스크라이브 1 (Gemini Transcribe 1)

> 제미나이 트랜스크라이브 1(Gemini Transcribe 1)은 구글이 2026년 12월 10일 17:00 UTC 출시한 자동 음성 인식(ASR) 모델군이다. 녹음용 모델은 단일 최대 8시간 입력과 단어별 타임스탬프, 93개 언어를 지원하며 실시간 모델(Gemini Transcribe Live 1)은 연결당 최대 10분 및 세션 재개 조건 아래 88개 언어의 임시·확정 전사를 반환한다.

제미나이 트랜스크라이브 1(Gemini Transcribe 1)은 구글(Google)이 2026년 12월 10일 17:00 UTC(한국시간 12월 11일 02:00) 발표한 자동 음성 인식(ASR, automatic speech recognition) 모델군이다. Gemini Transcribe 1은 최대 8시간의 저장 녹음과 단어별 시간 표시를 지원하고, Gemini Transcribe Live 1은 진행 중인 음성의 실시간 전사를 수행한다. 한국어를 포함해 녹음용 93개, 실시간용 88개 언어를 지원한다.

**다른 이름:** Gemini Transcribe 1, Gemini Transcribe Live 1

## 핵심 정보

- **개발사:** 구글 / 구글 딥마인드 [1]
- **출시 발표:** 2026-12-10 17:00 UTC (12-11 02:00 KST) [1]
- **최대 입력 길이:** 녹음 8시간 / 실시간 연결당 10분 (기준 2026-12-11) [2]
- **지원 언어 수:** 녹음용 93개 / 실시간용 88개 (한국어 포함) (기준 2026-12-11) [3]

## 기본 정보

- **모델군:** Gemini Transcribe 1 / Live 1 [1]
- **개발사:** 구글 / 구글 딥마인드 [3]
- **용도:** 자동 음성 인식 (ASR) [1]
- **발표 시각:** 2026년 12월 10일 17:00 UTC [1]
- **녹음 입력 한도:** 단일 최대 8시간 (기준 2026-12-11) [2]
- **실시간 연결 한도:** 연결당 최대 10분 (세션 재개 지원) (기준 2026-12-11) [2]
- **지원 언어:** 녹음용 93개, 실시간용 88개 (기준 2026-12-11) [3]
- **제공 경로:** Google Cloud 및 Gemini API [7]

## 제미나이 트랜스크라이브 1 개요

제미나이 트랜스크라이브 1(Gemini Transcribe 1)은 구글(Google)이 2026년 12월 10일 17:00 UTC(한국시간 12월 11일 02:00) 출시를 발표한 자동 음성 인식(ASR) 모델군이다.[1][7] 저장된 녹음 파일을 처리하는 Gemini Transcribe 1과 진행 중인 음성을 실시간으로 옮기는 Gemini Transcribe Live 1 두 가지로 나뉜다.[1][7]

두 모델은 Google Cloud와 Gemini API를 통해 제공되며, 각 플랫폼의 공식 문서와 변경 기록, API 요금표에서 제공 조건과 단가를 안내한다.[2][4][7]

## 제미나이 트랜스크라이브 1 녹음 전사와 화자 구분

녹음용 모델인 Gemini Transcribe 1은 최대 8시간 분량의 단일 음성 입력과 단어별 시간 표시(word-level timestamps)를 지원한다.[2] 모델 카드와 개발 문서에 따르면 한국어를 포함해 93개 언어를 지원하며 일부 언어는 실험 단계이다.[2][3]

발화자를 나누는 화자 구분(diarization) 기능은 최대 8명까지 지원하지만 짧은 녹음에만 적용된다.[1][2][3] 출시 발표문과 모델 카드는 15분 미만, Google Cloud 문서는 최대 15분으로 표기하며 Cloud 문서에서는 3명 이상 화자 구분을 실험 기능으로 분류한다.[1][2][3]

## 제미나이 트랜스크라이브 라이브 1 실시간 전사

실시간 모델인 Gemini Transcribe Live 1은 발화가 진행되는 도중 임시 결과와 확정 결과를 순차적으로 반환한다.[1][2] 한국어를 포함해 88개 언어를 지원하며 일부 언어는 실험 단계로 안내된다.[3]

Google Cloud 개발 문서는 실시간 모델의 연결당 최대 10분 제한과 장시간 이용 시 필요한 세션 재개(session resumption) 조건을 명시하고 있다.[2]

## 제미나이 트랜스크라이브 1 외부 평가와 미확인 사항

독립 평가 기관 Artificial Analysis는 비스트리밍(녹음형) 음성 인식 순위표에 Gemini Transcribe 1을 등재했으며, 단어 오류율(WER)을 포함한 ASR 평가 방법론을 별도 공개하고 있다.[5][6]

2026년 12월 11일 기준 모든 언어·억양·통화 환경에서의 실제 정확도와 배포 경로별 실제 청구 금액은 특정 벤치마크 조건이나 요금표 가정만으로 일반화하기 어렵다.[4][6]

## 자주 묻는 질문

### Gemini Transcribe 1과 Gemini Transcribe Live 1의 차이는 무엇인가요?

Gemini Transcribe 1은 최대 8시간 저장 녹음과 단어별 타임스탬프를 지원하는 93개 언어용 녹음 모델이고, Gemini Transcribe Live 1은 말하는 도중 임시·확정 결과를 반환하는 88개 언어용 실시간 스트리밍 모델입니다. [1][2][3]

### 화자 구분(diarization) 기능에는 어떤 제한이 있나요?

최대 8명 화자 구분은 짧은 녹음에만 적용됩니다(발표문·모델 카드 기준 15분 미만, Cloud 문서 기준 최대 15분). 또한 Cloud 문서에서 3명 이상 화자 구분은 실험 기능으로 분류됩니다. [1][2][3]

### 실시간 모델의 연결 시간 제한은 어떻게 되나요?

Google Cloud 문서는 연결당 최대 10분 제한과 연속 사용을 위한 세션 재개 조건을 안내하고 있습니다. [2]

### 한국어 음성 인식을 지원하나요?

네. 한국어는 녹음용 93개 언어와 실시간용 88개 언어 모두에 포함되어 있습니다. 다만 전체 지원 언어 중 일부는 실험 단계입니다. [3]

## 인용 문장

- 구글은 2026년 12월 10일 17:00 UTC(한국시간 12월 11일 02:00) 자동 음성 인식 모델군 Gemini Transcribe 1과 Gemini Transcribe Live 1 출시를 발표했다. [1][7]
- Gemini Transcribe 1은 최대 8시간 단일 입력, 단어별 시간 표시, 한국어 포함 93개 언어를 지원한다. [2][3]
- 최대 8명 화자 구분은 짧은 녹음(모델 카드 15분 미만, Cloud 문서 최대 15분)에만 적용되며 Cloud 문서에서 3명 이상은 실험 기능이다. [1][2][3]
- Gemini Transcribe Live 1은 88개 언어의 임시·확정 실시간 전사를 지원하며 Google Cloud 문서는 연결당 최대 10분 및 세션 재개 조건을 명시한다. [2][3]
- Artificial Analysis는 녹음형 음성 인식 순위표에 Gemini Transcribe 1을 등재하고 ASR 평가 방법론을 공개하고 있다. [5][6]

## 연표

- 2026-12-10: 구글이 17:00 UTC에 Gemini Transcribe 1 및 Live 1 출시를 발표하고 Cloud 문서와 Gemini API 변경 기록을 갱신했다. [1][2][7]

## 출처

1. Gemini Transcribe 1 launch announcement. Google. 게시일 2026-12-10. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/ (확인일 2026-12-11; tier 3: official site)
2. Gemini Transcribe 1 model documentation. Google Cloud. 게시일 2026-12-10. https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1 (확인일 2026-12-11; tier 3: official site)
3. Gemini Transcribe 1 Model Card. Google DeepMind. https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf (확인일 2026-12-11; tier 3: official site)
4. Gemini API Pricing. Google AI Studio. https://aistudio.google.com/docs/pricing.md (확인일 2026-12-11; tier 3: official site)
5. Non-Streaming Speech-to-Text Leaderboard. Artificial Analysis. https://artificialanalysis.ai/speech-to-text/non-streaming (확인일 2026-12-11; tier 2: academic or news)
6. Speech-to-Text Evaluation Methodology. Artificial Analysis. https://artificialanalysis.ai/methodology/speech-to-text (확인일 2026-12-11; tier 2: academic or news)
7. Gemini API Changelog (2026-12-10). Google AI Studio. 게시일 2026-12-10. https://aistudio.google.com/docs/changelog (확인일 2026-12-11; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "제미나이 트랜스크라이브 1 (Gemini Transcribe 1)." 버전 40201c27, 2026-12-11. https://mimirwiki.com/ko/wiki/gemini-transcribe-1
---

Canonical page: [https://mimirwiki.com/ko/wiki/gemini-transcribe-1](https://mimirwiki.com/ko/wiki/gemini-transcribe-1)
