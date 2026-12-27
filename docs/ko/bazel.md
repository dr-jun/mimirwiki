---
title: "바젤 (Bazel)"
subtitle: "구글 내부 빌드 도구 Blaze에서 출발한 다중 언어·다중 플랫폼 오픈소스 빌드·테스트 시스템"
canonical_url: https://mimirwiki.com/ko/wiki/bazel
language: ko
page_class: entity
revision_sha256: 09d4ec2d9a5fca8db5b682891e6bc3e5c0c489d1fe9a0397429ede65a09fa274
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ko/wiki/bazel.md
  txt: https://mimirwiki.com/ko/wiki/bazel.txt
  json: https://mimirwiki.com/ko/wiki/bazel.json
  jsonld: https://mimirwiki.com/ko/wiki/bazel.jsonld
translations:
  en: https://mimirwiki.com/wiki/bazel
  ja: https://mimirwiki.com/ja/wiki/bazel
  zh: https://mimirwiki.com/zh/wiki/bazel
  es: https://mimirwiki.com/es/wiki/bazel
  de: https://mimirwiki.com/de/wiki/bazel
  fr: https://mimirwiki.com/fr/wiki/bazel
  pt: https://mimirwiki.com/pt/wiki/bazel
  ru: https://mimirwiki.com/ru/wiki/bazel
  it: https://mimirwiki.com/it/wiki/bazel
  hi: https://mimirwiki.com/hi/wiki/bazel
  ar: https://mimirwiki.com/ar/wiki/bazel
---

> Canonical page: [https://mimirwiki.com/ko/wiki/bazel](https://mimirwiki.com/ko/wiki/bazel)

# 바젤 (Bazel)

> 바젤은 Java·C++·Go·Android·iOS 등 다양한 언어와 Linux·macOS·Windows 환경을 지원하며 소규모 저장소부터 대규모 모노레포까지 증분 빌드·테스트를 수행한다. 배포 체계는 격주 롤링 릴리스(Bazel 10)와 장기지원(LTS) 트랙으로 나뉘며 Active LTS인 9.4.0(2028년 12월 지원 종료)과 유지보수 버전 8.9.0·7.7.3이 제공된다. 2026년 10월 BazelCon에서는 리눅스 재단 산하 BUILD Foundation이 발표됐다. 2026년 11월 19일 GitHub 이슈 #32824로 공개된 Project Skymetal은 장기적으로 JVM을 제거하는 Java→Rust 점진 이식 제안으로, 원격 캐시 적중률이 높은 빌드에서 최대 RSS 50% 이상·CPU 및 실행 시간 25% 이상 절감을 달성 결과가 아닌 초기 프로토타이핑 기반 목표치로 제시했다(완료 일정 미정).

바젤(Bazel)은 구글이 내부 빌드 시스템 Blaze에서 출발해 공개한 오픈소스 소프트웨어 빌드·테스트 자동화 도구다. Apache-2.0 라이선스로 제공되며 주로 Java로 구현되어 있고, Starlark 설정 파일, 증분 의존성 분석, 로컬·분산 캐싱, 원격 실행을 통해 다중 언어·다중 플랫폼 프로젝트를 빌드한다.

**다른 이름:** Bazel, bazelbuild/bazel, Project Skymetal

## 핵심 정보

- **라이선스:** Apache-2.0 [6]
- **주요 구현 언어:** Java (BUILD 파일은 Starlark 사용) [2]
- **Active LTS 버전:** Bazel 9.4.0 (2028년 12월 지원 종료) (기준 2026-12-27) [4]
- **GitHub 저장소:** 스타 26,251 / 포크 4,750 (2014-06-12 생성) (기준 2026-12-27) [6]
- **Project Skymetal 목표치:** 최대 RSS 50%+, CPU·시간 25%+ 절감 (목표치, 미달성) (기준 2026-12-27) [7]

## 기본 정보

- **프로젝트:** Bazel (bazelbuild/bazel) [5]
- **내부 기원:** 구글 Blaze [3]
- **빌드 언어:** Starlark [2]
- **라이선스:** Apache-2.0 [6]
- **주요 구현 언어:** Java [6]
- **지원 플랫폼:** Linux, macOS, Windows [1]
- **저장소 생성일:** 2014-06-12 [6]
- **지원 중인 LTS:** 9.4.0 (Active), 8.9.0·7.7.3 (Maintenance) [4]

## 개요, Blaze 계보 및 핵심 기능

**바젤(Bazel)**은 소규모 저장소부터 초대형 모노레포까지 컴파일러·링커·패키징 작업을 자동화하는 오픈소스 빌드·테스트 도구다.[1][3] 구글의 내부 빌드 도구 **Blaze**에서 출발해 코드베이스 일부에 해당 명칭이 남아 있으나, 공식 문서는 외부에서 이 도구를 바젤로 부르도록 안내한다.[3] GitHub 저장소(`bazelbuild/bazel`)는 **2014년 6월 12일** 생성되었고 **Apache-2.0** 라이선스를 따르며 주 구현 언어는 **Java**다. 2026년 12월 27일 기준 **스타 26,251개**, **포크 4,750개**, **열린 이슈와 풀 리퀘스트 2,549건**을 기록했다.[5][6]

바젤의 핵심 구성 요소는 다음과 같다.[1][2][3]

- **Starlark `BUILD` 파일:** 개발자는 결정적이고 구조화된 도메인 특화 언어 **Starlark**로 빌드 대상, 입력 파일, 의존성, 규칙을 선언한다.[2]
- **3단계 빌드 과정:** `BUILD` 파일을 불러온 뒤 입력과 의존성을 분석해 작업 그래프(action graph)를 만들고, 변경이 필요한 부분만 증분 실행한다.[1][2]
- **캐싱 및 원격 실행:** 로컬·분산 캐시와 원격 실행 클러스터 연동을 통해 **Linux·macOS·Windows**에서 빌드와 테스트를 병렬 확장한다.[1][3]
- **다중 언어 지원:** **Java, C++, Go, Android, iOS** 등을 포함한 내장 규칙과 커뮤니티 확장 규칙을 제공한다.[1][3]

## 배포 모델과 지원 버전

바젤 4.0 이후 프로젝트는 구글 내부 Blaze 기준선에 맞춰 약 2주마다 내는 **롤링 릴리스**(백포트 없음)와 **장기지원(LTS)** 두 트랙으로 운영된다.[4]

| 트랙 | 지원 단계 | 최신 버전 | 지원 종료(EOS) |
| --- | --- | --- | --- |
| **Bazel 10** | Rolling | 롤링 릴리스 페이지 참조 | 해당 없음 [4] |
| **Bazel 9** | **Active** | **`9.4.0`** | **2028년 12월** [4] |
| **Bazel 8** | Maintenance | `8.9.0` | 2027년 12월 [4] |
| **Bazel 7** | Maintenance | `7.7.3` | 2026년 12월 [4] |
| **Bazel 6 / 5 / 4** | Deprecated | `6.6.0` / `5.4.1` / `4.2.4` | 2025-12 / 2025-01 / 2024-01 [4] |

## BUILD Foundation과 BazelCon 2026

2026년 10월 암스테르담에서 열린 **BazelCon 2026**(EngFlow 10월 20일 후기 기준 엔지니어 500명 이상 참석)에서는 **리눅스 재단(Linux Foundation)** 산하 **BUILD Foundation**이 발표되었다. 이 재단은 개발 도구 자금 지원과 장기 로드맵 조율을 위한 벤더 중립 거점 역할을 맡는다.[8][9]

행사 후기들은 변화하는 개발 환경도 함께 다뤘다. 여러 AI 코딩 에이전트를 Git 워크트리로 병렬 실행하면서 다수의 바젤 서버가 동시에 떠 로컬 개발 환경과 CI 시스템의 메모리·CPU 부하가 커지는 문제가 주요 의제로 올랐다.[8][9]

## Project Skymetal: Rust 점진 이식 제안

2026년 11월 19일 메인테이너 `meisterT`는 GitHub 이슈 **`#32824`**(*Project Skymetal: Incrementally Porting Bazel from Java to Rust*, 2026년 12월 27일 기준 댓글 10개)를 열어 BazelCon 2026에서 처음 소개된 점진 이식 계획을 공개했다.[7][8] 이 제안은 Build API와 Starlark 의미를 유지하는 동작 보존형 이식을 지향하며, 최종적으로 **JVM을 완전히 제거**해 시작 지연, **150~300MB 메타스페이스(metaspace)** 메모리, 이중 힙 브리지 복잡성을 없애는 것을 목표로 한다.[7]

초기 프로토타이핑을 근거로 이슈가 제시한 수치는 원격 캐시 적중률이 높은 빌드 기준의 **목표치**이며 아직 달성된 상용 결과가 아니다.[7]

- **메모리 목표치:** **최대 프로세스 RSS 50% 이상 절감**(목표치, 미달성).[7]
- **성능 목표치:** **CPU 및 실행 시간(wall-time) 25% 이상 단축**(목표치, 미달성). 더 많은 하위 시스템이 옮겨갈수록 누적 절감을 기대한다고 적었다.[7]

대안 언어 대신 **Rust**와 **동일 프로세스 내 점진 이식**을 택한 이유도 이슈에 명시되어 있다. **Go**는 대형 힙·프로토 경로에서 가비지 컬렉션(GC) 부담이 남고, **Zig**는 이 규모와 수명의 코드베이스에는 아직 안정성이 부족하며, **C++**는 다중 스레드로 대규모 DAG를 평가하는 Skyframe에서 데이터 경합·수명 버그를 통제하기 어렵다는 판단이다.[7] 반면 Rust는 결정적 메모리 회수와 컴파일 시점 스레드·메모리 안전성을 제공하며 **`buck2`**·**`starlark-rust`** 같은 선행 사례를 참고할 수 있다.[7] 또한 20년간 누적된 **하이럼의 법칙(Hyrum's Law)** 탓에 전면 재작성은 위험하므로 Java를 검증 오라클로 두고 **계층형 기능 플래그** 뒤에서 단계적으로 옮기며, `PathFragment` 같은 핵심 타입은 양쪽 언어가 복사 없이 제자리에서 읽는 **단일 복사 `#[repr(C)]` 오프힙 레이아웃**으로 공유한다.[7]

2026년 12월 27일 기준 Project Skymetal은 **열린 추적 제안** 단계로, 완료 일정, Skyframe 엔진 자체를 언제 이식할지 여부, 실제 대규모 상용 환경 검증 수치는 아직 확정되지 않았다.[7]

## 자주 묻는 질문

### 바젤(Bazel)은 무엇에 쓰이는 도구인가요?

구글 내부 도구 Blaze에서 출발한 오픈소스 빌드·테스트 자동화 도구입니다. Linux·macOS·Windows에서 Java, C++, Go, Android, iOS 등 다중 언어 프로젝트의 증분 빌드·캐싱·원격 실행을 지원합니다. [1][3]

### 바젤의 BUILD 파일은 어떤 언어로 작성하나요?

구조화된 도메인 특화 확장 언어인 Starlark로 작성합니다. [2]

### 현재 지원 중인 바젤 버전은 무엇인가요?

Active LTS는 Bazel 9.4.0(2028년 12월 지원 종료)이며, Bazel 8.9.0(2027년 12월)과 Bazel 7.7.3(2026년 12월)이 Maintenance 단계입니다. Bazel 10은 격주 롤링 릴리스 트랙으로 제공됩니다. [4]

### Project Skymetal은 어떤 계획인가요?

2026년 11월 19일 GitHub 이슈 #32824로 제시된 계획으로, Build API와 Starlark 의미를 유지하면서 바젤을 Java에서 Rust로 동일 프로세스 내 점진 이식해 최종적으로 JVM을 제거하는 것이 목표입니다. [7]

### Project Skymetal이 이미 메모리 50%·CPU 25% 절감을 달성했나요?

아닙니다. 이슈 #32824에 적힌 최대 RSS 50% 이상 절감과 CPU·실행 시간 25% 이상 단축은 원격 캐시 적중률이 높은 빌드를 대상으로 초기 프로토타이핑에 기반해 세운 목표치이며, 달성된 배포 결과가 아닙니다. 완료 일정도 확정되지 않았습니다. [7]

### Project Skymetal은 왜 Go·Zig·C++ 대신 Rust를 골랐나요?

Go는 대형 힙에서 GC 부담이 남고, Zig는 아직 안정성이 부족하며, C++는 병렬 Skyframe DAG 평가에서 데이터 경합·수명 버그 위험이 크다고 판단했습니다. Rust는 결정적 메모리 회수, 컴파일 시점 안전성, buck2·starlark-rust 같은 선행 사례를 제공합니다. [7]

## 인용 문장

- 바젤은 구글 내부 도구 Blaze에서 출발한 Apache-2.0 오픈소스 빌드·테스트 도구이며 Starlark로 BUILD 파일과 규칙을 작성한다. [2][3][6]
- 2026년 12월 27일 기준 GitHub bazelbuild/bazel 저장소(2014-06-12 생성)는 스타 26,251개, 포크 4,750개, 열린 이슈와 풀 리퀘스트 2,549건을 기록했고 주 언어는 Java다. [6]
- 바젤 지원 매트릭스 기준 Bazel 10은 Rolling, Bazel 9.4.0은 Active LTS(EOS 2028-12), Bazel 8.9.0(EOS 2027-12)·7.7.3(EOS 2026-12)은 Maintenance 단계다. [4]
- 암스테르담 BazelCon 2026에서 리눅스 재단 산하 벤더 중립 거점 BUILD Foundation이 발표되었다. [8][9]
- GitHub 이슈 #32824(Project Skymetal, 2026-11-19)는 Build API·Starlark 의미를 유지한 채 JVM(메타스페이스 150~300MB 포함) 제거를 지향하는 Java→Rust 점진 이식을 제안한다. [7]
- Project Skymetal의 최대 RSS 50% 이상 및 CPU·실행 시간 25% 이상 절감은 초기 프로토타이핑 기반 목표치이며 달성된 성능 결과가 아니다. [7]
- Project Skymetal은 계층형 기능 플래그와 단일 복사 #[repr(C)] 오프힙 레이아웃(예: PathFragment)으로 Java와 Rust가 공존하도록 설계한다. [7]

## 연표

- 2014-06-12: GitHub에 bazelbuild/bazel 저장소가 생성되었다. [6]
- 2026-10-20: EngFlow가 BUILD Foundation 발표와 구글의 초기 Skymetal 탐색을 담은 BazelCon 2026 후기를 게시했다. [8]
- 2026-10-21: Julio Merino의 Blog System/5가 BUILD Foundation, AI 에이전트 병렬 부하, Project Skymetal을 다룬 BazelCon 2026 후기를 게시했다. [9]
- 2026-11-19: 메인테이너 meisterT가 Project Skymetal Java→Rust 점진 이식 계획과 목표치를 담은 GitHub 이슈 #32824를 개설했다. [7]
- 2026-12-27: GitHub 이슈 #32824가 갱신되었고(댓글 10건), bazelbuild/bazel은 스타 26,251개·포크 4,750개를 기록했다. [6][7]

## 출처

1. Bazel official homepage. Bazel Project. https://bazel.build/ (확인일 2026-12-27; tier 3: official site)
2. About Bazel. Bazel Documentation. https://bazel.build/about (확인일 2026-12-27; tier 3: official site)
3. FAQ - Bazel Documentation. Bazel Documentation. https://bazel.build/about/faq (확인일 2026-12-27; tier 3: official site)
4. Release Model - Bazel Documentation. Bazel Documentation. https://bazel.build/release (확인일 2026-12-27; tier 3: official site)
5. bazelbuild/bazel repository. GitHub. https://github.com/bazelbuild/bazel (확인일 2026-12-27; tier 3: official site)
6. GitHub REST API metadata: bazelbuild/bazel. GitHub API. https://api.github.com/repos/bazelbuild/bazel (확인일 2026-12-27; tier 3: official site)
7. Project Skymetal: Incrementally Porting Bazel from Java to Rust (Issue #32824). GitHub (bazelbuild/bazel). 게시일 2026-11-19. https://github.com/bazelbuild/bazel/issues/32824 (확인일 2026-12-27; tier 3: official site)
8. BazelCon 2026 Mega-Recap: Scale in the Age of AI, Building the Future of Developer Experience, and Unlimited Coffee. EngFlow Blog. 게시일 2026-10-20. https://blog.engflow.com/2026/10/20/bazelcon-2026-mega-recap-scale-in-the-age-of-ai-building-the-future-of-developer-experience-and-unlimited-coffee/ (확인일 2026-12-27; tier 3: official site)
9. BazelCon 2026 recap. Blog System/5 (Julio Merino). 게시일 2026-10-21. https://blogsystem5.substack.com/p/bazelcon-2026-recap (확인일 2026-12-27; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "바젤 (Bazel)." 버전 09d4ec2d, 2026-12-27. https://mimirwiki.com/ko/wiki/bazel
---

Canonical page: [https://mimirwiki.com/ko/wiki/bazel](https://mimirwiki.com/ko/wiki/bazel)
