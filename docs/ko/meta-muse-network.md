---
title: "메타 뮤즈 네트워크"
subtitle: "개인정보 최소 노출과 VM 간 암호화로 AI 에이전트끼리 협업하는 메타의 신규 기능"
canonical_url: https://mimirwiki.com/ko/wiki/meta-muse-network
language: ko
page_class: entity
revision_sha256: 38d2c75e0c8612ca8d13e5ec34431d3ea4ee9e7e265f4c53629a34a5d477333b
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ko/wiki/meta-muse-network.md
  txt: https://mimirwiki.com/ko/wiki/meta-muse-network.txt
  json: https://mimirwiki.com/ko/wiki/meta-muse-network.json
  jsonld: https://mimirwiki.com/ko/wiki/meta-muse-network.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse-network
  ja: https://mimirwiki.com/ja/wiki/meta-muse-network
  zh: https://mimirwiki.com/zh/wiki/meta-muse-network
  es: https://mimirwiki.com/es/wiki/meta-muse-network
  de: https://mimirwiki.com/de/wiki/meta-muse-network
  fr: https://mimirwiki.com/fr/wiki/meta-muse-network
  pt: https://mimirwiki.com/pt/wiki/meta-muse-network
  ru: https://mimirwiki.com/ru/wiki/meta-muse-network
  it: https://mimirwiki.com/it/wiki/meta-muse-network
  hi: https://mimirwiki.com/hi/wiki/meta-muse-network
  ar: https://mimirwiki.com/ar/wiki/meta-muse-network
---

> Canonical page: [https://mimirwiki.com/ko/wiki/meta-muse-network](https://mimirwiki.com/ko/wiki/meta-muse-network)

# 메타 뮤즈 네트워크

> 뮤즈 서비스 지역 전역에서 제공되는(WhatsApp 연동 예정) 뮤즈 네트워크는 페이스북 친구 또는 인스타그램 맞팔로우 간 상호 승인 시에만 연결된다. 각 뮤즈는 Muse Secure VM 안에 머물며 세션별 임시 암호화 키로 필요한 답('목요일 가능' 등)만 교환해 메타 백엔드가 복호화 키를 갖지 않으며, 별도 검토기가 발신 메시지를 점검하고 이용자가 대화 기록을 실시간 확인할 수 있다.

메타 뮤즈 네트워크(Meta Muse Network)는 메타가 2026년 12월 21일 개인 AI 에이전트 '뮤즈(Muse)'에 추가한 에이전트 간(agent-to-agent) 협업 기능이다. 연결된 이용자들의 뮤즈가 가상머신(VM) 간 직접 암호화 채널로 대화해 전체 일정이나 민감 정보를 드러내지 않고 일정 조율·프로젝트 협업·공유 공간(Shared Spaces)을 처리한다.

**다른 이름:** Meta Muse Network, Muse Network, Shared Spaces

## 핵심 정보

- **출시일:** 2026년 12월 21일 (기준 2026-12-21) [1]
- **연결 조건:** FB 친구·IG 맞팔로우 + 양측 승인 [2]
- **암호화 방식:** VM 간 직접 통신·세션별 임시 키 [2]
- **제공 범위:** Muse 출시 지역 전역(WhatsApp 추후 지원) [1]
- **동반 기능:** Shared Spaces (공유 여행·프로젝트 도구) [1]

## 기본 정보

- **기능명:** 메타 뮤즈 네트워크 (Meta Muse Network) [1]
- **개발사:** 메타 (Meta) [1]
- **출시일:** 2026-12-21 [1]
- **접근 경로:** Muse 앱 Network 탭 (WhatsApp 예정) [1]
- **초대 요건:** 페이스북 친구 또는 인스타그램 맞팔로우 [2]
- **격리 환경:** 이용자별 Muse Secure VM + 샌드박스 [2]
- **통신 보안:** 중앙 메시지 중계 없음, 복호화 키 VM 보관 [2]
- **감독 기능:** 실시간 대화 열람 및 별도 발신 검토기 [2]

## 메타 뮤즈 네트워크의 개요와 공유 공간(Shared Spaces)

**2026년 12월 21일** 메타가 공개한 **뮤즈 네트워크(Muse Network)**는 개인 AI 에이전트 **뮤즈(Muse)**를 단일 이용자 비서에서 신뢰할 수 있는 가족·연인·친구·동료 간 **에이전트 대 에이전트(A2A) 협업**으로 확장하는 기능이다.[1][8] Muse 앱 측면 메뉴의 **Network** 탭이나 에이전트 초대 요청으로 시작하며, 각자 자신의 뮤즈와 취향·맥락을 유지한 채 다른 날 일정의 상세 사유를 공개하지 않고 저녁 약속이나 업무 일정을 맞출 수 있다.[1][8]

메타는 2026년 11월 6일 선보인 맞춤형 미니 도구 **Spaces**를 **공유 공간(Shared Spaces)**으로 확장해 여행 플래너, 콘서트 일정표, 쇼핑 목록 등을 뮤즈 네트워크 외부의 지인에게도 공유할 수 있게 했다.[1][3][8] 두 기능은 뮤즈가 제공되는 전 지역에 순차 적용되며 **WhatsApp** 내 뮤즈 네트워크 지원은 추후 제공될 예정이다.[1][9]

## 메타 뮤즈 네트워크의 보안·프라이버시 설계

메타 엔지니어링 블로그(Tarek Sheasha)는 타인의 에이전트와 직접 대화할 때 개인정보 접근, 신뢰할 수 없는 외부 입력 노출, 외부 발신 권한이라는 프롬프트 인젝션의 **'치명적 삼중 조건(lethal trifecta)'**이 모두 성립한다고 분석했다.[2] 이를 완화하기 위해 두 가지 원칙을 채택했다. 첫째, 중앙 메시지 중계 서버 없이 두 **VM 간 직접 암호화 채널**을 열며 세션마다 새 **임시 암호화 키(ephemeral key)**를 써서 '지금 수집 후 나중에 해독(harvest now, decrypt later)' 공격에 대비하고 메타 백엔드가 복호화 키에 접근할 수 없도록 했다.[2]

둘째, 격리된 **Muse Secure VM** 샌드박스 안에서 상대방 메시지를 읽는 에이전트는 직접 답장을 보낼 수 없고 답장 초안만 제안하며, **별도 검토기(separate reviewer)**가 공유 규칙과 요청 내용에 부합하는지 확인한 뒤 발송한다.[2] 초대는 **페이스북 친구나 인스타그램 맞팔로우**로 제한되고 양측 승인이 필요하며 언제든 해지할 수 있다. 이용자는 대화 전문을 실시간 확인할 수 있고, 검토기가 고쳐 쓴 메시지에는 링크·파일·동영상·상호작용 요소를 추가할 수 없으며 지속적 접근 권한을 부여하는 메시지는 유효한 규칙이 없을 때 사용자 승인을 요구한다.[2][9]

## 메타 뮤즈 생태계 내 위치와 전개

뮤즈 네트워크는 2026년 하반기 연속 출시된 뮤즈 기능군과 이어진다. 메타는 **11월 6일** 맞춤형 **Spaces**를 공개했고,[3] **12월 10일**에는 Instagram 연동·국내 생활 서비스 협력·민감 작업 사전 승인 구조를 갖춘 **뮤즈 한국 출시**를 발표했다.[4] 이어 **12월 17일** Meta AI 리서치는 음성 대화 중 백그라운드 작업을 위임할 수 있는 **Muse Realtime Voice**를 Meta Model API에 공개했다.[5][6][7]

## 메타 뮤즈 네트워크 관련 미확인 사항

2026년 12월 22일 기준 한국 계정을 포함한 국가별 배포 완료 일시와 **WhatsApp** 연동 정확한 출시일은 발표되지 않았다.[1][9] 비(非) 뮤즈 타사 AI 에이전트와의 상호운용 표준(MCP·A2A 등) 지원 여부와 VM 간 암호화 프로토콜·검토기 샌드박스에 대한 독립 외부 보안 감사 결과도 인용 출처에서 확인되지 않았다.[1][2]

## 자주 묻는 질문

### 메타 뮤즈 네트워크는 어떤 기능인가요?

연결된 가족·친구·동료의 개인 AI 에이전트 '뮤즈'끼리 직접 소통해 전체 캘린더나 개인 사유를 공개하지 않고 일정 조율과 후속 업무를 처리하는 기능입니다. [1][2]

### 누구와 뮤즈 네트워크로 연결할 수 있나요?

페이스북 친구 또는 인스타그램 맞팔로우 사이에서만 초대가 가능하며, 양쪽 이용자가 모두 승인해야 연결됩니다. 어느 쪽이든 언제든 해지할 수 있습니다. [2][9]

### 메타 서버가 에이전트 간 대화 내용을 읽을 수 있나요?

메타 기술 블로그에 따르면 중앙 메시지 중계 없이 VM 간 직접 암호화 채널과 세션별 임시 키를 사용하므로, 복호화 키는 양측 VM에만 머물고 메타 백엔드는 읽을 수 없습니다. [2]

### 프롬프트 인젝션으로 인한 정보 유출은 어떻게 막나요?

대화 처리 샌드박스 안에서 외부 메시지를 읽는 에이전트는 발송 권한이 없으며, 별도 검토기가 공유 규칙과 요청 범위에 맞는지 검사한 뒤 전송합니다. 이용자는 대화 기록을 실시간 확인할 수 있습니다. [2]

### WhatsApp에서도 바로 쓸 수 있나요?

2026년 12월 21일 출시 시점에는 Muse 앱의 Network 탭으로 제공되며 WhatsApp 연동은 추후 지원될 예정입니다. [1][8][9]

## 인용 문장

- 메타는 2026년 12월 21일 Muse 앱 내 에이전트 간 협업 기능 뮤즈 네트워크와 공유 공간(Shared Spaces)을 공개했다(WhatsApp 지원 예정). [1][8][9]
- 뮤즈 네트워크 연결은 페이스북 친구 또는 인스타그램 맞팔로우로 제한되며 양측 상호 승인이 필요하다. [2][9]
- 메타 기술 블로그에 따르면 두 VM은 세션별 임시 키로 직접 암호화 통신을 수행하며 복호화 키를 중앙 백엔드에 두지 않는다. [2]
- 외부 메시지를 읽는 에이전트는 답장을 제안할 뿐 직접 발송할 수 없고 별도 검토기가 공유 규칙 대비 검증 후 전송한다. [2]
- 메타는 2026년 11월 6일 Spaces, 12월 10일 Muse 한국 출시, 12월 17일 Muse Realtime Voice를 차례로 발표했다. [3][4][5]

## 연표

- 2026-11-06: 메타가 Muse 앱 맞춤형 도구 Spaces를 발표했다. [3]
- 2026-12-10: 메타가 개인 AI 에이전트 Muse를 한국에 출시했다. [4]
- 2026-12-17: Meta AI 리서치가 Muse Realtime Voice를 Meta Model API에 공개했다. [5]
- 2026-12-21: 메타가 뮤즈 네트워크와 공유 공간(Shared Spaces)을 발표했다. [1][2]

## 출처

1. Muse Network: Connect Your Muses and Get More Done Together. Meta Newsroom. 게시일 2026-12-21. https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/ (확인일 2026-12-22; tier 3: official site)
2. How We Built Muse Network. Muse Blog (Meta). 게시일 2026-12-21. https://muse.ai/blog/how-we-built-muse-network (확인일 2026-12-22; tier 3: official site)
3. Design the Muse App, Just for You (Spaces). Meta Newsroom. 게시일 2026-11-06. https://about.fb.com/news/2026/11/introducing-spaces-customize-muse-app/ (확인일 2026-12-22; tier 3: official site)
4. Meta의 개인 AI 에이전트 'Muse' 한국 출시. Meta Korea Newsroom. 게시일 2026-12-10. https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/ (확인일 2026-12-22; tier 3: official site)
5. Introducing Muse Realtime Voice. Meta AI Research. 게시일 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (확인일 2026-12-22; tier 3: official site)
6. Speech to speech with Muse Realtime Voice. Meta Model API Docs. https://dev.meta.ai/docs/muse-realtime-voice (확인일 2026-12-22; tier 3: official site)
7. Pricing and rate limits - Meta Model API. Meta Model API Docs. https://dev.meta.ai/docs/pricing-rate-limits (확인일 2026-12-22; tier 3: official site)
8. Meta launches AI agent collaboration with Muse Network, WhatsApp support coming. 9to5Mac. 게시일 2026-12-21. https://9to5mac.com/2026/12/21/meta-muse-network-dinner-plans/ (확인일 2026-12-22; tier 2: academic or news)
9. Your Meta Muse Can Now Make Plans With Your Friend's Muse. MacRumors. 게시일 2026-12-21. https://www.macrumors.com/2026/12/21/meta-muse-network/ (확인일 2026-12-22; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "메타 뮤즈 네트워크." 버전 38d2c75e, 2026-12-22. https://mimirwiki.com/ko/wiki/meta-muse-network
---

Canonical page: [https://mimirwiki.com/ko/wiki/meta-muse-network](https://mimirwiki.com/ko/wiki/meta-muse-network)
