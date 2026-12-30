---
title: "리퍼에이전트 (RepurAgent)"
subtitle: "이미 있는 약의 새 쓰임을 찾는 AI 에이전트"
canonical_url: https://mimirwiki.com/ko/wiki/repuragent
language: ko
page_class: entity
revision_sha256: 8dfdb285dbe084fbf26114de55e620c3e0d0cc7f42828aa5e8605be76b8aab9b
date_modified: 2026-12-29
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

# 리퍼에이전트 (RepurAgent)

> 리퍼에이전트는 웁살라대학교가 만든 약물 재창출용 AI 시스템으로, 2026년 12월 23일 npj Digital Medicine 논문에서 희귀병 약 후보를 5,159개 물질 가운데 81개로 좁혔다. AI 에이전트 여섯이 연구 단계를 나누고 사람이 실행 전에 계획을 승인한다. 전문가가 출처를 모르고 채점한 백혈병 시험에서 새롭고 그럴듯한 후보의 비율은 리퍼에이전트가 18%, 일반 언어 모델이 3%였다. 이미 발표된 코로나19 실험 자료에서는 전문가의 선택과 거의 같게 순위를 매겼다(순위 정확도 AUC-ROC 0.987, 최고는 1). 후보 약을 새로 실험해 확인하는 일은 아직 남아 있다. 내 컴퓨터에 내려받아 쓰는 코드는 MIT 라이선스로 무료다.

리퍼에이전트는 이미 허가된 약을 다른 병에 쓸 수 있는지(약물 재창출) 찾는 일을 돕는 오픈소스 AI 시스템이다. 스웨덴 웁살라대학교 연구팀이 유럽 공동연구 REMEDi4ALL과 함께 리퍼에이전트를 만들었다.

**다른 이름:** RepurAgent, Repuragent, Drug Repurposing Agentic System, 레퍼에이전트

## 핵심 정보

- **개발 주체:** 스웨덴 웁살라대학교·유럽 REMEDi4ALL 공동연구팀 [1]
- **학술지 게재:** 2026년 12월 23일 npj Digital Medicine 게재 [1]
- **시스템 구조:** AI 에이전트 6개 분업과 사람의 사전 계획 승인 [1]
- **백혈병 시험 결과:** 새롭고 그럴듯한 후보 18%(GPT-5.2는 3%) [1]
- **희귀병 후보 압축:** 다발성 설파타제 결핍증 5,159개 중 고신뢰 81개 [1]
- **사용 조건:** 로컬 코드 MIT 라이선스 무료 공개, 웹 판은 수동 승인 [6]

## 기본 정보

- **시스템 이름:** 리퍼에이전트 (RepurAgent) [5]
- **개발 기관:** 웁살라대학교 약학정보학 연구실·REMEDi4ALL [1]
- **게재 학술지:** npj Digital Medicine (2026년 12월 23일) [1]
- **논문 DOI:** 10.1038/s41746-026-03749-1 [1]
- **에이전트 구성:** 6개(계획·감독·조사·예측·자료 분석·보고) [1]
- **사람 개입 방식:** 실행 전 과학자가 명시적 계획을 검토하고 승인 [1]
- **백혈병 평가(신규+타당):** 리퍼에이전트 18%, GPT-5.2 3%, 구글 Co-Scientist 12.5% [1]
- **코로나19 순위(AUC-ROC):** 기준 없음 0.987, 기준 제공 1.00 [1]
- **희귀병(MSD) 평가:** 5,159개 중 고신뢰 81개(외부 전문가 1개 유망 평가) [1]
- **라이선스:** MIT 라이선스(깃허브 로컬 코드) [6]
- **웹 서비스:** repuragent.serve.scilifelab.se(계정 수동 승인) [5]

## 리퍼에이전트의 개요와 발표 경과

리퍼에이전트는 이미 허가된 의약품의 새로운 치료 용도를 찾는 약물 재창출 연구를 돕는 오픈소스 다중 에이전트 AI 시스템이다.[1][5] 스웨덴 웁살라대학교 연구팀이 유럽 약물 재창출 공동연구 플랫폼인 REMEDi4ALL의 자료와 표준 작업 절차(SOP)를 바탕으로 리퍼에이전트를 개발했다.[1][8]

기존 계산 도구는 대부분 후보 약 목록을 만드는 단계에서 멈춘다.[2] 웁살라대학교 연구팀은 리퍼에이전트가 문헌 조사, 약물 독성 예측, 실험 자료 분석, 근거 보고서 작성까지 전 과정을 지원하도록 설계했다.[1][2]

연구팀은 2026년 4월 22일 bioRxiv에 초고 1판을 올리고 8월 13일 2판을 공개했다.[3][4] 이어 연구팀은 12월 13일 파리 NeurIPS 2026 워크숍에서 리퍼에이전트를 발표했다.[2] 동료 심사를 거친 학술지 npj Digital Medicine은 2026년 12월 17일 이 논문을 채택했고 12월 23일 온라인에 게재했다.[1]

## 여섯 AI 에이전트의 역할과 사람 승인 절차

리퍼에이전트는 연구 요청을 여섯 AI 에이전트(다음에 할 일을 스스로 정하고 도구를 쓰는 프로그램)에 나눠 맡긴다.[1][5] 어떤 작업도 시작하기 전에 담당 과학자가 실행 계획을 직접 검토하고 고쳐 승인해야 한다.[1]

| 에이전트 | 하는 일 |
| --- | --- |
| 계획 | 연구 요청을 표준 절차와 과거 성공 사례에 맞춰 실행 단계로 나눈다 |
| 감독 | 단계마다 전문 에이전트에 일을 맡기고 결과를 확인해 진행을 기록한다 |
| 조사 | 논문을 찾고 유전자·단백질·경로·약물의 관계 자료를 모은다 |
| 예측 | 약이 몸에서 어떻게 움직이고 독성이 있는지 미리 만든 모델로 예측한다 |
| 자료 분석 | 실험 자료를 합치고 후보 물질의 점수와 순위를 매긴다 |
| 보고 | 전체 실행 결과를 확보한 근거와 함께 최종 요약으로 정리한다 |

로컬 버전 2에서 감독 에이전트는 진행 계획을 별도 파일에 기록하며, 각 전문 에이전트에 필요한 요약만 전달해 맥락을 분리한다.[5] 시스템은 과거 성공 사례를 기억하는 일화 기억 기능과 REMEDi4ALL 표준 절차 문서 11건 검색 기능도 함께 갖춘다.[5]

## 세 가지 질병 시험 결과

2026년 12월 23일 npj Digital Medicine 논문은 리퍼에이전트를 세 가지 질병 연구 사례에서 검증한 결과를 보고했다.[1]

| 병 | 한 일 | 결과 |
| --- | --- | --- |
| 급성 골수성 백혈병(혈액암) | 전문가가 어느 시스템의 후보인지 모르고 채점 | 새롭고 그럴듯한 후보: 리퍼에이전트 18%, 일반 언어 모델(GPT-5.2) 3%, 구글 Co-Scientist 12.5% |
| 코로나19 | 이미 발표된 항바이러스 실험 자료를 다시 분석 | 기준을 주지 않아도 전문가 선택과 거의 같음(AUC-ROC 0.987), 기준을 주면 똑같음(1.00) |
| 다발성 설파타제 결핍증(아주 드문 유전병) | 5,159개 물질의 재창출 가능성 순위를 매김 | 높은 신뢰도 81개 선별, 외부 전문가가 이 가운데 1개를 유망하다고 따로 꼽음 |

백혈병 평가에서 GPT-5.2는 리퍼에이전트보다 타당성(0.79 대 0.57)과 개발 가능성(0.58 대 0.40) 점수가 더 높았다.[1] 논문은 일반 언어 모델이 고른 상위 후보의 37%가 이미 백혈병 치료에 쓰이는 약이었던 반면 리퍼에이전트는 7%에 그쳤기 때문이라고 설명한다.[1]

연구팀은 외부 시스템인 구글 Co-Scientist를 다시 돌릴 수 없어 발표된 후보 한 묶음과만 비교했다.[1] 따라서 논문은 이 결과가 전체 우열을 뜻하지는 않는다고 설명한다.[1] AUC-ROC는 순위를 얼마나 잘 매겼는지를 0에서 1까지로 나타낸 값이다. 논문은 리퍼에이전트가 몇 주 걸린 전문가의 순위 매기기를 몇 분 만에 재현했다고 적는다.[1]

## 연구의 한계와 이해관계 공개

논문은 리퍼에이전트가 제시한 후보 약을 앞으로 실제 실험실에서 검증하는 일이 가장 중요한 남은 과제라고 강조한다.[1] 연구팀은 백혈병 후보 물질을 아직 실험하지 않았으며, 코로나19 사례도 과거에 발표된 실험 자료를 다시 분석한 결과다.[1]

다발성 설파타제 결핍증 사례에서 외부 전문가가 유망하다고 꼽은 후보 물질 1개는 지식재산 문제 때문에 논문에서 이름을 밝히지 않았다.[1] 리퍼에이전트가 제시한 후보는 앞으로 실험으로 확인해야 하는 가설이다.[1]

한편 논문의 이해관계 선언에서 저자 두 명(조르디 카레라스 푸이그베르트, 올라 슈피우트)은 스웨덴 기업 Pixl Bio AB의 지분을 보유하고 있다고 밝혔다.[1]

## 이용 방법과 공개 코드

웁살라대학교 연구팀은 개인 컴퓨터에 내려받아 쓰는 리퍼에이전트 로컬 판을 깃허브에 MIT 라이선스로 무료 공개했다.[5][6] 사용자가 로컬 판을 실행하려면 도커 데스크톱 또는 파이썬 3.12 이상과 자바 실행 환경(CPSign 예측 모델용), 그리고 오픈AI API 키가 필요하다.[5]

로컬 판은 대화 기록과 업로드 자료, 데이터베이스를 모두 사용자 컴퓨터 안에만 저장하며 외부 접속을 차단한 채 로컬 주소에서만 작동한다.[5] 설치 없이 브라우저로 쓰는 웹 판(https://repuragent.serve.scilifelab.se/)도 열려 있다.[1][5] 연구실 담당자는 웹 판 계정 신청을 직접 검토해 승인한다.[5] 웹 판의 소스 코드 역시 깃허브의 별도 저장소(pharmbio/repuragent-web)에 공개돼 있다.[1][5][7]

## 자주 묻는 질문

### 리퍼에이전트(RepurAgent)는 무엇인가요?

리퍼에이전트는 웁살라대학교와 유럽 REMEDi4ALL 연구팀이 개발한 오픈소스 약물 재창출 AI 시스템입니다. AI 에이전트 여섯이 사람의 감독 아래 문헌 조사, 독성 예측, 실험 자료 분석, 보고서 작성을 나눠 맡습니다. [1][5][8]

### 리퍼에이전트가 실제 새 약을 찾아낸 것인가요?

아닙니다. 리퍼에이전트는 후보 약의 순위를 매겼고, 그 후보로 치료제가 나온 적은 없습니다. 다발성 설파타제 결핍증에서 5,159개 물질을 81개로 좁혔으며, 논문은 실험실에서 확인하는 일이 더 필요하다고 적습니다. [1]

### 리퍼에이전트 연구는 동료 심사 학술지에 실렸나요?

네, 리퍼에이전트 논문은 2026년 12월 17일 동료 심사 학술지 npj Digital Medicine에 채택되어 12월 23일 게재됐습니다. 연구팀은 앞서 2026년 4월과 8월에 bioRxiv 초고 두 판을 공개했습니다. [1][3][4]

### 리퍼에이전트를 구글 Co-Scientist와 비교하면 어떤가요?

백혈병 시험에서 새롭고 그럴듯한 후보의 비율은 리퍼에이전트 18%, 구글 Co-Scientist 12.5%, GPT-5.2 3%였습니다. 전문가는 어느 시스템의 후보인지 모르고 채점했습니다. Co-Scientist는 발표된 후보 한 묶음만 비교했으므로 논문은 전체 우열을 말하지 않습니다. [1]

### 리퍼에이전트는 무료로 쓸 수 있나요?

웁살라대학교가 로컬 판 소스 코드를 MIT 라이선스로 무료 공개해 누구나 내려받을 수 있으며, 실행할 때 본인의 오픈AI API 키가 필요합니다. 설치 없는 웹 판도 제공되지만 담당자가 계정 신청을 수동으로 승인합니다. [5][6][7]

### 리퍼에이전트를 쓸 때 사람이 필요한가요?

네, 필요합니다. 과학자가 작업 계획을 검토하고 승인해야 여섯 AI 에이전트가 조사와 분석을 시작합니다. [1][5]

## 인용 문장

- 웁살라대학교 연구팀의 리퍼에이전트 논문은 2026년 12월 17일 채택되어 12월 23일 동료 심사 학술지 npj Digital Medicine에 게재됐다. [1]
- 리퍼에이전트는 여섯 AI 에이전트가 역할을 나누며 과학자가 실행 전에 명시적 계획을 승인하도록 설계됐다. [1][5]
- 전문가가 출처를 모르고 채점한 백혈병 시험에서 새롭고 그럴듯한 후보 비율은 리퍼에이전트 18%, 일반 언어 모델(GPT-5.2) 3%, 구글 Co-Scientist 12.5%였다. [1]
- 백혈병 평가에서 GPT-5.2는 타당성(0.79 대 0.57)과 개발 가능성(0.58 대 0.40) 평균이 높았으며, 이는 기존 백혈병 치료제 비중(37% 대 7%) 때문이라고 논문이 설명한다. [1]
- 코로나19 기존 실험 자료 재분석에서 리퍼에이전트는 기준 없이 AUC-ROC 0.987, 기준 제공 시 1.00으로 전문가 선택과 일치했다. [1]
- 다발성 설파타제 결핍증 평가에서 리퍼에이전트는 5,159개 물질 중 고신뢰 후보 81개를 선별했고 외부 전문가가 1개를 유망 후보로 꼽았다. [1]
- 웁살라대학교는 리퍼에이전트 로컬 코드를 MIT 라이선스로 공개했으며 수동 승인 방식의 웹 서비스와 웹 코드도 함께 제공한다. [5][6][7]

## 연표

- 2026-04-22: 웁살라대학교 연구팀이 bioRxiv에 리퍼에이전트 초고 1판을 공개했다. [4]
- 2026-08-13: 연구팀이 bioRxiv에 리퍼에이전트 초고 2판을 올렸다. [3]
- 2026-12-13: 딘 롱 후인 연구원이 파리 NeurIPS 2026 ML4Molecules 워크숍에서 리퍼에이전트를 발표했다. [2]
- 2026-12-17: 동료 심사 학술지 npj Digital Medicine이 리퍼에이전트 논문을 채택했다. [1]
- 2026-12-23: npj Digital Medicine이 리퍼에이전트 논문을 온라인에 정식 게재했다. [1]

## 출처

1. Human-supervised agentic AI for hypothesis generation and experimental assistance in drug repurposing. npj Digital Medicine. 게시일 2026-12-23. https://www.nature.com/articles/s41746-026-03749-1 (확인일 2026-12-29; tier 2: academic or news)
2. RepurAgent presented at NeurIPS 2026 in Paris. 웁살라대학교. 게시일 2026-12-13. https://pharmb.io/news/2026-12-13-repuragent-neurips-2026/ (확인일 2026-12-29; tier 3: official site)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. 게시일 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (확인일 2026-12-29; tier 2: academic or news)
4. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. 게시일 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (확인일 2026-12-29; tier 2: academic or news)
5. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (확인일 2026-12-29; tier 3: official site)
6. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (확인일 2026-12-29; tier 3: official site)
7. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (확인일 2026-12-29; tier 3: official site)
8. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (확인일 2026-12-29; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "리퍼에이전트 (RepurAgent)." 버전 8dfdb285, 2026-12-29. https://mimirwiki.com/ko/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/ko/wiki/repuragent](https://mimirwiki.com/ko/wiki/repuragent)
