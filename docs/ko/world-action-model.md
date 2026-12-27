---
title: "월드 액션 모델 (World Action Model, WAM)"
subtitle: "장면이 어떻게 바뀔지와 로봇이 무엇을 해야 할지를 함께 예측하는 로봇용 AI 모델"
canonical_url: https://mimirwiki.com/ko/wiki/world-action-model
language: ko
page_class: concept
revision_sha256: fc0017702ab0f7d929334db6d37b5b81b325c14faa3dd5e5046db529c9b2a5b2
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/ko/wiki/world-action-model.md
  txt: https://mimirwiki.com/ko/wiki/world-action-model.txt
  json: https://mimirwiki.com/ko/wiki/world-action-model.json
  jsonld: https://mimirwiki.com/ko/wiki/world-action-model.jsonld
translations:
  en: https://mimirwiki.com/wiki/world-action-model
  ja: https://mimirwiki.com/ja/wiki/world-action-model
  zh: https://mimirwiki.com/zh/wiki/world-action-model
  es: https://mimirwiki.com/es/wiki/world-action-model
  de: https://mimirwiki.com/de/wiki/world-action-model
  fr: https://mimirwiki.com/fr/wiki/world-action-model
  pt: https://mimirwiki.com/pt/wiki/world-action-model
  ru: https://mimirwiki.com/ru/wiki/world-action-model
  it: https://mimirwiki.com/it/wiki/world-action-model
  hi: https://mimirwiki.com/hi/wiki/world-action-model
  ar: https://mimirwiki.com/ar/wiki/world-action-model
---

> Canonical page: [https://mimirwiki.com/ko/wiki/world-action-model](https://mimirwiki.com/ko/wiki/world-action-model)

# 월드 액션 모델 (World Action Model, WAM)

> 월드 액션 모델(WAM)은 장면이 어떻게 바뀔지와 로봇이 해야 할 행동을 함께 예측하는 로봇용 AI 모델이다. 대부분 영상 생성 모델에서 출발하며, 이미지와 글로 학습한 모델에서 출발하는 VLA 모델과 자주 비교된다. 2026년 12월에 나온 심사 전 논문에서 WAM은 조건을 맞춘 VLA 모델을 시뮬레이션 과제 114개 가운데 62개에서 이겼다. 같은 연구의 실제 로봇 시험에서는 또 다른 VLA 모델인 π0.5가 100번 가운데 93번 성공해 WAM(78번)과 조건을 맞춘 VLA 모델(72번)보다 나았다. 미래 영상을 만드는 WAM은 속도가 느리다.

월드 액션 모델(World Action Model, WAM)은 로봇 앞의 장면이 어떻게 바뀔지와 로봇이 어떤 행동을 해야 할지를 함께 예측하는 로봇용 AI 모델이다. 대부분 영상을 만들도록 학습한 모델을 바탕으로 하기 때문에 많은 영상에서 물체의 움직임을 배운다. 흔히 비교되는 VLA(vision-language-action, 시각·언어·행동) 모델은 이미지와 글로 학습한 모델을 바탕으로 하며, 지금 보이는 장면과 지시에서 곧바로 행동을 예측한다. 지금까지 나온 비교 실험은 대부분 2026년에 발표되었고, 결과가 한쪽 방식으로 모이지는 않았다.

**다른 이름:** WAM, 월드 액션 모델, World Action Model

## 핵심 정보

- **예측하는 것:** 앞으로의 장면과 로봇의 행동 [1]
- **주요 종류:** 순차형(미래를 먼저 예측한 뒤 행동 결정), 결합형(함께 예측) [2]
- **엔비디아의 모델:** 드림제로(DreamZero), 그루트 2(GR00T 2) (기준 2026-12-27) [1]
- **미래 영상을 만들 때 걸리는 시간(한 시험):** 예측 한 번에 83.25ms에서 399.91ms로 증가 [8]
- **실제 로봇 시험 성공 횟수(한 연구):** 각 100번 중 WAM 78, 조건을 맞춘 VLA 72, π0.5(VLA) 93 [8]

## 기본 정보

- **약자:** WAM [1]
- **분야:** 로봇공학, 몸을 가진 AI(embodied AI) [2]
- **예측하는 것:** 앞으로의 장면 상태와 로봇의 행동 [2]
- **종류:** 순차형(Cascaded), 결합형(Joint) [2]
- **주된 출발점:** 미리 학습한 영상 모델 [9]
- **초기 사례:** UniPi (2023년) [4]
- **엔비디아의 모델:** 드림제로(DreamZero), 그루트 2(GR00T 2) [1]
- **시험 결과가 발표된 다른 모델:** LingBot-VA, Cosmos-Policy, Fast-WAM [9]
- **주로 비교되는 방식:** VLA(시각·언어·행동) 모델 [9]

## 월드 액션 모델의 뜻과 VLA 모델과의 차이

엔비디아 용어집은 월드 액션 모델을 앞으로의 장면 상태와 로봇의 행동을 함께 예측하는 로봇용 AI 모델이라고 설명한다.[1] 2026년 5월 공개된 조사 논문도 비슷하게 정의하고 두 종류로 나눈다. **순차형(Cascaded)**은 미래를 먼저 예측한 뒤 그 결과에서 행동을 정한다. **결합형(Joint)**은 미래와 행동을 함께 예측한다.[2]

**월드 모델**은 장면이 어떻게 바뀔지를 예측하지만 로봇을 움직이지는 않는다. 월드 액션 모델은 그 예측을 로봇이 실행할 행동으로 연결한다.[12]

|  | VLA(시각·언어·행동) 모델 | 월드 액션 모델(WAM) |
| --- | --- | --- |
| 출발점 | 이미지와 글로 학습한 모델[1][9] | 영상으로 학습한 모델[1][9] |
| 배우는 것 | 지금 장면과 지시에서 곧바로 행동을 정하는 법[1][2] | 장면이 어떻게 바뀔지와 그에 맞는 행동[1][2] |
| 로봇이 움직일 때 | 행동을 바로 예측한다[1] | 미래 장면도 함께 예측한다. Fast-WAM처럼 시간을 아끼려고 이 단계를 건너뛰는 모델도 있다[7] |
| 보고된 약점 | 낯선 곳에서 처음 하는 동작[3] | 미래를 만들 때 느리고, 카메라나 로봇의 시작 위치가 바뀌면 약하다[9] |

두 방식의 경계는 뚜렷하지 않다. 2026년 10월 공개된 논문 JAM의 저자들은 이 논쟁에 서로 다른 세 가지 선택이 섞여 있다고 본다. 어떤 모델에서 출발할지, 미래 예측을 학습에 넣을지, 로봇이 움직일 때도 그 예측을 계속할지이다.[11]

## 월드 액션 모델의 역사와 대표적인 모델

영상을 만들어 로봇을 움직이려는 생각은 이 이름보다 먼저 나왔다. 2023년 1월 31일 arXiv에 공개되고 NeurIPS 2023 학회에서 발표된 **UniPi**는 글로 받은 목표를 영상으로 만든 다음, 그 영상에서 로봇의 행동을 뽑았다.[4]

- **드림제로(DreamZero)**(엔비디아 연구진, 2026-02-17)는 매개변수 140억 개의 영상 모델을 바탕으로 하며 로봇을 1초에 7번 제어한다. 저자들의 로봇 시험에서 처음 하는 과제와 낯선 장소에 적응하는 능력이 기존 VLA 모델의 두 배를 넘었다.[3]
- **Fast-WAM**(2026-03-17)은 학습할 때만 미래 영상을 쓰고 로봇이 움직일 때는 만들지 않는다. 저자들은 예측 한 번에 190ms가 걸려, 미래를 먼저 그려 보는 WAM보다 4배 넘게 빠르다고 보고했다.[7]
- **그루트 2(GR00T 2)**(엔비디아, 2026년 11월)는 미래 영상과 로봇의 행동을 함께 예측한다. 엔비디아는 2026년 3월 16일 GR00T N2라는 이름으로 먼저 소개했다.[5][6] 사람이 자기 시점에서 찍은 영상 402,730시간, 손에 드는 집게로 한 시연 10,184시간, 원격으로 조종한 로봇의 작업 23,500시간으로 학습했다.[5] 엔비디아는 로봇이 해 본 적 없는 과제 50개에서 시연 없이 40%, 과제마다 시연을 다섯 번 보여 준 뒤에는 95% 성공했다고 밝혔다.[5] 2026년 12월 27일 기준 프로젝트 페이지에는 코드를 12월에 공개한다고 적혀 있다.[5]

## 월드 액션 모델과 VLA 모델을 비교한 시험

두 방식을 직접 비교한 논문 두 편의 결과는 아래와 같다. 수치는 저자들이 직접 잰 값이며, 두 논문의 arXiv 페이지에는 학술지나 학회에 채택되었다는 표시가 없다.[8][9] LIBERO, RoboTwin, RoboCasa는 로봇이 물건을 다루는 능력을 시험하는 시뮬레이션 과제 모음이다. LIBERO-Plus와 RoboTwin 2.0-Plus는 여기에 조명, 배경, 지시 문장 같은 변화를 더한 시험이다.[8][9]

| 시험 | WAM | VLA |
| --- | --- | --- |
| 시뮬레이션 과제 114개, 조건을 맞춘 모델끼리 비교 (2026년 12월)[8] | W-WAM이 62개에서 승리, 20개 무승부 | 나머지는 Q-VLA가 승리 |
| 실제 로봇 팔, 과제 4개, 모델마다 100번[8] | W-WAM: 78번 성공 | Q-VLA: 72번, **π0.5: 93번** |
| 같은 로봇에 방해가 되는 물건을 둔 시험, 모델마다 120번[8] | W-WAM: 40.0% | Q-VLA: 26.7%, **π0.5: 68.3%** |
| RoboTwin 2.0-Plus (2026년 7월 버전)[9] | **LingBot-VA: 74.2%**, Fast-WAM: 72.7% | π0.5: 58.6% |
| LIBERO-Plus (2026년 7월 버전)[9] | Cosmos-Policy: 82.2% | **π0.5: 85.7%** |

12월 연구의 W-WAM과 Q-VLA는 같은 로봇 자료와 같은 종류의 행동 모듈로 학습해 바로 비교할 수 있다. 또 다른 VLA 모델인 π0.5는 이미 별도의 로봇 자료로 학습한 모델이어서 저자들은 외부 기준으로 썼다.[8] W-WAM의 학습에서 영상 부분을 빼면 시험한 여섯 조건 모두에서 Q-VLA보다 성적이 낮아졌다.[8]

WAM을 단순하게 만들려는 연구도 있다. JAM은 학습할 때만 미래를 예측하며 LIBERO-Plus에서 64.5%를 기록해 Fast-WAM의 55.3%보다 높았다.[11] FAR는 고정된 이미지 특징에서 행동을 바로 예측하며 LIBERO에서 98.50%를 보고했다.[10]

## 월드 액션 모델의 속도와 그 밖의 한계

미래를 만들어 내는 데에는 시간이 걸린다. 2026년 12월 연구에서 W-WAM이 미래 영상까지 만들게 하자 LIBERO-Plus 성공률은 87.17%에서 90.31%로 올랐지만, 예측 한 번에 걸리는 시간은 83.25ms에서 399.91ms로 4.8배가 되었다.[8] 2026년 7월 연구에서는 로봇이 움직이는 동안 미래 상태를 예측하는 WAM이 63ms가 걸린 π0.5보다 적어도 4.8배 느렸다. 이 단계를 건너뛰는 Fast-WAM은 개발진이 직접 잰 시간을 기준으로 3.0배 느렸다.[9]

WAM은 조명이나 이미지의 잡음, 물건의 배치가 바뀌어도 성적을 잘 유지했지만, 카메라 각도나 로봇의 시작 위치가 바뀌면 약했다.[9] 엔비디아는 두 가지 문제를 더 든다. 평면 영상으로 학습한 모델은 깊이를 잘못 판단할 수 있고, 모양이 다른 로봇으로 옮기려면 추가 학습이 필요하다.[1]

## 자주 묻는 질문

### 월드 액션 모델은 무엇인가?

월드 액션 모델(WAM)은 장면이 어떻게 바뀔지와 로봇이 어떤 행동을 해야 할지를 함께 예측하는 로봇용 AI 모델입니다. 대부분 영상을 만들도록 학습한 모델을 바탕으로 합니다. [1][2][9]

### 월드 모델과 월드 액션 모델은 무엇이 다른가?

월드 모델은 장면이 어떻게 바뀔지를 예측합니다. 월드 액션 모델은 로봇이 실행할 행동까지 내놓기 때문에 로봇을 움직이는 데 쓸 수 있습니다. [12]

### WAM과 VLA 모델은 무엇이 다른가?

VLA 모델은 이미지와 글로 학습한 모델에서 출발해 지금 보이는 장면에서 곧바로 행동을 정합니다. WAM은 보통 영상 모델에서 출발해 장면이 어떻게 바뀔지를 행동과 함께 배웁니다. [1][9]

### 월드 액션 모델이 VLA 모델보다 나은가?

시험에 따라 다릅니다. 2026년 12월 심사 전 논문에서 WAM은 조건을 맞춘 VLA 모델을 시뮬레이션 과제 114개 가운데 62개에서 이겼습니다. 실제 로봇 시험에서는 VLA 모델인 π0.5가 100번 가운데 93번 성공해 78번 성공한 WAM보다 나았습니다. [8]

### 월드 액션 모델은 왜 느린가?

많은 WAM이 로봇이 움직이기 전에 미래 장면을 만들고, 이 작업에 계산이 많이 들기 때문입니다. 한 시험에서는 예측 한 번에 미래 영상을 만들면 399.91ms, 만들지 않으면 83.25ms가 걸렸습니다. Fast-WAM 같은 모델은 로봇이 움직일 때 이 단계를 건너뜁니다. [7][8]

### 엔비디아의 그루트 2(GR00T 2)는 월드 액션 모델인가?

그렇습니다. 엔비디아는 2026년 11월 소개한 그루트 2를 미래 영상과 로봇의 행동을 함께 예측하는 월드 액션 모델이라고 설명합니다. 2026년 3월에는 GR00T N2라는 이름으로 먼저 소개했습니다. [5][6]

## 인용 문장

- 월드 액션 모델은 앞으로의 장면 상태와 로봇의 행동을 함께 예측하는 로봇용 AI 모델이다. [1][2]
- 2026년 5월 조사 논문은 월드 액션 모델을 미래를 먼저 예측하는 순차형과 미래와 행동을 함께 예측하는 결합형으로 나눈다. [2]
- 2023년 1월 공개된 UniPi는 목표를 영상으로 만든 다음 그 영상에서 로봇의 행동을 뽑았다. [4]
- 엔비디아는 2026년 11월 사람의 1인칭 영상 402,730시간으로 학습한 월드 액션 모델 그루트 2를 소개했다. [5]
- 2026년 12월 심사 전 논문에서 월드 액션 모델 W-WAM은 조건을 맞춘 VLA 모델 Q-VLA를 시뮬레이션 과제 114개 가운데 62개에서 이겼고 20개는 비겼다. [8]
- 같은 논문의 실제 로봇 팔 시험에서 VLA 모델 π0.5는 100번 가운데 93번, W-WAM은 78번, Q-VLA는 72번 성공했다. [8]
- 2026년 12월 심사 전 논문에서 미래 영상을 만들게 하자 W-WAM의 예측 시간은 83.25ms에서 399.91ms로 늘었다. [8]

## 연표

- 2023-01-31: 영상을 만들어 로봇을 움직이는 UniPi가 arXiv에 공개되었다. [4]
- 2026-02-17: 엔비디아 연구진이 매개변수 140억 개의 월드 액션 모델 드림제로를 공개했다. [3]
- 2026-03-16: 엔비디아가 뒤에 그루트 2가 된 GR00T N2를 먼저 소개했다. [6]
- 2026-03-17: Fast-WAM이 arXiv에 공개되었다. [7]
- 2026-05-12: 월드 액션 모델을 정의하고 순차형과 결합형으로 나눈 조사 논문이 공개되었다. [2]
- 2026-11: 엔비디아가 그루트 2를 소개했다. [5]
- 2026-12-24: 조건을 맞춰 만든 WAM과 VLA 모델을 비교한 심사 전 논문이 공개되었다. [8]

## 출처

1. What Is a World Action Model (WAM)? | NVIDIA Glossary. NVIDIA. https://www.nvidia.com/en-us/glossary/world-action-model/ (확인일 2026-12-27; tier 3: official site)
2. [2605.12090] World Action Models: The Next Frontier in Embodied AI. arXiv (preprint). 게시일 2026-05-12. https://arxiv.org/abs/2605.12090 (확인일 2026-12-27; tier 2: academic or news)
3. [2602.15922] World Action Models are Zero-shot Policies. arXiv (preprint). 게시일 2026-02-17. https://arxiv.org/abs/2602.15922 (확인일 2026-12-27; tier 2: academic or news)
4. [2302.00111] Learning Universal Policies via Text-Guided Video Generation. arXiv (NeurIPS 2023). 게시일 2023-01-31. https://arxiv.org/abs/2302.00111 (확인일 2026-12-27; tier 2: academic or news)
5. GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation. NVIDIA Research. 게시일 2026-11. https://research.nvidia.com/labs/gear/gr00t-2/ (확인일 2026-12-27; tier 3: official site)
6. NVIDIA and Global Robotics Leaders Take Physical AI to the Real World | NVIDIA Newsroom. NVIDIA Newsroom. 게시일 2026-03-16. https://nvidianews.nvidia.com/news/nvidia-and-global-robotics-leaders-take-physical-ai-to-the-real-world (확인일 2026-12-27; tier 3: official site)
7. [2603.16666] Fast-WAM: Do World Action Models Need Test-time Future Imagination?. arXiv (preprint). 게시일 2026-03-17. https://arxiv.org/abs/2603.16666 (확인일 2026-12-27; tier 2: academic or news)
8. [2612.41454] WAM Beats VLA on Most Tasks in a Controlled Comparison. arXiv (preprint). 게시일 2026-12-24. https://arxiv.org/abs/2612.41454 (확인일 2026-12-27; tier 2: academic or news)
9. [2603.22078] Do World Action Models Generalize Better than VLAs? A Robustness Study. arXiv (preprint). 게시일 2026-07-30. https://arxiv.org/abs/2603.22078 (확인일 2026-12-27; tier 2: academic or news)
10. [2612.07966] A Simple World Action Model. arXiv (preprint). 게시일 2026-12-04. https://arxiv.org/abs/2612.07966 (확인일 2026-12-27; tier 2: academic or news)
11. [2610.37219] Vision-Language-Action or World-Action? Just Action Models. arXiv (preprint). 게시일 2026-10-27. https://arxiv.org/abs/2610.37219 (확인일 2026-12-27; tier 2: academic or news)
12. [2607.00836] From World Models to World Action Models: A Concise Tutorial for Robotics. arXiv (preprint). 게시일 2026-07-01. https://arxiv.org/abs/2607.00836 (확인일 2026-12-27; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "월드 액션 모델 (World Action Model, WAM)." 버전 fc001770, 2026-12-27. https://mimirwiki.com/ko/wiki/world-action-model
---

Canonical page: [https://mimirwiki.com/ko/wiki/world-action-model](https://mimirwiki.com/ko/wiki/world-action-model)
