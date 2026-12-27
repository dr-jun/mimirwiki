---
title: "인텔 GPU D270 (크레센트 아일랜드)"
subtitle: "350W 공랭식 PCIe 카드로 설계된 인텔의 Xe3P 기반 AI 추론 전용 데이터센터 GPU"
canonical_url: https://mimirwiki.com/ko/wiki/intel-gpu-d270
language: ko
page_class: entity
revision_sha256: af5ad10e25905115c1ae33fab080585b806fd5b76d208b7e9884455e83aaebc3
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/intel-gpu-d270.md
  txt: https://mimirwiki.com/ko/wiki/intel-gpu-d270.txt
  json: https://mimirwiki.com/ko/wiki/intel-gpu-d270.json
  jsonld: https://mimirwiki.com/ko/wiki/intel-gpu-d270.jsonld
translations:
  en: https://mimirwiki.com/wiki/intel-gpu-d270
  ja: https://mimirwiki.com/ja/wiki/intel-gpu-d270
  zh: https://mimirwiki.com/zh/wiki/intel-gpu-d270
  es: https://mimirwiki.com/es/wiki/intel-gpu-d270
  de: https://mimirwiki.com/de/wiki/intel-gpu-d270
  fr: https://mimirwiki.com/fr/wiki/intel-gpu-d270
  pt: https://mimirwiki.com/pt/wiki/intel-gpu-d270
  ru: https://mimirwiki.com/ru/wiki/intel-gpu-d270
  it: https://mimirwiki.com/it/wiki/intel-gpu-d270
  hi: https://mimirwiki.com/hi/wiki/intel-gpu-d270
  ar: https://mimirwiki.com/ar/wiki/intel-gpu-d270
---

> Canonical page: [https://mimirwiki.com/ko/wiki/intel-gpu-d270](https://mimirwiki.com/ko/wiki/intel-gpu-d270)

# 인텔 GPU D270 (크레센트 아일랜드)

> 인텔 GPU D270은 2025년 10월 14일 '크레센트 아일랜드'라는 코드명으로 공개된 뒤 2026년 10월 12일 OCP 글로벌 서밋에서 정식 명칭을 얻은 GPU D시리즈 대표 추론 카드다. 32개 Xe3P 코어(벡터·XMX 엔진 각 256개), 최대 1.3 PFLOPS FP8 연산, 350W 공랭식 PCIe 5.0 x16 설계를 갖췄다. 인텔 자체 카드는 160GB LPDDR5X이며 ODM 파트너사는 최대 480GB까지 만들 수 있다. 2026년 10월(하반기 목표) 고객 샘플링을 시작했고 광범위한 출시는 2027년으로 예상되나 가격은 공개되지 않았다. 인텔이 2026년 12월 12일 사전 생산품 1장으로 자체 진행한 초기 엔지니어링 측정(Qwen4-35B-A3B, MXFP4, TP1)에서는 vLLM과 SGLang 모두 평균 TPOT 8ms 미만에서 초당 약 1,000출력 토큰, 30ms 미만에서 2,000출력 토큰 이상을 기록했다.

인텔 GPU D270(코드명 크레센트 아일랜드, Crescent Island)은 인텔이 3D 그래픽 대신 인공지능 추론 작업에 맞춰 개발한 데이터센터용 그래픽처리장치(GPU)이다. Xe3P 마이크로아키텍처 기반 350W 공랭식 PCIe 5.0 x16 카드로, 인텔 자체 카드는 160GB LPDDR5X 메모리를 탑재하며 파트너·ODM 제품은 최대 480GB까지 구성된다.

**다른 이름:** Intel GPU D270, Crescent Island, 크레센트 아일랜드, 인텔 GPU D시리즈

## 핵심 정보

- **아키텍처:** 인텔 Xe3P (32코어: 벡터·XMX 엔진 각 256개) [4]
- **메모리 구성:** 인텔 카드 160GB LPDDR5X / ODM 파트너 최대 480GB [4]
- **폼팩터 / 소비전력:** 350W 공랭식 PCIe 5.0 x16 카드 [4]
- **샘플링 / 출시:** 2026년 10월 샘플링 시작(하반기 목표), 2027년 출시 예상 [4]
- **가격 / 독립 벤치마크:** 2026년 12월 기준 미공개 [4]

## 기본 정보

- **제품명:** 인텔 GPU D270 (GPU D시리즈) [4]
- **코드명:** 크레센트 아일랜드 (Crescent Island) [2]
- **제조사:** 인텔 (Intel Corporation) [2]
- **마이크로아키텍처:** Xe3P (추론 전용, 3D·RT·디스플레이 제거) [4]
- **연산 사양 (인텔 발표):** 32 Xe3P 코어, 32MB L2, FP8 최대 1.3 PFLOPS, FP4~FP64 [4]
- **메모리:** 160GB LPDDR5X (인텔 카드) / 최대 480GB (ODM·파트너) [4]
- **메모리 대역폭 (인텔 발표):** 1.5 TB/s [4]
- **전력 / 인터페이스:** 350W 공랭식 PCIe 5.0 x16 [4]
- **미디어 블록:** 인코더 4개 / 디코더 4개 [4]
- **고객 샘플링:** 2026년 10월 시작 (2026년 하반기 목표) [4]

## 발표 경과와 추론 전용 포지셔닝

인텔은 2025년 10월 14일 OCP 글로벌 서밋에서 코드명 '크레센트 아일랜드'를 공개하며 기존 공랭식 기업용 서버에 맞춰 전력과 비용을 최적화한 AI 추론 가속기로 소개했다.[2][5] 2026년 6월 컴퓨텍스 관련 보도는 350W 공랭식 PCIe 설계와 파트너사 최대 480GB LPDDR5X 구성을 전했고, 8월 핫 칩스 2026에서는 에이전트형 AI 추론을 겨냥한 와트당 토큰 효율, 대용량 메모리, 개방형 소프트웨어 스택이 설명됐다.[3][6]

2026년 10월 12일 OCP 글로벌 서밋에서 인텔은 이 제품군을 '인텔 GPU D시리즈(대표 모델 D270)'로 정식 명명하고 고객 샘플링 시작을 확인했다.[4] 광범위한 출시는 2027년으로 예상되지만 정확한 출시 시기와 가격은 공개되지 않았다.[4][6]

## 아키텍처와 공개된 하드웨어 사양

존 페디 리서치(Jon Peddie Research)가 정리한 인텔 공개 자료에 따르면 D270은 Xe3를 추론 중심으로 개량한 Xe3P의 첫 칩이다.[4] 레이 트레이싱, 3D 그래픽 유닛, 디스플레이 출력 회로를 제거하고 해당 다이 면적을 행렬·벡터 연산에 배정했다.[4]

| 항목 | 공개 수치 | 비고 |
| --- | --- | --- |
| 코어 | 32 Xe3P 코어 | 코어당 벡터·XMX 행렬 엔진 각 8개(총 각 256개)[4] |
| XMX 시스톨릭 깊이 | 16단계 | Xe3(4단계) 대비 확대[4] |
| 캐시 | 32MB 통합 L2 | 코어당 1MB 레지스터 파일·512KB L1[4] |
| 최대 FP8 연산 | 1.3 PFLOPS | FP4~FP64 자료형 지원[4][6] |
| 메모리 (인텔 카드) | 160GB LPDDR5X | ODM·파트너 제작 시 최대 480GB[4] |
| 메모리 대역폭 (인텔) | 1.5 TB/s | 인텔 공식 발표치[4] |
| 미디어 블록 | 인코더 4 / 디코더 4 | 멀티모달 파이프라인 영상 처리용[4] |
| 전력 / 폼팩터 | 350W 공랭식 | PCIe 5.0 x16 카드[4] |

인텔은 양자화와 워크로드 조건에 따라 카드 1장으로 최대 3,000억 매개변수 모델을, GPU 8장 서버로 1조 매개변수 초과 모델을 구동할 수 있다고 설명한다.[4]

## 개방형 소프트웨어 스택과 2026년 12월 인텔 초기 측정치

2026년 12월 23일 인텔은 D270에서 오픈소스 서빙 프레임워크인 vLLM과 SGLang을 지원하는 소프트웨어 준비 현황을 공개했다.[1] 함께 제시된 수치는 2026년 12월 12일 인텔이 사전 생산품 카드 1장(4장 장착 서버 중 1장, TP1)으로 자체 수행한 초기 엔지니어링 측정 결과다.[1] 테스트 시스템은 인텔 제온 6741P 프로세서(48코어, 768GB DDR5), Ubuntu 26.04.1, 160GiB LPDDR5X(163,828 MiB), GT0 2,500MHz 고정, 350W 전력 제한 환경이었다.[1]

Qwen4-35B-A3B 모델(MXFP4 양자화)을 대상으로 입력 8,192토큰·출력 1,024토큰(AIPerf neutral text 데이터셋), 다중 토큰 예측(MTP) 활성 조건에서 측정한 합산 출력 처리량은 다음과 같다.[1]

- **대화형 시나리오:** SGLang·vLLM 모두 평균 출력 토큰당 시간(TPOT) 8ms 미만에서 초당 약 1,000 출력 토큰에 근접했다.[1]
- **고처리량 시나리오:** SGLang·vLLM 모두 평균 TPOT 30ms 미만에서 초당 2,000 출력 토큰을 넘었다.[1]
- **MTP 채택률:** SGLang은 채택 길이 2.82(채택률 약 60.5%), vLLM은 2.60(채택률 약 53.3%)을 기록했다.[1]

인텔은 투기적 디코딩 성능이 워크로드와 채택 길이에 따라 달라지며, 해당 결과는 사전 생산품에서의 초기 엔지니어링 측정치라고 명시했다.[1]

## 미확인 사항과 한계

2026년 12월 27일 기준 인텔은 판매 가격, 2027년 정확한 일반 출시일, 파트너사 480GB 카드의 최종 양산 사양, 제3자 독립 벤치마크 결과를 공개하지 않았다.[1][4] 또한 12월 수치는 단일 양자화 모델과 사전 생산품 1장에 대한 인텔 자체 측정이므로, 다양한 모델과 다중 GPU 클러스터에서의 실제 서빙 성능은 확인되지 않았다.[1]

## 자주 묻는 질문

### 인텔 GPU D270과 크레센트 아일랜드는 어떤 관계인가요?

크레센트 아일랜드는 2025년 10월 14일 공개 당시의 코드명입니다. 인텔은 2026년 10월 12일 OCP 글로벌 서밋에서 이 제품군을 인텔 GPU D시리즈로 정식 명명하고 대표 모델을 D270으로 발표했습니다. [2][4]

### 인텔 GPU D270의 메모리 용량은 얼마인가요?

인텔 자체 카드는 160GB LPDDR5X 메모리를 탑재합니다. 생태계 및 ODM 파트너사가 최대 480GB LPDDR5X 구성을 제작할 수 있습니다. [4][6]

### 주요 하드웨어 사양과 소비전력은 어떻게 되나요?

인텔 공개 기준으로 32개 Xe3P 코어(벡터·XMX 엔진 각 256개), 32MB L2 캐시, 최대 1.3 PFLOPS FP8, 1.5 TB/s 대역폭, FP4~FP64 지원, 350W 공랭식 PCIe 5.0 x16 카드 설계이며 3D·레이 트레이싱·디스플레이 유닛은 제외됐습니다. [4][6]

### 출시 일정과 가격은 공개됐나요?

고객 샘플링은 2026년 10월(하반기 목표)에 시작됐으며 광범위한 출시는 2027년으로 예상됩니다. 가격과 정확한 출하일은 아직 발표되지 않았습니다. [4][6]

### 2026년 12월 인텔이 공개한 벤치마크의 조건과 수치는 무엇인가요?

2026년 12월 12일 사전 생산품 D270 1장(160GiB LPDDR5X, 350W, 제온 6741P 호스트)에서 Qwen4-35B-A3B(MXFP4, 입력 8,192·출력 1,024, MTP 활성, AIPerf neutral text, TP1)를 측정한 자체 초기 엔지니어링 결과입니다. SGLang·vLLM 모두 평균 TPOT 8ms 미만에서 초당 약 1,000 출력 토큰, 30ms 미만에서 2,000 출력 토큰 이상을 기록했습니다. [1]

## 인용 문장

- 인텔은 2025년 10월 14일 코드명 크레센트 아일랜드를 공개한 뒤 2026년 10월 12일 OCP 글로벌 서밋에서 인텔 GPU D270(D시리즈)으로 정식 명명했다. [2][4]
- D270의 메모리는 인텔 자체 카드 기준 160GB LPDDR5X이며 ODM 파트너사는 최대 480GB까지 구성할 수 있다. [4]
- 인텔 공개 사양 기준 32개 Xe3P 코어, FP8 최대 1.3 PFLOPS, 대역폭 1.5 TB/s를 갖춘 350W 공랭식 PCIe 5.0 x16 카드다. [4]
- 2026년 10월 고객 샘플링이 시작됐으나 가격과 독립 제3자 벤치마크는 공개되지 않았다. [4]
- 2026년 12월 12일 인텔 자체 사전 생산품 1장 초기 측정(Qwen4-35B-A3B, MXFP4, 8K/1K, MTP 활성, TP1)에서 SGLang과 vLLM 모두 평균 TPOT 8ms 미만 초당 약 1,000토큰, 30ms 미만 2,000토큰 이상을 기록했다. [1]

## 연표

- 2025-10-14: 인텔이 2025 OCP 글로벌 서밋에서 추론 특화 데이터센터 GPU 코드명 크레센트 아일랜드(Xe3P, 160GB LPDDR5X)를 공개한다. [2][5]
- 2026-06: 컴퓨텍스 2026 보도를 통해 350W 공랭식 PCIe 설계와 파트너 최대 480GB LPDDR5X 구성이 전해진다. [6]
- 2026-08-24: 인텔이 핫 칩스 2026에서 크레센트 아일랜드의 에이전트형 AI 추론 아키텍처를 발표한다. [3]
- 2026-10-12: OCP 글로벌 서밋에서 인텔 GPU D270(D시리즈) 명칭과 핵심 사양을 공개하고 고객 샘플링을 시작한다. [4]
- 2026-12-12: 인텔이 사전 생산품 D270 1장에서 SGLang·vLLM 기반 Qwen4-35B-A3B 초기 엔지니어링 측정을 수행한다. [1]
- 2026-12-23: 인텔이 12월 12일 측정치를 포함한 D270 소프트웨어 준비 현황을 발표한다. [1]

## 출처

1. Intel GPU D270: Software Ready for Evolving AI Models. Intel Newsroom. 게시일 2026-12-23. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html (확인일 2026-12-27; tier 3: official site)
2. Intel to Expand AI Accelerator Portfolio with New GPU (Crescent Island). Intel Newsroom. 게시일 2025-10-14. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/intel-to-expand-ai-accelerator-portfolio-with-new-gpu.html (확인일 2026-12-27; tier 3: official site)
3. Intel Crescent Island 160GB to 480GB LPDDR5X AI GPU at Hot Chips 2026. ServeTheHome. 게시일 2026-08-24. https://www.servethehome.com/intel-crescent-island-160gb-to-480gb-lpddr5x-ai-gpu-at-hot-chips-2026/ (확인일 2026-12-27; tier 2: academic or news)
4. Intel's D270 puts inference in ordinary racks. Jon Peddie Research. 게시일 2026-10-14. https://www.jonpeddie.com/news/intels-d270-puts-inference-in-ordinary-racks/ (확인일 2026-12-27; tier 2: academic or news)
5. Intel unveils Crescent Island, an inference-only GPU with Xe3P architecture and 160GB of memory. Tom's Hardware. 게시일 2025-10-14. https://www.tomshardware.com/pc-components/gpus/intel-unveils-crescent-island-an-inference-only-gpu-with-xe3p-architecture-and-160gb-of-memory (확인일 2026-12-27; tier 2: academic or news)
6. Intel Crescent Island data center GPU supports up to 480GB LPDDR5X with 350W air-cooled TDP. TechSpot. 게시일 2026-06-01. https://www.techspot.com/news/112608-intel-crescent-island-gpu-support-up-480gb-lpddr5x.html (확인일 2026-12-27; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "인텔 GPU D270 (크레센트 아일랜드)." 버전 af5ad10e, 2026-12-27. https://mimirwiki.com/ko/wiki/intel-gpu-d270
---

Canonical page: [https://mimirwiki.com/ko/wiki/intel-gpu-d270](https://mimirwiki.com/ko/wiki/intel-gpu-d270)
