---
title: "파이 롬 (Pi Roam)"
subtitle: "에렌딜이 공개한 실험 단계 오픈소스 다중 사용자 AI 에이전트 플랫폼"
canonical_url: https://mimirwiki.com/ko/wiki/pi-roam
language: ko
page_class: entity
revision_sha256: ec12843dc9f54ba74f8069870a5b6d9d5464f0504704ffe869466e340724c6b5
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ko/wiki/pi-roam.md
  txt: https://mimirwiki.com/ko/wiki/pi-roam.txt
  json: https://mimirwiki.com/ko/wiki/pi-roam.json
  jsonld: https://mimirwiki.com/ko/wiki/pi-roam.jsonld
translations:
  en: https://mimirwiki.com/wiki/pi-roam
  ja: https://mimirwiki.com/ja/wiki/pi-roam
  zh: https://mimirwiki.com/zh/wiki/pi-roam
  es: https://mimirwiki.com/es/wiki/pi-roam
  de: https://mimirwiki.com/de/wiki/pi-roam
  fr: https://mimirwiki.com/fr/wiki/pi-roam
  pt: https://mimirwiki.com/pt/wiki/pi-roam
  ru: https://mimirwiki.com/ru/wiki/pi-roam
  it: https://mimirwiki.com/it/wiki/pi-roam
  hi: https://mimirwiki.com/hi/wiki/pi-roam
  ar: https://mimirwiki.com/ar/wiki/pi-roam
---

> Canonical page: [https://mimirwiki.com/ko/wiki/pi-roam](https://mimirwiki.com/ko/wiki/pi-roam)

# 파이 롬 (Pi Roam)

> 파이 롬은 에렌딜이 2026-12-21 공개 알파로 발표한 실험 단계 오픈소스 다중 사용자 AI 에이전트 플랫폼으로, 기반 도구인 Pi 및 회사 에렌딜과 구분된다. 사용자가 통제하는 기기에서 실행해 브라우저로 공유·협업하며 플러그인을 확장할 수 있지만, 일반 운영체제는 아니며 알파 단계에서 샌드박싱이 빠져 있다.

파이 롬(Pi Roam)은 오스트리아 빈에 본사를 둔 공익법인 에렌딜(Earendil Inc.)이 2026-12-21 공개 알파로 선보인 오픈소스 AI 에이전트 협업 플랫폼·작업 환경이다. 공식 문서는 파이 롬을 "실험적인 에이전틱 운영체제 및 플랫폼(experimental agentic operating system and platform)"으로 설명하며, 일반 운영체제가 아니라 사용자 기기에서 실행해 브라우저로 접속하는 자체 호스팅 서버·플러그인 환경을 뜻한다. 파이 롬은 마리오 제흐너(Mario Zechner)가 만든 경량 오픈소스 에이전트 하네스 Pi와 Pi Durable 런타임, Chord 시스템 위에 구축되었다.

**다른 이름:** Pi Roam, Earendil Pi Roam, Pi agentic OS, @earendil-works/pi-roam

## 핵심 정보

- **공개 알파 출시일:** 2026-12-21 [3]
- **개발사 및 본사:** 에렌딜 (Earendil Inc., 공익법인, 오스트리아 빈) [1]
- **시드 투자:** 2,500만 달러 (USV, Accel, Balderton 주도) [1]
- **저장소 및 라이선스:** earendil-works/pi 모노레포(apps/roam), MIT 라이선스 (기준 2026-12-24) [7]
- **Pi Durable 주간 내려받기(CEO 주장):** 주 240만 회 (기준 2026-12-21) [1]

## 기본 정보

- **제품명:** 파이 롬 (Pi Roam, @earendil-works/pi-roam) [7]
- **단계:** 공개 알파 (실험적 에이전틱 운영체제·플랫폼) (기준 2026-12-24) [4]
- **공개일:** 2026-12-21 [3]
- **개발사:** Earendil Inc. (오스트리아 빈, 공익법인) [1]
- **주요 인물:** 콜린 데이먼드 해나(CEO·공동창업자), 아르민 로나허(공동창업자), 마리오 제흐너(Pi 개발자) [1]
- **기반 기술:** Pi, Pi Durable, Chord [3]
- **라이선스 (GitHub):** earendil-works/pi 루트 MIT 라이선스 (apps/roam 별도 LICENSE 없음) (기준 2026-12-24) [7]
- **GitHub 스타 (earendil-works/pi):** 129,349개 (포크 16,803개) (기준 2026-12-24) [7]
- **선택 유료 서비스:** Radius (추론 및 Roaming 연결, 알파 기간 Roaming 무료) [2]

## Pi, 파이 롬, 에렌딜의 구분

파이 롬, Pi, 에렌딜은 같은 생태계에 속하지만 서로 다른 대상을 가리킨다.[3][4]

| 구분 | 성격 | 역할 | 출처 |
| --- | --- | --- | --- |
| 에렌딜 (Earendil Inc.) | 기업 | 아르민 로나허(Armin Ronacher)와 콜린 데이먼드 해나(Colin Daymond Hanna)가 2025년 설립한 빈 본사 공익법인 | [1][2] |
| Pi (`earendil-works/pi`) | 오픈소스 도구·CLI | 마리오 제흐너(Mario Zechner)가 만든 경량·모델 비종속 AI 에이전트 하네스(Pi AI, Pi Durable, Pi CLI 포함) | [3][5][7] |
| 파이 롬 (`apps/roam`) | 실험 단계 플랫폼 | Pi Durable과 Chord 위에 구축해 2026-12-21 공개 알파로 출시한 브라우저 기반 다중 사용자 환경 | [3][4] |
| Radius | 선택형 유료 서비스 | 모델 추론과 기기 간 원격 연결(Roaming)을 제공하는 에렌딜의 상용 인프라 서비스 | [1][5] |

에렌딜은 2026-12-21 USV(Fred Wilson), Accel(Daniel Levine), Balderton Capital(Daniel Waterhouse)이 주도한 2,500만 달러 시드 투자를 함께 발표했다.[1][2] 보도상 엔젤 투자자에는 OpenClaw 개발자 피터 슈타인베르거(Peter Steinberger), 토비 뤼트케(Tobi Lütke), 칼 헨더슨(Cal Henderson) 등이 포함된다.[1][2] TechCrunch와 BeantownMV에 따르면 Pi 개발자 마리오 제흐너는 2026년 4월 Pi와 함께 에렌딜에 주요 이해관계자로 합류했다.[1][2]

## 파이 롬의 동작 방식과 구조

에렌딜 공식 문서는 파이 롬을 "실험적인 에이전틱 운영체제 및 플랫폼"이라고 정의한다.[4] 이는 Windows·macOS·Linux 같은 일반 컴퓨터 운영체제를 대체하는 소프트웨어가 아니라, 사용자가 관리하는 기기에서 서버(각 설치본을 Pi라고 부름)를 실행하고 대화·문서·인증 정보를 로컬에 보관하는 환경이다.[3][4] 데스크톱 앱과 PC·모바일 브라우저는 개방형 웹 프로토콜로 이 서버에 접속하며, 초대받은 사람은 별도 계정 없이 링크만으로 공유 세션에 참여할 수 있다.[2][3]

최소 기반을 제외한 거의 모든 기능은 플러그인(plugin)으로 구성되며 기본 코딩 앱, 데이터 유형, 에이전트 도구, 모델 제공자 역시 플러그인이다.[3][4] 플러그인은 `plugin.json`과 코드가 담긴 폴더 형태로 `pi-roam plugin install` 명령을 통해 npm·git·로컬 폴더에서 설치할 수 있고, 호스트 기기 권한을 가진 에이전트가 세션 중 플러그인을 직접 작성·수정해 반영할 수 있다.[3][4] 에렌딜은 내부 이슈 분류 봇, 글꼴 편집용 임시 공동 글리프 편집기, 프런트엔드 웹 협업, 프롬프트로 실시간 수정되는 사내 게임 등을 활용 사례로 소개했다.[1]

접근 권한은 계층형 작업공간(`Global`, 프로젝트, `sessions`)과 그 안의 객체(`things`)에 부여되는 역할(`Viewer`, `Participant`, `Editor`, `Admin`, `None`)로 제어한다.[4] 파이 롬은 Pi CLI를 대체하지 않으며, 에렌딜은 두 제품이 아직 동일하게 대응되지 않는다고 밝힌다.[3]

## Pi와 파이 롬의 라이선스 및 Radius 사업 모델

2026-12-24 GitHub 확인 결과 파이 롬은 별도 저장소 없이 `earendil-works/pi` 모노레포 내부의 `apps/roam` 디렉터리(`package.json` 기준 버전 `1.11.0`)에 포함되어 있다.[7] `earendil-works/pi` 저장소 루트 `LICENSE` 파일은 MIT 라이선스(`Copyright (c) 2026 Earendil Inc.`)이며, `apps/roam` 안에는 별도 `LICENSE` 파일이나 `package.json` 내 별도 `license` 필드가 없다.[7] 같은 날 기준 `earendil-works/pi` 저장소의 스타 수는 129,349개, 포크 수는 16,803개이다.[7]

Pi와 파이 롬은 구독료 없이 무료로 내려받아 자체 호스팅할 수 있고, 에렌딜은 선택형 유료 서비스인 Radius로 수익화를 추진한다.[2][5][6] Radius는 하나의 계정으로 여러 모델 추론을 제공하고 Roaming 기능으로 외부 기기나 다른 사용자와 파이 롬 서버를 연결해 준다.[2][5] BeantownMV는 공개 알파 기간 중 Roaming이 무료이며, 콜린 데이먼드 해나 CEO가 향후 백업·스토리지·원격 컴퓨팅 추가를 계획하면서도 Radius 없이 파이 롬이 계속 동작하도록 유지하겠다고 밝혔다고 보도했다.[2] 또한 TechCrunch에서 해나 CEO는 2026년 10월 공개한 장기 실행 에이전트용 Pi Durable이 주당 240만 회 내려받아지고 있다고 밝혔는데, 이는 독립 감사 근거가 기사에 제시되지 않은 CEO 측 주장이다.[1]

## 기반 도구 Pi 하네스를 다룬 외부 연구

2026년 공개된 아래 두 외부 연구는 2026-12-21 출시된 파이 롬 플랫폼 자체가 아니라 기반 도구인 Pi 하네스(harness)를 평가한 결과이다.[8][9]

- **Databricks 내부 벤치마크 (2026-07-08):** Databricks는 Python·Go·TypeScript·Scala·Rust로 구성된 수백만 줄 규모 자사 코드베이스에서 사람이 병합한 PR을 바탕으로 내부 평가를 구축하고, LLM 심판 대신 별도 테스트로 정답 여부를 채점했다.[9] 동일 모델과 동일 추론 강도에서 하네스(`Claude Code`/`Codex` 대비 `Pi`)만 바꿨을 때 일부 과제 비용이 2배 이상 차이 나면서도 품질은 유사했으며, Pi가 턴당 전달하는 컨텍스트가 약 3배 적었다고 밝혔다.[9]
- **HarnessTax 사전공개 논문 (`arXiv:2612.05657`, 2026-12-03):** Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, Ion Stoica, Matei Zaharia가 8개 모델과 3개 하네스(Claude Code, Codex, Pi)를 4개 벤치마크(SWE-bench Lite, Terminal-Bench 2.0·4.0, Terminal-Bench Science 0.1)에서 평가한 동료평가 전 사전공개 논문이다.[8] Terminal-Bench 4.0에서 Claude Fable 5 모델을 사용했을 때 Claude Code가 Pi보다 비용이 2.1배 높았으나 성공률에는 통계적으로 유의한 차이가 없었다고 보고했으며, 추가 비용의 상당 부분을 매 호출마다 다시 전송되는 시스템 프롬프트·미사용 도구 정의·누적 컨텍스트로 분석했다.[8]

TechCrunch는 DeepSeek, Cloudflare, Vercel, Hugging Face가 Pi 위에서 개발하고 있으며 Microsoft, Salesforce, Nvidia, Adobe가 Pi를 통합했다고 보도했다.[1] 다만 위 벤치마크 수치는 단일 사용자 코딩 과제 기준이며 파이 롬의 다중 사용자 서버 성능을 측정한 결과가 아니다.[8][9]

## 파이 롬 공개 알파의 한계와 미확인 사항

에렌딜은 2026-12-21 공개 알파 기준 파이 롬의 주요 한계를 다음과 같이 명시한다.[2][3]

- **샌드박싱 미지원:** 알파 단계 에이전트는 호스트 기기에 대한 전체 접근 권한(에렌딜 표현으로 "yolo mode")으로 실행된다. 파이 롬 내부의 역할(`Viewer`, `Participant`, `Editor`, `Admin`)은 작업공간 내 객체 접근만 제한할 뿐, 에이전트가 호스트 셸에서 실행하는 명령은 제한하지 못한다.[3][4]
- **플랫폼 격차:** Windows 데스크톱 빌드는 실험 단계로 macOS보다 뒤처져 있으며 Linux 데스크톱 앱은 아직 없고 웹 앱만 사용할 수 있다.[3]
- **기능 미완성:** 백업, 작업 예약 기능이 아직 포함되지 않았고 Pi CLI와 동등한 터미널 인터페이스도 아직 제공하지 않는다.[3]

2026-12-24 기준 향후 추가될 Radius 기능(백업·스토리지·원격 컴퓨팅)의 가격, 엔터프라이즈 보안 인증 여부, 파이 롬 자체에 대한 독립 벤치마크는 확인되지 않았다.[2]

## 자주 묻는 질문

### 파이 롬은 일반 컴퓨터 운영체제인가요?

아니요. 공식 문서는 파이 롬을 "실험적인 에이전틱 운영체제 및 플랫폼"으로 설명합니다. Windows·macOS·Linux를 대체하는 커널 운영체제가 아니라 사용자 기기에서 실행해 브라우저로 접속하는 자체 호스팅 서버 및 플러그인 환경입니다. [3][4]

### Pi, 파이 롬, 에렌딜은 어떻게 다른가요?

에렌딜(Earendil Inc.)은 빈 본사의 공익법인 개발사입니다. Pi는 마리오 제흐너가 만든 경량 오픈소스 에이전트 툴킷·CLI(2026년 4월 에렌딜 합류)이며, 파이 롬은 Pi Durable과 Chord 위에 구축해 2026-12-21 공개 알파로 출시한 다중 사용자 협업 플랫폼입니다. [1][3]

### 파이 롬의 GitHub 저장소와 라이선스는 무엇인가요?

2026-12-24 기준 파이 롬은 별도 저장소가 아닌 `earendil-works/pi` 모노레포의 `apps/roam` 디렉터리에 있습니다. 저장소 루트 라이선스는 MIT(`Copyright (c) 2026 Earendil Inc.`)이며 `apps/roam` 내부에는 별도 `LICENSE` 파일이 없습니다. [7]

### Claude Code 비용이 두 배였다는 연구와 Databricks 연구의 조건은 무엇인가요?

두 연구 모두 파이 롬이 아니라 기반 도구인 Pi 하네스를 시험했습니다. Databricks(2026-07-08)는 자사 수백만 줄 코드베이스 PR 과제에서 동일 모델·동일 추론 강도 기준 일부 과제 비용이 2배 이상 차이 났다고 밝혔고, 사전공개 논문 HarnessTax(`arXiv:2612.05657`, 2026-12-03)는 Terminal-Bench 4.0의 Claude Fable 5 조건에서 Claude Code가 Pi보다 2.1배 비쌌으나 성공률의 통계적 차이는 없었다고 보고했습니다. [8][9]

### 공개 알파 버전의 파이 롬에 샌드박싱이 적용되어 있나요?

아니요. 에렌딜은 2026-12-21 공개 알파에서 에이전트가 샌드박싱 없이 호스트 기기에 전체 접근 권한으로 실행된다고 밝혔습니다. 내부 역할 설정은 파이 롬 객체 접근만 제한하며 호스트 셸 명령은 제한하지 못합니다. [2][3]

## 인용 문장

- 오스트리아 빈의 공익법인 에렌딜은 2026-12-21 USV·Accel·Balderton 주도 2,500만 달러 시드 투자와 함께 파이 롬 공개 알파를 출시했다. [1][3]
- 공식 문서는 파이 롬을 브라우저로 접속하는 자체 호스팅 방식의 "실험적인 에이전틱 운영체제 및 플랫폼"으로 설명한다. [4]
- Pi 개발자 마리오 제흐너는 2026년 4월 에렌딜에 합류했고, 아르민 로나허는 공동창업자, 콜린 데이먼드 해나는 CEO이다. [1][2]
- 콜린 데이먼드 해나 에렌딜 CEO는 TechCrunch에 Pi Durable의 주간 내려받기 수가 240만 회라고 밝혔다. [1]
- 파이 롬의 소스 코드는 루트에 MIT 라이선스가 적용된 `earendil-works/pi` GitHub 저장소의 `apps/roam` 디렉터리에 있다. [7]
- 2026-12-03 사전공개 논문 HarnessTax(`arXiv:2612.05657`)는 Terminal-Bench 4.0의 Claude Fable 5 조건에서 Claude Code가 Pi보다 2.1배 비쌌고 성공률의 통계적 차이는 없었다고 보고했다. [8]

## 연표

- 2025-08-09: `earendil-works/pi` GitHub 저장소가 개설되었다. [7]
- 2026-04-01: TechCrunch와 BeantownMV 보도 기준 마리오 제흐너가 Pi와 함께 에렌딜에 합류한 달이다. [1][2]
- 2026-07-08: Databricks가 Pi, Claude Code, Codex 등 코딩 에이전트 하네스 내부 벤치마크를 공개했다. [9]
- 2026-12-03: 연구진이 Claude Code, Codex, Pi를 비교한 HarnessTax 사전공개 논문(`arXiv:2612.05657`)을 제출했다. [8]
- 2026-12-21: 에렌딜이 파이 롬 공개 알파를 출시하고 2,500만 달러 시드 투자를 발표했다. [1][3]

## 출처

1. Earendil releases Pi Roam, an open source agentic operating system. TechCrunch. 게시일 2026-12-21. https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/ (확인일 2026-12-24; tier 2: academic or news)
2. Earendil raises $25 million seed and opens Pi Roam to public testing. Seed Stories (Beantown Media Ventures). 게시일 2026-12-21. https://beantownmv.com/earendil-25m-seed-pi-roam/ (확인일 2026-12-24; tier 2: academic or news)
3. Pi Goes Roaming | Earendil. Earendil. 게시일 2026-12-21. https://earendil.com/posts/pi-roam/ (확인일 2026-12-24; tier 3: official site)
4. Pi Roam · Pi · Earendil Docs. Earendil. 게시일 2026-12-21. https://docs.earendil.com/pi/latest/roam (확인일 2026-12-24; tier 3: official site)
5. Pi: the agent harness that's yours. Earendil. https://pi.dev/ (확인일 2026-12-24; tier 3: official site)
6. Pi Roam: craft anything, with anyone, anywhere. Earendil. https://pi.dev/roam (확인일 2026-12-24; tier 3: official site)
7. GitHub - earendil-works/pi. GitHub / Earendil. https://github.com/earendil-works/pi (확인일 2026-12-24; tier 3: official site)
8. HarnessTax: How Much Does the Harness Matter for Coding Agents?. arXiv. 게시일 2026-12-03. https://arxiv.org/abs/2612.05657 (확인일 2026-12-24; tier 2: academic or news)
9. Benchmarking Coding Agents on Databricks' Multi-Million Line Codebase. Databricks. 게시일 2026-07-08. https://www.databricks.com/blog/benchmarking-coding-agents-databricks-multi-million-line-codebase (확인일 2026-12-24; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "파이 롬 (Pi Roam)." 버전 ec12843d, 2026-12-24. https://mimirwiki.com/ko/wiki/pi-roam
---

Canonical page: [https://mimirwiki.com/ko/wiki/pi-roam](https://mimirwiki.com/ko/wiki/pi-roam)
