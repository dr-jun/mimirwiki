---
title: "미니 프런티어 랩 (Mini-Frontier-Lab)"
subtitle: "AI 에이전트의 자율 언어모델 연구 및 처음부터 학습 수행 능력을 측정하는 오픈소스 벤치마크"
canonical_url: https://mimirwiki.com/ko/wiki/mini-frontier-lab
language: ko
page_class: entity
revision_sha256: 200e28511078f4ec6146c9ce068ce085640de5d22e566edf570d3c651dd9aff2
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/mini-frontier-lab.md
  txt: https://mimirwiki.com/ko/wiki/mini-frontier-lab.txt
  json: https://mimirwiki.com/ko/wiki/mini-frontier-lab.json
  jsonld: https://mimirwiki.com/ko/wiki/mini-frontier-lab.jsonld
translations:
  en: https://mimirwiki.com/wiki/mini-frontier-lab
  ja: https://mimirwiki.com/ja/wiki/mini-frontier-lab
  zh: https://mimirwiki.com/zh/wiki/mini-frontier-lab
  es: https://mimirwiki.com/es/wiki/mini-frontier-lab
  de: https://mimirwiki.com/de/wiki/mini-frontier-lab
  fr: https://mimirwiki.com/fr/wiki/mini-frontier-lab
  pt: https://mimirwiki.com/pt/wiki/mini-frontier-lab
  ru: https://mimirwiki.com/ru/wiki/mini-frontier-lab
  it: https://mimirwiki.com/it/wiki/mini-frontier-lab
  hi: https://mimirwiki.com/hi/wiki/mini-frontier-lab
  ar: https://mimirwiki.com/ar/wiki/mini-frontier-lab
---

> Canonical page: [https://mimirwiki.com/ko/wiki/mini-frontier-lab](https://mimirwiki.com/ko/wiki/mini-frontier-lab)

# 미니 프런티어 랩 (Mini-Frontier-Lab)

> 미니 프런티어 랩(Mini-Frontier-Lab)은 메타와 대학 공동연구진이 2026년 12월 공개한 대형언어모델(LLM) 연구 자동화 벤치마크이다. 8-GPU 노드에서 수행하는 29개 개별 과제와 무작위 가중치부터 챗 모델까지 5개 단계를 잇는 연속 시험을 포함하며, 연구진 평가에서 8개 프런티어 모델의 최고 단일 시도(pass@1) 전문가 기준 달성률은 3.4%였다.

미니 프런티어 랩(Mini-Frontier-Lab, MFL)은 메타 FAIR(Meta FAIR), 메타 TBD(Meta TBD), 스탠퍼드대, UC 버클리, 프린스턴대, 워싱턴대 연구진이 2026년 12월 공개한 AI 에이전트 연구 자동화 평가 벤치마크이다. 8-GPU 노드 환경의 29개 장기 개방형 언어모델 개발 과제와 연속 과제 사슬을 통해 재귀적 자기개선(RSI) 역량을 측정한다.

**다른 이름:** Mini-Frontier-Lab, MFL

## 핵심 정보

- **개별 연구 과제:** 29개 개방형 LLM 개발 과제 [1]
- **전체 루프 연속 시험:** 5개 과제 연결 (8x H200, 54시간) [1]
- **최고 pass@1 달성률:** 3.4% (Fable 5.2, 58회 중 2회) (기준 2026-12-07) [1]
- **배포 라이선스:** MIT 라이선스 [3]

## 기본 정보

- **정식 명칭:** Mini-Frontier-Lab (MFL) [1]
- **공개 시점:** 2026년 12월 [1]
- **참여 기관:** Meta FAIR, Meta TBD, 스탠퍼드, UC 버클리, 프린스턴, 워싱턴대 [1]
- **과제 구성:** 개별 29개 과제 + 연속 과제 사슬 [1]
- **실행 환경:** 오프라인 8-GPU 노드 (H100/H200), 3~14시간 [1]
- **패키지 명세:** 버전 0.2.0 (Python 3.12+, Harbor) (기준 2026-12-07) [6]
- **라이선스:** MIT License [3]
- **공식 저장소:** github.com/facebookresearch/Mini-Frontier-Lab [2]

## 미니 프런티어 랩의 개발 목적과 공개 구성

미니 프런티어 랩(Mini-Frontier-Lab)은 2026년 12월 메타 FAIR, 메타 TBD, 스탠퍼드대, UC 버클리, 프린스턴대, 워싱턴대 소속 연구진이 기술 보고서와 함께 공개한 벤치마크이다.[1] 기존 소규모 모델·제한된 GPU 환경의 평가를 넘어, AI 에이전트가 실제 프런티어 언어모델 연구개발 루프를 자동화해 재귀적 자기개선(recursive self-improvement, RSI)을 수행할 수 있는지 측정하는 데 초점을 맞춘다.[1]

공식 코드와 평가 도구는 메타 리서치 GitHub 저장소에 MIT 라이선스로 공개되어 있으며, 패키지 명세(`pyproject.toml`) 기준 버전 0.2.0, Python 3.12 이상 환경에서 하버(Harbor) 프레임워크로 실행·채점하도록 설계되었다.[2][3][6]

## 미니 프런티어 랩의 29개 개별 과제와 프런티어 기준

미니 프런티어 랩의 `tasks` 디렉터리에 수록된 29개 장기 개방형 과제는 사전학습(pre-training), 중간학습(mid-training), 지도미세조정(SFT), 강화학습(RL), 정렬(alignment) 등 5개 학습 단계와 모델·데이터·시스템·추론 4개 작업 유형에 걸쳐 있다.[1][4] 각 과제는 인터넷이 차단된 단일 8-GPU 노드(H100 또는 H200)에서 3~14시간 동안 진행되며, 에이전트가 코드 작성, 데이터 생성, 학습 작업 실행·모니터링, 체크포인트 평가를 직접 수행한다.[1]

모든 과제에는 인간 전문가가 설정한 목표 성능선인 '프런티어 기준(Frontier bar)'과 재현 가능한 검증 레시피(golden recipe)가 부여된다.[1] 평가는 단일 시도에서 프런티어 기준에 도달한 비율인 프런티어 달성률(pass@1)과 기준선 대비 진전도를 나타내는 평균 프런티어 점수로 산출된다.[1]

## 미니 프런티어 랩의 연속 환경 평가 구조

미니 프런티어 랩은 한 과제의 산출물을 다음 과제의 입력으로 이어받는 연속 환경(chain-of-environments) 평가를 `chains` 디렉터리에 별도로 구성했다.[1][5] 대표 설정인 전체 루프(full-loop) 시험은 29개 과제 중 사전학습, 중간학습, SFT, RL, RLHF 5개 과제를 연결해 8x H200 노드에서 총 54 에이전트 시간 동안 무작위 가중치로부터 언어모델을 처음부터 학습시킨다.[1]

전체 루프 최종 체크포인트는 GSM8K, IFEval(strict), HumanEval pass@1, SmolLM2-360M-Instruct 대비 대화 승률, TB-Lite 터미널 과제, 보유 텍스트 bits per byte 등 6개 지표로 구성된 mini-AA 지수로 평가한다.[1] 이 밖에 8x H100 5시간 구축 과제 1개와 4개 후속 학습 도메인(금융, 자동화, 터미널, SWE)을 병렬 연결하는 메타 과제(meta-task)도 포함한다.[1]

## 미니 프런티어 랩의 초기 평가 결과와 한계

2026년 12월 기술 보고서에서 연구진은 Fable 5.2, gpt-6-2-astra, Opus 5.5, GPT-6.1 Sol, gpt-6-astra, Gemini 4 Carbon, Gemini 3.8 Flash, Grok 4.7 등 8개 프런티어 모델을 평가했다.[1] 개별 과제의 프런티어 기준 도달은 드물었으며, 최고 기록은 Fable 5.2의 pass@1 3.4%(58회 시도 중 2회)였고 gpt-6-2-astra·Opus 5.5·GPT-6.1 Sol은 각 1.7%, 나머지 4개 모델은 0.0%를 기록했다.[1]

가장 우수한 모델도 평균적으로 기준선과 프런티어 기준 사이 격차의 절반 미만을 줄이는 데 그쳤으며, 첫 접근법 안에서 반복 실험하는 경향을 보였다.[1] 연구진은 동일 GPU라도 호스트 장비군 차이에 따른 점수 변동성이 존재한다고 밝히며 현재 AI 에이전트와 완전한 재귀적 자기개선 사이에는 여전히 큰 간극이 있다고 결론지었다.[1]

## 자주 묻는 질문

### 미니 프런티어 랩의 개별 과제와 전체 루프(full-loop) 시험은 어떻게 다른가요?

개별 과제는 8-GPU 노드에서 3~14시간 동안 단일 LLM 연구 문제를 풀어 인간 전문가의 프런티어 기준 도달 여부를 평가합니다. 전체 루프 시험은 사전학습·중간학습·SFT·RL·RLHF 5개 과제를 54시간 연속 연결해 앞 단계 체크포인트로 다음 단계를 이어가며 무작위 가중치에서 모델을 처음부터 학습시킵니다. [1]

### 보고서에서 가장 높은 단일 시도(pass@1) 달성률은 얼마였나요?

연구진이 평가한 8개 프런티어 모델 중 Fable 5.2가 58회 시도 중 2회에서 프런티어 기준에 도달해 최고치인 3.4%(pass@1)를 기록했습니다. [1]

### 미니 프런티어 랩의 실행 환경과 라이선스는 어떻게 되나요?

과제는 오프라인 8-GPU(H100 또는 H200) 노드에서 실행되며, 공식 GitHub 저장소는 MIT 라이선스로 배포되고 Python 3.12 이상과 Harbor 도구를 지원합니다. [1][3][6]

### 전체 루프 시험으로 만든 모델은 어떤 기준으로 채점하나요?

최종 체크포인트는 GSM8K, IFEval strict, HumanEval pass@1, SmolLM2-360M-Instruct 대비 대화 승률, TB-Lite 터미널 과제, bits per byte 등 6개 지표로 구성된 mini-AA 지수로 평가합니다. [1]

## 인용 문장

- 미니 프런티어 랩은 오프라인 8-GPU 노드에서 3~14시간 수행하는 29개 장기 개방형 언어모델 연구 과제로 구성된다. [1][4]
- 전체 루프 연속 시험은 사전학습, 중간학습, SFT, RL, RLHF 5개 과제를 8x H200 노드에서 54 에이전트 시간 동안 연결해 무작위 가중치로부터 언어모델을 학습시킨다. [1][5]
- 2026년 12월 기술 보고서의 8개 프런티어 모델 평가에서 전문가 프런티어 기준 최고 pass@1 달성률은 Fable 5.2의 3.4%(58회 중 2회)였다. [1]
- 메타 리서치 공식 저장소는 MIT 라이선스로 공개되었으며 패키지 버전 0.2.0, Python 3.12 이상과 Harbor 실행 환경을 명시한다. [2][3][6]

## 연표

- 2026-12: 메타 FAIR·메타 TBD 및 대학 공동연구진이 미니 프런티어 랩 기술 보고서와 MIT 라이선스 공식 GitHub 저장소(0.2.0)를 공개했다. [1][2][3][6]

## 출처

1. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?. Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, and University of Washington authors. 게시일 2026-12. https://mini-frontier-lab.ai/paper/mini-frontier-lab.pdf (확인일 2026-12-07; tier 2: academic or news)
2. facebookresearch/Mini-Frontier-Lab GitHub Repository. Meta Research (GitHub). 게시일 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab (확인일 2026-12-07; tier 3: official site)
3. Mini-Frontier-Lab LICENSE (MIT License). Meta Platforms, Inc. (GitHub). 게시일 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/LICENSE (확인일 2026-12-07; tier 3: official site)
4. Mini-Frontier-Lab Individual Tasks Directory. Meta Research (GitHub). 게시일 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/tasks (확인일 2026-12-07; tier 3: official site)
5. Mini-Frontier-Lab Chain-of-Environments Directory. Meta Research (GitHub). 게시일 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/chains (확인일 2026-12-07; tier 3: official site)
6. Mini-Frontier-Lab pyproject.toml Package Specification. Meta Research (GitHub). 게시일 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/pyproject.toml (확인일 2026-12-07; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "미니 프런티어 랩 (Mini-Frontier-Lab)." 버전 200e2851, 2026-12-07. https://mimirwiki.com/ko/wiki/mini-frontier-lab
---

Canonical page: [https://mimirwiki.com/ko/wiki/mini-frontier-lab](https://mimirwiki.com/ko/wiki/mini-frontier-lab)
