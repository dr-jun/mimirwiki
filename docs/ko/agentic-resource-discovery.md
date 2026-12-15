---
title: "에이전틱 리소스 디스커버리 (ARD)"
subtitle: "AI 클라이언트가 실행 전 외부 도구·스킬·MCP 서버·에이전트를 검색하고 연결 정보를 찾는 공개 분산 검색 규격"
canonical_url: https://mimirwiki.com/ko/wiki/agentic-resource-discovery
language: ko
page_class: concept
revision_sha256: 9e96d1d7526efd1b6e0b95c9308c81647a4c3d77d015cb21b4cbdf9ea60427fb
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/agentic-resource-discovery.md
  txt: https://mimirwiki.com/ko/wiki/agentic-resource-discovery.txt
  json: https://mimirwiki.com/ko/wiki/agentic-resource-discovery.json
  jsonld: https://mimirwiki.com/ko/wiki/agentic-resource-discovery.jsonld
translations:
  en: https://mimirwiki.com/wiki/agentic-resource-discovery
  ja: https://mimirwiki.com/ja/wiki/agentic-resource-discovery
  zh: https://mimirwiki.com/zh/wiki/agentic-resource-discovery
  es: https://mimirwiki.com/es/wiki/agentic-resource-discovery
  de: https://mimirwiki.com/de/wiki/agentic-resource-discovery
  fr: https://mimirwiki.com/fr/wiki/agentic-resource-discovery
  pt: https://mimirwiki.com/pt/wiki/agentic-resource-discovery
  ru: https://mimirwiki.com/ru/wiki/agentic-resource-discovery
  it: https://mimirwiki.com/it/wiki/agentic-resource-discovery
  hi: https://mimirwiki.com/hi/wiki/agentic-resource-discovery
  ar: https://mimirwiki.com/ar/wiki/agentic-resource-discovery
---

> Canonical page: [https://mimirwiki.com/ko/wiki/agentic-resource-discovery](https://mimirwiki.com/ko/wiki/agentic-resource-discovery)

# 에이전틱 리소스 디스커버리 (ARD)

> 2026년 8월 26일 제안서 v0.91(구글·허깅페이스 및 R.V. 구하 공동 작성)로 공개된 ARD는 AI Catalog(/.well-known/ai-catalog.json)를 기반으로 /.well-known/ard.json 매니페스트와 POST /search 질의를 정의한다. 2026년 12월 14일 구글 개발자 블로그는 SAP Agent Gateway(정식 출시), AWS, 마이크로소프트·깃허브, 시스코, 스노우플레이크, 허깅페이스, 구글의 생태계 협력과 MIT 미디어랩·시스코 아웃시프트·구글 공동 연구를 소개했다.

에이전틱 리소스 디스커버리(Agentic Resource Discovery, ARD)는 AI 클라이언트가 작업을 수행하기 전에 외부 에이전트·MCP 서버·스킬·플러그인·API 등의 설명과 연결 정보를 검색 서비스에서 찾을 수 있게 하는 공개 검색 규격이다. 실행 전 단계만 담당하며 AI Catalog 목록 형식 위에서 동작한다.

**다른 이름:** Agentic Resource Discovery, ARD, 에이전트 자원 검색 규격

## 핵심 정보

- **규격 버전:** v0.91 제안서 (2026년 8월 26일) (기준 2026-12-15) [3]
- **표준 경로:** /.well-known/ard.json 및 /.well-known/ai-catalog.json [1]
- **색인 자원 유형:** 에이전트 플러그인, 스킬, MCP 서버, A2A 에이전트 [1]
- **IETF 초안 지위:** 개인 제출 Internet-Draft (2026-10-30, RFC 아님) (기준 2026-12-15) [6]
- **생태계 참여 언급:** SAP, AWS, MS·GitHub, 시스코, 스노우플레이크, HF, 구글 (기준 2026-12-15) [1]

## 기본 정보

- **규격명:** 에이전틱 리소스 디스커버리 (ARD) [2]
- **약칭:** ARD [2]
- **제안 버전:** v0.91 (2026년 8월 26일) [3]
- **v0.91 작성자:** Junjie Bu(구글), R.V. Guha, Shaun Smith(HF) [3]
- **기반 목록 규격:** AI Catalog (ai-catalog.io) [4]
- **기술 형식:** JSON-LD 노드 및 네임스페이스 [3]
- **IETF 문서:** draft-jimenez-dawn-ard-initial-contact-00 [6]
- **역할 범위:** 호출 전 검색 전용 (실행 런타임 아님) [2]

## 에이전틱 리소스 디스커버리 목적과 AI Catalog의 관계

에이전틱 리소스 디스커버리(ARD)는 AI 클라이언트가 검색 서비스(finder)에 특정 작업에 쓸 수 있는 외부 기능이 무엇인지 묻고 일치하는 자원 목록을 받는 공개 프로토콜이다.[2][3] ARD는 호출 이전 단계만 다루며 MCP·A2A·스킬 같은 실행 런타임을 대체하지 않는다. 클라이언트가 적합한 자원을 찾고 나면 실제 실행은 해당 자원의 고유 연결 방식과 접근권한을 따른다.[1][2]

ARD는 함께 공개된 AI Catalog 규격 위에서 동작한다. 발행자가 `/.well-known/ai-catalog.json`에 기계가 읽을 수 있는 자원 목록을 게시하면, ARD는 검색용 매니페스트(`/.well-known/ard.json`), 런타임 `POST /search` 질의, JSON-LD 기반의 분산 검색기 간 연계(federated referrals)를 담당한다.[1][3][4][5]

## 에이전틱 리소스 디스커버리가 색인하는 4대 자원 유형

구글 개발자 블로그의 2026년 12월 14일 안내에 따르면 AI Catalog와 ARD 검색기는 현재 네 가지 핵심 자원 유형을 색인해 클라이언트가 필요한 기능만 점진적으로 불러올 수 있게 한다.[1]

| 자원 유형 | 구성 및 명세 형식 | ARD 검색·연결 방식 | 출처 |
| --- | --- | --- | --- |
| 에이전트 플러그인 | 필수 `plugin.json`과 선택적 `skills/`, `mcp.json` | 실행 전 패키지 묶음 검색용 색인 | [1] |
| 에이전트 스킬 | `SKILL.md` 지침 및 다중 파일 번들 | `representativeQueries` 기반 순위화로 필요한 스킬만 점진적 로드 | [1] |
| MCP 클라이언트·서버 | MCP Server Card | `POST /search`로 원격 전송 엔드포인트와 프로토콜 버전 확인 | [1] |
| A2A 에이전트 | Agent Card, `urn:air:<publisher>:...`, 서명 신뢰 매니페스트 | 검증 가능한 발행자 신원과 에이전트 기능 연결 | [1] |

## 에이전틱 리소스 디스커버리 생태계 동향과 IETF 초안 지위

2026년 12월 14일 구글 개발자 블로그는 SAP(정식 출시된 SAP Agent Gateway에 AI Catalog·ARD 통합), AWS, 마이크로소프트·깃허브, 시스코, 스노우플레이크, 허깅페이스, 구글이 개방형 에이전트 검색에 보조를 맞추고 있다고 소개했으며, ARD 작업그룹은 참조 구현 목록을 공개하고 있다.[1][7] 또한 MIT 미디어랩(Project NANDA), 시스코 아웃시프트(AGNTCY), 구글의 공동 연구가 기업 카탈로그와 독립 개발자를 암호학적 신뢰로 연결하는 방안을 제시했다고 밝혔다.[1]

한편 초기 접촉 방식을 다룬 IETF 문서 `draft-jimenez-dawn-ard-initial-contact-00`(Jaime Jimenez·Junjie Bu·Jari Arkko 작성, 2026년 10월 30일 갱신)은 IETF Datatracker에 등록돼 있으나, 개인 제출 Internet-Draft 단계이며 RFC 스트림이나 IETF 공식 승인·표준 지위는 없다.[6]

## 에이전틱 리소스 디스커버리 표준화 단계와 미확인 사항

2026년 12월 15일 기준 ARD v0.91은 제안(Proposal) 문서이며 IETF 제출본 역시 최종 RFC나 워킹그룹 채택 의결을 거치지 않은 개인 제출 초안이다.[3][6]

언급된 AWS·마이크로소프트·깃허브·시스코·스노우플레이크 등 각 플랫폼 간의 실제 호환성, 현장 보급률, 업체별 지원 기능 범위는 개별 벤더 기준의 추가 검증이 필요하다.[1][7]

## 자주 묻는 질문

### ARD는 MCP나 A2A 프로토콜을 대체하는 규격인가요?

아닙니다. ARD는 호출 전 단계에서 필요한 도구·에이전트를 찾는 검색 규격이며, 찾은 자원을 실제로 호출할 때는 MCP·A2A·API 등 각 자원의 고유 프로토콜과 접근권한을 그대로 사용합니다. [1][2]

### ARD와 AI Catalog는 각각 어떤 역할을 맡나요?

AI Catalog는 발행자가 /.well-known/ai-catalog.json에 자원 목록을 게시하는 형식이고, ARD는 그 위에서 /.well-known/ard.json 매니페스트, POST /search 질의, 분산 검색기 간 연계를 정의합니다. [1][4][5]

### ARD는 공식 IETF RFC 표준으로 확정됐나요?

아닙니다. 2026년 12월 15일 기준 draft-jimenez-dawn-ard-initial-contact-00은 IETF 공식 승인이 없는 개인 제출 Internet-Draft이며, ARD v0.91 역시 제안서 단계입니다. [3][6]

### 2026년 12월 기준 어떤 기업·기관이 ARD 생태계에 언급됐나요?

2026년 12월 14일 구글 개발자 블로그는 정식 출시된 SAP Agent Gateway 통합과 함께 AWS, 마이크로소프트·깃허브, 시스코, 스노우플레이크, 허깅페이스, 구글의 움직임 및 MIT 미디어랩·시스코 아웃시프트·구글 공동 연구를 소개했습니다. [1]

## 인용 문장

- 에이전틱 리소스 디스커버리(ARD)는 AI 클라이언트가 호출 전 외부 도구·스킬·MCP 서버·에이전트를 찾도록 JSON-LD로 정의된 공개 검색 규격(v0.91 제안서, 2026-08-26)이다. [2][3]
- ARD는 AI Catalog(/.well-known/ai-catalog.json) 위에서 /.well-known/ard.json 매니페스트, POST /search 질의, 분산 검색기 연계를 제공한다. [1][4][5]
- 2026년 12월 14일 구글 개발자 블로그는 SAP Agent Gateway 정식 통합을 포함해 AWS, 마이크로소프트·깃허브, 시스코, 스노우플레이크, 허깅페이스, 구글의 개방형 검색 정렬을 소개했다. [1]
- MIT 미디어랩(Project NANDA), 시스코 아웃시프트(AGNTCY), 구글의 공동 연구는 기업 카탈로그와 독립 개발자를 암호학적 신뢰로 연결하는 방식을 제시했다. [1]
- IETF의 draft-jimenez-dawn-ard-initial-contact-00(2026-10-30 갱신)은 개인 제출 Internet-Draft이며 IETF 공식 승인이나 RFC 지위가 없다. [6]

## 연표

- 2026-08-26: JSON-LD와 네임스페이스 기반 분산 검색 기술 계층을 정리한 ARD 규격 제안서 v0.91이 공개된다. [3]
- 2026-10-30: ARD 초기 접촉 방식을 다룬 개인 제출 IETF Internet-Draft(draft-jimenez-dawn-ard-initial-contact-00)가 갱신된다. [6]
- 2026-12-14: 구글 개발자 블로그가 SAP Agent Gateway 정식 통합, 주요 클라우드·플랫폼 생태계 협력, MIT 미디어랩·시스코 아웃시프트 공동 연구를 발표한다. [1]

## 출처

1. Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog. Google Developers Blog. 게시일 2026-12-14. https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/ (확인일 2026-12-15; tier 3: official site)
2. Agentic Resource Discovery Specification. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ (확인일 2026-12-15; tier 3: official site)
3. ARD Specification v0.91 (Proposal). AgenticResourceDiscovery.org. 게시일 2026-08-26. https://agenticresourcediscovery.org/spec/ (확인일 2026-12-15; tier 3: official site)
4. AI Catalog. AI Catalog. https://ai-catalog.io/ (확인일 2026-12-15; tier 3: official site)
5. AI Catalog Specification. AI Catalog. https://ai-catalog.io/specification/ (확인일 2026-12-15; tier 3: official site)
6. draft-jimenez-dawn-ard-initial-contact-00 - Agent Resource Discovery (ARD): Initial Contact. IETF Datatracker. 게시일 2026-10-30. https://datatracker.ietf.org/doc/draft-jimenez-dawn-ard-initial-contact/ (확인일 2026-12-15; tier 2: academic or news)
7. Reference Implementations. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ref_implementations/ (확인일 2026-12-15; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "에이전틱 리소스 디스커버리 (ARD)." 버전 9e96d1d7, 2026-12-15. https://mimirwiki.com/ko/wiki/agentic-resource-discovery
---

Canonical page: [https://mimirwiki.com/ko/wiki/agentic-resource-discovery](https://mimirwiki.com/ko/wiki/agentic-resource-discovery)
