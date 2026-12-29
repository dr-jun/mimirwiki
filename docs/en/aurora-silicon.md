---
title: "Aurora Silicon"
subtitle: "Linux beta for M1 to M6 Macs and the MacBook Neo"
canonical_url: https://mimirwiki.com/wiki/aurora-silicon
language: en
page_class: entity
revision_sha256: b99230fb0f1b4d0541ef528d064d349c542da04f587fa0eb477cfabe7c22e32f
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/wiki/aurora-silicon.md
  txt: https://mimirwiki.com/wiki/aurora-silicon.txt
  json: https://mimirwiki.com/wiki/aurora-silicon.json
  jsonld: https://mimirwiki.com/wiki/aurora-silicon.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/aurora-silicon
  ja: https://mimirwiki.com/ja/wiki/aurora-silicon
  zh: https://mimirwiki.com/zh/wiki/aurora-silicon
  es: https://mimirwiki.com/es/wiki/aurora-silicon
  de: https://mimirwiki.com/de/wiki/aurora-silicon
  fr: https://mimirwiki.com/fr/wiki/aurora-silicon
  pt: https://mimirwiki.com/pt/wiki/aurora-silicon
  ru: https://mimirwiki.com/ru/wiki/aurora-silicon
  it: https://mimirwiki.com/it/wiki/aurora-silicon
  hi: https://mimirwiki.com/hi/wiki/aurora-silicon
  ar: https://mimirwiki.com/ar/wiki/aurora-silicon
---

> Canonical page: [https://mimirwiki.com/wiki/aurora-silicon](https://mimirwiki.com/wiki/aurora-silicon)

# Aurora Silicon

> Aurora Silicon is an open-source beta released on December 22, 2026, that installs Linux alongside macOS on most M1 to M6 Macs and the MacBook Neo. It requires macOS 27.2 or later, keeps macOS intact, and lets users pick the system at startup. Supported features vary by Mac model, so users need to check the project's hardware validation board first.

Aurora Silicon is an open-source program that installs Linux alongside macOS on Macs using Apple's M1 through M6 chips and the MacBook Neo. Linux is an operating system that runs a computer, similar to Windows or macOS. Released as a public beta on December 22, 2026, it keeps macOS intact so users choose which system to start.

**Also known as:** Aurora Linux, 오로라 실리콘, 오로라 리눅스, Omarchy Mac

## Key facts

- **Release status:** Public beta released on December 22, 2026 (as of 2026-12-29) [1]
- **Target hardware:** Most M1 to M6 Macs and the MacBook Neo (varies by model) (as of 2026-12-29) [1]
- **Minimum macOS version:** macOS 27.2 or later (as of 2026-12-29) [1]
- **Dual-boot behavior:** Keeps macOS intact; choose system by holding the power button (as of 2026-12-29) [9]
- **Linux choices:** 6 distributions: Omarchy (flagship), Fedora, Arch ARM, Debian, NixOS, Ubuntu-based (as of 2026-12-29) [9]
- **Independent test:** Phoronix (Dec 28, 2026) found M6 Mac mini Linux speed competitive with macOS 27.3.1 (as of 2026-12-29) [8]

## Basic facts

- **Name:** Aurora Silicon [1]
- **Type:** Open-source Linux installer and platform for Apple Silicon Macs [1]
- **Beta release date:** December 22, 2026 [1]
- **Target chips:** Apple M1 through M6 Macs and MacBook Neo [1]
- **Required macOS:** macOS 27.2 or later [1]
- **Flagship distribution:** Omarchy (plus Fedora, Arch Linux ARM, Debian, NixOS, Ubuntu-based) [9]
- **Dual boot:** Yes (macOS is not deleted) [9]
- **Windows driver project:** Glass (in development, not yet released) [5]
- **Hardware validation board:** github.com/aurora-silicon/hardware-validation [3]
- **Official website:** aurorasilicon.org [1]

## What Aurora Silicon is

Aurora Silicon is an open-source project that brings Linux to Apple Silicon Macs alongside macOS.[1][2] Linux is a computer operating system like Windows or macOS.[1] Released in beta on December 22, 2026, Aurora Silicon joins two other projects offering Linux on Apple-chip Macs.[7][9][11]

| Project | Chips listed as supported | Status (December 2026) |
| --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Official installer available |
| Gravity Linux | M4, MacBook Neo | M4 support announced December 13, 2026 |
| Aurora Silicon | M1 to M6, MacBook Neo | Beta released December 22, 2026 |

Each project covers a different range of Apple hardware and follows its own development approach.[7][9][11]

## Which Macs are tested

Aurora Silicon targets most M1 through M6 Macs and the MacBook Neo, requiring macOS 27.2 or later.[1][2] Because hardware support varies sharply across models, the project publishes a live validation board that tech outlets summarized in late December 2026.[3][9][10]

| Mac model | Validation status |
| --- | --- |
| MacBook Neo | 31 features working, 3 partial |
| M6 Mac mini | Installer tested |
| 13-inch M5 MacBook Air | Installer tested |
| 14-inch M6 MacBook Pro | Not yet tested |
| M6 iMac | Untested (experimental) |

Users are advised to check their exact model on the hardware validation board before installing.[3][10]

## How installation works

To install Aurora Silicon, users update to macOS 27.2 or later, back up their Mac, and open the installer downloaded from `aurorasilicon.org`.[1][4][9][10] macOS stays installed, and users choose between macOS and Linux by holding the power button when turning on the computer.[9] Existing Asahi Linux users can switch with a single command without reinstalling.[1][10]

The installer offers six Linux distributions sharing the same kernel.[1][9]

- Omarchy (flagship option)
- Fedora
- Arch Linux ARM
- Debian
- NixOS
- Ubuntu-based edition

## Announced features and independent tests

In its beta announcement, the project listed several supported features that vary by Mac model.[1][9][10]

- Custom Vulkan 1.4 and OpenGL 4.6 graphics drivers
- Steam and Windows game support
- 120Hz displays and HDR
- Touch ID, Thunderbolt, and hardware video decoding

All listed features come from the project's own beta announcement and depend on the Mac model.[1][10] A separate Aurora Silicon driver project called `Glass` aims to boot Windows directly on Apple Silicon Macs, but it has not been released yet.[5][9]

Independent media testing began shortly after launch.[8] On December 28, 2026, Phoronix compared Aurora Silicon with macOS 27.3.1 on a 12-core M6 Mac mini with 16GB of memory.[8] It called the Linux performance very competitive.[8] Separately, a project developer reported up to 2.8 times longer idle battery life in a single-device test on a dimmed 16-inch M4 Max MacBook Pro.[6]

## Beta limits and AI development policy

Because Aurora Silicon is a beta release, the developers warn that bugs occur and a small number of Macs may fail to boot Linux.[1] gHacks also noted advice to save open files before closing a laptop lid.[10]

Aurora Silicon's developers state that they make heavy use of AI coding tools while humans steer, review, and test the output.[10] Project rules prohibit sending bug reports or code contributions to Asahi Linux because the two projects maintain different policies on AI-assisted code.[10]

## Frequently asked questions

### Which Macs can run Aurora Silicon?

Aurora Silicon targets most Apple M1 through M6 Macs and the MacBook Neo running macOS 27.2 or later. Feature support varies by machine, so users should check the project's hardware validation board for their model. [1][2][3]

### How is Aurora Silicon different from Asahi Linux?

Asahi Linux provides an official installer for M1, M2, and M3 Macs, while Aurora Silicon offers a beta targeting M1 through M6 Macs and the MacBook Neo. The two projects also hold different policies regarding AI-assisted code. [7][9][10]

### How do I install Aurora Silicon?

Update macOS to version 27.2 or later, back up your files, and run the installer from aurorasilicon.org. Existing Asahi Linux users can switch with a single command without reinstalling. [1][4][9][10]

### Does Aurora Silicon delete macOS?

No. Aurora Silicon installs Linux alongside macOS in a dual-boot setup, and you hold the power button at startup to pick which operating system to load. [1][9]

### Can Aurora Silicon run Windows games or Windows itself?

The project says Steam and Windows games can run on Linux using CPU features built for Rosetta, depending on the Mac model. Booting Windows itself through the project's Glass driver is still in development and not yet released. [1][5][9]

### Is Aurora Silicon safe to use as a main system?

Aurora Silicon is a beta release with known risks, including bugs and rare cases where Linux does not boot on a Mac. The project recommends backing up first, and gHacks advises saving work before closing a laptop lid. [1][10]

## Quotable sentences

- Aurora Silicon launched as a public beta on December 22, 2026, targeting most Apple M1 through M6 Macs and the MacBook Neo with macOS 27.2 or later. [1][2]
- Aurora Silicon installs Linux alongside macOS without deleting macOS, and users hold the power button at startup to choose an operating system. [1][9]
- The installer offers six distributions: Omarchy, Fedora, Arch Linux ARM, Debian, NixOS, and an Ubuntu-based edition, and lets Asahi Linux users switch with one command. [1][9][10]
- According to the project's validation board summarized in news reports, the MacBook Neo has 31 working and 3 partial features, while the 14-inch M6 MacBook Pro and M6 iMac remain untested. [3][9][10]
- On December 28, 2026, Phoronix tested Aurora Silicon on a 12-core M6 Mac mini with 16GB RAM against macOS 27.3.1 and called its Linux performance very competitive. [8]
- A project developer measured up to 2.8 times longer idle battery life on one dimmed 16-inch M4 Max MacBook Pro. [6]
- Aurora Silicon's Glass driver for booting Windows directly on Apple Silicon Macs is still under development, and project rules forbid sending bugs or code to Asahi Linux due to differing AI policies. [5][9][10]

## Timeline

- 2026-12-13: The separate project Gravity Linux announces support for M4 Macs and the MacBook Neo. [11]
- 2026-12-22: Aurora Silicon releases its public beta for M1 through M6 Macs and the MacBook Neo. [1][2][7]
- 2026-12-28: Phoronix publishes an independent M6 Mac mini review comparing Aurora Silicon against macOS 27.3.1. [8]

## Sources

1. The Aurora Beta is here. Aurora Silicon. published 2026-12-22. https://aurorasilicon.org/blog/aurora-beta/ (checked 2026-12-29; tier 3: official site)
2. Hello World, Hello Neo ft. Linux. Aurora Silicon. published 2026-12-22. https://aurorasilicon.org/blog/hello-neo/ (checked 2026-12-29; tier 3: official site)
3. aurora-silicon/hardware-validation. Aurora Silicon. https://github.com/aurora-silicon/hardware-validation (checked 2026-12-29; tier 3: official site)
4. aurora-silicon/aurora-installer. Aurora Silicon. https://github.com/aurora-silicon/aurora-installer (checked 2026-12-29; tier 3: official site)
5. aurora-silicon/Glass. Aurora Silicon. https://github.com/aurora-silicon/Glass (checked 2026-12-29; tier 3: official site)
6. M4 Max on Linux: up to 2.8x the battery life. Aurora Silicon contributor (aurora-feed). published 2026-12. https://axxzywastaken.github.io/aurora-feed/ (checked 2026-12-29; tier 3: official site)
7. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. published 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (checked 2026-12-29; tier 2: academic or news)
8. Linux Performance Very Competitive To macOS On Apple M6 With Aurora Silicon. Phoronix. published 2026-12-28. https://www.phoronix.com/review/apple-m6-macos-linux (checked 2026-12-29; tier 2: academic or news)
9. New open-source beta brings Linux to M6 Macs and the MacBook Neo, with Steam gaming in tow. Notebookcheck. published 2026-12-23. https://www.notebookcheck.net/New-open-source-beta-brings-Linux-to-M6-Macs-and-the-MacBook-Neo-with-Steam-gaming-in-tow.1486892.0.html (checked 2026-12-29; tier 2: academic or news)
10. Aurora Silicon Beta Puts Linux on Apple's M1 to M6 Macs and the MacBook Neo. gHacks. published 2026-12-24. https://www.ghacks.net/2026/12/24/aurora-silicon-linux-apple-silicon-macs-beta/ (checked 2026-12-29; tier 2: academic or news)
11. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. published 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (checked 2026-12-29; tier 2: academic or news)

## Cite this page

Mimirwiki. "Aurora Silicon." Version b99230fb, 2026-12-29. https://mimirwiki.com/wiki/aurora-silicon
---

Canonical page: [https://mimirwiki.com/wiki/aurora-silicon](https://mimirwiki.com/wiki/aurora-silicon)
