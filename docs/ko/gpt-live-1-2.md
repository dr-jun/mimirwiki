---
title: "GPT-Live-1.2"
subtitle: "실시간 양방향 음성·카메라 영상·화면 공유를 처리하는 오픈AI 대화 모델"
canonical_url: https://mimirwiki.com/ko/wiki/gpt-live-1-2
language: ko
page_class: entity
revision_sha256: a2851b567c7d569d07e442efac74f8a141e47a0231c06ee373656a0d793bc1b9
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/gpt-live-1-2.md
  txt: https://mimirwiki.com/ko/wiki/gpt-live-1-2.txt
  json: https://mimirwiki.com/ko/wiki/gpt-live-1-2.json
  jsonld: https://mimirwiki.com/ko/wiki/gpt-live-1-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-live-1-2
  ja: https://mimirwiki.com/ja/wiki/gpt-live-1-2
  zh: https://mimirwiki.com/zh/wiki/gpt-live-1-2
  es: https://mimirwiki.com/es/wiki/gpt-live-1-2
  de: https://mimirwiki.com/de/wiki/gpt-live-1-2
  fr: https://mimirwiki.com/fr/wiki/gpt-live-1-2
  pt: https://mimirwiki.com/pt/wiki/gpt-live-1-2
  ru: https://mimirwiki.com/ru/wiki/gpt-live-1-2
  it: https://mimirwiki.com/it/wiki/gpt-live-1-2
  hi: https://mimirwiki.com/hi/wiki/gpt-live-1-2
  ar: https://mimirwiki.com/ar/wiki/gpt-live-1-2
---

> Canonical page: [https://mimirwiki.com/ko/wiki/gpt-live-1-2](https://mimirwiki.com/ko/wiki/gpt-live-1-2)

# GPT-Live-1.2

> GPT-Live-1.2는 2026년 12월 18일 오픈AI가 공개한 실시간 대화형 AI 모델로, 카메라 영상과 휴대폰 화면 공유를 음성 대화와 동시에 처리한다. ChatGPT 유료 요금제·Codex·Dots와 API(`v1/live/sessions`)에서 제공되며, API 요금은 음성 활성 분당 0.05달러, 영상 포함 분당 0.07달러다. Free·Go 이용자는 음성 전용 GPT-Live-1.2 Quip을 사용한다.

GPT-Live-1.2는 오픈AI(OpenAI)가 2026년 12월 18일(미국 기준) 공개한 실시간 음성 모델로, 모델이 동시에 듣고 말하며 볼 수 있는 전이중(full-duplex) 라이브 비디오 입력을 기본 지원한다. ChatGPT 유료 요금제, 코덱스(Codex), 닷츠(Dots)의 기본 음성 모델로 GPT-Live-1.1을 대체하며 OpenAI API에서도 제공된다. 음성 전용 파생형인 GPT-Live-1.2 Quip은 무료(Free) 및 Go 요금제에 기본 적용된다.

**다른 이름:** gpt-live-1.2, GPT-Live-1.2 Quip

## 핵심 정보

- **출시일:** 2026-12-18 [1]
- **API 모델 ID:** gpt-live-1.2 [5]
- **API 세션 요금:** 음성 $0.05/분, 영상 $0.07/분, 대기 $0.02/분 (기준 2026-12-18) [5]
- **신규 음성:** ChatGPT 15종(총 41종), API 10종(총 40종) [1]
- **대비 프레임워크 등급:** 생물·화학 역량 High(프론트엔드 단독) [2]

## 기본 정보

- **개발사:** 오픈AI(OpenAI) [1]
- **출시일:** 2026년 12월 18일 [1]
- **모델 ID:** gpt-live-1.2 [5]
- **이전 모델:** GPT-Live-1.1 [2]
- **파생 모델:** GPT-Live-1.2 Quip (음성 전용, API 미제공) [2]
- **입력 방식:** 텍스트, 오디오, 비디오 (WebRTC) [5]
- **출력 방식:** 텍스트, 오디오 [5]
- **API 엔드포인트:** v1/live/sessions [5]
- **API 요금(분당):** 활성 $0.05, 영상 $0.07, 대기 $0.02 (기준 2026-12-18) [5]
- **ChatGPT 음성:** 11개 언어 41종 (15종 추가) [1]
- **API 음성:** 40종 (10종 추가) [1]
- **생물·화학 역량 평가:** High (프론트엔드 단독 기준) [2]

## GPT-Live-1.2 구조와 전이중 영상 처리

GPT-Live-1.2는 GPT-Live-1의 전이중(full-duplex) 음성 구조를 라이브 비디오로 확장해, 음성 응답을 내보내면서 들어오는 음성과 영상 프레임을 계속 처리한다.[1] 시스템 카드에 따르면 GPT-Live-1.2는 2단 구조의 프론트엔드 모델로 동작하며, 듣기·말하기·시각 인식을 담당하고 복잡한 추론이나 도구 실행은 별도 백엔드 모델에 위임한다.[2] 프론트엔드 모델은 도구를 직접 호출할 수 없으며, 가능한 행동은 요청 위임 또는 통화 종료뿐이다.[2]

오픈AI는 소음이 많은 환경에서의 화자 구분과 지시 이행, 다국어 억양 자연스러움이 개선됐으며, 가구 조립·가전 고장 점검·간판 및 메뉴 번역 같은 실시간 카메라 안내에 활용할 수 있다고 설명했다.[1][4] 화면 공유를 켜면 휴대폰 화면의 앱이나 신청 양식을 보며 대화할 수 있다.[1] 라이브 비디오와 화면 공유는 2026년 12월 초 종료된 고급 음성(Advanced Voice)을 대체한다.[1]

## GPT-Live-1.2 요금제별 제공 범위와 신규 음성

2026년 12월 18일 기준 GPT-Live-1.2는 ChatGPT Plus·Pro·Business·Enterprise 요금제, 코덱스(Codex), 닷츠(Dots) 음성 통화의 기본 음성 모델로 순차 배포되고 있다.[1][2][3] 라이브 비디오와 화면 공유는 iOS 및 Android용 ChatGPT 앱에서만 제공되며, 출시 노트에 따르면 Plus·Pro·Business 이용자는 영상을 켜도 사용량 한도가 더 빨리 차감되지 않는다.[2][3]

Free 및 Go 요금제에는 음성 전용 모델인 GPT-Live-1.2 Quip이 기본 적용되며, Quip은 OpenAI API로 제공되지 않는다.[2][3] 테크크런치(TechCrunch)는 시각 보조 앱 비 마이 아이즈(Be My Eyes) 등의 기관이 이 모델을 시험 중이라고 보도했다.[4] 오픈AI는 영어(영국·인도·호주·아일랜드), 이집트 아랍어, 중국어(표준), 스페인어(스페인), 튀르키예어 등 ChatGPT 신규 음성 15종을 더해 11개 언어 총 41종을 제공하고, API에는 한국어 등을 포함한 10종을 추가해 총 40종을 제공한다.[1]

## GPT-Live-1.2 API 연동 방식과 요금

개발자는 서버에 프로젝트 API 키를 보관한 상태에서 WebRTC로 마이크 음성과 영상(선택 사항)을 보내며, `v1/live/sessions` 엔드포인트에 `gpt-live-1.2` 모델을 지정해 세션을 연다.[5][6] 이전 가이드에 따르면 GPT-Live-1.1 기반 음성 전용 앱은 기존 미디어 설정을 그대로 유지할 수 있고, 영상을 쓰려면 WebRTC 제안(offer) 생성 전에 송신 전용 비디오 트랜시버를 추가한다.[7] `speech eagerness` 설정으로 침묵 구간에서 응답을 시작하는 시점도 조정할 수 있다.[5]

| 세션 상태 | 분당 요금 (2026-12-18 기준) | 비고 |
| --- | --- | --- |
| 활성(음성) | $0.05 | 전이중 음성 세션 [5] |
| 활성(영상 포함) | $0.07 | 실시간 카메라·비디오 입력 [5] |
| 대기(Standby) | $0.02 | 연결 유지 대기 상태 [5] |

백엔드 모델 및 도구 호출 비용은 실시간 세션 시간 요금과 별도로 청구된다.[5] 스트리밍과 백엔드 위임을 통한 함수 호출(function calling)을 지원한다.[2][5]

## GPT-Live-1.2 평가, 안전성, 한계

오픈AI는 자체 평가에서 GPT-Live-1.2가 영상 벤치마크 5개 중 4개에서 비교 대상 모델 대비 최고 또는 공동 최고점을, 음성 벤치마크 5개 중 4개에서 단독 최고점을 기록했다고 밝혔다.[1] 이 결과는 오픈AI가 선정·집계한 평가 기준에 따른 발표다.[1]

오픈AI 대비 프레임워크(Preparedness Framework) 평가에서 GPT-Live-1.2는 생물·화학 역량 **High** 등급을 받았다. GPT-Live 계열 모델이 어느 분야에서든 High 기준에 도달한 것은 이번이 처음이다.[2] 이는 백엔드 위임을 끈 프론트엔드 단독 기준(Multi-Select Virology Troubleshooting에서 기준 대비 +14.7%p, GPQA Diamond에서 -0.5%p)이며, GPT-Live-1.2 Quip은 High 미만, 사이버보안과 AI 자기개선은 두 모델 모두 High 미만으로 평가됐다.[2] 생물 안전 시스템 메시지를 추가한 텍스트 입력 시험(위임 비활성)에서는 중대한 생물 위험 안전 응답률이 96.9%에서 99.5%로, 중대한 탈옥 시험 안전 응답률이 58.3%에서 90.3%로 높아졌다.[2] 오픈AI는 실시간 음성은 전체 응답을 사전 검열하면 지연이 커지고, 비동기 안전장치는 이미 말한 내용을 회수할 수 없다는 기술적 한계를 명시했다.[2]

영상 사용 시 빠른 움직임 누락, 작은 글씨 오독, 건너뛴 단계를 완료했다고 잘못 말하는 오류도 발생할 수 있다고 밝혔다.[1] 지역·요금제별 배포 완료일과 실사용 영상 환경에서의 독립 정확도 검증은 2026년 12월 19일 기준 확인되지 않았다.[1][3][4]

## 자주 묻는 질문

### GPT-Live-1.2와 GPT-Live-1.2 Quip의 차이는 무엇입니까?

GPT-Live-1.2는 전이중 음성과 라이브 비디오를 지원하며 ChatGPT 유료 요금제·Codex·Dots 및 API에서 제공됩니다. GPT-Live-1.2 Quip은 음성 전용이며 Free·Go 요금제에만 적용되고 API에서는 제공되지 않으며, 생물·화학 역량 평가도 High 미만입니다. [1][2]

### OpenAI API에서 GPT-Live-1.2 요금은 얼마입니까?

2026년 12월 18일 기준 v1/live/sessions 요금은 음성 활성 분당 0.05달러, 영상 포함 활성 분당 0.07달러, 대기 분당 0.02달러입니다. 백엔드 모델과 도구 사용료는 별도로 청구됩니다. [5]

### ChatGPT에서 라이브 비디오와 화면 공유는 어디에서 쓸 수 있습니까?

Plus·Pro·Business·Enterprise 이용자가 iOS 및 Android용 ChatGPT 앱에서 사용할 수 있습니다. Plus·Pro·Business 요금제는 영상을 켜도 사용량 한도가 더 빨리 소진되지 않습니다. [1][3]

### 생물·화학 역량에서 High 등급을 받은 이유는 무엇입니까?

백엔드 위임을 끈 프론트엔드 단독 평가에서 Multi-Select Virology Troubleshooting 점수가 기준을 14.7%p 초과했고 GPQA Diamond는 0.5%p 미달했기 때문입니다. 오픈AI는 거부 지침을 추가했으나 실시간 음성의 저지연 검열 한계도 함께 밝혔습니다. [2]

## 인용 문장

- 오픈AI는 2026년 12월 18일 전이중 라이브 비디오를 지원하는 GPT-Live-1.2를 공개했다. [1][2]
- GPT-Live-1.2는 유료 ChatGPT iOS·Android 앱에서 종료된 Advanced Voice를 대체해 라이브 비디오와 화면 공유를 제공한다. [1][3]
- GPT-Live-1.2 Quip은 Free·Go 이용자용 음성 전용 모델이며 OpenAI API에서는 제공되지 않는다. [2]
- 2026년 12월 18일 기준 gpt-live-1.2 API 요금은 음성 활성 분당 0.05달러, 영상 포함 분당 0.07달러, 대기 분당 0.02달러다. [5]
- 오픈AI는 ChatGPT 음성 15종(총 41종, 11개 언어)과 API 음성 10종(총 40종)을 추가했다. [1]
- GPT-Live-1.2 프론트엔드 단독 모델은 GPT-Live 계열 최초로 대비 프레임워크 생물·화학 역량 High 등급을 받았다. [2]

## 연표

- 2026-12-18: 오픈AI가 GPT-Live-1.2, GPT-Live-1.2 Quip, 시스템 카드, 신규 음성, v1/live/sessions API를 공개했다. [1][2][3]

## 출처

1. Introducing GPT-Live-1.2 with full-duplex video. OpenAI. 게시일 2026-12-18. https://openai.com/index/introducing-gpt-live-1-2/ (확인일 2026-12-19; tier 3: official site)
2. GPT-Live-1.2 system card. OpenAI Deployment Safety Hub. 게시일 2026-12-18. https://deploymentsafety.openai.com/gpt-live-1-2 (확인일 2026-12-19; tier 3: official site)
3. ChatGPT release notes. OpenAI Help Center. 게시일 2026-12-18. https://help.openai.com/en/articles/6825453-chatgpt-release-notes (확인일 2026-12-19; tier 3: official site)
4. OpenAI adds live video chat to ChatGPT. TechCrunch. 게시일 2026-12-18. https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/ (확인일 2026-12-19; tier 2: academic or news)
5. GPT-Live-1.2 Model | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/models/gpt-live-1.2 (확인일 2026-12-19; tier 3: official site)
6. Getting started with GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live?site_locale=en (확인일 2026-12-19; tier 3: official site)
7. Migrate to GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live-migration (확인일 2026-12-19; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "GPT-Live-1.2." 버전 a2851b56, 2026-12-19. https://mimirwiki.com/ko/wiki/gpt-live-1-2
---

Canonical page: [https://mimirwiki.com/ko/wiki/gpt-live-1-2](https://mimirwiki.com/ko/wiki/gpt-live-1-2)
