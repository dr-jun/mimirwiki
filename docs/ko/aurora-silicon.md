---
title: "오로라 실리콘 (Aurora Silicon)"
subtitle: "M1부터 M6까지의 맥과 맥북 네오에 설치하는 리눅스 베타"
canonical_url: https://mimirwiki.com/ko/wiki/aurora-silicon
language: ko
page_class: entity
revision_sha256: f99ed63a2059dd6621abc18b90f784b7c9531a86b15d227c8a16c17bbdc69de3
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/ko/wiki/aurora-silicon.md
  txt: https://mimirwiki.com/ko/wiki/aurora-silicon.txt
  json: https://mimirwiki.com/ko/wiki/aurora-silicon.json
  jsonld: https://mimirwiki.com/ko/wiki/aurora-silicon.jsonld
translations:
  en: https://mimirwiki.com/wiki/aurora-silicon
  ja: https://mimirwiki.com/ja/wiki/aurora-silicon
  zh: https://mimirwiki.com/zh/wiki/aurora-silicon
  es: https://mimirwiki.com/es/wiki/aurora-silicon
  de: https://mimirwiki.com/de/wiki/aurora-silicon
  fr: https://mimirwiki.com/fr/wiki/aurora-silicon
  pt: https://mimirwiki.com/pt/wiki/aurora-silicon
  ru: https://mimirwiki.com/ru/wiki/aurora-silicon
  it: https://mimirwiki.com/it/wiki/aurora-silicon
  hi: https://mimirwiki.com/hi/wiki/aurora-silicon
  ar: https://mimirwiki.com/ar/wiki/aurora-silicon
---

> Canonical page: [https://mimirwiki.com/ko/wiki/aurora-silicon](https://mimirwiki.com/ko/wiki/aurora-silicon)

# 오로라 실리콘 (Aurora Silicon)

> 오로라 실리콘은 M1~M6 맥 대부분과 맥북 네오에 리눅스를 macOS와 나란히 설치하는 오픈소스 베타 프로그램이다. 2026년 12월 22일에 나왔으며 macOS 27.2 이상이 필요하다. 설치해도 macOS는 지워지지 않고 켤 때 고른다. 기종마다 되는 기능이 달라 설치 전에 프로젝트 확인표를 봐야 한다.

오로라 실리콘은 애플이 만든 칩(M1~M6)을 쓰는 맥과 맥북 네오에 리눅스를 macOS와 나란히 설치하는 오픈소스 프로그램이다. 리눅스는 윈도우나 macOS처럼 컴퓨터를 움직이는 운영체제다. 2026년 12월 22일 시험판(베타)으로 나왔으며 macOS를 지우지 않고 함께 쓸 수 있다.

**다른 이름:** Aurora Silicon, Aurora Linux, 오로라 리눅스, Omarchy Mac

## 핵심 정보

- **출시 상태:** 2026년 12월 22일 공개 베타(시험판) 출시 (기준 2026-12-29) [1]
- **대상 기기:** M1~M6 맥 대부분과 맥북 네오(기종별 지원 차이 있음) (기준 2026-12-29) [1]
- **최소 macOS 버전:** macOS 27.2 이상 (기준 2026-12-29) [1]
- **이중 부팅:** macOS 유지, 켤 때 전원 버튼을 길게 눌러 운영체제 선택 (기준 2026-12-29) [9]
- **선택 가능한 리눅스:** 6종(Omarchy 대표, Fedora, Arch ARM, Debian, NixOS, Ubuntu 기반) (기준 2026-12-29) [9]
- **외부 언론 시험:** 포로닉스(2026-12-28): M6 맥 미니에서 macOS와 견줄 만한 성능 (기준 2026-12-29) [8]

## 기본 정보

- **이름:** 오로라 실리콘 (Aurora Silicon) [1]
- **종류:** 애플 실리콘 맥용 오픈소스 리눅스 설치기·플랫폼 [1]
- **베타 공개일:** 2026년 12월 22일 [1]
- **대상 칩:** 애플 M1~M6 맥 및 맥북 네오 [1]
- **필요 macOS:** macOS 27.2 이상 [1]
- **대표 배포판:** Omarchy (외 Fedora, Arch Linux ARM, Debian, NixOS, Ubuntu 기반) [9]
- **이중 부팅:** 지원 (macOS 삭제 안 됨) [9]
- **윈도우 드라이버:** Glass (개발 중, 미출시) [5]
- **하드웨어 확인표:** github.com/aurora-silicon/hardware-validation [3]
- **공식 사이트:** aurorasilicon.org [1]

## 오로라 실리콘이란

오로라 실리콘은 애플 칩을 쓰는 맥에서 리눅스를 macOS와 나란히 실행할 수 있게 해 주는 오픈소스 프로젝트다.[1][2] 리눅스는 윈도우나 macOS처럼 컴퓨터 전체를 움직이는 운영체제다.[1] 2026년 12월 22일 베타로 공개되면서 애플 실리콘 맥용 리눅스 프로젝트 세 곳 가운데 하나가 됐다.[7][9][11]

| 이름 | 지원한다고 밝힌 칩 | 상태 (2026년 12월) |
| --- | --- | --- |
| 아사히 리눅스 | M1, M2, M3 | 공식 설치 프로그램 제공 |
| 그래비티 리눅스 | M4, 맥북 네오 | 2026년 12월 13일 M4 지원 발표 |
| 오로라 실리콘 | M1~M6, 맥북 네오 | 2026년 12월 22일 베타 |

세 프로젝트는 지원하는 애플 칩 범위와 개발 방식이 서로 다르다.[7][9][11]

## 어느 맥에서 작동하나

오로라 실리콘은 M1~M6 맥 대부분과 맥북 네오를 대상으로 하며 macOS 27.2 이상이 필요하다.[1][2] 기종마다 작동 범위가 달라 프로젝트가 공개한 하드웨어 확인표를 12월 외신들이 아래처럼 정리했다.[3][9][10]

| 기종 | 확인 상태 |
| --- | --- |
| 맥북 네오 | 31개 기능 작동, 3개 일부 작동 |
| M6 맥 미니 | 설치 확인됨 |
| 13인치 M5 맥북 에어 | 설치 확인됨 |
| 14인치 M6 맥북 프로 | 아직 시험하지 않음 |
| M6 아이맥 | 시험하지 않음 (실험 단계) |

설치 전에 자신의 정확한 기종이 어느 수준까지 확인됐는지 확인표를 먼저 살펴봐야 한다.[3][10]

## 설치 방법과 선택 가능한 리눅스

설치하려면 먼저 macOS를 27.2 이상으로 올리고 데이터를 백업한 뒤 `aurorasilicon.org`의 설치 프로그램을 연다.[1][4][9][10] 기존 macOS는 지워지지 않으며 맥을 켤 때 전원 버튼을 길게 눌러 쓸 운영체제를 고른다.[9] 아사히 리눅스를 이미 쓰던 이용자는 새로 설치하지 않고 명령 하나로 옮겨갈 수 있다.[1][10]

설치 프로그램에서는 같은 커널을 쓰는 리눅스 배포판 여섯 가지를 고를 수 있다.[1][9]

- Omarchy (대표 배포판)
- Fedora
- Arch Linux ARM
- Debian
- NixOS
- Ubuntu 기반 버전

## 발표된 기능과 언론 시험 결과

프로젝트는 베타 발표에서 기종별로 지원하는 주요 기능을 아래와 같이 밝혔다.[1][9][10]

- 자체 Vulkan 1.4 및 OpenGL 4.6 그래픽 드라이버
- 스팀 및 윈도우 게임 실행 지원
- 120Hz 화면과 HDR
- 터치 ID, 썬더볼트, 영상 재생 가속

이는 모두 프로젝트 발표 내용이며 실제 작동 여부는 맥 기종마다 다르다.[1][10] 맥에서 윈도우를 바로 켜는 별도 드라이버 프로젝트 `Glass`도 개발 중이나 아직 나오지 않았다.[5][9]

언론 시험에서는 2026년 12월 28일 포로닉스가 M6 맥 미니(12코어, 메모리 16GB)에서 macOS 27.3.1과 비교했다.[8] 포로닉스는 리눅스 성능이 macOS와 견줄 만큼 좋다고 평가했다.[8] 이와 별개로 프로젝트 쪽 개발자는 화면을 어둡게 한 16인치 M4 맥스 맥북 프로 한 대에서 대기 배터리 시간이 최대 2.8배 늘었다는 자체 측정치를 공개했다.[6]

## 베타 한계와 AI 개발 방침

프로젝트는 베타 단계이므로 오류가 생길 수 있고 드물게 리눅스가 켜지지 않는 맥도 있다고 밝혔다.[1] 지핵스(gHacks)는 노트북 덮개를 닫기 전에 작업 내용을 저장하라는 안내를 전했다.[10]

개발자들은 AI 도구를 폭넓게 활용하고 사람이 코드를 검토·시험한다고 밝혔다.[10] AI 사용에 대한 두 프로젝트의 방침이 달라 오로라 실리콘 규칙은 아사히 리눅스 쪽에 오류 신고나 코드를 보내지 못하도록 정하고 있다.[10]

## 자주 묻는 질문

### 오로라 실리콘은 어떤 맥에서 실행되나요?

macOS 27.2 이상을 쓰는 M1~M6 맥 대부분과 맥북 네오가 대상입니다. 기종마다 지원하는 기능이 다르므로 설치 전 프로젝트의 하드웨어 확인표를 확인해야 합니다. [1][2][3]

### 오로라 실리콘은 아사히 리눅스와 무엇이 다른가요?

아사히 리눅스는 M1·M2·M3 맥에 공식 설치기를 제공하며, 오로라 실리콘은 M1~M6 맥과 맥북 네오를 대상으로 베타를 제공합니다. 두 프로젝트는 AI 활용 코드에 대한 운영 방침도 다릅니다. [7][9][10]

### 오로라 실리콘은 어떻게 설치하나요?

macOS를 27.2 이상으로 올리고 백업한 뒤 aurorasilicon.org에서 내려받은 설치 프로그램을 실행하면 됩니다. 기존 아사히 리눅스 사용자는 재설치 없이 명령 하나로 옮길 수 있습니다. [1][4][9][10]

### 오로라 실리콘을 설치하면 macOS가 지워지나요?

지워지지 않습니다. macOS와 나란히 설치되며 컴퓨터를 켤 때 전원 버튼을 길게 눌러 macOS와 리눅스 중 하나를 고릅니다. [1][9]

### 오로라 실리콘으로 윈도우 게임이나 윈도우를 실행할 수 있나요?

프로젝트 발표에 따르면 스팀과 일부 윈도우 게임은 기종에 따라 리눅스 안에서 실행할 수 있습니다. 다만 맥에서 윈도우 자체를 바로 켜는 Glass 드라이버는 아직 개발 중이며 출시되지 않았습니다. [1][5][9]

### 오로라 실리콘을 주 운영체제로 써도 괜찮나요?

아직 시험판(베타) 단계라 오류나 드문 부팅 실패가 발생할 수 있다고 프로젝트가 안내합니다. 설치 전 백업이 필요하며, 노트북 덮개를 닫기 전에 작업 파일을 저장하라는 주의 사항도 있습니다. [1][10]

## 인용 문장

- 오로라 실리콘은 2026년 12월 22일 M1~M6 맥 대부분과 맥북 네오를 대상으로 한 공개 베타로 출시됐으며 macOS 27.2 이상이 필요하다. [1][2]
- 오로라 실리콘은 macOS를 지우지 않고 나란히 설치되며 켤 때 전원 버튼을 길게 눌러 운영체제를 선택한다. [1][9]
- 설치기는 Omarchy, Fedora, Arch Linux ARM, Debian, NixOS, Ubuntu 기반 등 6종을 제공하며 아사히 리눅스에서 명령 하나로 전환할 수 있다. [1][9][10]
- 외신이 전한 프로젝트 확인표 기준으로 맥북 네오는 31개 기능 작동·3개 일부 작동이며 14인치 M6 맥북 프로와 M6 아이맥은 미시험 상태다. [3][9][10]
- 포로닉스는 2026년 12월 28일 12코어·16GB 메모리 M6 맥 미니에서 오로라 실리콘을 macOS 27.3.1과 비교해 견줄 만한 성능이라고 평가했다. [8]
- 프로젝트 개발자는 화면을 어둡게 한 16인치 M4 맥스 맥북 프로 한 대의 측정에서 대기 배터리 시간이 최대 2.8배 늘었다고 밝혔다. [6]
- 애플 실리콘용 윈도우 드라이버 Glass는 미출시 개발 단계이며, AI 방침 차이로 아사히 리눅스에 오류 신고나 코드를 보내지 않는 규칙이 있다. [5][9][10]

## 연표

- 2026-12-13: 별도 프로젝트인 그래비티 리눅스가 M4 맥과 맥북 네오 지원을 발표했다. [11]
- 2026-12-22: 오로라 실리콘이 M1~M6 맥과 맥북 네오용 리눅스 공개 베타를 출시했다. [1][2][7]
- 2026-12-28: 포로닉스가 M6 맥 미니에서 오로라 실리콘과 macOS 27.3.1 성능을 비교한 독립 리뷰를 냈다. [8]

## 출처

1. The Aurora Beta is here. Aurora Silicon. 게시일 2026-12-22. https://aurorasilicon.org/blog/aurora-beta/ (확인일 2026-12-29; tier 3: official site)
2. Hello World, Hello Neo ft. Linux. Aurora Silicon. 게시일 2026-12-22. https://aurorasilicon.org/blog/hello-neo/ (확인일 2026-12-29; tier 3: official site)
3. aurora-silicon/hardware-validation. Aurora Silicon. https://github.com/aurora-silicon/hardware-validation (확인일 2026-12-29; tier 3: official site)
4. aurora-silicon/aurora-installer. Aurora Silicon. https://github.com/aurora-silicon/aurora-installer (확인일 2026-12-29; tier 3: official site)
5. aurora-silicon/Glass. Aurora Silicon. https://github.com/aurora-silicon/Glass (확인일 2026-12-29; tier 3: official site)
6. M4 Max on Linux: up to 2.8x the battery life. Aurora Silicon contributor (aurora-feed). 게시일 2026-12. https://axxzywastaken.github.io/aurora-feed/ (확인일 2026-12-29; tier 3: official site)
7. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. 게시일 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (확인일 2026-12-29; tier 2: academic or news)
8. Linux Performance Very Competitive To macOS On Apple M6 With Aurora Silicon. Phoronix. 게시일 2026-12-28. https://www.phoronix.com/review/apple-m6-macos-linux (확인일 2026-12-29; tier 2: academic or news)
9. New open-source beta brings Linux to M6 Macs and the MacBook Neo, with Steam gaming in tow. Notebookcheck. 게시일 2026-12-23. https://www.notebookcheck.net/New-open-source-beta-brings-Linux-to-M6-Macs-and-the-MacBook-Neo-with-Steam-gaming-in-tow.1486892.0.html (확인일 2026-12-29; tier 2: academic or news)
10. Aurora Silicon Beta Puts Linux on Apple's M1 to M6 Macs and the MacBook Neo. gHacks. 게시일 2026-12-24. https://www.ghacks.net/2026/12/24/aurora-silicon-linux-apple-silicon-macs-beta/ (확인일 2026-12-29; tier 2: academic or news)
11. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. 게시일 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (확인일 2026-12-29; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "오로라 실리콘 (Aurora Silicon)." 버전 f99ed63a, 2026-12-29. https://mimirwiki.com/ko/wiki/aurora-silicon
---

Canonical page: [https://mimirwiki.com/ko/wiki/aurora-silicon](https://mimirwiki.com/ko/wiki/aurora-silicon)
