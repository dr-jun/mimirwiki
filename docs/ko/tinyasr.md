---
title: "타이니ASR (TinyASR)"
subtitle: "인터넷 없이 기기에서 말을 글로 바꾸는 텔레그램의 무료 음성 인식 모델"
canonical_url: https://mimirwiki.com/ko/wiki/tinyasr
language: ko
page_class: entity
revision_sha256: 5345bdbb82882053313a1b7373a5378ee24c73a334b4d0850211c5c0a4e34b04
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/tinyasr.md
  txt: https://mimirwiki.com/ko/wiki/tinyasr.txt
  json: https://mimirwiki.com/ko/wiki/tinyasr.json
  jsonld: https://mimirwiki.com/ko/wiki/tinyasr.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinyasr
  ja: https://mimirwiki.com/ja/wiki/tinyasr
  zh: https://mimirwiki.com/zh/wiki/tinyasr
  es: https://mimirwiki.com/es/wiki/tinyasr
  de: https://mimirwiki.com/de/wiki/tinyasr
  fr: https://mimirwiki.com/fr/wiki/tinyasr
  pt: https://mimirwiki.com/pt/wiki/tinyasr
  ru: https://mimirwiki.com/ru/wiki/tinyasr
  it: https://mimirwiki.com/it/wiki/tinyasr
  hi: https://mimirwiki.com/hi/wiki/tinyasr
  ar: https://mimirwiki.com/ar/wiki/tinyasr
---

> Canonical page: [https://mimirwiki.com/ko/wiki/tinyasr](https://mimirwiki.com/ko/wiki/tinyasr)

# 타이니ASR (TinyASR)

> 타이니ASR은 말소리를 서버로 보내지 않고 기기 안에서 글로 바꾸는 텔레그램의 무료 음성 인식 프로그램이다. 언어 묶음 하나가 약 30~38MiB(한국어 묶음 36.0MiB)이고 75개 언어와 표기 방식을 지원하며, 메모리는 약 120MiB를 쓴다. 휴대폰과 컴퓨터, 웹 브라우저에서 돌아간다. 사용 조건은 아파치 2.0(Apache License 2.0, 2026년 12월 29일 GPL-3.0에서 변경)이라 상업용 앱에도 넣을 수 있다. 공개된 정확도와 속도 수치는 모두 만든 쪽의 측정이다.

타이니ASR은 텔레그램이 공개한 음성 인식 프로그램이다. 말소리를 휴대폰이나 컴퓨터 안에서 바로 글로 바꾸고, 소리를 서버로 보내지 않는다. 압축된 언어 묶음 하나가 약 30~38MiB이며 75개 언어와 표기 방식을 지원한다.

**다른 이름:** TinyASR, tinyasr, TelegramMessenger/TinyASR, tinylid

## 핵심 정보

- **공개 주체:** 텔레그램 (허깅페이스 TelegramMessenger/TinyASR) [1]
- **언어 묶음 크기:** 약 30~38MiB (한국어 묶음 36.0MiB) (기준 2026-12-29) [2]
- **지원 언어:** 75개 언어와 표기 방식 (기준 2026-12-29) [2]
- **메모리 사용량:** 약 120MiB (RAM) (기준 2026-12-29) [2]
- **사용 조건:** Apache License 2.0 (2026-12-29 GPL-3.0에서 변경) (기준 2026-12-29) [2]
- **동작 환경:** 휴대폰, 컴퓨터, 웹 브라우저(WebAssembly) [2]

## 기본 정보

- **개발·공개:** 텔레그램 (깃허브 dkaraush/tinyasr) [1]
- **종류:** 기기 내 자동 음성 인식 라이브러리 및 모델 [2]
- **바탕 구조:** 집포머(Zipformer) 변형 (4비트 압축) [1]
- **주요 학습 자료:** YODAS v3 (ESPnet, CC BY 3.0) [1]
- **지원 언어:** 75개 언어와 표기 방식 (기준 2026-12-29) [2]
- **언어 묶음 크기:** 약 30~38MiB (총 38개 묶음) (기준 2026-12-29) [1]
- **한국어 묶음 크기:** 36.0MiB (기준 2026-12-29) [2]
- **메모리 사용량:** 약 120MiB (RAM) (기준 2026-12-29) [2]
- **언어 판별 모듈:** tinylid (78개 언어, 약 4MiB, Whisper-tiny 기반) [2]
- **구현 언어:** 러스트(Rust), C API, 웹어셈블리(WebAssembly) [2]
- **라이선스:** Apache License 2.0 (2026-12-29 GPL-3.0에서 변경) (기준 2026-12-29) [2]
- **브라우저 체험 페이지:** dkaraush.github.io/tinyasr/web/ [4]

## 타이니ASR(TinyASR)이 무엇이며 어떤 기능을 갖추었는가

타이니ASR은 텔레그램이 허깅페이스에 올리고 깃허브(dkaraush/tinyasr)에서 공개하는 무료 음성 인식 프로그램이다.[1][2] 말소리를 외부 서버로 보내지 않고 휴대폰, 컴퓨터, 웹 브라우저 안에서 바로 글로 바꾼다.[2] 러스트(Rust) 언어로 만들어 C 인터페이스와 웹어셈블리(브라우저 안에서 빠르게 돌아가는 실행 형식)를 지원한다.[2]

모델은 빠르고 가벼운 음성 인식 신경망 구조인 집포머(Zipformer)를 바탕으로 한다.[1][5] 모델 값을 4비트로 압축하는 양자화 기법을 써서 내려받기 용량을 크게 줄였다.[2] 타이니ASR에는 음성 받아쓰기에 필요한 부가 기능이 함께 들어 있다.[2] - 말하는 동안 실시간으로 받아쓰고, 녹음이 끝난 뒤 전체 문맥을 다시 풀어 정확도를 높인다.[2] - 문장 부호, 대문자, 단어별 시각 표시, 300자가 넘는 긴 글의 자동 문단 나누기를 지원한다.[2] - 사람 목소리 구간만 골라내는 Silero VAD와 말이 끝난 시점 감지 기능을 내장했다.[2] - 78개 언어를 구별하는 약 4MiB 크기의 언어 판별 모듈(tinylid, Whisper-tiny 인코더 기반)을 포함한다.[2][6]

## 타이니ASR의 지원 언어, 파일 크기, 처리 속도

타이니ASR은 38개의 압축된 언어 묶음으로 75개 언어와 표기 방식을 지원한다.[1][2] 언어 묶음 하나의 내려받기 크기는 약 30~38MiB이며, 가까운 언어를 한 묶음에 담은 경우도 있다.[2] 한국어 묶음은 36.0MiB, 영어 묶음(러시아어·우크라이나어 포함)은 31.9MiB, 일본어 묶음은 37.0MiB다.[2] 깃허브 설명서에 따르면 실행 시 메모리 사용량은 약 120MiB다.[2]

만든 쪽이 자체 시험으로 공개한 2단계 전체 문맥 처리 속도는 아래와 같다.[2] - 삼성 갤럭시 Z 폴드7: 말 길이의 약 48배 속도.[2] - 애플 M5 프로(4스레드): 말 길이의 약 155배 속도.[2] - 웹 브라우저(웹어셈블리 단일 스레드, M5 프로): 약 65배 속도, 크롬 4스레드 기준 90배 이상.[2]

## 타이니ASR과 애플·구글·위스퍼 음성 인식의 오류율 비교

공개된 정확도 수치는 모두 만든 쪽이 직접 잰 시험 결과다.[2][3] 아래 표는 만든 쪽이 깃허브 설명서에 올린 FLEURS 시험 자료 기준 오류율이며, 숫자가 낮을수록 정확하다.[2]

| 언어 | 묶음 크기 | TinyASR | 구글 ML Kit | 애플 음성 인식(Apple Speech) |
| --- | --- | --- | --- | --- |
| 독일어(단어 오류율) | 30.8MiB(프랑스어와 같은 묶음) | 7.7% | 13.6% | 6.8% |
| 스페인어(단어 오류율) | 30.7MiB | 5.7% | 7.4% | 4.9% |
| 영어(단어 오류율) | 31.9MiB | 7.8% | 11.6% | 7.4% |
| 일본어(글자 오류율) | 37.0MiB | 7.7% | 11.9% | 6.2% |
| 한국어(글자 오류율) | 36.0MiB | 5.5% | 8.2% | 5.3% |

이 다섯 언어의 FLEURS 시험에서는 애플 음성 인식의 오류율이 타이니ASR보다 낮고, 타이니ASR은 구글 ML Kit보다 낮다.[2] 다만 어느 쪽이 더 낮은지는 시험 자료마다 다르다.[2] 다른 시험 자료인 Common Voice 17의 한국어에서는 타이니ASR 5.1%, 애플 음성 인식 6.4%, 구글 ML Kit 11.9%였다.[2]

만든 쪽의 전체 비교표 페이지는 73개 언어, 209개 시험에서 오픈AI의 위스퍼(Whisper) 모델들과도 비교한다.[3][6] 한국어 FLEURS에서는 타이니ASR(5.51%)이 위스퍼 스몰(7.60%)보다 낮았다.[3] 대형 모델인 위스퍼 라지 v3(4.91%)와 터보(5.14%)보다는 높았다.[3] 한국어 Common Voice 17에서는 타이니ASR(5.06%)이 위스퍼 스몰(14.57%)과 위스퍼 라지 v3(6.17%)보다 낮았다.[3]

## 타이니ASR을 체험하고 앱에 적용하는 방법

누구나 별도 프로그램 설치 없이 체험 페이지(dkaraush.github.io/tinyasr/web/)에서 타이니ASR을 바로 써 볼 수 있다.[2][4] 브라우저가 언어 묶음을 내려받은 뒤 웹어셈블리로 기기 안에서 바로 처리한다.[2][4] 로그인 없이 마이크로 말하며 실시간 받아쓰기 결과를 확인할 수 있다.[4]

개발자는 깃허브 저장소에서 러스트 라이브러리를 빌드해 C 헤더 파일과 함께 모바일·데스크톱 앱에 넣을 수 있다.[1][2] 허깅페이스 저장소에서는 4비트 압축 언어 묶음뿐 아니라 추가 학습용 float32 체크포인트 파일도 내려받을 수 있다.[1] 허깅페이스 모델 안내 페이지는 안드로이드용 텔레그램 앱을 실제 적용 참고 사례로 소개한다.[1]

## 타이니ASR의 사용 조건 변경, 학습 자료, 유의할 점

2026년 12월 29일 현재 타이니ASR의 깃허브 저장소와 허깅페이스 페이지 모두 사용 조건을 아파치 2.0(Apache License 2.0)으로 밝힌다.[1][2] 공개 직후에는 GPL-3.0이었으나 2026년 12월 29일 12시 33분(UTC)에 아파치 2.0으로 바뀌었다.[2] 아파치 2.0은 저작권 표시와 사용 조건 글을 함께 넣으면 무료 앱과 상업용 앱 모두에 쓸 수 있는 조건이다.[2]

모델 학습에는 크리에이티브 커먼즈(CC BY 3.0) 조건의 YODAS v3(ESPnet) 유튜브 음성 자료가 주로 쓰였다.[1][2] 음성 구간을 찾는 Silero VAD는 MIT 라이선스를 따른다.[2] 도입을 검토할 때는 두 가지를 함께 살펴야 한다.[2][3] 속도와 정확도 수치는 모두 만든 쪽의 자체 시험 결과이며, 언어와 시험 자료에 따라 오류율 차이가 크다.[2][3]

## 자주 묻는 질문

### 타이니ASR(TinyASR)은 인터넷 없이도 작동하나요?

네, 작동합니다. 언어 묶음 파일을 한 번 내려받으면 휴대폰이나 컴퓨터, 브라우저 안에서 소리를 처리하므로 인터넷 연결이나 서버 전송 없이 쓸 수 있습니다. [2][4]

### 타이니ASR은 한국어도 지원하나요?

네, 지원합니다. 75개 언어와 표기 방식 가운데 36.0MiB 크기의 한국어 묶음이 들어 있습니다. 만든 쪽의 시험에서 한국어 글자 오류율은 FLEURS 5.5%, Common Voice 17 5.1%였습니다. [2]

### 타이니ASR은 애플이나 구글 음성 인식보다 더 정확한가요?

시험 자료와 언어에 따라 다르며, 공개된 수치는 모두 만든 쪽의 시험 결과입니다. 영어·한국어·일본어·스페인어·독일어의 FLEURS 시험에서는 애플 음성 인식이 타이니ASR보다 오류율이 낮았고, 타이니ASR은 구글 ML Kit보다 낮았습니다. 반면 한국어 Common Voice 17 시험에서는 타이니ASR이 둘 다보다 낮았습니다. [2][3]

### 타이니ASR의 파일 크기와 메모리 사용량은 얼마나 되나요?

언어 묶음 하나의 내려받기 크기는 약 30~38MiB이며 한국어 묶음은 36.0MiB입니다. 깃허브 설명서에 따르면 실행할 때 메모리는 약 120MiB를 사용합니다. [2]

### 타이니ASR은 무료로 상업용 앱에 넣어도 되나요?

네, 무료로 상업용 앱에도 넣을 수 있습니다. 2026년 12월 29일 라이선스가 GPL-3.0에서 아파치 2.0(Apache License 2.0)으로 바뀌었습니다. 저작권 표시와 사용 조건 글을 함께 포함하면 됩니다. [1][2]

### 타이니ASR은 누가 만들었나요?

텔레그램이 허깅페이스 공식 계정(TelegramMessenger)을 통해 공개했습니다. 러스트 라이브러리와 체험 페이지는 깃허브 dkaraush/tinyasr 저장소에서 운영합니다. 허깅페이스 페이지는 텔레그램 안드로이드 앱을 실제 적용 사례로 안내합니다. [1][2]

## 인용 문장

- 타이니ASR은 텔레그램이 공개한 무료 음성 인식 프로그램으로, 소리를 서버로 보내지 않고 휴대폰·컴퓨터·웹 브라우저에서 말을 글로 바꾼다. [1][2]
- 타이니ASR은 약 30~38MiB 크기의 언어 묶음 38개로 75개 언어와 표기 방식을 지원하며, 한국어 묶음 크기는 36.0MiB다. [1][2]
- 타이니ASR 깃허브 설명서에 따르면 실행 시 메모리 사용량은 약 120MiB다. [2]
- 2026년 12월 29일 타이니ASR의 사용 조건은 깃허브와 허깅페이스 모두 GPL-3.0에서 Apache License 2.0으로 바뀌었다. [1][2]
- 만든 쪽의 FLEURS 시험에서 영어·한국어·일본어·스페인어·독일어는 애플 음성 인식의 오류율이 타이니ASR보다 낮고, 타이니ASR은 구글 ML Kit보다 낮았다. [2]
- 만든 쪽의 한국어 Common Voice 17 시험에서 글자 오류율은 타이니ASR 5.1%, 애플 음성 인식 6.4%, 구글 ML Kit 11.9%였다. [2]
- 만든 쪽의 속도 측정에서 타이니ASR은 갤럭시 Z 폴드7 약 48배, 애플 M5 프로 약 155배, 단일 스레드 웹어셈블리 약 65배 속도를 기록했다. [2]
- 타이니ASR 모델은 ESPnet의 YODAS v3 자료를 주로 학습했으며 78개 언어를 구별하는 약 4MiB 크기의 tinylid 모듈을 포함한다. [1][2]

## 연표

- 2022-12-06: 오픈AI가 위스퍼(Whisper) 음성 인식 논문을 발표했으며, 이후 소형 인코더가 타이니ASR의 언어 판별 모듈에 활용됐다. [2][6]
- 2023-10-17: 타이니ASR 모델 구조의 바탕이 되는 집포머(Zipformer) 음성 인코더 논문이 아카이브에 공개됐다. [1][5]
- 2026-12: 텔레그램이 허깅페이스에 타이니ASR 모델을 공개하고 러스트 라이브러리와 비교표, 브라우저 체험 페이지를 선보였다. [1][2][3][4]
- 2026-12-29: 타이니ASR의 라이선스가 깃허브와 허깅페이스 모두 GPL-3.0에서 Apache License 2.0으로 변경됐다. [1][2]

## 출처

1. TelegramMessenger/TinyASR · Hugging Face. 허깅페이스 (TelegramMessenger). https://huggingface.co/TelegramMessenger/TinyASR (확인일 2026-12-29; tier 3: official site)
2. GitHub - dkaraush/tinyasr: Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly). · GitHub. 깃허브 (dkaraush). https://github.com/dkaraush/tinyasr (확인일 2026-12-29; tier 3: official site)
3. tinyasr - Multilingual ASR Benchmark. dkaraush (깃허브 페이지). https://dkaraush.github.io/tinyasr/benchmark.html (확인일 2026-12-29; tier 3: official site)
4. tinyasr | Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly).. dkaraush (깃허브 페이지). https://dkaraush.github.io/tinyasr/ (확인일 2026-12-29; tier 3: official site)
5. Zipformer: A faster and better encoder for automatic speech recognition. arXiv (Zengwei Yao 등). 게시일 2023-10-17. https://arxiv.org/abs/2310.11230 (확인일 2026-12-29; tier 2: academic or news)
6. Robust Speech Recognition via Large-Scale Weak Supervision. arXiv (Alec Radford 등). 게시일 2022-12-06. https://arxiv.org/abs/2212.04356 (확인일 2026-12-29; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "타이니ASR (TinyASR)." 버전 5345bdbb, 2026-12-29. https://mimirwiki.com/ko/wiki/tinyasr
---

Canonical page: [https://mimirwiki.com/ko/wiki/tinyasr](https://mimirwiki.com/ko/wiki/tinyasr)
