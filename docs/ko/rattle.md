---
title: "래틀 (Rattle)"
subtitle: "x86-64 리눅스 실행 파일 검증을 목표로 한 앤트로픽의 연구용 프로그래밍 언어"
canonical_url: https://mimirwiki.com/ko/wiki/rattle
language: ko
page_class: entity
revision_sha256: 32c79326e5c876c36b9e46d61114a1152a43715da2b00bd4881752b798f1bcaa
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/rattle.md
  txt: https://mimirwiki.com/ko/wiki/rattle.txt
  json: https://mimirwiki.com/ko/wiki/rattle.json
  jsonld: https://mimirwiki.com/ko/wiki/rattle.jsonld
translations:
  en: https://mimirwiki.com/wiki/rattle
  ja: https://mimirwiki.com/ja/wiki/rattle
  zh: https://mimirwiki.com/zh/wiki/rattle
  es: https://mimirwiki.com/es/wiki/rattle
  de: https://mimirwiki.com/de/wiki/rattle
  fr: https://mimirwiki.com/fr/wiki/rattle
  pt: https://mimirwiki.com/pt/wiki/rattle
  ru: https://mimirwiki.com/ru/wiki/rattle
  it: https://mimirwiki.com/it/wiki/rattle
  hi: https://mimirwiki.com/hi/wiki/rattle
  ar: https://mimirwiki.com/ar/wiki/rattle
---

> Canonical page: [https://mimirwiki.com/ko/wiki/rattle](https://mimirwiki.com/ko/wiki/rattle)

# 래틀 (Rattle)

> 래틀은 2026년 12월 17일 깃허브에 Apache 2.0 라이선스로 공개된 앤트로픽의 연구용 검증 언어·도구 모음이다. 러스트와 유사한 문법에 AnTT 수학 증명과 x86·리눅스 형식 모델을 결합해 중간 표현(MIR)에서 x86-64 리눅스 실행 파일까지의 의미 보존을 검증한다. 다만 원본 코드에서 MIR로 바꾸는 프론트엔드는 신뢰 가정 대상이며 상용 배포용이 아니다.

래틀(Rattle)은 앤트로픽(Anthropic)이 2026년 12월 연구 프리뷰로 공개한 러스트(Rust) 계열의 의존 타입(dependently typed) 시스템 프로그래밍 언어다. 저장소는 래틀 컴파일러와 표준 라이브러리, 증명 보조기(proof assistant) AnTT, 그리고 Lean·AnTT 기반 x86·리눅스 프로세스 형식 모델을 함께 포함한다. 앤트로픽은 래틀이 유지보수되지 않고 외부 기여를 받지 않으며 보안 감사를 거치지 않았다고 명시한다.

**다른 이름:** Rattle, anthropics/rattle, AnTT

## 핵심 정보

- **저장소 공개일:** 2026-12-17 (Apache-2.0) (기준 2026-12-19) [1]
- **공개 상태:** 연구 프리뷰(미유지보수·미감사) [1]
- **지원 대상:** x86-64 리눅스 전용 [2]
- **증명 보조기:** AnTT (데카르트 큐비컬 타입 이론) [3]
- **검증 범위:** MIR → x86-64 실행 파일 (프론트엔드 신뢰) [1]

## 기본 정보

- **개발사:** Anthropic PBC [1]
- **저장소:** github.com/anthropics/rattle [1]
- **깃허브 공개일:** 2026년 12월 17일 [8]
- **라이선스:** Apache License 2.0 [1]
- **상태:** 연구 프리뷰 (유지보수 중단) [1]
- **지원 플랫폼:** x86-64 리눅스 (glibc 미지원) [1]
- **문법 계보:** Rust 유사 문법, Polonius식 빌림 검사기 [1]
- **증명 체계:** AnTT (데카르트 큐비컬 타입 이론) [3]
- **기계 모델:** x86·리눅스 프로세스 모델 (Lean·AnTT) [4]
- **깃허브 지표:** 스타 약 2.01만, 포크 약 1.4천 (2026-12-19 기준) (기준 2026-12-19) [1]
- **보안 감사:** 없음 (운영 환경 사용 금지 경고) [1]

## 래틀 개요와 연구 배경

래틀은 2026년 12월 17일 깃허브 `anthropics/rattle` 저장소에 Apache 2.0 라이선스로 공개된 실험적 시스템 프로그래밍 언어다.[1][8] 앤트로픽은 대형 언어 모델(LLM)이 대부분의 코드를 작성하는 환경에서 소프트웨어의 정확성과 보안을 담보하려면 형식 검증(formal verification)이 핵심이라고 보고 래틀을 설계했다고 밝혔다.[1]

앞서 2026년 10월 22일 앤트로픽 프론티어 레드팀과 Theorem은 Claude로 100개 이상의 오픈소스 라이브러리에서 RISC-V 어셈블리 수준의 보안 속성을 증명하고 숨은 버그를 찾아낸 연구를 발표했다.[6] 래틀 저장소는 그보다 범위를 넓혀 언어·증명 보조기·하드웨어 모델을 묶은 연구용 도구 모음이지만, 유지보수나 외부 기여 수용 없이 보안 미감사 상태로 공개됐다.[1] 저장소에는 AI 코딩 모델이 활용할 수 있는 에이전트 스킬(Agent Skills) 파일 2개도 포함돼 있다.[1]

## 래틀 구성 요소: 컴파일러, AnTT, x86 모델

`anthropics/rattle` 저장소는 크게 세 개의 핵심 디렉터리로 나뉜다.[1]

| 폴더 | 역할 | 주요 특징 |
| --- | --- | --- |
| `rattle/` | 언어·컴파일러·표준 라이브러리·예제 | Rust 유사 문법, `requires`/`ensures` 계약, 자체 호스팅 O3 백엔드 [1][2] |
| `antt/` | 증명 보조기(AnTT) | 예측적 데카르트 큐비컬 타입 이론, 병렬·캐시 타입 검사, Rust 라이브러리 [3] |
| `x86-model/` | 프로세서·리눅스 프로세스 모델 | Lean·AnTT로 구현한 x86 및 리눅스 실행 의미론 [4] |

래틀 함수는 AnTT로 작성한 사전 조건(`requires`)과 사후 조건(`ensures`) 계약을 달 수 있다.[1] 예를 들어 `Vec::at` 접근자는 호출자가 인덱스가 범위 안임을 컴파일 시점에 증명하므로 실행 중 경계 검사를 생략한다.[1] `unsafe` 블록도 일반 코드와 함께 검증 대상에 포함된다.[2] 자체 호스팅(self-hosting) 빌드는 Cargo로 Rust 기반 AnTT를 빌드한 뒤, AnTT가 내부의 소형 기준 컴파일러를 실행해 실제 컴파일러를 만들고, 최종적으로 바이트 단위로 일치하는 O3 빌드 두 개를 얻는 방식으로 부트스트래핑한다.[2] 앤트로픽은 Rust 대비 10배 빠른 디버그 빌드와 100ms 미만의 증분 재빌드를 설계 목표로 제시했다.[1][8]

## 래틀 주요 시연 사례

저장소 README는 세 구성 요소에 걸친 시연 예제를 제시한다.[1]

- **검증된 `zlib`:** 500줄 분량의 단일 명세를 만족하는 구현체 3종(인라인 AVX-512 어셈블리 포함)을 제공한다.[1] 예비 벤치마크에서 비검증 `libdeflate`보다 파일 전체 압축 해제가 약 1.5배 빨랐다고 보고됐으며, 토큰포스트(TokenPost)는 이것이 단일 AMD 칩에 맞춘 초기 자체 시험 결과임을 짚었다.[1][7]
- **검증된 수식 컴파일러와 레이 트레이서:** 인터프리터를 명세로 삼아 x86 실행 파일까지 검증한 소형 수식 컴파일러와, 실수 물리 방정식에서 부동소수점·SIMD·스레드까지 검증한 레이 트레이서(ray tracer)가 포함된다.[1]
- **AnTT 대규모 증명:** Lean의 Mathlib 정리 23만 건 이상을 변환해 검사했으며, 일반화 리만 가설(Generalized Riemann Hypothesis)의 Lean 증명을 1.4GB AnTT 증명 항으로 변환해 검사했다(아직 동료 심사 전이라고 명시).[1]
- **실행 가능한 x86 모델:** Lean 구현체(`x86-run`)는 가상 4코어 리눅스를 리셋부터 셸까지 부팅하며 GCC, Python, JIT 포함 Java, nginx, Doom을 실행한다.[1][4]

## 래틀 검증 경계, 위협 모델, 미확인 사항

래틀은 컴파일러의 중간 표현인 MIR에 형식 의미론을 정의하고, 검증된 백엔드가 MIR에서 x86-64 리눅스 실행 파일로 내리는 단계의 의미 보존을 증명한다.[1][2] 그러나 표면 언어의 공식 의미론이 아직 정의되지 않아, 원본 래틀 소스를 MIR로 바꾸는 프론트엔드는 **검증이 아니라 신뢰 가정 대상**이다.[1][5] 토큰포스트가 지적했듯 첫 단계에서 오번역이 일어나면 증명이 의도한 프로그램이 아닌 다른 프로그램에 적용될 수 있다.[7]

위협 모델 문서는 추가 신뢰 기반과 알려진 결함도 공개한다. AnTT의 고속 커널과 정교화기(elaborator)는 사람이 줄 단위로 검토하지 않았으며, 부트스트래핑은 미검증 Rust 구현체와 정적 링크된 AnTT·musl에 의존한다(단 백엔드 증명은 AnTT 단독으로 재검사).[1][2][5] x86·리눅스 모델 역시 실제 CPU·커널과 일치함을 수학적으로 증명한 것이 아니라 시험으로 대조한 상태다.[1][5] 디버거 미연결, 악의적 빌드 파일·공유 캐시 배제, `/proc` 자기 메모리 수정 금지를 전제하며, 스택·힙 고갈 중단, 타이밍 부채널, 증명 없이 빌드한 실행 파일에는 보증을 제공하지 않는다.[1][5] 2026년 12월 19일 기준 소스부터 실행 파일까지의 완전 검증, 독립 보안 감사, 타 OS·아키텍처 지원, 상용화 일정은 모두 미확인이다.[1][2][5]

## 자주 묻는 질문

### 래틀은 어떤 프로젝트입니까?

래틀은 앤트로픽이 2026년 12월 연구 프리뷰로 공개한 러스트 계열 의존 타입 시스템 프로그래밍 언어입니다. AnTT 수학 증명과 x86·리눅스 형식 모델을 결합해 실행 파일 검증을 연구합니다. [1][3][4]

### 원본 소스 코드부터 실행 파일까지 전부 검증됩니까?

아니요. 검증된 백엔드가 중간 표현(MIR)에서 x86-64 리눅스 실행 파일로 변환하는 단계만 의미 보존을 증명하며, 원본 소스에서 MIR로 바꾸는 프론트엔드 단계는 신뢰 가정 대상으로 남아 있습니다. [1][5][7]

### 지금 운영 환경(프로덕션)에 써도 됩니까?

아니요. 앤트로픽은 래틀과 AnTT 모두 알려진 허점이 있는 미유지보수 연구 프리뷰이며 보안 감사를 받지 않았으므로 운영 환경이나 비신뢰 코드 검증에 사용하지 말라고 경고합니다. [1][5]

### 저장소 안의 AnTT는 무엇입니까?

AnTT는 Cubical Agda와 cooltt의 영향을 받은 예측적 데카르트 큐비컬 타입 이론 기반 증명 보조기입니다. 래틀의 계약과 증명을 검사하며, 저장소 내에서 변환된 Lean Mathlib 정리 23만 건 이상을 검사하는 데도 사용됐습니다. [1][3]

## 인용 문장

- 앤트로픽은 2026년 12월 17일 깃허브에 Apache 2.0 라이선스로 anthropics/rattle 저장소를 공개했다. [1][8]
- 저장소는 rattle 컴파일러·표준 라이브러리, AnTT 증명 보조기, x86·리눅스 모델(x86-model)의 세 축으로 구성된다. [1]
- 검증 범위는 중간 표현(MIR)에서 x86-64 리눅스 실행 파일로 내리는 단계이며, 원본 소스→MIR 프론트엔드는 신뢰 대상이다. [1][2][7]
- 앤트로픽은 래틀을 알려진 허점이 있는 미유지보수·미감사 연구 프리뷰로 규정하고 운영 환경 사용을 금지 경고한다. [1][5]
- 시연 예제로 예비 시험에서 libdeflate 대비 약 1.5배 빠른 검증 zlib와 AnTT로 검사한 Mathlib 정리 23만 건 이상이 포함됐다. [1][7]
- 래틀은 현재 glibc 없는 x86-64 리눅스만 지원한다. [1][2]

## 연표

- 2026-10-22: 앤트로픽 프론티어 레드팀이 Claude로 100개 이상 오픈소스 라이브러리의 RISC-V 어셈블리 형식 검증을 수행한 연구를 공개했다. [6]
- 2026-12-17: 앤트로픽이 깃허브에 Apache 2.0 라이선스로 anthropics/rattle 연구 프리뷰 저장소를 공개했다. [1][8]

## 출처

1. GitHub - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle (확인일 2026-12-19; tier 3: official site)
2. rattle/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/README.md (확인일 2026-12-19; tier 3: official site)
3. antt/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/antt/README.md (확인일 2026-12-19; tier 3: official site)
4. x86-model/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/x86-model/README.md (확인일 2026-12-19; tier 3: official site)
5. rattle/docs/THREAT_MODEL.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md (확인일 2026-12-19; tier 3: official site)
6. LLMs are making formal software verification feasible at a much larger scale. Anthropic. 게시일 2026-10-22. https://www.anthropic.com/research/formal-verification (확인일 2026-12-19; tier 3: official site)
7. Anthropic’s Rattle Preview Verifies Only the Second Compilation Step. TokenPost. 게시일 2026-12-19. https://www.tokenpost.com/news/technology/78715 (확인일 2026-12-19; tier 2: academic or news)
8. Anthropic's Rattle: A Language for Proven AI Code. CellCog. 게시일 2026-12-18. https://cellcog.ai/blog/anthropic-rattle-language/ (확인일 2026-12-19; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "래틀 (Rattle)." 버전 32c79326, 2026-12-19. https://mimirwiki.com/ko/wiki/rattle
---

Canonical page: [https://mimirwiki.com/ko/wiki/rattle](https://mimirwiki.com/ko/wiki/rattle)
