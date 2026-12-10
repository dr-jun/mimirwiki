---
title: "세타 (웨이트 스페이스 랩스)"
subtitle: "학습된 신경망 가중치를 직접 압축·복원하도록 설계된 웨이트 스페이스 랩스의 트랜스포머 모델군"
canonical_url: https://mimirwiki.com/ko/wiki/weight-space-labs-theta
language: ko
page_class: entity
revision_sha256: 49eddb0f7e2f4632269e01fc63cd432fb2c6305b125c629a51c533a41c387f3a
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/weight-space-labs-theta.md
  txt: https://mimirwiki.com/ko/wiki/weight-space-labs-theta.txt
  json: https://mimirwiki.com/ko/wiki/weight-space-labs-theta.json
  jsonld: https://mimirwiki.com/ko/wiki/weight-space-labs-theta.jsonld
translations:
  en: https://mimirwiki.com/wiki/weight-space-labs-theta
  ja: https://mimirwiki.com/ja/wiki/weight-space-labs-theta
  zh: https://mimirwiki.com/zh/wiki/weight-space-labs-theta
  es: https://mimirwiki.com/es/wiki/weight-space-labs-theta
  de: https://mimirwiki.com/de/wiki/weight-space-labs-theta
  fr: https://mimirwiki.com/fr/wiki/weight-space-labs-theta
  pt: https://mimirwiki.com/pt/wiki/weight-space-labs-theta
  ru: https://mimirwiki.com/ru/wiki/weight-space-labs-theta
  it: https://mimirwiki.com/it/wiki/weight-space-labs-theta
  hi: https://mimirwiki.com/hi/wiki/weight-space-labs-theta
  ar: https://mimirwiki.com/ar/wiki/weight-space-labs-theta
---

> Canonical page: [https://mimirwiki.com/ko/wiki/weight-space-labs-theta](https://mimirwiki.com/ko/wiki/weight-space-labs-theta)

# 세타 (웨이트 스페이스 랩스)

> 세타(Theta)는 웨이트 스페이스 랩스가 2026년 12월 8일 MIT 라이선스로 공개한 200M·1B·3B 매개변수 규모의 신경망 가중치 기반 트랜스포머 오토인코더 모델군이다. 허깅페이스에서 선별한 공개 모델 5만 개(256가중치 토큰 약 1,700억 개)로 학습되었으며, 가중치를 2배 압축한 미분 가능 잠재 공간에서 모델 임베딩, 복원, 잠재 공간 최적화를 수행한다.

세타(Theta)는 웨이트 스페이스 랩스(Weight Space Labs)가 개발한 트랜스포머 변분 오토인코더(transformer variational autoencoder) 모델군으로, 학습된 신경망의 가중치(모델이 학습한 내부 숫자)를 압축 잠재 공간으로 표현하고 다시 기능하는 가중치로 복원한다. 2026년 12월 8일 MIT 라이선스로 200M·1B·3B 버전이 공개되었으며, Theta-3B는 허깅페이스(Hugging Face)의 선별된 공개 모델 5만 개로 학습되었다.

**다른 이름:** Theta, Theta-3B, Theta-1B, Theta-200M

## 핵심 정보

- **개발 주체:** Weight Space Labs(장크트갈렌대 협력) [1]
- **공개일:** 2026-12-08 [1]
- **공개 모델 규모:** Theta-200M, Theta-1B, Theta-3B [3]
- **학습 데이터:** 허깅페이스 선별 모델 5만 개(약 1,700억 토큰) [1]
- **라이선스:** MIT 라이선스 [2]

## 기본 정보

- **개발사:** Weight Space Labs(공동창업자 Damian Borth, Boris Knyazev) [4]
- **연구 협력:** 스위스 장크트갈렌대학교(University of St.Gallen) [1]
- **공개일:** 2026-12-08 [1]
- **공개 체크포인트:** Theta-200M, Theta-1B, Theta-3B [3]
- **아키텍처:** LAPE 결합 트랜스포머 변분 오토인코더(cVAE) [1]
- **토큰화 및 압축:** 토큰당 256가중치, 128차원 잠재 벡터(2배 압축) [1]
- **학습 표본:** 320만 개 이상 중 선별한 5만 개 모델(약 1,700억 토큰) [1]
- **라이선스:** MIT 라이선스(코드 및 체크포인트) [2]
- **배포 경로:** GitHub(weightspacelabs/theta), Hugging Face [2]

## 세타 개요와 가중치 공간 학습 배경

세타(Theta)는 2026년 설립된 스타트업 웨이트 스페이스 랩스(Weight Space Labs, 공동창업자 겸 CEO Damian Borth 장크트갈렌대 교수, CTO Boris Knyazev 몬트리올대 겸임교수)가 장크트갈렌대학교 연구진과 협력해 2026년 12월 8일 공개한 신경망 가중치 기반 파운데이션 모델군이다.[1][4] 웨이트 스페이스 랩스는 Lyceum, DCAI, Nebius의 연산 지원과 독일 SPRIND의 Next Frontier AI Challenge 자금을 받아 모델을 개발했으며, 코드(`wsl-theta`)와 체크포인트 3종(Theta-200M, Theta-1B, Theta-3B)을 MIT 라이선스로 GitHub와 Hugging Face에 공개했다.[2][3][4]

세타는 학습된 신경망의 가중치를 하나의 데이터 양식(modality)으로 다루는 가중치 공간 학습(Weight Space Learning) 연구 계보에 놓여 있다.[1][4] 직접적인 선행 연구로는 신경망 가중치를 순차적 토큰으로 임베딩하는 SANE(Schurholt 외, 2024년 6월 14일 arXiv 공개·ICML 2024 채택)과, 실험실 제작 모델 집단 대신 허깅페이스 같은 공개 저장소의 이질적 모델로 가중치 인코더를 학습할 수 있음을 보인 Falk 외(2025년 10월 2일 arXiv 공개)가 있다.[1][5][6] 이 선행 논문들은 기술적 배경에 해당하며 세타 자체의 수치 검증 근거는 아니다.[1]

## 세타 아키텍처, 가중치 토큰화와 LAPE

세타는 2,048개 가중치 토큰(창당 52만 4,288개 가중치) 단위로 처리하는 대칭형 프리-놈(pre-norm) 트랜스포머 변분 오토인코더(cVAE) 구조를 사용한다.[1] 각 가중치 행렬은 뉴런 단위(행 단위)로 256차원 가중치 토큰으로 분할되며 마지막 토큰이 채워지지 않으면 0으로 패딩한다. 이 방식에서 매개변수 2,560만 개 규모의 ResNet-50은 약 10만 개 토큰으로 변환된다.[1] 인코더는 256차원 가중치 토큰을 128차원 가우시안 잠재 벡터로 2배 압축하고, 디코더는 잠재 벡터를 다시 가중치로 복원한다.[1]

학습 데이터에 포함된 2,345개의 서로 다른 아키텍처 클래스를 수작업 대칭 구조 없이 처리하기 위해, 세타는 정현파 `[행, 열]` 위치 부호에 텐서의 이름과 형상(예: `blocks.0.mlp.fc1.weight`, `(1536, 384)`)을 텍스트 인코더로 임베딩해 결합하는 언어 보강 위치 임베딩(LAPE)을 도입했다.[1] 또한 모델 설명의 512차원 텍스트 임베딩을 적응형 층 정규화(AdaLN)로 디코더 블록에 조건화하되 학습 표본의 10%에서는 생략해 비조건 복원도 지원한다.[1]

## 세타 학습 데이터셋과 학습 규모

웨이트 스페이스 랩스는 2026년 11월 11일 기준 허깅페이스에 올라온 320만 개 이상의 모델 저장소에서 학습 데이터를 선별했다.[1] 메타데이터에 매개변수 수가 기재된 safetensors 형식 모델 93만 4,000개를 후보로 삼아 인기도, 독창성, 영향력, 문서화 수준의 4개 항목으로 품질 점수를 매겼으며, 중복 재업로드·양자화 체크포인트·200GB 초과 파일은 제외했다.[1]

최종 선별된 5만 개 모델(약 1,700억 개 가중치 토큰)은 텍스트, 비전, 비전-언어(VLM), 기타(음성·오디오·강화학습 정책·시계열 등) 4개 영역에 균형 배분되었으며, 공식 허깅페이스 파이프라인 작업 57종 중 55종을 포괄한다. 모델 크기의 중앙값은 2억 8,200만 매개변수이며 7B~70B 대규모 언어 모델(LLM) 체크포인트는 제외되었다.[1] 공동창업자들이 2026년 12월 9일 Nebius Science에 기고한 글에 따르면 각 백본은 단일 8xH100 GPU 노드에서 1,700억 토큰 기준 8만 스텝을 학습했고, Theta-3B는 FP8 정밀도로 약 9일 반이 소요되었다.[4]

## 세타 공개 평가 결과와 확인된 한계

웨이트 스페이스 랩스는 사전학습된 세타 체크포인트를 모델 임베딩, 2배 압축 가중치 복원 및 보정, 잠재 공간 최적화의 세 가지 과제로 평가했다.[1][3] 학습 모델 5만 개를 임베딩했을 때 별도 라벨 없이도 잠재 공간 내 최근접 이웃이 같은 영역(텍스트·비전·오디오 등)에 속한 비율은 94%였다.[1][4] 원본 평균 상위 1개 예측 정확도(top-1 accuracy)가 77.7%인 시각 분류 모델 6종을 대상으로 한 복원 시험에서 Theta-3B는 복원 직후 평균 55.0%, 잠재 공간 10회 보정(refinement) 후 65.3%를 기록했다(ImageNet ResNet-50은 원본 76.3% 대비 복원 직후 60.4%·보정 후 67.4%, ImageNet ViT-S는 원본 79.4% 대비 복원 직후 0.8%·보정 후 30.6%).[3]

가중치 대신 잠재 벡터에 Adam 최적화를 적용하는 잠재 최적화 시험에서 Theta-3B는 CIFAR-10 CNN(2.11배, 셸 제약 적용 시 Theta-200M 2.81배), CIFAR-10 소형 ViT(1.20배), Higgs MLP(1.24배) 3종 기준 기하평균 1.46배 적은 스텝으로 동일 정확도에 도달했다.[3] 저자들은 복원이 아직 무손실이 아니며, 모델 크기 확대에 따라 학습 속도 향상이 균일하게 커지지 않고, 가중치 공간 학습의 평가 벤치마크가 아직 분절되어 있다고 명시했다.[4] 대규모 언어 모델의 복원 품질, 실제 서비스 운용 비용, 독립 제3자의 외부 재현 결과는 확인되지 않았다.[1][3][4]

## 자주 묻는 질문

### 웨이트 스페이스 랩스의 세타(Theta)란 무엇인가요?

세타는 웨이트 스페이스 랩스가 2026년 12월 8일 MIT 라이선스로 공개한 200M·1B·3B 규모의 트랜스포머 변분 오토인코더 모델군입니다. 학습된 신경망의 가중치를 2배 압축한 잠재 공간으로 인코딩하고 다시 기능하는 가중치로 복원하도록 설계되었습니다. [1][2][3]

### Theta-3B는 어떤 데이터로 학습되었나요?

2026년 11월 11일 기준 허깅페이스의 320만 개 이상 공개 모델 중 품질 점수로 선별한 5만 개 모델(약 1,700억 개의 256가중치 토큰)로 학습되었으며, 텍스트·비전·비전-언어·기타 4개 영역을 포괄합니다. [1]

### 세타는 신경망을 성능 손실 없이 복원할 수 있나요?

아니요. 개발팀이 공개한 시각 분류 모델 6종(원본 평균 top-1 정확도 77.7%) 평가에서 Theta-3B는 복원 직후 55.0%, 잠재 공간 10회 보정 후 65.3%를 기록해 압축·복원 과정의 성능 손실이 존재합니다. [3][4]

### 세타는 서로 다른 신경망 구조를 어떻게 처리하나요?

가중치 행렬을 뉴런 단위 256차원 토큰으로 나눈 뒤, 행·열 위치 부호에 텐서 이름과 형상을 텍스트 인코더로 임베딩한 LAPE(language-augmented positional embedding)를 결합해 2,345개 아키텍처 클래스의 층 정보를 구분합니다. [1]

### 세타는 선행 연구 SANE, HuggingSANE과 어떤 관계가 있나요?

순차적 가중치 토큰 표현을 제시한 SANE(2024)과 공개 모델 허브의 이질적 모델로 가중치 인코더를 학습한 Falk 외(2025, HuggingSANE)를 직접 계승해, 5만 개 다영역 모델·30억 매개변수·변분 잠재 공간·텍스트 조건화로 확장한 모델입니다. [1][5][6]

## 인용 문장

- 웨이트 스페이스 랩스는 2026년 12월 8일 GitHub와 Hugging Face에 MIT 라이선스로 Theta-200M, Theta-1B, Theta-3B 체크포인트와 코드를 공개했다. [1][2][3]
- Theta-3B는 허깅페이스 320만 개 이상 저장소에서 선별한 5만 개 공개 가중치 모델(약 1,700억 개 256가중치 토큰)로 학습되었다. [1]
- 세타는 언어 보강 위치 임베딩(LAPE)을 결합한 트랜스포머 변분 오토인코더로 256차원 가중치 토큰을 128차원 잠재 벡터로 2배 압축한다. [1]
- 개발팀의 시각 분류 모델 6종(원본 평균 top-1 정확도 77.7%) 평가에서 Theta-3B는 복원 직후 55.0%, 잠재 공간 10회 보정 후 65.3%를 기록했다. [3][4]
- Theta-3B는 단일 8xH100 GPU 노드에서 FP8 정밀도로 약 9일 반 동안 1,700억 토큰 기준 8만 스텝을 학습했다. [4]
- 개발팀의 잠재 공간 최적화 평가에서 Theta-3B는 CIFAR-10 CNN, 소형 ViT, Higgs MLP 3종 기준 Adam 대비 기하평균 1.46배 적은 스텝으로 동일 정확도에 도달했다. [3]

## 연표

- 2024-06-14: Schurholt, Mahoney, Borth가 순차적 토큰 기반 가중치 공간 표현 기법 SANE 논문을 arXiv에 제출했다. [5]
- 2025-10-02: Falk 등이 허깅페이스 같은 공개 모델 허브의 이질적 모델로 가중치 표현을 학습하는 후속 논문을 arXiv에 제출했다. [6]
- 2026-12-08: 웨이트 스페이스 랩스가 Theta-200M, Theta-1B, Theta-3B 체크포인트와 코드를 MIT 라이선스로 GitHub와 Hugging Face에 공개했다. [1][2][3]
- 2026-12-09: 공동창업자 Damian Borth와 Boris Knyazev가 Nebius Science 기고문에서 FP8 학습 과정과 복원 손실 등 한계를 설명했다. [4]

## 출처

1. Introducing Theta. Weight Space Labs. 게시일 2026-12-08. https://weightspacelabs.ai/theta/ (확인일 2026-12-10; tier 3: official site)
2. GitHub - weightspacelabs/theta: Theta - a foundation model of neural networks. Weight Space Labs (GitHub). https://github.com/weightspacelabs/theta (확인일 2026-12-10; tier 3: official site)
3. weightspacelabs/theta-3B - Hugging Face. Weight Space Labs (Hugging Face). https://huggingface.co/weightspacelabs/theta-3B (확인일 2026-12-10; tier 3: official site)
4. Just Weight For It. Nebius Science (Damian Borth and Boris Knyazev). 게시일 2026-12-09. https://nebius.science/stories/theta-foundation-model (확인일 2026-12-10; tier 3: official site)
5. [2406.09997] Towards Scalable and Versatile Weight Space Learning. arXiv (Schurholt, Mahoney, Borth). 게시일 2024-06-14. https://arxiv.org/abs/2406.09997 (확인일 2026-12-10; tier 2: academic or news)
6. [2510.02096] Learning Model Representations Using Publicly Available Model Hubs. arXiv (Falk et al.). 게시일 2025-10-02. https://arxiv.org/abs/2510.02096 (확인일 2026-12-10; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "세타 (웨이트 스페이스 랩스)." 버전 49eddb0f, 2026-12-10. https://mimirwiki.com/ko/wiki/weight-space-labs-theta
---

Canonical page: [https://mimirwiki.com/ko/wiki/weight-space-labs-theta](https://mimirwiki.com/ko/wiki/weight-space-labs-theta)
