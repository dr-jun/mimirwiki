---
title: "SiPearl Rhea1"
subtitle: "Von SiPearl entwickelter europäischer Serverprozessor mit 80 Arm-Neoverse-V1-Kernen für Hochleistungsrechnen und souveräne Rechenzentren"
canonical_url: https://mimirwiki.com/de/wiki/sipearl-rhea1
language: de
page_class: entity
revision_sha256: cc162a1f5be4ab43b58720a5045f93ac4a735b5e0ced7602fc9a659a4b9efdc2
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/sipearl-rhea1.md
  txt: https://mimirwiki.com/de/wiki/sipearl-rhea1.txt
  json: https://mimirwiki.com/de/wiki/sipearl-rhea1.json
  jsonld: https://mimirwiki.com/de/wiki/sipearl-rhea1.jsonld
translations:
  en: https://mimirwiki.com/wiki/sipearl-rhea1
  ko: https://mimirwiki.com/ko/wiki/sipearl-rhea1
  ja: https://mimirwiki.com/ja/wiki/sipearl-rhea1
  zh: https://mimirwiki.com/zh/wiki/sipearl-rhea1
  es: https://mimirwiki.com/es/wiki/sipearl-rhea1
  fr: https://mimirwiki.com/fr/wiki/sipearl-rhea1
  pt: https://mimirwiki.com/pt/wiki/sipearl-rhea1
  ru: https://mimirwiki.com/ru/wiki/sipearl-rhea1
  it: https://mimirwiki.com/it/wiki/sipearl-rhea1
  hi: https://mimirwiki.com/hi/wiki/sipearl-rhea1
  ar: https://mimirwiki.com/ar/wiki/sipearl-rhea1
---

> Canonical page: [https://mimirwiki.com/de/wiki/sipearl-rhea1](https://mimirwiki.com/de/wiki/sipearl-rhea1)

# SiPearl Rhea1

> SiPearl Rhea1 ist Europas Hochleistungs-Serverprozessor der ersten Generation. Er wird im N6-Verfahren von TSMC gefertigt und verfügt über 61 Milliarden Transistoren, 80 Arm-Neoverse-V1-Kerne, vier HBM-Stapel im Prozessorgehäuse, vier DDR5-Kanäle und 104 PCIe-Gen5-Lanes. Im September 2026 lieferte SiPearl die ersten Rhea1-Prozessoren an Bull für den europäischen Supercomputer JUPITER. Am 3. Dezember 2026 stellten SiPearl und das niederländische Start-up Axelera AI einen souveränen europäischen KI-Server vor, der Rhea1-Prozessoren mit vier Europa-KI-Beschleunigern über PCIe kombiniert.

SiPearl Rhea1 ist ein Serverprozessor (CPU) mit 80 Arm-Neoverse-V1-Kernen. Das französische Halbleiterunternehmen SiPearl, das keine eigenen Chipfabriken betreibt, entwickelte ihn im Rahmen der European Processor Initiative (EPI) für Exascale-Supercomputer und souveräne KI-Rechenzentren.

**Auch bekannt als:** Rhea1, RHEA1, SiPearl-Rhea1-Prozessor

## Wichtige Fakten

- **Entwickler:** SiPearl (Frankreich, EPI-Projekt) [6]
- **Architektur und Kerne:** 80 Arm-Neoverse-V1-Kerne (ARMv8.4, je zwei 256-Bit-SVE-Einheiten) [4]
- **Fertigungsverfahren und Transistoren:** TSMC N6, 61 Milliarden Transistoren [4]
- **Speicher und Ein-/Ausgabe:** Vier HBM-Stapel, vier DDR5-Kanäle und 104 PCIe-Gen5-Lanes [4]
- **Einsätze 2026:** JUPITER (Bull, September 2026) und KI-Server mit Axelera AI (Dezember 2026) (Stand 2026-12-03) [2]

## Grunddaten

- **Entwickler:** SiPearl (gegründet im Juni 2019) [6]
- **Entwicklungsprogramm:** European Processor Initiative (EPI) [4]
- **Fertigungsknoten:** TSMC N6 (61 Milliarden Transistoren) [4]
- **CPU-Kerne und Befehlssatzarchitektur:** 80 Arm-Neoverse-V1-Kerne (ARMv8.4 mit SVE) [4]
- **Cache-Hierarchie:** 64 KB L1 und 1 MB L2 je Kern, 80 MB System-Level-Cache (CMN-700) [4]
- **Speichersystem:** Vier HBM-Stapel im Prozessorgehäuse und vier DDR5-Kanäle [4]
- **Ein-/Ausgabe:** 104 PCIe-Gen5-Lanes [4]
- **Erster HPC-Einsatz:** Supercomputer JUPITER (über Bull, September 2026) [2]

## Mikroarchitektur und Speicherhierarchie des SiPearl Rhea1

Nach Abschluss einer Lizenzvereinbarung mit Arm im April 2020 entwickelte das französische Halbleiterunternehmen SiPearl, das keine eigenen Chipfabriken betreibt, den Rhea1 im Rahmen der von der EU unterstützten European Processor Initiative (EPI). Der Prozessor wird im N6-Verfahren von TSMC gefertigt und enthält 61 Milliarden Transistoren.[4][6] Er integriert 80 Arm-Neoverse-V1-Kerne mit dem Befehlssatz ARMv8.4. Jeder Kern besitzt zwei 256-Bit-Einheiten für die Scalable Vector Extension (SVE), die FP64 und FP32 für wissenschaftliche Simulationen sowie BF16 und INT8 für KI-Anwendungen unterstützen.[4]

Jeder Kern verfügt über L1-Caches mit 64 KB und einen eigenen L2-Cache mit 1 MB. Ein Arm-CoreLink-CMN-700-Mesh verbindet die Kerne mit einem 80 MB großen System-Level-Cache.[4] Für Arbeitslasten, die durch Speicherbandbreite oder Speicherkapazität begrenzt sind, kombiniert der Rhea1 vier Stapel High Bandwidth Memory (HBM) im Prozessorgehäuse mit vier DDR5-Kanälen, an die jeweils bis zu zwei DIMMs angeschlossen werden können. Für Beschleuniger, Netzwerkanbindung und Massenspeicher stehen 104 PCIe-Gen5-Lanes zur Verfügung.[4]

## Lieferung an Bull für den europäischen Supercomputer JUPITER

SiPearl meldete im Mai 2026 die Erstinbetriebnahme des Rhea1-Chips. Am 22. September 2026 gab Bull, ein Unternehmen der Atos-Gruppe, bekannt, dass SiPearl die ersten Rhea1-Prozessoren für den Einbau in JUPITER geliefert hatte, den schnellsten in Betrieb befindlichen Supercomputer Europas. Im Oktober 2026 veröffentlichten SiPearl-Ingenieure Einzelheiten zur Erstinbetriebnahme.[2][4][5]

In HPC-Systemen wie JUPITER dient der Rhea1 als Host- und Rechenprozessor mit hoher Speicherbandbreite. Er ist auf speicherintensive wissenschaftliche Programme ausgelegt, etwa für numerische Strömungsmechanik und Wettermodellierung.[2][4]

## Souveräner europäischer KI-Server mit Axelera AI im Dezember 2026

Am 3. Dezember 2026 stellten SiPearl und das niederländische Chip-Start-up Axelera AI beim Tech Creators Summit im Élysée-Palast in Paris einen souveränen europäischen KI-Server vor. Er kombiniert Rhea1-Prozessoren von SiPearl mit Europa-KI-Beschleunigern von Axelera AI, die über PCIe angebunden sind.[1][7]

In dieser Architektur dient der Rhea1 als universell einsetzbarer europäischer Host-Prozessor. Er koordiniert die Systemabläufe und verwaltet den Speicher sowie 104 PCIe-Gen5-Lanes für die Ein- und Ausgabe. Vier separate Europa-PCIe-Beschleuniger mit jeweils 45 Watt übernehmen spezialisierte KI-Inferenzaufgaben.[4][7] Laut The Register soll die Zusammenarbeit europäischen Regierungen, Forschungseinrichtungen und Unternehmen eine Alternative zu in den USA entwickelten KI-Serverchips bieten. Das Magazin ordnete die Europa-Beschleuniger als stromsparendere Inferenzchips ein und sah sie außerhalb des direkten Wettbewerbs mit den leistungsstärksten Trainings-GPUs für Hyperscale-Rechenzentren.[7]

## Umfang der kommerziellen Einführung und unbestätigte Benchmarks

Die Erstinbetriebnahme des Rhea1-Chips, die ersten Lieferungen an Bull für JUPITER und die gemeinsame Ankündigung des KI-Servers mit Axelera AI sind bestätigt. Die Pläne für eine breitere kommerzielle Einführung befinden sich noch in einem frühen Stadium.[1][2][4] Mit Stand vom 6. Dezember 2026 sind die Stückzahlen für die Serienfertigung des gemeinsamen KI-Servers von SiPearl und Axelera AI, die vorgesehenen Lieferregionen und die Preise ebenso unbestätigt wie unabhängige Messwerte zur Rechenleistung und Leistungsaufnahme von Rhea1-Systemen.[1][7]

## Häufig gestellte Fragen

### Wie teilen sich die Rhea1-Prozessoren von SiPearl und die Beschleuniger von Axelera AI die Arbeit im neuen Server?

Der Rhea1 dient als Arm-Host-Prozessor mit 80 Kernen und verwaltet den Systemspeicher (HBM und DDR5), die Arbeitslasten und 104 PCIe-Gen5-Lanes. Vier Europa-PCIe-Beschleuniger von Axelera AI mit jeweils 45 Watt übernehmen spezialisierte Berechnungen für die KI-Inferenz. [4][7]

### Was verbindet den Einsatz des Rhea1 im Supercomputer JUPITER mit dem KI-Server?

Beide Systeme nutzen denselben europäischen Serverprozessor. Bull erhielt im September 2026 die ersten Rhea1-Prozessoren für den HPC-Einsatz in JUPITER. Der am 3. Dezember 2026 vorgestellte Server kombiniert Rhea1-Prozessoren mit Beschleunigern von Axelera AI für souveräne KI-Anwendungen in Unternehmen und im öffentlichen Sektor. [1][2][7]

### Warum kombiniert der Rhea1 HBM- und DDR5-Speicher?

Vier HBM-Stapel im Prozessorgehäuse liefern eine hohe Bandbreite für HPC-Aufgaben, deren Leistung von der Speicherbandbreite abhängt, etwa Wettermodellierung und Strömungsmechanik. Vier DDR5-Kanäle bieten eine hohe Speicherkapazität für sehr große Datensätze und latenzempfindliche Arbeitslasten. [4]

### Liegen unabhängige Benchmarks und Angaben zu den Stückzahlen der Serienfertigung vor?

Nein. Mit Stand vom 6. Dezember 2026 wurden weder unabhängige Messergebnisse zur Rechenleistung und Leistungsaufnahme noch Stückzahlen der Serienfertigung oder Zeitpläne für kommerzielle Auslieferungen veröffentlicht. [7]

## Zitierfähige Sätze

- SiPearl Rhea1 ist ein im Rahmen der European Processor Initiative entwickelter Serverprozessor mit 80 Arm-Neoverse-V1-Kernen und 61 Milliarden Transistoren, der im N6-Verfahren von TSMC gefertigt wird. [4][6]
- Der Rhea1 verfügt über vier HBM-Stapel im Prozessorgehäuse, vier DDR5-Speicherkanäle, 80 MB System-Level-Cache, zwei 256-Bit-SVE-Einheiten je Kern und 104 PCIe-Gen5-Lanes. [4]
- Am 22. September 2026 bestätigte Bull den Erhalt der ersten SiPearl-Rhea1-Prozessoren für den Einbau in den europäischen Supercomputer JUPITER. [2]
- Am 3. Dezember 2026 kündigten SiPearl und Axelera AI einen souveränen europäischen KI-Server an, der Rhea1-Prozessoren mit vier über PCIe angebundenen Europa-KI-Beschleunigern kombiniert. [1][7]
- Mit Stand vom 6. Dezember 2026 sind die Stückzahlen der Serienfertigung des KI-Servers, die Lieferregionen und unabhängige Benchmarks zur Rechenleistung und Leistungsaufnahme unbestätigt. [7]

## Zeitleiste

- 2019-06-01: Philippe Notton gründet SiPearl in Frankreich, um die Ergebnisse der European Processor Initiative (EPI) kommerziell zu verwerten. [6]
- 2020-04-01: SiPearl schließt mit Arm eine Lizenzvereinbarung für die Neoverse-V1-Plattform zur Entwicklung des Rhea1. [6]
- 2026-05-01: SiPearl gibt die Erstinbetriebnahme des Rhea1-Prozessors bekannt. [5]
- 2026-09-22: Bull meldet den Erhalt der ersten SiPearl-Rhea1-Prozessoren für den Einbau in den europäischen Supercomputer JUPITER. [2]
- 2026-12-03: SiPearl und Axelera AI stellen in Paris einen souveränen europäischen KI-Server vor, der Rhea1-Prozessoren mit Europa-KI-Beschleunigern kombiniert. [1][7]

## Quellen

1. SiPearl and Axelera AI Joint European AI Server Press Release. SiPearl. veröffentlicht 2026-12-03. https://sipearl.com/wp-content/uploads/2026/12/PR_SiPearl_Axelera_Ai_first_AI_European_server_VEN.pdf (geprüft 2026-12-06; tier 3: official site)
2. SiPearl Delivers the First Rhea1 CPUs to Bull for Integration Into JUPITER. Bull (Eviden / Atos Group). veröffentlicht 2026-09-22. https://www.bull.com/en/press-releases/sipearl-delivers-the-first-rhea1-cpus-to-bull-for-integration-into-jupiter-europes-fastest-operating-supercomputer (geprüft 2026-12-06; tier 3: official site)
3. SiPearl Official Press Kit (April 2026). SiPearl. veröffentlicht 2026-04-01. https://sipearl.com/wp-content/uploads/2026/04/SiPearl_presskit_April_26.pdf (geprüft 2026-12-06; tier 3: official site)
4. Rhea1: From Compilation to Execution. SiPearl. veröffentlicht 2026-10-29. https://sipearl.com/fr/rhea1-from-compilation-to-execution (geprüft 2026-12-06; tier 3: official site)
5. SiPearl Rhea1 Bring-Up Announcement. SiPearl. veröffentlicht 2026-05-01. https://sipearl.com/wp-content/uploads/2026/05/PR_Rhea1_announcement_VDEF.pdf (geprüft 2026-12-06; tier 3: official site)
6. Designing the European Processor - SiPearl. SiPearl. veröffentlicht 2026-08-04. https://sipearl.com/european-processor (geprüft 2026-12-06; tier 3: official site)
7. CPU Collab Releases Sovereign Server for European AI. The Register. veröffentlicht 2026-12-03. https://www.theregister.com/systems/2026/12/03/cpu-collab-releases-sovereign-server-for-european-ai/5314408 (geprüft 2026-12-06; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "SiPearl Rhea1." Version cc162a1f, 2026-12-06. https://mimirwiki.com/de/wiki/sipearl-rhea1
---

Canonical page: [https://mimirwiki.com/de/wiki/sipearl-rhea1](https://mimirwiki.com/de/wiki/sipearl-rhea1)
