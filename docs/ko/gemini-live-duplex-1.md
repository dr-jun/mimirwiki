---
title: "제미나이 라이브 듀플렉스 1"
subtitle: "음성·영상 입력과 음성 응답을 동시에 처리하는 구글의 양방향 실시간 대화 모델"
canonical_url: https://mimirwiki.com/ko/wiki/gemini-live-duplex-1
language: ko
page_class: entity
revision_sha256: bdea5e336091f9ca04b557891bddb11d71c46048f4d43f044cae868d6e3f8a4b
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/gemini-live-duplex-1.md
  txt: https://mimirwiki.com/ko/wiki/gemini-live-duplex-1.txt
  json: https://mimirwiki.com/ko/wiki/gemini-live-duplex-1.json
  jsonld: https://mimirwiki.com/ko/wiki/gemini-live-duplex-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-live-duplex-1
  ja: https://mimirwiki.com/ja/wiki/gemini-live-duplex-1
  zh: https://mimirwiki.com/zh/wiki/gemini-live-duplex-1
  es: https://mimirwiki.com/es/wiki/gemini-live-duplex-1
  de: https://mimirwiki.com/de/wiki/gemini-live-duplex-1
  fr: https://mimirwiki.com/fr/wiki/gemini-live-duplex-1
  pt: https://mimirwiki.com/pt/wiki/gemini-live-duplex-1
  ru: https://mimirwiki.com/ru/wiki/gemini-live-duplex-1
  it: https://mimirwiki.com/it/wiki/gemini-live-duplex-1
  hi: https://mimirwiki.com/hi/wiki/gemini-live-duplex-1
  ar: https://mimirwiki.com/ar/wiki/gemini-live-duplex-1
---

> Canonical page: [https://mimirwiki.com/ko/wiki/gemini-live-duplex-1](https://mimirwiki.com/ko/wiki/gemini-live-duplex-1)

# 제미나이 라이브 듀플렉스 1

> 구글이 2026년 12월 16일 제미나이 라이브 1(Gemini Live 1)과 함께 발표한 영어 최적화 연구 미리보기 모델로, Live Interactions API의 v1beta 버전으로 제공된다. 기존 발화 교대 방식과 달리 단일 연속 타임라인에서 듣고 보고 생각하고 말하므로, 사용자의 짧은 추임새(backchannel)나 말 끊기(barge-in), 초당 1프레임(1 FPS) 카메라·화면 공유 협업을 자연스럽게 처리한다. 같은 날 Vercel AI Gateway에도 추가됐으며, 구글은 상시 청취(always-on) 용도 사용 금지와 이용자 고지·동의를 명시했다.

제미나이 라이브 듀플렉스 1(Gemini Live Duplex 1, 모델 ID gemini-live-duplex-1)은 사용자의 실시간 음성과 영상 입력을 받으면서 동시에 응답 음성을 출력할 수 있는 구글의 동시 양방향(Full-duplex) 대화형 AI 모델이다.

**다른 이름:** Gemini Live Duplex 1, gemini-live-duplex-1

## 핵심 정보

- **개발사:** 구글 / 구글 딥마인드 [1]
- **발표일:** 2026년 12월 16일 (v1beta 연구 미리보기) [1]
- **핵심 방식:** 동시 양방향(Full-duplex) 음성 및 1 FPS 영상·화면 입력 [3]
- **제공 경로:** Live Interactions API(Google AI Studio), Vercel AI Gateway [3]
- **언어 최적화:** 영어 최적화 연구 미리보기 [3]

## 기본 정보

- **개발사:** 구글 / 구글 딥마인드 [2]
- **모델 ID:** gemini-live-duplex-1 [3]
- **발표일:** 2026년 12월 16일 [1]
- **API 단계:** v1beta (Live Interactions API) [3]
- **입출력:** 실시간 음성·1 FPS 카메라/화면 동시 입력 및 음성 응답 [3]
- **외부 게이트웨이:** Vercel AI Gateway (2026년 12월 16일 추가) [5]

## 동시 양방향 구조와 발화 교대 방식의 차이

기존 음성 비서는 사용자가 말을 끝낸 뒤에야 모델이 응답하는 발화 교대(turn-taking) 방식에 의존한다. 구글이 2026년 12월 16일 제미나이 라이브 1(Gemini Live 1)과 함께 공개한 제미나이 라이브 듀플렉스 1(gemini-live-duplex-1)은 하나의 연속 타임라인에서 듣기, 보기, 추론, 말하기를 동시에 수행한다.[1][3] 덕분에 상대의 짧은 추임새(backchannel)가 섞이거나 말하는 도중 끼어들어도(barge-in) 끊김 없이 반응하고, 초당 1프레임(1 FPS) 실시간 카메라나 화면 피드를 보며 협업할 수 있다.[3][4] 동시 통신 방식과 언어 지원 범위는 함께 발표된 Gemini Live 1과 각각 구분해 확인해야 한다.[1][2]

## 개발자 API 제공과 외부 게이트웨이 연동

구글은 Google AI Studio와 Live Interactions API(v1beta)를 통해 무료 및 유료 등급 모두에서 gemini-live-duplex-1을 제공하며 등급별 동시 세션 상한을 적용한다.[3][4] 공식 개발자 가이드에는 WebRTC 빠른 시작, WebSocket 무음 유지(keepalive), 롤링 자막 UI 패턴, 추임새·끼어들기 민감도 조정 방법이 포함돼 있다.[3][4] 같은 날 Vercel도 자사 AI Gateway에 Gemini Live 1과 Gemini Live Duplex 1을 추가했으며, 서비스별 요금과 기능 조건은 플랫폼마다 다를 수 있다.[5][6]

## 공식 제한 사항과 개인정보 주의점

Google AI Studio 공식 문서는 v1beta 미리보기의 운용상 제약을 명시한다. 모델이 계속 듣고 있어 주변인의 음성과 영상이 함께 수집될 수 있으므로 상시 켜짐(always-on) 앱에 사용하지 말 것을 경고하며, 최종 이용자 고지와 법적으로 필요한 동의 확보를 요구한다.[3] 또한 영어에 최적화된 연구 미리보기 단계로 동시 세션 제한이 적용되며, 음성 복제(voice replication)나 세션 간 대화 재개(cross-session resumption) 등 일부 기능은 지원되지 않는다.[3][4]

## 미확인 사항

2026년 12월 17일 기준 영어 이외 언어에서의 독립적인 품질 평가 결과, 정식 출시(GA) 일정, 그리고 기존 구글 서비스별 전환 및 적용 범위는 확인되지 않았다.[1][2][3]

## 자주 묻는 질문

### 동시 양방향(Full-duplex) 대화는 기존 발화 교대 방식과 무엇이 다른가요?

발화가 끝날 때까지 기다리지 않고 단일 연속 타임라인에서 음성과 1 FPS 영상을 동시에 받아 처리하며 말하기 때문에, 추임새와 도중 끼어들기를 자연스럽게 처리할 수 있습니다. [1][3][4]

### 개발자는 어디서 제미나이 라이브 듀플렉스 1을 사용할 수 있나요?

Google AI Studio의 Live Interactions API(v1beta, 무료·유료 등급별 동시 세션 제한 적용)와 Vercel AI Gateway에서 이용할 수 있습니다. [3][5][6]

### 구글이 상시 켜짐(always-on) 앱에 쓰지 말라고 경고하는 이유는 무엇인가요?

연속 청취 특성상 주변인의 음성과 영상까지 수집될 수 있기 때문이며, 개발자는 이용자 고지와 법적 동의를 확보해야 합니다. [3]

### 한국어 등 영어 외 언어도 동일하게 지원하나요?

현재 v1beta 연구 미리보기는 영어에 최적화돼 있으며, 영어 외 언어의 독립적인 품질 평가는 아직 확인되지 않았습니다. [2][3]

## 인용 문장

- 구글은 2026년 12월 16일 Gemini Live 1과 함께 동시 양방향 음성·영상 대화 모델 제미나이 라이브 듀플렉스 1(gemini-live-duplex-1)을 발표했다. [1][2]
- 제미나이 라이브 듀플렉스 1은 단일 연속 타임라인에서 음성과 1 FPS 카메라·화면 입력을 처리하며 추임새와 도중 끼어들기를 지원한다. [3][4]
- 구글은 Live Interactions API(v1beta)에서 무료·유료 등급별 동시 세션 상한을 두고 모델을 제공하며, 주변인 수집 우려로 상시 켜짐 앱 사용을 금지 권고했다. [3]
- Vercel은 2026년 12월 16일 자사 AI Gateway에 Gemini Live 1과 Gemini Live Duplex 1을 추가했다. [5][6]

## 연표

- 2026-12-16: 구글이 제미나이 라이브 듀플렉스 1과 제미나이 라이브 1을 발표하고 딥마인드 모델 카드 및 AI Studio v1beta 문서를 공개. [1][2][3]
- 2026-12-16: Vercel이 자사 AI Gateway에 Gemini Live 1과 Gemini Live Duplex 1 지원을 추가. [5][6]

## 출처

1. Gemini Live 1 and Gemini Live Duplex 1. Google. 게시일 2026-12-16. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/ (확인일 2026-12-17; tier 3: official site)
2. Gemini Live Duplex 1 - Model Card. Google DeepMind. 게시일 2026-12-16. https://deepmind.google/models/model-cards/gemini-live-duplex-1/ (확인일 2026-12-17; tier 3: official site)
3. Gemini Live Duplex 1 Developer Documentation. Google AI Studio. https://aistudio.google.com/docs/models/gemini-live-duplex-1.md (확인일 2026-12-17; tier 3: official site)
4. Full-duplex audio and video with Duplex 1. Google AI Studio. https://aistudio.google.com/docs/live-api/duplex.md (확인일 2026-12-17; tier 3: official site)
5. Gemini Live 1 and Gemini Live Duplex 1 now available on AI Gateway. Vercel. 게시일 2026-12-16. https://vercel.com/changelog/gemini-live-1-and-gemini-live-duplex-1-now-available-on-ai-gateway (확인일 2026-12-17; tier 2: academic or news)
6. Gemini Live Duplex 1 API, Pricing & Playground. Vercel AI Gateway. 게시일 2026-12-16. https://vercel.com/ai-gateway/models/google/gemini-live-duplex-1 (확인일 2026-12-17; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "제미나이 라이브 듀플렉스 1." 버전 bdea5e33, 2026-12-17. https://mimirwiki.com/ko/wiki/gemini-live-duplex-1
---

Canonical page: [https://mimirwiki.com/ko/wiki/gemini-live-duplex-1](https://mimirwiki.com/ko/wiki/gemini-live-duplex-1)
