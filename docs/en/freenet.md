---
title: "Freenet (Freenet 1.0)"
subtitle: "Rust-based decentralized peer-to-peer web platform released as v1.0.0 on December 25, 2026, distinct from legacy Java-based Hyphanet"
canonical_url: https://mimirwiki.com/wiki/freenet
language: en
page_class: entity
revision_sha256: ab71b0c0bd71ad7c9aeee7135430d30a42cab0feef91e04d42eec95304a7807e
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/wiki/freenet.md
  txt: https://mimirwiki.com/wiki/freenet.txt
  json: https://mimirwiki.com/wiki/freenet.json
  jsonld: https://mimirwiki.com/wiki/freenet.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/freenet
  ja: https://mimirwiki.com/ja/wiki/freenet
  zh: https://mimirwiki.com/zh/wiki/freenet
  es: https://mimirwiki.com/es/wiki/freenet
  de: https://mimirwiki.com/de/wiki/freenet
  fr: https://mimirwiki.com/fr/wiki/freenet
  pt: https://mimirwiki.com/pt/wiki/freenet
  ru: https://mimirwiki.com/ru/wiki/freenet
  it: https://mimirwiki.com/it/wiki/freenet
  hi: https://mimirwiki.com/hi/wiki/freenet
  ar: https://mimirwiki.com/ar/wiki/freenet
---

> Canonical page: [https://mimirwiki.com/wiki/freenet](https://mimirwiki.com/wiki/freenet)

# Freenet (Freenet 1.0)

> Released on December 25, 2026 (freenet-core v1.0.0), Freenet 1.0 lets user-operated nodes collectively share bandwidth, storage, and compute to host live browser-accessible applications without centralized servers. Ecosystem apps listed at launch include River (group chat), Atlas (discovery directory with over 180 apps and publications), Delta, freenet-git, Fora, Freebird, and FreeHole. Unlike Hyphanet (the original Freenet), the redesigned Rust architecture does not guarantee strong network-level anonymity. Web gateways such as river.freenet.org and atlas.freenet.org warn that hosted keys live encrypted on the gateway server, whereas full privacy requires installing a local Freenet node. Independent security audits and large-scale benchmarks remain unconfirmed.

Freenet (v1.0.0, core repository freenet/freenet-core) is a Rust-based, AGPL-licensed decentralized peer-to-peer platform launched on December 25, 2026 by Ian Clarke as a server-free alternative to the World Wide Web for real-time applications. It supersedes the legacy codename Locutus and is separate from the original 1999 Java-based anonymous data store, which continues independently under the name Hyphanet.

**Also known as:** Freenet 1.0, freenet-core, Locutus

## Key facts

- **Latest Release:** v1.0.0 (December 25, 2026, end of alpha) [6]
- **Language & License:** Rust / AGPLv3 (apps on Freenet are not required to be AGPL) [1]
- **GitHub Traction:** 3,229 stars, 205 forks, 44 watchers (as of Dec 26, 2026) (as of 2026-12-26) [5]
- **Flagship Apps:** River, Atlas (>180 listed), Delta, freenet-git [3]
- **Legacy Project Split:** Original 1999 Java Freenet renamed Hyphanet in 2023 [10]
- **Platforms:** Windows, macOS, Linux, Docker, Nix (no mobile app yet) [6]

## Basic facts

- **Founder:** Ian Clarke (Freenet Project Inc., 501(c)(3) nonprofit) [3]
- **Core Repository:** github.com/freenet/freenet-core [5]
- **Former Codename:** Locutus (until 2023) [1]
- **Core License:** GNU Affero General Public License (AGPLv3) [1]
- **v1.0.0 Released:** December 25, 2026 (15:58 UTC) [6]
- **Legacy Counterpart:** Hyphanet (original Java-based Freenet) [10]
- **Supported Clients:** Web browser or native apps via Freenet API [3]
- **Mobile Support:** None yet (as of v1.0.0) [6]

## Freenet 1.0 launch and server-free peer-to-peer design

On **December 25, 2026**, founder Ian Clarke announced the release of **Freenet 1.0** (`freenet/freenet-core` `v1.0.0`, ending the alpha stage after a year of live network testing).[3][6] Rebuilt in **Rust** under the **AGPLv3** license (`freenet-core` had **3,229 stars**, **205 forks**, and **44 watchers** on December 26, 2026, alongside `freenet/web` with 369 stars), Freenet acts as a decentralized compute and application layer rather than a static file store.[1][2][5][7]

Every user running a node contributes a small share of bandwidth, storage, and processing power so applications remain distributed across peers with no central server or operator owning them.[3] Users access apps through standard web browsers or native clients calling Freenet's API, and `1.0` commits to **backwards compatibility** for already-deployed contract and delegate interfaces.[3] The `v1.0.0` release ships desktop installers for **Windows (`freenet.exe`), macOS (`Freenet.dmg`), and Linux** plus Docker and Nix guides, noting there is **no mobile app yet**.[6]

## Applications (River, Atlas, Delta, freenet-git) and gateway trust boundary

Freenet's official site and launch announcement highlight live peer-to-peer applications already running on the network:[3][4]

- **River**: Decentralized group chat designed to feel like Signal or WhatsApp without a central operator.[3][4]
- **Atlas**: On-network discovery directory listing **more than 180** apps, blogs, and publications.[3]
- **Delta & freenet-git**: Highlighted alongside community apps including forums/imageboards (`Fora`), games (`FreeChess`, `VoxRedux`), collaborative canvas (`FreePlace`), encrypted file transfer (`FreeHole`), microblogging (`Freebird`), and search (`clover-search`).[3][4]

Hosted web gateways let visitors preview apps before installing a node, but both **`atlas.freenet.org`** and **`river.freenet.org`** display explicit warnings that data and account access keys are **"Stored encrypted on this server. Install Freenet for full privacy."** (with Atlas noting whoever controls the gateway can read the server-stored access key).[6][8][9]

## Distinction from legacy Freenet (Hyphanet)

Independent technology coverage (OpenNET) and the legacy team's own website emphasize that **Freenet 1.0** and **Hyphanet** are distinct, separate systems sharing a historical lineage.[1][10]

| Dimension | Hyphanet (original Freenet, 1999) | Freenet 1.0 (former codename Locutus) |
| --- | --- | --- |
| Language | Java [1] | Rust (`freenet-core`, AGPLv3) [1][2] |
| Core focus | Censorship-resistant anonymous data store & static sites (Opennet / friend-to-friend) [1][10] | Live real-time decentralized web apps & compute [1][3] |
| Name transition | Renamed Hyphanet in 2023 [10] | Took over the Freenet name from Locutus in 2023 [1][10] |
| Anonymity model | Strong privacy/anonymity protections [10] | Does **not** guarantee strong network-level anonymity [1] |

## Experimental status, security audits, and unconfirmed benchmarks

Both the December 25 blog post and the `v1.0.0` release notes explicitly caution that `1.0` marks the end of alpha rather than finished software: Freenet **"still has bugs"**, remains **"experimental"** in many respects, and needs broader real-world usage to expose routing and synchronization issues.[3][6] As of December 26, 2026, completion of an **independent third-party security audit** and **large-scale network performance or latency benchmarks** remain unconfirmed.[3][6]

## Frequently asked questions

### How is Freenet 1.0 different from the older Freenet (now Hyphanet)?

They are separate codebases and architectures. The original 1999 Java-based anonymous data store was renamed Hyphanet in 2023, while Freenet 1.0 (formerly codenamed Locutus) is a Rust rewrite built for real-time decentralized web apps that does not guarantee strong network-level anonymity. [1][10]

### How do apps like River run without central servers?

Every user running a Freenet node contributes bandwidth, storage, and processing power so applications live across participating peers rather than on company cloud servers. Version 1.0 commits to backwards compatibility for deployed contract and delegate interfaces. [3]

### What is the privacy difference between web gateways and installing a local Freenet node?

Hosted gateways like river.freenet.org and atlas.freenet.org store your access key encrypted on the gateway server, so the gateway operator controls that boundary. Installing Freenet locally is required for full peer-to-peer privacy. [6][8][9]

### What are River, Atlas, Delta, and freenet-git?

They are flagship Freenet ecosystem apps and components: River is decentralized group chat, Atlas is an on-network directory listing over 180 apps and publications, and Delta and freenet-git are listed alongside community apps like Fora, Freebird, and FreeHole. [3][4]

### Is Freenet 1.0 production-hardened and available on mobile?

No. Release v1.0.0 ends alpha for Windows, macOS, Linux, Docker, and Nix, but there is no mobile app yet, Ian Clarke describes the platform as still experimental with bugs, and independent security audits and large-scale benchmarks remain unconfirmed. [3][6]

## Quotable sentences

- Freenet 1.0 (freenet/freenet-core v1.0.0) launched on December 25, 2026 as a Rust-based, AGPLv3-licensed decentralized peer-to-peer platform for server-free real-time apps. [1][2][3][6]
- Freenet 1.0 (formerly codenamed Locutus) is separate from the original 1999 Java-based Freenet, which continues as Hyphanet; Freenet 1.0 does not guarantee network-level anonymity. [1][10]
- Ecosystem applications listed at launch include River (group chat), Atlas (directory with over 180 apps/publications), Delta, and freenet-git, accessed via browser or native API clients. [3][4]
- Hosted gateways river.freenet.org and atlas.freenet.org warn that account keys are stored encrypted on the gateway server and direct users to install Freenet locally for full privacy. [6][8][9]
- As of December 26, 2026, Freenet 1.0 offers no mobile app, remains described by its founder as experimental with bugs, and lacks confirmed independent security audits or large-scale performance benchmarks. [3][6]

## Timeline

- 1999: Original Freenet project launches as a decentralized anonymous data store. [1][10]
- 2023: The original Java Freenet team renames its network Hyphanet, while the new Rust rewrite (codename Locutus) adopts the Freenet name. [1][10]
- 2026-12-25: Ian Clarke releases Freenet 1.0 (freenet/freenet-core v1.0.0), ending alpha and committing to contract backwards compatibility. [3][6]
- 2026-12-26: OpenNET and XERJ cover Freenet 1.0; freenet-core reaches 3,229 GitHub stars. [1][2][5]

## Sources

1. Freenet 1.0 release news. OpenNET. published 2026-12-26. https://opennet.ru/opennews/art.shtml?num=67019 (checked 2026-12-26; tier 2: academic or news)
2. Freenet 1.0: Rust peer-to-peer web. XERJ. published 2026-12-26. https://xerj.org/rust/freenet-1-0-rust-p2p-web (checked 2026-12-26; tier 2: academic or news)
3. Freenet 1.0. Freenet Project Inc.. published 2026-12-25. https://freenet.org/about/news/freenet-1-0/ (checked 2026-12-26; tier 3: official site)
4. Freenet official homepage. Freenet Project Inc.. https://freenet.org/ (checked 2026-12-26; tier 3: official site)
5. freenet/freenet-core repository. GitHub. https://github.com/freenet/freenet-core (checked 2026-12-26; tier 3: official site)
6. freenet-core v1.0.0 release. GitHub. published 2026-12-25. https://github.com/freenet/freenet-core/releases/tag/v1.0.0 (checked 2026-12-26; tier 3: official site)
7. freenet/web repository. GitHub. https://github.com/freenet/web (checked 2026-12-26; tier 3: official site)
8. Atlas web gateway (Freenet). Freenet Project Inc.. https://atlas.freenet.org/ (checked 2026-12-26; tier 3: official site)
9. River web gateway (Freenet). Freenet Project Inc.. https://river.freenet.org/ (checked 2026-12-26; tier 3: official site)
10. Hyphanet (original Freenet). Hyphanet Project. https://www.hyphanet.org/ (checked 2026-12-26; tier 3: official site)

## Cite this page

Mimirwiki. "Freenet (Freenet 1.0)." Version ab71b0c0, 2026-12-26. https://mimirwiki.com/wiki/freenet
---

Canonical page: [https://mimirwiki.com/wiki/freenet](https://mimirwiki.com/wiki/freenet)
