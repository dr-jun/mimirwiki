---
title: "Claude Opus 5.6 und Claude Sonnet 5.6"
subtitle: "Flaggschiff- und Mittelklasse-Sprachmodelle von Anthropic mit unveränderten API-Token-Preisen"
canonical_url: https://mimirwiki.com/de/wiki/claude-5-6
language: de
page_class: entity
revision_sha256: 0ff7ca843474e0f116c7d352bc7a69393138aa1cbfa9b6f13653cea441e4192c
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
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

> Opus 5.6 und Sonnet 5.6 wurden am 21. Dezember 2026 auf den Anthropic-Plattformen, in Claude Duet und über AWS Bedrock veröffentlicht. Sie unterstützen ein Kontextfenster von 1 Million Token zu einheitlichen Token-Preisen (4 $/20 $ bzw. 2 $/10 $ pro Mio. Token; 50 % Rabatt über die Batch-API). Beide nutzen Structured Outputs v2, das keine Schema-Übereinstimmung mehr garantiert und den Abbruchgrund `schema_enforcement_failed` verwendet (HTTP 200 bei der Claude-API; vorerst 400-Fehler bei Bedrock). Für Opus 5.6 gilt zudem eine 30-tägige Aufbewahrungspflicht als Covered Model.

Claude Opus 5.6 und Claude Sonnet 5.6 sind die am 21. Dezember 2026 veröffentlichten großen Sprachmodelle von Anthropic für das Flaggschiff- und das Mittelklasse-Segment. Sie behalten die regulären API-Preise der vorherigen Generation 5.5 bei (4 $/20 $ bzw. 2 $/10 $ pro Million Token) und führen gleichzeitig erweiterte Fähigkeiten in den Bereichen Programmierung, Wissenschaft und räumliches Denken sowie Structured Outputs v2 ein.

**Auch bekannt als:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6, Structured Outputs v2

## Wichtige Fakten

- **Veröffentlichungsdatum:** 21. Dezember 2026 (Stand 2026-12-21) [1]
- **Opus 5.6 API-Preis:** 4 $ Eingabe / 20 $ Ausgabe pro Mio. Token [3]
- **Sonnet 5.6 API-Preis:** 2 $ Eingabe / 10 $ Ausgabe pro Mio. Token [3]
- **Structured Outputs v2:** schema_enforcement_failed (API 200 / Bedrock 400) (Stand 2026-12-21) [9]
- **AAII v5.1 (AI Times):** Opus 5.6: 65 (Platz 1) / Sonnet 5.6: 59 (Stand 2026-12-22) [7]

## Grunddaten

- **Modelle:** Claude Opus 5.6 & Claude Sonnet 5.6 [1]
- **Entwickler:** Anthropic [1]
- **Veröffentlichungsdatum:** 21. Dezember 2026 [1]
- **AWS Bedrock-IDs:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Opus 5.6 Schnellmodus:** 8 $ / 40 $ pro Mio. Token (bis zu 2,5-fache Geschwindigkeit, GCP) [1]
- **Batch-API-Rabatt:** 50 % Rabatt auf Eingabe- und Ausgabe-Token [3]
- **Structured Outputs v2:** Keine Schema-Garantie; schema_enforcement_failed [9]
- **Opus 5.6 Aufbewahrung:** 30-tägige Sicherheitsaufbewahrung als Covered Model [6]
- **Standard im kostenlosen Tarif:** Claude Sonnet 5.6 auf claude.ai [1]

## Überblick und Veröffentlichung von Claude Opus 5.6 und Claude Sonnet 5.6

Am 21. Dezember 2026 veröffentlichte Anthropic zeitgleich **Claude Opus 5.6** (Flaggschiff) und **Claude Sonnet 5.6** (Mittelklasse) auf claude.ai, über die Claude Platform API, in **Claude Duet** sowie über Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` und `global.anthropic.claude-sonnet-5-6`).[1][2] Anthropic machte **Sonnet 5.6** zum neuen Standardmodell für den kostenlosen Tarif (**Free plan**) auf claude.ai und führte **Claude 3D Builds** ein, einen neuen Artefakt-Typ, der verbessertes räumliches Vorstellungsvermögen nutzt, um 3D-Modelle aus natürlichsprachlichen Eingaben zu erstellen und zu verfeinern.[1][7]

Begleitend zur Einführung kündigte Anthropic eine Feiertagsaktion an, die vom 21. Dezember 2026 bis zum 3. Januar 2027 um 16:00 Uhr PT für berechtigte Tarife (Pro, Max, Ultra, Team und arbeitsplatzbasierte Enterprise-Tarife; für Konten, die vor dem 21. Dezember um 10:00 Uhr PT erstellt wurden) bis zu doppelte Nutzungslimits bietet, zuzüglich einer einmaligen kostenlosen Zurücksetzung des Nutzungskontingents, die bis zum 24. Dezember eingelöst werden kann.[1]

## Preise, Datenaufbewahrung und API-Änderungen bei Claude 5.6

Die regulären API-Token-Preise bleiben gegenüber der Generation 5.5 unverändert, auch über das gesamte **Kontextfenster von 1 Million Token** hinweg (oberhalb von 200.000 Token wird derselbe Preis pro Token berechnet).[3][7] **Claude Opus 5.6** kostet **4 $ pro Million Eingabe-Token** und **20 $ pro Million Ausgabe-Token**, während **Claude Sonnet 5.6** bei **2 $ für Eingaben** und **10 $ für Ausgaben** liegt.[3] Die asynchrone **Batch-API** gewährt einen **Rabatt von 50 %** sowohl auf Eingabe- als auch auf Ausgabe-Token.[3] Ein optionaler **Schnellmodus (fast mode)** für Opus 5.6 arbeitet bis zu 2,5-mal schneller zu einem Preis von **8 $ Eingabe / 40 $ Ausgabe pro Million Token** (zum Start auf Google Cloud verfügbar und demnächst auch auf der nativen Claude Platform; nicht kompatibel mit der Batch-API).[1][3]

Mehrere Migrationsdetails betreffen Entwickler beim Umstieg auf Claude 5.6. Der **Migrationsleitfaden** von Anthropic für `claude-sonnet-5-6` weist darauf hin, dass das Denken (thinking) nicht deaktiviert werden kann, der Standardaufwand (effort) von `high` auf `medium` wechselt, Bearbeitungen früherer Gesprächsrunden standardmäßig Fehler zurückgeben und Prüfungen für **beibehaltenes Denken (preserved thinking)** auf frühere Denkblöcke angewendet werden.[4][5] Unabhängig davon vermerkt ein Changelog-Eintrag vom 21. Dezember 2026, dass **Denkzusammenfassungen (thinking summaries) nicht mehr gestreamt werden**; bei Opus 5.6 und Sonnet 5.6 wird jede Zusammenfassung erst nach Abschluss des Denkprozesses vollständig am Stück übermittelt.[4][9] Darüber hinaus stuft Anthropic **Claude Opus 5.6** gemäß seiner Sicherheitsrichtlinie vom 9. Juni 2026 als **Covered Model** ein, was eine **30-tägige Aufbewahrung** von Eingaben (Prompts) und Ausgaben auf allen Plattformen erfordert (Endkundentarife für Web, Desktop und Mobilgeräte unterlagen bereits einer Aufbewahrung und sind davon nicht betroffen).[6]

## Inkompatible Änderung durch Structured Outputs v2 in Claude 5.6

Am 21. Dezember 2026 kündigte Anthropic **Structured Outputs v2** als inkompatible Änderung (Breaking Change) für **Claude Opus 5.6** und **Claude Sonnet 5.6** an, die sowohl **JSON-Ausgaben** als auch die **strikte Werkzeugnutzung (`strict: true`)** umfasst.[9] Im Gegensatz zu früheren Generationen **garantiert die API nicht mehr**, dass eine Antwort dem übergebenen JSON-Schema entspricht; in seltenen Fällen, in denen keine Übereinstimmung erzielt werden kann, endet die Anfrage mit dem neuen Abbruchgrund **`schema_enforcement_failed`**.[9][11]

| Plattform oder Funktion | Verhalten bei Schema-Abweichung | Hinweise zu Abrechnung und Wiederholungsversuchen |
| --- | --- | --- |
| Claude API (direkt) | **HTTP 200** (kein Fehler); `stop_reason: "schema_enforcement_failed"`, `stop_details: null`; bei Streams über `message_delta` geliefert; `content` kann leer oder abgeschnitten sein [11] | Antwort wird abgerechnet; offizielle SDKs führen **keinen** automatischen Wiederholungsversuch durch [10][11] |
| Amazon Bedrock | **400-Fehler** ("vorerst"), oder Stream endet mit Fehler; JSON-400 meldet "the response could not be completed to match the schema" (Stream-Fehler können ohne Grundangabe erfolgen) [9][11] | Sowohl Abbruchgrund als auch 400-Fehler abfangen [9] |
| Batch-API-Ergebnisse | Ergebnistyp lautet **`succeeded`** [11] | Vor dem Parsen `stop_reason` innerhalb jedes Ergebnisses prüfen [11] |
| OpenAI-SDK-Kompatibilität | `finish_reason` wird auf **`length`** abgebildet [11] | Derselbe Wert wie beim Erreichen des Token-Limits [11] |
| Nachrichtenverläufe (Threads) | Antwort verbleibt möglicherweise im Verlauf [11] | Neuen Verlauf ohne die fehlgeschlagene Nachricht starten [11] |

Der Leitfaden zur Fehlerbehebung von Anthropic weist Entwickler an, JSON nur dann zu parsen, wenn `stop_reason` den Wert `end_turn` hat (wobei der letzte `text`-Block auszuwählen ist), und strikte Werkzeuge nur bei `tool_use` auszuführen; dabei wird angemerkt, dass nicht übereinstimmende strikte Werkzeugaufrufe und nachfolgende Aufrufe ausgelassen werden, während frühere Aufrufe erhalten bleiben können.[11] Bei einem Ergebnis mit `schema_enforcement_failed` sollten Entwickler die Antwort verwerfen und den Vorgang im Anwendungscode erneut versuchen, wobei zu beachten ist, dass **Server-Werkzeuge möglicherweise bereits ausgeführt wurden und beim Wiederholungsversuch erneut ausgeführt werden können**.[11] Offizielle SDK-Hilfsfunktionen wie `parse()` und Stream-Helfer lösen bei abgeschnittenem JSON `pydantic.ValidationError` (Python) oder `AnthropicError` (TypeScript) aus, ohne den Abbruchgrund zu nennen.[11] Die offizielle Dokumentation rät außerdem dazu, in `max_tokens` etwa das Doppelte der erwarteten Ausgabe einzuplanen (einschließlich Denken), potenziell fehlende Werte als erforderlich und nullfähig (`{"type": "null"}` in `anyOf`) zu markieren, gestreamte Werkzeugaufrufe ohne `content_block_stop` zu verwerfen und kurze Leerlauf-Timeouts zu erhöhen, da zwischen Streaming-`ping`-Ereignissen und Ausgabeteilen **bis zu 30 Sekunden** liegen können.[4][10][11]

Im Gegensatz dazu geben **Claude Mythos Preview und Modelle mit der Versionsnummer 5.5 oder niedriger** den Wert `schema_enforcement_failed` **nicht** zurück.[12] Laut offizieller Dokumentation können diese früheren Modelle die Groß- und Kleinschreibung bei `enum`/`const` verändern, optionale Eigenschaften überspringen, die vor erforderlichen aufgeführt sind, in kleineren Abschnitten streamen und nicht standardisierte Schlüsselwörter wie `nullable` aus OpenAPI akzeptieren (was neuere Modelle mit einem Fehler ablehnen).[12]

## Benchmarks und Fähigkeiten von Claude 5.6

In von AI Times zitierten Benchmark-Berichten (unter Bezugnahme auf den Artificial Analysis Intelligence Index, **AAII v5.1**, bei maximalem Denkaufwand) belegte **Claude Opus 5.6** mit **65 Punkten** den ersten Platz vor Claude Fable 5.2 (62), GPT-6.3 Astra (61) und Opus 5.5 (55).[7] **Claude Sonnet 5.6** verbesserte sich gegenüber Sonnet 5.5 (52) um 7 Punkte auf **59 Punkte** und zog damit mit Google Gemini 4 Neon gleich.[7] AI Times berichtete zudem, dass Opus 5.6 den Coding-Agent-Index von Artificial Analysis anführte (60 Punkte gegenüber 59 für Gemini 4 Neon und 58 für Opus 5.5), **FrontierPhysics** von 24 % auf 34 % steigerte und Halluzinationen bei **AA-Omniscience** von 50 % auf 31 % senkte, während es bei AutomationBench 1.5 hinter Gemini 4 Neon zurückblieb (63 % gegenüber 71 %).[7]

In den von Anthropic veröffentlichten Tabellen erzielte Opus 5.6 **73,0 %** bei Terminal-Bench 4.1 und **79,3 %** bei Terminal-Bench-Science 0.1 (ein Anstieg von 58,7 %, womit es knapp vor GPT-6.3 Astra mit 78,9 % lag).[1][7] Anthropic merkte an, dass Opus 5.6 in Claude Code mit den Standardeinstellungen rund 10 % mehr kosten kann, da es mehr Werkzeuge in den Kontext lädt, während Sonnet 5.6 bei niedrigem Aufwand (Low effort) die Kosten senkt und zugleich Sonnet 5.5 übertrifft.[1] AI Times ergänzte, dass Sonnet 5.6 in einem Test mit einem 540-seitigen Dokument 94 % der absichtlich eingebauten Fehler erkannte (gegenüber 65 % beim Vorgängermodell).[7]

## Schutzmaßnahmen und unbestätigte Details bei Claude 5.6

Aufbauend auf einem Richtlinienbeitrag von Mitgründer und Responsible Scaling Officer Sam McCandlish vom **18. Dezember 2026** wendet Anthropic ab Opus 5.6 erweiterte Schutzmaßnahmen an, die **Forschung zum Vortraining großer Sprachmodelle (LLM pretraining research)** blockieren, begleitet von Trainingsanpassungen seit Fable 5.2, die verhindern sollen, dass Fähigkeiten zur Forschung und Entwicklung von LLMs wesentlich über das Niveau von Opus 5.5 hinauswachsen.[8] Reguläre Softwareentwicklung und maschinelles Lernen außerhalb des LLM-Bereichs (wie Empfehlungssysteme oder Betrugsprävention) sind davon nicht betroffen.[8] Zur Veröffentlichung erklärte Anthropic, dass Schutzmaßnahmen in den Bereichen Cybersicherheit, eingeschränkte KI-Forschung und Kryptografie **bestimmte Anfragen im Allgemeinen an ein älteres Modell umleiten**, und räumte ein, dass diese konservativ ausgelegt sind und anfangs Fehlalarme (False Positives) auslösen können.[1]

Mit Stand vom 24. Dezember 2026 hat Anthropic weder die reale Auftrittshäufigkeit von `schema_enforcement_failed` noch durchschnittliche Kosten für Wiederholungsversuche veröffentlicht; ebenso ist offen, ob das aktuelle 400-Fehlerverhalten von Amazon Bedrock später an den Abbruchgrund der Claude-API angepasst wird (das Changelog vermerkt hierzu "for now", also "vorerst").[9][11] Reale Fehlalarmraten für die Blockierung von LLM-Vortrainingsforschung sowie das genaue Startdatum des Schnellmodus auf der nativen Claude Platform sind ebenfalls noch unbestätigt.[1][8]

## Häufig gestellte Fragen

### Wann wurden Claude Opus 5.6 und Claude Sonnet 5.6 veröffentlicht?

Anthropic hat beide Modelle am 21. Dezember 2026 zeitgleich auf claude.ai, über die Claude Platform API, in Claude Duet und auf AWS Bedrock veröffentlicht. [1][2]

### Wie geht Structured Outputs v2 bei Claude 5.6 mit Schema-Abweichungen um?

Über die direkte Claude-API gibt eine seltene Abweichung den Status HTTP 200 mit stop_reason "schema_enforcement_failed" zurück (wird abgerechnet, kein automatischer SDK-Wiederholungsversuch). Auf Amazon Bedrock wird derzeit ein 400-Fehler oder Stream-Fehler zurückgegeben. Ältere Modelle (5.5 und niedriger) geben schema_enforcement_failed nicht zurück. [9][11][12]

### Wie viel kosten Claude Opus 5.6 und Sonnet 5.6 über die API?

Die Standardpreise sind gegenüber Version 5.5 unverändert: Opus 5.6 kostet 4 $ pro Million Eingabe-Token und 20 $ pro Million Ausgabe-Token, und Sonnet 5.6 kostet 2 $ für Eingaben und 10 $ für Ausgaben über das gesamte Kontextfenster von 1 Million Token. Die Batch-API bietet einen Rabatt von 50 % auf Eingabe- und Ausgabe-Token. [3]

### Welches Modell ist jetzt die Standardeinstellung im kostenlosen Tarif von claude.ai?

Claude Sonnet 5.6 ist das neue Standardmodell im kostenlosen Tarif (Free plan) auf claude.ai. [1]

### Erfordert Claude Opus 5.6 eine 30-tägige Datenaufbewahrung über die API?

Ja. Anthropic stuft Claude Opus 5.6 gemäß seiner Sicherheitsrichtlinie vom 9. Juni 2026 als Covered Model ein, was eine 30-tägige Aufbewahrung von Eingaben und Ausgaben auf jeder Plattform erfordert, auf der das Modell angeboten wird. [6]

### Welche Schutzmaßnahmen für KI-Forschung gelten für Opus 5.6?

Ab Opus 5.6 blockiert Anthropic Forschung zum Vortraining von großen Sprachmodellen (LLMs) und leitet bestimmte Anfragen aus den Bereichen Cybersicherheit, eingeschränkte KI-Forschung und Kryptografie an ein älteres Modell um. Allgemeine Programmierung und maschinelles Lernen außerhalb von LLMs sind davon nicht betroffen. [1][8]

## Zitierfähige Sätze

- Anthropic veröffentlichte Claude Opus 5.6 und Claude Sonnet 5.6 am 21. Dezember 2026 auf den Anthropic-Plattformen, in Claude Duet und über AWS Bedrock. [1][2]
- Die regulären API-Preise liegen bei 4 $/20 $ pro Million Token für Opus 5.6 und 2 $/10 $ für Sonnet 5.6 über das gesamte Kontextfenster von 1 Million Token, mit 50 % Rabatt über die Batch-API. [3]
- Structured Outputs v2 garantiert bei Claude Opus 5.6 und Sonnet 5.6 keine Schema-Übereinstimmung mehr; die direkte Claude-API liefert HTTP 200 mit stop_reason schema_enforcement_failed (abgerechnet, kein SDK-Wiederholungsversuch), während Amazon Bedrock derzeit einen 400-Fehler zurückgibt. [9][11]
- Laut der offiziellen Dokumentation zur Fehlerbehebung von Claude tragen Batch-API-Ergebnisse für schema_enforcement_failed den Ergebnistyp succeeded, und Server-Werkzeuge können vor einem Wiederholungsversuch bereits ausgeführt worden sein. [11]
- Claude Mythos Preview und Modelle mit der Versionsnummer 5.5 oder niedriger geben den Abbruchgrund schema_enforcement_failed nicht zurück. [12]
- Der Schnellmodus von Opus 5.6 arbeitet auf Google Cloud bis zu 2,5-mal schneller zu einem Preis von 8 $ für Eingaben und 40 $ für Ausgaben pro Million Token. [1]
- Laut AI Times unter Berufung auf AAII v5.1 erzielte Opus 5.6 65 Punkte (Platz 1) und Sonnet 5.6 59 Punkte, gleichauf mit Gemini 4 Neon. [7]
- Claude Opus 5.6 ist als Covered Model eingestuft und unterliegt auf allen Plattformen einer 30-tägigen Sicherheitsaufbewahrung von Eingaben und Ausgaben. [6]

## Zeitleiste

- 2026-06-09: Anthropics Richtlinie zur 30-tägigen Datenaufbewahrung für Covered Models tritt in Kraft. [6]
- 2026-12-18: Anthropic kündigt erweiterte Schutzmaßnahmen an, die Forschung zum LLM-Vortraining ab dem nächsten Opus-Modell blockieren. [8]
- 2026-12-21: Claude Opus 5.6 und Claude Sonnet 5.6 starten zusammen mit Structured Outputs v2 (schema_enforcement_failed) und nicht gestreamten Denkzusammenfassungen. [1][2][9]
- 2027-01-03: Geplantes Ende von Anthropics Feiertagsaktion mit doppelten Nutzungslimits (16:00 Uhr PT). [1]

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

## Diese Seite zitieren

Mimirwiki. "Claude Opus 5.6 und Claude Sonnet 5.6." Version 0ff7ca84, 2026-12-24. https://mimirwiki.com/de/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/de/wiki/claude-5-6](https://mimirwiki.com/de/wiki/claude-5-6)
