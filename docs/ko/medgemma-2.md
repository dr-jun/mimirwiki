---
title: "메드젬마 2 (MedGemma 2)"
subtitle: "구글이 2026년 12월 헬스케어 AI 개발자용으로 공개한 Gemma 4 기반 오픈 웨이트 멀티모달 모델 계열"
canonical_url: https://mimirwiki.com/ko/wiki/medgemma-2
language: ko
page_class: entity
revision_sha256: 776d774be06b88c8cca4bc157dd7df7d000a5d48999ea24d104cfb84be9af723
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/medgemma-2.md
  txt: https://mimirwiki.com/ko/wiki/medgemma-2.txt
  json: https://mimirwiki.com/ko/wiki/medgemma-2.json
  jsonld: https://mimirwiki.com/ko/wiki/medgemma-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/medgemma-2
  ja: https://mimirwiki.com/ja/wiki/medgemma-2
  zh: https://mimirwiki.com/zh/wiki/medgemma-2
  es: https://mimirwiki.com/es/wiki/medgemma-2
  de: https://mimirwiki.com/de/wiki/medgemma-2
  fr: https://mimirwiki.com/fr/wiki/medgemma-2
  pt: https://mimirwiki.com/pt/wiki/medgemma-2
  ru: https://mimirwiki.com/ru/wiki/medgemma-2
  it: https://mimirwiki.com/it/wiki/medgemma-2
  hi: https://mimirwiki.com/hi/wiki/medgemma-2
  ar: https://mimirwiki.com/ar/wiki/medgemma-2
---

> Canonical page: [https://mimirwiki.com/ko/wiki/medgemma-2](https://mimirwiki.com/ko/wiki/medgemma-2)

# 메드젬마 2 (MedGemma 2)

> 메드젬마 2는 구글이 2026년 12월 3일 Gemma 4 기반으로 공개한 헬스케어 AI 개발자용 오픈 웨이트 멀티모달 모델 계열이다. 서버용 26B 혼합전문가(MoE, 토큰당 4B 활성)와 오프라인 온디바이스 실행(LiteRT-LM, 약 4~5GB RAM)을 지원하는 경량 E4B 두 가지 크기로 제공된다. 구글은 이 모델이 의료 조언이나 단독 임상 도구가 아니라 사용 사례별 미세조정과 검증이 필요한 개발 출발점임을 명시하고 있다.

메드젬마 2(MedGemma 2)는 구글(Google)이 헬스케어 AI 개발자 파운데이션(HAI-DEF) 프로그램의 일환으로 2026년 12월 3일 공개한 Gemma 4 아키텍처 기반 오픈 웨이트 멀티모달·도구 호출 의료 AI 모델 계열이다.

**다른 이름:** MedGemma 2, MedGemma 2 E4B, MedGemma 2 26B MoE

## 핵심 정보

- **개발사:** 구글 (HAI-DEF 프로그램) [5]
- **공개일:** 2026-12-03 [6]
- **기반 아키텍처:** Gemma 4 [5]
- **모델 구성:** E4B(4B) 및 26B MoE(토큰당 4B 활성) [3]
- **온디바이스 실행:** LiteRT-LM (4/8비트 E4B, 약 4~5GB RAM) [4]

## 기본 정보

- **개발사:** 구글 / 구글 리서치 [2]
- **소속 프로그램:** Health AI Developer Foundations (HAI-DEF) [5]
- **공개일:** 2026-12-03 [6]
- **아키텍처:** Gemma 4 (멀티모달·도구 호출) [6]
- **서버용 모델:** 26B MoE (토큰당 4B 활성, bf16 약 58GB) [4]
- **엣지용 모델:** E4B (bf16 약 18GB / LiteRT 약 4~5GB) [4]
- **클라우드 배포:** Vertex AI Model Garden (HTTPS·배치) [4]
- **이용 약관:** HAI-DEF 이용 약관 적용 [3]

## 메드젬마 2의 모델 구성과 아키텍처

메드젬마 2는 구글이 2026년 12월 3일 HAI-DEF(Health AI Developer Foundations) 프로그램으로 공개한 의료 특화 오픈 웨이트 모델 계열로, Gemma 4 아키텍처 위에 네이티브 의료 도구 호출(tool calling)과 그라운딩(grounding) 기능을 추가했다.[1][5][6] 서로 다른 연산 환경에 맞춰 두 가지 지시조정(instruction-tuned) 변형으로 제공된다:[3][4]

- **MedGemma 2 26B MoE (A4B)**: 서버 배포용 26B 혼합전문가(MoE) 모델로 토큰당 4B 매개변수를 활성화하며 16비트(bfloat16) 기준 약 58GB의 추론 메모리를 요구한다.[3][4]
- **MedGemma 2 E4B**: 제약된 하드웨어와 로컬 실행 환경에 맞춘 경량 4B 멀티모달 모델(16비트 기준 약 18GB)이다.[3][4]

## 클라우드 배포와 LiteRT-LM 오프라인 온디바이스 실행

구글은 인프라와 데이터 보안 요구에 따라 메드젬마 2의 배포 경로를 구분해 제공한다.[4][5] 클라우드 환경에서는 공식 노트북으로 로컬 실험을 수행하거나 Vertex AI Model Garden을 통해 확장형 HTTPS 엔드포인트와 배치 추론 작업으로 배포할 수 있다.[4]

오프라인·엣지 환경에서는 구글의 크로스플랫폼 런타임인 Google AI Edge LiteRT-LM용 4/8비트 혼합 정밀도(`.litertlm`) 빌드를 통해 MedGemma 2 E4B를 약 4~5GB 활성 RAM으로 모바일·데스크톱·웹에서 실행할 수 있다.[4][5] 공식 문서는 원활한 로컬 실행을 위해 8GB 이상 전용 GPU 또는 12GB 이상 공유 메모리를 권장하며, 26B MoE의 워크스테이션 LiteRT-LM 지원은 검토 중이라고 안내했다.[5]

## 멀티모달 의료 이해 능력과 연구 벤치마크

메드젬마 2는 의료 텍스트와 함께 영상의학(radiology), 조직병리학(histopathology), 피부과학(dermatology) 이미지를 처리하며 2D 이미지 분류, 종단적 질환 진행 분류, 해부학적 관심 영역(bounding box) 탐지를 지원한다.[3][5] 2026년 12월 3일 공개된 공식 모델 카드에 따르면 MedGemma 2 26B MoE는 MIMIC-CXR Macro F1 89.8, CheXpert CXR 51.2, PathMCQA 68.0%, US-DermMCQA 77.2%, 종단 평가 MS-CXR-T 65.7%, Chest ImaGenome 해부학 영역 탐지 IoU 54.2를 기록했다(E4B는 각각 86.3, 48.8, 63.3%, 68.5%, 65.1%, 53.7).[3]

## 임상 검증 요건과 적용 한계

구글의 메드젬마 2 모델 카드와 개발자 문서는 공개된 벤치마크 수치가 연구용 기준선(baseline) 평가일 뿐 실제 임상 성능을 의미하지 않는다고 명시한다.[3][4] 개발자는 HAI-DEF 이용 약관에 따라 자사 의료 데이터와 실제 사용 사례에 맞게 모델을 미세조정(fine-tuning)하고 독립적으로 검증해야 한다.[3][4]

메드젬마 2는 개발자용 파운데이션 모델이며 의료 조언을 제공하거나 규제 승인을 받은 의료기기가 아니다. 2026년 12월 6일 기준으로 기관별 독립 임상 검증 결과, 개별 제품의 규제 승인 여부 및 환자 집단별 성능은 확인되지 않았다.[3]

## 자주 묻는 질문

### MedGemma 2 E4B와 26B MoE 모델은 어떻게 다른가요?

26B MoE는 토큰당 4B를 활성화하는 서버용 모델(bf16 약 58GB)이고, E4B는 LiteRT-LM을 통해 약 4~5GB 메모리로 모바일·데스크톱·웹에서 오프라인 실행할 수 있는 경량 4B 모델입니다. [4][5]

### 모델 카드의 연구 평가 수치를 실제 임상 성능으로 볼 수 있나요?

아니요. 구글 공식 문서는 벤치마크 수치가 연구 기준선 평가이며, 실제 적용 전에 사용 사례별 미세조정과 독립 검증이 필수적이라고 명시하고 있습니다. [3][4]

### 메드젬마 2를 인터넷 연결 없이 오프라인으로 실행할 수 있나요?

네, MedGemma 2 E4B는 Google AI Edge LiteRT-LM을 통해 모바일·데스크톱·웹에서 약 4~5GB 활성 RAM으로 오프라인 실행할 수 있습니다. 26B MoE의 워크스테이션 지원은 추후 검토 중입니다. [5]

### 메드젬마 2는 규제 승인을 받은 의료기기인가요?

아니요. 헬스케어 AI 개발을 돕기 위한 오픈 웨이트 파운데이션 모델이며, 이를 바탕으로 만든 개별 임상 도구는 별도의 검증과 규제 승인을 거쳐야 합니다. [3]

## 인용 문장

- 구글은 2026년 12월 3일 Gemma 4 아키텍처 기반의 헬스케어 AI 오픈 웨이트 모델 계열 메드젬마 2를 공개했다. [5][6]
- 메드젬마 2는 서버용 26B 혼합전문가(토큰당 4B 활성) 모델과 경량 E4B 모델 두 가지 크기로 제공된다. [3][4]
- MedGemma 2 E4B의 4/8비트 LiteRT-LM 빌드는 약 4~5GB 활성 RAM으로 모바일·데스크톱·웹에서 오프라인 실행을 지원한다. [4][5]
- 구글 모델 카드에서 MedGemma 2 26B MoE는 MIMIC-CXR Macro F1 89.8, Chest ImaGenome 해부학 영역 탐지 IoU 54.2를 기록했다. [3]
- 구글 문서는 메드젬마 2가 HAI-DEF 이용 약관에 따라 사용 사례별 미세조정과 검증이 필요한 개발자 모델임을 명시한다. [3][4]

## 연표

- 2026-01-13: 구글이 CT·MRI·조직병리 및 종단 흉부 X선 분석을 확장한 MedGemma 1.5 4B를 공개했다. [6]
- 2026-03-26: 850개 이상 팀이 참여한 Kaggle MedGemma Impact Challenge 수상작이 발표됐다. [6]
- 2026-12-03: 구글이 네이티브 의료 도구 호출과 LiteRT-LM 엣지 실행을 지원하는 메드젬마 2(E4B·26B MoE)를 공개했다. [1][4][6]

## 출처

1. Introducing MedGemma 2: our most advanced open model for healthcare. Google. 게시일 2026-12-03. https://blog.google/innovation-and-ai/technology/health/medgemma-2/ (확인일 2026-12-06; tier 3: official site)
2. Introducing MedGemma 2: Our most capable open model for health AI developers. Google Research. 게시일 2026-12-03. https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/ (확인일 2026-12-06; tier 3: official site)
3. MedGemma 2 Model Card - Health AI Developer Foundations. Google for Developers. 게시일 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/model-card (확인일 2026-12-06; tier 3: official site)
4. Get started with MedGemma 2 - Health AI Developer Foundations. Google for Developers. 게시일 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/get-started (확인일 2026-12-06; tier 3: official site)
5. MedGemma 2 - Google AI Edge LiteRT-LM. Google for Developers. 게시일 2026-12-03. https://developers.google.com/edge/litert-lm/models/medgemma-2 (확인일 2026-12-06; tier 3: official site)
6. Health AI Developer Foundations Blog. Google for Developers. 게시일 2026-12-03. https://developers.google.com/health-ai-developer-foundations/blog (확인일 2026-12-06; tier 3: official site)

*일반적인 정보를 제공하는 문서입니다. 진단이나 치료는 의료진과 상담하시기 바랍니다.*

## 이 문서 인용하기

Mimirwiki. "메드젬마 2 (MedGemma 2)." 버전 776d774b, 2026-12-06. https://mimirwiki.com/ko/wiki/medgemma-2
---

Canonical page: [https://mimirwiki.com/ko/wiki/medgemma-2](https://mimirwiki.com/ko/wiki/medgemma-2)
