---
title: "SVT-AV2 (Scalable Video Technology for AV2)"
subtitle: "Open-Source-Software-Encoder unter der BSD-3-Clause-Clear-Lizenz für das AOMedia-Videoformat AV2, dessen erste offizielle Version v0.1 im Dezember 2026 veröffentlicht wurde"
canonical_url: https://mimirwiki.com/de/wiki/svt-av2
language: de
page_class: entity
revision_sha256: c2bea80b10335d75ca27525c2d8ca3926ffa95a3740860af0fa5cd8e715e5df8
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/de/wiki/svt-av2.md
  txt: https://mimirwiki.com/de/wiki/svt-av2.txt
  json: https://mimirwiki.com/de/wiki/svt-av2.json
  jsonld: https://mimirwiki.com/de/wiki/svt-av2.jsonld
translations:
  en: https://mimirwiki.com/wiki/svt-av2
  ko: https://mimirwiki.com/ko/wiki/svt-av2
  ja: https://mimirwiki.com/ja/wiki/svt-av2
  zh: https://mimirwiki.com/zh/wiki/svt-av2
  es: https://mimirwiki.com/es/wiki/svt-av2
  fr: https://mimirwiki.com/fr/wiki/svt-av2
  pt: https://mimirwiki.com/pt/wiki/svt-av2
  ru: https://mimirwiki.com/ru/wiki/svt-av2
  it: https://mimirwiki.com/it/wiki/svt-av2
  hi: https://mimirwiki.com/hi/wiki/svt-av2
  ar: https://mimirwiki.com/ar/wiki/svt-av2
---

> Canonical page: [https://mimirwiki.com/de/wiki/svt-av2](https://mimirwiki.com/de/wiki/svt-av2)

# SVT-AV2 (Scalable Video Technology for AV2)

> Nach der Freigabe der AV2-Spezifikation v1.0.0 und des Referenzcodes libavm durch AOMedia am 28. Mai 2026 wurde das SVT-AV2-Repository (erstellt am 26. März 2026) im Dezember 2026 öffentlich testbar. Die erste offizielle Version v0.1 (Commit 3864e44) wurde am 22. Dezember 2026 getaggt und am 25. Dezember 2026 (01:19 UTC) auf GitHub veröffentlicht. SVT-AV2 v0.1 unterstützt Random-Access-Kodierung (VOD) mit 8- und 10-Bit-YUV/Y4M-Eingabe, die Presets MRS (-2) bis M5 (Standard M5) sowie Multi-View-Kodierung (2 bis 4 Ansichten) und erzeugt bitgenau gegen libavm v1.0.0 verifizierte IVF- oder Roh-OBU-Ausgaben. Am 26. Dezember 2026 zählte das Projekt 250 Sterne, 18 Forks und 27 offene Issues; Filmkornsynthese, HDR-Metadaten, Echtzeitmodus und verlustfreie Kodierung fehlen noch. Unabhängige Benchmarks stehen aus.

SVT-AV2 (Scalable Video Technology for AV2) ist ein quelloffener Software-Video-Encoder für die Videokodierungsspezifikation AV2 der Alliance for Open Media (AOMedia), der im Rahmen der AOMedia Software Implementation Working Group (SIWG) entwickelt wird. Er wird unter der BSD 3-Clause Clear License vertrieben, baut auf der Architektur von SVT-AV1 auf und stellt sowohl eine Encoder-Bibliothek als auch ein Kommandozeilenprogramm unter dem Namen svtav2 bereit.

**Auch bekannt als:** Scalable Video Technology for AV2, svtav2, AOMediaCodec/SVT-AV2, AV2-Encoder

## Wichtige Fakten

- **Arbeitsgruppe:** AOMedia Software Implementation Working Group (SIWG) [5]
- **Lizenz:** BSD 3-Clause Clear License + AOMedia Patent License 1.0 [6]
- **Erste offizielle Version:** v0.1 (getaggt am 22. Dez. 2026; veröffentlicht am 25. Dez. 2026 um 01:19 UTC; Commit 3864e44) [3]
- **Programm- / Bibliotheksname:** svtav2 (CLI und Encoder-Bibliothek) [1]
- **GitHub-Kennzahlen:** 250 Sterne, 18 Forks, 27 offene Issues (Stand: 26. Dez. 2026) (Stand 2026-12-26) [2]
- **Zugrundeliegende Codec-Spezifikation:** AV2 v1.0.0 (veröffentlicht am 28. Mai 2026 von AOMedia) [8]

## Grunddaten

- **Name:** SVT-AV2 (svtav2) [5]
- **Organisation:** Alliance for Open Media (SIWG) [5]
- **Hauptsprache:** C (mit x86-64- und AArch64-SIMD) [2]
- **Lizenz:** BSD 3-Clause Clear License [6]
- **Repository erstellt:** 26. März 2026 [2]
- **Aktuelle Version:** v0.1 (Tag 2026-12-22; veröffentlicht 2026-12-25) [4]
- **Bitstrom-Referenz:** libavm v1.0.0 (AV2-Spezifikation) [5]
- **Plattformen (CI):** Linux, macOS, Windows (64-Bit x86-64 und AArch64) [7]

## Beziehung zu SVT-AV1 und der AV2-Spezifikation

SVT-AV2 implementiert das Videokodierungsformat der nächsten Generation **AV2** von AOMedia auf Basis der multithreadfähigen, prozessbasierten Architektur der Scalable Video Technology (SVT), die von SVT-AV1 übernommen wurde (begründet von Intel gemeinsam mit Netflix und im August 2020 von der AOMedia SIWG übernommen).[5] AOMedia veröffentlichte die **AV2 Bitstream & Decoding Process Specification v1.0.0** sowie die zugehörige Referenzsoftware `avm` am **28. Mai 2026** und hob dabei Ziele wie eine höhere Kompressionseffizienz, Verbesserungen für Streaming, Rundfunk, Videokonferenzen, AR/VR und Split-Screen-Übertragung sowie eine optimierte Verarbeitung von Bildschirminhalten (Screen Content) hervor.[8][9]

Ausgerichtet auf den produktiven Einsatz bei Video-on-Demand (VOD), Echtzeitkommunikation (RTC), Live-Streaming und Einzelbildern liefert SVT-AV2 sowohl seine Encoder-Bibliothek als auch die Kommandozeilenanwendung unter dem Namen `svtav2` aus.[5] Unabhängige Fachberichte von Phoronix merkten an, dass Intel und Partnerorganisationen die Entwicklung als offizielles AOMedia-Projekt leiten und es als Nachfolgepfad zu SVT-AV1 positionieren.[10][11]

## Veröffentlichung von v0.1 im Dezember 2026 und aktueller Funktionsumfang

Nach früheren Release Candidates wie `v0.1-rc2`, über den am 19. Dezember 2026 berichtet wurde, veröffentlichte `AOMediaCodec/SVT-AV2` seine erste offizielle Version **`v0.1`**, die am 22. Dezember 2026 getaggt (Commit `3864e44`, GPG-verifiziert von Christopher Degawa) und am 25. Dezember 2026 um 01:19 UTC auf GitHub freigegeben wurde.[3][4][11] Das vollständige Änderungsprotokoll (Changelog) für `v0.1` führt folgende Punkte auf:

- **Encoder**: Ein-Pass-VBR erweitert den maximalen q-Bereich entsprechend dem Ausmaß einer starken Frame-Größenüberschreitung (#609); Optimierungen für die Cross-Component Transform (CCTX) unter Nutzung der U/V-Koeffizientenkorrelation sowie für die Inter Secondary Transform (IST) (#612).[4]
- **Arm**: Ergänzung einer Neon-Implementierung der bikubischen Gradienteninterpolation mit hoher Bittiefe zur Verfeinerung des optischen Flusses (#611).[4]
- **Build und CI**: Erneuter Import von `PATENTS` aus `avm` und Umbenennung von `PATENTS.md` in `PATENTS` (#610); Builds für Pull Requests aus Forks checken den exakten PR-Head-Commit aus und lokalisieren die Compile-Action im Cone-Modus (#613).[4]

Laut der README-Datei des Repositorys verifiziert `v0.1` eine bitgenaue Rekonstruktion gegen `libavm v1.0.0` und unterstützt **Random-Access-Kodierung (VOD)** mit den Presets **MRS (-2), MR (-1), M0 bis M5** (Standard M5), Ratensteuerung über CRF (Standard), CQP, Capped CRF sowie 1-/2-Pass-VBR (CBR nur im experimentellen Low-Delay-Modus), **8-Bit-/10-Bit**-Rohdaten im YUV- oder Y4M-Format als Eingabe (4:2:0, 4:2:2, 4:4:4), **Multi-View-Streams mit 2 bis 4 Ansichten** sowie die Ausgabe im IVF- oder Roh-OBU-Format.[5] Zu den **noch nicht unterstützten** Funktionen zählen Filmkornsynthese (Film Grain Synthesis), HDR-Metadaten, Signalisierung von Farbbeschreibungen, Größenänderung/Referenzskalierung, Switch-Frames, verlustfreie Kodierung, Segmentierung (`--aq-mode 1`, ROI-Maps) und der Echtzeitmodus (`--rtc`); Upstream-Versionen von FFmpeg, GStreamer, HandBrake und libavif binden SVT-AV2 noch nicht ein (für FFmpeg n9.0 existiert eine Patch-Serie unter `ffmpeg_plugin/`).[5][11]

## Build-Anforderungen, SIMD-Unterstützung und Lizenzierung

SVT-AV2 wird mit CMake ausschließlich auf 64-Bit-Plattformen kompiliert (32-Bit-Zielsysteme werden nicht unterstützt); Builds für x86-64 erfordern zudem NASM.[5][7] Die kontinuierliche Integration (CI) deckt **Linux x86-64** (GCC, Clang), **macOS** auf Apple Silicon und x86-64 (Apple Clang) sowie **Windows x86-64** (Visual Studio 2019, MinGW-w64 GCC) ab.[7]

Die CPU-Erkennung zur Laufzeit wählt jeweils die schnellste unterstützte SIMD-Implementierung aus: **SSE2, SSSE3, SSE4.1, AVX2 und AVX-512** unter x86-64 sowie **Neon** (einschließlich RDM, DotProd, I8MM), **SVE** und **SVE2** unter AArch64.[7] Die Dokumentation empfiehlt Systeme mit vielen Prozessorkernen sowie AVX2 oder Neon und weist darauf hin, dass die Presets MRS bis M0 je nach Auflösung, Lookahead und Parallelisierungsgrad (`--lp`, 0 bis 6) selbst bei kurzen Videoclips mehr als 1 GB Arbeitsspeicher beanspruchen können.[7]

Der Encoder steht unter der **BSD 3-Clause Clear License** (Copyright 2021, Alliance for Open Media), welche die kommerzielle Weiterverbreitung unter Einhaltung von Hinweispflichten gestattet, innerhalb des BSD-Lizenztextes selbst jedoch ausdrücklich **keinerlei ausdrückliche oder stillschweigende Patentlizenz** gewährt; die README-Datei des Repositorys verweist auf die Kopplung mit der **Alliance for Open Media Patent License 1.0**.[5][6]

## Repository-Aktivität und unbestätigte Angaben

Mit Stand vom 26. Dezember 2026 verzeichnete der GitHub-API-Snapshot für `AOMediaCodec/SVT-AV2` **250 Sterne**, **18 Forks**, **14 Watcher** und **27 offene Issues** (erstellt am 26. März 2026; Hauptsprache C).[2] In der Datei `README.md` wird darauf hingewiesen, dass das Projekt derzeit höchstens 10 Pull Requests gleichzeitig offen hält und sorgfältig geprüfte KI-gestützte Beiträge gemäß den Richtlinien von AOMedia begrüßt.[5]

Bis zum 26. Dezember 2026 wurden noch **keine unabhängigen Benchmarks zur BD-Rate-Kompressionseffizienz oder Kodierungsgeschwindigkeit** veröffentlicht, die SVT-AV2 `v0.1` mit SVT-AV1 oder `libavm` vergleichen (Phoronix merkte an, dass erste CPU-Tests am 25. Dezember gerade erst anliefen); ebenso bleiben **Zeitpläne für die Markteinführung kommerzieller Hardware-AV2-Decoder** in den zitierten Quellen unbestätigt.[5][10]

## Häufig gestellte Fragen

### Worin unterscheidet sich SVT-AV2 von SVT-AV1 und wann wurde die AV2-Spezifikation veröffentlicht?

SVT-AV2 zielt auf den neueren Videocodec AV2 von AOMedia ab und nutzt dabei die mit SVT-AV1 eingeführte multithreadfähige SVT-Architektur weiter. AOMedia veröffentlichte die AV2-Spezifikation v1.0.0 sowie die zugehörige Referenzsoftware am 28. Mai 2026. [5][8]

### Was hat sich in der ersten offiziellen Version SVT-AV2 v0.1 geändert?

SVT-AV2 v0.1 (getaggt am 22. Dezember 2026) erweiterte den maximalen q-Bereich bei Ein-Pass-VBR für große Überschreitungen (#609), optimierte die CCTX- und IST-Transformationen (#612), ergänzte eine bikubische Gradienteninterpolation mit hoher Bittiefe für Arm Neon (#611), benannte PATENTS.md aus avm in PATENTS um (#610) und behob Probleme beim CI-Checkout von Fork-Pull-Requests (#613). [4]

### Darf SVT-AV2 in kommerzielle Streaming-Software eingebunden werden?

Ja, gemäß den Bedingungen der BSD 3-Clause Clear License (sowie der in der README genannten AOMedia Patent License 1.0), sofern Urheberrechts- und Haftungsausschlusshinweise erhalten bleiben. Zu beachten ist, dass es sich bei v0.1 um eine frühe Version handelt, deren CLI-Optionen, Ausgaben und API sich zwischen einzelnen Commits ändern können. [5][6]

### Wie lauten die Namen der Bibliothek und des Kommandozeilenprogramms von SVT-AV2?

Sowohl die Encoder-Bibliothek als auch die ausführbare Kommandozeilendatei tragen den Namen svtav2. [1][5]

### Welche Plattformen, CPUs und Funktionen werden in v0.1 unterstützt oder fehlen noch?

SVT-AV2 lässt sich auf 64-Bit-Systemen unter Linux, macOS und Windows mit SIMD-Unterstützung für x86-64 (bis AVX-512, erfordert NASM) und AArch64 (Neon, SVE, SVE2) kompilieren. Random-Access-Kodierung (VOD) mit 8/10 Bit sowie Multi-View-Streams mit 2 bis 4 Ansichten funktionieren bereits, während Filmkornsynthese, HDR-Metadaten, verlustfreie Kodierung, Segmentierung, Echtzeitmodus sowie eine Upstream-Integration in FFmpeg oder HandBrake noch nicht enthalten sind. [5][7]

## Zitierfähige Sätze

- SVT-AV2 v0.1 (Commit 3864e44, getaggt am 22. Dezember 2026 und veröffentlicht am 25. Dezember 2026) ist die erste offizielle Version des AV2-Software-Encoders der AOMedia SIWG. [3][4]
- AOMedia veröffentlichte die AV2-Spezifikation v1.0.0 und den Referenzcode libavm am 28. Mai 2026. [8]
- SVT-AV2 wird unter der BSD 3-Clause Clear License (die Patentgewährungen ausschließt) in Verbindung mit der in der README referenzierten AOMedia Patent License 1.0 vertrieben. [5][6]
- Mit Stand vom 26. Dezember 2026 verzeichnete AOMediaCodec/SVT-AV2 auf GitHub 250 Sterne, 18 Forks und 27 offene Issues; unabhängige BD-Rate- und Geschwindigkeits-Benchmarks sind weiterhin unbestätigt. [2][10]

## Zeitleiste

- 2020-08: Das Vorgängerprojekt SVT-AV1 wird von der AOMedia Software Implementation Working Group übernommen. [5]
- 2026-03-26: Das GitHub-Repository AOMediaCodec/SVT-AV2 wird erstellt. [2]
- 2026-05-28: AOMedia veröffentlicht die AV2 Bitstream & Decoding Process Specification v1.0.0 sowie den AVM-Referenzcode. [8]
- 2026-12-19: Phoronix berichtet über die frühe öffentliche Verfügbarkeit von SVT-AV2 beim Release Candidate v0.1-rc2. [11]
- 2026-12-22: SVT-AV2 v0.1 (Commit 3864e44) wird als erste offizielle Version getaggt. [3]
- 2026-12-25: SVT-AV2 v0.1 wird unter GitHub Releases veröffentlicht (01:19 UTC) und von Phoronix aufgegriffen. [4][10]

## Quellen

1. AOMediaCodec/SVT-AV2 GitHub Repository. GitHub / Alliance for Open Media. https://github.com/AOMediaCodec/SVT-AV2 (geprüft 2026-12-26; tier 3: official site)
2. AOMediaCodec/SVT-AV2 GitHub REST API Metadata. GitHub. https://api.github.com/repos/AOMediaCodec/SVT-AV2 (geprüft 2026-12-26; tier 3: official site)
3. SVT-AV2 Release [v0.1] - 2026-12-22. GitHub / Alliance for Open Media. veröffentlicht 2026-12-22. https://github.com/AOMediaCodec/SVT-AV2/releases/tag/v0.1 (geprüft 2026-12-26; tier 3: official site)
4. SVT-AV2 v0.1 Release JSON (GitHub API). GitHub. veröffentlicht 2026-12-25. https://api.github.com/repos/AOMediaCodec/SVT-AV2/releases/tags/v0.1 (geprüft 2026-12-26; tier 3: official site)
5. SVT-AV2 README.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/README.md (geprüft 2026-12-26; tier 3: official site)
6. SVT-AV2 LICENSE.md (BSD 3-Clause Clear License). GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/LICENSE.md (geprüft 2026-12-26; tier 3: official site)
7. SVT-AV2 System-Requirements.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/Docs/System-Requirements.md (geprüft 2026-12-26; tier 3: official site)
8. AV2 Specification v1.0.0. Alliance for Open Media. veröffentlicht 2026-05-28. https://av2.aomedia.org/ (geprüft 2026-12-26; tier 3: official site)
9. Alliance for Open Media Official Website. Alliance for Open Media. https://aomedia.org/ (geprüft 2026-12-26; tier 3: official site)
10. SVT-AV2 v0.1 Tagged As First Official Release. Phoronix. veröffentlicht 2026-12-25. https://www.phoronix.com/news/SVT-AV2-0.1 (geprüft 2026-12-26; tier 2: academic or news)
11. SVT-AV2 Available For Testing As First Open-Source AV2 Encoder. Phoronix. veröffentlicht 2026-12-19. https://www.phoronix.com/news/SVT-AV2-Available (geprüft 2026-12-26; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "SVT-AV2 (Scalable Video Technology for AV2)." Version c2bea80b, 2026-12-26. https://mimirwiki.com/de/wiki/svt-av2
---

Canonical page: [https://mimirwiki.com/de/wiki/svt-av2](https://mimirwiki.com/de/wiki/svt-av2)
