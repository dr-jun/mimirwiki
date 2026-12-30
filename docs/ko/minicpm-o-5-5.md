---
title: "MiniCPM-o 5.5(미니CPM-o)"
subtitle: "보고 들으면서 동시에 말하는 공개 AI 모델"
canonical_url: https://mimirwiki.com/ko/wiki/minicpm-o-5-5
language: ko
page_class: entity
revision_sha256: 6837f4c2871dac91b0aea514e8a96800df5139df913505141382f8eecc73239f
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/minicpm-o-5-5.md
  txt: https://mimirwiki.com/ko/wiki/minicpm-o-5-5.txt
  json: https://mimirwiki.com/ko/wiki/minicpm-o-5-5.json
  jsonld: https://mimirwiki.com/ko/wiki/minicpm-o-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/minicpm-o-5-5
  ja: https://mimirwiki.com/ja/wiki/minicpm-o-5-5
  zh: https://mimirwiki.com/zh/wiki/minicpm-o-5-5
  es: https://mimirwiki.com/es/wiki/minicpm-o-5-5
  de: https://mimirwiki.com/de/wiki/minicpm-o-5-5
  fr: https://mimirwiki.com/fr/wiki/minicpm-o-5-5
  pt: https://mimirwiki.com/pt/wiki/minicpm-o-5-5
  ru: https://mimirwiki.com/ru/wiki/minicpm-o-5-5
  it: https://mimirwiki.com/it/wiki/minicpm-o-5-5
  hi: https://mimirwiki.com/hi/wiki/minicpm-o-5-5
  ar: https://mimirwiki.com/ar/wiki/minicpm-o-5-5
---

> Canonical page: [https://mimirwiki.com/ko/wiki/minicpm-o-5-5](https://mimirwiki.com/ko/wiki/minicpm-o-5-5)

# MiniCPM-o 5.5(미니CPM-o)

> MiniCPM-o 5.5는 동시에 듣고 말하는 AI 모델로, 2026년 12월 29일부터 모델 파일을 아파치 2.0 라이선스로 무료로 쓸 수 있다. 사람이 말을 끊거나 요청을 바꾸면 MiniCPM-o 5.5는 바로 반응하고, 말하는 도중에 검색 같은 도구를 쓴다. 매개변수(모델이 배운 값)는 350억 개이고 한 번에 약 30억 개만 쓴다. 제작사는 M4 아이패드에서도 돌아간다고 설명한다. 공식 지원 언어로는 영어와 중국어만 적혀 있다.

MiniCPM-o 5.5는 카메라 영상과 소리를 계속 받아들이면서 동시에 말하고 다른 프로그램을 쓰는 공개 AI 모델이다. 칭화대 자연어처리 연구진(THUNLP)과 중국 AI 기업 모델베스트(ModelBest)가 함께 만드는 MiniCPM-o 시리즈의 새 버전이다. 모델베스트는 2026년 12월 23일 API를 먼저 열었고, 오픈BMB(OpenBMB)는 12월 29일 아파치 2.0 라이선스로 모델 파일을 공개했다.

**다른 이름:** MiniCPM-o-5_5, OpenBMB MiniCPM-o, ModelBest MiniCPM-o 5.5, 미니CPM-o 5.5

## 핵심 정보

- **API 공개일:** 2026년 12월 23일 [1]
- **모델 파일 공개일:** 2026년 12월 29일 (허깅페이스·모델스코프) [1]
- **라이선스:** 아파치 2.0(Apache 2.0) 무료 공개 [2]
- **모델 크기:** 전체 매개변수 350억 개, 한 번에 쓰는 것 약 30억 개(35B-A3B MoE) [6]
- **공식 표시 언어:** 영어, 중국어 (기준 2026-12-30) [2]
- **제공 파일 형식:** BF16, GGUF, GPTQ, AWQ, INT4 [2]

## 기본 정보

- **개발 주체:** 칭화대 THUNLP·모델베스트(OpenBMB) [6]
- **API 공개일:** 2026-12-23 [1]
- **모델 파일 공개일:** 2026-12-29 [1]
- **라이선스:** 아파치 2.0(Apache 2.0) [2]
- **모델 구조:** 35B-A3B 전문가 혼합(MoE) [1]
- **전체 매개변수:** 350억 개 [6]
- **동시 활성 매개변수:** 약 30억 개 [6]
- **문맥 길이:** 256K 토큰 (시나 보도 기준) [7]
- **공식 표시 언어:** 영어, 중국어 [2]
- **파일 형식:** BF16, GGUF, GPTQ, AWQ, INT4 [2]
- **기기 메모리 목표:** 최적화 후 7.58GiB (기존 42.4GiB 대비, 제작사 발표) [1]
- **연계 데스크톱 앱:** CPM-o Desktop (아파치 2.0) [5]

## MiniCPM-o 5.5의 개요와 기본 정보

MiniCPM-o 5.5는 카메라 영상과 음성을 실시간으로 받아들이면서 동시에 말하고 도구를 호출하는 공개 AI 모델이다.[1][2] 중국 칭화대 자연어처리 연구실(THUNLP)과 AI 기업 모델베스트(ModelBest)가 오픈BMB(OpenBMB) 프로젝트로 개발했다.[1][6] 제작사는 MiniCPM-o 5.5를 세계 최초의 네이티브 전이중 옴니모달 에이전트 모델이라고 부른다.[1][6]

모델베스트는 2026년 12월 23일 테크데이(TechDay) 행사에서 MiniCPM-o 5.5를 발표하고 API와 온라인 시연을 먼저 열었다.[1][6] 이어 오픈BMB는 2026년 12월 29일 누구나 내려받을 수 있는 모델 파일과 설치 안내서를 공개했다.[1] 판데일리(Pandaily)와 시나(Sina)의 12월 24일 기사는 파일 공개 전에 쓰여 API 출시만 다루었다.[6][7] 아래 표는 2026년 12월 30일 기준 공식 저장소와 보도에 나온 기본 정보다.[1][2][6]

| 항목 | 내용 |
| --- | --- |
| API 공개 | 2026년 12월 23일 |
| 모델 파일 공개 | 2026년 12월 29일 |
| 라이선스 | 아파치 2.0(Apache 2.0) |
| 크기 | 전체 350억 개, 한 번에 쓰는 것 약 30억 개 |
| 표시된 언어 | 영어, 중국어 |
| 파일 형식 | BF16, GGUF, GPTQ, AWQ, INT4 |

매개변수(parameter)는 AI 모델이 학습을 통해 내부에 저장해 둔 숫자 값을 뜻한다.[6] MiniCPM-o 5.5는 전체 매개변수 350억 개 가운데 한 번에 약 30억 개만 켜서 계산하는 전문가 혼합(MoE) 구조를 쓴다.[6][7] 시나 보도에 따르면 MiniCPM-o 5.5는 최대 256K 토큰의 대화 문맥을 기억할 수 있다.[7]

## MiniCPM-o 5.5의 동시 청취·발화와 도구 실행

MiniCPM-o 5.5는 전화 통화처럼 두 사람이 동시에 말하고 들을 수 있는 방식인 전이중(full-duplex) 대화를 지원한다.[1][2] 기존 음성 AI는 대부분 사람이 말을 끝낼 때까지 기다렸다가 답을 만들었다.[2][7] MiniCPM-o 5.5는 자신이 말하는 중에도 카메라 화면과 마이크 소리를 계속 받아들이며 외부 도구를 실행한다.[1][2]

오픈BMB는 MiniCPM-o 5.5가 옴니에이전트 플로(OmniAgent-Flow) 구조로 작동한다고 설명한다.[1][2] 이 구조는 시분할 다중화(TDM, 1초를 잘게 쪼개 영상·음성·추론·도구 호출을 번갈아 처리하는 방식)를 써서 모든 작업을 한 시간축에 묶는다.[1][2] 사용자가 말을 끊거나 요청을 바꾸면 MiniCPM-o 5.5는 도구 실행을 기다리지 않고 즉시 대응한다.[1][2] 판데일리는 이전 버전 MiniCPM-o 4.5도 보고 듣고 말하는 일을 동시에 했으며, MiniCPM-o 5.5에는 실시간 추론과 도구 호출이 더해졌다고 전했다.[6]

개발자는 듀플렉스(DuFlex) 설정 도구로 MiniCPM-o 5.5가 무엇을 감시하고 언제 말할지 세부 규칙을 정할 수 있다.[1][2][6] 오래 걸리는 작업은 오픈BMB가 함께 공개한 데스크톱 앱 CPM-o 데스크톱(CPM-o Desktop)이 처리한다.[5] CPM-o 데스크톱은 앞단에서 MiniCPM-o 5.5가 실시간 음성 대화를 이어 가도록 한다.[1][5] 뒷단에서는 에이전트버스(AgentBus)가 코덱스(Codex)와 클로드 코드(Claude Code)에 오래 걸리는 작업을 맡긴다.[1][5]

## MiniCPM-o 5.5의 기기 실행과 추론 환경

오픈BMB는 MiniCPM-o 5.5를 개인 기기와 서버 모두에서 돌릴 수 있도록 최적화했다고 설명한다.[1][2] 양자화(quantization)는 모델 내부의 숫자를 더 작은 단위로 압축해 메모리 사용량을 줄이고 속도를 높이는 기술이다.[2][3] 오픈BMB는 선행 전문가 스케줄링 2.0(LES 2.0)과 양자화 최적화를 통해 메모리 사용량을 42.4GiB에서 7.58GiB로 82% 줄였다고 밝혔다.[1][2]

오픈BMB는 반응을 정하는 시간(느린 5% 기준인 P95 지연 시간)도 2.28초에서 0.88초로 줄었다고 적는다.[1][2] 제작사는 이 최적화 덕분에 MiniCPM-o 5.5가 M4 아이패드 안에서 실시간으로 돌아간다고 설명한다.[1][2] CPM-o 데스크톱 저장소는 애플 실리콘 맥의 Q4_K_M 원클릭 실행에 통합 메모리 32GB를 권장한다.[5] 이 설정에서 모델 파일 내려받기 용량은 약 23GiB다.[5] 허깅페이스 GGUF 저장소는 Q4_K_M 21.2GB, Q8_0 36.9GB, 압축하지 않은 F16 69.4GB 파일을 제공한다.[3]

오픈BMB는 서버용 실행 도구로 vLLM, vLLM-Omni, SGLang-Omni를 공식 안내한다.[1][2] 오픈BMB는 개인 PC와 기기 실행용으로 llama.cpp, llama.cpp-omni, 트랜스포머스(Transformers)를 지원한다.[1][2] 독립 추론 엔진 vLLM의 지원 모델 페이지에는 openbmb/MiniCPM-o-5_5가 글 출력(text output) 지원으로 올라가 있다.[4] 오픈BMB는 화웨이 어센드, 인텔, AMD, 메타X, 허우모 AI, 칼큘렛 칩을 출시 첫날부터 지원하고 플래그OS(FlagOS)로 다른 칩도 지원한다고 밝혔다.[1]

## 제작사가 공개한 MiniCPM-o 5.5 시험 점수

오픈BMB는 깃허브와 허깅페이스 페이지에 MiniCPM-o 5.5의 성능 시험 점수를 공개했다.[1][2] 아래 표의 숫자는 모두 제작사가 직접 잰 값이며, 제작사는 이를 1,000억 매개변수 미만 옴니모달 모델 중 최고 수준이라고 부른다.[1][2]

| 시험 | MiniCPM-o 5.5 | 비교한 모델 |
| --- | --- | --- |
| Omni-StreamingEval | 76.6 | Doubao-Seed-Realtime-1.0 61.5 |
| FDB v1.5 | 86.4 | GPT-Live-1 80.1 |
| FDB v3 | 60.0 | Gemini 4 Live 59.0 |

2026년 12월 23일 테크데이 발표 당시 공개된 점수는 두 시험에서 12월 29일 저장소 수치와 조금 달랐다.[6][7] 판데일리와 시나는 12월 23일 발표 기준으로 Omni-StreamingEval 75.1점, FDB v1.5 88.3점, FDB v3 60%를 보도했다.[6][7] 판데일리는 제작사 자체 도구 호출 시험인 OmniLiveAct에서 37점, 음성 에이전트 시험 tau-Voice에서 87.7점을 받았다는 발표 내용도 전했다.[6]

시나는 모델베스트가 MiniCPM-o 5.5를 같은 크기의 시각-언어 모델인 MiniCPM-V 4.7과 비교한 자체 평가 결과도 보도했다.[7] 이 평가에서 MiniCPM-o 5.5는 시각 이해 평균 70.8점, 언어 능력 평균 79.4점을 기록했다.[7]

## MiniCPM-o 5.5 라이선스, 내려받기, 지원 언어

오픈BMB는 MiniCPM-o 5.5의 코드와 모델 파일을 아파치 2.0(Apache 2.0) 라이선스로 배포한다.[1][2] 라이선스(license)는 소프트웨어를 법적으로 어떻게 써도 되는지 정한 이용 규칙이다.[1][2] 아파치 2.0은 출처 표시 조건을 지키면 개인·연구·상업 용도로 무료 사용을 허가한다.[1][2] 함께 공개된 CPM-o 데스크톱 역시 아파치 2.0 라이선스를 따른다.[5]

사용자는 허깅페이스(Hugging Face)와 모델스코프(ModelScope)에서 모델 파일을 내려받고, 깃허브(GitHub)에서 코드와 설명서를 볼 수 있다.[1][2] 오픈BMB는 원본 정밀도인 BF16 외에 GGUF, GPTQ, AWQ, INT4 네 가지 양자화 형식을 함께 제공한다.[2][3] 오픈BMB는 글과 이미지만 처리하는 보조 추론 모델 DSpark도 BF16 형식으로 올렸으나, DSpark는 전이중 대화를 지원하지 않는다.[2]

허깅페이스의 openbmb/MiniCPM-o-5_5 공식 언어 표시에는 영어와 중국어만 있다.[2] 모델 카드의 공식 언어 목록에 한국어는 표시돼 있지 않다.[2] 별도로 연계 앱인 CPM-o 데스크톱의 화면 메뉴는 중국어 간체, 영어, 프랑스어, 러시아어, 일본어, 한국어 여섯 가지 언어를 기본 제공한다.[5]

## 자주 묻는 질문

### MiniCPM-o 5.5는 무엇인가요?

MiniCPM-o 5.5는 칭화대 연구진과 모델베스트가 개발해 오픈BMB로 공개한 전이중 옴니모달 AI 모델입니다. 카메라 영상과 음성을 계속 받아들이면서 동시에 말하고 검색 같은 외부 도구를 호출할 수 있습니다. [1][6]

### MiniCPM-o 5.5는 무료로 쓸 수 있나요?

MiniCPM-o 5.5의 코드와 모델 파일은 2026년 12월 29일부터 아파치 2.0 라이선스로 무료 공개돼 누구나 내려받아 쓸 수 있습니다. 아파치 2.0 라이선스는 조건을 지키면 상업적 이용까지 허용하며, 12월 23일에 먼저 열린 온라인 API와는 별도로 직접 설치해 쓸 수 있습니다. [1][2]

### MiniCPM-o 5.5는 어디에서 내려받나요?

MiniCPM-o 5.5 모델 파일은 허깅페이스(openbmb/MiniCPM-o-5_5 및 GGUF 저장소)와 모델스코프에서 받을 수 있습니다. 오픈BMB는 코드와 안내서를 깃허브 OpenBMB/MiniCPM-o에서, 데스크톱 앱을 OpenBMB/CPM-o-Desktop에서 제공합니다. [1][2][3][5]

### MiniCPM-o 5.5는 아이패드나 노트북에서도 돌아가나요?

제작사 오픈BMB는 LES 2.0과 양자화로 메모리를 7.58GiB까지 줄여 M4 아이패드에서도 MiniCPM-o 5.5가 돌아간다고 설명합니다. 애플 실리콘 맥 노트북이나 데스크톱에서는 CPM-o 데스크톱 기준 Q4_K_M 파일 실행에 통합 메모리 32GB를 권장합니다. [1][2][5]

### MiniCPM-o 5.5는 GPT-Live-1이나 Gemini 4 Live와 비교하면 어떤가요?

제작사가 직접 잰 깃허브·허깅페이스 점수에서 MiniCPM-o 5.5는 FDB v1.5 86.4점으로 GPT-Live-1(80.1점)을 앞섰습니다. 같은 제작사 측정에서 MiniCPM-o 5.5는 FDB v3 60.0점으로 Gemini 4 Live(59.0점)보다 높았습니다. Omni-StreamingEval에서는 MiniCPM-o 5.5가 76.6점, Doubao-Seed-Realtime-1.0이 61.5점을 받았습니다. [1][2]

### MiniCPM-o 5.5는 한국어를 지원하나요?

MiniCPM-o 5.5의 허깅페이스 공식 언어 표시에는 영어와 중국어만 있으며 한국어는 올라가 있지 않습니다. 다만 별도 데스크톱 프로그램인 CPM-o 데스크톱의 화면 메뉴에는 한국어를 포함한 여섯 가지 언어가 기본 들어 있습니다. [2][5]

## 인용 문장

- 모델베스트는 2026년 12월 23일 MiniCPM-o 5.5 API를 공개했고, 오픈BMB는 12월 29일 내려받을 수 있는 모델 파일을 공개했다. [1][6]
- MiniCPM-o 5.5는 칭화대 THUNLP 연구진과 모델베스트가 개발했으며 아파치 2.0 라이선스로 배포된다. [1][2][6]
- MiniCPM-o 5.5는 전체 매개변수 350억 개 중 한 번에 약 30억 개만 쓰는 35B-A3B 전문가 혼합(MoE) 구조를 사용한다. [1][6]
- 오픈BMB는 LES 2.0과 양자화 최적화로 MiniCPM-o 5.5의 메모리 사용량을 42.4GiB에서 7.58GiB로, P95 반응 결정 시간을 2.28초에서 0.88초로 줄여 M4 아이패드에서 실행된다고 설명한다. [1][2]
- 제작사가 깃허브와 허깅페이스에 공개한 자체 시험 점수에서 MiniCPM-o 5.5는 Omni-StreamingEval 76.6점, FDB v1.5 86.4점, FDB v3 60.0점을 기록했다. [1][2]
- 오픈BMB는 허깅페이스와 모델스코프에서 MiniCPM-o 5.5를 BF16, GGUF, GPTQ, AWQ, INT4 형식으로 배포한다. [2][3]
- 독립 추론 엔진 vLLM의 공식 지원 모델 페이지에는 openbmb/MiniCPM-o-5_5가 글 출력 지원으로 등재돼 있다. [4]
- 허깅페이스 openbmb/MiniCPM-o-5_5 모델 카드의 공식 언어 표시에는 영어와 중국어만 들어 있다. [2]

## 연표

- 2026-12-23: 모델베스트가 테크데이 행사에서 MiniCPM-o 5.5를 발표하고 API와 온라인 시연을 공개한다. [1][6][7]
- 2026-12-24: 판데일리와 시나가 MiniCPM-o 5.5 테크데이 발표 내용과 제작사 시험 점수를 보도한다. [6][7]
- 2026-12-29: 오픈BMB가 허깅페이스와 모델스코프에 MiniCPM-o 5.5 모델 파일을 아파치 2.0 라이선스로 공개한다. [1][2][5]
- 2026-12-30: CPM-o 데스크톱이 애플 실리콘 맥용 Q4_K_M 원클릭 설치와 맥OS 화면 조작 기능 LivePilot을 추가한다. [5]

## 출처

1. GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while thinking and acting.. OpenBMB. https://github.com/OpenBMB/MiniCPM-o (확인일 2026-12-30; tier 3: official site)
2. openbmb/MiniCPM-o-5_5. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5 (확인일 2026-12-30; tier 3: official site)
3. openbmb/MiniCPM-o-5_5-gguf. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf (확인일 2026-12-30; tier 3: official site)
4. Supported Models. vLLM. https://docs.vllm.ai/en/latest/models/supported_models/ (확인일 2026-12-30; tier 3: official site)
5. GitHub - OpenBMB/CPM-o-Desktop: CPM-o Desktop: an open-source full-duplex omni agent harness for MiniCPM-o 5.5 and other omni models.. OpenBMB. https://github.com/OpenBMB/CPM-o-Desktop (확인일 2026-12-30; tier 3: official site)
6. ModelBest Unveils MiniCPM-o 5.5, a Native Full-Duplex Omnimodal Agent With Mid-Conversation Tool Use. Pandaily. 게시일 2026-12-24. https://pandaily.com/modelbest-minicpm-o-5-5-native-full-duplex-omnimodal-agent (확인일 2026-12-30; tier 2: academic or news)
7. 面壁智能MiniCPM-o 5.5亮相，全双工AI迈入原生智能体时代. Sina. 게시일 2026-12-24. https://cj.sina.com.cn/articles/view/3996876140/ee3b7d6c001018dck (확인일 2026-12-30; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "MiniCPM-o 5.5(미니CPM-o)." 버전 6837f4c2, 2026-12-30. https://mimirwiki.com/ko/wiki/minicpm-o-5-5
---

Canonical page: [https://mimirwiki.com/ko/wiki/minicpm-o-5-5](https://mimirwiki.com/ko/wiki/minicpm-o-5-5)
