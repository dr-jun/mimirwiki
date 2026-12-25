---
title: "인텔렉트-4 (INTELLECT-4)"
subtitle: "프라임 인텔렉트가 MIT 라이선스로 공개한 284B(활성 13B) 재귀형 언어모델(RLM)"
canonical_url: https://mimirwiki.com/ko/wiki/intellect-4
language: ko
page_class: entity
revision_sha256: 776204aa50e13a08d8a8e10c594009fe87aad40179c0db96ffdd4dcf2b91f844
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/intellect-4.md
  txt: https://mimirwiki.com/ko/wiki/intellect-4.txt
  json: https://mimirwiki.com/ko/wiki/intellect-4.json
  jsonld: https://mimirwiki.com/ko/wiki/intellect-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/intellect-4
  ja: https://mimirwiki.com/ja/wiki/intellect-4
  zh: https://mimirwiki.com/zh/wiki/intellect-4
  es: https://mimirwiki.com/es/wiki/intellect-4
  de: https://mimirwiki.com/de/wiki/intellect-4
  fr: https://mimirwiki.com/fr/wiki/intellect-4
  pt: https://mimirwiki.com/pt/wiki/intellect-4
  ru: https://mimirwiki.com/ru/wiki/intellect-4
  it: https://mimirwiki.com/it/wiki/intellect-4
  hi: https://mimirwiki.com/hi/wiki/intellect-4
  ar: https://mimirwiki.com/ar/wiki/intellect-4
---

> Canonical page: [https://mimirwiki.com/ko/wiki/intellect-4](https://mimirwiki.com/ko/wiki/intellect-4)

# 인텔렉트-4 (INTELLECT-4)

> 인텔렉트-4(INTELLECT-4)는 2026년 12월 18일 프라임 인텔렉트가 MIT 라이선스로 공개한 텍스트 전용 284B(활성 13B) MoE 모델로, 100만 토큰 문맥 길이, MXFP8 가중치, 추론 강도 3단계(low·high·max)를 제공한다. 프라임 인텔렉트가 모델마다 다른 실행 도구를 써서 발표한 14개 평가표에서는 전체 평균 54.3%와 7개 항목 1위(동률 1개 포함)를 기록했으나, 코딩 평균은 43.2%로 Inkling 2 Small(45.8%)과 GLM-5.3 Flash(45.0%)보다 낮다.

인텔렉트-4(INTELLECT-4, 저장소명 `PrimeIntellect/INTELLECT-4`)는 프라임 인텔렉트(Prime Intellect)가 2026년 12월 18일 MIT 라이선스로 공개한 총 2,840억 개(토큰당 활성 130억 개) 매개변수 규모의 전문가 혼합(Mixture-of-Experts, MoE) 재귀형 언어모델(Recursive Language Model, RLM)이다. 기반 모델인 `DeepSeek-V4-Flash-Base`를 자체 플랫폼 `Model Factory`에서 사후학습했으며, 100만 토큰 문맥 길이와 텍스트 전용 입력, MXFP8 정밀도를 지원하고 지속 실행되는 파이썬 커널에서 코드 작성·도구 호출·문맥 압축·하위 에이전트 위임을 수행하는 `Prime Agent` 하네스와 함께 설계됐다. 기술 보고서(`arXiv:2612.35428`)는 2026년 12월 21일 제출(v1)된 뒤 12월 22일 개정(v2)됐다.

**다른 이름:** INTELLECT-4, PrimeIntellect/INTELLECT-4, arXiv:2612.35428

## 핵심 정보

- **공개일 / 보고서일:** 모델 공개 2026-12-18; arXiv:2612.35428 v1 2026-12-21, v2 2026-12-22 [3]
- **구조 / 규모:** 전체 284B, 활성 13B MoE; 100만 토큰; 텍스트 전용; MXFP8 [2]
- **기반 모델 / 라이선스:** DeepSeek-V4-Flash-Base; MIT 라이선스 [2]
- **강화학습 규모:** B200 GPU 456개, 9.5일간 1,130단계(롤아웃 500만 건 초과) [1]
- **전체 / 코딩 평균:** 전체 54.3%(14개 중 7개 1위·동률 1개), 코딩 43.2%(자체 발표·혼합 하네스) (기준 2026-12-18) [1]

## 기본 정보

- **개발사:** 프라임 인텔렉트 (Prime Intellect) [1]
- **모델 공개일:** 2026-12-18 [1]
- **기술 보고서:** arXiv:2612.35428 (v1 2026-12-21, v2 2026-12-22, 53쪽) [3]
- **아키텍처:** 전문가 혼합 MoE (DeepSeek-V4-Flash) [2]
- **매개변수:** 전체 284B / 토큰당 활성 13B [2]
- **기반 모델:** deepseek-ai/DeepSeek-V4-Flash-Base [8]
- **문맥 길이 / 입력:** 100만 토큰(1M) / 텍스트 전용 [2]
- **정밀도 / 가중치:** MXFP8 (별도 BF16 저장소 링크 제공) [2]
- **추론 강도:** low, high, max (기본값: max) [2]
- **라이선스:** MIT [2]
- **vLLM 실행:** vLLM 0.37.0 지원 예정 (이전에는 nightly 빌드 필요) (기준 2026-12-25) [2]

## 인텔렉트-4 개요, 주요 날짜 및 사양

프라임 인텔렉트(Prime Intellect)는 2026년 12월 18일 공식 블로그와 허깅페이스(`PrimeIntellect/INTELLECT-4`)에 인텔렉트-4(INTELLECT-4) 가중치를 공개했고, 53쪽 분량의 기술 보고서 `INTELLECT-4: Technical Report`(`arXiv:2612.35428`)를 2026년 12월 21일 제출(v1)한 뒤 12월 22일 개정(v2)했다.[1][2][3] 기반 모델은 2026년 4월 22일 허깅페이스에 등록된 `deepseek-ai/DeepSeek-V4-Flash-Base`이며, 비교 대상인 `DeepSeek-V4-Flash-0731`도 같은 기반 모델을 사후학습한 별개의 모델이다.[2][8]

공식 모델 카드에 따르면 인텔렉트-4는 전체 2,840억 개, 토큰당 활성 130억 개 매개변수를 갖는 전문가 혼합(MoE) 구조로, 최대 100만(1M) 토큰 문맥 길이와 텍스트 전용 입력을 지원하며 MIT 라이선스로 배포된다.[2] 기본 배포 형식은 MXFP8(별도 BF16 저장소 `PrimeIntellect/INTELLECT-4-BF16` 링크 병기)이고 추론 강도는 `low`, `high`, `max`(기본값 `max`) 3단계다.[2] Jinja 채팅 템플릿을 쓰지 않고 전용 `renderers` 라이브러리로 프롬프트를 구성하며 추론 결과와 도구 호출을 파싱한다.[2]

## 학습 과정과 재귀형 언어모델(RLM) 설계

인텔렉트-4는 `Prime Agent` 하네스(실행 도구)와 공동 설계된 재귀형 언어모델(RLM)로 학습됐다.[1][2] 단순 텍스트 대화로 도구를 호출하는 대신 지속적으로 유지되는 파이썬 REPL 커널 안에서 문맥을 변수처럼 다루고, 코드로 도구를 호출하며, 문맥 한도를 넘겨 작업을 이어가기 위해 스스로 문맥을 압축하고 하위 에이전트에게 세부 작업을 위임한다.[1][2][6]

프라임 인텔렉트에 따르면 데이터 생성, 지도미세조정(SFT), 비동기 강화학습(RL), 평가가 모두 자체 `Model Factory` 스택에서 수행됐다.[1] `Data Factory` 파이프라인이 소프트웨어 공학·터미널 작업·기업 지식 노동·과학 분야에서 SFT 시퀀스 520만 건과 RL 과제 약 2만 1,400건을 만들었다.[1] 비동기 강화학습은 NVIDIA B200 GPU 456개에서 9.5일 동안 1,130단계 진행됐으며, 단일 롤아웃이 최대 48시간까지 이어지는 환경에서 총 500만 건이 넘는 롤아웃과 동시 실행 2만 건 초과, 최고 시점 6만 개 이상의 격리 `Prime Sandboxes` 마이크로VM을 운용했다.[1][3] 추론 강도 3단계는 단일 강화학습에서 함께 훈련됐고, 학습 중 `DeepSWE` 평가에서 `max` 강도는 38.0%에서 56.6%(마지막 5개 체크포인트 평균)로 상승했으며 `low` 강도는 토큰을 33% 덜 쓰면서 초기 `max` 점수를 넘어섰다.[1]

## 14개 평가 결과와 해석 시 주의점

아래 수치는 모두 프라임 인텔렉트가 2026년 12월 18일 블로그·모델 카드·기술 보고서에 직접 발표한 자체 평가표다.[1][2][3] 모든 모델을 같은 실행 도구로 잰 것이 아니라 인텔렉트-4는 `Prime Agent`, GLM-5.3 Flash는 `Claude Code`, DeepSeek-V4-Flash-0731은 `DeepSeek Harness`, Inkling 2와 Beam 1.0은 `Pi`로 실행했으며 각 칸에는 모델·벤치마크 저자의 공개 점수와 자체 측정 점수 중 더 높은 값을 실었다.[1][2]

| 평가 항목 | INTELLECT-4 (13B/284B) | GLM-5.3 Flash (18B/320B) | DS-V4-Flash-0731 (13B/284B) | Inkling 2 Small (17B/594B) | Inkling 2 Mini (3.4B/26.4B) | Beam 1.0 (23.4B/501B) |
| --- | --- | --- | --- | --- | --- | --- |
| DeepSWE 1.1 | 58.0 | 63.7 | 54.4 | **72.1** | 48.2 | 44.4 |
| SWE-sweep | **2.35** | 0.76 | 0.47 | 2.24 | 0.54 | 0.47 |
| ProgramBench (alm. res.) | **16.5** | 16.0 | 6.5 | 14.5 | 1.0 | 2.0 |
| Terminal-Bench 2.1 | 81.0 | **84.3** | 82.7 | 81.3 | 71.6 | 80.2 |
| AutomationBench v1.0.6 | **74.5** | 70.0 | 65.3 | 64.1 | 60.0 | 64.9 |
| PI-AutomationBench | **89.5** | 87.6 | 86.9 | 85.8 | 83.9 | 82.8 |
| EnterpriseOps-Gym | 45.0 | 39.9 | 42.7 | **46.8** | 42.0 | 43.3 |
| APEX-Agents 1.1 (pass@1) | **64.3** | 52.8 | 55.3 | 56.2 | 51.9 | 48.8 |
| GDP.pdf 1.0 | 16.3 | 15.4 | 11.0 | **25.2** | 10.5 | 11.6 |
| PI-OfficeQA v2 | **76.3** | 73.1 | 70.8 | **76.3** | 49.0 | 58.7 |
| HLE-Diamond (text only) | **68.3** | 42.9 | 63.9 | 64.3 | 42.9 | 40.3 |
| RuneScapeBench (30m log-skill) | 5.19 | 3.83 | 4.20 | 5.01 | 3.93 | **5.26** |
| FutureSim (Brier Skill) | 0.117 | 0.111 | 0.074 | **0.126** | 0.024 | 0.111 |
| GameDevBench | 58.1 | **60.4** | 44.7 | 58.9 | 33.9 | 45.9 |

전체 평균은 인텔렉트-4가 54.3%로 Inkling 2 Small(54.0%), GLM-5.3 Flash(49.3%), DeepSeek-V4-Flash-0731(48.0%), Beam 1.0(45.3%), Inkling 2 Mini(40.9%)보다 높고, 14개 항목 중 7개(단독 1위 6개, `PI-OfficeQA v2`에서 Inkling 2 Small과 76.3 동률 1개)에서 1위, 같은 기반 모델 `DeepSeek-V4-Flash-0731` 대비 13개 항목 우위를 기록했다.[1][2][3] 다만 같은 발표의 영역별 평균에서 **코딩 평균은 43.2%**로 `Inkling 2 Small`(45.8%)과 `GLM-5.3 Flash`(45.0%)보다 낮으며, 지식 노동 평균은 62.0%로 `Inkling 2 Small`(59.8%)을 앞선다.[1] 모델 카드 각주에 따르면 `PI-AutomationBench`와 `PI-OfficeQA v2`는 프라임 인텔렉트가 과제 명세를 수정해 검수한 변형판이며, 텍스트 전용인 인텔렉트-4는 `GDP.pdf`에서 `LiteParse`로 추출한 텍스트를 읽었다.[2] 독립 분석가 P.K. Sharma는 2026년 12월 19일 글에서 반올림 전 전체 평균 격차가 0.35점이라 어느 한 행이 4.9점만 움직여도 선두가 바뀔 수 있으며 당시 Artificial Analysis와 Vals Index 목록에 인텔렉트-4가 올라 있지 않았다고 짚었다.[7]

## 함께 공개된 오픈소스 스택과 vLLM 실행 조건

프라임 인텔렉트는 모델 가중치와 함께 오픈소스 프로젝트 5종(`prime-rl`, `verifiers`, `prime-agent`, `nano-rlm`, `renderers`)을 모델 카드에 정리했다.[2] `prime-rl`(Apache 2.0)은 FSDP2·vLLM 기반의 대규모 비동기 강화학습·SFT 프레임워크로 EP·CP와 FP8·MXFP8·NVFP4 학습 및 `intellect-4` 레시피를 제공한다.[4] `verifiers`는 강화학습 환경·평가 라이브러리로 `prime-rl` 및 Environments Hub와 연동된다.[5] `prime-agent`(MIT 라이선스)는 지속 실행 파이썬 REPL, `rlm.spawn(...)` 하위 에이전트, 데몬 기반 세션 유지, `/refine` 보조 상태 개선, `/goal`, `/autonomous` 모드를 제공하지만, 문서에서 워커·커널 분리가 보안 샌드박스는 아니므로 신뢰할 수 있는 환경에서만 쓰라고 경고한다.[6]

직접 서버에 올릴 때는 `vLLM`에서 `--tokenizer-mode intellect4`, `--reasoning-parser intellect4`, `--tool-call-parser intellect4`, `--enable-auto-tool-choice` 옵션이 필수이며, 공식 예시는 텐서 병렬화 4(`--tensor-parallel-size 4`)와 FP8 KV 캐시를 사용한다.[2] 관련 지원은 `vLLM` `main` 브랜치에 반영됐고 **vLLM 0.37.0 정식 버전에 포함될 예정**이어서, 그 전에는 `nightly` 빌드를 설치해야 한다.[2] 권장 샘플링 값은 `temperature 1.0`, `top-p 0.95`이며, 블로그 안내 기준 Prime Inference와 OpenRouter에서도 호출할 수 있다.[1][2]

## 미확인 사항 및 범위

2026년 12월 25일 기준 인텔렉트-4의 14개 평가 수치를 독립 제3자가 동일 조건으로 재현한 결과, 한국어 성능 수치, SFT 연산 비용과 총 학습 금액은 인용된 공개 자료에서 확인되지 않았다.[1][2][3] 공식 모델 카드에는 영어 외 지원 언어 목록 확인 메모가 남아 있으며, `Data Factory`가 만든 SFT 520만 건과 RL 과제 약 2만 1,400건 자체는 공개됐다고 명시되어 있지 않다.[1][2] 모든 비교 모델을 단일 하네스(`Prime Agent` 등)에 고정해 14개 항목 전체를 다시 평가했을 때의 순위도 공개 표에는 실려 있지 않다.[1][2][3]

## 자주 묻는 질문

### 인텔렉트-4(INTELLECT-4)는 무엇이고 언제 공개됐나요?

프라임 인텔렉트가 2026년 12월 18일 MIT 라이선스로 공개한 284B(활성 13B) 규모의 재귀형 언어모델(RLM)입니다. 기술 보고서(arXiv:2612.35428)는 12월 21일에 제출됐고 12월 22일에 v2로 개정됐습니다. [1][2][3]

### 인텔렉트-4의 매개변수 크기, 문맥 길이, 기반 모델은 무엇인가요?

전체 2,840억 개(토큰당 활성 130억 개) MoE 구조, 100만 토큰 문맥 길이, 텍스트 전용 입력, MXFP8 정밀도(별도 BF16 링크 제공), 추론 강도 3단계(low·high·max)를 지원합니다. 기반 모델은 deepseek-ai/DeepSeek-V4-Flash-Base입니다. [2][8]

### 인텔렉트-4가 코딩에서도 Inkling 2 Small이나 GLM-5.3 Flash보다 우수한가요?

아닙니다. 프라임 인텔렉트 자체 14개 평가표(모델별 다른 실행 도구 사용)에서 전체 평균은 54.3%로 1위(7개 항목 1위, 동률 1개 포함)지만, 코딩 평균은 43.2%로 Inkling 2 Small(45.8%)과 GLM-5.3 Flash(45.0%)보다 낮습니다. 독립 재현 결과도 아직 확인되지 않았습니다. [1][2][7]

### vLLM으로 인텔렉트-4를 직접 실행하려면 어떻게 해야 하나요?

intellect4 토크나이저 모드, 추론 파서, 도구 호출 파서 옵션을 켜야 하며 정식 지원은 vLLM 0.37.0부터 예정돼 있어 그 전에는 nightly 빌드를 설치해야 합니다. 모델 카드 예시는 텐서 병렬화 4, FP8 KV 캐시, temperature 1.0, top-p 0.95를 안내합니다. [2]

### 인텔렉트-4와 함께 공개된 오픈소스 도구는 무엇인가요?

prime-rl(Apache 2.0 비동기 RL·SFT 프레임워크), verifiers(RL 환경·평가 라이브러리), prime-agent(MIT RLM 하네스), nano-rlm, renderers 5종이 안내되어 있습니다. 학습에 쓴 SFT·RL 데이터셋 공개 여부는 명시되어 있지 않습니다. [1][2][4][5][6]

### 인텔렉트-4의 강화학습은 얼마나 진행됐나요?

B200 GPU 456개에서 9.5일간 1,130단계의 비동기 강화학습을 수행했습니다. 약 2만 1,400개 과제로 500만 건이 넘는 롤아웃을 생성했고, 최고 시점 기준 6만 개 이상의 격리 마이크로VM이 동시에 실행됐습니다. [1][3]

## 인용 문장

- 프라임 인텔렉트는 2026년 12월 18일 인텔렉트-4(INTELLECT-4)를 MIT 라이선스로 공개했고, 기술 보고서 arXiv:2612.35428은 12월 21일 제출(v1)·12월 22일 개정(v2)됐다. [1][2][3]
- 인텔렉트-4는 DeepSeek-V4-Flash-Base를 기반으로 사후학습한 텍스트 전용 284B(활성 13B) MoE 모델로, 100만 토큰 문맥 길이·MXFP8 가중치·low/high/max 추론 강도 3단계를 제공한다. [2][8]
- 인텔렉트-4의 비동기 강화학습은 NVIDIA B200 GPU 456개에서 9.5일간 1,130단계 진행됐고 500만 건 이상의 롤아웃을 생성했다. [1][3]
- 프라임 인텔렉트가 모델별 다른 실행 도구를 써 발표한 14개 평가표에서 인텔렉트-4는 전체 평균 54.3%(7개 항목 1위, PI-OfficeQA v2 76.3 동률 포함)와 지식 노동 평균 62.0%를 기록했다. [1][2][3]
- 같은 프라임 인텔렉트 평가표에서 인텔렉트-4의 코딩 평균은 43.2%로 Inkling 2 Small(45.8%)과 GLM-5.3 Flash(45.0%)보다 낮다. [1]
- vLLM으로 인텔렉트-4를 구동하려면 intellect4 토크나이저·추론·도구 호출 파서가 필요하며, vLLM 0.37.0 지원 예정 이전에는 nightly 빌드를 써야 한다. [2]

## 연표

- 2026-04-22: deepseek-ai가 허깅페이스에 기반 모델 DeepSeek-V4-Flash-Base를 공개. [8]
- 2026-12-18: 프라임 인텔렉트가 인텔렉트-4 가중치(MIT 라이선스)와 공식 블로그 발표문을 공개. [1][2]
- 2026-12-21: 기술 보고서 INTELLECT-4: Technical Report(arXiv:2612.35428 v1) 제출. [3]
- 2026-12-22: 기술 보고서 개정판(arXiv:2612.35428v2) 게시. [3]

## 출처

1. INTELLECT-4. Prime Intellect. 게시일 2026-12-18. https://www.primeintellect.ai/blog/intellect-4 (확인일 2026-12-25; tier 3: official site)
2. PrimeIntellect/INTELLECT-4 · Hugging Face. Prime Intellect (Hugging Face). 게시일 2026-12-18. https://huggingface.co/PrimeIntellect/INTELLECT-4 (확인일 2026-12-25; tier 3: official site)
3. [2612.35428] INTELLECT-4: Technical Report. arXiv. 게시일 2026-12-21. https://arxiv.org/abs/2612.35428 (확인일 2026-12-25; tier 2: academic or news)
4. GitHub - PrimeIntellect-ai/prime-rl: Agentic RL Training at Scale. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-rl (확인일 2026-12-25; tier 3: official site)
5. GitHub - PrimeIntellect-ai/verifiers: Our library for RL environments and evaluations. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/verifiers (확인일 2026-12-25; tier 3: official site)
6. GitHub - PrimeIntellect-ai/prime-agent: A self-improving RLM agent for general and long-running work. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-agent (확인일 2026-12-25; tier 3: official site)
7. Prime Intellect: INTELLECT-4 leads 7 of 14 rows of its own table | P.K. Sharma. P.K. Sharma. 게시일 2026-12-19. https://www.pk-sharma.com/briefing/prime-intellect-says-intellect-4-284b-open-model-leads-7-of-14-rows-of-its-own-table-one-a-tie (확인일 2026-12-25; tier 2: academic or news)
8. deepseek-ai/DeepSeek-V4-Flash-Base · Hugging Face. DeepSeek (Hugging Face). 게시일 2026-04-22. https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Base (확인일 2026-12-25; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "인텔렉트-4 (INTELLECT-4)." 버전 776204aa, 2026-12-25. https://mimirwiki.com/ko/wiki/intellect-4
---

Canonical page: [https://mimirwiki.com/ko/wiki/intellect-4](https://mimirwiki.com/ko/wiki/intellect-4)
