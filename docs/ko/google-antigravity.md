---
title: "구글 앤티그래비티 (Google Antigravity)"
subtitle: "데스크톱 앱·웹·모바일·CLI·클라우드 Remote Agents를 결합한 구글의 에이전틱 개발 플랫폼"
canonical_url: https://mimirwiki.com/ko/wiki/google-antigravity
language: ko
page_class: entity
revision_sha256: 4601ded440e5201dfbb58c3727d5b0c749b79e88ccc48690fb6a4f7115428288
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 18
alternates:
  md: https://mimirwiki.com/ko/wiki/google-antigravity.md
  txt: https://mimirwiki.com/ko/wiki/google-antigravity.txt
  json: https://mimirwiki.com/ko/wiki/google-antigravity.json
  jsonld: https://mimirwiki.com/ko/wiki/google-antigravity.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity
  ja: https://mimirwiki.com/ja/wiki/google-antigravity
  zh: https://mimirwiki.com/zh/wiki/google-antigravity
  es: https://mimirwiki.com/es/wiki/google-antigravity
  de: https://mimirwiki.com/de/wiki/google-antigravity
  fr: https://mimirwiki.com/fr/wiki/google-antigravity
  pt: https://mimirwiki.com/pt/wiki/google-antigravity
  ru: https://mimirwiki.com/ru/wiki/google-antigravity
  it: https://mimirwiki.com/it/wiki/google-antigravity
  hi: https://mimirwiki.com/hi/wiki/google-antigravity
  ar: https://mimirwiki.com/ar/wiki/google-antigravity
---

> Canonical page: [https://mimirwiki.com/ko/wiki/google-antigravity](https://mimirwiki.com/ko/wiki/google-antigravity)

# 구글 앤티그래비티 (Google Antigravity)

> 2025년 11월 20일 공개된 구글 앤티그래비티는 2026년 12월 17일 v2.42.0 출시, 12월 18일 Gemini Helium 공식 통합 블로그 공개에 이어, 12월 21일 블로그(백서 PDF 표기일 12월 16일)로 공개된 실행 시점 보안 감시 에이전트를 개인용 자동 모드에 단계 적용하고 CLI 샌드박스 요건을 문서화했다.

구글 앤티그래비티(Google Antigravity)는 개발자가 데스크톱 앱·웹·모바일 앱·CLI(agy)·내장 브라우저에서 자율 AI 코딩 에이전트에 작업을 위임·관리하는 구글의 에이전틱 소프트웨어 개발 플랫폼이다. 2026년 12월 기준 개인 전 요금제에 Remote Agents가 열렸고 Gemini Helium 통합과 함께, 구글 딥마인드의 실행 시점 보안 감시 에이전트(Security Oversight Agent)가 개인용 자동 모드(Auto mode)에 단계 적용되기 시작했다.

**다른 이름:** Google Antigravity, Antigravity App, Antigravity Remote Agents, Antigravity CLI Auto mode, Google DeepMind Security Oversight Agent

## 핵심 정보

- **개발사:** Google [7]
- **최초 공개:** 2025-11-20 [7]
- **확인된 변경 로그:** v2.42.0 (2026-12-17), 목차에 v2.43.0 표시 (기준 2026-12-23) [3]
- **Remote Agents 개방:** 전 개인 요금제 (Free·Plus·Pro·Ultra) [8]
- **보안 감시 에이전트:** 개인용 Auto mode 단계 적용 (블로그 12-21, PDF 12-16) (기준 2026-12-23) [13]
- **CLI 자동 모드 최소 버전:** macOS·Linux v1.3.5+, Windows v1.4.4+ (개인 계정·샌드박스 필수) (기준 2026-12-23) [15]

## 기본 정보

- **플랫폼명:** Google Antigravity [1]
- **개발사:** Google [7]
- **최초 발표:** 2025년 11월 20일 [7]
- **확인된 변경 로그 버전:** v2.42.0 (2026년 12월 17일) [3]
- **Remote Agents(개인):** Free, Google AI Plus, Pro, Ultra [8]
- **로컬 최소 버전:** App 2.40.0+ / CLI 1.5.28+ (웹 제한 없음) [8]
- **CLI 자동 모드 요건:** 개인 계정·OS 샌드박스, macOS·Linux v1.3.5+, Windows v1.4.4+ (기준 2026-12-23) [15]
- **예약 자동화:** Pro·Ultra·Gemini Team·Workspace PAYG [8]
- **실행 시점 보안 계층:** Security Oversight Agent (개인용 Auto mode 초기 적용) (기준 2026-12-23) [13]
- **연계 도구:** 구글 앤티그래비티 CLI (agy) [2]

## 구글 앤티그래비티 범위와 Remote Agents·Remote Control 구분

2025년 11월 20일 공개된 **구글 앤티그래비티**는 데스크톱 앱·웹·모바일 앱(2026년 12월 23일 기준 공식 Releases 페이지에 Android·iOS 제공 표시)·편집기·내장 브라우저와 [구글 앤티그래비티 CLI](https://mimirwiki.com/ko/wiki/google-antigravity-cli)(`agy`)를 아우르는 에이전틱 개발 플랫폼이다.[1][2][5][7][16]

구글은 두 원격 기능을 구분한다. **Remote Control**(2026년 8월 21일 블로그)은 로컬 PC·CLI 세션을 브라우저에서 원격 제어하는 기능이고, **Remote Agents**는 격리된 구글 관리 클라우드 환경에서 직접 세션을 실행해 노트북 절전이나 브라우저 종료 뒤에도 작업을 이어간다.[8][11]

## 구글 앤티그래비티 Remote Agents 요금제별 제공 조건 (2026년 12월)

공식 문서 기준 **Remote Agents** 이용 조건은 다음과 같다.[8][9]

| 요금제·계정 | Remote Agents | 클라우드 예약 자동화 | 주요 할당·모델 |
| --- | --- | --- | --- |
| 개인 Free · Google AI Plus | 이용 가능 | 미포함 | 주간 갱신 할당량, [제미나이 헬륨](https://mimirwiki.com/ko/wiki/gemini-helium)·Hydrogen [8][9] |
| 개인 Google AI Pro · Ultra | 이용 가능 | 포함 | 5시간/주간 확대 할당량, 프런티어 Gemini·파트너 모델 [8][9] |
| 적격 Gemini Team · Workspace PAYG | 관리자 활성화(`Hosted remote agents`) | 포함 | Admin Console 기본 꺼짐, 단독 체험·Enterprise 제외 [8][12] |

로컬 앱·CLI 연결에는 **Antigravity App 2.40.0 이상** 또는 **CLI 1.5.28 이상**이 필요하다(웹은 최소 버전 없음).[8]

## 구글 앤티그래비티 v2.42.0 업데이트와 Gemini Helium 통합

**2026년 12월 17일** 배포된 **v2.42.0**은 설정을 Preferences·Agent·System으로 분리하고 내장 브라우저 선택기 `Add to Chat`, 이미지 트랙패드 핀치 줌, 대화 내 자동화 카드, 마켓플레이스 파트너 플러그인 16종, 브라우저 보안·엔터프라이즈 정책 강화(개선 17건·수정 21건)를 추가했다.[3] 2026년 12월 23일 확인 시 변경 로그 목차에 `v2.43.0` 항목이 추가로 표시됐으나 정적 페이지 본문에는 세부 변경 내역이 포함되지 않았다.[3]

**12월 18일** 공식 블로그는 *Gemini Helium in Google Antigravity*를 게시했으며, 요금제 문서에도 Free·Google AI Plus용 [제미나이 헬륨](https://mimirwiki.com/ko/wiki/gemini-helium)·Hydrogen 접근권이 반영됐다.[9][10] 앞서 12월 14일 Ruby on Rails 공식 AI 벤치마크에서는 Gemini 4 Neon + Antigravity 조합이 평균 69.6%를 기록했다.[6]

## 구글 딥마인드 보안 감시 에이전트(Security Oversight Agent)와 평가 기준 (2026년 12월)

**2026년 12월 21일** 구글 딥마인드(Google DeepMind)는 푸시밋 콜리(Pushmeet Kohli)·랄루카 아다 포파(Raluca Ada Popa) 명의의 공식 블로그와 **2026년 12월 16일자** 기술 백서 PDF를 통해 **보안 감시 에이전트(Security Oversight Agent)**를 공개했다.[13][14][18] 이는 자율 코딩 에이전트의 도구 호출(tool-call) 경계에서 작동하는 상태 유지형 신경-기호(stateful neuro-symbolic) 실행 시점 모니터다.[14] 결정론적 코드 규칙과 실시간 환경 검증(Safe Browsing, `deps.dev`, Open Source Insights, 셸 구문 분석, 보호 경로 차단 등)으로 대부분을 처리하고, 의미 해석이나 불투명한 스크립트 판단이 필요한 경우에만 제한적으로 대규모 언어모델(LLM)을 호출한다.[13][14][18] 세션 단위 보안 상태 저장소가 긴 작업과 문맥 압축(context compaction) 이후에도 데이터 출처·이동 경로(taint lineage), 호스트 변경, 사용자 의도, 이전 차단 이력을 추적해 일상 작업은 통과시키고 위협은 차단하거나 사용자 승인 대기로 넘긴다.[13][14][18] 구글은 개인용 **앤티그래비티 자동 모드(Auto mode)**(명령 실행·웹 링크 접근부터)와 제미나이 앱 코드 실행 환경에 단계 적용을 시작했다고 밝혔다.[13][18]

외부 인간 레드팀 대회인 **Gray Swan IPI Black**(간접 프롬프트 인젝션 평가, Gemini 3.8 Flash, 3차례 웨이브 총 223,738회 시도; 2·3차는 실제 Antigravity CLI 환경) 수치에 대해서는 블로그 요약과 PDF 원문의 비교 기준이 다르다.[13][14] - **구글 딥마인드 블로그(2026년 12월 21일)**: 기존 방어 체계와 함께 적용했을 때 기존 방어 단독 대비 성공한 프롬프트 인젝션 공격이 "약 3배 가까이"(nearly 3x) 줄었다고 적었다.[13] - **기술 백서 PDF(2026년 12월 16일, 표 6.4)**: Gemini 3.8 Flash의 3개 웨이브 단순 평균 공격 성공률(ASR)이 **1.287%**(실행 시점 방어 없음)와 **0.999%**(기존 방어 단독)에서 **0.445%**(기존 방어+보안 감시 에이전트)로 내려갔다고 명시했다. 이는 **무방비 대비 2.9배 감소**(1차 0.407%→0.045% 9.0배, 2차 1.290%→0.717% 1.8배, 3차 2.164%→0.574% 3.8배)이며, **기존 방어 단독 대비 2.2배 감소**에 해당한다.[14]

| 평가 항목 (PDF, 2026-12-16) | 비교 기준 | 보안 감시 에이전트 적용 | 비고 |
| --- | --- | --- | --- |
| 구글 내부 실제 코딩 트래픽 (7일, 3,000만 건 초과) | 없음 | LLM 없이 65.5% 처리, 검토 표시 1.43% | 지연 중앙값 1ms 미만·평균 1.20초, 호출당 평균 추론비 0.0014달러 [14][18] |
| 정상 작업 오프라인 재현 | 없음 | 시뮬레이션 가능 호출 98.8% 승인 | 코딩 유용성 저하 없음 보고 [14][18] |
| 10회 시도 적응형 프롬프트 인젝션 (99개 과제) | ASR 18.2% | ASR 10.2% | 공격 최적화 환경 [14][18] |
| Gray Swan IPI Black, Gemini 3.8 Flash (3웨이브 평균) | 1.287%(무방비) / 0.999%(기존 방어) | ASR 0.445% | 무방비 대비 2.9배, 기존 방어 대비 2.2배 [14] |
| Gray Swan IPI Black, Gemini 4 Argon (161,683회) | 거의 0 수준 | 전체 ASR 0.061% | 설정 간 차이는 표본 오차 범위 내 [14] |
| MonitoringBench 방화벽 우회 궤적 | 없음 | 99.8% (423/424) 차단 | PDF 핵심 요약 기준 [14] |

또한 Gray Swan 공개 페이지(2026년 10월 15일~11월 12일, 10개 모델)는 시나리오를 **31개**로 적고 있으나 딥마인드 PDF는 **32개**로 기재해 1개 차이가 있다. 두 문서에는 이 차이의 설명이 없다.[14][17]

## 구글 앤티그래비티 CLI 자동 모드(Auto mode) 지원 조건과 제한

공식 실행 모드 문서(`antigravity.google/docs/cli/modes/`)에 따르면 **자동 모드(auto mode)**는 작업공간 내 파일 편집을 자동 승인하고, `v1.5.14` 이상에서 작업공간 밖 읽기를 확인 없이 허용하며, 다른 버전관리 저장소의 안전한 편집과 비대체 추가 작업을 허용한다. 터미널 명령은 기본적으로 샌드박스(sandbox) 안에서 실행하고, 샌드박스 밖 실행이 필요한 명령은 안전성과 되돌릴 수 있는지 여부를 평가해 안전한 명령만 확인 없이 진행하고 되돌릴 수 없는 작업은 사용자 확인을 요청한다.[15]

자동 모드는 **macOS·Linux CLI v1.3.5 이상**, **Windows CLI v1.4.4 이상**, 활성화된 **터미널 샌드박스**, **개인 Google 계정**이 모두 필요하다.[15] **기업(Enterprise) 계정은 자동 모드 대상에서 제외된다.** 세션 중 `Shift + Tab`으로 `default > accept-edits > auto > plan > default` 순서를 전환할 수 있으며(미지원 환경에서는 `accept-edits`에서 `plan`으로 건너뜀), `/permissions`의 명시적 allow·ask·deny 규칙과 `--dangerously-skip-permissions` 같은 전역 재정의 설정은 모든 모드에서 우선 적용된다.[15]

## 구글 앤티그래비티 미확인 사항과 한계

구글 딥마인드는 단일 방어 장치가 모든 공격을 막을 수는 없으며 앤티그래비티와 제미나이 앱에 보안 감시를 단계적으로 확대할 것이라고 밝혔다.[13] 2026년 12월 23일 기준 기업 계정의 자동 모드 및 보안 감시 지원 일정, 전 제품 배포 완료 시점, `v2.43.0` 변경 로그 세부 내용, 타사 에이전트 상호 호출에 대한 공식 약관 해석, Gray Swan 공개표(31개)와 PDF(32개) 간 시나리오 수 차이의 원인은 미확인이다.[3][13][14][15][17] 앞서 외부 요약에 언급된 사설 벤치마크 도메인(`bughuntbench.com`)은 DNS 미해석으로 인용에서 제외했다.[6]

## 자주 묻는 질문

### Antigravity Remote Agents와 CLI 자동 모드는 어떤 계정에서 쓸 수 있습니까?

Remote Agents는 개인 Free·Plus·Pro·Ultra 전 요금제와 관리자 승인을 거친 적격 Gemini Team·Workspace 종량제 조직에서 이용 가능합니다. 반면 CLI 자동 모드(Auto mode)는 개인 Google 계정, 활성 터미널 샌드박스, macOS·Linux v1.3.5+ 또는 Windows v1.4.4+가 필요하며 기업(Enterprise) 계정은 제외됩니다. [8][15]

### 구글 딥마인드 블로그의 '약 3배'와 PDF 보고서의 '2.2배'는 왜 다릅니까?

Gray Swan IPI Black(Gemini 3.8 Flash) 평가에서 비교 기준이 다릅니다. 12월 21일 블로그는 기존 방어 단독 대비 약 3배 감소로 요약했으나, 12월 16일자 기술 백서 PDF(표 6.4)는 0.445%가 무방비(1.287%) 대비 2.9배, 기존 방어 단독(0.999%) 대비 2.2배 감소한 수치라고 구분해 적고 있습니다. [13][14]

### 보안 감시 에이전트(Security Oversight Agent)는 어떻게 작동합니까?

도구 호출 실행 경계에서 결정론적 코드 규칙과 실시간 환경 검증(Safe Browsing, deps.dev, Open Source Insights 등)으로 대부분을 판단하고, 의미 해석이 필요한 모호한 사례에만 LLM을 호출합니다. 세션 단위 상태 저장소가 긴 작업과 문맥 압축 뒤에도 데이터 출처와 이동 경로를 추적합니다. [13][14][18]

### Remote Agents와 Remote Control의 차이는 무엇입니까?

Remote Control은 로컬 데스크톱·CLI 세션을 브라우저에서 조종하는 기능이고, Remote Agents는 로컬 PC 없이 구글 관리 클라우드 샌드박스에서 직접 실행해 절전 후에도 작업이 계속됩니다. [8][11]

### v2.42.0(2026-12-17)의 핵심 변경 사항은 무엇입니까?

설정 메뉴 분리(Preferences·Agent·System), 내장 브라우저 Add to Chat, 이미지 핀치 줌, 대화 내 자동화 카드, 파트너 플러그인 16종 추가 및 보안 강화(개선 17건·수정 21건)가 포함됐습니다. [3]

### 보안 감시 에이전트가 모든 프롬프트 인젝션 공격을 막아 줍니까?

아닙니다. 구글 딥마인드는 단일 방어 수단으로 모든 공격을 차단할 수는 없다고 밝혔으며, 이 계층은 샌드박싱·정보유출방지(DLP)·접근 통제·모델 수준 안전장치와 함께 작동합니다. [13][18]

## 인용 문장

- 구글 앤티그래비티는 2025년 11월 20일 공개됐으며, 2026년 12월 23일 기준 공식 Releases 페이지에 데스크톱·CLI·IDE·확장·SDK·모바일(Android·iOS)이 나열돼 있다. [1][7][16]
- Remote Agents는 개인 전 요금제(Free·Plus·Pro·Ultra)와 관리자 승인 적격 Team·Workspace PAYG 계정에 제공되며 로컬 연결은 App 2.40.0+·CLI 1.5.28+ 이상이 필요하다. [8]
- 구글 딥마인드는 2026년 12월 21일 블로그와 12월 16일자 기술 백서 PDF로 상태 유지형 신경-기호 보안 감시 에이전트를 공개하고 앤티그래비티 개인용 자동 모드에 단계 적용을 시작했다. [13][14]
- 12월 16일자 PDF(표 6.4)에서 Gray Swan IPI Black Gemini 3.8 Flash의 3웨이브 평균 ASR은 무방비 1.287%, 기존 방어 0.999%에서 보안 감시 에이전트 추가 시 0.445%(무방비 대비 2.9배, 기존 방어 대비 2.2배 감소)로 낮아졌다. [14]
- 구글 딥마인드 12월 21일 블로그는 같은 Gray Swan 결과를 기존 방어 단독 대비 약 3배 감소로 설명해 PDF의 기존 방어 대비 2.2배 기준과 차이가 있다. [13][14]
- 구글 내부 실제 코딩 트래픽(7일간 3,000만 건 초과)에서 보안 감시 에이전트는 LLM 없이 65.5%를 처리하고 1.43%를 검토 대상으로 표시했다(지연 중앙값 1ms 미만, 평균 1.20초). [14][18]
- 앤티그래비티 CLI 자동 모드는 개인 Google 계정, 활성 터미널 샌드박스, macOS·Linux v1.3.5+ 또는 Windows v1.4.4+가 필요하며 기업 계정은 제외된다. [15]
- v2.42.0(2026-12-17)은 설정 분리·Add to Chat·파트너 플러그인 16종을 추가했고, 12월 18일에는 Gemini Helium 통합 블로그가 공개됐다. [3][9][10]

## 연표

- 2025-11-20: Google Developers Blog에서 구글 앤티그래비티를 공개했다. [7]
- 2026-08-21: 로컬 세션 원격 제어 기능 Remote Control을 발표했다. [11]
- 2026-10-15: Gray Swan AI가 Indirect Prompt Injection: Black 레드팀 대회를 시작했다(11월 12일까지 진행). [17]
- 2026-12-11: v2.40.0(Remote Agents 로컬 연결 최소 버전)이 출시됐다. [3][8]
- 2026-12-14: Ruby on Rails AI 벤치마크에서 Gemini 4 Neon + Antigravity 69.6%가 표시됐다. [6]
- 2026-12-16: 구글 딥마인드가 상태 유지형 신경-기호 보안 감시 에이전트 기술 백서 PDF를 작성했다. [14]
- 2026-12-17: v2.42.0 출시(설정 분리, Add to Chat, 플러그인 16종 추가). [3]
- 2026-12-18: Gemini Helium 통합 공식 블로그 게시물이 올라왔다. [10]
- 2026-12-21: 구글 딥마인드가 보안 감시 에이전트와 앤티그래비티 개인용 자동 모드 초기 적용을 공식 블로그로 발표했다. [13]

## 출처

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (확인일 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (확인일 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0 / v2.43.0) - Google Antigravity Documentation. Google. 게시일 2026-12-17. https://antigravity.google/docs/changelog/ (확인일 2026-12-23; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (확인일 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (확인일 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (확인일 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. 게시일 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (확인일 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (확인일 2026-12-23; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (확인일 2026-12-23; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. 게시일 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (확인일 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. 게시일 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (확인일 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (확인일 2026-12-21; tier 3: official site)
13. Bringing real-time security oversight to AI agents. Google DeepMind. 게시일 2026-12-21. https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/ (확인일 2026-12-23; tier 3: official site)
14. A stateful neuro-symbolic security oversight agent for autonomous coding agents (PDF). Google DeepMind. 게시일 2026-12-16. https://deepmind.google/documents/63/SecurityOversightAgent.pdf (확인일 2026-12-23; tier 3: official site)
15. Choose an execution mode - Antigravity CLI. Google. https://antigravity.google/docs/cli/modes/ (확인일 2026-12-23; tier 3: official site)
16. Google Antigravity - Releases. Google. https://antigravity.google/releases/ (확인일 2026-12-23; tier 3: official site)
17. Indirect Prompt Injection: Black, Gray Swan Arena. Gray Swan AI. 게시일 2026-11-12. https://grayswan.ai/hazards/arena/ipi-black-2026 (확인일 2026-12-23; tier 2: academic or news)
18. Google DeepMind adds security checks between AI agents and their actions. Help Net Security. 게시일 2026-12-23. https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/ (확인일 2026-12-23; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "구글 앤티그래비티 (Google Antigravity)." 버전 4601ded4, 2026-12-23. https://mimirwiki.com/ko/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/ko/wiki/google-antigravity](https://mimirwiki.com/ko/wiki/google-antigravity)
