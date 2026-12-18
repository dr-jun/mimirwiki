---
title: "임베딩젬마 생의학 모델"
subtitle: "의료 영상·임상 문서·단일세포 데이터를 공통 768차원 벡터로 변환하는 구글의 오픈 가중치 임베딩 모델"
canonical_url: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed
language: ko
page_class: entity
revision_sha256: 80a2a105a364a562690516706feb72525d98b11bd7e1f1b528bd27c773975337
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed.md
  txt: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed.txt
  json: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed.json
  jsonld: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed.jsonld
translations:
  en: https://mimirwiki.com/wiki/embeddinggemma-biomed
  ja: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed
  zh: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed
  es: https://mimirwiki.com/es/wiki/embeddinggemma-biomed
  de: https://mimirwiki.com/de/wiki/embeddinggemma-biomed
  fr: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed
  pt: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed
  ru: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed
  it: https://mimirwiki.com/it/wiki/embeddinggemma-biomed
  hi: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed
  ar: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed
---

> Canonical page: [https://mimirwiki.com/ko/wiki/embeddinggemma-biomed](https://mimirwiki.com/ko/wiki/embeddinggemma-biomed)

# 임베딩젬마 생의학 모델

> Gemma 4 기반의 EmbeddingGemma 2 아키텍처를 의료 분야에 특화한 740M 통합 체크포인트로, 텍스트 전용 270M(메모리 약 550MB) 또는 텍스트·영상 440M(bfloat16 기준 약 880MB) 인코더를 선택해 구동할 수 있으며 8,192토큰 맥락과 512·256차원 압축(MRL), LiteRT-LM 온디바이스 실행을 지원한다. 구글은 33개 주요 생의학 벤치마크 중 32개에서 기존 특화 모델을 앞섰다고 보고했으나, 가중치에는 HAI-DEF 이용약관이 적용되며 실제 임상 적용 전 별도 검증이 필요하다.

임베딩젬마 생의학 모델(EmbeddingGemma for Biomedicine)은 구글이 2026년 12월 17일 Health AI Developer Foundations(HAI-DEF)를 통해 공개한 오픈 가중치 멀티모달 임베딩 모델로, 의료 영상·임상 텍스트·단일세포 유전자 발현 데이터를 하나의 768차원 숫자 벡터 공간으로 매핑한다.

**다른 이름:** EmbeddingGemma for Biomedicine, EmbeddingGemma Biomed, 임베딩젬마 바이오메드

## 핵심 정보

- **개발사:** 구글 (Health AI Developer Foundations / HAI-DEF) [1]
- **공개일:** 2026년 12월 17일 [1]
- **구조 및 규모:** EmbeddingGemma 2 (Gemma 4 기반), 740M 통합 (텍스트 270M · 텍스트+영상 440M) [2]
- **출력 및 맥락:** 768차원 벡터 (MRL 512·256차원 압축 지원), 최대 8,192토큰 [2]
- **이용약관:** Health AI Developer Foundations (HAI-DEF) 이용약관 [6]

## 기본 정보

- **개발사:** Google Health / Google [1]
- **공개일:** 2026년 12월 17일 [1]
- **기반 아키텍처:** EmbeddingGemma 2 (Gemma 4 기반) [2]
- **지원 입력:** 2D·다각도 의료 영상, 임상 텍스트, 단일세포 유전자 발현 데이터 [2]
- **벡터 차원:** 768차원 (MRL로 512·256차원 축소 가능) [2]
- **온디바이스 지원:** LiteRT-LM 번들 (270M, 440M, 740M) [3]

## 개요 및 멀티모달 검색 용도

구글은 2026년 12월 17일 의료 AI 개발자 기반 도구군(Health AI Developer Foundations, HAI-DEF)의 일부로 임베딩젬마 생의학 모델(EmbeddingGemma for Biomedicine)을 공개했다.[1][2] 이 모델은 문장을 직접 생성하는 대신 입력 자료를 숫자 벡터로 변환해 출력하며, 개발자가 민감한 환자 기록을 외부 서버로 보내지 않고 병원 내부망이나 워크스테이션에서 검색·분류·검색 증강 생성(RAG) 시스템을 구축하도록 설계되었다.[2] 방사선·유방촬영·피부과·안과·병리학 2D 및 다각도 의료 영상, 전자의무기록(EHR)·임상 노트·진료 지침·의학 논문 등 임상 텍스트, 그리고 직렬화된 단일세포 유전자 발현 프로필을 하나의 768차원 벡터 공간에 통합 표현한다.[2]

## 모듈형 구조, 맥락 길이 및 온디바이스 실행

Gemma 4 기반 EmbeddingGemma 2 구조를 채택한 740M 통합 체크포인트는 작업에 필요한 인코더만 골라 적재할 수 있다.[2] 텍스트 전용 270M 활성 매개변수 구성은 bfloat16 기준 약 550MB, 텍스트·영상 440M 구성은 약 880MB 메모리를 사용하며 모두 동일한 호환 벡터 공간으로 투영된다.[2] 8,192토큰 맥락 창으로 전체 영상 판독문, 다중 리소스 FHIR 환자 요약, 4방향 유방촬영 검사 영상을 한 번에 임베딩할 수 있고, 마트료시카 표현 학습(MRL)을 통해 768차원을 512차원이나 256차원으로 줄여 벡터 색인 크기를 축소할 수 있다.[2] 가중치는 Google Cloud Model Garden, 허깅페이스, 캐글, Google-Health 깃허브 및 Google AI Edge의 LiteRT-LM 온디바이스 번들로 배포된다.[3][4][5]

## 개발사 평가 결과 및 이용약관

구글 개발자 문서에 따르면 이 모델은 33개 주요 생의학 과제 중 32개에서 기존 특화 기준 모델을 상회했으며, 영상·임상 텍스트 27개 벤치마크 중 26개에서 MedSigLIP을, 인간 단일세포 선형 프로브 6개 전 항목에서 scFoundation을 앞섰다.[2] VinDr-Mammo 4방향 유방촬영 통합 인코딩에서는 단일 영상 대비 제로샷 BI-RADS AUROC가 63.91에서 75.29로 상승했고, MedGemma 2 26B A4B와 결합한 임상·멀티모달 RAG 벤치마크 10종 모두에서 개선을 보였다.[2] 가중치 사용에는 HAI-DEF 이용약관이 적용되며, 공식 모델 카드는 제시된 수치가 특정 평가 조건에 해당하므로 실제 제품 적용 시 목적에 맞는 별도 검증이 필요하다고 명시한다.[3][6]

## 미확인 사항 및 임상 적용 한계

2026년 12월 18일 기준 독립적인 실제 병원 환경에서의 검색·분류 성능 재현성, 현장 IT 환경별 처리 비용, 그리고 이 모델을 활용해 개발되는 특정 상용 완제품의 의료기기 규제 승인 여부는 확인되지 않았다.[2][3][6]

## 자주 묻는 질문

### 임베딩젬마 생의학 모델은 무엇을 출력하나요?

진단 문장을 직접 생성하지 않고, 의료 영상·임상 텍스트·단일세포 데이터를 유사도 검색·분류·RAG에 쓸 수 있는 768차원 숫자 벡터(512·256차원 압축 가능)로 출력합니다. [2]

### 어떤 종류의 생의학 데이터를 함께 검색할 수 있나요?

방사선·유방촬영·피부·안과·병리 등 의료 영상, EHR·임상 노트·진료 지침·논문 같은 임상 텍스트, 직렬화된 단일세포 유전자 발현 프로필을 하나의 벡터 공간에서 비교할 수 있습니다. [2]

### 병원 내부 서버나 기기 내에서 로컬로 실행할 수 있나요?

가능합니다. bfloat16 기준 텍스트 전용(270M) 약 550MB, 텍스트·영상(440M) 약 880MB 메모리로 동작하며 LiteRT-LM 온디바이스 번들도 제공됩니다. [2][3][4]

### 모델 가중치 사용에는 어떤 조건이 붙나요?

구글의 Health AI Developer Foundations(HAI-DEF) 이용약관이 적용되며, 실제 임상·제품 환경 적용 시 사용 목적에 맞춘 독립 검증이 필요합니다. [3][6]

## 인용 문장

- 구글은 2026년 12월 17일 HAI-DEF를 통해 의료 영상·임상 텍스트·단일세포 프로필을 공통 768차원 벡터 공간으로 매핑하는 임베딩젬마 생의학 모델을 공개했다. [1][2]
- 740M 통합 체크포인트는 텍스트 전용 270M(약 550MB) 또는 텍스트·영상 440M(bfloat16 약 880MB)으로 선택 적재할 수 있으며 8,192토큰 맥락과 512·256차원 MRL 축소를 지원한다. [2]
- 구글은 33개 주요 생의학 과제 중 32개(MedSigLIP 대비 26/27, scFoundation 대비 6/6)에서 기존 특화 기준을 앞섰으며 MedGemma 2 26B A4B 기반 RAG 10종에서도 성능을 높였다고 보고했다. [2]
- 가중치는 Model Garden·허깅페이스·캐글·깃허브·LiteRT-LM으로 배포되며 HAI-DEF 이용약관과 목적별 독립 검증 요건이 적용된다. [3][4][5][6]

## 연표

- 2024-11-15: 구글이 오픈 의료 AI 모델 가중치에 적용되는 HAI-DEF 이용약관을 최종 수정. [6]
- 2026-12-17: 구글이 임베딩젬마 생의학 모델 공식 발표와 개발자 문서·모델 카드·가중치를 공개. [1][2][3]
- 2026-12-18: Google AI Edge가 임베딩젬마 생의학 모델의 LiteRT-LM 온디바이스 가이드를 갱신. [4]

## 출처

1. EmbeddingGemma for Biomedicine 공식 발표. Google. 게시일 2026-12-17. https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/ (확인일 2026-12-18; tier 3: official site)
2. EmbeddingGemma for Biomedicine 개발자 개요. Google for Developers. 게시일 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed (확인일 2026-12-18; tier 3: official site)
3. EmbeddingGemma for Biomedicine 공식 모델 카드. Google for Developers. 게시일 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card (확인일 2026-12-18; tier 3: official site)
4. EmbeddingGemma for Biomedicine LiteRT-LM 온디바이스 문서. Google AI Edge. 게시일 2026-12-18. https://developers.google.com/edge/litert-lm/models/embeddinggemma-biomed (확인일 2026-12-18; tier 3: official site)
5. Google-Health/embeddinggemma-biomed 공식 저장소. Google Health (GitHub). https://github.com/Google-Health/embeddinggemma-biomed (확인일 2026-12-18; tier 3: official site)
6. Health AI Developer Foundations 이용약관. Google for Developers. 게시일 2024-11-15. https://developers.google.com/health-ai-developer-foundations/terms (확인일 2026-12-18; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "임베딩젬마 생의학 모델." 버전 80a2a105, 2026-12-18. https://mimirwiki.com/ko/wiki/embeddinggemma-biomed
---

Canonical page: [https://mimirwiki.com/ko/wiki/embeddinggemma-biomed](https://mimirwiki.com/ko/wiki/embeddinggemma-biomed)
