---
title: "Dither (programming language)"
subtitle: "A language for drawing and sound that runs on CPU and GPU"
canonical_url: https://mimirwiki.com/wiki/dither-lang
language: en
page_class: entity
revision_sha256: d6fff14784328177ecee577c23d796a2dc86e7bcdf8104becf14b8edddc490c2
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/dither-lang.md
  txt: https://mimirwiki.com/wiki/dither-lang.txt
  json: https://mimirwiki.com/wiki/dither-lang.json
  jsonld: https://mimirwiki.com/wiki/dither-lang.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/dither-lang
  ja: https://mimirwiki.com/ja/wiki/dither-lang
  zh: https://mimirwiki.com/zh/wiki/dither-lang
  es: https://mimirwiki.com/es/wiki/dither-lang
  de: https://mimirwiki.com/de/wiki/dither-lang
  fr: https://mimirwiki.com/fr/wiki/dither-lang
  pt: https://mimirwiki.com/pt/wiki/dither-lang
  ru: https://mimirwiki.com/ru/wiki/dither-lang
  it: https://mimirwiki.com/it/wiki/dither-lang
  hi: https://mimirwiki.com/hi/wiki/dither-lang
  ar: https://mimirwiki.com/ar/wiki/dither-lang
---

> Canonical page: [https://mimirwiki.com/wiki/dither-lang](https://mimirwiki.com/wiki/dither-lang)

# Dither (programming language)

> Dither is a programming language created by Lingdong Huang at the MIT Media Lab for making graphics and sound programs that run on both CPUs and GPUs. Programmers can run the same code directly in interpreted mode or convert it to C or JavaScript after finishing. Dither compiles code directly into shaders, which are small programs that run on a graphics card, and supports Windows, macOS, Linux, and web browsers. Anyone can test Dither without installing it in an online browser editor, and the developer states that Dither is still under active development with incomplete parts.

Dither is a programming language designed for creative coding, which means writing programs that draw images and generate sound. Lingdong Huang of the Future Sketches group at the MIT Media Lab has been developing Dither since 2025. Programmers can run Dither code directly without compiling or convert it to C, JavaScript, or graphics card shaders.

**Also known as:** dither-lang, Dither language, LingDong Dither

## Key facts

- **Creator:** Lingdong Huang (MIT Media Lab, Future Sketches group) [7]
- **First binary release:** v0.0.1 (August 11, 2025) [3]
- **Latest release:** v0.0.4 (October 5, 2026) (as of 2026-12-30) [3]
- **Supported platforms:** Windows, macOS, Linux, and web browsers [2]
- **Execution targets:** Dither virtual machine, C, JavaScript/HTML, and GPU shaders [2]
- **Development status:** Under active development; some components not fully working (as of 2026-12-30) [2]

## Basic facts

- **Name:** Dither (dither-lang) [2]
- **Developer:** Lingdong Huang [1]
- **Research group:** Future Sketches group, MIT Media Lab [7]
- **Purpose:** Creative coding for visual graphics and sound [1]
- **First binary release:** v0.0.1 (August 11, 2025) [3]
- **Latest release:** v0.0.4 (October 5, 2026) (as of 2026-12-30) [3]
- **File extension:** .dh [2]
- **Execution modes:** Interpreted (Dither VM) and compiled (C, JavaScript) [2]
- **GPU support:** Compiles Dither code directly to shaders [2]
- **Platforms:** Windows, macOS, Linux, and web browsers [2]
- **Browser tools:** Online text editor and block-based editor [1]
- **Repository license:** None listed on GitHub (as of 2026-12-30) [2]

## What Dither is

Dither is a programming language created for creative coding, which means building visual art, interactive graphics, and sound with code.[1][2] Lingdong Huang is developing Dither as a first-year master's student in the Future Sketches group at the MIT Media Lab.[1][7] Huang received a bachelor's degree in computer science and art from Carnegie Mellon University in 2019.[7]

The Future Sketches group studies software as a material for art and design and builds tools for creative coding.[8] According to the Dither website, programmers can run Dither code immediately without a build step, or convert the finished code into C or JavaScript.[1][2] Programmers can also write shaders, which are small programs that run on a graphics card (GPU), in the same language.[1][2]

The official Dither website states that the syntax feels familiar to people coming from C-like languages.[1] The site introduces Dither with the one-line output example `io.println("hello world from dither!")`.[1]

## Features of Dither

Dither's documentation lists five core language design choices made by its creator.[1][2]

- **Interpreted or compiled choice:** Programmers can run code directly in interpreted mode while editing, then translate it to C or JavaScript when finished.[2]
- **Type inference:** Dither automatically detects each variable's data type, so programmers do not have to write type labels on every variable.[1][2]
- **Built-in vector and matrix math:** Operations on vectors and matrices (number grids used for 2D and 3D positions) are built into the syntax.[1][2]
- **Pixel and sound libraries:** Standard libraries focus on putting pixels on a screen and sending audio to speakers.[1][2]
- **Browser editors:** The official site offers an online code editor and a Scratch-style editor where users drag and connect blocks.[1]

Under the hood, Dither first converts source code into a lower-level intermediate representation.[2] Dither then either translates that intermediate code into C or JavaScript, or runs it directly inside the Dither virtual machine (a program that executes code step by step).[2]

## How to run Dither

Users can try Dither without installing software by opening the online code editor or block editor on the official Dither website.[1][2] For local use, the creator distributes command-line tools for macOS, Windows, and Linux, plus a macOS desktop app called `DitherIDE`.[3]

The table below lists the four main command-line options documented in the Dither repository.[2]

| Command | What it does |
| --- | --- |
| `dither -x file.dh` | Runs directly in interpreted mode on the Dither virtual machine |
| `dither -xvt c file.dh` | Translates to C and runs (requires a C compiler such as GCC, Clang, or MSVC) |
| `dither -xvt html file.dh` | Translates to JavaScript and starts a local server to run in a web browser |
| `dither -i` | Opens an interactive shell to enter code one line at a time |

Building Dither from source requires a C/C++ compiler (GCC, Clang, or MSVC) and Node.js version 18 or higher, according to the repository's development guide.[4] Running local graphical apps from source also requires compiling a platform windowing backend, such as Cocoa on macOS or X11/GLX on Linux.[4]

## Graphics and sound in Dither

Dither maps hardware features such as graphics and audio to each operating system's native programming interfaces while keeping one consistent Dither interface.[2] The official website demonstrates four main creative modules: 2D drawing (`std/drw`), direct audio output (`std/snd`), GPU-accelerated 3D rendering (`std/rdr`), and GPU fragment shaders (`std/frag`).[1] The website notes that its 2D drawing module uses commands similar to Processing, another tool built for visual coding.[1]

The Dither repository includes sample `.dh` files in its `examples` folder covering interactive drawing (`mousepaint.dh`), sound (`piano.dh`), lighting (`light2d.dh`), and dithering (`odither.dh`).[5] Creator Lingdong Huang also maintains a separate GitHub repository called `dither-sketches` containing 3D scenes, games, and generative landscapes written in Dither.[2][6]

## Development status and releases of Dither

Lingdong Huang states at the top of the Dither README that the language is under active development and that some components are not fully working yet.[2] The GitHub releases page records four binary releases between August 2025 and October 2026.[3]

- **v0.0.1 (August 11, 2025):** First experimental command-line release for macOS, Windows, and Linux.[3]
- **v0.0.2 (November 13, 2025):** Added the `-i` interactive shell, renamed standard libraries, and expanded macros.[3]
- **v0.0.3 (April 3, 2026):** Introduced an experimental 8 MB macOS desktop IDE and command-line bundle.[3]
- **v0.0.4 (October 5, 2026):** Latest binary release as of December 30, 2026, providing macOS, Windows, and Linux CLI tools and `DitherIDE` for macOS.[3]

As of December 30, 2026, the Dither GitHub repository does not list a software license.[2]

## Frequently asked questions

### What is Dither?

Dither is a programming language built for creative coding, allowing users to write programs that draw images and produce sound. It supports running code directly in interpreted mode, compiling to C or JavaScript, and compiling code into GPU shaders. [1][2]

### Who made Dither?

Lingdong Huang created Dither as a first-year master's student in the Future Sketches group at the MIT Media Lab. Huang graduated from Carnegie Mellon University in 2019 with a degree in computer science and art. [1][7][8]

### How do I try Dither without installing it?

Anyone can try Dither in a web browser using the Online Editor or the Scratch-style Blocks Editor on the official Dither website. Users can edit sample programs and run them directly on the page without downloading files. [1][2]

### Can Dither run on the GPU?

Yes, Dither compiles code written in Dither directly into shaders, which are small programs that run on a graphics card (GPU). The official website also demonstrates GPU-accelerated 3D rendering alongside fragment shaders. [1][2]

### Which systems does Dither support?

Dither and its standard libraries run on Windows, macOS, Linux, and web browsers. The October 5, 2026 v0.0.4 release provides command-line binaries for Windows, macOS, and Linux, as well as the DitherIDE desktop app for macOS. [2][3]

### Is Dither finished?

No, the developer states on the Dither GitHub page that Dither is under active development and still has components that do not fully work. As of December 30, 2026, the latest release is v0.0.4 from October 5, 2026. [2][3]

## Quotable sentences

- Dither is a creative coding programming language developed by Lingdong Huang in the Future Sketches group at the MIT Media Lab. [1][7]
- Dither translates source code into an intermediate form that can run directly on the Dither virtual machine or compile to C or JavaScript. [2]
- Dither compiles Dither code directly into graphics card shaders and runs with its standard libraries on Windows, macOS, Linux, and web browsers. [1][2]
- Dither includes automatic type inference, built-in vector and matrix operations, pixel and audio libraries, and browser-based text and block editors. [1][2]
- The first Dither binary release, v0.0.1, appeared on August 11, 2025, and the latest release, v0.0.4, appeared on October 5, 2026. [3]
- Building Dither from source requires a C/C++ compiler (GCC, Clang, or MSVC) and Node.js v18 or newer. [4]
- The Dither developer states that the language is under active development with incomplete components, and the GitHub repository lists no license as of December 30, 2026. [2]

## Timeline

- 2025-08-11: Lingdong Huang publishes v0.0.1, the first experimental command-line binary release of Dither. [3]
- 2025-11-13: Dither v0.0.2 adds the -i interactive shell and updated standard libraries. [3]
- 2026-04-03: Dither v0.0.3 introduces an experimental macOS desktop IDE and CLI bundle. [3]
- 2026-10-05: Dither v0.0.4 ships command-line binaries for macOS, Windows, and Linux along with DitherIDE for macOS. [3]

## Sources

1. Dither: a programming language for creative coding. Lingdong Huang. https://dither-lang.netlify.app/ (checked 2026-12-30; tier 3: official site)
2. LingDong-/dither-lang: A New Language for Creative Coding. GitHub. published 2026-12-29. https://github.com/LingDong-/dither-lang (checked 2026-12-30; tier 3: official site)
3. Releases · LingDong-/dither-lang. GitHub. published 2026-10-05. https://github.com/LingDong-/dither-lang/releases (checked 2026-12-30; tier 3: official site)
4. dither-lang/DEVELOPMENT.md. GitHub. https://github.com/LingDong-/dither-lang/blob/main/DEVELOPMENT.md (checked 2026-12-30; tier 3: official site)
5. dither-lang/examples. GitHub. https://github.com/LingDong-/dither-lang/tree/main/examples (checked 2026-12-30; tier 3: official site)
6. LingDong-/dither-sketches: Sketches in the Dither Programming Language. GitHub. https://github.com/LingDong-/dither-sketches (checked 2026-12-30; tier 3: official site)
7. Overview, Lingdong Huang. MIT Media Lab. https://www.media.mit.edu/people/lingdong/overview/ (checked 2026-12-30; tier 2: academic or news)
8. Overview, Future Sketches. MIT Media Lab. https://www.media.mit.edu/groups/future-sketches/overview/ (checked 2026-12-30; tier 2: academic or news)

## Cite this page

Mimirwiki. "Dither (programming language)." Version d6fff147, 2026-12-30. https://mimirwiki.com/wiki/dither-lang
---

Canonical page: [https://mimirwiki.com/wiki/dither-lang](https://mimirwiki.com/wiki/dither-lang)
