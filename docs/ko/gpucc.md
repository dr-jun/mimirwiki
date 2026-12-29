---
title: "gpucc"
subtitle: "엔비디아 GPU에서 돌아가는 실험용 C 컴파일러"
canonical_url: https://mimirwiki.com/ko/wiki/gpucc
language: ko
page_class: entity
revision_sha256: f0ef479bba3a04f5969a5269f78a2ed2e89fdf739871ace63e50c16a487616a9
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/gpucc.md
  txt: https://mimirwiki.com/ko/wiki/gpucc.txt
  json: https://mimirwiki.com/ko/wiki/gpucc.json
  jsonld: https://mimirwiki.com/ko/wiki/gpucc.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpucc
  ja: https://mimirwiki.com/ja/wiki/gpucc
  zh: https://mimirwiki.com/zh/wiki/gpucc
  es: https://mimirwiki.com/es/wiki/gpucc
  de: https://mimirwiki.com/de/wiki/gpucc
  fr: https://mimirwiki.com/fr/wiki/gpucc
  pt: https://mimirwiki.com/pt/wiki/gpucc
  ru: https://mimirwiki.com/ru/wiki/gpucc
  it: https://mimirwiki.com/it/wiki/gpucc
  hi: https://mimirwiki.com/hi/wiki/gpucc
  ar: https://mimirwiki.com/ar/wiki/gpucc
---

> Canonical page: [https://mimirwiki.com/ko/wiki/gpucc](https://mimirwiki.com/ko/wiki/gpucc)

# gpucc

> gpucc는 엔비디아 GPU에서 돌아가는 실험용 C 컴파일러로, 개발자 시험에서 146만 줄의 리눅스 6.12.6 커널을 미리 켜 둔 RTX 3090에서 0.57초(처음 실행 1.10초)에 컴파일했다. 같은 코드를 gcc -O2로 컴파일하는 데는 27.60초 걸렸다. gpucc는 최적화를 거의 하지 않아(-O0~-O1 수준) 만들어진 프로그램이 계산이 많은 반복문에서 gcc -O2보다 2~7배 느리다. 개발자는 실제 제품 개발에 쓰지 말라고 적었다.

gpucc는 C 소스 코드를 실행 파일로 바꾸는 일(컴파일)을 엔비디아 그래픽 처리 장치(GPU)에서 하는 오픈소스 컴파일러다. GitHub 사용자 kklemon이 2026년 12월 25일 공개했고 MIT 라이선스를 쓴다.

**다른 이름:** gpucc compiler, kklemon/gpucc

## 핵심 정보

- **개발자·공개일:** GitHub 사용자 kklemon (2026-12-25 공개, MIT 라이선스) (기준 2026-12-27) [3]
- **리눅스 6.12.6 컴파일:** 미리 켜 둔 상태 567ms / 처음 실행 1.10초 (RTX 3090) [2]
- **비교 기준 (gcc):** 27.60초 (EPYC 7H12 가상 CPU 31개, gcc 13.3.0 -O2 -j32) [2]
- **결과 프로그램 속도:** 계산이 많은 반복문에서 gcc -O2보다 2~7배 느림 [1]
- **필요 환경:** 리눅스(x86_64), 엔비디아 GPU, CUDA Toolkit(nvcc), cc/gcc [1]
- **성숙도:** 초기 실험용. 개발자가 실제 제품에 쓰지 말라고 적음 [1]

## 기본 정보

- **프로젝트명:** gpucc (kklemon/gpucc) [1]
- **성격:** 실험용 GPU 기반 C 컴파일러 [1]
- **공개일:** 2026-12-25 (마지막 변경 2026-12-27) [3]
- **라이선스:** MIT 라이선스 [3]
- **구현 방식:** CUDA (x86-64 ELF64 목적 파일 생성) [1]
- **운영체제:** 리눅스 (x86_64) [1]
- **필수 하드웨어:** 엔비디아 GPU 및 CUDA Toolkit (nvcc) [1]
- **리눅스 6.12.6 다중 프로세서:** 567ms(미리 켬) / 1.10초(처음 실행), 개발자 시험 [2]
- **실무 사용:** 개발자가 쓰지 말라고 적음 (초기 실험용) [1]

## gpucc란 무엇인가

컴파일러는 사람이 쓴 소스 코드를 컴퓨터가 실행하는 기계어로 바꾸는 프로그램이다. gpucc는 CUDA로 작성돼 컴파일 과정 대부분을 엔비디아 GPU에서 처리하는 오픈소스 C 컴파일러다.[1][4]

GitHub 사용자 kklemon이 2026년 12월 25일 MIT 라이선스로 공개했고 마지막 변경은 12월 27일이다.[1][3][5] 개발자가 공개한 시험에서 zlib, Lua, zstd, mbedTLS, SQLite는 gcc -O2와 출력이 같았다.[1][2] 리눅스 6.12.6 커널은 가상 컴퓨터(QEMU)에서 켜졌다.[1][2]

구글이 2016년에 발표한 GPUCC와는 다른 프로젝트다. 구글의 GPUCC는 GPU에서 돌아가는 프로그램을 만드는 오픈소스 컴파일러다.[7]

## 개발자가 공개한 컴파일 시간

아래 수치는 RTX 3090 한 장과 AMD EPYC 7H12의 가상 CPU 31개(gcc 13.3.0 -j32)를 비교한 개발자 시험 결과다.[1][2][4]

| 코드 | 줄 수 | gpucc 처음 실행 | gpucc 미리 켜 둔 상태 | gcc |
| --- | --- | --- | --- | --- |
| SQLite 3.47 | 29만 4천 | 212ms | 62.8ms | 3,839ms (-O0) |
| FFmpeg 7.1 (순수 C) | 90만 5천 | 426ms | 215ms | 7.49초 (-O0) |
| 리눅스 6.12.6 (프로세서 1개용) | 61만 4천 | 544ms | 246ms | 11.55초 (-O2) |
| 리눅스 6.12.6 (프로세서 여러 개용) | 146만 | 1.10초 | 567ms | 27.60초 (-O2) |

리눅스 6.12.6은 gcc -O0으로 컴파일되지 않아 gcc -O2와 비교한 값이다.[2] 두 컴파일러의 최적화 수준이 다르므로 속도 배수를 그대로 비교할 수 없다.[2]

## 만들어진 프로그램의 실행 속도

gpucc는 최적화를 거의 하지 않는 단계(-O0, -O1 수준)라서 만들어진 프로그램이 gcc -O2보다 느리다.[1][2] 개발자 시험에서 계산이 많은 반복문은 gcc -O2보다 2~7배 느렸다.[1]

| 작업 | gpucc | gcc -O0 | gcc -O2 |
| --- | --- | --- | --- |
| zlib 4MB 압축 | 0.093초 | 0.112초 | 0.036초 |
| Lua 5.4 fib(32) | 0.908초 | 0.497초 | 0.198초 |
| zstd 4MB 압축 | 0.059초 | 0.033초 | 0.019초 |
| mbedTLS 16MB SHA-256 | 0.674초 | 0.176초 | 0.093초 |
| SQLite SQL 1만 행 | 0.095초 | 0.061초 | 0.038초 |

개발자 시험에서 위 다섯 작업의 출력은 모두 gcc -O2로 만든 프로그램과 같았다.[2]

## 필요한 환경과 현재 한계

실행에는 리눅스(x86_64), 엔비디아 GPU, CUDA Toolkit(nvcc), 최종 링크에 쓸 cc나 gcc가 필요하다.[1] 개발자는 초기 실험용 개념 증명이라며 실제 제품을 만드는 데 쓰지 말라고 적었다.[1]

- **언어 지원**: C99와 GNU C 문법을 모두 지원하지 않는다.[1]
- **오류 안내**: 문법 오류를 자세히 알려 주지 않는다.[1]
- **인라인 어셈블리**: 복잡한 인라인 어셈블리를 쓰는 커널 함수 약 8%는 CPU가 처리한다.[1]
- **미구현 기능**: 디버그 정보(-g)와 GPU 내부 링크는 앞으로 할 일로 남아 있다.[1]

## GPU에서 컴파일이 돌아가는 방식

먼저 CPU가 중복을 뺀 소스 파일을 GPU 메모리에 한 번 복사한다.[1][6] 이어 GPU가 전처리, 낱말 나누기, 괄호 짝 찾기, 문법 분석, x86-64 기계어 만들기를 나눠서 처리한다.[1][6]

자주 쓰는 헤더 파일은 GPU 메모리에서 한 번만 처리해 여러 파일에 나눠 쓴다.[1] 마지막으로 GPU가 만든 결과 파일(.o)을 CPU가 디스크에 쓰고 cc나 gcc로 묶는다.[1] gpucc를 미리 켜 두는 데몬 모드를 쓰면 CUDA를 시작하는 데 걸리는 약 150ms를 줄인다.[1]

## 자주 묻는 질문

### gpucc는 무엇인가요?

엔비디아 GPU에서 CUDA로 C 소스 코드를 실행 파일용 기계어로 바꾸는 실험용 오픈소스 C 컴파일러입니다. GitHub 사용자 kklemon이 2026년 12월 25일 MIT 라이선스로 공개했습니다. [1][3]

### gpucc는 리눅스 커널을 얼마나 빨리 컴파일하나요?

개발자 RTX 3090 시험에서 146만 줄 리눅스 6.12.6 다중 프로세서 커널을 미리 켜 둔 상태 567ms(0.57초)에 컴파일했습니다. 처음 실행은 1.10초, 가상 CPU 31개 gcc -O2는 27.60초였지만 최적화 수준이 다릅니다. [2][4]

### gpucc로 만든 프로그램은 GCC로 만든 것만큼 빠른가요?

빠르지 않습니다. gpucc는 최적화를 거의 하지 않는 단계여서 계산이 많은 반복문에서 gcc -O2보다 2~7배 느립니다. mbedTLS 16MB SHA-256 시험에서도 gpucc는 0.674초, gcc -O2는 0.093초가 걸렸습니다. [1][2]

### gpucc를 쓰려면 어떤 하드웨어와 환경이 필요한가요?

리눅스(x86_64) 환경, 엔비디아 GPU, CUDA Toolkit(nvcc), 그리고 최종 링크를 위한 cc나 gcc가 필요합니다. [1]

### gpucc를 실제 제품 개발에 써도 되나요?

개발자는 실제 제품 빌드에 쓰지 말라고 적었습니다. gpucc는 초기 단계의 개념 증명이고, C99와 GNU C 지원과 오류 안내가 아직 부족합니다. [1]

### gpucc는 2016년 구글의 GPUCC와 같은 프로젝트인가요?

다른 프로젝트입니다. kklemon의 gpucc는 엔비디아 GPU에서 돌아가며 x86-64 CPU용 C 프로그램을 만듭니다. 구글이 2016년에 발표한 GPUCC는 GPU에서 돌아가는 CUDA 프로그램을 만드는 컴파일러입니다. [1][7]

## 인용 문장

- GitHub 사용자 kklemon이 2026년 12월 25일 MIT 라이선스로 공개한 gpucc는 엔비디아 GPU에서 동작하는 실험용 CUDA 기반 C 컴파일러다. [1][3]
- 개발자 시험에서 gpucc는 RTX 3090으로 146만 줄의 리눅스 6.12.6 다중 프로세서 커널을 미리 켜 둔 상태 567ms, 처음 실행 1.10초에 컴파일했고 gcc 13.3.0 -O2 -j32는 27.60초 걸렸다. [2][4]
- 리눅스 6.12.6은 gcc -O0으로 컴파일되지 않아 커널 비교는 최적화 수준이 다른 gcc -O2와 대조한 값이다. [2]
- gpucc로 컴파일한 프로그램은 계산이 많은 반복문에서 gcc -O2보다 2~7배 느리며, mbedTLS 16MB SHA-256에서 0.674초 대 0.093초를 기록했다. [1][2]
- 개발자 검증에서 zlib, Lua 5.4, zstd, mbedTLS, SQLite는 gcc -O2와 출력이 같았고 리눅스 6.12.6 커널은 QEMU에서 부팅됐다. [1][2]
- gpucc 실행에는 리눅스(x86_64), 엔비디아 GPU, CUDA Toolkit(nvcc), 링크용 cc·gcc가 필요하며 복잡한 인라인 어셈블리 함수 약 8%는 CPU가 처리한다. [1]
- 개발자는 실제 제품 빌드에 gpucc를 쓰지 말라고 적었다. 이 프로젝트는 GPU용 프로그램을 만드는 구글의 2016년 GPUCC와 다르다. [1][7]

## 연표

- 2026-12-25: GitHub 사용자 kklemon이 MIT 라이선스로 gpucc 저장소를 공개했다. [3]
- 2026-12-27: kklemon/gpucc 저장소에 벤치마크와 문서 최신 커밋이 반영됐다. [1][3]
- 2026-12-29: 중국 IT 매체 MyDrivers가 RTX 3090에서 리눅스 6.12.6 커널을 0.57초에 컴파일한 시험을 보도했다. [4]

## 출처

1. GitHub - kklemon/gpucc. GitHub (kklemon). 게시일 2026-12-27. https://github.com/kklemon/gpucc (확인일 2026-12-29; tier 3: official site)
2. gpucc benchmarks. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/benchmarks.md (확인일 2026-12-29; tier 3: official site)
3. GitHub API: kklemon/gpucc. GitHub API. https://api.github.com/repos/kklemon/gpucc (확인일 2026-12-29; tier 3: official site)
4. 显卡抢了CPU的活！RTX 3090又被玩出新花样：146万行代码0.5秒编译完. MyDrivers (快科技). 게시일 2026-12-29. https://news.mydrivers.com/1/1176/1176712.htm (확인일 2026-12-29; tier 2: academic or news)
5. gpucc/LICENSE (MIT License). GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/LICENSE (확인일 2026-12-29; tier 3: official site)
6. gpucc architecture documentation. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/architecture.md (확인일 2026-12-29; tier 3: official site)
7. GPUCC - An Open-Source GPGPU Compiler. Google Research. 게시일 2016. https://research.google/pubs/gpucc-an-open-source-gpgpu-compiler/ (확인일 2026-12-29; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "gpucc." 버전 f0ef479b, 2026-12-29. https://mimirwiki.com/ko/wiki/gpucc
---

Canonical page: [https://mimirwiki.com/ko/wiki/gpucc](https://mimirwiki.com/ko/wiki/gpucc)
