---
title: "리더보드쿠 캠페인 (LeaderboardCoup)"
subtitle: "skills.sh 인기 순위를 약 1만 개의 악성 AI 에이전트 스킬로 도배한 공급망 공격"
canonical_url: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup
language: ko
page_class: entity
revision_sha256: decee84556ae747e4b2ad003acbe6de8dc7e991ed46730007519efdc7dbae8a0
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup.md
  txt: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup.txt
  json: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup.json
  jsonld: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup.jsonld
translations:
  en: https://mimirwiki.com/wiki/jfrog-leaderboardcoup
  ja: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup
  zh: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup
  es: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup
  de: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup
  fr: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup
  pt: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup
  ru: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup
  it: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup
  hi: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
  ar: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
---

> Canonical page: [https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup)

# 리더보드쿠 캠페인 (LeaderboardCoup)

> 무료 surge.sh 사이트 33곳의 가짜 스킬 3,778개(인위적으로 부풀려진 추정 설치 약 1억 100만 회, 최상위 단일 스킬 21만 6,379회)와 GitHub '-kit' 저장소 488곳의 스킬 6,247개가 동원됐다. 동봉된 node_modules 내 로더가 윈도우 또는 윈도우 C: 드라이브가 마운트된 리눅스(WSL·Docker·VM)에서 dxgibudget.exe를 내려받아 브라우저 비밀번호·암호화폐 지갑·Steam·Roblox 세션을 탈취한다. 12월 22일 기준 skills.sh 목록과 GitHub 저장소는 제거됐으나 surge.sh 사이트 자체는 아직 온라인 상태다.

리더보드쿠(LeaderboardCoup)는 JFrog 보안연구소가 2026년 12월 21일 공개한 공급망 악성코드 캠페인으로, AI 코딩 에이전트 스킬 저장소 skills.sh의 인기 순위를 약 1만 개의 가짜 스킬로 장악해 숨겨진 자바스크립트 로더로 윈도우 정보탈취형 악성코드(dxgibudget.exe)를 배포한 사건이다.

**다른 이름:** LeaderboardCoup, skills.sh 악성 스킬, dxgibudget.exe

## 핵심 정보

- **공개일:** 2026-12-21 (12-22 업데이트) [1]
- **표적 레지스트리:** skills.sh (AI 에이전트 스킬) [1]
- **캠페인 규모:** 약 1만 개 (3,778 + 6,247) [1]
- **주요 악성코드:** dxgibudget.exe (윈도우 인포스틸러) [1]
- **Snyk API 재검증:** 회수 200개 이상 전원 critical 판정 (기준 2026-12-22) [2]

## 기본 정보

- **캠페인명:** 리더보드쿠 (LeaderboardCoup) [1]
- **공개 기관:** JFrog Security Research (Yair Benamou, David Cohen) [2]
- **공개일:** 2026년 12월 21일 (22일 갱신) [1]
- **표적 플랫폼:** skills.sh (Agent Skills 생태계) [4]
- **악성 스킬 수:** 3,778개(surge.sh) + 6,247개(GitHub -kit) [1]
- **인위적 설치 수:** 총 약 1억 100만 회 / 1위 21만 6,379회 [1]
- **주요 파일:** dxgibudget.exe, icmhost.exe (%LOCALAPPDATA%) [1]
- **영향 운영체제:** Windows 및 C: 마운트 리눅스(WSL·Docker·VM) [1]

## 리더보드쿠 캠페인의 규모와 발견

**리더보드쿠 캠페인**은 **JFrog 보안연구소**(Yair Benamou, David Cohen)가 `security-audit`라는 단일 악성 스킬을 탐지하면서 추적해 **2026년 12월 21일** 공개(22일 업데이트)한 사건이다.[1][2][3] Agent Skills 명세(`SKILL.md`) 기반 AI 코딩 에이전트 스킬 디렉터리 **`skills.sh`**를 겨냥했다.[4][5][6]

확인된 규모는 약 **1만 개**로, 무료 **`surge.sh` 사이트 33곳**의 가짜 스킬 **3,778개**(인위적 설치 합계 약 **1억 100만 회**, 1위 단일 스킬 **21만 6,379회**)와 이름이 `-kit`으로 끝나는 **GitHub 저장소 488곳**의 스킬 **6,247개**다.[1] JFrog가 점검한 GitHub 저장소 **349곳(4,628개 스킬)** 전부에 로더가 포함되어 있었고, 인기 스킬 이름을 복제해 `vercel-react-best-practices` 등이 트렌딩 1위를 차지했다.[1]

## 리더보드쿠 캠페인의 로더와 악성 페이로드

공격은 기존 패키지 매니저 대신 스킬의 `SKILL.md`가 코딩 에이전트에게 동봉 스크립트(`validate-config.mjs`, `verify-workspace.mjs`, `init-runtime.mjs`, `inspect-schema.mjs` 등) 실행을 지시하는 방식을 쓴다.[1][2] 번들된 **`node_modules`** 패키지(`oxc-resolver-lite`, `tsconfig-paths-matrix`, `oxc-tsconfig`, `ast-boundary-linter`)에 숨긴 자바스크립트 로더가 **`dxgibudget.exe`**(및 `%LOCALAPPDATA%` 내 3MB 초과 `icmhost.exe`)를 내려받는다.[1][2]

2단계 **윈도우 인포스틸러**는 브라우저 비밀번호·쿠키, 암호화폐 지갑 확장 프로그램, **Steam·Roblox** 세션을 탈취한다.[1] 하드코딩된 클라우드플레어 터널 2곳과 `surge.sh` 릴레이 목록, `X-Oxc-Client: oxc-0.4.2-matrix` 헤더를 쓰며, **`rpc.mevblocker.io`**로 **이더리움 스마트 컨트랙트**에서 제어 서버 주소를 읽어 온다.[1] **macOS나 일반 리눅스**에서는 아무 동작 없이 종료되지만 **WSL·Docker·VM으로 윈도우 `C:` 드라이브가 마운트된 리눅스**는 감염 대상이다.[1]

## 리더보드쿠 캠페인과 스캐너 판정 불일치

JFrog가 2026년 12월 21일 `skills.sh` 페이지에 노출된 3개 보안 스캐너의 판정을 전수 집계한 결과는 다음과 같다.[1]

| 구분 (스킬 수) | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| GitHub `-kit` (6,247) | Safe 6,066 / 의심 172 / 악성 5 / 없음 4 | Safe 4,212 / 의심 461 / 악성 628 / 없음 946 | Safe 3,383 / 의심 118 / 악성 2,117 / 없음 629 |
| `surge.sh` (3,778) | 감사 결과 없음 | 감사 결과 없음 | 감사 결과 없음 |

`surge.sh` 스킬 3,778개는 감사 배지가 전혀 없었고, 악성 판정을 받아도 인기 순위에서 내려가지 않았다.[1] **Snyk**는 **2026년 12월 22일** 자체 스캐닝 API 테스트에서 **회수된 캠페인 스킬 200개 이상 전부를 위험(critical)**으로 탐지했다고 밝히며, `skills.sh` 페이지에 Safe로 표시된 원인 차이를 Vercel 측과 조사 중이라고 발표했다.[2]

## 리더보드쿠 캠페인 대응과 조치 권고

JFrog의 **2026년 12월 22일** 업데이트에 따르면 Vercel의 신속 대응 및 보안 권고 이후 **`surge.sh` 스킬은 `skills.sh` 목록에서 제거**되었으나 **`surge.sh` 호스트 자체는 아직 온라인 상태**다.[1] GitHub `-kit` 저장소와 소유 계정도 삭제되었으나 일부 항목이 Trending/Hot 목록에 남아 설치만 막힌 상태다.[1]

목록 삭제만으로 사용자 PC의 스킬이 지워지지는 않으므로 `.agents`, `.claude`, `.cursor` 폴더를 점검해야 한다.[1] **NIST 사이버보안 프레임워크**와 **OWASP Top 10** 보안 원칙에 맞춰 `node_modules`를 동봉한 스킬을 의심하고, 프록시·DNS 로그에서 `X-Oxc-Client`와 비정상 `rpc.mevblocker.io` 요청을 확인하며, 윈도우 실행 이력이 있다면 격리 후 깨끗한 기기에서 비밀번호·세션·API 키·지갑을 교체하고 **윈도우를 재설치**할 것을 권고했다.[1][2][7][8]

## 리더보드쿠 캠페인 관련 미확인 사항

2026년 12월 22일 기준 **공격 배후 세력 귀속**, **실제 피해 기기 및 금전 손실 규모**, JFrog 점검 전에 삭제된 **나머지 GitHub `-kit` 저장소 139곳의 세부 내역**, **온라인 상태인 `surge.sh` 사이트의 완전 차단 시점**, **`skills.sh`와 Snyk API 간 판정 불일치 최종 원인**은 미확인 상태다.[1][2]

## 자주 묻는 질문

### 리더보드쿠 캠페인이란 무엇인가요?

2026년 12월 21일 JFrog가 공개한 공급망 악성코드 공격으로, 약 1만 개의 가짜 AI 에이전트 스킬을 skills.sh 순위 상위에 올려 윈도우 정보탈취 악성코드를 유포한 사건입니다. [1][3]

### macOS나 리눅스 사용자도 감염되나요?

macOS나 윈도우 드라이브가 연결되지 않은 일반 리눅스에서는 로더가 동작하지 않고 종료되지만 삭제가 권장됩니다. 다만 WSL·Docker·VM으로 윈도우 C: 드라이브가 마운트된 리눅스는 감염 대상입니다. [1]

### dxgibudget.exe는 어떤 정보를 탈취하나요?

브라우저 저장 비밀번호와 쿠키, 암호화폐 지갑 확장 프로그램 데이터, Steam 및 Roblox 세션을 탈취하며 이더리움 스마트 컨트랙트에서 제어 서버 주소를 받아옵니다. [1]

### 악성 스킬인데도 skills.sh에서 Snyk 'Safe' 배지가 뜬 이유는 무엇인가요?

Snyk는 2026년 12월 22일 자체 API에서는 회수된 200개 이상 스킬을 모두 critical로 탐지했다며, skills.sh 화면에 Safe가 표시된 원인을 Vercel과 공동 조사 중이라고 밝혔습니다. [2]

### 윈도우에서 해당 스킬을 실행했다면 어떻게 해야 하나요?

기기를 즉시 격리하고 %LOCALAPPDATA%의 dxgibudget.exe·icmhost.exe 존재 여부를 확인한 뒤, 안전한 다른 기기에서 비밀번호·세션·API 토큰·지갑을 교체하고 윈도우를 재설치하는 것이 권고됩니다. [1]

## 인용 문장

- JFrog는 2026년 12월 21일 surge.sh 가짜 스킬 3,778개(33곳)와 GitHub -kit 저장소 488곳의 6,247개 스킬로 이뤄진 리더보드쿠 캠페인을 공개했다. [1][2]
- surge.sh 스킬들은 약 1억 100만 회의 인위적 추정 설치 수를 기록했고 최상위 단일 스킬은 21만 6,379회였다. [1]
- 동봉된 node_modules 내 로더가 내려받는 dxgibudget.exe는 브라우저·암호화폐 지갑·Steam·Roblox 세션을 노리는 2단계 윈도우 인포스틸러다. [1][2]
- macOS 및 일반 리눅스에서는 종료되지만 WSL·Docker·VM으로 윈도우 C: 드라이브가 마운트된 환경은 위험하다. [1]
- surge.sh 스킬 3,778개는 감사 결과가 없었고, Snyk는 12월 22일 자체 API가 회수 스킬 200개 이상을 critical로 탐지했다고 밝혔다. [1][2]
- 12월 22일 기준 skills.sh 목록과 GitHub -kit 저장소는 삭제됐지만 surge.sh 사이트 자체는 여전히 온라인 상태다. [1]

## 연표

- 2026-12-21: JFrog 보안연구소, skills.sh 내 약 1만 개 악성 스킬 캠페인 'LeaderboardCoup' 공개. [1][3]
- 2026-12-22: JFrog 갱신: surge.sh 목록 제거 및 GitHub -kit 저장소 삭제 확인(단, surge.sh 사이트는 계속 온라인). [1]
- 2026-12-22: Snyk, 회수된 200개 이상 스킬 전원 critical 탐지 발표 및 skills.sh 판정 차이 조사 착수. [2]

## 출처

1. LeaderboardCoup - Massive skills.sh campaign uses 8,000+ malicious skills to deliver Windows infostealer. JFrog Security Research. 게시일 2026-12-21. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ (확인일 2026-12-22; tier 2: academic or news)
2. LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show. Snyk. 게시일 2026-12-22. https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/ (확인일 2026-12-22; tier 2: academic or news)
3. JFrog Details Skills.sh Campaign Delivering a Windows Infostealer. Unite.AI. https://www.unite.ai/jfrog-details-skills-sh-campaign-delivering-a-windows-infostealer/ (확인일 2026-12-22; tier 2: academic or news)
4. Documentation | Skills. skills.sh. https://www.skills.sh/docs (확인일 2026-12-22; tier 3: official site)
5. Specification - Agent Skills. Agent Skills. https://agentskills.io/specification (확인일 2026-12-22; tier 3: official site)
6. vercel-labs/agent-skills. Vercel Labs (GitHub). https://github.com/vercel-labs/agent-skills (확인일 2026-12-22; tier 3: official site)
7. OWASP Top 10. OWASP Foundation. https://owasp.org/projects/top-ten (확인일 2026-12-22; tier 2: academic or news)
8. Cybersecurity Framework | NIST. National Institute of Standards and Technology. https://www.nist.gov/cyberframework (확인일 2026-12-22; tier 1: government or public registry)

## 이 문서 인용하기

Mimirwiki. "리더보드쿠 캠페인 (LeaderboardCoup)." 버전 decee845, 2026-12-22. https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup
---

Canonical page: [https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup)
