---
title: "에치드 (Etched)"
subtitle: "추론 전용 ASIC 반도체와 랙 단위 클러스터를 설계하는 미국 AI 칩 스타트업"
canonical_url: https://mimirwiki.com/ko/wiki/etched
language: ko
page_class: entity
revision_sha256: 4bae2ff5b4105062a38db91071cf32c41e59c0f962ee46b3fdcf659daa45fee8
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/etched.md
  txt: https://mimirwiki.com/ko/wiki/etched.txt
  json: https://mimirwiki.com/ko/wiki/etched.json
  jsonld: https://mimirwiki.com/ko/wiki/etched.jsonld
translations:
  en: https://mimirwiki.com/wiki/etched
  ja: https://mimirwiki.com/ja/wiki/etched
  zh: https://mimirwiki.com/zh/wiki/etched
  es: https://mimirwiki.com/es/wiki/etched
  de: https://mimirwiki.com/de/wiki/etched
  fr: https://mimirwiki.com/fr/wiki/etched
  pt: https://mimirwiki.com/pt/wiki/etched
  ru: https://mimirwiki.com/ru/wiki/etched
  it: https://mimirwiki.com/it/wiki/etched
  hi: https://mimirwiki.com/hi/wiki/etched
  ar: https://mimirwiki.com/ar/wiki/etched
---

> Canonical page: [https://mimirwiki.com/ko/wiki/etched](https://mimirwiki.com/ko/wiki/etched)

# 에치드 (Etched)

> 에치드는 TSMC N4P 공정 추론 칩(Sohu)과 랙 단위 프런티어 추론 클러스터를 개발하는 미국 AI 반도체 기업이다. 2026년 8월 210억 달러 기업가치 투자 유치 및 첫 랙 출하를 발표했으며, 12월 18일 오픈AI가 자사 모델이 에치드용 Kimi-K3 Gated MLA 커널을 28시간 만에 루프라인(roofline) 성능 상한의 97%까지 최적화했다고 밝혔다.

에치드(Etched)는 2022년 설립된 미국 캘리포니아 새너제이 소재 AI 반도체 기업으로, 추론 전용 칩과 랙 단위(rack-scale) 시스템을 설계한다. 2026년 8월 제인 스트리트(Jane Street)에 첫 랙을 출하하며 기업가치 210억 달러에 7억 달러 투자를 유치했다. 2026년 12월 18일 오픈AI가 에치드 하드웨어용 추론 커널 자동 최적화 실험 결과를 공개했다.

**다른 이름:** Etched, Etched.ai, 소후, Sohu

## 핵심 정보

- **설립 / 본사:** 2022년 / 미국 캘리포니아 새너제이 [4]
- **첫 랙 출하:** 2026-08-18 (Jane Street) [4]
- **최근 공개 기업가치:** 210억 달러 (7억 달러 유치, 2026.08) (기준 2026-08-18) [4]
- **반도체 공정:** TSMC N4P (4nm) [5]
- **12/18 Kimi-K3 커널:** 28시간 만에 루프라인 97% 도달 (기준 2026-12-18) [1]

## 기본 정보

- **기업명:** 에치드(Etched) [5]
- **설립 연도:** 2022년 [6]
- **공동창업자:** 개빈 우베르티, 크리스 주, 로버트 와첸 [7]
- **본사:** 3155 Olsen Dr, San Jose, CA [4]
- **주력 제품:** 프런티어 추론 클러스터·전용 칩(Sohu) [5]
- **공정 노드:** TSMC N4P (4nm) [5]
- **인력 규모:** 엔지니어 400명 이상 (기준 2026-12-20) [5]
- **기업가치(2026.08):** 210억 달러 (제인 스트리트 주도 7억 달러) (기준 2026-08-18) [4]
- **주요 고객·투자자:** Jane Street, Sequoia, a16z, SK하이닉스 [6]

## 에치드 개요와 추론 전용 하드웨어

에치드는 2022년 하버드 중퇴 출신 개빈 우베르티(Gavin Uberti), 크리스 주(Chris Zhu), 로버트 와첸(Robert Wachen) 등이 설립했으며(전 사이프레스 CTO 마크 로스 합류), 본사는 미국 캘리포니아주 새너제이(3155 Olsen Dr)에 있다.[4][6][7] 초기 대표 칩 '소후(Sohu)'는 TSMC 4나노(`N4P`) 공정 기반 트랜스포머 추론 전용 ASIC으로 알려졌다.[5][7]

로버트 와첸 COO는 2026년 7월 테크크런치(TechCrunch)에 에치드가 단품 칩이 아닌 랙 단위 전체 시스템을 판매하며 DeepSeek·Qwen 같은 전문가 혼합(MoE) 모델뿐 아니라 Mamba 같은 비트랜스포머 구조도 실행할 수 있다고 설명했다.[6] 공식 누리집 기준 2026년 초 TSMC N4P에서 A0 실리콘을 수령했고, [엔비디아](https://mimirwiki.com/ko/wiki/nvidia)·구글 TPU·브로드컴·[SK하이닉스](https://mimirwiki.com/ko/wiki/sk-hynix)·TSMC 출신 엔지니어 400명 이상이 10억 달러 규모 수요에 맞춘 랙 제품을 검증 중이다.[5]

## 에치드 투자 유치와 첫 랙 출하 이력

에치드는 2024년부터 2026년 사이 대규모 투자를 잇달아 유치했다.[4][6][7]

| 날짜 | 주요 이정표 | 규모·기업가치 | 주도·주요 투자자 |
| --- | --- | --- | --- |
| 2024-06-25 | 시리즈 A | 1.2억 달러 (누적 1억 2,536만 달러) | Primary Venture Partners, Positive Sum [7] |
| 2025-12 | 후속 라운드 | 5억 달러 / 가치 50억 달러 | TechCrunch 보도 [6] |
| 2026-07-23 | 시리즈 C | 3억 달러 / 가치 103억 달러 | Sequoia (a16z, SK하이닉스, Jane Street 참여) [6] |
| 2026-08-18 | 제인 스트리트 첫 랙 출하 | 7억 달러 / 가치 210억 달러 | Jane Street (Kleiner Perkins, Sequoia, a16z, Blackstone) [4] |

별도로 에치드 공식 누리집은 VentureTech Alliance 전략 투자를 포함한 미공개 4건의 투자로 8억 달러를 조달했다고 안내한다.[5]

## 에치드·오픈AI 2026년 12월 커널 최적화 실험

2026년 12월 18일 [오픈AI](https://mimirwiki.com/ko/wiki/openai)와 에치드는 학습 데이터에 없던 에치드 아키텍처·프로그래밍 모델 문서만으로 오픈AI 모델이 저수준 추론 연산 코드(커널)를 자동 작성·최적화한 협업 결과를 발표했다.[1][2]

| 대상 작업·커널 (2026-12-18) | 보고 수치 | 소요 시간·정확도 |
| --- | --- | --- |
| Kimi-K3 Gated MLA 커널 (신규 작성) | 루프라인 97% | 28시간, 코사인 유사도 >0.999 [1] |
| Kimi-K3 2.8T 칩당 프리필(prefill) 처리량 | +14.21% (엔지니어 최적화 대비) | 30시간, 코사인 유사도 >0.999 [1] |
| [딥시크](https://mimirwiki.com/ko/wiki/deepseek)-V3.1 671B 디코드(decode) | +27% (C=1), +49% (C=16), +116% (C=256) | KL 발산 ≤ 0.015 [1] |
| Kimi KDA 디코드 커널 (C=8) | +21.25% (엔지니어 기준 대비) | 기준 대비 개선 [1] |

루프라인(roofline)은 해당 칩의 연산력과 메모리 대역폭 한계를 바탕으로 특정 작업의 이론상 성능 상한을 추정한 값이다.[1][2] 토큰포스트(TokenPost)는 문샷 AI가 2026년 7월 공개한 2.8조 파라미터 모델 Kimi-K3의 단일 커널에 국한된 수치임을 짚었다.[2]

## 에치드 실험 한계와 미확인 사항

2026년 12월 18일 오픈AI·에치드 발표는 1세대 초기 하드웨어에서의 특정 연산 커널 최적화 실험 결과로, 전체 모델의 종단간 처리량 벤치마크와는 구분된다.[1][2] 2026년 12월 20일 기준 제3자의 독립 재현, 발표된 연산 이외의 다른 커널에 대한 일반화 효과, 양산 상용 제품의 실제 성능은 확인되지 않았다.[1][2][3]

## 자주 묻는 질문

### 에치드는 무엇을 만드는 기업입니까?

TSMC N4P 공정 기반 추론 전용 ASIC(초기명 Sohu)과 랙 단위 프런티어 추론 클러스터를 설계하는 미국 AI 반도체 기업입니다. 초기에는 트랜스포머 전용 칩으로 주목받았으나 회사는 MoE 모델과 Mamba 같은 비트랜스포머 구조도 실행할 수 있다고 설명합니다. [5][6][7]

### 2026년 12월 18일 오픈AI·에치드 협업 발표의 핵심은 무엇입니까?

오픈AI 모델이 학습 데이터에 없던 에치드 문서를 읽고 Kimi-K3 Gated MLA 커널을 28시간 만에 루프라인 상한의 97%까지 최적화했고, Kimi-K3 2.8T 프리필 처리량을 30시간 만에 14.21%, DeepSeek-V3.1 671B 디코드 성능을 동시성별 27~116% 끌어올렸다는 실험 결과입니다. [1][2]

### 루프라인 97%는 전체 AI 모델 속도가 이론 상한의 97%라는 뜻입니까?

아닙니다. 루프라인은 특정 연산의 이론상 성능 상한 추정치이며, 97% 수치는 에치드 하드웨어에서 Kimi-K3의 단일 Gated MLA 커널에 적용된 결과입니다. [1][2]

### 에치드의 최근 투자 유치와 출하 현황은 어떻습니까?

2026년 7월 기업가치 103억 달러에 3억 달러 시리즈 C 투자를 마감했고, 2026년 8월 18일 제인 스트리트에 첫 랙을 출하하며 210억 달러 가치로 7억 달러 투자를 유치했다고 발표했습니다. [4][6]

## 인용 문장

- 에치드는 2022년 설립된 미국 캘리포니아 새너제이 소재 추론 전용 AI 반도체·랙 시스템 기업이다. [4][5][6]
- 2026년 8월 18일 에치드는 제인 스트리트에 첫 랙을 출하하고 210억 달러 기업가치로 7억 달러 투자를 유치했다고 발표했다. [4]
- 2026년 7월 테크크런치는 에치드가 세쿼이아 주도로 103억 달러 가치에 3억 달러 시리즈 C를 마감했으며 SK하이닉스·제인 스트리트가 참여했다고 보도했다. [6]
- 2026년 12월 18일 오픈AI는 자사 모델이 에치드용 Kimi-K3 Gated MLA 커널을 28시간 만에 루프라인 상한의 97%로 최적화했다고 발표했다. [1][2]
- 오픈AI는 Kimi-K3 2.8T 프리필 처리량 +14.21%(30시간)와 DeepSeek-V3.1 671B 디코드 +27%(C=1), +49%(C=16), +116%(C=256) 개선을 보고했다. [1]
- 루프라인 97% 수치는 단일 커널 실험 결과이며 독립 재현과 상용 전체 모델 처리량은 미확인이다. [1][2]

## 연표

- 2022: 전용 AI 추론 칩 개발을 목표로 에치드가 설립됐다. [6][7]
- 2024-06-25: TSMC 4nm 기반 Sohu ASIC 개발을 위한 1억 2,000만 달러 시리즈 A를 마감했다. [7]
- 2026-07-23: 세쿼이아 주도로 기업가치 103억 달러에 3억 달러 시리즈 C를 마감했다. [6]
- 2026-08-18: 제인 스트리트에 첫 랙을 출하하고 210억 달러 가치로 7억 달러 투자를 유치했다. [4]
- 2026-12-18: 오픈AI와 에치드가 Kimi-K3 Gated MLA 커널 루프라인 97% 최적화 실험 결과를 공개했다. [1][2]

## 출처

1. From better models to faster inference with Etched. OpenAI. 게시일 2026-12-18. https://openai.com/index/faster-inference-with-etched/ (확인일 2026-12-20; tier 3: official site)
2. OpenAI Says Models Tuned Kimi-K3 Kernel to 97% of Roofline. TokenPost. 게시일 2026-12-18. https://www.tokenpost.com/news/technology/78607 (확인일 2026-12-20; tier 2: academic or news)
3. OpenAI models tune an Etched chip kernel to 97% of peak in 28 hours. Dealroom News. 게시일 2026-12-19. https://dealroom.co/news/183494-openai-models-tune-an-etched-chip-kernel-to-97-of-peak-in-28-hours/ (확인일 2026-12-20; tier 2: academic or news)
4. From Zero to One. Etched. 게시일 2026-08-18. https://www.etched.com/progress/from-zero-to-one (확인일 2026-12-20; tier 3: official site)
5. Etched. Etched. https://www.etched.com/ (확인일 2026-12-20; tier 3: official site)
6. AI chip startup Etched defies skeptics, hits $10.3B valuation from big-name investors. TechCrunch. 게시일 2026-07-23. https://techcrunch.com/2026/07/23/ai-chip-startup-etched-defies-skeptics-hits-10-3b-valuation-from-big-name-investors/ (확인일 2026-12-20; tier 2: academic or news)
7. Etched is building an AI chip that only runs one type of model. TechCrunch. 게시일 2024-06-25. https://techcrunch.com/2024/06/25/etched-is-building-an-ai-chip-that-only-runs-transformer-models/ (확인일 2026-12-20; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "에치드 (Etched)." 버전 4bae2ff5, 2026-12-20. https://mimirwiki.com/ko/wiki/etched
---

Canonical page: [https://mimirwiki.com/ko/wiki/etched](https://mimirwiki.com/ko/wiki/etched)
