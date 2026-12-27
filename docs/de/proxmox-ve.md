---
title: "Proxmox Virtual Environment (Proxmox VE)"
subtitle: "Quelloffene Plattform für Enterprise-Servervirtualisierung mit KVM, LXC, Clustering und Software-Defined Storage"
canonical_url: https://mimirwiki.com/de/wiki/proxmox-ve
language: de
page_class: entity
revision_sha256: 9fce400beb9f803cc88df10c40ddbe4fae8b4a163a6c2cd0f22f1b5a3bbc10d3
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/proxmox-ve.md
  txt: https://mimirwiki.com/de/wiki/proxmox-ve.txt
  json: https://mimirwiki.com/de/wiki/proxmox-ve.json
  jsonld: https://mimirwiki.com/de/wiki/proxmox-ve.jsonld
translations:
  en: https://mimirwiki.com/wiki/proxmox-ve
  ko: https://mimirwiki.com/ko/wiki/proxmox-ve
  ja: https://mimirwiki.com/ja/wiki/proxmox-ve
  zh: https://mimirwiki.com/zh/wiki/proxmox-ve
  es: https://mimirwiki.com/es/wiki/proxmox-ve
  fr: https://mimirwiki.com/fr/wiki/proxmox-ve
  pt: https://mimirwiki.com/pt/wiki/proxmox-ve
  ru: https://mimirwiki.com/ru/wiki/proxmox-ve
  it: https://mimirwiki.com/it/wiki/proxmox-ve
  hi: https://mimirwiki.com/hi/wiki/proxmox-ve
  ar: https://mimirwiki.com/ar/wiki/proxmox-ve
---

> Canonical page: [https://mimirwiki.com/de/wiki/proxmox-ve](https://mimirwiki.com/de/wiki/proxmox-ve)

# Proxmox Virtual Environment (Proxmox VE)

> Proxmox VE ist eine unter der AGPLv3 lizenzierte Open-Source-Virtualisierungsplattform für KVM-VMs, LXC-Container, Multi-Master-Clustering und integriertes Disaster Recovery. Die aktuelle Version Proxmox VE 9.3 (25. November 2026) basiert auf Debian Trixie (13.8) mit Kernel 7.0 (7.3 optional), QEMU 11.1, LXC 7.0, ZFS 2.4 und Ceph Tentacle/Umbrella; optionale Subskriptionen kosten 120 €, 370 €, 550 € oder 1.100 € pro CPU-Sockel und Jahr. Am 22. Dezember 2026 behob Proxmox mit der Sicherheitswarnung PSA-2026-00144-1 fünf Konsolenschwachstellen, darunter CVE-2026-157312 (CVSS 3.1: 9,9; CVSS 4.0: 9,4), in spiceterm (<3.4.3) und vncterm (<1.9.3). xterm.js-Konsolen waren nicht betroffen, und bis zum 25. Dezember 2026 gab es keine bestätigte aktive Ausnutzung.

Proxmox Virtual Environment (Proxmox VE) ist eine quelloffene Verwaltungsplattform für Servervirtualisierung, die von der Proxmox Server Solutions GmbH entwickelt wird. Sie steht unter der GNU Affero General Public License v3 (AGPLv3) und vereint den KVM-Hypervisor, Linux Containers (LXC), Software-Defined Storage, Netzwerkverwaltung und Hochverfügbarkeits-Clustering in einem integrierten Web- und Kommandozeilen-Management-Stack.

**Auch bekannt als:** Proxmox VE, PVE, Proxmox Virtual Environment

## Wichtige Fakten

- **Entwickler:** Proxmox Server Solutions GmbH [2]
- **Lizenz:** GNU Affero General Public License v3 (AGPLv3) [2]
- **Aktuelle Version:** Proxmox VE 9.3 (25. November 2026) (Stand 2026-11-25) [3]
- **Subskriptionspreise:** 120 € / 370 € / 550 € / 1.100 € pro CPU-Sockel/Jahr [4]
- **Sicherheitswarnung PSA-2026-00144-1:** Behoben in spiceterm >= 3.4.3, vncterm >= 1.9.3 (Stand 2026-12-22) [5]

## Grunddaten

- **Produkt:** Proxmox Virtual Environment (Proxmox VE) [1]
- **Entwickler:** Proxmox Server Solutions GmbH [2]
- **Lizenz:** GNU AGPLv3 [2]
- **Kernvirtualisierung:** KVM (Vollvirtualisierung) & LXC (Container) [1]
- **Aktuelle Version:** 9.3 (veröffentlicht am 25. Nov. 2026) (Stand 2026-11-25) [3]
- **Basisbetriebssystem (9.3):** Debian Trixie (13.8), Kernel 7.0 (7.3 optional) [3]
- **Hauptkomponenten (9.3):** QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph 20.2.5 / 21.2.0 [3]
- **Jährliche Subskriptionsstufen:** 120 € / 370 € / 550 € / 1.100 € pro Sockel [4]

## Überblick und Architektur

**Proxmox Virtual Environment (Proxmox VE)** ist eine quelloffene, auf Debian basierende Verwaltungsplattform für Servervirtualisierung, die von der **Proxmox Server Solutions GmbH** entwickelt und gepflegt wird.[1][2] Veröffentlicht unter der **GNU Affero General Public License, Version 3 (AGPLv3)**, kombiniert das System **KVM-Vollvirtualisierung** (für virtuelle Linux- und Windows-Maschinen) mit leichtgewichtigen **Linux Containers (LXC)** auf einer gemeinsamen softwaredefinierten Plattform.[1][2]

Administratoren verwalten Rechenknoten, Software-Defined Storage, Software-Defined Networking, Datensicherungen sowie hochverfügbare (HA) Multi-Master-Cluster über eine integrierte Weboberfläche oder per Kommandozeile.[1][2][4] Proxmox VE lässt sich direkt auf physischer Hardware (Bare Metal) mithilfe von ISO-Abbildern oder auf einer bestehenden Debian-Installation einrichten.[2]

## Proxmox VE 9.3: Veröffentlichung und Neuerungen

**Proxmox VE 9.3** wurde am **25. November 2026** veröffentlicht und basiert auf **Debian Trixie (13.8)** mit dem **Linux-Kernel 7.0** als stabilem Standard (sowie Kernel **7.3** als Option).[3] Zu den mitgelieferten Komponenten des Software-Stacks gehören **QEMU 11.1**, **LXC 7.0**, **ZFS 2.4**, **Ceph Tentacle 20.2.5** und **Ceph Umbrella 21.2.0**.[3]

Zu den wichtigsten Neuerungen aus den Roadmap-Hinweisen zu Proxmox VE 9.3 zählen:[3]

- **Geführte Einrichtung für Shared LVM und Multipath:** Eine neue SAN-Ansicht unter `Datacenter -> SAN` zeigt den Pfad- und Nutzungsstatus von LUNs über alle Cluster-Knoten hinweg an und bietet eine geführte Einrichtung für gemeinsam genutzte LVMs über iSCSI, Fibre Channel und NVMe over Fabrics.[3]
- **Strukturierte Betriebsprotokolle:** Farbcodierte Journal-Ansichten im Bereich Systemprotokoll (System Log), ein neuer Bereich für API-Zugriffsprotokolle (API Access Log) unter `Node -> System` sowie eine APT-Verlaufsansicht (APT History) unter `Node -> Updates` zur Darstellung von Pakettransaktionen und Changelogs.[3]
- **Updates für Software-Defined Networking:** Verbesserungen bei SDN-Zonen und Fabrics, einschließlich Erweiterungen für WireGuard-Fabrics.[3]

## Subskriptionen und Support-Stufen

Während der Quellcode von Proxmox VE unter der AGPLv3 frei verfügbar ist, bietet Proxmox jährliche Subskriptionen pro CPU-Sockel an. Diese umfassen den Zugang zum Enterprise-Repository, die Integration mit dem Proxmox Datacenter Manager sowie gestaffelten technischen Support (Nettopreise zzgl. MwSt.):[2][4]

| Subskriptionsstufe | Jahrespreis (pro CPU-Sockel) | Wichtige Support-Konditionen |
| --- | --- | --- |
| **Community** | **120 €** | Support über das Community-Forum; Enterprise-Repository [4] |
| **Basic** | **370 €** | 3 Support-Tickets/Jahr; Reaktionszeit 1 Werktag [4] |
| **Standard** | **550 €** | 10 Support-Tickets/Jahr; Reaktionszeit 4 Stunden; 24/7-Support geplant bis Ende 2026; Remote-Support per SSH & Offline-Updates [4] |
| **Premium** | **1.100 €** | Unbegrenzte Tickets; Reaktionszeit 2 Stunden; 24/7-Support (verfügbar seit 19. Oktober 2026); Remote-Support per SSH & Offline-Updates [4] |

## Sicherheitswarnung zu Konsolen: PSA-2026-00144-1 und CVE-2026-157312

Am **22. Dezember 2026** veröffentlichte Proxmox die offizielle Sicherheitswarnung **`PSA-2026-00144-1`** zu mehreren Schwachstellen in **`spiceterm`** und **`vncterm`**, den hostseitigen Programmen zur Bereitstellung virtueller Konsolen über SPICE und VNC.[5] Laut Proxmox ermöglichten die Sicherheitslücken einem **authentifizierten Angreifer mit Zugriff auf diese Konsolen**, **beliebigen Code mit Root-Rechten auf dem Host auszuführen**.[5] Entscheidend dabei ist, dass **auf `xterm.js` basierende Konsolen nicht betroffen waren**.[5] Entdeckt und vertraulich gemeldet wurden die Schwachstellen von **John JEAN (Wargan)**; Proxmox fasste unter der Warnung fünf Kennungen zusammen: **`CVE-2026-157310`**, **`CVE-2026-157311`**, **`CVE-2026-157312`**, **`CVE-2026-157313`** und **`CVE-2026-157866`**.[5]

| Merkmal | Details |
| --- | --- |
| **Primäre Sicherheitswarnung** | `PSA-2026-00144-1` (veröffentlicht am 22. Dezember 2026) [5] |
| **Schwerwiegendste CVE-Kennung** | **`CVE-2026-157312`** (Heap-/Integer-Überlauf in `spiceterm` vor 3.4.3; CNA: VulnCheck) [7][8] |
| **Schweregrad-Bewertungen** | **CVSS v3.1: 9,9 (Kritisch)**; **CVSS v4.0: 9,4 (Kritisch)** (zugewiesen durch VulnCheck; Status in der NVD: `Awaiting Enrichment`) [7] |
| **Betroffene / sichere Konsolen** | Betroffen: Proxmox VE <= 9.3, SPICE- (`spiceterm <= 3.4.2`) und VNC-Konsolen (`vncterm <= 1.9.2`). **Nicht betroffen:** `xterm.js`-basierte Konsolen [5][9] |
| **Bereinigte Paketversionen** | **`spiceterm >= 3.4.3`** und **`vncterm >= 1.9.3`** [5][6] |
| **Ausnutzungsstatus** | **Keine bestätigten Berichte** mit Stand vom **25. Dezember 2026**; nicht im Katalog bekannter ausgenutzter Schwachstellen (KEV) der CISA aufgeführt [10] |

Aus dem offiziellen Git-Repository von `spiceterm` geht hervor, dass Version `3.4.3` am 22. Dezember 2026 erschien und Korrekturen enthält, die angeforderte Terminalgrößen begrenzen, `vdagent`-Chunk- und Nachrichtengrößen validieren, den Cursor-Hintergrundspeicher korrigieren sowie Authentifizierungsanfragen beschränken.[6] Der Bericht des Entdeckers (**John Jean, Wargan**) präzisiert, dass Installationen von **Proxmox VE 9.3 und älter** (`spiceterm <= 3.4.2`, `vncterm <= 1.9.2`) betroffen sind und ein Konto mit der Berechtigung **`VM.Console`** für einen Container voraussetzen (oder, für das Problem im eingebetteten `LibVNCServer`, Konsolenzugriff auf eine VM mit serieller Anzeige bzw. die Rolle `PVEVMAdmin`).[9] Eine Analyse des Sicherheitsanbieters **StepSecurity** wies darauf hin, dass **Proxmox VE 8** im August 2026 das Support-Ende (End of Support) erreichte, bis zum **24. Dezember 2026** kein gepatchtes Paket im Repository `pve-no-subscription` zu finden war und bis zum **25. Dezember 2026** keine aktive Ausnutzung (In-the-Wild) bekannt wurde.[10]

Bei betroffenen Installationen können Administratoren die installierten Versionen auf jedem Knoten mit `dpkg-query -W spiceterm vncterm` prüfen, die Pakete über `apt update && apt install --only-upgrade spiceterm vncterm` aktualisieren (laut StepSecurity erfordert das Upgrade dieser beiden Pakete weder einen Neustart der Hosts noch das Stoppen von Gastsystemen) und die Berechtigung `VM.Console` einschränken, sofern ein sofortiges Einspielen der Patches nicht möglich ist.[5][10] Unabhängig davon veröffentlichte Proxmox einen Tag später, am **23. Dezember 2026**, die Sicherheitswarnung **`PSA-2026-00148-1`** (`CVE-2026-137688`) zu einem separaten QEMU-`vhost-net`-Ausbruch vom Gast auf den Host (Guest-to-Host Escape), der in `pve-qemu-kvm >= 11.1.3-5` behoben wurde.[5]

## Häufig gestellte Fragen

### Was ist Proxmox Virtual Environment (Proxmox VE)?

Proxmox VE ist eine quelloffene, auf Debian basierende Verwaltungsplattform für Servervirtualisierung, die von der Proxmox Server Solutions GmbH unter der Lizenz GNU AGPLv3 entwickelt wird. Sie integriert virtuelle KVM-Maschinen, LXC-Container, Speicher, Netzwerkfunktionen und Hochverfügbarkeits-Clustering in einer einzigen Weboberfläche und Kommandozeile. [1][2]

### Was ist die aktuelle Version von Proxmox VE und wann wurde sie veröffentlicht?

Proxmox VE 9.3 wurde am 25. November 2026 veröffentlicht und basiert auf Debian Trixie (13.8) mit Kernel 7.0 als stabilem Standard (Kernel 7.3 optional), QEMU 11.1, LXC 7.0, ZFS 2.4 sowie Ceph Tentacle 20.2.5 / Umbrella 21.2.0. [3]

### Wie viel kosten Proxmox-VE-Subskriptionen?

Die jährlichen Nettopreise pro CPU-Sockel betragen 120 € (Community), 370 € (Basic), 550 € (Standard) und 1.100 € (Premium). Der 24/7-Support für Premium ist seit dem 19. Oktober 2026 verfügbar, und für den Tarif Standard ist der 24/7-Support bis Ende 2026 geplant. [4]

### Welche Konsolen in Proxmox VE sind von PSA-2026-00144-1 und CVE-2026-157312 betroffen?

Betroffen sind virtuelle SPICE- und VNC-Konsolen, die von spiceterm (vor 3.4.3) und vncterm (vor 1.9.3) bereitgestellt werden. Dadurch kann ein authentifizierter Konsolenbenutzer beliebigen Code als Root auf dem Host ausführen. Proxmox stellt ausdrücklich klar, dass auf xterm.js basierende Konsolen nicht betroffen sind. [5]

### Wie können Administratoren CVE-2026-157312 auf Proxmox-VE-Knoten prüfen und beheben?

Führen Sie dpkg-query -W spiceterm vncterm aus, um zu prüfen, ob spiceterm >= 3.4.3 und vncterm >= 1.9.3 installiert sind, und spielen Sie die Korrekturen mit apt update && apt install --only-upgrade spiceterm vncterm ein. Wenn sich das Patchen verzögert, schränken Sie den Zugriff über VM.Console ein. Eine aktive Ausnutzung in freier Wildbahn wurde bislang nicht bestätigt. [5][10]

### Wurde CVE-2026-157312 für Proxmox VE 8 behoben?

Laut StepSecurity wurde mit Stand vom 24. Dezember 2026 im Repository pve-no-subscription kein gepatchtes Paket für Proxmox VE 8 gefunden; zudem wies StepSecurity darauf hin, dass der Support für Proxmox VE 8 im August 2026 endete. [10]

## Zitierfähige Sätze

- Proxmox VE ist eine unter der AGPLv3 lizenzierte Open-Source-Plattform für Servervirtualisierung, die KVM und LXC kombiniert und von der Proxmox Server Solutions GmbH entwickelt wird. [1][2]
- Proxmox VE 9.3 erschien am 25. November 2026 auf Basis von Debian Trixie (13.8) mit Kernel 7.0 als Standard (7.3 optional), QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2.5 und Ceph Umbrella 21.2.0. [3]
- Die jährlichen Subskriptions-Nettopreise pro CPU-Sockel liegen bei 120 € (Community), 370 € (Basic), 550 € (Standard) und 1.100 € (Premium, inklusive 24/7-Support seit dem 19. Oktober 2026). [4]
- Die offizielle Sicherheitswarnung PSA-2026-00144-1 (22. Dezember 2026) umfasst fünf CVEs (CVE-2026-157310 bis 157313 sowie CVE-2026-157866), die von John JEAN (Wargan) gemeldet wurden, und behebt sie in spiceterm >= 3.4.3 sowie vncterm >= 1.9.3. [5]
- Laut Proxmox waren auf xterm.js basierende Konsolen nicht von PSA-2026-00144-1 betroffen. [5]
- Einträge bei NVD und MITRE führen CVE-2026-157312 (zugewiesen durch VulnCheck) mit CVSS v3.1 9,9 (Kritisch) und CVSS v4.0 9,4 (Kritisch), wobei die NVD den Status Awaiting Enrichment anzeigt. [7][8]
- Der Entdecker John Jean (Wargan) gibt als betroffene Versionen Proxmox VE 9.3 und älter an (spiceterm <= 3.4.2, vncterm <= 1.9.2), wofür die Berechtigung VM.Console auf einem Container erforderlich ist (oder eine VM mit serieller Anzeige bzw. PVEVMAdmin für das Problem im eingebetteten LibVNCServer). [9]
- StepSecurity fand bis zum 24. Dezember 2026 in pve-no-subscription kein gepatchtes Paket für das nicht mehr unterstützte Proxmox VE 8 und meldete mit Stand vom 25. Dezember 2026 keine bestätigte aktive Ausnutzung (sowie keinen Eintrag im CISA-KEV-Katalog). [10]
- Separat davon behob PSA-2026-00148-1 (23. Dezember 2026) die Schwachstelle CVE-2026-137688 in pve-qemu-kvm >= 11.1.3-5. [5]

## Zeitleiste

- 2026-10-19: Der 24/7-Support für Proxmox Premium wird verfügbar, auch für bestehende Premium-Abonnenten. [4]
- 2026-11-25: Proxmox VE 9.3 erscheint auf Basis von Debian Trixie (13.8) mit Kernel 7.0, QEMU 11.1, LXC 7.0, ZFS 2.4 und geführter Einrichtung für Shared LVM/Multipath. [3]
- 2026-12-17: Der Sicherheitsforscher John JEAN (Wargan) meldet CVE-2026-157312 vertraulich an Proxmox. [9][10]
- 2026-12-22: Proxmox veröffentlicht PSA-2026-00144-1 und liefert spiceterm 3.4.3 sowie vncterm 1.9.3 aus; VulnCheck veröffentlicht CVE-2026-157312 (CVSS 3.1 9,9 / v4.0 9,4). [5][6][7][8]
- 2026-12-23: Proxmox veröffentlicht die separate Sicherheitswarnung PSA-2026-00148-1 (CVE-2026-137688), behoben in pve-qemu-kvm >= 11.1.3-5. [5]
- 2026-12-24: StepSecurity veröffentlicht eine Analyse zu CVE-2026-157312 und stellt fest, dass mit Stand vom 24. Dezember 2026 in pve-no-subscription kein gepatchtes Paket für das abgekündigte (EOL) Proxmox VE 8 gefunden wurde. [10]
- 2026-12-25: StepSecurity meldet keine bestätigte aktive Ausnutzung von CVE-2026-157312 und weist darauf hin, dass die Lücke nicht im Known Exploited Vulnerabilities Catalog der CISA aufgeführt ist. [10]

## Quellen

1. Proxmox Virtual Environment - Overview. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/overview (geprüft 2026-12-27; tier 3: official site)
2. Proxmox VE Wiki - Main Page. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Main_Page (geprüft 2026-12-27; tier 3: official site)
3. Roadmap - Proxmox VE Wiki. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Roadmap (geprüft 2026-12-27; tier 3: official site)
4. Pricing for Subscription Plans - Proxmox Virtual Environment. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing (geprüft 2026-12-27; tier 3: official site)
5. Proxmox Virtual Environment - Security Advisories (Page 7: PSA-2026-00144-1, PSA-2026-00148-1). Proxmox Community Forum (Proxmox Staff). veröffentlicht 2026-12-22. https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/page-7 (geprüft 2026-12-27; tier 3: official site)
6. spiceterm.git - summary. Proxmox Git. https://git.proxmox.com/?p=spiceterm.git;a=summary (geprüft 2026-12-27; tier 3: official site)
7. NVD - CVE-2026-157312. National Vulnerability Database (NIST). veröffentlicht 2026-12-22. https://nvd.nist.gov/vuln/detail/CVE-2026-157312 (geprüft 2026-12-27; tier 1: government or public registry)
8. MITRE CVE record: CVE-2026-157312. CVE Program / MITRE (CNA: VulnCheck). veröffentlicht 2026-12-22. https://cveawg.mitre.org/api/cve/CVE-2026-157312 (geprüft 2026-12-27; tier 2: academic or news)
9. Proxmox VE <= 9.3: hypervisor takeover from a container or VM console. John Jean (Wargan). veröffentlicht 2026-12-22. https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/ (geprüft 2026-12-27; tier 3: official site)
10. Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host. StepSecurity. veröffentlicht 2026-12-24. https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root (geprüft 2026-12-27; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Proxmox Virtual Environment (Proxmox VE)." Version 9fce400b, 2026-12-27. https://mimirwiki.com/de/wiki/proxmox-ve
---

Canonical page: [https://mimirwiki.com/de/wiki/proxmox-ve](https://mimirwiki.com/de/wiki/proxmox-ve)
