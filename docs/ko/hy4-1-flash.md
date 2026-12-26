---
title: "텐센트 Hy4.1 플래시 (Hy4.1 Flash)"
subtitle: "텐센트 훈위안이 공개한 220B MoE·63.5B Engram 메모리·1M 컨텍스트 오픈웨이트 멀티모달 모델"
canonical_url: https://mimirwiki.com/ko/wiki/hy4-1-flash
language: ko
page_class: entity
revision_sha256: ecc6e15a89578f1ad621964c3d274f3e7378f4401f4f45a4922393396491bf63
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/ko/wiki/hy4-1-flash.md
  txt: https://mimirwiki.com/ko/wiki/hy4-1-flash.txt
  json: https://mimirwiki.com/ko/wiki/hy4-1-flash.json
  jsonld: https://mimirwiki.com/ko/wiki/hy4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hy4-1-flash
  ja: https://mimirwiki.com/ja/wiki/hy4-1-flash
  zh: https://mimirwiki.com/zh/wiki/hy4-1-flash
  es: https://mimirwiki.com/es/wiki/hy4-1-flash
  de: https://mimirwiki.com/de/wiki/hy4-1-flash
  fr: https://mimirwiki.com/fr/wiki/hy4-1-flash
  pt: https://mimirwiki.com/pt/wiki/hy4-1-flash
  ru: https://mimirwiki.com/ru/wiki/hy4-1-flash
  it: https://mimirwiki.com/it/wiki/hy4-1-flash
  hi: https://mimirwiki.com/hi/wiki/hy4-1-flash
  ar: https://mimirwiki.com/ar/wiki/hy4-1-flash
---

> Canonical page: [https://mimirwiki.com/ko/wiki/hy4-1-flash](https://mimirwiki.com/ko/wiki/hy4-1-flash)

# 텐센트 Hy4.1 플래시 (Hy4.1 Flash)

> 텐센트 Hy4.1 플래시(Hy4.1-flash)는 2026년 12월 24일 텐센트 훈위안이 오피스 편집·프론트엔드 개발·PC 조작 작업용으로 공개한 오픈웨이트 멀티모달 MoE 모델이다. 총 약 220B 파라미터(언어 백본 155.5B, Engram 63.5B, ViT 0.43B, DFly2.1 드래프터 0.85B), 토큰당 약 12B 활성, 1,048,576 토큰 문맥(OpenRouter 기준 최대 출력 65,536)을 지원한다. OpenRouter 기준 API 표준 단가는 100만 토큰당 입력 $0.07, 출력 $0.281, 캐시 읽기 $0.003이다. OSWorld 2.1 74.9%(+6.8p)는 텐센트 자체 발표로 독립 검증되지 않았다. 라이선스는 Apache-2.0이 아닌 Tencent Hy License 1.0이며, 연 매출 US$50M 또는 월간 활성 사용자(MAU) 1억 명을 넘는 MaaS 사업자는 별도 상업 라이선스가 필요하다(순수 내부 이용 예외).

텐센트 Hy4.1 플래시(Tencent Hy4.1 Flash, tencent/Hy4.1-flash)는 텐센트 훈위안(Tencent Hunyuan)이 2026년 12월 24일 공개한 오픈웨이트 멀티모달 혼합전문가(MoE) AI 모델이다. 텍스트와 이미지를 입력받아 텍스트를 출력하며, 총 약 2,200억(220B) 파라미터(Engram n-gram 메모리 63.5B 포함), 토큰당 약 12B 활성, 최대 1M 토큰 문맥을 지원하고 맞춤형 라이선스인 Tencent Hy License 1.0으로 배포된다.

**다른 이름:** Tencent Hy4.1 Flash, Hy4.1-flash, tencent/Hy4.1-flash

## 핵심 정보

- **개발사·공개일:** Tencent Hunyuan, 2026년 12월 24일 [7]
- **파라미터 구조:** 약 220B MoE (백본 155.5B + Engram 63.5B + ViT 0.43B + DFly2.1 0.85B), 활성 약 12B [5]
- **문맥·최대 출력:** 1M(1,048,576) 토큰 / 최대 출력 65,536 토큰(OpenRouter) [3]
- **API 표준 단가 (OpenRouter):** 입력 $0.07 / 출력 $0.281 / 캐시 읽기 $0.003 (100만 토큰당) (기준 2026-12-26) [3]
- **라이선스:** Tencent Hy License 1.0 (MaaS 매출 $50M 또는 MAU 1억 초과 시 별도 계약) [6]

## 기본 정보

- **모델명:** Tencent Hy4.1 Flash (tencent/Hy4.1-flash) [7]
- **개발사:** 텐센트 훈위안 (Tencent Hunyuan) [4]
- **공개일:** 2026년 12월 24일 [3]
- **입출력 형식:** 텍스트·이미지 입력 -> 텍스트 출력 [5]
- **파라미터 구성:** MoE 155.5B + Engram 63.5B + ViT 0.43B + DFly2.1 0.85B (합계 약 220B) [5]
- **활성 파라미터:** 텍스트 11.3B + 비전 0.43B (약 12B/토큰, 512개 중 16개 + 공유 1개) [5]
- **컨텍스트 길이:** 1,048,576 토큰 (vLLM 레시피 검증 예시 131,072 토큰) [1]
- **API 표준 단가:** 입력 $0.07 / 출력 $0.281 / 캐시 읽기 $0.003 (100만 토큰당) [3]
- **공식 양자화·빌드:** BF16, INT4(tencent/Hy4.1-flash-INT4), AngelSlim GGUF [8]
- **라이선스:** Tencent Hy License 1.0 (맞춤형, Apache-2.0 아님) [6]

## 공개 배경, 지원 형식 및 배포 생태계

텐센트 훈위안은 2026년 12월 24일 **텐센트 Hy4.1 플래시(`tencent/Hy4.1-flash`)**를 공개하며 기존 Hy4 flash의 문서 편집, 프론트엔드 개발, PC 조작(웹 탐색·양식 입력·파일 정리) 성능을 개선했다고 밝혔다.[3][5][7][11] 텍스트·이미지 입력과 텍스트 출력을 기본 지원하며, 추론 모드 켜기·끄기, 도구 호출, 구조화 출력을 지원한다.[3][5]

Hugging Face에는 BF16 가중치와 공식 INT4 양자화 모델(`tencent/Hy4.1-flash-INT4`), 커뮤니티 GGUF 빌드(`AngelSlim/Hy4.1-flash-GGUF`)가 공개되었고, **vLLM** 서빙 레시피와 **SGLang** 쿡북도 함께 제공된다.[1][2][8][9]

## 구조, Engram 메모리 및 로컬 서빙 요건

공식 GitHub `README.md`와 `config.json`에 따르면 언어 백본은 **42개 층**(밀집 피드포워드 1층 + MoE 41층, 은닉 크기 3,072, 어휘 크기 120,832)이며 층간 연결에 `iHC`(identity Hyper-Connections)를 사용한다.[5][10] Hy4 대비 핵심 변화로 **하이브리드 어텐션**(IndexPool 압축 희소 어텐션과 슬라이딩 윈도우 어텐션 1:3 교차), **LatentMoE**(라우팅 전문가 **512개 중 토큰당 16개 활성** + 공유 전문가 1개), **Engram n-gram 임베딩**(다중 헤드 해시 조회)을 제시한다.[5]

| 구성 요소 | 파라미터 | 역할 및 서빙 참고 사항 |
| --- | --- | --- |
| **언어 백본 (MoE)** | 155.5B | 42층(밀집 1 + MoE 41), 토큰당 **11.3B 활성** [5] |
| **Engram n-gram 메모리** | 63.5B | README 도입부 반올림 64B 표기; vLLM 기본 설정 시 **약 127GB 테이블을 호스트 RAM에 상주** [1][5] |
| **비전 인코더 (ViT)** | 0.43B | `SigLIP2-So400m-Patch16-Res512` 기반(이미지 입력 시 활성) [5] |
| **DFly2.1 드래프터** | 0.85B | KV 캐시와 희소 인덱스를 재사용하는 5층 투기적 디코딩 드래프터 [5] |

모델 자체는 **1,048,576 토큰** 문맥을 지원하지만, **vLLM 레시피**는 현재 서빙 예시의 최대 검증 문맥이 **`131,072` 토큰**이며 정식 vLLM wheel이 아닌 **전용 Docker 이미지(`vllm/vllm-openai:hy41-flash`)**가 필요하고 **127GB Engram 테이블**용 호스트 RAM을 GPU 메모리와 별도로 확보해야 한다고 안내한다.[1][10] `AngelSlim/Hy4.1-flash-GGUF`는 `Q4_K_M`(`156.79 GiB`, 전체 6.05 bpw / Engram 제외 5.27 bpw), `SPARK-4Bit`(`151.3 GiB`), `SPARK-4Bit-Fast`(`148.6 GiB`), `Q3_K`(`144.70 GiB`), `IQ2-AH`(`125.73 GiB`) 빌드를 수록한다.[9]

## API 가격과 텐센트 자체 발표 성능

**OpenRouter**(2026년 12월 26일 기준)에 등록된 `tencent/hy4.1-flash` 표준 API 단가는 Hy4 flash와 동일한 **100만 토큰당 입력 $0.07, 출력 $0.281, 캐시 읽기 $0.003**이다(일시 할인으로 Tencent Cloud `$0.035/$0.1405/$0.0015`, DeepInfra `$0.056/$0.2248/$0.0024` 표기 병행).[3][11] OpenRouter 기준 문맥은 `1,048,576` 토큰, 최대 출력은 **`65,536` 토큰**이다.[3]

GitHub `README.md`에서 **텐센트는 자체 평가**로 `WorkBuddy` 하네스를 강화학습 루프에 통합해 **`OSWorld 2.1` 과제 성공률 `74.9%`**(Hy4 flash 대비 **+6.8%포인트** 상승)를 달성했다고 발표했다.[5][11] Vals AI·Artificial Analysis 같은 독립 벤치마크의 제3자 검증 점수는 아직 확인되지 않았다.[11]

## Tencent Hy License 1.0 (Apache-2.0 아님)

Hy4.1 플래시는 Apache-2.0이나 MIT 라이선스가 아니다. 저장소의 `LICENSE` 파일은 **`Tencent Hy License, Version 1.0`**이 "Apache License, Version 2.0이 아니며 Apache Software Foundation의 승인·제휴를 받지 않았다"고 명시한다.[6]

**제10조(추가 상업 조건)**에 따라 제3자에게 원격 추론·미세조정 접근을 제공하는 **MaaS 사업자**는 아래 두 기준 중 하나라도 넘으면 별도 서면 라이선스(`hy_partners@tencent.com`)를 취득해야 한다:[6]

- **매출 기준(제10조 2항 가목):** 모델에서 발생한 수익 여부와 무관하게 연속 12개월 전 세계 총매출이 **US$50 million(5,000만 달러)** 상당액을 초과하는 경우.[6]
- **이용자 기준(제10조 2항 나목):** 제공하는 제품·서비스가 어느 달이든 **월간 활성 사용자(MAU) 1억 명**을 초과하는 경우.[6]

다만 **제10조 3항(내부 이용)**에 따라 모델·파생물·출력을 제3자에게 제공하지 않는 순수 내부 이용에는 제10조 2항이 적용되지 않는다.[6]

## 미확인 사항

2026년 12월 26일 기준 확인되지 않은 사항은 다음과 같다.

- **독립 벤치마크:** `OSWorld 2.1`(`74.9%`), 프론트엔드 성능, DFly2.1 가속 효과는 모두 텐센트 자체 자료 수치이며 제3자 독립 평가 결과는 확인되지 않았다.[5][11]
- **1M 풀 컨텍스트 서빙 사양:** 모델 자체는 1M 문맥을 지원하나 vLLM 공식 레시피 검증치는 `131,072` 토큰까지여서, 1M 전체 구동 시 메모리·지연 특성은 확인되지 않았다.[1]
- **프로모션 할인 기간:** OpenRouter에 표시된 제공사별 일시 할인(Tencent Cloud 50%, DeepInfra 20%)의 종료 시점은 명시되어 있지 않다.[3]

## 자주 묻는 질문

### 텐센트 Hy4.1 플래시는 Apache-2.0이나 MIT 라이선스인가요?

아닙니다. 맞춤형 라이선스인 Tencent Hy License 1.0을 사용하며, 연속 12개월 전 세계 매출 US$50M(5,000만 달러) 초과 또는 월간 활성 사용자(MAU) 1억 명을 넘는 MaaS 사업자는 별도 서면 계약을 맺어야 합니다. 단, 순수 내부 이용은 예외입니다. [6]

### API 사용 가격은 얼마인가요?

OpenRouter 기준 표준 단가는 100만 토큰당 입력 $0.07, 출력 $0.281, 캐시 읽기 $0.003으로 이전 Hy4 flash와 같습니다. 2026년 12월 26일 기준 일부 제공사는 일시 할인 요금도 함께 표시하고 있습니다. [3][11]

### 파라미터 수와 컨텍스트 길이는 어떻게 되나요?

총 약 220B(언어 백본 155.5B, Engram 63.5B, ViT 0.43B, DFly2.1 0.85B) 중 토큰당 약 12B(텍스트 11.3B + 비전 0.43B)가 활성화됩니다. 최대 문맥은 1M(1,048,576) 토큰이며, vLLM 서빙 레시피 검증 예시는 131,072 토큰입니다. [1][5][10]

### 로컬에서 구동하려면 어떤 메모리·파일이 필요한가요?

vLLM 기본 구성에서는 127GB Engram 테이블이 GPU 메모리와 별도로 호스트 RAM에 올라가며 전용 Docker 이미지(vllm/vllm-openai:hy41-flash)가 필요합니다. AngelSlim GGUF 양자화 빌드는 125.73GiB(IQ2-AH)에서 156.79GiB(Q4_K_M) 범위입니다. [1][9]

### OSWorld 2.1 74.9% 점수는 독립적으로 검증됐나요?

아닙니다. OSWorld 2.1 과제 성공률 74.9%(Hy4 flash 대비 +6.8p)는 텐센트 공식 GitHub README에 실린 자체 발표 수치이며, 독립 벤치마크 재현 결과는 아직 확인되지 않았습니다. [5][11]

## 인용 문장

- 텐센트 훈위안은 2026년 12월 24일 약 220B 파라미터(백본 155.5B, Engram 63.5B, ViT 0.43B, DFly2.1 0.85B, 활성 약 12B) 및 1,048,576 토큰 문맥의 Hy4.1 플래시를 공개했다. [5][7][10]
- OpenRouter 기준 표준 API 단가는 100만 토큰당 입력 $0.07, 출력 $0.281, 캐시 읽기 $0.003(최대 출력 65,536 토큰)이며 Hy4 flash와 동일하다. [3][11]
- 텐센트는 자체 평가로 OSWorld 2.1 성공률 74.9%(Hy4 flash 대비 +6.8p)를 발표했으나 독립 재현은 아직 확인되지 않았다. [5][11]
- vLLM 공식 레시피는 전용 Docker 이미지(vllm/vllm-openai:hy41-flash)가 필요하고 최대 131,072 토큰 검증 예시 및 기본 호스트 RAM 상주 127GB Engram 테이블을 안내한다. [1]
- Tencent Hy License 1.0은 Apache-2.0이 아니며, 연속 12개월 매출 US$50M 초과 또는 MAU 1억 명 초과 MaaS 사업자에게 별도 서면 라이선스를 요구한다(순수 내부 이용 예외). [6]

## 연표

- 2026-12-24: 텐센트 훈위안이 Tencent Hy License 1.0으로 Hy4.1 플래시(BF16·INT4)를 Hugging Face와 GitHub에 공개했다. [3][6][7][8]
- 2026-12-26: OpenRouter 표준 요금($0.07/$0.281/$0.003) 및 vLLM·SGLang·GGUF 배포 자료가 등록·유통되고 있다. [1][2][3][9]

## 출처

1. tencent/Hy4.1-flash vLLM Recipe. vLLM Recipes. https://recipes.vllm.ai/tencent/Hy4.1-flash (확인일 2026-12-26; tier 2: academic or news)
2. Hy4.1-flash Cookbook. SGLang Documentation. https://docs.sglang.io/cookbook/autoregressive/Tencent/Hy4.1-flash (확인일 2026-12-26; tier 2: academic or news)
3. Tencent: Hy4.1 flash - API Pricing & Providers. OpenRouter. 게시일 2026-12-24. https://openrouter.ai/tencent/hy4.1-flash (확인일 2026-12-26; tier 2: academic or news)
4. Tencent-Hunyuan/Hy4.1-flash (GitHub 저장소). GitHub (Tencent Hunyuan). https://github.com/Tencent-Hunyuan/Hy4.1-flash (확인일 2026-12-26; tier 3: official site)
5. Tencent-Hunyuan/Hy4.1-flash README.md. GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/README.md (확인일 2026-12-26; tier 3: official site)
6. Tencent-Hunyuan/Hy4.1-flash LICENSE (Tencent Hy License, Version 1.0). GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/LICENSE (확인일 2026-12-26; tier 3: official site)
7. tencent/Hy4.1-flash (모델 카드). Hugging Face (Tencent). 게시일 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash (확인일 2026-12-26; tier 3: official site)
8. tencent/Hy4.1-flash-INT4 (모델 카드). Hugging Face (Tencent). 게시일 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash-INT4 (확인일 2026-12-26; tier 3: official site)
9. AngelSlim/Hy4.1-flash-GGUF (GGUF 양자화 빌드). Hugging Face (AngelSlim). https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF (확인일 2026-12-26; tier 3: official site)
10. tencent/Hy4.1-flash config.json. Hugging Face (Tencent). https://huggingface.co/tencent/Hy4.1-flash/raw/main/config.json (확인일 2026-12-26; tier 3: official site)
11. Tencent gives developers a new office AI model at the same usage prices. Superpower Daily. 게시일 2026-12-24. https://superpowerdaily.com/posts/tencent-gives-developers-a-new-office-ai-model-at-the-same-usage-prices (확인일 2026-12-26; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "텐센트 Hy4.1 플래시 (Hy4.1 Flash)." 버전 ecc6e15a, 2026-12-26. https://mimirwiki.com/ko/wiki/hy4-1-flash
---

Canonical page: [https://mimirwiki.com/ko/wiki/hy4-1-flash](https://mimirwiki.com/ko/wiki/hy4-1-flash)
