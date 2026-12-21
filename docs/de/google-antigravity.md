---
title: "Google Antigravity"
subtitle: "Googles agentenbasierte Plattform für Softwareentwicklung mit Desktop-App, Web, CLI und cloudgehosteten Remote Agents"
canonical_url: https://mimirwiki.com/de/wiki/google-antigravity
language: de
page_class: entity
revision_sha256: fba3d8e56f3443cfe80fb7f860740628ff8d62d284e4cdb05320692baa1a931e
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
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

> Google Antigravity wurde am 20. November 2025 erstmals vorgestellt und vereint eine agentenzentrierte Desktop-App, einen Editor, eine CLI und einen integrierten Browser. Im Dezember 2026 veröffentlichte Google Version v2.42.0 (17. Dezember) und den Blogbeitrag zur Integration von Gemini Helium (18. Dezember). Außerdem bestätigte Google die Verfügbarkeit von Remote Agents in allen persönlichen Tarifen (Free, Google AI Plus, Pro und Ultra) sowie in berechtigten Gemini-Team- und Google-Workspace-Organisationen mit Abrechnung nach Nutzung (Pay-as-you-go).

Google Antigravity ist eine agentenbasierte Plattform für Softwareentwicklung von Google. Entwickler können damit Programmieraufgaben an autonome KI-Agenten delegieren, und zwar über eine Desktop-App, eine Weboberfläche, die CLI (agy) und einen integrierten Browser. Stand Dezember 2026 läuft die Plattform in Version v2.42.0, ist in Gemini Helium integriert und stellt cloudgehostete Remote Agents für alle persönlichen Google-Tarife bereit.

**Auch bekannt als:** Antigravity App, Antigravity Remote Agents, 구글 앤티그래비티

## Wichtige Fakten

- **Entwickler:** Google [7]
- **Erstankündigung:** 20. November 2025 [7]
- **Neuestes Changelog:** v2.42.0 (17. Dezember 2026) (Stand 2026-12-21) [3]
- **Zugang zu Remote Agents:** Alle persönlichen Tarife (Free, Plus, Pro, Ultra) [8]
- **Aktuelle Modellintegration:** Gemini Helium (Blogbeitrag vom 18. Dezember 2026) [10]

## Grunddaten

- **Plattformname:** Google Antigravity [1]
- **Entwickler:** Google [7]
- **Erster Start:** 20. November 2025 [7]
- **Changelog-Version:** v2.42.0 (17. Dezember 2026) [3]
- **Remote Agents (persönlich):** Free, Google AI Plus, Pro, Ultra [8]
- **Mindestversion lokaler Clients:** App 2.40.0+ / CLI 1.5.28+ (Web: keine) [8]
- **Geplante Automatisierungen:** Pro, Ultra, Gemini Team, Workspace PAYG [8]
- **Verwandtes Werkzeug:** Google Antigravity CLI (agy) [2]

## Umfang von Google Antigravity und Remote Agents im Vergleich zu Remote Control

Am 20. November 2025 eingeführt, ist **Google Antigravity** Googles Plattform für agentenbasierte Softwareentwicklung. Sie umfasst eine Desktop-App, eine Weboberfläche, Editor-Workflows, einen integrierten Browser und die begleitende [Google Antigravity CLI](https://mimirwiki.com/de/wiki/google-antigravity-cli) (`agy`).[1][2][5][7]

Google unterscheidet zwei Remote-Workflows: **Remote Control** (im Blog angekündigt am 21. August 2026) steuert lokale Desktop- oder CLI-Sitzungen aus jedem beliebigen Browser. **Remote Agents** führt Agentensitzungen und Werkzeuge dagegen in isolierten, von Google verwalteten Cloud-Umgebungen aus. Aufgaben laufen dadurch weiter, auch wenn der Laptop in den Ruhemodus geht oder der Browser geschlossen wird.[8][11]

## Verfügbarkeit von Remote Agents und Tarifstufen (Dezember 2026)

Die offizielle Antigravity-Dokumentation führt die Verfügbarkeit von **Remote Agents** für persönliche und geschäftliche Konten wie folgt auf:[8][9]

| Tarif / Kontotyp | Remote Agents | Cloud-Automatisierungen (geplant) | Wesentliche Grenzen / Modelle |
| --- | --- | --- | --- |
| Persönlich: Free & Google AI Plus | Verfügbar | Nicht enthalten | Wöchentlich erneuertes Kontingent; [Gemini Helium](https://mimirwiki.com/de/wiki/gemini-helium) & Hydrogen [8][9] |
| Persönlich: Google AI Pro & Ultra | Verfügbar | Enthalten | Höheres 5-Stunden- und Wochenkontingent; Frontier-Gemini- und Partnermodelle [8][9] |
| Berechtigte Gemini-Team- / Workspace-PAYG-Organisationen | Aktivierung durch Administrator (`Hosted remote agents`) | Enthalten | Standardmäßig in der Gemini Admin Console deaktiviert; eigenständige Testversionen und Enterprise sind ausgenommen [8][12] |

Die Verbindung lokaler Clients erfordert **Antigravity App 2.40.0+** oder **Antigravity CLI 1.5.28+**. Im Web gibt es keine Mindestversion.[8]

## Veröffentlichung v2.42.0 (17. Dezember) und Integration von Gemini Helium

Am **17. Dezember 2026** veröffentlichte das Antigravity-Changelog **v2.42.0**. Die Einstellungen wurden in die Bereiche Präferenzen, Agent und System gegliedert. Neu hinzu kamen **Add to Chat** (Zum Chat hinzufügen) als Kontextoption im Auswahlmenü des integrierten Browsers, Zoomen per Trackpad-Geste auf Bilder, interaktive Automatisierungskarten im Chat sowie 16 neue Partner-Plugins im Marketplace. Außerdem wurden Browsersicherheit und Unternehmensrichtlinien gehärtet (17 Verbesserungen und 21 Fehlerbehebungen).[3]

Am **18. Dezember 2026** veröffentlichte Google den Blogbeitrag *Gemini Helium in Google Antigravity*. Er spiegelt die Verfügbarkeit von [Gemini Helium](https://mimirwiki.com/de/wiki/gemini-helium) und Hydrogen auf der Tarifseite für Free- und Google-AI-Plus-Nutzer wider.[9][10] Unabhängig davon zeigte der offizielle KI-Benchmark von Ruby on Rails (`rubyonrails.org/ai`) für die Kombination aus Gemini 4 Neon und Antigravity einen Durchschnittswert von 69,6 %, Stand 14. Dezember 2026.[6]

## Nicht bestätigte Punkte zu Google Antigravity

Stand 21. Dezember 2026 konnte ein Benchmark zur Fehlerbehebung von Drittanbietern (`bughuntbench.com`), der in koreanischen Nachrichtenzusammenfassungen erwähnt wird, bei der Überprüfung nicht aufgelöst werden (DNS-Fehler). Er ist deshalb in diesen Angaben nicht zitiert. Die genauen Kontingente der Teststufen im Vergleich zu bezahltem Google AI Pro, der Veröffentlichungszeitpunkt der mobilen App sowie die förmlichen Nutzungsbedingungen für den Aufruf von Agenten anderer Anbieter sind in der primären Dokumentation nicht bestätigt.[9][6]

## Häufig gestellte Fragen

### Wer kann Antigravity Remote Agents nutzen?

Alle persönlichen Google-Konten (Free, Google AI Plus, Pro und Ultra) können Remote Agents nutzen. Berechtigte Gemini-Team- und Google-Workspace-Organisationen mit Abrechnung nach Nutzung können sie über die Gemini Admin Console aktivieren; standardmäßig ist die Funktion deaktiviert. Eigenständige kostenlose Testversionen von Gemini Team und Gemini Enterprise sind ausgenommen. [8]

### Worin unterscheiden sich Remote Agents von Remote Control?

Remote Control steuert eine lokale Desktop- oder CLI-Sitzung von einem Browser aus. Remote Agents führt die Sitzung dagegen in einer isolierten, von Google verwalteten Cloud-Umgebung aus, die auch dann weiterläuft, wenn Ihr Computer in den Ruhemodus geht. [8][11]

### Was hat sich in Antigravity v2.42.0 (17. Dezember 2026) geändert?

v2.42.0 brachte gegliederte Einstellungen (Präferenzen, Agent, System), die Option Add to Chat im Auswahlmenü des Browsers, Zoomen per Trackpad-Geste auf Bilder, interaktive Automatisierungskarten, 16 Partner-Plugins aus dem Marketplace sowie Härtungen für Browser- und Unternehmenssicherheit (17 Verbesserungen und 21 Fehlerbehebungen). [3]

### Welche Modelle sind in den Tarifen Free und Google AI Plus enthalten?

Laut der Tarifdokumentation von Google sind in den Tarifen Free und Google AI Plus Gemini Helium und Gemini Hydrogen mit einem wöchentlich erneuerten Kontingent enthalten. Dies entspricht dem Blogbeitrag zu Gemini Helium vom 18. Dezember. [9][10]

## Zitierfähige Sätze

- Google stellte Google Antigravity am 20. November 2025 vor, und zwar mit Desktop-App, Editor, Terminal und integriertem Browser. [1][5][7]
- Antigravity Remote Agents ist in allen persönlichen Tarifen (Free, Plus, Pro, Ultra) sowie für berechtigte Team- und Workspace-PAYG-Konten nach Aktivierung durch den Administrator verfügbar. [8]
- Cloud-Automatisierungen (geplant) erfordern Pro, Ultra, ein berechtigtes Gemini Team oder Workspace PAYG. Lokale Clients für Remote Agents benötigen App 2.40.0+ oder CLI 1.5.28+. [8][12]
- Antigravity v2.42.0 (17. Dezember 2026) brachte gegliederte Einstellungen, Add to Chat im Browser, 16 Partner-Plugins, 17 Verbesserungen und 21 Fehlerbehebungen. [3]
- Am 18. Dezember 2026 veröffentlichte Google den Beitrag Gemini Helium in Google Antigravity. Die Tarifdokumentation führt Gemini Helium und Hydrogen für Free- und Plus-Nutzer auf. [9][10]
- Stand 21. Dezember 2026 sind geplante Automatisierungen in der mobilen App sowie die offiziellen Nutzungsbedingungen zum Aufruf von Agenten anderer Anbieter nicht bestätigt. [9]

## Zeitleiste

- 2025-11-20: Google stellt Google Antigravity im Google Developers Blog vor. [7]
- 2026-08-21: Google kündigt Remote Control an, um lokale Sitzungen aus einem Browser zu steuern. [11]
- 2026-12-11: Das Changelog erreicht v2.40.0, die Mindestversion der Desktop-App für Remote Agents. [3][8]
- 2026-12-14: Der KI-Benchmark von Ruby on Rails zeigt für Gemini 4 Neon + Antigravity einen Durchschnittswert von 69,6 %. [6]
- 2026-12-17: Antigravity v2.42.0 erscheint mit gegliederten Einstellungen, Add to Chat im Browser und 16 Partner-Plugins. [3]
- 2026-12-18: Google veröffentlicht Gemini Helium in Google Antigravity. [10]

## Quellen

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (geprüft 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (geprüft 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0) - Google Antigravity Documentation. Google. veröffentlicht 2026-12-17. https://antigravity.google/docs/changelog/ (geprüft 2026-12-21; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (geprüft 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (geprüft 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (geprüft 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. veröffentlicht 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (geprüft 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (geprüft 2026-12-21; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (geprüft 2026-12-21; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. veröffentlicht 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (geprüft 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. veröffentlicht 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (geprüft 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (geprüft 2026-12-21; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Google Antigravity." Version fba3d8e5, 2026-12-21. https://mimirwiki.com/de/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/de/wiki/google-antigravity](https://mimirwiki.com/de/wiki/google-antigravity)
