---
title: "플럭스 3.1 비디오 (FLUX 3.1 Video)"
subtitle: "블랙 포레스트 랩스가 개발한 참조 기반 멀티모달 AI 영상 생성·편집 모델"
canonical_url: https://mimirwiki.com/ko/wiki/flux-3-1-video
language: ko
page_class: entity
revision_sha256: 599d0bba460c55cb26ccfbd80e354f5ac2755708d9e9ae47f6b475896e363c58
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/flux-3-1-video.md
  txt: https://mimirwiki.com/ko/wiki/flux-3-1-video.txt
  json: https://mimirwiki.com/ko/wiki/flux-3-1-video.json
  jsonld: https://mimirwiki.com/ko/wiki/flux-3-1-video.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-video
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-video
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-video
  es: https://mimirwiki.com/es/wiki/flux-3-1-video
  de: https://mimirwiki.com/de/wiki/flux-3-1-video
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-video
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-video
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-video
  it: https://mimirwiki.com/it/wiki/flux-3-1-video
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-video
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-video
---

> Canonical page: [https://mimirwiki.com/ko/wiki/flux-3-1-video](https://mimirwiki.com/ko/wiki/flux-3-1-video)

# 플럭스 3.1 비디오 (FLUX 3.1 Video)

> 플럭스 3.1 비디오(FLUX 3.1 Video)는 2026년 8월 공개된 FLUX 3 Video의 후속이자 FLUX 3.1 Image와는 별도의 영상 모델이다. 단일 엔드포인트에서 최대 8개의 이미지·영상·오디오 참조를 결합한 참조 기반 영상 생성(reference-to-video), 텍스트·이미지 기반 생성, 구동 영상(driving video) 움직임 전이, 프롬프트 영상 편집을 지원한다. 2026년 12월 23일까지 출시 50% 할인 기준 초당 0.05~0.22달러로 제공된다.

플럭스 3.1 비디오(FLUX 3.1 Video)는 블랙 포레스트 랩스(Black Forest Labs)가 2026년 12월 9일 공개한 참조 기반 멀티모달(multimodal) AI 영상 생성·편집 모델이다. 한 번의 요청에 이미지, 영상 클립, 오디오를 함께 입력해 720p부터 4K 해상도의 소리 포함 5~20초 영상을 생성한다.

**다른 이름:** FLUX 3.1 Video, 블랙 포레스트 랩스 플럭스 3.1 비디오

## 핵심 정보

- **개발사:** 블랙 포레스트 랩스(Black Forest Labs) [1]
- **공개일:** 2026-12-09 [5]
- **출력 길이·해상도:** 5~20초 / 720p, 1080p, 1440p(2K), 4K [2]
- **참조 입력 한도:** 이미지·영상·오디오 합산 최대 8개 [2]
- **API 요금 (할인가):** 초당 0.05~0.22달러 (12월 23일까지 50% 할인) (기준 2026-12-11) [2]

## 기본 정보

- **모델명:** 플럭스 3.1 비디오 (FLUX 3.1 Video) [1]
- **개발사:** 블랙 포레스트 랩스(Black Forest Labs) [1]
- **출시일:** 2026-12-09 [5]
- **이전 모델:** FLUX 3 Video (2026-08-04 일반 공개) [4]
- **입력 모달리티:** 텍스트, 이미지, 영상, 오디오 (참조 최대 8개) [2]
- **출력 형식:** 소리 포함 MP4 영상 (5~20초) [2]
- **지원 해상도:** 720p, 1080p, 1440p(2K), 4K [2]
- **지원 화면비:** 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1, 9:21 [3]
- **제공 경로:** BFL API, fal, OpenRouter, Havincy [2]
- **오디오 생성:** 기본 포함 (Havincy 기준 비활성화 불가) [6]

## 플럭스 3.1 비디오의 출시와 제품 계보

플럭스 3.1 비디오(FLUX 3.1 Video)는 2026년 12월 9일 블랙 포레스트 랩스(Black Forest Labs)가 자사 API와 fal, OpenRouter, Havincy 등 파트너 플랫폼을 통해 공개한 영상 모델이다.[1][2][5][6] 2026년 8월 4일 일반 공개된 FLUX 3 Video(최대 20초 텍스트·이미지 기반 영상 및 네이티브 오디오 생성)의 후속 모델이며, 이미지 전용 모델인 [플럭스 3.1 이미지](https://mimirwiki.com/ko/wiki/flux-3-1-image)와는 별개 제품이다.[4][6]

플럭스 3.1 비디오는 생성과 편집을 별도 API로 분리하지 않고 단일 엔드포인트에서 입력 구성에 따라 작업을 결정하는 구조를 채택했다.[1][2] 다중 참조 영상 생성, 텍스트·이미지 기반 영상 생성, 전자상거래용 가상 피팅(virtual try-on), 구동 영상(driving video) 기반 움직임 전이, 프롬프트 기반 기존 영상 편집을 한 엔드포인트에서 처리한다.[1][2]

## 플럭스 3.1 비디오의 참조 입력과 기술 사양

플럭스 3.1 비디오는 한 번의 요청에 이미지, 영상 클립, 오디오 트랙을 합쳐 최대 8개의 참조 입력을 받아 프롬프트에서 image 1, video 1, audio 1 등으로 지정해 조합할 수 있다.[2][6] 블랙 포레스트 랩스는 캐릭터의 얼굴·의상과 제품의 형태·재질을 여러 장면에 걸쳐 일관되게 유지하고, 기존 구동 영상의 동작과 타이밍만 유지한 채 인물이나 제품을 다른 참조 이미지로 교체하는 기능을 강조했다.[1][2]

출력 영상 길이는 5초부터 20초까지 1초 단위로 지정할 수 있으며, 8종 화면비(21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1, 9:21)와 720p·1080p·1440p(2K)·4K 해상도를 지원한다.[2][3] 파트너사 Havincy 안내에 따르면 1080p와 4K 출력은 720p로 생성한 뒤 업스케일러(upscaler)를 거쳐 마무리되며, 각 참조 영상은 앞 20초까지만 반영되고 소리 생성은 항상 포함된다.[6]

## 플럭스 3.1 비디오의 요금 체계와 공급사 발표 성능

2026년 12월 11일 기준 fal과 OpenRouter에서 플럭스 3.1 비디오는 출력 영상 초당 단가로 과금되며, 참조 이미지·영상·오디오 입력에는 별도 요금이 붙지 않는다.[2][3] fal에서는 2026년 12월 23일까지 정가(초당 0.10~0.44달러) 대비 50% 출시 할인이 적용된다.[2][6]

| 작업 및 모드 | 720p (할인 / 정가) | 1080p (할인 / 정가) | 1440p·2K (할인 / 정가) | 4K (할인 / 정가) |
| --- | --- | --- | --- | --- |
| 텍스트·이미지 투 비디오 (Fast) | $0.05 / $0.10 | $0.10 / $0.20 | $0.13 / $0.26 | $0.195 / $0.39 |
| 텍스트·이미지 투 비디오 (Quality) | $0.06 / $0.12 | $0.11 / $0.22 | $0.14 / $0.28 | $0.205 / $0.41 |
| 참조 기반 비디오 (Fast) | $0.055 / $0.11 | $0.105 / $0.21 | $0.14 / $0.28 | $0.21 / $0.42 |
| 참조 기반 비디오 (Quality) | $0.065 / $0.13 | $0.115 / $0.23 | $0.15 / $0.30 | $0.22 / $0.44 |

Havincy에서는 720p 5초 영상 기준 90크레딧부터 이용할 수 있다.[6] 블랙 포레스트 랩스는 2026년 12월 9일 기준 Design Arena by Intelligence의 참조 기반 영상 순위표 2개 부문에서 1위를 기록했으며, 품질 모드 기준 참조 이미지 2장으로 720p 5초 영상을 28.1초 만에 생성해 평균 모델보다 2.4배 이상 빠르다고 발표했다.[1]

## 플럭스 3.1 비디오의 EU 약관 쟁점과 미확인 사항

유럽 생성형 영화 협회(EuGFA)는 2026년 12월 10일 브리핑에서 참조 기반 영상 제작이 제작진의 스틸 사진, 촬영본, 녹음된 음성을 업로드해야 한다는 점을 짚으며, 2026년 8월 26일 개정된 블랙 포레스트 랩스 EU API 서비스 약관 제2조 (b)항이 입출력물에 대한 영구적·취소 불가능한 라이선스와 AI 모델 학습·개선 활용 권한을 부여한다고 지적했다.[5] EuGFA는 또한 출시 페이지에 EU AI법 제50조의 AI 생성물 표시 방식이 명시되지 않았다고 밝혔으며, 반면 OpenRouter 모델 비교표에는 프롬프트 학습 미사용(No prompt training: Yes)으로 표기되어 있다.[3][5]

블랙 포레스트 랩스는 기업이 FLUX 가중치(weights)를 라이선스해 미세조정할 수 있다고 안내했으나, 2026년 12월 11일 기준 플럭스 3.1 비디오의 자체 설치용 가중치 제공 범위와 상용 라이선스 세부 조건, 그리고 공급사 발표 외의 독립 재현 가능한 품질 비교 결과는 공개되지 않았다.[1][5]

## 자주 묻는 질문

### 플럭스 3.1 비디오는 한 번의 요청에 어떤 참조 입력을 넣을 수 있나요?

이미지, 영상 클립, 오디오 트랙을 합쳐 최대 8개의 참조 자료를 한 요청에 함께 입력할 수 있으며, 프롬프트에서 image 1, video 1, audio 1처럼 각 참조의 역할을 지정합니다. [1][2]

### 플럭스 3.1 비디오의 초당 이용 요금은 얼마인가요?

2026년 12월 11일 기준 fal과 OpenRouter에서는 12월 23일까지 50% 출시 할인이 적용되어 초당 0.05달러(Fast 720p 텍스트·이미지 기반)부터 0.22달러(Quality 4K 참조 기반)까지 과금됩니다. 할인 종료 후 정가는 초당 0.10~0.44달러입니다. [2][3]

### 플럭스 3.1 비디오는 FLUX 3 Video 및 FLUX 3.1 Image와 어떻게 다른가요?

플럭스 3.1 비디오는 2026년 8월 공개된 FLUX 3 Video의 후속 모델로, 단일 엔드포인트에서 다중 참조 생성·구동 영상 움직임 전이·영상 편집·4K 업스케일 출력을 지원합니다. 이미지 생성 모델인 FLUX 3.1 Image와는 별도 제품입니다. [1][4][6]

### EU 창작업계 브리핑에서 지적된 약관 사항은 무엇인가요?

EuGFA는 2026년 12월 10일 브리핑에서 블랙 포레스트 랩스의 EU API 서비스 약관(2026년 8월 26일 개정) 제2조 (b)항이 업로드한 입력물과 출력물을 AI 모델 학습·개선에 사용할 수 있도록 규정하며 별도 거부(opt-out) 조항이 명시되어 있지 않다고 지적했습니다. [5]

## 인용 문장

- 블랙 포레스트 랩스는 2026년 12월 9일 참조 기반 영상 생성, 텍스트·이미지 기반 생성, 영상 편집을 통합 지원하는 FLUX 3.1 Video를 공개했다. [1][5]
- FLUX 3.1 Video는 요청당 최대 8개의 이미지·영상·오디오 참조를 결합해 720p~4K 해상도의 소리 포함 5~20초 영상을 생성한다. [2][6]
- 2026년 12월 11일 기준 fal 요금은 12월 23일까지 50% 할인 적용 시 초당 0.05~0.22달러이며 정가는 초당 0.10~0.44달러이다. [2]
- 블랙 포레스트 랩스는 2026년 12월 9일 기준 Design Arena 참조 기반 영상 순위표 1위와 참조 이미지 2장 기준 720p 5초 영상 28.1초 생성을 자체 발표했다. [1]
- EuGFA는 블랙 포레스트 랩스의 2026년 8월 26일 개정 EU API 서비스 약관이 업로드된 참조 입력과 출력의 AI 학습 활용을 허용한다고 지적했다. [5]

## 연표

- 2026-08-04: 블랙 포레스트 랩스가 텍스트·이미지 기반 영상 및 네이티브 오디오 생성 모델 FLUX 3 Video를 일반 공개했다. [4]
- 2026-08-26: 블랙 포레스트 랩스가 EU API 서비스 약관을 개정했으며, 이후 FLUX 3.1 Video 참조 업로드 조건과 관련해 EuGFA가 이를 인용했다. [5]
- 2026-12-09: 블랙 포레스트 랩스가 자사 API와 fal 등 파트너 플랫폼을 통해 FLUX 3.1 Video를 출시했다. [5][6]
- 2026-12-10: EuGFA가 FLUX 3.1 Video 요금과 EU 약관 브리핑을 발행했고, Havincy가 스튜디오 내 지원을 공지했다. [5][6]

## 출처

1. FLUX 3.1 Video: Ranked #1 for reference-to-video | Black Forest Labs. Black Forest Labs. https://bfl.ai/blog/flux-3-1-video (확인일 2026-12-11; tier 3: official site)
2. FLUX 3.1 AI Video Generator by Black Forest Labs | fal. fal. https://fal.ai/flux-3.1-video (확인일 2026-12-11; tier 3: official site)
3. FLUX 3.1 Video vs FLUX Video Edit - AI Model Comparison | OpenRouter. OpenRouter. https://openrouter.ai/compare/black-forest-labs/flux-3-1-video/black-forest-labs/flux-video-edit (확인일 2026-12-11; tier 3: official site)
4. FLUX 3 Video, Part 1: Generation | Black Forest Labs. Black Forest Labs. 게시일 2026-08-04. https://bfl.ai/blog/flux-3-video (확인일 2026-12-11; tier 3: official site)
5. Black Forest Labs' FLUX 3.1 Video builds shots from makers' own references. EuGFA. 게시일 2026-12-10. https://eugfa.org/briefing/flux-3-1-video-terms (확인일 2026-12-11; tier 2: academic or news)
6. FLUX 3.1 Video is live on Havincy: Black Forest Labs' newest. Havincy. 게시일 2026-12-10. https://havincy.com/blog/flux-3-1-video-live-on-havincy (확인일 2026-12-11; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "플럭스 3.1 비디오 (FLUX 3.1 Video)." 버전 599d0bba, 2026-12-11. https://mimirwiki.com/ko/wiki/flux-3-1-video
---

Canonical page: [https://mimirwiki.com/ko/wiki/flux-3-1-video](https://mimirwiki.com/ko/wiki/flux-3-1-video)
