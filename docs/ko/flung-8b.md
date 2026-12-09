---
title: "플렁 8B"
subtitle: "128토큰 블록을 병렬로 여러 차례 정제해 텍스트를 생성하는 Black Forest Labs의 언어 흐름 모델"
canonical_url: https://mimirwiki.com/ko/wiki/flung-8b
language: ko
page_class: entity
revision_sha256: fe8ea6a22d272c028bee51c9afd1ff159705d57eb01539846d3a522e2032f765
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/flung-8b.md
  txt: https://mimirwiki.com/ko/wiki/flung-8b.txt
  json: https://mimirwiki.com/ko/wiki/flung-8b.json
  jsonld: https://mimirwiki.com/ko/wiki/flung-8b.jsonld
translations:
  en: https://mimirwiki.com/wiki/flung-8b
  ja: https://mimirwiki.com/ja/wiki/flung-8b
  zh: https://mimirwiki.com/zh/wiki/flung-8b
  es: https://mimirwiki.com/es/wiki/flung-8b
  de: https://mimirwiki.com/de/wiki/flung-8b
  fr: https://mimirwiki.com/fr/wiki/flung-8b
  pt: https://mimirwiki.com/pt/wiki/flung-8b
  ru: https://mimirwiki.com/ru/wiki/flung-8b
  it: https://mimirwiki.com/it/wiki/flung-8b
  hi: https://mimirwiki.com/hi/wiki/flung-8b
  ar: https://mimirwiki.com/ar/wiki/flung-8b
---

> Canonical page: [https://mimirwiki.com/ko/wiki/flung-8b](https://mimirwiki.com/ko/wiki/flung-8b)

# 플렁 8B

> 플렁 8B는 Black Forest Labs가 오픈소스 텍스트 약 1조 토큰으로 처음부터 학습해 2026년 12월 3일 비상업용 라이선스(CC-BY-NC-4.0)로 공개한 가중치 공개 모델이다. 한 번의 순전파에 1토큰씩 생성하는 자기회귀 모델과 달리 128토큰 블록을 병렬 디노이징하며, 개발팀 실험에서 순전파당 2~4토큰(조기 중단 시 최대 6.5토큰)을 보고했다.

플렁 8B(FLUNG 8B, FLUx + laNGuage)는 독일 블랙 포레스트 랩스(Black Forest Labs)가 2026년 12월 3일 공개한 언어 흐름 모델(language flow model)로, 변분 흐름 매칭을 이용해 128토큰 블록을 병렬로 여러 차례 정제하며 텍스트를 생성한다.

**다른 이름:** FLUNG 8B, FLUNG, 블랙 포레스트 랩스 FLUNG 8B

## 핵심 정보

- **개발사:** Black Forest Labs (독일) [1]
- **공개일:** 2026-12-03 (arXiv:2612.06003) (기준 2026-12-08) [4]
- **학습 방식:** 변분 흐름 매칭 (오픈소스 약 1조 토큰) [4]
- **블록·생성 속도:** 128토큰 블록 · 조기 중단 시 최대 6.5 tok/fwd (기준 2026-12-03) [1]
- **라이선스:** CC-BY-NC-4.0 (비상업용) (기준 2026-12-08) [6]

## 기본 정보

- **개발사:** Black Forest Labs [1]
- **공개일:** 2026-12-03 [1]
- **모델 구조:** 언어 흐름 모델 (변분 흐름 매칭) [4]
- **학습 데이터:** 오픈소스 텍스트 약 1조 토큰 [4]
- **블록 크기:** 128토큰 [1]
- **병렬 처리량(개발팀):** 순전파당 2~4토큰 (조기 중단 시 4.8~6.5) [1]
- **라이선스:** CC-BY-NC-4.0 [6]
- **논문·가중치:** arXiv:2612.06003 / Hugging Face [2]

## 플렁 8B의 작동 방식과 자기회귀 모델과의 차이

일반적인 자기회귀(autoregressive) 대형 언어 모델은 신경망 순전파(forward pass) 한 번에 토큰을 하나씩 순차적으로 출력한다.[1] 반면 독일 Black Forest Labs가 2026년 12월 3일 기술 보고서(`arXiv:2612.06003`)와 함께 공개한 플렁 8B(FLUNG 8B)는 오픈소스 텍스트 약 1조 토큰만으로 처음부터 학습한 변분 흐름 매칭(variational flow matching) 기반 언어 흐름 모델이다.[1][4]

텍스트 생성 시 플렁 8B는 128토큰 단위의 블록 전체를 병렬로 여러 단계 정제(디노이징)해 출력한다.[1] 개발팀은 동일 데이터·토크나이저·연산 예산의 1B 규모 통제 비교에서 흐름 모델이 이산 확산(discrete diffusion) 모델보다 병렬 디코딩 시 품질을 더 잘 유지했다고 보고했다.[1][4]

## 토큰/순전파(tok/fwd) 지표와 개발팀 벤치마크

개발팀이 제시한 토큰/순전파(tokens per forward pass, tok/fwd)는 신경망을 한 번 통과할 때 평균 몇 개의 토큰을 생성하는지를 재는 지표로, 일반 자기회귀 모델은 1 tok/fwd에 해당한다.[1] 플렁 8B는 128토큰 블록당 64단계에서 약 2 tok/fwd, 32단계에서 약 4 tok/fwd를 생성하며, 블록 출력이 안정화되면 일찍 멈추는 조기 중단(early stopping)을 적용하면 각각 4.8 tok/fwd와 최대 6.5 tok/fwd까지 높아지고 증류(distillation) 시 교사 모델 대비 순전파 횟수를 최대 13배 줄였다고 보고했다.[1][4]

개발팀 평가에서 플렁 8B는 수학·코드·지시 이행 영역에서 기존 오픈소스 이산 확산 모델과 대등하거나 앞서는 성능을 보였으며(GSM8K·코드에서 iLLaDA 8B와 대등·우위, MATH에서는 열위, MT-Bench에서는 LLaDA·Dream과 대등하나 LLaDA 1.5·iLLaDA 8B에는 열위), 별도 자기회귀 모델에서 초기 가중치를 가져오지 않고 처음부터 학습한 점이 특징이다.[1]

## 공개 가중치, 구성 파일과 라이선스 조건

Black Forest Labs는 2026년 12월 3~4일 Hugging Face(`black-forest-labs/flung-8b`)에 모델 카드, 가중치 파일, 설정 파일(`config.json`), 라이선스 문서를 공개했다.[2][3][5] 가중치는 비상업적 이용만 허용하는 크리에이티브 커먼즈 저작자표시-비영리 4.0 국제 라이선스(`cc-by-nc-4.0`)로 배포된다.[2][6]

## 미확인 사항

2026년 12월 8일 기준으로 개발팀 발표 외의 외부 독립 평가 환경에서의 생성 품질, 실제 하드웨어에서의 체감 지연 시간·추론 비용, 최적화된 자기회귀 모델 대비 실무상 이점은 확인되지 않았다.[1][4]

## 자주 묻는 질문

### 플렁 8B는 기존 자기회귀 언어 모델과 어떻게 다른가요?

자기회귀 모델이 순전파 1회당 1토큰을 순차 생성하는 것과 달리, 플렁 8B는 변분 흐름 매칭으로 학습돼 128토큰 블록을 병렬로 여러 단계 정제해 생성합니다. [1][4]

### 토큰/순전파(tok/fwd) 수치는 무엇을 측정하나요?

신경망 순전파 1회당 평균 출력 토큰 수를 뜻합니다. 개발팀 실험에서 플렁 8B는 128토큰 블록 기준 64단계 2 tok/fwd, 32단계 4 tok/fwd, 조기 중단 적용 시 최대 6.5 tok/fwd를 기록했습니다. [1]

### 플렁 8B 가중치는 상업적 서비스에 사용할 수 있나요?

아니요. Hugging Face 공식 저장소의 라이선스는 CC-BY-NC-4.0으로, 비상업적 연구 및 활용에만 허용됩니다. [2][6]

### 플렁 8B는 기존 자기회귀 모델을 이어서 학습한 것인가요?

아니요. 개발팀 논문과 블로그에 따르면 오픈소스 데이터 약 1조 토큰만을 사용해 변분 흐름 매칭으로 처음부터 학습했습니다. [1][4]

## 인용 문장

- Black Forest Labs는 2026년 12월 3일 언어 흐름 모델 플렁 8B와 기술 보고서 arXiv:2612.06003을 공개했다. [1][4]
- 플렁 8B는 오픈소스 텍스트 약 1조 토큰으로 변분 흐름 매칭을 이용해 처음부터 학습됐다. [4]
- 개발팀 실험에서 플렁 8B는 128토큰 블록을 병렬 정제해 64단계 2 tok/fwd, 32단계 4 tok/fwd, 조기 중단 적용 시 최대 6.5 tok/fwd를 보고했다. [1]
- 개발팀은 증류(distillation)를 통해 전체 모델 대비 순전파 횟수를 최대 13배 줄일 수 있다고 보고했다. [1][4]
- Hugging Face에 공개된 플렁 8B 가중치는 비상업용 CC-BY-NC-4.0 라이선스로 배포된다. [2][6]

## 연표

- 2026-12-03: Black Forest Labs가 플렁 8B 모델과 프리프린트 arXiv:2612.06003을 공개했다. [1][4]
- 2026-12-04: Hugging Face 저장소(black-forest-labs/flung-8b)에 가중치, config.json, CC-BY-NC-4.0 라이선스가 게시됐다. [3][5][6]

## 출처

1. FLUNG: Towards Training Your Language Flow Model from Scratch. Black Forest Labs. 게시일 2026-12-03. https://bfl.ai/research/flung (확인일 2026-12-08; tier 3: official site)
2. black-forest-labs/flung-8b Model Card. Black Forest Labs (Hugging Face). 게시일 2026-12-03. https://huggingface.co/black-forest-labs/flung-8b (확인일 2026-12-08; tier 3: official site)
3. black-forest-labs/flung-8b Repository Files. Black Forest Labs (Hugging Face). 게시일 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/tree/main (확인일 2026-12-08; tier 3: official site)
4. Towards Training Your Language Flow Model from Scratch (arXiv:2612.06003). Adnen Abdessaied et al. (arXiv). 게시일 2026-12-03. https://arxiv.org/abs/2612.06003 (확인일 2026-12-08; tier 2: academic or news)
5. config.json - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). 게시일 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/config.json (확인일 2026-12-08; tier 3: official site)
6. LICENSE (CC-BY-NC-4.0) - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). 게시일 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/LICENSE (확인일 2026-12-08; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "플렁 8B." 버전 fe8ea6a2, 2026-12-08. https://mimirwiki.com/ko/wiki/flung-8b
---

Canonical page: [https://mimirwiki.com/ko/wiki/flung-8b](https://mimirwiki.com/ko/wiki/flung-8b)
