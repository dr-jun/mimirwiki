---
title: "Amazon Chronos-3"
subtitle: "아마존 사이언스의 Apache 2.0 확률적 시계열 파운데이션 모델 계열"
canonical_url: https://mimirwiki.com/ko/wiki/amazon-chronos-3
language: ko
page_class: entity
revision_sha256: 56fa784498652b91fb77c84c8f24e51431c4ad5f024132d9dd2428cabc907033
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/amazon-chronos-3.md
  txt: https://mimirwiki.com/ko/wiki/amazon-chronos-3.txt
  json: https://mimirwiki.com/ko/wiki/amazon-chronos-3.json
  jsonld: https://mimirwiki.com/ko/wiki/amazon-chronos-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-chronos-3
  ja: https://mimirwiki.com/ja/wiki/amazon-chronos-3
  zh: https://mimirwiki.com/zh/wiki/amazon-chronos-3
  es: https://mimirwiki.com/es/wiki/amazon-chronos-3
  de: https://mimirwiki.com/de/wiki/amazon-chronos-3
  fr: https://mimirwiki.com/fr/wiki/amazon-chronos-3
  pt: https://mimirwiki.com/pt/wiki/amazon-chronos-3
  ru: https://mimirwiki.com/ru/wiki/amazon-chronos-3
  it: https://mimirwiki.com/it/wiki/amazon-chronos-3
  hi: https://mimirwiki.com/hi/wiki/amazon-chronos-3
  ar: https://mimirwiki.com/ar/wiki/amazon-chronos-3
---

> Canonical page: [https://mimirwiki.com/ko/wiki/amazon-chronos-3](https://mimirwiki.com/ko/wiki/amazon-chronos-3)

# Amazon Chronos-3

> chronos-3-tiny(25M)부터 chronos-3-large(1.5B)까지 5가지 크기로 출시된 Chronos-3는 단변량·다변량·공변량 반영 제로샷 예측을 지원한다. Chronos-2 대비 최대 컨텍스트 길이를 8,192에서 32,768 스텝으로 4배 늘리고 분위수 출력을 21개에서 103개(0.001~0.999)로 세분화했다. 별도 LLM이 이벤트·휴일 설명을 구조화된 텍스트로 변환해 수치 시계열과 함께 반영하는 자연어 제어 기능과 합계·최댓값·최솟값 분포의 직접 집계 예측을 추가했다. 블로그, GitHub v3.0.0, PyPI 3.0.0, Hugging Face 카드는 2026년 12월 4일자이며, GitHub README News 항목은 12월 6일자로 기재되어 있다.

Amazon Chronos-3는 아마존 사이언스가 2026년 12월 Apache 2.0 라이선스로 공개한 오픈웨이트 확률적 시계열 파운데이션 모델(TSFM) 계열이다.

**다른 이름:** Chronos-3, 크로노스-3, amazon/chronos-3-base, amazon/chronos-3-large

## 핵심 정보

- **개발사:** 아마존 사이언스 (Amazon Science) [1]
- **공개일:** 2026년 12월 4일 (README News 12/6) [2]
- **라이선스:** Apache 2.0 [2]
- **모델 크기:** 5종 (25M, 46M, 156M, 473M, 1.5B) [2]
- **최대 컨텍스트:** 32,768 스텝 [5]
- **분위수 출력:** 103개 수준 (0.001~0.999) [1]

## 기본 정보

- **개발사:** 아마존 사이언스 [1]
- **최초 공개:** 2026년 12월 4일 (v3.0.0) [3]
- **이전 세대:** Chronos (2024), Chronos-2 [7]
- **모델 구성:** tiny(25M) ~ large(1.5B) 5종 [2]
- **컨텍스트 길이:** 최대 32,768 스텝 [5]
- **분위수 수준:** 103개 (0.001~0.999) [1]
- **라이선스:** Apache 2.0 [2]

## 개요 및 공개 일자

2024년 3월 arXiv에 발표된 초대 Chronos 논문(arXiv:2403.07815)과 후속작 Chronos-2를 계승한 Chronos-3는 Apache 2.0 라이선스의 오픈웨이트 시계열 모델 계열이다.[1][7] 공개 시점 기록에는 소폭 차이가 있다. 아마존 사이언스 공식 블로그, `chronos-forecasting` GitHub의 `v3.0.0` 릴리스 태그, PyPI `3.0.0` 패키지, Hugging Face 모델 카드는 모두 2026년 12월 4일로 표기되어 있으며, GitHub 저장소 README의 News 항목은 2026년 12월 6일자로 등록되어 있다.[1][2][3][4][5][6]

## 모델 라인업 및 확장 사양

Chronos-3는 경량 환경부터 대형 서버까지 대응할 수 있도록 5개 크기로 제공된다. `chronos-3-tiny`(25M, 49.5 MB), `chronos-3-mini`(46M, 92.9 MB), `chronos-3-small`(156M, 311 MB), `chronos-3-base`(473M, 947 MB), `chronos-3-large`(1.5B, 3.02 GB)로 구성되며 단변량, 다변량, 공변량 기반 제로샷 확률적 예측을 수행한다.[2][5][6] Chronos-2와 비교해 최대 컨텍스트 길이는 8,192 스텝에서 32,768 스텝으로 확장되었고, 출력 분위수는 21개에서 0.001~0.999 구간의 103개 수준으로 늘어났다.[1][2][5]

## 자연어 예측 제어와 직접 집계 예측

Chronos-3는 두 가지 핵심 신기능을 도입했다. 첫째, 자연어 제어(natural-language steering)는 휴일, 프로모션, 공급 차질 같은 정성적 이벤트 설명을 별도 LLM이 구조화된 텍스트로 변환한 뒤 Chronos-3가 수치 시계열과 함께 입력받아 예측에 반영하는 방식이다.[1][2]

둘째, 직접 집계 예측(direct aggregate forecasts)은 단계별 샘플을 사후 집계하지 않고도 예측 구간의 합계(sum), 최댓값(max), 최솟값(min) 분포를 모델이 직접 산출하도록 지원한다.[1][2][5]

## 현재 제약 및 미확인 사항

출시 문서 기준 Chronos-3의 파인튜닝(fine-tuning) 기능은 '출시 예정(coming soon)'으로 표시되어 있어 `chronos-forecasting` v3.0.0에서는 제로샷 추론이 중심 워크플로이다.[2][3] 또한 자연어 제어 기능이 외부 LLM의 텍스트 구조화 단계에 의존하는 만큼, 실무 프로덕션 환경에서의 예측 정확도·처리량·비용, 외부 LLM 변환 오류에 따른 민감도, 파인튜닝 정식 지원 일정은 2026년 12월 7일 기준 확인되지 않았다.[1][2]

## 자주 묻는 질문

### Chronos-3의 자연어 예측 제어는 어떻게 동작하나요?

별도의 LLM이 휴일이나 프로모션 같은 자유 형식의 이벤트 설명을 구조화된 텍스트로 변환하면, Chronos-3가 이를 수치 시계열 데이터와 함께 입력받아 확률적 예측 분포를 조정합니다. [1][2]

### v3.0.0에서 Chronos-3를 바로 파인튜닝할 수 있나요?

아직 지원되지 않습니다. 공식 문서에 파인튜닝은 출시 예정(coming soon)으로 표기되어 있으며, 현재는 제로샷 단변량·다변량·공변량 예측을 중심으로 제공됩니다. [2][3]

### Chronos-3는 어떤 모델 크기들로 제공되나요?

Apache 2.0 라이선스로 tiny(25M, 49.5 MB), mini(46M, 92.9 MB), small(156M, 311 MB), base(473M, 947 MB), large(1.5B, 3.02 GB) 총 5종이 제공됩니다. [2][5][6]

### Chronos-2 대비 가장 큰 개선점은 무엇인가요?

최대 컨텍스트 길이가 8,192에서 32,768 스텝으로 4배 늘었고, 분위수 출력이 21개에서 103개(0.001~0.999)로 세분화되었으며, 자연어 제어와 직접 집계 예측 기능이 새로 추가되었습니다. [1][2][5]

## 인용 문장

- Amazon Chronos-3는 tiny(25M), mini(46M), small(156M), base(473M), large(1.5B) 5종으로 Apache 2.0 라이선스 하에 공개되었다. [2][5][6]
- Chronos-3는 최대 컨텍스트를 32,768 스텝(Chronos-2는 8,192)으로 늘리고 0.001~0.999 범위의 103개 분위수(Chronos-2는 21개)를 출력한다. [1][2][5]
- Chronos-3는 별도 LLM으로 이벤트 설명을 구조화해 반영하는 자연어 제어 기능과 합계·최댓값·최솟값 직접 집계 예측 기능을 추가했다. [1][2]
- 외부 LLM 변환 오류에 따른 실무 정확도 영향, 운영 비용·처리량, 파인튜닝 정식 지원 시점은 2026년 12월 7일 기준 확인되지 않았다. [1][2]

## 연표

- 2024-03-12: 아마존 연구진이 시계열 예측용 사전학습 모델 프레임워크를 다룬 초대 Chronos 논문(arXiv:2403.07815)을 공개했다. [7]
- 2026-12-04: 아마존 사이언스가 Chronos-3 블로그, GitHub v3.0.0 태그, PyPI 3.0.0, Hugging Face 5종 모델을 Apache 2.0 라이선스로 공개했다. [1][3][4][5][6]
- 2026-12-06: chronos-forecasting GitHub 저장소 README의 News 섹션에 Chronos-3 공개 소식이 게시되었다. [2]

## 출처

1. Introducing Chronos-3: Steering forecasts with natural language. Amazon Science. 게시일 2026-12-04. https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language (확인일 2026-12-07; tier 3: official site)
2. amazon-science/chronos-forecasting GitHub Repository. Amazon Science (GitHub). 게시일 2026-12-06. https://github.com/amazon-science/chronos-forecasting (확인일 2026-12-07; tier 3: official site)
3. chronos-forecasting Release v3.0.0. Amazon Science (GitHub). 게시일 2026-12-04. https://github.com/amazon-science/chronos-forecasting/releases/tag/v3.0.0 (확인일 2026-12-07; tier 3: official site)
4. chronos-forecasting 3.0.0 on PyPI. Python Package Index (PyPI). 게시일 2026-12-04. https://pypi.org/project/chronos-forecasting/ (확인일 2026-12-07; tier 2: academic or news)
5. amazon/chronos-3-base Model Card. Amazon (Hugging Face). 게시일 2026-12-04. https://huggingface.co/amazon/chronos-3-base (확인일 2026-12-07; tier 3: official site)
6. amazon/chronos-3-large Model Card. Amazon (Hugging Face). 게시일 2026-12-04. https://huggingface.co/amazon/chronos-3-large (확인일 2026-12-07; tier 3: official site)
7. Chronos: Learning the Language of Time Series (arXiv:2403.07815). arXiv. 게시일 2024-03-12. https://arxiv.org/abs/2403.07815 (확인일 2026-12-07; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "Amazon Chronos-3." 버전 56fa7844, 2026-12-07. https://mimirwiki.com/ko/wiki/amazon-chronos-3
---

Canonical page: [https://mimirwiki.com/ko/wiki/amazon-chronos-3](https://mimirwiki.com/ko/wiki/amazon-chronos-3)
