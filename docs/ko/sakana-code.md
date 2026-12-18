---
title: "사카나 코드"
subtitle: "사카나 AI가 공개한 오픈소스 코딩 에이전트 하네스"
canonical_url: https://mimirwiki.com/ko/wiki/sakana-code
language: ko
page_class: entity
revision_sha256: 7f536656428b8b4b7fbdda737c5b72c644336dd847c5f9bbcdd41ea3e997c883
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/sakana-code.md
  txt: https://mimirwiki.com/ko/wiki/sakana-code.txt
  json: https://mimirwiki.com/ko/wiki/sakana-code.json
  jsonld: https://mimirwiki.com/ko/wiki/sakana-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/sakana-code
  ja: https://mimirwiki.com/ja/wiki/sakana-code
  zh: https://mimirwiki.com/zh/wiki/sakana-code
  es: https://mimirwiki.com/es/wiki/sakana-code
  de: https://mimirwiki.com/de/wiki/sakana-code
  fr: https://mimirwiki.com/fr/wiki/sakana-code
  pt: https://mimirwiki.com/pt/wiki/sakana-code
  ru: https://mimirwiki.com/ru/wiki/sakana-code
  it: https://mimirwiki.com/it/wiki/sakana-code
  hi: https://mimirwiki.com/hi/wiki/sakana-code
  ar: https://mimirwiki.com/ar/wiki/sakana-code
---

> Canonical page: [https://mimirwiki.com/ko/wiki/sakana-code](https://mimirwiki.com/ko/wiki/sakana-code)

# 사카나 코드

> 사카나 AI는 개발자와 비개발자 모두가 로컬 코드와 문서를 분석하고, 사용자 승인 아래 명령어를 실행하며, 스프레드시트와 문서에서 출처가 포함된 보고서와 차트를 생성할 수 있도록 사카나 코드를 선보였다. 핵심 엔진과 CLI는 아파치 2.0(Apache 2.0) 라이선스로 깃허브에 공개됐으며 제어 루프, 도구 모음, UI, 편집 가능한 시스템 프롬프트, 웹어셈블리(WebAssembly) 미들웨어를 플러그인으로 교체할 수 있다. 소프트웨어 자체는 오픈소스이지만 기본 모델인 후구 맥스 v2 호출에는 사카나 API 플랫폼 가입과 토큰당 과금이 필요하며, 2027년 1월 31일까지 10달러 무료 크레딧이 제공된다.

사카나 코드(Sakana Code)는 사카나 AI(Sakana AI)가 2026년 12월 15일 공개한 오픈소스 확장형 코딩 에이전트 하네스로, 데스크톱 앱과 명령줄 인터페이스(CLI)를 제공하며 기본 오케스트레이션 모델로 후구 맥스 v2(Fugu Max v2)와 연동된다.

**다른 이름:** Sakana Code, SakanaCode

## 핵심 정보

- **개발사:** 사카나 AI (Sakana AI) [1]
- **공개일:** 2026년 12월 15일 [1]
- **라이선스:** Apache 2.0 (핵심 엔진 및 CLI) [1]
- **기본 모델:** Fugu Max v2 (사카나 API 플랫폼) [1]
- **지원 플랫폼:** macOS 데스크톱 앱, macOS·Linux CLI (Windows 지원 예정) [1]

## 기본 정보

- **개발사:** 사카나 AI [1]
- **최초 공개:** 2026년 12월 15일 [1]
- **저장소:** github.com/SakanaAI/SakanaCode [2]
- **라이선스:** Apache 2.0 [2]
- **기본 모델:** Fugu Max v2 [1]
- **API 요금:** 100만 토큰당 입력 $1.00 / 출력 $4.50 / 캐시 입력 $0.10 [4]

## 개요 및 구조

사카나 코드는 소프트웨어 개발과 문서 분석 작업 전반에서 언어 모델을 조율하도록 설계된 코딩 에이전트 하네스다. 사카나 AI가 2026년 12월 15일 공개했으며, macOS용 데스크톱 애플리케이션과 macOS·Linux용 명령줄 인터페이스(CLI)로 제공된다. Windows 지원은 향후 계획으로 안내됐다. 핵심 엔진과 CLI 소스코드는 아파치 2.0 라이선스 아래 공식 깃허브 저장소(SakanaAI/SakanaCode)에 공개됐으며, 제어 루프와 도구 모음, 사용자 인터페이스(UI), 편집 가능한 시스템 프롬프트, 웹어셈블리(WebAssembly) 기반 미들웨어를 플러그인 방식으로 교체하거나 확장할 수 있다.[1][2][5]

## 주요 기능과 활용

사카나 코드는 소스코드 읽기와 편집에 그치지 않고 로컬 파일 분석, 사용자 승인을 거친 셸 명령어 실행, 문서와 스프레드시트 기반의 출처 포함 보고서 및 차트 생성을 지원한다. 사카나 AI 공식 발표와 일본 IT 매체 보도에 따르면 데스크톱 앱은 구글 드라이브(Google Drive) 파일 가져오기도 지원해, 개발자가 아닌 사용자도 클라우드 문서와 로컬 작업 폴더를 함께 다룰 수 있다. 실행 권한 확인과 시스템 프롬프트 편집 기능을 통해 에이전트의 작업 범위를 사용자가 직접 통제하도록 설계했다.[1][5][6]

## 기본 모델과 API 요금

사카나 코드의 기본 오케스트레이션 모델은 2026년 9월 처음 공개된 후구 맥스(Fugu Max)의 후속판인 후구 맥스 v2(Fugu Max v2)다. 여기서 오픈소스 하네스 소프트웨어와 유료 호스팅 모델 서비스를 구분할 필요가 있다. 사카나 코드 자체는 아파치 2.0으로 공개됐지만, 후구 맥스 v2를 호출하려면 사카나 API 플랫폼 계정이 필요하며 사용량에 따라 요금이 부과된다. 사카나 API 플랫폼 모델 목록 기준 후구 맥스 v2 요금은 100만 토큰당 입력 1.00달러, 출력 4.50달러, 캐시 입력 0.10달러다. 출시 기념으로 2027년 1월 31일까지 10달러 무료 크레딧이 제공되며, ITmedia는 선착순 5,000계정 한정으로 보도했다.[1][3][4][6]

## 지원 범위와 미확인 사항

출시 시점에서 데스크톱 앱은 macOS만 지원하며 Linux는 CLI 형태로 이용할 수 있고 Windows는 예정 단계에 머물러 있다. 2026년 12월 15일 공개 직후인 만큼 다른 코딩 에이전트 하네스와의 독립적인 제3자 비교 벤치마크, 지역별·기업용 서비스 등급, 실제 대규모 다단계 작업에서의 평균 토큰 소비 비용 등은 아직 공식 또는 독립 검증 자료로 확인되지 않았다.[1][5][6]

## 자주 묻는 질문

### 사카나 코드는 완전히 무료로 쓸 수 있나요?

사카나 코드의 핵심 엔진과 CLI는 Apache 2.0 오픈소스이지만, 기본 모델인 Fugu Max v2를 쓰려면 사카나 API 플랫폼 가입과 토큰별 과금이 필요하며 2027년 1월 31일까지 10달러 무료 크레딧이 제공됩니다. [1][2][4][6]

### 출시 시점에 어떤 운영체제를 지원하나요?

2026년 12월 15일 출시 기준으로 macOS 데스크톱 앱과 macOS·Linux용 CLI를 지원하며 Windows 지원은 예정돼 있습니다. [1][5]

### 개발자가 사카나 코드를 어떻게 확장할 수 있나요?

제어 루프, 도구 모음, UI, 편집 가능한 시스템 프롬프트, 웹어셈블리 미들웨어를 플러그인 형태로 교체하거나 확장할 수 있습니다. [1][2]

### 개발자가 아닌 사용자도 문서 분석에 사카나 코드를 쓸 수 있나요?

네. 로컬 문서와 스프레드시트를 분석해 출처가 포함된 보고서와 차트를 생성할 수 있으며, 데스크톱 앱은 구글 드라이브 파일 가져오기도 지원합니다. [1][5][6]

## 인용 문장

- 사카나 AI는 2026년 12월 15일 macOS 데스크톱 앱과 macOS·Linux CLI로 구성된 확장형 코딩 에이전트 하네스 사카나 코드를 공개했다. [1][5]
- 사카나 코드 핵심 엔진과 CLI는 Apache 2.0 라이선스로 깃허브에 공개됐으며 제어 루프, 도구 모음, UI, 웹어셈블리 미들웨어 플러그인을 지원한다. [1][2]
- 사카나 코드는 사카나 API 플랫폼을 통해 제공되는 Fugu Max v2를 기본 오케스트레이션 모델로 사용한다. [1][4]
- Fugu Max v2 API 요금은 100만 토큰당 입력 1.00달러, 출력 4.50달러, 캐시 입력 0.10달러로 안내돼 있다. [4][6]
- 사카나 AI는 2027년 1월 31일까지 10달러 무료 API 크레딧을 제공하며, ITmedia는 이를 선착순 5,000계정 대상으로 보도했다. [1][6]

## 연표

- 2026-09-11: 사카나 AI가 오케스트레이션 모델 Fugu Max를 최초 공개. [3]
- 2026-12-15: 사카나 AI가 Apache 2.0 기반 사카나 코드(데스크톱 앱·CLI)와 Fugu Max v2를 공개. [1][2][5]
- 2027-01-31: 출시 기념 10달러 무료 API 크레딧 프로모션 종료 예정일. [1][6]

## 출처

1. Sakana Code Release. Sakana AI. 게시일 2026-12-15. https://sakana.ai/sakana-code-release/ (확인일 2026-12-17; tier 3: official site)
2. SakanaAI/SakanaCode GitHub Repository. GitHub. https://github.com/SakanaAI/SakanaCode (확인일 2026-12-17; tier 3: official site)
3. Fugu Max Release. Sakana AI. 게시일 2026-09-11. https://sakana.ai/fugu-max-release/ (확인일 2026-12-17; tier 3: official site)
4. Sakana API Platform Models. Sakana AI. https://console.sakana.ai/models (확인일 2026-12-17; tier 3: official site)
5. Sakana AI, 오픈소스 코딩 에이전트 하네스 Sakana Code 공개. Impress Watch (AI Watch). 게시일 2026-12-15. https://ai.watch.impress.co.jp/docs/news/2164954.html (확인일 2026-12-17; tier 2: academic or news)
6. Sakana AI, Fugu Max v2 연동 Sakana Code 출시 및 무료 크레딧 안내. ITmedia AI+. 게시일 2026-12-15. https://www.itmedia.co.jp/aiplus/article/2612/15/2000004039/ (확인일 2026-12-17; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "사카나 코드." 버전 7f536656, 2026-12-17. https://mimirwiki.com/ko/wiki/sakana-code
---

Canonical page: [https://mimirwiki.com/ko/wiki/sakana-code](https://mimirwiki.com/ko/wiki/sakana-code)
