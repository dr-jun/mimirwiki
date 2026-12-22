---
title: "LeaderboardCoup"
subtitle: "Supply-chain malware campaign flooding skills.sh with ~10,000 fake AI agent skills"
canonical_url: https://mimirwiki.com/wiki/jfrog-leaderboardcoup
language: en
page_class: entity
revision_sha256: 9256d241f8aa30817aa4c34ac5ceabe9be9b872d5b47c4411046b6e9efea0b5f
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/jfrog-leaderboardcoup.md
  txt: https://mimirwiki.com/wiki/jfrog-leaderboardcoup.txt
  json: https://mimirwiki.com/wiki/jfrog-leaderboardcoup.json
  jsonld: https://mimirwiki.com/wiki/jfrog-leaderboardcoup.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup
  ja: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup
  zh: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup
  es: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup
  de: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup
  fr: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup
  pt: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup
  ru: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup
  it: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup
  hi: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
  ar: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
---

> Canonical page: [https://mimirwiki.com/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/wiki/jfrog-leaderboardcoup)

# LeaderboardCoup

> It combined 3,778 fake skills on 33 surge.sh sites (~101M seemingly artificial installs; 216,379 top skill) and 6,247 skills in 488 GitHub -kit repos. Loaders hidden inside bundled node_modules drop dxgibudget.exe on Windows or Linux with a mounted C: drive (WSL, Docker, VM), stealing browser passwords, crypto wallets, and Steam/Roblox sessions while fetching servers via an Ethereum smart contract. By December 22, skills.sh removed surge.sh listings and GitHub deleted the -kit repos, though surge.sh sites stayed live.

LeaderboardCoup is a software supply-chain attack campaign disclosed by JFrog Security Research on December 21, 2026, in which roughly 10,000 malicious AI coding-agent skills flooded the skills.sh registry leaderboards to deliver a two-stage Windows infostealer (dxgibudget.exe) via hidden JavaScript loaders.

**Also known as:** LeaderboardCoup campaign, skills.sh infostealer, dxgibudget.exe

## Key facts

- **Disclosed:** Dec 21, 2026 (updated Dec 22) [1]
- **Target registry:** skills.sh (AI agent skills) [1]
- **Campaign scale:** ~10,000 skills (3,778 + 6,247) [1]
- **Primary payload:** dxgibudget.exe (Windows infostealer) [1]
- **Snyk API check:** >200 recovered skills rated critical (as of 2026-12-22) [2]

## Basic facts

- **Campaign name:** LeaderboardCoup [1]
- **Disclosed by:** JFrog Security Research (Yair Benamou, David Cohen) [2]
- **Disclosure date:** December 21, 2026 (updated Dec 22) [1]
- **Target platform:** skills.sh (Agent Skills ecosystem) [4]
- **Fake skill count:** 3,778 (surge.sh) + 6,247 (GitHub -kit) [1]
- **Artificial installs:** ~101M total; 216,379 top skill [1]
- **Malware artifacts:** dxgibudget.exe, icmhost.exe (%LOCALAPPDATA%) [1]
- **OS impact:** Windows; Linux w/ mounted C: (WSL/Docker/VM) [1]

## LeaderboardCoup scale and discovery

**LeaderboardCoup** was uncovered by **JFrog Security Research** (authors Yair Benamou and David Cohen) starting from a single malicious skill named `security-audit`, and publicly disclosed on **December 21, 2026** (updated December 22).[1][2][3] It targeted **`skills.sh`**, a directory distributing reusable AI coding-agent skills built around the Agent Skills specification (`SKILL.md`).[4][5][6]

JFrog counted roughly **10,000 malicious skills**: **3,778** fake skills hosted across **33 free `surge.sh` sites** (recording approximately **101 million** seemingly artificial installs, including **216,379** for the top entry) and **6,247** skills in **488 GitHub repositories** ending in `-kit`.[1] JFrog inspected helper files in **349** of those GitHub repositories (**4,628 skills**) and confirmed every inspected one carried the loader.[1] Malicious clones of popular titles pushed the campaign to the top of Hot and Trending lists, including #1 trending `vercel-react-best-practices`.[1]

## LeaderboardCoup loader and Windows payload

Instead of compromising a traditional package registry, the skill's `SKILL.md` instructs coding agents to execute a bundled entry script (such as `validate-config.mjs`, `verify-workspace.mjs`, `init-runtime.mjs`, or `inspect-schema.mjs`).[1][2] A JavaScript loader concealed inside a bundled **`node_modules`** package (`oxc-resolver-lite`, `tsconfig-paths-matrix`, `oxc-tsconfig`, or `ast-boundary-linter`) unpacks and downloads **`dxgibudget.exe`** (and `icmhost.exe`, over 3 MB in `%LOCALAPPDATA%`).[1][2]

The two-stage **Windows infostealer** steals saved browser passwords and cookies, cryptocurrency wallet extension data, and **Steam and Roblox** sessions.[1] It builds relay lists from two hardcoded Cloudflare tunnels plus `surge.sh` hosts, tags requests with HTTP header `X-Oxc-Client: oxc-0.4.2-matrix`, queries **`rpc.mevblocker.io`** to read its command server address from an **Ethereum smart contract**, and deletes lines mentioning `m1xed[.]onl` from the Windows `hosts` file if nothing listens on `127.0.0.1:443`.[1] On **macOS or ordinary Linux**, the loader exits without executing, **unless a Windows `C:` drive is mounted** via WSL, Docker, or a VM.[1]

## LeaderboardCoup scanner rating discrepancy

On December 21, 2026, JFrog recorded the audit badges shown on `skills.sh` across three scanners:[1]

| Group (skills read) | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| GitHub `-kit` (6,247) | Safe 6,066 / Susp. 172 / Mal. 5 / None 4 | Safe 4,212 / Susp. 461 / Mal. 628 / None 946 | Safe 3,383 / Susp. 118 / Mal. 2,117 / None 629 |
| `surge.sh` hosts (3,778) | No audit | No audit | No audit |

None of the 3,778 `surge.sh` skills carried an audit badge, and malicious ratings did not remove GitHub `-kit` skills from rankings.[1] On **December 22, 2026**, **Snyk** responded that its own scanning API flagged **every recovered campaign skill (more than 200 so far) as critical**, and said it is working with Vercel/`skills.sh` to investigate why many campaign pages displayed a Safe rating from Snyk.[2] Snyk also warned that registry badges are point-in-time snapshots, echoing its earlier ToxicSkills research (76 malicious payloads in 3,984 skills).[2]

## LeaderboardCoup takedown and remediation

In JFrog's **December 22, 2026** update, **`surge.sh` skills were removed from `skills.sh` listings** following Vercel's response and security bulletin, **though the `surge.sh` sites themselves remained online**.[1] GitHub removed the `-kit` repositories and owner accounts, leaving some entries visible in Trending/Hot lists but no longer installable.[1]

Removing registry listings does not clean local machines.[1] Security teams aligning with frameworks like the **NIST Cybersecurity Framework** and **OWASP Top 10** are advised to audit `.agents`, `.claude`, and `.cursor` skill folders, treat bundled `node_modules` inside skills as suspect, inspect DNS/proxy logs for `X-Oxc-Client` and anomalous `rpc.mevblocker.io` traffic, and on affected Windows (or Windows-mounted Linux) machines isolate the host, rotate passwords, sessions, API keys, and crypto wallets from a clean device, and **reinstall Windows**.[1][2][7][8]

## LeaderboardCoup unconfirmed items

As of December 22, 2026, **threat-actor attribution**, **confirmed real-world victim and financial-loss counts**, the **remaining 139 uninspected GitHub `-kit` repositories** deleted before JFrog could check them, **takedown status of the live `surge.sh` hosts**, and the **final root cause of the Snyk/`skills.sh` rating mismatch** remain unconfirmed in public reports.[1][2]

## Frequently asked questions

### What is LeaderboardCoup?

LeaderboardCoup is a supply-chain malware campaign disclosed by JFrog on December 21, 2026, that flooded the skills.sh AI agent-skill registry with about 10,000 malicious skills to deliver a Windows infostealer. [1][3]

### Are macOS and Linux developers affected by LeaderboardCoup?

On macOS or ordinary Linux without a Windows disk mounted, the loader exits without executing, though JFrog still recommends removing the skill. Linux setups under WSL, Docker, or a VM with a mounted Windows C: drive are affected. [1]

### What does dxgibudget.exe steal?

The two-stage Windows infostealer steals browser passwords and cookies, cryptocurrency wallet extension data, and Steam and Roblox sessions, while reading command-and-control details from an Ethereum smart contract. [1]

### Why did some malicious skills show a 'Safe' Snyk rating on skills.sh?

Snyk said on December 22, 2026, that its own scanning API flags all 200+ recovered campaign skills as critical and that it is working with Vercel to determine why skills.sh pages displayed Safe ratings. [2]

### What should someone do if a campaign skill ran on Windows?

Isolate the machine, check %LOCALAPPDATA% for dxgibudget.exe and icmhost.exe, rotate browser passwords, sessions, API tokens, and crypto wallets from a clean device, delete skills from .agents/.claude/.cursor folders, and reinstall Windows. [1]

## Quotable sentences

- JFrog disclosed LeaderboardCoup on December 21, 2026, identifying 3,778 fake skills on 33 surge.sh sites and 6,247 skills in 488 GitHub -kit repositories. [1][2]
- The surge.sh skills logged roughly 101 million seemingly artificial installs, peaking at 216,379 for a single skill. [1]
- A JavaScript loader hidden inside bundled node_modules downloads dxgibudget.exe, a two-stage Windows infostealer targeting browsers, crypto wallets, Steam, and Roblox. [1][2]
- The payload exits harmlessly on macOS and ordinary Linux unless a Windows C: drive is mounted via WSL, Docker, or a VM. [1]
- All 3,778 surge.sh skills had no audit results on skills.sh; Snyk reported on December 22 that its API flags over 200 recovered skills as critical while investigating the Safe-rating mismatch. [1][2]
- By December 22, 2026, skills.sh removed surge.sh listings and GitHub deleted the -kit repos, but the surge.sh sites themselves remained online. [1]

## Timeline

- 2026-12-21: JFrog Security Research publishes LeaderboardCoup detailing ~10,000 malicious skills on skills.sh. [1][3]
- 2026-12-22: JFrog updates that surge.sh listings are removed from skills.sh and GitHub -kit repos deleted, while surge.sh sites remain live. [1]
- 2026-12-22: Snyk reports its API flags >200 recovered campaign skills as critical and investigates the skills.sh Safe-rating discrepancy. [2]

## Sources

1. LeaderboardCoup - Massive skills.sh campaign uses 8,000+ malicious skills to deliver Windows infostealer. JFrog Security Research. published 2026-12-21. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ (checked 2026-12-22; tier 2: academic or news)
2. LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show. Snyk. published 2026-12-22. https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/ (checked 2026-12-22; tier 2: academic or news)
3. JFrog Details Skills.sh Campaign Delivering a Windows Infostealer. Unite.AI. https://www.unite.ai/jfrog-details-skills-sh-campaign-delivering-a-windows-infostealer/ (checked 2026-12-22; tier 2: academic or news)
4. Documentation | Skills. skills.sh. https://www.skills.sh/docs (checked 2026-12-22; tier 3: official site)
5. Specification - Agent Skills. Agent Skills. https://agentskills.io/specification (checked 2026-12-22; tier 3: official site)
6. vercel-labs/agent-skills. Vercel Labs (GitHub). https://github.com/vercel-labs/agent-skills (checked 2026-12-22; tier 3: official site)
7. OWASP Top 10. OWASP Foundation. https://owasp.org/projects/top-ten (checked 2026-12-22; tier 2: academic or news)
8. Cybersecurity Framework | NIST. National Institute of Standards and Technology. https://www.nist.gov/cyberframework (checked 2026-12-22; tier 1: government or public registry)

## Cite this page

Mimirwiki. "LeaderboardCoup." Version 9256d241, 2026-12-22. https://mimirwiki.com/wiki/jfrog-leaderboardcoup
---

Canonical page: [https://mimirwiki.com/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/wiki/jfrog-leaderboardcoup)
