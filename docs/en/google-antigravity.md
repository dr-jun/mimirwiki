---
title: "Google Antigravity"
subtitle: "Google's agentic software development platform with desktop app, web, CLI, and cloud Remote Agents"
canonical_url: https://mimirwiki.com/wiki/google-antigravity
language: en
page_class: entity
revision_sha256: afe07f2e092baab2a795d50bb9e095e64792f34481a4d569b9749a3cfd08894d
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/wiki/google-antigravity.md
  txt: https://mimirwiki.com/wiki/google-antigravity.txt
  json: https://mimirwiki.com/wiki/google-antigravity.json
  jsonld: https://mimirwiki.com/wiki/google-antigravity.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/google-antigravity
  ja: https://mimirwiki.com/ja/wiki/google-antigravity
  zh: https://mimirwiki.com/zh/wiki/google-antigravity
  es: https://mimirwiki.com/es/wiki/google-antigravity
  de: https://mimirwiki.com/de/wiki/google-antigravity
  fr: https://mimirwiki.com/fr/wiki/google-antigravity
  pt: https://mimirwiki.com/pt/wiki/google-antigravity
  ru: https://mimirwiki.com/ru/wiki/google-antigravity
  it: https://mimirwiki.com/it/wiki/google-antigravity
  hi: https://mimirwiki.com/hi/wiki/google-antigravity
  ar: https://mimirwiki.com/ar/wiki/google-antigravity
---

> Canonical page: [https://mimirwiki.com/wiki/google-antigravity](https://mimirwiki.com/wiki/google-antigravity)

# Google Antigravity

> First introduced on November 20, 2025, Google Antigravity combines an agent-first desktop app, editor, CLI, and integrated browser. In December 2026, Google released v2.42.0 (December 17), published Gemini Helium integration (December 18), and confirmed Remote Agents availability across all personal plans (Free, Google AI Plus, Pro, and Ultra) alongside eligible Gemini Team and Google Workspace pay-as-you-go organizations.

Google Antigravity is an agentic software development platform by Google that lets developers delegate coding tasks to autonomous AI agents across a desktop app, web interface, CLI (agy), and built-in browser. As of December 2026, it runs v2.42.0, integrates Gemini Helium, and opens cloud-hosted Remote Agents to all personal Google plans.

**Also known as:** Antigravity App, Antigravity Remote Agents, 구글 앤티그래비티

## Key facts

- **Developer:** Google [7]
- **Initial announcement:** 2025-11-20 [7]
- **Latest changelog:** v2.42.0 (2026-12-17) (as of 2026-12-21) [3]
- **Remote Agents access:** All personal plans (Free, Plus, Pro, Ultra) [8]
- **Recent model integration:** Gemini Helium (2026-12-18 blog) [10]

## Basic facts

- **Platform Name:** Google Antigravity [1]
- **Developer:** Google [7]
- **Initial Launch:** November 20, 2025 [7]
- **Changelog Version:** v2.42.0 (December 17, 2026) [3]
- **Remote Agents (Personal):** Free, Google AI Plus, Pro, Ultra [8]
- **Local client min version:** App 2.40.0+ / CLI 1.5.28+ (web: none) [8]
- **Scheduled Automations:** Pro, Ultra, Gemini Team, Workspace PAYG [8]
- **Related Tool:** Google Antigravity CLI (agy) [2]

## Google Antigravity scope and Remote Agents vs. Remote Control

Introduced on November 20, 2025, **Google Antigravity** is Google's agentic software development platform spanning a desktop app, web UI, editor workflows, integrated browser, and companion [Google Antigravity CLI](https://mimirwiki.com/wiki/google-antigravity-cli) (`agy`).[1][2][5][7]

Google distinguishes two remote workflows: **Remote Control** (blogged August 21, 2026) drives local desktop or CLI sessions from any browser, whereas **Remote Agents** runs agent sessions and tools inside isolated Google-managed cloud environments so tasks keep running even when a laptop sleeps or a browser closes.[8][11]

## Remote Agents availability and plan tiers (December 2026)

Official Antigravity documentation lists **Remote Agents** availability across individual and work accounts as follows:[8][9]

| Plan / Account Type | Remote Agents | Cloud Scheduled Automations | Notable limits / models |
| --- | --- | --- | --- |
| Personal Free & Google AI Plus | Available | Not included | Weekly refreshed quota; [Gemini Helium](https://mimirwiki.com/wiki/gemini-helium) & Hydrogen [8][9] |
| Personal Google AI Pro & Ultra | Available | Included | Higher 5-hour/weekly quota; frontier Gemini & partner models [8][9] |
| Eligible Gemini Team / Workspace PAYG | Admin opt-in (`Hosted remote agents`) | Included | Off by default in Gemini Admin Console; excludes standalone trials & Enterprise [8][12] |

Connecting from local clients requires **Antigravity App 2.40.0+** or **Antigravity CLI 1.5.28+** (no minimum version on the web).[8]

## v2.42.0 release (December 17) and Gemini Helium integration

On **December 17, 2026**, the Antigravity changelog published **v2.42.0**, reorganizing settings into Preferences, Agent, and System, adding **Add to Chat** context from the built-in browser picker, trackpad pinch zoom on images, interactive in-chat automation cards, and 16 new Marketplace partner plugins alongside browser-safety and enterprise policy hardening (17 improvements and 21 fixes).[3]

On **December 18, 2026**, Google published the blog post *Gemini Helium in Google Antigravity*, reflecting [Gemini Helium](https://mimirwiki.com/wiki/gemini-helium) and Hydrogen availability on the Plans page for Free and Google AI Plus users.[9][10] Separately, the Ruby on Rails official AI benchmark (`rubyonrails.org/ai`) displayed a 69.6% average score for the Gemini 4 Neon + Antigravity pairing as observed December 14, 2026.[6]

## Google Antigravity unconfirmed items

As of December 21, 2026, a third-party bug-fixing benchmark (`bughuntbench.com`) referenced in Korean news summaries failed DNS resolution during verification and is therefore excluded from citations here. Exact trial-tier model quotas relative to paid Google AI Pro, mobile-app release timing, and formal terms covering third-party agent cross-calling remain unconfirmed in primary documentation.[9][6]

## Frequently asked questions

### Who can use Antigravity Remote Agents?

All personal Google accounts (Free, Google AI Plus, Pro, and Ultra) can use Remote Agents. Eligible Gemini Team and Google Workspace pay-as-you-go organizations can enable it via Gemini Admin Console (off by default); standalone Team free trials and Gemini Enterprise are excluded. [8]

### How do Remote Agents differ from Remote Control?

Remote Control drives a local desktop or CLI session from a browser, whereas Remote Agents executes the session inside an isolated Google-managed cloud environment that continues even when your computer sleeps. [8][11]

### What changed in Antigravity v2.42.0 (December 17, 2026)?

v2.42.0 added sectioned settings (Preferences, Agent, System), browser picker Add to Chat, trackpad pinch zoom on images, interactive automation cards, 16 Marketplace partner plugins, and browser/enterprise security hardening (17 improvements, 21 fixes). [3]

### Which models are included on Free and Google AI Plus plans?

Google's Plans documentation lists Gemini Helium and Gemini Hydrogen with a weekly refreshed quota on Free and Google AI Plus plans (paired with December 18's Gemini Helium blog post). [9][10]

## Quotable sentences

- Google introduced Google Antigravity on November 20, 2025, across desktop app, editor, terminal, and integrated browser. [1][5][7]
- Antigravity Remote Agents is available on all personal plans (Free, Plus, Pro, Ultra) and eligible Team/Workspace PAYG accounts via admin opt-in. [8]
- Cloud scheduled Automations require Pro, Ultra, eligible Gemini Team, or Workspace PAYG; local Remote Agents clients need App 2.40.0+ or CLI 1.5.28+. [8][12]
- Antigravity v2.42.0 (December 17, 2026) introduced sectioned settings, browser Add to Chat, 16 partner plugins, 17 improvements, and 21 fixes. [3]
- On December 18, 2026, Google published Gemini Helium in Google Antigravity, and Plans docs list Gemini Helium and Hydrogen for Free and Plus users. [9][10]
- Standalone mobile-app schedules and official terms on third-party agent cross-calling remain unconfirmed as of December 21, 2026. [9]

## Timeline

- 2025-11-20: Google introduces Google Antigravity on the Google Developers Blog. [7]
- 2026-08-21: Google announces Remote Control for driving local sessions from a browser. [11]
- 2026-12-11: Changelog reaches v2.40.0 (minimum desktop app version for Remote Agents). [3][8]
- 2026-12-14: Ruby on Rails AI benchmark displays 69.6% avg score for Gemini 4 Neon + Antigravity. [6]
- 2026-12-17: Antigravity v2.42.0 ships sectioned settings, browser Add to Chat, and 16 partner plugins. [3]
- 2026-12-18: Google publishes Gemini Helium in Google Antigravity. [10]

## Sources

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (checked 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (checked 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0) - Google Antigravity Documentation. Google. published 2026-12-17. https://antigravity.google/docs/changelog/ (checked 2026-12-21; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (checked 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (checked 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (checked 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. published 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (checked 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (checked 2026-12-21; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (checked 2026-12-21; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. published 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (checked 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. published 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (checked 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (checked 2026-12-21; tier 3: official site)

## Cite this page

Mimirwiki. "Google Antigravity." Version afe07f2e, 2026-12-21. https://mimirwiki.com/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/wiki/google-antigravity](https://mimirwiki.com/wiki/google-antigravity)
