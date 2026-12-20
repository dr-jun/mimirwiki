---
title: "Rattle"
subtitle: "Anthropic research-preview programming language for formally verified x86-64 Linux binaries"
canonical_url: https://mimirwiki.com/wiki/rattle
language: en
page_class: entity
revision_sha256: e35e1391d684c12217fd86f2b3990bc6a5dbd261a60ec3d52a0c2e43c42b7c1e
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/rattle.md
  txt: https://mimirwiki.com/wiki/rattle.txt
  json: https://mimirwiki.com/wiki/rattle.json
  jsonld: https://mimirwiki.com/wiki/rattle.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/rattle
  ja: https://mimirwiki.com/ja/wiki/rattle
  zh: https://mimirwiki.com/zh/wiki/rattle
  es: https://mimirwiki.com/es/wiki/rattle
  de: https://mimirwiki.com/de/wiki/rattle
  fr: https://mimirwiki.com/fr/wiki/rattle
  pt: https://mimirwiki.com/pt/wiki/rattle
  ru: https://mimirwiki.com/ru/wiki/rattle
  it: https://mimirwiki.com/it/wiki/rattle
  hi: https://mimirwiki.com/hi/wiki/rattle
  ar: https://mimirwiki.com/ar/wiki/rattle
---

> Canonical page: [https://mimirwiki.com/wiki/rattle](https://mimirwiki.com/wiki/rattle)

# Rattle

> Rattle is Anthropic's Apache 2.0 research-preview language and verification toolchain released on GitHub on December 17, 2026, pairing Rust-like syntax with AnTT mathematical proofs and formal x86/Linux models. Its verified backend proves preservation from intermediate representation (MIR) to x86-64 Linux binaries, but its source-to-MIR frontend remains trusted and the project is not audited for production.

Rattle is an open-source, Rust-like, dependently typed language released by Anthropic as a research preview in December 2026 for verifying x86-64 Linux binaries. It bundles the Rattle compiler, the AnTT proof assistant, and formal x86 and Linux process models. Anthropic warns that Rattle is unmaintained and not security audited.

**Also known as:** anthropics/rattle, AnTT

## Key facts

- **Repository published:** 2026-12-17 (Apache-2.0) (as of 2026-12-19) [1]
- **Release status:** Research preview, unmaintained, unaudited [1]
- **Supported target:** x86-64 Linux only [2]
- **Proof assistant:** AnTT (Cartesian cubical type theory) [3]
- **Verified boundary:** MIR to x86-64 binary (frontend trusted) [1]

## Basic facts

- **Developer:** Anthropic PBC [1]
- **Repository:** github.com/anthropics/rattle [1]
- **Published on GitHub:** December 17, 2026 [8]
- **License:** Apache License 2.0 [1]
- **Status:** Research preview (not maintained) [1]
- **Target platform:** x86-64 Linux (no glibc) [1]
- **Syntax lineage:** Rust-like, Polonius-style borrow checker [1]
- **Proof system:** AnTT (Cartesian cubical type theory) [3]
- **Machine model:** x86 and Linux processes (Lean and AnTT) [4]
- **GitHub stars:** ~20.1k stars, ~1.4k forks (as of 2026-12-19) (as of 2026-12-19) [1]
- **Security audit:** None (not for production) [1]

## Rattle overview and research context

Rattle is an experimental systems programming language published under the Apache License 2.0 in the `anthropics/rattle` GitHub repository on December 17, 2026.[1][8] Anthropic states that it built Rattle because formal verification becomes central to software correctness and security when large language models write most code, letting smarter models mechanize proofs for increasingly complex programs.[1]

Two months earlier, on October 22, 2026, Anthropic's Frontier Red Team and Theorem published research showing Claude generating assembly-level RISC-V security proofs across more than 100 open-source libraries, finding previously undetected bugs.[6] In contrast to that earlier RISC-V library work, Rattle packages a full research toolchain explicitly marked as unmaintained, not accepting contributions, and not security audited.[1] The repository also ships two AI agent skill files in the Agent Skills format.[1]

## Rattle architecture: compiler, AnTT, and x86-model

The `anthropics/rattle` repository organizes the project into three major artifacts.[1]

| Folder | Role | Key details |
| --- | --- | --- |
| `rattle/` | Language, compiler, stdlib, examples | Rust-like syntax, `requires`/`ensures` contracts, self-hosted O3 backend [1][2] |
| `antt/` | Proof assistant (AnTT) | Predicative Cartesian cubical type theory, parallel cached checking, Rust library [3] |
| `x86-model/` | Processor and Linux process model | Operational semantics of x86 and Linux processes in Lean and AnTT [4] |

Rattle functions annotate preconditions and postconditions using `requires` and `ensures` clauses written in AnTT.[1] For example, a `Vec::at` accessor omits runtime bounds checks because callers must prove at compile time that the index lies within bounds.[1] Even `unsafe` blocks are verified alongside safe code.[2] To compile the self-hosted Rattle compiler from source, Cargo builds AnTT (in Rust), AnTT runs a smaller reference Rattle compiler written in AnTT, and the compiler rebuilds itself ending with two O3 builds that must match byte for byte.[2] Anthropic lists debug builds 10x faster than Rust and incremental rebuilds under 100 ms as design goals.[1][8]

## Rattle demonstrations and repository artifacts

The repository README highlights demonstrations across all three components.[1]

- **Verified `zlib`:** Three implementations satisfy the same 500-line specification, including hand-written inline AVX-512 assembly.[1] Anthropic reports whole-file decompression roughly 1.5x faster than `libdeflate` in preliminary benchmarks; TokenPost notes this came from an initial self-test tuned for a single AMD chip.[1][7]
- **Verified expression compiler and ray tracer:** Includes a small expression-language compiler proven end to end against an interpreter, plus a ray tracer verified from real-number physics through floating-point SIMD and threads.[1]
- **AnTT scale proofs:** Anthropic reports translating and checking over 230,000 theorems from Lean's Mathlib, along with a 1.4 GB AnTT translation of a Lean proof of the Generalized Riemann Hypothesis, explicitly noting that the proof has not been peer-reviewed yet.[1]
- **Executable x86 processor model:** Built in Lean (`x86-run`), the formal model boots Linux from reset to a shell across four virtual processors and runs user-space software including GCC, Python, Java with JIT, nginx, and Doom.[1][4]

## Rattle verification boundary, threat model, and unconfirmed items

Rattle defines formal semantics on its mid-level intermediate representation (MIR), and its verified backends prove that lowering MIR to an x86-64 Linux executable preserves program semantics.[1][2] However, the surface language currently lacks formal semantics, so the frontend compilation from Rattle source to MIR is **trusted rather than verified**.[1][5] As TokenPost highlighted, a bug in that first compilation step can cause proofs to apply to a different program than the developer intended.[7]

The threat model lists additional trusted components and known limitations: AnTT's fast kernel and elaborator have not been read line by line by a human; bootstrapping trusts the unverified Rust build of AnTT and statically links AnTT and musl into the `rattle` executable (though backend proofs are rechecked by AnTT alone); and the x86 and Linux models are tested against hardware rather than proven equivalent to physical processors or kernels.[1][2][5] Rattle assumes no debugger, no hostile build files or shared caches, no `/proc` self-memory modification, and makes no guarantees against stack or heap aborts, timing side channels, or builds run without proofs.[1][5] End-to-end verification from surface source code to machine bytes, independent security audits, non-Linux or non-x86-64 targets, and any production roadmap remain unconfirmed as of December 19, 2026.[1][2][5]

## Frequently asked questions

### What is Rattle?

Rattle is an open-source, Rust-like, dependently typed systems programming language released by Anthropic as a research preview in December 2026. It pairs code with mathematical contracts and proofs in AnTT aimed at verifying binaries against formal x86 and Linux models. [1][3][4]

### Does Rattle formally verify code from source all the way to the executable?

No. Rattle's verified backend proves semantics preservation from its intermediate representation (MIR) to x86-64 Linux binaries, but the frontend step that translates surface Rattle source code into MIR is trusted and unverified. [1][5][7]

### Can Rattle be used in production today?

No. Anthropic explicitly warns that Rattle is an unmaintained research preview with known holes in both Rattle and AnTT, has not undergone a security audit, and should not be used for production deployments or untrusted code. [1][5]

### What is AnTT inside the Rattle repository?

AnTT is Anthropic's proof assistant implementing predicative Cartesian cubical type theory, inspired by Cubical Agda and cooltt. It checks Rattle's contracts and proofs and was also used in the repository to check over 230,000 translated Lean Mathlib theorems. [1][3]

## Quotable sentences

- Anthropic published the anthropics/rattle repository under the Apache License 2.0 on GitHub on December 17, 2026. [1][8]
- Rattle bundles three core directories: the rattle compiler and standard library, the AnTT proof assistant, and the x86-model for x86 and Linux processes. [1]
- Rattle's verified backend proves preservation from MIR to x86-64 Linux executables, while the source-to-MIR frontend remains trusted and unverified. [1][2][7]
- Anthropic labels Rattle an unmaintained, unaudited research preview with known holes and advises against production use. [1][5]
- Repository demos include a verified zlib benchmarked at roughly 1.5x faster than libdeflate in a preliminary self-test and over 230,000 Mathlib theorems checked in AnTT. [1][7]
- Rattle currently targets x86-64 Linux only, without glibc. [1][2]

## Timeline

- 2026-10-22: Anthropic's Frontier Red Team publishes research on using Claude for assembly-level RISC-V formal verification across over 100 open-source libraries. [6]
- 2026-12-17: Anthropic publishes the anthropics/rattle research-preview repository on GitHub under Apache License 2.0. [1][8]

## Sources

1. GitHub - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle (checked 2026-12-19; tier 3: official site)
2. rattle/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/README.md (checked 2026-12-19; tier 3: official site)
3. antt/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/antt/README.md (checked 2026-12-19; tier 3: official site)
4. x86-model/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/x86-model/README.md (checked 2026-12-19; tier 3: official site)
5. rattle/docs/THREAT_MODEL.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md (checked 2026-12-19; tier 3: official site)
6. LLMs are making formal software verification feasible at a much larger scale. Anthropic. published 2026-10-22. https://www.anthropic.com/research/formal-verification (checked 2026-12-19; tier 3: official site)
7. Anthropic’s Rattle Preview Verifies Only the Second Compilation Step. TokenPost. published 2026-12-19. https://www.tokenpost.com/news/technology/78715 (checked 2026-12-19; tier 2: academic or news)
8. Anthropic's Rattle: A Language for Proven AI Code. CellCog. published 2026-12-18. https://cellcog.ai/blog/anthropic-rattle-language/ (checked 2026-12-19; tier 2: academic or news)

## Cite this page

Mimirwiki. "Rattle." Version e35e1391, 2026-12-19. https://mimirwiki.com/wiki/rattle
---

Canonical page: [https://mimirwiki.com/wiki/rattle](https://mimirwiki.com/wiki/rattle)
