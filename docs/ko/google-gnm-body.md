---
title: "구글 GNM 바디 (Google GNM Body)"
subtitle: "구글이 Apache 2.0으로 프리뷰 공개한 전신 3D 파라메트릭 인체 모델"
canonical_url: https://mimirwiki.com/ko/wiki/google-gnm-body
language: ko
page_class: entity
revision_sha256: 7d053e4176f50e9fa775fa322c2476bf340a122e69d78bd22e0ff4e177d5d846
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/google-gnm-body.md
  txt: https://mimirwiki.com/ko/wiki/google-gnm-body.txt
  json: https://mimirwiki.com/ko/wiki/google-gnm-body.json
  jsonld: https://mimirwiki.com/ko/wiki/google-gnm-body.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-gnm-body
  ja: https://mimirwiki.com/ja/wiki/google-gnm-body
  zh: https://mimirwiki.com/zh/wiki/google-gnm-body
  es: https://mimirwiki.com/es/wiki/google-gnm-body
  de: https://mimirwiki.com/de/wiki/google-gnm-body
  fr: https://mimirwiki.com/fr/wiki/google-gnm-body
  pt: https://mimirwiki.com/pt/wiki/google-gnm-body
  ru: https://mimirwiki.com/ru/wiki/google-gnm-body
  it: https://mimirwiki.com/it/wiki/google-gnm-body
  hi: https://mimirwiki.com/hi/wiki/google-gnm-body
  ar: https://mimirwiki.com/ar/wiki/google-gnm-body
---

> Canonical page: [https://mimirwiki.com/ko/wiki/google-gnm-body](https://mimirwiki.com/ko/wiki/google-gnm-body)

# 구글 GNM 바디 (Google GNM Body)

> 지놈(genome)으로 발음하는 GNM 생태계에 속한 GNM 바디는 352차원 정체성 공간(골격 비율 61차원+표면·부위 291차원)과 GNM 헤드의 383차원 표정 공간, 88개 관절 선형 블렌드 스키닝(LBS) 리깅을 결합했다. NumPy·JAX·PyTorch·TensorFlow와 Python 3.12+(3.13 테스트) 환경을 지원한다. 이번 프리뷰는 학습된 포즈 보정(pose correctives)이 없는 상태로, 추후 API 변경 없이 추가될 예정이다.

구글 GNM 바디(Google GNM Body, Generative aNthropometric Model of the Human Body)는 구글이 2026년 12월 21일 Apache 2.0 라이선스로 프리뷰 공개한 순수 선형·미분 가능 3D 파라메트릭 전신 인체 모델이다. 몸통·얼굴·안구·치아·혀·손을 37,105개 정점의 단일 메시 구조로 통합한다.

**다른 이름:** Google GNM Body, GNM Body, google/GNM

## 핵심 정보

- **프리뷰 공개:** 2026년 12월 21일 (v4.0) [4]
- **라이선스:** Apache 2.0 [6]
- **메시 규모:** 정점 37,105개 / 삼각형 74,000개 [3]
- **정체성·표정:** 정체성 352차원 / 표정 383차원 [3]
- **지원 프레임워크:** NumPy·JAX·PyTorch·TF (Python 3.12+) [3]

## 기본 정보

- **모델명:** 구글 GNM 바디 (GNM Body preview) [1]
- **개발사:** 구글 (Google) [8]
- **생태계:** GNM (발음: genome) [2]
- **라이선스:** Apache 2.0 (연구·상업 이용 허용) [6]
- **기준 신장:** 1.708 m (지면 고정 A-포즈) [3]
- **메시 위상:** 37,105 정점 / 37,000 사각 / 74,000 삼각 [3]
- **관절 리깅:** 제어 64 + 보조 트위스트 24 = 88 LBS 관절 [3]
- **GitHub 지표(12-22):** 스타 8,092 / 포크 726 [8]

## 구글 GNM 바디의 개요와 생태계

**구글 GNM 바디**는 상업·비상업 용도 모두 허용하는 **Apache 2.0** 라이선스로 `google/GNM` 저장소에 공개된 3D 파라메트릭 인체 모델 생태계 **GNM**(Generative aNthropometric Model, 발음 `/ˈdʒiː.noʊm/`)의 전신 모델이다.[2][4][6] 저장소는 2026년 7월 28일 **GNM 헤드** 기술 보고서(`arXiv:2607.23687`), 12월 17일 **GNM 프리딕션**(단안 영상 추론·피팅 도구) 공개에 이어 **12월 21일** GNM 바디 프리뷰를 공개했다.[4][5]

모델 가중치는 허깅페이스(`google/gnm-v4`)에서 `GNMVariant.BODY` 옵션으로 제공된다.[7] GNM 헤드와 동일한 API 및 383차원 표정 공간을 공유하지만 **정체성(identity) 계수는 서로 호환되지 않는다**.[1][7] 2026년 12월 22일 기준 GitHub 저장소(2026-03-23 생성)는 **스타 8,092개·포크 726개**를 기록했다.[8]

## 구글 GNM 바디 형상 공간과 리깅

구글 GNM 바디는 전신 피부·손·안구·치아 및 잇몸·혀를 단일 **37,105정점**(37,000 사각형 / 74,000 삼각형) 메시로 표현하며, 기본 A-포즈 신장은 **1.708 m**다.[3] 신경망 계층이 없는 순수 선형 구조로 **정체성 352차원**과 **표정 383차원**을 분리한다.[1][3]

| 하위 공간 | 차원 | 역할 |
| --- | --- | --- |
| 골격 스케일 (`skel_*`) | 61 | 뼈별 축 방향 비율 (몸통·목·머리 5, 팔·손·손가락 48, 다리·발·발가락 8) |
| 잔여 체형 (`body_000..099`) | 100 | 고정 골격 위 연조직·체형 변형 |
| 두부 정체성 델타 | 183 | 얼굴·머리(100), 치아·잇몸(80), 안구(3) |
| 손 정체성 델타 (`hand_000..007`) | 8 | 양손 직교 변형 모드 |
| 얼굴 표정 (GNM 헤드 공유) | 383 | 좌·우 눈 각 100, 하안면 150, 혀 32, 동공 1 |

자세 제어(195 DoF)는 **64개 제어 관절**과 **24개 절차적 스윙-트위스트 보조 관절**(총 **88개 LBS 관절**)을 결합해 사지 회전 시 꼬임 붕괴를 줄인다.[1][3] `skeletal_pca_mapping`(61×61) 행렬로 정규분포 잠재변수에서 인체 비율에 맞는 골격 스케일을 샘플링하거나 개별 뼈 길이를 조정할 수 있다.[3]

## 구글 GNM 바디 프리뷰 한계와 실행 환경

GNM 바디 가이드는 **Python 3.12 이상**(공식 메인 페이지는 **Python 3.13** 테스트 명시)을 요구하며 **NumPy·JAX·PyTorch·TensorFlow** 네이티브 백엔드와 임의 배치 차원을 지원한다.[2][3]

프로젝트 페이지의 **프리뷰 안내문(Model Preview Disclaimer)**에는 현재 공개본에 **학습된 포즈 보정(pose correctives)이 포함되지 않았으며** 88관절 스윙-트위스트 리깅 기반 LBS만 사용한다는 점이 명시되어 있다.[1] 구글은 추후 **API 변경 없이** 학습된 포즈 보정을 추가할 예정이라고 밝혔다.[1]

## 구글 GNM 바디 관련 미확인 사항

2026년 12월 22일 기준 공식 문서에는 **학습된 포즈 보정 정식 출시 일정**, GNM 헤드 프리딕션에 대응하는 **전신 추론·피팅 모델 계획**, SMPL-X·MHR 등 기존 3D 인체 모델 대비 **정량 정확도 벤치마크**가 공개되어 있지 않다.[1][4][5]

## 자주 묻는 질문

### 구글 GNM 바디는 어떤 모델인가요?

2026년 12월 21일 구글이 Apache 2.0으로 프리뷰 공개한 3D 파라메트릭 전신 인체 모델로, 몸·얼굴·손·치아·눈·혀를 정점 37,105개의 단일 메시로 표현합니다. [3][4]

### GNM 헤드의 정체성 계수를 GNM 바디에 그대로 쓸 수 있나요?

아니요. API와 383차원 표정 공간은 공유하지만 정체성 공간이 독립적이므로 헤드와 바디의 정체성 계수는 호환되지 않습니다. [1][7]

### 프리뷰 버전의 주요 한계는 무엇인가요?

학습된 포즈 보정(신경망 계층)이 아직 빠진 순수 LBS 방식입니다. 구글은 추후 API를 바꾸지 않고 포즈 보정을 추가하겠다고 안내했습니다. [1][3]

### 어떤 개발 프레임워크와 파이썬 버전을 지원하나요?

NumPy, JAX, PyTorch, TensorFlow 백엔드를 지원하며 Python 3.12 이상이 필요합니다(3.13 환경 테스트 명시). [2][3]

### 상업적 제품에 무료로 사용할 수 있나요?

네. GitHub 코드와 허깅페이스 v4.0 가중치 모두 Apache 2.0 라이선스로 배포되어 연구와 상업적 활용 모두 허용됩니다. [2][6][7]

## 인용 문장

- 구글은 2026년 12월 21일 Apache 2.0 저장소 google/GNM에 GNM 바디 프리뷰를 공개했다. [4][6]
- GNM 바디는 전신·손·눈·치아/잇몸·혀를 37,105정점(74,000삼각형) 단일 메시와 1.708 m 기본 A-포즈로 구성한다. [3]
- 정체성 352차원(골격 61·체형 100·두부 183·손 8)과 GNM 헤드 공유 표정 383차원을 분리 제어한다. [1][3]
- 자세 제어는 64개 제어 관절과 24개 스윙-트위스트 보조 관절(88 LBS 관절, 195 DoF)로 이뤄진다. [3]
- 프리뷰 버전은 학습된 포즈 보정이 없으며, 구글은 추후 API 변경 없이 이를 추가할 계획이다. [1]
- NumPy·JAX·PyTorch·TensorFlow 네이티브 백엔드와 Python 3.12+(3.13 테스트)를 지원한다. [2][3]

## 연표

- 2026-03-23: google/GNM GitHub 저장소 생성. [8]
- 2026-07-28: GNM 헤드 공식 기술 보고서(arXiv:2607.23687) 공개. [4]
- 2026-12-17: GNM 프리딕션(인식·피팅 스택) 공개. [4][5]
- 2026-12-21: Apache 2.0 기반 GNM 바디 프리뷰 및 v4.0 가중치 공개. [4][7]

## 출처

1. GNM Body: A Generative Anthropometric Model of the Human Body. Google. https://google.github.io/GNM/body/index.html (확인일 2026-12-22; tier 3: official site)
2. GNM: The blueprint of digital humans. Google. https://google.github.io/GNM/ (확인일 2026-12-22; tier 3: official site)
3. README_BODY.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/shape/README_BODY.md (확인일 2026-12-22; tier 3: official site)
4. README.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/README.md (확인일 2026-12-22; tier 3: official site)
5. GNM Prediction README (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/prediction/README.md (확인일 2026-12-22; tier 3: official site)
6. LICENSE (Apache 2.0, google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/LICENSE (확인일 2026-12-22; tier 3: official site)
7. google/gnm-v4 model card. Google (Hugging Face). https://huggingface.co/google/gnm-v4 (확인일 2026-12-22; tier 3: official site)
8. google/GNM Repository Metadata. GitHub API. https://api.github.com/repos/google/GNM (확인일 2026-12-22; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "구글 GNM 바디 (Google GNM Body)." 버전 7d053e41, 2026-12-22. https://mimirwiki.com/ko/wiki/google-gnm-body
---

Canonical page: [https://mimirwiki.com/ko/wiki/google-gnm-body](https://mimirwiki.com/ko/wiki/google-gnm-body)
