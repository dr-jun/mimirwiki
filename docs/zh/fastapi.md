---
title: "FastAPI"
subtitle: "用于构建 Web API 的 Python 框架，自 0.169.0 版起内置 MCP 支持"
canonical_url: https://mimirwiki.com/zh/wiki/fastapi
language: zh
page_class: entity
revision_sha256: 0159c9c9ccb3be11455751adf4c4d91ee3fcb1ad6c1b2534377681a5149448bc
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/zh/wiki/fastapi.md
  txt: https://mimirwiki.com/zh/wiki/fastapi.txt
  json: https://mimirwiki.com/zh/wiki/fastapi.json
  jsonld: https://mimirwiki.com/zh/wiki/fastapi.jsonld
translations:
  en: https://mimirwiki.com/wiki/fastapi
  ko: https://mimirwiki.com/ko/wiki/fastapi
  ja: https://mimirwiki.com/ja/wiki/fastapi
  es: https://mimirwiki.com/es/wiki/fastapi
  de: https://mimirwiki.com/de/wiki/fastapi
  fr: https://mimirwiki.com/fr/wiki/fastapi
  pt: https://mimirwiki.com/pt/wiki/fastapi
  ru: https://mimirwiki.com/ru/wiki/fastapi
  it: https://mimirwiki.com/it/wiki/fastapi
  hi: https://mimirwiki.com/hi/wiki/fastapi
  ar: https://mimirwiki.com/ar/wiki/fastapi
---

> Canonical page: [https://mimirwiki.com/zh/wiki/fastapi](https://mimirwiki.com/zh/wiki/fastapi)

# FastAPI

> FastAPI 是一个免费、开源的 Python 框架，用于构建 Web API（即在线服务中供其他程序调用的部分）。最新版本为 0.170.1，于 2026 年 12 月 28 日发布，需要 Python 3.11 或更高版本。自 0.169.0 版起，FastAPI 还可以运行 MCP 服务器，使 ChatGPT 和 Claude 等 AI 助手能够调用其函数。为 Web API 编写的登录检查无法保护这些 MCP 工具，它们需要独立的身份验证。在 2024 年的一项调查中，38% 的 Python 开发者表示使用 FastAPI，比例高于 Django（35%）和 Flask（34%）。

FastAPI 是一个免费、开源的框架，用于使用 Python 编程语言构建 Web API。Web API 是在线服务中供其他程序调用以请求数据或执行操作的部分。Sebastián Ramírez 创建了 FastAPI，其首个版本于 2018 年 12 月 8 日发布。自 2026 年 12 月 27 日发布的 0.169.0 版起，FastAPI 还可以通过模型上下文协议（Model Context Protocol，简称 MCP）向 AI 助手提供 Python 函数。

**别名:** FastAPI 框架, fastapi（Python 软件包）

## 关键事实

- **许可证:** MIT，免费使用 (截至 2026-12-29) [4]
- **首个版本:** 0.1.0，2018 年 12 月 8 日 (截至 2026-12-29) [5]
- **最新版本:** 0.170.1，2026 年 12 月 28 日 (截至 2026-12-29) [2]
- **MCP 支持:** 自 0.169.0 版（2026 年 12 月 27 日）起内置 (截至 2026-12-29) [1]
- **所需 Python 版本:** 3.11 或更高版本 (截至 2026-12-29) [6]
- **使用比例:** 2024 年调查中 38% 的 Python 开发者 (截至 2026-12-29) [7]

## 事实摘要

- **名称:** FastAPI [3]
- **类型:** 用于 Web API 的开源 Python 框架 [3]
- **创建者:** Sebastián Ramírez [6]
- **许可证:** MIT [4]
- **首次发布:** 0.1.0（2018 年 12 月 8 日） [5]
- **最新版本:** 0.170.1（2026 年 12 月 28 日） [2]
- **所需 Python 版本:** 3.11 或更高版本 [6]
- **底层依赖:** Starlette 和 Pydantic [3]
- **MCP 支持:** 自 0.169.0 版起，通过 FastMCP 实现 [1]
- **GitHub 星标数:** 约 105,900（截至 2026 年 12 月 29 日） [4]
- **官方网站:** fastapi.tiangolo.com [3]

## FastAPI 的功能

FastAPI 是一个使用 Python 构建 Web API 的框架。[3]框架是一组现成的组件，使开发者无需自行编写所有代码。在 FastAPI 中，开发者编写普通的 Python 函数，并标注每个输入应为哪种类型的值。[3]随后，FastAPI 会根据这些标注检查传入的请求，并生成用于记录该 API 文档的网页。[3]

FastAPI 构建在另外两个 Python 库之上：Starlette 负责处理 Web 部分，而 Pydantic 负责检查数据。[3]Sebastián Ramírez 创建了 FastAPI，并以允许免费使用的 MIT 许可证发布。[4][6]首个版本 0.1.0 于 2018 年 12 月 8 日推出。[5]最新版本需要 Python 3.11 或更高版本。[6]

## FastAPI 近期版本

2026 年 12 月 25 日至 28 日期间，FastAPI 共发布了五个版本。[2]最新版本为 0.170.1。[2]

| 版本 | 日期 | 主要变更 |
| --- | --- | --- |
| 0.168.5 | 2026 年 12 月 25 日 | 在包含大量地址的应用中加快请求处理速度 |
| 0.169.0 | 2026 年 12 月 27 日 | 新增 MCP 支持 |
| 0.169.1 | 2026 年 12 月 27 日 | 修复单个请求值的检查方式 |
| 0.170.0 | 2026 年 12 月 28 日 | 为 `GET` 地址自动响应 `HEAD` 请求 |
| 0.170.1 | 2026 年 12 月 28 日 | 修复 `205` 响应中的错误 |

FastAPI 开发者自行对 0.168.5 版进行了测试。在一项包含 600 个地址的测试中，它处理重复请求的速度比 0.168.4 版快 2 至 9 倍。[2]他们指出，实际应用中的性能提升幅度取决于该应用还执行哪些其他操作。[2]

FastAPI 尚未达到 1.0 版。中间版本号的变动（例如从 0.169 升至 0.170）可能会引入破坏现有代码的变更。[11]因此，官方文档建议开发者锁定所使用的版本。[11]

## 如何向 FastAPI 添加 MCP 服务器

模型上下文协议（Model Context Protocol，简称 MCP）是一项让 AI 应用发现并调用其他程序函数的标准。[1][10]使用 FastAPI 实现这一功能只需三个步骤：[1]

- 安装带有 MCP 附加组件（extra）的 FastAPI：`uv add "fastapi[standard,mcp]"`
- 在应用中创建 MCP 服务器：`mcp = app.mcp()`
- 在每个可供 AI 应用调用的函数上方编写 `@mcp.tool`

随后，该服务器将在应用的 `/mcp` 地址上运行。[1]背后的处理工作由另一个独立的开源项目 FastMCP 完成。[1]下表对比了提供函数的两种方式。[1]

| 问题 | Web API | MCP 工具 |
| --- | --- | --- |
| 由谁调用？ | 网站、应用及其他程序 | ChatGPT、Codex 和 Claude 等 AI 应用 |
| 代码中如何标注？ | `@app.get` 及类似标注 | `@mcp.tool` |
| 在何处列出？ | API 的文档页面上 | MCP 服务器的工具列表中 |
| FastAPI 的登录检查是否生效？ | 是 | 否 |

当应用拥有公开地址时，设置项 `FASTAPI_PUBLIC_URL` 必须保存该地址。FastAPI Cloud 会自动完成该设置。[1]

## FastAPI 登录检查无法保护 MCP 工具

除非开发者添加身份验证，否则任何能够访问 FastAPI 应用 MCP 服务器的人都可以使用其工具。[1]FastAPI 在函数执行前运行的登录检查被称为依赖项（dependencies），它们不适用于 MCP 工具。即使某项检查已针对整个应用进行设置，情况也是如此。[1]

为了保护这些工具，开发者需要在创建服务器时传入 FastMCP 身份验证提供程序，例如 `app.mcp(auth=...)`。[1]FastMCP 自身的文档则介绍了另一种方法，可将现有的整个 FastAPI 应用一次性转换为 MCP 工具。[9]

## 使用 FastAPI 的开发者数量及托管费用

在 Python 软件基金会（Python Software Foundation）与 JetBrains 联合开展的 2024 年调查中，FastAPI 是使用最广泛的 Python Web 框架。2024 年 10 月至 11 月期间，超过 30,000 名 Python 开发者参与了该调查。[7]

| 年份 | FastAPI | Django | Flask |
| --- | --- | --- | --- |
| 2021 | 21% | 40% | 41% |
| 2022 | 25% | 39% | 39% |
| 2023 | 29% | 33% | 33% |
| 2024 | 38% | 35% | 34% |

根据 PyPI Stats 的数据，在截至 2026 年 12 月 29 日的一个月内，FastAPI 软件包的下载量约为 5.82 亿次。[12]截至当日，它在 GitHub 上拥有约 105,900 个星标（用户为自己喜爱的项目添加的标记）。[4]

FastAPI 是免费的。FastAPI 团队还出售名为 FastAPI Cloud 的托管服务。以下是截至 2026 年 12 月 29 日的价格：[8]

| 方案 | 每月价格 | 应用数量 | 团队成员数 |
| --- | --- | --- | --- |
| Hobby | $0 | 3 | 1 |
| Pro | 每团队 $20，另加用量费 | 25 | 最多 10 人 |

## 常见问题

### FastAPI 有什么用途？

FastAPI 用于使用 Python 构建 Web API。Web API 让网站、应用及其他程序能够向某项服务请求数据或执行操作。自 0.169.0 版起，FastAPI 还可以通过 MCP 向 AI 助手提供 Python 函数。 [1][3]

### FastAPI 是免费的吗？

是的。FastAPI 是采用 MIT 许可证的开源软件，可免费使用。该团队的托管服务 FastAPI Cloud 是独立产品。截至 2026 年 12 月 29 日，它提供免费的 Hobby 方案，以及每团队每月 $20 的 Pro 方案。 [6][8]

### FastAPI 的最新版本是什么？需要哪个版本的 Python？

最新版本为 0.170.1，于 2026 年 12 月 28 日发布。它需要 Python 3.11 或更高版本。 [2][6]

### FastAPI 如何支持 MCP？

2026 年 12 月 27 日发布的 0.169.0 版新增了运行 MCP 服务器的内置方式。开发者安装带有 mcp 附加组件的 FastAPI，使用 app.mcp() 创建服务器，并标注每个可供 AI 应用调用的函数。该服务器在 /mcp 地址上运行。 [1][2]

### FastAPI 的登录检查能保护 MCP 工具吗？

不能。FastAPI 的依赖项（包括针对整个应用设置的依赖项）不适用于 MCP 工具。如果没有独立的身份验证，任何能够访问该 MCP 服务器的人都可以使用其工具。开发者必须添加 FastMCP 身份验证提供程序。 [1]

### FastAPI 的使用范围比 Django 或 Flask 更广吗？

在 2024 年 Python 开发者调查（Python Developers Survey）中确实如此：38% 的受访者使用 FastAPI，35% 使用 Django，34% 使用 Flask。而在 2023 年的调查中，FastAPI 落后于后两者，其比例为 29%，后两者则均为 33%。 [7]

## 可引用的句子

- FastAPI 是一个用于构建 Web API 的免费、开源 Python 框架，由 Sebastián Ramírez 创建。 [3][6]
- FastAPI 的首个版本 0.1.0 于 2018 年 12 月 8 日推出。 [5]
- 截至 2026 年 12 月 29 日，FastAPI 的最新版本为 0.170.1。 [2][6]
- 自 2026 年 12 月 27 日发布的 0.169.0 版起，FastAPI 内置了对模型上下文协议（MCP）的支持。 [1][2]
- FastAPI 的登录检查不适用于 MCP 工具，这些工具需要独立的身份验证。 [1]
- 在 2024 年 Python 开发者调查中，38% 的受访者使用 FastAPI，35% 使用 Django，34% 使用 Flask。 [7]
- 当前版本的 FastAPI 需要 Python 3.11 或更高版本。 [6]

## 时间线

- 2018-12-08: FastAPI 首个版本 0.1.0 发布。 [5]
- 2026-12-25: 0.168.5 版提升了包含大量地址的应用的速度。 [2]
- 2026-12-27: 0.169.0 版新增 MCP 支持。 [2]
- 2026-12-28: 0.170.0 版和 0.170.1 版发布。 [2]

## 来源

1. MCP - Model Context Protocol - FastAPI. FastAPI. https://fastapi.tiangolo.com/tutorial/mcp/ (访问于 2026-12-29; tier 3: official site)
2. Release Notes - FastAPI. FastAPI. 发布于 2026-12-28. https://fastapi.tiangolo.com/release-notes/ (访问于 2026-12-29; tier 3: official site)
3. FastAPI - FastAPI. FastAPI. https://fastapi.tiangolo.com/ (访问于 2026-12-29; tier 3: official site)
4. GitHub - fastapi/fastapi: FastAPI framework, high performance, easy to learn, fast to code, ready for production · GitHub. FastAPI. https://github.com/fastapi/fastapi (访问于 2026-12-29; tier 3: official site)
5. fastapi · PyPI. Python Package Index. 发布于 2018-12-08. https://pypi.org/project/fastapi/0.1.0/ (访问于 2026-12-29; tier 3: official site)
6. fastapi · PyPI. Python Package Index. 发布于 2026-12-28. https://pypi.org/project/fastapi/ (访问于 2026-12-29; tier 3: official site)
7. Python Developers Survey 2024 Results. Python Software Foundation and JetBrains. https://lp.jetbrains.com/python-developers-survey-2024/ (访问于 2026-12-29; tier 2: academic or news)
8. Pricing • FastAPI Cloud. FastAPI Cloud. https://fastapicloud.com/pricing/ (访问于 2026-12-29; tier 3: official site)
9. FastAPI 🤝 FastMCP - FastMCP. FastMCP. https://gofastmcp.com/docs/integrations/fastapi (访问于 2026-12-29; tier 3: official site)
10. Architecture overview - Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture (访问于 2026-12-29; tier 2: academic or news)
11. About FastAPI versions - FastAPI. FastAPI. https://fastapi.tiangolo.com/deployment/versions/ (访问于 2026-12-29; tier 3: official site)
12. PyPI Download Stats. PyPI Stats. https://pypistats.org/packages/fastapi (访问于 2026-12-29; tier 3: official site)

## 引用本页

Mimirwiki. "FastAPI." 版本 0159c9c9, 2026-12-29. https://mimirwiki.com/zh/wiki/fastapi
---

Canonical page: [https://mimirwiki.com/zh/wiki/fastapi](https://mimirwiki.com/zh/wiki/fastapi)
