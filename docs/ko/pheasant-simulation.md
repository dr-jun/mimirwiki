---
title: "페전트 은하 시뮬레이션 (PHEASANT)"
subtitle: "Frontier·Aurora·JUPITER 엑사스케일 슈퍼컴퓨터에서 최대 5.4조 입자로 우리은하를 개별 별 수준으로 모사한 AI 가속·아키텍처 비종속 시뮬레이션"
canonical_url: https://mimirwiki.com/ko/wiki/pheasant-simulation
language: ko
page_class: concept
revision_sha256: 650294fbb89df0bb276233432f5a513124e86634c728ef256698513d7e6a120e
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/pheasant-simulation.md
  txt: https://mimirwiki.com/ko/wiki/pheasant-simulation.txt
  json: https://mimirwiki.com/ko/wiki/pheasant-simulation.json
  jsonld: https://mimirwiki.com/ko/wiki/pheasant-simulation.jsonld
translations:
  en: https://mimirwiki.com/wiki/pheasant-simulation
  ja: https://mimirwiki.com/ja/wiki/pheasant-simulation
  zh: https://mimirwiki.com/zh/wiki/pheasant-simulation
  es: https://mimirwiki.com/es/wiki/pheasant-simulation
  de: https://mimirwiki.com/de/wiki/pheasant-simulation
  fr: https://mimirwiki.com/fr/wiki/pheasant-simulation
  pt: https://mimirwiki.com/pt/wiki/pheasant-simulation
  ru: https://mimirwiki.com/ru/wiki/pheasant-simulation
  it: https://mimirwiki.com/it/wiki/pheasant-simulation
  hi: https://mimirwiki.com/hi/wiki/pheasant-simulation
  ar: https://mimirwiki.com/ar/wiki/pheasant-simulation
---

> Canonical page: [https://mimirwiki.com/ko/wiki/pheasant-simulation](https://mimirwiki.com/ko/wiki/pheasant-simulation)

# 페전트 은하 시뮬레이션 (PHEASANT)

> 사전공개본(arXiv:2612.04351v1, 저자 보고 수치)에 따르면 PHEASANT는 최대 5.4조 입자(질량 분해능 0.22 태양질량)에 도달해 기존 최첨단 연구 대비 약 10,000배 많은 입자 규모를 기록했다. 최대 입자 수는 AMD GPU 37,908장을 쓴 미국 Frontier의 5.4조 입자(초당 1,010억 입자), 최고 처리 속도는 Intel GPU 60,236장을 쓴 미국 Aurora의 초당 1,440억 입자(4.8조 입자, 중력 커널 FP32 976 PFLOP/s)였으며, 독일 JUPITER(NVIDIA GPU 20,736장)는 2.3조 입자·초당 1,350억 입자를 기록했다. 이전 일본 후가쿠(148,900노드, 초당 150억 입자) 대비 처리량은 약 10배 늘었고, 선행 연구 ASURA-FDPS-ML의 초신성 피드백 AI 대리 모델과 SYCL·CUDA 다중 플랫폼 구현을 결합했다.

페전트(PHEASANT)는 일본 이화학연구소(RIKEN)의 히라시마 케이야(Keiya Hirashima) 연구팀 등이 주도한 AI 가속 천체물리 시뮬레이션 프레임워크이자 국제 공동연구다. 우리은하 질량 규모의 은하를 개별 별(star-by-star) 단위로 분해해 다중 물리·다중 시공간 스케일로 계산하며, 2026년 12월 2일 arXiv 사전공개본(arXiv:2612.04351, SC26 / 2026 ACM 고든벨상 최종 후보)으로 공개됐다.

**다른 이름:** PHEASANT, PHEASANT Galaxy Simulation, ASURA-FDPS-ML, 페전트

## 핵심 정보

- **최대 입자 수:** 5.4조(Frontier) / 4.8조(Aurora) / 2.3조(JUPITER) [저자 보고] [2]
- **최고 처리 속도:** Aurora 초당 1,440억 입자(60,236 GPU), 중력 커널 976 PFLOP/s(FP32) [1]
- **질량 분해능:** 0.22 태양질량 (개별 별 수준) [3]
- **주도 연구기관:** 일본 RIKEN (미국·일본·스페인 국제 공동연구) [2]
- **논문 및 상태:** arXiv:2612.04351v1 (2026-12-02 사전공개, 2026 고든벨상 최종 후보) [1]

## 기본 정보

- **프로젝트명:** PHEASANT [3]
- **제1저자:** Keiya Hirashima (일본 RIKEN) [2]
- **저자·보고서 번호:** 17명, RIKEN-iTHEMS-Report-26 [1]
- **코드 계보:** ASURA-FDPS-ML (N-body/SPH + AI 대리 모델) [4]
- **다중 아키텍처:** SYCL(Intel·AMD), CUDA(NVIDIA), HIP 트리 정렬, x86·Arm CPU [2]
- **실증 슈퍼컴퓨터:** Aurora(미국 아르곤), Frontier(미국 OLCF), JUPITER(독일 JSC) [1]
- **공식 사이트:** pheasant-galaxy.org [3]

## 연구 개요와 국제 공동연구 구성

공식 사이트에서 'Building a Milky Way, Star by Star'를 내건 PHEASANT는 은하 원반 전체(10 kpc × 10 kpc)에서 별 형성 영역(500 pc × 500 pc), 젊은 성협(100 pc × 100 pc)까지 하나의 연속 모델 안에서 개별 별 수준으로 모사하는 프로젝트다.[3]

2026년 12월 2일 공개된 사전공개 논문 `arXiv:2612.04351v1`(`RIKEN-iTHEMS-Report-26`, 저널 참조 SC26, 2026 ACM 고든벨상 최종 후보 표기)에는 일본 **RIKEN**의 히라시마 케이야(Keiya Hirashima)를 비롯해 **도쿄대**, **고베대**, **Preferred Networks**, **마쓰에 공업고등전문학교**, **쓰쿠바대**, 미국 **플래티런 연구소(Flatiron Institute)**, 스페인 **바르셀로나대(Universitat de Barcelona)** 등 17명의 저자가 참여했다.[1][2] 아래 성능 수치는 모두 저자 보고 사전공개 수치다.[1]

## Aurora·Frontier·JUPITER·Fugaku 성능 비교

연구진은 특정 벤더 GPU에 묶이지 않는 성능을 입증하기 위해 세계 주요 엑사스케일 GPU 시스템 3곳과 기존 일본 후가쿠(Fugaku) CPU 벤치마크를 비교했다.[2]

| 시스템 (국가 / GPU·CPU) | 노드 / GPU 수 | 최대 실행 입자 수 | 처리량 (초당 입자) | CPU/GPU 이론 성능비 |
| --- | --- | --- | --- | --- |
| Aurora (미국 / Intel PVC) | 10,040 / 60,236 | 4.8조 | 1,440억/s | 6.4% |
| Frontier (미국 / AMD MI250X) | 9,477 / 37,908 | 5.4조 | 1,010억/s | 1.9% |
| JUPITER (독일 / NVIDIA GH200) | 5,184 / 20,736 | 2.3조 | 1,350억/s | 10.0% |
| Fugaku (일본 / Fujitsu A64FX CPU) | 148,900 노드 | 기존 약 1/10 규모 | 150억/s | CPU 전용 |

Aurora의 FP32 중력 커널은 **976 PFLOP/s**를 기록했고 처리 속도는 기존 최첨단 N-body/SPH 시뮬레이션의 약 3배, 연구팀의 이전 후가쿠 전체 시스템 벤치마크(초당 150억 입자)의 약 10배에 달했다.[1][2] **최대 5.4조 입자**(질량 분해능 0.22 태양질량)는 호스트 메모리 용량과 MPI 프로세스 수의 여유가 더 컸던 Frontier에서 달성했다.[2][3]

## 아키텍처 비종속 설계와 AI 대리 모델

PHEASANT는 MPI 프로세스를 Main과 Pool 그룹으로 나눈 선행 코드 **`ASURA-FDPS-ML`**(`arXiv:2410.23346`)을 확장했다. 해당 2024년 연구는 짧은 시간 스케일의 초신성 피드백 계산을 AI 대리 모델(surrogate model)로 대체해 계산 비용을 약 75% 줄였다.[2][4]

또한 물리 엔진을 단일 제조사에 종속시키지 않는 **아키텍처 비종속적(architecture-agnostic)** 구조를 채택해 **SYCL**(Intel·AMD GPU), **CUDA**(NVIDIA GPU), 유체역학용 **x86·Arm CPU** 최적화를 병행했다.[2][3] AMD 시스템의 분산 트리 구성 정렬 단계는 HIP, hipCUB, rocPRIM으로 가속했다.[2]

## 천체물리 맥락과 시각화 자료

논문은 우리은하 중심 분자대 3차원 관측 개요(`arXiv:2410.17334`), GPU 네이티브 SYCL SPH 프레임워크 Shamrock(`arXiv:2503.09713`), 조 단위 우주론 유체역학 시뮬레이션(`arXiv:2510.03557`)을 배경·비교 문헌으로 다룬다.[5][6][7] 공식 사이트 `pheasant-galaxy.org`에서는 프로젝트 해설과 시뮬레이션 시각화 영상을 볼 수 있다.[3]

## 미확인 사항

`arXiv:2612.04351v1`에는 2026 ACM 고든벨상 최종 후보 표기와 SC26 DOI(`10.1109/SC51908.2026.00007`)가 적혀 있지만, 최종 수상 여부, 제3자의 독립 성능 재현 결과, 5.4조 입자 원본 데이터셋의 전면 공개 일정은 인용 출처에서 확인되지 않았다.[1][2][3]

## 자주 묻는 질문

### PHEASANT 시뮬레이션은 기존 우리은하 모델보다 입자 수가 몇 배 많습니까?

최대 5.4조 입자(0.22 태양질량 분해능)로, 저자 보고 기준 기존 최첨단 우리은하 시뮬레이션보다 약 10,000배 많습니다. [1][2]

### 5.4조 입자와 초당 1,440억 입자는 각각 어느 슈퍼컴퓨터 기록입니까?

최대 입자 수 5.4조(초당 1,010억 입자)는 AMD GPU 37,908장을 사용한 미국 Frontier 기록입니다. 최고 처리량인 초당 1,440억 입자(4.8조 입자)는 Intel GPU 60,236장을 사용한 미국 Aurora 기록이며, 독일 JUPITER(NVIDIA GPU 20,736장)는 2.3조 입자·초당 1,350억 입자를 기록했습니다. [2]

### AI 대리 모델은 초신성 피드백 계산을 어떻게 가속합니까?

계산 비용이 큰 짧은 시간 스케일의 초신성 폭발 물리 계산을 매번 직접 적분하는 대신 학습된 대리 모델로 근사하는 ASURA-FDPS-ML 기법을 사용해, 2024년 연구에서 계산 비용을 약 75% 줄였습니다. [3][4]

### 아키텍처 비종속적(architecture-agnostic) 구현이란 무슨 뜻입니까?

하나의 GPU 제조사 소프트웨어에 묶이지 않고 SYCL, CUDA, HIP 정렬 라이브러리, x86·Arm CPU 최적화를 함께 구현해 Intel·AMD·NVIDIA GPU 기반 슈퍼컴퓨터에서 고르게 높은 성능을 낼 수 있다는 의미입니다. [2][3]

### 시각화 영상과 논문 원문은 어디서 볼 수 있습니까?

공식 프로젝트 사이트 pheasant-galaxy.org에서 소개와 시각화 영상을 볼 수 있으며, 전체 벤치마크 표와 방법론은 공개 arXiv 사전공개본 arXiv:2612.04351v1에 실려 있습니다. [2][3]

## 인용 문장

- arXiv:2612.04351v1 저자 보고 기준으로 Frontier(37,908 GPU) 5.4조 입자·초당 1,010억, Aurora(60,236 GPU) 4.8조 입자·초당 1,440억, JUPITER(20,736 GPU) 2.3조 입자·초당 1,350억을 달성했다. [2]
- Aurora의 FP32 중력 커널은 976 PFLOP/s를 기록했고 기존 후가쿠(초당 150억 입자) 대비 처리량이 약 10배 늘었다. [1][2]
- PHEASANT는 SYCL·CUDA·HIP 정렬 및 x86/Arm CPU 유체역학 구현으로 Intel·AMD·NVIDIA GPU 시스템을 모두 지원한다. [2][3]
- 기반 코드 ASURA-FDPS-ML의 AI 대리 모델은 2024년 사전공개 연구에서 초신성 피드백 계산 비용을 약 75% 줄였다. [4]

## 연표

- 2024-10: 초신성 피드백 대리 모델로 계산 비용을 약 75% 줄인 선행 연구 ASURA-FDPS-ML(arXiv:2410.23346)이 공개됐다. [4]
- 2025-03: GPU 기반 SYCL SPH 코드 Shamrock 사전공개본(arXiv:2503.09713)이 발표됐다. [6]
- 2025-10: 조 단위 입자 우주론 유체역학 비교 연구(arXiv:2510.03557)가 공개됐다. [7]
- 2026-12-02: RIKEN 주도 국제 연구팀이 Frontier 5.4조 입자·Aurora 초당 1,440억 입자 성과를 담은 arXiv:2612.04351v1을 공개했다. [1][2]

## 출처

1. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (arXiv:2612.04351). arXiv. 게시일 2026-12-02. https://arxiv.org/abs/2612.04351 (확인일 2026-12-26; tier 2: academic or news)
2. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (HTML v1). arXiv. 게시일 2026-12-02. https://arxiv.org/html/2612.04351v1 (확인일 2026-12-26; tier 2: academic or news)
3. PHEASANT: Building a Milky Way, Star by Star. PHEASANT Collaboration. https://pheasant-galaxy.org/ (확인일 2026-12-26; tier 3: official site)
4. ASURA-FDPS-ML: Star-by-star Galaxy Simulations Accelerated by Surrogate Modeling for Supernova Feedback (arXiv:2410.23346). arXiv. 게시일 2024-10. https://arxiv.org/abs/2410.23346 (확인일 2026-12-26; tier 2: academic or news)
5. 3-D CMZ I: Central Molecular Zone Overview (arXiv:2410.17334). arXiv. 게시일 2024-10. https://arxiv.org/abs/2410.17334 (확인일 2026-12-26; tier 2: academic or news)
6. The Shamrock code: I - Smoothed Particle Hydrodynamics on GPUs (arXiv:2503.09713). arXiv. 게시일 2025-03. https://arxiv.org/abs/2503.09713 (확인일 2026-12-26; tier 2: academic or news)
7. Cosmological Hydrodynamics at Exascale: A Trillion-Particle Leap in Capability (arXiv:2510.03557). arXiv. 게시일 2025-10. https://arxiv.org/abs/2510.03557 (확인일 2026-12-26; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "페전트 은하 시뮬레이션 (PHEASANT)." 버전 650294fb, 2026-12-26. https://mimirwiki.com/ko/wiki/pheasant-simulation
---

Canonical page: [https://mimirwiki.com/ko/wiki/pheasant-simulation](https://mimirwiki.com/ko/wiki/pheasant-simulation)
