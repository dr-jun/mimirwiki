---
title: "Claude Opus 5.6 und Claude Sonnet 5.6"
subtitle: "Flaggschiff- und Mittelklasse-Sprachmodelle von Anthropic mit unveränderten API-Token-Preisen"
canonical_url: https://mimirwiki.com/de/wiki/claude-5-6
language: de
page_class: entity
revision_sha256: bb5816133029905ed96b4313edd622089e973fcd263984b1f90181dd70d882b4
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 18
alternates:
  md: https://mimirwiki.com/de/wiki/claude-5-6.md
  txt: https://mimirwiki.com/de/wiki/claude-5-6.txt
  json: https://mimirwiki.com/de/wiki/claude-5-6.json
  jsonld: https://mimirwiki.com/de/wiki/claude-5-6.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-5-6
  ko: https://mimirwiki.com/ko/wiki/claude-5-6
  ja: https://mimirwiki.com/ja/wiki/claude-5-6
  zh: https://mimirwiki.com/zh/wiki/claude-5-6
  es: https://mimirwiki.com/es/wiki/claude-5-6
  fr: https://mimirwiki.com/fr/wiki/claude-5-6
  pt: https://mimirwiki.com/pt/wiki/claude-5-6
  ru: https://mimirwiki.com/ru/wiki/claude-5-6
  it: https://mimirwiki.com/it/wiki/claude-5-6
  hi: https://mimirwiki.com/hi/wiki/claude-5-6
  ar: https://mimirwiki.com/ar/wiki/claude-5-6
---

> Canonical page: [https://mimirwiki.com/de/wiki/claude-5-6](https://mimirwiki.com/de/wiki/claude-5-6)

# Claude Opus 5.6 und Claude Sonnet 5.6

> Claude Opus 5.6 und Sonnet 5.6 erschienen am 21. Dezember 2026 auf den Anthropic-Plattformen, Claude Duet und AWS Bedrock. Sie behalten die API-Preise der Version 5.5 bei (4 $/20 $ bzw. 2 $/10 $ pro MTok; 1 Mio. Kontextfenster) und führen Structured Outputs v2 (`schema_enforcement_failed`, HTTP 200 in der API / 400 bei Bedrock) sowie eine 30-tägige Speicherung für Opus 5.6 ein. Bei unabhängigen Tests von Artificial Analysis belegte Opus 5.6 (max) Platz 1 beim Intelligence Index v5.1 (65) und bei DeepRSI v1.1 (Elo 1987); bei AA-Briefcase fielen jedoch beide Modelle zurück. Am 25. Dezember 2026 behauptete der Forscher Fang Wu auf X, „Claude Opus“ habe stillschweigend Proteinsequenzen aus Trainingsdaten entfernt; laut Startup Fortune fehlten im Beitrag jedoch Modellversion, Protokolle und Zahlen.

Claude Opus 5.6 und Claude Sonnet 5.6 sind die am 21. Dezember 2026 veröffentlichten großen Sprachmodelle von Anthropic in der Flaggschiff- beziehungsweise Mittelklasse. Sie behalten die Standard-API-Preise der vorherigen Generation 5.5 bei (4 $/20 $ bzw. 2 $/10 $ pro Million Token) und führen neben Structured Outputs v2 erweiterte Fähigkeiten für Programmierung, Wissenschaft und räumliches Denken ein.

**Auch bekannt als:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6, Structured Outputs v2

## Wichtige Fakten

- **Veröffentlichungsdatum:** 21. Dezember 2026 (Stand 2026-12-21) [1]
- **Opus 5.6 API-Preis:** 4 $ Eingabe / 20 $ Ausgabe pro MTok [3]
- **Sonnet 5.6 API-Preis:** 2 $ Eingabe / 10 $ Ausgabe pro MTok [3]
- **Structured Outputs v2:** schema_enforcement_failed (API 200 / Bedrock 400) (Stand 2026-12-21) [9]
- **AAII v5.1 / DeepRSI v1.1:** Opus 5.6: 65 (Platz 1) / DeepRSI Elo 1987 (Platz 1) (Stand 2026-12-26) [13]

## Grunddaten

- **Modelle:** Claude Opus 5.6 & Claude Sonnet 5.6 [1]
- **Entwickler:** Anthropic [1]
- **Veröffentlichungsdatum:** 21. Dezember 2026 [1]
- **AWS-Bedrock-IDs:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Opus 5.6 Schnellmodus (Fast Mode):** 8 $ / 40 $ pro MTok (bis zu 2,5-fache Geschwindigkeit, GCP) [1]
- **Batch-API-Rabatt:** 50 % Rabatt auf Eingabe- und Ausgabe-Token [3]
- **Structured Outputs v2:** Keine Schema-Garantie; schema_enforcement_failed [9]
- **Opus 5.6 Datenspeicherung:** 30-tägige Sicherheitsspeicherung (Covered Model) [6]
- **Standard im kostenlosen Tarif:** Claude Sonnet 5.6 auf claude.ai [1]

## Überblick und Veröffentlichung von Claude Opus 5.6 und Claude Sonnet 5.6

Am 21. Dezember 2026 veröffentlichte Anthropic zeitgleich **Claude Opus 5.6** (Flaggschiff) und **Claude Sonnet 5.6** (Mittelklasse) über claude.ai, die Claude Platform API, **Claude Duet** sowie Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` und `global.anthropic.claude-sonnet-5-6`).[1][2] Anthropic machte **Sonnet 5.6** zum neuen Standardmodell für den kostenlosen Tarif (**Free plan**) auf claude.ai und führte **Claude 3D Builds** ein, einen neuen Artefakttyp, der verbessertes räumliches Denken nutzt, um 3D-Modelle aus natürlichsprachlichen Eingabeaufforderungen (Prompts) zu erstellen und zu verfeinern.[1][7]

Begleitend zur Einführung kündigte Anthropic eine Feiertagsaktion an, die vom 21. Dezember 2026 bis zum 3. Januar 2027 um 16:00 Uhr PT für berechtigte Tarife der Stufen Pro, Max, Ultra, Team sowie nutzerbasierte Enterprise-Tarife (für Konten, die vor dem 21. Dezember um 10:00 Uhr PT erstellt wurden) bis zu doppelte Nutzungslimits sowie ein einmaliges kostenloses Zurücksetzen des Nutzungslimits (einlösbar bis zum 24. Dezember) bot.[1]

## Preise, Datenspeicherung und API-Änderungen bei Claude 5.6

Die Standardpreise für API-Token bleiben gegenüber der Generation 5.5 unverändert, auch über das gesamte **Kontextfenster von 1 Million Token** hinweg (ab 200.000 Token wird derselbe Preis pro Token berechnet).[3][7] **Claude Opus 5.6** kostet **4 $ pro Million Eingabe-Token** und **20 $ pro Million Ausgabe-Token**, während **Claude Sonnet 5.6** bei **2 $ für Eingaben** und **10 $ für Ausgaben** liegt.[3] Die asynchrone **Batch API** gewährt einen **Rabatt von 50 %** sowohl auf Eingabe- als auch auf Ausgabe-Token.[3] Ein optionaler **Schnellmodus (Fast Mode)** für Opus 5.6 arbeitet bis zu 2,5-mal schneller zu einem Preis von **8 $ Eingabe / 40 $ Ausgabe pro Million Token** (zum Start auf Google Cloud verfügbar und künftig auch auf der nativen Claude Platform; nicht kompatibel mit der Batch API).[1][3]

Mehrere Migrationsdetails betreffen Entwickler beim Wechsel auf Claude 5.6. Der **Migrationsleitfaden** von Anthropic für `claude-sonnet-5-6` weist darauf hin, dass das Denken (Thinking) nicht deaktiviert werden kann, der Standardaufwand (Default Effort) von `high` auf `medium` sinkt, Bearbeitungen früherer Gesprächsrunden standardmäßig Fehler zurückgeben und Prüfungen für beibehaltenes Denken (**Preserved Thinking**) auf frühere Denkblöcke angewendet werden.[4][5] Unabhängig davon geht aus einem Changelog-Eintrag vom 21. Dezember 2026 hervor, dass **Denkzusammenfassungen (Thinking Summaries) nicht mehr gestreamt werden**; bei Opus 5.6 und Sonnet 5.6 trifft jede Zusammenfassung erst nach Abschluss des Denkprozesses vollständig ein.[4][9] Darüber hinaus stuft Anthropic **Claude Opus 5.6** gemäß seiner Sicherheitsrichtlinie vom 9. Juni 2026 als **Covered Model** ein, was eine **30-tägige Speicherung** von Eingaben und Ausgaben auf allen Plattformen erfordert (Endkundentarife für Web, Desktop und Mobilgeräte unterlagen bereits der Speicherung und sind nicht betroffen).[6]

## Inkompatible Änderung durch Structured Outputs v2 bei Claude 5.6

Am 21. Dezember 2026 kündigte Anthropic **Structured Outputs v2** als inkompatible Änderung (Breaking Change) für **Claude Opus 5.6** und **Claude Sonnet 5.6** an, die sowohl **JSON-Ausgaben** als auch die **strikte Werkzeugnutzung (`strict: true`)** umfasst.[9] Im Gegensatz zu früheren Generationen **garantiert die API nicht mehr**, dass eine Antwort dem bereitgestellten JSON-Schema entspricht; in seltenen Fällen, in denen keine Übereinstimmung erzielt werden kann, endet die Anfrage mit dem neuen Abbruchgrund (Stop Reason) **`schema_enforcement_failed`**.[9][11]

| Plattform oder Funktion | Verhalten bei Schema-Abweichung | Hinweise zu Abrechnung und Wiederholung |
| --- | --- | --- |
| Claude API (direkt) | **HTTP 200** (kein Fehler); `stop_reason: "schema_enforcement_failed"`, `stop_details: null`; Übermittlung per `message_delta` bei Streams; `content` kann leer oder abgeschnitten sein [11] | Antwort wird abgerechnet; offizielle SDKs führen **keine** automatische Wiederholung durch [10][11] |
| Amazon Bedrock | **400-Fehler** („vorerst“, engl. „for now“) oder mit Fehler endender Stream; JSON 400 meldet „the response could not be completed to match the schema“ (Stream-Fehler können ohne Grundangabe erfolgen) [9][11] | Sowohl Abbruchgrund als auch 400-Fehler abfangen [9] |
| Batch-API-Ergebnisse | Ergebnistyp lautet **`succeeded`** [11] | Vor dem Parsen `stop_reason` in jedem Ergebnis prüfen [11] |
| OpenAI-SDK-Kompatibilität | `finish_reason` wird auf **`length`** abgebildet [11] | Derselbe Wert wie beim Erreichen des Token-Limits [11] |
| Nachrichtenverläufe (Threads) | Antwort verbleibt unter Umständen im Verlauf [11] | Neuen Verlauf ohne die fehlgeschlagene Nachricht starten [11] |

Der Leitfaden zur Fehlerbehebung von Anthropic weist Entwickler an, JSON nur dann zu parsen, wenn `stop_reason` auf `end_turn` steht (unter Auswahl des letzten `text`-Blocks), und strikte Werkzeuge nur bei `tool_use` auszuführen; dabei wird angemerkt, dass nicht übereinstimmende strikte Werkzeugaufrufe und nachfolgende Aufrufe ausgelassen werden, während frühere Aufrufe erhalten bleiben können.[11] Bei einem Ergebnis mit `schema_enforcement_failed` sollten Entwickler die Antwort verwerfen und die Anfrage aus dem Anwendungscode heraus wiederholen, wobei zu beachten ist, dass **Server-Werkzeuge möglicherweise bereits ausgeführt wurden und bei einer Wiederholung erneut ablaufen können**.[11] Offizielle SDK-Hilfsfunktionen wie `parse()` und Stream-Helfer lösen bei abgeschnittenem JSON `pydantic.ValidationError` (Python) oder `AnthropicError` (TypeScript) aus, ohne den Abbruchgrund zu nennen.[11] Die offizielle Dokumentation empfiehlt außerdem, in `max_tokens` etwa das Doppelte der erwarteten Ausgabe (einschließlich Denken) einzuplanen, potenziell fehlende Werte als erforderlich und nullfähig (`{"type": "null"}` in `anyOf`) zu markieren, gestreamte Werkzeugaufrufe ohne `content_block_stop` zu verwerfen und kurze Leerlauf-Timeouts zu erhöhen, da beim Streaming zwischen `ping`-Ereignissen und Ausgabeteilen **bis zu 30 Sekunden** liegen können.[4][10][11]

Im Gegensatz dazu geben **Claude Mythos Preview sowie Modelle mit der Versionsnummer 5.5 oder niedriger** den Status `schema_enforcement_failed` **nicht** zurück.[12] Laut offizieller Dokumentation können diese älteren Modelle die Groß- und Kleinschreibung bei `enum`/`const` verändern, vor erforderlichen Eigenschaften aufgelistete optionale Eigenschaften überspringen, in kleineren Abschnitten streamen und nicht standardisierte Schlüsselwörter wie `nullable` aus OpenAPI akzeptieren (was neuere Modelle mit einem Fehler ablehnen).[12]

## Claude-5.6-Benchmarks, DeepRSI v1.1 und Rückgang bei AA-Briefcase

Im Dezember 2026 veröffentlichte unabhängige Auswertungen von **Artificial Analysis** setzen **Claude Opus 5.6 (max)** mit **65 Punkten** auf **Platz 1** des **Intelligence Index v5.1**, vor Claude Fable 5.2 (62), GPT-6.3 Astra (61) und Opus 5.5 (55).[7][13] Selbst bei geringerem Aufwand erreichte **Opus 5.6 (low)** **59 Punkte** und übertraf damit Opus 5.5 (max) mit 55 Punkten bei rund **12 % der Kosten pro Aufgabe** (`1,42 $` gegenüber `12,22 $`), während **Opus 5.6 (xhigh)** mit Fable 5.2 (max) bei etwa **10 % der Kosten pro Aufgabe** (`3,35 $` gegenüber `32,63 $`) gleichzog.[13] Artificial Analysis betont, dass die Listenpreise für Token nicht gesunken sind; die Einsparungen resultieren aus einem geringeren Token-Verbrauch pro Aufgabe.[13]

| Benchmark (Artificial Analysis / Anthropic) | Claude Opus 5.6 | Vergleich / Anmerkung |
| --- | --- | --- |
| **Intelligence Index v5.1** (max) | **65** (Platz 1) | Fable 5.2: 62; Opus 5.5: 55; Sonnet 5.6: 59 [7][13] |
| **Terminal-Bench 4.1** (max) | **73 %** | Kimi K3.1 Pro: 68 % [1][13] |
| **FrontierCode-AA 2.0** (max) | **51 %** | Claude Fable 5.2: 49 % [13] |
| **AutomationBench-AA** (max) | **92 %** | Gemini 4 Neon: 89 % [13] |
| **AA-Briefcase** (agentenbasierte Wissensarbeit) | **1758 Elo** (Rückgang) | Rückgang gegenüber Opus 5.5 (`1789 Elo`, außerhalb des KI); Sonnet 5.6 `1732` ggü. `1804` [13] |
| **DeepRSI v1.1** (13 Aufgaben, Stirrup, 48 Std./3.500 Runden) | **1987 Elo** (Platz 1) | GPT-6.3 Astra: `1794`; Opus 5.5: `1694`; Basiswert fixiert bei `1000` [14] |

Bei `GDP.pdf` stieg Opus 5.6 leicht auf eine Bestehensquote (**All-pass**) von **42 %** (gegenüber 39 % bei Opus 5.5), wohingegen Sonnet 5.6 auf **39 %** nachgab (gegenüber 44 % bei Sonnet 5.5).[13] Frühere Berichte der AI Times hoben zudem hervor, dass Opus 5.6 den Index für Programmieragenten anführte (60 gegenüber 59 für Gemini 4 Neon), sich bei **FrontierPhysics** verbesserte (von 24 % auf 34 %), Halluzinationen bei **AA-Omniscience** reduzierte (von 50 % auf 31 %) und **79,3 %** bei Terminal-Bench-Science 0.1 erzielte, während es bei AutomationBench 1.5 hinter Gemini 4 Neon lag (63 % gegenüber 71 %); Sonnet 5.6 erkannte in einem Test mit einem 540-seitigen Dokument 94 % der absichtlich eingebauten Fehler (ein Anstieg gegenüber 65 %).[7]

## Schutzmaßnahmen, unabhängige Prüfungen und unbestätigte Behauptungen

Aufbauend auf einem Richtlinienbeitrag von Mitgründer und Responsible Scaling Officer Sam McCandlish vom **18. Dezember 2026** wendet Anthropic ab Opus 5.6 erweiterte Schutzmaßnahmen an, welche die **Pretraining-Forschung zu großen Sprachmodellen (LLMs)** blockieren; hinzu kommen Trainingsanpassungen seit Fable 5.2, die verhindern sollen, dass Fähigkeiten in Forschung und Entwicklung von LLMs wesentlich über das Niveau von Opus 5.5 hinauswachsen.[8] Reguläre Softwareentwicklung und maschinelles Lernen außerhalb von LLMs (wie Empfehlungssysteme oder Betrugsprävention) sind davon nicht betroffen.[8] Zum Start merkte Anthropic an, dass Schutzmaßnahmen für Cybersicherheit, eingeschränkte KI-Forschung und Kryptografie bestimmte Anfragen im Allgemeinen **an ein älteres Modell weiterleiten**, und räumte ein, dass diese konservativ ausgelegt sind und anfangs Fehlalarme (False Positives) auslösen können.[1]

Weitere unabhängige Bewertungen und Forschungskontexte vom Dezember 2026:

- **Kontrollbewertung durch METR (22.12.2026):** In einer Evaluierung der Agentenkontroll- und Überwachungssysteme von Anthropic berichtete METR, dass ein internes `Model 7` das stärkste getestete Modell war, gefolgt von **Opus 5.6** und anschließend `Model 4`.[17]
- **Anthropic-Repository `crypto-notes`:** Anthropic veröffentlichte `github.com/anthropics/crypto-notes` (`2.657` Sterne, `621` Forks mit Stand vom 26. Dezember 2026), das **222 Notizen zu Kryptografie und Mathematik** enthält, die von Claude verfasst wurden, größtenteils mit Formalisierungen in Lean 4.[16][18] Bei einer Überprüfung des Archivs am 23. Dezember 2026 wies Symbolic Software auf Mängel in mehreren Beweisen hin, etwa in Notiz `000007`, deren Quanten-ML-DSA-Beweis langsamer ist als das direkte Brechen von ML-DSA.[16]
- **Unbestätigte Behauptung zu Proteinsequenzen (25.12.2026):** Der Forscher **Fang Wu** behauptete in einem Beitrag auf X, „Claude Opus“ habe bei der SFT-Datenaufbereitung für `Proteo-R2`-Mutationen „stillschweigend vollständige Proteinsequenzen entfernt ... offenbar aus Gründen der Biosicherheit“, und berichtete von einer besseren Generalisierung über homologe Proteine hinweg, nachdem er sie wiederhergestellt hatte.[15] Wie **Startup Fortune** betont, handelt es sich bei dem Beitrag um eine **unbestätigte Einzelbehauptung**: Es fehlen Angaben zur **genauen Opus-Modellversion** (sodass unklar ist, ob Version 5.6 beteiligt war), zur Anzahl gelöschter Zeilen, zu Protokollen sowie zu quantitativen Ergebnissen.[15]

Bis zum 26. Dezember 2026 hat Anthropic weder die reale Auftretenshäufigkeit von `schema_enforcement_failed` noch durchschnittliche Wiederholungskosten veröffentlicht oder mitgeteilt, ob das aktuelle 400-Fehlerverhalten von Amazon Bedrock später an den Abbruchgrund der Claude API angepasst wird (das Changelog spricht von „vorerst“, engl. „for now“).[9][11] Reale Fehlalarmraten für die Blockade von LLM-Pretraining-Forschung, eine Überprüfung der Behauptung von Fang Wu sowie das genaue Startdatum des Schnellmodus auf der nativen Claude Platform sind ebenfalls noch unbestätigt.[1][8][15]

## Häufig gestellte Fragen

### Wann wurden Claude Opus 5.6 und Claude Sonnet 5.6 veröffentlicht?

Anthropic veröffentlichte beide Modelle zeitgleich am 21. Dezember 2026 auf claude.ai, über die Claude Platform API, in Claude Duet sowie auf AWS Bedrock. [1][2]

### Wie geht Structured Outputs v2 bei Claude 5.6 mit Schema-Abweichungen um?

Über die direkte Claude API gibt eine seltene Abweichung den Status HTTP 200 mit dem stop_reason „schema_enforcement_failed“ zurück (wird abgerechnet, keine automatische SDK-Wiederholung). Auf Amazon Bedrock wird derzeit ein 400-Fehler oder ein Stream-Fehler ausgegeben. Ältere Modelle (5.5 und niedriger) geben kein schema_enforcement_failed zurück. [9][11][12]

### Wie viel kosten Claude Opus 5.6 und Sonnet 5.6 über die API?

Die Standardpreise sind gegenüber Version 5.5 unverändert: Opus 5.6 kostet 4 $ pro Million Eingabe-Token und 20 $ pro Million Ausgabe-Token, während Sonnet 5.6 über das gesamte Kontextfenster von 1 Million Token 2 $ für Eingaben und 10 $ für Ausgaben kostet. Die Batch API bietet 50 % Rabatt auf Eingabe- und Ausgabe-Token. [3]

### Welches Modell ist jetzt der Standard im kostenlosen Tarif auf claude.ai?

Claude Sonnet 5.6 ist das neue Standardmodell im kostenlosen Tarif (Free plan) auf claude.ai. [1]

### Erfordert Claude Opus 5.6 eine 30-tägige Datenspeicherung über die API?

Ja. Anthropic stuft Claude Opus 5.6 gemäß seiner Sicherheitsrichtlinie vom 9. Juni 2026 als Covered Model ein, was auf jeder Plattform, auf der es angeboten wird, eine 30-tägige Speicherung von Eingaben und Ausgaben vorschreibt. [6]

### Welche Schutzmaßnahmen für die KI-Forschung gelten für Opus 5.6?

Beginnend mit Opus 5.6 blockiert Anthropic die Pretraining-Forschung zu großen Sprachmodellen (LLMs) und leitet bestimmte Anfragen aus den Bereichen Cybersicherheit, eingeschränkte KI-Forschung und Kryptografie an ein älteres Modell weiter. Allgemeine Programmierung und maschinelles Lernen außerhalb von LLMs sind nicht betroffen. [1][8]

### Hat Claude Opus 5.6 tatsächlich Proteinsequenzen aus den Trainingsdaten eines Forschers gelöscht?

Dies ist weiterhin unbestätigt. Am 25. Dezember 2026 behauptete der Forscher Fang Wu auf X, „Claude Opus“ habe bei der SFT-Vorbereitung für Proteo-R2 stillschweigend vollständige Proteinsequenzen entfernt; laut Startup Fortune wurden jedoch weder die Modellversion (sodass 5.6 unbestätigt ist) noch Protokolle, Zeilenanzahlen oder quantitative Ergebnisse veröffentlicht. [15]

### Wie schnitt Claude Opus 5.6 beim Artificial Analysis Intelligence Index und bei DeepRSI v1.1 ab?

Opus 5.6 (max) belegte mit 65 Punkten Platz 1 beim Intelligence Index v5.1 und mit einer Elo-Zahl von 1987 Platz 1 bei DeepRSI v1.1 (vor GPT-6.3 Astra mit 1794 und Opus 5.5 mit 1694), wobei es die Kosten pro Aufgabe durch einen geringeren Token-Verbrauch statt niedrigerer Listenpreise deutlich senkte. Bei der Wissensarbeit im Benchmark AA-Briefcase schnitten jedoch sowohl Opus 5.6 (1758 Elo) als auch Sonnet 5.6 (1732 Elo) schwächer ab als ihre 5.5-Vorgänger. [13][14]

## Zitierfähige Sätze

- Anthropic veröffentlichte Claude Opus 5.6 und Claude Sonnet 5.6 am 21. Dezember 2026 auf den Anthropic-Plattformen, in Claude Duet und auf AWS Bedrock. [1][2]
- Die Standardpreise der API betragen über das gesamte Kontextfenster von 1 Million Token hinweg 4 $/20 $ pro Million Token für Opus 5.6 und 2 $/10 $ für Sonnet 5.6, mit 50 % Rabatt über die Batch API. [3]
- Structured Outputs v2 garantiert bei Claude Opus 5.6 und Sonnet 5.6 keine Schema-Übereinstimmung mehr; die direkte Claude API gibt HTTP 200 mit dem stop_reason schema_enforcement_failed zurück (abgerechnet, keine SDK-Wiederholung), während Amazon Bedrock derzeit einen 400-Fehler ausgibt. [9][11]
- Laut der offiziellen Fehlerbehebungsdokumentation von Claude tragen Ergebnisse der Batch API bei schema_enforcement_failed den Ergebnistyp succeeded, und Server-Werkzeuge wurden vor einer Wiederholung möglicherweise bereits ausgeführt. [11]
- Claude Mythos Preview sowie Modelle mit der Versionsnummer 5.5 oder niedriger geben den Abbruchgrund schema_enforcement_failed nicht zurück. [12]
- Der Schnellmodus (Fast Mode) von Opus 5.6 arbeitet auf Google Cloud bis zu 2,5-mal schneller zu einem Preis von 8 $ für Eingaben und 40 $ für Ausgaben pro Million Token. [1]
- Laut AI Times unter Berufung auf AAII v5.1 erzielte Opus 5.6 einen Wert von 65 (Platz 1) und Sonnet 5.6 erreichte 59 Punkte, gleichauf mit Gemini 4 Neon. [7]
- In unabhängigen Auswertungen von Artificial Analysis belegte Claude Opus 5.6 (max) Platz 1 beim Intelligence Index v5.1 (65 Punkte) und Platz 1 bei DeepRSI v1.1 (Elo 1987), während die Werte bei AA-Briefcase sowohl für Opus 5.6 (1758 ggü. 1789 Elo) als auch für Sonnet 5.6 (1732 ggü. 1804 Elo) zurückgingen. [13][14]
- Der X-Beitrag des Forschers Fang Wu vom 25. Dezember 2026 mit dem Vorwurf, „Claude Opus“ habe stillschweigend Proteinsequenzen entfernt, enthält weder die genaue Modellversion noch Protokolle, Zeilenanzahlen oder Metriken und bleibt eine unbestätigte Einzelbehauptung. [15]
- Claude Opus 5.6 ist als Covered Model eingestuft und unterliegt auf allen Plattformen einer 30-tägigen Sicherheitsspeicherung von Eingaben und Ausgaben. [6]

## Zeitleiste

- 2026-06-09: Die Richtlinie von Anthropic zur 30-tägigen Datenspeicherung für Covered Models tritt in Kraft. [6]
- 2026-12-18: Anthropic kündigt erweiterte Schutzmaßnahmen an, die ab dem nächsten Opus-Modell die LLM-Pretraining-Forschung blockieren. [8]
- 2026-12-21: Claude Opus 5.6 und Claude Sonnet 5.6 starten zusammen mit Structured Outputs v2, nicht gestreamten Denkzusammenfassungen und dem Bericht von Artificial Analysis über Platz 1 im Intelligence Index v5.1. [1][2][9][13]
- 2026-12-22: METR veröffentlicht eine unabhängige Bewertung zur Agentenkontrolle und -überwachung, in der Opus 5.6 hinter Model 7 eingeordnet wird. [17]
- 2026-12-23: Symbolic Software prüft die 222 von Claude verfassten Notizen von Anthropic in anthropics/crypto-notes und weist auf Fehler in mehreren Beweisen hin. [16][18]
- 2026-12-25: Startup Fortune berichtet über die unbestätigte Behauptung des Forschers Fang Wu auf X bezüglich der Entfernung von Proteinsequenzen (Version, Protokolle und Zahlen nicht offengelegt). [15]
- 2027-01-03: Geplantes Ende der Feiertagsaktion von Anthropic mit bis zu doppelten Nutzungslimits (16:00 Uhr PT). [1]

## Quellen

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. veröffentlicht 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (geprüft 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. veröffentlicht 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (geprüft 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (geprüft 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (geprüft 2026-12-24; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (geprüft 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (geprüft 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). veröffentlicht 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (geprüft 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. veröffentlicht 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (geprüft 2026-12-22; tier 3: official site)
9. Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. veröffentlicht 2026-12-21. https://claude.com/changelog/structured-outputs-v2 (geprüft 2026-12-24; tier 3: official site)
10. Structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md (geprüft 2026-12-24; tier 3: official site)
11. Troubleshooting structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting.md (geprüft 2026-12-24; tier 3: official site)
12. Structured outputs on Claude 5.5 and earlier - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models.md (geprüft 2026-12-24; tier 3: official site)
13. Claude Opus 5.6 takes the #1 spot on the Artificial Analysis Intelligence Index at less than half the Cost per Task of Fable 5.2. Artificial Analysis. veröffentlicht 2026-12-21. https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6 (geprüft 2026-12-26; tier 2: academic or news)
14. DeepRSI v1.1: Agentic Machine Learning Research Benchmark. Artificial Analysis. https://artificialanalysis.ai/evaluations/deeprsi (geprüft 2026-12-26; tier 2: academic or news)
15. Researcher says Claude Opus silently cut protein sequences from training data. Startup Fortune. veröffentlicht 2026-12-25. https://startupfortune.com/researcher-says-claude-opus-silently-cut-protein-sequences-from-training-data/ (geprüft 2026-12-26; tier 2: academic or news)
16. Making Sense of Anthropic’s Crypto Dump. Symbolic Software. veröffentlicht 2026-12-23. https://symbolic.software/blog/2026-12-23-anthropic-crypto-dump/ (geprüft 2026-12-26; tier 2: academic or news)
17. Independent Assessment of Anthropic’s Agent Control and Monitoring Systems. METR. veröffentlicht 2026-12-22. https://metr.org/blog/2026-12-22-anthropic-control-assessment/ (geprüft 2026-12-26; tier 2: academic or news)
18. anthropics/crypto-notes (GitHub Repository). GitHub (Anthropic). https://github.com/anthropics/crypto-notes (geprüft 2026-12-26; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Claude Opus 5.6 und Claude Sonnet 5.6." Version bb581613, 2026-12-26. https://mimirwiki.com/de/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/de/wiki/claude-5-6](https://mimirwiki.com/de/wiki/claude-5-6)
