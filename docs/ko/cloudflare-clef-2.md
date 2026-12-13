---
title: "클레프 2 (Clef 2)"
subtitle: "클라우드플레어가 Workers AI에 출시한 2세대 오픈웨이트 멀티모달 판단 모델"
canonical_url: https://mimirwiki.com/ko/wiki/cloudflare-clef-2
language: ko
page_class: entity
revision_sha256: e0f14f20ac935dcb9abd36976348b7694927f29642cdf07d1648252cdc46163a
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/cloudflare-clef-2.md
  txt: https://mimirwiki.com/ko/wiki/cloudflare-clef-2.txt
  json: https://mimirwiki.com/ko/wiki/cloudflare-clef-2.json
  jsonld: https://mimirwiki.com/ko/wiki/cloudflare-clef-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-clef-2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-clef-2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-clef-2
  es: https://mimirwiki.com/es/wiki/cloudflare-clef-2
  de: https://mimirwiki.com/de/wiki/cloudflare-clef-2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-clef-2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-clef-2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-clef-2
  it: https://mimirwiki.com/it/wiki/cloudflare-clef-2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-clef-2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-clef-2
---

> Canonical page: [https://mimirwiki.com/ko/wiki/cloudflare-clef-2](https://mimirwiki.com/ko/wiki/cloudflare-clef-2)

# 클레프 2 (Clef 2)

> 클레프 2는 Qwen4 전문가 혼합(MoE) 구조를 기반으로 하며 모델 가중치가 아파치 2.0(Apache 2.0) 라이선스로 허깅페이스에 공개됐다. 1세대 클레프와 동일한 System One API와 입력 100만 토큰당 0.24달러(출력 토큰 무료) 요금을 유지하면서 컨텍스트 창 65,536토큰, 요청당 이미지 입력 한도를 4장에서 최대 32장으로 확대해 분류·라우팅·도구 호출·구조화 추론 작업에 쓰인다.

클레프 2(Clef 2, 모델 ID `@cf/cloudflare/clef-2`)는 클라우드플레어(Cloudflare)가 2026년 12월 11일 Workers AI에 출시한 2세대 오픈웨이트 멀티모달 판단 모델(decision model)로, 텍스트·JSON 및 요청당 최대 32장의 이미지를 한 번에 읽어 미리 정의된 선택지별 확률을 반환한다.

**다른 이름:** Clef 2, @cf/cloudflare/clef-2, 클라우드플레어 클레프 2

## 핵심 정보

- **개발사:** 클라우드플레어 (Cloudflare) [1]
- **출시일:** 2026년 12월 11일 [1]
- **Workers AI 모델 ID:** @cf/cloudflare/clef-2 [2]
- **구조·라이선스:** Qwen4 MoE · Apache 2.0 오픈웨이트 [1]
- **Workers AI 요금:** 입력 100만 토큰당 $0.24 (출력 무료) (기준 2026-12-13) [2]

## 기본 정보

- **개발사:** Cloudflare [1]
- **모델 ID:** @cf/cloudflare/clef-2 [2]
- **기반 구조:** Qwen4 전문가 혼합 (MoE) [1]
- **라이선스:** Apache 2.0 [3]
- **컨텍스트 창:** 65,536 토큰 [2]
- **이미지 한도:** 요청당 최대 32장 [1]

## 모델 구조와 출시 배경

클라우드플레어는 2026년 10월 1일 1세대 오픈웨이트 판단 모델인 클레프(Clef)와 클레프-플래시(Clef-flash)를 발표한 데 이어, 12월 11일 2세대 모델 클레프 2(`@cf/cloudflare/clef-2`)를 Workers AI에 정식 출시했다.[1][4] 자유 문장을 생성하는 일반 대화형 모델과 달리, 판단 모델은 상태 정보(텍스트·JSON·이미지)와 형식이 지정된 질문 스키마를 입력받아 단일 패스(single pass)로 각 선택지의 확률 분포를 산출한다.[2][5]

클레프 2는 Qwen4 전문가 혼합(`qwen4_moe`) 백본을 채택했고, 허깅페이스(`Cloudflare/clef-2`)에 아파치 2.0 라이선스로 가중치가 공개됐다. 호스팅 환경으로는 무데이터보존(zero data retention)이 적용된 Workers AI와 외부 라우팅 플랫폼 오픈라우터(OpenRouter)에서 이용할 수 있다.[1][2][3][7]

## 멀티모달 입력·API 한도와 과금 방식

클레프 2는 1세대와 같은 System One 판단 모델 API를 그대로 사용하며 65,536토큰 컨텍스트 창을 제공한다.[1][2][5] 요청당 처리할 수 있는 이미지 수는 1세대의 4장에서 최대 32장으로 늘어 상품 사진·문서 페이지·스크린샷 묶음을 한 번에 평가할 수 있으며, 이미지마다 별도 답이 필요한 경우에는 공식 공지가 요청당 12장 한도를 안내한다.[1][2] 판단 모델 API는 요청당 최대 64개 질문을 지원한다.[5]

2026년 12월 13일 기준 Workers AI 요금은 입력 100만 토큰당 0.24달러이며 출력 토큰에는 과금하지 않는다.[1][2][6] 이미지는 가로·세로를 32픽셀 배수로 맞추고 약 6만 5,000픽셀~100만 픽셀 범위로 크기를 조정한 뒤 32×32픽셀 패치당 1토큰과 시작·끝 표식 3토큰을 더해 계산하며, 이미지 1장당 최대 1,024토큰으로 상한이 정해져 있다.[2]

## 공식 벤치마크와 속도 발표

클라우드플레어는 12월 11일 출시 공지에서 클레프 2가 일반 요청에서 약 100밀리초(ms) 안에 응답하며 긴 입력에서는 1세대 클레프보다 최대 2.7배 빠르다고 밝혔다.[1] 회사 측 벤치마크 요약표에 따르면 클레프 2는 분류·추론·도구 호출 영역에서 1세대 대비 큰 폭의 점수 향상을 기록했으며, BFCL case exact 99.4, When2Call 정확도 96.7(1세대 72.5), PhishNChips 정확도 99.8(1세대 79.4), MMLU-Pro 정확도 91.0(1세대 66.0), MuSR 정확도 94.9(1세대 83.8)를 제시했다.[1]

같은 공지에서는 Jev 1.14, Perplexity Decider v1.3, Liquid d1.3-ultra, Baseten Bison 1 및 OpenAI·Microsoft·Google의 판단 모델과 비교한 결과도 함께 공개했다.[1]

## 미확인 사항과 검증 범위

출시 당시 공개된 응답 시간(평균 약 100ms, 긴 입력 최대 2.7배 가속)과 비교 점수는 모두 클라우드플레어 자체 시험 결과에 기반한다.[1] 2026년 12월 13일 기준 실제 운영 환경에서 작업 유형, 이미지 장수, 트래픽 부하에 따른 독립 제3자 정확도·지연 시간 측정치는 확인되지 않았다.[1][2]

## 자주 묻는 질문

### 클라우드플레어 클레프 2(Clef 2)는 어떤 모델인가요?

텍스트·JSON과 최대 32장의 이미지를 한 번에 입력받아 미리 정한 선택지별 확률을 반환하는 클라우드플레어의 2세대 오픈웨이트 멀티모달 판단 모델(@cf/cloudflare/clef-2)입니다. [1][2]

### 클레프 2의 기반 구조와 라이선스는 무엇인가요?

Qwen4 전문가 혼합(MoE) 구조를 기반으로 하며 허깅페이스(Cloudflare/clef-2)에 아파치 2.0(Apache 2.0) 라이선스로 모델 가중치가 공개돼 있습니다. [1][3]

### Workers AI 이용 요금은 얼마인가요?

2026년 12월 13일 기준 입력 100만 토큰당 0.24달러이며 출력 토큰 요금은 없습니다. 이미지는 장당 최대 1,024토큰의 입력 토큰으로 환산돼 과금됩니다. [2][6]

### 요청당 이미지는 몇 장까지 넣을 수 있나요?

여러 이미지를 함께 평가할 때는 요청당 최대 32장까지 지원하며(1세대 4장), 이미지별로 개별 답을 얻어야 할 때는 공식 공지가 12장 한도를 안내합니다. [1][2]

## 인용 문장

- 클라우드플레어는 2026년 12월 11일 Qwen4 전문가 혼합 구조 기반의 클레프 2(@cf/cloudflare/clef-2)를 Workers AI에 출시하고 아파치 2.0 가중치를 허깅페이스에 공개했다. [1][2][3]
- 클레프 2는 65,536토큰 컨텍스트 창과 요청당 최대 32장 이미지 입력(이미지별 개별 답변 시 12장 안내)을 지원하며, API는 요청당 최대 64개 질문을 처리한다. [1][2][5]
- Workers AI 요금은 입력 100만 토큰당 0.24달러이고 출력 토큰은 무료이며, 이미지는 장당 최대 1,024토큰으로 환산된다. [1][2][6]
- 클라우드플레어 자체 벤치마크는 일반 요청 약 100ms 응답과 When2Call, PhishNChips, MMLU-Pro, MuSR 등에서 1세대 대비 큰 폭의 정확도 향상을 보고했다. [1]

## 연표

- 2026-10-01: 클라우드플레어가 1세대 오픈웨이트 판단 모델 클레프(Clef)와 클레프-플래시(Clef-flash)를 발표했다. [4]
- 2026-12-08: 클라우드플레어가 허깅페이스에 아파치 2.0 라이선스 기반 Cloudflare/clef-2 모델 저장소를 개설했다. [3]
- 2026-12-11: 클라우드플레어가 Qwen4 MoE 구조와 최대 32장 이미지 입력을 지원하는 클레프 2를 Workers AI에 출시했다. [1][2][7]

## 출처

1. Introducing Clef 2: our most accurate decision model, now on Workers AI. Cloudflare Developers Changelog. 게시일 2026-12-11. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ (확인일 2026-12-13; tier 3: official site)
2. Workers AI Model: @cf/cloudflare/clef-2. Cloudflare Developers Documentation. https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/ (확인일 2026-12-13; tier 3: official site)
3. Cloudflare/clef-2 Model Card. Hugging Face (Cloudflare). 게시일 2026-12-11. https://huggingface.co/Cloudflare/clef-2 (확인일 2026-12-13; tier 3: official site)
4. Introducing Clef: open-weight decision models on Workers AI. Cloudflare Blog. 게시일 2026-10-01. https://blog.cloudflare.com/clef-decision-models/ (확인일 2026-12-13; tier 3: official site)
5. Decision models on Workers AI. Cloudflare Developers Documentation. 게시일 2026-12-11. https://developers.cloudflare.com/workers-ai/concepts/decision-models/ (확인일 2026-12-13; tier 3: official site)
6. Workers AI Pricing. Cloudflare Developers Documentation. 게시일 2026-12-11. https://developers.cloudflare.com/workers-ai/platform/pricing/ (확인일 2026-12-13; tier 3: official site)
7. Cloudflare: Clef 2 Model Listing. OpenRouter. 게시일 2026-12-11. https://openrouter.ai/cloudflare/clef-2 (확인일 2026-12-13; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "클레프 2 (Clef 2)." 버전 e0f14f20, 2026-12-13. https://mimirwiki.com/ko/wiki/cloudflare-clef-2
---

Canonical page: [https://mimirwiki.com/ko/wiki/cloudflare-clef-2](https://mimirwiki.com/ko/wiki/cloudflare-clef-2)
