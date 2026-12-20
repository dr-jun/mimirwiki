---
title: "Rattle"
subtitle: "x86-64 Linux 대상 형식 검증 바이너리를 위한 Anthropic 연구 미리보기 프로그래밍 언어"
canonical_url: https://mimirwiki.com/ru/wiki/rattle
language: ru
page_class: entity
revision_sha256: 70420a466630bad87cd8cc8b23a8fbe8af02151b4d2844ad266a57e0450d133f
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/rattle.md
  txt: https://mimirwiki.com/ru/wiki/rattle.txt
  json: https://mimirwiki.com/ru/wiki/rattle.json
  jsonld: https://mimirwiki.com/ru/wiki/rattle.jsonld
translations:
  en: https://mimirwiki.com/wiki/rattle
  ko: https://mimirwiki.com/ko/wiki/rattle
  ja: https://mimirwiki.com/ja/wiki/rattle
  zh: https://mimirwiki.com/zh/wiki/rattle
  es: https://mimirwiki.com/es/wiki/rattle
  de: https://mimirwiki.com/de/wiki/rattle
  fr: https://mimirwiki.com/fr/wiki/rattle
  pt: https://mimirwiki.com/pt/wiki/rattle
  it: https://mimirwiki.com/it/wiki/rattle
  hi: https://mimirwiki.com/hi/wiki/rattle
  ar: https://mimirwiki.com/ar/wiki/rattle
---

> Canonical page: [https://mimirwiki.com/ru/wiki/rattle](https://mimirwiki.com/ru/wiki/rattle)

# Rattle

> Rattle은 2026년 12월 17일 GitHub에 공개된 Anthropic의 Apache 2.0 연구 미리보기 언어 및 검증 도구 체인으로, Rust 유사 문법과 AnTT 수학적 증명, 형식적 x86/Linux 모델을 결합한다. 검증된 백엔드는 중간 표현(MIR)에서 x86-64 Linux 바이너리까지의 보존성을 증명하지만, 소스에서 MIR로 가는 프론트엔드는 여전히 신뢰 대상이며, 이 프로젝트는 프로덕션용으로 감사되지 않았다.

Rattle은 Anthropic이 2026년 12월 연구 미리보기로 공개한 오픈소스 Rust 유사 의존 타입(dependently typed) 언어로, x86-64 Linux 바이너리를 검증하기 위한 것이다. Rattle 컴파일러, AnTT 증명 보조기, 그리고 형식적 x86 및 Linux 프로세스 모델을 함께 제공한다. Anthropic은 Rattle이 더 이상 유지보수되지 않으며 보안 감사를 거치지 않았다고 경고한다.

**Также известно как:** anthropics/rattle, AnTT

## Ключевые факты

- **저장소 공개:** 2026-12-17 (Apache-2.0) (на 2026-12-19) [1]
- **출시 상태:** 연구 미리보기, 유지보수 중단, 보안 감사 미실시 [1]
- **지원 대상:** x86-64 Linux 전용 [2]
- **증명 보조기:** AnTT (Cartesian 큐비컬 타입 이론) [3]
- **검증 경계:** MIR에서 x86-64 바이너리까지 (프론트엔드는 신뢰) [1]

## Основные сведения

- **개발사:** Anthropic PBC [1]
- **저장소:** github.com/anthropics/rattle [1]
- **GitHub 공개일:** 2026년 12월 17일 [8]
- **라이선스:** Apache License 2.0 [1]
- **상태:** 연구 미리보기 (유지보수 안 됨) [1]
- **대상 플랫폼:** x86-64 Linux (glibc 없음) [1]
- **문법 계보:** Rust 유사, Polonius 방식 빌림 검사기 [1]
- **증명 체계:** AnTT (Cartesian 큐비컬 타입 이론) [3]
- **기계 모델:** x86 및 Linux 프로세스 (Lean 및 AnTT) [4]
- **GitHub 스타:** 약 2.01만 스타, 약 1.4천 포크 (2026-12-19 기준) (на 2026-12-19) [1]
- **보안 감사:** 없음 (프로덕션 사용 불가) [1]

## Rattle 개요 및 연구 배경

Rattle은 2026년 12월 17일 `anthropics/rattle` GitHub 저장소를 통해 Apache License 2.0으로 공개된 실험적 시스템 프로그래밍 언어이다.[1][8] Anthropic은 대규모 언어 모델이 대부분의 코드를 작성하게 되면서 형식 검증이 소프트웨어의 정확성과 보안에서 핵심이 되었고, 더 똑똑한 모델이 점점 복잡해지는 프로그램에 대한 증명을 기계적으로 수행할 수 있게 되었기 때문에 Rattle을 만들었다고 밝혔다.[1]

두 달 전인 2026년 10월 22일, Anthropic의 Frontier Red Team과 Theorem은 Claude가 100개가 넘는 오픈소스 라이브러리에 대해 어셈블리 수준의 RISC-V 보안 증명을 생성하여 이전에 발견되지 않았던 버그를 찾아냈다는 연구를 발표했다.[6] 이 앞선 RISC-V 라이브러리 연구와 달리, Rattle은 유지보수되지 않고, 기여를 받지 않으며, 보안 감사를 거치지 않았다고 명시된 완전한 연구용 도구 체인을 제공한다.[1] 이 저장소에는 Agent Skills 형식의 AI 에이전트 스킬 파일 두 개도 포함되어 있다.[1]

## Rattle 아키텍처: 컴파일러, AnTT, x86 모델

`anthropics/rattle` 저장소는 프로젝트를 세 개의 주요 구성 요소로 나눈다.[1]

| 폴더 | 역할 | 주요 내용 |
| --- | --- | --- |
| `rattle/` | 언어, 컴파일러, 표준 라이브러리, 예제 | Rust 유사 문법, `requires`/`ensures` 계약, 자체 호스팅 O3 백엔드 [1][2] |
| `antt/` | 증명 보조기 (AnTT) | 예측적(predicative) Cartesian 큐비컬 타입 이론, 병렬 캐시 검사, Rust 라이브러리 [3] |
| `x86-model/` | 프로세서 및 Linux 프로세스 모델 | Lean과 AnTT로 작성된 x86 및 Linux 프로세스의 操作的 의미론 [4] |

Rattle 함수는 AnTT로 작성된 `requires` 및 `ensures` 절을 사용해 사전 조건과 사후 조건을 명시한다.[1] 예를 들어 `Vec::at` 접근자는 호출자가 인덱스가 범위 안에 있음을 컴파일 시점에 증명해야 하므로 실행 시 경계 검사를 생략한다.[1] `unsafe` 블록도 안전한 코드와 함께 검증된다.[2] 자체 호스팅 Rattle 컴파일러를 소스에서 빌드하려면, Cargo가 AnTT(Rust로 작성됨)를 빌드하고, AnTT가 AnTT로 작성된 더 작은 참조 Rattle 컴파일러를 실행하며, 컴파일러가 자기 자신을 다시 빌드하고, 바이트 단위로 일치해야 하는 두 개의 O3 빌드로 마무리된다.[2] Anthropic은 디버그 빌드가 Rust보다 10배 빠르고 증분 재빌드가 100ms 미만인 것을 설계 목표로 제시한다.[1][8]

## Rattle 시연 및 저장소 산출물

저장소 README는 세 구성 요소 전반에 걸친 시연을 강조한다.[1]

- **검증된 `zlib`:** 손으로 작성한 인라인 AVX-512 어셈블리를 포함하여 500줄짜리 같은 명세를 만족하는 세 가지 구현이 있다.[1] Anthropic은 예비 벤치마크에서 전체 파일 압축 해제가 `libdeflate`보다 약 1.5배 빠르다고 보고했으며, TokenPost는 이것이 단일 AMD 칩에 맞춰 조정된 초기 자체 테스트에서 나온 결과라고 언급했다.[1][7]
- **검증된 식 컴파일러 및 광선 추적기:** 인터프리터에 대해 처음부터 끝까지 증명된 소규모 식 언어 컴파일러와, 실수 물리학부터 부동소수점 SIMD 및 스레드까지 검증된 광선 추적기를 포함한다.[1]
- **AnTT 규모 증명:** Anthropic은 Lean의 Mathlib에서 23만 개가 넘는 정리를 변환하여 검사했다고 보고했으며, 아직 동료 심사를 받지 않았음을 명시적으로 밝히면서 일반화 리만 가설(Generalized Riemann Hypothesis)에 대한 Lean 증명을 1.4GB 규모의 AnTT 번역본으로 옮긴 결과도 함께 제시했다.[1]
- **실행 가능한 x86 프로세서 모델:** Lean(`x86-run`)으로 구현된 형식 모델은 리셋 상태에서 네 개의 가상 프로세서에 걸쳐 Linux를 부팅해 셸까지 올리며, GCC, Python, JIT가 포함된 Java, nginx, Doom 등 사용자 공간 소프트웨어를 실행한다.[1][4]

## Rattle 검증 경계, 위협 모델, 미확인 항목

Rattle은 중간 수준 중간 표현(MIR)에서 형식 의미론을 정의하며, 검증된 백엔드는 MIR을 x86-64 Linux 실행 파일로 낮추는 과정이 프로그램 의미를 보존함을 증명한다.[1][2] 그러나 표면 언어는 아직 형식 의미론이 없으므로, Rattle 소스에서 MIR로 가는 프론트엔드 컴파일은 **검증된 것이 아니라 신뢰 대상**이다.[1][5] TokenPost가 강조했듯이, 이 첫 번째 컴파일 단계의 버그는 증명이 개발자가 의도한 것과 다른 프로그램에 적용되게 만들 수 있다.[7]

위협 모델은 추가적인 신뢰 구성 요소와 알려진 한계를 나열한다. AnTT의 빠른 커널과 엘라보레이터는 사람이 한 줄씩 읽어 검토하지 않았고, 부트스트래핑은 검증되지 않은 AnTT의 Rust 빌드를 신뢰하며, AnTT와 musl을 `rattle` 실행 파일에 정적 링크한다(다만 백엔드 증명은 AnTT만으로 다시 검사된다). 또한 x86 및 Linux 모델은 하드웨어를 대상으로 테스트되었을 뿐, 실제 프로세서나 커널과 동등함이 증명된 것은 아니다.[1][2][5] Rattle은 디버거가 없고, 악의적인 빌드 파일이나 공유 캐시가 없으며, `/proc` 자기 메모리 수정이 없다고 가정하고, 스택 또는 힙 중단, 타이밍 사이드 채널, 증명 없이 실행된 빌드에 대해서는 어떠한 보장도 하지 않는다.[1][5] 표면 소스 코드에서 기계어 바이트까지의 종단 간 검증, 독립적인 보안 감사, Linux가 아니거나 x86-64가 아닌 대상, 그리고 어떠한 프로덕션 로드맵도 2026년 12월 19일 현재 확인되지 않았다.[1][2][5]

## Частые вопросы

### Rattle이란 무엇인가요?

Rattle은 2026년 12월 Anthropic이 연구 미리보기로 공개한 오픈소스 Rust 유사 의존 타입 시스템 프로그래밍 언어입니다. 코드에 AnTT로 작성된 수학적 계약과 증명을 결합하여, 형식적 x86 및 Linux 모델에 대해 바이너리를 검증하는 것을 목표로 합니다. [1][3][4]

### Rattle은 소스에서 실행 파일까지 끝까지 형식 검증하나요?

아니요. Rattle의 검증된 백엔드는 중간 표현(MIR)에서 x86-64 Linux 바이너리까지 의미 보존을 증명하지만, 표면 Rattle 소스 코드를 MIR로 번역하는 프론트엔드 단계는 신뢰 대상이며 검증되지 않았습니다. [1][5][7]

### Rattle을 지금 프로덕션에서 사용할 수 있나요?

아니요. Anthropic은 Rattle이 Rattle과 AnTT 양쪽에 알려진 구멍이 있는, 유지보수되지 않는 연구 미리보기이며 보안 감사를 거치지 않았으므로 프로덕션 배포나 신뢰할 수 없는 코드에 사용해서는 안 된다고 명시적으로 경고합니다. [1][5]

### Rattle 저장소 안의 AnTT는 무엇인가요?

AnTT는 Anthropic의 증명 보조기로, Cubical Agda와 cooltt에서 영감을 받은 예측적 Cartesian 큐비컬 타입 이론을 구현합니다. Rattle의 계약과 증명을 검사하며, 저장소에서는 변환된 Lean Mathlib 정리 23만 개가 넘는 것을 검사하는 데도 사용되었습니다. [1][3]

## Фразы для цитирования

- Anthropic은 2026년 12월 17일 GitHub에 anthropics/rattle 저장소를 Apache License 2.0으로 공개했다. [1][8]
- Rattle은 세 개의 핵심 디렉터리를 포함한다: Rattle 컴파일러와 표준 라이브러리, AnTT 증명 보조기, 그리고 x86 및 Linux 프로세스용 x86-model이다. [1]
- Rattle의 검증된 백엔드는 MIR에서 x86-64 Linux 실행 파일까지의 보존성을 증명하며, 소스에서 MIR로 가는 프론트엔드는 신뢰 대상이며 검증되지 않았다. [1][2][7]
- Anthropic은 Rattle을 알려진 구멍이 있는, 유지보수되지 않고 감사를 거치지 않은 연구 미리보기로 규정하며 프로덕션 사용을 권하지 않는다. [1][5]
- 저장소 시연에는 예비 자체 테스트에서 libdeflate보다 약 1.5배 빠른 검증된 zlib과 AnTT로 검사한 23만 개가 넘는 Mathlib 정리가 포함된다. [1][7]
- Rattle은 현재 glibc 없이 x86-64 Linux만 대상으로 한다. [1][2]

## Хронология

- 2026-10-22: Anthropic의 Frontier Red Team이 100개가 넘는 오픈소스 라이브러리에 대해 어셈블리 수준 RISC-V 형식 검증에 Claude를 사용한 연구를 발표했다. [6]
- 2026-12-17: Anthropic이 Apache License 2.0으로 anthropics/rattle 연구 미리보기 저장소를 GitHub에 공개했다. [1][8]

## Источники

1. GitHub - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle (проверено 2026-12-19; tier 3: official site)
2. rattle/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/README.md (проверено 2026-12-19; tier 3: official site)
3. antt/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/antt/README.md (проверено 2026-12-19; tier 3: official site)
4. x86-model/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/x86-model/README.md (проверено 2026-12-19; tier 3: official site)
5. rattle/docs/THREAT_MODEL.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md (проверено 2026-12-19; tier 3: official site)
6. LLMs are making formal software verification feasible at a much larger scale. Anthropic. опубликовано 2026-10-22. https://www.anthropic.com/research/formal-verification (проверено 2026-12-19; tier 3: official site)
7. Anthropic’s Rattle Preview Verifies Only the Second Compilation Step. TokenPost. опубликовано 2026-12-19. https://www.tokenpost.com/news/technology/78715 (проверено 2026-12-19; tier 2: academic or news)
8. Anthropic's Rattle: A Language for Proven AI Code. CellCog. опубликовано 2026-12-18. https://cellcog.ai/blog/anthropic-rattle-language/ (проверено 2026-12-19; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Rattle." Версия 70420a46, 2026-12-19. https://mimirwiki.com/ru/wiki/rattle
---

Canonical page: [https://mimirwiki.com/ru/wiki/rattle](https://mimirwiki.com/ru/wiki/rattle)
