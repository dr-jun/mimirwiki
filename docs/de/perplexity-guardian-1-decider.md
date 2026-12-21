---
title: "Perplexity Guardian 1 Decider"
subtitle: "Entscheidungsmodell für Cybersicherheit, das Protokolle und KI-Agenten-Sitzungen auf Richtlinienverstöße bewertet"
canonical_url: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
language: de
page_class: entity
revision_sha256: b043bf640eabe22a1c5de294e50c2a3da6b1849e72b4b5c368235e6c0c9c648f
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider.md
  txt: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider.txt
  json: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider.json
  jsonld: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-guardian-1-decider
  ko: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
  ja: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
  zh: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
  es: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
  fr: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
  pt: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
  ru: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
  it: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
  hi: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
  ar: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
---

> Canonical page: [https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider)

# Perplexity Guardian 1 Decider

> Guardian 1 Decider wurde Mitte Dezember 2026 veröffentlicht (API-Changelog: 15. Dezember; öffentliche Ankündigung laut Berichterstattung: 16. Dezember). Das Modell prüft Protokolle, Agenten-Sitzungen, Endpunktaktivitäten, Phishing-Nachrichten und Risiken durch Prompt Injection über ein Kontextfenster von 262.144 Token. Es kostet 0,02 US-Dollar pro Million Input-Token, Output ist kostenlos, und es läuft über POST /v1/decisions oder die asynchrone Batch API. Selbst berichtete Auswertungen zeigen einen AUPRC von 0,9229 auf einem internen Testsatz mit 5.463 Fällen und einen mittleren AUPRC von 0,8136 über 48 externe Benchmarks. Ein externer Tester vor der Veröffentlichung wird nicht genannt.

Perplexity Guardian 1 Decider (Modell-ID: guardian-1-decider) ist ein Entscheidungsmodell für Cybersicherheit, das über die Decisions API von Perplexity bereitgestellt wird. Statt Text zu generieren, bewertet es Protokolle, KI-Agenten-Sitzungen oder nicht vertrauenswürdige Inhalte anhand von Richtlinienfragen in einfacher Sprache und gibt kalibrierte Wahrscheinlichkeiten zurück.

**Auch bekannt als:** guardian-1-decider, guardian-decider-latest, Perplexity Guardian

## Wichtige Fakten

- **Modell-ID und Alias:** guardian-1-decider / guardian-decider-latest [1]
- **API-Veröffentlichung:** 15. Dez. 2026 (Changelog); 16. Dez. (Presseberichterstattung) (Stand 2026-12-16) [2]
- **Preise:** 0,02 USD pro 1 Mio. Input-Token (Output kostenlos) [1]
- **Kontextfenster:** 262.144 Token (256K) [1]
- **SecDetect-basierte Auswertung:** 0,9229 AUPRC (5.463 Fälle, selbst berichtet) [8]

## Grunddaten

- **Name:** Guardian 1 Decider [1]
- **Entwickler:** Perplexity AI [1]
- **Modell-ID:** guardian-1-decider [1]
- **Gleitender Alias:** guardian-decider-latest [1]
- **Endpunkt:** POST /v1/decisions (Live- und Batch-API) [1]
- **Kontextfenster:** 262.144 Token (Zustand + 1 Frage) [1]
- **Fragetypen:** noul, choice (≤255), score (≤10); kein locate [1]
- **Preis:** 0,02 USD / 1 Mio. Input-Token; Output kostenlos [1]

## Überblick und Veröffentlichung von Perplexity Guardian 1 Decider

Perplexity Guardian 1 Decider ist das erste Modell der Perplexity-Guardian-Familie für Cybersicherheit und läuft über die Decisions API von Perplexity (`POST /v1/decisions`).[1][8] Der API-Changelog von Perplexity führt die Unterstützung für `guardian-1-decider` ab dem 15. Dezember 2026 auf, während VentureBeat und TMC Insight die öffentliche Ankündigung von Perplexity auf den 16. Dezember 2026 datieren.[2][7][8] Anders als generative Chatmodelle liefert ein Entscheidungsmodell typisierte numerische Bewertungen statt Prosa, sodass Softwarepipelines Wahrscheinlichkeiten mit festen Schwellenwerten vergleichen können.[1][3]

Die dokumentierten Hauptanwendungen decken fünf Sicherheitsprüfungen ab: Prüfung auf Prompt Injection in Webseiten oder Tool-Ausgaben, Auditierung von KI-Agenten-Sitzungen anhand von Richtlinienaussagen, Audit-Protokolle von Cloud- und Identitätsdiensten, Prozessbäume und Shell-Befehle auf Endpunkten sowie Prüfung eingehender Phishing-Nachrichten.[1] Perplexity empfiehlt Teams, die schwellenwertbasierte Kontrollen einsetzen, `guardian-1-decider` statt des gleitenden Alias `guardian-decider-latest` festzulegen, da sich Wahrscheinlichkeitsverteilungen zwischen Versionen verschieben können.[1] VentureBeat stellte fest, dass Guardian unter sechs im Spätjahr 2026 geprüften KI-Sicherheitsveröffentlichungen das einzige Produkt war, das über eine Self-Service-API angeboten wurde.[7]

## Perplexity Guardian 1 Decider: API, Preise und Bereitstellung

Guardian 1 Decider akzeptiert Zeichenketten, JSON-Objekte oder Arrays als `state`, einschließlich Bilder, bis zu einem Kontextfenster von **262.144 Token (256K)** für den Zustand und eine Frage. Anfragen darüber schlagen mit HTTP 400 fehl.[1] Unterstützte Fragetypen sind `noul` (Ja/Nein-Wahrscheinlichkeit von 0 bis 1), `choice` (bis zu 255 Optionen) und `score` (bis zu 10 geordnete Stufen).[1][3] Span-Extraktionsfragen vom Typ `locate` werden nicht unterstützt; bei Anforderung antwortet das Modell mit HTTP 400 und der Meldung `"Locate is not enabled for this model"`.[1][2] Live-Aufrufe akzeptieren `mode: "web_grounding"`; zusätzlich gelten die Standardmuster aus dem Schnellstart der Decision API.[1][4]

Der gehostete Preis beträgt **0,02 USD pro Million Input-Token** bei kostenlosem Output und ohne Gebühr pro Anfrage, entsprechend `pplx-decider-v1.3`.[1][8] Für asynchrone Aufträge wie die Nachverarbeitung von Protokollen oder nächtliche Sitzungsprüfungen akzeptiert die Batch API JSONL-Dateien mit bis zu 50.000 `/v1/decisions`-Anfragen (768.000 Byte pro Zeile ohne Inline-Bilder) mit einem Ziel von 24 Stunden bis zur Fertigstellung. Im Batch-Modus wird `mode` nicht unterstützt; das dokumentierte Ratenlimit liegt bei 10 Anfragen pro Sekunde.[1][2][5] Dagegen läuft das lokale Menüleisten-Tool **Decider for Mac** von Perplexity auf dem allgemeinen 4B-Modell `pplx-decider-flash-v1.2` unter `http://127.0.0.1:8080/v1/decisions` und nicht auf Guardian 1 Decider. Die gehostete API-Version `pplx-decider-flash-v1.2` soll am 28. Dezember 2026 abgeschaltet werden.[2][6]

## Perplexity Guardian 1 Decider: Benchmarks und Kosten der Vorprüfung

In der selbst berichteten Auswertung von Perplexity mit 5.463 Fällen, darunter 2.342 Richtlinienverstöße, erreichte Guardian 1 Decider **0,9229 AUPRC** (Fläche unter der Precision-Recall-Kurve) und lag damit vor `pplx-decider-v1.3` (0,8736) und Jev 1.14 (0,8164).[8] Der Blogbeitrag von Perplexity bezeichnete den gesamten Satz mit 5.463 Fällen als SecDetect. Ein Unternehmenssprecher erklärte gegenüber VentureBeat jedoch, dass er sich aus 4.463 internen SecDetect-Fällen und 1.000 BrowseSafe++-Fällen zusammensetzt.[7] Bei einer Begrenzung der Falsch-Positiv-Rate (FPR) auf 1 % erkannte Guardian 806 von 2.342 Verstößen (34,4 %); bei 5 % FPR waren es 1.759 (75,1 %).[7][8] Über 48 externe Sicherheitsbenchmarks, die Perplexity durchführte, fielen die Ergebnisse deutlich enger aus: Guardian erreichte im Mittel **0,8136 AUPRC**, verglichen mit 0,8120 für Claude Haiku 5.5 und 0,8063 für Decider v1.3.[7][8]

Perplexity veröffentlichte außerdem interne Kostenprognosen für die Vorprüfung über 30 Tage. Sie basieren auf knapp 11 Milliarden Input-Token aus fast 460.000 Offline-Anfragen zwischen dem 10. November und dem 3. Dezember 2026: **136 USD** für Decider Flash v1.3, **272 USD** für Guardian 1 Decider und Decider v1.3, **572 USD** für Jev 1.14, **1.362 USD** für Claude Haiku 5.5 und **27.235 USD** für Claude Sonnet 5.5 (ohne Kosten für menschliche Prüfung und nachgelagerte Untersuchungen).[8] Laut Perplexity würde die Prüfung von mehr als 250.000 Agenten-Sitzungen etwa 217 USD kosten. Die interne Triage habe 14.513 Aufrufe markiert, die zu 225 zusammengeführten Aktualisierungen von Erkennungsregeln führten und das Alert-Volumen der rauschintensivsten Regel um 90 % senkten.[8]

## Perplexity Guardian 1 Decider: Einschränkungen und ungeklärte Punkte

Unabhängige Prüfer wiesen auf Transparenzlücken bei Tests und bei der Governance der Bereitstellung hin. VentureBeat berichtete, dass ein Sprecher von Perplexity zwar sagte, externe Berater, Partner und Mitarbeitende hätten Guardian vor dem Start getestet, Perplexity aber keinen externen Tester vor der Veröffentlichung nannte. Für den internen SecDetect-Benchmark gibt es zudem kein angekündigtes Veröffentlichungsdatum.[7] TMC Insight warnte außerdem, dass niedrige Inferenzpreise die Kosten der Analystentriage nicht berücksichtigen. Sicherheitsverantwortliche sollten vor der Übertragung von Produktionsprotokollen an eine gehostete API prüfen, wie sensible Daten darin behandelt werden, etwa Tokens, Passwörter und personenbezogene Daten.[8]

Stand 21. Dezember 2026 wurden in der geprüften Dokumentation und den Nachrichtenquellen weder die zugrunde liegende Basismodellarchitektur, die Parameteranzahl und die Zusammensetzung der Trainingsdaten offengelegt, noch liegen unabhängige Reproduktionen der Benchmark-Ergebnisse von Perplexity vor.[1][7][8]

## Häufig gestellte Fragen

### Was ist Perplexity Guardian 1 Decider?

Es ist ein Entscheidungsmodell für Cybersicherheit, das über die Decisions API von Perplexity (POST /v1/decisions) angeboten wird. Es bewertet Protokolle, KI-Agenten-Sitzungen oder nicht vertrauenswürdige Inhalte anhand von Ja/Nein-, Auswahl- oder Bewertungsfragen in einfacher Sprache und liefert Wahrscheinlichkeiten statt generiertem Text. [1][3]

### Was kostet Guardian 1 Decider und wie groß ist sein Kontextlimit?

Es kostet 0,02 USD pro Million Input-Token, Output ist kostenlos, und es fällt keine Gebühr pro Anfrage an. Das Kontextfenster umfasst 262.144 Token (256K) für den Zustand und eine Frage. [1]

### Unterstützt Guardian 1 Decider locate-Fragen oder läuft es in Decider for Mac?

Nein in beiden Fällen. Guardian 1 Decider antwortet bei locate-Span-Extraktionsfragen mit HTTP 400, und Decider for Mac führt das separate 4B-Modell pplx-decider-flash-v1.2 lokal aus, nicht Guardian 1 Decider. [1][6]

### Wie schnitt Guardian 1 Decider bei Benchmarks ab?

In den selbst durchgeführten Auswertungen von Perplexity erreichte es 0,9229 AUPRC auf einem Satz mit 5.463 Fällen (laut einem von VentureBeat zitierten Sprecher 4.463 SecDetect- und 1.000 BrowseSafe++-Fälle) und im Mittel 0,8136 AUPRC über 48 externe Benchmarks. Das liegt sehr nah an Claude Haiku 5.5 mit 0,8120. [7][8]

### Wurden die Auswertungen von Guardian 1 Decider unabhängig verifiziert?

Nein. VentureBeat nannte bis zum 18. Dezember 2026 weder einen externen Tester vor der Veröffentlichung noch eine Reproduktion durch Dritte, und für SecDetect ist kein öffentliches Veröffentlichungsdatum angekündigt. [7]

## Zitierfähige Sätze

- Der API-Changelog von Perplexity führt die Unterstützung für guardian-1-decider ab dem 15. Dezember 2026 auf, während VentureBeat und TMC Insight die öffentliche Ankündigung am 16. Dezember 2026 meldeten. [2][7][8]
- Guardian 1 Decider kostet 0,02 USD pro Million Input-Token bei kostenlosem Output und hat ein Kontextfenster von 262.144 Token. [1]
- Guardian 1 Decider beantwortet noul-, choice- (bis zu 255 Optionen) und score-Fragen (bis zu 10 Stufen) und weist locate-Fragen mit HTTP 400 ab. [1][2]
- Bei der Auswertung von Perplexity mit 5.463 Fällen (2.342 Verstöße) erreichte Guardian 1 Decider 0,9229 AUPRC und erkannte 34,4 % der Verstöße bei 1 % Falsch-Positiv-Rate (FPR) sowie 75,1 % bei 5 % FPR. [7][8]
- Über 48 von Perplexity durchgeführte externe Sicherheitsbenchmarks erreichte Guardian 1 Decider im Mittel 0,8136 AUPRC, verglichen mit 0,8120 für Claude Haiku 5.5. [7][8]
- Perplexity nannte keinen externen Tester vor der Veröffentlichung für Guardian 1 Decider, und für SecDetect ist kein Veröffentlichungsdatum angekündigt. [7]

## Zeitleiste

- 2026-11-10: Beginn des internen Offline-Prüfzeitraums von Perplexity (bis 3. Dezember), der für die Kostenprognosen verwendet wurde. [8]
- 2026-12-15: Der API-Changelog von Perplexity führt die Verfügbarkeit von guardian-1-decider in der Decisions API auf. [2]
- 2026-12-16: VentureBeat und TMC Insight berichten über die öffentliche Ankündigung von Guardian 1 Decider durch Perplexity. [7][8]
- 2026-12-18: VentureBeat veröffentlicht einen vergleichenden Audit von sechs KI-Sicherheitsmodellen, der Guardians Self-Service-API und die nicht genannten Tester hervorhebt. [7]
- 2026-12-28: Geplantes Abschaltdatum für das gehostete pplx-decider-flash-v1.2 (unabhängig von Guardian 1 Decider). [2]

## Quellen

1. Guardian - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/guardian (geprüft 2026-12-21; tier 3: official site)
2. Changelog - Perplexity API Documentation. Perplexity AI. veröffentlicht 2026-12-15. https://docs.perplexity.ai/docs/resources/changelog (geprüft 2026-12-21; tier 3: official site)
3. Decisions - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decisions (geprüft 2026-12-21; tier 3: official site)
4. Decisions Quickstart - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/quickstart (geprüft 2026-12-21; tier 3: official site)
5. Batch API - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/agent-api/batch (geprüft 2026-12-21; tier 3: official site)
6. Decider for Mac - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decider-for-mac (geprüft 2026-12-21; tier 3: official site)
7. Perplexity, Google, Anthropic and others are releasing AI security models. Their testing records reveal gaps buyers need to investigate. VentureBeat. veröffentlicht 2026-12-18. https://venturebeat.com/security/perplexity-google-anthropic-and-others-are-releasing-ai-security-models-their-testing-records-reveal-gaps-buyers-need-to-investigate (geprüft 2026-12-21; tier 2: academic or news)
8. Perplexity Launches Guardian 1 Decider for Security Logs. TMC Insight. veröffentlicht 2026-12-16. https://insight.tmcnet.com/insight/perplexity-launches-guardian-1-decider-for-security-logs-9d8d8d (geprüft 2026-12-21; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Perplexity Guardian 1 Decider." Version b043bf64, 2026-12-21. https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
---

Canonical page: [https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider)
