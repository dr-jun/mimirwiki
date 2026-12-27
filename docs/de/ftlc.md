---
title: "FTLC (Faster Than Light Compiler)"
subtitle: "Einzelprozess-Compiler für C23 und C++23, veröffentlicht von Rysana, Inc. im Dezember 2026"
canonical_url: https://mimirwiki.com/de/wiki/ftlc
language: de
page_class: entity
revision_sha256: 8ab9dd973209714eb7b93b12c19485b1557eaf51f3c5630110e45b7bdb719e5a
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/de/wiki/ftlc.md
  txt: https://mimirwiki.com/de/wiki/ftlc.txt
  json: https://mimirwiki.com/de/wiki/ftlc.json
  jsonld: https://mimirwiki.com/de/wiki/ftlc.jsonld
translations:
  en: https://mimirwiki.com/wiki/ftlc
  ko: https://mimirwiki.com/ko/wiki/ftlc
  ja: https://mimirwiki.com/ja/wiki/ftlc
  zh: https://mimirwiki.com/zh/wiki/ftlc
  es: https://mimirwiki.com/es/wiki/ftlc
  fr: https://mimirwiki.com/fr/wiki/ftlc
  pt: https://mimirwiki.com/pt/wiki/ftlc
  ru: https://mimirwiki.com/ru/wiki/ftlc
  it: https://mimirwiki.com/it/wiki/ftlc
  hi: https://mimirwiki.com/hi/wiki/ftlc
  ar: https://mimirwiki.com/ar/wiki/ftlc
---

> Canonical page: [https://mimirwiki.com/de/wiki/ftlc](https://mimirwiki.com/de/wiki/ftlc)

# FTLC (Faster Than Light Compiler)

> FTLC (Faster Than Light Compiler) ist ein freier, unter der MIT-Lizenz stehender C23- und C++23-Compiler von Rysana, Inc., der Quellcode in einem einzigen Prozess in eine statische ausführbare Datei übersetzt, indem er Header nur einmal liest und separate Assembler- und Linker-Stufen auslässt. Rysana gibt für selbst ausgewählte Projekte im Durchschnitt (geometrisches Mittel) 405-mal schnellere Builds als GCC 16 mit `-O3` an, während der Informatikprofessor Daniel Lemire in unabhängigen Tests auf einem Kern 41-mal schnellere Builds als GCC sowie über 13 Bibliotheken hinweg durchschnittlich 8 % langsameren erzeugten Code maß. Mit Stand vom 27. Dezember 2026 ist nur x86-64 Linux stabil; das Einbinden vorkompilierter Bibliotheken sowie AddressSanitizer werden nicht unterstützt.

FTLC (Faster Than Light Compiler) ist ein quelloffener C23- und C++23-Compiler, der von Rysana, Inc. unter der MIT-Lizenz mit einer Laufzeitausnahme veröffentlicht wird. Er kompiliert alle Quelldateien gemeinsam mit einem einzigen Befehl, liest jeden Header nur einmal ein, enthält eigene C- und C++-Standardbibliotheken und erzeugt eine statische ausführbare Datei innerhalb eines einzigen Prozesses ohne separaten Assembler oder Linker. Die erste öffentliche Version, 0.4.22, erschien am 25. Dezember 2026, gefolgt von Version 0.4.28 am 27. Dezember 2026. Mit Stand vom 27. Dezember 2026 ist ausschließlich x86-64 Linux als stabil eingestuft, während vier weitere Zielplattformen experimentell bleiben.

**Auch bekannt als:** FTLC, Faster Than Light Compiler

## Wichtige Fakten

- **Entwickler:** Rysana, Inc. [10]
- **Erste und aktuelle Version:** 0.4.22 (2026-12-25); 0.4.28 (2026-12-27) (Stand 2026-12-27) [5]
- **Lizenz:** MIT mit Laufzeitausnahme (Mathematikteile unter Apache-2.0 WITH LLVM-exception) [10]
- **Stabile Plattform:** Nur x86-64 Linux (4 weitere Zielplattformen experimentell) (Stand 2026-12-27) [4]
- **Externer Build-Test (Lemire, 13 Bibliotheken):** 4,1 s ggü. 169 s bei GCC 16.2 (1 Kern, 41x) [7]

## Grunddaten

- **Vollständiger Name:** Faster Than Light Compiler (FTLC) [1]
- **Rechtsträger:** Rysana, Inc. [10]
- **Repository:** github.com/rysana-os/ftlc [2]
- **Erste öffentliche Version:** 0.4.22 (2026-12-25) [5]
- **Aktuelle Version:** 0.4.28 (2026-12-27) (Stand 2026-12-27) [5]
- **Sprachen:** C23 (Standard gnu23) und C++23 [3]
- **Standardoptimierung:** -O3 (Haswell-Basis auf x86-64) [11]
- **Lizenz:** MIT mit Laufzeitausnahme [10]
- **Stabile Zielplattform:** x86-64 Linux (Stand 2026-12-27) [4]
- **Experimentelle Zielplattformen:** arm64 Linux, macOS (Apple Silicon), Windows (x64), WebAssembly (WASI) (Stand 2026-12-27) [4]

## Architektur, Entwickler und Lizenz von FTLC

FTLC wird von Rysana, Inc. über das GitHub-Repository `rysana-os/ftlc` veröffentlicht; das erste öffentliche Tag (`0.4.22`) datiert auf den 25. Dezember 2026, und Version `0.4.28` erschien am 27. Dezember 2026.[2][5][10] Die Dokumentation enthält einen Leitfaden für KI-Programmieragenten; zudem akzeptiert der Compiler die Optionsschreibweise von GCC (`CC=ftlc`, `CXX=ftlc`) und kann Fehlermeldungen über `--diagnostics-format=json` als JSON ausgeben.[6]

Herkömmliche C- und C++-Toolchains parsen Header für jede Übersetzungseinheit erneut und leiten Zwischendateien durch separate ausführbare Programme für Präprozessor, Compiler, Assembler und Linker.[1] FTLC kompiliert sämtliche Quelldateien gemeinsam in einem einzigen Aufruf, liest jeden Header nur einmal ein, bündelt eigene C- und C++-Bibliotheken und schreibt Maschinencode unter Linux direkt als statische ausführbare Datei (beziehungsweise unter macOS und Windows ausschließlich gegen Systembibliotheken gelinkt).[1][3] Während die Produktseite von Rysana die Pipeline so beschreibt, dass sie „keine Objektdateien“ („no object files“) verwende, stellte Daniel Lemire, Professor an der Université du Québec (University of Quebec), fest, dass die Übergabe von `-c` Quellcode in `.o`-Dateien schreibt, sodass die Maschinencode-Generierung weiterhin erst zur Link-Zeit erfolgt.[1][7] Die Optimierung ist standardmäßig auf `-O3` eingestellt, und für x86-64 kompilierte Programme zielen auf Haswell-Prozessoren (2013) oder neuer ab, sofern kein anderer `-march`-Wert angegeben wird.[11]

FTLC wird unter der MIT-Lizenz mit einer Laufzeitausnahme vertrieben, die besagt, dass kompilierte Programme keinen Lizenzhinweis und keine Bedingung aus der Lizenz von FTLC enthalten müssen.[10] Ausgewählte mathematische Funktionen in der Laufzeitumgebung stammen aus LLVM libc und Arm Optimized Routines unter `Apache-2.0 WITH LLVM-exception`, was die kompilierte Ausgabe ebenfalls von der Pflicht zu Urheberrechtshinweisen befreit.[10]

## Vergleich der Build- und Laufzeitmessungen von FTLC

Veröffentlichte Geschwindigkeitsangaben zu FTLC unterscheiden sich stark je nach kompiliertem Code, verwendeter FTLC-Version, Prozessor und der Anzahl der Threads, die den Vergleichscompilern zugewiesen wurden.[1][7][8] Rysana nennt geometrische Mittelwerte über eigene ausgewählte Projekte und zeigt, dass RocksDB in 1,98 Sekunden kompiliert wird, verglichen mit GCC 16 und Clang 23 im Einzelthread-Betrieb.[1] Die unabhängigen Tester Daniel Lemire (Université du Québec) und Sean Pedersen führten am 26. Dezember 2026 separate Auswertungen mit den Versionen 0.4.24 beziehungsweise 0.4.22 durch.[7][8]

| Quelle | FTLC-Version & Flags | Verglichener Compiler & CPU | Thread-Konfiguration | Build-Zeit-Ergebnis | Geschwindigkeit des erzeugten Codes |
| --- | --- | --- | --- | --- | --- |
| Rysana-Produktseite[1] | Version nicht angegeben, `-O3` | GCC 16 (`-O3`), Clang 23 (RocksDB); CPU nicht angegeben | GCC & Clang 1 Thread (RocksDB); geometrisches Mittel über Projektsatz | 405x schneller ggü. GCC 16 (geom. Mittel); RocksDB: 1,98 s ggü. GCC 19 Min. 7 s, Clang 15 Min. 57 s | 1,21x schneller ggü. GCC 16; 1,74x kleinere Binärdateien (geom. Mittel) |
| Daniel Lemire[7] | `0.4.24`, `-O3 -march=native` | GCC 16.2 (`-O3 -march=native`); Intel Xeon Gold 6548N (Linux) | 1 Kern (insgesamt 13 Bibliotheken); auch mit allen Kernen getestet | 1 Kern: 4,1 s ggü. 169 s (41x; pro Bibliothek 15x bis 72x); alle Kerne: 2,4 s ggü. 75 s | Durchschnittlich 8 % langsamer ggü. GCC 16.2; CRoaring-Bug ~20x langsamer |
| Sean Pedersen[8] | `0.4.22`, `-O3 -march=haswell` | GCC 16.2, Clang 23.1; Laptop-Container mit Intel i7-8550U | GCC & Clang 1 Thread (5 Programme) | SQLite: 1,0 s ggü. GCC 68 s, Clang 23 s; Spanne 23x bis 128x ggü. GCC, 13x bis 58x ggü. Clang | Gemischt, weitgehend ähnlich (z. B. Lua-Stringverarbeitung 144 ms ggü. 208 ms; LZ4 412 ggü. 406 MB/s) |

Lemire prüfte außerdem GCC 16.2 mit deaktivierter Optimierung (`-O0`) anhand derselben 13 Bibliotheken; dabei benötigte GCC 78 Sekunden, während das voll optimierende FTLC immer noch 19-mal schneller blieb.[7] Er zog das Fazit: „Ich würde heute keine mit FTLC kompilierte Software ausliefern“ („I would not ship software compiled with FTLC today“), bezeichnete aber einen Compiler, der 40-mal schneller baut als GCC und dabei im Schnitt nur 8 % langsameren Code erzeugt, als „beeindruckend“ („impressive“).[7] Die Nachrichtenseite MACCUS verglich am 27. Dezember 2026 beide externen Tests mit den Angaben von Rysana.[9]

## Plattform- und Architekturunterstützung von FTLC

Obwohl Rysanas Marketing-Schlagzeile x86-64, arm64 und WebAssembly unter Linux, macOS und Windows nennt, weist die Datei `docs/targets.md` im Repository den einzelnen Plattformen unterschiedliche Stabilitätsstufen zu.[1][4] Jede Zielplattform wird als eigene Compiler-Binärdatei ohne `-target`-Flag für Cross-Kompilierung ausgeliefert.[4] Die Dokumentation definiert „experimentell“ („experimental“) so, dass die eigene Testsuite von FTLC bestanden wird, der Praxiseinsatz jedoch bisher begrenzt ist.[4]

| Zielplattform | Status (Stand: 2026-12-27) | Vertriebsmethode |
| --- | --- | --- |
| x86-64 Linux | Stabil | Veröffentlichte Binärdatei[4] |
| arm64 Linux | Experimentell | Veröffentlichte Binärdatei[4] |
| macOS (Apple Silicon) | Experimentell | Veröffentlichte Binärdatei[4] |
| Windows (x64) | Experimentell | Veröffentlichte Binärdatei[4] |
| WebAssembly (WASI) | Experimentell | Aus `src/` kompiliert[4] |

## Nicht unterstützte Funktionen, Kompatibilität und Fehler in FTLC

FTLC dokumentiert bewusste Auslassungen gegenüber GCC und Clang in der Datei `docs/differences.md`.[3] Vorkompilierte `.o`-, `.a`- und `.so`-Bibliotheken können nicht gelinkt werden (weshalb Abhängigkeits-Flags wie `-lz` oder `-lssl` fehlschlagen, sofern die Quelldateien der Abhängigkeiten nicht auf der Kommandozeile übergeben werden), und dynamische Bibliotheken (Shared Libraries) werden nicht unterstützt (`dlopen` gibt Null zurück).[3][6] OpenMP, Code-Coverage (`--coverage`) und Sanitizer außer `-fsanitize=undefined` (also auch kein AddressSanitizer) fehlen.[3] Zu den Lücken bei Sprachfunktionen und Standardbibliothek gehören `std::wregex` (Kompilierfehler), C++20-Module über `import std;` und `import std.compat;` hinaus, Bessel-Funktionen, `iconv`, reguläre Ausdrücke nach POSIX-Grammatik (lösen zur Laufzeit eine Ausnahme aus), DNS-Auflösung über `getaddrinfo` unter Linux (nur numerische Adressen, `localhost` und `/etc/hosts`) sowie ausführbare Dateien ohne PIE-Adressrandomisierung unter Linux und Windows.[3]

In Daniel Lemires Tests vom 26. Dezember 2026 ließen sich fünf seiner Bibliotheken ohne jede Änderung kompilieren: `EWAHBoolArray`, `fast_double_parser`, `fastmod`, `streamvbyte` und `xor_singleheader`; die übrigen erforderten ein kleines Wrapper-Skript oder wenige geänderte Zeilen.[7] Die von Lemire gemeldeten bestandenen Tests der Testsuiten beliefen sich bei `fast_float` auf 19 von 19, bei `ada` auf 386 von 462, bei `simdutf` auf 93 von 96, bei `simdjson` auf 156 von 180 und bei `CRoaring` auf 15 von 27.[7] Die meisten fehlenden Tests waren darauf zurückzuführen, dass FTLC die Kompilierung der entsprechenden Testprogramme verweigerte (beispielsweise entfielen auf zwei nicht gebaute `ada`-Programme allein 76 Tests).[7] Ein `simdjson`-Test, der einen Fehlschlag bei der Speicherreservierung simuliert, wurde zwar kompiliert, lieferte jedoch ein falsches Ergebnis, während zwei Tests zur Überprüfung der Zurückweisung ungültigen Codes fehlschlugen.[7] Unabhängig davon lief ein Benchmark zur Schnittmengengröße in `CRoaring` unter FTLC rund 20-mal langsamer (33 ms gegenüber 1,6 ms mit GCC 16.2), verursacht durch einen Fehler bei der Kodierung von 128-Bit-Befehlen in FTLC.[7] Lemire schrieb dafür einen Test-Patch, wodurch `CRoaring` insgesamt statt 20 % langsamer als mit GCC nun 4 % schneller lief.[7]

## Häufig gestellte Fragen

### Warum kompiliert FTLC schneller als GCC oder Clang?

FTLC kompiliert alle Quelldateien eines Befehls gemeinsam innerhalb eines einzigen Prozesses, liest jede Header-Datei nur einmal ein und verzichtet auf separate Assembler- und Linker-Stufen. Dadurch entfällt das wiederholte Parsen gemeinsam genutzter Header sowie das Schreiben temporärer Objektdateien. [1][3]

### Unter welchen Bedingungen entstand der Wert einer 405-mal höheren Build-Geschwindigkeit von FTLC?

Die Produktseite von Rysana nennt den Faktor 405x als geometrisches Mittel über eine eigene Auswahl von Projekten im Vergleich zu GCC 16 mit `-O3`, ohne den Prozessor oder die FTLC-Version anzugeben. Beim RocksDB-Beispiel (1,98 Sekunden für FTLC, 19 Minuten 7 Sekunden für GCC 16, 15 Minuten 57 Sekunden für Clang 23) liefen GCC und Clang mit nur einem Thread. In Daniel Lemires unabhängigem Einzelkern-Test über 13 Bibliotheken betrug der Vorsprung gegenüber GCC das 41-Fache. [1][7]

### Ist FTLC bereit für den produktiven Softwareeinsatz?

Daniel Lemire, der Version 0.4.24 am 26. Dezember 2026 testete, schrieb: „Ich würde heute keine mit FTLC kompilierte Software ausliefern“ („I would not ship software compiled with FTLC today“). FTLC verweigerte das Kompilieren einiger seiner Testprogramme, ein `simdjson`-Test lieferte ein falsches Ergebnis, und eine Operation in `CRoaring` lief aufgrund eines Fehlers etwa 20-mal langsamer. Mit Stand vom 27. Dezember 2026 ist lediglich x86-64 Linux als stabil eingestuft, und AddressSanitizer sowie Shared Libraries werden nicht unterstützt. [3][4][7]

### Welche Betriebssysteme und Prozessoren unterstützt FTLC?

Mit Stand vom 27. Dezember 2026 ist x86-64 Linux die einzige stabile Zielplattform. arm64 Linux, macOS auf Apple Silicon, Windows (x64) und WebAssembly (WASI, aus dem Quellcode kompiliert) sind als experimentell eingestuft, was bedeutet, dass sie die eigenen Tests von FTLC bestehen, aber bisher nur begrenzt in der Praxis eingesetzt wurden. Jede Zielplattform nutzt eine eigene Binärdatei ohne `-target`-Flag. [4]

### Ist die Nutzung von FTLC kostenlos?

Ja. FTLC wird von Rysana, Inc. unter der MIT-Lizenz mit einer Laufzeitausnahme veröffentlicht, sodass kompilierte Programme keinen Lizenzhinweis und keine Lizenzbedingung mitführen müssen. Eingebetteter Mathematik-Code aus LLVM libc und Arm Optimized Routines steht unter `Apache-2.0 WITH LLVM-exception`, was dieselbe Ausnahme für kompilierte Ausgaben beinhaltet. [10]

### Kann FTLC vorkompilierte Bibliotheken linken?

Nein. FTLC linkt ausschließlich Code, den es selbst kompiliert; vorkompilierte `.o`-, `.a`- und `.so`-Dateien sowie Flags wie `-lz` oder `-lssl` führen daher zu Fehlern. Abhängige Bibliotheken müssen zusammen mit dem Programm aus dem Quellcode kompiliert werden. [3][6]

## Zitierfähige Sätze

- Die erste öffentliche Version von FTLC, 0.4.22, wurde am 25. Dezember 2026 veröffentlicht, und Version 0.4.28 erschien am 27. Dezember 2026. [5]
- FTLC wird von Rysana, Inc. unter der MIT-Lizenz mit einer Laufzeitausnahme lizenziert, die kompilierte ausführbare Dateien von Hinweispflichten befreit. [10]
- Mit Stand vom 27. Dezember 2026 ist x86-64 Linux die einzige stabile Zielplattform von FTLC, während arm64 Linux, macOS für Apple Silicon, Windows x64 und WASI WebAssembly experimentell sind. [4]
- Rysana meldet im geometrischen Mittel 405-mal schnellere Builds und eine 1,21-mal schnellere Ausführung gegenüber GCC 16 mit `-O3` sowie einen RocksDB-Build in 1,98 Sekunden gegenüber GCC 16 im Einzelthread-Betrieb (19 Min. 7 s). [1]
- Daniel Lemire maß für FTLC 0.4.24 auf einem Kern eines Intel Xeon Gold 6548N über 13 Bibliotheken hinweg 4,1 Sekunden gegenüber 169 Sekunden bei GCC 16.2 (41x), bei durchschnittlich 8 % langsamerem erzeugtem Code. [7]
- Sean Pedersen maß auf einem Laptop mit i7-8550U, dass FTLC 0.4.22 SQLite in 1,0 Sekunde kompilierte, gegenüber 68 Sekunden bei GCC 16.2 und 23 Sekunden bei Clang 23.1 (jeweils mit einem Thread). [8]
- FTLC kann keine vorkompilierten `.o`-, `.a`- oder `.so`-Dateien linken und unterstützt weder OpenMP, AddressSanitizer, `std::wregex` noch die Ausgabe von Shared Libraries oder die DNS-Auflösung unter Linux. [3]
- Fünf von Daniel Lemires Bibliotheken ließen sich mit FTLC 0.4.24 ohne jede Änderung kompilieren; die übrigen benötigten ein Wrapper-Skript oder kleine Anpassungen. [7]

## Zeitleiste

- 2026-12-25: Rysana, Inc. veröffentlicht FTLC 0.4.22 als erste öffentliche Version auf GitHub. [5]
- 2026-12-26: FTLC 0.4.24 erscheint; Daniel Lemire und Sean Pedersen veröffentlichen unabhängige Compiler-Benchmarks. [5][7][8]
- 2026-12-27: FTLC 0.4.28 wird auf GitHub veröffentlicht, und MACCUS berichtet über die externen Benchmark-Ergebnisse. [5][9]

## Quellen

1. FTLC - Rysana. Rysana, Inc.. https://rysana.com/ftlc (geprüft 2026-12-27; tier 3: official site)
2. rysana-os/ftlc repository README. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc (geprüft 2026-12-27; tier 3: official site)
3. How FTLC differs from GCC and Clang. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/differences.md (geprüft 2026-12-27; tier 3: official site)
4. Targets. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/targets.md (geprüft 2026-12-27; tier 3: official site)
5. FTLC releases. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/releases (geprüft 2026-12-27; tier 3: official site)
6. FTLC for coding agents. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/agents.md (geprüft 2026-12-27; tier 3: official site)
7. A C++ compiler that is 40 times faster than GCC. Daniel Lemire's blog. veröffentlicht 2026-12-26. https://lemire.me/blog/2026/12/26/a-c-compiler-that-is-40-times-faster-than-gcc/ (geprüft 2026-12-27; tier 2: academic or news)
8. C++. Sean's Blog. veröffentlicht 2026-12-26. https://seanpedersen.github.io/posts/c-plus-plus/ (geprüft 2026-12-27; tier 2: academic or news)
9. FTLC compiles C++ 41 times faster than GCC because AI agents kept waiting. MACCUS. veröffentlicht 2026-12-27. https://maccus.fr/en/ftlc-compiler-ai-agents/ (geprüft 2026-12-27; tier 2: academic or news)
10. FTLC LICENSE. Rysana, Inc. (GitHub). https://raw.githubusercontent.com/rysana-os/ftlc/master/LICENSE (geprüft 2026-12-27; tier 3: official site)
11. Start here. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/start-here.md (geprüft 2026-12-27; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "FTLC (Faster Than Light Compiler)." Version 8ab9dd97, 2026-12-27. https://mimirwiki.com/de/wiki/ftlc
---

Canonical page: [https://mimirwiki.com/de/wiki/ftlc](https://mimirwiki.com/de/wiki/ftlc)
