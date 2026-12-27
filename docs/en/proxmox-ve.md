---
title: "Proxmox Virtual Environment (Proxmox VE)"
subtitle: "Open-source enterprise server virtualization platform combining KVM, LXC, clustering, and software-defined storage"
canonical_url: https://mimirwiki.com/wiki/proxmox-ve
language: en
page_class: entity
revision_sha256: f22b0a9b49722a1e1ee1a9c162f7b34b2f1103ee0055874a08869e67475a0cf5
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/wiki/proxmox-ve.md
  txt: https://mimirwiki.com/wiki/proxmox-ve.txt
  json: https://mimirwiki.com/wiki/proxmox-ve.json
  jsonld: https://mimirwiki.com/wiki/proxmox-ve.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/proxmox-ve
  ja: https://mimirwiki.com/ja/wiki/proxmox-ve
  zh: https://mimirwiki.com/zh/wiki/proxmox-ve
  es: https://mimirwiki.com/es/wiki/proxmox-ve
  de: https://mimirwiki.com/de/wiki/proxmox-ve
  fr: https://mimirwiki.com/fr/wiki/proxmox-ve
  pt: https://mimirwiki.com/pt/wiki/proxmox-ve
  ru: https://mimirwiki.com/ru/wiki/proxmox-ve
  it: https://mimirwiki.com/it/wiki/proxmox-ve
  hi: https://mimirwiki.com/hi/wiki/proxmox-ve
  ar: https://mimirwiki.com/ar/wiki/proxmox-ve
---

> Canonical page: [https://mimirwiki.com/wiki/proxmox-ve](https://mimirwiki.com/wiki/proxmox-ve)

# Proxmox Virtual Environment (Proxmox VE)

> Proxmox VE is an AGPLv3-licensed open-source virtualization platform combining KVM virtual machines, LXC containers, multi-master clustering, and integrated disaster recovery. Its latest release, Proxmox VE 9.3 (November 25, 2026), runs on Debian Trixie (13.8) with Kernel 7.0 (7.3 optional), QEMU 11.1, LXC 7.0, ZFS 2.4, and Ceph Tentacle/Umbrella, while optional enterprise subscriptions cost €120, €370, €550, or €1,100 per CPU socket per year. On December 22, 2026, Proxmox issued advisory PSA-2026-00144-1 patching five console vulnerabilities, including CVE-2026-157312 (CVSS 3.1: 9.9, CVSS 4.0: 9.4), in spiceterm (<3.4.3) and vncterm (<1.9.3); xterm.js-based consoles were not affected, and no in-the-wild exploitation was confirmed as of December 25, 2026.

Proxmox Virtual Environment (Proxmox VE) is an open-source server virtualization management platform developed by Proxmox Server Solutions GmbH. Licensed under the GNU Affero General Public License v3 (AGPLv3), it integrates the KVM hypervisor, Linux Containers (LXC), software-defined storage, networking, and high-availability clustering into a single web-based and CLI management stack.

**Also known as:** Proxmox VE, PVE, Proxmox Virtual Environment

## Key facts

- **Developer:** Proxmox Server Solutions GmbH [2]
- **License:** GNU Affero General Public License v3 (AGPLv3) [2]
- **Latest release:** Proxmox VE 9.3 (November 25, 2026) (as of 2026-11-25) [3]
- **Subscription pricing:** €120 / €370 / €550 / €1,100 per CPU socket/year [4]
- **Security advisory PSA-2026-00144-1:** Fixed in spiceterm >= 3.4.3, vncterm >= 1.9.3 (as of 2026-12-22) [5]

## Basic facts

- **Product:** Proxmox Virtual Environment (Proxmox VE) [1]
- **Developer:** Proxmox Server Solutions GmbH [2]
- **License:** GNU AGPLv3 [2]
- **Core virtualization:** KVM (full VMs) & LXC (containers) [1]
- **Latest release:** 9.3 (released Nov. 25, 2026) (as of 2026-11-25) [3]
- **Base OS (9.3):** Debian Trixie (13.8), Kernel 7.0 (7.3 optional) [3]
- **Key components (9.3):** QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph 20.2.5 / 21.2.0 [3]
- **Annual subscription tiers:** €120 / €370 / €550 / €1,100 per socket [4]

## Overview and architecture

**Proxmox Virtual Environment (Proxmox VE)** is an open-source, Debian-based server virtualization management platform developed and maintained by **Proxmox Server Solutions GmbH**.[1][2] Released under the **GNU Affero General Public License, version 3 (AGPLv3)**, it combines **KVM full virtualization** (for Linux and Windows virtual machines) with lightweight **Linux Containers (LXC)** on a single software-defined platform.[1][2]

Administrators manage compute nodes, software-defined storage, software-defined networking, backups, and high-availability (HA) multi-master clusters through an integrated web interface or command-line tools.[1][2][4] Proxmox VE can be installed on bare metal from ISO images or on top of an existing Debian installation.[2]

## Proxmox VE 9.3 release and highlights

**Proxmox VE 9.3** was released on **November 25, 2026**, built on **Debian Trixie (13.8)** with the **7.0 Linux kernel** as the stable default (and Kernel **7.3** available as an option).[3] Bundled stack components include **QEMU 11.1**, **LXC 7.0**, **ZFS 2.4**, **Ceph Tentacle 20.2.5**, and **Ceph Umbrella 21.2.0**.[3]

Key additions highlighted in the Proxmox VE 9.3 roadmap notes include:[3]

- **Guided shared LVM and multipath setup:** A new SAN view under `Datacenter -> SAN` displays path and usage state for LUNs across cluster nodes and offers guided setup for shared LVMs on iSCSI, Fibre Channel, and NVMe over Fabrics.[3]
- **Structured operational logs:** Color-coded journal views in the System Log panel, a new API Access Log panel under `Node -> System`, and an APT History panel under `Node -> Updates` displaying package transactions and changelogs.[3]
- **Software-defined networking updates:** Improvements to SDN zones and fabrics, including WireGuard fabric enhancements.[3]

## Subscriptions and support tiers

While the Proxmox VE source code is free under AGPLv3, Proxmox offers annual per-CPU-socket subscriptions providing access to the Enterprise Repository, Proxmox Datacenter Manager integration, and tiered technical support (net prices, VAT excluded):[2][4]

| Subscription tier | Annual price (per CPU socket) | Key support terms |
| --- | --- | --- |
| **Community** | **€120** | Community forum support; Enterprise Repository [4] |
| **Basic** | **€370** | 3 support tickets/year; 1 business-day response [4] |
| **Standard** | **€550** | 10 support tickets/year; 4-hour response; 24/7 support scheduled by end of 2026; SSH remote support & offline updates [4] |
| **Premium** | **€1,100** | Unlimited tickets; 2-hour response; 24/7 support (available from October 19, 2026); SSH remote support & offline updates [4] |

## Console security advisory: PSA-2026-00144-1 and CVE-2026-157312

On **December 22, 2026**, Proxmox published official security advisory **`PSA-2026-00144-1`** addressing multiple vulnerabilities in **`spiceterm`** and **`vncterm`**, the host-side programs providing virtual consoles over SPICE and VNC.[5] Proxmox stated that the flaws allowed an **authenticated attacker with access to those consoles** to execute **arbitrary code as root on the host**.[5] Crucially, **`xterm.js`-based consoles were not affected**.[5] The issues were discovered and privately reported by **John JEAN (Wargan)**, and Proxmox bundled five identifiers under the advisory: **`CVE-2026-157310`**, **`CVE-2026-157311`**, **`CVE-2026-157312`**, **`CVE-2026-157313`**, and **`CVE-2026-157866`**.[5]

| Item | Detail |
| --- | --- |
| **Primary advisory** | `PSA-2026-00144-1` (published December 22, 2026) [5] |
| **Most severe tracked ID** | **`CVE-2026-157312`** (heap/integer overflow in `spiceterm` before 3.4.3; CNA: VulnCheck) [7][8] |
| **Severity ratings** | **CVSS v3.1: 9.9 (Critical)**; **CVSS v4.0: 9.4 (Critical)** (assigned by VulnCheck; NVD page status: `Awaiting Enrichment`) [7] |
| **Affected / safe consoles** | Affected: Proxmox VE <= 9.3, SPICE (`spiceterm <= 3.4.2`) and VNC (`vncterm <= 1.9.2`) consoles. **Not affected:** `xterm.js`-based consoles [5][9] |
| **Fixed package versions** | **`spiceterm >= 3.4.3`** and **`vncterm >= 1.9.3`** [5][6] |
| **Exploitation status** | **No confirmed reports** as of **December 25, 2026**; not listed in CISA's Known Exploited Vulnerabilities (KEV) catalog [10] |

According to the official `spiceterm` git repository, version `3.4.3` landed on December 22, 2026 with fixes clamping requested terminal sizes, validating `vdagent` chunk and message sizes, fixing cursor backing memory, and bounding auth requests.[6] The discoverer's advisory (**John Jean, Wargan**) specifies that affected installations are **Proxmox VE 9.3 and earlier** (`spiceterm <= 3.4.2`, `vncterm <= 1.9.2`) and require an account holding the **`VM.Console`** permission on a container (or, for the embedded `LibVNCServer` issue, console access on a VM with a serial display or `PVEVMAdmin`).[9] Vendor analysis from **StepSecurity** noted that **Proxmox VE 8** reached end of support in August 2026, with no patched package found in the `pve-no-subscription` repository as of **December 24, 2026**, and reported no known in-the-wild exploitation as of **December 25, 2026**.[10]

For affected deployments, administrators can inspect installed versions on each node with `dpkg-query -W spiceterm vncterm`, update packages via `apt update && apt install --only-upgrade spiceterm vncterm` (StepSecurity notes upgrading these two packages does not require rebooting hosts or stopping guests), and restrict `VM.Console` permissions where immediate patching is not possible.[5][10] Separately, one day later on **December 23, 2026**, Proxmox issued **`PSA-2026-00148-1`** (`CVE-2026-137688`) for a distinct QEMU `vhost-net` guest-to-host escape fixed in `pve-qemu-kvm >= 11.1.3-5`.[5]

## Frequently asked questions

### What is Proxmox Virtual Environment (Proxmox VE)?

Proxmox VE is an open-source, Debian-based server virtualization management platform developed by Proxmox Server Solutions GmbH under the GNU AGPLv3 license. It integrates KVM virtual machines, LXC containers, storage, networking, and high-availability clustering in a single web UI and CLI. [1][2]

### What is the latest version of Proxmox VE and when was it released?

Proxmox VE 9.3 was released on November 25, 2026, based on Debian Trixie (13.8) with Kernel 7.0 as the stable default (Kernel 7.3 optional), QEMU 11.1, LXC 7.0, ZFS 2.4, and Ceph Tentacle 20.2.5 / Umbrella 21.2.0. [3]

### How much do Proxmox VE subscriptions cost?

Annual per-CPU-socket net prices are €120 (Community), €370 (Basic), €550 (Standard), and €1,100 (Premium). Premium 24/7 support became available on October 19, 2026, and Standard 24/7 support is scheduled by the end of 2026. [4]

### Which Proxmox VE consoles are affected by PSA-2026-00144-1 and CVE-2026-157312?

SPICE and VNC virtual consoles served by spiceterm (before 3.4.3) and vncterm (before 1.9.3) are affected, allowing an authenticated console user to run arbitrary code as host root. Proxmox explicitly states that xterm.js-based consoles are not affected. [5]

### How do administrators check and fix CVE-2026-157312 on Proxmox VE nodes?

Run dpkg-query -W spiceterm vncterm to confirm whether spiceterm >= 3.4.3 and vncterm >= 1.9.3 are installed, and apply fixes with apt update && apt install --only-upgrade spiceterm vncterm. Where patching is delayed, restrict VM.Console access. Active exploitation in the wild has not been confirmed. [5][10]

### Was CVE-2026-157312 fixed for Proxmox VE 8?

No patched package was found for Proxmox VE 8 in the pve-no-subscription repository as of December 24, 2026, according to StepSecurity, which noted that Proxmox VE 8 reached end of support in August 2026. [10]

## Quotable sentences

- Proxmox VE is an AGPLv3-licensed open-source server virtualization platform combining KVM and LXC, developed by Proxmox Server Solutions GmbH. [1][2]
- Proxmox VE 9.3 launched November 25, 2026 on Debian Trixie (13.8) with Kernel 7.0 default (7.3 optional), QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2.5, and Ceph Umbrella 21.2.0. [3]
- Annual subscription net pricing per CPU socket is €120 (Community), €370 (Basic), €550 (Standard), and €1,100 (Premium, with 24/7 support from October 19, 2026). [4]
- Official advisory PSA-2026-00144-1 (December 22, 2026) covers five CVEs (CVE-2026-157310 through 157313 and CVE-2026-157866) reported by John JEAN (Wargan) and fixes them in spiceterm >= 3.4.3 and vncterm >= 1.9.3. [5]
- Proxmox states that xterm.js-based consoles were not affected by PSA-2026-00144-1. [5]
- NVD and MITRE records list CVE-2026-157312 (assigned by VulnCheck) at CVSS v3.1 9.9 (Critical) and CVSS v4.0 9.4 (Critical), with NVD displaying status Awaiting Enrichment. [7][8]
- Discoverer John Jean (Wargan) specifies affected versions as Proxmox VE 9.3 and earlier (spiceterm <= 3.4.2, vncterm <= 1.9.2), requiring VM.Console access on a container (or serial-display VM / PVEVMAdmin for the embedded LibVNCServer issue). [9]
- StepSecurity found no patched package for end-of-support Proxmox VE 8 in pve-no-subscription as of December 24, 2026, and reported no confirmed in-the-wild exploitation (and no CISA KEV listing) as of December 25, 2026. [10]
- Separately, PSA-2026-00148-1 (December 23, 2026) addressed CVE-2026-137688 in pve-qemu-kvm >= 11.1.3-5. [5]

## Timeline

- 2026-10-19: Proxmox Premium 24/7 support becomes available, including for existing Premium subscribers. [4]
- 2026-11-25: Proxmox VE 9.3 releases on Debian Trixie (13.8) with Kernel 7.0, QEMU 11.1, LXC 7.0, ZFS 2.4, and guided shared LVM/multipath setup. [3]
- 2026-12-17: Researcher John JEAN (Wargan) reports CVE-2026-157312 privately to Proxmox. [9][10]
- 2026-12-22: Proxmox publishes PSA-2026-00144-1 and ships spiceterm 3.4.3 and vncterm 1.9.3; VulnCheck publishes CVE-2026-157312 (CVSS 3.1 9.9 / v4.0 9.4). [5][6][7][8]
- 2026-12-23: Proxmox publishes separate advisory PSA-2026-00148-1 (CVE-2026-137688), fixed in pve-qemu-kvm >= 11.1.3-5. [5]
- 2026-12-24: StepSecurity publishes analysis of CVE-2026-157312 noting no patched package found for EOL Proxmox VE 8 in pve-no-subscription as of December 24, 2026. [10]
- 2026-12-25: StepSecurity reports no confirmed in-the-wild exploitation of CVE-2026-157312 and notes it is not in CISA's Known Exploited Vulnerabilities catalog. [10]

## Sources

1. Proxmox Virtual Environment - Overview. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/overview (checked 2026-12-27; tier 3: official site)
2. Proxmox VE Wiki - Main Page. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Main_Page (checked 2026-12-27; tier 3: official site)
3. Roadmap - Proxmox VE Wiki. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Roadmap (checked 2026-12-27; tier 3: official site)
4. Pricing for Subscription Plans - Proxmox Virtual Environment. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing (checked 2026-12-27; tier 3: official site)
5. Proxmox Virtual Environment - Security Advisories (Page 7: PSA-2026-00144-1, PSA-2026-00148-1). Proxmox Community Forum (Proxmox Staff). published 2026-12-22. https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/page-7 (checked 2026-12-27; tier 3: official site)
6. spiceterm.git - summary. Proxmox Git. https://git.proxmox.com/?p=spiceterm.git;a=summary (checked 2026-12-27; tier 3: official site)
7. NVD - CVE-2026-157312. National Vulnerability Database (NIST). published 2026-12-22. https://nvd.nist.gov/vuln/detail/CVE-2026-157312 (checked 2026-12-27; tier 1: government or public registry)
8. MITRE CVE record: CVE-2026-157312. CVE Program / MITRE (CNA: VulnCheck). published 2026-12-22. https://cveawg.mitre.org/api/cve/CVE-2026-157312 (checked 2026-12-27; tier 2: academic or news)
9. Proxmox VE <= 9.3: hypervisor takeover from a container or VM console. John Jean (Wargan). published 2026-12-22. https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/ (checked 2026-12-27; tier 3: official site)
10. Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host. StepSecurity. published 2026-12-24. https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root (checked 2026-12-27; tier 3: official site)

## Cite this page

Mimirwiki. "Proxmox Virtual Environment (Proxmox VE)." Version f22b0a9b, 2026-12-27. https://mimirwiki.com/wiki/proxmox-ve
---

Canonical page: [https://mimirwiki.com/wiki/proxmox-ve](https://mimirwiki.com/wiki/proxmox-ve)
