---
title: "WhatsApp Scam Alert"
subtitle: "Optionale geräteinterne Sicherheitsfunktion von WhatsApp, die vor mutmaßlichen Betrugsnachrichten unbekannter Absender warnt"
canonical_url: https://mimirwiki.com/de/wiki/whatsapp-scam-alert
language: de
page_class: entity
revision_sha256: 4e616129b81436a71682ffec1b53252e974638dfa8f31d26b3f47bb8046845b8
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/whatsapp-scam-alert.md
  txt: https://mimirwiki.com/de/wiki/whatsapp-scam-alert.txt
  json: https://mimirwiki.com/de/wiki/whatsapp-scam-alert.json
  jsonld: https://mimirwiki.com/de/wiki/whatsapp-scam-alert.jsonld
translations:
  en: https://mimirwiki.com/wiki/whatsapp-scam-alert
  ko: https://mimirwiki.com/ko/wiki/whatsapp-scam-alert
  ja: https://mimirwiki.com/ja/wiki/whatsapp-scam-alert
  zh: https://mimirwiki.com/zh/wiki/whatsapp-scam-alert
  es: https://mimirwiki.com/es/wiki/whatsapp-scam-alert
  fr: https://mimirwiki.com/fr/wiki/whatsapp-scam-alert
  pt: https://mimirwiki.com/pt/wiki/whatsapp-scam-alert
  ru: https://mimirwiki.com/ru/wiki/whatsapp-scam-alert
  it: https://mimirwiki.com/it/wiki/whatsapp-scam-alert
  hi: https://mimirwiki.com/hi/wiki/whatsapp-scam-alert
  ar: https://mimirwiki.com/ar/wiki/whatsapp-scam-alert
---

> Canonical page: [https://mimirwiki.com/de/wiki/whatsapp-scam-alert](https://mimirwiki.com/de/wiki/whatsapp-scam-alert)

# WhatsApp Scam Alert

> Nach einer technischen Vorschau in der Beta-Phase im August 2026 wurde WhatsApp Scam Alert am 8. Dezember 2026 öffentlich eingeführt. Die Funktion läuft vollständig auf dem Smartphone des Nutzers, sodass kein Nachrichtentext zur Klassifizierung das Gerät verlässt oder automatisch an WhatsApp oder Meta gemeldet wird. Nach Aktivierung unter Einstellungen > Konto > Scam Alert pausiert sie verdächtige Chats unbekannter Kontakte, zeigt Absenderkontext wie Region und gemeinsame Gruppen an und ermöglicht das Blockieren und Melden oder das Markieren als vertrauenswürdig. Der Start erfolgt in überwiegend englischsprachigen Ländern, weitere Sprachen sind für 2027 geplant.

WhatsApp Scam Alert ist eine optionale, geräteinterne Sicherheitsfunktion, die am 8. Dezember 2026 von Meta und WhatsApp angekündigt wurde. Sie nutzt ein lokales Modell für maschinelles Lernen, um Nutzer bei eingehenden Nachrichten unbekannter Absender vor möglichen Betrugsversuchen zu warnen, während die Ende-zu-Ende-Verschlüsselung gewahrt bleibt.

**Auch bekannt als:** Betrugswarnung auf WhatsApp, Geräteinterne WhatsApp-Betrugswarnung

## Wichtige Fakten

- **Entwickler:** Meta / WhatsApp [1]
- **Öffentlicher Start:** 8. Dezember 2026 [1]
- **Verarbeitungsmodell:** Optionale geräteinterne ML-Klassifizierung [2]
- **Aktivierungspfad:** Einstellungen > Konto > Scam Alert [1]
- **Erstausrollung:** Überwiegend englischsprachige Länder (Stand 2026-12-13) [1]

## Grunddaten

- **Plattform:** WhatsApp (Meta) [1]
- **Beta-Vorschau:** 12. August 2026 (Meta Engineering) [2]
- **Startdatum:** 8. Dezember 2026 [1]
- **Standardmodus:** Optional (vom Nutzer aktiviertes Opt-in) [1]
- **Datenschutzarchitektur:** Geräteinternes ML; Ende-zu-Ende-verschlüsselt [2]
- **Spracherweiterung:** Weitere Sprachen für 2027 geplant [1]

## Funktionsweise von WhatsApp Scam Alert

Am 8. Dezember 2026 startete Meta offiziell Scam Alert auf WhatsApp, nachdem im März 2026 umfassendere Werkzeuge zur Betrugsbekämpfung und im August 2026 eine technische Vorschau angekündigt worden waren.[1][2][6] Ist die Funktion durch den Nutzer aktiviert (`Einstellungen` > `Konto` > `Scam Alert`), bewertet sie Nachrichten unbekannter Absender mithilfe eines geräteinternen Klassifikators auf Basis maschinellen Lernens.[1][2][4]

Erkennt das Modell einen wahrscheinlichen Betrugsversuch, pausiert Scam Alert den Chat und blendet zusätzlichen Kontext ein, etwa von wo der Absender schreibt und welche gemeinsamen Gruppen bestehen.[1][5] Nutzer können daraufhin wählen, ob sie den Absender blockieren und melden oder den Chat als vertrauenswürdig einstufen möchten, um das Gespräch fortzusetzen; optional lässt sich ein fälschlich markierter Chat zur Verbesserung der Erkennung mit WhatsApp teilen.[1]

## Ende-zu-Ende-Verschlüsselung und geräteinterne Architektur

In seinem technischen Beitrag vom 12. August 2026 erläuterte Meta Engineering, dass Scam Alert die Textklassifizierung vollständig auf der mobilen Hardware ausführt, sodass keine persönlichen Nachrichteninhalte das Gerät zur Auswertung verlassen und nichts automatisch an WhatsApp, Meta oder Dritte gemeldet wird.[2] Persönliche Nachrichten bleiben Ende-zu-Ende-verschlüsselt, sodass niemand außerhalb des Chats, einschließlich WhatsApp, sie lesen kann.[1][2]

Meta veröffentlichte die Architektur begleitend zum Beta-Start und band sein Bug-Bounty-Programm sowie externe Sicherheitsforscher ein, um die geräteinternen Datenschutzgarantien zu überprüfen.[2]

## Erstausrollung und Zusammenarbeit gegen Betrug

Meta erklärte am 8. Dezember 2026, dass Scam Alert zunächst in Ländern eingeführt wird, in denen Englisch weit verbreitet ist, wobei eine Ausweitung auf weitere Sprachen für das folgende Jahr (2027) geplant ist.[1][4][5] Am selben Tag hob die indische Wertpapier- und Börsenaufsichtsbehörde (SEBI) die Zusammenarbeit zur Prävention von Finanzbetrug in Indien als Teil des breiteren Anti-Betrugs-Kontexts rund um Messaging-Plattformen hervor.[3]

WhatsApp positioniert Scam Alert als zusätzliche Schutzschicht neben bestehenden Kontrollen wie Beschränkungen für Gruppeneinladungen, der Stummschaltung unbekannter Anrufer und der Zwei-Faktor-Verifizierung.[1]

## Unbestätigte Leistungsdaten und Ausrollungsumfang

Zwar weist Meta darauf hin, dass Scam Alert gelegentlich Warnungen bei legitimen Chats auslösen kann (wobei Nutzer diese als vertrauenswürdig markieren können), doch nennen offizielle Unterlagen keine quantitativen Erkennungs- oder Fehlalarmraten.[1][2] Mit Stand vom 13. Dezember 2026 bleiben genaue Zeitpläne für einzelne Länder, Sprachen und unterstützte Geräte über die anfängliche englischsprachige Einführung hinaus unbestätigt.[1][4]

## Häufig gestellte Fragen

### Beeinträchtigt WhatsApp Scam Alert die Ende-zu-Ende-Verschlüsselung?

Nein. Laut Meta und Meta Engineering führt Scam Alert ein geräteinternes Modell für maschinelles Lernen vollständig auf dem Smartphone des Nutzers aus, sodass keine Nachrichteninhalte das Gerät zur Klassifizierung verlassen oder automatisch gemeldet werden. [1][2]

### Wann zeigt WhatsApp Scam Alert eine Warnung an?

Wenn die Funktion aktiviert ist, prüft sie Nachrichten unbekannter Absender und pausiert den Chat, falls das lokale Modell einen wahrscheinlichen Betrug erkennt. Dabei werden Absenderdetails wie Region und gemeinsame Gruppen angezeigt, damit Nutzer blockieren, melden oder fortfahren können. [1][5]

### Wie aktivieren Nutzer WhatsApp Scam Alert?

Meta weist berechtigte Nutzer an, Einstellungen zu öffnen, zu Konto zu gehen und Scam Alert auszuwählen; die Funktion ist optional und wird vom Nutzer gesteuert. [1][4]

### Wo ist WhatsApp Scam Alert im Dezember 2026 verfügbar?

Meta begann die Einführung am 8. Dezember 2026 in Ländern, in denen Englisch weit verbreitet ist; weitere Sprachen sind für 2027 geplant. [1][4]

## Zitierfähige Sätze

- Meta startete WhatsApp Scam Alert am 8. Dezember 2026 als optionale Funktion, die Nutzer vor mutmaßlichen Betrugsnachrichten unbekannter Absender warnt. [1][4][5]
- Laut Meta Engineering führt Scam Alert die Textklassifizierung vollständig auf dem Gerät des Nutzers durch, ohne Nachrichteninhalte vom Gerät zu senden oder automatisch an WhatsApp oder Meta zu melden. [1][2]
- Bei Auslösung pausiert Scam Alert den Chat, zeigt Absenderkontext wie Region und gemeinsame Gruppen an und lässt Nutzer blockieren und melden oder die Konversation als vertrauenswürdig markieren. [1][5]
- Die Einführung begann in überwiegend englischsprachigen Ländern, weitere Sprachen sind für 2027 geplant, begleitet von einer durch die SEBI in Indien hervorgehobenen Zusammenarbeit gegen Betrug. [1][3]

## Zeitleiste

- 2026-03-11: Meta kündigt umfassendere KI-gestützte Werkzeuge zur Betrugsbekämpfung auf seinen Plattformen an. [6]
- 2026-08-12: Meta Engineering veröffentlicht während eines begrenzten Beta-Tests einen technischen Überblick über das geräteinterne Scam Alert. [2]
- 2026-12-08: Meta startet WhatsApp Scam Alert in überwiegend englischsprachigen Ländern, während die SEBI auf Betrugspräventions-Kooperationen in Indien hinweist. [1][3][5]
- 2026-12-12: WIRED berichtet über die Funktionsweise von WhatsApp Scam Alert und darüber, wie Nutzer die Funktion aktivieren können. [4]

## Quellen

1. Introducing Scam Alert on WhatsApp. Meta Newsroom. veröffentlicht 2026-12-08. https://about.fb.com/news/2026/12/introducing-scam-alert-on-whatsapp/ (geprüft 2026-12-13; tier 3: official site)
2. How We're Building Scam Alert on WhatsApp With End-to-End Encryption and Verifiability Guarantees. Engineering at Meta. veröffentlicht 2026-08-12. https://engineering.fb.com/2026/08/12/security/how-were-building-scam-alert-whatsapp/ (geprüft 2026-12-13; tier 3: official site)
3. SEBI Launch Speech on Digital Financial Fraud Prevention. Securities and Exchange Board of India (SEBI). veröffentlicht 2026-12-08. https://www.sebi.gov.in/sebi_data/attachdocs/dec-2026/1796712857612.pdf (geprüft 2026-12-13; tier 1: government or public registry)
4. WhatsApp Launches a Scam Alert Tool: Here's How It Works and How to Turn It On. WIRED. veröffentlicht 2026-12-12. https://www.wired.com/story/whatsapp-launches-a-scam-alert-tool-heres-how-it-works-and-how-to-turn-it-on/ (geprüft 2026-12-13; tier 2: academic or news)
5. WhatsApp adds Scam Alert feature that can flag fraudulent messages. Engadget. veröffentlicht 2026-12-08. https://www.engadget.com/2338702/whatsapp-adds-scam-alert-feature-that-can-flag-fraudulent-messages/ (geprüft 2026-12-13; tier 2: academic or news)
6. Meta Launches New Anti-Scam Tools, Deploys AI Technology to Fight Scammers. Meta Newsroom. veröffentlicht 2026-03-11. https://about.fb.com/news/2026/03/meta-launches-new-anti-scam-tools-deploys-ai-technology-to-fight-scammers-and-protect-people/ (geprüft 2026-12-13; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "WhatsApp Scam Alert." Version 4e616129, 2026-12-13. https://mimirwiki.com/de/wiki/whatsapp-scam-alert
---

Canonical page: [https://mimirwiki.com/de/wiki/whatsapp-scam-alert](https://mimirwiki.com/de/wiki/whatsapp-scam-alert)
