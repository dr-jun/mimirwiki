---
title: "패들OCR-VL 1.8"
subtitle: "PaddlePaddle 팀의 2단계 경량 시각언어 문서 인식 모델"
canonical_url: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8
language: ko
page_class: entity
revision_sha256: 255b919344d345558f4348f68aeaaf4b80cc983c92a7b53134b9dd3bc8c385fa
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8.md
  txt: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8.txt
  json: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8.json
  jsonld: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8.jsonld
translations:
  en: https://mimirwiki.com/wiki/paddleocr-vl-1-8
  ja: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8
  zh: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8
  es: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8
  de: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8
  fr: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8
  pt: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8
  ru: https://mimirwiki.com/ru/wiki/paddleocr-vl-1-8
  it: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8
  hi: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8
  ar: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8
---

> Canonical page: [https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8](https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8)

# 패들OCR-VL 1.8

> 패들OCR-VL 1.8은 PaddlePaddle 팀이 2026년 12월 Apache-2.0 라이선스로 공개한 오픈소스 문서 파싱 모델이며 PaddleOCR 3.8.0의 기본 파이프라인이다. PP-DocLayoutV4 레이아웃 분석과 0.9B 시각언어 영역 인식을 분리한 2단계 구조로, 촬영·왜곡 문서와 희귀 문자·소수민족 문자 인식을 강화했다.

패들OCR-VL 1.8(PaddleOCR-VL-1.8)은 중국 PaddlePaddle 팀이 2026년 12월 공개한 경량 시각언어(vision-language) 문서 인식 모델로, 이미지와 PDF에서 텍스트·표·수식·읽기 순서를 구조화해 추출한다. 새 레이아웃 분석 모델 PP-DocLayoutV4와 0.9B 매개변수 시각언어 인식 모델을 결합했으며, PaddleOCR 3.8.0의 기본 문서 파싱 파이프라인으로 채택되었다.

**다른 이름:** PaddleOCR-VL-1.8, PaddleOCR-VL 1.8

## 핵심 정보

- **개발 팀:** PaddlePaddle 팀 [1]
- **릴리스일:** 2026-12-03 (v3.8.0) [6]
- **인식 모델 크기:** 0.9B 매개변수 [1]
- **라이선스:** Apache-2.0 (기준 2026-12-07) [3]

## 기본 정보

- **개발 팀:** PaddlePaddle 팀 (Cheng Cui 외) [2]
- **기술보고서:** arXiv:2612.04209 (2026-12-02) [2]
- **소프트웨어 버전:** PaddleOCR v3.8.0 (2026-12-03) [6]
- **레이아웃 모델:** PP-DocLayoutV4 [2]
- **인식 모델:** 0.9B 시각언어 모델 [1]
- **라이선스:** Apache-2.0 (기준 2026-12-07) [3]
- **처리량 (A100):** 초당 4.34페이지 (개발팀 보고) (기준 2026-12-04) [1]
- **실행 요구사항:** Python 3.9 이상, PaddleX 3.8.x (기준 2026-12-03) [6]

## 패들OCR-VL 1.8의 2단계 구조와 PP-DocLayoutV4

패들OCR-VL 1.8은 레이아웃 분석(layout analysis)과 영역별 문자 인식(region recognition)을 분리하는 PaddleOCR-VL 계열의 2단계 구조를 유지한다.[1][2] 복잡한 페이지 전체를 대형 멀티모달 모델에 한 번에 넣는 대신, 1단계 모델이 요소 위치와 읽기 순서를 먼저 잡아 주고 0.9B 시각언어 인식 모델이 잘라낸 영역을 하나씩 판독하는 방식이다.[1]

1단계에 새로 도입된 PP-DocLayoutV4는 단일 순전파(forward pass)에서 사각형(4점) 경계 상자, 페이지 기하 변형 추정, 선행·후행 관계 결합 기반 읽기 순서를 함께 예측한다.[2][6] 다중 페이지 문서에서는 필요에 따른 변형 보정과 함께 페이지 간 표 병합, 제목 계층 복원, 문단 연결 후처리를 지원한다.[6]

## 패들OCR-VL 1.8의 롱테일 데이터와 다문자 지원

패들OCR-VL 1.8은 실제 촬영 문서나 스캔본에서 오류가 잦은 희귀 한자(생벽자), 소수민족 문자, 고서, 복잡한 표와 수식 인식 개선에 초점을 맞췄다.[1][2] 기술보고서(arXiv:2612.04209)에 따르면 개발팀은 오염 제거 마이닝, 합의 라벨링, 표적 합성, 오류 기반 반복 학습을 통해 인식 학습 데이터를 재구축했다.[2]

PaddleOCR v3.8.0 릴리스 노트에 따르면 희귀 한자 인식 정확도는 47.92%에서 98.91%로 개선되었다.[6] 중국 8개 소수민족 문자를 평가하는 CMLOCRBench에서는 평균 0.868(1-CER, 86.8%)을 기록했으며, 전통 몽골 문자와 량산 규범 이족 문자(Liangshan Standard Yi)를 기본 지원한다.[2][6]

## 패들OCR-VL 1.8의 개발팀 벤치마크와 추론 속도

패들OCR-VL 1.8은 개발팀이 평가한 4개 공개 문서 파싱 벤치마크에서 평균 93.58점을 기록해, 비교 대상 특화 OCR 모델과 범용 멀티모달 모델 가운데 가장 높은 종합 점수를 얻었다고 보고되었다.[1][2]

| 벤치마크 | 개발팀 보고 점수 |
| --- | --- |
| OmniDocBench v1.6 | 97.44 |
| Real5-OmniDocBench | 94.67 |
| Wild-OmniDocBench | 91.18 |
| MDPBench (17개 언어) | 91.02 |

추론 효율 면에서 개발팀은 단일 NVIDIA A100 GPU 고동시성 환경에서 초당 4.34페이지(4.34 pages/s)의 처리량을 보고했다.[1] 다만 위 정확도와 처리량은 개발팀 자체 보고 수치이며, 제3자 독립 재현 결과나 다양한 언어·스캔 품질·하드웨어별 성능 편차는 공개 자료만으로 확인되지 않는다.[1][2]

## 패들OCR-VL 1.8의 배포와 PaddleOCR 3.8.0 통합

패들OCR-VL 1.8은 2026년 12월 3일 공개된 PaddleOCR v3.8.0의 기본 문서 파싱 파이프라인으로 통합되었으며, 모델 가중치는 Apache-2.0 라이선스로 배포된다.[3][5][6] 기본 실행 환경은 Python 3.9 이상과 PaddleX 3.8.x이다.[6]

공식 문서와 업데이트 기록에 따르면 로컬 추론과 Transformers 기반 영역 인식 외에 표준 NVIDIA 및 SM120 GPU용 온라인·오프라인 이미지(vLLM 0.19.0 서버 이미지 공유)와 PaddleX 3.8 기반 고안정성 서빙(HPS) 배포 구성을 제공한다.[4][5][6]

## 자주 묻는 질문

### 패들OCR-VL 1.8은 어떤 모델인가요?

패들OCR-VL 1.8은 PaddlePaddle 팀이 2026년 12월 공개한 2단계 시각언어 문서 파싱 모델입니다. PP-DocLayoutV4 레이아웃 분석기와 0.9B 시각언어 인식기를 결합했으며 PaddleOCR 3.8.0의 기본 문서 파싱 파이프라인입니다. [1][2][6]

### 레이아웃 분석과 문자 인식을 나누는 이유는 무엇인가요?

1단계 PP-DocLayoutV4가 사각형 영역 탐지, 읽기 순서 추정, 페이지 변형 보정을 빠르게 처리하고, 2단계 0.9B 시각언어 모델이 잘라낸 영역을 하나씩 인식하도록 분리해 복잡한 문서의 정확도와 서빙 효율을 함께 높이기 위해서입니다. [1][2][6]

### 개발팀이 보고한 주요 벤치마크 점수는 얼마인가요?

개발팀 보고 기준으로 OmniDocBench v1.6 97.44점, Real5-OmniDocBench 94.67점, Wild-OmniDocBench 91.18점, 17개 언어 MDPBench 91.02점(4개 평균 93.58점)이며, 단일 A100 GPU 처리량은 초당 4.34페이지입니다. [1][2]

### 희귀 문자와 소수민족 문자 지원은 어떻게 달라졌나요?

개발팀 릴리스 노트에 따르면 희귀 한자 인식 정확도가 47.92%에서 98.91%로 높아졌고, 8개 중국 소수민족 문자 벤치마크인 CMLOCRBench에서 86.8%(0.868 1-CER)를 달성했으며 전통 몽골 문자와 량산 규범 이족 문자를 기본 지원합니다. [2][6]

## 인용 문장

- 패들OCR-VL 1.8은 PP-DocLayoutV4 레이아웃 모델과 0.9B 시각언어 인식 모델을 결합한 2단계 문서 파싱 파이프라인이다. [1][2]
- 패들OCR-VL 1.8은 2026년 12월 3일 출시된 PaddleOCR v3.8.0의 기본 문서 파싱 파이프라인이다. [5][6]
- 개발팀 평가에서 패들OCR-VL 1.8은 OmniDocBench v1.6 97.44, Real5-OmniDocBench 94.67, Wild-OmniDocBench 91.18, MDPBench 91.02를 기록했다. [1][2]
- PaddlePaddle 팀은 단일 NVIDIA A100 GPU 기준 패들OCR-VL 1.8의 처리량을 초당 4.34페이지로 보고했다. [1]
- 패들OCR-VL 1.8은 8개 중국 소수민족 문자를 평가하는 CMLOCRBench에서 0.868(1-CER)을 기록했고 전통 몽골 문자와 량산 규범 이족 문자를 기본 지원한다. [2][6]

## 연표

- 2026-12-02: PaddlePaddle 팀이 패들OCR-VL 1.8 기술보고서(arXiv:2612.04209)를 arXiv에 공개한다. [2]
- 2026-12-03: 패들OCR-VL 1.8과 PP-DocLayoutV4를 기본 파이프라인으로 포함한 PaddleOCR v3.8.0이 GitHub에 출시된다. [6][5]
- 2026-12-04: PaddlePaddle 팀이 Hugging Face 블로그에 패들OCR-VL 1.8 공식 발표 글을 게시한다. [1]
- 2026-12-06: Apache-2.0 라이선스의 PaddlePaddle/PaddleOCR-VL-1.8 모델 카드가 Hugging Face에 갱신된다. [3]

## 출처

1. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference & Broader Language Coverage for Document Parsing. PaddlePaddle (via Hugging Face Blog). 게시일 2026-12-04. https://huggingface.co/blog/PaddlePaddle/paddleocr-vl-18-higher-accuracy-faster-inference-b (확인일 2026-12-07; tier 3: official site)
2. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing. arXiv (Cheng Cui et al.). 게시일 2026-12-02. https://arxiv.org/abs/2612.04209 (확인일 2026-12-07; tier 2: academic or news)
3. PaddlePaddle/PaddleOCR-VL-1.8 model card. PaddlePaddle (via Hugging Face). 게시일 2026-12-06. https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 (확인일 2026-12-07; tier 3: official site)
4. PaddleOCR-VL-1.8 Introduction. PaddleOCR Documentation. https://www.paddleocr.ai/main/en/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.html (확인일 2026-12-07; tier 3: official site)
5. PaddleOCR release update log. PaddlePaddle (via GitHub). https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/update/update.en.md (확인일 2026-12-07; tier 3: official site)
6. PaddleOCR Releases (v3.8.0). PaddlePaddle (via GitHub). 게시일 2026-12-03. https://github.com/PaddlePaddle/PaddleOCR/releases (확인일 2026-12-07; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "패들OCR-VL 1.8." 버전 255b9193, 2026-12-07. https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8
---

Canonical page: [https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8](https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8)
