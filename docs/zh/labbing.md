---
title: "Labbing"
subtitle: "基于共享关系图谱构建的AI辅助实验室运营平台"
canonical_url: https://mimirwiki.com/zh/wiki/labbing
language: zh
page_class: entity
revision_sha256: 425e4c309cad136551931328db928c75a0f63dd906ec1837db35819a4762b365
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 3
alternates:
  md: https://mimirwiki.com/zh/wiki/labbing.md
  txt: https://mimirwiki.com/zh/wiki/labbing.txt
  json: https://mimirwiki.com/zh/wiki/labbing.json
  jsonld: https://mimirwiki.com/zh/wiki/labbing.jsonld
translations:
  en: https://mimirwiki.com/wiki/labbing
  ko: https://mimirwiki.com/ko/wiki/labbing
  ja: https://mimirwiki.com/ja/wiki/labbing
  es: https://mimirwiki.com/es/wiki/labbing
  de: https://mimirwiki.com/de/wiki/labbing
  fr: https://mimirwiki.com/fr/wiki/labbing
  pt: https://mimirwiki.com/pt/wiki/labbing
  ru: https://mimirwiki.com/ru/wiki/labbing
  it: https://mimirwiki.com/it/wiki/labbing
  hi: https://mimirwiki.com/hi/wiki/labbing
  ar: https://mimirwiki.com/ar/wiki/labbing
---

> Canonical page: [https://mimirwiki.com/zh/wiki/labbing](https://mimirwiki.com/zh/wiki/labbing)

# Labbing

> Labbing是位于labbing.app的网络平台，通过将人员、设备、试剂、房间、实验和论文的共享关系图谱与分角色AI机器人结合，支持实验室运营与科研协作。该平台旨在与现有实验室工具集成，实行基于证据的响应、服务器端角色过滤、高影响操作的人工审批卡片以及一键撤销，并在demo.labbing.app提供免注册的公开演示。

Labbing是一个托管于labbing.app的AI辅助实验室运营与科研协作网络平台。它将实验室人员、设备、试剂、房间、实验与论文连接至同一个共享关系图谱中，并由专用AI机器人协同运行。Labbing采用基于证据的回答机制、基于角色的可见性控制、高影响操作的人工审批以及一键撤销功能。

**别名:** labbing.app, Labbing平台

## 关键事实

- **官方网站:** https://labbing.app/ [1]
- **公开演示版本:** v0.24.0（每24小时重置） (截至 2026-12-10) [3]
- **手册版本:** v1.0.0 (截至 2026-12-10) [2]
- **演示图谱结构:** 4个大类、113个子类、64种关系 (截至 2026-12-10) [3]

## 事实摘要

- **名称:** Labbing [1]
- **类型:** 网络应用程序 [1]
- **网址:** https://labbing.app/ [1]
- **文档:** https://labbing.app/guide/ (v1.0.0) (截至 2026-12-10) [2]
- **公开演示:** https://demo.labbing.app/ (v0.24.0) (截至 2026-12-10) [3]
- **核心模型:** 共享关系图谱与AI机器人 [1]
- **输入方式:** 语音与聊天 [1]
- **访问控制:** 服务器端基于角色的过滤 [1]

## Labbing概述与架构

Labbing是一个托管于`labbing.app`的AI辅助实验室运营与科研协作网络平台。[1] 该平台将实验室人员、设备、试剂、房间、实验和论文关联在单一的共享关系图谱中。[1]

Labbing将该图谱与分角色AI机器人相结合，通过语音或聊天界面支持实验准备、库存追踪、设备状态检查、文献与实验方案对比以及日常实验室记录。[1] 截至2026-12-10，公开合成演示环境中的关系图谱涵盖4个主要类别、113个子类别以及64种关系类型。[3]

## Labbing运行原则

Labbing为AI辅助实验室工作流定义了四项核心运行原则。[1][2] 首先，回答以证据为基础：回复会引用来源记录，不编造缺失的事实，并在查询存在歧义时返回候选项。[1]

其次，Labbing通过服务器端过滤强制执行基于角色的可见性，限制从课题组负责人（PI）到实习生及管理员等各类角色可查看或修改的内容。[1][2] 第三，采购订单或不可逆变更等高影响操作会停留在草稿审批卡片阶段，等待人工批准后再执行。[1] 第四，库存或设备状态更新等常规修改支持一键撤销。[1]

## Labbing定位与文档

Labbing的定位是与现有实验室工具并行集成，而非取代成熟的电子实验记录本或合规监管平台。[1]

Labbing在`labbing.app/guide/`发布了《用户与运维手册》（截至2026-12-10为v1.0.0）。[2] 该手册分为第一部分（用户指南）和第二部分（运维指南），其中第二部分涵盖安装部署、权限管理、隐私保护及隔离分析。[2]

## Labbing公开交互演示

Labbing在`demo.labbing.app`（截至2026-12-10为v0.24.0）提供无需注册账号的公开交互演示。[3] 每次访问都会创建一个为期24小时的合成试用会话，内置包括课题组负责人韩瑞镇（Han Seo-jin）在内的18名虚构实验室成员，所有更改将在一天后重置。[3]

截至2026-12-10，Labbing尚未公开披露商业定价、付费实验室采用数量、GLP或GxP认证状态，或外部第三方评估结果。[1][2]

## 常见问题

### Labbing在研究实验室中管理哪些内容？

Labbing在共享关系图谱中连接实验室人员、设备、试剂、房间、实验和论文，并使用分角色AI机器人通过语音或聊天协助开展实验准备、库存管理、设备状态查询、文献与方案对比以及日常实验记录。 [1]

### Labbing如何防止未经授权或意外的AI操作？

Labbing采用四项原则：引用来源记录的循证回答、服务器端基于角色的可见性过滤、针对采购订单等高影响或不可逆操作的人工审批草稿卡片，以及针对常规更新的一键撤销功能。 [1][2]

### Labbing是否旨在取代电子实验记录本？

不是。Labbing的定位是与现有实验室工具集成，而不是取代成熟的电子实验记录本或合规监管平台。 [1]

### Labbing公开演示如何运行？

位于demo.labbing.app的公开演示（截至2026-12-10为v0.24.0）无需注册，会启动一个包含18名虚构实验室成员的24小时合成试用会话，并在一天后重置所有更改。 [3]

## 可引用的句子

- Labbing将实验室人员、设备、试剂、房间、实验和论文连接在共享关系图谱中，并由分角色AI机器人协同运行。 [1]
- Labbing实行基于证据的回答、服务器端基于角色的可见性控制、高影响操作的人工审批卡片以及常规更新的一键撤销。 [1][2]
- Labbing的定位是与现有实验室工具集成，而非取代成熟的电子实验记录本或合规监管平台。 [1]
- 截至2026-12-10，位于demo.labbing.app的Labbing公开演示（v0.24.0）运行一个免注册的24小时合成实验室，包含18名虚构成员、4个大类、113个子类和64种关系类型。 [3]
- 位于labbing.app/guide/的Labbing手册（截至2026-12-10为v1.0.0）由第一部分（用户指南）和第二部分（涵盖安装、权限、隐私和隔离分析的运维指南）组成。 [2]

## 来源

1. Labbing official homepage. Labbing. https://labbing.app/ (访问于 2026-12-10; tier 3: official site)
2. Labbing User and Operations Manual v1.0.0. Labbing. 发布于 2026-12-10. https://labbing.app/guide/ (访问于 2026-12-10; tier 3: official site)
3. Labbing public interactive demo v0.24.0. Labbing. https://demo.labbing.app/ (访问于 2026-12-10; tier 3: official site)

## 引用本页

Mimirwiki. "Labbing." 版本 425e4c30, 2026-12-10. https://mimirwiki.com/zh/wiki/labbing
---

Canonical page: [https://mimirwiki.com/zh/wiki/labbing](https://mimirwiki.com/zh/wiki/labbing)
