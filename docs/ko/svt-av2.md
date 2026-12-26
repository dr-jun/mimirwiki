---
title: "SVT-AV2 (오픈소스 AV2 영상 인코더)"
subtitle: "Alliance for Open Media(AOMedia)의 차세대 AV2 영상 규격용 BSD 3-Clause Clear 라이선스 오픈소스 인코더(2026년 12월 첫 공식 릴리스 v0.1)"
canonical_url: https://mimirwiki.com/ko/wiki/svt-av2
language: ko
page_class: entity
revision_sha256: 872ad883f65f84fe1557799d460af4390e7eef07b1223c3f0552a0a51abcd9ff
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/ko/wiki/svt-av2.md
  txt: https://mimirwiki.com/ko/wiki/svt-av2.txt
  json: https://mimirwiki.com/ko/wiki/svt-av2.json
  jsonld: https://mimirwiki.com/ko/wiki/svt-av2.jsonld
translations:
  en: https://mimirwiki.com/wiki/svt-av2
  ja: https://mimirwiki.com/ja/wiki/svt-av2
  zh: https://mimirwiki.com/zh/wiki/svt-av2
  es: https://mimirwiki.com/es/wiki/svt-av2
  de: https://mimirwiki.com/de/wiki/svt-av2
  fr: https://mimirwiki.com/fr/wiki/svt-av2
  pt: https://mimirwiki.com/pt/wiki/svt-av2
  ru: https://mimirwiki.com/ru/wiki/svt-av2
  it: https://mimirwiki.com/it/wiki/svt-av2
  hi: https://mimirwiki.com/hi/wiki/svt-av2
  ar: https://mimirwiki.com/ar/wiki/svt-av2
---

> Canonical page: [https://mimirwiki.com/ko/wiki/svt-av2](https://mimirwiki.com/ko/wiki/svt-av2)

# SVT-AV2 (오픈소스 AV2 영상 인코더)

> AOMedia가 2026년 5월 28일 AV2 v1.0.0 규격과 libavm 참조 코드를 발표한 뒤, SVT-AV2(저장소 생성 2026-03-26)는 12월 공개 테스트 후보를 거쳐 12월 22일 태그·12월 25일(01:19 UTC) GitHub 게시된 v0.1(커밋 3864e44)을 첫 공식 릴리스로 선보였다. 8비트·10비트 YUV/Y4M 입력, 프리셋 MRS(-2)~M5(기본 M5), 랜덤 액세스(VOD), 2~4뷰 멀티뷰 인코딩, IVF/원시 OBU 출력을 지원하며 libavm v1.0.0과 비트 단위 일치를 검증한다. 2026년 12월 26일 GitHub 기준 스타 250개, 포크 18개, 열린 이슈 27개다. 필름 그레인 합성·HDR 메타데이터·실시간 모드·무손실 코딩은 미지원이며, 독립 BD-rate·속도 벤치마크는 확인되지 않았다.

SVT-AV2(Scalable Video Technology for AV2)는 Alliance for Open Media(AOMedia)의 차세대 영상 코덱 규격 AV2를 위한 오픈소스 소프트웨어 인코더다. AOMedia Software Implementation Working Group(SIWG) 산하에서 SVT-AV1 아키텍처를 기반으로 개발되며, BSD 3-Clause Clear 라이선스로 배포되고 라이브러리와 명령줄 도구 이름은 모두 svtav2다.

**다른 이름:** SVT-AV2, Scalable Video Technology for AV2, svtav2, AOMediaCodec/SVT-AV2

## 핵심 정보

- **개발 워킹그룹:** AOMedia Software Implementation Working Group (SIWG) [5]
- **라이선스:** BSD 3-Clause Clear + AOMedia Patent License 1.0 [6]
- **첫 공식 릴리스:** v0.1 (태그 2026-12-22, 게시 2026-12-25 01:19 UTC, 커밋 3864e44) [3]
- **라이브러리 / CLI 명칭:** svtav2 [1]
- **GitHub 현황:** 스타 250, 포크 18, 열린 이슈 27 (2026-12-26 기준) (기준 2026-12-26) [2]
- **기반 코덱 규격:** AV2 v1.0.0 (2026-05-28 공개) [8]

## 기본 정보

- **이름:** SVT-AV2 (svtav2) [5]
- **주관 컨소시엄:** Alliance for Open Media (SIWG) [5]
- **주 언어:** C (x86-64·AArch64 SIMD 포함) [2]
- **라이선스:** BSD 3-Clause Clear License [6]
- **저장소 생성일:** 2026년 3월 26일 [2]
- **최신 릴리스:** v0.1 (태그 2026-12-22, 게시 2026-12-25) [4]
- **검증 참조 디코더:** libavm v1.0.0 (AV2 규격) [5]
- **CI 지원 플랫폼:** Linux, macOS, Windows (64비트 x86-64·AArch64) [7]

## SVT-AV1 계보와 AV2 규격과의 관계

SVT-AV2는 AOMedia의 차세대 **AV2** 영상 코딩 규격을 SVT-AV1(인텔·넷플릭스 공동 출발, 2020년 8월 AOMedia SIWG 채택)에서 이어받은 멀티스레드·프로세스 기반 SVT 아키텍처로 구현한 프로젝트다.[5] AOMedia는 **2026년 5월 28일** AV2 비트스트림·디코딩 규격 v1.0.0과 `avm` 참조 소프트웨어를 공개하며 스트리밍, 방송, 실시간 화상회의, AR/VR, 멀티뷰·분할화면, 화면 콘텐츠 처리 강화를 목표로 제시했다.[8][9]

VOD, 실시간 통신(RTC), 라이브 스트리밍, 정지 영상을 겨냥하며 라이브러리와 명령줄 도구 모두 `svtav2`라는 이름을 사용한다.[5] 기술 매체 Phoronix는 인텔 등 참여 기관들이 공식 AOMedia 프로젝트로 개발을 이끌며 SVT-AV1의 뒤를 잇는 인코더로 주목받고 있다고 전했다.[10][11]

## 2026년 12월 v0.1 릴리스 변경 항목과 지원 범위

2026년 12월 19일 `v0.1-rc2` 공개 보도 이후 `AOMediaCodec/SVT-AV2`는 12월 22일 태그(커밋 `3864e44`, Christopher Degawa GPG 서명), 12월 25일 01:19 UTC GitHub 게시 일정으로 첫 공식 버전 **`v0.1`**을 발표했다.[3][4][11] `v0.1` 릴리스 노트 전체 변경 항목은 다음과 같다.

- **Encoder**: 큰 프레임 오버슈트 크기에 맞춰 1패스 VBR 최대 q 범위 확대(#609), U/V 계수 상관을 활용한 교차 성분 변환(CCTX) 및 인터 2차 변환(IST) 최적화(#612).[4]
- **Arm**: 광학 흐름 정제를 위한 고비트심도 바이큐빅 기울기 보간의 Arm Neon 구현 추가(#611).[4]
- **Build and CI**: `avm`에서 `PATENTS` 파일을 다시 가져와 `PATENTS.md`에서 `PATENTS`로 이름 변경(#610), 포크 PR 빌드 시 정확한 PR 헤드 커밋 체크아웃 및 cone 모드 컴파일 액션 탐색 수정(#613).[4]

README 기준 `v0.1`은 `libavm v1.0.0`과 비트 단위 복원 일치를 검증하며 **랜덤 액세스(VOD)**, 프리셋 **MRS(-2)·MR(-1)·M0~M5**(기본 M5), CRF(기본)·CQP·상한 CRF·1/2패스 VBR(CBR은 실험적 저지연 전용), **8/10비트** 원시 YUV·Y4M(4:2:0·4:2:2·4:4:4), **2~4개 멀티뷰 스트림**, IVF/원시 OBU 출력을 지원한다.[5] 반면 필름 그레인 합성, HDR 메타데이터, 색공간 신호, 리사이즈·참조 스케일링, 스위치 프레임, 무손실 코딩, 세그멘테이션(`--aq-mode 1`, ROI 맵), 실시간(`--rtc`) 모드는 아직 지원하지 않으며 FFmpeg·GStreamer·HandBrake·libavif 본선에도 미통합 상태다(`ffmpeg_plugin/`에 FFmpeg n9.0용 패치 시리즈 제공).[5][11]

## 빌드 요구 사항, CPU SIMD 및 라이선스

SVT-AV2는 CMake로 64비트 플랫폼에서만 빌드되며(32비트 미지원) x86-64 환경에는 NASM이 추가로 필요하다.[5][7] CI 검증 대상은 **Linux x86-64**(GCC, Clang), **macOS** Apple Silicon·x86-64(Apple Clang), **Windows x86-64**(Visual Studio 2019, MinGW-w64 GCC)다.[7]

런타임에 CPU가 지원하는 가장 빠른 SIMD 경로를 자동 선택하며, x86-64에서는 **SSE2·SSSE3·SSE4.1·AVX2·AVX-512**, AArch64에서는 **Neon**(RDM, DotProd, I8MM 포함)·**SVE·SVE2**를 지원한다.[7] 문서는 다중 코어와 AVX2 또는 Neon을 권장하며, MRS~M0 프리셋은 작은 클립에서도 1 GB 이상 메모리를 쓸 수 있다고 안내한다.[7]

라이선스는 **BSD 3-Clause Clear License**(Copyright 2021, Alliance for Open Media)로 상업적 이용과 재배포를 허용하되 BSD 파일 자체에는 특허 라이선스를 부여하지 않는다고 명시하며, README는 **Alliance for Open Media Patent License 1.0** 적용을 함께 안내한다.[5][6]

## 저장소 현황과 미확인 사항

2026년 12월 26일 GitHub API 기준 `AOMediaCodec/SVT-AV2`는 **스타 250개, 포크 18개, 워처 14개, 열린 이슈 27개**(2026-03-26 생성, 주 언어 C)를 기록했다.[2] README는 열린 PR을 최대 10개로 제한하고 AI 도구 보조 기여도 팀 검토 하에 허용한다고 명시한다.[5]

2026년 12월 26일 기준 SVT-AV1이나 `libavm` 대비 **독립 제3자 BD-rate 압축 효율·인코딩 속도 벤치마크**는 아직 공개되지 않았으며(Phoronix는 12월 25일 초기 CPU 테스트 착수 예정 언급), **상용 하드웨어 AV2 디코더 보급 일정**도 인용 출처에서 확인되지 않았다.[5][10]

## 자주 묻는 질문

### SVT-AV2는 SVT-AV1과 무엇이 다르고 AV2 규격은 언제 공개됐습니까?

SVT-AV2는 SVT-AV1의 멀티스레드 SVT 아키텍처를 계승해 차세대 AV2 규격을 구현한 인코더입니다. AOMedia는 AV2 v1.0.0 규격과 참조 소프트웨어를 2026년 5월 28일 공개했습니다. [5][8]

### v0.1 첫 공식 릴리스의 주요 변경 사항은 무엇입니까?

1패스 VBR 최대 q 범위 확대(#609), CCTX·IST 변환 최적화(#612), Arm Neon 고비트심도 바이큐빅 기울기 보간 추가(#611), avm에서 PATENTS 파일 재도입 및 이름 변경(#610), 포크 PR 빌드 체크아웃 수정(#613)이 포함됐습니다. [4]

### 상업용 스트리밍 서비스나 소프트웨어에 SVT-AV2를 포함할 수 있습니까?

네. 저작권·면책 고지를 유지하면 BSD 3-Clause Clear 라이선스(README상 AOMedia Patent License 1.0 병행) 조건으로 이용할 수 있습니다. 다만 v0.1 초기 버전이어서 커밋 간 CLI 옵션·출력·API가 바뀔 수 있습니다. [5][6]

### SVT-AV2의 라이브러리와 CLI 도구 이름은 무엇입니까?

인코더 라이브러리와 명령줄 실행 파일 이름 모두 svtav2입니다. [1][5]

### 어떤 플랫폼·CPU 최적화와 기능이 지원되거나 아직 빠져 있습니까?

64비트 Linux·macOS·Windows와 x86-64(AVX-512까지, NASM 필요)·AArch64(Neon·SVE·SVE2) SIMD를 지원하며 VOD 8/10비트·2~4뷰 멀티뷰가 동작합니다. 필름 그레인, HDR 메타데이터, 무손실 코딩, 세그멘테이션, 실시간 모드, FFmpeg·HandBrake 본선 통합은 아직 미지원입니다. [5][7]

## 인용 문장

- SVT-AV2 v0.1(커밋 3864e44, 2026-12-22 태그·12-25 게시)은 AOMedia SIWG 산하 AV2 소프트웨어 인코더의 첫 공식 릴리스다. [3][4]
- AOMedia는 2026년 5월 28일 AV2 v1.0.0 규격과 libavm 참조 코드를 공개했다. [8]
- SVT-AV2는 BSD 3-Clause Clear 라이선스(특허 허여 부인)와 README에 명시된 AOMedia Patent License 1.0으로 배포된다. [5][6]
- 2026년 12월 26일 GitHub 기준 스타 250개·포크 18개·열린 이슈 27개이며, 독립 BD-rate·속도 벤치마크는 미확인이다. [2][10]

## 연표

- 2020-08: 선행 프로젝트 SVT-AV1이 AOMedia Software Implementation Working Group에 채택됐다. [5]
- 2026-03-26: AOMediaCodec/SVT-AV2 GitHub 저장소가 생성됐다. [2]
- 2026-05-28: AOMedia가 AV2 규격 v1.0.0과 AVM 참조 코드를 공개했다. [8]
- 2026-12-19: Phoronix가 v0.1-rc2 단계의 SVT-AV2 공개 테스트 가능 소식을 보도했다. [11]
- 2026-12-22: 첫 공식 릴리스 v0.1(커밋 3864e44)이 태그됐다. [3]
- 2026-12-25: v0.1이 GitHub Releases(01:19 UTC)에 게시됐고 Phoronix가 공식 릴리스 소식을 전했다. [4][10]

## 출처

1. AOMediaCodec/SVT-AV2 GitHub Repository. GitHub / Alliance for Open Media. https://github.com/AOMediaCodec/SVT-AV2 (확인일 2026-12-26; tier 3: official site)
2. AOMediaCodec/SVT-AV2 GitHub REST API Metadata. GitHub. https://api.github.com/repos/AOMediaCodec/SVT-AV2 (확인일 2026-12-26; tier 3: official site)
3. SVT-AV2 Release [v0.1] - 2026-12-22. GitHub / Alliance for Open Media. 게시일 2026-12-22. https://github.com/AOMediaCodec/SVT-AV2/releases/tag/v0.1 (확인일 2026-12-26; tier 3: official site)
4. SVT-AV2 v0.1 Release JSON (GitHub API). GitHub. 게시일 2026-12-25. https://api.github.com/repos/AOMediaCodec/SVT-AV2/releases/tags/v0.1 (확인일 2026-12-26; tier 3: official site)
5. SVT-AV2 README.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/README.md (확인일 2026-12-26; tier 3: official site)
6. SVT-AV2 LICENSE.md (BSD 3-Clause Clear License). GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/LICENSE.md (확인일 2026-12-26; tier 3: official site)
7. SVT-AV2 System-Requirements.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/Docs/System-Requirements.md (확인일 2026-12-26; tier 3: official site)
8. AV2 Specification v1.0.0. Alliance for Open Media. 게시일 2026-05-28. https://av2.aomedia.org/ (확인일 2026-12-26; tier 3: official site)
9. Alliance for Open Media Official Website. Alliance for Open Media. https://aomedia.org/ (확인일 2026-12-26; tier 3: official site)
10. SVT-AV2 v0.1 Tagged As First Official Release. Phoronix. 게시일 2026-12-25. https://www.phoronix.com/news/SVT-AV2-0.1 (확인일 2026-12-26; tier 2: academic or news)
11. SVT-AV2 Available For Testing As First Open-Source AV2 Encoder. Phoronix. 게시일 2026-12-19. https://www.phoronix.com/news/SVT-AV2-Available (확인일 2026-12-26; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "SVT-AV2 (오픈소스 AV2 영상 인코더)." 버전 872ad883, 2026-12-26. https://mimirwiki.com/ko/wiki/svt-av2
---

Canonical page: [https://mimirwiki.com/ko/wiki/svt-av2](https://mimirwiki.com/ko/wiki/svt-av2)
