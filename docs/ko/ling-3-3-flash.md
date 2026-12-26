---
title: "링 3.3 플래시 (Ling-3.3-flash)"
subtitle: "앤트그룹 산하 inclusionAI가 MIT 라이선스로 공개한 560B/25B 네이티브 멀티모달 MoE 모델(1M 문맥)"
canonical_url: https://mimirwiki.com/ko/wiki/ling-3-3-flash
language: ko
page_class: entity
revision_sha256: f151140e12af91d8277fad29821b4afb6dd2b6c283c869638a289637caf4f3d3
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/ling-3-3-flash.md
  txt: https://mimirwiki.com/ko/wiki/ling-3-3-flash.txt
  json: https://mimirwiki.com/ko/wiki/ling-3-3-flash.json
  jsonld: https://mimirwiki.com/ko/wiki/ling-3-3-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/ling-3-3-flash
  ja: https://mimirwiki.com/ja/wiki/ling-3-3-flash
  zh: https://mimirwiki.com/zh/wiki/ling-3-3-flash
  es: https://mimirwiki.com/es/wiki/ling-3-3-flash
  de: https://mimirwiki.com/de/wiki/ling-3-3-flash
  fr: https://mimirwiki.com/fr/wiki/ling-3-3-flash
  pt: https://mimirwiki.com/pt/wiki/ling-3-3-flash
  ru: https://mimirwiki.com/ru/wiki/ling-3-3-flash
  it: https://mimirwiki.com/it/wiki/ling-3-3-flash
  hi: https://mimirwiki.com/hi/wiki/ling-3-3-flash
  ar: https://mimirwiki.com/ar/wiki/ling-3-3-flash
---

> Canonical page: [https://mimirwiki.com/ko/wiki/ling-3-3-flash](https://mimirwiki.com/ko/wiki/ling-3-3-flash)

# 링 3.3 플래시 (Ling-3.3-flash)

> 전작 Ling-3.2-flash(2026년 12월 7일) 공개 후 17일 만에 나온 Ling-3.3-flash는 같은 파라미터 규모에 압축 희소 어텐션, 72층 MoE 구조(전문가 512개 중 8개 활성), 선택적 DSpark 투기적 디코딩을 결합했다. 개발팀 모델 카드 자체 보고치 기준 Artificial Analysis Intelligence Index v5.1.1이 30점에서 41점, Terminal-Bench-Science 0.1이 19.1%에서 39.0%, HLE Diamond가 18.5에서 37.1, AutomationBench-AA가 64.4에서 78.7로 상승했다. vLLM·SGLang 공식 레시피가 H200·B200·B300·GB300 GPU 배포를 안내한다.

링 3.3 플래시(Ling-3.3-flash)는 앤트그룹 산하 inclusionAI가 2026년 12월 24일 MIT 라이선스로 공개한 오픈웨이트 네이티브 멀티모달 혼합전문가(MoE) 모델로, 전체 560B(SGLang 문서 표기 약 564B) 파라미터 중 토큰당 25B를 활성화한다. 블록-FP8 가중치로 텍스트·이미지·비디오 입력과 1,048,576토큰 문맥을 지원한다.

**다른 이름:** Ling-3.3-flash, inclusionAI/Ling-3.3-flash

## 핵심 정보

- **개발·라이선스:** inclusionAI (Ant Group), MIT 라이선스 [3]
- **공개일:** 2026년 12월 24일 (Ling-3.2-flash 이후 17일 만) [3]
- **파라미터:** 전체 560B(SGLang 문서 약 564B), 토큰당 25B 활성 [5]
- **문맥·입력 모달리티:** 1,048,576토큰 / 텍스트·이미지·비디오 입력 [4]
- **모델 카드 자체 보고 지표:** AAII v5.1.1 41점(+11), AutomationBench-AA 78.7점 [5]
- **SGLang 4× GB300 DSpark:** 기하평균 1.36× 가속 (1K c=1: 124.9→201.7 tok/s) (기준 2026-12-25) [2]

## 기본 정보

- **모델 ID:** inclusionAI/Ling-3.3-flash [3]
- **아키텍처:** BailingMoeV3VLForConditionalGeneration (bailing_moe_v3_vl) [4]
- **백본 구성:** 72층, 전문가 512개(8개 활성), 공유 전문가 1개, hidden 4,096 [4]
- **비전 인코더:** qwen3_moe_vit (27층, hidden 1,152, out 4,608) [4]
- **가중치 형식:** FP8 (e4m3, 128×128 블록), 디스크 약 567GB [2]
- **라이선스:** MIT [3]
- **전작:** inclusionAI/Ling-3.2-flash (2026년 12월 7일) [6]
- **허깅페이스 지표:** 다운로드 1,283회, 좋아요 293개 (2026-12-26 기준) [3]

## 링 3.3 플래시 아키텍처와 파라미터 구성

2026년 12월 24일 허깅페이스에 **MIT 라이선스**(`en`, `zh`, `image-text-to-text`)로 공개된 `inclusionAI/Ling-3.3-flash`는 전작 `Ling-3.2-flash`(2026년 12월 7일) 공개 후 17일 만에 나온 동일 체급 후속 모델이다.[3][6] 공식 모델 카드는 **전체 560B, 토큰당 활성 25B 파라미터**로 표기하며, SGLang의 12월 25일 문서는 약 **564B 파라미터**, 가중치 디스크 용량 약 **567GB**로 안내한다.[2][5]

`config.json` 기준 아키텍처는 `BailingMoeV3VLForConditionalGeneration`(`bailing_moe_v3_vl`)이며, `bailing_hybrid` 언어 백본(**72층**, 초기 밀집층 4층, **hidden size 4,096**, **라우팅 전문가 512개 중 토큰당 8개 활성** + 공유 전문가 1개, 어휘 **157,184**, 최대 문맥 **1,048,576토큰**)과 `qwen3_moe_vit` 비전 인코더(**27층**, hidden 1,152, out 4,608)로 구성된다.[4] 동적 **블록-FP8**(`e4m3`, `[128, 128]`) 양자화를 적용하되 비전 계층·임베딩·`lm_head`·일부 인덱서 및 라우터 가중치는 제외한다.[4] 멀티모달 전처리기(`BailingMM2Processor`)가 커스텀 코드로 제공돼 vLLM과 SGLang 모두 `--trust-remote-code` 옵션을 사용한다.[1][2]

## 전작 대비 벤치마크 변화 (모델 카드 자체 보고)

2026년 12월 26일 기준 공개된 모든 벤치마크 수치는 독립 리더보드 교차 확인 전이며, `inclusionAI`의 공식 모델 카드(`README.md`) 자체 보고치다.[5]

| 벤치마크 (모델 카드 자체 보고) | Ling-3.2-flash | Ling-3.3-flash | 변화 |
| --- | --- | --- | --- |
| Artificial Analysis Intelligence Index v5.1.1 | 30 | **41** | +11점 |
| Terminal-Bench-Science 0.1 | 19.1% | **39.0%** | +19.9%p |
| HLE Diamond | 18.5 | **37.1** | +18.6점 |
| AutomationBench-AA | 64.4 | **78.7** | +14.3점 |
| GDP.pdf (전체 요건 충족) | 24.8% | **38.0%** | +13.2%p |
| AA-Omniscience 환각률 (낮을수록 우수) | 34.7% | **20.8%** | 상대 -40% |
| AA-Omniscience 정확도 | 31.8% | **34.0%** | +2.2%p |

README는 함께 실은 일부 보조 평가(`SkillsBench`, `Toolathlon` 일부 과제의 채점 기준·환경 수정, `ProgramBench`·`SWE-Marathon v1.2`·`FrontierSWE v2`의 Claude Code 하니스 사용 등)의 평가 조건 조정 내역도 명시한다.[5]

## vLLM·SGLang 배포 레시피와 DSpark 가속

모델 공개 직후 주요 오픈소스 추론 엔진 두 곳이 전용 배포 레시피를 등록했다.[1][2]

- **vLLM Recipes**: `vllm` 나이틀리 기준으로 **8× H200** GPU에서 텐서·전문가 병렬화(TP+EP) 구성을 기본값으로 제공하며, 압축 희소 어텐션(compressed sparse attention)·블록-FP8·이미지/비디오 입력·프리픽스 캐싱·선택적 DSpark 투기적 디코딩을 지원한다.[1]
- **SGLang Cookbook (2026년 12월 25일 갱신)**: 전용 도커 이미지(`lmsysorg/sglang:ling-3.3-flash`)로 NVIDIA **GB300·B300·B200·H200** GPU를 지원하며, `ling3` 추론·도구 호출 파서 자동 설정, HiCache, prefill/decode 분리 서빙, 별도 드래프트 체크포인트(`inclusionAI/Ling-3.3-flash-dspark`) 기반 **DSpark** 디코딩을 안내한다.[2]

## SGLang 4× GB300(TP4) 처리량과 GSM8K 측정치

SGLang의 12월 25일 문서는 **4× NVIDIA GB300** GPU(TP4) 단일 노드에서 기본 디코딩과 **DSpark** 디코딩을 비교한 측정치(캐시 없음, 요청당 512토큰 생성)를 공개했다.[2]

| 입력 토큰 | 동시 클라이언트 | 기본 (출력 tok/s) | DSpark (출력 tok/s) | 가속 배수 |
| --- | --- | --- | --- | --- |
| 1K | 1 | 124.9 | **201.7** | 1.61× |
| 1K | 8 | 729.1 | **925.5** | 1.27× |
| 1K | 16 | 1,163.4 | **1,438.0** | 1.24× |
| 1K | 32 | 1,776.0 | **2,105.6** | 1.19× |
| 8K | 1 | 122.1 | **204.4** | 1.67× |
| 8K | 4 | 365.4 | **495.7** | 1.36× |
| 32K | 1 | 103.0 | **151.6** | 1.47× |
| 32K | 4 | 236.6 | **279.5** | 1.18× |

8개 워크로드 전체에서 DSpark는 **기하평균 1.36×** 가속을 기록했다.[2] GSM8K(탐욕 디코딩, 사고 모드 꺼짐, 동시 요청 32개, 768토큰 상한) 정확도는 기본 디코딩 **1,275/1,319(96.66%)**, DSpark **1,273/1,319(96.51%)**였다.[2]

## 검증 현황과 미확인 사항

2026년 12월 26일 기준 Artificial Analysis 등 **독립 제3자 리더보드에서의 교차 확인**은 완료되지 않았으며, v5.1.1·`AutomationBench-AA`·`GDP.pdf`·`AA-Omniscience`·`HLE Diamond` 점수는 모두 개발팀 자체 보고치다.[5] 별도의 학술 논문이나 독립 기술 보고서 URL도 함께 공개되지 않았다.[3][5]

DSpark 사용 시 별도 드래프트 저장소(`inclusionAI/Ling-3.3-flash-dspark`)의 접근 권한을 먼저 확인해야 하며, SGLang 문서는 검증된 2개 단일 노드 GB300 레시피 외의 임의 설정은 미검증 상태라고 명시한다.[2] 또한 모델 카드의 560B 표기와 SGLang 문서의 약 564B 표기 사이에 반올림 차이가 있다.[2][5]

## 자주 묻는 질문

### Ling-3.3-flash의 파라미터 수와 라이선스는 어떻게 되나요?

모델 카드 기준 전체 560B(SGLang 문서 표기 약 564B), 토큰당 활성 25B 파라미터이며 2026년 12월 24일 MIT 라이선스로 블록-FP8 가중치(디스크 약 567GB)로 공개됐습니다. [2][3][5]

### 전작 Ling-3.2-flash보다 어떤 벤치마크가 얼마나 좋아졌나요?

개발팀 모델 카드 자체 보고 기준으로 Artificial Analysis Intelligence Index v5.1.1이 30→41점, Terminal-Bench-Science 0.1이 19.1%→39.0%, HLE Diamond가 18.5→37.1, AutomationBench-AA가 64.4→78.7, GDP.pdf가 24.8%→38.0%로 올랐고 AA-Omniscience 환각률은 34.7%→20.8%로 낮아졌습니다. 독립 검증은 아직 확인되지 않았습니다. [5]

### vLLM과 SGLang 공식 레시피는 어떤 GPU 구성을 지원하나요?

vLLM 나이틀리 레시피는 8× H200(TP+EP)을 기본으로 하며, SGLang의 12월 25일 쿡북은 NVIDIA GB300·B300·B200·H200 GPU를 안내합니다(검증 벤치마크는 4× GB300 TP4 기준). [1][2]

### DSpark 투기적 디코딩은 무엇이며 효과가 얼마나 되나요?

별도 드래프트 체크포인트(inclusionAI/Ling-3.3-flash-dspark)를 붙이는 선택적 추론 가속 기능입니다. SGLang의 4× GB300 측정에서 GSM8K 정확도는 거의 동일(96.51% vs 96.66%)하면서 8개 워크로드 기하평균 1.36× 스트리밍 가속을 기록했습니다. [2]

### 텍스트 외에 이미지와 긴 동영상 입력도 처리할 수 있나요?

네, 가능합니다. 27층 비전 인코더와 1,048,576토큰 문맥 창을 갖춘 네이티브 멀티모달 모델로 텍스트·이미지·비디오 입력을 지원하며, BailingMM2Processor 실행을 위해 --trust-remote-code 옵션이 필요합니다. [2][4][5]

## 인용 문장

- 앤트그룹 산하 inclusionAI가 2026년 12월 24일 MIT 라이선스로 텍스트·이미지·비디오 입력 및 1,048,576토큰 문맥을 지원하는 Ling-3.3-flash를 공개했다. [3][4][5]
- config.json은 72층 bailing_hybrid MoE 백본(전문가 512개 중 8개 활성, hidden 4,096), 블록-FP8(e4m3, 128×128) 양자화, 27층 qwen3_moe_vit 비전 인코더를 정의한다. [4]
- 모델 카드는 Ling-3.2-flash 대비 Artificial Analysis Intelligence Index v5.1.1(30→41), Terminal-Bench-Science 0.1(19.1%→39.0%), HLE Diamond(18.5→37.1), AutomationBench-AA(64.4→78.7), AA-Omniscience 환각률(34.7%→20.8%) 개선을 자체 보고한다. [5]
- SGLang은 4× NVIDIA GB300(TP4) 환경에서 DSpark 투기적 디코딩이 8개 워크로드 기하평균 1.36× 가속(1K 입력 동시 1건 기준 124.9→201.7 tok/s)을 기록했다고 보고했다. [2]
- vLLM Recipes는 8× H200 GPU의 텐서·전문가 병렬화, FP8, 압축 희소 어텐션, 선택적 DSpark 기반 나이틀리 서빙 구성을 제공한다. [1]

## 연표

- 2026-12-07: inclusionAI가 허깅페이스에 Ling-3.2-flash를 공개한다. [6]
- 2026-12-24: inclusionAI가 MIT 라이선스와 560B/25B MoE·1M 문맥 구성을 갖춘 Ling-3.3-flash를 공개한다. [3][4][5]
- 2026-12-25: SGLang이 4× GB300 TP4 처리량과 GSM8K 측정치, DSpark 가이드를 담은 쿡북을 갱신한다. [2]

## 출처

1. inclusionAI/Ling-3.3-flash | vLLM Recipes. vLLM. https://recipes.vllm.ai/inclusionAI/Ling-3.3-flash (확인일 2026-12-26; tier 2: academic or news)
2. Ling-3.3-flash - SGLang Documentation. SGLang. 게시일 2026-12-25. https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash (확인일 2026-12-26; tier 2: academic or news)
3. inclusionAI/Ling-3.3-flash on Hugging Face. inclusionAI (Hugging Face). 게시일 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash (확인일 2026-12-26; tier 3: official site)
4. Ling-3.3-flash config.json. inclusionAI (Hugging Face). 게시일 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/config.json (확인일 2026-12-26; tier 3: official site)
5. Ling-3.3-flash README.md (Model Card). inclusionAI (Hugging Face). 게시일 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/README.md (확인일 2026-12-26; tier 3: official site)
6. inclusionAI/Ling-3.2-flash on Hugging Face. inclusionAI (Hugging Face). 게시일 2026-12-07. https://huggingface.co/inclusionAI/Ling-3.2-flash (확인일 2026-12-26; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "링 3.3 플래시 (Ling-3.3-flash)." 버전 f151140e, 2026-12-26. https://mimirwiki.com/ko/wiki/ling-3-3-flash
---

Canonical page: [https://mimirwiki.com/ko/wiki/ling-3-3-flash](https://mimirwiki.com/ko/wiki/ling-3-3-flash)
