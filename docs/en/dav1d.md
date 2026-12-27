---
title: "dav1d (AV1 decoder)"
subtitle: "Open-source, cross-platform CPU decoder for the AV1 video format maintained by VideoLAN"
canonical_url: https://mimirwiki.com/wiki/dav1d
language: en
page_class: entity
revision_sha256: 974c909cc1b340f49c32fb6cd91218f0fe15e843bbe0a15d9a04cc99b2811dc3
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 17
alternates:
  md: https://mimirwiki.com/wiki/dav1d.md
  txt: https://mimirwiki.com/wiki/dav1d.txt
  json: https://mimirwiki.com/wiki/dav1d.json
  jsonld: https://mimirwiki.com/wiki/dav1d.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/dav1d
  ja: https://mimirwiki.com/ja/wiki/dav1d
  zh: https://mimirwiki.com/zh/wiki/dav1d
  es: https://mimirwiki.com/es/wiki/dav1d
  de: https://mimirwiki.com/de/wiki/dav1d
  fr: https://mimirwiki.com/fr/wiki/dav1d
  pt: https://mimirwiki.com/pt/wiki/dav1d
  ru: https://mimirwiki.com/ru/wiki/dav1d
  it: https://mimirwiki.com/it/wiki/dav1d
  hi: https://mimirwiki.com/hi/wiki/dav1d
  ar: https://mimirwiki.com/ar/wiki/dav1d
---

> Canonical page: [https://mimirwiki.com/wiki/dav1d](https://mimirwiki.com/wiki/dav1d)

# dav1d (AV1 decoder)

> dav1d is a free, open-source AV1 software decoder built by VideoLAN, VLC, and FFmpeg contributors with AOMedia support. It enables fast CPU-based AV1 playback in browsers such as Firefox and Chrome, media tools like VLC and FFmpeg, Android 12+ devices, and apps from Meta and Netflix. Release 1.6.0 ('Concorde', 2026-12-26) introduced a mostly lock-free scheduler, delivering about 40% faster 64-thread 1080p decoding in developer tests.

dav1d is an open-source, cross-platform software decoder for the AV1 video format developed by the VideoLAN, VLC, and FFmpeg communities with sponsorship from the Alliance for Open Media (AOMedia). The name is a recursive acronym for 'dav1d is an AV1 decoder'. Written in C99 and hand-tuned assembly, dav1d decodes AV1 video on general-purpose CPUs across desktop, mobile, and embedded devices when dedicated hardware decoding is unavailable. Version 1.6.0 ('Concorde'), released on 2026-12-26, overhauled the task scheduler to reduce thread contention on high-core-count processors.

**Also known as:** libdav1d, dav1d decoder

## Key facts

- **Latest release:** 1.6.0 ('Concorde'), 2026-12-26 (as of 2026-12-27) [1]
- **License:** BSD 2-Clause [4]
- **Language and build:** C99 and assembly; Meson and Ninja [4]
- **64-thread 1080p decoding in 1.6.0:** About 40% faster with the new scheduler (developer-measured) (as of 2026-12-26) [1]
- **Successor project:** dav2d (AV2 decoder, announced 2026-05-31) [12]

## Basic facts

- **Full name:** dav1d is an AV1 decoder [3]
- **Developers:** VideoLAN, VLC, and FFmpeg communities (AOMedia-sponsored) [3]
- **Initial announcement:** 2018-10-01 [3]
- **First official release:** 0.1.0 ('Gazelle'), 2018-12-11 [16]
- **Latest release:** 1.6.0 ('Concorde'), 2026-12-26 (as of 2026-12-27) [1]
- **Previous release:** 1.5.5 ('Sonic'), 2026-11-27 [2]
- **License:** BSD 2-Clause [4]
- **Written in:** C99 and SIMD assembly [4]
- **Build system:** Meson and Ninja [4]
- **Format coverage:** All AV1 features; 8, 10, and 12-bit; 4:2:0, 4:2:2, 4:4:4, monochrome [16]
- **Fixed vulnerability:** CVE-2024-1580 (fixed in 1.4.0) [2]

## Role of dav1d in AV1 video playback

dav1d decodes AV1, a royalty-free video codec published by the Alliance for Open Media, directly on a device's CPU.[3][5] VideoLAN president Jean-Baptiste Kempf introduced the project on 2018-10-01 writing that AV1's reference decoder was a research codebase with a lot to improve.[3] The communities behind VideoLAN, VLC, and FFmpeg built dav1d to be small, fast, properly threaded, and portable across operating systems and processor architectures.[3][4]

Many devices had no AV1 hardware decoder when the format appeared, and lower-priced phones in particular often still lack one, so browsers and video apps decode AV1 in software on the CPU.[5][8] dav1d supports the full AV1 specification, including 8-bit, 10-bit, and 12-bit color depths as well as 4:2:0, 4:2:2, 4:4:4, and monochrome profiles.[16] It is written in C99 with architecture-specific assembly optimizations, built with Meson and Ninja, and distributed under the permissive BSD 2-Clause license so both open-source and proprietary software can embed it.[3][4]

## Where dav1d is used

dav1d serves as the default or integrated software AV1 decoder across major web browsers, mobile operating systems, media frameworks, and streaming apps.[5][8][9] In a 2026-07-17 release post for version 1.5.4, developer Jean-Baptiste Kempf estimated that dav1d was "probably running on billions of devices".[15] AOMedia similarly lists Google Chrome, Safari, Mozilla Firefox, Microsoft Edge, Android, iOS, Windows, macOS, Linux, FFmpeg, and VLC among the platforms and tools that use the library.[5]

| Software or platform | Role of dav1d | Start or report date |
| --- | --- | --- |
| Mozilla Firefox | Default AV1 decoder on desktop (Windows, macOS, Linux) starting with Firefox 67 | May 2019[9] |
| Netflix Android app | Software AV1 playback supporting 10-bit streams | 2020-02-05[11] |
| Meta (Facebook and Instagram Reels) | AV1 decoder in the iOS and Android video player, chosen after benchmarking | 2023-02-21[10] |
| Android 12 and later | Delivered through the March 2024 Google Play system update; apps had to opt in at first | 2024-04-19 report[8] |
| Chrome, Safari, Firefox, Edge | Web browser AV1 playback (AOMedia overview) | 2026-04-29 overview[5] |
| VLC | AV1 playback (AOMedia overview) | 2026-04-29 overview[5] |
| FFmpeg | `libdav1d` decoder, enabled at build time with `--enable-libdav1d` | FFmpeg documentation, checked 2026-12-27[17] |

## Changes and performance in dav1d 1.6.0 Concorde

dav1d 1.6.0, codenamed 'Concorde', was released on 2026-12-26 as the first release of the Concorde series.[1][2] The release comprises 137 commits from 8 contributors, with more than 100 commits authored by Henrik Gramner.[1] Its central engineering change replaces the previous task scheduler with a mostly lock-free design that uses explicit memory ordering for progress tracking, a lock-free pending-task stack, no per-frame mutex, and thread wakeups sent only when work is ready.[1][2] According to the release announcement, those changes cut thread context switches to one-twentieth of the prior level at 64 threads.[1]

The update also builds loop filter masks in the reconstruction pass instead of the entropy-decoding pass, so the next frame can start earlier.[1][2] Block information kept between the two passes is now packed into 8, 16, or 24 bytes per block, which makes that buffer four times smaller.[1] Together with smaller palettes, loop filter levels, and probability tables, this lowered peak memory use at 1080p by 6% to 17% when frame threading (decoding several frames at once) is on, and made decoding 2% to 3% faster on an AMD Ryzen 7950X in the developers' tests.[1] Additional optimizations cover x86 AVX2 film grain, AArch64 film grain and high-bit-depth prediction/motion code, empty-mask loop filter skipping, CDEF skipping, and CLI argument handling.[2]

The speed gains below come from the dav1d developers, who decoded a 1080p clip before and after the new scheduler; Phoronix and Linuxiac reported the same figures.[1][6][7] With the old scheduler, decoding speed almost stopped rising after 12 threads and fell beyond 32.[1] The release post notes that other machines will give different numbers.[1]

| Thread count | Speed gain with the new scheduler (1080p clip) | Measured by |
| --- | --- | --- |
| 4 or 8 threads | About 2% to 3% faster | dav1d developers[1] |
| 32 threads | About 12% faster | dav1d developers[1] |
| 64 threads | About 40% faster, with 20 times fewer context switches | dav1d developers[1] |

## Release history of dav1d

Following its 2018-10-01 announcement, dav1d reached its first official release, 0.1.0 ('Gazelle'), on 2018-12-11 with full AV1 specification support up to 12-bit.[3][16] During the 'Sonic' 1.5.x branch, work focused largely on portability and newer instruction sets such as RISC-V, plus ongoing maintenance on ARM and x86.[15] Version 1.5.4 arrived on 2026-07-17 and 1.5.5 on 2026-11-27, immediately preceding 1.6.0 on 2026-12-26.[1][2][15]

As of 2026-12-27, the VideoLAN project page still listed 1.5.4 as the latest release, while the `NEWS` changelog in the source repository already covered 1.5.5 and 1.6.0.[2][4] Bug fixes in 1.6.0 also address spatial layer output, decoding error reporting, out-of-bounds accesses with negative strides, an x86-32 unaligned-stack crash, and rejection of oversized frame dimensions and invalid tile groups.[2]

## Security updates, rav1d, and successor dav2d

Complex video decoders process untrusted media streams and are closely tracked for memory-safety bugs.[14] CVE-2024-1580 described an integer overflow in dav1d triggered by videos with very large frame sizes, which could corrupt memory.[13] The dav1d changelog lists the fix in version 1.4.0, and the entry in the U.S. National Vulnerability Database (NVD) recommends upgrading past 1.4.0.[2][13] The CVSS 3.1 base scores on NVD differ by assessor: NIST rates the flaw 8.8 (High), and Google, which reported it, rates it 5.9 (Medium).[13]

Two related projects grew out of dav1d.[12][14] First, ISRG's Prossimo initiative and Immunant created **rav1d**, a memory-safe Rust port that translates dav1d's C code while reusing its existing hand-tuned assembly routines.[14] Second, on 2026-05-31, VideoLAN announced **dav2d**, a separate open-source decoder under the same BSD-style license for the successor AV2 video codec.[12] Kempf wrote in the 1.6.0 release post that most of the work now goes into dav2d, and that dav1d will stay because AV1 "will be there for a very long time".[1]

## Frequently asked questions

### What is dav1d?

dav1d is a free, open-source software decoder for the AV1 video format written in C99 and assembly by the VideoLAN, VLC, and FFmpeg communities with Alliance for Open Media sponsorship. It runs on CPUs under the BSD 2-Clause license to enable fast AV1 playback across desktops, phones, and apps. [3][4]

### Which programs and operating systems use dav1d?

dav1d is used in VLC, FFmpeg (through its `libdav1d` decoder), desktop Firefox (the default since Firefox 67 in May 2019), Android 12 and newer devices (since the March 2024 Google Play system update), Meta's Facebook and Instagram Reels apps, and the Netflix Android app. AOMedia also lists Chrome, Safari, Edge, iOS, Windows, macOS, and Linux. [5][8][9][10][11][17]

### How much faster is dav1d 1.6.0?

In the developers' own test on a 1080p clip, the new scheduler in dav1d 1.6.0 made decoding about 40% faster with 64 threads, about 12% faster with 32 threads, and 2% to 3% faster with 4 or 8 threads. Peak memory use with frame threading fell by 6% to 17% at 1080p. The developers note that other machines will give different numbers. [1]

### Can phones without an AV1 hardware decoder still play AV1 video?

Yes. A phone without an AV1 hardware decoder can decode AV1 on its CPU with a software decoder such as dav1d. Android 12 and newer devices received dav1d through the March 2024 Google Play system update, and 9to5Google reported that most of them can play at least 720p video at 30 frames per second this way, although apps had to opt in at first. [5][8]

### How does dav1d differ from dav2d?

dav1d decodes the AV1 video format finalized in 2018, while dav2d is a newer VideoLAN project announced on 2026-05-31 to decode AV2, the successor codec from the Alliance for Open Media. Both use a BSD-style open-source license, and dav1d remains maintained alongside dav2d development. [1][12]

## Quotable sentences

- dav1d is an open-source AV1 software decoder written in C99 and assembly under the BSD 2-Clause license. [4]
- dav1d 1.6.0 ('Concorde') was announced on 2026-12-26 with 137 commits from 8 contributors, over 100 of them by Henrik Gramner. [1]
- In the developers' test on a 1080p clip, the scheduler introduced in dav1d 1.6.0 was about 40% faster at 64 threads and caused 20 times fewer context switches. [1]
- dav1d 1.6.0 lowered peak memory use with frame threading by 6% to 17% at 1080p and made its block-information buffer four times smaller. [1]
- Firefox 67 enabled dav1d by default on Windows, macOS, and Linux desktops in May 2019. [9]
- Android 12 and newer devices received dav1d via the March 2024 Google Play system update, enabling 720p30 software decoding on most devices. [8]
- CVE-2024-1580, an integer overflow on very large AV1 frame sizes that dav1d fixed in version 1.4.0, has CVSS 3.1 scores of 8.8 from NIST and 5.9 from Google. [2][13]
- VideoLAN announced dav2d on 2026-05-31 as an open-source AV2 decoder continuing the work started with dav1d. [12]

## Timeline

- 2018-10-01: Jean-Baptiste Kempf publicly introduces dav1d on behalf of the VideoLAN, VLC, and FFmpeg communities. [3]
- 2018-12-11: First official release, dav1d 0.1.0 ('Gazelle'), ships with full AV1 specification support including 12-bit. [16]
- 2019-05: Firefox 67 enables dav1d as its default AV1 decoder on desktop platforms. [9]
- 2020-02-05: Netflix begins streaming 10-bit AV1 on Android using dav1d. [11]
- 2023-02-21: Meta details deploying dav1d as an app-level AV1 decoder for Facebook and Instagram Reels. [10]
- 2024-02-19: CVE-2024-1580, an integer overflow fixed in dav1d 1.4.0, is published on NVD. [2][13]
- 2024-04-19: 9to5Google reports dav1d rolling out to Android 12+ devices through the March 2024 Google Play system update. [8]
- 2024-09-09: ISRG Prossimo publishes the first technical write-up on rav1d, a Rust port of dav1d's C code. [14]
- 2026-05-31: VideoLAN announces dav2d, an open-source decoder for AV2. [12]
- 2026-07-17: dav1d 1.5.4 is released with RISC-V and ARM optimizations. [15]
- 2026-11-27: dav1d 1.5.5 ('Sonic') is released with CDEF and motion-vector optimizations. [2]
- 2026-12-26: dav1d 1.6.0 ('Concorde') launches with a mostly lock-free task scheduler. [1]

## Sources

1. dav1d 1.6.0 Concorde. Jean-Baptiste Kempf Blog. published 2026-12-26. https://jbkempf.com/blog/2026/dav1d-1.6.0/ (checked 2026-12-27; tier 3: official site)
2. NEWS. VideoLAN (GitHub mirror of dav1d). https://github.com/videolan/dav1d/blob/master/NEWS (checked 2026-12-27; tier 3: official site)
3. Introducing dav1d: a new AV1 decoder. Jean-Baptiste Kempf Blog. published 2018-10-01. https://jbkempf.com/blog/Introducing-dav1d/ (checked 2026-12-27; tier 3: official site)
4. dav1d is an AV1 decoder. VideoLAN. https://www.videolan.org/projects/dav1d.html (checked 2026-12-27; tier 3: official site)
5. What is dav1d - and Why it Matters. Alliance for Open Media. published 2026-04-29. https://aomedia.org/blog%20posts/What-is-dav1d-and-Why-it-Matters/ (checked 2026-12-27; tier 3: official site)
6. Dav1d 1.6 Released With Much Greater Scalability For Today's High Core Count CPUs. Phoronix. published 2026-12-27. https://www.phoronix.com/news/dav1d-1.6-Released (checked 2026-12-27; tier 2: academic or news)
7. VideoLAN Releases dav1d 1.6 With Faster AV1 Decoding. Linuxiac. published 2026-12-27. https://linuxiac.com/videolan-releases-dav1d-1-6-with-faster-av1-decoding/ (checked 2026-12-27; tier 2: academic or news)
8. Android adds new software-based AV1 decoder to most devices, YouTube uses it. 9to5Google. published 2024-04-19. https://9to5google.com/2024/04/19/android-av1-software-decoder/ (checked 2026-12-27; tier 2: academic or news)
9. Firefox brings you smooth video playback with the world's fastest AV1 decoder. Mozilla Hacks. published 2019-05-23. https://hacks.mozilla.org/2019/05/firefox-brings-you-smooth-video-playback-with-the-worlds-fastest-av1-decoder/ (checked 2026-12-27; tier 3: official site)
10. How Meta brought AV1 to Reels. Engineering at Meta. published 2023-02-21. https://engineering.fb.com/2023/02/21/video-engineering/av1-codec-facebook-instagram-reels/ (checked 2026-12-27; tier 3: official site)
11. Netflix Now Streaming AV1 on Android. Netflix TechBlog. published 2020-02-05. https://netflixtechblog.com/netflix-now-streaming-av1-on-android-d5264a515202 (checked 2026-12-27; tier 3: official site)
12. Let dav2d be. Jean-Baptiste Kempf Blog. published 2026-05-31. https://jbkempf.com/blog/2026/dav2d/ (checked 2026-12-27; tier 3: official site)
13. CVE-2024-1580 Detail. NIST National Vulnerability Database. published 2024-02-19. https://nvd.nist.gov/vuln/detail/CVE-2024-1580 (checked 2026-12-27; tier 1: government or public registry)
14. Porting C to Rust for a Fast and Safe AV1 Media Decoder. ISRG Prossimo. published 2024-09-09. https://www.memorysafety.org/blog/porting-c-to-rust-for-av1/ (checked 2026-12-27; tier 3: official site)
15. dav1d 1.5.4. Jean-Baptiste Kempf Blog. published 2026-07-17. https://jbkempf.com/blog/2026/dav1d-1.5.4/ (checked 2026-12-27; tier 3: official site)
16. First release of dav1d, the AV1 decoder. Jean-Baptiste Kempf Blog. published 2018-12-11. https://jbkempf.com/blog/First-release-of-dav1d/ (checked 2026-12-27; tier 3: official site)
17. FFmpeg Codecs Documentation (libdav1d). FFmpeg. https://ffmpeg.org/ffmpeg-codecs.html (checked 2026-12-27; tier 3: official site)

## Cite this page

Mimirwiki. "dav1d (AV1 decoder)." Version 974c909c, 2026-12-27. https://mimirwiki.com/wiki/dav1d
---

Canonical page: [https://mimirwiki.com/wiki/dav1d](https://mimirwiki.com/wiki/dav1d)
