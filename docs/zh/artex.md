---
title: "ARTEX"
subtitle: "以 Go 编写的开源多智能体 AI 渗透测试框架，已被武器化用于自动化入侵"
canonical_url: https://mimirwiki.com/zh/wiki/artex
language: zh
page_class: entity
revision_sha256: 0fedc7065ca5c250e135ae9477de36259b42ecf0d999cc57636740806e688df4
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/artex.md
  txt: https://mimirwiki.com/zh/wiki/artex.txt
  json: https://mimirwiki.com/zh/wiki/artex.json
  jsonld: https://mimirwiki.com/zh/wiki/artex.jsonld
translations:
  en: https://mimirwiki.com/wiki/artex
  ko: https://mimirwiki.com/ko/wiki/artex
  ja: https://mimirwiki.com/ja/wiki/artex
  es: https://mimirwiki.com/es/wiki/artex
  de: https://mimirwiki.com/de/wiki/artex
  fr: https://mimirwiki.com/fr/wiki/artex
  pt: https://mimirwiki.com/pt/wiki/artex
  ru: https://mimirwiki.com/ru/wiki/artex
  it: https://mimirwiki.com/it/wiki/artex
  hi: https://mimirwiki.com/hi/wiki/artex
  ar: https://mimirwiki.com/ar/wiki/artex
---

> Canonical page: [https://mimirwiki.com/zh/wiki/artex](https://mimirwiki.com/zh/wiki/artex)

# ARTEX

> 开发者 “Autumn-27” 于 2026 年 7 月在 GitHub 上发布 ARTEX，原本用于经授权的安全测试，并于 2026 年 10 月被移除。ARTEX 仍通过分支版本、存档副本和商业衍生版本（ARTEX PRO）继续流传。FBI 警报（2026 年 11 月 13 日与 12 月 5 日）警告称，部分行为者可在三小时内串联侦察与特权访问，并发现超过 1,600 个暴露的控制台；CrowdStrike 报告称，2026 年 7 月至 11 月间 AI 辅助入侵增长了 91 倍。

ARTEX 是一个以 Go 编写的自主多智能体渗透测试框架，它将大型语言模型（LLM）接入其中，把自然语言目标转化为多阶段网络行动。该框架于 2026 年 7 月发布在 GitHub 上，并于 2026 年 10 月被移除，此后通过分支版本和商业衍生版本（ARTEX PRO）被广泛武器化。

**别名:** ARTEX PRO, 아르텍스

## 关键事实

- **语言 / 架构:** Go；由 LLM 驱动的多智能体平台 [1]
- **GitHub 历史:** 2026 年 7 月发布（“Autumn-27”）；2026 年 10 月移除 [1]
- **披露的攻击速度（FBI）:** 不到 3 小时即可获得特权访问 [1]
- **暴露的控制台（11 月初）:** 超过 1,600 个公开暴露的实例 [1]
- **AI 入侵激增:** 2026 年 7 月至 11 月增长 91 倍（CrowdStrike） [4]

## 事实摘要

- **名称:** ARTEX [1]
- **类型:** 自主多智能体渗透测试框架 [1]
- **语言:** Go [1]
- **原作者别名:** Autumn-27（GitHub，2026 年 7 月） [1]
- **原仓库移除:** 2026 年 10 月（分支版本与 ARTEX PRO 仍然存在） [1]
- **GitHub 星标峰值:** 估计 1,500 至 2,000 颗（10 周内） [1]
- **FBI 警报:** FLASH-20261113-001；I-120526-PSA [2]
- **指标数据包:** I-120326-PSA_stix_bundle.json [3]

## ARTEX 的起源、架构与移除

据 **FBI FLASH-20261113-001**（2026 年 11 月 13 日）称，**ARTEX** 是一个开源的、**基于 Go** 的多智能体渗透测试平台，由大型语言模型（LLM）驱动，能够以机器速度将高层战术目标转化为多步骤的网络侦察、漏洞利用和数据外泄。[1] 该框架由开发者 **“Autumn-27”** 于 **2026 年 7 月**发布在 GitHub 上，原本用于限定范围内的授权测试；在 10 周内估计获得 **1,500 至 2,000 颗星**，随后于 **2026 年 10 月**被移除。[1]

尽管原仓库已被移除，FBI 表示 ARTEX 仍通过社区分支版本、本地化变体、存档副本以及商业版本（**ARTEX PRO**）继续流传。[1]

## 武器化与 CrowdStrike 的 AI 入侵指标

自 **2026 年 8 月**起，恶意行为者已在金融服务、政府、科技、国防、半导体、能源、医疗、制造、电信和法律等行业使用 ARTEX，这与 [Akira](https://mimirwiki.com/zh/wiki/akira-ransomware) 等传统勒索软件团伙不同。[1][4] FBI 与 CrowdStrike 报告的数据如下：

| 指标 / 指示器 | 报告数据 | 来源 |
| --- | --- | --- |
| 初始目标锁定到特权访问 | 部分入侵中**不到 3 小时** | FBI FLASH-20261113-001 [1] |
| 公开暴露的 ARTEX 控制台 | **超过 1,600 个实例**（2026 年 11 月初） | FBI FLASH-20261113-001 [1] |
| AI 辅助入侵增长 | **91 倍**（2026 年 7 月至 11 月） | CrowdStrike（2026 年 12 月 9 日）[4] |
| 后续通告与 IOC | PSA `I-120526-PSA` 及 STIX JSON 数据包 | FBI IC3（2026 年 12 月）[2][3] |

CrowdStrike 于 2026 年 12 月 9 日另行警告称，包括 **VAPOR PANDA** 在内的间谍类对手正在全球范围内持续开展 ARTEX 相关行动，同时还有以经济利益为动机的网络犯罪分子。[4]

## FBI IC3 通告与防御性指示器

在 **FLASH-20261113-001**（2026 年 11 月 13 日）发布后，FBI IC3 于 **2026 年 12 月 5 日**发布了 **I-120526-PSA**，更新了使用 ARTEX 及其他智能体框架实施自动化入侵的战术、技术和程序（TTP）以及入侵指标（IOC）。[1][2][6] 防御人员可导入随附的机器可读 STIX JSON 数据包（`I-120326-PSA_stix_bundle.json`），而 CrowdStrike 2026 年 12 月 18 日的文章则详述了如何利用 Falcon Guardian 与基于 MCP 的工作流来调查 AI 驱动的威胁。[3][5]

## ARTEX 未经证实的事项

截至 2026 年 12 月 21 日，在所引用的政府与安全厂商报告中，全球私有分支版本和商业部署的总数、所有已观察到行为者的完整归因，以及目标组织的总体经济损失，仍未得到证实。[1][2][4]

## 常见问题

### ARTEX 是什么？

ARTEX 是一个基于 Go、由 LLM 驱动的多智能体渗透测试框架，最初于 2026 年 7 月发布在 GitHub 上用于授权测试，后来被武器化，用于从侦察到数据外泄的全流程自动化网络入侵。 [1]

### GitHub 仓库被删除后，ARTEX 为何仍然活跃？

尽管开发者 “Autumn-27” 于 2026 年 10 月移除了原仓库，但 FBI 报告称，该框架仍通过社区分支版本、存档副本、本地化变体以及名为 ARTEX PRO 的商业版本继续流传。 [1]

### ARTEX 相关入侵的速度与范围如何？

FBI FLASH-20261113-001 报告称，部分入侵从目标锁定到获得特权访问仅用了不到三小时，并在 2026 年 11 月初发现超过 1,600 个公开暴露的控制台。CrowdStrike 报告称，2026 年 7 月至 11 月间 AI 辅助入侵增长了 91 倍。 [1][4]

### 防御人员在哪里可以找到官方的入侵指标？

FBI IC3 在 FLASH-20261113-001（2026 年 11 月 13 日）、PSA I-120526-PSA（2026 年 12 月 5 日）以及 STIX 数据包 I-120326-PSA_stix_bundle.json 中发布了指标和指导。 [1][2][3]

## 可引用的句子

- ARTEX 是一个由 LLM 驱动、以 Go 编写的自主多智能体渗透测试平台。 [1]
- “Autumn-27” 于 2026 年 7 月发布该框架（获得约 1,500 至 2,000 颗星），原仓库于 2026 年 10 月被移除，但分支版本和 ARTEX PRO 仍然存在。 [1]
- FBI FLASH-20261113-001 指出，部分入侵在不到三小时内获得特权访问，并于 2026 年 11 月初发现超过 1,600 个暴露的控制台。 [1]
- 2026 年 12 月 5 日，FBI IC3 发布了后续通告 I-120526-PSA，并附带 STIX JSON 指标数据包。 [2][3]
- CrowdStrike 于 2026 年 12 月 9 日报告称，2026 年 7 月至 11 月间 AI 辅助入侵增长了 91 倍，并指出了 VAPOR PANDA 的 ARTEX 相关行动。 [4]
- 截至 2026 年 12 月 21 日，私有分支版本的总数、完整归因以及受害者经济损失仍未得到证实。 [1][4]

## 时间线

- 2026-07: 开发者 “Autumn-27” 在 GitHub 上发布 ARTEX。 [1]
- 2026-08: 恶意网络行为者开始在全球各行业使用 ARTEX。 [1][4]
- 2026-10: ARTEX 原 GitHub 仓库被移除，但分支版本和 ARTEX PRO 仍然存在。 [1]
- 2026-11-13: FBI 发布 FLASH-20261113-001，警告 ARTEX 入侵及 1,600 多个暴露的控制台。 [1]
- 2026-12-05: FBI IC3 发布后续通告 I-120526-PSA，更新了 TTP 与 IOC。 [2][3]
- 2026-12-09: CrowdStrike 报告 2026 年 7 月至 11 月间 AI 辅助入侵激增 91 倍。 [4]

## 来源

1. FBI FLASH-20261113-001: Threat Overview of ARTEX Autonomous Penetration Testing Framework (PDF). FBI Internet Crime Complaint Center (IC3). 发布于 2026-11-13. https://www.ic3.gov/CSA/2026/261113.pdf (访问于 2026-12-21; tier 1: government or public registry)
2. Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector (I-120526-PSA). FBI Internet Crime Complaint Center (IC3). 发布于 2026-12-05. https://www.ic3.gov/PSA/2026/PSA261205 (访问于 2026-12-21; tier 1: government or public registry)
3. FBI IC3 STIX Indicators Bundle (I-120326-PSA_stix_bundle.json). FBI Internet Crime Complaint Center (IC3). https://www.ic3.gov/PSA/2026/I-120326-PSA_stix_bundle.json (访问于 2026-12-21; tier 1: government or public registry)
4. The Rise of ARTEX: How Security Leaders Must Respond. CrowdStrike. 发布于 2026-12-09. https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/ (访问于 2026-12-21; tier 2: academic or news)
5. Investigate AI Threats with Falcon Guardian and CrowdStrike MCP. CrowdStrike. 发布于 2026-12-18. https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/ (访问于 2026-12-21; tier 2: academic or news)
6. Public Service Announcements - Internet Crime Complaint Center (IC3). FBI IC3. https://www.ic3.gov/PSA (访问于 2026-12-21; tier 1: government or public registry)

## 引用本页

Mimirwiki. "ARTEX." 版本 0fedc706, 2026-12-21. https://mimirwiki.com/zh/wiki/artex
---

Canonical page: [https://mimirwiki.com/zh/wiki/artex](https://mimirwiki.com/zh/wiki/artex)
