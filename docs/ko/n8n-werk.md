---
title: "엔에이트엔 워크 (n8n Werk)"
subtitle: "n8n Labs가 Apache-2.0 라이선스로 공개한 오픈소스 데스크톱 에이전트 개발 작업공간(리서치 프리뷰)"
canonical_url: https://mimirwiki.com/ko/wiki/n8n-werk
language: ko
page_class: entity
revision_sha256: 802e5c0b1103b533fa08cf5f3d2e8ceea011a568ee1e982d4bfe2bfa442a32aa
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/n8n-werk.md
  txt: https://mimirwiki.com/ko/wiki/n8n-werk.txt
  json: https://mimirwiki.com/ko/wiki/n8n-werk.json
  jsonld: https://mimirwiki.com/ko/wiki/n8n-werk.jsonld
translations:
  en: https://mimirwiki.com/wiki/n8n-werk
  ja: https://mimirwiki.com/ja/wiki/n8n-werk
  zh: https://mimirwiki.com/zh/wiki/n8n-werk
  es: https://mimirwiki.com/es/wiki/n8n-werk
  de: https://mimirwiki.com/de/wiki/n8n-werk
  fr: https://mimirwiki.com/fr/wiki/n8n-werk
  pt: https://mimirwiki.com/pt/wiki/n8n-werk
  ru: https://mimirwiki.com/ru/wiki/n8n-werk
  it: https://mimirwiki.com/it/wiki/n8n-werk
  hi: https://mimirwiki.com/hi/wiki/n8n-werk
  ar: https://mimirwiki.com/ar/wiki/n8n-werk
---

> Canonical page: [https://mimirwiki.com/ko/wiki/n8n-werk](https://mimirwiki.com/ko/wiki/n8n-werk)

# 엔에이트엔 워크 (n8n Werk)

> 엔에이트엔 워크(n8n Werk, n8n-io/werk)는 n8n Labs가 Apache-2.0 라이선스로 공개한 오픈소스 데스크톱 에이전트 작업공간(리서치 프리뷰)으로, 기존 워크플로 플랫폼 n8n 및 n8n Assistant와 구분되는 별도 제품이다. 2026년 12월 10일 생성된 TypeScript 저장소는 2026년 12월 25일 기준 스타 750개, 포크 65개, 커밋 1,785개를 기록하며 최신 릴리스는 v0.1.103(2026-12-25)이다. 병렬 Git 워크트리 스레드, 변경 검토 후 반영, 다이어그램·클릭형 프로토타입, 백그라운드 봇, 자체 모델 키 연동을 제공한다. Windows x64 기반 PR #246이 2026년 12월 24일 병합되어 v0.1.103에서는 macOS·Linux AppImage·Windows setup.exe를 함께 배포하며, 공식 이용약관은 Apache-2.0 권리를 제한하지 않는다고 명시한다.

엔에이트엔 워크(n8n Werk, github.com/n8n-io/werk)는 독일 베를린 소재 n8n Labs(n8n GmbH)가 2026년 12월 Apache-2.0 라이선스로 공개한 오픈소스 데스크톱 코딩 에이전트 작업공간(초기 리서치 프리뷰)이다. 기존의 노드 기반 워크플로 자동화 플랫폼 n8n과는 별개 제품으로, 자체 에이전트 하네스·Git 워크트리 기반 병렬 스레드·시각적 다이어그램 및 프로토타입·반복 실행 자율 봇을 지원한다.

**다른 이름:** n8n Werk, Werk, n8n-io/werk

## 핵심 정보

- **개발·단계:** n8n Labs(n8n GmbH, 베를린), 초기 리서치 프리뷰 [5]
- **라이선스·약관:** Apache-2.0, Werk 이용약관은 Apache-2.0 권리를 제한하지 않음 [5]
- **최신 릴리스 (2026-12-25):** v0.1.103 (13:24 UTC; macOS, Linux AppImage, Windows setup.exe) (기준 2026-12-25) [2]
- **GitHub 지표 (2026-12-25):** 스타 750개, 포크 65개, 커밋 1,785개, 열린 이슈 30개 (TypeScript) (기준 2026-12-25) [1]
- **Windows x64 (PR #246):** 2026-12-24 22:15 UTC 병합 완료 (v0.1.102부터 반영) (기준 2026-12-25) [6]

## 기본 정보

- **제품명:** n8n Werk (저장소: n8n-io/werk) [1]
- **개발사:** n8n Labs / n8n GmbH (독일 베를린) [5]
- **개발 단계:** 리서치 프리뷰 (Research Preview) [5]
- **저장소 생성일:** 2026년 12월 10일 [1]
- **주 언어:** TypeScript [1]
- **소스 라이선스:** Apache License 2.0 [1]
- **최신 릴리스:** v0.1.103 (2026년 12월 25일) (기준 2026-12-25) [2]
- **GitHub 현황 (2026-12-25):** 스타 750, 포크 65, 커밋 1,785 (기준 2026-12-25) [1]
- **배포 파일 (v0.1.103):** macOS(.dmg/.zip), Linux x86_64(.AppImage), Windows x64(setup.exe), CLI(.tgz) [2]

## 기존 n8n 워크플로 플랫폼과의 구분

n8n Werk는 기존의 노드 기반 워크플로 자동화 플랫폼 `n8n`이나 자연어로 n8n 워크플로를 생성·수정하는 엔터프라이즈용 `n8n Assistant`와는 **별개 제품**이다.[8] **n8n Labs**가 초기 **리서치 프리뷰**로 공개한 독립형 데스크톱 작업공간으로, 노드 연결 대신 코딩 에이전트 협업과 자율 봇 실행에 초점을 맞춘다.[5][7][8]

GitHub 저장소 설명은 Werk를 "자체 SoTA 하네스와 자율 봇을 갖춘 오픈소스 에이전트 작업공간"으로 소개한다(SoTA 표현은 프로젝트 자체 설명이며 독립 벤치마크로 검증된 수치는 아니다).[1]

## 주요 기능과 자체 모델 연결 방식

저장소와 Create With(2026년 12월 21일), AIAgentsList의 독립 소개에 따르면 주요 기능은 다음과 같다.[1][7][8]

- **Git 워크트리 병렬 스레드:** 독립된 Git 워크트리에서 여러 코딩 작업을 동시에 수행하고, 반영 전 변경 사항을 검토할 수 있다.[7][8]
- **수정 가능한 자체 하네스:** 외부 CLI 래퍼에만 의존하지 않고 자체 에이전트 하네스를 내장해 동작 방식을 바꿀 수 있다.[1][7][8]
- **시각 산출물·자율 봇:** 다이어그램과 클릭 가능한 프로토타입 같은 시각적 결과를 생성하고, 반복 작업은 백그라운드 자율 봇에 맡길 수 있다.[1][7][8]
- **자체 모델 구독·키 연동:** 사용자가 직접 Claude·ChatGPT 등 모델 공급자 API 키나 구독 계정을 연결해 사용한다.[7][8]

## Apache-2.0 라이선스와 Werk 이용약관

`n8n-io/werk` 소스 코드는 **Apache License 2.0**으로 배포된다.[1] n8n GmbH가 운영하는 **Werk 이용약관(Werk Terms of Use, 2026년 12월 21일 최종 갱신)**은 n8n이 배포하는 앱과 관련 서비스에 적용되지만, 본문에 **"본 약관의 어떤 조항도 Apache-2.0 라이선스가 부여하는 권리를 제한하지 않는다"**고 명시한다.[5]

## 2026년 12월 릴리스, 저장소 지표 및 PR #246 상태

**2026년 12월 25일(23:00 UTC)** 기준 `n8n-io/werk` 저장소(12월 10일 생성)는 **스타 750개, 포크 65개, 열린 이슈 30개, 커밋 1,785개**를 기록하고 있으며 거의 매일 새 버전을 배포 중이다.[1][2]

| 시점 / 버전 | 시각 (UTC) | 주요 내용 |
| --- | --- | --- |
| **v0.1.100** | 2026-12-23 09:52 | 다이어그램 메뉴 겹침 수정, Ubuntu 24.04+ Linux AppImage AppArmor 프로필 지원, `worktree_created` 텔레메트리 [4] |
| **v0.1.101** | 2026-12-24 12:49 | Windows 병합 직전 데스크톱·코어 업데이트 [3] |
| **PR #246 병합** | 2026-12-24 22:15 | **Windows x64 기반**, 플랫폼 어댑터, CI 스모크 테스트, 제한 샌드박스 및 WSL 2 코어 병합 완료 [6] |
| **v0.1.102** | 2026-12-24 22:39 | PR #246 반영 첫 릴리스(Windows 설치 파일 포함) [2] |
| **v0.1.103 (최신)** | 2026-12-25 13:24 | 모드 작성 개선·읽기 전용 MCP 접근, 성능 최적화, 보드 리뷰 트리거; `mac.dmg`, `linux-x86_64.AppImage`, `setup.exe` 동시 배포 [2] |

AIAgentsList 등 일부 기존 소개 페이지는 여전히 macOS·Linux 전용(Windows 미적합)으로 적고 있으나, 이는 12월 24일 PR #246 병합과 Windows 설치 파일 배포 이전 상태를 반영한 것이다.[2][6][7]

## 미확인 사항 및 리서치 프리뷰 한계

2026년 12월 25일 기준 확인되지 않은 사항은 다음과 같다.

- **상용 클라우드·팀 버전 일정:** n8n Werk의 정식 호스팅·팀·엔터프라이즈 유료 버전 출시 일정과 가격 정책은 확인되지 않았다.[7]
- **독립 보안 감사·벤치마크:** 제3자 대규모 보안 감사나 타 코딩 에이전트와의 독립 성능 벤치마크 결과는 확인되지 않았다.[7]
- **운영 안정성:** 공식 이용약관과 독립 소개 모두 초기 **리서치 프리뷰** 단계로, 안정화된 상용 지원 릴리스가 아님을 명시한다.[5][7][8]

## 자주 묻는 질문

### n8n Werk는 기존 n8n 자동화 도구와 무엇이 다른가요?

n8n Werk는 노드 기반 워크플로 자동화 플랫폼 n8n이나 n8n Assistant와 별개 제품으로, 병렬 AI 코딩 에이전트 협업·자체 하네스·시각 프로토타입·자율 봇을 한데 모은 데스크톱 작업공간입니다. [1][8]

### 라이선스와 Werk 이용약관은 충돌하지 않나요?

충돌하지 않습니다. 소스 코드는 Apache-2.0 라이선스로 공개되어 있으며, 2026년 12월 21일 갱신된 n8n GmbH의 Werk 이용약관도 Apache-2.0이 부여하는 권리를 제한하지 않는다고 명시합니다. [1][5]

### Windows에서도 n8n Werk를 사용할 수 있나요?

네. Windows x64 기반과 WSL 2 코어를 포함한 PR #246이 2026년 12월 24일 병합되었으며, 최신 v0.1.103 릴리스(2026-12-25)에 Windows용 setup.exe 설치 파일이 macOS·Linux AppImage와 함께 포함되어 있습니다. [2][6]

### 2026년 12월 25일 기준 최신 버전과 GitHub 지표는 어떠한가요?

최신 릴리스는 v0.1.103(2026-12-25 13:24 UTC)이며, 같은 날 23:00 UTC 기준 저장소 지표는 스타 750개, 포크 65개, 열린 이슈 30개, 커밋 1,785개입니다. [1][2]

### n8n Werk는 기업 실무에 바로 도입할 수 있는 정식 버전인가요?

아닙니다. 공식 약관과 독립 자료 모두 초기 리서치 프리뷰 단계로 명시하며, 상용 클라우드 출시 일정과 독립 보안 감사는 아직 확인되지 않았습니다. [5][7][8]

## 인용 문장

- n8n Werk(github.com/n8n-io/werk)는 n8n Labs가 Apache-2.0 라이선스로 공개한 오픈소스 데스크톱 에이전트 작업공간(리서치 프리뷰)으로 기존 n8n 워크플로 플랫폼과 별개다. [1][5][8]
- n8n Werk 이용약관(2026-12-21 갱신)은 Apache-2.0 라이선스가 부여하는 권리를 제한하지 않는다고 명시한다. [5]
- 2026년 12월 25일 기준 n8n-io/werk는 스타 750개, 포크 65개, 커밋 1,785개를 기록하며 최신 릴리스는 v0.1.103(2026-12-25 13:24 UTC)이다. [1][2]
- Windows x64 기반·WSL 2 코어를 담은 PR #246이 2026년 12월 24일 병합되었고, v0.1.103은 macOS·Linux AppImage·Windows setup.exe 설치 파일을 함께 제공한다. [2][6]
- 2026년 12월 25일 기준 제3자 보안 감사, 독립 성능 벤치마크, 상용 클라우드 버전 출시 일정은 확인되지 않았다. [7]

## 연표

- 2026-12-10: GitHub에 n8n-io/werk TypeScript 저장소가 Apache-2.0 라이선스로 생성되었다. [1]
- 2026-12-21: Create With가 오픈소스 공개를 보도하고 n8n이 Werk 이용약관을 갱신했다. [5][8]
- 2026-12-23: v0.1.100 릴리스(Linux AppImage AppArmor 지원 등) 배포 및 Windows x64 PR #246 개설. [4][6]
- 2026-12-24: v0.1.101 배포(12:49 UTC), Windows x64·WSL 2 PR #246 병합(22:15 UTC), v0.1.102 배포(22:39 UTC). [2][3][6]
- 2026-12-25: 모드 작성 기능·읽기 전용 MCP 접근·다중 플랫폼 설치 파일을 담은 v0.1.103(13:24 UTC)이 배포되었다. [2]

## 출처

1. n8n-io/werk 저장소. GitHub (n8n Labs). 게시일 2026-12-10. https://github.com/n8n-io/werk (확인일 2026-12-25; tier 3: official site)
2. Releases (최신 v0.1.103) · n8n-io/werk. GitHub (n8n Labs). 게시일 2026-12-25. https://github.com/n8n-io/werk/releases (확인일 2026-12-25; tier 3: official site)
3. Release n8n Werk 0.1.101. GitHub (n8n Labs). 게시일 2026-12-24. https://github.com/n8n-io/werk/releases/tag/v0.1.101 (확인일 2026-12-25; tier 3: official site)
4. Release n8n Werk 0.1.100. GitHub (n8n Labs). 게시일 2026-12-23. https://github.com/n8n-io/werk/releases/tag/v0.1.100 (확인일 2026-12-25; tier 3: official site)
5. n8n Werk Terms of Use. n8n GmbH. 게시일 2026-12-21. https://n8n.io/legal/werk-terms-of-use/ (확인일 2026-12-25; tier 3: official site)
6. PR #246: Windows x64 foundation, platform adapters, CI smoke test, and WSL 2 core. GitHub (n8n Labs). 게시일 2026-12-24. https://github.com/n8n-io/werk/pull/246 (확인일 2026-12-25; tier 3: official site)
7. n8n Werk: Open-Source Agent Workspace (Research Preview). AIAgentsList. https://www.aiagentslist.io/agents/n8n-werk (확인일 2026-12-25; tier 2: academic or news)
8. n8n Open-Sources n8n Werk for Parallel Agent Coding. Create With. 게시일 2026-12-21. https://createwith.com/tool/n8n/updates/n8n-open-sources-n8n-werk-for-parallel-agent-coding (확인일 2026-12-25; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "엔에이트엔 워크 (n8n Werk)." 버전 802e5c0b, 2026-12-25. https://mimirwiki.com/ko/wiki/n8n-werk
---

Canonical page: [https://mimirwiki.com/ko/wiki/n8n-werk](https://mimirwiki.com/ko/wiki/n8n-werk)
