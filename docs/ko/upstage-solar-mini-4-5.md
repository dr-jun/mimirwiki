---
title: "업스테이지 Solar Mini 4.5"
subtitle: "업스테이지의 총 34B·활성 3B MoE 언어 모델 (2026년 12월 3일 정식 출시)"
canonical_url: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5
language: ko
page_class: entity
revision_sha256: 25175aafd32365e1af71c19ee5048a15030a28fe81b4cd35f6abfdb45f13fe40
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5.md
  txt: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5.txt
  json: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5.json
  jsonld: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/upstage-solar-mini-4-5
  ja: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5
  zh: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5
  es: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5
  de: https://mimirwiki.com/de/wiki/upstage-solar-mini-4-5
  fr: https://mimirwiki.com/fr/wiki/upstage-solar-mini-4-5
  pt: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5
  ru: https://mimirwiki.com/ru/wiki/upstage-solar-mini-4-5
  it: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5
  hi: https://mimirwiki.com/hi/wiki/upstage-solar-mini-4-5
  ar: https://mimirwiki.com/ar/wiki/upstage-solar-mini-4-5
---

> Canonical page: [https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5)

# 업스테이지 Solar Mini 4.5

> 2026년 11월 23일 프리뷰(당시 35B/3B 표기) 공개 이후 12월 3일 정식 버전(solar-mini-4-5-261203)으로 전환되었다. 공식 GA 문서 사양은 총 34B·활성 3B 파라미터, 512K 컨텍스트(OpenRouter 524K), 최대 출력 128K, 2026년 8월 지식 기준일, 영어·한국어·일본어 지원이다. solar-mini-4-5-preview와 solar-mini-4 별칭은 solar-mini-4-5-261203으로 자동 라우팅되며, 고정 ID인 solar-mini-4-260922는 2026년 12월 30일(KST) 완전 종료 전까지 직접 호출할 수 있다. 12월 15일(UTC)까지 90% 할인(100만 토큰당 입력 $0.01, 출력 $0.04)이 적용된다.

업스테이지 Solar Mini 4.5(solar-mini-4-5-261203)는 업스테이지가 2026년 12월 3일 정식 출시한 총 34B·활성 3B 규모의 전문가 혼합(MoE) 언어 모델이다.

**다른 이름:** Upstage Solar Mini 4.5, solar-mini-4-5, solar-mini-4-5-261203, solar-mini-4-5-preview

## 핵심 정보

- **개발사:** 업스테이지 (Upstage) [1]
- **정식 출시일:** 2026년 12월 3일 (프리뷰 11/23) [3]
- **파라미터 (GA):** 총 34B / 활성 3B MoE [2]
- **컨텍스트 / 출력:** 512K (OpenRouter 524K) / 128K [2]
- **할인 요금:** 입력 $0.01 / 출력 $0.04 (12/15 UTC) [1]
- **정가 요금:** 입력 $0.10 / 출력 $0.40 / 캐시 $0.01 [2]

## 기본 정보

- **개발사:** 업스테이지 [1]
- **프리뷰 공개:** 2026년 11월 23일 [3]
- **정식 출시:** 2026년 12월 3일 (solar-mini-4-5-261203) [3]
- **파라미터:** 총 34B / 활성 3B (프리뷰 당시 35B) [2]
- **컨텍스트 창:** 512K 토큰 (OpenRouter 524K) [5]
- **지원 언어:** 영어, 한국어, 일본어 [2]
- **지식 기준일:** 2026년 8월 [2]

## 프리뷰에서 정식 출시(GA)로의 전환

업스테이지는 2026년 11월 23일 `solar-mini-4-5-preview`를 처음 공개하며 당시 35B 총 파라미터·3B 활성 파라미터 MoE 모델로 소개했다.[1][3] 이어 2026년 12월 3일 버전 식별자 `solar-mini-4-5-261203`과 기본 별칭 `solar-mini-4-5`로 정식 출시(GA)를 단행했다.[2][3]

공식 GA 문서에 명시된 최종 사양은 총 340억·활성 30억 파라미터, 512K 컨텍스트 창(OpenRouter에서는 524K 표기), 128K 최대 출력, 2026년 8월 지식 기준일, 영어·한국어·일본어 지원이며, FP8 정밀도 기준 단일 NVIDIA A100 80GB GPU에서 구동 가능하다.[1][2][5]

## API 라우팅, 추론 제어 및 지원 종료 일정

정식 출시와 함께 `solar-mini-4-5-preview`는 지원 중단(deprecated) 상태로 전환되었고, `solar-mini-4-5-preview`와 기존 `solar-mini-4` 별칭 호출은 모두 `solar-mini-4-5-261203`으로 자동 라우팅된다.[3] 이전 스냅샷이 필요한 사용자는 고정 식별자 `solar-mini-4-260922`를 직접 지정해 호출할 수 있으며, 해당 스냅샷은 2026년 12월 30일(KST) 완전히 종료될 예정이다.[3] 채팅 및 추론 API에서는 추론 비활성화를 위해 `reasoning_effort` 값으로 `none`과 함께 `minimal`이 다시 허용되었으며, 도구 호출(tool calling) 기능도 공식 지원한다.[4][6][7]

## 요금 체계 및 출시 프로모션

Solar Mini 4.5의 정가는 100만 토큰당 입력 0.10달러, 출력 0.40달러, 캐시 입력 0.01달러이다.[2] 정식 출시 기념으로 업스테이지 콘솔과 OpenRouter에서 2026년 12월 15일(UTC)까지 90% 할인 프로모션이 진행되며, 기간 중 요금은 100만 토큰당 입력 0.01달러, 출력 0.04달러, 캐시 입력 0.001달러이다.[1][2][5]

## 공개 벤치마크 및 추가 공개 예정 사항

2026년 12월 3일 공식 블로그에서 업스테이지는 Terminal-Bench 2.1 점수 82.4점을 공개했으며, 프리뷰 버전이 Artificial Analysis Intelligence Index v5.0.1의 100B 이하 모델 부문 1위를 기록했다고 밝혔다.[1] 다만 정식 버전의 최종 벤치마크 전체 표와 상세 아키텍처 분석은 2026년 12월 8일 공개 예정으로 안내되어 있어, 2026년 12월 7일 기준 해당 최종 수치와 세부 구조는 아직 확인되지 않았다.[1]

## 자주 묻는 질문

### 프리뷰 때는 35B였는데 정식 문서에는 왜 34B로 표기되어 있나요?

11월 23일 프리뷰 공개 당시에는 총 35B/활성 3B로 소개되었으나, 12월 3일 정식 출시(solar-mini-4-5-261203) 공식 문서에서는 총 34B/활성 3B 파라미터로 명시되었습니다. [1][2]

### 기존 solar-mini-4나 solar-mini-4-5-preview 호출은 어떻게 처리되나요?

두 별칭 모두 solar-mini-4-5-261203으로 자동 라우팅됩니다. 이전 버전을 계속 써야 한다면 2026년 12월 30일(KST) 지원 종료 전까지 solar-mini-4-260922를 명시적으로 호출해야 합니다. [3]

### Solar Mini 4.5의 90% 출시 할인 프로모션은 언제까지인가요?

업스테이지 콘솔과 OpenRouter에서 2026년 12월 15일(UTC)까지 진행되며, 기간 중 100만 토큰당 입력 0.01달러, 출력 0.04달러, 캐시 입력 0.001달러가 적용됩니다. [1][2][5]

### Solar Mini 4.5 정식 버전의 전체 벤치마크 점수는 공개되었나요?

출시 블로그에서 Terminal-Bench 2.1 점수 82.4점이 먼저 공개되었으며, 최종 GA 벤치마크 전체 표와 상세 아키텍처 분석은 2026년 12월 8일 공개 예정입니다. [1]

## 인용 문장

- 업스테이지는 2026년 12월 3일 Solar Mini 4.5를 solar-mini-4-5-261203으로 정식 출시했으며, 공식 GA 사양은 총 34B·활성 3B 파라미터(프리뷰 당시 35B 표기)이다. [1][2][3]
- solar-mini-4-5-preview와 solar-mini-4 별칭은 solar-mini-4-5-261203으로 자동 라우팅되며, 고정 모델 solar-mini-4-260922는 2026년 12월 30일(KST)까지 직접 호출할 수 있다. [3]
- 업스테이지 콘솔과 OpenRouter는 2026년 12월 15일(UTC)까지 90% 할인 요금(100만 토큰당 입력 $0.01, 출력 $0.04, 캐시 $0.001)을 제공한다. [1][2][5]
- 업스테이지가 2026년 12월 8일 공개 예정으로 예고한 최종 GA 벤치마크 점수와 상세 아키텍처 분석은 12월 7일 기준 아직 확인되지 않았다. [1]

## 연표

- 2026-11-23: 업스테이지가 solar-mini-4-5-preview(당시 총 35B/활성 3B 표기)를 공개했다. [1][3]
- 2026-12-03: Solar Mini 4.5 정식 버전(solar-mini-4-5-261203, 총 34B/활성 3B, 512K 컨텍스트)을 출시하고 12월 15일(UTC)까지 90% 할인 프로모션을 시작했다. [1][2][3][5]
- 2026-12-30: 구형 고정 스냅샷 solar-mini-4-260922의 완전 지원 종료 예정일(KST)이다. [3]

## 출처

1. Solar Mini 4.5 Official Release Blog. Upstage. 게시일 2026-12-03. https://www.upstage.ai/blog/en/solar-mini-4-5 (확인일 2026-12-07; tier 3: official site)
2. Solar Mini 4.5 Model Documentation. Upstage Console Docs. 게시일 2026-12-03. https://console.upstage.ai/docs/models/solar-mini-4-5 (확인일 2026-12-07; tier 3: official site)
3. Upstage Console Changelog. Upstage Console Docs. 게시일 2026-12-03. https://console.upstage.ai/docs/resources/changelog (확인일 2026-12-07; tier 3: official site)
4. Upstage Chat Generation API Documentation. Upstage Console Docs. 게시일 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/chat (확인일 2026-12-07; tier 3: official site)
5. Upstage: Solar Mini 4.5 on OpenRouter. OpenRouter. 게시일 2026-12-03. https://openrouter.ai/upstage/solar-mini-4-5 (확인일 2026-12-07; tier 2: academic or news)
6. Upstage Reasoning Capabilities Documentation. Upstage Console Docs. 게시일 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/reasoning (확인일 2026-12-07; tier 3: official site)
7. Upstage Tool Calling Documentation. Upstage Console Docs. 게시일 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/tool-calling (확인일 2026-12-07; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "업스테이지 Solar Mini 4.5." 버전 25175aaf, 2026-12-07. https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5
---

Canonical page: [https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5)
