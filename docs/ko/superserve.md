---
title: "슈퍼서브 (Superserve)"
subtitle: "장시간 실행 AI 에이전트를 위한 Firecracker microVM 샌드박스 플랫폼과 Apache-2.0 SDK·CLI·MCP 서버"
canonical_url: https://mimirwiki.com/ko/wiki/superserve
language: ko
page_class: entity
revision_sha256: 32658221659536497865aa86c28bd7e56054e92c8cffd33a68487071b036973b
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/superserve.md
  txt: https://mimirwiki.com/ko/wiki/superserve.txt
  json: https://mimirwiki.com/ko/wiki/superserve.json
  jsonld: https://mimirwiki.com/ko/wiki/superserve.jsonld
translations:
  en: https://mimirwiki.com/wiki/superserve
  ja: https://mimirwiki.com/ja/wiki/superserve
  zh: https://mimirwiki.com/zh/wiki/superserve
  es: https://mimirwiki.com/es/wiki/superserve
  de: https://mimirwiki.com/de/wiki/superserve
  fr: https://mimirwiki.com/fr/wiki/superserve
  pt: https://mimirwiki.com/pt/wiki/superserve
  ru: https://mimirwiki.com/ru/wiki/superserve
  it: https://mimirwiki.com/it/wiki/superserve
  hi: https://mimirwiki.com/hi/wiki/superserve
  ar: https://mimirwiki.com/ar/wiki/superserve
---

> Canonical page: [https://mimirwiki.com/ko/wiki/superserve](https://mimirwiki.com/ko/wiki/superserve)

# 슈퍼서브 (Superserve)

> 프로젝트 공식 사이트와 GitHub 저장소에 따르면 슈퍼서브는 Claude Code, Codex, Cursor, OpenCode, Hermes, OpenClaw 같은 에이전트 실행 환경에 격리된 가상머신을 제공하며, 관리형 서비스는 월 20달러부터 시작한다(제한적 무료 체험 포함). 다만 Apache-2.0 공개 저장소는 클라이언트 SDK·CLI·MCP 서버·콘솔 코드 중심이며 호스팅되는 Firecracker 서버 런타임은 포함되지 않는다. 성능 수치와 보안 인증 주장은 프로젝트 자료 기준이며 독립 검증은 확인되지 않았다.

슈퍼서브(Superserve)는 장시간 실행되는 인공지능(AI) 에이전트를 위해 영속 디스크, 가상머신 상태 일시중지·재개, 스냅샷 포크, 외부 통신 제어, 자격증명 치환(비밀정보 브로커) 기능을 제공하는 Firecracker microVM 기반 클라우드 샌드박스 플랫폼이다. 공개 GitHub 저장소(superserve-ai/superserve)는 Apache-2.0 라이선스로 TypeScript·Python SDK, 명령줄 도구(CLI), MCP 서버, 웹 콘솔, 문서를 배포한다.

**다른 이름:** Superserve, superserve-ai/superserve, @superserve/sdk, @superserve/cli, @superserve/mcp

## 핵심 정보

- **오픈소스 범위 / 라이선스:** Apache-2.0 (SDK·CLI·MCP·콘솔·문서; 서버 런타임 제외) [1]
- **SDK 지원 언어:** TypeScript(@superserve/sdk 0.15.0), Python(superserve 0.15.0, Python >=3.9) [2]
- **CLI / MCP 패키지:** @superserve/cli (2.0.0), @superserve/mcp (0.8.0) [1]
- **관리형 요금 (사이트 기준):** 제한적 무료 체험 / 유료 월 20달러부터 (사용량 20달러 포함) (기준 2026-12-23) [3]
- **자체 클라우드(VPC) 조건:** AWS·GCP·Azure VPC 초기 파트너 온보딩 (공개 자체 호스팅 서버 코드 없음) [3]
- **GitHub 저장소 지표:** 스타 533개, 포크 63개 (2025-10-10 생성, 2026-12-22 최근 푸시) (기준 2026-12-23) [1]

## 기본 정보

- **프로젝트명:** 슈퍼서브 (Superserve) [3]
- **저장소:** github.com/superserve-ai/superserve [1]
- **저장소 라이선스:** Apache License 2.0 [1]
- **모노레포 구성:** Bun workspaces, Turborepo, uv, Next.js 16 콘솔, Mintlify 문서 [2]
- **SDK:** TypeScript (@superserve/sdk), Python (superserve) [2]
- **가상화 (사이트 설명):** 베어메탈 호스트·NVMe 스토리지 위 Firecracker microVM [3]
- **에이전트 연동 (사이트):** Claude Code, Codex, Cursor, LangChain, OpenCode, Kilo Code, Hermes, OpenClaw, Agno [3]
- **컴플라이언스 (사이트 주장):** HIPAA 준수 표기, SOC 2 Type II 감사 진행 중 (기준 2026-12-23) [3]
- **공식 웹사이트:** https://www.superserve.ai/ [3]

## 개요 및 오픈소스 공개 범위

**슈퍼서브(Superserve)**는 여러 차례의 대화나 며칠~몇 주에 걸친 작업을 유지해야 하는 장시간 실행 AI 에이전트용 클라우드 샌드박스 플랫폼이다.[3] 공식 사이트와 제품 디렉터리 설명에 따르면 각 샌드박스는 NVMe 스토리지 기반 베어메탈 호스트 위의 **Firecracker microVM**(경량 가상화 기술)으로 구동돼, 다른 샌드박스 및 개발자 로컬 환경과 분리된다.[3][7]

2026년 12월 23일 기준 공개 GitHub 저장소(`superserve-ai/superserve`, 2025년 10월 10일 생성, 스타 533개·포크 63개) 원문을 확인하면 오픈소스 범위가 명확히 구분된다.[1][2] - **Apache-2.0 공개 영역**: `packages/` 아래 `cli`(`@superserve/cli`), `mcp`(`@superserve/mcp`), `python-sdk`(`superserve`, Python >=3.9), `sdk`(`@superserve/sdk`), `ui`, `tailwind-config`, `typescript-config`, `apps/` 아래 `console`(Next.js 16 대시보드), `mcp`, `ui-docs`, 그리고 `docs/`(Mintlify)와 테스트 코드가 포함된다(Bun workspaces·Turborepo·uv 기반).[1][2] 공식 사이트도 "TypeScript·Python SDK, CLI, MCP 서버가 GitHub에 Apache-2.0으로 공개"돼 있다고 설명한다.[3] - **비공개 영역 및 자체 호스팅 조건**: 호스팅되는 Firecracker microVM 하이퍼바이저와 컨트롤 플레인 서버 런타임은 저장소에 포함되지 않는다.[1] 사설 클라우드 운영은 공개 자체 호스팅 설치 문서가 아니라 AWS·GCP·Azure 계정 내 **VPC 배포**(소수 초기 파트너 대상)로 안내된다.[3]

## 주요 기능, MCP 서버 및 보안 구조 (프로젝트 설명)

슈퍼서브 공식 사이트, 블로그, 외부 디렉터리 정리에 따른 기능은 다음과 같다.[3][4][6][7] - **일시중지·재개 및 스냅샷 포크**: 일시중지 시 메모리, 실행 중인 프로세스, 파일 시스템을 디스크에 저장하고 유휴 시간의 컴퓨팅 과금을 멈추며, 후속 명령이나 `connect()` 호출로 자동 재개한다. 스냅샷을 기반으로 여러 독립 포크(분기)를 생성해 병렬 실행이나 평가에 활용할 수 있다.[3][7] - **프로그래밍 가능한 네트워크 제어**: CIDR·도메인 기반 아웃바운드 허용·차단 목록, 외부 HTTP/HTTPS 요청 기록(허용·차단·실패), 공개 또는 토큰 보호 미리보기 URL을 지원한다.[3][7] - **비밀정보 브로커(Secrets broker)**: 프로젝트 블로그와 디렉터리 설명에 따르면 실제 API 키를 샌드박스 내부에 넣지 않고 환경변수에 프록시 토큰만 둔 뒤, 승인된 외부 호스트로 나가는 요청의 네트워크 엣지에서 실제 자격증명으로 치환하며 사용 내역을 기록한다.[4][7] - **인터페이스·연동**: TypeScript, Python, REST API, CLI(`superserve mcp serve`), `@superserve/mcp`를 제공한다. CorpusIQ 문서는 `SUPERSERVE_API_KEY` 또는 CLI 로그인(`~/.superserve/config.json`)을 사용하는 stdio 방식 MCP 설정을 안내한다.[3][6] 2026년 5~11월 블로그는 Harbor/Terminal-Bench 평가, Cursor Cloud Agents, Phaser, Claude Managed Agents, Hermes, OpenClaw 연동 사례를 다룬다.[4] - **요금 및 컴플라이언스 표기**: 카드 등록 없는 제한적 무료 체험과 월 **20달러**부터 시작하는 유료 요금제(사용량 20달러 포함, 상위 Pro·Enterprise 존재)를 안내한다.[3] 보안 면에서는 **HIPAA 준수**와 **SOC 2 Type II 감사 진행 중**이라고 표기한다.[3]

## 패키지 버전 및 미검증 비교 자료

2026년 12월 23일 GitHub `main` 브랜치 기준 패키지 버전은 `@superserve/sdk` **0.15.0**, Python `superserve` **0.15.0**, `@superserve/cli` **2.0.0**, `@superserve/mcp` **0.8.0**이다.[1] 2026년 5월 14일 daily.dev 게시글은 이전 SDK 버전 `0.6.0`을 기준으로 소개하고 있다.[5]

슈퍼서브 첫 화면에는 **"ComputeSDK, Oct 23, 2026"** 출처 표기와 함께 100개 동시 실행 시 `create()`부터 첫 명령까지의 중앙값 지연 시간 비교표(`Superserve 0.41 s`, Cloudflare `0.68 s`, Vercel `0.72 s`, Modal `1.07 s`, Daytona `1.09 s`, E2B `1.44 s`, Google Cloud Run `3.12 s`)가 실려 있다.[3] 그러나 ComputeSDK의 원시 측정 데이터, 테스트 조건, 하드웨어 구성을 직접 열람해 검증하지 못했으므로, 해당 수치는 **프로젝트 측이 인용한 주장**으로만 기재하며 다른 샌드박스보다 객관적으로 우월하다는 결론으로 사용하지 않는다.[3]

## 한계 및 미확인 사항

2026년 12월 23일 기준 아래 항목은 확인되지 않았다.[1][3] - 샌드박스 격리·측면채널 방어에 관한 독립 제3자 보안 감사 결과 및 SOC 2 Type II 인증 완료 여부(사이트에 감사 진행 중으로 표기).[3] - Pro·Enterprise 요금제 정가, 무료 체험 크레딧 정확한 한도, 서비스수준협약(SLA) 조건.[3] - 홈페이지에 표시된 ComputeSDK 벤치마크의 원시 방법론 및 독립 재현 결과.[3] - 슈퍼서브 관리형 또는 초기 파트너 VPC 외 환경에서 Firecracker 백엔드를 직접 자체 호스팅할 수 있는 공개 서버 코드·설치 절차.[1][3]

## 자주 묻는 질문

### 슈퍼서브의 서버 백엔드 전체가 오픈소스입니까?

아닙니다. Apache-2.0 라이선스 공개 저장소(superserve-ai/superserve)에는 TypeScript·Python SDK, CLI, MCP 서버, Next.js 콘솔, UI 패키지, 문서, 테스트가 포함됩니다. 호스팅되는 Firecracker microVM 런타임과 컨트롤 플레인은 공개 저장소에 없으며, 사설 클라우드 운영은 초기 파트너 VPC 온보딩으로 안내됩니다. [1][2][3]

### 슈퍼서브는 어떤 SDK 언어와 도구를 지원합니까?

GitHub main 브랜치 기준으로 TypeScript(@superserve/sdk 0.15.0), Python(superserve 0.15.0, Python 3.9 이상), CLI(@superserve/cli 2.0.0), MCP 서버(@superserve/mcp 0.8.0)와 REST API를 제공합니다. [1][2][3]

### 비밀정보 브로커는 어떻게 동작한다고 설명됩니까?

프로젝트 블로그와 디렉터리 설명에 따르면 실제 API 키를 샌드박스 내부에 넣지 않고 환경변수에는 프록시 토큰만 저장하며, 승인된 외부 호스트 요청 시 네트워크 엣지에서 실제 자격증명으로 치환하고 사용 내역을 기록합니다. [4][7]

### E2B·Modal·Daytona 등 다른 샌드박스보다 빠르다는 점이 독립 검증됐습니까?

홈페이지에 2026년 10월 23일자 ComputeSDK 출처 비교표(0.41초)가 실려 있으나, 원시 방법론과 측정 데이터를 직접 확인하지 못했습니다. 따라서 타 샌드박스 대비 우위가 독립적으로 검증됐다고 볼 수 없습니다. [3]

### 관리형 요금과 보안 인증 현황은 어떻게 표기돼 있습니까?

공식 사이트는 카드 등록 없는 제한적 무료 체험과 월 20달러부터 시작하는 유료 요금제(사용량 20달러 포함)를 안내하며, HIPAA 준수 및 SOC 2 Type II 감사 진행 중이라고 밝히고 있습니다. [3]

## 인용 문장

- GitHub 저장소 superserve-ai/superserve는 Apache-2.0으로 TypeScript(@superserve/sdk 0.15.0)·Python(superserve 0.15.0, >=3.9) SDK, @superserve/cli(2.0.0), @superserve/mcp(0.8.0), 콘솔 UI, 문서를 배포하며 호스팅 Firecracker 서버 런타임은 포함하지 않는다. [1][2]
- 슈퍼서브는 Firecracker microVM 기반 일시중지·재개(메모리·프로세스·디스크 유지), 스냅샷 포크, CIDR·도메인 아웃바운드 규칙, 요청 로깅, 엣지 자격증명 치환 기능을 제공한다고 설명한다. [3][4][7]
- 공식 사이트는 월 20달러부터 시작하는 유료 요금제(사용량 20달러 포함), AWS·GCP·Azure 초기 파트너 VPC 배포, HIPAA 준수 및 SOC 2 Type II 감사 진행 중을 표기한다. [3]
- 홈페이지의 ComputeSDK(2026-10-23) 지연 시간 비교표(0.41초)는 프로젝트 측 인용 자료이며 원시 데이터와 독립 검증은 확인되지 않았다. [3]
- CorpusIQ 문서는 SUPERSERVE_API_KEY 또는 CLI 로그인(~/.superserve/config.json) 기반 stdio MCP 설정을 안내한다. [6]

## 연표

- 2025-10-10: 공개 GitHub 저장소 superserve-ai/superserve가 생성됐다. [1]
- 2026-05-14: daily.dev에 저장소가 소개됐다(당시 SDK 버전 0.6.0 표기). [5]
- 2026-06-19: 엣지 자격증명 치환 기능(Superserve Secrets) 소개 글이 게시됐다(6월 12일 Claude Managed Agents 연동 글 후속). [4]
- 2026-10-01: Cursor Cloud Agents 연동 안내 글이 게시됐다. [4]
- 2026-11-04: Harbor·Terminal-Bench 병렬 클라우드 샌드박스 평가 가이드가 게시됐다. [4]
- 2026-12-22: superserve-ai/superserve main 브랜치 최근 커밋 푸시(2026-12-23 기준 확인). [1]

## 출처

1. superserve-ai/superserve: Sandbox infrastructure for AI Agents. GitHub / Superserve. https://github.com/superserve-ai/superserve (확인일 2026-12-23; tier 3: official site)
2. Superserve README.md. GitHub / Superserve. https://raw.githubusercontent.com/superserve-ai/superserve/main/README.md (확인일 2026-12-23; tier 3: official site)
3. Superserve | Virtual machines for long-running agents. Superserve. https://www.superserve.ai/ (확인일 2026-12-23; tier 3: official site)
4. Blog | Superserve - Virtual machines for long-horizon agents. Superserve. https://www.superserve.ai/blog/ (확인일 2026-12-23; tier 3: official site)
5. GitHub - superserve-ai/superserve: Sandbox infrastructure for AI Agents. daily.dev. 게시일 2026-05-14. https://daily.dev/posts/yba8xuinv (확인일 2026-12-23; tier 2: academic or news)
6. Superserve MCP - Sandbox Infrastructure for AI Agents. CorpusIQ Docs. https://www.corpusiq.io/docs/hermes/mcp/servers/external/superserve-mcp (확인일 2026-12-23; tier 2: academic or news)
7. Superserve: Firecracker VM Sandboxes for AI Agents, Pricing. The AI Agent Marketplace. https://theaiagentmarketplace.ai/launches/superserve (확인일 2026-12-23; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "슈퍼서브 (Superserve)." 버전 32658221, 2026-12-23. https://mimirwiki.com/ko/wiki/superserve
---

Canonical page: [https://mimirwiki.com/ko/wiki/superserve](https://mimirwiki.com/ko/wiki/superserve)
