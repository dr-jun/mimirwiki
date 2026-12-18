---
title: "Sakana Code"
subtitle: "Von Sakana AI veröffentlichter Open-Source-Agent-Harness für die Softwareentwicklung"
canonical_url: https://mimirwiki.com/de/wiki/sakana-code
language: de
page_class: entity
revision_sha256: b1c1e2aaebb6e99ed1c412178e52c93296d6fc9c3d9370301adb1b24a4d5750a
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/sakana-code.md
  txt: https://mimirwiki.com/de/wiki/sakana-code.txt
  json: https://mimirwiki.com/de/wiki/sakana-code.json
  jsonld: https://mimirwiki.com/de/wiki/sakana-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/sakana-code
  ko: https://mimirwiki.com/ko/wiki/sakana-code
  ja: https://mimirwiki.com/ja/wiki/sakana-code
  zh: https://mimirwiki.com/zh/wiki/sakana-code
  es: https://mimirwiki.com/es/wiki/sakana-code
  fr: https://mimirwiki.com/fr/wiki/sakana-code
  pt: https://mimirwiki.com/pt/wiki/sakana-code
  ru: https://mimirwiki.com/ru/wiki/sakana-code
  it: https://mimirwiki.com/it/wiki/sakana-code
  hi: https://mimirwiki.com/hi/wiki/sakana-code
  ar: https://mimirwiki.com/ar/wiki/sakana-code
---

> Canonical page: [https://mimirwiki.com/de/wiki/sakana-code](https://mimirwiki.com/de/wiki/sakana-code)

# Sakana Code

> Sakana AI hat Sakana Code eingeführt, damit Entwickler und Personen ohne Programmierkenntnisse Repositories untersuchen, berechtigungsgeschützte Befehle ausführen sowie belegte Berichte und Diagramme aus lokalen Dokumenten und Tabellenkalkulationen erstellen können. Die Kern-Engine und die CLI sind auf GitHub unter der Apache-2.0-Lizenz veröffentlicht und verfügen über eine Plugin-Architektur für die Steuerungsschleife, das Werkzeugset, die Benutzeroberfläche, den bearbeitbaren Systemprompt sowie WebAssembly-Middleware. Zwar ist die Harness-Software selbst Open Source, doch erfordert die Nutzung des Standardmodells Fugu Max v2 ein Konto auf der Sakana API Platform, das nach Token abgerechnet wird. Bis zum 31. Januar 2027 wurde ein Aktionsguthaben in Höhe von 10 US-Dollar angeboten.

Sakana Code ist ein am 15. Dezember 2026 von Sakana AI veröffentlichter, quelloffener und erweiterbarer Agent-Harness für die Softwareentwicklung. Er bietet eine Desktop-Anwendung sowie eine Befehlszeilenschnittstelle, die standardmäßig mit dem Orchestrierungsmodell Fugu Max v2 gekoppelt sind.

**Auch bekannt als:** SakanaCode, Sakana AI Coding Agent

## Wichtige Fakten

- **Entwickler:** Sakana AI [1]
- **Veröffentlichungsdatum:** 15. Dezember 2026 [1]
- **Lizenz:** Apache 2.0 (Kern-Engine und CLI) [1]
- **Standardmodell:** Fugu Max v2 (Sakana API Platform) [1]
- **Plattformen:** macOS-Desktop-App; macOS- und Linux-CLI (Windows geplant) [1]

## Grunddaten

- **Entwickler:** Sakana AI [1]
- **Erste Veröffentlichung:** 15. Dezember 2026 [1]
- **Repository:** github.com/SakanaAI/SakanaCode [2]
- **Lizenz:** Apache 2.0 [2]
- **Standardmodell:** Fugu Max v2 [1]
- **API-Preise:** $1,00 Input / $4,50 Output / $0,10 gecacht pro 1 Million Token [4]

## Überblick und Architektur

Sakana Code ist ein Coding-Agent-Harness, das darauf ausgelegt ist, Sprachmodelle über Softwareentwicklungs- und Dokumentenanalyse-Workflows hinweg zu orchestrieren. Es wurde am 15. Dezember 2026 von Sakana AI angekündigt und wird als macOS-Desktopanwendung zusammen mit einer Befehlszeilenschnittstelle für macOS und Linux ausgeliefert, wobei Windows-Unterstützung als geplannt gelistet ist. Der Quellcode der Kern-Engine und der CLI wird im öffentlichen GitHub-Repository SakanaAI/SakanaCode unter der Apache-2.0-Lizenz veröffentlicht. Anstatt einen einzelnen Workflow vorzugeben, stellt der Harness eine modulare Plugin-Architektur bereit, mit der Entwickler die Agenten-Steuerungsschleife, das verfügbare Werkzeugset, die Benutzeroberfläche, den bearbeitbaren Systemprompt sowie die auf WebAssembly basierende Middleware austauschen oder erweitern können.[1][2][5]

## Fähigkeiten und Arbeitsabläufe

Über das Lesen und Bearbeiten von Quellcode hinaus kann Sakana Code lokale Dateien inspizieren, Shell-Befehle mit ausdrücklicher Benutzergenehmigung ausführen sowie Geschäftsunterlagen oder Tabellenkalkulationen analysieren, um belegte Berichte und Diagramme zu erstellen. Den Versionshinweisen von Sakana AI und der japanischen Technologiepresse zufolge unterstützt der Desktop-Client zudem den Import von Dateien aus Google Drive, sodass auch Anwender ohne technischen Hintergrund Cloud-Dokumente mit der Analyse lokaler Arbeitsbereiche kombinieren können. Genehmigungsabfragen und bearbeitbare Systemanweisungen sind direkt in den Harness integriert, damit Teams überprüfen und einschränken können, wie der Agent mit lokalen Umgebungen interagiert.[1][5][6]

## Standardmodell und API-Preise

Sakana Code ist standardmäßig mit Fugu Max v2 gekoppelt, einer aktualisierten Version des im September 2026 eingeführten Orchestrierungsmodells Fugu Max von Sakana AI. Es ist wichtig, die Open-Source-Harness-Software vom gehosteten Modelldienst zu unterscheiden: Während Sakana Code selbst unter der Apache-2.0-Lizenz vertrieben wird, erfordert der Aufruf von Fugu Max v2 eine Registrierung auf der Sakana API Platform. Im Modellkatalog der Sakana API Platform ist Fugu Max v2 mit 1,00 US-Dollar pro Million Input-Token, 4,50 US-Dollar pro Million Output-Token und 0,10 US-Dollar pro Million gecachter Input-Token bepreist. Um die frühzeitige Nutzung zu fördern, bot Sakana AI bis zum 31. Januar 2027 kostenlose API-Guthaben im Wert von 10 US-Dollar an, die laut Berichten von ITmedia auf die ersten 5.000 Konten limitiert waren.[1][3][4][6]

## Verfügbarkeit und unbestätigte Details

Zum Start ist die Desktop-Anwendung auf macOS beschränkt, während Linux-Nutzer über die CLI unterstützt werden und die Windows-Unterstützung ein zukünftiges Element der Roadmap darstellt. Da die Veröffentlichung am 15. Dezember 2026 stattfand, wurden unabhängige Benchmark-Vergleiche durch Dritte mit konkurrierenden Coding-Agent-Harnesses, Bereitstellungsstufen für Unternehmen oder Regionen sowie typische reale Token-Ausgaben bei rechenintensiven Workflows mit mehreren Schritten noch nicht eigenständig dokumentiert.[1][5][6]

## Häufig gestellte Fragen

### Ist Sakana Code völlig kostenlos nutzbar?

Die Kern-Engine und die CLI von Sakana Code sind unter der Apache-2.0-Lizenz Open Source, aber die Nutzung des standardmäßig gehosteten Fugu Max v2 Modells erfordert ein Konto auf der Sakana API Platform, das pro Token abgerechnet wird. Bis zum 31. Januar 2027 war ein Aktionsguthaben von 10 US-Dollar verfügbar. [1][2][4][6]

### Welche Betriebssysteme unterstützt Sakana Code zum Start?

Zum Start am 15. Dezember 2026 unterstützt Sakana Code eine macOS-Desktopanwendung sowie eine CLI für macOS und Linux; eine Windows-Unterstützung ist geplant. [1][5]

### Wie können Entwickler Sakana Code anpassen?

Sakana Code stellt eine Plugin-Architektur bereit, die das Ersetzen oder Erweitern der Steuerungsschleife, des Werkzeugsets, der Benutzeroberfläche, des bearbeitbaren Systemprompts und der WebAssembly-Middleware ermöglicht. [1][2]

### Können Personen ohne Programmierkenntnisse Sakana Code für nicht-programmierbezogene Dokumente nutzen?

Ja. Sakana Code unterstützt die Analyse lokaler Dokumente und Tabellenkalkulationen zur Erstellung belegter Berichte und Diagramme, und die Desktop-App kann Dateien aus Google Drive importieren. [1][5][6]

## Zitierfähige Sätze

- Sakana AI hat Sakana Code am 15. Dezember 2026 als erweiterbaren Coding-Agent-Harness mit einer macOS-Desktop-App und einer macOS/Linux-CLI veröffentlicht. [1][5]
- Die Kern-Engine und die CLI von Sakana Code sind auf GitHub unter der Apache-2.0-Lizenz mit Plugin-Unterstützung für die Steuerungsschleife, das Werkzeugset, die Benutzeroberfläche und die WebAssembly-Middleware veröffentlicht. [1][2]
- Sakana Code verwendet Fugu Max v2 als Standard-Orchestrierungsmodell über die Sakana API Platform. [1][4]
- Die API-Preise für Fugu Max v2 betragen 1,00 US-Dollar pro Million Input-Token, 4,50 US-Dollar pro Million Output-Token und 0,10 US-Dollar pro Million gecachter Input-Token. [4][6]
- Sakana AI bot bis zum 31. Januar 2027 ein Aktions-API-Guthaben von 10 US-Dollar an, das laut ITmedia für die ersten 5.000 Konten verfügbar war. [1][6]

## Zeitleiste

- 2026-09-11: Sakana AI stellt das Orchestrierungsmodell Fugu Max vor. [3]
- 2026-12-15: Sakana AI veröffentlicht Sakana Code (Desktop-App und CLI) unter Apache 2.0 zusammen mit Fugu Max v2 auf der Sakana API Platform. [1][2][5]
- 2027-01-31: Geplantes Ablaufdatum für die Werbeaktion mit dem kostenlosen 10-US-Dollar-API-Guthaben zum Start. [1][6]

## Quellen

1. Sakana Code Release. Sakana AI. veröffentlicht 2026-12-15. https://sakana.ai/sakana-code-release/ (geprüft 2026-12-17; tier 3: official site)
2. SakanaAI/SakanaCode GitHub Repository. GitHub. https://github.com/SakanaAI/SakanaCode (geprüft 2026-12-17; tier 3: official site)
3. Fugu Max Release. Sakana AI. veröffentlicht 2026-09-11. https://sakana.ai/fugu-max-release/ (geprüft 2026-12-17; tier 3: official site)
4. Sakana API Platform Models. Sakana AI. https://console.sakana.ai/models (geprüft 2026-12-17; tier 3: official site)
5. Sakana AI releases open-source coding agent harness Sakana Code. Impress Watch (AI Watch). veröffentlicht 2026-12-15. https://ai.watch.impress.co.jp/docs/news/2164954.html (geprüft 2026-12-17; tier 2: academic or news)
6. Sakana AI launches Sakana Code with Fugu Max v2 and API credit campaign. ITmedia AI+. veröffentlicht 2026-12-15. https://www.itmedia.co.jp/aiplus/article/2612/15/2000004039/ (geprüft 2026-12-17; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Sakana Code." Version b1c1e2aa, 2026-12-17. https://mimirwiki.com/de/wiki/sakana-code
---

Canonical page: [https://mimirwiki.com/de/wiki/sakana-code](https://mimirwiki.com/de/wiki/sakana-code)
