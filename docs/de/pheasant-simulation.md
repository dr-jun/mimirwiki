---
title: "PHEASANT-Galaxiensimulation"
subtitle: "KI-beschleunigte, architekturunabhängige Exascale-Einzelsternsimulation der Milchstraße mit bis zu 5,4 Billionen Teilchen auf Frontier, Aurora und JUPITER"
canonical_url: https://mimirwiki.com/de/wiki/pheasant-simulation
language: de
page_class: concept
revision_sha256: 9398853cbaa404b367f0604136b2bd20707422c90e5650609396ea500b148ef1
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/pheasant-simulation.md
  txt: https://mimirwiki.com/de/wiki/pheasant-simulation.txt
  json: https://mimirwiki.com/de/wiki/pheasant-simulation.json
  jsonld: https://mimirwiki.com/de/wiki/pheasant-simulation.jsonld
translations:
  en: https://mimirwiki.com/wiki/pheasant-simulation
  ko: https://mimirwiki.com/ko/wiki/pheasant-simulation
  ja: https://mimirwiki.com/ja/wiki/pheasant-simulation
  zh: https://mimirwiki.com/zh/wiki/pheasant-simulation
  es: https://mimirwiki.com/es/wiki/pheasant-simulation
  fr: https://mimirwiki.com/fr/wiki/pheasant-simulation
  pt: https://mimirwiki.com/pt/wiki/pheasant-simulation
  ru: https://mimirwiki.com/ru/wiki/pheasant-simulation
  it: https://mimirwiki.com/it/wiki/pheasant-simulation
  hi: https://mimirwiki.com/hi/wiki/pheasant-simulation
  ar: https://mimirwiki.com/ar/wiki/pheasant-simulation
---

> Canonical page: [https://mimirwiki.com/de/wiki/pheasant-simulation](https://mimirwiki.com/de/wiki/pheasant-simulation)

# PHEASANT-Galaxiensimulation

> Laut dem Preprint der Autoren vom 2. Dezember 2026 (arXiv:2612.04351v1, noch nicht unabhängig reproduziert) erreichte PHEASANT bis zu 5,4 Billionen Teilchen (Auflösung: 0,22 Sonnenmassen), rund 10.000-mal mehr als frühere führende Milchstraßenmodelle. Auf drei GPU-Exascale-Systemen simulierten die größten Läufe 5,4 Billionen Teilchen mit 101 Mrd. Teilchen/s (BP/s) auf OLCF Frontier (37.908 AMD-GPUs), 4,8 Billionen Teilchen mit 144 BP/s sowie einem 976-PFLOP/s-FP32-Gravitationskernel auf Aurora (60.236 Intel-GPUs) und 2,3 Billionen Teilchen mit 135 BP/s auf JSC JUPITER (20.736 NVIDIA-GPUs). Gegenüber dem früheren Fugaku-Gesamtsystem-Benchmark des Teams (148.900 Knoten, 15 BP/s) stieg der Durchsatz um fast das Zehnfache. Auf Basis von ASURA-FDPS-ML kombiniert es SYCL/CUDA-Kernel mit einem KI-Surrogatmodell für Supernova-Feedback.

PHEASANT ist ein KI-beschleunigtes astrophysikalisches Simulationsframework und eine internationale Forschungskooperation unter der Leitung von Keiya Hirashima (RIKEN, Japan), das eine Galaxie von der Masse der Milchstraße bis auf die Ebene einzelner Sterne über mehrere physikalische sowie räumlich-zeitliche Skalen hinweg modelliert. Es wird im arXiv-Preprint arXiv:2612.04351 vom 2. Dezember 2026 (SC26 / Finalist für den ACM Gordon Bell Prize 2026) beschrieben und läuft portabel auf GPU-Supercomputern von Intel, AMD und NVIDIA.

**Auch bekannt als:** PHEASANT, ASURA-FDPS-ML, 페전트 은하 시뮬레이션, Building a Milky Way, Star by Star

## Wichtige Fakten

- **Maximale Teilchenzahl:** 5,4 Billionen (Frontier); 4,8 Bio. (Aurora); 2,3 Bio. (JUPITER) [Autorenangabe] [2]
- **Maximaler Durchsatz:** 144 BP/s auf Aurora (60.236 GPUs), 976 PFLOP/s FP32-Gravitationskernel [1]
- **Massenauflösung:** 0,22 Sonnenmassen (Stern-für-Stern-Modell auf Milchstraßenskala) [3]
- **Federführende Einrichtung:** RIKEN (Wakō, Japan) mit Partnern aus Japan, den USA und Europa [2]
- **Publikation & Status:** arXiv:2612.04351v1 (Preprint vom 2. Dez. 2026; SC26 / Gordon-Bell-Finalist 2026) [1]

## Grunddaten

- **Projektname:** PHEASANT [3]
- **Erstautor:** Keiya Hirashima (RIKEN, Japan) [2]
- **Autoren / Bericht:** 17 Autoren; RIKEN-iTHEMS-Report-26 [1]
- **Codebasis:** ASURA-FDPS-ML (N-Körper/SPH + KI-Surrogat) [4]
- **GPU-Portabilität:** SYCL (Intel, AMD), CUDA (NVIDIA), HIP-Baumsortierung, x86- und Arm-CPUs [2]
- **Exascale-Systeme:** Aurora (Argonne, USA), Frontier (OLCF, USA), JUPITER (JSC, DE) [1]
- **Projektwebsite:** pheasant-galaxy.org [3]

## Projektüberblick und internationale Zusammenarbeit

PHEASANT, dessen offizielle Projektwebsite das Leitmotiv „Building a Milky Way, Star by Star“ trägt, zielt darauf ab, einzelne Sterne kontinuierlich innerhalb eines vollständigen Galaxienmodells von der Masse der Milchstraße aufzulösen. Dabei werden Größenskalen von der gesamten galaktischen Scheibe (10 kpc × 10 kpc) über Sternentstehungsgebiete (500 pc × 500 pc) bis hin zu jungen Sternassoziationen (100 pc × 100 pc) abgedeckt.[3]

Der am 2. Dezember 2026 veröffentlichte Preprint `arXiv:2612.04351v1` (`RIKEN-iTHEMS-Report-26`, mit SC26 als Konferenzreferenz und dem Vermerk „2026 ACM Gordon Bell Prize Finalist“) führt 17 Autorinnen und Autoren unter der Leitung von **Keiya Hirashima** (RIKEN, Wakō, Japan) auf, gemeinsam mit Forschenden der **Universität Tokio** (The University of Tokyo), der **Universität Kōbe** (Kobe University), **Preferred Networks, Inc.**, des **Matsue College**, der **Universität Tsukuba** (University of Tsukuba), des **Flatiron Institute** (New York, USA) und der **Universitat de Barcelona** (Spanien) sowie weiteren Mitautorinnen und Mitautoren.[1][2] Alle nachfolgenden Kennzahlen sind von den Autoren im Preprint berichtete Messwerte.[1]

## Skalierungsvergleich der Supercomputer Aurora, Frontier, JUPITER und Fugaku

Anstatt sich an einen einzelnen Hardwarehersteller zu binden, führte das Team Benchmarks in voller Systemgröße auf drei GPU-basierten Exascale-Supercomputern durch und verglich diese mit seinem früheren CPU-basierten Benchmark auf dem japanischen System Fugaku.[2]

| System (Standort / GPU) | Knoten / GPUs | Größter Lauf (Teilchen) | Durchsatz (BP/s) | CPU-zu-GPU-Spitzenverhältnis |
| --- | --- | --- | --- | --- |
| Aurora (USA / Intel PVC) | 10.040 / 60.236 | 4,8 Billionen | 144 BP/s | 6,4 % |
| Frontier (USA / AMD MI250X) | 9.477 / 37.908 | 5,4 Billionen | 101 BP/s | 1,9 % |
| JUPITER (DE / NVIDIA GH200) | 5.184 / 20.736 | 2,3 Billionen | 135 BP/s | 10,0 % |
| Fugaku (JP / Fujitsu A64FX CPU) | 148.900 Knoten | ~10x kleiner als neue Läufe | 15 BP/s | Nur CPU |

Auf Aurora erreichte der Kernel für die Gravitationswechselwirkung **976 PFLOP/s in FP32**; der gesamte Teilchendurchsatz lag damit etwa beim Dreifachen einer früheren führenden N-Körper/SPH-Simulation und nahezu beim Zehnfachen des eigenen Benchmarks von 1,5 × 10^10 Teilchen/Sekunde auf Fugaku.[1][2] Der Fachartikel hebt hervor, dass Frontier die größte einzelne Teilchenzahl (**5,4 Billionen**, entsprechend einer Auflösung von 0,22 Sonnenmassen) erzielte, da die Host-Speicherkapazität die Teilchenzahl pro Knoten begrenzt und der größere Host-Speicher sowie die geringere Anzahl an MPI-Prozessen auf Frontier mehr Spielraum boten als auf Aurora.[2][3]

## Architekturunabhängiges Design und KI-Surrogatmodellierung

PHEASANT erweitert die frühere Codebasis **`ASURA-FDPS-ML`** der Autoren (`arXiv:2410.23346`), die MPI-Prozesse in Main- und Pool-Gruppen unterteilt und ein KI-Surrogatmodell für kurzskaliges Supernova-Feedback einführte, wodurch der Rechenaufwand in dieser Studie aus dem Jahr 2024 um rund 75 % gesenkt wurde.[2][4]

Um **architekturunabhängig** zu bleiben (also ohne Neuprogrammierung der Physik-Engine über verschiedene Hardwarehersteller hinweg portabel zu sein), implementiert der Code Gravitations- und Wechselwirkungskernel sowohl in **SYCL** (für Intel- und AMD-GPUs) als auch in **CUDA** (für NVIDIA-GPUs), ergänzt durch optimierte **x86- und Arm**-CPU-Pfade für hydrodynamische Wechselwirkungen.[2][3] Für den verteilten Baumaufbau auf AMD-Systemen beschleunigte das Team die Morton-Sortierung und die Neuordnung der Teilchen mithilfe von HIP, hipCUB und rocPRIM.[2]

## Astrophysikalischer Kontext und Visualisierungen

Der Preprint ordnet die Stern-für-Stern-Modellierung der Milchstraße in den Kontext galaktischer Multiwellenlängen-Beobachtungen wie der 3D-Übersicht der Central Molecular Zone (CMZ, `arXiv:2410.17334`), GPU-nativer Astrophysik-Frameworks wie Shamrock (`arXiv:2503.09713`) sowie kosmologischer Hydrodynamik-Simulationen mit einer Billion Teilchen (`arXiv:2510.03557`) ein.[5][6][7] Auf der offiziellen Website `pheasant-galaxy.org` stehen Projektbeschreibungen und aus PHEASANT-Läufen abgeleitete Visualisierungsvideos bereit.[3]

## Unbestätigte Angaben

Obwohl `arXiv:2612.04351v1` den Vermerk `2026 ACM Gordon Bell Prize Finalist` sowie eine SC26-Referenz (`10.1109/SC51908.2026.00007`) enthält, geht aus den zitierten Quellen nicht hervor, ob die Arbeit den Gordon Bell Prize gewonnen hat; ebenso wenig liegen unabhängige Benchmark-Reproduktionen durch Dritte oder öffentliche Zeitpläne für die Freigabe der vollständigen Rohdatensätze mit 5,4 Billionen Teilchen vor.[1][2][3]

## Häufig gestellte Fragen

### Wie viele Teilchen mehr simuliert PHEASANT im Vergleich zu früheren Milchstraßenmodellen?

Der größte Lauf erreichte 5,4 Billionen Teilchen bei einer Massenauflösung von 0,22 Sonnenmassen und damit nach Angaben der Autoren rund 10.000-mal mehr Teilchen als frühere führende Milchstraßensimulationen. [1][2]

### Welcher Supercomputer berechnete 5,4 Billionen Teilchen und welcher erreichte 144 Milliarden Teilchen pro Sekunde?

OLCF Frontier (37.908 AMD-GPUs) führte den Lauf mit der höchsten Teilchenzahl von 5,4 Billionen Teilchen (101 Milliarden Teilchen/s) aus. Aurora (60.236 Intel-GPUs) erzielte mit 144 Milliarden Teilchen/s bei 4,8 Billionen Teilchen den höchsten Durchsatz, während JSC JUPITER (20.736 NVIDIA-GPUs) 135 Milliarden Teilchen/s bei 2,3 Billionen Teilchen erreichte. [2]

### Wie beschleunigt das KI-Surrogatmodell das Supernova-Feedback?

Anstatt aufwendige kurzskalige Simulationen von Supernova-Explosionen in jedem Zeitschritt direkt numerisch zu integrieren, baut PHEASANT auf ASURA-FDPS-ML auf, das ein trainiertes Surrogatmodell zur Annäherung des Supernova-Feedbacks nutzt und den Rechenaufwand in der Studie von 2024 um etwa 75 % reduzierte. [3][4]

### Was bedeutet architekturunabhängig bei PHEASANT?

Es bedeutet, dass das Simulationsframework effizient auf Hardware verschiedener GPU- und CPU-Hersteller läuft, ohne an das Ökosystem eines einzelnen Anbieters gebunden zu sein, indem es SYCL, CUDA, HIP-Sortierbibliotheken sowie optimierte x86- und Arm-CPU-Kernel kombiniert. [2][3]

### Wo sind Visualisierungen und technische Details zu PHEASANT einsehbar?

Visualisierungen und Projektzusammenfassungen werden auf der offiziellen Projektwebsite pheasant-galaxy.org bereitgestellt, während die vollständige technische Methodik und Benchmark-Tabellen im frei zugänglichen arXiv-Preprint arXiv:2612.04351v1 veröffentlicht sind. [2][3]

## Zitierfähige Sätze

- Von den Autoren berichtete Läufe in arXiv:2612.04351v1 erreichten 5,4 Billionen Teilchen bei 101 BP/s auf Frontier (37.908 GPUs), 4,8 Billionen Teilchen bei 144 BP/s auf Aurora (60.236 GPUs) und 2,3 Billionen Teilchen bei 135 BP/s auf JUPITER (20.736 GPUs). [2]
- Auf Aurora erzielte der FP32-Gravitationskernel 976 PFLOP/s, was nahezu einer Verzehnfachung des Durchsatzes gegenüber dem früheren 15-BP/s-Fugaku-Benchmark des Teams entspricht. [1][2]
- PHEASANT nutzt SYCL, CUDA, Baumsortierung mittels HIP/hipCUB/rocPRIM sowie x86/Arm-CPU-Hydrodynamik, um auf GPU-Supercomputern von Intel, AMD und NVIDIA ausgeführt zu werden. [2][3]
- Das zugrunde liegende ASURA-FDPS-ML-Surrogatmodell senkte den Rechenaufwand für Supernova-Feedback im Preprint des Teams aus dem Jahr 2024 (arXiv:2410.23346) um rund 75 %. [4]

## Zeitleiste

- 2024-10: Hirashima et al. veröffentlichen arXiv:2410.23346 und führen die ASURA-FDPS-ML-Surrogatmodellierung für Supernova-Feedback ein (~75 % Kostenreduktion). [4]
- 2025-03: Der Preprint zum SYCL-GPU-SPH-Framework Shamrock (arXiv:2503.09713) erscheint im weiteren Kontext der Exascale-Astrophysik. [6]
- 2025-10: Ein Preprint zur kosmologischen Hydrodynamik mit einer Billion Teilchen (arXiv:2510.03557) liefert einen Vergleichsmaßstab. [7]
- 2026-12-02: Das vom RIKEN geleitete Team veröffentlicht arXiv:2612.04351v1 und präsentiert PHEASANT-Simulationen mit bis zu 5,4 Billionen Teilchen (Frontier) und 144 BP/s (Aurora). [1][2]

## Quellen

1. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (arXiv:2612.04351). arXiv. veröffentlicht 2026-12-02. https://arxiv.org/abs/2612.04351 (geprüft 2026-12-26; tier 2: academic or news)
2. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (HTML v1). arXiv. veröffentlicht 2026-12-02. https://arxiv.org/html/2612.04351v1 (geprüft 2026-12-26; tier 2: academic or news)
3. PHEASANT: Building a Milky Way, Star by Star. PHEASANT Collaboration. https://pheasant-galaxy.org/ (geprüft 2026-12-26; tier 3: official site)
4. ASURA-FDPS-ML: Star-by-star Galaxy Simulations Accelerated by Surrogate Modeling for Supernova Feedback (arXiv:2410.23346). arXiv. veröffentlicht 2024-10. https://arxiv.org/abs/2410.23346 (geprüft 2026-12-26; tier 2: academic or news)
5. 3-D CMZ I: Central Molecular Zone Overview (arXiv:2410.17334). arXiv. veröffentlicht 2024-10. https://arxiv.org/abs/2410.17334 (geprüft 2026-12-26; tier 2: academic or news)
6. The Shamrock code: I - Smoothed Particle Hydrodynamics on GPUs (arXiv:2503.09713). arXiv. veröffentlicht 2025-03. https://arxiv.org/abs/2503.09713 (geprüft 2026-12-26; tier 2: academic or news)
7. Cosmological Hydrodynamics at Exascale: A Trillion-Particle Leap in Capability (arXiv:2510.03557). arXiv. veröffentlicht 2025-10. https://arxiv.org/abs/2510.03557 (geprüft 2026-12-26; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "PHEASANT-Galaxiensimulation." Version 9398853c, 2026-12-26. https://mimirwiki.com/de/wiki/pheasant-simulation
---

Canonical page: [https://mimirwiki.com/de/wiki/pheasant-simulation](https://mimirwiki.com/de/wiki/pheasant-simulation)
