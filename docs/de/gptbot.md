---
title: "GPTBot"
subtitle: "Automatisierter Webcrawler von OpenAI zur Erfassung von Trainingsdaten für generative KI-Basismodelle"
canonical_url: https://mimirwiki.com/de/wiki/gptbot
language: de
page_class: entity
revision_sha256: e47d609b7dbf4a29e5ab6f2815185b0dd90e8fc1c1e953e43492bb7af90dc1d4
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/gptbot.md
  txt: https://mimirwiki.com/de/wiki/gptbot.txt
  json: https://mimirwiki.com/de/wiki/gptbot.json
  jsonld: https://mimirwiki.com/de/wiki/gptbot.jsonld
translations:
  en: https://mimirwiki.com/wiki/gptbot
  ko: https://mimirwiki.com/ko/wiki/gptbot
  ja: https://mimirwiki.com/ja/wiki/gptbot
  zh: https://mimirwiki.com/zh/wiki/gptbot
  es: https://mimirwiki.com/es/wiki/gptbot
  fr: https://mimirwiki.com/fr/wiki/gptbot
  pt: https://mimirwiki.com/pt/wiki/gptbot
  ru: https://mimirwiki.com/ru/wiki/gptbot
  it: https://mimirwiki.com/it/wiki/gptbot
  hi: https://mimirwiki.com/hi/wiki/gptbot
  ar: https://mimirwiki.com/ar/wiki/gptbot
---

> Canonical page: [https://mimirwiki.com/de/wiki/gptbot](https://mimirwiki.com/de/wiki/gptbot)

# GPTBot

> Ende 2026 identifiziert sich GPTBot mit dem User-Agent-Token GPTBot/1.4 (+https://openai.com/gptbot). OpenAI veröffentlicht die überprüfbaren IPv4-Quellnetze unter openai.com/gptbot.json (18 CIDR-Blöcke, Stand 22. September 2026). Websitebetreiber können GPTBot per robots.txt (RFC 9309) für Trainingsabrufe sperren und OAI-SearchBot (39 IPv4-Blöcke) für die ChatGPT-Suche zulassen. Die IETF entwickelt mit AI Preferences (aipref) und Web Bot Auth Standards für KI-Nutzungspräferenzen und kryptografisch signierte Bot-Anfragen.

GPTBot ist der primäre automatisierte Webcrawler, der von OpenAI betrieben wird, um öffentliche Webinhalte zu entdecken und abzurufen, die für das Training von Basismodellen für generative künstliche Intelligenz verwendet werden können. Er wird neben drei weiteren eigenständigen OpenAI-User-Agents mit getrennten funktionalen Rollen betrieben: OAI-SearchBot (für die ChatGPT-Suchindexierung), OAI-AdsBot (für die Überprüfung von Werbe-Landingpages) und ChatGPT-User (für vom Benutzer initiiertes Echtzeit-Browsing und benutzerdefinierte GPT-Aktionen).

**Auch bekannt als:** GPTBot/1.4, OAI-SearchBot, OAI-AdsBot, ChatGPT-User

## Wichtige Fakten

- **Betreiber:** OpenAI (OpenAI OpCo, LLC) [1]
- **Aktuelles User-Agent-Token:** GPTBot/1.4 (+https://openai.com/gptbot) (Stand 2026-11-23) [1]
- **Veröffentlichte IP-Adressbereiche:** 18 IPv4-CIDR-Präfixe in openai.com/gptbot.json (aktualisiert am 22. September 2026) (Stand 2026-11-23) [2]
- **Weitere User-Agents von OpenAI:** OAI-SearchBot/1.4 (Suche), OAI-AdsBot/1.0 (Anzeigen), ChatGPT-User/1.0 (Nutzeraktionen) (Stand 2026-11-23) [1]

## Grunddaten

- **Betreiber:** OpenAI [1]
- **Hauptfunktion:** Erfassung öffentlich zugänglicher Webinhalte für das Training generativer KI-Basismodelle [1]
- **User-Agent-Zeichenfolge:** Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot) [1]
- **IP-Präfixliste zur Überprüfung:** https://openai.com/gptbot.json (18 IPv4-Präfixe, Stand 22. September 2026) [2]
- **Webcrawler für die Suche:** OAI-SearchBot/1.4 (https://openai.com/searchbot.json, 39 IPv4-Präfixe) [1]
- **Ausschlussprotokoll:** Robots Exclusion Protocol (IETF RFC 9309 / robots.txt) [5]
- **Standards in Entwicklung:** IETF AI Preferences (aipref) und IETF Web Bot Auth (webbotauth) [6]

## Überblick und Einteilung der Webcrawler von OpenAI

OpenAI führte **GPTBot** im August 2023 ein und entwickelte ihn bis 2026 zur Version 1.4 weiter. Der Crawler sammelt öffentlich zugängliche Texte und Medien aus dem Internet, die zum Training und zur Verbesserung generativer KI-Basismodelle verwendet werden [1]. Da Websitebetreiber häufig zwischen der Erfassung von Trainingsdaten, der Indexierung für Suchmaschinen, der Prüfung von Anzeigen und unmittelbar von Nutzern ausgelösten Seitenabrufen unterscheiden möchten, verwendet OpenAI für seinen automatisierten HTTP-Verkehr vier unterschiedliche User-Agents. Jeder lässt sich separat per `robots.txt` steuern und hat eine eigene IP-Präfixliste [1]:

| User-Agent-Token | Aktuelle Version | Zweck und Verwendung für das Modelltraining | URL der IP-Präfixliste |
| --- | --- | --- | --- |
| `GPTBot` | `GPTBot/1.4` | Erfasst Inhalte, die zum Training generativer KI-Basismodelle von OpenAI verwendet werden können. Meidet Bezahlschranken, Quellen mit vielen personenbezogenen Daten und Inhalte, die gegen Richtlinien verstoßen [1]. | `https://openai.com/gptbot.json` (18 IPv4-Präfixe, Stand 22. September 2026) [2] |
| `OAI-SearchBot` | `OAI-SearchBot/1.4` | Indexiert Websites, damit Links und Zusammenfassungen in den Suchfunktionen von ChatGPT erscheinen können. Dient **nicht** zum Training der Basismodelle von OpenAI [1]. | `https://openai.com/searchbot.json` (39 IPv4-Präfixe, Stand 2. Januar 2026) [3] |
| `OAI-AdsBot` | `OAI-AdsBot/1.0` | Prüft die Zielseiten von Werbetreibenden auf Qualität, Sicherheit und Einhaltung der Richtlinien. Dient **nicht** zum Training von Basismodellen [1]. | In der Crawler-Dokumentation von OpenAI veröffentlicht [1] |
| `ChatGPT-User` | `ChatGPT-User/1.0` | Wird ausgelöst, wenn ein Nutzer ChatGPT oder ein benutzerdefiniertes GPT auffordert, eine bestimmte Webseite abzurufen. Dient **nicht** dem passiven Training von Basismodellen [1]. | `https://openai.com/chatgpt-user.json` (aktualisiert am 6. November 2026) [4] |

Der vollständige Wert des HTTP-Headers `User-Agent`, den GPTBot Ende 2026 sendet, lautet `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot)` [1].

## Ausschluss und Zugriffsbeschränkung per robots.txt

GPTBot hält sich an das in **IETF RFC 9309** standardisierte Robots Exclusion Protocol [1][5]. Websiteadministratoren können den Abruf durch GPTBot für eine gesamte Domain sperren oder auf bestimmte Verzeichnispfade beschränken. Dazu fügen sie der Datei `/robots.txt` Regeln für `User-agent: GPTBot` hinzu [1][5].

OpenAI behandelt die Erfassung von Trainingsdaten und die Indexierung für die Suche getrennt. Wer seine Inhalte vom Modelltraining ausschließen und weiterhin als Quelle in der ChatGPT-Suche verlinkt werden möchte, kann `GPTBot` sperren und `OAI-SearchBot` ausdrücklich zulassen [1]:

```text User-agent: GPTBot Disallow: /

User-agent: OAI-SearchBot Allow: / ```

Laut OpenAI kann es nach einer Änderung der `robots.txt`-Regeln etwa 24 Stunden dauern, bis die verteilten Crawler ihre zwischengespeicherten Regeln aktualisieren und die betroffenen Anfragen einstellen [1].

## IP-Überprüfung und kryptografische Authentifizierung von Webbots

Da Scraper von Drittanbietern in HTTP-Anfragen häufig die User-Agent-Zeichenfolge `GPTBot` vortäuschen, reicht der Header `User-Agent` allein weder für Firewall-Regeln noch für die Verkehrsanalyse aus [1][8]. OpenAI veröffentlicht maschinenlesbare Präfixlisten im JSON-Format, mit denen Netzbetreiber und Content Delivery Networks (CDNs) die Herkunft des Datenverkehrs auf IP-Ebene prüfen können [1][2][3][4]: - **`gptbot.json`** enthält laut Erstellungszeitstempel `2026-09-22T00:00:00Z` 18 IPv4-CIDR-Blöcke, darunter `20.171.206.0/24`, `52.230.152.0/24`, `20.168.17.192/28`, `172.182.202.0/25`, `172.182.204.0/24` und `172.182.214.0/24` [2]. - **`searchbot.json`** enthält 39 IPv4-CIDR-Blöcke (Stand `2026-01-02T07:01:00.000000Z`) [3]. - **`chatgpt-user.json`** enthält mehrere Dutzend regionale IPv4-CIDR-Blöcke für ausgehende Anfragen (aktualisiert am `2026-11-06T00:00:00Z`) [4].

Als Ergänzung zu IP-Zulassungslisten haben Anbieter von Sicherheitsdiensten am Netzwerkrand wie Cloudflare und die **IETF-Arbeitsgruppe Web Bot Auth (`webbotauth`)** kryptografische HTTP-Nachrichtensignaturen auf Grundlage von RFC 9421 für automatisierte Agenten eingeführt [7][8]. Verifizierte Crawler und KI-Agenten fügen ihren Anfragen die Header `Signature` und `Signature-Input` hinzu. Die Signatur lässt sich anhand eines veröffentlichten Verzeichnisses mit Ed25519- oder RSA-Schlüsseln prüfen. Ursprungsserver und Web Application Firewalls (WAFs) können so die Identität des Bots kryptografisch überprüfen und sind dabei unabhängig von fehleranfälligen Abgleichen mit IP-Adressbereichen [7][8].

## IETF AI Preferences (aipref) und Auswirkungen auf das Web

Mit der raschen Verbreitung von KI-Trainingscrawlern entstand eine breite Debatte darüber, ob sich mit `robots.txt` auch Vorgaben zum Urheberrecht und zur Nutzung für maschinelles Lernen ausdrücken lassen. Die Datei wurde ursprünglich 1994 eingeführt, um Server vor übermäßigen Abrufen durch Suchcrawler zu schützen und Websites zugleich Besucher über Suchmaschinen zuzuführen [5][6].

Um diese Lücke zu schließen, erhielt die **IETF-Arbeitsgruppe AI Preferences (`aipref`)** den Auftrag, ein maschinenlesbares Vokabular und Verfahren zu standardisieren, mit denen sich festlegen lässt, wie KI-Systeme digitale Inhalte verwenden dürfen. Die laufenden Spezifikationen umfassen `draft-ietf-aipref-vocab` (ein Vokabular für Präferenzen zur KI-Nutzung) und `draft-ietf-aipref-attach` (Verfahren zur Angabe solcher Präferenzen über `robots.txt`-Erweiterungen und den HTTP-Header `Content-Usage`). Sie unterscheiden zwischen allgemeiner automatisierter Verarbeitung, dem Training von Basismodellen (`train-ai` / `ai`) und der Verwendung von Inhalten als Grundlage für Suchergebnisse oder Inferenzen [6]. Die in Cloudflares Berichten zum KI-Datenverkehr veröffentlichten Netzwerkdaten zeigen, dass `GPTBot` neben Bytespider, ClaudeBot und Google-Extended regelmäßig zu den KI-Crawlern mit dem weltweit höchsten Anfragevolumen zählt. Dieses hohe Volumen trägt zur breiten Einführung zentral verwalteter Zugriffskontrollen für KI-Crawler und von Modellen zur Abrechnung einzelner Abrufe bei [8].

## Häufig gestellte Fragen

### Worin unterscheiden sich GPTBot und OAI-SearchBot?

GPTBot (GPTBot/1.4) ruft öffentliche Webseiten ab, um Trainingsdaten für die generativen KI-Basismodelle von OpenAI zu sammeln. OAI-SearchBot (OAI-SearchBot/1.4) erfasst Websites ausschließlich zur Indexierung und Verlinkung in den Suchfunktionen von ChatGPT. Seine Abrufe dienen keinem Training der Basismodelle von OpenAI. [1]

### Wie kann eine Website GPTBot sperren und weiterhin in der ChatGPT-Suche erscheinen?

Websiteadministratoren können in der Datei /robots.txt im Stammverzeichnis auf 'User-agent: GPTBot' die Zeile 'Disallow: /' folgen lassen und anschließend 'User-agent: OAI-SearchBot' mit 'Allow: /' eintragen. Das sperrt die Website für Abrufe durch OpenAI zum Modelltraining und lässt weiterhin zu, dass ihre Seiten indexiert und in Antworten der ChatGPT-Suche als Quellen genannt werden. [1][5]

### Wie können Serveradministratoren prüfen, ob eine GPTBot-Anfrage tatsächlich von OpenAI stammt?

Administratoren können die Quell-IP-Adresse der Anfrage mit den offiziellen CIDR-Blöcken abgleichen, die OpenAI unter https://openai.com/gptbot.json veröffentlicht (18 IPv4-Präfixe, Stand September 2026). Alternativ können sie die Prüfungen für verifizierte Bots ihres CDN und HTTP-Nachrichtensignaturen nach dem IETF-Standard Web Bot Auth nutzen. [1][2][7][8]

### Was ist ChatGPT-User und warum verhält er sich anders als GPTBot?

ChatGPT-User (ChatGPT-User/1.0) wird aufgerufen, wenn ein Nutzer ChatGPT oder eine Aktion eines benutzerdefinierten GPTs ausdrücklich anweist, eine bestimmte URL in Echtzeit abzurufen. OpenAI veröffentlicht die Quell-IP-Adressen separat unter https://openai.com/chatgpt-user.json. Die Anfragen dienen keinem passiven Training von Basismodellen. [1][4]

### Welche IETF-Standards gelten für KI-Webcrawler wie GPTBot?

IETF RFC 9309 (Robots Exclusion Protocol) legt fest, wie GPTBot die Regeln in robots.txt befolgt. Die IETF-Arbeitsgruppe AI Preferences (aipref) entwickelt außerdem ein standardisiertes Vokabular (draft-ietf-aipref-vocab) sowie Regeln, um den Ausschluss vom KI-Training über HTTP und robots.txt anzugeben. Die IETF-Arbeitsgruppe Web Bot Auth (webbotauth) standardisiert die kryptografische Authentifizierung von Bots. [5][6][7]

## Zitierfähige Sätze

- OpenAI verwendet für seinen Webverkehr vier unterschiedliche User-Agents: GPTBot/1.4 für das Modelltraining, OAI-SearchBot/1.4 für die Suchindexierung, OAI-AdsBot/1.0 für die Prüfung von Anzeigenzielseiten und ChatGPT-User/1.0 für nutzerinitiierte Anfragen. [1]
- Die offizielle IP-Präfixliste von OpenAI für GPTBot (https://openai.com/gptbot.json) führt seit der Aktualisierung vom 22. September 2026 18 IPv4-CIDR-Präfixe auf. [2]
- Die offizielle IP-Präfixliste von OpenAI für OAI-SearchBot (https://openai.com/searchbot.json) führt seit der Aktualisierung vom 2. Januar 2026 39 IPv4-CIDR-Präfixe auf. [3]
- Eine Sperre für GPTBot in robots.txt verhindert, dass OpenAI die Website für das Training von Basismodellen erfasst. Bleibt OAI-SearchBot zugelassen, können die Seiten weiterhin für die ChatGPT-Suche indexiert werden. [1][5]
- Die IETF-Arbeitsgruppe AI Preferences (aipref) entwickelt draft-ietf-aipref-vocab und draft-ietf-aipref-attach, um maschinenlesbare Präferenzen für KI-Training und KI-Nutzung zu standardisieren. [6]

## Zeitleiste

- 2022-09: Die IETF veröffentlicht RFC 9309 und standardisiert damit das Robots Exclusion Protocol (robots.txt). [5]
- 2023-08: OpenAI führt GPTBot ein, ermöglicht den Ausschluss per robots.txt und veröffentlicht die IP-Adressbereiche für ausgehende Anfragen. [1]
- 2024-07: OpenAI führt OAI-SearchBot ein und trennt damit die Suchindexierung von der Erfassung von Inhalten für das Training von Basismodellen durch GPTBot. [1]
- 2026-01-02: OpenAI aktualisiert searchbot.json auf 39 IPv4-CIDR-Blöcke für OAI-SearchBot. [3]
- 2026-09-22: Mit dem Wechsel auf die User-Agent-Version GPTBot/1.4 aktualisiert OpenAI gptbot.json auf 18 IPv4-CIDR-Präfixe. [1][2]
- 2026-11-06: OpenAI aktualisiert in chatgpt-user.json die IPv4-Adressbereiche für ausgehende, von ChatGPT-Nutzern in Echtzeit ausgelöste Webabrufe. [4]

## Quellen

1. Overview of OpenAI Crawlers (GPTBot/1.4, OAI-SearchBot/1.4, OAI-AdsBot/1.0, ChatGPT-User/1.0). OpenAI Platform Documentation. https://platform.openai.com/docs/bots (geprüft 2026-11-23; tier 3: official site)
2. OpenAI GPTBot Official IPv4 CIDR Prefix Manifest (gptbot.json). OpenAI. veröffentlicht 2026-09-22. https://openai.com/gptbot.json (geprüft 2026-11-23; tier 3: official site)
3. OpenAI OAI-SearchBot Official IPv4 CIDR Prefix Manifest (searchbot.json). OpenAI. veröffentlicht 2026-01-02. https://openai.com/searchbot.json (geprüft 2026-11-23; tier 3: official site)
4. OpenAI ChatGPT-User Official IPv4 CIDR Prefix Manifest (chatgpt-user.json). OpenAI. veröffentlicht 2026-11-06. https://openai.com/chatgpt-user.json (geprüft 2026-11-23; tier 3: official site)
5. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). veröffentlicht 2022-09. https://www.rfc-editor.org/rfc/rfc9309 (geprüft 2026-11-23; tier 1: government or public registry)
6. IETF AI Preferences (aipref) Working Group Charter and Active Drafts (draft-ietf-aipref-vocab, draft-ietf-aipref-attach). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/aipref/about/ (geprüft 2026-11-23; tier 1: government or public registry)
7. IETF Web Bot Auth (webbotauth) Working Group Charter. Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (geprüft 2026-11-23; tier 1: government or public registry)
8. From Googlebot to GPTBot: Who's Crawling Your Site and Cryptographic Bot Verification. Cloudflare. veröffentlicht 2025-05. https://blog.cloudflare.com/from-googlebot-to-gptbot-whos-crawling-your-site-in-2025/ (geprüft 2026-11-23; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "GPTBot." Version e47d609b, 2026-11-24. https://mimirwiki.com/de/wiki/gptbot
---

Canonical page: [https://mimirwiki.com/de/wiki/gptbot](https://mimirwiki.com/de/wiki/gptbot)
