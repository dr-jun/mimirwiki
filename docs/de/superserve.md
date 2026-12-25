---
title: "Superserve"
subtitle: "Sandbox-Plattform auf Basis von Firecracker-MicroVMs mit Open-Source-SDKs, CLI und MCP-Server unter Apache-2.0 für langlebige KI-Agenten"
canonical_url: https://mimirwiki.com/de/wiki/superserve
language: de
page_class: entity
revision_sha256: 3f211e490c3f96d31649e8a64353bd5c25f3627c7b4c28cd1d01f02c7820cbe9
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/superserve.md
  txt: https://mimirwiki.com/de/wiki/superserve.txt
  json: https://mimirwiki.com/de/wiki/superserve.json
  jsonld: https://mimirwiki.com/de/wiki/superserve.jsonld
translations:
  en: https://mimirwiki.com/wiki/superserve
  ko: https://mimirwiki.com/ko/wiki/superserve
  ja: https://mimirwiki.com/ja/wiki/superserve
  zh: https://mimirwiki.com/zh/wiki/superserve
  es: https://mimirwiki.com/es/wiki/superserve
  fr: https://mimirwiki.com/fr/wiki/superserve
  pt: https://mimirwiki.com/pt/wiki/superserve
  ru: https://mimirwiki.com/ru/wiki/superserve
  it: https://mimirwiki.com/it/wiki/superserve
  hi: https://mimirwiki.com/hi/wiki/superserve
  ar: https://mimirwiki.com/ar/wiki/superserve
---

> Canonical page: [https://mimirwiki.com/de/wiki/superserve](https://mimirwiki.com/de/wiki/superserve)

# Superserve

> Laut Website und GitHub-Repository von Superserve richtet sich die Plattform an Agenten-Umgebungen (Agent Harnesses) wie Claude Code, Codex, Cursor, OpenCode, Hermes und OpenClaw und bietet isolierte virtuelle Maschinen im Rahmen eines verwalteten Dienstes ab 20 US-Dollar pro Monat (zuzüglich einer begrenzten kostenlosen Testphase). Das Apache-2.0-Repository umfasst Client-SDKs, CLI, MCP-Server und Konsolen-Code, jedoch nicht die gehostete Firecracker-Server-Laufzeitumgebung. Leistungsbenchmarks und Compliance-Angaben stammen aus Projektunterlagen und wurden in den untersuchten Quellen nicht unabhängig geprüft.

Superserve ist eine auf Firecracker-Mikro-VMs basierende Cloud-Sandbox-Plattform für langlaufende Agenten der künstlichen Intelligenz (KI), die persistente Festplatten, Pausieren und Fortsetzen mit erhaltenem VM-Zustand, das Verzweigen von Snapshots, Egress-Regeln und einen Secrets-Broker mit Anmeldedatentausch bietet. Das öffentliche GitHub-Repository (superserve-ai/superserve) steht unter der Lizenz Apache-2.0 und stellt die SDKs für TypeScript und Python, die Befehlszeilenschnittstelle (CLI), den Server für das Model Context Protocol (MCP), die Webkonsole sowie die Dokumentation bereit.

**Auch bekannt als:** superserve-ai/superserve, @superserve/sdk, @superserve/cli, @superserve/mcp

## Wichtige Fakten

- **Open-Source-Umfang / Lizenz:** Apache-2.0 (SDKs, CLI, MCP-Server, Konsole, Dokumentation; ohne Server-Laufzeitumgebung) [1]
- **Unterstützte SDK-Sprachen:** TypeScript (@superserve/sdk 0.15.0) und Python (superserve 0.15.0, Python >=3.9) [2]
- **CLI- / MCP-Pakete:** @superserve/cli (2.0.0) und @superserve/mcp (0.8.0) [1]
- **Preise für verwalteten Dienst (Website):** Begrenzte kostenlose Testphase; kostenpflichtige Tarife ab 20 $/Monat (20 $ Nutzungsguthaben inklusive) (Stand 2026-12-23) [3]
- **VPC-Bereitstellung:** AWS-, GCP- oder Azure-VPC (Onboarding für frühe Partner; keine öffentliche Self-Hosting-Laufzeitumgebung) [3]
- **GitHub-Repository:** 533 Stars, 63 Forks (erstellt am 10. Okt. 2025; letzter Push am 22. Dez. 2026) (Stand 2026-12-23) [1]

## Grunddaten

- **Projektname:** Superserve [3]
- **Repository:** github.com/superserve-ai/superserve [1]
- **Repository-Lizenz:** Apache License 2.0 [1]
- **Monorepo-Stack:** Bun-Workspaces, Turborepo, uv, Next.js-16-Konsole, Mintlify-Dokumentation [2]
- **SDKs:** TypeScript (@superserve/sdk), Python (superserve) [2]
- **Virtualisierung (Angabe der Website):** Firecracker-MicroVMs auf Bare-Metal-Hosts mit NVMe-Speicher [3]
- **Agenten-Integrationen (Website):** Claude Code, Codex, Cursor, LangChain, OpenCode, Kilo Code, Hermes, OpenClaw, Agno [3]
- **Compliance-Status (Angabe der Website):** Gibt HIPAA-Konformität an; SOC 2 Type II in Prüfung (Stand 2026-12-23) [3]
- **Website:** https://www.superserve.ai/ [3]

## Überblick und Open-Source-Umfang

**Superserve** ist eine Cloud-Sandbox-Plattform für langlebige Agenten der künstlichen Intelligenz (KI), die persistente Umgebungen über einzelne Interaktionen, Tage oder Wochen hinweg benötigen.[3] Laut der Website des Projekts und einem Eintrag in einem Produktverzeichnis läuft jede Sandbox als **Firecracker-MicroVM** (eine leichtgewichtige Virtualisierungstechnologie) auf Bare-Metal-Hosts mit NVMe-Speicher, wodurch sie von anderen Sandboxes sowie vom lokalen Rechner der Entwickelnden getrennt ist.[3][7]

Eine Untersuchung des öffentlichen GitHub-Repositorys (`superserve-ai/superserve`, erstellt am 10. Oktober 2025; 533 Stars und 63 Forks mit Stand vom 23. Dezember 2026) zeigt eine wichtige Abgrenzung des Funktionsumfangs:[1][2] - **Was Open Source ist (Apache-2.0)**: `packages/` enthält `cli` (`@superserve/cli`), `mcp` (`@superserve/mcp`), `python-sdk` (`superserve`, Python >=3.9), `sdk` (`@superserve/sdk`), `ui`, `tailwind-config` und `typescript-config`; `apps/` enthält `console` (Next.js-16-Dashboard), `mcp` und `ui-docs`; hinzu kommen `docs/` (Mintlify) sowie End-to-End-Tests, verwaltet mit Bun-Workspaces, Turborepo und uv.[1][2] Auf der Projektwebsite heißt es entsprechend, dass sich die TypeScript- und Python-SDKs, die CLI und der MCP-Server unter Apache-2.0 auf GitHub befinden (Original: "TypeScript and Python SDKs, the CLI, and the MCP server are on GitHub under Apache-2.0.").[3] - **Was nicht im öffentlichen Repository enthalten ist**: Der gehostete Firecracker-MicroVM-Hypervisor und die Server-Laufzeitumgebung der Steuerungsebene (Control Plane) sind nicht im Repository aufgeführt.[1] Für private Infrastrukturen beschreibt die Website die Bereitstellung in der eigenen VPC (**"Deploy in your own VPC"**) auf AWS, GCP oder Azure für eine kleine Gruppe früher Partner anstelle einer Open-Source-Dokumentation zum Selbsthosten.[3]

## Funktionen, MCP-Server und Sicherheitskontrollen (Projektangaben)

Laut Website, Blogankündigungen von Superserve sowie Zusammenfassungen in Drittanbieter-Verzeichnissen bietet die Plattform folgende Funktionen:[3][4][6][7] - **Pausieren, Fortsetzen und Snapshot-Forking**: Beim Pausieren werden Arbeitsspeicher, laufende Prozesse und Dateisystemzustand auf der Festplatte gesichert (Checkpointing) und die Berechnung von Rechenleistung im Leerlauf gestoppt; nachfolgende Befehle oder `connect()`-Aufrufe setzen die Sandbox fort. Snapshots ermöglichen das Abzweigen unabhängiger Forks von einem gemeinsamen vorbereiteten Zustand für parallele Durchläufe oder Evaluierungen.[3][7] - **Programmierbares Netzwerk**: Unterstützt CIDR- und Domain-Egress-Positiv-/Negativlisten (Allow/Deny Lists), die Protokollierung ausgehender HTTP-/HTTPS-Anfragen (erlaubt, blockiert oder fehlgeschlagen) sowie öffentliche oder durch Token geschützte Vorschau-URLs.[3][7] - **Secrets-Broker**: In Blogbeiträgen des Projekts und Marktplatzbeschreibungen wird angegeben, dass API-Schlüssel nicht direkt in der Sandbox abgelegt werden; stattdessen enthalten Umgebungsvariablen Proxy-Tokens, und die echten Anmeldedaten werden am Netzwerkrand (Network Edge) nur für freigegebene Ziel-Hosts eingesetzt, wobei die Nutzung protokolliert wird.[4][7] - **Schnittstellen und Integrationen**: Unterstützt TypeScript, Python, REST-API, CLI (`superserve mcp serve`) sowie `@superserve/mcp` (in CorpusIQ dokumentiert für stdio-MCP-Konfigurationen über `SUPERSERVE_API_KEY` oder CLI-Anmeldung via `~/.superserve/config.json`).[3][6] Zwischen Mai und November 2026 veröffentlichte Blogbeiträge beschreiben Integrationen mit Harbor-/Terminal-Bench-Evaluierungen, Cursor Cloud Agents, Phaser, Claude Managed Agents, Hermes und OpenClaw.[4] - **Preis- und Compliance-Angaben**: Nach Angaben von Superserve können Nutzende mit einer begrenzten kostenlosen Testphase (ohne Hinterlegung einer Kreditkarte) beginnen; kostenpflichtige Tarife starten bei **20 $/Monat** inklusive eines Nutzungsguthabens von 20 $, ergänzt durch Pro- und Enterprise-Stufen.[3] Die Website gibt an, **"HIPAA compliant"** (HIPAA-konform) zu sein, führt **"SOC 2 Type II in audit"** (SOC 2 Type II in Prüfung) auf und verlinkt auf ein Trust Center.[3]

## Paketversionen und nicht verifizierte Vergleiche

Mit Stand vom 23. Dezember 2026 führt der `main`-Branch des GitHub-Repositorys `@superserve/sdk` **0.15.0**, Python `superserve` **0.15.0**, `@superserve/cli` **2.0.0** und `@superserve/mcp` **0.8.0** auf.[1] Ein früherer Community-Beitrag auf daily.dev (14. Mai 2026) verwies auf eine ältere SDK-Version `0.6.0`.[5]

Die Startseite von Superserve zeigt ein Diagramm zur Startlatenz, das **"ComputeSDK, Oct 23, 2026"** zugeschrieben wird und die mediane Dauer von `create()` bis zum ersten Befehl über 100 gleichzeitige Sandboxes hinweg darstellt (`0,41 s` für Superserve im Vergleich zu den aufgeführten Werten für Cloudflare mit `0,68 s`, Vercel mit `0,72 s`, Modal mit `1,07 s`, Daytona mit `1,09 s`, E2B mit `1,44 s` und Google Cloud Run mit `3,12 s`).[3] Da die zugrunde liegende Testmethodik von ComputeSDK, die Hardwarekonfiguration und der Rohdatensatz im Rahmen dieser Auswertung nicht unabhängig eingesehen oder überprüft wurden, werden diese Zahlen ausschließlich als **vom Projekt dargestellte Angaben** und nicht als unabhängig bestätigte Leistungsrangliste erfasst.[3]

## Einschränkungen und unbestätigte Punkte

Mit Stand vom 23. Dezember 2026 konnten die folgenden Punkte in den ausgewerteten Quellen nicht bestätigt werden:[1][3] - Unabhängige Sicherheitsprüfungen durch Dritte hinsichtlich Sandbox-Isolierung, Seitenkanalresistenz oder einer abgeschlossenen SOC-2-Type-II-Zertifizierung (auf der Website als "in audit" aufgeführt).[3] - Vollständige Preistabellen für die Tarife Pro und Enterprise, genaue Guthabenobergrenzen der kostenlosen Testphase sowie Bestimmungen zum Service-Level-Agreement (SLA).[3] - Eine unabhängige Reproduktion oder die Rohmethodik hinter dem auf der Startseite von Superserve gezeigten ComputeSDK-Latenzdiagramm.[3] - Öffentlicher Code zur selbst gehosteten Bereitstellung oder Anleitungen zum Betrieb des Firecracker-Backends außerhalb des verwalteten Dienstes oder des VPC-Angebots für frühe Partner von Superserve.[1][3]

## Häufig gestellte Fragen

### Ist das gesamte Backend von Superserve Open Source?

Nein. Das unter Apache-2.0 lizenzierte GitHub-Repository (superserve-ai/superserve) enthält die TypeScript- und Python-SDKs, die CLI, den MCP-Server, die Next.js-Konsole, UI-Pakete, Dokumentation und Tests. Die gehostete Firecracker-MicroVM-Laufzeitumgebung und die Steuerungsebene (Control Plane) sind in diesem Repository nicht enthalten; die Nutzung in einer Private Cloud wird über ein VPC-Onboarding für frühe Partner angeboten. [1][2][3]

### Welche SDK-Sprachen und Werkzeuge stellt Superserve bereit?

Das Repository umfasst TypeScript (@superserve/sdk 0.15.0), Python (superserve 0.15.0, erfordert Python 3.9 oder neuer), eine CLI (@superserve/cli 2.0.0), einen MCP-Server (@superserve/mcp 0.8.0) sowie eine REST-API. [1][2][3]

### Wie funktioniert der Secrets-Broker von Superserve laut Projektunterlagen?

Laut Blog und Markplatzeintrag von Superserve werden API-Schlüssel nicht direkt in der Sandbox gespeichert. Umgebungsvariablen enthalten Proxy-Tokens, und die Plattform tauscht diese am Netzwerkrand (Network Edge) nur für freigegebene ausgehende Ziel-Hosts gegen die echten Anmeldedaten aus, während die Nutzung protokolliert wird. [4][7]

### Wurde unabhängig bestätigt, dass Superserve schneller ist als E2B, Modal oder Daytona?

Die Startseite von Superserve verweist auf ein ComputeSDK-Diagramm vom 23. Oktober 2026, das eine mediane Startzeit von 0,41 s bei 100 gleichzeitigen Sandboxes ausweist. Da die zugrunde liegende Testmethodik und die Rohdaten in den ausgewerteten Quellen nicht unabhängig überprüft wurden, ist nicht bestätigt, dass Superserve schneller als konkurrierende Plattformen ist. [3]

### Welche Angaben macht Superserve zu Preisen und Compliance?

Auf der Website werden eine begrenzte kostenlose Testphase ohne erforderliche Kreditkarte sowie kostenpflichtige Tarife ab 20 $/Monat (inklusive 20 $ Nutzungsguthaben) aufgeführt, ergänzt durch Pro- und Enterprise-Stufen für größere Sandboxes. Zudem wird angegeben, dass die Plattform HIPAA-konform sei und sich SOC 2 Type II derzeit in Prüfung befinde. [3]

## Zitierfähige Sätze

- Das GitHub-Repository superserve-ai/superserve ist unter Apache-2.0 lizenziert und vertreibt SDKs für TypeScript (@superserve/sdk 0.15.0) und Python (superserve 0.15.0, >=3.9), @superserve/cli (2.0.0), @superserve/mcp (0.8.0), die Konsolen-Benutzeroberfläche sowie die Dokumentation, nicht jedoch die gehostete Firecracker-Server-Laufzeitumgebung. [1][2]
- Superserve beschreibt seine Sandboxes als Firecracker-MicroVMs, die Pausieren und Fortsetzen (unter Beibehaltung von Arbeitsspeicher, Prozessen und Festplatte), Snapshot-Forking, CIDR-/Domain-Egress-Regeln, Anfrageprotokollierung und den Austausch von Anmeldedaten am Netzwerkrand unterstützen. [3][4][7]
- Laut der Website von Superserve beginnen kostenpflichtige Tarife bei 20 $/Monat (inklusive 20 $ Nutzungsguthaben), die Bereitstellung in einer Private Cloud erfolgt über ein VPC-Onboarding für frühe Partner auf AWS, GCP oder Azure, und es wird HIPAA-Konformität angegeben, während sich SOC 2 Type II in Prüfung befindet. [3]
- Die Startseite von Superserve zeigt ein Diagramm zur Startlatenz, das ComputeSDK (23. Okt. 2026) zugeschrieben wird und 0,41 s für Superserve ausweist, wobei Rohmethodik und unabhängige Überprüfung nicht vorlagen. [3]
- CorpusIQ dokumentiert die Konfiguration von @superserve/mcp über SUPERSERVE_API_KEY oder per CLI-Anmeldung (~/.superserve/config.json) unter Verwendung des stdio-Transports. [6]

## Zeitleiste

- 2025-10-10: Das öffentliche GitHub-Repository superserve-ai/superserve wurde erstellt. [1]
- 2026-05-14: daily.dev stellte das Repository vor und verwies dabei auf die frühere SDK-Version 0.6.0. [5]
- 2026-06-19: Superserve veröffentlichte einen Blogbeitrag zur Einführung des Austauschs von Anmeldedaten am Netzwerkrand mit Superserve Secrets (im Anschluss an einen Beitrag vom 12. Juni zur Integration von Claude Managed Agents). [4]
- 2026-10-01: Superserve veröffentlichte einen Integrationsbeitrag zum Betrieb von Cursor Cloud Agents in Superserve-Sandboxes. [4]
- 2026-11-04: Superserve veröffentlichte eine Anleitung zur Durchführung von Harbor- und Terminal-Bench-Evaluierungen in parallelen Cloud-Sandboxes. [4]
- 2026-12-22: Jüngster Commit im main-Branch von superserve-ai/superserve (beobachtet am 23. Dez. 2026). [1]

## Quellen

1. superserve-ai/superserve: Sandbox infrastructure for AI Agents. GitHub / Superserve. https://github.com/superserve-ai/superserve (geprüft 2026-12-23; tier 3: official site)
2. Superserve README.md. GitHub / Superserve. https://raw.githubusercontent.com/superserve-ai/superserve/main/README.md (geprüft 2026-12-23; tier 3: official site)
3. Superserve | Virtual machines for long-running agents. Superserve. https://www.superserve.ai/ (geprüft 2026-12-23; tier 3: official site)
4. Blog | Superserve - Virtual machines for long-horizon agents. Superserve. https://www.superserve.ai/blog/ (geprüft 2026-12-23; tier 3: official site)
5. GitHub - superserve-ai/superserve: Sandbox infrastructure for AI Agents. daily.dev. veröffentlicht 2026-05-14. https://daily.dev/posts/yba8xuinv (geprüft 2026-12-23; tier 2: academic or news)
6. Superserve MCP - Sandbox Infrastructure for AI Agents. CorpusIQ Docs. https://www.corpusiq.io/docs/hermes/mcp/servers/external/superserve-mcp (geprüft 2026-12-23; tier 2: academic or news)
7. Superserve: Firecracker VM Sandboxes for AI Agents, Pricing. The AI Agent Marketplace. https://theaiagentmarketplace.ai/launches/superserve (geprüft 2026-12-23; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Superserve." Version 3f211e49, 2026-12-23. https://mimirwiki.com/de/wiki/superserve
---

Canonical page: [https://mimirwiki.com/de/wiki/superserve](https://mimirwiki.com/de/wiki/superserve)
