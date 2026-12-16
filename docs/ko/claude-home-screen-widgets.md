---
title: "클로드 홈 화면 위젯 (Claude Home Screen Widgets)"
subtitle: "앤트로픽 클로드 모바일 앱에서 자연어 대화로 iOS·iPadOS·Android 맞춤형 홈 화면 위젯을 생성하는 베타 기능"
canonical_url: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets
language: ko
page_class: entity
revision_sha256: 53aa7ebf03ada56388cfd290ca65e161519c09afb55a904e4c5799077149172c
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets.md
  txt: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets.txt
  json: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets.json
  jsonld: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-home-screen-widgets
  ja: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets
  zh: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets
  es: https://mimirwiki.com/es/wiki/claude-home-screen-widgets
  de: https://mimirwiki.com/de/wiki/claude-home-screen-widgets
  fr: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets
  pt: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets
  ru: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets
  it: https://mimirwiki.com/it/wiki/claude-home-screen-widgets
  hi: https://mimirwiki.com/hi/wiki/claude-home-screen-widgets
  ar: https://mimirwiki.com/ar/wiki/claude-home-screen-widgets
---

> Canonical page: [https://mimirwiki.com/ko/wiki/claude-home-screen-widgets](https://mimirwiki.com/ko/wiki/claude-home-screen-widgets)

# 클로드 홈 화면 위젯 (Claude Home Screen Widgets)

> 2026년 12월 14일 베타로 발표된 이 기능은 개인 Pro·Max·Ultra 요금제 이용자가 iOS·iPadOS 26.4 이상 또는 Android 12 이상(Android System WebView 140 이상)에서 사용할 수 있다. 생성된 위젯은 Artifacts에 저장되며, 사용자 승인을 거쳐 연결 앱 1개나 지정 웹사이트 데이터를 불러오고 백그라운드에서 보통 15~60분 주기로 자동 갱신된다.

클로드 홈 화면 위젯(Claude Home Screen Widgets)은 앤트로픽(Anthropic)의 클로드 모바일 앱 대화창에서 원하는 구성과 디자인을 설명해 아이폰·아이패드·안드로이드 홈 화면에 배치할 수 있는 맞춤형 정보 패널 생성 기능이다. 새 대화를 여는 기존 기본 클로드 바로가기 위젯과는 별개 기능이다.

**다른 이름:** Claude Home Screen Widgets, 클로드 위젯, Claude Widgets

## 핵심 정보

- **개발사:** 앤트로픽(Anthropic, Claude 모바일 앱) [1]
- **베타 발표일:** 2026년 12월 14일 (기준 2026-12-16) [1]
- **지원 요금제:** 개인 Pro·Max·Ultra 요금제(베타) (기준 2026-12-16) [2]
- **Apple 요구사항:** iOS·iPadOS 26.4 이상 (초대형은 iOS 27) (기준 2026-12-16) [3]
- **Android 요구사항:** Android 12 이상 및 WebView 140 이상 (기준 2026-12-16) [4]

## 기본 정보

- **기능명:** 클로드 홈 화면 위젯 (Claude Home Screen Widgets) [2]
- **개발사:** 앤트로픽(Anthropic) [1]
- **탑재 앱:** Claude (iOS·iPadOS·Android) [2]
- **출시 단계:** 베타 (2026년 12월 14일 발표) [1]
- **대상 계정:** 개인 Pro·Max·Ultra 요금제 [2]
- **저장 및 수정:** Artifacts 저장, 대화창에서 수정 [3]
- **백그라운드 갱신:** 보통 15~60분 간격 (7일간 앱 미실행 시 일시 중지) [1]

## 클로드 홈 화면 위젯 생성 방식과 Artifacts 연동

앤트로픽이 2026년 12월 14일 공개한 클로드 홈 화면 위젯은 모바일 앱 대화창에 보고 싶은 정보와 형태를 자연어로 요청하거나 설정 > 위젯(Settings > Widgets) 템플릿에서 시작해 개인화 패널을 만드는 기능이다.[1][2][3][4] 공식 도움말에 따르면 시크릿 대화(incognito chat)에서는 위젯을 만들 수 없으며, 최신 Opus 또는 Sonnet 모델 사용 시 가장 완성도가 높다.[3][4]

생성된 위젯은 Artifacts에 저장되어 앱스토어 심사 절차 없이 대화로 수정하거나 오류 시 'Fix with Claude'로 복구할 수 있다.[3][5] Apple 기기에서는 소형 위젯을 스탠바이(StandBy), 카플레이(CarPlay), 아이패드 잠금 화면에도 배치할 수 있으며, Claude 앱에 Face ID·Touch ID 잠금이 설정돼 있으면 iOS가 위젯 표시를 숨긴다.[3][6]

## 플랫폼별 요구사항, 권한 관리 및 자동 갱신 규칙

클로드 공식 도움말은 Apple과 Android 기기별 최소 환경과 위젯 단위 권한 관리 기준을 다음과 같이 안내한다.[1][3][4]

| 플랫폼 | 최소 OS·런타임 | 주요 특징 | 출처 |
| --- | --- | --- | --- |
| iOS / iPadOS | iOS 26.4 또는 iPadOS 26.4 이상 | 초대형 크기는 iOS 27 아이폰 필요, 소형 위젯은 스탠바이·카플레이 지원 | [3][6] |
| Android | Android 12 이상 및 Android System WebView 140 이상 | 새 대화를 여는 기존 기본 클로드 위젯과 별도 동작 | [4] |

각 위젯은 클로드에 연결된 앱 1개 또는 사용자가 승인한 웹사이트에 접근할 수 있으며, 권한이 필요할 때 클로드가 사전 동의를 요청한다.[1][3][4] 위젯은 클로드 앱이 닫혀 있어도 보통 15~60분 간격으로 갱신되지만, 7일 동안 앱을 열지 않으면 클로드 및 연결 앱 기반 갱신이 일시 중지된다.[1] 또한 위젯이 클로드에 요약·작업 처리를 요청하는 경우 구독 요금제의 사용 한도가 차감될 수 있다.[1][3]

## 공식 활용 예시와 외신 평가

앤트로픽은 다음 회의 요약 및 참여 버튼 위젯, 출시 카운트다운·할 일 체크리스트, 스프레드시트와 연결해 주문을 조회·질문하는 안드로이드 위젯, 스포츠 점수판 등을 대표 예시로 제시했다.[1][6] TechCrunch와 MacRumors는 이 기능을 앱스토어 등록 없이 자연어로 만들어 기기 홈 화면에 올려두는 미니 앱 형태로 소개했다.[5][6]

## 클로드 홈 화면 위젯 확인 범위와 미확인 사항

이 문서는 앤트로픽의 2026년 12월 14일 공식 발표문·변경 기록, iOS·Android 공식 도움말 및 TechCrunch·MacRumors 보도를 바탕으로 작성했다.[1][2][3][4][5][6]

2026년 12월 16일 현재 베타 이후 정식 출시(GA) 일정, 개별 계정별 활성화 시점, 특정 외부 연결 앱별 실제 갱신 주기는 확인되지 않았다.[1][3][4]

## 자주 묻는 질문

### 클로드 홈 화면 위젯은 누가 사용할 수 있나요?

2026년 12월 14일 기준 개인 Pro·Max·Ultra 요금제 구독자가 최신 클로드 모바일 앱에서 베타 기능으로 이용할 수 있습니다. [1][2][3][4]

### 기기와 운영체제 최소 요구사항은 무엇인가요?

Apple 기기는 iOS·iPadOS 26.4 이상(초대형 아이폰 위젯은 iOS 27)이 필요하며, Android 기기는 Android 12 이상과 Android System WebView 140 이상이 필요합니다. [3][4]

### 위젯의 데이터 접근 권한과 갱신은 어떻게 작동하나요?

사용자 승인을 받아 연결 앱 1개나 지정 웹사이트 데이터를 활용할 수 있으며, 앱이 닫혀 있어도 보통 15~60분마다 갱신되지만 7일간 앱을 열지 않으면 갱신이 일시 중지됩니다. [1][3]

### 위젯을 쓰면 클로드 사용 한도가 차감되나요?

공식 안내에 따르면 위젯이 회의 요약 등 작업을 클로드에 요청할 경우 구독 계정의 사용 한도가 차감될 수 있습니다. [1][3]

## 인용 문장

- 앤트로픽은 2026년 12월 14일 개인 Pro·Max·Ultra 요금제 대상으로 iOS·iPadOS·Android용 클로드 홈 화면 위젯 베타를 공개했다. [1][2]
- 클로드 공식 도움말 기준 최소 요구 환경은 iOS·iPadOS 26.4 이상(아이폰 초대형 위젯은 iOS 27)과 Android 12 이상·Android System WebView 140 이상이다. [3][4]
- 맞춤 위젯은 일반 대화창 또는 설정 > 위젯 템플릿에서 생성해 Artifacts에 저장하며, 시크릿 대화에서는 생성할 수 없다. [3][4]
- 각 위젯은 승인된 연결 앱 1개 또는 웹사이트 데이터를 사용할 수 있고 보통 15~60분마다 갱신되나, 7일간 클로드 앱을 열지 않으면 갱신이 일시 중지된다. [1][3]
- TechCrunch와 MacRumors는 이 기능을 앱스토어 제출 없이 자연어로 기기 홈 화면용 미니 앱을 만드는 기능으로 보도했다. [5][6]

## 연표

- 2026-12-14: 앤트로픽이 Pro·Max·Ultra 대상 클로드 홈 화면 위젯 베타와 iOS·Android 공식 도움말을 공개한다. [1][2][3][4][6]
- 2026-12-15: TechCrunch가 클로드의 iOS·Android 맞춤 위젯 출시를 보도한다. [5]

## 출처

1. Make your own phone widgets with Claude. Anthropic (Claude). 게시일 2026-12-14. https://claude.com/resources/articles/make-widgets (확인일 2026-12-16; tier 3: official site)
2. Ask Claude for a Home Screen widget. Anthropic (Claude Changelog). 게시일 2026-12-14. https://claude.com/changelog/home-screen-widgets-from-claude (확인일 2026-12-16; tier 3: official site)
3. Make your own Home Screen widgets with Claude for iOS. Claude Help Center. 게시일 2026-12-14. https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios (확인일 2026-12-16; tier 3: official site)
4. Make your own home screen widgets with Claude for Android. Claude Help Center. 게시일 2026-12-14. https://support.claude.com/en/articles/18999073-make-your-own-home-screen-widgets-with-claude-for-android (확인일 2026-12-16; tier 3: official site)
5. Claude now lets you create widgets on iOS and Android. TechCrunch. 게시일 2026-12-15. https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/ (확인일 2026-12-16; tier 2: academic or news)
6. Claude Can Now Build Custom Home Screen Widgets for iPhone and iPad. MacRumors. 게시일 2026-12-14. https://www.macrumors.com/2026/12/14/claude-custom-home-screen-widgets-iphone/ (확인일 2026-12-16; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "클로드 홈 화면 위젯 (Claude Home Screen Widgets)." 버전 53aa7ebf, 2026-12-16. https://mimirwiki.com/ko/wiki/claude-home-screen-widgets
---

Canonical page: [https://mimirwiki.com/ko/wiki/claude-home-screen-widgets](https://mimirwiki.com/ko/wiki/claude-home-screen-widgets)
