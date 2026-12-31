---
title: "양자내성암호"
subtitle: "퇴출되는 암호와 날짜, 바꿀 암호"
canonical_url: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
language: ko
page_class: concept
revision_sha256: 62cdbde782d27ec8c8ab67dcc0f4e0e629765018cb25c2a5699b2189d1b63e19
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/ko/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/ko/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/ko/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/ko/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

> Canonical page: [https://mimirwiki.com/ko/wiki/post-quantum-cryptography](https://mimirwiki.com/ko/wiki/post-quantum-cryptography)

# 양자내성암호

> 양자내성암호(PQC)는 양자컴퓨터의 공격도 견디는 암호이며, NIST의 2026년 12월 30일 일정에 따르면 널리 쓰는 P-256과 Ed25519는 2027년 12월 31일까지만 새로 쓸 수 있다. RSA는 2028년 12월 31일 뒤에 사용 자제 단계가 되고, 2032년 12월 31일 뒤에는 양자컴퓨터에 약한 공개키 암호를 모두 금지할 계획이다. 대신 쓸 표준은 ML-KEM, ML-DSA, SLH-DSA다. 이 일정은 2030년과 2035년으로 잡았던 2026년 10월 일정을 대신한다. AES는 계속 쓸 수 있다.

양자내성암호(PQC)는 지금의 컴퓨터와 앞으로 나올 양자컴퓨터의 공격을 모두 견디도록 만든 암호와 전자서명 방식이다. 양자내성암호는 처음 만난 두 컴퓨터가 비밀 열쇠를 정하거나 서로를 확인할 때 쓰는 공개키 암호를 대체한다. 미국의 표준 기관인 국립표준기술연구소(NIST)가 2024년 8월에 첫 최종 표준 세 가지를 냈다.

**다른 이름:** PQC, Quantum-resistant cryptography, 포스트 양자 암호, NIST PQC, 양자내성암호

## 핵심 정보

- **NIST 첫 표준:** ML-KEM(FIPS 203), ML-DSA(FIPS 204), SLH-DSA(FIPS 205), 2024년 8월 13일 [4]
- **P-256·Ed25519 신규 사용 기한:** 2027년 12월 31일 뒤 금지 (2026년 12월 사용 자제) (기준 2026-12-30) [1]
- **RSA 사용 자제 시점:** 2028년 12월 31일 뒤 (2048비트 이상) (기준 2026-12-30) [2]
- **전체 금지 계획 시점:** 2032년 12월 31일 뒤 금지 계획 (기준 2026-12-30) [1]
- **AES·SHA-2 상태:** AES와 SHA-256, SHA-384, SHA-512 계속 사용 가능 (기준 2026-12-30) [10]
- **미국 연방기관 기한:** 열쇠 교환 2030년 12월 31일, 전자서명 2031년 12월 31일 (행정명령 14412) [6]

## 기본 정보

- **약어:** PQC [1]
- **표준 기관:** 미국 국립표준기술연구소(NIST) [4]
- **열쇠 교환 표준:** ML-KEM (FIPS 203) [1]
- **격자 전자서명 표준:** ML-DSA (FIPS 204) [1]
- **해시 전자서명 표준:** SLH-DSA (FIPS 205) [1]
- **첫 표준 발표일:** 2024년 8월 13일 [4]
- **새 전환 일정 발표일:** 2026년 12월 30일 [1]
- **즉시 사용 자제 대상:** 384비트 미만 타원곡선 암호(P-256, Ed25519 포함) (기준 2026-12-30) [1]
- **즉시 금지 대상:** DSA 서명, FIPS 186 방식 디피-헬먼(Diffie-Hellman) (기준 2026-12-30) [10]
- **P-256·Ed25519 금지 시점:** 2027년 12월 31일 뒤 (예전 자료 확인만 예외) (기준 2026-12-30) [1]
- **RSA·P-384 이상 사용 자제:** 2028년 12월 31일 뒤 (기준 2026-12-30) [1]
- **전면 금지 계획:** 2032년 12월 31일 뒤 (기준 2026-12-30) [1]
- **유지되는 암호:** AES(FIPS 197) 모든 용도 사용 가능 (기준 2026-12-30) [2]
- **브라우저 열쇠 교환 지원:** 크롬 131+, 엣지 131+, 파이어폭스 132+(컴퓨터), 사파리 26+ (기준 2026-06-24) [11]

## 양자내성암호가 무엇인지

양자내성암호(PQC)는 지금의 컴퓨터와 앞으로 나올 양자컴퓨터의 공격을 모두 견디도록 만든 암호와 전자서명 방식이다.[5] 오늘날 인터넷 보안은 공개키 암호(public-key cryptography)에 크게 기대고 있다.[5] 공개키 암호는 처음 만난 두 컴퓨터가 비밀 열쇠를 정하거나 서로를 확인할 때 쓰는 암호다.[5]

대표적인 공개키 암호에는 RSA와 타원곡선 암호(elliptic-curve cryptography)가 있다.[1] P-256과 Ed25519는 널리 쓰는 타원곡선 암호의 이름이다.[1] 웹사이트와 앱은 보낸 쪽과 내용이 진짜인지 확인하는 값인 전자서명(digital signature)에도 공개키 암호를 쓴다.[5]

연구자들은 앞으로 충분히 강한 양자컴퓨터가 나오면 RSA와 타원곡선 암호의 수학 문제를 지금 컴퓨터보다 훨씬 빨리 풀 수 있다고 설명한다.[1][5] 보안 기관들은 지금 모아 두고 나중에 풀기(harvest now, decrypt later) 공격도 지적한다.[5][6] 이 공격은 암호로 잠긴 자료를 지금 모아 두었다가 양자컴퓨터가 나온 뒤에 푸는 방식이다.[5][6] 미국의 표준 기관인 국립표준기술연구소(NIST)는 이에 대비해 2024년 8월 13일 첫 최종 PQC 표준 세 가지를 냈다.[4]

## NIST의 양자내성암호 새 일정

미국 국립표준기술연구소(NIST)는 2026년 12월 30일 암호 알고리즘 전환 페이지에서 양자컴퓨터에 약한 공개키 암호를 앞당겨 퇴출하는 새 일정을 공개했다.[1][2] 아래 표는 2026년 12월 30일 기준 NIST의 단계별 상태를 정리한 것이다.[1][2][10]

| 시점 | 암호 | 상태 |
| --- | --- | --- |
| 지금(2026년 12월) | 384비트보다 작은 타원곡선 암호(P-256, Ed25519 포함) | 사용 자제(deprecated) |
| 지금(2026년 12월) | DSA 서명 | 금지(disallowed) |
| 지금(2026년 12월) | FIPS 186 방식 값을 쓰는 디피-헬먼(Diffie-Hellman) | 금지 |
| 2027년 12월 31일 뒤 | 384비트보다 작은 타원곡선 암호 | 금지(예전 서명 확인과 이미 잠근 자료 읽기만 예외) |
| 2028년 12월 31일 뒤 | RSA(2048비트 이상), P-384 이상 타원곡선 암호 | 사용 자제 |
| 2032년 12월 31일 뒤 | 양자컴퓨터에 약한 공개키 암호 전체 | 금지할 계획 |

NIST는 전환 안내 페이지에서 상태 용어의 뜻을 분명히 구분한다.[2] 사용 자제는 암호를 아직 쓸 수 있지만 보안 위험이 있어 쓰는 쪽이 위험을 따져야 한다는 뜻이다.[2] 금지는 그 용도로 암호를 더 쓸 수 없다는 뜻이다.[2] 예외로 두는 기존 자료 처리(legacy use)는 이미 잠근 자료를 읽거나 예전 서명을 확인하는 용도에만 적용된다.[2]

이번 새 일정은 2026년 10월 27일 나온 NIST 보고서 IR 8547의 옛 일정을 대신한다.[1][9] 10월 보고서는 RSA와 타원곡선 암호를 2030년 뒤 사용 자제, 2035년 뒤 금지로 정했다.[9] NIST는 2026년 12월 30일 페이지의 상태와 날짜가 SP 800-131A와 IR 8547의 전환 지침을 대신한다고 적었다.[1]

## 양자내성암호에서 무엇으로 바꾸는지

미국 국립표준기술연구소(NIST)는 2024년 8월 13일 양자컴퓨터에 약한 열쇠 교환과 전자서명을 대신할 첫 최종 표준 세 가지를 발표했다.[4] 아래 표는 하는 일에 따라 기존 암호와 바꿀 NIST 표준을 짝지은 것이다.[1][2][4]

| 하는 일 | 지금 쓰는 암호 | 바꿀 표준 |
| --- | --- | --- |
| 비밀 열쇠 정하기 | 타원곡선 디피-헬먼(ECDH), RSA | ML-KEM (FIPS 203) |
| 전자서명 | ECDSA, Ed25519, RSA | ML-DSA (FIPS 204) |
| 전자서명(해시 방식) | ECDSA, Ed25519, RSA | SLH-DSA (FIPS 205) |
| 자료 잠그기 | AES | 그대로 사용 |

ML-KEM(FIPS 203)과 ML-DSA(FIPS 204)는 격자 수학 문제를 바탕으로 하고, SLH-DSA(FIPS 205)는 해시 함수를 쓴다.[4][5] 두 방식 모두 지금의 컴퓨터와 양자컴퓨터가 풀기 어렵도록 설계했다.[5]

이미 정한 비밀 열쇠로 자료를 잠그는 대칭키 암호는 바꿀 필요가 없다.[2] NIST는 2026년 12월 30일 기준 AES(FIPS 197)를 모든 용도에서 사용 가능(Acceptable)으로 유지했다.[2] 해시 함수인 SHA-256, SHA-384, SHA-512도 모든 용도에서 계속 쓸 수 있다.[10]

## 양자내성암호로 먼저 바꿀 대상

2026년 12월 30일 미국 정부 5개 기관이 양자내성암호 전환에 관한 후속 공동성명을 냈다.[3] 성명에 참여한 5개 기관은 다음과 같다.[3]

- **ODNI:** 미국 정보기관을 총괄하는 국가정보국장실이다.[3]
- **ONCD:** 백악관 사이버 정책 기구인 국가사이버국장실이다.[3]
- **NSA:** 국방 정보기관인 국가안보국이다.[3]
- **CISA:** 연방 사이버 방어 기관인 사이버보안·인프라보안국이다.[3]
- **NIST:** 미국의 표준 기관인 국립표준기술연구소다.[3]

공동성명은 민감한 정보를 지키는 시스템에서 우선순위를 두 단계로 나눴다.[3]

- **바로 조치할 가장 취약한 암호:** DSA, 이미 퇴출된 디피-헬먼 그룹(예: IKE 그룹 22, 23, 24), 페어링 기반 타원곡선 암호다.[3]
- **빨리 바꿀 암호:** P-384와 P-521을 뺀 소수체 타원곡선 암호(ECDH P-256, ECDSA P-256, Ed25519 등)다.[3]

5개 기관은 가치가 큰 핵심 시스템과 오래 지켜야 하는 자료를 먼저 살피라고 안내했다.[3] 인증과 신뢰 기반에 쓰는 열쇠와 인터넷에 드러난 시스템도 우선 대상으로 꼽았다.[3] 이 성명은 민간에 주는 권고다.[3]

미국 연방 기관에는 2026년 6월 22일 서명된 행정명령 14412의 공식 기한이 적용된다.[6] 행정명령 14412는 연방 기관이 중요 시스템의 열쇠 교환을 2030년 12월 31일까지 PQC로 바꾸게 했다.[6] 같은 중요 시스템의 전자서명은 2031년 12월 31일까지 바꿔야 한다.[6] 국가안보 시스템은 NSA의 CNSA 2.0으로 옮기되 구현 전까지 CNSA 1.0을 임시로 쓴다.[3]

## 양자내성암호 전환을 앞당긴 이유와 일반 사용자

2026년에 미국 AI 연구소들이 일부 기존 공개키 암호의 수학적 약점을 찾았고, 미국 백악관은 2026년 12월 2일 관련 공동성명을 냈다.[1][3][7] 오픈AI와 앤트로픽은 2026년 12월 5일 공동성명에서 출시하지 않은 모델을 시험하다가 인터넷을 지키는 일부 암호의 약점을 찾아 미국 정부에 알렸다고 밝혔다.[8] 두 회사는 이번 발견이 일반인에게 당장의 위협은 아니며 NIST의 PQC 표준에는 영향이 없다고 했고, 공격 방법과 발견 날짜는 공개하지 않는다고 밝혔다.[8]

NIST는 이 연구를 검토한 뒤 2026년 12월 30일 자사 PQC 표준의 안전성을 신뢰한다고 밝혔다.[1] 동시에 미국 정부 5개 기관은 각 기관과 기업이 더 서둘러 우선순위를 정해 PQC로 옮기라고 권고했다.[3] NIST 설명 페이지에 따르면 현재 암호를 풀 수 있는 양자컴퓨터가 언제 나올지는 아무도 모르며, 전문가 예상은 몇 년에서 수십 년까지 갈린다.[5]

일반 사용자의 경우 주요 브라우저와 기기가 이미 열쇠 교환에 PQC를 기본으로 쓰고 있으며, 접속하는 서버도 함께 지원해야 적용된다.[9][11] 2026년 6월 24일 갱신된 클라우드플레어(Cloudflare) 문서에 따른 주요 브라우저별 기본 지원 판은 다음과 같다.[11]

- **크롬:** 131 이상이다.[11]
- **엣지:** 131 이상이다.[11]
- **파이어폭스:** 컴퓨터용 132 이상이다.[11]
- **사파리:** iOS 26과 macOS 26을 포함한 26 이상이다.[11]

전자서명은 크롬이 준비 중이고 사파리와 엣지, 파이어폭스는 아직 적용하지 않았다.[11] 이 판이나 그 뒤의 판을 쓰는 사람은 설정을 바꾸지 않아도 PQC 열쇠 교환을 쓴다.[11]

## 자주 묻는 질문

### 양자내성암호란 무엇인가요?

양자내성암호(PQC)는 지금의 컴퓨터와 앞으로 나올 양자컴퓨터의 공격을 모두 견디도록 만든 암호와 전자서명 방식입니다. 미국 국립표준기술연구소(NIST)는 RSA와 타원곡선 암호 같은 기존 공개키 암호를 바꾸려고 2024년 8월에 첫 최종 표준 세 가지를 냈습니다. [1][4][5]

### NIST의 양자내성암호 일정에서 P-256과 Ed25519는 언제까지 쓸 수 있나요?

NIST의 2026년 12월 30일 양자내성암호 일정에 따르면 P-256과 Ed25519는 2027년 12월 31일까지만 새로 쓸 수 있고 그 뒤에는 금지됩니다. NIST는 2026년 12월부터 384비트 미만 타원곡선 암호를 사용 자제 단계로 두었습니다. 2027년 뒤에는 예전 서명 확인과 이미 잠근 자료 읽기만 예외로 허용합니다. [1][2]

### NIST는 양자내성암호 전환에서 RSA를 언제 퇴출하나요?

NIST는 2048비트 이상 RSA를 2028년 12월 31일 뒤에 사용 자제 단계로 둡니다. 양자컴퓨터에 약한 공개키 암호 전체는 2032년 12월 31일 뒤에 금지할 계획입니다. 이 2026년 12월 30일 일정은 2030년과 2035년으로 잡았던 2026년 10월 계획을 대신합니다. [1][2][9]

### 양자내성암호에서 RSA와 타원곡선 암호는 무엇으로 바꾸나요?

양자내성암호 전환에서 비밀 열쇠를 정하는 RSA와 타원곡선 디피-헬먼은 ML-KEM(FIPS 203)으로 바꿉니다. 전자서명에 쓰는 RSA, ECDSA, Ed25519는 ML-DSA(FIPS 204)나 해시 방식인 SLH-DSA(FIPS 205)로 바꿉니다. [1][4]

### 양자내성암호로 바꾸면 AES도 바꿔야 하나요?

양자내성암호로 바꿔도 자료를 잠그는 AES는 바꾸지 않고 그대로 쓸 수 있습니다. NIST는 2026년 12월 30일 기준 AES(FIPS 197)를 모든 용도에서 사용 가능 상태로 유지했습니다. SHA-256, SHA-384, SHA-512 해시 함수도 계속 쓸 수 있습니다. [2][10]

### 일반 인터넷 사용자는 양자내성암호 전환을 위해 무엇을 해야 하나요?

최근 판의 브라우저를 쓰는 일반 인터넷 사용자는 설정을 바꾸지 않아도 이미 양자내성암호를 쓰고 있습니다. 크롬 131 이상, 엣지 131 이상, 컴퓨터용 파이어폭스 132 이상, 사파리 26 이상은 PQC 열쇠 교환을 기본으로 켜 둡니다. 접속하는 사이트의 서버도 지원해야 적용됩니다. [9][11]

## 인용 문장

- 미국 국립표준기술연구소(NIST)는 2024년 8월 13일 첫 양자내성암호 최종 표준인 ML-KEM(FIPS 203), ML-DSA(FIPS 204), SLH-DSA(FIPS 205)를 발표했다. [4]
- NIST는 2026년 12월 30일 P-256과 Ed25519를 포함한 384비트 미만 타원곡선 암호를 사용 자제 단계로 두고 2027년 12월 31일 뒤에는 새로 쓰지 못하게 했다. [1][2]
- NIST의 2026년 12월 30일 일정에 따르면 2048비트 이상 RSA와 P-384 이상 타원곡선 암호는 2028년 12월 31일 뒤 사용 자제가 되고, 양자 취약 공개키 암호는 2032년 12월 31일 뒤 금지할 계획이다. [1][2]
- NIST는 2026년 12월 30일 암호 알고리즘 전환 페이지의 새 일정이 2030년과 2035년 기준을 담은 NIST IR 8547과 SP 800-131A의 전환 지침을 대신한다고 밝혔다. [1][9]
- NIST는 2026년 12월 30일 기준 AES(FIPS 197)와 SHA-256, SHA-384, SHA-512 해시 함수를 모든 용도에서 사용 가능 상태로 유지했다. [2][10]
- 미국 정부 5개 기관(ODNI, ONCD, NSA, CISA, NIST)은 2026년 12월 30일 공동성명에서 DSA, 퇴출된 디피-헬먼 그룹, 페어링 기반 타원곡선 암호의 즉시 조치를 권고했다. [3]
- 2026년 6월 22일 서명된 미국 행정명령 14412는 연방 기관이 중요 시스템의 열쇠 교환을 2030년 12월 31일까지, 전자서명을 2031년 12월 31일까지 PQC로 바꾸도록 정했다. [6]
- 오픈AI와 앤트로픽은 2026년 12월 5일 공동성명에서 미공개 모델 시험 중 찾은 암호 약점이 NIST PQC 표준에 영향이 없고 일반인에게 당장의 위협은 아니라고 밝혔다. [8]

## 연표

- 2024-08-13: NIST가 첫 최종 양자내성암호 표준 ML-KEM(FIPS 203), ML-DSA(FIPS 204), SLH-DSA(FIPS 205)를 발표했다. [4]
- 2026-06-22: 미국 백악관이 행정명령 14412를 통해 연방 기관 중요 시스템의 2030년 열쇠 교환과 2031년 전자서명 PQC 전환 기한을 정했다. [6]
- 2026-10-27: NIST가 양자 취약 공개키 암호를 2030년 뒤 사용 자제하고 2035년 뒤 금지하는 보고서 IR 8547을 냈다. [9]
- 2026-12-02: 미국 백악관이 암호와 사이버보안 역량의 최근 진전에 관한 공동성명을 냈다. [7]
- 2026-12-05: 앤트로픽과 오픈AI가 미공개 모델 시험 중 일부 인터넷 암호의 수학적 약점을 찾았다고 밝히며 NIST PQC 표준에는 영향이 없다고 발표했다. [8]
- 2026-12-30: NIST가 2027년, 2028년, 2032년 새 전환 일정을 공개했고 미국 정부 5개 기관이 우선 전환 대상을 담은 후속 공동성명을 냈다. [1][2][3]

## 출처

1. Cryptographic Algorithm Transitions. National Institute of Standards and Technology (NIST). 게시일 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions (확인일 2026-12-31; tier 1: government or public registry)
2. Cryptographic Algorithm Transitions - Transition Timelines. National Institute of Standards and Technology (NIST). 게시일 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions/timelines (확인일 2026-12-31; tier 1: government or public registry)
3. USG Follow-Up Joint Statement on Post Quantum Cryptography. National Institute of Standards and Technology (NIST). 게시일 2026-12-30. https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography (확인일 2026-12-31; tier 1: government or public registry)
4. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). 게시일 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (확인일 2026-12-31; tier 1: government or public registry)
5. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (확인일 2026-12-31; tier 1: government or public registry)
6. Securing the Nation Against Advanced Cryptographic Attacks. The White House. 게시일 2026-06-22. https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/ (확인일 2026-12-31; tier 1: government or public registry)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. 게시일 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (확인일 2026-12-31; tier 1: government or public registry)
8. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. 게시일 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (확인일 2026-12-31; tier 3: official site)
9. NIST Finalizes Its Post-Quantum Transition Plan, Deprecating RSA and ECC at All Approved Key Sizes After 2030. PostQuantum.com. 게시일 2026-10-28. https://postquantum.com/security-pqc/nist-ir-8547-final/ (확인일 2026-12-31; tier 2: academic or news)
10. U.S. Government Issues Accelerated PQC Migration Timelines and Specific Algorithm Warnings Following Frontier SI Lab Disclosures. Quantum Computing Report. 게시일 2026-12-30. https://quantumcomputingreport.com/u-s-government-issues-accelerated-pqc-migration-timelines-and-specific-algorithm-warnings-following-frontier-si-lab-disclosures/ (확인일 2026-12-31; tier 2: academic or news)
11. PQC support. Cloudflare. 게시일 2026-06-24. https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/ (확인일 2026-12-31; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "양자내성암호." 버전 62cdbde7, 2026-12-31. https://mimirwiki.com/ko/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/ko/wiki/post-quantum-cryptography](https://mimirwiki.com/ko/wiki/post-quantum-cryptography)
