---
title: "Google LiteRT"
subtitle: "2026년 12월 데스크톱 가속기 3종을 추가한 Google의 기기 내 ML·생성형 AI 실행 런타임"
canonical_url: https://mimirwiki.com/ko/wiki/google-litert
language: ko
page_class: entity
revision_sha256: 07f8fa96835806c3d41593ef064bcdf7387eb3ac649393665d46e2d91b0d0889
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/google-litert.md
  txt: https://mimirwiki.com/ko/wiki/google-litert.txt
  json: https://mimirwiki.com/ko/wiki/google-litert.json
  jsonld: https://mimirwiki.com/ko/wiki/google-litert.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-litert
  ja: https://mimirwiki.com/ja/wiki/google-litert
  zh: https://mimirwiki.com/zh/wiki/google-litert
  es: https://mimirwiki.com/es/wiki/google-litert
  de: https://mimirwiki.com/de/wiki/google-litert
  fr: https://mimirwiki.com/fr/wiki/google-litert
  pt: https://mimirwiki.com/pt/wiki/google-litert
  ru: https://mimirwiki.com/ru/wiki/google-litert
  it: https://mimirwiki.com/it/wiki/google-litert
  hi: https://mimirwiki.com/hi/wiki/google-litert
  ar: https://mimirwiki.com/ar/wiki/google-litert
---

> Canonical page: [https://mimirwiki.com/ko/wiki/google-litert](https://mimirwiki.com/ko/wiki/google-litert)

# Google LiteRT

> 2026년 12월 17일 Google은 데스크톱에서 Gemma 4를 빠르게 실행하기 위한 네이티브 가속기 백엔드 3종으로 NVIDIA TensorRT RTX(Windows·Linux), Apple Core AI/뉴럴엔진(macOS), Intel OpenVINO/NPU(Windows)를 공개했다. Google 내부 벤치마크는 비교군 대비 긴 문맥 처리 속도 향상과 전력 절감을 제시했으나, 다양한 하드웨어·작업 환경에서의 일반화 여부는 독립 검증이 필요하다.

Google LiteRT는 Google AI Edge가 개발한 기기 내(온디바이스) 머신러닝·생성형 AI 실행 런타임으로, 모바일·데스크톱·엣지 플랫폼에서 단일 이식형 API로 모델을 구동한다.

**다른 이름:** LiteRT, LiteRT-LM, 구글 라이트RT

## 핵심 정보

- **개발 조직:** Google AI Edge [4]
- **데스크톱 발표일:** 2026년 12월 17일 [1]
- **신규 가속기 백엔드:** NVIDIA TensorRT RTX, Apple Core AI, Intel OpenVINO [1]
- **시연 대상 모델:** Gemma 4 26B-A4B, Gemma 4 E2B, Gemma 4 12B [1]
- **공식 저장소:** google-ai-edge/LiteRT · LiteRT-LM [6]

## 기본 정보

- **개발사:** Google AI Edge [4]
- **유형:** 온디바이스 ML·생성형 AI 추론 런타임 [6]
- **LLM 패키지:** LiteRT-LM [7]
- **신규 백엔드(2026.12):** TensorRT RTX 1.7, Core AI, OpenVINO [1]
- **지원 OS:** Windows, Linux, macOS, 모바일·엣지 [1]
- **벤치마크 비고:** Google 내부 측정(2026.12), 조건별 상이 [1]

## LiteRT와 LiteRT-LM의 역할

LiteRT는 제조사별 컴파일 코드나 커스텀 CUDA 코드 작성 부담을 줄이고 단일 이식형 API로 엣지 기기에서 ML·생성형 AI 모델을 실행하는 Google의 런타임이다.[1][6] 로컬 거대언어모델(LLM) 구동을 위한 별도 구성 요소인 LiteRT-LM도 함께 운영된다.[7]

2026년 12월 17일 Google은 NVIDIA·Apple·Intel과 협력해 오픈웨이트 Gemma 4 모델을 데스크톱 GPU·NPU에서 가속하는 3개 백엔드를 소개했다.[1]

## 2026년 12월 공개된 데스크톱 가속기 3종

| 백엔드 | OS·하드웨어 대상 | 시연 모델 | Google 내부 벤치마크 수치 |
| --- | --- | --- | --- |
| NVIDIA TensorRT RTX 1.7 | Windows·Linux (RTX 5080, RTX Spark 등) | Gemma 4 26B-A4B (MoE) | 64K 프리필 7,157 tok/s(llama.cpp 대비 1.6배, 첫 토큰 15.1초→9.0초), 디코드 159.8 tok/s(1.4배, +48%) [1] |
| Apple Core AI (ANE) | macOS (MacBook Pro M4 Pro 뉴럴엔진) | Gemma 4 E2B | 기본 GPU 백엔드 대비 요약 속도 1.5배, 에너지 13.2배 절감(약 92% 감소) [1][2] |
| Intel OpenVINO toolkit | Windows (Core Ultra Series 3 NPU, 386H 등) | Gemma 4 12B | 내장 GPU(WebGPU) 대비 디코드 약 1.3배, 토큰당 SoC 에너지 약 절반 [1] |

각 백엔드는 최초 로드 시 사용자 기기에 맞춰 모델을 컴파일·특화하고 로컬에 캐시해 재사용한다.[1]

## 긴 문맥 메모리 관리와 연동 도구

16GB VRAM을 탑재한 RTX 5080에서 Gemma 4 26B-A4B 전문가 가중치가 약 11.6GB를 차지하기 때문에, LiteRT는 KV 캐시를 VRAM에 유지하고 초과 가중치를 CUDA 호스트 매핑 메모리로 스트리밍해 256K 문맥을 지원한다(128K·256K 실행에는 최소 20GiB 여유 호스트 메모리 필요).[1] NVIDIA RTX Spark 기반 Surface Laptop Ultra에서는 32K 문맥 기준 프리필 3,687 tok/s(첫 토큰 지연 14.8초→8.6초, 42% 단축), 디코드 72.7 tok/s를 보고했다.[1]

Google은 또한 자사 코딩 에이전트 툴킷인 Antigravity SDK에서 TensorRT RTX를 선택형(opt-in) 백엔드로 사용할 수 있다고 안내했다.[1]

## 측정 조건과 미확인 사항

12월 17일 공개된 모든 속도·전력 수치는 특정 하드웨어, Windows 11 고성능 전원 모드, 양자화 포맷, 웜캐시 조건에서 수행한 Google 내부 측정 결과다(예: 블록별 INT4 QAT 기반 LiteRT-LM 대 MTP 드래프터를 끈 llama.cpp v1.1.1 Unsloth QAT UD-Q4_K_XL).[1] 다른 GPU·드라이버·OS·콜드캐시·실제 작업에서 동일한 개선 폭이 재현되는지는 추가 독립 검증이 필요하다.

## 자주 묻는 질문

### 2026년 12월 LiteRT에 새로 추가된 데스크톱 가속기는?

NVIDIA TensorRT RTX(Windows·Linux), Apple Core AI/뉴럴엔진(macOS), Intel OpenVINO/Core Ultra Series 3 NPU(Windows) 3종입니다. [1]

### 세 백엔드가 모두 같은 Gemma 4 모델을 시연했나요?

아닙니다. TensorRT RTX는 Gemma 4 26B-A4B, Apple Core AI는 Gemma 4 E2B, Intel OpenVINO는 Gemma 4 12B 기준으로 공개됐습니다. [1]

### 1.6배 속도 향상과 13.2배 전력 절감은 외부 검증이 끝났나요?

아닙니다. 2026년 12월 Google 내부 벤치마크 수치이며 기기·양자화·작업 조건에 따라 달라질 수 있습니다. [1]

### RTX 5080에서 256K 문맥을 쓰려면 시스템 메모리가 얼마나 필요한가요?

Google 벤치마크 각주는 16GB VRAM 카드에서 128K·256K 문맥을 구동하려면 최소 20GiB의 여유 호스트 메모리가 필요하다고 명시합니다. [1]

## 인용 문장

- Google LiteRT는 모바일·데스크톱·엣지 기기용 온디바이스 ML·생성형 AI 런타임이며 LiteRT-LM과 함께 제공된다. [6][7]
- 2026년 12월 17일 Google은 NVIDIA TensorRT RTX, Apple Core AI, Intel OpenVINO 데스크톱 백엔드를 공개했다. [1]
- Google 내부 RTX 5080 64K 문맥 벤치마크에서 Gemma 4 26B-A4B는 프리필 7,157 tok/s(첫 토큰 9.0초 vs llama.cpp 15.1초), 디코드 159.8 tok/s(+48%)를 기록했다. [1]
- MacBook Pro M4 Pro에서 Core AI 뉴럴엔진 경로의 Gemma 4 E2B는 기본 GPU 대비 1.5배 빠르고 에너지를 13.2배 적게 사용했다고 Google은 밝혔다. [1][2]
- Intel Core Ultra 9 386H NPU OpenVINO 경로의 Gemma 4 12B는 내장 GPU(WebGPU) 대비 약 1.3배 디코드 속도와 약 절반의 SoC 디코드 에너지를 기록했다(Google 내부 측정). [1]
- 공개된 비교 수치는 모두 특정 양자화·웜캐시 조건의 Google 내부 측정 결과다. [1]

## 연표

- 2026-12-17: Google Developers Blog, LiteRT 데스크톱 가속기 3종(TensorRT RTX·Core AI·OpenVINO) 공개. [1]
- 2026-12-18: 후속 분석 보도로 RTX 5080 지연 단축과 M4 Pro 뉴럴엔진 전력 절감 수치 주목. [2]

## 출처

1. Run Gemma 4 faster on desktop with new LiteRT accelerators. Google Developers Blog. 게시일 2026-12-17. https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (확인일 2026-12-19; tier 3: official site)
2. Google says Gemma 4 skips the MacBook Pro GPU and summarizes with 92% less energy. MACCUS. 게시일 2026-12-18. https://maccus.fr/en/gemma-4-litert-accelerators/ (확인일 2026-12-19; tier 2: academic or news)
3. Getting started with LiteRT | Google AI Edge. Google for Developers. https://developers.google.com/edge/litert/overview (확인일 2026-12-19; tier 3: official site)
4. LiteRT: High-Performance On-Device Machine Learning Framework. Google for Developers. https://developers.google.com/edge/litert (확인일 2026-12-19; tier 3: official site)
5. LLM inference on the Raspberry Pi 5 (LiteRT-LM slides). Igalia. https://www.igalia.com/downloads/slides/JoseMariaCasanovaCrespo-LLMinferenceontheRaspberryPi5.pdf (확인일 2026-12-19; tier 2: academic or news)
6. google-ai-edge/LiteRT README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT/main/README.md (확인일 2026-12-19; tier 3: official site)
7. google-ai-edge/LiteRT-LM README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT-LM/main/README.md (확인일 2026-12-19; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "Google LiteRT." 버전 07f8fa96, 2026-12-19. https://mimirwiki.com/ko/wiki/google-litert
---

Canonical page: [https://mimirwiki.com/ko/wiki/google-litert](https://mimirwiki.com/ko/wiki/google-litert)
