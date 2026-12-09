---
title: "양자내성암호 (Post-Quantum Cryptography)"
subtitle: "기존 컴퓨터와 미래 양자컴퓨터의 공격 모두에 견디도록 설계한 암호 알고리즘 체계"
canonical_url: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
language: ko
page_class: concept
revision_sha256: 6bf9e459ef1f4302c2974da5087aaff53c3bc60614e6565deb462a1fb59b0b6a
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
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

# 양자내성암호 (Post-Quantum Cryptography)

> 양자내성암호(PQC)는 기존 컴퓨터와 미래 대규모 양자컴퓨터의 공격에 견디도록 설계한 암호화 및 전자서명 체계이다. 미국 NIST는 2024년 8월 FIPS 203(ML-KEM)·204(ML-DSA)·205(SLH-DSA) 표준을 확정하고 2026년 10월 전환 보고서 IR 8547을 발간했다. 2026년 12월 NIST는 PQC 표준의 안전성을 재확인하는 한편 취약 암호의 조기 종료 일정 개정을 예고했고, 오픈AI와 앤트로픽은 자체 전환 목표를 2027년 상반기로 앞당겼다.

양자내성암호(Post-Quantum Cryptography, PQC)는 기존 컴퓨터뿐만 아니라 향후 등장할 대규모 양자컴퓨터의 공격에도 전자 정보를 보호하도록 설계한 암호 알고리즘 체계이다. 통신의 공유 비밀키를 설정하는 키 캡슐화 메커니즘(KEM)과 데이터·서명자를 검증하는 전자서명 방식을 포함하며, 미국 국립표준기술연구소(NIST)는 2024년 8월 13일 최초 최종 표준 3종(FIPS 203, FIPS 204, FIPS 205)을 확정했다.

**다른 이름:** PQC, 포스트 양자 암호, 양자내성암호

## 핵심 정보

- **최초 NIST 최종 표준:** FIPS 203, FIPS 204, FIPS 205 (2024-08-13) [1]
- **NIST 전환 보고서:** NIST IR 8547 (2026-10-27) [2]
- **NIST 2026-12 권고:** 고위험 시스템 우선 및 종료 일정 단축 예고 (기준 2026-12-03) [3]
- **오픈AI·앤트로픽 목표:** 2027년 상반기 전환 (핵심 시스템 조기 완료) (기준 2026-12-05) [6]
- **핵심 기능:** 키 캡슐화(KEM) 및 전자서명 [1]

## 기본 정보

- **약어:** PQC [1]
- **분류:** 공개키 암호(public-key cryptography) [1]
- **표준화 기관:** 미국 국립표준기술연구소(NIST) [1]
- **키 캡슐화 표준:** FIPS 203 (ML-KEM) [1]
- **격자 기반 서명 표준:** FIPS 204 (ML-DSA) [1]
- **해시 기반 서명 표준:** FIPS 205 (SLH-DSA) [1]
- **전환 지침:** NIST IR 8547 (2026년 10월) [2]
- **대응 위협:** 고전·AI 보조 해독 및 미래 양자 공격 [3]

## 양자내성암호 개요와 위협 모델

양자내성암호(PQC)는 미래의 대규모 양자컴퓨터나 고도화된 암호 분석 기법이 RSA와 타원곡선암호(elliptic curve cryptography) 등 널리 쓰이는 공개키 암호 체계를 무력화할 위험에 대비하는 기술이다.[1][10] 전환 작업은 통신의 공통 비밀키 설정 방식과 소프트웨어·데이터 전자서명 검증 방식을 여러 시스템에 걸쳐 단계적으로 교체하는 과정이다.[1][2]

보안 당국은 현재 암호화된 데이터를 미리 수집해 두었다가 향후 충분한 연산 능력이나 해독 기법이 확보되면 복호화하는 '선수집·후해독(Harvest Now, Decrypt Later)' 위협도 지적한다.[9] NIST는 산업계·학계·정부와 국제 표준화 사업을 추진해 양자 취약 알고리즘 교체를 안내하고 있다.[1]

## NIST 양자내성암호 표준과 전환 지침

미국 국립표준기술연구소(NIST)는 2024년 8월 13일 양자내성암호 연방정보처리표준(FIPS) 3종인 FIPS 203(ML-KEM, 공유 비밀 설정용 모듈 격자 키 캡슐화), FIPS 204(ML-DSA, 모듈 격자 기반 전자서명), FIPS 205(SLH-DSA, 무상태 해시 기반 전자서명)를 최종 확정했다.[1]

이어 2026년 10월 27일 최종 보고서 NIST IR 8547(Transition to Post-Quantum Cryptography Standards)을 발간해 전환 원칙을 제시했다.[2] 2026년 12월 3일 NIST는 최근 보고된 연구 결과를 평가한 뒤에도 자사 PQC 표준의 안전성을 신뢰한다고 밝히면서, 고위험·핵심 시스템의 조기 전환을 강조하고 양자 취약 암호의 표준 종료 일정을 더 공격적으로 개정한 새 일정을 곧 발표하겠다고 예고했다.[3]

## 2026년 12월 미국 정부 권고와 오픈AI·앤트로픽 공동 성명

2026년 12월 2일 백악관은 암호 및 사이버보안 역량의 최근 진전에 관한 공동성명을 게시했고, NSA·국가사이버국장실(ONCD)·CISA는 최근 AI 발전이 배포된 암호 체계에 즉각적이고 광범위한 위협을 제기하지는 않는다고 평가하면서도 전환 가속을 촉구했다.[4][8][9][10] 같은 날 아마존, 앤트로픽, 애플, 클라우드플레어, 구글, 메타, 마이크로소프트, 오픈AI, 오라클 등 9개 기술 기업은 미국 정부의 NIST PQC 전환 가속 지침을 지지하는 공동성명을 냈다.[5]

이어 2026년 12월 5일(미국 현지) 오픈AI와 앤트로픽은 동일한 내용의 공동 성명을 발표해, 미공개 모델 시험 과정에서 양사 연구팀이 인터넷을 보호하는 일부 기존 암호의 내재적 수학적 약점을 각각 독립적으로 발견해 미국 정부에 신속 보고했으며 12월 2일 정부 발표가 이를 가리킨 것이라고 밝혔다.[6][7] 양사는 이번 발견이 NIST PQC 표준에 영향을 주지 않고 앤트로픽의 최근 격자 암호 논문과도 무관하며 대중에게 즉각적 위협이 되지 않는다는 자체 평가를 제시했다.[6][7] 두 회사는 자체 시스템 전환 일정을 수년 뒤에서 2027년 상반기로 앞당기고 핵심 시스템은 더 일찍 완료한다는 목표를 밝히는 한편, 공격 방법과 정확한 발견 시점은 비공개로 유지한다고 설명했다.[6][7][8]

## 2026년 12월 6일 기준 미확인 사항

2026년 12월 6일 기준으로 미국 정부 기관과 오픈AI·앤트로픽 모두 수학적 약점이 발견된 구체적인 기존 암호 알고리즘 명칭, 세부 공격 기법, 정확한 발견 시점은 공개하지 않았다.[6][7][8] NIST PQC 표준에 영향이 없고 즉각적 위협이 아니라는 판단은 당사자 및 정부 기관의 평가이며, 개별 기관·기업의 실제 시스템별 전환 완료 여부도 아직 확인되지 않았다.[3][6]

## 자주 묻는 질문

### 양자내성암호(PQC)란 무엇인가요?

기존 컴퓨터와 미래의 대규모 양자컴퓨터 공격 모두에서 키 교환과 전자서명을 안전하게 보호하도록 설계한 공개키 암호 알고리즘 체계입니다. [1][9]

### NIST가 최종 확정한 양자내성암호 표준은 무엇인가요?

2024년 8월 13일 확정된 FIPS 203(ML-KEM, 키 캡슐화), FIPS 204(ML-DSA, 격자 기반 전자서명), FIPS 205(SLH-DSA, 해시 기반 전자서명)입니다. [1]

### 2026년 12월 5일 오픈AI와 앤트로픽 공동 성명에서 새로 밝힌 내용은 무엇인가요?

미공개 모델 시험 중 일부 기존 암호의 수학적 약점을 독립적으로 발견해 미국 정부에 보고했으며, NIST PQC 표준에는 영향이 없고 즉각적 대중 위협은 아니라고 평가하면서 자체 전환 목표를 2027년 상반기로 앞당겼다고 밝혔습니다. [6][7]

### NIST는 2026년 12월 연구 보고에 대해 어떤 입장을 냈나요?

2026년 12월 3일 성명에서 자사 PQC 표준의 안전성을 재확인하고, 고위험·핵심 시스템의 우선 전환을 권고하며 양자 취약 암호의 더 빠른 종료 일정을 곧 발표하겠다고 밝혔습니다. [3]

## 인용 문장

- 미국 NIST는 2024년 8월 13일 최초의 양자내성암호 최종 표준 3종인 FIPS 203(ML-KEM), FIPS 204(ML-DSA), FIPS 205(SLH-DSA)를 발표했다. [1]
- NIST는 2026년 10월 27일 양자내성암호 전환 지침을 담은 최종 보고서 NIST IR 8547을 공개했다. [2]
- NIST는 2026년 12월 3일 자사 PQC 표준의 안전성을 재확인하고 양자 취약 표준의 더 빠른 종료 일정을 예고했다. [3]
- 2026년 12월 2일 아마존·앤트로픽·애플·클라우드플레어·구글·메타·마이크로소프트·오픈AI·오라클 9개사는 미국 정부의 PQC 전환 가속 지침을 지지하는 공동성명을 냈다. [5]
- 2026년 12월 5일 오픈AI와 앤트로픽은 공동 성명에서 자체 시스템의 PQC 전환 목표를 2027년 상반기로 앞당기고 핵심 시스템은 더 일찍 완료하겠다고 밝혔다. [6][7]

## 연표

- 2024-08-13: NIST가 핵심 양자내성암호 표준 FIPS 203(ML-KEM), FIPS 204(ML-DSA), FIPS 205(SLH-DSA)를 최종 확정했다. [1]
- 2026-10-27: NIST가 양자내성암호 전환 지침을 담은 최종 보고서 IR 8547을 발간했다. [2]
- 2026-12-02: 백악관이 암호 역량 진전 공동성명을 게시하고 9개 기술기업이 NIST PQC 전환 가속을 지지하는 공동성명을 발표했다. [4][5]
- 2026-12-03: NIST가 PQC 표준의 안전성을 재확인하고 양자 취약 암호의 조기 종료 일정 개정을 예고했다. [3]
- 2026-12-05: 오픈AI와 앤트로픽이 미공개 모델 시험 중 기존 암호 약점 발견 사실을 공개하고 자체 PQC 전환 목표를 2027년 상반기로 앞당겼다. [6][7][8]

## 출처

1. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). 게시일 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (확인일 2026-12-06; tier 1: government or public registry)
2. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). 게시일 2026-10-27. https://csrc.nist.gov/pubs/ir/8547/final (확인일 2026-12-06; tier 1: government or public registry)
3. NIST Statement on Implications of Recent Research on Cryptographic Security. National Institute of Standards and Technology (NIST). 게시일 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (확인일 2026-12-06; tier 1: government or public registry)
4. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. 게시일 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (확인일 2026-12-06; tier 1: government or public registry)
5. Joint statement on transition to post-quantum cryptography. OpenAI. 게시일 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (확인일 2026-12-06; tier 3: official site)
6. Joint statement from OpenAI and Anthropic on recent advances in cryptography. OpenAI. 게시일 2026-12-05. https://openai.com/index/joint-statement-recent-advances-cryptography/ (확인일 2026-12-06; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. 게시일 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (확인일 2026-12-06; tier 3: official site)
8. OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'. TechCrunch. 게시일 2026-12-05. https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/ (확인일 2026-12-06; tier 2: academic or news)
9. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. 게시일 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (확인일 2026-12-06; tier 2: academic or news)
10. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. 게시일 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (확인일 2026-12-06; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "양자내성암호 (Post-Quantum Cryptography)." 버전 6bf9e459, 2026-12-06. https://mimirwiki.com/ko/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/ko/wiki/post-quantum-cryptography](https://mimirwiki.com/ko/wiki/post-quantum-cryptography)
