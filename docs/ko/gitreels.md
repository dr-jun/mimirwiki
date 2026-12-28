---
title: "깃릴스 (GitReels)"
subtitle: "깃허브 저장소를 20초 움직이는 영상으로 만드는 웹 서비스"
canonical_url: https://mimirwiki.com/ko/wiki/gitreels
language: ko
page_class: entity
revision_sha256: 7402551fabff0cafadcab8591b2ed6ccf5c48200360012b03381e65d0a4b3866
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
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

> 깃릴스(gitreels.com)는 깃허브(GitHub) 프로젝트를 20초짜리 움직이는 소개 영상으로 만드는 웹 서비스다. Claude가 프로젝트의 README를 읽고 만든다. 깃허브 주소에서 hub를 reels로 바꾸면 된다. github.com/owner/repo가 gitreels.com/owner/repo가 된다. 아직 영상이 없는 프로젝트는 GitHub로 로그인해야 새로 만들 수 있다. WebP와 MP4로 내려받을 수 있고, 저장소 주인이 아니어도 README에 넣자고 제안할 수 있다. 2026년 12월 28일 첫 화면에는 최근 릴 546개가 있었다.

깃릴스(GitReels, gitreels.com)는 깃허브(GitHub) 저장소를 소개하는 20초짜리 움직이는 영상(릴)을 만드는 웹 서비스다. [Claude](/wiki/claude)가 저장소의 README 문서를 읽고 무엇을 하는 프로젝트이고 왜 쓸모 있는지를 요약해 보여 준다. 만든 릴은 README 맨 위에 넣거나 WebP, MP4 파일로 내려받을 수 있다.

**다른 이름:** GitReels, gitreels.com, 깃릴스

## 핵심 정보

- **웹사이트·주소 규칙:** gitreels.com/owner/repo (hub를 reels로 변경) [1]
- **길이·내려받기 형식:** 20초 릴, WebP 및 MP4 [2]
- **공개 목록 (2026-12-28):** 첫 화면에 최근 릴 546개 (기준 2026-12-28) [1]
- **글 광고 가격:** 1주 29달러 (세금 별도, Polar 결제) (기준 2026-12-28) [6]
- **사이트 기재 방문자:** 2026-12-10 이후 3,661명 (회사 기재 숫자) (기준 2026-12-28) [6]

## 기본 정보

- **이름:** 깃릴스 (GitReels) [1]
- **유형:** 웹 서비스 [1]
- **웹사이트:** https://gitreels.com/ [1]
- **주소 규칙:** gitreels.com/owner/repo [1]
- **사용 AI:** Claude (저장소 README 읽기) [1]
- **출력 형식:** 20초 릴, WebP, MP4, README 배지 [2]
- **화면 언어:** 영어, 한국어, 중국어 [1]
- **로그인:** GitHub 계정 [3]
- **스폰서 글 광고:** 1주 29달러 (세금 별도, 최대 6개 순환) (기준 2026-12-28) [6]
- **연결된 도구:** dr-jun/awesome-showreels (MIT 라이선스) [4]

## GitReels란

GitReels(`gitreels.com`)는 깃허브(GitHub) 저장소를 소개하는 20초짜리 움직이는 영상(릴)을 만드는 웹 서비스다.[1] [Claude](https://mimirwiki.com/ko/wiki/claude)가 저장소의 README 문서를 읽고 무엇을 하는 프로젝트이고 왜 쓸모 있는지를 짧은 모션 그래픽(motion graphics)으로 정리한다.[1]

화면 언어는 영어(`EN`), 한국어(`한`), 중국어(`中`)를 지원한다.[1] `robots.txt` 파일에 따르면 AI 봇 등 자동 수집기에 저장소 페이지를 열어 두고 `/api/` 경로만 막아 둔다.[7]

## 릴 만드는 방법

GitReels는 깃허브 주소를 바꿔 쓰는 방식으로 릴 페이지를 열거나 새 릴을 만든다.[1][3]

1. `github.com/owner/repo` 같은 깃허브 주소에서 `hub`를 `reels`로 바꿔 `gitreels.com/owner/repo`로 접속한다.[1] 2. 아직 릴이 없는 저장소는 GitHub 계정으로 로그인해야 새로 만들 수 있다.[3] 저장소 주인은 로그인해서 직접 만든 릴을 올릴 수도 있다.[2][3] 3. 같은 저장소의 릴을 여러 버전(`dr-jun/awesome-showreels`의 경우 `v1`~`v4`)으로 보관한다.[2] 4. 완성된 릴은 움직이는 이미지인 `WebP`나 영상 파일인 `MP4`로 내려받는다.[2]

## README에 넣기와 풀 리퀘스트 제안

GitReels는 저장소 README 맨 위에 넣을 수 있는 `GitHub HTML`과 `Markdown` 코드를 제공한다.[2] "Made with GitReels"와 "Reel of the Week" 같은 배지도 함께 넣을 수 있다.[2]

저장소 주인이 아니어도 릴을 README에 넣자고 제안하는 풀 리퀘스트(pull request, 깃허브에서 변경을 제안하는 요청)를 한 번의 클릭으로 보낼 수 있다.[2] 저장소 주인은 그 요청을 받아들이거나 닫을 수 있다.[2]

## 공개 목록, 순위, 라이브러리

2026년 12월 28일 기준 GitReels 첫 화면에는 최근 릴 546개가 올라와 있다.[1] 목록은 무작위, 최신, 별 많은 순, 많이 본 순, 이름순으로 정렬할 수 있다.[1]

GitReels는 README에 릴을 넣은 저장소를 일주일 조회수와 누적 조회수로 순위를 매기며, 금요일마다 위에서 10개에 'Reel of the Week' 배지를 준다.[3][5] 라이브러리(`Library`) 화면에서는 저장(`Save`)하거나 좋아요를 누른 릴을 폴더로 모은다. 로그인하지 않으면 그 브라우저에만 남고, GitHub로 로그인하면 여러 기기에서 이어서 볼 수 있다.[5]

## 광고와 만든 도구(awesome-showreels)

GitReels는 1주에 29달러(세금 별도, Polar 결제)로 글 광고를 받는다. 넓은 화면 양옆과 릴 페이지 README 아래쪽에 최대 6개 광고가 번갈아 나온다.[6] 광고 안내 페이지에는 2026년 12월 10일부터 방문자가 3,661명이라고 적혀 있다(회사가 적은 숫자다).[6]

메뉴의 'How reels are made'는 GitHub 저장소 `dr-jun/awesome-showreels`로 연결된다.[1][4] 이 저장소는 MIT 라이선스로 공개되어 있으며, Claude Code, Codex CLI, Gemini CLI에서 저장소나 논문, 아이디어를 MP4 영상으로 만드는 기술(스킬)이다.[4]

## 자주 묻는 질문

### GitReels는 무엇인가요?

Claude가 깃허브 저장소의 README를 읽어 20초짜리 움직이는 소개 영상(릴)을 만들어 주는 웹 서비스(gitreels.com)입니다. 영어, 한국어, 중국어 화면을 지원합니다. [1]

### 내 깃허브 저장소 릴은 어떻게 만드나요?

깃허브 주소에서 hub를 reels로 바꿔 gitreels.com/owner/repo로 접속하면 됩니다. 아직 릴이 없으면 GitHub로 로그인해 새로 만들 수 있고, 저장소 주인은 직접 만든 릴을 올릴 수도 있습니다. [1][2][3]

### 로그인해야 하나요?

이미 있는 릴을 보는 것은 로그인 없이 가능하고, 저장하거나 좋아요를 누른 릴도 그 브라우저에 남습니다. 릴이 없는 저장소의 새 릴 생성, 직접 만든 릴 올리기, 풀 리퀘스트 제안, 여러 기기 라이브러리 동기화에는 GitHub 로그인이 필요합니다. [2][3][5]

### 영상 파일로 내려받을 수 있나요?

네, 릴 페이지에서 WebP(움직이는 이미지)와 MP4(영상) 형식으로 내려받을 수 있습니다. 같은 저장소의 릴을 v1~v4처럼 여러 버전으로 보관합니다. [2]

### 내 소유가 아닌 저장소 README에 릴을 넣으려면 어떻게 하나요?

릴 페이지의 GitHub HTML이나 Markdown 코드를 복사하거나, 한 번의 클릭으로 저장소 주인에게 풀 리퀘스트(변경 제안)를 보낼 수 있습니다. 받아들이거나 닫는 것은 저장소 주인이 결정합니다. [2]

### Reel of the Week은 무엇인가요?

README에 릴을 넣은 저장소를 일주일 조회수로 순위를 매겨, 금요일마다 상위 10개에 주는 배지입니다. [2][3][5]

## 인용 문장

- GitReels(gitreels.com)는 Claude가 저장소 README를 읽어 20초짜리 움직이는 소개 영상(릴)을 만드는 웹 서비스다. [1]
- 깃허브 주소의 hub를 reels로 바꾸면 릴 페이지가 열리며, 아직 릴이 없는 저장소는 GitHub로 로그인해야 생성할 수 있다. [1][3]
- GitReels는 WebP와 MP4 내려받기를 제공하고, dr-jun/awesome-showreels 예시처럼 같은 저장소의 릴을 v1~v4 등 여러 버전으로 보관한다. [2]
- GitReels는 README용 GitHub HTML·Markdown 코드와 저장소 주인에게 한 번에 보내는 풀 리퀘스트 제안 기능을 제공한다. [2]
- 2026년 12월 28일 기준 GitReels 첫 화면에는 최근 릴 546개가 있으며 무작위, 최신, 별 많은 순, 많이 본 순, 이름순으로 정렬할 수 있다. [1]
- GitReels는 README에 릴을 넣은 저장소를 일주일 조회수로 순위를 매겨 금요일마다 상위 10개에 'Reel of the Week' 배지를 준다. [3][5]
- GitReels는 Polar 결제로 1주 29달러(세금 별도) 글 광고를 받으며, 광고 페이지에 2026년 12월 10일 이후 방문자 3,661명을 기재하고 있다. [6]
- GitReels의 'How reels are made'는 Claude Code, Codex CLI, Gemini CLI에서 MP4 영상을 만드는 MIT 라이선스 저장소 dr-jun/awesome-showreels로 연결된다. [1][4]

## 출처

1. GitReels: any GitHub repo, a 20-second reel. GitReels. https://gitreels.com/ (확인일 2026-12-28; tier 3: official site)
2. dr-jun/awesome-showreels · GitReels. GitReels. https://gitreels.com/dr-jun/awesome-showreels (확인일 2026-12-28; tier 3: official site)
3. expo/expo · GitReels. GitReels. https://gitreels.com/expo/expo (확인일 2026-12-28; tier 3: official site)
4. GitHub - dr-jun/awesome-showreels: Agent skill for Claude Code, Codex & Gemini CLI that turns any repo, paper, or idea into a styled MP4 showreel.. GitHub. https://github.com/dr-jun/awesome-showreels (확인일 2026-12-28; tier 3: official site)
5. Your library · GitReels. GitReels. https://gitreels.com/library (확인일 2026-12-28; tier 3: official site)
6. Advertise on GitReels · GitReels. GitReels. https://gitreels.com/advertise (확인일 2026-12-28; tier 3: official site)
7. GitReels robots.txt. GitReels. https://gitreels.com/robots.txt (확인일 2026-12-28; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "깃릴스 (GitReels)." 버전 7402551f, 2026-12-28. https://mimirwiki.com/ko/wiki/gitreels
---

Canonical page: [https://mimirwiki.com/ko/wiki/gitreels](https://mimirwiki.com/ko/wiki/gitreels)
