---
title: "극자외선 노광 (EUV 리소그래피)"
subtitle: "13.5나노미터 빛으로 반도체 회로를 새기는 공정"
canonical_url: https://mimirwiki.com/ko/wiki/euv-lithography
language: ko
page_class: concept
revision_sha256: 40abc5e24e3622d893b454f9591f3bb5653d6bb10b9932176ec63ee7ccf127f0
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/ko/wiki/euv-lithography.md
  txt: https://mimirwiki.com/ko/wiki/euv-lithography.txt
  json: https://mimirwiki.com/ko/wiki/euv-lithography.json
  jsonld: https://mimirwiki.com/ko/wiki/euv-lithography.jsonld
translations:
  en: https://mimirwiki.com/wiki/euv-lithography
  ja: https://mimirwiki.com/ja/wiki/euv-lithography
  zh: https://mimirwiki.com/zh/wiki/euv-lithography
  es: https://mimirwiki.com/es/wiki/euv-lithography
  de: https://mimirwiki.com/de/wiki/euv-lithography
  fr: https://mimirwiki.com/fr/wiki/euv-lithography
  pt: https://mimirwiki.com/pt/wiki/euv-lithography
  ru: https://mimirwiki.com/ru/wiki/euv-lithography
  it: https://mimirwiki.com/it/wiki/euv-lithography
  hi: https://mimirwiki.com/hi/wiki/euv-lithography
  ar: https://mimirwiki.com/ar/wiki/euv-lithography
---

> Canonical page: [https://mimirwiki.com/ko/wiki/euv-lithography](https://mimirwiki.com/ko/wiki/euv-lithography)

# 극자외선 노광 (EUV 리소그래피)

> 극자외선 노광(EUV)은 13.5나노미터 빛으로 최신 반도체의 가장 복잡한 층을 새기는 공정이다. 장비는 ASML만 만들며, 톰스하드웨어에 따르면 한 대에 약 1억 8천만 달러, 새 방식인 High-NA 장비는 약 3억 8천만 달러다. 중국에는 팔린 적이 없다. 연구 단체 에포크 AI는 2026년 엔비디아 AI 칩을 만드는 데 세계 EUV 처리 능력의 5.8~8.9%가 쓰였다고 추정했다.

극자외선 노광(EUV, extreme ultraviolet lithography)은 파장이 13.5나노미터로 아주 짧은 빛으로 실리콘 웨이퍼에 회로를 새기는 반도체 제조 공정이다. 최신 AI 칩과 스마트폰 칩의 가장 가는 회로를 만드는 데 쓰인다. 이 빛은 공기에도 흡수되므로 장비 안을 진공으로 만들고, 렌즈 대신 거울을 쓴다. EUV 장비를 만드는 회사는 네덜란드의 ASML 한 곳이다.

**다른 이름:** EUV, EUVL, EUV lithography, High-NA EUV

## 핵심 정보

- **빛의 파장:** 13.5나노미터, 이전 장비가 쓰는 193나노미터 빛의 14분의 1 이하 [2]
- **제조사:** ASML 한 곳, 2025년 48대 출하 [7]
- **가격 (톰스하드웨어):** NXE:3800E 약 1억 8천만 달러, High-NA 장비 EXE:5200B 약 3억 8천만 달러 (기준 2026-05-01) [7]
- **새길 수 있는 크기:** 일반 EUV 13나노미터, High-NA EUV 8나노미터 [3]
- **엔비디아 AI 칩에 쓰인 몫 (에포크 AI 추정):** 2026년 세계 EUV 처리 능력의 5.8~8.9% (기준 2026-12-22) [1]

## 기본 정보

- **파장:** 13.5나노미터(nm) [2]
- **광원:** 주석 방울 레이저 플라스마 (초당 5만 번) [2]
- **광학 구조:** 진공, 다층 거울, 반사형 회로 원판(레티클) [3]
- **기존 EUV (NXE):** NA 0.33, 해상도 13나노미터 [3]
- **High-NA EUV (EXE):** NA 0.55, 해상도 8나노미터 [3]
- **제조사:** ASML 한 곳 [1]
- **2025년 출하량:** EUV 장비 48대 (톰스하드웨어) [7]
- **보도된 가격:** NXE:3800E 약 1억 8천만 달러, EXE:5200B 약 3억 8천만 달러 (기준 2026-05-01) [7]

## 극자외선 노광이 빛을 만들고 회로를 새기는 원리

[ASML](https://mimirwiki.com/ko/wiki/asml) 설명에 따르면 EUV 장비는 지름 약 25마이크로미터의 녹은 주석 방울을 초속 70미터로 쏘아 떨어뜨린다.[2] 먼저 약한 레이저로 방울을 납작하게 만든 뒤 강한 레이저로 증발시켜 13.5나노미터 빛을 내는 플라스마를 만드는데, 이 과정을 1초에 5만 번 되풀이한다.[2]

EUV 빛은 공기에도 흡수되므로 빛이 지나는 길을 모두 진공으로 만든다.[3] 렌즈 대신 여러 겹의 거울을 써서 반사형 회로 원판(레티클, reticle)의 그림을 4분의 1 크기로 줄여 웨이퍼에 비춘다.[3] 한 칩의 모든 층을 EUV로 만들지는 않는다. 가장 복잡한 층만 EUV로 새기고 나머지는 심자외선(DUV) 장비로 새긴다.[3]

## DUV, EUV, High-NA EUV 비교

파장이 짧을수록 더 가는 선을 새길 수 있다. 이전 방식인 심자외선(DUV) 장비 가운데 불화아르곤 레이저를 쓰는 장비의 빛은 193나노미터이고, EUV의 빛은 그 14분의 1보다 짧다.[2] 개구수(NA, numerical aperture)는 렌즈나 거울이 빛을 모으는 능력을 나타내는 값으로, 이 값이 클수록 더 가는 선을 새길 수 있다.[3][6]

| 방식 | 파장 | NA | 새길 수 있는 크기 | 대표 장비 |
| --- | --- | --- | --- | --- |
| DUV (불화아르곤) | 193나노미터 [2] | 1.35 (액침 NXT:2100i) [7] | 38나노미터 (ASML) [2] | TWINSCAN NXT:2100i [7] |
| EUV (일반) | 13.5나노미터 [2] | 0.33 [3] | 13나노미터 [3] | NXE:3800E [7] |
| High-NA EUV | 13.5나노미터 [2] | 0.55 [3] | 8나노미터 [3] | EXE:5200B [7] |

High-NA EUV에는 새로운 어려움도 있다. 반도체 전문지 Semiconductor Engineering에 따르면 초점이 맞는 높이의 범위가 좁아지고, 한 번에 새기는 면적이 한 방향으로 줄어 큰 설계는 두 번에 나눠 새긴 뒤 이어 붙여야 할 수 있다.[6]

## 극자외선 노광의 개발 역사

ASML의 역사 소개에 따르면 1980년대 중반 일본의 기노시타 히로오(Hiroo Kinoshita)가 첫 EUV 영상을 만들었고 1986년 학회에서 발표했다.[4] ASML은 1997년 개발을 시작해 2006년 첫 시제품을 벨기에 imec 연구소와 뉴욕주립대 올버니에 보냈다.[4]

2010년에는 양산 전 단계의 첫 장비 `NXE:3100`을 삼성 연구소에 출하했다. 고객이 EUV로 만든 제품을 내놓기까지는 9년이 더 걸렸다.[4] ASML은 17년 동안 60억 유로 넘게 투자했다고 밝혔다.[3]

## EUV 장비의 제조사, 가격, 쓰는 회사, 중국 판매 금지

EUV 장비를 만드는 회사는 네덜란드의 ASML 한 곳이다.[1][7] 톰스하드웨어(2026년 5월 1일)에 따르면 ASML은 2025년 EUV 장비 48대를 출하했고, 가격은 `NXE:3800E`가 약 1억 8천만 달러, High-NA 장비 `EXE:5200B`가 약 3억 8천만 달러이다.[7] TrendForce는 2025년 7월 17일 ASML이 첫 `EXE:5200` 출하를 확인했으며 인텔의 `14A` 공정 준비용으로 알려졌다고 보도했다.[9]

- **인텔:** `14A` 공정에 High-NA EUV를 쓸 계획이며 2027년 시험 생산이 목표다(톰스하드웨어).[7]
- **SK하이닉스:** 2025년 9월 이천 M16 공장에 상용 High-NA 장비를 설치했다(톰스하드웨어).[7]
- **[삼성전자](https://mimirwiki.com/ko/wiki/samsung-foundry):** 2025년 10월 첫 `EXE:5200B`를 받았다(톰스하드웨어).[7]
- **TSMC:** `A16`과 `A14` 공정에 High-NA EUV를 쓰지 않는다고 밝혔다(톰스하드웨어).[7]
- **imec:** 2026년 3월 18일 ASML `EXE:5200` 장비 반입을 발표했다.[5]

EUV 장비는 중국에 팔린 적이 없다. 톰스하드웨어에 따르면 중국 고객이 주문까지 했지만 미국의 압박으로 2019년부터 판매가 막혔다.[7] BBC 뉴스는 2026년 12월 미국 의회를 통과한 [수출통제현대화법](https://mimirwiki.com/ko/wiki/export-controls-modernization-act)이 법률이 되면 그보다 낮은 단계의 장비와 유지보수도 영향을 받을 수 있다고 보도했다.[8]

## 엔비디아 AI 칩의 세계 EUV 사용 비중 추정

에포크 AI(Epoch AI)는 2026년 12월 22일 [엔비디아](https://mimirwiki.com/ko/wiki/nvidia) AI 칩 생산이 세계 EUV 처리 능력에서 차지하는 몫을 모델로 추정한 결과를 공개했다.[1] 노광 1회는 실리콘 웨이퍼 한 장이 EUV 장비를 한 번 지나 회로 한 층을 새기는 것을 뜻한다.[1]

| 연도 | 엔비디아 AI 칩의 몫 (추정 범위) | 노광 횟수 (추정) |
| --- | --- | --- |
| 2023년 | 0.6~1.2% [1] | 73만 회 [1] |
| 2025년 | 4.1~6.6% [1] | 740만 회 [1] |
| 2026년 | 5.8~8.9% [1] | 1,260만 회 [1] |

에포크 AI에 따르면 늘어난 양의 약 60%는 칩에 붙는 [고대역폭 메모리(HBM)](https://mimirwiki.com/ko/wiki/hbm4e)에서 나왔다.[1] 2026년에 엔비디아 칩의 노광은 72%, 세계 EUV 처리 능력은 24~25% 늘어난 것으로 추정된다.[1] 칩이 팔리기 두 분기 전에 노광한다고 가정한 계산이어서, 2026년 2분기부터는 판매 전망이 일부 들어 있다.[1] 엔비디아와 공급사는 계산에 필요한 수치를 거의 공개하지 않는다.[1]

## 자주 묻는 질문

### EUV 노광이란 무엇인가요?

극자외선 노광(EUV)은 파장 13.5나노미터의 빛으로 실리콘 웨이퍼에 회로를 새기는 반도체 제조 공정입니다. 최신 반도체의 가장 복잡한 층에 쓰고, 나머지 층은 이전 방식인 심자외선(DUV) 장비로 새깁니다. [2][3]

### EUV 장비는 누가 만드나요?

네덜란드의 ASML 한 곳만 만듭니다. 톰스하드웨어에 따르면 ASML은 2025년에 EUV 장비 48대를 출하했습니다. [1][7]

### EUV 장비는 얼마인가요?

톰스하드웨어의 2026년 5월 보도에 따르면 NXE:3800E 한 대가 약 1억 8천만 달러, 새 방식인 High-NA 장비 EXE:5200B 한 대가 약 3억 8천만 달러입니다. [7]

### High-NA EUV는 무엇이 다른가요?

High-NA EUV는 같은 13.5나노미터 빛을 쓰지만 빛을 모으는 능력(개구수, NA)이 0.33에서 0.55로 큽니다. 그래서 일반 EUV가 13나노미터 크기까지 새기는 데 비해 8나노미터까지 새길 수 있습니다. 대신 한 번에 새기는 면적이 한 방향으로 줄어듭니다. [3][6]

### 중국은 EUV 장비를 살 수 있나요?

아니요. 톰스하드웨어에 따르면 EUV 장비는 중국에 팔린 적이 없고, 미국의 압박으로 2019년부터 판매가 막혀 있습니다. 2026년 12월 미국 의회를 통과한 수출통제현대화법이 법률이 되면 그보다 낮은 단계의 장비와 유지보수도 영향을 받을 수 있습니다. [7][8]

### 엔비디아 AI 칩은 EUV를 얼마나 쓰나요?

에포크 AI는 2026년 엔비디아 AI 칩을 만드는 데 세계 EUV 처리 능력의 5.8~8.9%가 쓰였다고 추정했습니다. 2023년에는 0.6~1.2%였습니다. 늘어난 양의 약 60%는 칩에 붙는 고대역폭 메모리(HBM)에서 나왔습니다. [1]

## 인용 문장

- 극자외선 노광(EUV)은 193나노미터 DUV보다 14배 넘게 짧은 13.5나노미터 빛으로 반도체 회로를 새기는 공정이다. [2]
- ASML에 따르면 EUV 장비는 진공 속에서 지름 약 25마이크로미터 주석 방울을 초속 70미터로 쏘고 두 번의 레이저를 맞혀 초당 5만 번 빛을 만든다. [2][3]
- ASML의 EUV 장비는 개구수(NA) 0.33인 NXE 계열(13나노미터)과 0.55인 High-NA EXE 계열(8나노미터)로 나뉜다. [3]
- ASML은 1997년 EUV 개발을 시작해 2006년 첫 시제품을, 2010년 양산 전 단계 장비 NXE:3100을 출하했다. [4]
- EUV 장비는 ASML만 만든다. 톰스하드웨어에 따르면 2025년에 48대를 출하했고, 한 대 가격은 NXE:3800E가 약 1억 8천만 달러, High-NA 장비 EXE:5200B가 약 3억 8천만 달러다. [1][7]
- 인텔은 14A 공정에 High-NA EUV를 쓸 계획이고, SK하이닉스와 삼성전자는 2025년에 High-NA 장비를 받았으며, TSMC는 A16과 A14 공정에 High-NA를 쓰지 않는다고 밝혔다. [7]
- 에포크 AI는 2026년 엔비디아 AI 칩을 만드는 데 세계 EUV 처리 능력의 5.8~8.9%가 쓰였다고 추정했으며, 2023년의 추정치는 0.6~1.2%다. [1]
- 톰스하드웨어에 따르면 EUV 장비는 중국에 팔린 적이 없고, 미국의 압박으로 2019년부터 판매가 막혀 있다. [7]

## 연표

- 1986: 기노시타 히로오가 첫 EUV 영상을 학회에서 발표한다. [4]
- 1997: ASML이 EUV 노광 장비 개발을 시작한다. [4]
- 2006: ASML이 첫 EUV 시제품을 벨기에 imec과 뉴욕주립대 올버니에 보낸다. [4]
- 2010: ASML이 첫 양산 전 단계 장비 NXE:3100을 삼성 연구소에 출하한다. [4]
- 2025-07-17: TrendForce가 ASML의 첫 High-NA EUV EXE:5200 출하 확인과 인텔 14A 준비 연관 보도를 전한다. [9]
- 2025-09: SK하이닉스가 이천 M16 공장에 상용 High-NA EUV 장비를 설치한다(톰스하드웨어). [7]
- 2025-10: 삼성전자가 첫 EXE:5200B High-NA EUV 장비를 받는다(톰스하드웨어). [7]
- 2026-03-18: imec이 ASML EXE:5200 High-NA EUV 장비 반입을 발표한다. [5]
- 2026-12-22: 에포크 AI가 2026년 엔비디아 AI 칩에 세계 EUV 처리 능력의 5.8~8.9%가 쓰였다고 추정한 결과를 공개한다. [1]

## 출처

1. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. 게시일 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (확인일 2026-12-28; tier 2: academic or news)
2. Light & lasers - Lithography principles. ASML. https://www.asml.com/en/technology/lithography-principles/light-and-lasers (확인일 2026-12-28; tier 3: official site)
3. EUV lithography systems - Products. ASML. https://www.asml.com/en/products/euv-lithography-systems (확인일 2026-12-28; tier 3: official site)
4. Making EUV: from lab to fab. ASML. 게시일 2022-03-30. https://www.asml.com/en/company/stories/2022/making-euv-lab-to-fab (확인일 2026-12-28; tier 3: official site)
5. Imec receives the world's most advanced High NA EUV system. imec. 게시일 2026-03-18. https://www.imec-int.com/en/press/imec-receives-worlds-most-advanced-high-na-euv-system (확인일 2026-12-28; tier 3: official site)
6. EUV: Extreme Ultraviolet Lithography. Semiconductor Engineering. https://semiengineering.com/knowledge_centers/manufacturing/lithography/euv/ (확인일 2026-12-28; tier 2: academic or news)
7. ASML's roadmap for chipmaking lithography tools examined - from DUV to Low-NA, High-NA, Hyper-NA, and beyond. Tom's Hardware. 게시일 2026-05-01. https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na (확인일 2026-12-28; tier 2: academic or news)
8. China warns of global economic chaos over US chip law. BBC News. 게시일 2026-12-25. https://www.bbc.co.uk/news/articles/c9x22ny8pjpno (확인일 2026-12-28; tier 2: academic or news)
9. [News] ASML Confirms First High-NA EUV EXE:5200 Shipment, Reportedly Prepping for Intel's 14A in 2027. TrendForce. 게시일 2025-07-17. https://www.trendforce.com/news/2025/07/17/news-asml-confirms-first-high-na-euv-exe5200-shipment-reportedly-prepping-for-intels-14a-in-2027/ (확인일 2026-12-28; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "극자외선 노광 (EUV 리소그래피)." 버전 40abc5e2, 2026-12-28. https://mimirwiki.com/ko/wiki/euv-lithography
---

Canonical page: [https://mimirwiki.com/ko/wiki/euv-lithography](https://mimirwiki.com/ko/wiki/euv-lithography)
