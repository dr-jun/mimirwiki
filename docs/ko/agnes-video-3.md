---
title: "애그니스 비디오 3.0 프리뷰 (Agnes Video 3.0 Preview)"
subtitle: "텍스트 입력으로 소리가 포함된 1080p 영상을 생성하는 Agnes AI의 API 기반 미리보기 모델"
canonical_url: https://mimirwiki.com/ko/wiki/agnes-video-3
language: ko
page_class: entity
revision_sha256: 58bd870abab3ed0467507e1a200f75a053baaddec34591b14e5a3902fdca1f6e
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/agnes-video-3.md
  txt: https://mimirwiki.com/ko/wiki/agnes-video-3.txt
  json: https://mimirwiki.com/ko/wiki/agnes-video-3.json
  jsonld: https://mimirwiki.com/ko/wiki/agnes-video-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/agnes-video-3
  ja: https://mimirwiki.com/ja/wiki/agnes-video-3
  zh: https://mimirwiki.com/zh/wiki/agnes-video-3
  es: https://mimirwiki.com/es/wiki/agnes-video-3
  de: https://mimirwiki.com/de/wiki/agnes-video-3
  fr: https://mimirwiki.com/fr/wiki/agnes-video-3
  pt: https://mimirwiki.com/pt/wiki/agnes-video-3
  ru: https://mimirwiki.com/ru/wiki/agnes-video-3
  it: https://mimirwiki.com/it/wiki/agnes-video-3
  hi: https://mimirwiki.com/hi/wiki/agnes-video-3
  ar: https://mimirwiki.com/ar/wiki/agnes-video-3
---

> Canonical page: [https://mimirwiki.com/ko/wiki/agnes-video-3](https://mimirwiki.com/ko/wiki/agnes-video-3)

# 애그니스 비디오 3.0 프리뷰 (Agnes Video 3.0 Preview)

> 2026년 12월 Agnes AI는 이 모델이 Artificial Analysis의 AA-Video-T2V v2.1 텍스트-영상 리더보드에서 블라인드 비교 투표 6,362건 기준 Elo 1,178점으로 1위를 기록했다고 발표했습니다. 공식 API 문서상 정가는 1080p 기준 초당 0.08달러(분당 4.80달러)이며, 독립 개발자 분석에서는 비동기 폴링과 호출 속도 제한 등 실서비스 제약을 함께 지적했습니다.

애그니스 비디오 3.0 프리뷰(Agnes Video 3.0 Preview, 모델 ID: agnes-video-3.0-preview)는 Agnes AI가 개발한 텍스트-영상(text-to-video) 생성 미리보기 모델로, 비동기 API를 통해 텍스트 프롬프트에서 오디오가 포함된 1080p 영상을 생성합니다.

**다른 이름:** Agnes Video 3.0 Preview, agnes-video-3.0-preview

## 핵심 정보

- **개발사:** Agnes AI [1]
- **API 모델 ID:** agnes-video-3.0-preview [1]
- **해상도·공식 정가:** 1080p · 초당 0.08달러 [1]
- **발표 벤치마크 순위:** AA-Video-T2V v2.1 1위 (Elo 1,178) [2]
- **지원 입력·출력:** 텍스트 입력 -> 소리 포함 영상 [2]

## 기본 정보

- **모델명:** Agnes Video 3.0 Preview [1]
- **모델 ID:** agnes-video-3.0-preview [1]
- **개발사:** Agnes AI [1]
- **출력 사양:** 1080p 소리 포함 영상 (최대 15초) [4]
- **정가 기준:** 초당 0.08달러 (분당 4.80달러) [1]
- **발표 시점:** 2026년 12월 [2]

## 모델 기능과 공식 API 사양

애그니스 비디오 3.0 프리뷰(API 식별자 `agnes-video-3.0-preview`)는 Agnes AI의 차세대 텍스트-영상 생성 미리보기 모델로, 텍스트 프롬프트만으로 오디오가 동기화된 1080p 영상을 만듭니다.[1][2] 공식 API 문서에 표시된 정가는 초당 0.08달러(5초 영상 0.40달러, 1분 4.80달러)이며, Agent Plan 크레딧을 통해 우선 접근을 제공합니다.[1][4][6]

API는 작업 생성 요청을 보낸 뒤 완료 여부를 주기적으로 조회(polling)해 결과를 내려받는 비동기 방식으로 동작합니다.[1] Agnes AI 보도자료는 최대 15초 길이의 소리 포함 영상 생성을 설명하며, 독립 기술 분석에서는 현재 프리뷰 API가 텍스트-영상 입력만 지원한다고 정리했습니다.[4][5]

## Artificial Analysis 리더보드 평가 결과

2026년 12월 11일 PR Newswire로 배포된 발표에서 Agnes AI는 12월 9일 기준 Agnes Video 3.0 Preview가 Artificial Analysis의 AA-Video-T2V v2.1 텍스트-영상 리더보드에서 6,362건의 블라인드 비교 투표를 바탕으로 Elo 1,178점을 받아 1위에 올랐다고 밝혔습니다.[2][3] 이 평가는 같은 프롬프트로 생성된 두 모델의 소리 포함 영상을 모델명 없이 비교해 선호도를 집계하는 방식입니다.[2]

발표 당시 Utopai X와 Wan 3.0보다 Elo 6점 앞섰으며, 조명·재질(Lighting & Materials)과 오디오 동기화(Audio Synchronization), 10개 활용 범주 중 4개 부문에서 1위를 기록했다고 설명했습니다.[2] 다만 Artificial Analysis 순위는 신규 모델과 투표가 추가되면서 수시로 갱신되는 시점 비교 결과입니다.[3]

## 실사용 조건과 개발자 분석

2026년 12월 10일과 12일 공개된 독립 개발자 분석은 리더보드 순위와 실제 API 운용 조건 사이의 차이를 점검했습니다.[4][6] 분석에서는 최상위권 모델 간 좁은 Elo 점수 차, 세부 범주별 순위 편차, 분당 2~5회(RPM) 수준의 호출 속도 제한, 장시간 비동기 폴링 처리, Agent Plan 크레딧 환산 과금 규정 등을 실서비스 도입 전 확인 사항으로 제시했습니다.[1][4][6]

## 미확정 정식 출시 및 장기 조건

2026년 12월 13일 기준 외부 독립 영상 평가군에서의 재현성, 프리뷰 단계 종료 시점, 정식 전환 이후의 최종 요금제·호출 한도 및 이미지-영상 등 추가 입력 지원 여부는 아직 확정되지 않았습니다.[1][4]

## 자주 묻는 질문

### 애그니스 비디오 3.0 프리뷰의 출력 사양과 가격은 얼마인가요?

텍스트 프롬프트로 오디오가 포함된 1080p 영상을 생성하며, 공식 API 문서(agnes-video-3.0-preview) 기준 정가는 초당 0.08달러(5초 0.40달러)입니다. [1][4]

### Artificial Analysis 순위는 무엇을 측정한 결과인가요?

AA-Video-T2V v2.1 리더보드는 동일 프롬프트로 만든 소리 포함 영상을 모델명 없이 비교하는 블라인드 선호도 평가로, 2026년 12월 발표 기준 6,362표에서 Elo 1,178점을 기록했습니다. [2][3]

### 리더보드 순위와 실제 API 사용 조건에는 어떤 차이가 있나요?

리더보드는 생성 결과물의 시각·음향 선호도를 비교하는 반면, 실제 API 운용에서는 비동기 폴링, 분당 호출 제한(RPM), Agent Plan 크레딧 규정, 텍스트 입력 전용 제약 등을 함께 고려해야 합니다. [1][4][6]

### 프리뷰 종료 시점과 정식 출시 일정은 발표되었나요?

2026년 12월 13일 기준 Agnes AI는 프리뷰 종료 시점이나 정식 전환 후 요금·지원 범위를 공식 확정하지 않았습니다. [1][4]

## 인용 문장

- 애그니스 비디오 3.0 프리뷰(agnes-video-3.0-preview)는 공식 API 문서 기준 1080p 텍스트-영상 모델로 정가가 초당 0.08달러이다. [1][4]
- Agnes AI는 이 모델이 Artificial Analysis AA-Video-T2V v2.1 리더보드에서 6,362건의 블라인드 투표 기준 Elo 1,178점으로 1위를 기록했다고 발표했다. [2][3]
- 발표 당시 평가에서 Agnes Video 3.0 Preview는 Utopai X와 Wan 3.0보다 6점 앞섰으며 조명·재질과 오디오 동기화 부문에서 1위를 기록했다. [2]
- 독립 개발자 분석은 실제 API 사용 시 비동기 폴링, 호출 속도 제한, Agent Plan 크레딧 과금, 텍스트 입력 전용 제약을 확인해야 한다고 지적했다. [1][4][6]

## 연표

- 2026-12-09: Agnes AI가 Agnes Video 3.0 Preview의 Artificial Analysis 텍스트-영상 리더보드 1위(Elo 1,178) 달성 발표. [2]
- 2026-12-10: 기술 매체와 개발자 블로그가 초당 0.08달러 정가 및 API 호출 제한·폴링 구조를 분석 보도. [5][6]
- 2026-12-11: Agnes AI가 PR Newswire를 통해 6,362표 기준 AA-Video-T2V v2.1 세부 평가 결과 공개. [2]
- 2026-12-12: Nureta가 Agnes Video 3.0 Preview API의 가격·한도·콘텐츠 정책 분석 글 게시. [4]

## 출처

1. Agnes Video 3.0 Preview - Agnes-Ai Docs. Agnes AI. https://wiki.agnes-ai.com/en/docs/agnes-video-30-preview (확인일 2026-12-13; tier 3: official site)
2. Agnes Video 3.0 Preview Ranks #1 on the Artificial Analysis Text-to-Video Leaderboard. PR Newswire APAC (Agnes AI). 게시일 2026-12-11. https://en.prnasia.com/releases/apac/agnes-video-3-0-preview-ranks-1-on-the-artificial-analysis-text-to-video-leaderboard-560292.shtml (확인일 2026-12-13; tier 3: official site)
3. Text-to-Video Leaderboard. Artificial Analysis. https://artificialanalysis.ai/video/leaderboard/text-to-video (확인일 2026-12-13; tier 2: academic or news)
4. Agnes Video 3.0 API: Price, Limits and Content Rules. Nureta Developer. 게시일 2026-12-12. https://developer.nureta.ai/blog/agnes-video-3-api (확인일 2026-12-13; tier 2: academic or news)
5. Agnes Video 3.0 Preview Release Coverage. ITHome. 게시일 2026-12-10. https://www.ithome.com/1/039/640.htm (확인일 2026-12-13; tier 2: academic or news)
6. Agnes Video 3.0 Takes #1 in Text-to-Video AI, With 5 API Catches. Developers Codex. 게시일 2026-12-10. https://developerscodex.com/agnes-video-3-0-preview/ (확인일 2026-12-13; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "애그니스 비디오 3.0 프리뷰 (Agnes Video 3.0 Preview)." 버전 58bd870a, 2026-12-13. https://mimirwiki.com/ko/wiki/agnes-video-3
---

Canonical page: [https://mimirwiki.com/ko/wiki/agnes-video-3](https://mimirwiki.com/ko/wiki/agnes-video-3)
