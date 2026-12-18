---
title: "제미나이 디시전 2 (Gemini Decision 2)"
subtitle: "구글 딥마인드가 텍스트·이미지·오디오·영상·PDF 입력에 대해 단일 패스로 분류·평가 확률 점수를 출력하도록 개발한 멀티모달 의사결정 모델"
canonical_url: https://mimirwiki.com/ko/wiki/gemini-decision-2
language: ko
page_class: entity
revision_sha256: 9c130193517df1c2d6f71f91e33fa5b74766c03432949b394b778535b965b1ee
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/gemini-decision-2.md
  txt: https://mimirwiki.com/ko/wiki/gemini-decision-2.txt
  json: https://mimirwiki.com/ko/wiki/gemini-decision-2.json
  jsonld: https://mimirwiki.com/ko/wiki/gemini-decision-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-decision-2
  ja: https://mimirwiki.com/ja/wiki/gemini-decision-2
  zh: https://mimirwiki.com/zh/wiki/gemini-decision-2
  es: https://mimirwiki.com/es/wiki/gemini-decision-2
  de: https://mimirwiki.com/de/wiki/gemini-decision-2
  fr: https://mimirwiki.com/fr/wiki/gemini-decision-2
  pt: https://mimirwiki.com/pt/wiki/gemini-decision-2
  ru: https://mimirwiki.com/ru/wiki/gemini-decision-2
  it: https://mimirwiki.com/it/wiki/gemini-decision-2
  hi: https://mimirwiki.com/hi/wiki/gemini-decision-2
  ar: https://mimirwiki.com/ar/wiki/gemini-decision-2
---

> Canonical page: [https://mimirwiki.com/ko/wiki/gemini-decision-2](https://mimirwiki.com/ko/wiki/gemini-decision-2)

# 제미나이 디시전 2 (Gemini Decision 2)

> 2026년 12월 15일 Gemini Decision 1(2026년 11월 11일 출시)의 후속으로 공개됐으며, 예/아니오·객관식 선택·루브릭 채점 등 3가지 질문 형식을 입력 토큰 100만 개당 0.10달러(출력 토큰 비용 0달러)에 제공한다. Google AI Studio, 기업용 Gemini(공개 미리보기), Vercel AI Gateway 등으로 제공되며, 기존 Decision 1에서 전환 시 확률·신뢰도 임계값 재점검이 필요하다.

제미나이 디시전 2(Gemini Decision 2)는 구글 딥마인드(Google DeepMind)가 텍스트·이미지·오디오·영상·PDF 같은 공유 입력을 사용자가 정의한 분류·평가 기준에 비추어 단일 패스(single pass)로 확률 점수만 출력하도록 설계한 멀티모달 의사결정 모델이다.

**다른 이름:** Gemini Decision 2, google/gemini-decision-2

## 핵심 정보

- **개발사:** 구글 딥마인드 (Google DeepMind) [1]
- **출시일:** 2026년 12월 15일 (기준 2026-12-17) [1]
- **지원 입력:** 네이티브 텍스트·이미지·오디오·영상·PDF [1]
- **API 과금:** 입력 토큰 100만 개당 0.10달러 / 출력 토큰 0달러 (기준 2026-12-16) [1]
- **질문 유형:** 예/아니오(boolean), 객관식(choice), 루브릭 채점(score) [6]

## 기본 정보

- **모델명:** 제미나이 디시전 2 (Gemini Decision 2) [1]
- **개발사:** 구글 딥마인드 (Google DeepMind) [1]
- **발표일:** 2026년 12월 15일 [1]
- **이전 버전:** Gemini Decision 1 (2026년 11월 11일) [6]
- **출력 형태:** 단일 패스 확률·루브릭 점수 (자유 문장 미생성) [6]
- **가격 정책:** 입력 100만 토큰당 0.10달러, 출력 0달러 (AI Studio 무료 구간 제공) [6]
- **제공 경로:** Google AI Studio, 기업용 Gemini(미리보기), Vercel AI Gateway 등 [1]

## 단일 패스 확률형 의사결정 모델의 작동 방식

제미나이 디시전 2는 단어를 순차 생성하는 일반 챗봇과 달리, 하나의 공유 입력(텍스트·이미지·오디오·영상·PDF)과 미리 정의된 질문 목록을 함께 읽어 각 선택지의 확률 점수를 한 번의 추론 패스로 반환한다.[1][4][6] Decisions API는 예/아니오(boolean), 객관식 라우팅(`choice`), 수치 루브릭 채점(`score`)의 세 가지 질문 형식을 지원한다.[4][5][6]

구글 딥마인드는 2026년 12월 15일 발표에서 제미나이 디시전 2가 Artificial Analysis Decision Index에서 이전 버전보다 13점 상승하고 속도도 빨라졌으며, 2026년 11월 11일 Gemini Decision 1 출시 이후 Decisions API를 통해 300억 건 이상의 의사결정이 채점됐다고 밝혔다.[1][6]

## 과금 구조, 배포 경로 및 임계값 재조정 유의점

제미나이 디시전 2는 입력 토큰 100만 개당 0.10달러, 출력 토큰 0달러의 기존 가격을 유지하며(Google AI Studio 무료 구간 별도 제공), 요청당 여러 질문을 붙여도 공유 입력 토큰은 1회만 과금된다. 다만 배치 처리(batch processing)와 컨텍스트 캐싱은 지원하지 않는다.[1][6]

| 구분 | 확인된 지원·운용 사항 | 출처 |
| --- | --- | --- |
| 구글 플랫폼 | Google AI Studio 및 기업용 Gemini(공개 미리보기) / Google Cloud 제공 | [1][2][3] |
| 외부 게이트웨이 | Vercel AI Gateway(`google/gemini-decision-2`), OpenRouter, LangChain, LiteLLM, Pydantic AI 등 연동 | [5][6] |
| 업그레이드 유의점 | Vercel 공지에 따르면 Boolean 확률이 0~1 전체 구간으로 확장되고 Score 신뢰도 계산 방식이 달라져 기존 임계값 재점검 필요 | [5] |

## 외부 기술 해설 및 비용·성능 비교

NYU 상하이 연구IT팀(RITS)은 2026년 12월 16일 기술 해설에서 제미나이 디시전 2가 123ms 응답 속도로 Decision Index 공동 1위에 올랐으나, 입력 100만 토큰당 0.10달러 가격은 동일 점수대 경쟁 모델 대비 약 2.4배 수준이라고 분석했다.[6] 구글 공식 문서와 외부 해설 모두 확률 점수의 의미와 적용 임계값은 실제 서비스 환경의 오류 허용 수준에 맞춰 별도 검증해야 함을 강조한다.[4][5]

## 제미나이 디시전 2 확인 범위와 미확인 사항

이 문서는 구글 딥마인드의 2026년 12월 15일 공식 발표, Google Cloud 모델·Decisions API 문서 및 릴리스 노트, Vercel 12월 15일 변경 기록, NYU 상하이 연구IT팀의 12월 16일 기술 해설을 바탕으로 작성했다.[1][2][3][4][5][6]

2026년 12월 17일 현재 고위험 실사용 업무 분야별 실제 오분류율, 제3자 기관의 장기 독립 검증 결과, 외부 게이트웨이별 과금·모달리티 지원 차이는 확인되지 않았다.[5][6]

## 자주 묻는 질문

### 제미나이 디시전 2는 일반 생성형 챗봇 모델과 무엇이 다른가요?

자유 문장을 한 단어씩 생성하는 대신 텍스트·이미지·오디오·영상·PDF 입력을 고정된 예/아니오·객관식·루브릭 질문에 비추어 단일 패스로 확률 점수만 출력하며 출력 토큰 비용이 없습니다. [1][6]

### 지원 입력과 API 가격은 어떻게 되나요?

네이티브 텍스트·이미지·오디오·영상·PDF를 지원하며 입력 토큰 100만 개당 0.10달러, 출력 토큰 0달러(AI Studio 무료 구간 제공)로 요청당 공유 입력은 1회만 과금됩니다. [1][6]

### Gemini Decision 1에서 업그레이드할 때 주의할 점은 무엇인가요?

요청 형식은 동일하지만 Boolean 확률이 0~1 전 범위로 분포하고 Score 신뢰도 산출 방식이 바뀌었으므로 기존 확률·신뢰도 임계값을 반드시 재검토해야 합니다. [5]

### 어디에서 사용할 수 있나요?

Google AI Studio의 Gemini Decisions API, 기업용 Gemini 공개 미리보기, Google Cloud 및 Vercel AI Gateway·LangChain·OpenRouter 등 외부 프레임워크에서 이용할 수 있습니다. [1][3][5][6]

## 인용 문장

- 구글 딥마인드는 2026년 12월 15일 텍스트·이미지·오디오·영상·PDF를 네이티브로 지원하는 멀티모달 의사결정 모델 제미나이 디시전 2를 출시했다. [1][2]
- 제미나이 디시전 2는 예/아니오·객관식·루브릭 채점 질문에 대해 단일 패스로 확률 점수를 출력하며 입력 100만 토큰당 0.10달러, 출력 토큰 0달러로 과금된다. [1][4][6]
- 구글 딥마인드는 Artificial Analysis Decision Index에서 이전 버전 대비 13점 향상됐으며 2026년 11월 11일 API 출시 이후 300억 건 이상의 의사결정이 처리됐다고 밝혔다. [1][6]
- Vercel은 12월 15일 AI Gateway에 google/gemini-decision-2를 추가하며 Decision 1 대비 확률·신뢰도 분포 변화에 따른 임계값 재점검을 권고했다. [5]
- 2026년 12월 17일 기준 실사용 분야별 오류율, 독립 검증 결과 및 서비스·게이트웨이별 세부 과금·지원 차이는 미확인 상태다. [5][6]

## 연표

- 2026-11-11: 구글이 Gemini Decision 1과 함께 Gemini Decisions API를 출시한다. [6]
- 2026-12-15: 구글 딥마인드가 Google AI Studio·기업용 Gemini 공개 미리보기에 제미나이 디시전 2를 출시하고 Vercel AI Gateway도 지원을 공지한다. [1][3][5]

## 출처

1. Gemini Decision 2: A frontier decision model. Google DeepMind (The Keyword). 게시일 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ (확인일 2026-12-17; tier 3: official site)
2. Gemini Decision 2 Model Documentation. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/gemini/decision (확인일 2026-12-17; tier 3: official site)
3. Gemini Platform Release Notes. Google Cloud. 게시일 2026-12-15. https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes (확인일 2026-12-17; tier 3: official site)
4. Decisions API Overview. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions (확인일 2026-12-17; tier 3: official site)
5. Gemini Decision 2 now available on AI Gateway. Vercel. 게시일 2026-12-15. https://vercel.com/changelog/gemini-decision-2-now-available-on-ai-gateway (확인일 2026-12-17; tier 3: official site)
6. Gemini Decision 2 Ties the Top of the Decision Index at 123 ms. NYU Shanghai Research IT Services. 게시일 2026-12-16. https://rits.shanghai.nyu.edu/ai/gemini-decision-2-ties-the-top-of-the-decision-index-at-123-ms/ (확인일 2026-12-17; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "제미나이 디시전 2 (Gemini Decision 2)." 버전 9c130193, 2026-12-17. https://mimirwiki.com/ko/wiki/gemini-decision-2
---

Canonical page: [https://mimirwiki.com/ko/wiki/gemini-decision-2](https://mimirwiki.com/ko/wiki/gemini-decision-2)
