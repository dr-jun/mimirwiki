---
title: "RepurAgent"
subtitle: "Menschlich überwachtes Multi-Agenten-KI-System für die computergestützte Forschung zum Drug Repurposing"
canonical_url: https://mimirwiki.com/de/wiki/repuragent
language: de
page_class: entity
revision_sha256: 9e79e545328269c5862745757e1264df7fd2429574b8775fd10be6e8a7012242
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/repuragent.md
  txt: https://mimirwiki.com/de/wiki/repuragent.txt
  json: https://mimirwiki.com/de/wiki/repuragent.json
  jsonld: https://mimirwiki.com/de/wiki/repuragent.jsonld
translations:
  en: https://mimirwiki.com/wiki/repuragent
  ko: https://mimirwiki.com/ko/wiki/repuragent
  ja: https://mimirwiki.com/ja/wiki/repuragent
  zh: https://mimirwiki.com/zh/wiki/repuragent
  es: https://mimirwiki.com/es/wiki/repuragent
  fr: https://mimirwiki.com/fr/wiki/repuragent
  pt: https://mimirwiki.com/pt/wiki/repuragent
  ru: https://mimirwiki.com/ru/wiki/repuragent
  it: https://mimirwiki.com/it/wiki/repuragent
  hi: https://mimirwiki.com/hi/wiki/repuragent
  ar: https://mimirwiki.com/ar/wiki/repuragent
---

> Canonical page: [https://mimirwiki.com/de/wiki/repuragent](https://mimirwiki.com/de/wiki/repuragent)

# RepurAgent

> RepurAgent ist ein quelloffenes, nach dem Human-in-the-Loop-Prinzip arbeitendes Multi-Agenten-KI-Framework, das von der Universität Uppsala und Partnern aus dem REMEDi4ALL-Konsortium für die Forschung zum Drug Repurposing entwickelt wurde. Es ist in einem bioRxiv-Preprint (aktuelle Version 2 vom 13. August 2026) ohne bestätigte Nature-Publikation dokumentiert; die berichteten Ergebnisse zu Leukämie, COVID-19 und seltenen Erkrankungen stellen von den Forschenden berichtete computergestützte und retrospektive Auswertungen dar und keine bestätigten klinischen Behandlungen.

RepurAgent (in seinem Quellcode-Repository auch Repuragent geschrieben) ist ein hierarchisches, von Menschen überwachtes Multi-Agenten-KI-System, das entwickelt wurde, um die computergestützte Forschung zum Drug Repurposing von der Hypothesengenerierung bis zur experimentellen Analyse zu unterstützen. Entwickelt von Forschenden der Forschungsgruppe für Pharmazeutische Bioinformatik (Pharmaceutical Bioinformatics Research Group) der Universität Uppsala und kooperierenden europäischen Institutionen innerhalb des EU-finanzierten Konsortiums REMEDi4ALL, kombiniert das System einen Planungsagenten und einen Überwachungsagenten mit vier spezialisierten Subagenten für Recherche, Vorhersage, Datenanalyse und Berichterstattung. Mit Stand vom 23. Dezember 2026 ist das Projekt in einem bioRxiv-Preprint dokumentiert (Version 1 veröffentlicht am 22. April 2026; Version 2 veröffentlicht am 13. August 2026), ohne bestätigte Veröffentlichung in einer begutachteten Fachzeitschrift. Seine lokale Einzelbenutzer-Codebasis wird auf GitHub unter der MIT-Lizenz verbreitet, während das zugehörige Web-Repository keine Lizenzdatei enthält.

**Auch bekannt als:** Repuragent, Drug Repurposing Agentic System, 레퍼에이전트

## Wichtige Fakten

- **Preprint-DOI:** 10.64898/2026.04.20.719538 (bioRxiv v1 & v2) [1]
- **Aktuelle Preprint-Version:** v2 (veröffentlicht am 13.08.2026) [1]
- **Lizenz des lokalen Repositorys:** MIT-Lizenz (pharmbio/repuragent) [5]
- **Lizenz des Web-Repositorys:** Keine Lizenzdatei vorhanden (pharmbio/repuragent-web) (Stand 2026-12-23) [6]

## Grunddaten

- **Entwickler:** Pharmaceutical Bioinformatics Research Group (Universität Uppsala) und Partner von REMEDi4ALL [2]
- **Preprint-Status:** bioRxiv-Preprint (v1: 22.04.2026; v2: 13.08.2026); keine begutachtete Publikation bestätigt [1]
- **Korrespondierender Autor:** Ola Spjuth (Universität Uppsala) [2]
- **Architektur:** Planungs-, Supervisor- und 4 Subagenten (Recherche, Vorhersage, Daten, Bericht) [1]
- **Lizenz der lokalen Codebasis:** MIT-Lizenz (Copyright 2026 pharmb.io) [5]
- **Lizenz der Web-Codebasis:** Keine erkannt [6]
- **Konsortialkontext:** REMEDi4ALL (Horizont-Europa-Fördernummer 101057442) [1]
- **Gehostete Infrastruktur:** SciLifeLab Serve (manuelle Kontofreischaltung erforderlich) [4]

## Überblick und Forschungskontext von RepurAgent

RepurAgent wurde von einem institutionsübergreifenden Forschungsteam unter der Leitung des Fachbereichs Pharmazeutische Biowissenschaften (Department of Pharmaceutical Biosciences) und des Science for Life Laboratory (SciLifeLab) an der Universität Uppsala gemeinsam mit Forschenden des Karolinska Institutet, des Chemical Biology Consortium Sweden, des Fraunhofer ITMP, der Universität Helsinki (FIMM), der Universitätsmedizin Göttingen und der Pixl Bio AB entwickelt.[1][2] SciLifeLab ist eine schwedische nationale Forschungsinfrastruktur für Biowissenschaften, die 2010 vom Karolinska Institutet, der Königlichen Technischen Hochschule (KTH Royal Institute of Technology), der Universität Stockholm und der Universität Uppsala gegründet wurde.[8] Das Projekt stützt sich auf Werkzeuge, Daten und Standardarbeitsanweisungen (Standard Operating Procedures, SOPs), die im Rahmen von REMEDi4ALL entwickelt wurden, einer EU-geförderten Plattform für Drug Repurposing, die über Horizont Europa (Fördernummer 101057442) unterstützt wird.[1][7]

In der Erklärung zu Interessenkonflikten beider bioRxiv-Preprints geben zwei Autoren (Jordi Carreras Puigvert und Ola Spjuth) Eigentumsanteile an der Pixl Bio AB an.[1][2] In der Projektdokumentation wird RepurAgent als Proof-of-Concept-Framework beschrieben, das mehrstufige computergestützte Arbeitsabläufe unter menschlicher Aufsicht (Human-in-the-Loop) orchestrieren soll, anstatt menschliche Wissenschaftler zu ersetzen oder als autonomes Modell zur Wirkstoffentdeckung zu agieren.[1][4]

## Multi-Agenten-Architektur von RepurAgent und Neuerungen in Version 2

Laut den bioRxiv-Preprints und der README-Datei des GitHub-Repositorys nutzt RepurAgent einen hierarchischen Multi-Agenten-Entwurf, der einen Planungsagenten, einen Supervisor-Agenten und vier spezialisierte Subagenten umfasst.[1][4]

| Komponente | Dokumentierte Rolle |
| --- | --- |
| Planungsagent (Planning agent) | Zerlegt Anfragen anhand von SOPs, Fachliteratur und früheren Episoden in ausführbare Arbeitsabläufe |
| Supervisor-Agent (Supervisor agent) | Erstellt Schrittanweisungen, delegiert Aufgaben an Subagenten, prüft Ergebnisse und verfolgt `plan.md` |
| Rechercheagent (Research agent) | Führt Literaturrecherchen, SOP-Abfragen, Auflösungen von Krankheits-IDs und Analysen in Wissensgraphen durch (OpenTargets, ChEMBL, UniProt, Reactome, KEGG, GWAS) |
| Vorhersageagent (Prediction agent) | Führt vortrainierte CPSign-ADMET-Modelle aus (CYP-Hemmung, hERG, Ames, P-gp, PAMPA, BBB, Löslichkeit, Lipophilie) |
| Datenagent (Data agent) | Prüft hochgeladene Tabellen, bewertet und ordnet Kandidaten nach Rangfolge, führt statistische Berechnungen durch und erstellt Diagramme |
| Berichtsagent (Report agent) | Stellt die Ergebnisse eines Durchlaufs zu einer evidenzverknüpften Abschlusszusammenfassung zusammen |

Aus der README-Datei geht hervor, dass mit Version 2 eine dateibasierte Planverfolgung (`plan.md`), ein persistenter Aufgabenmonitor in der Benutzeroberfläche, eine Kontextisolierung zwischen dem Supervisor und den Subagenten sowie ein kombinierter (Ensemble-)SOP-Abrufmechanismus eingeführt wurden, der BM25 mit einer dichten ParentDocument-Suche über 11 SOP-Dokumente von REMEDi4ALL hinweg verbindet (erweitert gegenüber zuvor 4).[4] Das episodische Gedächtnis speichert erfolgreiche Pläne nur dann, wenn Nutzende ausdrücklich "Remember this plan" auswählen, und der Konversationszustand wird per Checkpointing in SQLite gesichert.[4] Die gehostete Mehrbenutzer-Webinstanz läuft auf SciLifeLab Serve und erfordert eine manuelle Kontofreischaltung, während die lokale Einzelplatzanwendung über Docker oder Python 3.12+ mit einem OpenAI-API-Schlüssel und einer Java Runtime Environment (für CPSign) betrieben wird.[4]

## Von den Forschenden berichtete Fallstudien zu RepurAgent (Preprint-Versionen 1 und 2)

Beide bioRxiv-Preprints berichten über Auswertungen in drei Krankheitsszenarien, wobei Aussagen überarbeitet und Kennzahlen zwischen Version 1 (veröffentlicht am 22. April 2026) und Version 2 (veröffentlicht am 13. August 2026) aktualisiert wurden.[1][2] Alle nachfolgenden Zahlen sind von den Forschenden berichtete computergestützte, retrospektive oder durch Fachleute bewertete Ergebnisse aus den Preprints und stellen keine bestätigte klinische Wirksamkeit oder zugelassene Behandlungen dar.[1][2]

- **Akute myeloische Leukämie (AML):** In Version 1 (ebenso gespiegelt auf der Publikationsseite der Arbeitsgruppe in Uppsala) berichteten die Forschenden, innerhalb von 60 Minuten bis zu 97 % der von Google Co-Scientist identifizierten krankheitsrelevanten Signalwege reproduziert zu haben.[2][3] In Version 2 wurde diese Zusammenfassung im Abstract durch eine verblindete Expertenbewertung ersetzt, der zufolge RepurAgent neuartigere und mechanistisch plausiblere Kandidaten hervorbrachte als ein einfaches Sprachmodell (Vanilla-LLM) als Vergleichsbasis.[1]
- **Antivirales COVID-19-Screening (retrospektiv):** Die Forschenden berichteten über eine adaptive experimentelle Zusammenarbeit, bei der Wirkstoffe ohne vordefinierte Schwellenwerte priorisiert und bei der manuellen Prüfung übersehene Störfaktoren (Confounder) markiert wurden; der AUC-ROC-Wert wurde in Version 1 mit bis zu 0,98 und in Version 2 mit bis zu 0,99 angegeben.[1][2]
- **Multiple Sulfatase-Defizienz (MSD):** Aus einem Datensatz von 5.000 Verbindungen priorisierten die Forschenden laut Bericht 82 Kandidaten mit hoher Konfidenz in Version 1 und 81 in Version 2, die als durch Fachexperten bestätigt beschrieben wurden.[1][2]

In den Revisionsfußnoten zu Version 2 schränkten die Autoren ihre Aussagen ausdrücklich ein, entfernten Formulierungen, die eine vollständig autonome Wirkstoffentdeckung nahelegten, und stellten klar, dass mehrere Evaluierungsendpunkte als Näherungsgrößen (Proxys) und nicht als Nachweis einer klinischen Translation dienen.[1]

## Publikationsstatus, Lizenzierung und offene Punkte von RepurAgent

Mit Stand vom 23. Dezember 2026 ist der primäre, durch direkten Zugriff bestätigte wissenschaftliche Nachweis zu RepurAgent der bioRxiv-Preprint `10.64898/2026.04.20.719538` (Version 1 veröffentlicht am 22. April 2026; Version 2 veröffentlicht am 13. August 2026), den bioRxiv unter der Lizenz CC-BY 4.0 International führt.[1][2] Bei Quellenprüfungen am 23. Dezember 2026 konnte kein begutachteter Fachartikel in einer Nature-Zeitschrift und kein Nature-DOI bestätigt werden; daher stützt sich dieser Eintrag ausschließlich auf die bioRxiv-Preprints und die Repository-Einträge.[1][2][3]

Eine direkte Überprüfung der GitHub-Repositorys zeigt mit Stand vom 23. Dezember 2026 eine unterschiedliche Lizenzierung: Das lokale Einzelplatz-Repository `pharmbio/repuragent` enthält eine `LICENSE`-Datei, die es unter die **MIT-Lizenz** stellt (`Copyright (c) 2026 pharmb.io`), wohingegen das zugehörige Web-Repository `pharmbio/repuragent-web` keine `LICENSE`-Datei aufweist.[4][5][6] Unabhängige Benchmark-Replikationen durch Dritte, prospektive experimentelle Nasslabor- oder klinische Validierungen der priorisierten Kandidaten sowie der Status eines Peer-Review-Verfahrens bleiben in den geprüften Quellen unbestätigt.[1][2]

## Häufig gestellte Fragen

### Wurde RepurAgent in Nature veröffentlicht?

In den am 23. Dezember 2026 geprüften Quellen konnte weder eine begutachtete Nature-Publikation noch ein Nature-DOI bestätigt werden. Der verifizierte wissenschaftliche Nachweis besteht aus dem bioRxiv-Preprint 10.64898/2026.04.20.719538 (Version 1 veröffentlicht am 22. April 2026; Version 2 veröffentlicht am 13. August 2026). [1][2][3]

### Belegen die Ergebnisse von RepurAgent zu AML, COVID-19 oder MSD klinische Behandlungen?

Nein. Die berichteten Ergebnisse zur akuten myeloischen Leukämie, zum retrospektiven COVID-19-Screening und zur multiplen Sulfatase-Defizienz sind von den Autoren berichtete computergestützte, retrospektive oder durch Fachleute gestützte Preprint-Auswertungen und keine klinischen Studien oder bestätigten medizinischen Behandlungen. [1][2]

### Unter welcher Softwarelizenz steht RepurAgent auf GitHub?

Das lokale Einzelplatz-Repository pharmbio/repuragent wird unter der MIT-Lizenz (Copyright 2026 pharmb.io) vertrieben. Mit Stand vom 23. Dezember 2026 enthält das zugehörige Web-Repository pharmbio/repuragent-web keine Lizenzdatei. [5][6]

### Worin unterscheiden sich Version 1 und Version 2 auf bioRxiv?

In Version 2 (13. August 2026) wurden Aussagen zur autonomen Entdeckung eingeschränkt, klargestellt, dass einige Endpunkte lediglich Näherungsgrößen (Proxys) sind, nicht-agentenbasierte Vergleichsmodelle (Baselines) sowie eine verblindete Expertenbewertung für AML ergänzt und die berichteten Kennzahlen von einem AUC-ROC von bis zu 0,98 auf 0,99 bei COVID-19 sowie von 82 auf 81 Kandidaten bei MSD aktualisiert. [1][2]

## Zitierfähige Sätze

- RepurAgent ist im bioRxiv-Preprint 10.64898/2026.04.20.719538 dokumentiert (v1 veröffentlicht am 22. April 2026; v2 veröffentlicht am 13. August 2026); mit Stand vom 23. Dezember 2026 ist keine begutachtete Nature-Publikation bestätigt. [1][2]
- RepurAgent verwendet einen Planungsagenten, einen Supervisor-Agenten und vier spezialisierte Subagenten (Recherche, Vorhersage, Daten und Bericht) unter menschlicher Aufsicht (Human-in-the-Loop). [1][4]
- Das lokale Repository pharmbio/repuragent steht unter der MIT-Lizenz, während pharmbio/repuragent-web mit Stand vom 23. Dezember 2026 keine Lizenzdatei enthält. [5][6]
- RepurAgent greift auf Daten, Werkzeuge und 11 Standardarbeitsanweisungen (SOPs) des EU-geförderten Konsortiums REMEDi4ALL zurück (Horizont-Europa-Fördernummer 101057442). [1][4][7]
- Im bioRxiv-Preprint der Version 2 berichteten die Forschenden über einen AUC-ROC-Wert von bis zu 0,99 beim retrospektiven COVID-19-Screening und über 81 priorisierte MSD-Kandidaten aus 5.000 Verbindungen (gegenüber 0,98 und 82 in Version 1). [1][2]
- Alle berichteten Ergebnisse der Krankheitsfallstudien sind von den Autoren berichtete Preprint-Auswertungen und keine bestätigten klinischen Behandlungen. [1][2]

## Zeitleiste

- 2026-04-22: Version 1 des bioRxiv-Preprints (10.64898/2026.04.20.719538v1) wird veröffentlicht. [2]
- 2026-08-13: Version 2 des bioRxiv-Preprints (10.64898/2026.04.20.719538v2) wird mit eingeschränkten Aussagen und überarbeiteten Validierungskennzahlen veröffentlicht. [1]

## Quellen

1. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. veröffentlicht 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (geprüft 2026-12-23; tier 2: academic or news)
2. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. veröffentlicht 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (geprüft 2026-12-23; tier 2: academic or news)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing. Pharmaceutical Bioinformatics Research Group (Uppsala University). veröffentlicht 2026-04-20. https://pharmb.io/publication/2026-repuragent/ (geprüft 2026-12-23; tier 3: official site)
4. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (geprüft 2026-12-23; tier 3: official site)
5. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (geprüft 2026-12-23; tier 3: official site)
6. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (geprüft 2026-12-23; tier 3: official site)
7. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (geprüft 2026-12-23; tier 2: academic or news)
8. SciLifeLab. Science for Life Laboratory (SciLifeLab). https://www.scilifelab.se/ (geprüft 2026-12-23; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "RepurAgent." Version 9e79e545, 2026-12-23. https://mimirwiki.com/de/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/de/wiki/repuragent](https://mimirwiki.com/de/wiki/repuragent)
