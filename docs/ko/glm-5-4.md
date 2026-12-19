---
title: "GLM-5.4"
subtitle: "루프 트랜스포머 기반 Z.ai의 750B급 멀티모달 코딩 모델 및 Amazon Bedrock 제공 현황"
canonical_url: https://mimirwiki.com/ko/wiki/glm-5-4
language: ko
page_class: entity
revision_sha256: 06ee3ebe7c5db99025976eea2e9dd0e15bc91ea7a12bad7f2c3c492579433ed4
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/glm-5-4.md
  txt: https://mimirwiki.com/ko/wiki/glm-5-4.txt
  json: https://mimirwiki.com/ko/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/ko/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/ko/wiki/glm-5-4](https://mimirwiki.com/ko/wiki/glm-5-4)

# GLM-5.4

> 12월 초 ZCode·AutoClaw·Vercel AI Gateway 출시 이후, AWS는 2026년 12월 4일 적격 기업 고객을 대상으로 Amazon Bedrock에서 GLM 5.4 일반 제공을 시작했고 12월 18일 상세 구현 안내 블로그를 공개했다. Bedrock에서는 리전 내 온디맨드 추론 없이 교차 리전 추론 프로필 2종만 지원하며, Global(`global.zai.glm-5.4`, 입력 $1.40/출력 $4.40)과 미국 내 제한 US(`us.zai.glm-5.4`, $1.54/$4.84)로 나뉜다. 리전별 실제 지연과 자체 배포 대비 비용은 미확인이다.

GLM-5.4는 Z.ai가 GLM-5 기반 모델의 28개 계층을 두 차례 반복 실행하는 루프 트랜스포머(Loop Transformer) 구조(750B 매개변수 규모)로 개발한 코딩·다단계 추론용 멀티모달 언어 모델이다.

**다른 이름:** GLM 5.4, zai.glm-5.4, Z.ai GLM-5.4

## 핵심 정보

- **개발사·구조:** Z.ai / 루프 트랜스포머(28계층×2, 750B 규모) [3]
- **문맥·출력:** 1M 토큰 입력, 최대 128K 출력 / 텍스트·이미지·영상 [3]
- **Bedrock 일정:** 일반 제공 2026.12.4 / 구현 가이드 2026.12.18 [1]
- **추론 프로필:** Global(global.zai.glm-5.4)·US(us.zai.glm-5.4) 전용 [3]
- **표준 요금(100만 토큰):** Global $1.40/$4.40, US $1.54/$4.84 [3]

## 기본 정보

- **개발사:** Z.ai [1]
- **구조:** 루프 트랜스포머(750B 매개변수 규모) [1]
- **문맥·최대 출력:** 1M 토큰 / 128K 토큰 [3]
- **입력 모달리티:** 텍스트, 이미지, 영상(출력: 텍스트) [3]
- **추론 강도:** low, high, max(기본값 max) [3]
- **Bedrock 출시일:** 2026년 12월 4일(적격 고객 대상) [3]
- **엔드포인트:** bedrock-runtime(교차 리전 추론 전용) [3]
- **구현 안내 게시:** 2026년 12월 18일 [2]

## 루프 트랜스포머 구조와 주요 사양

GLM-5.4는 Z.ai가 처음 도입한 루프 트랜스포머(Loop Transformer) 모델로, 순전파 과정에서 GLM-5 기반 28개 계층을 두 번 반복 실행해 매개변수를 늘리지 않고 750B 규모에서 추론 깊이를 높인다.[1][3] Z.ai는 2T~3T 매개변수 모델에 필적하는 지능을 제시하며 100만(1M) 토큰 문맥 창, 최대 128K 출력 토큰, 추론 강도 조절(`low`·`high`·`max`, 기본 `max`)을 지원한다.[1][3]

Amazon Bedrock에서는 텍스트·이미지·영상 입력을 받아 텍스트를 출력하며 `bedrock-runtime` 엔드포인트에서 Responses·Chat Completions·Converse·Invoke API를 지원한다.[3] AWS 모델 카드는 Hugging Face에 GLM 5.4 라이선스가 게시되기 전까지는 GLM 5.3 라이선스가 적용된다고 명시한다.[3]

## Amazon Bedrock 제공: 12월 4일 출시와 12월 18일 안내

AWS 공지는 두 시점으로 구분된다. **2026년 12월 4일** 적격 기업 고객 대상 일반 제공(GA)이 시작됐고, **12월 18일** 콘솔·Python API·OpenCode 연동 방법을 담은 구현 안내 블로그가 게시됐다.[1][2][3]

GLM 5.4는 리전 내(in-Region) 온디맨드 추론을 지원하지 않으며 반드시 교차 리전 추론(CRIS) 프로필 2종 중 하나를 사용해야 한다.[2][3]

| 추론 프로필 | 모델 ID | 라우팅 범위 | 입력 / 출력 (100만 토큰) | 캐시 읽기 / 쓰기(30분) |
| --- | --- | --- | --- | --- |
| Global CRIS | `global.zai.glm-5.4` | 전 세계 지원 상용 AWS 리전 | $1.40 / $4.40 | $0.26 / $1.75 [2][3] |
| US 지리적 CRIS | `us.zai.glm-5.4` | 미국 내 지원 AWS 리전으로 제한 | $1.54 / $4.84 | $0.286 / $1.925 [2][3] |

지원 기능에는 응답 스트리밍, 암묵적·명시적 프롬프트 캐싱(Responses·Chat Completions), Guardrails, 모델 평가, 프롬프트 관리, Flows, Agents가 포함된다.[3] 적격 고객 제한이 있어 이용을 원하면 AWS 계정팀에 문의해야 한다.[3]

## Z.ai·Vercel·코딩 도구 연동 현황

Bedrock 출시에 앞서 2026년 12월 1일 Vercel AI Gateway에서 제공이 시작됐고, 12월 3일 AutoClaw에 네이티브 시각 입력과 1M 토큰 문맥을 지원하는 주력 모델로 탑재됐다.[6][8] Z.ai는 ZCode 문서에서 GLM-5.4 기반 에이전트 코딩 안내를 제공하며, AWS도 게임 제작·영상 생성·3D 및 기계 설계 등 확장된 코딩 활용 범위를 소개했다.[1][7]

## 미확인 사항

확인된 AWS 공지와 모델 카드에는 리전별 실제 지연 시간, 적격 고객 선정 세부 기준, 자체 배포 대비 총비용 비교는 담기지 않았다.[2][3] 또한 별도 GLM 5.4 Hugging Face 라이선스 파일 게시 일정도 미확정이다.[3]

## 자주 묻는 질문

### Amazon Bedrock의 GLM 5.4 출시일과 12월 18일 안내는 어떻게 다른가요?

일반 제공(GA) 시작일은 2026년 12월 4일이며, 12월 18일은 콘솔·Python·OpenCode 연동 방법을 설명한 AWS 머신러닝 블로그 구현 가이드 게시일입니다. [1][2][3]

### Bedrock에서 Global 프로필과 US 프로필의 차이는 무엇인가요?

Global(`global.zai.glm-5.4`)은 전 세계 지원 상용 AWS 리전으로 라우팅되며 100만 토큰당 입력 $1.40·출력 $4.40입니다. US(`us.zai.glm-5.4`)는 미국 내 지원 리전으로 제한되며 $1.54/$4.84입니다. 단일 리전 온디맨드 호출은 지원되지 않습니다. [2][3]

### GLM 5.4의 모델 규모와 문맥 길이는 얼마인가요?

750B 매개변수 규모의 루프 트랜스포머(GLM-5의 28계층을 2회 반복)로 1M 토큰 문맥 창과 최대 128K 출력 토큰을 지원합니다. [1][3]

### 현재 Bedrock에서 적용되는 라이선스는?

모델 카드 기준 Hugging Face에 GLM 5.4 라이선스가 공개되기 전까지는 GLM 5.3 라이선스가 적용됩니다. [3]

## 인용 문장

- GLM-5.4는 GLM-5 기반 28개 계층을 2회 반복 실행하는 750B 규모 루프 트랜스포머 모델이며 1M 토큰 문맥·최대 128K 출력을 지원한다. [1][3]
- AWS는 2026년 12월 4일 Amazon Bedrock에서 GLM 5.4 일반 제공을 시작했고 12월 18일 구현 안내 블로그를 게시했다. [1][2][3]
- Bedrock은 교차 리전 추론 전용으로 global.zai.glm-5.4(전 세계 상용 리전)와 us.zai.glm-5.4(미국 리전 제한) 프로필만 지원한다. [2][3]
- 표준 요금은 100만 토큰당 Global $1.40/$4.40, US $1.54/$4.84다. [3]
- Hugging Face에 GLM 5.4 라이선스가 게시되기 전까지는 GLM 5.3 라이선스가 적용된다. [3]
- 앞서 12월 1일 Vercel AI Gateway, 12월 3일 AutoClaw에서 제공이 시작됐다. [6][8]

## 연표

- 2026-12-01: Vercel, Vercel AI Gateway에서 GLM 5.4 제공 발표. [8]
- 2026-12-03: Z.ai AutoClaw 팀, 네이티브 시각 입력·1M 문맥 지원 탑재 발표. [6]
- 2026-12-04: Amazon Bedrock에서 적격 기업 고객 대상 GLM 5.4 일반 제공(GA) 시작. [1][3]
- 2026-12-06: 9to5Amazon, Bedrock 가격·리전·모델 ID 정리 보도. [5]
- 2026-12-18: AWS 머신러닝 블로그, Global/US 교차 리전 추론 프로필 구현 안내 게시. [2]

## 출처

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). 게시일 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (확인일 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. 게시일 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (확인일 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. 게시일 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (확인일 2026-12-19; tier 3: official site)
4. Z.AI - Amazon Bedrock User Guide. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html (확인일 2026-12-19; tier 3: official site)
5. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. 게시일 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (확인일 2026-12-19; tier 2: academic or news)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). 게시일 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (확인일 2026-12-19; tier 3: official site)
7. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (확인일 2026-12-19; tier 3: official site)
8. GLM 5.4 now available on AI Gateway. Vercel. 게시일 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (확인일 2026-12-19; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "GLM-5.4." 버전 06ee3ebe, 2026-12-19. https://mimirwiki.com/ko/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/ko/wiki/glm-5-4](https://mimirwiki.com/ko/wiki/glm-5-4)
