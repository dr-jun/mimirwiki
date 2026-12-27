---
title: "dav1d (AV1 디코더)"
subtitle: "VideoLAN이 관리하는 오픈소스·크로스플랫폼 CPU 기반 AV1 비디오 디코더"
canonical_url: https://mimirwiki.com/ko/wiki/dav1d
language: ko
page_class: entity
revision_sha256: 2c87141c86369b68b1e2b1dad633d6732b726dbb28548f1731c788a47de5f708
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 17
alternates:
  md: https://mimirwiki.com/ko/wiki/dav1d.md
  txt: https://mimirwiki.com/ko/wiki/dav1d.txt
  json: https://mimirwiki.com/ko/wiki/dav1d.json
  jsonld: https://mimirwiki.com/ko/wiki/dav1d.jsonld
translations:
  en: https://mimirwiki.com/wiki/dav1d
  ja: https://mimirwiki.com/ja/wiki/dav1d
  zh: https://mimirwiki.com/zh/wiki/dav1d
  es: https://mimirwiki.com/es/wiki/dav1d
  de: https://mimirwiki.com/de/wiki/dav1d
  fr: https://mimirwiki.com/fr/wiki/dav1d
  pt: https://mimirwiki.com/pt/wiki/dav1d
  ru: https://mimirwiki.com/ru/wiki/dav1d
  it: https://mimirwiki.com/it/wiki/dav1d
  hi: https://mimirwiki.com/hi/wiki/dav1d
  ar: https://mimirwiki.com/ar/wiki/dav1d
---

> Canonical page: [https://mimirwiki.com/ko/wiki/dav1d](https://mimirwiki.com/ko/wiki/dav1d)

# dav1d (AV1 디코더)

> dav1d는 VideoLAN, VLC, FFmpeg 커뮤니티가 AOMedia 후원으로 만든 무료 오픈소스 AV1 소프트웨어 디코더이다. Firefox와 Chrome 등 웹 브라우저, VLC와 FFmpeg 같은 미디어 도구, Android 12 이상 기기, Meta와 Netflix 앱에서 CPU 기반 AV1 재생을 맡는다. 2026년 12월 26일 출시된 1.6.0('Concorde')은 잠금(lock)을 거의 쓰지 않는 스케줄러를 도입했으며, 개발진이 잰 1080p 영상의 64스레드 디코딩 속도가 약 40% 빨라졌다.

dav1d는 오픈미디어연합(Alliance for Open Media, AOMedia)의 후원을 받아 VideoLAN, VLC, FFmpeg 커뮤니티가 개발한 오픈소스 크로스플랫폼 AV1 비디오 소프트웨어 디코더이다. 이름은 'dav1d is an AV1 decoder'의 재귀 약어(recursive acronym)이다. C99 언어와 어셈블리(assembly)로 작성되어 전용 하드웨어 디코더가 없는 PC, 휴대전화, 임베디드 기기에서도 일반 CPU로 AV1 영상을 재생할 수 있게 해 준다. 2026년 12월 26일 공개된 버전 1.6.0('Concorde')은 작업 스케줄러를 다시 설계해 코어가 많은 CPU에서의 스레드 경합을 줄였다.

**다른 이름:** libdav1d, dav1d 디코더

## 핵심 정보

- **최신 버전:** 1.6.0 ('Concorde'), 2026-12-26 (기준 2026-12-27) [1]
- **라이선스:** BSD 2-Clause [4]
- **언어·빌드:** C99·어셈블리, Meson·Ninja [4]
- **1.6.0의 64스레드 속도 (개발진 측정):** 1080p 영상 기준, 새 스케줄러 적용 뒤 약 40% 향상 (기준 2026-12-26) [1]
- **후속 프로젝트:** dav2d (AV2 디코더, 2026-05-31 발표) [12]

## 기본 정보

- **전체 이름:** dav1d is an AV1 decoder [3]
- **개발 주체:** VideoLAN·VLC·FFmpeg 커뮤니티 (AOMedia 후원) [3]
- **최초 공개:** 2018-10-01 [3]
- **첫 공식 버전:** 0.1.0 ('Gazelle'), 2018-12-11 [16]
- **최신 버전:** 1.6.0 ('Concorde'), 2026-12-26 (기준 2026-12-27) [1]
- **직전 버전:** 1.5.5 ('Sonic'), 2026-11-27 [2]
- **라이선스:** BSD 2-Clause [4]
- **작성 언어:** C99 및 SIMD 어셈블리 [4]
- **빌드 도구:** Meson, Ninja [4]
- **지원 범위:** AV1 전체 기능, 8·10·12비트, 4:2:0·4:2:2·4:4:4·흑백 [16]
- **고쳐진 취약점:** CVE-2024-1580 (1.4.0에서 수정) [2]

## AV1 영상 재생에서 dav1d의 역할

dav1d는 AOMedia가 공개한 로열티 무료 비디오 코덱(codec) AV1 영상을 기기의 CPU로 직접 푸는 소프트웨어 디코더이다.[3][5] VideoLAN 회장 장바티스트 켐프(Jean-Baptiste Kempf)는 2018년 10월 1일 AV1의 기준 디코더는 연구용 코드여서 개선할 부분이 많다고 설명하며 새 디코더 개발을 알렸다.[3] VideoLAN, VLC, FFmpeg 커뮤니티는 크기가 작고 빠르며 멀티스레드를 제대로 다루고 여러 운영체제에서 동작하는 자유 소프트웨어 구현을 목표로 삼았다.[3][4]

AV1이 나왔을 때는 하드웨어 디코더가 없는 기기가 많았고, 지금도 저가형 휴대전화에는 없는 경우가 많아 브라우저와 동영상 앱이 CPU로 AV1을 디코딩한다.[5][8] dav1d는 8비트, 10비트, 12비트 색 깊이와 4:2:0, 4:2:2, 4:4:4, 흑백 등 AV1 규격의 모든 기능을 지원한다.[16] 코드는 C99와 CPU별 최적화 어셈블리로 짜였고 Meson과 Ninja로 빌드하며, BSD 2-Clause 라이선스로 배포되어 오픈소스 소프트웨어와 비공개 소프트웨어에 모두 넣을 수 있다.[3][4]

## dav1d가 쓰이는 곳

dav1d는 주요 웹 브라우저, 모바일 운영체제, 미디어 프레임워크, 스트리밍 앱에 AV1 소프트웨어 디코더로 널리 들어가 있다.[5][8][9] 개발자 장바티스트 켐프는 2026년 7월 17일 1.5.4 출시 글에서 dav1d가 "아마도 수십억 대의 기기에서 실행되고 있을 것(probably running on billions of devices)"이라고 밝혔다.[15] AOMedia 역시 Google Chrome, Safari, Mozilla Firefox, Microsoft Edge, Android, iOS, Windows, macOS, Linux, FFmpeg, VLC를 dav1d가 쓰이는 곳으로 소개한다.[5]

| 소프트웨어·플랫폼 | dav1d 적용 방식 | 시작·보도 시점 |
| --- | --- | --- |
| Mozilla Firefox | Firefox 67부터 데스크톱(Windows·macOS·Linux) 기본 AV1 디코더 | 2019년 5월[9] |
| Netflix Android 앱 | 10비트 AV1 소프트웨어 스트리밍 재생 지원 | 2020-02-05[11] |
| Meta (Facebook·Instagram Reels) | 성능 비교를 거쳐 iOS·Android용 동영상 플레이어의 AV1 디코더로 채택 | 2023-02-21[10] |
| Android 12 이상 | 2024년 3월 Google Play 시스템 업데이트로 배포, 처음에는 앱이 따로 선택해야 사용 | 2024-04-19 보도[8] |
| Chrome·Safari·Firefox·Edge | 브라우저 AV1 재생 (AOMedia 개요 기준) | 2026-04-29 개요[5] |
| VLC | AV1 재생 (AOMedia 개요 기준) | 2026-04-29 개요[5] |
| FFmpeg | `libdav1d` 디코더, 빌드할 때 `--enable-libdav1d`로 켬 | FFmpeg 문서, 2026-12-27 확인[17] |

## dav1d 1.6.0 Concorde의 변경점과 성능

dav1d 1.6.0('Concorde')은 2026년 12월 26일 Concorde 시리즈의 첫 버전으로 공개되었다.[1][2] 이번 버전에는 기여자 8명의 커밋 137개가 들어갔으며, 이 가운데 100개 이상을 헨리크 그람너(Henrik Gramner)가 작성했다.[1] 가장 큰 변화는 작업 스케줄러를 잠금을 거의 쓰지 않는 구조(mostly lock-free)로 다시 만들어 진행 상황 추적에 명시적 메모리 순서(explicit memory ordering)를 쓰고, 대기 작업 스택을 락프리 방식으로 바꾸며, 프레임별 뮤텍스(mutex)를 없앤 점이다.[1][2] 개발진 발표에 따르면 실제로 처리할 작업이 있을 때만 다른 스레드를 깨우도록 고친 결과, 64스레드 환경에서 문맥 전환(context switch)이 기존 대비 20분의 1로 줄었다.[1]

루프 필터 마스크를 만드는 작업은 엔트로피 디코딩 단계에서 복원 단계로 옮겨, 다음 프레임을 더 일찍 시작할 수 있게 했다.[1][2] 두 단계 사이에 보관하는 블록 정보를 블록마다 8, 16, 24바이트로 묶어 저장하면서 이 버퍼는 4분의 1 크기가 되었다.[1] 팔레트와 루프 필터 수준, 확률표도 함께 줄여 여러 프레임을 동시에 처리하는 프레임 스레딩(frame threading)을 쓸 때의 최대 메모리 사용량이 1080p에서 6~17% 줄었고, 개발진이 잰 Ryzen 7950X에서는 속도도 2~3% 빨라졌다.[1] 이 밖에도 x86 AVX2 필름 그레인, AArch64 필름 그레인 및 고비트 심도 예측 최적화, 빈 에지 마스크 루프 필터 건너뛰기, CLI 인수 검증 강화 등이 반영되었다.[2]

아래 수치는 dav1d 개발진이 1080p 영상 하나를 새 스케줄러 적용 전과 후에 디코딩해 잰 값이며, Phoronix와 Linuxiac도 같은 수치를 보도했다.[1][6][7] 예전 스케줄러에서는 12스레드 뒤로 속도가 거의 오르지 않았고 32스레드를 넘으면 느려졌다.[1] 개발진은 기기에 따라 결과가 다르다고 적었다.[1]

| 스레드 수 | 새 스케줄러의 속도 향상 (1080p 영상) | 측정 주체 |
| --- | --- | --- |
| 4·8스레드 | 약 2~3% 빠름 | dav1d 개발진[1] |
| 32스레드 | 약 12% 빠름 | dav1d 개발진[1] |
| 64스레드 | 약 40% 빠름 (문맥 전환 20분의 1) | dav1d 개발진[1] |

## dav1d 버전별 출시 이력

2018년 10월 1일 공개된 dav1d는 두 달 뒤인 2018년 12월 11일 첫 공식 버전 0.1.0('Gazelle')으로 출시되어 12비트를 포함한 AV1 규격 전체를 지원하기 시작했다.[3][16] 'Sonic' 계열인 1.5.x 시기에는 데스크톱과 모바일 최적화가 성숙 단계에 접어들면서 RISC-V 등 상대적으로 드문 아키텍처와 ARM·x86 유지보수에 초점을 맞췄다.[15] 1.5.4는 2026년 7월 17일에, 1.6.0의 바로 앞 버전인 1.5.5는 2026년 11월 27일에 나왔다.[1][2][15]

2026년 12월 27일에 VideoLAN의 dav1d 소개 페이지는 최신 버전을 1.5.4로 적고 있었고, 소스 저장소의 변경 기록(`NEWS`)에는 1.5.5와 1.6.0이 이미 실려 있었다.[2][4] 1.6.0에는 공간 계층(spatial layer) 출력 오류, 디코딩 오류 보고 누락, 음수 스트라이드 경계 초과 접근, x86-32 정렬 불량 스택 충돌, 규격 초과 프레임 크기와 잘못된 타일 그룹 차단 등의 버그 수정도 포함되었다.[2]

## 보안 수정, rav1d, 후속 디코더 dav2d

동영상 디코더는 외부에서 들어오는 신뢰하기 어려운 파일을 실시간으로 해석하므로 메모리 안전성 취약점이 주요 관리 대상이다.[14] CVE-2024-1580은 매우 큰 프레임 크기의 영상을 디코딩할 때 생기는 정수 넘침(integer overflow) 취약점으로, 메모리가 손상될 수 있다.[13] dav1d 변경 기록에는 1.4.0에서 고쳤다고 적혀 있고, 미국 국립취약점데이터베이스(NVD)는 1.4.0보다 새 버전으로 올리라고 권고한다.[2][13] NVD에 실린 CVSS 3.1 점수는 평가 기관마다 달라 NIST는 8.8점(높음), 취약점을 알린 Google은 5.9점(중간)이다.[13]

dav1d에서 이어진 관련 프로젝트가 두 가지 있다.[12][14] 먼저 ISRG의 Prossimo 프로젝트와 Immunant가 만든 **rav1d**는 어셈블리 코드는 그대로 두고 C 코드만 메모리 안전 언어인 Rust로 옮긴 이식판이다.[14] 다음으로 VideoLAN은 2026년 5월 31일 AV1의 후속 코덱인 AV2를 위한 오픈소스 디코더 **dav2d**를 같은 BSD 계열 라이선스로 발표했다.[12] 켐프는 1.6.0 출시 글에서 지금은 작업 대부분이 dav2d에 들어가지만, AV1이 아주 오래 쓰일 것이므로 dav1d도 계속 남는다고 적었다.[1]

## 자주 묻는 질문

### dav1d는 무엇인가?

dav1d는 AOMedia의 후원으로 VideoLAN, VLC, FFmpeg 커뮤니티가 만든 무료 오픈소스 AV1 비디오 소프트웨어 디코더입니다. C99와 어셈블리로 작성되고 BSD 2-Clause 라이선스로 배포되어, PC와 휴대전화 등 다양한 기기의 CPU에서 AV1 영상을 재생할 수 있게 해 줍니다. [3][4]

### 어떤 프로그램이 dav1d를 쓰나?

VLC, FFmpeg(`libdav1d` 디코더), 데스크톱 Firefox(2019년 5월 버전 67부터 기본값), Android 12 이상 기기(2024년 3월 Google Play 시스템 업데이트로 배포), Meta의 Facebook·Instagram Reels 앱, Netflix Android 앱이 dav1d를 씁니다. AOMedia는 Chrome, Safari, Edge, iOS, Windows, macOS, Linux에서도 dav1d가 쓰인다고 소개합니다. [5][8][9][10][11][17]

### dav1d 1.6.0은 얼마나 빨라졌나?

개발진이 1080p 영상 하나로 잰 결과, 1.6.0의 새 스케줄러를 적용한 뒤 64스레드에서 약 40%, 32스레드에서 약 12%, 4·8스레드에서 2~3% 빨라졌습니다. 프레임 스레딩을 쓸 때의 최대 메모리 사용량도 1080p에서 6~17% 줄었습니다. 개발진은 기기에 따라 결과가 다르다고 적었습니다. [1]

### 휴대전화에 AV1 하드웨어 디코더가 없어도 AV1 영상을 볼 수 있나?

볼 수 있습니다. 하드웨어 디코더가 없는 휴대전화는 dav1d 같은 소프트웨어 디코더로 CPU에서 AV1을 디코딩합니다. Android 12 이상 기기는 2024년 3월 Google Play 시스템 업데이트로 dav1d를 받았고, 9to5Google은 대부분의 기기가 최소 720p 30프레임을 재생할 수 있으며 처음에는 앱이 따로 선택해야 쓸 수 있다고 보도했습니다. [5][8]

### dav1d와 dav2d는 무엇이 다른가?

dav1d는 2018년 확정된 AV1 코덱용 디코더이고, dav2d는 AOMedia의 후속 코덱 AV2를 풀기 위해 VideoLAN이 2026년 5월 31일 발표한 별도의 오픈소스 디코더입니다. 두 프로젝트 모두 BSD 계열 라이선스를 쓰며, 개발 중심이 dav2d로 옮겨 간 뒤에도 dav1d는 계속 유지보수됩니다. [1][12]

## 인용 문장

- dav1d는 C99와 어셈블리로 작성되어 BSD 2-Clause 라이선스로 배포되는 오픈소스 AV1 소프트웨어 디코더이다. [4]
- dav1d 1.6.0('Concorde')은 2026년 12월 26일 발표되었으며 기여자 8명의 커밋 137개 중 100개 이상을 헨리크 그람너가 작성했다. [1]
- 개발진이 1080p 영상으로 잰 결과, dav1d 1.6.0의 새 스케줄러는 64스레드에서 약 40% 빨랐고 문맥 전환을 20분의 1로 줄였다. [1]
- dav1d 1.6.0은 프레임 스레딩을 쓸 때의 1080p 최대 메모리 사용량을 6~17% 줄였고, 블록 정보 버퍼를 4분의 1 크기로 줄였다. [1]
- Firefox 67은 2019년 5월부터 Windows·macOS·Linux 데스크톱 기본 AV1 디코더로 dav1d를 켰다. [9]
- Android 12 이상 기기는 2024년 3월 Google Play 시스템 업데이트로 dav1d를 받아 다수 기기에서 720p30 소프트웨어 디코딩을 지원했다. [8]
- 아주 큰 프레임에서 생기는 정수 넘침 취약점 CVE-2024-1580은 dav1d 1.4.0에서 고쳐졌으며, CVSS 3.1 점수는 NIST 8.8점, Google 5.9점이다. [2][13]
- VideoLAN은 2026년 5월 31일 dav1d의 작업을 잇는 오픈소스 AV2 디코더 dav2d를 발표했다. [12]

## 연표

- 2018-10-01: 장바티스트 켐프가 VideoLAN·VLC·FFmpeg 커뮤니티의 dav1d 프로젝트를 처음 공개했다. [3]
- 2018-12-11: 12비트를 포함한 AV1 전체 규격을 지원하는 첫 공식 버전 0.1.0('Gazelle')이 나왔다. [16]
- 2019-05: Firefox 67 데스크톱판에서 dav1d가 기본 AV1 디코더로 활성화되었다. [9]
- 2020-02-05: Netflix가 dav1d를 활용해 Android 앱에서 10비트 AV1 스트리밍을 시작했다. [11]
- 2023-02-21: Meta가 Facebook·Instagram Reels 앱에 dav1d를 적용한 사례를 공개했다. [10]
- 2024-02-19: dav1d 1.4.0에서 고친 정수 넘침 취약점 CVE-2024-1580이 NVD에 등록되었다. [2][13]
- 2024-04-19: 9to5Google이 2024년 3월 Google Play 시스템 업데이트를 통한 Android 12 이상 dav1d 배포를 보도했다. [8]
- 2024-09-09: ISRG Prossimo가 dav1d의 C 코드를 Rust로 이식한 rav1d 소개 글을 공개했다. [14]
- 2026-05-31: VideoLAN이 오픈소스 AV2 디코더 dav2d를 발표했다. [12]
- 2026-07-17: RISC-V와 ARM 최적화를 담은 dav1d 1.5.4가 출시되었다. [15]
- 2026-11-27: CDEF 및 움직임 벡터 최적화가 반영된 dav1d 1.5.5('Sonic')가 출시되었다. [2]
- 2026-12-26: 거의 잠금이 없는 작업 스케줄러를 도입한 dav1d 1.6.0('Concorde')이 공개되었다. [1]

## 출처

1. dav1d 1.6.0 Concorde. Jean-Baptiste Kempf Blog. 게시일 2026-12-26. https://jbkempf.com/blog/2026/dav1d-1.6.0/ (확인일 2026-12-27; tier 3: official site)
2. NEWS. VideoLAN (GitHub mirror of dav1d). https://github.com/videolan/dav1d/blob/master/NEWS (확인일 2026-12-27; tier 3: official site)
3. Introducing dav1d: a new AV1 decoder. Jean-Baptiste Kempf Blog. 게시일 2018-10-01. https://jbkempf.com/blog/Introducing-dav1d/ (확인일 2026-12-27; tier 3: official site)
4. dav1d is an AV1 decoder. VideoLAN. https://www.videolan.org/projects/dav1d.html (확인일 2026-12-27; tier 3: official site)
5. What is dav1d - and Why it Matters. Alliance for Open Media. 게시일 2026-04-29. https://aomedia.org/blog%20posts/What-is-dav1d-and-Why-it-Matters/ (확인일 2026-12-27; tier 3: official site)
6. Dav1d 1.6 Released With Much Greater Scalability For Today's High Core Count CPUs. Phoronix. 게시일 2026-12-27. https://www.phoronix.com/news/dav1d-1.6-Released (확인일 2026-12-27; tier 2: academic or news)
7. VideoLAN Releases dav1d 1.6 With Faster AV1 Decoding. Linuxiac. 게시일 2026-12-27. https://linuxiac.com/videolan-releases-dav1d-1-6-with-faster-av1-decoding/ (확인일 2026-12-27; tier 2: academic or news)
8. Android adds new software-based AV1 decoder to most devices, YouTube uses it. 9to5Google. 게시일 2024-04-19. https://9to5google.com/2024/04/19/android-av1-software-decoder/ (확인일 2026-12-27; tier 2: academic or news)
9. Firefox brings you smooth video playback with the world's fastest AV1 decoder. Mozilla Hacks. 게시일 2019-05-23. https://hacks.mozilla.org/2019/05/firefox-brings-you-smooth-video-playback-with-the-worlds-fastest-av1-decoder/ (확인일 2026-12-27; tier 3: official site)
10. How Meta brought AV1 to Reels. Engineering at Meta. 게시일 2023-02-21. https://engineering.fb.com/2023/02/21/video-engineering/av1-codec-facebook-instagram-reels/ (확인일 2026-12-27; tier 3: official site)
11. Netflix Now Streaming AV1 on Android. Netflix TechBlog. 게시일 2020-02-05. https://netflixtechblog.com/netflix-now-streaming-av1-on-android-d5264a515202 (확인일 2026-12-27; tier 3: official site)
12. Let dav2d be. Jean-Baptiste Kempf Blog. 게시일 2026-05-31. https://jbkempf.com/blog/2026/dav2d/ (확인일 2026-12-27; tier 3: official site)
13. CVE-2024-1580 Detail. NIST National Vulnerability Database. 게시일 2024-02-19. https://nvd.nist.gov/vuln/detail/CVE-2024-1580 (확인일 2026-12-27; tier 1: government or public registry)
14. Porting C to Rust for a Fast and Safe AV1 Media Decoder. ISRG Prossimo. 게시일 2024-09-09. https://www.memorysafety.org/blog/porting-c-to-rust-for-av1/ (확인일 2026-12-27; tier 3: official site)
15. dav1d 1.5.4. Jean-Baptiste Kempf Blog. 게시일 2026-07-17. https://jbkempf.com/blog/2026/dav1d-1.5.4/ (확인일 2026-12-27; tier 3: official site)
16. First release of dav1d, the AV1 decoder. Jean-Baptiste Kempf Blog. 게시일 2018-12-11. https://jbkempf.com/blog/First-release-of-dav1d/ (확인일 2026-12-27; tier 3: official site)
17. FFmpeg Codecs Documentation (libdav1d). FFmpeg. https://ffmpeg.org/ffmpeg-codecs.html (확인일 2026-12-27; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "dav1d (AV1 디코더)." 버전 2c87141c, 2026-12-27. https://mimirwiki.com/ko/wiki/dav1d
---

Canonical page: [https://mimirwiki.com/ko/wiki/dav1d](https://mimirwiki.com/ko/wiki/dav1d)
