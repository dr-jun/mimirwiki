---
title: "딥시크 V4.1 플래시"
subtitle: "MIT 라이선스 공개 가중치·API(deepseek-flash)로 제공되는 멀티모달 MoE 모델 계열 (2026년 12월 OpenRouter 점유율·DeepSWE v1.1 결과 반영)"
canonical_url: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
language: ko
page_class: entity
revision_sha256: ad59fc755887690207812ffdf61b04ee12a4970bab96151b2e9ec82692efd6b2
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 14
alternates:
  md: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash](https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash)

# 딥시크 V4.1 플래시

> 2026년 9월 10일 첫 출시(기본망 5,520억 + Engram 1,960억 파라미터, 100만 토큰 문맥)와 10월 1017판에 이어, 딥시크는 2026년 12월 14일 deepseek-flash API 요금을 유지한 채 1214판으로 교체했다. 오픈라우터의 '2026년 AI 현황' 보고서(3,130조 토큰)에서 V4.1 Flash 1017은 10월 1일~11월 30일 소프트웨어 구현 토큰의 33%를 처리한 반면 클로드 오퍼스 5.5는 토큰 3.5%·지출 27%를 기록했다. 파이어웍스 DeepSWE v1.1 리더보드(12월 16일)에서는 1214판이 80.0%(건당 0.16달러)로 1위에 올랐다.

딥시크 V4.1 플래시(DeepSeek-V4.1-Flash)는 딥시크(DeepSeek)가 MIT 라이선스 공개 가중치와 호스팅 API(deepseek-flash)로 제공하는 이미지·텍스트 입력 지원 멀티모달 혼합전문가(MoE) 모델 계열이다.

**다른 이름:** DeepSeek-V4.1-Flash, DeepSeek-V4.1-Flash-1214, DeepSeek-V4.1-Flash-1017, deepseek-flash

## 핵심 정보

- **개발사:** 딥시크(DeepSeek) [1]
- **최신 버전:** DeepSeek-V4.1-Flash-1214 (2026-12-14) (기준 2026-12-26) [1]
- **API 호출명·요금:** deepseek-flash (12월 14일 갱신 시 요금 유지) (기준 2026-12-26) [2]
- **파라미터 구조:** 기본망 5,520억 + Engram 1,960억 (합계 7,480억), CED 입력 8B·출력 16B 활성(오픈라우터) [7]
- **오픈라우터 점유율 (2026-10-01~11-30):** V4.1 Flash 1017이 37개 중 29개 과제 토큰 1위, 소프트웨어 구현 토큰 33% (기준 2026-12-26) [9]
- **Fireworks DeepSWE v1.1 (2026-12-16):** 1위 DeepSeek V4.1 Flash(1214): 80.0%(avg@3), 건당 0.16달러 (기준 2026-12-26) [10]

## 기본 정보

- **모델 계열:** DeepSeek-V4.1-Flash [1]
- **분류:** 멀티모달 MoE 언어 모델 (CED 구조) [12]
- **라이선스:** MIT (허깅페이스 공개 가중치) [5]
- **API 모델명:** deepseek-flash (1214 버전 연결) [4]
- **최신 체크포인트:** DeepSeek-V4.1-Flash-1214 (2026-12-14) [2]
- **직전 체크포인트:** DeepSeek-V4.1-Flash-1017 (2026-10-17) [2]
- **기술 보고서:** arXiv:2609.19969 (2026-09-17) [7]
- **학습 하드웨어:** NVIDIA·Ascend 950DT GPU 공동 학습 [2]

## 딥시크 V4.1 플래시 아키텍처와 파라미터 구성

딥시크는 2026년 9월 10일 네이티브 시각 이해를 갖춘 멀티모달 혼합전문가(MoE) 모델로 DeepSeek-V4.1-Flash를 공개하고 9월 17일 기술 보고서(arXiv:2609.19969), 10월 17일 1017 갱신판을 발표했다.[1][7] 기술 보고서는 **기본망 파라미터 5,520억 개**와 **Engram 파라미터 1,960억 개**(합계 7,480억 개)를 구분하며, 호스팅 API는 100만 토큰 문맥과 최대 384K 출력을 지원한다.[4][7] 오픈라우터(OpenRouter) 모델 설명은 이 계열이 딥시크 최초의 인과 인코더-디코더(CED) 구조를 채택해 552B 백본에서 **입력 시 8B, 출력 시 16B 파라미터**를 비대칭 활성화하고 압축 KV 캐싱을 쓴다고 기술한다.[12][13]

2026년 12월 3일에는 Axel Labs가 1017판 가중치(7,480억 파라미터, 원본 FP8 + MXFP4 정밀도)를 단일 24GB RTX 4090 GPU와 AMD EPYC 9534 서버 CPU·468.1GiB 호스트 RAM 환경에서 구동한 시연을 공개하기도 했다.[8]

## 2026년 12월 14일 1214 버전 전환과 컴퓨터 조작 개선

딥시크는 2026년 12월 14일 공식 변경 기록을 통해 기존 1017 버전을 `DeepSeek-V4.1-Flash-1214`로 교체하고 웹·앱·API에 반영했다고 발표했다. 새 체크포인트는 NVIDIA와 Ascend 950DT GPU로 공동 학습됐으며 허깅페이스에 MIT 라이선스로 공개됐다.[1][2][5] API 호출명(`deepseek-flash`)과 요금은 변경되지 않았고 추론(기본)·비추론 모드, 시각 입력, 도구 호출을 지원한다.[2][4][6]

| 벤치마크 (회사 보고) | DeepSeek-V4.1-Flash-1214 | 보고된 평가 조건 | 출처 |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | Claude Code 하니스 사용 코딩 에이전트 점수 | [2] |
| Terminal Bench Science 0.1 | 46.5 | 딥시크 12월 14일 변경 기록 | [2] |
| SWE-sweep | 13.1 | Claude Code 하니스 사용 코딩 에이전트 점수 | [2] |
| OSWorld V2.1 | 83.3 | 인터넷을 끈 공식 오프라인 부분집합 82개 과제 | [2] |
| THU-ResearchMath | 65.7 | 칭화대 비공개 연구 수학 65문항 | [2] |

딥시크는 1214판이 비슷한 출력 길이에서 병렬 도구 호출로 전체 소요 시간을 줄이고 긴 컴퓨터 조작 작업 수행력을 높였다고 밝혔다.[1][2] 공식 컴퓨터 조작 가이드는 화면을 분석해 다음 행동을 판단하는 모델과, 실제 권한을 받아 앱을 조작하는 외부 에이전트 실행 프로그램의 역할을 구분해 설명한다.[1][3]

## 2026년 오픈라우터 사용량과 에이전트 시장 내 비중

2025년 12월부터 2026년 11월까지 **3,130조(3.13 quadrillion) 토큰**과 **2,090억 건의 요청**을 분석한 오픈라우터의 '2026년 AI 현황(State of AI 2026)' 보고서는 자율 에이전트와 저비용 공개 가중치 모델의 급성장을 보여 준다.[9] 주간 처리량은 **5조 4,000억 토큰**(2025년 12월 1일 주간)에서 **250조 토큰**(2026년 11월 마지막 완전 주간)으로 뛰었고, 유료 토큰은 **52배**, 지출은 **8.4배** 늘어난 반면 유료 토큰 100만 개당 평균 가격은 **0.88달러에서 0.14달러로 84% 하락**했다.[9] 에이전트 API 키의 토큰 사용량은 **2026년 2월 2일 주간**에 사람을 처음 앞질렀으며(단일 일 기준 첫 역전은 **2월 6일**), 11월 기준 전체 **토큰의 79%**, **지출의 54%**, **요청의 21%**를 차지했다(2025년 12월 토큰 비중 19%).[9] 에이전트 입력 토큰의 캐시 적중 비율도 2025년 12월 1일 주간 **55%**에서 2026년 11월 9일 주간 **91%**로 높아졌다(사람 키는 20%→27%).[9]

공개 가중치 모델의 토큰 점유율은 2025년 12월 1일 주간 **31%**에서 2026년 11월 9일 주간 **73%**, 11월 23일 주간 **78%**까지 늘었다.[9] 딥시크는 11월 기준 전체 공개 가중치 토큰의 **65%**를 차지했고, 11월 9일 주간에는 **V4.1 Flash 1017** 단독으로 전체 공개 가중치 토큰의 절반 가까이를 처리했다.[9] 특히 **2026년 10월 1일부터 11월 30일까지** `V4.1 Flash 1017`은 기간 중 출시됐는데도 **37개 과제 중 29개**에서 토큰 1위를 기록했고, `Claude Opus 5.5`는 지출 기준 18개 과제에서 1위를 차지했다.[9] 지출 규모가 가장 큰 소프트웨어 구현 과제에서 `V4.1 Flash 1017`이 전체 토큰의 **33%**를 처리한 반면, `Claude Opus 5.5`는 토큰 **3.5%**로 지출 **27%**를 가져갔다.[9]

2026년 12월 26일 동아일보 보도 역시 같은 보고서를 인용하며, 10월 기준 AI 에이전트는 평균 **112차례** 메시지를 주고받고(사람 6차례) 요청 간 중앙값 **8.5초**(사람 47초)마다 호출하며 소비 토큰의 **99%**를 입력 정보 읽기에 사용했다고 전했다.[11]

## Fireworks DeepSWE v1.1 결과와 채점기 감사 유의점

파이어웍스 AI(Fireworks AI)의 *DeepSWE v1.1* 리더보드(2026년 12월 16일 갱신, **26개 모델**, 다계층 디버깅 과제 `avg@3`)에서 `DeepSeek V4.1 Flash (1214)`는 고가의 독점 모델들을 앞질러 1위를 기록했다.[10]

| 순위 | 모델 | 점수 (avg@3) | 과제당 비용 (USD) | 과제당 시간 (초) |
| --- | --- | --- | --- | --- |
| 1 | **DeepSeek V4.1 Flash (1214)** | **80.0%** | **$0.16** | **695** |
| 2 | GPT-6.3 Astra | 77.8% | $6.98 | 1,242 |
| 3 | Gemini 4 Carbon | 76.4% | $7.90 | 3,970 |
| 4 | MiniMax M3.1 Flash | 73.2% | $0.35 | 1,260 |
| 10 | DeepSeek V4.1 Flash (1017) | 69.6% | $0.17 | 505 |
| 14 | Claude Opus 5.5 | 68.4% | $13.16 | 3,110 |

다만 독립 채점기 감사 결과는 순위 해석에 주의를 요구한다. 피디언(Fidian)이 2026년 12월 6일 공개한 감사(프런티어 모델 **17종**, **20개 벤치마크**, 롤아웃 약 **5만 건**)에 따르면 공식 채점기의 평균 정밀도(Precision)는 **79.2%**, 재현율(Recall)은 **68.5%**였고 두 지표 모두 80%를 넘긴 벤치마크는 **20개 중 7개**뿐이었다.[14] `Terminal-Bench 4.1`(재현율 **73%**)과 `Harvey LAB`(재현율 **29%**)은 점수가 낮게 측정됐고, `DeepSWE 1.1`에서는 채점 오류로 약한 모델 순위가 최대 **8계단** 부풀려질 수 있으며 Best-of-n 최적화 시 실제 성능 변화 없이 공식 통과율이 **+30%포인트 이상** 뛸 수 있다고 지적했다.[14]

## 딥시크 V4.1 플래시 공개 가중치와 API 호환성

개발자는 허깅페이스의 `deepseek-ai/DeepSeek-V4.1-Flash-1214` MIT 라이선스 가중치를 자체 구동하거나, OpenAI 호환(`https://api.deepseek.com`) 또는 Anthropic 호환(`https://api.deepseek.com/anthropic`) 엔드포인트에서 `deepseek-flash` 모델명으로 호출할 수 있다.[4][5][6] 오픈라우터에서는 `deepseek/deepseek-v4.1-flash`와 `deepseek/deepseek-v4.1-flash-1017` 스냅샷 라우팅도 제공된다.[12][13] 공식 요금표는 100만 토큰 문맥·최대 384K 출력·JSON 출력·도구 호출·비전 지원과 기존 요금(캐시 적중 입력 100만 토큰당 오프피크 0.003달러, 피크 0.006달러 등) 유지를 명시하고 있다.[4]

## 딥시크 V4.1 플래시 평가 해석 유의점과 미확인 사항

2026년 12월 14일 공개된 딥시크 벤치마크 표는 인터넷을 차단한 82개 과제 오프라인 OSWorld V2.1 부분집합과 칭화대 비공개 문항 등 특정 조건에 묶인 회사 자체 보고치다.[2] 딥시크 역시 대형 오픈소스 모델과 견줄 수준으로 개선됐으나 선도 상용 독점 모델과는 격차가 남아 있다고 밝혔다.[1] 12월 16일 Fireworks `DeepSWE v1.1` 리더보드는 외부 디버깅 순위를 제공하지만, 12월 6일 Fidian 감사에서 드러나듯 자동 채점 오류가 순위에 영향을 줄 수 있다.[10][14]

오픈라우터 통계는 플랫폼 경유 트래픽 기준이며 전체 AI 시장을 뜻하지는 않는다.[9] 2026년 12월 26일 기준 1214판의 나머지 딥시크 공식 시험에 대한 독립 재현, 실제 업무 환경의 컴퓨터 조작 성공률, `Claude Opus 5.6`과의 직접 비교를 언급하는 비공식 요약 주장은 확인되지 않았다.[2][3]

## 자주 묻는 질문

### 2026년 12월 14일 DeepSeek-V4.1-Flash-1214 업데이트에서 무엇이 바뀌었나요?

10월의 1017 체크포인트가 1214 버전으로 교체돼 긴 컴퓨터 조작 작업과 병렬 도구 호출 성능이 개선됐으며, 기존 API 모델명(deepseek-flash)과 요금은 그대로 유지됐습니다. [1][2][4]

### 2026년 하반기 오픈라우터에서 V4.1 Flash 1017의 사용 비중은 어느 정도였나요?

토큰 물량 기준으로 매우 높았습니다. 오픈라우터 '2026년 AI 현황'에 따르면 2026년 10월 1일~11월 30일 37개 과제 중 29개에서 토큰 1위를 기록했고, 소프트웨어 구현 토큰의 33%를 처리했습니다(클로드 오퍼스 5.5는 토큰 3.5%·지출 27%). [9][11]

### Fireworks DeepSWE v1.1 리더보드에서 1214판 순위는 몇 위인가요?

26개 모델 중 1위입니다. 2026년 12월 16일 갱신 기준 80.0%(avg@3, 과제당 0.16달러·695초)로 GPT-6.3 Astra(77.8%, 6.98달러)와 Gemini 4 Carbon(76.4%, 7.90달러)을 앞섰습니다. [10]

### DeepSWE v1.1 같은 에이전트 벤치마크 순위는 오류가 없나요?

아닙니다. 피디언(Fidian)이 2026년 12월 6일 발표한 약 5만 건 롤아웃 감사에서 공식 채점기 평균 정밀도는 79.2%, 재현율은 68.5%에 그쳤고, DeepSWE 1.1에서는 약한 모델 순위가 최대 8계단 부풀려질 수 있다고 지적했습니다. [14]

### DeepSeek-V4.1-Flash-1214 공개 가중치의 라이선스는 무엇인가요?

허깅페이스 공식 모델 카드(deepseek-ai/DeepSeek-V4.1-Flash-1214)에 MIT 라이선스가 표기돼 있습니다. [5]

### 모델이 단독으로 사용자 컴퓨터를 직접 조작하나요?

아닙니다. 딥시크 컴퓨터 조작 가이드는 화면 이해와 행동 결정을 맡는 모델과, 권한을 받아 실제 앱 조작을 실행하는 외부 에이전트 프로그램을 구분합니다. [1][3]

## 인용 문장

- 딥시크는 2026년 12월 14일 기존 1017 버전을 DeepSeek-V4.1-Flash-1214로 교체해 웹·앱·API에 적용했으며 API 호출명 deepseek-flash와 요금을 유지했다. [1][2][4][6]
- 기술 보고서 arXiv:2609.19969는 기본망 5,520억·Engram 1,960억(합계 7,480억) 파라미터를 기술하며, 오픈라우터는 CED 구조의 입력 8B·출력 16B 비대칭 활성화를 명시한다. [7][12][13]
- 오픈라우터 '2026년 AI 현황'(2025년 12월~2026년 11월, 3,130조 토큰)에서 2026년 10월 1일~11월 30일 DeepSeek V4.1 Flash 1017은 37개 중 29개 과제 토큰 1위였고, 소프트웨어 구현 토큰 33%(클로드 오퍼스 5.5는 토큰 3.5%·지출 27%)를 차지했다. [9][11]
- Fireworks AI DeepSWE v1.1 리더보드(2026년 12월 16일 갱신, 26개 모델, avg@3)에서 DeepSeek V4.1 Flash(1214)가 80.0%(건당 0.16달러, 695초)로 GPT-6.3 Astra(77.8%, 6.98달러)를 앞서 1위를 기록했다. [10]
- 피디언(Fidian)의 2026년 12월 6일 채점기 감사(17개 모델·20개 벤치마크·롤아웃 약 5만 건)에서 정밀도·재현율 모두 80%를 넘은 벤치마크는 7개뿐이었고, DeepSWE 1.1에서 최대 8계단 순위 부풀려짐 가능성이 지적됐다. [14]
- 딥시크 컴퓨터 조작 가이드는 모델의 판단과 실제 데스크톱 앱을 조작하는 외부 실행 프로그램의 역할을 구분한다. [1][3]

## 연표

- 2026-02-06: 오픈라우터에서 자율 AI 에이전트 API 키의 일일 토큰 사용량이 처음으로 사람을 추월한다(주간 기준 2월 2일 주간). [9][11]
- 2026-09-10: 딥시크가 MIT 라이선스 멀티모달 MoE 모델 DeepSeek-V4.1-Flash를 처음 발표한다. [1]
- 2026-09-17: 기본망 5,520억·Engram 1,960억 파라미터와 100만 토큰 문맥을 담은 기술 보고서(arXiv:2609.19969)가 제출된다. [7]
- 2026-10-17: 갱신 체크포인트 DeepSeek-V4.1-Flash-1017이 허깅페이스와 API에 공개된다. [1][2][13]
- 2026-12-03: Axel Labs가 단일 24GB RTX 4090과 468.1GiB 서버 RAM 환경에서 1017판 구동 시연을 공개한다. [8]
- 2026-12-06: 피디언(Fidian)이 20개 에이전트 벤치마크 롤아웃 약 5만 건을 감사해 DeepSWE 1.1 순위 왜곡 가능성 등 채점 오류를 보고한다. [14]
- 2026-12-14: 딥시크가 웹·앱·API(deepseek-flash)를 MIT 라이선스 DeepSeek-V4.1-Flash-1214로 교체하고 요금은 유지한다. [1][2][5]
- 2026-12-16: Fireworks AI가 DeepSWE v1.1 리더보드를 갱신해 DeepSeek V4.1 Flash(1214)가 80.0%(건당 0.16달러)로 1위를 기록한다. [10]
- 2026-12-26: 동아일보가 오픈라우터 '2026년 AI 현황'을 보도하며 에이전트 토큰 비중 79%와 V4.1 Flash 1017의 소프트웨어 구현 토큰 점유율 33%를 조명한다. [9][11]

## 출처

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. 게시일 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (확인일 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. 게시일 2026-12-14. https://api-docs.deepseek.com/updates/ (확인일 2026-12-26; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (확인일 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (확인일 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. 게시일 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (확인일 2026-12-26; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (확인일 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. 게시일 2026-09-17. https://arxiv.org/html/2609.19969 (확인일 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. 게시일 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (확인일 2026-12-15; tier 3: official site)
9. State of AI 2026. OpenRouter. https://openrouter.ai/state-of-ai/2026 (확인일 2026-12-26; tier 2: academic or news)
10. DeepSWE v1.1 leaderboard | Fireworks Specialized Intelligence Index. Fireworks AI. 게시일 2026-12-16. https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1 (확인일 2026-12-26; tier 2: academic or news)
11. AI 부리는 최대 큰손은 AI 에이전트… 토큰 사용량 79% 차지. 동아일보. 게시일 2026-12-26. https://www.donga.com/news/Economy/article/all/20261225/135267578/2 (확인일 2026-12-26; tier 2: academic or news)
12. DeepSeek: DeepSeek V4.1 Flash. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash (확인일 2026-12-26; tier 2: academic or news)
13. DeepSeek: DeepSeek V4.1 Flash 1017. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017 (확인일 2026-12-26; tier 2: academic or news)
14. Benchmarking the benchmarks. Fidian. 게시일 2026-12-06. https://fidian.ai/blog/benchmarking-the-benchmarks/ (확인일 2026-12-26; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "딥시크 V4.1 플래시." 버전 ad59fc75, 2026-12-26. https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash](https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash)
