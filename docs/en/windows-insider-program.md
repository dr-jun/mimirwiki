---
title: "Windows Insider Program"
subtitle: "Microsoft's public pre-release testing and feedback program for upcoming Windows builds"
canonical_url: https://mimirwiki.com/wiki/windows-insider-program
language: en
page_class: entity
revision_sha256: 7d0473dd74988cc46699e11ca771786076ccbf0ca69a6840077572e793d70213
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/windows-insider-program.md
  txt: https://mimirwiki.com/wiki/windows-insider-program.txt
  json: https://mimirwiki.com/wiki/windows-insider-program.json
  jsonld: https://mimirwiki.com/wiki/windows-insider-program.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/windows-insider-program
  ja: https://mimirwiki.com/ja/wiki/windows-insider-program
  zh: https://mimirwiki.com/zh/wiki/windows-insider-program
  es: https://mimirwiki.com/es/wiki/windows-insider-program
  de: https://mimirwiki.com/de/wiki/windows-insider-program
  fr: https://mimirwiki.com/fr/wiki/windows-insider-program
  pt: https://mimirwiki.com/pt/wiki/windows-insider-program
  ru: https://mimirwiki.com/ru/wiki/windows-insider-program
  it: https://mimirwiki.com/it/wiki/windows-insider-program
  hi: https://mimirwiki.com/hi/wiki/windows-insider-program
  ar: https://mimirwiki.com/ar/wiki/windows-insider-program
---

> Canonical page: [https://mimirwiki.com/wiki/windows-insider-program](https://mimirwiki.com/wiki/windows-insider-program)

# Windows Insider Program

> The Windows Insider Program distributes pre-release Windows 11 builds through Microsoft's Settings app across channels such as Beta, Experimental, Release Preview, and Experimental (Future Platforms), tracked on Microsoft Learn's Flight Hub. Features often deploy gradually via Controlled Feature Rollout and may change or be removed before retail release. On December 4, 2026, Microsoft released five builds across 26H2, 26H1, and Future Platforms, including an RDMA over USB4 developer preview.

The Windows Insider Program is a public testing program operated by Microsoft that lets registered users and IT administrators preview pre-release Windows builds across tiered channels and submit diagnostic feedback before general release.

**Also known as:** Windows Insider Preview, Windows Insiders

## Key facts

- **Operator:** Microsoft [3]
- **Enrollment Requirement:** Licensed Windows 11 + Microsoft or work account [3]
- **26H2 Builds (2026-12-04):** Beta 26320.10137 / Experimental 26340.10147 (as of 2026-12-04) [1]
- **26H1 Builds (2026-12-04):** Beta 28020.3711 / Experimental 28120.3722 (as of 2026-12-04) [1]
- **Future Platforms Build:** 29716.1001 (not tied to a retail release) (as of 2026-12-04) [4]

## Basic facts

- **Operator:** Microsoft Corporation [3]
- **Target OS:** Windows 11 (pre-release preview builds) [3]
- **Enrollment Path:** Settings > Windows Update > Windows Insider Program [3]
- **Build Tracker:** Flight Hub (learn.microsoft.com) [2]
- **Feedback Tool:** Feedback Hub (WIN + F) [4]
- **Rollout Mechanism:** Controlled Feature Rollout (gradual) [7]
- **26H2 Enablement Base:** Built atop Windows 11 25H2 (Build 26200) [2]
- **Latest Flight Date:** 2026-12-04 (as of 2026-12-06) [1]

## Program Enrollment and Channel Structure

Users join the Windows Insider Program by registering a Microsoft account (or a work account for Windows Insider Program for Business), enabling optional diagnostic data on a licensed Windows 11 PC, and selecting a channel under Settings > Windows Update > Windows Insider Program.[3] Switching between channels later can require a clean Windows installation.[3]

Microsoft's Flight Hub dashboard tracks builds across parallel tracks: Beta and Experimental channels for Windows 11 version 26H2 (delivered atop 25H2 Build 26200 via an enablement package incrementing to 26320 for Beta and 26340 for Experimental), dedicated 26H1 tracks (28020 Beta and 28120 Experimental), Release Preview (RP), and Experimental (Future Platforms) builds (297xx series) that are explicitly not aligned to any specific retail Windows release.[2][4]

## Controlled Feature Rollout and Path to General Availability

Installing a Windows Insider Preview build does not guarantee that every announced feature appears immediately or will ship to retail users.[4][7] Microsoft uses Controlled Feature Rollout technology to enable many features for a subset of Insiders first while monitoring reliability and Feedback Hub reports before expanding availability.[4][7]

Official release notes emphasize that Experimental and Future Platforms builds carry early platform changes that may be unstable, altered, replaced, or removed entirely without ever shipping beyond Windows Insiders.[4][7]

## December 4, 2026 Preview Builds and Highlighted Changes

On December 4, 2026, Microsoft released five Windows 11 Insider Preview builds across its active tracks:[1]

- **26H2 Beta (26320.10137) & Experimental (26340.10147)**: Resumed rollout of improved autohide taskbar animations using tablet posture support, renamed the passkey OOBE Cancel button to 'Sign in another way', added third-party per-user printer removal, and updated File Explorer to display the blocking app's name when a folder is in use.[1][7]
- **26H1 Beta (28020.3711) & Experimental (28120.3722)**: Expanded Narrator math reading to six languages and Edge/Chrome stable versions, added a Live Captions toggle excluding screen-reader audio, updated text shaping to Unicode 17.0 (4,803 new characters), added touchpad/touch gestures for Magnifier, and allowed standard users to set a BitLocker preboot PIN.[5][6]
- **Experimental (Future Platforms) (29716.1001)**: Introduced an opt-in developer preview of RDMA over USB4 using Windows' NetworkDirect API (with an open-source provider and llama.cpp testbed) to pool memory and GPU compute across USB4-linked PCs for running AI models, requiring test signing and dedicated test hardware.[4]

## Limitations and Unconfirmed Retail Adoption

Windows Insider builds display a desktop watermark and can introduce regressions, such as an active investigation in Build 26340.10147 into Task Manager CPU speed failing to update.[7] As of December 6, 2026, which specific December 4 preview features will graduate to retail Windows releases, their final ship dates, and regional availability remain unconfirmed.[4][7]

## Frequently asked questions

### How do the Beta, Experimental, and Future Platforms channels differ?

Beta and Experimental channels test features tied to active Windows 11 branches (such as 26H2 via Builds 26320 and 26340, or 26H1 via 28020 and 28120), whereas Experimental (Future Platforms) tests early platform changes (297xx series) not tied to any specific retail release. [2][4]

### Why don't all Insiders see every feature listed in a build's release notes?

Microsoft uses Controlled Feature Rollout to enable many new features for a subset of Insiders first and gradually expand availability as feedback and telemetry are evaluated. [4][7]

### What is the RDMA over USB4 developer preview in Build 29716.1001?

Released on December 4, 2026 in Experimental (Future Platforms), it lets USB4-linked Windows PCs pool memory and GPU compute via the NetworkDirect RDMA API (including a llama.cpp testbed) to run one AI model across multiple PCs on dedicated test devices. [4]

### Do all Windows Insider features eventually reach retail Windows 11?

No. Microsoft's release notes explicitly state that features tested in Insider channels may change, be removed, or never ship beyond Windows Insiders. [4][7]

## Quotable sentences

- The Windows Insider Program lets users on licensed Windows 11 PCs preview pre-release builds by registering a Microsoft or work account and opting in through Windows Update settings. [3]
- On December 4, 2026, Microsoft released Windows 11 Insider Preview Builds 26320.10137 (Beta), 26340.10147 (Experimental), 28020.3711 (Beta 26H1), 28120.3722 (Experimental 26H1), and 29716.1001 (Experimental Future Platforms). [1][2]
- Build 29716.1001 introduced an opt-in developer preview of RDMA over USB4 via NetworkDirect to pool memory and GPU compute across USB4-connected Windows PCs. [4]
- Build 28020.3711 updated Windows text shaping to Unicode 17.0 and expanded Narrator math reading to six languages, while Build 28120.3722 added Magnifier touch/touchpad gestures and standard-user BitLocker preboot PIN support. [5][6]
- Microsoft uses Controlled Feature Rollout in Insider channels and notes that experimental features may be modified or removed without reaching retail Windows. [4][7]

## Timeline

- 2026-02-18: Microsoft begins tracking Experimental (Future Platforms) 29531+ flights on Flight Hub. [2]
- 2026-09-08: Windows 11 version 26H2 Experimental Build 26340.9354 introduces Narrator math reading support. [2][5]
- 2026-12-04: Microsoft releases five Insider builds across Beta, Experimental, 26H1, and Future Platforms, including the RDMA over USB4 developer preview. [1][4][5][6][7]

## Sources

1. Announcing New Builds for 4 December 2026. Microsoft (Windows Insider Blog). published 2026-12-04. https://blogs.windows.com/windows-insider/2026/12/04/announcing-new-builds-for-4-december-2026/ (checked 2026-12-06; tier 3: official site)
2. Flight Hub - Windows Insider Program. Microsoft Learn. https://learn.microsoft.com/windows-insider/flight-hub (checked 2026-12-06; tier 3: official site)
3. Get Started With the Windows Insider Program. Microsoft Learn. https://learn.microsoft.com/en-us/windows-insider/get-started (checked 2026-12-06; tier 3: official site)
4. Windows 11 Insider Experimental (Future Platforms) Preview Build 29716.1001. Microsoft Learn. published 2026-12-04. https://learn.microsoft.com/en-us/windows-insider/release-notes/experimental-future-platforms/preview-build-29716-1001 (checked 2026-12-06; tier 3: official site)
5. Windows 11 Insider Beta (26H1) Preview Build 28020.3711. Microsoft Learn. published 2026-12-04. https://learn.microsoft.com/en-us/windows-insider/release-notes/beta-26h1/preview-build-28020-3711 (checked 2026-12-06; tier 3: official site)
6. Windows 11 Insider Experimental (26H1) Preview Build 28120.3722. Microsoft Learn. published 2026-12-04. https://learn.microsoft.com/en-us/windows-insider/release-notes/experimental-26-h1/preview-build-28120-3722 (checked 2026-12-06; tier 3: official site)
7. Windows 11 Insider Experimental Preview Build 26340.10147. Microsoft Learn. published 2026-12-04. https://learn.microsoft.com/en-us/windows-insider/release-notes/experimental/preview-build-26340-10147 (checked 2026-12-06; tier 3: official site)

## Cite this page

Mimirwiki. "Windows Insider Program." Version 7d0473dd, 2026-12-06. https://mimirwiki.com/wiki/windows-insider-program
---

Canonical page: [https://mimirwiki.com/wiki/windows-insider-program](https://mimirwiki.com/wiki/windows-insider-program)
