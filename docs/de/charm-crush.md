---
title: "Crush (Charm)"
subtitle: "Plattformübergreifender Terminal-KI-Programmieragent von Charmbracelet mit Unterstützung für mehrere LLMs, LSPs und MCP"
canonical_url: https://mimirwiki.com/de/wiki/charm-crush
language: de
page_class: entity
revision_sha256: a6c314e6009ce7862e67e61d7acf6f712d9034d568616615f65464ddba3d56f1
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/charm-crush.md
  txt: https://mimirwiki.com/de/wiki/charm-crush.txt
  json: https://mimirwiki.com/de/wiki/charm-crush.json
  jsonld: https://mimirwiki.com/de/wiki/charm-crush.jsonld
translations:
  en: https://mimirwiki.com/wiki/charm-crush
  ko: https://mimirwiki.com/ko/wiki/charm-crush
  ja: https://mimirwiki.com/ja/wiki/charm-crush
  zh: https://mimirwiki.com/zh/wiki/charm-crush
  es: https://mimirwiki.com/es/wiki/charm-crush
  fr: https://mimirwiki.com/fr/wiki/charm-crush
  pt: https://mimirwiki.com/pt/wiki/charm-crush
  ru: https://mimirwiki.com/ru/wiki/charm-crush
  it: https://mimirwiki.com/it/wiki/charm-crush
  hi: https://mimirwiki.com/hi/wiki/charm-crush
  ar: https://mimirwiki.com/ar/wiki/charm-crush
---

> Canonical page: [https://mimirwiki.com/de/wiki/charm-crush](https://mimirwiki.com/de/wiki/charm-crush)

# Crush (Charm)

> Crush wird als statisch gelinkte Binärdatei für macOS, Linux, Windows, Android und BSD-Systeme bereitgestellt, läuft standardmäßig in einer Terminal-Benutzeroberfläche (TUI) und unterstützt Headless-Automatisierung, den Modellwechsel während einer laufenden Sitzung sowie projektbezogene Einzelsitzungen. Mit der am 10. Dezember 2026 (UTC) veröffentlichten Version v1.0.0 führte Crush ein interaktives Terminalpanel mit Tastaturübergabe an den Nutzer (ctrl+t), eine Kontextkomprimierung unter Beibehaltung des jüngsten Verlaufs sowie eine eigene Dokumentationsseite unter der Lizenz FSL-1.1-MIT ein.

Crush ist ein terminalbasierter KI-Programmieragent der Charmbracelet, Inc., der vom Entwickler gewählte Large Language Models (LLMs), Language Server Protocols (LSPs) und Werkzeuge des Model Context Protocol (MCP) direkt mit lokalen Codebasen und Shell-Arbeitsabläufen verbindet.

**Auch bekannt als:** Crush, Charm Crush, charmbracelet/crush

## Wichtige Fakten

- **Entwickler:** Charmbracelet, Inc. [6]
- **Version 1.0.0:** 10. Dezember 2026 (15:43 UTC) [1]
- **Lizenz:** FSL-1.1-MIT (MIT nach 2 Jahren) [6]
- **Erweiterungen:** LSP, MCP (http/stdio/sse), Channels [2]
- **Plattformen:** macOS, Linux, Windows, BSD, Android [2]

## Grunddaten

- **Entwickler:** Charmbracelet, Inc. [6]
- **Kategorie:** Terminal-KI-Programmieragent (TUI / CLI) [1]
- **Version 1.0.0:** 10. Dezember 2026 UTC [1]
- **Lizenz:** FSL-1.1-MIT [6]
- **Modellunterstützung:** Multimodell; OpenAI/Anthropic-APIs [2]
- **Dokumentation:** crush.charm.land [1]

## Grunddesign und Ökosystem

Aufbauend auf dem Terminal-Ökosystem von Charm ist Crush ein statisch gelinkter, terminalbasierter Programmieragent, der standardmäßig in einer vollständigen Terminal-Benutzeroberfläche (TUI) arbeitet und auch ohne grafische Oberfläche (headless) ausgeführt werden kann.[1][2] Statt Entwickler an einen einzelnen Modellanbieter zu binden, unterstützt Crush mehrere LLM-Anbieter sowie benutzerdefinierte OpenAI- oder Anthropic-kompatible APIs, sodass Nutzer das Modell mitten in einer Sitzung unter Beibehaltung des Gesprächskontexts wechseln und mehrere Sitzungen pro Projekt verwalten können.[2][3]

Crush bindet Language Server Protocols (LSPs) für die Code-Analyse ein, erweitert den Funktionsumfang über Server des Model Context Protocol (MCP) per `http`, `stdio` und `sse` und unterstützt das Echtzeit-Einspeisen von Ereignissen in Sitzungen über Claude Channels.[2] Erstklassige Unterstützung besteht für macOS, Linux, Windows (PowerShell und WSL), Android, FreeBSD, OpenBSD und NetBSD, mit Paketen über Homebrew, npm, Winget, Arch AUR, FreeBSD pkg und `go install`.[2][7]

## Version 1.0.0: Interaktive Terminals und Komprimierung

Mit der Veröffentlichung am 10. Dezember 2026 (15:43 UTC) führte Crush v1.0.0 eine eigene Dokumentationsseite (`crush.charm.land`) sowie ein über dem Editor angedocktes interaktives Terminal ein.[1][3] Anders als frühere nicht-interaktive Befehlsausführungen, die bei Eingabeaufforderungen blockieren konnten, ermöglicht es das interaktive Terminal dem Agenten, Programme wie `git commit`, eine Python-REPL, `gh auth login` oder Vollbild-TUIs unter Beobachtung des Nutzers zu steuern oder die Tastaturkontrolle per `ctrl+t` an den Nutzer zu übergeben, etwa zur Eingabe von Passwörtern, 2FA-Codes oder Commit-Nachrichten, bevor die Steuerung wieder an den Agenten zurückkehrt.[1]

Version 1.0.0 überarbeitete zudem die Kontextkomprimierung für lange Sitzungen: Crush bewahrt den jüngsten Teil der Konversation wortgetreu auf (konfigurierbar über `compaction tail-tokens`, standardmäßig 15 % des Kontextfensters), fasst nur frühere Nachrichten zusammen, kürzt ältere Werkzeugausgaben, zeigt eine Zusammenfassungskarte an, speichert das vollständige Protokoll in einer lokalen Datei und bietet optional ein komprimierungsübergreifendes Gedächtnis (`observe-memory`).[1][4]

## Werkzeugberechtigungen und Lizenzierung

Standardmäßig fragt Crush den Nutzer vor der Ausführung von Werkzeugen um Erlaubnis, wobei sich das Berechtigungsverhalten über Konfigurationsoptionen anpassen lässt, sodass Teams und Einzelpersonen Automatisierung und Sicherheit gegeneinander abwägen können.[4][5]

Crush v1.0.0 wird unter der Functional Source License, Version 1.1, MIT Future License (`FSL-1.1-MIT`) mit Urheberrecht 2025-2026 von Charmbracelet, Inc. vertrieben.[6] Gemäß FSL-1.1-MIT erhält jede veröffentlichte Version zwei Jahre nach ihrem Erscheinungsdatum zusätzlich die Lizenzbedingungen der MIT-Lizenz.[6]

## Unbestätigte Leistungsfaktoren

Offizielle Versionshinweise und Dokumentationen beschreiben die Architektur, die Konfigurationsmöglichkeiten und die plattformübergreifenden Installationsmethoden von Crush.[1][2][4][7] Mit Stand vom 13. Dezember 2026 liegen keine unabhängigen Benchmarks zur Aufgabenbewältigung über verschiedene Betriebssysteme und angebundene LLM-Anbieter hinweg sowie keine bestätigten quantitativen Messwerte zu den Auswirkungen der endbewahrenden Komprimierung auf große Codebasen mit vielen Dateien vor.[1][4]

## Häufig gestellte Fragen

### Was ist Crush von Charm?

Crush ist ein terminalbasierter KI-Programmieragent von Charmbracelet, der vom Entwickler ausgewählte LLMs, LSPs und MCP-Server unter macOS, Linux, Windows, Android und BSD mit lokalen Codebasen verbindet. [1][2]

### Wie funktioniert das interaktive Terminal in Crush v1.0.0?

Crush v1.0.0 ergänzt ein echtes interaktives Terminal oberhalb des Editors, in dem der Agent interaktive Programme (wie git commit oder gh auth login) bedienen kann und Nutzer jederzeit ctrl+t drücken können, um die Tastaturkontrolle zu übernehmen oder zurückzugeben. [1]

### Wie geht Crush mit langen Programmiersitzungen um?

Die Komprimierung in v1.0.0 behält den jüngsten Abschnitt der Konversation wortgetreu bei (standardmäßig 15 % des Kontextfensters), fasst frühere Gesprächsrunden zusammen, kürzt alte Werkzeugausgaben und speichert das vollständige Protokoll in einer Datei. [1][4]

### Welche Lizenz verwendet Crush v1.0.0?

Crush v1.0.0 nutzt die Functional Source License 1.1 mit MIT Future License (FSL-1.1-MIT), nach der jede veröffentlichte Version zwei Jahre nach Erscheinen zusätzlich den MIT-Lizenzbedingungen unterliegt. [6]

## Zitierfähige Sätze

- Charmbracelet veröffentlichte Crush v1.0.0 am 10. Dezember 2026 (15:43 UTC) als statisch gelinkten, plattformübergreifenden Terminal-KI-Programmieragenten. [1][2]
- Crush v1.0.0 führte ein über dem Editor angedocktes interaktives Terminal mit Tastaturübergabe per ctrl+t zwischen dem Programmieragenten und dem Nutzer ein. [1]
- Crush unterstützt den Modellwechsel während der Sitzung über mehrere Anbieter hinweg, LSP-Kontext, MCP-Server (http, stdio, sse) und eine sitzungsbezogene Komprimierung unter Erhalt des jüngsten Verlaufs. [1][2][4]
- Crush v1.0.0 steht unter der Lizenz FSL-1.1-MIT, die einer Version zwei Jahre nach ihrer Veröffentlichung die Bedingungen der MIT-Lizenz einräumt. [6]

## Zeitleiste

- 2026-12-10: Charmbracelet veröffentlicht Crush v1.0.0 auf GitHub (15:43 UTC) und führt interaktive Terminals, die endbewahrende Kontextkomprimierung sowie die Dokumentationsseite crush.charm.land ein. [1][3]

## Quellen

1. Release v1.0.0 (charmbracelet/crush). GitHub (Charmbracelet). veröffentlicht 2026-12-10. https://github.com/charmbracelet/crush/releases/tag/v1.0.0 (geprüft 2026-12-13; tier 3: official site)
2. Crush v1.0.0 README.md. GitHub (Charmbracelet). veröffentlicht 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/README.md (geprüft 2026-12-13; tier 3: official site)
3. Getting Started with Crush. Charmbracelet Documentation. https://crush.charm.land/getting-started/ (geprüft 2026-12-13; tier 3: official site)
4. Configuration Options and Compaction. Charmbracelet Documentation. https://crush.charm.land/configuration/options/ (geprüft 2026-12-13; tier 3: official site)
5. Tool Permissions. Charmbracelet Documentation. https://crush.charm.land/configuration/permissions/ (geprüft 2026-12-13; tier 3: official site)
6. Crush v1.0.0 LICENSE.md (FSL-1.1-MIT). GitHub (Charmbracelet). veröffentlicht 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/LICENSE.md (geprüft 2026-12-13; tier 3: official site)
7. Installation Guide. Charmbracelet Documentation. https://crush.charm.land/installation/ (geprüft 2026-12-13; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Crush (Charm)." Version a6c314e6, 2026-12-13. https://mimirwiki.com/de/wiki/charm-crush
---

Canonical page: [https://mimirwiki.com/de/wiki/charm-crush](https://mimirwiki.com/de/wiki/charm-crush)
