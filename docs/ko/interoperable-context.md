---
title: "상호운용 가능한 AI 에이전트 맥락 (Interoperable Context)"
subtitle: "서로 다른 AI 에이전트가 공통 형식·프로토콜로 지식베이스와 업무 지침을 재사용하는 개념 및 4개사 공동 구상"
canonical_url: https://mimirwiki.com/ko/wiki/interoperable-context
language: ko
page_class: concept
revision_sha256: 28134ac1b0b527ead0d0b31172fecfe7173ad1aeb1d8f357ddc808ad3ae7926f
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/interoperable-context.md
  txt: https://mimirwiki.com/ko/wiki/interoperable-context.txt
  json: https://mimirwiki.com/ko/wiki/interoperable-context.json
  jsonld: https://mimirwiki.com/ko/wiki/interoperable-context.jsonld
translations:
  en: https://mimirwiki.com/wiki/interoperable-context
  ja: https://mimirwiki.com/ja/wiki/interoperable-context
  zh: https://mimirwiki.com/zh/wiki/interoperable-context
  es: https://mimirwiki.com/es/wiki/interoperable-context
  de: https://mimirwiki.com/de/wiki/interoperable-context
  fr: https://mimirwiki.com/fr/wiki/interoperable-context
  pt: https://mimirwiki.com/pt/wiki/interoperable-context
  ru: https://mimirwiki.com/ru/wiki/interoperable-context
  it: https://mimirwiki.com/it/wiki/interoperable-context
  hi: https://mimirwiki.com/hi/wiki/interoperable-context
  ar: https://mimirwiki.com/ar/wiki/interoperable-context
---

> Canonical page: [https://mimirwiki.com/ko/wiki/interoperable-context](https://mimirwiki.com/ko/wiki/interoperable-context)

# 상호운용 가능한 AI 에이전트 맥락 (Interoperable Context)

> 상호운용 가능한 AI 에이전트 맥락(Interoperable Context)은 여러 AI 도구 사이에서 지식베이스, 업무 지침, 스킬, 문서를 옮겨 재사용하도록 하는 개념이자 2026년 12월 7일 OpenAI·Notion·Microsoft·NVIDIA가 발표한 공동 구상이다. MCP, AGENTS.md, Agent Skills, Agent Plugins를 기존 기반으로 삼으며 대화 이력·개인 기억·독점 모델 정보는 비공개 경계로 구분한다.

상호운용 가능한 AI 에이전트 맥락(Interoperable Context)은 서로 다른 인공지능 에이전트와 도구가 공통 형식 및 프로토콜을 통해 지식베이스, 업무 지침, 스킬, 플러그인과 문서를 재사용할 수 있게 하는 접근 방식이다. 2026년 12월 7일 OpenAI, Notion, Microsoft, NVIDIA는 기존 규격 지원 확대와 공동 표준 개발을 약속하는 공개 서한을 발표했다.

**다른 이름:** Interoperable Context, 상호운용 가능한 맥락, AI 에이전트 맥락 상호운용성

## 핵심 정보

- **공동 서한 발표일:** 2026-12-07 [1]
- **초기 참여 기업:** OpenAI, Notion, Microsoft, NVIDIA [1]
- **언급된 기존 규격:** MCP, AGENTS.md, Agent Skills, Agent Plugins [1]
- **비공개 경계 대상:** 대화 이력, 개인 기억, 내부 상태, 독점 모델 정보 [1]

## 기본 정보

- **개념·구상명:** Interoperable Context [1]
- **공개 서한 기준일:** 2026-12-07 [1]
- **참여 기업:** OpenAI, Notion, Microsoft, NVIDIA [1]
- **이식 대상 예시:** 지식베이스, 업무 지침, 스킬, 플러그인, 문서 [1]
- **기존 기반 규격:** MCP, AGENTS.md, Agent Skills, Agent Plugins [1]
- **별도 통신 규격:** A2A (에이전트 간 직접 통신 프로토콜) [4]
- **공식 서한 주소:** interoperable-context.org/letter [1]

## 상호운용 가능한 AI 에이전트 맥락의 개념과 공동 서한

상호운용 가능한 AI 에이전트 맥락(Interoperable Context)은 사용자와 조직이 축적한 업무 맥락을 공통 형식과 프로토콜로 열어 두어, 특정 벤더에 종속되지 않고 여러 AI 에이전트에서 같은 맥락을 재사용하도록 하는 개념이다.[1] 2026년 12월 7일 OpenAI, Notion, Microsoft, NVIDIA는 `interoperable-context.org`에 공개 서한을 게재해 기존 상호운용 규격의 채택과 확장을 추진하고, 부족한 영역의 새 표준을 함께 개발하며 업계 다른 기업들의 동참을 초대했다.[1]

서한은 AI 에이전트가 업무와 일상의 주요 진입점이 됨에 따라 개인과 조직이 새 도구를 도입할 때마다 업무 지침, 스킬, 문서를 처음부터 다시 만들지 않고 자신이 통제하는 맥락을 원하는 에이전트와 자유롭게 결합할 수 있어야 한다고 강조했다.[1]

## 상호운용 가능한 AI 에이전트 맥락의 이식 범위와 비공개 경계

공동 서한이 제시한 상호운용 가능한 맥락의 구체적 사례는 여러 에이전트가 함께 참조하는 단일 지식베이스, 한 곳에서 관리해 여러 에이전트에 재사용하는 플러그인·스킬·업무 지침, 그리고 한 에이전트가 생성해 다른 에이전트가 이어서 활용하는 문서와 산출물이다.[1]

동시에 서한은 모든 데이터가 상호운용될 필요는 없다고 명시했다.[1] 사용자와 플랫폼은 대화 이력(conversation histories), 개인 기억(memories), 개인화 정보 및 에이전트 내부 상태가 해당 호스트 플랫폼 내부에 비공개로 유지되길 기대할 수 있으며, 모델 제공자 역시 독점 모델 및 시스템 정보를 보호할 필요가 있다고 경계를 설정했다.[1]

## 상호운용 가능한 AI 에이전트 맥락과 기존 에이전트 규격의 관계

공동 서한은 맥락 재사용의 기존 기반으로 모델 컨텍스트 프로토콜(Model Context Protocol, MCP), AGENTS.md, Agent Skills, Agent Plugins 네 가지를 열거했다.[1] MCP(2026-07-28 규격판)는 대규모 언어 모델(LLM) 애플리케이션과 외부 도구·프롬프트·데이터 리소스를 연결하는 개방형 프로토콜이다.[5] AGENTS.md는 GitHub에서 관리되며 6만 개 이상의 오픈소스 프로젝트에서 사용되는 코딩 에이전트용 저장소 지침 파일 형식이고, Agent Skills는 재사용 가능한 작업 지침과 리소스를 패키징하는 형식이다.[2][3][6]

한편 에이전트 간 통신 규격인 A2A(Agent2Agent) 프로토콜은 정적 맥락 공유 파일이 아니라 서로 다른 에이전트 애플리케이션이 직접 통신하고 작업을 주고받는 별도의 개방형 표준으로, MCP의 도구·데이터 연결을 보완한다.[4]

## 상호운용 가능한 AI 에이전트 맥락의 미확인 사항

2026년 12월 8일 기준 공개된 자료는 4개사의 원칙과 협력 의사를 담은 공동 서한 단계이다.[1] 신규 표준의 기술 규격 문서, 거버넌스 체계, 실제 적용 시점 및 플랫폼 간 이식 가능한 구체적 데이터 항목 목록은 아직 공개되지 않았다.[1]

## 자주 묻는 질문

### 2026년 12월 Interoperable Context 공동 서한에는 어떤 기업이 참여했습니까?

2026년 12월 7일 공개된 서한에는 OpenAI, Notion, Microsoft, NVIDIA가 초기 협력사로 참여했으며, 업계의 다른 파트너 기업에도 참여를 개방했습니다. [1]

### 업무 맥락 중 무엇을 옮길 수 있고 무엇은 비공개로 남습니까?

공유 지식베이스, 업무 지침, 스킬, 플러그인, 에이전트 생성 문서와 산출물이 이식 대상으로 예시되었습니다. 반면 대화 이력, 개인 기억, 개인화 및 내부 상태와 독점 모델·시스템 정보는 비공개로 유지할 수 있다고 명시했습니다. [1]

### 기존 MCP, AGENTS.md, Agent Skills, A2A와는 어떤 관계입니까?

서한은 도구·데이터 연결용 MCP, 프로젝트 지침 파일 AGENTS.md, 재사용 작업 패키지 Agent Skills, Agent Plugins를 기존 기반으로 삼아 확장하겠다고 밝혔습니다. A2A는 에이전트 간 직접 통신을 다루는 별도 개방형 프로토콜입니다. [1][2][3][4][5]

### 새 공동 표준의 기술 문서나 적용 일정이 확정되었습니까?

아니요. 2026년 12월 8일 기준 공동 서한만 공개된 상태이며, 새 규격 문서, 도입 시기, 서비스 간 실제 상호운용 범위는 아직 발표되지 않았습니다. [1]

## 인용 문장

- 2026년 12월 7일 OpenAI, Notion, Microsoft, NVIDIA는 상호운용 가능한 AI 에이전트 맥락(Interoperable Context) 공동 서한을 발표했다. [1]
- 공동 서한은 공유 지식베이스, 플러그인·스킬·업무 지침, 에이전트 간 문서와 산출물을 상호운용 가능한 맥락의 사례로 제시했다. [1]
- 공동 서한은 대화 이력, 개인 기억, 개인화, 내부 상태 및 독점 모델 정보의 비공개 필요성을 명시했다. [1]
- Interoperable Context는 MCP, AGENTS.md, Agent Skills, Agent Plugins를 기존 기반으로 열거하며, A2A는 별도의 에이전트 간 통신 규격이다. [1][4][5]
- AGENTS.md는 GitHub에서 개방형 형식으로 관리되며 6만 개 이상의 오픈소스 프로젝트에서 코딩 에이전트 지침 형식으로 사용된다고 밝히고 있다. [2][6]

## 연표

- 2026-07-28: 모델 컨텍스트 프로토콜(MCP) 2026-07-28 규격판이 게시된다. [5]
- 2026-08-09: Agent Skills 공식 문서가 에이전트용 재사용 스킬 패키지 개요를 제공한다. [3]
- 2026-12-07: OpenAI, Notion, Microsoft, NVIDIA가 상호운용 가능한 AI 에이전트 맥락 공동 서한을 발표한다. [1]

## 출처

1. Interoperable Context: Promoting greater choice across the AI ecosystem. Interoperable Context Collaborators. 게시일 2026-12-07. https://interoperable-context.org/letter (확인일 2026-12-08; tier 3: official site)
2. AGENTS.md. AGENTS.md Project. 게시일 2026-12-08. https://agents.md/ (확인일 2026-12-08; tier 3: official site)
3. Agent Skills Overview. Agent Skills. 게시일 2026-08-09. https://agentskills.io/home (확인일 2026-12-08; tier 3: official site)
4. A2A Protocol Documentation. Agent2Agent (A2A) Protocol. 게시일 2026-12-08. https://a2a-protocol.org/latest/ (확인일 2026-12-08; tier 3: official site)
5. Model Context Protocol Specification (Version 2026-07-28). Model Context Protocol. 게시일 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28 (확인일 2026-12-08; tier 3: official site)
6. agentsmd/agents.md: AGENTS.md open format repository. AGENTS.md (GitHub). 게시일 2026-12-08. https://github.com/agentsmd/agents.md (확인일 2026-12-08; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "상호운용 가능한 AI 에이전트 맥락 (Interoperable Context)." 버전 28134ac1, 2026-12-08. https://mimirwiki.com/ko/wiki/interoperable-context
---

Canonical page: [https://mimirwiki.com/ko/wiki/interoperable-context](https://mimirwiki.com/ko/wiki/interoperable-context)
