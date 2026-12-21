---
title: "ARTEX"
subtitle: "Open-Source-Framework für KI-gestützte Multi-Agenten-Penetrationstests in Go, für automatisierte Eindringversuche missbraucht"
canonical_url: https://mimirwiki.com/de/wiki/artex
language: de
page_class: entity
revision_sha256: d5455a4a54f0754ff2332ec23d69e0699fccc8115577e2ca6003c1f996157619
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/artex.md
  txt: https://mimirwiki.com/de/wiki/artex.txt
  json: https://mimirwiki.com/de/wiki/artex.json
  jsonld: https://mimirwiki.com/de/wiki/artex.jsonld
translations:
  en: https://mimirwiki.com/wiki/artex
  ko: https://mimirwiki.com/ko/wiki/artex
  ja: https://mimirwiki.com/ja/wiki/artex
  zh: https://mimirwiki.com/zh/wiki/artex
  es: https://mimirwiki.com/es/wiki/artex
  fr: https://mimirwiki.com/fr/wiki/artex
  pt: https://mimirwiki.com/pt/wiki/artex
  ru: https://mimirwiki.com/ru/wiki/artex
  it: https://mimirwiki.com/it/wiki/artex
  hi: https://mimirwiki.com/hi/wiki/artex
  ar: https://mimirwiki.com/ar/wiki/artex
---

> Canonical page: [https://mimirwiki.com/de/wiki/artex](https://mimirwiki.com/de/wiki/artex)

# ARTEX

> Im Juli 2026 vom Entwickler „Autumn-27“ auf GitHub für autorisierte Sicherheitstests veröffentlicht und im Oktober 2026 entfernt, besteht ARTEX über Forks, Archivkopien und kommerzielle Ableger (ARTEX PRO) fort. FBI-IC3-Warnungen vom 13. November und 5. Dezember 2026 berichteten, dass Angreifer Aufklärung und privilegierten Zugriff in unter drei Stunden verketten und über 1.600 exponierte Konsolen gefunden wurden. CrowdStrike meldete einen 91-fachen Anstieg KI-gestützter Eindringversuche von Juli bis November 2026.

ARTEX ist ein autonomes Multi-Agenten-Framework für Penetrationstests, das in Go geschrieben ist. Es verbindet große Sprachmodelle (Large Language Models, LLMs) mit natürlichsprachlichen Zielen und übersetzt diese in mehrphasige Cyberoperationen. Es wurde im Juli 2026 auf GitHub veröffentlicht und im Oktober 2026 entfernt; über Forks und eine kommerzielle Variante (ARTEX PRO) wurde es vielfach missbraucht.

**Auch bekannt als:** ARTEX PRO, 아르텍스

## Wichtige Fakten

- **Sprache / Architektur:** Go; LLM-gesteuerte Multi-Agenten-Plattform [1]
- **GitHub-Verlauf:** Im Juli 2026 veröffentlicht („Autumn-27“); im Oktober 2026 entfernt [1]
- **Genannte Angriffsgeschwindigkeit (FBI):** Unter 3 Stunden bis zu privilegiertem Zugriff [1]
- **Exponierte Konsolen (Anfang Nov.):** Über 1.600 öffentlich erreichbare Instanzen [1]
- **Anstieg KI-gestützter Eindringversuche:** 91-facher Anstieg, Juli bis November 2026 (CrowdStrike) [4]

## Grunddaten

- **Name:** ARTEX [1]
- **Typ:** Autonomes Multi-Agenten-Framework für Penetrationstests [1]
- **Sprache:** Go [1]
- **Ursprünglicher Autor (Alias):** Autumn-27 (GitHub, Juli 2026) [1]
- **Original-Repository entfernt:** Oktober 2026 (Forks und ARTEX PRO bestehen fort) [1]
- **Höchststand GitHub-Sterne:** Schätzungsweise 1.500 bis 2.000 (in 10 Wochen) [1]
- **FBI-Warnungen:** FLASH-20261113-001; I-120526-PSA [2]
- **Indikatorenpaket:** I-120326-PSA_stix_bundle.json [3]

## Herkunft, Architektur und Entfernung von ARTEX

Laut **FBI FLASH-20261113-001** (13. November 2026) ist **ARTEX** ein Open-Source-Framework für Penetrationstests auf Basis von **Go**, das von großen Sprachmodellen (LLMs) gesteuert wird. Es wandelt übergeordnete taktische Ziele in mehrstufige Netzwerkaufklärung, Ausnutzung und Datenexfiltration um, und zwar in Maschinengeschwindigkeit.[1] Im **Juli 2026** wurde es vom Entwickler **„Autumn-27“** für autorisierte Tests innerhalb definierter Prüfbereiche (Scopes) auf GitHub veröffentlicht. Innerhalb von 10 Wochen erreichte es schätzungsweise **1.500 bis 2.000 Sterne**, bevor es im **Oktober 2026** entfernt wurde.[1]

Trotz der Entfernung des Original-Repositorys zirkuliert ARTEX laut FBI weiterhin über Community-Forks, lokalisierte Varianten, archivierte Kopien und eine kommerzielle Edition (**ARTEX PRO**).[1]

## Missbrauch und KI-Eindringmetriken laut CrowdStrike

Seit mindestens **August 2026** setzen böswillige Akteure ARTEX in den Branchen Finanzdienstleistungen, Behörden, Technologie, Verteidigung, Halbleiter, Energie, Gesundheitswesen, Industrie, Telekommunikation und Recht ein. Dies unterscheidet sich von klassischen Ransomware-Gruppen wie [Akira](https://mimirwiki.com/de/wiki/akira-ransomware).[1][4] FBI und CrowdStrike berichteten:

| Kennzahl / Indikator | Gemeldeter Wert | Quelle |
| --- | --- | --- |
| Von der Zielerfassung bis zum privilegierten Zugriff | **Unter 3 Stunden** bei einigen Eindringversuchen | FBI FLASH-20261113-001 [1] |
| Öffentlich erreichbare ARTEX-Konsolen | **Über 1.600 Instanzen** (Anfang Nov. 2026) | FBI FLASH-20261113-001 [1] |
| Wachstum KI-gestützter Eindringversuche | **91-fach** (Juli bis Nov. 2026) | CrowdStrike (9. Dez. 2026) [4] |
| Folgehinweis und IOCs | PSA `I-120526-PSA` + STIX-JSON-Paket | FBI IC3 (Dez. 2026) [2][3] |

CrowdStrike warnte am 9. Dezember 2026 zudem separat vor Spionageakteuren, darunter **VAPOR PANDA**, die laufende globale ARTEX-Kampagnen durchführen, sowie vor finanziell motivierten Cyberkriminellen.[4]

## FBI-IC3-Hinweise und defensive Indikatoren

Im Anschluss an **FLASH-20261113-001** (13. November 2026) veröffentlichte das FBI IC3 am **5. Dezember 2026** die **PSA I-120526-PSA** mit aktualisierten Taktiken, Techniken und Verfahren (TTPs) sowie Indikatoren für eine Kompromittierung (IOCs) für automatisierte Eindringversuche mit ARTEX und anderen agentenbasierten Frameworks.[1][2][6] Verteidiger können das beiliegende maschinenlesbare STIX-JSON-Paket (`I-120326-PSA_stix_bundle.json`) einlesen. Der CrowdStrike-Beitrag vom 18. Dezember 2026 beschreibt, wie sich mit Falcon Guardian und MCP-basierten Workflows KI-gesteuerte Bedrohungen untersuchen lassen.[3][5]

## Unbestätigte Angaben zu ARTEX

Stand 21. Dezember 2026 sind die Gesamtzahl privater Forks und kommerzieller Einsätze weltweit, die vollständige Zuordnung aller beobachteten Akteure sowie die finanziellen Gesamtschäden bei betroffenen Organisationen in den zitierten Berichten von Behörden und Sicherheitsanbietern nicht bestätigt.[1][2][4]

## Häufig gestellte Fragen

### Was ist ARTEX?

ARTEX ist ein in Go geschriebenes, LLM-gesteuertes Multi-Agenten-Framework für Penetrationstests. Es wurde im Juli 2026 auf GitHub für autorisierte Tests veröffentlicht und später missbraucht, um Cyberangriffe von der Aufklärung bis zur Datenexfiltration zu automatisieren. [1]

### Warum ist ARTEX noch aktiv, obwohl das GitHub-Repository gelöscht wurde?

Der Entwickler „Autumn-27“ hat das Original-Repository im Oktober 2026 entfernt. Laut FBI besteht ARTEX dennoch über Community-Forks, archivierte Kopien, lokalisierte Varianten und eine kommerzielle Version namens ARTEX PRO fort. [1]

### Wie schnell und wie verbreitet sind ARTEX-bezogene Eindringversuche?

FBI FLASH-20261113-001 berichtet, dass einige Eindringversuche in unter drei Stunden von der Zielerfassung bis zum privilegierten Zugriff führten, und nennt für Anfang November 2026 über 1.600 öffentlich erreichbare Konsolen. CrowdStrike meldete einen 91-fachen Anstieg KI-gestützter Eindringversuche von Juli bis November 2026. [1][4]

### Wo finden Verteidiger offizielle Indikatoren für eine Kompromittierung?

Das FBI IC3 veröffentlichte Indikatoren und Hinweise in FLASH-20261113-001 (13. November 2026), in der PSA I-120526-PSA (5. Dezember 2026) und im STIX-Paket I-120326-PSA_stix_bundle.json. [1][2][3]

## Zitierfähige Sätze

- ARTEX ist eine LLM-gesteuerte, autonome Multi-Agenten-Plattform für Penetrationstests, geschrieben in Go. [1]
- Im Juli 2026 von „Autumn-27“ veröffentlicht (mit rund 1.500 bis 2.000 Sternen), wurde das Original-Repository im Oktober 2026 entfernt. Forks und ARTEX PRO bestehen jedoch fort. [1]
- FBI FLASH-20261113-001 stellte fest, dass einige Eindringversuche in unter drei Stunden privilegierten Zugriff erreichten, und zählte Anfang November 2026 über 1.600 exponierte Konsolen. [1]
- Am 5. Dezember 2026 veröffentlichte das FBI IC3 die Folgewarnung I-120526-PSA zusammen mit einem STIX-JSON-Paket mit Indikatoren. [2][3]
- CrowdStrike meldete am 9. Dezember 2026, dass KI-gestützte Eindringversuche von Juli bis November 2026 um das 91-fache zugenommen haben, und verwies auf ARTEX-Kampagnen von VAPOR PANDA. [4]
- Die Gesamtzahl privater Forks, die vollständige Zuordnung und die finanziellen Verluste der Opfer sind zum 21. Dezember 2026 nicht bestätigt. [1][4]

## Zeitleiste

- 2026-07: Der Entwickler „Autumn-27“ veröffentlicht ARTEX auf GitHub. [1]
- 2026-08: Böswillige Cyberakteure beginnen, ARTEX in verschiedenen Branchen weltweit einzusetzen. [1][4]
- 2026-10: Das ursprüngliche ARTEX-GitHub-Repository wird entfernt, während Forks und ARTEX PRO fortbestehen. [1]
- 2026-11-13: Das FBI veröffentlicht FLASH-20261113-001 mit einer Warnung vor ARTEX-Eindringversuchen und über 1.600 exponierten Konsolen. [1]
- 2026-12-05: Das FBI IC3 veröffentlicht die Folgewarnung I-120526-PSA mit aktualisierten TTPs und IOCs. [2][3]
- 2026-12-09: CrowdStrike meldet einen 91-fachen Anstieg KI-gestützter Eindringversuche von Juli bis November 2026. [4]

## Quellen

1. FBI FLASH-20261113-001: Threat Overview of ARTEX Autonomous Penetration Testing Framework (PDF). FBI Internet Crime Complaint Center (IC3). veröffentlicht 2026-11-13. https://www.ic3.gov/CSA/2026/261113.pdf (geprüft 2026-12-21; tier 1: government or public registry)
2. Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector (I-120526-PSA). FBI Internet Crime Complaint Center (IC3). veröffentlicht 2026-12-05. https://www.ic3.gov/PSA/2026/PSA261205 (geprüft 2026-12-21; tier 1: government or public registry)
3. FBI IC3 STIX Indicators Bundle (I-120326-PSA_stix_bundle.json). FBI Internet Crime Complaint Center (IC3). https://www.ic3.gov/PSA/2026/I-120326-PSA_stix_bundle.json (geprüft 2026-12-21; tier 1: government or public registry)
4. The Rise of ARTEX: How Security Leaders Must Respond. CrowdStrike. veröffentlicht 2026-12-09. https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/ (geprüft 2026-12-21; tier 2: academic or news)
5. Investigate AI Threats with Falcon Guardian and CrowdStrike MCP. CrowdStrike. veröffentlicht 2026-12-18. https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/ (geprüft 2026-12-21; tier 2: academic or news)
6. Public Service Announcements - Internet Crime Complaint Center (IC3). FBI IC3. https://www.ic3.gov/PSA (geprüft 2026-12-21; tier 1: government or public registry)

## Diese Seite zitieren

Mimirwiki. "ARTEX." Version d5455a4a, 2026-12-21. https://mimirwiki.com/de/wiki/artex
---

Canonical page: [https://mimirwiki.com/de/wiki/artex](https://mimirwiki.com/de/wiki/artex)
