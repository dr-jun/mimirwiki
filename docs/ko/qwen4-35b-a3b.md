---
title: "Qwen4-35B-A3B"
subtitle: "알리바바 Qwen 팀의 오픈웨이트 멀티모달 하이브리드 어텐션 MoE 모델"
canonical_url: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
language: ko
page_class: entity
revision_sha256: 683df45d3c14b784615fbefe5c8d68f022cd366df3de4e1c68b666c795037bb2
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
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

# Qwen4-35B-A3B

> Hugging Face, ModelScope, GitHub, QwenCloud에 동시 공개된 Qwen4-35B-A3B는 텍스트, 이미지, 영상 입력을 받아 텍스트를 생성하며 100만 토큰 네이티브 컨텍스트를 지원한다. 총 40개 레이어는 Gated DeltaNet 선형 어텐션 30층과 Qwen Sparse Attention 10층을 3:1 비율로 배치하고, 토큰당 8개가 활성화되는 256개 라우팅 전문가와 1개 공유 전문가로 구성된다. 공식 모델 카드와 QwenCloud는 본체 약 35B(활성 약 3B)에 20B n-gram 임베딩과 2B MTP 파라미터를 별도 표기하는 반면, Hugging Face 기술 블로그는 레이어별 임베딩(PLE)을 합산해 활성 약 3.8B, 총 약 56B로 집계한다.

Qwen4-35B-A3B는 알리바바 Qwen 팀이 2026년 12월 4일 Apache 2.0 라이선스로 공개한 오픈웨이트 네이티브 멀티모달 전문가 혼합(MoE) 모델이다.

**다른 이름:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, 큐원4-35B-A3B

## 핵심 정보

- **개발사:** 알리바바 Qwen 팀 [1]
- **공개일:** 2026년 12월 4일 [2]
- **라이선스:** Apache 2.0 [2]
- **컨텍스트 길이:** 1,000,000 토큰 (네이티브) [2]
- **아키텍처:** 40층 하이브리드 MoE (선형:희소 3:1) [4]
- **API 요금:** 100만 토큰당 입력 $0.06 / 출력 $0.36 [5]

## 기본 정보

- **개발사:** 알리바바 Qwen 팀 [1]
- **최초 공개:** 2026년 12월 4일 [2]
- **아키텍처:** Gated DeltaNet + Qwen Sparse Attention MoE [4]
- **파라미터 (공식):** 본체 ~35B(활성 ~3B) + 20B n-gram + 2B MTP [2]
- **전문가 구성:** 라우팅 256개(활성 8개) + 공유 1개 [2]
- **입출력 모달리티:** 텍스트·이미지·영상 입력 / 텍스트 출력 [2]
- **라이선스:** Apache 2.0 [3]

## 개요 및 공개

알리바바 Qwen 팀은 2026년 12월 4일 Qwen4-35B-A3B를 공개하며 Hugging Face에 기본 가중치와 FP8 체크포인트를 올리고, `QwenLM/Qwen4` GitHub 저장소와 QwenCloud 관리형 API를 함께 선보였다.[1][2][3][6] Apache 2.0 라이선스로 배포되는 이 모델은 텍스트, 이미지, 영상 입력을 통합 처리해 텍스트를 출력하는 네이티브 멀티모달 기반 모델로 설계되었으며, 일반 응답 모드와 복잡한 추론을 위한 사고(thinking) 모드를 모두 지원한다.[2][5]

## 아키텍처 및 파라미터 집계 차이

Qwen4-35B-A3B는 총 40개 레이어를 3:1 비율로 교차 배치한다. 30개의 Gated DeltaNet 선형 어텐션 레이어와 10개의 Qwen Sparse Attention(QSA) 레이어를 결합해 100만 토큰 네이티브 컨텍스트를 구현했다.[1][2][4] 각 MoE 블록은 256개의 라우팅 전문가 중 토큰당 8개를 선택하고 1개의 공유 전문가를 항상 활성화한다.[2]

파라미터 수 표기는 출처별 집계 기준에 따라 차이가 있다. 공식 모델 카드와 QwenCloud는 본체 약 350억(활성 약 30억)에 더해 200억 n-gram 임베딩과 20억 다중 토큰 예측(MTP) 파라미터를 구분해 기재하지만, Hugging Face 공식 블로그는 약 205억 레이어별 임베딩(PLE)을 포함해 활성 약 38억, 총 약 560억 파라미터로 설명한다.[2][4][5]

## 배포 환경 및 API 요금

자체 호스팅 사용자를 위해 기본 가중치 외에 공식 `Qwen4-35B-A3B-FP8` 모델이 Hugging Face에 제공되며, vLLM과 SGLang 등의 추론 프레임워크 지원이 문서화되어 있다.[2][3] QwenCloud 관리형 API 기준 최대 입력 길이는 991,000 토큰, 일반 최대 출력은 128,000 토큰, 사고 모드 최대 출력은 256,000 토큰이며, 요금은 100만 토큰당 입력 0.06달러, 출력 0.36달러, 캐시 입력 0.003달러이다.[5][6]

## 커뮤니티 양자화 및 미확인 사항

2026년 12월 6일 ISTA-DASLab은 자체 GSQ-RCO 기법을 적용한 저비트 GGUF 양자화 모델(`IQ2_S`, `Q2_K_XL`, `IQ3_XXS`, `IQ3_S`)을 공개했다.[7] `IQ3_XXS` 구성은 GPU 상주 가중치를 14.03 GB로 줄이고 토큰 및 n-gram 임베딩을 시스템 RAM에 배치해 소비자용 16 GB GPU에서 구동할 수 있도록 설계되었다.[7]

국내 AI 뉴스 요약에서는 `IQ3_XXS`의 5개 과제 평균 회복률을 99.6%로 인용한 반면, 현재 ISTA-DASLab 모델 카드에는 100.2%로 기재되어 있다.[7] 인용 시점의 파일 리비전 차이와 독립적인 제3자 재현 결과는 2026년 12월 7일 기준 확인되지 않았다.

## 자주 묻는 질문

### Qwen4-35B-A3B의 파라미터 수가 35B와 56B로 다르게 표기되는 이유는 무엇인가요?

보조 임베딩 테이블의 합산 여부 차이 때문입니다. 공식 모델 카드와 QwenCloud는 본체 약 35B(활성 약 3B)와 20B n-gram 임베딩, 2B MTP 파라미터를 분리해 표기하는 반면, Hugging Face 기술 블로그는 20.5B 레이어별 임베딩(PLE)까지 합산해 총 약 56B(활성 약 3.8B)로 집계합니다. [2][4][5]

### 소비자용 16 GB GPU에서 실행할 수 있나요?

ISTA-DASLab이 공개한 IQ3_XXS 같은 저비트 GGUF 양자화 버전을 사용하면 GPU 가중치 14.03 GB만 VRAM에 올리고 토큰 및 n-gram 임베딩을 시스템 RAM에 두어 16 GB GPU에서도 실행할 수 있습니다. 다만 실사용 품질에 대한 독립 검증은 아직 제한적입니다. [7]

### 상업적 이용이 가능한 라이선스인가요?

네, 기본 모델과 FP8 체크포인트 모두 Apache 2.0 라이선스로 배포됩니다. [1][2][3]

### QwenCloud API의 토큰 한도와 요금은 어떻게 되나요?

QwenCloud 기준 최대 입력은 991,000 토큰, 일반 출력은 128,000 토큰, 사고 모드 출력은 256,000 토큰이며, 요금은 100만 토큰당 입력 0.06달러, 출력 0.36달러, 캐시 입력 0.003달러입니다. [5][6]

## 인용 문장

- Qwen4-35B-A3B는 Gated DeltaNet 선형 어텐션 30층과 Qwen Sparse Attention 10층을 3:1 비율로 배치한 40층 구조로 100만 토큰 네이티브 컨텍스트를 지원한다. [1][2][4]
- 공식 문서 기준 본체 약 35B(활성 약 3B) 외에 20B n-gram 임베딩과 2B MTP 파라미터가 별도 기재되며, Hugging Face 블로그는 이를 합산해 활성 약 3.8B, 총 약 56B로 표기한다. [2][4][5]
- QwenCloud API 요금은 100만 토큰당 입력 0.06달러, 출력 0.36달러, 캐시 입력 0.003달러로 공시되어 있다. [5][6]
- ISTA-DASLab IQ3_XXS 양자화 모델은 GPU 가중치 14.03 GB와 시스템 RAM 임베딩 배치를 사용하며 모델 카드에 5개 과제 평균 100.2%를 기재하고 있으나 독립 재현 검증은 미확인 상태이다. [7]

## 연표

- 2026-12-04: 알리바바 Qwen 팀이 Hugging Face, GitHub, QwenCloud를 통해 Qwen4-35B-A3B 및 FP8 가중치를 Apache 2.0 라이선스로 공개했다. [1][2][3][6]
- 2026-12-04: Hugging Face 블로그가 40층 Gated DeltaNet과 Qwen Sparse Attention 구조 및 레이어별 임베딩 설계를 분석한 기술 문서를 게시했다. [4]
- 2026-12-06: ISTA-DASLab이 임베딩을 시스템 RAM에 오프로드해 16 GB GPU에서 실행할 수 있는 GSQ-RCO GGUF 양자화 버전을 공개했다. [7]

## 출처

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). 게시일 2026-12-04. https://github.com/QwenLM/Qwen4 (확인일 2026-12-07; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. 게시일 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (확인일 2026-12-07; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. 게시일 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (확인일 2026-12-07; tier 3: official site)
4. Qwen4 Technical Overview. Hugging Face Blog. 게시일 2026-12-04. https://huggingface.co/blog/qwen4 (확인일 2026-12-07; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. 게시일 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (확인일 2026-12-07; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. 게시일 2026-12-04. https://docs.qwencloud.com/changelog/models (확인일 2026-12-07; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). 게시일 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (확인일 2026-12-07; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "Qwen4-35B-A3B." 버전 683df45d, 2026-12-07. https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
