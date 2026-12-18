---
title: "미스트랄 5"
subtitle: "미스트랄 AI가 Nano와 Flash 프리뷰로 공개한 오픈 가중치 멀티모달 MoE AI 모델군"
canonical_url: https://mimirwiki.com/ko/wiki/mistral-5
language: ko
page_class: entity
revision_sha256: 8ce7a9278f58c4c69c0c001513ef224ba3e7acc0b43c94eba74924339f86ab2c
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/mistral-5.md
  txt: https://mimirwiki.com/ko/wiki/mistral-5.txt
  json: https://mimirwiki.com/ko/wiki/mistral-5.json
  jsonld: https://mimirwiki.com/ko/wiki/mistral-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-5
  ja: https://mimirwiki.com/ja/wiki/mistral-5
  zh: https://mimirwiki.com/zh/wiki/mistral-5
  es: https://mimirwiki.com/es/wiki/mistral-5
  de: https://mimirwiki.com/de/wiki/mistral-5
  fr: https://mimirwiki.com/fr/wiki/mistral-5
  pt: https://mimirwiki.com/pt/wiki/mistral-5
  ru: https://mimirwiki.com/ru/wiki/mistral-5
  it: https://mimirwiki.com/it/wiki/mistral-5
  hi: https://mimirwiki.com/hi/wiki/mistral-5
  ar: https://mimirwiki.com/ar/wiki/mistral-5
---

> Canonical page: [https://mimirwiki.com/ko/wiki/mistral-5](https://mimirwiki.com/ko/wiki/mistral-5)

# 미스트랄 5

> 엔비디아(NVIDIA)와 Nemotron Coalition을 통해 공동 사전학습한 두 모델은 텍스트·이미지 입력과 텍스트 출력, 최대 100만 토큰 맥락 창, 요청별 추론 강도 조절(low·high·max)을 지원한다. Nano는 전체 95.2B·활성 6.7B 매개변수로 H100 또는 H200 GPU 1장에서 구동되며, Flash는 전체 422.1B·활성 24.1B 규모로 에이전트·코딩 작업에 초점을 맞췄다. 공개 가중치에는 모델 서비스 사업자(MaaS)나 연속 12개월 합산 매출 10억 달러 초과 조직에 별도 상업 계약을 요구하는 수정 MIT 라이선스가 적용된다.

미스트랄 5(Mistral 5, 공식 별칭 NemoChonks)는 프랑스 AI 기업 미스트랄 AI가 2026년 12월 17일 프리뷰로 공개한 오픈 가중치 멀티모달 전문가 혼합(MoE) 인공지능 모델군으로, Mistral 5 Nano와 Mistral 5 Flash 두 모델로 첫선을 보였다.

**다른 이름:** Mistral 5, NemoChonks, 미스트랄 5 나노, 미스트랄 5 플래시

## 핵심 정보

- **개발사:** 미스트랄 AI (NVIDIA Nemotron Coalition 공동 사전학습) [2]
- **프리뷰 공개일:** 2026년 12월 17일 (Nano · Flash 프리뷰) [1]
- **Mistral 5 Nano 규모:** 전체 95.2B / 활성 6.7B 매개변수 (H100 또는 H200 1장 구동) [2]
- **Mistral 5 Flash 규모:** 전체 422.1B / 활성 24.1B 매개변수 (8x H100 · 4x H200 · 2x B200/B300) [3]
- **맥락·입출력:** 100만 토큰 맥락 창, 텍스트·이미지 입력 / 텍스트 출력 [2]

## 기본 정보

- **개발사:** Mistral AI (NVIDIA 협력) [1]
- **프리뷰 공개일:** 2026년 12월 17일 [1]
- **공개 모델:** Mistral 5 Nano (95.2B/6.7B), Mistral 5 Flash (422.1B/24.1B) [2]
- **아키텍처:** 전문가 혼합(MoE), n4-v6 토크나이저(약 26만 2천 어휘) [2]
- **맥락 창:** 100만 토큰 [2]
- **라이선스:** Mistral 5 Ecosystem Open-Weight License (수정 MIT) [4]

## 개요 및 2026년 12월 프리뷰 공개

프랑스 인공지능 기업 미스트랄 AI는 2026년 12월 17일 'NemoChonks'라는 공식 별칭을 붙인 미스트랄 5 모델군 프리뷰를 발표하고 Mistral 5 Nano와 Mistral 5 Flash의 가중치를 공개했다.[1][6] 두 모델은 엔비디아와 Nemotron Coalition 협력을 통해 공동 사전학습했으며, 더 작은 활성 매개변수 규모로 프런티어급 오픈 가중치 모델 수준의 성능과 비용 효율을 겨냥한다.[1][2][3] 테크크런치(TechCrunch) 보도에 따르면 미스트랄 과학 부문 부사장 피에르 스톡(Pierre Stock)은 이번 공개가 Mistral Flash 4 출시 4개월 만이며 딥시크(DeepSeek) 등 중국 오픈 모델 진영과의 경쟁을 겨냥한 것이라고 설명했다.[6]

## 모델 구조와 주요 사양

두 프리뷰 모델은 모두 약 26만 2천 어휘의 n4-v6 토크나이저를 사용하는 희소 전문가 혼합(MoE) 구조로, 텍스트와 이미지를 입력받아 텍스트를 출력하며 최대 100만 토큰 맥락 창과 요청별 추론 강도 조절(low·high·max, 기본값 high)을 지원한다.[2][3] Mistral 5 Nano Preview(NemoChonk-Nano-95B-A7B-Preview)는 전체 95.2B·활성 6.7B 매개변수(MXFP4 정밀도)로 NVIDIA H100 또는 H200 GPU 1장에서 자체 서빙할 수 있다.[2] Mistral 5 Flash Preview(NemoChonk-Flash-422B-A24B-Preview)는 전체 422.1B·활성 24.1B 규모로 다단계 도구 호출과 장기 에이전트·코딩 작업에 강점을 두며 8x H100, 4x H200, 2x B200 또는 2x B300 환경을 권장한다.[3] 미스트랄은 자체 운영을 지원하는 공식 깃허브 저장소도 함께 공개했다.[5]

## 공개 가중치 라이선스 및 상업 이용 조건

미스트랄 5 프리뷰에는 MIT 라이선스를 수정한 'Mistral 5 Ecosystem Open-Weight License'가 적용된다.[4] 일반 개발자와 기업은 무료로 가중치를 사용·수정·추가 학습·배포할 수 있지만, 이용자 또는 계열사가 제3자에게 API·호스팅 엔드포인트로 추론·후학습을 제공하는 모델 서비스(Model as a Service, MaaS) 사업을 운영하거나 연속 12개월 합산 매출이 10억 달러를 초과하는 경우 사용 전 미스트랄과 별도 상업 라이선스를 체결해야 한다.[4] 다만 특정 기능 내부에 모델이 내장된 최종 사용자 제품은 MaaS 정의에서 제외되며, 미스트랄 공식 호스팅 서비스를 통한 이용은 해당 서비스 약관을 따른다.[4]

## 미확인 사항 및 범위

2026년 12월 18일 기준 프리뷰 이후 정식 버전(GA) 출시 일정은 공개되지 않았다.[1][2][3] 또한 다양한 하드웨어 환경에서의 독립 제3자 실측 성능과 개별 조직에 대한 수정 라이선스 적용 여부는 확인된 1차 자료에서 확정되지 않았다.[4][6]

## 자주 묻는 질문

### Mistral 5 Nano와 Mistral 5 Flash의 차이는 무엇인가요?

Nano는 전체 95.2B·활성 6.7B 매개변수로 H100·H200 GPU 1장에서 구동할 수 있고, Flash는 전체 422.1B·활성 24.1B 규모로 에이전트와 코딩 등 고성능 작업용 다중 GPU 구성을 겨냥합니다. [2][3]

### 미스트랄 5는 어떤 입력 형식과 맥락 길이를 지원하나요?

두 프리뷰 모델 모두 텍스트와 이미지를 입력받아 텍스트를 출력하며, 최대 100만 토큰 맥락 창과 요청별 추론 강도(low·high·max) 조절을 지원합니다. [2][3]

### 미스트랄 5 사전학습에는 어느 기업이 협력했나요?

엔비디아(NVIDIA)와 Nemotron Coalition을 통해 Mistral 5 Nano와 Flash 프리뷰를 공동 사전학습했습니다. [1][2][3]

### 모든 기업이 미스트랄 5 가중치를 무료로 자체 운영할 수 있나요?

대부분의 개발자는 무료로 사용할 수 있지만, 모델 서비스(MaaS) 사업자이거나 연속 12개월 합산 매출이 10억 달러를 초과하는 조직은 미스트랄과 별도 상업 라이선스를 체결해야 합니다. [4]

## 인용 문장

- 미스트랄 AI는 2026년 12월 17일 엔비디아와 Nemotron Coalition으로 공동 사전학습한 미스트랄 5(NemoChonks) 프리뷰 모델 Nano와 Flash의 가중치를 공개했다. [1][2][3]
- Mistral 5 Nano Preview는 전체 95.2B·활성 6.7B 매개변수로 단일 H100·H200 GPU에서 구동되며, Mistral 5 Flash Preview는 전체 422.1B·활성 24.1B 매개변수 규모다. [2][3]
- 두 프리뷰 모델은 100만 토큰 맥락 창, 텍스트·이미지 입력과 텍스트 출력, n4-v6 토크나이저(약 26만 2천 어휘), low·high·max 추론 강도 조절을 지원한다. [2][3]
- Mistral 5 Ecosystem Open-Weight License는 수정 MIT 라이선스로, MaaS 사업자 또는 연속 12개월 합산 매출 10억 달러 초과 조직에 별도 상업 계약을 요구한다. [4]

## 연표

- 2026-12-17: 미스트랄 AI가 공식 블로그, 허깅페이스, 깃허브를 통해 Mistral 5 Nano 및 Flash 프리뷰(NemoChonks) 공개. [1][2][3][5][6]

## 출처

1. Mistral 5. Nano and Flash. Mistral AI. 게시일 2026-12-17. https://mistral.ai/news/mistral-5/ (확인일 2026-12-18; tier 3: official site)
2. Mistral 5 Nano - NemoChonk 95B (Preview) 공식 모델 카드. Mistral AI (Hugging Face). 게시일 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md (확인일 2026-12-18; tier 3: official site)
3. Mistral 5 Flash Preview (NemoChonk 422B) 공식 모델 카드. Mistral AI (Hugging Face). 게시일 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/README.md (확인일 2026-12-18; tier 3: official site)
4. Mistral 5 Ecosystem Open-Weight License. Mistral AI (Hugging Face). https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md (확인일 2026-12-18; tier 3: official site)
5. Mistral5-NemoChonk-Preview 공식 저장소. Mistral AI (GitHub). https://github.com/mistral/Mistral5-NemoChonk-Preview (확인일 2026-12-18; tier 3: official site)
6. Mistral takes aim at China's open AI dominance with two new models. TechCrunch. 게시일 2026-12-17. https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ (확인일 2026-12-18; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "미스트랄 5." 버전 8ce7a927, 2026-12-18. https://mimirwiki.com/ko/wiki/mistral-5
---

Canonical page: [https://mimirwiki.com/ko/wiki/mistral-5](https://mimirwiki.com/ko/wiki/mistral-5)
