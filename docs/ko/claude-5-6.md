---
title: "클로드 오퍼스 5.6·소넷 5.6"
subtitle: "기존 API 단가를 유지하며 코딩·과학 추론과 보호조치를 강화한 앤트로픽 신형 모델"
canonical_url: https://mimirwiki.com/ko/wiki/claude-5-6
language: ko
page_class: entity
revision_sha256: cbbfe91143b077ba4a52962e53454d77b93707f4849eec253e688772c8ff3eb3
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/claude-5-6.md
  txt: https://mimirwiki.com/ko/wiki/claude-5-6.txt
  json: https://mimirwiki.com/ko/wiki/claude-5-6.json
  jsonld: https://mimirwiki.com/ko/wiki/claude-5-6.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-5-6
  ja: https://mimirwiki.com/ja/wiki/claude-5-6
  zh: https://mimirwiki.com/zh/wiki/claude-5-6
  es: https://mimirwiki.com/es/wiki/claude-5-6
  de: https://mimirwiki.com/de/wiki/claude-5-6
  fr: https://mimirwiki.com/fr/wiki/claude-5-6
  pt: https://mimirwiki.com/pt/wiki/claude-5-6
  ru: https://mimirwiki.com/ru/wiki/claude-5-6
  it: https://mimirwiki.com/it/wiki/claude-5-6
  hi: https://mimirwiki.com/hi/wiki/claude-5-6
  ar: https://mimirwiki.com/ar/wiki/claude-5-6
---

> Canonical page: [https://mimirwiki.com/ko/wiki/claude-5-6](https://mimirwiki.com/ko/wiki/claude-5-6)

# 클로드 오퍼스 5.6·소넷 5.6

> 2026년 12월 21일 claude.ai, Claude Duet, AWS Bedrock 등에 출시된 오퍼스 5.6과 소넷 5.6은 100만 토큰 문맥 창 전체에 동일 단가를 적용한다(Batch API 입출력 50% 할인). 소넷 5.6은 claude.ai 무료 요금제 기본 모델이 되었으며, 두 모델은 추론 기록 보존(preserved thinking)을 사용한다. 오퍼스 5.6은 30일 안전 데이터 보관 대상(Covered Model)으로 지정되었고 LLM 사전학습 연구·사이버보안·암호학 관련 요청을 이전 모델로 전환하는 보호조치가 적용된다.

클로드 오퍼스 5.6(Claude Opus 5.6)과 클로드 소넷 5.6(Claude Sonnet 5.6)은 앤트로픽(Anthropic)이 2026년 12월 21일 동시 출시한 플래그십·중급 대형언어모델(LLM)이다. 5.5 세대와 동일한 기본 API 토큰 단가(100만 토큰당 $4/$20, $2/$10)를 유지하면서 코딩·과학 연구·공간 인지 성능과 안전장치를 강화했다.

**다른 이름:** Claude Opus 5.6 and Claude Sonnet 5.6, Claude 5.6, 오퍼스 5.6, 소넷 5.6

## 핵심 정보

- **출시일:** 2026년 12월 21일 (기준 2026-12-21) [1]
- **오퍼스 5.6 단가:** 입력 $4 / 출력 $20 (100만 토큰) [3]
- **소넷 5.6 단가:** 입력 $2 / 출력 $10 (100만 토큰) [3]
- **AAII v5.1 (AI타임스):** 오퍼스 5.6 65점(1위) / 소넷 5.6 59점 (기준 2026-12-22) [7]
- **문맥 창:** 100만 토큰 (기본 요율 동일) [3]

## 기본 정보

- **모델명:** Claude Opus 5.6 / Claude Sonnet 5.6 [1]
- **개발사:** 앤트로픽 (Anthropic) [1]
- **출시일:** 2026-12-21 [1]
- **AWS Bedrock ID:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **fast mode (오퍼스):** 입력 $8 / 출력 $40 (최대 2.5배속, GCP) [1]
- **Batch API 할인:** 입력·출력 모두 50% 할인 [3]
- **오퍼스 5.6 보관 정책:** Covered Model 30일 보관 [6]
- **무료 요금제 기본값:** claude.ai 소넷 5.6 [1]

## 클로드 오퍼스 5.6·소넷 5.6의 개요와 출시

2026년 12월 21일 앤트로픽은 플래그십 **클로드 오퍼스 5.6(Claude Opus 5.6)**과 중급 **클로드 소넷 5.6(Claude Sonnet 5.6)**을 claude.ai, Claude Platform API, **Claude Duet**, AWS Bedrock(`global.anthropic.claude-opus-5-6`, `global.anthropic.claude-sonnet-5-6`)에 동시 출시했다.[1][2] **소넷 5.6**은 claude.ai 무료(Free) 요금제의 기본 모델로 채택되었고, 향상된 공간 추론으로 자연어 지시만으로 3D 모델을 제작·수정하는 **Claude 3D Builds** 기능도 함께 소개되었다.[1][7]

출시와 맞물려 앤트로픽은 2026년 12월 21일부터 2027년 1월 3일 오후 4시(PT)까지 대상 유료 요금제(Pro·Max·Ultra·Team·좌석 기반 Enterprise, 12월 21일 오전 10시 PT 이전 가입 기준) 사용량 한도를 최대 2배로 늘리고, 12월 24일까지 쓸 수 있는 1회 무료 초기화 혜택을 제공했다.[1]

## 클로드 오퍼스 5.6·소넷 5.6의 요금, 데이터 보관, API 변화

기본 API 단가는 전작 5.5 세대와 같으며 **100만 토큰 문맥 창 전체**에 동일 단가(20만 토큰 초과 구간 포함)가 적용된다.[3][7] **오퍼스 5.6**은 **입력 100만 토큰당 4달러, 출력 20달러**, **소넷 5.6**은 **입력 2달러, 출력 10달러**다.[3] 비동기 **Batch API**는 입출력 모두 **50% 할인**을 제공한다.[3] 오퍼스 5.6 전용 **fast mode**는 최대 2.5배 속도로 **입력 8달러·출력 40달러**이며 구글 클라우드에서 먼저 지원된다(Batch API와 병용 불가).[1][3]

개발자 이전(마이그레이션) 시 유의할 변경점은 두 가지다. 첫째, `claude-sonnet-5-6` 마이그레이션 가이드에 따르면 추론(thinking) 비활성화가 불가능하고 기본 effort가 `high`에서 `medium`으로 낮아졌으며, 이전 턴 수정 시 기본값으로 오류가 반환되고 **추론 기록 보존(preserved thinking)** 접두 검사가 적용된다.[4][5] 둘째, **오퍼스 5.6**은 2026년 6월 9일 발효된 **Covered Model** 정책 대상이므로 모든 제공 플랫폼에서 프롬프트·출력이 안전 작업용으로 **30일간 보관**된다(기존에도 보관하던 소비자 웹·데스크톱·모바일 요금제는 변동 없음).[6]

## 클로드 오퍼스 5.6·소넷 5.6의 벤치마크와 성능

AI타임스(아티피셜 애널리시스 종합 지능 지수 **AAII v5.1**, 최고 추론 설정 인용) 보도에 따르면 **오퍼스 5.6**은 **65점**으로 1위에 올라 페이블 5.2(62점), GPT-6.3 아스트라(61점), 전작 오퍼스 5.5(55점)를 앞섰다.[7] **소넷 5.6**은 전작(52점) 대비 7점 오른 **59점**으로 구글 제미나이 4 네온과 동점을 기록했다.[7] 오퍼스 5.6은 코딩 에이전트 지수(60점, 제미나이 4 네온 59점), **FrontierPhysics**(24%→34%), **AA-옴니사이언스** 환각률(50%→31%)에서 개선을 보였으나 오토메이션벤치 1.5에서는 63%로 제미나이 4 네온(71%)에 못 미쳤다.[7]

앤트로픽 공식 표에서는 오퍼스 5.6이 **Terminal-Bench 4.1 73.0%**, **Terminal-Bench-Science 0.1 79.3%**(전작 58.7%, GPT-6.3 아스트라 78.9%)를 기록했다.[1][7] 앤트로픽은 Claude Code 기본 설정에서 오퍼스 5.6이 더 많은 도구를 문맥에 불러와 비용이 약 10% 늘어날 수 있으며, 비용에 민감할 경우 소넷 5.6의 `Low` effort가 전작보다 뛰어난 결과를 낮은 비용으로 낸다고 안내했다.[1] AI타임스는 외부 540쪽 문서 오류 탐지 평가에서 소넷 5.6이 94%(전작 65%)를 찾아냈다고 전했다.[7]

## 클로드 오퍼스 5.6·소넷 5.6의 보호조치와 미확인 사항

공동창립자 샘 맥캔들리시(Sam McCandlish)가 2026년 12월 18일 예고한 방침에 따라, 오퍼스 5.6부터 **대형언어모델(LLM) 사전학습(pretraining) 연구**가 차단되며 페이블 5.2 이후에는 LLM R&D 역량이 오퍼스 5.5 수준을 크게 넘지 않도록 학습 조정도 병행되었다.[8] 일반 코딩과 추천 시스템·사기 탐지 등 비(非) LLM 머신러닝은 차단 대상이 아니다.[8] 앤트로픽은 출시 공지에서 사이버보안·제한된 AI 연구·암호학 관련 일부 요청을 **이전 모델로 전환(redirect)**한다고 설명하며, 초기에는 보수적 기준으로 오탐이 생길 수 있음을 인정했다.[1]

2026년 12월 22일 점검 기준 Artificial Analysis 원문 기사 주소가 HTTP 404를 반환해 AAII v5.1 및 작업당 비용 주장은 AI타임스 보도 인용 기준이다.[7] 사전학습 제한 보호조치가 미세조정 등 경계 연구에서 일으키는 실제 오탐률과 앤트로픽 자체 플랫폼의 fast mode 제공 시점은 확인되지 않았다.[1][8]

## 자주 묻는 질문

### 클로드 오퍼스 5.6과 소넷 5.6은 언제 출시되었나요?

2026년 12월 21일 claude.ai, Claude Platform API, Claude Duet, AWS Bedrock에 동시 출시되었습니다. [1][2]

### API 토큰 단가는 얼마인가요?

전작 5.5와 동일한 단가로 100만 토큰 문맥 창 전체에 오퍼스 5.6 입력 $4·출력 $20, 소넷 5.6 입력 $2·출력 $10이 적용됩니다. Batch API 이용 시 입출력 모두 50% 할인됩니다. [3]

### claude.ai 무료 요금제에서는 어떤 모델을 쓰나요?

클로드 소넷 5.6이 claude.ai 무료(Free) 요금제의 새 기본 모델로 적용되었습니다. [1]

### 오퍼스 5.6은 API에서도 30일 데이터 보관 대상인가요?

네. 앤트로픽은 오퍼스 5.6을 Covered Model로 지정해 2026년 6월 9일 발효 정책에 따라 모든 제공 플랫폼에서 프롬프트와 출력을 30일간 보관합니다. [6]

### AI 연구 관련 보호조치는 일반 개발자도 막나요?

아닙니다. LLM 사전학습 연구, 일부 사이버보안·암호학 요청을 차단하거나 이전 모델로 전환할 뿐 일반 소프트웨어 개발과 추천·사기 탐지 같은 비 LLM 머신러닝은 겨냥하지 않습니다. [1][8]

## 인용 문장

- 앤트로픽은 2026년 12월 21일 클로드 오퍼스 5.6과 소넷 5.6을 자체 플랫폼·Claude Duet·AWS Bedrock에 동시 출시했다. [1][2]
- 표준 API 단가는 오퍼스 5.6 입력 $4/출력 $20, 소넷 5.6 입력 $2/출력 $10(100만 토큰 문맥 전체 동일)이며 Batch API는 50% 할인된다. [3]
- 오퍼스 5.6 fast mode는 최대 2.5배 속도로 입력 $8·출력 $40이며 구글 클라우드에서 먼저 제공된다. [1]
- AI타임스(AAII v5.1 인용) 보도에 따르면 오퍼스 5.6은 65점으로 1위, 소넷 5.6은 59점으로 제미나이 4 네온과 동점을 기록했다. [7]
- 클로드 오퍼스 5.6은 Covered Model로 지정되어 모든 플랫폼에서 프롬프트와 출력이 30일간 보관된다. [6]
- 오퍼스 5.6부터 LLM 사전학습 연구 차단 및 일부 사이버보안·암호학 요청의 이전 모델 전환 보호조치가 적용된다. [1][8]

## 연표

- 2026-06-09: 앤트로픽의 Covered Model 30일 데이터 보관 정책이 발효되었다. [6]
- 2026-12-18: 차기 오퍼스 모델부터 LLM 사전학습 연구를 차단하는 보호조치 확대 계획이 발표되었다. [8]
- 2026-12-21: 클로드 오퍼스 5.6과 소넷 5.6이 공식 출시되었다. [1][2]
- 2027-01-03: 대상 유료 요금제 연말 사용량 2배 프로모션 종료 예정일(4 p.m. PT). [1]

## 출처

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. 게시일 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (확인일 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. 게시일 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (확인일 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (확인일 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (확인일 2026-12-22; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (확인일 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (확인일 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). 게시일 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (확인일 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. 게시일 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (확인일 2026-12-22; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "클로드 오퍼스 5.6·소넷 5.6." 버전 cbbfe911, 2026-12-22. https://mimirwiki.com/ko/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/ko/wiki/claude-5-6](https://mimirwiki.com/ko/wiki/claude-5-6)
