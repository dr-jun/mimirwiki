---
title: "레이디버드 (웹 브라우저)"
subtitle: "비영리 단체 Ladybird Browser Initiative가 처음부터 자체 엔진으로 개발 중인 독립 오픈소스 웹 브라우저 (2026-11-23 공개 알파)"
canonical_url: https://mimirwiki.com/ko/wiki/ladybird-browser
language: ko
page_class: entity
revision_sha256: 95ef113678d99f654076f5c238f306bb7e1d29f2db595c3e3e2f3e7f65ec86eb
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/ladybird-browser.md
  txt: https://mimirwiki.com/ko/wiki/ladybird-browser.txt
  json: https://mimirwiki.com/ko/wiki/ladybird-browser.json
  jsonld: https://mimirwiki.com/ko/wiki/ladybird-browser.jsonld
translations:
  en: https://mimirwiki.com/wiki/ladybird-browser
  ja: https://mimirwiki.com/ja/wiki/ladybird-browser
  zh: https://mimirwiki.com/zh/wiki/ladybird-browser
  es: https://mimirwiki.com/es/wiki/ladybird-browser
  de: https://mimirwiki.com/de/wiki/ladybird-browser
  fr: https://mimirwiki.com/fr/wiki/ladybird-browser
  pt: https://mimirwiki.com/pt/wiki/ladybird-browser
  ru: https://mimirwiki.com/ru/wiki/ladybird-browser
  it: https://mimirwiki.com/it/wiki/ladybird-browser
  hi: https://mimirwiki.com/hi/wiki/ladybird-browser
  ar: https://mimirwiki.com/ar/wiki/ladybird-browser
---

> Canonical page: [https://mimirwiki.com/ko/wiki/ladybird-browser](https://mimirwiki.com/ko/wiki/ladybird-browser)

# 레이디버드 (웹 브라우저)

> 세레니티OS(SerenityOS) 내부 웹 뷰어로 출발해 2024년 독립 프로젝트로 분리된 레이디버드는 2026년 11월 23일 BSD-2-Clause 라이선스로 macOS·리눅스용 공개 롤링 알파를 배포했다. 기본 검색 제휴나 암호화폐 토큰 없이 기부와 후원으로 운영되며, 첫 8일간 하루 약 1만 명의 이용자와 3,762건의 피드백 보고가 집계됐다. 2026년 12월 22일 2026.52.0 알파는 확장 프로그램 사이드바, 네이티브 메시징, Bitwarden 자동 완성 목록, HTTP 인증 입력창, Microsoft Teams 통화 지원, 유휴 시점 자바스크립트 메모리 정리를 통한 Speedometer 3 약 3% 향상을 반영했다.

레이디버드(Ladybird)는 크로미엄(Chromium)·게코(Gecko)·웹킷(WebKit) 포크가 아닌 자체 엔진으로 처음부터 개발되는 무료 오픈소스 웹 브라우저로, 미국 501(c)(3) 비영리 단체 Ladybird Browser Initiative가 운영한다.

**다른 이름:** Ladybird, Ladybird Browser, 레이디버드 브라우저

## 핵심 정보

- **개발·운영 주체:** Ladybird Browser Initiative (미국 501(c)(3) 비영리) [1]
- **라이선스:** BSD-2-Clause [4]
- **공개 알파 출시:** 2026년 11월 23일 (macOS·리눅스) [6]
- **최신 알파 버전:** 2026.52.0 (2026년 12월 22일) (기준 2026-12-26) [3]
- **깃허브 지표:** 스타 72,822개, 포크 3,515개 (2026년 12월 26일 기준) (기준 2026-12-26) [4]
- **재원 모델:** 기부·후원 전액 (검색 제휴·암호화폐 토큰 없음) [5]

## 기본 정보

- **분류:** 독립 웹 브라우저 및 자체 엔진 [5]
- **출발점:** 2024년 SerenityOS에서 독립 분리 [1]
- **운영 단체:** Ladybird Browser Initiative (501(c)(3) 비영리) [5]
- **라이선스:** BSD-2-Clause [4]
- **지원 플랫폼:** macOS·리눅스 (윈도·모바일 빌드 없음) [1]
- **현재 버전:** 2026.52.0 (alpha), 2026년 12월 22일 [3]
- **초기 알파 이용 규모:** 일 약 1만 명 (자동 업데이트 확인 기준, 2026-11-30) [7]
- **저장소:** github.com/LadybirdBrowser/ladybird [4]

## 독립 엔진 구조와 비영리 운영 체계

레이디버드(Ladybird)는 크로미엄·게코·웹킷을 포크하지 않고 처음부터 새로 작성한 자체 엔진 기반 크로스플랫폼 웹 브라우저다.[5] 취미 운영체제 세레니티OS(SerenityOS) 내부의 웹 뷰어로 시작했다가 2024년 독립 프로젝트로 분리됐다.[1][5] 분리 이후에는 이미지·오디오 디코딩 같은 공통 기능에 서드파티 라이브러리를 적극 활용하고 있다.[5]

프로젝트는 기부와 기업 후원만으로 운영되는 미국 501(c)(3) 비영리 단체 **Ladybird Browser Initiative**가 뒷받침한다.[1][5] 공식 사이트는 기본 검색 엔진 제휴, 암호화폐 토큰, 기타 사용자 수익화 방식을 받지 않는다고 밝힌다.[5] 2026년 11월 뉴스레터에서는 Lovable(골드)과 Polar(실버)가 신규 후원사로 합류했다고 소개했다.[7] 2026년 12월 26일 기준 `BSD-2-Clause` 라이선스 깃허브 저장소는 **스타 72,822개**, **포크 3,515개**를 기록했다.[4]

## 2026년 11월 23일 공개 알파와 첫 주 지표

2026년 11월 23일 창립자 안드레아스 클링(Andreas Kling)은 직접 소스 코드를 빌드할 필요 없이 내려받을 수 있는 **macOS·리눅스용 공개 롤링 알파**와 자동 업데이트 채널을 열었다.[1][6] 클링은 알파 단계인 만큼 일부 사이트가 깨지거나 충돌이 날 수 있다고 안내했으며, 보안에 대해 "현재로서는 어떤 보장도 하지 않는다(we make no promises about security today)"고 밝히며 보안 연구자들의 취약점 제보를 요청했다.[6] 충돌 보고서는 사용자가 전송 전에 직접 열람하고 선택할 수 있으며, 개발자 도구로 WebDriver와 Firefox DevTools 프로토콜을 지원한다.[6][7]

2026년 11월 30일 뉴스레터에 따르면 자동 업데이트 확인 기준 일일 이용자는 **약 1만 명** 수준이었다.[7] 첫 8일 동안 브라우저 피드백 버튼으로 들어온 보고는 총 **3,762건**으로, **사이트 깨짐 2,315건**(유튜브·구글·트위치·깃허브·X 순으로 약 1,200개 사이트)과 **충돌 1,447건**(서명 약 420종)으로 나뉘었고 약 4분의 1은 이미 해결됐다.[7] 전체 보고의 3분의 2는 리눅스에서 접수됐으며 **배포판 33종, 데스크톱 환경 14종, 커널 버전 69종, 그래픽 드라이버 빌드 92종, GPU 모델 186종**이 포함됐다.[7]

## 2026.52.0 알파(2026년 12월 22일) 주요 변경 사항

2026년 12월 22일 공개된 `2026.52.0 (alpha)`는 확장 프로그램 API, 데스크톱 인터페이스, 웹 호환성을 폭넓게 넓혔다.[2][3]

| 영역 | 확인된 PR | 주요 변경 내용 |
| --- | --- | --- |
| 확장 프로그램 | `#18670`, `#18949` | 탭을 전환해도 유지되고 크기 조절이 가능한 확장 사이드바, 사생활 보호 창 확장 실행 옵션(기본 꺼짐) [3] |
| 확장 프로그램 | `#19127`, `#19060`, `#18952`, `#18843`, `#19062` | 로컬 앱과 통신하는 네이티브 메시징, 단축키, 새 탭 페이지 대체, 온라인 계정 로그인, 서명 이유로 거부되던 구형 `addons.mozilla.org` 확장 설치 허용 [3] |
| 비밀번호 관리자 자동 완성 | `#19053` | 로그인 입력란 아래에 Bitwarden 자동 완성 제안 목록 표시 [3] |
| 사용자 인터페이스 | `#18036`, `#18112`, `#19486` | HTTP 인증 아이디·비밀번호 입력창, `<datalist>` 자동 제안, `about:bookmarks` 다중 선택·폴더 드래그 [3] |
| 주소창·국제화 도메인 | `#19088`, `#19076`, `#17678`, `#19050`, `#18608` | 1회 방문 후 자동 완성, 로컬 네트워크 기기 열기, 혼동 위험이 없는 경우 자국 문자 IDN 표시, 큰 이미지 클릭 확대/축소, 새 앱 아이콘 [3] |
| 웹 호환성 | `#19144` | Microsoft Teams 통화 참여 지원 [3] |
| 렌더링·사이트 수정 | `#16396`, `#18476`, `#19227`, `#19398`, `#18915`, `#18415`, `#18689`, `#18540`, `#18694`, `#19047`, `#18698` | SVG 마커·`<animateTransform>`, `shape-outside`, `text-autospace`, CSS `ident()`·`random-item()`·`revert-rule`, Google Store·GitLab MR·espn.com·Yahoo 검색 수정, 개발자 도구 탐지 오차단 해결 [3] |

## 2026.52.0의 성능·안정성·보안 개선

`2026.52.0`은 자바스크립트 메모리를 작은 단위로, 그리고 페이지 유휴 시점에 정리하도록 개선(`#19270`, `#19419`)했으며, 릴리스 노트는 이로 인해 **Speedometer 3 점수가 약 3% 올랐다**고 밝혔다.[3] 다음 탭용 예비 프로세스를 기본 비활성화(`#18450`)해 약 **15MB** 메모리를 절약(설정에서 재활성화 가능)했고, 연결 재사용과 리눅스 탭 메모리 절감, 압축 스크립트 소스 보기 가속(`#18792`, `#19299`, `#19154`, `#19202`)도 반영했다.[3]

안정성 측면에서는 Google Meet 등 통화 중 크롬 사용자 영상이 멈추던 문제(`#19200`), 리눅스 비UTF-8 글꼴 파일명 실행 충돌(`#19414`), 일부 ARM 리눅스 기기 충돌(`#19450`), macOS 장시간 사용 시 그래픽 프로세스 충돌(`#19455`, `#19089`)을 고쳤다.[3] 보안·프라이버시 항목으로는 탭 복원 외 재시작 시 세션 쿠키 삭제(`#18666`), 타 사이트를 사칭한 `blob:` URL 생성 차단(`#19496`), 샌드박스 페이지의 쿠키 변경 유출 차단(`#19493`), 프리페치에 대한 콘텐츠 보안 정책(CSP) 적용(`#19485`)이 포함됐다.[3]

## 제약 사항과 미확인 항목

빠른 개발 속도에도 불구하고 레이디버드는 여전히 초기 알파 단계다. 윈도 빌드(향후 예정)와 모바일 앱이 없고, 넷플릭스처럼 DRM(디지털 저작권 관리)이 필요한 스트리밍은 재생되지 않는다.[1] `browsers.to` 리뷰는 독립 측정에서 Speedometer 점수가 크롬의 절반을 크게 밑돈다고 전했으며, 내장 비밀번호 관리자와 기기 간 동기화 기능도 없다고 정리한다.[1] 다만 `browsers.to` 요약은 확장 프로그램 미지원으로 적고 있으나, 롤링 알파 `2026.52.0` 릴리스 노트는 확장 API 확장을 확인해 시점 차이가 있다.[1][3]

외부 비밀번호 관리자 중 **Bitwarden** 자동 완성 제안 목록(`#19053`)은 `2026.52.0` 릴리스 노트로 확인됐지만, **1Password** 연동은 릴리스 노트에 기재되지 않아 확인되지 않았다.[3] 자체 보고된 Speedometer 3 약 3% 향상치의 독립 재현과 광범위한 실사용 웹앱 호환성도 미확인 상태다.[3]

## 자주 묻는 질문

### 레이디버드는 크로미엄이나 게코, 웹킷 기반인가요?

아닙니다. 세레니티OS 내부 뷰어에서 출발해 2024년 독립 분리된 프로젝트로, 처음부터 자체 엔진을 작성해 개발하고 있습니다. [1][5]

### 레이디버드의 운영 재원은 어디서 나오나요?

미국 501(c)(3) 비영리 단체 Ladybird Browser Initiative가 기부와 기업 후원만으로 운영하며, 기본 검색 제휴나 암호화폐 토큰 같은 사용자 수익화 수단을 받지 않습니다. [1][5][7]

### 일상 업무용 주 브라우저로 쓰거나 윈도에서 설치할 수 있나요?

아직은 어렵습니다. 2026년 12월 기준 macOS와 리눅스용 알파만 제공되며 윈도·모바일 빌드와 DRM 스트리밍(넷플릭스 등)이 없고, 창립자도 보안은 아직 보장하지 않는다고 밝혔습니다. [1][6]

### 2026.52.0 알파의 주요 신기능은 무엇인가요?

크기 조절 확장 사이드바, 사생활 창 확장 옵션, 네이티브 메시징, HTTP 인증 창, <datalist> 제안, Bitwarden 자동 완성 목록(#19053), Microsoft Teams 통화 참여(#19144), 유휴 JS 정리를 통한 Speedometer 3 약 3% 향상(#19270, #19419)이 포함됐습니다. [2][3]

### 레이디버드 2026.52.0에서 1Password 연동이 확인됐나요?

아니요. 2026.52.0 릴리스 노트에서는 Bitwarden 자동 완성 제안 목록(#19053)만 확인되며 1Password는 언급되지 않아 미확인 상태입니다. [3]

## 인용 문장

- 레이디버드는 크로미엄·게코·웹킷 포크가 아닌 자체 엔진으로 개발되며 미국 501(c)(3) 비영리 단체 Ladybird Browser Initiative가 지원한다. [1][5]
- 2026년 11월 23일 BSD-2-Clause 라이선스로 macOS·리눅스 공개 롤링 알파를 출시했으며, 보안은 아직 보장하지 않는다고 명시했다. [4][6]
- 알파 첫 8일간 자동 업데이트 확인 기준 일 약 1만 명이 이용했고 피드백 보고 3,762건(사이트 깨짐 2,315건, 충돌 1,447건)이 접수됐다. [7]
- 2026.52.0(2026년 12월 22일)은 Bitwarden 자동 완성 제안 목록(#19053), Microsoft Teams 통화 참여(#19144), 유휴 JS 정리를 통한 Speedometer 3 약 3% 향상(#19270, #19419)을 포함했다. [2][3]
- 2026년 12월 기준 윈도 빌드·모바일 앱·DRM 재생(넷플릭스 등)은 지원되지 않으며, 1Password 연동은 2026.52.0 릴리스 노트에 기재되지 않았다. [1][3]

## 연표

- 2024: 레이디버드가 SerenityOS에서 독립 오픈소스 웹 브라우저 프로젝트로 분리된다. [1][5]
- 2026-11-23: 안드레아스 클링이 macOS·리눅스용 롤링 공개 알파를 배포한다. [1][6]
- 2026-11-30: 11월 뉴스레터가 일 약 1만 명 이용, 첫 8일 피드백 3,762건, 신규 후원사 Lovable·Polar 합류를 공개한다. [7]
- 2026-12-22: 확장 사이드바, Bitwarden 자동 완성 목록, Microsoft Teams 통화 지원, Speedometer 3 약 3% 향상을 담은 2026.52.0(alpha)을 배포한다. [2][3]

## 출처

1. Ladybird Browser: Features, Privacy & Review. browsers.to. https://browsers.to/ladybird (확인일 2026-12-26; tier 2: academic or news)
2. Ladybird Release Notes - December 2026 Latest Updates. Releasebot. 게시일 2026-12-23. https://releasebot.io/updates/ladybirdbrowser (확인일 2026-12-26; tier 2: academic or news)
3. Ladybird 2026.52.0 (alpha). GitHub. 게시일 2026-12-22. https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.52.0 (확인일 2026-12-26; tier 3: official site)
4. LadybirdBrowser/ladybird repository. GitHub. https://github.com/LadybirdBrowser/ladybird (확인일 2026-12-26; tier 3: official site)
5. Ladybird: A truly independent web browser. Ladybird Browser Initiative. https://ladybird.org/ (확인일 2026-12-26; tier 3: official site)
6. Ladybird is now in alpha. Ladybird Browser Initiative. 게시일 2026-11-23. https://ladybird.org/posts/alpha/ (확인일 2026-12-26; tier 3: official site)
7. This Month in Ladybird (November 2026). Ladybird Browser Initiative. 게시일 2026-11-30. https://ladybird.org/newsletter/2026-11-30/ (확인일 2026-12-26; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "레이디버드 (웹 브라우저)." 버전 95ef1136, 2026-12-26. https://mimirwiki.com/ko/wiki/ladybird-browser
---

Canonical page: [https://mimirwiki.com/ko/wiki/ladybird-browser](https://mimirwiki.com/ko/wiki/ladybird-browser)
