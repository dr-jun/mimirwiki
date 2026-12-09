---
title: "Qwen4-35B-A3B"
subtitle: "알리바바 Qwen 팀의 오픈웨이트 멀티모달 하이브리드 어텐션 MoE 모델"
canonical_url: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
language: ko
page_class: entity
revision_sha256: 5d8b0f0258c4300f5108972cd93614af3210918c89c79fc61112fd52a9cf7f80
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b.md
  txt: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b.txt
  json: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b.json
  jsonld: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen4-35b-a3b
  ja: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
  zh: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
  es: https://mimirwiki.com/es/wiki/qwen4-35b-a3b
  de: https://mimirwiki.com/de/wiki/qwen4-35b-a3b
  fr: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
  pt: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
  ru: https://mimirwiki.com/ru/wiki/qwen4-35b-a3b
  it: https://mimirwiki.com/it/wiki/qwen4-35b-a3b
  hi: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b
  ar: https://mimirwiki.com/ar/wiki/qwen4-35b-a3b
---

> Canonical page: [https://mimirwiki.com/ko/wiki/qwen4-35b-a3b](https://mimirwiki.com/ko/wiki/qwen4-35b-a3b)

# Qwen4-35B-A3B

> Hugging Face, GitHub, QwenCloud에 공개된 Qwen4-35B-A3B는 텍스트·이미지·영상 입력과 100만 토큰 네이티브 컨텍스트를 지원한다. 40개 레이어는 Gated DeltaNet 30층과 Qwen Sparse Attention 10층, 256개 라우팅 전문가(토큰당 8개 활성) 및 1개 공유 전문가로 구성된다. 이후 ISTA-DASLab의 16 GB GPU용 GGUF 양자화와 Atomic Chat 개발팀의 아이폰 16 Pro 플래시 오프로드 로컬 실행 시연(개발팀 주장) 등 온디바이스 활용 사례가 이어졌다.

Qwen4-35B-A3B는 알리바바 Qwen 팀이 2026년 12월 4일 Apache 2.0 라이선스로 공개한 오픈웨이트 네이티브 멀티모달 전문가 혼합(Mixture of Experts, MoE) 모델이다.

**다른 이름:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, 큐원4-35B-A3B

## 핵심 정보

- **개발사:** 알리바바 Qwen 팀 [1]
- **공개일:** 2026-12-04 [2]
- **라이선스:** Apache 2.0 [2]
- **컨텍스트 길이:** 1,000,000 토큰 (네이티브) [2]
- **API 요금:** 100만 토큰당 입력 $0.06 / 출력 $0.36 (기준 2026-12-08) [5]

## 기본 정보

- **개발사:** 알리바바 Qwen 팀 [1]
- **최초 공개:** 2026-12-04 [2]
- **아키텍처:** Gated DeltaNet + Qwen Sparse Attention MoE [4]
- **파라미터 (공식):** 본체 ~35B(활성 ~3B) + 20B n-gram + 2B MTP [2]
- **전문가 구성:** 라우팅 256개(활성 8개) + 공유 1개 [2]
- **입출력 모달리티:** 텍스트·이미지·영상 입력 / 텍스트 출력 [2]
- **라이선스:** Apache 2.0 [3]
- **온디바이스 사례:** ISTA-DASLab 16 GB GPU GGUF, Atomic Chat iPhone 시연 [7]

## Qwen4-35B-A3B 개요 및 공개

알리바바 Qwen 팀은 2026년 12월 4일 Qwen4-35B-A3B를 공개하며 Hugging Face에 기본 가중치와 FP8 체크포인트를 올리고 `QwenLM/Qwen4` GitHub 저장소와 QwenCloud 관리형 API를 함께 선보였다.[1][2][3][6] Apache 2.0 라이선스로 배포되는 Qwen4-35B-A3B는 텍스트, 이미지, 영상 입력을 통합 처리해 텍스트를 출력하는 네이티브 멀티모달 기반 모델이며 일반 응답과 사고(thinking) 모드를 지원한다.[2][5]

## Qwen4-35B-A3B 아키텍처 및 파라미터 집계 차이

Qwen4-35B-A3B는 총 40개 레이어를 3:1 비율로 배치해 30개의 Gated DeltaNet 선형 어텐션 레이어와 10개의 Qwen Sparse Attention(QSA) 레이어로 100만 토큰 네이티브 컨텍스트를 구현했다.[1][2][4] 각 MoE 블록은 256개 라우팅 전문가 중 토큰당 8개를 활성화하고 1개의 공유 전문가를 함께 사용한다.[2]

파라미터 수 표기는 집계 범위에 따라 차이가 있다. 공식 모델 카드와 QwenCloud는 본체 약 350억(활성 약 30억)에 더해 200억 n-gram 임베딩과 20억 다중 토큰 예측(MTP) 파라미터를 구분해 표기하지만, Hugging Face 기술 블로그는 약 205억 레이어별 임베딩(PLE)을 합산해 활성 약 38억, 총 약 560억 파라미터로 집계한다.[2][4][5]

## Qwen4-35B-A3B 배포 환경 및 API 요금

자체 호스팅 환경에서는 Hugging Face의 기본 가중치와 공식 `Qwen4-35B-A3B-FP8` 체크포인트를 vLLM 및 SGLang 등으로 구동할 수 있다.[2][3] 2026년 12월 8일 기준 QwenCloud 관리형 API는 최대 입력 991,000 토큰, 일반 출력 128,000 토큰, 사고 모드 출력 256,000 토큰을 지원하며 100만 토큰당 입력 0.06달러, 출력 0.36달러, 캐시 입력 0.003달러로 공시되어 있다.[5][6]

## Qwen4-35B-A3B 커뮤니티 양자화 및 온디바이스 시연

2026년 12월 6일 ISTA-DASLab은 GSQ-RCO 기법을 적용한 저비트 GGUF 양자화 모델(`IQ2_S`, `Q2_K_XL`, `IQ3_XXS`, `IQ3_S`)을 공개했다.[7] `IQ3_XXS` 구성은 GPU 상주 가중치를 14.03 GB로 줄이고 토큰 및 n-gram 임베딩을 시스템 RAM에 배치해 소비자용 16 GB GPU에서 실행할 수 있으며, 모델 카드에는 5개 과제 평균 회복률 100.2%가 기재되어 있으나 독립 재현 검증은 미확인 상태이다.[7]

이와 별도로 2026년 12월 6일 18시 41분 UTC(한국 시각 12월 7일 03시 41분) 로컬 AI 앱 Atomic Chat 개발팀은 공식 X 게시물을 통해 아이폰 16 Pro에서 Qwen4-35B-A3B를 로컬 실행했다고 시연했다.[8][9] 개발팀 설명에 따르면 모델을 24 GB 크기의 2비트 GGUF로 양자화해 원본 대비 80% 정확도를 유지했고, 전문가 가중치와 12 GB Engram 테이블을 플래시 저장장치로 오프로드해 8 GB RAM 환경에 맞췄다.[8] Atomic Chat 시연용 파일이 ISTA-DASLab의 별도 GGUF 배포본과 동일하다는 근거는 없으며, 2026년 12월 8일 기준 시연 파일의 공개 다운로드 여부, 개발팀이 주장한 80% 정확도의 평가 기준과 재현성, 토큰 처리 속도, 발열·배터리 소비 및 타 기기 호환성은 독립적으로 확인되지 않았다.[7][8]

## 자주 묻는 질문

### Qwen4-35B-A3B의 파라미터 수가 35B와 56B로 다르게 표기되는 이유는 무엇입니까?

보조 임베딩 테이블 합산 기준의 차이 때문입니다. 공식 모델 카드와 QwenCloud는 본체 약 35B(활성 약 3B)와 20B n-gram 임베딩, 2B MTP 파라미터를 분리 표기하는 반면, Hugging Face 기술 블로그는 20.5B 레이어별 임베딩(PLE)을 합산해 총 약 56B(활성 약 3.8B)로 집계합니다. [2][4][5]

### 소비자용 16 GB GPU에서 실행할 수 있습니까?

ISTA-DASLab의 IQ3_XXS 같은 저비트 GGUF 양자화 모델을 사용하면 GPU 가중치 14.03 GB만 VRAM에 올리고 임베딩을 시스템 RAM에 두어 16 GB GPU에서 실행할 수 있습니다. 다만 독립적인 품질 재현 검증은 아직 제한적입니다. [7]

### Atomic Chat의 아이폰 16 Pro 로컬 실행 시연은 어떤 방식이며 무엇이 확인되었습니까?

Atomic Chat 개발팀은 2026년 12월 6일(UTC) 24 GB 2비트 GGUF 모델의 전문가 가중치와 12 GB Engram 테이블을 플래시 저장장치로 오프로드해 8 GB RAM 환경에서 원본 대비 80% 정확도로 실행했다고 밝혔습니다. 다만 이는 개발팀 주장이며 파일 공개 여부, 정확도 기준, 속도 및 발열 등은 독립적으로 확인되지 않았습니다. [8][9]

### 라이선스와 QwenCloud API 요금은 어떻게 됩니까?

기본 모델과 FP8 체크포인트 모두 Apache 2.0 라이선스로 제공됩니다. QwenCloud API 요금은 100만 토큰당 입력 0.06달러, 출력 0.36달러, 캐시 입력 0.003달러입니다. [2][3][5][6]

## 인용 문장

- Qwen4-35B-A3B는 Gated DeltaNet 선형 어텐션 30층과 Qwen Sparse Attention 10층을 3:1 비율로 배치한 40층 구조로 100만 토큰 네이티브 컨텍스트를 지원한다. [1][2][4]
- 공식 문서는 본체 약 35B(활성 약 3B) 외에 20B n-gram 임베딩과 2B MTP 파라미터를 별도 표기하며, Hugging Face 블로그는 활성 약 3.8B, 총 약 56B로 집계한다. [2][4][5]
- QwenCloud API 요금은 100만 토큰당 입력 0.06달러, 출력 0.36달러, 캐시 입력 0.003달러로 공시되어 있다. [5][6]
- ISTA-DASLab IQ3_XXS GGUF 양자화 모델은 GPU 가중치 14.03 GB와 시스템 RAM 임베딩 배치를 사용하며 모델 카드에 5개 과제 평균 100.2%를 기재하고 있다. [7]
- Atomic Chat 개발팀은 2026년 12월 6일(UTC) 24 GB 2비트 GGUF와 12 GB Engram 테이블·전문가 가중치 플래시 오프로드로 아이폰 16 Pro에서 8 GB RAM 내 로컬 실행을 시연했다고 주장했으나 독립 검증은 미확인이다. [8][9]

## 연표

- 2026-12-04: 알리바바 Qwen 팀이 Hugging Face, GitHub, QwenCloud를 통해 Qwen4-35B-A3B 및 FP8 가중치를 Apache 2.0으로 공개한다. [1][2][3][6]
- 2026-12-04: Hugging Face 블로그가 40층 Gated DeltaNet과 Qwen Sparse Attention 구조 및 레이어별 임베딩 설계를 분석한다. [4]
- 2026-12-06: ISTA-DASLab이 GPU 가중치 14.03 GB와 RAM 오프로드로 16 GB GPU에서 구동되는 GSQ-RCO GGUF 양자화 버전을 공개한다. [7]
- 2026-12-06: Atomic Chat 개발팀이 24 GB 2비트 GGUF와 플래시 오프로드 방식을 이용해 아이폰 16 Pro 로컬 실행을 시연했다고 발표한다. [8]

## 출처

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). 게시일 2026-12-04. https://github.com/QwenLM/Qwen4 (확인일 2026-12-08; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. 게시일 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (확인일 2026-12-08; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. 게시일 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (확인일 2026-12-08; tier 3: official site)
4. Welcome Qwen 4: Cutting-edge intelligence on-device. Hugging Face Blog. 게시일 2026-12-04. https://huggingface.co/blog/qwen4 (확인일 2026-12-08; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. 게시일 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (확인일 2026-12-08; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. 게시일 2026-12-04. https://docs.qwencloud.com/changelog/models (확인일 2026-12-08; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). 게시일 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (확인일 2026-12-08; tier 3: official site)
8. Atomic Chat X Post: Qwen 4 35B-A3B running locally on iPhone 16 Pro. Atomic Chat (X). 게시일 2026-12-06. https://x.com/atomic_chat_hq/status/2129647464882098436 (확인일 2026-12-08; tier 3: official site)
9. Atomic Chat: Free Local AI Chat for Mac, Windows & iPhone. Atomic Chat. 게시일 2026-12-08. https://atomic.chat/ (확인일 2026-12-08; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "Qwen4-35B-A3B." 버전 5d8b0f02, 2026-12-08. https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
---

Canonical page: [https://mimirwiki.com/ko/wiki/qwen4-35b-a3b](https://mimirwiki.com/ko/wiki/qwen4-35b-a3b)
