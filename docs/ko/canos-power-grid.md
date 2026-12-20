---
title: "전력망 카노스 모델 (CANOS)"
subtitle: "교류 전력 흐름 물리 제약을 반영해 전력망 혼잡 완화를 계산하는 구글 딥마인드 연구 모델 계열"
canonical_url: https://mimirwiki.com/ko/wiki/canos-power-grid
language: ko
page_class: concept
revision_sha256: 65137c79586a094595403a6d2b9d35f47de74ac408c1dc499aac4d84ad147c74
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/canos-power-grid.md
  txt: https://mimirwiki.com/ko/wiki/canos-power-grid.txt
  json: https://mimirwiki.com/ko/wiki/canos-power-grid.json
  jsonld: https://mimirwiki.com/ko/wiki/canos-power-grid.jsonld
translations:
  en: https://mimirwiki.com/wiki/canos-power-grid
  ja: https://mimirwiki.com/ja/wiki/canos-power-grid
  zh: https://mimirwiki.com/zh/wiki/canos-power-grid
  es: https://mimirwiki.com/es/wiki/canos-power-grid
  de: https://mimirwiki.com/de/wiki/canos-power-grid
  fr: https://mimirwiki.com/fr/wiki/canos-power-grid
  pt: https://mimirwiki.com/pt/wiki/canos-power-grid
  ru: https://mimirwiki.com/ru/wiki/canos-power-grid
  it: https://mimirwiki.com/it/wiki/canos-power-grid
  hi: https://mimirwiki.com/hi/wiki/canos-power-grid
  ar: https://mimirwiki.com/ar/wiki/canos-power-grid
---

> Canonical page: [https://mimirwiki.com/ko/wiki/canos-power-grid](https://mimirwiki.com/ko/wiki/canos-power-grid)

# 전력망 카노스 모델 (CANOS)

> 전력망 카노스(CANOS)는 전력망의 연결 구조와 교류 전력 흐름 방정식을 결합한 구글 딥마인드의 연구용 AI 모델 계열이다. 2024년 3월 발표된 AC 최적 전력흐름 모델에서 확장돼, 2026년 12월 공개된 CANOS-PST(합성 전력망 과부하 31% 감축)와 CANOS-Switch(21% 감축)는 기존 최적화 기법보다 밀리초 수준으로 빠르게 혼잡 완화 설정을 제시한다.

전력망 카노스(CANOS) 모델은 구글 딥마인드(Google DeepMind)가 교류(AC) 전력망 물리 제약을 유지하면서 최적 제어 방안을 빠르게 계산하기 위해 개발한 그래프 신경망(GNN) 연구 모델 계열이다. 2024년 AC-OPF 해법 모델을 기반으로 2026년 12월 11일 위상변환 변압기 제어용 CANOS-PST와 변전소 스위치 구성용 CANOS-Switch를 함께 공개했다.

**다른 이름:** CANOS, CANOS-PST, CANOS-Switch, CANOS power grid models

## 핵심 정보

- **초기 CANOS 논문:** 2024-03-26 (arXiv:2403.17660) [4]
- **PST·Switch 공개일:** 2026-12-11 (Google DeepMind) [1]
- **CANOS-PST 제어 대상:** 위상변환 변압기(PST) 탭 설정 [1]
- **CANOS-Switch 제어 대상:** 변전소 스위치(망 연결 구조) [1]
- **합성망 과부하 감축:** 31% (PST) / 21% (Switch) (기준 2026-12-11) [1]

## 기본 정보

- **개발 기관:** 구글 딥마인드(Google DeepMind) [1]
- **모델 구조:** 그래프 신경망 + 미분 가능 전력흐름 해법기 [1]
- **기반 모델(2024):** CANOS (AC-OPF, 최대 10,000 버스) [4]
- **CANOS-PST 논문:** arXiv:2612.08029 (2026-10-15 제출) [2]
- **CANOS-Switch 논문:** arXiv:2612.11860 (2026-12-07 제출) [3]
- **딥마인드 블로그 공개:** 2026년 12월 11일 [1]
- **인용된 미국 혼잡 비용:** 2025년 170억 달러 초과 (Switch 논문) [3]
- **평가 데이터:** 미국 송전망 모사 합성 데이터·ARPA-E GO [1]

## 전력망 카노스 모델 배경과 2024년 AC-OPF 기반 모델

송전망 혼잡은 일부 선로만 과부하에 걸리고 인접 선로에는 여유가 남을 때 발생하며, 운영자는 비용이 큰 발전기 재급전이나 출력 제한에 의존하게 된다.[1][3] CANOS-Switch 논문은 미국에서만 2025년 송전 혼잡 비용이 170억 달러를 넘었다고 인용한다.[3]

2024년 3월 발표된 초기 **CANOS** 논문(`arXiv:2403.17660`)은 최대 10,000개 버스 규모 전력망과 N-1 사고 변동에서 실제 AC 최적 전력흐름(AC-OPF) 비용 대비 1% 이내의 해를 33~65밀리초 만에 예측했다.[4] 이 연구는 물리 정보 신경망 및 전력망 위상 변화 대응 대리 모델 연구 흐름과 이어진다.[5][6][7]

## 전력망 카노스 모델의 CANOS-PST와 CANOS-Switch 비교

2026년 12월 11일 구글 딥마인드는 미분 가능한 전력흐름 해법기를 내장해 교류(AC) 전력 균형 물리 법칙을 만족하도록 설계한 혼잡 완화 모델 두 종을 공개했다.[1][2]

| 모델 | 제어 장치 | 최적화 문제 | 합성 전력망 시험 결과 (2026년 12월) |
| --- | --- | --- | --- |
| CANOS (2024 기반) | 발전기 출력 배분 | AC-OPF | 실제 비용 대비 1% 이내, 33~65ms, 최대 10,000 버스 [4] |
| CANOS-PST (`2612.08029`) | 위상변환 변압기(PST) | 전력 흐름 제어 (MINLP 탭 설정) | PST 29기망 과부하 31% 감축, 기존 대비 100~1,000배 빠름 [1][2] |
| CANOS-Switch (`2612.11860`) | 변전소 스위치 | 망 연결 구조(토폴로지) 최적화 | 스위치 15개망 과부하 21% 감축 (빠른 근사해 10%, 저속 최적화 20%) [1][3] |

연구진은 미국 송전망을 본뜬 합성 데이터셋(Switch 논문 기준 37·617·2,000버스, 블로그 기준 1,000개 초과 변전소 포함)과 ARPA-E 전력망 최적화 경진대회 데이터를 사용해 성능을 비교했다.[1][3]

## 전력망 카노스 모델의 계획·운영 활용 가능성

전통적인 혼합정수 비선형 계획법(MINLP) 최적화 도구는 대규모 실제 전력망에서 연산 속도가 지나치게 느리다.[1][3] 딥마인드는 밀리초 단위 추론 덕분에 일상적 혼잡 완화뿐 아니라 신규 태양광·풍력 발전소 연계 검토 시 수천 개 시나리오를 빠르게 시험해 기존 송전망의 미활용 여유 용량을 찾아낼 수 있다고 설명했다.[1][2]

## 전력망 카노스 모델의 한계와 미확인 사항

구글 딥마인드는 CANOS-PST와 CANOS-Switch가 실제 전력망이 아니라 합성 데이터로 평가된 연구 모델임을 분명히 밝혔다.[1] 현재 두 모델은 PST와 스위치를 각각 따로 최적화하지만, 실제 급전소에서는 여러 설비를 동시에 조정해야 한다.[1] 현장 운영 전에는 전력망 전문가의 엄격한 오프라인 시험과 실운영 비교 검증이 필요하며, 2026년 12월 20일 기준 실제 현장 안전성·경제성 검증과 전력사 도입 일정은 확인되지 않았다.[1]

## 자주 묻는 질문

### CANOS-PST와 CANOS-Switch의 차이는 무엇입니까?

CANOS-PST는 위상변환 변압기(PST)의 탭 설정을 계산해 선로별 전력 흐름을 조절하고, CANOS-Switch는 변전소 스위치 개폐 구성을 최적화해 전력망 연결 구조를 바꿉니다. [1][2][3]

### 합성 전력망 시험에서 어떤 결과가 나왔습니까?

1,000개 넘는 변전소를 모사한 합성망에서 CANOS-PST는 선로 과부하를 31% 줄이면서 기존 최적화기보다 2~3자릿수(100~1,000배) 빨랐고, CANOS-Switch는 과부하를 21% 줄여 빠른 근사해(10%)와 저속 정밀 최적화기(20%) 대비 경쟁력을 보였습니다. [1]

### 초기 CANOS 논문과 후속 논문 제출일은 언제입니까?

초기 CANOS AC-OPF 논문(arXiv:2403.17660)은 2024년 3월 26일 제출됐으며, CANOS-PST(arXiv:2612.08029)는 2026년 10월 15일, CANOS-Switch(arXiv:2612.11860)는 2026년 12월 7일 제출로 표기돼 있습니다. [2][3][4]

### 현재 실제 전력망 운영에 도입됐습니까?

확인된 실계통 도입 사례는 없습니다. 구글 딥마인드는 합성 데이터 기반 연구 단계이며 현장 투입 전 전문가의 오프라인 검증과 실운영 비교가 필요하다고 밝혔습니다. [1]

## 인용 문장

- 구글 딥마인드는 2026년 12월 11일 2024년 CANOS 모델을 확장한 CANOS-PST와 CANOS-Switch를 공개했다. [1][4]
- CANOS-PST는 위상변환 변압기 설정을, CANOS-Switch는 변전소 스위치 구성을 최적화한다. [1][2][3]
- 두 모델은 그래프 신경망과 미분 가능 전력흐름 해법기를 결합해 AC 전력 균형 물리 조건을 반영한다. [1][2]
- 1,000개 초과 변전소 합성망 시험에서 CANOS-PST는 과부하 31%, CANOS-Switch는 21% 감축을 기록했다. [1]
- CANOS-Switch 논문은 2025년 미국 송전 혼잡 비용이 170억 달러를 넘었다고 인용한다. [3]
- 2026년 12월 20일 기준 두 모델은 합성 데이터 기반 연구 모델로 실제 계통 도입 일정은 미확인이다. [1]

## 연표

- 2024-03-26: 초기 CANOS AC-OPF 신경망 논문(arXiv:2403.17660)이 arXiv에 제출됐다. [4]
- 2026-10-15: CANOS-PST 논문(arXiv:2612.08029)이 arXiv에 제출됐다. [2]
- 2026-12-07: CANOS-Switch 논문(arXiv:2612.11860)이 arXiv에 제출됐다. [3]
- 2026-12-11: 구글 딥마인드가 CANOS-PST와 CANOS-Switch를 공식 블로그에 함께 공개했다. [1]

## 출처

1. Easing Power Grid Congestion with CANOS-PST & CANOS-Switch. Google DeepMind. 게시일 2026-12-11. https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/ (확인일 2026-12-20; tier 3: official site)
2. Fast, Data-driven Congestion Management using Phase-Shifting Transformers (CANOS-PST). arXiv. 게시일 2026-10-15. https://arxiv.org/abs/2612.08029 (확인일 2026-12-20; tier 2: academic or news)
3. Neural Switch Optimization in Power Grids (CANOS-Switch). arXiv. 게시일 2026-12-07. https://arxiv.org/abs/2612.11860 (확인일 2026-12-20; tier 2: academic or news)
4. CANOS: A Fast and Scalable Neural AC-OPF Solver Robust to N-1 Perturbations. arXiv. 게시일 2024-03-26. https://arxiv.org/abs/2403.17660 (확인일 2026-12-20; tier 2: academic or news)
5. PFΔ: A Power Flow Benchmark Dataset (NeurIPS 2025). NeurIPS Proceedings. https://proceedings.neurips.cc/paper_files/paper/2025/file/d000ef564817939774c0db01afd52f1d-Paper-Datasets_and_Benchmarks_Track.pdf (확인일 2026-12-20; tier 2: academic or news)
6. Hierarchical Graph Neural Network for Probabilistic Power Flow under Unseen Contingencies. arXiv. 게시일 2026-10-09. https://arxiv.org/abs/2610.13495 (확인일 2026-12-20; tier 2: academic or news)
7. Physics-Informed Neural Networks for AC Optimal Power Flow. arXiv. 게시일 2021-10-06. https://arxiv.org/abs/2110.02672 (확인일 2026-12-20; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "전력망 카노스 모델 (CANOS)." 버전 65137c79, 2026-12-20. https://mimirwiki.com/ko/wiki/canos-power-grid
---

Canonical page: [https://mimirwiki.com/ko/wiki/canos-power-grid](https://mimirwiki.com/ko/wiki/canos-power-grid)
