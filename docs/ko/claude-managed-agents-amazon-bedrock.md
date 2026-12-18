---
title: "아마존 베드록용 클로드 매니지드 에이전트 (Claude Managed Agents for Amazon Bedrock)"
subtitle: "아마존 베드록에서 클로드 에이전트 루프·세션과 고객 계정 내 도구 실행을 관리하는 프리뷰 서비스"
canonical_url: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
language: ko
page_class: entity
revision_sha256: 29cad4c5dbaada60a1ff6fe6e8fa547a4449eb1886acdd563b0ed02caaafd846
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock.md
  txt: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock.txt
  json: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock.json
  jsonld: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
  ja: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
  zh: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
  es: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
  de: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
  fr: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
  pt: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
  ru: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
  it: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
  hi: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
  ar: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
---

> Canonical page: [https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock)

# 아마존 베드록용 클로드 매니지드 에이전트 (Claude Managed Agents for Amazon Bedrock)

> 2026년 12월 1일 프리뷰로 발표되고 12월 11일 AWS 기술 블로그에서 세부 구조가 공개된 이 서비스는 북미·남미·유럽·아시아태평양(서울 포함) 14개 AWS 리전에서 클로드 맞춤형 에이전트 하네스와 세션 수명주기를 관리한다. 아마존 베드록이 턴 실행·재시도·메모리 저장소·이벤트 스트리밍을 맡고, 배시(bash)·파일 도구 등 내장 도구는 IAM 역할과 아마존 S3, 에이전트코어 게이트웨이를 바탕으로 고객 계정 내 에이전트코어 런타임 또는 자체 호스팅 환경에서 실행된다.

아마존 베드록용 클로드 매니지드 에이전트(Claude Managed Agents for Amazon Bedrock)는 아마존웹서비스(AWS)와 앤트로픽(Anthropic)이 제공하는 공개 프리뷰 서비스로, 아마존 베드록 내부에서 클로드(Claude) 기반 자율 에이전트의 실행 루프·세션·이벤트·모델 호출을 관리하면서 내장 도구는 고객 계정의 도구 실행기에서 구동한다.

**다른 이름:** Claude Managed Agents for Amazon Bedrock, 베드록 클로드 매니지드 에이전트

## 핵심 정보

- **제공사:** 아마존웹서비스(AWS), 앤트로픽(Anthropic) [1]
- **프리뷰 발표일:** 2026년 12월 1일 (공개 프리뷰) [1]
- **지원 리전:** 서울 포함 4개 대륙 14개 AWS 리전 (기준 2026-12-12) [5]
- **도구 실행 환경:** 고객 계정 AgentCore Runtime 또는 자체 서버 [7]
- **출시 단계:** 공개 프리뷰 (정식 출시일 미정) (기준 2026-12-12) [5]

## 기본 정보

- **서비스명:** Claude Managed Agents for Amazon Bedrock [1]
- **플랫폼:** Amazon Bedrock (AWS) [1]
- **모델 파트너:** Anthropic (Claude) [3]
- **프리뷰 발표:** 2026년 12월 1일 [1]
- **제공 리전:** 14개 AWS 리전 (프리뷰) [5]
- **세션 상태:** idle, running, terminated [6]

## 구조와 실행 방식

AWS는 2026년 12월 1일 아마존 베드록용 클로드 매니지드 에이전트의 공개 프리뷰를 발표했고, 12월 2일 앤트로픽 제품 소개와 12월 11일 AWS 머신러닝 블로그 심층 기술 해설이 이어졌다.[1][2][3] 이 서비스는 클로드 모델 동작에 맞춘 에이전트 하네스와 조합형 API를 제공해 도구 호출, 문맥 처리, 재시도, 코디네이터-서브에이전트 호출, 메모리 저장소를 AWS 인프라 안에서 관리한다.[3][4][5]

베드록 배포 모델에서는 아마존 베드록 서비스가 에이전트 루프와 모델 호출을 담당하고, 배시(bash)·파일 도구 등 내장 도구는 고객 자신의 AWS 계정에 배치된 도구 실행기(tool runner)에서 돌아간다.[7] 고객은 아마존 베드록 에이전트코어 런타임(AgentCore Runtime, ECR 저장소 `cma-tool-runner` 기반 세션별 컨테이너)에서 도구를 실행하거나 자체 서버의 도구 실행기를 연결할 수 있으며, 이를 위해 `ClaudeManagedAgentsSessionRole`, `CmaToolRunnerRuntimeRole`(또는 `CmaSelfHostedToolRunnerRole`), `ClaudeManagedAgentsCaller` 정책 등 IAM 리소스를 구성한다.[5][7]

## 세션·이벤트 관리와 지원 리전

세션(session)은 단일 에이전트와의 대화 단위로 여러 메시지에 걸쳐 상태를 유지하며, 더 이상 필요하지 않을 때 보관(archive)하거나 삭제한다.[6] 세션 상태는 입력·도구 승인·사용자 정의 도구 결과를 기다리는 `idle`, 턴이나 내장 도구가 실행 중인 `running`, 보관 또는 오류로 종료돼 추가 이벤트를 받지 않는 `terminated` 세 가지로 구분된다.[6] 턴이 멈추면 `session.status_idle` 이벤트의 `stop_reason.type`에 `end_turn`, `requires_action`, `retries_exhausted`가 기록되며 모델 거부는 `stop_details`에 표시된다.[6]

프리뷰는 미국 동부(버지니아 북부·오하이오), 미국 서부(오리건), 캐나다(중부), 남미(상파울루), 유럽(프랑크푸르트·아일랜드·런던·스톡홀름), 아시아태평양(뭄바이·서울·싱가포르·시드니·도쿄) 등 14개 AWS 리전에서 제공된다.[5]

## 프리뷰 제한 사항과 미확정 사항

AWS 공식 문서에 따르면 프리뷰 단계에는 앤트로픽 단독 API와 다른 제한이 있다.[5] 모델은 `us.anthropic.claude-sonnet-5-5` 같은 베드록 추론 프로필 ID로 지정해야 하며 일반 클로드 모델명이나 `inference_geo` 직접 설정은 거부된다.[5] 내장 `web_fetch`·`web_search` 도구는 사용할 수 없어 웹 검색은 에이전트코어 게이트웨이(AgentCore Gateway)를 통해 연결해야 하고, MCP 서버도 에이전트코어 게이트웨이 대상으로만 연동된다.[5] 별도의 environments API, 앤트로픽 skills API, files API, vaults API는 제공되지 않으며 파일은 아마존 S3 폴더·파일 마운트로, 자격 증명은 AWS Secrets Manager의 단기 토큰 조회 방식으로 처리한다.[5]

프로젝트 내부에는 IAM 권한 외 별도 사용자 격리가 없으며, JWT 및 최종 사용자 대리 인증(on-behalf-of identity)은 비공개 프리뷰로만 제한된다.[5] 2026년 12월 12일 기준 정식 출시(GA) 일정, 프리뷰 이후 요금·가동 조건 변경 여부, 실제 대규모 운영 성능 결과는 공개 확정되지 않았다.[1][5]

## 계정 사전 구성과 IAM 역할

AWS는 콘솔과 AWS CloudFormation 템플릿을 통해 고객 계정에 필요한 IAM·런타임 자원을 구성하도록 안내한다.[7] 관리형 도구 실행에는 서비스가 에이전트의 `execution_identity`로 수임하는 `ClaudeManagedAgentsSessionRole`, 에이전트코어 컨테이너용 `CmaToolRunnerRuntimeRole`, `cma-tool-runner` ECR 저장소, `cma_tool_runner` AgentCore Runtime, 그리고 `ClaudeManagedAgentsCaller` 정책이 필요하다.[7]

도구를 자체 서버에서만 실행할 때는 ECR 저장소와 AgentCore Runtime을 생략하고 연결 전용 역할인 `CmaSelfHostedToolRunnerRole`을 구성할 수 있으며, 호출자 정책은 애플리케이션 호출자가 도구 실행기를 임의로 연결하지 못하도록 `bedrock:CreateAnthropicSessionConnection` 권한을 명시적으로 거부한다.[7]

## 자주 묻는 질문

### 아마존 베드록용 클로드 매니지드 에이전트는 어떤 작업을 관리하나요?

아마존 베드록이 클로드 맞춤형 에이전트 루프, 세션, 이벤트, 재시도, 메모리 저장소와 모델 호출을 관리하고, 배시·파일 등 내장 도구는 고객 계정 내 AgentCore Runtime 또는 자체 서버의 도구 실행기에서 실행됩니다. [3][4][7]

### 프리뷰는 어느 AWS 리전에서 사용할 수 있나요?

미국 동부(버지니아 북부·오하이오), 미국 서부(오리건), 캐나다(중부), 상파울루, 프랑크푸르트, 아일랜드, 런던, 스톡홀름, 뭄바이, 서울, 싱가포르, 시드니, 도쿄 등 14개 AWS 리전에서 제공됩니다. [5]

### 프리뷰 단계의 주요 제한 사항은 무엇인가요?

베드록 추론 프로필 ID만 허용되고 내장 web_fetch·web_search 대신 AgentCore Gateway를 써야 하며, MCP 서버도 게이트웨이 연동만 지원합니다. 파일과 자격 증명은 Amazon S3와 AWS Secrets Manager를 사용합니다. [5]

### 세션 실행 상태와 종료 사유는 어떻게 확인하나요?

세션 상태는 idle, running, terminated로 나뉘며, 턴이 멈추면 session.status_idle 이벤트의 stop_reason.type에 end_turn, requires_action, retries_exhausted가 기록됩니다. [6]

## 인용 문장

- AWS는 2026년 12월 1일 아마존 베드록용 클로드 매니지드 에이전트 공개 프리뷰를 발표했고 12월 11일 기술 블로그로 세부 구조를 공개했다. [1][2][3]
- 프리뷰는 아시아태평양(서울)을 포함해 북미·남미·유럽·아시아태평양 14개 AWS 리전에서 제공된다. [5]
- 아마존 베드록이 에이전트 루프와 모델 호출을 실행하고, 내장 도구는 IAM 역할 아래 고객 계정의 AgentCore Runtime 또는 자체 호스팅 도구 실행기에서 구동된다. [4][5][7]
- 프리뷰에서는 베드록 추론 프로필 ID 사용이 필수이며, MCP·웹 검색은 AgentCore Gateway를 통하고, 파일·자격 증명은 Amazon S3와 AWS Secrets Manager로 대체되며, JWT 인증은 비공개 프리뷰로 제한된다. [5]

## 연표

- 2026-12-01: AWS가 아마존 베드록용 클로드 매니지드 에이전트의 공개 프리뷰 출시를 발표했다. [1]
- 2026-12-02: 앤트로픽이 AWS용 클로드 플랫폼과 함께 아마존 베드록용 클로드 매니지드 에이전트 제품 소개를 게시했다. [3]
- 2026-12-11: AWS가 머신러닝 블로그에 프리뷰 아키텍처, 세션 처리, 고객 계정 도구 실행기 구성을 상세 공개했다. [2]

## 출처

1. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS What's New). 게시일 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (확인일 2026-12-12; tier 3: official site)
2. Introducing Claude Managed Agents for Amazon Bedrock (preview). Amazon Web Services (AWS Machine Learning Blog). 게시일 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (확인일 2026-12-12; tier 3: official site)
3. Claude Managed Agents for Amazon Bedrock. Anthropic (Claude). 게시일 2026-12-02. https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock (확인일 2026-12-12; tier 3: official site)
4. Claude Managed Agents for Amazon Bedrock (User Guide). Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html (확인일 2026-12-12; tier 3: official site)
5. Preview scope and limitations for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html (확인일 2026-12-12; tier 3: official site)
6. Work with Claude Managed Agents sessions, events, and results. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html (확인일 2026-12-12; tier 3: official site)
7. Set up permissions and prerequisites for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-account-setup.html (확인일 2026-12-12; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "아마존 베드록용 클로드 매니지드 에이전트 (Claude Managed Agents for Amazon Bedrock)." 버전 29cad4c5, 2026-12-12. https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
---

Canonical page: [https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock)
