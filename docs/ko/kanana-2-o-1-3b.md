---
title: "카나나-2-o-1.3b (Kanana-2-o-1.3b)"
subtitle: "카카오가 공개한 텍스트·이미지·음성 입력 기반 경량 온디바이스 옴니모달 AI 모델"
canonical_url: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b
language: ko
page_class: entity
revision_sha256: a488218acb123cfc1147f2843460f54ac33b809bf45c9c84ea343e62dbb5c725
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b.md
  txt: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b.txt
  json: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b.json
  jsonld: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/kanana-2-o-1-3b
  ja: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b
  zh: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b
  es: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b
  de: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b
  fr: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b
  pt: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b
  ru: https://mimirwiki.com/ru/wiki/kanana-2-o-1-3b
  it: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b
  hi: https://mimirwiki.com/hi/wiki/kanana-2-o-1-3b
  ar: https://mimirwiki.com/ar/wiki/kanana-2-o-1-3b
---

> Canonical page: [https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b](https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b)

# 카나나-2-o-1.3b (Kanana-2-o-1.3b)

> 카나나-2-o-1.3b(Kanana-2-o-1.3b)는 카카오가 2026년 12월 11일 4비트 양자화(W4A16) 버전 및 추론 가속용 DFlash2 보조 모델과 함께 공개한 온디바이스 옴니모달 모델이다. 1.29B 언어 모델에 소형 비전·오디오 인코더를 결합해 총 1.53B 파라미터로 구성되며, 실시간 한·영 음성 전사·번역, 최대 7인·20분 화자 구분 전사, 텍스트·음성 기반 도구 호출을 지원한다.

카나나-2-o-1.3b(Kanana-2-o-1.3b)는 카카오가 2026년 12월 11일 허깅페이스(Hugging Face)에 카나나 오픈 라이선스로 공개한 경량 온디바이스 옴니모달(omnimodal) AI 모델이다. 언어·시각·음성 모듈을 합쳐 총 약 15억 3,000만(1.53B) 파라미터 규모로, 한국어와 영어의 텍스트·이미지·음성 입력을 함께 이해해 텍스트로 응답한다.

**다른 이름:** Kanana-2-o-1.3b, 카카오 카나나-2-o-1.3b

## 핵심 정보

- **개발사:** 카카오(Kakao Corp.) [1]
- **공개일:** 2026-12-11 (허깅페이스) [1]
- **총 파라미터 수:** 1.53B (언어 1.29B + 비전·오디오 인코더) [3]
- **입출력 방식:** 텍스트·이미지·오디오 입력 / 텍스트 출력 [3]
- **라이선스:** 카나나 오픈 라이선스 (조건부 상업 이용) [4]

## 기본 정보

- **모델명:** 카나나-2-o-1.3b (Kanana-2-o-1.3b) [3]
- **개발사:** 카카오(Kakao Corp.) [1]
- **공개일:** 2026-12-11 [1]
- **지원 언어:** 한국어, 영어 [3]
- **총 파라미터:** 1.53B (언어 1.29B, 인코더·프로젝터 238.5M) [3]
- **공개 배포본:** 기본(BF16), 4비트 양자화(W4A16), DFlash2 보조 모델 [1]
- **다화자 음성 인식:** 최대 7인, 최대 20분 (화자·타임스탬프) [3]
- **라이선스:** 카나나 오픈 라이선스 (2025-07-17 표기) [4]
- **배포 저장소:** huggingface.co/kakaocorp/kanana-2-o-1.3b [3]

## 카나나-2-o-1.3b의 아키텍처와 공개 배포본

카카오는 2026년 10월 'if(kakao)26'에서 자체 옴니모달 구성 요소 공개 계획을 밝히고 10월 비전 인코더, 12월 오디오 인코더를 순차 공개한 데 이어 2026년 12월 11일 허깅페이스에 카나나-2-o-1.3b를 공개했다.[1][2][3] 사진이나 음성 데이터를 외부 서버로 보내지 않고 스마트폰 등 자원이 제한된 기기 안에서 추론하도록 설계됐으며 5개 모듈을 합쳐 총 1.53B 파라미터로 구성된다.[1][3]

| 구성 요소 | 모듈명 | 파라미터 수 |
| --- | --- | --- |
| 언어 모델 | kanana-2-1.3b-instruct | 1.29B |
| 비전 인코더 | kanana-2-vision-encoder-tiny | 98.7M |
| 비전 프로젝터 | 2x2 패치 병합기(MLP) | 6.8M |
| 오디오 인코더 | kanana-2-audio-encoder-tiny | 122M |
| 오디오 프로젝터 | 1-D C-Abstractor | 11M |
| 합계 | Kanana-2-o-1.3b | 1.53B |

카카오는 기본 BF16 가중치와 함께 메모리 사용량을 약 3분의 1 수준으로 줄인 4비트 양자화 브랜치(`w4a16`)와 추론 속도를 높이는 투기적 디코딩(speculative decoding)용 보조 모델 브랜치(`dflash2`)도 함께 배포했다.[1][3][5][6]

## 카나나-2-o-1.3b의 옴니모달 기능과 음성 처리

카나나-2-o-1.3b는 단일 요청 안에서 텍스트·이미지·음성 입력을 함께 처리해 한국어와 영어 텍스트로 답변을 생성한다.[1][3] 예를 들어 안내문 사진을 제시하며 음성으로 질문하면 이미지 내용과 발화를 동시에 해석해 답하거나, 오디오 클립에 대한 텍스트 지시를 수행할 수 있다.[1][3]

공식 허깅페이스 모델 카드에 따르면 카나나-2-o-1.3b는 음성이 입력되는 도중 짧은 단위로 텍스트를 출력하는 실시간 음성 전사(streaming STT) 및 한·영 번역, 최대 7인·최대 20분 녹음에 대해 화자 표기와 타임스탬프를 붙이는 다화자 음성 인식(multi-speaker ASR), 오픈AI 도구(tools) 인터페이스 기반의 텍스트·음성 도구 호출을 지원한다.[3] 실행 환경으로는 허깅페이스 트랜스포머스(`trust_remote_code=True`)와 vLLM 배포가 안내돼 있다.[3]

## 카나나-2-o-1.3b의 성능 평가와 한국어 음성 벤치마크

카카오는 2026년 12월 11일 발표에서 6개 영역 52개 벤치마크 비교 평가 결과 카나나-2-o-1.3b가 한국어 이미지 영역 평균 74.1점(카카오 비교 기준 네이버 'HyperCLOVAX-SEED-Omni-8B' 대비 13.1점 높음), 한국어 오디오 영역 평균 65.6점(크래프톤 'Raon-Speech-9B' 대비 0.3점 높음)을 기록했다고 밝혔다.[1]

공식 모델 카드는 한국어 음성 평가 설계와 관련해 연구 논문 두 편을 인용한다. KVoiceBench·KOpenAudioBench·KMMAU 논문(arXiv:2605.27984)은 한국어 음성 질의응답과 오디오 이해용 표본 12,345건을 구축했고, EMNLP 2026 본회의 채택 논문인 KoALa-Bench(arXiv:2604.19782)는 음성 이해·충실도 6개 과제와 한국 문화·수능 듣기 문항을 평가한다.[3][7][8]

## 카나나-2-o-1.3b의 라이선스 조건과 미확인 사항

카나나-2-o-1.3b에는 카나나 오픈 라이선스(원문 표기 2025년 7월 17일)가 적용된다.[4] 이 라이선스는 카카오 책임 있는 AI 가이드라인 준수, 고지문 유지, 수정 표시, 관련 화면·문서 내 'Powered by Kanana' 표기를 조건으로 비독점적·무상 이용·수정·재배포를 허용한다.[4] 다만 제4.1조에 따라 API·클라우드 등 원격 접속 형태로 제3자에게 제공·재판매하거나, 제3자 대상 시스템 통합(SI)·온프레미스 솔루션에 포함하거나, 온디바이스 제품에 탑재해 제3자에게 제공·재판매하려면 카카오의 별도 상업 라이선스가 필요하다. 제4.1조에 해당하지 않는 자체 서비스 개발·운영은 제4.2조에 따라 별도 상업 라이선스 없이 허용되며, 카카오는 모델 출력물에 대한 권리를 주장하지 않는다.[4]

2026년 12월 12일 기준 스마트폰 기기별 실제 추론 속도·메모리·배터리 사용량의 독립 측정치, 장시간 녹음과 한국어 방언에서의 실제 인식 품질, 개별 사업 모델의 상업 라이선스 해당 여부는 확인되지 않았다.[1][3][4]

## 자주 묻는 질문

### 카나나-2-o-1.3b는 어떤 입력과 출력을 지원하나요?

한국어와 영어로 텍스트, 이미지, 음성을 단독 또는 복합 입력받아 텍스트로 응답합니다. 사진·문서 이해, 실시간 음성 전사 및 한·영 번역, 다화자 받아쓰기, 텍스트·음성 기반 도구 호출을 지원합니다. [1][3]

### 기기 내(온디바이스) 실행을 위해 어떤 배포본이 함께 공개됐나요?

총 1.53B 파라미터의 기본 BF16 가중치 외에 메모리 사용량을 약 3분의 1로 줄인 4비트 양자화(W4A16) 브랜치와 추론 가속용 투기적 디코딩 보조 모델(DFlash2) 브랜치가 함께 공개됐습니다. [1][5][6]

### 다화자 음성 인식 기능의 지원 범위는 어느 정도인가요?

공식 허깅페이스 모델 카드에 따르면 최대 7명의 화자와 최대 20분 길이의 대화 녹음에 대해 화자 표기와 타임스탬프를 포함한 전사를 지원합니다. [3]

### 카나나 오픈 라이선스로 상업적 이용이 가능한가요?

조건부로 가능합니다. 제4.2조에 따라 표기·금지행위 조항을 지키면 자체 서비스 개발·운영에는 별도 상업 라이선스 없이 쓸 수 있습니다. 다만 제4.1조에 따라 API·클라우드 제공, SI·온프레미스 납품, 온디바이스 탑재 제품 형태로 제3자에게 제공하거나 재판매하려면 카카오의 별도 상업 라이선스가 필요합니다. [4]

### 카나나-2-o-1.3b의 한국어 음성 평가는 어떤 벤치마크를 참조하나요?

카카오는 6개 영역 52개 벤치마크(한국어 이미지 평균 74.1점, 한국어 오디오 평균 65.6점) 평가 결과를 공개했으며, 공식 모델 카드에서는 KVoiceBench·KOpenAudioBench·KMMAU(arXiv:2605.27984)와 KoALa-Bench(arXiv:2604.19782) 논문을 인용합니다. [1][3][7][8]

## 인용 문장

- 카카오는 2026년 12월 11일 텍스트·이미지·음성을 입력받아 텍스트로 응답하는 온디바이스 옴니모달 모델 카나나-2-o-1.3b를 허깅페이스에 공개했다. [1][3]
- 카나나-2-o-1.3b는 1.29B 언어 모델(kanana-2-1.3b-instruct)에 비전 인코더(98.7M), 오디오 인코더(122M)와 프로젝터를 결합해 총 1.53B 파라미터로 구성된다. [3]
- 카카오는 기본 BF16 가중치와 함께 메모리 사용량을 약 3분의 1로 줄인 4비트 양자화(W4A16) 버전과 추론 가속용 DFlash2 보조 모델을 함께 배포했다. [1][5][6]
- 카나나-2-o-1.3b는 실시간 한·영 음성 전사·번역과 최대 7인·20분 녹음의 화자 구분 전사를 지원한다. [3]
- 카카오의 6개 영역 52개 벤치마크 평가에서 카나나-2-o-1.3b는 한국어 이미지 평균 74.1점, 한국어 오디오 평균 65.6점을 기록했다. [1]
- 카나나 오픈 라이선스는 자체 서비스 개발·운영을 허용하지만, API·클라우드·SI·온프레미스·온디바이스 임베디드 형태의 제3자 제공·재판매에는 카카오의 별도 상업 라이선스를 요구한다. [4]

## 연표

- 2025-07-17: 카나나 모델 배포에 적용되는 카나나 오픈 라이선스 약관이 작성된다. [4]
- 2026-10: 카카오가 if(kakao)26에서 옴니모달 모델 구성 요소 공개 계획을 밝히고 비전 인코더를 공개한다. [1]
- 2026-12: 카카오가 통합 옴니모달 모델 공개에 앞서 자체 오디오 인코더를 공개한다. [1]
- 2026-12-11: 카카오가 허깅페이스에 카나나-2-o-1.3b(BF16·W4A16·DFlash2)를 공개하고 기술 블로그 개발기를 게시한다. [1][2][3]

## 출처

1. 카카오, 온디바이스 옴니모달 AI 모델 오픈소스 공개…기기에서 텍스트·이미지·음성 이해. Kakao Corp.. 게시일 2026-12-11. https://www.kakaocorp.com/page/detail/12224?lang=KOR (확인일 2026-12-12; tier 3: official site)
2. 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기. Kakao Tech. 게시일 2026-12-11. https://tech.kakao.com/posts/853 (확인일 2026-12-12; tier 3: official site)
3. kakaocorp/kanana-2-o-1.3b Model Card. Kakao Corp. (Hugging Face). 게시일 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b (확인일 2026-12-12; tier 3: official site)
4. Kanana Open License Agreement. Kakao Corp.. 게시일 2025-07-17. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/raw/main/LICENSE (확인일 2026-12-12; tier 3: official site)
5. kakaocorp/kanana-2-o-1.3b (w4a16 branch). Kakao Corp. (Hugging Face). 게시일 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/w4a16 (확인일 2026-12-12; tier 3: official site)
6. kakaocorp/kanana-2-o-1.3b (dflash2 branch). Kakao Corp. (Hugging Face). 게시일 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/dflash2 (확인일 2026-12-12; tier 3: official site)
7. KVoiceBench, KOpenAudioBench, and KMMAU: Agent-Driven Korean Speech Benchmarks for Evaluating SpeechLMs. arXiv. 게시일 2026-05-27. https://arxiv.org/abs/2605.27984 (확인일 2026-12-12; tier 2: academic or news)
8. KoALa-Bench: Evaluating Large Audio Language Models on Korean Speech Understanding and Faithfulness. arXiv. 게시일 2026-03-30. https://arxiv.org/abs/2604.19782 (확인일 2026-12-12; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "카나나-2-o-1.3b (Kanana-2-o-1.3b)." 버전 a488218a, 2026-12-12. https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b
---

Canonical page: [https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b](https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b)
