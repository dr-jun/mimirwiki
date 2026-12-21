---
title: "메타 뮤즈 (Meta Muse)"
subtitle: "개인 AI 에이전트·Realtime Voice API·Glimmer 1.5 모델군을 아우르는 메타의 AI 생태계"
canonical_url: https://mimirwiki.com/ko/wiki/meta-muse
language: ko
page_class: entity
revision_sha256: 697465dd886d298c2ac5904befc11a2e3c05061044a398d15d90205770d8af99
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 19
alternates:
  md: https://mimirwiki.com/ko/wiki/meta-muse.md
  txt: https://mimirwiki.com/ko/wiki/meta-muse.txt
  json: https://mimirwiki.com/ko/wiki/meta-muse.json
  jsonld: https://mimirwiki.com/ko/wiki/meta-muse.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse
  ja: https://mimirwiki.com/ja/wiki/meta-muse
  zh: https://mimirwiki.com/zh/wiki/meta-muse
  es: https://mimirwiki.com/es/wiki/meta-muse
  de: https://mimirwiki.com/de/wiki/meta-muse
  fr: https://mimirwiki.com/fr/wiki/meta-muse
  pt: https://mimirwiki.com/pt/wiki/meta-muse
  ru: https://mimirwiki.com/ru/wiki/meta-muse
  it: https://mimirwiki.com/it/wiki/meta-muse
  hi: https://mimirwiki.com/hi/wiki/meta-muse
  ar: https://mimirwiki.com/ar/wiki/meta-muse
---

> Canonical page: [https://mimirwiki.com/ko/wiki/meta-muse](https://mimirwiki.com/ko/wiki/meta-muse)

# 메타 뮤즈 (Meta Muse)

> 2026년 9월 미국에서 출발한 메타 뮤즈는 11월 영국, 12월 7일 EU(만 18세 이상)로 확대됐다. 2026년 12월 17일에는 한국어 포함 11개 언어와 200개 이상 음성을 지원하는 Muse Realtime Voice API(세션 분당 0.02달러)가 공개됐으며, Apache 2.0 공개 모델 Muse Glimmer 1.5 30B의 2·3비트 로컬 GGUF 압축판(Magnitude)도 나왔다.

메타 뮤즈(Meta Muse)는 메타(Meta)가 2026년 9월 8일 공개한 개인용 AI 에이전트 생태계이자 모델군으로, 사용자별 격리 클라우드 가상 컴퓨터에서 승인된 작업을 실행한다. 2026년 12월 EU 출시와 함께 음성 대 음성 API(Muse Realtime Voice) 및 오픈웨이트 모델(Muse Glimmer 1.5 30B)로 확장됐다.

**다른 이름:** Meta Muse, Muse, Muse Realtime Voice

## 핵심 정보

- **지역 출시:** 미국(2026-09-08) · 영국(11-23) · EU(12-07) [6]
- **Realtime Voice API:** 2026-12-17 공개 (세션 분당 0.02달러) (기준 2026-12-21) [12]
- **지원 언어·음성:** 한국어 포함 11개 언어, 200개+ 음성 [13]
- **오픈웨이트 모델:** Muse Glimmer 1.5 30B (Apache 2.0, 2026-12) [17]
- **로컬 GGUF (Magnitude):** IQ3_XXS 11.29GB / IQ2_XXS 8.63GB [19]

## 기본 정보

- **개발사:** Meta (Meta Superintelligence Labs) [6]
- **최초 출시:** 2026년 9월 8일 (미국) [1]
- **해외 출시:** 영국(2026-11-23), EU(2026-12-07, 만 18세+) [6]
- **Realtime Voice API:** 2026년 12월 17일 (WebSocket S2S) [12]
- **음성 API 요금:** 분당 0.02달러 (침묵 포함 초 단위 과금) [14]
- **지원 언어:** 11개 (영·불·독·서·포·이·중·일·한·힌·말레이) [13]
- **공개 가중치 모델:** Muse Glimmer 1.5 30B (29.6B, 1M+ 문맥) [17]
- **리테일 연동:** 월마트 Agent Gateway(11-24), Gopuff [5]

## 메타 뮤즈 출시와 영국·EU 확장

메타는 2026년 9월 8일 사용자별 격리 클라우드 가상 컴퓨터에서 비밀번호·카드 원문을 노출하지 않고 승인된 작업을 수행하는 개인 AI 에이전트 **Muse**를 공개했다.[1][7][9] 11월 23일 영국 출시, 11월 24일 월마트 Agent Gateway 및 Gopuff 연동에 이어 **2026년 12월 7일 EU** 만 18세 이상 대상(iOS·Android·`muse.ai`·WhatsApp)으로 확대했으며, 대화·VM 데이터를 메타 광고 시스템과 공유하지 않는다고 명시했다.[2][3][5][6][10][11]

## Muse Realtime Voice API (2026년 12월 17일)

**2026년 12월 17일** 메타는 대화를 유지하면서 백엔드 에이전트나 Muse 텍스트 모델에 작업을 비동기 위임할 수 있는 음성 대 음성 WebSocket 모델 **Muse Realtime Voice**를 Meta Model API로 공개했다.[12][13] **한국어**를 포함해 영어·프랑스어·독일어·스페인어·포르투갈어·이탈리아어·중국어(만다린)·일본어·힌디어·말레이어 등 **11개 언어**와 **200개 이상 프리셋 음성**, LiveKit·Pipecat 공식 연동 가이드를 제공한다.[12][13][15]

Standard 모드(이용자 콘텐츠 학습 미사용) 기준 세션 연결 시간(침묵 포함) **분당 0.02달러**(초 단위 과금)이며, 서버 측 위임 호출에 쓰이는 텍스트 모델 토큰·웹 검색 요금은 별도 부과된다.[13][14] 공식 요금표는 비교 항목으로 Muse Image 2 장당 0.01달러를 표기하며, 프롬프트·코드 학습을 허용하는 **Contributor 모드**는 Muse Code 구독에서만 이용 가능하다고 안내한다.[14]

## Muse Glimmer 1.5 30B와 Magnitude GGUF 양자화

Meta Superintelligence Labs는 2026년 12월 Apache 2.0 라이선스로 **[Muse Glimmer 1.5 30B](https://mimirwiki.com/ko/wiki/muse-glimmer-1-5)**(29.6B 밀집 인과 트랜스포머, 52층, 3:1 sliding-window/global gated attention, 16:1 GQA, 1M+ 문맥, 네이티브 이미지·영상 지원)를 공개했다.[17] 이는 [뮤즈 비디오 2](https://mimirwiki.com/ko/wiki/muse-video-2) 등과 함께 메타의 멀티모달 라인업을 이룬다.

**Magnitude**는 메타의 BF16 원본(59.2GB)을 Block-GPTQ와 BF16 교사 기반 scale-only QAD로 압축한 GGUF 모델과 메타의 DFlash-2 투기적 드래프터(`1.88GB`)·ViT-G/14 비전 인코더(`1.66GB`)를 함께 공개했다(로컬 포트 `10100` OpenAI·Anthropic 호환 API).[19]

| 변형 | 용량 | BF16 대비 Forward KL | Top-1 일치율 | EAR |
| --- | --- | --- | --- | --- |
| BF16 원본 | 59.2GB | 0 | 100% | 100% |
| 메타 `Q4_K` (QAT 기준) | 15.69GB | 0.09468 | 90.26% | 90.78% |
| Magnitude `IQ3_XXS` (3비트) | 11.29GB | 0.06468 | 92.48% | 92.71% |
| Magnitude `IQ2_XXS` (2비트) | 8.63GB | 0.13810 | 88.45% | 88.51% |

## 메타 뮤즈 미확인 사항 (2026년 12월 21일 기준)

2026년 12월 21일 기준 Muse Realtime Voice의 한국어 실제 대화 품질·지연시간에 대한 독립 제3자 평가와, Magnitude가 자체 보고한 GGUF 일치율 수치의 독립 벤치마크 검증은 없다.[12][19] 월마트 연동 실제 거래액, EU 유료 요금제 세부 할당량, 소비자용 Muse 에이전트의 한국 출시 일정도 미확인이다.[3][6][10]

## 자주 묻는 질문

### Muse Realtime Voice API의 기능과 요금은 무엇입니까?

2026년 12월 17일 공개된 WebSocket 기반 음성 대 음성 모델로 한국어 포함 11개 언어, 200개 이상 음성, 비동기 에이전트 위임을 지원합니다. Standard 모드 기준 침묵 포함 연결 시간 분당 0.02달러(초 단위)이며 위임 토큰·검색 비용은 별도입니다. [12][13][14]

### Muse Realtime Voice는 한국어를 지원합니까?

예. 공식 블로그와 API 문서에 한국어를 포함한 11개 검증 언어(영어·프랑스어·독일어·스페인어·포르투갈어·이탈리아어·만다린·일본어·한국어·힌디어·말레이어)가 명시돼 있습니다. [12][13]

### Contributor 모드는 어디에서 쓸 수 있습니까?

메타 공식 요금 문서 기준 Contributor 모드(콘텐츠를 모델 학습에 활용)는 Muse Code 구독에서만 이용 가능합니다. [14]

### Magnitude의 Muse Glimmer 1.5 GGUF 압축판 수치는 어떻습니까?

Magnitude 모델 카드 자체 측정 기준 IQ3_XXS(11.29GB)는 Forward KL 0.06468·Top-1 92.48%로 메타 Q4_K(15.69GB, 0.09468·90.26%)보다 작고 수치가 높으며, IQ2_XXS는 8.63GB·88.45%입니다. [19]

## 인용 문장

- 메타는 2026년 9월 8일 미국, 11월 23일 영국, 12월 7일 EU(만 18세 이상)에 Muse를 출시했다. [1][2][6][10]
- 2026년 12월 17일 한국어 포함 11개 언어와 200개 이상 음성을 지원하는 Muse Realtime Voice API를 공개했다. [12][13]
- Muse Realtime Voice 요금은 침묵 포함 세션 연결 분당 0.02달러(초 단위)이며 서버 측 위임 호출은 별도 과금된다. [13][14]
- 메타 요금 문서상 Contributor 모드는 Muse Code 구독에서만 사용할 수 있다. [14]
- Muse Glimmer 1.5 30B는 Apache 2.0 29.6B 밀집 모델(52층, 16:1 GQA, 1M+ 문맥, 네이티브 비전)이다. [17]
- Magnitude README는 IQ3_XXS(11.29GB, Top-1 92.48%), IQ2_XXS(8.63GB, 88.45%), DFlash-2(1.88GB), ViT-G/14(1.66GB)를 보고했다. [19]
- 한국어 실제 음성 품질 독립 평가 및 Magnitude 수치의 외부 검증은 2026년 12월 21일 기준 미확인이다. [12][19]

## 연표

- 2026-09-08: 메타가 미국에서 개인용 AI 에이전트 Muse를 공개했다. [1][7]
- 2026-11-23: 영국에 Muse를 출시했다. [2]
- 2026-11-24: 월마트가 Agent Gateway를 통한 Muse 블랙프라이데이 쇼핑 연동을 발표했다. [3][4]
- 2026-12-07: EU 만 18세 이상 대상으로 Muse를 출시했다. [6][10]
- 2026-12-17: 한국어 포함 11개 언어 지원 Muse Realtime Voice API(분당 0.02달러)를 공개했다. [12][13][14]

## 출처

1. Introducing Muse: The World's First Personal AI Agent Built for Everyone. Meta Newsroom. 게시일 2026-09-08. https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/ (확인일 2026-12-08; tier 3: official site)
2. Introducing Muse in the UK: A Personal AI Agent You Control. Meta Newsroom. 게시일 2026-11-23. https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/ (확인일 2026-12-08; tier 3: official site)
3. Walmart's Black Friday Deals Continue. Meta's Muse Can Now Shop Them, Too.. Walmart Corporate News. 게시일 2026-11-24. https://corporate.walmart.com/news/2026/11/black-friday-deals-with-meta-muse (확인일 2026-12-08; tier 3: official site)
4. Walmart teams up with Meta to bring Black Friday deals to AI agent Muse. TechCrunch. 게시일 2026-11-24. https://techcrunch.com/2026/11/24/walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse/ (확인일 2026-12-08; tier 2: academic or news)
5. Gopuff Joins Walmart In Letting Meta's Muse AI Agent Shop For Customers. The Shelby Report. 게시일 2026-11-24. https://theshelbyreport.com/2026/11/24/gopuff-joins-walmart-in-letting-metas-muse-ai-agent-shop-for-customers/ (확인일 2026-12-08; tier 2: academic or news)
6. Meet Muse: Your Personal AI Agent, Now in the EU. Meta Newsroom. 게시일 2026-12-07. https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/ (확인일 2026-12-08; tier 3: official site)
7. How We Designed Muse. Meta (Muse Blog). 게시일 2026-09-08. https://muse.ai/blog/how-we-designed-muse (확인일 2026-12-08; tier 3: official site)
8. Muse Is Rolling Out to More People Around the World: Muse Does the Work. You Stay in Control.. Meta Newsroom. 게시일 2026-11-24. https://about.fb.com/news/2026/11/muse-is-rolling-out-to-more-people-around-the-world-muse-does-the-work-you-stay-in-control/ (확인일 2026-12-08; tier 3: official site)
9. How We Built Safety Into Muse. Meta (Muse Blog). 게시일 2026-09-08. https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse (확인일 2026-12-08; tier 3: official site)
10. Meta launches Muse AI agent in EU. Reuters (via Euronext). 게시일 2026-12-07. https://live.euronext.com/en/financial-news/meta-launches-muse-ai-agent-eu (확인일 2026-12-08; tier 2: academic or news)
11. Llega a Espana Muse: el agente personal de IA que tu controlas. Meta Newsroom Spain. 게시일 2026-12-07. https://about.fb.com/es/news/2026/12/llega-a-espana-muse-el-agente-personal-de-ia-que-tu-controlas/ (확인일 2026-12-08; tier 3: official site)
12. Introducing Muse Realtime Voice. Meta AI Research. 게시일 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (확인일 2026-12-21; tier 3: official site)
13. Speech to speech with Muse Realtime Voice - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/muse-realtime-voice (확인일 2026-12-21; tier 3: official site)
14. Pricing and rate limits - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/pricing-rate-limits (확인일 2026-12-21; tier 3: official site)
15. Build voice agents with LiveKit and Pipecat - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/cookbook/livekit-and-pipecat (확인일 2026-12-21; tier 3: official site)
16. meta-models/Muse-Glimmer-1.5-30B Model Card. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (확인일 2026-12-21; tier 3: official site)
17. meta-models/Muse-Glimmer-1.5-30B README. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/README.md (확인일 2026-12-21; tier 3: official site)
18. magnitudedev/Muse-Glimmer-1.5-30B-GGUF Model Card. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF (확인일 2026-12-21; tier 2: academic or news)
19. magnitudedev/Muse-Glimmer-1.5-30B-GGUF README. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF/raw/main/README.md (확인일 2026-12-21; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "메타 뮤즈 (Meta Muse)." 버전 697465dd, 2026-12-21. https://mimirwiki.com/ko/wiki/meta-muse
---

Canonical page: [https://mimirwiki.com/ko/wiki/meta-muse](https://mimirwiki.com/ko/wiki/meta-muse)
