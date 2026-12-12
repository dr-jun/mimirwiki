---
title: "Kanana-2-o-1.3b"
subtitle: "Kompaktes omnimodales KI-Modell von Kakao, das Text, Bilder und Audio lokal auf dem Gerät verarbeitet und in Textform antwortet"
canonical_url: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b
language: de
page_class: entity
revision_sha256: 2f9382c2ee0e763dd495164348e6efa7318fe985d8fbc116c704fced3247f8ae
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b.md
  txt: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b.txt
  json: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b.json
  jsonld: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/kanana-2-o-1-3b
  ko: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b
  ja: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b
  zh: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b
  es: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b
  fr: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b
  pt: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b
  ru: https://mimirwiki.com/ru/wiki/kanana-2-o-1-3b
  it: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b
  hi: https://mimirwiki.com/hi/wiki/kanana-2-o-1-3b
  ar: https://mimirwiki.com/ar/wiki/kanana-2-o-1-3b
---

> Canonical page: [https://mimirwiki.com/de/wiki/kanana-2-o-1-3b](https://mimirwiki.com/de/wiki/kanana-2-o-1-3b)

# Kanana-2-o-1.3b

> Kanana-2-o-1.3b ist ein ressourcensparendes omnimodales KI-Modell von Kakao für Endgeräte. Es erschien am 11. Dezember 2026 zusammen mit einer 4-Bit-Variante (W4A16) und einem DFlash2-Entwurfsmodell für spekulative Dekodierung. Es kombiniert ein Sprachmodell mit 1,29 Milliarden Parametern mit kompakten Bild- und Audioencodern und hat insgesamt 1,53 Milliarden Parameter. Unter der Kanana Open License unterstützt es laufende Sprachtranskription und Übersetzung für Koreanisch und Englisch, Sprecherzuordnung für bis zu 7 Personen und 20 Minuten Audio sowie Werkzeugaufrufe.

Kanana-2-o-1.3b ist ein kompaktes omnimodales KI-Modell für die lokale Ausführung auf Endgeräten, das Kakao am 11. Dezember 2026 auf Hugging Face unter der Kanana Open License veröffentlichte. Seine Komponenten für Sprache, Bild und Audio umfassen insgesamt rund 1,53 Milliarden Parameter. Das Modell verarbeitet kombinierte Eingaben aus Text, Bildern und Audio auf Koreanisch und Englisch und gibt Text aus.

**Auch bekannt als:** kanana-2-o-1.3b, Kakao Kanana-2-o-1.3b

## Wichtige Fakten

- **Entwickler:** Kakao Corp. [1]
- **Veröffentlichungsdatum:** 2026-12-11 (Hugging Face) [1]
- **Parameter insgesamt:** 1,53 Mrd. (LLM mit 1,29 Mrd. Parametern plus Bild- und Audioencoder) [3]
- **Modalitäten:** Eingabe von Text, Bildern und Audio, Ausgabe als Text [3]
- **Lizenz:** Kanana Open License (kommerzielle Nutzung unter Auflagen) [4]

## Grunddaten

- **Modellname:** Kanana-2-o-1.3b [3]
- **Entwickler:** Kakao Corp. [1]
- **Veröffentlichungsdatum:** 2026-12-11 [1]
- **Sprachen:** Koreanisch, Englisch [3]
- **Parameter insgesamt:** 1,53 Milliarden (LLM: 1,29 Mrd., Encoder: 238,5 Mio.) [3]
- **Veröffentlichte Varianten:** Basismodell (BF16), W4A16 (4 Bit), DFlash2-Entwurfsmodell [1]
- **Automatische Spracherkennung (ASR) für mehrere Sprecher:** Bis zu 7 Sprecher und bis zu 20 Minuten [3]
- **Lizenz:** Kanana Open License (vom 17. Juli 2025) [4]
- **Repository:** huggingface.co/kakaocorp/kanana-2-o-1.3b [3]

## Architektur und veröffentlichte Varianten von Kanana-2-o-1.3b

Nach der Vorstellung seines Entwicklungsplans auf der if(kakao)26 im Oktober 2026 und der separaten Veröffentlichung des Bildencoders im Oktober sowie des Audioencoders im Dezember 2026 veröffentlichte Kakao Kanana-2-o-1.3b am 11. Dezember 2026 auf Hugging Face.[1][2][3] Das Modell ist für die lokale Ausführung auf Smartphones und anderen Geräten mit begrenzten Ressourcen ausgelegt, ohne Fotos oder Sprachaufnahmen an externe Server zu übertragen. Es besteht aus fünf Modulen mit insgesamt 1,53 Milliarden Parametern.[1][3]

| Komponente | Modulname | Parameter |
| --- | --- | --- |
| Sprachmodell | kanana-2-1.3b-instruct | 1,29 Mrd. |
| Bildencoder | kanana-2-vision-encoder-tiny | 98,7 Mio. |
| Bildprojektor | Zusammenführung von 2 × 2 Bildpatches (MLP) | 6,8 Mio. |
| Audioencoder | kanana-2-audio-encoder-tiny | 122 Mio. |
| Audioprojektor | 1-D C-Abstractor | 11 Mio. |
| Gesamt | Kanana-2-o-1.3b | 1,53 Mrd. |

Zusammen mit den BF16-Gewichten des Basismodells veröffentlichte Kakao den auf 4 Bit quantisierten Repository-Zweig `w4a16`, der den Speicherbedarf auf etwa ein Drittel senkt. Der zusätzliche Zweig `dflash2` enthält ein Entwurfsmodell für spekulative Dekodierung, das die Textgenerierung beschleunigt.[1][3][5][6]

## Omnimodale Fähigkeiten und Sprachfunktionen von Kanana-2-o-1.3b

Kanana-2-o-1.3b verarbeitet Text, Bilder und Audio gemeinsam in einer Anfrage und erzeugt Textantworten auf Koreanisch und Englisch.[1][3] So lässt sich etwa ein Foto eines Aushangs mit einer gesprochenen Frage kombinieren, damit das Modell Bild und Sprache gemeinsam auswertet. Auch schriftliche Anweisungen, die sich auf einen Audioclip beziehen, sind möglich.[1][3]

Laut der offiziellen Modellkarte auf Hugging Face unterstützt Kanana-2-o-1.3b die fortlaufende Transkription gesprochener Sprache (Speech-to-Text, STT) und die Übersetzung zwischen Koreanisch und Englisch. Dabei gibt das Modell den Text in kurzen Abschnitten aus, während es noch Audiodaten empfängt. Es unterstützt außerdem die automatische Spracherkennung (ASR) mit Sprecherkennzeichnungen und Zeitstempeln für bis zu 7 Sprecher und bis zu 20 Minuten Audio. Schriftliche oder gesprochene Anfragen können über die OpenAI-Werkzeugschnittstelle Funktions- oder Werkzeugaufrufe auslösen.[3] Das Modell lässt sich mit Hugging Face Transformers (`trust_remote_code=True`) laden oder mit vLLM bereitstellen.[3]

## Evaluationsergebnisse und Benchmarks für gesprochene koreanische Sprache

In der Veröffentlichungsankündigung vom 11. Dezember 2026 berichtete Kakao, Kanana-2-o-1.3b anhand von 52 Benchmarks in 6 Bereichen getestet zu haben. Für das Bildverständnis auf Koreanisch gab Kakao einen Durchschnittswert von 74,1 an, der im eigenen Vergleich 13,1 Punkte über Navers HyperCLOVAX-SEED-Omni-8B lag. Beim Audioverständnis auf Koreanisch erreichte das Modell laut Kakao durchschnittlich 65,6 und lag damit 0,3 Punkte über Kraftons Raon-Speech-9B.[1]

Die offizielle Modellkarte verweist auf zwei Arbeiten zur Bewertung der Verarbeitung gesprochener koreanischer Sprache. Die erste behandelt KVoiceBench, KOpenAudioBench und KMMAU (arXiv:2605.27984, 12.345 Beispiele zu mündlichen Fragen und Antworten auf Koreanisch sowie zum Audioverständnis). Die zweite stellt KoALa-Bench vor (arXiv:2604.19782, veröffentlicht auf der EMNLP 2026) und umfasst sechs Aufgaben zum Verstehen gesprochener koreanischer Sprache, zur Inhaltstreue sowie zu Hörverständnisfragen über koreanische Kultur und aus der Hochschulaufnahmeprüfung CSAT.[3][7][8]

## Lizenzbedingungen und offene Fragen zu Kanana-2-o-1.3b

Kanana-2-o-1.3b wird unter dem Kanana Open License Agreement vom 17. Juli 2025 vertrieben. Es gewährt eine beschränkte, nicht ausschließliche, weltweite und gebührenfreie Lizenz zur Nutzung, Änderung und Weiterverbreitung des Modells. Voraussetzung ist, dass die Richtlinien von Kakao für verantwortungsvolle KI eingehalten, vorhandene Hinweise beibehalten, Änderungen kenntlich gemacht und der Hinweis „Powered by Kanana“ auf zugehörigen Benutzeroberflächen oder in der Dokumentation angezeigt wird.[4] Nach Abschnitt 4.1 ist eine gesonderte kommerzielle Lizenz von Kakao erforderlich, um Dritten Zugang über eine API oder einen Cloud-Dienst anzubieten oder weiterzuverkaufen, das Modell in Systemintegrations- oder On-Premises-Lösungen für Dritte einzubinden oder es als Bestandteil lokal auf dem Gerät laufender Produkte Dritter anzubieten oder weiterzuverkaufen. Außerhalb der in Abschnitt 4.1 genannten Fälle erlaubt Abschnitt 4.2, das Modell ohne gesonderte kommerzielle Lizenz für die Entwicklung und den Betrieb eigener Dienste zu nutzen.[4] Kakao beansprucht keine Rechte an den generierten Ausgaben.[4]

Stand 12. Dezember 2026 liegen keine bestätigten unabhängigen Messungen der Inferenzgeschwindigkeit, des Speicherbedarfs und des Akkuverbrauchs auf verschiedenen Smartphone-Modellen vor. Ebenfalls offen sind die Qualität unter Praxisbedingungen bei langen Aufnahmen und regionalen koreanischen Dialekten sowie die Beurteilung der kommerziellen Lizenzpflicht für einzelne Geschäftsmodelle.[1][3][4]

## Häufig gestellte Fragen

### Welche Ein- und Ausgaben unterstützt Kanana-2-o-1.3b?

Kanana-2-o-1.3b verarbeitet auf Koreanisch und Englisch Text, Bilder und Audio einzeln oder kombiniert in einer Anfrage und antwortet in Textform. Es kann Dokumente und Fotos auswerten, Sprache fortlaufend transkribieren und übersetzen, Aufnahmen mit mehreren Sprechern transkribieren und auf schriftliche oder gesprochene Anfragen hin Werkzeuge aufrufen. [1][3]

### In welchen Varianten steht Kanana-2-o-1.3b für den lokalen Einsatz auf Geräten zur Verfügung?

Zusammen mit den BF16-Gewichten des Basismodells mit 1,53 Milliarden Parametern veröffentlichte Kakao einen auf 4 Bit quantisierten W4A16-Zweig, der den Speicherbedarf auf etwa ein Drittel senkt, sowie einen DFlash2-Zweig mit einem Entwurfsmodell für spekulative Dekodierung, das die Textgenerierung beschleunigt. [1][5][6]

### Welche Grenzen gelten bei der Transkription mehrerer Sprecher mit Kanana-2-o-1.3b?

Laut Kakaos offizieller Modellkarte unterstützt Kanana-2-o-1.3b die automatische Spracherkennung mit Sprecherkennzeichnungen und Zeitstempeln für Gespräche mit bis zu 7 Sprechern und einer Dauer von bis zu 20 Minuten. [3]

### Darf Kanana-2-o-1.3b unter der Kanana Open License kommerziell genutzt werden?

Ja, unter bestimmten Bedingungen. Abschnitt 4.2 erlaubt, mit Kanana-2-o-1.3b eigene Dienste zu entwickeln und zu betreiben, sofern die Vorgaben zur Namensnennung und zur verantwortungsvollen KI eingehalten werden. Dafür ist keine gesonderte kommerzielle Lizenz erforderlich. Abschnitt 4.1 verlangt eine gesonderte kommerzielle Lizenz von Kakao, wenn Dritten das Modell über API- oder Cloud-Dienste, über Systemintegrations- oder On-Premises-Lösungen oder eingebettet in lokal auf Geräten laufende Produkte angeboten oder weiterverkauft wird. [4]

### Welche Benchmarks wurden zur Bewertung der koreanischen Audioverarbeitung von Kanana-2-o-1.3b angeführt?

Kakao berichtete von einer Evaluation anhand von 52 Benchmarks in 6 Bereichen mit Ergebnissen von 74,1 beim Bildverständnis und 65,6 beim Audioverständnis auf Koreanisch. In der Modellkarte auf Hugging Face nennt Kakao KVoiceBench, KOpenAudioBench und KMMAU (arXiv:2605.27984) sowie KoALa-Bench (arXiv:2604.19782). [1][3][7][8]

## Zitierfähige Sätze

- Kakao veröffentlichte Kanana-2-o-1.3b am 11. Dezember 2026 auf Hugging Face als omnimodales Modell für die lokale Ausführung auf Endgeräten. Es verarbeitet Text, Bilder und Audio und gibt Text aus. [1][3]
- Kanana-2-o-1.3b hat insgesamt 1,53 Milliarden Parameter. Es kombiniert das Sprachmodell kanana-2-1.3b-instruct mit 1,29 Milliarden Parametern mit kompakten Encodern für Bilder (98,7 Mio. Parameter) und Audio (122 Mio. Parameter) sowie Projektoren. [3]
- Zusammen mit den BF16-Gewichten des Basismodells veröffentlichte Kakao einen auf 4 Bit quantisierten W4A16-Zweig, der den Speicherbedarf auf etwa ein Drittel senkt, sowie einen DFlash2-Zweig mit einem Entwurfsmodell für spekulative Dekodierung. [1][5][6]
- Kanana-2-o-1.3b unterstützt fortlaufende Sprachtranskription und Übersetzung für Koreanisch und Englisch sowie die Zuordnung von Sprachabschnitten zu bis zu 7 Sprechern in Aufnahmen von bis zu 20 Minuten. [3]
- In Kakaos Evaluation mit 52 Benchmarks in 6 Bereichen erreichte Kanana-2-o-1.3b durchschnittlich 74,1 beim Bildverständnis und 65,6 beim Audioverständnis auf Koreanisch. [1]
- Die Kanana Open License erlaubt den Betrieb eigener Dienste ohne gesonderte kommerzielle Lizenz. Wer Dritten das Modell über eine API, einen Cloud-Dienst, Systemintegrations- oder On-Premises-Lösungen oder eingebettet in lokal auf Geräten laufende Produkte anbietet oder weiterverkauft, benötigt eine gesonderte kommerzielle Lizenz von Kakao. [4]

## Zeitleiste

- 2025-07-17: Kakao datiert das Kanana Open License Agreement, das die Veröffentlichung der Kanana-Modelle regelt. [4]
- 2026-10: Kakao stellt auf der if(kakao)26 seinen Open-Source-Entwicklungsplan für omnimodale Modelle vor und veröffentlicht seinen Bildencoder. [1]
- 2026-12: Kakao veröffentlicht seinen Audioencoder separat vor dem integrierten omnimodalen Modell. [1]
- 2026-12-11: Kakao veröffentlicht Kanana-2-o-1.3b mit den Zweigen BF16, W4A16 und DFlash2 auf Hugging Face und publiziert dazu einen technischen Blogbeitrag. [1][2][3]

## Quellen

1. 카카오, 온디바이스 옴니모달 AI 모델 오픈소스 공개…기기에서 텍스트·이미지·음성 이해. Kakao Corp.. veröffentlicht 2026-12-11. https://www.kakaocorp.com/page/detail/12224?lang=KOR (geprüft 2026-12-12; tier 3: official site)
2. 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기. Kakao Tech. veröffentlicht 2026-12-11. https://tech.kakao.com/posts/853 (geprüft 2026-12-12; tier 3: official site)
3. kakaocorp/kanana-2-o-1.3b Model Card. Kakao Corp. (Hugging Face). veröffentlicht 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b (geprüft 2026-12-12; tier 3: official site)
4. Kanana Open License Agreement. Kakao Corp.. veröffentlicht 2025-07-17. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/raw/main/LICENSE (geprüft 2026-12-12; tier 3: official site)
5. kakaocorp/kanana-2-o-1.3b (w4a16 branch). Kakao Corp. (Hugging Face). veröffentlicht 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/w4a16 (geprüft 2026-12-12; tier 3: official site)
6. kakaocorp/kanana-2-o-1.3b (dflash2 branch). Kakao Corp. (Hugging Face). veröffentlicht 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/dflash2 (geprüft 2026-12-12; tier 3: official site)
7. KVoiceBench, KOpenAudioBench, and KMMAU: Agent-Driven Korean Speech Benchmarks for Evaluating SpeechLMs. arXiv. veröffentlicht 2026-05-27. https://arxiv.org/abs/2605.27984 (geprüft 2026-12-12; tier 2: academic or news)
8. KoALa-Bench: Evaluating Large Audio Language Models on Korean Speech Understanding and Faithfulness. arXiv. veröffentlicht 2026-03-30. https://arxiv.org/abs/2604.19782 (geprüft 2026-12-12; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Kanana-2-o-1.3b." Version 2f9382c2, 2026-12-12. https://mimirwiki.com/de/wiki/kanana-2-o-1-3b
---

Canonical page: [https://mimirwiki.com/de/wiki/kanana-2-o-1-3b](https://mimirwiki.com/de/wiki/kanana-2-o-1-3b)
