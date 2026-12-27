---
title: "Epoch Capabilities Index (ECI)"
subtitle: "Zusammengesetzte Skala von Epoch AI aus mehr als 50 KI-Benchmarks zur zeitlichen Erfassung von Modellfähigkeiten"
canonical_url: https://mimirwiki.com/de/wiki/epoch-capabilities-index
language: de
page_class: concept
revision_sha256: e3525455e114107418739856c98a0c8ea71c2f0878f04cbfba958454409eb6b2
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/epoch-capabilities-index.md
  txt: https://mimirwiki.com/de/wiki/epoch-capabilities-index.txt
  json: https://mimirwiki.com/de/wiki/epoch-capabilities-index.json
  jsonld: https://mimirwiki.com/de/wiki/epoch-capabilities-index.jsonld
translations:
  en: https://mimirwiki.com/wiki/epoch-capabilities-index
  ko: https://mimirwiki.com/ko/wiki/epoch-capabilities-index
  ja: https://mimirwiki.com/ja/wiki/epoch-capabilities-index
  zh: https://mimirwiki.com/zh/wiki/epoch-capabilities-index
  es: https://mimirwiki.com/es/wiki/epoch-capabilities-index
  fr: https://mimirwiki.com/fr/wiki/epoch-capabilities-index
  pt: https://mimirwiki.com/pt/wiki/epoch-capabilities-index
  ru: https://mimirwiki.com/ru/wiki/epoch-capabilities-index
  it: https://mimirwiki.com/it/wiki/epoch-capabilities-index
  hi: https://mimirwiki.com/hi/wiki/epoch-capabilities-index
  ar: https://mimirwiki.com/ar/wiki/epoch-capabilities-index
---

> Canonical page: [https://mimirwiki.com/de/wiki/epoch-capabilities-index](https://mimirwiki.com/de/wiki/epoch-capabilities-index)

# Epoch Capabilities Index (ECI)

> Der von Epoch AI aus über 50 Benchmarks (0-bis-1-Skala) entwickelte Epoch Capabilities Index (ECI) schätzt allgemeine KI-Fähigkeiten anhand statistischer Überschneidungen zwischen Modellen, verankert bei Claude 3.5 Sonnet = 130 und GPT-5 = 150. Epoch AI betont, dass Absolutwerte isoliert bedeutungslos sind und Werte sich bei Neuberechnungen (Refits) wie am 21. Dezember 2026 verschieben können. Eine darauf basierende Analyse vom 22. Dezember 2026 ergab, dass führende Open-Weight-Modelle unter 40 Mrd. Parametern im Schnitt 11,2 Monate hinter dem Frontier-Trend lagen (90-%-KI: 9,8 bis 12,2), wobei der Rückstand von 6,3 (Januar 2024) auf 16,2 Monate (Dezember 2026) wuchs. Muse Glimmer 1.5 (30B) führte mit ECI 156,3; bei anhaltendem Trend könnten offene Laptop-Modelle Mitte 2027 (90-%-KI: Mai bis November 2027) das Niveau von Claude Fable 5 erreichen.

Der Epoch Capabilities Index (ECI) ist eine zusammengesetzte Fähigkeitsmetrik, die von der gemeinnützigen Forschungsorganisation Epoch AI entwickelt wurde. Er führt Ergebnisse aus mehr als 50 verschiedenen Benchmarks für künstliche Intelligenz auf einer einzigen linearen Skala zusammen, sodass Modelle auch dann noch verglichen werden können, wenn einzelne Tests eine Sättigung erreichen.

**Auch bekannt als:** ECI, Epoch AI ECI

## Wichtige Fakten

- **Entwickler:** Epoch AI (gemeinnützige Forschungsorganisation) [5]
- **Enthaltene Benchmarks:** Mehr als 50 verschiedene 0-bis-1-Benchmarks [1]
- **Skalenanker:** Claude 3.5 Sonnet = 130; GPT-5 = 150 [2]
- **Durchschnittlicher Rückstand (<40B Open-Weight):** 11,2 Monate (90-%-KI: 9,8 bis 12,2) (Stand 2026-12-22) [4]
- **Bestes offenes Modell (<40B):** Muse Glimmer 1.5 (30B), ECI 156,3 (Stand 2026-12-22) [4]

## Grunddaten

- **Vollständiger Name:** Epoch Capabilities Index (ECI) [1]
- **Entwickler:** Epoch AI [1]
- **Anzahl der Benchmarks:** Über 50 Benchmarks (0-bis-1-Skala) [1]
- **Ankerpunkte:** Claude 3.5 Sonnet = 130; GPT-5 = 150 [2]
- **Mindestdatenanforderung:** 4 Benchmarks (allgemein) / 2 bei 5 %-95 % normalisiert (Domäne) [3]
- **Domänenindizes:** Mathematik, Software-Engineering, Cyber [7]
- **Spitzenwert gesamt (Dez. 2026):** GPT-Ada, ECI 177,4 (Refit vom 21. Dez. 2026) (Stand 2026-12-22) [4]
- **Spitzenwert <40B offen (Dez. 2026):** Muse Glimmer 1.5 (30B), ECI 156,3 (Stand 2026-12-22) [4]

## Überblick und Entstehung

Der **Epoch Capabilities Index (ECI)** ist eine zusammengesetzte Metrik von **Epoch AI**, einer datenorientierten gemeinnützigen Forschungsorganisation, die den Fortschritt, die Skalierung und die Auswirkungen von KI untersucht.[1][5] Epoch AI schuf den ECI, um die breite zugrunde liegende Leistungsfähigkeit über viele Aufgaben hinweg zusammenzufassen – dem Grundgedanken eines allgemeinen Intelligenztests ähnlich –, sodass Forschende den KI-Fortschritt über lange Zeiträume verfolgen können, selbst wenn einzelne Benchmarks ihre Sättigungsgrenze erreichen.[1][2]

Die technischen Grundlagen wurden in dem Bericht und Fachartikel *A Rosetta Stone for AI Benchmarks* gelegt, der von Google DeepMind finanziert und gemeinsam mit Forschenden aus dessen Team für AGI Safety & Alignment verfasst wurde.[1] Epoch AI weist darauf hin, dass der ECI selbst ein unabhängiges Produkt von Epoch AI ist, an dem die Organisation sämtliche Rechte hält.[1] Sowohl das zugrunde liegende Code-Repository als auch herunterladbare CSV-Datensätze (Modellwerte und Benchmark-Ergebnisse, aktualisiert am 27. Dezember 2026) sind öffentlich auf der Website von Epoch AI zugänglich.[1][3]

## Methodik und Interpretation der ECI-Werte

Der ECI verknüpft Ergebnisse aus mehr als 50 verschiedenen Benchmarks, die auf einer Skala von 0 bis 1 bewertet werden. Dabei wird die relative Schwierigkeit jedes Benchmarks überall dort statistisch abgeleitet, wo sich Modelle bei mehreren Tests überschneiden, und Benchmarks mit höherem Informationsgehalt (Signal) erhalten ein größeres Gewicht.[1][2][7] Aufgrund der Vorgabe einer 0-bis-1-Skala sind Elo-basierte Arenen wie die WebDev Arena aus der allgemeinen Modellanpassung (Fit) ausgeschlossen.[7] Epoch AI setzt voraus, dass ein Modell mindestens vier Benchmark-Auswertungen für die Aufnahme in den allgemeinen ECI aufweist und für einen domänenspezifischen ECI bei mindestens zwei Benchmarks innerhalb einer Domäne (nach Normalisierung) zwischen 5 % und 95 % erzielt.[3]

Epoch AI skaliert die Rohschätzungen so um, dass **Claude 3.5 Sonnet = 130** und **GPT-5 = 150** entsprechen, wobei es keine Obergrenze gibt (ähnlich wie bei Elo-Wertungen).[2][3] Zu den wichtigsten Hinweisen für die Interpretation der Werte gehören:

- **Nur relative Vergleiche:** Epoch AI erklärt, dass absolute ECI-Werte isoliert betrachtet bedeutungslos sind und nur zum Vergleich zwischen Modellen herangezogen werden sollten; ebenso haben absolute Steigungswerte keine Aussagekraft, während relative Änderungen der Steigung auf einen schnelleren oder langsameren Fortschritt hindeuten.[2]
- **Linearer Index, nichtlineare reale Einheiten:** Während der Index selbst linear aufgebaut ist (ein Sprung um 10 Punkte von 100 auf 110 entspricht demselben Skalierungsschritt auf Modellebene wie von 140 auf 150), verlaufen nachgelagerte Größen nicht zwangsläufig linear in ECI-Einheiten. Zum Zeitpunkt der Einführung des ECI entsprach ein Zuwachs von 5 Punkten in etwa einer Verdopplung des METR-Zeithorizonts.[2]
- **Domänenspezifische ECI-Werte:** Für **Mathematik** (Math), **Software-Engineering** (Software Engineering) und andere Standard-Domänenindizes verwendet Epoch AI die Schwierigkeits- und Steigungsparameter der Benchmarks aus der allgemeinen Anpassung wieder und berechnet lediglich die Fähigkeitsparameter der Modelle neu.[3][7] Der **Cyber ECI** ist anders aufgebaut, da er cyberspezifische Benchmarks außerhalb des allgemeinen ECI einbezieht und seltener aktualisiert wird.[3]

Das unabhängige Benchmark-Verzeichnis **evals.report** aggregiert ECI-Werte zum Vergleich neben anderen Bestenlisten; dessen Momentaufnahme veranschaulicht den Effekt versionierter Anpassungen, indem dort frühere Zahlen wie 159,3 für GPT-5.5 Pro anstelle des Werts von 163,0 aus der Neuberechnung (Refit) vom 21. Dezember 2026 aufgeführt werden.[4][6]

## Analyse vom Dezember 2026 zu laptopfähigen Open-Weight-Modellen

Am **22. Dezember 2026** veröffentlichte Avery Yen, Forscher bei Epoch AI, ein Data Insight, das untersucht, wie schnell **Open-Weight-Modelle mit weniger als 40 Milliarden Parametern** (dimensioniert für die lokale Ausführung auf einem MacBook Pro mit 48 GB Speicher) die allgemeine Frontier-Leistung auf dem ECI erreichen.[4] Über den ab Januar 2024 betrachteten Zeitraum hinweg erreichten führende Open-Weight-Modelle unter 40B das ECI-Niveau des Frontier-Trends **im Durchschnitt 11,2 Monate später** (90-%-Konfidenzintervall: 9,8 bis 12,2 Monate).[4]

| Kennzahl (Refit vom 21. Dezember 2026) | Frontier-Modelle | Open-Weight-Modelle (<40B) | Anmerkung |
| --- | --- | --- | --- |
| **Jährliche ECI-Wachstumsrate** | **17,2 Pkt./Jahr** (90-%-KI: 16,6-17,8) | **~13,5 Pkt./Jahr** (90-%-KI: 10,9-14,9) | Weniger <40B-Rekordhalter erhöhen die Unsicherheit [4] |
| **Rückstand ggü. Frontier-Trend** | Referenzlinie | **6,3 Monate** (Jan. 2024) bis **16,2 Monate** (Dez. 2026) | Durchschn. 11,2 Monate (90-%-KI: 9,8-12,2) [4] |
| **Top-ECI-Rekordhalter (Dez. 2026)** | **GPT-Ada**: 177,4 (21. Dez. 2026) | **Muse Glimmer 1.5** (30B): **156,3** (18. Dez. 2026) | Nahe Claude Opus 4.6 und Gemini 3.1 Pro (Feb. 2026) [4] |

In Stichtagsvergleichen zum 21. Dezember 2026 wich der Fortschritt je nach Aufgabentyp stark voneinander ab:[4]

- **Agentisches Programmieren und MINT-Schlussfolgern:** Kleine offene Modelle lagen bei **Terminal-Bench 4.1**, **FrontierCode 2.0** und **CritPt v2** etwa **5 bis 7 Monate** zurück.[4] Epoch AI nennt hierzu Einschränkungen: Bei **FrontierCode 2.0** fehlten Werte für mehrere Frontier-Modelle des Zeitraums (wodurch der Abstand eine Untergrenze darstellt), und für **CritPt v2** (wo Muse Glimmer 1.5 mit 62,0 % vor Qwen4 35B-A3B lag) war bis zum 22. Dezember 2026 kein Frontier-Wert aus dem entsprechenden Zeitraum veröffentlicht worden.[4]
- **Faktenabruf ohne Internetzugang (Offline):** Bei **SimpleQA Verified** lagen kleine offene Modelle rund **28 Monate** zurück, was eine enge Skalierung mit der Parameteranzahl anstelle von Schlussfolgerungstechniken (Reasoning) widerspiegelt.[4]

Frühere Spitzenreiter des Jahres 2026 in der Kategorie unter 40B stammten ausschließlich aus vier Laboren: **Gemma** von Google DeepMind (Gemma 4 31B IT, ECI 145,9), **Qwen** von Alibaba (Qwen 3.8 27B, 150,7), **Inkling Mini** von Thinking Machines (Inkling 2 Mini, 151,0) und **Muse Glimmer** von Meta AI (Muse Glimmer 1.5, 156,3).[4] Sollte der berechnete Trend in derselben 48-GB-Laptopklasse anhalten, könnten offene Modelle laut Schätzung von Epoch AI gegen **Mitte 2027** (90-%-KI: **Mai bis November 2027**) mit **Claude Fable 5** (ECI 163,6) gleichziehen.[4]

## Einschränkungen, Neuberechnungen und Vergleichbarkeit

Epoch AI und unabhängige Beobachtende weisen auf mehrere strukturelle Einschränkungen bei der Bewertung von Modellen mithilfe des ECI hin:[2][7]

- **Verschiebungen durch Neuberechnungen (Refit-Drift) und fehlende Vergleichbarkeit über Anpassungen hinweg:** Da der ECI Benchmark-Schwierigkeiten und Modellfähigkeiten gemeinsam anpasst, verschiebt das Hinzufügen neuer Daten oder die Durchführung eines Refits auch historische Werte – selbst bei Modellen ohne neue Testergebnisse.[7] Werte aus dem **ECI-Refit vom 21. Dezember 2026** lassen sich nicht eins zu eins mit früheren Momentaufnahmen vor dem Refit vergleichen, und auch die Ankerpunkte Claude 3.5 Sonnet (130) sowie GPT-5 (150) könnten zu einem späteren Zeitpunkt überprüft und angepasst werden.[2][4]
- **Blinde Flecken bei Spezialmodellen:** Modelle, die auf eng begrenzte Domänen abgestimmt sind, schneiden auf einer breit angelegten zusammengesetzten Metrik unter Umständen schlechter ab, obwohl sie bei spezialisierten Aufgaben starke Leistungen erbringen.[7]
- **Verzerrung durch Vorauswahl und Benchmark-Optimierung:** Entwickelnde veröffentlichen möglicherweise nur vorteilhafte Ergebnisse oder optimieren Modelle gezielt auf populäre Tests; Epoch AI bezieht eigene Auswertungen ein, um diese Verzerrung (Selection Bias) zu verringern, auch wenn eine gewisse Überschätzung bestehen bleiben kann.[7]
- **Hardware- und Datenannahmen in Prognosen:** Die Prognose für Mitte 2027, wonach offene Laptop-Modelle das Niveau von Claude Fable 5 erreichen, setzt voraus, dass Laptops mit 48 GB Speicher weiterhin für Modelle unter 40B ausgelegt sind; Veränderungen bei Speichereffizienz, Quantisierung oder Laptop-Arbeitsspeicher könnten diesen Zeitplan verschieben.[4]

## Häufig gestellte Fragen

### Was ist der Epoch Capabilities Index (ECI)?

Der ECI ist ein von Epoch AI entwickelter zusammengesetzter Kennwert für KI-Fähigkeiten, der Ergebnisse aus mehr als 50 verschiedenen Benchmarks auf einer einzigen linearen Skala vereint, um Modelle über lange Zeiträume hinweg zu vergleichen, selbst wenn einzelne Benchmarks gesättigt sind. [1][2]

### Wie ist die ECI-Skala verankert und gibt es eine Höchstpunktzahl?

Epoch AI skaliert die Rohwerte so um, dass Claude 3.5 Sonnet dem Wert 130 und GPT-5 dem Wert 150 entspricht, wobei es keine Obergrenze gibt (ähnlich wie bei Elo). Absolute Zahlen haben für sich genommen keine eigenständige Bedeutung und dienen ausschließlich dem Vergleich von Modellen innerhalb derselben Modellanpassung (Fit). [2][3]

### Können Werte von vor und nach der ECI-Neuberechnung (Refit) vom 21. Dezember 2026 direkt verglichen werden?

Nein. Da der ECI Modellfähigkeiten und Benchmark-Schwierigkeiten gemeinsam über alle einbezogenen Daten hinweg berechnet, verschieben Neuberechnungen (Refits) bestehende Werte selbst dann, wenn sich die eigenen Benchmark-Ergebnisse eines Modells nicht ändern. Werte von vor und nach einem Refit sollten daher nicht direkt miteinander verglichen werden. [4][7]

### Wie weit liegen laptopfähige Open-Weight-Modelle laut Epoch AI hinter Frontier-Modellen zurück?

In seiner Analyse vom 22. Dezember 2026 (basierend auf dem Refit vom 21. Dezember) stellte Epoch AI fest, dass führende Open-Weight-Modelle mit weniger als 40 Milliarden Parametern im Durchschnitt 11,2 Monate hinter dem Frontier-Trend zurücklagen (90-%-KI: 9,8 bis 12,2), wobei sich der Abstand von 6,3 Monaten im Januar 2024 auf 16,2 Monate im Dezember 2026 vergrößerte. Bei agentischem Programmieren und MINT-Tests betrug der Rückstand rund 5 bis 7 Monate, beim Offline-Faktenabruf (SimpleQA Verified) hingegen rund 28 Monate. [4]

### Wann könnten laptopfähige offene Modelle laut Prognose von Epoch AI die Leistung von Claude Fable 5 erreichen?

Unter der Annahme, dass die aktuellen Trends anhalten und die 48-GB-Laptop-Hardware vergleichbar bleibt, prognostizierte Epoch AI, dass Open-Weight-Modelle unter 40 Milliarden Parametern gegen Mitte 2027 mit Claude Fable 5 (ECI 163,6) gleichziehen könnten, bei einem 90-%-Konfidenzintervall von Mai bis November 2027. [4]

### Sind die Datensätze und der Code des ECI öffentlich zugänglich?

Ja. Epoch AI veröffentlicht die ECI-Modellwerte und Benchmark-Ergebnisse als herunterladbare CSV-Dateien und pflegt ein öffentliches Code-Repository sowie interaktive Ansichten für allgemeine und domänenspezifische Werte. [1][3]

## Zitierfähige Sätze

- Der Epoch Capabilities Index (ECI) führt Ergebnisse aus mehr als 50 verschiedenen 0-bis-1-KI-Benchmarks auf einer einzigen linearen Skala zusammen. [1][7]
- Der ECI ging aus dem Fachartikel A Rosetta Stone for AI Benchmarks hervor (finanziert von Google DeepMind und verfasst mit dessen Forschenden für AGI Safety & Alignment), während der ECI selbst ein unabhängiges Produkt von Epoch AI ist. [1]
- Epoch AI verankert die ECI-Werte bei Claude 3.5 Sonnet = 130 und GPT-5 = 150 ohne Höchstpunktzahl; bei der Einführung entsprach ein Zuwachs von 5 Punkten in etwa einer Verdopplung des METR-Zeithorizonts. [2][3]
- Auf Basis des ECI-Refits vom 21. Dezember 2026 schätzte Epoch AI, dass Open-Weight-Modelle unter 40B Parametern im Schnitt 11,2 Monate hinter Frontier-Modellen zurücklagen (90-%-KI: 9,8 bis 12,2), wobei der Abstand von 6,3 Monaten (Januar 2024) auf 16,2 Monate (Dezember 2026) wuchs. [4]
- Das jährliche ECI-Wachstum wurde für Frontier-Modelle auf 17,2 Punkte pro Jahr geschätzt (90-%-KI: 16,6 bis 17,8), gegenüber etwa 13,5 Punkten pro Jahr für Open-Weight-Modelle unter 40B (90-%-KI: 10,9 bis 14,9). [4]
- Muse Glimmer 1.5 (30B, veröffentlicht am 18. Dezember 2026) erreichte einen ECI von 156,3 – den bis zum 22. Dezember 2026 höchsten Wert unter Open-Weight-Modellen mit weniger als 40B Parametern. [4]
- Kleine offene Modelle lagen bei Terminal-Bench 4.1, FrontierCode 2.0 und CritPt v2 rund 5 bis 7 Monate und bei SimpleQA Verified rund 28 Monate zurück. [4]
- Sollten die berechneten Trends anhalten, könnten laptopfähige offene Modelle laut Prognose von Epoch AI gegen Mitte 2027 (90-%-KI: Mai bis November 2027) das Niveau von Claude Fable 5 (ECI 163,6) erreichen. [4]

## Zeitleiste

- 2024-01-25: Beginn des Analysezeitraums von Epoch AI vom Dezember 2026 zum Entwicklungsrückstand (geschätzter Abstand zwischen Frontier- und <40B-Open-Weight-Modellen: 6,3 Monate). [4]
- 2026-12-06: HoneyHive Engineering veröffentlicht einen aktualisierten technischen Überblick zu den Benchmark-Anforderungen und Einschränkungen des ECI. [7]
- 2026-12-18: Meta AI veröffentlicht Muse Glimmer 1.5 (30B) und stellt damit bei 156,3 den ECI-Rekord für Open-Weight-Modelle unter 40B auf. [4]
- 2026-12-21: Epoch AI führt eine ECI-Neuberechnung (Refit) durch, die als Grundlage für die Analyse des Open-Weight-Rückstands vom 22. Dezember dient; GPT-Ada erreicht 177,4. [4]
- 2026-12-22: Epoch AI veröffentlicht sein Data Insight, das einen durchschnittlichen Rückstand von 11,2 Monaten (6,3 bis 16,2 Monate) für Open-Weight-Modelle unter 40B feststellt. [4]
- 2026-12-27: Die öffentlichen CSV-Dateien von Epoch AI mit ECI-Modellwerten und Benchmark-Ergebnissen tragen das Aktualisierungsdatum 27. Dezember 2026. [3]

## Quellen

1. ECI documentation - Overview. Epoch AI. https://epoch.ai/data/eci-documentation (geprüft 2026-12-27; tier 3: official site)
2. ECI documentation - FAQ. Epoch AI. https://epoch.ai/data/eci-documentation/faq (geprüft 2026-12-27; tier 3: official site)
3. Epoch Capabilities Index. Epoch AI. https://epoch.ai/eci (geprüft 2026-12-27; tier 3: official site)
4. Frontier AI performance arrives in laptop-sized open models approximately 11 months later. Epoch AI. veröffentlicht 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (geprüft 2026-12-27; tier 3: official site)
5. About us - Epoch AI. Epoch AI. https://epoch.ai/about (geprüft 2026-12-27; tier 3: official site)
6. Epoch Capabilities Index leaderboard & model scores. evals.report. https://evals.report/benchmarks/epoch-eci?tab=scores (geprüft 2026-12-27; tier 2: academic or news)
7. Epoch Capabilities Index (ECI) - Evaluate agents. HoneyHive Engineering. veröffentlicht 2026-12-06. https://www.honeyhive.ai/learn/epoch-capabilities-index (geprüft 2026-12-27; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Epoch Capabilities Index (ECI)." Version e3525455, 2026-12-27. https://mimirwiki.com/de/wiki/epoch-capabilities-index
---

Canonical page: [https://mimirwiki.com/de/wiki/epoch-capabilities-index](https://mimirwiki.com/de/wiki/epoch-capabilities-index)
