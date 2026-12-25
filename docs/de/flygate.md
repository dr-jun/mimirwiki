---
title: "FlyGate"
subtitle: "Open-Source-KI-Agenten-Workflow zur Verknüpfung von präklinischer Wirkstoffbindungsvorhersage und Post-Marketing-Prüfung unerwünschter Ereignisse"
canonical_url: https://mimirwiki.com/de/wiki/flygate
language: de
page_class: entity
revision_sha256: 9b73d7ec990424c83ea05b0d3761b160d0e606b2dd6276159ffef58d379f90e2
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/flygate.md
  txt: https://mimirwiki.com/de/wiki/flygate.txt
  json: https://mimirwiki.com/de/wiki/flygate.json
  jsonld: https://mimirwiki.com/de/wiki/flygate.jsonld
translations:
  en: https://mimirwiki.com/wiki/flygate
  ko: https://mimirwiki.com/ko/wiki/flygate
  ja: https://mimirwiki.com/ja/wiki/flygate
  zh: https://mimirwiki.com/zh/wiki/flygate
  es: https://mimirwiki.com/es/wiki/flygate
  fr: https://mimirwiki.com/fr/wiki/flygate
  pt: https://mimirwiki.com/pt/wiki/flygate
  ru: https://mimirwiki.com/ru/wiki/flygate
  it: https://mimirwiki.com/it/wiki/flygate
  hi: https://mimirwiki.com/hi/wiki/flygate
  ar: https://mimirwiki.com/ar/wiki/flygate
---

> Canonical page: [https://mimirwiki.com/de/wiki/flygate](https://mimirwiki.com/de/wiki/flygate)

# FlyGate

> FlyGate ist ein unter Apache-2.0 lizenzierter Open-Source-KI-Agenten-Workflow, der die Bindungsvorhersage vor der Marktzulassung (FlyDiscovery) mit der FDA-FAERS-Triage unerwünschter Ereignisse nach der Marktzulassung (FlyVigilance) und einer dreistufigen Aussagenprüfung (Claim Critic) verknüpft. Das Team FlyGate gewann im November 2026 den begleitend zum AI Day Seoul ausgetragenen Hackathon und erhielt ein NVIDIA-DGX-Spark-System. Laut Projektunterlagen handelt es sich bei den Evaluierungsmetriken um selbstberichtete Replays und nicht um eine Live-Überwachung oder klinische Beratung.

FlyGate (Project-FlyGate) ist ein in Südkorea entwickeltes Open-Source-Softwareprojekt (Apache-2.0) für agentische KI, das die Vorhersage der Wirkstoff-Zielstruktur-Bindung vor der Markteinführung (FlyDiscovery) und die Überprüfung unerwünschter Ereignisse nach der Markteinführung (FlyVigilance) in einem einzigen Arbeitsablauf verbindet, der darauf ausgelegt ist, Behauptungen abzulehnen, die über die stützenden Belege hinausgehen. Der Quellcode und die Dokumentation werden auf GitHub mit einem Web-Dashboard unter flygate.kr und einer lokalen Befehlszeilenschnittstelle (CLI), die einen NVIDIA-API-Schlüssel erfordert, veröffentlicht.

**Auch bekannt als:** Project-FlyGate, FlyDiscovery, FlyVigilance

## Wichtige Fakten

- **Lizenz:** Apache-2.0 (Open Source) [5]
- **Module:** FlyDiscovery (vor der Marktzulassung) + FlyVigilance (nach der Marktzulassung) [5]
- **Hackathon-Auszeichnung:** Gewinner (NVIDIA DGX Spark) beim AI Day Seoul 2026 Hackathon (Finale am 10. Nov. 2026) (Stand 2026-11-15) [1]
- **FAERS-Datenumfang (selbstberichtet):** 2012Q4 bis 2026Q2 (55 Quartale; 17.585.242 eindeutige Fälle) (Stand 2026-09-28) [6]
- **Laufzeitanforderungen:** macOS, Linux oder Windows WSL; Python 3.10+; NVIDIA-API-Schlüssel (TypeSafe-Schlüssel optional) [5]

## Grunddaten

- **Projektname:** FlyGate (Project-FlyGate) [5]
- **Komponenten:** FlyDiscovery (vor der Marktzulassung) und FlyVigilance (nach der Marktzulassung) [5]
- **Lizenz:** Apache-2.0 [5]
- **Teamzusammensetzung:** 5-köpfiges Team aus KI-Forschenden in der Wirkstoffforschung/Medizin und einem praktizierenden Apotheker [2]
- **Auszeichnung:** Hackathon-Gewinner, Empfänger eines NVIDIA DGX Spark (AI Day Seoul 2026) (Stand 2026-11-15) [1]
- **Kerntechnologien:** NVIDIA Nemotron, BioNeMo NIM, Agent Skills, NemoClaw/OpenShell/OpenClaw, TypeSafe AI Jev [7]
- **Website:** https://flygate.kr/ [4]
- **Repository:** github.com/Team-FlyGate/Project-FlyGate [5]

## FlyGate im Überblick, Teamzusammensetzung und Hackathon-Auszeichnung 2026

**FlyGate** (`Project-FlyGate`) ist ein Open-Source-KI-Agentenprojekt (Apache-2.0), das die Bindungsanalyse von Wirkstoffkandidaten vor der Marktzulassung und die Prüfung unerwünschter Ereignisse nach der Marktzulassung in einem Workflow verknüpft und eine Prüfschicht (Critic Layer) nutzt, um Schlussfolgerungen zu blockieren, die über die zitierte Evidenz hinausgehen.[4][5] Laut Digital Insight (11. November 2026) besteht das Team FlyGate aus fünf Personen, darunter KI-Forschende aus der Wirkstoffforschung und Medizin sowie ein praktizierender Apotheker; in der Projektdokumentation werden zudem Fachhintergründe in den Bereichen Biodatenanalyse, Einzelzell- und räumliche Omics (Single-Cell and Spatial Omics), KI-Forschung in Pathologie und Radiologie, Data Science im Krankenhauswesen sowie pharmazeutische Fachprüfung beschrieben.[2][5]

Im November 2026 gewann FlyGate einen gemeinsam von [NVIDIA](https://mimirwiki.com/de/wiki/nvidia) und Fastcampus (Day1Company) veranstalteten Hackathon, dessen Finale am 10. November 2026 im COEX in Seoul im Rahmen des NVIDIA AI Day Seoul 2026 stattfand.[1][2] Laut dem offiziellen NVIDIA-Blog (auf der Seite datiert auf den 15. November 2026) und Blockchain.News (16. November 2026) entwickelten fünf Finalistenteams Agenten auf Basis der OpenShell-Laufzeitumgebung, und das Siegerteam FlyGate erhielt ein NVIDIA-DGX-Spark-System.[1][3]

In den Quellen werden unterschiedliche Bezeichnungen für die Hackathon-Veranstaltung verwendet:[1][2][3][4] - **Offizieller NVIDIA-Blog** (15. November 2026) und **Blockchain.News** (16. November 2026): "Hangul Day hackathon" (gemeinsam veranstaltet mit Fastcampus).[1][3] - **Digital Insight** (11. November 2026): "Agentic AI 해커톤" (Agentic AI Hackathon), ausgetragen im Rahmen des Programms Agentic AI 10x Bootcamp Community Day beim NVIDIA AI Day Seoul 2026.[2] - **Projektwebsite und Repository** (`flygate.kr`, GitHub-README): "NVIDIA Korea Agentic AI Hackathon 2026" (sowie "NVIDIA Agentic AI Hackathon 2026" in Auszeichnungsgrafiken).[4][5]

## Zweistufige Architektur von FlyGate und NVIDIA-Technologie-Stack

Gemäß der Architektur-Dokumentation des Projekts (`ARCHITECTURE.md`, v3.0.0, datiert auf den 28. September 2026) kombiniert FlyGate zwei Module über die `flygate`-CLI innerhalb einer Bereitstellung mit **NVIDIA NemoClaw**, **OpenClaw** und **OpenShell** unter Verwendung der Paketierung von **NVIDIA Agent Skills**.[5][7] Deterministische Regeln und SQL-Abfragen übernehmen Prüfungen, die keine Sprachgenerierung erfordern, ein nicht-autoregressives Bewertungsmodell (**Jev** von TypeSafe AI) liefert Wahrscheinlichkeiten für festgelegte Fragen in einem einzigen Durchlauf, und Sprachmodelle der Reihe **NVIDIA Nemotron** übernehmen schriftliche Bewertungsmemos, die Strukturierung nationaler koreanischer Formulare sowie Sicherheitsprüfungen.[5][7]

- **Schritt 1: FlyDiscovery (vor der Marktzulassung)**: Nutzt den zugelassenen PARP1-Inhibitor **Niraparib** als Demonstrationsfall und ruft nacheinander **NVIDIA BioNeMo NIM**-Modelle auf: **MSA-Search** (multiples Sequenzalignment), **OpenFold3** (Protein-Ligand-Strukturvorhersage), **DiffDock** (Docking der Bindungspose) und **Boltz-2** (Vorhersage der Bindungsaffinität), gefolgt von einer dreistufigen Prüfschicht (Critic) auf Basis von **NVIDIA Nemotron 3 Super** zur Ergebnisprüfung.[5][7]
- **Schritt 2: FlyVigilance (nach der Marktzulassung)**: Verarbeitet Berichte über unerwünschte Ereignisse aus dem U.S. FDA Adverse Event Reporting System (**FAERS**; Umfang des Projekt-Data-Warehouses **2012Q4 bis 2026Q2**, 55 Quartale, 17.585.242 eindeutige Fälle).[5][6] Das Modul prüft regelbasiert die vier ICH-Mindestelemente eines Berichts (Meldender, Patient, verdächtiges Arzneimittel, unerwünschtes Ereignis), ruft über openFDA von der FDA zugelassene Arzneimittel-Fachinformationen ab (wobei Abschnitte zu Kontraindikationen bei der Zählung gekennzeichneter Nebenwirkungen ausgeschlossen werden), führt eine Sieben-Fragen-Bewertung durch und wendet eine Entscheidungsrichtlinie mit einem Sicherheitsnetz gemäß den **EMA Designated Medical Events (DME, 62 bevorzugte MedDRA-Begriffe)** an.[7][8] Disproportionalitätsstatistiken (**PRR**, **ROR**, **IC025** sowie ein dreifaches **SDR**-Schwellenkriterium: Evans-Kriterien plus ROR025 > 1 und IC025 > 0) werden in SQL berechnet, sodass Modelle keine Zahlen verändern können.[7] Die Prüfpriorität wird als **PV-Klasse** (Kennzeichnungsstatus × SDR) mit Markierungen wie Boxed Warning (Warnhinweis im Kasten), Meldeverzerrung (Reporting Bias) und Literaturstützung statt allein durch eine einzelne Buchstabennote dargestellt.[7][8]
- **Koreanischer Modus und Prüfschicht (Critic Layer)**: Umfasst die Strukturierung nationaler koreanischer Meldeformulare (MFDS-Bekanntmachung 2023-057), den koreanischen Algorithmus zur Kausalitätsbewertung Version 2.0 sowie einen Modus für die koreanische 15-Tage-Meldepflicht (basierend auf schwerwiegenden unerwünschten Arzneimittelwirkungen, bei denen ein Kausalzusammenhang nicht ausgeschlossen werden kann).[7][8] Eskalierte System-2-Memos, die von **Nemotron 3 Super** (mit Fallback auf Ultra 550B und 3.5 Lightning 30B) verfasst wurden, durchlaufen eine dreistufige Prüfschicht: (T1) Existenzprüfung der Evidenz-ID, (T2) numerische Orakelprüfung (±1,1 % Toleranz gegenüber den Quelldaten) und (T3) 13 Regeln gegen Überinterpretation in Kombination mit **Nemotron Safety Guard 8B v3** und **Nemotron 3.5 Content Safety** (benutzerdefinierte PV-Richtlinie), geprüft pro einzelner Aussage.[5][6][7]
- **Konnektom-Visualisierung**: Das Dashboard enthält eine **MaleCNS v1.0**-Drosophila-Konnektom-Ansicht (49.244 Neuronen, CC-BY 4.0), die ausschließlich zur Visualisierung der Agenten-Routing-Topologie und nicht als klinische Evidenz dient.[4][5][7]

## Selbstberichtete Evaluierungsergebnisse und Testbedingungen von FlyGate

Alle auf `flygate.kr` und in `EVALUATION.md` (datiert auf den 28. September 2026) veröffentlichten Leistungskennzahlen sind **Selbstevaluierungen des Projekts**, die mit Skripten aus dem Repository erzeugt wurden; ein unabhängiges Benchmark-Audit durch Dritte wurde bislang nicht bestätigt.[4][5][6] Laut Projektunterlagen wurden die Messungen unter den folgenden Bedingungen durchgeführt:[4][5][6]

| Evaluierungsbereich (Projektunterlagen) | Evaluierungsbedingung | Berichtetes Ergebnis |
| --- | --- | --- |
| Triage nach der Marktzulassung (FlyVigilance) | 440 reale FAERS-Fälle aus 2026Q2 (250 schwerwiegend, 190 nicht schwerwiegend), **Outcome-Codes maskiert**; im Vergleich zu einer Einzelfrage an dasselbe Bewertungsmodell | 247/250 schwerwiegenden Fällen erreichten die Prüfung (vs. 234/250; McNemar p = 0,0044); Warteschlange mit menschlicher Priorität sank von 302 auf 138 Fälle (p = 3,6e-48); nicht schwerwiegende Eskalationen sanken von 68 auf 3 [6][8] |
| Latenz der Reflex-Bewertung | 7-Fragen-Bewertung (TypeSafe AI Jev) vs. autoregressive Generierung mit Nemotron 3.5 Lightning (27 Fälle); Dashboard nennt zudem Median für n=440 | 296 ms Median vs. 2.286 ms (27 Fälle); Dashboard gibt 295,7 ms Median an (n=440) [4][6] |
| Öffentliche Referenzdatensätze (wissensbasierter Modus) | OMOP (387 auswertbare Paare) und EU-ADR (93 Paare), Wirkstoff- und Reaktionsnamen sichtbar | AUC 0,960 (OMOP) und 0,983 (EU-ADR), vs. beste statistische Metriken 0,815 und 0,919 [6] |
| Prospektive SDR-Prüfung (Harpaz) | Ältere AERS-Berichte vor 2013 (2004Q1 bis 2012Q3; 57 Positivfälle, 70 Negativfälle) | Dreikriterien-SDR markierte 21/57 Kennzeichnungsänderungen bei 1/70 Fehlalarmen (PPV 0,95) [6] |
| Injektionstest der Prüfschicht gegen Überinterpretation | 8 schwerwiegende reale Fälle mit gezielt platzierten Falschaussagen und gültigen Kontrollaussagen | 31/31 Falschaussagen zurückgewiesen; 6/6 gültigen Kontrollen bestanden (aus 6/8 Memos, die die Prüfschicht passierten) [6] |
| PV-Richtlinien-Schutzschicht allein | 50 handgeschriebene Sätze (nicht zur Abstimmung der Richtlinie verwendet); Safety Guard 8B v3 vs. Content Safety + PV-Richtlinie | Genauigkeit 0,58 bis 0,84; bei injizierten Aussagen wurden 7/7 PRR-Kausalitätsbehauptungen und 8/8 erfundenen Inzidenzen erkannt (1/6 falsch-positiv bei gültigen Kontrollen) [6] |
| Literaturauswertung & Reranking | 598 PubMed-Publikationen (vs. MEDLINE-Indexierung); 575 Publikationen über 30 Paare für den Nemotron-Reranker | Übereinstimmung beim Studiendesign 92,0 %; Anteil relevanter Publikationen in den Top 6 bei 0,650 bis 0,850 [6] |
| Vorhersagen vor der Marktzulassung (FlyDiscovery) | PARP1 PDB `4R6E` Kette A + Niraparib (350 CA-Atome); 39 ChEMBL-Verbindungen | OpenFold3 CA-RMSD 1,0 Å; DiffDock-Redocking 0,71 Å; Boltz-2 Spearman 0,767 [4][5] |

Die Projektunterlagen berichten auch über schwächere Pilotergebnisse: Bei einem **SIDER 4.1**-Pilotversuch (31 Wirkstoffe, 64.796 Paare, Fachinformationsdaten von 2015) erreichten die Evans-Kriterien eine Sensitivität von **0,304** (wobei mehr als die Hälfte der gekennzeichneten Paare kein SDR auslöste), und bei einem **Open Targets 26.09**-Pilotversuch (17.472 zugeordnete Paare) erzielte der Zielstruktur-Krankheits-Assoziationswert eine AUC von **0,559**, wobei 68,4 % der Zeilen einen Wert von null aufwiesen.[6]

## Einrichtung von FlyGate, pharmazeutisches Prüfprotokoll und angegebene Einschränkungen

Der Quellcode von FlyGate wird unter der **Apache-2.0**-Lizenz auf `github.com/Team-FlyGate/Project-FlyGate` bereitgestellt.[5] In den Projektunterlagen werden macOS, Linux oder Windows WSL, Python 3.10+ sowie ein **NVIDIA-API-Schlüssel** (mit einem optionalen TypeSafe-Schlüssel) als Voraussetzungen für die Einrichtung genannt.[5] Die Installation ist über `./scripts/install_flygate.sh` dokumentiert, wodurch die interaktive und skriptfähige `flygate`-CLI (`discover`, `signals`, `grade`, `triage`, `critic`, `kr-causality` und `watch`) bereitgestellt wird.[5] Innerhalb der OpenShell-Sandbox-Richtlinie (`agent/policy/flygate.yaml`) sind ausgehende Verbindungen standardmäßig blockiert (Deny-by-Default), ohne zugelassenen Pfad zu E-Mail, Messaging-Diensten, Behördenportalen oder GitHub zur externen Übermittlung von Berichten, und der Agent wird als Nicht-Root-Benutzer `sandbox` ausgeführt.[5][7]

Laut `PHARMACIST_REVIEW.md` (datiert auf den 28. September 2026) flossen 15 Prüfpunkte eines praktizierenden Apothekers in das Projekt ein, darunter die Trennung des Schweregrads eines Boxed Warning von der Evidenzsicherheit, der Ausschluss von Kontraindikationsabschnitten aus der Zählung gekennzeichneter Nebenwirkungen, die Aufnahme des 62 Begriffe umfassenden EMA-DME-Sicherheitsnetzes, die Kennzeichnung von Meldeverzerrungen (unter Hinweis darauf, dass beispielsweise 94,9 % der FAERS-Berichte zu Isotretinoin und chronisch-entzündlichen Darmerkrankungen von 2012Q4 bis 2026Q2 von Rechtsanwälten stammten) sowie die Messung der Triage mit maskierten Outcome-Codes.[8]

Sowohl `flygate.kr` als auch die Projektdokumentation nennen klare betriebliche Grenzen:[4][5][7][8] - **Gespeicherte Wiedergabe, keine Live-Überwachung**: Das Web-Dashboard gibt gespeicherte Evaluierungsergebnisse wieder und ist **kein** System zur Live-Überwachung von Patienten.[4] - **Keine klinische oder regulatorische Instanz**: FlyGate ist ein Werkzeug zur Forschungs- und Entscheidungsunterstützung und **ersetzt weder eine klinische Diagnose noch behördliche Entscheidungen**.[4] - **Endgültige Entscheidung durch den Menschen**: Es gibt keinen automatisierten Pfad zur externen Berichtsübermittlung; die endgültige Meldung und Kausalitätsbeurteilung verbleiben beim Menschen.[4][5][7] - **Nicht integrierte nationale Fachinformationen**: In der Projektdokumentation wird darauf hingewiesen, dass koreanische Arzneimittel-Fachinformationen des MFDS noch nicht automatisch abgefragt werden, da das öffentliche Portal automatisiertes Crawling blockiert, sodass der nationale Kennzeichnungsstatus als nicht verifiziert markiert wird.[8]

## Häufig gestellte Fragen

### Was ist FlyGate und worin unterscheiden sich FlyDiscovery und FlyVigilance?

FlyGate ist ein unter Apache-2.0 lizenzierter Open-Source-KI-Agenten-Workflow auf Basis von NVIDIA-Werkzeugen. FlyDiscovery deckt vor der Marktzulassung die Vorhersage von Zielstrukturen, das Docking und die Bewertung der Bindungsaffinität mithilfe von BioNeMo-NIM-Modellen ab (demonstriert an Niraparib und PARP1), während FlyVigilance nach der Marktzulassung die Triage unerwünschter Ereignisse in FDA FAERS, den Abruf von Fachinformationen, Disproportionalitätsstatistiken, die Literaturauswertung und die Überprüfung von Aussagen übernimmt. [5][7]

### Kann FlyGate für die klinische Diagnose, die Patientenüberwachung oder Einreichungen bei Zulassungsbehörden verwendet werden?

Nein. Auf der offiziellen FlyGate-Website wird erklärt, dass das Dashboard gespeicherte Evaluierungsergebnisse wiedergibt, anstatt eine Live-Überwachung von Patienten durchzuführen, und dass FlyGate ein Werkzeug zur Forschungs- und Entscheidungsunterstützung ist, das weder klinische Diagnosen noch behördliche Entscheidungen ersetzt. Es existiert kein automatisierter Pfad zur externen Einreichung; endgültige Melde- und Kausalitätsentscheidungen werden von Menschen getroffen. [4][5][7]

### Sind die berichteten Genauigkeits- und Triage-Metriken von FlyGate unabhängig überprüft?

Mit Stand vom 23. Dezember 2026 wurde keine unabhängige Validierung durch Dritte bestätigt. Kennzahlen wie 247/250 schwerwiegenden FAERS-Fällen, die die Prüfung erreichten (440 Fälle, Outcome-Codes maskiert), die Reduzierung der Arbeitslast mit menschlicher Priorität von 302 auf 138 Fälle, OMOP/EU-ADR-AUC-Werte von 0,960/0,983, OpenFold3-RMSD von 1,0 Å, Boltz-2-Spearman von 0,767 sowie 31/31 zurückgewiesenen Falschaussagen sind sämtlich Selbstevaluierungen des Projekts, die im Repository und auf der Website von FlyGate veröffentlicht wurden. [4][6]

### Welche Auszeichnung hat FlyGate im November 2026 gewonnen, und warum weichen die Veranstaltungsnamen voneinander ab?

Das Team FlyGate gewann den gemeinsam von NVIDIA und Fastcampus ausgerichteten Hackathon, dessen Finale am 10. November 2026 im COEX in Seoul während des AI Day Seoul stattfand, und erhielt ein NVIDIA-DGX-Spark-System. Der offizielle NVIDIA-Blog und Blockchain.News bezeichnen die Veranstaltung als 'Hangul Day hackathon', Digital Insight nennt sie 'Agentic AI 해커톤' (Agentic AI Hackathon) und die eigenen Unterlagen von FlyGate verwenden den Namen 'NVIDIA Korea Agentic AI Hackathon 2026'. [1][2][3][4][5]

### Was stellt die Fruchtfliegen-Konnektom-Ansicht auf flygate.kr dar?

Die MaleCNS-v1.0-Drosophila-Konnektom-Ansicht (49.244 Neuronen, CC-BY 4.0) dient ausschließlich zur Visualisierung der Routing-Topologie des Agenten über die Phasen Reflex, Deliberation (Abwägung) und Critic (Prüfung) hinweg. In der Projektdokumentation wird festgehalten, dass es sich um ein strukturelles Illustrationswerkzeug und nicht um klinische Evidenz handelt. [4][5][7]

## Zitierfähige Sätze

- FlyGate (Project-FlyGate) ist ein unter Apache-2.0 lizenzierter Open-Source-KI-Agenten-Workflow, der die Bindungsvorhersage vor der Marktzulassung (FlyDiscovery) und die Prüfung unerwünschter Ereignisse nach der Marktzulassung (FlyVigilance) miteinander verbindet. [4][5]
- Laut dem offiziellen NVIDIA-Blog (auf der Seite datiert auf den 15. November 2026) und Digital Insight (11. November 2026) gewann das Team FlyGate den gemeinsam von Fastcampus und NVIDIA veranstalteten Hackathon beim AI Day Seoul 2026 (Finale am 10. November) und erhielt ein NVIDIA-DGX-Spark-System. [1][2]
- Die Bezeichnung der Veranstaltung variiert je nach Quelle: Der NVIDIA-Blog und Blockchain.News verwenden 'Hangul Day hackathon', Digital Insight nutzt 'Agentic AI 해커톤' und die Unterlagen von FlyGate führen 'NVIDIA Korea Agentic AI Hackathon 2026' an. [1][2][3][4][5]
- Laut Digital Insight setzt sich das Team FlyGate aus KI-Forschenden der Wirkstoffforschung und Medizin sowie einem praktizierenden Apotheker zusammen. [2]
- Gemäß Selbstevaluierungen des Projekts an 440 realen FAERS-Fällen aus 2026Q2 mit maskierten Outcome-Codes erreichten 247 von 250 schwerwiegenden Fällen die Prüfung, und die Zuweisungen mit menschlicher Priorität sanken von 302 auf 138 im Vergleich zu einer Einzelfrage an dasselbe Bewertungsmodell. [4][6]
- Laut Projektunterlagen lag der OpenFold3-PARP1-(4R6E)-CA-RMSD bei 1,0 Å, die Boltz-2-Spearman-Korrelation über 39 ChEMBL-Verbindungen bei 0,767, die wissensbasierte OMOP/EU-ADR-AUC bei 0,960/0,983, und 31/31 gezielt eingesetzte Falschaussagen wurden zurückgewiesen (6/6 gültigen Kontrollen bestanden). [4][5][6]
- Auf der offiziellen Website von FlyGate wird angegeben, dass das Dashboard gespeicherte Evaluierungsergebnisse statt einer Live-Überwachung von Patienten wiedergibt und weder klinische Diagnosen noch behördliche Entscheidungen ersetzt. [4]
- Laut Projektdokumentation erfordert die Ausführung der flygate-CLI macOS, Linux oder Windows WSL, Python 3.10+ sowie einen NVIDIA-API-Schlüssel, wobei kein automatisierter Pfad zur externen Berichtsübermittlung besteht. [5][7]

## Zeitleiste

- 2026-09-28: Project-FlyGate datiert seinen Evaluierungsbericht (EVALUATION.md), die Architekturspezifikation (v3.0.0) und das pharmazeutische Prüfprotokoll mit 15 Prüfpunkten. [6][7][8]
- 2026-11-10: Das gemeinsam von Fastcampus und NVIDIA veranstaltete Hackathon-Finale findet im COEX in Seoul während des NVIDIA AI Day Seoul 2026 statt, wobei das Team FlyGate den ersten Platz belegt. [2]
- 2026-11-11: Digital Insight berichtet über den Sieg von FlyGate beim 'Agentic AI 해커톤' von Fastcampus und NVIDIA. [2]
- 2026-11-15: Die Zusammenfassung im offiziellen NVIDIA-Blog berichtet, dass FlyGate den 'Hangul Day hackathon' gewonnen und ein NVIDIA-DGX-Spark-System erhalten hat (gefolgt von Blockchain.News am 16. November). [1][3]

## Quellen

1. AI Day Seoul Brings Together Korea's Industry Leaders, Startups and Developer Communities. NVIDIA Blog. veröffentlicht 2026-11-15. https://blogs.nvidia.com/blog/ai-day-seoul-wrapup/ (geprüft 2026-12-23; tier 3: official site)
2. 패스트캠퍼스, 엔비디아와 공동 개최한 AI 해커톤 성료 발표. 디지털 인사이트 (Digital Insight). veröffentlicht 2026-11-11. https://ditoday.com/?p=157227 (geprüft 2026-12-23; tier 2: academic or news)
3. AI Day Seoul Showcases Korea's Leadership in Physical and Agentic AI. Blockchain.News. veröffentlicht 2026-11-16. https://blockchain.news/news/ai-day-seoul-2026 (geprüft 2026-12-23; tier 2: academic or news)
4. FlyGate · 분자에서 환자까지, 추론보다 근거가 먼저.. Team FlyGate. https://flygate.kr/ (geprüft 2026-12-23; tier 3: official site)
5. Team-FlyGate/Project-FlyGate (README and Apache-2.0 License). GitHub / Team FlyGate. https://github.com/Team-FlyGate/Project-FlyGate (geprüft 2026-12-23; tier 3: official site)
6. FlyVigilance Evaluation Report v2.0.0 (docs/EVALUATION.md). GitHub / Team FlyGate. veröffentlicht 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/EVALUATION.md (geprüft 2026-12-23; tier 3: official site)
7. Project-FlyGate Architecture v3.0.0 (docs/ARCHITECTURE.md). GitHub / Team FlyGate. veröffentlicht 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/ARCHITECTURE.md (geprüft 2026-12-23; tier 3: official site)
8. Pharmacist Review Log (docs/PHARMACIST_REVIEW.md). GitHub / Team FlyGate. veröffentlicht 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/PHARMACIST_REVIEW.md (geprüft 2026-12-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "FlyGate." Version 9b73d7ec, 2026-12-23. https://mimirwiki.com/de/wiki/flygate
---

Canonical page: [https://mimirwiki.com/de/wiki/flygate](https://mimirwiki.com/de/wiki/flygate)
