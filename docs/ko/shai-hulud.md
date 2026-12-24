---
title: "샤이훌루드 (Shai-Hulud 공급망 웜)"
subtitle: "npm·GitHub·클라우드 자격증명을 노리고 자동 전파되는 소프트웨어 공급망 웜 계열"
canonical_url: https://mimirwiki.com/ko/wiki/shai-hulud
language: ko
page_class: entity
revision_sha256: c69036b5d299b643f67ebbee88735621d33296d026e47d075d51b01666680814
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/shai-hulud.md
  txt: https://mimirwiki.com/ko/wiki/shai-hulud.txt
  json: https://mimirwiki.com/ko/wiki/shai-hulud.json
  jsonld: https://mimirwiki.com/ko/wiki/shai-hulud.jsonld
translations:
  en: https://mimirwiki.com/wiki/shai-hulud
  ja: https://mimirwiki.com/ja/wiki/shai-hulud
  zh: https://mimirwiki.com/zh/wiki/shai-hulud
  es: https://mimirwiki.com/es/wiki/shai-hulud
  de: https://mimirwiki.com/de/wiki/shai-hulud
  fr: https://mimirwiki.com/fr/wiki/shai-hulud
  pt: https://mimirwiki.com/pt/wiki/shai-hulud
  ru: https://mimirwiki.com/ru/wiki/shai-hulud
  it: https://mimirwiki.com/it/wiki/shai-hulud
  hi: https://mimirwiki.com/hi/wiki/shai-hulud
  ar: https://mimirwiki.com/ar/wiki/shai-hulud
---

> Canonical page: [https://mimirwiki.com/ko/wiki/shai-hulud](https://mimirwiki.com/ko/wiki/shai-hulud)

# 샤이훌루드 (Shai-Hulud 공급망 웜)

> 샤이훌루드는 2025년 9월 등장한 자기복제 공급망 웜 계열로, 개발자·빌드 환경의 자격증명을 탈취해 다른 npm 패키지를 자동 오염시킨다. 이후 Shai-Hulud 2.0, Mini Shai-Hulud, 2026년 8월 ChainDrop 변종이 보고됐다. 전체 배후는 확인되지 않았으며, 보안 기관은 설치 스크립트 차단, 토큰 교체, 단기 인증 전환을 권고한다.

샤이훌루드(Shai-Hulud)는 2025년 9월 npm 패키지 생태계에서 처음 보고된 자기복제형 소프트웨어 공급망 웜(worm) 계열이다. 개별 오타 스쿼팅(유사 이름 사칭)에 그치지 않고, 감염된 개발자 단말이나 빌드(CI/CD) 환경에서 npm·GitHub·클라우드 자격증명을 수집한 뒤 탈취한 발행 권한으로 하위 패키지에 악성 코드를 자동 재배포하는 특징을 보인다. 2025년 말부터 2026년 8월까지 Shai-Hulud 2.0, npm과 PyPI를 동시 겨냥한 Mini Shai-Hulud, 2026년 8월 ChainDrop 등 여러 파동이 보고됐다. 전체 캠페인의 최종 배후는 확인되지 않았으며, 팔로알토 네트웍스 Unit 42만 2026년 5월 Mini Shai-Hulud 파동을 TeamPCP에 귀속하면서 모방 활동으로 인해 귀속이 어려워졌다고 밝혔다.

**다른 이름:** Shai-Hulud, Shai-Hulud 2.0, Mini Shai-Hulud, ChainDrop

## 핵심 정보

- **최초 확인 파동:** 2025년 9월 15일 (24시간 내 npm 180개 이상) [2]
- **ChainDrop 피해 규모:** 개별 패키지 400개 이상(Veracode·Unit 42) / 버전 1,300개 이상(CSA) (기준 2026-08-06) [1]
- **영향 생태계:** npm 전체, PyPI(2026년 5월 Mini Shai-Hulud) [3]
- **배후 확인 여부:** 전체 미확인 (2026년 5월 파동만 Unit 42가 TeamPCP 귀속) (기준 2026-07-15) [4]

## 기본 정보

- **분류:** 자기복제 소프트웨어 공급망 웜 계열 [1]
- **최초 보고일:** 2025-09-15 (npm) [2]
- **주요 명칭:** Shai-Hulud, Shai-Hulud 2.0, Shai-Hulud: The Third Coming, Mini Shai-Hulud, ChainDrop [1]
- **대상 저장소:** npm (주 대상), PyPI (2026년 5월 파동) [3]
- **실행 시점:** 패키지 설치 생명주기 스크립트 (postinstall / preinstall) [2]
- **주요 표적:** npm·GitHub 토큰, 클라우드·CI/CD 자격증명, 개발 도구 훅 [6]
- **배후 귀속:** 전반 미확인 (모방 활동 보고) [4]
- **주요 보고 기관:** 싱가포르 CSA, AWS 보안, Microsoft, Unit 42, Veracode [1]

## 샤이훌루드 변종별 시기와 출처별 분류

보안 권고문과 분석 보고서는 2025년 9월부터 2026년 8월까지 여러 파동을 시기·이름·집계 기준(개별 패키지 수 vs 배포 버전 수)으로 구분한다.[1][3][4]

| 캠페인·명칭 | 보고 시기 | 출처별 피해 규모 | 출처의 계열 표현 |
| --- | --- | --- | --- |
| Shai-Hulud (초기) | 2025년 9월 15일 | 24시간 내 npm 180개 이상 (AWS) | 초기 자기복제 웜(9월 8일 별도 Chalk/Debug 18개 침해 직후) |
| Shai-Hulud 2.0 | 2025년 11월 24일~12월 1일 | Zapier·PostHog·Postman 관련 유지관리자 등 수백 개 (Microsoft) | `preinstall`·Bun 기반 페이로드를 도입한 2차 파동 |
| Shai-Hulud: The Third Coming | 2026년 4월 22일 시작 | Unit 42 요약에 개별 수치 미기재 | Shai-Hulud 문구를 사용한 4월 캠페인 |
| Mini Shai-Hulud | 2026년 4월 29일·5월 11일 | npm 170개 이상 + PyPI 2개, 악성 버전 404개 (Microsoft) | npm·PyPI를 동시 겨냥한 재확산 파동 |
| ChainDrop | 2026년 8월 초 (8월 6일 권고) | 개별 400개 이상(Veracode·Unit 42) / 1,300개 이상 버전·월 20억 다운로드(싱가포르 CSA), `keyv`·`cacheable`·`flat-cache` 등 | CSA: "Shai-Hulud 멀웨어 계열의 자기복제 변종" / Veracode(Microsoft 인용): "Mini Shai-Hulud 변종" |

초기 Shai-Hulud, Shai-Hulud 2.0, ChainDrop의 최종 배후는 확인한 권고문 어디에서도 확정되지 않았다.[1][2][3] 팔로알토 네트웍스 Unit 42만 2026년 5월 Mini Shai-Hulud 두 개 파동을 `TeamPCP`에 귀속하면서도, 모방 활동 때문에 향후 귀속 판단이 더 어려워졌다고 덧붙였다.[4]

## 샤이훌루드 개념적 동작 방식과 변화

공급망 웜은 단발성 사칭 패키지와 달리 정상적인 패키지 설치 과정과 신뢰받는 유지관리자 권한을 악용한다.[2][5]

- **설치 단계 자동 실행:** 2025년 9월 초기 파동은 `postinstall` 스크립트를 썼지만, 이후 Shai-Hulud 2.0·Mini Shai-Hulud·ChainDrop은 `preinstall` 생명주기 스크립트나 선택 의존성을 활용해 테스트·검토 전에 설치 도중 실행되도록 바뀌었다.[2][3][6]
- **자격증명 수집:** 개발자 PC나 CI/CD 빌드 서버에서 실행되면 파일, 클라우드 메타데이터, 또는(Unit 42 기준 ChainDrop의 경우) 실행 중인 빌드 메모리에서 npm 발행 토큰, GitHub 토큰, 클라우드 키, Kubernetes·Vault 비밀정보, SSH 키 등을 찾는다.[3][5][6]
- **자기복제와 지속성:** 탈취한 토큰으로 정상 기능을 유지한 채 패치 버전을 올려 하위 패키지에 자동 재배포하며, 일부 변종은 VS Code나 Claude Code 설정 훅에 지속성 장치를 남기거나 외부 반출용 GitHub 저장소(커밋 작성자 사칭이나 Shai-Hulud 관련 설명 포함)를 생성했다.[1][3][5][6] ChainDrop은 이더리움 스마트 컨트랙트를 통해 명령·제어(C2) 주소를 동적으로 조회하는 방식이 보고됐다.[1][5][6]

Veracode는 ChainDrop의 여러 파동에서 정상 출처 증명(provenance/SLSA) 서명이 함께 확인됐다고 지적하며, 탈취된 정식 유지관리자 권한으로 발행된 경우 서명 검사만으로는 탐지가 어렵다고 경고했다.[5]

## 샤이훌루드 방어 권고와 침해 대응 조치

싱가포르 사이버보안청(CSA), AWS, Microsoft, Unit 42, Veracode는 단순 취약점 스캔보다 다층적 실행 통제와 자격증명 보호를 우선 권고한다.[1][2][3][4][5][6]

- **설치 실행 통제와 의존성 관리:** 가능한 환경에서 설치 생명주기 스크립트를 비활성화(`--ignore-scripts`)하고, 잠금파일로 검증된 버전이나 커밋 SHA를 고정하며, 새 배포 버전 도입 전 대기 기간(cooldown)을 둔다.[6] 아울러 소프트웨어 자재명세서(SBOM)뿐 아니라 빌드 도구 목록(PBOM)을 관리하고, 저장소·CI/CD 전반에 패키지 방화벽과 소프트웨어 구성 분석(SCA)을 적용한다.[5][6]
- **자격증명 강화:** 장기 유효 토큰 대신 단기 OpenID Connect(OIDC) 인증과 npm 신뢰 발행(trusted publishing)을 사용하고, CI/CD 권한을 최소 범위로 줄이며, TOTP 단독보다 피싱 방지 다중 인증(WebAuthn)과 커밋 서명 검증을 적용한다.[2][3][6]
- **노출 시 격리·교체:** 감염 패키지가 설치된 개발 단말과 빌드 러너는 침해 가능 상태로 보고 격리한 뒤 깨끗한 환경에서 재구축한다.[1][3] 연결 가능한 npm·GitHub 토큰, 클라우드·SSH·Kubernetes·Vault 비밀정보를 즉시 폐기·교체하고, 비인가 GitHub Actions 워크플로나 Shai-Hulud 문구가 포함된 저장소, 개발 도구 설정 변경 여부를 점검한다.[1][2][3][5]
- **네트워크·런타임 감시:** CI/CD 서버의 외부 통신(egress)을 제한하고 일회성(ephemeral) 빌드 환경을 사용하며, 단말·컨테이너·런타임 원격 측정 정보를 연결해 비정상 스크립트 실행과 비밀정보 접근을 감시한다.[3][6]

## 샤이훌루드 미확인 사항과 출처 간 차이

2026년 12월 23일 기준 공개 권고문에서 확인되지 않은 사항이 남아 있다.[1][4] 첫째, 2025년 9월 초기 샤이훌루드, 2.0, 2026년 8월 ChainDrop의 배후를 확정하는 사법 기소나 다기관 공식 귀속은 없으며, Unit 42도 모방 활동으로 인해 귀속이 흐려졌다고 밝혔다.[1][4] 둘째, 전 세계 피해 조직의 총 금전 손실액은 공개 권고문에 집계돼 있지 않다.[1][5]

셋째, ChainDrop의 경우 고유 패키지 수(Veracode·Unit 42: 400개 이상)와 배포 버전 수(싱가포르 CSA: 1,300개 이상 버전) 기준 차이로 수치가 다르게 인용되며, npm·PyPI 레지스트리 차원의 완전 자동 차단 체계 도입 일정도 확인되지 않았다.[1][5][6]

## 자주 묻는 질문

### ChainDrop은 샤이훌루드와 같은 계열인가요?

공식 권고문 표현상 같은 계열로 분류됩니다. 싱가포르 CSA는 ChainDrop을 'Shai-Hulud 멀웨어 계열의 자기복제 변종'으로, Veracode는 Microsoft 위협 인텔리전스를 인용해 'Mini Shai-Hulud 변종'으로 적었습니다. [1][5]

### 샤이훌루드와 ChainDrop의 배후는 확인됐나요?

초기 샤이훌루드, 2.0, ChainDrop의 전체 배후는 확인한 공개 자료에서 확정되지 않았습니다. 다만 Unit 42는 2026년 5월 Mini Shai-Hulud 두 파동을 TeamPCP에 귀속하면서 모방 활동으로 향후 귀속이 어렵다고 밝혔습니다. [1][4]

### 패키지에 SLSA·출처 증명 서명이 있으면 안전한가요?

보장되지 않습니다. Veracode는 정식 유지관리자 권한 탈취로 발행된 ChainDrop 여러 파동에서 유효한 출처 증명 서명이 함께 존재했다고 지적했습니다. [5]

### 가장 먼저 권고되는 방어 조치는 무엇인가요?

설치 스크립트 비활성화(`--ignore-scripts`), 의존성 고정과 신규 버전 대기 기간 설정, 단기 OIDC·npm 신뢰 발행 및 WebAuthn 기반 2단계 인증 도입, 침해 의심 빌드 환경 격리·재구축, 노출 가능 토큰·클라우드 키의 즉시 교체입니다. [1][2][3][6]

## 인용 문장

- 초기 샤이훌루드 웜은 2025년 9월 15일 등장해 AWS 보안 블로그 기준으로 24시간 내 180개 이상의 npm 패키지를 감염시켰다. [2]
- Microsoft는 Shai-Hulud 2.0(2025-11-24~12-01)과 npm 170개 이상·PyPI 2개(버전 404개)에 걸친 2026년 5월 11일 Mini Shai-Hulud 재확산을 기록했다. [3]
- 싱가포르 CSA는 2026년 8월 ChainDrop을 Shai-Hulud 계열 변종(버전 1,300개 이상·월 20억 다운로드)으로, Veracode·Unit 42는 개별 패키지 400개 이상으로 보고했다. [1][5][6]
- 샤이훌루드와 ChainDrop 전체 배후는 미확인이며, Unit 42만 2026년 5월 Mini Shai-Hulud 파동을 TeamPCP에 귀속했다. [4]
- Veracode는 ChainDrop 여러 파동이 유효한 출처 증명(SLSA) 서명을 지녀 서명 확인만으로는 차단이 어려웠다고 보고했다. [5]
- 보안 기관들은 `--ignore-scripts`, 노출 자격증명 교체, 단기 OIDC·WebAuthn 2FA, 일회성 CI/CD 러너, SBOM·PBOM 관리를 권고한다. [1][2][3][6]

## 연표

- 2025-09-08: 별도의 Chalk/Debug 유지관리자 계정 침해로 npm 패키지 18개가 오염됐다(샤이훌루드 1주 전). [2]
- 2025-09-15: 초기 샤이훌루드 자기복제 npm 웜이 24시간 내 180개 이상 패키지를 침해했다. [2]
- 2025-11-24: preinstall 훅과 Bun 페이로드를 사용한 Shai-Hulud 2.0이 관측됐다(12월 1일까지). [3]
- 2026-04-22: Unit 42가 'Shai-Hulud: The Third Coming' 캠페인을, 4월 29일 Mini Shai-Hulud를 관측했다. [4]
- 2026-05-11: Microsoft가 npm과 PyPI를 동시에 겨냥한 Mini Shai-Hulud 재확산(404개 버전)을 기록했다. [3]
- 2026-08-06: 싱가포르 CSA가 keyv 등을 겨냥한 ChainDrop 변종 보안 권고(AD-2026-009)를 발령했다. [1]

## 출처

1. Ongoing npm Supply Chain Attack Affecting Keyv and Related Packages ("Shai-Hulud" Worm). Cyber Security Agency of Singapore (CSA). 게시일 2026-08-06. https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-009/ (확인일 2026-12-23; tier 1: government or public registry)
2. Defending against supply chain attacks like Chalk/Debug and the Shai-Hulud worm. AWS Security Blog. 게시일 2025-10-02. https://aws.amazon.com/blogs/security/defending-against-supply-chain-attacks-like-chalk-debug-and-the-shai-hulud-worm/ (확인일 2026-12-23; tier 2: academic or news)
3. Shai-Hulud 2.0: Guidance for detecting, investigating, and defending against the supply chain attack. Microsoft Security Blog. 게시일 2025-12-09. https://www.microsoft.com/en-us/security/blog/2025/12/09/shai-hulud-2-0-guidance-for-detecting-investigating-and-defending-against-the-supply-chain-attack/ (확인일 2026-12-23; tier 2: academic or news)
4. The npm Threat Landscape: Attack Surface and Mitigations (Updated July 15). Palo Alto Networks Unit 42. 게시일 2026-07-15. https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/ (확인일 2026-12-23; tier 2: academic or news)
5. What To Do About ChainDrop and Software Supply Chain Security. Veracode Threat Research. 게시일 2026-08-07. https://www.veracode.com/blog/chaindrop-npm-supply-chain-worm/ (확인일 2026-12-23; tier 2: academic or news)
6. Connecting the Dots: Securing the Overlooked Corners of the Software Development Lifecycle (SDLC) Supply Chain. Palo Alto Networks Unit 42. 게시일 2026-08-21. https://unit42.paloaltonetworks.com/sdlc-supply-chain/ (확인일 2026-12-23; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "샤이훌루드 (Shai-Hulud 공급망 웜)." 버전 c69036b5, 2026-12-23. https://mimirwiki.com/ko/wiki/shai-hulud
---

Canonical page: [https://mimirwiki.com/ko/wiki/shai-hulud](https://mimirwiki.com/ko/wiki/shai-hulud)
