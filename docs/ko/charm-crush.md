---
title: "크러시 (Crush)"
subtitle: "참브레이슬릿이 개발한 멀티 모델·LSP·MCP 지원 터미널 기반 AI 코딩 에이전트"
canonical_url: https://mimirwiki.com/ko/wiki/charm-crush
language: ko
page_class: entity
revision_sha256: 88b508e126692be5f64a50e25707ce4d9cb5016a89cad96d580c0e7b3ad51293
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/charm-crush.md
  txt: https://mimirwiki.com/ko/wiki/charm-crush.txt
  json: https://mimirwiki.com/ko/wiki/charm-crush.json
  jsonld: https://mimirwiki.com/ko/wiki/charm-crush.jsonld
translations:
  en: https://mimirwiki.com/wiki/charm-crush
  ja: https://mimirwiki.com/ja/wiki/charm-crush
  zh: https://mimirwiki.com/zh/wiki/charm-crush
  es: https://mimirwiki.com/es/wiki/charm-crush
  de: https://mimirwiki.com/de/wiki/charm-crush
  fr: https://mimirwiki.com/fr/wiki/charm-crush
  pt: https://mimirwiki.com/pt/wiki/charm-crush
  ru: https://mimirwiki.com/ru/wiki/charm-crush
  it: https://mimirwiki.com/it/wiki/charm-crush
  hi: https://mimirwiki.com/hi/wiki/charm-crush
  ar: https://mimirwiki.com/ar/wiki/charm-crush
---

> Canonical page: [https://mimirwiki.com/ko/wiki/charm-crush](https://mimirwiki.com/ko/wiki/charm-crush)

# 크러시 (Crush)

> macOS·Linux·Windows·Android·BSD 환경을 지원하는 정적 링크 바이너리로 배포되는 크러시는 기본 터미널 UI(TUI)와 헤드리스 실행, 세션 중 모델 전환, 프로젝트별 다중 세션을 제공한다. 2026년 12월 10일 UTC(한국 시각 12월 11일) 공개된 v1.0.0에서는 사용자가 `ctrl+t`로 키보드 입력을 넘겨받을 수 있는 대화형 터미널, 최근 대화 원문을 유지하는 컨텍스트 압축, 공식 문서 사이트(`crush.charm.land`)가 도입됐으며 FSL-1.1-MIT 라이선스를 적용한다.

크러시(Crush)는 참브레이슬릿(Charmbracelet, Inc.)이 개발한 터미널 기반 AI 코딩 에이전트로, 개발자가 선택한 대규모 언어 모델(LLM), 언어 서버 프로토콜(LSP), 모델 컨텍스트 프로토콜(MCP) 도구를 로컬 코드베이스와 셸 작업 흐름에 연결한다.

**다른 이름:** Crush, Charm Crush, charmbracelet/crush

## 핵심 정보

- **개발사:** 참브레이슬릿 (Charmbracelet, Inc.) [6]
- **v1.0.0 공개:** 2026년 12월 10일 15:43 UTC [1]
- **라이선스:** FSL-1.1-MIT (공개 2년 후 MIT 추가 적용) [6]
- **확장 규격:** LSP, MCP (http/stdio/sse), Channels [2]
- **지원 환경:** macOS, Linux, Windows, BSD, Android [2]

## 기본 정보

- **개발사:** Charmbracelet, Inc. [6]
- **분류:** 터미널 기반 AI 코딩 에이전트 (TUI/CLI) [1]
- **v1.0.0 출시:** 2026년 12월 10일 UTC [1]
- **라이선스:** FSL-1.1-MIT [6]
- **모델 지원:** 멀티 모델 · OpenAI/Anthropic 호환 API [2]
- **공식 문서:** crush.charm.land [1]

## 핵심 구조와 지원 환경

참(Charm) 터미널 생태계를 기반으로 제작된 크러시(Crush)는 기본 터미널 사용자 인터페이스(TUI)와 헤드리스 모드를 모두 지원하는 정적 링크 바이너리 코딩 에이전트다.[1][2] 특정 모델 제공사에 종속되지 않고 다양한 LLM과 OpenAI·Anthropic 호환 API를 연결할 수 있으며, 같은 작업 세션 안에서 대화 맥락을 유지한 채 모델을 전환하거나 프로젝트별로 여러 세션을 관리할 수 있다.[2][3]

코드 분석을 위한 언어 서버 프로토콜(LSP), `http`·`stdio`·`sse` 방식의 모델 컨텍스트 프로토콜(MCP) 서버 연동, 클로드 채널스(Claude Channels) 기반 실시간 이벤트 수신을 지원한다.[2] macOS, Linux, Windows(PowerShell·WSL), Android, FreeBSD, OpenBSD, NetBSD를 지원하며 Homebrew, npm, Winget, Arch AUR, FreeBSD pkg, `go install` 등으로 설치할 수 있다.[2][7]

## v1.0.0 주요 기능: 대화형 터미널과 컨텍스트 압축

2026년 12월 10일 15:43 UTC(한국 시각 12월 11일 00:43) 공개된 v1.0.0은 전용 공식 문서 사이트(`crush.charm.land`)와 함께 편집기 위에 도킹되는 실제 대화형 터미널을 도입했다.[1][3] 에이전트가 `git commit`, 파이썬 REPL, `gh auth login`, 전체 화면 TUI 같은 대화형 프로그램을 직접 조작할 수 있으며, 커밋 메시지 작성이나 비밀번호·2단계 인증 입력 등 사람이 개입해야 할 순간에는 `ctrl+t`로 키보드 제어권을 넘겨받았다가 다시 에이전트에 돌려줄 수 있다.[1]

장시간 세션을 위한 컨텍스트 압축(compaction)도 개편됐다. 크러시는 최근 대화의 원문을 그대로 유지(기본값 컨텍스트 창의 15%, `compaction tail-tokens`로 조정 가능)하고 그 이전 대화만 요약하며, 오래된 도구 출력은 축약하고 전체 대화 원문은 로컬 파일에 보관한다. 필요 시 압축 전후의 결정 사항을 기억하는 `observe-memory` 옵션도 설정할 수 있다.[1][4]

## 도구 승인 정책과 라이선스

크러시는 기본적으로 도구 실행 전에 사용자 승인을 확인하며, 설정 파일과 권한 옵션을 통해 자동 승인 범위를 조정할 수 있다.[4][5]

크러시 v1.0.0은 참브레이슬릿(Copyright 2025-2026)이 적용한 기능적 소스 라이선스 1.1 MIT 전환 조건(`FSL-1.1-MIT`)으로 배포된다.[6] 이 라이선스에 따라 각 버전은 공개일로부터 2년이 지나면 해당 버전에 MIT 라이선스 조건이 추가로 적용된다.[6]

## 미확인 사항

공식 릴리스 노트와 문서는 기능 구성, 설정 옵션, 플랫폼별 설치 방법을 자세히 안내한다.[1][2][4][7] 다만 2026년 12월 13일 기준 운영체제·연결 모델별 실제 코딩 작업 성공률과 대규모 프로젝트에서 대화 요약 압축이 성능에 미치는 정량적 영향은 독립적으로 확인되지 않았다.[1][4]

## 자주 묻는 질문

### 참브레이슬릿의 크러시(Crush)는 어떤 도구인가요?

macOS·Linux·Windows·Android·BSD 터미널에서 사용자가 선택한 LLM, LSP, MCP 서버를 프로젝트 코드베이스와 연결해 쓰는 AI 코딩 에이전트입니다. [1][2]

### 크러시 v1.0.0의 대화형 터미널 기능은 어떻게 작동하나요?

편집기 위에 실제 대화형 터미널 패널이 배치돼 에이전트가 git commit이나 gh auth login 같은 프로그램을 실행할 수 있으며, 사용자는 언제든 ctrl+t로 키보드 입력을 넘겨받거나 다시 맡길 수 있습니다. [1]

### 긴 작업 세션의 문맥 관리는 어떻게 이뤄지나요?

v1.0.0 압축 기능은 최근 대화 일정 구간(기본 15%)의 원문을 유지하고 이전 대화만 요약하며, 오래된 도구 출력을 줄이고 전체 원문은 별도 파일에 저장합니다. [1][4]

### 크러시 v1.0.0의 라이선스는 무엇인가요?

FSL-1.1-MIT(Functional Source License 1.1, MIT Future License)가 적용되며, 각 버전 공개 후 2년이 지나면 해당 버전에 MIT 라이선스 조건이 추가로 적용됩니다. [6]

## 인용 문장

- 참브레이슬릿은 2026년 12월 10일 15:43 UTC에 정적 링크 크로스플랫폼 터미널 AI 코딩 에이전트 크러시 v1.0.0을 공개했다. [1][2]
- 크러시 v1.0.0은 에이전트가 실행한 대화형 터미널의 키보드 입력을 사용자가 ctrl+t로 넘겨받고 되돌려줄 수 있는 기능을 도입했다. [1]
- 크러시는 세션 중 모델 전환, LSP 컨텍스트, MCP 서버(http·stdio·sse) 연동 및 최근 대화 원문을 보존하는 세션 압축 기능을 제공한다. [1][2][4]
- 크러시 v1.0.0은 공개 2년 뒤 해당 버전에 MIT 조건이 추가 적용되는 FSL-1.1-MIT 라이선스를 사용한다. [6]

## 연표

- 2026-12-10: 참브레이슬릿이 GitHub에 크러시 v1.0.0을 공개(15:43 UTC)하고 대화형 터미널, 컨텍스트 압축, 공식 문서 사이트(crush.charm.land)를 선보였다. [1][3]

## 출처

1. Release v1.0.0 (charmbracelet/crush). GitHub (Charmbracelet). 게시일 2026-12-10. https://github.com/charmbracelet/crush/releases/tag/v1.0.0 (확인일 2026-12-13; tier 3: official site)
2. Crush v1.0.0 README.md. GitHub (Charmbracelet). 게시일 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/README.md (확인일 2026-12-13; tier 3: official site)
3. Getting Started with Crush. Charmbracelet Documentation. https://crush.charm.land/getting-started/ (확인일 2026-12-13; tier 3: official site)
4. Configuration Options and Compaction. Charmbracelet Documentation. https://crush.charm.land/configuration/options/ (확인일 2026-12-13; tier 3: official site)
5. Tool Permissions. Charmbracelet Documentation. https://crush.charm.land/configuration/permissions/ (확인일 2026-12-13; tier 3: official site)
6. Crush v1.0.0 LICENSE.md (FSL-1.1-MIT). GitHub (Charmbracelet). 게시일 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/LICENSE.md (확인일 2026-12-13; tier 3: official site)
7. Installation Guide. Charmbracelet Documentation. https://crush.charm.land/installation/ (확인일 2026-12-13; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "크러시 (Crush)." 버전 88b508e1, 2026-12-13. https://mimirwiki.com/ko/wiki/charm-crush
---

Canonical page: [https://mimirwiki.com/ko/wiki/charm-crush](https://mimirwiki.com/ko/wiki/charm-crush)
