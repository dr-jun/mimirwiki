---
title: "플라이게이트 (FlyGate)"
subtitle: "시판 전 신약 결합 예측과 시판 후 이상사례 검토를 연결한 오픈소스 AI 에이전트"
canonical_url: https://mimirwiki.com/ko/wiki/flygate
language: ko
page_class: entity
revision_sha256: 836bb4a047ccf191a045ba26cc6e6c2b6e5b356d7ba8f6e61c3c92577c97bf05
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/flygate.md
  txt: https://mimirwiki.com/ko/wiki/flygate.txt
  json: https://mimirwiki.com/ko/wiki/flygate.json
  jsonld: https://mimirwiki.com/ko/wiki/flygate.jsonld
translations:
  en: https://mimirwiki.com/wiki/flygate
  ja: https://mimirwiki.com/ja/wiki/flygate
  zh: https://mimirwiki.com/zh/wiki/flygate
  es: https://mimirwiki.com/es/wiki/flygate
  de: https://mimirwiki.com/de/wiki/flygate
  fr: https://mimirwiki.com/fr/wiki/flygate
  pt: https://mimirwiki.com/pt/wiki/flygate
  ru: https://mimirwiki.com/ru/wiki/flygate
  it: https://mimirwiki.com/it/wiki/flygate
  hi: https://mimirwiki.com/hi/wiki/flygate
  ar: https://mimirwiki.com/ar/wiki/flygate
---

> Canonical page: [https://mimirwiki.com/ko/wiki/flygate](https://mimirwiki.com/ko/wiki/flygate)

# 플라이게이트 (FlyGate)

> 플라이게이트는 Apache-2.0 라이선스의 오픈소스 AI 에이전트 워크플로로, 시판 전 결합 예측(FlyDiscovery), 시판 후 미국 FDA FAERS 이상사례 분류(FlyVigilance), 3단 주장 검증(크리틱)을 결합한다. 2026년 11월 서울 AI Day Seoul과 함께 열린 해커톤에서 우승해 NVIDIA DGX Spark를 받았다. 성능 수치는 모두 프로젝트 자체 평가이며, 실시간 감시나 임상·규제 결정을 대체하지 않는다.

플라이게이트(FlyGate, Project-FlyGate)는 신약 후보의 표적 결합 예측(FlyDiscovery)과 시판 후 이상사례 검토(FlyVigilance)를 한 흐름으로 연결하고 근거를 넘는 주장을 반려하도록 설계한 한국발 오픈소스(Apache-2.0) AI 에이전트 프로젝트다. 소스 코드와 평가 문서는 GitHub에 공개돼 있으며, 웹 대시보드(flygate.kr)와 NVIDIA API 키가 필요한 로컬 명령줄 인터페이스(CLI)를 제공한다.

**다른 이름:** FlyGate, Project-FlyGate, FlyDiscovery, FlyVigilance

## 핵심 정보

- **라이선스:** Apache-2.0 (오픈소스) [5]
- **구성 모듈:** FlyDiscovery (시판 전) + FlyVigilance (시판 후) [5]
- **해커톤 수상:** AI Day Seoul 2026 연계 해커톤 우승 (DGX Spark 수령, 결선 2026-11-10) (기준 2026-11-15) [1]
- **FAERS 수록 범위 (자체 자료):** 2012Q4~2026Q2 (55개 분기, 고유 사례 17,585,242건) (기준 2026-09-28) [6]
- **실행 요구사항:** macOS·Linux·Windows WSL, Python 3.10+, NVIDIA API 키 (TypeSafe 키 선택) [5]

## 기본 정보

- **프로젝트명:** FlyGate (Project-FlyGate) [5]
- **구성:** FlyDiscovery (시판 전) · FlyVigilance (시판 후) [5]
- **라이선스:** Apache-2.0 [5]
- **팀 구성:** 5인 팀 (신약개발·의료 AI 연구자 및 현직 약사) [2]
- **수상:** 해커톤 우승, NVIDIA DGX Spark 수령 (AI Day Seoul 2026) (기준 2026-11-15) [1]
- **주요 기술:** NVIDIA Nemotron, BioNeMo NIM, Agent Skills, NemoClaw·OpenShell·OpenClaw, TypeSafe AI Jev [7]
- **웹사이트:** https://flygate.kr/ [4]
- **저장소:** github.com/Team-FlyGate/Project-FlyGate [5]

## 플라이게이트 개요, 팀 구성 및 2026년 해커톤 우승

**플라이게이트(FlyGate, Project-FlyGate)**는 시판 전 신약 후보 물질의 결합 예측과 시판 후 이상사례 검토를 한 흐름으로 연결하고, 검사 단계(크리틱)에서 근거 범위를 넘는 결론을 반려하도록 설계한 오픈소스(Apache-2.0) AI 에이전트 프로젝트다.[4][5] 디지털 인사이트(2026년 11월 11일)에 따르면 FlyGate 팀은 신약개발·의료 AI 연구자와 현직 약사로 구성된 5인 팀이며, 프로젝트 README는 팀 배경으로 바이오 데이터 분석, 단일세포·공간 오믹스, 병리·영상·오믹스 AI 연구, 병원 데이터사이언스, 약학 도메인 검토를 적고 있다.[2][5]

2026년 11월 10일 서울 코엑스 'NVIDIA AI Day Seoul 2026'에서 [엔비디아(NVIDIA)](https://mimirwiki.com/ko/wiki/nvidia)와 패스트캠퍼스(데이원컴퍼니)가 공동 개최한 해커톤 결선이 열렸고 FlyGate 팀이 최종 우승했다.[1][2] NVIDIA 공식 블로그(페이지 표기일 2026년 11월 15일)와 Blockchain.News(11월 16일)에 따르면 결선에 오른 5개 팀이 OpenShell 런타임으로 에이전트를 구축했고, 우승팀 FlyGate는 NVIDIA DGX Spark 시스템을 받았다.[1][3]

행사 이름 표기는 출처마다 다르다.[1][2][3][4] - **NVIDIA 공식 블로그**(2026-11-15 표기) 및 **Blockchain.News**(2026-11-16): "Hangul Day hackathon"(한글날 해커톤, Fastcampus 공동 개최).[1][3] - **디지털 인사이트**(2026-11-11): "Agentic AI 해커톤"('NVIDIA AI Day Seoul 2026' 내 'Agentic AI 10x Bootcamp - Community Day' 프로그램에서 결선 진행).[2] - **프로젝트 사이트(`flygate.kr`) 및 GitHub README**: "NVIDIA Korea Agentic AI Hackathon 2026"(수상 이미지 설명 등에서는 "NVIDIA Agentic AI Hackathon 2026").[4][5]

## 플라이게이트 2단계 구조와 NVIDIA 기술 스택

프로젝트 아키텍처 문서(`ARCHITECTURE.md` v3.0.0, 2026년 9월 28일)에 따르면 플라이게이트는 **NVIDIA NemoClaw**, **OpenClaw**, **OpenShell** 배포 구성 위에서 **NVIDIA Agent Skills** 규격으로 두 모듈을 `flygate` CLI에 묶는다.[5][7] 규칙과 SQL로 판별할 수 있는 단계는 모델에 맡기지 않고, 고정된 질문에 확률만 한 번에 돌려주는 비자기회귀(non-autoregressive) 판단 모델(TypeSafe AI의 **Jev**)이 1차 분류를 담당하며, 글 작성이 필요한 평가 메모·국내 서식 구조화·안전 가드에는 **NVIDIA Nemotron** 계열 언어 모델을 사용한다.[5][7]

- **1단계 FlyDiscovery(시판 전)**: 이미 허가된 PARP1 억제제 **니라파립(niraparib)**을 예시 약물로 삼아 **NVIDIA BioNeMo NIM**의 **MSA-Search**(다중 서열 정렬), **OpenFold3**(단백질·리간드 구조 예측), **DiffDock**(결합 자세 도킹), **Boltz-2**(결합 친화도 예측)를 차례로 실행하고, **Nemotron 3 Super** 기반 3단 크리틱으로 과잉해석을 점검한다.[5][7]
- **2단계 FlyVigilance(시판 후)**: 미국 FDA 이상사례 보고 시스템(**FAERS**, 프로젝트 웨어하우스 수록 범위 **2012Q4~2026Q2**, 55개 분기, 고유 사례 17,585,242건)의 보고를 다룬다.[5][6] ICH 최소 4요소(보고자·환자·의심 약·이상사례)를 규칙으로 확인하고 openFDA로 FDA 허가 라벨 원문을 조회(금기 절은 이상반응 기재로 세지 않음)한 뒤, 7문항 판단과 결정 정책, **EMA 지정 중요 의학적 사건(DME, MedDRA PT 62개)** 안전망을 적용한다.[7][8] 불균형 통계(**PRR**, **ROR**, **IC025** 및 3중 기준 **SDR**: Evans 기준 ∧ ROR025>1 ∧ IC025>0)는 SQL로 계산해 모델이 숫자를 바꾸지 못하게 하며, 단일 글자 등급 대신 라벨 상태×SDR 기반 **PV 분류**와 박스 경고·보고 편향·문헌 수준 표시를 함께 제공한다.[7][8]
- **국내 모드와 3단 크리틱**: 식약처 공고 제2023-057호 서식 구조화, 한국형 인과성 평가 ver 2.0, 인과관계 배제 불가 중대 약물이상반응 기준의 국내 15일 보고 규칙 모드를 포함한다.[7][8] **Nemotron 3 Super**(대체: Ultra 550B → 3.5 Lightning 30B)가 작성한 System-2 평가 메모는 ①근거 ID 실재 여부(T1) ②원본 수치 대비 ±1.1% 대조(T2) ③13개 과잉해석 규칙 및 **Nemotron Safety Guard 8B v3**·**Nemotron 3.5 Content Safety**(PV 정책) 주장별 병렬 검사(T3·가드)를 거친다.[5][6][7]
- **초파리 커넥텀 시각화**: 대시보드의 **MaleCNS v1.0** 초파리 커넥텀 화면(49,244 뉴런, CC-BY 4.0)은 임상 근거가 아니라 에이전트 라우팅 위상을 보여 주는 구조 설명 도구다.[4][5][7]

## 플라이게이트 프로젝트 자체 평가 결과와 조건

`flygate.kr`과 `EVALUATION.md`(2026년 9월 28일)에 실린 성능 수치는 모두 저장소 스크립트로 실행한 **프로젝트 자체 평가**이며, 독립 제3자 검증은 확인되지 않았다.[4][5][6] 프로젝트 자료에 따르면 각 수치는 아래 조건에서 산출됐다.[4][5][6]

| 평가 항목 (프로젝트 자료) | 평가 조건 | 자체 측정 결과 |
| --- | --- | --- |
| 사후 사례 분류 (FlyVigilance) | 실제 FAERS 2026Q2 **440건**(중대 250·비중대 190), **결과 코드 가림**; 같은 판단 모델에 1회 질문한 조건과 비교 | 중대 사례 **247/250** 검토 도달(대조 234/250, McNemar p=0.0044); 사람 우선 배정 **302→138건**(p=3.6×10⁻⁴⁸); 비중대 상향 68→3건 [6][8] |
| 반사 판단 지연 시간 | 7문항 판단(TypeSafe AI Jev) vs Nemotron 3.5 Lightning 자기회귀 생성(27건); 사이트는 n=440 중앙값도 표기 | 중앙값 296 ms vs 2,286 ms (27건); 사이트 표기 중앙값 295.7 ms (n=440) [4][6] |
| 공개 참조 세트 (지식 기반) | OMOP(387쌍)·EU-ADR(93쌍), 약물·반응 이름 공개 | AUC **0.960**(OMOP)·**0.983**(EU-ADR), 최고 통계 지표 0.815·0.919 [6] |
| 전향 SDR 점검 (Harpaz) | 2013년 이전 구형 AERS(2004Q1~2012Q3, 양성 57·음성 70) | 3중 기준 SDR이 라벨 변경 57건 중 21건 표시, 오경보 1/70 (PPV 0.95) [6] |
| 크리틱 과잉해석 주입 시험 | 중대 실제 사례 8건에 의도적으로 넣은 틀린 주장과 정상 대조군 | 틀린 주장 **31/31 반려**, 정상 주장 **6/6 통과**(크리틱 통과 메모 6/8건 기준) [6] |
| PV 정책 가드 단독 평가 | 정책 조정에 쓰지 않은 문장 50건; Safety Guard 8B v3 vs Content Safety+PV 정책 | 정확도 0.58→0.84; 주입 주장 중 PRR 인과 단정 7/7, 없는 발생률 8/8 적발(정상 대조군 오탐 1/6) [6] |
| 문헌 설계 판정·재정렬 | PubMed 598편(MEDLINE 색인 대조); Nemotron 리랭커 30쌍 575편 | 설계 일치율 92.0%; 상위 6편 관련 문헌 비율 0.650→0.850 [6] |
| 시판 전 예측 (FlyDiscovery) | PARP1 결정 구조 PDB `4R6E` chain A + 니라파립(CA 350개); ChEMBL 39종 | OpenFold3 CA RMSD **1.0 Å**, DiffDock 재도킹 **0.71 Å**, Boltz-2 Spearman **0.767** [4][5] |

프로젝트 자료는 낮게 나온 파일럿 수치도 함께 공개했다. **SIDER 4.1** 파일럿(약 31종, 64,796쌍, 2015년 라벨 기준)에서 Evans 기준 민감도는 **0.304**로 라벨 기재 쌍 절반 이상에서 SDR이 서지 않았고, **Open Targets 26.09** 파일럿(매핑 17,472쌍)의 표적-질환 연관 점수 AUC는 **0.559**(평가 행 68.4%가 0점)였다.[6]

## 플라이게이트 설치, 약사 검토 기록 및 명시된 한계

소스 코드는 **Apache-2.0** 라이선스로 `github.com/Team-FlyGate/Project-FlyGate`에 공개돼 있다.[5] 프로젝트 자료에 따르면 macOS·Linux·Windows WSL, Python 3.10+, **NVIDIA API 키**(TypeSafe 키는 선택)가 필요하며 `./scripts/install_flygate.sh`로 설치하면 대화형·스크립트용 `flygate` CLI(`discover`, `signals`, `grade`, `triage`, `critic`, `kr-causality`, `watch`)를 실행할 수 있다.[5] OpenShell 정책(`agent/policy/flygate.yaml`)은 외부 연결을 기본 거부(deny-by-default)로 두고 관리자 권한이 없는 `sandbox` 사용자로 실행하며, 메일·메신저·규제기관 포털·GitHub 등 보고서를 외부로 자동 제출하는 경로는 열지 않는다.[5][7]

`PHARMACIST_REVIEW.md`(2026년 9월 28일)에 따르면 프로젝트는 현직 약사 검토 항목 15건을 반영했다. 주요 항목에는 박스 경고 심각성 축 분리, 금기 절을 이상반응 기재에서 제외, EMA DME 62개 PT 안전망 추가, 보고 편향 표시(예: 2012Q4~2026Q2 이소트레티노인-염증성장질환 보고 중 94.9%가 변호사 보고), 결과 코드를 가린 트리아지 주 측정 등이 포함된다.[8]

공식 사이트(`flygate.kr`)와 프로젝트 문서는 다음과 같은 한계를 명시한다.[4][5][7][8] - **저장된 평가 결과 리플레이**: 웹사이트 화면은 저장된 평가 결과를 재생하는 리플레이이며 **실시간 환자 감시가 아니다**.[4] - **임상·규제 대체 불가**: 플라이게이트는 연구와 판단을 돕는 도구이며 **임상 진단이나 규제 결정을 대체하지 않는다**.[4] - **최종 판단 주체**: 보고서 외부 자동 제출 경로는 없으며, 최종 보고와 인과성 판단은 사람이 한다.[4][5][7] - **국내 허가사항 미연동**: 식약처 의약품안전나라가 자동 수집을 차단해 국내 허가사항은 아직 자동 조회하지 않으며 '미확인'으로 표시한다.[8]

## 자주 묻는 질문

### 플라이게이트는 무엇이며 FlyDiscovery와 FlyVigilance는 어떻게 다릅니까?

플라이게이트는 NVIDIA 도구 기반의 Apache-2.0 오픈소스 AI 에이전트 워크플로입니다. FlyDiscovery는 BioNeMo NIM 모델로 시판 전 표적 구조·도킹·결합 친화도를 예측(예시: 니라파립·PARP1)하고, FlyVigilance는 시판 후 FDA FAERS 이상사례 분류, 라벨 조회, 불균형 통계, 문헌 읽기, 주장 검증을 수행합니다. [5][7]

### 플라이게이트를 임상 진단, 실시간 환자 감시, 규제 보고에 쓸 수 있습니까?

아니요. 공식 사이트는 대시보드가 저장된 평가 결과를 재생하는 화면이며 실시간 환자 감시가 아니라고 명시합니다. 또한 연구·판단 보조 도구로서 임상 진단이나 규제 결정을 대체하지 않으며, 외부 자동 제출 경로가 없어 최종 보고와 인과성 판단은 사람이 합니다. [4][5][7]

### 플라이게이트의 성능 수치는 독립적으로 검증됐습니까?

2026년 12월 23일 기준 독립 제3자 검증은 확인되지 않았습니다. FAERS 440건(결과 코드 가림) 중대 사례 247/250 검토 도달, 사람 우선 배정 302→138건, OMOP/EU-ADR AUC 0.960/0.983, OpenFold3 RMSD 1.0 Å, Boltz-2 Spearman 0.767, 틀린 주장 31/31 반려 등은 모두 프로젝트 저장소와 사이트에 공개된 자체 평가 결과입니다. [4][6]

### 2026년 11월 어떤 상을 받았고, 행사 이름 표기가 다른 이유는 무엇입니까?

패스트캠퍼스와 NVIDIA가 공동 개최해 2026년 11월 10일 서울 코엑스 AI Day Seoul에서 결선을 연 해커톤에서 우승해 NVIDIA DGX Spark를 받았습니다. 행사명은 NVIDIA 공식 블로그와 Blockchain.News가 'Hangul Day hackathon', 디지털 인사이트가 'Agentic AI 해커톤', 프로젝트 자료가 'NVIDIA Korea Agentic AI Hackathon 2026'으로 각각 다르게 표기합니다. [1][2][3][4][5]

### 사이트의 초파리 커넥텀(MaleCNS) 화면은 무엇을 뜻합니까?

MaleCNS v1.0 초파리 커넥텀(49,244 뉴런, CC-BY 4.0) 화면은 반사·숙고·크리틱 단계의 에이전트 라우팅 위상을 시각화한 구조 설명 도구입니다. 임상 근거가 아닙니다. [4][5][7]

## 인용 문장

- 플라이게이트(Project-FlyGate)는 시판 전 결합 예측(FlyDiscovery)과 시판 후 이상사례 검토(FlyVigilance)를 연결한 Apache-2.0 오픈소스 AI 에이전트 워크플로다. [4][5]
- NVIDIA 공식 블로그(페이지 표기일 2026년 11월 15일)와 디지털 인사이트(11월 11일)에 따르면 FlyGate 팀은 AI Day Seoul 2026 연계 해커톤(결선 11월 10일)에서 우승해 NVIDIA DGX Spark를 받았다. [1][2]
- 해커톤 행사명은 NVIDIA 블로그와 Blockchain.News가 'Hangul Day hackathon', 디지털 인사이트가 'Agentic AI 해커톤', 프로젝트 자료가 'NVIDIA Korea Agentic AI Hackathon 2026'으로 표기한다. [1][2][3][4][5]
- 디지털 인사이트 보도에 따르면 FlyGate 팀은 신약개발·의료 AI 연구자와 현직 약사로 구성돼 있다. [2]
- 프로젝트 자체 평가(FAERS 2026Q2 440건, 결과 코드 가림 조건)에 따르면 중대 사례 250건 중 247건이 검토에 도달했고 사람 우선 배정은 단일 질문 대조(302건) 대비 138건으로 줄었다. [4][6]
- 프로젝트 자료에 따르면 OpenFold3 PARP1(4R6E) CA RMSD는 1.0 Å, Boltz-2 39종 Spearman 상관은 0.767, OMOP/EU-ADR 지식 기반 AUC는 0.960/0.983이며 틀린 주장 31/31 반려 및 정상 대조 6/6 통과를 기록했다. [4][5][6]
- 플라이게이트 공식 사이트는 화면이 저장된 평가 결과 리플레이로서 실시간 환자 감시가 아니며, 임상 진단이나 규제 결정을 대체하지 않는다고 명시한다. [4]
- 프로젝트 문서에 따르면 flygate CLI 실행에는 macOS·Linux·Windows WSL, Python 3.10+, NVIDIA API 키가 필요하며 외부 자동 보고 제출 경로는 없다. [5][7]

## 연표

- 2026-09-28: Project-FlyGate 평가 보고서(EVALUATION.md), 아키텍처 문서(v3.0.0), 약사 검토 15개 항목 반영 내역이 작성됐다. [6][7][8]
- 2026-11-10: 서울 코엑스 'NVIDIA AI Day Seoul 2026'에서 패스트캠퍼스·NVIDIA 공동 개최 해커톤 결선이 열렸고 FlyGate 팀이 우승했다. [2]
- 2026-11-11: 디지털 인사이트가 패스트캠퍼스·NVIDIA 공동 'Agentic AI 해커톤' FlyGate 팀 우승을 보도했다. [2]
- 2026-11-15: NVIDIA 공식 블로그가 'Hangul Day hackathon' 우승팀 FlyGate의 DGX Spark 수령을 발표했다(11월 16일 Blockchain.News 보도). [1][3]

## 출처

1. AI Day Seoul Brings Together Korea's Industry Leaders, Startups and Developer Communities. NVIDIA Blog. 게시일 2026-11-15. https://blogs.nvidia.com/blog/ai-day-seoul-wrapup/ (확인일 2026-12-23; tier 3: official site)
2. 패스트캠퍼스, 엔비디아와 공동 개최한 AI 해커톤 성료 발표. 디지털 인사이트 (Digital Insight). 게시일 2026-11-11. https://ditoday.com/?p=157227 (확인일 2026-12-23; tier 2: academic or news)
3. AI Day Seoul Showcases Korea's Leadership in Physical and Agentic AI. Blockchain.News. 게시일 2026-11-16. https://blockchain.news/news/ai-day-seoul-2026 (확인일 2026-12-23; tier 2: academic or news)
4. FlyGate · 분자에서 환자까지, 추론보다 근거가 먼저.. Team FlyGate. https://flygate.kr/ (확인일 2026-12-23; tier 3: official site)
5. Team-FlyGate/Project-FlyGate (README and Apache-2.0 License). GitHub / Team FlyGate. https://github.com/Team-FlyGate/Project-FlyGate (확인일 2026-12-23; tier 3: official site)
6. FlyVigilance Evaluation Report v2.0.0 (docs/EVALUATION.md). GitHub / Team FlyGate. 게시일 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/EVALUATION.md (확인일 2026-12-23; tier 3: official site)
7. Project-FlyGate Architecture v3.0.0 (docs/ARCHITECTURE.md). GitHub / Team FlyGate. 게시일 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/ARCHITECTURE.md (확인일 2026-12-23; tier 3: official site)
8. Pharmacist Review Log (docs/PHARMACIST_REVIEW.md). GitHub / Team FlyGate. 게시일 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/PHARMACIST_REVIEW.md (확인일 2026-12-23; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "플라이게이트 (FlyGate)." 버전 836bb4a0, 2026-12-23. https://mimirwiki.com/ko/wiki/flygate
---

Canonical page: [https://mimirwiki.com/ko/wiki/flygate](https://mimirwiki.com/ko/wiki/flygate)
