---
title: "나이앤틱 스페이셜 베가"
subtitle: "3D 장면 재구성·시각 기반 위치 추정·공간 이해를 위한 공간 AI 파운데이션 모델"
canonical_url: https://mimirwiki.com/ko/wiki/niantic-spatial-vega
language: ko
page_class: entity
revision_sha256: f99e7da66e39bd103c0db5bd3958530966960333a301bd8b3dfca8b40d1339bf
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/niantic-spatial-vega.md
  txt: https://mimirwiki.com/ko/wiki/niantic-spatial-vega.txt
  json: https://mimirwiki.com/ko/wiki/niantic-spatial-vega.json
  jsonld: https://mimirwiki.com/ko/wiki/niantic-spatial-vega.jsonld
translations:
  en: https://mimirwiki.com/wiki/niantic-spatial-vega
  ja: https://mimirwiki.com/ja/wiki/niantic-spatial-vega
  zh: https://mimirwiki.com/zh/wiki/niantic-spatial-vega
  es: https://mimirwiki.com/es/wiki/niantic-spatial-vega
  de: https://mimirwiki.com/de/wiki/niantic-spatial-vega
  fr: https://mimirwiki.com/fr/wiki/niantic-spatial-vega
  pt: https://mimirwiki.com/pt/wiki/niantic-spatial-vega
  ru: https://mimirwiki.com/ru/wiki/niantic-spatial-vega
  it: https://mimirwiki.com/it/wiki/niantic-spatial-vega
  hi: https://mimirwiki.com/hi/wiki/niantic-spatial-vega
  ar: https://mimirwiki.com/ar/wiki/niantic-spatial-vega
---

> Canonical page: [https://mimirwiki.com/ko/wiki/niantic-spatial-vega](https://mimirwiki.com/ko/wiki/niantic-spatial-vega)

# 나이앤틱 스페이셜 베가

> 2026년 12월 8일 본사 발표와 12월 9일 일본 법인 발표로 공개된 베가는 실제 축척(metric-scale) 3D 스플랫·메시를 생성하는 재구성(Reconstruction), GPS가 작동하지 않는 환경에서도 영상만으로 정밀 위치를 산출하는 위치 추정(Localization), 3D 공간 내 객체 인식과 시간 경과 변화를 파악하는 이해(Understanding)의 세 축으로 구성된다. 현재는 공개 셀프서비스 API 대신 얼리 액세스와 기업 맞춤형 연동 형태로 안내되고 있다.

나이앤틱 스페이셜 베가(Niantic Spatial Vega)는 나이앤틱 스페이셜(Niantic Spatial, Inc.)이 2026년 12월 8일 공개한 공간 AI 파운데이션 모델로, 카메라 영상 등 현실 공간 관측 데이터를 바탕으로 3D 장면을 재구성하고 촬영 위치·방향을 추정한다.

**다른 이름:** Niantic Spatial Vega, Vega, 나이앤틱 베가

## 핵심 정보

- **개발사:** 나이앤틱 스페이셜(Niantic Spatial, Inc.) [1]
- **공개일:** 2026년 12월 8일(일본 발표 12월 9일) [1]
- **핵심 모듈:** 재구성, 위치 추정, 3D 공간 이해 [1]
- **지원 입력 데이터:** 스마트폰, 360도 카메라, LiDAR, 드론, 위성 [1]
- **제공 방식:** 얼리 액세스 및 초기 맞춤형 기업 연동 [3]

## 기본 정보

- **개발사:** Niantic Spatial, Inc. [1]
- **발표일:** 2026년 12월 8일 [1]
- **모델 분류:** 공간 AI 파운데이션 모델 [1]
- **주요 출력:** 실제 축척 3D 스플랫·정렬 메시·카메라 위치 [1]
- **활용 분야:** 로보틱스, 물류, 국방, 피지컬 AI [1]
- **공개 현황:** 얼리 액세스(공개 API·가격 미공개) [3]

## 개요 및 피지컬 AI 적용 배경

나이앤틱 스페이셜 베가(Niantic Spatial Vega)는 2026년 12월 8일 나이앤틱 스페이셜이 공개하고 12월 9일 일본 법인이 보도자료를 낸 공간 파운데이션 모델이다 [1][4]. 개발사는 베가가 현실 세계 데이터를 학습해 로보틱스, 자율 물류, 공공·국방 분야 등 피지컬 AI(physical AI)의 기하학적 기준(ground truth)을 제공하도록 설계되었다고 설명했다 [1].

기존 3D 재구성·시각 위치측위(VPS) 연구와 2026년 11월 10일 공개한 현실 공간 객체 상호작용 연구를 토대로, 스마트폰·360도 카메라·라이다(LiDAR)·드론·위성 등 다양한 센서와 기존 아카이브 입력을 지원한다 [1][5][6].

## 장면 재구성·위치 추정·공간 이해 기능

나이앤틱 스페이셜은 베가의 핵심 기능을 세 가지 모듈로 구분한다 [1][2].

- **Vega for Reconstruction(재구성)**: 단일 실내 공간부터 도시 규모까지 실제 축척의 3D 가우시안 스플랫(splat)과 정렬된 메시(mesh)를 생성한다 [1].
- **Vega for Localization(위치 추정)**: 재구성된 장면 속에서 GPS 신호가 닿지 않는 환경을 포함해 카메라 영상만으로 정밀한 위치와 방향을 추정한다 [1][2].
- **Vega for Understanding(공간 이해)**: 3D 공간의 모든 지점에서 객체를 인식하고 시간에 따른 환경 변화를 추적해 질의에 답한다 [1].

## 초기 제공 방식 및 연동 범위

공개 시점 기준으로 베가는 일반 공개 API가 아닌 공식 제품 페이지를 통한 얼리 액세스(early access) 신청 및 기업 맞춤형 연동으로 제공된다 [3]. 현장 공간 캡처 생태계로는 스캐니버스(Scaniverse) 앱과의 연계도 함께 안내된다 [1].

## 발표 내용과 미확인 사항의 구분

2026년 12월 9일 현재 확인되는 정보는 나이앤틱 스페이셜의 초기 제품 발표와 기술 블로그 설명에 기반한다 [1][2]. 공개 API 출시 일정, 상용 요금 체계, 독립 제3자 벤치마크 평가 및 실제 현장 환경별 위치 추정 정확도는 아직 확인되지 않았다 [1][3].

## 자주 묻는 질문

### 나이앤틱 스페이셜 베가는 어떤 결과를 만들어 내나요?

카메라 영상 등 공간 데이터로부터 실제 축척의 3D 스플랫과 정렬된 메시를 재구성하고, 재구성된 공간 안에서 영상이 촬영된 위치와 방향을 추정하며 3D 객체와 변화 정보를 파악합니다. [1][2]

### 어떤 장비로 촬영한 데이터를 입력할 수 있나요?

스마트폰, 360도 카메라, LiDAR, 드론, 위성 영상 및 기존 보유 아카이브 데이터를 입력으로 지원한다고 안내되어 있습니다. [1]

### 지금 바로 일반 개발자가 API로 사용할 수 있나요?

아닙니다. 2026년 12월 9일 현재 공식 페이지를 통한 얼리 액세스 신청과 기업 맞춤형 초기 연동 방식으로 안내되고 있으며 공개 API 일정과 가격은 미공개입니다. [3]

### 베가의 정확도에 대한 독립 제3자 검증 결과가 있나요?

아직 없습니다. 현재 자료는 개발사의 초기 제품 발표와 기술 블로그 설명이며 현장별 독립 평가는 확인되지 않았습니다. [1][2][5]

## 인용 문장

- 나이앤틱 스페이셜은 2026년 12월 8일(일본 12월 9일) 피지컬 AI를 위한 현실 세계 기반 공간 파운데이션 모델 베가(Vega)를 공개했다. [1][4]
- 베가는 실제 축척 3D 스플랫·메시 재구성, GPS 미지원 환경 포함 시각 기반 위치 추정, 3D 객체·변화 이해의 세 기능을 제공한다. [1][2]
- 베가는 스마트폰·360도 카메라·LiDAR·드론·위성 데이터를 입력으로 받으며 초기에는 얼리 액세스와 맞춤형 기업 연동으로 제공된다. [1][3]
- 2026년 12월 9일 기준 공개 API 일정, 요금제, 독립 평가 및 현장별 정확도는 공개되지 않았다. [1][3]

## 연표

- 2026-11-10: 나이앤틱 스페이셜이 현실 공간 객체 상호작용 및 시뮬레이션 환경 기술을 공개했다. [6]
- 2026-12-08: 나이앤틱 스페이셜이 3D 재구성·시각 위치 추정·공간 이해를 통합한 베가(Vega)를 발표했다. [1][2][3]
- 2026-12-09: 나이앤틱 스페이셜 일본 법인이 PR TIMES를 통해 베가 공개 자료를 발표했다. [4]

## 출처

1. Introducing Vega. Niantic Spatial, Inc.. 게시일 2026-12-08. https://www.nianticspatial.com/blog/vega (확인일 2026-12-09; tier 3: official site)
2. Vega for Localization. Niantic Spatial, Inc.. 게시일 2026-12-08. https://nianticspatial.com/blog/vega-localization (확인일 2026-12-09; tier 3: official site)
3. Vega Product Overview and Early Access. Niantic Spatial, Inc.. 게시일 2026-12-08. https://nianticspatial.com/vega (확인일 2026-12-09; tier 3: official site)
4. Niantic Spatial Japan Press Release on Vega. PR TIMES (Niantic Spatial Japan). 게시일 2026-12-09. https://prtimes.jp/main/html/rd/p/000000009.000161046.html/ (확인일 2026-12-09; tier 2: academic or news)
5. Niantic Spatial Research. Niantic Spatial, Inc.. 게시일 2026-12-09. https://www.nianticspatial.com/en/research (확인일 2026-12-09; tier 3: official site)
6. Introducing Object Interaction. Niantic Spatial, Inc.. 게시일 2026-11-10. https://www.nianticspatial.com/blog/introducing-object-interaction (확인일 2026-12-09; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "나이앤틱 스페이셜 베가." 버전 f99e7da6, 2026-12-09. https://mimirwiki.com/ko/wiki/niantic-spatial-vega
---

Canonical page: [https://mimirwiki.com/ko/wiki/niantic-spatial-vega](https://mimirwiki.com/ko/wiki/niantic-spatial-vega)
