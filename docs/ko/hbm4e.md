---
title: "HBM4E (7세대 고대역폭 메모리)"
subtitle: "AI 가속기에 데이터를 공급하는 적층형 D램"
canonical_url: https://mimirwiki.com/ko/wiki/hbm4e
language: ko
page_class: concept
revision_sha256: 00b860121a2059929dcd70619393f09f0786252244243956c901967877788e08
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/ko/wiki/hbm4e.md
  txt: https://mimirwiki.com/ko/wiki/hbm4e.txt
  json: https://mimirwiki.com/ko/wiki/hbm4e.json
  jsonld: https://mimirwiki.com/ko/wiki/hbm4e.jsonld
translations:
  en: https://mimirwiki.com/wiki/hbm4e
  ja: https://mimirwiki.com/ja/wiki/hbm4e
  zh: https://mimirwiki.com/zh/wiki/hbm4e
  es: https://mimirwiki.com/es/wiki/hbm4e
  de: https://mimirwiki.com/de/wiki/hbm4e
  fr: https://mimirwiki.com/fr/wiki/hbm4e
  pt: https://mimirwiki.com/pt/wiki/hbm4e
  ru: https://mimirwiki.com/ru/wiki/hbm4e
  it: https://mimirwiki.com/it/wiki/hbm4e
  hi: https://mimirwiki.com/hi/wiki/hbm4e
  ar: https://mimirwiki.com/ar/wiki/hbm4e
---

> Canonical page: [https://mimirwiki.com/ko/wiki/hbm4e](https://mimirwiki.com/ko/wiki/hbm4e)

# HBM4E (7세대 고대역폭 메모리)

> HBM4E는 AI 가속기에 쓰는 7세대 고대역폭 메모리다. 메모리 기술 회사 램버스(Rambus)의 비교에 따르면 핀당 16Gbps, 묶음 하나에 초당 약 4.1TB를 보내 HBM4 표준 속도의 두 배다. 삼성전자가 2026년 5월 29일 첫 견본을 출하했고, SK하이닉스는 12월 27일 8단 32GB 제품의 양산을 시작했다고 발표했다.

HBM4E는 D램 칩을 위로 쌓아 AI 가속기 바로 옆에 붙이는 고대역폭 메모리(HBM)의 7세대 제품으로, 앞 세대인 HBM4보다 데이터를 더 빠르게 보낸다. 묶음의 맨 아래에는 메모리와 가속기 사이의 데이터 이동을 맡는 베이스 다이(base die)가 있다. SK하이닉스, 삼성전자, 마이크론이 2027년부터 나올 AI 가속기에 맞춰 HBM4E를 개발하거나 만들고 있다.

**다른 이름:** High Bandwidth Memory 4E, 7th-generation HBM

## 핵심 정보

- **속도 (램버스 비교):** 핀당 16Gbps, 묶음당 초당 4,096GB [7]
- **첫 견본:** 삼성전자 12단 48GB, 2026년 5월 29일 (기준 2026-05-29) [5]
- **SK하이닉스 견본:** 12단 48GB, 2026년 6월 18일 (기준 2026-06-18) [2]
- **SK하이닉스 양산:** 8단 32GB, 2026년 12월 27일 발표 (기준 2026-12-27) [1]
- **앞 세대 표준:** HBM4, JEDEC 표준 JESD270-4A(2025년 12월) [6]

## 기본 정보

- **세대:** 7세대 HBM (HBM4 후속) [11]
- **구조:** 베이스 다이 위에 D램 칩을 쌓은 메모리 [1]
- **통로 폭:** 2,048비트 (HBM4와 같음) [7]
- **속도 (램버스 비교):** 핀당 16Gbps, 묶음당 초당 4,096GB [7]
- **발표된 용량:** 8단 32GB, 12단 48GB, 16단 64GB(계획) [5]
- **앞 세대 표준:** JEDEC JESD270-4A 버전 1.1 (2025년 12월) [6]
- **주요 제조사:** SK하이닉스, 삼성전자, 마이크론 [9]
- **최근 소식:** SK하이닉스 8단 32GB 제품 양산 시작 (2026-12-27) (기준 2026-12-27) [1]

## HBM4E의 작동 방식과 AI 칩에 필요한 이유

HBM4E는 앞선 고대역폭 메모리처럼 D램 칩을 위로 쌓고, 그 묶음을 프로세서 바로 옆에 붙인다.[6][7] 둘은 데이터 선 2,048개로 이루어진 넓은 통로로 이어져 한꺼번에 많은 데이터를 주고받는다.[7] AI 작업에서는 메모리가 데이터를 제때 보내지 못해 전체 작업이 느려지는 일이 많다. 그래서 AI 가속기에 이런 메모리를 쓴다.[7]

묶음의 맨 아래에 있는 베이스 다이는 쌓인 D램 칩과 바깥 시스템 사이의 데이터 이동을 맡는다.[1] 칩과 칩 사이는 회로를 보호하기 위해 채운다. SK하이닉스는 액체 보호재를 넣어 굳히는 방식을 쓰며, 이를 어드밴스드 MR-MUF라고 부른다.[1]

## HBM3E, HBM4, HBM4E 세대별 비교

메모리 제어 회로의 설계를 파는 램버스(Rambus)에 따르면 HBM4는 HBM3E보다 통로 폭을 두 배로 넓혔고, HBM4E는 HBM4 표준보다 핀당 속도를 두 배로 높였다.[7] 업계 표준 기구 JEDEC이 펴낸 HBM4 표준은 JESD270-4A(버전 1.1, 2025년 12월)다.[6]

| 세대 | 핀당 속도 | 통로 폭 | 묶음당 대역폭 |
| --- | --- | --- | --- |
| HBM3E | 9.6Gbps [7] | 1,024비트 [7] | 초당 1,229GB [7] |
| HBM4 | 8.0Gbps [7] | 2,048비트 [7] | 초당 2,048GB [7] |
| HBM4E | 16.0Gbps [7] | 2,048비트 [7] | 초당 4,096GB [7] |

Gbps는 1초에 보내는 기가비트 수다. 실제 제품의 속도는 이 기준과 다르다. 삼성전자는 자사 HBM4가 시험에서 11.7Gbps를 냈다고 밝혔다.[5]

## SK하이닉스, 삼성전자, 마이크론의 HBM4E 현황

2026년 12월 현재 SK하이닉스, 삼성전자, 마이크론이 HBM4E 제품이나 계획을 발표했다.[1][5][9]

| 회사 | 단수와 용량 | 회사가 밝힌 속도 | 베이스 다이 | 현재 단계 |
| --- | --- | --- | --- | --- |
| [SK하이닉스](https://mimirwiki.com/ko/wiki/sk-hynix) | 8단 32GB, 12단 48GB [1] | 핀당 16Gbps 이상(8단) [1] | 12나노 공정 [1] | 2026년 6월 12단 견본 출하, 12월 27일 8단 양산 시작 발표 [1][2] |
| [삼성전자](https://mimirwiki.com/ko/wiki/samsung-foundry) | 12단 48GB, 8단 32GB와 16단 64GB는 계획 [5] | 핀당 14Gbps, 최대 16Gbps, 묶음당 최대 초당 3.6TB [5] | 4나노 공정, 삼성 파운드리 제조 [5] | 2026년 5월 12단 견본 출하. 2027년 상반기 양산 계획이며 3월로 앞당겼다는 보도가 있음(SamMobile) [5][8] |
| [마이크론](https://mimirwiki.com/ko/wiki/micron-technology) | 발표 없음 | 발표 없음 | 고객 맞춤형은 TSMC가 제조할 예정 [10] | 2027년 양산 계획 [9] |

SK하이닉스와 삼성전자는 모두 10나노급 6세대(1c) 공정으로 D램 칩을 만든다.[1][5] 삼성전자는 12단 HBM4E의 에너지 효율이 HBM4보다 16%, 열 저항이 14% 이상 좋아졌다고 밝혔다.[5]

## SK하이닉스 8단 HBM4E 양산 발표

SK하이닉스는 2026년 12월 27일 HBM4E 개발을 마치고 8단 제품의 양산을 시작했다고 발표했다. 32기가비트 D램 칩 8개를 쌓아 용량이 32GB다.[1] 연합뉴스는 8단 HBM4E의 양산이 업계에서 처음이라고 보도했다.[11] SK하이닉스에 따르면 이 제품은 핀당 16Gbps 이상의 속도를 내고, HBM4보다 전력 효율이 20% 이상 좋다. 두 메모리 제품을 서로 비교한 값이다.[1]

SK하이닉스는 2026년 6월에 12단 48GB 견본을 먼저 출하했다.[2] 그런데도 8단을 먼저 양산한 이유는 고객의 수요가 옮겨 갔기 때문이라고 회사는 설명했다. AI 가속기를 더 많이 만들려면 HBM 묶음이 더 많이 필요하고, 그래서 8단 32GB 제품을 찾는 고객이 늘었다는 것이다.[1] 한겨레는 이번 물량이 고객사 검증용 성격이 짙다고 보도했다.[3] 대규모 공급은 고객사의 제품 출시 일정에 맞출 계획이다.[1]

## HBM4E가 쓰일 곳과 대량 공급 시점

HBM4E는 AI 모델을 학습시키고 실행하는 AI 가속기에 쓰인다. 코리아타임스는 2026년 6월, 2027년에 나올 [엔비디아](https://mimirwiki.com/ko/wiki/nvidia)의 베라 루빈 울트라(Vera Rubin Ultra)가 GPU 하나에 HBM4E 12개를 쓸 것으로 예상된다고 보도했다. 앞선 베라 루빈은 HBM4 8개를 쓴다.[4]

HBM이 늘면서 반도체 제조 장비의 수요도 달라졌다. 연구 단체 에포크 AI는 2026년 12월, 엔비디아 AI 칩을 만드는 데 쓰는 [극자외선(EUV) 노광](https://mimirwiki.com/ko/wiki/euv-lithography)이 2023년부터 2026년까지 늘어난 양의 약 60%가 HBM에서 나왔다고 추정했다.[12]

## 자주 묻는 질문

### HBM4E란 무엇인가요?

HBM4E는 7세대 고대역폭 메모리(HBM)입니다. D램 칩을 위로 쌓아 AI 가속기 바로 옆에 붙이는 메모리로, 앞 세대인 HBM4보다 데이터를 더 빠르게 보냅니다. [1][7][11]

### HBM4와 무엇이 다른가요?

HBM4E는 HBM4와 같은 2,048비트 통로로 데이터를 더 빠르게 보냅니다. 램버스의 비교에 따르면 HBM4E는 핀당 16Gbps, 묶음당 초당 4,096GB로 HBM4 표준 속도(8Gbps, 초당 2,048GB)의 두 배입니다. 실제 제품의 속도는 달라서, 삼성전자의 HBM4는 시험에서 11.7Gbps를 냈습니다. [5][7]

### 속도는 얼마나 되나요?

램버스의 비교에 따르면 핀당 16Gbps, 묶음당 초당 4,096GB입니다. SK하이닉스는 8단 제품이 핀당 16Gbps 이상을 낸다고 밝혔고, 삼성전자는 12단 견본이 14Gbps로 동작하며 최대 16Gbps까지 낼 수 있다고 밝혔습니다. [1][5][7]

### SK하이닉스는 언제 양산을 시작했나요?

SK하이닉스는 2026년 12월 27일 8단 32GB HBM4E의 양산을 시작했다고 발표했습니다. 연합뉴스는 8단 HBM4E의 양산이 업계에서 처음이라고 보도했습니다. 대규모 공급은 고객사의 제품 출시 일정에 맞출 계획입니다. [1][11]

### 왜 12단보다 8단을 먼저 양산하나요?

SK하이닉스는 고객 수요가 8단 32GB 제품으로 옮겨 갔기 때문이라고 설명했습니다. AI 가속기를 더 많이 만들려면 HBM 묶음이 더 많이 필요하다는 것입니다. 12단 48GB 견본은 2026년 6월에 먼저 출하했습니다. 한겨레는 이번 8단 물량이 고객사 검증용 성격이 짙다고 보도했습니다. [1][2][3]

### 삼성전자와 마이크론은 언제 양산하나요?

삼성전자는 2027년 상반기에 양산할 계획이었고, SamMobile은 2026년 12월 14일 한국 신문을 인용해 그 시점이 2027년 3월로 앞당겨졌다고 보도했습니다. 마이크론은 2027년에 양산할 계획이라고 트렌드포스가 전했습니다. [8][9]

## 인용 문장

- HBM4E는 베이스 다이 위에 D램 칩을 쌓아 AI 가속기 옆에 붙이는 고대역폭 메모리(HBM)의 7세대 제품이다. [1][11]
- 램버스의 비교에 따르면 HBM4E는 2,048비트 통로로 핀당 16Gbps, 묶음당 초당 4,096GB를 보내며, 이는 HBM4 표준 속도의 두 배다. [7]
- JEDEC의 앞 세대 HBM4 표준은 JESD270-4A 버전 1.1(2025년 12월)이다. [6]
- SK하이닉스는 2026년 12월 27일 8단 32GB HBM4E의 양산을 시작했다고 발표했고, 연합뉴스는 8단 HBM4E의 양산이 업계에서 처음이라고 보도했다. [1][11]
- SK하이닉스에 따르면 8단 HBM4E는 핀당 16Gbps 이상의 속도를 내고 HBM4보다 전력 효율이 20% 이상 좋다. [1]
- 삼성전자는 2026년 5월 29일 12단 48GB HBM4E 견본을 출하하기 시작했고, 속도가 핀당 14Gbps이며 최대 16Gbps까지 낼 수 있다고 밝혔다. [5]
- 마이크론은 2027년에 HBM4E를 양산할 계획이며, 고객 맞춤형 베이스 다이는 TSMC가 만들 예정이다. [9][10]
- 코리아타임스는 2026년 6월, 2027년에 나올 엔비디아 베라 루빈 울트라가 GPU 하나에 HBM4E 12개를 쓸 것으로 예상된다고 보도했다. [4]

## 연표

- 2024-12-20: 톰스하드웨어가 TSMC가 마이크론의 맞춤형 HBM4E 베이스 다이를 만들 것이라고 보도한다. [10]
- 2025-12-01: JEDEC이 HBM4 표준 JESD270-4A(버전 1.1, Dec 2025)를 공개한다. [6]
- 2026-05-29: 삼성전자가 12단 48GB HBM4E 견본을 고객사에 출하한다. [5]
- 2026-06-18: SK하이닉스가 12단 48GB HBM4E 견본을 고객사에 출하한다. [2]
- 2026-12-14: SamMobile이 삼성전자의 HBM4E 양산 시점이 2027년 3월로 앞당겨졌다고 보도한다. [8]
- 2026-12-27: SK하이닉스가 8단 32GB HBM4E의 양산 시작을 발표한다. [1][11]

## 출처

1. SK hynix Completes Development and Begins Mass Production of 'HBM4E'. SK hynix. 게시일 2026-12-27. https://news.skhynix.com/en/mass-production-hbm4e/ (확인일 2026-12-28; tier 3: official site)
2. SK hynix Ships Samples of 12-Layer Next-Gen 'HBM4E'. SK hynix. 게시일 2026-06-18. https://news.skhynix.com/en/sk-hynix-ships-samples-of-12-layer-next-gen-hbm4e-2/ (확인일 2026-12-28; tier 3: official site)
3. SK하이닉스, 차세대 메모리 'HBM4E' 8단 양산 개시. 한겨레. 게시일 2026-12-27. https://www.hani.co.kr/arti/economy/marketing/1293787.html (확인일 2026-12-28; tier 2: academic or news)
4. SK hynix ships 12-high HBM4E samples to customers. The Korea Times. 게시일 2026-06-18. https://www.koreatimes.co.kr/business/tech-science/20260618/sk-hynix-ships-12-high-hbm4e-samples-to-customers (확인일 2026-12-28; tier 2: academic or news)
5. Samsung Electronics Begins Shipment of Industry-First HBM4E Samples. Samsung Electronics. 게시일 2026-05-29. https://news.samsung.com/global/samsung-electronics-begins-shipment-of-industry-first-hbm4e-samples (확인일 2026-12-28; tier 3: official site)
6. High Bandwidth Memory (HBM4) DRAM. JEDEC. 게시일 2025-12-01. https://www.jedec.org/standards-documents/docs/jesd270-4a (확인일 2026-12-28; tier 2: academic or news)
7. High Bandwidth Memory (HBM): Everything You Need to Know. Rambus. 게시일 2026-03-04. https://www.rambus.com/blogs/hbm3-everything-you-need-to-know/ (확인일 2026-12-28; tier 3: official site)
8. Samsung could become the world's first company to mass-produce HBM4E chips. SamMobile. 게시일 2026-12-14. https://www.sammobile.com/news/samsung-become-world-first-company-make-hbm4e-chips/ (확인일 2026-12-28; tier 2: academic or news)
9. [News] Samsung Starts Shipping Industry-First HBM4E Samples 3 Months After HBM4 Ramp; Performance Up 20%+. TrendForce. 게시일 2026-05-29. https://www.trendforce.com/news/2026/05/29/news-samsung-starts-shipping-industry-first-hbm4e-samples-three-months-after-hbm4-mass-production-performance-up-over-20/ (확인일 2026-12-28; tier 2: academic or news)
10. Micron's HBM4E heralds a new era of customized memory for AI GPUs and beyond. Tom's Hardware. 게시일 2024-12-20. https://www.tomshardware.com/pc-components/gpus/microns-hbm4e-heralds-a-new-era-of-customized-memory-for-ai-gpus-and-beyond (확인일 2026-12-28; tier 2: academic or news)
11. SK하이닉스, 7세대 HBM4E 개발 완료…세계 최초 8단 양산 개시(종합). 연합뉴스. 게시일 2026-12-27. https://www.yna.co.kr/view/AKR20261227012800003 (확인일 2026-12-28; tier 2: academic or news)
12. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. 게시일 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (확인일 2026-12-28; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "HBM4E (7세대 고대역폭 메모리)." 버전 00b86012, 2026-12-28. https://mimirwiki.com/ko/wiki/hbm4e
---

Canonical page: [https://mimirwiki.com/ko/wiki/hbm4e](https://mimirwiki.com/ko/wiki/hbm4e)
