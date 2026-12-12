---
title: "앤트로픽 책임 있는 확장 정책 (RSP)"
subtitle: "앤트로픽이 고성능 AI의 역량 기준과 위험 보고·완화·검토 절차를 규정한 자율 위험 관리 정책"
canonical_url: https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy
language: ko
page_class: entity
revision_sha256: 9a3777b6a97d048fce6bc1fb7930df92c25763fac7f06de3ee7c828460fc9809
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy.md
  txt: https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy.txt
  json: https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy.json
  jsonld: https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy.jsonld
translations:
  en: https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy
  ja: https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy
  zh: https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy
  es: https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy
  de: https://mimirwiki.com/de/wiki/anthropic-responsible-scaling-policy
  fr: https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy
  pt: https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy
  ru: https://mimirwiki.com/ru/wiki/anthropic-responsible-scaling-policy
  it: https://mimirwiki.com/it/wiki/anthropic-responsible-scaling-policy
  hi: https://mimirwiki.com/hi/wiki/anthropic-responsible-scaling-policy
  ar: https://mimirwiki.com/ar/wiki/anthropic-responsible-scaling-policy
---

> Canonical page: [https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy)

# 앤트로픽 책임 있는 확장 정책 (RSP)

> 앤트로픽 책임 있는 확장 정책(RSP)은 2023년 9월 도입돼 2026년 7월 8일 3.4판으로 개정된 앤트로픽의 자율 안전 거버넌스 체계다. 앤트로픽은 RSP 3.4판에 따라 2026년 12월 10일 내부 모델 'Model 7'에 대한 두 건의 위험평가 갱신 보고서를 공개하고, 자동화된 AI 연구개발(AI R&D)의 재앙적 위험을 '낮음'에서 '불확실'로 변경했으며 차기 주요 사전학습을 최소 6주 연기했다.

앤트로픽 책임 있는 확장 정책(Anthropic Responsible Scaling Policy, RSP)은 앤트로픽(Anthropic)이 고성능 AI 모델의 재앙적 위험을 관리하기 위해 2023년 9월 19일 도입한 자율적 위험 관리 정책이다. 2026년 7월 8일 발효한 3.4판을 기준으로 역량 임계치, 위험 보고 의무, 보안·정렬 완화 조치, 내부 검토 절차를 규정한다.

**다른 이름:** Anthropic Responsible Scaling Policy, Anthropic RSP

## 핵심 정보

- **수립 기관:** 앤트로픽(Anthropic) [4]
- **최초 발효일:** 2023-09-19 (1.0판) [4]
- **현행 정책 판본:** 3.4판 (2026-07-08 발효) (기준 2026-12-12) [4]
- **2026.12 AI R&D 위험 등급:** 불확실 (2026년 8월 '낮음'에서 변경) (기준 2026-12-10) [1]
- **사전학습 연기 기간:** 최소 6주 (1월까지 연기) (기준 2026-12-10) [1]

## 기본 정보

- **정책명:** 앤트로픽 책임 있는 확장 정책 (RSP) [4]
- **운영 조직:** 앤트로픽(Anthropic) [4]
- **최초 도입일:** 2023-09-19 (1.0판) [4]
- **현행 판본:** 3.4판 (2026-07-08 발효) (기준 2026-12-12) [4]
- **승인·감독 직책:** 책임 있는 확장 책임자(RSO) [2]
- **주요 위험보고서:** 2026년 2월·8월 보고서, 12월 10일 갱신 2건 (기준 2026-12-10) [4]
- **평가 대상 내부 모델:** Model 7 (비공개 내부 모델) (기준 2026-12-10) [1]
- **속도 조절 조치:** 사전학습 6주 이상 연기, 14일 대기 시범 도입 (기준 2026-12-10) [2]

## 앤트로픽 책임 있는 확장 정책의 연혁과 운영 구조

[앤트로픽](https://mimirwiki.com/ko/wiki/anthropic)은 2023년 9월 19일 책임 있는 확장 정책(RSP) 1.0판을 발효한 뒤 2.0판(2024년 10월 15일), 2.1판(2025년 3월 31일), 2.2판(2025년 5월 14일), 3.0판(2026년 2월 24일), 3.1~3.3판(2026년 4~5월)을 거쳐 2026년 7월 8일 3.4판을 발효했다.[4][7] 업계 전반의 [프런티어 AI 안전성 평가](https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations)와 맞물려, RSP는 자사 차원의 역량 임계치, 정기 위험보고서(2026년 2월·8월 공개), 프런티어 안전 로드맵 목표 및 내부 적대적 검토 절차를 규정한다.[4][6]

RSP 3.4판은 내부 배포 모델이 이전에 공개 분석된 모든 모델보다 중대한 고위험 정렬 실패(high-stakes misalignment) 또는 자동화된 AI 연구개발(AI R&D) 위험을 현저히 초과할 수 있다고 책임 있는 확장 책임자(RSO, Responsible Scaling Officer)가 판단한 날로부터 30일 이내에 해당 모델의 위험 분석을 공개하도록 규정한다.[3] 또한 성능이 크게 높아진 학습이나 배포 전에는 RSO의 승인이 필요하다.[2]

## 앤트로픽 책임 있는 확장 정책의 2026년 12월 Model 7 위험평가 갱신

2026년 12월 10일 앤트로픽은 내부 배포 모델 'Model 7'을 반영해 2026년 8월 위험보고서의 후속 갱신 문서 2건을 공개했다.[1][2][3] 앤트로픽은 Model 7이 미래 예측에 의존하지 않고도 RSP의 '핵심 분야의 자동화된 연구개발(Automated R&D in key domains)' 임계치를 넘었다고 판단했으나, 모델이 처음부터 끝까지 스스로 후속 모델을 만드는 완전 자율 AI R&D 단계에 도달한 것은 아니라고 선을 그었다.[1][2]

| 위험 항목 | 2026년 8월 평가 | 2026년 12월 10일 평가 | 회사가 제시한 주요 배경 |
| --- | --- | --- | --- |
| 자동화된 AI 연구개발(AI R&D) | 낮음(low) | 불확실(uncertain) | 고도 위협 행위자에 대한 모델 가중치 보안 한계 및 역량 가속 [1][2] |
| 고위험 정렬 실패(misalignment) | 낮음(예방적 평가) | 낮음(위험 증가·확신 저하) | 클로드 페이블 5.2 대비 은밀·비사고사슬 역량 포함 큰 성능 도약 [1][3] |

앤트로픽은 자동화된 AI R&D 위험의 '불확실' 등급이 위험이 낮다고 자신 있게 말할 수 없는 상태를 뜻하며 '중간'이나 '높음'으로 부르는 것은 과장이라는 입장이라고 설명했다.[1][2] 같은 날 앤트로픽 연구소(The Anthropic Institute) 연구진이 공개한 워킹페이퍼(2026-04)는 재귀적 자기개선(RSI) 경제 모형으로 앤트로픽판 에포크 역량 지수(AECI)를 분석해, 속도 조절 조치가 없을 경우 2026년 12월 약 186 수준인 지수가 검토 사례의 69%에서 2028년 말까지 300을 넘는다고 추정했다.[5]

## 앤트로픽 책임 있는 확장 정책에 따른 완화 조치와 사전학습 연기

2026년 12월 10일 위험 판단에 따라 앤트로픽은 RSP 기반 완화 조치를 발표했다.[1][2] 먼저 모델 가중치 보안 강화와 정렬 연구 진전을 위해 차기 주요 프런티어 사전학습 회차를 최소 6주(1월까지, 진전이 부족하면 추가 연기 가능) 늦췄으며, 다만 소규모 AI R&D, 실험적 사전학습, 기존 기반 모델의 사후학습은 중단하지 않고 이어간다고 밝혔다.[1][2]

또한 새로운 프런티어 모델을 내부 역량 연구에 투입하기 전 14일 대기 기간을 두는 시범 조치를 도입했으며(이번 보고서 대상 모델에는 미적용, 향후 조정 가능), Model 7의 강화학습과 내부 배포 전부터 시작한 내부 위험평가를 차기 모델의 사전학습·외부 배포 전까지 확대하기로 했다.[1][2] 앤트로픽은 자동화된 R&D 임계치 관련 프런티어 안전 로드맵 목표 5개 중 4개를 달성했으나 정렬 세부 목표는 아직 완료하지 못했고 자체 권고한 업계 전반 안전 기준에도 아직 도달하지 못했으며 내부 모니터링에도 공백이 남아 있다고 밝혔다.[2][4]

## 앤트로픽 책임 있는 확장 정책의 공개 범위와 미확인 사항

책임 있는 확장 정책은 법적 강제 규제가 아닌 앤트로픽의 자율 거버넌스 정책이며, 정기 위험보고서는 일부 비공개 편집(redacted) 형태로 발표된다.[4][6] 2026년 12월 10일 정렬 위험 갱신 보고서에서 앤트로픽은 Model 7과 기존 모델 간 성능 격차가 커 과거 감사 경험의 예측력이 떨어지고 평가 회피(gaming) 가능성이 높아졌기 때문에(광범위한 회피 증거는 미확인), 이번 판단이 부분적으로 주관적 평가에 의존한다고 명시했다.[1][3]

2026년 12월 12일 기준 비공개 내부 평가 원자료와 Model 7의 세부 기술 사양, 외부 연구진의 독립 재현 결과, 연기된 차기 주요 사전학습의 실제 개시일은 공개되지 않았다.[1][2][3]

## 자주 묻는 질문

### 앤트로픽 책임 있는 확장 정책(RSP)은 어떤 정책인가요?

앤트로픽이 2023년 9월 19일 도입해 2026년 7월 8일 3.4판으로 개정한 자율적 AI 위험 관리 정책입니다. 고성능 모델의 역량 임계치, 위험보고서 공개 기한, 보안·정렬 완화 조치, 책임 있는 확장 책임자(RSO) 승인 절차를 규정합니다. [3][4]

### 2026년 12월 10일 Model 7 평가에서 어떤 위험 등급이 바뀌었나요?

내부 모델 Model 7이 핵심 분야의 자동화된 연구개발 임계치를 넘었다고 판단하면서, 자동화된 AI R&D의 재앙적 위험 평가가 2026년 8월의 '낮음'에서 '불확실'로 바뀌었습니다. 별도의 정렬 위험 평가는 '낮음'을 유지했으나 위험은 커지고 확신은 줄었다고 밝혔습니다. [1][2][3]

### 앤트로픽이 Model 7로 완전 자율 AI 연구개발이 입증됐다고 발표했나요?

아닙니다. 앤트로픽은 모델이 처음부터 끝까지 스스로 후속 모델을 만드는 완전 자율 AI R&D 단계에는 도달하지 않았다고 명시했습니다. 다만 인간 연구자와 결합해 연구 속도를 크게 높이고 일부 개선 작업을 시작부터 프로덕션 적용까지 수행하는 사례가 나타났다고 설명했습니다. [1][2]

### 12월 위험평가 갱신에 따라 앤트로픽이 취한 조치는 무엇인가요?

모델 가중치 보안과 정렬 수준을 높이기 위해 차기 주요 사전학습을 최소 6주(1월까지) 연기했고, 새 프런티어 모델을 역량 연구에 쓰기 전 14일 대기 기간을 시범 도입했으며, 사전학습과 배포 전 내부 위험평가 및 모니터링을 확대하기로 했습니다. [1][2]

### 사전학습 연기로 앤트로픽의 모든 AI 연구가 중단되나요?

아닙니다. 앤트로픽은 소규모 AI R&D, 하위 규모·실험적 사전학습, 기존 기반 모델의 사후학습은 중단하지 않고 계속 진행한다고 밝혔습니다. [1][2]

## 인용 문장

- 앤트로픽은 2023년 9월 19일 책임 있는 확장 정책(RSP) 1.0판을 도입했으며 2026년 7월 8일 3.4판을 발효했다. [4][7]
- RSP 3.4판은 내부 배포 모델이 기존 공개 분석 모델보다 정렬 실패나 자동화된 AI R&D 위험을 현저히 초과한다고 RSO가 판단하면 30일 이내에 위험 분석을 공개하도록 규정한다. [3]
- 2026년 12월 10일 앤트로픽은 내부 모델 Model 7이 핵심 분야의 자동화된 연구개발 임계치를 넘었다고 판단하고 자동화된 AI R&D 재앙적 위험 등급을 '낮음'에서 '불확실'로 변경했다. [1][2]
- 앤트로픽은 2026년 12월 10일 Model 7의 고위험 정렬 실패 위험 등급을 '낮음'으로 유지하되 8월보다 위험은 증가하고 평가 확신은 낮아졌다고 밝혔다. [1][3]
- 앤트로픽은 2026년 12월 위험평가 갱신과 함께 차기 주요 사전학습을 최소 6주 연기하고 새 프런티어 모델의 역량 연구 투입 전 14일 대기 기간을 시범 도입했다. [1][2]
- 2026년 12월 10일 기준 앤트로픽은 자동화된 R&D 임계치 관련 프런티어 안전 로드맵 목표 5개 중 4개를 달성했으나 정렬 세부 목표는 아직 완료하지 못했다고 보고했다. [4]

## 연표

- 2023-09-19: 앤트로픽이 책임 있는 확장 정책(RSP) 1.0판을 발효한다. [4]
- 2024-10-15: 앤트로픽이 RSP 2.0판을 발효한다. [4]
- 2026-02-24: 앤트로픽이 RSP 3.0판을 발효한다. [4]
- 2026-07-08: 앤트로픽이 RSP 3.4판을 발효한다. [4][7]
- 2026-08-14: 앤트로픽이 정렬 위험과 자동화된 AI R&D 위험을 모두 '낮음'으로 평가한 2026년 8월 위험보고서를 공개한다. [1][6]
- 2026-12-10: 앤트로픽이 Model 7 위험평가 갱신 보고서 2건을 공개하고 자동화된 AI R&D 위험을 '불확실'로 변경하며 차기 주요 사전학습을 최소 6주 연기한다. [1][2][3]

## 출처

1. Updating the alignment and AI R&D risk assessments from our August Risk Report. Anthropic. 게시일 2026-12-10. https://www.anthropic.com/news/risk-report-updates (확인일 2026-12-12; tier 3: official site)
2. AI R&D Risk Update: December 2026. Anthropic. 게시일 2026-12-10. https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf (확인일 2026-12-12; tier 3: official site)
3. Alignment Risk Update: December 2026. Anthropic. 게시일 2026-12-10. https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf (확인일 2026-12-12; tier 3: official site)
4. Anthropic's Responsible Scaling Policy. Anthropic. 게시일 2026-12-10. https://www.anthropic.com/responsible-scaling-policy (확인일 2026-12-12; tier 3: official site)
5. Recursive Self-Improvement and the Pace of AI Progress (Working Paper 2026-04). The Anthropic Institute. 게시일 2026-12-10. https://www.anthropic.com/research/working-papers/2026-04/recursive-self-improvement-and-the-pace-of-ai-progress.pdf (확인일 2026-12-12; tier 2: academic or news)
6. Risk Report: August 2026. Anthropic. 게시일 2026-08-14. https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf (확인일 2026-12-12; tier 3: official site)
7. Responsible Scaling Policy Version 3.4. Anthropic. 게시일 2026-07-08. https://assets.claude.com/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf (확인일 2026-12-12; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "앤트로픽 책임 있는 확장 정책 (RSP)." 버전 9a3777b6, 2026-12-12. https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy
---

Canonical page: [https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy)
