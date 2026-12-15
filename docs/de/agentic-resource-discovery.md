---
title: "Agentic Resource Discovery (ARD)"
subtitle: "Offene föderierte Discovery-Spezifikation, die KI-Clients vor dem Aufruf das Auffinden externer Tools, Skills, MCP-Server und Agenten ermöglicht"
canonical_url: https://mimirwiki.com/de/wiki/agentic-resource-discovery
language: de
page_class: concept
revision_sha256: fcfc6c94a7ff44391a692f64308936cd823b18f5602551855381ccc90254cc9e
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/agentic-resource-discovery.md
  txt: https://mimirwiki.com/de/wiki/agentic-resource-discovery.txt
  json: https://mimirwiki.com/de/wiki/agentic-resource-discovery.json
  jsonld: https://mimirwiki.com/de/wiki/agentic-resource-discovery.jsonld
translations:
  en: https://mimirwiki.com/wiki/agentic-resource-discovery
  ko: https://mimirwiki.com/ko/wiki/agentic-resource-discovery
  ja: https://mimirwiki.com/ja/wiki/agentic-resource-discovery
  zh: https://mimirwiki.com/zh/wiki/agentic-resource-discovery
  es: https://mimirwiki.com/es/wiki/agentic-resource-discovery
  fr: https://mimirwiki.com/fr/wiki/agentic-resource-discovery
  pt: https://mimirwiki.com/pt/wiki/agentic-resource-discovery
  ru: https://mimirwiki.com/ru/wiki/agentic-resource-discovery
  it: https://mimirwiki.com/it/wiki/agentic-resource-discovery
  hi: https://mimirwiki.com/hi/wiki/agentic-resource-discovery
  ar: https://mimirwiki.com/ar/wiki/agentic-resource-discovery
---

> Canonical page: [https://mimirwiki.com/de/wiki/agentic-resource-discovery](https://mimirwiki.com/de/wiki/agentic-resource-discovery)

# Agentic Resource Discovery (ARD)

> Am 26. August 2026 als Proposal v0.91 veröffentlicht (verfasst von Mitwirkenden von Google und Hugging Face zusammen mit R.V. Guha), ergänzt ARD den AI Catalog (/.well-known/ai-catalog.json) über /.well-known/ard.json-Manifeste und POST /search-Abfragen. Am 14. Dezember 2026 hob der Google Developers Blog die Ökosystem-Ausrichtung von SAP Agent Gateway, AWS, Microsoft und GitHub, Cisco, Snowflake, Hugging Face und Google sowie gemeinsame Forschung zu kryptografischem Vertrauen mit dem MIT Media Lab und Cisco Outshift hervor.

Agentic Resource Discovery (ARD) ist eine offene Discovery-Spezifikation, mit der KI-Clients föderierte Discovery-Dienste nach externen Fähigkeiten wie Agenten, MCP-Servern, Skills, Plugins und APIs abfragen können, bevor sie diese aufrufen. ARD liegt strikt vor der Ausführung und baut auf maschinenlesbaren AI-Catalog-Beständen auf.

**Auch bekannt als:** ARD, Agent Resource Discovery

## Wichtige Fakten

- **Spezifikationsversion:** v0.91 Proposal (26. August 2026) (Stand 2026-12-15) [3]
- **Well-Known-Manifeste:** /.well-known/ard.json und /.well-known/ai-catalog.json [1]
- **Indexierte Ressourcentypen:** Agent-Plugins, Skills, MCP-Server, A2A-Agenten [1]
- **IETF-Draft-Status:** Individueller Internet-Draft (30. Okt. 2026; kein RFC) (Stand 2026-12-15) [6]
- **Ökosystem-Ausrichtung:** SAP, AWS, Microsoft/GitHub, Cisco, Snowflake, HF, Google (Stand 2026-12-15) [1]

## Grunddaten

- **Name der Spezifikation:** Agentic Resource Discovery (ARD) [2]
- **Abkürzung:** ARD [2]
- **Entwurfsversion:** v0.91 (datiert auf den 26. August 2026) [3]
- **Autoren von v0.91:** Junjie Bu (Google), R.V. Guha, Shaun Smith (HF) [3]
- **Begleitschicht:** AI Catalog (ai-catalog.io) [4]
- **Beschreibungsformat:** JSON-LD-Knoten und Namensräume [3]
- **IETF-Einreichung:** draft-jimenez-dawn-ard-initial-contact-00 [6]
- **Abgrenzung:** Nur Discovery vor dem Aufruf (keine Laufzeitumgebung) [2]

## Zweck von Agentic Resource Discovery und Verhältnis zu AI Catalog

Agentic Resource Discovery (ARD) legt fest, wie KI-Clients Discovery-Dienste ('Finder') vor jeder Ausführung fragen, welche externen Fähigkeiten für eine bestimmte Aufgabe existieren.[2][3] ARD ist ausdrücklich keine Ausführungslaufzeit und ersetzt keine Protokolle wie MCP, A2A oder Agent Skills; sobald ein Client einen passenden Eintrag lokalisiert hat, ruft er die Ressource über deren eigenes natives Protokoll und deren Zugriffskontrollen auf.[1][2]

ARD arbeitet auf Basis der begleitenden Spezifikation AI Catalog: Anbieter stellen maschinenlesbare Ressourcenverzeichnisse unter `/.well-known/ai-catalog.json` bereit, während ARD suchbereite Manifeste (`/.well-known/ard.json`), `POST /search`-Abfragen zur Laufzeit und föderierte Verweise zwischen mehreren unabhängigen Findern mithilfe von JSON-LD-Beschreibungen definiert.[1][3][4][5]

## Von Agentic Resource Discovery indexierte Ressourcentypen

Laut dem Überblick des Google Developers Blog vom 14. Dezember 2026 indexieren AI Catalogs und ARD-Finder derzeit vier zentrale Ressourcenkategorien, sodass Clients schrittweise nur die für einen Arbeitsablauf benötigten Tools oder Agenten laden können.[1]

| Ressourcentyp | Paketierung / Deskriptor | Auflösung durch ARD | Quelle |
| --- | --- | --- | --- |
| Agent-Plugins | `plugin.json`-Manifest mit optionalen `skills/` und `mcp.json` | Indexiert für Paket-Discovery vor dem Laden | [1] |
| Agent-Skills | `SKILL.md`-Anweisungen und Pakete aus mehreren Dateien | Einstufung über `representativeQueries` zur schrittweisen Offenlegung | [1] |
| MCP-Clients und -Server | MCP Server Cards | `POST /search` löst entfernte Transport-Endpunkte und Protokollversionen auf | [1] |
| A2A-Agenten | Agent Card, `urn:air:<publisher>:...`, signiertes Vertrauensmanifest | Verknüpft Fähigkeiten von Peer-Agenten mit einer verifizierbaren Anbieteridentität | [1] |

## Ökosystem-Ausrichtung von Agentic Resource Discovery und Status des IETF-Drafts

Am 14. Dezember 2026 berichtete der Google Developers Blog über eine Ökosystem-Ausrichtung rund um offene Agenten-Discovery mit Beteiligung von SAP (das AI Catalog und ARD in das allgemein verfügbare SAP Agent Gateway integriert hat), AWS, Microsoft und GitHub, Cisco, Snowflake, Hugging Face und Google sowie über Referenzimplementierungen der ARD-Arbeitsgruppe.[1][7] Der Beitrag hob außerdem gemeinsame Forschung des MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY) und Google zur Verbindung von Unternehmenskatalogen und unabhängigen Entwicklern über kryptografisches Vertrauen hervor.[1]

Parallel dazu dokumentiert ein individueller IETF Internet-Draft, `draft-jimenez-dawn-ard-initial-contact-00` (verfasst von Jaime Jimenez, Junjie Bu und Jari Arkko, zuletzt aktualisiert am 30. Oktober 2026), die Erstkontakt-Mechanismen für ARD.[6] Der IETF Datatracker weist darauf hin, dass es sich um eine individuelle Einreichung ohne definierten RFC-Stream, ohne IETF-Billigung und ohne formellen Status im IETF-Standardisierungsprozess handelt.[6]

## Grenzen der Standardisierung und Verbreitung von Agentic Resource Discovery

Mit Stand vom 15. Dezember 2026 bleibt ARD v0.91 ein Spezifikationsvorschlag, und das begleitende IETF-Dokument ist ein individueller Internet-Draft statt eines verabschiedeten Arbeitsgruppen-Standards oder eines finalen RFC.[3][6]

Die tatsächliche herstellerübergreifende Interoperabilität, Produktions-Nutzungsraten bei AWS, Microsoft/GitHub, Cisco, Snowflake und anderen genannten Plattformen sowie der genaue Funktionsumfang der jeweiligen Anbieterimplementierungen erfordern eine unabhängige Prüfung je Anbieter.[1][7]

## Häufig gestellte Fragen

### Ersetzt Agentic Resource Discovery (ARD) Protokolle wie MCP oder A2A?

Nein. ARD setzt strikt vor dem Aufruf an, um KI-Clients beim Auffinden externer Ressourcen zu unterstützen. Nach der Discovery werden MCP-Server, A2A-Agenten, Skills oder APIs über ihre eigenen nativen Protokolle und Zugriffskontrollen aufgerufen. [1][2]

### Wie arbeiten ARD und AI Catalog zusammen?

AI Catalog definiert, wie Anbieter Ressourcen unter /.well-known/ai-catalog.json auflisten, während ARD darauf aufbaut und /.well-known/ard.json-Manifeste, POST /search-Abfragen zur Laufzeit sowie föderierte Verweise zwischen Findern bereitstellt. [1][4][5]

### Ist ARD ein offizieller IETF-RFC-Standard?

Nein. Mit Stand vom 15. Dezember 2026 ist draft-jimenez-dawn-ard-initial-contact-00 (aktualisiert am 30. Oktober 2026) ein individueller Internet-Draft ohne RFC-Stream oder formelle IETF-Billigung, und die ARD-Spezifikation v0.91 ist ein Vorschlag. [3][6]

### Welche Plattformen wurden im Dezember 2026 als mit ARD abgestimmt genannt?

Der Google Developers Blog nannte am 14. Dezember 2026 SAP Agent Gateway (allgemein verfügbar), AWS, Microsoft und GitHub, Cisco, Snowflake, Hugging Face und Google sowie gemeinsame Forschung mit dem MIT Media Lab und Cisco Outshift. [1]

## Zitierfähige Sätze

- Agentic Resource Discovery (ARD) ist eine offene Discovery-Spezifikation vor dem Aufruf (Proposal v0.91, 26. August 2026), die JSON-LD nutzt, um KI-Clients beim Auffinden externer Tools, Skills, MCP-Server und Agenten zu helfen. [2][3]
- ARD baut auf AI Catalog (/.well-known/ai-catalog.json) auf, indem es /.well-known/ard.json-Manifeste, POST /search-Abfragen und föderierte Verweise über unabhängige Finder hinweg definiert. [1][4][5]
- Am 14. Dezember 2026 berichtete der Google Developers Blog über eine Ausrichtung auf offene Agenten-Discovery unter Beteiligung von SAP Agent Gateway (GA), AWS, Microsoft und GitHub, Cisco, Snowflake, Hugging Face und Google. [1]
- Gemeinsame Forschung von MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY) und Google untersucht die Verbindung von Unternehmenskatalogen und unabhängigen Entwicklern mit kryptografischem Vertrauen. [1]
- Das IETF-Dokument draft-jimenez-dawn-ard-initial-contact-00 (aktualisiert am 30. Oktober 2026) ist ein individueller Internet-Draft ohne formelle IETF-Billigung oder RFC-Status. [6]

## Zeitleiste

- 2026-08-26: Das ARD-Spezifikations-Proposal v0.91 wird veröffentlicht und fasst die föderierte Discovery-Beschreibungsschicht in JSON-LD und Namensräumen neu zusammen. [3]
- 2026-10-30: Der individuelle IETF Internet-Draft draft-jimenez-dawn-ard-initial-contact-00 zum Erstkontakt bei ARD wird im IETF Datatracker aktualisiert. [6]
- 2026-12-14: Der Google Developers Blog erläutert die Integration von ARD und AI Catalog im SAP Agent Gateway, eine breitere Plattform-Ausrichtung sowie gemeinsame Vertrauensforschung mit dem MIT Media Lab und Cisco Outshift. [1]

## Quellen

1. Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog. Google Developers Blog. veröffentlicht 2026-12-14. https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/ (geprüft 2026-12-15; tier 3: official site)
2. Agentic Resource Discovery Specification. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ (geprüft 2026-12-15; tier 3: official site)
3. ARD Specification v0.91 (Proposal). AgenticResourceDiscovery.org. veröffentlicht 2026-08-26. https://agenticresourcediscovery.org/spec/ (geprüft 2026-12-15; tier 3: official site)
4. AI Catalog. AI Catalog. https://ai-catalog.io/ (geprüft 2026-12-15; tier 3: official site)
5. AI Catalog Specification. AI Catalog. https://ai-catalog.io/specification/ (geprüft 2026-12-15; tier 3: official site)
6. draft-jimenez-dawn-ard-initial-contact-00 - Agent Resource Discovery (ARD): Initial Contact. IETF Datatracker. veröffentlicht 2026-10-30. https://datatracker.ietf.org/doc/draft-jimenez-dawn-ard-initial-contact/ (geprüft 2026-12-15; tier 2: academic or news)
7. Reference Implementations. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ref_implementations/ (geprüft 2026-12-15; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Agentic Resource Discovery (ARD)." Version fcfc6c94, 2026-12-15. https://mimirwiki.com/de/wiki/agentic-resource-discovery
---

Canonical page: [https://mimirwiki.com/de/wiki/agentic-resource-discovery](https://mimirwiki.com/de/wiki/agentic-resource-discovery)
