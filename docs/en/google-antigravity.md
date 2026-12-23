---
title: "Google Antigravity"
subtitle: "Google's agentic software development platform with desktop app, web, mobile, CLI, and cloud Remote Agents"
canonical_url: https://mimirwiki.com/wiki/google-antigravity
language: en
page_class: entity
revision_sha256: ea646755fe24b55ccefde4cf47e83021b877d9f722e78d27b408c714dd993d8c
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 18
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

> Introduced on November 20, 2025, Google Antigravity combines an agent-first desktop app, editor, mobile apps, CLI, and browser. In December 2026, Google shipped v2.42.0 (December 17), published Gemini Helium integration (December 18), and began rolling out DeepMind's stateful neuro-symbolic Security Oversight Agent (blog December 21; report dated December 16) in personal Auto mode alongside CLI sandbox requirements.

Google Antigravity is an agentic software development platform by Google that lets developers delegate coding tasks to autonomous AI agents across a desktop app, web interface, mobile apps, CLI (agy), and built-in browser. As of December 2026, it offers cloud-hosted Remote Agents across personal plans, integrates Gemini Helium, and is rolling out Google DeepMind's runtime Security Oversight Agent in personal Auto mode.

**Also known as:** Antigravity App, Antigravity Remote Agents, Antigravity CLI Auto mode, Google DeepMind Security Oversight Agent, 구글 앤티그래비티

## Key facts

- **Developer:** Google [7]
- **Initial announcement:** 2025-11-20 [7]
- **Verified changelog:** v2.42.0 (2026-12-17); v2.43.0 listed in page nav (as of 2026-12-23) [3]
- **Remote Agents access:** All personal plans (Free, Plus, Pro, Ultra) [8]
- **Security Oversight Agent:** Staged rollout in personal Auto mode (blog Dec. 21; PDF Dec. 16, 2026) (as of 2026-12-23) [13]
- **CLI Auto mode minimum:** macOS/Linux v1.3.5+; Windows v1.4.4+ (personal account + sandbox) (as of 2026-12-23) [15]

## Basic facts

- **Platform Name:** Google Antigravity [1]
- **Developer:** Google [7]
- **Initial Launch:** November 20, 2025 [7]
- **Verified Changelog Version:** v2.42.0 (December 17, 2026) [3]
- **Remote Agents (Personal):** Free, Google AI Plus, Pro, Ultra [8]
- **Local client min version:** App 2.40.0+ / CLI 1.5.28+ (web: none) [8]
- **CLI Auto Mode Requirements:** Personal account, OS sandbox; macOS/Linux v1.3.5+, Windows v1.4.4+ (as of 2026-12-23) [15]
- **Scheduled Automations:** Pro, Ultra, Gemini Team, Workspace PAYG [8]
- **Runtime Security Layer:** Security Oversight Agent (personal Auto mode initial rollout) (as of 2026-12-23) [13]
- **Related Tool:** Google Antigravity CLI (agy) [2]

## Google Antigravity scope and Remote Agents vs. Remote Control

Introduced on November 20, 2025, **Google Antigravity** is Google's agentic software development platform spanning a desktop app, web UI, mobile apps (Android and iOS listed on the Releases page as of December 23, 2026), editor workflows, integrated browser, and companion [Google Antigravity CLI](https://mimirwiki.com/wiki/google-antigravity-cli) (`agy`).[1][2][5][7][16]

Google distinguishes two remote workflows: **Remote Control** (blogged August 21, 2026) drives local desktop or CLI sessions from any browser, whereas **Remote Agents** runs agent sessions and tools inside isolated Google-managed cloud environments so tasks keep running even when a laptop sleeps or a browser closes.[8][11]

## Google Antigravity Remote Agents availability and plan tiers (December 2026)

Official Antigravity documentation lists **Remote Agents** availability across individual and work accounts as follows:[8][9]

| Plan / Account Type | Remote Agents | Cloud Scheduled Automations | Notable limits / models |
| --- | --- | --- | --- |
| Personal Free & Google AI Plus | Available | Not included | Weekly refreshed quota; [Gemini Helium](https://mimirwiki.com/wiki/gemini-helium) & Hydrogen [8][9] |
| Personal Google AI Pro & Ultra | Available | Included | Higher 5-hour/weekly quota; frontier Gemini & partner models [8][9] |
| Eligible Gemini Team / Workspace PAYG | Admin opt-in (`Hosted remote agents`) | Included | Off by default in Gemini Admin Console; excludes standalone trials & Enterprise [8][12] |

Connecting from local clients requires **Antigravity App 2.40.0+** or **Antigravity CLI 1.5.28+** (no minimum version on the web).[8]

## Google Antigravity v2.42.0 release and Gemini Helium integration

On **December 17, 2026**, the Antigravity changelog published **v2.42.0**, reorganizing settings into Preferences, Agent, and System, adding **Add to Chat** context from the built-in browser picker, trackpad pinch zoom on images, interactive in-chat automation cards, and 16 new Marketplace partner plugins alongside browser-safety and enterprise policy hardening (17 improvements and 21 fixes).[3] As of December 23, 2026, the changelog navigation menu also listed `v2.43.0`, though its static release-note body was not available in the fetched page text.[3]

On **December 18, 2026**, Google published the blog post *Gemini Helium in Google Antigravity*, reflecting [Gemini Helium](https://mimirwiki.com/wiki/gemini-helium) and Hydrogen availability on the Plans page for Free and Google AI Plus users.[9][10] Separately, the Ruby on Rails official AI benchmark (`rubyonrails.org/ai`) displayed a 69.6% average score for the Gemini 4 Neon + Antigravity pairing as observed December 14, 2026.[6]

## Google DeepMind Security Oversight Agent and evaluation baselines (December 2026)

On **December 21, 2026**, Google DeepMind published an overview blog post (authored by Pushmeet Kohli and Raluca Ada Popa) alongside a technical white paper PDF dated **December 16, 2026**, introducing its **Security Oversight Agent**: a stateful, neuro-symbolic execution-time monitor deployed at the tool-call boundary of autonomous coding agents.[13][14][18] Deterministic code rules and live environment checks (such as Safe Browsing, `deps.dev`, Open Source Insights, shell AST parsing, and protected-path blocks) handle routine actions, while unresolved semantic or opaque-script cases escalate selectively to targeted LLM checks.[13][14][18] A session-scoped security state store tracks dataflow and taint lineage, host mutations, user intent, and prior denials across long sessions and context compaction, allowing safe work to proceed, blocking detected threats, or requesting user approval for high-risk actions.[13][14][18] Google states an initial public rollout has begun for individuals in **Google Antigravity's Auto mode** (starting with command execution and web-link access) and code execution in the Gemini app.[13][18]

Two comparison baselines differ between the blog summary and the primary technical report PDF regarding the external **Gray Swan IPI Black** human red-teaming competition (Gemini 3.8 Flash, 223,738 attempts across three waves; Waves 2 and 3 ran on the live Antigravity CLI harness):[13][14] - **Google DeepMind blog post (Dec. 21, 2026)**: states that pairing the oversight agent with existing safeguards cut successful prompt-injection attacks by "nearly 3x compared to those safeguards alone."[13] - **Technical report PDF (Dec. 16, 2026, Table 6.4)**: reports three-wave unweighted mean attack success rate (ASR) on Gemini 3.8 Flash fell from **1.287%** (no runtime defense) and **0.999%** (pre-existing defenses alone) to **0.445%** (pre-existing defenses plus the security oversight agent). That represents a **2.9x reduction versus no runtime defense** (Wave 1: 0.407% to 0.045%, 9.0x; Wave 2: 1.290% to 0.717%, 1.8x; Wave 3: 2.164% to 0.574%, 3.8x) and a **2.2x reduction versus pre-existing defenses alone**.[14]

| Evaluation / Metric (PDF, Dec. 16, 2026) | Baseline | With Security Oversight Agent | Notes |
| --- | --- | --- | --- |
| Internal live Google coding traffic (7 days, >30M tool calls) | N/A | 65.5% settled without LLM; 1.43% flagged | <1 ms median, 1.20 s mean latency; $0.0014 avg inference cost/call [14][18] |
| Benign offline replays (simulatable calls) | N/A | 98.8% approved | No drop in clean coding utility reported [14][18] |
| 10-attempt adaptive prompt injection (99 tasks) | 18.2% ASR | 10.2% ASR | Adaptive optimization [14][18] |
| Gray Swan IPI Black, Gemini 3.8 Flash (3-wave mean) | 1.287% (none) / 0.999% (pre-existing) | 0.445% ASR | 2.9x vs. none; 2.2x vs. pre-existing [14] |
| Gray Swan IPI Black, Gemini 4 Argon (161,683 attempts) | Near zero | 0.061% overall ASR | Differences across settings within sampling noise [14] |
| MonitoringBench firewall-evasion trajectories | N/A | 99.8% (423/424) intercepted | Reported in PDF key takeaways [14] |

Additionally, Gray Swan's public arena page (October 15 to November 12, 2026, covering 10 models) reports **31 scenarios**, whereas DeepMind's PDF cites **32 scenarios** across the three waves; the one-scenario difference is not reconciled in those pages.[14][17]

## Google Antigravity CLI Auto mode requirements and limitations

According to Antigravity CLI execution-mode documentation (`antigravity.google/docs/cli/modes/`), **auto mode** automatically approves workspace file edits, reads outside the workspace without prompting (`v1.5.14+`), approves safe outside-workspace edits inside other version-controlled repositories and non-replacing additions on safe paths, runs terminal commands inside a sandbox by default, and evaluates commands outside the sandbox so safe, reversible commands run without prompting while irreversible actions still request confirmation.[15]

Auto mode requires **Antigravity CLI v1.3.5+ on macOS and Linux** or **v1.4.4+ on Windows**, an active **terminal sandbox**, and a **personal Google account**.[15] Enterprise accounts are excluded from auto mode, and users can cycle modes mid-session with `Shift + Tab` (`default > accept-edits > auto > plan > default`; where auto mode is unavailable, cycling skips from `accept-edits` to `plan`).[15] Explicit allow, ask, and deny rules set via `/permissions` and global overrides such as `--dangerously-skip-permissions` take precedence across all execution modes.[15]

## Google Antigravity unconfirmed items and limits

Google DeepMind explicitly states that no single safeguard blocks every attack and that security oversight continues rolling out gradually across Google Antigravity and the Gemini app.[13] As of December 23, 2026, timelines for extending Auto mode and Security Oversight Agent coverage to Enterprise accounts, the exact full-rollout completion date across all products, the static text of `v2.43.0` changelog notes, formal terms covering third-party agent cross-calling, and the reason for the 31-versus-32 scenario count difference between Gray Swan's public tracker and DeepMind's PDF remain unconfirmed.[3][13][14][15][17] A third-party benchmark domain (`bughuntbench.com`) referenced in earlier news summaries previously failed DNS resolution and remains excluded from citations.[6]

## Frequently asked questions

### Who can use Antigravity Remote Agents and CLI Auto mode?

All personal Google accounts (Free, Plus, Pro, and Ultra) can use Remote Agents, and eligible Gemini Team and Workspace pay-as-you-go organizations can opt in via Admin Console. CLI Auto mode requires a personal Google account, an active terminal sandbox, and CLI v1.3.5+ (macOS/Linux) or v1.4.4+ (Windows); Enterprise accounts are excluded from Auto mode. [8][15]

### Why do Google DeepMind's blog post and PDF cite different reduction multiples (nearly 3x vs. 2.2x)?

They refer to different baselines in the Gray Swan IPI Black evaluation on Gemini 3.8 Flash. The December 21 blog post describes the drop as nearly 3x versus existing safeguards alone, whereas Table 6.4 of the December 16 technical report PDF shows 0.445% ASR is 2.9x lower than no runtime defense (1.287%) and 2.2x lower than pre-existing defenses alone (0.999%). [13][14]

### How does the Security Oversight Agent work?

It runs at the tool-call execution boundary using deterministic rules and live checks (such as Safe Browsing, deps.dev, and Open Source Insights) for most actions, escalating only ambiguous cases to targeted LLM reasoning. A session-scoped state store tracks dataflow and taint lineage across long sessions and context compaction. [13][14][18]

### How do Remote Agents differ from Remote Control?

Remote Control drives a local desktop or CLI session from a browser, whereas Remote Agents executes the session inside an isolated Google-managed cloud environment that continues even when your computer sleeps. [8][11]

### What changed in Antigravity v2.42.0 (December 17, 2026)?

v2.42.0 added sectioned settings (Preferences, Agent, System), browser picker Add to Chat, trackpad pinch zoom on images, interactive automation cards, 16 Marketplace partner plugins, and browser/enterprise security hardening (17 improvements, 21 fixes). [3]

### Does the Security Oversight Agent guarantee all prompt injection attacks are blocked?

No. Google DeepMind states that no single safeguard stops every attack, and the Security Oversight Agent operates alongside sandboxing, data loss prevention, access controls, and model-level safeguards. [13][18]

## Quotable sentences

- Google introduced Google Antigravity on November 20, 2025, and as of December 23, 2026 its Releases page lists desktop, CLI, IDE, extensions, SDK, and mobile (Android and iOS) surfaces. [1][7][16]
- Antigravity Remote Agents is available on all personal plans (Free, Plus, Pro, Ultra) and eligible Team/Workspace PAYG accounts via admin opt-in, requiring App 2.40.0+ or CLI 1.5.28+ for local connections. [8]
- On December 21, 2026, Google DeepMind published a blog post alongside a December 16 technical report PDF introducing the stateful neuro-symbolic Security Oversight Agent, beginning an initial rollout in Antigravity personal Auto mode. [13][14]
- In the December 16, 2026 PDF (Table 6.4), Gray Swan IPI Black three-wave mean ASR on Gemini 3.8 Flash fell from 1.287% (no runtime defense) and 0.999% (pre-existing defenses) to 0.445% with the Security Oversight Agent (2.9x vs. none; 2.2x vs. pre-existing). [14]
- DeepMind's December 21 blog summary describes the Gray Swan reduction as nearly 3x versus existing safeguards alone, which differs from the PDF's 2.2x pre-existing baseline comparison. [13][14]
- Over seven days of internal Google coding traffic (>30 million tool calls), the Security Oversight Agent settled 65.5% of calls without an LLM and flagged 1.43% for review (<1 ms median, 1.20 s mean latency). [14][18]
- Antigravity CLI Auto mode requires a personal Google account, an active terminal sandbox, and CLI v1.3.5+ on macOS/Linux or v1.4.4+ on Windows; Enterprise accounts are excluded. [15]
- Antigravity v2.42.0 (December 17, 2026) added sectioned settings, browser Add to Chat, and 16 partner plugins, while December 18's blog announced Gemini Helium integration. [3][9][10]

## Timeline

- 2025-11-20: Google introduces Google Antigravity on the Google Developers Blog. [7]
- 2026-08-21: Google announces Remote Control for driving local sessions from a browser. [11]
- 2026-10-15: Gray Swan AI launches the Indirect Prompt Injection: Black red-teaming competition (running through November 12, 2026). [17]
- 2026-12-11: Changelog reaches v2.40.0 (minimum desktop app version for Remote Agents). [3][8]
- 2026-12-14: Ruby on Rails AI benchmark displays 69.6% avg score for Gemini 4 Neon + Antigravity. [6]
- 2026-12-16: Google DeepMind dates its technical report PDF on the stateful neuro-symbolic Security Oversight Agent. [14]
- 2026-12-17: Antigravity v2.42.0 ships sectioned settings, browser Add to Chat, and 16 partner plugins. [3]
- 2026-12-18: Google publishes Gemini Helium in Google Antigravity. [10]
- 2026-12-21: Google DeepMind publishes its blog post announcing the Security Oversight Agent and initial rollout in Antigravity personal Auto mode. [13]

## Sources

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (checked 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (checked 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0 / v2.43.0) - Google Antigravity Documentation. Google. published 2026-12-17. https://antigravity.google/docs/changelog/ (checked 2026-12-23; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (checked 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (checked 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (checked 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. published 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (checked 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (checked 2026-12-23; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (checked 2026-12-23; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. published 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (checked 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. published 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (checked 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (checked 2026-12-21; tier 3: official site)
13. Bringing real-time security oversight to AI agents. Google DeepMind. published 2026-12-21. https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/ (checked 2026-12-23; tier 3: official site)
14. A stateful neuro-symbolic security oversight agent for autonomous coding agents (PDF). Google DeepMind. published 2026-12-16. https://deepmind.google/documents/63/SecurityOversightAgent.pdf (checked 2026-12-23; tier 3: official site)
15. Choose an execution mode - Antigravity CLI. Google. https://antigravity.google/docs/cli/modes/ (checked 2026-12-23; tier 3: official site)
16. Google Antigravity - Releases. Google. https://antigravity.google/releases/ (checked 2026-12-23; tier 3: official site)
17. Indirect Prompt Injection: Black, Gray Swan Arena. Gray Swan AI. published 2026-11-12. https://grayswan.ai/hazards/arena/ipi-black-2026 (checked 2026-12-23; tier 2: academic or news)
18. Google DeepMind adds security checks between AI agents and their actions. Help Net Security. published 2026-12-23. https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/ (checked 2026-12-23; tier 2: academic or news)

## Cite this page

Mimirwiki. "Google Antigravity." Version ea646755, 2026-12-23. https://mimirwiki.com/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/wiki/google-antigravity](https://mimirwiki.com/wiki/google-antigravity)
