---
title: "Niantic Spatial Vega"
subtitle: "用于3D场景重建、定位与理解的空间AI基础模型"
canonical_url: https://mimirwiki.com/zh/wiki/niantic-spatial-vega
language: zh
page_class: entity
revision_sha256: bb726b9ca01413037619dc66847d509ade83da523c4a7299a72f510e7e523ec8
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/niantic-spatial-vega.md
  txt: https://mimirwiki.com/zh/wiki/niantic-spatial-vega.txt
  json: https://mimirwiki.com/zh/wiki/niantic-spatial-vega.json
  jsonld: https://mimirwiki.com/zh/wiki/niantic-spatial-vega.jsonld
translations:
  en: https://mimirwiki.com/wiki/niantic-spatial-vega
  ko: https://mimirwiki.com/ko/wiki/niantic-spatial-vega
  ja: https://mimirwiki.com/ja/wiki/niantic-spatial-vega
  es: https://mimirwiki.com/es/wiki/niantic-spatial-vega
  de: https://mimirwiki.com/de/wiki/niantic-spatial-vega
  fr: https://mimirwiki.com/fr/wiki/niantic-spatial-vega
  pt: https://mimirwiki.com/pt/wiki/niantic-spatial-vega
  ru: https://mimirwiki.com/ru/wiki/niantic-spatial-vega
  it: https://mimirwiki.com/it/wiki/niantic-spatial-vega
  hi: https://mimirwiki.com/hi/wiki/niantic-spatial-vega
  ar: https://mimirwiki.com/ar/wiki/niantic-spatial-vega
---

> Canonical page: [https://mimirwiki.com/zh/wiki/niantic-spatial-vega](https://mimirwiki.com/zh/wiki/niantic-spatial-vega)

# Niantic Spatial Vega

> Vega于2026年12月8日发布，并于12月9日在日本同步宣布推出。该模型整合了三大核心模块：Vega for Reconstruction（从房间到城市尺度生成真实尺度的高斯泼溅与对齐3D网格）、Vega for Localization（即使在无GPS环境中也能实现基于视觉的定位）以及Vega for Understanding（面向对象级的3D语义推理与变化追踪）。目前Niantic Spatial通过早期访问与企业定制集成方式提供Vega，尚未开放公开自助API。

Niantic Spatial Vega是Niantic Spatial, Inc.于2026年12月8日推出的空间基础模型，基于真实世界视觉观测数据训练，用于重建真实尺度的3D场景、估计相机位置与朝向，并支持物理AI应用。

**别名:** Vega, Niantic Spatial Vega模型

## 关键事实

- **开发者:** Niantic Spatial, Inc. [1]
- **发布日期:** 2026年12月8日（日本发布：2026年12月9日） [1]
- **核心模块:** 重建（Reconstruction）、定位（Localization）与理解（Understanding） [1]
- **支持输入:** 智能手机、全景相机、LiDAR、无人机、卫星存档数据 [1]
- **获取方式:** 早期访问 / 企业定制集成 [3]

## 事实摘要

- **开发者:** Niantic Spatial, Inc. [1]
- **发布日期:** 2026年12月8日 [1]
- **模型类别:** 空间AI基础模型 [1]
- **输出内容:** 真实尺度泼溅模型、对齐网格、6DoF位姿 [1]
- **目标领域:** 机器人、物流、国防、物理AI [1]
- **访问状态:** 早期访问（公开API与定价尚未公布） [3]

## 概述与物理AI定位

Niantic Spatial Vega是Niantic Spatial, Inc.于2026年12月8日发布、并于2026年12月9日在日本宣布推出的空间基础模型 [1][4]。Niantic Spatial将Vega定位为基于真实世界空间数据训练的基础模型，旨在为物理AI、机器人、自主物流以及公共部门或国防行动建立几何真值基准 [1]。

在Niantic Spatial此前关于3D重建、视觉定位以及真实世界物体交互（于2026年11月10日发布）的研究基础上，Vega能够接收来自智能手机、360度全景相机、LiDAR、无人机和卫星的视觉及传感器采集数据 [1][5][6]。

## 场景重建、定位与3D理解

Niantic Spatial将Vega组织为三项相互关联的空间能力 [1][2]：

- **Vega for Reconstruction**：生成从单个房间到城市尺度的真实环境真实尺度泼溅（splat）及对齐3D网格 [1]。
- **Vega for Localization**：仅依靠视觉信息即可在重建场景中估计精确的相机位置和朝向，包括在无GPS信号的环境中 [1][2]。
- **Vega for Understanding**：识别物体、追踪随时间发生的变化，并回答锚定于物理空间3D坐标点的查询 [1]。

## 早期访问与集成范围

在发布初期，Niantic Spatial并未提供开放的自助API访问，而是引导有意向的企业和开发者通过其Vega产品门户申请早期访问和定制集成 [3]。其更广泛的生态系统还与Scaniverse相连，用于采集真实世界环境数据 [1]。

## 产品宣称与待证实的独立评估

截至2026年12月9日，公开材料主要来自Niantic Spatial的初步产品公告和技术博客说明 [1][2]。公开API的发布时间表、商业定价方案、独立第三方基准测试评估，以及在多样化环境下的各领域精度指标目前仍未得到证实 [1][3]。

## 常见问题

### Niantic Spatial Vega有什么功能？

Vega是一款空间基础模型，能够将真实世界环境重建为真实尺度的3D泼溅和网格，通过视觉（包括无GPS条件下）估计相机位置和朝向，并支持3D物体与变化理解。 [1][2]

### Vega支持哪些传感器输入？

Niantic Spatial列出的输入来源包括智能手机、360度相机、LiDAR、无人机、卫星以及现有客户存档数据。 [1]

### 开发者或企业如何获取Vega？

截至2026年12月9日，Vega通过Niantic Spatial网站提供的早期访问计划和企业定制集成开放，公开自助API的日期和定价尚未公布。 [3]

### 是否有独立基准测试验证了Vega的定位精度？

没有。目前的说明均来自Niantic Spatial于2026年12月发布的公告和研究博客，独立第三方的实地评估仍有待证实。 [1][2][5]

## 可引用的句子

- Niantic Spatial, Inc.于2026年12月8日发布Vega（12月9日发布日文新闻稿），将其定位为面向物理AI的真实世界空间基础模型。 [1][4]
- Vega包含三项核心能力：真实尺度3D重建（泼溅与对齐网格）、无GPS环境下的视觉定位，以及3D场景理解。 [1][2]
- Niantic Spatial表示，Vega可导入智能手机、360度相机、LiDAR、无人机和卫星采集的数据，初期通过早期访问和定制集成提供。 [1][3]
- 截至2026年12月9日，公开API时间表、定价以及独立第三方精度评估尚未披露。 [1][3]

## 时间线

- 2026-11-10: Niantic Spatial发布关于真实世界物体交互与空间仿真环境的技术成果。 [6]
- 2026-12-08: Niantic Spatial推出Vega，涵盖3D重建、视觉定位和空间理解模块。 [1][2][3]
- 2026-12-09: Niantic Spatial Japan通过PR TIMES发布关于Vega的日文新闻稿。 [4]

## 来源

1. Introducing Vega. Niantic Spatial, Inc.. 发布于 2026-12-08. https://www.nianticspatial.com/blog/vega (访问于 2026-12-09; tier 3: official site)
2. Vega for Localization. Niantic Spatial, Inc.. 发布于 2026-12-08. https://nianticspatial.com/blog/vega-localization (访问于 2026-12-09; tier 3: official site)
3. Vega Product Overview and Early Access. Niantic Spatial, Inc.. 发布于 2026-12-08. https://nianticspatial.com/vega (访问于 2026-12-09; tier 3: official site)
4. Niantic Spatial Japan Press Release on Vega. PR TIMES (Niantic Spatial Japan). 发布于 2026-12-09. https://prtimes.jp/main/html/rd/p/000000009.000161046.html/ (访问于 2026-12-09; tier 2: academic or news)
5. Niantic Spatial Research. Niantic Spatial, Inc.. 发布于 2026-12-09. https://www.nianticspatial.com/en/research (访问于 2026-12-09; tier 3: official site)
6. Introducing Object Interaction. Niantic Spatial, Inc.. 发布于 2026-11-10. https://www.nianticspatial.com/blog/introducing-object-interaction (访问于 2026-12-09; tier 3: official site)

## 引用本页

Mimirwiki. "Niantic Spatial Vega." 版本 bb726b9c, 2026-12-09. https://mimirwiki.com/zh/wiki/niantic-spatial-vega
---

Canonical page: [https://mimirwiki.com/zh/wiki/niantic-spatial-vega](https://mimirwiki.com/zh/wiki/niantic-spatial-vega)
