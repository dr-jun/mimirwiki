---
title: "Meta Muse Network"
subtitle: "Metas verschlüsselte Koordinationsschicht zwischen Agenten und Shared Spaces für Muse AI"
canonical_url: https://mimirwiki.com/de/wiki/meta-muse-network
language: de
page_class: entity
revision_sha256: 8da3459546a517d1e247cd4d6442b609e8b5f157d15ce65ba8c63a5b2bf04e38
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/de/wiki/meta-muse-network.md
  txt: https://mimirwiki.com/de/wiki/meta-muse-network.txt
  json: https://mimirwiki.com/de/wiki/meta-muse-network.json
  jsonld: https://mimirwiki.com/de/wiki/meta-muse-network.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse-network
  ko: https://mimirwiki.com/ko/wiki/meta-muse-network
  ja: https://mimirwiki.com/ja/wiki/meta-muse-network
  zh: https://mimirwiki.com/zh/wiki/meta-muse-network
  es: https://mimirwiki.com/es/wiki/meta-muse-network
  fr: https://mimirwiki.com/fr/wiki/meta-muse-network
  pt: https://mimirwiki.com/pt/wiki/meta-muse-network
  ru: https://mimirwiki.com/ru/wiki/meta-muse-network
  it: https://mimirwiki.com/it/wiki/meta-muse-network
  hi: https://mimirwiki.com/hi/wiki/meta-muse-network
  ar: https://mimirwiki.com/ar/wiki/meta-muse-network
---

> Canonical page: [https://mimirwiki.com/de/wiki/meta-muse-network](https://mimirwiki.com/de/wiki/meta-muse-network)

# Meta Muse Network

> Die Funktion wird weltweit dort eingeführt, wo Muse verfügbar ist, WhatsApp-Unterstützung ist geplant. Muse Network setzt eine gegenseitige Bestätigung zwischen Facebook-Freunden oder gegenseitigen Instagram-Followern voraus. Jeder Muse bleibt in seiner eigenen Muse Secure VM und tauscht nur minimale Antworten aus (etwa „Donnerstag passt“) über flüchtige Verschlüsselungsschlüssel, auf die das Backend von Meta keinen Zugriff hat. Ein separater Prüfer kontrolliert ausgehende Nachrichten anhand der Freigaberegeln der Nutzer, und Nutzer können die Transkripte in Echtzeit mitverfolgen.

Meta Muse Network ist eine Funktion zur Zusammenarbeit zwischen Agenten, die Meta am 21. Dezember 2026 für seinen persönlichen KI-Agenten Muse eingeführt hat. Sie ermöglicht es den Muse-Agenten verbundener Nutzer, direkt über verschlüsselte VM-zu-VM-Kanäle zu kommunizieren, um Termine, Projekte und Shared Spaces abzustimmen, ohne vollständige private Kalender oder sensible Daten offenzulegen.

**Auch bekannt als:** Muse Network, Meta Muse Shared Spaces

## Wichtige Fakten

- **Einführungsdatum:** 21. Dezember 2026 (Stand 2026-12-21) [1]
- **Verbindungsregel:** Facebook-Freund oder gegenseitiger Instagram-Follow + Zustimmung (Opt-in) [2]
- **Verschlüsselungsmodell:** Direkt VM-zu-VM, flüchtige Schlüssel [2]
- **Verfügbarkeit:** Weltweit, wo Muse verfügbar ist; WhatsApp folgt als Nächstes [1]
- **Begleitfunktion:** Shared Spaces (Zusammenarbeit bei Reisen und Projekten) [1]

## Grunddaten

- **Funktion:** Meta Muse Network [1]
- **Entwickler:** Meta [1]
- **Einführungsdatum:** 21. Dezember 2026 [1]
- **Zugangspunkt:** Tab „Network“ in der Muse-App (WhatsApp folgt) [1]
- **Einladungsberechtigung:** Facebook-Freunde oder gegenseitige Instagram-Follows [2]
- **Isolationslaufzeit:** Muse Secure VM und Sandbox pro Nutzer [2]
- **Datenschutz der Kanäle:** Kein zentrales Nachrichtenrelais; Schlüssel bleiben auf den VMs [2]
- **Aufsicht:** Transkript für Nutzer in Echtzeit und Prüfer für ausgehende Nachrichten [2]

## Überblick über Meta Muse Network und Shared Spaces

Am **21. Dezember 2026** stellte Meta **Muse Network** vor und erweiterte damit seinen persönlichen KI-Agenten **Muse** von der Unterstützung einzelner Nutzer hin zur **Koordination zwischen Agenten** (Agent-to-Agent, A2A) zwischen vertrauten Partnern, Familienmitgliedern, Freunden und Kollegen.[1][8] Der Zugang erfolgt über den Tab **Network** im Seitenmenü der Muse-App oder indem man Muse bittet, jemanden einzuladen. Jeder Teilnehmer behält seinen eigenen Muse, seine Präferenzen und seinen Kontext, während die Agenten den Austausch bei Terminabstimmungen, Erinnerungen und Nachfassaktionen übernehmen, etwa wenn sie einen freien Abend zum Essen finden, ohne preiszugeben, warum beide an anderen Tagen beschäftigt sind.[1][8]

Zusammen mit Muse Network hat Meta **Spaces** (am 6. November 2026 als anpassbare interaktive Werkzeuge innerhalb von Muse eingeführt) als **Shared Spaces** teilbar gemacht.[1][3] Nutzer können etwa an Reiseplanern, Konzertkalendern, Hochzeitsplänen oder Einkaufslisten zusammenarbeiten, auch mit Personen, die nicht in ihrem Muse Network sind.[1][8] Meta erklärte, dass beide Funktionen überall dort verfügbar sein werden, wo Muse angeboten wird, und dass die **WhatsApp**-Integration für Muse Network später folgt.[1][9]

## Sicherheits- und Datenschutzarchitektur von Meta Muse Network

In einem am 21. Dezember veröffentlichten Engineering-Blogbeitrag erklärte Metas Tarek Sheasha, dass der Austausch zwischen zwei persönlichen Agenten alle drei Elemente der Prompt-Injection-„tödlichen Trifecta“ (lethal trifecta) erzeugt: Zugriff auf private Daten, Kontakt mit nicht vertrauenswürdigen externen Inhalten und ausgehende Kommunikation.[2] Um diesem Bedrohungsmodell zu begegnen, stützt sich Muse Network auf zwei zentrale Architekturentscheidungen: **direkte VM-zu-VM-Verschlüsselungskanäle** ohne zentrales Nachrichtenrelais (mit frischem **flüchtigem Schlüsselmaterial** pro Sitzung, das Angriffe vom Typ „jetzt sammeln, später entschlüsseln“ abwehrt, sodass Entschlüsselungsschlüssel nie den Load Balancer oder das Backend von Meta erreichen) sowie **abgeschottete Verarbeitung der Konversation**.[2]

Innerhalb der **Muse Secure VM** jedes Nutzers kann der Agent, der eingehende Nachrichten eines anderen Muse liest, nicht direkt antworten. Er kann nur Textvorschläge machen, die ein **separater Prüfer** vor dem Versand anhand der Freigaberegeln des Nutzers und der angeforderten Aufgabe kontrolliert.[2] Einladungen müssen von einem **Facebook-Freund oder einem gegenseitigen Instagram-Follow** kommen, beide Seiten müssen zustimmen (und jede Seite kann den Zugriff jederzeit widerrufen), und Nutzer können das vollständige Transkript der Agent-zu-Agent-Kommunikation in Echtzeit einsehen.[2][9] Umformulierte Nachrichten des Prüfers dürfen keine Links, Dateien, Videos oder interaktiven Elemente einführen, und ausgehende Antworten, die dauerhaften Zugriff gewähren, erfordern eine ausdrückliche Zustimmung, wenn keine gültige Regel greift.[2]

## Meta Muse Network im Kontext des breiteren Muse-Ökosystems

Muse Network baut auf den schnellen Produkteinführungen im Ökosystem Ende 2026 auf. Am **6. November 2026** stellte Meta **Spaces** für personalisierte, interaktive kleine Anwendungen innerhalb von Muse vor.[3] Am **10. Dezember 2026** startete Meta Muse in **Südkorea** mit Instagram-Integration, lokalen Handelspartnerschaften und der Muse-Secure-VM-Architektur, die für sensible Aktionen wie das Versenden von E-Mails eine Freigabe verlangt.[4] Am **17. Dezember 2026** veröffentlichte Meta AI Research **Muse Realtime Voice**, ein Sprache-zu-Sprache-Modell, das die asynchrone Delegation im Hintergrund an Muse-Textmodelle oder Entwickleragenten über die Meta Model API unterstützt.[5][6][7]

## Nicht bestätigte Punkte bei Meta Muse Network

Stand 22. Dezember 2026 hat Meta weder genaue länderspezifische Abschlusstermine für die Einführung veröffentlicht (einschließlich des Zeitpunkts der Freischaltung von Muse Network für Konten in Südkorea) noch einen Starttermin für die **WhatsApp**-Integration.[1][9] Die Interoperabilität mit Drittanbieter-KI-Agenten, die nicht auf Muse basieren (etwa über offene Protokolle wie MCP oder A2A), sowie unabhängige externe Sicherheitsaudits des VM-zu-VM-Protokolls und der Sandbox des Prüfers sind in den zitierten Quellen nicht bestätigt.[1][2]

## Häufig gestellte Fragen

### Was macht Meta Muse Network?

Es ermöglicht dem persönlichen KI-Agenten Muse eines Nutzers, direkt mit den Muse-Agenten vertrauter Kontakte zu kommunizieren, um Pläne abzustimmen, Verfügbarkeiten zu vergleichen und Nachfassaktionen zu erledigen, ohne vollständige Kalender oder private Details zu teilen. [1][2]

### Wer kann dich auf Muse Network zur Verbindung einladen?

Einladungen können nur von einem Facebook-Freund oder einem gegenseitigen Instagram-Follow kommen. Beide Nutzer müssen die Verbindung bestätigen, und jede Seite kann die Verbindung jederzeit trennen. [2][9]

### Kann Meta die Nachrichten lesen, die zwischen zwei Muse-Agenten ausgetauscht werden?

Meta erklärt, dass kein Nachrichtenrelais dazwischengeschaltet ist. Muse-Agenten kommunizieren über direkte verschlüsselte VM-zu-VM-Kanäle mit frischen flüchtigen Schlüsseln pro Sitzung, sodass die Entschlüsselungsschlüssel auf den beiden VMs bleiben und nicht im Backend von Meta liegen. [2]

### Wie reduziert Muse Network das Risiko von Prompt-Injection-Lecks?

Konversationen laufen in abgeschotteten Sandboxes, in denen der lesende Agent keine Nachrichten direkt senden kann. Er kann nur Antworten vorschlagen, die ein separater Prüfer anhand der Freigaberegeln des Nutzers kontrolliert, und Nutzer können die Transkripte in Echtzeit einsehen. [2]

### Ist WhatsApp-Unterstützung zum Start verfügbar?

Noch nicht zum Start am 21. Dezember 2026. Meta hat angekündigt, dass Muse Network im Tab „Network“ der Muse-App startet und die WhatsApp-Unterstützung später folgt. [1][8][9]

## Zitierfähige Sätze

- Meta hat Muse Network und Shared Spaces am 21. Dezember 2026 eingeführt, die Koordination zwischen Agenten innerhalb der Muse-App ermöglicht. Eine WhatsApp-Unterstützung ist geplant. [1][8][9]
- Verbindungen in Muse Network erfordern eine gegenseitige Bestätigung und sind auf Facebook-Freunde oder gegenseitige Instagram-Follows beschränkt. [2][9]
- Laut dem Engineering-Blog von Meta kommunizieren Muse-VMs über direkte verschlüsselte Kanäle mit flüchtigen Sitzungsschlüsseln, sodass die Entschlüsselungsschlüssel nicht im zentralen Backend von Meta liegen. [2]
- Zur Abwehr von Prompt-Injection kann der Agent, der externe Muse-Nachrichten liest, nur Antworten vorschlagen, die ein separater Prüfer vor dem Versand anhand der Freigaberegeln kontrolliert. [2]
- Meta hat Spaces bereits am 6. November 2026 eingeführt, Muse am 10. Dezember 2026 nach Südkorea gebracht und Muse Realtime Voice am 17. Dezember 2026 veröffentlicht. [3][4][5]

## Zeitleiste

- 2026-11-06: Meta führt anpassbare Spaces in der Muse-App ein. [3]
- 2026-12-10: Meta startet den persönlichen KI-Agenten Muse in Südkorea. [4]
- 2026-12-17: Meta AI Research stellt Muse Realtime Voice über die Meta Model API vor. [5]
- 2026-12-21: Meta startet Muse Network und Shared Spaces weltweit, wo Muse angeboten wird. [1][2]

## Quellen

1. Muse Network: Connect Your Muses and Get More Done Together. Meta Newsroom. veröffentlicht 2026-12-21. https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/ (geprüft 2026-12-22; tier 3: official site)
2. How We Built Muse Network. Muse Blog (Meta). veröffentlicht 2026-12-21. https://muse.ai/blog/how-we-built-muse-network (geprüft 2026-12-22; tier 3: official site)
3. Design the Muse App, Just for You (Spaces). Meta Newsroom. veröffentlicht 2026-11-06. https://about.fb.com/news/2026/11/introducing-spaces-customize-muse-app/ (geprüft 2026-12-22; tier 3: official site)
4. Meta의 개인 AI 에이전트 'Muse' 한국 출시. Meta Korea Newsroom. veröffentlicht 2026-12-10. https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/ (geprüft 2026-12-22; tier 3: official site)
5. Introducing Muse Realtime Voice. Meta AI Research. veröffentlicht 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (geprüft 2026-12-22; tier 3: official site)
6. Speech to speech with Muse Realtime Voice. Meta Model API Docs. https://dev.meta.ai/docs/muse-realtime-voice (geprüft 2026-12-22; tier 3: official site)
7. Pricing and rate limits - Meta Model API. Meta Model API Docs. https://dev.meta.ai/docs/pricing-rate-limits (geprüft 2026-12-22; tier 3: official site)
8. Meta launches AI agent collaboration with Muse Network, WhatsApp support coming. 9to5Mac. veröffentlicht 2026-12-21. https://9to5mac.com/2026/12/21/meta-muse-network-dinner-plans/ (geprüft 2026-12-22; tier 2: academic or news)
9. Your Meta Muse Can Now Make Plans With Your Friend's Muse. MacRumors. veröffentlicht 2026-12-21. https://www.macrumors.com/2026/12/21/meta-muse-network/ (geprüft 2026-12-22; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Meta Muse Network." Version 8da34595, 2026-12-22. https://mimirwiki.com/de/wiki/meta-muse-network
---

Canonical page: [https://mimirwiki.com/de/wiki/meta-muse-network](https://mimirwiki.com/de/wiki/meta-muse-network)
