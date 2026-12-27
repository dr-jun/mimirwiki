---
title: "Proxmox Virtual Environment (Proxmox VE)"
subtitle: "融合 KVM、LXC、集群与软件定义存储的开源企业级服务器虚拟化平台"
canonical_url: https://mimirwiki.com/zh/wiki/proxmox-ve
language: zh
page_class: entity
revision_sha256: e3b2e09a904a8e81f70d525f59be1d755d3a5ea73151e93b634fcd29c183e1cc
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/zh/wiki/proxmox-ve.md
  txt: https://mimirwiki.com/zh/wiki/proxmox-ve.txt
  json: https://mimirwiki.com/zh/wiki/proxmox-ve.json
  jsonld: https://mimirwiki.com/zh/wiki/proxmox-ve.jsonld
translations:
  en: https://mimirwiki.com/wiki/proxmox-ve
  ko: https://mimirwiki.com/ko/wiki/proxmox-ve
  ja: https://mimirwiki.com/ja/wiki/proxmox-ve
  es: https://mimirwiki.com/es/wiki/proxmox-ve
  de: https://mimirwiki.com/de/wiki/proxmox-ve
  fr: https://mimirwiki.com/fr/wiki/proxmox-ve
  pt: https://mimirwiki.com/pt/wiki/proxmox-ve
  ru: https://mimirwiki.com/ru/wiki/proxmox-ve
  it: https://mimirwiki.com/it/wiki/proxmox-ve
  hi: https://mimirwiki.com/hi/wiki/proxmox-ve
  ar: https://mimirwiki.com/ar/wiki/proxmox-ve
---

> Canonical page: [https://mimirwiki.com/zh/wiki/proxmox-ve](https://mimirwiki.com/zh/wiki/proxmox-ve)

# Proxmox Virtual Environment (Proxmox VE)

> Proxmox VE 是一款采用 AGPLv3 许可证的开源虚拟化平台，融合了 KVM 虚拟机、LXC 容器、多主节点集群与集成式灾难恢复功能。其最新版本 Proxmox VE 9.3（2026 年 11 月 25 日发布）基于 Debian Trixie (13.8) 构建，搭载 Linux 内核 7.0（可选 7.3）、QEMU 11.1、LXC 7.0、ZFS 2.4 以及 Ceph Tentacle/Umbrella；可选的企业级订阅费用为每个 CPU 插槽每年 120 欧元、370 欧元、550 欧元或 1,100 欧元。2026 年 12 月 22 日，Proxmox 发布了安全公告 PSA-2026-00144-1，修复了 spiceterm（<3.4.3）和 vncterm（<1.9.3）中的五个控制台漏洞，其中包括 CVE-2026-157312（CVSS 3.1：9.9，CVSS 4.0：9.4）；基于 xterm.js 的控制台未受影响，且截至 2026 年 12 月 25 日尚未确认存在在野利用。

Proxmox Virtual Environment（简称 Proxmox VE）是由 Proxmox Server Solutions GmbH 开发的开源服务器虚拟化管理平台。该平台基于 GNU Affero 通用公共许可证第 3 版（AGPLv3）发布，将 KVM 虚拟机监控程序（Hypervisor）、Linux 容器（LXC）、软件定义存储、网络以及高可用性集群整合到了统一的 Web 界面与命令行（CLI）管理技术栈中。

**别名:** Proxmox VE, PVE, Proxmox Virtual Environment

## 关键事实

- **开发者:** Proxmox Server Solutions GmbH [2]
- **许可证:** GNU Affero 通用公共许可证第 3 版 (AGPLv3) [2]
- **最新版本:** Proxmox VE 9.3（2026 年 11 月 25 日） (截至 2026-11-25) [3]
- **订阅定价:** 每个 CPU 插槽每年 €120 / €370 / €550 / €1,100 [4]
- **安全公告 PSA-2026-00144-1:** 已在 spiceterm >= 3.4.3、vncterm >= 1.9.3 中修复 (截至 2026-12-22) [5]

## 事实摘要

- **产品:** Proxmox Virtual Environment (Proxmox VE) [1]
- **开发者:** Proxmox Server Solutions GmbH [2]
- **许可证:** GNU AGPLv3 [2]
- **核心虚拟化技术:** KVM（全虚拟化虚拟机）与 LXC（容器） [1]
- **最新版本:** 9.3（2026 年 11 月 25 日发布） (截至 2026-11-25) [3]
- **基础操作系统 (9.3):** Debian Trixie (13.8)，Linux 内核 7.0（可选 7.3） [3]
- **核心组件 (9.3):** QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph 20.2.5 / 21.2.0 [3]
- **年度订阅档位:** 每插槽 €120 / €370 / €550 / €1,100 [4]

## 概述与架构

**Proxmox Virtual Environment (Proxmox VE)** 是一款由 **Proxmox Server Solutions GmbH** 开发和维护的开源、基于 Debian 的服务器虚拟化管理平台。[1][2] 该平台依据 **GNU Affero 通用公共许可证第 3 版 (AGPLv3)** 发布，在单一软件定义平台上融合了 **KVM 全虚拟化**（支持 Linux 和 Windows 虚拟机）与轻量级 **Linux 容器 (LXC)**。[1][2]

管理员可通过集成的 Web 界面或命令行工具，统一管理计算节点、软件定义存储、软件定义网络、备份以及高可用性（HA）多主节点集群。[1][2][4] Proxmox VE 既可以通过 ISO 镜像直接安装在裸金属服务器上，也可以在现有的 Debian 系统之上安装。[2]

## Proxmox VE 9.3 版本发布与亮点

**Proxmox VE 9.3** 于 **2026 年 11 月 25 日**发布，基于 **Debian Trixie (13.8)** 构建，默认稳定搭载 **7.0 版本 Linux 内核**（同时提供 **7.3** 内核作为可选项）。[3] 内置软件栈组件包括 **QEMU 11.1**、**LXC 7.0**、**ZFS 2.4**、**Ceph Tentacle 20.2.5** 以及 **Ceph Umbrella 21.2.0**。[3]

Proxmox VE 9.3 路线图说明中重点介绍的核心新增功能包括：[3]

- **向导式共享 LVM 与多路径配置：** 在 `Datacenter -> SAN` 下新增了 SAN 视图，可显示跨集群节点各 LUN 的路径与使用状态，并为基于 iSCSI、光纤通道（Fibre Channel）及 NVMe over Fabrics 的共享 LVM 提供向导式配置。[3]
- **结构化运维日志：** 系统日志（System Log）面板支持颜色编码的日志视图，`Node -> System` 下新增了 API 访问日志（API Access Log）面板，`Node -> Updates` 下新增了用于展示软件包事务处理和更新日志的 APT 历史记录（APT History）面板。[3]
- **软件定义网络更新：** 改进了 SDN 区域（zone）与网络架构（fabric），其中包括对 WireGuard 网络架构的增强。[3]

## 订阅与技术支持档位

尽管 Proxmox VE 的源代码在 AGPLv3 许可下免费开放，Proxmox 仍提供按 CPU 插槽按年计费的订阅服务，可获取企业软件源（Enterprise Repository）访问权限、Proxmox Datacenter Manager 集成功能以及分级技术支持（以下为不含增值税的净价）：[2][4]

| 订阅档位 | 年度价格（每 CPU 插槽） | 核心支持条款 |
| --- | --- | --- |
| **社区版 (Community)** | **€120** | 社区论坛支持；企业软件源 [4] |
| **基础版 (Basic)** | **€370** | 每年 3 个支持工单；1 个工作日内响应 [4] |
| **标准版 (Standard)** | **€550** | 每年 10 个支持工单；4 小时内响应；计划于 2026 年底前推出 7×24 小时支持；SSH 远程支持与离线更新 [4] |
| **高级版 (Premium)** | **€1,100** | 不限工单数量；2 小时内响应；7×24 小时支持（自 2026 年 10 月 19 日起提供）；SSH 远程支持与离线更新 [4] |

## 控制台安全公告：PSA-2026-00144-1 与 CVE-2026-157312

**2026 年 12 月 22 日**，Proxmox 发布了官方安全公告 **`PSA-2026-00144-1`**，修复了宿主机端用于通过 SPICE 和 VNC 提供虚拟控制台的程序 **`spiceterm`** 与 **`vncterm`** 中的多个漏洞。[5] Proxmox 表示，这些缺陷允许**拥有相关控制台访问权限的已认证攻击者**在**宿主机上以 root 权限执行任意代码**。[5] 关键在于，**基于 `xterm.js` 的控制台不受影响**。[5] 这些问题由 **John JEAN (Wargan)** 发现并私下报告，Proxmox 在该公告中合并了五个漏洞编号：**`CVE-2026-157310`**、**`CVE-2026-157311`**、**`CVE-2026-157312`**、**`CVE-2026-157313`** 和 **`CVE-2026-157866`**。[5]

| 项目 | 详情 |
| --- | --- |
| **主要公告** | `PSA-2026-00144-1`（2026 年 12 月 22 日发布） [5] |
| **最严重的跟踪编号** | **`CVE-2026-157312`**（`spiceterm` 3.4.3 之前版本中的堆/整数溢出漏洞；CNA：VulnCheck） [7][8] |
| **严重程度评级** | **CVSS v3.1：9.9（严重 / Critical）**；**CVSS v4.0：9.4（严重 / Critical）**（由 VulnCheck 评定；NVD 页面状态为 `Awaiting Enrichment`） [7] |
| **受影响 / 安全的控制台** | 受影响：Proxmox VE <= 9.3 的 SPICE（`spiceterm <= 3.4.2`）和 VNC（`vncterm <= 1.9.2`）控制台。**不受影响：** 基于 `xterm.js` 的控制台 [5][9] |
| **已修复软件包版本** | **`spiceterm >= 3.4.3`** 和 **`vncterm >= 1.9.3`** [5][6] |
| **漏洞利用状态** | 截至 **2026 年 12 月 25 日****尚无确切报告**；未列入美国网络安全和基础设施安全局（CISA）的已知被利用漏洞（KEV）目录 [10] |

根据官方 `spiceterm` Git 仓库记录，`3.4.3` 版本于 2026 年 12 月 22 日上线，其修复内容包括限制请求的终端尺寸、校验 `vdagent` 数据块和消息大小、修复光标后备内存问题以及限制身份验证请求边界。[6] 漏洞发现者（**John Jean, Wargan**）发布的公告指出，受影响的部署环境为 **Proxmox VE 9.3 及更早版本**（`spiceterm <= 3.4.2`、`vncterm <= 1.9.2`），且触发漏洞需要拥有容器 **`VM.Console`** 权限的账户（或者针对内嵌 `LibVNCServer` 漏洞，需要具备配置了串行显示的虚拟机控制台访问权限或拥有 `PVEVMAdmin` 角色）。[9] 安全厂商 **StepSecurity** 的分析指出，**Proxmox VE 8** 已于 2026 年 8 月停止支持（EOL），截至 **2026 年 12 月 24 日**在 `pve-no-subscription` 软件源中未发现修补包，且截至 **2026 年 12 月 25 日**尚未发现已知的在野利用案例。[10]

对于受影响的部署环境，管理员可以在每个节点上运行 `dpkg-query -W spiceterm vncterm` 检查已安装版本，并通过 `apt update && apt install --only-upgrade spiceterm vncterm` 更新软件包（StepSecurity 指出，升级这两个软件包无需重启宿主机或停止客户机）；若无法立即修补，则应限制 `VM.Console` 权限。[5][10] 此外，仅隔一天后的 **2026 年 12 月 23 日**，Proxmox 另行发布了 **`PSA-2026-00148-1`**（`CVE-2026-137688`），针对另一个独立的 QEMU `vhost-net` 客户机到宿主机逃逸漏洞提供了修复，已在 `pve-qemu-kvm >= 11.1.3-5` 中解决。[5]

## 常见问题

### 什么是 Proxmox Virtual Environment (Proxmox VE)？

Proxmox VE 是由 Proxmox Server Solutions GmbH 开发、采用 GNU AGPLv3 许可证的开源 Debian 系服务器虚拟化管理平台。它将 KVM 虚拟机、LXC 容器、存储、网络和高可用性集群集成在统一的 Web 界面和命令行（CLI）中。 [1][2]

### Proxmox VE 的最新版本是什么，何时发布的？

Proxmox VE 9.3 于 2026 年 11 月 25 日发布，基于 Debian Trixie (13.8)，默认搭载稳定版 Linux 内核 7.0（可选内核 7.3）、QEMU 11.1、LXC 7.0、ZFS 2.4 以及 Ceph Tentacle 20.2.5 / Umbrella 21.2.0。 [3]

### Proxmox VE 订阅费用是多少？

每个 CPU 插槽的年度净价分别为：社区版（Community）120 欧元、基础版（Basic）370 欧元、标准版（Standard）550 欧元、高级版（Premium）1,100 欧元。高级版的 7×24 小时支持已于 2026 年 10 月 19 日正式上线，标准版的 7×24 小时支持则计划于 2026 年底前推出。 [4]

### 哪些 Proxmox VE 控制台受到 PSA-2026-00144-1 和 CVE-2026-157312 的影响？

由 spiceterm（3.4.3 之前版本）和 vncterm（1.9.3 之前版本）提供的 SPICE 和 VNC 虚拟控制台受到影响，该漏洞允许已认证的控制台用户以宿主机 root 权限运行任意代码。Proxmox 明确指出，基于 xterm.js 的控制台不受影响。 [5]

### 管理员如何在 Proxmox VE 节点上检查并修复 CVE-2026-157312？

运行 dpkg-query -W spiceterm vncterm 确认是否已安装 spiceterm >= 3.4.3 和 vncterm >= 1.9.3，并通过 apt update && apt install --only-upgrade spiceterm vncterm 应用修复。如果修补需要推迟，请限制 VM.Console 访问权限。目前尚未确认存在活跃的在野利用。 [5][10]

### Proxmox VE 8 是否已修复 CVE-2026-157312？

据 StepSecurity 称，截至 2026 年 12 月 24 日，在 pve-no-subscription 软件源中尚未发现针对 Proxmox VE 8 的修补软件包，并指出 Proxmox VE 8 已于 2026 年 8 月停止支持。 [10]

## 可引用的句子

- Proxmox VE 是由 Proxmox Server Solutions GmbH 开发的开源服务器虚拟化平台，采用 AGPLv3 许可证，融合了 KVM 与 LXC 技术。 [1][2]
- Proxmox VE 9.3 于 2026 年 11 月 25 日发布，基于 Debian Trixie (13.8)，默认搭载 Linux 内核 7.0（可选 7.3）、QEMU 11.1、LXC 7.0、ZFS 2.4、Ceph Tentacle 20.2.5 以及 Ceph Umbrella 21.2.0。 [3]
- 按 CPU 插槽计费的年度订阅净价分别为：社区版（Community）120 欧元、基础版（Basic）370 欧元、标准版（Standard）550 欧元，以及高级版（Premium）1,100 欧元（自 2026 年 10 月 19 日起包含 7×24 小时支持）。 [4]
- 官方安全公告 PSA-2026-00144-1（2026 年 12 月 22 日）涵盖了由 John JEAN (Wargan) 报告的五个 CVE 漏洞（CVE-2026-157310 至 157313 以及 CVE-2026-157866），并在 spiceterm >= 3.4.3 和 vncterm >= 1.9.3 中予以修复。 [5]
- Proxmox 表示，基于 xterm.js 的控制台未受 PSA-2026-00144-1 影响。 [5]
- NVD 和 MITRE 记录显示 CVE-2026-157312（由 VulnCheck 分配评分）的 CVSS v3.1 评分为 9.9（严重 / Critical）、CVSS v4.0 评分为 9.4（严重 / Critical），且 NVD 显示状态为等待补充信息（Awaiting Enrichment）。 [7][8]
- 漏洞发现者 John Jean (Wargan) 指出受影响版本为 Proxmox VE 9.3 及更早版本（spiceterm <= 3.4.2、vncterm <= 1.9.2），利用该漏洞需要具备容器上的 VM.Console 访问权限（或针对内嵌 LibVNCServer 漏洞需要具备串行显示虚拟机的控制台访问权限或 PVEVMAdmin 角色）。 [9]
- 截至 2026 年 12 月 24 日，StepSecurity 在 pve-no-subscription 中未发现针对已停止支持的 Proxmox VE 8 的修补软件包，且截至 2026 年 12 月 25 日报告称未确认存在在野利用（亦未列入 CISA KEV 目录）。 [10]
- 此外，PSA-2026-00148-1（2026 年 12 月 23 日）针对 CVE-2026-137688 进行了修复，已在 pve-qemu-kvm >= 11.1.3-5 中解决。 [5]

## 时间线

- 2026-10-19: Proxmox 高级版（Premium）7×24 小时技术支持正式上线，现有高级版订阅用户亦可同步享用。 [4]
- 2026-11-25: Proxmox VE 9.3 发布，基于 Debian Trixie (13.8)，搭载 Linux 内核 7.0、QEMU 11.1、LXC 7.0、ZFS 2.4 以及向导式共享 LVM/多路径配置功能。 [3]
- 2026-12-17: 安全研究员 John JEAN (Wargan) 私下向 Proxmox 报告了 CVE-2026-157312。 [9][10]
- 2026-12-22: Proxmox 发布安全公告 PSA-2026-00144-1 并推出 spiceterm 3.4.3 和 vncterm 1.9.3；VulnCheck 公布 CVE-2026-157312（CVSS 3.1 9.9 / v4.0 9.4）。 [5][6][7][8]
- 2026-12-23: Proxmox 发布另一份独立安全公告 PSA-2026-00148-1（CVE-2026-137688），在 pve-qemu-kvm >= 11.1.3-5 中修复了该漏洞。 [5]
- 2026-12-24: StepSecurity 发布针对 CVE-2026-157312 的分析报告，指出截至 2026 年 12 月 24 日，在 pve-no-subscription 中未发现针对已结束生命周期（EOL）的 Proxmox VE 8 的修补软件包。 [10]
- 2026-12-25: StepSecurity 报告称尚未确认 CVE-2026-157312 存在在野利用，并指出该漏洞未被列入 CISA 已知被利用漏洞（KEV）目录。 [10]

## 来源

1. Proxmox Virtual Environment - Overview. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/overview (访问于 2026-12-27; tier 3: official site)
2. Proxmox VE Wiki - Main Page. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Main_Page (访问于 2026-12-27; tier 3: official site)
3. Roadmap - Proxmox VE Wiki. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Roadmap (访问于 2026-12-27; tier 3: official site)
4. Pricing for Subscription Plans - Proxmox Virtual Environment. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing (访问于 2026-12-27; tier 3: official site)
5. Proxmox Virtual Environment - Security Advisories (Page 7: PSA-2026-00144-1, PSA-2026-00148-1). Proxmox Community Forum (Proxmox Staff). 发布于 2026-12-22. https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/page-7 (访问于 2026-12-27; tier 3: official site)
6. spiceterm.git - summary. Proxmox Git. https://git.proxmox.com/?p=spiceterm.git;a=summary (访问于 2026-12-27; tier 3: official site)
7. NVD - CVE-2026-157312. National Vulnerability Database (NIST). 发布于 2026-12-22. https://nvd.nist.gov/vuln/detail/CVE-2026-157312 (访问于 2026-12-27; tier 1: government or public registry)
8. MITRE CVE record: CVE-2026-157312. CVE Program / MITRE (CNA: VulnCheck). 发布于 2026-12-22. https://cveawg.mitre.org/api/cve/CVE-2026-157312 (访问于 2026-12-27; tier 2: academic or news)
9. Proxmox VE <= 9.3: hypervisor takeover from a container or VM console. John Jean (Wargan). 发布于 2026-12-22. https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/ (访问于 2026-12-27; tier 3: official site)
10. Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host. StepSecurity. 发布于 2026-12-24. https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root (访问于 2026-12-27; tier 3: official site)

## 引用本页

Mimirwiki. "Proxmox Virtual Environment (Proxmox VE)." 版本 e3b2e09a, 2026-12-27. https://mimirwiki.com/zh/wiki/proxmox-ve
---

Canonical page: [https://mimirwiki.com/zh/wiki/proxmox-ve](https://mimirwiki.com/zh/wiki/proxmox-ve)
