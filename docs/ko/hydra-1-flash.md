---
title: "하이드라 1 플래시 (Hydra 1 Flash, Perplexity)"
subtitle: "GLM-5.3-Flash 기반 오픈웨이트 321B MoE 멀티에이전트 리서치 AI 모델"
canonical_url: https://mimirwiki.com/ko/wiki/hydra-1-flash
language: ko
page_class: entity
revision_sha256: 3ef039c67e6a918afbdb9e0478e9ead729ffb735a0d44fbab4c045ec601f5987
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ko/wiki/hydra-1-flash.md
  txt: https://mimirwiki.com/ko/wiki/hydra-1-flash.txt
  json: https://mimirwiki.com/ko/wiki/hydra-1-flash.json
  jsonld: https://mimirwiki.com/ko/wiki/hydra-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hydra-1-flash
  ja: https://mimirwiki.com/ja/wiki/hydra-1-flash
  zh: https://mimirwiki.com/zh/wiki/hydra-1-flash
  es: https://mimirwiki.com/es/wiki/hydra-1-flash
  de: https://mimirwiki.com/de/wiki/hydra-1-flash
  fr: https://mimirwiki.com/fr/wiki/hydra-1-flash
  pt: https://mimirwiki.com/pt/wiki/hydra-1-flash
  ru: https://mimirwiki.com/ru/wiki/hydra-1-flash
  it: https://mimirwiki.com/it/wiki/hydra-1-flash
  hi: https://mimirwiki.com/hi/wiki/hydra-1-flash
  ar: https://mimirwiki.com/ar/wiki/hydra-1-flash
---

> Canonical page: [https://mimirwiki.com/ko/wiki/hydra-1-flash](https://mimirwiki.com/ko/wiki/hydra-1-flash)

# 하이드라 1 플래시 (Hydra 1 Flash, Perplexity)

> 하이드라 1 플래시(Hydra 1 Flash)는 퍼플렉시티가 2026년 12월 16일 MIT 라이선스로 공개한 321B MoE 오픈웨이트 리서치 모델(기반 모델 zai-org/GLM-5.3-Flash)이다. 12월 21일 제출된 논문(arXiv:2612.35149)은 동료 심사 전 사전공개본이다. 독립 벤치마크 Vals AI(2026년 12월 25일 기준)에서 Legal Research Bench v2 55.77%(54개 중 13위, 테스트당 $0.09), Finance Agent v2.1 63.52%(60개 중 26위, $0.06)를 기록했으며 컨텍스트 1M, 최대 출력 33k, 토큰 단가 입력 $0.15 / 출력 $0.50(100만 토큰당), 텍스트 전용 입력으로 표시된다. Hugging Face FP8 가중치 파일 62개의 디스크 용량은 328.34GB다. GB300 학습 규모와 WANDR·DSQA-300·BrowseComp-300 수치는 회사 자체 발표로 독립 평가와 구분된다.

하이드라 1 플래시(Hydra 1 Flash, perplexity-ai/hydra-1-flash)는 퍼플렉시티(Perplexity)가 2026년 12월 16일 MIT 라이선스로 공개한 오픈웨이트 멀티에이전트 웹 리서치 AI 모델이다. 3,210억(321B) 파라미터 전문가 혼합(MoE) 기반 모델 zai-org/GLM-5.3-Flash 위에 대규모 비동기 강화학습(RL)을 적용해, 여러 에이전트가 실시간 웹 검색·코드 실행 샌드박스·직접 메시징으로 협업하도록 설계했다. 오픈소스 하네스(github.com/perplexityai/hydra)와 함께 2026년 12월 21일 동료 심사 전 사전공개 논문(arXiv:2612.35149)이 제출되었다.

**다른 이름:** Hydra 1 Flash, Perplexity Hydra 1 Flash, perplexity-ai/hydra-1-flash, arXiv:2612.35149

## 핵심 정보

- **개발사·공개일:** Perplexity(미국), 2026년 12월 16일 공개 [2]
- **기반 모델·구조:** zai-org/GLM-5.3-Flash (321B MoE, 45층, 라우팅 전문가 288개·활성 8개) [7]
- **라이선스·논문:** MIT 라이선스(가중치), arXiv:2612.35149 사전공개(2026-12-21, 심사 전) [1]
- **독립 평가 (Vals AI):** Legal Research Bench v2 55.77%(#13/54), Finance Agent v2.1 63.52%(#26/60) (기준 2026-12-25) [2]
- **사양·비용·용량:** 컨텍스트 1M, 출력 33k, $0.15/$0.50(100만 토큰), FP8 가중치 328.34GB [2]

## 기본 정보

- **모델명:** Hydra 1 Flash (perplexity-ai/hydra-1-flash) [5]
- **개발사:** Perplexity [2]
- **공개일:** 2026년 12월 16일 [2]
- **기반 모델:** zai-org/GLM-5.3-Flash (321B MoE) [5]
- **아키텍처 (config.json):** Glm5NextForConditionalGeneration (45층, hidden 4096, 전문가 288+공유 1, 활성 8) [7]
- **가중치 형식·용량:** FP8 safetensors (62개 샤드, 328.34GB / 305.79GiB, 전체 저장소 328.37GB) [7]
- **라이선스:** MIT 라이선스 (Hugging Face 가중치) [6]
- **컨텍스트 / 최대 출력:** 1M(1,048,576) / 33k(평가 설정 32,768) [2]
- **토큰 비용 (Vals AI):** 입력 $0.15 / 출력 $0.50 (100만 토큰당) [2]
- **입력 모달리티:** 텍스트 전용 (이미지·비디오·파일 미지원 표기) [2]
- **기술 논문:** arXiv:2612.35149 (사전공개, 2026-12-21 제출) [1]

## 공개 배경, 라이선스 및 사전공개 논문 상태

퍼플렉시티는 2026년 12월 16일 **하이드라 1 플래시(Hydra 1 Flash, `perplexity-ai/hydra-1-flash`)**를 **MIT 라이선스** 오픈웨이트 리서치 모델로 공개했다(Hugging Face 모델 카드 및 `LICENSE` 확인).[2][5][6] 관련 에이전트 하네스와 대화형 CLI는 `github.com/perplexityai/hydra`에 공개되어 있다.[4][9] 독립 기술 매체 TMC Insight는 2026년 12월 17일 기사에서 멀티에이전트 리서치 비용 절감을 겨냥한 오픈웨이트 모델 출시로 보도했다.[3]

기술 논문 *Hydra: Scaling Multi-Agent Reinforcement Learning for Research*(`arXiv:2612.35149`, Arnav Gudibande 등 10인)는 **2026년 12월 21일** 제출되었다.[1] 이 논문은 **동료 심사(peer review) 전 사전공개본(preprint)**이므로, 내부 학습 설계와 성능 주장은 학술지 검증 합의가 아닌 저자·회사 발표로 구분한다.[1]

## 기반 모델, 구조 및 Hugging Face 가중치 용량

Hugging Face 태그는 기반 모델이 **`zai-org/GLM-5.3-Flash`**(`base_model:quantized:zai-org/GLM-5.3-Flash`, `glm5_next`, `fp8`, `safetensors`)임을 표시한다.[5][8] `config.json` 기준 구조는 `Glm5NextForConditionalGeneration`이며 FP8 양자화(`weight_block_size: [128, 128]`, dynamic activation), 텍스트 백본 **45층**, 은닉 크기 **4,096**, **라우팅 전문가 288개(토큰당 8개 활성)** 및 **공유 전문가 1개**, 최대 위치 임베딩 **1,048,576**, 어휘 크기 `154,880`으로 정의되어 있다.[7]

Hugging Face 저장소(총 74개 파일)의 **`.safetensors` 가중치 62개 합계는 328,337,455,904바이트(328.34GB / 305.79GiB)**이고, 전체 저장소 용량은 **328,366,460,197바이트(328.37GB / 305.82GiB)**다.[7] 실제 구동 시 필요한 GPU VRAM은 추론 엔진·KV 캐시 길이·배치 크기에 따라 달라지며 파일 메타데이터에는 적혀 있지 않다.

## 학습 규모와 퍼플렉시티 자체 발표 내용

퍼플렉시티 블로그와 `arXiv:2612.35149`에 따르면 하이드라는 동일한 정책 가중치를 공유하는 여러 에이전트가 코드 실행 샌드박스 안에서 웹 검색·문서 파싱을 수행하고 직접 메시징과 공유 작업공간으로 분업하도록 학습되었다.[1][4] 표 기반 과제에서는 풀이자(solver)와 채점자(grader)가 같은 표를 공유하며, 불확실할 때 추측 대신 명시적인 `unverified` 판정을 낼 수 있게 설계했다고 설명한다.[4]

아래 학습 자원 및 내부 벤치마크 수치는 **퍼플렉시티 자체 발표(블로그·사전공개 논문)**다:[1][4]

- **학습 연산·토큰:** 최종 비동기 RL 실행에서 321B MoE 모델을 **NVIDIA GB300 GPU 1,000장에서 약 5일간** 학습하며 동시 라이브 웹 샌드박스 최대 **12,000개**, 과제 **7만 개 이상**, 장문 롤아웃 **30만 건 이상**, 토큰 **2,000억 개 이상**을 사용했고, 한 달간의 전체 실험에는 약 **43조 토큰**을 소비했다고 밝혔다.[1][4]
- **자체 벤치마크:** **`WANDR`**, **`DSQA-300`**, **`BrowseComp-300`**에서 품질-비용 파레토 프론티어를 크게 개선했다고 주장한다(BrowseComp-300·DSQA-300은 학습 데이터 제외 설명).[1][4]
- **비용 비교 주장:** 블로그(TMC Insight 인용)는 `WANDR` 고추론(high effort) 기준 Claude Opus 5.5와 동등한 성능을 5분의 1 미만 비용(모델·검색·수집 합산)으로 달성했다고 주장한다.[3][4]

## 독립 벤치마크(Vals AI) 및 API 사양

독립 평가 플랫폼 **Vals AI**가 기록한 하이드라 1 플래시의 측정치와 사양(기본 제공사: Perplexity, `temperature: 1`, `top_p: 1`, `max_output_tokens: 32,768`, `reasoning_effort: high`)은 다음과 같다.[2]

| 항목 / 벤치마크 (Vals AI) | 점수 / 사양 | 순위 | 테스트당 비용 | 지연 시간 |
| --- | --- | --- | --- | --- |
| **Legal Research Bench v2** | 55.77% (±3.45) | **#13 / 54** | $0.09 | 4m 41s |
| **Finance Agent v2.1** | 63.52% (±2.05) | **#26 / 60** | $0.06 | 94.47s |
| **표시 종합 정확도** | 59.64% | N/A | N/A | 평균 3m 8s |
| **컨텍스트 / 최대 출력** | 1M / 33k 토큰 | N/A | 입력 $0.15 / 출력 $0.50 (100만 토큰당) | N/A |
| **입력 모달리티** | 텍스트 전용 | N/A | 이미지·비디오·파일 미지원 | N/A |

논문과 TMC Insight는 Legal Research Bench v2에서 법률 특화 학습 없이 **오픈웨이트 모델 1위**를 기록했다고 언급한다.[1][3] 다만 Finance Agent v2.1(60개 중 26위)에서는 순위가 더 낮아 영역별로 성능 편차가 나타난다.[2]

## 미확인 사항 및 한계

2026년 12월 25일 기준 확인되지 않은 사항은 다음과 같다.

- **동료 심사 여부:** `arXiv:2612.35149`는 사전공개본으로 정식 학술지·학회 동료 심사를 거치지 않았다.[1]
- **자체 벤치마크·학습량 독립 재현:** `WANDR`, `DSQA-300`, `BrowseComp-300` 점수와 GB300 학습 규모 주장은 제3자 독립 재현 결과가 확인되지 않았다.[1][4]
- **정확한 로컬 VRAM 요구량:** Hugging Face 파일 목록에서 확인되는 값은 디스크 용량(`328.34GB`, FP8 62개 샤드)뿐이며, 실제 컨텍스트 길이·동시 실행 환경별 GPU VRAM 요구치는 확인되지 않았다.[7]
- **비텍스트 입력:** Vals AI 기준 이미지·비디오·파일 입력은 미지원으로 표시된다.[2]

## 자주 묻는 질문

### 하이드라 1 플래시의 기반 모델과 라이선스는 무엇인가요?

321B MoE 기반 모델 zai-org/GLM-5.3-Flash를 추가 학습해 만들었으며, Hugging Face 가중치는 MIT 라이선스로 공개되어 있습니다. 관련 에이전트 하네스도 GitHub에 오픈소스로 올라와 있습니다. [5][6][8][9]

### 독립 벤치마크 점수와 순위는 어떻게 나오나요?

Vals AI 독립 평가 기준 Legal Research Bench v2에서 55.77% ± 3.45(54개 중 13위, 테스트당 $0.09), Finance Agent v2.1에서 63.52% ± 2.05(60개 중 26위, $0.06)를 기록했습니다. 논문과 TMC Insight는 법률 벤치마크에서 오픈웨이트 1위였다고 전하나, 금융 벤치마크 순위는 상대적으로 낮았습니다. [1][2][3]

### 가중치 파일 디스크 용량은 얼마나 큰가요?

Hugging Face의 FP8 safetensors 가중치는 62개 샤드 합계 328.34GB(305.79GiB)이며 전체 74개 파일 합계는 328.37GB(305.82GiB)입니다. 실제 구동 VRAM 요구량은 추론 엔진과 컨텍스트 길이에 따라 달라집니다. [7]

### 컨텍스트 길이, 토큰 가격, 입력 형식 제한은 어떻게 되나요?

Vals AI 기준 컨텍스트 윈도우 1M, 최대 출력 33k(평가 설정 32,768), 100만 토큰당 입력 $0.15 / 출력 $0.50이며, 텍스트 입력만 지원(이미지·비디오·파일 미지원 표기)합니다. [2]

### arXiv:2612.35149 논문은 동료 심사를 마쳤나요?

아닙니다. 2026년 12월 21일 제출된 사전공개(preprint) 논문으로 동료 심사 전 상태이며, GB300 학습 규모와 WANDR·DSQA-300·BrowseComp-300 성능 개선 수치는 퍼플렉시티 자체 주장입니다. [1][4]

## 인용 문장

- 퍼플렉시티는 2026년 12월 16일 321B MoE 기반 모델 zai-org/GLM-5.3-Flash에서 추가 학습한 Hydra 1 Flash를 MIT 라이선스 오픈웨이트로 공개했다. [2][5][6][8]
- arXiv:2612.35149(2026년 12월 21일 제출)는 동료 심사 전 사전공개 논문이다. [1]
- Hugging Face 기준 FP8 safetensors 가중치 62개 샤드 총용량은 328.34GB(305.79GiB)이며, config.json은 45층·라우팅 전문가 288개(활성 8개)·max_position_embeddings 1,048,576을 명시한다. [7]
- 퍼플렉시티는 GB300 GPU 1,000장·약 5일 학습(실험 포함 약 43조 토큰) 및 WANDR·DSQA-300·BrowseComp-300 성능 개선을 자체 발표했다. [1][4]
- 독립 평가 Vals AI(2026년 12월 25일 기준) 기준 Legal Research Bench v2 55.77% ± 3.45(#13/54, $0.09), Finance Agent v2.1 63.52% ± 2.05(#26/60, $0.06), 컨텍스트 1M, 출력 33k, 입력 $0.15/출력 $0.50, 텍스트 전용이다. [2]

## 연표

- 2026-12-16: 퍼플렉시티가 MIT 라이선스로 Hydra 1 Flash 가중치와 GitHub 하네스를 공개했다. [2][5][9]
- 2026-12-17: 독립 매체 TMC Insight가 Hydra 1 Flash의 비용 효율 주장과 Legal Research Bench v2 결과를 보도했다. [3]
- 2026-12-21: 연구진이 사전공개 논문 arXiv:2612.35149('Hydra: Scaling Multi-Agent Reinforcement Learning for Research')를 제출했다. [1]

## 출처

1. Hydra: Scaling Multi-Agent Reinforcement Learning for Research (arXiv:2612.35149). arXiv. 게시일 2026-12-21. https://arxiv.org/abs/2612.35149 (확인일 2026-12-25; tier 2: academic or news)
2. Perplexity Hydra 1 Flash Benchmarks and Cost. Vals AI. 게시일 2026-12-16. https://www.vals.ai/models/perplexity_hydra-1-flash (확인일 2026-12-25; tier 2: academic or news)
3. Perplexity Releases Hydra 1 Flash to Cut AI Research Costs. TMC Insight (TMCnet). 게시일 2026-12-17. https://insight.tmcnet.com/insight/perplexity-releases-hydra-1-flash-to-cut-ai-research-costs-ba0e05 (확인일 2026-12-25; tier 2: academic or news)
4. Hydra: Multi-agent reinforcement learning for research. Perplexity AI. 게시일 2026-12-16. https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research (확인일 2026-12-25; tier 3: official site)
5. perplexity-ai/hydra-1-flash (모델 카드). Hugging Face. 게시일 2026-12-16. https://huggingface.co/perplexity-ai/hydra-1-flash (확인일 2026-12-25; tier 3: official site)
6. perplexity-ai/hydra-1-flash LICENSE. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/LICENSE (확인일 2026-12-25; tier 3: official site)
7. perplexity-ai/hydra-1-flash config.json. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/config.json (확인일 2026-12-25; tier 3: official site)
8. zai-org/GLM-5.3-Flash (기반 모델 카드). Hugging Face. https://huggingface.co/zai-org/GLM-5.3-Flash (확인일 2026-12-25; tier 3: official site)
9. perplexityai/hydra (GitHub 저장소). GitHub / Perplexity AI. https://github.com/perplexityai/hydra (확인일 2026-12-25; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "하이드라 1 플래시 (Hydra 1 Flash, Perplexity)." 버전 3ef039c6, 2026-12-25. https://mimirwiki.com/ko/wiki/hydra-1-flash
---

Canonical page: [https://mimirwiki.com/ko/wiki/hydra-1-flash](https://mimirwiki.com/ko/wiki/hydra-1-flash)
