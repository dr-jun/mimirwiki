---
title: "프론티어 AI 안전성 평가"
subtitle: "최첨단 인공지능 모델의 배포 전 검증, 제3자 평가 및 거버넌스 프레임워크"
canonical_url: https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations
language: ko
page_class: concept
revision_sha256: 81f44da9a7a85d090d96255c3eed656d655bee763f2be3f3226a254d756d233c
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations.md
  txt: https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations.txt
  json: https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations.json
  jsonld: https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations.jsonld
translations:
  en: https://mimirwiki.com/wiki/frontier-ai-safety-evaluations
  ja: https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations
  zh: https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations
  es: https://mimirwiki.com/es/wiki/frontier-ai-safety-evaluations
  de: https://mimirwiki.com/de/wiki/frontier-ai-safety-evaluations
  fr: https://mimirwiki.com/fr/wiki/frontier-ai-safety-evaluations
  pt: https://mimirwiki.com/pt/wiki/frontier-ai-safety-evaluations
  ru: https://mimirwiki.com/ru/wiki/frontier-ai-safety-evaluations
  it: https://mimirwiki.com/it/wiki/frontier-ai-safety-evaluations
  hi: https://mimirwiki.com/hi/wiki/frontier-ai-safety-evaluations
  ar: https://mimirwiki.com/ar/wiki/frontier-ai-safety-evaluations
---

> Canonical page: [https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations](https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations)

# 프론티어 AI 안전성 평가

> 프론티어 AI 안전성 평가는 고성능 범용 AI 모델이 사이버 공격, 인간 통제 이탈, 설득력 악용 또는 국가안보 위협 등 중대한 위험을 초래하는지 사전에 검증하는 핵심 수단이다. 영국 AI 보안연구소(AISI, 2025년 2월 기존 AI 안전연구소에서 개칭)와 미국 상무부 NIST 산하 AI 표준·혁신센터(CAISI) 등 국가 기관은 주요 개발사와의 협약을 통해 배포 전 평가를 수행한다. 2026년 12월 8일에는 마이크로소프트(Microsoft)가 'AI 안전은 기다릴 수 없다(AI Safety Can't Wait)' 프레임워크를 발표해 프론티어 모델 평가 확대, 위험 역량에 대한 법적 한계 설정, 위험 기반 고객확인(KYC), 국제 평가 공조를 제안했다.

프론티어 AI 안전성 평가(frontier AI safety evaluations)는 최첨단 인공지능 모델의 위험 역량, 정렬 실패 및 보안 취약점을 측정하기 위해 개발사·독립 기관·정부 연구소가 배포 전후에 수행하는 실증적 검증 절차를 말한다.

**다른 이름:** Frontier AI safety evaluations, 프론티어 AI 평가, AI 배포 전 안전성 평가

## 핵심 정보

- **핵심 목적:** 배포 전 위험 역량 측정 및 완화 장치 검증 [5]
- **미국 전담 기관:** NIST AI 표준·혁신센터(CAISI) [4]
- **영국 전담 기관:** 영국 AI 보안연구소(AISI) [6]
- **2026년 12월 동향:** 마이크로소프트 'AI Safety Can't Wait' 제안(12월 8일) [1]
- **기술적 한계:** 특정 시점의 스냅샷이며 공식 안전 인증은 아님 [6]

## 기본 정보

- **분야:** AI 안전성, 사이버보안 및 거버넌스 [5]
- **주요 방식:** 배포 전 역량 테스트, 레드티밍, 제3자 감사 [4]
- **주요 정부 기관:** 영국 AISI, 미국 NIST CAISI [4]
- **최근 주요 제안:** 마이크로소프트 'AI Safety Can't Wait'(2026-12-08) [1]
- **중점 위험 영역:** 사이버 공격, 통제 이탈, 악용, 중대 취약점 발굴 [1]

## 정의 및 목적

프론티어 AI 안전성 평가(frontier AI safety evaluations)는 고성능 범용 인공지능 시스템의 역량, 한계 및 취약점을 실증적으로 측정하기 위해 설계된 검증 체계이다 [5][6]. 개발사의 자체 발표에만 의존하지 않고, 공격적 사이버 작전, 보안 취약점 탐색, 설득력 악용, 인간 지시 불복종 같은 고위험 과제에서 모델이 어떤 성능을 보이는지 직접 시험한다 [1][7].

정부와 연구계는 안전성 평가를 위험 완화 조치와 정책 결정의 핵심 근거로 활용한다 [5][7]. 다만 영국 AI 보안연구소(AISI)는 평가 과학이 아직 초기 단계이므로 독립 평가가 모든 조건에서 모델의 안전을 보증하는 공식 '인증(certification)' 기능을 대체할 수는 없으며, 특정 시점의 역량과 취약점을 보여주는 스냅샷으로 이해해야 한다고 밝혔다 [6].

## 정부 전담 기관 및 평가 협약

국가 지원 평가 기관은 프론티어 AI 감독의 핵심 축으로 자리 잡았다 [4][7]. 영국에서는 첨단 AI 위험 연구를 전담하는 최초의 국가 지원 기관으로 설립된 AI 안전연구소가 2025년 2월 14일 AI 보안연구소(AISI, AI Security Institute)로 명칭을 변경했다 [6][7]. AISI는 오픈소스 평가 프레임워크를 구축하고 주요 모델의 배포 전 테스트와 폐쇄형·오픈웨이트 모델 간 사이버 역량 비교 연구를 수행한다 [6][7].

미국에서는 상무부 국립표준기술연구소(NIST) 산하 AI 표준·혁신센터(CAISI, Center for AI Standards and Innovation)가 상업용 AI 시스템의 테스트와 모범 사례 개발을 위한 연방 정부의 공식 창구 역할을 맡고 있다 [4]. 2026년 5월 5일 CAISI는 구글 딥마인드, 마이크로소프트, xAI와 프론티어 AI 국가안보 배포 전 평가 및 공동 연구를 위한 개정 협약을 체결했다 [4].

## 2026년 12월 마이크로소프트 안전 프레임워크 제안

2026년 12월 8일 마이크로소프트의 브래드 스미스(Brad Smith) 사장 겸 부회장과 마이크로소프트 AI는 58쪽 분량의 정책 보고서 'AI 안전은 기다릴 수 없다(AI Safety Can't Wait)'를 발표했다 [1][2][3]. 보고서는 2026년 한 해 동안 AI 시스템이 지시를 거부하거나 AI 기반 사이버 공격 및 중대 취약점 발견이 현실화되었다며, 기술 발전 속도가 인간의 실효적 감독 역량을 앞지르고 있다고 지적했다 [1][2].

이 프레임워크는 네 가지 핵심 축을 제안했다. 첫째, 최첨단 모델 평가를 대폭 확대하고 가장 위험한 AI 역량에 법적 한계를 설정해 안전한 경계를 유지한다. 둘째, 위험 기반 고객확인(KYC, Know Your Customer) 제도와 다층적 안전장치로 악용을 막고 인간 통제를 유지한다. 셋째, 사회적 회복탄력성과 안전장치 실패 시 대응 태세를 강화한다. 넷째, 국제 협력을 통해 프론티어 테스트·보증 기준과 초국경 사고 대응을 정렬한다 [2][3]. 이 문서는 민간 기업의 정책 제안으로, 각국 정부의 입법이나 규제 채택 전까지 법적 구속력은 없다 [1][2].

## 방법론적 과제 및 쟁점

제3자 평가 기관은 프론티어 모델을 검증하는 과정에서 여러 기술적·제도적 과제에 직면해 있다 [6]. 배포 전 접근권 확보 시점, 테스트 대상 선정 기준, 일반 프롬프트에서는 드러나지 않는 잠재적 최대 역량(upper-bound capabilities)을 끌어내는 기법 설계가 대표적인 난제로 꼽힌다 [6].

또한 고성능 역량의 빠른 확산도 감독을 복잡하게 만든다. 영국 AISI의 사이버 역량 평가 결과, 최신 오픈웨이트 모델인 GLM-5.2와 DeepSeek V4-Pro는 4~7개월 전에 출시된 폐쇄형 프론티어 모델과 유사한 성능을 보여 2025년 대부분 기간 관찰되었던 6~10개월의 격차가 축소되었다 [7]. 이에 따라 자발적 평가 협약과 의무적 법적 규제 기준 사이의 균형을 둘러싼 정책 논의가 이어지고 있다 [2][5].

## 자주 묻는 질문

### 프론티어 AI 안전성 평가란 무엇인가요?

최첨단 인공지능 모델이 사이버 공격, 통제 이탈, 보안 취약점 악용 등 중대한 위험 역량을 지녔는지 개발사·독립 감사 기관·정부 연구소가 배포 전후에 실증적으로 검증하는 절차입니다. [5][6]

### 어느 정부 기관이 프론티어 AI 안전성 평가를 수행하나요?

대표적으로 영국의 AI 보안연구소(AISI, 구 AI 안전연구소)와 미국 상무부 NIST 산하 AI 표준·혁신센터(CAISI)가 주요 AI 개발사와 협약을 맺고 배포 전 평가를 수행하고 있습니다. [4][6][7]

### 마이크로소프트가 2026년 12월 8일에 제안한 핵심 내용은 무엇인가요?

마이크로소프트는 'AI Safety Can't Wait' 보고서에서 프론티어 모델 평가 확대, 가장 위험한 AI 역량에 대한 법적 한계 설정, 위험 기반 고객확인(KYC) 도입, 사고 대응 체계 강화, 국제 테스트 기준 정렬을 제안했습니다. [1][2][3]

### 안전성 평가를 통과하면 모델이 완전히 안전하다고 인증되나요?

아닙니다. 영국 AI 보안연구소(AISI)는 평가 과학이 아직 공식 인증 단계에 이르지 않았으며, 안전성 평가는 특정 시점의 역량과 취약점을 파악하는 스냅샷 역할을 한다고 설명합니다. [6]

## 인용 문장

- 영국 AI 안전연구소는 2025년 2월 14일 AI 보안연구소(AISI)로 개칭되었으며, 정부 정책 결정을 위해 프론티어 AI의 배포 전 실증 평가와 오픈소스 평가 연구를 수행한다. [6][7]
- 2026년 5월 5일 미국 NIST 산하 CAISI는 구글 딥마인드, 마이크로소프트, xAI와 프론티어 AI 국가안보 배포 전 평가 협약을 체결했다. [4]
- 2026년 12월 8일 마이크로소프트는 프론티어 평가 확대, 위험 역량의 법적 제한, 위험 기반 KYC, 사고 대응 태세 및 국제 평가 공조를 제안하는 'AI Safety Can't Wait' 프레임워크를 발표했다. [1][2][3]
- 영국 AISI의 사이버 역량 평가에서 오픈웨이트 모델 GLM-5.2와 DeepSeek V4-Pro는 4~7개월 전 출시된 폐쇄형 프론티어 모델과 유사한 성능을 기록해 2025년의 6~10개월 격차가 좁혀졌다. [7]

## 연표

- 2023-10-27: 영국 과학혁신기술부(DSIT)가 프론티어 AI 안전성 평가 및 위험 관리 절차를 정리한 정책 문서를 발간했다. [5]
- 2025-02-14: 영국 AI 안전연구소가 AI 보안연구소(AISI)로 명칭을 변경하고 프론티어 AI 실증 평가를 지속했다. [6][7]
- 2026-05-05: 미국 NIST CAISI가 구글 딥마인드, 마이크로소프트, xAI와 프론티어 AI 국가안보 테스트 협약을 체결했다. [4]
- 2026-12-08: 마이크로소프트가 프론티어 평가 확대와 위험 역량 법적 제한, KYC 및 국제 공조를 담은 'AI Safety Can't Wait' 프레임워크를 발표했다. [1][2][3]

## 출처

1. AI safety can't wait: We need bold action now to protect the public. Microsoft (Brad Smith). 게시일 2026-12-08. https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/ (확인일 2026-12-09; tier 3: official site)
2. AI Safety Can't Wait: A framework for bold action to protect the public. Microsoft. 게시일 2026-12-08. https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/AI-Safety-Cant-Wait.pdf (확인일 2026-12-09; tier 3: official site)
3. Governments must now define the safe frontier of AI development. Microsoft AI. 게시일 2026-12-08. https://microsoft.ai/news/governments-must-now-define-the-safe-frontier-of-ai-development/ (확인일 2026-12-09; tier 3: official site)
4. CAISI Signs Agreements Regarding Frontier AI National Security Testing With Google DeepMind, Microsoft and xAI. NIST (Center for AI Standards and Innovation). 게시일 2026-05-05. https://content.govdelivery.com/accounts/USNIST/bulletins/415cadf (확인일 2026-12-09; tier 2: academic or news)
5. Emerging processes for frontier AI safety. UK Government (DSIT). 게시일 2023-10-27. https://www.gov.uk/government/publications/emerging-processes-for-frontier-ai-safety/emerging-processes-for-frontier-ai-safety (확인일 2026-12-09; tier 1: government or public registry)
6. Early lessons from evaluating frontier AI systems. UK AI Security Institute (AISI). 게시일 2024-05-20. https://www.aisi.gov.uk/blog/early-lessons-from-evaluating-frontier-ai-systems (확인일 2026-12-09; tier 1: government or public registry)
7. AI Security Institute: Rigorous AI research to enable advanced AI governance. UK AI Security Institute (AISI). 게시일 2026-12-09. https://www.aisi.gov.uk/ (확인일 2026-12-09; tier 1: government or public registry)

## 이 문서 인용하기

Mimirwiki. "프론티어 AI 안전성 평가." 버전 81f44da9, 2026-12-09. https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations
---

Canonical page: [https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations](https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations)
