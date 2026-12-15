---
title: "딥시크 V4.1 플래시"
subtitle: "딥시크가 MIT 라이선스 공개 가중치와 API(deepseek-flash)로 제공하는 멀티모달 MoE 모델 계열 (2026-12-14 1214판 갱신)"
canonical_url: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
language: ko
page_class: entity
revision_sha256: f4177b0dd36aa17f2dba929e95468073d1cbe67566650462f3cd94a1c6ae1019
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> 2026년 9월 10일 첫 출시(기본망 5,520억 + Engram 1,960억 파라미터, 100만 토큰 문맥)와 10월 1017판에 이어, 딥시크는 2026년 12월 14일 웹·앱·API 전반을 DeepSeek-V4.1-Flash-1214 버전으로 교체했다. 기존 API 호출명(deepseek-flash)과 요금은 그대로 유지되며, MIT 라이선스 공개 가중치와 함께 긴 컴퓨터 조작 작업·병렬 도구 호출 개선 및 오프라인 82개 과제 기준 OSWorld V2.1 83.3점이 보고됐다.

딥시크 V4.1 플래시(DeepSeek-V4.1-Flash)는 딥시크(DeepSeek)가 MIT 라이선스 공개 가중치와 호스팅 API(deepseek-flash)로 제공하는 이미지·텍스트 입력 지원 멀티모달 혼합전문가(MoE) 모델 계열이다.

**다른 이름:** DeepSeek-V4.1-Flash, DeepSeek-V4.1-Flash-1214, deepseek-flash

## 핵심 정보

- **개발사:** 딥시크(DeepSeek) [1]
- **최신 버전:** DeepSeek-V4.1-Flash-1214 (2026-12-14) (기준 2026-12-15) [1]
- **API 호출명·요금:** deepseek-flash (12월 14일 갱신 시 요금 유지) (기준 2026-12-15) [2]
- **파라미터 구조:** 기본망 5,520억 + Engram 1,960억 (합계 7,480억) [7]
- **라이선스·문맥:** MIT 라이선스 / 100만 토큰 문맥·최대 출력 384K (기준 2026-12-15) [4]

## 기본 정보

- **모델 계열:** DeepSeek-V4.1-Flash [1]
- **분류:** 멀티모달 MoE 언어 모델 [4]
- **라이선스:** MIT (허깅페이스 공개 가중치) [5]
- **API 모델명:** deepseek-flash (1214 버전 연결) [4]
- **최신 체크포인트:** DeepSeek-V4.1-Flash-1214 (2026-12-14) [2]
- **직전 체크포인트:** DeepSeek-V4.1-Flash-1017 (2026-10-17) [2]
- **기술 보고서:** arXiv:2609.19969 (2026-09-17) [7]
- **학습 하드웨어:** NVIDIA·Ascend 950DT GPU 공동 학습 [2]

## 딥시크 V4.1 플래시 아키텍처와 파라미터 구성

딥시크는 2026년 9월 10일 네이티브 시각 이해를 갖춘 멀티모달 혼합전문가(MoE) 모델로 DeepSeek-V4.1-Flash를 공개하고 9월 17일 기술 보고서(arXiv:2609.19969), 10월 17일 1017 갱신판을 발표했다.[1][7] 기술 보고서는 **기본망 파라미터 5,520억 개**와 **Engram 파라미터 1,960억 개**(합계 7,480억 개)를 구분하며, 호스팅 API는 100만 토큰 문맥과 최대 384K 출력을 지원한다.[4][7]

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

## 딥시크 V4.1 플래시 공개 가중치와 API 호환성

개발자는 허깅페이스의 `deepseek-ai/DeepSeek-V4.1-Flash-1214` MIT 라이선스 가중치를 자체 구동하거나, OpenAI 호환(`https://api.deepseek.com`) 또는 Anthropic 호환(`https://api.deepseek.com/anthropic`) 엔드포인트에서 `deepseek-flash` 모델명으로 호출할 수 있다.[4][5][6] 공식 요금표는 100만 토큰 문맥·최대 384K 출력·JSON 출력·도구 호출·비전 지원과 기존 요금(캐시 적중 입력 100만 토큰당 오프피크 0.003달러, 피크 0.006달러 등) 유지를 명시하고 있다.[4]

## 딥시크 V4.1 플래시 평가 해석 유의점과 미확인 사항

2026년 12월 14일 공개된 벤치마크 점수는 모두 딥시크 자체 보고치이며, 인터넷을 차단한 82개 과제 오프라인 OSWorld V2.1 부분집합과 칭화대 비공개 문항 등 특정 조건에 묶여 있다.[2] 딥시크 역시 대형 오픈소스 모델과 견줄 수준으로 개선됐으나 선도 상용 독점 모델과는 격차가 남아 있다고 밝혔다.[1]

2026년 12월 15일 기준 1214판 공식 시험의 제3자 독립 재현, 전체 과제 기준의 타 모델 비교, 실제 업무 환경의 컴퓨터 조작 성공률 및 개별 에이전트 프레임워크 호환성은 확인되지 않았다.[2][3]

## 자주 묻는 질문

### 2026년 12월 14일 DeepSeek-V4.1-Flash-1214 업데이트에서 무엇이 바뀌었나요?

10월의 1017 체크포인트가 1214 버전으로 교체돼 긴 컴퓨터 조작 작업과 병렬 도구 호출 성능이 개선됐으며, 기존 API 모델명(deepseek-flash)과 요금은 그대로 유지됐습니다. [1][2][4]

### DeepSeek-V4.1-Flash-1214 공개 가중치의 라이선스는 무엇인가요?

허깅페이스 공식 모델 카드(deepseek-ai/DeepSeek-V4.1-Flash-1214)에 MIT 라이선스가 표기돼 있습니다. [5]

### 발표된 OSWorld V2.1 83.3점은 어떤 조건에서 측정됐나요?

딥시크 변경 기록에 따르면 인터넷 연결을 차단한 공식 오프라인 부분집합 82개 과제로 평가한 자체 수치이며, 제3자 독립 재현은 아직 확인되지 않았습니다. [2]

### 모델이 단독으로 사용자 컴퓨터를 직접 조작하나요?

아닙니다. 딥시크 컴퓨터 조작 가이드는 화면 이해와 행동 결정을 맡는 모델과, 권한을 받아 실제 앱 조작을 실행하는 외부 에이전트 프로그램을 구분합니다. [1][3]

## 인용 문장

- 딥시크는 2026년 12월 14일 기존 1017 버전을 DeepSeek-V4.1-Flash-1214로 교체해 웹·앱·API에 적용했으며 API 호출명 deepseek-flash와 요금을 유지했다. [1][2][4][6]
- DeepSeek-V4.1-Flash-1214는 NVIDIA와 Ascend 950DT GPU로 공동 학습됐으며 허깅페이스에 MIT 라이선스로 공개됐다. [2][5]
- 딥시크는 1214판이 병렬 도구 호출로 작업 시간을 단축했으며 오프라인 82개 과제 OSWorld V2.1에서 83.3점, Terminal Bench 4.1에서 61.1점을 기록했다고 보고했다. [1][2]
- 딥시크 컴퓨터 조작 가이드는 모델의 판단과 실제 데스크톱 앱을 조작하는 외부 실행 프로그램의 역할을 구분한다. [1][3]
- 기술 보고서 arXiv:2609.19969는 기본망 5,520억·Engram 1,960억(합계 7,480억) 파라미터를 기술하며 호스팅 API는 100만 토큰 문맥과 최대 384K 출력을 지원한다. [4][7]

## 연표

- 2026-09-10: 딥시크가 MIT 라이선스 멀티모달 MoE 모델 DeepSeek-V4.1-Flash를 처음 발표한다. [1]
- 2026-09-17: 기본망 5,520억·Engram 1,960억 파라미터와 100만 토큰 문맥을 담은 기술 보고서(arXiv:2609.19969)가 제출된다. [7]
- 2026-10-17: 갱신 체크포인트 DeepSeek-V4.1-Flash-1017이 허깅페이스와 API에 공개된다. [1][2]
- 2026-12-03: Axel Labs가 단일 24GB RTX 4090과 468.1GiB 서버 RAM 환경에서 1017판 구동 시연을 공개한다. [8]
- 2026-12-14: 딥시크가 웹·앱·API(deepseek-flash)를 MIT 라이선스 DeepSeek-V4.1-Flash-1214로 교체하고 요금은 유지한다. [1][2][5]

## 출처

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. 게시일 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (확인일 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. 게시일 2026-12-14. https://api-docs.deepseek.com/updates/ (확인일 2026-12-15; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (확인일 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (확인일 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. 게시일 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (확인일 2026-12-15; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (확인일 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. 게시일 2026-09-17. https://arxiv.org/html/2609.19969 (확인일 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. 게시일 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (확인일 2026-12-15; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "딥시크 V4.1 플래시." 버전 f4177b0d, 2026-12-15. https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash](https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash)
