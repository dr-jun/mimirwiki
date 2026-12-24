---
title: "GLM-5.4"
subtitle: "루프 트랜스포머 기반 Z.ai의 공개 가중치 멀티모달 코딩 모델 (1M 문맥)"
canonical_url: https://mimirwiki.com/ko/wiki/glm-5-4
language: ko
page_class: entity
revision_sha256: d5c9ae0d64bca0787c5fb04c042e06d3fba3194409419cebdf336a39fb4d09e1
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 13
alternates:
  md: https://mimirwiki.com/ko/wiki/glm-5-4.md
  txt: https://mimirwiki.com/ko/wiki/glm-5-4.txt
  json: https://mimirwiki.com/ko/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/ko/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/ko/wiki/glm-5-4](https://mimirwiki.com/ko/wiki/glm-5-4)

# GLM-5.4

> 2026년 12월 1일 Vercel AI Gateway, 12월 3일 AutoClaw, 12월 4일 Amazon Bedrock 제공에 이어 12월 23일 Hugging Face(`zai-org/GLM-5.4`)에 공식 모델 가중치와 단독 GLM-5.4 라이선스가 공개됐다. 라이선스는 무료 상업 이용을 허용하되 연속 12개월 합산 매출 10억 달러 초과 MaaS 사업자에 대해 사전 보안 심사를 의무화한다. SGLang은 60개 검증·21개 미검증 레시피를 게시했다.

GLM-5.4는 Z.ai가 루프 트랜스포머(Loop Transformer, `glm_loop`) 구조로 개발한 플래그십 멀티모달 코딩·다단계 추론 모델로, 실제 고유 언어 처리층 78개를 순전파 1회당 106회 처리 순서(`26 + 28×2 + 24`)로 실행하며 100만 토큰 문맥 창과 최대 128K 출력 토큰을 지원한다.

**다른 이름:** GLM 5.4, zai.glm-5.4, zai-org/GLM-5.4, Z.ai GLM-5.4, GLM-Loop

## 핵심 정보

- **개발사·가중치:** Z.ai / Hugging Face 공개 (2026-12-23) (기준 2026-12-23) [8]
- **루프 층 구조:** 고유 78층 / 처리 순서 106층 (26+28×2+24) [10]
- **규모(SGLang):** 약 744B(MTP 포함 754B), 활성 약 42B [13]
- **문맥·출력:** 1M 입력 / 최대 128K 출력 (mxfp8/bf16) [10]
- **라이선스 조건:** 10억 달러 초과 MaaS 사업자 보안 심사 의무 [11]

## 기본 정보

- **개발사:** Z.ai [9]
- **구조:** 루프 트랜스포머 (glm_loop, 고유 78층/106회) [10]
- **규모(SGLang):** 약 744B(MTP 포함 754B), 활성 약 42B [13]
- **가중치 공개:** 2026-12-23T11:21:22Z (Hugging Face) (기준 2026-12-23) [8]
- **라이선스:** GLM-5.4 License (15:32:13Z 갱신) [8]
- **문맥·최대 출력:** 1M 토큰(1,048,576) / 128K 토큰 [12]
- **입력 모달리티:** 영상, 이미지, 텍스트, 파일(출력: 텍스트) [12]
- **Bedrock 출시일:** 2026년 12월 4일 (교차 리전 전용) [3]
- **Bedrock 표준 요금:** Global $1.40/$4.40 · US $1.54/$4.84 [3]

## GLM-5.4 루프 트랜스포머 구조와 주요 사양

GLM-5.4는 Z.ai가 처음 도입한 루프 트랜스포머(Loop Transformer, 최상위 `model_type: "glm_loop"`, 아키텍처 `GlmLoopForConditionalGeneration`) 모델이다.[1][10] `config.json`의 텍스트 백본(`glm_loop_text`)은 `num_hidden_layers: 78`로, **`loop_prelude_layers: 26`**, **`loop_layers: 28`**, **`loop_coda_layers: 24`**를 합해 서로 다른 가중치를 가진 실제 물리 층은 **78개**다(`layer_types`·`mlp_layer_types` 길이 모두 78).[10] 여기에 **`loop_cycles: 2`**가 적용돼 가운데 28개 층을 두 번 통과하므로, 처리 순서상 **106개 층(`26 + 28×2 + 24 = 106`)**을 실행한다(고유 106개 층 보유가 아님).[10] 주요 설정값은 `dtype: "bfloat16"`, `hidden_size: 6144`, `num_attention_heads: 64`, `n_routed_experts: 256`, `num_experts_per_tok: 8`, `first_k_dense_replace: 3`, `loop_swa_window: 128`, `max_position_embeddings: 1048576`(1M), `num_nextn_predict_layers: 1`, `vocab_size: 154880`, 양자화 `mxfp8`(`fmt: "e4m3"`, `scale_fmt: "ue8m0"`, `weight_block_size: [1, 32]`)이며, 비전 인코더(`glm_loop_vision`)는 `hidden_size: 1024`, `out_hidden_size: 6144`, `depth: 24`다.[10]

Z.ai는 모델 카드와 문서에서 GLM-5.4가 **2T~3T 매개변수 모델에 필적하는 지능**에 도달했다고 밝힌다. 이는 개발사 자체 주장이며 독립 제3자 검증은 확인되지 않았다.[9][12] 공식 API 문서는 영상·이미지·텍스트·파일 입력, 텍스트 출력, 1M 토큰 문맥, 최대 128K 출력 토큰과 함께 권장 설정으로 `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled`, `thinking.clear_thinking: false`를 안내한다.[12]

## GLM-5.4 공식 가중치 공개, 자체 배포, 라이선스 조건

**2026년 12월 23일** Z.ai는 Hugging Face(`zai-org/GLM-5.4`)에 GLM-5.4 공식 모델 가중치를 공개했다. 이는 신모델 최초 출시가 아니라 12월 초 API로 먼저 제공되던 모델의 가중치 공개다.[7][8] 커밋 API 기준 최초 커밋(`cd20088dd857fdd2f08cf7a040e7d82a1133e32c`)은 **`2026-12-23T11:21:22.000Z`**, `Update LICENSE` 커밋(`e123c583d8cea643b7fec941d9b4b925a4ca4c2b`)은 **`2026-12-23T15:32:13.000Z`**이다.[8] 모델 카드는 로컬 배포 지원 프레임워크로 **SGLang**, **vLLM**, **TokenSpeed**, **Transformers**를 안내한다.[9]

SGLang 문서는 GLM-5.4를 약 **744B**(물리 78층의 1계층 NextN MTP 초안 모듈 포함 약 **754B**) 규모의 LoopLM 멀티모달 전문가 혼합(MoE) 모델로 설명하며, 물리 활성 매개변수는 약 **42B**(확장 패스 연산 환산 약 **56B**), 어텐션은 이중 뱅크 MLA + DSA 희소 어텐션과 내장 MTP를 쓴다고 명시한다.[13] 컨테이너 이미지는 NVIDIA Blackwell·Hopper(`lmsysorg/sglang:glm-5.4`), AMD Instinct MI350X·MI355X(`lmsysorg/sglang-rocm:glm-5.4`), Google Cloud TPU7x(`lmsysorg/sglang-tpu:glm-5.4`), T-HEAD Zhenwu M890·810E PPU(`lmsysorg/sglang-ppu:glm-5.4`)용으로 제공된다.[13] SGLang에 기재된 테스트 활성 문맥은 Blackwell MXFP8 **991K**, Blackwell NVFP4 네이티브 **1M**, 8x H200 FP8 약 **256K~320K**, 단일 노드 Zhenwu M890 MXFP4-FP8 최대 **964K**(`fp8_e4m3` KV) 또는 **578K**(`bfloat16` KV 풀), 2노드 M890 FP8 PP3 **1M**(`1.80M` `bfloat16` KV), 16x Zhenwu 810E W8A8 INT8 입력 **100K~120K**(`128K` `bfloat16` KV)다.[13] 다만 하드웨어 11종 **81개 레시피 중 60개만 검증(Verified)** 상태이고 **21개는 미검증(Not Verified)**으로, 특히 **`B200`, `GB200`, `H100`, `MI350X`, `MI355X` 레시피는 미검증**으로 구분돼 있다.[13]

단독 **GLM-5.4 License**(`Copyright (c) 2026 Z.AI`, 문의 `glmlicense@z.ai`)는 저작권·허가 문구 유지와 관련 법령 준수를 조건으로 무료 사용·복제·수정·병합·게시·배포·재허가·판매·실행·파인튜닝·파생물 제작을 허용한다(무보증 "AS IS").[11] 핵심 제한인 **제2조**는 **"Model as a Service(MaaS)"**를 API 등을 통해 제3자가 입력·파라미터·학습 데이터를 실질적으로 제어할 수 있는 방식으로 언어 모델 추론·파인튜닝 접근을 제공하는 사업으로 정의하며, **(a)** 특정 기능이나 하네스 내부에만 모델이 내장된 최종 사용자 제품과 **(b)** 타사 호스팅 모델로 요청을 단순 중계하는 서비스는 제외한다.[11] **라이선스를 받은 쪽이나 그 계열사 중 어느 곳이라도 MaaS 사업을 운영하고, 양쪽의 합산 매출이 임의의 연속 12개월 동안 10억 달러(또는 타 통화 상당액)를 초과**하면, 상업 목적 사용 전에 **Z.AI의 보안 심사**를 통과해야 하며 심사의 범위와 방식은 "Z.AI가 합리적으로 정한다"고 명시한다.[11]

## GLM-5.4 Amazon Bedrock 제공: 12월 4일 출시와 12월 18일 안내

AWS 공지는 두 시점으로 구분된다. **2026년 12월 4일** 적격 기업 고객 대상 일반 제공(GA)이 시작됐고, **12월 18일** 콘솔·Python API·OpenCode 연동 방법을 담은 구현 안내 블로그가 게시됐다.[1][2][3]

GLM 5.4는 리전 내(in-Region) 온디맨드 추론을 지원하지 않으며 반드시 교차 리전 추론(CRIS) 프로필 2종 중 하나를 사용해야 한다.[2][3]

| 추론 프로필 | 모델 ID | 라우팅 범위 | 입력 / 출력 (100만 토큰) | 캐시 읽기 / 쓰기(30분) |
| --- | --- | --- | --- | --- |
| Global CRIS | `global.zai.glm-5.4` | 전 세계 지원 상용 AWS 리전 | $1.40 / $4.40 | $0.26 / $1.75 [2][3] |
| US 지리적 CRIS | `us.zai.glm-5.4` | 미국 내 지원 AWS 리전으로 제한 | $1.54 / $4.84 | $0.286 / $1.925 [2][3] |

지원 기능에는 응답 스트리밍, 암묵적·명시적 프롬프트 캐싱(Responses·Chat Completions), Guardrails, 모델 평가, 프롬프트 관리, Flows, Agents가 포함된다.[3] 적격 고객 제한이 있어 이용을 원하면 AWS 계정팀에 문의해야 한다.[3] 2026년 12월 23일 Hugging Face에 단독 GLM-5.4 라이선스가 게시됐으나, 12월 24일 확인 시점의 AWS Bedrock 모델 카드에는 아직 "Hugging Face에 GLM 5.4 라이선스가 게시되기 전까지 GLM 5.3 라이선스가 적용된다"는 기존 임시 문구가 남아 있다.[3][11]

## GLM-5.4 Z.ai·Vercel·코딩 도구 연동 현황

Bedrock 출시 및 가중치 공개에 앞서 2026년 12월 1일 Vercel AI Gateway(`zai/glm-5.4`, Zero Data Retention 라우팅 옵션 지원)에서 제공이 시작됐고, 12월 3일 AutoClaw에 네이티브 시각 입력과 1M 토큰 문맥을 지원하는 주력 모델로 탑재됐다.[5][7] Z.ai는 ZCode 문서에서 GLM-5.4 기반 에이전트 코딩 안내를 제공하며, AWS도 게임 제작·영상 생성·3D 및 기계 설계 등 확장된 코딩 활용 범위를 소개했다.[1][6]

## GLM-5.4 미확인 사항

2026년 12월 24일 기준 Z.ai의 "2T~3T 모델 수준 지능" 주장에 대한 독립 검증, 외부 환경의 자체 배포 처리량·운영 총비용 비교, Bedrock 리전별 실제 지연 시간과 적격 고객 선정 세부 기준은 공개되지 않았다.[2][3][9][12] SGLang의 81개 하드웨어 레시피 중 21개(`B200`, `GB200`, `H100`, `MI350X`, `MI355X` 구성)는 미검증 상태다.[13] GLM-5.4 라이선스에는 10억 달러 초과 MaaS 사업자에 적용되는 보안 심사의 구체적 평가 기준과 소요 기간이 적혀 있지 않으며, AWS Bedrock 모델 카드의 임시 라이선스 안내 문구는 12월 23일 가중치 공개 이후 아직 갱신되지 않았다.[3][11]

## 자주 묻는 질문

### GLM-5.4 공식 가중치는 언제 Hugging Face에 공개됐나요?

2026년 12월 23일 11:21:22 UTC에 Hugging Face(`zai-org/GLM-5.4`) 최초 커밋이 등록됐고, 15:32:13 UTC에 단독 LICENSE 파일이 갱신됐습니다. Vercel AI Gateway(12월 1일)와 Amazon Bedrock(12월 4일) API 제공 이후의 가중치 공개입니다. [1][7][8]

### config.json 기준 GLM-5.4의 층 구조는 어떻게 되나요?

고유한 물리 디코더 층은 78개(`loop_prelude_layers: 26`, `loop_layers: 28`, `loop_coda_layers: 24`)이며, 가운데 28개 층을 2회 반복(`loop_cycles: 2`)하므로 처리 순서상 106개 층(`26 + 28×2 + 24 = 106`)을 실행합니다. [10]

### GLM-5.4 라이선스의 보안 심사 의무 대상은 누구인가요?

제2조에 따라 라이선스를 받은 쪽이나 그 계열사가 제3자에게 입력·파라미터·학습 데이터 제어를 허용하는 MaaS 사업을 운영하고, 양쪽의 합산 매출이 연속 12개월 동안 10억 달러를 넘으면 상업 사용 전 Z.AI 보안 심사를 통과해야 합니다. 내장형 최종 사용자 제품과 단순 중계 서비스는 제외됩니다. [11]

### SGLang 지원 목록에서 아직 미검증인 하드웨어는 무엇인가요?

하드웨어 11종 81개 레시피 중 60개만 검증 완료이고 21개는 미검증(Not Verified)입니다. B200, GB200, H100, MI350X, MI355X 레시피가 미검증 범주에 포함됩니다. [13]

### Bedrock에서 Global 프로필과 US 프로필의 차이는 무엇인가요?

Global(`global.zai.glm-5.4`)은 전 세계 지원 상용 AWS 리전으로 라우팅되며 100만 토큰당 입력 $1.40·출력 $4.40입니다. US(`us.zai.glm-5.4`)는 미국 내 지원 리전으로 제한되며 $1.54/$4.84입니다. 단일 리전 온디맨드 호출은 지원되지 않습니다. [2][3]

### AWS Bedrock 모델 카드에 GLM 5.3 라이선스가 언급되는 이유는 무엇인가요?

2026년 12월 23일 Hugging Face에 단독 GLM-5.4 라이선스가 게시됐지만, 12월 24일 확인 시점의 AWS Bedrock 모델 카드에는 게시 전 기준의 기존 임시 문구(GLM 5.3 라이선스 적용)가 아직 갱신되지 않았기 때문입니다. [3][11]

## 인용 문장

- Z.ai는 2026년 12월 23일 11:21:22 UTC에 Hugging Face(zai-org/GLM-5.4)에 공식 가중치를 등록하고 15:32:13 UTC에 LICENSE를 갱신했다. [8]
- GLM-5.4 config.json은 고유 78개 물리 층(26 prelude + 28 loop + 24 coda)과 loop_cycles 2를 정의해 순전파 1회당 106개 층을 실행한다. [10]
- Z.ai는 GLM-5.4가 2T~3T 매개변수 모델 수준의 지능에 도달했다고 주장하지만 독립 검증은 확인되지 않았다. [9][12]
- SGLang 문서는 GLM-5.4를 약 744B(MTP 포함 754B)·활성 약 42B 모델로 설명하며 60개 검증·21개 미검증 레시피(B200·GB200·H100·MI350X·MI355X 미검증)를 기재한다. [13]
- GLM-5.4 라이선스 제2조에 따라 합산 매출 10억 달러(연속 12개월) 초과 MaaS 사업자는 상업 이용 전 Z.AI 보안 심사를 통과해야 한다. [11]
- AWS는 2026년 12월 4일 Amazon Bedrock에서 Global($1.40/$4.40)·US($1.54/$4.84) 교차 리전 추론 전용으로 GLM 5.4 일반 제공을 시작했다. [1][2][3]
- 2026년 12월 24일 기준 AWS Bedrock 모델 카드에는 12월 23일 Hugging Face 라이선스 공개 이후에도 기존 GLM 5.3 임시 안내 문구가 남아 있다. [3][11]
- 앞서 12월 1일 Vercel AI Gateway, 12월 3일 AutoClaw에서 제공이 시작됐다. [5][7]

## 연표

- 2026-12-01: Vercel, Vercel AI Gateway에서 GLM 5.4 제공 발표. [7]
- 2026-12-03: Z.ai AutoClaw 팀, 네이티브 시각 입력·1M 문맥 지원 탑재 발표. [5]
- 2026-12-04: Amazon Bedrock에서 적격 기업 고객 대상 GLM 5.4 일반 제공(GA) 시작. [1][3]
- 2026-12-06: 9to5Amazon, Bedrock 가격·리전·모델 ID 정리 보도. [4]
- 2026-12-18: AWS 머신러닝 블로그, Global/US 교차 리전 추론 프로필 구현 안내 게시. [2]
- 2026-12-23: Hugging Face(zai-org/GLM-5.4)에 공식 가중치(11:21:22 UTC)와 단독 GLM-5.4 License(15:32:13 UTC)가 공개됐다. [8][11]

## 출처

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). 게시일 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (확인일 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. 게시일 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (확인일 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. 게시일 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (확인일 2026-12-24; tier 3: official site)
4. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. 게시일 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (확인일 2026-12-19; tier 2: academic or news)
5. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). 게시일 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (확인일 2026-12-19; tier 3: official site)
6. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (확인일 2026-12-19; tier 3: official site)
7. GLM 5.4 now available on AI Gateway. Vercel. 게시일 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (확인일 2026-12-24; tier 3: official site)
8. Hugging Face Commits API (zai-org/GLM-5.4 main). Hugging Face. 게시일 2026-12-23. https://huggingface.co/api/models/zai-org/GLM-5.4/commits/main (확인일 2026-12-24; tier 3: official site)
9. GLM-5.4 Model Card (README.md). Z.ai / Hugging Face. 게시일 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/README.md (확인일 2026-12-24; tier 3: official site)
10. GLM-5.4 config.json. Z.ai / Hugging Face. 게시일 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/config.json (확인일 2026-12-24; tier 3: official site)
11. GLM-5.4 License. Z.ai / Hugging Face. 게시일 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/LICENSE (확인일 2026-12-24; tier 3: official site)
12. GLM-5.4 - Overview. Z.ai Developer Docs. https://docs.z.ai/guides/llm/glm-5.4 (확인일 2026-12-24; tier 3: official site)
13. GLM-5.4 - SGLang Documentation. SGLang. https://docs.sglang.io/cookbook/autoregressive/GLM/GLM-5.4 (확인일 2026-12-24; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "GLM-5.4." 버전 d5c9ae0d, 2026-12-24. https://mimirwiki.com/ko/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/ko/wiki/glm-5-4](https://mimirwiki.com/ko/wiki/glm-5-4)
