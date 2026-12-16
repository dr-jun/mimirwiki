---
title: "Claude Home Screen Widgets"
subtitle: "Beta mobile feature in Anthropic's Claude apps for generating custom iOS, iPadOS, and Android Home Screen widgets from chat prompts"
canonical_url: https://mimirwiki.com/wiki/claude-home-screen-widgets
language: en
page_class: entity
revision_sha256: 88456ac3afc0c61fa0c87c01b71fe2a8fece10bf01a4c2e00692130a9b0845b0
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/claude-home-screen-widgets.md
  txt: https://mimirwiki.com/wiki/claude-home-screen-widgets.txt
  json: https://mimirwiki.com/wiki/claude-home-screen-widgets.json
  jsonld: https://mimirwiki.com/wiki/claude-home-screen-widgets.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets
  ja: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets
  zh: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets
  es: https://mimirwiki.com/es/wiki/claude-home-screen-widgets
  de: https://mimirwiki.com/de/wiki/claude-home-screen-widgets
  fr: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets
  pt: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets
  ru: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets
  it: https://mimirwiki.com/it/wiki/claude-home-screen-widgets
  hi: https://mimirwiki.com/hi/wiki/claude-home-screen-widgets
  ar: https://mimirwiki.com/ar/wiki/claude-home-screen-widgets
---

> Canonical page: [https://mimirwiki.com/wiki/claude-home-screen-widgets](https://mimirwiki.com/wiki/claude-home-screen-widgets)

# Claude Home Screen Widgets

> Announced on December 14, 2026, Claude Home Screen Widgets is available in beta for individual Pro, Max, and Ultra subscribers on iOS 26.4 or later, iPadOS 26.4 or later, and Android 12 or later (with Android System WebView 140 or later). Generated widgets are saved in Artifacts, can connect to one approved app or website with explicit permissions, and refresh automatically in the background (typically every 15 to 60 minutes).

Claude Home Screen Widgets is a beta feature in Anthropic's Claude mobile apps that lets users describe a personalized information panel in natural-language chat and place it on their iPhone, iPad, or Android Home Screen. It is distinct from the standard Claude shortcut widget that opens a new chat.

**Also known as:** Claude Widgets, Claude Phone Widgets, Home Screen Widgets from Claude

## Key facts

- **Developer:** Anthropic (Claude mobile apps) [1]
- **Beta Announcement:** December 14, 2026 (as of 2026-12-16) [1]
- **Eligible Plans:** Individual Pro, Max, and Ultra plans (beta) (as of 2026-12-16) [2]
- **Apple Requirements:** iOS 26.4+ or iPadOS 26.4+ (extra large: iOS 27) (as of 2026-12-16) [3]
- **Android Requirements:** Android 12+ and Android System WebView 140+ (as of 2026-12-16) [4]

## Basic facts

- **Feature Name:** Claude Home Screen Widgets [2]
- **Developer:** Anthropic [1]
- **Parent Product:** Claude (iOS, iPadOS, Android apps) [2]
- **Release Stage:** Beta (announced December 14, 2026) [1]
- **Account Eligibility:** Individual Pro, Max, and Ultra plans [2]
- **Storage & Editing:** Saved in Artifacts; edited via chat [3]
- **Background Refresh:** Typically every 15 to 60 minutes (pauses after 7 inactive days) [1]

## Claude Home Screen Widgets creation and Artifacts workflow

Introduced by Anthropic on December 14, 2026, Claude Home Screen Widgets enables mobile users to generate personal mini-panels by describing what they want to see and how it should look in a Claude chat, or by starting from templates under Settings > Widgets.[1][2][3][4] Anthropic notes that widgets cannot be created in incognito chats and that the newest Opus or Sonnet models produce the best results.[3][4]

Once generated, widgets are stored in Artifacts so users can revisit, revise, or troubleshoot them in chat (including via a 'Fix with Claude' option if a widget fails to load) without distributing software through an app store.[3][5] On Apple devices, small widgets can also appear in StandBy, CarPlay, and on an iPad Lock Screen, while iOS hides widgets if Face ID or Touch ID app lock is enabled on the Claude app.[3][6]

## Platform requirements, permissions, and refresh behavior

Anthropic's Help Center specifies distinct operating-system prerequisites for Apple and Android devices, along with per-widget access controls.[1][3][4]

| Platform | Minimum OS / Runtime | Key Notes | Source |
| --- | --- | --- | --- |
| iOS / iPadOS | iOS 26.4 or iPadOS 26.4 or later | Extra-large size requires iPhone with iOS 27; small widgets work in StandBy and CarPlay | [3][6] |
| Android | Android 12 or later, Android System WebView 140+ | Distinct from the default Claude new-chat launcher widget | [4] |

Each widget may connect to one app linked with Claude or to websites approved by the user, and Claude requests permission before granting access.[1][3][4] Widgets continue refreshing when the Claude app is closed, typically every 15 to 60 minutes, though background updates pause if the user does not open the Claude app for seven days.[1] Anthropic also notes that widgets requesting Claude to perform tasks can consume the user's plan usage limits.[1][3]

## Published use cases and independent coverage

Anthropic highlighted sample prompts including meeting preparation panels with join buttons, launch countdown checklists, Android store-order viewers connected to spreadsheets, and scoreboards.[1][6] Independent reporting by TechCrunch and MacRumors described the feature as on-device mini-apps generated from natural language, noting that it lets users place dynamic, Claude-powered views directly alongside standard mobile apps.[5][6]

## Claude Home Screen Widgets scope and unverified items

This article is based on Anthropic's December 14, 2026 feature announcement, official changelog, iOS and Android Help Center documentation, and independent coverage from TechCrunch and MacRumors.[1][2][3][4][5][6]

As of December 16, 2026, a general-availability release date beyond beta, account-by-account rollout status, and actual real-world refresh intervals across specific third-party connected apps remain unconfirmed.[1][3][4]

## Frequently asked questions

### Who can use Claude Home Screen Widgets?

As of December 14, 2026, the feature is available in beta for individual Claude Pro, Max, and Ultra subscribers using the updated Claude mobile app on supported iOS, iPadOS, and Android devices. [1][2][3][4]

### What operating system versions are required?

Apple devices require iOS 26.4 or iPadOS 26.4 or later (with iOS 27 required for the extra-large iPhone size), and Android devices require Android 12 or later plus Android System WebView 140 or later. [3][4]

### How do Claude widgets access data and update?

Each widget can use one connected app or approved websites with user permission, refreshes typically every 15 to 60 minutes when the Claude app is closed, and pauses updates if the app is unopened for seven days. [1][3]

### Do Claude Home Screen Widgets count toward usage limits?

Anthropic states that widgets can invoke Claude to summarize or process information, and tasks delegated to Claude may count against a subscriber's usage limits. [1][3]

## Quotable sentences

- On December 14, 2026, Anthropic launched Claude Home Screen Widgets in beta for individual Pro, Max, and Ultra plans on iOS, iPadOS, and Android. [1][2]
- Official Claude Help Center documentation specifies minimum requirements of iOS 26.4 or iPadOS 26.4 on Apple devices (iOS 27 for extra-large iPhone widgets) and Android 12 with Android System WebView 140 or later on Android. [3][4]
- Custom widgets are created through Claude chat or templates in Settings > Widgets, stored in Artifacts, and cannot be created in incognito chats. [3][4]
- Each widget can connect to one user-linked app or approved websites with explicit permission and typically refreshes every 15 to 60 minutes while pausing if the Claude app is not opened for seven days. [1][3]
- Independent coverage by TechCrunch and MacRumors described Claude Home Screen Widgets as natural-language mini-apps placed directly on mobile Home Screens without app-store submission. [5][6]

## Timeline

- 2026-12-14: Anthropic announces Claude Home Screen Widgets in beta for Pro, Max, and Ultra subscribers and publishes iOS and Android Help Center guides. [1][2][3][4][6]
- 2026-12-15: TechCrunch reports on Anthropic's rollout of custom Claude widgets across iOS and Android. [5]

## Sources

1. Make your own phone widgets with Claude. Anthropic (Claude). published 2026-12-14. https://claude.com/resources/articles/make-widgets (checked 2026-12-16; tier 3: official site)
2. Ask Claude for a Home Screen widget. Anthropic (Claude Changelog). published 2026-12-14. https://claude.com/changelog/home-screen-widgets-from-claude (checked 2026-12-16; tier 3: official site)
3. Make your own Home Screen widgets with Claude for iOS. Claude Help Center. published 2026-12-14. https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios (checked 2026-12-16; tier 3: official site)
4. Make your own home screen widgets with Claude for Android. Claude Help Center. published 2026-12-14. https://support.claude.com/en/articles/18999073-make-your-own-home-screen-widgets-with-claude-for-android (checked 2026-12-16; tier 3: official site)
5. Claude now lets you create widgets on iOS and Android. TechCrunch. published 2026-12-15. https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/ (checked 2026-12-16; tier 2: academic or news)
6. Claude Can Now Build Custom Home Screen Widgets for iPhone and iPad. MacRumors. published 2026-12-14. https://www.macrumors.com/2026/12/14/claude-custom-home-screen-widgets-iphone/ (checked 2026-12-16; tier 2: academic or news)

## Cite this page

Mimirwiki. "Claude Home Screen Widgets." Version 88456ac3, 2026-12-16. https://mimirwiki.com/wiki/claude-home-screen-widgets
---

Canonical page: [https://mimirwiki.com/wiki/claude-home-screen-widgets](https://mimirwiki.com/wiki/claude-home-screen-widgets)
