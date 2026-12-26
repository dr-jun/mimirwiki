---
title: "Tokamak (KDE Plasma Design Proposal)"
subtitle: "Personal visual design proposal for KDE Plasma and KDE apps by Niccolò Venerandi, not an official KDE decision or roadmap"
canonical_url: https://mimirwiki.com/wiki/kde-tokamak
language: en
page_class: entity
revision_sha256: c37252dea39e08637b0e36af2491861a032a635cd515f626313d8d0439c1acd9
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/kde-tokamak.md
  txt: https://mimirwiki.com/wiki/kde-tokamak.txt
  json: https://mimirwiki.com/wiki/kde-tokamak.json
  jsonld: https://mimirwiki.com/wiki/kde-tokamak.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/kde-tokamak
  ja: https://mimirwiki.com/ja/wiki/kde-tokamak
  zh: https://mimirwiki.com/zh/wiki/kde-tokamak
  es: https://mimirwiki.com/es/wiki/kde-tokamak
  de: https://mimirwiki.com/de/wiki/kde-tokamak
  fr: https://mimirwiki.com/fr/wiki/kde-tokamak
  pt: https://mimirwiki.com/pt/wiki/kde-tokamak
  ru: https://mimirwiki.com/ru/wiki/kde-tokamak
  it: https://mimirwiki.com/it/wiki/kde-tokamak
  hi: https://mimirwiki.com/hi/wiki/kde-tokamak
  ar: https://mimirwiki.com/ar/wiki/kde-tokamak
---

> Canonical page: [https://mimirwiki.com/wiki/kde-tokamak](https://mimirwiki.com/wiki/kde-tokamak)

# Tokamak (KDE Plasma Design Proposal)

> Published on December 24, 2026 by KDE developer Niccolò Venerandi as a personal proposal for community feedback, Tokamak outlines a cohesive visual system built around four materials (Pastel, Frost, Glaze, and Veil), critically damped spring motion, and CSS-based styling through Union. The release includes a design specification, mockups covering 47 application windows and 29 Plasma screens in light and dark schemes, and an 8.5 GB KDE Linux test ISO. Tokamak has not been adopted by KDE, and its modified branches have not been submitted to upstream KDE projects.

Tokamak is a personal visual design proposal for KDE Plasma and KDE applications published on December 24, 2026 by KDE developer and visual designer Niccolò Venerandi. It is not an official KDE decision, approved roadmap, or submitted upstream change.

**Also known as:** KDE Tokamak, Tokamak style, Tokamak design system

## Key facts

- **Author:** Niccolò Venerandi (KDE developer & visual designer) [1]
- **Status:** Personal proposal; not an official KDE decision or plan; branches not submitted upstream (as of 2026-12-26) [1]
- **Published:** December 24, 2026 [1]
- **Mockups & Test Image:** 47 app windows, 29 Plasma screens (light/dark), 8.5 GB KDE Linux test ISO [4]
- **Core Materials:** Pastel, Frost, Glaze, and Veil [1]
- **Key Stack:** Union (CSS Qt styling), KWin (focusveil), Qt Wayland patches [1]

## Basic facts

- **Type:** Personal visual design proposal (not official KDE policy) [1]
- **Author:** Niccolò Venerandi (Niccolò Vé) [2]
- **Target Environment:** KDE Plasma and KDE applications [1]
- **Publication Date:** December 24, 2026 [1]
- **Design Materials:** Pastel (with Wells), Frost, Glaze, Veil [5]
- **Motion Model:** Critically damped springs (25% gesture threshold) [1]
- **Upstream Status:** Not submitted to upstream KDE repositories [2]
- **Test ISO:** KDE Linux-based live image (8.5 GB) [4]

## Tokamak overview and personal proposal status

On December 24, 2026, KDE developer and visual designer Niccolò Venerandi (also credited as Niccolò Vé) published Tokamak, a comprehensive visual style concept covering KDE Plasma and KDE applications.[1][2] Venerandi explicitly emphasized in the announcement that Tokamak is his personal proposal and opinion, not a KDE decision or an official roadmap.[1]

Alongside the written specification, the proposal includes mockups for **47 application windows** and **29 Plasma screens** in both light and dark color schemes, plus a bootable KDE Linux test ISO reported at 8.5 GB.[1][4] As reported by Phoronix on December 24, 2026, the code branches containing the Tokamak modifications had not been submitted to upstream KDE projects yet, leaving the project in a feedback and experimentation stage.[2]

## Four materials: Pastel, Frost, Glaze, and Veil

Tokamak builds desktop and application surfaces out of four defined materials, each tied to a specific interface role.[1][5]

| Material | Role | Visual behavior |
| --- | --- | --- |
| **Pastel** | Persistent, non-interactive surfaces (window content, sidebars) | Solid and fully opaque for maximum readability, tinted slightly with the wallpaper accent color; recessed **Wells** group elements one step deeper [1][5] |
| **Frost** | Transient or overlapping chrome (popups, menus, tooltips, dialogs, panels, notifications, OSDs) | Blurred translucent backdrop with saturation, brightness, and contrast adjustment plus a 90% opaque tint for legibility over light or dark backgrounds [1][5] |
| **Glaze** | Directly interactive controls (buttons, list items, menu items, tabs, toggles) | Edge-lit from the pointer position using a `border-image-proximity` distance property; neighboring buttons subtly catch nearby light [1] |
| **Veil** | Focus separation behind active windows, open menus, or modal dialogs | Blurs and desaturates surrounding content via the `focusveil` KWin effect, applying 2 px blur near the edge and tapering across 200 px (`backdrop-filter: blur(2px) saturate(88%)`) [1][4] |

## Spring motion, gestures, and iconography

Tokamak replaces linear easing transitions with **critically damped springs** that settle smoothly without overshoot or bouncing.[1][5] When a target changes mid-animation, such as clicking a launcher again while it is still opening, the spring redirects continuously from its current position and velocity.[1][5]

View transitions move outgoing and incoming views by **72 px**, with the outgoing view fading during the first two-thirds of the motion.[5] Two-axis movements lead with the vertical axis for **60%** of the duration by default and swap the leading axis in reverse so elements trace the same arc back.[1][5] Touchpad and touch gestures commit once past **25%** of the distance, while a fast flick completes the transition from any point.[1][5] Independent coverage by Linux und Ich also noted redesigned file icons and flatter panels compared with Breeze, without shipping a custom wallpaper.[3]

## Union, KWin, Wayland patches, and side-by-side testing

Rather than implementing Tokamak purely as ad hoc theme effects, Venerandi built it across three core layers.[1]

- **Union**: A CSS-based Qt styling engine that reads web-style stylesheets to render both Qt Widgets and Qt Quick interfaces, including the new `border-image-proximity` property used by Glaze.[1]
- **KWin**: Introduces the `org_kde_plasma_surface_effects_v1` protocol so individual windows can request per-surface blur, saturation, contrast, and brightness with smooth rounded corners, alongside the `focusveil` effect for Veil backdrops.[1]
- **Qt Wayland**: Adds patches fixing menu positioning and combo boxes that previously closed immediately when opened as separate Wayland popup windows, allowing KWin to blur behind Qt Quick menus.[1]

Users who do not want to boot the standalone KDE Linux ISO can examine the unofficial community script `o-abuawad/tokamak-session`, which extracts Tokamak into `/opt/tokamak` as a separate session without modifying `/usr` or flashing a USB drive.[3][6] Its repository states that the MIT license covers only the installer scripts and documentation, not the Tokamak assets.[6] In testing on Arch Linux with Plasma 6.8.4, Linux und Ich noted that the script required a small fix on the current ISO to avoid KWin crashes.[3]

## Adoption status and unconfirmed plans

Tokamak remains a community discussion proposal, not an approved successor to KDE's Breeze theme.[1][2][4] Because the modified code branches have not been submitted upstream, there is no confirmed release version, adoption timeline, or guarantee that individual components such as `focusveil`, `org_kde_plasma_surface_effects_v1`, or the CSS-driven styling rules will enter KDE Plasma as presented.[2]

How the KDE community responds to the design trade-offs, hardware blur performance, and compatibility with third-party applications remains open for feedback in 2027.[2]

## Frequently asked questions

### Is Tokamak an official KDE Plasma redesign or roadmap?

No. Tokamak is a personal visual design proposal published by KDE developer Niccolò Venerandi for community discussion, not an official KDE decision, plan, or approved replacement for Breeze. [1][2][3]

### Have Tokamak's code changes been merged into KDE?

No. As of December 24, 2026, the modified Tokamak branches had not even been submitted to upstream KDE projects yet, and there is no confirmed adoption timeline. [2]

### What are the four materials in Tokamak?

They are Pastel (opaque surfaces for persistent content and sidebars), Frost (blurred translucent chrome with a 90% opaque tint for menus, dialogs, and panels), Glaze (pointer-lit interactive elements), and Veil (a KWin focusveil effect that blurs and desaturates content behind active windows or open menus). [1][4][5]

### How do Tokamak's animations and gestures behave?

Tokamak uses critically damped springs that do not bounce or overshoot and can redirect smoothly mid-motion; transitions shift views by 72 px, gestures commit past 25% of travel, and quick flicks complete from any distance. [1][5]

### How can users try Tokamak without replacing their operating system?

Users can boot the 8.5 GB KDE Linux live test ISO or use the unofficial MIT-licensed tokamak-session script to install it into /opt/tokamak alongside an existing Plasma setup, though Linux und Ich noted a small fix was needed on the current ISO to prevent KWin crashes. [3][4][6]

## Quotable sentences

- Tokamak is Niccolò Venerandi's personal visual design proposal for KDE Plasma and KDE apps, not an official KDE decision or roadmap. [1][3][4]
- The December 24, 2026 publication includes mockups of 47 application windows and 29 Plasma screens in light and dark modes alongside an 8.5 GB KDE Linux test ISO. [1][4]
- Tokamak defines four interface materials: Pastel (opaque with subtle wallpaper tint and recessed Wells), Frost (blurred translucent surfaces with a 90% opaque tint), Glaze (pointer-lit interactive controls), and Veil (focusveil backdrop blur and desaturation). [1][4][5]
- Implementation spans Union CSS styling for Qt Widgets and Qt Quick, KWin protocols (org_kde_plasma_surface_effects_v1 and focusveil), and Qt Wayland popup patches. [1]
- As of December 24, 2026, the Tokamak code branches had not been submitted to upstream KDE projects. [2]

## Timeline

- 2026-12-24: Niccolò Venerandi publishes the Tokamak personal design proposal, specification, 47 app and 29 Plasma mockups, and a KDE Linux test ISO. [1][2][4][5]
- 2026-12-24: Phoronix reports on Tokamak and notes that the modified branches have not been submitted to upstream KDE projects. [2]
- 2026-12-25: Linux und Ich and OpenNET cover the proposal, including testing via the unofficial tokamak-session side-by-side installer. [3][4][6]

## Sources

1. A proposal for a new KDE design system. The Libre News. published 2026-12-24. https://thelibre.news/a-proposal-for-a-new-kde-styling-system/ (checked 2026-12-26; tier 2: academic or news)
2. New "Tokamak" Visual Style Shown For KDE Plasma. Phoronix. published 2026-12-24. https://www.phoronix.com/news/KDE-Tokamak-Design-Style (checked 2026-12-26; tier 2: academic or news)
3. KDE Tokamak: Try the New Plasma Design Without Reinstalling. Linux und Ich. published 2026-12-25. https://linuxundich.de/en/kde-tokamak-plasma-design-try/ (checked 2026-12-26; tier 2: academic or news)
4. Для KDE Plasma предложен визуальный стиль Tokamak. OpenNET. published 2026-12-25. https://opennet.ru/opennews/art.shtml?num=67011 (checked 2026-12-26; tier 2: academic or news)
5. Tokamak design specification. nicco.love. https://nicco.love/tokamak/design/ (checked 2026-12-26; tier 3: official site)
6. o-abuawad/tokamak-session. GitHub. https://github.com/o-abuawad/tokamak-session (checked 2026-12-26; tier 3: official site)

## Cite this page

Mimirwiki. "Tokamak (KDE Plasma Design Proposal)." Version c37252de, 2026-12-26. https://mimirwiki.com/wiki/kde-tokamak
---

Canonical page: [https://mimirwiki.com/wiki/kde-tokamak](https://mimirwiki.com/wiki/kde-tokamak)
