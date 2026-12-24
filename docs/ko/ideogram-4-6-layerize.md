---
title: "아이디오그램 4.6 레이어라이즈 (Ideogram 4.6 Layerize)"
subtitle: "평면 이미지를 편집 가능한 투명 레이어와 배경으로 분리하는 모델·API"
canonical_url: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize
language: ko
page_class: entity
revision_sha256: e32d0e2c31d25f6d43cc851af2494e9d2f6395830de6d8d3faf5887a4a2d91f7
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize.md
  txt: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize.txt
  json: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize.json
  jsonld: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize.jsonld
translations:
  en: https://mimirwiki.com/wiki/ideogram-4-6-layerize
  ja: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize
  zh: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize
  es: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize
  de: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize
  fr: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize
  pt: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize
  ru: https://mimirwiki.com/ru/wiki/ideogram-4-6-layerize
  it: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize
  hi: https://mimirwiki.com/hi/wiki/ideogram-4-6-layerize
  ar: https://mimirwiki.com/ar/wiki/ideogram-4-6-layerize
---

> Canonical page: [https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize](https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize)

# 아이디오그램 4.6 레이어라이즈 (Ideogram 4.6 Layerize)

> 아이디오그램 4.6 레이어라이즈는 2026-12-22 공개된 이미지 분해 모델·API로, 평면 JPEG·PNG·WebP 이미지(최대 50MB)를 복원된 배경과 투명 객체 레이어 및 좌표·겹침 정보로 분리한다. `editable_text=true` 설정 시 지원되는 문자를 편집 가능한 텍스트 레이어로 뽑아내지만, 전체 디자인 SVG 출력은 보장되지 않는다.

아이디오그램 4.6 레이어라이즈(Ideogram 4.6 Layerize)는 캐나다 토론토의 생성형 AI 기업 아이디오그램(Ideogram)이 2026-12-22 공개한 이미지 분해 모델·API이다. 단일 평면 래스터 이미지(JPEG, PNG, WebP, 최대 50MB)를 AI가 추정해 채운 배경과 투명 배경의 개별 전경 객체 레이어, 위치·겹침 순서 정보로 분리한다. 텍스트는 기본 설정에서 이미지 레이어에 남으며 `editable_text=true`를 지정하면 재구성 가능한 문자만 편집 가능한 텍스트 레이어로 반환한다. 웹 앱과 런웨어(Runware) 같은 외부 API 플랫폼에서도 제공된다.

**다른 이름:** Ideogram 4.6 Layerize, Ideogram Layerize, Ideogram 4.6

## 핵심 정보

- **공개일:** 2026-12-22 [6]
- **API 엔드포인트:** POST /v2/design/layerize/ideogram-4-6 [2]
- **최대 입력 용량:** 50MB (JPEG, PNG, WebP) [2]
- **API 요금 (공식 가격표):** api-pricing 표에 미등재(2026-12-24 기준), 모델 페이지는 이미지당 0.04달러 + 전경 레이어당 0.03달러(상한 0.94달러) 기재 (기준 2026-12-24) [1]
- **편집 가능 텍스트 기본값:** false (켜지 않으면 이미지 레이어 유지) [2]

## 기본 정보

- **개발사:** 아이디오그램 (Ideogram, Inc., 캐나다 토론토) [1]
- **유형:** 이미지 분해 모델 및 API [2]
- **공개일:** 2026-12-22 [6]
- **API 엔드포인트:** POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6 [2]
- **입력 형식 및 한도:** JPEG, PNG, WebP (최대 50MB) [2]
- **HTML 내려받기:** GET /v2/design/html/{layerize_id} [2]
- **SVG 출력:** 텍스트 레이어별 svg_url 제공 가능, 전체 디자인 SVG는 미보장 [2]
- **API 요금 상태:** api-pricing 표에 4.6 행 없음, 모델 페이지에 0.04달러 + 레이어당 0.03달러(상한 0.94달러) 안내 (기준 2026-12-24) [4]
- **외부 연동:** 런웨어(Runware) 모델 API 목록 등재 (기준 2026-12-24) [5]

## 아이디오그램 4.6 레이어라이즈와 개발사 개요

아이디오그램 4.6 레이어라이즈는 원본 레이어 파일 없이 완성된 평면 그래픽을 구조화된 레이어로 분리하기 위해 아이디오그램(Ideogram, Inc.)이 2026-12-22 공개한 이미지 분해 모델이다.[1][6] 회사는 광고 소재 현지화, 헤드라인 번역, 포스터 요소 재배치, 평면 아트워크의 객체 분리 등을 주요 활용처로 제시한다.[1] 자체 웹 앱과 API 외에도 런웨어(Runware) 같은 외부 모델 API 플랫폼 문서에 등록되어 있다.[1][5]

아이디오그램은 2023년 8월 모하마드 노로우지(Mohammad Norouzi) CEO를 비롯한 전직 구글 브레인(Google Brain) 연구진이 토론토에서 출범시킨 기업이다.[8] 2023년 8월 시드 투자는 앤드리슨 호로위츠(a16z)와 인덱스 벤처스가 주도하고 AIX 벤처스, 골든 벤처스, 투 스몰 피시 벤처스 등이 참여했다.[7][9] 투자 규모는 법률 자문사 오슬러(Osler)와 세미컨덕터 리포트가 2,230만 달러, 프라이빗 에쿼티 인터내셔널이 1,650만 달러로 각각 보도했다.[7][8][9] 이어 2024년 3월 세미컨덕터 리포트는 아이디오그램이 앤드리슨 호로위츠 주도로 8,000만 달러 시리즈 A 투자를 마쳤으며 인덱스 벤처스, 레드포인트 벤처스, 페어 VC, SV 엔젤이 참여했다고 보도했다.[8]

## 아이디오그램 4.6 레이어라이즈 API 사양과 출력

아이디오그램 v2 API 문서에 따르면 요청은 `Api-Key` 헤더와 함께 `multipart/form-data` 형식으로 `POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6`에 보낸다.[2] 입력 이미지는 최대 50MB의 JPEG, PNG, WebP 파일을 지원한다.[2] 선택 입력인 `prompt` 필드로 병과 라벨을 함께 두거나 자전거 그림자를 유지하는 등 분리 기준을 지시할 수 있으며, 비워 두면 모델이 자동으로 레이어를 나눈다.[1][2]

API 문서가 명시하는 주요 매개변수와 출력 동작은 다음과 같다.[2]

- **편집 가능 텍스트(`editable_text`):** 기본값은 `false`로 모든 문자가 이미지 레이어에 남는다. `editable_text=true`로 설정하면 재구성 가능한 문자만 문구, 글꼴, 배치, 색상, 좌표 정보를 갖춘 텍스트 레이어로 반환하며, 재구성하지 못한 문자는 이미지 레이어에 남는다.[2]
- **동기·비동기 처리:** 기본은 완료된 레이어를 `data[0]`에 즉시 반환한다. `async=true` 또는 Ed25519 서명이 적용된 HTTPS `webhook_url`을 쓰면 `generation_id`로 `GET /v2/generations/{generation_id}`를 조회한다. `dry_run=true` 쿼리 매개변수는 생성·과금 없이 요청 검증과 견적(`PriceQuote`)만 돌려준다.[2]
- **구조화된 문서(`schema_version: 1`):** 응답에는 캔버스 픽셀 크기(`canvas.width`, `canvas.height`)와 뒤에서 앞 순서로 배치되는 `layers` 배열(`image`, `text`, `container` 유형)이 포함되며, 각 레이어는 픽셀 단위 `box`(`x`, `y`, `width`, `height`)와 선택적 회전 각도를 가진다.[2]
- **HTML 및 SVG 내려받기:** `data[0].layerize_id`를 `GET /v2/design/html/{layerize_id}`에 넘기면 이미지와 글꼴이 포함된 단독 HTML 파일을 받을 수 있다. 개별 `text` 레이어는 해당 문자 레이어만 받는 만료형 `svg_url`을 포함할 수 있으나, 별도의 전체 디자인 `data[0].svg_url`은 존재할 때만 쓸 수 있으며 API 문서는 Ideogram 4.6이 전체 디자인 SVG를 보장하지 않는다고 명시한다.[2]

한편 아이디오그램의 스튜디오 가이드 문서(`Text and Layers`)가 다루는 `Layerize text` 기능은 API 기준 Ideogram 3.0 기반 베타 텍스트 분리 기능으로, 객체·배경까지 분리하는 아이디오그램 4.6 레이어라이즈와 별개이다.[3]

## 아이디오그램 4.6 레이어라이즈 요금 정보

2026-12-24 기준 아이디오그램 공식 통합 API 가격표(`ideogram.ai/features/api-pricing`)에는 `/v2/design/layerize/ideogram-4-6` 행이 등재되어 있지 않다.[4] 해당 표에 등재된 레이어라이즈 항목은 이전 버전 엔드포인트뿐이다.[4]

| 엔드포인트 / 항목 | 확인 페이지 | 표기 요금 (2026-12-24 기준) | 비고 |
| --- | --- | --- | --- |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/features/api-pricing` | 표에 행 없음 | 통합 API 가격표 기준 미확인 [4] |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/models/ideogram-4.6-layerize/` | 이미지당 0.04달러 + 전경 레이어당 0.03달러 (상한 0.94달러) | 1K·2K 동일 안내, 전경 레이어 30개 초과분 과금 중단 [1] |
| `/v2/design/layerize/ideogram-3` (`Layerize Text`) | `ideogram.ai/features/api-pricing` | US 0.09달러 | 이전 Ideogram 3.0 텍스트 분리 엔드포인트 [4] |
| `Layerize (v1 endpoint)` | `ideogram.ai/features/api-pricing` | US 0.09달러 | 구형 v1 엔드포인트 [4] |

공식 모델 소개 페이지는 전경 레이어 8개짜리 광고 1,000건 처리 비용을 280달러(이미지당 0.28달러)로 예시하며, 자사 추정 기준 Nano Banana 3(0.4536달러 이상) 및 Seedream 5.5(0.323달러)와 비교한다.[1] 다만 통합 API 가격표 자체에는 4.6 레이어라이즈 행이 아직 올라오지 않았고, 경쟁 모델 비교치는 아이디오그램의 자체 가정에 의존한다.[1][4]

## 아이디오그램 4.6 레이어라이즈 자체 지표와 외부 시험

아이디오그램은 공식 모델 페이지에 2K 해상도 기준 자체 시험 결과와 인용 지표를 제시한다.[1] 이 수치들은 동일 조건의 독립 재현 결과가 아니라 회사 자체 발표 또는 회사가 인용한 자료이다.[1]

- **안정성 및 처리 시간(자체 시험):** 아이디오그램은 2K 이미지 75장 시험에서 레이어라이즈가 75건 모두(100%), Nano Banana 3이 72건(96%), Seedream 5.5가 70건(93.3%) 레이어를 반환했다고 밝혔다.[1] 다만 레이어라이즈의 약 37초 처리 시간은 최적화 업데이트 이후 별도 측정한 값으로, 67장 공통 이미지의 경쟁 모델 중앙값(Nano Banana 3 111.6초, Seedream 5.5 112.8초)과 일대일 속도 비율로 비교할 수 없다고 명시한다.[1]
- **사람 선호도(회사가 인용한 Rapidata 평가):** 아이디오그램은 2026-12-21자 Rapidata 평가(7개 모델, 약 12만 5,000건 응답)에서 레이어라이즈가 1117(±16)점으로 Seedream 5.0 Pro(1085 ±16점)를 앞섰다고 인용한다.[1]
- **내부 포스터 사례:** 내부 평가 57장 중 고른 철도 포스터 1장에서 26개 레이어를 추출하고 재구성 점수 5점 만점에 4.33점을 기록했다고 소개한다.[1]

외부 사례로는 개발자 이반 무르자크(Ivan Murzak)가 2026-12-23 AI Game Dev 블로그에 공개한 게임 아트 시험이 있다.[6] Ideogram 4.6으로 만든 평면 이미지 4장을 2K 설정으로 총 6회 호출한 결과, 업로드·대기·내려받기를 포함해 회당 42~99초가 걸렸고 정가 기준 총 1.71달러가 들었다.[6] 게임 메뉴 시안은 전경 레이어 13개로 깔끔히 분리됐고 문자 7개가 모두 정확히 인식(6개는 Cinzel 글꼴 매칭)됐으며, 횡스크롤 장면은 두 개 깊이 평면의 패럴랙스로 쓸 수 있었고 재적층 시 약 10% 넘게 차이나는 픽셀이 0.44%였다.[6] 반면 절벽을 더 잘게 나누거나 캐릭터를 리깅(rigging)용 파츠로 분리하는 요청은 절벽 구멍, 거친 소매 경계, 방패 뒤 팔 누락, 목 틈새 등으로 활용하기 어려웠다고 보고했다.[6] 또한 2048×1152 입력이 2730×1536 출력 캔버스로 반환됐으며, 매칭 글꼴(배너의 Lilita One 등)은 원본 로고 글꼴의 근사치라고 지적했다.[6]

## 아이디오그램 4.6 레이어라이즈의 알려진 한계

아이디오그램 공식 페이지는 객체를 옮겼을 때 드러나는 가려진 배경이 원본 픽셀 복원이 아니라 AI가 추정한 채움(fill) 결과이므로, 특히 큰 가림이 있는 경우 세부 묘사와 그림자를 게시 전에 확인하라고 안내한다.[1] 마찬가지로 `editable_text=true`를 켜도 장식적이거나 재구성할 수 없는 문자는 편집 텍스트 대신 이미지 레이어에 남는다.[2]

AI Game Dev 시험은 윤곽이 뚜렷한 객체에는 강하지만 안개나 부드러운 경계처럼 모델이 경계를 새로 만들어내야 하는 분리에서는 품질이 떨어졌고, 캐릭터 시험 배경에 작은 분홍색 잡티가 생겼다고 적었다.[6] 아울러 출력 캔버스 크기가 입력과 다를 수 있으므로 API 응답의 캔버스 값을 기준으로 배치해야 한다고 권고했다.[6] 2026-12-24 기준 회사가 인용한 Rapidata 결과와 소규모 개별 시험 외에 아이디오그램 4.6 레이어라이즈 전용의 광범위한 독립 다중 모델 벤치마크는 확인되지 않았다.[1][6]

## 자주 묻는 질문

### 아이디오그램 4.6 레이어라이즈는 어떤 도구인가요?

단일 평면 JPEG·PNG·WebP 이미지(최대 50MB)를 AI가 추정해 채운 배경과 투명 전경 레이어, 픽셀 좌표·겹침 순서 정보로 분리하는 모델·API입니다. `editable_text=true`를 켜면 재구성 가능한 문자를 편집 가능한 텍스트 레이어로도 반환합니다. [1][2]

### 기본 설정에서 텍스트도 편집 가능하게 분리되나요?

아니요. v2 API에서 `editable_text` 기본값은 `false`이므로 명시적으로 `true`로 설정하지 않으면 텍스트가 이미지 레이어 안에 남습니다. 옵션을 켜더라도 재구성하지 못한 문자는 이미지 레이어로 유지됩니다. [2]

### 전체 디자인을 SVG나 HTML로 내려받을 수 있나요?

HTML은 `GET /v2/design/html/{layerize_id}`를 통해 이미지와 글꼴이 포함된 단독 파일로 내려받을 수 있습니다. SVG는 개별 텍스트 레이어별 만료형 `svg_url`이 제공될 수 있으나, API 문서는 Ideogram 4.6이 전체 디자인 SVG를 보장하지 않는다고 명시합니다. [2]

### 아이디오그램 4.6 레이어라이즈 API 요금은 얼마인가요?

2026-12-24 기준 통합 API 가격표(`ideogram.ai/features/api-pricing`)에는 `/v2/design/layerize/ideogram-4-6` 행이 없으며, 이전 `ideogram-3`와 v1 항목(각 0.09달러)만 표시됩니다. 별도로 공식 모델 페이지는 이미지당 0.04달러에 전경 레이어당 0.03달러를 더한 상한 0.94달러(30개 초과분 미과금) 요금을 안내합니다. [1][4]

### 캐릭터 리깅처럼 세밀한 분리 작업도 잘 되나요?

2026-12-23 AI Game Dev의 게임 아트 시험에서는 메뉴 시안이나 윤곽이 분명한 객체는 깔끔하게 분리됐지만, 안개 낀 절벽의 다중 분리와 캐릭터 파츠 리깅 작업은 구멍, 누락된 팔, 목 틈새 등으로 인해 활용하기 어려웠습니다. [6]

## 인용 문장

- 아이디오그램은 2026-12-22 평면 이미지를 복원된 배경과 투명 전경 레이어로 분리하는 아이디오그램 4.6 레이어라이즈를 공개했다. [1][6]
- 아이디오그램 4.6 레이어라이즈 API(`POST /v2/design/layerize/ideogram-4-6`)는 최대 50MB의 JPEG·PNG·WebP 입력을 지원한다. [2]
- 아이디오그램 4.6 레이어라이즈 API에서 `editable_text`의 기본값은 `false`이며 명시적으로 켜지 않으면 문자가 이미지 레이어에 남는다. [2]
- API 문서는 `GET /v2/design/html/{layerize_id}`를 통한 단독 HTML 내려받기와 텍스트 레이어별 SVG 링크를 안내하지만 전체 디자인 SVG는 보장하지 않는다고 명시한다. [2]
- 2026-12-24 기준 `ideogram.ai/features/api-pricing` 표에는 `/v2/design/layerize/ideogram-4-6` 행이 없으며, 공식 모델 페이지는 이미지당 0.04달러 + 전경 레이어당 0.03달러(상한 0.94달러)를 안내한다. [1][4]
- 아이디오그램은 2026-12-21 Rapidata 평가(7개 모델, 약 12만 5,000건 응답)에서 아이디오그램 4.6 레이어라이즈가 1117(±16)점을 기록했다고 밝혔다. [1]

## 연표

- 2023-08-24: 아이디오그램이 토론토에서 앤드리슨 호로위츠·인덱스 벤처스 주도 시드 투자와 함께 플랫폼을 출범했다. [7][9]
- 2024-03-01: 세미컨덕터 리포트가 아이디오그램의 앤드리슨 호로위츠 주도 8,000만 달러 시리즈 A 투자 마감을 보도했다. [8]
- 2026-12-21: 아이디오그램이 인용한 Rapidata 이미지 레이어 분리 모델 사람 평가 기준일이다. [1]
- 2026-12-22: 아이디오그램이 아이디오그램 4.6 레이어라이즈를 공개했다. [6]
- 2026-12-23: AI Game Dev가 아이디오그램 4.6 레이어라이즈의 2K 게임 아트 분리 시험 결과를 공개했다. [6]

## 출처

1. Ideogram 4.6 Layerize | Scale creative production. Ideogram. https://ideogram.ai/models/ideogram-4.6-layerize/ (확인일 2026-12-24; tier 3: official site)
2. Layerize a design with Ideogram 4.6 Layerize | Ideogram API Docs. Ideogram. https://developer.ideogram.ai/v2/api-reference/images/layerize/ideogram-4-6 (확인일 2026-12-24; tier 3: official site)
3. Text and Layers | Ideogram Docs. Ideogram. https://docs.ideogram.ai/edit/text-and-layers (확인일 2026-12-24; tier 3: official site)
4. Ideogram API Pricing: Per-Image Rates for Every Model | Ideogram. Ideogram. https://ideogram.ai/features/api-pricing (확인일 2026-12-24; tier 3: official site)
5. Ideogram 4.6 Layerize API | Runware Docs. Runware. 게시일 2026-12-22. https://runware.ai/docs/models/ideogram-4-6-layerize (확인일 2026-12-24; tier 3: official site)
6. Ideogram 4.6 Layerize: Turn Flat Game Art into Layers for Parallax, UI and Banners. AI Game Dev. 게시일 2026-12-23. https://ai-game.dev/blog/ideogram-4-6-layerize-game-art-layers (확인일 2026-12-24; tier 2: academic or news)
7. Generative AI startup Ideogram AI launches, closes $16.5m seed deal. Private Equity International. 게시일 2023-08-25. https://www.privateequityinternational.com/generative-ai-startup-ideogram-ai-inks-16-5m-seed/ (확인일 2026-12-24; tier 2: academic or news)
8. Toronto based Ideogram Closes Huge $80 Million Series A. Semiconductor Reports. 게시일 2024-03-01. https://www.semiconductorreports.com/p/toronto-based-ideogram-closes-huge (확인일 2026-12-24; tier 2: academic or news)
9. Ideogram (Seed Financing Summary). Osler, Hoskin & Harcourt LLP. 게시일 2023-08-24. https://www.osler.com/en/about-us/representative-work/ideogram/ (확인일 2026-12-24; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "아이디오그램 4.6 레이어라이즈 (Ideogram 4.6 Layerize)." 버전 e32d0e2c, 2026-12-24. https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize
---

Canonical page: [https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize](https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize)
