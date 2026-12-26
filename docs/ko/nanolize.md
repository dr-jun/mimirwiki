---
title: "나놀라이즈 (Nanolize, NVlabs/nanolize)"
subtitle: "AI 코딩 에이전트용 코드베이스 축소 도구이자 Nano Code2Video를 포함한 NVIDIA Research의 Apache-2.0 오픈소스 프레임워크"
canonical_url: https://mimirwiki.com/ko/wiki/nanolize
language: ko
page_class: entity
revision_sha256: ace2c29954f90798fb0faba671f261178d1af7c47fc7abcd887d593b5af493ea
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/nanolize.md
  txt: https://mimirwiki.com/ko/wiki/nanolize.txt
  json: https://mimirwiki.com/ko/wiki/nanolize.json
  jsonld: https://mimirwiki.com/ko/wiki/nanolize.jsonld
translations:
  en: https://mimirwiki.com/wiki/nanolize
  ja: https://mimirwiki.com/ja/wiki/nanolize
  zh: https://mimirwiki.com/zh/wiki/nanolize
  es: https://mimirwiki.com/es/wiki/nanolize
  de: https://mimirwiki.com/de/wiki/nanolize
  fr: https://mimirwiki.com/fr/wiki/nanolize
  pt: https://mimirwiki.com/pt/wiki/nanolize
  ru: https://mimirwiki.com/ru/wiki/nanolize
  it: https://mimirwiki.com/it/wiki/nanolize
  hi: https://mimirwiki.com/hi/wiki/nanolize
  ar: https://mimirwiki.com/ar/wiki/nanolize
---

> Canonical page: [https://mimirwiki.com/ko/wiki/nanolize](https://mimirwiki.com/ko/wiki/nanolize)

# 나놀라이즈 (Nanolize, NVlabs/nanolize)

> NVIDIA Research(NVlabs)가 2026년 12월 Apache-2.0으로 공개한 나놀라이즈(Nanolize)는 기존 코드의 동작 검사를 먼저 동결해 둔 뒤 새 재작성 코드를 검증하는 방식으로 재작성과 검증을 분리한다. 동료 심사 전 사전공개 논문(arXiv:2612.10354, 2026년 12월 7일)에서 저자들은 오픈소스 9개 저장소 평균 45.3% 토큰 감소(동결 검사 715개)와 7개 언어 14개 저장소 평균 58.8% 감소(603개), Detectron2 데모 -36.0%(222개 검사)를 자체 보고했다. 2026년 12월 26일 기준 깃허브 스타는 3,363개, 포크는 249개이며 태그된 정식 릴리스는 없다.

나놀라이즈(Nanolize, NVlabs/nanolize)는 2026년 12월 NVIDIA Research가 Apache-2.0 라이선스로 공개한 오픈소스 프레임워크로, AI 에이전트가 기존 저장소의 동작을 유지한 채 더 작은 코드베이스로 재작성해 토큰 비용과 인지 부하를 줄이도록 돕는다. 같은 저장소에 문서 기획안으로 3D 블렌더 영상을 만드는 Nano Code2Video 스킬과 다중 에이전트 Slurm 하네스도 포함된다.

**다른 이름:** Nanolize, NVlabs/nanolize, Nano Code2Video

## 핵심 정보

- **개발·라이선스:** NVIDIA Research (NVlabs), Apache-2.0 [5]
- **기술 보고서:** arXiv:2612.10354 (2026-12-07 사전공개 논문) [1]
- **깃허브 지표:** 스타 3,363개, 포크 249개, 태그 릴리스 0건 (2026-12-26 기준) (기준 2026-12-26) [3]
- **저자 보고 토큰 절감:** 9개 저장소 평균 45.3%, 14개 저장소 평균 58.8%, Detectron2 데모 -36.0%(222개 검사) [1]
- **함께 포함된 도구:** nano-skill 및 Nano Code2Video (스킬·다중 에이전트 Slurm 하네스) [4]

## 기본 정보

- **이름:** Nanolize (NVlabs/nanolize) [3]
- **개발 조직:** NVIDIA Research (NVlabs) [5]
- **라이선스:** Apache License 2.0 [5]
- **주 사용 언어:** Python [3]
- **저장소 생성일:** 2026년 12월 4일 [3]
- **정식 태그 릴리스:** 없음 (2026년 12월 26일 기준) [7]
- **사전공개 논문:** arXiv:2612.10354v1 (2026년 12월 7일) [2]
- **제1저자:** Yukang Chen (Song Han 포함 공저 13인) [1]

## 나놀라이즈 개요와 재작성·검증 분리 방식

나놀라이즈(`NVlabs/nanolize`)는 AI 코딩 에이전트가 저장소를 읽고 수정·실행할 때 토큰 비용을 키우는 소프트웨어 비대화를 줄이기 위해 2026년 12월 4일 **Apache License 2.0**(저작권 NVIDIA Corporation & Affiliates)으로 공개됐다.[3][5] 2026년 12월 7일 제출된 사전공개 논문 *Nanolize Code with Agents*(`arXiv:2612.10354`, Yukang Chen·Weian Mao·Yi Ge 등 14인, Song Han 포함)는 단순 줄 수 압축만으로는 호환 계층·선택 기능·분산된 추상화라는 구조적 잡음이 남는다고 지적한다.[1][2]

이에 따라 나놀라이즈는 **재작성**과 **검증**을 분리한다.[1] 에이전트가 원본 저장소의 동작 명세서(전체 기능 또는 선택된 하위 기능)를 바탕으로 새 코드를 처음부터 작성하고, 기존 저장소의 테스트와 기준 출력으로 보강·동결한 동작 검사(frozen behavior checks)를 통과하는지 확인한다.[1] 저장소에는 처음부터 간결한 코드를 작성하도록 돕는 `nano-skill`도 함께 들어 있다.[4]

## 저자 보고 코드 축소율과 Detectron2 결과

공개된 정량 수치는 독립 제3자 검증이 아니라 2026년 12월 7일 arXiv 사전공개 논문과 공식 프로젝트 페이지의 저자·프로젝트 자체 보고치다.[1][6]

- **오픈소스 9개 저장소**: 토큰 기준 코드 크기가 평균 **45.3%** 줄었고, 동결 동작 검사 **715개**를 모두 통과했다.[1]
- **추가 14개 저장소(C·C++·Rust·Go 등 7개 언어)**: 평균 **58.8%** 감소했으며 동결 동작 검사 **603개**를 모두 통과했다.[1]
- **Detectron2 공식 데모**: 프로젝트 페이지 기준 원본 **576,472토큰**에서 **36.0%** 감소했고, 동작 검사 **222개**를 통과했다.[6]
- **후속 에이전트 코드 이해 과제**: 별도 Detectron2 이해 과제에서 재작성 코드를 쓴 에이전트의 토큰 사용량이 원본 대비 **36.5%** 줄었다고 보고했다.[1]

## Nano Code2Video 스킬·하네스와 제작 비용 표기

`NVlabs/nanolize` 저장소에는 텍스트 기획안을 Blender 3D 영상으로 제작하는 **Nano Code2Video**가 단일 에이전트용 스킬(`nano-code2video/skill/`)과 다중 에이전트 Slurm 하네스(`nano-code2video/harness/`) 형태로 포함돼 있다.[4] README에 기재된 7개 시연 작품의 저자 자체 보고 수치는 다음과 같다.[4]

| 작품 | 길이 | 에이전트 세션 | 토큰 (M) | 모델 비용 (USD) | GPU 시간 |
| --- | --- | --- | --- | --- | --- |
| Apollo 11 | 232초 | 14,271 | 23,381 | $14,660.39 | 500.43 |
| Rally in the Rain | 40초 | 515 | 6,281 | $4,518.60 | 731.30 |
| Space Elevator | 28초 | 1,103 | 1,833 | $1,211.43 | 39.44 |
| Nano Interstellar | 30초 | 761 | 1,039 | $703.72 | 25.40 |
| The Last Bowl | 30초 | 364 | 1,088 | $691.30 | 41.18 |
| Relay Station | 15초 | 172 | 598 | $376.60 | 22.81 |
| The Watchmaker | 15초 | 181 | 548 | $358.44 | 25.08 |

README는 이 수치가 **개별 제작 사례**이며, 에이전트 수는 사용량이 기록된 세션 수, 모델 비용은 **GPU 비용을 제외한 과거 단가 기준**, GPU 시간은 렌더링 사이 대기 시간을 포함한 할당 용량 기준이라고 명시한다.[4]

## 라이선스와 저장소·릴리스 현황

`NVlabs/nanolize`는 **Apache License 2.0**을 채택해 저작권·고지 유지 등 표준 조건 아래 상업적 이용, 수정, 재배포를 허용한다.[5] 2026년 12월 26일 기준 깃허브 저장소 주 언어는 Python이며 **스타 3,363개**, **포크 249개**, 열린 이슈 **13건**이 집계됐다.[3] 공식 `releases` 페이지에는 **태그된 정식 릴리스가 없으며**, 사용자는 `main` 브랜치와 `code2video-apollo-11`, `code2video-rally` 같은 개별 시연 브랜치를 참조하는 구조다.[4][7]

## 연구 해석 유의점과 미확인 사항

기술 보고서(`arXiv:2612.10354v1`)는 **동료 심사 전 사전공개 논문(preprint)**이며, 학회·학술지 채택 여부는 확인되지 않았다.[1][2] 2026년 12월 26일 기준 저자가 보고한 토큰 감소율(45.3%, 58.8%, 36.0%, 36.5%)과 Nano Code2Video 제작 비용·GPU 시간의 독립 제3자 재현 결과는 확인되지 않았다.[1][4][6] 깃허브 스타·포크·이슈 수치는 시점에 따라 변동한다.[3]

## 자주 묻는 질문

### 나놀라이즈(Nanolize)는 일반 코드 압축이나 리팩터링 도구와 무엇이 다른가요?

기존 코드 줄 수를 줄이는 대신 동작 명세서를 기준으로 저장소를 처음부터 다시 작성한다는 점이 다릅니다. 새 코드를 시험하기 전에 원본에서 뽑은 동작 검사를 동결해 두므로 선택적 호환 계층과 분산된 추상화를 걷어내면서 기능 유지를 확인합니다. [1]

### 코딩 에이전트 토큰이 실제로 얼마나 줄어드나요?

2026년 12월 7일 사전공개 논문과 공식 페이지 기준으로 9개 저장소 평균 45.3%(검사 715개), 7개 언어 14개 저장소 평균 58.8%(검사 603개), Detectron2 데모 -36.0%(검사 222개)가 보고됐습니다. 다만 모두 저자 자체 보고치이며 독립 재현은 아직 확인되지 않았습니다. [1][6]

### 상업적 프로젝트에서도 무료로 쓸 수 있나요?

네, 가능합니다. 저장소가 Apache License 2.0으로 배포되므로 저작권·고지 유지 등 표준 조건을 지키면 상업적 이용과 수정·재배포가 허용됩니다. [5]

### 저장소 안의 Nano Code2Video는 무엇인가요?

문서 기획안을 바탕으로 Blender 3D 영상을 만드는 단일 에이전트 스킬과 다중 에이전트 Slurm 하네스입니다. README에 적힌 대표 사례 Apollo 11(232초)은 에이전트 세션 14,271개, 모델 비용 $14,660.39(GPU 요금 제외), 할당 GPU 500.43시간을 기록했습니다. [4]

### 정식 릴리스 버전이나 동료 심사를 통과한 논문이 있나요?

아니요. 2026년 12월 26일 기준 깃허브 releases 페이지에 태그된 정식 릴리스가 없고, arXiv:2612.10354v1도 동료 심사 전 사전공개 논문입니다. [1][7]

## 인용 문장

- NVlabs/nanolize는 Apache License 2.0(2026 NVIDIA Corporation & Affiliates)으로 배포되며 2026년 12월 26일 기준 태그된 정식 릴리스가 없다. [5][7]
- 2026년 12월 7일 사전공개 논문 arXiv:2612.10354는 원본 저장소 동작 검사를 동결한 뒤 재작성 코드를 시험해 재작성과 검증을 분리한다. [1][2]
- 저자들은 9개 저장소 평균 45.3%(동결 검사 715개), 7개 언어 14개 저장소 평균 58.8%(603개) 토큰 감소와 Detectron2 이해 과제 토큰 36.5% 절감을 자체 보고했다. [1]
- 공식 프로젝트 페이지는 Detectron2 재작성 데모가 원본 576,472토큰 대비 36.0% 감소하고 222개 동작 검사를 통과했다고 소개한다. [6]
- README의 Nano Code2Video 비용 수치(Apollo 11 모델 비용 $14,660.39, GPU 500.43시간 등)는 과거 단가 기준 개별 제작 기록이며 GPU 요금은 제외돼 있다. [4]

## 연표

- 2026-12-04: NVIDIA Research가 Apache-2.0 라이선스로 NVlabs/nanolize 깃허브 저장소를 생성한다. [3][5]
- 2026-12-07: Yukang Chen 등 14인이 사전공개 논문 "Nanolize Code with Agents"(arXiv:2612.10354v1)를 제출한다. [1][2]
- 2026-12-26: NVlabs/nanolize 저장소가 스타 3,363개, 포크 249개, 태그 릴리스 0건을 기록한다. [3][7]

## 출처

1. Nanolize Code with Agents (arXiv:2612.10354). arXiv. 게시일 2026-12-07. https://arxiv.org/abs/2612.10354 (확인일 2026-12-26; tier 2: academic or news)
2. Nanolize Code with Agents (HTML v1). arXiv. 게시일 2026-12-07. https://arxiv.org/html/2612.10354v1 (확인일 2026-12-26; tier 2: academic or news)
3. NVlabs/nanolize repository. GitHub. https://github.com/NVlabs/nanolize (확인일 2026-12-26; tier 3: official site)
4. NVlabs/nanolize README.md. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/README.md (확인일 2026-12-26; tier 3: official site)
5. NVlabs/nanolize Apache-2.0 LICENSE. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/LICENSE (확인일 2026-12-26; tier 3: official site)
6. Nanolize Project Page. NVIDIA Research (NVlabs). https://nvlabs.github.io/nanolize/ (확인일 2026-12-26; tier 3: official site)
7. NVlabs/nanolize Releases. GitHub. https://github.com/NVlabs/nanolize/releases (확인일 2026-12-26; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "나놀라이즈 (Nanolize, NVlabs/nanolize)." 버전 ace2c299, 2026-12-26. https://mimirwiki.com/ko/wiki/nanolize
---

Canonical page: [https://mimirwiki.com/ko/wiki/nanolize](https://mimirwiki.com/ko/wiki/nanolize)
