---
title: "깃릴스 (GitReels)"
subtitle: "깃허브 저장소를 20초 모션 그래픽 릴로 변환하는 웹 서비스"
canonical_url: https://mimirwiki.com/ko/wiki/gitreels
language: ko
page_class: entity
revision_sha256: f75ff7fe666ff311bdf9a04b93e59430100a7fa65e4dafd4f249cdee428189d8
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 4
alternates:
  md: https://mimirwiki.com/ko/wiki/gitreels.md
  txt: https://mimirwiki.com/ko/wiki/gitreels.txt
  json: https://mimirwiki.com/ko/wiki/gitreels.json
  jsonld: https://mimirwiki.com/ko/wiki/gitreels.jsonld
translations:
  en: https://mimirwiki.com/wiki/gitreels
  ja: https://mimirwiki.com/ja/wiki/gitreels
  zh: https://mimirwiki.com/zh/wiki/gitreels
  es: https://mimirwiki.com/es/wiki/gitreels
  de: https://mimirwiki.com/de/wiki/gitreels
  fr: https://mimirwiki.com/fr/wiki/gitreels
  pt: https://mimirwiki.com/pt/wiki/gitreels
  ru: https://mimirwiki.com/ru/wiki/gitreels
  it: https://mimirwiki.com/it/wiki/gitreels
  hi: https://mimirwiki.com/hi/wiki/gitreels
  ar: https://mimirwiki.com/ar/wiki/gitreels
---

> Canonical page: [https://mimirwiki.com/ko/wiki/gitreels](https://mimirwiki.com/ko/wiki/gitreels)

# 깃릴스 (GitReels)

> 깃릴스(GitReels)는 gitreels.com에서 운영되는 웹 애플리케이션으로, 깃허브 저장소 주소의 github.com/owner/repo를 gitreels.com/owner/repo로 바꾸면 20초 분량의 README 상단용 모션 그래픽 릴을 생성한다. 클로드가 README를 읽어 프로젝트의 내용과 의의를 요약하며, WebP 미리보기, README 배지 스니펫, 검색 가능한 공개 릴 라이브러리를 함께 제공한다.

깃릴스(GitReels, gitreels.com)는 깃허브(GitHub) 저장소를 README 상단 삽입용 20초 모션 그래픽(motion-graphics) 릴로 변환하는 웹 서비스이다. 사용자가 깃허브 주소의 "hub"를 "reels"로 바꾸면 클로드(Claude)가 저장소 README를 읽어 릴을 생성한다. 플랫폼은 WebP 미리보기, README 배지 코드, 검색 가능한 공개 릴 라이브러리를 제공한다.

**다른 이름:** GitReels, gitreels.com, 깃릴스

## 핵심 정보

- **웹사이트:** https://gitreels.com/ [1]
- **릴 길이:** 20초 [1]
- **공개 라이브러리 규모:** 495개 릴 (기준 2026-12-10) [1]
- **인터페이스 언어:** 영어, 한국어, 중국어 (기준 2026-12-10) [1]

## 기본 정보

- **서비스명:** 깃릴스 (GitReels) [1]
- **유형:** 웹 애플리케이션 [1]
- **웹사이트:** https://gitreels.com/ [1]
- **주소 패턴:** gitreels.com/owner/repo [1]
- **사용 AI 모델:** 클로드 (Claude) [1]
- **제공 산출물:** 20초 릴, WebP 미리보기, README 배지 [1]
- **로그인 방식:** 깃허브 (GitHub) [1]
- **연관 저장소:** dr-jun/awesome-showreels (MIT 라이선스) [4]

## 깃릴스 개요

깃릴스(GitReels)는 gitreels.com에서 제공되는 웹 애플리케이션으로, 깃허브(GitHub) 저장소를 짧은 모션 그래픽(motion-graphics) 릴로 제작한다.[1] 저장소 관리자가 깃허브 README 상단에 프로젝트 요약을 시각적으로 배치할 수 있도록 돕는 데 초점을 둔다.[1]

깃릴스는 주소 치환 방식을 사용한다. 깃허브 저장소 주소에서 "hub"를 "reels"로 바꿔 `github.com/owner/repo` 대신 `gitreels.com/owner/repo`에 접속하면 해당 저장소의 릴이 생성된다.[1] 생성된 공개 릴 페이지(예: `dr-jun/awesome-showreels`)는 사이트에서 바로 열람할 수 있다.[2]

## 깃릴스 생성 흐름과 삽입 기능

깃릴스는 클로드(Claude)가 대상 저장소의 README를 읽고 프로젝트가 무엇이며 왜 중요한지 설명하는 20초 분량의 모션 그래픽 릴을 제작하는 구조로 작동한다.[1] 결과물은 깃허브 README 상단에 삽입하기 적합한 형식으로 구성된다.[1]

깃릴스는 WebP 미리보기 이미지와 함께 "Made with GitReels", "Reel of the Week" 같은 README 배지 스니펫을 제공한다.[1] 저장소 관리자는 이 코드를 깃허브 문서에 직접 복사해 붙여 넣을 수 있다.[1][2]

## 깃릴스 인터페이스와 공개 라이브러리

깃릴스는 영어(`EN`), 한국어(`한`), 중국어(`中`) 다국어 사용자 인터페이스(UI)를 제공하며 깃허브 계정 로그인을 지원한다.[1] 2026-12-10 기준 홈페이지에는 검색 가능한 공개 릴 495건이 표시되어 있다.[1]

깃릴스 공개 라이브러리는 무작위(Random), 최신순(Newest), 스타순(Most stars), 조회순(Most watched), 이름순(Name) 정렬을 지원한다.[1] 사이트 루트에는 크롤러 정책을 담은 `robots.txt` 파일이 공개되어 있다.[3]

## 깃릴스 연관 오픈소스 생태계

깃릴스는 MIT 라이선스로 공개된 오픈소스 저장소 `dr-jun/awesome-showreels`에서도 참조된다.[4] 해당 저장소는 클로드 코드(Claude Code), 코덱스 CLI(Codex CLI), 제미나이 CLI(Gemini CLI)용 에이전트 스킬로, 저장소나 논문, 브랜드, 아이디어를 스타일이 적용된 MP4 쇼릴로 변환하는 도구이다.[4]

깃릴스 릴과 배지는 `dr-jun/awesome-showreels`의 README에 직접 삽입되어 있으며 gitreels.com에도 해당 저장소의 공개 릴 페이지가 올라와 있다.[2][4] 2026-12-10 기준 요금제, 월간 활성 사용자 수, 내부 렌더링 지연 시간, 서버 인프라 구성은 공개 페이지에 명시되어 있지 않다.[1]

## 자주 묻는 질문

### 깃릴스에서 저장소 릴은 어떻게 만드나요?

깃허브 저장소 주소에서 "hub"를 "reels"로 바꿔 github.com/owner/repo를 gitreels.com/owner/repo로 입력하면 됩니다. 이후 클로드가 저장소 README를 읽어 20초 모션 그래픽 릴을 생성합니다. [1]

### 깃릴스는 깃허브 README용으로 어떤 자료를 제공하나요?

README 상단 삽입용 20초 모션 그래픽 릴과 WebP 미리보기, 그리고 "Made with GitReels"와 "Reel of the Week" 같은 배지 스니펫을 제공합니다. [1]

### 깃릴스 라이브러리는 어떤 언어와 정렬 기준을 지원하나요?

2026-12-10 기준 영어, 한국어, 중국어 인터페이스를 제공하며, 495개의 공개 릴을 무작위, 최신순, 스타순, 조회순, 이름순으로 정렬할 수 있습니다. [1]

### 깃릴스와 awesome-showreels 저장소는 어떤 관계인가요?

MIT 라이선스의 dr-jun/awesome-showreels 저장소는 Claude Code, Codex CLI, Gemini CLI에서 MP4 쇼릴을 만드는 에이전트 스킬이며, README에 깃릴스 릴과 배지를 삽입해 사용하고 있습니다. [2][4]

## 인용 문장

- 깃릴스는 깃허브 저장소 주소의 "hub"를 "reels"로 바꾸면 해당 저장소를 20초 모션 그래픽 릴로 변환한다. [1]
- 깃릴스는 클로드가 저장소 README를 읽어 프로젝트 내용과 의의를 설명하는 릴을 생성하는 방식을 사용한다. [1]
- 깃릴스는 WebP 미리보기와 "Made with GitReels", "Reel of the Week" 같은 README 배지 스니펫을 제공한다. [1]
- 2026-12-10 기준 깃릴스는 영어, 한국어, 중국어 UI와 검색 가능한 495개의 공개 릴 라이브러리를 제공한다. [1]
- MIT 라이선스 저장소 dr-jun/awesome-showreels는 README에 깃릴스 릴과 배지를 삽입해 참조하고 있다. [2][4]

## 출처

1. GitReels official homepage. GitReels. https://gitreels.com/ (확인일 2026-12-10; tier 3: official site)
2. GitReels sample reel page for dr-jun/awesome-showreels. GitReels. https://gitreels.com/dr-jun/awesome-showreels (확인일 2026-12-10; tier 3: official site)
3. GitReels robots.txt crawler policy. GitReels. https://gitreels.com/robots.txt (확인일 2026-12-10; tier 3: official site)
4. dr-jun/awesome-showreels GitHub repository. GitHub. https://github.com/dr-jun/awesome-showreels (확인일 2026-12-10; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "깃릴스 (GitReels)." 버전 f75ff7fe, 2026-12-10. https://mimirwiki.com/ko/wiki/gitreels
---

Canonical page: [https://mimirwiki.com/ko/wiki/gitreels](https://mimirwiki.com/ko/wiki/gitreels)
