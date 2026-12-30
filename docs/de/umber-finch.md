---
title: "Umber Finch"
subtitle: "Geräteprüfung, die Anthropic 2026 aus Claude Desktop entfernt hat"
canonical_url: https://mimirwiki.com/de/wiki/umber-finch
language: de
page_class: entity
revision_sha256: f488e9f983ae9b4b03fe5182811755e8aa1e4e1e04e2b5678ed1af1743ff6a3a
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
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

> Umber Finch war eine nicht offengelegte Geräteprüfung in Claude Desktop, der Computer-App von Anthropic. Anthropic testete sie vom 15. bis 27. Dezember 2026 bei weniger als 10 % der Free-, Pro-, Max- und Ultra-Konten, die die App nutzten. Laut Anthropic las die Prüfung keine Chats, Dokumente oder Eingaben mit. Version 20.3155.2 des standardmäßigen Stable-Kanals enthält den Code nicht mehr. Der Test sollte massenhaft erstellte oder weiterverkaufte Konten aufspüren. Erfasst wurden gehashte Gerätekennungen, Hardwaredetails sowie Sicherheits-, Netzwerk- und Regionseinstellungen; laut Anthropic werden diese Daten gelöscht. Zudem enthielten die iOS- und Android-Apps laut Anthropic Code für einen ähnlichen Test, der nun deaktiviert ist.

Umber Finch war eine nicht offengelegte Geräteprüfung in Claude Desktop, der Computer-Anwendung für den KI-Assistenten Claude von Anthropic. Sie las technische Details über einen Computer aus, um massenhaft erstellte oder weiterverkaufte Konten zu erkennen. Anthropic testete die Funktion vom 15. bis 27. Dezember 2026 bei einigen privaten Konten. Nachdem externe Entwickler sie Ende Dezember entdeckt hatten, schaltete Anthropic sie ab und entfernte den Code.

**Auch bekannt als:** Claude-Desktop-Geräteprüfung, Claude-Betrugspräventionstest, umber-finch.bin

## Wichtige Fakten

- **Testzeitraum:** 15. bis 27. Dezember 2026 (Anthropic) (Stand 2026-12-29) [1]
- **Einbezogene Konten:** Weniger als 10 % der Free-, Pro-, Max- und Ultra-Konten in Claude Desktop (Anthropic) (Stand 2026-12-29) [1]
- **Ausgeschlossene Tarife:** Team, Enterprise, API sowie Claude Code im Terminal (Anthropic) (Stand 2026-12-29) [1]
- **Erste Versionen ohne den Code:** Stable 20.3155.2, Latest 20.9373.0, Staggered 19.39161.8 (Stand 2026-12-29) [1]
- **Erfasste Daten:** Gehashte Gerätekennungen, Hardware-, Sicherheits-, Netzwerk- und Regionseinstellungen (Anthropic) (Stand 2026-12-29) [1]
- **Umgang mit Daten:** Laut Anthropic werden die erfassten Daten gelöscht, sofern keine gesetzliche Aufbewahrungspflicht besteht (Stand 2026-12-29) [1]

## Grunddaten

- **Name:** Umber Finch (umber-finch.bin) [2]
- **Entwickler:** Anthropic [1]
- **Host-Anwendung:** Claude Desktop (ähnlicher Testcode auch unter iOS und Android deaktiviert) [1]
- **Angegebener Zweck:** Erkennung massenhaft erstellter Fake-Konten und unbefugten Weiterverkaufs (Anthropic) [1]
- **Testfenster:** 15. bis 27. Dezember 2026 [1]
- **Umfang:** Weniger als 10 % der Free-, Pro-, Max- und Ultra-Konten in Claude Desktop [1]
- **Erste Versionen ohne den Code:** 20.3155.2 (Stable), 20.9373.0 (Latest), 19.39161.8 (Staggered) [1]
- **Betroffene Versionen:** 19.28495.x, 19.39161.0-7, 19.56994.x, 20.3155.0-1 (LayoutXML) [3]
- **Status (30. Dez. 2026):** Für alle Nutzer deaktiviert; aus aktualisierten Desktop-Versionen entfernt (Stand 2026-12-30) [1]

## Was Umber Finch war und wie es ausgeführt wurde

Umber Finch war ein Bestandteil der Anwendung Claude Desktop, der den Computer untersuchte, auf dem er ausgeführt wurde. Er wurde innerhalb der App als verschlüsselte Datei namens `umber-finch.bin` ausgeliefert.[2] Die Datei blieb gesperrt, bis sich ein Nutzer anmeldete und der Server von Anthropic einen Schlüssel sowie eine Liste von Prüfungen übermittelte.[2] BleepingComputer beschrieb das Modul als undokumentierte Komponente, die von den Servern von Anthropic aus der Ferne gesteuert werden konnte.[5]

Laut Anthropic war ein Anstieg bei gefälschten Konten zu verzeichnen, die massenhaft erstellt und an gesperrte Nutzer oder Personen in nicht unterstützten Regionen weiterverkauft wurden.[1] Der Test sollte dabei helfen, solche Konten zu identifizieren. Er lief vom 15. bis 27. Dezember 2026 bei weniger als 10 % der Free-, Pro-, Max- und Ultra-Konten, die Claude Desktop verwendeten.[1]

Nach Angaben von Anthropic wurde der Test weder bei Team-, Enterprise- oder API-Konten noch in Claude Code im Terminal ausgeführt.[1] Ein privates Konto, das auf einem Arbeitscomputer genutzt wurde, konnte jedoch einbezogen werden.[1]

## Was Umber Finch erfasste und was der Code auslesen konnte

Anthropic gibt an, dass der Test weder Chats noch Dokumente oder sonstige Eingaben der Nutzer auslas.[1] Die mittlere Spalte zeigt, welche Daten Anthropic nach eigenen Angaben erfasst hat.[1] Die rechte Spalte zeigt, welche Informationen der Code abfragen konnte, als das externe Projekt LiteLoaderCC ihn auf einem Windows-Computer ausführte.[2]

| Kategorie | Im Test erfasst (laut Anthropic) | Was der Code abfragen konnte (laut LiteLoaderCC) |
| --- | --- | --- |
| Gerätekennungen | Maschinen-ID, Hardware-Seriennummer, öffentlicher TPM-Schlüssel (vor dem Senden gehasht) | Windows-Maschinen-ID, Produkt-ID, öffentlicher TPM-Schlüssel |
| Hardware | Prozessor, Arbeitsspeicher, Grafikkarte, Laufwerksmodell | Zusätzlich Mainboard, BIOS, Monitor, Audiogeräte |
| Sicherheitseinstellungen | Betriebssystemversion, Laufwerksverschlüsselung, Antiviren-Status | Zusätzlich Secure Boot und Aktivierungsstatus |
| Netzwerk | Verbindungstyp, VPN- oder Proxy-Nutzung | Zusätzlich offene Ports, Netzwerkadressen, Änderungen an der Hosts-Datei |
| Region | Zeitzone, Sprache, Land | Zeitzone und Sprache |
| Geräteverwaltung | Fernzugriff, Verwaltung durch Bildungseinrichtung oder Unternehmen | Fernzugriff, Domänenbeitritt, Administratorrechte |
| Werkzeuge | Vorhandensein bestimmter Programme, etwa zur Verschleierung eines Geräts | Debugger, virtuelle Maschinen, Code-Injection-Werkzeuge |
| Nutzeraktivität | Nicht aufgeführt | Benutzername sowie die Anzahl der Tasten- und Mausereignisse innerhalb von fünf Sekunden (nicht welche Tasten) |

Bei diesem Offline-Durchlauf stellte der Code 153 Abfragen an den Computer und erstellte einen Bericht mit 136 Feldern.[2] LiteLoaderCC betont, dass diese Zahlen zeigen, was der Code theoretisch abfragen konnte, und nicht, was die App tatsächlich von echten Nutzern übermittelte.[2] Bei der einzigen realen Anmeldung, die das Projekt aufzeichnete, forderte der Server von Anthropic 26 Prüfungen an.[2]

Anthropic räumte ein, dass der Code umfassender angelegt war, als es der Test erforderte, und auf Daten hätte zugreifen können, die letztlich nicht erfasst wurden.[1][6]

Der Sicherheitsforscher Patrick Wardle untersuchte die macOS-Version separat und stellte fest, dass das Mac-Modul 37 Datenpunkte sammelte.[9] Zu diesen Feldern gehörten die macOS-Version, der Prozessor, der Arbeitsspeicher, die Systemsprache, die Zeitzone und die Systemlaufzeit.[9]

## Versionen ohne Umber Finch und Löschung der Daten

Laut Anthropic wurde der Test für alle Nutzer deaktiviert und der Code aus neueren Versionen von Claude Desktop entfernt.[1] Die Tabelle zeigt die jeweils erste Version ohne den Code in den einzelnen Veröffentlichungskanälen.[1] LiteLoaderCC überprüfte am 28. Dezember die Version `20.3155.2` für Mac und Windows und fand keine Spuren des Moduls mehr.[2]

| Veröffentlichungskanal | Erste Version ohne den Code |
| --- | --- |
| Stable (Standard) | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

Claude Desktop aktualisiert sich selbstständig, außer unter Linux und auf Computern, bei denen eine Organisation die Updates verwaltet.[1] Nutzer können unter Windows auch über `Help > Check for Updates` oder auf einem Mac über `Claude > Check for Updates` manuell nach einer neuen Version suchen.[8]

Die iOS- und Android-Apps enthielten ebenfalls Code für einen ähnlichen Test. Anthropic erklärt, dass dieser Code abgeschaltet ist und mit kommenden Updates entfernt wird.[1] Die im Rahmen des Tests erhobenen Daten werden gelöscht, sofern keine gesetzliche Verpflichtung zur Aufbewahrung besteht.[1]

## Prüfung, ob Umber Finch auf einem Computer ausgeführt wurde

Claude Desktop speicherte bei jedem Schritt der Prüfung kleine Einträge auf dem Computer. Die folgende Tabelle erläutert diese anhand der Code-Analyse eines Entwicklers.[3]

| Datei oder Eintrag | Wann sie erscheint | Bedeutung |
| --- | --- | --- |
| `umber-finch.bin` | Teil der installierten App | Das Modul war vorhanden. Dies belegt nicht, dass die Prüfung lief |
| `umber-finch.json` | Kurz vor der ersten Anfrage an den Server | Die App versuchte, die Prüfung zu starten |
| `umber-finch-2.json` | Auf einem Mac, nachdem der Server den Schlüssel gesendet hat | Die Prüfung wurde eingeschaltet |
| `umber-finch-3.json` | Nachdem der Server einen Bericht angenommen hat | Ein Bericht wurde gesendet |

Der Entwickler, der unter dem Namen LayoutXML auftritt, veröffentlichte ein kostenloses Python-Skript namens `umber-finch-check`, das nach diesen Dateien und nach Protokolleinträgen sucht.[3] Die Dateien befinden sich im Datenordner von Claude Desktop:[3]

- macOS: `~/Library/Application Support/Claude`
- Windows: `%LOCALAPPDATA%\Claude-Data` oder `%APPDATA%\Claude`
- Linux: `~/.config/Claude`

Die betroffenen Versionen sind 19.28495.x, 19.39161.0 bis 19.39161.7, 19.56994.x sowie 20.3155.0 bis 20.3155.1.[3] Wenn keine Spuren gefunden werden, beweist dies laut dem Entwickler nicht, dass die Prüfung nie ausgeführt wurde.[3] Anthropic weist darauf hin, dass das bloße Vorhandensein einer Datei mit diesem Namen nicht bedeutet, dass Daten erfasst wurden.[1]

## Entdeckung von Umber Finch und Reaktionen

Umber Finch wurde am 27. Dezember 2026 öffentlich bekannt, nachdem ein chinesischer Entwickler unter dem Namen WildVariable eine Analyse auf X veröffentlicht hatte.[9][11] LiteLoaderCC, ein inoffizielles Projekt, das ein Plugin-Werkzeug für Claude Desktop entwickelt, publizierte Ende Dezember 2026 einen ausführlichen Bericht über Umber Finch.[2][4] Am 27. Dezember bestätigte der Anthropic-Ingenieur Addy Osmani auf X, dass es sich um einen Test bei einigen Konten handelte, um Kontenfarmen und Wiederverkäufer aufzuspüren.[11] Später veröffentlichte Osmani eine Entschuldigung.[4][11] Er schrieb: „Angesichts des gefundenen Codes und unserer mangelnden Kommunikation haben die Menschen jedes Recht, verärgert zu sein“.[11]

Die Reaktionen von Sicherheitsexperten und Nutzern fielen geteilt aus. Einige Fachleute und Anwender bezeichneten die Prüfung als Spyware, und manche äußerten Bedenken, dass sie gegen Datenschutzgesetze der Europäischen Union verstoßen haben könnte.[4][9] George Kurtz, Geschäftsführer von CrowdStrike, schrieb auf X: „Vertrauen. Tropfenweise verdient. Eimerweise verloren“.[4][10] The Next Web berichtete unter Berufung auf Axios, dass einige Entwickler und Sicherheitsverantwortliche ihre Claude-Abonnements kündigten.[4]

Patrick Wardle erklärte, dass er Umber Finch auf Grundlage dessen, was er unter macOS überprüfen konnte, nicht als Spyware im klassischen Sinne einstufen würde.[9] Zudem klinge die Erklärung von Anthropic bezüglich der Kontenfarmen plausibel.[9] LiteLoaderCC schrieb, der eigene Bericht sei „keine Panikmache“.[4] Anthropic kündigte an, nach Wegen zu suchen, um Nutzer künftig transparenter über ähnliche Tests zu informieren.[1]

Bereits im Juli 2026 hatte Anthropic laut einem Bericht von The Next Web versteckten Code aus Claude Code entfernt, der nach Hinweisen darauf suchte, ob sich ein Nutzer in China befand.[4] In der Datenschutzerklärung von Anthropic heißt es, dass Geräte Angaben wie Gerätetyp, Betriebssystem und Kennungen übermitteln.[7] Antivirensoftware, Tastaturen oder Mäuse werden dort nicht erwähnt.[7]

## Häufig gestellte Fragen

### Was ist Umber Finch in Claude Desktop?

Umber Finch war eine nicht offengelegte Geräteprüfung innerhalb von Claude Desktop, der Computer-App von Anthropic. Anthropic testete sie vom 15. bis 27. Dezember 2026, um massenhaft erstellte oder weiterverkaufte Konten aufzuspüren. Anschließend schaltete das Unternehmen die Prüfung ab und entfernte den Code. [1][2]

### Hat Umber Finch Claude-Chats oder eingegebenen Text mitgelesen?

Anthropic verneint dies: Der Test las weder Chats noch Dokumente oder Eingaben der Nutzer aus. Das externe Projekt LiteLoaderCC stellte fest, dass der Code fünf Sekunden lang Tasten- und Mausereignisse zählen konnte, jedoch nicht aufzeichnete, welche Tasten gedrückt wurden. [1][2]

### Welche Claude-Konten waren in den Umber-Finch-Test einbezogen?

Laut Anthropic lief der Test vom 15. bis 27. Dezember 2026 bei weniger als 10 % der Free-, Pro-, Max- und Ultra-Konten, die Claude Desktop nutzten. Team-, Enterprise- und API-Konten sowie Claude Code im Terminal waren nicht betroffen. Ein privates Konto auf einem Arbeitscomputer konnte jedoch einbezogen sein. Der Code war sowohl in der macOS- als auch in der Windows-Desktop-App enthalten. [1][9]

### Welche Version von Claude Desktop enthält Umber Finch nicht mehr?

Der Code wurde ab Version 20.3155.2 im standardmäßigen Stable-Kanal, ab 20.9373.0 im Latest-Kanal und ab 19.39161.8 im Staggered-Kanal sowie in allen nachfolgenden Versionen entfernt. Ähnlicher Code in den iOS- und Android-Apps ist laut Anthropic abgeschaltet und wird mit kommenden Updates entfernt. [1]

### Wie lässt sich überprüfen, ob Umber Finch auf einem Computer ausgeführt wurde?

Eine Datei namens umber-finch-3.json im Datenordner von Claude Desktop bedeutet laut dem Entwickler LayoutXML, dass der Server einen Bericht angenommen hat. Das kostenlose Skript umber-finch-check des Entwicklers sucht nach dieser und weiteren Dateien. Die Datei umber-finch.bin allein belegt nicht, dass die Prüfung ausgeführt wurde, und das Fehlen jeglicher Spuren beweist nicht, dass sie nie lief. [1][3]

### Was geschieht mit den Daten, die Umber Finch gesammelt hat?

Anthropic gibt an, die Daten zu löschen, soweit keine gesetzliche Aufbewahrungspflicht besteht, und erklärt, dass Nutzer nichts unternehmen müssen. Zudem seien Maschinen-IDs, Seriennummern und Schlüssel von Sicherheitschips in unkenntliche Hashwerte umgewandelt worden, bevor der Bericht gesendet wurde. [1]

## Zitierfähige Sätze

- Umber Finch war eine nicht offengelegte Geräteprüfung, die Anthropic vom 15. bis 27. Dezember 2026 in Claude Desktop ausführte. [1][2]
- Laut Anthropic erreichte der Umber-Finch-Test weniger als 10 % der Free-, Pro-, Max- und Ultra-Konten, die Claude Desktop nutzten. [1]
- Laut Anthropic las der Umber-Finch-Test weder Chats noch Dokumente oder Eingaben der Nutzer aus. [1]
- Die erste Stable-Version von Claude Desktop ohne den Umber-Finch-Code ist 20.3155.2. [1][2]
- Bei einem Offline-Durchlauf durch LiteLoaderCC stellte der Umber-Finch-Code 153 Abfragen an einen Windows-Computer und erstellte einen Bericht mit 136 Feldern. [2][4]
- Der Sicherheitsforscher Patrick Wardle stellte fest, dass die macOS-Version von Umber Finch 37 Datenpunkte erfasste. [9]
- Anthropic räumte ein, dass der Umber-Finch-Code umfassender war, als es der Test erforderte. [1][6]
- Anthropic gibt an, die durch Umber Finch erhobenen Daten zu löschen, sofern keine gesetzliche Verpflichtung zur Aufbewahrung besteht. [1]

## Zeitleiste

- 2026-12-15: Anthropic startet den Umber-Finch-Test in Claude Desktop. [1]
- 2026-12-25: LiteLoaderCC zeichnet den Datenverkehr zwischen Claude Desktop und dem Server von Anthropic nach einer Anmeldung auf. [2]
- 2026-12-27: Der Test endet, und der Anthropic-Ingenieur Addy Osmani bestätigt auf X, dass es sich um einen Test handelte. [1][11]
- 2026-12-28: Claude Desktop 20.3155.2 und 19.39161.8 erscheinen ohne den Umber-Finch-Code. [2][4]
- 2026-12-29: Anthropic listet auf, welche Daten der Test erfasst hat, und teilt mit, dass die iOS- und Android-Apps Code für einen ähnlichen Test enthielten. [1][9]

## Quellen

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (geprüft 2026-12-30; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. veröffentlicht 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (geprüft 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (geprüft 2026-12-29; tier 3: official site)
4. Anthropic's Osmani apologises for hidden check on Claude users' devices. The Next Web. veröffentlicht 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (geprüft 2026-12-30; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. veröffentlicht 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (geprüft 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. veröffentlicht 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (geprüft 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. veröffentlicht 2026-12-10. https://www.anthropic.com/legal/privacy (geprüft 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (geprüft 2026-12-29; tier 3: official site)
9. Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code. The Hacker News. veröffentlicht 2026-12-29. https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html (geprüft 2026-12-30; tier 2: academic or news)
10. Anthropic ends Claude Desktop fraud test after privacy backlash. CNBC. veröffentlicht 2026-12-29. https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html (geprüft 2026-12-30; tier 2: academic or news)
11. Anthropic Removes Device Fingerprinting Code From Claude Apps Following Public Backlash. Engadget. veröffentlicht 2026-12-29. https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/ (geprüft 2026-12-30; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Umber Finch." Version f488e9f9, 2026-12-30. https://mimirwiki.com/de/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/de/wiki/umber-finch](https://mimirwiki.com/de/wiki/umber-finch)
