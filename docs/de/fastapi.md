---
title: "FastAPI"
subtitle: "Python-Framework für Web-APIs, mit MCP-Unterstützung ab Version 0.169.0"
canonical_url: https://mimirwiki.com/de/wiki/fastapi
language: de
page_class: entity
revision_sha256: 694af58f5bf611b7fc90cf7ab8c7191f44b54d0ca868b0eba54e2002f8e033a9
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/de/wiki/fastapi.md
  txt: https://mimirwiki.com/de/wiki/fastapi.txt
  json: https://mimirwiki.com/de/wiki/fastapi.json
  jsonld: https://mimirwiki.com/de/wiki/fastapi.jsonld
translations:
  en: https://mimirwiki.com/wiki/fastapi
  ko: https://mimirwiki.com/ko/wiki/fastapi
  ja: https://mimirwiki.com/ja/wiki/fastapi
  zh: https://mimirwiki.com/zh/wiki/fastapi
  es: https://mimirwiki.com/es/wiki/fastapi
  fr: https://mimirwiki.com/fr/wiki/fastapi
  pt: https://mimirwiki.com/pt/wiki/fastapi
  ru: https://mimirwiki.com/ru/wiki/fastapi
  it: https://mimirwiki.com/it/wiki/fastapi
  hi: https://mimirwiki.com/hi/wiki/fastapi
  ar: https://mimirwiki.com/ar/wiki/fastapi
---

> Canonical page: [https://mimirwiki.com/de/wiki/fastapi](https://mimirwiki.com/de/wiki/fastapi)

# FastAPI

> FastAPI ist ein kostenloses Open-Source-Framework in Python zur Entwicklung von Web-APIs, also dem Teil eines Onlinedienstes, den andere Programme aufrufen. Die aktuelle Version ist 0.170.1 vom 28. Dezember 2026 und setzt Python 3.11 oder neuer voraus. Seit Version 0.169.0 kann FastAPI zudem einen MCP-Server betreiben, sodass KI-Assistenten wie ChatGPT und Claude seine Funktionen aufrufen können. Für die Web-API geschriebene Anmeldeprüfungen schützen diese MCP-Werkzeuge nicht; sie benötigen eine eigene Authentifizierung. In einer Umfrage aus dem Jahr 2024 gaben 38 % der Python-Entwickler an, FastAPI zu nutzen, mehr als Django (35 %) oder Flask (34 %).

FastAPI ist ein kostenloses Open-Source-Framework zur Entwicklung von Web-APIs in der Programmiersprache Python. Eine Web-API ist der Teil eines Onlinedienstes, den andere Programme aufrufen, um Daten oder Aktionen anzufordern. Sebastián Ramírez entwickelte FastAPI, dessen erste Version am 8. Dezember 2018 erschien. Seit der am 27. Dezember 2026 veröffentlichten Version 0.169.0 kann FastAPI Python-Funktionen über das Model Context Protocol (MCP) auch KI-Assistenten bereitstellen.

**Auch bekannt als:** FastAPI-Framework, fastapi (Python-Paket)

## Wichtige Fakten

- **Lizenz:** MIT, kostenlos nutzbar (Stand 2026-12-29) [4]
- **Erste Version:** 0.1.0, 8. Dezember 2018 (Stand 2026-12-29) [5]
- **Aktuelle Version:** 0.170.1, 28. Dezember 2026 (Stand 2026-12-29) [2]
- **MCP-Unterstützung:** Integriert seit Version 0.169.0, 27. Dezember 2026 (Stand 2026-12-29) [1]
- **Benötigte Python-Version:** 3.11 oder neuer (Stand 2026-12-29) [6]
- **Genutzt von:** 38 % der Python-Entwickler in einer Umfrage von 2024 (Stand 2026-12-29) [7]

## Grunddaten

- **Name:** FastAPI [3]
- **Typ:** Open-Source-Python-Framework für Web-APIs [3]
- **Entwickler:** Sebastián Ramírez [6]
- **Lizenz:** MIT [4]
- **Erstveröffentlichung:** 0.1.0 (8. Dezember 2018) [5]
- **Aktuelle Version:** 0.170.1 (28. Dezember 2026) [2]
- **Benötigte Python-Version:** 3.11 oder neuer [6]
- **Basiert auf:** Starlette und Pydantic [3]
- **MCP-Unterstützung:** Seit Version 0.169.0, über FastMCP [1]
- **GitHub-Sterne:** Etwa 105.900 (Stand: 29. Dezember 2026) [4]
- **Offizielle Website:** fastapi.tiangolo.com [3]

## Funktionsweise von FastAPI

FastAPI ist ein Framework zur Erstellung von Web-APIs mit Python.[3] Ein Framework stellt vorgefertigte Bausteine bereit, damit Entwickler nicht alles selbst schreiben müssen. In FastAPI schreibt ein Entwickler gewöhnliche Python-Funktionen und kennzeichnet, welchen Datentyp jede Eingabe haben soll.[3] FastAPI prüft eingehende Anfragen anschließend anhand dieser Kennzeichnungen und erzeugt Webseiten, die die API dokumentieren.[3]

FastAPI baut auf zwei weiteren Python-Bibliotheken auf. Starlette übernimmt den Web-Teil und Pydantic prüft die Daten.[3] Sebastián Ramírez entwickelte FastAPI und veröffentlichte es unter der MIT-Lizenz, die eine kostenlose Nutzung erlaubt.[4][6] Die erste Version, 0.1.0, erschien am 8. Dezember 2018.[5] Die aktuelle Version setzt Python 3.11 oder neuer voraus.[6]

## Aktuelle FastAPI-Versionen

Zwischen dem 25. und 28. Dezember 2026 gab es fünf Veröffentlichungen von FastAPI.[2] Die neueste Version ist 0.170.1.[2]

| Version | Datum | Wichtigste Änderung |
| --- | --- | --- |
| 0.168.5 | 25. Dezember 2026 | Verarbeitet Anfragen in Anwendungen mit vielen Adressen schneller |
| 0.169.0 | 27. Dezember 2026 | Fügt MCP-Unterstützung hinzu |
| 0.169.1 | 27. Dezember 2026 | Korrigiert die Prüfung einzelner Anfragewerte |
| 0.170.0 | 28. Dezember 2026 | Beantwortet `HEAD`-Anfragen automatisch für `GET`-Adressen |
| 0.170.1 | 28. Dezember 2026 | Behebt einen Fehler bei `205`-Antworten |

Die FastAPI-Entwickler haben Version 0.168.5 selbst gemessen. In einem Test mit 600 Adressen verarbeitete sie wiederholte Anfragen zwei- bis neunmal schneller als Version 0.168.4.[2] Sie weisen darauf hin, dass der Gewinn in einer realen Anwendung davon abhängt, welche Aufgaben die Anwendung sonst noch ausführt.[2]

FastAPI hat Version 1.0 noch nicht erreicht. Ein Wechsel der mittleren Versionsnummer, etwa von 0.169 auf 0.170, kann Änderungen mit sich bringen, die bestehenden Code unbrauchbar machen.[11] Die offizielle Dokumentation rät Entwicklern daher, die verwendete Version festzulegen.[11]

## Einrichten eines MCP-Servers in FastAPI

Das Model Context Protocol (MCP) ist ein Standard, über den KI-Anwendungen die Funktionen anderer Programme finden und nutzen können.[1][10] Mit FastAPI sind dafür drei Schritte erforderlich:[1]

- FastAPI mit dem MCP-Zusatzpaket installieren: `uv add "fastapi[standard,mcp]"`
- Den MCP-Server in der Anwendung erstellen: `mcp = app.mcp()`
- `@mcp.tool` über jede Funktion schreiben, die KI-Anwendungen nutzen dürfen

Der Server läuft anschließend unter der Adresse `/mcp` der Anwendung.[1] Im Hintergrund übernimmt FastMCP, ein eigenständiges Open-Source-Projekt, die Verarbeitung.[1] Die Tabelle vergleicht die beiden Möglichkeiten, eine Funktion bereitzustellen.[1]

| Frage | Web-API | MCP-Werkzeug |
| --- | --- | --- |
| Wer ruft es auf? | Websites, Apps und andere Programme | KI-Anwendungen wie ChatGPT, Codex und Claude |
| Wie wird es im Code gekennzeichnet? | `@app.get` und ähnliche Kennzeichnungen | `@mcp.tool` |
| Wo wird es aufgeführt? | Auf der Dokumentationsseite der API | In der Werkzeugliste des MCP-Servers |
| Greifen die Anmeldeprüfungen von FastAPI? | Ja | Nein |

Wenn die Anwendung eine öffentliche Adresse hat, muss die Einstellung `FASTAPI_PUBLIC_URL` diese Adresse enthalten. FastAPI Cloud setzt sie automatisch.[1]

## Anmeldeprüfungen von FastAPI schützen keine MCP-Werkzeuge

Jeder, der den MCP-Server einer FastAPI-Anwendung erreichen kann, kann dessen Werkzeuge nutzen, sofern der Entwickler keine Authentifizierung hinzufügt.[1] Anmeldeprüfungen, die FastAPI vor einer Funktion ausführt und die als Abhängigkeiten (dependencies) bezeichnet werden, gelten nicht für MCP-Werkzeuge. Dies trifft auch dann zu, wenn eine Prüfung für die gesamte Anwendung festgelegt wurde.[1]

Um die Werkzeuge zu schützen, übergibt der Entwickler beim Erstellen des Servers einen Authentifizierungsanbieter von FastMCP, wie in `app.mcp(auth=...)`.[1] Die eigene Dokumentation von FastMCP beschreibt eine andere Methode, die eine bestehende FastAPI-Anwendung auf einmal in MCP-Werkzeuge umwandelt.[9]

## Verbreitung unter Entwicklern und Hosting-Kosten

FastAPI war das meistgenutzte Python-Webframework in einer Umfrage der Python Software Foundation und JetBrains aus dem Jahr 2024. Mehr als 30.000 Python-Entwickler nahmen im Oktober und November 2024 daran teil.[7]

| Jahr | FastAPI | Django | Flask |
| --- | --- | --- | --- |
| 2021 | 21 % | 40 % | 41 % |
| 2022 | 25 % | 39 % | 39 % |
| 2023 | 29 % | 33 % | 33 % |
| 2024 | 38 % | 35 % | 34 % |

Das FastAPI-Paket wurde laut PyPI Stats im Monat vor dem 29. Dezember 2026 rund 582 Millionen Mal heruntergeladen.[12] An diesem Tag verzeichnete es auf GitHub etwa 105.900 Sterne, eine Auszeichnung, die Nutzer Projekten geben, die ihnen gefallen.[4]

FastAPI ist kostenlos. Das FastAPI-Team bietet zudem einen kostenpflichtigen Hosting-Dienst namens FastAPI Cloud an. Dies waren die Preise am 29. Dezember 2026:[8]

| Tarif | Preis pro Monat | Anwendungen | Teammitglieder |
| --- | --- | --- | --- |
| Hobby | 0 $ | 3 | 1 |
| Pro | 20 $ pro Team, zuzüglich Nutzung | 25 | Bis zu 10 |

## Häufig gestellte Fragen

### Wofür wird FastAPI verwendet?

FastAPI wird verwendet, um Web-APIs in Python zu erstellen. Über eine Web-API können Websites, Apps und andere Programme Daten oder Aktionen von einem Dienst anfordern. Seit Version 0.169.0 kann FastAPI Python-Funktionen über MCP auch KI-Assistenten bereitstellen. [1][3]

### Ist FastAPI kostenlos?

Ja. FastAPI ist Open-Source-Software unter der MIT-Lizenz und kostenlos nutzbar. Der Hosting-Dienst des Teams, FastAPI Cloud, ist ein separates Angebot. Am 29. Dezember 2026 gab es dort einen kostenlosen Hobby-Tarif und einen Pro-Tarif für 20 $ pro Team und Monat. [6][8]

### Was ist die aktuelle Version von FastAPI und welche Python-Version wird benötigt?

Die aktuelle Version ist 0.170.1, veröffentlicht am 28. Dezember 2026. Sie setzt Python 3.11 oder neuer voraus. [2][6]

### Wie unterstützt FastAPI MCP?

Mit der am 27. Dezember 2026 veröffentlichten Version 0.169.0 wurde eine integrierte Möglichkeit zum Betrieb eines MCP-Servers eingeführt. Der Entwickler installiert FastAPI mit dem Zusatzpaket mcp, erstellt den Server mit app.mcp() und kennzeichnet jede Funktion, die KI-Anwendungen nutzen dürfen. Der Server läuft unter der Adresse /mcp. [1][2]

### Schützen die Anmeldeprüfungen von FastAPI auch MCP-Werkzeuge?

Nein. Die Abhängigkeiten (dependencies) von FastAPI, einschließlich solcher, die für die gesamte Anwendung gelten, greifen bei MCP-Werkzeugen nicht. Ohne separate Authentifizierung kann jeder, der den MCP-Server erreicht, dessen Werkzeuge nutzen. Der Entwickler muss einen Authentifizierungsanbieter von FastMCP hinzufügen. [1]

### Wird FastAPI häufiger genutzt als Django oder Flask?

Ja, laut der Python-Entwicklerumfrage 2024 (Python Developers Survey): 38 % der Befragten nutzten FastAPI, 35 % Django und 34 % Flask. In der Umfrage von 2023 lag FastAPI mit 29 % gegenüber jeweils 33 % noch hinter beiden. [7]

## Zitierfähige Sätze

- FastAPI ist ein kostenloses Open-Source-Framework in Python zur Erstellung von Web-APIs, das von Sebastián Ramírez entwickelt wurde. [3][6]
- Die erste Version von FastAPI, 0.1.0, erschien am 8. Dezember 2018. [5]
- Am 29. Dezember 2026 war 0.170.1 die aktuelle Version von FastAPI. [2][6]
- FastAPI verfügt seit der am 27. Dezember 2026 veröffentlichten Version 0.169.0 über eine integrierte Unterstützung für das Model Context Protocol (MCP). [1][2]
- Die Anmeldeprüfungen von FastAPI gelten nicht für MCP-Werkzeuge; diese benötigen eine eigene Authentifizierung. [1]
- In der Python-Entwicklerumfrage 2024 (Python Developers Survey) nutzten 38 % der Befragten FastAPI, 35 % Django und 34 % Flask. [7]
- Die aktuelle Version von FastAPI setzt Python 3.11 oder neuer voraus. [6]

## Zeitleiste

- 2018-12-08: FastAPI 0.1.0, die erste Version, wird veröffentlicht. [5]
- 2026-12-25: Version 0.168.5 beschleunigt Anwendungen mit vielen Adressen. [2]
- 2026-12-27: Version 0.169.0 fügt MCP-Unterstützung hinzu. [2]
- 2026-12-28: Die Versionen 0.170.0 und 0.170.1 werden veröffentlicht. [2]

## Quellen

1. MCP - Model Context Protocol - FastAPI. FastAPI. https://fastapi.tiangolo.com/tutorial/mcp/ (geprüft 2026-12-29; tier 3: official site)
2. Release Notes - FastAPI. FastAPI. veröffentlicht 2026-12-28. https://fastapi.tiangolo.com/release-notes/ (geprüft 2026-12-29; tier 3: official site)
3. FastAPI - FastAPI. FastAPI. https://fastapi.tiangolo.com/ (geprüft 2026-12-29; tier 3: official site)
4. GitHub - fastapi/fastapi: FastAPI framework, high performance, easy to learn, fast to code, ready for production · GitHub. FastAPI. https://github.com/fastapi/fastapi (geprüft 2026-12-29; tier 3: official site)
5. fastapi · PyPI. Python Package Index. veröffentlicht 2018-12-08. https://pypi.org/project/fastapi/0.1.0/ (geprüft 2026-12-29; tier 3: official site)
6. fastapi · PyPI. Python Package Index. veröffentlicht 2026-12-28. https://pypi.org/project/fastapi/ (geprüft 2026-12-29; tier 3: official site)
7. Python Developers Survey 2024 Results. Python Software Foundation and JetBrains. https://lp.jetbrains.com/python-developers-survey-2024/ (geprüft 2026-12-29; tier 2: academic or news)
8. Pricing • FastAPI Cloud. FastAPI Cloud. https://fastapicloud.com/pricing/ (geprüft 2026-12-29; tier 3: official site)
9. FastAPI 🤝 FastMCP - FastMCP. FastMCP. https://gofastmcp.com/docs/integrations/fastapi (geprüft 2026-12-29; tier 3: official site)
10. Architecture overview - Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture (geprüft 2026-12-29; tier 2: academic or news)
11. About FastAPI versions - FastAPI. FastAPI. https://fastapi.tiangolo.com/deployment/versions/ (geprüft 2026-12-29; tier 3: official site)
12. PyPI Download Stats. PyPI Stats. https://pypistats.org/packages/fastapi (geprüft 2026-12-29; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "FastAPI." Version 694af58f, 2026-12-29. https://mimirwiki.com/de/wiki/fastapi
---

Canonical page: [https://mimirwiki.com/de/wiki/fastapi](https://mimirwiki.com/de/wiki/fastapi)
