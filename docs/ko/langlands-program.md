---
title: "랭글랜즈 프로그램"
subtitle: "정수론과 파동의 수학을 잇는 추측들과 2026년 증명 주장"
canonical_url: https://mimirwiki.com/ko/wiki/langlands-program
language: ko
page_class: concept
revision_sha256: 4f2c10a71191495e77a319299a4931f33660c326f4130b7a09e0716ba288d28c
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/ko/wiki/langlands-program.md
  txt: https://mimirwiki.com/ko/wiki/langlands-program.txt
  json: https://mimirwiki.com/ko/wiki/langlands-program.json
  jsonld: https://mimirwiki.com/ko/wiki/langlands-program.jsonld
translations:
  en: https://mimirwiki.com/wiki/langlands-program
  ja: https://mimirwiki.com/ja/wiki/langlands-program
  zh: https://mimirwiki.com/zh/wiki/langlands-program
  es: https://mimirwiki.com/es/wiki/langlands-program
  de: https://mimirwiki.com/de/wiki/langlands-program
  fr: https://mimirwiki.com/fr/wiki/langlands-program
  pt: https://mimirwiki.com/pt/wiki/langlands-program
  ru: https://mimirwiki.com/ru/wiki/langlands-program
  it: https://mimirwiki.com/it/wiki/langlands-program
  hi: https://mimirwiki.com/hi/wiki/langlands-program
  ar: https://mimirwiki.com/ar/wiki/langlands-program
---

> Canonical page: [https://mimirwiki.com/ko/wiki/langlands-program](https://mimirwiki.com/ko/wiki/langlands-program)

# 랭글랜즈 프로그램

> 랭글랜즈 프로그램은 로버트 랭글랜즈가 1967년에 시작한, 정수론과 파동의 수학을 잇는 추측 모음이며, 2026년 12월 익명의 저자가 그 일부를 증명했다고 주장하는 1,800만 줄짜리 코드를 공개했다. MIT 수학자 앤드루 서덜랜드가 컴퓨터로 코드를 검사하고 있다. 2026년 12월 29일 기준 검사 8개 중 5개가 통과했고 1개는 진행 중이며 2개는 파일이 너무 커서 판정이 나오지 않았다. 컴퓨터 검사를 통과해도 코드의 정의가 수학자들이 말하는 추측과 같은지는 따로 검증해야 한다.

랭글랜즈 프로그램은 정수의 성질을 다루는 수학과 파동을 다루는 수학을 잇는 대규모 수학 추측 모음이다. 추측은 참으로 믿지만 아직 증명되지 않은 명제를 뜻한다. 캐나다 수학자 로버트 랭글랜즈가 1967년 앙드레 베유에게 보낸 편지에서 이 프로그램을 시작했다. 수학계는 랭글랜즈 프로그램을 종종 수학의 대통일 이론이라고 부른다.

**다른 이름:** Langlands correspondence, Langlands reciprocity, Langlands conjectures, 랭글랜즈 대응, 랭글랜즈 추측

## 핵심 정보

- **제안자:** 로버트 랭글랜즈(Robert P. Langlands) [6]
- **시작 시점:** 1967년 (앙드레 베유에게 보낸 편지) [6]
- **연결 분야:** 정수론과 조화해석학 [5]
- **주요 수상:** 2018년 아벨상 [8]
- **증명 주장 규모:** 린(Lean) 코드 18,164,373줄 (2026년 12월 공개) [1]
- **MIT 컴퓨터 검사:** 8개 중 5개 통과, 1개 진행 중, 2개 판정 불가 (2026년 12월 29일 기준) (기준 2026-12-29) [1]

## 기본 정보

- **제안자:** 로버트 랭글랜즈 (프린스턴 고등연구소) [6]
- **시작 연도:** 1967년 [6]
- **관련 수학 분야:** 정수론, 조화해석학, 표현론, 기하학 [5]
- **핵심 대응 대상:** 갈루아 표현과 보형 형식 [5]
- **대표 연관 정리:** 페르마의 마지막 정리 (1994년 특수 경우로 증명) [5]
- **2018년 수상:** 로버트 랭글랜즈 아벨상 수상 [8]
- **2024년 성과:** 수학자 9명이 기하학적 랭글랜즈 추측을 증명 [9]
- **2026년 12월 저장소:** 깃허브 constantterm/gln (익명 저자) [2]
- **작성 언어:** 린(Lean v4.34.1, Mathlib 기반) [1]
- **코드 규모:** Lean 파일 129,496개, 18,164,373줄, 내보내기 파일 99.7 GB [1]
- **MIT 검사 현황:** 5개 통과, 1개 진행 중, 2개 판정 불가, 거부 0개 (기준 2026-12-29) [1]

## 랭글랜즈 프로그램은 무엇을 말하나

랭글랜즈 프로그램은 겉보기에 전혀 다른 수학의 두 분야를 서로 연결하는 추측 모음이다.[5][7] 정수론은 정수와 방정식의 성질을 다루는 분야다.[5][7] 조화해석학은 소리나 빛 같은 파동을 단순한 물결로 나누어 분석하는 분야다.[5][7] 랭글랜즈 프로그램은 정수론의 대상과 조화해석학의 대상이 서로 짝을 이룬다고 예측한다.[5][7]

정수론 쪽에는 갈루아 표현(Galois representation)이 놓이는데, 이는 방정식의 해를 서로 바꾸는 대칭을 숫자표로 나타낸 것이다.[5] 파동 쪽에는 보형 형식(automorphic form)이 놓이는데, 이는 파동의 개념을 넓힌 함수로, 입력을 일정하게 옮겨도 같은 값이 나온다.[5][7]

퀀타 매거진은 방정식 x³ - 2 = 0을 예로 들어 이 연결을 설명한다.[5] 이 방정식은 해가 3개이고 해를 서로 바꾸는 대칭이 6가지다.[5] 이 대칭을 나타내는 숫자가 모듈러 형식이라는 파동 함수의 계수에 그대로 나타난다.[5]

## 역사와 주요 성과

프린스턴 고등연구소(IAS) 명예교수인 로버트 랭글랜즈는 1967년 랭글랜즈 프로그램의 첫 구상을 내놓았다.[6][8] 랭글랜즈는 프랑스 수학자 앙드레 베유에게 보낸 17쪽짜리 편지 첫머리에서 자신의 아이디어를 "순수한 추측"으로 읽어 달라고 적었다.[6]

| 연도 | 사건 |
| --- | --- |
| 1967 | 당시 30살이던 로버트 랭글랜즈가 앙드레 베유에게 17쪽짜리 편지를 보낸다.[6][9] |
| 1994 | 앤드루 와일스가 이런 대응의 한 경우를 이용해 페르마의 마지막 정리를 증명한다.[5] |
| 2018 | 로버트 랭글랜즈가 표현론과 정수론을 연결한 공로로 아벨상을 받는다.[8] |
| 2024 | 수학자 9명이 합해서 800쪽이 넘는 논문 다섯 편으로 기하학적 랭글랜즈 추측을 증명한다.[9] |
| 2026 | 12월 말 익명의 깃허브 저자가 GL_n에 대한 랭글랜즈 상호성을 증명했다고 주장하는 린(Lean) 코드를 공개한다.[1][2] |

## 2026년 12월에 나온 증명 주장

2026년 12월 말 깃허브 계정 `constantterm`이 `gln` 저장소를 공개했고, README 파일에는 저자가 "anonymous"라고만 적혀 있다.[2] 더 디코더는 이 코드를 인공지능의 도움을 받은 랭글랜즈 프로그램 일부의 증명안이라고 소개했다.[3] 저자는 증명 단계가 규칙에 맞는지 컴퓨터가 검사하게 해 주는 프로그래밍 언어 린(Lean)으로 코드를 작성했다.[4]

이 저장소는 수체 위의 GL_n에 대한 랭글랜즈 상호성, 라마누잔 추측과 셀베르그 추측, 그랜드 리만 가설 등 29개 주요 결과를 증명했다고 주장한다.[2][4] 그랜드 리만 가설은 리만 가설을 더 넓은 함수들로 확장한 추측이다.[4] 수체는 분수에 방정식의 해를 더해 넓힌 수의 모임이다.[5] GL_n은 되돌릴 수 있는 n×n 숫자표(행렬)의 모임이다. 29개 결과 중 5개는 앞의 결과를 다시 적거나 묶은 것이며, 저자는 보통 수학 문장으로 쓴 논문은 함께 내지 않았다.[4]

| 항목 | 규모 |
| --- | --- |
| Lean 파일 수 | 129,496개[1] |
| 코드 줄 수 | 18,164,373줄[1] |
| 증명 대상 문장 | 3,858개 (주요 29개, 보조 3,829개)[1] |
| 정의 코드 줄 수 | 37,779줄[1] |
| 내보낸 증명 파일 | 99.7 GB (압축 해제 기준)[1] |

## 컴퓨터 검사로 알 수 있는 것

MIT 수학자 앤드루 서덜랜드는 외부 네트워크를 끊은 별도 컴퓨터에서 `constantterm/gln`에서 내보낸 증명 파일을 따로 검사하고 있다.[1] 2026년 12월 29일 15시 31분(UTC) 기준 검사 8개 중 5개가 통과했고 1개는 진행 중이며 2개는 파일이 너무 커서 판정이 나오지 않았다.[1]

| 검사 항목 | 결과 |
| --- | --- |
| Challenge export | 통과[1] |
| comparator | 진행 중[1] |
| con-leche comparison | 통과[1] |
| con-ron comparison | 판정 불가 (파일 크기 초과)[1] |
| Lean paranoid kernel | 통과[1] |
| nanoda | 통과[1] |
| con-leche | 통과[1] |
| con-ron | 판정 불가 (파일 크기 초과)[1] |

여덟 가지 검사 가운데 증명을 거부한 검사는 없다.[1] `con-ron` 검사기는 앞부분 시험에서 전체 선언의 69%까지 받아들인 뒤 크기 한도에 걸렸다.[1]

서덜랜드는 컴퓨터 검사로는 저자가 과제 파일에 적은 문장을 코드가 증명하는지만 알 수 있다고 적었다.[1] 37,779줄의 정의가 수학자들이 말하는 표준 추측과 뜻이 같은지는 컴퓨터 검사가 답하지 못하는 별개의 문제다.[1]

## 왜 중요한가

수학자들은 랭글랜즈 프로그램을 종종 "수학의 대통일 이론"이라고 부른다.[5][6] 랭글랜즈 프로그램의 연결이 밝혀지면 한 분야의 결과로 다른 분야의 난제를 풀 수 있으며, 페르마의 마지막 정리가 대표적인 사례다.[5] 수학자들은 이런 연결을 이용해 소수의 성질에 관한 오래된 질문도 풀어 왔다.[6]

이론물리학자 안톤 카푸스틴과 에드워드 위튼은 2000년대에 기하학적 랭글랜즈 대응이 전기·자기 쌍대성과 이어진다는 것을 보였다.[5] 전기·자기 쌍대성은 특정 양자 이론에서 전기장과 자기장을 맞바꾸어도 같은 물리 현상이 되는 대칭이다.[5] 클레이 수학연구소는 랭글랜즈 프로그램이 현대 정수론의 핵심이 됐다고 소개한다.[10]

## 자주 묻는 질문

### 랭글랜즈 프로그램은 쉽게 말해 무엇인가요?

랭글랜즈 프로그램은 정수와 방정식을 다루는 수학과 소리·빛 같은 파동을 다루는 수학 사이에 깊은 짝이 있다고 예측하는 추측 모음입니다. 방정식 해의 대칭을 나타내는 갈루아 표현과 파동을 넓힌 함수인 보형 형식이 서로 대응한다는 아이디어가 핵심입니다. [5][7]

### 랭글랜즈 프로그램은 누가 시작했나요?

캐나다 수학자 로버트 랭글랜즈가 1967년 앙드레 베유에게 보낸 17쪽짜리 편지로 랭글랜즈 프로그램을 시작했습니다. 프린스턴 고등연구소 명예교수인 랭글랜즈는 이 공로로 2018년 아벨상을 받았습니다. [6][8]

### 랭글랜즈 프로그램은 증명됐나요?

아니요, 랭글랜즈 프로그램 전체는 아직 증명되지 않았습니다. 1994년 페르마의 마지막 정리에 쓰인 특수한 경우와 2024년 기하학적 랭글랜즈 추측처럼 일부만 증명됐습니다. 2026년 12월에 나온 익명 코드는 MIT 수학자가 검사하고 있습니다. [1][5][9]

### 깃허브 constantterm 코드는 랭글랜즈 프로그램에 대해 무엇을 증명했다고 주장하나요?

익명 깃허브 저장소 constantterm/gln은 린(Lean) 코드로 29개 주요 결과를 증명했다고 주장합니다. 이 주장에는 수체 위의 GL_n 랭글랜즈 상호성, 라마누잔·셀베르그 추측, 그랜드 리만 가설 등이 포함됩니다. 이 중 5개는 앞의 결과를 다시 적거나 묶은 것이며 설명 논문은 함께 나오지 않았습니다. [2][4]

### MIT는 랭글랜즈 프로그램 증명 주장 코드에서 지금까지 무엇을 확인했나요?

MIT 수학자 앤드루 서덜랜드는 2026년 12월 29일 15시 31분(UTC) 기준 컴퓨터 검사 8개 중 5개가 통과했고 1개가 진행 중이라고 밝혔습니다. 나머지 2개는 파일 크기 때문에 판정이 나오지 않았습니다. 서덜랜드는 코드 안 37,779줄의 정의가 표준 수학 추측과 같은지는 따로 확인해야 한다고 적었습니다. [1]

### 랭글랜즈 프로그램은 페르마의 마지막 정리와 어떻게 연결되나요?

앤드루 와일스는 1994년 타원곡선과 모듈러 형식을 잇는 랭글랜즈 계열의 특수 대응을 증명해 페르마의 마지막 정리를 풀었습니다. 이 대응이 성립하면서 페르마의 방정식에 반례가 존재할 수 없다는 결론이 도출됐습니다. [5]

## 인용 문장

- 캐나다 수학자 로버트 랭글랜즈는 1967년 앙드레 베유에게 보낸 17쪽짜리 편지에서 랭글랜즈 프로그램을 시작했다. [6][9]
- 랭글랜즈 프로그램은 정수론의 갈루아 표현과 조화해석학의 보형 형식 사이에 체계적인 대응 관계가 있다고 예측한다. [5][7]
- 앤드루 와일스는 1994년 타원곡선과 모듈러 형식을 잇는 랭글랜즈 계열의 특수 대응을 이용해 페르마의 마지막 정리를 증명했다. [5]
- 로버트 랭글랜즈는 표현론과 정수론을 연결한 공로로 2018년 아벨상을 받았다. [8]
- 수학자 9명은 합해서 800쪽이 넘는 논문 다섯 편으로 기하학적 랭글랜즈 추측을 증명했으며, 이 성과는 2024년 7월 보도됐다. [9]
- 2026년 12월 말 익명의 깃허브 계정 constantterm은 GL_n 랭글랜즈 상호성 등의 증명을 주장하는 129,496개 Lean 파일, 18,164,373줄 코드를 공개했다. [1][2]
- 2026년 12월 29일 15시 31분(UTC) 기준 MIT 수학자 앤드루 서덜랜드의 컴퓨터 검사에서는 8개 중 5개가 통과했고 1개가 진행 중이며 2개는 파일 크기 때문에 판정이 나오지 않았다. [1]

## 연표

- 1967: 로버트 랭글랜즈가 앙드레 베유에게 17쪽짜리 편지를 보내며 랭글랜즈 프로그램의 구상을 제시한다. [6][9]
- 2018-03-20: 노르웨이 과학문학한림원이 로버트 랭글랜즈를 2018년 아벨상 수상자로 발표한다. [6][8]
- 2024-07-19: 퀀타 매거진이 수학자 9명의 기하학적 랭글랜즈 추측 증명을 보도한다. [9]
- 2026-12-29: MIT 수학자 앤드루 서덜랜드가 익명 constantterm/gln 코드 검사 8개 중 5개 통과 현황을 공개한다. [1]

## 출처

1. Verification files for Lean proofs of Langlands reciprocity for GLn and related results. Andrew V. Sutherland, MIT. 게시일 2026-12-29. https://math.mit.edu/~drew/gln/ (확인일 2026-12-30; tier 2: academic or news)
2. GitHub - constantterm/gln. constantterm. https://github.com/constantterm/gln (확인일 2026-12-30; tier 3: official site)
3. Someone may have proved part of the "grand unified theory of mathematics" with AI. The Decoder. 게시일 2026-12-29. https://the-decoder.com/someone-may-have-proved-part-of-the-grand-unified-theory-of-mathematics-with-ai/ (확인일 2026-12-30; tier 2: academic or news)
4. Anonymous researcher posts 18M lines of math code, MIT checks claims. Interesting Engineering. 게시일 2026-12-30. https://interestingengineering.com/science/anonymous-researcher-18m-lines-math-code-mit-checks (확인일 2026-12-30; tier 2: academic or news)
5. What Is Math's Mysterious Langlands Program Really About?. Quanta Magazine. 게시일 2026-09-09. https://www.quantamagazine.org/what-is-maths-mysterious-langlands-program-really-about-20260909/ (확인일 2026-12-30; tier 2: academic or news)
6. Robert Langlands, Mathematical Visionary, Wins the Abel Prize. Quanta Magazine. 게시일 2018-03-20. https://www.quantamagazine.org/robert-langlands-mathematical-visionary-wins-the-abel-prize-20180320/ (확인일 2026-12-30; tier 2: academic or news)
7. A glimpse of the Laureate's work. The Abel Prize. https://abelprize.no/sites/default/files/2021-04/a_glimpse_of_the_Laureates_work_Abel_2018_.pdf (확인일 2026-12-30; tier 2: academic or news)
8. 2018: Robert P. Langlands. The Abel Prize. https://abelprize.no/abel-prize-laureates/2018 (확인일 2026-12-30; tier 2: academic or news)
9. Monumental Proof Settles Geometric Langlands Conjecture. Quanta Magazine. 게시일 2024-07-19. https://www.quantamagazine.org/monumental-proof-settles-geometric-langlands-conjecture-20240719/ (확인일 2026-12-30; tier 2: academic or news)
10. The Langlands Programme: Recent Trends, New Developments, and Applications. Clay Mathematics Institute. https://www.claymath.org/events/the-langlands-programme-recent-trends-new-developments-and-applications/ (확인일 2026-12-30; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "랭글랜즈 프로그램." 버전 4f2c10a7, 2026-12-30. https://mimirwiki.com/ko/wiki/langlands-program
---

Canonical page: [https://mimirwiki.com/ko/wiki/langlands-program](https://mimirwiki.com/ko/wiki/langlands-program)
