---
title: "Amazon Shopping MCP"
subtitle: "Protokoll für Agent-zu-Agent-Handel, das die Produktsuche von Instinct mit dem Checkout von Alexa for Shopping verbindet"
canonical_url: https://mimirwiki.com/de/wiki/amazon-shopping-mcp
language: de
page_class: entity
revision_sha256: 489a5b770ba00d5cabbf9a838f903534bf97024abf2124a7b6c5e228ffe4e3b5
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/amazon-shopping-mcp.md
  txt: https://mimirwiki.com/de/wiki/amazon-shopping-mcp.txt
  json: https://mimirwiki.com/de/wiki/amazon-shopping-mcp.json
  jsonld: https://mimirwiki.com/de/wiki/amazon-shopping-mcp.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-shopping-mcp
  ko: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
  ja: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
  zh: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
  es: https://mimirwiki.com/es/wiki/amazon-shopping-mcp
  fr: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
  pt: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
  ru: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
  it: https://mimirwiki.com/it/wiki/amazon-shopping-mcp
  hi: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
  ar: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
---

> Canonical page: [https://mimirwiki.com/de/wiki/amazon-shopping-mcp](https://mimirwiki.com/de/wiki/amazon-shopping-mcp)

# Amazon Shopping MCP

> Die Integration ist für alle Instinct-Nutzer in den USA über iMessage und RCS verfügbar, ohne dass ein Amazon-Konto verknüpft werden muss. Sie verbindet den persönlichen Kontext von Instinct mit Amazons Katalog von mehreren hundert Millionen Produkten. Instinct kann Käufe jedoch nicht abschließen: Nutzer folgen einem Übergabelink zu Alexa for Shopping auf der Website oder in der App von Amazon, um Details zu recherchieren und den Kauf abzuschließen. TechCrunch wies darauf hin, dass dieser Schritt im Gegensatz zur Sperrung des Meta-Agenten Muse durch Amazon im September 2026 steht.

Amazons Shopping Model Context Protocol (MCP) ist eine am 21. Dezember 2026 eingeführte Agent-zu-Agent-Handelsintegration. Sie ermöglicht es einem externen KI-Assistenten (zunächst Instinct), maßgeschneiderte Produktempfehlungen von Alexa for Shopping abzurufen, während Anmeldung und Checkout innerhalb von Amazon bleiben.

**Auch bekannt als:** Amazon Shopping Model Context Protocol, Partnerschaft Amazon und Instinct, Alexa for Shopping MCP

## Wichtige Fakten

- **Starttermin:** 21. Dezember 2026 (nur USA) [1]
- **Erster Partner:** Instinct (iMessage und RCS) [1]
- **Protokollgrundlage:** Shopping MCP (Model Context Protocol) [1]
- **Konto erforderlich:** Nein für die Suche, ja für den Checkout [1]
- **Zuständig für den Checkout:** Alexa for Shopping (Amazon-App und Website) [2]

## Grunddaten

- **Name der Integration:** Amazon Shopping MCP [1]
- **Betreiber:** Amazon (AI Commerce) [1]
- **Erster externer Agent:** Instinct (Gründer: Noah Shinn) [1]
- **Starttermin:** 21. Dezember 2026 [1]
- **Kanäle:** iMessage und RCS (Nutzer in den USA) [1]
- **Katalogumfang:** Mehrere hundert Millionen Produkte [1]
- **Übergabeziel:** Alexa for Shopping (App und Website) [2]
- **Grundlagenstandard:** Model Context Protocol (MCP) [6]

## Überblick über Amazon Shopping MCP und den Start mit Instinct

Am **21. Dezember 2026** kündigte **Amazon** eine Partnerschaft mit dem persönlichen KI-Assistenten **Instinct** an, der von **Noah Shinn** gegründet wurde. Es ist die erste offengelegte Vereinbarung, die einen externen KI-Agenten über **Amazons Shopping Model Context Protocol (MCP)** mit dem Amazon-Shop verbindet.[1][2][3] **MCP** ist ein offener Standard (gepflegt unter `modelcontextprotocol`, mit Spezifikationsversionen wie `2025-11-25`), der KI-Modelle mit externen Werkzeugen und Datenquellen verbinden soll.[6][7][8]

Ed Banti, Vizepräsident für AI Commerce bei Amazon, sagte, die Integration ermögliche **Instinct-Nutzern in den USA** über **iMessage und RCS**, sich von **Alexa for Shopping** maßgeschneiderte Empfehlungen aus Amazons Katalog mit mehreren hundert Millionen Artikeln geben zu lassen.[1][5]

## Ablauf von Amazon Shopping MCP und Übergabemodell

Die Integration trennt **Produktsuche** vom **Checkout**:[1][2]

| Phase | Plattform | Konto erforderlich? |
| --- | --- | --- |
| Suche und Filterung | Instinct (iMessage / RCS) | Keine Einrichtung und keine Amazon-Anmeldung nötig |
| Vertiefte Recherche und Warenkorb | Alexa for Shopping (Amazon-App / Website) | Optional bis zum Kauf |
| Abschließender Checkout | Amazon-App / Website | Ja (Anmeldung mit Amazon-Konto) |

Anhand von Beispielen wie Marathon-Laufschuhen oder Zutaten für Apfelkuchen, die nach Postleitzahl abgeglichen werden, erklärte Amazon, dass Instinct angegebene Präferenzen über mehrere Gespräche hinweg speichert, Optionen verfeinert und Nutzern einen **Übergabelink** bereitstellt. Über diesen Link können sie mit **Alexa for Shopping** auf der Website oder in der App von Amazon weitermachen, um ergänzende Artikel zu prüfen, Preise einzusehen und den Kauf sicher abzuschließen.[1][3]

## Strategischer Kontext von Amazon Shopping MCP

TechCrunch und The Next Web beschrieben das Instinct-Modell als Ansatz zur Lead-Generierung, mit dem Amazon **auf eigene Bedingungen** am agentischen Handel teilnehmen kann, ohne die Kontrolle über den Checkout oder Transaktionsgebühren abzugeben.[2][3] TechCrunch wies darauf hin, dass Amazon den Shopping-Agenten **Muse von Meta** im **September 2026** von seiner E-Commerce-Plattform sperrte, nachdem Meta angedeutet hatte, Muse könnte an einem Prozentsatz der über den Agenten ermöglichten Transaktionen beteiligt werden.[2][3]

Die kommerziellen Bedingungen zwischen Amazon und Instinct wurden **nicht offengelegt**.[2]

## Amazon Shopping MCP: Nicht bestätigte Punkte

Stand 22. Dezember 2026 sind in den ausgewerteten Quellen folgende Punkte nicht offengelegt: **Finanz- oder Umsatzbeteiligungsbedingungen** der Vereinbarung mit Instinct, **technische API- und Schema-Spezifikationen** des proprietären Shopping-MCP-Endpunkts von Amazon, **internationale Einführungstermine** über die USA hinaus sowie **Zeitpläne für die Anbindung weiterer externer KI-Agenten**.[1][2]

## Häufig gestellte Fragen

### Was ist Amazon Shopping MCP?

Es handelt sich um Amazons Agent-zu-Agent-Handelsintegration auf Basis des Model Context Protocol (MCP). Sie ermöglicht externen KI-Assistenten wie Instinct, bei Alexa for Shopping maßgeschneiderte Amazon-Produktempfehlungen anzufragen. [1][3]

### Können Nutzer Produkte direkt in Instinct kaufen?

Nein. Instinct übernimmt die Suche und die Empfehlungen und stellt danach einen Link bereit. Über diesen Link schließen die Nutzer den Kauf mit Alexa for Shopping in der Amazon-App oder auf der Website ab. [1][2]

### Müssen Instinct-Nutzer ein Amazon-Konto verknüpfen?

Nein. Für die Suche nach Amazon-Empfehlungen in Instinct über iMessage oder RCS sind weder ein Konto noch eine Einrichtung nötig. Für den Abschluss des Kaufs ist jedoch eine Anmeldung mit einem Amazon-Konto erforderlich. [1][2]

### Worin unterscheidet sich das von Amazons Haltung gegenüber Metas Muse?

TechCrunch berichtete, dass Amazon Muse von Meta im September 2026 sperrte, unter anderem wegen Bedenken, dass Agenten an Transaktionen mitverdienen. Instinct dagegen verweist Käufer für den Checkout zurück in die App oder auf die Website von Amazon. [2][3]

### Wo ist die Integration von Amazon und Instinct verfügbar?

Zum Start am 21. Dezember 2026 steht sie allen Instinct-Nutzern in den USA über iMessage und RCS zur Verfügung. [1][5]

## Zitierfähige Sätze

- Am 21. Dezember 2026 ging Amazon über sein Shopping Model Context Protocol (MCP) eine Partnerschaft mit Instinct für Agent-zu-Agent-Produktempfehlungen ein. [1][3]
- Die Funktion steht allen Instinct-Nutzern in den USA über iMessage und RCS zur Verfügung. Für die Produktsuche ist keine Verknüpfung mit einem Amazon-Konto erforderlich. [1][5]
- Instinct kann keine Käufe abschließen. Nutzer klicken auf einen Übergabelink zu Alexa for Shopping in der App oder auf der Website von Amazon, um den Kauf abzuschließen. [1][2]
- Die kommerziellen Bedingungen der Partnerschaft zwischen Amazon und Instinct wurden nicht offengelegt. [2]
- Amazon hatte Metas Shopping-Agenten Muse bereits im September 2026 von seiner E-Commerce-Plattform gesperrt. [2][3]

## Zeitleiste

- 2026-09: Amazon sperrt den Shopping-Agenten Muse von Meta auf seiner E-Commerce-Plattform. [2]
- 2026-12-21: Amazon und Instinct starten in den USA Produktempfehlungen über iMessage und RCS, die auf Shopping MCP und Alexa for Shopping basieren. [1][2]

## Quellen

1. Amazon and Instinct partner to make AI shopping easier. About Amazon. veröffentlicht 2026-12-21. https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping (geprüft 2026-12-22; tier 3: official site)
2. AI agent Instinct now lets you browse Amazon, but you'll need to use Alexa to check out. TechCrunch. veröffentlicht 2026-12-21. https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/ (geprüft 2026-12-22; tier 2: academic or news)
3. Instinct partners with Amazon for AI shopping via Alexa for Shopping. The Next Web (TNW). veröffentlicht 2026-12-21. https://thenextweb.com/news/instinct-amazon-ai-agent-shopping-alexa-for-shopping (geprüft 2026-12-22; tier 2: academic or news)
4. Amazon Brings Shopping Recommendations to Instinct's US Users. Unite.AI. https://www.unite.ai/amazon-brings-shopping-recommendations-to-instincts-us-users/ (geprüft 2026-12-22; tier 2: academic or news)
5. 아마존, 외부 AI 에이전트에 문 열었다...인스팅트와 첫 협력. DigitalToday (디지털투데이). veröffentlicht 2026-12-22. https://www.digitaltoday.co.kr/news/articleView.html?idxno=724353 (geprüft 2026-12-22; tier 2: academic or news)
6. Specification (2025-11-25) | Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/specification/2025-11-25 (geprüft 2026-12-22; tier 2: academic or news)
7. What is the Model Context Protocol (MCP)?. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro (geprüft 2026-12-22; tier 2: academic or news)
8. Model Context Protocol | GitHub. Model Context Protocol (GitHub). https://github.com/modelcontextprotocol (geprüft 2026-12-22; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Amazon Shopping MCP." Version 489a5b77, 2026-12-22. https://mimirwiki.com/de/wiki/amazon-shopping-mcp
---

Canonical page: [https://mimirwiki.com/de/wiki/amazon-shopping-mcp](https://mimirwiki.com/de/wiki/amazon-shopping-mcp)
