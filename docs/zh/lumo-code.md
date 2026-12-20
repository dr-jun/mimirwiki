---
title: "Lumo Code"
subtitle: "总部位于瑞士的 Proton 开发的开源终端 AI 编程智能体，注重隐私保护"
canonical_url: https://mimirwiki.com/zh/wiki/lumo-code
language: zh
page_class: entity
revision_sha256: 4324689a58ca51648ab2242ee037f4cef8b8f38622a9e122dc4985271f6c01ba
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/lumo-code.md
  txt: https://mimirwiki.com/zh/wiki/lumo-code.txt
  json: https://mimirwiki.com/zh/wiki/lumo-code.json
  jsonld: https://mimirwiki.com/zh/wiki/lumo-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/lumo-code
  ko: https://mimirwiki.com/ko/wiki/lumo-code
  ja: https://mimirwiki.com/ja/wiki/lumo-code
  es: https://mimirwiki.com/es/wiki/lumo-code
  de: https://mimirwiki.com/de/wiki/lumo-code
  fr: https://mimirwiki.com/fr/wiki/lumo-code
  pt: https://mimirwiki.com/pt/wiki/lumo-code
  ru: https://mimirwiki.com/ru/wiki/lumo-code
  it: https://mimirwiki.com/it/wiki/lumo-code
  hi: https://mimirwiki.com/hi/wiki/lumo-code
  ar: https://mimirwiki.com/ar/wiki/lumo-code
---

> Canonical page: [https://mimirwiki.com/zh/wiki/lumo-code](https://mimirwiki.com/zh/wiki/lumo-code)

# Lumo Code

> Lumo Code 是 Proton 于 2026 年 12 月 10 日推出的开源终端 AI 编程智能体，采用位于瑞士和欧盟的隐私保护基础设施，提供零访问加密的会话同步与严格的权限控制。默认使用 Lumo 2.0 Max，Lumo Ultra 每月包含 50 美元的 API 额度。它也支持自带外部 API 密钥（OpenAI、OpenRouter）或连接本地服务器（Ollama、LM Studio）。

Lumo Code 是一款开源终端 AI 编程智能体，由总部位于瑞士的 Proton 于 2026 年 12 月 10 日与兼容 OpenAI 的 Lumo API 一同推出。它支持 macOS、Windows 和 Linux，可读取、编辑和测试项目代码，并提供操作审批模式、会话签名验证和加密账号同步功能。

**别名:** Proton Lumo Code, Lumo Code（韩文：루모 코드）

## 关键事实

- **开发者:** Proton AG（瑞士） [1]
- **公布日期:** 2026-12-10 [1]
- **平台:** macOS、Windows、Linux（终端和支持 ACP 的编辑器） [1]
- **默认模型:** Lumo 2.0 Max（也支持自带 API 密钥或连接本地服务器） [1]
- **权限模式:** ask（默认）、auto-edit、plan、yolo [5]

## 事实摘要

- **产品名称:** Lumo Code [2]
- **开发者:** Proton AG（瑞士） [1]
- **发布日期:** 2026 年 12 月 10 日 [1]
- **分发方式:** 开源（提供命令行安装程序） [2]
- **基础设施（Lumo 模型）:** 瑞士和欧盟 [1]
- **内置提供方:** lumo、openai、openrouter、ollama、lmstudio、mock [3]
- **随订阅提供的 API 额度:** Lumo Ultra 每月 50 美元 [1]
- **会话验证:** 使用 Ed25519 签名的哈希链记录（lumo verify） [7]

## Lumo Code 概述与 2026 年 12 月发布

瑞士隐私技术公司 Proton 于 2026 年 12 月 10 日推出 **Lumo Code** 和 **Lumo API**，将原先内部使用的开发工具作为开源软件发布，支持 macOS、Windows 和 Linux。[1] Lumo Code 在项目目录中运行，也可在 Zed 等支持智能体客户端协议（Agent Client Protocol，ACP）的编辑器中使用。它可以读取文件、编辑代码、运行命令和测试、从 `AGENTS.md` 或 `CLAUDE.md` 读取项目指令，并通过模型上下文协议（Model Context Protocol，MCP）服务器连接 GitHub、Slack、Jira、Sentry 和 Proton Mail 等外部工具。[1] 同类智能体包括 [OpenAI Codex](https://mimirwiki.com/zh/wiki/openai-codex)、[Cursor](https://mimirwiki.com/zh/wiki/cursor) 和 [Sakana Code](https://mimirwiki.com/zh/wiki/sakana-code)。

Proton 为 Lumo Code 配套推出了兼容 OpenAI 的 Lumo API，并表示 **Lumo Ultra** 每月包含 **50 美元的 API 额度**，由 Lumo Code 和自定义应用共享。[1][2]

## Lumo Code 的模型提供方、订阅方案与加密

Proton 表示，Lumo 模型（默认使用 `Lumo 2.0 Max`）在位于瑞士和欧盟的基础设施上处理请求，请求不会用于模型训练，客户端与 Lumo 之间采用 Proton 的 U2L 端到端加密。[1][3] Lumo Ultra、Lumo 商业方案和 Proton Visionary 支持直接使用 Proton 账号登录。所有 Lumo 方案均可配置自带的提供方密钥或本地服务器，支持的选项包括 `openai`、`openrouter`、`ollama`、`lmstudio` 和离线 `mock` 模式。[3]

发送给外部第三方提供方的请求**不采用** U2L 加密，并适用相应提供方的隐私条款。[3] 可选的**隐私模式**会在发出请求之前，在本地用占位符替换电子邮件地址、银行卡信息和密钥等敏感字符串，并在收到响应后还原这些字符串。[2][3]

## Lumo Code 的权限模式与审批机制

Lumo Code 将文件读写限制在启动时所在的项目目录内，并提供四种可用 `Shift+Tab` 循环切换的权限模式：[1][5]

| 模式 | 读取文件 | 编辑文件 | 运行命令 |
| --- | --- | --- | --- |
| `ask`（默认） | 允许 | 先征求批准 | 先征求批准 |
| `auto-edit` | 允许 | 允许 | 先征求批准 |
| `plan` | 允许 | 禁止 | 禁止 |
| `yolo` | 允许 | 允许 | 允许 |

Proton 的文档指出，即使处于 `yolo` 模式，或已按下 `a`（在当前会话中允许），`rm -rf`、`sudo`、`doas`、`curl ... | sh`、`git push --force`、`git reset --hard`、`git clean -fdx`、`git checkout .`、`dd`、`mkfs` 和 `chmod 777` 等高风险命令也始终需要单独批准。[5] 一旦会话读取了外部内容（网页、MCP 返回结果、网络搜索结果或网络命令输出），在该会话剩余期间，Lumo Code 会在运行 shell 命令、获取 URL、执行非只读 MCP 调用或编辑文件之前征求批准，以降低提示注入风险。按原样再次访问从已获取页面中发现的链接可例外放行，最多 20 次。[5] Proton 建议在容器、虚拟机（VM）或开发容器沙箱中运行 Lumo Code。[5]

## Lumo Code 的会话、代码审查与签名验证

本地会话日志以**纯文本**形式存放在 `~/.lumo/sessions/<project>/` 下，因此任何有权读取用户主目录的人都能查看这些日志。[6] 登录 Lumo 账号后，已完成的消息会先在本机使用项目密钥加密，再同步到账号，供用户在 Lumo 应用中访问。使用 `--no-sync`、`LUMO_NO_SYNC=1` 或 `LUMO_API_KEY` 时不会进行账号同步。超过 8 KB 的工具输出会在同步副本中截断，本地则保留完整内容。[6] 用户可恢复会话（`lumo -c`、`lumo -r`）、创建会话分支（`/fork`、`/rewind`），也可在活动的本地会话之间交换消息（`/peers`）。[6]

按 `Ctrl+R` 或输入 `/review`，可在统一视图或并排视图中查看智能体所做的修改，并可在相应行添加评论或撤销修改。[7] 每个会话都保存一份由本地 Ed25519 密钥（`~/.lumo/keys/device.ed25519`）签名的哈希链记录。用户可通过 `lumo verify` 或 `/verify` 验证记录，其中包括检查关联的子智能体记录，以及核对写入的文件是否仍与智能体的输出一致。[7]

## Lumo Code 尚未确认的事项

截至 2026 年 12 月 20 日，本文引用的技术、加密和订阅方案细节均来自 Proton 的官方博客、支持页面和开发者指南。[1][2][3] 能够验证 Proton 加密声明的独立第三方安全或隐私审计、与同类智能体比较实际编程质量的基准测试，以及未来可能发生的订阅资格或 API 额度档位变化，均尚未得到确认。[1][3]

## 常见问题

### Lumo Code 是什么？

Lumo Code 是一款开源终端 AI 编程智能体，由总部位于瑞士的 Proton 于 2026 年 12 月 10 日与兼容 OpenAI 的 Lumo API 一同推出。它可在 macOS、Windows 和 Linux 上运行。 [1]

### Lumo Code 会话如何在本地存储和同步？

本地会话日志以纯文本形式存放在 ~/.lumo/sessions/<project>/ 下。同步到账号的副本会先在本机使用项目密钥加密，再上传，其中超过 8 KB 的工具输出会被截断。使用 --no-sync、LUMO_NO_SYNC=1 或 LUMO_API_KEY 会关闭账号同步。 [6]

### Lumo Code 读取网页或外部 MCP 返回结果后会怎样？

为降低提示注入风险，在该会话剩余期间，即使处于 auto-edit 或 yolo 模式，Lumo Code 也会在运行命令、获取 URL、调用非只读 MCP 工具或编辑文件前征求用户确认。按原样再次访问从已获取页面中发现的链接可例外放行，最多 20 次。 [5]

### lumo verify 如何工作？

每个会话的记录条目通过哈希相连，并由本地 Ed25519 密钥（~/.lumo/keys/device.ed25519）签名。运行 lumo verify 会检查条目是否被修改或重新排序，检查关联的子智能体记录，并核对编辑后的文件是否仍与智能体写入的内容一致。 [7]

## 可引用的句子

- Proton 于 2026 年 12 月 10 日推出开源工具 Lumo Code 和兼容 OpenAI 的 Lumo API，支持 macOS、Windows 和 Linux。 [1]
- Lumo Ultra 每月包含 50 美元的 API 额度，由 Lumo Code 和自定义应用共享。符合条件的订阅方案支持直接使用 Proton 账号登录。 [1][3]
- Proton 表示，Lumo 模型在瑞士和欧盟处理请求，请求不用于模型训练，并采用 U2L 加密。对第三方提供方的调用适用各自的政策。 [1][3]
- Lumo Code 提供四种权限模式（ask、auto-edit、plan、yolo），并且在执行 rm -rf、sudo 和 git push --force 等破坏性命令前始终要求批准。 [5]
- 存放在 ~/.lumo/sessions/<project>/ 下的本地会话日志为纯文本，同步到账号的副本在本机加密，其中工具输出最多保留 8 KB。 [6]
- 每个会话都保存一份由本地 Ed25519 设备密钥签名的哈希链记录，可用 lumo verify 验证。 [7]
- 截至 2026 年 12 月 20 日，独立隐私审计、与同类产品比较的编程基准测试及未来订阅方案的变更仍未得到确认。 [1][3]

## 时间线

- 2026-12-10: Proton 宣布推出开源产品 Lumo Code 和 Lumo API，同时公布 Lumo Ultra 每月包含 50 美元的 API 额度。 [1]

## 来源

1. Lumo Code and API: Private AI for coding and building. Proton. 发布于 2026-12-10. https://proton.me/blog/lumo-code-api (访问于 2026-12-20; tier 3: official site)
2. Lumo Code: Private AI coding for your terminal. Proton. https://proton.me/lumo/code (访问于 2026-12-20; tier 3: official site)
3. Lumo Code: Signing in, plans, and API keys. Proton Support. https://proton.me/support/lumo-code-signing-in-plans-and-api-keys (访问于 2026-12-20; tier 3: official site)
4. Get started with Lumo Code. Proton for Developers. https://developer.proton.me/lumo-code/guides/get-started (访问于 2026-12-20; tier 3: official site)
5. Permission modes and approvals | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/permissions (访问于 2026-12-20; tier 3: official site)
6. Resume, branch and sync sessions | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/sessions (访问于 2026-12-20; tier 3: official site)
7. Review and verify what the agent did | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/review-and-verify (访问于 2026-12-20; tier 3: official site)

## 引用本页

Mimirwiki. "Lumo Code." 版本 4324689a, 2026-12-20. https://mimirwiki.com/zh/wiki/lumo-code
---

Canonical page: [https://mimirwiki.com/zh/wiki/lumo-code](https://mimirwiki.com/zh/wiki/lumo-code)
