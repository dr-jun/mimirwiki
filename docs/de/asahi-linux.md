---
title: "Asahi Linux"
subtitle: "Linux für Macs mit Apples M1-, M2- und M3-Chips"
canonical_url: https://mimirwiki.com/de/wiki/asahi-linux
language: de
page_class: entity
revision_sha256: fe581ce0805752899a20ad63c3f9fe85e045b55a3e4d0c7304aef553eb8c149b
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 16
alternates:
  md: https://mimirwiki.com/de/wiki/asahi-linux.md
  txt: https://mimirwiki.com/de/wiki/asahi-linux.txt
  json: https://mimirwiki.com/de/wiki/asahi-linux.json
  jsonld: https://mimirwiki.com/de/wiki/asahi-linux.jsonld
translations:
  en: https://mimirwiki.com/wiki/asahi-linux
  ko: https://mimirwiki.com/ko/wiki/asahi-linux
  ja: https://mimirwiki.com/ja/wiki/asahi-linux
  zh: https://mimirwiki.com/zh/wiki/asahi-linux
  es: https://mimirwiki.com/es/wiki/asahi-linux
  fr: https://mimirwiki.com/fr/wiki/asahi-linux
  pt: https://mimirwiki.com/pt/wiki/asahi-linux
  ru: https://mimirwiki.com/ru/wiki/asahi-linux
  it: https://mimirwiki.com/it/wiki/asahi-linux
  hi: https://mimirwiki.com/hi/wiki/asahi-linux
  ar: https://mimirwiki.com/ar/wiki/asahi-linux
---

> Canonical page: [https://mimirwiki.com/de/wiki/asahi-linux](https://mimirwiki.com/de/wiki/asahi-linux)

# Asahi Linux

> Asahi Linux lässt sich auf Macs mit M1-, M2- und M3-Chips installieren, nicht jedoch auf M4-, M5- oder M6-Macs. Für diese neueren Macs gibt es zwei andere Projekte: Gravity Linux (M4) und die Beta-Version von Aurora Silicon (M1 bis M6). Die empfohlene Version ist Fedora Asahi Remix auf Basis von Fedora Linux 45. Die Installation beginnt mit einem Befehl im macOS-Terminal, wobei macOS neben Linux auf dem Mac erhalten bleibt. Da Apple das Starten anderer Betriebssysteme auf diesen Macs erlaubt, ist kein Jailbreak erforderlich. Mit Stand vom 28. Dezember 2026 funktionieren Monitore über USB-C, Thunderbolt-Geräte und Touch ID nicht, und die 3D-Grafik auf M3-Macs ist noch nicht fertiggestellt.

Asahi Linux ist ein ehrenamtliches Projekt, das das Betriebssystem Linux auf Macs mit Apples eigenen Chips lauffähig macht. Die installationsfertige Version heißt Fedora Asahi Remix und entsteht gemeinsam mit dem Fedora Project.

**Auch bekannt als:** Asahi, Fedora Asahi Remix, 아사히 리눅스, Linux auf Apple Silicon

## Wichtige Fakten

- **Funktioniert auf:** Macs mit M1-, M2- und M3-Chips (außer Mac Studio mit M3 Ultra) (Stand 2026-12-28) [5]
- **Keine Installation auf:** Macs mit A18 Pro (MacBook Neo), M4-, M5- und M6-Chips (Stand 2026-12-28) [6]
- **Empfohlene Version:** Fedora Asahi Remix, basierend auf Fedora Linux 45 (Stand 2026-12-28) [2]
- **macOS nach der Installation:** Bleibt auf dem Mac; Nutzer wählen beim Start das gewünschte System (Stand 2026-12-28) [16]
- **Freier Speicherplatz:** Das Installationsprogramm lässt 38 GB für macOS-Updates frei; es werden daher mehr als 38 GB benötigt (Stand 2026-12-28) [16]
- **M3-Unterstützung:** Seit dem 6. September 2026; 3D-Grafik noch nicht fertiggestellt (Stand 2026-12-28) [9]

## Grunddaten

- **Typ:** Ehrenamtliches Projekt; freie und quelloffene Software [1]
- **Gründer:** Hector Martin (marcan) [1]
- **Unterstützte Chips:** M1, M2, M3 (außer M3 Ultra) (Stand 2026-12-28) [5]
- **Empfohlene Version:** Fedora Asahi Remix (Fedora Linux 45) (Stand 2026-12-28) [2]
- **Desktop-Umgebungen:** KDE Plasma 6.8 (Standard), GNOME 51 (Stand 2026-12-28) [2]
- **Grafikstandards:** OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0, Vulkan 1.4 (Stand 2026-12-28) [2]
- **Neuester Fortschrittsbericht:** 27. Dezember 2026 (Linux 7.4) [10]
- **Mit generativer KI erstellter Code:** Nicht akzeptiert [11]
- **Website:** https://asahilinux.org/ [1]

## Was Asahi Linux ist

Asahi Linux bringt das Betriebssystem Linux auf Macs mit Apples eigenen Chips. **Hector Martin** gründete das Projekt, dessen erste Zielgeräte der Mac mini, das MacBook Air und das MacBook Pro aus dem Jahr 2020 mit dem M1-Chip waren. Ziel ist ein alltagstaugliches Linux. Asahi bedeutet auf Japanisch aufgehende Sonne. Es ist zugleich der japanische Name der Apfelsorte McIntosh, nach der der Mac benannt wurde.[1]

Apple veröffentlicht keine Dokumentation über die Funktionsweise dieser Chips. Die Entwickler untersuchen daher die Hardware selbst und schreiben anschließend Treiber, also die Programme, die die einzelnen Bauteile des Computers ansteuern. Ihren Code reichen sie beim Linux-Hauptprojekt ein, damit auch andere Linux-Versionen ihn nutzen können.[1]

Apple gestattet es Besitzern, auf diesen Macs andere Betriebssysteme zu starten, sodass kein Jailbreak nötig ist. Nach Angaben des Projekts dürfen seine Programme legal weitergegeben und genutzt werden, solange kein Code aus macOS übernommen wird.[1] Beiträge, die mit generativer KI erstellt wurden, lehnt das Projekt ab. Als Gründe nennt es rechtliche Risiken sowie seine Grundsätze für freie Software.[11]

## Auf welchen Macs Asahi Linux läuft

Mit Stand vom 28. Dezember 2026 kann Asahi Linux auf Macs mit M1-, M2- und M3-Chips installiert werden. Die Ausnahme bildet der Mac Studio mit dem Chip M3 Ultra. Auf Macs mit A18 Pro, M4-, M5- oder M6-Chips ist eine Installation nicht möglich.[3][4][5][6][7][8]

| Chip-Generation | Installationsprogramm | GPU-Beschleunigung | Ruhezustand | Quelle |
| --- | --- | --- | --- | --- |
| M1 (M1, Pro, Max, Ultra) | Alle Modelle unterstützt | Unterstützt | Unterstützt | [3] |
| M2 (M2, Pro, Max, Ultra) | Unterstützt außer Mac Pro (in Arbeit) | Unterstützt | Unterstützt | [4] |
| M3 (M3, Pro, Max) | iMac, MacBook Air, MacBook Pro unterstützt | M3 in Arbeit; Pro und Max noch nicht | Unterstützt | [5] |
| M3 Ultra (Mac Studio) | Nicht unterstützt | Noch nicht | Unterstützt | [5] |
| A18 Pro (MacBook Neo) | Nicht unterstützt | Noch nicht | Noch nicht | [6] |
| M4 (M4, Pro, Max) | Nicht unterstützt | Noch nicht | Noch nicht | [6] |
| M5 (M5, Pro, Max, Ultra) | Nicht unterstützt | Noch nicht | Noch nicht | [7] |
| M6 | Nicht unterstützt | Noch nicht | Noch nicht | [8] |

In der Tabelle bedeutet **Unterstützt**, dass die Funktion im projekteigenen Linux-Kernel oder im Standard-Kernel arbeitet. Der Kernel ist das Kernprogramm eines Betriebssystems.[3][4][5] Beim Mac Pro mit dem Chip M2 Ultra weichen die Projektseiten voneinander ab: Auf der Seite zu Fedora Asahi Remix wird er als unterstützt geführt, während die M2-Tabelle das Installationsprogramm als in Arbeit ausweist.[2][4]

Das Installationsprogramm akzeptiert M3-Macs seit dem 6. September 2026.[9] Der Projektbericht vom 27. Dezember 2026 führt zudem folgende Neuerungen des Jahres auf:[10]

- Videos werden über die eigene Video-Hardware des Chips abgespielt.
- Bildschirme des MacBook Pro laufen mit 120 Hz.
- Der Lichtsensor funktioniert.
- Lautsprecher und Mikrofone klingen besser, und der Akku hält auf den meisten unterstützten Macs länger.
- Das Trackpad ignoriert aufgelegte Handballen.
- Virtuelle Maschinen, mit denen ein zweites Betriebssystem innerhalb von Linux ausgeführt wird, können auf M3-Macs die Hardwarebeschleunigung nutzen.

## Installation von Asahi Linux

Asahi Linux empfiehlt **Fedora Asahi Remix**, eine Version von Fedora Linux 45, die gemeinsam mit dem Fedora Project entwickelt wird. Als Standard-Desktop dient KDE Plasma 6.8. Darüber hinaus werden GNOME 51, eine Minimalversion sowie eine Serverversion angeboten.[2]

Zur Installation öffnet man die App Terminal in macOS, führt den folgenden Befehl aus und beantwortet die Fragen auf dem Bildschirm:[2]

`curl https://alx.sh | sh`

Wichtige Hinweise vor der Installation:[16]

- macOS bleibt auf dem Mac erhalten, und der Besitzer wählt aus, welches System gestartet wird. Das Projekt rät davon ab, macOS zu löschen.
- Das Installationsprogramm lässt stets 38 GB Speicherplatz für macOS-Updates frei; auf dem Mac muss also mehr freier Speicherplatz vorhanden sein.
- Diese Macs können Linux nicht von einem USB-Laufwerk starten.
- Es gibt kein automatisches Deinstallationsprogramm. Linux wird entfernt, indem seine Festplattenpartitionen manuell gelöscht werden.
- Auf iPads und iPhones läuft das System nicht.

Auf unterstützten Macs funktionieren Bildschirm, Tastatur, Trackpad, Lautsprecher, Mikrofon, Kamera, WLAN, Bluetooth sowie USB 3.0 über USB-C. Die Grafiktreiber haben die offiziellen Tests für OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0 und Vulkan 1.4 bestanden, jene Standards, die von Spielen und 3D-Programmen genutzt werden.[2]

## Was unter Asahi Linux noch nicht funktioniert

Einige Komponenten unterstützter Macs funktionieren mit Stand vom 28. Dezember 2026 unter Asahi Linux nicht.

- **Monitore über USB-C**: nicht unterstützt. Bei Macs mit HDMI-Anschluss lässt sich dort ein Monitor anschließen.[2]
- **Thunderbolt- und USB4-Geräte**: in der veröffentlichten Version nicht unterstützt. Die Entwickler verfügen über experimentellen Code.[2][10]
- **Touch ID**: der Fingerabdrucksensor funktioniert nicht.[2]
- **ProMotion und HDR**: der Bildschirm kann seine Bildwiederholrate nicht selbstständig anpassen, und High Dynamic Range (HDR) steht nicht zur Verfügung.[2]
- **Grafikkarten im Mac Pro**: nicht unterstützt.[2]
- **3D-Grafik auf M3-Macs**: der Grafiktreiber ist noch nicht fertiggestellt, weshalb 3D-Programme und Spiele langsam laufen.[5][9]

## Linux auf M4-, M5- und M6-Macs

Asahi Linux lässt sich nicht auf Macs mit M4-, M5- oder M6-Chips installieren.[6][7][8] Im Dezember 2026 reichten die Entwickler ersten Code für M5-Macs ein, der jedoch lediglich bis zum Startbildschirm gelangt.[10][12]

Zwei andere Projekte haben Linux für neuere Macs veröffentlicht. Die Linux-Nachrichtenseite Phoronix berichtete im Dezember 2026 über beide.[13][14]

| Projekt | Laut Projekt unterstützte Chips | Aktueller Stand | Quelle |
| --- | --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Fortschrittsbericht vom 27. Dezember 2026 | [5][10] |
| Gravity Linux | M4, MacBook Neo (A18 Pro) | 13. Dezember 2026 | [13] |
| Aurora Silicon (Beta) | M1 bis M6, MacBook Neo | 22. Dezember 2026 | [14][15] |

Laut Gravity Linux sollten alle M4-Macs sowie das MacBook Neo gut funktionieren. Zu den bekannten Problemen zählen der Fingerabdrucksensor, einige USB-Geräte und HDR.[13] Aurora Silicon bezeichnet seine Veröffentlichung als Beta, also als Testversion, wobei der Grad der Unterstützung je nach Chip variiert. Angeboten werden Varianten auf Basis von Fedora, Ubuntu, Debian, Arch Linux, NixOS und Omarchy.[14]

Wie Phoronix berichtet, setzen beide Projekte stark auf KI, um ihre Entwicklungsarbeit zu beschleunigen. Asahi Linux hingegen akzeptiert keine mit generativer KI erstellten Beiträge.[11][15]

## Häufig gestellte Fragen

### Was ist Asahi Linux?

Asahi Linux ist ein ehrenamtliches Projekt, das Linux auf Macs mit Apples eigenen Chips lauffähig macht. Hector Martin gründete es, beginnend mit den M1-Macs aus dem Jahr 2020. Die installationsfertige Version ist Fedora Asahi Remix und wird gemeinsam mit dem Fedora Project entwickelt. [1][2]

### Auf welchen Macs läuft Asahi Linux?

Asahi Linux lässt sich auf Macs mit M1-, M2- und M3-Chips installieren: MacBook Air, MacBook Pro, iMac, Mac mini sowie Mac Studio mit M1- oder M2-Chips. Der Mac Studio mit dem Chip M3 Ultra wird nicht unterstützt. Beim M2 Mac Pro weichen die eigenen Seiten des Projekts voneinander ab: Eine führt ihn als unterstützt auf, eine andere gibt an, das Installationsprogramm sei noch in Arbeit. Dies entspricht dem Stand vom 28. Dezember 2026. [2][3][4][5]

### Kann ich Linux auf einem M4-, M5- oder M6-Mac ausführen?

Nicht mit Asahi Linux, da es sich mit Stand vom 28. Dezember 2026 nicht auf M4-, M5- oder M6-Macs installieren lässt. Zwei andere Projekte decken diese Geräte ab: Gravity Linux unterstützt M4-Macs sowie das MacBook Neo, und die Beta-Version von Aurora Silicon umfasst M1 bis M6. Phoronix berichtete im Dezember 2026 über beide Projekte. [6][7][8][13][14][15]

### Wie installiere ich Asahi Linux?

Öffnen Sie auf einem Mac mit M1-, M2- oder M3-Chip die App Terminal in macOS, führen Sie den Befehl curl https://alx.sh | sh aus und folgen Sie den Fragen auf dem Bildschirm. macOS bleibt auf dem Mac erhalten, und Sie wählen aus, welches System gestartet werden soll. Das Installationsprogramm lässt 38 GB für macOS-Updates frei, weshalb auf dem Mac mehr freier Speicherplatz vorhanden sein muss. [2][16]

### Erlaubt Apple Linux auf Macs, und ist Asahi Linux legal?

Ja. Apple hat diese Macs mit einer Funktion ausgestattet, die es Besitzern ermöglicht, andere Betriebssysteme ohne Jailbreak zu starten. Nach Angaben des Projekts Asahi Linux darf seine Software legal weitergegeben und genutzt werden, solange kein Code aus macOS übernommen wird. [1]

### Was funktioniert unter Asahi Linux noch nicht?

Mit Stand vom 28. Dezember 2026 unterstützt Asahi Linux weder Monitore über USB-C, Thunderbolt- und USB4-Geräte, Touch ID, ProMotion und HDR noch Grafikkarten im Mac Pro. Auf M3-Macs ist die 3D-Grafik langsam, da der Grafiktreiber noch nicht fertiggestellt ist. [2][5][9]

## Zitierfähige Sätze

- Asahi Linux ist ein von Hector Martin gegründetes ehrenamtliches Projekt, das Linux auf Macs mit Apples eigenen Chips lauffähig macht. [1]
- Mit Stand vom 28. Dezember 2026 lässt sich Asahi Linux auf Macs mit M1-, M2- und M3-Chips außer dem Mac Studio mit M3 Ultra installieren, nicht jedoch auf Macs mit A18 Pro, M4-, M5- oder M6-Chips. [3][4][5][6][7][8]
- Asahi Linux unterstützt M3-Macs offiziell seit dem 6. September 2026, allerdings ist die 3D-Grafik auf diesen Geräten noch nicht fertiggestellt. [5][9]
- Fedora Asahi Remix, die vom Projekt empfohlene Linux-Version, basiert auf Fedora Linux 45. [2]
- Das Installationsprogramm von Asahi Linux belässt macOS auf dem Mac und hält stets 38 GB Speicherplatz für macOS-Updates frei. [16]
- Asahi Linux akzeptiert keine Beiträge, die mit generativer KI erstellt wurden. [11]
- Phoronix berichtete im Dezember 2026, dass Gravity Linux M4-Macs unterstützt und die Beta-Version von Aurora Silicon M1- bis M6-Macs abdeckt. [13][14]

## Zeitleiste

- 2020: Apple verkauft die ersten Macs mit seinem eigenen M1-Chip, die ersten Zielgeräte von Asahi Linux. [1]
- 2026-09-06: Das Installationsprogramm von Asahi Linux unterstützt offiziell M3-Macs. [9]
- 2026-12-13: Gravity Linux kündigt Unterstützung für M4-Macs und das MacBook Neo an. [13]
- 2026-12-22: Aurora Silicon veröffentlicht eine Beta-Version für M1- bis M6-Macs. [14][15]
- 2026-12-27: Asahi Linux veröffentlicht seinen Fortschrittsbericht für Linux 7.4 mit erstem Code für M5-Macs. [10][12]

## Quellen

1. About - Asahi Linux. Asahi Linux. https://asahilinux.org/about/ (geprüft 2026-12-28; tier 3: official site)
2. Fedora Asahi Remix - Asahi Linux. Asahi Linux. https://asahilinux.org/fedora/ (geprüft 2026-12-28; tier 3: official site)
3. M1 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m1/ (geprüft 2026-12-28; tier 3: official site)
4. M2 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m2/ (geprüft 2026-12-28; tier 3: official site)
5. M3 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m3/ (geprüft 2026-12-28; tier 3: official site)
6. M4 Series Feature Support (incl. A18 Pro) - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m4/ (geprüft 2026-12-28; tier 3: official site)
7. M5 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m5/ (geprüft 2026-12-28; tier 3: official site)
8. M6 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m6/ (geprüft 2026-12-28; tier 3: official site)
9. M2: Episode 1 (or, Asahi Linux on M3) - Asahi Linux. Asahi Linux. veröffentlicht 2026-09-06. https://asahilinux.org/2026/09/m2-episode-1/ (geprüft 2026-12-28; tier 3: official site)
10. Progress Report: Linux 7.4 - Asahi Linux. Asahi Linux. veröffentlicht 2026-12-27. https://asahilinux.org/2026/12/progress-report-7-4/ (geprüft 2026-12-28; tier 3: official site)
11. Generative AI Policy - Asahi Linux. Asahi Linux. https://asahilinux.org/llm-policy/ (geprüft 2026-12-28; tier 3: official site)
12. Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM On Apple M3. Phoronix. veröffentlicht 2026-12-27. https://www.phoronix.com/news/Asahi-Linux-EOY2026 (geprüft 2026-12-28; tier 2: academic or news)
13. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. veröffentlicht 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (geprüft 2026-12-28; tier 2: academic or news)
14. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. veröffentlicht 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (geprüft 2026-12-28; tier 2: academic or news)
15. Running Linux On The Apple M6 Mac Mini Is Surprisingly Successful. Phoronix. veröffentlicht 2026-12-23. https://www.phoronix.com/review/apple-m6-mac-mini-linux (geprüft 2026-12-28; tier 2: academic or news)
16. FAQ - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/project/faq/ (geprüft 2026-12-28; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Asahi Linux." Version fe581ce0, 2026-12-28. https://mimirwiki.com/de/wiki/asahi-linux
---

Canonical page: [https://mimirwiki.com/de/wiki/asahi-linux](https://mimirwiki.com/de/wiki/asahi-linux)
