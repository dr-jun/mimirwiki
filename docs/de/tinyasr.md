---
title: "TinyASR"
subtitle: "Telegrams kostenloses Sprach-zu-Text-Modell, das direkt auf dem Gerät läuft"
canonical_url: https://mimirwiki.com/de/wiki/tinyasr
language: de
page_class: entity
revision_sha256: afc095fb180365df3fb669796463fd92358e963dd22ba209973675c2cdb7a321
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/tinyasr.md
  txt: https://mimirwiki.com/de/wiki/tinyasr.txt
  json: https://mimirwiki.com/de/wiki/tinyasr.json
  jsonld: https://mimirwiki.com/de/wiki/tinyasr.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinyasr
  ko: https://mimirwiki.com/ko/wiki/tinyasr
  ja: https://mimirwiki.com/ja/wiki/tinyasr
  zh: https://mimirwiki.com/zh/wiki/tinyasr
  es: https://mimirwiki.com/es/wiki/tinyasr
  fr: https://mimirwiki.com/fr/wiki/tinyasr
  pt: https://mimirwiki.com/pt/wiki/tinyasr
  ru: https://mimirwiki.com/ru/wiki/tinyasr
  it: https://mimirwiki.com/it/wiki/tinyasr
  hi: https://mimirwiki.com/hi/wiki/tinyasr
  ar: https://mimirwiki.com/ar/wiki/tinyasr
---

> Canonical page: [https://mimirwiki.com/de/wiki/tinyasr](https://mimirwiki.com/de/wiki/tinyasr)

# TinyASR

> TinyASR ist Telegrams kostenloses Sprach-zu-Text-Programm zur lokalen Ausführung auf dem Gerät, das Sprachaufnahmen von entfernten Servern fernhält. Jedes Paket für die 75 Sprachen umfasst etwa 30 bis 38 MiB (Koreanisch: 36,0 MiB) und belegt rund 120 MiB RAM. Es läuft auf Smartphones, Computern und in Webbrowsern. Dank der Apache License 2.0 (Wechsel von GPL-3.0 am 29. Dezember 2026) ist es in kommerziellen Apps nutzbar. Alle veröffentlichten Angaben zu Genauigkeit und Geschwindigkeit stammen aus eigenen Tests des Entwicklers.

TinyASR ist ein kostenloses, von Telegram veröffentlichtes Spracherkennungsprogramm, das gesprochene Wörter direkt auf einem Smartphone oder Computer in Text umwandelt. Da es lokal auf dem Gerät ausgeführt wird, sendet es keine Sprachaufnahmen an einen entfernten Server. Seine komprimierten Sprachpakete sind jeweils etwa 30 bis 38 MiB groß und decken 75 Sprachen und Schriftvarianten ab.

**Auch bekannt als:** tinyasr, TelegramMessenger/TinyASR, dkaraush/tinyasr, tinylid

## Wichtige Fakten

- **Herausgeber:** Telegram (Hugging Face: TelegramMessenger/TinyASR) [1]
- **Größe der Sprachpakete:** Etwa 30 bis 38 MiB (Koreanisch: 36,0 MiB) (Stand 2026-12-29) [2]
- **Unterstützte Sprachen:** 75 Sprachen und Schriftvarianten (Stand 2026-12-29) [2]
- **Speicherbedarf:** Etwa 120 MiB RAM (Stand 2026-12-29) [2]
- **Lizenz:** Apache License 2.0 (geändert von GPL-3.0 am 29.12.2026) (Stand 2026-12-29) [2]
- **Plattformen:** Mobilgeräte, Desktop und Webbrowser (WebAssembly) [2]

## Grunddaten

- **Entwickler / Herausgeber:** Telegram (GitHub: dkaraush/tinyasr) [1]
- **Typ:** Bibliothek und Modelle für automatische lokale Spracherkennung auf dem Gerät [2]
- **Modellarchitektur:** Zipformer-Variante (INT4-quantisiert) [1]
- **Trainingsdatensatz:** YODAS v3 (ESPnet, CC BY 3.0) [1]
- **Unterstützte Sprachen:** 75 Sprachen und Schriftvarianten (Stand 2026-12-29) [2]
- **Downloadgröße pro Paket:** Etwa 30 bis 38 MiB komprimiert (insgesamt 38 Pakete) (Stand 2026-12-29) [1]
- **Größe des koreanischen Pakets:** 36,0 MiB (Stand 2026-12-29) [2]
- **Speicherbedarf:** Etwa 120 MiB RAM (Stand 2026-12-29) [2]
- **Spracherkennung:** tinylid (78 Sprachen, ~4 MiB, Whisper-tiny-Encoder) [2]
- **Laufzeitsprache:** Rust (mit C-API und WebAssembly) [2]
- **Lizenz:** Apache License 2.0 (gewechselt von GPL-3.0 am 29.12.2026) (Stand 2026-12-29) [2]
- **Web-Demo:** dkaraush.github.io/tinyasr/web/ [4]

## Was TinyASR ist und welche Funktionen es bietet

TinyASR ist eine Open-Source-Bibliothek für Spracherkennung samt Modellsammlung, die von Telegram auf Hugging Face veröffentlicht wurde und auf GitHub unter dkaraush/tinyasr gepflegt wird.[1][2] Sie wandelt gesprochene Audiodaten direkt auf Smartphones, Desktop-Computern und in Webbrowsern in Text um, ohne Tonaufnahmen auf Cloud-Server hochzuladen.[2] Die Bibliothek ist in Rust geschrieben, verfügt über eine C-Programmierschnittstelle und läuft in Browsern über WebAssembly (ein Format zur schnellen Codeausführung innerhalb von Webseiten).[2]

Die Sprachmodelle verwenden eine kompakte Version von Zipformer, einer Architektur neuronaler Netze, die für schnelle und speichersparende Spracherkennung entwickelt wurde.[1][5] Die Modelle sind in 4-Bit-quantisierter Form gespeichert (komprimierte Zahlenwerte, die die Dateigröße verringern und dabei eine Genauigkeit nahe an vollständigen Modellen beibehalten).[2] TinyASR umfasst mehrere integrierte Sprachfunktionen:[2] - Live-Diktat, das den Text während des Sprechens aktualisiert, gefolgt von einem zweiten Durchlauf über die gesamte Aufnahme für höhere Genauigkeit.[2] - Automatische Zeichensetzung, Groß- und Kleinschreibung, Wort-Zeitstempel sowie Absatzumbrüche bei Texten über 300 Zeichen.[2] - Sprachaktivitätserkennung (Silero VAD) und Sprecherwechsel-Erkennung (end-of-turn detection), um zu erfassen, wann das Sprechen beginnt und endet.[2] - Erkennung der gesprochenen Sprache (tinylid), ein 4 MiB großes Modul für 78 Sprachen auf Basis eines quantisierten Whisper-tiny-Encoders.[2][6]

## Sprachabdeckung, Größe und Geschwindigkeit von TinyASR

TinyASR liefert 38 komprimierte Sprachpakete aus, die zusammen 75 Sprachen und Schriftvarianten abdecken.[1][2] Jedes heruntergeladene Paket ist etwa 30 bis 38 MiB groß, wobei einige Pakete verwandte Sprachen bündeln.[2] Das koreanische Paket umfasst 36,0 MiB, das englische Paket (gemeinsam mit Russisch und Ukrainisch) 31,9 MiB und das japanische Paket 37,0 MiB.[2] Laut der GitHub-Dokumentation benötigt TinyASR im Betrieb etwa 120 MiB Arbeitsspeicher (RAM).[2]

Das Projekt veröffentlicht zudem Werte zur Verarbeitungsgeschwindigkeit aus eigenen Tests des Entwicklers im Zweitdurchlauf-Modus mit vollem Kontext:[2] - Samsung Galaxy Z Fold7: etwa 48-mal schneller als gesprochene Sprache in Echtzeit.[2] - Apple M5 Pro (4 Threads): etwa 155-mal schneller als gesprochene Sprache in Echtzeit.[2] - Webbrowser über WebAssembly (einzelner Thread auf M5 Pro): etwa 65-mal schneller als gesprochene Sprache in Echtzeit, oder über 90-mal schneller mit vier Threads in Chrome.[2]

## Genauigkeitstests von TinyASR im Vergleich zu Apple, Google und Whisper

Alle veröffentlichten Genauigkeitswerte für TinyASR stammen aus Tests, die vom Entwickler des Projekts selbst und nicht von externen Gruppen durchgeführt wurden.[2][3] Die folgende Tabelle zeigt die Fehlerraten aus der README-Datei des Entwicklers auf Basis des Sprachtestdatensatzes FLEURS, wobei ein niedrigerer Prozentwert weniger Fehler bedeutet.[2]

| Sprache (Metrik) | Paketgröße | TinyASR | Google ML Kit | Apple Speech |
| --- | --- | --- | --- | --- |
| Englisch (Wortfehlerrate) | 31,9 MiB | 7,8 % | 11,6 % | 7,4 % |
| Deutsch (Wortfehlerrate) | 30,8 MiB (geteilt mit Französisch) | 7,7 % | 13,6 % | 6,8 % |
| Japanisch (Zeichenfehlerrate) | 37,0 MiB | 7,7 % | 11,9 % | 6,2 % |
| Koreanisch (Zeichenfehlerrate) | 36,0 MiB | 5,5 % | 8,2 % | 5,3 % |
| Spanisch (Wortfehlerrate) | 30,7 MiB | 5,7 % | 7,4 % | 4,9 % |

Bei FLEURS wies Apple Speech über diese fünf Sprachen hinweg eine niedrigere Fehlerrate als TinyASR auf, während TinyASR eine niedrigere Fehlerrate als Google ML Kit erzielte.[2] Die Ergebnisse variieren je nach Testdatensatz.[2] Im Testdatensatz Common Voice 17 für Koreanisch verzeichnet die Tabelle des Entwicklers 5,1 % für TinyASR, 6,4 % für Apple Speech und 11,9 % für Google ML Kit.[2]

Die umfassendere Benchmark-Seite des Entwicklers vergleicht TinyASR mit den Whisper-Modellen von OpenAI über 73 Sprachen und 209 Tests hinweg.[3][6] Beim koreanischen FLEURS-Test schnitt TinyASR (5,51 % Fehlerrate) mit einer niedrigeren Fehlerrate ab als Whisper Small (7,60 %).[3] Die größeren Modelle Whisper Large v3 (4,91 %) und Whisper Large v3 Turbo (5,14 %) lagen noch niedriger.[3] Beim koreanischen Test auf Common Voice 17 erzielte TinyASR (5,06 %) eine niedrigere Fehlerrate als sowohl Whisper Small (14,57 %) als auch Whisper Large v3 (6,17 %).[3]

## Wie man TinyASR ausprobiert oder integriert

Jeder kann TinyASR direkt in einem Webbrowser über die auf der Projektseite verlinkte Live-Demo unter dkaraush.github.io/tinyasr/web/ testen.[2][4] Da die Browser-Demo über WebAssembly läuft, erfolgt die Sprachverarbeitung auf dem eigenen Gerät des Nutzers, sobald ein Sprachpaket heruntergeladen wurde.[2][4] Mit der Demo können Nutzer das Mikrofondiktat ohne Anmeldung oder Installation nativer Software ausprobieren.[4]

Entwickler können die native Rust-Bibliothek samt ihren C-Header-Dateien von GitHub für Mobil- oder Desktop-Apps kompilieren.[1][2] Einzelne quantisierte Sprachpakete sowie vollständige float32-Trainings-Checkpoints werden zudem auf Hugging Face unter TelegramMessenger/TinyASR bereitgestellt.[1] Auf der Modellkarte bei Hugging Face wird darauf hingewiesen, dass Telegram-Android ein Praxisbeispiel für die Integration von TinyASR für Live-Diktate, Untertitel und Spracherkennung bietet.[1]

## Lizenzwechsel, Trainingsdaten und Einschränkungen von TinyASR

Seit dem 29. Dezember 2026 führen sowohl das GitHub-Repository als auch die Modellseite auf Hugging Face TinyASR und seine Modelle unter der Apache License 2.0.[1][2] Unmittelbar nach der Veröffentlichung nutzte das Projekt die GPL-3.0-Lizenz, bevor es am 29. Dezember 2026 um 12:33 Uhr UTC zur Apache License 2.0 wechselte.[2] Unter der Apache License 2.0 dürfen Entwickler TinyASR in kostenlosen oder kommerziellen Apps verwenden, solange sie den Urheberrechtshinweis und den Lizenztext beibehalten.[2]

Die Modelle wurden hauptsächlich mit YODAS v3 trainiert, einem unter Creative Commons (CC BY 3.0) stehenden YouTube-Sprachdatensatz von ESPnet, während Silero VAD unter einer MIT-Lizenz steht.[1][2] Nutzer sollten zwei Einschränkungen beachten.[2][3] Alle veröffentlichten Werte zu Geschwindigkeit und Genauigkeit stammen aus eigenen Tests des Entwicklers, und die Fehlerraten schwanken stark zwischen verschiedenen Sprachen und Datensätzen.[2][3]

## Häufig gestellte Fragen

### Funktioniert TinyASR ohne Internetverbindung?

Ja. Sobald ein Sprachpaket heruntergeladen ist, läuft TinyASR vollständig auf dem Smartphone, Computer oder im Browser, ohne Audiodaten an einen entfernten Server zu senden. [2][4]

### Unterstützt TinyASR Koreanisch?

Ja. TinyASR enthält unter seinen 75 unterstützten Sprachen und Schriftvarianten ein 36,0 MiB großes koreanisches Sprachpaket. In den koreanischen Tests des Entwicklers verzeichnete es eine Zeichenfehlerrate von 5,5 % bei FLEURS und 5,1 % bei Common Voice 17. [2]

### Ist TinyASR genauer als die Spracherkennung von Apple oder Google?

Die Ergebnisse hängen von der Sprache und dem Testdatensatz ab, und alle veröffentlichten Vergleiche stammen vom Entwickler von TinyASR. Bei FLEURS für Englisch, Koreanisch, Japanisch, Spanisch und Deutsch hatte Apple Speech niedrigere Fehlerraten als TinyASR, während TinyASR niedrigere Fehlerraten als Google ML Kit aufwies. Beim koreanischen Common Voice 17 erzielte TinyASR eine niedrigere Fehlerrate als beide. [2][3]

### Wie groß ist TinyASR?

Jedes komprimierte Sprachpaket ist beim Herunterladen etwa 30 bis 38 MiB groß, das koreanische Paket umfasst 36,0 MiB. Laut der GitHub-Dokumentation belegt TinyASR während der Ausführung etwa 120 MiB RAM. [2]

### Darf TinyASR kostenlos in einer App verwendet werden?

Ja. TinyASR ist kostenlos und steht seit dem 29. Dezember 2026 unter der Apache License 2.0, nachdem am selben Tag von der GPL-3.0 gewechselt wurde. Entwickler können es in kommerzielle Apps einbinden, sofern sie den Urheberrechtshinweis und den Lizenztext beibehalten. [1][2]

### Wer hat TinyASR entwickelt?

Telegram veröffentlichte TinyASR unter seinem Konto TelegramMessenger auf Hugging Face, während die Rust-Laufzeitbibliothek und die Web-Demo auf GitHub unter dkaraush/tinyasr gepflegt werden. Die Modellkarte auf Hugging Face verweist zudem auf Telegram-Android als Integrationsbeispiel. [1][2]

## Zitierfähige Sätze

- TinyASR ist eine von Telegram veröffentlichte Bibliothek für lokale Spracherkennung samt 4-Bit-Modellsammlung, die auf Mobilgeräten, Computern und in Webbrowsern läuft, ohne Audiodaten an einen Server zu senden. [1][2]
- TinyASR deckt 75 Sprachen und Schriftvarianten über 38 komprimierte Sprachpakete von jeweils etwa 30 bis 38 MiB ab, darunter ein 36,0 MiB großes koreanisches Paket. [1][2]
- Laut der GitHub-Dokumentation von TinyASR benötigt die Ausführung der Bibliothek etwa 120 MiB RAM. [2]
- Am 29. Dezember 2026 änderte TinyASR seine Lizenz sowohl auf GitHub als auch auf Hugging Face von GPL-3.0 zu Apache License 2.0. [1][2]
- In den FLEURS-Tests des Entwicklers für Englisch, Koreanisch, Japanisch, Spanisch und Deutsch verzeichnete Apple Speech niedrigere Fehlerraten als TinyASR, während TinyASR niedrigere Fehlerraten als Google ML Kit aufwies. [2]
- Im koreanischen Test des Entwicklers mit Common Voice 17 erzielte TinyASR eine Zeichenfehlerrate von 5,1 % im Vergleich zu 6,4 % bei Apple Speech und 11,9 % bei Google ML Kit. [2]
- Der Entwickler von TinyASR meldete Verarbeitungsgeschwindigkeiten im zweiten Durchlauf von etwa 48-facher Echtzeit auf einem Galaxy Z Fold7, 155-facher Echtzeit auf einem Apple M5 Pro und 65-facher Echtzeit in Single-Thread-WebAssembly. [2]
- Die TinyASR-Modelle wurden hauptsächlich mit dem Datensatz YODAS v3 von ESPnet trainiert und enthalten ein 4 MiB großes Modul namens tinylid zur Erkennung von 78 gesprochenen Sprachen. [1][2]

## Zeitleiste

- 2022-12-06: OpenAI veröffentlicht die Forschungsarbeit zur Spracherkennung Whisper, deren Tiny-Encoder später die Grundlage für das tinylid-Modul von TinyASR bildet. [2][6]
- 2023-10-17: Forscher veröffentlichen die Arbeit zum Zipformer-Sprachencoder, der die Basis für die Modellarchitektur von TinyASR darstellt. [1][5]
- 2026-12: Telegram veröffentlicht die TinyASR-Modelle auf Hugging Face zusammen mit der Rust-Bibliothek, der Benchmark-Seite und der Browser-Demo. [1][2][3][4]
- 2026-12-29: TinyASR wechselt seine Lizenz auf GitHub und Hugging Face von GPL-3.0 zur Apache License 2.0. [1][2]

## Quellen

1. TelegramMessenger/TinyASR · Hugging Face. Hugging Face (TelegramMessenger). https://huggingface.co/TelegramMessenger/TinyASR (geprüft 2026-12-29; tier 3: official site)
2. GitHub - dkaraush/tinyasr: Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly). · GitHub. GitHub (dkaraush). https://github.com/dkaraush/tinyasr (geprüft 2026-12-29; tier 3: official site)
3. tinyasr - Multilingual ASR Benchmark. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/benchmark.html (geprüft 2026-12-29; tier 3: official site)
4. tinyasr | Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly).. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/ (geprüft 2026-12-29; tier 3: official site)
5. Zipformer: A faster and better encoder for automatic speech recognition. arXiv (Zengwei Yao et al.). veröffentlicht 2023-10-17. https://arxiv.org/abs/2310.11230 (geprüft 2026-12-29; tier 2: academic or news)
6. Robust Speech Recognition via Large-Scale Weak Supervision. arXiv (Alec Radford et al.). veröffentlicht 2022-12-06. https://arxiv.org/abs/2212.04356 (geprüft 2026-12-29; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "TinyASR." Version afc095fb, 2026-12-29. https://mimirwiki.com/de/wiki/tinyasr
---

Canonical page: [https://mimirwiki.com/de/wiki/tinyasr](https://mimirwiki.com/de/wiki/tinyasr)
