---
title: "Muse Glimmer 1.5"
subtitle: "Meta가 Apache 2.0으로 공개한 기기 내 실행용 30B 멀티모달 에이전트 모델"
canonical_url: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
language: ko
page_class: entity
revision_sha256: 7dcde1b54c17b79042bf14c19dbd1152e336cb4c88218b4c4d24db31bd0ff16d
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5.md
  txt: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5.txt
  json: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5.json
  jsonld: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/muse-glimmer-1-5
  ja: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
  zh: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
  es: https://mimirwiki.com/es/wiki/muse-glimmer-1-5
  de: https://mimirwiki.com/de/wiki/muse-glimmer-1-5
  fr: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
  pt: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
  ru: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
  it: https://mimirwiki.com/it/wiki/muse-glimmer-1-5
  hi: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
  ar: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
---

> Canonical page: [https://mimirwiki.com/ko/wiki/muse-glimmer-1-5](https://mimirwiki.com/ko/wiki/muse-glimmer-1-5)

# Muse Glimmer 1.5

> Meta는 Hugging Face와 dev.meta.ai에 BF16 전체 정밀도(59.6GB)와 양자화 인식 학습 기반 4비트 체크포인트(GGUF·NVFP4·INT4), ExecuTorch 내보내기, DFlash-2 투기적 디코딩 드래프터, 오픈소스 추론 엔진 muse-inference를 공개했다. 텍스트·이미지·영상 입력과 추론 강도 조절(low~xhigh)을 지원하며, 4비트 KV 캐시 양자화 시 32GB 메모리로 100만 토큰 문맥을 수용한다. 다만 다양한 개인용 기기에서의 실사용 속도와 메모리 점유율은 추가 독립 검증이 필요하다.

Muse Glimmer 1.5는 Meta가 2026년 12월 18일 Apache 2.0 라이선스로 공개한 300억 매개변수(30B) 밀집형 멀티모달 오픈웨이트 언어 모델로, 소비자용 하드웨어에서의 로컬 코딩과 다단계 에이전트 작업에 초점을 맞췄다.

**다른 이름:** Muse-Glimmer-1.5-30B, 메타 뮤즈 글리머 1.5

## 핵심 정보

- **공개일:** 2026년 12월 18일 [1]
- **구조·규모:** 30B 밀집형 멀티모달 (텍스트·이미지·영상) [1]
- **라이선스:** Apache 2.0 (오픈웨이트) [1]
- **문맥·메모리:** 4비트 KV 캐시 기준 100만 토큰 약 21.8~22.1 GiB [1]
- **지원 런타임:** muse-inference, llama.cpp, ExecuTorch, vLLM, SGLang [1]

## 기본 정보

- **개발사:** Meta [1]
- **공개일:** 2026년 12월 18일 [1]
- **매개변수:** 300억 개 (밀집형) [1]
- **입력 양식:** 텍스트, 이미지, 영상 [8]
- **라이선스:** Apache 2.0 [1]
- **배포 형식:** BF16, GGUF Q4_K, NVFP4, INT4, ExecuTorch [8]
- **보조 드래프터:** DFlash-2 (assistant 체크포인트) [8]

## 모델 설계와 공개 범위

2026년 12월 18일 공개된 Muse Glimmer 1.5는 Muse Glimmer 1.0과 같은 30B 밀집형 아키텍처를 유지하면서 코딩, 추론, 다단계 에이전트 성능을 대폭 끌어올렸다.[1][6] 텍스트·이미지·영상 입력을 네이티브로 처리하며 추론 강도를 `low`에서 `xhigh`까지 조절할 수 있고, 기존 1.0 코딩 스캐폴드 및 하네스와 호환된다.[1][8]

Meta는 가중치를 Apache 2.0으로 Hugging Face와 `dev.meta.ai`에 배포하고, PyTorch·ExecuTorch·Helion 기반 오픈소스 로컬 추론 엔진 `muse-inference`를 함께 공개했다.[1] 회사는 Meta Superintelligence Scaling Framework 기준에 따라 안전성 평가를 통과했다고 밝혔다.[1]

## 배포 포맷과 하드웨어 메모리 요구량

개발자가 런타임과 GPU에 맞춰 고를 수 있도록 Hugging Face 컬렉션에 8개 저장소가 공개됐다.[8]

| 체크포인트 | 형식 | 크기(모델 + DFlash-2) | 권장 용도 |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | GGUF (`Q4_K` + `mmproj`) | 17.4GB + 1.9GB | `llama.cpp`(Apple Silicon, CPU, AMD/Intel, 블랙웰 이전 GPU) [4][8] |
| `Muse-Glimmer-1.5-30B-NVFP4` | NVIDIA ModelOpt safetensors | 17.4GB + 1.9GB | 블랙웰+ GPU의 `SGLang` / `vLLM` [3][8] |
| `Muse-Glimmer-1.5-30B-INT4` | 패킹 INT4 safetensors | 16.0GB + 1.8GB | 엔진 개발자·커스텀 변환기용(일반 직접 로드 불가) [5][8] |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | ExecuTorch 내보내기 | 대상별 상이 | `muse-inference` 로컬 실행 [8] |
| `Muse-Glimmer-1.5-30B` | BF16 safetensors | 59.6GB + 5.5GB | 전체 정밀도 연구·파인튜닝 [2][8] |

Meta의 양자화 표에 따르면 가중치와 100만 토큰 4비트 KV 캐시 합계는 INT4 약 22.1 GiB(16개 벤치마크 평균 저하 2.0%), NVFP4 약 21.8 GiB(1.3% 저하)이며, 별도로 런타임 버퍼 약 2.5~3.5 GiB가 필요하다.[1] 32GB RAM 환경에서 100만 토큰 문맥이 들어가며, 24 GiB GPU에서는 512K 문맥(비전 인코더 CPU 오프로딩 시 1M)을 지원한다.[1]

## 공표된 벤치마크 성능

`xhigh` 추론 설정에서 Meta가 공개한 주요 점수는 다음과 같다.[1][6]

| 벤치마크 | Muse Glimmer 1.5 (`xhigh`) | Muse Glimmer 1.0 (`high`) | Qwen4-35B-A3B (`xhigh`) |
| --- | --- | --- | --- |
| DeepSWE v1.1 (코딩) | 74.1 | 4.4 | 63.0 |
| Terminal-Bench 4.1-AA | 34.9 | 0.5 | 21.2 |
| FrontierCode-AA 2.0 | 26.2 | 1.3 | 16.1 |
| AutomationBench-AA | 65.0 | 6.8 | 57.9 |
| Agents' Last Exam v1.1 | 39.7 | 13.2 | 28.9 |
| AA-Briefcase v1.1 (Elo) | 1,547 | 480 | 1,485 |
| OSWorld v2.1 (멀티모달) | 32.1 | 1.9 | 17.2 |
| VideoMME v2 | 66.0 | 52.3 | 62.8 |

Meta 평가 방법론 문서는 타사 모델을 공통 설정으로 측정해 각 제공사 최적화 성능과 다를 수 있다고 명시한다.[7] Artificial Analysis 종합 지수는 Meta 블로그가 v5.0.2 기준 34점(출력 8,865만 토큰)을, TestingCatalog는 v5.1 기준 31점을 인용했다.[1][6]

## 처리량 수치와 미확인 사항

Meta는 RTX 5090(NVFP4·INT4), A100, AMD MI300X, Apple M5 Max 처리량 그래프를 공개했으며, RTX 5090(NVFP4)에서 입력 128토큰 기준 디코드 258.6 tok/s, 입력 2K 기준 프리필 12.9K tok/s를 제시했다.[1] 다만 `GETTING_STARTED.md`는 업스트림 추론 엔진의 공식 지원 PR이 아직 반영 중이어서 최적 속도를 아직 기대하면 안 된다고 안내한다.[8]

다양한 개인용 노트북, 구형 GPU, CPU 환경에서의 실제 속도와 메모리 사용량, 장기 에이전트 작업의 안정성은 추가 독립 검증이 필요하다.

## 자주 묻는 질문

### Muse Glimmer 1.5의 라이선스는 무엇인가요?

Meta가 Apache 2.0 오픈웨이트 라이선스로 공개했습니다. [1][6]

### 일반 사용자는 어떤 Hugging Face 체크포인트를 써야 하나요?

Apple Silicon·CPU·AMD/Intel·블랙웰 이전 GPU의 llama.cpp 환경에는 GGUF(17.4GB + 드래프터 1.9GB)가, NVIDIA 블랙웰+ GPU의 SGLang/vLLM에는 NVFP4가 권장됩니다. INT4는 엔진 개발자·커스텀 변환기용입니다. [3][4][5][8]

### 100만 토큰 문맥에는 메모리가 얼마나 필요한가요?

4비트 KV 캐시 양자화 시 가중치+캐시 기준 NVFP4 약 21.8 GiB, INT4 약 22.1 GiB(런타임 버퍼 2.5~3.5 GiB 별도)가 필요하며 32GB RAM이면 1M 문맥이 가능합니다. [1]

### 외부 실사용 벤치마크가 이미 검증됐나요?

공개 당일 출처 기준으로는 Meta 자체 발표와 초기 엔진 PR 단계 안내만 확인됐으며, 다양한 개인용 하드웨어의 실사용 속도는 추가 검증이 필요합니다. [8]

## 인용 문장

- Meta는 2026년 12월 18일 텍스트·이미지·영상 입력을 지원하는 30B 밀집형 모델 Muse Glimmer 1.5를 Apache 2.0으로 공개했다. [1][8]
- 배포 파일은 BF16(59.6GB), GGUF Q4_K(17.4GB), NVFP4(17.4GB), 패킹 INT4(16.0GB), ExecuTorch 및 DFlash-2 드래프터로 구성된다. [2][3][4][5][8]
- 4비트 KV 캐시 기준 가중치와 100만 토큰 캐시 크기는 NVFP4 약 21.8 GiB, INT4 약 22.1 GiB(런타임 버퍼 별도)다. [1]
- xhigh 추론 설정에서 Meta가 보고한 점수는 DeepSWE v1.1 74.1, Terminal-Bench 4.1-AA 34.9, AutomationBench-AA 65.0이다. [1]
- Meta 평가 방법론은 타사 모델을 공통 설정으로 평가해 제공사 최적화 성능과 다를 수 있다고 밝힌다. [7]
- GETTING_STARTED.md는 업스트림 엔진 지원 PR이 아직 반영 중이라 당장 최적 속도를 기대하면 안 된다고 안내한다. [8]

## 연표

- 2026-12-04: Meta가 비교 표에 인용한 Artificial Analysis Intelligence Index v5.0.2 수치 기준일. [7]
- 2026-12-18: Meta가 Muse Glimmer 1.5 가중치, DFlash-2 드래프터, muse-inference를 Apache 2.0으로 공개. [1][2][8]

## 출처

1. Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models. Meta AI Research. 게시일 2026-12-18. https://research.meta.ai/blog/muse-glimmer-1-5 (확인일 2026-12-19; tier 3: official site)
2. meta-models/Muse-Glimmer-1.5-30B. Hugging Face (Meta). 게시일 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (확인일 2026-12-19; tier 3: official site)
3. meta-models/Muse-Glimmer-1.5-30B-NVFP4. Hugging Face (Meta). 게시일 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 (확인일 2026-12-19; tier 3: official site)
4. meta-models/Muse-Glimmer-1.5-30B-GGUF. Hugging Face (Meta). 게시일 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF (확인일 2026-12-19; tier 3: official site)
5. meta-models/Muse-Glimmer-1.5-30B-INT4. Hugging Face (Meta). 게시일 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 (확인일 2026-12-19; tier 3: official site)
6. Meta releases Muse Glimmer 1.5 for local coding and ai agents. TestingCatalog. 게시일 2026-12-18. https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ (확인일 2026-12-19; tier 2: academic or news)
7. Muse Glimmer 1.5 Evaluation Methodology. Meta AI Research. https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (확인일 2026-12-19; tier 3: official site)
8. Running Muse Glimmer 1.5: Getting Started. Hugging Face (Meta). 게시일 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md (확인일 2026-12-19; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "Muse Glimmer 1.5." 버전 7dcde1b5, 2026-12-19. https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
---

Canonical page: [https://mimirwiki.com/ko/wiki/muse-glimmer-1-5](https://mimirwiki.com/ko/wiki/muse-glimmer-1-5)
