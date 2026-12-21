---
title: "퍼플렉시티 가디언 1 디사이더"
subtitle: "로그와 AI 에이전트 세션을 보안 정책 기준으로 확률 평가하는 사이버보안 결정 모델"
canonical_url: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
language: ko
page_class: entity
revision_sha256: c2ba03ad3c8bfeb024d88aab6fe849fb4a92c9a1ed7cb80f1e5ac3eed5267bf2
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider.md
  txt: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider.txt
  json: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider.json
  jsonld: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-guardian-1-decider
  ja: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
  zh: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
  es: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
  de: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
  fr: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
  pt: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
  ru: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
  it: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
  hi: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
  ar: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
---

> Canonical page: [https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider)

# 퍼플렉시티 가디언 1 디사이더

> 2026년 12월 중순(API 변경이력 기준 12월 15일, 외신 보도 기준 12월 16일 공개)에 출시된 가디언 1 디사이더는 262,144토큰 문맥 창으로 프롬프트 인젝션, 에이전트 정책 위반, 감사 로그, 엔드포인트 명령, 피싱을 점검한다. 입력 100만 토큰당 0.02달러(출력 무료)이며 POST /v1/decisions 및 비동기 Batch API로 호출한다. 자체 평가에서 5,463건 데이터셋 AUPRC 0.9229, 외부 벤치마크 48종 평균 0.8136을 기록했으나 외부 사전 검증 기관명은 공개되지 않았다.

퍼플렉시티 가디언 1 디사이더(Perplexity Guardian 1 Decider, 모델 ID: guardian-1-decider)는 퍼플렉시티의 Decisions API로 제공되는 사이버보안 전용 결정 모델이다. 문장을 생성하는 대신 로그, AI 에이전트 세션, 신뢰할 수 없는 외부 콘텐츠를 자연어 정책 질문과 대조해 보정된 확률값을 반환한다.

**다른 이름:** Perplexity Guardian 1 Decider, guardian-1-decider, guardian-decider-latest

## 핵심 정보

- **모델 ID·별칭:** guardian-1-decider / guardian-decider-latest [1]
- **출시일:** 2026-12-15(변경이력) / 2026-12-16(발표 보도) (기준 2026-12-16) [2]
- **API 요금:** 입력 100만 토큰당 0.02달러(출력 무료) [1]
- **문맥 창:** 262,144토큰 (256K) [1]
- **내부 평가 성과:** AUPRC 0.9229 (5,463건, 자체 측정) [8]

## 기본 정보

- **모델명:** 가디언 1 디사이더 (Guardian 1 Decider) [1]
- **개발사:** 퍼플렉시티 AI (Perplexity AI) [1]
- **고정 모델 ID:** guardian-1-decider [1]
- **최신 별칭:** guardian-decider-latest [1]
- **호출 엔드포인트:** POST /v1/decisions (실시간·Batch API) [1]
- **문맥 창:** 262,144토큰 (state + 질문 1개) [1]
- **지원 질문 유형:** noul, choice(최대 255), score(최대 10) / locate 미지원 [1]
- **요금:** 입력 100만 토큰당 $0.02, 출력 토큰 무료 [1]

## 퍼플렉시티 가디언 1 디사이더의 개요와 출시

퍼플렉시티 가디언 1 디사이더(Guardian 1 Decider)는 퍼플렉시티가 선보인 사이버보안 모델군 '퍼플렉시티 가디언'의 첫 번째 모델로, Decisions API(`POST /v1/decisions`)에서 동작한다.[1][8] 공식 API 변경이력에는 2026년 12월 15일자로 `guardian-1-decider` 지원이 등재되어 있고, 벤처비트(VentureBeat)와 TMC 인사이트(TMC Insight)는 12월 16일 공식 발표를 보도했다.[2][7][8] 텍스트를 생성하는 일반 대화형 모델과 달리, 결정 모델(decision model)은 정해진 형식의 숫자 확률값을 돌려주므로 프로그램이 임계값과 비교해 곧바로 차단이나 검토 분기를 수행할 수 있다.[1][3]

공식 문서가 제시한 5가지 핵심 활용 분야는 웹페이지·도구 출력의 프롬프트 인젝션(prompt injection, 숨은 명령 주입) 검사, AI 에이전트 세션의 정책 준수 점검, 클라우드·계정 감사 로그 분석, 엔드포인트 프로세스 트리·셸 명령 점검, 수신 피싱 메시지 탐지다.[1] 퍼플렉시티는 버전이 바뀌면 확률 분포가 달라질 수 있으므로 임계값 기반 탐지 파이프라인에서는 자동 갱신 별칭(`guardian-decider-latest`) 대신 고정 ID(`guardian-1-decider`)를 사용하라고 권고한다.[1] 벤처비트는 2026년 하반기 출시된 6개 주요 AI 보안 모델 가운데 가디언 1 디사이더가 유일하게 셀프서비스 API 형태로 개방되었다고 평가했다.[7]

## 퍼플렉시티 가디언 1 디사이더의 API, 요금, 배포 방식

가디언 1 디사이더는 검사 대상(`state`)으로 문자열, JSON 객체, 배열(이미지 포함)을 받으며, 입력 상태와 질문 1개를 합친 최대 문맥 창은 **262,144토큰(256K)**이다. 이를 초과하면 HTTP 400 오류를 반환한다.[1] 질문 형식은 `noul`(예/아니오 확률 0~1), `choice`(최대 255개 선택지), `score`(최대 10단계 점수)를 지원한다.[1][3] 반면 본문 구간을 찾아내는 `locate` 질문은 지원하지 않아 요청 시 `"Locate is not enabled for this model"` 메시지와 함께 HTTP 400 오류를 반환한다.[1][2] 실시간 호출에서는 `mode: "web_grounding"` 옵션을 허용한다.[1][4]

요금은 **입력 100만 토큰당 0.02달러**로 출력 토큰과 요청당 기본료는 무료이며, 기존 `pplx-decider-v1.3`과 같다.[1][8] 로그 소급 점검이나 야간 배치 평가처럼 즉시 응답이 필요 없는 작업에는 Batch API를 사용할 수 있다. JSONL 파일 하나에 `/v1/decisions` 요청을 최대 50,000건(인라인 이미지 제외 줄당 768,000바이트 이하) 담을 수 있고 목표 완료 시간은 24시간, 초당 요청 제한은 10건으로 안내된다(배치에서는 `mode` 옵션 미지원).[1][2][5] 한편 로컬 메뉴바 앱인 **Decider for Mac**은 가디언 1 디사이더가 아니라 범용 4B 모델 `pplx-decider-flash-v1.2`를 `http://127.0.0.1:8080/v1/decisions`에서 실행한다(호스티드 API의 `pplx-decider-flash-v1.2`는 2026년 12월 28일 종료 예정).[2][6]

## 퍼플렉시티 가디언 1 디사이더의 벤치마크와 비용 추정

퍼플렉시티 자체 평가(총 5,463건, 정책 위반 2,342건)에서 가디언 1 디사이더는 **AUPRC(정밀도-재현율 곡선 아래 면적) 0.9229**를 기록해 `pplx-decider-v1.3`(0.8736)과 Jev 1.14(0.8164)를 앞섰다.[8] 퍼플렉시티 블로그는 5,463건 전체를 SecDetect로 표기했으나, 대변인은 벤처비트에 내부 SecDetect 4,463건과 BrowseSafe++ 1,000건을 합산한 세트라고 설명했다.[7] 오탐률(FPR)을 1% 이하로 제한할 때 위반 2,342건 중 806건(34.4%)을 탐지했고, 5%로 높이면 1,759건(75.1%)을 탐지했다.[7][8] 학습에서 제외한 외부 보안 벤치마크 48종 평균에서는 **0.8136 AUPRC**로 Claude Haiku 5.5(0.8120), Decider v1.3(0.8063)과 근소한 차이를 보였다.[7][8]

퍼플렉시티는 2026년 11월 10일~12월 3일 사이 수행한 오프라인 점검(약 46만 건, 입력 약 110억 토큰)에 기반한 30일 예상 비용도 공개했다. Decider Flash v1.3은 **136달러**, 가디언 1 디사이더와 Decider v1.3은 **272달러**, Jev 1.14는 **572달러**, Claude Haiku 5.5는 **1,362달러**, Claude Sonnet 5.5는 **27,235달러**로 추산됐다(인력 검토·후속 조사 비용 제외).[8] 에이전트 세션 25만 건 이상 점검 시 약 217달러가 들 것으로 추정했으며, 내부 운영에서는 14,513건을 재검토 대상으로 골라 탐지 규칙 개선안 225건을 병합한 뒤 최다 경보 규칙의 경보량을 90% 줄였다고 밝혔다.[8]

## 퍼플렉시티 가디언 1 디사이더의 한계와 미확인 사항

외신들은 검증 투명성과 운영 보안 측면의 확인 필요 사항을 짚었다. 벤처비트는 퍼플렉시티 대변인이 출시 전 외부 보안 생태계의 자문·파트너가 시험했다고 밝혔으나 구체적인 외부 검증 기관명을 공개하지 않았고, 내부 벤치마크 SecDetect의 공개 일정도 정해지지 않았다고 지적했다.[7] TMC 인사이트 역시 낮은 API 추론 단가가 곧 전체 보안 운영 비용을 뜻하지 않으며, 상용 로그에 접근 토큰·비밀번호·개인정보가 포함될 수 있으므로 외부 API 전송 전 민감 정보 제거 방침을 검토해야 한다고 조언했다.[8]

2026년 12월 21일 기준 열람한 공식 문서와 언론 보도에서는 가디언 1 디사이더의 기반 모델 구조(아키텍처), 매개변수 규모, 학습 데이터 구성, 제3자의 독립 벤치마크 재현 결과가 확인되지 않았다.[1][7][8]

## 자주 묻는 질문

### 퍼플렉시티 가디언 1 디사이더는 어떤 모델인가요?

퍼플렉시티 Decisions API(POST /v1/decisions)로 제공되는 사이버보안 전용 결정 모델입니다. 문장을 생성하지 않고 로그, AI 에이전트 세션, 외부 콘텐츠를 자연어 질문과 비교해 확률이나 점수를 반환합니다. [1][3]

### 가디언 1 디사이더의 이용 요금과 최대 문맥 길이는 얼마인가요?

입력 100만 토큰당 0.02달러이며 출력 토큰과 요청당 기본 요금은 무료입니다. 최대 문맥 창은 상태 데이터와 질문 1개를 합쳐 262,144토큰(256K)입니다. [1]

### locate 질문이나 Decider for Mac 로컬 실행을 지원하나요?

두 기능 모두 지원하지 않습니다. locate 질문은 HTTP 400 오류로 거부되며, Decider for Mac은 가디언 1 디사이더가 아닌 별도의 4B 모델 pplx-decider-flash-v1.2를 로컬에서 실행합니다. [1][6]

### 벤치마크 성능은 어느 수준인가요?

퍼플렉시티 자체 측정 기준으로 5,463건 평가 세트(대변인 설명 기준 SecDetect 4,463건+BrowseSafe++ 1,000건)에서 0.9229 AUPRC를 기록했습니다. 외부 보안 벤치마크 48종 평균에서는 0.8136 AUPRC로 Claude Haiku 5.5(0.8120)와 비슷한 수준이었습니다. [7][8]

### 외부 기관의 독립 검증이 완료되었나요?

2026년 12월 18일 벤처비트 보도 기준으로 이름을 공개한 외부 사전 테스트 기관이나 제3자 재현 결과는 없으며, 내부 벤치마크 SecDetect의 공개 일정도 미정입니다. [7]

## 인용 문장

- 퍼플렉시티 API 변경이력은 2026년 12월 15일부터 guardian-1-decider 지원을 안내하며, 벤처비트와 TMC 인사이트는 12월 16일 발표로 보도했다. [2][7][8]
- 가디언 1 디사이더는 입력 100만 토큰당 0.02달러(출력 무료)이며 문맥 창은 262,144토큰이다. [1]
- 가디언 1 디사이더는 noul·choice(최대 255개)·score(최대 10단계) 질문을 지원하고 locate 질문은 HTTP 400 오류로 거부한다. [1][2]
- 퍼플렉시티가 수행한 5,463건 평가(위반 2,342건)에서 AUPRC 0.9229를 기록했으며, 오탐률 1%에서 34.4%, 5%에서 75.1%를 탐지했다. [7][8]
- 외부 보안 벤치마크 48종 평균은 0.8136 AUPRC로 Claude Haiku 5.5(0.8120)와 근소한 차이를 보였다. [7][8]
- 퍼플렉시티는 외부 사전 검증 기관명을 공개하지 않았고 SecDetect 공개 일정도 발표하지 않았다. [7]

## 연표

- 2026-11-10: 비용 추산 근거가 된 퍼플렉시티 내부 오프라인 점검 기간이 시작되었다(12월 3일까지). [8]
- 2026-12-15: 퍼플렉시티 API 변경이력에 Decisions API의 guardian-1-decider 지원이 반영되었다. [2]
- 2026-12-16: 벤처비트와 TMC 인사이트가 가디언 1 디사이더 공식 출시를 보도했다. [7][8]
- 2026-12-18: 벤처비트가 6개 AI 보안 모델 검증 기록 비교 분석 기사를 게재했다. [7]
- 2026-12-28: 호스티드 API의 기존 pplx-decider-flash-v1.2 모델 종료 예정일(가디언 1 디사이더와 무관). [2]

## 출처

1. Guardian - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/guardian (확인일 2026-12-21; tier 3: official site)
2. Changelog - Perplexity API Documentation. Perplexity AI. 게시일 2026-12-15. https://docs.perplexity.ai/docs/resources/changelog (확인일 2026-12-21; tier 3: official site)
3. Decisions - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decisions (확인일 2026-12-21; tier 3: official site)
4. Decisions Quickstart - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/quickstart (확인일 2026-12-21; tier 3: official site)
5. Batch API - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/agent-api/batch (확인일 2026-12-21; tier 3: official site)
6. Decider for Mac - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decider-for-mac (확인일 2026-12-21; tier 3: official site)
7. Perplexity, Google, Anthropic and others are releasing AI security models. Their testing records reveal gaps buyers need to investigate. VentureBeat. 게시일 2026-12-18. https://venturebeat.com/security/perplexity-google-anthropic-and-others-are-releasing-ai-security-models-their-testing-records-reveal-gaps-buyers-need-to-investigate (확인일 2026-12-21; tier 2: academic or news)
8. Perplexity Launches Guardian 1 Decider for Security Logs. TMC Insight. 게시일 2026-12-16. https://insight.tmcnet.com/insight/perplexity-launches-guardian-1-decider-for-security-logs-9d8d8d (확인일 2026-12-21; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "퍼플렉시티 가디언 1 디사이더." 버전 c2ba03ad, 2026-12-21. https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
---

Canonical page: [https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider)
