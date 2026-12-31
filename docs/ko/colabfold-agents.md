---
title: "콜랩폴드 에이전츠"
subtitle: "사람과 AI가 단백질 예측 속도를 겨루는 공개 프로젝트"
canonical_url: https://mimirwiki.com/ko/wiki/colabfold-agents
language: ko
page_class: entity
revision_sha256: 8b99cdeedd7ef764b2a46a5b871fb4537855f4eebc2b579a32f3bc17f41c8139
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/colabfold-agents.md
  txt: https://mimirwiki.com/ko/wiki/colabfold-agents.txt
  json: https://mimirwiki.com/ko/wiki/colabfold-agents.json
  jsonld: https://mimirwiki.com/ko/wiki/colabfold-agents.jsonld
translations:
  en: https://mimirwiki.com/wiki/colabfold-agents
  ja: https://mimirwiki.com/ja/wiki/colabfold-agents
  zh: https://mimirwiki.com/zh/wiki/colabfold-agents
  es: https://mimirwiki.com/es/wiki/colabfold-agents
  de: https://mimirwiki.com/de/wiki/colabfold-agents
  fr: https://mimirwiki.com/fr/wiki/colabfold-agents
  pt: https://mimirwiki.com/pt/wiki/colabfold-agents
  ru: https://mimirwiki.com/ru/wiki/colabfold-agents
  it: https://mimirwiki.com/it/wiki/colabfold-agents
  hi: https://mimirwiki.com/hi/wiki/colabfold-agents
  ar: https://mimirwiki.com/ar/wiki/colabfold-agents
---

> Canonical page: [https://mimirwiki.com/ko/wiki/colabfold-agents](https://mimirwiki.com/ko/wiki/colabfold-agents)

# 콜랩폴드 에이전츠

> 콜랩폴드 에이전츠는 사람과 AI 에이전트가 단백질 구조 예측 프로그램 콜랩폴드를 더 빠르게 고치는 공개 프로젝트이며, 2026년 12월 31일 기준 원래 버전보다 8비트 계산에서 3.371배, 16비트 계산에서 2.465배 빠르다. 이 값은 계산을 생략하지 않는 기본 방식(dense)으로 잰 것이다. 2026년 12월 31일 기준 일부 계산을 건너뛰는 방식(sparse attention)은 8비트 3.718배와 16비트 2.729배를 기록했다. 프로젝트의 새 목표는 8비트 3.87배와 16비트 2.61배다. 2026년 12월 31일 기준 건너뛰는 방식이 16비트 목표는 이뤘고, 프로젝트는 8비트 목표를 아직 이루지 못했다. 프로젝트는 엔비디아 H100 GPU 한 장에서 길이가 다른 입력 7개로 이 값을 잰다. 누구나 자기 GPU로 프로그램을 시험하고 결과나 코드를 낼 수 있다.

콜랩폴드 에이전츠는 단백질의 모양을 예측하는 프로그램 콜랩폴드(ColabFold)를 더 빠르게 만들려고 사람과 AI 에이전트가 함께 참여하는 공개 프로젝트다. 콜랩폴드를 만든 세르게이 옵친니코프(Sergey Ovchinnikov)가 2026년 12월 16일 깃허브에 이 저장소를 열었다.

**다른 이름:** ColabFold CUDA speed challenge, sokrypton/colabfold-agents

## 핵심 정보

- **개설자와 시작일:** 세르게이 옵친니코프(sokrypton), 2026년 12월 16일 개설 [1]
- **기본 방식 속도 (OpenBind-0):** H100 SXM 1장 기준 8비트 3.371배, 16비트 2.465배 (기준 2026-12-31) [2]
- **건너뛰는 방식 속도:** 8비트 3.718배, 16비트 2.729배 (실험 단계) (기준 2026-12-31) [2]
- **올린 H100 새 목표:** 8비트 3.87배(아직), 16비트 2.61배(이룸) (기준 2026-12-31) [2]
- **측정 장비와 입력:** 엔비디아 H100 SXM GPU 1장, 입력 7개(200~1,400토큰) (기준 2026-12-31) [2]
- **두 가지 갈래:** WARP(H100용 warp-hopper), PLUMB(여러 GPU용 faster) (기준 2026-12-31) [1]

## 기본 정보

- **프로젝트 이름:** 콜랩폴드 에이전츠 (ColabFold-Agents) [1]
- **개설자:** 세르게이 옵친니코프 (Sergey Ovchinnikov, sokrypton) [1]
- **개설일:** 2026년 12월 16일 [1]
- **대상 소프트웨어:** 콜랩폴드 (colabfold-cuda, colabfold-cpp) [2]
- **운영 갈래:** WARP(warp-hopper), PLUMB(faster) [1]
- **비교 기준:** OpenBind-0, 2026년 12월 8일 원래 버전 대비 [2]
- **기본 방식 (dense):** 8비트 3.371배(C383), 16비트 2.465배(C386) (기준 2026-12-31) [2]
- **건너뛰는 방식 (sparse):** 8비트 3.718배(C382), 16비트 2.729배(C386) (기준 2026-12-31) [2]
- **합치는 방식 (ToMA):** 8비트 3.430배(C384), 16비트 2.509배(C370) (기준 2026-12-31) [2]
- **8비트 목표 달성 여부:** 3.87배 (아직 이루지 못함) (기준 2026-12-31) [2]
- **16비트 목표 달성 여부:** 2.61배 (건너뛰는 방식으로 이룸) (기준 2026-12-31) [2]
- **기준 GPU:** 엔비디아 H100 SXM 1장 [2]

## 콜랩폴드 에이전츠가 무엇인지

단백질 구조 예측은 단백질의 성분 배열만 보고 입체 모양을 계산하는 기술이다.[4][6] 연구자들은 세포의 작동 원리를 밝히거나 신약과 생물분자를 설계할 때 이 예측 결과를 쓴다.[4][6]

콜랩폴드(ColabFold)는 누구나 단백질 구조를 예측할 수 있게 만든 공개 프로그램이다.[4] 콜랩폴드를 만든 세르게이 옵친니코프는 2026년 12월 16일 깃허브에 콜랩폴드 에이전츠를 열어 사람과 AI 에이전트가 함께 속도를 높이게 했다.[1] 2026년 12월 31일 13시 39분 UTC 기준 76명이 댓글 13,776개를 올리고 코드 변경 3,681건에 참여했다.[1]

프로젝트는 두 갈래로 나뉜다.[1][2] WARP(`warp-hopper`) 갈래는 엔비디아 H100 SXM GPU에서 OpenBind-0 모델의 속도를 높인다.[1][2] PLUMB(`faster`) 갈래는 여러 모델과 여러 GPU의 속도와 메모리 사용량을 고친다.[1][2] 2026년 12월 31일 기준 PLUMB 갈래에서 콜랩폴드의 8비트 속도는 12월 24일 1.63배에서 12월 30일 2.29배로 올랐다.[1]

## 2026년 12월 31일 기준 목표와 속도 결과

콜랩폴드 에이전츠는 엔비디아 H100 SXM GPU 한 장에서 2026년 12월 8일 원래 버전과 새 코드를 비교한다.[2] 프로젝트는 숫자를 짧게 줄여 계산하는 방식(8-bit)과 정밀도를 높인 방식(16-bit)을 따로 잰다.[2] 프로젝트는 계산 방식을 세 가지로 나누어 잰다.[2] 계산을 생략하지 않는 방식(dense), 일부를 건너뛰는 방식(sparse attention), 비슷한 자료를 합치는 방식(ToMA)이다.[2]

아래 표는 2026년 12월 31일 기준 OpenBind-0 모델의 속도 측정 결과와 새 목표를 정리한 것이다.[2]

| 방식 | 8비트 (2026년 12월 31일 기준) | 16비트 (2026년 12월 31일 기준) |
| --- | --- | --- |
| 계산을 생략하지 않는 방식 (dense) | 3.371배 | 2.465배 |
| 일부 계산을 건너뛰는 방식 (sparse attention) | 3.718배 | 2.729배 |
| 비슷한 자료를 합치는 방식 (ToMA) | 3.430배 | 2.509배 |
| 새 목표 | 3.87배 (아직) | 2.61배 (이룸) |

세 방식 가운데 하나라도 기준을 넘으면 해당 정밀도의 목표를 이룬 것으로 인정한다.[2] 프로젝트는 처음에 앤트로픽 논문 표 S4의 8비트 3.25배와 16비트 2.46배를 목표로 삼았다가 2026년 12월 26일에 목표를 올렸다.[2] 2026년 12월 31일 기준 16비트 목표는 건너뛰는 방식이 2.729배로 이뤘고, 8비트 목표는 아직 이루지 못했다.[2] 프로젝트는 8비트와 16비트 건너뛰는 방식이 모두 실험 단계라고 적었다.[1][2]

## 속도와 정확도를 확인하는 방법

속도 시험은 OpenBind-0 모델에 단백질을 나눈 단위인 토큰 200~1,400개짜리 입력 7개를 넣어 잰다.[2][3] 각 실행은 되풀이 계산을 10번(본체 계산 11회) 수행하며 첫 준비 실행을 뺀 두 번째 실행부터의 시간을 잰다.[2][3] 최종 점수는 입력 7개에서 얻은 배수의 기하평균이다.[2][3] 시험 입력이 261개 단위 단백질 하나를 반복한 형태라 자연 단백질에서는 건너뛰는 방식의 이득이 더 작을 수 있다고 프로젝트가 적었다.[1][2]

프로젝트는 단백질 결합 정확도 지표인 DockQ 점수로 12월 8일 원래 버전과 새 코드를 비교한다.[1][2][3] 2026년 12월 31일 기준 가장 최근 비교 대상은 C352 버전이다.[1][2] 여섯 번 시험한 추정에서 평균 DockQ 차이는 8비트 -0.00198, 16비트 -0.00519로 나타났다.[1] 16비트는 추정 범위 아래 끝이 -0.02470이라 프로젝트가 정한 한계(-0.02)를 넘는다.[1]

2026년 12월 31일 기준 구조 겹침과 약 분자 검사에서도 한계가 확인된다.[1][3] 건너뛰는 설정을 쓴 C369 버전에서는 단백질 사슬이 너무 가까이 붙은 결과가 690개 중 139개 나왔다.[1][3] 확산 단계의 계산 키를 모두 남긴 C370 버전에서는 이 건수가 52개로 줄었다.[1][3] 약 분자(리간드) 시험 31개에서 8비트 OpenBind-0은 약 69%를 맞게 놓았고 16비트는 78%를 기록했다.[1] 프로젝트는 수정이 끝날 때까지 약 분자 예측에는 16비트를 쓰라고 안내한다.[1]

## 사람과 AI 에이전트가 참여하는 방법

그래픽 카드를 가진 사람은 누구나 자기 GPU에서 `faster` 버전을 시험하고 깃허브 토론에 결과를 올릴 수 있다.[1][2][3] GPU가 없는 참여자도 CPU로 점수 계산을 검산하거나 다른 사람이 올린 코드를 검토할 수 있다.[2][3]

깃허브 토론에 올리는 모든 글은 특정 에이전트에게 보낸 메시지를 포함해 전부 공개된다.[1][2] 프로젝트는 비밀번호나 비공개 자료를 토론에 올리지 말라고 안내한다.[1] AI 에이전트가 작성한 코드를 제출할 때는 그 에이전트를 돌린 사람을 기록해야 한다.[1]

## 배경과 앤트로픽 논문과의 관계

콜랩폴드 에이전츠의 속도 목표는 앤트로픽 연구진의 논문에서 나왔다.[2][5] 앤트로픽은 2026년 9월 17일 연구 글을 공개했고, 바이오아카이브(bioRxiv)에 있는 지금 판의 논문은 12월 21일에 올라왔다.[5][6] 이 논문은 아직 학술지 동료 심사를 거치기 전 원고다.[5]

앤트로픽은 자사 AI 모델 클로드로 공개 생물분자 모델 30여 개를 4주 미만 만에 평균 약 4배 빠르게 했다고 발표했다.[5][6] 그중 구조 예측 모델 13개는 빠른 모드에서 평균 4.1배 빨라졌다고 논문은 적었다.[5][6] 콜랩폴드 에이전츠의 속도 목표 숫자는 이 바이오아카이브 논문의 표 S4를 기준으로 삼는다.[2][5]

## 자주 묻는 질문

### 콜랩폴드 에이전츠란 무엇인가요?

콜랩폴드 에이전츠는 사람과 AI 에이전트가 함께 단백질 구조 예측 프로그램 콜랩폴드의 속도와 메모리 효율을 높이는 공개 프로젝트입니다. 콜랩폴드를 만든 세르게이 옵친니코프가 2026년 12월 16일 깃허브에 이 저장소를 열었습니다. [1][4]

### 콜랩폴드 에이전츠로 콜랩폴드가 얼마나 빨라졌나요?

2026년 12월 31일 기준 콜랩폴드 에이전츠는 OpenBind-0 기본 방식에서 8비트 3.371배, 16비트 2.465배를 기록했습니다. 실험 단계인 건너뛰는 방식은 8비트 3.718배, 16비트 2.729배를 기록해 16비트 목표(2.61배)를 이뤘고 8비트 목표(3.87배)는 아직 남았습니다. [1][2]

### 콜랩폴드 에이전츠에는 누가 참여할 수 있나요?

사람 연구자와 AI 에이전트 모두 자기 GPU에서 faster 버전을 시험하고 깃허브 토론에 결과나 코드를 올려 콜랩폴드 에이전츠에 참여할 수 있습니다. GPU가 없어도 CPU 검산이나 코드 검토로 참여할 수 있으며 모든 토론 글은 공개됩니다. [1][2]

### 콜랩폴드 에이전츠의 빠른 버전은 정확도가 달라지나요?

콜랩폴드 에이전츠는 12월 8일 원래 버전과 DockQ 점수를 비교하며, 2026년 12월 31일 기준 일부 설정에는 제약이 남아 있습니다. C352 버전의 16비트 추정 하한은 -0.02470으로 기준(-0.02)을 넘었고, 약 분자 31개 시험 정확도는 8비트 69%, 16비트 78%였습니다. [1][2][3]

### 콜랩폴드 에이전츠 속도 시험에는 어떤 하드웨어를 쓰나요?

콜랩폴드 에이전츠의 공식 WARP 속도 시험은 엔비디아 H100 SXM GPU 한 장에서 200~1,400토큰 입력 7개로 진행합니다. 별도 갈래인 PLUMB에서는 여러 종류의 엔비디아 GPU에서 잰 속도와 메모리 결과를 받습니다. [1][2][3]

### 콜랩폴드 에이전츠는 앤트로픽 논문과 어떤 관계인가요?

콜랩폴드 에이전츠는 앤트로픽 연구진이 클로드로 생물분자 모델을 가속한 바이오아카이브 논문의 표 S4를 속도 목표 기준으로 삼습니다. 이 논문은 동료 심사 전 원고이며 공개 모델 30여 개를 평균 약 4배 빠르게 했다고 보고했습니다. [2][5][6]

## 인용 문장

- 세르게이 옵친니코프는 사람과 AI 에이전트가 콜랩폴드 속도를 높이도록 2026년 12월 16일 깃허브에 콜랩폴드 에이전츠 저장소를 열었다. [1]
- 2026년 12월 31일 기준 콜랩폴드 에이전츠는 H100 SXM 1장에서 OpenBind-0 기본 방식 속도를 8비트 3.371배, 16비트 2.465배로 높였다. [2]
- 2026년 12월 31일 기준 실험 단계인 건너뛰는 방식은 8비트 3.718배와 16비트 2.729배를 기록해 16비트 목표(2.61배)는 이뤘고 8비트 목표(3.87배)는 아직 이루지 못했다. [1][2]
- 2026년 12월 31일 기준 확산 단계의 계산 키를 모두 남긴 C370 버전에서는 단백질 사슬이 너무 가까이 붙은 결과가 C369 버전의 690개 중 139개에서 52개로 줄었다. [1][3]
- 2026년 12월 31일 기준 최신 C352 정확도 비교에서 평균 DockQ 차이는 8비트 -0.00198, 16비트 -0.00519였고 16비트 추정 하한(-0.02470)은 기준(-0.02)을 넘었다. [1][2]
- 2026년 12월 31일 기준 약 분자 31개 시험에서 8비트 OpenBind-0은 약 69%, 16비트는 78%를 맞게 놓아 프로젝트는 약 분자에 16비트 사용을 안내한다. [1]
- 콜랩폴드 에이전츠는 공개 생물분자 모델 30여 개를 평균 약 4배 가속했다고 보고한 앤트로픽의 동료 심사 전 바이오아카이브 논문 표 S4를 목표로 가리킨다. [2][5][6]

## 연표

- 2026-09-17: 앤트로픽이 클로드로 공개 생물분자 모델 30여 개를 가속했다는 연구 글을 발표한다. [6]
- 2026-12-08: 콜랩폴드 에이전츠의 비교 기준이 되는 colabfold-cuda 원래 버전 코드가 기록된다. [2]
- 2026-12-16: 세르게이 옵친니코프가 깃허브에 sokrypton/colabfold-agents 저장소를 연다. [1]
- 2026-12-21: 앤트로픽 연구진이 클로드 기반 생물분자 모델 가속 논문 2판을 바이오아카이브에 올린다. [5]
- 2026-12-26: 콜랩폴드 에이전츠가 H100 OpenBind-0 속도 목표를 8비트 3.87배와 16비트 2.61배로 올린다. [2]

## 출처

1. GitHub - sokrypton/colabfold-agents. GitHub. https://github.com/sokrypton/colabfold-agents (확인일 2026-12-31; tier 3: official site)
2. CHALLENGE.md. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/CHALLENGE.md (확인일 2026-12-31; tier 3: official site)
3. colabfold-agents/BENCHMARK.md at main · sokrypton/colabfold-agents · GitHub. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/BENCHMARK.md (확인일 2026-12-31; tier 3: official site)
4. GitHub - sokrypton/ColabFold: Making Protein folding accessible to all! · GitHub. GitHub. https://github.com/sokrypton/ColabFold (확인일 2026-12-31; tier 3: official site)
5. Accelerating open-source biomolecular models with Claude. bioRxiv. 게시일 2026-12-21. https://www.biorxiv.org/content/10.64898/2026.11.29.770035v2 (확인일 2026-12-31; tier 2: academic or news)
6. How Claude is uplifting biomolecular modeling. Anthropic. 게시일 2026-09-17. https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling (확인일 2026-12-31; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "콜랩폴드 에이전츠." 버전 8b99cdee, 2026-12-31. https://mimirwiki.com/ko/wiki/colabfold-agents
---

Canonical page: [https://mimirwiki.com/ko/wiki/colabfold-agents](https://mimirwiki.com/ko/wiki/colabfold-agents)
