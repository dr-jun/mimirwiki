---
title: "Ladybird (Web Browser)"
subtitle: "Independent open-source web browser built from scratch by the non-profit Ladybird Browser Initiative, in public alpha since November 23, 2026"
canonical_url: https://mimirwiki.com/wiki/ladybird-browser
language: en
page_class: entity
revision_sha256: f42525b42a815c556874e72aa4b635848fed5deb3a919ee40a00ac36b1deb3c5
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/ladybird-browser.md
  txt: https://mimirwiki.com/wiki/ladybird-browser.txt
  json: https://mimirwiki.com/wiki/ladybird-browser.json
  jsonld: https://mimirwiki.com/wiki/ladybird-browser.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/ladybird-browser
  ja: https://mimirwiki.com/ja/wiki/ladybird-browser
  zh: https://mimirwiki.com/zh/wiki/ladybird-browser
  es: https://mimirwiki.com/es/wiki/ladybird-browser
  de: https://mimirwiki.com/de/wiki/ladybird-browser
  fr: https://mimirwiki.com/fr/wiki/ladybird-browser
  pt: https://mimirwiki.com/pt/wiki/ladybird-browser
  ru: https://mimirwiki.com/ru/wiki/ladybird-browser
  it: https://mimirwiki.com/it/wiki/ladybird-browser
  hi: https://mimirwiki.com/hi/wiki/ladybird-browser
  ar: https://mimirwiki.com/ar/wiki/ladybird-browser
---

> Canonical page: [https://mimirwiki.com/wiki/ladybird-browser](https://mimirwiki.com/wiki/ladybird-browser)

# Ladybird (Web Browser)

> Originally started inside SerenityOS and spun out as an independent project in 2024, Ladybird shipped its first public rolling alpha for macOS and Linux on November 23, 2026 under the BSD-2-Clause license. Funded by donations and sponsorships with no default search deals or crypto tokens, it reached roughly 10,000 daily users and 3,762 feedback reports in its first eight days. Release 2026.52.0 (December 22, 2026) added resizable extension sidebars, native messaging, Bitwarden autofill lists, HTTP authentication prompts, Microsoft Teams call support, and idle JavaScript garbage collection raising Speedometer 3 by about 3%.

Ladybird is a free, open-source web browser built on an independent engine written from scratch rather than forked from Chromium, Gecko, or WebKit, backed by the US 501(c)(3) non-profit Ladybird Browser Initiative.

**Also known as:** Ladybird, Ladybird Browser, Ladybird Browser Initiative

## Key facts

- **Developer & Governance:** Ladybird Browser Initiative (US 501(c)(3) non-profit) [1]
- **License:** BSD-2-Clause [4]
- **Public Alpha Launch:** November 23, 2026 (macOS and Linux) [6]
- **Latest Alpha Release:** 2026.52.0 (December 22, 2026) (as of 2026-12-26) [3]
- **GitHub Traction:** 72,822 stars, 3,515 forks (as of December 26, 2026) (as of 2026-12-26) [4]
- **Funding Model:** Donations and sponsorships only; no search deals or crypto tokens [5]

## Basic facts

- **Category:** Independent web browser & engine [5]
- **Origin:** Spun out from SerenityOS in 2024 [1]
- **Organization:** Ladybird Browser Initiative (501(c)(3) non-profit) [5]
- **License:** BSD-2-Clause [4]
- **Platforms:** macOS and Linux (no Windows or mobile build yet) [1]
- **Current Release:** 2026.52.0 (alpha), December 22, 2026 [3]
- **Early Alpha Usage:** ~10,000 daily users (auto-update checks, Nov 30, 2026) [7]
- **Repository:** github.com/LadybirdBrowser/ladybird [4]

## Independent engine, origin, and non-profit governance

Ladybird is a cross-platform web browser written from scratch without forking Chromium, Gecko, or WebKit.[5] It originated as the web viewer inside the SerenityOS hobby operating system before spinning out as an independent project in 2024.[1][5] Following that split, Ladybird began using third-party libraries for standard tasks such as image and audio decoding rather than writing every dependency internally.[5]

The project is backed by the **Ladybird Browser Initiative**, a US 501(c)(3) non-profit funded entirely through donations and corporate sponsorships.[1][5] Its official site states that it accepts no default search deals, crypto tokens, or other forms of user monetization.[5] In the November 2026 newsletter, the initiative welcomed Lovable as a Gold sponsor and Polar as a Silver sponsor.[7] As of December 26, 2026, its `BSD-2-Clause` GitHub repository held **72,822 stars** and **3,515 forks**.[4]

## November 23, 2026 public alpha and first-week telemetry

On November 23, 2026, Andreas Kling announced Ladybird's first downloadable public alpha builds for **macOS and Linux** on a rolling auto-update channel, eliminating the earlier requirement to compile from source.[1][6] Kling noted plainly that alpha builds will break on some sites and crash occasionally, and warned that "we make no promises about security today," inviting researchers to report vulnerabilities directly.[6] Crash reports are displayed locally so users can inspect them before choosing whether to send them, and the browser supports WebDriver and the Firefox DevTools protocol for developers.[6][7]

In the project's November 30, 2026 newsletter, Ladybird reported approximately **10,000 daily users** based on auto-update checks.[7] During the first eight days, users submitted **3,762 Feedback reports**, comprising **2,315 broken-site reports** (across nearly 1,200 distinct sites, led by YouTube, Google, Twitch, GitHub, and X) and **1,447 crash reports** (around 420 signatures), with roughly one quarter already resolved.[7] Two thirds of those reports came from Linux, spanning **33 distributions**, **14 desktop environments**, **69 kernel versions**, **92 graphics driver builds**, and **186 GPU models**.[7]

## Release 2026.52.0 (December 22, 2026) key changes

Released on December 22, 2026, `2026.52.0 (alpha)` expanded extension APIs, desktop UI controls, and web compatibility across macOS and Linux.[2][3]

| Area | Verified PRs | Summary of change |
| --- | --- | --- |
| Extensions | `#18670`, `#18949` | Resizable extension sidebar that persists across tab switches; opt-in extensions in private windows (off by default) [3] |
| Extensions | `#19127`, `#19060`, `#18952`, `#18843`, `#19062` | Native messaging with local apps, keyboard shortcuts, new-tab replacement, online account sign-in, and installation of older unsigned `addons.mozilla.org` extensions [3] |
| Password manager autofill | `#19053` | Bitwarden autofill suggestions appear in a list below login fields [3] |
| User interface | `#18036`, `#18112`, `#19486` | HTTP authentication username/password prompts, `<datalist>` form suggestions, and `about:bookmarks` multi-select with folder dragging [3] |
| Address bar & IDN | `#19088`, `#19076`, `#17678`, `#19050`, `#18608` | Single-visit autocomplete, local network device opening, native-script IDNs (unless confusable), click-to-zoom images, and updated app icon [3] |
| Web compatibility | `#19144` | Microsoft Teams calls can now be joined [3] |
| Rendering & sites | `#16396`, `#18476`, `#19227`, `#19398`, `#18915`, `#18415`, `#18689`, `#18540`, `#18694`, `#19047`, `#18698` | SVG markers and `<animateTransform>`, `shape-outside`, `text-autospace`, CSS `ident()`/`random-item()`/`revert-rule`, fixes for Google Store, GitLab merge requests, espn.com, Yahoo search, and false devtools-detection blocks [3] |

## Performance, stability, and security hardening in 2026.52.0

Release `2026.52.0` introduced incremental and idle JavaScript garbage collection (`#19270`, `#19419`), which the release notes report raises its **Speedometer 3 score by about 3%**.[3] Disabling the spare pre-launched tab process by default (`#18450`) saves about **15 MB** of memory (with a setting to restore it), while `#18792`, `#19299`, `#19154`, and `#19202` reuse open connections, cut Linux tab memory, and speed up View Page Source on minified scripts.[3]

Stability fixes resolved Chrome participant video freezes on calls such as Google Meet (`#19200`), Linux launch crashes on non-UTF-8 font filenames (`#19414`), crashes on certain ARM Linux phones and boards (`#19450`), and macOS graphics-process crashes (`#19455`, `#19089`).[3] Security and privacy updates cleared session cookies on restart unless tabs are restored (`#18666`), stopped web processes from spoofing cross-site `blob:` URLs (`#19496`), blocked unauthorized cookie-change leaks in sandboxed pages (`#19493`), and extended Content Security Policy enforcement to prefetches (`#19485`).[3]

## Limitations and unconfirmed items

Despite rapid iteration, Ladybird remains an early alpha. There is no Windows build yet (planned for later), no mobile app, and no DRM media playback for services such as Netflix.[1] The `browsers.to` overview notes that independent tests placed Ladybird well under half of Chrome's Speedometer score and lists no built-in password manager or cross-device sync.[1] Note that `browsers.to`'s summary still states Ladybird lacks extensions, whereas the rolling `2026.52.0` release notes document expanding WebExtension APIs.[1][3]

For third-party password managers, `2026.52.0` explicitly verifies Bitwarden autofill suggestion support (`#19053`), while **1Password** integration is not mentioned in the `2026.52.0` release notes and remains unconfirmed.[3] Independent verification of the project-reported ~3% Speedometer 3 gain and broad real-world web-app compatibility are likewise unconfirmed.[3]

## Frequently asked questions

### Is Ladybird based on Chromium, Firefox Gecko, or WebKit?

No. Ladybird is built on an independent browser engine written from scratch, originally started inside SerenityOS and spun out into its own project in 2024. [1][5]

### How is Ladybird funded?

It is operated by the Ladybird Browser Initiative, a US 501(c)(3) non-profit funded solely by donations and sponsorships, with no default search deals, crypto tokens, or user monetization. [1][5][7]

### Is Ladybird ready to replace a daily browser for security and Windows users?

No. As of December 2026 it is a macOS and Linux alpha with no Windows build, no mobile app, no DRM streaming such as Netflix, and an explicit founder warning that it makes no promises about security yet. [1][6]

### What major features arrived in Ladybird 2026.52.0?

The December 22, 2026 release added resizable extension sidebars, opt-in private-window extensions, native messaging, HTTP auth prompts, <datalist> suggestions, Bitwarden autofill lists (#19053), Microsoft Teams call support (#19144), and idle JS cleanup improving Speedometer 3 by about 3% (#19270, #19419). [2][3]

### Does Ladybird 2026.52.0 confirm support for 1Password?

No. The 2026.52.0 release notes confirm Bitwarden autofill suggestion support (#19053), but do not mention 1Password, so 1Password integration remains unconfirmed. [3]

## Quotable sentences

- Ladybird uses a browser engine written from scratch rather than forked from Chromium, Gecko, or WebKit, backed by the US 501(c)(3) non-profit Ladybird Browser Initiative. [1][5]
- The project launched rolling public alpha builds for macOS and Linux on November 23, 2026 under the BSD-2-Clause license, while noting it makes no security promises yet. [4][6]
- In its first eight days of alpha, Ladybird logged about 10,000 daily users (by auto-update checks) and 3,762 user-submitted feedback reports (2,315 broken sites, 1,447 crashes). [7]
- Release 2026.52.0 (December 22, 2026) added Bitwarden autofill suggestion lists (#19053), Microsoft Teams call support (#19144), and idle JavaScript cleanup raising Speedometer 3 by about 3% (#19270, #19419). [2][3]
- As of December 2026, Ladybird lacks a Windows build, mobile app, and DRM playback for services like Netflix, and 1Password support is not listed in the 2026.52.0 release notes. [1][3]

## Timeline

- 2024: Ladybird splits off from SerenityOS to become an independent open-source browser project. [1][5]
- 2026-11-23: Andreas Kling launches Ladybird's rolling public alpha builds for macOS and Linux. [1][6]
- 2026-11-30: November newsletter reports ~10,000 daily users, 3,762 first-eight-day feedback reports, and new sponsors Lovable and Polar. [7]
- 2026-12-22: Ladybird releases 2026.52.0 (alpha) with extension sidebars, Bitwarden autofill lists, Microsoft Teams call support, and ~3% Speedometer 3 gain from idle JS cleanup. [2][3]

## Sources

1. Ladybird Browser: Features, Privacy & Review. browsers.to. https://browsers.to/ladybird (checked 2026-12-26; tier 2: academic or news)
2. Ladybird Release Notes - December 2026 Latest Updates. Releasebot. published 2026-12-23. https://releasebot.io/updates/ladybirdbrowser (checked 2026-12-26; tier 2: academic or news)
3. Ladybird 2026.52.0 (alpha). GitHub. published 2026-12-22. https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.52.0 (checked 2026-12-26; tier 3: official site)
4. LadybirdBrowser/ladybird repository. GitHub. https://github.com/LadybirdBrowser/ladybird (checked 2026-12-26; tier 3: official site)
5. Ladybird: A truly independent web browser. Ladybird Browser Initiative. https://ladybird.org/ (checked 2026-12-26; tier 3: official site)
6. Ladybird is now in alpha. Ladybird Browser Initiative. published 2026-11-23. https://ladybird.org/posts/alpha/ (checked 2026-12-26; tier 3: official site)
7. This Month in Ladybird (November 2026). Ladybird Browser Initiative. published 2026-11-30. https://ladybird.org/newsletter/2026-11-30/ (checked 2026-12-26; tier 3: official site)

## Cite this page

Mimirwiki. "Ladybird (Web Browser)." Version f42525b4, 2026-12-26. https://mimirwiki.com/wiki/ladybird-browser
---

Canonical page: [https://mimirwiki.com/wiki/ladybird-browser](https://mimirwiki.com/wiki/ladybird-browser)
