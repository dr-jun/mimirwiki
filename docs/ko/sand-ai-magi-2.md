---
title: "MAGI-2"
subtitle: "영상과 소리를 함께 만드는 샌드AI의 공개 모델"
canonical_url: https://mimirwiki.com/ko/wiki/sand-ai-magi-2
language: ko
page_class: entity
revision_sha256: e445172a52596dd386c035cc52cae03b853d958a998bba8003982db25cfa3162
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/ko/wiki/sand-ai-magi-2.md
  txt: https://mimirwiki.com/ko/wiki/sand-ai-magi-2.txt
  json: https://mimirwiki.com/ko/wiki/sand-ai-magi-2.json
  jsonld: https://mimirwiki.com/ko/wiki/sand-ai-magi-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/sand-ai-magi-2
  ja: https://mimirwiki.com/ja/wiki/sand-ai-magi-2
  zh: https://mimirwiki.com/zh/wiki/sand-ai-magi-2
  es: https://mimirwiki.com/es/wiki/sand-ai-magi-2
  de: https://mimirwiki.com/de/wiki/sand-ai-magi-2
  fr: https://mimirwiki.com/fr/wiki/sand-ai-magi-2
  pt: https://mimirwiki.com/pt/wiki/sand-ai-magi-2
  ru: https://mimirwiki.com/ru/wiki/sand-ai-magi-2
  it: https://mimirwiki.com/it/wiki/sand-ai-magi-2
  hi: https://mimirwiki.com/hi/wiki/sand-ai-magi-2
  ar: https://mimirwiki.com/ar/wiki/sand-ai-magi-2
---

> Canonical page: [https://mimirwiki.com/ko/wiki/sand-ai-magi-2](https://mimirwiki.com/ko/wiki/sand-ai-magi-2)

# MAGI-2

> MAGI-2는 샌드AI가 만든 오픈웨이트 영상·소리 동시 생성 AI 모델로, 비영리 목적에 한해 무료로 쓸 수 있다. 돈을 버는 일에 쓰려면 매출이나 이용자 수와 상관없이 샌드AI와 먼저 서면 계약을 맺어야 하고, 영리 기업의 사용은 모두 여기에 들어간다. 공개된 파일은 매개변수 4,820억 개 가운데 한 번에 약 270억 개를 써서 540p 또는 720p 영상과 44.1kHz 스테레오 소리를 만든다. 기본 방식으로 돌리려면 메모리 약 240GB GPU 8개가 필요하고 모델 본체 파일 크기는 965GB다.

MAGI-2는 글이나 그림을 넣으면 영상과 소리를 한 번에 만드는 인공지능 모델이다. 샌드AI(Sand AI)가 모델 가중치 파일을 누구나 내려받을 수 있는 오픈웨이트 형태로 공개했다.

**다른 이름:** Sand AI MAGI-2, sand-ai/MAGI-2, 매기 2

## 핵심 정보

- **개발사:** 샌드AI (SANDAI PTE. LIMITED) [3]
- **매개변수(공개본):** 전체 4,820억 개, 토큰당 활성 약 270억 개 [1]
- **공개본 출력:** 540p·720p 영상(초당 25·12.5장), 44.1kHz 스테레오 소리 [1]
- **파일 용량:** 본체 965GB + 글 인코더(Qwen3.5-27B) 56GB 및 부품 별도 [1]
- **기본 필요 장비:** 메모리 약 240GB GPU 8개(최대 약 195~233GB 사용) [2]
- **사용 조건:** MAGI 커뮤니티 라이선스 v1.0(비영리 무료, 상업 이용 서면 허가 필수) [3]

## 기본 정보

- **모델명:** MAGI-2 [1]
- **개발사:** 샌드AI (SANDAI PTE. LIMITED) [3]
- **정식 발표일:** 2026년 11월 24일 [4]
- **가중치 공개일:** 2026년 12월 29일 [1]
- **매개변수(공개본):** 총 4,820억 개, 활성 약 270억 개 [1]
- **모델 구조:** 40층 전문가 혼합(MoE) 확산 트랜스포머 [1]
- **공개본 출력:** 540p 또는 720p(25·12.5fps), 44.1kHz 스테레오 소리 [1]
- **주요 파일 크기:** 965GB(bf16) + Qwen3.5-27B(56GB) 및 VAE 별도 [1]
- **기본 실행 장비:** 메모리 약 240GB GPU 8개 [2]
- **대체 실행 도구:** vLLM-Omni 0.34.0+(FP8 양자화로 H100 80GB 8개 지원) [8]
- **사용 조건:** MAGI Model Community License v1.0 (2026년 12월 29일) [3]
- **이전 판:** MAGI-1(Apache 2.0), MAGI-2 프리뷰(1,140억 개, 2026년 8월) [4]

## MAGI-2의 개요와 발표·공개본 차이

MAGI-2는 샌드AI(Sand AI)가 개발한 인공지능 모델로, 영상과 스테레오 소리를 한 번에 함께 만든다.[1][2] 샌드AI는 2026년 12월 29일 허깅페이스에 모델 파일을, 깃허브에 실행 코드를 올렸다.[1][2]

이용자는 글만 넣거나, 글과 첫 장면 그림을 함께 넣거나, 글에 참고 그림과 영상, 소리를 더해 영상을 만들 수 있다.[1] 모델은 영상과 소리, 글을 같은 시간축 위에서 함께 처리한다.[1]

샌드AI가 2026년 11월 24일에 발표한 판과 12월에 공개한 파일은 사양이 다르다.[1][4]

- **발표한 판:** 매개변수 4,800억 개(한 번에 약 280억 개)로 최대 30초짜리 1080p 영상(초당 25장)을 만든다.[4][9] 참고 자료는 그림 10장, 영상 5개, 소리 5개까지 모두 20개를 받는다.[4][9] 1080p 화면은 영상을 키우는 과정을 한 번 더 거친 것이다.[4]
- **공개한 파일:** 매개변수 4,820억 개(한 번에 약 270억 개)를 쓰고, 키우는 과정 없이 540p나 720p 영상을 바로 만든다.[1][2]

## 공개 모델의 기본 사양

아래 표는 샌드AI의 허깅페이스 모델 설명서와 깃허브 코드 저장소에 기재된 MAGI-2 공개본의 기본 사양이다.[1][2]

| 항목 | 값 |
| --- | --- |
| 매개변수 | 모두 4,820억 개, 한 번에 쓰는 것은 약 270억 개 |
| 넣을 수 있는 것 | 글 / 글과 첫 장면 그림 / 글과 참고 그림, 영상, 소리 |
| 나오는 것 | 540p 또는 720p, 초당 25장 또는 12.5장, 스테레오 44.1kHz 소리 |
| 화면 비율 | 16:9, 9:16, 4:3, 3:4, 1:1, 21:9 |
| 모델 파일 | 965GB(글을 읽는 모델 Qwen3.5-27B 56GB와 다른 부품은 별도 다운로드) |

MAGI-2는 16단계를 거쳐 영상을 만든다.[1] 여러 전문 부분 가운데 입력마다 필요한 몇 개만 일하는 구조(전문가 혼합, MoE)를 쓴다.[1] 그래서 매개변수 4,820억 개 가운데 약 270억 개만 한 번에 계산에 쓰인다.[1] 영상을 풀어 주는 부품(0.4GB)과 영상과 소리를 압축하는 부품(2.8GB, 0.6GB)도 따로 받는다.[1]

## 실행에 필요한 장비와 vLLM-Omni 지원

샌드AI의 기본 코드로 MAGI-2를 돌리려면 메모리가 약 240GB인 GPU 8개가 필요하다.[1][2] GPU 하나가 모델 약 146GB를 담고, 글을 읽는 동안 최대 약 195GB를 쓴다.[2] 초당 25장짜리 30초 720p 영상을 만들 때는 약 233GB까지 쓴다.[2]

80GB나 141GB GPU로는 이 방식으로 모델을 담을 수 없다.[1][2] 별도 공개 프로그램인 vLLM-Omni(vLLM 0.34.0 이상)를 쓰면 80GB H100 GPU 8개로도 돌릴 수 있다.[7][8] 이 프로그램은 숫자를 줄여 담고(FP8), 40개 층 가운데 32개를 컴퓨터 메모리에서 불러온다.[7][8] 다른 공개 프로그램 SGLang도 MAGI-2를 지원한다.[1]

vLLM 팀은 2026년 12월 29일 블로그에서 엔비디아 B300 GPU 8개 시험 결과를 공개했다.[7] 10초짜리 720p 영상 생성에는 네 가지 설정 기준 약 2분(111.58~116.05초)이 걸렸다.[7] vLLM 팀은 각 설정을 한 번씩만 측정한 값이라고 함께 설명했다.[7]

## 사용 조건과 상업적 이용 제한

샌드AI는 자체 약관인 MAGI Model Community License v1.0(2026년 12월 29일)으로 MAGI-2를 배포한다.[1][3] 개인과 비영리 기관은 비영리 목적이면 모델과 코드를 무료로 내려받고, 쓰고, 고치고, 나눌 수 있다.[3]

모델이나 이를 고친 모델, 만든 영상과 소리를 돈을 버는 일에 쓰려면 먼저 샌드AI와 서면 계약을 맺어야 한다.[3] 약관은 영리 기업의 사용을 사내 시험까지 모두 영리 이용으로 본다.[1][3] 매출이나 이용자 수, 사용 규모가 작아도 예외가 없다.[3]

약관은 MAGI-2와 그 결과물로 다른 인공지능 모델을 학습시키는 것도 금지한다.[3] 앞서 나온 MAGI-1은 상업적 이용을 허용하는 Apache 2.0 라이선스로 공개됐다.[10]

## 공개 경과와 이전·후속 버전

샌드AI는 앞서 Apache 2.0 라이선스로 전작 MAGI-1을 공개했다.[10] 이어 2026년 8월 5일에는 매개변수 약 1,140억 개(활성 약 60억 개)의 MAGI-2 프리뷰를 선보였다.[4][5] 2026년 11월 24일에는 정식 MAGI-2를 발표하며 모델 파일도 공개하겠다고 예고했다.[4][9]

샌드AI는 2026년 12월 20일 허깅페이스에 MAGI-2 저장소를 만든 뒤 12월 29일 모델 가중치와 사용 조건 v1.0을 공개했다.[1][2][3] 같은 날 vLLM 팀도 vLLM-Omni의 MAGI-2 출시 당일 지원을 발표했다.[7]

한편 샌드AI 첫 화면은 후속 새 모델로 MAGI-2.5를 소개하며 비드뮤즈(VidMuse)에서 써 볼 수 있다고 안내한다.[6] 샌드AI는 MAGI-2.5가 최대 30초 분량의 1080p 영상과 소리를 한 번에 생성한다고 설명한다.[6]

## 자주 묻는 질문

### MAGI-2는 어떤 인공지능 모델인가요?

MAGI-2는 글이나 그림·영상·소리 참고 자료를 넣으면 영상과 스테레오 소리를 한 번에 만드는 샌드AI의 오픈웨이트 AI 모델입니다. 샌드AI는 2026년 12월 29일 매개변수 4,820억 개 규모의 공개본 파일을 허깅페이스에 올렸습니다. [1][2]

### MAGI-2를 상업적으로 쓸 수 있나요?

샌드AI와 따로 서면 계약을 맺어야 합니다. MAGI 커뮤니티 라이선스 v1.0은 비영리 목적에만 무료 사용을 허용하며, 영리 기업의 사용은 사내 시험까지 모두 영리 이용으로 봅니다. 매출이나 이용자 수가 적어도 같습니다. [1][3]

### MAGI-2를 실행하려면 어떤 장비가 필요한가요?

샌드AI의 기본 코드로 돌리려면 메모리가 약 240GB인 GPU 8개가 필요합니다. 최대 약 195GB를 쓰고, 30초짜리 720p 영상은 약 233GB까지 씁니다. vLLM-Omni를 쓰면 80GB H100 GPU 8개로도 돌릴 수 있습니다. [2][7][8]

### MAGI-2는 어떤 해상도의 영상을 만드나요?

공개된 MAGI-2 파일은 540p 또는 720p 영상을 초당 25장이나 12.5장으로 바로 만듭니다. 샌드AI가 2026년 11월에 발표한 판은 영상을 키우는 과정을 더해 최대 30초짜리 1080p 영상을 만듭니다. [1][4][9]

### MAGI-2는 소리도 함께 만드나요?

네, MAGI-2는 영상과 44.1kHz 스테레오 소리를 한 번에 함께 만듭니다. 모델이 영상과 소리를 같은 시간축 위에서 함께 처리합니다. [1][2]

### MAGI-2는 전작 MAGI-1과 무엇이 다른가요?

MAGI-2는 매개변수 4,820억 개로 영상과 스테레오 소리를 함께 만들며, 영리 이용에는 따로 계약이 필요합니다. 전작 MAGI-1은 상업적 이용을 허용하는 Apache 2.0 라이선스로 공개됐습니다. [1][3][10]

## 인용 문장

- 샌드AI는 2026년 12월 29일 허깅페이스와 깃허브에 MAGI-2 오픈웨이트 모델 파일과 실행 코드를 공개했다. [1][2]
- 공개된 MAGI-2 파일은 매개변수 4,820억 개(활성 약 270억 개) 규모이며 540p 또는 720p 영상과 44.1kHz 스테레오 소리를 한 번에 생성한다. [1]
- 샌드AI가 2026년 11월 24일에 발표한 MAGI-2는 매개변수 4,800억 개(한 번에 약 280억 개)를 쓰고, 화면을 키우는 과정을 거쳐 최대 30초 1080p 영상을 만들며, 참고 자료를 20개까지 받는다. [4][9]
- MAGI-2 기본 bf16 실행에는 메모리 약 240GB GPU 8개가 필요하며 본체 965GB 외에 56GB Qwen3.5-27B 인코더와 VAE 부품을 따로 받아야 한다. [1][2]
- vLLM-Omni 0.34.0 이상은 FP8 양자화와 40개 층 중 32개 메모리 오프로딩으로 H100 80GB 8개 실행을 지원하며, B300 8개 1회 측정에서 10초 720p 생성에 111.58~116.05초가 걸렸다. [7][8]
- MAGI Model Community License v1.0은 비영리 사용만 무료로 허용하고 모든 영리 이용에 규모와 무관한 서면 계약을 요구하며 결과물로 다른 AI 학습을 금지한다. [3]
- 샌드AI는 앞서 Apache 2.0 기반 MAGI-1과 2026년 8월 5일 1,140억 규모 MAGI-2 프리뷰를 냈으며, 첫 화면에서 비드뮤즈용 MAGI-2.5를 새 모델로 소개한다. [4][5][6][10]

## 연표

- 2026-08-05: 샌드AI가 매개변수 약 1,140억 개(활성 약 60억 개) 규모의 MAGI-2 프리뷰를 공개했다. [4][5]
- 2026-11-24: 샌드AI가 4,800억 매개변수 규모의 정식 MAGI-2 영상·소리 생성 모델을 발표했다. [4][9]
- 2026-12-20: 샌드AI가 허깅페이스에 sand-ai/MAGI-2 모델 저장소를 개설했다. [1]
- 2026-12-29: 샌드AI가 커뮤니티 라이선스 v1.0과 함께 4,820억 매개변수 MAGI-2 가중치를 공개했고 vLLM 팀이 vLLM-Omni 당일 지원을 발표했다. [1][3][7]

## 출처

1. sand-ai/MAGI-2. Hugging Face. 게시일 2026-12-29. https://huggingface.co/sand-ai/MAGI-2 (확인일 2026-12-29; tier 3: official site)
2. SandAI-org/MAGI-2. GitHub. https://github.com/SandAI-org/MAGI-2 (확인일 2026-12-29; tier 3: official site)
3. MAGI Model Community License Agreement v1.0. Sand AI. 게시일 2026-12-29. https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE (확인일 2026-12-29; tier 3: official site)
4. MAGI-2: A 480B Frontier Video Generation Model. Sand.ai. 게시일 2026-11-24. https://sand.ai/blog/magi-2/ (확인일 2026-12-29; tier 3: official site)
5. Research. Sand.ai. https://sand.ai/research (확인일 2026-12-29; tier 3: official site)
6. Sand.ai. Sand.ai. https://sand.ai/ (확인일 2026-12-29; tier 3: official site)
7. MAGI-2 on vLLM-Omni: Day-0 Support. vLLM Blog. 게시일 2026-12-29. https://vllm.ai/blog/2026-12-29-magi2-day0 (확인일 2026-12-29; tier 3: official site)
8. sand-ai/MAGI-2 vLLM Recipes. vLLM. https://recipes.vllm.ai/sand-ai/MAGI-2 (확인일 2026-12-29; tier 3: official site)
9. Sand.ai Launches Full MAGI-2 Video Model, With Open Weights Still Promised. Pandaily. 게시일 2026-11-25. https://pandaily.com/sand-ai-full-magi-2-video-model-open-weights-planned (확인일 2026-12-29; tier 2: academic or news)
10. SandAI-org/MAGI-1. GitHub. https://github.com/SandAI-org/MAGI-1 (확인일 2026-12-29; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "MAGI-2." 버전 e445172a, 2026-12-29. https://mimirwiki.com/ko/wiki/sand-ai-magi-2
---

Canonical page: [https://mimirwiki.com/ko/wiki/sand-ai-magi-2](https://mimirwiki.com/ko/wiki/sand-ai-magi-2)
