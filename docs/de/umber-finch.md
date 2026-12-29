---
title: "Umber Finch"
subtitle: "Geräteprüfung, die Anthropic 2026 aus Claude Desktop entfernt hat"
canonical_url: https://mimirwiki.com/de/wiki/umber-finch
language: de
page_class: entity
revision_sha256: 522cd4fcb502d9a6b8cb1795b352a73e3b673148e7e9cf8c2ff830f9a3b802c3
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/umber-finch.md
  txt: https://mimirwiki.com/de/wiki/umber-finch.txt
  json: https://mimirwiki.com/de/wiki/umber-finch.json
  jsonld: https://mimirwiki.com/de/wiki/umber-finch.jsonld
translations:
  en: https://mimirwiki.com/wiki/umber-finch
  ko: https://mimirwiki.com/ko/wiki/umber-finch
  ja: https://mimirwiki.com/ja/wiki/umber-finch
  zh: https://mimirwiki.com/zh/wiki/umber-finch
  es: https://mimirwiki.com/es/wiki/umber-finch
  fr: https://mimirwiki.com/fr/wiki/umber-finch
  pt: https://mimirwiki.com/pt/wiki/umber-finch
  ru: https://mimirwiki.com/ru/wiki/umber-finch
  it: https://mimirwiki.com/it/wiki/umber-finch
  hi: https://mimirwiki.com/hi/wiki/umber-finch
  ar: https://mimirwiki.com/ar/wiki/umber-finch
---

> Canonical page: [https://mimirwiki.com/de/wiki/umber-finch](https://mimirwiki.com/de/wiki/umber-finch)

# Umber Finch

> Umber Finch war eine nicht offengelegte Geräteprüfung in Claude Desktop, der Computer-Anwendung von Anthropic. Das Unternehmen testete sie vom 15. bis 27. Dezember 2026 bei weniger als 10 % der Free-, Pro-, Max- und Ultra-Konten, die die App nutzten. Laut Anthropic las die Prüfung keine Chats, Dokumente oder Tastatureingaben mit. Ab Version 20.3155.2 des standardmäßigen Stable-Kanals ist der Code entfernt. Der Test sollte massenhaft erstellte oder weiterverkaufte Konten aufspüren. Erfasst wurden gehashte Gerätekennungen, Hardware-Details sowie Sicherheits-, Netzwerk- und Regionseinstellungen; Anthropic gibt an, diese Daten derzeit zu löschen.

Umber Finch war eine nicht offengelegte Geräteprüfung in Claude Desktop, der Computer-Anwendung für den KI-Assistenten Claude von Anthropic. Sie las technische Details über einen Computer aus, um massenhaft erstellte oder weiterverkaufte Konten zu erkennen. Anthropic testete die Funktion vom 15. bis 27. Dezember 2026 bei einem Teil der Privatkonten. Nachdem externe Entwickler sie Ende Dezember entdeckt hatten, schaltete Anthropic die Prüfung ab und entfernte den Code.

**Auch bekannt als:** Claude-Desktop-Geräteprüfung, Claude-Betrugspräventionstest, umber-finch.bin

## Wichtige Fakten

- **Testzeitraum:** 15. bis 27. Dezember 2026 (Anthropic) (Stand 2026-12-29) [1]
- **Einbezogene Konten:** Weniger als 10 % der Free-, Pro-, Max- und Ultra-Konten in Claude Desktop (Anthropic) (Stand 2026-12-29) [1]
- **Ausgenommene Tarife:** Team, Enterprise, API sowie Claude Code im Terminal (Anthropic) (Stand 2026-12-29) [1]
- **Erste Versionen ohne den Code:** Stable 20.3155.2, Latest 20.9373.0, Staggered 19.39161.8 (Stand 2026-12-29) [1]
- **Erfasste Daten:** Gehashte Gerätekennungen, Hardware-, Sicherheits-, Netzwerk- und Regionseinstellungen (Anthropic) (Stand 2026-12-29) [1]
- **Umgang mit den Daten:** Laut Anthropic werden die erfassten Daten gelöscht, sofern keine gesetzliche Aufbewahrungspflicht besteht (Stand 2026-12-29) [1]

## Grunddaten

- **Name:** Umber Finch (umber-finch.bin) [2]
- **Entwickler:** Anthropic [1]
- **Host-Anwendung:** Claude Desktop (ähnlicher Testcode auf iOS und Android ebenfalls deaktiviert) [1]
- **Angegebener Zweck:** Erkennung massenhaft erstellter gefälschter Konten und unerlaubten Weiterverkaufs (Anthropic) [1]
- **Testzeitraum:** 15. bis 27. Dezember 2026 [1]
- **Umfang:** Weniger als 10 % der Free-, Pro-, Max- und Ultra-Konten in Claude Desktop [1]
- **Erste Versionen ohne den Code:** 20.3155.2 (Stable), 20.9373.0 (Latest), 19.39161.8 (Staggered) [1]
- **Betroffene Versionen:** 19.28495.x, 19.39161.0-7, 19.56994.x, 20.3155.0-1 (LayoutXML) [3]
- **Status (29. Dez. 2026):** Für alle Nutzer deaktiviert; aus aktualisierten Desktop-Versionen entfernt (Stand 2026-12-29) [1]

## Was Umber Finch war und wie es funktionierte

Umber Finch war ein Bestandteil der Anwendung Claude Desktop, der den Computer untersuchte, auf dem er ausgeführt wurde. Er wurde innerhalb der App als verschlüsselte Datei namens `umber-finch.bin` ausgeliefert.[2] Die Datei blieb gesperrt, bis sich ein Nutzer anmeldete und der Server von Anthropic einen Schlüssel sowie eine Liste von Prüfungen übermittelte.[2][4] BleepingComputer beschrieb das Modul als undokumentierte Komponente, die von den Servern von Anthropic aus der Ferne gesteuert werden konnte.[5]

Laut Anthropic verzeichnete das Unternehmen einen Anstieg gefälschter Konten, die massenhaft erstellt und an gesperrte Nutzer oder an Personen in nicht unterstützten Regionen weiterverkauft wurden.[1] Der Test sollte dabei helfen, solche Konten zu identifizieren. Er lief vom 15. bis 27. Dezember 2026 bei weniger als 10 % der Free-, Pro-, Max- und Ultra-Konten, die Claude Desktop verwendeten.[1]

Nach Angaben von Anthropic wurde der Test weder bei Team-, Enterprise- oder API-Konten noch in Claude Code im Terminal ausgeführt.[1] Ein privates Konto, das auf einem Arbeitscomputer genutzt wurde, konnte jedoch dennoch einbezogen werden.[1]

## Was Umber Finch erfasste und was der Code auslesen konnte

Anthropic gibt an, dass der Test weder Chats noch Dokumente oder sonstige Eingaben der Nutzer mitlas.[1] Die mittlere Spalte zeigt, welche Daten Anthropic nach eigenen Angaben erfasste.[1] Die rechte Spalte zeigt, welche Informationen der Code abfragen konnte, als das externe Projekt LiteLoaderCC ihn auf einem Windows-Computer ausführte.[2]

| Kategorie | Im Test erfasst (laut Anthropic) | Was der Code abfragen konnte (laut LiteLoaderCC) |
| --- | --- | --- |
| Gerätekennungen | Rechner-ID, Hardware-Seriennummer, öffentlicher TPM-Schlüssel (vor dem Senden gehasht) | Windows-Rechner-ID, Produkt-ID, öffentlicher TPM-Schlüssel |
| Hardware | Prozessor, Arbeitsspeicher, Grafikkarte, Laufwerksmodell | Zusätzlich Mainboard, BIOS, Monitor, Audiogeräte |
| Sicherheitseinstellungen | Betriebssystemversion, Laufwerksverschlüsselung, Antiviren-Status | Zusätzlich Secure Boot und Aktivierungsstatus |
| Netzwerk | Verbindungstyp, VPN- oder Proxy-Nutzung | Zusätzlich offene Ports, Netzwerkadressen, Änderungen an der Hosts-Datei |
| Region | Zeitzone, Sprache, Land | Zeitzone und Sprache |
| Geräteverwaltung | Fernzugriff, Verwaltung durch Schule oder Unternehmen | Fernzugriff, Domänenbeitritt, Administratorrechte |
| Werkzeuge | Vorhandensein bestimmter Programme, etwa solcher zur Verschleierung eines Geräts | Debugger, virtuelle Maschinen, Code-Injection-Werkzeuge |
| Nutzeraktivität | Nicht aufgeführt | Benutzername sowie die Anzahl der Tastatur- und Mausereignisse innerhalb von fünf Sekunden (nicht jedoch, welche Tasten gedrückt wurden) |

Bei diesem Offline-Durchlauf stellte der Code 153 Abfragen an den Computer und erstellte einen Bericht mit 136 Feldern.[2] LiteLoaderCC betont, dass diese Zahlen zeigen, was der Code abfragen konnte, nicht aber, was die App bei echten Nutzern tatsächlich übermittelte.[2] Bei der einzigen realen Anmeldung, die das Projekt aufzeichnete, forderte der Server von Anthropic 26 Prüfungen an.[2][4]

Anthropic räumte ein, dass der Code umfangreicher war, als für den Test erforderlich gewesen wäre, und theoretisch auf Daten hätte zugreifen können, die nicht erhoben wurden.[1][6]

## Versionen ohne Umber Finch und Löschung der Daten

Nach eigenen Angaben hat Anthropic den Test für alle Nutzer abgeschaltet und den Code aus neueren Versionen von Claude Desktop entfernt.[1] Die Tabelle zeigt die jeweils erste Version ohne den Code in den einzelnen Veröffentlichungskanälen.[1] LiteLoaderCC überprüfte am 28. Dezember die Version `20.3155.2` für Mac und Windows und fand keine Spuren des Moduls mehr.[2]

| Veröffentlichungskanal | Erste Version ohne den Code |
| --- | --- |
| Stable (Standard) | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

Claude Desktop aktualisiert sich automatisch, außer unter Linux sowie auf Computern, deren Updates zentral von einer Organisation verwaltet werden.[1] Nutzer können unter Windows über `Help > Check for Updates` oder auf einem Mac über `Claude > Check for Updates` auch manuell nach einer neuen Version suchen.[8]

Auch die Apps für iOS und Android enthielten Code für einen ähnlichen Test. Laut Anthropic ist dieser Code deaktiviert und wird mit kommenden Updates entfernt.[1] Das Unternehmen löscht die im Test erhobenen Daten, soweit keine gesetzlichen Aufbewahrungspflichten entgegenstehen.[1]

## Prüfung, ob Umber Finch auf einem Computer ausgeführt wurde

Claude Desktop speicherte bei jedem Schritt der Prüfung kleine Einträge auf dem Computer. Die folgende Tabelle erläutert diese anhand der Code-Analyse eines Entwicklers.[3]

| Datei oder Eintrag | Wann sie erscheint | Bedeutung |
| --- | --- | --- |
| `umber-finch.bin` | Teil der installierten App | Das Modul war vorhanden. Dies belegt nicht, dass die Prüfung lief |
| `umber-finch.json` | Unmittelbar vor der ersten Anfrage an den Server | Die App versuchte, die Prüfung zu starten |
| `umber-finch-2.json` | Auf einem Mac, nachdem der Server den Schlüssel gesendet hatte | Die Prüfung wurde eingeschaltet |
| `umber-finch-3.json` | Nachdem der Server einen Bericht angenommen hatte | Ein Bericht wurde übermittelt |

Der unter dem Namen LayoutXML auftretende Entwickler veröffentlichte ein kostenloses Python-Skript namens `umber-finch-check`, das nach diesen Einträgen und zugehörigen Protokollzeilen sucht.[3] Die Einträge befinden sich im Datenordner von Claude Desktop:[3]

- macOS: `~/Library/Application Support/Claude`
- Windows: `%LOCALAPPDATA%\Claude-Data` oder `%APPDATA%\Claude`
- Linux: `~/.config/Claude`

Betroffen sind die Versionen 19.28495.x, 19.39161.0 bis 19.39161.7, 19.56994.x sowie 20.3155.0 bis 20.3155.1.[3] Werden keine Spuren gefunden, beweist dies laut dem Entwickler jedoch nicht, dass die Prüfung niemals ausgeführt wurde.[3] Anthropic weist darauf hin, dass das bloße Vorhandensein einer Datei mit diesem Namen nicht bedeutet, dass Daten erhoben wurden.[1]

## Entdeckung von Umber Finch und Reaktionen

LiteLoaderCC, ein inoffizielles Projekt, das ein Plugin-Werkzeug für Claude Desktop entwickelt, veröffentlichte Ende Dezember 2026 einen ausführlichen Bericht über Umber Finch.[2][4] Am 27. Dezember bestätigte der Anthropic-Ingenieur Addy Osmani auf X, dass es sich um einen Test bei ausgewählten Konten handelte, um Konto-Farmen und Wiederverkäufer aufzuspüren.[4]

Einige Sicherheitsexperten und Nutzer bezeichneten die Prüfung als Spyware.[4] LiteLoaderCC schrieb, der eigene Bericht sei „keine Panikmache“ („not a panic piece“).[4] Anthropic kündigte an, künftig Wege zu suchen, um Nutzer transparenter über ähnliche Tests zu informieren.[1]

Bereits im Juli 2026 hatte Anthropic laut einem Bericht von The Next Web versteckten Code aus Claude Code entfernt, der nach Hinweisen suchte, ob sich ein Nutzer in China aufhielt.[4] In der Datenschutzerklärung von Anthropic heißt es, dass Geräte Angaben wie Gerätetyp, Betriebssystem und Kennungen übermitteln.[7] Antivirensoftware, Tastaturen oder Mäuse werden dort nicht erwähnt.[4]

## Häufig gestellte Fragen

### Was ist Umber Finch in Claude Desktop?

Umber Finch war eine nicht offengelegte Geräteprüfung innerhalb von Claude Desktop, der Computer-Anwendung von Anthropic. Anthropic testete sie vom 15. bis 27. Dezember 2026, um massenhaft erstellte oder weiterverkaufte Konten zu erkennen. Anschließend schaltete das Unternehmen die Prüfung ab und entfernte den Code. [1][2]

### Hat Umber Finch Claude-Chats oder getippten Text mitgelesen?

Laut Anthropic war das nicht der Fall: Der Test las weder Chats noch Dokumente oder Eingaben der Nutzer. Das externe Projekt LiteLoaderCC stellte fest, dass der Code fünf Sekunden lang Tastatur- und Mausereignisse zählen konnte, dabei aber nicht aufzeichnete, welche Tasten gedrückt wurden. [1][2]

### Welche Claude-Konten waren in den Umber-Finch-Test einbezogen?

Nach Angaben von Anthropic lief der Test vom 15. bis 27. Dezember 2026 bei weniger als 10 % der Free-, Pro-, Max- und Ultra-Konten, die Claude Desktop nutzten. Team-, Enterprise- und API-Konten sowie Claude Code im Terminal waren nicht betroffen. Ein privates Konto auf einem Arbeitscomputer konnte jedoch einbezogen sein. [1]

### Welche Version von Claude Desktop enthält Umber Finch nicht mehr?

Der Code wurde ab Version 20.3155.2 im standardmäßigen Stable-Kanal, ab 20.9373.0 im Latest-Kanal und ab 19.39161.8 im Staggered-Kanal sowie in allen nachfolgenden Versionen entfernt. Ähnlicher Code in den iOS- und Android-Apps ist laut Anthropic deaktiviert und wird mit kommenden Updates entfernt. [1]

### Wie lässt sich prüfen, ob Umber Finch auf einem Computer ausgeführt wurde?

Ein Eintrag namens umber-finch-3.json im Datenordner von Claude Desktop bedeutet laut dem Entwickler LayoutXML, dass der Server einen Bericht entgegengenommen hat. Das kostenlose Skript umber-finch-check des Entwicklers sucht nach diesem und weiteren Einträgen. Die Datei umber-finch.bin allein zeigt nicht an, dass die Prüfung lief, und das Fehlen jeglicher Spuren beweist nicht, dass sie nie ausgeführt wurde. [1][3]

### Was geschieht mit den Daten, die Umber Finch erfasst hat?

Anthropic gibt an, die Daten zu löschen, sofern keine gesetzlichen Aufbewahrungspflichten bestehen, und betont, dass Nutzer nichts unternehmen müssen. Zudem erklärt das Unternehmen, dass Rechner-IDs, Seriennummern und Schlüssel von Sicherheitschips vor dem Absenden des Berichts in unkenntliche Hashwerte umgewandelt wurden. [1]

## Zitierfähige Sätze

- Umber Finch war eine nicht offengelegte Geräteprüfung, die Anthropic vom 15. bis 27. Dezember 2026 in Claude Desktop durchführte. [1][2]
- Laut Anthropic erreichte der Umber-Finch-Test weniger als 10 % der Free-, Pro-, Max- und Ultra-Konten, die Claude Desktop nutzten. [1]
- Anthropic gibt an, dass der Umber-Finch-Test weder Chats noch Dokumente oder Tastatureingaben von Nutzern mitlas. [1]
- Der Umber-Finch-Test wurde laut Anthropic nicht bei Team-, Enterprise- oder API-Konten ausgeführt. [1]
- Die erste Stable-Version von Claude Desktop ohne den Umber-Finch-Code ist 20.3155.2. [1][2]
- Bei einem Offline-Durchlauf durch LiteLoaderCC stellte der Umber-Finch-Code 153 Abfragen an einen Windows-Computer und erstellte einen Bericht mit 136 Feldern. [2][4]
- Anthropic räumte ein, dass der Umber-Finch-Code umfangreicher war, als für den Test erforderlich gewesen wäre. [1][6]
- Anthropic gibt an, die von Umber Finch erfassten Daten zu löschen, soweit das Gesetz keine Aufbewahrung vorschreibt. [1]

## Zeitleiste

- 2026-12-15: Anthropic startet den Umber-Finch-Test in Claude Desktop. [1]
- 2026-12-25: LiteLoaderCC zeichnet nach einer Anmeldung den Datenverkehr zwischen Claude Desktop und dem Server von Anthropic auf. [2]
- 2026-12-27: Der Test endet, und der Anthropic-Ingenieur Addy Osmani bestätigt auf X, dass es sich um einen Test handelte. [1][4]
- 2026-12-28: Claude Desktop 20.3155.2 und 19.39161.8 erscheinen ohne den Umber-Finch-Code. [2][4]

## Quellen

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (geprüft 2026-12-29; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. veröffentlicht 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (geprüft 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (geprüft 2026-12-29; tier 3: official site)
4. Anthropic removes a hidden Claude check that scanned some computers. The Next Web. veröffentlicht 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (geprüft 2026-12-29; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. veröffentlicht 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (geprüft 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. veröffentlicht 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (geprüft 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. veröffentlicht 2026-12-10. https://www.anthropic.com/legal/privacy (geprüft 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (geprüft 2026-12-29; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Umber Finch." Version 522cd4fc, 2026-12-29. https://mimirwiki.com/de/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/de/wiki/umber-finch](https://mimirwiki.com/de/wiki/umber-finch)
