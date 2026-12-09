---
title: "나노 바나나 3"
subtitle: "구글 딥마인드의 정밀 이미지 생성 및 레이어 편집 AI 모델"
canonical_url: https://mimirwiki.com/ko/wiki/nano-banana-3
language: ko
page_class: entity
revision_sha256: 09cbf44d2efe5873d5227acb89a8e1ba1a416069f33c374b1e6b5e8bded17b32
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/nano-banana-3.md
  txt: https://mimirwiki.com/ko/wiki/nano-banana-3.txt
  json: https://mimirwiki.com/ko/wiki/nano-banana-3.json
  jsonld: https://mimirwiki.com/ko/wiki/nano-banana-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/nano-banana-3
  ja: https://mimirwiki.com/ja/wiki/nano-banana-3
  zh: https://mimirwiki.com/zh/wiki/nano-banana-3
  es: https://mimirwiki.com/es/wiki/nano-banana-3
  de: https://mimirwiki.com/de/wiki/nano-banana-3
  fr: https://mimirwiki.com/fr/wiki/nano-banana-3
  pt: https://mimirwiki.com/pt/wiki/nano-banana-3
  ru: https://mimirwiki.com/ru/wiki/nano-banana-3
  it: https://mimirwiki.com/it/wiki/nano-banana-3
  hi: https://mimirwiki.com/hi/wiki/nano-banana-3
  ar: https://mimirwiki.com/ar/wiki/nano-banana-3
---

> Canonical page: [https://mimirwiki.com/ko/wiki/nano-banana-3](https://mimirwiki.com/ko/wiki/nano-banana-3)

# 나노 바나나 3

> 구글 딥마인드는 2026년 12월 8일 제미나이(Gemini) 계열 이미지 모델의 신세대인 나노 바나나 3를 공개했다. 이 모델은 공간 이해를 바탕으로 단일 객체의 픽셀 경계를 분리하고, 평면 이미지를 배경·객체·텍스트 레이어로 분할해 가려진 영역을 자동 보완한다. 정확한 16진수 색상 코드(hex code) 재채색, 글꼴 지정 텍스트 스타일 변경, 투명 배경 출력, API 및 구글 플로우(Google Flow)에서의 편집 가능한 SVG 출력, 최대 8K 해상도 업스케일링을 지원한다. 제미나이 앱, 구글 AI 스튜디오, 제미나이 API, 구글 플로우, 구글 검색, 구글 워크스페이스(Google Pics·드라이브·슬라이드)와 어도비(Adobe)·피그마(Figma) 등에 동시 배포되었으며, 생성 이미지에는 SynthID 워터마크와 C2PA 콘텐츠 자격 증명이 포함된다.

나노 바나나 3(Nano Banana 3)는 구글 딥마인드(Google DeepMind)가 2026년 12월 8일 공개한 인공지능 이미지 생성·편집 모델로, 개별 객체 분리, 레이어 분해, 투명 배경 생성 및 다중 턴 편집 제어를 지원한다.

**다른 이름:** Nano Banana 3, 구글 나노 바나나 3

## 핵심 정보

- **개발사:** 구글 딥마인드(Google DeepMind) [1]
- **공개일:** 2026년 12월 8일 [1]
- **핵심 편집 기능:** 객체 분리, 레이어 분할, 투명 배경, SVG 텍스트 [1]
- **최대 업스케일링:** 최대 8K 해상도 [1]
- **출처 표기:** SynthID 워터마크 및 C2PA 자격 증명 [3]

## 기본 정보

- **개발사:** 구글 딥마인드(Google DeepMind) [1]
- **공개일:** 2026년 12월 8일 [1]
- **분류:** 이미지 생성 및 편집 AI 모델 [1]
- **구글 적용 제품:** 제미나이 앱, AI 스튜디오, API, 플로우, 검색, Google Pics [1]
- **외부 파트너 연동:** 어도비(Adobe), 피그마(Figma) [1]
- **출처 검증 기술:** SynthID, C2PA 콘텐츠 자격 증명 [3]

## 개요

나노 바나나 3(Nano Banana 3)는 구글 딥마인드가 2026년 12월 8일 발표한 차세대 이미지 생성 및 편집 모델이다 [1][6]. 구글은 지난 1년간 사용자들이 요구해 온 세밀한 편집 제어와 반복 수정의 안정성에 초점을 맞춰 이번 모델을 설계했다고 밝혔다 [1].

기존 생성형 이미지 모델이 일부 요소를 수정할 때 주변 장면까지 변형시키는 한계가 있었던 반면, 나노 바나나 3는 여러 차례의 연속 프롬프트(multi-turn prompt) 과정에서도 캐릭터 일관성, 조명, 레이아웃을 유지하도록 설계되었다 [1][3]. 다만 구글의 초기 발표 문서에서는 독립 제3자 벤치마크 수치나 모델 파라미터 규모는 별도로 공개되지 않았다 [1][6].

## 핵심 기능 및 편집 제어

나노 바나나 3는 공간 이해(spatial understanding) 기능을 활용해 사용자가 탭, 낙서 또는 텍스트 프롬프트로 지정한 단일 객체의 픽셀 경계를 식별하고 분리한다 [1]. 이를 통해 장면의 나머지 부분을 건드리지 않고 특정 대상만 정밀하게 수정할 수 있다 [1]. 또한 평면 이미지를 배경, 객체, 텍스트 레이어로 분리하며 각 요소 뒤에 가려져 있던 영역을 모델이 자동으로 채워 넣는다 [1].

그래픽 디자인 작업을 위해 정확한 16진수 색상 코드(hex code) 기반 재채색, 글꼴 이름을 지정한 텍스트 스타일 변경, 스티커·아이콘·로고용 투명 배경 생성, 최대 8K 해상도 업스케일링을 지원한다 [1]. 제미나이 API와 구글 플로우(Google Flow)에서는 정적 래스터 이미지 대신 실시간 편집 가능한 텍스트와 장면 인식 효과가 담긴 벡터 그래픽(SVG) 출력을 요청할 수 있다 [1][2].

## 제품 배포 및 생태계 연동

구글은 2026년 12월 8일 소비자·개발자·기업용 제품 전반에 나노 바나나 3를 동시 배포했다 [1][5]. 제미나이 앱에서는 신규 템플릿 갤러리와 참조 이미지 기반 맞춤형 시각 스타일 저장 기능을 포함한 개편 이미지 도구가 함께 도입되었다 [3]. 구글 플로우에는 나노 바나나 3와 함께 새로운 이미지 편집기 및 전용 플로우 도구(Flow Tools)가 추가되었다 [2].

구글 검색에서는 AI 모드(AI Mode)가 지원되는 지역 및 언어의 만 18세 이상 로그인 사용자를 대상으로 검색창과 구글 렌즈(Google Lens)를 통한 이미지 생성·편집 기능이 제공된다 [4]. 구글 워크스페이스에서는 Google Pics가 나노 바나나 3로 업그레이드되어 단독 앱과 구글 드라이브, 구글 슬라이드에서 레이어 기반 편집과 리믹스 템플릿을 지원한다 [5]. 개발자는 구글 AI 스튜디오와 제미나이 API로 접근할 수 있으며, 어도비(Adobe)와 피그마(Figma) 등 외부 창작 도구에서도 연동된다 [1].

## 콘텐츠 출처 표기 및 이용 제한

제미나이에서 나노 바나나 3로 생성된 이미지에는 구글 딥마인드의 비가시적 디지털 워터마크인 SynthID와 콘텐츠 출처 및 진위 연합(C2PA, Coalition for Content Provenance and Authenticity) 자격 증명이 포함되어 디지털 콘텐츠의 출처를 확인할 수 있도록 한다 [3].

구글은 나노 바나나 3의 세부 지원 기능이 제품군마다 다를 수 있으며 전체 기능은 나노 바나나 3 API를 통해 제공된다고 명시했다 [1]. 구글 검색 내 이미지 생성 및 편집 기능은 AI 모드 지원 지역·언어의 만 18세 이상 로그인 계정으로 이용이 제한된다 [4].

## 자주 묻는 질문

### 나노 바나나 3란 무엇인가요?

나노 바나나 3는 구글 딥마인드가 2026년 12월 8일 공개한 인공지능 이미지 생성·편집 모델입니다. 개별 객체 분리, 레이어 분할, 투명 배경 생성, 최대 8K 업스케일링 등 정밀한 다중 턴 편집 기능에 특화되어 있습니다. [1][6]

### 나노 바나나 3의 레이어 편집은 어떻게 작동하나요?

공간 이해 기술을 사용해 평면 이미지를 배경, 객체, 텍스트 레이어로 자동 분리하고, 각 요소 뒤에 가려져 있던 배경을 채워 넣습니다. 덕분에 다른 부분을 망가뜨리지 않고 특정 요소만 수정할 수 있습니다. [1]

### 나노 바나나 3는 어디에서 사용할 수 있나요?

제미나이 앱, 구글 AI 스튜디오, 제미나이 API, 구글 플로우, 구글 검색(AI 모드 지원 지역의 만 18세 이상 로그인 사용자), 구글 워크스페이스(Google Pics·드라이브·슬라이드), 그리고 어도비와 피그마 같은 외부 도구에서 이용할 수 있습니다. [1][2][3][4][5]

### 나노 바나나 3로 만든 이미지에도 AI 워터마크가 들어가나요?

네, 제미나이에서 생성된 이미지에는 SynthID 디지털 워터마크와 C2PA 콘텐츠 자격 증명이 함께 삽입되어 생성 출처를 확인할 수 있습니다. [3]

## 인용 문장

- 구글 딥마인드는 2026년 12월 8일 픽셀 단위 객체 분리와 배경·객체·텍스트 레이어 분할을 지원하는 이미지 모델 나노 바나나 3를 공개했다. [1]
- 나노 바나나 3는 16진수 색상 코드 재채색, 글꼴 지정 텍스트 편집, 투명 배경 생성, API 및 구글 플로우의 SVG 출력, 최대 8K 업스케일링을 지원한다. [1][2]
- 나노 바나나 3는 공개 당일 제미나이 앱, 구글 AI 스튜디오, 제미나이 API, 구글 플로우, 구글 검색(AI 모드 18세 이상), Google Pics·드라이브·슬라이드, 어도비 및 피그마에 배포되었다. [1][2][3][4][5]
- 제미나이에서 나노 바나나 3로 생성된 이미지에는 출처 검증을 위한 SynthID 워터마크와 C2PA 콘텐츠 자격 증명이 포함된다. [3]

## 연표

- 2026-12-08: 구글 딥마인드가 객체 분리, 레이어 분할, 투명 배경, SVG 출력, 8K 업스케일링을 지원하는 나노 바나나 3를 공개했다. [1][6]
- 2026-12-08: 제미나이 앱, 구글 플로우, 구글 검색(AI 모드 18세 이상), Google Pics, 제미나이 API, 어도비 및 피그마에 나노 바나나 3가 순차 배포되었다. [1][2][3][4][5]

## 출처

1. Nano Banana 3 brings precise creative control to your images. Google. 게시일 2026-12-08. https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/ (확인일 2026-12-09; tier 3: official site)
2. Bringing Nano Banana 3 to Google Flow. Google Labs. 게시일 2026-12-08. https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/ (확인일 2026-12-09; tier 3: official site)
3. Introducing Nano Banana 3 and a fresh new image experience in Gemini. Google. 게시일 2026-12-08. https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/ (확인일 2026-12-09; tier 3: official site)
4. Create and edit images in Search with Nano Banana 3. Google. 게시일 2026-12-08. https://blog.google/products-and-platforms/products/search/nano-banana-3-search/ (확인일 2026-12-09; tier 3: official site)
5. Google Pics upgrades to Nano Banana 3 with layer editing, one-click image tools, and visual inspiration. Google Workspace Updates. 게시일 2026-12-08. https://workspaceupdates.googleblog.com/2026/12/google-pics-upgrades-to-nano-banana-3-with-layer-editing-one-click-image-tools-and-visual-inspiration.html (확인일 2026-12-09; tier 3: official site)
6. Nano Banana model overview. Google DeepMind. 게시일 2026-12-08. https://deepmind.google/models/nano-banana/ (확인일 2026-12-09; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "나노 바나나 3." 버전 09cbf44d, 2026-12-09. https://mimirwiki.com/ko/wiki/nano-banana-3
---

Canonical page: [https://mimirwiki.com/ko/wiki/nano-banana-3](https://mimirwiki.com/ko/wiki/nano-banana-3)
