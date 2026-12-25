---
title: "뉴트리노-2 (Neutrino-2)"
subtitle: "페르미온 리서치가 Inkling-2-Mini를 압축해 2026년 12월 공개한 파생 추론 모델"
canonical_url: https://mimirwiki.com/ko/wiki/neutrino-2
language: ko
page_class: entity
revision_sha256: 3490f49347634d7e2c479cbcf16551fe2289eb31b6faa3623e5203193cc8a587
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/neutrino-2.md
  txt: https://mimirwiki.com/ko/wiki/neutrino-2.txt
  json: https://mimirwiki.com/ko/wiki/neutrino-2.json
  jsonld: https://mimirwiki.com/ko/wiki/neutrino-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/neutrino-2
  ja: https://mimirwiki.com/ja/wiki/neutrino-2
  zh: https://mimirwiki.com/zh/wiki/neutrino-2
  es: https://mimirwiki.com/es/wiki/neutrino-2
  de: https://mimirwiki.com/de/wiki/neutrino-2
  fr: https://mimirwiki.com/fr/wiki/neutrino-2
  pt: https://mimirwiki.com/pt/wiki/neutrino-2
  ru: https://mimirwiki.com/ru/wiki/neutrino-2
  it: https://mimirwiki.com/it/wiki/neutrino-2
  hi: https://mimirwiki.com/hi/wiki/neutrino-2
  ar: https://mimirwiki.com/ar/wiki/neutrino-2
---

> Canonical page: [https://mimirwiki.com/ko/wiki/neutrino-2](https://mimirwiki.com/ko/wiki/neutrino-2)

# 뉴트리노-2 (Neutrino-2)

> 뉴트리노-2는 처음부터 학습한 모델이 아니라 Thinking Machines Lab의 26.4B 루프형 추론 모델 Inkling-2-Mini를 압축한 파생 모델로, 페르미온 리서치가 2026-12-23 공개했다. 가중치 파일은 4.80GB(NVIDIA)·4.84GB(Apple 실리콘)이며, 별도 계약 없는 무료 상업 이용은 매출과 누적 투자금이 모두 100만 달러 미만인 등록 조직으로 제한된다.

뉴트리노-2(Neutrino-2)는 처음부터 새로 학습한 모델이 아니라 Thinking Machines Lab의 264억(26.4B) 매개변수 루프형 추론 모델 'Inkling-2-Mini'를 압축·양자화한 파생 모델이다. 페르미온 리서치(Fermion Research)가 2026년 12월 23일 공개했으며, 가중치 파일 크기는 NVIDIA용 4.80GB, Apple 실리콘용 4.84GB다. Fermion-KV를 쓰면 131K 컨텍스트를 6.3GB RAM에서 구동할 수 있다고 개발사가 밝혔다. 속도·메모리·벤치마크 수치는 모두 개발사 자체 측정값이며 독립 검증은 확인되지 않았다. 기반 모델(Apache-2.0)과 달리 Fermion Community License 1.1이 적용돼, 최근 회계연도 매출과 누적 투자금이 모두 100만 달러 미만이고 사전 등록한 조직만 무료 상업 이용이 가능하다.

**다른 이름:** Neutrino-2, FermionResearch/Neutrino-2

## 핵심 정보

- **기반 모델:** Inkling-2-Mini 압축 파생본 (26.4B, 원본 Apache-2.0) [1]
- **공개일:** 2026-12-23 (페르미온 리서치) [4]
- **가중치 파일 크기:** 4.80GB (NVIDIA) / 4.84GB (Apple 실리콘) [1]
- **131K 컨텍스트 실행 메모리:** 6.3GB RAM (Fermion-KV 적용, 개발사 측정) [1]
- **라이선스:** Fermion Community License 1.1 (매출·누적투자 각 100만 달러 미만 등록 조직 무료 상업 이용) [2]

## 기본 정보

- **모델명:** Neutrino-2 [1]
- **배포사:** 페르미온 리서치 (Fermion Research) [1]
- **원본 기반 모델:** thinkingmachines/Inkling-2-Mini (2026-11-20, Apache-2.0) [7]
- **구조:** 26.4B 루프형 추론 모델 (압축 파생본) [4]
- **공개일:** 2026-12-23 [4]
- **가중치 파일 크기:** 4.80GB (NVIDIA, 4,795,427,584 B) / 4.84GB (Apple, 4,841,920,896 B) [1]
- **실행 메모리 (131K 컨텍스트):** 16GB MacBook Air에서 6.3GB RAM (Fermion-KV, 자체 측정) [1]
- **속도 (131MB 드래프트 헤드 포함 / 제외):** 102.1 tok/s / 44.4 tok/s (M5 MacBook Air, 자체 측정) [1]
- **9개 벤치마크 평균:** 86.97% 대 원본 88.01% (자체 측정) [1]
- **라이선스:** Fermion Community License 1.1 (Apache-2.0 아님) [2]
- **준거법:** 미국 델라웨어주 [2]

## 기반 모델과 파일 용량·실행 메모리 구분

뉴트리노-2는 처음부터 학습된 모델이 아니다. Thinking Machines Lab이 2026년 11월 20일 Apache-2.0 라이선스로 발표한 264억(26.4B) 매개변수 루프형 추론 모델 **Inkling-2-Mini**를 양자화·압축한 파생 모델이다 [6][7]. 페르미온 리서치는 2026년 12월 23일 `fermion-research` 실행 도구 및 `Fermion-KV` KV-캐시 압축 기술과 함께 이 모델을 공개했다 [1][4][5].

가중치 파일 크기는 플랫폼별로 다르며 실제 실행 메모리와 구분해야 한다 [1].

- **NVIDIA GPU용 파일**: 4,795,427,584바이트(**4.80GB**) [1]
- **Apple 실리콘용 파일**: 4,841,920,896바이트(**4.84GB**) [1]
- **압축 배율(개발사 주장)**: 16비트 원본(52.14GB) 대비 10.87배, 공식 Inkling-2-Mini 배포본(19.53GB) 대비 4.07배 작다 [1].
- **131K 컨텍스트 실행 메모리**: `Fermion-KV` 적용 시 16GB M5 MacBook Air에서 **6.3GB RAM**을 사용한다(파일 크기 4.80GB·4.84GB와는 다른 값이다) [1].
- **별도 드래프트 헤드**: 투기적 디코딩용 헤드는 별도 저장소(`FermionResearch/Neutrino-2-Draft`, **131MB**)로 제공된다 [1].

## 개발사 측정 속도 수치

공개된 뉴트리노-2 속도 수치는 모두 페르미온 리서치의 자체 측정값이며 독립적인 제삼자 재현 검증은 확인되지 않았다 [1][3]. 131MB 드래프트 헤드 포함 여부에 따라 속도가 크게 달라진다 [1].

| 하드웨어·설정 | 개발사 측정 속도 | 비고 |
| --- | --- | --- |
| 팬이 없는 16GB M5 MacBook Air (131MB 드래프트 헤드 **포함**) | 지속 102.1 tok/s | 순간 최대 150 tok/s, Fermion-KV 32K 기준 98.9 tok/s [1][3] |
| 팬이 없는 16GB M5 MacBook Air (드래프트 헤드 **제외**) | 44.4 tok/s | 모델 단독 속도 [1][3] |
| 단일 NVIDIA H100 (배치 288) | 2,073 tok/s | 서버 환경 자체 측정 [1][3] |

## 개발사 측정 벤치마크 정확도

페르미온 리서치는 9개 벤치마크(총 11,689문항, IFEval prompt-strict, 코드 실행 샌드박스 조건)에서 뉴트리노-2(4.80GB)와 공식 Inkling-2-Mini(19.53GB)를 비교했다 [1]. 평균 정확도는 **86.97% 대 88.01%**(98.8% 유지)이며, 가장 큰 하락은 과학 추론 벤치마크 **GPQA-Diamond**(**78.79% 대 85.61%**)에서 나타났다 [1][3]. 독립 검증은 확인되지 않았다.

| 벤치마크 (문항 수) | 뉴트리노-2 (4.80GB) | Inkling-2-Mini (19.53GB) | 유지율 (%) |
| --- | --- | --- | --- |
| MATH-500 (500) | 98.40% | 98.40% | 100.0% [1] |
| GSM8K (1,319) | 96.36% | 96.44% | 99.9% [1] |
| HumanEval+ (164) | 93.29% | 92.68% | 100.7% [1] |
| MGSM (11개 언어, 2,750) | 89.78% | 89.38% | 100.4% [1] |
| IFEval (prompt-strict, 541) | 89.65% | 92.98% | 96.4% [1] |
| MMLU-Pro (2,000) | 82.20% | 84.05% | 97.8% [1] |
| **GPQA-Diamond (396)** | **78.79%** | **85.61%** | **92.0%** [1] |
| BFCL (single-turn, 3,641) | 78.06% | 76.13% | 102.5% [1] |
| MBPP+ (378) | 76.19% | 76.46% | 99.6% [1] |
| **평균** | **86.97%** | **88.01%** | **98.8%** [1] |

## Fermion Community License 1.1 조건

원본 기반 모델 Inkling-2-Mini는 Apache-2.0 라이선스지만 [6], 뉴트리노-2 파생 가중치에는 별도의 **Fermion Community License 1.1**이 적용된다 [2]. 저장소 `LICENSE.md`의 주요 조항은 다음과 같다 [2].

- **무료 상업 이용 기준**: 직전 회계연도 총매출 **100만 달러 미만**이면서 누적 투자 유치금(지분·전환사채·SAFE 등 포함)도 **100만 달러 미만**인 조직만 가능하다 [2].
- **사전 등록 의무**: 조건을 충족하는 조직도 상업 이용 전 `fermionresearch.com/phonon/register`에 등록해야 한다 [2].
- **평가 이용**: 모든 조직이 최대 **30일**까지 평가 목적으로 사용할 수 있다. 기준을 넘는 조직은 별도 상업 라이선스가 필요하다 [2].
- **준거법**: 미국 델라웨어주(법률 충돌 규정 제외) [2].

## 업계 배경과 미확인 사항

뉴트리노-2는 노트북급 기기에서 추론 모델을 구동하려는 흐름 속에서 공개됐다. 연구기관 **Epoch AI**는 2026년 12월 22일 글에서 2024년 1월 이후 48GB MacBook에 들어가는 가장 성능 좋은 공개 가중치 모델이 최첨단 모델을 약 11개월 시차로 뒤따르고 있다고 분석했다 [8]. 이 글은 업계 배경 자료이며 뉴트리노-2를 직접 시험·검증한 자료는 아니다 [8].

확인되지 않은 사항으로는 페르미온 리서치의 실제 본사 소재지(라이선스 준거법이 미국 델라웨어주라는 점만 확인됨) [2], 제삼자의 독립 속도·벤치마크 검증 결과, 그리고 한국어 평가 결과(공개 메타데이터에 한국어 평가 항목 미포함)가 있다 [1].

## 자주 묻는 질문

### 뉴트리노-2는 처음부터 새로 학습한 모델인가요?

아닙니다. Thinking Machines Lab이 2026-11-20 Apache-2.0으로 공개한 26.4B 루프형 추론 모델 Inkling-2-Mini를 압축·양자화한 파생 모델입니다. [1][7]

### 속도 수치가 102.1 tok/s와 44.4 tok/s 두 가지인 이유는 무엇인가요?

둘 다 팬이 없는 16GB M5 MacBook Air에서 개발사가 자체 측정한 값입니다. 102.1 tok/s(최대 150 tok/s)는 별도 131MB 드래프트 헤드를 붙인 결과이고, 44.4 tok/s는 드래프트 헤드를 뺀 속도입니다. [1][3]

### 6.3GB는 모델 다운로드 파일 크기인가요?

아닙니다. 가중치 파일 크기는 4.80GB(NVIDIA)와 4.84GB(Apple 실리콘)이며, 6.3GB는 Fermion-KV를 써서 131K 컨텍스트를 실행할 때 드는 RAM 용량(개발사 측정)입니다. [1]

### 벤치마크 정확도는 원본과 얼마나 차이가 나나요?

페르미온 리서치 자체 측정 기준 9개 평균 86.97% 대 88.01%이며, GPQA-Diamond는 78.79% 대 85.61%(유지율 92.0%)로 가장 크게 떨어졌습니다. 독립 검증은 확인되지 않았습니다. [1][3]

### 상업적으로 무료 이용할 수 있는 조건은 무엇인가요?

Fermion Community License 1.1에 따라 최근 회계연도 매출과 누적 투자금이 모두 100만 달러 미만이고 사전 등록을 마친 조직만 무료 상업 이용이 가능합니다. 모든 조직은 최대 30일간 평가용으로 사용할 수 있습니다. [2]

## 인용 문장

- 뉴트리노-2는 2026-12-23 페르미온 리서치가 공개한 모델로, 처음부터 학습한 것이 아니라 Thinking Machines Lab의 26.4B 모델 Inkling-2-Mini를 압축한 파생본이다. [1][4][7]
- 가중치 파일 크기는 4.80GB(NVIDIA)·4.84GB(Apple 실리콘)이며, 131K 컨텍스트 실행 시 Fermion-KV 적용 RAM 사용량은 6.3GB다(개발사 측정). [1]
- 팬이 없는 16GB M5 MacBook Air 기준 개발사 측정 속도는 131MB 드래프트 헤드 포함 시 102.1 tok/s, 제외 시 44.4 tok/s다. [1][3]
- 개발사 자체 측정 9개 벤치마크 평균은 86.97% 대 원본 88.01%이고, GPQA-Diamond는 78.79% 대 85.61%다. [1][3]
- Fermion Community License 1.1상 무료 상업 이용은 매출·누적 투자금이 모두 100만 달러 미만이고 등록을 마친 조직에 한정되며, 모든 조직에 30일 평가가 허용된다. [2]
- Epoch AI의 2026-12-22 분석(노트북급 공개 모델이 최첨단 대비 약 11개월 시차)은 업계 배경 자료이며 뉴트리노-2를 검증한 글은 아니다. [8]

## 연표

- 2026-11-20: Thinking Machines Lab이 Apache-2.0 기반 26.4B 루프형 추론 모델 Inkling-2-Mini를 발표했다. [6][7]
- 2026-12-22: Epoch AI가 노트북급 공개 모델과 최첨단 모델 간 약 11개월 격차에 관한 배경 분석을 발표했다. [8]
- 2026-12-23: 페르미온 리서치가 Fermion Community License 1.1 조건으로 뉴트리노-2(4.80GB·4.84GB)를 공개했다. [1][2][4]

## 출처

1. FermionResearch/Neutrino-2 (모델 카드). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2 (확인일 2026-12-25; tier 3: official site)
2. LICENSE.md (Fermion Community License 1.1). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2/blob/main/LICENSE.md (확인일 2026-12-25; tier 3: official site)
3. Neutrino-2: Frontier 26B Reasoning in 4.8 GB. Fermion Research. https://www.fermionresearch.com/research/neutrino-2/ (확인일 2026-12-25; tier 3: official site)
4. Neutrino-2: 26.4B looped reasoning model in 4.80 GB. Fermion Research. 게시일 2026-12-23. https://www.fermionresearch.com/models/neutrino-2/ (확인일 2026-12-25; tier 3: official site)
5. Changelog | Fermion Research. Fermion Research. https://www.fermionresearch.com/changelog/ (확인일 2026-12-25; tier 3: official site)
6. thinkingmachines/Inkling-2-Mini (기반 모델 카드). Thinking Machines Lab (Hugging Face). https://huggingface.co/thinkingmachines/Inkling-2-Mini (확인일 2026-12-25; tier 3: official site)
7. Introducing Inkling 2 Mini. Thinking Machines Lab. 게시일 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (확인일 2026-12-25; tier 3: official site)
8. Laptop-sized open models match frontier 11 months later. Epoch AI. 게시일 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (확인일 2026-12-25; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "뉴트리노-2 (Neutrino-2)." 버전 3490f493, 2026-12-25. https://mimirwiki.com/ko/wiki/neutrino-2
---

Canonical page: [https://mimirwiki.com/ko/wiki/neutrino-2](https://mimirwiki.com/ko/wiki/neutrino-2)
