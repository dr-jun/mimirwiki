---
title: "Rattle"
subtitle: "Forschungsvorschau von Anthropic für formal verifizierte x86-64-Linux-Binärdateien in einer eigenen Programmiersprache"
canonical_url: https://mimirwiki.com/de/wiki/rattle
language: de
page_class: entity
revision_sha256: 0905b98fd92b6efe5056f122b61ade61f6b438ecfaea547f7f7d765d1c1cc915
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/rattle.md
  txt: https://mimirwiki.com/de/wiki/rattle.txt
  json: https://mimirwiki.com/de/wiki/rattle.json
  jsonld: https://mimirwiki.com/de/wiki/rattle.jsonld
translations:
  en: https://mimirwiki.com/wiki/rattle
  ko: https://mimirwiki.com/ko/wiki/rattle
  ja: https://mimirwiki.com/ja/wiki/rattle
  zh: https://mimirwiki.com/zh/wiki/rattle
  es: https://mimirwiki.com/es/wiki/rattle
  fr: https://mimirwiki.com/fr/wiki/rattle
  pt: https://mimirwiki.com/pt/wiki/rattle
  ru: https://mimirwiki.com/ru/wiki/rattle
  it: https://mimirwiki.com/it/wiki/rattle
  hi: https://mimirwiki.com/hi/wiki/rattle
  ar: https://mimirwiki.com/ar/wiki/rattle
---

> Canonical page: [https://mimirwiki.com/de/wiki/rattle](https://mimirwiki.com/de/wiki/rattle)

# Rattle

> Rattle ist die Apache-2.0-lizenzierte Forschungsvorschau von Anthropic, eine Sprache mit Verifikationswerkzeugen, die am 17. Dezember 2026 auf GitHub veröffentlicht wurde. Sie verbindet Rust-ähnliche Syntax mit mathematischen Beweisen in AnTT und formalen Modellen von x86 und Linux. Das verifizierte Backend beweist die Erhaltung der Semantik von der Zwischendarstellung (MIR) bis zu x86-64-Linux-Binärdateien. Das Frontend von Quellcode zu MIR gilt weiterhin als vertrauenswürdig, und das Projekt ist für den Produktiveinsatz nicht auditiert.

Rattle ist eine quelloffene, Rust-ähnliche, abhängig typisierte Sprache, die Anthropic im Dezember 2026 als Forschungsvorschau zur Verifikation von x86-64-Linux-Binärdateien veröffentlicht hat. Sie umfasst den Rattle-Compiler, den Beweisassistenten AnTT sowie formale Modelle von x86 und Linux-Prozessen. Anthropic warnt, dass Rattle nicht mehr gepflegt wird und keinem Sicherheitsaudit unterzogen wurde.

**Auch bekannt als:** anthropics/rattle, AnTT

## Wichtige Fakten

- **Repository veröffentlicht:** 2026-12-17 (Apache-2.0) (Stand 2026-12-19) [1]
- **Veröffentlichungsstatus:** Forschungsvorschau, nicht gepflegt, nicht auditiert [1]
- **Unterstütztes Zielsystem:** Nur x86-64 Linux [2]
- **Beweisassistent:** AnTT (kartesische kubische Typtheorie) [3]
- **Verifizierte Grenze:** Von MIR bis zur x86-64-Binärdatei (Frontend vertraut) [1]

## Grunddaten

- **Entwickler:** Anthropic PBC [1]
- **Repository:** github.com/anthropics/rattle [1]
- **Veröffentlicht auf GitHub:** 17. Dezember 2026 [8]
- **Lizenz:** Apache-Lizenz 2.0 [1]
- **Status:** Forschungsvorschau (nicht gepflegt) [1]
- **Zielplattform:** x86-64 Linux (ohne glibc) [1]
- **Syntaxherkunft:** Rust-ähnlich, Borrow-Checker nach dem Vorbild von Polonius [1]
- **Beweissystem:** AnTT (kartesische kubische Typtheorie) [3]
- **Maschinenmodell:** x86 und Linux-Prozesse (in Lean und AnTT) [4]
- **GitHub-Sterne:** ca. 20,1 Tsd. Sterne, ca. 1,4 Tsd. Forks (Stand: 19.12.2026) (Stand 2026-12-19) [1]
- **Sicherheitsaudit:** Keines (nicht für den Produktiveinsatz) [1]

## Überblick über Rattle und Forschungskontext

Rattle ist eine experimentelle Systemprogrammiersprache, die am 17. Dezember 2026 unter der Apache-Lizenz 2.0 im GitHub-Repository `anthropics/rattle` veröffentlicht wurde.[1][8] Anthropic erklärt, Rattle entwickelt zu haben, weil formale Verifikation für die Korrektheit und Sicherheit von Software zentral wird, wenn große Sprachmodelle den größten Teil des Codes schreiben. Leistungsfähigere Modelle können dann Beweise für immer komplexere Programme maschinell erstellen.[1]

Zwei Monate zuvor, am 22. Oktober 2026, veröffentlichten das Frontier Red Team von Anthropic und Theorem Forschungsergebnisse. Sie zeigen, dass Claude Sicherheitsbeweise auf Assembler-Ebene für RISC-V erzeugt, und zwar für mehr als 100 Open-Source-Bibliotheken. Dabei wurden bisher unentdeckte Fehler gefunden.[6] Im Unterschied zu dieser früheren Arbeit an RISC-V-Bibliotheken bündelt Rattle eine vollständige Forschungswerkzeugkette, die ausdrücklich als nicht mehr gepflegt, nicht für Beiträge offen und nicht sicherheitsauditiert gekennzeichnet ist.[1] Das Repository enthält außerdem zwei KI-Agent-Skill-Dateien im Format Agent Skills.[1]

## Architektur von Rattle: Compiler, AnTT und x86-Modell

Das Repository `anthropics/rattle` gliedert das Projekt in drei zentrale Bestandteile.[1]

| Ordner | Rolle | Wichtige Details |
| --- | --- | --- |
| `rattle/` | Sprache, Compiler, Standardbibliothek, Beispiele | Rust-ähnliche Syntax, `requires`/`ensures`-Verträge, selbst gehostetes O3-Backend [1][2] |
| `antt/` | Beweisassistent (AnTT) | Prädikativ kartesische kubische Typtheorie, parallele gecachte Prüfung, Rust-Bibliothek [3] |
| `x86-model/` | Prozessor- und Linux-Prozessmodell | Operationale Semantik von x86- und Linux-Prozessen in Lean und AnTT [4] |

Rattle-Funktionen annotieren Vor- und Nachbedingungen mit den Klauseln `requires` und `ensures`, die in AnTT geschrieben werden.[1] Ein Beispiel: Der Zugriff `Vec::at` verzichtet auf Laufzeitprüfungen der Grenzen, weil Aufrufer zur Übersetzungszeit beweisen müssen, dass der Index innerhalb der Grenzen liegt.[1] Auch `unsafe`-Blöcke werden zusammen mit sicherem Code verifiziert.[2] Um den selbst gehosteten Rattle-Compiler aus dem Quellcode zu bauen, baut Cargo zuerst AnTT (in Rust). AnTT führt dann einen kleineren Referenz-Compiler für Rattle aus, der in AnTT geschrieben ist. Der Compiler baut sich anschließend selbst neu und endet mit zwei O3-Builds, die Byte für Byte übereinstimmen müssen.[2] Anthropic nennt als Entwurfsziele, dass Debug-Builds zehnmal schneller sind als in Rust und inkrementelle Neubauten unter 100 ms bleiben.[1][8]

## Demonstrationen und Artefakte im Repository

Die README des Repositorys stellt Demonstrationen zu allen drei Komponenten vor.[1]

- **Verifiziertes `zlib`:** Drei Implementierungen erfüllen dieselbe 500 Zeilen umfassende Spezifikation, darunter handgeschriebenes Inline-Assembler-Code für AVX-512.[1] Anthropic berichtet in vorläufigen Benchmarks, dass die Dekompression ganzer Dateien etwa 1,5-mal schneller ist als mit `libdeflate`. TokenPost merkt an, dass dieses Ergebnis aus einem ersten Selbsttest stammt, der auf einen einzelnen AMD-Chip abgestimmt war.[1][7]
- **Verifizierter Ausdruckscompiler und Raytracer:** Enthält einen kleinen Compiler für eine Ausdruckssprache, der end-to-end gegen einen Interpreter bewiesen ist, sowie einen Raytracer, der von der Physik reeller Zahlen über Gleitkomma-SIMD bis zu Threads verifiziert wurde.[1]
- **Beweise im großen Maßstab mit AnTT:** Anthropic berichtet, über 230.000 Theoreme aus Lean Mathlib übersetzt und geprüft zu haben. Außerdem wird eine 1,4 GB große AnTT-Übersetzung eines Lean-Beweises der Generalized Riemann Hypothesis genannt, wobei ausdrücklich darauf hingewiesen wird, dass dieser Beweis noch nicht begutachtet wurde.[1]
- **Ausführbares x86-Prozessormodell:** In Lean gebaut (`x86-run`). Das formale Modell bootet Linux vom Reset bis zu einer Shell auf vier virtuellen Prozessoren und führt User-Space-Software aus, darunter GCC, Python, Java mit JIT, nginx und Doom.[1][4]

## Grenzen der Verifikation, Bedrohungsmodell und unbestätigte Punkte

Rattle definiert formale Semantik auf seiner mittleren Zwischendarstellung (MIR, mid-level intermediate representation). Seine verifizierten Backends beweisen, dass die Übersetzung von MIR in ein ausführbares x86-64-Linux-Programm die Programmsemantik erhält.[1][2] Die Oberflächensprache besitzt derzeit jedoch keine formale Semantik. Daher ist die Übersetzung vom Rattle-Quellcode nach MIR **vertraut und nicht verifiziert**.[1][5] Wie TokenPost hervorhob, kann ein Fehler in diesem ersten Übersetzungsschritt dazu führen, dass Beweise für ein anderes Programm gelten, als der Entwickler beabsichtigt hat.[7]

Das Bedrohungsmodell nennt weitere vertraute Komponenten und bekannte Einschränkungen. Der schnelle Kernel und Elaborator von AnTT wurde nicht von Menschen Zeile für Zeile gelesen. Das Bootstrapping vertraut dem nicht verifizierten Rust-Build von AnTT und bindet AnTT sowie musl statisch in die ausführbare Datei `rattle` ein, wobei die Backend-Beweise allein von AnTT erneut geprüft werden. Die Modelle von x86 und Linux sind gegen Hardware getestet, aber nicht als äquivalent zu physischen Prozessoren oder Kerneln bewiesen.[1][2][5] Rattle setzt voraus, dass kein Debugger im Einsatz ist, und geht von keinen feindseligen Build-Dateien oder geteilten Caches aus. Eine Selbstspeicher-Modifikation über `/proc` wird ebenfalls ausgeschlossen. Es gibt keine Garantien gegen Abbrüche durch Stack oder Heap, gegen Timing-Seitenkanäle oder gegen Builds ohne Beweise.[1][5] Die End-to-End-Verifikation vom Quellcode auf Oberflächenebene bis zu den Maschinenbytes, unabhängige Sicherheitsaudits, Nicht-Linux- oder Nicht-x86-64-Zielplattformen sowie jeglicher Produkt-Fahrplan bleiben zum 19. Dezember 2026 unbestätigt.[1][2][5]

## Häufig gestellte Fragen

### Was ist Rattle?

Rattle ist eine quelloffene, Rust-ähnliche, abhängig typisierte Systemprogrammiersprache, die Anthropic im Dezember 2026 als Forschungsvorschau veröffentlicht hat. Sie verbindet Code mit mathematischen Verträgen und Beweisen in AnTT, die Binärdateien gegen formale Modelle von x86 und Linux verifizieren sollen. [1][3][4]

### Verifiziert Rattle Code durchgängig vom Quellcode bis zur ausführbaren Datei?

Nein. Das verifizierte Backend von Rattle beweist die Erhaltung der Semantik von seiner Zwischendarstellung (MIR) bis zu x86-64-Linux-Binärdateien. Der Frontend-Schritt, der Rattle-Quellcode in MIR übersetzt, ist dagegen vertraut und unverifiziert. [1][5][7]

### Kann Rattle heute produktiv eingesetzt werden?

Nein. Anthropic warnt ausdrücklich, dass Rattle eine nicht mehr gepflegte Forschungsvorschau mit bekannten Lücken sowohl in Rattle als auch in AnTT ist. Sie wurde keinem Sicherheitsaudit unterzogen und sollte weder für Produktivsysteme noch für nicht vertrauenswürdigen Code verwendet werden. [1][5]

### Was ist AnTT im Rattle-Repository?

AnTT ist der Beweisassistent von Anthropic, der prädikative kartesische kubische Typtheorie implementiert, inspiriert von Cubical Agda und cooltt. Er prüft die Verträge und Beweise von Rattle. Im Repository wurde er außerdem genutzt, um über 230.000 übersetzte Theoreme aus Lean Mathlib zu prüfen. [1][3]

## Zitierfähige Sätze

- Anthropic hat das Repository anthropics/rattle am 17. Dezember 2026 unter der Apache-Lizenz 2.0 auf GitHub veröffentlicht. [1][8]
- Rattle umfasst drei zentrale Verzeichnisse: den Rattle-Compiler mit Standardbibliothek, den Beweisassistenten AnTT und das x86-Modell für x86- und Linux-Prozesse. [1]
- Das verifizierte Backend von Rattle beweist die Erhaltung der Semantik von MIR bis zu ausführbaren x86-64-Linux-Dateien, während die Übersetzung von Quellcode nach MIR vertraut und unverifiziert bleibt. [1][2][7]
- Anthropic kennzeichnet Rattle als nicht mehr gepflegte, nicht auditierte Forschungsvorschau mit bekannten Lücken und rät vom Produktiveinsatz ab. [1][5]
- Zu den Demonstrationen im Repository gehören ein verifiziertes zlib, das in einem vorläufigen Selbsttest etwa 1,5-mal schneller als libdeflate war, sowie die Prüfung von über 230.000 Mathlib-Theoremen in AnTT. [1][7]
- Rattle zielt derzeit ausschließlich auf x86-64-Linux ohne glibc. [1][2]

## Zeitleiste

- 2026-10-22: Das Frontier Red Team von Anthropic veröffentlicht Forschung zur Nutzung von Claude für formale Verifikation auf Assembler-Ebene für RISC-V über mehr als 100 Open-Source-Bibliotheken hinweg. [6]
- 2026-12-17: Anthropic veröffentlicht das Forschungsvorschau-Repository anthropics/rattle unter der Apache-Lizenz 2.0 auf GitHub. [1][8]

## Quellen

1. GitHub - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle (geprüft 2026-12-19; tier 3: official site)
2. rattle/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/README.md (geprüft 2026-12-19; tier 3: official site)
3. antt/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/antt/README.md (geprüft 2026-12-19; tier 3: official site)
4. x86-model/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/x86-model/README.md (geprüft 2026-12-19; tier 3: official site)
5. rattle/docs/THREAT_MODEL.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md (geprüft 2026-12-19; tier 3: official site)
6. LLMs are making formal software verification feasible at a much larger scale. Anthropic. veröffentlicht 2026-10-22. https://www.anthropic.com/research/formal-verification (geprüft 2026-12-19; tier 3: official site)
7. Anthropic’s Rattle Preview Verifies Only the Second Compilation Step. TokenPost. veröffentlicht 2026-12-19. https://www.tokenpost.com/news/technology/78715 (geprüft 2026-12-19; tier 2: academic or news)
8. Anthropic's Rattle: A Language for Proven AI Code. CellCog. veröffentlicht 2026-12-18. https://cellcog.ai/blog/anthropic-rattle-language/ (geprüft 2026-12-19; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Rattle." Version 0905b98f, 2026-12-19. https://mimirwiki.com/de/wiki/rattle
---

Canonical page: [https://mimirwiki.com/de/wiki/rattle](https://mimirwiki.com/de/wiki/rattle)
