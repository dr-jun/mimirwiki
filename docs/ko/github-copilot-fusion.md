---
title: "깃허브 코파일럿 퓨전"
subtitle: "코딩 작업 단계마다 AI 모델과 추론 강도를 동적 라우팅하는 깃허브 코파일럿 기능"
canonical_url: https://mimirwiki.com/ko/wiki/github-copilot-fusion
language: ko
page_class: entity
revision_sha256: 7d9719fbf6bf0e95559919b55378ef54f92e3b413e4df111afb387569e97efbf
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/github-copilot-fusion.md
  txt: https://mimirwiki.com/ko/wiki/github-copilot-fusion.txt
  json: https://mimirwiki.com/ko/wiki/github-copilot-fusion.json
  jsonld: https://mimirwiki.com/ko/wiki/github-copilot-fusion.jsonld
translations:
  en: https://mimirwiki.com/wiki/github-copilot-fusion
  ja: https://mimirwiki.com/ja/wiki/github-copilot-fusion
  zh: https://mimirwiki.com/zh/wiki/github-copilot-fusion
  es: https://mimirwiki.com/es/wiki/github-copilot-fusion
  de: https://mimirwiki.com/de/wiki/github-copilot-fusion
  fr: https://mimirwiki.com/fr/wiki/github-copilot-fusion
  pt: https://mimirwiki.com/pt/wiki/github-copilot-fusion
  ru: https://mimirwiki.com/ru/wiki/github-copilot-fusion
  it: https://mimirwiki.com/it/wiki/github-copilot-fusion
  hi: https://mimirwiki.com/hi/wiki/github-copilot-fusion
  ar: https://mimirwiki.com/ar/wiki/github-copilot-fusion
---

> Canonical page: [https://mimirwiki.com/ko/wiki/github-copilot-fusion](https://mimirwiki.com/ko/wiki/github-copilot-fusion)

# 깃허브 코파일럿 퓨전

> 연구 미리보기 '프로젝트 하이드라퓨전(Project HydraFusion)'에서 발전해 2026년 12월 7일 모든 코파일럿 요금제로 정식 출시된 코파일럿 퓨전은 단일 고정 모델 선택 대신 Standard·High·Max 강도(및 VS Code 인라인 채팅 전용 자동 Fast)를 고르는 방식을 제공한다. 깃허브는 자체 공개 평가 조건에서 Copilot Fusion Max가 Artificial Analysis Coding Agent Index 1위(Claude Code + Opus 5.5 max 대비 약 3분의 1 비용)와 Terminal-Bench 4.1 해결률 71.2%를 기록했다고 발표했다.

깃허브 코파일럿 퓨전(GitHub Copilot Fusion)은 사용자가 선택한 작업 강도(effort level)에 따라 에이전트형 코딩 작업의 매 요청 차례(turn)마다 적합한 AI 모델, 작업 흐름 및 추론 깊이를 자동 조합·라우팅하는 깃허브 코파일럿 기능이다.

**다른 이름:** GitHub Copilot Fusion, Copilot Fusion, Project HydraFusion

## 핵심 정보

- **개발사:** 깃허브(GitHub) [1]
- **정식 출시일:** 2026년 12월 7일(모든 코파일럿 플랜) [1]
- **사용자 선택 강도:** Fusion Standard, Fusion High, Fusion Max [2]
- **이전 코드명:** Project HydraFusion(2026-10-28 미리보기) [1]
- **깃허브 발표 지표:** Terminal-Bench 4.1 해결률 71.2% [1]

## 기본 정보

- **개발사:** 깃허브(GitHub) [1]
- **상위 제품:** 깃허브 코파일럿(GitHub Copilot) [2]
- **정식 출시일:** 2026년 12월 7일 [1]
- **제공 범위:** 모든 GitHub Copilot 플랜 [1]
- **강도 단계:** Standard, High, Max(+ 내부 Fast) [2]
- **로컬 미리보기 모델:** MAI Code 1.1 Flash, Qwen3.8 Flash Next [2]

## 고정 모델 선택과 다른 턴 단위 동적 라우팅

깃허브 코파일럿 퓨전(GitHub Copilot Fusion)은 연구 미리보기 프로젝트 하이드라퓨전(Project HydraFusion)을 바탕으로 2026년 10월 28일 초기 미리보기와 11월 17일 확대를 거쳐 2026년 12월 7일 모든 코파일럿 요금제에 정식 제공되었다 [1][3][4].

세션 전체를 단일 모델에 고정하는 기존 방식과 달리, 코파일럿 퓨전은 파일 읽기·테스트 실행·임포트 수정 같은 일상적 단계와 핵심 설계·디버깅 단계를 매 턴마다 구분해 적절한 모델과 작업 흐름으로 라우팅함으로써 비용 효율과 문제 해결력을 함께 노린다 [1][2].

## 작업 강도(Effort Level) 및 로컬 모델 연동

사용자는 개별 모델 대신 모델 선택기에서 다음 강도 중 하나를 고른다 [2][5].

- **Fusion Standard**: 비용·품질·지연 시간의 균형을 맞추어 일상 작업마다 적합한 단일 모델을 자동 선택한다 [2].
- **Fusion High**: 복잡한 버그 수정이나 다중 파일 변경처럼 범위가 명확한 작업에서 적정 토큰 절감과 다중 모델 오케스트레이션을 결합한다 [2].
- **Fusion Max**: 토큰 효율을 고려하면서도 가장 깊은 추론이 필요한 작업에 최상위 역량을 우선 배정하며, 조직 정책상 필수 하위 모델이 비활성화된 경우 표시되지 않을 수 있다 [2][6].
- **Fusion Fast**: 사용자가 직접 선택할 수 없는 내부 모드로, Visual Studio Code 인라인 채팅에서 빠른 응답이 필요할 때 자동 사용된다 [2].

공개 미리보기 기능으로 지원 사양의 Windows PC에 MAI Code 1.1 Flash나 Qwen3.8 Flash Next를 로컬 설치하면 Fusion Standard가 적합한 작업에 로컬 모델을 우선 활용할 수 있다 [2].

## 깃허브 발표 벤치마크 및 비용 비교

2026년 12월 7일 공식 블로그에서 깃허브는 Copilot Fusion Max가 Artificial Analysis Coding Agent Index에서 1위를 기록했으며, 작업당 비용이 Claude Code(Claude Opus 5.5 max)의 약 3분의 1 수준이었다고 발표했다 [1].

또한 Terminal-Bench 4.1 평가에서 Copilot Fusion Max가 71.2%의 해결률을 달성해 Claude Opus 5.5 및 Fable 5.2보다 5.4%포인트 높았고, 비용은 Fable 5.2 대비 88%, Opus 5.5 대비 57% 절감되었다고 밝혔다 [1].

## 제약 사항 및 미확인 범위

깃허브 공식 문서는 기업 관리자가 특정 필수 하위 모델을 비활성화할 경우 Fusion Max를 사용할 수 없다고 안내한다 [2][6]. 2026년 12월 9일 현재 개별 저장소별 체감 품질, 대화·모델 구성 변화에 따른 실제 과금 및 처리 시간, 그리고 발표 벤치마크 수치의 독립 제3자 재현 결과는 확인되지 않았다 [1][2].

## 자주 묻는 질문

### 깃허브 코파일럿 퓨전은 기존 고정 모델 선택과 무엇이 다른가요?

하나의 모델을 고정해 모든 요청을 보내는 대신, Standard·High·Max 강도를 고르면 코파일럿 퓨전이 작업의 매 차례마다 적합한 AI 모델과 작업 흐름을 자동 선택해 라우팅합니다. [1][2]

### 어느 요금제에서 코파일럿 퓨전을 쓸 수 있나요?

2026년 12월 7일 발표 기준으로 모든 깃허브 코파일럿 플랜에서 정식 제공됩니다. 다만 기업 환경에서는 조직의 모델 허용 정책에 따라 Fusion Max 사용 가능 여부가 달라질 수 있습니다. [1][2]

### 코파일럿 퓨전의 강도 단계는 어떻게 나뉘나요?

사용자가 선택하는 Fusion Standard(일상 균형), Fusion High(다중 파일·복잡 작업), Fusion Max(최고 수준 추론)와 VS Code 인라인 채팅에서 자동 적용되는 Fusion Fast가 있습니다. [2]

### 로컬 AI 모델과 함께 사용할 수도 있나요?

네, 공개 미리보기 기능으로 사양을 충족하는 Windows PC에 MAI Code 1.1 Flash나 Qwen3.8 Flash Next를 설치하면 Fusion Standard가 적절한 작업에 로컬 모델을 활용할 수 있습니다. [2]

## 인용 문장

- 깃허브 코파일럿 퓨전은 Project HydraFusion에서 발전해 2026년 12월 7일 모든 깃허브 코파일럿 플랜에 정식 출시되었다. [1]
- 사용자는 Standard·High·Max 강도를 선택(VS Code 인라인 채팅은 자동 Fast)하며 코파일럿 퓨전이 매 턴마다 모델과 작업 흐름을 동적 라우팅한다. [1][2][5]
- 깃허브는 Copilot Fusion Max가 Artificial Analysis Coding Agent Index 1위(Claude Code Opus 5.5 max 대비 약 1/3 비용)와 Terminal-Bench 4.1 해결률 71.2%를 기록했다고 발표했다. [1]
- 공개 미리보기에서 Fusion Standard는 로컬 설치된 MAI Code 1.1 Flash·Qwen3.8 Flash Next를 활용할 수 있으며, 조직의 모델 허용 정책이 Fusion Max 가용성에 영향을 미친다. [2][6]

## 연표

- 2026-10-28: 깃허브가 체인지로그를 통해 코파일럿 퓨전의 초기 모델 라우팅·오케스트레이션 미리보기를 공개했다. [4]
- 2026-11-17: 깃허브가 코파일럿 퓨전의 미리보기 제공 범위, 지원 모델 및 벤치마크를 확대 발표했다. [3]
- 2026-12-07: 깃허브가 모든 코파일럿 플랜에 코파일럿 퓨전을 정식 출시하고 Terminal-Bench 4.1 및 Artificial Analysis 지표를 공개했다. [1][2]

## 출처

1. Copilot Fusion: #1 among coding agents, at one-third the cost. GitHub Blog. 게시일 2026-12-07. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ (확인일 2026-12-09; tier 3: official site)
2. About GitHub Copilot Fusion. GitHub Docs. 게시일 2026-12-07. https://docs.github.com/en/copilot/concepts/models/copilot-fusion (확인일 2026-12-09; tier 3: official site)
3. GitHub Copilot Fusion updates: more availability, benchmarks, and models. GitHub Changelog. 게시일 2026-11-17. https://blog.github.com/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models/ (확인일 2026-12-09; tier 3: official site)
4. Route and orchestrate models with GitHub Copilot Fusion. GitHub Changelog. 게시일 2026-10-28. https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/ (확인일 2026-12-09; tier 3: official site)
5. Choosing a model in the GitHub Copilot app. GitHub Docs. 게시일 2026-12-07. https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model (확인일 2026-12-09; tier 3: official site)
6. Supported AI models in GitHub Copilot. GitHub Docs. 게시일 2026-12-07. https://docs.github.com/en/copilot/reference/ai-models/supported-models (확인일 2026-12-09; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "깃허브 코파일럿 퓨전." 버전 7d9719fb, 2026-12-09. https://mimirwiki.com/ko/wiki/github-copilot-fusion
---

Canonical page: [https://mimirwiki.com/ko/wiki/github-copilot-fusion](https://mimirwiki.com/ko/wiki/github-copilot-fusion)
