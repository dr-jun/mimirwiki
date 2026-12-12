---
title: "팅커 서빙 (Tinker Serving)"
subtitle: "싱킹 머신스 랩이 팅커(Tinker)에서 미세조정한 맞춤형 모델을 API로 제공하는 관리형 추론 서비스"
canonical_url: https://mimirwiki.com/ko/wiki/tinker-serving
language: ko
page_class: entity
revision_sha256: aca030c91fc068e83e871f2d0656b92e3b752e0f52a1edecde40ac0846996a8e
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/tinker-serving.md
  txt: https://mimirwiki.com/ko/wiki/tinker-serving.txt
  json: https://mimirwiki.com/ko/wiki/tinker-serving.json
  jsonld: https://mimirwiki.com/ko/wiki/tinker-serving.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinker-serving
  ja: https://mimirwiki.com/ja/wiki/tinker-serving
  zh: https://mimirwiki.com/zh/wiki/tinker-serving
  es: https://mimirwiki.com/es/wiki/tinker-serving
  de: https://mimirwiki.com/de/wiki/tinker-serving
  fr: https://mimirwiki.com/fr/wiki/tinker-serving
  pt: https://mimirwiki.com/pt/wiki/tinker-serving
  ru: https://mimirwiki.com/ru/wiki/tinker-serving
  it: https://mimirwiki.com/it/wiki/tinker-serving
  hi: https://mimirwiki.com/hi/wiki/tinker-serving
  ar: https://mimirwiki.com/ar/wiki/tinker-serving
---

> Canonical page: [https://mimirwiki.com/ko/wiki/tinker-serving](https://mimirwiki.com/ko/wiki/tinker-serving)

# 팅커 서빙 (Tinker Serving)

> 팅커 서빙(Tinker Serving)은 싱킹 머신스 랩이 2026년 12월 9일 공개 베타로 선보인 관리형 프로덕션 추론 서비스다. 학습 작업과 분리된 미국 리전 사전 할당 인프라에서 운영되며, 오픈AI(OpenAI) 호환 API, 앤트로픽(Anthropic) 호환 Messages API, 저수준 스트리밍 추론 SDK를 지원한다. 출시 기준 256K 컨텍스트 모델 7종을 지원하며 베타 기간 최소 99.9% 가동률을 목표로 제시했다.

팅커 서빙(Tinker Serving)은 싱킹 머신스 랩(Thinking Machines Lab)이 2026년 12월 9일 공개 베타로 출시한 관리형 서버리스 추론(inference) 서비스이다. 팅커(Tinker) 플랫폼에서 미세조정한 로라(LoRA) 체크포인트의 가중치를 외부로 내보내거나 배포 인프라를 직접 관리하지 않고도 전용 엔드포인트로 앱 요청을 처리할 수 있게 한다.

**다른 이름:** Tinker Serving, 팅커 서빙 공개 베타

## 핵심 정보

- **개발사:** 싱킹 머신스 랩(Thinking Machines Lab) [1]
- **공개 베타 출시일:** 2026-12-09 (대기열 없음) [1]
- **베타 지원 모델:** 7종 (모두 256K 서빙 컨텍스트) (기준 2026-12-11) [1]
- **베타 가동률 목표:** 최소 99.9% (목표치, 실측·계약 보장 아님) (기준 2026-12-11) [1]
- **운영 리전:** 미국(US) (기준 2026-12-11) [2]

## 기본 정보

- **서비스명:** 팅커 서빙 (Tinker Serving) [1]
- **제공사:** 싱킹 머신스 랩(Thinking Machines Lab) [1]
- **제공 단계:** 공개 베타 (2026-12-09 출시) (기준 2026-12-11) [1]
- **기반 플랫폼:** 팅커(Tinker, 2025-10-01 최초 발표) [6]
- **서빙 엔드포인트:** https://serving.thinkingmachines.dev [3]
- **지원 API:** OpenAI 호환, Anthropic 호환, 추론 SDK [1]
- **과금 방식:** 100만 토큰당 프리필·샘플 요금 (기준 2026-12-11) [4]
- **운영 리전:** 미국(US) (기준 2026-12-11) [2]
- **SDK 저장소:** github.com/thinking-machines-lab/tinker (Apache-2.0) [5]

## 팅커 서빙의 배경과 공개 베타 출시

싱킹 머신스 랩(Thinking Machines Lab)은 2025년 10월 1일 공유 연산 클러스터에서 로라(LoRA, 저순위 적응) 방식으로 오픈 웨이트(open-weight) 언어 모델을 미세조정하는 관리형 API '팅커(Tinker)'와 아파치 2.0(Apache-2.0) 라이선스 파이썬 SDK를 처음 공개했다.[5][6] 이어 2026년 12월 9일 기존 팅커 API 키 보유자가 대기열 없이 바로 사용할 수 있는 관리형 추론 서비스 '팅커 서빙(Tinker Serving)' 공개 베타를 출시했다.[1]

팅커 서빙은 사후학습(post-training)으로 만든 맞춤형 체크포인트를 가중치 내보내기나 별도 서버 운영 없이 곧바로 서비스 API로 연결하는 데 초점을 맞춘다.[1] 외부 개발사인 보틀캡 AI(BottleCap AI) 등도 팅커 서빙 베타 지원 모델 중 하나인 Qwen4-35B-A3B 기반의 사후학습 효율화 연구를 공개하는 등 관련 생태계가 확장되고 있다.[1][7]

## 팅커 서빙의 아키텍처, API 및 체크포인트 연동 방식

팅커 서빙은 학습 작업과 추론 요청을 분리해 우선순위가 부여된 사전 할당 용량과 실시간 상태 모니터링을 갖춘 전용 서빙 엔드포인트에서 동작한다.[1] 싱킹 머신스 랩은 프로덕션 추론이 첫 토큰 응답 시간(TTFT, time to first token)에 최적화되어 있고 급증하는 학습 트래픽의 영향으로부터 격리되며, 베타 기간 최소 99.9% 가동률을 목표로 한다고 밝혔다.[1]

개발자는 서빙 지원 기반 모델로 로라 체크포인트를 학습한 뒤 `save_weights_for_sampler`로 가중치를 저장하고 학습 세션 종료 후 `https://serving.thinkingmachines.dev`로 요청을 보낸다.[3] 요청 시 `model` 필드에 서빙 모델 ID와 `tinker://` 체크포인트 경로를 세미콜론(`;`)으로 이어 지정한다.[3] 오픈AI 호환 경로(`/prod/oai/api/v1`의 `/chat/completions`, `/completions`), 앤트로픽 호환 경로(`/prod/anthropic/api`의 `/v1/messages`, `/v1/messages/count_tokens`), 그리고 원시 토큰과 전체 로그확률(logprobs)을 스트리밍으로 제공하는 저수준 추론 SDK를 모두 지원한다.[1][3]

## 팅커 서빙의 지원 모델과 베타 요금

공개 베타 기간 팅커 서빙의 추론 요금은 일반 팅커 샘플링 요금과 동일하게 100만 토큰 단위로 과금되며, 프롬프트 캐시에 적중한 입력 토큰에는 할인된 캐시 프리필(cached prefill) 단가가 적용된다.[1][4] 2026년 12월 11일 기준 7개 모델이 256K 서빙 컨텍스트로 제공되며, 같은 기반 모델의 로라 가중치는 컨텍스트 길이와 무관하게 호환된다.[4]

| 모델 | 컨텍스트 | 프리필(100만 토큰) | 캐시 프리필(100만 토큰) | 샘플(100만 토큰) |
| --- | --- | --- | --- | --- |
| Inkling 2 Small | 256K | $0.30 | $0.03 | $1.00 |
| Inkling 2 Mini | 256K | $0.15 | $0.015 | $0.50 |
| GLM-5.3 | 256K | $3.78 | $0.756 | $12.15 |
| GLM-5.3-Flash | 256K | $0.60 | $0.12 | $1.40 |
| DeepSeek-V4.1-Flash-1017 | 256K | $0.35 | $0.035 | $1.40 |
| Qwen4-35B-A3B | 256K | $0.12 | $0.012 | $0.96 |
| Qwen3.8-27B | 256K | $0.50 | $0.10 | $3.50 |

서빙을 시작하려면 팅커 서빙 부속 약관(Tinker Serving Addendum) 동의와 결제 정보 등록이 필요하며, 저장된 체크포인트는 언제든 내려받을 수 있다.[3][4]

## 팅커 서빙의 데이터 처리 정책과 베타 제약

팅커 서빙 공식 문서에 따르면 싱킹 머신스 랩은 이용자의 프롬프트, 출력, 체크포인트를 자사 모델 학습이나 미세조정에 사용하지 않으며, 오픈AI 호환 API·앤트로픽 호환 API·추론 SDK에서 요청 처리가 끝나면 프롬프트와 출력을 보관하지 않는다.[2] 다만 신뢰·안전(Trust and Safety) 정책에 따라 자동 안전 분류기가 일부 표본 요청을 점검하며, 이용 정책 위반으로 표시된 요청은 30일간(법적 요구 시 그 이상) 보관되고 기업 계약 기준 제외 문의는 이메일로 접수한다.[2]

2026년 12월 11일 기준 팅커 서빙은 미국 리전에서만 운영되며 안정성 보호를 위해 제한된 기능 범위와 기본 동시 요청 한도가 적용된다.[1][2] 실제 가동률 측정치, 계약상 서비스 수준 협약(SLA) 보장 범위, 베타 종료 일정 및 추가 모델·지역 확장 시기는 공개되지 않았다.[1][2]

## 자주 묻는 질문

### 팅커 서빙은 기존 팅커 학습 시스템과 어떻게 다른가요?

팅커 학습이 로라(LoRA) 업데이트 같은 미세조정 작업을 처리하는 반면, 팅커 서빙은 학습 트래픽 급증과 격리된 사전 할당 전용 엔드포인트에서 첫 토큰 응답 시간(TTFT)에 맞춰 프로덕션 추론 요청을 처리합니다. [1][6]

### 앱에서 팅커 서빙을 호출할 때 어떤 API를 쓸 수 있나요?

오픈AI 호환 API(/chat/completions, /completions), 앤트로픽 호환 Messages API(/v1/messages, /v1/messages/count_tokens), 그리고 원시 토큰과 전체 로그확률(logprobs)을 스트리밍으로 제공하는 전용 추론 SDK를 사용할 수 있습니다. [1][3]

### 팅커 서빙 공개 베타에서 지원하는 모델은 무엇인가요?

2026년 12월 9일 출시 기준 Inkling 2 Small, Inkling 2 Mini, GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash-1017, Qwen3.8-27B, Qwen4-35B-A3B 등 256K 컨텍스트 모델 7종을 지원합니다. [1][4]

### 99.9% 가동률은 실제 운영 수치인가요, 아니면 목표치인가요?

싱킹 머신스 랩은 최소 99.9% 가동률을 공개 베타 기간의 목표(target objective)로 제시했으며, 실제 운영 측정 결과나 별도 계약 보장 범위와는 구분됩니다. [1][2]

### 팅커 서빙의 프롬프트와 출력은 모델 학습에 사용되나요?

아니요. 공식 문서에 따르면 프롬프트·출력·체크포인트는 모델 학습에 쓰이지 않으며 요청 완료 후 보관되지 않습니다. 다만 자동 안전 분류기가 표본 검사 중 정책 위반으로 표시한 요청은 30일간 보관될 수 있습니다. [2]

## 인용 문장

- 싱킹 머신스 랩은 2026년 12월 9일 기존 팅커 API 키 보유자가 대기열 없이 이용할 수 있는 팅커 서빙 공개 베타를 출시했다. [1]
- 팅커 서빙은 학습 트래픽과 격리된 사전 할당 전용 엔드포인트에서 운영되며 베타 기간 최소 99.9% 가동률을 목표로 한다. [1]
- 팅커 서빙은 오픈AI 호환 API, 앤트로픽 호환 Messages API, 원시 토큰과 로그확률을 제공하는 스트리밍 추론 SDK를 지원한다. [1][3]
- 공개 베타 출시 기준 팅커 서빙은 256K 컨텍스트 모델 7종을 일반 팅커 샘플링과 동일한 100만 토큰당 단가로 제공한다. [1][4]
- 팅커 서빙은 미국 리전에서 운영되며 이용자의 프롬프트, 출력, 체크포인트를 자사 모델 학습에 사용하지 않는다. [2]
- 팅커 서빙에서 미세조정 모델을 호출하려면 save_weights_for_sampler로 가중치를 저장하고 학습 세션 종료 후 서빙 모델 ID와 체크포인트 경로를 세미콜론으로 연결해 전달한다. [3]

## 연표

- 2025-10-01: 싱킹 머신스 랩이 오픈 웨이트 모델용 관리형 로라 미세조정 API '팅커(Tinker)' 비공개 베타를 발표한다. [6]
- 2026-12-08: 싱킹 머신스 랩이 Qwen4-35B-A3B 모델을 팅커 지원 목록에 추가한다. [1]
- 2026-12-09: 싱킹 머신스 랩이 모델 7종과 오픈AI·앤트로픽 호환 API 및 스트리밍 추론 SDK를 지원하는 팅커 서빙 공개 베타를 출시한다. [1]

## 출처

1. Tinker Serving: Public Beta. Thinking Machines Lab. 게시일 2026-12-09. https://thinkingmachines.ai/news/tinker-serving/ (확인일 2026-12-11; tier 3: official site)
2. Overview - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/overview/ (확인일 2026-12-11; tier 3: official site)
3. Get Started - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/quickstart/ (확인일 2026-12-11; tier 3: official site)
4. Models & Pricing - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/ (확인일 2026-12-11; tier 3: official site)
5. thinking-machines-lab/tinker: Training API and CLI. Thinking Machines Lab. https://github.com/thinking-machines-lab/tinker (확인일 2026-12-11; tier 3: official site)
6. Announcing Tinker. Thinking Machines Lab. 게시일 2025-10-01. https://thinkingmachines.ai/news/announcing-tinker/ (확인일 2026-12-11; tier 3: official site)
7. ThinkingCap: Qwen4-35B-A3B. BottleCap AI. 게시일 2026-12-09. https://bottlecapai.com/post/thinkingcap-qwen4-35b-a3b/ (확인일 2026-12-11; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "팅커 서빙 (Tinker Serving)." 버전 aca030c9, 2026-12-11. https://mimirwiki.com/ko/wiki/tinker-serving
---

Canonical page: [https://mimirwiki.com/ko/wiki/tinker-serving](https://mimirwiki.com/ko/wiki/tinker-serving)
