---
title: "오픈라우터 검증된 ZDR"
subtitle: "오픈라우터가 2026년 12월 발표한 데이터 무보관(ZDR) 상위 등급, 카나리 탐지 및 :tee 암호화 추론 체계"
canonical_url: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr
language: ko
page_class: entity
revision_sha256: c526e7ee081c27c255591646ca1617a157ea7583aa4565cad13e5eba9dffbd0c
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr.md
  txt: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr.txt
  json: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr.json
  jsonld: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr.jsonld
translations:
  en: https://mimirwiki.com/wiki/openrouter-verified-zdr
  ja: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr
  zh: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr
  es: https://mimirwiki.com/es/wiki/openrouter-verified-zdr
  de: https://mimirwiki.com/de/wiki/openrouter-verified-zdr
  fr: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr
  pt: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr
  ru: https://mimirwiki.com/ru/wiki/openrouter-verified-zdr
  it: https://mimirwiki.com/it/wiki/openrouter-verified-zdr
  hi: https://mimirwiki.com/hi/wiki/openrouter-verified-zdr
  ar: https://mimirwiki.com/ar/wiki/openrouter-verified-zdr
---

> Canonical page: [https://mimirwiki.com/ko/wiki/openrouter-verified-zdr](https://mimirwiki.com/ko/wiki/openrouter-verified-zdr)

# 오픈라우터 검증된 ZDR

> 2026년 11월 제3자 추론 제공업체 데이터 처리 사고 공지 이후, 오픈라우터는 4단계 제공업체 등급(회사 발표상 12월 24일 시행), 출시 첫날 127개 모델 대상 검증된 ZDR(전 요금제 무료·선택 활성화), 1,436개 엔드포인트 카나리 탐지, 보안 정보 공개, 16개 모델 대상 :tee 하드웨어 격리 추론을 도입했다. 검증 기준과 수치는 모두 오픈라우터 자체 발표 자료에 근거한다.

오픈라우터 검증된 ZDR(OpenRouter Verified ZDR)은 AI 모델 라우팅 플랫폼 오픈라우터(OpenRouter)가 2026년 12월 21일 발표한 선택형(opt-in) 라우팅 등급이다. 계약상 데이터 무보관(ZDR) 약속만으로는 부족하다는 문제의식 아래, 분기별 독립 감사 또는 스트라이프(Stripe) 공급업체 보안 평가를 통과하고 자동 카나리 탐지(canary probe)·핑거프린팅을 받는 추론 제공업체로만 API 요청을 보내도록 제한한다.

**다른 이름:** OpenRouter Verified ZDR, Verified ZDR, OpenRouter :tee

## 핵심 정보

- **발표일:** 2026-12-21 (4단계 등급 시행 예고 2026-12-24) (기준 2026-12-21) [1]
- **첫날 지원 규모:** 127개 모델 (회사 발표 기준; 전 요금제 무료·선택형) (기준 2026-12-21) [1]
- **인증 경로:** 분기별 독립 감사 (Modal 최초) 또는 스트라이프 보안 평가 [1]
- **카나리 탐지 범위:** 88개 제공업체 1,436개 엔드포인트 (공개 ZDR 수: 글별 1,165 vs 1,162) (기준 2026-12-21) [3]
- **:tee 암호화 추론:** 4개 업체(NEAR AI·Chutes·Cohere·Tinfoil) 16개 모델, 대체 라우팅(폴백) 없음 (기준 2026-12-21) [4]

## 기본 정보

- **운영사:** OpenRouter, Inc. [1]
- **발표일:** 2026-12-21 [1]
- **등급 체계 시행:** 2026-12-24 예정 (4단계) [2]
- **기본 설정:** 선택형 토글 (기존 ZDR 이용자는 표준 ZDR 유지) [1]
- **이용 요금:** 전 요금제 무료 (오픈라우터 발표) [2]
- **최초 독립 감사 통과 업체:** Modal (기준 2026-12-21) [1]
- **대체 보안 평가:** 스트라이프 보안 평가 (구글 버텍스, 아마존 베드록, 오픈AI 등) [1]
- **전체 등록 제공업체:** 105개 추론 제공업체 (ZDR 표시 58개) (기준 2026-12-21) [5]
- **:tee 암호화 범위:** 오픈라우터에서 격리 환경까지 (사용자 기기 종단간 암호화 아님) [4]

## 도입 배경과 2026년 12월 발표

오픈라우터는 공식 블로그 게시물 기준으로 **2026년 12월 21일** **검증된 ZDR(Verified ZDR)**과 함께 카나리 탐지, 제공업체 보안 정보 공개, `:tee` 암호화 추론 엔드포인트를 발표했다.[1][2][3][4][5] 독립 블로그 explainx.ai의 정리에 따르면 이 개편은 2026년 11월 22일 오픈라우터가 일부 제3자 추론 제공업체의 데이터 유출 또는 정책 불이행 정황을 공지한 뒤 나왔다. 당시 오픈라우터는 오픈라우터 자체 침해는 아니라고 밝히며 제공업체 3곳을 퇴출하고 125개 엔드포인트를 ZDR 대상에서 제외했다.[7]

검증 기준, 감사 구조, 공개 수치는 외부 산업 표준이 아니라 오픈라우터가 자체 설계해 발표한 내용이다.[1][2] **검증된 ZDR**은 모든 요금제에서 무료로 제공되지만 기본값이 아니라 선택형(opt-in) 설정이며, 기존 ZDR 사용자는 "Verified ZDR only" 옵션을 직접 켜지 않는 한 표준 ZDR(표준·검증 엔드포인트 모두 사용)에 남는다.[1]

## 제공업체 4단계 등급과 검증된 ZDR 기준

오픈라우터 발표와 explainx.ai 요약에 따르면 오픈라우터는 **2026년 12월 24일**부터 추론 제공업체를 **4단계**로 구분한다.[2][7]

| 등급 | 설명 (오픈라우터 및 explainx.ai 요약 기준) |
| --- | --- |
| Provisional (임시) | 초기 분류 등급 (explainx.ai 정리)[7] |
| Safety Retention (안전 보관) | 악용 방지 모니터링 목적 보관만 허용하며 모델 학습에는 미사용 (explainx.ai 정리)[7] |
| Standard ZDR (표준 ZDR) | 계약상 무보관 약속과 자동 카나리 탐지·핑거프린팅 적용[1][7] |
| Verified ZDR (검증된 ZDR) | 표준 ZDR 요건에 더해 분기별 독립 감사 또는 스트라이프 공급업체 보안 평가 통과[1][2] |

오픈라우터는 출시 첫날 **127개 모델**이 검증된 ZDR 경로에 포함된다고 밝혔으며, 자격 부여 경로를 두 가지로 설명했다.[1] - **분기별 독립 감사**: 오픈라우터가 승인한 외부 감사자가 제공업체의 ZDR 약속, 아키텍처 다이어그램, 보관 정책, 문서화된 예외, 엣지 게이트웨이부터 추론 엔진까지의 종단간 데이터 흐름을 검토한다. 비용은 제공업체가 감사자에게 직접 지불하고(오픈라우터 수수료 없음), 편집되지 않은 전체 보고서가 오픈라우터에 직접 전달되며 감사자는 24개월간의 이해상충 공시를 제출한다. 오픈라우터는 **Modal**을 첫 독립 감사 통과 업체로 지목했다.[1][2] - **스트라이프 공급업체 보안 평가**: 자체 추론 코드를 외부 감사에 공개하지 않는 대형 클라우드 플랫폼과 1차 연구소(오픈라우터 예시: 구글 버텍스, 아마존 베드록, [오픈AI](https://mimirwiki.com/ko/wiki/openai))는 스트라이프(Stripe)의 공급업체 보안 평가를 통과해 자격을 얻을 수 있다.[1]

## 카나리 탐지와 보안 투명성 공개

오픈라우터는 개별 엔드포인트에 고정된 **카나리 탐지(canary probe)** 요청을 주기적으로 보내, 일반 트래픽 속에 일회용 미끼(권한 없는 자격증명이나 고유 링크·호스트명)를 심어 둔다고 밝혔다.[2][3] 응답 종료 후 해당 미끼에 접근한 흔적이 감지되면 해당 엔드포인트에서 프롬프트가 보관·오용됐거나 유출됐다는 단서로 추적한다.[2][3] 2026년 12월 21일 같은 날 게시된 오픈라우터 글 두 편에서 공개 ZDR 엔드포인트 수는 3건의 차이를 보인다.[2][3] - `provider-canary-testing`: "88개 제공업체 1,436개 엔드포인트(공개 ZDR 목록 **1,165개** 전부 포함)"[3] - `securing-the-inference-supply-chain`: "88개 제공업체 1,436개 엔드포인트(공개 ZDR 목록 **1,162개** 전부 포함)"[2]

오픈라우터는 정보가 다 채워지기 전에 우선 공개하는 방식으로 **105개 추론 제공업체**의 보안 현황도 게시했다.[5] - **105곳 중 64곳**이 보안 항목 1개 이상 기재. - **53곳**이 SOC 2 또는 ISO 27001 감사 보유 기재. - **45곳**이 하도급 처리 지역, **36곳**이 데이터센터 지역 기재. - **25곳**이 최근 모의해킹(pen test) 일자 공개. - 무보관(ZDR) 표시 **58곳** 중 **40곳**이 보안 항목 1개 이상, **35곳**이 SOC 2 또는 ISO 27001 기재.[5]

## 하드웨어 격리 :tee 엔드포인트와 암호화 한계

오픈라우터는 **NEAR AI**, **Chutes**, **Cohere**, **Tinfoil** 등 4개 제공업체의 **16개 모델**에서 신뢰 실행 환경(TEE) 검증을 거친 **`:tee`** 모델을 출시했다([딥시크](https://mimirwiki.com/ko/wiki/deepseek) V4.1 Flash, GLM 5.1/5.3, Kimi K3/K3.1 Pro, Qwen, Gemma 4 계열 등).[4]

오픈라우터가 문서에 명시한 기술적 경계는 다음과 같다.[4] - **사용자 기기 종단간 암호화가 아님**: 오픈라우터는 요청을 격리 환경(enclave)용으로 밀봉하기 전에 평문(plaintext)으로 확인한다고 명시한다. 암호화는 오픈라우터에서 제공업체 격리 환경 구간에만 적용된다.[4] - **대체 라우팅(폴백) 없음**: `:tee` 요청은 비-TEE 엔드포인트로 대체 라우팅되지 않으며, 격리 환경이 가용하지 않으면 오류로 처리된다.[4] - **콘텐츠 미저장**: 오픈라우터는 `:tee` 요청의 프롬프트와 응답 내용을 저장하지 않는다고 밝힌다.[4]

## 적용 예외 및 미확인 사항

오픈라우터 공식 ZDR 문서는 두 가지 주요 예외·범위를 안내한다.[6] - **플러그인과 서버 도구**: ZDR 강제는 추론 라우팅에만 적용되며 플러그인이나 서버 도구에는 적용되지 않는다. ZDR을 활성화하면 웹 검색·웹 가져오기 서버 도구와 웹 검색 플러그인에서 Firecrawl 백엔드가 거부된다.[6] - **CSAM 탐지 공지**: 문서에 실린 2026년 10월 27일자 예정 변경 공지는 ZDR 트래픽을 포함한 모든 추론 요청을 전송 중 아동 성착취물(CSAM) 여부로 검사하며, 탐지된 콘텐츠는 법령상 필요한 경우 인적 검토·신고·보존을 위해 보관할 수 있다고 명시한다(일반 보관이나 모델 학습 허용과는 무관하다고 설명).[6] - **모델군별 ZDR 범위**: 문서는 [앤트로픽](https://mimirwiki.com/ko/wiki/anthropic), [오픈AI](https://mimirwiki.com/ko/wiki/openai), 구글, SpaceXSI, 기타 전체 모델 등 5개 그룹별 설정을 지원한다.[6]

감사 기준, 카나리 적용 범위, 보안 수치는 모두 2026년 12월 21일 기준 오픈라우터 자체 공개 내용이며, 오픈라우터 플랫폼 자체의 통제를 제3자가 독립 검증한 감사 보고서는 확인된 자료에 없다.[1][7] 또한 explainx.ai는 오픈라우터의 시험·감사 게시일을 12월 17일로 인용했으나 오픈라우터 블로그 페이지에는 12월 21일로 표시돼 있다.[2][7]

## 자주 묻는 질문

### 오픈라우터 검증된 ZDR은 무엇입니까?

2026년 12월 21일 오픈라우터가 발표한 선택형(opt-in) 라우팅 등급입니다. 계약상 무보관 약속 외에 분기별 독립 감사 또는 스트라이프 공급업체 보안 평가를 통과하고 카나리 탐지를 받는 제공업체로만 API 요청을 제한합니다. [1][2]

### 검증된 ZDR은 기본 적용되거나 유료입니까?

오픈라우터는 모든 요금제에서 무료라고 밝혔으나 기본 활성화는 아닙니다. 기존 ZDR 사용자는 "Verified ZDR only" 옵션을 직접 켜지 않으면 표준·검증 엔드포인트를 모두 쓰는 표준 ZDR 상태를 유지합니다. [1][2]

### :tee 엔드포인트는 사용자 기기부터 종단간 암호화됩니까?

아닙니다. 오픈라우터는 격리 환경용으로 밀봉하기 전에 평문으로 요청을 확인한다고 명시했습니다. 암호화 구간은 오픈라우터에서 제공업체 하드웨어 격리 환경까지이며, 비-TEE 업체로 대체 라우팅되지 않습니다. [4]

### ZDR 설정은 플러그인이나 CSAM 검사에도 적용됩니까?

공식 문서에 따르면 ZDR은 추론 라우팅에만 적용되며 플러그인·서버 도구는 제외됩니다(Firecrawl 백엔드 거부 등). 또한 2026년 10월 27일자 예정 변경 공지에 따라 ZDR 트래픽을 포함한 모든 요청은 전송 중 CSAM 검사를 거치며 탐지 시 법적 의무에 따라 보관될 수 있습니다. [6]

### 오픈라우터의 검증 주장은 외부 기관이 확인했습니까?

2026년 12월 23일 기준 검토한 출처는 모두 오픈라우터 자체 발표와 문서를 토대로 합니다. 오픈라우터 플랫폼 자체 통제나 카나리 탐지 효과를 제3자가 독립 감사해 공개한 보고서는 확인되지 않았습니다. [1][7]

## 인용 문장

- 오픈라우터는 2026년 12월 21일 검증된 ZDR, 카나리 탐지, 보안 투명성 공개, :tee 암호화 추론을 발표했으며 출시 첫날 127개 모델을 지원한다고 밝혔다. [1][3][4][5]
- 검증된 ZDR 자격 경로는 분기별 독립 감사(Modal 최초) 또는 스트라이프 보안 평가(구글 버텍스·아마존 베드록·오픈AI 예시) 두 가지다. [1]
- 오픈라우터는 88개 업체 1,436개 엔드포인트를 카나리 탐지한다고 밝혔으며, 같은 날 게시된 두 글에서 공개 ZDR 수를 1,165개와 1,162개로 다르게 적었다. [2][3]
- :tee 엔드포인트는 NEAR AI, Chutes, Cohere, Tinfoil 4개 업체의 16개 모델에 적용되며 오픈라우터-격리 환경 간 암호화(클라이언트 종단간 아님)와 대체 라우팅 없음을 특징으로 한다. [4]
- 오픈라우터 보안 투명성 공개 기준 105개 제공업체 중 64곳이 1개 이상 보안 항목을, 53곳이 SOC 2 또는 ISO 27001을 기재했으며 무보관 표시 58곳 중 40곳이 1개 이상 항목, 35곳이 SOC 2/ISO 27001을 기재했다. [5]
- 오픈라우터 ZDR 문서는 플러그인·서버 도구를 ZDR 범위에서 제외하고, 2026년 10월 27일자 공지를 통해 ZDR 포함 모든 요청에 전송 중 CSAM 검사를 도입한다고 안내한다. [6]

## 연표

- 2026-10-27: 오픈라우터 ZDR 문서에 ZDR 트래픽을 포함한 전송 중 CSAM 검사 예정 변경 공지 날짜가 기재됐다. [6]
- 2026-11-22: explainx.ai 정리에 따르면 오픈라우터가 제3자 추론 제공업체 데이터 처리 사고 공지를 발표하고 3개 업체 퇴출 및 125개 ZDR 엔드포인트 제외 조치를 알렸다. [7]
- 2026-12-21: 오픈라우터가 검증된 ZDR, 카나리 탐지, 보안 투명성, :tee 암호화 추론 관련 공식 발표문을 게시했다. [1][2][3][4][5]
- 2026-12-24: 오픈라우터의 4단계 제공업체 데이터 정책 등급 시행 예정일. [2][7]

## 출처

1. Introducing Verified ZDR on OpenRouter. OpenRouter. 게시일 2026-12-21. https://openrouter.ai/blog/announcements/verified-zdr/ (확인일 2026-12-23; tier 3: official site)
2. How OpenRouter Tests and Audits Inference Providers. OpenRouter. 게시일 2026-12-21. https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/ (확인일 2026-12-23; tier 3: official site)
3. Provider Canary Testing on OpenRouter. OpenRouter. 게시일 2026-12-21. https://openrouter.ai/blog/announcements/provider-canary-testing/ (확인일 2026-12-23; tier 3: official site)
4. Encrypted Inference on OpenRouter with :tee. OpenRouter. 게시일 2026-12-21. https://openrouter.ai/blog/announcements/tee-encrypted-inference/ (확인일 2026-12-23; tier 3: official site)
5. Provider Security Transparency on OpenRouter. OpenRouter. 게시일 2026-12-21. https://openrouter.ai/blog/announcements/provider-security-transparency/ (확인일 2026-12-23; tier 3: official site)
6. Zero Data Retention - OpenRouter Documentation. OpenRouter. https://openrouter.ai/docs/guides/features/zdr (확인일 2026-12-23; tier 3: official site)
7. OpenRouter Verified ZDR and :tee Inference Explained. explainx.ai. 게시일 2026-12-21. https://explainx.ai/blog/openrouter-verified-zdr-tee-endpoints-canary-probes-provider-tiers-december-2026 (확인일 2026-12-23; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "오픈라우터 검증된 ZDR." 버전 c526e7ee, 2026-12-23. https://mimirwiki.com/ko/wiki/openrouter-verified-zdr
---

Canonical page: [https://mimirwiki.com/ko/wiki/openrouter-verified-zdr](https://mimirwiki.com/ko/wiki/openrouter-verified-zdr)
