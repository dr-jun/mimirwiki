---
title: "n8n Werk"
subtitle: "Quelloffene Desktop-Arbeitsumgebung für Coding-Agenten unter Apache-2.0-Lizenz (Forschungsvorschau) von n8n Labs"
canonical_url: https://mimirwiki.com/de/wiki/n8n-werk
language: de
page_class: entity
revision_sha256: 1c4717295de309bd3ac303a2e4397b0a676edfc86124a8c74583da730660510b
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/n8n-werk.md
  txt: https://mimirwiki.com/de/wiki/n8n-werk.txt
  json: https://mimirwiki.com/de/wiki/n8n-werk.json
  jsonld: https://mimirwiki.com/de/wiki/n8n-werk.jsonld
translations:
  en: https://mimirwiki.com/wiki/n8n-werk
  ko: https://mimirwiki.com/ko/wiki/n8n-werk
  ja: https://mimirwiki.com/ja/wiki/n8n-werk
  zh: https://mimirwiki.com/zh/wiki/n8n-werk
  es: https://mimirwiki.com/es/wiki/n8n-werk
  fr: https://mimirwiki.com/fr/wiki/n8n-werk
  pt: https://mimirwiki.com/pt/wiki/n8n-werk
  ru: https://mimirwiki.com/ru/wiki/n8n-werk
  it: https://mimirwiki.com/it/wiki/n8n-werk
  hi: https://mimirwiki.com/hi/wiki/n8n-werk
  ar: https://mimirwiki.com/ar/wiki/n8n-werk
---

> Canonical page: [https://mimirwiki.com/de/wiki/n8n-werk](https://mimirwiki.com/de/wiki/n8n-werk)

# n8n Werk

> n8n Werk (n8n-io/werk) ist eine kostenlose, quelloffene (Apache-2.0) Desktop-Arbeitsumgebung für KI-Agenten in der Forschungsvorschau von n8n Labs, getrennt von der regulären n8n-Automatisierungsplattform und dem n8n Assistant. Das am 10. Dezember 2026 erstellte TypeScript-Repository erreichte bis zum 25. Dezember 2026 750 Sterne, 65 Forks und 1.785 Commits mit Version v0.1.103 (2026-12-25) als aktuellem Release. Zu den Funktionen zählen parallele Git-Worktree-Threads, menschliche Prüfung vor dem Mergen, visuelle Diagramme/klickbare Prototypen, autonome Hintergrund-Bots sowie Bring-Your-Own-Model-Zugang. PR #246 für Windows-x64- und WSL-2-Unterstützung wurde am 24. Dezember 2026 gemergt; v0.1.103 liefert Installer für macOS, Linux (AppImage) und Windows (setup.exe). Laut Nutzungsbedingungen werden Apache-2.0-Rechte nicht eingeschränkt.

n8n Werk (github.com/n8n-io/werk) ist eine quelloffene Desktop-Arbeitsumgebung für Coding-Agenten, die von n8n Labs (n8n GmbH, Berlin) entwickelt und im Dezember 2026 unter der Apache-Lizenz 2.0 als frühe Forschungsvorschau (Research Preview) veröffentlicht wurde. Unabhängig von der knotenbasierten Kernplattform für Workflow-Automatisierung von n8n betreibt Werk ein eigenes anpassbares Agenten-Harness, parallele Coding-Threads auf Basis von Git-Worktrees, visuelle Diagramm- und Prototyp-Ausgaben sowie wiederkehrende autonome Bots unter Verwendung eigener Modellanbieter-Schlüssel oder Abonnements der Nutzenden.

**Auch bekannt als:** Werk, n8n-io/werk, 엔에이트엔 워크

## Wichtige Fakten

- **Entwickler / Status:** n8n Labs (n8n GmbH, Berlin); frühe Forschungsvorschau (Research Preview) [5]
- **Lizenz / Bedingungen:** Apache License 2.0; Werk-Nutzungsbedingungen schränken Apache-2.0-Rechte nicht ein [5]
- **Aktuelles Release (2026-12-25):** v0.1.103 (2026-12-25T13:24Z; macOS, Linux AppImage, Windows setup.exe) (Stand 2026-12-25) [2]
- **GitHub-Metriken (2026-12-25):** 750 Sterne, 65 Forks, 1.785 Commits, 30 offene Issues (TypeScript) (Stand 2026-12-25) [1]
- **Windows x64 (PR #246):** Gemergt am 2026-12-24T22:15Z (enthalten ab v0.1.102) (Stand 2026-12-25) [6]

## Grunddaten

- **Produktname:** n8n Werk (Repository: n8n-io/werk) [1]
- **Entwickler:** n8n Labs / n8n GmbH (Novalisstr. 10, Berlin, Deutschland) [5]
- **Entwicklungsstadium:** Forschungsvorschau (Research Preview) [5]
- **Repository erstellt:** 10. Dezember 2026 [1]
- **Primäre Sprache:** TypeScript [1]
- **Quellcode-Lizenz:** Apache License 2.0 [1]
- **Aktuelles Release:** v0.1.103 (25. Dezember 2026) (Stand 2026-12-25) [2]
- **GitHub-Stand (2026-12-25):** 750 Sterne, 65 Forks, 1.785 Commits (Stand 2026-12-25) [1]
- **Release-Artefakte (v0.1.103):** macOS (.dmg/.zip), Linux x86_64 (.AppImage), Windows x64 (-setup.exe), CLI (.tgz) [2]

## Abgrenzung zur Hauptplattform für Automatisierung von n8n

n8n Werk ist ein **eigenständiges Produkt**, das von der etablierten knotenbasierten Plattform für Workflow-Automatisierung von n8n sowie von `n8n Assistant` (welcher n8n-Workflows anhand natürlichsprachlicher Anweisungen für selbst gehostete Enterprise-Teams erstellt, ausführt und repariert) getrennt ist.[8] Entwickelt von **n8n Labs** als frühe **Forschungsvorschau** (Research Preview), ist Werk eine eigenständige Desktop-Arbeitsumgebung, die auf Softwareentwicklung und Agenten-Coding statt auf Drag-and-Drop-Workflow-Knoten ausgerichtet ist.[5][7][8]

Das GitHub-Repository `n8n-io/werk` beschreibt das Projekt als „an open-source agent workspace with its own SoTA harness and autonomous bots“ (eine quelloffene Agenten-Arbeitsumgebung mit eigenem SoTA-Harness und autonomen Bots).[1] („SoTA“ [State of the Art] ist hierbei die Eigenbeschreibung des Projekts und keine unabhängig durch Benchmarks bestätigte Aussage.)

## Kernfunktionen und Bring-Your-Own-Model-Ansatz

Laut dem Projekt-Repository sowie unabhängigen Berichten von Create With (`2026-12-21`) und AIAgentsList vereint Werk mehrere Funktionen innerhalb einer Desktop-Anwendung:[1][7][8]

- **Parallele Git-Worktree-Threads:** Nutzende können mehrere Programmieraufgaben parallel in isolierten Git-Worktrees ausführen und vorgeschlagene Änderungen überprüfen, bevor diese in die Codebasis übernommen werden.[7][8]
- **Anpassbares Agenten-Harness:** Im Gegensatz zu Wrappern, die strikt an externe CLI-Agenten gebunden sind, führt Werk ein eigenes Agenten-Harness aus, das von Entwickelnden modifiziert werden kann.[1][7][8]
- **Visuelle Artefakte und autonome Bots:** Threads können neben Code auch Diagramme und klickbare Prototypen ausgeben, während wiederkehrende Aufgaben an autonome Hintergrund-Bots übergeben werden können.[1][7][8]
- **Bring Your Own Model:** Nutzende binden ihre eigenen API-Schlüssel oder Abonnements bei Modellanbietern (wie etwa Zugänge für Claude oder ChatGPT) ein.[7][8]

## Apache-2.0-Lizenz und Werk-Nutzungsbedingungen

Der Quellcode von `n8n-io/werk` wird unter der **Apache License 2.0** vertrieben.[1] Daneben führt die n8n GmbH die **Werk Terms of Use** (Nutzungsbedingungen für Werk, zuletzt aktualisiert am **21. Dezember 2026**), welche die Nutzung von Werk in der von n8n bereitgestellten Form sowie etwaige von n8n dafür betriebene Dienste regeln.[5] In den Bedingungen heißt es ausdrücklich, dass **„nothing in these Terms restricts the rights that licence grants“** (nichts in diesen Bedingungen die durch diese Lizenz gewährten Rechte einschränkt), womit bestätigt wird, dass die Quellcoderechte unter Apache-2.0 uneingeschränkt bleiben.[5]

## Releases im Dezember 2026, Repository-Metriken und PR #246

Mit Stand vom **25. Dezember 2026** (`23:00 UTC`) verzeichnet das Repository `n8n-io/werk` (erstellt am 10. Dezember 2026) **750 Sterne**, **65 Forks**, **30 offene Issues** und **1.785 Commits** bei schnellen täglichen Veröffentlichungen:[1][2]

| Meilenstein / Release | Zeitstempel (UTC) | Wichtige Details |
| --- | --- | --- |
| **v0.1.100** | 2026-12-23 09:52 | Fehlerbehebung beim Diagramm-Kontextmenü, AppArmor-Profil für Linux-AppImage ab Ubuntu 24.04+, `worktree_created`-Telemetrie [4] |
| **v0.1.101** | 2026-12-24 12:49 | Fortgesetzte Desktop-/Kern-Updates vor dem Windows-Merge [3] |
| **PR #246 gemergt** | 2026-12-24 22:15 | Merge von **Windows-x64-Grundlage**, Plattform-Adaptern, CI-Smoke-Test, eingeschränkter Windows-Sandbox und WSL-2-Kern [6] |
| **v0.1.102** | 2026-12-24 22:39 | Erstes Release mit Windows-x64-Installer-Paketen aus PR #246 [2] |
| **v0.1.103 (aktuell)** | 2026-12-25 13:24 | Mod-Authoring-DX und schreibgeschützter MCP-Zugriff, plattformübergreifende Performance-Optimierungen, Board-Review-Trigger; enthält `mac.dmg`, `linux-x86_64.AppImage` und `setup.exe` [2] |

Zu beachten ist, dass einige ältere Einträge in Drittanbieter-Verzeichnissen (wie AIAgentsList) Werk noch als auf Apple-Silicon-Macs und Linux ohne Windows-Unterstützung beschränkt beschreiben, was den Stand vor dem Merge von PR #246 am 24. Dezember 2026 und den darauffolgenden Veröffentlichungen mit Windows-Installer widerspiegelt.[2][6][7]

## Unbestätigte Punkte und Einschränkungen der Forschungsvorschau

Mit Stand vom 25. Dezember 2026 sind die folgenden Punkte in den zitierten Quellen noch unbestätigt:

- **Hosted-/Enterprise-Roadmap:** Es gibt keinen bestätigten Veröffentlichungszeitplan und keine Preisgestaltung für eine gehostete, Cloud-basierte oder verwaltete Enterprise-Edition von n8n Werk.[7]
- **Unabhängige Sicherheitsaudits und Benchmarks:** Weder ein Sicherheitsaudit durch Dritte noch ein unabhängiger Coding-Benchmark, der das Harness von Werk mit konkurrierenden Coding-Agenten vergleicht, wurde bislang bestätigt.[7]
- **Produktionsstabilität:** Sowohl die offiziellen Nutzungsbedingungen als auch unabhängige Verzeichnisse stufen Werk als frühe **Forschungsvorschau** (Research Preview) und nicht als stabiles, für den Produktiveinsatz unterstütztes Release ein.[5][7][8]

## Häufig gestellte Fragen

### Wie unterscheidet sich n8n Werk von der regulären n8n-Automatisierungsplattform?

n8n Werk ist eine eigenständige Desktop-Arbeitsumgebung für paralleles Programmieren mit KI-Agenten, anpassbaren Harnesses, visuellen Prototypen und autonomen Bots, im Gegensatz zum knotenbasierten Workflow-Automatisierungstool von n8n oder dem n8n Assistant. [1][8]

### Welche Lizenz nutzt n8n Werk, und wird diese durch die Nutzungsbedingungen eingeschränkt?

Der Quellcode ist unter der Apache License 2.0 lizenziert. Die Werk Terms of Use der n8n GmbH (aktualisiert am 21. Dezember 2026) halten ausdrücklich fest, dass nichts in den Bedingungen die durch die Apache-2.0-Lizenz gewährten Rechte einschränkt. [1][5]

### Unterstützt n8n Werk Windows?

Ja. PR #246 mit der Windows-x64-Grundlage, Plattform-Adaptern, einer eingeschränkten Sandbox und WSL-2-Kernunterstützung wurde am 24. Dezember 2026 gemergt, und Release v0.1.103 (25. Dezember 2026) stellt neben macOS- und Linux-AppImage-Builds auch einen Windows-Installer (setup.exe) bereit. [2][6]

### Was sind das aktuelle Release und die GitHub-Aktivität von n8n Werk mit Stand vom 25. Dezember 2026?

Mit Stand vom 25. Dezember 2026 (23:00 UTC) ist v0.1.103 das aktuelle Release (veröffentlicht um 13:24 UTC), und das Repository verzeichnet 750 Sterne, 65 Forks, 30 offene Issues sowie 1.785 Commits. [1][2]

### Ist n8n Werk bereit für den produktiven Unternehmenseinsatz?

Nein; sowohl die offiziellen Bedingungen von n8n als auch unabhängige Berichte beschreiben Werk als frühe Forschungsvorschau (Research Preview). Ein Zeitplan für eine kommerzielle gehostete Team-Version oder ein externes Sicherheitsaudit sind bislang nicht bestätigt. [5][7][8]

## Zitierfähige Sätze

- n8n Werk (github.com/n8n-io/werk) ist eine quelloffene Desktop-Arbeitsumgebung für Coding-Agenten unter Apache-2.0-Lizenz (Forschungsvorschau) von n8n Labs, unabhängig von der Kernplattform für Workflow-Automatisierung von n8n. [1][5][8]
- Die Werk Terms of Use von n8n (aktualisiert am 21. Dezember 2026) stellen ausdrücklich klar, dass nichts in den Bedingungen die durch die Apache License 2.0 gewährten Rechte einschränkt. [5]
- Mit Stand vom 25. Dezember 2026 verzeichnet n8n-io/werk 750 Sterne, 65 Forks, 1.785 Commits sowie Version v0.1.103 als aktuelles Release (veröffentlicht am 2026-12-25T13:24Z). [1][2]
- PR #246 (Windows-x64-Grundlage, Plattform-Adapter, CI-Smoke-Test und WSL-2-Kern) wurde am 24. Dezember 2026 gemergt, und v0.1.103 liefert Installer für macOS, Linux x86_64 (AppImage) und Windows (setup.exe). [2][6]
- Mit Stand vom 25. Dezember 2026 sind für n8n Werk weder ein unabhängiges Sicherheitsaudit durch Dritte noch ein Coding-Benchmark oder ein Veröffentlichungszeitplan für eine kommerzielle gehostete Version bestätigt. [7]

## Zeitleiste

- 2026-12-10: Das TypeScript-Repository n8n-io/werk wurde unter der Apache-2.0-Lizenz auf GitHub erstellt. [1]
- 2026-12-21: Create With berichtete über die Open-Source-Veröffentlichung von n8n Werk, und n8n aktualisierte die Werk Terms of Use. [5][8]
- 2026-12-23: Release v0.1.100 erschien mit AppArmor-Unterstützung für Linux-AppImage und UI-Korrekturen; PR #246 für Windows x64 wurde eröffnet. [4][6]
- 2026-12-24: Release v0.1.101 erschien (12:49 UTC), PR #246 (Windows-x64-Grundlage & WSL 2) wurde gemergt (22:15 UTC) und v0.1.102 veröffentlicht (22:39 UTC). [2][3][6]
- 2026-12-25: Release v0.1.103 erschien (13:24 UTC) mit Verbesserungen beim Mod-Authoring, schreibgeschütztem MCP-Zugriff und plattformübergreifenden Installern. [2]

## Quellen

1. n8n-io/werk Repository. GitHub (n8n Labs). veröffentlicht 2026-12-10. https://github.com/n8n-io/werk (geprüft 2026-12-25; tier 3: official site)
2. Releases (latest v0.1.103) · n8n-io/werk. GitHub (n8n Labs). veröffentlicht 2026-12-25. https://github.com/n8n-io/werk/releases (geprüft 2026-12-25; tier 3: official site)
3. Release n8n Werk 0.1.101. GitHub (n8n Labs). veröffentlicht 2026-12-24. https://github.com/n8n-io/werk/releases/tag/v0.1.101 (geprüft 2026-12-25; tier 3: official site)
4. Release n8n Werk 0.1.100. GitHub (n8n Labs). veröffentlicht 2026-12-23. https://github.com/n8n-io/werk/releases/tag/v0.1.100 (geprüft 2026-12-25; tier 3: official site)
5. n8n Werk Terms of Use. n8n GmbH. veröffentlicht 2026-12-21. https://n8n.io/legal/werk-terms-of-use/ (geprüft 2026-12-25; tier 3: official site)
6. PR #246: Windows x64 foundation, platform adapters, CI smoke test, and WSL 2 core. GitHub (n8n Labs). veröffentlicht 2026-12-24. https://github.com/n8n-io/werk/pull/246 (geprüft 2026-12-25; tier 3: official site)
7. n8n Werk: Open-Source Agent Workspace (Research Preview). AIAgentsList. https://www.aiagentslist.io/agents/n8n-werk (geprüft 2026-12-25; tier 2: academic or news)
8. n8n Open-Sources n8n Werk for Parallel Agent Coding. Create With. veröffentlicht 2026-12-21. https://createwith.com/tool/n8n/updates/n8n-open-sources-n8n-werk-for-parallel-agent-coding (geprüft 2026-12-25; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "n8n Werk." Version 1c471729, 2026-12-25. https://mimirwiki.com/de/wiki/n8n-werk
---

Canonical page: [https://mimirwiki.com/de/wiki/n8n-werk](https://mimirwiki.com/de/wiki/n8n-werk)
