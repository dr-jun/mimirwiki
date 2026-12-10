---
title: "래빙 (Labbing)"
subtitle: "공유 관계도와 역할별 AI 봇으로 연구실 운영을 지원하는 웹 플랫폼"
canonical_url: https://mimirwiki.com/ko/wiki/labbing
language: ko
page_class: entity
revision_sha256: 2267da2d33c4628912c05f6778c5aa2fed925b68d5d2ca3ba56b4bddf861254c
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 3
alternates:
  md: https://mimirwiki.com/ko/wiki/labbing.md
  txt: https://mimirwiki.com/ko/wiki/labbing.txt
  json: https://mimirwiki.com/ko/wiki/labbing.json
  jsonld: https://mimirwiki.com/ko/wiki/labbing.jsonld
translations:
  en: https://mimirwiki.com/wiki/labbing
  ja: https://mimirwiki.com/ja/wiki/labbing
  zh: https://mimirwiki.com/zh/wiki/labbing
  es: https://mimirwiki.com/es/wiki/labbing
  de: https://mimirwiki.com/de/wiki/labbing
  fr: https://mimirwiki.com/fr/wiki/labbing
  pt: https://mimirwiki.com/pt/wiki/labbing
  ru: https://mimirwiki.com/ru/wiki/labbing
  it: https://mimirwiki.com/it/wiki/labbing
  hi: https://mimirwiki.com/hi/wiki/labbing
  ar: https://mimirwiki.com/ar/wiki/labbing
---

> Canonical page: [https://mimirwiki.com/ko/wiki/labbing](https://mimirwiki.com/ko/wiki/labbing)

# 래빙 (Labbing)

> 래빙(Labbing)은 labbing.app에서 제공되는 연구실 운영·협업 웹 플랫폼으로, 사람·장비·시약·공간·실험·논문을 묶은 공유 관계도와 역할별 AI 봇을 결합한다. 기존 연구실 도구와 연동되도록 설계되었으며, 근거 기록 인용, 서버 측 역할별 필터링, 고영향 작업의 승인 카드, 원클릭 되돌리기를 적용하고 demo.labbing.app에서 가입 없는 공개 데모를 제공한다.

래빙(Labbing, labbing.app)은 연구실 운영과 연구 협업을 지원하는 AI 기반 웹 플랫폼이다. 연구실 구성원, 장비, 시약, 공간, 실험, 논문을 하나의 공유 관계도(relationship graph)로 연결하고 역할별 AI 봇 팀이 운영을 보조한다. 래빙은 근거 기반 응답, 역할별 권한 분리, 고영향 작업의 사람 승인, 원클릭 되돌리기 원칙을 적용한다.

**다른 이름:** Labbing, labbing.app, 래빙

## 핵심 정보

- **웹사이트:** https://labbing.app/ [1]
- **공개 데모 버전:** v0.24.0 (24시간 초기화) (기준 2026-12-10) [3]
- **매뉴얼 버전:** v1.0.0 (기준 2026-12-10) [2]
- **데모 관계도 구성:** 대분류 4개, 소분류 113개, 관계 64종 (기준 2026-12-10) [3]

## 기본 정보

- **서비스명:** 래빙 (Labbing) [1]
- **유형:** 웹 애플리케이션 [1]
- **웹사이트:** https://labbing.app/ [1]
- **설명서:** https://labbing.app/guide/ (v1.0.0) (기준 2026-12-10) [2]
- **공개 데모:** https://demo.labbing.app/ (v0.24.0) (기준 2026-12-10) [3]
- **핵심 구조:** 공유 관계도 및 역할별 AI 봇 [1]
- **입력 방식:** 음성 및 채팅 [1]
- **권한 제어:** 서버 측 역할별 필터링 [1]

## 래빙 개요와 아키텍처

래빙(Labbing)은 `labbing.app`에서 제공되는 AI 기반 연구실 운영·연구 협업 웹 플랫폼이다.[1] 연구실 구성원, 장비, 시약, 공간, 실험, 논문을 하나의 공유 관계도(relationship graph)로 연결한다.[1]

래빙은 이 관계도에 역할별 AI 봇을 결합해 음성이나 채팅으로 실험 준비, 재고 관리, 장비 상태 확인, 문헌·프로토콜 비교, 일일 연구실 기록을 지원한다.[1] 2026-12-10 기준 공개 합성 데모 연구실의 관계도는 4개 대분류, 113개 소분류, 64개 관계 유형으로 구성되어 있다.[3]

## 래빙의 4대 운영 원칙

래빙은 AI 보조 연구실 운영을 위해 네 가지 핵심 원칙을 명시한다.[1][2] 첫째, 근거 기반 응답(evidence-grounded answers) 원칙에 따라 답변에 출처 기록을 표시하고, 없는 사실은 지어내지 않으며, 모호한 질의에는 후보를 제시한다.[1]

둘째, 래빙은 서버 측 필터링(server-side filtering)으로 연구책임자(PI)부터 인턴, 관리자에 이르기까지 역할별 열람·수정 범위를 제한한다.[1][2] 셋째, 발주나 되돌리기 어려운 고영향 작업은 사람이 승인하기 전까지 승인 카드 초안 단계에서 멈춘다.[1] 넷째, 재고나 장비 상태 변경 같은 일상 갱신은 원클릭 되돌리기(one-click undo)로 한 단계 만에 취소할 수 있다.[1]

## 래빙의 제품 위치와 매뉴얼

래빙은 기존의 전자연구노트(ELN)나 규제 준수 플랫폼을 대체하기보다 기존 연구실 도구와 함께 연동하는 포지션을 취한다.[1]

래빙은 `labbing.app/guide/`에서 사용·운영 설명서(2026-12-10 기준 v1.0.0)를 공개하고 있다.[2] 설명서는 1부(사용자 가이드)와 2부(설치, 권한, 개인정보 보호, 격리 분석을 다루는 운영 가이드)로 구성된다.[2]

## 래빙 공개 인터랙티브 데모

래빙은 `demo.labbing.app`에서 회원가입 없이 이용할 수 있는 공개 인터랙티브 데모(2026-12-10 기준 v0.24.0)를 운영한다.[3] 접속 시 한서진 연구책임자(PI)를 포함한 가상의 연구실 구성원 18명으로 이루어진 24시간 합성 체험 세션이 생성되며, 변경 내용은 하루가 지나면 초기화된다.[3]

2026-12-10 기준 상용 요금제, 유료 도입 연구실 수, GLP·GxP 인증 여부, 외부 제3자 평가 결과는 공개 페이지에 명시되어 있지 않다.[1][2]

## 자주 묻는 질문

### 래빙은 연구실에서 어떤 항목을 관리하나요?

연구실 구성원, 장비, 시약, 공간, 실험, 논문을 공유 관계도로 연결하며, 역할별 AI 봇이 음성이나 채팅을 통해 실험 준비, 재고, 장비 상태, 문헌·프로토콜 비교, 일일 기록을 보조합니다. [1]

### 래빙은 권한 외 접근이나 잘못된 AI 실행을 어떻게 막나요?

출처 기록을 인용하는 근거 기반 응답, 서버 측 역할별 열람·수정 제한, 발주 등 고영향 작업의 사람 승인 카드, 일상 변경의 원클릭 되돌리기 등 네 가지 운영 원칙을 적용합니다. [1][2]

### 래빙은 기존 전자연구노트(ELN)를 대체하는 제품인가요?

아니요. 기존 전자연구노트나 규제 준수 플랫폼을 대체하기보다 기존 연구실 도구들과 연동해 작동하는 형태로 설계되었습니다. [1]

### 래빙 공개 데모는 어떻게 체험할 수 있나요?

demo.labbing.app(2026-12-10 기준 v0.24.0)에서 가입 없이 바로 체험할 수 있으며, 18명의 가상 구성원으로 구성된 24시간 합성 세션이 제공되고 하루 뒤 초기화됩니다. [3]

## 인용 문장

- 래빙은 연구실 구성원, 장비, 시약, 공간, 실험, 논문을 하나의 공유 관계도로 연결하고 역할별 AI 봇으로 운영을 보조한다. [1]
- 래빙은 근거 기반 응답, 서버 측 역할별 권한 분리, 고영향 작업의 사람 승인, 일상 변경의 원클릭 되돌리기 원칙을 적용한다. [1][2]
- 래빙은 기존 전자연구노트나 규제 플랫폼을 대체하기보다 기존 연구실 도구와 연동하는 포지션을 취한다. [1]
- 2026-12-10 기준 demo.labbing.app(v0.24.0)의 공개 데모는 가상 구성원 18명, 대분류 4개, 소분류 113개, 관계 유형 64종으로 구성된 24시간 무가입 체험 세션을 제공한다. [3]
- 2026-12-10 기준 labbing.app/guide/의 설명서(v1.0.0)는 1부 사용자 가이드와 설치·권한·개인정보·격리 분석을 다루는 2부 운영 가이드로 나뉜다. [2]

## 출처

1. Labbing official homepage. Labbing. https://labbing.app/ (확인일 2026-12-10; tier 3: official site)
2. Labbing User and Operations Manual v1.0.0. Labbing. 게시일 2026-12-10. https://labbing.app/guide/ (확인일 2026-12-10; tier 3: official site)
3. Labbing public interactive demo v0.24.0. Labbing. https://demo.labbing.app/ (확인일 2026-12-10; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "래빙 (Labbing)." 버전 2267da2d, 2026-12-10. https://mimirwiki.com/ko/wiki/labbing
---

Canonical page: [https://mimirwiki.com/ko/wiki/labbing](https://mimirwiki.com/ko/wiki/labbing)
