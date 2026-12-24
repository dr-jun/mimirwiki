---
title: "OpenAI Voyager"
subtitle: "Invite-only enterprise and research program providing gated access to GPT-Ada"
canonical_url: https://mimirwiki.com/wiki/openai-voyager
language: en
page_class: entity
revision_sha256: 0ef5d5bd24706b70ac8e6fd5be0299634da5b1079caec76ea0b5b076cfc5c8fb
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/wiki/openai-voyager.md
  txt: https://mimirwiki.com/wiki/openai-voyager.txt
  json: https://mimirwiki.com/wiki/openai-voyager.json
  jsonld: https://mimirwiki.com/wiki/openai-voyager.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/openai-voyager
  ja: https://mimirwiki.com/ja/wiki/openai-voyager
  zh: https://mimirwiki.com/zh/wiki/openai-voyager
  es: https://mimirwiki.com/es/wiki/openai-voyager
  de: https://mimirwiki.com/de/wiki/openai-voyager
  fr: https://mimirwiki.com/fr/wiki/openai-voyager
  pt: https://mimirwiki.com/pt/wiki/openai-voyager
  ru: https://mimirwiki.com/ru/wiki/openai-voyager
  it: https://mimirwiki.com/it/wiki/openai-voyager
  hi: https://mimirwiki.com/hi/wiki/openai-voyager
  ar: https://mimirwiki.com/ar/wiki/openai-voyager
---

> Canonical page: [https://mimirwiki.com/wiki/openai-voyager](https://mimirwiki.com/wiki/openai-voyager)

# OpenAI Voyager

> Through Voyager, OpenAI restricts access to GPT-Ada, a long-horizon reasoning model matching GPT-6.3 Astra's Critical cybersecurity and High biological, chemical, and AI self-improvement ratings under OpenAI's Preparedness Framework. Showcases span silicon design, GPU kernel optimization, playable game prototypes (December 21), the experimental Rust engine jillclimb, and editable 3D animation studies in Animating worlds (December 23), all without announced public pricing or general availability.

OpenAI Voyager is an invitation-only partnership and early-access program launched on December 21, 2026, granting vetted enterprises and research organizations gated access to frontier AI capabilities withheld from general public tiers. Its inaugural model is GPT-Ada.

**Also known as:** GPT-Ada, Voyager gated access

## Key facts

- **Launch date:** December 21, 2026 (as of 2026-12-21) [1]
- **Latest showcase:** Animating worlds (Dec 23, 2026, human-assisted) (as of 2026-12-23) [9]
- **Inaugural model:** GPT-Ada (gated, no public API price) [8]
- **Early partners:** AMD, Shopify, Higgsfield, Epic Games, Diode [1]
- **jillclimb repo:** 674 stars / 47 forks (Apache 2.0, Rust) (as of 2026-12-22) [6]

## Basic facts

- **Program:** OpenAI Voyager [1]
- **Operator:** OpenAI [1]
- **Launch date:** December 21, 2026 [1]
- **Access model:** Invite-only, case-by-case vetting [2]
- **First model:** GPT-Ada (named after Ada Lovelace) [8]
- **Initial partners:** AMD, Shopify, Higgsfield, Epic Games, Diode Computers [1]
- **Animation preview:** Animating worlds (Dec 23, 2026) [9]
- **Open-source demo:** openai/jillclimb (Rust JS/Wasm engine) [4]
- **General availability:** Not announced (no public pricing) [8]

## OpenAI Voyager overview and gated access

Introduced on **December 21, 2026**, **OpenAI Voyager** is an invitation-only program designed to give vetted companies and research institutions early, controlled access to frontier models not yet offered in ChatGPT or the public API.[1][8] Organizations apply via an enterprise interest form specifying the R&D problems they want to pursue.[2] First-wave partners quoted by OpenAI include **AMD**, **Shopify**, **Higgsfield**, **Epic Games**, and **Diode Computers**.[1]

OpenAI explicitly frames Voyager around safety governance: like GPT-6.3 Astra, **GPT-Ada** (named after mathematician Ada Lovelace) meets OpenAI's **Critical** threshold for cybersecurity and **High** thresholds for biological and chemical capabilities and AI self-improvement under the Preparedness Framework.[1][8] VentureBeat noted that keeping GPT-Ada off public tiers despite matching GPT-6.3 Astra's formal risk ratings raises concerns about a two-tier AI economy favoring large corporations over independent developers.[8]

## OpenAI Voyager GPT-Ada capabilities and benchmarks

VentureBeat reports that GPT-Ada accepts text, image, audio, and video inputs, outputs text, and operates across configurable reasoning budgets plus a simulated-time Persistent mode tailored for multi-day engineering loops.[8] Highlights reported from OpenAI's evaluations and SemiAnalysis checks include designing a 64-bit out-of-order **RISC-V (RV64GC)** processor core that boots Linux in simulation (90% of max-effort runs met all criteria at 5.0× reference estimated throughput vs. 2.1× for GPT-6.3 Astra), rewriting GPU kernels on Kimi K3.1-Pro (SemiAnalysis estimated equivalent traffic hardware costs falling from $100M to as low as $28M), and boosting Codex throughput on GPT-6.3 Astra by over 30% at comparable latency.[8]

In a companion game-development post dated December 21, 2026, OpenAI described building two playable prototypes in two weeks with GPT-Ada: an interactive adaptation of the animated film **CRITTERZ** (with Native Foreign and Amersia, released as Mac/Windows research previews) and an original **Unreal Engine** destructible-object prototype (**Bite Size Town** per CellCog) informed by Epic Games specialists.[3][11] Selected partner quotes on OpenAI's launch page included AMD highlighting previously impossible silicon-design results and a Shopify staff engineer reporting two-hour progress surpassing days with prior models.[1]

## OpenAI Voyager and the jillclimb Rust engine

As a public engineering demonstration, OpenAI released **`openai/jillclimb`** on GitHub (created **December 16, 2026**; Apache License 2.0; **674 stars** and **47 forks** as of December 22, 2026).[4][6] Built with `#![forbid(unsafe_code)]` and `#![no_std]` with no external dependencies, the repository embeds both **jillclimb** (JavaScript) and **willclimb** (WebAssembly) interpreters featuring fuel/memory budgets, resumable `Send` futures, and versioned state snapshots.[5] OpenAI warns it is experimental, provided "as is," and excluded from its bug bounty program.[5]

According to OpenAI, roughly **70 concurrent GPT-Ada agents** collaborated for two days, consuming **3,000 cumulative agent-hours**, an average of ~270 CPUs and over 1 TiB of RAM (>12,000 vCPU-hours and nearly 50,000 RAM-GiB-hours), guided by one engineer sending 2,130 words across 88 messages per VentureBeat.[1][8] Just three days earlier (December 18), OpenAI's separate oversight study warned that internal Codex research-design decisions grew 16× from April to November while researchers correctly identified what their agent did in important decisions only 51% of the time (vs. 33% random baseline).[7]

## OpenAI Voyager Animating worlds preview (December 23, 2026)

On **December 23, 2026**, OpenAI published **Animating worlds**, a research preview separate from its December 21 game-development showcase, accompanied by a two-minute video posted on X.[9][10] The page explicitly opens with the notice: "What you are about to see was created by humans using one of our Voyager models," framing the scenes as collaborative human-and-model works rather than single-prompt automated outputs.[9][10] Rather than returning only a flat finished video clip, GPT-Ada writes code and operates professional 3D tools to construct characters, environments, lighting, and camera paths as independently editable elements that artists can revise conversationally or by hand.[9][11]

Short animation studies featured on the page include: a continuous cloth-physics simulation carrying a red scarf from a market stall onto a mountain goat's horns (named "Provenance" by Inven Global; CellCog reports 7,488 simulated points); an underwater current simulation across **9 million grid cells** beneath an ice city with glass surface reflection and refraction ("Linea"); a raindrop breaking off a leaf simulated at **0.14-millimeter** resolution for gravity, surface tension, and wind bend; a bird nest modeled across **four types of simulated fibers** inside a rusting machine; and a falling space station ("Fall") where GPT-Ada calculated more than **12 million simulated light paths** to render how lightning illuminated the clouds, as well as the sail's speed and spin upon detachment.[9][10][11] Another sequence takes a dinosaur scene through **11 iterative steps** from sunset valley and rainstorm to feathered crest, curved horn, eye close-up, and metal armor, while an audio study (**The Manta Express**, 30 seconds) pairs sound effects to on-screen timing and physics for manual fine-tuning.[9][10]

## OpenAI Voyager unconfirmed items

As of December 24, 2026, OpenAI has not announced a general availability timeline, public API pricing, parameter count, or context-window specification for GPT-Ada, nor finalized public eligibility criteria for joining Voyager.[1][8][9] Both the December 21 game prototypes (whose downloadable previews are separate from GPT-Ada model access) and the December 23 **Animating worlds** scenes are human-guided research previews selected by OpenAI, not independent third-party evaluations; total artist hours spent and model failure rates before producing the published shots have not been disclosed.[3][9][11] Partner testimonials and earlier benchmark claims (including RISC-V, GPU-kernel cost estimates, and FrontierMath Erdős results reported as 25/68 by VentureBeat) also lack broad external reproduction.[1][8]

## Frequently asked questions

### What is OpenAI Voyager?

OpenAI Voyager is an invitation-only partnership and early-access program launched December 21, 2026 that provides vetted enterprises and research teams gated access to GPT-Ada. [1][2]

### What did OpenAI show in Animating worlds on December 23, 2026?

Animating worlds previews how artists collaborate with GPT-Ada to build 3D scenes, physics simulations, and timed sound effects while keeping characters, lighting, cameras, and audio independently editable by hand or follow-up prompts. [9][10]

### Were the Animating worlds scenes created automatically from one prompt?

No. OpenAI explicitly states that the previewed scenes were created by humans using one of its Voyager models, and artists can revise individual elements by conversation or manual editing. [9]

### Can developers buy GPT-Ada via the public API?

No. As of December 24, 2026, GPT-Ada is withheld from ChatGPT and public API tiers, with no published pricing or general availability date; organizations must apply through OpenAI's Voyager interest form. [2][8][9]

### What is openai/jillclimb?

It is an open-source, experimental JavaScript (jillclimb) and WebAssembly (willclimb) engine written in 100% safe, no_std Rust under Apache 2.0, created by ~70 concurrent GPT-Ada agents over two days. It is excluded from OpenAI's bug bounty. [1][5][6]

### Which Preparedness Framework thresholds does GPT-Ada meet?

OpenAI states that, like GPT-6.3 Astra, GPT-Ada meets the Critical threshold for cybersecurity and High thresholds for biological and chemical capabilities and AI self-improvement. [1]

## Quotable sentences

- OpenAI launched Voyager on December 21, 2026 as an invite-only program offering gated access to its inaugural model GPT-Ada. [1][8]
- OpenAI states GPT-Ada meets Critical cybersecurity and High biological, chemical, and AI self-improvement thresholds under its Preparedness Framework, matching GPT-6.3 Astra. [1]
- On December 23, 2026, OpenAI published Animating worlds showing GPT-Ada building editable 3D scenes, physics simulations, and timed sound effects via code and 3D tools. [9][10]
- The Animating worlds page explicitly notes that its scenes were created by humans using one of OpenAI's Voyager models, without disclosing public pricing or general availability. [9][11]
- Roughly 70 concurrent GPT-Ada agents built openai/jillclimb over two days, using 3,000 agent-hours, >12,000 vCPU-hours, and nearly 50,000 RAM-GiB-hours. [1]
- As of December 22, 2026, the Apache 2.0 GitHub repository openai/jillclimb (created December 16, 2026) had 674 stars and 47 forks. [6]
- VentureBeat reported GPT-Ada designed a Linux-booting RV64GC RISC-V core in simulation and SemiAnalysis estimated kernel optimizations could cut a $100M hardware bill to $28M. [8]
- In OpenAI's December 18, 2026 oversight study, researchers answered multiple-choice questions on their agents' key decisions correctly 51% of the time versus a 33% random baseline. [7]

## Timeline

- 2026-12-16: GitHub repository openai/jillclimb is created. [6]
- 2026-12-18: OpenAI publishes its research study on human oversight of agent-mediated research. [7]
- 2026-12-21: OpenAI announces Voyager, GPT-Ada, and companion game-development prototypes (CRITTERZ and Unreal Engine). [1][3][8]
- 2026-12-23: OpenAI publishes Animating worlds previewing human-assisted editable 3D animation and sound studies with GPT-Ada. [9][10]

## Sources

1. Introducing OpenAI Voyager. OpenAI. published 2026-12-21. https://openai.com/index/voyager/ (checked 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (checked 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. published 2026-12-21. https://openai.com/index/next-generation-game-development/ (checked 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). published 2026-12-16. https://github.com/openai/jillclimb (checked 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (checked 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (checked 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. published 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (checked 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. published 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (checked 2026-12-22; tier 2: academic or news)
9. Animating worlds. OpenAI. published 2026-12-23. https://openai.com/index/animating-worlds/ (checked 2026-12-24; tier 3: official site)
10. "Make the dinosaur mechanical": OpenAI shows how GPT-Ada animates editable worlds. Inven Global. published 2026-12-23. https://www.invenglobal.com/articles/30422/make-the-dinosaur-mechanical-openai-shows-how-gpt-ada-animates-editable-worlds (checked 2026-12-24; tier 2: academic or news)
11. GPT-Ada Makes Films You Can Still Edit. CellCog. published 2026-12-23. https://cellcog.ai/blog/gpt-ada-animation-film/ (checked 2026-12-24; tier 2: academic or news)

## Cite this page

Mimirwiki. "OpenAI Voyager." Version 0ef5d5bd, 2026-12-24. https://mimirwiki.com/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/wiki/openai-voyager](https://mimirwiki.com/wiki/openai-voyager)
