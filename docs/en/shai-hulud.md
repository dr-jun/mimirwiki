---
title: "Shai-Hulud (Supply Chain Worm)"
subtitle: "Self-propagating software supply chain worm family targeting npm, GitHub, and developer credentials"
canonical_url: https://mimirwiki.com/wiki/shai-hulud
language: en
page_class: entity
revision_sha256: ff27c288003701afe4f3d9758a68adb620d32b9ae21dc556716b5a6afff4285b
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/shai-hulud.md
  txt: https://mimirwiki.com/wiki/shai-hulud.txt
  json: https://mimirwiki.com/wiki/shai-hulud.json
  jsonld: https://mimirwiki.com/wiki/shai-hulud.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/shai-hulud
  ja: https://mimirwiki.com/ja/wiki/shai-hulud
  zh: https://mimirwiki.com/zh/wiki/shai-hulud
  es: https://mimirwiki.com/es/wiki/shai-hulud
  de: https://mimirwiki.com/de/wiki/shai-hulud
  fr: https://mimirwiki.com/fr/wiki/shai-hulud
  pt: https://mimirwiki.com/pt/wiki/shai-hulud
  ru: https://mimirwiki.com/ru/wiki/shai-hulud
  it: https://mimirwiki.com/it/wiki/shai-hulud
  hi: https://mimirwiki.com/hi/wiki/shai-hulud
  ar: https://mimirwiki.com/ar/wiki/shai-hulud
---

> Canonical page: [https://mimirwiki.com/wiki/shai-hulud](https://mimirwiki.com/wiki/shai-hulud)

# Shai-Hulud (Supply Chain Worm)

> Shai-Hulud is a self-propagating supply chain worm family that emerged in September 2025, stealing npm, GitHub, and cloud credentials to automatically infect additional packages. Later waves included Shai-Hulud 2.0, Mini Shai-Hulud (npm and PyPI), and ChainDrop in August 2026. Full threat-actor attribution remains unconfirmed, and defenders emphasize disabling install scripts, rotating secrets, and using short-lived tokens.

Shai-Hulud is a family of self-propagating software supply chain worms first observed in September 2025 targeting the npm package ecosystem and developer CI/CD pipelines. Rather than relying solely on isolated typosquatting, variants harvest developer, repository, and cloud credentials from infected machines or build runners and automatically republish tainted versions of downstream packages reachable by those tokens. Between late 2025 and August 2026, security researchers documented multiple waves, including Shai-Hulud 2.0, Mini Shai-Hulud (spanning both npm and PyPI), and the August 2026 ChainDrop campaign. Overall authorship across the campaigns remains unconfirmed, though Palo Alto Networks Unit 42 attributed May 2026 Mini Shai-Hulud waves to TeamPCP while noting copycat activity complicates attribution.

**Also known as:** Shai-Hulud, Shai-Hulud 2.0, Mini Shai-Hulud, ChainDrop

## Key facts

- **First observed wave:** September 15, 2025 (180+ npm packages in 24h) [2]
- **ChainDrop wave scale:** 400+ distinct packages (Veracode/Unit 42) / 1,300+ package versions (CSA) (as of 2026-08-06) [1]
- **Affected ecosystems:** npm (all waves); PyPI also hit in May 2026 Mini Shai-Hulud [3]
- **Attribution status:** Unconfirmed overall; Unit 42 attributed May 2026 waves to TeamPCP (as of 2026-07-15) [4]

## Basic facts

- **Category:** Self-propagating software supply chain worm family [1]
- **First documented wave:** 2025-09-15 (npm) [2]
- **Named waves:** Shai-Hulud, Shai-Hulud 2.0, Shai-Hulud: The Third Coming, Mini Shai-Hulud, ChainDrop [1]
- **Targeted registries:** npm (primary), PyPI (May 2026 wave) [3]
- **Execution stage:** Package lifecycle scripts (postinstall / preinstall) [2]
- **Primary targets:** npm tokens, GitHub tokens, cloud/CI/CD credentials, local IDE hooks [6]
- **Attribution:** Overall unconfirmed; copycats noted [4]
- **Key reporting bodies:** CSA Singapore, AWS Security, Microsoft, Unit 42, Veracode [1]

## Shai-Hulud variants and documented campaign timeline

Security advisories distinguish several waves between September 2025 and August 2026, noting differences in scale metrics (distinct packages versus published versions) and how researchers classify later variants.[1][3][4]

| Campaign / name | Reported window | Scope reported by sources | Classification in source |
| --- | --- | --- | --- |
| Shai-Hulud (initial) | September 15, 2025 | 180+ npm packages within 24 hours (AWS) | Initial self-propagating worm wave (following the separate Sept 8 Chalk/Debug compromise of 18 packages) |
| Shai-Hulud 2.0 | Nov 24 to Dec 1, 2025 | Hundreds of npm packages including maintainer accounts tied to Zapier, PostHog, and Postman (Microsoft) | Second major wave adding `preinstall` execution and Bun-based payloads |
| Shai-Hulud: The Third Coming | Started April 22, 2026 | Noted by Unit 42 (package count not stated in summary) | Separate April 2026 campaign referencing the Shai-Hulud name |
| Mini Shai-Hulud | April 29 and May 11, 2026 | 170+ npm and 2 PyPI packages across 404 versions (Microsoft) | Resurgence tracked by Microsoft as spanning npm and PyPI simultaneously |
| ChainDrop | Early August 2026 (advisory Aug 6) | 400+ distinct packages (Veracode, Unit 42) or 1,300+ package versions / 2B monthly downloads (CSA Singapore), incl. `keyv`, `cacheable`, `flat-cache` | CSA calls it a "variant from the Shai-Hulud malware family"; Veracode quotes Microsoft identifying it as a "Mini Shai-Hulud variant" |

Overall attribution for the initial Shai-Hulud wave, Shai-Hulud 2.0, and ChainDrop is not confirmed in the reviewed advisories.[1][2][3] Palo Alto Networks Unit 42 attributed two May 2026 Mini Shai-Hulud waves to `TeamPCP`, while cautioning that copycat activity makes subsequent attribution increasingly difficult.[4]

## Shai-Hulud conceptual mechanism and evolution

Unlike one-off typosquatting packages, a supply chain worm weaponizes standard package-installation workflows and trusted maintainer identities.[2][5]

- **Initial trigger during installation:** Early September 2025 infections leveraged `postinstall` hooks, whereas Shai-Hulud 2.0, Mini Shai-Hulud, and ChainDrop shifted toward `preinstall` lifecycle scripts or optional dependencies so code executes automatically during routine dependency installation before tests or reviews run.[2][3][6]
- **Credential harvesting:** Once running inside a developer workstation or CI/CD runner, variants scan files, cloud metadata endpoints, or (in ChainDrop, per Unit 42) live build-runner memory for npm publishing tokens, GitHub tokens, cloud credentials, Kubernetes/Vault secrets, and SSH keys.[3][5][6]
- **Self-propagation and persistence:** Recovered publishing tokens are used to download legitimate downstream packages, inject the loader without visibly breaking expected functionality, bump patch versions, and republish them.[5][6] Later variants also established persistence inside local developer tooling such as VS Code or Claude Code configuration hooks, created fallback GitHub repositories for exfiltration (sometimes impersonating well-known developer names in commit metadata or bearing descriptions referencing Shai-Hulud), and in ChainDrop queried Ethereum smart contracts to dynamically locate command-and-control infrastructure.[1][3][5][6]

Veracode additionally flagged that multiple waves of ChainDrop carried valid provenance or SLSA signatures, demonstrating that signature presence alone cannot be relied upon to catch compromised releases published through stolen maintainer credentials.[5]

## Shai-Hulud defensive controls and incident response recommendations

Advisories from CSA Singapore, AWS Security, Microsoft, Palo Alto Networks Unit 42, and Veracode converge on layered preventive controls and rapid credential containment rather than point-in-time vulnerability scanning alone.[1][2][3][4][5][6]

- **Execution control and dependency hygiene:** Disable automatic lifecycle scripts during installation (`--ignore-scripts`) where feasible, enforce dependency lockfiles pinned to verified versions or commit SHAs, apply package cooldown periods before adopting newly published releases, maintain up-to-date software and pipeline bills of materials (SBOMs and PBOMs), and run continuous software composition analysis (SCA) or package firewalls across repositories and CI/CD pipelines.[1][5][6]
- **Credential hardening:** Eliminate long-lived publishing and cloud tokens in favor of short-lived OpenID Connect (OIDC) authentication and npm trusted publishing, apply least-privilege scopes to CI/CD identities, and enforce phishing-resistant multi-factor authentication (such as WebAuthn rather than TOTP alone) and commit-signature verification.[2][3][6]
- **Containment and recovery after exposure:** Treat any workstation or build runner that installed an affected package as potentially compromised; isolate and rebuild it from clean sources, revoke and rotate all reachable npm, GitHub, cloud, SSH, Kubernetes, and Vault secrets immediately, and audit GitHub repositories, Actions workflows, and developer-tool hooks for unauthorized additions or repositories bearing Shai-Hulud markers.[1][2][3][5]
- **Egress and runtime monitoring:** Restrict outbound network egress from CI/CD runners, use ephemeral build agents, and correlate endpoint, container, and runtime telemetry to detect unexpected script launches or secret-access anomalies.[3][6]

## Shai-Hulud reporting limits and unconfirmed details

As of December 23, 2026, key public facts remain unconfirmed across official advisories.[1][4] First, no law-enforcement indictment or conclusive multi-agency attribution identifies the operators behind the initial September 2025 Shai-Hulud worm, Shai-Hulud 2.0, or the August 2026 ChainDrop campaign, and Unit 42 specifically noted copycat activity blurs attribution.[1][4] Second, total financial losses across affected organizations worldwide are not publicly compiled in the reviewed advisories.[1][5]

Third, reported package counts vary depending on whether advisories count distinct packages (for example, 400+ in Veracode and Unit 42 for ChainDrop) or individual published versions (1,300+ package versions in CSA Singapore), and the reviewed sources do not announce a firm schedule for fully automated malicious-package blocking across npm and PyPI.[1][5][6]

## Frequently asked questions

### Is ChainDrop considered part of the Shai-Hulud family?

Yes, in the wording of official advisories. CSA Singapore describes ChainDrop as a self-propagating variant from the Shai-Hulud malware family, and Veracode cites Microsoft Threat Intelligence identifying it as a Mini Shai-Hulud variant. [1][5]

### Who is behind Shai-Hulud and ChainDrop?

Overall attribution for the initial Shai-Hulud wave, Shai-Hulud 2.0, and ChainDrop remains unconfirmed in reviewed advisories. Palo Alto Networks Unit 42 attributed May 2026 Mini Shai-Hulud waves to TeamPCP while warning that copycat activity complicates future attribution. [1][4]

### Do provenance or SLSA signatures guarantee a package is safe from ChainDrop?

No. Veracode reported that valid provenance/SLSA signatures appeared on multiple waves of ChainDrop because legitimate maintainer credentials were used to publish malicious updates. [5]

### What are the highest-priority defenses recommended by security agencies?

Key recommendations include disabling install lifecycle scripts (`--ignore-scripts`), pinning dependencies and using package cooldowns, switching to short-lived OIDC or npm trusted publishing with WebAuthn 2FA, isolating and rebuilding compromised CI/CD runners, and immediately rotating all reachable tokens and cloud secrets. [1][2][3][6]

## Quotable sentences

- The initial Shai-Hulud npm worm emerged on September 15, 2025, compromising over 180 npm packages within 24 hours according to AWS Security. [2]
- Microsoft documented Shai-Hulud 2.0 (November 24 to December 1, 2025) and the May 11, 2026 Mini Shai-Hulud resurgence spanning over 170 npm packages and 2 PyPI packages across 404 malicious versions. [3]
- CSA Singapore classifies ChainDrop (August 2026) as a variant of the Shai-Hulud family affecting over 1,300 npm package versions with a combined 2 billion monthly downloads; Veracode and Unit 42 cite over 400 distinct packages. [1][5][6]
- Overall authorship of Shai-Hulud and ChainDrop is unconfirmed, though Unit 42 attributed May 2026 Mini Shai-Hulud waves to TeamPCP while noting copycat activity. [4]
- Veracode reported that multiple ChainDrop waves carried valid provenance/SLSA signatures, so signature verification alone did not prevent compromise. [5]
- Defenders recommend disabling lifecycle scripts (`--ignore-scripts`), rotating exposed credentials, adopting short-lived OIDC and trusted publishing with WebAuthn 2FA, and enforcing ephemeral CI/CD runners and SBOM/PBOM tracking. [1][2][3][6]

## Timeline

- 2025-09-08: Separate Chalk/Debug npm maintainer compromise affects 18 packages (one week before Shai-Hulud). [2]
- 2025-09-15: Initial Shai-Hulud self-propagating npm worm compromises more than 180 packages within 24 hours. [2]
- 2025-11-24: Shai-Hulud 2.0 begins using preinstall hooks and Bun-based payloads (observed through December 1, 2025). [3]
- 2026-04-22: Unit 42 observes a campaign using the string 'Shai-Hulud: The Third Coming', followed by Mini Shai-Hulud on April 29. [4]
- 2026-05-11: Microsoft documents the Mini Shai-Hulud resurgence spanning both npm and PyPI (404 malicious versions). [3]
- 2026-08-06: CSA Singapore issues advisory AD-2026-009 on the ChainDrop variant affecting keyv and related npm packages. [1]

## Sources

1. Ongoing npm Supply Chain Attack Affecting Keyv and Related Packages ("Shai-Hulud" Worm). Cyber Security Agency of Singapore (CSA). published 2026-08-06. https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-009/ (checked 2026-12-23; tier 1: government or public registry)
2. Defending against supply chain attacks like Chalk/Debug and the Shai-Hulud worm. AWS Security Blog. published 2025-10-02. https://aws.amazon.com/blogs/security/defending-against-supply-chain-attacks-like-chalk-debug-and-the-shai-hulud-worm/ (checked 2026-12-23; tier 2: academic or news)
3. Shai-Hulud 2.0: Guidance for detecting, investigating, and defending against the supply chain attack. Microsoft Security Blog. published 2025-12-09. https://www.microsoft.com/en-us/security/blog/2025/12/09/shai-hulud-2-0-guidance-for-detecting-investigating-and-defending-against-the-supply-chain-attack/ (checked 2026-12-23; tier 2: academic or news)
4. The npm Threat Landscape: Attack Surface and Mitigations (Updated July 15). Palo Alto Networks Unit 42. published 2026-07-15. https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/ (checked 2026-12-23; tier 2: academic or news)
5. What To Do About ChainDrop and Software Supply Chain Security. Veracode Threat Research. published 2026-08-07. https://www.veracode.com/blog/chaindrop-npm-supply-chain-worm/ (checked 2026-12-23; tier 2: academic or news)
6. Connecting the Dots: Securing the Overlooked Corners of the Software Development Lifecycle (SDLC) Supply Chain. Palo Alto Networks Unit 42. published 2026-08-21. https://unit42.paloaltonetworks.com/sdlc-supply-chain/ (checked 2026-12-23; tier 2: academic or news)

## Cite this page

Mimirwiki. "Shai-Hulud (Supply Chain Worm)." Version ff27c288, 2026-12-23. https://mimirwiki.com/wiki/shai-hulud
---

Canonical page: [https://mimirwiki.com/wiki/shai-hulud](https://mimirwiki.com/wiki/shai-hulud)
