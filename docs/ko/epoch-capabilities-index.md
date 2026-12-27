---
title: "에포크 역량 지수 (Epoch Capabilities Index, ECI)"
subtitle: "50개 이상의 AI 벤치마크를 단일 선형 척도로 묶어 모델 역량 변화를 추적하는 에포크 AI의 종합 지수"
canonical_url: https://mimirwiki.com/ko/wiki/epoch-capabilities-index
language: ko
page_class: concept
revision_sha256: d2ed3375e8debc34aee8185f4fbd0a35f15726f7023db3001cf4b4bc4d1c9a40
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/epoch-capabilities-index.md
  txt: https://mimirwiki.com/ko/wiki/epoch-capabilities-index.txt
  json: https://mimirwiki.com/ko/wiki/epoch-capabilities-index.json
  jsonld: https://mimirwiki.com/ko/wiki/epoch-capabilities-index.jsonld
translations:
  en: https://mimirwiki.com/wiki/epoch-capabilities-index
  ja: https://mimirwiki.com/ja/wiki/epoch-capabilities-index
  zh: https://mimirwiki.com/zh/wiki/epoch-capabilities-index
  es: https://mimirwiki.com/es/wiki/epoch-capabilities-index
  de: https://mimirwiki.com/de/wiki/epoch-capabilities-index
  fr: https://mimirwiki.com/fr/wiki/epoch-capabilities-index
  pt: https://mimirwiki.com/pt/wiki/epoch-capabilities-index
  ru: https://mimirwiki.com/ru/wiki/epoch-capabilities-index
  it: https://mimirwiki.com/it/wiki/epoch-capabilities-index
  hi: https://mimirwiki.com/hi/wiki/epoch-capabilities-index
  ar: https://mimirwiki.com/ar/wiki/epoch-capabilities-index
---

> Canonical page: [https://mimirwiki.com/ko/wiki/epoch-capabilities-index](https://mimirwiki.com/ko/wiki/epoch-capabilities-index)

# 에포크 역량 지수 (Epoch Capabilities Index, ECI)

> 에포크 AI가 0~1 범위의 50개 이상 벤치마크를 통계적으로 연결해 만든 에포크 역량 지수(ECI)는 Claude 3.5 Sonnet=130, GPT-5=150으로 기준점을 둔다. 절대값 자체에는 의미가 없고 같은 적합(fit) 버전 안의 상대 비교만 가능하며, 2026년 12월 21일 재적합(refit)처럼 데이터가 추가되면 기존 점수도 바뀔 수 있다. 에포크 AI의 2026년 12월 22일 분석에서 400억 파라미터 미만 오픈웨이트 모델의 최상위권은 프론티어 추세선보다 평균 11.2개월(90% 신뢰구간 9.8~12.2개월) 뒤처졌으며, 격차는 2024년 1월 6.3개월에서 2026년 12월 16.2개월로 벌어졌다. Muse Glimmer 1.5(30B)가 156.3점으로 이 구간 최고 기록을 세웠고, 추세가 유지될 경우 노트북급 오픈 모델이 2027년 중반(90% CI: 5~11월) Claude Fable 5 수준에 도달할 수 있다고 전망했다.

에포크 역량 지수(Epoch Capabilities Index, ECI)는 비영리 AI 연구기관 에포크 AI(Epoch AI)가 개발한 종합 역량 지표다. 50개가 넘는 서로 다른 인공지능 벤치마크 점수를 하나의 선형 척도로 결합해, 개별 시험이 포화 상태에 이른 뒤에도 장기간에 걸쳐 모델 성능을 비교할 수 있도록 설계되었다.

**다른 이름:** Epoch Capabilities Index (ECI), ECI, 에포크 AI ECI

## 핵심 정보

- **개발 기관:** 에포크 AI (비영리 연구기관) [5]
- **구성 벤치마크:** 0~1 척도 벤치마크 50개 이상 [1]
- **척도 기준점:** Claude 3.5 Sonnet = 130, GPT-5 = 150 [2]
- **40B 미만 오픈 모델 평균 격차:** 11.2개월 (90% CI: 9.8~12.2개월) (기준 2026-12-22) [4]
- **40B 미만 최고 기록:** Muse Glimmer 1.5 (30B), ECI 156.3 (기준 2026-12-22) [4]

## 기본 정보

- **정식 명칭:** Epoch Capabilities Index (ECI) [1]
- **제작 기관:** Epoch AI [1]
- **포함 벤치마크 수:** 50개 이상 (0~1 척도) [1]
- **기준점(앵커):** Claude 3.5 Sonnet = 130, GPT-5 = 150 [2]
- **최소 평가 요건:** 일반 4개 / 도메인 2개(정규화 5~95%) [3]
- **도메인 지수:** 수학, 소프트웨어 공학, 사이버 [7]
- **전체 최고점(2026-12):** GPT-Ada, ECI 177.4 (12월 21일 재적합) (기준 2026-12-22) [4]
- **40B 미만 최고점(2026-12):** Muse Glimmer 1.5 (30B), ECI 156.3 (기준 2026-12-22) [4]

## 개요와 개발 배경

**에포크 역량 지수(Epoch Capabilities Index, ECI)**는 인공지능 발전 추세와 규모 확장, 사회적 영향을 데이터로 연구하는 비영리 기관 **에포크 AI(Epoch AI)**가 만든 종합 지표다.[1][5] 개별 벤치마크가 만점에 가까워져 변별력을 잃더라도 장기간에 걸쳐 모델 성능을 비교할 수 있도록, 지능 검사와 비슷하게 여러 과제 전반의 폭넓은 기초 역량을 하나의 척도로 요약하는 데 목적을 둔다.[1][2]

방법론의 토대는 구글 딥마인드가 자금을 지원하고 AGI 안전·정렬(AGI Safety & Alignment) 팀 연구진과 공동 집필한 보고서 및 논문 *A Rosetta Stone for AI Benchmarks*에서 마련되었다.[1] 다만 에포크 AI는 ECI 자체가 에포크 AI가 모든 권리를 보유한 독립 산출물이라고 명시한다.[1] 코드 저장소와 모델별 점수·벤치마크 결과 CSV 데이터셋(2026년 12월 27일 갱신)은 에포크 AI 웹사이트에 공개되어 있다.[1][3]

## 산출 방법론과 점수 해석법

ECI는 0~1 범위로 채점되는 50개 이상의 벤치마크 결과를 한데 묶는다. 여러 벤치마크에 공통으로 평가된 모델들의 겹치는 결과를 바탕으로 각 시험의 상대적 난이도를 통계적으로 추정하고, 정보량이 큰 벤치마크에 더 높은 가중치를 부여한다.[1][2][7] 이 때문에 Elo 방식의 WebDev Arena 같은 순위 경쟁 평가는 일반 ECI 적합에서 제외된다.[7] 에포크 AI 기준에 따르면 모델이 일반 ECI에 포함되려면 최소 4개 벤치마크 결과가 필요하며, 도메인별 지수를 산출하려면 해당 분야에서 정규화 점수 5~95% 사이인 벤치마크 결과가 최소 2개 필요하다.[3]

원점수는 **Claude 3.5 Sonnet = 130**, **GPT-5 = 150**에 맞춰 재조정되며 Elo와 마찬가지로 상한선이 없다.[2][3] 점수를 읽을 때 유의할 원칙은 다음과 같다.

- **상대 비교 전용:** 에포크 AI는 ECI 절대값 자체는 의미가 없으며 모델 간 비교에만 의미가 있다고 밝힌다. 추세선의 기울기 역시 절대값보다 시간에 따른 상대 변화(가속·감속 여부)를 보는 용도다.[2]
- **선형 척도와 비선형 지표:** ECI 척도 자체는 선형적으로 설계되어(100→110과 140→150이 같은 단계), 다른 현실 지표까지 선형 관계인 것은 아니다. 출시 당시 ECI 5점 상승은 METR 시간 지평(time horizon) 약 2배 증가에 대응하는 것으로 나타났다.[2]
- **도메인별 ECI:** **수학**과 **소프트웨어 공학** 등 일반 도메인 지수는 일반 ECI 적합에서 얻은 난이도·기울기 매개변수를 재사용하고 모델 역량 매개변수만 다시 추정한다.[3][7] 반면 **Cyber ECI**는 일반 ECI에 없는 사이버 전용 벤치마크를 다수 포함해 별도로 구성되며 갱신 주기도 느리다.[3]

독립 벤치마크 집계 사이트 **evals.report**는 다른 평가표와 함께 ECI 점수를 게시한다. 이 스냅샷은 GPT-5.5 Pro를 159.3으로 표기해 2026년 12월 21일 재적합 수치인 163.0과 차이를 보이는데, 이는 재적합 버전에 따라 수치가 달라질 수 있음을 보여준다.[4][6]

## 2026년 12월 노트북급 오픈웨이트 격차 분석

2026년 12월 22일 에포크 AI 연구자 에이버리 옌(Avery Yen)은 48GB 맥북 프로에서 로컬 실행 가능한 **400억(40B) 파라미터 미만 오픈웨이트 모델**이 전체 프론티어 ECI 수준을 얼마나 늦게 따라잡는지 분석한 데이터 인사이트를 발표했다.[4] 2024년 1월 이후 이 구간의 최고 기록 모델들은 프론티어 추세선 수준에 도달하기까지 **평균 11.2개월**(90% 신뢰구간 9.8~12.2개월)이 걸렸다.[4]

| 지표 (2026년 12월 21일 재적합 기준) | 프론티어 모델 | 오픈웨이트 (<40B) | 비고 |
| --- | --- | --- | --- |
| **연간 ECI 상승 속도** | **연 17.2점** (90% CI: 16.6~17.8) | **약 연 13.5점** (90% CI: 10.9~14.9) | 40B 미만 기록 모델 수가 적어 불확실성 큼 [4] |
| **프론티어 추세선 대비 격차** | 기준선 | **6.3개월**(2024-01) → **16.2개월**(2026-12) | 평균 11.2개월 (90% CI: 9.8~12.2) [4] |
| **최고 ECI 기록 모델 (2026-12)** | **GPT-Ada**: 177.4 (2026-12-21) | **Muse Glimmer 1.5** (30B): **156.3** (2026-12-18) | 2026년 2월 Claude Opus 4.6·Gemini 3.1 Pro 부근 [4] |

2026년 12월 21일 시점의 개별 벤치마크 비교에서는 영역별 격차가 크게 갈렸다.[4]

- **에이전틱 코딩·STEM 추론:** **Terminal-Bench 4.1**, **FrontierCode 2.0**, **CritPt v2**에서는 소형 오픈 모델이 대략 **5~7개월** 뒤처졌다.[4] 다만 **FrontierCode 2.0**은 동시기 일부 프론티어 모델 점수가 없어 격차가 하한선이며, **CritPt v2**(Muse Glimmer 1.5가 62.0%로 Qwen4 35B-A3B 상회)는 12월 22일 기준 비교 가능한 동시기 프론티어 모델 공개 점수가 없었다.[4]
- **오프라인 사실 회상:** **SimpleQA Verified**에서는 격차가 약 **28개월**에 달해, 단순 추론 기법보다 파라미터 규모에 강하게 연동되는 특성을 보였다.[4]

2026년 1월 이후 40B 미만 최고 기록은 구글 딥마인드 **Gemma**(Gemma 4 31B IT, 145.9), 알리바바 **Qwen**(Qwen 3.8 27B, 150.7), Thinking Machines **Inkling Mini**(Inkling 2 Mini, 151.0), 메타 AI **Muse Glimmer**(Muse Glimmer 1.5, 156.3) 4개 계열만 차지했다.[4] 에포크 AI는 현재 추세와 48GB 노트북 사양 가정이 유지된다면 **2027년 중반**(90% 신뢰구간: **2027년 5~11월**)에 **Claude Fable 5**(ECI 163.6) 수준의 노트북급 오픈 모델이 등장할 수 있다고 추정했다.[4]

## 한계, 재적합 및 비교 시 주의사항

에포크 AI와 외부 기술 자료는 ECI 활용 시 다음 한계를 지적한다.[2][7]

- **재적합(refit)에 따른 점수 변동:** ECI는 모든 데이터를 묶어 난이도와 역량을 동시 추정하므로 새 벤치마크나 모델 데이터가 들어오면 자체 데이터가 그대로인 기존 모델 점수도 소폭 변한다.[7] 따라서 **2026년 12월 21일 재적합** 이후 수치를 재적합 이전 점수와 직접 비교해서는 안 되며, Claude 3.5 Sonnet(130)·GPT-5(150) 기준점도 추후 조정될 수 있다.[2][4]
- **특화 모델의 과소평가 가능성:** 특정 분야에 특화된 모델은 해당 도메인에서 뛰어나더라도 폭넓은 종합 점수에서는 낮게 나올 수 있다.[7]
- **선택 보고와 벤치마크 과적합:** 개발사가 유리한 점수만 공개하거나 특정 시험에 맞춰 튜닝할 여지가 있어, 에포크 AI가 자체 평가를 병행해 편향을 줄이지만 일부 과대추정 가능성은 남는다.[7]
- **전망 가정의 변동성:** 2027년 중반 Claude Fable 5 수준 도달 전망은 동일한 48GB급 하드웨어에서 40B 미만 모델이 계속 구동된다는 가정에 기대고 있어, 메모리 효율 개선이나 노트북 사양 변화에 따라 일정은 달라질 수 있다.[4]

## 자주 묻는 질문

### 에포크 역량 지수(ECI)는 무엇인가요?

비영리 연구기관 에포크 AI가 50개가 넘는 서로 다른 AI 벤치마크 점수를 하나의 선형 척도로 결합해, 개별 시험이 포화 상태가 되어도 모델 역량을 장기간 비교할 수 있도록 만든 종합 지표입니다. [1][2]

### ECI 점수의 기준점은 어떻게 되며 만점이 있나요?

Claude 3.5 Sonnet=130, GPT-5=150으로 재조정되어 있으며 Elo와 마찬가지로 만점(상한)이 없습니다. 절대값 자체에는 의미가 없고 같은 적합 버전 안에서 모델 간 차이를 비교하는 용도입니다. [2][3]

### 2026년 12월 21일 재적합 이전 점수와 이후 점수를 직접 비교할 수 있나요?

아니요. ECI는 모델 역량과 벤치마크 난이도를 함께 적합하므로 새 데이터가 반영되면 기존 모델 점수도 바뀝니다. 따라서 재적합 전후 수치는 직접 비교할 수 없습니다. [4][7]

### 에포크 AI 분석에서 노트북급 오픈웨이트 모델은 프론티어보다 얼마나 뒤처지나요?

2026년 12월 22일 분석(12월 21일 재적합 기준)에서 40B 미만 오픈웨이트 모델은 프론티어 추세선보다 평균 11.2개월(90% CI: 9.8~12.2개월) 늦었고, 격차는 2024년 1월 6.3개월에서 2026년 12월 16.2개월로 커졌습니다. 에이전틱 코딩·STEM은 약 5~7개월, 오프라인 사실 회상(SimpleQA Verified)은 약 28개월 격차였습니다. [4]

### 노트북급 오픈 모델이 Claude Fable 5 수준에 도달하는 시점은 언제로 전망되나요?

현재 추세와 48GB 노트북 사양 가정이 이어진다면 2027년 중반, 90% 신뢰구간으로는 2027년 5월~11월 사이에 도달할 수 있다고 에포크 AI는 전망했습니다. [4]

### ECI 데이터와 코드는 공개되어 있나요?

네. 에포크 AI는 모델별 ECI 점수와 벤치마크 결과를 CSV 파일로 제공하고, 공개 코드 저장소와 대화형 리더보드를 운영합니다. [1][3]

## 인용 문장

- 에포크 역량 지수(ECI)는 0~1 범위의 50개 이상 AI 벤치마크를 하나의 선형 척도로 결합한다. [1][7]
- ECI 방법론 논문 A Rosetta Stone for AI Benchmarks는 구글 딥마인드 자금 지원 및 연구진 협업으로 작성되었으나, ECI 자체는 에포크 AI의 독립 산출물이다. [1]
- ECI는 Claude 3.5 Sonnet=130, GPT-5=150을 기준점으로 삼으며 상한이 없다. 출시 당시 5점 상승은 METR 시간 지평 약 2배 증가에 대응했다. [2][3]
- 2026년 12월 21일 재적합 기준 40B 미만 오픈웨이트 모델의 프론티어 추세선 대비 평균 격차는 11.2개월(90% CI: 9.8~12.2개월)이며, 2024년 1월 6.3개월에서 2026년 12월 16.2개월로 벌어졌다. [4]
- 연간 ECI 상승 속도는 프론티어 모델 연 17.2점(90% CI: 16.6~17.8), 40B 미만 오픈웨이트 모델 약 연 13.5점(90% CI: 10.9~14.9)으로 추정되었다. [4]
- 메타 AI의 Muse Glimmer 1.5(30B, 2026년 12월 18일 출시)는 ECI 156.3으로 2026년 12월 22일 기준 40B 미만 오픈웨이트 최고 기록을 세웠다. [4]
- 소형 오픈 모델의 격차는 Terminal-Bench 4.1·FrontierCode 2.0·CritPt v2에서 약 5~7개월, SimpleQA Verified에서 약 28개월이었다. [4]
- 추세가 유지될 경우 에포크 AI는 노트북급 오픈 모델이 2027년 중반(90% CI: 2027년 5~11월) Claude Fable 5(ECI 163.6) 수준에 도달할 수 있다고 추정했다. [4]

## 연표

- 2024-01-25: 에포크 AI의 2026년 12월 격차 분석 시작 시점(프론티어 대비 40B 미만 추정 격차 6.3개월). [4]
- 2026-12-06: HoneyHive Engineering이 ECI의 데이터 요건과 한계를 정리한 기술 해설을 갱신했다. [7]
- 2026-12-18: 메타 AI가 Muse Glimmer 1.5(30B)를 출시하며 40B 미만 오픈웨이트 최고 ECI 156.3을 기록했다. [4]
- 2026-12-21: 12월 22일 격차 분석의 기준이 된 ECI 재적합이 수행되었으며 GPT-Ada가 177.4를 기록했다. [4]
- 2026-12-22: 에포크 AI가 40B 미만 오픈웨이트 모델의 평균 11.2개월 격차(6.3→16.2개월) 데이터 인사이트를 발표했다. [4]
- 2026-12-27: 에포크 AI 공개 ECI 모델 점수 및 벤치마크 결과 CSV가 2026년 12월 27일 자로 갱신되었다. [3]

## 출처

1. ECI documentation - Overview. Epoch AI. https://epoch.ai/data/eci-documentation (확인일 2026-12-27; tier 3: official site)
2. ECI documentation - FAQ. Epoch AI. https://epoch.ai/data/eci-documentation/faq (확인일 2026-12-27; tier 3: official site)
3. Epoch Capabilities Index. Epoch AI. https://epoch.ai/eci (확인일 2026-12-27; tier 3: official site)
4. Frontier AI performance arrives in laptop-sized open models approximately 11 months later. Epoch AI. 게시일 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (확인일 2026-12-27; tier 3: official site)
5. About us - Epoch AI. Epoch AI. https://epoch.ai/about (확인일 2026-12-27; tier 3: official site)
6. Epoch Capabilities Index leaderboard & model scores. evals.report. https://evals.report/benchmarks/epoch-eci?tab=scores (확인일 2026-12-27; tier 2: academic or news)
7. Epoch Capabilities Index (ECI) - Evaluate agents. HoneyHive Engineering. 게시일 2026-12-06. https://www.honeyhive.ai/learn/epoch-capabilities-index (확인일 2026-12-27; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "에포크 역량 지수 (Epoch Capabilities Index, ECI)." 버전 d2ed3375, 2026-12-27. https://mimirwiki.com/ko/wiki/epoch-capabilities-index
---

Canonical page: [https://mimirwiki.com/ko/wiki/epoch-capabilities-index](https://mimirwiki.com/ko/wiki/epoch-capabilities-index)
