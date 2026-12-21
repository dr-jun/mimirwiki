---
title: "아르텍스 (ARTEX)"
subtitle: "사이버 침투 자동화에 악용된 Go 언어 기반 멀티에이전트 AI 침투 테스트 프레임워크"
canonical_url: https://mimirwiki.com/ko/wiki/artex
language: ko
page_class: entity
revision_sha256: 549e2ae3d62510130cd83202dc3cf034ea1821ac9c4e2e52e9811626aa6b9ead
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/artex.md
  txt: https://mimirwiki.com/ko/wiki/artex.txt
  json: https://mimirwiki.com/ko/wiki/artex.json
  jsonld: https://mimirwiki.com/ko/wiki/artex.jsonld
translations:
  en: https://mimirwiki.com/wiki/artex
  ja: https://mimirwiki.com/ja/wiki/artex
  zh: https://mimirwiki.com/zh/wiki/artex
  es: https://mimirwiki.com/es/wiki/artex
  de: https://mimirwiki.com/de/wiki/artex
  fr: https://mimirwiki.com/fr/wiki/artex
  pt: https://mimirwiki.com/pt/wiki/artex
  ru: https://mimirwiki.com/ru/wiki/artex
  it: https://mimirwiki.com/it/wiki/artex
  hi: https://mimirwiki.com/hi/wiki/artex
  ar: https://mimirwiki.com/ar/wiki/artex
---

> Canonical page: [https://mimirwiki.com/ko/wiki/artex](https://mimirwiki.com/ko/wiki/artex)

# 아르텍스 (ARTEX)

> 2026년 7월 개발자 'Autumn-27'이 인가된 보안 점검용으로 GitHub에 올린 ARTEX는 10월 원본 삭제 후에도 포크·미러·ARTEX PRO로 계속 유통되고 있다. FBI IC3(11월 13일·12월 5일 경보)는 일부 공격이 3시간 미만 만에 관리자 권한을 확보했고 11월 초 공개 노출 콘솔이 1,600건을 넘었다고 밝혔으며, CrowdStrike는 7~11월 AI 보조 침해가 91배 급증했다고 보고했다.

아르텍스(ARTEX)는 대형언어모델(LLM)을 연결해 자연어 목표를 다단계 사이버 침투 작업으로 자동 변환하는 Go 언어 기반 자율 멀티에이전트 침투 테스트 프레임워크다. 2026년 7월 GitHub에 공개됐다가 10월 삭제됐으나 포크와 상용 변종(ARTEX PRO)을 통해 확산됐다.

**다른 이름:** ARTEX, ARTEX PRO

## 핵심 정보

- **언어·구조:** Go 언어, LLM 기반 멀티에이전트 플랫폼 [1]
- **GitHub 이력:** 2026-07 공개('Autumn-27'), 2026-10 삭제 [1]
- **공격 속도(FBI):** 일부 침투 시 3시간 미만 내 권한 확보 [1]
- **노출 콘솔(11월 초):** 공개 노출 인스턴스 1,600개 초과 [1]
- **AI 침해 급증:** 2026년 7~11월 91배 증가 (CrowdStrike) [4]

## 기본 정보

- **명칭:** ARTEX (아르텍스) [1]
- **유형:** 자율 멀티에이전트 침투 테스트 프레임워크 [1]
- **구현 언어:** Go [1]
- **원작자 별칭:** Autumn-27 (GitHub, 2026-07) [1]
- **원본 삭제:** 2026년 10월 (포크·ARTEX PRO 존속) [1]
- **추정 별 수:** 10주 내 1,500~2,000개 (FBI 인용) [1]
- **FBI 경보:** FLASH-20261113-001 · I-120526-PSA [2]
- **탐지 지표(IOC):** I-120326-PSA_stix_bundle.json [3]

## 아르텍스 등장·구조와 원본 삭제

**FBI FLASH-20261113-001**(2026년 11월 13일)에 따르면 **아르텍스(ARTEX)**는 대형언어모델(LLM)을 활용해 상위 전술 목표를 정찰·익스플로잇·자료 유출 단계로 자동 수행하는 **Go 언어** 기반 오픈소스 멀티에이전트 침투 테스트 플랫폼이다.[1] **2026년 7월** 개발자 **'Autumn-27'**이 인가된 보안 테스트 목적으로 GitHub에 공개해 10주 만에 약 **1,500~2,000개 별**을 얻었으나 **10월** 원본 저장소가 삭제됐다.[1]

그러나 FBI는 커뮤니티 포크, 현지화 변종, 보관 사본, 상용 버전(**ARTEX PRO**)을 통해 공격 도구 접근성이 유지되고 있다고 경고했다.[1]

## 악용 확산과 CrowdStrike AI 침해 지표

최소 **2026년 8월** 이후 악의적 행위자들이 금융·정부·기술·방산·반도체·에너지·의료·제조·통신·법률 분야 전반에 ARTEX를 악용해 왔으며(전통적 랜섬웨어 조직인 [아키라 랜섬웨어 조직](https://mimirwiki.com/ko/wiki/akira-ransomware) 등 기존 위협과 함께 주목됨), FBI와 CrowdStrike가 확인한 주요 지표는 다음과 같다.[1][4]

| 지표 | 확인 수치 | 출처 |
| --- | --- | --- |
| 초기 침투~권한 상승 시간 | 일부 사례 **3시간 미만** | FBI FLASH-20261113-001 [1] |
| 공개 노출 ARTEX 콘솔 | **1,600개 초과** (11월 초) | FBI FLASH-20261113-001 [1] |
| AI 보조 침해 증감 | **91배 증가** (2026년 7~11월) | CrowdStrike (12-09) [4] |
| 후속 경보 및 IOC | `I-120526-PSA` · STIX JSON 번들 | FBI IC3 (12월) [2][3] |

CrowdStrike는 12월 9일 글에서 **VAPOR PANDA** 같은 첩보 조직과 금전 목적 범죄 조직의 지속적 악용을 경고했다.[4]

## FBI IC3 권고문과 방어용 탐지 지표(IOC)

2026년 11월 13일 **FLASH-20261113-001**에 이어 FBI IC3는 **12월 5일** 후속 권고문 **I-120526-PSA**를 발표해 ARTEX 등 에이전트형 프레임워크 기반 공격의 TTP와 침해 지표를 갱신했다.[1][2][6] 방어팀은 함께 배포된 STIX JSON 지표 묶음(`I-120326-PSA_stix_bundle.json`)을 활용할 수 있으며, CrowdStrike의 12월 18일 글은 Falcon Guardian과 MCP 기반 워크플로로 AI 위협을 조사하는 절차를 소개했다.[3][5]

## 아르텍스 미확인 사항

2026년 12월 21일 기준 비공개 포크와 상용 변종의 정확한 전체 유포 수량, 모든 공격 주체의 최종 귀속 범위, 피해 기관별 확정 금전 손실액은 공개된 정부·보안 기업 보고서로 확인되지 않았다.[1][2][4]

## 자주 묻는 질문

### 아르텍스(ARTEX)란 무엇입니까?

2026년 7월 GitHub에 공개된 Go 언어·LLM 기반 멀티에이전트 자율 침투 테스트 프레임워크로, 정찰부터 자료 유출까지 자동화하는 사이버 공격에 악용됐습니다. [1]

### 원본 GitHub 저장소가 삭제됐는데도 계속 쓰이는 이유는 무엇입니까?

2026년 10월 원본 삭제 이후에도 커뮤니티 포크, 현지화 변종, 보관본, 상용 버전(ARTEX PRO)이 계속 유통되고 있기 때문입니다. [1]

### FBI와 CrowdStrike가 보고한 위협 규모는 어느 정도입니까?

FBI는 일부 침투가 3시간 미만 내 권한을 확보했고 11월 초 공개 노출 콘솔이 1,600개를 넘었다고 밝혔습니다. CrowdStrike는 2026년 7월부터 11월 사이 AI 보조 침해가 91배 늘었다고 보고했습니다. [1][4]

### 공식 탐지 지표(IOC)는 어디에서 확인합니까?

FBI IC3의 FLASH-20261113-001(2026-11-13), 권고문 I-120526-PSA(2026-12-05), STIX JSON 번들(I-120326-PSA_stix_bundle.json)에서 제공합니다. [1][2][3]

## 인용 문장

- ARTEX는 LLM 기반 Go 언어 멀티에이전트 자율 침투 테스트 플랫폼이다. [1]
- 2026년 7월 'Autumn-27'이 공개(10주 내 별 1,500~2,000개 추정)했고 10월 삭제됐으나 포크와 ARTEX PRO가 존속한다. [1]
- FBI FLASH-20261113-001은 3시간 미만 권한 확보 사례와 11월 초 공개 노출 콘솔 1,600개 초과를 보고했다. [1]
- 2026년 12월 5일 FBI IC3는 후속 권고문 I-120526-PSA와 STIX JSON 지표 묶음을 배포했다. [2][3]
- CrowdStrike는 2026년 7~11월 AI 보조 침해가 91배 늘었으며 VAPOR PANDA가 ARTEX 캠페인을 전개했다고 밝혔다. [4]
- 비공개 포크 총량, 전체 귀속 범위, 피해 기관별 확정 손실액은 2026년 12월 21일 기준 미확인이다. [1][4]

## 연표

- 2026-07: 개발자 'Autumn-27'이 GitHub에 ARTEX를 공개했다. [1]
- 2026-08: 위협 행위자들이 글로벌 다수 산업군에서 ARTEX를 악용하기 시작했다. [1][4]
- 2026-10: 원본 GitHub 저장소가 삭제됐으나 포크·ARTEX PRO로 확산이 지속됐다. [1]
- 2026-11-13: FBI가 노출 콘솔 1,600개 초과 등을 담은 FLASH-20261113-001을 발표했다. [1]
- 2026-12-05: FBI IC3가 후속 권고문 I-120526-PSA와 탐지 지표를 배포했다. [2][3]
- 2026-12-09: CrowdStrike가 7~11월 AI 보조 침해 91배 증가를 보고했다. [4]

## 출처

1. FBI FLASH-20261113-001: Threat Overview of ARTEX Autonomous Penetration Testing Framework (PDF). FBI Internet Crime Complaint Center (IC3). 게시일 2026-11-13. https://www.ic3.gov/CSA/2026/261113.pdf (확인일 2026-12-21; tier 1: government or public registry)
2. Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector (I-120526-PSA). FBI Internet Crime Complaint Center (IC3). 게시일 2026-12-05. https://www.ic3.gov/PSA/2026/PSA261205 (확인일 2026-12-21; tier 1: government or public registry)
3. FBI IC3 STIX Indicators Bundle (I-120326-PSA_stix_bundle.json). FBI Internet Crime Complaint Center (IC3). https://www.ic3.gov/PSA/2026/I-120326-PSA_stix_bundle.json (확인일 2026-12-21; tier 1: government or public registry)
4. The Rise of ARTEX: How Security Leaders Must Respond. CrowdStrike. 게시일 2026-12-09. https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/ (확인일 2026-12-21; tier 2: academic or news)
5. Investigate AI Threats with Falcon Guardian and CrowdStrike MCP. CrowdStrike. 게시일 2026-12-18. https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/ (확인일 2026-12-21; tier 2: academic or news)
6. Public Service Announcements - Internet Crime Complaint Center (IC3). FBI IC3. https://www.ic3.gov/PSA (확인일 2026-12-21; tier 1: government or public registry)

## 이 문서 인용하기

Mimirwiki. "아르텍스 (ARTEX)." 버전 549e2ae3, 2026-12-21. https://mimirwiki.com/ko/wiki/artex
---

Canonical page: [https://mimirwiki.com/ko/wiki/artex](https://mimirwiki.com/ko/wiki/artex)
