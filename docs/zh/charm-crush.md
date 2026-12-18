---
title: "Crush (Charm)"
subtitle: "Charmbracelet 推出的跨平台终端 AI 编程代理，支持多模型、LSP 与 MCP"
canonical_url: https://mimirwiki.com/zh/wiki/charm-crush
language: zh
page_class: entity
revision_sha256: 92625080c85535cd80b51150a9d658dffbe806b5f262d5ca85863dfb17117a41
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/charm-crush.md
  txt: https://mimirwiki.com/zh/wiki/charm-crush.txt
  json: https://mimirwiki.com/zh/wiki/charm-crush.json
  jsonld: https://mimirwiki.com/zh/wiki/charm-crush.jsonld
translations:
  en: https://mimirwiki.com/wiki/charm-crush
  ko: https://mimirwiki.com/ko/wiki/charm-crush
  ja: https://mimirwiki.com/ja/wiki/charm-crush
  es: https://mimirwiki.com/es/wiki/charm-crush
  de: https://mimirwiki.com/de/wiki/charm-crush
  fr: https://mimirwiki.com/fr/wiki/charm-crush
  pt: https://mimirwiki.com/pt/wiki/charm-crush
  ru: https://mimirwiki.com/ru/wiki/charm-crush
  it: https://mimirwiki.com/it/wiki/charm-crush
  hi: https://mimirwiki.com/hi/wiki/charm-crush
  ar: https://mimirwiki.com/ar/wiki/charm-crush
---

> Canonical page: [https://mimirwiki.com/zh/wiki/charm-crush](https://mimirwiki.com/zh/wiki/charm-crush)

# Crush (Charm)

> Crush 以静态链接二进制文件形式发布，支持 macOS、Linux、Windows、Android 和 BSD 系统，默认运行于终端用户界面（TUI），并支持无头自动化运行、会话中途切换模型及按项目划分多会话。2026 年 12 月 10 日（UTC）发布的 v1.0.0 版本新增了支持人工键盘接管（ctrl+t）的交互式终端面板、保留末尾对话原文的上下文压缩机制，以及基于 FSL-1.1-MIT 许可证的专用文档站点。

Crush 是由 Charmbracelet, Inc. 开发的基于终端的 AI 编程代理，可将开发者选定的大语言模型（LLM）、语言服务器协议（LSP）以及模型上下文协议（MCP）工具直接接入本地代码库与 Shell 工作流。

**别名:** Crush, Charm Crush, charmbracelet/crush

## 关键事实

- **开发商:** Charmbracelet, Inc. [6]
- **v1.0.0 发布日期:** 2026年12月10日 (15:43 UTC) [1]
- **许可证:** FSL-1.1-MIT（2年后转换为 MIT） [6]
- **扩展支持:** LSP, MCP (http/stdio/sse), Channels [2]
- **支持平台:** macOS, Linux, Windows, BSD, Android [2]

## 事实摘要

- **开发商:** Charmbracelet, Inc. [6]
- **类别:** 终端 AI 编程代理 (TUI / CLI) [1]
- **1.0.0 版本:** 2026年12月10日 UTC [1]
- **许可证:** FSL-1.1-MIT [6]
- **模型支持:** 多模型；OpenAI/Anthropic 兼容 API [2]
- **官方文档:** crush.charm.land [1]

## 核心设计与生态集成

基于 Charm 终端生态构建的 Crush 是一款静态链接的终端 AI 编程代理，默认以完整终端用户界面（TUI）运行，同时也支持无头（headless）模式。[1][2] Crush 不将开发者绑定于单一模型供应商，而是支持多种 LLM 提供商及兼容 OpenAI 或 Anthropic 规范的自定义 API，允许用户在会话中途切换模型并保留对话上下文，同时支持按项目维护多个会话。[2][3]

Crush 集成了用于代码智能分析的语言服务器协议（LSP），可通过 `http`、`stdio` 和 `sse` 接入模型上下文协议（MCP）服务器以扩展能力，并支持通过 Claude Channels 向会话实时推送事件。[2] 其原生支持范围涵盖 macOS、Linux、Windows（PowerShell 与 WSL）、Android、FreeBSD、OpenBSD 和 NetBSD，并提供 Homebrew、npm、Winget、Arch AUR、FreeBSD pkg 以及 `go install` 等多种安装方式。[2][7]

## 1.0.0 版本：交互式终端与上下文压缩

于 2026 年 12 月 10 日（15:43 UTC）发布的 Crush v1.0.0 推出了专属文档站点（`crush.charm.land`）以及停靠在编辑器上方的交互式终端面板。[1][3] 与早期在等待提示输入时容易卡住的非交互式命令执行方式不同，交互式终端允许代理在用户监督下驱动 `git commit`、Python REPL、`gh auth login` 或全屏 TUI 等程序；当需要输入密码、双因素验证码或提交信息时，用户可通过 `ctrl+t` 接管键盘控制权，完成后再交还给代理。[1]

1.0.0 版本还重构了长会话上下文压缩机制：Crush 会原样保留最近一段对话（可通过 `compaction tail-tokens` 配置，默认为上下文窗口的 15%），仅对更早的消息进行摘要并精简旧的工具输出，在展示摘要卡片的同时将完整对话记录保存至本地文件，并提供可选的跨压缩记忆功能（`observe-memory`）。[1][4]

## 工具权限与开源许可

默认情况下，Crush 在运行工具前会提示用户进行确认，同时允许通过配置选项调整权限策略，以便团队和个人在自动化效率与操作安全性之间取得平衡。[4][5]

Crush v1.0.0 依据 Functional Source License 1.1 版（含 MIT 未来许可条款，即 `FSL-1.1-MIT`）分发，版权归 Charmbracelet, Inc. 所有（2025-2026）。[6] 根据 FSL-1.1-MIT 条款，每个已发布版本在发布满两年后将额外获得 MIT 许可证授权。[6]

## 尚未验证的性能因素

官方发布说明与文档阐述了 Crush 的系统架构、配置选项及跨平台安装方法。[1][2][4][7] 截至 2026 年 12 月 13 日，跨操作系统与不同 LLM 供应商的独立任务完成基准测试结果，以及保留末尾原文的压缩机制在大型多文件代码库中的量化影响，目前尚无公开验证数据。[1][4]

## 常见问题

### Charm 推出的 Crush 是什么？

Crush 是由 Charmbracelet 开发的终端 AI 编程代理，可在 macOS、Linux、Windows、Android 和 BSD 系统中将开发者选择的 LLM、LSP 和 MCP 服务器接入本地代码库。 [1][2]

### Crush v1.0.0 中的交互式终端如何工作？

Crush v1.0.0 在编辑器上方新增了停靠式交互终端，代理可在其中操作 git commit 或 gh auth login 等交互式程序，用户可随时按 ctrl+t 接管或归还键盘控制权。 [1]

### Crush 如何处理长时间编程会话？

v1.0.0 的压缩机制会原样保留最近部分对话（默认为上下文窗口的 15%），对其余较早轮次进行摘要、精简旧工具输出，并将完整对话记录保存到本地文件。 [1][4]

### Crush v1.0.0 使用什么许可证？

Crush v1.0.0 采用 Functional Source License 1.1 with MIT Future License（FSL-1.1-MIT），每个版本在发布两年后将额外适用 MIT 许可条款。 [6]

## 可引用的句子

- Charmbracelet 于 2026 年 12 月 10 日（15:43 UTC）发布了静态链接的跨平台终端 AI 编程代理 Crush v1.0.0。 [1][2]
- Crush v1.0.0 引入了停靠在编辑器上方的交互式终端，支持通过 ctrl+t 在编程代理与用户之间切换键盘控制权。 [1]
- Crush 支持跨多个供应商进行会话中途模型切换、LSP 上下文集成、MCP 服务器（http、stdio、sse）以及保留末尾原文的会话压缩。 [1][2][4]
- Crush v1.0.0 采用 FSL-1.1-MIT 许可证发布，每个版本在公布两年后授予 MIT 许可条款。 [6]

## 时间线

- 2026-12-10: Charmbracelet 在 GitHub 上发布 Crush v1.0.0（15:43 UTC），引入交互式终端、保留末尾原文的上下文压缩以及文档站点 crush.charm.land。 [1][3]

## 来源

1. Release v1.0.0 (charmbracelet/crush). GitHub (Charmbracelet). 发布于 2026-12-10. https://github.com/charmbracelet/crush/releases/tag/v1.0.0 (访问于 2026-12-13; tier 3: official site)
2. Crush v1.0.0 README.md. GitHub (Charmbracelet). 发布于 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/README.md (访问于 2026-12-13; tier 3: official site)
3. Getting Started with Crush. Charmbracelet Documentation. https://crush.charm.land/getting-started/ (访问于 2026-12-13; tier 3: official site)
4. Configuration Options and Compaction. Charmbracelet Documentation. https://crush.charm.land/configuration/options/ (访问于 2026-12-13; tier 3: official site)
5. Tool Permissions. Charmbracelet Documentation. https://crush.charm.land/configuration/permissions/ (访问于 2026-12-13; tier 3: official site)
6. Crush v1.0.0 LICENSE.md (FSL-1.1-MIT). GitHub (Charmbracelet). 发布于 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/LICENSE.md (访问于 2026-12-13; tier 3: official site)
7. Installation Guide. Charmbracelet Documentation. https://crush.charm.land/installation/ (访问于 2026-12-13; tier 3: official site)

## 引用本页

Mimirwiki. "Crush (Charm)." 版本 92625080, 2026-12-13. https://mimirwiki.com/zh/wiki/charm-crush
---

Canonical page: [https://mimirwiki.com/zh/wiki/charm-crush](https://mimirwiki.com/zh/wiki/charm-crush)
