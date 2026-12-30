---
title: "RepurAgent"
subtitle: "KI-Agenten, die nach neuen Anwendungen für bestehende Medikamente suchen"
canonical_url: https://mimirwiki.com/de/wiki/repuragent
language: de
page_class: entity
revision_sha256: 6704dce1c95d238d09cdc38b51a4f4dbb0453e0b0b7e1c71fc5f328724df99e1
date_modified: 2026-12-29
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

> RepurAgent ist ein KI-System der Universität Uppsala zur Wirkstoff-Repositionierung, das laut einer am 23. Dezember 2026 in npj Digital Medicine veröffentlichten Studie 5.159 Verbindungen auf 81 vielversprechende Kandidaten für eine seltene Krankheit eingrenzte. Sechs spezialisierte KI-Agenten teilen sich die Forschungsaufgaben, während ein Wissenschaftler jeden Plan vor der Ausführung genehmigt. In einem verblindeten Test zu akuter myeloischer Leukämie waren 18 % der Kandidaten neuartig und plausibel, verglichen mit 3 % bei einem Standard-Sprachmodell. Bei veröffentlichten COVID-19-Screening-Daten entsprach die Rangliste eng der Expertenauswahl (AUC-ROC 0,987; 1 bedeutet perfekte Übereinstimmung). Die vorgeschlagenen Wirkstoffe erfordern noch Labortests. Der lokale Programmcode steht frei unter der MIT-Lizenz.

RepurAgent ist ein quelloffenes KI-System, das Wissenschaftlern hilft, neue medizinische Anwendungen für bereits zugelassene Medikamente zu finden (Wirkstoff-Repositionierung, englisch: drug repurposing). Forscher der Universität Uppsala in Schweden entwickelten RepurAgent gemeinsam mit dem europäischen Konsortium REMEDi4ALL.

**Auch bekannt als:** Repuragent, Drug Repurposing Agentic System

## Wichtige Fakten

- **Entwickler:** Universität Uppsala mit dem europäischen Konsortium REMEDi4ALL [1]
- **Begutachtete Fachpublikation:** Veröffentlicht am 23. Dezember 2026 in npj Digital Medicine [1]
- **Agenten-Architektur:** 6 koordinierte KI-Agenten mit verpflichtender menschlicher Plangenehmigung [1]
- **Ergebnis im Leukämie-Test:** 18 % neuartige und plausible Kandidaten gegenüber 3 % bei GPT-5.2 [1]
- **Screening seltener Krankheiten:** 81 Kandidaten mit hoher Konfidenz aus 5.159 Verbindungen für MSD [1]
- **Lizenz und Zugang:** Kostenloser lokaler Code unter MIT-Lizenz; Webanwendung mit Freigabeprüfung [6]

## Grunddaten

- **Systemname:** RepurAgent (Drug Repurposing Agentic System) [5]
- **Entwickler:** Universität Uppsala (Pharmazeutische Bioinformatik) und REMEDi4ALL [1]
- **Zeitschriftenveröffentlichung:** npj Digital Medicine (23. Dezember 2026) [1]
- **DOI:** 10.1038/s41746-026-03749-1 [1]
- **Architektur:** 6 Agenten (Planung, Koordination, Recherche, Vorhersage, Daten, Bericht) [1]
- **Menschliche Aufsicht:** Wissenschaftler muss vor der Ausführung einen expliziten Plan genehmigen [1]
- **AML-Test (neuartig + plausibel):** RepurAgent 18 %, GPT-5.2 3 %, Google Co-Scientist 12,5 % [1]
- **COVID-19-Rangliste (AUC-ROC):** 0,987 ohne voreingestellte Regeln; 1,00 mit voreingestellten Regeln [1]
- **MSD-Priorisierung:** 81 Kandidaten mit hoher Konfidenz aus 5.159 Verbindungen [1]
- **Lizenz:** MIT-Lizenz (lokaler Code auf GitHub) [6]
- **Gehostete Webanwendung:** repuragent.serve.scilifelab.se (manuelle Kontofreigabe) [5]

## Was RepurAgent ist

RepurAgent ist ein quelloffenes Multi-Agenten-KI-System zur Unterstützung der Wirkstoff-Repositionierung (drug repurposing), also der Suche nach neuen medizinischen Anwendungsgebieten für bereits zugelassene Arzneimittel.[1][5] Forscher der Universität Uppsala in Schweden entwickelten RepurAgent mithilfe von Werkzeugen, Datensätzen und Standardarbeitsanweisungen des europäischen Konsortiums REMEDi4ALL.[1][8]

Viele computergestützte Werkzeuge enden nach der Erstellung einer ersten Liste potenzieller Wirkstoffkandidaten.[2] Die Universität Uppsala konzipierte RepurAgent so, dass das System den gesamten Forschungszyklus unterstützt, einschließlich Literaturrecherche, Sicherheitsvorhersage, Analyse von Testdaten (Assays) und evidenzbasierter Berichterstellung.[1][2]

Die Autoren veröffentlichten Version 1 des Preprints am 22. April 2026 auf bioRxiv und aktualisierten ihn am 13. August 2026.[3][4] Dinh Long Huynh stellte RepurAgent anschließend am 13. Dezember 2026 auf einem Workshop der NeurIPS 2026 in Paris vor.[2] Die begutachtete Fachzeitschrift npj Digital Medicine nahm die Arbeit am 17. Dezember 2026 an und veröffentlichte sie am 23. Dezember 2026.[1]

## Wie die sechs KI-Agenten und die menschliche Überprüfung funktionieren

RepurAgent verteilt eine Forschungsanfrage auf sechs KI-Agenten, also Programme, die ihren nächsten Schritt selbstständig festlegen und Werkzeuge zur Erledigung einer Aufgabe einsetzen.[1][5] Ein Wissenschaftler prüft, bearbeitet und genehmigt einen expliziten Plan, bevor die Agenten eine Analyse durchführen.[1]

| Agent | Hauptaufgabe |
| --- | --- |
| Planung (Planning) | Zerlegt eine Benutzeranfrage mithilfe von Protokollen und früheren Durchläufen in ausführbare Schritte |
| Koordination (Supervisor) | Weist jeden Schritt einem spezialisierten Agenten zu, prüft Ergebnisse und verfolgt den Fortschritt |
| Recherche (Research) | Durchsucht Fachpublikationen und erstellt Graphen, die Gene, Proteine, Signalwege und Wirkstoffe verknüpfen |
| Vorhersage (Prediction) | Führt vortrainierte Modelle aus, um die Verteilung von Wirkstoffen im Körper und mögliche Toxizität abzuschätzen |
| Datenanalyse (Data analysis) | Führt experimentelle Tabellen zusammen, bewertet Verbindungen und erstellt eine Rangliste der Wirkstoffkandidaten |
| Bericht (Report) | Stellt die abschließende Zusammenfassung direkt auf Grundlage der gesammelten Belege zusammen |

In Version 2 der lokalen Codebasis speichert der Koordinations-Agent den aktiven Arbeitsablauf in einer Plandatei und isoliert den Kontext jedes Spezialagenten.[5] Zudem speichert das System ein episodisches Gedächtnis aus früheren erfolgreichen Durchläufen und durchsucht elf Standardarbeitsanweisungen (Standard Operating Procedures) von REMEDi4ALL.[5]

## Veröffentlichte Evaluierungsergebnisse für drei Krankheiten

Die am 23. Dezember 2026 in npj Digital Medicine erschienene Studie evaluierte RepurAgent in drei Krankheitsszenarien, die von der Hypothesengenerierung bis zur Analyse experimenteller Daten reichten.[1]

| Krankheit | Aufgabe | Berichtetes Ergebnis |
| --- | --- | --- |
| Akute myeloische Leukämie (Blutkrebs) | Verblindete Experten bewerteten Kandidaten ohne Kenntnis des Quellsystems | Neuartige und plausible Vorschläge: RepurAgent 18 %, GPT-5.2 3 %, Google Co-Scientist 12,5 % |
| COVID-19 | Erneute Analyse eines veröffentlichten Datensatzes aus einem antiviralen Screening | Hohe Übereinstimmung mit Expertenentscheidungen ohne voreingestellte Regeln (AUC-ROC 0,987) und exakte Übereinstimmung mit voreingestellten Regeln (1,00) |
| Multipler Sulfatasemangel (äußerst seltene Erbkrankheit) | Ranglistenerstellung von 5.159 Verbindungen nach Repositionierungspotenzial | Identifizierte 81 Kandidaten mit hoher Konfidenz; externe Experten bestätigten unabhängig davon 1 vielversprechenden Kandidaten |

Bei der Leukämie-Evaluierung erzielte das Standard-Sprachmodell (GPT-5.2) höhere Werte als RepurAgent hinsichtlich Plausibilität (0,79 gegenüber 0,57) und Entwicklungsfähigkeit (0,58 gegenüber 0,40).[1] Die Autoren erklären dies damit, dass 37 % der Top-Vorschläge des Standardmodells Medikamente waren, die bereits bei akuter myeloischer Leukämie eingesetzt werden, verglichen mit 7 % bei RepurAgent.[1]

Da die Forscher Google Co-Scientist nicht extern erneut ausführen konnten, verglichen sie RepurAgent mit dem einzigen veröffentlichten Kandidatensatz von Co-Scientist.[1] In der Studie wird darauf hingewiesen, dass dieser Vergleich keine Aussage über eine generelle Überlegenheit eines Systems zulässt.[1] Der Wert AUC-ROC misst die Genauigkeit einer Rangliste auf einer Skala von 0 bis 1. Laut der Publikation reproduzierte RepurAgent die Ranglisten der Experten innerhalb weniger Minuten, verglichen mit mehreren Wochen manueller Analyse.[1]

## Grenzen der Studie und Interessenkonflikte

Die Studie bezeichnet Labortests der vorgeschlagenen Medikamente als den wichtigsten nächsten Schritt.[1] Die Kandidaten für Leukämie wurden bisher nicht experimentell getestet, und im COVID-19-Fall wurden bereits veröffentlichte Daten erneut analysiert.[1]

Beim multiplen Sulfatasemangel hoben externe Experten einen der 81 Kandidaten als vielversprechend hervor. Aus Gründen des Schutzes geistigen Eigentums wird dieser Wirkstoff in der Arbeit nicht namentlich genannt.[1] Bei den Vorschlägen von RepurAgent handelt es sich um Hypothesen, die noch experimentell überprüft werden müssen.[1]

In den Ethikerklärungen der Publikation legen zwei Autoren (Jordi Carreras Puigvert und Ola Spjuth) Beteiligungen am schwedischen Unternehmen Pixl Bio AB offen.[1]

## Wie Forscher auf RepurAgent zugreifen und es ausführen

Die Universität Uppsala veröffentlicht die lokale Einzelbenutzerversion von RepurAgent auf GitHub unter der MIT-Lizenz, was den kostenlosen Download und die lokale Ausführung ermöglicht.[5][6] Der lokale Betrieb von RepurAgent erfordert entweder Docker Desktop oder Python 3.12 (oder höher) mit einer Java-Laufzeitumgebung für die CPSign-Vorhersagemodelle sowie einen API-Schlüssel von OpenAI.[5]

Bei der lokalen Ausführung werden Konversationen, hochgeladene Dateien und Datenbanken direkt auf dem Computer des Nutzers gespeichert, und die Arbeitsumgebung wird ausschließlich auf dem lokalen Rechner bereitgestellt.[5] Darüber hinaus betreibt die Universität Uppsala unter repuragent.serve.scilifelab.se eine browserbasierte Version, die keine lokale Installation erfordert, bei der Mitarbeiter neue Kontoanfragen jedoch manuell prüfen und freigeben.[1][5] Entwickler können den Quellcode der gehosteten Webversion im separaten Repository pharmbio/repuragent-web auf GitHub einsehen.[1][5][7]

## Häufig gestellte Fragen

### Was ist RepurAgent?

RepurAgent ist ein quelloffenes Multi-Agenten-KI-System, das von der Universität Uppsala und dem Konsortium REMEDi4ALL entwickelt wurde, um Wissenschaftlern bei der Suche nach neuen medizinischen Anwendungen für bestehende Medikamente zu helfen. Sechs spezialisierte Agenten übernehmen unter menschlicher Aufsicht Planung, Literaturrecherche, Sicherheitsvorhersage, Datenanalyse und Berichterstellung. [1][5][8]

### Hat RepurAgent ein neues Medikament gefunden?

Nein. RepurAgent hat Ranglisten potenzieller Wirkstoffkandidaten erstellt, von denen bisher keiner zu einer zugelassenen Behandlung geworden ist. Für den multiplen Sulfatasemangel grenzte das System 5.159 Verbindungen auf 81 Kandidaten ein; laut der Studie sind jedoch weiterhin Laborexperimente erforderlich. [1]

### Wurde RepurAgent in einer begutachteten Fachzeitschrift veröffentlicht?

Ja, die begutachtete Fachzeitschrift npj Digital Medicine hat die RepurAgent-Studie am 17. Dezember 2026 angenommen und am 23. Dezember 2026 veröffentlicht. Zuvor hatten die Autoren im April und August 2026 zwei Preprint-Versionen auf bioRxiv bereitgestellt. [1][3][4]

### Wie schneidet RepurAgent im Vergleich zu Google Co-Scientist ab?

Bei der Evaluierung zur akuten myeloischen Leukämie stuften verblindete Experten 18 % der Kandidaten von RepurAgent als sowohl neuartig als auch plausibel ein, verglichen mit 12,5 % bei Google Co-Scientist und 3 % bei GPT-5.2. Die Autoren weisen darauf hin, dass Co-Scientist anhand einer einzigen veröffentlichten Kandidatenliste bewertet wurde, sodass der Vergleich keine Aussage über eine generelle Überlegenheit eines Systems zulässt. [1]

### Ist die Nutzung von RepurAgent kostenlos?

Die Universität Uppsala stellt den lokalen Quellcode von RepurAgent kostenlos unter der MIT-Lizenz zur Verfügung, wobei lokale Nutzer ihren eigenen API-Schlüssel von OpenAI bereitstellen müssen. Forscher können sich zudem für die gehostete Webversion am SciLifeLab registrieren, bei der Mitarbeiter neue Konten manuell freigeben. [5][6][7]

### Benötigt RepurAgent einen Menschen?

Ja, RepurAgent setzt zu Beginn jeder Aufgabe menschliche Aufsicht voraus. Ein Wissenschaftler muss einen expliziten Ausführungsplan prüfen und genehmigen, bevor die sechs KI-Agenten Recherchen, Vorhersagen oder Datenanalysen starten. [1][5]

## Zitierfähige Sätze

- Forscher der Universität Uppsala veröffentlichten die begutachtete RepurAgent-Studie am 23. Dezember 2026 in npj Digital Medicine, nachdem sie am 17. Dezember 2026 angenommen worden war. [1]
- RepurAgent nutzt sechs spezialisierte KI-Agenten und setzt voraus, dass ein Wissenschaftler vor der Ausführung von Aufgaben einen expliziten Plan genehmigt. [1][5]
- In einem verblindeten Test zu akuter myeloischer Leukämie wurden 18 % der RepurAgent-Kandidaten als sowohl neuartig als auch plausibel bewertet, verglichen mit 3 % bei GPT-5.2 und 12,5 % bei Google Co-Scientist. [1]
- GPT-5.2 erzielte höhere Werte als RepurAgent bei der allgemeinen Plausibilität (0,79 gegenüber 0,57) und der Entwicklungsfähigkeit (0,58 gegenüber 0,40), vor allem weil 37 % der Vorschläge von GPT-5.2 bereits bekannte Leukämie-Medikamente waren, gegenüber 7 % bei RepurAgent. [1]
- Bei retrospektiven COVID-19-Screening-Daten erreichte RepurAgent in Übereinstimmung mit den Wirkstoff-Ranglisten von Experten einen AUC-ROC-Wert von 0,987 ohne voreingestellte Regeln und von 1,00 mit voreingestellten Regeln. [1]
- Beim multiplen Sulfatasemangel grenzte RepurAgent 5.159 Verbindungen auf 81 Kandidaten mit hoher Konfidenz ein, und externe Experten bestätigten einen vielversprechenden Kandidaten, dessen Name aus Gründen des Schutzes geistigen Eigentums nicht offengelegt wird. [1]
- Die Universität Uppsala stellt den lokalen Programmcode von RepurAgent unter der MIT-Lizenz bereit und betreibt eine manuell freigegebene Webversion, deren Quellcode auf GitHub veröffentlicht ist. [5][6][7]

## Zeitleiste

- 2026-04-22: Forscher der Universität Uppsala veröffentlichten Version 1 des RepurAgent-Preprints auf bioRxiv. [4]
- 2026-08-13: Die Autoren veröffentlichten Version 2 des RepurAgent-Preprints auf bioRxiv. [3]
- 2026-12-13: Dinh Long Huynh präsentierte RepurAgent auf dem Workshop ML4Molecules der NeurIPS 2026 in Paris. [2]
- 2026-12-17: Die begutachtete Fachzeitschrift npj Digital Medicine nahm das RepurAgent-Manuskript an. [1]
- 2026-12-23: npj Digital Medicine veröffentlichte die begutachtete RepurAgent-Studie online unter der DOI 10.1038/s41746-026-03749-1. [1]

## Quellen

1. Human-supervised agentic AI for hypothesis generation and experimental assistance in drug repurposing. npj Digital Medicine. veröffentlicht 2026-12-23. https://www.nature.com/articles/s41746-026-03749-1 (geprüft 2026-12-29; tier 2: academic or news)
2. RepurAgent presented at NeurIPS 2026 in Paris. Uppsala University. veröffentlicht 2026-12-13. https://pharmb.io/news/2026-12-13-repuragent-neurips-2026/ (geprüft 2026-12-29; tier 3: official site)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. veröffentlicht 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (geprüft 2026-12-29; tier 2: academic or news)
4. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. veröffentlicht 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (geprüft 2026-12-29; tier 2: academic or news)
5. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (geprüft 2026-12-29; tier 3: official site)
6. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (geprüft 2026-12-29; tier 3: official site)
7. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (geprüft 2026-12-29; tier 3: official site)
8. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (geprüft 2026-12-29; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "RepurAgent." Version 6704dce1, 2026-12-29. https://mimirwiki.com/de/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/de/wiki/repuragent](https://mimirwiki.com/de/wiki/repuragent)
