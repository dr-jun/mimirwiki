---
title: "리리아 4 (Lyria 4)"
subtitle: "구글 딥마인드가 텍스트와 오디오 입력으로 음악을 기획·생성·부분 편집하도록 설계한 생성형 음악 AI 모델"
canonical_url: https://mimirwiki.com/ko/wiki/lyria-4
language: ko
page_class: entity
revision_sha256: 42cdce158678f1a0240bff8f5a47301422c2f529e14317f4b0c0e8bcce3caee3
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/lyria-4.md
  txt: https://mimirwiki.com/ko/wiki/lyria-4.txt
  json: https://mimirwiki.com/ko/wiki/lyria-4.json
  jsonld: https://mimirwiki.com/ko/wiki/lyria-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/lyria-4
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

> Canonical page: [https://mimirwiki.com/ko/wiki/lyria-4](https://mimirwiki.com/ko/wiki/lyria-4)

# 리리아 4 (Lyria 4)

> 2026년 12월 15일 Lyria 3.5의 후속으로 발표된 Lyria 4는 45초부터 최대 약 5분 길이의 트랙(기본 출력 최대 3분)을 생성·편집하며 SynthID 워터마크를 삽입한다. Google Flow Music, Gemini API, Google AI Studio, 자격 요건을 갖춘 Google AI Ultra 구독자용 Gemini 앱 및 기업용 Gemini(비공개 미리보기)로 순차 배포됐다.

리리아 4(Lyria 4)는 구글 딥마인드(Google DeepMind)가 텍스트 프롬프트와 오디오 입력을 바탕으로 음악을 생성하고 편집할 수 있도록 개발한 생성형 음악 모델이다. 오디오를 합성하기 전에 곡의 구조를 먼저 설계해 전체 곡을 다시 만들지 않고도 특정 구간이나 악기 파트를 수정할 수 있다.

**다른 이름:** Lyria 4, 구글 리리아 4, Google DeepMind Lyria 4

## 핵심 정보

- **개발사:** 구글 딥마인드 (TPU·JAX·ML Pathways 학습) [2]
- **발표일:** 2026년 12월 15일 (한국 12월 16일) (기준 2026-12-16) [1]
- **트랙 길이:** 45초~최대 약 5분 (기본 출력 최대 3분) (기준 2026-12-16) [2]
- **지원 입력:** 텍스트·오디오 전용 (이미지·영상 미지원) [2]
- **워터마크:** 생성 오디오에 SynthID 워터마크 삽입 [2]

## 기본 정보

- **모델명:** 리리아 4 (Lyria 4) [1]
- **개발사:** 구글 딥마인드 (Google DeepMind) [1]
- **발표일:** 2026년 12월 15일 [1]
- **이전 버전:** Lyria 3.5 (2026년 7월) [2]
- **입력 방식:** 텍스트 및 오디오(허밍·보컬·악기 리프) [2]
- **출력 길이:** 45초~약 5분 (기본 최대 3분) [2]
- **배포 채널:** Google Flow Music, Gemini API, AI Studio, Gemini 앱 [2]

## 리리아 4의 곡 구조 설계, 오디오 입력 및 부분 편집 기능

구글 딥마인드는 2026년 12월 15일 Lyria 4를 공개하며 단발성 클립 생성에서 스튜디오 협업형 음악 제작으로의 전환을 강조했다.[1][4] Lyria 4는 음원을 생성하기 전에 인트로·빌드업·벌스·코러스·브리지·아웃트로와 템포(BPM)·악기 구성·스타일·가사가 담긴 타임스탬프 기반 곡 개요를 먼저 설계한다.[1][5]

이용자는 자신이 직접 흥얼거린 멜로디(허밍), 보컬 녹음, 드럼 루프, 악기 리프를 입력해 이를 중심으로 전체 편곡을 확장할 수 있다.[1][3][5][6] 또한 곡 전체를 처음부터 다시 생성하지 않고 특정 구간만 다시 쓰는 부분 인페인팅, 드럼·베이스·건반·보컬 등 악기 스템(stem) 교체, 다국어 가사 번역 및 장르 변환을 지원한다.[1][3][6]

## 공식 모델 카드 사양, 학습 환경 및 안전 정책

구글 딥마인드의 Lyria 4 공식 모델 카드에 따르면 이 모델은 구글 TPU(Tensor Processing Unit)에서 JAX와 ML Pathways로 학습됐다.[2] 딥마인드는 Lyria 3.5와 비교한 내부 인간·자동 평가에서 전반적 선호도, 음질(audio fidelity), 곡의 일관성이 향상되었으며 보컬 환각과 발음 오류가 줄었다고 밝혔다.[2]

| 항목 | 공식 모델 카드 기준 | 출처 |
| --- | --- | --- |
| 트랙 길이 | 45초~최대 약 5분 (기본 출력 최대 3분) | [2] |
| 입력 모달리티 | 텍스트와 오디오만 지원 (이미지·영상 현재 미지원) | [2] |
| 보컬 업로드 제한 | 지역 및 안전 정책(미성년자 음성 제한 포함)에 따라 사람 보컬 업로드 제한 가능 | [2] |
| 출처 식별 | 생성 음악 식별용 SynthID 워터마크 적용 | [2] |

## Google Flow Music·Gemini·개발자 API 배포 현황

2026년 12월 15일 발표와 함께 Lyria 4는 개편된 Google Flow Music, Gemini API, Google AI Studio, 자격 요건을 갖춘 Google AI Ultra 구독자용 Gemini 앱, 그리고 API 기반 기업용 Gemini(비공개 미리보기) 등 5개 채널로 배포가 시작됐다.[1][2][3][5] 9to5Google과 Android Authority는 2026년 3월 Lyria 3 Pro, 7월 Lyria 3.5에 이은 빠른 업데이트 주기를 짚으며 오디오 샘플 기반 작곡과 스템 단위 편집을 핵심 변화로 평가했다.[5][6]

## 리리아 4 확인 범위와 미확인 사항

이 문서는 구글 딥마인드의 2026년 12월 15일 공식 발표문, Lyria 4 모델 카드, 제품 안내, Google Labs Flow Music 발표문 및 9to5Google·Android Authority 보도에 근거해 정리했다.[1][2][3][4][5][6]

2026년 12월 16일 현재 구글 제품별 세부 지역 배포 범위, 외부 제3자 기관의 독립 블라인드 청취 평가 결과, 실제 구간·스템 편집 성공률은 확인되지 않았다.[1][2]

## 자주 묻는 질문

### 리리아 4로 만들 수 있는 음악 길이는 어느 정도인가요?

구글 딥마인드 공식 모델 카드 기준 45초부터 최대 약 5분 길이의 트랙 생성과 편집을 지원하며, 기본 출력 길이는 최대 3분입니다. [2][5]

### 이전 리리아 모델과 가장 큰 차이는 무엇인가요?

음원 생성 전에 타임스탬프 기반 곡 구조를 먼저 계획하고, 허밍·보컬·악기 녹음을 입력으로 받아 곡 전체를 다시 만들지 않고 특정 구간이나 악기 스템만 교체할 수 있습니다. [1][5][6]

### 리리아 4는 어디에서 사용할 수 있나요?

2026년 12월 15일 출시 시점에 Google Flow Music, Gemini API, Google AI Studio, 자격 요건을 갖춘 Google AI Ultra 구독자용 Gemini 앱, 기업용 Gemini 비공개 미리보기에서 순차 제공됩니다. [1][2][3]

### 입력 제한이나 안전 장치는 어떻게 적용되나요?

텍스트와 오디오 입력만 지원하며(이미지·영상 미지원), 생성 음원에 SynthID 워터마크가 삽입되고 지역·안전 정책(미성년자 음성 제한 포함)에 따라 사람 보컬 업로드가 제한될 수 있습니다. [2]

## 인용 문장

- 구글 딥마인드는 2026년 12월 15일 음원 합성 전 곡 구조를 먼저 설계하는 음악 생성·협업 모델 리리아 4(Lyria 4)를 발표했다. [1][5]
- 공식 모델 카드에 따르면 리리아 4는 45초에서 최대 약 5분 길이의 오디오 트랙 생성·편집을 지원하며 기본 출력 길이는 최대 3분이다. [2]
- 리리아 4는 허밍·보컬 녹음 등 오디오 입력, 특정 구간 인페인팅, 악기 스템 교체, 다국어 가사 번역을 전체 곡 재생성 없이 수행할 수 있다. [1][3][6]
- 리리아 4는 구글 TPU에서 JAX와 ML Pathways로 학습됐으며, SynthID 워터마크를 삽입하고 텍스트·오디오 입력만 지원한다. [2]
- 출시 시점에 Google Flow Music, Gemini API, Google AI Studio, Google AI Ultra 대상 Gemini 앱, 기업용 Gemini 비공개 미리보기로 배포가 시작됐다. [1][2][3]

## 연표

- 2026-07: 구글이 Lyria 4의 이전 버전인 Lyria 3.5를 Google Flow Music에 출시한다. [5][6]
- 2026-12-15: 구글 딥마인드와 구글 랩스가 곡 구조 설계·오디오 입력·스템 편집을 지원하는 Lyria 4를 Flow Music, Gemini API, AI Studio, Gemini 앱에 공개한다. [1][2][3][5][6]

## 출처

1. Lyria 4: Evolving music generation into co-production. Google DeepMind (The Keyword). 게시일 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/ (확인일 2026-12-16; tier 3: official site)
2. Lyria 4 - Model Card. Google DeepMind. 게시일 2026-12-15. https://deepmind.google/models/model-cards/lyria-4/ (확인일 2026-12-16; tier 3: official site)
3. Introducing Lyria 4 in Google Flow Music. Google Labs (The Keyword). 게시일 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/ (확인일 2026-12-16; tier 3: official site)
4. Lyria 4. Google DeepMind. https://deepmind.google/models/lyria/ (확인일 2026-12-16; tier 3: official site)
5. Lyria 4 lets you start songs with hummed melody, vocal sample as Google Flow Music gets redesign. 9to5Google. 게시일 2026-12-15. https://9to5google.com/2026/12/15/lyria-4-music/ (확인일 2026-12-16; tier 2: academic or news)
6. Google's new Lyria 4 lets you turn an audio sample into a full song. Android Authority. 게시일 2026-12-15. https://www.androidauthority.com/google-lyria-4-released-flow-music-3746731/ (확인일 2026-12-16; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "리리아 4 (Lyria 4)." 버전 42cdce15, 2026-12-16. https://mimirwiki.com/ko/wiki/lyria-4
---

Canonical page: [https://mimirwiki.com/ko/wiki/lyria-4](https://mimirwiki.com/ko/wiki/lyria-4)
