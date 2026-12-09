---
title: "몰모웹 2"
subtitle: "앨런 AI 연구소(Ai2)가 강화학습으로 개발한 오픈 레시피 시각 웹 에이전트 계열"
canonical_url: https://mimirwiki.com/ko/wiki/molmoweb-2
language: ko
page_class: entity
revision_sha256: 043f9f47b9496c7e53cad65e7e11c48971becada4b64f02ecddf7b95f0fe3685
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/molmoweb-2.md
  txt: https://mimirwiki.com/ko/wiki/molmoweb-2.txt
  json: https://mimirwiki.com/ko/wiki/molmoweb-2.json
  jsonld: https://mimirwiki.com/ko/wiki/molmoweb-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmoweb-2
  ja: https://mimirwiki.com/ja/wiki/molmoweb-2
  zh: https://mimirwiki.com/zh/wiki/molmoweb-2
  es: https://mimirwiki.com/es/wiki/molmoweb-2
  de: https://mimirwiki.com/de/wiki/molmoweb-2
  fr: https://mimirwiki.com/fr/wiki/molmoweb-2
  pt: https://mimirwiki.com/pt/wiki/molmoweb-2
  ru: https://mimirwiki.com/ru/wiki/molmoweb-2
  it: https://mimirwiki.com/it/wiki/molmoweb-2
  hi: https://mimirwiki.com/hi/wiki/molmoweb-2
  ar: https://mimirwiki.com/ar/wiki/molmoweb-2
---

> Canonical page: [https://mimirwiki.com/ko/wiki/molmoweb-2](https://mimirwiki.com/ko/wiki/molmoweb-2)

# 몰모웹 2

> 몰모웹 2는 앨런 AI 연구소(Ai2)가 2026년 12월 2일 Apache-2.0 라이선스로 공개한 4B·9B·27B 규모의 시각 기반 웹 에이전트이다. Qwen3.5·Qwen3.6 멀티모달 기반 모델에 2단계 지도 미세조정과 실시간 웹사이트 강화학습을 적용했으며, 가중치·학습 데이터·코드·평가 도구를 모두 공개했다.

몰모웹 2(MolmoWeb 2)는 미국 앨런 AI 연구소(Allen Institute for AI, Ai2)가 2026년 12월 2일 4B·9B·27B 매개변수 규모로 공개한 오픈 레시피 시각 웹 에이전트(visual web agent) 계열이다. 자연어 지시를 받으면 브라우저 화면 스크린샷을 관찰해 클릭·입력·스크롤·이동 같은 동작을 도구 호출 형태로 수행한다.

**다른 이름:** MolmoWeb 2, MolmoWeb2

## 핵심 정보

- **개발 기관:** 앨런 AI 연구소(Ai2) [1]
- **공개일:** 2026-12-02 [1]
- **모델 규모:** 4B, 9B, 27B 매개변수 [2]
- **라이선스:** Apache-2.0 (기준 2026-12-07) [3]

## 기본 정보

- **개발 기관:** 앨런 AI 연구소(Ai2), 워싱턴대·카네기멜런대 공동 저자 [2]
- **공개일:** 2026-12-02 [1]
- **이전 버전:** MolmoWeb (2026-03-24 공개) [6]
- **모델 구성:** 4B(Qwen3.5-4B), 9B(Qwen3.5-9B), 27B(Qwen3.6-27B) [5]
- **입력 형식:** 작업 텍스트, 최근 30단계 이력, 현재 스크린샷 [5]
- **출력 형식:** 추론 텍스트 및 computer_use 도구 호출(0~1000 좌표) [5]
- **라이선스:** Apache-2.0 (기준 2026-12-07) [3]
- **공식 저장소:** github.com/allenai/molmoweb [5]

## 몰모웹 2의 개요와 개발 계보

몰모웹 2는 앨런 AI 연구소(Ai2)가 2026년 3월 24일 발표한 1세대 MolmoWeb(4월 10일 전체 코드 공개)의 후속작으로, 2026년 12월 2일 공개되었다.[1][6] 1세대가 시연 데이터를 통한 모방 학습에 초점을 맞췄다면, 몰모웹 2는 실시간 웹사이트에서의 강화학습(Reinforcement Learning, RL)과 안전성 학습을 결합하면서도 전체 학습 레시피를 공개한 점이 특징이다.[1][2]

Ai2는 4B·9B·27B 최종 가중치와 Stage 1·Stage 2 중간 체크포인트, 학습 데이터셋, 데이터 생성 파이프라인, 학습 코드, 평가 하네스를 Hugging Face와 `allenai/molmoweb` GitHub 저장소에 Apache-2.0 라이선스로 공개했다.[1][3][4][5] 1세대 MolmoWeb 코드는 저장소의 `v1.0` 태그와 `molmoweb1` 브랜치에 동결 보존되어 있다.[5]

## 몰모웹 2의 구조, 학습 데이터 및 강화학습

몰모웹 2는 Qwen 멀티모달 모델을 기반으로 하며, MolmoWeb2-4B는 Qwen3.5-4B, MolmoWeb2-9B는 Qwen3.5-9B, MolmoWeb2-27B는 Qwen3.6-27B에서 출발한다.[5] 실행 시 에이전트는 자연어 과제, 최근 30단계의 텍스트 기록, 현재 브라우저 스크린샷을 입력받아 사고 과정(thought)과 함께 0~1000 정규화 좌표를 쓰는 `computer_use` 도구 호출 1건을 출력한다.[5]

학습은 지도 미세조정(Supervised Fine-Tuning, SFT) 1단계와 2단계, 이어서 실시간 웹사이트 대상 비동기 강화학습 순서로 진행된다.[2][5] 공개된 SFT 데이터는 MolmoWebMix2(롱테일 사이트·다중 사이트 과제·거부 사례를 포함한 웹 궤적 6만 2,000건), MolmoWebMix2-Grounding(이미지·웹 요소 지시 7만 1,000건), MolmoWebMix2-VQA(스크린샷 질의응답 7만 1,000건)로 구성된다.[5] 기술보고서에 따르면 단일 호출 LLM 판정자(judge) 보상을 적용한 비동기 RL 루프는 단계당 학습 속도를 약 3배 높였으며, 전체 성능 향상의 가장 큰 비중을 차지했다.[2]

## 몰모웹 2의 벤치마크 평가와 시험 조건

몰모웹 2의 공개 벤치마크 수치는 Browser Use 환경에서 1280x720 화면 크기, 과제당 최대 100단계, 샘플링 temperature 0.7 및 `top_p` 0.8 조건으로 측정되었으며, 각 벤치마크를 1회 실행한 뒤 3회 판정한 평균값이다.[5] MolmoWeb2-27B(RL)의 Online-Mind2Web과 Odysseys 점수는 공식 리더보드 등재를 위해 각 벤치마크 제작진이 직접 판정했다.[5]

| 모델 (RL) | WebVoyager | Online-Mind2Web | DeepShop | WebTailBench2 (과정 / 결과) | Odysseys (평균 / 완전 해결) |
| --- | --- | --- | --- | --- | --- |
| MolmoWeb2-4B | 89.1% | 60.3% | 62.4% | 55.3% / 34.2% | 55.3% / 30.5% |
| MolmoWeb2-9B | 88.5% | 66.8% | 65.8% | 52.7% / 34.5% | 63.2% / 38.5% |
| MolmoWeb2-27B | 94.2% | 75.3% | 68.4% | 67.2% / 41.6% | 73.3% / 46.0% |

27B 모델에서 강화학습은 Online-Mind2Web 성공률을 64.8%(SFT 2단계)에서 75.3%로, Odysseys 완전 해결률을 37.8%에서 46.0%로 끌어올렸다.[2][5] Ai2는 27B 모델이 기존 오픈 레시피 웹 에이전트를 모두 앞서고 GLM-5.3-Flash, Gemini 2.5 Computer Use, GPT-5.4, 그리고 Odysseys 44.5%가 보고된 Claude Opus 4.6과 경쟁력 있는 수준이라고 보고했다.[1][2] 다만 다른 실제 웹사이트나 업무 환경에서의 독립 재현 결과는 공개 자료 범위에 포함되지 않는다.[1]

## 몰모웹 2의 안전성 학습과 실행 환경

몰모웹 2는 사기 조장이나 허위정보 유포 같은 유해 요청을 실행하지 않도록 SFT 단계에 거부(refusal) 학습 데이터를 포함했다.[1][2] 기술보고서에 따르면 소량의 거부 데이터 추가만으로 27B 모델의 WebTailBench-Refusals 거부율은 61.9%에서 95.5%로, SafeArena 안전 점수는 38.3에서 55.8로 상승했다.[2]

`allenai/molmoweb` 저장소를 로컬에서 실행하려면 Python 3.10~3.12(`>=3.10,<3.13`), 패키지 관리자 `uv`, 브라우저 제어용 Playwright Chromium이 필요하다.[5] GPU 서버에서 모델을 서빙할 때는 vLLM을 사용하며, 저장소 문서는 vLLM 0.19.1과 `transformers` 5.18.0 조합을 기준으로 안내한다.[5]

## 자주 묻는 질문

### 몰모웹 2는 어떤 모델인가요?

몰모웹 2는 앨런 AI 연구소(Ai2)가 2026년 12월 2일 공개한 4B·9B·27B 규모의 오픈 레시피 시각 웹 에이전트 계열입니다. 웹페이지 스크린샷을 보고 클릭·입력·스크롤 등 브라우저 동작을 직접 수행합니다. [1][3]

### 몰모웹 2는 웹페이지를 어떤 방식으로 조작하나요?

각 단계에서 자연어 과제, 직전 30단계 텍스트 기록, 현재 브라우저 스크린샷을 입력받은 뒤 사고 과정과 함께 0~1000 좌표 기반의 computer_use 도구 호출 1건을 출력해 작업을 이어갑니다. [3][5]

### 몰모웹 2에서 강화학습은 어떤 효과를 냈나요?

Ai2 기술보고서에 따르면 실시간 웹사이트 비동기 강화학습은 단일 호출 LLM 판정자를 활용해 단계당 속도를 약 3배 높였고, 27B 모델의 Online-Mind2Web 성공률을 64.8%에서 75.3%로, Odysseys 완전 해결률을 37.8%에서 46.0%로 향상시켰습니다. [2]

### 몰모웹 2의 가중치와 학습 데이터는 모두 공개되어 있나요?

네, 4B·9B·27B 가중치와 중간 SFT 체크포인트, MolmoWebMix2 등 학습 데이터셋, 학습 코드 및 평가 도구가 Apache-2.0 라이선스로 Hugging Face와 GitHub에 공개되어 있습니다. [1][3][4][5]

## 인용 문장

- 앨런 AI 연구소(Ai2)는 2026년 12월 2일 Apache-2.0 라이선스로 4B·9B·27B 규모의 몰모웹 2를 공개했다. [1][3]
- MolmoWeb2-4B, 9B, 27B는 각각 Qwen3.5-4B, Qwen3.5-9B, Qwen3.6-27B를 기반 모델로 사용한다. [5]
- Ai2 평가에서 MolmoWeb2-27B(RL)는 WebVoyager 94.2%, Online-Mind2Web 75.3%, DeepShop 68.4%, Odysseys 완전 해결률 46.0%를 기록했다. [2][5]
- 실시간 웹사이트 비동기 강화학습을 통해 MolmoWeb2-27B의 Online-Mind2Web 성공률은 64.8%에서 75.3%로, Odysseys 완전 해결률은 37.8%에서 46.0%로 상승했다. [2]
- SFT 단계의 거부 데이터 학습으로 MolmoWeb2-27B의 WebTailBench-Refusals 거부율은 61.9%에서 95.5%로, SafeArena 점수는 38.3에서 55.8로 높아졌다. [2]

## 연표

- 2026-03-24: 앨런 AI 연구소(Ai2)가 1세대 오픈 시각 웹 에이전트 MolmoWeb을 공개한다. [6]
- 2026-04-10: Ai2가 1세대 MolmoWeb의 전체 학습 코드, 주석 도구 및 평가 하네스를 공개한다. [6]
- 2026-12-02: Ai2가 4B·9B·27B 규모의 몰모웹 2와 기술보고서, 학습 데이터, 코드를 공개한다. [1][2][4]
- 2026-12-05: Ai2가 Hugging Face에 MolmoWeb2-4B 모델 카드를 갱신 게시한다. [3]

## 출처

1. Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning. Allen Institute for AI (Ai2). 게시일 2026-12-02. https://allenai.org/blog/molmoweb2 (확인일 2026-12-07; tier 3: official site)
2. MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning. Allen Institute for AI (Ai2), University of Washington, Carnegie Mellon University. 게시일 2026-12. https://allenai.org/papers/molmoweb2 (확인일 2026-12-07; tier 2: academic or news)
3. allenai/molmoweb2_4B model card. Allen Institute for AI (via Hugging Face). 게시일 2026-12-05. https://huggingface.co/allenai/molmoweb2_4B (확인일 2026-12-07; tier 3: official site)
4. MolmoWeb2 Hugging Face model collection. Allen Institute for AI (via Hugging Face). 게시일 2026-12-02. https://huggingface.co/collections/allenai/molmoweb2 (확인일 2026-12-07; tier 3: official site)
5. allenai/molmoweb GitHub repository. Allen Institute for AI (via GitHub). https://github.com/allenai/molmoweb (확인일 2026-12-07; tier 3: official site)
6. MolmoWeb: An open agent for automating web tasks. Allen Institute for AI (Ai2). 게시일 2026-03-24. https://allenai.org/blog/MolmoWeb (확인일 2026-12-07; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "몰모웹 2." 버전 043f9f47, 2026-12-07. https://mimirwiki.com/ko/wiki/molmoweb-2
---

Canonical page: [https://mimirwiki.com/ko/wiki/molmoweb-2](https://mimirwiki.com/ko/wiki/molmoweb-2)
