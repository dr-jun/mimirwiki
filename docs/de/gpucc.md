---
title: "gpucc"
subtitle: "Ein experimenteller C-Compiler, der auf einer NVIDIA-GPU ausgeführt wird"
canonical_url: https://mimirwiki.com/de/wiki/gpucc
language: de
page_class: entity
revision_sha256: c5dc7aae1267468cd06f6faf74ff323e80002fbc249a56e815c9f78c4eb3ba24
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/gpucc.md
  txt: https://mimirwiki.com/de/wiki/gpucc.txt
  json: https://mimirwiki.com/de/wiki/gpucc.json
  jsonld: https://mimirwiki.com/de/wiki/gpucc.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpucc
  ko: https://mimirwiki.com/ko/wiki/gpucc
  ja: https://mimirwiki.com/ja/wiki/gpucc
  zh: https://mimirwiki.com/zh/wiki/gpucc
  es: https://mimirwiki.com/es/wiki/gpucc
  fr: https://mimirwiki.com/fr/wiki/gpucc
  pt: https://mimirwiki.com/pt/wiki/gpucc
  ru: https://mimirwiki.com/ru/wiki/gpucc
  it: https://mimirwiki.com/it/wiki/gpucc
  hi: https://mimirwiki.com/hi/wiki/gpucc
  ar: https://mimirwiki.com/ar/wiki/gpucc
---

> Canonical page: [https://mimirwiki.com/de/wiki/gpucc](https://mimirwiki.com/de/wiki/gpucc)

# gpucc

> gpucc ist ein experimenteller, quelloffener C-Compiler für NVIDIA-GPUs, der in Entwicklertests den 1,46 Millionen Zeilen umfassenden Linux-Kernel 6.12.6 auf einer betriebsbereiten RTX 3090 in 0,57 Sekunden kompilierte (1,10 Sekunden bei einem Kaltstart), verglichen mit 27,60 Sekunden unter Verwendung von gcc -O2. Da gpucc nur minimale Optimierungen vornimmt (Niveau -O0 bis -O1), laufen die damit kompilierten Programme bei rechenintensiven Schleifen zwei- bis siebenmal langsamer als mit gcc -O2 erzeugte Programme. Der Entwickler rät davon ab, gpucc für den produktiven Einsatz zu verwenden.

gpucc ist ein quelloffener C-Compiler, der C-Quellcode auf einem Grafikprozessor (GPU) von NVIDIA in ausführbaren Maschinencode übersetzt. Der GitHub-Nutzer kklemon veröffentlichte das Projekt am 25. Dezember 2026 unter der MIT-Lizenz.

**Auch bekannt als:** gpucc-Compiler, kklemon/gpucc

## Wichtige Fakten

- **Entwickler und Veröffentlichung:** GitHub-Nutzer kklemon (erstellt am 25. Dezember 2026; MIT-Lizenz) (Stand 2026-12-27) [3]
- **Kompilierung von Linux 6.12.6 SMP:** 567 ms mit laufendem Daemon / 1,10 s bei Kaltstart (RTX 3090) [2]
- **Referenzvergleich:** 27,60 s mit gcc 13.3.0 -O2 -j32 (EPYC 7H12 mit 31 vCPUs) [2]
- **Geschwindigkeit kompilierter Binärdateien:** 2x bis 7x langsamer als gcc -O2 bei rechenintensiven Schleifen [1]
- **Systemanforderungen:** Linux (x86_64), NVIDIA-GPU, CUDA Toolkit (nvcc), cc/gcc [1]
- **Entwicklungsstand:** Früher experimenteller Machbarkeitsnachweis; nicht für den Produktiveinsatz [1]

## Grunddaten

- **Projektname:** gpucc (kklemon/gpucc) [1]
- **Typ:** Experimenteller, auf einer GPU ausgeführter C-Compiler [1]
- **Erstveröffentlichung:** 25.12.2026 (zuletzt aktualisiert am 27.12.2026) [3]
- **Lizenz:** MIT-Lizenz [3]
- **Implementierung:** CUDA (erzeugt x86-64-ELF64-Objektdateien) [1]
- **Erforderliches Betriebssystem:** Linux (x86_64) [1]
- **Erforderliche Hardware:** NVIDIA-GPU mit CUDA Toolkit (nvcc) [1]
- **Linux 6.12.6 SMP (1,46 Mio. Codezeilen):** 567 ms warm / 1,10 s kalt (Entwicklertest) [2]
- **Produktionsreife:** Experimentell; Entwickler warnt vor produktivem Einsatz [1]

## Was gpucc ist

Ein Compiler übersetzt von Menschen geschriebenen Quellcode in Maschinenbefehle, die ein Computer ausführen kann. gpucc ist ein in CUDA geschriebener, quelloffener C-Compiler, der nahezu die gesamte Kompilierungspipeline auf einer NVIDIA-GPU ausführt.[1][4]

Der GitHub-Nutzer kklemon veröffentlichte das Repository am 25. Dezember 2026 unter der MIT-Lizenz, mit weiteren Commits bis zum 27. Dezember 2026.[1][3][5] In vom Entwickler veröffentlichten Tests stimmten die Ausgaben für zlib, Lua 5.4, zstd, mbedTLS und SQLite mit denen von gcc -O2 überein, und kompilierte Kernel der Version Linux 6.12.6 starteten in der virtuellen Maschine QEMU.[1][2]

Es handelt sich um ein anderes Projekt als Googles GPUCC aus dem Jahr 2016, einen quelloffenen Compiler, der Programme erstellt, die auf GPUs ausgeführt werden.[7]

## Kompilierungszeit-Benchmarks des Entwicklers

Alle nachfolgenden Benchmarks stammen aus dem Repository des Entwicklers und vergleichen eine NVIDIA RTX 3090 mit gcc 13.3.0 (-j32) auf 31 virtuellen CPUs eines AMD EPYC 7H12.[1][2][4]

| Codebasis | Codezeilen | gpucc Kaltstart | gpucc laufender Daemon | gcc (-j32) |
| --- | --- | --- | --- | --- |
| SQLite 3.47 | 294.000 | 212 ms | 62,8 ms | 3.839 ms (-O0) |
| FFmpeg 7.1 (reines C) | 905.000 | 426 ms | 215 ms | 7,49 s (-O0) |
| Linux 6.12.6 (Einzelprozessor) | 614.000 | 544 ms | 246 ms | 11,55 s (-O2) |
| Linux 6.12.6 (Mehrprozessor) | 1.460.000 | 1,10 s | 567 ms | 27,60 s (-O2) |

Da sich Linux 6.12.6 unter gcc -O0 nicht kompilieren lässt, wird gpucc in den Zeilen für den Kernel mit gcc -O2 verglichen.[2] Weil die beiden Compiler auf unterschiedlichen Optimierungsstufen arbeiten, lassen sich die reinen Beschleunigungsverhältnisse nicht direkt miteinander vergleichen.[2]

## Geschwindigkeit der kompilierten Programme

gpucc führt derzeit nur minimale Codeoptimierungen durch (etwa auf dem Niveau von -O0 bis -O1), weshalb damit kompilierte Programme langsamer laufen als mit gcc -O2 optimierte Programme.[1][2] Bei rechenintensiven Schleifen zeigen Benchmarks des Entwicklers, dass mit gpucc erzeugte Binärdateien etwa zwei- bis siebenmal langsamer ausgeführt werden als mit gcc -O2 kompilierte Dateien.[1]

| Arbeitslast | gpucc | gcc -O0 | gcc -O2 |
| --- | --- | --- | --- |
| zlib 4 MB Komprimierung | 0,093 s | 0,112 s | 0,036 s |
| Lua 5.4 fib(32) | 0,908 s | 0,497 s | 0,198 s |
| zstd 4 MB Komprimierung | 0,059 s | 0,033 s | 0,019 s |
| mbedTLS 16 MB SHA-256 | 0,674 s | 0,176 s | 0,093 s |
| SQLite 10.000 SQL-Zeilen | 0,095 s | 0,061 s | 0,038 s |

Jede Binärdatei in dieser Tabelle lieferte in den Verifikationstests des Entwicklers eine mit gcc -O2 identische Ausgabe.[2]

## Systemanforderungen und aktuelle Einschränkungen

Das Erstellen und Ausführen von gpucc erfordert Linux auf x86_64-Hardware, eine NVIDIA-GPU sowie das CUDA Toolkit (nvcc).[1] Für das abschließende Linken wird zudem ein Host-Compiler wie cc oder gcc benötigt.[1]

Der Entwickler weist darauf hin, dass gpucc ein früher Machbarkeitsnachweis (Proof of Concept) ist und nicht für produktive Builds eingesetzt werden sollte.[1]

- **Sprachabdeckung**: Die Unterstützung für C99 und GNU C ist unvollständig.[1]
- **Fehlermeldungen**: Diagnosen bei Syntaxfehlern fallen minimal aus.[1]
- **Inline-Assembler**: Rund 8 % der Funktionen des Linux-Kernels mit komplexem Inline-Assembler weichen zur Verarbeitung auf die Host-CPU aus.[1]
- **Fehlende Funktionen**: Debug-Symbole (-g) und GPU-natives Linken stehen noch auf dem Entwicklungsplan.[1]

## Wie gpucc C auf einer GPU kompiliert

Zuerst kopiert die Host-CPU deduplizierte Quelldateien einmalig in den GPU-Speicher.[1][6] Anschließend übernehmen CUDA-Kernel auf der GPU die Vorverarbeitung (Preprocessing), die Zerlegung des Textes in Token, die Zuordnung geschweifter Klammern, die Syntaxanalyse (Parsing) sowie die Erzeugung von x86-64-Maschinencode.[1][6]

Gemeinsam genutzte Header-Dateien werden einmal verarbeitet und innerhalb des GPU-Speichers dateiübergreifend geteilt.[1] Abschließend schreibt die GPU ELF64-Objektdateien (.o), die von der Host-CPU auf dem Datenträger gespeichert und mithilfe von cc oder gcc gelinkt werden.[1] Im Daemon-Modus bleibt gpucc im Hintergrund aktiv und spart so die rund 150 ms ein, die CUDA für den Start benötigt.[1]

## Häufig gestellte Fragen

### Was ist gpucc?

gpucc ist ein experimenteller, quelloffener C-Compiler, der seine Kompilierungspipeline mithilfe von CUDA auf einer NVIDIA-GPU ausführt. Der GitHub-Nutzer kklemon veröffentlichte ihn am 25. Dezember 2026 unter der MIT-Lizenz. [1][3]

### Wie schnell kompiliert gpucc den Linux-Kernel?

In Entwicklertests auf einer RTX 3090 kompilierte gpucc den 1,46 Millionen Zeilen umfassenden Linux-6.12.6-SMP-Kernel in 567 ms (laufender Daemon) beziehungsweise 1,10 Sekunden (Kaltstart). gcc 13.3.0 -O2 -j32 benötigte auf 31 virtuellen CPUs 27,60 Sekunden, wobei Linux in gcc die Option -O2 voraussetzt und sich die Optimierungsstufen daher unterscheiden. [2][4]

### Sind mit gpucc erstellte Programme genauso schnell wie mit GCC kompilierte?

Nein. gpucc führt derzeit nur minimale Optimierungen durch, sodass die kompilierten Binärdateien bei rechenintensiven Schleifen etwa zwei- bis siebenmal langsamer laufen als mit gcc -O2 erzeugte Dateien. Beispielsweise benötigte mbedTLS für 16 MB SHA-256 mit gpucc 0,674 Sekunden gegenüber 0,093 Sekunden mit gcc -O2. [1][2]

### Welche Hardware benötigt gpucc?

gpucc erfordert ein Linux-System mit x86_64-Architektur, eine NVIDIA-GPU, das CUDA Toolkit (nvcc) sowie einen Host-C-Compiler wie cc oder gcc für das Linken. [1]

### Kann ich gpucc im Produktivbetrieb einsetzen?

Nein, das Programm ist nicht für produktive Builds vorgesehen. Der Entwickler bezeichnet gpucc als frühen Machbarkeitsnachweis mit unvollständiger C99- und GNU-C-Unterstützung sowie minimalen Fehlermeldungen. [1]

### Ist gpucc dasselbe wie Googles GPUCC?

Nein, es handelt sich um unterschiedliche Projekte. Das von kklemon entwickelte gpucc läuft auf einer NVIDIA-GPU und kompiliert C-Programme für x86-64-CPUs. Googles GPUCC aus dem Jahr 2016 ist ein Compiler, der CUDA-Programme erstellt, die auf GPUs ausgeführt werden. [1][7]

## Zitierfähige Sätze

- Der GitHub-Nutzer kklemon veröffentlichte gpucc am 25. Dezember 2026 unter der MIT-Lizenz als experimentellen, CUDA-basierten C-Compiler, der auf NVIDIA-GPUs läuft. [1][3]
- In Entwicklertests auf einer NVIDIA RTX 3090 kompilierte gpucc den 1,46 Millionen Zeilen umfassenden Linux-6.12.6-SMP-Kernel in 567 ms (laufender Daemon) bzw. 1,10 s (Kaltstart), verglichen mit 27,60 s für gcc 13.3.0 -O2 -j32. [2][4]
- Linux 6.12.6 lässt sich unter gcc -O0 nicht kompilieren, weshalb bei den Kompilierungszeiten des Kernels die minimale Optimierung von gpucc mit gcc -O2 verglichen wird. [2]
- Mit gpucc kompilierte Programme laufen bei rechenintensiven Schleifen etwa zwei- bis siebenmal langsamer als mit gcc -O2 erzeugte Programme, darunter 0,674 s gegenüber 0,093 s bei mbedTLS 16 MB SHA-256. [1][2]
- Entwicklertests bestätigten identische Ausgaben im Vergleich zu gcc -O2 bei zlib, Lua 5.4, zstd, mbedTLS und SQLite und starteten kompilierte Linux-6.12.6-Kernel in QEMU. [1][2]
- gpucc setzt Linux (x86_64), eine NVIDIA-GPU, das CUDA Toolkit (nvcc) sowie cc/gcc für das Linken voraus, während rund 8 % der Kernelfunktionen mit komplexem Inline-Assembler auf die Host-CPU ausweichen. [1]
- Der Entwickler warnt vor der Nutzung von gpucc für produktive Builds. Es handelt sich um ein anderes Projekt als Googles GPUCC aus dem Jahr 2016, ein Compiler zur Erstellung von Programmen für GPUs. [1][7]

## Zeitleiste

- 2026-12-25: Der GitHub-Nutzer kklemon veröffentlicht das gpucc-Repository unter der MIT-Lizenz. [3]
- 2026-12-27: Die jüngsten Aktualisierungen der Benchmarks und der Dokumentation werden in kklemon/gpucc hochgeladen. [1][3]
- 2026-12-29: MyDrivers, eine chinesische Technologie-Nachrichtenseite, berichtet über den Kompilierungstest von Linux 6.12.6 in 0,57 Sekunden auf einer RTX 3090. [4]

## Quellen

1. GitHub - kklemon/gpucc. GitHub (kklemon). veröffentlicht 2026-12-27. https://github.com/kklemon/gpucc (geprüft 2026-12-29; tier 3: official site)
2. gpucc benchmarks. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/benchmarks.md (geprüft 2026-12-29; tier 3: official site)
3. GitHub API: kklemon/gpucc. GitHub API. https://api.github.com/repos/kklemon/gpucc (geprüft 2026-12-29; tier 3: official site)
4. 显卡抢了CPU的活！RTX 3090又被玩出新花样：146万行代码0.5秒编译完. MyDrivers (快科技). veröffentlicht 2026-12-29. https://news.mydrivers.com/1/1176/1176712.htm (geprüft 2026-12-29; tier 2: academic or news)
5. gpucc/LICENSE (MIT License). GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/LICENSE (geprüft 2026-12-29; tier 3: official site)
6. gpucc architecture documentation. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/architecture.md (geprüft 2026-12-29; tier 3: official site)
7. GPUCC - An Open-Source GPGPU Compiler. Google Research. veröffentlicht 2016. https://research.google/pubs/gpucc-an-open-source-gpgpu-compiler/ (geprüft 2026-12-29; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "gpucc." Version c5dc7aae, 2026-12-29. https://mimirwiki.com/de/wiki/gpucc
---

Canonical page: [https://mimirwiki.com/de/wiki/gpucc](https://mimirwiki.com/de/wiki/gpucc)
