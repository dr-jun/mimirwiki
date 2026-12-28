---
title: "SSD-gestützter GPU-Speicher"
subtitle: "Wie KI-Server GPUs bei knappem schnellem Speicher Daten direkt von SSDs lesen lassen"
canonical_url: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
language: de
page_class: concept
revision_sha256: 34d512315cdb6fe1c794aa43eb0f286a057b8e1791f0b649d16a36400febdcd3
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

> Canonical page: [https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory)

# SSD-gestützter GPU-Speicher

> SSD-gestützter GPU-Speicher ermöglicht es GPUs in KI-Servern, Daten direkt von SSDs zu lesen, wenn ihr schneller Speicher (HBM) knapp wird, ersetzt HBM jedoch nicht. Mit der NVIDIA-Software SCADA ruft eine GPU gezielt benötigte Daten in Einheiten von 512 Byte ab, ohne jede Anfrage über die CPU zu leiten. Im November 2026 demonstrierten Kioxia und NVIDIA das Konzept mit 144 SSDs und rund 1,1 Petabyte Kapazität. Kioxias speziell dafür entwickelte SSD GP1 wird derzeit von ausgewählten Partnern getestet; Evaluierungsmuster der schnelleren GP2 sind bis Ende 2027 geplant. Ein Termin für die Markteinführung steht noch nicht fest.

SSD-gestützter GPU-Speicher (SSD-backed GPU memory) ist ein Verfahren, mit dem Grafikprozessoren (GPUs) in KI-Servern Daten direkt von Solid-State-Drives (SSDs) lesen können, wenn ihr eigener schneller Speicher knapp wird. Dieser schnelle Speicher, der als High-Bandwidth Memory (HBM) bezeichnet wird, befindet sich direkt neben der GPU. Das Verfahren ersetzt HBM nicht, sondern erweitert den Datenpool, auf den eine GPU zugreifen kann. Kioxia und NVIDIA demonstrierten diesen Ansatz im November 2026 mit einem Server-Rack aus 144 SSDs und einer Gesamtkapazität von rund 1,1 Petabyte.

**Auch bekannt als:** SSD-gestützte GPU-Speichererweiterung, SSD-backed GPU Memory Expansion, SSD 기반 GPU 메모리 확장

## Wichtige Fakten

- **Rolle in KI-Servern:** Erweitert den nutzbaren GPU-Speicher durch SSDs; ersetzt HBM nicht (Stand 2026-12-28) [4]
- **NVIDIA-Software:** SCADA (Scaled Accelerated Data Access), feingranulare Lesezugriffe mit 512 Byte (Stand 2026-12-28) [2]
- **Rack-Demonstration im Nov. 2026:** 144 Kioxia XD8 7,68-TB-SSDs (rechnerisch 1.105,92 TB, rund 1,1 PB) auf GB200 NVL72 (Stand 2026-11-25) [2]
- **Teilnehmer an Storage-Next:** Mehr als 40 Speicher-, Flash- und Controller-Unternehmen (Stand 2026-08-19) [7]
- **Roadmap für spezialisierte SSDs:** Kioxia GP1 wird mit ausgewählten Partnern getestet; Evaluierungsmuster der GP2 bis Ende 2027 (Stand 2026-11-27) [4]

## Grunddaten

- **Konzept:** SSD-gestützter GPU-Speicher (SSD-backed GPU memory) [2]
- **Ergänzter Primärspeicher:** High-Bandwidth Memory (HBM) [2]
- **Zentrales Software-Framework:** NVIDIA SCADA (Scaled Accelerated Data Access) [2]
- **Brancheninitiative:** NVIDIA Storage-Next (über 40 Teilnehmer mit Stand August 2026) (Stand 2026-08-19) [7]
- **Leseblockgröße:** 512 Byte (im Vergleich zu typischen 4-KB-NVMe-Lesezugriffen) [6]
- **Demo-Kapazität im Nov. 2026:** 144 x 7,68-TB-SSDs (rund 1,1 PB Rohkapazität; rechnerisch 1.105,92 TB) (Stand 2026-11-25) [2]
- **Beispiele für spezialisierte SSDs:** Kioxia GP1 (bis zu 10 Mio. IOPS), GP2 (>18 Mio. IOPS) (Stand 2026-11-27) [4]
- **Kommerzieller Status:** Machbarkeitsnachweis (Proof of Concept) und Partnertests; kein Starttermin bekanntgegeben (Stand 2026-12-28) [4]

## Was SSD-gestützter GPU-Speicher ist und warum KI-Server ihn benötigen

Bei SSD-gestütztem GPU-Speicher hält ein KI-Server große Datensätze auf Solid-State-Drives (SSDs) vor, und seine GPUs lesen die benötigten kleinen Datenmengen direkt von diesen Laufwerken.[1][2] Moderne KI-Beschleuniger nutzen **High-Bandwidth Memory (HBM)**, sehr schnelle Speicherchips, die direkt neben der GPU gestapelt sind, etwa die nächste Generation [HBM4E](https://mimirwiki.com/de/wiki/hbm4e), während größere Server Terabytes an Daten in langsamerem Massenspeicher auf Basis von [3D-NAND-Flash](https://mimirwiki.com/de/wiki/3d-nand-flash) ablegen.[2][4]

Da KI-Modelle immer längere Eingaben verarbeiten und riesige Wissensdatenbanken durchsuchen, übersteigen die Datensätze oft das Fassungsvermögen von HBM oder dem System-DRAM allein.[2][7] Findet die Verarbeitung ausschließlich im HBM statt, muss die Software Aufgaben in kleinere Abschnitte aufteilen und Daten wiederholt zwischen schnellem Arbeitsspeicher und langsamerem Massenspeicher hin- und herschieben.[2] Laut TrendForce unter Berufung auf Nikkei ermöglicht es SSD-gestützter GPU-Speicher den SSDs, einen Teil der Kapazitätslast zu übernehmen, ohne HBM überflüssig zu machen, da HBM nach wie vor weitaus schneller ist als Flash-Speicher.[4]

## Wie NVIDIA SCADA im Vergleich zu GPUDirect Storage funktioniert

Herkömmliche Server leiten Speicheranfragen der GPU über den Hauptprozessor (CPU), das Dateisystem des Betriebssystems und den CPU-Arbeitsspeicher, bevor sie eine SSD erreichen.[7][8] [NVIDIA](https://mimirwiki.com/de/wiki/nvidia) nutzt zwei verwandte Softwareansätze, um diesen Pfad zu verkürzen: **GPUDirect Storage (GDS)** und **SCADA (Scaled Accelerated Data Access)**, das im August 2026 auf der Konferenz Future of Memory and Storage (FMS 2026) zusammen mit der Open-Source-Freigabe von `cuFile` offiziell vorgestellt wurde.[7][8]

| Merkmal | GPUDirect Storage (GDS) | NVIDIA SCADA | Quelle |
| --- | --- | --- | --- |
| Datenpfad | Direkter Speicherzugriffspfad (DMA) zwischen Massenspeicher und GPU-Speicher unter Umgehung eines CPU-Zwischenpuffers (Bounce Buffer) | Ermöglicht der GPU, Lesezugriffe auf den Speicher direkt auszulösen und zu verwalten, ohne jede Anfrage über CPU und Dateisystem zu leiten | [7][8] |
| Lesegranularität | Standardmäßige Datei- und Block-I/O-Übertragungen | Feingranulare 512-Byte-Lesezugriffe, sodass GPUs nur benötigte Ausschnitte abrufen | [2][6][8] |
| Hauptziel | Entlastung von Bandbreitenengpässen und Verringerung der CPU-Last bei Speicherübertragungen | Zugriff der GPUs auf SSD-basierte Daten mit hohen zufälligen Leseraten als erweiterter Speicher | [2][7][8] |

Das Lesen in Einheiten von **512 Byte** ist entscheidend, da herkömmliche NVMe-SSDs in Rechenzentren üblicherweise in 4-Kilobyte-Blöcken lesen, was Busbandbreite verschwendet, wenn eine KI-Aufgabe nur eine winzige Abfrage benötigt.[6] Auf der FMS 2026 demonstrierte Micron SCADA durch die Verbindung von 44 Micron 9650 PCIe-6.0-SSDs (PCIe ist die Hochgeschwindigkeits-Datenverbindung innerhalb eines Servers) mit drei NVIDIA H100 GPUs über drei Broadcom-Switches und erreichte dabei in einem einzigen Server rund 230 Millionen zufällige 512-Byte-Lese-**IOPS** (Ein-/Ausgabeoperationen pro Sekunde, ein Maß dafür, wie viele kleine Lesezugriffe ein Laufwerk pro Sekunde verarbeitet).[7]

## Rack-Demonstration von Kioxia und NVIDIA im November 2026

Am 25. und 26. November 2026 kündigten Kioxia und NVIDIA eine Machbarkeitsdemonstration im Rack-Maßstab (Proof of Concept) an, bei der NVIDIA-SCADA-Software mit NVMe-SSDs der Serie Kioxia XD8 in einem **NVIDIA GB200 NVL72**-Rack kombiniert wurde (das 36 Grace-CPUs und 72 Blackwell-GPUs über 18 Serverknoten hinweg verbindet).[1][2][3]

| Merkmal | Spezifikation der Demonstration | Quelle |
| --- | --- | --- |
| Serverplattform | NVIDIA GB200 NVL72-Rack (18 Serverknoten, 72 Blackwell-GPUs) | [2][3] |
| SSD-Hardware | 144 Kioxia XD8 Series 7,68-TB-E1.S-NVMe-SSDs (8 pro Knoten) | [2] |
| SSD-Rohkapazität (Rack) | Rund 1,1 PB angegeben (rechnerisch 1.105,92 TB aus 144 x 7,68 TB) | [2] |
| SSD-Rohkapazität (pro Knoten) | Mit fast 60 TB angegeben (rechnerisch 61,44 TB aus 8 x 7,68 TB) | [2] |
| Software und Zugriffseinheit | NVIDIA-SCADA-Software, 512-Byte-Lesezugriffe | [2] |
| Gezeigte Zielskalierung | Potenzial zur Unterstützung von 2 Billionen 512-Byte-Vektoren über die gesamte Architektur | [1][2] |

Beide Unternehmen bezeichneten die Arbeit als Machbarkeitsnachweis (Proof of Concept), der das technische Potenzial aufzeigt, und erklärten, dass sie die technische Umsetzbarkeit und Leistungsfähigkeit von SCADA sowie der Storage-Next-Architektur weiterhin prüfen.[1][2] Der Wert von 2 Billionen Vektoren beschreibt eine Kapazitätsgröße, die die Architektur unterstützen könnte, und keinen abgeschlossenen Benchmark zur Abfragegeschwindigkeit; zudem wies TrendForce darauf hin, dass Kioxia weder Angaben zur nutzbaren Kapazität pro GPU, zur Suchlatenz oder zu Durchsatzkennzahlen noch einen Zeitplan für die Markteinführung veröffentlicht hatte.[2][4]

## Für SSD-gestützten GPU-Speicher geeignete KI-Workloads

SSD-gestützter GPU-Speicher zielt auf datenintensive KI-Inferenz-Workloads ab, die extrem viele kleine, zufällige Abfragen über Datensätze hinweg erzeugen, die für HBM allein zu groß sind.[2][6][7]

- **Vektordatenbanken**: KI-Suchsysteme speichern die Bedeutungen von Texten oder Bildern als **Vektoren** (Zahlenlisten) und rufen passende Einträge während der Retrieval-Augmented Generation (RAG) ab; Kioxia und NVIDIA nannten Datenbanken mit mehreren Billionen Vektoren als primäres Einsatzgebiet.[1][2][7]
- **Graph Neural Networks (GNNs)**: KI-Modelle, die als verbundene Punkte und Linien dargestellte Beziehungen analysieren, erfordern das Durchlaufen großer verknüpfter Datensätze, die den GPU-Speicher übersteigen können.[1][2]
- **KV-Cache für langen Kontext und agentische KI**: Während einer Konversation speichert ein KI-Modell Zwischenwerte von Berechnungen in einem sogenannten **Key-Value-Cache (KV-Cache)**, damit frühere Wörter nicht neu berechnet werden müssen; wachsen Kontextfenster auf Millionen von Tokens an und arbeiten viele KI-Agenten parallel, läuft der KV-Cache aus HBM und DRAM in hochbelastbare Flash-Speicherebenen über, wie etwa Context Memory Storage (CMX) von NVIDIA und die CM9-SSDs von Kioxia.[5][6][7]

## Initiative Storage-Next und spezialisierte SSDs für den GPU-Zugriff

Um Laufwerke zu entwickeln, die auf GPU-initiierte kleine Lesezugriffe statt auf herkömmlichen Serverspeicher abgestimmt sind, leitet NVIDIA die Kooperation **Storage-Next**, der mit Stand August 2026 mehr als 40 Anbieter von Speichersystemen, Flash-Speicher und Controllern wie DDN, Kioxia und Micron angehörten.[5][7] Verwandte Enterprise-SSD-Entwicklungen von Kioxia werden auch unter [Kioxia Leo SSD](https://mimirwiki.com/de/wiki/kioxia-leo-ssd) behandelt.

- **Ankündigung der Kioxia GP Series (16. März 2026)**: Kioxia kündigte seine Super High IOPS GP Series auf Basis von XL-FLASH Storage-Class Memory für GPU-initiierte 512-Byte-Lesezugriffe an und erklärte zur Vorstellung, dass Evaluierungsmuster bis Ende 2026 ausgewählte Kunden erreichen würden.[5]
- **GP1 (August 2026)**: Vorgestellt auf der FMS 2026 mit XL-FLASH der zweiten Generation und PCIe 6.0, liefert die GP1 bis zu 10 Millionen zufällige Lese-IOPS pro SSD.[7] TrendForce berichtete im November 2026, dass Kioxia begonnen hatte, GP1-Prototypen für Machbarkeitstests an ausgewählte Partner auszuliefern.[4]
- **GP2 (26. November 2026)**: Mit XL-FLASH der dritten Generation erreicht die GP2 mehr als 18 Millionen zufällige Lese-IOPS und damit fast doppelt so viel wie die GP1; Evaluierungsmuster für ausgewählte Kunden sind bis Ende 2027 geplant.[4]
- **Ziel für 2028**: TrendForce berichtete, dass Kioxia im Jahr 2028 mit einer SSD der nächsten Generation der GP Series, die PCIe 7.0, XL-FLASH der dritten Generation und einen verbesserten Controller kombiniert, bis zu 100 Millionen zufällige Lese-IOPS erreichen will.[4]
- **CM9 für KV-Cache**: Neben der GP Series stellte Kioxia die PCIe-5.0-SSD CM9 (25,6 TB, ausgelegt auf 3 komplette Laufwerksbeschreibungen pro Tag, Drive Writes Per Day) für die Speicherung von KV-Caches vor, deren Musterlieferungen im dritten Quartal 2026 beginnen sollten.[5][6]

## Häufig gestellte Fragen

### Was ist SSD-gestützter GPU-Speicher?

Es handelt sich um ein Verfahren, mit dem GPUs in KI-Servern Daten in nur 512 Byte kleinen Einheiten direkt von Solid-State-Drives lesen können, wenn ihr eigener schneller Speicher (HBM) voll ist. Entwickelt wird es für die Suche in sehr großen Vektordatenbanken, für Graph Neural Networks und für die Speicherung des KV-Caches, den KI-Modelle bei langen Konversationen nutzen. [1][2][6]

### Ersetzt SSD-gestützter GPU-Speicher HBM?

Nein. HBM verbleibt direkt neben der GPU und übernimmt weiterhin die schnellsten Rechenaufgaben, während SSDs die großen Datensätze vorhalten, die nicht in den HBM passen. [2][4]

### Was ist NVIDIA SCADA?

NVIDIA SCADA (Scaled Accelerated Data Access) ist ein im August 2026 vorgestelltes Software-Framework, mit dem GPUs feingranulare 512-Byte-Lesezugriffe auf NVMe-SSDs direkt auslösen und verwalten können, ohne jede Anfrage über eine CPU und ein Dateisystem zu leiten. Trotz desselben Akronyms hat es nichts mit industriellen SCADA-Steuerungssystemen zu tun. [2][7]

### Worin unterscheidet sich NVIDIA SCADA von GPUDirect Storage?

GPUDirect Storage schafft einen direkten Datenpfad zwischen Massenspeicher und GPU-Speicher, sodass Übertragungen die temporäre Zwischenspeicherung im CPU-Arbeitsspeicher überspringen. SCADA geht noch weiter, indem die GPU selbst winzige 512-Byte-Lesezugriffe direkt auslöst und verwaltet und so die Verarbeitung jeder einzelnen Anfrage durch CPU und Dateisystem umgeht. [7][8]

### Was haben Kioxia und NVIDIA mit SSD-gestütztem GPU-Speicher demonstriert?

Im November 2026 zeigten Kioxia und NVIDIA einen Machbarkeitsnachweis (Proof of Concept), bei dem ein NVIDIA GB200 NVL72-Rack (18 Serverknoten) mit 144 Kioxia XD8 7,68-TB-SSDs (rund 1,1 Petabyte Rohkapazität bzw. rechnerisch 1.105,92 TB) und SCADA-Software kombiniert wurde. Die Demonstration zeigte das Potenzial, 2 Billionen 512-Byte-Vektoren zu unterstützen, während beide Unternehmen Umsetzbarkeit und Leistung weiter prüfen. [1][2][4]

### Wann werden speziell für SSD-gestützten GPU-Speicher entwickelte SSDs verfügbar sein?

Mit Stand November 2026 hatte Kioxia bereits begonnen, GP1-Prototypen (bis zu 10 Millionen IOPS) zu Testzwecken an ausgewählte Partner zu liefern, und plant, bis Ende 2027 Evaluierungsmuster der GP2 (über 18 Millionen IOPS) für ausgewählte Kunden bereitzustellen. Ein Laufwerk der nächsten Generation der GP Series mit einem Zielwert von 100 Millionen IOPS ist für 2028 angestrebt; ein Datum für eine breite Markteinführung im Einzelhandel oder kommerziellen Vertrieb wurde noch nicht veröffentlicht. [4][5][7]

## Zitierfähige Sätze

- SSD-gestützter GPU-Speicher ermöglicht es GPUs in KI-Servern, Daten direkt von NVMe-SSDs in 512-Byte-Schritten zu lesen, um die effektive Speicherkapazität zu erweitern, ohne HBM zu ersetzen. [2][4]
- NVIDIA stellte SCADA (Scaled Accelerated Data Access) im August 2026 auf der FMS 2026 offiziell vor, damit GPUs Lesezugriffe auf den Massenspeicher direkt auslösen und verwalten können, ohne jede Anfrage über CPU und Dateisystem zu leiten. [7]
- In einem Machbarkeitsnachweis im November 2026 statteten Kioxia und NVIDIA ein NVIDIA GB200 NVL72-Rack (18 Serverknoten) mit 144 Kioxia XD8 7,68-TB-SSDs aus, was rund 1,1 PB Rohkapazität (rechnerisch 1.105,92 TB) bot und das Potenzial zur Unterstützung von 2 Billionen 512-Byte-Vektoren aufzeigte. [1][2]
- Auf der FMS 2026 führte Micron NVIDIA SCADA über 44 Micron 9650 PCIe-6.0-SSDs und drei NVIDIA H100 GPUs aus und erreichte damit rund 230 Millionen zufällige 512-Byte-Lese-IOPS in einem einzigen Server. [7]
- NVIDIAs Initiative Storage-Next für SSDs mit direktem GPU-Zugriff umfasste mit Stand August 2026 mehr als 40 Speicher-, Flash- und Controller-Unternehmen. [7]
- Kioxia stellte im August 2026 die PCIe-6.0-SSD GP1 (bis zu 10 Millionen zufällige Lese-IOPS) und am 26. November 2026 die SSD GP2 (über 18 Millionen IOPS, Evaluierungsmuster bis Ende 2027 geplant) vor. [4][7]
- TrendForce berichtete, dass Kioxia im Jahr 2028 mit einer PCIe-7.0-SSD der GP Series bis zu 100 Millionen zufällige Lese-IOPS erreichen will und dass sich der Rack-Test von Kioxia und NVIDIA weiterhin in der technischen Validierungsphase ohne veröffentlichte Latenzwerte oder einen Termin für die Vermarktung befindet. [4]

## Zeitleiste

- 2026-03-16: Kioxia kündigt die Super High IOPS SSD der GP Series für GPU-initiierte 512-Byte-KI-Workloads im Rahmen von NVIDIA Storage-Next an und plant erste Evaluierungsmuster bis Ende 2026. [5]
- 2026-08: Auf der FMS 2026 stellt NVIDIA SCADA vor und erweitert Storage-Next auf über 40 Teilnehmer, Kioxia präsentiert die GP1-SSD mit 10 Millionen IOPS und Micron demonstriert rund 230 Millionen 512-Byte-IOPS auf einem Server. [7]
- 2026-11-25: Kioxia und NVIDIA geben einen Machbarkeitsnachweis (Proof of Concept) für ein GB200 NVL72-Rack mit 144 XD8-SSDs (rund 1,1 PB) bekannt, der das Potenzial zur Unterstützung von 2 Billionen Vektoren zeigt. [1][2]
- 2026-11-26: Kioxia stellt die GP2-SSD mit mehr als 18 Millionen zufälligen Lese-IOPS vor; Evaluierungsmuster für ausgewählte Kunden sind bis Ende 2027 geplant. [4]

## Quellen

1. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA Japan. Kioxia Corporation. veröffentlicht 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (geprüft 2026-12-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA America. Kioxia America. veröffentlicht 2026-11-25. https://americas.kioxia.com/en-us/business/news/2026/ssd-20261125-1.html (geprüft 2026-12-28; tier 3: official site)
3. GB200 NVL72 - NVIDIA. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (geprüft 2026-12-28; tier 3: official site)
4. [News] Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. veröffentlicht 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (geprüft 2026-12-28; tier 2: academic or news)
5. KIOXIA Announces New SSD Model Optimized for AI GPU-Initiated Workloads. Kioxia America. veröffentlicht 2026-03-16. https://americas.kioxia.com/en-us/business/news/2026/ssd-20260316-1.html (geprüft 2026-12-28; tier 3: official site)
6. KIOXIA GP Series and CM9 Launched for the Era of Agentic AI Storage - ServeTheHome. ServeTheHome. veröffentlicht 2026-03-18. https://www.servethehome.com/kioxia-gp-series-and-cm9-launched-for-the-era-of-agentic-ai-storage/ (geprüft 2026-12-28; tier 2: academic or news)
7. FMS 2026: AI Moving Boundaries Between Memory & Storage - NAND Research. NAND Research. veröffentlicht 2026-08-19. https://nand-research.com/fms-2026-ai-moving-boundaries-between-memory-storage/ (geprüft 2026-12-28; tier 2: academic or news)
8. Overview Guide - GPUDirect Storage Overview Guide. NVIDIA. veröffentlicht 2026-11-17. https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html (geprüft 2026-12-28; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "SSD-gestützter GPU-Speicher." Version 34d51231, 2026-12-28. https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
---

Canonical page: [https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory)
