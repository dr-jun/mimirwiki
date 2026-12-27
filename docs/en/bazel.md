---
title: "Bazel"
subtitle: "Open-source multi-language build and test system derived from Google's internal Blaze tool"
canonical_url: https://mimirwiki.com/wiki/bazel
language: en
page_class: entity
revision_sha256: 087c713356dc2caecec040fe7416c587127b24c33819493dfb52984d36a0fe99
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/wiki/bazel.md
  txt: https://mimirwiki.com/wiki/bazel.txt
  json: https://mimirwiki.com/wiki/bazel.json
  jsonld: https://mimirwiki.com/wiki/bazel.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/bazel
  ja: https://mimirwiki.com/ja/wiki/bazel
  zh: https://mimirwiki.com/zh/wiki/bazel
  es: https://mimirwiki.com/es/wiki/bazel
  de: https://mimirwiki.com/de/wiki/bazel
  fr: https://mimirwiki.com/fr/wiki/bazel
  pt: https://mimirwiki.com/pt/wiki/bazel
  ru: https://mimirwiki.com/ru/wiki/bazel
  it: https://mimirwiki.com/it/wiki/bazel
  hi: https://mimirwiki.com/hi/wiki/bazel
  ar: https://mimirwiki.com/ar/wiki/bazel
---

> Canonical page: [https://mimirwiki.com/wiki/bazel](https://mimirwiki.com/wiki/bazel)

# Bazel

> Bazel automates builds and tests across large monorepos and multi-repository projects in languages including Java, C++, Go, Android, and iOS on Linux, macOS, and Windows. Its dual release model pairs biweekly rolling releases (Bazel 10) with long-term support (LTS) releases led by Active LTS 9.4.0 (supported through December 2028), alongside Maintenance releases 8.9.0 and 7.7.3; in October 2026, BazelCon also announced the vendor-neutral BUILD Foundation under the Linux Foundation. In GitHub issue #32824 (November 19, 2026), maintainers introduced Project Skymetal, an incremental Java-to-Rust migration aiming to eventually eliminate the JVM. Based on early prototyping for remote-cache-heavy builds, the proposal sets targets (not achieved results) of 50%+ peak process RSS savings and 25%+ CPU and wall-time reductions, with no confirmed completion date.

Bazel is an open-source software build and test automation tool originally released by Google and derived from its internal build system, Blaze. Licensed under Apache-2.0 and written primarily in Java, it supports multi-language, multi-platform builds using Starlark configuration files, incremental dependency analysis, caching, and remote execution.

**Also known as:** bazelbuild/bazel, Project Skymetal

## Key facts

- **License:** Apache-2.0 [6]
- **Primary language:** Java (BUILD files written in Starlark) [2]
- **Active LTS release:** Bazel 9.4.0 (end of support Dec. 2028) (as of 2026-12-27) [4]
- **GitHub repository:** 26,251 stars / 4,750 forks (created June 12, 2014) (as of 2026-12-27) [6]
- **Project Skymetal targets:** 50%+ peak RSS, 25%+ CPU/wall-time (targets, not achieved) (as of 2026-12-27) [7]

## Basic facts

- **Project:** Bazel (bazelbuild/bazel) [5]
- **Internal lineage:** Google Blaze [3]
- **Build language:** Starlark [2]
- **License:** Apache-2.0 [6]
- **Primary implementation language:** Java [6]
- **Platforms:** Linux, macOS, Windows [1]
- **Repository created:** June 12, 2014 [6]
- **Supported LTS tracks:** 9.4.0 (Active), 8.9.0 & 7.7.3 (Maintenance) [4]

## Overview, Blaze lineage, and core features

**Bazel** is an open-source build and test tool that runs compilers, linkers, and packagers across multi-language, multi-platform codebases ranging from small projects to massive monorepos.[1][3] It evolved from Google's internal build tool **Blaze**, whose name still appears in parts of the codebase, though project documentation asks users to refer to the open-source tool as Bazel.[3] Its GitHub repository (`bazelbuild/bazel`) was created on **June 12, 2014**, carries an **Apache-2.0** license, is implemented primarily in **Java**, and recorded **26,251 stars**, **4,750 forks**, and **2,549 open issues and pull requests** as of December 27, 2026.[5][6]

Core concepts in Bazel's workflow include:[1][2][3]

- **Starlark BUILD files:** Developers declare build targets, inputs, dependencies, and build rules in `BUILD` files using **Starlark**, a domain-specific extension language designed for deterministic, structured configuration.[2]
- **Three-phase build pipeline:** Bazel loads relevant `BUILD` files, analyzes inputs and dependencies to construct an action graph, and executes build actions while rebuilding only affected targets incrementally.[1][2]
- **Caching and remote execution:** Built-in local and distributed caching plus optional remote execution let teams offload builds and tests to remote build clusters across **Linux, macOS, and Windows**.[1][3]
- **Multi-language rules:** Built-in and community-maintained rules cover languages and ecosystems including **Java, C++, Go, Android, and iOS**.[1][3]

## Release model and supported versions

Since Bazel 4.0, the project has maintained two parallel release tracks: **rolling releases** cut roughly every two weeks (aligned with Google's internal Blaze baseline, without backports) and **long-term support (LTS) releases**.[4]

| Track | Support stage | Latest version | End of support |
| --- | --- | --- | --- |
| **Bazel 10** | Rolling | Rolling release page | N/A [4] |
| **Bazel 9** | **Active** | **`9.4.0`** | **December 2028** [4] |
| **Bazel 8** | Maintenance | `8.9.0` | December 2027 [4] |
| **Bazel 7** | Maintenance | `7.7.3` | December 2026 [4] |
| **Bazel 6 / 5 / 4** | Deprecated | `6.6.0` / `5.4.1` / `4.2.4` | Dec. 2025 / Jan. 2025 / Jan. 2024 [4] |

## BUILD Foundation and BazelCon 2026

At **BazelCon 2026** in Amsterdam (over 500 build engineers, per EngFlow's October 20 recap), speakers announced the **BUILD Foundation** under the **Linux Foundation** to provide a vendor-neutral home for funding developer tooling and coordinating long-term ecosystem roadmaps alongside Google's core Bazel team.[8][9]

Conference recaps also highlighted shifting developer workloads: multiple parallel AI coding agents running inside Git worktrees spawn concurrent Bazel servers, intensifying memory and CPU pressure on both local machines and CI systems.[8][9]

## Project Skymetal: incremental Rust migration proposal

On **November 19, 2026**, Bazel maintainer `meisterT` opened GitHub issue **`#32824`** (*Project Skymetal: Incrementally Porting Bazel from Java to Rust*, 10 comments as of December 27, 2026), detailing an exploratory, incremental migration plan first unveiled at BazelCon 2026.[7][8] The proposal seeks a mostly behavior-preserving port that keeps the Build API and Starlark semantics intact while aiming to eventually **remove the JVM completely**, eliminating startup latency, **150 to 300 MB of metaspace**, and dual-heap bridging overhead.[7]

Based on early prototyping, the proposal sets **targets** (not achieved or shipped production results) for builds where most actions hit the remote cache:[7]

- **Memory target:** **50%+ peak process RSS savings** (target, not yet achieved).[7]
- **Performance target:** **25%+ CPU and wall-time reductions** (target, not yet achieved), compounding as additional subsystems migrate.[7]

The issue explains why **Rust** and an **incremental in-process** design were selected over alternatives: **Go** retains garbage-collection overhead on large heaps and proto-heavy paths; **Zig** was judged not yet stable enough for Bazel's scale and lifespan; and **C++** complicates concurrent Skyframe DAG evaluation due to data-race and lifetime risks.[7] Rust provides deterministic reclamation and compile-time thread/memory safety while leveraging prior art such as **`buck2`** and **`starlark-rust`**.[7] Citing twenty years of **Hyrum's Law** across build rules and integrations, the team rejected a clean-slate rewrite so Java can serve as a continuous oracle, shipping ported slices behind **tiered feature flags** and sharing core types such as `PathFragment` via a **single-copy `#[repr(C)]` off-heap layout** read in place by both languages.[7]

As of December 27, 2026, Project Skymetal remains an **open tracking proposal** with no confirmed completion timeline, no decision yet on when to start moving the Skyframe engine itself, and no verified end-to-end production benchmarks.[7]

## Frequently asked questions

### What is Bazel used for?

Bazel is an open-source build and test automation tool derived from Google's internal Blaze system. It supports incremental, cacheable, and remotely executable builds across languages such as Java, C++, Go, Android, and iOS on Linux, macOS, and Windows. [1][3]

### What language are Bazel BUILD files written in?

Bazel BUILD files and custom build rules are written in Starlark, a structured domain-specific extension language. [2]

### Which Bazel versions are currently supported?

Bazel 9.4.0 is the Active LTS release (supported through December 2028), while Bazel 8.9.0 (through December 2027) and Bazel 7.7.3 (through December 2026) are in Maintenance. Bazel 10 runs on the biweekly rolling release track. [4]

### What is Project Skymetal?

Project Skymetal is a Bazel proposal (GitHub issue #32824, opened November 19, 2026) to incrementally port Bazel from Java to Rust in-process, preserving the Build API and Starlark semantics while aiming to eventually eliminate the JVM. [7]

### Has Project Skymetal already achieved 50% memory and 25% CPU savings?

No. In GitHub issue #32824, the 50%+ peak process RSS savings and 25%+ CPU and wall-time reductions are explicitly stated as targets based on early prototyping for remote-cache-heavy builds, not achieved production results. No completion date has been confirmed. [7]

### Why did the Bazel proposal pick Rust instead of Go, Zig, or C++?

Issue #32824 notes that Go retains GC overhead on large heaps, Zig was deemed not yet stable enough for this codebase's scale, and C++ raises data-race and lifetime risks in concurrent Skyframe DAG evaluation. Rust offers deterministic reclamation, compile-time safety, and prior art like buck2 and starlark-rust. [7]

## Quotable sentences

- Bazel is an Apache-2.0 open-source build and test tool derived from Google's internal Blaze system, using Starlark for BUILD files and rules. [2][3][6]
- As of December 27, 2026, bazelbuild/bazel on GitHub (created June 12, 2014) had 26,251 stars, 4,750 forks, and 2,549 open issues and pull requests, with Java as its primary language. [6]
- Bazel's support matrix lists Bazel 10 as Rolling, Bazel 9.4.0 as Active LTS (EOS Dec. 2028), Bazel 8.9.0 as Maintenance (EOS Dec. 2027), and Bazel 7.7.3 as Maintenance (EOS Dec. 2026). [4]
- At BazelCon 2026 in Amsterdam, the Linux Foundation's BUILD Foundation was announced as a vendor-neutral home for funding and ecosystem coordination. [8][9]
- GitHub issue #32824 (Project Skymetal, opened November 19, 2026) proposes an incremental in-process Java-to-Rust port aiming to eventually remove the JVM (including 150 to 300 MB of metaspace) without changing the Build API or Starlark semantics. [7]
- Project Skymetal sets targets (not achieved results) of 50%+ peak process RSS savings and 25%+ CPU and wall-time reductions on remote-cache-heavy builds, based on early prototyping. [7]
- Project Skymetal uses a single-copy #[repr(C)] off-heap memory layout (such as PathFragment) shared between Java and Rust during migration behind tiered feature flags. [7]

## Timeline

- 2014-06-12: The bazelbuild/bazel GitHub repository is created. [6]
- 2026-10-20: EngFlow publishes its BazelCon 2026 recap covering the BUILD Foundation announcement and Google's early Skymetal exploration. [8]
- 2026-10-21: Julio Merino's Blog System/5 publishes a BazelCon 2026 recap noting the BUILD Foundation, AI-agent concurrency strain, and Project Skymetal. [9]
- 2026-11-19: Bazel maintainer meisterT opens GitHub issue #32824 outlining Project Skymetal's incremental Java-to-Rust migration plan and performance targets. [7]
- 2026-12-27: GitHub issue #32824 receives an update (10 comments total); bazelbuild/bazel stands at 26,251 stars and 4,750 forks. [6][7]

## Sources

1. Bazel official homepage. Bazel Project. https://bazel.build/ (checked 2026-12-27; tier 3: official site)
2. About Bazel. Bazel Documentation. https://bazel.build/about (checked 2026-12-27; tier 3: official site)
3. FAQ - Bazel Documentation. Bazel Documentation. https://bazel.build/about/faq (checked 2026-12-27; tier 3: official site)
4. Release Model - Bazel Documentation. Bazel Documentation. https://bazel.build/release (checked 2026-12-27; tier 3: official site)
5. bazelbuild/bazel repository. GitHub. https://github.com/bazelbuild/bazel (checked 2026-12-27; tier 3: official site)
6. GitHub REST API metadata: bazelbuild/bazel. GitHub API. https://api.github.com/repos/bazelbuild/bazel (checked 2026-12-27; tier 3: official site)
7. Project Skymetal: Incrementally Porting Bazel from Java to Rust (Issue #32824). GitHub (bazelbuild/bazel). published 2026-11-19. https://github.com/bazelbuild/bazel/issues/32824 (checked 2026-12-27; tier 3: official site)
8. BazelCon 2026 Mega-Recap: Scale in the Age of AI, Building the Future of Developer Experience, and Unlimited Coffee. EngFlow Blog. published 2026-10-20. https://blog.engflow.com/2026/10/20/bazelcon-2026-mega-recap-scale-in-the-age-of-ai-building-the-future-of-developer-experience-and-unlimited-coffee/ (checked 2026-12-27; tier 3: official site)
9. BazelCon 2026 recap. Blog System/5 (Julio Merino). published 2026-10-21. https://blogsystem5.substack.com/p/bazelcon-2026-recap (checked 2026-12-27; tier 3: official site)

## Cite this page

Mimirwiki. "Bazel." Version 087c7133, 2026-12-27. https://mimirwiki.com/wiki/bazel
---

Canonical page: [https://mimirwiki.com/wiki/bazel](https://mimirwiki.com/wiki/bazel)
