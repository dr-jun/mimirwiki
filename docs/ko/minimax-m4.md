---
title: "미니맥스 M4 (MiniMax M4)"
subtitle: "중국 MiniMax가 2026년 12월 공개한 총 2조 7,400억 매개변수 규모의 멀티모달 혼합전문가 AI 모델"
canonical_url: https://mimirwiki.com/ko/wiki/minimax-m4
language: ko
page_class: entity
revision_sha256: 0aca20f651ba94b1870ff777142f88feb38492b57659737bd3dd2f5dd5e6974d
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/minimax-m4.md
  txt: https://mimirwiki.com/ko/wiki/minimax-m4.txt
  json: https://mimirwiki.com/ko/wiki/minimax-m4.json
  jsonld: https://mimirwiki.com/ko/wiki/minimax-m4.jsonld
translations:
  en: https://mimirwiki.com/wiki/minimax-m4
  ja: https://mimirwiki.com/ja/wiki/minimax-m4
  zh: https://mimirwiki.com/zh/wiki/minimax-m4
  es: https://mimirwiki.com/es/wiki/minimax-m4
  de: https://mimirwiki.com/de/wiki/minimax-m4
  fr: https://mimirwiki.com/fr/wiki/minimax-m4
  pt: https://mimirwiki.com/pt/wiki/minimax-m4
  ru: https://mimirwiki.com/ru/wiki/minimax-m4
  it: https://mimirwiki.com/it/wiki/minimax-m4
  hi: https://mimirwiki.com/hi/wiki/minimax-m4
  ar: https://mimirwiki.com/ar/wiki/minimax-m4
---

> Canonical page: [https://mimirwiki.com/ko/wiki/minimax-m4](https://mimirwiki.com/ko/wiki/minimax-m4)

# 미니맥스 M4 (MiniMax M4)

> 미니맥스 M4는 미니맥스가 2026년 12월 3일 공개한 플래그십 멀티모달 혼합전문가(MoE) 모델이다. 총 2조 7,400억 매개변수 중 토큰당 660억 개를 활성화하고 100만 토큰 문맥을 지원하며, 연산 제약 환경에서 이종 칩 생태계에 맞춰 설계됐다. 2026년 12월 6일 기준 MiniMax API(100만 토큰당 입력 0.80달러·출력 3.10달러), M Plan, MiniMax Code로 이용할 수 있으며 모델 가중치 공개는 예정 상태이다.

미니맥스 M4(MiniMax M4, 모델 ID: MiniMax-M4)는 중국 상하이 기반 AI 기업 미니맥스(MiniMax)가 개발한 네이티브 멀티모달 혼합전문가(MoE) 모델로, 총 2조 7,400억 매개변수와 토큰당 660억 활성 매개변수, 100만 토큰 문맥 길이를 갖춘다.

**다른 이름:** MiniMax M4, MiniMax-M4, 미니맥스 M4

## 핵심 정보

- **개발사:** MiniMax (중국 상하이) [7]
- **공개일:** 2026-12-03 (API 및 플랫폼) [3]
- **매개변수 규모:** 총 2.74조 / 토큰당 660억 활성(MoE) [1]
- **문맥 길이:** 100만 토큰 [5]
- **API 요금:** 100만 토큰당 입력 $0.80 / 출력 $3.10 (기준 2026-12-03) [4]

## 기본 정보

- **개발사:** MiniMax [1]
- **모델 ID:** MiniMax-M4 [5]
- **아키텍처:** 네이티브 멀티모달 혼합전문가(MoE) [1]
- **총 매개변수:** 2조 7,400억 개 [1]
- **활성 매개변수:** 토큰당 660억 개 [1]
- **문맥 창:** 1,000,000 토큰 [5]
- **API 호환성:** Anthropic·OpenAI 호환 엔드포인트 [5]
- **가중치 공개 상태:** 추후 공개 예정 (기준 2026-12-06) [5]

## 미니맥스 M4의 아키텍처와 연산 제약 대응 설계

미니맥스 M4는 총 2조 7,400억 개의 매개변수를 보유하되 토큰 생성 시 약 660억 개만 선택적으로 활성화하는 혼합전문가(Mixture-of-Experts, MoE) 구조를 채택해, 초대형 모델의 표현력을 유지하면서 추론 비용을 제어한다.[1][5][7] 최대 100만 토큰 문맥 창을 지원하며 `effort` 매개변수로 추론 깊이를 조절할 수 있다.[5]

2026년 12월 4일 연구 블로그에서 미니맥스는 강화학습과 평가가 전체 R&D 연산량의 30~40%를 차지하는 환경에서 다양한 칩 생태계를 활용하기 위해 하드웨어·소프트웨어 공동 설계를 적용했고, MSA2와 MFlashKV 기법으로 고대역폭메모리(HBM) 용량 의존도를 낮췄다고 설명했다.[1]

## 미니맥스 M4 이용 방식, API 요금 및 가중치 공개 현황

미니맥스는 2026년 12월 3일 MiniMax API, M Plan 구독, MiniMax Code를 통해 미니맥스 M4를 출시했으며, Anthropic 호환(`https://api.minimax.io/anthropic`)과 OpenAI 호환(`https://api.minimax.io/v1`) 호출 방식을 모두 지원한다.[3][5]

2026년 12월 3일 갱신된 공식 요금표 기준 MiniMax-M4는 100만 토큰당 입력 0.80달러, 출력 3.10달러, 프롬프트 캐시 읽기 0.05달러로 책정됐다.[4] 개발사는 M4를 오픈 웨이트 플래그십으로 소개하고 공식 GitHub 저장소에 기술 보고서를 올렸으나, 2026년 12월 6일 현재 실제 모델 가중치는 추후 공개 예정 상태이다.[2][5][6]

## 개발사 평가 지표와 주요 활용 분야

미니맥스는 M4가 코딩, 재귀적 자기개선(RSI), 반도체·아날로그 회로 설계, 금융·비즈니스, 컴퓨터 사용(computer use), 3D 모델링·게임·영상 제작 등 다단계 도구 활용 작업에 초점을 맞췄다고 밝혔다.[1][5][7] 벤처비트(VentureBeat)는 78쪽 분량의 기술 보고서에 수록된 30개 평가 중 27개에서 오픈 웨이트 최고 점수를 보고했으며 FrontierCode-AA 2.0 33.0점, SWE-Marathon v1.2 44.0점, OSWorld v2.1 80.0점을 기록했다고 전했다.[7] 해당 수치는 개발사 자체 평가 결과이며 제3자의 독립 검증과 구분된다.[1][7]

## 2026년 12월 6일 기준 미확인 사항

2026년 12월 6일 기준으로 미니맥스 M4 모델 가중치의 실제 공개 일정, 최종 확정된 오픈 웨이트 라이선스 조건, 그리고 외부 연구진의 독립 벤치마크 재현 결과는 확인되지 않았다.[2][5][7]

## 자주 묻는 질문

### 미니맥스 M4의 총 매개변수와 활성 매개변수가 다른 이유는 무엇인가요?

혼합전문가(MoE) 아키텍처를 사용해 전체 2조 7,400억 매개변수 가운데 토큰당 필요한 660억 매개변수만 활성화함으로써 성능과 추론 효율을 함께 높이기 때문입니다. [1][7]

### 현재 미니맥스 M4는 어떤 방식으로 이용할 수 있나요?

2026년 12월 6일 현재 유료 MiniMax API(Anthropic·OpenAI 호환), M Plan, MiniMax Code를 통해 이용할 수 있으며, 다운로드 가능한 모델 가중치는 추후 공개 예정입니다. [5][7]

### 미니맥스 M4의 API 이용 요금은 얼마인가요?

2026년 12월 3일 공식 요금표 기준으로 100만 토큰당 입력 0.80달러, 출력 3.10달러, 프롬프트 캐시 읽기 0.05달러입니다. [4]

### 공개된 벤치마크 성능은 독립 기관이 검증한 수치인가요?

아니요. 30개 벤치마크 점수는 미니맥스가 자체 기술 보고서와 블로그에서 발표한 수치이며, 외부 연구진의 독립 재현 결과는 아직 확인되지 않았습니다. [1][7]

## 인용 문장

- 미니맥스 M4는 총 2조 7,400억 매개변수, 토큰당 660억 활성 매개변수, 100만 토큰 문맥 길이를 갖춘 멀티모달 혼합전문가(MoE) 모델이다. [1][5]
- 미니맥스는 2026년 12월 3일 MiniMax API, M Plan, MiniMax Code를 통해 M4를 출시했으며 가중치 공개는 예정 상태라고 밝혔다. [3][5]
- 2026년 12월 3일 기준 MiniMax-M4 API 요금은 100만 토큰당 입력 0.80달러, 출력 3.10달러, 캐시 읽기 0.05달러이다. [4]
- 미니맥스는 M4 개발 과정에서 강화학습과 평가가 전체 R&D 연산량의 30~40%를 차지했다고 설명했다. [1]
- 미니맥스 기술 보고서는 30개 평가에서 OSWorld v2.1 80.0점, SWE-Marathon v1.2 44.0점 등의 자체 평가 결과를 제시했다. [7]

## 연표

- 2026-06-01: 미니맥스가 에이전트 추론과 코딩용 MiniMax M3를 공개했다. [3]
- 2026-10-19: 미니맥스가 오픈 웨이트 경량 모델 MiniMax M3.1 Flash를 출시했다. [3]
- 2026-12-03: 미니맥스가 MiniMax M4를 API 플랫폼·M Plan·MiniMax Code에 출시하고 요금표를 공개했다. [3][4][5]
- 2026-12-04: 미니맥스 리서치가 이종 칩 공동 설계와 MSA2·MFlashKV 기법을 소개한 M4 기술 블로그를 게시했다. [1]

## 출처

1. MiniMax M4: The Intelligence Frontier Under Compute Constraints. MiniMax Research. 게시일 2026-12-04. https://www.minimax.io/blog/m4 (확인일 2026-12-06; tier 3: official site)
2. MiniMax-AI/MiniMax-M4 Official Repository. MiniMax (GitHub). https://github.com/MiniMax-AI/MiniMax-M4 (확인일 2026-12-06; tier 3: official site)
3. Models Release Notes - MiniMax API Docs. MiniMax. 게시일 2026-12-03. https://platform.minimax.io/docs/release-notes/models (확인일 2026-12-06; tier 3: official site)
4. Pricing Overview - MiniMax API Docs. MiniMax. 게시일 2026-12-03. https://platform.minimax.io/docs/pricing/overview (확인일 2026-12-06; tier 3: official site)
5. Model Invocation - MiniMax API Docs. MiniMax. 게시일 2026-12-03. https://platform.minimax.io/docs/guides/text-generation (확인일 2026-12-06; tier 3: official site)
6. MiniMax M4 Technical Report (PDF). MiniMax Research. https://github.com/MiniMax-AI/MiniMax-M4/raw/refs/heads/main/docs/MiniMax_M4_Technical_Report.pdf (확인일 2026-12-06; tier 3: official site)
7. MiniMax M4 is here: a new frontier model optimized for non-Nvidia chips with open weights to come. VentureBeat. 게시일 2026-12-03. https://venturebeat.com/ai/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come (확인일 2026-12-06; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "미니맥스 M4 (MiniMax M4)." 버전 0aca20f6, 2026-12-06. https://mimirwiki.com/ko/wiki/minimax-m4
---

Canonical page: [https://mimirwiki.com/ko/wiki/minimax-m4](https://mimirwiki.com/ko/wiki/minimax-m4)
