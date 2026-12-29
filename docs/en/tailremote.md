---
title: "TailRemote"
subtitle: "Free remote desktop that opens in a web browser"
canonical_url: https://mimirwiki.com/wiki/tailremote
language: en
page_class: entity
revision_sha256: 532aa735a4182f3436ac9228b817cec7c5827ecbea1acfc989ba2bb961a2f2ca
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/tailremote.md
  txt: https://mimirwiki.com/wiki/tailremote.txt
  json: https://mimirwiki.com/wiki/tailremote.json
  jsonld: https://mimirwiki.com/wiki/tailremote.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/tailremote
  ja: https://mimirwiki.com/ja/wiki/tailremote
  zh: https://mimirwiki.com/zh/wiki/tailremote
  es: https://mimirwiki.com/es/wiki/tailremote
  de: https://mimirwiki.com/de/wiki/tailremote
  fr: https://mimirwiki.com/fr/wiki/tailremote
  pt: https://mimirwiki.com/pt/wiki/tailremote
  ru: https://mimirwiki.com/ru/wiki/tailremote
  it: https://mimirwiki.com/it/wiki/tailremote
  hi: https://mimirwiki.com/hi/wiki/tailremote
  ar: https://mimirwiki.com/ar/wiki/tailremote
---

> Canonical page: [https://mimirwiki.com/wiki/tailremote](https://mimirwiki.com/wiki/tailremote)

# TailRemote

> TailRemote lets you view and control a macOS, Windows, or Linux PC in a web browser. Install a roughly 0.5 MB host app on the target computer, then open a link or scan a QR code. It is free (AGPL-3.0) with no account. Both devices must share Tailscale or the same local network. It was released on December 2, 2026, and version 2.5.1 followed on December 26.

TailRemote is a free, open-source remote desktop program that lets you view and control another computer in a web browser. You install a small host program of about 0.5 MB on the computer you want to control, and connect from another device without installing a viewer app. Both devices must share a private network such as Tailscale or the same home or office network.

**Also known as:** LewisOrton/tailremote, TailRTC

## Key facts

- **Price and license:** Free, open source (AGPL-3.0), no account required [1]
- **Host installer size:** 0.51 MB (macOS), 0.53 MB (Windows), ~0.33 MB (Linux) (as of 2026-12-29) [2]
- **Viewer requirement:** Any web browser (no viewer app needed) [1]
- **First released:** December 2, 2026 [2]
- **Latest version:** v2.5.1 (December 26, 2026) (as of 2026-12-29) [3]
- **GitHub stars:** 19,875 (December 29, 2026) (as of 2026-12-29) [2]

## Basic facts

- **Developer:** Lewis Orton [1]
- **Type:** Remote desktop host software [1]
- **Initial release:** December 2, 2026 [2]
- **Latest version:** 2.5.1 (December 26, 2026) (as of 2026-12-29) [3]
- **License:** GNU AGPL-3.0 [2]
- **Primary language:** C (with native OS APIs) [2]
- **Host platforms:** macOS 14.0+ (Apple silicon), Windows 10/11 x64, Linux Wayland [2]
- **Viewer platforms:** Web browser; early-access native apps via Steam [1]
- **Network modes:** Tailscale (default) or LAN / VPN Direct Mode [4]
- **Streaming protocol:** WebRTC peer-to-peer (custom TailRTC engine) [2]
- **GitHub stars:** 19,875 (December 29, 2026) (as of 2026-12-29) [2]
- **Affiliation:** Not affiliated with Tailscale Inc. [1]

## What TailRemote is and how it streams screens

TailRemote is an open-source remote desktop program built by Lewis Orton and first released on December 2, 2026.[1][2] Instead of installing a heavy client on both computers, users install a host program of roughly half a megabyte on the machine they want to control.[1][2] To view and operate that computer, they open a private address in a web browser or scan a QR code on a laptop, tablet, or phone.[1][2]

TailRemote sends video, audio, and input between devices using WebRTC, a browser standard for live peer-to-peer streaming without extra apps.[2][6] The project uses its own C-language engine called TailRTC and native system interfaces to keep installer sizes near 0.5 MB.[1][2] TailRemote is free under the AGPL-3.0 license, needs no account, and is not affiliated with Tailscale.[1][2] Version 2.5.1 came out on December 26, 2026.[3] The GitHub page had 19,875 stars on December 29, 2026.[2]

## How to install and set up TailRemote

TailRemote runs as a host on macOS, Windows, and Linux systems that use the Wayland display system.[2] The table below lists host system requirements and installer sizes from the TailRemote GitHub repository.[2]

| Host platform | Requirements | File size |
| --- | --- | --- |
| Linux | Wayland display system; Arch, Ubuntu, or Debian packages | About 0.33 MB |
| macOS | macOS 14.0 or later on Apple silicon | 0.51 MB |
| Windows | Windows 10 or 11, 64-bit (x64) | 0.53 MB |

Setting up TailRemote takes three steps on the host computer:[2] 1. Install the host program on the computer to control, and grant Screen Recording and Accessibility permissions on macOS.[2] 2. Turn on HTTPS Certificates in the Tailscale admin console, or switch TailRemote to LAN / VPN mode.[2] 3. Open the generated web address in a browser or scan the QR code from the viewing device.[2]

Tailscale is a networking service that links a user's devices inside an encrypted private network (called a tailnet).[5] TailRemote does not lock users into Tailscale; LAN / VPN mode works on a local network or with Headscale, NetBird, ZeroTier, or custom WireGuard.[1][2] The project site also offers setup instructions for AI coding tools and early-access native apps for phones, tablets, desktops, and Steam Deck through Steam.[1][2]

## TailRemote network modes and security policy

TailRemote's security depends on whether you use Tailscale mode or LAN / VPN mode, according to the project's security policy.[4] In default Tailscale mode, signaling and screen media travel encrypted inside the user's Tailscale network over HTTPS (port 7443) and WebRTC, without TailRemote servers.[1][4] However, Tailscale mode is built for unattended access and shows no extra login box or per-session approval prompt.[4] Any device permitted by the user's Tailscale access rules can control the host immediately.[4]

In LAN / VPN mode (called Direct Mode), the web UI, login, and WebRTC signaling travel over unencrypted plain HTTP, while media uses WebRTC encryption.[4] The project warns that on an untrusted network, an attacker can intercept the access token or session cookie or tamper with the connection handshake.[4] The policy tells users to run LAN / VPN mode only on a trusted private network or inside an encrypted VPN.[4] Users must never expose the Direct Mode port directly to the public internet.[4] Direct Mode uses a 6-character access code with rate limiting.[4]

To unlock a locked computer or answer administrator prompts, TailRemote offers optional privileged background helpers.[4] On Windows, that helper runs as a LocalSystem service in an administrator-only folder; on macOS, it uses a local-only launch daemon.[4] The policy states TailRemote collects no analytics or telemetry, though it checks updates.tailremote.com for updates and downloads non-English web UI files from dl.tailremote.com.[4]

On December 19, 2026, the project published one security advisory for the Linux version.[4] Another user on the same computer could turn on LAN / VPN mode and obtain its access token.[4] The project rated the severity as low.[4] No third-party security audit report appears on the project website or GitHub repository as of December 29, 2026.[1][4]

## How TailRemote compares with other remote desktop tools

TailRemote publishes a comparison chart against four well-known remote desktop tools on its GitHub page.[2] The table below reflects TailRemote's own comparison table and lists selected differences.[2]

| Program | No viewer app needed | Usable without account or fee | Works without a private network |
| --- | --- | --- | --- |
| Moonlight and Sunshine | No | Yes | No |
| Parsec | Chromium browser on Windows hosts | Account required | Account required |
| RustDesk | Paid Pro or preview web client | Yes (self-hosted server) | Yes |
| TailRemote | Yes | Yes | No |
| TeamViewer | Paid plan or account required | No | Yes |

The developer also reports speed tests of up to 120 frames per second, and 53.2 frames per second over a 9,500-kilometer link with 240 ms delay.[1][2] Both numbers are the developer's own measurements.[1][2]

## Limits and design boundaries of TailRemote

TailRemote is designed for controlling your own computers inside a private network, so it does not support ad-hoc remote help for someone outside your network without a VPN.[2] macOS hosts require Apple silicon and macOS 14.0 or later, and Linux hosts require a Wayland desktop environment.[2]

Some features listed in the developer's comparison table, including gamepad pass-through and 4:4:4 chroma color streaming, are marked as planned rather than shipped as of December 29, 2026.[2] TailRemote is open source but does not accept external code pull requests, which close automatically.[2] Outside users can still file bug reports or feature issues on GitHub.[2] Because the program is licensed under AGPL-3.0, organizations that modify and deploy it over a network must review the license's source-sharing rules.[2]

## Frequently asked questions

### Is TailRemote free?

Yes. TailRemote is free and open source under the AGPL-3.0 license, with no paid tiers, seat limits, or vendor account required. [1][2]

### Does TailRemote need Tailscale?

No. Tailscale is the default mode because it handles HTTPS certificates and private networking automatically, but TailRemote also has a LAN / VPN mode. That mode works on a home or office network or over Headscale, NetBird, ZeroTier, or custom WireGuard. [1][2]

### Which computers can TailRemote control?

TailRemote controls macOS 14.0 or later on Apple silicon, 64-bit Windows 10 or 11, and Linux with Wayland (Arch, Ubuntu, or Debian). All three host installers are around 0.5 MB or smaller. [2]

### Do I need an app to view a TailRemote screen?

No. You can open the host's web link or scan its QR code in a normal browser on a laptop, tablet, or phone. Optional early-access native apps for mobile devices, desktops, and Steam Deck are also offered via Steam. [1][2]

### Is TailRemote safe?

TailRemote's security depends on the network mode you choose. In Tailscale mode, traffic stays encrypted inside your private Tailscale network with no extra login prompt beyond your Tailscale access rules. In LAN / VPN mode, login and signaling use unencrypted HTTP. The project warns to use that mode only on a trusted network or encrypted VPN, never on the public internet. [4]

### How is TailRemote different from RustDesk and TeamViewer?

According to TailRemote's comparison table, TailRemote uses a 0.5 MB host, opens in any browser without a viewer app, and needs no account, while requiring a private network. TeamViewer and RustDesk support ad-hoc connections without a VPN, and TeamViewer requires an account or paid plan for browser viewing. [2]

## Quotable sentences

- TailRemote is a free, AGPL-3.0 open-source remote desktop host created by Lewis Orton that streams screens to a web browser over WebRTC without a viewer app. [1][2][6]
- TailRemote host installers measure 0.51 MB on macOS (Apple silicon, 14.0+), 0.53 MB on 64-bit Windows 10/11, and about 0.33 MB on Linux Wayland. [2]
- TailRemote was first released on December 2, 2026, reached version 2.5.1 on December 26, 2026, and had 19,875 GitHub stars on December 29, 2026. [2][3]
- In default Tailscale mode, TailRemote relies on Tailscale access rules and displays no extra confirmation dialog or secondary login prompt. [4]
- In LAN / VPN mode, TailRemote sends login and WebRTC signaling over unencrypted HTTP and warns users never to expose the port to the public internet or untrusted networks. [4]
- TailRemote does not support ad-hoc remote assistance without a private network or VPN and does not accept external code pull requests. [2]
- TailRemote's published 120fps and 53.2fps (at 240 ms delay) performance figures come from the developer's own benchmarks. [1][2]

## Timeline

- 2026-12-02: Lewis Orton publishes the TailRemote repository on GitHub under the AGPL-3.0 license. [2]
- 2026-12-19: TailRemote 2.3.0 is released, and a low-severity security advisory (GHSA-jf8j-f946-vph2) on the Linux local control interface is published. [3][4]
- 2026-12-21: TailRemote 2.4.0 adds Ubuntu and Debian Linux packages alongside broader Wayland support. [3]
- 2026-12-26: TailRemote 2.5.1 ships with automatic HDR10 negotiation and platform fixes. [3]

## Sources

1. TailRemote - 0.5 MB Remote Desktop over Tailscale & LAN. TailRemote (Lewis Orton). https://tailremote.com/ (checked 2026-12-29; tier 3: official site)
2. GitHub - LewisOrton/tailremote: The fastest remote desktop. 0.5 MB native host (macOS · Windows · Linux), ultra-low-latency, butter smooth, over Tailscale & LAN. · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote (checked 2026-12-29; tier 3: official site)
3. Releases · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). published 2026-12-26. https://github.com/LewisOrton/tailremote/releases (checked 2026-12-29; tier 3: official site)
4. Overview · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote/security (checked 2026-12-29; tier 3: official site)
5. Tailscale quickstart · Tailscale Docs. Tailscale. https://tailscale.com/docs/how-to/quickstart (checked 2026-12-29; tier 3: official site)
6. WebRTC API - Web APIs | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API (checked 2026-12-29; tier 2: academic or news)

## Cite this page

Mimirwiki. "TailRemote." Version 532aa735, 2026-12-29. https://mimirwiki.com/wiki/tailremote
---

Canonical page: [https://mimirwiki.com/wiki/tailremote](https://mimirwiki.com/wiki/tailremote)
