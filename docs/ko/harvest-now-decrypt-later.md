---
title: "선수집 후복호화"
subtitle: "지금 암호화 데이터를 저장해 미래 복호화 기술로 해독하려는 장기 보안 위협 모델"
canonical_url: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later
language: ko
page_class: concept
revision_sha256: f39a673015694268bab14f444257ed810eeb1d38c54d348972d20a89df3a7bb8
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later.md
  txt: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later.txt
  json: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later.json
  jsonld: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later.jsonld
translations:
  en: https://mimirwiki.com/wiki/harvest-now-decrypt-later
  ja: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later
  zh: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later
  es: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later
  de: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later
  fr: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later
  pt: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later
  ru: https://mimirwiki.com/ru/wiki/harvest-now-decrypt-later
  it: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later
  hi: https://mimirwiki.com/hi/wiki/harvest-now-decrypt-later
  ar: https://mimirwiki.com/ar/wiki/harvest-now-decrypt-later
---

> Canonical page: [https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later](https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later)

# 선수집 후복호화

> 당장 암호를 깰 필요가 없고 트래픽 가로채기·저렴한 저장장치·시간만 있으면 되기 때문에, 건강 기록·국가 기밀·지식재산권처럼 오래 보관되는 정보는 오늘부터 위험에 노출된다. NIST IR 8547(2026년 10월)은 HNDL을 핵심 전환 사유로 제시하며 미국 연방 핵심 시스템의 양자내성암호(PQC) 전환 시한(키 확립 2030년 말, 전자서명 2031년 말)을 명시했고, 2026년 12월 확산된 클라우드플레어 해킹 루머는 사실로 확인되지 않았다.

선수집 후복호화(Harvest now, decrypt later, HNDL)는 공격자가 암호화된 데이터를 지금 수집·저장해 두었다가, 미래에 암호해독용 양자컴퓨터 같은 충분한 복호화 능력이 등장했을 때 해독하려는 장기 보안 위협 모델이다.

**다른 이름:** Harvest now, decrypt later, HNDL, SNDL, 사후 복호화

## 핵심 정보

- **동의어:** 선저장 후복호화(SNDL), 소급 복호화(retrospective decryption) [1]
- **NIST PQC 표준:** FIPS 203(ML-KEM), FIPS 204(ML-DSA), FIPS 205(SLH-DSA) [6]
- **미국 연방 전환 시한:** 키 확립 2030.12.31, 전자서명 2031.12.31, 전체 2035년 [6]
- **뉴욕주 PSC 목표:** 핵심 전력·가스·증기 설비 PQC 도입 2027년 3월 15일 [2]
- **클라우드플레어 현황:** 인간 트래픽 73% PQ 암호화, 2027년 전 제품 전환 목표, 해킹 부인 [5]

## 기본 정보

- **분류:** 장기 암호 보안 위협 모델 [1]
- **약칭·별칭:** HNDL, SNDL, 소급 복호화 [1]
- **주요 표적:** 공개키 암호로 보호되는 장기 보관 데이터 [1]
- **핵심 방어책:** 양자내성암호(PQC) 키 합의 전환 [4]
- **주요 지침:** NIST IR 8547 (2026.10), NSA 권고 (2026.12.2) [6]
- **미확인 사항:** 실용적 양자 해독 실현 시점 [1]

## 위협 모델의 작동 원리

선수집 후복호화(HNDL) 공격에는 지금 당장 양자컴퓨터가 필요하지 않다. 암호화된 통신 트래픽이나 유출 파일을 복사해 저렴한 저장소에 쌓아 두고 훗날 복호화 기술이 성숙할 시점(Q-Day)을 기다리기만 하면 된다.[1] 따라서 보안팀이 물어야 할 핵심 질문은 양자컴퓨터의 정확한 도래 시점이 아니라, 오늘 전송·보관한 데이터가 그때까지도 민감한 가치를 지니는지 여부다.[1]

NIST IR 8547은 공용 네트워크에서 비밀키를 주고받는 데 쓰이는 공개키 암호가 미래 암호해독용 양자컴퓨터의 쇼어 알고리즘(Shor's algorithm)에 취약하다고 지적한다.[6] 의료 기록, 국가 기밀, 지식재산권, 장기 인증키처럼 수십 년간 비밀을 유지해야 하는 정보는 지금부터 양자내성암호(PQC)로 전환해야 미래 유출을 막을 수 있다.[1][6]

## 전환 표준과 규제 시한

NIST는 2024년 첫 세 가지 양자내성암호 표준인 FIPS 203(키 캡슐화 ML-KEM), FIPS 204(전자서명 ML-DSA), FIPS 205(무상태 해시 기반 서명 SLH-DSA)를 확정했다.[3][6] 과거 암호 체계 전환에 통상 10~20년이 걸렸다는 점을 들어, NIST IR 8547(2026년 10월)은 즉각적인 암호 자산 목록화와 조기 도입을 촉구한다.[6]

| 기관·지침 | 시한 | 적용 범위 |
| --- | --- | --- |
| 미국 NSM-10 | 2035년 | 연방 전체 PQC 전환 목표 [6] |
| 행정명령 14412·OMB M-26-15 | 2030년 12월 31일 | 최우선 민감 시스템 키 확립 PQC 적용 [6] |
| 행정명령 14412·OMB M-26-15 | 2031년 12월 31일 | 최우선 민감 시스템 전자서명 PQC 적용 [6] |
| 뉴욕주 PSC 명령(2026.12.11) | 2027년 3월 15일 | 주요 전력·가스·증기 유틸리티 핵심 설비 목표 [2] |
| 클라우드플레어 로드맵 | 2027년 (2029년에서 단축) | 전 제품군 양자내성 적용 [4][5] |

## 2026년 12월 주요 동향과 루머 구분

2026년 12월에는 이론 연구 발표, 정부 권고, 소셜미디어 해킹 루머가 맞물리며 관심이 급증했다.[2][5][7] 실증된 사실과 과장·루머를 구분할 필요가 있다.

- **격자 암호 이론 논문(11월 30일):** 앤트로픽(Anthropic)이 Module-LWE와 Module-SIS를 다루는 수학 논문 4편(Lean 형식화 포함)을 발표했다. 클라우드플레어는 12월 1일 검토에서 이는 순수 이론 연구이며 배포된 ML-KEM·ML-DSA 보안에는 영향이 없다고 밝혔다.[5]
- **정부·규제 권고(12월 2일·11일):** NSA는 국가안보시스템 운영자와 공급업체에 PQC 전환을 즉시 가속하라고 권고했으나, CISA와 국가사이버국(ONCD)은 AI 발전이 즉각적 실전 붕괴를 뜻하지는 않는다고 밝혔다.[1][2][7] 12월 11일 뉴욕주 공공서비스위원회(PSC)는 핵심 유틸리티 기업에 NSA 권고 검토와 NIST IR 8547 기반 PQC 계획 수립을 명령했다.[2]
- **클라우드플레어 해킹 루머(12월 8~9일):** X(구 트위터)의 일부 가상자산 계정이 클라우드플레어 해킹을 주장했으나, 회사는 "정상 운영 중이며 침해 사실이 없다"고 공식 부인했다(12월 9일 주가는 7% 하락).[7]

## 현재 적용되는 방어 수단

HNDL에 대한 핵심 기술 방어는 민감 데이터가 네트워크를 통과하기 전에 기존 암호와 양자내성 알고리즘을 결합한 하이브리드 방식 등 PQC 키 합의를 TLS 연결에 배치하는 것이다.[1][4] 클라우드플레어는 2026년 12월 1일 기준 자사 인간 트래픽의 73%가 양자내성 암호화돼 있다고 밝혔으며, 12월 18일 SSL/TLS PQC 문서를 갱신했다.[4][5]

장기 보관 데이터를 다루는 기관은 NIST IR 8547과 뉴욕주 PSC 명령처럼 암호 자산 목록화, 위험 우선순위 기반 전환 계획, 즉시 교체가 어려운 설비에 대한 보완 통제부터 착수한다.[2][6] 실용적 양자 해독이 언제 현실화될지와 12월 17일 위키백과 조회수 급증의 정확한 원인은 확인되지 않았다.

## 자주 묻는 질문

### 선수집 후복호화(HNDL)는 양자내성암호(PQC)와 어떻게 다른가?

HNDL은 지금 암호화 데이터를 수집해 미래에 복호화하려는 위협 모델이고, PQC는 이 같은 미래 양자 공격을 방어하기 위해 설계된 암호 알고리즘(ML-KEM, ML-DSA 등)이다. [1][6]

### 2026년 11월 30일 앤트로픽 논문이 기존 PQC 암호를 깼나?

아니다. 클라우드플레어 보안 검토는 해당 논문이 격자 문제(Module-LWE·Module-SIS)에 관한 순수 이론 연구이며 배포된 암호 체계의 안전성에는 영향이 없다고 밝혔다. [5]

### 2026년 12월 클라우드플레어가 실제로 해킹됐나?

확인된 침해 사실은 없다. 클라우드플레어는 12월 8일 소셜미디어 루머를 부인했고, 토마스 자이퍼트 CFO도 12월 9일 콘퍼런스에서 침해되지 않았다고 재확인했다. [7]

### 양자 해독 시점이 미확정인데도 2030~2031년 시한을 두는 이유는?

과거 암호 전환에 10~20년이 걸렸고, 오늘 수집된 장기 보관 데이터는 해독 기술이 성숙한 뒤에도 민감한 상태로 남아 있을 수 있기 때문이다. [1][6]

## 인용 문장

- 선수집 후복호화(HNDL)는 선저장 후복호화(SNDL) 또는 소급 복호화로도 불리며, 암호화된 데이터를 지금 수집·저장해 미래 복호화 능력이 생겼을 때 읽으려는 위협 모델이다. [1]
- NIST IR 8547(2026년 10월)은 HNDL을 PQC 전환의 핵심 근거로 들며 FIPS 203(ML-KEM)·204(ML-DSA)·205(SLH-DSA)를 제시한다. [6]
- 미국 행정명령 14412와 OMB M-26-15는 최우선 민감 시스템의 키 확립을 2030년 12월 31일, 전자서명을 2031년 12월 31일까지 PQC로 전환하도록 요구하며, NSM-10 전체 목표는 2035년이다. [6]
- 클라우드플레어는 2026년 12월 1일 앤트로픽의 11월 30일 격자 암호 논문을 순수 이론 연구로 평가했고, 자사 인간 트래픽의 73%가 PQ 암호화돼 있다고 밝혔다. [5]
- 클라우드플레어는 2026년 12월 3일 전 제품군 양자내성 목표 시점을 2029년에서 2027년으로 앞당겼다. [4][5]
- 2026년 12월 11일 뉴욕주 공공서비스위원회(PSC)는 핵심 전력·가스·증기 유틸리티 기업에 NSA 12월 2일 권고 검토 및 2027년 3월 15일 목표의 PQC 도입 계획 수립을 명령했다. [2]
- 클라우드플레어는 12월 8일 확산된 해킹 루머에 대해 정상 운영 중이며 침해되지 않았다고 부인했다. [7]

## 연표

- 2024-08-13: NIST, 확정된 첫 양자내성암호 표준 개요 공개. [3]
- 2026-10-21: NIST IR 8547 발행(2030·2031·2035년 미국 연방 전환 시한 명시). [6]
- 2026-11-30: 앤트로픽, 격자 기반 암호 관련 이론 수학 논문 4편 발표. [5]
- 2026-12-01: 클라우드플레어, 배포된 PQC 안전성 유지 입장 및 PQ 트래픽 비중 73% 공개. [5]
- 2026-12-02: NSA, PQC 전환 즉시 가속 권고 발표. [2][7]
- 2026-12-03: 클라우드플레어, 전 제품군 PQC 전환 목표를 2029년에서 2027년으로 단축. [5]
- 2026-12-08: SNS에서 근거 미확인 클라우드플레어 해킹 루머 확산, 회사 공식 부인. [7]
- 2026-12-11: 뉴욕주 PSC, 핵심 유틸리티 PQC 전환 명령(2027년 3월 15일 목표) 발령. [2]

## 출처

1. What Is A Harvest Now Decrypt Later Attack?. IBM Think. 게시일 2026-12-10. https://www.ibm.com/think/topics/harvest-now-decrypt-later (확인일 2026-12-18; tier 3: official site)
2. Order Directing Critical Utilities to Take Appropriate Actions in Response to Recent and Ongoing Developments in Cryptography. New York State Public Service Commission. 게시일 2026-12-11. https://content.govdelivery.com/attachments/NYSDPSPO/2026/12/11/file_attachments/3894671/pr%2026115%20PSC%20Order%20Regarding%20Cybersecurity%20and%20AI%20Developments%20in%20Cryptography.pdf (확인일 2026-12-18; tier 2: academic or news)
3. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). 게시일 2024-08-13. https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (확인일 2026-12-18; tier 1: government or public registry)
4. Post-quantum cryptography (PQC) - Cloudflare SSL/TLS docs. Cloudflare. 게시일 2026-12-18. https://developers.cloudflare.com/ssl/post-quantum-cryptography/ (확인일 2026-12-18; tier 3: official site)
5. Post-quantum cryptography is still safe. Cloudflare Blog. 게시일 2026-12-01. https://blog.cloudflare.com/pq-is-still-safe/ (확인일 2026-12-18; tier 3: official site)
6. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). 게시일 2026-10-21. https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf (확인일 2026-12-18; tier 1: government or public registry)
7. Cloudflare denies it has been hacked after cryptobros spread rumors online. TechRadar. 게시일 2026-12-11. https://www.techradar.com/pro/ai-has-many-scaremongers-and-naysayers-but-i-didnt-have-cryptobros-spreading-cloudflare-hack-rumors-on-my-bingo-card-for-2026 (확인일 2026-12-18; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "선수집 후복호화." 버전 f39a6730, 2026-12-18. https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later
---

Canonical page: [https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later](https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later)
