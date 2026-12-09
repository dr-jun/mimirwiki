---
title: "시펄 레아1 (SiPearl Rhea1)"
subtitle: "프랑스 시펄이 유럽 프로세서 이니셔티브(EPI)로 설계한 80코어 Arm Neoverse V1 기반 HPC·AI 서버용 CPU"
canonical_url: https://mimirwiki.com/ko/wiki/sipearl-rhea1
language: ko
page_class: entity
revision_sha256: 845e12780c989986c2207ac47de88baa9ba235ee604e17182cfd404d380993f9
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/sipearl-rhea1.md
  txt: https://mimirwiki.com/ko/wiki/sipearl-rhea1.txt
  json: https://mimirwiki.com/ko/wiki/sipearl-rhea1.json
  jsonld: https://mimirwiki.com/ko/wiki/sipearl-rhea1.jsonld
translations:
  en: https://mimirwiki.com/wiki/sipearl-rhea1
  ja: https://mimirwiki.com/ja/wiki/sipearl-rhea1
  zh: https://mimirwiki.com/zh/wiki/sipearl-rhea1
  es: https://mimirwiki.com/es/wiki/sipearl-rhea1
  de: https://mimirwiki.com/de/wiki/sipearl-rhea1
  fr: https://mimirwiki.com/fr/wiki/sipearl-rhea1
  pt: https://mimirwiki.com/pt/wiki/sipearl-rhea1
  ru: https://mimirwiki.com/ru/wiki/sipearl-rhea1
  it: https://mimirwiki.com/it/wiki/sipearl-rhea1
  hi: https://mimirwiki.com/hi/wiki/sipearl-rhea1
  ar: https://mimirwiki.com/ar/wiki/sipearl-rhea1
---

> Canonical page: [https://mimirwiki.com/ko/wiki/sipearl-rhea1](https://mimirwiki.com/ko/wiki/sipearl-rhea1)

# 시펄 레아1 (SiPearl Rhea1)

> 시펄 레아1은 TSMC N6 공정·610억 트랜지스터로 구현된 유럽 1세대 고성능 서버 CPU로, 80개 Arm Neoverse V1 코어, 패키지 내 HBM 4스택, DDR5 4채널, PCIe Gen5 104레인을 통합했다. 2026년 9월 유럽 슈퍼컴퓨터 JUPITER 통합용 첫 물량이 Bull에 인도됐으며, 12월 3일에는 네덜란드 악셀레라 AI(Axelera AI)와 함께 레아1 CPU와 Europa AI 가속기 4개를 결합한 유럽형 AI 서버를 공개했다.

시펄 레아1(SiPearl Rhea1)은 프랑스 팹리스 반도체 기업 시펄(SiPearl)이 유럽 프로세서 이니셔티브(EPI)를 바탕으로 엑사스케일 슈퍼컴퓨터와 주권형 AI 데이터센터를 위해 설계한 80코어 Arm Neoverse V1 기반 서버 CPU이다.

**다른 이름:** SiPearl Rhea1, Rhea1, RHEA1, 레아1

## 핵심 정보

- **설계사:** 시펄 (SiPearl, 프랑스 / EPI 프로젝트) [6]
- **아키텍처·코어:** Arm Neoverse V1 80코어 (256비트 SVE x2) [4]
- **공정·트랜지스터:** TSMC N6 / 610억 트랜지스터 [4]
- **메모리·I/O:** HBM 4스택 + DDR5 4채널, PCIe Gen5 104레인 [4]
- **2026년 도입:** JUPITER 인도(9월), Axelera AI 서버(12월) (기준 2026-12-03) [2]

## 기본 정보

- **설계사:** SiPearl (2019년 6월 설립) [6]
- **기반 사업:** 유럽 프로세서 이니셔티브 (EPI) [4]
- **제조 공정:** TSMC N6 (610억 트랜지스터) [4]
- **코어·명령어셋:** Arm Neoverse V1 80코어 (ARMv8.4 + SVE) [4]
- **캐시 구성:** 코어당 L1 64KB·L2 1MB, SLC 80MB(CMN-700) [4]
- **메모리 계층:** 패키지 내 HBM 4스택 + DDR5 4채널 [4]
- **고속 I/O:** PCIe Gen5 104레인 [4]
- **최초 HPC 통합:** 유럽 JUPITER 슈퍼컴퓨터 (Bull, 2026-09) [2]

## 시펄 레아1의 아키텍처와 계층형 메모리 설계

프랑스 팹리스 기업 시펄이 EU 지원 유럽 프로세서 이니셔티브(EPI)와 2020년 4월 Arm 라이선스 계약을 바탕으로 설계한 레아1은 TSMC N6 공정에 610억 개 트랜지스터를 집적한 서버용 프로세서이다.[4][6] ARMv8.4 명령어셋 기반 Arm Neoverse V1 코어 80개를 탑재하고 코어당 256비트 SVE(Scalable Vector Extension) 유닛 2개를 두어 과학 시뮬레이션용 FP64·FP32와 AI 연산용 BF16·INT8을 모두 처리한다.[4]

각 코어는 64KB L1·1MB 전용 L2 캐시를 갖추고 Arm CoreLink CMN-700 메쉬 위에 80MB 시스템 레벨 캐시(SLC)를 공유한다.[4] 특히 메모리 대역폭 병목이 큰 전산유체역학·기상 모델링을 위한 패키지 내 HBM 4스택과 대용량·저지연 데이터 처리를 위한 DDR5 4채널(채널당 최대 2 DIMM)을 결합했으며, 가속기·네트워크 연결용 PCIe Gen5 104레인을 제공한다.[4]

## 유럽 JUPITER 슈퍼컴퓨터용 첫 인도

시펄이 2026년 5월 레아1 실리콘 초기 구동(bring-up) 성공을 발표하고 10월 엔지니어링 블로그로 아키텍처를 공개한 가운데, 아토스(Atos) 그룹 산하 불(Bull)은 2026년 9월 22일 유럽 최고속 운영 슈퍼컴퓨터인 JUPITER에 통합할 첫 레아1 CPU 물량을 인도받았다고 발표했다.[2][4][5]

JUPITER 같은 고성능컴퓨팅(HPC) 환경에서 레아1은 높은 메모리 대역폭을 바탕으로 과학 시뮬레이션과 시스템 제어를 담당하는 유럽 자체 서버 CPU 역할을 맡는다.[2][4]

## 2026년 12월 악셀레라 AI와의 유럽형 AI 서버 발표

2026년 12월 3일 파리 엘리제궁 테크 크리에이터 서밋에서 시펄과 네덜란드 반도체 스타트업 악셀레라 AI(Axelera AI)는 레아1 CPU와 악셀레라 AI의 PCIe형 Europa AI 가속기를 결합한 유럽 주권형 AI 서버를 공동 발표했다.[1][7]

이 서버에서 레아1 CPU는 HBM·DDR5 메모리와 104개 PCIe Gen5 레인을 관리하는 호스트 프로세서 역할을 수행하고, 45와트급 Europa AI 가속기 4개가 전용 AI 추론 연산을 분담한다.[4][7] 더 레지스터(The Register)는 양사가 미국산 하드웨어 의존도를 낮추려는 유럽 공공기관·연구기관·기업용 대안을 제시했으나, Europa 가속기는 초대형 학습용 GPU의 직접 경쟁 제품이라기보다 저전력 추론에 초점을 맞춘 칩이라고 전했다.[7]

## 상용화 현황과 미확인 사항

레아1의 초기 구동, JUPITER용 첫 인도, 악셀레라 AI와의 공동 서버 발표가 이어졌으나 상용 공급은 초기 단계에 있다.[1][2][4] 2026년 12월 6일 기준으로 공동 발표된 AI 서버의 양산 규모, 실제 출하 지역, 가격, 그리고 레아1 탑재 시스템의 제3자 독립 성능·전력 검증 결과는 확인되지 않았다.[1][7]

## 자주 묻는 질문

### 새 유럽 AI 서버에서 레아1 CPU와 악셀레라 AI 가속기는 역할을 어떻게 나누나요?

80코어 Arm 호스트 CPU인 레아1이 HBM·DDR5 메모리와 PCIe Gen5 104레인 및 시스템 제어를 맡고, 45W급 Europa PCIe 가속기 4개가 전용 AI 추론 연산을 담당합니다. [4][7]

### JUPITER 슈퍼컴퓨터 도입과 12월 AI 서버 발표는 어떤 관계인가요?

두 사례 모두 동일한 유럽 설계 레아1 CPU의 적용처입니다. 9월 Bull 인도는 유럽 슈퍼컴퓨터 JUPITER의 HPC 통합용이고, 12월 3일 발표는 레아1을 유럽산 AI 가속기와 결합해 주권형 AI 데이터센터로 확장한 사례입니다. [1][2][7]

### 레아1이 HBM과 DDR5 메모리를 함께 탑재한 이유는 무엇인가요?

패키지 내 HBM 4스택으로 기상 모델링·유체역학 같은 고대역폭 HPC 연산을 처리하고, DDR5 4채널로 대용량 데이터셋과 지연 민감 워크로드를 동시에 지원하기 위해서입니다. [4]

### 레아1 AI 서버의 양산 규모와 독립 성능 벤치마크가 공개되었나요?

아니요. 2026년 12월 6일 기준으로 AI 서버 양산 규모, 실제 출하 지역, 그리고 제3자의 독립 성능·전력 검증 결과는 아직 공개되지 않았습니다. [7]

## 인용 문장

- 시펄 레아1은 유럽 프로세서 이니셔티브(EPI)로 TSMC N6 공정·610억 트랜지스터에 구현된 80코어 Arm Neoverse V1 서버 CPU이다. [4][6]
- 레아1은 패키지 내 HBM 4스택, DDR5 4채널, 80MB 시스템 레벨 캐시, 코어당 256비트 SVE 2기, PCIe Gen5 104레인을 갖췄다. [4]
- 2026년 9월 22일 Bull은 유럽 슈퍼컴퓨터 JUPITER에 통합할 첫 레아1 CPU 물량을 시펄로부터 인도받았다고 발표했다. [2]
- 2026년 12월 3일 시펄과 악셀레라 AI는 레아1 CPU와 PCIe형 Europa AI 가속기 4개를 결합한 유럽형 AI 서버를 공동 발표했다. [1][7]
- 2026년 12월 6일 기준 AI 서버 양산 규모, 실제 출하 지역 및 독립 성능·전력 검증 결과는 미확인 상태이다. [7]

## 연표

- 2019-06-01: 필립 노통이 유럽 프로세서 이니셔티브(EPI) 상용화를 위해 프랑스에 시펄을 설립했다. [6]
- 2020-04-01: 시펄이 레아1 설계를 위해 Arm과 Neoverse V1 라이선스 계약을 체결했다. [6]
- 2026-05-01: 시펄이 레아1 프로세서 초기 구동(bring-up) 성공을 발표했다. [5]
- 2026-09-22: Bull이 유럽 JUPITER 슈퍼컴퓨터 통합용 첫 레아1 CPU 인도를 발표했다. [2]
- 2026-12-03: 시펄과 악셀레라 AI가 파리에서 레아1 CPU와 Europa 가속기를 결합한 유럽 주권형 AI 서버를 공개했다. [1][7]

## 출처

1. SiPearl and Axelera AI Joint European AI Server Press Release. SiPearl. 게시일 2026-12-03. https://sipearl.com/wp-content/uploads/2026/12/PR_SiPearl_Axelera_Ai_first_AI_European_server_VEN.pdf (확인일 2026-12-06; tier 3: official site)
2. SiPearl Delivers the First Rhea1 CPUs to Bull for Integration Into JUPITER. Bull (Eviden / Atos Group). 게시일 2026-09-22. https://www.bull.com/en/press-releases/sipearl-delivers-the-first-rhea1-cpus-to-bull-for-integration-into-jupiter-europes-fastest-operating-supercomputer (확인일 2026-12-06; tier 3: official site)
3. SiPearl Official Press Kit (April 2026). SiPearl. 게시일 2026-04-01. https://sipearl.com/wp-content/uploads/2026/04/SiPearl_presskit_April_26.pdf (확인일 2026-12-06; tier 3: official site)
4. Rhea1: From Compilation to Execution. SiPearl. 게시일 2026-10-29. https://sipearl.com/fr/rhea1-from-compilation-to-execution (확인일 2026-12-06; tier 3: official site)
5. SiPearl Rhea1 Bring-Up Announcement. SiPearl. 게시일 2026-05-01. https://sipearl.com/wp-content/uploads/2026/05/PR_Rhea1_announcement_VDEF.pdf (확인일 2026-12-06; tier 3: official site)
6. Designing the European Processor - SiPearl. SiPearl. 게시일 2026-08-04. https://sipearl.com/european-processor (확인일 2026-12-06; tier 3: official site)
7. CPU Collab Releases Sovereign Server for European AI. The Register. 게시일 2026-12-03. https://www.theregister.com/systems/2026/12/03/cpu-collab-releases-sovereign-server-for-european-ai/5314408 (확인일 2026-12-06; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "시펄 레아1 (SiPearl Rhea1)." 버전 845e1278, 2026-12-06. https://mimirwiki.com/ko/wiki/sipearl-rhea1
---

Canonical page: [https://mimirwiki.com/ko/wiki/sipearl-rhea1](https://mimirwiki.com/ko/wiki/sipearl-rhea1)
