---
title: "SSD로 넓히는 GPU 메모리"
subtitle: "빠른 메모리가 모자랄 때 GPU가 SSD의 자료를 직접 읽게 하는 방법"
canonical_url: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
language: ko
page_class: concept
revision_sha256: 8bb6c54c69a561113c26e6585f80f107ba808d718613200d056745db27f4e736
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

> Canonical page: [https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory)

# SSD로 넓히는 GPU 메모리

> SSD로 넓히는 GPU 메모리는 AI 서버에서 GPU의 빠른 메모리(HBM)가 모자랄 때 SSD에 둔 자료를 GPU가 직접 읽게 하는 방법이다. HBM을 없애지는 않는다. 엔비디아 소프트웨어 SCADA는 GPU가 요청마다 CPU를 거치지 않고 512바이트씩 필요한 자료만 읽게 한다. 2026년 11월 키옥시아와 엔비디아는 SSD 144개, 약 1.1PB로 이 방법의 가능성을 보였다. 이 용도로 만든 키옥시아 SSD GP1은 일부 협력사가 시험하고 있고, 더 빠른 GP2의 평가용 제품은 2027년 말에 나올 예정이다. 상용화 일정은 발표되지 않았다.

SSD로 넓히는 GPU 메모리는 AI 서버에서 GPU의 빠른 메모리가 모자랄 때, SSD에 둔 자료를 GPU가 직접 읽게 하는 방법이다. 여기서 빠른 메모리는 GPU 바로 옆에 붙은 고대역폭 메모리(HBM)를 말한다. 이 방법은 HBM을 없애지 않고 GPU가 쓸 수 있는 자료의 범위를 넓힌다. 키옥시아와 엔비디아가 2026년 11월 SSD 144개, 약 1.1PB를 붙인 서버 랙으로 가능성을 보였다.

**다른 이름:** SSD-backed GPU memory, SSD-backed GPU Memory Expansion, SSD 기반 GPU 메모리 확장

## 핵심 정보

- **역할:** GPU가 읽을 수 있는 자료의 범위를 SSD로 넓힘. HBM은 그대로 씀 (기준 2026-12-28) [4]
- **엔비디아 소프트웨어:** SCADA (Scaled Accelerated Data Access), 512바이트 단위 읽기 (기준 2026-12-28) [2]
- **2026년 11월 시연 규모:** GB200 NVL72 랙에 키옥시아 XD8 7.68TB SSD 144개 (계산값 1,105.92TB, 약 1.1PB) (기준 2026-11-25) [2]
- **Storage-Next 참여사:** 저장 장치·플래시·컨트롤러 업체 40곳 이상 (기준 2026-08-19) [7]
- **전용 SSD 일정:** 키옥시아 GP1은 일부 협력사가 시험 중, GP2 평가용 제품은 2027년 말 (기준 2026-11-27) [4]

## 기본 정보

- **개념:** SSD로 넓히는 GPU 메모리 [2]
- **보완 대상 메모리:** 고대역폭 메모리(HBM) [2]
- **핵심 소프트웨어:** 엔비디아 SCADA (Scaled Accelerated Data Access) [2]
- **협력 사업:** 엔비디아 Storage-Next (2026년 8월 기준 40곳 이상 참여) (기준 2026-08-19) [7]
- **읽기 단위:** 512바이트 (일반 NVMe SSD의 4KB보다 세밀함) [6]
- **2026년 11월 시연 용량:** 7.68TB SSD 144개 (약 1.1PB, 계산값 1,105.92TB) (기준 2026-11-25) [2]
- **전용 SSD 예시:** 키옥시아 GP1(최대 1,000만 IOPS), GP2(1,800만 IOPS 초과) (기준 2026-11-27) [4]
- **상용화 단계:** 개념 검증과 일부 협력사 시험 단계. 상용화 일정 미발표 (기준 2026-12-28) [4]

## SSD로 넓히는 GPU 메모리의 뜻과 필요성

SSD로 넓히는 GPU 메모리는 AI가 쓰는 큰 자료를 SSD에 두고, GPU가 필요한 부분만 직접 읽게 하는 방법이다. GPU에 붙은 빠른 메모리인 **고대역폭 메모리(HBM)**의 용량이 모자라는 문제를 덜어 준다.[1][2] AI 서버는 계산 속도를 위해 [HBM4E](https://mimirwiki.com/ko/wiki/hbm4e) 같은 빠른 메모리를 쓰지만 용량이 제한적이고, 대용량 자료는 [3D 낸드 플래시](https://mimirwiki.com/ko/wiki/3d-nand-flash)로 만든 저장 장치에 담는다.[2][4]

AI 모델이 다루는 자료와 검색 대상이 빠르게 커지면서 HBM만으로는 작업을 나누고 자료를 메모리와 저장 장치 사이에서 되풀이해 옮겨야 하는 부담이 커졌다.[2][7] 트렌드포스는 닛케이를 인용해, SSD가 HBM의 역할 일부를 나누어 맡지만 HBM은 계속 필요하다고 전했다.[4]

## 작동 방식: 엔비디아 SCADA와 GPUDirect Storage 비교

기존 서버에서는 GPU가 저장 장치 자료를 읽을 때 중앙처리장치(CPU)와 운영체제의 파일 시스템, CPU 메모리를 거쳐야 했다.[7][8] [엔비디아](https://mimirwiki.com/ko/wiki/nvidia)는 이 경로를 줄이기 위해 기존 **GPUDirect Storage(GDS)**에 이어, 2026년 8월 FMS(Future of Memory and Storage) 행사에서 **SCADA(Scaled Accelerated Data Access)**를 정식으로 소개하고 `cuFile`을 오픈소스로 공개했다.[7][8]

| 구분 | GPUDirect Storage (GDS) | 엔비디아 SCADA | 출처 |
| --- | --- | --- | --- |
| 자료 이동 경로 | 저장 장치와 GPU 메모리 사이에 직접 경로를 만들어 CPU 임시 저장 공간을 거치지 않음 | GPU가 저장 장치 읽기를 직접 시작하고 관리해 요청마다 CPU와 파일 시스템을 거치지 않음 | [7][8] |
| 읽기 단위 | 일반 파일·블록 단위 입출력 | 필요한 조각만 가져오는 512바이트 미세 읽기 | [2][6][8] |
| 주된 목적 | 저장 장치 전송 시 대역폭 병목과 CPU 부담 감소 | GPU가 SSD 자료를 확장 메모리처럼 높은 임의 읽기 속도로 활용 | [2][7][8] |

일반 데이터센터 NVMe SSD는 보통 4킬로바이트 단위로 읽지만, 작은 조각을 수없이 찾는 AI 작업에서는 **512바이트**씩 읽는 편이 낫다. 필요 없는 자료를 옮기지 않아 부품 사이의 통로인 **PCIe**를 덜 쓰기 때문이다.[6][7] FMS 2026에서 마이크론은 SCADA로 PCIe 6.0 규격 마이크론 9650 SSD 44개와 브로드컴 스위치 3개를 엔비디아 H100 GPU 3개에 연결해, 서버 한 대에서 512바이트 읽기를 1초에 약 2억 3천만 번 처리했다. 1초에 처리하는 읽기와 쓰기 횟수를 **IOPS**라고 한다.[7]

## 2026년 11월 키옥시아와 엔비디아의 랙 규모 시연

키옥시아와 엔비디아는 2026년 11월 25일과 26일, 엔비디아 **GB200 NVL72** 랙(서버 18대에 Grace CPU 36개와 Blackwell GPU 72개를 묶은 시스템)에 키옥시아 XD8 시리즈 NVMe SSD와 SCADA 소프트웨어를 결합한 개념 검증 시연을 발표했다.[1][2][3]

| 항목 | 시연 구성 | 출처 |
| --- | --- | --- |
| 서버 플랫폼 | 엔비디아 GB200 NVL72 랙 (서버 18대, Blackwell GPU 72개) | [2][3] |
| SSD 구성 | 키옥시아 XD8 7.68TB E1.S NVMe SSD 144개 (서버당 8개) | [2] |
| 랙 전체 원시 용량 | 발표 기준 약 1.1PB (144개 × 7.68TB = 1,105.92TB, 계산값) | [2] |
| 서버당 원시 용량 | 발표문 표현 '거의 60TB' (8개 × 7.68TB = 61.44TB, 계산값) | [2] |
| 소프트웨어와 읽기 단위 | 엔비디아 SCADA 소프트웨어, 512바이트 읽기 | [2] |
| 제시한 규모 | 512바이트 벡터 2조 개를 지원할 수 있는 구조의 가능성 | [1][2] |

이 시연은 가능성을 보인 개념 검증(PoC)이며, 벡터 2조 개는 이 구조가 지원할 수 있다고 회사가 밝힌 규모다. 실제 검색 속도를 잰 결과는 발표에 없다.[1][2] 두 회사는 SCADA와 Storage-Next 구조의 기술적 가능성과 성능을 계속 평가하고 있다고 밝혔고, 트렌드포스도 GPU당 접근 용량·검색 지연 시간·처리량 수치와 상용화 일정은 공개되지 않았다고 전했다.[1][2][4]

## SSD로 넓히는 GPU 메모리가 쓰이는 AI 작업

이 방법은 자료가 매우 크고, 작은 조각을 여기저기서 자주 읽어야 하는 AI 작업에 쓰려고 개발되고 있다.[2][6][7]

- **벡터 데이터베이스**: 글이나 이미지의 뜻을 숫자의 배열인 **벡터(vector)**로 바꿔 저장해 두고 AI가 필요한 지식을 찾아 쓰는 데이터베이스로, 키옥시아와 엔비디아는 수조 개 규모 벡터 처리를 대표 용도로 꼽았다.[1][2][7]
- **그래프 신경망(GNN)**: 점과 선으로 이어진 관계 자료를 다루는 AI 모델로, 거대한 연결 데이터를 탐색할 때 넓은 메모리 공간이 필요하다.[1][2]
- **KV 캐시와 에이전트형 AI**: AI가 긴 대화를 이어갈 때 앞서 계산한 중간 결과를 기억해 두는 **KV 캐시(Key-Value cache)**가 문맥이 길어지고 여러 AI 에이전트가 동시에 움직이면서 HBM과 DRAM을 넘쳐, 엔비디아 CMX(Context Memory Storage)나 키옥시아 CM9 SSD 같은 고속 플래시 계층이 활용된다.[5][6][7]

## Storage-Next 협력 사업과 전용 SSD 일정

엔비디아는 GPU가 직접 읽는 AI 작업에 맞춘 SSD를 만들기 위해 **Storage-Next** 협력 사업을 운영하고 있으며, 2026년 8월 기준 DDN·키옥시아·마이크론 등 저장 장치·플래시 메모리·컨트롤러 업체 40곳 이상이 참여했다.[5][7] 키옥시아의 다른 데이터센터 SSD 개발 흐름은 [키옥시아 레오 SSD](https://mimirwiki.com/ko/wiki/kioxia-leo-ssd) 문서에서도 볼 수 있다.

- **키옥시아 GP 시리즈 발표 (2026년 3월 16일)**: 키옥시아는 저지연 플래시 메모리인 XL-FLASH를 써서 512바이트 단위 GPU 직접 읽기에 맞춘 GP 시리즈를 발표하며, 당시 기준으로 2026년 말까지 일부 고객에게 평가용 제품을 공급할 계획이라고 밝혔다.[5]
- **GP1 (2026년 8월)**: FMS 2026에서 공개된 GP1은 2세대 XL-FLASH와 PCIe 6.0을 쓰며 SSD 한 개가 1초에 최대 1,000만 번(1,000만 IOPS) 임의 읽기를 처리한다.[7] 트렌드포스에 따르면 2026년 11월 기준 GP1 시제품은 이미 일부 협력사에 보내 시험하고 있다.[4]
- **GP2 (2026년 11월 26일)**: 3세대 XL-FLASH를 쓴 GP2는 1초에 1,800만 번 넘게 읽어 GP1의 거의 두 배 수준이며, 일부 고객에게 평가용 제품을 주는 시기는 2027년 말로 예정돼 있다.[4]
- **2028년 목표**: 트렌드포스에 따르면 키옥시아는 PCIe 7.0, 3세대 XL-FLASH, 개선된 컨트롤러를 조합해 2028년 1초 1억 번(1억 IOPS) 읽는 차세대 GP 시리즈를 목표로 한다.[4]
- **KV 캐시용 CM9**: 키옥시아는 같은 3월 발표에서 KV 캐시·CMX 용도의 PCIe 5.0 SSD인 CM9(25.6TB, 하루 전체 용량 3회 쓰기 내구성)도 함께 공개하고 2026년 3분기 샘플 출하를 예고했다.[5][6]

## 자주 묻는 질문

### SSD로 넓히는 GPU 메모리란 무엇인가요?

AI 서버에서 GPU에 붙은 빠른 메모리(HBM)가 모자랄 때 SSD에 둔 자료를 GPU가 512바이트 같은 작은 단위로 직접 읽게 해 유효 메모리 공간을 넓히는 방법입니다. 거대한 벡터 데이터베이스, 그래프 신경망, AI 대화용 KV 캐시 처리에 쓰기 위해 개발되고 있습니다. [1][2][6]

### SSD로 넓히는 GPU 메모리가 HBM을 대체하나요?

대체하지 않습니다. 빠른 계산은 계속 GPU 옆의 HBM이 맡고, HBM에 다 담기 어려운 큰 자료를 SSD가 맡습니다. [2][4]

### 엔비디아 SCADA 소프트웨어란 무엇인가요?

엔비디아 SCADA(Scaled Accelerated Data Access)는 2026년 8월 FMS에서 정식 소개된 소프트웨어로, GPU가 CPU와 파일 시스템을 거치지 않고 NVMe SSD에 512바이트 단위의 읽기를 직접 요청하고 관리하게 해 줍니다. 약자는 같지만 산업 제어 시스템의 SCADA와는 다른 기술입니다. [2][7]

### 엔비디아 SCADA와 GPUDirect Storage는 무엇이 다른가요?

GPUDirect Storage는 저장 장치와 GPU 메모리 사이에 직접 경로를 만들어 CPU 메모리의 임시 저장 공간을 거치지 않게 하는 기술입니다. SCADA는 여기서 더 나아가 GPU가 스스로 512바이트 같은 작은 단위의 읽기를 직접 시작하고 관리해 요청마다 CPU와 파일 시스템을 거치지 않게 합니다. [7][8]

### 키옥시아와 엔비디아는 SSD 기반 GPU 메모리 시연에서 무엇을 보였나요?

2026년 11월 엔비디아 GB200 NVL72 랙(서버 18대)에 키옥시아 XD8 SSD 144개, 약 1.1PB를 붙이고 SCADA 소프트웨어로 읽는 시연을 발표했습니다. 512바이트 벡터 2조 개를 지원할 수 있는 구조라는 가능성을 보였습니다. 두 회사는 성능을 계속 평가하고 있다고 밝혔습니다. [1][2][4]

### GPU 직접 읽기 전용 SSD는 언제 나오나요?

키옥시아의 GP1 시제품(최대 1,000만 IOPS)은 2026년 11월 기준 이미 일부 협력사에 보내 시험 중이며, 1,800만 IOPS를 넘는 GP2의 평가용 제품은 2027년 말 일부 고객에게 공급될 예정입니다. 키옥시아는 2028년 1억 IOPS 제품을 목표로 하고 있으며 일반 상용 출시일은 아직 공개되지 않았습니다. [4][5][7]

## 인용 문장

- SSD로 넓히는 GPU 메모리는 AI 서버의 GPU가 NVMe SSD 자료를 512바이트 단위로 직접 읽어 HBM을 없애지 않으면서 유효 메모리 공간을 넓히는 방식이다. [2][4]
- 엔비디아는 2026년 8월 FMS 행사에서 GPU가 CPU와 파일 시스템을 거치지 않고 저장 장치 읽기를 직접 시작·관리하는 SCADA 소프트웨어를 정식으로 소개했다. [7]
- 2026년 11월 개념 검증에서 키옥시아와 엔비디아는 GB200 NVL72 랙(서버 18대)에 7.68TB XD8 SSD 144개(약 1.1PB, 계산값 1,105.92TB)를 달아 512바이트 벡터 2조 개를 지원할 가능성을 보였다. [1][2]
- FMS 2026에서 마이크론은 SCADA로 마이크론 9650 PCIe 6.0 SSD 44개와 엔비디아 H100 GPU 3개를 연결해 서버 한 대에서 512바이트 읽기를 초당 약 2억 3천만 번 처리했다. [7]
- 엔비디아의 Storage-Next 협력 사업에는 2026년 8월 기준 저장 장치·플래시·컨트롤러 업체 40곳 이상이 참여했다. [7]
- 키옥시아는 2026년 8월 최대 1,000만 IOPS의 PCIe 6.0 기반 GP1을, 2026년 11월 26일 1,800만 IOPS를 넘는 GP2(2027년 말 평가용 공급 예정)를 공개했다. [4][7]
- 트렌드포스에 따르면 키옥시아는 2028년 PCIe 7.0 기반 1억 IOPS 제품을 목표로 하며, 키옥시아-엔비디아 랙 시연은 지연 시간 수치와 상용화 일정이 공개되지 않은 기술 검증 단계다. [4]

## 연표

- 2026-03-16: 키옥시아가 엔비디아 Storage-Next에 맞춰 512바이트 GPU 직접 읽기용 GP 시리즈 SSD 개발을 발표하고 2026년 말 평가용 공급 계획을 밝혔다. [5]
- 2026-08: FMS 2026에서 엔비디아가 SCADA를 소개하고 Storage-Next 참여사가 40곳을 넘었으며, 키옥시아가 GP1을 공개하고 마이크론이 서버 한 대에서 초당 약 2억 3천만 회 512바이트 읽기를 시연했다. [7]
- 2026-11-25: 키옥시아와 엔비디아가 GB200 NVL72 랙에 XD8 SSD 144개(약 1.1PB)를 결합해 벡터 2조 개 지원 가능성을 보인 개념 검증을 발표했다. [1][2]
- 2026-11-26: 키옥시아가 1,800만 IOPS를 넘는 GP2 SSD를 공개하고 2027년 말 일부 고객에게 평가용 제품을 공급할 계획을 밝혔다. [4]

## 출처

1. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA Japan. 키옥시아. 게시일 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (확인일 2026-12-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA America. 키옥시아 아메리카. 게시일 2026-11-25. https://americas.kioxia.com/en-us/business/news/2026/ssd-20261125-1.html (확인일 2026-12-28; tier 3: official site)
3. GB200 NVL72 - NVIDIA. 엔비디아. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (확인일 2026-12-28; tier 3: official site)
4. [News] Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. 트렌드포스. 게시일 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (확인일 2026-12-28; tier 2: academic or news)
5. KIOXIA Announces New SSD Model Optimized for AI GPU-Initiated Workloads. 키옥시아 아메리카. 게시일 2026-03-16. https://americas.kioxia.com/en-us/business/news/2026/ssd-20260316-1.html (확인일 2026-12-28; tier 3: official site)
6. KIOXIA GP Series and CM9 Launched for the Era of Agentic AI Storage - ServeTheHome. 서브더홈. 게시일 2026-03-18. https://www.servethehome.com/kioxia-gp-series-and-cm9-launched-for-the-era-of-agentic-ai-storage/ (확인일 2026-12-28; tier 2: academic or news)
7. FMS 2026: AI Moving Boundaries Between Memory & Storage - NAND Research. 낸드 리서치. 게시일 2026-08-19. https://nand-research.com/fms-2026-ai-moving-boundaries-between-memory-storage/ (확인일 2026-12-28; tier 2: academic or news)
8. Overview Guide - GPUDirect Storage Overview Guide. 엔비디아. 게시일 2026-11-17. https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html (확인일 2026-12-28; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "SSD로 넓히는 GPU 메모리." 버전 8bb6c54c, 2026-12-28. https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
---

Canonical page: [https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory)
