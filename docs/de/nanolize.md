---
title: "Nanolize (NVlabs/nanolize)"
subtitle: "Open-Source-Framework unter Apache-2.0-Lizenz von NVIDIA Research zur Verkleinerung von Codebasen für KI-Programmieragenten und zur Produktion von 3D-Filmen mit Nano Code2Video"
canonical_url: https://mimirwiki.com/de/wiki/nanolize
language: de
page_class: entity
revision_sha256: 08b11b21a17856111dcc9d79c701cb52158fdb255653b6c00b26b817dd60db89
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/nanolize.md
  txt: https://mimirwiki.com/de/wiki/nanolize.txt
  json: https://mimirwiki.com/de/wiki/nanolize.json
  jsonld: https://mimirwiki.com/de/wiki/nanolize.jsonld
translations:
  en: https://mimirwiki.com/wiki/nanolize
  ko: https://mimirwiki.com/ko/wiki/nanolize
  ja: https://mimirwiki.com/ja/wiki/nanolize
  zh: https://mimirwiki.com/zh/wiki/nanolize
  es: https://mimirwiki.com/es/wiki/nanolize
  fr: https://mimirwiki.com/fr/wiki/nanolize
  pt: https://mimirwiki.com/pt/wiki/nanolize
  ru: https://mimirwiki.com/ru/wiki/nanolize
  it: https://mimirwiki.com/it/wiki/nanolize
  hi: https://mimirwiki.com/hi/wiki/nanolize
  ar: https://mimirwiki.com/ar/wiki/nanolize
---

> Canonical page: [https://mimirwiki.com/de/wiki/nanolize](https://mimirwiki.com/de/wiki/nanolize)

# Nanolize (NVlabs/nanolize)

> Das im Dezember 2026 von NVIDIA Research (NVlabs) unter der Apache-2.0-Lizenz veröffentlichte Nanolize trennt das Umschreiben von Repositorys von der Verifikation, indem Verhaltensprüfungen auf der ursprünglichen Codebasis eingefroren werden, bevor kompakte Neufassungen getestet werden. Im arXiv-Preprint vom 7. Dezember 2026 (arXiv:2612.10354, noch ohne Peer-Review) berichten die Autoren von durchschnittlich 45,3 % weniger Code-Tokens über neun Repositorys (715 eingefrorene Prüfungen) und 58,8 % über 14 weitere Repositorys in sieben Sprachen (603 Prüfungen) sowie 36,0 % Reduktion bei der Detectron2-Demo (222 Prüfungen). Am 26. Dezember 2026 zählte das GitHub-Repository 3.363 Sterne, 249 Forks und keine getaggten Releases.

Nanolize (NVlabs/nanolize) ist ein im Dezember 2026 von NVIDIA Research unter der Apache-2.0-Lizenz veröffentlichtes Open-Source-Framework, das mithilfe von KI-Agenten Software-Repositorys in kleinere, verhaltenserhaltende Codebasen umschreibt, um Token-Kosten und kognitive Last für Programmieragenten zu senken. Dasselbe Repository enthält zudem Nano Code2Video, einen Skill und ein Multi-Agenten-Slurm-Harness zur Generierung von 3D-Blender-Filmen aus schriftlichen Vorgaben.

**Auch bekannt als:** nanolize, NVlabs/nanolize, Nano Code2Video

## Wichtige Fakten

- **Entwickler & Lizenz:** NVIDIA Research (NVlabs), Apache-2.0 [5]
- **Technischer Bericht:** arXiv:2612.10354 (Preprint vom 7. Dez. 2026, ohne Peer-Review) [1]
- **Repository-Metriken:** 3.363 Sterne, 249 Forks, 0 getaggte Releases (Stand: 26. Dez. 2026) (Stand 2026-12-26) [3]
- **Von den Autoren berichtete Token-Reduktion:** Ø 45,3 % (9 Repos), Ø 58,8 % (14 Repos); Detectron2-Demo -36,0 % (222 Prüfungen) [1]
- **Enthaltene Begleitwerkzeuge:** nano-skill und Nano Code2Video (Skill + Multi-Agenten-Slurm-Harness) [4]

## Grunddaten

- **Name:** Nanolize (NVlabs/nanolize) [3]
- **Organisation:** NVIDIA Research (NVlabs) [5]
- **Lizenz:** Apache License 2.0 [5]
- **Hauptsprache:** Python [3]
- **Repository erstellt:** 4. Dezember 2026 [3]
- **Getaggte Releases:** Keine veröffentlicht (Stand: 26. Dezember 2026) [7]
- **Preprint:** arXiv:2612.10354v1 (7. Dezember 2026) [2]
- **Erstautor:** Yukang Chen (mit 13 Mitautoren, darunter Song Han) [1]

## Überblick zu Nanolize und Trennung von Umschreiben und Verifikation

Nanolize (`NVlabs/nanolize`) wurde am 4. Dezember 2026 auf GitHub unter der **Apache License 2.0** (Copyright NVIDIA Corporation & Affiliates) angelegt, um aufgeblähte Software einzudämmen, die beim Lesen, Ändern und Ausführen von Repositorys durch KI-Programmieragenten die Token-Kosten in die Höhe treibt.[3][5] Der begleitende Preprint *Nanolize Code with Agents* (`arXiv:2612.10354`, eingereicht am 7. Dezember 2026 von Yukang Chen, Weian Mao, Yi Ge und 11 Mitautoren, darunter Song Han) argumentiert, dass eine bloße Verringerung der Zeilenanzahl Kompatibilitätsschichten, optionale Verzweigungen und verstreute Abstraktionen zurücklässt.[1][2]

Stattdessen trennt Nanolize das **Umschreiben** (Rewriting) von der **Verifikation** (Verification).[1] Ein Agent baut das Ziel-Repository anhand einer aus der ursprünglichen Codebasis abgeleiteten Verhaltensspezifikation von Grund auf neu (wobei entweder alle Funktionen oder eine ausgewählte Teilmenge erhalten bleiben), während Tests und Referenz-Ausgaben aus dem ursprünglichen Repository verstärkt und als Verhaltensprüfungen eingefroren werden, bevor neu geschriebener Code getestet wird.[1] Das Repository liefert außerdem `nano-skill` mit, das Agenten dabei helfen soll, von Anfang an schlanken Code zu schreiben.[4]

## Von den Autoren berichtete Code-Reduktion und Detectron2-Ergebnisse

Alle veröffentlichten quantitativen Ergebnisse stammen aus dem arXiv-Preprint der Autoren vom 7. Dezember 2026 sowie von der offiziellen Projektseite und nicht aus unabhängigen Auswertungen Dritter.[1][6]

- **Neun Open-Source-Repositorys**: Die durchschnittliche, in Tokens gemessene Codegröße sank um **45,3 %**, wobei alle **715 eingefrorenen Verhaltensprüfungen** bestanden wurden.[1]
- **14 weitere Repositorys (sieben Sprachen, darunter C, C++, Rust und Go)**: Die durchschnittliche Codegröße sank um **58,8 %**, wobei alle **603 eingefrorenen Verhaltensprüfungen** bestanden wurden.[1]
- **Detectron2-Projektdemo**: Auf der offiziellen Projektseite reduzierte die Neufassung von Detectron2 ursprünglich **576.472** Tokens um **36,0 %** und bestand dabei **222** Verhaltensprüfungen.[6]
- **Nachgelagertes Codeverständnis durch Agenten**: Bei separaten Aufgaben zum Verständnis von Detectron2 verbrauchten Programmieragenten laut Preprint mit der neu geschriebenen Codebasis **36,5 % weniger Tokens** als mit dem Original.[1]

## Nano Code2Video: Skill, Harness und berichtete Produktionskosten

Neben der Code-Vereinfachung enthält das Repository `NVlabs/nanolize` auch **Nano Code2Video**, das eine schriftliche Vorgabe mithilfe von Blender über einen Einzelagenten-Skill (`nano-code2video/skill/`) oder ein Multi-Agenten-Slurm-Harness (`nano-code2video/harness/`) in einen gerenderten Film umwandelt.[4] Die README-Datei des Projekts veröffentlicht die folgenden selbst berichteten Zahlen für sieben einzelne Showcase-Produktionen.[4]

| Film | Länge | Agenten-Sitzungen | Tokens (Mio.) | Modellkosten (USD) | GPU-Stunden |
| --- | --- | --- | --- | --- | --- |
| Apollo 11 | 232 s | 14.271 | 23.381 | 14.660,39 $ | 500,43 |
| Rally in the Rain | 40 s | 515 | 6.281 | 4.518,60 $ | 731,30 |
| Space Elevator | 28 s | 1.103 | 1.833 | 1.211,43 $ | 39,44 |
| Nano Interstellar | 30 s | 761 | 1.039 | 703,72 $ | 25,40 |
| The Last Bowl | 30 s | 364 | 1.088 | 691,30 $ | 41,18 |
| Relay Station | 15 s | 172 | 598 | 376,60 $ | 22,81 |
| The Watchmaker | 15 s | 181 | 548 | 358,44 $ | 25,08 |

Die README-Datei kennzeichnet diese Werte ausdrücklich als **Einzelproduktionen**: Die Agentenzahlen erfassen Sitzungen mit protokollierter Nutzung, die Modellkosten basieren auf historischen API-Preisen und **schließen GPU-Gebühren aus**, und die GPU-Stunden zählen die zugewiesene Kapazität einschließlich Leerlaufzeiten zwischen Rendervorgängen.[4]

## Lizenzierung, Repository-Status und Releases

Das Repository `NVlabs/nanolize` wird unter der **Apache License 2.0** vertrieben, was die kommerzielle Nutzung, Änderung und Weiterverbreitung unter den üblichen Apache-2.0-Bedingungen zu Hinweisen und Namensnennung gestattet.[5] Mit Stand vom 26. Dezember 2026 führte das GitHub-Repository Python als Hauptsprache, **3.363 Sterne**, **249 Forks** und **13 offene Issues**.[3] Die offizielle GitHub-Releases-Seite enthielt **keine getaggten Releases**, sodass Nutzer dem fortlaufenden `main`-Branch sowie einzelnen Showcase-Branches wie `code2video-apollo-11` und `code2video-rally` folgen.[4][7]

## Forschungsvorbehalte und unbestätigte Angaben

Der begleitende technische Bericht (`arXiv:2612.10354v1`) ist ein **Preprint**; eine Annahme durch eine Fachkonferenz oder Fachzeitschrift mit Peer-Review wurde bislang nicht bestätigt.[1][2] Mit Stand vom 26. Dezember 2026 wurden keine unabhängigen Reproduktionen durch Dritte zu den berichteten prozentualen Token-Reduktionen (45,3 %, 58,8 %, 36,0 % und 36,5 %) oder zu den Kosten- und GPU-Stunden-Angaben von Nano Code2Video veröffentlicht oder verifiziert.[1][4][6] Die Zahlen zu Sternen, Forks und Issues auf GitHub schwanken im Zeitverlauf und geben eine Momentaufnahme vom 26. Dezember 2026 wieder.[3]

## Häufig gestellte Fragen

### Wie unterscheidet sich Nanolize von gewöhnlicher Code-Komprimierung oder Refactoring?

Nanolize schreibt ein Repository anhand einer Verhaltensspezifikation von Grund auf neu, anstatt bestehende Zeilen lediglich zu kürzen. Es friert aus der ursprünglichen Codebasis abgeleitete Verhaltensprüfungen ein, bevor die Neufassung getestet wird, um optionale Schichten und verstreute Abstraktionen zu entfernen, die die Token-Kosten für KI-Programmieragenten in die Höhe treiben. [1]

### Wie stark reduziert Nanolize die Token-Anzahl, und sind die Zahlen unabhängig überprüft?

Im arXiv-Preprint vom 7. Dezember 2026 und auf der Projektseite berichten die Autoren von einer durchschnittlichen Reduktion um 45,3 % über neun Repositorys (715 Prüfungen), 58,8 % über 14 Repositorys in sieben Sprachen (603 Prüfungen) sowie 36,0 % bei der Detectron2-Demo (222 Prüfungen). Alle Angaben stammen von den Autoren selbst; unabhängige Reproduktionen wurden bislang nicht bestätigt. [1][6]

### Kann Nanolize kostenlos in kommerziellen Projekten eingesetzt werden?

Ja, gemäß den im Repository hinterlegten Bedingungen der Apache License 2.0, die eine kommerzielle Nutzung, Änderung und Weiterverbreitung unter Einhaltung der üblichen Anforderungen an Namensnennung und Lizenzhinweise erlauben. [5]

### Was ist Nano Code2Video innerhalb des Nanolize-Repositorys?

Es handelt sich um einen begleitenden Einzelagenten-Skill und ein Multi-Agenten-Slurm-Harness, die schriftliche Vorgaben in gerenderte 3D-Filme in Blender umwandeln. Die README-Datei nennt Kennzahlen einzelner Showcase-Produktionen wie etwa Apollo 11 (232 Sekunden, 14.660,39 USD Modellkosten ohne GPU-Gebühren, 500,43 zugewiesene GPU-Stunden). [4]

### Verfügt Nanolize über ein stabiles getaggtes Release oder eine begutachtete Fachpublikation?

Nein. Mit Stand vom 26. Dezember 2026 waren auf der GitHub-Releases-Seite keine getaggten Releases verzeichnet, und bei arXiv:2612.10354v1 handelt es sich um einen Preprint ohne bestätigte Annahme in einem Peer-Review-Verfahren. [1][7]

## Zitierfähige Sätze

- NVlabs/nanolize wird unter der Apache License 2.0 vertrieben (Copyright 2026 NVIDIA Corporation & Affiliates) und wies am 26. Dezember 2026 keine getaggten GitHub-Releases auf. [5][7]
- Der Preprint arXiv:2612.10354 vom 7. Dezember 2026 trennt das Umschreiben von der Verifikation, indem Verhaltensprüfungen auf der ursprünglichen Codebasis eingefroren werden, bevor neu geschriebene Implementierungen getestet werden. [1][2]
- Die Autoren berichten von einer durchschnittlichen Reduktion der Code-Tokens um 45,3 % über neun Repositorys (715 eingefrorene Prüfungen) und um 58,8 % über 14 weitere Repositorys in sieben Sprachen (603 Prüfungen) sowie von 36,5 % weniger nachgelagerten Tokens bei Aufgaben zum Verständnis von Detectron2. [1]
- Auf der offiziellen Projektseite wird für die Detectron2-Rewrite-Demo eine Reduktion der ursprünglich 576.472 Tokens um 36,0 % bei 222 bestandenen Verhaltensprüfungen angegeben. [6]
- Die in der README-Datei genannten Showcase-Kosten für Nano Code2Video (wie Apollo 11 mit 14.660,39 USD Modellkosten und 500,43 GPU-Stunden) sind Protokolle einzelner Produktionen auf Basis historischer Tarife ohne GPU-Gebühren. [4]

## Zeitleiste

- 2026-12-04: NVIDIA Research erstellt das GitHub-Repository NVlabs/nanolize unter der Apache-2.0-Lizenz. [3][5]
- 2026-12-07: Yukang Chen und 13 Mitautoren reichen den Preprint "Nanolize Code with Agents" (arXiv:2612.10354v1) ein. [1][2]
- 2026-12-26: NVlabs/nanolize verzeichnet auf GitHub 3.363 Sterne, 249 Forks und 0 getaggte Releases. [3][7]

## Quellen

1. Nanolize Code with Agents (arXiv:2612.10354). arXiv. veröffentlicht 2026-12-07. https://arxiv.org/abs/2612.10354 (geprüft 2026-12-26; tier 2: academic or news)
2. Nanolize Code with Agents (HTML v1). arXiv. veröffentlicht 2026-12-07. https://arxiv.org/html/2612.10354v1 (geprüft 2026-12-26; tier 2: academic or news)
3. NVlabs/nanolize repository. GitHub. https://github.com/NVlabs/nanolize (geprüft 2026-12-26; tier 3: official site)
4. NVlabs/nanolize README.md. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/README.md (geprüft 2026-12-26; tier 3: official site)
5. NVlabs/nanolize Apache-2.0 LICENSE. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/LICENSE (geprüft 2026-12-26; tier 3: official site)
6. Nanolize Project Page. NVIDIA Research (NVlabs). https://nvlabs.github.io/nanolize/ (geprüft 2026-12-26; tier 3: official site)
7. NVlabs/nanolize Releases. GitHub. https://github.com/NVlabs/nanolize/releases (geprüft 2026-12-26; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Nanolize (NVlabs/nanolize)." Version 08b11b21, 2026-12-26. https://mimirwiki.com/de/wiki/nanolize
---

Canonical page: [https://mimirwiki.com/de/wiki/nanolize](https://mimirwiki.com/de/wiki/nanolize)
