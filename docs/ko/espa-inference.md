---
title: "ESPA (내 컴퓨터에서 돌아가는 AI 비서)"
subtitle: "매개변수 1조 6천억 개 모델을 노트북에서 돌리는 프로그램"
canonical_url: https://mimirwiki.com/ko/wiki/espa-inference
language: ko
page_class: entity
revision_sha256: d606fa945270a9524e17eb4fb85d6dd3138697e3d23336b5afa2d4e1c09289eb
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/espa-inference.md
  txt: https://mimirwiki.com/ko/wiki/espa-inference.txt
  json: https://mimirwiki.com/ko/wiki/espa-inference.json
  jsonld: https://mimirwiki.com/ko/wiki/espa-inference.jsonld
translations:
  en: https://mimirwiki.com/wiki/espa-inference
  ja: https://mimirwiki.com/ja/wiki/espa-inference
  zh: https://mimirwiki.com/zh/wiki/espa-inference
  es: https://mimirwiki.com/es/wiki/espa-inference
  de: https://mimirwiki.com/de/wiki/espa-inference
  fr: https://mimirwiki.com/fr/wiki/espa-inference
  pt: https://mimirwiki.com/pt/wiki/espa-inference
  ru: https://mimirwiki.com/ru/wiki/espa-inference
  it: https://mimirwiki.com/it/wiki/espa-inference
  hi: https://mimirwiki.com/hi/wiki/espa-inference
  ar: https://mimirwiki.com/ar/wiki/espa-inference
---

> Canonical page: [https://mimirwiki.com/ko/wiki/espa-inference](https://mimirwiki.com/ko/wiki/espa-inference)

# ESPA (내 컴퓨터에서 돌아가는 AI 비서)

> ESPA는 베이징대학교 DAGroup 연구팀이 만든 무료 로컬 AI 비서이며, 모델 파일을 SSD에 두고 필요한 부분만 읽어 와 그래픽 메모리 24GB 노트북에서 매개변수 1조 6천억 개인 딥시크 V4 프로를 초당 약 2.1토큰 속도로 돌린다. 같은 노트북에서 더 작은 딥시크 V4.1 플래시는 초당 9~21토큰으로 돌아간다. 맥, 윈도, 리눅스용 설치 파일이 있고 자체 코드는 MIT 라이선스다. 이 시험에는 노트북의 메모리도 160GiB를 썼고, 1조 6천억 개 모델에는 빈 디스크 1.7TiB가 필요하다.

ESPA는 큰 AI 모델을 인터넷 서버로 보내지 않고 내 컴퓨터에서 돌리는 무료 AI 비서 프로그램이다. 베이징대학교 DAGroup 연구팀이 ESPA를 만들었고 LUMI라는 엔진을 쓴다. 이용자는 개인 자료를 기기 안에 둔 채 메일 초안 작성, 일정 잡기, 위챗 메시지 보내기에 ESPA를 쓴다.

**다른 이름:** ESPA, LUMI, Edge-Safe Personal Assistant, DAGroup-PKU ESPA

## 핵심 정보

- **개발 팀:** 베이징대학교 DAGroup 연구팀 (ESPA 앱, LUMI 엔진) [1]
- **1조 6천억 모델 노트북 속도:** RTX 5090 노트북 기본 방식 2.07토큰/초, 빠른 방식 2.406토큰/초 (기준 2026-12-31) [1]
- **7,480억 모델 노트북 속도:** 기본 방식 공식 FP8 9.871토큰/초, 2비트 20.516토큰/초 (기준 2026-12-31) [1]
- **필요한 빈 디스크 공간:** 딥시크 V4 프로 1.7TiB, V4.1 플래시 550GiB~1.1TiB (기준 2026-12-31) [1]
- **최신 맥 판:** ESPA for Mac 2.3.1 (빌드 35), 애플 실리콘, macOS 26.2 이상 (기준 2026-12-31) [5]
- **라이선스:** ESPA 자체 코드와 문서는 MIT 라이선스 [1]

## 기본 정보

- **정식 이름:** Edge-Safe Personal Assistant (ESPA) [1]
- **추론 엔진:** LUMI (Local Ultra-Large Model Inference) [1]
- **개발 팀:** 베이징대학교 DAGroup 연구팀 [1]
- **논문 원고 제출일:** 2026년 12월 17일 (arXiv:2612.29160, 동료 심사 전) [2]
- **최신 맥 판:** 2.3.1 (빌드 35, 2026년 12월 25일 공개) [5]
- **윈도·리눅스 판:** 0.4.10-r2 (윈도 x64, 리눅스 x86-64, RTX 스파크 ARM64) (기준 2026-12-31) [1]
- **라이선스:** MIT (자체 코드·문서 기준, 외부 구성요소는 별도) [1]
- **맥 요구 사양:** 애플 실리콘, macOS 26.2 이상 (애플 공증 미적용) [5]
- **윈도·리눅스 GPU:** 지포스 RTX 30·40·50 시리즈, CUDA 13 드라이버 (기준 2026-12-31) [1]
- **빈 디스크(딥시크 V4 프로):** 1.7TiB (기준 2026-12-31) [1]
- **빈 디스크(V4.1 플래시):** 550GiB~1.1TiB (기준 2026-12-31) [1]
- **아이폰 지원 상태:** 논문은 12GB 폰 시험 보고, 깃허브 코드만으로는 앱 빌드 불가 (기준 2026-12-31) [1]

## ESPA가 무엇인지

ESPA(Edge-Safe Personal Assistant)는 큰 AI 모델을 외부 서버로 보내지 않고 내 컴퓨터에서 직접 돌리는 무료 AI 비서 프로그램이다.[1][2] 베이징대학교 DAGroup 연구팀이 ESPA와 함께 초대형 모델을 기기에서 돌리는 LUMI 엔진을 만들었다.[1]

AI 모델은 학습하면서 맞추는 내부 수치인 매개변수(parameter)로 지식을 저장한다.[2] 매개변수가 1조 개를 넘는 AI 모델은 보통 대형 서버가 필요하다.[2] ESPA는 모델 파일을 고속 저장 장치인 SSD(solid-state drive)에 두고 필요한 부분만 읽어 온다.[1][2]

ESPA는 메일 초안 쓰기, 일정 잡기, 위챗 메시지 보내기 같은 비서 기능을 제공한다.[1] ESPA는 개인 정보에 접근하거나 외부로 요청을 보낼 때 사용자의 허락을 받는다.[2][3] ESPA의 자체 코드와 문서는 MIT 라이선스로 공개됐고 외부 구성요소는 각 라이선스를 따른다.[1]

## ESPA의 노트북과 맥 속도 측정 결과

ESPA의 속도와 비교 수치는 모두 개발팀이 직접 잰 값이며 기준일은 2026년 12월 31일이다.[1][2][6] 속도는 AI가 답을 쓸 때 초당 만들어 내는 낱말 조각인 토큰(token) 수로 나타낸다.[1] 양자화(quantization)는 모델 숫자의 자리수를 2비트 등으로 줄여 파일 크기와 메모리 사용량을 줄이는 방법이다.[1]

첫 번째 표는 RTX 5090 노트북(그래픽 메모리 24GB, 메모리 160GiB를 저장 공간으로 사용)에서 잰 답 생성 속도다.[1][6]

| 모델 | 매개변수 | 기본 방식(토큰/초) | 빠른 방식(토큰/초) |
| --- | --- | --- | --- |
| 딥시크 V4 프로 | 1조 6천억 | 2.07 | 2.406 |
| 뮤즈 스파크 오픈 | 8,160억 | 2.599 | 2.593 |
| 딥시크 V4.1 플래시 (공식 FP8) | 7,480억 | 9.871 | 11.162 |
| 딥시크 V4.1 플래시 (2비트로 줄인 것) | 7,480억 | 20.516 | 22.591 |

빠른 방식은 계산을 어림잡아 답이 달라질 수 있다고 개발팀이 적었다.[1] 2026년 11월 7일 딥시크 V4 프로 측정 기록은 리눅스와 NVMe SSD, 일부 계층 양자화를 쓴 24GB 노트북 조건을 상세히 남겼다.[6]

두 번째 표는 2026년 12월 31일 기준 애플 M5 맥스(통합 메모리 128GiB) 맥에서 개발팀이 잰 답 생성 속도다.[1]

| 모델 | 애플 M5 맥스 속도(토큰/초) |
| --- | --- |
| 딥시크 V4 프로 | 1.52 |
| 딥시크 V4.1 플래시 (공식 FP8) | 8.92 |
| 딥시크 V4.1 플래시 (2비트) | 18.31 |

프로젝트 페이지는 ESPA 시연 영상의 재생 속도를 로컬 생성 영상 기준 2~4배로 높였다고 밝힌다.[4]

## ESPA를 돌리는 데 필요한 사양

ESPA는 맥, 윈도, 리눅스, RTX 스파크용 설치 파일을 제공하며 모델 파일은 사용자가 따로 내려받는다.[1][5] 2026년 12월 31일 기준 운영체제별 요구 사양은 다음과 같다.[1]

- **맥:** 애플 실리콘 맥과 macOS 26.2 이상이 필요하며, 최신 판은 2026년 12월 25일 공개된 2.3.1(빌드 35)이다.[1][5]
- **윈도 x64와 리눅스 x86-64:** 0.4.10-r2 설치 파일은 엔비디아 SM120 계열 GPU를 겨냥한다. ESPA는 지포스 RTX 30·40·50 시리즈와 CUDA 13 드라이버에서 돌아간다.[1]
- **RTX 스파크:** 윈도 11 ARM64와 통합 메모리 32GiB 환경용 0.4.10-r2 묶음이 따로 제공된다.[1]
- **빈 디스크 공간:** 딥시크 V4.1 플래시는 550GiB~1.1TiB, 딥시크 V4 프로는 1.7TiB가 필요하다.[1]

개발팀은 맥용 2.3.1 판이 애플의 보안 검사인 공증(notarization)을 받지 않아 처음 열 때 macOS가 실행을 막을 수 있다고 안내한다.[1][5]

## ESPA와 LUMI가 큰 모델을 돌리는 방식

최신 초대형 공개 모델은 매개변수를 여러 전문가 부분으로 나누고 토큰 하나를 만들 때 일부만 활성화한다.[1][3] 예를 들어 딥시크 V4 프로는 전체 1조 6천억 개 매개변수 중 토큰당 490억 개만 쓰며, 765.6GiB 분량의 전문가 가중치를 SSD에 둔다.[1][3]

LUMI 엔진은 그래픽 메모리, 시스템 메모리, SSD를 하나의 계층형 캐시로 묶어 관리한다.[2][3] LUMI는 자주 쓰는 부분을 메모리에 두고 나머지는 SSD에서 미리 읽어 오며, 읽는 일과 계산하는 일을 겹쳐서 처리한다.[1][2][3] 기본 방식은 원래 모델과 비트가 완전히 같은 결과(bit-exact)를 낸다.[2][3]

2026년 12월 17일 논문은 LUMI 위에서 동작하는 비서 최적화 두 가지도 소개한다.[2][3] 로그 구조 맥락(Log-Structured Context)은 대화 기록을 덧붙이기만 해 이전 대화의 계산 상태를 다시 쓰도록 한다.[2][3] 퓨즈드서치(FusedSearch)는 여러 차례의 웹 검색과 읽기를 한 번의 제한된 호출로 합치고, 외부 요청 전에는 사용자 승인을 거친다.[2][3]

## ESPA의 아이폰 지원 현황과 한계

2026년 12월 17일 아카이브(arXiv)에 올라온 ESPA 논문은 메모리 12GB 휴대전화에서 매개변수 7,480억 개 모델을 돌렸다고 적었다.[2] 이 논문은 동료 심사를 거치기 전 원고다.[2]

반면 개발팀은 2026년 12월 31일 기준 깃허브에 올라온 아이폰 코드만으로는 앱을 만들 수 없다고 밝혔다.[1] 아이폰 프로젝트 설정이 저장소에 없는 로컬 묶음 4개를 참조하기 때문이다.[1] 빠진 로컬 묶음은 `LLMCore`, `LLMEngineMLX`, `LLMEngineLlama`, `LLMEngineApple` 4개다.[1] 빌드 스크립트 `embed-qwen36-ftw.sh`도 공개 저장소에 없다.[1]

데스크톱 이용에도 몇 가지 제약이 따른다.[1][5] 이용자는 대용량 모델 파일을 따로 내려받아야 하며 딥시크 V4 프로 기준 빈 디스크 1.7TiB를 확보해야 한다.[1] 공개된 속도는 모두 개발팀이 잰 값이고, 맥 앱은 애플 공증을 받지 않았다.[1][5]

## 자주 묻는 질문

### ESPA란 무엇인가요?

ESPA는 베이징대학교 DAGroup 연구팀이 LUMI 엔진으로 만든 무료 로컬 AI 비서 프로그램입니다. 이용자는 개인 자료를 외부 서버로 보내지 않고 내 컴퓨터에서 메일 초안, 일정 관리, 위챗 메시지 보내기에 ESPA를 쓸 수 있습니다. [1][2]

### ESPA로 노트북에서 매개변수 1조 6천억 개 모델을 돌릴 수 있나요?

2026년 12월 31일 기준 개발팀 측정에 따르면 ESPA는 RTX 5090 노트북에서 1조 6천억 개 매개변수 딥시크 V4 프로를 돌립니다. 이 시험 노트북은 그래픽 메모리 24GB와 메모리 160GiB 캐시를 갖췄습니다. ESPA는 모델 파일을 SSD에 두고 필요한 부분만 읽어 오며 빈 디스크 1.7TiB가 필요합니다. [1][2][6]

### ESPA의 속도는 얼마나 빠른가요?

2026년 12월 31일 기준 개발팀 측정에서 ESPA는 RTX 5090 노트북 기본 방식으로 딥시크 V4 프로를 초당 2.07토큰 속도로 돌립니다. 애플 M5 맥스 맥에서 ESPA는 같은 모델을 초당 1.52토큰으로 돌립니다. 딥시크 V4.1 플래시는 같은 노트북 기본 방식에서 공식 FP8 9.871토큰, 2비트 20.516토큰을 기록했습니다. [1]

### ESPA를 실행하려면 어떤 하드웨어가 필요한가요?

ESPA는 애플 실리콘과 macOS 26.2 이상을 쓰는 맥에서 돌아갑니다. 윈도 x64와 리눅스 x86-64 PC에서는 지포스 RTX 30·40·50 시리즈 GPU와 CUDA 13 드라이버가 필요합니다. ESPA는 메모리 32GiB의 윈도 11 ARM64 RTX 스파크도 지원합니다. 모델에 따라 빈 디스크 공간도 550GiB에서 1.7TiB까지 필요합니다. [1][5]

### ESPA는 아이폰 앱으로도 쓸 수 있나요?

ESPA 아카이브 논문은 메모리 12GB 휴대전화에서 7,480억 개 모델을 돌렸다고 적었습니다. 그러나 2026년 12월 31일 기준 깃허브에 올라온 ESPA 코드만으로는 아이폰 앱을 만들 수 없습니다. 개발팀은 필요한 로컬 묶음 4개와 만들기 스크립트가 공개 저장소에서 빠져 있다고 밝혔습니다. [1][2]

### ESPA는 무료인가요?

ESPA의 자체 코드, 설치 파일, 문서는 2026년 12월 31일 기준 MIT 라이선스로 무료 공개돼 있습니다. 다만 외부 구성요소는 각자의 라이선스를 따르며, 모델 가중치 파일은 사용자가 따로 내려받아야 합니다. [1]

## 인용 문장

- ESPA는 베이징대학교 DAGroup 연구팀이 LUMI 추론 엔진 위에 만든 로컬 AI 비서 프로그램이며 자체 코드와 문서는 MIT 라이선스로 공개됐다. [1]
- 2026년 12월 31일 기준 개발팀 측정에서 ESPA는 그래픽 메모리 24GB와 메모리 160GiB 캐시를 쓴 RTX 5090 노트북에서 매개변수 1조 6천억 개 딥시크 V4 프로를 기본 방식 초당 2.07토큰, 빠른 방식 초당 2.406토큰으로 돌렸다. [1][6]
- 같은 RTX 5090 노트북의 2026년 12월 31일 기준 개발팀 측정에서 딥시크 V4.1 플래시는 기본 방식 공식 FP8 초당 9.871토큰, 2비트 양자화 초당 20.516토큰을 기록했다. [1]
- 통합 메모리 128GiB의 애플 M5 맥스 맥에서 2026년 12월 31일 기준 개발팀이 잰 속도는 딥시크 V4 프로 초당 1.52토큰, 딥시크 V4.1 플래시 공식 FP8 8.92토큰, 2비트 18.31토큰이다. [1]
- ESPA로 딥시크 V4 프로를 돌리려면 빈 디스크 1.7TiB가 필요하며 딥시크 V4.1 플래시는 550GiB에서 1.1TiB가 필요하다. [1]
- ESPA 맥용 2.3.1(빌드 35)은 애플 실리콘과 macOS 26.2 이상이 필요하며 애플 공증을 받지 않아 처음 열 때 macOS가 실행을 막을 수 있다. [1][5]
- 2026년 12월 17일 ESPA 아카이브 논문은 메모리 12GB 휴대전화에서 7,480억 개 모델 구동을 보고했으나, 깃허브 공개 아이폰 코드는 필수 묶음 4개와 만들기 스크립트가 빠져 있어 단독으로 앱을 만들 수 없다. [1][2]

## 연표

- 2026-11-07: DAGroup이 RTX 5090 노트북에서 LUMI 기반 딥시크 V4 프로 생성 속도 측정 기록을 남겼다. [6]
- 2026-12-17: 베이징대학교 DAGroup 연구팀이 ESPA 기술 논문 원고(arXiv:2612.29160)를 아카이브에 제출했다. [2][3]
- 2026-12-25: DAGroup이 깃허브에 ESPA 맥용 2.3.1(빌드 35)을 공개했다. [5]

## 출처

1. GitHub - DAGroup-PKU/ESPA. GitHub. https://github.com/DAGroup-PKU/ESPA (확인일 2026-12-31; tier 3: official site)
2. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. 게시일 2026-12-17. https://arxiv.org/abs/2612.29160 (확인일 2026-12-31; tier 2: academic or news)
3. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. 게시일 2026-12-17. https://arxiv.org/html/2612.29160v1 (확인일 2026-12-31; tier 2: academic or news)
4. ESPA × LUMI - Edge Safe Personal Assistant · Local Ultra-Large Model Inference. DAGroup-PKU. https://dagroup-pku.github.io/ESPAxLUMI.github.io/ (확인일 2026-12-31; tier 3: official site)
5. Release ESPA for Mac 2.3.1 (Build 35) · GitHub and Hugging Face · DAGroup-PKU/ESPA · GitHub. GitHub. 게시일 2026-12-25. https://github.com/DAGroup-PKU/ESPA/releases/tag/macos-2.3.1-35 (확인일 2026-12-31; tier 3: official site)
6. ESPA/docs/performance-5090-laptop-pro-20261107.md at main · DAGroup-PKU/ESPA · GitHub. GitHub. 게시일 2026-11-07. https://github.com/DAGroup-PKU/ESPA/blob/main/docs/performance-5090-laptop-pro-20261107.md (확인일 2026-12-31; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "ESPA (내 컴퓨터에서 돌아가는 AI 비서)." 버전 d606fa94, 2026-12-31. https://mimirwiki.com/ko/wiki/espa-inference
---

Canonical page: [https://mimirwiki.com/ko/wiki/espa-inference](https://mimirwiki.com/ko/wiki/espa-inference)
