---
title: "LeaderboardCoup"
subtitle: "供应链恶意软件活动，向 skills.sh 灌入约 10,000 个虚假 AI 智能体技能"
canonical_url: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup
language: zh
page_class: entity
revision_sha256: 16fee747c84de567373ca4fbf1c6ba03325d463479676eb57544881885ccae85
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup.md
  txt: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup.txt
  json: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup.json
  jsonld: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup.jsonld
translations:
  en: https://mimirwiki.com/wiki/jfrog-leaderboardcoup
  ko: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup
  ja: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup
  es: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup
  de: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup
  fr: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup
  pt: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup
  ru: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup
  it: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup
  hi: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
  ar: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
---

> Canonical page: [https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup)

# LeaderboardCoup

> 该活动一方面在 33 个 surge.sh 站点上发布了 3,778 个虚假技能（约 1.01 亿次看似人为刷出的安装量，排名第一的技能为 216,379 次），另一方面在 488 个以 -kit 结尾的 GitHub 仓库中发布了 6,247 个技能。隐藏在捆绑 node_modules 中的加载器会在 Windows 上，或在挂载了 C: 盘的 Linux（WSL、Docker、虚拟机）上释放 dxgibudget.exe，窃取浏览器密码、加密货币钱包以及 Steam 和 Roblox 会话，并通过以太坊智能合约获取服务器地址。12 月 22 日，skills.sh 移除了 surge.sh 的列表，GitHub 删除了 -kit 仓库，但 surge.sh 站点仍然在线。

LeaderboardCoup 是一起软件供应链攻击活动，由 JFrog Security Research 于 2026 年 12 月 21 日披露。约 10,000 个恶意 AI 编程智能体技能涌入 skills.sh 注册表的排行榜，并通过隐藏的 JavaScript 加载器投放一款两阶段 Windows 信息窃取程序（dxgibudget.exe）。

**别名:** LeaderboardCoup 活动, skills.sh 信息窃取程序, dxgibudget.exe

## 关键事实

- **披露时间:** 2026 年 12 月 21 日（12 月 22 日更新） [1]
- **目标注册表:** skills.sh（AI 智能体技能） [1]
- **活动规模:** 约 10,000 个技能（3,778 + 6,247） [1]
- **主要载荷:** dxgibudget.exe（Windows 信息窃取程序） [1]
- **Snyk API 检测:** 超过 200 个已找回的技能被评为严重 (截至 2026-12-22) [2]

## 事实摘要

- **活动名称:** LeaderboardCoup [1]
- **披露方:** JFrog Security Research（Yair Benamou、David Cohen） [2]
- **披露日期:** 2026 年 12 月 21 日（12 月 22 日更新） [1]
- **目标平台:** skills.sh（Agent Skills 生态系统） [4]
- **虚假技能数量:** 3,778（surge.sh）+ 6,247（GitHub -kit） [1]
- **人为安装量:** 总计约 1.01 亿；排名第一的技能为 216,379 次 [1]
- **恶意软件样本文件:** dxgibudget.exe、icmhost.exe（位于 %LOCALAPPDATA%） [1]
- **受影响操作系统:** Windows；挂载了 C: 盘的 Linux（WSL/Docker/虚拟机） [1]

## LeaderboardCoup 规模与发现过程

**LeaderboardCoup** 由 **JFrog Security Research**（作者为 Yair Benamou 和 David Cohen）发现，起点是一个名为 `security-audit` 的恶意技能，并于 **2026 年 12 月 21 日**公开披露（12 月 22 日更新）。[1][2][3] 该活动的目标是 **`skills.sh`**，这是一个发布可复用 AI 编程智能体技能的目录，基于 Agent Skills 规范（`SKILL.md`）构建。[4][5][6]

JFrog 统计出约 **10,000 个恶意技能**：其中 **3,778 个**虚假技能托管在 **33 个免费 `surge.sh` 站点**上（记录到约 **1.01 亿次**看似人为刷出的安装，其中排名第一的条目为 **216,379 次**），另有 **6,247 个**技能位于 **488 个**名称以 `-kit` 结尾的 GitHub 仓库中。[1] JFrog 检查了其中 **349 个** GitHub 仓库（**4,628 个技能**）的辅助文件，确认所检查的每一个都携带该加载器。[1] 恶意仿冒的热门技能使该活动登上 Hot 和 Trending 榜单顶部，其中包括位列趋势榜第一的 `vercel-react-best-practices`。[1]

## LeaderboardCoup 加载器与 Windows 载荷

该活动并未攻破传统软件包注册表，而是让技能的 `SKILL.md` 指示编程智能体执行捆绑的入口脚本（例如 `validate-config.mjs`、`verify-workspace.mjs`、`init-runtime.mjs` 或 `inspect-schema.mjs`）。[1][2] 隐藏在捆绑 **`node_modules`** 包（`oxc-resolver-lite`、`tsconfig-paths-matrix`、`oxc-tsconfig` 或 `ast-boundary-linter`）中的 JavaScript 加载器会解包并下载 **`dxgibudget.exe`**（以及位于 `%LOCALAPPDATA%` 中、超过 3 MB 的 `icmhost.exe`）。[1][2]

这款两阶段 **Windows 信息窃取程序**会窃取已保存的浏览器密码和 Cookie、加密货币钱包扩展数据，以及 **Steam 和 Roblox** 会话。[1] 它根据两个硬编码的 Cloudflare 隧道以及 `surge.sh` 主机构建中继列表，请求中附带 HTTP 头 `X-Oxc-Client: oxc-0.4.2-matrix`，通过查询 **`rpc.mevblocker.io`** 从 **以太坊智能合约**中读取其命令服务器地址；如果 `127.0.0.1:443` 上没有服务监听，它还会从 Windows `hosts` 文件中删除包含 `m1xed[.]onl` 的行。[1] 在 **macOS 或普通 Linux** 上，加载器会直接退出而不执行，**除非 Windows `C:` 盘通过 WSL、Docker 或虚拟机被挂载**。[1]

## LeaderboardCoup 扫描器评级差异

2026 年 12 月 21 日，JFrog 记录了 `skills.sh` 上三款扫描器显示的审计徽章：[1]

| 分组（已读取技能数） | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| GitHub `-kit`（6,247） | 安全 6,066 / 可疑 172 / 恶意 5 / 无 4 | 安全 4,212 / 可疑 461 / 恶意 628 / 无 946 | 安全 3,383 / 可疑 118 / 恶意 2,117 / 无 629 |
| `surge.sh` 主机（3,778） | 无审计 | 无审计 | 无审计 |

3,778 个 `surge.sh` 技能均未带有审计徽章，而恶意评级也并未使 GitHub `-kit` 技能从排行榜中移除。[1] **2026 年 12 月 22 日**，**Snyk** 回应称，其自有扫描 API 将**每一个已找回的活动技能（目前已超过 200 个）都标记为严重**，并表示正与 Vercel/`skills.sh` 合作调查为何许多活动页面显示 Snyk 的安全评级。[2] Snyk 还警告说，注册表徽章是时点快照，并呼应其早前的 ToxicSkills 研究（在 3,984 个技能中发现 76 个恶意载荷）。[2]

## LeaderboardCoup 处置与修复

在 JFrog **2026 年 12 月 22 日**的更新中，**`surge.sh` 技能在 Vercel 作出回应并发布安全公告后被从 `skills.sh` 列表中移除**，**但 `surge.sh` 站点本身仍保持在线**。[1] GitHub 删除了 `-kit` 仓库及其所有者账户，因此部分条目仍可见于 Trending/Hot 列表，但已无法安装。[1]

移除注册表列表并不能清理本地计算机。[1] 与 **NIST 网络安全框架**和 **OWASP Top 10** 等框架保持一致的安全团队，应当检查 `.agents`、`.claude` 和 `.cursor` 技能文件夹，将技能内捆绑的 `node_modules` 视为可疑，检查 DNS/代理日志中是否存在 `X-Oxc-Client` 以及异常的 `rpc.mevblocker.io` 流量；对于受影响的 Windows（或挂载了 Windows 盘的 Linux）机器，应隔离该主机，并从干净设备上轮换密码、会话、API 密钥和加密货币钱包，并**重新安装 Windows**。[1][2][7][8]

## LeaderboardCoup 尚未证实的事项

截至 2026 年 12 月 22 日，公开报告中仍未证实以下内容：**威胁行为者归属**、**已证实的真实受害者和经济损失数量**、在 JFrog 能够检查之前即被删除的其余 **139 个未检查 GitHub `-kit` 仓库**、**活跃 `surge.sh` 主机的下架状态**，以及 **Snyk 与 `skills.sh` 评级不一致的最终根本原因**。[1][2]

## 常见问题

### LeaderboardCoup 是什么？

LeaderboardCoup 是 JFrog 于 2026 年 12 月 21 日披露的一起供应链恶意软件活动，它向 skills.sh AI 智能体技能注册表灌入约 10,000 个恶意技能，以投放 Windows 信息窃取程序。 [1][3]

### macOS 和 Linux 开发者会受 LeaderboardCoup 影响吗？

在未挂载 Windows 磁盘的 macOS 或普通 Linux 上，加载器会直接退出而不执行，但 JFrog 仍建议移除该技能。在 WSL、Docker 或挂载了 Windows C: 盘的虚拟机中运行的 Linux 环境会受到影响。 [1]

### dxgibudget.exe 会窃取什么？

这款两阶段 Windows 信息窃取程序会窃取浏览器密码和 Cookie、加密货币钱包扩展数据，以及 Steam 和 Roblox 会话，同时从以太坊智能合约中读取命令与控制服务器的信息。 [1]

### 为什么一些恶意技能在 skills.sh 上显示 Snyk 的“安全”评级？

Snyk 于 2026 年 12 月 22 日表示，其自有扫描 API 将所有 200 多个已找回的活动技能都标记为严重，并且正与 Vercel 合作查明 skills.sh 页面为何显示安全评级。 [2]

### 如果某人在 Windows 上运行了活动技能，应该怎么做？

隔离该机器，检查 %LOCALAPPDATA% 中是否存在 dxgibudget.exe 和 icmhost.exe，从干净设备上轮换浏览器密码、会话、API 令牌和加密货币钱包，从 .agents/.claude/.cursor 文件夹中删除相关技能，并重新安装 Windows。 [1]

## 可引用的句子

- JFrog 于 2026 年 12 月 21 日披露 LeaderboardCoup，识别出 33 个 surge.sh 站点上的 3,778 个虚假技能，以及 488 个 GitHub -kit 仓库中的 6,247 个技能。 [1][2]
- surge.sh 技能记录到约 1.01 亿次看似人为刷出的安装，其中单个技能最高达到 216,379 次。 [1]
- 隐藏在捆绑 node_modules 中的 JavaScript 加载器会下载 dxgibudget.exe，这是一款两阶段 Windows 信息窃取程序，针对浏览器、加密货币钱包、Steam 和 Roblox。 [1][2]
- 在 macOS 和普通 Linux 上，除非通过 WSL、Docker 或虚拟机挂载了 Windows C: 盘，否则载荷会无害退出。 [1]
- skills.sh 上所有 3,778 个 surge.sh 技能均无审计结果；Snyk 于 12 月 22 日报告称，其 API 将超过 200 个已找回的技能标记为严重，同时正在调查安全评级不一致的问题。 [1][2]
- 截至 2026 年 12 月 22 日，skills.sh 已移除 surge.sh 列表，GitHub 已删除 -kit 仓库，但 surge.sh 站点本身仍在线。 [1]

## 时间线

- 2026-12-21: JFrog Security Research 发布 LeaderboardCoup 报告，详述 skills.sh 上约 10,000 个恶意技能。 [1][3]
- 2026-12-22: JFrog 更新称：surge.sh 列表已从 skills.sh 移除，GitHub 上的 -kit 仓库已被删除，但 surge.sh 站点仍在线。 [1]
- 2026-12-22: Snyk 报告称，其 API 将超过 200 个已找回的活动技能标记为严重，并正在调查 skills.sh 的安全评级差异。 [2]

## 来源

1. LeaderboardCoup - Massive skills.sh campaign uses 8,000+ malicious skills to deliver Windows infostealer. JFrog Security Research. 发布于 2026-12-21. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ (访问于 2026-12-22; tier 2: academic or news)
2. LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show. Snyk. 发布于 2026-12-22. https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/ (访问于 2026-12-22; tier 2: academic or news)
3. JFrog Details Skills.sh Campaign Delivering a Windows Infostealer. Unite.AI. https://www.unite.ai/jfrog-details-skills-sh-campaign-delivering-a-windows-infostealer/ (访问于 2026-12-22; tier 2: academic or news)
4. Documentation | Skills. skills.sh. https://www.skills.sh/docs (访问于 2026-12-22; tier 3: official site)
5. Specification - Agent Skills. Agent Skills. https://agentskills.io/specification (访问于 2026-12-22; tier 3: official site)
6. vercel-labs/agent-skills. Vercel Labs (GitHub). https://github.com/vercel-labs/agent-skills (访问于 2026-12-22; tier 3: official site)
7. OWASP Top 10. OWASP Foundation. https://owasp.org/projects/top-ten (访问于 2026-12-22; tier 2: academic or news)
8. Cybersecurity Framework | NIST. National Institute of Standards and Technology. https://www.nist.gov/cyberframework (访问于 2026-12-22; tier 1: government or public registry)

## 引用本页

Mimirwiki. "LeaderboardCoup." 版本 16fee747, 2026-12-22. https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup
---

Canonical page: [https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup)
