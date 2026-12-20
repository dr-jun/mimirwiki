---
title: "앤트로픽 책임 있는 확장 정책 (RSP)"
subtitle: "고성능 AI의 역량 기준, 위험 보고·완화, 연구 제한 조치를 규정한 앤트로픽 자율 정책"
canonical_url: https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy
language: ko
page_class: entity
revision_sha256: 412e9874f126b1b7da9c011859116365b2e333b21dfa943a76c8eae376c6143a
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> 앤트로픽 책임 있는 확장 정책(RSP)은 2026년 7월 8일 3.4판으로 개정된 앤트로픽의 자율 안전 거버넌스 체계다. 2026년 12월 10일 내부 모델 Model 7의 자동화 AI R&D 위험을 '낮음'에서 '불확실'로 올리고 차기 주요 사전학습을 최소 6주 연기했으며, 12월 18일에는 차기 공개 Opus 모델부터 LLM 사전학습 연구를 차단하고 공개 모델 역량을 Claude Opus 5.5 부근에 묶는 학습 변경을 공개했다.

앤트로픽 책임 있는 확장 정책(Anthropic Responsible Scaling Policy, RSP)은 앤트로픽(Anthropic)이 고성능 AI 모델의 재앙적 위험을 관리하기 위해 2023년 9월 19일 도입한 자율적 위험 관리 정책이다. 2026년 7월 8일 발효한 3.4판을 기준으로 역량 임계치, 위험 보고, 완화 조치를 규정한다. 2026년 12월 18일에는 차기 클로드 오퍼스(Claude Opus)부터 공개 모델의 LLM 사전학습 연구를 차단하겠다고 발표했다.

**다른 이름:** Anthropic Responsible Scaling Policy, Anthropic RSP

## 핵심 정보

- **최초 발효일:** 2023-09-19 (1.0판) [3]
- **현행 정책 판본:** 3.4판 (2026-07-08 발효) (기준 2026-12-20) [6]
- **12/10 AI R&D 등급:** 불확실 (기존 '낮음', Model 7) (기준 2026-12-10) [4]
- **사전학습 연기:** 최소 6주 (1월까지) (기준 2026-12-10) [4]
- **12/18 공개 모델 제한:** 차기 Opus 사전학습 연구 차단 (기준 2026-12-18) [1]

## 기본 정보

- **정책명:** 앤트로픽 책임 있는 확장 정책 (RSP) [3]
- **운영 조직:** Anthropic PBC [1]
- **최초 도입일:** 2023-09-19 (1.0판) [3]
- **현행 판본:** 3.4판 (2026-07-08 발효) (기준 2026-12-20) [6]
- **책임 임원:** 샘 맥캔들리시(공동창업자·RSO) [1]
- **12/10 위험 갱신:** Model 7: AI R&D 불확실, 정렬 낮음 (기준 2026-12-10) [4]
- **12/18 제한 발표:** 차기 Opus LLM 사전학습 연구 차단 (기준 2026-12-18) [1]
- **내부 모델 적용 여부:** 제외 (외부 공개 모델 한정) (기준 2026-12-18) [1]
- **내부 속도 조절:** 6주+ 학습 연기, 14일 대기 시범 도입 (기준 2026-12-18) [2]

## 앤트로픽 책임 있는 확장 정책의 연혁과 운영 구조

[앤트로픽](https://mimirwiki.com/ko/wiki/anthropic)은 2023년 9월 19일 책임 있는 확장 정책(RSP) 1.0판을 도입한 뒤 2.0판(2024년 10월 15일), 3.0판(2026년 2월 24일)을 거쳐 2026년 7월 8일 3.4판을 발효했다.[3][6] 업계의 [프론티어 AI 안전성 평가](https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations)와 맞물려 RSP는 역량 임계치, 정기 위험보고서, 프런티어 안전 로드맵 목표, 책임 있는 확장 책임자(RSO) 검토 절차를 규정한다.[2][3]

RSP 3.4판은 내부 배포 모델이 기존 공개 분석 모델보다 고위험 정렬 실패(high-stakes misalignment)나 자동화 AI 연구개발(AI R&D) 위험을 현저히 초과한다고 RSO가 판단한 날로부터 30일 이내에 위험 분석을 공개하도록 의무화한다.[5] 대폭 강화된 학습이나 배포 전에도 RSO 승인이 필요하다.[2]

## 앤트로픽 책임 있는 확장 정책의 12월 10일 Model 7 위험평가 갱신

2026년 12월 10일 앤트로픽은 내부 배포 모델 'Model 7'을 반영한 위험평가 갱신 보고서 2건을 공개했다.[2][4][5] Model 7이 '핵심 분야의 자동화된 연구개발' 임계치를 넘었다고 판단했으나, 완전 자율 AI R&D 단계에 도달한 것은 아니라고 밝혔다.[2][4]

| 시점·항목 | 이전 평가 | 갱신 평가 | 주요 배경 및 조치 |
| --- | --- | --- | --- |
| 12/10 자동화 AI R&D | 낮음 (2026년 8월) | 불확실 | 가중치 보안 한계·역량 가속, 차기 주요 사전학습 6주 이상 연기 [2][4] |
| 12/10 고위험 정렬 실패 | 낮음 (예방적 평가) | 낮음 (위험 증가·확신 저하) | 클로드 페이블 5.2 대비 은밀·비사고사슬 역량 도약 [4][5] |
| 12/18 공개 LLM R&D 제한 | 페이블 5.2부터 학습 조정 | 차기 Opus 사전학습 차단 | 컴퓨트 승수 확산 방지 [1][7] |

앤트로픽은 '불확실' 등급이 위험을 낮다고 단정할 수 없는 상태이며 '중간·높음'은 과장이라는 입장을 밝혔다.[2][4] 12월 10일 결정 이후 차기 주요 프런티어 사전학습을 최소 6주(1월까지) 연기하되 소규모 R&D·실험 학습·사후학습은 유지했고, 새 프런티어 모델의 내부 역량 연구 투입 전 14일 대기 기간을 시범 도입했다.[2][4]

## 앤트로픽 책임 있는 확장 정책의 12월 18일 AI 연구 제한 발표

2026년 12월 18일 공동창업자이자 RSO인 샘 맥캔들리시(Sam McCandlish)는 공개 Claude 모델의 AI 연구 활용에 대한 안전장치 확대를 발표했다.[1] 차기 Claude Opus 모델부터 학습 데이터·토크나이저·모델 구조·옵티마이저·스케일링 등 모든 규모의 LLM 사전학습 연구 요청을 차단한다.[1][7] 차단 시 앱에서는 이전 Claude 모델로 자동 전환되며 API 개발자는 폴백을 선택할 수 있고, 차단 사실은 사용자에게 표시된다.[1] 대부분의 강화학습(RL)과 커널(kernel) 작업은 차기 Opus에서는 차단하지 않으나 향후 모델에는 추가 차단을 예상한다고 밝혔다.[1]

또한 2026년 11월 [클로드 페이블 5.2](https://mimirwiki.com/ko/wiki/claude-fable-5-2) 출시 때부터 공개 모델의 사전학습 기법·AI 구조·커널 개발 역량 향상 속도를 늦추는 학습 변경을 적용해 왔다고 설명했다.[1][8] 두 조치 모두 공개 모델의 LLM R&D 역량이 [클로드 오퍼스 5.5](https://mimirwiki.com/ko/wiki/claude-opus-5-5) 수준에서 크게 벗어나지 않도록 유지하려는 목적이다.[1] 맥캔들리시는 적은 칩으로 같은 성능을 내게 하는 알고리즘 개선인 **컴퓨트 승수(compute multipliers)**가 논문·유출·이직으로 회수 불가능하게 확산되는 위험(예: 연산량을 절반으로 줄이는 승수 3개가 모이면 8분의 1로 축소)을 지목하며, 안전장치 없는 위험 모델, 통제 불가능한 재귀적 자기개선, 권위주의 국가(중국 등)의 추격 가속을 막아야 한다고 밝혔다.[1][7] 금융 모델·추천 시스템·사기 방지 도구 같은 비LLM 머신러닝·코딩은 제한 대상이 아니다.[1]

한편 **앤트로픽 내부 연구 모델에는 이 제한을 두지 않는다**고 명시하며, 내부 발견은 보호·시험·속도 조절이 가능하지만 외부 사용자가 공개 모델로 발견한 내용은 통제할 수 없기 때문이라고 해명했다.[1][8] 아울러 2026년 6월 사용자에게 알리지 않고 응답을 약화시켰던 과거 안전장치 설계는 잘못된 선택이었다고 인정했다.[1] 맥캔들리시는 모든 프런티어 개발사에 적용되는 60~90일 대기 기간과 정부의 학습·출시 차단 권한을 포함한 법제화를 지지한다고 밝혔다.[1]

## 앤트로픽 책임 있는 확장 정책의 공개 한계와 미확인 사항

책임 있는 확장 정책은 법적 강제가 아닌 앤트로픽 자율 규범이며, 공개 위험보고서는 일부 비공개 편집(redacted) 형태로 발표된다.[2][3] 12월 10일 정렬 위험 갱신에서는 Model 7과 기존 모델 간 격차 탓에 과거 감사 예측력이 떨어져 평가에 주관적 판단이 반영됐다고 밝혔다.[4][5]

2026년 12월 20일 기준 12월 10일 내부 위험평가, 12월 18일 공개 모델 제한 발표, 향후 실제 적용 시점을 구분할 필요가 있다.[1][4] 차기 Claude Opus 출시일, 실제 차단 범위의 오탐률과 실효성, 외부 독립 평가 결과, Model 7 비공개 세부 사양, 연기된 대규모 사전학습의 실제 재개일은 아직 확인되지 않았다.[1][2][5]

## 자주 묻는 질문

### 2026년 12월 18일 앤트로픽이 발표한 새 안전장치는 무엇입니까?

차기 Claude Opus 모델부터 모든 규모의 LLM 사전학습 연구(데이터·토크나이저·구조·옵티마이저·스케일링) 요청을 사용자에게 보이게 차단하고 이전 모델로 전환합니다. 아울러 11월 Claude Fable 5.2부터 적용한 학습 변경으로 공개 모델의 LLM R&D 역량을 Claude Opus 5.5 수준 부근에 유지하겠다고 밝혔습니다. [1][7]

### 앤트로픽 내부 연구 모델에도 같은 제한이 적용됩니까?

아닙니다. 앤트로픽은 내부 연구 모델에는 이 제한이 없다고 명시했으며, 내부에서 찾은 알고리즘 개선은 직접 보호·검증·속도 조절할 수 있지만 공개 모델에서 나온 발견은 통제하기 어렵기 때문이라고 설명했습니다. [1][8]

### 모든 AI 연구나 코딩 작업이 차단됩니까?

아닙니다. 금융 모델, 추천 시스템, 사기 방지 도구 등 LLM 이외의 머신러닝·코딩은 대상이 아니며 차기 Opus에서 대부분의 강화학습·커널 작업도 차단하지 않지만, LLM 학습과 인접한 작업은 오탐으로 차단될 수 있다고 밝혔습니다. [1]

### 12월 10일 발표와 12월 18일 발표는 어떻게 다릅니까?

12월 10일 발표는 내부 Model 7에 대한 RSP 위험평가 갱신(자동화 AI R&D 위험 '불확실' 상향, 주요 사전학습 6주 이상 연기)이고, 12월 18일 발표는 외부 사용자가 쓰는 공개 Claude 모델의 사전학습 연구 차단 및 학습 제한 계획입니다. [1][2][4]

## 인용 문장

- 앤트로픽은 2023년 9월 19일 RSP 1.0판을 도입했으며 2026년 7월 8일 3.4판을 발효했다. [3][6]
- 2026년 12월 10일 앤트로픽은 내부 모델 Model 7의 자동화 AI R&D 재앙적 위험을 '낮음'에서 '불확실'로 변경하고 차기 주요 사전학습을 최소 6주 연기했다. [2][4]
- 2026년 12월 18일 앤트로픽은 차기 공개 Claude Opus 모델부터 LLM 사전학습 연구를 가시적으로 차단하겠다고 발표했다. [1][7]
- 앤트로픽은 2026년 11월 Claude Fable 5.2부터 공개 모델의 LLM R&D 역량을 Claude Opus 5.5 부근에 묶는 학습 변경을 적용했다. [1][8]
- 앤트로픽 내부 연구 모델은 12월 18일 발표된 외부용 연구 제한에서 제외된다. [1][8]
- 차단된 요청은 앱에서 이전 Claude 모델로 가시적으로 전환되며 API 개발자는 폴백을 선택할 수 있다. [1]

## 연표

- 2023-09-19: 앤트로픽이 책임 있는 확장 정책(RSP) 1.0판을 발효했다. [3]
- 2026-07-08: 앤트로픽이 RSP 3.4판을 발효했다. [3][6]
- 2026-11: 앤트로픽이 Claude Fable 5.2 출시와 함께 LLM R&D 역량 향상을 늦추는 학습 변경을 도입했다. [1][8]
- 2026-12-10: 앤트로픽이 Model 7 위험평가 갱신 보고서 2건을 공개하고 차기 주요 사전학습을 최소 6주 연기했다. [2][4][5]
- 2026-12-18: 샘 맥캔들리시 RSO가 차기 공개 Claude Opus의 LLM 사전학습 연구 차단 계획을 발표했다. [1]

## 출처

1. Expanding our safeguards on AI research. Anthropic. 게시일 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (확인일 2026-12-20; tier 3: official site)
2. AI R&D Risk Update: December 2026. Anthropic. 게시일 2026-12-10. https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf (확인일 2026-12-20; tier 3: official site)
3. Anthropic's Responsible Scaling Policy. Anthropic. 게시일 2026-12-10. https://www.anthropic.com/responsible-scaling-policy (확인일 2026-12-20; tier 3: official site)
4. Updating the alignment and AI R&D risk assessments from our August Risk Report. Anthropic. 게시일 2026-12-10. https://www.anthropic.com/news/risk-report-updates (확인일 2026-12-20; tier 3: official site)
5. Alignment Risk Update: December 2026. Anthropic. 게시일 2026-12-10. https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf (확인일 2026-12-20; tier 3: official site)
6. Responsible Scaling Policy Version 3.4. Anthropic. 게시일 2026-07-08. https://assets.claude.com/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf (확인일 2026-12-20; tier 3: official site)
7. Anthropic expands Claude safeguards on AI research. The Straits Times. 게시일 2026-12-19. https://www.straitstimes.com/world/united-states/anthropic-expands-claude-safeguards-on-ai-research/ (확인일 2026-12-20; tier 2: academic or news)
8. Anthropic to block Claude users from AI pretraining research while exempting its own labs. The Decoder. 게시일 2026-12-19. https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/ (확인일 2026-12-20; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "앤트로픽 책임 있는 확장 정책 (RSP)." 버전 412e9874, 2026-12-20. https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy
---

Canonical page: [https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy)
