---
title: "AMD 프로젝트 모트 (AMD Project MOAT)"
subtitle: "코딩 에이전트를 활용해 CUDA 기반 공개 GPU 소프트웨어를 AMD HIP·ROCm으로 이식하는 오픈소스 프로젝트"
canonical_url: https://mimirwiki.com/ko/wiki/amd-project-moat
language: ko
page_class: entity
revision_sha256: 45d9a7d41c4b0379f348b8c191b1654b6271103281de69345d7089dc89096091
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/amd-project-moat.md
  txt: https://mimirwiki.com/ko/wiki/amd-project-moat.txt
  json: https://mimirwiki.com/ko/wiki/amd-project-moat.json
  jsonld: https://mimirwiki.com/ko/wiki/amd-project-moat.jsonld
translations:
  en: https://mimirwiki.com/wiki/amd-project-moat
  ja: https://mimirwiki.com/ja/wiki/amd-project-moat
  zh: https://mimirwiki.com/zh/wiki/amd-project-moat
  es: https://mimirwiki.com/es/wiki/amd-project-moat
  de: https://mimirwiki.com/de/wiki/amd-project-moat
  fr: https://mimirwiki.com/fr/wiki/amd-project-moat
  pt: https://mimirwiki.com/pt/wiki/amd-project-moat
  ru: https://mimirwiki.com/ru/wiki/amd-project-moat
  it: https://mimirwiki.com/it/wiki/amd-project-moat
  hi: https://mimirwiki.com/hi/wiki/amd-project-moat
  ar: https://mimirwiki.com/ar/wiki/amd-project-moat
---

> Canonical page: [https://mimirwiki.com/ko/wiki/amd-project-moat](https://mimirwiki.com/ko/wiki/amd-project-moat)

# AMD 프로젝트 모트 (AMD Project MOAT)

> 2026년 12월 11일 공개된 공식 기술 글(11월 30일 기준 집계)에서 AMD는 후보 저장소 587개를 검토해 179개를 채택했고, 이 중 127개가 AMD GPU에서 자체 테스트를 통과했으며, 원본 저장소에 119건의 변경 제안(PR)을 올려 메타의 FAISS와 엔비디아의 barney·cuBQL을 포함한 38건이 반영·채택되었다고 밝혔습니다.

AMD 프로젝트 모트(AMD Project MOAT)는 AMD가 CUDA에 맞춰 작성된 공개 GPU 소프트웨어 저장소를 자사 HIP·ROCm 환경으로 옮기기 위해 코딩 에이전트를 조율하는 오픈소스 이식 프로젝트이자 도구(`AMD-Ecosystem/moat`)입니다.

**다른 이름:** AMD Project MOAT, Project MOAT, AMD-Ecosystem/moat

## 핵심 정보

- **주관 기업:** AMD (ROCm / AMD-Ecosystem) [1]
- **공개일:** 2026년 12월 11일 (11월 30일 기준) [1]
- **채택·이식 규모:** 179개 채택 · 127개 AMD GPU 테스트 통과 [1]
- **원본 저장소 PR:** 119건 제출 · 38건 병합·채택 [1]
- **목표 소프트웨어 스택:** HIP 및 AMD ROCm [2]

## 기본 정보

- **프로젝트명:** AMD Project MOAT [1]
- **주체:** AMD (AMD-Ecosystem) [1]
- **목표 스택:** HIP / ROCm [2]
- **활용 에이전트:** 범용 코딩 에이전트(Claude Code, Codex) [1]
- **GPU 테스트 통과:** 127개 (채택 179개 중, 11월 30일 기준) [1]
- **원본 반영 PR:** 38건 (제출 119건 중, 11월 30일 기준) [1]

## HIP·HIPIFY 및 코딩 에이전트 기반 작동 방식

AMD 프로젝트 모트(`AMD-Ecosystem/moat`)는 Claude Code나 Codex 같은 범용 코딩 에이전트를 구동하면서 저장소별 이식 상태를 기록해 다른 장비에서도 작업을 이어갈 수 있게 만든 오픈소스 도구입니다.[1] CUDA로 작성된 C++ GPU 코드를 AMD GPU에서도 실행할 수 있도록 돕는 HIP(Heterogeneous-Compute Interface for Portability), 변환 도구 HIPIFY, ROCm 프로그래밍 스택을 기반으로 동작합니다.[2][3][4][5][6]

AMD는 이식 과정에서 발견한 93개의 런타임 오류 패턴을 포함해 330건 이상의 항목을 공개 AMD AI 스킬로 문서화해 후속 개발자와 에이전트가 참고할 수 있게 했다고 밝혔습니다.[1]

## 코드 이식, GPU 시험 통과, 원본 반영의 구분

2026년 12월 11일 AMD 공식 보고(11월 30일 기준)는 GPU 소프트웨어 이식의 각 단계를 구분해 제시합니다.[1] 먼저 후보 저장소 587개를 선별해 179개를 `AMD-Ecosystem` GitHub 조직으로 포크·채택했습니다.[1]

이 가운데 127개 프로젝트는 빌드에 성공하고 AMD GPU에서 자체 테스트 스위트를 통과했습니다(이 중 105개는 양대 AMD 웨이브프론트 폭과 윈도우 환경에서도 통과).[1] 이후 원본 저장소에 119건의 풀 리퀘스트(PR)를 제출했고, 발표 시점 기준 메타의 FAISS, 엔비디아의 barney·cuBQL 등 38건이 원본에 병합·채택되었습니다.[1]

## 에이전트 토큰 사용량과 버그 발견 내역

AMD는 이식 작업에 약 1억1,100만 개의 에이전트 토큰과 1,992회의 빌드 실패 반복이 소요되었다고 공개했습니다.[1] 이 과정에서 이식 대상 공개 프로젝트의 잠재 버그 최소 70건, ROCm 및 AMD GPU 라이브러리 이슈 45건, LLVM 컴파일러 버그 8건이 함께 발견·접수되었습니다.[1]

## 미확정 장기 유지·호환성 및 성능

2026년 12월 14일 기준 원본 프로젝트 관리자들의 장기 유지보수 여부, 미병합 상태인 나머지 PR의 최종 채택 결과, 그리고 이식된 각 소프트웨어의 실제 워크로드별 성능·호환성은 독립적으로 검증되지 않았습니다.[1]

## 자주 묻는 질문

### 코드 이식, 하드웨어 시험 통과, 원본 저장소 반영은 어떻게 다른가요?

채택(179개)은 포크 대상 선정, 하드웨어 시험 통과(127개)는 AMD GPU에서 빌드와 자체 테스트를 통과한 상태, 원본 반영(119건 제출 중 38건)은 원저작자 저장소에 PR이 최종 병합된 상태를 뜻합니다. [1]

### 프로젝트 모트는 CUDA 코드를 어떤 스택으로 옮기나요?

AMD의 HIP(Heterogeneous-Compute Interface for Portability)와 ROCm 스택으로 이식하며, 기존 HIPIFY 변환 도구 및 ROCm 문서 체계를 함께 활용합니다. [2][3][4][5]

### AMD는 어떤 코딩 에이전트를 사용했나요?

공식 블로그에 따르면 `AMD-Ecosystem/moat` 오픈소스 도구가 Claude Code 또는 Codex 같은 범용 코딩 에이전트를 구동하며 프로젝트별 상태를 기록합니다. [1]

### 이식 과정에서 어떤 버그가 발견되었나요?

AMD 집계 기준 이식 프로젝트 내 잠재 버그 최소 70건, ROCm·AMD GPU 라이브러리 이슈 45건, LLVM 컴파일러 버그 8건이 보고되었습니다. [1]

## 인용 문장

- AMD는 2026년 12월 11일 발표(11월 30일 기준)에서 프로젝트 모트가 587개 CUDA 후보 중 179개를 채택했고 127개가 AMD GPU 자체 테스트를 통과했다고 밝혔다. [1]
- 프로젝트 모트를 통해 원본 저장소에 제출된 PR은 119건이며, 11월 30일 기준 메타 FAISS와 엔비디아 barney·cuBQL을 포함해 38건이 병합·채택되었다. [1]
- 프로젝트 모트는 오픈소스 도구(AMD-Ecosystem/moat)로 Claude Code나 Codex 같은 코딩 에이전트를 구동해 CUDA 코드를 AMD HIP·ROCm으로 이식한다. [1][2][5]
- 이 과정에서 약 1억1,100만 토큰과 1,992회 빌드 실패가 발생했고 잠재 버그 70건 이상, ROCm 이슈 45건, LLVM 컴파일러 버그 8건이 발견되었다. [1]

## 연표

- 2026-11-21: AMD가 HIP·ROCm 개발용 공식 ROCm 프로그래밍 가이드 개정판 발행. [6]
- 2026-11-30: 프로젝트 모트 집계 기준일(179개 채택, 127개 AMD GPU 테스트 통과, 119건 PR 제출, 38건 반영). [1]
- 2026-12-11: AMD가 공식 ROCm 블로그에 프로젝트 모트 결과와 오픈소스 도구 공개. [1]

## 출처

1. Project MOAT: Porting CUDA Repositories to HIP with Coding Agents. AMD ROCm Blog. 게시일 2026-12-11. https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html (확인일 2026-12-14; tier 3: official site)
2. HIP Porting Guide. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/how-to/hip_porting_guide.html (확인일 2026-12-14; tier 3: official site)
3. HIP Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/latest/ (확인일 2026-12-14; tier 3: official site)
4. HIPIFY Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIPIFY/en/latest/index.html (확인일 2026-12-14; tier 3: official site)
5. What is HIP?. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/what_is_hip.html (확인일 2026-12-14; tier 3: official site)
6. AMD ROCm Programming Guide. AMD. 게시일 2026-11-21. https://rocm-handbook.amd.com/_/downloads/amd-rocm-programming-guide/en/latest/pdf/ (확인일 2026-12-14; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "AMD 프로젝트 모트 (AMD Project MOAT)." 버전 45d9a7d4, 2026-12-14. https://mimirwiki.com/ko/wiki/amd-project-moat
---

Canonical page: [https://mimirwiki.com/ko/wiki/amd-project-moat](https://mimirwiki.com/ko/wiki/amd-project-moat)
