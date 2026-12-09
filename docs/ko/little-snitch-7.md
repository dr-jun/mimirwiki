---
title: "리틀 스니치 7"
subtitle: "연결 경고용 온디맨드 Research Assistant와 새 Control Center를 도입한 macOS 응용 프로그램 방화벽 및 네트워크 모니터"
canonical_url: https://mimirwiki.com/ko/wiki/little-snitch-7
language: ko
page_class: entity
revision_sha256: edbd365533f9facd7e529d4ffe3b9df3464c2b681123860aeb41a2de749040ce
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/little-snitch-7.md
  txt: https://mimirwiki.com/ko/wiki/little-snitch-7.txt
  json: https://mimirwiki.com/ko/wiki/little-snitch-7.json
  jsonld: https://mimirwiki.com/ko/wiki/little-snitch-7.jsonld
translations:
  en: https://mimirwiki.com/wiki/little-snitch-7
  ja: https://mimirwiki.com/ja/wiki/little-snitch-7
  zh: https://mimirwiki.com/zh/wiki/little-snitch-7
  es: https://mimirwiki.com/es/wiki/little-snitch-7
  de: https://mimirwiki.com/de/wiki/little-snitch-7
  fr: https://mimirwiki.com/fr/wiki/little-snitch-7
  pt: https://mimirwiki.com/pt/wiki/little-snitch-7
  ru: https://mimirwiki.com/ru/wiki/little-snitch-7
  it: https://mimirwiki.com/it/wiki/little-snitch-7
  hi: https://mimirwiki.com/hi/wiki/little-snitch-7
  ar: https://mimirwiki.com/ar/wiki/little-snitch-7
---

> Canonical page: [https://mimirwiki.com/ko/wiki/little-snitch-7](https://mimirwiki.com/ko/wiki/little-snitch-7)

# 리틀 스니치 7

> 리틀 스니치 7(버전 7.0, 빌드 8100)은 macOS 15.4~27을 지원하는 macOS 앱 네트워크 감시·차단 도구이다. 낯선 연결 경고 시 이용자가 직접 요청할 때만 EU 서버(미캐시 시 Anthropic 활용)를 통해 목적지를 설명해 주는 Research Assistant를 추가했고, 기존 상태 메뉴를 대화형 Control Center로 전면 개편했다.

리틀 스니치 7(Little Snitch 7)은 오스트리아 개발사 오브젝티브 디벨롭먼트(Objective Development)가 2026년 12월 7일 출시한 macOS용 응용 프로그램 방화벽 및 네트워크 모니터의 7번째 주요 버전이다.

**다른 이름:** Little Snitch 7, Little Snitch 7.0

## 핵심 정보

- **개발사:** Objective Development (오스트리아) [1]
- **출시일:** 2026-12-07 (버전 7.0, 빌드 8100) (기준 2026-12-08) [2]
- **지원 macOS:** macOS 15.4 ~ 27 (macOS 30까지 계획) (기준 2026-12-08) [3]
- **보안 업데이트:** 2031년 12월 말까지 예정 (기준 2026-12-08) [3]
- **업그레이드 정책:** 2026-04-01 이후 구매 라이선스 무료 적용 (기준 2026-12-08) [3]

## 기본 정보

- **개발사:** Objective Development [1]
- **지원 OS:** macOS 15.4 ~ 27 [3]
- **최신 버전:** 7.0 (빌드 8100, 2026-12-07) [2]
- **분류:** 응용 프로그램 방화벽 · 네트워크 모니터 [1]
- **신규 경고 기능:** 온디맨드 Research Assistant [2]
- **신규 UI:** 대화형 Control Center [2]
- **체험·데모:** 30일 전체 체험 · 3시간 반복 데모 [3]
- **공식 페이지:** obdev.at/products/littlesnitch [1]

## 리틀 스니치 7의 출시 범위와 지원 환경

리틀 스니치 7(버전 7.0, 빌드 8100)은 오브젝티브 디벨롭먼트가 2026년 12월 7일 공개한 리틀 스니치 6의 후속 주요 버전이다.[2][6] macOS에서 실행되는 앱의 네트워크 연결을 실시간으로 표시하고, 이용자가 규칙을 만들어 개별 연결을 허용하거나 차단할 수 있게 한다.[1][2]

개발사 다운로드 안내에 따르면 리틀 스니치 7.0은 macOS 27 Golden Gate에서 작동하며 macOS 15.4~27과 호환되고, 향후 macOS 30까지 호환성 유지 및 2031년 12월 말까지 보안 업데이트를 계획하고 있다.[3] 2026년 4월 1일 이후 구매한 라이선스는 7.0을 바로 사용할 수 있으며, 이전 라이선스 보유자는 유료 업그레이드 대상이지만 기존 설정과 규칙을 유지한 채 30일 무료 체험 후 언제든 이전 버전으로 되돌릴 수 있다.[2][3]

## Research Assistant의 작동 방식과 개인정보 처리

개발자가 인터넷 접속 정책(Internet Access Policy)을 제공하지 않은 앱에서 연결 경고가 뜰 때, 리틀 스니치 7은 경고창 상단의 Research Assistant 버튼(단축키 `H` 또는 `?`)으로 프로세스 배경과 서버 접속 목적, 차단 시 예상 영향을 안내한다.[2][5] 허용·차단 결정은 별도로 이용자가 직접 내리며, 고급 설정에서 Research Assistant 버튼 자체를 끌 수도 있다.[5]

2026년 10월 28일 갱신된 개인정보 처리 고지에 따르면 Research Assistant는 자동이나 백그라운드로 절대 실행되지 않으며, 전송 전 'What will be transmitted?' 링크로 송신 항목을 미리 확인할 수 있다.[4][5] 전송 정보는 단일 연결의 기술 메타데이터(프로세스명과 사칭 식별용 코드 서명 ID·팀 ID, 서버 호스트명 또는 IP, 포트, 전송 프로토콜, 입출력 방향, 요청 구성요소, 2자리 언어 코드)에 한정되며 파일 경로, 사용자명, 라이선스 키, 기기 식별자, 트래픽 내용은 포함되지 않는다.[2][4] 요청은 암호화 연결로 유럽연합(EU) 내 Objective Development 서버로 전송되고, 서버에 정보가 없을 때만 외부 AI 제공사(현재 Anthropic)에 조회하므로 이용자의 Mac이 AI 제공사에 직접 연결되지 않는다.[2][4]

## Control Center와 네트워크 필터 제어 개선

리틀 스니치 7은 기존 상태 메뉴를 전면 재설계한 대화형 Control Center로 대체했다.[2] 이용자는 Control Center에서 최근 차단된 연결을 즉시 임시 허용(예: 멈춘 다운로드 재개)하거나 최근 활성 프로세스를 임시 차단할 수 있으며, 네트워크 필터를 5분간 일시 중지하거나 특정 연결의 상세 정보·적용 규칙으로 바로 이동하고 실시간 트래픽 그래프를 조작할 수 있다.[2]

## 미확인 사항

2026년 12월 8일 기준으로 생소하거나 신규 등록된 도메인에 대한 Research Assistant 설명의 정확도와 캐시 제공 범위에 관한 독립 제3자 평가는 확인되지 않았다.[2][4]

## 자주 묻는 질문

### 리틀 스니치 7의 Research Assistant는 연결 정보를 자동으로 외부에 전송하나요?

아니요. 공식 개인정보 고지와 도움말에 따르면 Research Assistant는 자동이나 백그라운드로 실행되지 않으며, 이용자가 특정 연결 경고에서 직접 요청할 때만 작동하고 전송 전 내역을 미리 볼 수 있습니다. [2][4][5]

### Research Assistant를 쓰면 어떤 정보가 어디로 전송되나요?

프로세스명과 코드 서명 식별자, 서버 호스트명(또는 IP), 포트·프로토콜·방향, 언어 코드 등 기술 정보만 암호화돼 EU 내 Objective Development 서버로 전송되며 미캐시 시 서버가 Anthropic에 조회합니다. 파일 경로·사용자명·라이선스 키·기기 ID·트래픽 내용은 전송되지 않습니다. [2][4]

### 리틀 스니치 7은 어떤 macOS 버전을 지원하나요?

macOS 15.4부터 macOS 27 Golden Gate까지 지원하며, 개발사는 macOS 30까지 호환성 유지와 2031년 12월 말까지 보안 업데이트를 계획하고 있습니다. [3]

### 새로 도입된 Control Center는 기존 상태 메뉴와 무엇이 다른가요?

대화형 제어 패널로 전면 재작성돼 최근 차단 연결 임시 허용, 최근 활성 프로세스 임시 차단, 5분간 필터 일시 중지, 실시간 트래픽 차트 조작 및 규칙 바로가기를 지원합니다. [2]

## 인용 문장

- Objective Development는 2026년 12월 7일 macOS용 리틀 스니치 7.0(빌드 8100)을 출시했다. [2]
- 리틀 스니치 7.0은 macOS 15.4~27 Golden Gate를 지원하며 2031년 12월 말까지 보안 업데이트를 계획하고 있다. [3]
- 리틀 스니치 7의 Research Assistant는 이용자의 명시적 요청 시에만 작동하며 기술 연결 정보를 EU 내 Objective Development 서버로 보내고 미캐시 시 Anthropic을 활용한다. [2][4]
- 개인정보 처리 고지에 따르면 Research Assistant는 파일 경로, 사용자명, 라이선스 키, 기기 식별자, 네트워크 트래픽 내용을 전송하지 않는다. [4]
- 리틀 스니치 7은 기존 상태 메뉴를 임시 허용·차단과 5분 필터 중지를 지원하는 대화형 Control Center로 교체했다. [2]

## 연표

- 2026-04-01: 이 날짜 이후 구매한 리틀 스니치 라이선스는 추가 비용 없이 리틀 스니치 7을 사용할 수 있다. [2][3]
- 2026-10-28: Objective Development가 EU 서버 중계와 비전송 개인정보 항목을 명시한 Research Assistant 개인정보 고지를 갱신했다. [4]
- 2026-12-07: Research Assistant와 새 Control Center를 탑재한 리틀 스니치 7.0(빌드 8100)이 공식 출시됐다. [2]

## 출처

1. Little Snitch: Network Monitor and Application Firewall for macOS. Objective Development. https://www.obdev.at/products/littlesnitch/index.html (확인일 2026-12-08; tier 3: official site)
2. Release Notes - Little Snitch (7.0, build 8100). Objective Development. 게시일 2026-12-07. https://www.obdev.at/products/littlesnitch/releasenotes.html (확인일 2026-12-08; tier 3: official site)
3. Download Little Snitch 7.0. Objective Development. https://www.obdev.at/products/littlesnitch/download.html (확인일 2026-12-08; tier 3: official site)
4. Objective Development: Research Assistant Privacy Statement. Objective Development. 게시일 2026-10-28. https://www.obdev.at/privacy/research-assistant-privacy-statement.html (확인일 2026-12-08; tier 3: official site)
5. Connection Alert - Research Assistant (Little Snitch 7 Help). Objective Development. https://help.obdev.at/littlesnitch7/alert-research-assistant (확인일 2026-12-08; tier 3: official site)
6. What's new in Little Snitch 6. Objective Development. https://www.obdev.at/products/littlesnitch/whatsnew.html (확인일 2026-12-08; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "리틀 스니치 7." 버전 edbd3655, 2026-12-08. https://mimirwiki.com/ko/wiki/little-snitch-7
---

Canonical page: [https://mimirwiki.com/ko/wiki/little-snitch-7](https://mimirwiki.com/ko/wiki/little-snitch-7)
