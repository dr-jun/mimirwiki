---
title: "수직 적층 3차원 D램"
subtitle: "웨이퍼 제조 단계에서 칩 내부 메모리 셀 자체를 여러 층으로 쌓아 단위 면적당 용량을 높이는 차세대 D램 설계"
canonical_url: https://mimirwiki.com/ko/wiki/vertical-3d-dram
language: ko
page_class: concept
revision_sha256: 43242869cd8ab66bfb189b40db5e2c97aa4b5c350cdb0a5d7ca189c56062df6d
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/vertical-3d-dram.md
  txt: https://mimirwiki.com/ko/wiki/vertical-3d-dram.txt
  json: https://mimirwiki.com/ko/wiki/vertical-3d-dram.json
  jsonld: https://mimirwiki.com/ko/wiki/vertical-3d-dram.jsonld
translations:
  en: https://mimirwiki.com/wiki/vertical-3d-dram
  ja: https://mimirwiki.com/ja/wiki/vertical-3d-dram
  zh: https://mimirwiki.com/zh/wiki/vertical-3d-dram
  es: https://mimirwiki.com/es/wiki/vertical-3d-dram
  de: https://mimirwiki.com/de/wiki/vertical-3d-dram
  fr: https://mimirwiki.com/fr/wiki/vertical-3d-dram
  pt: https://mimirwiki.com/pt/wiki/vertical-3d-dram
  ru: https://mimirwiki.com/ru/wiki/vertical-3d-dram
  it: https://mimirwiki.com/it/wiki/vertical-3d-dram
  hi: https://mimirwiki.com/hi/wiki/vertical-3d-dram
  ar: https://mimirwiki.com/ar/wiki/vertical-3d-dram
---

> Canonical page: [https://mimirwiki.com/ko/wiki/vertical-3d-dram](https://mimirwiki.com/ko/wiki/vertical-3d-dram)

# 수직 적층 3차원 D램

> 미국 샌프란시스코에서 열린 제72회 국제전자소자학회(IEDM 2026) 세션 11에서 삼성전자는 2026년 12월 15일(현지시간) 메모리 셀을 16층으로 쌓은 수직 적층 3D D램 시제품을 발표하기로 편성됐다. 같은 세션에서는 SK하이닉스가 별도 논문으로 무(無)커패시터 4F² D램 시제품을 공개해 차세대 AI 메모리 구조 혁신 경쟁이 부각됐다.

수직 적층 3차원 D램(Vertical 3D DRAM)은 10나노 이하 평면 미세화의 물리적 한계를 넘기 위해 웨이퍼 제조 단계에서 단일 칩 내부의 메모리 셀 자체를 여러 층으로 수직 적층하는 차세대 D램 구조다. 완성된 칩 여러 장을 패키징 단계에서 쌓는 고대역폭메모리(HBM)와 구분된다.

**다른 이름:** Vertical 3D DRAM, 3D D램, 수직 적층 D램

## 핵심 정보

- **핵심 구조:** 웨이퍼 제조 단계에서 단일 칩 내부 셀 수직 적층 [3]
- **HBM과의 차이:** 셀 내부 적층 vs. 완성된 D램 칩 패키징 적층 [3]
- **IEDM 2026 발표:** 삼성전자 16층 수직 적층 3D D램 (2026-12-15) (기준 2026-12-15) [1]
- **동일 세션 비교 연구:** SK하이닉스 무커패시터 4F² D램 시제품 (기준 2026-12-15) [3]
- **상용화 단계:** 연구·시제품 단계 (양산품과 구분) (기준 2026-12-15) [3]

## 기본 정보

- **개념명:** 수직 적층 3차원 D램 (Vertical 3D DRAM) [3]
- **분야:** 차세대 반도체 메모리 구조 [1]
- **적층 단계:** 전공정 웨이퍼 단계(칩 내부 셀 적층) [3]
- **발표 학회:** 제72회 IEEE IEDM 2026 (샌프란시스코, 12/12~16) [1]
- **삼성전자 발표:** 16층 수직 적층 3D D램 (세션 11) [1]
- **HBM과 구분:** HBM은 완성 칩을 후공정 패키징에서 적층 [3]
- **개발 단계:** 연구 시제품 (양산 일정 미확정) [3]

## 수직 적층 3차원 D램과 HBM 칩 적층의 차이

기존 평면 D램은 단층 기판 위 회로를 좁히는 방식으로 용량을 키워 왔으나 10나노 이하 미세화가 물리적 한계에 다다랐다. IEDM 2026 초록에서 엔비디아 연구진이 거대언어모델(LLM) 디코드 전력의 약 91%가 데이터 이동에 쓰인다고 지적할 만큼 AI 메모리의 병목 해소 수요가 커졌다.[3][4]

수직 적층 3차원 D램은 평면 선폭을 무리하게 좁히는 대신 웨이퍼 제조 단계에서 칩 내부의 메모리 저장 셀 자체를 수직으로 여러 층 쌓아 올린다.[2][3] 완성된 D램 칩 여러 장을 패키징 단계에서 쌓는 고대역폭메모리(HBM)와는 적용 단계가 다르며, 향후 HBM 적층 기술과 결합할 경우 AI 메모리 용량을 추가로 확장할 기반 기술로 거론된다.[3]

## IEDM 2026 삼성 16층 3D D램 발표와 차세대 D램 비교

미국 샌프란시스코에서 열린 제72회 국제전자소자학회(IEDM 2026, 12월 12~16일) 세션 11에서 삼성전자는 12월 15일(현지시간) 칩 내부 셀을 16층으로 쌓은 수직 적층 3D D램 연구를 발표했다.[1][2][3] 같은 세션에서 SK하이닉스는 별도 논문으로 무(無)커패시터 4F² D램을 공개했고, 학회 기조연설에서는 통합 AI 메모리 플랫폼 비전을 제시했다.[3][6]

| 차세대 D램 접근 (IEDM 2026) | 구조적 특징 | 발표·개발 구분 | 출처 |
| --- | --- | --- | --- |
| 삼성전자 수직 적층 3D D램 | 웨이퍼 제조 단계에서 단일 칩 내부 메모리 셀을 16층으로 수직 적층 | 2026-12-15 세션 11 연구 발표 | [1][2][3] |
| SK하이닉스 무커패시터 4F² D램 | 기존 1T1C 구조에서 커패시터를 없애고 트랜지스터 몸통에 저장 (6F² 대비 면적 약 1/3 축소, 85℃ 170초 유지) | 동일 세션 별도 비교 시제품 | [3] |
| 주변회로·플랫폼 연구 | 삼성·SK하이닉스의 주변회로 개선 및 통합 AI 메모리 플랫폼 구상 | 셀 구조 혁신과 병행 연구 | [5][6] |

## 학회 제조 시제품과 상용 양산품의 구분

IEEE IEDM에서 발표되는 소자 논문은 실험적 메모리 셀 구조와 공정 구현 가능성을 검증하는 연구 시제품 단계이며, 당장 출하되는 상용 양산품과는 구분해야 한다.[1][3][4] 반도체 업계 보도는 평면 미세화에서 구조 혁신으로 개발 방향이 이동했으나 실제 상용화는 공정 난이도·원가와 수율 확보에 달려 있다고 전했다.[3][5]

## 수직 적층 3차원 D램 확인 범위와 미확인 사항

이 문서는 IEEE IEDM 2026 공식 프로그램, SK하이닉스 IEDM 기조연설 발표문 및 2026년 12월 14~15일 국내 반도체 전문 보도에 근거해 작성했다.[1][2][3][4][5][6]

2026년 12월 15일 기준 수직 적층 3차원 D램의 상용 양산 수율, 장기간 동작 환경에서의 내구성·신뢰성, 구체적인 양산 시점 및 완제품 대역폭·전력 성능은 확인되지 않았다.[2][3]

## 자주 묻는 질문

### 수직 적층 3차원 D램은 HBM과 어떻게 다른가요?

HBM은 완성된 D램 칩 여러 장을 패키징 단계에서 쌓는 기술이고, 수직 적층 3차원 D램은 웨이퍼 제조 단계에서 칩 하나 내부의 메모리 셀 자체를 여러 층으로 쌓아 올리는 구조입니다. [3]

### 삼성전자는 IEDM 2026에서 어떤 3D D램 기술을 공개했나요?

IEEE IEDM 2026 프로그램과 언론 보도에 따르면 삼성전자는 12월 15일 세션 11에서 칩 내부 메모리 셀을 16층으로 쌓은 수직 적층 3D D램 시제품을 발표했습니다. [1][2][3]

### 같은 세션에서 발표된 SK하이닉스의 연구와는 무엇이 다른가요?

SK하이닉스는 16층 수직 적층 대신 기존 1T1C 셀에서 커패시터를 제거하고 트랜지스터 몸통에 데이터를 저장하는 무커패시터 4F² D램 시제품(셀 면적 6F² 대비 약 1/3 축소)을 별도 논문으로 발표했습니다. [3]

### 16층 3D D램은 곧바로 양산 제품에 적용되나요?

아닙니다. IEDM 발표는 제조 시제품 수준의 연구 성과이며, 수율·장기 내구성·양산 시점과 완제품 성능은 아직 확정되지 않았습니다. [2][3]

## 인용 문장

- 수직 적층 3차원 D램은 웨이퍼 제조 단계에서 칩 내부 메모리 셀을 여러 층으로 쌓는 설계로, 완성 칩을 패키징에서 적층하는 HBM과 구분된다. [2][3]
- 삼성전자는 2026년 12월 15일(현지시간) IEEE IEDM 2026 세션 11에서 16층 수직 적층 3D D램 시제품을 발표했다. [1][2][3]
- 같은 세션에서 SK하이닉스는 6F² 대비 면적을 약 3분의 1 줄이고 85℃에서 170초 데이터 유지를 구현한 무커패시터 4F² D램 시제품을 별도 논문으로 발표했다. [3]
- IEDM 2026에서 공개된 차세대 D램 기술은 연구 시제품 단계이며 양산 수율과 상용화 시점은 확인되지 않았다. [2][3]

## 연표

- 2026-12-12: 미국 샌프란시스코에서 약 280편의 논문이 발표되는 제72회 IEEE IEDM 2026이 개막한다(12월 16일까지). [1][3][4]
- 2026-12-15: IEDM 2026 세션 11에서 삼성전자의 16층 수직 적층 3D D램과 SK하이닉스의 무커패시터 4F² D램 연구가 발표된다. [1][2][3]

## 출처

1. IEDM 2026 Technical Program. IEEE International Electron Devices Meeting. 게시일 2026-11-30. https://ieee-iedm.org/wp-content/uploads/2026/11/2026_IEDM_Program_v3.pdf (확인일 2026-12-15; tier 2: academic or news)
2. 평면에서 수직으로 … 삼성 '3D D램' 기술 공개. Maeil Business Newspaper. 게시일 2026-12-15. https://www.mk.co.kr/news/business/12234871 (확인일 2026-12-15; tier 2: academic or news)
3. 삼성 '수직 적층' vs SK '무(無)커패시터'…IEDM 2026서 미래 D램 표준 진검승부. Electronic Times. 게시일 2026-12-14. https://www.etnews.com/20261214000360 (확인일 2026-12-15; tier 2: academic or news)
4. IEDM 2026 개막: 소자가 아니라 시스템이 첫날의 메시지였다. VLSI.kr. 게시일 2026-12-14. https://www.vlsi.kr/ko/iedm-2026-opening-flash-ko/ (확인일 2026-12-15; tier 2: academic or news)
5. “D램 미세화 한계 넘자”…삼성·SK, ‘주변회로’서 AI 메모리 해법 찾는다. Herald Business. 게시일 2026-12-15. https://mbiz.heraldcorp.com/article/10970311 (확인일 2026-12-15; tier 2: academic or news)
6. 'Memory performance is AI performance': SK hynix presents vision for integrated AI memory platform in IEDM 2026 plenary keynote. SK hynix Newsroom. https://news.skhynix.com/en/keynote-speech-in-iedm-2026/ (확인일 2026-12-15; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "수직 적층 3차원 D램." 버전 43242869, 2026-12-15. https://mimirwiki.com/ko/wiki/vertical-3d-dram
---

Canonical page: [https://mimirwiki.com/ko/wiki/vertical-3d-dram](https://mimirwiki.com/ko/wiki/vertical-3d-dram)
