---
title: "아마존 쇼핑 MCP (Amazon Shopping MCP)"
subtitle: "외부 AI 에이전트 인스팅트 추천과 알렉사 포 쇼핑 결제를 잇는 커머스 연동 규격"
canonical_url: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
language: ko
page_class: entity
revision_sha256: ebd0fe42581a29758cb5ef3ca259629e437314b04b3c8e645f4252ccb84c42aa
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp.md
  txt: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp.txt
  json: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp.json
  jsonld: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-shopping-mcp
  ja: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
  zh: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
  es: https://mimirwiki.com/es/wiki/amazon-shopping-mcp
  de: https://mimirwiki.com/de/wiki/amazon-shopping-mcp
  fr: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
  pt: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
  ru: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
  it: https://mimirwiki.com/it/wiki/amazon-shopping-mcp
  hi: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
  ar: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
---

> Canonical page: [https://mimirwiki.com/ko/wiki/amazon-shopping-mcp](https://mimirwiki.com/ko/wiki/amazon-shopping-mcp)

# 아마존 쇼핑 MCP (Amazon Shopping MCP)

> 미국 내 모든 인스팅트 사용자가 iMessage와 RCS에서 별도 아마존 계정 연동 없이 수억 개 상품 중 맞춤 추천을 받을 수 있다. 다만 인스팅트 안에서 직접 결제할 수는 없으며, 제공된 링크로 아마존 앱·웹의 알렉사 포 쇼핑으로 이동해 상세 확인과 결제를 마쳐야 한다. 테크크런치는 이 방식이 2026년 9월 메타의 Muse 에이전트를 차단한 행보와 대비된다고 짚었다.

아마존 쇼핑 MCP(Shopping Model Context Protocol)는 2026년 12월 21일 아마존이 공개한 에이전트 간 커머스 연동 방식으로, 외부 AI 비서(첫 파트너: 인스팅트)가 알렉사 포 쇼핑을 통해 맞춤형 상품 추천을 받아오되 계정 로그인과 최종 결제는 아마존 내부에서 처리하게 한다.

**다른 이름:** Amazon Shopping MCP, Alexa for Shopping MCP, 인스팅트 아마존 연동

## 핵심 정보

- **출시일:** 2026년 12월 21일 (미국 한정) [1]
- **첫 협력사:** 인스팅트(iMessage·RCS) [1]
- **연동 규격:** 아마존 쇼핑 MCP [1]
- **계정 필요 여부:** 추천 불필요 / 결제 시 로그인 필수 [1]
- **결제 창구:** 알렉사 포 쇼핑(아마존 앱·웹) [2]

## 기본 정보

- **명칭:** 아마존 쇼핑 MCP (Shopping MCP) [1]
- **운영사:** 아마존 (AI Commerce) [1]
- **첫 외부 에이전트:** 인스팅트(창업자 Noah Shinn) [1]
- **발표일:** 2026-12-21 [1]
- **이용 채널:** 미국 iMessage·RCS [1]
- **상품 범위:** 아마존 수억 개 상품 카탈로그 [1]
- **결제 연결:** Alexa for Shopping(앱·웹) [2]
- **기반 표준:** Model Context Protocol (MCP) [6]

## 아마존 쇼핑 MCP의 개요와 인스팅트 협력

**아마존**은 **2026년 12월 21일** 개인용 AI 비서 **인스팅트**(Instinct, 창업자 **Noah Shinn**)와의 제휴를 발표하며 **아마존 쇼핑 모델 컨텍스트 프로토콜(Shopping MCP)**을 통해 외부 AI 에이전트에 상품 추천 연동을 처음 열었다.[1][2][3] **MCP**는 AI 모델과 외부 도구·데이터 소스를 연결하는 개방형 표준(`modelcontextprotocol`, `2025-11-25` 명세 등)이다.[6][7][8]

아마존 AI 커머스 부사장 Ed Banti는 **미국 인스팅트 사용자**가 **iMessage·RCS** 대화에서 **알렉사 포 쇼핑(Alexa for Shopping)**을 통해 수억 개 상품 중 맞춤형 추천을 받을 수 있다고 설명했다.[1][5]

## 아마존 쇼핑 MCP 작동 구조와 결제 분리

아마존 쇼핑 MCP는 **상품 탐색**과 **결제**를 명확히 분리한다.[1][2]

| 단계 | 담당 플랫폼 | 계정 필요 여부 |
| --- | --- | --- |
| 탐색·조건 추천 | 인스팅트 (iMessage·RCS) | 설정·아마존 로그인 불필요 |
| 상세 비교·장바구니 | 알렉사 포 쇼핑 (아마존 앱·웹) | 구매 전 선택 |
| 최종 결제 | 아마존 앱·웹 | 아마존 로그인 필수 |

예컨대 마라톤 러닝화 탐색이나 우편번호 기준 애플파이 재료 추천 시 인스팅트가 사용자의 선호를 기억해 후보를 추린 뒤, **전환 링크**를 눌러 아마존 앱·웹의 **알렉사 포 쇼핑**에서 관련 상품 확인과 안전한 결제를 이어가도록 설계되었다.[1][3]

## 아마존 쇼핑 MCP의 전략적 배경

테크크런치와 TNW는 이 방식을 결제 통제권과 수수료를 내주지 않고 잠재 고객을 유입시키는 전략적 절충으로 분석했다.[2][3] 테크크런치는 메타가 자사 에이전트 **Muse**의 거래 수수료 징수 가능성을 언급한 뒤 아마존이 **2026년 9월** Muse를 자사 플랫폼에서 차단했다고 비교했다.[2][3] 아마존과 인스팅트 간 계약의 재무 조건은 공개되지 않았다.[2]

## 아마존 쇼핑 MCP 관련 미확인 사항

2026년 12월 22일 기준 인스팅트와의 **수수료·수익배분 조건**, 아마존 독자 쇼핑 MCP 엔드포인트의 **기술 API·스키마 명세**, 미국 외 **해외 출시 일정**, 다른 외부 AI 에이전트로의 **개방 확대 시점**은 확인된 출처에 공개되지 않았다.[1][2]

## 자주 묻는 질문

### 아마존 쇼핑 MCP란 무엇인가요?

모델 컨텍스트 프로토콜(MCP) 개념을 활용해 외부 AI 비서(인스팅트 등)가 알렉사 포 쇼핑에서 맞춤형 아마존 상품 추천을 받아오는 에이전트 간 연동 방식입니다. [1][3]

### 인스팅트 안에서 바로 결제까지 가능한가요?

아닙니다. 인스팅트는 탐색과 추천만 담당하고, 구매는 링크를 통해 아마존 앱·웹의 알렉사 포 쇼핑으로 이동해 마쳐야 합니다. [1][2]

### 추천을 받으려면 아마존 계정을 연결해야 하나요?

iMessage·RCS에서 추천을 받을 때는 계정 연결이나 설정이 필요 없습니다. 다만 최종 결제 시에는 아마존 계정에 로그인해야 합니다. [1][2]

### 메타의 Muse를 차단했던 사례와는 무엇이 다른가요?

테크크런치에 따르면 아마존은 거래 수수료 우려가 거론된 메타의 Muse를 2026년 9월 차단했지만, 인스팅트는 결제를 아마존 내부로 넘기는 구조를 채택했습니다. [2][3]

### 어느 지역에서 사용할 수 있나요?

2026년 12월 21일 출시 기준 미국 내 모든 인스팅트 사용자(iMessage·RCS)에게 제공됩니다. [1][5]

## 인용 문장

- 아마존은 2026년 12월 21일 쇼핑 MCP를 통해 인스팅트와 에이전트 간 쇼핑 추천 제휴를 발표했다. [1][3]
- 미국 인스팅트 사용자는 iMessage·RCS에서 아마존 계정 연동 없이 맞춤형 상품 추천을 받을 수 있다. [1][5]
- 최종 결제는 인스팅트가 아닌 아마존 앱·웹의 알렉사 포 쇼핑으로 이동해 진행한다. [1][2]
- 아마존과 인스팅트 간 계약의 재무 조건은 공개되지 않았다. [2]
- 아마존은 앞서 2026년 9월 메타의 Muse 쇼핑 에이전트를 자사 플랫폼에서 차단했다. [2][3]

## 연표

- 2026-09: 아마존, 메타의 쇼핑 에이전트 Muse 차단. [2]
- 2026-12-21: 아마존·인스팅트, 쇼핑 MCP 기반 미국 iMessage·RCS 추천 연동 출시. [1][2]

## 출처

1. Amazon and Instinct partner to make AI shopping easier. About Amazon. 게시일 2026-12-21. https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping (확인일 2026-12-22; tier 3: official site)
2. AI agent Instinct now lets you browse Amazon, but you'll need to use Alexa to check out. TechCrunch. 게시일 2026-12-21. https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/ (확인일 2026-12-22; tier 2: academic or news)
3. Instinct partners with Amazon for AI shopping via Alexa for Shopping. The Next Web (TNW). 게시일 2026-12-21. https://thenextweb.com/news/instinct-amazon-ai-agent-shopping-alexa-for-shopping (확인일 2026-12-22; tier 2: academic or news)
4. Amazon Brings Shopping Recommendations to Instinct's US Users. Unite.AI. https://www.unite.ai/amazon-brings-shopping-recommendations-to-instincts-us-users/ (확인일 2026-12-22; tier 2: academic or news)
5. 아마존, 외부 AI 에이전트에 문 열었다...인스팅트와 첫 협력. DigitalToday (디지털투데이). 게시일 2026-12-22. https://www.digitaltoday.co.kr/news/articleView.html?idxno=724353 (확인일 2026-12-22; tier 2: academic or news)
6. Specification (2025-11-25) | Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/specification/2025-11-25 (확인일 2026-12-22; tier 2: academic or news)
7. What is the Model Context Protocol (MCP)?. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro (확인일 2026-12-22; tier 2: academic or news)
8. Model Context Protocol | GitHub. Model Context Protocol (GitHub). https://github.com/modelcontextprotocol (확인일 2026-12-22; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "아마존 쇼핑 MCP (Amazon Shopping MCP)." 버전 ebd0fe42, 2026-12-22. https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
---

Canonical page: [https://mimirwiki.com/ko/wiki/amazon-shopping-mcp](https://mimirwiki.com/ko/wiki/amazon-shopping-mcp)
