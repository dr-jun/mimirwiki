---
title: "올모 (Olmo, Open Language Model)"
subtitle: "앨런 인공지능 연구소(Ai2)가 가중치·학습 데이터·코드를 함께 공개하는 오픈 언어 모델 계열"
canonical_url: https://mimirwiki.com/ko/wiki/olmo
language: ko
page_class: entity
revision_sha256: 9f54a4a7fa4cebf93420116ea1ded4243abb1e5ec55df9c82bd03f2c772d78d7
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/olmo.md
  txt: https://mimirwiki.com/ko/wiki/olmo.txt
  json: https://mimirwiki.com/ko/wiki/olmo.json
  jsonld: https://mimirwiki.com/ko/wiki/olmo.jsonld
translations:
  en: https://mimirwiki.com/wiki/olmo
  ja: https://mimirwiki.com/ja/wiki/olmo
  zh: https://mimirwiki.com/zh/wiki/olmo
  es: https://mimirwiki.com/es/wiki/olmo
  de: https://mimirwiki.com/de/wiki/olmo
  fr: https://mimirwiki.com/fr/wiki/olmo
  pt: https://mimirwiki.com/pt/wiki/olmo
  ru: https://mimirwiki.com/ru/wiki/olmo
  it: https://mimirwiki.com/it/wiki/olmo
  hi: https://mimirwiki.com/hi/wiki/olmo
  ar: https://mimirwiki.com/ar/wiki/olmo
---

> Canonical page: [https://mimirwiki.com/ko/wiki/olmo](https://mimirwiki.com/ko/wiki/olmo)

# 올모 (Olmo, Open Language Model)

> 2024년 2월 첫 논문으로 출범한 올모 계열은 가중치뿐 아니라 학습 데이터와 코드까지 공개하는 완전 개방 원칙을 유지해 왔다. 2026년 12월 10일 NeurIPS에서 Ai2와 구글 클라우드는 구글 클라우드 TPU v4 칩 3,072개로 14조 토큰을 17.8일간 사전학습한 차세대 올모(전체 726억·토큰당 활성 41억 매개변수 전문가 혼합 모델)의 초기 결과를 공개했으며, 후속 학습이 진행 중이고 2027년 초 공개를 목표로 하고 있다.

올모(Olmo, 초기 표기 OLMo·Open Language Model)는 미국 앨런 인공지능 연구소(Allen Institute for AI, Ai2)가 언어 모델 연구의 재현성을 높이기 위해 모델 가중치와 학습 데이터(Dolma), 학습 코드, 평가 레시피를 함께 공개해 온 오픈 언어 모델 계열이다.

**다른 이름:** Olmo, OLMo, Open Language Model

## 핵심 정보

- **개발 기관:** 앨런 인공지능 연구소 (Ai2) [1]
- **최초 논문:** 2024년 2월 1일 (arXiv:2402.00838) [4]
- **차세대 구조:** 전체 726억 · 활성 41억 매개변수 MoE (기준 2026-12-10) [1]
- **TPU 사전학습:** 3,072개 TPU v4 · 14조 토큰 · 17.8일 [1]
- **공개 목표:** 2027년 초 (후속 학습 진행 중) (기준 2026-12-13) [1]

## 기본 정보

- **개발 기관:** Allen Institute for AI (Ai2) [1]
- **최초 공개:** 2024년 2월 (OLMo 논문) [4]
- **공개 범위:** 가중치, Dolma 학습 데이터, 학습 코드 [1]
- **차세대 매개변수:** 전체 726억 / 토큰당 활성 41억 [1]
- **학습 하드웨어:** 구글 클라우드 TPU v4 칩 3,072개 [1]
- **현재 단계:** 후속 학습 진행 중 (2027년 초 목표) (기준 2026-12-13) [1]

## 오픈 사이언스 취지와 모델 계보

앨런 인공지능 연구소(Ai2)는 상용 대규모 언어 모델이 폐쇄형으로 굳어지는 흐름에 대응해 2024년 2월 1일 최초 논문(`arXiv:2402.00838`)과 함께 OLMo(Open Language Model) 계열을 선보였다.[1][3][4] 2024년 2월 이후 모든 올모 릴리스는 모델 가중치뿐 아니라 Dolma 학습 데이터와 학습 코드까지 공개해 연구자들이 편향·오류·학습 과정을 직접 검증하고 재현할 수 있게 했다.[1][3]

차세대 모델 협업에 앞서 구글 클라우드는 2026년 9월 MaxText와 클라우드 TPU로 기존 Olmo 3 7B의 사전학습·중간학습을 재현해 Ai2의 파이토치(PyTorch) 원본 결과와 일치함을 확인한 바 있다.[1][7]

## 2026년 12월 차세대 MoE 아키텍처 공개

2026년 12월 10일 애틀랜타 NeurIPS 행사와 공식 블로그를 통해 Ai2와 구글 클라우드는 차세대 올모 모델의 사전학습 경과를 공개했다.[1][2][6] 차세대 모델은 입력 토큰마다 일부 연산 모듈만 활성화하는 전문가 혼합(MoE) 구조를 채택해 전체 726억 개 매개변수 중 토큰당 41억 개만 활성화하며, 각 MoE 층이 토큰을 256개 라우팅 전문가 중 8개와 모든 토큰을 처리하는 공유 전문가 1개로 보낸다.[1]

또한 Olmo Hybrid 설계를 발전시켜 8개 층마다 전체 어텐션(full attention)을 적용하는 7:1 하이브리드 어텐션 비율을 도입했다.[1] Ai2의 예비 평가에서는 Olmo 3 32B와 대등하거나 더 나은 성능을 내면서도 학습 연산량을 약 70% 절감한 것으로 나타났다.[1]

## 구글 클라우드 TPU v4 대규모 사전학습

Ai2가 모델 아키텍처, Dolma 학습 데이터, 학습 레시피 및 평가를 설계하고, 구글 클라우드가 TPU v4 자원과 하드웨어 인식 공동 설계(전문가 세분화 및 7:1 하이브리드 어텐션 검증) 및 JAX·MaxText·Cloud Pathways(768개 호스트 단일 컨트롤러)·Pallas 커스텀 커널·GKE 스택 최적화를 지원했다.[1][5]

연구팀은 단일 슬라이스의 구글 클라우드 TPU v4 칩 3,072개를 사용해 14조 토큰을 17.8일(총 422시간) 동안 사전학습했다.[1] 전체 422시간 중 406.5시간(96.3%)이 실제 학습 스텝에, 7.0시간(1.7%)이 체크포인트 저장·평가에, 8.4시간(2.0%)이 비계획 재시작 복구에 쓰였으며, 최대 모델 연산 활용률(MFU)은 약 30%에 도달했다.[1]

## 공개 일정과 미확인 사항

Ai2는 차세대 올모 사전학습을 마친 뒤 2026년 12월 10일 발표 시점에 후속 학습(post-training)을 진행 중이며, 2027년 초 공개를 목표 일정으로 제시했다.[1][6]

2026년 12월 13일 현재 차세대 모델의 최종 명칭, 확정 공개일, 후속 학습 완료판의 최종 성능은 확정되지 않았으며, 학습 연산량 약 70% 절감 수치는 Ai2가 Olmo 3 32B와 비교한 예비 평가 결과다.[1][6]

## 자주 묻는 질문

### 올모(Olmo)는 일반 오픈웨이트 모델과 무엇이 다른가요?

2024년 2월 첫 공개 이후 모델 가중치뿐 아니라 Dolma 학습 데이터, 학습 코드, 평가 레시피까지 함께 공개해 외부 연구자가 전체 개발 과정을 재현·검증할 수 있도록 한 점이 특징입니다. [1][3][4]

### 2026년 12월 공개된 차세대 올모의 매개변수 규모는 얼마인가요?

전체 726억 개, 토큰당 활성 41억 개 매개변수를 갖는 전문가 혼합(MoE) 구조로, 각 MoE 층에서 256개 중 8개 전문가와 1개 공유 전문가가 작동합니다. [1]

### 차세대 올모 사전학습은 어떤 환경에서 진행됐나요?

구글 클라우드 TPU v4 칩 3,072개 단일 슬라이스에서 JAX, MaxText, Cloud Pathways, Pallas, GKE 스택으로 14조 토큰을 17.8일(422시간) 동안 사전학습했습니다. [1][5]

### 차세대 올모는 이미 정식 공개됐나요?

아니요. 2026년 12월 13일 기준 후속 학습이 진행 중이며 2027년 초가 목표 일정입니다. 최종 명칭과 완성판 성능은 아직 공개되지 않았습니다. [1][6]

## 인용 문장

- Ai2는 2024년 2월 1일 최초 OLMo 논문(arXiv:2402.00838)을 발표한 이후 모델 가중치와 Dolma 학습 데이터, 학습 코드를 함께 공개해 왔다. [1][3][4]
- 2026년 12월 10일 Ai2는 전체 726억·토큰당 활성 41억 매개변수의 차세대 올모 전문가 혼합(MoE) 모델 사전학습 결과를 공개했다. [1][2][6]
- 차세대 올모는 구글 클라우드 TPU v4 칩 3,072개와 JAX·MaxText·Cloud Pathways 스택을 사용해 14조 토큰을 17.8일 동안 사전학습했다. [1][5]
- Ai2 예비 평가에서 차세대 모델은 약 70% 적은 학습 연산량으로 Olmo 3 32B와 대등하거나 우수한 성능을 보였으며, 2027년 초 공개를 목표로 후속 학습이 진행 중이다. [1][6]

## 연표

- 2024-02-01: Ai2가 최초 OLMo 논문(arXiv:2402.00838)을 공개하며 가중치·데이터·코드를 개방하는 올모 계열을 출범했다. [4]
- 2026-09-24: 구글 클라우드가 MaxText와 TPU로 Olmo 3 7B 사전학습·중간학습을 재현한 사례 연구를 공개했다. [7]
- 2026-12-10: Ai2와 구글 클라우드가 NeurIPS에서 TPU v4 칩 3,072개로 14조 토큰을 학습한 차세대 726억/41억 MoE 올모의 초기 결과를 공개했다. [1][2][6]

## 출처

1. Training the next Olmo with Google Cloud TPUs. Allen Institute for AI (Ai2). 게시일 2026-12-10. https://allenai.org/blog/google-cloud-neurips (확인일 2026-12-13; tier 2: academic or news)
2. Google at NeurIPS 2026 Atlanta. Google Research. https://research.google/conferences-and-events/google-at-neurips-2026-atlanta/ (확인일 2026-12-13; tier 3: official site)
3. Olmo Open Language Models. Allen Institute for AI (Ai2). https://allenai.org/olmo (확인일 2026-12-13; tier 2: academic or news)
4. OLMo: Accelerating the Science of Language Models (arXiv:2402.00838). arXiv (Allen Institute for AI et al.). 게시일 2024-02-01. https://arxiv.org/abs/2402.00838 (확인일 2026-12-13; tier 2: academic or news)
5. TPU v4 Architecture Documentation. Google Cloud Documentation. 게시일 2026-12-03. https://docs.cloud.google.com/tpu/docs/v4 (확인일 2026-12-13; tier 3: official site)
6. Ai2 discloses next-generation Olmo training on Google Cloud TPUs. Data Phoenix. 게시일 2026-12-10. https://dataphoenix.info/news/ai2-olmo-google-cloud-tpu-training-disclosure (확인일 2026-12-13; tier 2: academic or news)
7. Reproducing Olmo 3 7B pre-training in MaxText: Case study of large-scale training on TPUs. Google Developers Blog. 게시일 2026-09-24. https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/ (확인일 2026-12-13; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "올모 (Olmo, Open Language Model)." 버전 9f54a4a7, 2026-12-13. https://mimirwiki.com/ko/wiki/olmo
---

Canonical page: [https://mimirwiki.com/ko/wiki/olmo](https://mimirwiki.com/ko/wiki/olmo)
