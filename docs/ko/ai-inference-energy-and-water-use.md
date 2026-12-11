---
title: "AI 추론의 전력·물 사용량"
subtitle: "학습을 마친 AI 모델이 사용자 요청을 처리할 때 드는 전력과 물 소비량"
canonical_url: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use
language: ko
page_class: concept
revision_sha256: 6aac57b5513d41e09d9d02054237f81cefd1dca90f0981b248ed1cf7534c79e6
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use.md
  txt: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use.txt
  json: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use.json
  jsonld: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use
  ja: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use
  zh: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use
  es: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use
  de: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use
  fr: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use
  pt: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use
  ru: https://mimirwiki.com/ru/wiki/ai-inference-energy-and-water-use
  it: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use
  hi: https://mimirwiki.com/hi/wiki/ai-inference-energy-and-water-use
  ar: https://mimirwiki.com/ar/wiki/ai-inference-energy-and-water-use
---

> Canonical page: [https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use)

# AI 추론의 전력·물 사용량

> AI 추론의 전력·물 사용량은 학습이 끝난 AI 모델을 실행해 사용자 요청에 응답할 때 소비되는 전기와 물을 의미한다. OpenAI가 2026-12-09 표기 기술 보고서에서 2026년 7월 ChatGPT·Codex 요청의 0.1% 표본과 3개 클라우드 공급업체 시설 자료를 결합해 추정한 결과, 요청당 전력량은 중앙값 0.33Wh·평균 2.9Wh, 시설 직접 물 소비는 중앙값 0.002mL·평균 0.97mL, 발전 과정의 간접 물 소비(미국 자료 기준)는 중앙값 0.91mL·평균 11mL로 제시됐다. 분포가 비대칭이어서 중앙값과 평균은 다른 질문에 답하며, 기업 간 비교 시 산정 범위를 대조해야 한다.

AI 추론의 전력·물 사용량은 학습을 마친 AI가 사용자 입력을 받아 결과를 계산하는 추론(inference) 단계에 드는 전력량과 물 소비량을 뜻한다. 짧은 질의와 오래 실행하는 코딩 작업은 같은 요청 1건이어도 필요한 연산량이 크게 다르다.

**다른 이름:** AI 추론 에너지 사용량, AI inference energy and water use

## 핵심 정보

- **요청당 전력량 (OpenAI):** 중앙값 0.33Wh · 평균 2.9Wh (2026년 7월 추정) (기준 2026-12-09) [2]
- **요청당 직접 물 소비:** 중앙값 0.002mL · 평균 0.97mL (시설 자체) (기준 2026-12-09) [2]
- **요청당 간접 물 소비:** 중앙값 0.91mL · 평균 11mL (미국 발전 기준) (기준 2026-12-09) [2]
- **분석 표본 범위:** 2026년 7월 ChatGPT·Codex 요청 0.1% 표본 (기준 2026-12-09) [2]

## 기본 정보

- **분류:** AI 인프라·환경 지표 [1]
- **산정 단계:** 운영 중 모델 추론(inference) [2]
- **OpenAI 보고서 일자:** 2026-12-09 [2]
- **전력량 (중앙값 / 평균):** 요청당 0.33Wh / 2.9Wh (기준 2026-12-09) [2]
- **직접 물 소비 (중앙값 / 평균):** 요청당 0.002mL / 0.97mL (기준 2026-12-09) [2]
- **간접 물 소비 (중앙값 / 평균):** 요청당 0.91mL / 11mL (기준 2026-12-09) [2]
- **시설 자료 범위:** 3개 클라우드 공급업체 (OpenAI 추론 용량 1/4 이상) (기준 2026-12-09) [2]

## AI 추론의 전력·물 사용량 정의

AI 추론의 전력·물 사용량은 학습을 마친 AI 모델이 사용자 입력을 받아 결과를 계산하는 추론(inference) 단계에서 소모되는 전력량과 물 소비량을 뜻한다.[1][2] 같은 요청 1건이라도 짧은 질의와 오래 실행되는 코딩 작업은 요구하는 연산량이 크게 달라 소비 자원에도 큰 폭의 차이가 발생한다.[1][3]

데이터센터의 물 소비는 시설 내부 냉각 등에 쓰이는 직접 물 소비와 서버 가동 전력을 생산하는 과정에서 쓰이는 간접 물 소비로 나뉜다.[1][6] 미국 에너지부(DOE)의 연방 데이터센터 냉각수 가이드에 따르면 냉각 방식의 선택에 따라 시설의 직접 물 소비량이 크게 달라진다.[6]

## OpenAI의 2026년 7월 요청당 추정치

OpenAI는 2026-12-09로 표기된 기술 보고서와 설명문에서 2026년 7월 ChatGPT와 Codex의 요청당 전력·물 사용량 추정치를 공개했다.[1][2] 보고서 11쪽 표 1에 따르면 요청당 전력량은 중앙값 0.33Wh·평균 2.9Wh, 시설 자체의 직접 물 소비는 중앙값 0.002mL·평균 0.97mL로 산정됐다.[2]

전력 생산 과정에서 발생한 간접 물 소비는 미국 자료를 바탕으로 별도 추정했으며 중앙값 0.91mL·평균 11mL로 제시됐다.[2] 고연산 요청이 전체 평균을 끌어올리는 비대칭 분포를 보이기 때문에 중앙값과 평균은 서로 다른 질문에 답한다.[1][3]

## 산정 방식과 기업 간 비교 경계

OpenAI 연구진은 2026년 7월 요청의 0.1% 표본을 분석하고, OpenAI 추론 용량의 4분의 1 이상을 담당하는 3개 클라우드 공급업체의 시설 자료를 결합했다.[2] 이 수치는 운영 중 추론을 중심으로 계산한 결과이며 API 트래픽이나 장비 제조·시설 건설을 포함한 전체 생애주기 자료는 아니다. 보고서에서 사전학습 추정치는 별도로 처리된다.[2]

Watershed의 외부 방법론 해설과 Google 연구진이 2025년 8월 공개한 실서비스 추론 측정 연구(arXiv:2508.15734)는 업체별 통계를 단순 비교하기 어렵다는 점을 보여준다.[4][5] 기업 간 수치를 비교할 때는 요청 유형, 유휴 설비 포함 여부, 냉각 방식, 간접 물 소비 반영 여부 등 측정 경계와 단위를 함께 대조해야 한다.[4][5][6]

## 미확인 범위 및 해석상 유의점

2026-12-11 기준 공개 자료만으로는 회사 전체의 총 물·전력 소비량을 확인할 수 없으며, WIRED의 독립 보도 역시 총량 미공개 지점을 짚었다.[2][3]

또한 2026년 7월 ChatGPT·Codex 표본이 다른 기간이나 다른 AI 제품을 얼마나 대표하는지, 그리고 외부 연구자가 원자료를 바탕으로 동일 수치를 독립 재현할 수 있는지도 미확인 영역으로 남아 있다.[2][4]

## 자주 묻는 질문

### AI 추론 전력·물 사용량에서 중앙값과 평균 차이가 큰 이유는 무엇인가요?

대부분의 요청은 짧은 질의이지만 일부 코딩이나 고연산 작업이 훨씬 많은 자원을 소비하는 비대칭 분포를 이루기 때문입니다. 중앙값은 일반적인 단일 요청 수준을, 평균은 고연산 요청까지 포함한 전체 평균 부담을 보여줍니다. [1][2][3]

### 직접 물 소비와 간접 물 소비는 어떻게 다른가요?

직접 물 소비는 데이터센터 시설 자체에서 서버 냉각 등에 사용하는 물이며, 간접 물 소비는 데이터센터에 공급할 전기를 발전소에서 생산하는 과정에 드는 물입니다. [1][2][6]

### OpenAI의 2026년 12월 보고서 추정치에서 제외된 항목은 무엇인가요?

해당 요청당 추정치는 2026년 7월 ChatGPT·Codex의 운영 중 추론에 초점을 맞췄으며 API 트래픽, 장비 제조 및 시설 건설 등 전체 생애주기 항목은 포함하지 않습니다. 사전학습 추정치는 별도로 다룹니다. [2]

### 서로 다른 AI 기업의 추론 전력·물 수치를 바로 비교해도 되나요?

측정 경계를 먼저 맞춰야 합니다. 포함된 요청 유형, 유휴 설비 반영 여부, 데이터센터 냉각 방식, 발전 과정의 간접 물 소비 포함 여부에 따라 수치가 달라질 수 있습니다. [4][5][6]

## 인용 문장

- OpenAI의 2026-12-09 보고서 11쪽 표 1은 2026년 7월 ChatGPT·Codex의 요청당 전력량을 중앙값 0.33Wh, 평균 2.9Wh로 추정했다. [1][2]
- 같은 보고서는 요청당 시설 자체 물 소비를 중앙값 0.002mL·평균 0.97mL, 미국 자료 기반 발전 간접 물 소비를 중앙값 0.91mL·평균 11mL로 산정했다. [1][2]
- OpenAI 연구진은 2026년 7월 요청의 0.1% 표본과 OpenAI 추론 용량의 4분의 1 이상을 담당하는 3개 클라우드 공급업체의 시설 자료를 결합해 분석했다. [2]
- 해당 추정치는 운영 중 추론을 중심으로 계산됐으며 API 트래픽이나 장비 제조·시설 건설을 포함한 전체 생애주기 자료는 아니며 사전학습 추정치는 별도 처리된다. [2]
- 다른 기업의 AI 추론 전력·물 통계와 비교할 때는 요청 유형, 유휴 설비, 냉각 방식, 간접 물 소비 등 산정 범위를 함께 대조해야 한다. [4][5][6]

## 연표

- 2025-08-21: Google 연구진이 실서비스 AI 추론의 에너지·물 측정 방법과 범위를 다룬 논문(arXiv:2508.15734)을 공개했다. [5]
- 2026-12-09: OpenAI가 2026년 7월 ChatGPT·Codex 요청당 전력·물 사용량을 추정한 설명문과 기술 보고서를 공개했고, WIRED와 Watershed가 독립 보도 및 방법론 해설을 게재했다. [1][2][3][4]

## 출처

1. How much water and electricity does AI use?. OpenAI. 게시일 2026-12-09. https://openai.com/index/how-much-water-and-electricity-does-ai-use/ (확인일 2026-12-11; tier 3: official site)
2. Inference Water and Energy Use. OpenAI. 게시일 2026-12-09. https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf (확인일 2026-12-11; tier 3: official site)
3. OpenAI power users water and energy use report. WIRED. 게시일 2026-12-09. https://www.wired.com/story/openai-power-users-water-and-energy-use/ (확인일 2026-12-11; tier 2: academic or news)
4. Methodology analysis of OpenAI emissions and inference metrics. Watershed. 게시일 2026-12-09. https://watershed.com/blog/openai-emissions (확인일 2026-12-11; tier 2: academic or news)
5. Measuring the environmental impact of delivering AI at Google scale (arXiv:2508.15734). Google Researchers / arXiv. 게시일 2025-08-21. https://arxiv.org/abs/2508.15734 (확인일 2026-12-11; tier 2: academic or news)
6. Cooling Water Efficiency Opportunities for Federal Data Centers. U.S. Department of Energy. https://www.energy.gov/cmei/femp/cooling-water-efficiency-opportunities-federal-data-centers (확인일 2026-12-11; tier 1: government or public registry)

## 이 문서 인용하기

Mimirwiki. "AI 추론의 전력·물 사용량." 버전 6aac57b5, 2026-12-11. https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use
---

Canonical page: [https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use)
