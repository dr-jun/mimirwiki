---
title: "왓츠앱 스캠 알림 (WhatsApp Scam Alert)"
subtitle: "종단간 암호화를 유지한 채 기기 내 머신러닝으로 사기 의심 대화를 경고하는 왓츠앱 선택 기능"
canonical_url: https://mimirwiki.com/ko/wiki/whatsapp-scam-alert
language: ko
page_class: entity
revision_sha256: d5c6fec40218961e6bfece752d7b03a13961e820d6b82799de12a54703c992f0
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/whatsapp-scam-alert.md
  txt: https://mimirwiki.com/ko/wiki/whatsapp-scam-alert.txt
  json: https://mimirwiki.com/ko/wiki/whatsapp-scam-alert.json
  jsonld: https://mimirwiki.com/ko/wiki/whatsapp-scam-alert.jsonld
translations:
  en: https://mimirwiki.com/wiki/whatsapp-scam-alert
  ja: https://mimirwiki.com/ja/wiki/whatsapp-scam-alert
  zh: https://mimirwiki.com/zh/wiki/whatsapp-scam-alert
  es: https://mimirwiki.com/es/wiki/whatsapp-scam-alert
  de: https://mimirwiki.com/de/wiki/whatsapp-scam-alert
  fr: https://mimirwiki.com/fr/wiki/whatsapp-scam-alert
  pt: https://mimirwiki.com/pt/wiki/whatsapp-scam-alert
  ru: https://mimirwiki.com/ru/wiki/whatsapp-scam-alert
  it: https://mimirwiki.com/it/wiki/whatsapp-scam-alert
  hi: https://mimirwiki.com/hi/wiki/whatsapp-scam-alert
  ar: https://mimirwiki.com/ar/wiki/whatsapp-scam-alert
---

> Canonical page: [https://mimirwiki.com/ko/wiki/whatsapp-scam-alert](https://mimirwiki.com/ko/wiki/whatsapp-scam-alert)

# 왓츠앱 스캠 알림 (WhatsApp Scam Alert)

> 2026년 8월 베타 기술 공개를 거쳐 12월 8일 정식 출시된 왓츠앱 스캠 알림은 스마트폰 내부에서만 분류 모델을 실행하므로 메시지 본문이 외부 서버로 전송되거나 왓츠앱·메타에 자동 신고되지 않는다. 사용자가 설정 > 계정 > Scam Alert에서 켜면 모르는 발신자의 의심 대화를 일시 멈추고 발신 지역·공통 그룹 정보를 보여주며 차단·신고 또는 신뢰 표시를 선택하게 하며, 영어권 국가부터 시작해 2027년 추가 언어로 확대될 예정이다.

왓츠앱 스캠 알림(WhatsApp Scam Alert)은 메타(Meta)와 왓츠앱이 2026년 12월 8일 공개한 선택형 기기 내(on-device) 보안 기능으로, 종단간 암호화를 유지하면서 모르는 발신자의 메시지가 사기일 가능성을 로컬 머신러닝 모델로 탐지해 사용자에게 경고한다.

**다른 이름:** WhatsApp Scam Alert, 왓츠앱 기기 내 스캠 경보

## 핵심 정보

- **개발사:** 메타 (Meta) / 왓츠앱 [1]
- **공식 출시일:** 2026년 12월 8일 [1]
- **검사 방식:** 선택형 기기 내(on-device) 머신러닝 분류 [2]
- **활성화 경로:** 설정 > 계정 > Scam Alert [1]
- **초기 제공 지역:** 영어가 널리 쓰이는 국가 우선 출시 (기준 2026-12-13) [1]

## 기본 정보

- **플랫폼:** WhatsApp (Meta) [1]
- **베타 기술 공개:** 2026년 8월 12일 (Meta Engineering) [2]
- **정식 출시:** 2026년 12월 8일 [1]
- **작동 방식:** 사용자 선택 활성화 (옵트인) [1]
- **프라이버시 설계:** 기기 내 처리 · 종단간 암호화 유지 [2]
- **언어 확대:** 2027년 추가 언어 지원 예정 [1]

## 작동 방식과 경고 조건

메타는 2026년 3월 사기 방지 AI 도구 발표와 8월 베타 기술 공개에 이어 12월 8일 왓츠앱 스캠 알림(Scam Alert)을 공식 출시했다.[1][2][6] 사용자가 앱의 `설정 > 계정 > Scam Alert`에서 기능을 켜면 모르는 발신자가 보낸 메시지를 기기 내 머신러닝 모델이 검사한다.[1][2][4]

모델이 사기 가능성이 높다고 판단하면 대화를 일시 정지하고 발신자의 지역, 함께 속한 그룹 등 추가 맥락을 표시한다.[1][5] 사용자는 해당 화면에서 차단·신고를 선택하거나 신뢰하는 대화로 표시해 이어갈 수 있으며, 정상 대화에 오경고가 뜬 경우 원하면 개선 목적으로 왓츠앱에 제출할 수 있다.[1]

## 종단간 암호화와 검증 가능한 기기 내 설계

메타 엔지니어링은 2026년 8월 12일 기술 블로그에서 스캠 알림이 모바일 기기 자체에서 텍스트 분류를 수행하므로 메시지 내용이 분류를 위해 기기 밖으로 전송되거나 왓츠앱·메타·제3자에게 자동 신고되지 않는다고 밝혔다.[2] 개인 메시지의 종단간 암호화가 그대로 유지돼 왓츠앱도 대화 내용을 읽을 수 없다.[1][2]

메타는 베타 테스트와 함께 이 설계를 공개하고 버그 바운티 및 외부 보안 연구 커뮤니티와 검증을 진행했다고 설명했다.[2]

## 초기 제공 지역과 사기 예방 협력

메타는 12월 8일 발표에서 영어가 널리 사용되는 국가부터 기능을 제공하고 다음 해(2027년) 더 많은 언어로 확대할 계획이라고 밝혔다.[1][4][5] 같은 날 인도 증권거래위원회(SEBI) 발표 자료에서도 디지털 금융사기 예방 협력의 맥락이 다뤄졌다.[3]

왓츠앱은 스캠 알림을 그룹 초대 제한, 모르는 발신자 음소거, 2단계 인증과 함께 사용하는 추가 보호 계층으로 소개했다.[1]

## 미확인 사항

메타는 정상 대화에도 간혹 경고가 뜰 수 있다고 안내했으나 실제 탐지율이나 오탐률 수치는 공개하지 않았다.[1][2] 2026년 12월 13일 기준 국가·언어·기기별 세부 확대 일정과 실제 환경에서의 탐지 성능은 확인되지 않았다.[1][4]

## 자주 묻는 질문

### 왓츠앱 스캠 알림을 켜면 종단간 암호화가 해제되나요?

아니요. 메타 공식 설명에 따르면 분류 모델이 사용자 기기 안에서만 실행되며 메시지 본문이 외부로 전송되거나 자동 신고되지 않아 종단간 암호화가 유지됩니다. [1][2]

### 스캠 경고는 어떤 조건에서 표시되나요?

기능을 켠 상태에서 모르는 발신자로부터 온 메시지가 기기 내 모델에 의해 사기 의심으로 분류되면 대화가 일시 멈추고 발신 지역·공통 그룹 정보와 함께 경고가 뜹니다. [1][5]

### 기능은 어디서 켜나요?

지원 지역 사용자는 왓츠앱의 설정 > 계정 > Scam Alert 메뉴에서 직접 켜고 끌 수 있습니다. [1][4]

### 어느 국가와 언어에서 먼저 지원되나요?

2026년 12월 8일 기준 영어가 널리 쓰이는 국가부터 우선 출시됐으며, 2027년에 추가 언어로 확대될 예정입니다. [1][4]

## 인용 문장

- 메타는 2026년 12월 8일 모르는 발신자의 사기 의심 메시지를 경고하는 선택형 기능 왓츠앱 스캠 알림을 출시했다. [1][4][5]
- 메타 엔지니어링에 따르면 스캠 알림은 기기 내 머신러닝으로 작동해 메시지 내용이 기기 밖으로 나가거나 자동 신고되지 않는다. [1][2]
- 경고가 뜨면 대화가 일시 정지되고 발신 지역·공통 그룹 정보가 표시되며 사용자가 차단·신고 또는 신뢰 표시를 선택한다. [1][5]
- 초기 제공은 영어가 널리 쓰이는 국가부터 시작해 2027년 추가 언어 확대가 예정됐으며 인도 SEBI 등과의 금융사기 예방 협력이 배경으로 언급됐다. [1][3]

## 연표

- 2026-03-11: 메타가 플랫폼 전반의 AI 기반 사기 방지 도구 출시를 발표했다. [6]
- 2026-08-12: 메타 엔지니어링이 베타 테스트 중인 왓츠앱 기기 내 스캠 알림의 암호화·검증 설계를 공개했다. [2]
- 2026-12-08: 메타가 영어권 국가를 중심으로 왓츠앱 스캠 알림을 공식 출시했고 인도 SEBI도 사기 예방 협력을 언급했다. [1][3][5]
- 2026-12-12: WIRED가 왓츠앱 스캠 알림의 작동 방식과 활성화 방법을 보도했다. [4]

## 출처

1. Introducing Scam Alert on WhatsApp. Meta Newsroom. 게시일 2026-12-08. https://about.fb.com/news/2026/12/introducing-scam-alert-on-whatsapp/ (확인일 2026-12-13; tier 3: official site)
2. How We're Building Scam Alert on WhatsApp With End-to-End Encryption and Verifiability Guarantees. Engineering at Meta. 게시일 2026-08-12. https://engineering.fb.com/2026/08/12/security/how-were-building-scam-alert-whatsapp/ (확인일 2026-12-13; tier 3: official site)
3. SEBI Launch Speech on Digital Financial Fraud Prevention. Securities and Exchange Board of India (SEBI). 게시일 2026-12-08. https://www.sebi.gov.in/sebi_data/attachdocs/dec-2026/1796712857612.pdf (확인일 2026-12-13; tier 1: government or public registry)
4. WhatsApp Launches a Scam Alert Tool: Here's How It Works and How to Turn It On. WIRED. 게시일 2026-12-12. https://www.wired.com/story/whatsapp-launches-a-scam-alert-tool-heres-how-it-works-and-how-to-turn-it-on/ (확인일 2026-12-13; tier 2: academic or news)
5. WhatsApp adds Scam Alert feature that can flag fraudulent messages. Engadget. 게시일 2026-12-08. https://www.engadget.com/2338702/whatsapp-adds-scam-alert-feature-that-can-flag-fraudulent-messages/ (확인일 2026-12-13; tier 2: academic or news)
6. Meta Launches New Anti-Scam Tools, Deploys AI Technology to Fight Scammers. Meta Newsroom. 게시일 2026-03-11. https://about.fb.com/news/2026/03/meta-launches-new-anti-scam-tools-deploys-ai-technology-to-fight-scammers-and-protect-people/ (확인일 2026-12-13; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "왓츠앱 스캠 알림 (WhatsApp Scam Alert)." 버전 d5c6fec4, 2026-12-13. https://mimirwiki.com/ko/wiki/whatsapp-scam-alert
---

Canonical page: [https://mimirwiki.com/ko/wiki/whatsapp-scam-alert](https://mimirwiki.com/ko/wiki/whatsapp-scam-alert)
