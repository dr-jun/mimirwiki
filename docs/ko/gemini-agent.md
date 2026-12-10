---
title: "제미나이 에이전트"
subtitle: "여러 업무 도구와 데이터를 연결해 다단계 작업을 수행하는 구글의 기업용 AI 에이전트"
canonical_url: https://mimirwiki.com/ko/wiki/gemini-agent
language: ko
page_class: entity
revision_sha256: f6744d6b5e4e6b87210ae9b52a906761132ce8215b2065a4e3e35a9a5caa743b
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/gemini-agent.md
  txt: https://mimirwiki.com/ko/wiki/gemini-agent.txt
  json: https://mimirwiki.com/ko/wiki/gemini-agent.json
  jsonld: https://mimirwiki.com/ko/wiki/gemini-agent.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-agent
  ja: https://mimirwiki.com/ja/wiki/gemini-agent
  zh: https://mimirwiki.com/zh/wiki/gemini-agent
  es: https://mimirwiki.com/es/wiki/gemini-agent
  de: https://mimirwiki.com/de/wiki/gemini-agent
  fr: https://mimirwiki.com/fr/wiki/gemini-agent
  pt: https://mimirwiki.com/pt/wiki/gemini-agent
  ru: https://mimirwiki.com/ru/wiki/gemini-agent
  it: https://mimirwiki.com/it/wiki/gemini-agent
  hi: https://mimirwiki.com/hi/wiki/gemini-agent
  ar: https://mimirwiki.com/ar/wiki/gemini-agent
---

> Canonical page: [https://mimirwiki.com/ko/wiki/gemini-agent](https://mimirwiki.com/ko/wiki/gemini-agent)

# 제미나이 에이전트

> 제미나이 에이전트(Gemini agent)는 지속적인 클라우드 실행과 공유 메모리를 바탕으로 Google Workspace 및 연결된 기업 도구에서 다단계 작업을 수행하는 구글의 업무용 AI 에이전트이다. 2026년 10월 공개 후 12월 9일 글로벌 확대를 시작했으며, Gemini 4 Neon에 최적화되고 개인·팀 미니와 관리자 선택형 Anthropic Claude·OpenAI 모델(프리뷰)을 지원한다.

제미나이 에이전트(Gemini agent)는 구글(Google)이 개발한 기업용 인공지능 에이전트로, Google Workspace와 외부 업무 도구를 연결해 다단계 업무를 클라우드에서 실행한다. 2026년 10월 8일 최초 공개되었으며, 2026년 12월 9일 특화 에이전트 미니(minis)와 통합 관리자 콘솔을 포함해 글로벌 단계적 확대를 시작했다.

**다른 이름:** Gemini agent, 업무용 제미나이 에이전트, 제미나이 미니

## 핵심 정보

- **개발사:** Google(Google Cloud·Workspace) [1]
- **최초 발표:** 2026-10-08(Gemini at Work) [4]
- **글로벌 확대:** 2026-12-09(단계적 배포) (기준 2026-12-09) [1]
- **기본 최적화 모델:** Gemini 4 Neon (기준 2026-12-09) [3]
- **통합 관리자 콘솔:** gemini.admin.google.com (기준 2026-12-09) [2]

## 기본 정보

- **개발사:** Google [1]
- **최초 발표일:** 2026-10-08 [4]
- **글로벌 확대 개시:** 2026-12-09 (기준 2026-12-09) [1]
- **특화 에이전트:** 개인 미니 및 팀 미니(프리뷰) (기준 2026-12-09) [2]
- **지원 모델:** Gemini 4 계열, 선택형 Claude 5.5, OpenAI 프리뷰 (기준 2026-12-09) [3]
- **연동 표준:** 네이티브 커넥터 및 모델 컨텍스트 프로토콜(MCP) [3]
- **실행 인프라:** Agent Compute Engine microVM(격리 샌드박스) [6]
- **ID 디렉터리 연동:** Google Cloud Identity, Microsoft Entra ID, Okta (기준 2026-12-09) [3]
- **관리자 콘솔:** gemini.admin.google.com (기준 2026-12-09) [2]

## 제미나이 에이전트 개요와 출시 연혁

제미나이 에이전트(Gemini agent)는 2026년 10월 8일 Google Cloud 최고경영자 Thomas Kurian이 Gemini at Work 행사에서 처음 공개한 기업용 AI 에이전트이다.[4] 사용자가 목표를 제시하면 웹, 모바일(iOS·Android), 명령줄 인터페이스(CLI), 업무 앱 전반에서 클라우드 기반 지속 실행으로 지식 업무, 데이터 분석, 미디어 제작, 코딩을 다단계로 처리하며 세션·의미·절차·일화 메모리를 유지한다.[3][4]

2026년 12월 9일 구글·알파벳 최고경영자 Sundar Pichai와 Google Cloud, Google Workspace는 특화 에이전트 미니(minis)와 통합 관리자 콘솔을 포함한 글로벌 단계적 확대를 발표했다.[1][2][3] The Verge의 독립 보도도 Workspace 통합, 멀티모델 선택, 팀 미니 프리뷰 배포를 확인했다.[7] 12월 9일 기준 초기 배포는 Google Workspace Business Standard·Business Plus 신규 셀프서비스 고객(Workspace 앱 내 통합 및 웹·모바일 독립형)과 Business Starter 고객(웹·모바일 독립형 전용)부터 시작되었다.[2] 기존 대상 Business·Enterprise 고객은 수주에 걸쳐 순차 적용되며, Enterprise Starter·Google Workspace for Education·개인 Google One 계정은 초기 배포에서 제외된다. 개별 조직의 정확한 접근 시점과 국가·플랜별 최종 지원 범위는 공개되지 않았다.[2]

## Google Workspace 통합과 미니(minis) 구조

제미나이 에이전트는 Gmail, Google Chat, Docs, Sheets, Slides, Drive, Calendar 등 Google Workspace 앱 내부에 직접 통합된다.[2][3] Gmail의 AI Inbox에서는 클릭 한 번으로 Drive 일정을 조회해 회신 초안을 작성하거나 공급업체 이메일을 Sheets 예산표로 정리하는 다단계 작업을 위임할 수 있으며, 외부 발송이나 일정 초대 전에는 인간 개입(human-in-the-loop, HITL) 승인 단계를 거친다.[2]

구글은 개인 업무 맥락과 팀 공동 작업의 데이터 경계를 분리하기 위해 개인 미니와 팀 미니의 이중 에이전트 구조를 도입했다.[2][3] 개인 미니(personal mini)는 사용자의 기존 Workspace 계정과 권한 범위 안에서 개인 보조 역할을 수행하며 명시적 승인 없이 외부 메시지를 보낼 수 없다.[2][3] 팀 미니(team mini)는 전용 Workspace 계정과 이메일 주소(`name@agents.yourcompany.com`), Drive 저장소, Calendar, 클라우드 실행 환경을 부여받는 동료형 에이전트이다. 생성 직후 개인 데이터 접근 권한이 전혀 없으며, 사용자가 명시적으로 공유한 Drive 폴더·이메일 스레드·Chat 스페이스만 볼 수 있다.[2][3] 팀원은 Chat이나 Docs 댓글에서 팀 미니를 `@mention`해 이슈 분류나 버전 기록에 남는 편집 제안을 실시간으로 협업할 수 있다.[2] 프리뷰는 팀 미니부터 시작되며 개인 미니와 Chat·Docs·이메일 다중 사용자 협업은 후속 단계로 배포된다.[2]

## 제미나이 에이전트 모델 선택과 기업 데이터 접지

제미나이 에이전트는 Gemini 4 Neon에 최적화되어 있으며 작업 난이도와 지연 요구에 따라 Gemini 4 Argon 및 Gemini 4 Hydrogen으로 동적 라우팅한다.[3] 또한 관리자 선택(opt-in)을 통해 동일 보안 경계 안에서 외부 모델도 사용할 수 있다. 2026년 12월 9일 기준 관리자는 Google Cloud에서 Anthropic의 [Claude](https://mimirwiki.com/ko/wiki/claude) Opus 5.5와 Claude Sonnet 5.5를 활성화할 수 있으며, OpenAI 모델은 다음 주 프리뷰로 순차 제공될 예정이다.[1][3][7]

기업 데이터를 복제하지 않고 활용하기 위해 제미나이 에이전트는 Agentic Data Cloud와 연동된다.[3] 프리뷰 기본 기능인 Knowledge Catalog는 승인된 비즈니스 용어 정의와 계보 정보를 제공하고 권한이 있는 레코드만 열람하도록 제한하며, Borderless Lakehouse를 통해 BigQuery, 운영 데이터베이스, AWS, Azure, Databricks, Snowflake 데이터를 이동 없이 질의한다.[3] 구글 자체 벤치마크에서는 Knowledge Catalog 접지 시 정확도가 약 4배 높아지고 지연 시간이 최대 33%, 토큰 사용량이 최대 75% 줄었다고 보고했다.[1][3] 또한 네이티브 커넥터와 [모델 컨텍스트 프로토콜](https://mimirwiki.com/ko/wiki/model-context-protocol)(MCP)을 통해 Salesforce(Slack·Tableau 포함), Jira, Microsoft 365, ServiceNow, GitHub, Workday 등 20개 이상의 검증된 파트너 플러그인을 지원한다.[2][3]

## 제미나이 에이전트 실행 인프라와 기업 거버넌스

제미나이 에이전트의 작업은 Google Cloud가 2026년 10월 22일 공개한 Agent Compute Engine 기반의 일회성·하드웨어 격리 마이크로VM(microVM) 샌드박스에서 실행된다.[3][6] 구글의 오프로드 처리 장치 Titanium IPU와 결합된 각 마이크로VM은 쓰기 시 복사(copy-on-write) 메모리 공유, 유휴 시 빠른 체크포인트·복원, 영구 Hyperdisk 저장소를 제공하며, SPIFFE 표준 기반의 암호화 검증 Agent Identity를 사용하고 서비스 자격 증명은 샌드박스 외부에서 주입된다.[6]

조직 차원의 통제를 위해 구글은 2026년 12월 9일 통합 관리자 콘솔(`gemini.admin.google.com`)을 도입했다.[2][3] IT·보안 관리자는 한 곳에서 에이전트, 지정 관리자, 커넥터, 스킬, 모델 허용 범위, 규정 준수 정책, Cloud Billing 실시간 지출 상한을 설정할 수 있다.[2][3][5] 외부 도구 트래픽은 Agent Gateway와 Model Armor를 거쳐 프롬프트 주입과 데이터 유출을 검사하며 모든 호출은 감사 로그에 기록된다.[3][6] 구글은 Workspace 및 기업 고객의 프롬프트와 데이터가 명시적 동의 없이 파운데이션 모델 학습에 사용되지 않으며, 기업 조직의 팀 미니 생성 기능은 기본 비활성화 상태로 제공된다고 밝혔다.[2][3]

## 자주 묻는 질문

### 제미나이 에이전트(Gemini agent)란 무엇인가요?

제미나이 에이전트는 Google Workspace, 기업 데이터베이스, 외부 업무 도구를 연결해 클라우드에서 다단계 업무를 수행하는 구글의 기업용 AI 에이전트입니다. 2026년 10월 8일 처음 발표되었고 2026년 12월 9일 글로벌 단계적 확대를 시작했습니다. [1][3][4]

### 개인 미니와 팀 미니의 차이는 무엇인가요?

개인 미니는 사용자 본인의 Workspace 계정과 권한 아래에서 개인 업무를 보조하며 명시적 승인 없이 외부 연락을 보낼 수 없습니다. 반면 팀 미니는 전용 Workspace 계정과 이메일(`name@agents.yourcompany.com`)을 부여받고 기본 개인 데이터 접근 권한이 0인 상태에서 시작해 명시적으로 공유된 폴더와 스페이스만 열람합니다. [2][3]

### 제미나이 에이전트에서 Anthropic이나 OpenAI 모델도 쓸 수 있나요?

네. Gemini 4 Neon을 중심으로 Gemini 4 계열을 동적 라우팅하며, 2026년 12월 9일 기준 관리자가 선택 활성화(opt-in)하면 Anthropic의 Claude Opus 5.5와 Claude Sonnet 5.5를 사용할 수 있고 OpenAI 모델은 다음 주 프리뷰로 추가될 예정입니다. [1][3][7]

### 2026년 12월 초기 배포 대상 Google Workspace 요금제는 어디인가요?

2026년 12월 9일부터 신규 셀프서비스 Google Workspace Business Standard·Plus 고객(Workspace 앱 내 및 독립형)과 Business Starter 고객(웹·모바일 독립형 전용)에게 순차 제공됩니다. 기존 Business·Enterprise 고객은 후속 주간에 단계 적용되며, Enterprise Starter·Education·개인 Google One 계정은 초기 대상에서 제외됩니다. [2]

### 기업 데이터 보안과 거버넌스는 어떻게 제공되나요?

작업은 Agent Compute Engine의 하드웨어 격리 microVM 샌드박스에서 실행되며, 암호화 Agent Identity, Agent Gateway, Model Armor 프롬프트 주입 방어와 통합 관리자 콘솔(`gemini.admin.google.com`)을 제공합니다. 구글은 기업 Workspace 데이터를 동의 없이 파운데이션 모델 학습에 사용하지 않는다고 밝히고 있습니다. [2][3][6]

## 인용 문장

- Google Cloud는 2026년 10월 8일 Gemini at Work 행사에서 기업용 범용 업무 에이전트인 제미나이 에이전트를 처음 발표했다. [4]
- 2026년 12월 9일 구글은 Google Workspace 통합, 특화 에이전트 미니(minis) 프리뷰, 통합 관리자 콘솔(`gemini.admin.google.com`)과 함께 제미나이 에이전트의 글로벌 단계적 확대를 발표했다. [1][2][3]
- 팀 미니는 전용 Workspace 계정과 이메일 주소(`name@agents.yourcompany.com`)를 부여받으며 개인 데이터에 대한 기본 접근 권한이 없다. [2][3]
- 2026년 12월 9일 기준 제미나이 에이전트 관리자는 Google Cloud에서 Anthropic Claude Opus 5.5와 Claude Sonnet 5.5를 선택 활성화할 수 있으며, OpenAI 모델은 다음 주 프리뷰로 제공될 예정이다. [1][3][7]
- 2026년 12월 9일 초기 배포는 신규 셀프서비스 Business Standard·Plus(앱 통합·독립형)와 Business Starter(독립형 전용)를 대상으로 하며 Enterprise Starter·Education·개인 Google One은 제외된다. [2]
- 제미나이 에이전트는 Google Cloud의 Agent Compute Engine 하드웨어 격리 microVM, Agent Gateway, Model Armor 기반 보안 체계에서 실행된다. [3][6]

## 연표

- 2026-10-08: Google Cloud CEO Thomas Kurian이 Gemini at Work 2026에서 업무용 제미나이 에이전트를 처음 발표했다. [4]
- 2026-10-15: Google Cloud가 스타트업용 활용 방식, MCP 연동, Cloud Billing 실시간 지출 상한 기능을 안내했다. [5]
- 2026-10-22: Google Cloud가 제미나이 에이전트를 뒷받침하는 Agent Compute Engine microVM과 확장된 Agent Gateway 거버넌스를 공개했다. [6]
- 2026-12-09: 구글이 Google Workspace 통합, 팀 미니 프리뷰, 외부 모델 선택 기능, 통합 관리자 콘솔을 포함한 제미나이 에이전트 글로벌 단계적 확대를 발표했다. [1][2][3][7]

## 출처

1. Gemini agent for business expands globally. Google. 게시일 2026-12-09. https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/ (확인일 2026-12-10; tier 3: official site)
2. New Gemini agent integrated in Google Workspace apps | Google Workspace Blog. Google Workspace. 게시일 2026-12-09. https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace (확인일 2026-12-10; tier 3: official site)
3. Whats new with the Gemini agent | Google Cloud Blog. Google Cloud. 게시일 2026-12-09. https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent (확인일 2026-12-10; tier 3: official site)
4. Gemini at Work 2026: Introducing Gemini agent | Google Cloud Blog. Google Cloud. 게시일 2026-10-08. https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026 (확인일 2026-12-10; tier 3: official site)
5. What the Gemini agent means for startups | Google Cloud Blog. Google Cloud. 게시일 2026-10-15. https://cloud.google.com/blog/topics/startups/what-the-gemini-agent-means-for-startups (확인일 2026-12-10; tier 3: official site)
6. Introducing Agent Compute Engine and expanding agent governance | Google Cloud Blog. Google Cloud. 게시일 2026-10-22. https://cloud.google.com/blog/topics/ai-infrastructure/introducing-agent-compute-engine-and-expanded-agent-governance (확인일 2026-12-10; tier 3: official site)
7. Google is rolling out its Gemini AI agent for work | The Verge. The Verge. 게시일 2026-12-09. https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis (확인일 2026-12-10; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "제미나이 에이전트." 버전 f6744d6b, 2026-12-10. https://mimirwiki.com/ko/wiki/gemini-agent
---

Canonical page: [https://mimirwiki.com/ko/wiki/gemini-agent](https://mimirwiki.com/ko/wiki/gemini-agent)
