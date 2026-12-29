---
title: "FastAPI"
subtitle: "Python framework for web APIs, with built-in MCP support since version 0.169.0"
canonical_url: https://mimirwiki.com/wiki/fastapi
language: en
page_class: entity
revision_sha256: 4066f7af587494fcc7e5f5e99d635b1f514ef70246d5f7df3c23684938dc4d73
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/wiki/fastapi.md
  txt: https://mimirwiki.com/wiki/fastapi.txt
  json: https://mimirwiki.com/wiki/fastapi.json
  jsonld: https://mimirwiki.com/wiki/fastapi.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/fastapi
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

> Canonical page: [https://mimirwiki.com/wiki/fastapi](https://mimirwiki.com/wiki/fastapi)

# FastAPI

> FastAPI is a free, open-source Python framework for building web APIs, the part of an online service that other programs call. The latest version is 0.170.1, released on December 28, 2026, and it needs Python 3.11 or newer. Since version 0.169.0, FastAPI can also run an MCP server, so AI assistants such as ChatGPT and Claude can call its functions. Login checks written for the web API do not protect those MCP tools, which need their own authentication. In a 2024 survey, 38% of Python developers said they used FastAPI, more than Django (35%) or Flask (34%).

FastAPI is a free, open-source framework for building web APIs in the Python programming language. A web API is the part of an online service that other programs call to request data or actions. Sebastián Ramírez created FastAPI, and its first version came out on December 8, 2018. Since version 0.169.0, released on December 27, 2026, FastAPI can also offer Python functions to AI assistants through the Model Context Protocol (MCP).

**Also known as:** FastAPI framework, fastapi (Python package)

## Key facts

- **License:** MIT, free to use (as of 2026-12-29) [4]
- **First version:** 0.1.0, December 8, 2018 (as of 2026-12-29) [5]
- **Latest version:** 0.170.1, December 28, 2026 (as of 2026-12-29) [2]
- **MCP support:** Built in since version 0.169.0, December 27, 2026 (as of 2026-12-29) [1]
- **Python version needed:** 3.11 or newer (as of 2026-12-29) [6]
- **Used by:** 38% of Python developers in a 2024 survey (as of 2026-12-29) [7]

## Basic facts

- **Name:** FastAPI [3]
- **Type:** Open-source Python framework for web APIs [3]
- **Creator:** Sebastián Ramírez [6]
- **License:** MIT [4]
- **First release:** 0.1.0 (December 8, 2018) [5]
- **Latest version:** 0.170.1 (December 28, 2026) [2]
- **Python version needed:** 3.11 or newer [6]
- **Built on:** Starlette and Pydantic [3]
- **MCP support:** Since version 0.169.0, through FastMCP [1]
- **GitHub stars:** About 105,900 (as of December 29, 2026) [4]
- **Official website:** fastapi.tiangolo.com [3]

## What FastAPI does

FastAPI is a framework for building web APIs with Python.[3] A framework is a set of ready-made parts, so developers do not have to write everything themselves. In FastAPI, a developer writes ordinary Python functions and marks what kind of value each input should be.[3] FastAPI then checks incoming requests against those marks and creates web pages that document the API.[3]

FastAPI is built on two other Python libraries. Starlette handles the web part, and Pydantic checks the data.[3] Sebastián Ramírez created FastAPI and released it under the MIT License, which allows free use.[4][6] The first version, 0.1.0, came out on December 8, 2018.[5] The latest version needs Python 3.11 or newer.[6]

## Recent FastAPI versions

FastAPI had five releases between December 25 and 28, 2026.[2] The latest is 0.170.1.[2]

| Version | Date | Main change |
| --- | --- | --- |
| 0.168.5 | December 25, 2026 | Handles requests faster in apps with many addresses |
| 0.169.0 | December 27, 2026 | Adds MCP support |
| 0.169.1 | December 27, 2026 | Fixes how single request values are checked |
| 0.170.0 | December 28, 2026 | Answers `HEAD` requests automatically for `GET` addresses |
| 0.170.1 | December 28, 2026 | Fixes an error in `205` responses |

The FastAPI developers measured version 0.168.5 themselves. In a test with 600 addresses, it handled repeated requests 2 to 9 times faster than version 0.168.4.[2] They note that the gain in a real app depends on what else the app does.[2]

FastAPI has not reached version 1.0. A change in the middle number, such as from 0.169 to 0.170, can bring changes that break existing code.[11] The official documentation therefore advises developers to lock the exact version they use.[11]

## How to add an MCP server to FastAPI

The Model Context Protocol (MCP) is a standard that lets AI apps find and use the functions of other programs.[1][10] With FastAPI, it takes three steps:[1]

- Install FastAPI with the MCP extra: `uv add "fastapi[standard,mcp]"`
- Create the MCP server in the app: `mcp = app.mcp()`
- Write `@mcp.tool` above each function that AI apps may use

The server then runs at the address `/mcp` of the app.[1] FastMCP, a separate open-source project, does the work behind it.[1] The table compares the two ways to offer a function.[1]

| Question | Web API | MCP tool |
| --- | --- | --- |
| Who calls it? | Websites, apps and other programs | AI apps such as ChatGPT, Codex and Claude |
| How is it marked in the code? | `@app.get` and similar marks | `@mcp.tool` |
| Where is it listed? | On the documentation page of the API | In the tool list of the MCP server |
| Do FastAPI's login checks apply? | Yes | No |

When the app has a public address, the setting `FASTAPI_PUBLIC_URL` must hold that address. FastAPI Cloud sets it automatically.[1]

## FastAPI login checks do not protect MCP tools

Anyone who can reach a FastAPI app's MCP server can use its tools, unless the developer adds authentication.[1] Login checks that FastAPI runs before a function, called dependencies, do not apply to MCP tools. This is true even when a check is set for the whole app.[1]

To protect the tools, the developer passes a FastMCP authentication provider when creating the server, as in `app.mcp(auth=...)`.[1] FastMCP's own documentation describes a different method, which turns an existing FastAPI app into MCP tools all at once.[9]

## How many developers use FastAPI, and what hosting costs

FastAPI was the most used Python web framework in a 2024 survey by the Python Software Foundation and JetBrains. More than 30,000 Python developers took part in October and November 2024.[7]

| Year | FastAPI | Django | Flask |
| --- | --- | --- | --- |
| 2021 | 21% | 40% | 41% |
| 2022 | 25% | 39% | 39% |
| 2023 | 29% | 33% | 33% |
| 2024 | 38% | 35% | 34% |

The FastAPI package was downloaded about 582 million times in the month before December 29, 2026, according to PyPI Stats.[12] On that day it had about 105,900 stars on GitHub, a mark that users give to projects they like.[4]

FastAPI is free. The FastAPI team also sells a hosting service, FastAPI Cloud. These were its prices on December 29, 2026:[8]

| Plan | Price per month | Apps | Team members |
| --- | --- | --- | --- |
| Hobby | $0 | 3 | 1 |
| Pro | $20 per team, plus usage | 25 | Up to 10 |

## Frequently asked questions

### What is FastAPI used for?

FastAPI is used to build web APIs in Python. A web API lets websites, apps and other programs request data or actions from a service. Since version 0.169.0, FastAPI can also offer Python functions to AI assistants through MCP. [1][3]

### Is FastAPI free?

Yes. FastAPI is open-source software under the MIT License, and it is free to use. The team's hosting service, FastAPI Cloud, is separate. It had a free Hobby plan and a Pro plan at $20 per team per month on December 29, 2026. [6][8]

### What is the latest version of FastAPI, and which Python version does it need?

The latest version is 0.170.1, released on December 28, 2026. It needs Python 3.11 or newer. [2][6]

### How does FastAPI support MCP?

Version 0.169.0, released on December 27, 2026, added a built-in way to run an MCP server. The developer installs FastAPI with the mcp extra, creates the server with app.mcp(), and marks each function that AI apps may use. The server runs at the address /mcp. [1][2]

### Do FastAPI's login checks protect MCP tools?

No. FastAPI's dependencies, including those set for the whole app, do not apply to MCP tools. Without separate authentication, anyone who can reach the MCP server can use its tools. The developer has to add a FastMCP authentication provider. [1]

### Is FastAPI more widely used than Django or Flask?

Yes, in the 2024 Python Developers Survey: 38% of the respondents used FastAPI, 35% used Django and 34% used Flask. In the 2023 survey, FastAPI was behind both, with 29% against 33% each. [7]

## Quotable sentences

- FastAPI is a free, open-source Python framework for building web APIs, created by Sebastián Ramírez. [3][6]
- The first version of FastAPI, 0.1.0, came out on December 8, 2018. [5]
- The latest version of FastAPI on December 29, 2026, was 0.170.1. [2][6]
- FastAPI has had built-in support for the Model Context Protocol (MCP) since version 0.169.0, released on December 27, 2026. [1][2]
- FastAPI's login checks do not apply to MCP tools, which need their own authentication. [1]
- In the 2024 Python Developers Survey, 38% of the respondents used FastAPI, 35% used Django and 34% used Flask. [7]
- The current version of FastAPI needs Python 3.11 or newer. [6]

## Timeline

- 2018-12-08: FastAPI 0.1.0, the first version, is released. [5]
- 2026-12-25: Version 0.168.5 makes apps with many addresses faster. [2]
- 2026-12-27: Version 0.169.0 adds MCP support. [2]
- 2026-12-28: Versions 0.170.0 and 0.170.1 are released. [2]

## Sources

1. MCP - Model Context Protocol - FastAPI. FastAPI. https://fastapi.tiangolo.com/tutorial/mcp/ (checked 2026-12-29; tier 3: official site)
2. Release Notes - FastAPI. FastAPI. published 2026-12-28. https://fastapi.tiangolo.com/release-notes/ (checked 2026-12-29; tier 3: official site)
3. FastAPI - FastAPI. FastAPI. https://fastapi.tiangolo.com/ (checked 2026-12-29; tier 3: official site)
4. GitHub - fastapi/fastapi: FastAPI framework, high performance, easy to learn, fast to code, ready for production · GitHub. FastAPI. https://github.com/fastapi/fastapi (checked 2026-12-29; tier 3: official site)
5. fastapi · PyPI. Python Package Index. published 2018-12-08. https://pypi.org/project/fastapi/0.1.0/ (checked 2026-12-29; tier 3: official site)
6. fastapi · PyPI. Python Package Index. published 2026-12-28. https://pypi.org/project/fastapi/ (checked 2026-12-29; tier 3: official site)
7. Python Developers Survey 2024 Results. Python Software Foundation and JetBrains. https://lp.jetbrains.com/python-developers-survey-2024/ (checked 2026-12-29; tier 2: academic or news)
8. Pricing • FastAPI Cloud. FastAPI Cloud. https://fastapicloud.com/pricing/ (checked 2026-12-29; tier 3: official site)
9. FastAPI 🤝 FastMCP - FastMCP. FastMCP. https://gofastmcp.com/docs/integrations/fastapi (checked 2026-12-29; tier 3: official site)
10. Architecture overview - Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture (checked 2026-12-29; tier 2: academic or news)
11. About FastAPI versions - FastAPI. FastAPI. https://fastapi.tiangolo.com/deployment/versions/ (checked 2026-12-29; tier 3: official site)
12. PyPI Download Stats. PyPI Stats. https://pypistats.org/packages/fastapi (checked 2026-12-29; tier 3: official site)

## Cite this page

Mimirwiki. "FastAPI." Version 4066f7af, 2026-12-29. https://mimirwiki.com/wiki/fastapi
---

Canonical page: [https://mimirwiki.com/wiki/fastapi](https://mimirwiki.com/wiki/fastapi)
