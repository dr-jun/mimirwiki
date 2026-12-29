---
title: "Aurora Silicon"
subtitle: "Linux-Beta für M1- bis M6-Macs und das MacBook Neo"
canonical_url: https://mimirwiki.com/de/wiki/aurora-silicon
language: de
page_class: entity
revision_sha256: c9d90b6f87573688081687c34639c8656d04261cb91464fe80e8d14a2ca50de9
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/de/wiki/aurora-silicon.md
  txt: https://mimirwiki.com/de/wiki/aurora-silicon.txt
  json: https://mimirwiki.com/de/wiki/aurora-silicon.json
  jsonld: https://mimirwiki.com/de/wiki/aurora-silicon.jsonld
translations:
  en: https://mimirwiki.com/wiki/aurora-silicon
  ko: https://mimirwiki.com/ko/wiki/aurora-silicon
  ja: https://mimirwiki.com/ja/wiki/aurora-silicon
  zh: https://mimirwiki.com/zh/wiki/aurora-silicon
  es: https://mimirwiki.com/es/wiki/aurora-silicon
  fr: https://mimirwiki.com/fr/wiki/aurora-silicon
  pt: https://mimirwiki.com/pt/wiki/aurora-silicon
  ru: https://mimirwiki.com/ru/wiki/aurora-silicon
  it: https://mimirwiki.com/it/wiki/aurora-silicon
  hi: https://mimirwiki.com/hi/wiki/aurora-silicon
  ar: https://mimirwiki.com/ar/wiki/aurora-silicon
---

> Canonical page: [https://mimirwiki.com/de/wiki/aurora-silicon](https://mimirwiki.com/de/wiki/aurora-silicon)

# Aurora Silicon

> Aurora Silicon ist eine am 22. Dezember 2026 veröffentlichte Open-Source-Beta, die Linux neben macOS auf den meisten M1- bis M6-Macs sowie dem MacBook Neo installiert. Sie erfordert mindestens macOS 27.2, lässt macOS intakt und ermöglicht die Systemauswahl beim Start. Da die unterstützten Funktionen je nach Mac-Modell variieren, sollten Nutzer vorab die Hardware-Validierungsübersicht des Projekts prüfen.

Aurora Silicon ist ein Open-Source-Programm, das Linux neben macOS auf Macs mit den Apple-Chips M1 bis M6 sowie auf dem MacBook Neo installiert. Linux ist ein Betriebssystem, das einen Computer steuert, ähnlich wie Windows oder macOS. Es wurde am 22. Dezember 2026 als öffentliche Beta veröffentlicht und lässt macOS unverändert, sodass Nutzer auswählen können, welches System gestartet werden soll.

**Auch bekannt als:** Aurora Linux, 오로라 실리콘, 오로라 리눅스, Omarchy Mac

## Wichtige Fakten

- **Veröffentlichungsstatus:** Öffentliche Beta veröffentlicht am 22. Dezember 2026 (Stand 2026-12-29) [1]
- **Ziel-Hardware:** Die meisten M1- bis M6-Macs und das MacBook Neo (variiert je nach Modell) (Stand 2026-12-29) [1]
- **Mindestversion von macOS:** macOS 27.2 oder neuer (Stand 2026-12-29) [1]
- **Dual-Boot-Verhalten:** Lässt macOS intakt; Systemauswahl durch Gedrückthalten der Einschalttaste (Stand 2026-12-29) [9]
- **Linux-Auswahl:** 6 Distributionen: Omarchy (Hauptdistribution), Fedora, Arch ARM, Debian, NixOS, Ubuntu-basiert (Stand 2026-12-29) [9]
- **Unabhängiger Test:** Phoronix (28. Dez. 2026) bewertete die Linux-Geschwindigkeit auf dem M6 Mac mini als konkurrenzfähig zu macOS 27.3.1 (Stand 2026-12-29) [8]

## Grunddaten

- **Name:** Aurora Silicon [1]
- **Typ:** Open-Source-Linux-Installationsprogramm und -Plattform für Macs mit Apple Silicon [1]
- **Beta-Veröffentlichungsdatum:** 22. Dezember 2026 [1]
- **Ziel-Chips:** Macs mit Apple M1 bis M6 und MacBook Neo [1]
- **Erforderliches macOS:** macOS 27.2 oder neuer [1]
- **Hauptdistribution:** Omarchy (sowie Fedora, Arch Linux ARM, Debian, NixOS, Ubuntu-basiert) [9]
- **Dual-Boot:** Ja (macOS wird nicht gelöscht) [9]
- **Windows-Treiberprojekt:** Glass (in Entwicklung, noch nicht veröffentlicht) [5]
- **Hardware-Validierungsübersicht:** github.com/aurora-silicon/hardware-validation [3]
- **Offizielle Website:** aurorasilicon.org [1]

## Was Aurora Silicon ist

Aurora Silicon ist ein Open-Source-Projekt, das Linux neben macOS auf Macs mit Apple Silicon bringt.[1][2] Linux ist ein Computer-Betriebssystem wie Windows oder macOS.[1] Nach der Veröffentlichung als Beta am 22. Dezember 2026 reiht sich Aurora Silicon neben zwei weiteren Projekten ein, die Linux auf Macs mit Apple-Chips anbieten.[7][9][11]

| Projekt | Als unterstützt gelistete Chips | Status (Dezember 2026) |
| --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Offizielles Installationsprogramm verfügbar |
| Gravity Linux | M4, MacBook Neo | M4-Unterstützung am 13. Dezember 2026 angekündigt |
| Aurora Silicon | M1 bis M6, MacBook Neo | Beta am 22. Dezember 2026 veröffentlicht |

Jedes Projekt deckt ein anderes Spektrum an Apple-Hardware ab und verfolgt einen eigenen Entwicklungsansatz.[7][9][11]

## Welche Macs getestet wurden

Aurora Silicon richtet sich an die meisten M1- bis M6-Macs sowie das MacBook Neo und setzt macOS 27.2 oder neuer voraus.[1][2] Da die Hardware-Unterstützung zwischen den Modellen stark variiert, veröffentlicht das Projekt eine fortlaufend aktualisierte Validierungsübersicht (Hardware Validation Board), die Fachmedien Ende Dezember 2026 zusammenfassten.[3][9][10]

| Mac-Modell | Validierungsstatus |
| --- | --- |
| MacBook Neo | 31 Funktionen funktionsfähig, 3 eingeschränkt |
| M6 Mac mini | Installationsprogramm getestet |
| 13-Zoll M5 MacBook Air | Installationsprogramm getestet |
| 14-Zoll M6 MacBook Pro | Noch nicht getestet |
| M6 iMac | Ungetestet (experimentell) |

Nutzern wird empfohlen, ihr genaues Modell vor der Installation in der Hardware-Validierungsübersicht zu prüfen.[3][10]

## Wie die Installation funktioniert

Zur Installation von Aurora Silicon aktualisieren Nutzer auf macOS 27.2 oder neuer, erstellen eine Datensicherung ihres Macs und öffnen das von `aurorasilicon.org` heruntergeladene Installationsprogramm.[1][4][9][10] macOS bleibt installiert, und Nutzer wählen beim Einschalten des Computers durch Gedrückthalten der Einschalttaste zwischen macOS und Linux.[9] Bestehende Nutzer von Asahi Linux können mit einem einzigen Befehl ohne Neuinstallation wechseln.[1][10]

Das Installationsprogramm bietet sechs Linux-Distributionen an, die denselben Kernel nutzen.[1][9]

- Omarchy (Hauptoption)
- Fedora
- Arch Linux ARM
- Debian
- NixOS
- Ubuntu-basierte Edition

## Angekündigte Funktionen und unabhängige Tests

In seiner Beta-Ankündigung führte das Projekt mehrere unterstützte Funktionen auf, die je nach Mac-Modell variieren.[1][9][10]

- Eigene Grafiktreiber für Vulkan 1.4 und OpenGL 4.6
- Unterstützung für Steam und Windows-Spiele
- 120-Hz-Displays und HDR
- Touch ID, Thunderbolt und Hardware-Videodekodierung

Alle aufgeführten Funktionen stammen aus der eigenen Beta-Ankündigung des Projekts und hängen vom jeweiligen Mac-Modell ab.[1][10] Ein separates Treiberprojekt von Aurora Silicon namens `Glass` zielt darauf ab, Windows direkt auf Macs mit Apple Silicon zu starten, wurde jedoch noch nicht veröffentlicht.[5][9]

Unabhängige Medientests begannen kurz nach der Veröffentlichung.[8] Am 28. Dezember 2026 verglich Phoronix Aurora Silicon mit macOS 27.3.1 auf einem 12-Kern M6 Mac mini mit 16 GB Arbeitsspeicher.[8] Das Portal bezeichnete die Linux-Leistung als sehr konkurrenzfähig.[8] Unabhängig davon berichtete ein Projektentwickler von einer bis zu 2,8-mal längeren Akkulaufzeit im Leerlauf bei einem Einzelgerätetest auf einem gedimmten 16-Zoll M4 Max MacBook Pro.[6]

## Einschränkungen der Beta und Richtlinie zur KI-Entwicklung

Da es sich bei Aurora Silicon um eine Beta-Version handelt, weisen die Entwickler darauf hin, dass Programmfehler auftreten und eine kleine Anzahl von Macs Linux möglicherweise nicht starten kann.[1] gHacks verwies zudem auf den Rat, geöffnete Dateien vor dem Zuklappen eines Laptops zu speichern.[10]

Die Entwickler von Aurora Silicon geben an, intensiv KI-gestützte Programmierwerkzeuge einzusetzen, während Menschen die Ergebnisse steuern, überprüfen und testen.[10] Die Projektregeln untersagen das Einreichen von Fehlerberichten oder Code-Beiträgen bei Asahi Linux, da die beiden Projekte unterschiedliche Richtlinien für KI-gestützten Code verfolgen.[10]

## Häufig gestellte Fragen

### Auf welchen Macs läuft Aurora Silicon?

Aurora Silicon richtet sich an die meisten Macs mit Apple M1 bis M6 sowie das MacBook Neo unter macOS 27.2 oder neuer. Da die Funktionsunterstützung je nach Gerät variiert, sollten Nutzer die Hardware-Validierungsübersicht des Projekts für ihr Modell prüfen. [1][2][3]

### Worin unterscheidet sich Aurora Silicon von Asahi Linux?

Asahi Linux bietet ein offizielles Installationsprogramm für M1-, M2- und M3-Macs, während Aurora Silicon eine Beta-Version für M1- bis M6-Macs und das MacBook Neo bereitstellt. Zudem verfolgen die beiden Projekte unterschiedliche Richtlinien im Umgang mit KI-gestütztem Code. [7][9][10]

### Wie installiere ich Aurora Silicon?

Aktualisieren Sie macOS auf Version 27.2 oder neuer, sichern Sie Ihre Dateien und führen Sie das Installationsprogramm von aurorasilicon.org aus. Bestehende Nutzer von Asahi Linux können mit einem einzigen Befehl ohne Neuinstallation wechseln. [1][4][9][10]

### Löscht Aurora Silicon macOS?

Nein. Aurora Silicon installiert Linux neben macOS in einer Dual-Boot-Konfiguration. Beim Start halten Sie die Einschalttaste gedrückt, um auszuwählen, welches Betriebssystem geladen werden soll. [1][9]

### Kann Aurora Silicon Windows-Spiele oder Windows selbst ausführen?

Laut dem Projekt können Steam und Windows-Spiele abhängig vom Mac-Modell unter Linux ausgeführt werden, indem für Rosetta entwickelte CPU-Funktionen genutzt werden. Das direkte Starten von Windows über den projektspezifischen Treiber Glass befindet sich noch in der Entwicklung und wurde noch nicht veröffentlicht. [1][5][9]

### Ist Aurora Silicon sicher als Hauptsystem nutzbar?

Aurora Silicon ist eine Beta-Version mit bekannten Risiken, darunter Programmfehler und seltene Fälle, in denen Linux auf einem Mac nicht startet. Das Projekt empfiehlt vorab eine Datensicherung, und gHacks rät dazu, Arbeitsstände vor dem Zuklappen eines Laptops zu speichern. [1][10]

## Zitierfähige Sätze

- Aurora Silicon startete am 22. Dezember 2026 als öffentliche Beta für die meisten Macs mit Apple M1 bis M6 sowie das MacBook Neo ab macOS 27.2. [1][2]
- Aurora Silicon installiert Linux neben macOS, ohne macOS zu löschen, und Nutzer halten beim Start die Einschalttaste gedrückt, um ein Betriebssystem auszuwählen. [1][9]
- Das Installationsprogramm bietet sechs Distributionen an: Omarchy, Fedora, Arch Linux ARM, Debian, NixOS sowie eine Ubuntu-basierte Edition, und ermöglicht Nutzern von Asahi Linux den Wechsel mit einem Befehl. [1][9][10]
- Laut der in Medienberichten zusammengefassten Validierungsübersicht des Projekts verfügt das MacBook Neo über 31 funktionsfähige und 3 eingeschränkte Funktionen, während das 14-Zoll M6 MacBook Pro und der M6 iMac noch ungetestet sind. [3][9][10]
- Am 28. Dezember 2026 testete Phoronix Aurora Silicon auf einem 12-Kern M6 Mac mini mit 16 GB RAM im Vergleich zu macOS 27.3.1 und bezeichnete die Linux-Leistung als sehr konkurrenzfähig. [8]
- Ein Projektentwickler maß auf einem einzelnen gedimmten 16-Zoll M4 Max MacBook Pro eine bis zu 2,8-mal längere Akkulaufzeit im Leerlauf. [6]
- Der Glass-Treiber von Aurora Silicon zum direkten Starten von Windows auf Macs mit Apple Silicon befindet sich noch in der Entwicklung, und die Projektregeln verbieten das Senden von Fehlermeldungen oder Code an Asahi Linux aufgrund unterschiedlicher KI-Richtlinien. [5][9][10]

## Zeitleiste

- 2026-12-13: Das separate Projekt Gravity Linux kündigt Unterstützung für M4-Macs und das MacBook Neo an. [11]
- 2026-12-22: Aurora Silicon veröffentlicht seine öffentliche Beta für M1- bis M6-Macs und das MacBook Neo. [1][2][7]
- 2026-12-28: Phoronix veröffentlicht einen unabhängigen Test auf einem M6 Mac mini, der Aurora Silicon mit macOS 27.3.1 vergleicht. [8]

## Quellen

1. The Aurora Beta is here. Aurora Silicon. veröffentlicht 2026-12-22. https://aurorasilicon.org/blog/aurora-beta/ (geprüft 2026-12-29; tier 3: official site)
2. Hello World, Hello Neo ft. Linux. Aurora Silicon. veröffentlicht 2026-12-22. https://aurorasilicon.org/blog/hello-neo/ (geprüft 2026-12-29; tier 3: official site)
3. aurora-silicon/hardware-validation. Aurora Silicon. https://github.com/aurora-silicon/hardware-validation (geprüft 2026-12-29; tier 3: official site)
4. aurora-silicon/aurora-installer. Aurora Silicon. https://github.com/aurora-silicon/aurora-installer (geprüft 2026-12-29; tier 3: official site)
5. aurora-silicon/Glass. Aurora Silicon. https://github.com/aurora-silicon/Glass (geprüft 2026-12-29; tier 3: official site)
6. M4 Max on Linux: up to 2.8x the battery life. Aurora Silicon contributor (aurora-feed). veröffentlicht 2026-12. https://axxzywastaken.github.io/aurora-feed/ (geprüft 2026-12-29; tier 3: official site)
7. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. veröffentlicht 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (geprüft 2026-12-29; tier 2: academic or news)
8. Linux Performance Very Competitive To macOS On Apple M6 With Aurora Silicon. Phoronix. veröffentlicht 2026-12-28. https://www.phoronix.com/review/apple-m6-macos-linux (geprüft 2026-12-29; tier 2: academic or news)
9. New open-source beta brings Linux to M6 Macs and the MacBook Neo, with Steam gaming in tow. Notebookcheck. veröffentlicht 2026-12-23. https://www.notebookcheck.net/New-open-source-beta-brings-Linux-to-M6-Macs-and-the-MacBook-Neo-with-Steam-gaming-in-tow.1486892.0.html (geprüft 2026-12-29; tier 2: academic or news)
10. Aurora Silicon Beta Puts Linux on Apple's M1 to M6 Macs and the MacBook Neo. gHacks. veröffentlicht 2026-12-24. https://www.ghacks.net/2026/12/24/aurora-silicon-linux-apple-silicon-macs-beta/ (geprüft 2026-12-29; tier 2: academic or news)
11. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. veröffentlicht 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (geprüft 2026-12-29; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Aurora Silicon." Version c9d90b6f, 2026-12-29. https://mimirwiki.com/de/wiki/aurora-silicon
---

Canonical page: [https://mimirwiki.com/de/wiki/aurora-silicon](https://mimirwiki.com/de/wiki/aurora-silicon)
