---
title: "AI 암호 해독 제한"
subtitle: "Claude, ChatGPT, Gemini가 널리 쓰는 암호를 깨는 일을 돕지 않게 한 규정"
canonical_url: https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards
language: ko
page_class: concept
revision_sha256: e240f9d6885c92cb27e147c064ae22155d95d54eb18beb64703ccfc26e531a45
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards.md
  txt: https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards.txt
  json: https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards.json
  jsonld: https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards
  ja: https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards
  zh: https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards
  es: https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards
  de: https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards
  fr: https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards
  pt: https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards
  ru: https://mimirwiki.com/ru/wiki/ai-cryptanalysis-safeguards
  it: https://mimirwiki.com/it/wiki/ai-cryptanalysis-safeguards
  hi: https://mimirwiki.com/hi/wiki/ai-cryptanalysis-safeguards
  ar: https://mimirwiki.com/ar/wiki/ai-cryptanalysis-safeguards
---

> Canonical page: [https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards)

# AI 암호 해독 제한

> 앤트로픽(12월 8일), 오픈AI(12월 17일), 구글(12월 27일)은 2026년 12월 자사 AI가 널리 쓰이는 암호를 깨는 새 방법을 찾는 일을 돕지 못하게 했다. 공개하지 않은 AI 모델이 일부 암호의 약점을 찾았다는 발표에 이은 조치다. 미국 정부와 두 회사는 당장 위협이 되지는 않는다고 평가했다.

AI 암호 해독 제한은 앤트로픽, 오픈AI, 구글이 2026년 12월에 차례로 도입한 이용 규정과 자동 차단 장치로, 자사 AI가 은행 거래와 메시지 등을 지키는 암호를 깨는 새 방법을 찾는 데 쓰이지 못하게 한다. 암호 해독(cryptanalysis)은 열쇠 없이 암호를 푸는 방법을 찾는 연구다. 규정은 이런 요청을 금지하고, 차단 장치는 요청을 막거나 이전 모델로 넘긴다. 암호를 배우거나 쓰는 일은 계속 할 수 있다.

**다른 이름:** cryptanalysis safeguards, AI cryptography restrictions, Gemini cryptanalysis safeguards, Claude cryptanalysis safeguards

## 핵심 정보

- **앤트로픽:** 2026년 12월 8일 시작, Claude Opus 세션의 0.006% 미만이 영향(회사 예상) (기준 2026-12-08) [2]
- **오픈AI:** 2026년 12월 17일부터 이용 정책으로 금지 (기준 2026-12-17) [5]
- **구글:** 2026년 12월 27일 Gemini 4 Carbon과 Gemini 4 Neon에 적용 시작 (기준 2026-12-27) [1]
- **회사 시스템의 양자내성암호 전환:** 2027년 상반기(앤트로픽과 오픈AI) [7]
- **연구자 접근을 요구한 공개 서한:** 338명 서명(2026년 12월 22일) (기준 2026-12-22) [12]

## 기본 정보

- **성격:** AI 모델의 이용 규정과 자동 차단 장치 [2]
- **앤트로픽 도입일:** 2026-12-08 (12-21 강화) [2]
- **오픈AI 도입일:** 2026-12-17 (12-21 시범 사업 발표) [5]
- **구글 도입일:** 2026-12-27 (초기 적용 시작) [1]
- **직접 배경:** 12월 2일 미 정부 성명, 12월 5일 두 회사 공동 성명 [7]
- **적용 범위:** 세 회사의 고객에게만 적용 [12]
- **연구자 공개 서한:** 2026-12-22 기준 338명 서명 [12]

## 앤트로픽, 오픈AI, 구글의 암호 해독 제한 비교

[앤트로픽](https://mimirwiki.com/ko/wiki/anthropic), [오픈AI](https://mimirwiki.com/ko/wiki/openai), 구글은 2026년 12월에 이 순서로 AI 암호 해독 제한을 도입했다.[1][2][5] 아래 표는 각 회사가 공개한 내용을 비교한 것이다.[1][2][5]

| 회사 | 시작 | 적용 모델 | 금지하는 일 | 회사가 예상한 영향 |
| --- | --- | --- | --- | --- |
| 앤트로픽 | 2026-12-08 [2] | Claude Opus 5.5, Fable 5.2, Mythos 5.2 [2] | 널리 쓰이는 암호(오래된 방식 포함)를 깨는 새 방법이나 더 나은 방법의 개발, 그 암호가 기대는 수학 문제를 푸는 새 기법의 개발 [3] | Opus 세션의 0.006% 미만 [2] |
| 오픈AI | 2026-12-17 [5] | 이용 정책이 적용되는 모든 모델 [5] | 널리 쓰이는 암호에 대한 공격의 개발이나 개선, 그런 공격을 직접 크게 진전시키는 수학 작업 [5] | 정책에 수치 없음 [5] |
| 구글 | 2026-12-27 [1] | 우선 Gemini 4 Carbon과 [Gemini 4 Neon](https://mimirwiki.com/ko/wiki/gemini-4-neon) [1] | 널리 쓰이는 암호 깨기, 암호가 기대는 어려운 수학 문제를 약하게 만들기, 암호에 영향을 주는 계산 복잡도 이론 연구 [1] | 아주 구체적인 요청 일부 [1] |

앤트로픽은 2026년 12월 21일 [Claude Opus 5.6과 Sonnet 5.6](https://mimirwiki.com/ko/wiki/claude-5-6)을 내면서 차단 기준을 높였다. 암호학, 정수론, 계산 복잡도 이론, 양자 알고리즘 연구의 대부분과 대수기하, 조합론 연구의 일부가 걸리며, 이런 요청은 Opus 5.5나 Sonnet 5.5로 넘어간다.[4] 회사 안에서도 방어를 위해 암호를 시험하고 고치는 소규모 팀만 이런 연구를 한다.[4] 구글은 생성형 AI 금지 정책을 고쳐 금지 내용을 더 분명히 적겠다고 밝혔다.[1]

이 제한은 세 회사의 고객에게만 적용된다. 다른 회사의 모델이나 개인이 자기 서버에서 돌리는 공개 가중치 모델에는 적용되지 않는다.[12]

## 계속 할 수 있는 일과 잘못 막힐 수 있는 일

AI 암호 해독 제한이 있어도 세 회사 모두 암호를 배우고 쓰는 일은 허용한다.[1][3][5]

- **앤트로픽:** 배우기, 가르치기, 공개된 연구 설명, 암호 사용과 구현, 새 암호 설계, 관련 없는 수학 연구를 허용한다.[3]
- **오픈AI:** 공개된 연구 설명, 암호 사용, 새 암호 설계, 공격과 관련 없는 수학 연구를 허용한다.[5]
- **구글:** 양자컴퓨터로도 풀기 어렵게 만든 새 암호인 [양자내성암호](https://mimirwiki.com/ko/wiki/post-quantum-cryptography)로 코드를 옮기는 일, 암호 라이브러리로 소프트웨어를 보호하는 일, 보안 점검, 교과서 수준의 암호 공부, 수학 증명 작성과 검증이 계속 가능하다고 밝혔다.[1]

정상 요청이 막히는 일도 있다. 구글은 불필요한 거부가 가끔 생길 수 있으며 차단 장치를 계속 다듬고 있다고 밝혔다.[1] 앤트로픽은 새 암호의 설계나 정수론처럼 암호와 겹치는 수학 연구가 막힐 수 있다고 안내했다.[2]

## 2026년 12월 AI 암호 해독 제한이 도입된 배경

2026년 12월 2일 미국 국가사이버국장실(ONCD), 국가안보국(NSA), 사이버안보·인프라보안국(CISA)은 공동 성명에서 미국 AI 기업들이 현재 쓰이는 암호 일부에 영향을 주는 발견을 공개했다고 밝혔다.[8] 세 기관은 최근 AI 발전이 그 암호에 '즉각적이고 광범위한 위협'은 아니라고 평가하면서도, 업계와 정부가 디지털 기반시설을 서둘러 개선해야 한다고 요청했다.[8]

사흘 뒤인 12월 5일 앤트로픽과 오픈AI는 공동 성명에서 공개하지 않은 모델을 시험하던 두 회사 연구자가 각각 인터넷을 지키는 암호 일부에서 약점을 찾았다고 밝혔다.[7] 두 회사에 따르면 이 약점은 암호의 바탕이 되는 수학에 처음부터 있던 것이다. 두 회사는 미국 국립표준기술연구소(NIST)의 양자내성암호 표준에는 영향이 없고, 대중에게 당장 위협이 되지도 않는다고 밝혔다.[7] 정부 기관과 두 회사 모두 어떤 암호인지 밝히지 않았다.[8][12] 두 회사는 자기 시스템을 2027년 상반기까지 [양자내성암호](https://mimirwiki.com/ko/wiki/post-quantum-cryptography)로 옮기겠다고 밝혔다.[7]

## 미국 정부의 규제 검토와 NIST 전환 일정

2026년 12월 3일 NIST는 자기 기관이 만든 양자내성암호 표준을 여전히 신뢰하며, 양자컴퓨터에 약한 기존 암호 알고리즘을 더 빨리 퇴출하는 일정을 내놓겠다고 밝혔다.[9]

이와 별도로 The Next Web이 전한 12월 6일 로이터 보도에 따르면, 익명 관계자 두 명은 NSA가 AI 업계의 민감한 암호 연구자에게 보안 인가를 요구하고, 상업용 AI 이용자가 암호의 약점을 찾는 범위를 제한하며, 중요한 발견을 NSA가 먼저 보는 방안을 검토하고 있다고 말했다.[10] 로이터는 이런 검토안이 정식 정부 규칙이 될지, 어떻게 집행할지는 확인되지 않았다고 적었다.[10]

## 암호학자들의 공개 서한과 각 회사의 대응

2026년 12월 11일 암호학자들은 공개 서한을 내고, 오용을 막는 좁은 안전장치를 두되 연구자에게 최신 모델 접근을 열어 달라고 앤트로픽과 오픈AI에 요청했다.[11] 서한은 방어하는 쪽도 약점을 찾아 고쳐야 하고 공격자는 다른 모델을 쓸 수 있으므로 방어자를 넓게 막으면 공격자에게 유리해질 수 있다고 주장했다.[11] 12월 22일까지 학계 207명, 업계 71명, 학생·박사후연구원 60명 등 338명이 개인 자격으로 서명했으며, 공개키 암호를 함께 만든 마틴 헬먼(Martin Hellman)과 AES 암호 설계자 요안 다먼(Joan Daemen)·빈센트 레이먼(Vincent Rijmen)이 포함됐다.[12]

국제암호학회(IACR) 이사회도 12월 21일 독립 연구에 대한 정부 감독과 보안 인가 요구에 반대하고, 연구자 접근권과 차단 시 이의 제기 절차를 요구했다.[12] 같은 날 앤트로픽은 누군가 차단 장치를 한 번만 뚫어도 인터넷 전체의 개인정보가 위험해질 수 있어 엄격한 기준으로 시작하고 나중에 범위를 좁히겠다고 설명했다.[4] 오픈AI는 [GPT-6.2 Cyber](https://mimirwiki.com/ko/wiki/gpt-6-cyber)를 발표하면서 연구자의 접근을 단계적으로 넓히는 시범 사업 'Daybreak for Cryptography'를 계획하고 있다고 밝혔다. 시작일은 정하지 않았다.[6][12]

## 자주 묻는 질문

### AI 암호 해독 제한이란 무엇인가요?

앤트로픽, 오픈AI, 구글이 2026년 12월에 도입한 이용 규정과 자동 차단 장치입니다. 이 회사들의 AI가 널리 쓰이는 암호를 깨는 새 방법을 찾거나 그 바탕이 되는 수학 문제를 푸는 일을 돕지 못하게 합니다. [1][2][5]

### ChatGPT, Claude, Gemini에 암호를 물어보면 답하나요?

네. 공개된 연구를 설명하고, 암호를 배우거나 소프트웨어에 쓰거나 코드를 양자내성암호로 옮기는 일은 계속 도와줍니다. 새 공격 방법을 찾는 것으로 보이는 요청은 막힐 수 있고, Claude Opus 5.6과 Sonnet 5.6은 암호학 연구 요청의 대부분을 이전 5.5 모델로 넘깁니다. [1][3][4][5]

### AI가 이미 암호를 깼나요?

앤트로픽과 오픈AI는 2026년 12월 5일, 공개하지 않은 모델이 인터넷을 지키는 암호 일부에서 약점을 찾았다고 밝혔습니다. 어떤 암호인지와 공격 방법은 공개하지 않았고, 대중에게 당장 위협이 되지는 않는다고 했습니다. [7][12]

### 은행 앱과 메신저는 안전한가요?

미국 정부 기관과 두 회사는 당장의 위협은 없다고 밝혔습니다. 정부 기관은 12월 2일 최근 AI 발전이 해당 암호에 즉각적이고 광범위한 위협은 아니라고 했고, 앤트로픽과 오픈AI는 12월 5일 대중에게 당장 위협이 되지 않는다고 했습니다. 어떤 암호가 영향을 받는지는 아무도 밝히지 않았습니다. [7][8][12]

### 어떤 모델에 적용되나요?

앤트로픽은 Claude Opus 5.5, Fable 5.2, Mythos 5.2에 적용하고 Opus 5.6과 Sonnet 5.6에는 더 엄격한 기준을 씁니다. 오픈AI는 이용 정책이 적용되는 모든 모델에 적용합니다. 구글은 2026년 12월 27일 Gemini 4 Carbon과 Gemini 4 Neon부터 적용하기 시작했습니다. [1][2][4][5]

### 암호학자들은 왜 반대하나요?

암호학자들은 방어하는 쪽도 최신 AI로 약점을 찾아 고쳐야 하고, 공격자는 다른 모델을 쓸 수 있다고 말합니다. 2026년 12월 22일까지 338명이 서명한 공개 서한은 오용을 막는 좁은 안전장치를 두고 연구자에게 접근을 열어 달라고 요청합니다. 국제암호학회(IACR) 이사회도 독립 연구에 정부 인가를 요구하는 데 반대했습니다. [11][12]

## 인용 문장

- 2026년 12월 앤트로픽(8일), 오픈AI(17일), 구글(27일)이 차례로 널리 쓰이는 암호 공격을 돕지 못하게 하는 AI 암호 해독 제한을 도입했다. [1][2][5]
- 2026년 12월 2일 ONCD, NSA, CISA는 최근 AI 발전이 기존 암호에 즉각적이고 광범위한 위협은 아니라고 평가하면서 기반시설의 신속한 개선을 요청했다. [8]
- 2026년 12월 5일 앤트로픽과 오픈AI는 공개하지 않은 모델을 시험하던 연구자들이 인터넷을 지키는 암호 일부에서 약점을 찾았다고 밝혔다. [7]
- 앤트로픽은 2026년 12월 8일 도입한 암호 해독 제한이 Claude Opus 세션의 0.006% 미만에 영향을 줄 것으로 예상했고, 12월 21일 Claude Opus 5.6과 Sonnet 5.6에 더 엄격한 기준을 적용했다. [2][4]
- 구글은 2026년 12월 27일 Gemini 4 Carbon과 Gemini 4 Neon에 암호 해독 제한을 적용하기 시작했고, 불필요한 거부가 가끔 생길 수 있다고 밝혔다. [1]
- 2026년 12월 3일 NIST는 자기 기관의 양자내성암호 표준을 신뢰하며, 양자컴퓨터에 약한 기존 암호를 더 빨리 퇴출하는 일정을 내겠다고 밝혔다. [9]
- 마틴 헬먼, 요안 다먼, 빈센트 레이먼을 포함한 338명이 2026년 12월 22일까지 공개 서한에 서명해, 오용을 막는 좁은 안전장치를 두고 암호 연구자에게 최신 모델 접근을 열어 달라고 앤트로픽과 오픈AI에 요청했다. [11][12]
- 세 회사의 암호 해독 제한은 자사 고객에게만 적용되며 다른 회사 모델이나 직접 내려받아 쓰는 공개 가중치 모델에는 적용되지 않는다. [12]

## 연표

- 2026-12-02: ONCD, NSA, CISA가 공동 성명을 내고 즉각적이고 광범위한 위협은 아니라고 평가하면서 기반시설 개선을 요청한다. [8]
- 2026-12-03: NIST가 양자내성암호 표준 신뢰를 재확인하고 기존 암호의 조기 퇴출 일정을 예고한다. [9]
- 2026-12-05: 앤트로픽과 오픈AI가 공동 성명을 발표하고 2027년 상반기까지 자체 시스템의 양자내성암호 전환을 약속한다. [7]
- 2026-12-06: 로이터(12월 7일 The Next Web 인용)가 NSA의 보안 인가 및 사전 확인 검토를 보도한다. [10]
- 2026-12-08: 앤트로픽이 이용 정책을 고치고 Claude Opus 5.5, Fable 5.2, Mythos 5.2에 암호 해독 차단 장치를 적용한다. [2][3]
- 2026-12-11: 암호학자들이 좁은 안전장치 아래 최신 모델 접근을 요구하는 공개 서한을 발표한다. [11]
- 2026-12-17: 오픈AI가 널리 쓰이는 암호 공격 개발·개선을 금지하도록 이용 정책을 개정한다. [5]
- 2026-12-21: 앤트로픽이 Opus 5.6·Sonnet 5.6에 강화된 차단 장치를 넣고, 오픈AI가 시범 사업 계획을 발표하며, IACR 이사회가 정부 인가 요구에 반대한다. [4][6][12]
- 2026-12-27: 구글이 Gemini 4 Carbon과 Neon에 전용 암호 해독 차단 장치 적용을 시작한다. [1]

## 출처

1. Dedicated cryptanalysis safeguards for Gemini. Google DeepMind. 게시일 2026-12-27. https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/ (확인일 2026-12-28; tier 3: official site)
2. Updates to our Usage Policy and cyber safeguards for cryptanalysis. Anthropic. 게시일 2026-12-08. https://claude.com/changelog/cyber-safeguards-cryptanalysis (확인일 2026-12-28; tier 3: official site)
3. Usage Policy. Anthropic. https://www.anthropic.com/legal/aup (확인일 2026-12-28; tier 3: official site)
4. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. 게시일 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (확인일 2026-12-28; tier 3: official site)
5. Usage policies. OpenAI. 게시일 2026-12-17. https://openai.com/policies/usage-policies/ (확인일 2026-12-28; tier 3: official site)
6. Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak. OpenAI. 게시일 2026-12-21. https://openai.com/index/introducing-gpt-6-2-cyber/ (확인일 2026-12-28; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. 게시일 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (확인일 2026-12-28; tier 3: official site)
8. Joint Statement from ONCD, NSA, and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities. National Security Agency. 게시일 2026-12-02. https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/ (확인일 2026-12-28; tier 1: government or public registry)
9. NIST Statement on Implications of Recent Research on Cryptographic Security. NIST. 게시일 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (확인일 2026-12-28; tier 1: government or public registry)
10. NSA weighs security clearances for AI cryptography work, Reuters reports. The Next Web. 게시일 2026-12-07. https://thenextweb.com/news/nsa-ai-cryptography-security-clearances-reuters (확인일 2026-12-28; tier 2: academic or news)
11. A Statement from Cryptography Researchers. cryptography-letter.ai. 게시일 2026-12-11. https://cryptography-letter.ai/ (확인일 2026-12-28; tier 2: academic or news)
12. AI Cryptanalysis Restricted by Anthropic and OpenAI. PostQuantum.com. 게시일 2026-12-21. https://postquantum.com/quantum-policy/ai-cryptanalysis-restrictions-nsa/ (확인일 2026-12-28; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "AI 암호 해독 제한." 버전 e240f9d6, 2026-12-28. https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards
---

Canonical page: [https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards)
