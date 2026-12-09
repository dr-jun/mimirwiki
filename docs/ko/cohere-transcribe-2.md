---
title: "코히어 트랜스크라이브 2 (Cohere Transcribe 2)"
subtitle: "코히어가 Apache 2.0으로 공개한 한국어 지원·단어별 타임스탬프 자동 음성 인식(ASR) 모델군"
canonical_url: https://mimirwiki.com/ko/wiki/cohere-transcribe-2
language: ko
page_class: entity
revision_sha256: 76da41d80039f0e7ede650b9622112f39b47e60dc90119b6919c5e8819eaacee
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/cohere-transcribe-2.md
  txt: https://mimirwiki.com/ko/wiki/cohere-transcribe-2.txt
  json: https://mimirwiki.com/ko/wiki/cohere-transcribe-2.json
  jsonld: https://mimirwiki.com/ko/wiki/cohere-transcribe-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cohere-transcribe-2
  ja: https://mimirwiki.com/ja/wiki/cohere-transcribe-2
  zh: https://mimirwiki.com/zh/wiki/cohere-transcribe-2
  es: https://mimirwiki.com/es/wiki/cohere-transcribe-2
  de: https://mimirwiki.com/de/wiki/cohere-transcribe-2
  fr: https://mimirwiki.com/fr/wiki/cohere-transcribe-2
  pt: https://mimirwiki.com/pt/wiki/cohere-transcribe-2
  ru: https://mimirwiki.com/ru/wiki/cohere-transcribe-2
  it: https://mimirwiki.com/it/wiki/cohere-transcribe-2
  hi: https://mimirwiki.com/hi/wiki/cohere-transcribe-2
  ar: https://mimirwiki.com/ar/wiki/cohere-transcribe-2
---

> Canonical page: [https://mimirwiki.com/ko/wiki/cohere-transcribe-2](https://mimirwiki.com/ko/wiki/cohere-transcribe-2)

# 코히어 트랜스크라이브 2 (Cohere Transcribe 2)

> 코히어 트랜스크라이브 2는 2026년 12월 7일 코히어가 Apache 2.0으로 공개한 2B 기본 모델과 450M Nano 모델의 음성 인식 모델군이다. 두 모델 모두 한국어를 포함한 14개 언어 전사, 별도 정렬기 없는 10 ms 단위 단어별 타임스탬프, 언어 자동 감지, verbatim·clean 전사 모드를 지원한다. 코히어 발표 기준 영어 7개 데이터셋 평균 단어 오류율(WER)은 기본 4.39%, Nano 5.22%이다.

코히어 트랜스크라이브 2(Cohere Transcribe 2)는 코히어(Cohere)가 2026년 12월 7일 Apache 2.0 라이선스로 가중치와 API를 공개한 자동 음성 인식(automatic speech recognition, ASR) 모델군이다. 20억 매개변수 기본 모델(cohere-transcribe-2.0)과 4억 5,000만 매개변수 경량 모델(cohere-transcribe-2.0-nano)로 구성되며 한국어를 포함한 14개 언어와 단어별 타임스탬프를 지원한다.

**다른 이름:** Cohere Transcribe 2, cohere-transcribe-2.0, cohere-transcribe-2.0-nano

## 핵심 정보

- **공개일:** 2026-12-07 [1]
- **모델 크기:** 2B (기본) / 450M (Nano) [3]
- **라이선스:** Apache 2.0 [3]
- **지원 언어:** 한국어 포함 14개 언어 [3]
- **발표 영어 WER:** 4.39% (기본) / 5.22% (Nano) [1]

## 기본 정보

- **개발사:** Cohere / Cohere Labs [5]
- **공개일:** 2026-12-07 [1]
- **모델 ID:** cohere-transcribe-2.0, cohere-transcribe-2.0-nano [3]
- **매개변수 규모:** 2B(기본), 450M(Nano, 논문 초록은 0.5B 표기) [3]
- **라이선스:** Apache 2.0 (오픈웨이트 및 API) [3]
- **지원 언어:** 한국어, 영어, 일본어, 중국어 등 14개 언어 [3]
- **타임스탬프 정밀도:** 10 ms 단어별 타임스탬프 (별도 정렬기 불필요) [7]
- **API 파일 제한:** 최대 25 MB (FLAC, MP3, MPEG, MPGA, OGG, WAV) [3]

## 코히어 트랜스크라이브 2의 모델 구성과 라이선스

코히어는 2026년 12월 7일 코히어 트랜스크라이브 2 모델군을 공개하며 Hugging Face에 Apache 2.0 라이선스로 오픈웨이트 가중치를 배포하고, 코히어 Audio Transcriptions API 및 전용 Model Vault 배포 환경을 함께 제공했다.[1][3][4][5][6] 두 모델은 동일한 API 요청 형식을 공유하며, `cohere-transcribe-2.0`(20억 매개변수)은 회의·통화·소음·원거리 녹음 등 고정밀 전사에, `cohere-transcribe-2.0-nano`(4억 5,000만 매개변수, 기술 보고서 초록은 0.5B로 반올림 표기)는 노트북·스마트폰·엣지 기기 및 대량 처리 환경에 맞춰 설계되었다.[2][3][7]

## 코히어 트랜스크라이브 2의 지원 언어, 기능 및 제한 사항

코히어 트랜스크라이브 2와 Nano 모델은 영어, 프랑스어, 독일어, 이탈리아어, 스페인어, 포르투갈어, 그리스어, 네덜란드어, 폴란드어, 중국어(표준어), 일본어, 한국어, 베트남어, 아랍어 등 14개 언어를 지원한다.[3] API는 최대 25 MB 크기의 FLAC, MP3, MPEG, MPGA, OGG, WAV 오디오 파일을 입력으로 받는다.[3]

1세대 `cohere-transcribe-03-2026` 대비 추가된 핵심 기능은 별도 강제 정렬기 없이 전사와 동일한 인코더 패스에서 10 ms 해상도로 산출하는 단어별 시작·종료 타임스탬프, 언어 자동 판별(`language=auto`), 발화를 그대로 옮기는 `verbatim` 모드와 군더더기 표현을 정리하는 `clean` 모드 선택이다.[2][7] 인코더의 타임스탬프 헤드는 단독 강제 정렬기(forced aligner)로도 동작할 수 있다.[7] 다만 공식 전사 문서 기준으로 화자 분리(speaker diarization)와 음성 번역 기능은 지원하지 않는다.[3]

## 코히어 트랜스크라이브 2의 발표 성능과 처리량

코히어가 2026년 12월 7일 블로그와 기술 보고서에서 발표한 Hugging Face Open ASR 리더보드 영어 7개 데이터셋 평균 단어 오류율(word error rate, WER)은 `cohere-transcribe-2.0`이 4.39%로, 이전 모델 `cohere-transcribe-03-2026`(6.26%) 대비 1.87%포인트 낮아져 영어 오류를 30% 줄였다.[1][2] 4분의 1 크기인 `cohere-transcribe-2.0-nano`의 영어 평균 WER은 5.22%로 보고되었다.[1][2]

유럽 6개 언어 평균 WER은 기본 모델 2.55%, Nano 3.77%였으며, FLEURS 14개 언어 평균 WER은 기본 모델 2.99%로 제시되었다.[1] 기술 보고서는 vLLM의 packed-frame 인코더 실행을 통해 단어별 타임스탬프를 지원하는 경쟁 오픈 ASR 모델 대비 4~7배의 처리량을 달성했다고 밝혔다.[7] 언어별 평가지표가 다르므로 영어 WER 수치를 한국어 전사 정확도에 그대로 적용할 수는 없다.[1][3]

## 코히어 트랜스크라이브 2의 2026년 12월 기준 미확인 사항

2026년 12월 8일 기준 공개된 정확도, 강제 정렬(FA-Bench) 순위 및 vLLM 처리량 수치는 모두 코히어 개발팀의 자체 발표와 기술 보고서에 근거한다.[1][7] 실제 한국어 서비스 환경과 다양한 마이크 조건별 정확도, 개별 소비자 기기에서의 Nano 지연 시간 및 회사 평가 수치의 제3자 독립 재현 결과는 아직 확인되지 않았다.[1][7]

## 자주 묻는 질문

### 코히어 트랜스크라이브 2 기본 모델과 Nano 모델의 차이는 무엇입니까?

기본 모델(cohere-transcribe-2.0)은 20억 매개변수로 최고 정확도(발표 영어 WER 4.39%)를 지향하며, Nano(cohere-transcribe-2.0-nano)는 4억 5,000만 매개변수(발표 영어 WER 5.22%)로 노트북·모바일·엣지 기기 및 대량 처리에 적합합니다. 14개 언어와 타임스탬프 기능은 동일하게 지원합니다. [1][2][3]

### 한국어 전사와 단어별 타임스탬프는 어디까지 지원됩니까?

두 모델 모두 한국어를 포함한 14개 언어 전사, 언어 자동 감지, verbatim·clean 모드 및 별도 정렬기 없이 10 ms 해상도의 단어별 타임스탬프를 지원합니다. 다만 영어 기준 WER을 한국어에 직접 대입할 수는 없습니다. [2][3][7]

### 화자 분리나 음성 번역 기능도 포함되어 있습니까?

아니요. 코히어 공식 전사 문서에 따르면 트랜스크라이브 모델군은 음성-텍스트 전사 전용이며 화자 분리(speaker diarization)와 음성 번역은 지원하지 않습니다. [3]

### 가중치를 직접 내려받아 자체 서버에서 운영할 수 있습니까?

네. cohere-transcribe-2.0과 cohere-transcribe-2.0-nano 모두 Hugging Face에 Apache 2.0 라이선스로 공개되어 있어 vLLM 등으로 자체 호스팅하거나 코히어 API·Model Vault로 이용할 수 있습니다. [3][5][6][7]

## 인용 문장

- 코히어는 2026년 12월 7일 2B 기본 모델(cohere-transcribe-2.0)과 450M Nano 모델(cohere-transcribe-2.0-nano)을 Apache 2.0 라이선스로 공개했다. [1][3][5][6]
- 코히어 트랜스크라이브 2 모델군은 한국어를 포함한 14개 언어, 자동 언어 감지, verbatim·clean 모드 및 10 ms 단어별 타임스탬프를 지원한다. [2][3][7]
- 코히어 발표 기준 영어 7개 데이터셋 평균 WER은 기본 모델 4.39%, Nano 5.22%이며 이전 모델(cohere-transcribe-03-2026)은 6.26%였다. [1][2]
- 코히어 기술 보고서는 vLLM 환경에서 단어별 타임스탬프를 지원하는 경쟁 오픈 ASR 모델 대비 4~7배 처리량과 단독 강제 정렬 기능을 보고했다. [7]
- 코히어 Audio Transcriptions API는 최대 25 MB의 FLAC, MP3, MPEG, MPGA, OGG, WAV 오디오 파일을 지원한다. [3]

## 연표

- 2026-03-01: 코히어가 1세대 2B 자동 음성 인식 모델 cohere-transcribe-03-2026을 공개한다. [3]
- 2026-07-01: 코히어가 아랍어 특화 파인튜닝 모델 cohere-transcribe-arabic-07-2026을 공개한다. [3]
- 2026-12-07: 코히어가 단어별 타임스탬프와 자동 언어 감지를 지원하는 Cohere Transcribe 2(2B) 및 Nano(450M)를 Apache 2.0으로 공개한다. [1][2][7]

## 출처

1. Cohere Transcribe 2: Open-Weight Speech Recognition. Cohere. 게시일 2026-12-07. https://cohere.com/blog/transcribe-2 (확인일 2026-12-08; tier 3: official site)
2. Announcing Cohere Transcribe 2 and Transcribe 2 Nano. Cohere Documentation. 게시일 2026-12-07. https://docs.cohere.com/v1/changelog/transcribe-2 (확인일 2026-12-08; tier 3: official site)
3. Cohere Transcribe Speech Recognition Models. Cohere Documentation. 게시일 2026-12-07. https://docs.cohere.com/v2/docs/transcribe (확인일 2026-12-08; tier 3: official site)
4. An Overview of Cohere's Models. Cohere Documentation. 게시일 2026-12-07. https://docs.cohere.com/v2/docs/models (확인일 2026-12-08; tier 3: official site)
5. CohereLabs/cohere-transcribe-2.0 Model Card. Cohere Labs (Hugging Face). 게시일 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0 (확인일 2026-12-08; tier 3: official site)
6. CohereLabs/cohere-transcribe-2.0-nano Model Card. Cohere Labs (Hugging Face). 게시일 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano (확인일 2026-12-08; tier 3: official site)
7. Cohere Transcribe 2.0: robust speech recognition with timestamps. Cohere Research. 게시일 2026-12-07. https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07 (확인일 2026-12-08; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "코히어 트랜스크라이브 2 (Cohere Transcribe 2)." 버전 76da41d8, 2026-12-08. https://mimirwiki.com/ko/wiki/cohere-transcribe-2
---

Canonical page: [https://mimirwiki.com/ko/wiki/cohere-transcribe-2](https://mimirwiki.com/ko/wiki/cohere-transcribe-2)
