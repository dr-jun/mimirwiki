---
title: "구글 앤티그래비티 (Google Antigravity)"
subtitle: "독립 데스크톱 앱, 편집기 연동, 내장 브라우저를 통해 코딩 작업을 에이전트에 위임하는 구글의 에이전틱 개발 플랫폼"
canonical_url: https://mimirwiki.com/ko/wiki/google-antigravity
language: ko
page_class: entity
revision_sha256: dfba56d43115bd4a64d512677989d3ff4e440886e95235e3c886358d02566149
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/google-antigravity.md
  txt: https://mimirwiki.com/ko/wiki/google-antigravity.txt
  json: https://mimirwiki.com/ko/wiki/google-antigravity.json
  jsonld: https://mimirwiki.com/ko/wiki/google-antigravity.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity
  ja: https://mimirwiki.com/ja/wiki/google-antigravity
  zh: https://mimirwiki.com/zh/wiki/google-antigravity
  es: https://mimirwiki.com/es/wiki/google-antigravity
  de: https://mimirwiki.com/de/wiki/google-antigravity
  fr: https://mimirwiki.com/fr/wiki/google-antigravity
  pt: https://mimirwiki.com/pt/wiki/google-antigravity
  ru: https://mimirwiki.com/ru/wiki/google-antigravity
  it: https://mimirwiki.com/it/wiki/google-antigravity
  hi: https://mimirwiki.com/hi/wiki/google-antigravity
  ar: https://mimirwiki.com/ar/wiki/google-antigravity
---

> Canonical page: [https://mimirwiki.com/ko/wiki/google-antigravity](https://mimirwiki.com/ko/wiki/google-antigravity)

# 구글 앤티그래비티 (Google Antigravity)

> 2025년 11월 20일 구글 개발자 블로그에서 처음 공개된 구글 앤티그래비티는 명령줄 도구(`agy`)를 다루는 기존 Google Antigravity CLI와 구분되는 상위 플랫폼 및 독립 앱입니다. 공식 변경 기록은 2026년 12월 11일 v2.40.0까지 갱신되었으며, 2026년 12월 14일(KST) 기준 루비 온 레일즈(Ruby on Rails) 공식 AI 평가에서 Gemini 4 Neon과 Antigravity 조합이 평균 과제 점수 69.6%를 기록했습니다.

구글 앤티그래비티(Google Antigravity)는 구글이 개발한 에이전틱(agentic) 소프트웨어 개발 플랫폼으로, 독립 데스크톱 앱과 편집기 연동, 터미널, 내장 브라우저 환경에서 코딩 작업을 AI 에이전트에 맡기고 진행 과정을 검증할 수 있도록 설계되었습니다.

**다른 이름:** Google Antigravity, Antigravity App

## 핵심 정보

- **개발사:** 구글 (Google) [7]
- **최초 공개:** 2025년 11월 20일 [7]
- **최근 변경 기록:** v2.40.0 (2026년 12월 11일) [3]
- **주요 실행 환경:** 독립 앱 · 편집기 · 터미널 · 브라우저 [1]
- **Rails 공식 평가(12/14):** 평균 69.6% (Gemini 4 Neon + Antigravity) [6]

## 기본 정보

- **플랫폼명:** Google Antigravity [1]
- **개발사:** 구글 (Google) [7]
- **분류:** 에이전틱 개발 플랫폼 [7]
- **최초 발표:** 2025년 11월 20일 [7]
- **최신 기록 버전:** v2.40.0 (2026년 12월 11일) [3]
- **관련 도구:** Google Antigravity CLI (agy) [2]

## 플랫폼 범위와 기존 CLI 문서와의 구분

2025년 11월 20일 구글이 발표한 구글 앤티그래비티(Google Antigravity)는 단순 코드 자동완성을 넘어 복잡한 개발 과제를 에이전트 중심으로 조율하는 개발 플랫폼입니다.[7] 독립 데스크톱 앱과 편집기 연동, 공통 에이전트 엔진을 통해 에이전트가 편집기·터미널·내장 브라우저 전반에서 스스로 계획을 세우고 코드를 실행·검증할 수 있습니다.[1][2][5][7]

별도 문서로 다루는 `google-antigravity-cli`가 명령줄 도구(`agy`)에 초점을 맞추는 반면, 구글 앤티그래비티는 상위 개발 플랫폼과 독립 앱, 공식 Codelabs 실습 및 브라우저 검증 기능 전반을 포괄합니다.[1][2][4][5]

## 브라우저 연동 기능과 2026년 12월 변경 기록

공식 브라우저 문서는 코딩 에이전트가 웹 애플리케이션과 직접 상호작용하며 화면 상태를 점검하고 프론트엔드 변경 사항을 검증하는 기능을 안내합니다.[5] 구글 Codelabs 공식 실습 과정도 독립 앱에서 작업 공간을 구성하고 에이전트 산출물을 검토하는 절차를 제공합니다.[4]

공식 변경 기록(Changelog)에는 2026년 12월 11일 자 v2.40.0 버전까지 지속적인 업데이트 내역이 등재되어 있습니다.[3]

## 루비 온 레일즈 공식 AI 코딩 에이전트 평가

루비 온 레일즈(Ruby on Rails) 공식 AI 페이지(`rubyonrails.org/ai`)는 레일즈의 규약과 풀스택 구조를 바탕으로 주요 모델과 코딩 에이전트 조합의 과제 수행 능력을 동적 순위표로 공개합니다.[6] 2026년 12월 14일(KST) 열람 시점 기준 Gemini 4 Neon과 Antigravity 조합은 평균 과제 점수 69.6%를 기록했습니다.[6]

해당 점수는 특정 모델(Gemini 4 Neon)과 에이전트(Antigravity)의 결합 구성을 레일즈 과제군에서 측정한 결과이므로, 다른 프레임워크나 타 모델 조합의 일반 성능과는 구분해 해석해야 합니다.[6]

## 미확정 일반화 성능 및 외부 도구 연동 약관

2026년 12월 14일 기준 레일즈 평가 결과가 다른 언어·개발 환경에서 동일하게 재현되는지는 확인되지 않았습니다. 또한 커뮤니티 사용담에서 언급되는 외부 도구 병행 연결의 공식 허용 범위나 계정 차단 기준 역시 공식 1차 문서에서 확정된 바 없습니다.[2][6]

## 자주 묻는 질문

### 구글 앤티그래비티와 기존 Google Antigravity CLI의 차이는 무엇인가요?

구글 앤티그래비티는 독립 데스크톱 앱·편집기 연동·브라우저 검증을 포함하는 상위 개발 플랫폼이며, Google Antigravity CLI는 터미널 명령줄 도구(agy)를 다루는 하위 구성 요소입니다. [1][2][7]

### 루비 온 레일즈 공식 AI 평가에서 확인된 수치는 무엇인가요?

2026년 12월 14일(KST) 열람 기준 Ruby on Rails 공식 AI 평가에서 Gemini 4 Neon과 Antigravity 조합의 평균 과제 점수는 69.6%였습니다. [6]

### 구글 앤티그래비티는 언제 공개되었으며 최신 버전은 무엇인가요?

2025년 11월 20일 구글 개발자 블로그를 통해 처음 발표되었으며, 공식 변경 기록에는 2026년 12월 11일 v2.40.0 항목이 게시되어 있습니다. [3][7]

### 에이전트는 어떤 작업 환경에 접근할 수 있나요?

구글 공식 소개와 문서에 따르면 에이전트는 코드 편집기, 터미널, 내장 브라우저를 넘나들며 과제를 계획·실행·검증할 수 있습니다. [1][5][7]

## 인용 문장

- 구글은 2025년 11월 20일 구글 개발자 블로그에서 편집기·터미널·브라우저 전반에서 에이전트가 과제를 수행하는 Google Antigravity를 발표했다. [1][5][7]
- Google Antigravity 공식 변경 기록은 2026년 12월 11일 v2.40.0 버전을 표시한다. [3]
- 2026년 12월 14일(KST) 열람 기준 Ruby on Rails 공식 AI 평가에서 Gemini 4 Neon과 Antigravity 조합은 평균 과제 점수 69.6%를 기록했다. [6]
- 구글은 Antigravity 플랫폼에 대해 공식 시작 문서, 브라우저 문서 및 Google Codelabs 실습 자료를 제공한다. [2][4][5]

## 연표

- 2025-11-20: 구글이 구글 개발자 블로그를 통해 에이전틱 개발 플랫폼 Google Antigravity 최초 공개. [7]
- 2026-12-11: Google Antigravity 공식 변경 기록에 v2.40.0 업데이트 항목 게시. [3]
- 2026-12-14: Ruby on Rails 공식 AI 평가에서 Gemini 4 Neon + Antigravity 조합 평균 69.6% 확인. [6]

## 출처

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (확인일 2026-12-14; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (확인일 2026-12-14; tier 3: official site)
3. Changelog (v2.40.0) - Google Antigravity Documentation. Google. 게시일 2026-12-11. https://antigravity.google/docs/changelog/ (확인일 2026-12-14; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (확인일 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (확인일 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (확인일 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. 게시일 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (확인일 2026-12-14; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "구글 앤티그래비티 (Google Antigravity)." 버전 dfba56d4, 2026-12-14. https://mimirwiki.com/ko/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/ko/wiki/google-antigravity](https://mimirwiki.com/ko/wiki/google-antigravity)
