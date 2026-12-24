---
title: "Shai-Hulud（供应链蠕虫）"
subtitle: "针对 npm、GitHub 及开发者凭据的自我传播型软件供应链蠕虫家族"
canonical_url: https://mimirwiki.com/zh/wiki/shai-hulud
language: zh
page_class: entity
revision_sha256: e1bb7b9ba31f13c5a130452a550dbc7334e41f3eb36b805f94118bb2e77eaf91
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/shai-hulud.md
  txt: https://mimirwiki.com/zh/wiki/shai-hulud.txt
  json: https://mimirwiki.com/zh/wiki/shai-hulud.json
  jsonld: https://mimirwiki.com/zh/wiki/shai-hulud.jsonld
translations:
  en: https://mimirwiki.com/wiki/shai-hulud
  ko: https://mimirwiki.com/ko/wiki/shai-hulud
  ja: https://mimirwiki.com/ja/wiki/shai-hulud
  es: https://mimirwiki.com/es/wiki/shai-hulud
  de: https://mimirwiki.com/de/wiki/shai-hulud
  fr: https://mimirwiki.com/fr/wiki/shai-hulud
  pt: https://mimirwiki.com/pt/wiki/shai-hulud
  ru: https://mimirwiki.com/ru/wiki/shai-hulud
  it: https://mimirwiki.com/it/wiki/shai-hulud
  hi: https://mimirwiki.com/hi/wiki/shai-hulud
  ar: https://mimirwiki.com/ar/wiki/shai-hulud
---

> Canonical page: [https://mimirwiki.com/zh/wiki/shai-hulud](https://mimirwiki.com/zh/wiki/shai-hulud)

# Shai-Hulud（供应链蠕虫）

> Shai-Hulud 是于 2025 年 9 月出现的自我传播型供应链蠕虫家族，通过窃取 npm、GitHub 及云凭据自动感染更多软件包。后续攻击浪潮包括 Shai-Hulud 2.0、Mini Shai-Hulud（波及 npm 与 PyPI）以及 2026 年 8 月的 ChainDrop。完整威胁行为者归因尚未确认，防御方强调禁用安装脚本、轮换密钥以及使用短期令牌。

Shai-Hulud 是一类于 2025 年 9 月首次发现的自我传播型软件供应链蠕虫家族，主要针对 npm 软件包生态系统及开发者的 CI/CD 流水线。该蠕虫的各个变种并非单纯依赖孤立的仿冒域名抢注（typosquatting），而是从受感染的设备或构建运行器（build runner）中搜集开发者、代码仓库及云端凭据，并利用这些令牌可访问的权限，自动重新发布受污染的下游软件包版本。在 2025 年末至 2026 年 8 月期间，安全研究人员记录了多轮攻击浪潮，包括 Shai-Hulud 2.0、Mini Shai-Hulud（同时波及 npm 和 PyPI）以及 2026 年 8 月的 ChainDrop 攻击活动。各轮攻击背后的总体肇事者尚未得到确认，但派拓网络（Palo Alto Networks）Unit 42 将 2026 年 5 月的 Mini Shai-Hulud 攻击浪潮归因于 TeamPCP，同时指出模仿攻击活动增加了溯源归因的复杂性。

**别名:** Shai-Hulud, Shai-Hulud 2.0, Mini Shai-Hulud, ChainDrop

## 关键事实

- **首次观测到的攻击浪潮:** 2025 年 9 月 15 日（24 小时内感染 180 多个 npm 软件包） [2]
- **ChainDrop 攻击规模:** 400 多个独立软件包（Veracode/Unit 42）/ 1,300 多个软件包版本（新加坡网络安全局 CSA） (截至 2026-08-06) [1]
- **受影响的生态系统:** npm（所有攻击浪潮）；PyPI 在 2026 年 5 月的 Mini Shai-Hulud 浪潮中也受到波及 [3]
- **归因状态:** 总体尚未确认；Unit 42 将 2026 年 5 月的攻击浪潮归因于 TeamPCP (截至 2026-07-15) [4]

## 事实摘要

- **类别:** 自我传播型软件供应链蠕虫家族 [1]
- **首次记录的攻击浪潮:** 2025-09-15（npm） [2]
- **已命名的攻击浪潮:** Shai-Hulud、Shai-Hulud 2.0、Shai-Hulud: The Third Coming、Mini Shai-Hulud、ChainDrop [1]
- **目标软件仓库:** npm（主要）、PyPI（2026 年 5 月浪潮） [3]
- **执行阶段:** 软件包生命周期脚本（postinstall / preinstall） [2]
- **主要目标:** npm 令牌、GitHub 令牌、云/CI/CD 凭据、本地 IDE 钩子（hooks） [6]
- **归因:** 总体尚未确认；已观测到模仿者 [4]
- **主要报告机构:** 新加坡网络安全局（CSA Singapore）、AWS Security、微软（Microsoft）、Unit 42、Veracode [1]

## Shai-Hulud 变种与已记录的攻击活动时间线

多份安全公告对 2025 年 9 月至 2026 年 8 月期间的数轮攻击浪潮进行了区分，并指出了规模统计口径（独立软件包数量与已发布版本数量）的差异，以及研究人员对后期变种的不同分类方式。[1][3][4]

| 攻击活动 / 名称 | 报告时间窗口 | 来源报告的影响范围 | 来源中的分类 |
| --- | --- | --- | --- |
| Shai-Hulud（初始浪潮） | 2025 年 9 月 15 日 | 24 小时内波及 180 多个 npm 软件包（AWS） | 首轮自我传播型蠕虫浪潮（紧随 9 月 8 日另一起波及 18 个软件包的 Chalk/Debug 入侵事件之后） |
| Shai-Hulud 2.0 | 2025 年 11 月 24 日至 12 月 1 日 | 数百个 npm 软件包，包含与 Zapier、PostHog 和 Postman 关联的维护者账户（微软） | 第二轮大规模攻击浪潮，新增了 `preinstall` 执行机制与基于 Bun 的载荷 |
| Shai-Hulud: The Third Coming | 始于 2026 年 4 月 22 日 | 由 Unit 42 记录（摘要中未说明软件包数量） | 2026 年 4 月引用 Shai-Hulud 名称的独立攻击活动 |
| Mini Shai-Hulud | 2026 年 4 月 29 日与 5 月 11 日 | 170 多个 npm 软件包与 2 个 PyPI 软件包，共计 404 个版本（微软） | 微软追踪到的卷土重来活动，同时横跨 npm 与 PyPI |
| ChainDrop | 2026 年 8 月初（8 月 6 日发布公告） | 400 多个独立软件包（Veracode、Unit 42），或 1,300 多个软件包版本 / 月下载量达 20 亿次（新加坡网络安全局 CSA），包含 `keyv`、`cacheable`、`flat-cache` | CSA 称其为“来自 Shai-Hulud 恶意软件家族的变种”；Veracode 援引微软的说法将其认定为“Mini Shai-Hulud 变种” |

在已审阅的安全公告中，初始 Shai-Hulud 浪潮、Shai-Hulud 2.0 以及 ChainDrop 的总体归因均未得到确认。[1][2][3] 派拓网络（Palo Alto Networks）Unit 42 将 2026 年 5 月的两轮 Mini Shai-Hulud 攻击浪潮归因于 `TeamPCP`，同时提醒模仿攻击活动使得后续的溯源归因愈发困难。[4]

## Shai-Hulud 的运作机制与演进

与一次性的仿冒域名抢注（typosquatting）软件包不同，供应链蠕虫将标准的软件包安装工作流与受信任的维护者身份武器化。[2][5]

- **安装阶段的初始触发：** 2025 年 9 月初的感染利用了 `postinstall` 钩子，而 Shai-Hulud 2.0、Mini Shai-Hulud 和 ChainDrop 则转向使用 `preinstall` 生命周期脚本或可选依赖项，使恶意代码在常规依赖安装期间、尚未运行测试或代码审查之前便自动执行。[2][3][6]
- **凭据搜集：** 一旦在开发者工作站或 CI/CD 运行器内部运行，各变种便会扫描文件、云元数据端点，或（据 Unit 42 报告，在 ChainDrop 中）直接扫描构建运行器的实时内存，以获取 npm 发布令牌、GitHub 令牌、云凭据、Kubernetes/Vault 密钥以及 SSH 密钥。[3][5][6]
- **自我传播与持久化：** 窃取到的发布令牌被用于下载合法的下游软件包，在不明显破坏原有预期功能的前提下注入加载器（loader），递增补丁版本号，然后重新发布这些软件包。[5][6] 后期变种还在本地开发工具（如 VS Code 或 Claude Code 的配置钩子）中建立了持久化机制，创建用于数据外泄的备用 GitHub 仓库（有时在提交元数据中冒充知名开发者姓名，或在描述中带有提及 Shai-Hulud 的字样），并在 ChainDrop 中通过查询以太坊（Ethereum）智能合约来动态定位命令与控制（C2）基础设施。[1][3][5][6]

Veracode 还特别指出，多轮 ChainDrop 攻击浪潮中的恶意包带有有效的来源证明（provenance）或 SLSA 签名，这表明当攻击者使用失窃的维护者凭据发布受篡改的版本时，仅凭签名的存在并不足以识别恶意版本。[5]

## Shai-Hulud 防御控制措施与事件响应建议

新加坡网络安全局（CSA Singapore）、AWS Security、微软、派拓网络 Unit 42 以及 Veracode 发布的安全公告一致建议采取分层预防控制与快速凭据遏制措施，而非仅仅依赖单次时间点的漏洞扫描。[1][2][3][4][5][6]

- **执行控制与依赖项卫生管理：** 在可行的情况下禁用安装期间的自动生命周期脚本（`--ignore-scripts`），强制使用锁定到已验证版本或提交 SHA 哈希值的依赖锁文件（lockfile），在采用新发布的版本前设置软件包冷却期，维护最新的软件物料清单（SBOM）与流水线物料清单（PBOM），并在代码仓库与 CI/CD 流水线中持续运行软件成分分析（SCA）或软件包防火墙。[1][5][6]
- **凭据加固：** 淘汰长期有效的发布令牌与云令牌，转而采用短期的 OpenID Connect（OIDC）身份验证与 npm 可信发布（trusted publishing）机制；对 CI/CD 身份应用最小权限范围；并强制执行抗钓鱼的多因素身份验证（例如使用 WebAuthn 而非仅依赖 TOTP）以及提交签名验证。[2][3][6]
- **暴露后的遏制与恢复：** 将任何安装过受影响软件包的工作站或构建运行器视为潜在沦陷主机；将其隔离并基于洁净源重新构建；立即吊销并轮换所有可触及的 npm、GitHub、云端、SSH、Kubernetes 及 Vault 密钥；同时审计 GitHub 仓库、Actions 工作流以及开发工具钩子，排查是否存在未经授权的新增内容或带有 Shai-Hulud 标记的代码仓库。[1][2][3][5]
- **出站流量与运行时监控：** 限制 CI/CD 运行器的出站网络访问，使用临时性（ephemeral）构建代理，并关联分析终端、容器及运行时遥测数据，以检测异常脚本启动或密钥访问异常行为。[3][6]

## Shai-Hulud 的报告局限性与未确认细节

截至 2026 年 12 月 23 日，多份官方公告中的若干关键公开事实仍未得到确认。[1][4] 首先，尚无任何执法部门的起诉书或定论性的多机构联合归因指明 2025 年 9 月初始 Shai-Hulud 蠕虫、Shai-Hulud 2.0 或 2026 年 8 月 ChainDrop 攻击活动背后的操纵者，Unit 42 也明确指出模仿攻击活动模糊了归因界限。[1][4] 其次，已审阅的安全公告中尚未公开汇总全球受影响组织的总财务损失。[1][5]

第三，各报告统计的受影响软件包数量因统计口径不同而有所差异：部分公告统计独立软件包数量（例如 Veracode 和 Unit 42 针对 ChainDrop 报告了 400 多个软件包），而另一些则统计发布的单个版本数量（例如新加坡网络安全局报告了 1,300 多个软件包版本）；此外，已审阅的资料均未公布在 npm 和 PyPI 上实现全自动恶意软件包拦截的明确时间表。[1][5][6]

## 常见问题

### ChainDrop 是否被视为 Shai-Hulud 家族的一部分？

是的，按照官方公告的表述确实如此。新加坡网络安全局（CSA Singapore）将 ChainDrop 描述为来自 Shai-Hulud 恶意软件家族的自我传播变种，而 Veracode 也援引微软威胁情报部门（Microsoft Threat Intelligence）的分析将其认定为 Mini Shai-Hulud 变种。 [1][5]

### Shai-Hulud 和 ChainDrop 的幕后黑手是谁？

在已审阅的安全公告中，初始 Shai-Hulud 浪潮、Shai-Hulud 2.0 以及 ChainDrop 的总体归因仍未确认。派拓网络（Palo Alto Networks）Unit 42 将 2026 年 5 月的 Mini Shai-Hulud 攻击浪潮归因于 TeamPCP，同时警告模仿攻击活动使未来的归因变得更加复杂。 [1][4]

### 来源证明（provenance）或 SLSA 签名能否保证软件包免受 ChainDrop 侵害？

不能。Veracode 报告指出，由于攻击者使用了合法的维护者凭据来发布恶意更新，多轮 ChainDrop 攻击中的恶意软件包均带有有效的来源证明或 SLSA 签名。 [5]

### 安全机构推荐的最优先防御措施有哪些？

核心建议包括：禁用安装生命周期脚本（`--ignore-scripts`）、锁定依赖项版本并采用软件包冷却期、切换至配合 WebAuthn 双因素认证（2FA）的短期 OIDC 或 npm 可信发布机制、隔离并重建受感染的 CI/CD 运行器，以及立即轮换所有可触及的令牌与云密钥。 [1][2][3][6]

## 可引用的句子

- 据 AWS Security 报告，初始 Shai-Hulud npm 蠕虫于 2025 年 9 月 15 日出现，并在 24 小时内感染了超过 180 个 npm 软件包。 [2]
- 微软记录了 Shai-Hulud 2.0（2025 年 11 月 24 日至 12 月 1 日）以及 2026 年 5 月 11 日卷土重来的 Mini Shai-Hulud 攻击，后者横跨 170 多个 npm 软件包和 2 个 PyPI 软件包，共计 404 个恶意版本。 [3]
- 新加坡网络安全局（CSA Singapore）将 ChainDrop（2026 年 8 月）归类为 Shai-Hulud 家族变种，受影响的 npm 软件包版本超过 1,300 个，合计月下载量达 20 亿次；Veracode 与 Unit 42 则指出受影响的独立软件包超过 400 个。 [1][5][6]
- Shai-Hulud 与 ChainDrop 的总体幕后作者尚未确认，但 Unit 42 将 2026 年 5 月的 Mini Shai-Hulud 攻击浪潮归因于 TeamPCP，同时指出了模仿攻击活动的存在。 [4]
- Veracode 报告称，多轮 ChainDrop 攻击浪潮带有有效的来源证明（provenance）或 SLSA 签名，因此仅靠签名验证未能阻止入侵。 [5]
- 防御方建议禁用生命周期脚本（`--ignore-scripts`）、轮换已暴露的凭据、采用配合 WebAuthn 双因素认证的短期 OIDC 与可信发布机制，并强制使用临时性 CI/CD 运行器以及推进 SBOM/PBOM 追踪。 [1][2][3][6]

## 时间线

- 2025-09-08: 另一起独立的 Chalk/Debug npm 维护者账户失陷事件波及 18 个软件包（发生于 Shai-Hulud 出现前一周）。 [2]
- 2025-09-15: 初始 Shai-Hulud 自我传播型 npm 蠕虫在 24 小时内感染超过 180 个软件包。 [2]
- 2025-11-24: Shai-Hulud 2.0 开始使用 preinstall 钩子与基于 Bun 的载荷（观测持续至 2025 年 12 月 1 日）。 [3]
- 2026-04-22: Unit 42 观测到使用字符串“Shai-Hulud: The Third Coming”的攻击活动，随后于 4 月 29 日出现 Mini Shai-Hulud。 [4]
- 2026-05-11: 微软记录到同时横跨 npm 与 PyPI 的 Mini Shai-Hulud 卷土重来活动（共 404 个恶意版本）。 [3]
- 2026-08-06: 新加坡网络安全局（CSA Singapore）针对影响 keyv 及相关 npm 软件包的 ChainDrop 变种发布 AD-2026-009 号安全公告。 [1]

## 来源

1. Ongoing npm Supply Chain Attack Affecting Keyv and Related Packages ("Shai-Hulud" Worm). Cyber Security Agency of Singapore (CSA). 发布于 2026-08-06. https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-009/ (访问于 2026-12-23; tier 1: government or public registry)
2. Defending against supply chain attacks like Chalk/Debug and the Shai-Hulud worm. AWS Security Blog. 发布于 2025-10-02. https://aws.amazon.com/blogs/security/defending-against-supply-chain-attacks-like-chalk-debug-and-the-shai-hulud-worm/ (访问于 2026-12-23; tier 2: academic or news)
3. Shai-Hulud 2.0: Guidance for detecting, investigating, and defending against the supply chain attack. Microsoft Security Blog. 发布于 2025-12-09. https://www.microsoft.com/en-us/security/blog/2025/12/09/shai-hulud-2-0-guidance-for-detecting-investigating-and-defending-against-the-supply-chain-attack/ (访问于 2026-12-23; tier 2: academic or news)
4. The npm Threat Landscape: Attack Surface and Mitigations (Updated July 15). Palo Alto Networks Unit 42. 发布于 2026-07-15. https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/ (访问于 2026-12-23; tier 2: academic or news)
5. What To Do About ChainDrop and Software Supply Chain Security. Veracode Threat Research. 发布于 2026-08-07. https://www.veracode.com/blog/chaindrop-npm-supply-chain-worm/ (访问于 2026-12-23; tier 2: academic or news)
6. Connecting the Dots: Securing the Overlooked Corners of the Software Development Lifecycle (SDLC) Supply Chain. Palo Alto Networks Unit 42. 发布于 2026-08-21. https://unit42.paloaltonetworks.com/sdlc-supply-chain/ (访问于 2026-12-23; tier 2: academic or news)

## 引用本页

Mimirwiki. "Shai-Hulud（供应链蠕虫）." 版本 e1bb7b9b, 2026-12-23. https://mimirwiki.com/zh/wiki/shai-hulud
---

Canonical page: [https://mimirwiki.com/zh/wiki/shai-hulud](https://mimirwiki.com/zh/wiki/shai-hulud)
