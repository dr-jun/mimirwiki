---
title: "Cohere Transcribe 2"
subtitle: "Modellfamilie von Cohere zur automatischen Spracherkennung mit offenen Modellgewichten unter Apache 2.0 und Zeitstempeln auf Wortebene"
canonical_url: https://mimirwiki.com/de/wiki/cohere-transcribe-2
language: de
page_class: entity
revision_sha256: 47a586410d5ba84fc38682bd82c43c1dcb3c31a7a42d39adfc0f2b46f7f15b84
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/cohere-transcribe-2.md
  txt: https://mimirwiki.com/de/wiki/cohere-transcribe-2.txt
  json: https://mimirwiki.com/de/wiki/cohere-transcribe-2.json
  jsonld: https://mimirwiki.com/de/wiki/cohere-transcribe-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cohere-transcribe-2
  ko: https://mimirwiki.com/ko/wiki/cohere-transcribe-2
  ja: https://mimirwiki.com/ja/wiki/cohere-transcribe-2
  zh: https://mimirwiki.com/zh/wiki/cohere-transcribe-2
  es: https://mimirwiki.com/es/wiki/cohere-transcribe-2
  fr: https://mimirwiki.com/fr/wiki/cohere-transcribe-2
  pt: https://mimirwiki.com/pt/wiki/cohere-transcribe-2
  ru: https://mimirwiki.com/ru/wiki/cohere-transcribe-2
  it: https://mimirwiki.com/it/wiki/cohere-transcribe-2
  hi: https://mimirwiki.com/hi/wiki/cohere-transcribe-2
  ar: https://mimirwiki.com/ar/wiki/cohere-transcribe-2
---

> Canonical page: [https://mimirwiki.com/de/wiki/cohere-transcribe-2](https://mimirwiki.com/de/wiki/cohere-transcribe-2)

# Cohere Transcribe 2

> Cohere veröffentlichte Transcribe 2 am 7. Dezember 2026 unter Apache 2.0 in zwei Größen: mit 2 Milliarden Parametern (cohere-transcribe-2.0) und als Nano-Modell mit 450 Millionen Parametern (cohere-transcribe-2.0-nano). Beide Modelle transkribieren 14 Sprachen einschließlich Koreanisch, erzeugen im selben Encoder-Durchlauf Zeitstempel auf Wortebene mit 10 ms Auflösung und bieten einen wortgetreuen sowie einen bereinigten Transkriptionsmodus. Cohere gibt für Englisch eine Wortfehlerrate (WER) von 4,39 % für das Basismodell und 5,22 % für Nano an.

Cohere Transcribe 2 ist eine Modellfamilie zur automatischen Spracherkennung (ASR) mit offenen Modellgewichten, die Cohere am 7. Dezember 2026 unter der Apache-2.0-Lizenz veröffentlichte. Sie umfasst ein Basismodell mit 2 Milliarden Parametern (cohere-transcribe-2.0) und ein kompaktes Modell mit 450 Millionen Parametern (cohere-transcribe-2.0-nano). Beide unterstützen 14 Sprachen, darunter Koreanisch, sowie automatische Spracherkennung zur Bestimmung der gesprochenen Sprache und Zeitstempel…

**Auch bekannt als:** cohere-transcribe-2.0, Cohere Transcribe 2 Nano, cohere-transcribe-2.0-nano

## Wichtige Fakten

- **Veröffentlichungsdatum:** 2026-12-07 [1]
- **Modellgrößen:** 2 Mrd. (Basismodell) und 450 Mio. (Nano) [3]
- **Lizenz:** Apache 2.0 [3]
- **Unterstützte Sprachen:** 14 Sprachen (einschließlich Koreanisch) [3]
- **Angegebene Wortfehlerrate für Englisch:** 4,39 % (Basismodell) / 5,22 % (Nano) [1]

## Grunddaten

- **Entwickler:** Cohere / Cohere Labs [5]
- **Veröffentlichungsdatum:** 2026-12-07 [1]
- **Modell-IDs:** cohere-transcribe-2.0, cohere-transcribe-2.0-nano [3]
- **Parameteranzahl:** 2 Mrd. (Basismodell), 450 Mio. (Nano, in der Kurzfassung des Fachartikels ca. 0,5 Mrd.) [3]
- **Lizenz:** Apache 2.0 (offene Modellgewichte und API-Zugang) [3]
- **Sprachen:** 14 Sprachen (EN, KO, JA, ZH, AR, 9 europäische Sprachen bzw. VI) [3]
- **Zeitstempelauflösung:** 10 ms auf Wortebene (ohne separates Modell zur zeitlichen Zuordnung) [7]
- **Maximale Dateigröße der API:** 25 MB (FLAC, MP3, MPEG, MPGA, OGG, WAV) [3]

## Modelle und Lizenzierung von Cohere Transcribe 2

Cohere veröffentlichte Cohere Transcribe 2 am 7. Dezember 2026 und stellte die Modellgewichte auf Hugging Face unter der Apache-2.0-Lizenz bereit. Daneben bietet Cohere einen gehosteten API-Zugang über den Endpunkt Audio Transcriptions sowie dedizierte Bereitstellungen über Model Vault an.[1][3][4][5][6] Die Familie besteht aus zwei Modellen mit Audioeingabe und Textausgabe, die dasselbe API-Schema verwenden. `cohere-transcribe-2.0` (2 Milliarden Parameter) ist auf präzise Transkription von Besprechungen und Medieninhalten sowie von Aufnahmen mit Störgeräuschen oder größerem Mikrofonabstand ausgelegt. `cohere-transcribe-2.0-nano` (450 Millionen Parameter, in der Kurzfassung des Fachartikels auf 0,5 Milliarden gerundet) ist für Laptops, Mobiltelefone, Edge-Geräte und Anwendungen mit hohem Durchsatz vorgesehen.[2][3][7]

## Funktionen, Sprachen und Einschränkungen von Cohere Transcribe 2

Cohere Transcribe 2 und Transcribe 2 Nano unterstützen jeweils 14 Sprachen: Englisch, Französisch, Deutsch, Italienisch, Spanisch, Portugiesisch, Griechisch, Niederländisch, Polnisch, Mandarin-Chinesisch, Japanisch, Koreanisch, Vietnamesisch und Arabisch.[3] Die API akzeptiert Audiodateien in den Formaten FLAC, MP3, MPEG, MPGA, OGG und WAV mit einer Größe von bis zu 25 MB.[3]

Gegenüber dem Modell der ersten Generation `cohere-transcribe-03-2026` kommen Zeitstempel für Anfang und Ende jedes Worts mit einer Auflösung von 10 ms hinzu. Sie entstehen direkt im selben Encoder-Durchlauf, ohne ein separates Modell zur zeitlichen Zuordnung. Weitere Neuerungen sind die automatische Erkennung der gesprochenen Sprache (`language=auto`) und die wählbaren Transkriptionsmodi `verbatim` und `clean`, die entweder Unflüssigkeiten der gesprochenen Sprache beibehalten oder Füllwörter entfernen.[2][7] Die Ausgabeköpfe des Encoders für Zeitstempel ermöglichen zudem eine eigenständige zeitliche Zuordnung eines vorgegebenen Transkripts zum Audio (Forced Alignment).[7] Laut offizieller Dokumentation von Cohere sind die Transcribe-Modelle auf die Umwandlung von Sprache in Text spezialisiert und bieten weder Sprecherdiarisierung noch Sprachübersetzung.[3]

## Von Cohere veröffentlichte Benchmark-Ergebnisse und Durchsatzwerte für Transcribe 2

Laut Coheres Blogbeitrag und technischem Bericht zur Veröffentlichung vom 7. Dezember 2026 erreichte `cohere-transcribe-2.0` auf sieben öffentlichen englischsprachigen Datensätzen des Hugging Face Open ASR Leaderboard eine durchschnittliche Wortfehlerrate (WER) von 4,39 %. Gegenüber `cohere-transcribe-03-2026` (6,26 % WER) entspricht das einem Rückgang um 1,87 Prozentpunkte beziehungsweise 30 % weniger Fehlern.[1][2] Für `cohere-transcribe-2.0-nano` gab Cohere bei etwa einem Viertel der Parameterzahl eine Wortfehlerrate von 5,22 % für Englisch an.[1][2]

Für sechs europäische Sprachen im Open ASR Leaderboard meldete Cohere eine durchschnittliche Wortfehlerrate von 2,55 % für das Modell mit 2 Milliarden Parametern und von 3,77 % für Nano. Auf FLEURS erreichte das Modell mit 2 Milliarden Parametern über 14 Sprachen hinweg im Mittel 2,99 %.[1] Durch die gebündelte Verarbeitung von Audioframes im Encoder mit vLLM erzielte Cohere laut technischem Fachartikel einen vier- bis siebenfachen Durchsatz gegenüber konkurrierenden offenen ASR-Modellen mit Zeitstempeln auf Wortebene.[7] Da sich die Bewertungsmetriken je nach Sprache unterscheiden, lassen sich die englischen Wortfehlerraten nicht unmittelbar auf die Genauigkeit koreanischer Transkriptionen übertragen.[1][3]

## Unbestätigte Aspekte von Cohere Transcribe 2 (Stand Dezember 2026)

Mit Stand vom 8. Dezember 2026 stammen alle veröffentlichten Kennzahlen zur Genauigkeit, zur zeitlichen Zuordnung vorgegebener Transkripte (Forced Alignment, FA-Bench) und zum Durchsatz mit vLLM aus Coheres eigenen Veröffentlichungsunterlagen und dem technischen Bericht des Unternehmens.[1][7] Unbestätigt bleiben die unabhängige Reproduktion der Ergebnisse durch Dritte, die Genauigkeit koreanischer Transkriptionen im praktischen Einsatz mit unterschiedlichen Mikrofonen und in verschiedenen Anwendungsbereichen sowie die auf konkreten Endgeräten gemessene Latenz von Transcribe 2 Nano.[1][7]

## Häufig gestellte Fragen

### Worin unterscheiden sich Cohere Transcribe 2 und Transcribe 2 Nano?

Cohere Transcribe 2 (cohere-transcribe-2.0) hat 2 Milliarden Parameter und ist auf höchstmögliche Genauigkeit ausgelegt (angegebene Wortfehlerrate für Englisch: 4,39 %). Transcribe 2 Nano (cohere-transcribe-2.0-nano) hat 450 Millionen Parameter (angegebene Wortfehlerrate für Englisch: 5,22 %) und ist für Laptops, Mobiltelefone, Edge-Geräte und Anwendungen mit hohem Verarbeitungsvolumen vorgesehen. Beide unterstützen dieselben 14 Sprachen und bieten dieselben Zeitstempelfunktionen. [1][2][3]

### Unterstützt Cohere Transcribe 2 Koreanisch und Zeitstempel auf Wortebene?

Ja. Sowohl das Modell mit 2 Milliarden Parametern als auch Nano unterstützen 14 Sprachen einschließlich Koreanisch, erkennen die gesprochene Sprache automatisch und erzeugen im selben Encoder-Durchlauf Zeitstempel für Wortanfang und Wortende mit einer Auflösung von 10 ms. [2][3][7]

### Unterstützt Cohere Transcribe 2 Sprecherdiarisierung oder Sprachübersetzung?

Nein. Laut offizieller Dokumentation von Cohere sind die Transcribe-Modelle auf automatische Spracherkennung spezialisiert und bieten weder Sprecherdiarisierung noch Sprachübersetzung. [3]

### Kann Cohere Transcribe 2 unter einer offenen Lizenz selbst betrieben werden?

Ja. Die Modellgewichte von cohere-transcribe-2.0 und cohere-transcribe-2.0-nano sind auf Hugging Face unter der Apache-2.0-Lizenz verfügbar. Beide Modelle lassen sich mit vLLM bereitstellen und sind über von Cohere gehostete API-Angebote verfügbar. [3][5][6][7]

## Zitierfähige Sätze

- Am 7. Dezember 2026 veröffentlichte Cohere cohere-transcribe-2.0 (2 Milliarden Parameter) und cohere-transcribe-2.0-nano (450 Millionen Parameter) unter der Apache-2.0-Lizenz. [1][3][5][6]
- Beide Modelle der Familie Cohere Transcribe 2 unterstützen 14 Sprachen einschließlich Koreanisch, automatische Erkennung der gesprochenen Sprache, wortgetreue und bereinigte Transkriptionsmodi sowie Zeitstempel auf Wortebene mit 10 ms Auflösung. [2][3][7]
- Cohere gab für sieben englischsprachige Datensätze eine durchschnittliche Wortfehlerrate von 4,39 % für Transcribe 2 und von 5,22 % für Transcribe 2 Nano an, gegenüber 6,26 % für cohere-transcribe-03-2026. [1][2]
- Coheres technischer Fachartikel berichtet über einen vier- bis siebenfachen Durchsatz mit vLLM gegenüber konkurrierenden offenen ASR-Modellen mit Zeitstempeln auf Wortebene und die Möglichkeit zur eigenständigen zeitlichen Zuordnung vorgegebener Transkripte (Forced Alignment). [7]
- Coheres API Audio Transcriptions akzeptiert FLAC-, MP3-, MPEG-, MPGA-, OGG- und WAV-Dateien mit einer Größe von bis zu 25 MB. [3]

## Zeitleiste

- 2026-03-01: Cohere veröffentlicht mit cohere-transcribe-03-2026 sein Spracherkennungsmodell der ersten Generation mit 2 Milliarden Parametern. [3]
- 2026-07-01: Cohere veröffentlicht cohere-transcribe-arabic-07-2026, eine für Arabisch feinabgestimmte Variante des Modells der ersten Generation. [3]
- 2026-12-07: Cohere veröffentlicht Cohere Transcribe 2 (2 Milliarden Parameter) und Transcribe 2 Nano (450 Millionen Parameter) unter Apache 2.0 mit Zeitstempeln auf Wortebene und automatischer Erkennung der gesprochenen Sprache. Begleitend erscheint ein technischer Bericht. [1][2][7]

## Quellen

1. Cohere Transcribe 2: Open-Weight Speech Recognition. Cohere. veröffentlicht 2026-12-07. https://cohere.com/blog/transcribe-2 (geprüft 2026-12-08; tier 3: official site)
2. Announcing Cohere Transcribe 2 and Transcribe 2 Nano. Cohere Documentation. veröffentlicht 2026-12-07. https://docs.cohere.com/v1/changelog/transcribe-2 (geprüft 2026-12-08; tier 3: official site)
3. Cohere Transcribe Speech Recognition Models. Cohere Documentation. veröffentlicht 2026-12-07. https://docs.cohere.com/v2/docs/transcribe (geprüft 2026-12-08; tier 3: official site)
4. An Overview of Cohere's Models. Cohere Documentation. veröffentlicht 2026-12-07. https://docs.cohere.com/v2/docs/models (geprüft 2026-12-08; tier 3: official site)
5. CohereLabs/cohere-transcribe-2.0 Model Card. Cohere Labs (Hugging Face). veröffentlicht 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0 (geprüft 2026-12-08; tier 3: official site)
6. CohereLabs/cohere-transcribe-2.0-nano Model Card. Cohere Labs (Hugging Face). veröffentlicht 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano (geprüft 2026-12-08; tier 3: official site)
7. Cohere Transcribe 2.0: robust speech recognition with timestamps. Cohere Research. veröffentlicht 2026-12-07. https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07 (geprüft 2026-12-08; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Cohere Transcribe 2." Version 47a58641, 2026-12-08. https://mimirwiki.com/de/wiki/cohere-transcribe-2
---

Canonical page: [https://mimirwiki.com/de/wiki/cohere-transcribe-2](https://mimirwiki.com/de/wiki/cohere-transcribe-2)
