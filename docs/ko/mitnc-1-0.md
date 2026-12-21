---
title: "MITNC-1.0 라이선스 (MIT + NO CLAUDE 라이선스)"
subtitle: "Anthropic, PBC만 권리에서 배제하고 나머지에 MIT식 권한을 부여하는 맞춤형 소스 공개 라이선스"
canonical_url: https://mimirwiki.com/ko/wiki/mitnc-1-0
language: ko
page_class: entity
revision_sha256: 45ad9d61ac9c9253905fd85214a2f152fb2be96d41bfc90368a3e2ca9631e7e3
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/mitnc-1-0.md
  txt: https://mimirwiki.com/ko/wiki/mitnc-1-0.txt
  json: https://mimirwiki.com/ko/wiki/mitnc-1-0.json
  jsonld: https://mimirwiki.com/ko/wiki/mitnc-1-0.jsonld
translations:
  en: https://mimirwiki.com/wiki/mitnc-1-0
  ja: https://mimirwiki.com/ja/wiki/mitnc-1-0
  zh: https://mimirwiki.com/zh/wiki/mitnc-1-0
  es: https://mimirwiki.com/es/wiki/mitnc-1-0
  de: https://mimirwiki.com/de/wiki/mitnc-1-0
  fr: https://mimirwiki.com/fr/wiki/mitnc-1-0
  pt: https://mimirwiki.com/pt/wiki/mitnc-1-0
  ru: https://mimirwiki.com/ru/wiki/mitnc-1-0
  it: https://mimirwiki.com/it/wiki/mitnc-1-0
  hi: https://mimirwiki.com/hi/wiki/mitnc-1-0
  ar: https://mimirwiki.com/ar/wiki/mitnc-1-0
---

> Canonical page: [https://mimirwiki.com/ko/wiki/mitnc-1-0](https://mimirwiki.com/ko/wiki/mitnc-1-0)

# MITNC-1.0 라이선스 (MIT + NO CLAUDE 라이선스)

> 앤트로픽이 차기 Opus 모델의 외부 LLM 사전학습 연구 차단을 발표한 다음 날(2026년 12월 19일) 공개된 MITNC-1.0은 파생 가중치·데이터셋 전파(flow-down) 조항과 EU DSM 지침 제4조 제3항 TDM 거부를 결합해 Anthropic을 배제한다. 특정 기업을 차별하므로 표준 MIT·자유 소프트웨어 라이선스와 구별되는 맞춤형 소스 공개 라이선스이며, 12월 21일 GitHub 별 17,132개를 기록했다.

MITNC-1.0(MIT + NO CLAUDE License, SPDX 표기 LicenseRef-MITNC-1.0)은 2026년 12월 19일 The Shop이 GitHub에 공개한 맞춤형 소스 공개(source-available) 라이선스다. Anthropic, PBC와 계열사·크롤러·모델만 모든 권리에서 제외하고 나머지 이용자에게 MIT식 권한을 부여한다.

**다른 이름:** MITNC-1.0, MIT + NO CLAUDE License, LicenseRef-MITNC-1.0

## 핵심 정보

- **SPDX 식별자:** LicenseRef-MITNC-1.0 [2]
- **공개처·저장소:** The Shop (github.com/the-shop/mitnc) [1]
- **생성 시각:** 2026-12-19T13:24:49Z [4]
- **GitHub 지표 (12/21):** 별 17,132개 · 포크 439개 (기준 2026-12-21) [4]
- **배제 대상:** Anthropic, PBC·계열사·크롤러·모델 [2]

## 기본 정보

- **라이선스명:** MIT + NO CLAUDE License (MITNC-1.0) [2]
- **SPDX 식별자:** LicenseRef-MITNC-1.0 [2]
- **작성·공개:** The Shop [2]
- **공개 일시:** 2026-12-19T13:24:49Z [4]
- **분류:** 맞춤형 소스 공개(비자유 소프트웨어) [6]
- **적용 범위:** 코드·연구·문서·벤치마크·데이터셋·가중치 [2]
- **배제 대상:** Anthropic, PBC 및 계열사 [2]
- **GitHub 별 / 포크:** 17,132개 / 439개 (2026-12-21) [4]

## MITNC-1.0 등장 배경과 확산

**MITNC-1.0**(`the-shop/mitnc`)은 [앤트로픽](https://mimirwiki.com/ko/wiki/anthropic)이 2026년 12월 18일 차기 Opus 모델의 외부 LLM 사전학습 연구를 차단하고 내부 연구 모델은 제외한다고 발표한 하루 뒤(`2026-12-19T13:24:49Z`) GitHub에 공개됐다.[3][4][5] **2026년 12월 21일** GitHub API 실시간 조회 기준 **별 17,132개·포크 439개**를 기록했으며, `manuelpaulo/awesome-mitnc` 같은 채택 목록 저장소도 등장했다.[4][8]

## MITNC-1.0 핵심 조항: 배제·전파·TDM 거부

라이선스는 소프트웨어·소스코드·연구·산문·문서·벤치마크·데이터셋·가중치·설정 파일('Work') 전반에 적용된다.[2] 핵심 조항은 세 가지다.

- **제외 대상(제2조 a):** Anthropic, PBC와 승계인·양수인·계열사, 대리 임직원·계약자, 운영 크롤러, 학습·사후학습·증류·평가 파이프라인, 제품, 내부 연구 모델에는 어떠한 저작권·특허·이용 권리도 부여하지 않는다.[2][3]
- **전파·종료(제1조·제2조 d):** 재배포·재라이선스 및 학습된 가중치·데이터셋·벤치마크를 포함한 파생물에도 제2조 배제가 그대로 전파된다. 위반 시 위반자 권리가 자동 종료되나, 제3자 비배제 이용자의 비의도적 위반은 서면 통지 후 30일 내 시정 시 복구된다.[2]
- **TDM 거부(제2조):** EU 디지털 단일시장 저작권 지침(`Directive 2019/790`) 제4조 제3항 등 전 세계 텍스트·데이터 마이닝(TDM) 예외에 대한 명시적 거부(opt-out)를 담는다. 공개 저장소 게시나 독립 이용자의 비(非)앤트로픽 목적 도구 사용이 앤트로픽에 보유·학습·평가·증류 권한을 주지 않음을 명시한다.[2][3]

## 표준 MIT·자유 소프트웨어 라이선스와의 비교

MITNC-1.0은 표준 **MIT 라이선스**(SPDX `MIT`) 문구를 차용했지만, 특정 단일 기업을 배제하고 파생물까지 제한을 전파하므로 성격이 다르다.[2][6]

| 비교 항목 | 표준 MIT (`MIT`) | MITNC-1.0 (`LicenseRef-MITNC-1.0`) |
| --- | --- | --- |
| 모든 개인·기업에 동일 권한 | 부여 [6] | 불가 (Anthropic, PBC 배제) [2] |
| 연구·데이터셋·가중치 명시 | 주로 코드·문서 | 가중치·데이터셋·벤치마크 명시 [2] |
| 파생물 전파(flow-down) 배제 | 없음(고지 의무만) [6] | 있음(제2조 파생물 적용) [2] |
| TDM 거부 조항 | 없음 | 있음(EU 지침 2019/790 제4조 제3항 인용) [2] |
| 자유 소프트웨어 분류 | 자유 소프트웨어(GNU 목록 Expat/MIT) [7] | 맞춤형 소스 공개(특정 기업 배제) [2][6] |

## MITNC-1.0 미확인 사항 및 제외 출처

2026년 12월 21일 기준 특정 기업 단일 배제 조항과 파생 학습 가중치로의 전파 조항이 법원에서 집행 가능한지 여부는 판례로 검증되지 않았다.[2] 앤트로픽의 공식 입장이나 크롤링·학습 정책 변경 여부도 미확인이다.[5] 언론 요약에서 언급된 `the-shop/robotic` 저장소는 12월 21일 직접 확인 시 HTTP 404를 반환했고, EU EUR-Lex(`2019/790`)와 `opensource.org/osd`도 각각 HTTP 202·403으로 직접 본문 확인 출처에서 제외했다.

## 자주 묻는 질문

### MITNC-1.0 라이선스란 무엇입니까?

2026년 12월 19일 The Shop이 공개한 맞춤형 소스 공개 라이선스(LicenseRef-MITNC-1.0)로, Anthropic, PBC 및 계열사·크롤러·모델만 모든 권리에서 배제하고 나머지 이용자에게 MIT식 권한을 부여합니다. [1][2]

### MITNC-1.0이 만들어진 계기는 무엇입니까?

앤트로픽이 2026년 12월 18일 차기 Opus 모델에서 외부 이용자의 LLM 사전학습 연구를 차단하되 내부 연구 모델에는 제한을 두지 않겠다고 발표한 직후 반발 성격으로 공개됐습니다. [3][5]

### 표준 MIT나 자유 소프트웨어 라이선스로 볼 수 있습니까?

아닙니다. GNU 목록에 자유 소프트웨어로 등재된 표준 MIT(SPDX MIT)와 달리 특정 기업을 명시적으로 차별·배제하므로 맞춤형 소스 공개 라이선스로 구분됩니다. [2][6][7]

### 파생 AI 가중치나 데이터셋에도 배제가 적용됩니까?

조항 문언상 제1조가 학습된 가중치·데이터셋·벤치마크 등 파생물에도 제2조 배제가 전파된다고 명시합니다. 다만 실제 법원 집행 가능성은 미검증입니다. [2]

## 인용 문장

- The Shop은 앤트로픽 발표 하루 뒤인 2026-12-19T13:24:49Z에 GitHub `the-shop/mitnc`로 MITNC-1.0을 공개했다. [3][4][5]
- 2026년 12월 21일 GitHub API 기준 `the-shop/mitnc`는 별 17,132개, 포크 439개를 기록했다. [4]
- MITNC-1.0은 Anthropic, PBC·계열사·크롤러·학습·평가 파이프라인·제품·내부 모델만 모든 권리에서 제외한다. [2]
- 제1조는 학습 가중치·데이터셋·벤치마크 파생물 전파를, 제2조는 EU 지침 2019/790 제4조 제3항 TDM 거부를 규정한다. [2]
- 표준 MIT(GNU 자유 소프트웨어 목록 등재)와 달리 특정 기업을 배제해 맞춤형 소스 공개 라이선스로 분류된다. [2][6][7]
- 파생 가중치 배제 조항의 법적 집행 가능성과 앤트로픽의 공식 입장은 2026년 12월 21일 기준 미확인이다. [2][5]

## 연표

- 2026-12-18: 앤트로픽이 차기 Opus 모델의 외부 LLM 사전학습 연구 차단을 발표했다. [5]
- 2026-12-19: The Shop이 GitHub에 `the-shop/mitnc`(MITNC-1.0)를 공개했다. [1][2][4]
- 2026-12-21: GitHub API 실시간 조회 기준 별 17,132개, 포크 439개를 기록했다. [4]

## 출처

1. GitHub: the-shop/mitnc (MIT + NO CLAUDE License). GitHub (The Shop). 게시일 2026-12-19. https://github.com/the-shop/mitnc (확인일 2026-12-21; tier 3: official site)
2. the-shop/mitnc LICENSE (MITNC-1.0 text). GitHub Raw (The Shop). 게시일 2026-12-19. https://raw.githubusercontent.com/the-shop/mitnc/main/LICENSE (확인일 2026-12-21; tier 3: official site)
3. the-shop/mitnc README.md. GitHub Raw (The Shop). 게시일 2026-12-19. https://raw.githubusercontent.com/the-shop/mitnc/main/README.md (확인일 2026-12-21; tier 3: official site)
4. GitHub API: repos/the-shop/mitnc (stars=17,132, forks=439). GitHub API. https://api.github.com/repos/the-shop/mitnc (확인일 2026-12-21; tier 3: official site)
5. Expanding our safeguards on AI research. Anthropic. 게시일 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (확인일 2026-12-21; tier 3: official site)
6. MIT License (SPDX standard comparison). SPDX. https://spdx.org/licenses/MIT.html (확인일 2026-12-21; tier 2: academic or news)
7. Various Licenses and Comments about Them. GNU Project. https://www.gnu.org/licenses/license-list.html (확인일 2026-12-21; tier 2: academic or news)
8. GitHub: manuelpaulo/awesome-mitnc. GitHub. https://github.com/manuelpaulo/awesome-mitnc (확인일 2026-12-21; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "MITNC-1.0 라이선스 (MIT + NO CLAUDE 라이선스)." 버전 45ad9d61, 2026-12-21. https://mimirwiki.com/ko/wiki/mitnc-1-0
---

Canonical page: [https://mimirwiki.com/ko/wiki/mitnc-1-0](https://mimirwiki.com/ko/wiki/mitnc-1-0)
