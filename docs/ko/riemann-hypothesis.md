---
title: "리만 가설"
subtitle: "2026년 11월 AI로 증명된 소수의 분포에 관한 수학 문제"
canonical_url: https://mimirwiki.com/ko/wiki/riemann-hypothesis
language: ko
page_class: concept
revision_sha256: 8438ff8949812aae76269bcba95976b02be5564dedc8ca749e006785196b55cd
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/ko/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/ko/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/ko/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/ko/wiki/riemann-hypothesis.jsonld
translations:
  en: https://mimirwiki.com/wiki/riemann-hypothesis
  ja: https://mimirwiki.com/ja/wiki/riemann-hypothesis
  zh: https://mimirwiki.com/zh/wiki/riemann-hypothesis
  es: https://mimirwiki.com/es/wiki/riemann-hypothesis
  de: https://mimirwiki.com/de/wiki/riemann-hypothesis
  fr: https://mimirwiki.com/fr/wiki/riemann-hypothesis
  pt: https://mimirwiki.com/pt/wiki/riemann-hypothesis
  ru: https://mimirwiki.com/ru/wiki/riemann-hypothesis
  it: https://mimirwiki.com/it/wiki/riemann-hypothesis
  hi: https://mimirwiki.com/hi/wiki/riemann-hypothesis
  ar: https://mimirwiki.com/ar/wiki/riemann-hypothesis
---

> Canonical page: [https://mimirwiki.com/ko/wiki/riemann-hypothesis](https://mimirwiki.com/ko/wiki/riemann-hypothesis)

# 리만 가설

> 리만 가설은 소수가 얼마나 고르게 퍼져 있는지를 다룬 1859년의 수학 추측이다. 2026년 11월 20일 앤트로픽의 수학자 레벤트 알푀게가 AI 모델 클로드와 함께 만든 증명을 공개했다. 11월 21일 린(Lean) 재단과 매스립(Mathlib) 측이 명제와 증명이 모두 맞다고 확인했고, MIT의 앤드루 서덜랜드도 따로 검사해 통과시켰다. 학술지 게재와 클레이 연구소의 상금 결정은 아직 없다. 11월 25일에는 약 7만 6천 줄로 줄인 증명이 나왔고, 12월에는 수학자들이 원리를 풀어 설명하기 시작했다.

리만 가설은 소수(2, 3, 5, 7처럼 1과 자신으로만 나누어지는 수)가 얼마나 고르게 퍼져 있는지에 대한 1859년의 수학 추측이다. 클레이 수학연구소는 2000년 이 문제를 상금 100만 달러가 걸린 7대 밀레니엄 문제 가운데 하나로 선정했다. 2026년 11월 수학자 레벤트 알푀게가 AI 모델 클로드와 함께 만든 컴퓨터 검증 증명을 공개했다. 수학자들은 이 증명을 사람이 읽고 이해할 수 있는 글로 풀어내는 작업을 진행하고 있다.

**다른 이름:** Riemann hypothesis, 일반화 리만 가설, 밀레니엄 문제

## 핵심 정보

- **제안자:** 베른하르트 리만 (1859년) [1]
- **밀레니엄 상금:** 100만 달러 (클레이 수학연구소, 2000년) [3]
- **AI 협업 증명 공개:** 2026년 11월 20일 (레벤트 알푀게·클로드) [4]
- **컴퓨터 검증 완료:** 2026년 11월 21일 (린 재단·매스립·MIT) (기준 2026-12-29) [4]
- **줄인 증명 분량:** 약 7만 6천 줄 (처음 약 1,700만 줄에서 축소) (기준 2026-12-29) [5]
- **상금 수여 여부:** 미수여 (학술지 게재 후 2년 경과 필요) (기준 2026-12-29) [2]

## 기본 정보

- **분야:** 수학 (정수론) [1]
- **처음 제안:** 1859년 베른하르트 리만 [1]
- **선정 목록:** 클레이 밀레니엄 문제 (상금 100만 달러, 2000년) [3]
- **2026년 증명 공개:** 레벤트 알푀게와 클로드 (앤트로픽) [4]
- **증명 공개일:** 2026년 11월 20일 [6]
- **처음 린 코드 분량:** 17,374,215줄 (파일 175,187개) [6]
- **줄인 증명 분량:** 약 7만 6천 줄 (루크 서노, 2026-11-25) [5]
- **컴퓨터 검증 기관:** 린 재단, 매스립 이니셔티브, 앤드루 서덜랜드(MIT) [4]
- **독립 검사 프로그램:** 린 커널, nanoda, con-leche, con-ron, lean4lean [6]
- **학술지 게재:** 아직 없음 (기준 2026-12-29) [2]
- **상금 수여:** 아직 없음 (기준 2026-12-29) [3]

## 리만 가설의 뜻을 쉽게 풀면

리만 가설은 소수(2, 3, 5, 7처럼 1과 자기 자신으로만 나누어지는 수)가 수직선 위에 얼마나 고르게 놓여 있는지 묻는 문제다.[1][4] 수가 커질수록 소수는 점점 드물어지며 단순한 규칙으로 반복되지 않는다.[1] 이미 증명된 소수 정리는 어떤 수까지 소수가 평균 몇 개쯤 나오는지 알려 준다.[1] 리만 가설은 실제 소수 개수가 그 평균에서 얼마나 벗어날 수 있는지를 말해 준다.[1] 사이언티픽 아메리칸은 아무리 큰 수까지 세어도 소수가 갑자기 한곳에 뭉쳐 나오는 일이 없다는 뜻이라고 풀어 설명했다.[5]

독일 수학자 베른하르트 리만은 1859년 소수의 분포와 밀접한 제타 함수라는 수학 도구를 써서 이 추측을 내놓았다.[1][8] 수학 표현으로 옮기면 제타 함수의 뻔하지 않은 0이 모두 실수부가 1/2인 세로 직선 위에 놓인다는 뜻이다.[1] 증명이 나오기 전에도 수학자들은 컴퓨터로 처음 10조 개의 0을 계산해 모두 그 직선 위에 있음을 확인했다.[1]

## 2026년 11월 AI와 함께 나온 리만 가설 증명

2026년 11월 20일 앤트로픽의 수학자 레벤트 알푀게는 AI 모델 클로드와 함께 만든 리만 가설 증명을 공개했다.[4][10] 이 증명에는 소수와 관련된 더 넓은 함수에 적용되는 일반화 리만 가설도 함께 들어 있다.[6][8] 알푀게는 일반 논문 대신 4쪽짜리 안내 글과 린(Lean, 컴퓨터가 수학 논리를 한 줄씩 검사하는 언어) 코드 1,700만여 줄을 올렸다.[5][6][8] AI로 영어 풀이를 써 보니 25만 쪽을 넘어 사람이 읽을 수 없었기 때문에 컴퓨터 검증 코드를 먼저 공개했다고 밝혔다.[8]

리만 가설이 나온 뒤의 주요 경과는 아래 표와 같다.[1][3][4][5][6]

| 날짜 | 일 |
| --- | --- |
| 1859 | 베른하르트 리만이 추측을 발표 |
| 2000 | 클레이 수학연구소가 상금 100만 달러의 밀레니엄 문제로 선정 |
| 2026-11-20 | 알푀게가 약 1,700만 줄의 린 코드로 증명을 공개 |
| 2026-11-21 | 린 재단과 매스립이 명제와 증명이 맞다고 발표 |
| 2026-11-25 | 앤트로픽의 루크 서노가 약 7만 6천 줄로 줄인 증명을 공개 |
| 2026-12-23 | 클레이 연구소가 역사적으로 매우 중요한 순간이라는 성명을 냄 |

처음 공개된 지 닷새 뒤인 11월 25일 앤트로픽의 다른 직원 루크 서노가 증명을 약 7만 6천 줄로 줄여 공개했다.[5][11] 서덜랜드는 이 짧은 증명도 따로 검사해 통과시켰다.[11] 사이언티픽 아메리칸은 7만 6천 줄이면 사람이 쓴 큰 린 증명에서도 흔한 분량이라 전문가가 살피기 훨씬 쉬워졌다고 전했다.[5]

## 컴퓨터가 확인한 리만 가설 증명의 검증 결과

컴퓨터 검증은 린 코드의 논리 단계가 모두 맞고, 그 결론이 실제 리만 가설과 같은지 확인하는 절차다.[4][6] 2026년 11월 21일 린 재단(Lean FRO)과 매스립(Mathlib, 린의 표준 수학 공식 모음) 이니셔티브는 공동 성명을 발표했다.[4][9] 두 단체는 리만 가설의 명제와 증명이 모두 맞다고 공식 확인했다.[4][9]

MIT의 수학자 앤드루 서덜랜드도 인터넷을 끊은 별도 컴퓨터에서 파일 175,187개를 처음부터 다시 검사했다.[6] 서덜랜드는 사이언티픽 아메리칸에 컴퓨터 검사에서 무언가 잘못됐을 가능성은 거의 0이라고 말했다.[4] 서덜랜드가 공개한 검증 결과의 핵심은 세 가지다.[6] - 원래 문제와 일치: 비교 프로그램으로 확인한 결과, 기호 뜻을 바꾸지 않고 매스립의 공식 리만 가설 정의를 그대로 증명했다.[4][6] - 표준 공리만 사용: 다섯 개의 핵심 결론이 린의 기본 논리 규칙(표준 공리) 세 개만 썼다.[6] - 독립 검사기 통과: 서로 다른 팀이 만든 검사 프로그램(nanoda, con-leche, con-ron, lean4lean)이 모두 증명을 통과시켰다.[6]

## 리만 가설 증명에서 사람이 아직 확인해야 할 것

컴퓨터가 단계별 논리를 확인했어도 사람이 전체 원리를 이해하고 글로 된 증명을 쓰는 일은 남아 있다.[3][8] 수학자 대니얼 리트는 린 증명이 맞을 가능성은 매우 높지만 아직 이해한 사람은 없다고 정리했다.[8] 다만 수학자들은 온라인으로 힘을 모아 줄어든 증명의 구조를 빠르게 풀고 있다.[5]

2026년 12월 8일 사이언티픽 아메리칸 보도에 따르면 수학자들은 이미 증명의 큰 줄기를 그려 냈다.[5] 서덜랜드는 사람이 도저히 이해할 수 없는 외계 수학 같은 증명은 아니라고 말했다.[5] 덴마크 오르후스대의 폴 넬슨은 지난 60년 동안 사람이 쌓아 온 정수론을 모두 끌어다 쓴 증명이라고 평가했다.[5] 12월 1일 아카이브(arXiv)에 올라온 레오니다스 아스키아나키스의 논문도 증명의 58단계를 살펴 모든 단계가 기존 수학 기법을 하나 이상 쓴다고 분석했다.[7]

알푀게와 클로드 가운데 누구의 공이 더 큰지도 아직 단정할 수 없다.[5] 프린스턴대의 윌 사윈은 알푀게가 AI와 나눈 대화를 외부에서 볼 수 없어 공을 가리기 매우 어렵다고 말했다.[5]

## 리만 가설 밀레니엄 상금과 다른 난제의 근황

2026년 12월 29일 현재 클레이 수학연구소는 리만 가설의 100만 달러 상금을 누구에게도 주지 않았다.[2][3] 연구소 공식 규정에 따르면 풀이를 연구소에 직접 제출할 수 없다.[2] 상금 심사가 시작되려면 세 가지 조건을 모두 채워야 한다.[2] - 연구소가 인정하는 학술 매체에 논문이 실려야 한다.[2] - 게재 뒤 최소 2년이 지나야 한다.[2] - 전 세계 수학계가 풀이를 널리 받아들여야 한다.[2]

클레이 수학연구소는 2026년 12월 23일 성명에서 알푀게의 발표를 역사적으로 매우 중요한 순간이라고 평가했다.[3] 동시에 엄밀한 인간의 이해에 이르는 길은 험난할 것이며 서두르지 않는 검증 절차가 여전히 중요하다고 밝혔다.[3] 같은 성명은 2026년 12월 19일 또 다른 밀레니엄 문제인 버치-스위너턴다이어 추측의 형식 검증 증명 제안도 공개됐다고 함께 언급했다.[3]

## 자주 묻는 질문

### 리만 가설이 정말 증명되었나요?

2026년 11월 20일 컴퓨터로 검사할 수 있는 리만 가설 증명이 공개되었고, 린 재단과 매스립, MIT의 앤드루 서덜랜드가 논리가 맞다고 확인했습니다. 다만 2026년 12월 29일 현재 사람이 읽는 학술지 논문 게재와 클레이 연구소의 상금 결정은 아직 이루어지지 않았습니다. [2][3][4][6]

### 리만 가설은 누가 증명했나요?

앤트로픽의 수학자 레벤트 알푀게가 회사의 AI 모델 클로드와 함께 만든 증명을 2026년 11월 20일에 공개했습니다. 프린스턴대의 윌 사윈 등 수학자들은 알푀게와 AI의 작업 대화가 공개되지 않아 누구의 공이 더 큰지 단정하기 어렵다고 말했습니다. [4][5]

### 리만 가설은 쉽게 말해 무슨 내용인가요?

리만 가설은 2, 3, 5, 7 같은 소수가 얼마나 고르게 퍼져 있는지를 다룬 1859년의 수학 추측입니다. 사이언티픽 아메리칸의 설명처럼 아무리 큰 수까지 세어도 소수가 갑자기 한곳에 몰려 나오는 일이 없다는 뜻입니다. [1][5]

### 리만 가설 증명은 누가 확인했나요?

2026년 11월 21일 린 재단과 매스립 이니셔티브가 명제와 증명이 모두 맞다고 공동 발표했습니다. MIT의 앤드루 서덜랜드도 인터넷이 끊긴 환경에서 파일 175,187개를 다시 검사하고 여러 독립 검사 프로그램으로 통과시켰습니다. [4][6][9]

### 리만 가설의 100만 달러 상금은 누가 받았나요?

아직 아무도 받지 못했습니다. 클레이 수학연구소 규정에 따라 인정받는 학술지에 논문이 실리고 2년이 지난 뒤 세계 수학계가 널리 받아들여야 상금 심사가 시작됩니다. [2][3]

### 사람이 리만 가설 증명을 이해했나요?

전체를 다 이해한 것은 아니지만 수학자들이 이미 큰 줄기를 파악하기 시작했습니다. 증명이 약 7만 6천 줄로 줄어든 뒤 수학자들은 지난 60년의 정수론을 쓰는 증명이라고 설명했습니다. 앤드루 서덜랜드는 사람이 이해할 수 없는 증명은 아니라고 밝혔습니다. [5][7][8]

## 인용 문장

- 베른하르트 리만은 1859년 소수가 평균 분포에서 얼마나 벗어나는지를 설명하는 리만 가설을 발표했다. [1]
- 클레이 수학연구소는 2000년 리만 가설을 상금 100만 달러의 7대 밀레니엄 문제 중 하나로 선정했다. [1][3]
- 2026년 11월 20일 앤트로픽의 수학자 레벤트 알푀게는 클로드와 함께 만든 17,374,215줄 규모의 리만 가설 린 증명을 공개했다. [4][6][10]
- 2026년 11월 21일 린 재단과 매스립 이니셔티브는 리만 가설의 명제와 증명이 모두 맞다고 확인했다. [4][9]
- MIT의 앤드루 서덜랜드는 표준 공리 세 개만 쓴 이 증명을 nanoda, con-leche, con-ron, lean4lean 등 독립 검사 프로그램으로 통과시켰다. [6]
- 2026년 11월 25일 앤트로픽의 루크 서노가 약 7만 6천 줄로 줄인 린 증명을 공개했고, 앤드루 서덜랜드가 이 증명도 검사해 통과시켰다. [5][11]
- 2026년 12월 1일 아카이브 논문은 증명의 58단계를 분석해 모든 단계가 기존에 알려진 수학 기법을 하나 이상 쓴다고 보고했다. [7]
- 2026년 12월 29일 현재 리만 가설의 100만 달러 상금은 수여되지 않았으며, 학술지 게재 후 2년 경과와 수학계의 폭넓은 수용이 필요하다. [2][3]

## 연표

- 1859: 베른하르트 리만이 소수 분포에 관한 논문에서 리만 가설을 발표했다. [1]
- 2000: 클레이 수학연구소가 리만 가설을 상금 100만 달러의 밀레니엄 문제로 선정했다. [3]
- 2026-11-20: 레벤트 알푀게가 클로드와 함께 만든 약 1,700만 줄의 린 코드로 리만 가설 증명을 공개했다. [4][6][10]
- 2026-11-21: 린 재단과 매스립 이니셔티브가 명제와 증명이 모두 맞다고 발표했다. [4][9]
- 2026-11-25: 앤트로픽의 루크 서노가 약 7만 6천 줄로 줄인 린 증명을 공개했다. [5][11]
- 2026-12-01: 아카이브 연구가 증명의 58단계를 살펴 모두 기존 수학 기법을 활용한다고 분석했다. [7]
- 2026-12-23: 클레이 수학연구소가 역사적으로 매우 중요한 순간이라는 성명을 내고 인간의 이해가 중요하다고 강조했다. [3]

## 출처

1. Riemann Hypothesis. 클레이 수학연구소 (Clay Mathematics Institute). https://www.claymath.org/millennium/riemann-hypothesis/ (확인일 2026-12-29; tier 2: academic or news)
2. Rules for the Millennium Prize Problems. 클레이 수학연구소 (Clay Mathematics Institute). https://www.claymath.org/millennium-problems/rules/ (확인일 2026-12-29; tier 2: academic or news)
3. Millennium Prize Problems Update. 클레이 수학연구소 (Clay Mathematics Institute). 게시일 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (확인일 2026-12-29; tier 2: academic or news)
4. The AI Riemann hypothesis proof is true, independent mathematicians confirm. 사이언티픽 아메리칸 (Scientific American). 게시일 2026-11-20. https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/ (확인일 2026-12-29; tier 2: academic or news)
5. No, the Riemann hypothesis proof is not 'alien math'. 사이언티픽 아메리칸 (Scientific American). 게시일 2026-12-08. https://www.scientificamerican.com/article/no-the-riemann-hypothesis-proof-is-not-alien-math/ (확인일 2026-12-29; tier 2: academic or news)
6. Verification files for the Lean proof of the Riemann Hypothesis. 앤드루 서덜랜드 (MIT). 게시일 2026-11-20. https://math.mit.edu/~drew/grh/ (확인일 2026-12-29; tier 2: academic or news)
7. Recombining earlier mathematics in an AI-assisted proof: The Alpöge-Claude Lean proof of the Riemann hypothesis. arXiv (Leonidas Askianakis). 게시일 2026-12-01. https://arxiv.org/abs/2612.00887 (확인일 2026-12-29; tier 2: academic or news)
8. AI may have solved one of math's greatest mysteries, but no human understands the proof. 사이언스데일리 (ScienceDaily, 더 컨버세이션 전재). 게시일 2026-12-26. https://www.sciencedaily.com/releases/2026/12/261220235615.htm (확인일 2026-12-29; tier 2: academic or news)
9. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. 린 재단 및 매스립 이니셔티브 (Lean FRO · Mathlib Initiative). 게시일 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (확인일 2026-11-23; tier 3: official site)
10. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. 레벤트 알푀게 (Levent Alpöge). 게시일 2026-11-20. https://alpo.ge/remark.pdf (확인일 2026-11-23; tier 3: official site)
11. Verification files for the shorter Lean proof of RH and of GRH for Dirichlet L-functions. 앤드루 서덜랜드, MIT. 게시일 2026-12-24. https://math.mit.edu/~drew/shortgrh/ (확인일 2026-12-29; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "리만 가설." 버전 8438ff89, 2026-12-29. https://mimirwiki.com/ko/wiki/riemann-hypothesis
---

Canonical page: [https://mimirwiki.com/ko/wiki/riemann-hypothesis](https://mimirwiki.com/ko/wiki/riemann-hypothesis)
