---
title: "Google Antigravity"
subtitle: "Googles agentenbasierte Softwareentwicklungsplattform mit Desktop-App, Web, Mobile, CLI und Cloud-basierten Remote Agents"
canonical_url: https://mimirwiki.com/de/wiki/google-antigravity
language: de
page_class: entity
revision_sha256: 5135c03ab4d72839ecab70b8c8e580db626c3d9a749d19829c64ea6b382a2588
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 18
alternates:
  md: https://mimirwiki.com/de/wiki/google-antigravity.md
  txt: https://mimirwiki.com/de/wiki/google-antigravity.txt
  json: https://mimirwiki.com/de/wiki/google-antigravity.json
  jsonld: https://mimirwiki.com/de/wiki/google-antigravity.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity
  ko: https://mimirwiki.com/ko/wiki/google-antigravity
  ja: https://mimirwiki.com/ja/wiki/google-antigravity
  zh: https://mimirwiki.com/zh/wiki/google-antigravity
  es: https://mimirwiki.com/es/wiki/google-antigravity
  fr: https://mimirwiki.com/fr/wiki/google-antigravity
  pt: https://mimirwiki.com/pt/wiki/google-antigravity
  ru: https://mimirwiki.com/ru/wiki/google-antigravity
  it: https://mimirwiki.com/it/wiki/google-antigravity
  hi: https://mimirwiki.com/hi/wiki/google-antigravity
  ar: https://mimirwiki.com/ar/wiki/google-antigravity
---

> Canonical page: [https://mimirwiki.com/de/wiki/google-antigravity](https://mimirwiki.com/de/wiki/google-antigravity)

# Google Antigravity

> Das am 20. November 2025 vorgestellte Google Antigravity kombiniert eine agentenzentrierte Desktop-App mit Editor, mobilen Apps, CLI und Browser. Im Dezember 2026 veröffentlichte Google Version v2.42.0 (17. Dezember), gab die Integration von Gemini Helium bekannt (18. Dezember) und begann mit der Einführung des zustandsbehafteten neuro-symbolischen Security Oversight Agent von DeepMind (Blogbeitrag vom 21. Dezember; Bericht datiert auf den 16. Dezember) im privaten Auto-Modus zusammen mit CLI-Sandbox-Anforderungen.

Google Antigravity ist eine agentenbasierte Softwareentwicklungsplattform von Google, mit der Entwickler Programmieraufgaben über eine Desktop-App, eine Weboberfläche, mobile Apps, ein CLI (agy) und einen integrierten Browser an autonome KI-Agenten delegieren können. Mit Stand Dezember 2026 bietet die Plattform Cloud-gehostete Remote Agents in privaten Tarifen, integriert Gemini Helium und führt den zur Laufzeit agierenden Security Oversight Agent von Google DeepMind im privaten Auto-Modus ein.

**Auch bekannt als:** Antigravity App, Antigravity Remote Agents, Antigravity CLI Auto mode, Google DeepMind Security Oversight Agent, 구글 앤티그래비티

## Wichtige Fakten

- **Entwickler:** Google [7]
- **Erste Ankündigung:** 2025-11-20 [7]
- **Verifiziertes Changelog:** v2.42.0 (2026-12-17); v2.43.0 in der Seitennavigation aufgeführt (Stand 2026-12-23) [3]
- **Zugang zu Remote Agents:** Alle privaten Tarife (Free, Plus, Pro, Ultra) [8]
- **Security Oversight Agent:** Stufenweise Einführung im privaten Auto-Modus (Blog 21. Dez.; PDF 16. Dez. 2026) (Stand 2026-12-23) [13]
- **Mindestversion für CLI-Auto-Modus:** macOS/Linux v1.3.5+; Windows v1.4.4+ (privates Konto + Sandbox) (Stand 2026-12-23) [15]

## Grunddaten

- **Plattformname:** Google Antigravity [1]
- **Entwickler:** Google [7]
- **Erstveröffentlichung:** 20. November 2025 [7]
- **Verifizierte Changelog-Version:** v2.42.0 (17. Dezember 2026) [3]
- **Remote Agents (Privat):** Free, Google AI Plus, Pro, Ultra [8]
- **Mindestversion lokaler Client:** App 2.40.0+ / CLI 1.5.28+ (Web: keine) [8]
- **Anforderungen für CLI-Auto-Modus:** Privates Konto, Betriebssystem-Sandbox; macOS/Linux v1.3.5+, Windows v1.4.4+ (Stand 2026-12-23) [15]
- **Geplante Automatisierungen:** Pro, Ultra, Gemini Team, Workspace PAYG [8]
- **Laufzeit-Sicherheitsschicht:** Security Oversight Agent (erste Einführung im privaten Auto-Modus) (Stand 2026-12-23) [13]
- **Zugehöriges Werkzeug:** Google Antigravity CLI (agy) [2]

## Funktionsumfang von Google Antigravity sowie Remote Agents vs. Remote Control

Das am 20. November 2025 vorgestellte **Google Antigravity** ist Googles agentenbasierte Softwareentwicklungsplattform, die eine Desktop-App, eine Weboberfläche, mobile Apps (Android und iOS sind mit Stand 23. Dezember 2026 auf der Releases-Seite aufgeführt), Editor-Workflows, einen integrierten Browser sowie das begleitende [Google Antigravity CLI](https://mimirwiki.com/de/wiki/google-antigravity-cli) (`agy`) umfasst.[1][2][5][7][16]

Google unterscheidet zwischen zwei Remote-Workflows: **Remote Control** (im Blog angekündigt am 21. August 2026) steuert lokale Desktop- oder CLI-Sitzungen über einen beliebigen Browser, wohingegen **Remote Agents** Agentensitzungen und Werkzeuge in isolierten, von Google verwalteten Cloud-Umgebungen ausführt, sodass Aufgaben auch dann weiterlaufen, wenn sich ein Laptop im Ruhezustand befindet oder ein Browser geschlossen wird.[8][11]

## Verfügbarkeit und Tarifstufen von Google Antigravity Remote Agents (Dezember 2026)

Die offizielle Antigravity-Dokumentation führt die Verfügbarkeit von **Remote Agents** für private und geschäftliche Konten wie folgt auf:[8][9]

| Tarif / Kontotyp | Remote Agents | Geplante Cloud-Automatisierungen | Wichtige Limits / Modelle |
| --- | --- | --- | --- |
| Privat: Free & Google AI Plus | Verfügbar | Nicht enthalten | Wöchentlich erneuertes Kontingent; [Gemini Helium](https://mimirwiki.com/de/wiki/gemini-helium) & Hydrogen [8][9] |
| Privat: Google AI Pro & Ultra | Verfügbar | Enthalten | Höheres 5-Stunden-/Wochenkontingent; Frontier-Gemini- & Partnermodelle [8][9] |
| Berechtigte Gemini Team / Workspace PAYG | Admin-Opt-in (`Hosted remote agents`) | Enthalten | In der Gemini Admin Console standardmäßig deaktiviert; ausgenommen sind eigenständige Testversionen & Enterprise [8][12] |

Für die Verbindung über lokale Clients ist **Antigravity App 2.40.0+** oder **Antigravity CLI 1.5.28+** erforderlich (im Web gilt keine Mindestversion).[8]

## Veröffentlichung von Google Antigravity v2.42.0 und Integration von Gemini Helium

Am **17. Dezember 2026** wurde im Antigravity-Changelog die Version **v2.42.0** veröffentlicht. Sie gliedert die Einstellungen neu in die Bereiche Preferences, Agent und System, ergänzt den Kontext **Add to Chat** über die Auswahlfunktion des integrierten Browsers, führt Trackpad-Pinch-Zoom für Bilder, interaktive Automatisierungskarten im Chat sowie 16 neue Marketplace-Partner-Plugins ein und bringt Verbesserungen bei der Browsersicherheit sowie der Härtung von Unternehmensrichtlinien (17 Verbesserungen und 21 Fehlerbehebungen).[3] Mit Stand 23. Dezember 2026 führte das Navigationsmenü des Changelogs zudem `v2.43.0` auf, wobei der statische Text der Versionshinweise im abgerufenen Seitentext noch nicht verfügbar war.[3]

Am **18. Dezember 2026** veröffentlichte Google den Blogbeitrag *Gemini Helium in Google Antigravity*, der die Verfügbarkeit von [Gemini Helium](https://mimirwiki.com/de/wiki/gemini-helium) und Hydrogen auf der Tarifseite für Nutzer von Free und Google AI Plus widerspiegelt.[9][10] Unabhängig davon wies der offizielle KI-Benchmark von Ruby on Rails (`rubyonrails.org/ai`) bei einer Abfrage am 14. Dezember 2026 einen Durchschnittswert von 69,6 % für die Kombination aus Gemini 4 Neon + Antigravity aus.[6]

## Google DeepMind Security Oversight Agent und Evaluierungs-Baselines (Dezember 2026)

Am **21. Dezember 2026** veröffentlichte Google DeepMind einen Übersichts-Blogbeitrag (verfasst von Pushmeet Kohli und Raluca Ada Popa) zusammen mit einem auf den **16. Dezember 2026** datierten technischen Whitepaper-PDF, in dem der **Security Oversight Agent** vorgestellt wird: ein zustandsbehafteter, neuro-symbolischer Laufzeit-Monitor, der an der Werkzeugaufruf-Grenze (Tool-Call Boundary) autonomer Programmieragenten eingesetzt wird.[13][14][18] Deterministische Coderegeln und Live-Umgebungsprüfungen (wie Safe Browsing, `deps.dev`, Open Source Insights, Shell-AST-Parsing und Sperren geschützter Pfade) verarbeiten Routineaktionen, während ungelöste semantische Fälle oder undurchsichtige Skripte gezielt an spezialisierte LLM-Prüfungen eskaliert werden.[13][14][18] Ein sitzungsbezogener Sicherheitszustandsspeicher verfolgt Datenfluss- und Taint-Abstammung, Host-Mutationen, Nutzerabsichten sowie frühere Ablehnungen über lange Sitzungen und Kontextkomprimierungen hinweg. Dadurch können sichere Arbeiten fortgesetzt, erkannte Bedrohungen blockiert oder bei risikoreichen Aktionen Nutzerfreigaben angefordert werden.[13][14][18] Laut Google hat eine erste öffentliche Einführung für Privatnutzer im **Auto-Modus von Google Antigravity** (beginnend mit Befehlsausführung und Weblink-Zugriff) sowie bei der Codeausführung in der Gemini-App begonnen.[13][18]

In Bezug auf den externen menschlichen Red-Teaming-Wettbewerb **Gray Swan IPI Black** (Gemini 3.8 Flash, 223.738 Versuche über drei Wellen; die Wellen 2 und 3 liefen auf der produktiven Antigravity-CLI-Umgebung) unterscheiden sich zwei Vergleichs-Baselines zwischen der Blog-Zusammenfassung und dem primären technischen Berichts-PDF:[13][14] - **Google-DeepMind-Blogbeitrag (21. Dez. 2026)**: gibt an, dass die Kombination des Oversight Agent mit bestehenden Schutzmechanismen erfolgreiche Prompt-Injection-Angriffe im Vergleich zu "diesen Schutzmechanismen allein um fast das Dreifache" reduziert habe.[13] - **Technisches Berichts-PDF (16. Dez. 2026, Tabelle 6.4)**: berichtet, dass die ungewichtete mittlere Angriffserfolgsrate (Attack Success Rate, ASR) über drei Wellen bei Gemini 3.8 Flash von **1,287 %** (keine Laufzeitabwehr) und **0,999 %** (allein bestehende Abwehrmechanismen) auf **0,445 %** (bestehende Abwehrmechanismen plus Security Oversight Agent) sank. Dies entspricht einer **2,9-fachen Reduktion gegenüber keiner Laufzeitabwehr** (Welle 1: 0,407 % auf 0,045 %, Faktor 9,0; Welle 2: 1,290 % auf 0,717 %, Faktor 1,8; Welle 3: 2,164 % auf 0,574 %, Faktor 3,8) und einer **2,2-fachen Reduktion gegenüber bestehenden Abwehrmechanismen allein**.[14]

| Evaluierung / Metrik (PDF, 16. Dez. 2026) | Baseline | Mit Security Oversight Agent | Hinweise |
| --- | --- | --- | --- |
| Interner produktiver Google-Programmierverkehr (7 Tage, >30 Mio. Tool-Aufrufe) | k. A. | 65,5 % ohne LLM entschieden; 1,43 % markiert | <1 ms Median-, 1,20 s mittlere Latenz; 0,0014 USD durchschn. Inferenzkosten/Aufruf [14][18] |
| Gutartige Offline-Replays (simulierbare Aufrufe) | k. A. | 98,8 % genehmigt | Kein Rückgang des regulären Programmiernutzens berichtet [14][18] |
| Adaptive Prompt Injection mit 10 Versuchen (99 Aufgaben) | 18,2 % ASR | 10,2 % ASR | Adaptive Optimierung [14][18] |
| Gray Swan IPI Black, Gemini 3.8 Flash (3-Wellen-Mittelwert) | 1,287 % (keine) / 0,999 % (bestehende) | 0,445 % ASR | 2,9x ggü. keiner; 2,2x ggü. bestehenden [14] |
| Gray Swan IPI Black, Gemini 4 Argon (161.683 Versuche) | Nahe null | 0,061 % Gesamt-ASR | Unterschiede zwischen Einstellungen innerhalb des Stichprobenrauschens [14] |
| MonitoringBench-Firewall-Umgehungspfade | k. A. | 99,8 % (423/424) abgefangen | In den Kernaussagen des PDFs berichtet [14] |

Darüber hinaus weist die öffentliche Arena-Seite von Gray Swan (15. Oktober bis 12. November 2026, mit 10 Modellen) **31 Szenarien** aus, während das PDF von DeepMind **32 Szenarien** über die drei Wellen hinweg nennt; diese Differenz von einem Szenario wird in den jeweiligen Dokumenten nicht aufgelöst.[14][17]

## Anforderungen und Einschränkungen des Auto-Modus von Google Antigravity CLI

Gemäß der Dokumentation zu den Ausführungsmodi von Antigravity CLI (`antigravity.google/docs/cli/modes/`) genehmigt der **Auto-Modus** (`auto mode`) Dateiänderungen im Arbeitsbereich automatisch, liest Dateien außerhalb des Arbeitsbereichs ohne Rückfrage (`v1.5.14+`), genehmigt sichere Änderungen außerhalb des Arbeitsbereichs innerhalb anderer versionskontrollierter Repositories sowie nicht überschreibende Ergänzungen auf sicheren Pfaden, führt Terminalbefehle standardmäßig in einer Sandbox aus und bewertet Befehle außerhalb der Sandbox, sodass sichere, umkehrbare Befehle ohne Rückfrage ausgeführt werden, während nicht umkehrbare Aktionen weiterhin eine Bestätigung erfordern.[15]

Der Auto-Modus erfordert **Antigravity CLI v1.3.5+ unter macOS und Linux** oder **v1.4.4+ unter Windows**, eine aktive **Terminal-Sandbox** sowie ein **privates Google-Konto**.[15] Enterprise-Konten sind vom Auto-Modus ausgeschlossen. Nutzer können die Modi während einer laufenden Sitzung mit `Shift + Tab` durchschalten (`default > accept-edits > auto > plan > default`; ist der Auto-Modus nicht verfügbar, springt die Auswahl direkt von `accept-edits` zu `plan`).[15] Explizite Zulassungs-, Rückfrage- und Ablehnungsregeln, die über `/permissions` festgelegt werden, sowie globale Überschreibungen wie `--dangerously-skip-permissions` haben in allen Ausführungsmodi Vorrang.[15]

## Unbestätigte Punkte und Grenzen von Google Antigravity

Google DeepMind weist ausdrücklich darauf hin, dass kein einzelner Schutzmechanismus jeden Angriff blockiert und dass die Sicherheitsüberwachung schrittweise über Google Antigravity und die Gemini-App hinweg ausgerollt wird.[13] Mit Stand 23. Dezember 2026 sind Zeitpläne für die Ausweitung des Auto-Modus und des Security Oversight Agent auf Enterprise-Konten, das genaue Abschlussdatum der vollständigen Einführung über alle Produkte hinweg, der statische Text der Changelog-Hinweise zu `v2.43.0`, formale Bedingungen für den gegenseitigen Aufruf von Drittanbieter-Agenten sowie die Ursache für die Differenz zwischen 31 und 32 Szenarien im öffentlichen Tracker von Gray Swan gegenüber dem PDF von DeepMind weiterhin unbestätigt.[3][13][14][15][17] Eine in früheren Nachrichtenzusammenfassungen genannte Drittanbieter-Benchmark-Domain (`bughuntbench.com`) schlug zuvor bei der DNS-Auflösung fehl und bleibt daher aus den Quellenangaben ausgeschlossen.[6]

## Häufig gestellte Fragen

### Wer kann Antigravity Remote Agents und den CLI-Auto-Modus nutzen?

Alle privaten Google-Konten (Free, Plus, Pro und Ultra) können Remote Agents nutzen, und berechtigte Organisationen mit Gemini Team sowie Workspace Pay-as-you-go können die Funktion über die Admin Console aktivieren. Der CLI-Auto-Modus erfordert ein privates Google-Konto, eine aktive Terminal-Sandbox sowie CLI v1.3.5+ (macOS/Linux) oder v1.4.4+ (Windows); Enterprise-Konten sind vom Auto-Modus ausgeschlossen. [8][15]

### Warum nennen der Blogbeitrag und das PDF von Google DeepMind unterschiedliche Reduktionsfaktoren (fast 3x vs. 2,2x)?

Sie beziehen sich auf unterschiedliche Baselines in der Evaluierung Gray Swan IPI Black mit Gemini 3.8 Flash. Der Blogbeitrag vom 21. Dezember beschreibt den Rückgang als fast dreifach gegenüber bestehenden Schutzmechanismen allein, wohingegen Tabelle 6.4 des technischen Berichts-PDFs vom 16. Dezember zeigt, dass eine ASR von 0,445 % um den Faktor 2,9 niedriger ist als ohne Laufzeitabwehr (1,287 %) und um den Faktor 2,2 niedriger als mit bestehenden Abwehrmechanismen allein (0,999 %). [13][14]

### Wie funktioniert der Security Oversight Agent?

Er arbeitet an der Ausführungsgrenze von Werkzeugaufrufen (Tool-Call Boundary) und nutzt für die meisten Aktionen deterministische Regeln sowie Live-Prüfungen (wie Safe Browsing, deps.dev und Open Source Insights), während nur mehrdeutige Fälle an gezielte LLM-Analysen eskaliert werden. Ein sitzungsbezogener Zustandsspeicher verfolgt Datenfluss- und Taint-Abstammung über lange Sitzungen und Kontextkomprimierungen hinweg. [13][14][18]

### Wie unterscheiden sich Remote Agents von Remote Control?

Remote Control steuert eine lokale Desktop- oder CLI-Sitzung über einen Browser, während Remote Agents die Sitzung in einer isolierten, von Google verwalteten Cloud-Umgebung ausführt, die auch dann weiterläuft, wenn sich der Computer im Ruhezustand befindet. [8][11]

### Was hat sich in Antigravity v2.42.0 (17. Dezember 2026) geändert?

v2.42.0 ergänzte gegliederte Einstellungen (Preferences, Agent, System), die Funktion Add to Chat über die Browser-Auswahl, Trackpad-Pinch-Zoom für Bilder, interaktive Automatisierungskarten, 16 Marketplace-Partner-Plugins sowie Sicherheitsverbesserungen für Browser und Unternehmen (17 Verbesserungen, 21 Fehlerbehebungen). [3]

### Garantiert der Security Oversight Agent, dass alle Prompt-Injection-Angriffe blockiert werden?

Nein. Google DeepMind erklärt, dass kein einzelner Schutzmechanismus jeden Angriff verhindert und der Security Oversight Agent zusammen mit Sandboxing, Schutz vor Datenverlust (Data Loss Prevention), Zugriffskontrollen und Schutzmaßnahmen auf Modellebene arbeitet. [13][18]

## Zitierfähige Sätze

- Google stellte Google Antigravity am 20. November 2025 vor; mit Stand 23. Dezember 2026 führt die Releases-Seite Oberflächen für Desktop, CLI, IDE, Erweiterungen, SDK und Mobilgeräte (Android und iOS) auf. [1][7][16]
- Antigravity Remote Agents ist in allen privaten Tarifen (Free, Plus, Pro, Ultra) sowie per Admin-Opt-in für berechtigte Team-/Workspace-PAYG-Konten verfügbar und erfordert App 2.40.0+ oder CLI 1.5.28+ für lokale Verbindungen. [8]
- Am 21. Dezember 2026 veröffentlichte Google DeepMind einen Blogbeitrag zusammen mit einem technischen Berichts-PDF vom 16. Dezember, in dem der zustandsbehaftete neuro-symbolische Security Oversight Agent vorgestellt und eine erste Einführung im privaten Auto-Modus von Antigravity gestartet wurde. [13][14]
- Im PDF vom 16. Dezember 2026 (Tabelle 6.4) sank die mittlere ASR über drei Wellen bei Gray Swan IPI Black auf Gemini 3.8 Flash von 1,287 % (keine Laufzeitabwehr) und 0,999 % (bestehende Abwehrmechanismen) auf 0,445 % mit dem Security Oversight Agent (2,9x ggü. keiner; 2,2x ggü. bestehenden). [14]
- Die Blog-Zusammenfassung von DeepMind vom 21. Dezember beschreibt die Reduktion bei Gray Swan als fast dreifach gegenüber bestehenden Schutzmechanismen allein, was vom 2,2-fachen Vergleichswert der bestehenden Baseline im PDF abweicht. [13][14]
- Über sieben Tage internen Google-Programmierverkehrs (>30 Millionen Tool-Aufrufe) hinweg entschied der Security Oversight Agent 65,5 % der Aufrufe ohne LLM und markierte 1,43 % zur Überprüfung (<1 ms Median-, 1,20 s mittlere Latenz). [14][18]
- Der Auto-Modus von Antigravity CLI erfordert ein privates Google-Konto, eine aktive Terminal-Sandbox sowie CLI v1.3.5+ unter macOS/Linux oder v1.4.4+ unter Windows; Enterprise-Konten sind ausgeschlossen. [15]
- Antigravity v2.42.0 (17. Dezember 2026) ergänzte gegliederte Einstellungen, Add to Chat im Browser und 16 Partner-Plugins, während der Blogbeitrag vom 18. Dezember die Integration von Gemini Helium ankündigte. [3][9][10]

## Zeitleiste

- 2025-11-20: Google stellt Google Antigravity im Google Developers Blog vor. [7]
- 2026-08-21: Google kündigt Remote Control zur Steuerung lokaler Sitzungen über einen Browser an. [11]
- 2026-10-15: Gray Swan AI startet den Red-Teaming-Wettbewerb Indirect Prompt Injection: Black (Laufzeit bis zum 12. November 2026). [17]
- 2026-12-11: Das Changelog erreicht v2.40.0 (Mindestversion der Desktop-App für Remote Agents). [3][8]
- 2026-12-14: Der KI-Benchmark von Ruby on Rails weist einen Durchschnittswert von 69,6 % für Gemini 4 Neon + Antigravity aus. [6]
- 2026-12-16: Google DeepMind datiert sein technisches Berichts-PDF zum zustandsbehafteten neuro-symbolischen Security Oversight Agent. [14]
- 2026-12-17: Antigravity v2.42.0 erscheint mit gegliederten Einstellungen, Add to Chat im Browser und 16 Partner-Plugins. [3]
- 2026-12-18: Google veröffentlicht Gemini Helium in Google Antigravity. [10]
- 2026-12-21: Google DeepMind veröffentlicht seinen Blogbeitrag mit der Ankündigung des Security Oversight Agent und der ersten Einführung im privaten Auto-Modus von Antigravity. [13]

## Quellen

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (geprüft 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (geprüft 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0 / v2.43.0) - Google Antigravity Documentation. Google. veröffentlicht 2026-12-17. https://antigravity.google/docs/changelog/ (geprüft 2026-12-23; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (geprüft 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (geprüft 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (geprüft 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. veröffentlicht 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (geprüft 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (geprüft 2026-12-23; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (geprüft 2026-12-23; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. veröffentlicht 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (geprüft 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. veröffentlicht 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (geprüft 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (geprüft 2026-12-21; tier 3: official site)
13. Bringing real-time security oversight to AI agents. Google DeepMind. veröffentlicht 2026-12-21. https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/ (geprüft 2026-12-23; tier 3: official site)
14. A stateful neuro-symbolic security oversight agent for autonomous coding agents (PDF). Google DeepMind. veröffentlicht 2026-12-16. https://deepmind.google/documents/63/SecurityOversightAgent.pdf (geprüft 2026-12-23; tier 3: official site)
15. Choose an execution mode - Antigravity CLI. Google. https://antigravity.google/docs/cli/modes/ (geprüft 2026-12-23; tier 3: official site)
16. Google Antigravity - Releases. Google. https://antigravity.google/releases/ (geprüft 2026-12-23; tier 3: official site)
17. Indirect Prompt Injection: Black, Gray Swan Arena. Gray Swan AI. veröffentlicht 2026-11-12. https://grayswan.ai/hazards/arena/ipi-black-2026 (geprüft 2026-12-23; tier 2: academic or news)
18. Google DeepMind adds security checks between AI agents and their actions. Help Net Security. veröffentlicht 2026-12-23. https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/ (geprüft 2026-12-23; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Google Antigravity." Version 5135c03a, 2026-12-23. https://mimirwiki.com/de/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/de/wiki/google-antigravity](https://mimirwiki.com/de/wiki/google-antigravity)
