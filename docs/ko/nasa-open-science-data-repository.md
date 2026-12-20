---
title: "NASA 오픈 사이언스 데이터 저장소 (OSDR)"
subtitle: "GeneLab과 ALSDA를 통합해 우주비행 생물·환경 연구 데이터를 공개하는 NASA 저장소"
canonical_url: https://mimirwiki.com/ko/wiki/nasa-open-science-data-repository
language: ko
page_class: entity
revision_sha256: 0673cb5bb37cbe7572a83d1e7d9274c926923ee088f35035318582de90390793
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/nasa-open-science-data-repository.md
  txt: https://mimirwiki.com/ko/wiki/nasa-open-science-data-repository.txt
  json: https://mimirwiki.com/ko/wiki/nasa-open-science-data-repository.json
  jsonld: https://mimirwiki.com/ko/wiki/nasa-open-science-data-repository.jsonld
translations:
  en: https://mimirwiki.com/wiki/nasa-open-science-data-repository
  ja: https://mimirwiki.com/ja/wiki/nasa-open-science-data-repository
  zh: https://mimirwiki.com/zh/wiki/nasa-open-science-data-repository
  es: https://mimirwiki.com/es/wiki/nasa-open-science-data-repository
  de: https://mimirwiki.com/de/wiki/nasa-open-science-data-repository
  fr: https://mimirwiki.com/fr/wiki/nasa-open-science-data-repository
  pt: https://mimirwiki.com/pt/wiki/nasa-open-science-data-repository
  ru: https://mimirwiki.com/ru/wiki/nasa-open-science-data-repository
  it: https://mimirwiki.com/it/wiki/nasa-open-science-data-repository
  hi: https://mimirwiki.com/hi/wiki/nasa-open-science-data-repository
  ar: https://mimirwiki.com/ar/wiki/nasa-open-science-data-repository
---

> Canonical page: [https://mimirwiki.com/ko/wiki/nasa-open-science-data-repository](https://mimirwiki.com/ko/wiki/nasa-open-science-data-repository)

# NASA 오픈 사이언스 데이터 저장소 (OSDR)

> OSDR은 2021년 GeneLab과 ALSDA를 결합해 출범한 NASA의 우주 생명과학 통합 공개 저장소다. 2026년 12월 14일 NASA는 영구 저장소와 별도로 기존 OSDR 자료를 재분석해 우주인 정밀건강과 우주 작물 연구 성과를 도출하는 총상금 38만 달러 규모의 Data to Discovery Challenge 공모(제안서 마감 2027년 2월 23일)를 공개했다.

NASA 오픈 사이언스 데이터 저장소(Open Science Data Repository, OSDR)는 NASA 생물·물리과학부(BPS)가 2021년 유전체 저장소 GeneLab과 에임스 생명과학 데이터 아카이브(ALSDA)를 통합해 운영하는 공개 과학 저장소다. 우주비행 및 지상 모사 실험의 오믹스·생리·영상·환경 데이터를 표준화해 공유한다.

**다른 이름:** OSDR, NASA Open Science Data Repository, GeneLab, ALSDA

## 핵심 정보

- **운영 부서:** NASA 생물·물리과학부(BPS) [3]
- **통합 출범:** 2021년 (GeneLab + ALSDA) [3]
- **접근 정책:** 공개 접근, 이용 제한 없음 (AWS 미러 기준) [7]
- **연계 공모 발표:** Data to Discovery Challenge (2026-12-14) [1]
- **공모 상금·마감:** 총 38만 달러 (제안서 2027-02-23 마감) [2]

## 기본 정보

- **저장소명:** NASA Open Science Data Repository (OSDR) [3]
- **관리 기관:** NASA (에임스 연구센터 / BPS) [6]
- **통합 구성:** GeneLab(오믹스) · ALSDA(생리·표현형) [3]
- **확장·통합 연도:** 2021년 [3]
- **클라우드 미러:** AWS Open Data Registry (S3 / CLI) [7]
- **이용 라이선스:** 데이터 이용 제한 없음 (AWS 표기) [7]
- **진행 공모:** Data to Discovery (상금 38만 달러) [2]
- **제안서 마감일:** 2027년 2월 23일 [2]

## NASA 오픈 사이언스 데이터 저장소 구조와 출범 배경

**NASA 오픈 사이언스 데이터 저장소(OSDR)**는 **2021년** NASA 생물·물리과학부(BPS) 산하에서 유전체 저장소 GeneLab을 확장해 **에임스 생명과학 데이터 아카이브(ALSDA)**를 통합한 공개 플랫폼이다.[3][6] 과학임무국(SMD)의 공개 데이터 체계 안에서 [NASA PUNCH](https://mimirwiki.com/ko/wiki/nasa-punch)·[NASA DART](https://mimirwiki.com/ko/wiki/nasa-dart)와 같은 우주 과학 프로그램과 나란히 관리된다.[6]

| 구성 요소 | 주요 저장 데이터 | 출처 |
| --- | --- | --- |
| **GeneLab** | 미생물·식물·초파리·설치류·인체 세포배양·민간 우주인 대상 전사체·단백질체·대사체 등 다중 오믹스 데이터 | AWS Open Data Registry [7] |
| **ALSDA** | 조직·장기·개체 수준의 표현형·생리·행동·생체영상·동영상·환경 원격측정 데이터 | NASA Science · AWS [3][7] |
| **연계 도구·표본고** | 시각화 포털, BIOdata-API, RadLab, 환경 데이터 앱, SPLASH 장비 DB, NBISC 조직 저장고, SMCC 미생물 컬렉션 | NASA Science [3] |

## NASA 오픈 사이언스 데이터 저장소 접근·API·교육

OSDR은 공통 온톨로지와 메타데이터 형식을 적용해 서로 다른 우주 실험 결과를 비교·통합·재분석할 수 있게 설계됐다.[1] 웹 검색·제출 포털과 API 외에도 **AWS Open Data Registry**에 S3·CLI 형태로 미러링돼 있으며, 이용 제한이 없는 것으로 안내된다.[3][7]

NASA는 분석 작업그룹(AWG), 무료 온라인 교육(생물정보학 GL4U·우주생물학 머신러닝), 고교생용 GeneLab 프로그램, 유럽우주국(ESA) 데이터 아카이브와의 공유 협력을 운영한다.[3] 2026년 3월 20일 발간된 NASA 과학임무국 FY2024 데이터 저장소 지표 보고서(`NASA/SP-20260001965`, DOI `10.64631/FYSV7532`)는 에임스 연구센터 BPS 산하 저장소로 OSDR을 수록했다.[6]

## 2026년 12월 NASA Data to Discovery Challenge

상설 공개 저장소와 별도로 NASA는 2026년 12월 14일 **총상금 38만 달러** 규모의 한시적 공모전 **Data to Discovery Challenge**를 발표했다(제안서 마감 **2027년 2월 23일**).[1][2] 경력 단계에 관계없이 연구자·독립 연구자·시민 과학자가 참여할 수 있으며, 기존 OSDR 데이터를 통합·재분석해 아르테미스(Artemis) 및 향후 달·화성 임무에 활용할 새 연구 결과를 제안하는 방식이다.[1][2]

- **트랙 A (정밀건강, Precision Health):** 우주비행 중 개인별 위험 평가와 회복력을 높이는 바이오마커·예측 모델·대응 표적 탐색.[1][2]
- **트랙 B (우주 작물, Space Crops):** 장기 임무 작물의 안정성·영양·수확량을 높이는 유전·환경·시스템 통찰 도출.[1][2]

## NASA 오픈 사이언스 데이터 저장소 미확인 사항

2026년 12월 20일 기준 Data to Discovery Challenge는 제안서 접수 초기 단계(2026년 12월~2027년 2월 23일)다.[2] 최종 선정팀, 공모를 통한 동료 검토(피어리뷰) 논문 출간 여부, 실제 우주 임무 건강관리·식량 체계 적용 결과는 미확인이다.[1][2]

## 자주 묻는 질문

### OSDR, GeneLab, ALSDA는 어떻게 다릅니까?

OSDR은 2021년 GeneLab(전사체·단백질체 등 오믹스 데이터)과 ALSDA(생리·표현형·행동·영상·환경 측정 데이터)를 하나로 묶은 NASA의 통합 저장소 이름입니다. [3][7]

### OSDR 데이터는 무료로 내려받아 재사용할 수 있습니까?

예. OSDR 웹 포털과 API, AWS Open Data Registry 미러를 통해 공개되며 AWS 안내 기준 데이터 이용 제한이 없습니다. [3][7]

### 2026년 12월 14일 발표된 Data to Discovery Challenge는 무엇입니까?

기존 OSDR 데이터를 재분석해 정밀건강(우주인 회복력)과 우주 작물(안정성·영양·수확량) 분야에서 출판 가능한 새 결과를 찾는 총상금 38만 달러 규모의 한시적 NASA 공모전입니다. [1][2]

### 공모전 제안서 마감일은 언제입니까?

공식 공모 안내 사이트 기준 2027년 2월 23일입니다. [2]

## 인용 문장

- NASA OSDR은 2021년 GeneLab을 확장해 에임스 생명과학 데이터 아카이브(ALSDA)를 통합한 저장소다. [3]
- OSDR은 오믹스·생리·표현형·행동·생체영상·환경 원격측정 등 다중 양식 우주 생명과학 데이터를 보관한다. [3][7]
- OSDR 데이터는 AWS Open Data Registry에 미러링돼 있으며 이용 제한이 없는 것으로 표기돼 있다. [7]
- 2026년 3월 20일 발간된 NASA FY2024 저장소 지표 보고서(NTRS 20260001965)는 OSDR을 에임스 연구센터 BPS 산하 저장소로 기록한다. [6]
- NASA는 2026년 12월 14일 정밀건강·우주 작물 2개 트랙, 총상금 38만 달러의 Data to Discovery Challenge를 발표했다. [1][2]
- 공모 제안서 마감은 2027년 2월 23일이며 선정 결과·동료 검토·실제 임무 적용은 미확인이다. [1][2]

## 연표

- 2021: NASA가 GeneLab을 확장하고 ALSDA를 통합해 OSDR을 출범했다. [3]
- 2025-09-04: NASA Science가 OSDR 공식 소개 페이지를 게시했다. [3]
- 2026-03-20: FY2024 과학 데이터 저장소 지표 보고서(NTRS 20260001965)가 발간됐다. [6]
- 2026-12-14: 기존 OSDR 데이터 기반 Data to Discovery Challenge(총상금 38만 달러)가 발표됐다. [1][2]
- 2027-02-23: Data to Discovery Challenge 제안서 제출 마감 예정일. [2]

## 출처

1. NASA Data to Discovery Challenge. NASA. 게시일 2026-12-14. https://www.nasa.gov/directorates/stmd/prizes-challenges-crowdsourcing-program/nasa-data-to-discovery-challenge/ (확인일 2026-12-20; tier 1: government or public registry)
2. Data to Discovery: Advancing space crops & astronaut health. NASA Data to Discovery Challenge. https://osdr.datatodiscoverychallenge.com/ (확인일 2026-12-20; tier 3: official site)
3. About OSDR - NASA Science. NASA Science. 게시일 2025-09-04. https://science.nasa.gov/biological-physical/data/osdr/ (확인일 2026-12-20; tier 1: government or public registry)
4. OSDR - FAQ - Frequently Asked Questions - NASA Science. NASA Science. https://science.nasa.gov/reference/osdr-faq/ (확인일 2026-12-20; tier 1: government or public registry)
5. Data Repository Portal Login - NASA Science. NASA Science. 게시일 2025-09-25. https://science.nasa.gov/biological-physical/data/osdr/data-repository-portal-login/ (확인일 2026-12-20; tier 1: government or public registry)
6. NASA Science Mission Directorate's FY2024 Science Data Repository Metrics Report. NASA Technical Reports Server (NTRS). 게시일 2026-03-20. https://ntrs.nasa.gov/citations/20260001965 (확인일 2026-12-20; tier 1: government or public registry)
7. NASA Space Biology Open Science Data Repository (OSDR) - Registry of Open Data on AWS. AWS Open Data Registry. https://registry.opendata.aws/nasa-osdr/ (확인일 2026-12-20; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "NASA 오픈 사이언스 데이터 저장소 (OSDR)." 버전 0673cb5b, 2026-12-20. https://mimirwiki.com/ko/wiki/nasa-open-science-data-repository
---

Canonical page: [https://mimirwiki.com/ko/wiki/nasa-open-science-data-repository](https://mimirwiki.com/ko/wiki/nasa-open-science-data-repository)
