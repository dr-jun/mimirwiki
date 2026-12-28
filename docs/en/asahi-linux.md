---
title: "Asahi Linux"
subtitle: "Linux for Macs with Apple's M1, M2, and M3 chips"
canonical_url: https://mimirwiki.com/wiki/asahi-linux
language: en
page_class: entity
revision_sha256: 6b8b16adffb12d4c837471a5fc800f8c3aff9b37bacfdc3cd7f48fb72f1ed4a7
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 16
alternates:
  md: https://mimirwiki.com/wiki/asahi-linux.md
  txt: https://mimirwiki.com/wiki/asahi-linux.txt
  json: https://mimirwiki.com/wiki/asahi-linux.json
  jsonld: https://mimirwiki.com/wiki/asahi-linux.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/asahi-linux
  ja: https://mimirwiki.com/ja/wiki/asahi-linux
  zh: https://mimirwiki.com/zh/wiki/asahi-linux
  es: https://mimirwiki.com/es/wiki/asahi-linux
  de: https://mimirwiki.com/de/wiki/asahi-linux
  fr: https://mimirwiki.com/fr/wiki/asahi-linux
  pt: https://mimirwiki.com/pt/wiki/asahi-linux
  ru: https://mimirwiki.com/ru/wiki/asahi-linux
  it: https://mimirwiki.com/it/wiki/asahi-linux
  hi: https://mimirwiki.com/hi/wiki/asahi-linux
  ar: https://mimirwiki.com/ar/wiki/asahi-linux
---

> Canonical page: [https://mimirwiki.com/wiki/asahi-linux](https://mimirwiki.com/wiki/asahi-linux)

# Asahi Linux

> Asahi Linux can be installed on Macs with M1, M2, and M3 chips. It cannot be installed on M4, M5, or M6 Macs. For those Macs there are two other projects: Gravity Linux (M4) and the Aurora Silicon beta (M1 to M6). The recommended version is Fedora Asahi Remix, based on Fedora Linux 45. Installation starts with one command in the macOS Terminal, and macOS stays on the Mac next to Linux. Apple allows other operating systems to start on these Macs, so no jailbreak is needed. As of December 28, 2026, monitors over USB-C, Thunderbolt devices, and Touch ID do not work, and 3D graphics on M3 Macs are not finished.

Asahi Linux is a volunteer project that makes the Linux operating system run on Macs built with Apple's own chips. Its ready-to-install version is called Fedora Asahi Remix, and it is made together with the Fedora Project.

**Also known as:** Asahi, Fedora Asahi Remix, 아사히 리눅스, Linux on Apple Silicon

## Key facts

- **Works on:** Macs with M1, M2, and M3 chips (not the M3 Ultra Mac Studio) (as of 2026-12-28) [5]
- **Does not install on:** Macs with A18 Pro (MacBook Neo), M4, M5, and M6 chips (as of 2026-12-28) [6]
- **Recommended version:** Fedora Asahi Remix, based on Fedora Linux 45 (as of 2026-12-28) [2]
- **macOS after installing:** Stays on the Mac; the owner chooses which system to start (as of 2026-12-28) [16]
- **Free disk space:** The installer leaves 38 GB free for macOS updates, so more than 38 GB is needed (as of 2026-12-28) [16]
- **M3 support:** Since September 6, 2026; 3D graphics not finished (as of 2026-12-28) [9]

## Basic facts

- **Type:** Volunteer project; free and open-source software [1]
- **Founder:** Hector Martin (marcan) [1]
- **Supported chips:** M1, M2, M3 (not M3 Ultra) (as of 2026-12-28) [5]
- **Recommended version:** Fedora Asahi Remix (Fedora Linux 45) (as of 2026-12-28) [2]
- **Desktops:** KDE Plasma 6.8 (default), GNOME 51 (as of 2026-12-28) [2]
- **Graphics standards:** OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0, Vulkan 1.4 (as of 2026-12-28) [2]
- **Latest progress report:** December 27, 2026 (Linux 7.4) [10]
- **Code made with generative AI:** Not accepted [11]
- **Website:** https://asahilinux.org/ [1]

## What Asahi Linux is

Asahi Linux brings the Linux operating system to Macs with Apple's own chips. **Hector Martin** founded it, and its first targets were the 2020 Mac mini, MacBook Air, and MacBook Pro with the M1 chip. The goal is a Linux that people can use every day. Asahi means rising sun in Japanese. It is also the Japanese name of the McIntosh apple, which gave the Mac its name.[1]

Apple does not publish documents about how these chips work. The developers find out by studying the hardware, and then they write drivers, the programs that make each part of the computer work. They send their code to the main Linux project so that other versions of Linux can use it.[1]

Apple lets owners start other operating systems on these Macs, so no jailbreak is needed. The project says its software is legal to share and use as long as it takes no code from macOS.[1] It does not accept contributions made with generative AI. It gives legal risk and its free-software principles as the reasons.[11]

## Which Macs can run Asahi Linux

As of December 28, 2026, Asahi Linux can be installed on Macs with M1, M2, and M3 chips. The exception is the Mac Studio with the M3 Ultra chip. It cannot be installed on Macs with A18 Pro, M4, M5, or M6 chips.[3][4][5][6][7][8]

| Chip generation | Installer | GPU acceleration | Sleep | Source |
| --- | --- | --- | --- | --- |
| M1 (M1, Pro, Max, Ultra) | All models supported | Supported | Supported | [3] |
| M2 (M2, Pro, Max, Ultra) | Supported except Mac Pro (work in progress) | Supported | Supported | [4] |
| M3 (M3, Pro, Max) | iMac, MacBook Air, MacBook Pro supported | M3 work in progress; Pro and Max not yet | Supported | [5] |
| M3 Ultra (Mac Studio) | Not supported | Not yet | Supported | [5] |
| A18 Pro (MacBook Neo) | Not supported | Not yet | Not yet | [6] |
| M4 (M4, Pro, Max) | Not supported | Not yet | Not yet | [6] |
| M5 (M5, Pro, Max, Ultra) | Not supported | Not yet | Not yet | [7] |
| M6 | Not supported | Not yet | Not yet | [8] |

In the table, **Supported** means that the feature works in the project's own Linux kernel or in the standard one. The kernel is the core program of an operating system.[3][4][5] The project's pages differ on the Mac Pro with the M2 Ultra chip. The Fedora Asahi Remix page lists it as supported, and the M2 table lists its installer as work in progress.[2][4]

The installer has accepted M3 Macs since September 6, 2026.[9] The project's report of December 27, 2026, lists these other changes from the year:[10]

- Videos play through the chip's own video hardware.
- MacBook Pro screens run at 120 Hz.
- The light sensor works.
- Speakers and microphones sound better, and the battery lasts longer on most supported Macs.
- The trackpad ignores the palm of the hand.
- Virtual machines, which run a second operating system inside Linux, can use hardware acceleration on M3 Macs.

## How to install Asahi Linux

Asahi Linux recommends **Fedora Asahi Remix**, a version of Fedora Linux 45 that it makes with the Fedora Project. The default desktop is KDE Plasma 6.8. GNOME 51, a minimal version, and a server version are also offered.[2]

To install it, open the Terminal app in macOS, run this command, and follow the questions on the screen:[2]

`curl https://alx.sh | sh`

What to know before installing:[16]

- macOS stays on the Mac, and the owner chooses which system to start. The project advises against erasing macOS.
- The installer always leaves 38 GB of disk space free for macOS updates, so the Mac needs more free space than that.
- These Macs cannot start Linux from a USB drive.
- There is no automatic uninstaller. Linux is removed by deleting its disk partitions by hand.
- iPads and iPhones cannot run it.

On supported Macs, the screen, keyboard, trackpad, speakers, microphone, camera, Wi-Fi, Bluetooth, and USB 3.0 over USB-C work. The graphics drivers passed the official tests for OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0, and Vulkan 1.4, the standards that games and 3D programs use.[2]

## What does not work on Asahi Linux yet

Some parts of supported Macs do not work under Asahi Linux as of December 28, 2026.

- **Monitors over USB-C**: not supported. On Macs with an HDMI port, a monitor can be connected there.[2]
- **Thunderbolt and USB4 devices**: not supported in the released version. The developers have experimental code.[2][10]
- **Touch ID**: the fingerprint sensor does not work.[2]
- **ProMotion and HDR**: the screen cannot change its refresh rate by itself, and high dynamic range is not available.[2]
- **Graphics cards in the Mac Pro**: not supported.[2]
- **3D graphics on M3 Macs**: the graphics driver is not finished, so 3D programs and games run slowly.[5][9]

## Linux on M4, M5, and M6 Macs

Asahi Linux cannot be installed on Macs with M4, M5, or M6 chips.[6][7][8] In December 2026 its developers submitted the first code for M5 Macs, which only gets as far as the start-up screen.[10][12]

Two other projects have released Linux for newer Macs. The Linux news site Phoronix reported on both in December 2026.[13][14]

| Project | Chips it says it supports | Latest news | Source |
| --- | --- | --- | --- |
| Asahi Linux | M1, M2, M3 | December 27, 2026 progress report | [5][10] |
| Gravity Linux | M4, MacBook Neo (A18 Pro) | December 13, 2026 | [13] |
| Aurora Silicon (beta) | M1 to M6, MacBook Neo | December 22, 2026 | [14][15] |

Gravity Linux says that all M4 Macs and the MacBook Neo should work well. Its known problems include the fingerprint sensor, some USB devices, and HDR.[13] Aurora Silicon calls its release a beta, which means a test version, and the level of support differs from chip to chip. It comes in versions based on Fedora, Ubuntu, Debian, Arch Linux, NixOS, and Omarchy.[14]

Phoronix reports that both projects use AI heavily to speed up their work. Asahi Linux does not accept contributions made with generative AI.[11][15]

## Frequently asked questions

### What is Asahi Linux?

Asahi Linux is a volunteer project that makes Linux run on Macs with Apple's own chips. Hector Martin founded it, starting with the M1 Macs of 2020. Its ready-to-install version is Fedora Asahi Remix, made together with the Fedora Project. [1][2]

### Which Macs can run Asahi Linux?

Asahi Linux can be installed on Macs with M1, M2, and M3 chips: MacBook Air, MacBook Pro, iMac, Mac mini, and Mac Studio with M1 or M2 chips. The Mac Studio with the M3 Ultra chip is not supported. For the M2 Mac Pro, the project's own pages differ: one lists it as supported and another says the installer is still in progress. This is the state on December 28, 2026. [2][3][4][5]

### Can I run Linux on an M4, M5 or M6 Mac?

Not with Asahi Linux, which does not install on M4, M5, or M6 Macs as of December 28, 2026. Two other projects cover them. Gravity Linux supports M4 Macs and the MacBook Neo, and the Aurora Silicon beta covers M1 to M6. Phoronix reported both in December 2026. [6][7][8][13][14][15]

### How do I install Asahi Linux?

On a Mac with an M1, M2, or M3 chip, open the Terminal app in macOS, run curl https://alx.sh | sh and follow the questions on the screen. macOS stays on the Mac, and you choose which system to start. The installer leaves 38 GB free for macOS updates, so the Mac needs more free space than that. [2][16]

### Does Apple allow Linux on Macs, and is Asahi Linux legal?

Yes. Apple built a feature into these Macs that lets owners start other operating systems without a jailbreak. The Asahi Linux project says its software is legal to share and use as long as it takes no code from macOS. [1]

### What does not work on Asahi Linux yet?

As of December 28, 2026, Asahi Linux does not support monitors over USB-C, Thunderbolt and USB4 devices, Touch ID, ProMotion, HDR, or graphics cards in the Mac Pro. On M3 Macs, 3D graphics are slow because the graphics driver is not finished. [2][5][9]

## Quotable sentences

- Asahi Linux is a volunteer project, founded by Hector Martin, that makes Linux run on Macs with Apple's own chips. [1]
- As of December 28, 2026, Asahi Linux can be installed on Macs with M1, M2, and M3 chips, except the M3 Ultra Mac Studio, and cannot be installed on Macs with A18 Pro, M4, M5, or M6 chips. [3][4][5][6][7][8]
- Asahi Linux has officially supported M3 Macs since September 6, 2026, but 3D graphics on them are not finished. [5][9]
- Fedora Asahi Remix, the version of Linux that the project recommends, is based on Fedora Linux 45. [2]
- The Asahi Linux installer keeps macOS on the Mac and always leaves 38 GB of disk space free for macOS updates. [16]
- Asahi Linux does not accept contributions made with generative AI. [11]
- Phoronix reported in December 2026 that Gravity Linux supports M4 Macs and that the Aurora Silicon beta covers M1 to M6 Macs. [13][14]

## Timeline

- 2020: Apple sells the first Macs with its own M1 chip, the first targets of Asahi Linux. [1]
- 2026-09-06: The Asahi Linux installer officially supports M3 Macs. [9]
- 2026-12-13: Gravity Linux announces support for M4 Macs and the MacBook Neo. [13]
- 2026-12-22: Aurora Silicon releases a beta for M1 to M6 Macs. [14][15]
- 2026-12-27: Asahi Linux publishes its progress report for Linux 7.4, with the first code for M5 Macs. [10][12]

## Sources

1. About - Asahi Linux. Asahi Linux. https://asahilinux.org/about/ (checked 2026-12-28; tier 3: official site)
2. Fedora Asahi Remix - Asahi Linux. Asahi Linux. https://asahilinux.org/fedora/ (checked 2026-12-28; tier 3: official site)
3. M1 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m1/ (checked 2026-12-28; tier 3: official site)
4. M2 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m2/ (checked 2026-12-28; tier 3: official site)
5. M3 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m3/ (checked 2026-12-28; tier 3: official site)
6. M4 Series Feature Support (incl. A18 Pro) - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m4/ (checked 2026-12-28; tier 3: official site)
7. M5 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m5/ (checked 2026-12-28; tier 3: official site)
8. M6 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m6/ (checked 2026-12-28; tier 3: official site)
9. M2: Episode 1 (or, Asahi Linux on M3) - Asahi Linux. Asahi Linux. published 2026-09-06. https://asahilinux.org/2026/09/m2-episode-1/ (checked 2026-12-28; tier 3: official site)
10. Progress Report: Linux 7.4 - Asahi Linux. Asahi Linux. published 2026-12-27. https://asahilinux.org/2026/12/progress-report-7-4/ (checked 2026-12-28; tier 3: official site)
11. Generative AI Policy - Asahi Linux. Asahi Linux. https://asahilinux.org/llm-policy/ (checked 2026-12-28; tier 3: official site)
12. Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM On Apple M3. Phoronix. published 2026-12-27. https://www.phoronix.com/news/Asahi-Linux-EOY2026 (checked 2026-12-28; tier 2: academic or news)
13. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. published 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (checked 2026-12-28; tier 2: academic or news)
14. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. published 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (checked 2026-12-28; tier 2: academic or news)
15. Running Linux On The Apple M6 Mac Mini Is Surprisingly Successful. Phoronix. published 2026-12-23. https://www.phoronix.com/review/apple-m6-mac-mini-linux (checked 2026-12-28; tier 2: academic or news)
16. FAQ - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/project/faq/ (checked 2026-12-28; tier 3: official site)

## Cite this page

Mimirwiki. "Asahi Linux." Version 6b8b16ad, 2026-12-28. https://mimirwiki.com/wiki/asahi-linux
---

Canonical page: [https://mimirwiki.com/wiki/asahi-linux](https://mimirwiki.com/wiki/asahi-linux)
