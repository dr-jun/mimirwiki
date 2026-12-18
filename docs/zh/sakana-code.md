---
title: "Sakana Code"
subtitle: "Sakana AI 推出的开源编码智能体平台"
canonical_url: https://mimirwiki.com/zh/wiki/sakana-code
language: zh
page_class: entity
revision_sha256: d4971ad36e440c37f628489a6ca1e66d87db9c83f6bfd67b95a1c3af66be0a03
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/sakana-code.md
  txt: https://mimirwiki.com/zh/wiki/sakana-code.txt
  json: https://mimirwiki.com/zh/wiki/sakana-code.json
  jsonld: https://mimirwiki.com/zh/wiki/sakana-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/sakana-code
  ko: https://mimirwiki.com/ko/wiki/sakana-code
  ja: https://mimirwiki.com/ja/wiki/sakana-code
  es: https://mimirwiki.com/es/wiki/sakana-code
  de: https://mimirwiki.com/de/wiki/sakana-code
  fr: https://mimirwiki.com/fr/wiki/sakana-code
  pt: https://mimirwiki.com/pt/wiki/sakana-code
  ru: https://mimirwiki.com/ru/wiki/sakana-code
  it: https://mimirwiki.com/it/wiki/sakana-code
  hi: https://mimirwiki.com/hi/wiki/sakana-code
  ar: https://mimirwiki.com/ar/wiki/sakana-code
---

> Canonical page: [https://mimirwiki.com/zh/wiki/sakana-code](https://mimirwiki.com/zh/wiki/sakana-code)

# Sakana Code

> Sakana AI 推出了 Sakana Code，旨在让开发者和非技术人员能够检查代码仓库、运行受权限保护的命令，并根据本地文档和电子表格生成附带来源的报告或图表。其核心引擎和 CLI 在 GitHub 上以 Apache 2.0 许可证发布，并采用插件架构，涵盖控制循环、工具集、用户界面、可编辑系统提示词以及 WebAssembly 中间件。虽然平台软件本身是开源的，但运行默认的 Fugu Max v2 模型需要 Sakana API Platform 账户并按 Token 计费，官方在 2027 年 1 月 31 日前提供 10 美元的免费额度促销。

Sakana Code 是由 Sakana AI 于 2026 年 12 月 15 日发布的开源、可扩展的编码智能体平台（harness），提供默认与 Fugu Max v2 编排模型配对的桌面应用程序和命令行界面。

**别名:** SakanaCode, Sakana AI 编码智能体

## 关键事实

- **开发商:** Sakana AI [1]
- **发布日期:** 2026 年 12 月 15 日 [1]
- **许可证:** Apache 2.0（核心引擎和 CLI） [1]
- **默认模型:** Fugu Max v2（Sakana API Platform） [1]
- **支持平台:** macOS 桌面应用；macOS 和 Linux CLI（计划支持 Windows） [1]

## 事实摘要

- **开发商:** Sakana AI [1]
- **首次发布:** 2026 年 12 月 15 日 [1]
- **代码仓库:** github.com/SakanaAI/SakanaCode [2]
- **许可证:** Apache 2.0 [2]
- **默认模型:** Fugu Max v2 [1]
- **API 定价:** 每 100 万 Token 输入 1.00 美元 / 输出 4.50 美元 / 缓存输入 0.10 美元 [4]

## 概述与架构

Sakana Code 是一个编码智能体平台，旨在跨软件开发和文档分析工作流编排语言模型。该平台由 Sakana AI 于 2026 年 12 月 15 日宣布推出，提供 macOS 桌面应用程序以及适用于 macOS 和 Linux 的命令行界面，并计划未来支持 Windows。其核心引擎和 CLI 源代码在公共的 SakanaAI/SakanaCode GitHub 仓库中发布，采用 Apache 2.0 许可证。该平台没有固定单一的工作流，而是公开了一套模块化插件架构，允许开发者更换或扩展智能体控制循环、可用工具集、用户界面、可编辑系统提示词以及基于 WebAssembly 的中间件。[1][2][5]

## 功能与工作流

除了读取和编辑源代码之外，Sakana Code 还可以检查本地文件、在获得显式用户权限的情况下执行 Shell 命令，以及分析业务文档或电子表格以生成附带来源的报告和图表。根据 Sakana AI 的发布说明和日本科技媒体的报道，该桌面客户端还支持导入来自 Google Drive 的文件，以便非工程人员能够将云端文档与本地工作区分析结合起来。平台内置了权限提示和可编辑的系统指令，以便团队检查和约束智能体与本地环境交互的方式。[1][5][6]

## 默认模型与 API 定价

Sakana Code 默认与 Fugu Max v2 配对，这是 Sakana AI 于 2026 年 9 月首次推出的 Fugu Max 编排模型的更新版本。需要区分开源平台软件与托管模型服务：虽然 Sakana Code 本身根据 Apache 2.0 分发，但调用 Fugu Max v2 需要在 Sakana API Platform 上注册。在 Sakana API Platform 模型目录中，Fugu Max v2 的定价为每 100 万输入 Token 1.00 美元、每 100 万输出 Token 4.50 美元，以及每 100 万缓存输入 Token 0.10 美元。为了鼓励早期采用，Sakana AI 在 2027 年 1 月 31 日前提供 10 美元的免费 API 额度。ITmedia 报道称该优惠限制在前 5,000 个账户。[1][3][4][6]

## 可用性与未确认的细节

在发布时，桌面应用程序仅限于 macOS，Linux 用户则通过 CLI 得到支持，而 Windows 支持仍然是未来的路线图项目。由于该软件发布于 2026 年 12 月 15 日，因此针对竞争编码智能体平台的独立第三方基准测试对比、企业或区域部署层级，以及在高负载多步骤工作流下的典型实际 Token 花费，尚未得到独立的文档记录。[1][5][6]

## 常见问题

### Sakana Code 完全免费使用吗？

Sakana Code 的核心引擎和 CLI 依据 Apache 2.0 许可证开源，但使用默认托管的 Fugu Max v2 模型需要一个按 Token 计费的 Sakana API Platform 账户，官方在 2027 年 1 月 31 日前提供 10 美元的促销额度。 [1][2][4][6]

### Sakana Code 在发布时支持哪些操作系统？

在 2026 年 12 月 15 日发布时，Sakana Code 支持 macOS 桌面应用程序以及适用于 macOS 和 Linux 的 CLI，并计划提供 Windows 支持。 [1][5]

### 开发者如何自定义 Sakana Code？

Sakana Code 提供了一个插件架构，允许替换或扩展控制循环、工具集、用户界面、可编辑系统提示词以及 WebAssembly 中间件。 [1][2]

### 非工程师可以使用 Sakana Code 处理非代码文档吗？

可以。Sakana Code 支持分析本地文档和电子表格以生成附带来源的报告和图表，其桌面应用还可以导入来自 Google Drive 的文件。 [1][5][6]

## 可引用的句子

- Sakana AI 于 2026 年 12 月 15 日发布了 Sakana Code，这是一个可扩展的编码智能体平台，带有 macOS 桌面应用以及 macOS/Linux CLI。 [1][5]
- Sakana Code 的核心引擎和 CLI 在 GitHub 上以 Apache 2.0 许可证发布，并对控制循环、工具集、UI 和 WebAssembly 中间件提供插件支持。 [1][2]
- Sakana Code 通过 Sakana API Platform 使用 Fugu Max v2 作为其默认编排模型。 [1][4]
- Fugu Max v2 的 API 定价为每 100 万输入 Token 1.00 美元、每 100 万输出 Token 4.50 美元，以及每 100 万缓存输入 Token 0.10 美元。 [4][6]
- Sakana AI 在 2027 年 1 月 31 日前提供 10 美元的促销 API 额度，据 ITmedia 报道，该额度适用于前 5,000 个账户。 [1][6]

## 时间线

- 2026-09-11: Sakana AI 推出 Fugu Max 编排模型。 [3]
- 2026-12-15: Sakana AI 在 Sakana API Platform 上发布 Fugu Max v2 的同时，以 Apache 2.0 许可证发布了 Sakana Code（桌面应用和 CLI）。 [1][2][5]
- 2027-01-31: 发布时 10 美元免费 API 额度促销活动的预定到期日。 [1][6]

## 来源

1. Sakana Code Release. Sakana AI. 发布于 2026-12-15. https://sakana.ai/sakana-code-release/ (访问于 2026-12-17; tier 3: official site)
2. SakanaAI/SakanaCode GitHub Repository. GitHub. https://github.com/SakanaAI/SakanaCode (访问于 2026-12-17; tier 3: official site)
3. Fugu Max Release. Sakana AI. 发布于 2026-09-11. https://sakana.ai/fugu-max-release/ (访问于 2026-12-17; tier 3: official site)
4. Sakana API Platform Models. Sakana AI. https://console.sakana.ai/models (访问于 2026-12-17; tier 3: official site)
5. Sakana AI releases open-source coding agent harness Sakana Code. Impress Watch (AI Watch). 发布于 2026-12-15. https://ai.watch.impress.co.jp/docs/news/2164954.html (访问于 2026-12-17; tier 2: academic or news)
6. Sakana AI launches Sakana Code with Fugu Max v2 and API credit campaign. ITmedia AI+. 发布于 2026-12-15. https://www.itmedia.co.jp/aiplus/article/2612/15/2000004039/ (访问于 2026-12-17; tier 2: academic or news)

## 引用本页

Mimirwiki. "Sakana Code." 版本 d4971ad3, 2026-12-17. https://mimirwiki.com/zh/wiki/sakana-code
---

Canonical page: [https://mimirwiki.com/zh/wiki/sakana-code](https://mimirwiki.com/zh/wiki/sakana-code)
