---
title: "윈도우 인사이더 프로그램"
subtitle: "정식 출시 전 윈도우 시험 빌드를 채널별로 배포하고 피드백을 수집하는 마이크로소프트 공개 테스트 프로그램"
canonical_url: https://mimirwiki.com/ko/wiki/windows-insider-program
language: ko
page_class: entity
revision_sha256: 5e01211df9b8ed0ed73f656312166f9754dc48bd853e80d69487732bfcf107dd
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/windows-insider-program.md
  txt: https://mimirwiki.com/ko/wiki/windows-insider-program.txt
  json: https://mimirwiki.com/ko/wiki/windows-insider-program.json
  jsonld: https://mimirwiki.com/ko/wiki/windows-insider-program.jsonld
translations:
  en: https://mimirwiki.com/wiki/windows-insider-program
  ja: https://mimirwiki.com/ja/wiki/windows-insider-program
  zh: https://mimirwiki.com/zh/wiki/windows-insider-program
  es: https://mimirwiki.com/es/wiki/windows-insider-program
  de: https://mimirwiki.com/de/wiki/windows-insider-program
  fr: https://mimirwiki.com/fr/wiki/windows-insider-program
  pt: https://mimirwiki.com/pt/wiki/windows-insider-program
  ru: https://mimirwiki.com/ru/wiki/windows-insider-program
  it: https://mimirwiki.com/it/wiki/windows-insider-program
  hi: https://mimirwiki.com/hi/wiki/windows-insider-program
  ar: https://mimirwiki.com/ar/wiki/windows-insider-program
---

> Canonical page: [https://mimirwiki.com/ko/wiki/windows-insider-program](https://mimirwiki.com/ko/wiki/windows-insider-program)

# 윈도우 인사이더 프로그램

> 윈도우 인사이더 프로그램은 정품 윈도우 11 기기에서 마이크로소프트·업무 계정을 등록해 Beta, Experimental, Release Preview, Experimental(Future Platforms) 등 채널별 시험 빌드를 받는 프로그램이다. 다수 기능은 제어된 기능 출시(Controlled Feature Rollout)로 점진 배포되며 정식판에 채택되지 않을 수도 있다. 2026년 12월 4일에는 26H2·26H1·Future Platforms용 5개 빌드와 RDMA over USB4 개발자 프리뷰가 공개됐다.

윈도우 인사이더 프로그램(Windows Insider Program)은 마이크로소프트(Microsoft)가 정식 공개 전 윈도우 프리뷰 빌드를 단계별 채널로 배포해 참가자와 기업 관리자가 신기능을 시험하고 피드백을 제출하도록 운영하는 공개 테스트 프로그램이다.

**다른 이름:** Windows Insider Program, Windows Insider Preview

## 핵심 정보

- **운영사:** 마이크로소프트 (Microsoft) [3]
- **참가 요건:** 정품 Windows 11 + Microsoft/업무 계정 [3]
- **26H2 빌드 (2026-12-04):** Beta 26320.10137 / Experimental 26340.10147 (기준 2026-12-04) [1]
- **26H1 빌드 (2026-12-04):** Beta 28020.3711 / Experimental 28120.3722 (기준 2026-12-04) [1]
- **Future Platforms 빌드:** 29716.1001 (특정 정식판과 비연동) (기준 2026-12-04) [4]

## 기본 정보

- **운영사:** 마이크로소프트 (Microsoft) [3]
- **대상 OS:** Windows 11 (프리뷰 빌드) [3]
- **가입 경로:** 설정 > Windows 업데이트 > Windows 참가자 프로그램 [3]
- **빌드 기록판:** Flight Hub (learn.microsoft.com) [2]
- **피드백 도구:** 피드백 허브 (WIN + F) [4]
- **기능 배포 방식:** 제어된 기능 출시 (점진적 배포) [7]
- **26H2 배포 기반:** Windows 11 25H2(26200) 위 활성화 패키지 [2]
- **최신 배포일:** 2026-12-04 (기준 2026-12-06) [1]

## 참가 방식과 채널별 빌드 체계

사용자는 정품 윈도우 11 기기에서 마이크로소프트 계정(또는 기업용 업무 계정)을 등록하고 선택적 진단 데이터를 켠 뒤 `설정 > Windows 업데이트 > Windows 참가자 프로그램`에서 원하는 채널을 선택해 참가한다.[3] 채널을 바꿀 때는 경우에 따라 윈도우 새로 설치(clean install)가 필요할 수 있다.[3]

마이크로소프트 런(Microsoft Learn)의 Flight Hub는 병렬 채널을 구분해 기록한다. 윈도우 11 26H2 계열은 25H2(빌드 26200) 위에 활성화 패키지를 얹어 Beta(26320)와 Experimental(26340)로 배포되며, 별도로 26H1 계열(Beta 28020·Experimental 28120), Release Preview(RP), 그리고 특정 정식 출시에 묶이지 않은 초기 플랫폼 시험용 Experimental(Future Platforms, 297xx 계열)이 운영된다.[2][4]

## 점진적 기능 배포와 정식판 채택 절차

인사이더 빌드를 설치하더라도 릴리스 노트에 적힌 모든 기능이 즉시 표시되거나 정식 윈도우에 반드시 포함되는 것은 아니다.[4][7] 마이크로소프트는 제어된 기능 출시(Controlled Feature Rollout) 방식을 사용해 일부 참가자에게 먼저 기능을 활성화하고 피드백 허브 보고와 안정성을 점검하며 점진적으로 확대한다.[4][7]

공식 릴리스 노트는 Experimental과 Future Platforms 빌드의 기능이 개발 초기 단계이므로 불안정할 수 있으며, 시간이 지나면서 변경·대체되거나 인사이더 외부로 출시되지 않고 제거될 수 있다고 명시한다.[4][7]

## 2026년 12월 4일 공개 빌드와 주요 변경 사항

마이크로소프트는 2026년 12월 4일 5개 채널에 새 윈도우 11 인사이더 프리뷰 빌드를 배포했다:[1]

- **26H2 Beta(26320.10137) · Experimental(26340.10147)**: 태블릿 자세 지원을 활용한 작업 표시줄 자동 숨기기 애니메이션 개선을 재배포하고, 패스키 초기 설정(OOBE)의 '취소' 버튼을 '다른 방법으로 로그인'으로 변경했으며, 폴더가 다른 앱에서 사용 중일 때 파일 탐색기가 해당 앱 이름을 표시하도록 개선했다.[1][7]
- **26H1 Beta(28020.3711) · Experimental(28120.3722)**: 내레이터 수식 읽기 지원을 6개 언어와 Edge·Chrome 정식판으로 넓히고, 라이브 캡션에 화면 읽기 프로그램 음성 제외 옵션을 추가했으며, 유니코드 17.0(신규 4,803자) 텍스트 렌더링, 돋보기 터치·터치패드 제스처, 일반 사용자의 BitLocker 부팅 전 PIN 설정을 도입했다.[5][6]
- **Experimental(Future Platforms)(29716.1001)**: USB4 케이블로 연결한 여러 윈도우 PC의 메모리와 GPU 연산을 NetworkDirect RDMA API로 묶어 단일 AI 모델을 실행하는 'RDMA over USB4' 개발자 프리뷰(오픈소스 공급자 및 `llama.cpp` 테스트베드 연계, 테스트 서명 필요)를 공개했다.[4]

## 주의 사항과 정식 배포 미확인 항목

인사이더 프리뷰 빌드에는 바탕화면 워터마크가 표시되며, 빌드 26340.10147에서 보고된 작업 관리자 CPU 속도 갱신 오류처럼 알려진 문제가 동반될 수 있다.[7] 2026년 12월 6일 기준으로 12월 4일 시험 빌드에 포함된 개별 기능의 정식판 채택 여부, 최종 배포일 및 지역별 제공 범위는 확인되지 않았다.[4][7]

## 자주 묻는 질문

### Beta, Experimental, Future Platforms 채널은 어떻게 다른가요?

Beta와 Experimental은 26H2(26320·26340)나 26H1(28020·28120) 같은 특정 버전 분기의 신기능을 시험하는 반면, Experimental(Future Platforms, 297xx)은 특정 정식 출시에 묶이지 않은 초기 플랫폼 변경을 시험합니다. [2][4]

### 같은 빌드를 설치했는데 릴리스 노트의 신기능이 보이지 않는 이유는 무엇인가요?

마이크로소프트가 제어된 기능 출시(Controlled Feature Rollout) 방식을 통해 일부 참가자에게 먼저 기능을 열어 두고 피드백을 확인하며 단계적으로 확대하기 때문입니다. [4][7]

### 빌드 29716.1001의 RDMA over USB4 개발자 프리뷰는 무엇인가요?

USB4로 연결한 여러 윈도우 PC가 NetworkDirect RDMA API를 통해 메모리와 GPU 자원을 공유해 단일 AI 모델을 실행할 수 있게 하는 시험 기능이며, 테스트 서명이 필요해 전용 테스트 PC 사용이 권장됩니다. [4]

### 윈도우 인사이더에서 시험한 기능은 모두 정식판에 포함되나요?

아니요. 공식 릴리스 노트에 따르면 시험 기능은 피드백에 따라 변경·제거되거나 인사이더 외부 정식판으로 출시되지 않을 수 있습니다. [4][7]

## 인용 문장

- 윈도우 인사이더 프로그램은 정품 윈도우 11 사용자가 마이크로소프트·업무 계정을 등록해 정식 출시 전 빌드를 시험하고 피드백을 제출하는 프로그램이다. [3]
- 마이크로소프트는 2026년 12월 4일 Beta 26320.10137, Experimental 26340.10147, Beta 26H1 28020.3711, Experimental 26H1 28120.3722, Future Platforms 29716.1001 빌드를 공개했다. [1][2]
- 빌드 29716.1001은 USB4로 연결한 여러 윈도우 PC의 메모리와 GPU 연산을 NetworkDirect API로 결합하는 RDMA over USB4 개발자 프리뷰를 도입했다. [4]
- 빌드 28020.3711은 유니코드 17.0 지원과 내레이터 수식 읽기 6개 언어 확장을, 빌드 28120.3722는 돋보기 제스처와 일반 사용자 BitLocker 부팅 전 PIN 설정을 포함했다. [5][6]
- 마이크로소프트는 제어된 기능 출시를 통해 기능을 점진 배포하며, 시험 기능이 정식 윈도우에 포함되지 않을 수 있다고 안내한다. [4][7]

## 연표

- 2026-02-18: 마이크로소프트가 Flight Hub에서 Experimental(Future Platforms) 29531+ 빌드 기록을 시작했다. [2]
- 2026-09-08: Windows 11 26H2 Experimental 빌드 26340.9354에서 내레이터 수식 읽기 기능이 처음 도입됐다. [2][5]
- 2026-12-04: 마이크로소프트가 Beta·Experimental·26H1·Future Platforms용 5개 프리뷰 빌드와 RDMA over USB4 개발자 프리뷰를 공개했다. [1][4][5][6][7]

## 출처

1. Announcing New Builds for 4 December 2026. Microsoft (Windows Insider Blog). 게시일 2026-12-04. https://blogs.windows.com/windows-insider/2026/12/04/announcing-new-builds-for-4-december-2026/ (확인일 2026-12-06; tier 3: official site)
2. Flight Hub - Windows Insider Program. Microsoft Learn. https://learn.microsoft.com/windows-insider/flight-hub (확인일 2026-12-06; tier 3: official site)
3. Get Started With the Windows Insider Program. Microsoft Learn. https://learn.microsoft.com/en-us/windows-insider/get-started (확인일 2026-12-06; tier 3: official site)
4. Windows 11 Insider Experimental (Future Platforms) Preview Build 29716.1001. Microsoft Learn. 게시일 2026-12-04. https://learn.microsoft.com/en-us/windows-insider/release-notes/experimental-future-platforms/preview-build-29716-1001 (확인일 2026-12-06; tier 3: official site)
5. Windows 11 Insider Beta (26H1) Preview Build 28020.3711. Microsoft Learn. 게시일 2026-12-04. https://learn.microsoft.com/en-us/windows-insider/release-notes/beta-26h1/preview-build-28020-3711 (확인일 2026-12-06; tier 3: official site)
6. Windows 11 Insider Experimental (26H1) Preview Build 28120.3722. Microsoft Learn. 게시일 2026-12-04. https://learn.microsoft.com/en-us/windows-insider/release-notes/experimental-26-h1/preview-build-28120-3722 (확인일 2026-12-06; tier 3: official site)
7. Windows 11 Insider Experimental Preview Build 26340.10147. Microsoft Learn. 게시일 2026-12-04. https://learn.microsoft.com/en-us/windows-insider/release-notes/experimental/preview-build-26340-10147 (확인일 2026-12-06; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "윈도우 인사이더 프로그램." 버전 5e01211d, 2026-12-06. https://mimirwiki.com/ko/wiki/windows-insider-program
---

Canonical page: [https://mimirwiki.com/ko/wiki/windows-insider-program](https://mimirwiki.com/ko/wiki/windows-insider-program)
