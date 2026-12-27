---
title: "FTLC (C/C++ 컴파일러)"
subtitle: "2026년 12월 Rysana, Inc.가 공개한 단일 프로세스 C23·C++23 컴파일러"
canonical_url: https://mimirwiki.com/ko/wiki/ftlc
language: ko
page_class: entity
revision_sha256: 3586598579239455d58e60365a8ad77c1452de166ea90d17430c42262df34b03
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/ko/wiki/ftlc.md
  txt: https://mimirwiki.com/ko/wiki/ftlc.txt
  json: https://mimirwiki.com/ko/wiki/ftlc.json
  jsonld: https://mimirwiki.com/ko/wiki/ftlc.jsonld
translations:
  en: https://mimirwiki.com/wiki/ftlc
  ja: https://mimirwiki.com/ja/wiki/ftlc
  zh: https://mimirwiki.com/zh/wiki/ftlc
  es: https://mimirwiki.com/es/wiki/ftlc
  de: https://mimirwiki.com/de/wiki/ftlc
  fr: https://mimirwiki.com/fr/wiki/ftlc
  pt: https://mimirwiki.com/pt/wiki/ftlc
  ru: https://mimirwiki.com/ru/wiki/ftlc
  it: https://mimirwiki.com/it/wiki/ftlc
  hi: https://mimirwiki.com/hi/wiki/ftlc
  ar: https://mimirwiki.com/ar/wiki/ftlc
---

> Canonical page: [https://mimirwiki.com/ko/wiki/ftlc](https://mimirwiki.com/ko/wiki/ftlc)

# FTLC (C/C++ 컴파일러)

> FTLC(Faster Than Light Compiler)는 Rysana, Inc.가 MIT 라이선스로 공개한 무료 C23·C++23 컴파일러로, 헤더를 한 번만 읽고 별도의 어셈블러와 링커 없이 한 프로세스에서 정적 실행 파일을 만든다. Rysana는 직접 고른 프로젝트에서 빌드가 GCC 16 `-O3`보다 평균(기하평균) 405배 빨랐다고 밝혔고, 컴퓨터과학 교수 다니엘 르미르(Daniel Lemire)가 라이브러리 13개로 따로 잰 결과는 코어 하나에서 41배였으며 만들어진 코드는 평균 8% 느렸다. 2026년 12월 27일 기준 안정 버전은 x86-64 Linux용뿐이고, 미리 빌드한 라이브러리 연결과 AddressSanitizer는 지원하지 않는다.

FTLC(Faster Than Light Compiler)는 Rysana, Inc.가 런타임 예외가 포함된 MIT 라이선스로 공개한 오픈소스 C23·C++23 컴파일러이다. 한 명령의 소스 파일을 함께 컴파일하면서 헤더를 한 번만 읽고, 자체 C·C++ 표준 라이브러리를 포함해 별도의 어셈블러와 링커 없이 한 프로세스에서 정적 실행 파일을 만든다. 첫 공개 버전 0.4.22는 2026년 12월 25일에, 0.4.28은 2026년 12월 27일에 나왔다. 2026년 12월 27일 기준으로 안정 버전은 x86-64 Linux용 하나이고 나머지 4개 플랫폼용은 실험 단계이다.

**다른 이름:** FTLC, Faster Than Light Compiler

## 핵심 정보

- **개발사 법인명:** Rysana, Inc. [10]
- **첫 버전·최신 버전:** 0.4.22 (2026-12-25) / 0.4.28 (2026-12-27) (기준 2026-12-27) [5]
- **라이선스:** MIT + 런타임 예외 (일부 수학 함수 Apache-2.0 WITH LLVM-exception) [10]
- **안정 버전 플랫폼:** x86-64 Linux 하나 (나머지 4종은 실험 단계) (기준 2026-12-27) [4]
- **외부 측정(르미르, 라이브러리 13개):** GCC 16.2 169초 대비 4.1초 (1코어, 41배) [7]

## 기본 정보

- **전체 이름:** Faster Than Light Compiler (FTLC) [1]
- **법인명:** Rysana, Inc. [10]
- **저장소:** github.com/rysana-os/ftlc [2]
- **첫 공개 버전:** 0.4.22 (2026-12-25) [5]
- **최신 버전:** 0.4.28 (2026-12-27) (기준 2026-12-27) [5]
- **지원 언어:** C23 (기본 gnu23), C++23 [3]
- **기본 최적화:** -O3 (x86-64에서는 Haswell 이상) [11]
- **라이선스:** MIT (런타임 예외 포함) [10]
- **안정 버전 플랫폼:** x86-64 Linux (기준 2026-12-27) [4]
- **실험 단계 플랫폼:** arm64 Linux, macOS(Apple silicon), Windows(x64), WebAssembly(WASI) (기준 2026-12-27) [4]

## FTLC 구조, 개발사, 라이선스

FTLC는 Rysana, Inc.가 GitHub 저장소 `rysana-os/ftlc`에 공개한 컴파일러로, 첫 공개 태그 `0.4.22`가 2026년 12월 25일, `0.4.28`이 2026년 12월 27일 게시되었다.[2][5][10] 문서에는 AI 코딩 에이전트용 안내가 따로 있고, 옵션은 GCC와 같은 철자를 쓰며(`CC=ftlc`, `CXX=ftlc`), `--diagnostics-format=json`을 붙이면 오류를 JSON으로 출력한다.[6]

기존 C·C++ 빌드 도구는 번역 단위마다 헤더를 반복해서 읽고 전처리기, 컴파일러, 어셈블러, 링커 단계를 거쳐 중간 파일을 넘긴다.[1] FTLC는 한 명령에 지정된 소스 파일을 모두 함께 컴파일하고 헤더를 한 번만 읽으며, 자체 C·C++ 표준 라이브러리를 담아 Linux에서는 정적 실행 파일로, macOS·Windows에서는 시스템 라이브러리만 링크한 실행 파일로 바로 출력한다.[1][3] 회사 페이지는 "오브젝트 파일 없음(no object files)"이라고 설명하지만, 퀘벡대 다니엘 르미르 교수는 `-c` 옵션을 쓰면 `.o` 파일에 소스가 담기고 기계어 생성은 링크 단계에서 이뤄진다고 확인했다.[1][7] 기본 최적화는 `-O3`이고, x86-64용 프로그램은 `-march`를 따로 정하지 않으면 Haswell(2013) 이상 프로세서에 맞춰 만들어진다.[11]

FTLC의 라이선스는 런타임 예외를 붙인 MIT 라이선스여서, FTLC로 만든 프로그램에는 별도의 고지나 조건이 붙지 않는다.[10] 런타임에 포함된 일부 수학 함수는 LLVM libc와 Arm Optimized Routines 코드를 가져다 쓴 것으로, `Apache-2.0 WITH LLVM-exception`이 적용되어 컴파일한 프로그램에는 그 고지도 넣지 않아도 된다.[10]

## FTLC 빌드·실행 속도 측정 비교

FTLC의 속도 수치는 컴파일한 코드, FTLC 버전, CPU, 비교한 컴파일러에 준 스레드 수에 따라 크게 다르다.[1][7][8] Rysana는 자체 선정 프로젝트의 기하평균과 RocksDB 전체 빌드 수치를 공개했고, 외부에서는 다니엘 르미르와 션 피더슨(Sean Pedersen)이 2026년 12월 26일 각각 버전 `0.4.24`와 `0.4.22`로 시험한 결과를 발표했다.[1][7][8]

| 측정 주체 | FTLC 버전·옵션 | 비교 대상·장비 | 스레드 조건 | 빌드 시간 결과 | 생성 코드 실행 속도 |
| --- | --- | --- | --- | --- | --- |
| Rysana 제품 페이지[1] | 버전 미표기, `-O3` | GCC 16(`-O3`), Clang 23(RocksDB), CPU 미표기 | RocksDB 비교 시 GCC·Clang 1스레드, 전체 수치는 기하평균 | GCC 16 대비 405배(기하평균), RocksDB 1.98초 vs GCC 19분 7초, Clang 15분 57초 | GCC 16 대비 1.21배 빠름, 파일 크기 1.74분의 1(기하평균) |
| 다니엘 르미르[7] | `0.4.24`, `-O3 -march=native` | GCC 16.2(`-O3 -march=native`), Intel Xeon Gold 6548N(Linux) | 1코어(라이브러리 13개 합계), 전체 코어 병행 | 1코어: 4.1초 vs 169초(41배, 개별 15~72배), 전체 코어: 2.4초 vs 75초 | 평균 8% 느림, CRoaring 버그 연산 약 20배 느림 |
| 션 피더슨[8] | `0.4.22`, `-O3 -march=haswell` | GCC 16.2, Clang 23.1, i7-8550U 노트북 컨테이너 | GCC·Clang 1스레드(프로그램 5개) | SQLite 1.0초 vs GCC 68초·Clang 23초, GCC 대비 23~128배·Clang 대비 13~58배 | 대체로 비슷하나 혼재(Lua 문자열 144 ms vs 208 ms, LZ4 412 vs 406 MB/s) |

르미르가 GCC 16.2에서 최적화를 끈(`-O0`) 상태로 같은 라이브러리 13개를 빌드했을 때는 78초가 걸려, 최대 최적화를 켠 FTLC가 여전히 19배 빨랐다.[7] 르미르는 "지금은 FTLC로 컴파일한 소프트웨어를 배포하지 않을 것(I would not ship software compiled with FTLC today)"이라고 결론지으면서도, GCC보다 40배 빨리 빌드하면서 만들어진 코드는 평균 8%만 느린 점은 인상적이라고 평가했다.[7] 뉴스 사이트 MACCUS는 2026년 12월 27일 두 외부 시험 결과를 Rysana의 수치와 비교했다.[9]

## FTLC 플랫폼별 지원 현황

Rysana 제품 페이지 첫 문장은 Linux, macOS, Windows와 x86-64, arm64, WebAssembly를 함께 언급하지만, 저장소의 `docs/targets.md`는 플랫폼별 안정성 등급을 구분해 적는다.[1][4] 각 플랫폼은 별도 컴파일러 바이너리로 배포되며 교차 컴파일용 `-target` 옵션은 없다.[4] 문서에서 '실험 단계(experimental)'는 FTLC 자체 테스트를 통과했으나 실제 사용 사례가 적다는 뜻이다.[4]

| 대상 플랫폼 | 지원 상태 (2026-12-27 기준) | 제공 방식 |
| --- | --- | --- |
| x86-64 Linux | 안정 버전(stable) | 배포 바이너리[4] |
| arm64 Linux | 실험 단계(experimental) | 배포 바이너리[4] |
| macOS (Apple silicon) | 실험 단계(experimental) | 배포 바이너리[4] |
| Windows (x64) | 실험 단계(experimental) | 배포 바이너리[4] |
| WebAssembly (WASI) | 실험 단계(experimental) | `src/`에서 직접 빌드[4] |

## FTLC 미지원 기능, 호환성, 버그

FTLC 문서(`docs/differences.md`)는 GCC·Clang과 일부러 다르게 만든 점을 정리해 두었다.[3] 미리 빌드한 `.o`, `.a`, `.so` 파일을 링크할 수 없어 `-lz`나 `-lssl` 같은 옵션이 오류를 내므로 의존 라이브러리도 소스로 함께 컴파일해야 하며, 공유 라이브러리도 만들 수 없다(`dlopen`은 null 반환).[3][6] OpenMP, `--coverage`, AddressSanitizer(`-fsanitize=undefined` 외 새니타이저 전체)가 빠져 있다.[3] 이 밖에 `std::wregex`(컴파일 오류), `import std;`·`import std.compat;`를 제외한 C++20 모듈, 베셀 함수, `iconv`, POSIX 정규식 문법(실행 시 예외), Linux에서의 DNS 조회(`getaddrinfo`는 숫자 주소·`localhost`·`/etc/hosts`만 처리), Linux·Windows에서의 고정 주소 로드(PIE 미적용) 등의 제한이 있다.[3]

다니엘 르미르가 2026년 12월 26일 발표한 시험에서 수정 없이 빌드된 라이브러리는 `EWAHBoolArray`, `fast_double_parser`, `fastmod`, `streamvbyte`, `xor_singleheader` 5개였고, 나머지는 작은 스크립트를 쓰거나 코드를 몇 줄 고쳐야 했다.[7] 테스트 통과 수는 `fast_float` 19/19, `ada` 386/462, `simdutf` 93/96, `simdjson` 156/180, `CRoaring` 15/27로 보고되었다.[7] 빠진 테스트 대부분은 FTLC가 테스트 프로그램 빌드를 거부해서 생겼다(예: `ada` 테스트 프로그램 2개 미빌드로 76개 누락).[7] `simdjson`에서는 메모리 할당 실패를 모의하는 테스트 1건이 컴파일된 뒤 잘못된 답을 냈고 잘못된 코드 거부를 확인하는 테스트 2건이 실패했으며, `CRoaring` 교집합 크기 벤치마크(`weather_sept_85`)는 128비트 명령어를 인코딩하는 방식의 버그 때문에 33 ms가 걸려 GCC 16.2(1.6 ms)보다 약 20배 느렸다.[7] 르미르가 시험 삼아 이 버그를 고치자 `CRoaring` 전체 속도는 GCC보다 20% 느린 수준에서 4% 빠른 수준으로 바뀌었다.[7]

## 자주 묻는 질문

### FTLC는 왜 빌드 속도가 빠른가?

FTLC는 한 명령에 담긴 모든 소스 파일을 한 프로세스에서 함께 컴파일하며 헤더를 한 번만 읽고, 별도의 어셈블러와 링커 단계를 없앴습니다. 그 덕분에 헤더를 반복 파싱하고 중간 오브젝트 파일을 주고받는 비용을 줄입니다. [1][3]

### FTLC의 '빌드 405배'는 어떤 조건에서 나온 값인가?

Rysana 제품 페이지가 직접 고른 여러 프로젝트를 GCC 16 `-O3`와 비교해 기하평균으로 낸 값이며, CPU와 FTLC 버전은 적혀 있지 않습니다. 같은 페이지의 RocksDB 예시(FTLC 1.98초, GCC 16 19분 7초, Clang 23 15분 57초)는 GCC와 Clang을 스레드 하나로 돌린 결과입니다. 다니엘 르미르가 코어 하나로 라이브러리 13개를 따로 잰 결과는 GCC보다 41배 빨랐습니다. [1][7]

### FTLC를 실제 제품 빌드에 써도 되나?

0.4.24를 시험한 다니엘 르미르는 2026년 12월 26일 "지금은 FTLC로 컴파일한 소프트웨어를 배포하지 않을 것"이라고 적었습니다. FTLC는 그의 테스트 프로그램 일부를 빌드하지 못했고, `simdjson` 테스트 하나는 틀린 답을 냈으며, `CRoaring`의 한 연산은 버그 때문에 약 20배 느렸습니다. 2026년 12월 27일 기준 안정 버전은 x86-64 Linux용뿐이고 AddressSanitizer와 공유 라이브러리는 지원하지 않습니다. [3][4][7]

### FTLC는 어떤 운영체제와 CPU에서 동작하나?

2026년 12월 27일 기준 안정 버전이 있는 환경은 x86-64 Linux입니다. arm64 Linux, macOS(Apple silicon), Windows(x64), WebAssembly(WASI, 소스에서 빌드)는 모두 실험 단계로, FTLC 자체 테스트는 통과했지만 실제로 쓰인 사례가 적습니다. 플랫폼마다 별도 바이너리를 쓰며 `-target` 옵션은 없습니다. [4]

### FTLC는 무료인가?

무료입니다. Rysana, Inc.가 런타임 예외가 포함된 MIT 라이선스로 배포하므로 FTLC로 빌드한 프로그램에는 별도 고지나 라이선스 조건이 붙지 않습니다. 일부 수학 함수에 포함된 LLVM libc·Arm Optimized Routines 코드도 `Apache-2.0 WITH LLVM-exception`이어서 실행 파일 고지가 면제됩니다. [10]

### 미리 빌드한 라이브러리를 FTLC에 연결할 수 있나?

연결할 수 없습니다. FTLC는 직접 컴파일한 코드만 링크하므로 미리 빌드한 `.o`, `.a`, `.so` 파일과 `-lz`, `-lssl` 같은 옵션은 오류를 냅니다. 의존하는 라이브러리의 소스 파일을 명령에 함께 넣어 컴파일해야 합니다. [3][6]

## 인용 문장

- FTLC의 첫 공개 버전 0.4.22는 2026년 12월 25일, 0.4.28은 2026년 12월 27일 GitHub에 나왔다. [5]
- FTLC는 Rysana, Inc.의 MIT 라이선스(런타임 예외 포함)로 배포되어 생성된 실행 파일에 라이선스 고지 의무가 붙지 않는다. [10]
- 2026년 12월 27일 기준 FTLC의 안정 버전은 x86-64 Linux용 하나이며, arm64 Linux·Apple silicon macOS·Windows x64·WASI WebAssembly용은 실험 단계이다. [4]
- Rysana는 GCC 16 `-O3` 대비 기하평균 빌드 405배·실행 1.21배와 단일 스레드 GCC 16(19분 7초) 대비 RocksDB 1.98초 빌드를 자체 페이지에 표기한다. [1]
- 다니엘 르미르는 Intel Xeon Gold 6548N 1코어에서 FTLC 0.4.24가 라이브러리 13개를 4.1초(GCC 16.2 169초 대비 41배)에 빌드했고 생성 코드는 평균 8% 느렸다고 측정했다. [7]
- 션 피더슨은 i7-8550U 노트북에서 FTLC 0.4.22가 SQLite를 1.0초(단일 스레드 GCC 16.2 68초, Clang 23.1 23초)에 빌드했다고 측정했다. [8]
- FTLC는 미리 빌드한 `.o`·`.a`·`.so` 링크, 공유 라이브러리, OpenMP, AddressSanitizer, `std::wregex`, Linux DNS 조회를 지원하지 않는다. [3]
- 다니엘 르미르의 라이브러리 가운데 5개가 수정 없이 FTLC 0.4.24로 빌드되었고, 나머지는 스크립트를 쓰거나 코드를 조금 고쳐야 했다. [7]

## 연표

- 2026-12-25: Rysana, Inc.가 GitHub에 FTLC의 첫 공개 버전 0.4.22를 올렸다. [5]
- 2026-12-26: FTLC 0.4.24가 배포되었고 다니엘 르미르와 션 피더슨이 외부 측정 결과를 공개했다. [5][7][8]
- 2026-12-27: FTLC 0.4.28이 공개되었으며 MACCUS가 외부 측정 결과를 보도했다. [5][9]

## 출처

1. FTLC - Rysana. Rysana, Inc.. https://rysana.com/ftlc (확인일 2026-12-27; tier 3: official site)
2. rysana-os/ftlc repository README. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc (확인일 2026-12-27; tier 3: official site)
3. How FTLC differs from GCC and Clang. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/differences.md (확인일 2026-12-27; tier 3: official site)
4. Targets. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/targets.md (확인일 2026-12-27; tier 3: official site)
5. FTLC releases. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/releases (확인일 2026-12-27; tier 3: official site)
6. FTLC for coding agents. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/agents.md (확인일 2026-12-27; tier 3: official site)
7. A C++ compiler that is 40 times faster than GCC. Daniel Lemire's blog. 게시일 2026-12-26. https://lemire.me/blog/2026/12/26/a-c-compiler-that-is-40-times-faster-than-gcc/ (확인일 2026-12-27; tier 2: academic or news)
8. C++. Sean's Blog. 게시일 2026-12-26. https://seanpedersen.github.io/posts/c-plus-plus/ (확인일 2026-12-27; tier 2: academic or news)
9. FTLC compiles C++ 41 times faster than GCC because AI agents kept waiting. MACCUS. 게시일 2026-12-27. https://maccus.fr/en/ftlc-compiler-ai-agents/ (확인일 2026-12-27; tier 2: academic or news)
10. FTLC LICENSE. Rysana, Inc. (GitHub). https://raw.githubusercontent.com/rysana-os/ftlc/master/LICENSE (확인일 2026-12-27; tier 3: official site)
11. Start here. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/start-here.md (확인일 2026-12-27; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "FTLC (C/C++ 컴파일러)." 버전 35865985, 2026-12-27. https://mimirwiki.com/ko/wiki/ftlc
---

Canonical page: [https://mimirwiki.com/ko/wiki/ftlc](https://mimirwiki.com/ko/wiki/ftlc)
