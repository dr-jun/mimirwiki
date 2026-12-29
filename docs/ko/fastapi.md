---
title: "FastAPI (패스트API)"
subtitle: "파이썬으로 웹 API를 만드는 프레임워크, 0.169.0부터 MCP 지원"
canonical_url: https://mimirwiki.com/ko/wiki/fastapi
language: ko
page_class: entity
revision_sha256: 7319645ae51f9b1244857c0eb81ad61a60004fe4cfd7010b364b5449586bd1fc
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/ko/wiki/fastapi.md
  txt: https://mimirwiki.com/ko/wiki/fastapi.txt
  json: https://mimirwiki.com/ko/wiki/fastapi.json
  jsonld: https://mimirwiki.com/ko/wiki/fastapi.jsonld
translations:
  en: https://mimirwiki.com/wiki/fastapi
  ja: https://mimirwiki.com/ja/wiki/fastapi
  zh: https://mimirwiki.com/zh/wiki/fastapi
  es: https://mimirwiki.com/es/wiki/fastapi
  de: https://mimirwiki.com/de/wiki/fastapi
  fr: https://mimirwiki.com/fr/wiki/fastapi
  pt: https://mimirwiki.com/pt/wiki/fastapi
  ru: https://mimirwiki.com/ru/wiki/fastapi
  it: https://mimirwiki.com/it/wiki/fastapi
  hi: https://mimirwiki.com/hi/wiki/fastapi
  ar: https://mimirwiki.com/ar/wiki/fastapi
---

> Canonical page: [https://mimirwiki.com/ko/wiki/fastapi](https://mimirwiki.com/ko/wiki/fastapi)

# FastAPI (패스트API)

> FastAPI는 파이썬으로 웹 API를 만드는 무료 오픈소스 프레임워크다. 웹 API는 다른 프로그램이 데이터나 기능을 요청하는 창구다. 최신 버전은 2026년 12월 28일에 나온 0.170.1이고 파이썬 3.11 이상이 필요하다. 0.169.0부터는 MCP 서버도 돌릴 수 있어, ChatGPT나 Claude 같은 AI 비서가 FastAPI로 만든 기능을 쓸 수 있다. 웹 API에 걸어 둔 로그인 검사는 MCP 도구를 보호하지 않아 인증을 따로 넣어야 한다. 2024년 설문에서 파이썬 개발자의 38%가 FastAPI를 쓴다고 답했다. Django(35%)와 Flask(34%)보다 많다.

FastAPI(패스트API)는 파이썬(Python)으로 웹 API를 만드는 무료 오픈소스 프레임워크다. 웹 API는 다른 프로그램이 데이터나 기능을 요청하는 온라인 서비스의 창구를 말한다. 세바스티안 라미레스(Sebastián Ramírez)가 만들었고 첫 버전은 2018년 12월 8일에 나왔다. 2026년 12월 27일에 나온 0.169.0부터는 모델 컨텍스트 프로토콜(MCP)로 AI 비서에게도 파이썬 함수를 제공할 수 있다.

**다른 이름:** 패스트API, 패스트 API, FastAPI 프레임워크

## 핵심 정보

- **라이선스:** MIT, 무료 (기준 2026-12-29) [4]
- **첫 버전:** 0.1.0, 2018년 12월 8일 (기준 2026-12-29) [5]
- **최신 버전:** 0.170.1, 2026년 12월 28일 (기준 2026-12-29) [2]
- **MCP 지원:** 0.169.0(2026년 12월 27일)부터 (기준 2026-12-29) [1]
- **필요한 파이썬 버전:** 3.11 이상 (기준 2026-12-29) [6]
- **쓰는 사람:** 2024년 설문에 답한 파이썬 개발자의 38% (기준 2026-12-29) [7]

## 기본 정보

- **이름:** FastAPI (패스트API) [3]
- **종류:** 파이썬으로 웹 API를 만드는 오픈소스 프레임워크 [3]
- **만든 사람:** 세바스티안 라미레스 (Sebastián Ramírez) [6]
- **라이선스:** MIT [4]
- **첫 버전:** 0.1.0 (2018년 12월 8일) [5]
- **최신 버전:** 0.170.1 (2026년 12월 28일) [2]
- **필요한 파이썬 버전:** 3.11 이상 [6]
- **바탕이 된 라이브러리:** Starlette, Pydantic [3]
- **MCP 지원:** 0.169.0부터, FastMCP 이용 [1]
- **GitHub 별:** 약 105,900개 (2026년 12월 29일 기준) [4]
- **공식 사이트:** fastapi.tiangolo.com [3]

## FastAPI가 하는 일

FastAPI는 파이썬으로 웹 API를 만드는 프레임워크다.[3] 프레임워크는 자주 쓰는 부품을 미리 만들어 둔 묶음이라, 개발자가 모든 것을 직접 쓰지 않아도 된다. 개발자는 보통의 파이썬 함수를 쓰고 입력값이 어떤 종류인지 표시한다.[3] FastAPI는 그 표시에 맞는지 요청을 검사하고, API를 설명하는 웹 페이지도 만들어 준다.[3]

FastAPI는 다른 파이썬 라이브러리 두 개를 바탕으로 한다. Starlette가 웹 처리를, Pydantic이 데이터 검사를 맡는다.[3] 세바스티안 라미레스가 만들었고, 무료로 쓸 수 있는 MIT 라이선스로 공개했다.[4][6] 첫 버전 0.1.0은 2018년 12월 8일에 나왔다.[5] 최신 버전에는 파이썬 3.11 이상이 필요하다.[6]

## FastAPI의 최근 버전

FastAPI는 2026년 12월 25일부터 28일까지 새 버전을 다섯 번 냈다.[2] 최신 버전은 0.170.1이다.[2]

| 버전 | 날짜 | 바뀐 점 |
| --- | --- | --- |
| 0.168.5 | 2026년 12월 25일 | 주소가 많은 앱에서 요청을 더 빠르게 처리 |
| 0.169.0 | 2026년 12월 27일 | MCP 지원 추가 |
| 0.169.1 | 2026년 12월 27일 | 요청 값 하나하나를 검사하는 방식 수정 |
| 0.170.0 | 2026년 12월 28일 | `GET` 주소에서 `HEAD` 요청에 자동으로 응답 |
| 0.170.1 | 2026년 12월 28일 | `205` 응답의 오류 수정 |

0.168.5의 속도는 FastAPI 개발진이 직접 쟀다. 주소가 600개인 시험에서 반복되는 요청을 0.168.4보다 2~9배 빠르게 처리했다.[2] 개발진은 실제 앱의 효과가 앱이 하는 다른 일에 따라 다르다고 적었다.[2]

FastAPI는 아직 1.0에 이르지 않았다. 0.169에서 0.170처럼 가운데 숫자가 바뀔 때 기존 코드가 돌아가지 않는 변경이 들어갈 수 있다.[11] 공식 문서는 그래서 쓰는 버전을 고정하라고 안내한다.[11]

## FastAPI에 MCP 서버를 넣는 방법

모델 컨텍스트 프로토콜(MCP)은 AI 앱이 다른 프로그램의 기능을 찾아 쓰게 하는 표준이다.[1][10] FastAPI에서는 세 단계로 넣는다.[1]

- MCP 항목을 넣어 FastAPI를 설치한다: `uv add "fastapi[standard,mcp]"`
- 앱에 MCP 서버를 만든다: `mcp = app.mcp()`
- AI 앱이 써도 되는 함수 위에 `@mcp.tool`을 적는다

그러면 앱의 `/mcp` 주소에서 서버가 돌아간다.[1] 뒤에서는 별도의 오픈소스 프로젝트인 FastMCP가 일을 맡는다.[1] 표는 함수를 제공하는 두 방법을 비교한 것이다.[1]

| 질문 | 웹 API | MCP 도구 |
| --- | --- | --- |
| 누가 부르나 | 웹사이트, 앱, 다른 프로그램 | ChatGPT, Codex, Claude 같은 AI 앱 |
| 코드에 어떻게 표시하나 | `@app.get` 등 | `@mcp.tool` |
| 어디에 나오나 | API 설명 페이지 | MCP 서버의 도구 목록 |
| FastAPI의 로그인 검사가 적용되나 | 적용된다 | 적용되지 않는다 |

앱을 공개 주소에 올리면 `FASTAPI_PUBLIC_URL` 설정에 그 주소를 적어야 한다. FastAPI Cloud에서는 자동으로 설정된다.[1]

## FastAPI의 로그인 검사는 MCP 도구를 보호하지 않는다

개발자가 인증을 넣지 않으면, FastAPI 앱의 MCP 서버에 접근할 수 있는 누구나 도구를 쓸 수 있다.[1] FastAPI가 함수를 실행하기 전에 거치는 로그인 검사(의존성)는 MCP 도구에 적용되지 않는다. 앱 전체에 검사를 걸어 두어도 마찬가지다.[1]

도구를 보호하려면 서버를 만들 때 `app.mcp(auth=...)`처럼 FastMCP의 인증 기능을 넣는다.[1] 이미 만든 FastAPI 앱을 한꺼번에 MCP 도구로 바꾸는 다른 방법은 FastMCP 문서에 나와 있다.[9]

## FastAPI를 쓰는 개발자 비율과 호스팅 가격

파이썬 소프트웨어 재단과 젯브레인스의 2024년 설문에서 FastAPI는 가장 많이 쓰이는 파이썬 웹 프레임워크였다. 2024년 10~11월에 파이썬 개발자 3만 명 넘게 참여했다.[7]

| 연도 | FastAPI | Django | Flask |
| --- | --- | --- | --- |
| 2021 | 21% | 40% | 41% |
| 2022 | 25% | 39% | 39% |
| 2023 | 29% | 33% | 33% |
| 2024 | 38% | 35% | 34% |

PyPI Stats에 따르면 FastAPI 패키지는 2026년 12월 29일 전 한 달 동안 약 5억 8,200만 번 내려받아졌다.[12] 같은 날 GitHub 별은 약 105,900개였다. 별은 이용자가 마음에 드는 프로젝트에 남기는 표시다.[4]

FastAPI는 무료다. FastAPI 팀은 호스팅 서비스 FastAPI Cloud를 따로 판다. 2026년 12월 29일 기준 가격은 다음과 같다.[8]

| 요금제 | 한 달 가격 | 앱 수 | 팀원 수 |
| --- | --- | --- | --- |
| Hobby | 0달러 | 3개 | 1명 |
| Pro | 팀마다 20달러와 사용 요금 | 25개 | 최대 10명 |

## 자주 묻는 질문

### FastAPI는 무엇에 쓰나요?

파이썬으로 웹 API를 만들 때 씁니다. 웹 API는 웹사이트, 앱, 다른 프로그램이 서비스에 데이터나 기능을 요청하는 창구입니다. 0.169.0부터는 MCP를 통해 AI 비서에게도 파이썬 함수를 제공할 수 있습니다. [1][3]

### FastAPI는 무료인가요?

네, 무료입니다. FastAPI는 MIT 라이선스로 공개된 오픈소스입니다. FastAPI 팀의 호스팅 서비스 FastAPI Cloud는 별도입니다. 2026년 12월 29일 기준으로 무료인 Hobby와 팀마다 월 20달러인 Pro 요금제가 있습니다. [6][8]

### FastAPI의 최신 버전은 무엇이고 어떤 파이썬이 필요한가요?

최신 버전은 2026년 12월 28일에 나온 0.170.1입니다. 파이썬 3.11 이상이 필요합니다. [2][6]

### FastAPI는 MCP를 어떻게 지원하나요?

2026년 12월 27일에 나온 0.169.0에 MCP 서버를 돌리는 기능이 들어왔습니다. MCP 항목을 넣어 FastAPI를 설치하고, app.mcp()로 서버를 만든 뒤, AI 앱이 써도 되는 함수에 표시를 붙입니다. 서버는 /mcp 주소에서 돌아갑니다. [1][2]

### FastAPI의 로그인 검사가 MCP 도구도 보호하나요?

아닙니다. FastAPI의 의존성은 앱 전체에 걸어 두어도 MCP 도구에 적용되지 않습니다. 인증을 따로 넣지 않으면 MCP 서버에 접근할 수 있는 누구나 도구를 쓸 수 있습니다. 개발자가 FastMCP의 인증 기능을 넣어야 합니다. [1]

### FastAPI를 Django나 Flask보다 많이 쓰나요?

2024년 파이썬 개발자 설문에서는 그렇습니다. 응답자의 38%가 FastAPI를, 35%가 Django를, 34%가 Flask를 쓴다고 답했습니다. 2023년 설문에서는 FastAPI가 29%로, 33%씩인 Django와 Flask보다 적었습니다. [7]

## 인용 문장

- FastAPI는 세바스티안 라미레스가 만든, 파이썬으로 웹 API를 만드는 무료 오픈소스 프레임워크다. [3][6]
- FastAPI의 첫 버전 0.1.0은 2018년 12월 8일에 나왔다. [5]
- 2026년 12월 29일 기준 FastAPI의 최신 버전은 0.170.1이다. [2][6]
- FastAPI는 2026년 12월 27일에 나온 0.169.0부터 모델 컨텍스트 프로토콜(MCP)을 기본으로 지원한다. [1][2]
- FastAPI의 로그인 검사는 MCP 도구에 적용되지 않아 인증을 따로 넣어야 한다. [1]
- 2024년 파이썬 개발자 설문에서 응답자의 38%가 FastAPI를, 35%가 Django를, 34%가 Flask를 썼다. [7]
- FastAPI의 최신 버전에는 파이썬 3.11 이상이 필요하다. [6]

## 연표

- 2018-12-08: 첫 버전 FastAPI 0.1.0이 나왔다. [5]
- 2026-12-25: 주소가 많은 앱을 더 빠르게 한 0.168.5가 나왔다. [2]
- 2026-12-27: MCP 지원을 넣은 0.169.0이 나왔다. [2]
- 2026-12-28: 0.170.0과 0.170.1이 나왔다. [2]

## 출처

1. MCP - Model Context Protocol - FastAPI. FastAPI. https://fastapi.tiangolo.com/tutorial/mcp/ (확인일 2026-12-29; tier 3: official site)
2. Release Notes - FastAPI. FastAPI. 게시일 2026-12-28. https://fastapi.tiangolo.com/release-notes/ (확인일 2026-12-29; tier 3: official site)
3. FastAPI - FastAPI. FastAPI. https://fastapi.tiangolo.com/ (확인일 2026-12-29; tier 3: official site)
4. GitHub - fastapi/fastapi: FastAPI framework, high performance, easy to learn, fast to code, ready for production · GitHub. FastAPI. https://github.com/fastapi/fastapi (확인일 2026-12-29; tier 3: official site)
5. fastapi · PyPI. Python Package Index. 게시일 2018-12-08. https://pypi.org/project/fastapi/0.1.0/ (확인일 2026-12-29; tier 3: official site)
6. fastapi · PyPI. Python Package Index. 게시일 2026-12-28. https://pypi.org/project/fastapi/ (확인일 2026-12-29; tier 3: official site)
7. Python Developers Survey 2024 Results. Python Software Foundation and JetBrains. https://lp.jetbrains.com/python-developers-survey-2024/ (확인일 2026-12-29; tier 2: academic or news)
8. Pricing • FastAPI Cloud. FastAPI Cloud. https://fastapicloud.com/pricing/ (확인일 2026-12-29; tier 3: official site)
9. FastAPI 🤝 FastMCP - FastMCP. FastMCP. https://gofastmcp.com/docs/integrations/fastapi (확인일 2026-12-29; tier 3: official site)
10. Architecture overview - Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture (확인일 2026-12-29; tier 2: academic or news)
11. About FastAPI versions - FastAPI. FastAPI. https://fastapi.tiangolo.com/deployment/versions/ (확인일 2026-12-29; tier 3: official site)
12. PyPI Download Stats. PyPI Stats. https://pypistats.org/packages/fastapi (확인일 2026-12-29; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "FastAPI (패스트API)." 버전 7319645a, 2026-12-29. https://mimirwiki.com/ko/wiki/fastapi
---

Canonical page: [https://mimirwiki.com/ko/wiki/fastapi](https://mimirwiki.com/ko/wiki/fastapi)
