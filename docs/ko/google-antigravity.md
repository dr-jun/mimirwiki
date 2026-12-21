---
title: "구글 앤티그래비티 (Google Antigravity)"
subtitle: "데스크톱 앱·웹·CLI·클라우드 Remote Agents를 결합한 구글의 에이전틱 개발 플랫폼"
canonical_url: https://mimirwiki.com/ko/wiki/google-antigravity
language: ko
page_class: entity
revision_sha256: 5dc65edf5dfa09603a25a7f564258227d7bb55048334fcc68a5e9da8b6e7d934
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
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

> 2025년 11월 20일 공개된 구글 앤티그래비티는 2026년 12월 17일 v2.42.0 출시, 12월 18일 Gemini Helium 공식 통합 블로그 공개와 함께, 격리 클라우드 환경에서 실행되는 Remote Agents를 Free·Google AI Plus·Pro·Ultra 전 개인 요금제와 적격 Gemini Team·Workspace 종량제 조직에 개방했다.

구글 앤티그래비티(Google Antigravity)는 개발자가 데스크톱 앱·웹·CLI(agy)·내장 브라우저에서 자율 AI 코딩 에이전트에 작업을 위임·관리하는 구글의 에이전틱 소프트웨어 개발 플랫폼이다. 2026년 12월 기준 v2.42.0과 Gemini Helium 통합이 적용됐고 Remote Agents가 개인 전체 요금제에 열렸다.

**다른 이름:** Google Antigravity, Antigravity App, Antigravity Remote Agents

## 핵심 정보

- **개발사:** Google [7]
- **최초 공개:** 2025-11-20 [7]
- **최신 버전:** v2.42.0 (2026-12-17) (기준 2026-12-21) [3]
- **Remote Agents 개방:** 전 개인 요금제 (Free·Plus·Pro·Ultra) [8]
- **최근 모델 통합:** Gemini Helium (2026-12-18 블로그) [10]

## 기본 정보

- **플랫폼명:** Google Antigravity [1]
- **개발사:** Google [7]
- **최초 발표:** 2025년 11월 20일 [7]
- **변경 로그 버전:** v2.42.0 (2026년 12월 17일) [3]
- **Remote Agents(개인):** Free, Google AI Plus, Pro, Ultra [8]
- **로컬 최소 버전:** App 2.40.0+ / CLI 1.5.28+ (웹 제한 없음) [8]
- **예약 자동화:** Pro·Ultra·Gemini Team·Workspace PAYG [8]
- **연계 도구:** 구글 앤티그래비티 CLI (agy) [2]

## 구글 앤티그래비티 범위와 Remote Agents·Remote Control 구분

2025년 11월 20일 공개된 **구글 앤티그래비티**는 데스크톱 앱·웹·편집기·내장 브라우저와 [구글 앤티그래비티 CLI](https://mimirwiki.com/ko/wiki/google-antigravity-cli)(`agy`)를 아우르는 에이전틱 개발 플랫폼이다.[1][2][5][7]

구글은 두 원격 기능을 구분한다. **Remote Control**(2026년 8월 21일 블로그)은 로컬 PC·CLI 세션을 브라우저에서 원격 제어하는 기능이고, **Remote Agents**는 격리된 구글 관리 클라우드 환경에서 직접 세션을 실행해 노트북 절전이나 브라우저 종료 뒤에도 작업을 이어간다.[8][11]

## Remote Agents 요금제별 제공 조건 (2026년 12월)

공식 문서 기준 **Remote Agents** 이용 조건은 다음과 같다.[8][9]

| 요금제·계정 | Remote Agents | 클라우드 예약 자동화 | 주요 할당·모델 |
| --- | --- | --- | --- |
| 개인 Free · Google AI Plus | 이용 가능 | 미포함 | 주간 갱신 할당량, [제미나이 헬륨](https://mimirwiki.com/ko/wiki/gemini-helium)·Hydrogen [8][9] |
| 개인 Google AI Pro · Ultra | 이용 가능 | 포함 | 5시간/주간 확대 할당량, 프런티어 Gemini·파트너 모델 [8][9] |
| 적격 Gemini Team · Workspace PAYG | 관리자 활성화(`Hosted remote agents`) | 포함 | Admin Console 기본 꺼짐, 단독 체험·Enterprise 제외 [8][12] |

로컬 앱·CLI 연결에는 **Antigravity App 2.40.0 이상** 또는 **CLI 1.5.28 이상**이 필요하다(웹은 최소 버전 없음).[8]

## v2.42.0 업데이트(12/17)와 Gemini Helium 통합

**2026년 12월 17일** 배포된 **v2.42.0**은 설정을 Preferences·Agent·System으로 분리하고 내장 브라우저 선택기 `Add to Chat`, 이미지 트랙패드 핀치 줌, 대화 내 자동화 카드, 마켓플레이스 파트너 플러그인 16종, 브라우저 보안·엔터프라이즈 정책 강화(개선 17건·수정 21건)를 추가했다.[3]

**12월 18일** 공식 블로그는 *Gemini Helium in Google Antigravity*를 게시했으며, 요금제 문서에도 Free·Google AI Plus용 [제미나이 헬륨](https://mimirwiki.com/ko/wiki/gemini-helium)·Hydrogen 접근권이 반영됐다.[9][10] 앞서 12월 14일 Ruby on Rails 공식 AI 벤치마크에서는 Gemini 4 Neon + Antigravity 조합이 평균 69.6%를 기록했다.[6]

## 구글 앤티그래비티 미확인 사항

2026년 12월 21일 기준 외부 요약에서 언급된 사설 벤치마크 도메인(`bughuntbench.com`)은 DNS 미해석으로 원문 확인이 불가해 인용에서 제외했다. 유료 Pro 대비 체험 요금제의 정확한 할당량 차이, 모바일 전용 앱 일정, 타사 에이전트 상호 호출에 대한 공식 약관 해석은 미확인이다.[9][6]

## 자주 묻는 질문

### Antigravity Remote Agents는 어떤 요금제에서 쓸 수 있습니까?

개인 Free, Google AI Plus, Pro, Ultra 전 요금제에서 이용 가능합니다. 업무 계정은 적격 Gemini Team과 Workspace 종량제 조직에서 관리자가 Admin Console의 Hosted remote agents를 켜면 됩니다(단독 체험·Enterprise 제외). [8]

### Remote Agents와 Remote Control의 차이는 무엇입니까?

Remote Control은 로컬 데스크톱·CLI 세션을 브라우저에서 조종하는 기능이고, Remote Agents는 로컬 PC 없이 구글 관리 클라우드 샌드박스에서 직접 실행해 절전 후에도 작업이 계속됩니다. [8][11]

### v2.42.0(2026-12-17)의 핵심 변경 사항은 무엇입니까?

설정 메뉴 분리(Preferences·Agent·System), 내장 브라우저 Add to Chat, 이미지 핀치 줌, 대화 내 자동화 카드, 파트너 플러그인 16종 추가 및 보안 강화(개선 17건·수정 21건)가 포함됐습니다. [3]

### Free·Google AI Plus 요금제에서 어떤 모델을 쓸 수 있습니까?

공식 요금제 문서 기준 주간 갱신 할당량 내에서 Gemini Helium과 Gemini Hydrogen 모델을 사용할 수 있습니다. [9][10]

## 인용 문장

- 구글 앤티그래비티는 2025년 11월 20일 공개된 데스크톱·웹·CLI·브라우저 기반 에이전틱 개발 플랫폼이다. [1][5][7]
- Remote Agents는 개인 전 요금제(Free·Plus·Pro·Ultra)와 관리자 승인 적격 Team·Workspace PAYG 계정에 제공된다. [8]
- 클라우드 예약 자동화는 Pro·Ultra·Team·Workspace PAYG가 필요하며 로컬 연결은 App 2.40.0+·CLI 1.5.28+ 이상이 요구된다. [8][12]
- v2.42.0(2026-12-17)은 설정 분리, 브라우저 Add to Chat, 파트너 플러그인 16종, 개선 17건·수정 21건을 포함했다. [3]
- 2026년 12월 18일 Gemini Helium 통합 블로그가 공개됐고 요금제 문서에 Free·Plus용 Helium·Hydrogen 접근권이 명시됐다. [9][10]
- 모바일 전용 앱 일정과 타사 에이전트 상호 호출 공식 약관 해석은 2026년 12월 21일 기준 미확인이다. [9]

## 연표

- 2025-11-20: Google Developers Blog에서 구글 앤티그래비티를 공개했다. [7]
- 2026-08-21: 로컬 세션 원격 제어 기능 Remote Control을 발표했다. [11]
- 2026-12-11: v2.40.0(Remote Agents 로컬 연결 최소 버전)이 출시됐다. [3][8]
- 2026-12-14: Ruby on Rails AI 벤치마크에서 Gemini 4 Neon + Antigravity 69.6%가 표시됐다. [6]
- 2026-12-17: v2.42.0 출시(설정 분리, Add to Chat, 플러그인 16종 추가). [3]
- 2026-12-18: Gemini Helium 통합 공식 블로그 게시물이 올라왔다. [10]

## 출처

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (확인일 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (확인일 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0) - Google Antigravity Documentation. Google. 게시일 2026-12-17. https://antigravity.google/docs/changelog/ (확인일 2026-12-21; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (확인일 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (확인일 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (확인일 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. 게시일 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (확인일 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (확인일 2026-12-21; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (확인일 2026-12-21; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. 게시일 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (확인일 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. 게시일 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (확인일 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (확인일 2026-12-21; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "구글 앤티그래비티 (Google Antigravity)." 버전 5dc65edf, 2026-12-21. https://mimirwiki.com/ko/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/ko/wiki/google-antigravity](https://mimirwiki.com/ko/wiki/google-antigravity)
