---
title: "Ladybird (Webbrowser)"
subtitle: "Unabhängiger Open-Source-Webbrowser, der von der gemeinnützigen Ladybird Browser Initiative von Grund auf neu entwickelt wird; seit dem 23. November 2026 in der öffentlichen Alpha-Phase"
canonical_url: https://mimirwiki.com/de/wiki/ladybird-browser
language: de
page_class: entity
revision_sha256: 039d2f5702bb01a8d090590ab5cd6b4e0ed0c45f1506d116f9353bc4dc6b1540
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/ladybird-browser.md
  txt: https://mimirwiki.com/de/wiki/ladybird-browser.txt
  json: https://mimirwiki.com/de/wiki/ladybird-browser.json
  jsonld: https://mimirwiki.com/de/wiki/ladybird-browser.jsonld
translations:
  en: https://mimirwiki.com/wiki/ladybird-browser
  ko: https://mimirwiki.com/ko/wiki/ladybird-browser
  ja: https://mimirwiki.com/ja/wiki/ladybird-browser
  zh: https://mimirwiki.com/zh/wiki/ladybird-browser
  es: https://mimirwiki.com/es/wiki/ladybird-browser
  fr: https://mimirwiki.com/fr/wiki/ladybird-browser
  pt: https://mimirwiki.com/pt/wiki/ladybird-browser
  ru: https://mimirwiki.com/ru/wiki/ladybird-browser
  it: https://mimirwiki.com/it/wiki/ladybird-browser
  hi: https://mimirwiki.com/hi/wiki/ladybird-browser
  ar: https://mimirwiki.com/ar/wiki/ladybird-browser
---

> Canonical page: [https://mimirwiki.com/de/wiki/ladybird-browser](https://mimirwiki.com/de/wiki/ladybird-browser)

# Ladybird (Webbrowser)

> Ursprünglich innerhalb von SerenityOS begonnen und 2024 als eigenständiges Projekt ausgegliedert, veröffentlichte Ladybird am 23. November 2026 seine erste öffentliche Rolling-Alpha-Version für macOS und Linux unter der BSD-2-Clause-Lizenz. Ausschließlich durch Spenden und Sponsoring ohne voreingestellte Suchmaschinenverträge oder Krypto-Token finanziert, erreichte der Browser in den ersten acht Tagen rund 10.000 tägliche Nutzer und 3.762 Rückmeldungen. Version 2026.52.0 (22. Dezember 2026) ergänzte größenveränderbare Erweiterungs-Seitenleisten, Native Messaging, Bitwarden-Autofill-Listen, HTTP-Authentifizierungsdialoge, Unterstützung für Microsoft-Teams-Anrufe sowie eine JavaScript-Speicherbereinigung im Leerlauf, die das Ergebnis in Speedometer 3 um etwa 3 % steigerte.

Ladybird ist ein freier Open-Source-Webbrowser auf Basis einer eigenständigen, von Grund auf neu entwickelten Engine, die nicht von Chromium, Gecko oder WebKit abgespalten wurde, getragen von der gemeinnützigen US-Organisation (501(c)(3)) Ladybird Browser Initiative.

**Auch bekannt als:** Ladybird, Ladybird Browser, Ladybird Browser Initiative

## Wichtige Fakten

- **Entwicklung & Trägerschaft:** Ladybird Browser Initiative (gemeinnützige US-Organisation nach 501(c)(3)) [1]
- **Lizenz:** BSD-2-Clause [4]
- **Start der öffentlichen Alpha:** 23. November 2026 (macOS und Linux) [6]
- **Aktuelle Alpha-Version:** 2026.52.0 (22. Dezember 2026) (Stand 2026-12-26) [3]
- **GitHub-Resonanz:** 72.822 Sterne, 3.515 Forks (Stand: 26. Dezember 2026) (Stand 2026-12-26) [4]
- **Finanzierungsmodell:** Ausschließlich Spenden und Sponsoring; keine Suchmaschinenverträge oder Krypto-Token [5]

## Grunddaten

- **Kategorie:** Unabhängiger Webbrowser & Browser-Engine [5]
- **Ursprung:** 2024 aus SerenityOS ausgegliedert [1]
- **Organisation:** Ladybird Browser Initiative (gemeinnützige 501(c)(3)-Organisation) [5]
- **Lizenz:** BSD-2-Clause [4]
- **Plattformen:** macOS und Linux (noch keine Version für Windows oder Mobilgeräte) [1]
- **Aktuelle Version:** 2026.52.0 (Alpha), 22. Dezember 2026 [3]
- **Frühe Alpha-Nutzung:** ~10.000 tägliche Nutzer (Auto-Update-Abfragen, 30. Nov. 2026) [7]
- **Repository:** github.com/LadybirdBrowser/ladybird [4]

## Unabhängige Engine, Ursprung und gemeinnützige Trägerschaft

Ladybird ist ein plattformübergreifender Webbrowser, der von Grund auf neu entwickelt wurde, ohne auf einer Abspaltung (Fork) von Chromium, Gecko oder WebKit zu basieren.[5] Er entstand ursprünglich als Web-Betrachter innerhalb des Hobby-Betriebssystems SerenityOS, bevor er 2024 als eigenständiges Projekt ausgegliedert wurde.[1][5] Nach dieser Trennung ging Ladybird dazu über, für Standardaufgaben wie die Bild- und Audiodekodierung Drittanbieter-Bibliotheken einzusetzen, anstatt jede Abhängigkeit intern selbst zu programmieren.[5]

Hinter dem Projekt steht die **Ladybird Browser Initiative**, eine nach US-Steuerrecht (501(c)(3)) anerkannte gemeinnützige Organisation, die sich vollständig über Spenden und Unternehmenssponsoring finanziert.[1][5] Auf der offiziellen Website wird erklärt, dass keinerlei Verträge über Standardsuchmaschinen, Krypto-Token oder andere Formen der Nutzermonetarisierung akzeptiert werden.[5] Im Newsletter vom November 2026 begrüßte die Initiative Lovable als Gold-Sponsor und Polar als Silber-Sponsor.[7] Am 26. Dezember 2026 verzeichnete das unter der `BSD-2-Clause`-Lizenz stehende GitHub-Repository **72.822 Sterne** und **3.515 Forks**.[4]

## Öffentliche Alpha am 23. November 2026 und Telemetriedaten der ersten Woche

Am 23. November 2026 kündigte Andreas Kling die ersten herunterladbaren öffentlichen Alpha-Builds von Ladybird für **macOS und Linux** über einen fortlaufenden Auto-Update-Kanal an, wodurch das zuvor erforderliche Kompilieren aus dem Quellcode entfiel.[1][6] Kling wies offen darauf hin, dass Alpha-Versionen auf einigen Websites fehlerhaft funktionieren und gelegentlich abstürzen werden, und warnte ausdrücklich, dass man derzeit keinerlei Sicherheitsgarantien gebe ("we make no promises about security today"), wobei er Sicherheitsforscher einlud, Schwachstellen direkt zu melden.[6] Absturzberichte werden lokal angezeigt, sodass Nutzer sie vor einer freiwilligen Übermittlung einsehen können; zudem unterstützt der Browser WebDriver und das Firefox-DevTools-Protokoll für Entwickler.[6][7]

Im Projekt-Newsletter vom 30. November 2026 meldete Ladybird auf Grundlage der Auto-Update-Abfragen rund **10.000 tägliche Nutzer**.[7] In den ersten acht Tagen reichten Nutzer **3.762 Feedback-Berichte** ein, bestehend aus **2.315 Meldungen über fehlerhafte Websites** (verteilt auf fast 1.200 verschiedene Websites, angeführt von YouTube, Google, Twitch, GitHub und X) sowie **1.447 Absturzberichten** (rund 420 Signaturen), von denen etwa ein Viertel bereits behoben war.[7] Zwei Drittel dieser Meldungen stammten von Linux-Systemen und erstreckten sich über **33 Distributionen**, **14 Desktop-Umgebungen**, **69 Kernel-Versionen**, **92 Grafiktreiber-Builds** und **186 GPU-Modelle**.[7]

## Wichtige Änderungen in Version 2026.52.0 (22. Dezember 2026)

Die am 22. Dezember 2026 veröffentlichte Version `2026.52.0 (alpha)` erweiterte die Erweiterungs-APIs, die Bedienelemente der Desktop-Oberfläche sowie die Webkompatibilität unter macOS und Linux.[2][3]

| Bereich | Bestätigte PRs | Zusammenfassung der Änderung |
| --- | --- | --- |
| Erweiterungen | `#18670`, `#18949` | Größenveränderbare Seitenleiste für Erweiterungen, die beim Tab-Wechsel erhalten bleibt; optionale Freigabe von Erweiterungen in privaten Fenstern (standardmäßig deaktiviert) [3] |
| Erweiterungen | `#19127`, `#19060`, `#18952`, `#18843`, `#19062` | Native Messaging mit lokalen Anwendungen, Tastenkürzel, Ersetzen der Seite für neue Tabs, Anmeldung bei Online-Konten sowie Installation älterer unsignierter Erweiterungen von `addons.mozilla.org` [3] |
| Passwortmanager-Autofill | `#19053` | Autofill-Vorschläge von Bitwarden erscheinen als Liste unterhalb von Anmeldefeldern [3] |
| Benutzeroberfläche | `#18036`, `#18112`, `#19486` | Eingabeaufforderungen für Benutzername und Passwort bei HTTP-Authentifizierung, `<datalist>`-Formularvorschläge sowie Mehrfachauswahl samt Verschieben in Ordner unter `about:bookmarks` [3] |
| Adressleiste & IDN | `#19088`, `#19076`, `#17678`, `#19050`, `#18608` | Autovervollständigung nach einmaligem Besuch, Öffnen von Geräten im lokalen Netzwerk, IDNs in Originalschrift (sofern nicht verwechselbar), Bildvergrößerung per Klick und aktualisiertes Anwendungssymbol [3] |
| Webkompatibilität | `#19144` | Teilnahme an Anrufen in Microsoft Teams ist nun möglich [3] |
| Rendering & Websites | `#16396`, `#18476`, `#19227`, `#19398`, `#18915`, `#18415`, `#18689`, `#18540`, `#18694`, `#19047`, `#18698` | SVG-Marker und `<animateTransform>`, `shape-outside`, `text-autospace`, CSS `ident()`/`random-item()`/`revert-rule`, Fehlerbehebungen für Google Store, GitLab-Merge-Requests, espn.com, Yahoo-Suche sowie fehlerhafte Blockaden durch DevTools-Erkennung [3] |

## Leistung, Stabilität und Sicherheitshärtung in 2026.52.0

Version `2026.52.0` führte eine inkrementelle sowie im Leerlauf ausgeführte JavaScript-Speicherbereinigung (Garbage Collection, `#19270`, `#19419`) ein, die laut Veröffentlichungshinweisen den **Speedometer-3-Wert um etwa 3 % erhöht**.[3] Das standardmäßige Deaktivieren des vorsorglich gestarteten Reserve-Tab-Prozesses (`#18450`) spart rund **15 MB** Arbeitsspeicher (wiederherstellbar über eine Einstellung), während `#18792`, `#19299`, `#19154` und `#19202` offene Verbindungen wiederverwenden, den Speicherbedarf von Tabs unter Linux senken und die Quelltextanzeige (View Page Source) bei minimierten Skripten beschleunigen.[3]

Stabilitätskorrekturen behoben eingefrorene Videos von Chrome-Teilnehmern in Videoanrufen wie Google Meet (`#19200`), Startabstürze unter Linux bei Nicht-UTF-8-Dateinamen von Schriftarten (`#19414`), Abstürze auf bestimmten ARM-Linux-Telefonen und -Platinen (`#19450`) sowie Abstürze des Grafikprozesses unter macOS (`#19455`, `#19089`).[3] Sicherheits- und Datenschutzaktualisierungen löschten Sitzungs-Cookies beim Neustart, sofern Tabs nicht wiederhergestellt werden (`#18666`), verhinderten das Vortäuschen (Spoofing) Website-übergreifender `blob:`-URLs durch Webprozesse (`#19496`), blockierten unbefugte Informationslecks über Cookie-Änderungen in per Sandbox isolierten Seiten (`#19493`) und weiteten die Durchsetzung der Content Security Policy auf Prefetch-Anfragen aus (`#19485`).[3]

## Einschränkungen und unbestätigte Punkte

Trotz schneller Entwicklungszyklen befindet sich Ladybird weiterhin in einem frühen Alpha-Stadium. Bislang gibt es keinen Windows-Build (für einen späteren Zeitpunkt geplant), keine mobile App und keine DRM-Medienwiedergabe für Dienste wie Netflix.[1] Die Übersicht auf `browsers.to` hält fest, dass unabhängige Tests Ladybird deutlich unter der Hälfte des Speedometer-Werts von Chrome einordneten, und verzeichnet weder einen integrierten Passwortmanager noch eine geräteübergreifende Synchronisierung.[1] Zu beachten ist, dass die Zusammenfassung auf `browsers.to` weiterhin angibt, Ladybird unterstütze keine Erweiterungen, wohingegen die fortlaufenden Veröffentlichungshinweise zu `2026.52.0` den Ausbau der WebExtension-APIs dokumentieren.[1][3]

Bei Passwortmanagern von Drittanbietern bestätigt `2026.52.0` ausdrücklich die Unterstützung für Autofill-Vorschläge von Bitwarden (`#19053`), während eine Integration von **1Password** in den Veröffentlichungshinweisen zu `2026.52.0` nicht erwähnt wird und unbestätigt bleibt.[3] Eine unabhängige Überprüfung des vom Projekt gemeldeten Zuwachses von rund 3 % bei Speedometer 3 sowie eine breite Praxiskompatibilität mit Webanwendungen sind ebenfalls noch unbestätigt.[3]

## Häufig gestellte Fragen

### Basiert Ladybird auf Chromium, Firefox Gecko oder WebKit?

Nein. Ladybird baut auf einer eigenständigen, von Grund auf neu geschriebenen Browser-Engine auf, die ursprünglich innerhalb von SerenityOS begonnen und 2024 in ein eigenes Projekt ausgegliedert wurde. [1][5]

### Wie wird Ladybird finanziert?

Das Projekt wird von der Ladybird Browser Initiative betrieben, einer gemeinnützigen US-Organisation nach 501(c)(3), die sich ausschließlich über Spenden und Sponsoring finanziert und auf Standardsuchmaschinenverträge, Krypto-Token oder Nutzermonetarisierung verzichtet. [1][5][7]

### Ist Ladybird bereit, als täglicher Hauptbrowser für sicherheitsbewusste Nutzer und unter Windows eingesetzt zu werden?

Nein. Mit Stand Dezember 2026 handelt es sich um eine Alpha-Version für macOS und Linux ohne Windows-Build, ohne mobile App, ohne DRM-Streaming wie Netflix und mit einer ausdrücklichen Warnung des Gründers, dass derzeit noch keine Sicherheitsgarantien gegeben werden. [1][6]

### Welche wichtigen Neuerungen brachte Ladybird 2026.52.0?

Die Version vom 22. Dezember 2026 ergänzte größenveränderbare Seitenleisten für Erweiterungen, optionale Erweiterungen in privaten Fenstern, Native Messaging, HTTP-Authentifizierungsdialoge, <datalist>-Vorschläge, Bitwarden-Autofill-Listen (#19053), Unterstützung für Microsoft-Teams-Anrufe (#19144) sowie eine JS-Speicherbereinigung im Leerlauf, die Speedometer 3 um etwa 3 % verbessert (#19270, #19419). [2][3]

### Bestätigt Ladybird 2026.52.0 die Unterstützung für 1Password?

Nein. Die Veröffentlichungshinweise zu 2026.52.0 bestätigen zwar die Unterstützung für Autofill-Vorschläge von Bitwarden (#19053), erwähnen 1Password jedoch nicht, sodass eine 1Password-Integration unbestätigt bleibt. [3]

## Zitierfähige Sätze

- Ladybird nutzt eine von Grund auf neu geschriebene Browser-Engine anstelle einer Abspaltung von Chromium, Gecko oder WebKit und wird von der gemeinnützigen US-Organisation (501(c)(3)) Ladybird Browser Initiative getragen. [1][5]
- Das Projekt veröffentlichte am 23. November 2026 fortlaufend aktualisierte öffentliche Alpha-Builds für macOS und Linux unter der BSD-2-Clause-Lizenz, wies jedoch darauf hin, dass noch keine Sicherheitsgarantien gegeben werden. [4][6]
- In den ersten acht Tagen der Alpha-Phase verzeichnete Ladybird rund 10.000 tägliche Nutzer (laut Auto-Update-Abfragen) und 3.762 von Nutzern eingereichte Feedback-Berichte (2.315 fehlerhafte Websites, 1.447 Abstürze). [7]
- Version 2026.52.0 (22. Dezember 2026) ergänzte Vorschlagslisten für Bitwarden-Autofill (#19053), Unterstützung für Microsoft-Teams-Anrufe (#19144) sowie eine JavaScript-Speicherbereinigung im Leerlauf, die den Speedometer-3-Wert um etwa 3 % steigerte (#19270, #19419). [2][3]
- Mit Stand Dezember 2026 fehlen Ladybird ein Windows-Build, eine mobile App sowie die DRM-Wiedergabe für Dienste wie Netflix; zudem ist eine Unterstützung für 1Password in den Veröffentlichungshinweisen zu 2026.52.0 nicht aufgeführt. [1][3]

## Zeitleiste

- 2024: Ladybird spaltet sich von SerenityOS ab und wird zu einem eigenständigen Open-Source-Browserprojekt. [1][5]
- 2026-11-23: Andreas Kling startet die fortlaufend aktualisierten öffentlichen Alpha-Builds von Ladybird für macOS und Linux. [1][6]
- 2026-11-30: Der November-Newsletter meldet rund 10.000 tägliche Nutzer, 3.762 Feedback-Berichte in den ersten acht Tagen sowie die neuen Sponsoren Lovable und Polar. [7]
- 2026-12-22: Ladybird veröffentlicht Version 2026.52.0 (Alpha) mit Seitenleisten für Erweiterungen, Bitwarden-Autofill-Listen, Unterstützung für Microsoft-Teams-Anrufe und rund 3 % Zuwachs bei Speedometer 3 durch JS-Speicherbereinigung im Leerlauf. [2][3]

## Quellen

1. Ladybird Browser: Features, Privacy & Review. browsers.to. https://browsers.to/ladybird (geprüft 2026-12-26; tier 2: academic or news)
2. Ladybird Release Notes - December 2026 Latest Updates. Releasebot. veröffentlicht 2026-12-23. https://releasebot.io/updates/ladybirdbrowser (geprüft 2026-12-26; tier 2: academic or news)
3. Ladybird 2026.52.0 (alpha). GitHub. veröffentlicht 2026-12-22. https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.52.0 (geprüft 2026-12-26; tier 3: official site)
4. LadybirdBrowser/ladybird repository. GitHub. https://github.com/LadybirdBrowser/ladybird (geprüft 2026-12-26; tier 3: official site)
5. Ladybird: A truly independent web browser. Ladybird Browser Initiative. https://ladybird.org/ (geprüft 2026-12-26; tier 3: official site)
6. Ladybird is now in alpha. Ladybird Browser Initiative. veröffentlicht 2026-11-23. https://ladybird.org/posts/alpha/ (geprüft 2026-12-26; tier 3: official site)
7. This Month in Ladybird (November 2026). Ladybird Browser Initiative. veröffentlicht 2026-11-30. https://ladybird.org/newsletter/2026-11-30/ (geprüft 2026-12-26; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Ladybird (Webbrowser)." Version 039d2f57, 2026-12-26. https://mimirwiki.com/de/wiki/ladybird-browser
---

Canonical page: [https://mimirwiki.com/de/wiki/ladybird-browser](https://mimirwiki.com/de/wiki/ladybird-browser)
