---
title: "Dither（编程语言）"
subtitle: "一种可在 CPU 和 GPU 上运行的绘图与声音语言"
canonical_url: https://mimirwiki.com/zh/wiki/dither-lang
language: zh
page_class: entity
revision_sha256: 04257142462856a241b893a4cc5c45d9e8d565d252384188fe039c45c7ee75d5
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/dither-lang.md
  txt: https://mimirwiki.com/zh/wiki/dither-lang.txt
  json: https://mimirwiki.com/zh/wiki/dither-lang.json
  jsonld: https://mimirwiki.com/zh/wiki/dither-lang.jsonld
translations:
  en: https://mimirwiki.com/wiki/dither-lang
  ko: https://mimirwiki.com/ko/wiki/dither-lang
  ja: https://mimirwiki.com/ja/wiki/dither-lang
  es: https://mimirwiki.com/es/wiki/dither-lang
  de: https://mimirwiki.com/de/wiki/dither-lang
  fr: https://mimirwiki.com/fr/wiki/dither-lang
  pt: https://mimirwiki.com/pt/wiki/dither-lang
  ru: https://mimirwiki.com/ru/wiki/dither-lang
  it: https://mimirwiki.com/it/wiki/dither-lang
  hi: https://mimirwiki.com/hi/wiki/dither-lang
  ar: https://mimirwiki.com/ar/wiki/dither-lang
---

> Canonical page: [https://mimirwiki.com/zh/wiki/dither-lang](https://mimirwiki.com/zh/wiki/dither-lang)

# Dither（编程语言）

> Dither 是由麻省理工学院媒体实验室（MIT Media Lab）的 Lingdong Huang 创建的编程语言，用于编写可在 CPU 和 GPU 上运行的图形与声音程序。程序员可以直接以解释模式运行同一份代码，也可以在完成后将其转换为 C 或 JavaScript。Dither 可将代码直接编译为着色器（在显卡上运行的小型程序），并支持 Windows、macOS、Linux 和网页浏览器。任何人都无需安装，即可在在线浏览器编辑器中测试 Dither；开发者表示 Dither 仍处于积极开发阶段，部分组件尚未完善。

Dither 是一种专为创意编程（即编写绘制图像与生成声音的程序）而设计的编程语言。麻省理工学院媒体实验室（MIT Media Lab）Future Sketches 小组的 Lingdong Huang 自 2025 年起持续开发 Dither。程序员无需编译即可直接运行 Dither 代码，也可将其转换为 C、JavaScript 或显卡着色器。

**别名:** dither-lang, Dither 语言, LingDong Dither

## 关键事实

- **创建者:** Lingdong Huang（MIT Media Lab，Future Sketches 小组） [7]
- **首个二进制发行版:** v0.0.1（2025 年 8 月 11 日） [3]
- **最新发行版:** v0.0.4（2026 年 10 月 5 日） (截至 2026-12-30) [3]
- **支持平台:** Windows、macOS、Linux 和网页浏览器 [2]
- **执行目标:** Dither 虚拟机、C、JavaScript/HTML 和 GPU 着色器 [2]
- **开发状态:** 积极开发中；部分组件尚未完全正常运行 (截至 2026-12-30) [2]

## 事实摘要

- **名称:** Dither (dither-lang) [2]
- **开发者:** Lingdong Huang [1]
- **研究小组:** 麻省理工学院媒体实验室（MIT Media Lab）Future Sketches 小组 [7]
- **用途:** 面向视觉图形与声音的创意编程 [1]
- **首个二进制发行版:** v0.0.1（2025 年 8 月 11 日） [3]
- **最新发行版:** v0.0.4（2026 年 10 月 5 日） (截至 2026-12-30) [3]
- **文件扩展名:** .dh [2]
- **执行模式:** 解释执行（Dither VM）与编译执行（C、JavaScript） [2]
- **GPU 支持:** 将 Dither 代码直接编译为着色器 [2]
- **平台:** Windows、macOS、Linux 和网页浏览器 [2]
- **浏览器工具:** 在线文本编辑器和积木式编辑器 [1]
- **代码仓库许可证:** GitHub 上未列出许可证 (截至 2026-12-30) [2]

## Dither 是什么

Dither 是一种专为创意编程（即用代码构建视觉艺术、交互式图形与声音）而创建的编程语言。[1][2] Lingdong Huang 在麻省理工学院媒体实验室（MIT Media Lab）Future Sketches 小组攻读硕士一年级期间开发了 Dither。[1][7] Huang 于 2019 年在卡内基梅隆大学（Carnegie Mellon University）获得计算机科学与艺术学士学位。[7]

Future Sketches 小组将软件作为艺术与设计的材料进行研究，并构建创意编程工具。[8] 根据 Dither 网站介绍，程序员无需构建步骤即可立即运行 Dither 代码，也可将完成的代码转换为 C 或 JavaScript。[1][2] 程序员还可以用同一种语言编写着色器，即在显卡（GPU）上运行的小型程序。[1][2]

Dither 官方网站称，其语法对于具有类 C 语言背景的人来说十分熟悉。[1] 该网站以单行输出示例 `io.println("hello world from dither!")` 来介绍 Dither。[1]

## Dither 的特性

Dither 的文档列出了其创建者所做的五项核心语言设计选择。[1][2]

- **解释或编译任选：** 程序员可在编辑时以解释模式直接运行代码，完成后再将其转换为 C 或 JavaScript。[2]
- **类型推断：** Dither 会自动检测每个变量的数据类型，因此程序员无需为每个变量编写类型标签。[1][2]
- **内置向量与矩阵运算：** 向量和矩阵（用于表示 2D 与 3D 位置的数字网格）的运算已内置于语法中。[1][2]
- **像素与声音库：** 标准库专注于在屏幕上绘制像素以及向扬声器发送音频。[1][2]
- **浏览器编辑器：** 官方网站提供在线代码编辑器以及支持拖拽和拼接积木的 Scratch 风格编辑器。[1]

在底层实现上，Dither 首先将源代码转换为更底层的中间表示（intermediate representation）。[2] 随后，Dither 会将该中间代码转换为 C 或 JavaScript，或者直接在 Dither 虚拟机（逐步执行代码的程序）内部运行。[2]

## 如何运行 Dither

用户无需安装软件，打开 Dither 官方网站上的在线代码编辑器或积木编辑器即可试用 Dither。[1][2] 对于本地使用，创建者分发了适用于 macOS、Windows 和 Linux 的命令行工具，以及名为 `DitherIDE` 的 macOS 桌面应用程序。[3]

下表列出了 Dither 代码仓库中记录的四个主要命令行选项。[2]

| 命令 | 功能说明 |
| --- | --- |
| `dither -x file.dh` | 在 Dither 虚拟机上以解释模式直接运行 |
| `dither -xvt c file.dh` | 转换为 C 并运行（需要 GCC、Clang 或 MSVC 等 C 编译器） |
| `dither -xvt html file.dh` | 转换为 JavaScript 并启动本地服务器以在网页浏览器中运行 |
| `dither -i` | 打开交互式命令行环境（shell），支持逐行输入代码 |

根据代码仓库的开发指南，从源代码构建 Dither 需要 C/C++ 编译器（GCC、Clang 或 MSVC）以及 Node.js 18 或更高版本。[4] 从源代码运行本地图形应用程序还需要编译平台窗口后端，例如 macOS 上的 Cocoa 或 Linux 上的 X11/GLX。[4]

## Dither 中的图形与声音

Dither 将图形和音频等硬件功能映射到各操作系统的原生编程接口，同时保持统一的 Dither 接口。[2] 官方网站演示了四个主要的创意模块：2D 绘图（`std/drw`）、直接音频输出（`std/snd`）、GPU 加速的 3D 渲染（`std/rdr`）以及 GPU 片段着色器（`std/frag`）。[1] 网站指出，其 2D 绘图模块使用了类似于另一款视觉编程工具 Processing 的命令。[1]

Dither 代码仓库的 `examples` 文件夹中包含示例 `.dh` 文件，涵盖交互式绘图（`mousepaint.dh`）、声音（`piano.dh`）、光照（`light2d.dh`）和抖动算法（`odither.dh`）。[5] 创建者 Lingdong Huang 还在 GitHub 上维护了一个名为 `dither-sketches` 的独立仓库，其中包含用 Dither 编写的 3D 场景、游戏和生成式景观。[2][6]

## Dither 的开发状态与发行历史

Lingdong Huang 在 Dither 的 README 顶部声明，该语言目前处于积极开发阶段，部分组件尚未完全正常运行。[2] GitHub 发行版页面记录了 2025 年 8 月至 2026 年 10 月之间的四个二进制发行版。[3]

- **v0.0.1（2025 年 8 月 11 日）：** 面向 macOS、Windows 和 Linux 的首个实验性命令行发行版。[3]
- **v0.0.2（2025 年 11 月 13 日）：** 新增 `-i` 交互式命令行环境，重命名标准库，并扩展了宏功能。[3]
- **v0.0.3（2026 年 4 月 3 日）：** 推出实验性的 8 MB macOS 桌面 IDE 与命令行捆绑包。[3]
- **v0.0.4（2026 年 10 月 5 日）：** 截至 2026 年 12 月 30 日的最新二进制发行版，提供适用于 macOS、Windows 和 Linux 的 CLI 工具以及适用于 macOS 的 `DitherIDE`。[3]

截至 2026 年 12 月 30 日，Dither 的 GitHub 代码仓库尚未列出软件许可证。[2]

## 常见问题

### Dither 是什么？

Dither 是一种专为创意编程而构建的编程语言，允许用户编写绘制图像和生成声音的程序。它支持以解释模式直接运行代码、编译为 C 或 JavaScript，以及将代码编译为 GPU 着色器。 [1][2]

### 谁开发了 Dither？

Lingdong Huang 在麻省理工学院媒体实验室（MIT Media Lab）Future Sketches 小组攻读硕士一年级期间创建了 Dither。Huang 于 2019 年毕业于卡内基梅隆大学（Carnegie Mellon University），获计算机科学与艺术学位。 [1][7][8]

### 如何在不安装的情况下试用 Dither？

任何人都可以通过 Dither 官方网站上的在线编辑器（Online Editor）或 Scratch 风格的积木编辑器（Blocks Editor）在网页浏览器中试用 Dither。用户无需下载文件，即可直接在页面上编辑和运行示例程序。 [1][2]

### Dither 可以在 GPU 上运行吗？

可以，Dither 会将用 Dither 编写的代码直接编译为着色器，即在显卡（GPU）上运行的小型程序。官方网站还展示了 GPU 加速的 3D 渲染以及片段着色器。 [1][2]

### Dither 支持哪些系统？

Dither 及其标准库可在 Windows、macOS、Linux 和网页浏览器上运行。2026 年 10 月 5 日发布的 v0.0.4 版本提供了适用于 Windows、macOS 和 Linux 的命令行二进制文件，以及适用于 macOS 的 DitherIDE 桌面应用程序。 [2][3]

### Dither 已经开发完成了吗？

还没有，开发者在 Dither 的 GitHub 页面上声明，Dither 正处于积极开发阶段，仍有部分组件无法完全正常运行。截至 2026 年 12 月 30 日，最新版本是 2026 年 10 月 5 日发布的 v0.0.4。 [2][3]

## 可引用的句子

- Dither 是由麻省理工学院媒体实验室（MIT Media Lab）Future Sketches 小组的 Lingdong Huang 开发的创意编程语言。 [1][7]
- Dither 将源代码转换为中间形式，既可以直接在 Dither 虚拟机上运行，也可以编译为 C 或 JavaScript。 [2]
- Dither 可将 Dither 代码直接编译为显卡着色器，并连同其标准库在 Windows、macOS、Linux 和网页浏览器上运行。 [1][2]
- Dither 包含自动类型推断、内置向量和矩阵运算、像素与音频库，以及基于浏览器的文本编辑器和积木编辑器。 [1][2]
- Dither 首个二进制发行版 v0.0.1 发布于 2025 年 8 月 11 日，最新发行版 v0.0.4 发布于 2026 年 10 月 5 日。 [3]
- 从源代码构建 Dither 需要 C/C++ 编译器（GCC、Clang 或 MSVC）以及 Node.js v18 或更新版本。 [4]
- Dither 开发者声明该语言处于积极开发阶段且存在未完成的组件；截至 2026 年 12 月 30 日，其 GitHub 仓库未列出许可证。 [2]

## 时间线

- 2025-08-11: Lingdong Huang 发布 v0.0.1，这是 Dither 的首个实验性命令行二进制发行版。 [3]
- 2025-11-13: Dither v0.0.2 新增 -i 交互式命令行环境以及更新后的标准库。 [3]
- 2026-04-03: Dither v0.0.3 推出实验性的 macOS 桌面 IDE 与 CLI 捆绑包。 [3]
- 2026-10-05: Dither v0.0.4 提供适用于 macOS、Windows 和 Linux 的命令行二进制文件以及适用于 macOS 的 DitherIDE。 [3]

## 来源

1. Dither: a programming language for creative coding. Lingdong Huang. https://dither-lang.netlify.app/ (访问于 2026-12-30; tier 3: official site)
2. LingDong-/dither-lang: A New Language for Creative Coding. GitHub. 发布于 2026-12-29. https://github.com/LingDong-/dither-lang (访问于 2026-12-30; tier 3: official site)
3. Releases · LingDong-/dither-lang. GitHub. 发布于 2026-10-05. https://github.com/LingDong-/dither-lang/releases (访问于 2026-12-30; tier 3: official site)
4. dither-lang/DEVELOPMENT.md. GitHub. https://github.com/LingDong-/dither-lang/blob/main/DEVELOPMENT.md (访问于 2026-12-30; tier 3: official site)
5. dither-lang/examples. GitHub. https://github.com/LingDong-/dither-lang/tree/main/examples (访问于 2026-12-30; tier 3: official site)
6. LingDong-/dither-sketches: Sketches in the Dither Programming Language. GitHub. https://github.com/LingDong-/dither-sketches (访问于 2026-12-30; tier 3: official site)
7. Overview, Lingdong Huang. MIT Media Lab. https://www.media.mit.edu/people/lingdong/overview/ (访问于 2026-12-30; tier 2: academic or news)
8. Overview, Future Sketches. MIT Media Lab. https://www.media.mit.edu/groups/future-sketches/overview/ (访问于 2026-12-30; tier 2: academic or news)

## 引用本页

Mimirwiki. "Dither（编程语言）." 版本 04257142, 2026-12-30. https://mimirwiki.com/zh/wiki/dither-lang
---

Canonical page: [https://mimirwiki.com/zh/wiki/dither-lang](https://mimirwiki.com/zh/wiki/dither-lang)
