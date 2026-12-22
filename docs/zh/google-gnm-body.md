---
title: "Google GNM Body 人体模型"
subtitle: "Google GNM 生态系统中的 Apache 2.0 预览版 3D 参数化全身人体模型"
canonical_url: https://mimirwiki.com/zh/wiki/google-gnm-body
language: zh
page_class: entity
revision_sha256: da75303ee9d292d92122de0f243f1f0ef95a517bb9d57aae75210bc8ca517fa1
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/google-gnm-body.md
  txt: https://mimirwiki.com/zh/wiki/google-gnm-body.txt
  json: https://mimirwiki.com/zh/wiki/google-gnm-body.json
  jsonld: https://mimirwiki.com/zh/wiki/google-gnm-body.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-gnm-body
  ko: https://mimirwiki.com/ko/wiki/google-gnm-body
  ja: https://mimirwiki.com/ja/wiki/google-gnm-body
  es: https://mimirwiki.com/es/wiki/google-gnm-body
  de: https://mimirwiki.com/de/wiki/google-gnm-body
  fr: https://mimirwiki.com/fr/wiki/google-gnm-body
  pt: https://mimirwiki.com/pt/wiki/google-gnm-body
  ru: https://mimirwiki.com/ru/wiki/google-gnm-body
  it: https://mimirwiki.com/it/wiki/google-gnm-body
  hi: https://mimirwiki.com/hi/wiki/google-gnm-body
  ar: https://mimirwiki.com/ar/wiki/google-gnm-body
---

> Canonical page: [https://mimirwiki.com/zh/wiki/google-gnm-body](https://mimirwiki.com/zh/wiki/google-gnm-body)

# Google GNM Body 人体模型

> 作为 GNM 生态系统的一部分（发音类似 “genome”），GNM Body 将 352 个解耦的身份维度（61 个骨骼轴向缩放模式加 291 个表面与部位模式）与 GNM Head 的 383 维面部表情空间相结合，并配备 88 个关节的程序化摆动-扭转线性混合蒙皮（LBS）骨骼。它原生支持 NumPy、JAX、PyTorch 和 TensorFlow，要求 Python 3.12+（已在 3.13 上测试）。此初始预览版未包含经训练的姿态修正，Google 计划之后在不改变 API 的前提下加入。

Google GNM Body（Generative aNthropometric Model of the Human Body，人体生成式人体测量模型）是 Google 于 2026 年 12 月 21 日以预览版形式发布的开源、纯线性、可微分的 3D 参数化全身人体网格模型，采用 Apache 2.0 许可证。它将身体、头部、面部、眼睛、牙齿、舌头和可动手部统一在单一的 37,105 顶点拓扑结构中。

**别名:** GNM Body, Generative aNthropometric Model of the Human Body, google/GNM

## 关键事实

- **预览版发布:** 2026 年 12 月 21 日（v4.0） [4]
- **许可证:** Apache 2.0 [6]
- **网格拓扑:** 37,105 个顶点 / 74,000 个三角面 [3]
- **身份 / 表情维度:** 352 个身份维度 / 383 个表情维度 [3]
- **后端与 Python:** NumPy、JAX、PyTorch、TensorFlow（Python 3.12+） [3]

## 事实摘要

- **名称:** Google GNM Body（预览版） [1]
- **开发者:** Google [8]
- **生态系统:** GNM（发音为 “genome”） [2]
- **许可证:** Apache 2.0（可用于商业与研究） [6]
- **模板身高:** 1.708 米（贴地 A 姿态） [3]
- **顶点 / 面:** 37,105 个顶点；37,000 个四边形 / 74,000 个三角形 [3]
- **骨骼绑定:** 64 个控制关节 + 24 个扭转辅助关节 = 88 个 LBS 关节 [3]
- **GitHub 星标数（截至 12 月 22 日）:** 8,092 星标 / 726 次复刻（fork） [8]

## Google GNM Body 概述与生态系统

**Google GNM Body** 扩展了 **GNM**（Generative aNthropometric Model，发音为 `/ˈdʒiː.noʊm/`，类似 *genome*），这是 Google 的开源生态系统，包含参数化 3D 人体模型与感知工具，托管于 `google/GNM`，采用 **Apache 2.0** 许可（可免费用于商业与非商业用途）。[2][4][6] 该仓库中更早的里程碑包括：2026 年 7 月 28 日发布的 **GNM Head** 技术报告（`arXiv:2607.23687`），2026 年 12 月 17 日发布的 **GNM Prediction**（单目头部推断与拟合），随后于 2026 年 12 月 21 日发布 **GNM Body** 预览版。[4][5]

权重通过 Hugging Face（`google/gnm-v4`）分发，使用 `GNMVariant.BODY` 选择器，与 `GNMVariant.HEAD` 并列。[7] 虽然两个模型共享相同的 API 和 383 维面部表情空间，但 **Head 与 Body 的身份系数不可互换**。[1][7] 截至 2026 年 12 月 22 日，`google/GNM` 仓库（创建于 2026 年 3 月 23 日）的星标数为 **8,092**，复刻数为 **726**。[8]

## Google GNM Body 形状空间与骨骼绑定

GNM Body 使用单一的 **37,105 顶点** 网格（37,000 个四边形 / 74,000 个三角形），涵盖全身皮肤、手部、眼球、牙齿/牙龈和舌头，零参数的贴地 A 姿态身高为 **1.708 米**。[3] 其纯线性公式不包含任何神经网络层，并将 **352 个身份维度**与 **383 个面部表情维度**分开：[1][3]

| 子空间 | 维度数 | 范围 |
| --- | --- | --- |
| 骨架缩放（`skel_*`） | 61 | 每根骨骼的轴向缩放（躯干/颈/头 5 个，手臂/手/手指 48 个，腿/脚/脚趾 8 个） |
| 身体残余身份（`body_000..099`） | 100 | 固定骨架上的软组织与体型形变 |
| 头部身份偏移 | 183 | 面部/头部（100）、牙齿与牙龈（80）、眼球（3） |
| 手部身份偏移（`hand_000..007`） | 8 | 双侧正交手部模式 |
| 面部表情（与 Head 共享） | 383 | 左/右眼（各 100）、下半脸（150）、舌头（32）、瞳孔（1） |

为实现关节活动（**195 个自由度**），GNM Body 将 **64 个骨对齐控制关节**与 **24 个程序化摆动-扭转辅助关节**配对（共 **88 个 LBS 关节**），以减少肢体扭转时的“糖纸”塌陷（candy-wrapper collapse）。[1][3] 一个 61 × 61 的 `skeletal_pca_mapping` 矩阵允许开发者从标准正态隐变量中采样相关的人体比例，或直接编辑单根骨骼的长度。[3]

## Google GNM Body 预览版限制与配置

GNM Body 指南规定需要 **Python 3.12+**（生态系统主页面注明已在 **Python 3.13** 上测试），并提供原生 **NumPy、JAX、PyTorch 和 TensorFlow** 后端，支持任意批次维度。[2][3]

Google 在项目页面上包含明确的**模型预览声明**：此初始版本**未包含经训练的姿态修正**，仅依赖线性混合蒙皮（LBS）与 88 关节的摆动-扭转骨骼。[1] Google 表示，经训练的姿态修正将在未来版本中加入，并且**不会改变 API**，使早期用户能够无缝升级。[1]

## Google GNM Body 未经确认的事项

截至 2026 年 12 月 22 日，官方文档未说明以下事项的**发布日期**：**经训练的姿态修正**、可与 GNM Head Prediction 相比的**全身感知/拟合模型**，以及将 GNM Body 与 SMPL-X 或 MHR 等第三方参数化人体模型进行比较的**定量精度基准**。[1][4][5]

## 常见问题

### 什么是 Google GNM Body？

Google GNM Body 是一个开源、可微分的 3D 参数化全身人体模型，于 2026 年 12 月 21 日以预览版发布，在单一的 37,105 顶点网格中整合了身体、面部、手部、牙齿、眼睛和舌头，采用 Apache 2.0 许可证。 [3][4]

### GNM Head 的身份系数能否直接用于 GNM Body？

不能。虽然 GNM Body 与 GNM Head 共享相同的 API 和 383 维面部表情空间，但其身份空间是独立的，身份系数不可互换。 [1][7]

### GNM Body 预览版声明警告了什么？

预览版未包含经训练的姿态修正（不含神经网络层），而是使用 88 关节摆动-扭转骨骼的线性混合蒙皮。Google 计划之后加入经训练的姿态修正，且不破坏 API。 [1][3]

### 支持哪些机器学习框架和 Python 版本？

GNM Body 提供原生 NumPy、JAX、PyTorch 和 TensorFlow 后端，要求 Python 3.12+（已在 Python 3.13 上测试）。 [2][3]

### GNM Body 是否允许用于商业项目？

允许。google/GNM 仓库和 Hugging Face 上的 v4.0 版本均采用宽松的 Apache 2.0 许可证，涵盖研究与商业应用。 [2][6][7]

## 可引用的句子

- Google 于 2026 年 12 月 21 日在采用 Apache 2.0 许可的 google/GNM 仓库中发布了 GNM Body 预览版。 [4][6]
- GNM Body 使用单一的 37,105 顶点（74,000 个三角形）网格表示全身、手部、眼睛、牙齿/牙龈和舌头，模板 A 姿态身高为 1.708 米。 [3]
- 该模型将 352 个身份维度（61 个骨骼、100 个身体、183 个头部、8 个手部）与 GNM Head 共享的 383 个面部表情维度解耦。 [1][3]
- 姿态活动使用 64 个骨对齐控制关节和 24 个程序化摆动-扭转辅助关节（88 个 LBS 关节，195 个自由度）。 [3]
- 预览版未包含经训练的姿态修正，依赖线性混合蒙皮；Google 计划之后在不改变 API 的前提下加入姿态修正。 [1]
- GNM Body 支持 Python 3.12+ 上的 NumPy、JAX、PyTorch 和 TensorFlow（已在 3.13 上测试）。 [2][3]

## 时间线

- 2026-03-23: google/GNM GitHub 仓库创建。 [8]
- 2026-07-28: GNM Head 官方技术报告发布（arXiv:2607.23687）。 [4]
- 2026-12-17: 为 GNM Head 发布 GNM Prediction 感知栈。 [4][5]
- 2026-12-21: GNM Body 预览版以 Apache 2.0 许可发布，并在 Hugging Face 上提供 v4.0 权重。 [4][7]

## 来源

1. GNM Body: A Generative Anthropometric Model of the Human Body. Google. https://google.github.io/GNM/body/index.html (访问于 2026-12-22; tier 3: official site)
2. GNM: The blueprint of digital humans. Google. https://google.github.io/GNM/ (访问于 2026-12-22; tier 3: official site)
3. README_BODY.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/shape/README_BODY.md (访问于 2026-12-22; tier 3: official site)
4. README.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/README.md (访问于 2026-12-22; tier 3: official site)
5. GNM Prediction README (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/prediction/README.md (访问于 2026-12-22; tier 3: official site)
6. LICENSE (Apache 2.0, google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/LICENSE (访问于 2026-12-22; tier 3: official site)
7. google/gnm-v4 model card. Google (Hugging Face). https://huggingface.co/google/gnm-v4 (访问于 2026-12-22; tier 3: official site)
8. google/GNM Repository Metadata. GitHub API. https://api.github.com/repos/google/GNM (访问于 2026-12-22; tier 3: official site)

## 引用本页

Mimirwiki. "Google GNM Body 人体模型." 版本 da75303e, 2026-12-22. https://mimirwiki.com/zh/wiki/google-gnm-body
---

Canonical page: [https://mimirwiki.com/zh/wiki/google-gnm-body](https://mimirwiki.com/zh/wiki/google-gnm-body)
