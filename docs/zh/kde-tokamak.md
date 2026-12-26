---
title: "Tokamak（KDE Plasma 视觉设计提案）"
subtitle: "由尼科洛·韦内兰迪（Niccolò Venerandi）提出的 KDE Plasma 及 KDE 应用个人视觉设计提案，并非 KDE 官方决议或路线图"
canonical_url: https://mimirwiki.com/zh/wiki/kde-tokamak
language: zh
page_class: entity
revision_sha256: cfc6e415979bafd5d0e5f1d43e58bdaac36bea8b8ce6f77f6f5e91d20da47dac
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/kde-tokamak.md
  txt: https://mimirwiki.com/zh/wiki/kde-tokamak.txt
  json: https://mimirwiki.com/zh/wiki/kde-tokamak.json
  jsonld: https://mimirwiki.com/zh/wiki/kde-tokamak.jsonld
translations:
  en: https://mimirwiki.com/wiki/kde-tokamak
  ko: https://mimirwiki.com/ko/wiki/kde-tokamak
  ja: https://mimirwiki.com/ja/wiki/kde-tokamak
  es: https://mimirwiki.com/es/wiki/kde-tokamak
  de: https://mimirwiki.com/de/wiki/kde-tokamak
  fr: https://mimirwiki.com/fr/wiki/kde-tokamak
  pt: https://mimirwiki.com/pt/wiki/kde-tokamak
  ru: https://mimirwiki.com/ru/wiki/kde-tokamak
  it: https://mimirwiki.com/it/wiki/kde-tokamak
  hi: https://mimirwiki.com/hi/wiki/kde-tokamak
  ar: https://mimirwiki.com/ar/wiki/kde-tokamak
---

> Canonical page: [https://mimirwiki.com/zh/wiki/kde-tokamak](https://mimirwiki.com/zh/wiki/kde-tokamak)

# Tokamak（KDE Plasma 视觉设计提案）

> Tokamak 由 KDE 开发者尼科洛·韦内兰迪（Niccolò Venerandi）于 2026 年 12 月 24 日作为面向社区征求反馈的个人提案发布，勾勒出一套围绕四种材质（Pastel、Frost、Glaze 和 Veil）、临界阻尼弹簧动效以及通过 Union 实现的 CSS 样式系统构建的统一视觉体系。此次发布包含一份设计规范、涵盖浅色与深色配色的 47 个应用窗口和 29 个 Plasma 界面视觉稿，以及一个 8.5 GB 的 KDE Linux 测试 ISO 镜像。Tokamak 尚未被 KDE 官方采纳，其修改后的代码分支也尚未提交至 KDE 上游项目。

Tokamak 是由 KDE 开发者兼视觉设计师尼科洛·韦内兰迪（Niccolò Venerandi）于 2026 年 12 月 24 日发布的 KDE Plasma 及 KDE 应用程序个人视觉设计提案。它并非 KDE 官方决议、已批准的路线图，也非已提交至上游的代码变更。

**别名:** KDE Tokamak, Tokamak 风格, Tokamak 设计系统

## 关键事实

- **作者:** 尼科洛·韦内兰迪（Niccolò Venerandi，KDE 开发者兼视觉设计师） [1]
- **状态:** 个人提案；非 KDE 官方决议或计划；代码分支尚未提交至上游 (截至 2026-12-26) [1]
- **发布日期:** 2026 年 12 月 24 日 [1]
- **视觉稿与测试镜像:** 47 个应用窗口、29 个 Plasma 界面（浅色/深色）、8.5 GB KDE Linux 测试 ISO [4]
- **核心材质:** Pastel、Frost、Glaze 和 Veil [1]
- **关键技术栈:** Union（CSS Qt 样式引擎）、KWin（focusveil）、Qt Wayland 补丁 [1]

## 事实摘要

- **类型:** 个人视觉设计提案（非 KDE 官方政策） [1]
- **作者:** 尼科洛·韦内兰迪（Niccolò Venerandi，亦署名 Niccolò Vé） [2]
- **目标环境:** KDE Plasma 与 KDE 应用程序 [1]
- **发布日期:** 2026 年 12 月 24 日 [1]
- **设计材质:** Pastel（含凹陷区 Wells）、Frost、Glaze、Veil [5]
- **动效模型:** 临界阻尼弹簧（25% 手势触发阈值） [1]
- **上游状态:** 未提交至 KDE 上游代码仓库 [2]
- **测试 ISO:** 基于 KDE Linux 的 Live 镜像（8.5 GB） [4]

## Tokamak 概述与个人提案状态

2026 年 12 月 24 日，KDE 开发者兼视觉设计师尼科洛·韦内兰迪（Niccolò Venerandi，亦署名 Niccolò Vé）发布了 Tokamak，这是一套涵盖 KDE Plasma 和 KDE 应用程序的全面视觉风格概念方案。[1][2] 韦内兰迪在发布公告中明确强调，Tokamak 仅代表他的个人提案与观点，并非 KDE 官方决议或正式路线图。[1]

除书面设计规范外，该提案还包含浅色与深色两种配色方案下的 **47 个应用程序窗口**与 **29 个 Plasma 界面**视觉设计稿，以及一个据报大小为 8.5 GB 的可引导 KDE Linux 测试 ISO 镜像。[1][4] 据 Phoronix 于 2026 年 12 月 24 日报道，包含 Tokamak 修改内容的代码分支尚未提交至 KDE 上游项目，该项目目前仍处于意见反馈与实验阶段。[2]

## 四种材质：Pastel、Frost、Glaze 与 Veil

Tokamak 使用四种明确定义的材质来构建桌面与应用程序表面，每种材质对应特定的界面职责。[1][5]

| 材质 | 界面职责 | 视觉表现 |
| --- | --- | --- |
| **Pastel** | 常驻、非交互表面（窗口内容区、侧边栏） | 实心且完全不透明以确保最高可读性，带有轻微的壁纸强调色着色；下凹的 **Wells**（凹陷区）将成组元素在层级上向内加深一层 [1][5] |
| **Frost** | 临时或叠加的界面外壳（弹出框、菜单、工具提示、对话框、面板、通知、OSD 屏幕显示） | 模糊半透明背景，配合饱和度、亮度和对比度调节，并叠加 90% 不透明度的色调，以确保在浅色或深色背景上均清晰易读 [1][5] |
| **Glaze** | 直接交互控件（按钮、列表项、菜单项、标签页、开关） | 利用 `border-image-proximity` 距离属性实现随指针位置变化的边缘高光；相邻按钮也会轻微映出附近的光效 [1] |
| **Veil** | 活动窗口、展开菜单或模态对话框背后的焦点分隔层 | 通过 KWin 的 `focusveil` 特效对周围内容进行模糊与降饱和处理，在边缘附近施加 2 px 模糊并在 200 px 范围内逐渐过渡衰减（`backdrop-filter: blur(2px) saturate(88%)`） [1][4] |

## 弹簧动效、手势与图标设计

Tokamak 用**临界阻尼弹簧**取代了线性缓动过渡，使动画平滑收束而不会出现过冲或回弹。[1][5] 当动画中途目标发生变化时（例如在启动器尚未完全打开时再次点击它），弹簧会基于当前位置和速度连续平滑地转向新目标。[1][5]

视图切换会将退场与进场视图移动 **72 px**，其中退场视图在运动的前三分之二阶段淡出。[5] 双轴运动默认在前 **60%** 的时长内以垂直轴为主导，并在反向运动时交换主导轴，使元素沿相同的弧线原路返回。[1][5] 触控板与触摸手势在滑动超过总行程的 **25%** 后确认触发，而快速轻扫（flick）则可在任意位置直接完成切换。[1][5] 科技媒体 Linux und Ich 的独立报道还指出，与 Breeze 主题相比，Tokamak 重新设计了文件图标并采用了更扁平的面板，但并未附带定制壁纸。[3]

## Union、KWin、Wayland 补丁与并存测试

韦内兰迪并未将 Tokamak 单纯实现为临时的主题特效，而是跨越三个核心层级构建了该系统。[1]

- **Union**：基于 CSS 的 Qt 样式引擎，通过读取 Web 风格的样式表来渲染 Qt Widgets 和 Qt Quick 界面，其中包括 Glaze 材质所使用的全新 `border-image-proximity` 属性。[1]
- **KWin**：引入了 `org_kde_plasma_surface_effects_v1` 协议，使单个窗口能够请求逐表面的模糊、饱和度、对比度和亮度调节以及平滑圆角，同时结合用于 Veil 背景的 `focusveil` 特效。[1]
- **Qt Wayland**：添加了修复菜单定位与组合框（combo box）问题的补丁；此前这些组件作为独立 Wayland 弹出窗口打开时会立即关闭，修复后 KWin 得以在 Qt Quick 菜单背后实现背景模糊。[1]

不想直接引导独立 KDE Linux ISO 镜像的用户，可以查看非官方社区脚本 `o-abuawad/tokamak-session`。该脚本会将 Tokamak 提取至 `/opt/tokamak` 作为独立会话运行，无需修改 `/usr` 目录或刷写 U 盘。[3][6] 其代码仓库声明，MIT 许可证仅涵盖安装脚本与文档，不包含 Tokamak 资源文件本身。[6] Linux und Ich 在搭载 Plasma 6.8.4 的 Arch Linux 上测试时指出，针对当前的 ISO 镜像，该脚本需要进行一处小幅修复才能避免 KWin 崩溃。[3]

## 采纳状态与未定计划

Tokamak 目前仍是一份供社区讨论的提案，并非经批准的 KDE Breeze 主题继任者。[1][2][4] 由于修改后的代码分支尚未提交至上游，目前没有任何已确认的发布版本号、采纳时间表，也无法保证 `focusveil`、`org_kde_plasma_surface_effects_v1` 或 CSS 驱动的样式规则等独立组件会按现有形态进入 KDE Plasma。[2]

KDE 社区对该设计在视觉取舍、硬件模糊性能开销以及第三方应用程序兼容性方面的反响，仍有待 2027 年的进一步反馈与讨论。[2]

## 常见问题

### Tokamak 是 KDE Plasma 官方的重新设计或路线图吗？

不是。Tokamak 是由 KDE 开发者尼科洛·韦内兰迪（Niccolò Venerandi）发布供社区讨论的个人视觉设计提案，并非 KDE 官方决议、计划或经批准的 Breeze 主题替代方案。 [1][2][3]

### Tokamak 的代码变更是否已合并到 KDE 中？

没有。截至 2026 年 12 月 24 日，修改后的 Tokamak 代码分支甚至尚未提交至 KDE 上游项目，也没有已确认的采纳时间表。 [2]

### Tokamak 中的四种材质分别是什么？

分别是 Pastel（用于常驻内容和侧边栏的不透明表面）、Frost（用于菜单、对话框和面板的叠加 90% 不透明色调的模糊半透明外壳）、Glaze（随指针位置边缘受光的交互元素）以及 Veil（使活动窗口或展开菜单背后的内容模糊并降低饱和度的 KWin focusveil 特效）。 [1][4][5]

### Tokamak 的动画和手势表现如何？

Tokamak 采用不会回弹或过冲的临界阻尼弹簧，且可在运动中途平滑转向；视图切换位移为 72 px，手势在行程超过 25% 后确认触发，快速轻扫则可在任意距离直接完成切换。 [1][5]

### 用户如何在不替换操作系统的情况下体验 Tokamak？

用户可以引导 8.5 GB 的 KDE Linux Live 测试 ISO 镜像，或使用采用 MIT 许可证的非官方脚本 tokamak-session 将其安装到 /opt/tokamak 目录中与现有 Plasma 环境并存运行；不过 Linux und Ich 指出，针对当前 ISO 镜像需对该脚本做一处小幅修复以防止 KWin 崩溃。 [3][4][6]

## 可引用的句子

- Tokamak 是尼科洛·韦内兰迪（Niccolò Venerandi）针对 KDE Plasma 与 KDE 应用提出的个人视觉设计提案，并非 KDE 官方决议或路线图。 [1][3][4]
- 2026 年 12 月 24 日发布的内容包含浅色与深色模式下的 47 个应用窗口和 29 个 Plasma 界面视觉稿，以及一个 8.5 GB 的 KDE Linux 测试 ISO 镜像。 [1][4]
- Tokamak 定义了四种界面材质：Pastel（带有轻微壁纸色调与下凹 Wells 区域的不透明表面）、Frost（叠加 90% 不透明色调的模糊半透明表面）、Glaze（随指针受光的交互控件）以及 Veil（focusveil 背景模糊与降饱和效果）。 [1][4][5]
- 技术实现涵盖面向 Qt Widgets 与 Qt Quick 的 Union CSS 样式引擎、KWin 协议（org_kde_plasma_surface_effects_v1 与 focusveil）以及 Qt Wayland 弹出窗口补丁。 [1]
- 截至 2026 年 12 月 24 日，Tokamak 代码分支尚未提交至 KDE 上游项目。 [2]

## 时间线

- 2026-12-24: 尼科洛·韦内兰迪（Niccolò Venerandi）发布 Tokamak 个人设计提案、规范文档、47 个应用与 29 个 Plasma 界面视觉稿，以及 KDE Linux 测试 ISO 镜像。 [1][2][4][5]
- 2026-12-24: Phoronix 对 Tokamak 进行了报道，并指出其修改后的代码分支尚未提交至 KDE 上游项目。 [2]
- 2026-12-25: Linux und Ich 与 OpenNET 报道了该提案，其中包括通过非官方 tokamak-session 并存安装脚本进行的实测。 [3][4][6]

## 来源

1. A proposal for a new KDE design system. The Libre News. 发布于 2026-12-24. https://thelibre.news/a-proposal-for-a-new-kde-styling-system/ (访问于 2026-12-26; tier 2: academic or news)
2. New "Tokamak" Visual Style Shown For KDE Plasma. Phoronix. 发布于 2026-12-24. https://www.phoronix.com/news/KDE-Tokamak-Design-Style (访问于 2026-12-26; tier 2: academic or news)
3. KDE Tokamak: Try the New Plasma Design Without Reinstalling. Linux und Ich. 发布于 2026-12-25. https://linuxundich.de/en/kde-tokamak-plasma-design-try/ (访问于 2026-12-26; tier 2: academic or news)
4. Для KDE Plasma предложен визуальный стиль Tokamak. OpenNET. 发布于 2026-12-25. https://opennet.ru/opennews/art.shtml?num=67011 (访问于 2026-12-26; tier 2: academic or news)
5. Tokamak design specification. nicco.love. https://nicco.love/tokamak/design/ (访问于 2026-12-26; tier 3: official site)
6. o-abuawad/tokamak-session. GitHub. https://github.com/o-abuawad/tokamak-session (访问于 2026-12-26; tier 3: official site)

## 引用本页

Mimirwiki. "Tokamak（KDE Plasma 视觉设计提案）." 版本 cfc6e415, 2026-12-26. https://mimirwiki.com/zh/wiki/kde-tokamak
---

Canonical page: [https://mimirwiki.com/zh/wiki/kde-tokamak](https://mimirwiki.com/zh/wiki/kde-tokamak)
