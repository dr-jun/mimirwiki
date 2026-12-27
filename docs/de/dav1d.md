---
title: "dav1d (AV1-Decoder)"
subtitle: "Quelloffener, plattformübergreifender CPU-Decoder für das Videoformat AV1, gepflegt von VideoLAN"
canonical_url: https://mimirwiki.com/de/wiki/dav1d
language: de
page_class: entity
revision_sha256: 181549c00efd8ac62fe6351bd75688322d627528902b374ba0ed9950fbc03501
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 17
alternates:
  md: https://mimirwiki.com/de/wiki/dav1d.md
  txt: https://mimirwiki.com/de/wiki/dav1d.txt
  json: https://mimirwiki.com/de/wiki/dav1d.json
  jsonld: https://mimirwiki.com/de/wiki/dav1d.jsonld
translations:
  en: https://mimirwiki.com/wiki/dav1d
  ko: https://mimirwiki.com/ko/wiki/dav1d
  ja: https://mimirwiki.com/ja/wiki/dav1d
  zh: https://mimirwiki.com/zh/wiki/dav1d
  es: https://mimirwiki.com/es/wiki/dav1d
  fr: https://mimirwiki.com/fr/wiki/dav1d
  pt: https://mimirwiki.com/pt/wiki/dav1d
  ru: https://mimirwiki.com/ru/wiki/dav1d
  it: https://mimirwiki.com/it/wiki/dav1d
  hi: https://mimirwiki.com/hi/wiki/dav1d
  ar: https://mimirwiki.com/ar/wiki/dav1d
---

> Canonical page: [https://mimirwiki.com/de/wiki/dav1d](https://mimirwiki.com/de/wiki/dav1d)

# dav1d (AV1-Decoder)

> dav1d ist ein freier, quelloffener AV1-Software-Decoder, der von Mitwirkenden der Projekte VideoLAN, VLC und FFmpeg mit Unterstützung von AOMedia entwickelt wird. Er ermöglicht eine schnelle CPU-basierte AV1-Wiedergabe in Browsern wie Firefox und Chrome, Medienwerkzeugen wie VLC und FFmpeg, Geräten ab Android 12 sowie Apps von Meta und Netflix. Version 1.6.0 ('Concorde', 2026-12-26) führte einen weitgehend sperrfreien Scheduler ein, der in Entwicklertests eine rund 40 % schnellere 1080p-Dekodierung mit 64 Threads erreichte.

dav1d ist ein quelloffener, plattformübergreifender Software-Decoder für das Videoformat AV1, der von den Gemeinschaften hinter VideoLAN, VLC und FFmpeg mit Unterstützung der Alliance for Open Media (AOMedia) entwickelt wird. Der Name ist ein rekursives Akronym für 'dav1d is an AV1 decoder'. Geschrieben in C99 und handoptimiertem Assembler dekodiert dav1d AV1-Videos auf Allzweck-CPUs von Desktop-, Mobil- und eingebetteten Geräten, wenn keine dedizierte Hardware-Dekodierung verfügbar ist. Die am 2026-12-26 veröffentlichte Version 1.6.0 ('Concorde') überarbeitete den Task-Scheduler grundlegend, um Thread-Konflikte auf Prozessoren mit vielen Kernen zu reduzieren.

**Auch bekannt als:** libdav1d, dav1d-Decoder

## Wichtige Fakten

- **Aktuelle Version:** 1.6.0 ('Concorde'), 2026-12-26 (Stand 2026-12-27) [1]
- **Lizenz:** BSD 2-Clause [4]
- **Sprache und Build-System:** C99 und Assembler; Meson und Ninja [4]
- **1080p-Dekodierung mit 64 Threads in 1.6.0:** Rund 40 % schneller mit dem neuen Scheduler (von Entwicklern gemessen) (Stand 2026-12-26) [1]
- **Nachfolgeprojekt:** dav2d (AV2-Decoder, angekündigt am 2026-05-31) [12]

## Grunddaten

- **Vollständiger Name:** dav1d is an AV1 decoder [3]
- **Entwickler:** VideoLAN-, VLC- und FFmpeg-Gemeinschaften (gesponsert von AOMedia) [3]
- **Erstankündigung:** 2018-10-01 [3]
- **Erste offizielle Version:** 0.1.0 ('Gazelle'), 2018-12-11 [16]
- **Aktuelle Version:** 1.6.0 ('Concorde'), 2026-12-26 (Stand 2026-12-27) [1]
- **Vorherige Version:** 1.5.5 ('Sonic'), 2026-11-27 [2]
- **Lizenz:** BSD 2-Clause [4]
- **Geschrieben in:** C99 und SIMD-Assembler [4]
- **Build-System:** Meson und Ninja [4]
- **Formatunterstützung:** Alle AV1-Funktionen; 8, 10 und 12 Bit; 4:2:0, 4:2:2, 4:4:4, monochrom [16]
- **Behobene Sicherheitslücke:** CVE-2024-1580 (behoben in 1.4.0) [2]

## Rolle von dav1d bei der AV1-Videowiedergabe

dav1d dekodiert AV1, einen von der Alliance for Open Media veröffentlichten lizenzgebührenfreien Videocodec, direkt auf der CPU eines Geräts.[3][5] VideoLAN-Präsident Jean-Baptiste Kempf stellte das Projekt am 2018-10-01 vor und schrieb, dass der Referenzdecoder von AV1 eine Forschungscodebasis mit großem Verbesserungspotenzial sei.[3] Die Gemeinschaften hinter VideoLAN, VLC und FFmpeg entwickelten dav1d so, dass er kompakt, schnell, sauber parallelisiert und über Betriebssysteme sowie Prozessorarchitekturen hinweg portabel ist.[3][4]

Viele Geräte besaßen beim Erscheinen des Formats keinen AV1-Hardware-Decoder, und insbesondere preisgünstigere Smartphones verfügen oft weiterhin über keinen, sodass Browser und Video-Apps AV1 per Software auf der CPU dekodieren.[5][8] dav1d unterstützt die vollständige AV1-Spezifikation, einschließlich Farbtiefen von 8 Bit, 10 Bit und 12 Bit sowie der Profile 4:2:0, 4:2:2, 4:4:4 und Monochrom.[16] Er ist in C99 mit architekturspezifischen Assembler-Optimierungen geschrieben, wird mit Meson und Ninja kompiliert und unter der freizügigen BSD-2-Clause-Lizenz vertrieben, sodass sowohl quelloffene als auch proprietäre Software ihn einbinden kann.[3][4]

## Einsatzgebiete von dav1d

dav1d dient als standardmäßiger oder integrierter Software-AV1-Decoder in großen Webbrowsern, mobilen Betriebssystemen, Medien-Frameworks und Streaming-Apps.[5][8][9] In einem Veröffentlichungsbeitrag vom 2026-07-17 zur Version 1.5.4 schätzte Entwickler Jean-Baptiste Kempf, dass dav1d "wahrscheinlich auf Milliarden von Geräten läuft".[15] Ebenso führt AOMedia Google Chrome, Safari, Mozilla Firefox, Microsoft Edge, Android, iOS, Windows, macOS, Linux, FFmpeg und VLC unter den Plattformen und Werkzeugen auf, die die Bibliothek nutzen.[5]

| Software oder Plattform | Rolle von dav1d | Einführungs- oder Berichtsdatum |
| --- | --- | --- |
| Mozilla Firefox | Standardmäßiger AV1-Decoder auf dem Desktop (Windows, macOS, Linux) ab Firefox 67 | Mai 2019[9] |
| Netflix-Android-App | Software-AV1-Wiedergabe mit Unterstützung für 10-Bit-Streams | 2020-02-05[11] |
| Meta (Facebook und Instagram Reels) | AV1-Decoder im Videoplayer für iOS und Android, ausgewählt nach Benchmarks | 2023-02-21[10] |
| Android 12 und neuer | Ausgeliefert über das Google-Play-Systemupdate vom März 2024; Apps mussten die Nutzung anfangs aktivieren | Bericht vom 2024-04-19[8] |
| Chrome, Safari, Firefox, Edge | AV1-Wiedergabe im Webbrowser (AOMedia-Übersicht) | Übersicht vom 2026-04-29[5] |
| VLC | AV1-Wiedergabe (AOMedia-Übersicht) | Übersicht vom 2026-04-29[5] |
| FFmpeg | `libdav1d`-Decoder, zur Build-Zeit aktiviert mit `--enable-libdav1d` | FFmpeg-Dokumentation, geprüft am 2026-12-27[17] |

## Änderungen und Leistung in dav1d 1.6.0 Concorde

dav1d 1.6.0 mit dem Codenamen 'Concorde' wurde am 2026-12-26 als erste Version der Concorde-Reihe veröffentlicht.[1][2] Die Version umfasst 137 Commits von 8 Mitwirkenden, wobei mehr als 100 Commits von Henrik Gramner stammen.[1] Die zentrale technische Neuerung ersetzt den bisherigen Task-Scheduler durch ein weitgehend sperrfreies Design, das explizite Speicherordnung zur Fortschrittsverfolgung, einen sperrfreien Stapel für ausstehende Aufgaben, keinen Mutex pro Frame sowie Thread-Aufwecksignale nutzt, die nur gesendet werden, wenn Arbeit bereitsteht.[1][2] Laut der Veröffentlichungsankündigung senkten diese Änderungen die Thread-Kontextwechsel bei 64 Threads auf ein Zwanzigstel des bisherigen Niveaus.[1]

Das Update erstellt zudem Loop-Filter-Masken im Rekonstruktionsdurchlauf statt im Entropie-Dekodierungsdurchlauf, sodass der nächste Frame früher beginnen kann.[1][2] Zwischen den beiden Durchläufen gespeicherte Blockinformationen werden nun in 8, 16 oder 24 Byte pro Block gepackt, wodurch dieser Puffer viermal kleiner wird.[1] Zusammen mit kleineren Paletten, Loop-Filter-Stufen und Wahrscheinlichkeitstabellen senkte dies den Spitzenspeicherbedarf bei 1080p um 6 % bis 17 %, wenn Frame-Threading (das gleichzeitige Dekodieren mehrerer Frames) aktiviert ist, und beschleunigte die Dekodierung auf einem AMD Ryzen 7950X in den Tests der Entwickler um 2 % bis 3 %.[1] Weitere Optimierungen betreffen x86-AVX2-Filmkorn, AArch64-Filmkorn sowie Prädiktions- und Bewegungscode für hohe Bittiefen, das Überspringen von Loop-Filtern bei leeren Masken, das Überspringen von CDEF und die Verarbeitung von CLI-Argumenten.[2]

Die unten aufgeführten Geschwindigkeitszuwächse stammen von den dav1d-Entwicklern, die einen 1080p-Clip vor und nach Einführung des neuen Schedulers dekodierten; Phoronix und Linuxiac berichteten über dieselben Zahlen.[1][6][7] Mit dem alten Scheduler stieg die Dekodierungsgeschwindigkeit nach 12 Threads kaum noch an und fiel jenseits von 32 Threads ab.[1] Im Veröffentlichungsbeitrag wird darauf hingewiesen, dass andere Systeme abweichende Werte liefern werden.[1]

| Thread-Anzahl | Geschwindigkeitszuwachs mit dem neuen Scheduler (1080p-Clip) | Gemessen von |
| --- | --- | --- |
| 4 oder 8 Threads | Rund 2 % bis 3 % schneller | dav1d-Entwickler[1] |
| 32 Threads | Rund 12 % schneller | dav1d-Entwickler[1] |
| 64 Threads | Rund 40 % schneller, bei 20-mal weniger Kontextwechseln | dav1d-Entwickler[1] |

## Versionsgeschichte von dav1d

Nach seiner Ankündigung am 2018-10-01 erreichte dav1d am 2018-12-11 seine erste offizielle Version 0.1.0 ('Gazelle') mit vollständiger Unterstützung der AV1-Spezifikation bis 12 Bit.[3][16] Im Entwicklungszweig 1.5.x ('Sonic') lag der Schwerpunkt vor allem auf Portabilität und neueren Befehlssätzen wie RISC-V sowie auf fortlaufender Pflege für ARM und x86.[15] Version 1.5.4 erschien am 2026-07-17 und 1.5.5 am 2026-11-27, unmittelbar vor 1.6.0 am 2026-12-26.[1][2][15]

Mit Stand vom 2026-12-27 führte die Projektseite von VideoLAN noch 1.5.4 als aktuelle Version auf, während das Änderungsprotokoll `NEWS` im Quellcode-Repository bereits 1.5.5 und 1.6.0 abdeckte.[2][4] Fehlerkorrekturen in 1.6.0 beheben zudem Probleme bei der Ausgabe räumlicher Ebenen (Spatial Layers), der Meldung von Dekodierungsfehlern, Speicherzugriffen außerhalb gültiger Grenzen bei negativen Strides, einem Absturz durch einen nicht ausgerichteten Stack unter x86-32 sowie der Zurückweisung übergroßer Frame-Abmessungen und ungültiger Tile-Gruppen.[2]

## Sicherheitsupdates, rav1d und Nachfolger dav2d

Komplexe Videodecoder verarbeiten nicht vertrauenswürdige Medienströme und werden genau auf Speichersicherheitsfehler überwacht.[14] CVE-2024-1580 beschrieb einen Ganzzahlüberlauf in dav1d, der durch Videos mit sehr großen Frame-Abmessungen ausgelöst wurde und den Speicher beschädigen konnte.[13] Das Änderungsprotokoll von dav1d führt die Behebung in Version 1.4.0 auf, und der Eintrag in der US-amerikanischen National Vulnerability Database (NVD) empfiehlt ein Upgrade auf eine Version neuer als 1.4.0.[2][13] Die CVSS-3.1-Basiswerte in der NVD unterscheiden sich je nach Prüfstelle: Das NIST bewertet die Schwachstelle mit 8,8 (Hoch), während Google, das sie gemeldet hat, sie mit 5,9 (Mittel) einstuft.[13]

Aus dav1d gingen zwei verwandte Projekte hervor.[12][14] Erstens schufen die Prossimo-Initiative der ISRG und Immunant **rav1d**, eine speichersichere Rust-Portierung, die den C-Code von dav1d übersetzt und dabei dessen bestehende handoptimierte Assembler-Routinen wiederverwendet.[14] Zweitens kündigte VideoLAN am 2026-05-31 **dav2d** an, einen separaten quelloffenen Decoder unter derselben BSD-artigen Lizenz für den Nachfolge-Videocodec AV2.[12] Kempf schrieb im Veröffentlichungsbeitrag zu 1.6.0, dass der Großteil der Arbeit nun in dav2d fließt und dass dav1d erhalten bleibt, da AV1 "noch sehr lange bestehen wird".[1]

## Häufig gestellte Fragen

### Was ist dav1d?

dav1d ist ein freier, quelloffener Software-Decoder für das Videoformat AV1, der von den Gemeinschaften hinter VideoLAN, VLC und FFmpeg mit Unterstützung der Alliance for Open Media in C99 und Assembler geschrieben wurde. Er läuft auf CPUs unter der BSD-2-Clause-Lizenz, um eine schnelle AV1-Wiedergabe auf Desktops, Smartphones und in Apps zu ermöglichen. [3][4]

### Welche Programme und Betriebssysteme verwenden dav1d?

dav1d wird in VLC, FFmpeg (über den Decoder `libdav1d`), Firefox auf dem Desktop (standardmäßig seit Firefox 67 im Mai 2019), Geräten mit Android 12 und neuer (seit dem Google-Play-Systemupdate vom März 2024), den Apps Facebook und Instagram Reels von Meta sowie der Android-App von Netflix eingesetzt. AOMedia führt außerdem Chrome, Safari, Edge, iOS, Windows, macOS und Linux auf. [5][8][9][10][11][17]

### Wie viel schneller ist dav1d 1.6.0?

Im eigenen Test der Entwickler mit einem 1080p-Clip beschleunigte der neue Scheduler in dav1d 1.6.0 die Dekodierung um rund 40 % bei 64 Threads, um rund 12 % bei 32 Threads und um 2 % bis 3 % bei 4 oder 8 Threads. Der Spitzenspeicherbedarf mit Frame-Threading sank bei 1080p um 6 % bis 17 %. Die Entwickler weisen darauf hin, dass andere Systeme abweichende Werte liefern werden. [1]

### Können Smartphones ohne AV1-Hardware-Decoder trotzdem AV1-Videos abspielen?

Ja. Ein Smartphone ohne AV1-Hardware-Decoder kann AV1 auf seiner CPU mit einem Software-Decoder wie dav1d dekodieren. Geräte mit Android 12 und neuer erhielten dav1d über das Google-Play-Systemupdate vom März 2024, und laut einem Bericht von 9to5Google können die meisten von ihnen auf diese Weise mindestens 720p-Videos mit 30 Bildern pro Sekunde abspielen, wobei Apps die Nutzung anfangs ausdrücklich aktivieren mussten. [5][8]

### Wie unterscheidet sich dav1d von dav2d?

dav1d dekodiert das 2018 fertiggestellte Videoformat AV1, während dav2d ein neueres Projekt von VideoLAN ist, das am 2026-05-31 angekündigt wurde, um AV2, den Nachfolgecodec der Alliance for Open Media, zu dekodieren. Beide nutzen eine quelloffene Lizenz im BSD-Stil, und dav1d wird parallel zur Entwicklung von dav2d weiter gepflegt. [1][12]

## Zitierfähige Sätze

- dav1d ist ein quelloffener AV1-Software-Decoder, der in C99 und Assembler unter der BSD-2-Clause-Lizenz geschrieben ist. [4]
- dav1d 1.6.0 ('Concorde') wurde am 2026-12-26 mit 137 Commits von 8 Mitwirkenden angekündigt, von denen über 100 von Henrik Gramner stammen. [1]
- Im Test der Entwickler mit einem 1080p-Clip war der in dav1d 1.6.0 eingeführte Scheduler bei 64 Threads rund 40 % schneller und verursachte 20-mal weniger Kontextwechsel. [1]
- dav1d 1.6.0 senkte den Spitzenspeicherbedarf bei Frame-Threading unter 1080p um 6 % bis 17 % und verkleinerte seinen Puffer für Blockinformationen um den Faktor vier. [1]
- Firefox 67 aktivierte dav1d im Mai 2019 standardmäßig auf Desktop-Systemen unter Windows, macOS und Linux. [9]
- Geräte mit Android 12 und neuer erhielten dav1d über das Google-Play-Systemupdate vom März 2024, was auf den meisten Geräten eine Software-Dekodierung in 720p30 ermöglichte. [8]
- CVE-2024-1580, ein Ganzzahlüberlauf bei sehr großen AV1-Frame-Abmessungen, den dav1d in Version 1.4.0 behoben hat, weist CVSS-3.1-Werte von 8,8 seitens NIST und 5,9 seitens Google auf. [2][13]
- VideoLAN kündigte dav2d am 2026-05-31 als quelloffenen AV2-Decoder an, der die mit dav1d begonnene Arbeit fortsetzt. [12]

## Zeitleiste

- 2018-10-01: Jean-Baptiste Kempf stellt dav1d im Namen der Gemeinschaften hinter VideoLAN, VLC und FFmpeg öffentlich vor. [3]
- 2018-12-11: Die erste offizielle Version, dav1d 0.1.0 ('Gazelle'), erscheint mit vollständiger Unterstützung der AV1-Spezifikation einschließlich 12 Bit. [16]
- 2019-05: Firefox 67 aktiviert dav1d als standardmäßigen AV1-Decoder auf Desktop-Plattformen. [9]
- 2020-02-05: Netflix beginnt mit dem Streaming von 10-Bit-AV1 unter Android mithilfe von dav1d. [11]
- 2023-02-21: Meta beschreibt den Einsatz von dav1d als App-eigenen AV1-Decoder für Facebook und Instagram Reels. [10]
- 2024-02-19: CVE-2024-1580, ein in dav1d 1.4.0 behobener Ganzzahlüberlauf, wird in der NVD veröffentlicht. [2][13]
- 2024-04-19: 9to5Google berichtet über die Auslieferung von dav1d an Geräte ab Android 12 über das Google-Play-Systemupdate vom März 2024. [8]
- 2024-09-09: ISRG Prossimo veröffentlicht den ersten technischen Fachbeitrag zu rav1d, einer Rust-Portierung des C-Codes von dav1d. [14]
- 2026-05-31: VideoLAN kündigt dav2d an, einen quelloffenen Decoder für AV2. [12]
- 2026-07-17: dav1d 1.5.4 erscheint mit Optimierungen für RISC-V und ARM. [15]
- 2026-11-27: dav1d 1.5.5 ('Sonic') erscheint mit Optimierungen für CDEF und Bewegungsvektoren. [2]
- 2026-12-26: dav1d 1.6.0 ('Concorde') startet mit einem weitgehend sperrfreien Task-Scheduler. [1]

## Quellen

1. dav1d 1.6.0 Concorde. Jean-Baptiste Kempf Blog. veröffentlicht 2026-12-26. https://jbkempf.com/blog/2026/dav1d-1.6.0/ (geprüft 2026-12-27; tier 3: official site)
2. NEWS. VideoLAN (GitHub mirror of dav1d). https://github.com/videolan/dav1d/blob/master/NEWS (geprüft 2026-12-27; tier 3: official site)
3. Introducing dav1d: a new AV1 decoder. Jean-Baptiste Kempf Blog. veröffentlicht 2018-10-01. https://jbkempf.com/blog/Introducing-dav1d/ (geprüft 2026-12-27; tier 3: official site)
4. dav1d is an AV1 decoder. VideoLAN. https://www.videolan.org/projects/dav1d.html (geprüft 2026-12-27; tier 3: official site)
5. What is dav1d - and Why it Matters. Alliance for Open Media. veröffentlicht 2026-04-29. https://aomedia.org/blog%20posts/What-is-dav1d-and-Why-it-Matters/ (geprüft 2026-12-27; tier 3: official site)
6. Dav1d 1.6 Released With Much Greater Scalability For Today's High Core Count CPUs. Phoronix. veröffentlicht 2026-12-27. https://www.phoronix.com/news/dav1d-1.6-Released (geprüft 2026-12-27; tier 2: academic or news)
7. VideoLAN Releases dav1d 1.6 With Faster AV1 Decoding. Linuxiac. veröffentlicht 2026-12-27. https://linuxiac.com/videolan-releases-dav1d-1-6-with-faster-av1-decoding/ (geprüft 2026-12-27; tier 2: academic or news)
8. Android adds new software-based AV1 decoder to most devices, YouTube uses it. 9to5Google. veröffentlicht 2024-04-19. https://9to5google.com/2024/04/19/android-av1-software-decoder/ (geprüft 2026-12-27; tier 2: academic or news)
9. Firefox brings you smooth video playback with the world's fastest AV1 decoder. Mozilla Hacks. veröffentlicht 2019-05-23. https://hacks.mozilla.org/2019/05/firefox-brings-you-smooth-video-playback-with-the-worlds-fastest-av1-decoder/ (geprüft 2026-12-27; tier 3: official site)
10. How Meta brought AV1 to Reels. Engineering at Meta. veröffentlicht 2023-02-21. https://engineering.fb.com/2023/02/21/video-engineering/av1-codec-facebook-instagram-reels/ (geprüft 2026-12-27; tier 3: official site)
11. Netflix Now Streaming AV1 on Android. Netflix TechBlog. veröffentlicht 2020-02-05. https://netflixtechblog.com/netflix-now-streaming-av1-on-android-d5264a515202 (geprüft 2026-12-27; tier 3: official site)
12. Let dav2d be. Jean-Baptiste Kempf Blog. veröffentlicht 2026-05-31. https://jbkempf.com/blog/2026/dav2d/ (geprüft 2026-12-27; tier 3: official site)
13. CVE-2024-1580 Detail. NIST National Vulnerability Database. veröffentlicht 2024-02-19. https://nvd.nist.gov/vuln/detail/CVE-2024-1580 (geprüft 2026-12-27; tier 1: government or public registry)
14. Porting C to Rust for a Fast and Safe AV1 Media Decoder. ISRG Prossimo. veröffentlicht 2024-09-09. https://www.memorysafety.org/blog/porting-c-to-rust-for-av1/ (geprüft 2026-12-27; tier 3: official site)
15. dav1d 1.5.4. Jean-Baptiste Kempf Blog. veröffentlicht 2026-07-17. https://jbkempf.com/blog/2026/dav1d-1.5.4/ (geprüft 2026-12-27; tier 3: official site)
16. First release of dav1d, the AV1 decoder. Jean-Baptiste Kempf Blog. veröffentlicht 2018-12-11. https://jbkempf.com/blog/First-release-of-dav1d/ (geprüft 2026-12-27; tier 3: official site)
17. FFmpeg Codecs Documentation (libdav1d). FFmpeg. https://ffmpeg.org/ffmpeg-codecs.html (geprüft 2026-12-27; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "dav1d (AV1-Decoder)." Version 181549c0, 2026-12-27. https://mimirwiki.com/de/wiki/dav1d
---

Canonical page: [https://mimirwiki.com/de/wiki/dav1d](https://mimirwiki.com/de/wiki/dav1d)
