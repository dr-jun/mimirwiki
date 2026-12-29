---
title: "테일리모트 (TailRemote)"
subtitle: "웹 브라우저로 다른 컴퓨터를 조작하는 무료 원격 데스크톱 프로그램"
canonical_url: https://mimirwiki.com/ko/wiki/tailremote
language: ko
page_class: entity
revision_sha256: e2c9b0ca6dc3627fab8cf10e96ad1f701d4f5a0357246d53cf44aabf170d1e4e
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/tailremote.md
  txt: https://mimirwiki.com/ko/wiki/tailremote.txt
  json: https://mimirwiki.com/ko/wiki/tailremote.json
  jsonld: https://mimirwiki.com/ko/wiki/tailremote.jsonld
translations:
  en: https://mimirwiki.com/wiki/tailremote
  ja: https://mimirwiki.com/ja/wiki/tailremote
  zh: https://mimirwiki.com/zh/wiki/tailremote
  es: https://mimirwiki.com/es/wiki/tailremote
  de: https://mimirwiki.com/de/wiki/tailremote
  fr: https://mimirwiki.com/fr/wiki/tailremote
  pt: https://mimirwiki.com/pt/wiki/tailremote
  ru: https://mimirwiki.com/ru/wiki/tailremote
  it: https://mimirwiki.com/it/wiki/tailremote
  hi: https://mimirwiki.com/hi/wiki/tailremote
  ar: https://mimirwiki.com/ar/wiki/tailremote
---

> Canonical page: [https://mimirwiki.com/ko/wiki/tailremote](https://mimirwiki.com/ko/wiki/tailremote)

# 테일리모트 (TailRemote)

> 테일리모트는 다른 컴퓨터 화면을 웹 브라우저에서 보고 조작하는 무료 오픈소스 프로그램이다. 조작할 컴퓨터(macOS, 윈도우, 리눅스)에만 약 0.5MB 프로그램을 설치하고, 보는 쪽은 브라우저로 주소를 열거나 QR 코드를 찍는다. 무료이며 계정이 필요 없고(AGPL-3.0), 두 기기가 테일스케일 같은 사설망이나 같은 집·사무실 네트워크에 있어야 한다. 2026년 12월 2일 공개됐고, 12월 26일 2.5.1판이 나왔다.

테일리모트는 다른 컴퓨터의 화면을 웹 브라우저에서 보고 조작하게 해 주는 무료 오픈소스 프로그램이다. 조작할 컴퓨터에만 약 0.5MB 크기의 프로그램을 설치하고, 보는 기기에서는 별도 앱 없이 브라우저로 연결한다. 두 기기가 테일스케일 같은 사설망이나 같은 집·사무실 네트워크에 연결되어 있어야 한다.

**다른 이름:** TailRemote, LewisOrton/tailremote, TailRTC

## 핵심 정보

- **요금 및 라이선스:** 무료 오픈소스 (AGPL-3.0), 계정 불필요 [1]
- **설치 파일 크기:** macOS 0.51MB, 윈도우 0.53MB, 리눅스 약 0.33MB (기준 2026-12-29) [2]
- **보는 쪽 조건:** 웹 브라우저만 있으면 됨 (전용 앱 불필요) [1]
- **처음 공개일:** 2026년 12월 2일 [2]
- **최신 버전:** 2.5.1 (2026년 12월 26일) (기준 2026-12-29) [3]
- **깃허브 별:** 19,875개 (2026-12-29) (기준 2026-12-29) [2]

## 기본 정보

- **개발자:** 루이스 오턴 (Lewis Orton) [1]
- **종류:** 원격 데스크톱 호스트 프로그램 [1]
- **공개일:** 2026년 12월 2일 [2]
- **최신 버전:** 2.5.1 (2026년 12월 26일) (기준 2026-12-29) [3]
- **라이선스:** GNU AGPL-3.0 [2]
- **주요 개발 언어:** C 언어 (운영체제 기본 API 활용) [2]
- **조작할 컴퓨터:** macOS 14.0+(애플 칩), 윈도우 10·11 64비트, 리눅스 웨이랜드 [2]
- **보는 기기:** 웹 브라우저 (스팀으로 전용 앱 미리보기 제공) [1]
- **연결 방식:** 테일스케일(기본) 또는 LAN / VPN 방식 [4]
- **화면 전송 기술:** WebRTC 직접 연결 (자체 TailRTC 엔진) [2]
- **깃허브 별:** 19,875개 (2026-12-29) (기준 2026-12-29) [2]
- **제휴 여부:** 테일스케일(Tailscale Inc.)과 무관 [1]

## 테일리모트(TailRemote)가 무엇이며 어떻게 작동하는가

테일리모트는 개발자 루이스 오턴이 만들어 2026년 12월 2일 공개한 무료 오픈소스 원격 데스크톱 프로그램이다.[1][2] 조작할 컴퓨터에만 약 0.5MB 크기의 작은 호스트 프로그램을 설치하면 된다.[1][2] 보는 쪽 기기에서는 전용 앱을 깔지 않고 웹 브라우저로 주소를 열거나 QR 코드를 찍어 화면을 조작한다.[1][2]

화면 영상과 소리, 키보드와 마우스 입력은 WebRTC(브라우저가 별도 앱 없이 실시간 영상과 데이터를 직접 주고받는 웹 표준 기술)로 기기끼리 바로 오간다.[2][6] 개발자가 C 언어로 새로 짠 TailRTC 엔진과 운영체제 기본 기능을 써서 설치 파일 크기를 0.5MB 안팎으로 줄였다.[1][2] 라이선스는 AGPL-3.0이며 회원 가입이 필요 없고, 테일스케일 회사와는 공식 관계가 없다.[1][2] 2026년 12월 29일 현재 최신판은 12월 26일 나온 2.5.1이며, 같은 날 깃허브 별은 19,875개다.[2][3]

## 테일리모트 설치 조건과 사용 순서

테일리모트는 macOS, 윈도우, 그리고 웨이랜드(Wayland) 화면 방식을 쓰는 리눅스 컴퓨터에 설치할 수 있다.[2] 테일리모트 깃허브 저장소에 안내된 설치 조건과 파일 크기는 아래 표와 같다.[2]

| 설치할 컴퓨터 | 조건 | 파일 크기 |
| --- | --- | --- |
| 리눅스 | 웨이랜드(Wayland) 화면 방식, 아치·우분투·데비안용 파일 | 약 0.33MB |
| macOS | 14.0 이상, 애플 칩 | 0.51MB |
| 윈도우 | 10 또는 11, 64비트 | 0.53MB |

테일리모트 연결은 세 단계로 진행된다.[2] 1. 조작할 컴퓨터에 프로그램을 설치하고, macOS에서는 화면 기록과 손쉬운 사용 권한을 허용한다.[2] 2. 테일스케일 관리 화면에서 HTTPS 인증서를 켜거나, 테일리모트를 LAN / VPN 방식으로 바꾼다.[2] 3. 보는 기기에서 안내된 주소를 브라우저로 열거나 QR 코드를 찍어 접속한다.[2]

테일스케일은 내 기기끼리 암호화된 사설망을 만들어 주는 서비스다.[5] 테일스케일이 없어도 같은 집·사무실 네트워크에서 LAN / VPN 방식으로 쓸 수 있다.[1][2] Headscale, NetBird, ZeroTier, WireGuard 같은 다른 사설망에서도 동작한다.[1][2] 공식 사이트는 AI 코딩 도구에 맡겨 설치하는 방법과, 스팀으로 휴대폰·태블릿·데스크톱·스팀덱용 앱을 미리 써 보는 방법도 안내한다.[1][2]

## 테일리모트의 연결 방식별 보안 조건과 주의 사항

프로젝트의 보안 정책에 따르면 테일리모트의 보안 조건은 연결 방식에 따라 다르다.[4] 기본인 테일스케일 방식에서는 화면과 연결 신호가 모두 이용자의 사설망 안에서 암호화되어 오가며 테일리모트 쪽 서버를 거치지 않는다.[1][4] 다만 테일스케일 방식은 무인 접속을 전제로 설계되어 접속할 때 따로 묻는 창이나 추가 로그인 확인이 없다.[4] 내 사설망에서 접근이 허용된 기기는 바로 컴퓨터를 조작할 수 있으므로, 누구를 허용할지는 테일스케일 접근 규칙으로 정해야 한다.[4]

LAN / VPN 방식(Direct Mode)에서는 화면과 데이터는 WebRTC로 암호화된다.[4] 반면 웹 화면과 로그인, 연결 신호는 암호화되지 않은 HTTP로 오간다.[4] 프로젝트 보안 정책은 믿을 수 없는 네트워크에서는 다른 사람이 접속 토큰이나 세션 쿠키를 가로채거나 연결 신호를 중간에서 조작할 수 있다고 경고한다.[4] 따라서 LAN / VPN 방식은 믿을 수 있는 집·사무실 네트워크나 암호화된 VPN 안에서만 쓰고, 인터넷에 직접 포트를 열지 말라고 안내한다.[4] 이 방식의 접속 코드는 6자리이며 IP별 횟수 제한이 걸린다.[4]

잠금 화면을 풀고 로그인하거나 관리자 권한 창을 조작하는 기능에는 선택형 배경 서비스가 쓰인다.[4] 윈도우에서는 관리자 전용 폴더에 시스템 권한(LocalSystem) 서비스를 설치하고, macOS에서는 로컬 전용 배경 도구를 쓴다.[4] 보안 정책은 이용자 추적이나 통계를 수집하지 않는다고 밝힌다.[4] 외부 통신은 업데이트 확인(updates.tailremote.com)과 비영어 UI 파일 내려받기(dl.tailremote.com)뿐이다.[4]

2026년 12월 19일에는 리눅스판의 보안 권고가 하나 공개됐다.[4] 같은 컴퓨터를 쓰는 다른 사용자가 LAN / VPN 방식을 켜고 접속 정보를 얻을 수 있는 문제였고, 프로젝트는 심각도를 ‘낮음’으로 적었다.[4] 2026년 12월 29일 현재 외부 보안 기관의 점검 보고서는 공식 사이트와 저장소에 실려 있지 않다.[1][4]

## 테일리모트와 다른 원격 데스크톱 프로그램 비교

테일리모트는 깃허브 저장소에 주요 원격 데스크톱 도구 네 곳과의 비교표를 싣고 있다.[2] 아래 표는 테일리모트의 비교표에 따른 주요 항목을 정리한 것이다.[2]

| 프로그램 | 보는 쪽에 앱이 필요 없나 | 계정이나 요금 없이 쓸 수 있나 | 사설망 없이 연결되나 |
| --- | --- | --- | --- |
| 러스트데스크 | 유료판·시험판 | 예(직접 서버 운영) | 예 |
| 문라이트와 선샤인 | 아니요 | 예 | 아니요 |
| 테일리모트 | 예 | 예 | 아니요 |
| 팀뷰어 | 유료 또는 계정 필요 | 아니요 | 예 |
| 파섹 | 크로미움 브라우저(윈도우 컴퓨터일 때) | 계정 필요 | 계정 필요 |

공식 사이트와 저장소는 최대 120fps 화면 전송과 9,500km 거리·240ms 지연 환경에서 53.2fps를 기록했다는 속도 수치를 공개한다.[1][2] 두 수치는 모두 개발자가 직접 잰 값이다.[1][2]

## 테일리모트의 한계와 운영 방식

테일리모트는 사설망 안의 자기 컴퓨터에 접속하는 용도로 만들어져, 사설망이나 VPN 없이 외부 사람을 잠깐 도와주는 용도로는 쓸 수 없다.[2] 설치할 수 있는 컴퓨터에도 조건이 있다.[2] macOS는 애플 칩과 14.0 이상이 필요하고, 리눅스는 웨이랜드 환경에서만 호스트가 돌아간다.[2]

2026년 12월 29일 현재 게임패드 지원과 4:4:4 색 공간 전송은 비교표에 예정 기능으로 적혀 있다.[2] 소스코드는 공개되어 있지만 외부 사람의 코드 기여(Pull Request)는 받지 않고 자동으로 닫으며, 버그 신고와 기능 제안 이슈만 받는다.[2] 또한 AGPL-3.0 라이선스를 따르므로 코드를 고쳐 네트워크로 배포하려는 기업이나 기관은 소스 공개 의무를 따로 살펴야 한다.[2]

## 자주 묻는 질문

### 테일리모트(TailRemote)는 무료인가요?

네, 무료입니다. 테일리모트는 AGPL-3.0 오픈소스 라이선스로 공개되어 있으며, 유료 요금제나 회원 가입 없이 쓸 수 있습니다. [1][2]

### 테일리모트를 쓰려면 테일스케일이 꼭 필요한가요?

아니요, 꼭 필요하지는 않습니다. 테일스케일 방식이 기본이지만 LAN / VPN 방식으로 바꾸면 같은 내부망에서 바로 쓸 수 있습니다. Headscale, NetBird, ZeroTier, WireGuard에서도 동작합니다. [1][2]

### 테일리모트로 어떤 컴퓨터를 조작할 수 있나요?

애플 칩의 macOS 14.0 이상, 64비트 윈도우 10·11, 웨이랜드(Wayland) 리눅스를 조작할 수 있습니다. 리눅스는 아치·우분투·데비안용 파일을 제공하며, 모든 설치 파일은 약 0.5MB 이하입니다. [2]

### 테일리모트 화면을 보려면 별도 앱을 설치해야 하나요?

아니요, 별도 앱이 필요 없습니다. 노트북이나 휴대폰, 태블릿의 웹 브라우저로 주소를 열거나 QR 코드를 찍으면 바로 연결됩니다. 원하면 스팀을 통해 미리보기 전용 앱을 쓸 수도 있습니다. [1][2]

### 테일리모트는 안전한가요?

사용하는 연결 방식에 따라 보안 조건이 다릅니다. 테일스케일 방식은 사설망 안에서 암호화되지만 별도 확인 창이 없어 사설망 접근 규칙 관리가 중요합니다. LAN / VPN 방식은 로그인과 연결 신호가 암호화되지 않은 HTTP로 오갑니다. 프로젝트는 믿을 수 있는 내부망이나 암호화된 VPN 안에서만 쓰고 인터넷에 직접 열지 말라고 경고합니다. [4]

### 테일리모트는 러스트데스크나 팀뷰어와 무엇이 다른가요?

테일리모트가 만든 비교표에 따르면 테일리모트는 약 0.5MB 크기로 계정이나 뷰어 앱 없이 브라우저로 바로 연결되지만 사설망이 필요합니다. 반면 팀뷰어와 러스트데스크는 사설망 없이 외부 지원이 가능하며, 팀뷰어는 웹 접속에 계정이나 유료 요금이 필요합니다. [2]

## 인용 문장

- 테일리모트는 루이스 오턴이 만든 AGPL-3.0 무료 오픈소스 원격 데스크톱 프로그램으로, WebRTC를 통해 별도 앱 없이 웹 브라우저로 화면을 조작한다. [1][2][6]
- 테일리모트 호스트 설치 파일 크기는 macOS(애플 칩, 14.0+) 0.51MB, 64비트 윈도우 10·11 0.53MB, 리눅스 웨이랜드 약 0.33MB다. [2]
- 테일리모트는 2026년 12월 2일 공개됐고 12월 26일 2.5.1판이 나왔으며, 2026년 12월 29일 기준 깃허브 별은 19,875개다. [2][3]
- 테일스케일 기본 방식에서는 접속 시 추가 확인 창이나 로그인 절차가 없으며 테일스케일 접근 규칙에 따라 허용된 기기가 바로 조작할 수 있다. [4]
- LAN / VPN 방식에서는 로그인과 연결 신호가 암호화되지 않은 HTTP로 전송되므로 프로젝트는 믿을 수 없는 네트워크나 공개 인터넷에 열지 말라고 경고한다. [4]
- 테일리모트는 사설망이나 VPN 없는 일회성 외부 지원 용도로는 쓸 수 없으며 외부 코드 기여(Pull Request)를 받지 않는다. [2]
- 테일리모트가 공개한 최대 120fps 및 240ms 지연 환경 53.2fps 수치는 개발자의 자체 측정 결과다. [1][2]

## 연표

- 2026-12-02: 루이스 오턴이 AGPL-3.0 라이선스로 깃허브에 테일리모트 저장소를 공개했다. [2]
- 2026-12-19: 테일리모트 2.3.0판이 나왔고, 리눅스판의 로컬 제어 기능에 관한 보안 권고(GHSA-jf8j-f946-vph2, 심각도 낮음)가 공개됐다. [3][4]
- 2026-12-21: 테일리모트 2.4.0판에서 우분투·데비안 리눅스 패키지와 폭넓은 웨이랜드 지원이 추가됐다. [3]
- 2026-12-26: 테일리모트 2.5.1판이 자동 HDR10 협상 및 각 운영체제 오류 수정과 함께 출시됐다. [3]

## 출처

1. TailRemote - 0.5 MB Remote Desktop over Tailscale & LAN. 테일리모트 (Lewis Orton). https://tailremote.com/ (확인일 2026-12-29; tier 3: official site)
2. GitHub - LewisOrton/tailremote: The fastest remote desktop. 0.5 MB native host (macOS · Windows · Linux), ultra-low-latency, butter smooth, over Tailscale & LAN. · GitHub. 깃허브 (LewisOrton). https://github.com/LewisOrton/tailremote (확인일 2026-12-29; tier 3: official site)
3. Releases · LewisOrton/tailremote · GitHub. 깃허브 (LewisOrton). 게시일 2026-12-26. https://github.com/LewisOrton/tailremote/releases (확인일 2026-12-29; tier 3: official site)
4. Overview · LewisOrton/tailremote · GitHub. 깃허브 (LewisOrton). https://github.com/LewisOrton/tailremote/security (확인일 2026-12-29; tier 3: official site)
5. Tailscale quickstart · Tailscale Docs. 테일스케일 (Tailscale). https://tailscale.com/docs/how-to/quickstart (확인일 2026-12-29; tier 3: official site)
6. WebRTC API - Web APIs | MDN. MDN 웹 독스 (MDN Web Docs). https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API (확인일 2026-12-29; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "테일리모트 (TailRemote)." 버전 e2c9b0ca, 2026-12-29. https://mimirwiki.com/ko/wiki/tailremote
---

Canonical page: [https://mimirwiki.com/ko/wiki/tailremote](https://mimirwiki.com/ko/wiki/tailremote)
