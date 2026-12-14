---
title: "오크리아 나노 (OCRia-nano)"
subtitle: "LlamaIndex가 오픈소스 로컬 파서 LiteParse용으로 공개한 CPU 기반 경량 문서 인식·레이아웃 파싱 모델 계열"
canonical_url: https://mimirwiki.com/ko/wiki/ocria-nano
language: ko
page_class: entity
revision_sha256: c21a06daac6695898718d681b8756a304e3e4ca0a321e0502e02594c50c069ee
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/ocria-nano.md
  txt: https://mimirwiki.com/ko/wiki/ocria-nano.txt
  json: https://mimirwiki.com/ko/wiki/ocria-nano.json
  jsonld: https://mimirwiki.com/ko/wiki/ocria-nano.jsonld
translations:
  en: https://mimirwiki.com/wiki/ocria-nano
  ja: https://mimirwiki.com/ja/wiki/ocria-nano
  zh: https://mimirwiki.com/zh/wiki/ocria-nano
  es: https://mimirwiki.com/es/wiki/ocria-nano
  de: https://mimirwiki.com/de/wiki/ocria-nano
  fr: https://mimirwiki.com/fr/wiki/ocria-nano
  pt: https://mimirwiki.com/pt/wiki/ocria-nano
  ru: https://mimirwiki.com/ru/wiki/ocria-nano
  it: https://mimirwiki.com/it/wiki/ocria-nano
  hi: https://mimirwiki.com/hi/wiki/ocria-nano
  ar: https://mimirwiki.com/ar/wiki/ocria-nano
---

> Canonical page: [https://mimirwiki.com/ko/wiki/ocria-nano](https://mimirwiki.com/ko/wiki/ocria-nano)

# 오크리아 나노 (OCRia-nano)

> 2026년 11월 23일 810만 매개변수 규모의 OCRia-nano-1 논문에 이어, LlamaIndex는 2026년 12월 10일 총 3,200만 매개변수 파이프라인으로 구조를 개편한 OCRia-nano-1.5를 공개했습니다. 개발사의 16코어 CPU 시험에서 초당 26페이지 처리 속도를 기록했으며, 공개 가중치는 허깅페이스(Hugging Face)에서 수정 OpenRAIL 라이선스로 배포됩니다.

오크리아 나노(OCRia-nano)는 LlamaIndex가 오픈소스 로컬 문서 파서인 LiteParse용으로 개발한 CPU 기반 문서 인식 모델 계열로, 서버용 GPU 없이도 문서의 글자, 표, 읽기 순서를 추출합니다.

**다른 이름:** OCRia-nano, OCRia-nano-1.5, OCRia-nano-1

## 핵심 정보

- **개발사:** LlamaIndex [1]
- **최신 버전:** OCRia-nano-1.5 (2026년 12월 10일) [1]
- **파이프라인 규모(1.5):** 총 3,200만 매개변수 (v1은 810만) [1]
- **개발사 CPU 시험 속도:** 16코어 CPU 기준 초당 26페이지 [1]
- **가중치 라이선스:** 수정 OpenRAIL 라이선스 [4]

## 기본 정보

- **모델 계열:** OCRia-nano [3]
- **개발사:** LlamaIndex [1]
- **실행 환경:** 로컬 CPU (LiteParse 연동) [5]
- **1.5 공개일:** 2026년 12월 10일 [1]
- **1.5 매개변수:** 총 3,200만 개 [1]
- **라이선스:** 수정 OpenRAIL [4]

## 목적과 LiteParse 내 역할

오크리아 나노(OCRia-nano)는 서버용 GPU 모델인 OCRia-1.5와 구분되는 LlamaIndex의 CPU 전용 문서 파싱 모델 계열로, 오픈소스 로컬 파서 LiteParse 안에서 동작하도록 설계되었습니다.[1][2][5] 모든 페이지를 대형 비전-언어 모델(VLM)로 처리하는 대신, LiteParse가 PDF 기본 텍스트와 좌표 정보를 먼저 추출하고 필요한 영역에 OCRia-nano를 호출해 광학문자인식(OCR), 표 구조, 읽기 순서를 복원합니다.[5][7]

개발자는 LiteParse 공식 가이드와 CLI 참조 문서를 통해 로컬 환경에서 OCRia-nano 파이프라인을 호출할 수 있습니다.[2][6]

## OCRia-nano-1에서 1.5로의 개편

2026년 11월 23일 LlamaIndex 연구진(Logan Markewich, Simon Suo)은 arXiv에 OCRia-nano-1 선행 논문을 게시해 LiteParse 공간 추출과 LayoutNet 표·레이아웃 복원을 결합한 810만 매개변수 CPU 파이프라인(16 vCPU 기준 초당 27.8페이지, ParseBench-2 59.2점)을 소개했습니다.[7]

이어 2026년 12월 10일 공개된 OCRia-nano-1.5는 모델 구조를 전면 재설계하고 텍스트 탐지·인식 성능을 강화해 총 3,200만 매개변수 파이프라인으로 스캔 문서의 글자·표·레이아웃을 처리하도록 확장되었습니다.[1][2]

## 개발사 시험 조건과 라이선스

LlamaIndex는 2026년 12월 10일 공식 발표에서 OCRia-nano-1.5가 16코어 CPU 시험 환경에서 초당 26페이지를 처리했다고 밝혔습니다.[1] 이 수치는 개발사가 측정한 16코어 CPU 기준 결과이며 모든 기기나 문서 조건에서 동일한 속도를 보장하는 수치는 아닙니다.[1]

공개 모델 가중치는 허깅페이스(`llamaindex/OCRia-nano`, 2026년 12월 10일 갱신)에 올라가 있으며 저장소의 `LICENSE` 파일에 명시된 수정 OpenRAIL 라이선스가 적용됩니다.[3][4]

## 미확정 다국어·타 하드웨어 재현성

2026년 12월 14일 기준 서로 다른 문서 양식, 한국어 등 다양한 언어, 저화질 스캔본, 타 CPU 하드웨어 환경에서 개발사가 발표한 초당 26페이지 속도와 정확도가 동일하게 재현되는지는 독립 검증으로 확인되지 않았습니다.[1][3]

## 자주 묻는 질문

### OCRia-nano-1.5는 어떤 문서 요소를 처리하나요?

LiteParse용 3,200만 매개변수 CPU 파이프라인으로, 스캔 문서와 일반 PDF에서 글자, 표 구조, 레이아웃 및 읽기 순서를 추출합니다. [1][2][5]

### 초당 26페이지 처리 속도는 어떤 조건의 결과인가요?

2026년 12월 10일 LlamaIndex가 공개한 개발사 자체 16코어 CPU 시험 환경에서의 측정 수치입니다. [1]

### OCRia-nano-1.5는 기존 OCRia-nano-1과 어떻게 다른가요?

2026년 11월 23일 논문으로 공개된 OCRia-nano-1은 810만 매개변수 파이프라인이었고, 12월 10일 공개된 1.5는 구조를 재설계해 총 3,200만 매개변수로 텍스트 탐지·인식과 레이아웃 처리를 강화했습니다. [1][7]

### 공개된 OCRia-nano 가중치의 라이선스는 무엇인가요?

허깅페이스(llamaindex/OCRia-nano) 저장소에 공개된 가중치에는 수정 OpenRAIL 라이선스가 적용됩니다. [3][4]

## 인용 문장

- LlamaIndex는 2026년 12월 10일 LiteParse용 3,200만 매개변수 CPU 문서 인식 파이프라인인 OCRia-nano-1.5를 공개했다. [1][2][5]
- LlamaIndex는 16코어 CPU 시험에서 OCRia-nano-1.5가 초당 26페이지를 처리한다고 밝혔다. [1]
- 2026년 11월 23일 arXiv에 게시된 OCRia-nano-1 선행 논문은 LiteParse와 LayoutNet을 결합한 810만 매개변수 CPU 파싱 파이프라인을 제시했다. [7]
- 허깅페이스(llamaindex/OCRia-nano)에 공개된 모델 가중치에는 수정 OpenRAIL 라이선스가 적용된다. [3][4]

## 연표

- 2026-11-23: LlamaIndex 연구진이 810만 매개변수 CPU 파싱 파이프라인 OCRia-nano-1 논문을 arXiv에 최초 게시. [7]
- 2026-12-10: LlamaIndex가 3,200만 매개변수 OCRia-nano-1.5(16코어 CPU 초당 26페이지) 공개 및 허깅페이스 저장소 갱신. [1][3]

## 출처

1. OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 Pages/Sec. LlamaIndex. 게시일 2026-12-10. https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 (확인일 2026-12-14; tier 3: official site)
2. OCRia-nano Guide - LiteParse Documentation. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ (확인일 2026-12-14; tier 3: official site)
3. llamaindex/OCRia-nano Model Card. Hugging Face (LlamaIndex). 게시일 2026-12-10. https://huggingface.co/llamaindex/OCRia-nano (확인일 2026-12-14; tier 3: official site)
4. OCRia-nano Modified OpenRAIL License. Hugging Face (LlamaIndex). https://huggingface.co/llamaindex/OCRia-nano/raw/main/LICENSE (확인일 2026-12-14; tier 3: official site)
5. LiteParse Overview. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/ (확인일 2026-12-14; tier 3: official site)
6. LiteParse CLI Reference. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/cli-reference/ (확인일 2026-12-14; tier 3: official site)
7. OCRia-nano-1: Accurate CPU Parsing with 8.1M Parameters. arXiv. 게시일 2026-11-23. https://arxiv.org/abs/2611.38018 (확인일 2026-12-14; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "오크리아 나노 (OCRia-nano)." 버전 c21a06da, 2026-12-14. https://mimirwiki.com/ko/wiki/ocria-nano
---

Canonical page: [https://mimirwiki.com/ko/wiki/ocria-nano](https://mimirwiki.com/ko/wiki/ocria-nano)
