---
title: "레퍼에이전트 (RepurAgent)"
subtitle: "신약 재창출 연구를 지원하는 인간 감독형 다중 에이전트 AI 시스템"
canonical_url: https://mimirwiki.com/ko/wiki/repuragent
language: ko
page_class: entity
revision_sha256: fc3252d7ee1644a0c64dce64028aa07379a687357a8aba84edae07345faa161d
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/repuragent.md
  txt: https://mimirwiki.com/ko/wiki/repuragent.txt
  json: https://mimirwiki.com/ko/wiki/repuragent.json
  jsonld: https://mimirwiki.com/ko/wiki/repuragent.jsonld
translations:
  en: https://mimirwiki.com/wiki/repuragent
  ja: https://mimirwiki.com/ja/wiki/repuragent
  zh: https://mimirwiki.com/zh/wiki/repuragent
  es: https://mimirwiki.com/es/wiki/repuragent
  de: https://mimirwiki.com/de/wiki/repuragent
  fr: https://mimirwiki.com/fr/wiki/repuragent
  pt: https://mimirwiki.com/pt/wiki/repuragent
  ru: https://mimirwiki.com/ru/wiki/repuragent
  it: https://mimirwiki.com/it/wiki/repuragent
  hi: https://mimirwiki.com/hi/wiki/repuragent
  ar: https://mimirwiki.com/ar/wiki/repuragent
---

> Canonical page: [https://mimirwiki.com/ko/wiki/repuragent](https://mimirwiki.com/ko/wiki/repuragent)

# 레퍼에이전트 (RepurAgent)

> 레퍼에이전트는 웁살라대학교와 REMEDi4ALL 협력 연구진이 개발한 오픈소스 다중 에이전트 신약 재창출 연구 도구이다. Nature 본지 게재는 확인되지 않아 bioRxiv 사전공개 논문(최신 v2, 2026년 8월 13일)을 기준으로 하며, 백혈병·코로나19·희귀질환 사례는 치료 효과가 입증된 결과가 아니라 연구진이 보고한 계산·회고 평가이다.

레퍼에이전트(RepurAgent, 저장소 표기 Repuragent)는 가설 생성부터 실험 데이터 분석까지 신약 재창출(drug repurposing) 계산 연구 과정을 지원하기 위해 개발된 인간 감독형(human-in-the-loop) 계층적 다중 에이전트 AI 시스템이다. 스웨덴 웁살라대학교 약학 생물정보학 연구그룹과 유럽연합(EU) 지원 컨소시엄 REMEDi4ALL 참여 연구진이 개발했으며, 계획·감독 에이전트와 연구·예측·데이터·보고 4개 하위 에이전트로 구성된다. 2026년 12월 23일 기준 확인된 공식 학술 기록은 동료평가 전 bioRxiv 사전공개 논문(v1 2026년 4월 22일, v2 2026년 8월 13일)이며, Nature 등 동료평가 학술지 게재는 확인되지 않았다. 로컬 단일 사용자용 저장소는 MIT 라이선스로 공개돼 있으나 웹 버전 저장소에는 라이선스 파일이 없다.

**다른 이름:** RepurAgent, Repuragent, Drug Repurposing Agentic System, 레퍼에이전트

## 핵심 정보

- **사전공개 논문 DOI:** 10.64898/2026.04.20.719538 (bioRxiv v1·v2) [1]
- **최신 사전공개 버전:** v2 (2026-08-13 게시) [1]
- **로컬 저장소 라이선스:** MIT 라이선스 (pharmbio/repuragent) [5]
- **웹 저장소 라이선스:** 라이선스 파일 없음 (pharmbio/repuragent-web) (기준 2026-12-23) [6]

## 기본 정보

- **개발 주체:** 웁살라대학교 약학 생물정보학 연구그룹 및 REMEDi4ALL 협력 연구진 [2]
- **논문 상태:** bioRxiv 사전공개 논문 (v1: 2026-04-22, v2: 2026-08-13), 학술지 게재 미확인 [1]
- **교신저자:** Ola Spjuth (웁살라대학교) [2]
- **구조:** 계획·감독 에이전트 + 하위 4개(연구·예측·데이터·보고) [1]
- **로컬 코드 라이선스:** MIT 라이선스 (Copyright 2026 pharmb.io) [5]
- **웹 코드 라이선스:** 미기재 (파일 없음) [6]
- **연계 컨소시엄:** REMEDi4ALL (Horizon Europe 101057442) [1]
- **호스팅 기반:** SciLifeLab Serve (수동 계정 승인 필요) [4]

## 레퍼에이전트 개요와 연구 배경

레퍼에이전트는 스웨덴 웁살라대학교 약학생명과학부 및 SciLifeLab 소속 연구진을 중심으로 카롤린스카 연구소, 스웨덴 화학생물학 컨소시엄(CBCS), 프라운호퍼 ITMP, 헬싱키대학교(FIMM), 괴팅겐 대학병원, Pixl Bio AB 소속 연구자들이 공동 개발했다.[1][2] SciLifeLab은 2010년 카롤린스카 연구소, KTH 왕립공대, 스톡홀름대학교, 웁살라대학교가 공동 설립한 스웨덴 국가 생명과학 연구 인프라이다.[8] 이 시스템은 EU Horizon Europe 과제(101057442)로 지원되는 신약 재창출 플랫폼 REMEDi4ALL의 데이터·도구·표준운영절차(SOP)를 기반으로 한다.[1][7]

두 판본의 bioRxiv 사전공개 논문 이해상충 공시에는 저자 두 명(Jordi Carreras Puigvert, Ola Spjuth)이 Pixl Bio AB 지분을 보유하고 있다고 명시돼 있다.[1][2] 프로젝트 문서는 레퍼에이전트를 인간 연구자를 대체하거나 완전 자율 신약을 발굴하는 도구가 아니라, 인간 감독 아래 다단계 계산 연구 흐름을 조율하는 개념증명(proof-of-concept) 프레임워크로 설명한다.[1][4]

## 레퍼에이전트 다중 에이전트 구조와 버전 2 변경 사항

bioRxiv 사전공개 논문과 GitHub README에 따르면 레퍼에이전트는 계획·감독 에이전트와 4개 전문 하위 에이전트가 협력하는 계층형 구조이다.[1][4]

| 구성 요소 | 문서화된 역할 |
| --- | --- |
| 계획 에이전트 (Planning) | SOP, 문헌, 이전 실행 사례를 바탕으로 요청을 실행 가능한 단계로 분해 |
| 감독 에이전트 (Supervisor) | 단계별 지시서를 작성해 하위 에이전트에 위임하고 결과를 점검하며 `plan.md` 갱신 |
| 연구 에이전트 (Research) | 문헌·SOP 검색, 질환 식별자 확인, 지식 그래프(OpenTargets, ChEMBL, UniProt, Reactome, KEGG, GWAS) 구축·탐색 |
| 예측 에이전트 (Prediction) | 사전 학습된 CPSign ADMET 모델(CYP 억제, hERG, Ames, P-gp, PAMPA, BBB, 용해도, 친유성) 실행 |
| 데이터 에이전트 (Data) | 업로드 표 점검, 후보 물질 점수화·순위 산출, 통계 계산 및 그림 생성 |
| 보고 에이전트 (Report) | 실행 결과와 근거를 묶어 최종 요약 보고서 작성 |

README에 따르면 버전 2는 파일 기반 계획 추적(`plan.md`), 화면상 작업 모니터, 감독자와 하위 에이전트 간 맥락 분리, BM25와 밀집 검색(ParentDocument)을 결합한 앙상블 SOP 검색기를 도입했고 SOP 문서 수도 4건에서 11건으로 늘렸다.[4] 에피소드 메모리는 사용자가 직접 'Remember this plan'을 눌렀을 때만 성공 사례를 저장하며 대화 상태는 SQLite에 기록된다.[4] 웹 서비스는 SciLifeLab Serve에서 수동 계정 승인 방식으로 운영되며, 로컬 단일 사용자판은 Docker 또는 Python 3.12+ 환경과 OpenAI API 키, CPSign용 JRE가 필요하다.[4]

## 레퍼에이전트 연구진 보고 사례 (사전공개 논문 v1·v2)

bioRxiv 사전공개 논문은 세 가지 질환 시나리오 평가 결과를 보고하며, 버전 1(2026년 4월 22일 게시)과 버전 2(2026년 8월 13일 게시) 사이에서 주장 범위와 일부 수치가 수정됐다.[1][2] 아래 내용은 모두 연구진이 사전공개 논문에서 보고한 계산·회고·전문가 평가 결과이며, 임상적으로 확인된 치료 효과가 아니다.[1][2]

- **급성골수성백혈병(AML):** 버전 1(웁살라 연구그룹 게시 페이지에도 동일 초록 수록)은 Google Co-Scientist가 찾은 질환 관련 경로의 최대 97%를 60분 이내에 재현했다고 보고했다.[2][3] 버전 2 초록은 해당 요약 대신 일반 LLM 기준선 대비 맹검 전문가 평가에서 더 참신하고 기전적 타당성이 높은 후보를 제시했다는 표현으로 바꿨다.[1]
- **코로나19 항바이러스 스크리닝(회고 분석):** 사전 정의된 임계치 없이 후보 화합물을 우선순위화하고 수동 검토에서 놓친 교란 변수를 지적했다고 보고했으며, AUC-ROC 수치는 버전 1에서 최대 0.98, 버전 2에서 최대 0.99로 기재됐다.[1][2]
- **다발성 설파타제 결핍증(MSD):** 5,000개 화합물 가운데 우선순위화한 고신뢰 후보 수를 버전 1에서는 82개, 버전 2에서는 81개로 보고했으며 분야 전문가들이 뒷받침했다고 기술했다.[1][2]

버전 2 수정 각주에서 연구진은 종단간(end-to-end) 자율 발굴이나 전 주기 포괄처럼 읽힐 수 있는 문구를 삭제하고, 일부 평가 지표가 임상 성공이 아닌 대리 지표(proxy)임을 명확히 밝혔다.[1]

## 레퍼에이전트 학술지 게재 현황, 라이선스, 미확인 사항

2026년 12월 23일 기준 직접 열어 확인한 학술 기록은 CC-BY 4.0 라이선스로 게시된 bioRxiv 사전공개 논문 `10.64898/2026.04.20.719538`(v1 2026년 4월 22일, v2 2026년 8월 13일)뿐이다.[1][2] Nature 본지 원문이나 Nature DOI는 2026년 12월 23일 확인에서 찾지 못했으므로, 본 문서는 bioRxiv 사전공개 논문과 저장소 자료만 근거로 작성됐다.[1][2][3]

GitHub 저장소를 직접 확인한 결과, 로컬 단일 사용자판 `pharmbio/repuragent`에는 `Copyright (c) 2026 pharmb.io` 표기의 **MIT 라이선스** `LICENSE` 파일이 포함돼 있다.[4][5] 반면 웹 버전 저장소 `pharmbio/repuragent-web`에는 2026년 12월 23일 기준 `LICENSE` 파일이 없다.[6] 독립 제3자 재현 평가, 제안된 후보 물질의 전향적 실험·임상 검증, 동료평가 학술지 게재 여부는 확인되지 않았다.[1][2]

## 자주 묻는 질문

### 레퍼에이전트 논문은 Nature에 게재됐나요?

2026년 12월 23일 기준 Nature 본지 원문이나 DOI는 확인되지 않았습니다. 확인된 공식 문헌은 bioRxiv 사전공개 논문 10.64898/2026.04.20.719538(v1 2026년 4월 22일, v2 2026년 8월 13일)입니다. [1][2][3]

### 백혈병·코로나19·MSD 사례는 치료 효과가 입증됐다는 뜻인가요?

아닙니다. 세 사례는 연구진이 사전공개 논문에서 보고한 계산·회고 분석 및 전문가 검토 결과이며, 임상시험이나 입증된 치료 효과가 아닙니다. [1][2]

### 레퍼에이전트 GitHub 저장소의 라이선스는 무엇인가요?

로컬 단일 사용자 저장소(pharmbio/repuragent)는 MIT 라이선스(Copyright 2026 pharmb.io)입니다. 웹 버전 저장소(pharmbio/repuragent-web)에는 2026년 12월 23일 기준 라이선스 파일이 없습니다. [5][6]

### bioRxiv 버전 1과 버전 2는 무엇이 다른가요?

버전 2(2026년 8월 13일)는 자율 발굴처럼 읽히는 표현을 축소하고 대리 지표 한계를 명시했습니다. 또한 AML 맹검 전문가 평가와 비에이전트 기준선을 추가했으며, 코로나19 AUC-ROC 최대치는 0.98에서 0.99로, MSD 우선순위 후보 수는 82개에서 81개로 변경했습니다. [1][2]

## 인용 문장

- 레퍼에이전트는 2026년 12월 23일 기준 Nature 게재가 확인되지 않았으며, bioRxiv 사전공개 논문(10.64898/2026.04.20.719538 v1·v2)에 문서화돼 있다. [1][2]
- 레퍼에이전트는 인간 감독 아래 계획·감독 에이전트와 연구·예측·데이터·보고 4개 하위 에이전트가 협업하는 구조이다. [1][4]
- 로컬 저장소 pharmbio/repuragent는 MIT 라이선스를 적용하고 있으나, 웹 저장소 pharmbio/repuragent-web에는 라이선스 파일이 없다. [5][6]
- 레퍼에이전트는 EU Horizon Europe 과제(101057442)로 지원되는 REMEDi4ALL의 데이터·도구·SOP 11건을 활용한다. [1][4][7]
- 연구진 보고 수치로 코로나19 회고 스크리닝 AUC-ROC 최대치는 v1 0.98·v2 0.99, MSD 고신뢰 후보 수는 5,000개 중 v1 82개·v2 81개이다. [1][2]
- 보고된 질환 사례 결과는 연구진의 사전공개 계산·회고 평가이며 확인된 임상 치료 효과가 아니다. [1][2]

## 연표

- 2026-04-22: bioRxiv 사전공개 논문 버전 1(10.64898/2026.04.20.719538v1)이 게시됐다. [2]
- 2026-08-13: 주장 범위를 축소하고 검증 지표를 갱신한 bioRxiv 버전 2(10.64898/2026.04.20.719538v2)가 게시됐다. [1]

## 출처

1. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. 게시일 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (확인일 2026-12-23; tier 2: academic or news)
2. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. 게시일 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (확인일 2026-12-23; tier 2: academic or news)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing. Pharmaceutical Bioinformatics Research Group (Uppsala University). 게시일 2026-04-20. https://pharmb.io/publication/2026-repuragent/ (확인일 2026-12-23; tier 3: official site)
4. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (확인일 2026-12-23; tier 3: official site)
5. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (확인일 2026-12-23; tier 3: official site)
6. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (확인일 2026-12-23; tier 3: official site)
7. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (확인일 2026-12-23; tier 2: academic or news)
8. SciLifeLab. Science for Life Laboratory (SciLifeLab). https://www.scilifelab.se/ (확인일 2026-12-23; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "레퍼에이전트 (RepurAgent)." 버전 fc3252d7, 2026-12-23. https://mimirwiki.com/ko/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/ko/wiki/repuragent](https://mimirwiki.com/ko/wiki/repuragent)
