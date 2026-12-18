---
title: "빌 추측 (Beal Conjecture)"
subtitle: "세 지수가 모두 3 이상인 양의 정수 거듭제곱 등식 x^i + y^j = z^k에서 세 밑이 공통 소인수를 가져야 한다는 정수론 추측"
canonical_url: https://mimirwiki.com/ko/wiki/beal-conjecture
language: ko
page_class: entity
revision_sha256: f23782748f9ee769b48530393382db9e151a69f8f4e73e0bd5864de5d9279399
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/beal-conjecture.md
  txt: https://mimirwiki.com/ko/wiki/beal-conjecture.txt
  json: https://mimirwiki.com/ko/wiki/beal-conjecture.json
  jsonld: https://mimirwiki.com/ko/wiki/beal-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/beal-conjecture
  ja: https://mimirwiki.com/ja/wiki/beal-conjecture
  zh: https://mimirwiki.com/zh/wiki/beal-conjecture
  es: https://mimirwiki.com/es/wiki/beal-conjecture
  de: https://mimirwiki.com/de/wiki/beal-conjecture
  fr: https://mimirwiki.com/fr/wiki/beal-conjecture
  pt: https://mimirwiki.com/pt/wiki/beal-conjecture
  ru: https://mimirwiki.com/ru/wiki/beal-conjecture
  it: https://mimirwiki.com/it/wiki/beal-conjecture
  hi: https://mimirwiki.com/hi/wiki/beal-conjecture
  ar: https://mimirwiki.com/ar/wiki/beal-conjecture
---

> Canonical page: [https://mimirwiki.com/ko/wiki/beal-conjecture](https://mimirwiki.com/ko/wiki/beal-conjecture)

# 빌 추측 (Beal Conjecture)

> OpenAI는 2026년 12월 14일 빌 추측을 증명했다고 주장하는 45쪽 원고('Beal's conjecture and primes of order three')와 Lean 형식 검증 코드를 공개했다. 12월 15일 MIT 수학자 앤드루 서덜랜드(Andrew Sutherland)는 Lean v4.34.1 샌드박스 빌드와 내보내기 검사가 통과했음을 공개 기록하면서도, Lean 증명이 논문 서술과 다르며 독립적인 수학계 동료 심사와 상금 절차는 남아 있다고 밝혔다.

빌 추측(Beal conjecture)은 양의 정수 x, y, z와 3 이상의 정수 지수 i, j, k가 x^i + y^j = z^k를 만족하면 x, y, z가 반드시 공통 소인수를 가져야 한다는 정수론 추측이다. 1993년 앤드루 빌(Andrew Beal)이 제안했고(1994년 티데만·자기어도 독립 제시) 페르마의 마지막 정리를 일반화하며, 동료 심사를 거친 증명이나 반례에 100만 달러 상금이 걸려 있다.

**다른 이름:** Beal Conjecture, Beal's Conjecture, 티데만-자기어 추측

## 핵심 정보

- **추측 명제:** x^i + y^j = z^k (i, j, k >= 3)이면 x, y, z의 최대공약수 > 1 [1]
- **제안 연도:** 1993년 앤드루 빌(1997년 공표), 1994년 티데만·자기어 [1]
- **빌 상금:** 동료 심사 증명 또는 반례에 100만 달러 [5]
- **2026년 12월 14일 원고:** OpenAI 45쪽 원고 및 github.com/openai/math Lean 검증 자료 (기준 2026-12-16) [1]
- **MIT 검증 현황:** Lean v4.34.1 샌드박스 빌드·내보내기 검사 통과 (12월 15일) (기준 2026-12-15) [4]

## 기본 정보

- **문제명:** 빌 추측 (Beal Conjecture) [1]
- **분야:** 정수론 (디오판토스 방정식) [1]
- **방정식:** x^i + y^j = z^k (양의 정수, i, j, k >= 3) [1]
- **제안:** 1993년 앤드루 빌 / 1994년 티데만·자기어 [1]
- **상금:** 100만 달러 (동료 심사 통과 증명·반례 요건) [5]
- **최근 공개 원고:** OpenAI (2026년 12월 14일, 45쪽 + Lean 코드) [1]
- **동료 심사 여부:** 독립 수학계 심사 미완료 (2026-12-16 기준) [6]

## 빌 추측의 정의와 페르마의 마지막 정리와의 관계

빌 추측은 양의 정수 x, y, z와 모두 3 이상인 정수 지수 i, j, k에 대해 x^i + y^j = z^k가 성립하면 x, y, z 세 수를 동시에 나누는 소수가 존재해야 한다는 명제다.[1][5] 달리 말하면 세 지수가 모두 3 이상일 때 서로소인 양의 정수 해는 존재하지 않는다.[1][5] 예를 들어 3^3 + 6^3 = 3^5(27 + 216 = 243)이나 2^3 + 2^3 = 2^4(8 + 8 = 16)에서는 세 밑이 각각 소인수 3과 2를 공유한다.[5]

세 지수가 모두 같은 특수한 경우(i = j = k >= 3)에는 페르마의 마지막 정리와 동치다.[1] 미국 은행가이자 아마추어 수학자인 앤드루 빌이 1993년 여름에 정식화해 1997년 상금(이후 100만 달러로 증액)과 함께 공표했으며, 1994년 로베르트 티데만과 돈 자기어도 같은 추측을 제시했다.[1][5][6]

## 2026년 12월 OpenAI 증명 원고와 주장 내용

2026년 12월 14일 OpenAI는 45쪽 분량의 원고 *Beal's conjecture and primes of order three*와 Lean 형식 검증 자료를 공개 저장소 `openai/math`에 올렸다.[1][2][3] 초록에서 OpenAI는 빌 추측 증명(및 이에 따른 페르마의 마지막 정리의 새로운 증명), 양의 정수에서의 나겔-융그렌(Nagell-Ljunggren) 방정식, 유리수에서의 부호 있는 카탈랑(Catalan) 방정식 해법을 제시했다고 밝혔다.[1] 원고는 3-full 정수의 서로소 합에서 차수 3인 소수의 상한을 핵심 단계로 다룬다.[1]

## MIT Lean 공개 검증 결과와 동료 심사 현황

12월 15일 MIT 수학자 앤드루 서덜랜드는 `openai/math` 커밋 `d8a83e95f278`(Lean v4.34.1)에 대한 공개 검증 현황을 게시하며 기계 검증된 Lean 모듈과 논문 원고의 검토 범위를 구분해 기록했다.[4]

| 검증 항목 | 공개 기록 현황 (2026-12-15~16) | 출처 |
| --- | --- | --- |
| 샌드박스 Lean 빌드 | 통과 (Lean v4.34.1, 194초, 오류 0·패닉 0) | [4] |
| 내보내기 검사기 | 초기 병렬 실행 시 메모리 초과 후 순차 재실행으로 통과(대규모 유한 커널 계산 의존) | [4] |
| 논문·Lean 정합성 | OpenAI 범위 문서상 Lean 증명은 동반 논문 원고의 증명과 상이함 | [4] |
| 독립 동료 심사 | 미완료 (AFP 인용 Omni 보도는 독립 수학자 검증 전임을 명시) | [6] |

## 빌 추측 확인 범위와 미확인 사항

이 문서는 OpenAI의 2026년 12월 14일 원고, `openai/math` 저장소 및 검증 안내, MIT 앤드루 서덜랜드의 12월 15일 검증 페이지, Maths Spelled Out 해설, AFP를 인용한 12월 16일 Omni 보도를 바탕으로 작성했다.[1][2][3][4][5][6]

2026년 12월 16일 현재 전체 논문 서술과 형식화 명제에 대한 독립적인 수학계 동료 심사 결과 및 빌 상금(Beal Prize) 심사 절차는 확인되지 않았다.[4][6]

## 자주 묻는 질문

### 빌 추측은 어떤 수학 문제인가요?

양의 정수 x, y, z와 3 이상의 정수 지수 i, j, k가 x^i + y^j = z^k를 만족하면 세 밑 x, y, z가 반드시 공통 소인수를 가져야 한다는 정수론 추측입니다. [1][5]

### 페르마의 마지막 정리와는 어떤 관계인가요?

세 지수가 모두 같은 경우(i = j = k >= 3)에 빌 추측은 페르마의 마지막 정리와 동치이므로 이를 일반화한 문제입니다. [1][4]

### OpenAI는 2026년 12월 14일 무엇을 공개했나요?

빌 추측 증명을 주장하는 45쪽 원고('Beal's conjecture and primes of order three')와 Lean 형식 검증 코드를 GitHub `openai/math` 저장소에 공개했습니다. [1][2][3]

### MIT 공개 검증에서 확인된 부분과 남은 과제는 무엇인가요?

MIT 앤드루 서덜랜드는 Lean v4.34.1 샌드박스 빌드와 순차 내보내기 검사가 통과했다고 기록했으나, Lean 증명이 동반 논문 원고와 다르고 대규모 유한 커널 계산에 의존하며 독립적인 수학계 동료 심사와 상금 심사는 아직 끝나지 않았습니다. [4][6]

## 인용 문장

- 빌 추측은 양의 정수 x, y, z와 3 이상의 정수 지수 i, j, k가 x^i + y^j = z^k를 만족하면 x, y, z가 공통 소인수를 가져야 한다는 정수론 추측이다. [1][5]
- 1993년 앤드루 빌이 제안하고(1994년 티데만·자기어도 제시) 페르마의 마지막 정리를 일반화한 이 추측에는 동료 심사를 거친 증명이나 반례에 100만 달러 상금이 걸려 있다. [1][5][6]
- OpenAI는 2026년 12월 14일 45쪽 증명 원고('Beal's conjecture and primes of order three')와 Lean 형식 검증 자료를 github.com/openai/math에 공개했다. [1][2][3]
- MIT 수학자 앤드루 서덜랜드는 2026년 12월 15일 OpenAI의 Lean v4.34.1 모듈이 샌드박스 빌드와 순차 내보내기 검사를 통과했다고 기록하면서도 Lean 증명이 논문 증명과 다르다고 명시했다. [4]
- 2026년 12월 16일 기준 OpenAI의 증명 주장은 독립적인 수학계 동료 심사나 빌 상금 심사를 완료하지 않았다. [6]

## 연표

- 1993: 앤드루 빌이 빌 추측을 정식화한다(1994년 티데만·자기어 독립 제시, 1997년 상금 공표). [1][5]
- 2026-12-14: OpenAI가 45쪽 원고 'Beal's conjecture and primes of order three'와 Lean 검증 자료를 github.com/openai/math에 공개한다. [1][2][3]
- 2026-12-15: MIT 앤드루 서덜랜드가 Lean v4.34.1 샌드박스 빌드 및 내보내기 검사 통과 결과와 논문과의 차이점을 공개 기록한다. [4]

## 출처

1. Beal's conjecture and primes of order three (Preprint PDF). OpenAI (via alphaXiv). 게시일 2026-12-14. https://www.alphaxiv.org/abs/2612.beals-conjecture-and-primes-of-order-three.pdf (확인일 2026-12-16; tier 2: academic or news)
2. openai/math Public Repository. OpenAI (GitHub). https://github.com/openai/math (확인일 2026-12-16; tier 3: official site)
3. Verification README: Beal's conjecture and primes of order three. OpenAI (GitHub). https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/verification/README.md (확인일 2026-12-16; tier 3: official site)
4. Beal's conjecture and Fermat's Last Theorem: verification status. Andrew Sutherland, Massachusetts Institute of Technology (MIT). 게시일 2026-12-15. https://math.mit.edu/~drew/beal/ (확인일 2026-12-16; tier 2: academic or news)
5. Beal conjecture. Maths Spelled Out. 게시일 2026-12-15. https://www.matweb.cz/en/beal-conjecture/ (확인일 2026-12-16; tier 2: academic or news)
6. Open AI pastar sig ha lost ett kant matteproblem igen. Omni (citing AFP). 게시일 2026-12-16. https://omni.se/openai-pastar-sig-ha-lost-ett-kant-matteproblem-igen/a/8PBp5d (확인일 2026-12-16; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "빌 추측 (Beal Conjecture)." 버전 f2378274, 2026-12-16. https://mimirwiki.com/ko/wiki/beal-conjecture
---

Canonical page: [https://mimirwiki.com/ko/wiki/beal-conjecture](https://mimirwiki.com/ko/wiki/beal-conjecture)
