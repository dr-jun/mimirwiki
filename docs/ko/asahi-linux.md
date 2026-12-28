---
title: "아사히 리눅스 (Asahi Linux)"
subtitle: "M1, M2, M3 칩을 쓴 맥에서 쓰는 리눅스"
canonical_url: https://mimirwiki.com/ko/wiki/asahi-linux
language: ko
page_class: entity
revision_sha256: 3517a71305613bc293a8b4c9f7a3767dc20e542748391caa2f6dd92c745db92a
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 16
alternates:
  md: https://mimirwiki.com/ko/wiki/asahi-linux.md
  txt: https://mimirwiki.com/ko/wiki/asahi-linux.txt
  json: https://mimirwiki.com/ko/wiki/asahi-linux.json
  jsonld: https://mimirwiki.com/ko/wiki/asahi-linux.jsonld
translations:
  en: https://mimirwiki.com/wiki/asahi-linux
  ja: https://mimirwiki.com/ja/wiki/asahi-linux
  zh: https://mimirwiki.com/zh/wiki/asahi-linux
  es: https://mimirwiki.com/es/wiki/asahi-linux
  de: https://mimirwiki.com/de/wiki/asahi-linux
  fr: https://mimirwiki.com/fr/wiki/asahi-linux
  pt: https://mimirwiki.com/pt/wiki/asahi-linux
  ru: https://mimirwiki.com/ru/wiki/asahi-linux
  it: https://mimirwiki.com/it/wiki/asahi-linux
  hi: https://mimirwiki.com/hi/wiki/asahi-linux
  ar: https://mimirwiki.com/ar/wiki/asahi-linux
---

> Canonical page: [https://mimirwiki.com/ko/wiki/asahi-linux](https://mimirwiki.com/ko/wiki/asahi-linux)

# 아사히 리눅스 (Asahi Linux)

> 아사히 리눅스는 M1, M2, M3 칩을 쓴 맥에 설치할 수 있다. M4, M5, M6 맥에는 설치할 수 없다. 이 맥에서는 다른 프로젝트인 Gravity Linux(M4)와 Aurora Silicon 베타(M1~M6)를 쓸 수 있다. 권하는 버전은 페도라 리눅스 45로 만든 Fedora Asahi Remix다. macOS 터미널에서 명령 한 줄로 설치를 시작하고, macOS는 지워지지 않고 함께 남는다. 애플이 다른 운영체제로 부팅하는 것을 허용하므로 탈옥은 필요 없다. 2026년 12월 28일 기준으로 USB-C 모니터 연결, 썬더볼트 기기, 터치 ID는 되지 않고, M3 맥의 3D 그래픽은 아직 완성되지 않았다.

아사히 리눅스는 애플이 만든 칩을 쓴 맥에서 리눅스 운영체제를 쓸 수 있게 하는 자원봉사 프로젝트다. 바로 설치할 수 있는 버전의 이름은 '페도라 아사히 리믹스(Fedora Asahi Remix)'이고 페도라 프로젝트와 함께 만든다.

**다른 이름:** Asahi, Fedora Asahi Remix, 아사히 리눅스, Linux on Apple Silicon

## 핵심 정보

- **설치할 수 있는 맥:** M1, M2, M3 칩을 쓴 맥(M3 Ultra 맥 스튜디오 제외) (기준 2026-12-28) [5]
- **설치할 수 없는 맥:** A18 Pro(맥북 네오), M4, M5, M6 칩을 쓴 맥 (기준 2026-12-28) [6]
- **권하는 버전:** Fedora Asahi Remix(페도라 리눅스 45 기반) (기준 2026-12-28) [2]
- **설치 뒤 macOS:** 그대로 남고, 켤 때 어느 쪽을 쓸지 고름 (기준 2026-12-28) [16]
- **필요한 저장 공간:** 설치 프로그램이 macOS 업데이트용으로 38GB를 비워 두므로 그보다 많이 필요 (기준 2026-12-28) [16]
- **M3 지원:** 2026년 9월 6일부터, 3D 그래픽은 미완성 (기준 2026-12-28) [9]

## 기본 정보

- **종류:** 자원봉사 프로젝트, 자유·오픈소스 소프트웨어 [1]
- **만든 사람:** 헥터 마틴(Hector Martin, marcan) [1]
- **지원하는 칩:** M1, M2, M3(M3 Ultra 제외) (기준 2026-12-28) [5]
- **권하는 버전:** Fedora Asahi Remix(페도라 리눅스 45) (기준 2026-12-28) [2]
- **데스크톱 화면:** KDE Plasma 6.8(기본), GNOME 51 (기준 2026-12-28) [2]
- **그래픽 규격:** OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0, Vulkan 1.4 (기준 2026-12-28) [2]
- **최근 진행 보고:** 2026년 12월 27일(리눅스 7.4) [10]
- **생성형 AI로 만든 코드:** 받지 않음 [11]
- **웹사이트:** https://asahilinux.org/ [1]

## 아사히 리눅스란

아사히 리눅스는 애플이 만든 칩을 쓴 맥에서 리눅스 운영체제를 쓸 수 있게 한다. **헥터 마틴(Hector Martin)**이 시작했고, 첫 대상은 M1 칩을 쓴 2020년 맥 미니, 맥북 에어, 맥북 프로였다. 목표는 날마다 쓸 수 있는 리눅스를 만드는 것이다. 아사히는 일본어로 떠오르는 해라는 뜻이다. 맥이라는 이름이 나온 매킨토시 사과의 일본 이름이기도 하다.[1]

애플은 이 칩이 어떻게 움직이는지 설명한 문서를 공개하지 않는다. 그래서 개발자들이 하드웨어를 직접 연구해 드라이버를 만든다. 드라이버는 컴퓨터의 각 부품을 움직이게 하는 프로그램이다. 만든 코드는 다른 리눅스에서도 쓸 수 있도록 리눅스 본 프로젝트에 보낸다.[1]

애플은 이 맥에서 다른 운영체제로 부팅하는 것을 허용하므로 탈옥이 필요 없다. 프로젝트는 macOS 코드를 가져오지 않는 한 나눠 주고 쓰는 것이 합법이라고 설명한다.[1] 생성형 AI로 만든 코드는 받지 않는다. 법적 위험과 자유 소프트웨어 원칙을 이유로 든다.[11]

## 아사히 리눅스를 설치할 수 있는 맥

2026년 12월 28일 기준으로 아사히 리눅스는 M1, M2, M3 칩을 쓴 맥에 설치할 수 있다. M3 Ultra 칩을 쓴 맥 스튜디오는 예외다. A18 Pro, M4, M5, M6 칩을 쓴 맥에는 설치할 수 없다.[3][4][5][6][7][8]

| 세대 | 설치 프로그램 | 그래픽 가속 | 잠자기 | 출처 |
| --- | --- | --- | --- | --- |
| M1 (M1, Pro, Max, Ultra) | 모든 기종 지원 | 됨 | 됨 | [3] |
| M2 (M2, Pro, Max, Ultra) | 맥 프로는 개발 중, 나머지 기종 지원 | 됨 | 됨 | [4] |
| M3 (M3, Pro, Max) | 아이맥, 맥북 에어, 맥북 프로 지원 | M3은 개발 중, Pro와 Max는 아직 없음 | 됨 | [5] |
| M3 Ultra (맥 스튜디오) | 지원 안 함 | 아직 없음 | 됨 | [5] |
| A18 Pro (맥북 네오) | 지원 안 함 | 아직 없음 | 아직 없음 | [6] |
| M4 (M4, Pro, Max) | 지원 안 함 | 아직 없음 | 아직 없음 | [6] |
| M5 (M5, Pro, Max, Ultra) | 지원 안 함 | 아직 없음 | 아직 없음 | [7] |
| M6 | 지원 안 함 | 아직 없음 | 아직 없음 | [8] |

표에서 '됨'은 프로젝트가 만든 리눅스 커널이나 표준 리눅스 커널에서 쓸 수 있다는 뜻이다. 커널은 운영체제의 핵심 프로그램이다.[3][4][5] M2 Ultra 칩을 쓴 맥 프로는 프로젝트의 페이지마다 설명이 다르다. Fedora Asahi Remix 페이지는 지원 기종으로, M2 지원표는 설치 프로그램 개발 중으로 적고 있다.[2][4]

설치 프로그램은 2026년 9월 6일부터 M3 맥을 지원한다.[9] 프로젝트가 2026년 12월 27일에 낸 보고서는 올해 바뀐 점을 이렇게 정리했다.[10]

- 칩의 영상 전용 부품으로 동영상을 재생한다.
- 맥북 프로 화면이 120Hz로 움직인다.
- 조도 센서를 쓸 수 있다.
- 스피커와 마이크의 소리가 좋아졌고, 지원 기종 대부분에서 배터리가 더 오래간다.
- 트랙패드가 손바닥이 닿은 것을 구별한다.
- M3 맥에서 가상 머신이 하드웨어 가속을 쓸 수 있다. 가상 머신은 리눅스 안에서 다른 운영체제를 돌리는 기능이다.

## 아사히 리눅스 설치 방법

아사히 리눅스는 **Fedora Asahi Remix**를 권한다. 페도라 프로젝트와 함께 페도라 리눅스 45로 만든 버전이다. 기본 화면은 KDE Plasma 6.8이고, GNOME 51과 최소 설치판, 서버판도 고를 수 있다.[2]

설치하려면 macOS에서 터미널 앱을 열고 아래 명령을 실행한 뒤 화면의 질문에 답한다.[2]

`curl https://alx.sh | sh`

설치하기 전에 알아 둘 점은 다음과 같다.[16]

- macOS는 그대로 남고, 켤 때 어느 쪽을 쓸지 고른다. 프로젝트는 macOS를 지우지 말라고 권한다.
- 설치 프로그램은 macOS 업데이트에 쓸 38GB를 항상 비워 둔다. 그래서 빈 공간이 그보다 많아야 한다.
- 이 맥은 USB 드라이브로 리눅스를 부팅할 수 없다.
- 자동 제거 프로그램은 없다. 디스크에서 리눅스 영역을 직접 지워야 한다.
- 아이패드와 아이폰에는 설치할 수 없다.

지원하는 맥에서는 화면, 키보드, 트랙패드, 스피커, 마이크, 카메라, 와이파이, 블루투스, USB-C 단자의 USB 3.0을 쓸 수 있다. 그래픽 드라이버는 OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0, Vulkan 1.4의 공식 시험을 통과했다. 게임과 3D 프로그램이 쓰는 표준 규격이다.[2]

## 아사히 리눅스에서 아직 안 되는 것

2026년 12월 28일 기준으로 지원하는 맥에서도 몇 가지 기능은 쓸 수 없다.

- **USB-C 모니터 연결**: 지원하지 않는다. HDMI 단자가 있는 맥은 그 단자에 모니터를 연결할 수 있다.[2]
- **썬더볼트와 USB4 기기**: 공개된 버전은 지원하지 않는다. 개발자들이 시험용 코드를 만들고 있다.[2][10]
- **터치 ID**: 지문 인식을 쓸 수 없다.[2]
- **프로모션(ProMotion)과 HDR**: 화면 주사율이 저절로 바뀌는 기능과 밝고 어두운 차이를 넓게 보여 주는 기능은 아직 없다.[2]
- **맥 프로에 꽂는 그래픽 카드**: 지원하지 않는다.[2]
- **M3 맥의 3D 그래픽**: 그래픽 드라이버가 완성되지 않아 3D 프로그램과 게임이 느리게 돌아간다.[5][9]

## M4, M5, M6 맥에서 쓰는 리눅스

아사히 리눅스는 M4, M5, M6 칩을 쓴 맥에 설치할 수 없다.[6][7][8] 개발자들은 2026년 12월에 M5 맥용 첫 코드를 제출했다. 아직 부팅 화면을 띄우는 수준이다.[10][12]

다른 두 프로젝트가 새 맥에서 쓰는 리눅스를 내놓았다. 리눅스 전문 매체 Phoronix가 2026년 12월에 두 프로젝트를 모두 보도했다.[13][14]

| 프로젝트 | 지원한다고 밝힌 칩 | 최근 발표 | 출처 |
| --- | --- | --- | --- |
| Asahi Linux | M1, M2, M3 | 2026년 12월 27일 진행 보고 | [5][10] |
| Gravity Linux | M4, 맥북 네오(A18 Pro) | 2026년 12월 13일 | [13] |
| Aurora Silicon (베타) | M1 ~ M6, 맥북 네오 | 2026년 12월 22일 | [14][15] |

Gravity Linux는 모든 M4 맥과 맥북 네오에서 잘 돌아간다고 밝혔다. 알려진 문제는 지문 인식, 일부 USB 기기, HDR이다.[13] Aurora Silicon은 이번 버전을 시험판인 베타라고 부르며, 칩마다 지원하는 정도가 다르다. 페도라, 우분투, 데비안, 아치 리눅스, NixOS, Omarchy로 만든 버전이 있다.[14]

Phoronix는 두 프로젝트가 개발 속도를 높이려고 AI를 많이 쓴다고 전했다. 아사히 리눅스는 생성형 AI로 만든 코드를 받지 않는다.[11][15]

## 자주 묻는 질문

### 아사히 리눅스란 무엇인가요?

아사히 리눅스는 애플이 만든 칩을 쓴 맥에서 리눅스를 쓸 수 있게 하는 자원봉사 프로젝트입니다. 헥터 마틴이 2020년에 나온 M1 맥을 대상으로 시작했습니다. 바로 설치할 수 있는 버전은 페도라 프로젝트와 함께 만든 Fedora Asahi Remix입니다. [1][2]

### 아사히 리눅스는 어떤 맥에서 설치할 수 있나요?

M1, M2, M3 칩을 쓴 맥에 설치할 수 있습니다. 맥북 에어, 맥북 프로, 아이맥, 맥 미니, 그리고 M1이나 M2 칩을 쓴 맥 스튜디오입니다. M3 Ultra 칩을 쓴 맥 스튜디오는 지원하지 않습니다. M2 맥 프로는 프로젝트의 한 페이지는 지원 기종으로, 다른 페이지는 설치 프로그램 개발 중으로 적고 있습니다. 2026년 12월 28일 기준입니다. [2][3][4][5]

### M4, M5, M6 맥에서도 리눅스를 쓸 수 있나요?

아사히 리눅스로는 쓸 수 없습니다. 2026년 12월 28일 기준으로 M4, M5, M6 맥에는 설치되지 않습니다. 이 맥에서는 다른 두 프로젝트를 쓸 수 있습니다. Gravity Linux는 M4 맥과 맥북 네오를 지원하고, Aurora Silicon 베타는 M1부터 M6까지 지원합니다. Phoronix가 2026년 12월에 두 프로젝트를 보도했습니다. [6][7][8][13][14][15]

### 아사히 리눅스는 어떻게 설치하나요?

M1, M2, M3 칩을 쓴 맥에서 macOS 터미널 앱을 열고 curl https://alx.sh | sh 를 실행한 뒤 화면의 질문에 답하면 됩니다. macOS는 그대로 남고 켤 때 어느 쪽을 쓸지 고릅니다. 설치 프로그램이 macOS 업데이트용으로 38GB를 비워 두므로 빈 공간이 그보다 많아야 합니다. [2][16]

### 애플은 맥에서 리눅스 실행을 허용하며 아사히 리눅스는 합법인가요?

네. 애플은 이 맥에 탈옥 없이 다른 운영체제로 부팅하는 기능을 넣어 두었습니다. 아사히 리눅스 프로젝트는 macOS 코드를 가져오지 않는 한 나눠 주고 쓰는 것이 합법이라고 설명합니다. [1]

### 아사히 리눅스에서 아직 안 되는 기능은 무엇인가요?

2026년 12월 28일 기준으로 아사히 리눅스는 USB-C 모니터 연결, 썬더볼트와 USB4 기기, 터치 ID, 프로모션(ProMotion), HDR, 맥 프로에 꽂는 그래픽 카드를 지원하지 않습니다. M3 맥에서는 그래픽 드라이버가 완성되지 않아 3D 그래픽이 느립니다. [2][5][9]

## 인용 문장

- 아사히 리눅스는 헥터 마틴이 시작한 자원봉사 프로젝트로, 애플이 만든 칩을 쓴 맥에서 리눅스를 쓸 수 있게 한다. [1]
- 2026년 12월 28일 기준으로 아사히 리눅스는 M3 Ultra 맥 스튜디오를 뺀 M1, M2, M3 맥에 설치할 수 있고, A18 Pro, M4, M5, M6 칩을 쓴 맥에는 설치할 수 없다. [3][4][5][6][7][8]
- 아사히 리눅스는 2026년 9월 6일부터 M3 맥을 공식 지원하지만 M3 맥의 3D 그래픽은 아직 완성되지 않았다. [5][9]
- 프로젝트가 권하는 Fedora Asahi Remix는 페도라 리눅스 45로 만든 버전이다. [2]
- 아사히 리눅스 설치 프로그램은 macOS를 지우지 않고, macOS 업데이트에 쓸 38GB를 항상 비워 둔다. [16]
- 아사히 리눅스는 생성형 AI로 만든 코드를 받지 않는다. [11]
- Phoronix는 2026년 12월 Gravity Linux가 M4 맥을 지원하고 Aurora Silicon 베타가 M1부터 M6까지 지원한다고 보도했다. [13][14]

## 연표

- 2020: 애플이 자체 칩 M1을 쓴 첫 맥을 판다. 아사히 리눅스의 첫 대상이다. [1]
- 2026-09-06: 아사히 리눅스 설치 프로그램이 M3 맥을 공식 지원한다. [9]
- 2026-12-13: Gravity Linux가 M4 맥과 맥북 네오를 지원한다고 발표한다. [13]
- 2026-12-22: Aurora Silicon이 M1부터 M6까지 쓰는 베타를 공개한다. [14][15]
- 2026-12-27: 아사히 리눅스가 M5 맥용 첫 코드를 담은 리눅스 7.4 진행 보고서를 낸다. [10][12]

## 출처

1. About - Asahi Linux. Asahi Linux. https://asahilinux.org/about/ (확인일 2026-12-28; tier 3: official site)
2. Fedora Asahi Remix - Asahi Linux. Asahi Linux. https://asahilinux.org/fedora/ (확인일 2026-12-28; tier 3: official site)
3. M1 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m1/ (확인일 2026-12-28; tier 3: official site)
4. M2 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m2/ (확인일 2026-12-28; tier 3: official site)
5. M3 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m3/ (확인일 2026-12-28; tier 3: official site)
6. M4 Series Feature Support (incl. A18 Pro) - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m4/ (확인일 2026-12-28; tier 3: official site)
7. M5 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m5/ (확인일 2026-12-28; tier 3: official site)
8. M6 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m6/ (확인일 2026-12-28; tier 3: official site)
9. M2: Episode 1 (or, Asahi Linux on M3) - Asahi Linux. Asahi Linux. 게시일 2026-09-06. https://asahilinux.org/2026/09/m2-episode-1/ (확인일 2026-12-28; tier 3: official site)
10. Progress Report: Linux 7.4 - Asahi Linux. Asahi Linux. 게시일 2026-12-27. https://asahilinux.org/2026/12/progress-report-7-4/ (확인일 2026-12-28; tier 3: official site)
11. Generative AI Policy - Asahi Linux. Asahi Linux. https://asahilinux.org/llm-policy/ (확인일 2026-12-28; tier 3: official site)
12. Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM On Apple M3. Phoronix. 게시일 2026-12-27. https://www.phoronix.com/news/Asahi-Linux-EOY2026 (확인일 2026-12-28; tier 2: academic or news)
13. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. 게시일 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (확인일 2026-12-28; tier 2: academic or news)
14. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. 게시일 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (확인일 2026-12-28; tier 2: academic or news)
15. Running Linux On The Apple M6 Mac Mini Is Surprisingly Successful. Phoronix. 게시일 2026-12-23. https://www.phoronix.com/review/apple-m6-mac-mini-linux (확인일 2026-12-28; tier 2: academic or news)
16. FAQ - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/project/faq/ (확인일 2026-12-28; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "아사히 리눅스 (Asahi Linux)." 버전 3517a713, 2026-12-28. https://mimirwiki.com/ko/wiki/asahi-linux
---

Canonical page: [https://mimirwiki.com/ko/wiki/asahi-linux](https://mimirwiki.com/ko/wiki/asahi-linux)
