---
title: "퍼플렉시티 컴퓨터"
subtitle: "웹 조사·파일 처리·앱 연동을 여러 단계로 실행하는 퍼플렉시티의 클라우드·로컬 AI 작업 에이전트 제품군"
canonical_url: https://mimirwiki.com/ko/wiki/perplexity-computer
language: ko
page_class: entity
revision_sha256: eae642698cc3063db7a69dcdd7112ce7e73f41000476d42ac8e3d6402d2dab79
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/perplexity-computer.md
  txt: https://mimirwiki.com/ko/wiki/perplexity-computer.txt
  json: https://mimirwiki.com/ko/wiki/perplexity-computer.json
  jsonld: https://mimirwiki.com/ko/wiki/perplexity-computer.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-computer
  ja: https://mimirwiki.com/ja/wiki/perplexity-computer
  zh: https://mimirwiki.com/zh/wiki/perplexity-computer
  es: https://mimirwiki.com/es/wiki/perplexity-computer
  de: https://mimirwiki.com/de/wiki/perplexity-computer
  fr: https://mimirwiki.com/fr/wiki/perplexity-computer
  pt: https://mimirwiki.com/pt/wiki/perplexity-computer
  ru: https://mimirwiki.com/ru/wiki/perplexity-computer
  it: https://mimirwiki.com/it/wiki/perplexity-computer
  hi: https://mimirwiki.com/hi/wiki/perplexity-computer
  ar: https://mimirwiki.com/ar/wiki/perplexity-computer
---

> Canonical page: [https://mimirwiki.com/ko/wiki/perplexity-computer](https://mimirwiki.com/ko/wiki/perplexity-computer)

# 퍼플렉시티 컴퓨터

> 엔비디아(NVIDIA)는 2026년 12월 자사 블로그에서 NVIDIA 가속 컴퓨팅과 Nemotron 오픈 모델 기반으로 구동되는 퍼플렉시티 컴퓨터의 사내 활용 사례를 공개하며 나흘 만에 수천 명의 직원이 가입했다고 밝혔다. 클라우드 제품이 데이터센터에서 다중 모델을 라우팅하는 반면, 포터블 컴퓨터(2026년 9월 14일 Windows 출시)는 기기 내 로컬 실행을 기본으로 하며 외부 웹 검색이나 15개 이상 클라우드 모델 호출 시 사용자 승인을 받는다.

퍼플렉시티 컴퓨터(Perplexity Computer)는 퍼플렉시티(Perplexity)가 웹 조사, 파일 작업, 외부 앱 연동을 여러 단계로 이어서 수행하도록 제공하는 AI 작업 에이전트 제품군이다. 클라우드 기반 실행과 Windows·Linux 기기에서 로컬 모델을 구동하는 포터블 컴퓨터(Portable Computer)로 구성된다.

**다른 이름:** Perplexity Computer, Portable Computer, 퍼플렉시티 포터블 컴퓨터

## 핵심 정보

- **개발사:** 퍼플렉시티(Perplexity) [1]
- **제품 구성:** 클라우드 Computer · 로컬 우선 Portable Computer [1]
- **로컬 지원 OS:** Windows(2026-09-14 출시) 및 Linux [2]
- **하드웨어 기반:** NVIDIA 클라우드 GPU, DGX Spark·RTX Spark·RTX (기준 2026-12-15) [5]
- **로컬 모델:** PPLX 27B·Qwen 27B 로컬 구동, Nemotron 연계 (기준 2026-12-15) [2]

## 기본 정보

- **제품군명:** 퍼플렉시티 컴퓨터 (Perplexity Computer) [1]
- **개발사:** Perplexity [1]
- **분류:** 다단계 AI 작업 에이전트 [1]
- **로컬 에디션:** Portable Computer (Windows · Linux) [2]
- **Windows 출시일:** 2026년 9월 14일 [3]
- **클라우드 연동:** 사용자 승인 후 15개 이상 클라우드 모델 라우팅 [2]
- **연산 파트너:** NVIDIA (Dynamo, FlashInfer, CuTeDSL, Nemotron) [5]

## 클라우드 퍼플렉시티 컴퓨터와 로컬 포터블 컴퓨터의 처리 방식 차이

퍼플렉시티 컴퓨터는 [퍼플렉시티](https://mimirwiki.com/ko/wiki/perplexity)의 검색 역량을 웹 조사·로컬 파일·앱 연동·예약 작업을 아우르는 다단계 에이전트로 확장한 제품군이다.[1][2] 데이터 처리 방식에 따라 클라우드형과 2026년 9월 14일 Windows 버전을 출시한 로컬 우선(local-first)형 **포터블 컴퓨터(Portable Computer)**로 나뉜다.[2][3][6]

| 구분 | 퍼플렉시티 컴퓨터 (클라우드) | 포터블 컴퓨터 (로컬 우선) | 출처 |
| --- | --- | --- | --- |
| 실행 환경 | NVIDIA GPU 기반 클라우드 (Dynamo·FlashInfer·CuTeDSL 최적화) | 지원 Windows·Linux 기기 (DGX Spark·RTX Spark·RTX GPU 등) | [2][5][6] |
| 모델 구동 | 클라우드 내 다중 모델 동시 라우팅 | 에이전트 하니스·오케스트레이터·PPLX 27B 또는 Qwen 27B 로컬 실행 | [2][5] |
| 데이터·외부 연결 | 기업용 접근 제어 기반 클라우드 처리 | 파일·작업을 기기에 유지, 외부 웹 검색이나 15+ 클라우드 모델 호출 시 승인 요청 | [2][5] |
| 반복 작업 | 클라우드 워크플로 조율 | 사용자 기기 내 정기 예약 작업 지원 | [2] |

## 엔비디아 사내 도입 사례와 가속 컴퓨팅 스택

엔비디아(NVIDIA)는 2026년 12월 공식 블로그를 통해 퍼플렉시티 컴퓨터가 NVIDIA 가속 컴퓨팅과 Nemotron 오픈 모델로 클라우드와 데스크톱을 연결하며, 엔비디아 내부에서도 현장 운영·경영 전략·규정 준수·업무 자동화에 도입돼 나흘 만에 수천 명의 직원이 가입했다고 밝혔다.[5]

엔비디아는 민감한 사내 데이터를 다루는 팀의 경우 DGX Spark와 RTX Spark에서 포터블 컴퓨터를 로컬로 실행해 한계 비용 없는 추론과 데이터 비공개성을 유지하면서도, 광범위한 조사가 필요할 때만 하이브리드 방식으로 클라우드 모델로 확장할 수 있다고 설명했다.[5][6]

## 모델 라우팅 및 스킬 마켓플레이스 업데이트

퍼플렉시티는 2026년 9월 21일 변경 기록을 통해 Effort Mode, GPT-6 Astra 지원, Skills Marketplace를 추가했다.[4] 포터블 컴퓨터에서는 Slack 요약 게시나 최신 웹 검색처럼 데이터가 기기 밖으로 나가는 단계마다 로컬 오케스트레이터가 사용자에게 허용(Allow)·거부(Deny) 승인을 요청하고 결과를 로컬 실행 기록에 되돌려 저장한다.[2]

## 퍼플렉시티 컴퓨터 확인 범위와 미확인 사항

이 문서는 퍼플렉시티 공식 제품 페이지·블로그·변경 기록과 엔비디아의 2026년 9월·12월 공식 기업 블로그에 근거해 작성했다.[1][2][3][4][5][6]

2026년 12월 15일 기준 엔비디아 사내 생산성 향상 사례의 제3자 독립 재현, 요금제·계정별 세부 제공 조건, 그리고 개별 소비자 GPU 사양별 로컬 실행 성능 측정치는 확인되지 않았다.[2][5]

## 자주 묻는 질문

### 클라우드 Computer와 기기에서 돌리는 Portable Computer는 데이터 처리가 어떻게 다른가요?

클라우드 Computer는 NVIDIA GPU 기반 퍼플렉시티 서버에서 다중 모델을 실행하는 반면, Portable Computer는 Windows·Linux 기기에서 로컬 27B 모델과 오케스트레이터를 직접 구동하며 외부 웹 검색이나 클라우드 모델 호출 전마다 사용자 승인을 요구합니다. [2][5]

### Portable Computer는 어떤 운영체제와 로컬 모델을 지원하나요?

Windows(2026년 9월 14일 출시)와 Linux를 지원하며, 기기 내에서 PPLX 27B 또는 Qwen 27B 모델(및 Nemotron 연계)을 실행하고 필요 시 15개 이상 클라우드 모델로 에스컬레이션할 수 있습니다. [2][3][6]

### 엔비디아는 퍼플렉시티 컴퓨터를 사내에서 어떻게 활용하고 있나요?

엔비디아 공식 블로그에 따르면 현장 운영·전략·컴플라이언스·자동화 업무에 사내 도입해 나흘 만에 수천 명이 가입했으며, 클라우드 GPU와 로컬 DGX Spark·RTX Spark 환경에서 병행 운영하고 있습니다. [5]

### Portable Computer가 외부 앱이나 웹에 임의로 데이터를 전송하나요?

공식 안내에 따르면 로컬 실행이 기본이며, Slack 전송이나 외부 웹 검색처럼 기기 밖으로 나가는 단계가 있을 때마다 사용자가 허용 또는 거부를 선택하는 승인 절차를 거칩니다. [2]

## 인용 문장

- 퍼플렉시티 컴퓨터는 클라우드 기반 다단계 작업 에이전트와 로컬 우선 실행형 포터블 컴퓨터(Portable Computer)로 구성된 제품군이다. [1][2]
- 포터블 컴퓨터는 2026년 9월 14일 Windows 출시와 함께 Linux를 지원하며, 기기 내 27B급 모델 실행과 승인 기반 15+ 클라우드 모델 연계를 제공한다. [2][3][6]
- 엔비디아는 2026년 12월 블로그에서 퍼플렉시티 컴퓨터가 NVIDIA 가속 컴퓨팅과 Nemotron 오픈 모델 기반으로 동작하며 사내 도입 나흘 만에 수천 명이 가입했다고 밝혔다. [5]
- 퍼플렉시티는 2026년 9월 21일 변경 기록에서 Effort Mode, GPT-6 Astra 지원 및 Skills Marketplace를 공개했다. [4]

## 연표

- 2026-09-14: 퍼플렉시티와 엔비디아가 NVIDIA RTX 기반 Windows용 Portable Computer 출시를 발표한다. [3][6]
- 2026-09-21: 퍼플렉시티가 변경 기록에 Effort Mode, GPT-6 Astra, Skills Marketplace를 공개한다. [4]
- 2026-12-08: 엔비디아가 퍼플렉시티 컴퓨터의 NVIDIA 가속 컴퓨팅 스택과 사내 활용 사례를 공식 블로그에 공개한다. [5]

## 출처

1. Perplexity Computer: The AI agent that handles any task. Perplexity. https://www.perplexity.ai/hub/products/computer (확인일 2026-12-15; tier 3: official site)
2. Portable Computer: Local-First AI. Perplexity. https://www.perplexity.ai/en-GB/hub/products/portable-computer (확인일 2026-12-15; tier 3: official site)
3. Portable Computer for Windows is here. Perplexity. 게시일 2026-09-14. https://www.perplexity.ai/en-GB/hub/blog/portable-computer-for-windows-is-here (확인일 2026-12-15; tier 3: official site)
4. Effort Mode, GPT-6 Astra & Skills Marketplace. Perplexity. 게시일 2026-09-21. https://www.perplexity.ai/changelog/effort-mode-gpt-6-astra-and-skills-marketplace (확인일 2026-12-15; tier 3: official site)
5. Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA. NVIDIA Blog. 게시일 2026-12-08. https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/ (확인일 2026-12-15; tier 3: official site)
6. Perplexity Portable Computer Is Now Available on Windows, Powered by NVIDIA RTX. NVIDIA Blog. 게시일 2026-09-14. https://blogs.nvidia.com/blog/local-ai-perplexity-windows-pcs/ (확인일 2026-12-15; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "퍼플렉시티 컴퓨터." 버전 eae64269, 2026-12-15. https://mimirwiki.com/ko/wiki/perplexity-computer
---

Canonical page: [https://mimirwiki.com/ko/wiki/perplexity-computer](https://mimirwiki.com/ko/wiki/perplexity-computer)
