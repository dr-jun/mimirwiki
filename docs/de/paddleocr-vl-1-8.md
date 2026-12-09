---
title: "PaddleOCR-VL-1.8"
subtitle: "Kompaktes, zweistufiges Bild-Sprach-Modell zur Dokumentenanalyse von PaddlePaddle"
canonical_url: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8
language: de
page_class: entity
revision_sha256: d722de184a5d942a693708c2b3fc077e1d2acca4cd76ddb470b34925829bd40c
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8.md
  txt: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8.txt
  json: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8.json
  jsonld: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8.jsonld
translations:
  en: https://mimirwiki.com/wiki/paddleocr-vl-1-8
  ko: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8
  ja: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8
  zh: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8
  es: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8
  fr: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8
  pt: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8
  ru: https://mimirwiki.com/ru/wiki/paddleocr-vl-1-8
  it: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8
  hi: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8
  ar: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8
---

> Canonical page: [https://mimirwiki.com/de/wiki/paddleocr-vl-1-8](https://mimirwiki.com/de/wiki/paddleocr-vl-1-8)

# PaddleOCR-VL-1.8

> PaddleOCR-VL-1.8 ist ein quelloffenes Modell zur Dokumentenanalyse unter der Apache-2.0-Lizenz. Das PaddlePaddle-Team veröffentlichte es im Dezember 2026 als Standardpipeline in PaddleOCR 3.8.0. Es kombiniert die Layoutanalyse mit PP-DocLayoutV4 und ein Bild-Sprach-Erkennungsmodell mit 0,9 Milliarden Parametern. Es ist auf fotografierte oder verzerrte Seiten, seltene Schriftzeichen und Schriften ethnischer Minderheiten in China ausgelegt.

PaddleOCR-VL-1.8 ist ein kompaktes Bild-Sprach-System zur Dokumentenanalyse, das das PaddlePaddle-Team im Dezember 2026 veröffentlichte. Es extrahiert strukturierte Texte, Tabellen und Formeln aus Bildern und PDF-Dateien und ermittelt die Lesereihenfolge. Es kombiniert das neue Layoutanalysemodell PP-DocLayoutV4 mit einem Bild-Sprach-Modell zur Erkennung einzelner Dokumentbereiche mit 0,9 Milliarden Parametern und dient in PaddleOCR 3.8.0 als Standardpipeline für die Dokumentenanalyse.

**Auch bekannt als:** PaddleOCR-VL 1.8, 패들OCR-VL 1.8

## Wichtige Fakten

- **Entwickler:** PaddlePaddle-Team [1]
- **Veröffentlichungsdatum:** 2026-12-03 (v3.8.0) [6]
- **Größe des Erkennungsmodells:** 0,9 Milliarden Parameter [1]
- **Lizenz:** Apache-2.0 (Stand 2026-12-07) [3]

## Grunddaten

- **Entwickler:** PaddlePaddle-Team (Cheng Cui et al.) [2]
- **Technischer Bericht:** arXiv:2612.04209 (2026-12-02) [2]
- **Softwareversion:** PaddleOCR v3.8.0 (2026-12-03) [6]
- **Layoutmodell:** PP-DocLayoutV4 [2]
- **Erkennungsmodell:** Bild-Sprach-Modell mit 0,9 Milliarden Parametern [1]
- **Durchsatz (A100):** 4,34 Seiten/s (Entwicklerangabe) (Stand 2026-12-07) [3]
- **Softwareanforderungen:** Python ab Version 3.9 und PaddleX 3.8.x (Stand 2026-12-04) [1]
- **Python requirement:** Python 3.9+ and PaddleX 3.8.x (Stand 2026-12-03) [6]

## Zweistufige Architektur von PaddleOCR-VL-1.8 und PP-DocLayoutV4

PaddleOCR-VL-1.8 behält die zweistufige Architektur der PaddleOCR-VL-Reihe bei, bei der Layoutanalyse und Erkennung einzelner Dokumentbereiche getrennt sind.[1][2] Die erste Stufe lokalisiert die Bereiche und bestimmt ihre Lesereihenfolge. So verarbeitet das Bild-Sprach-Erkennungsmodell mit 0,9 Milliarden Parametern jeweils einen Ausschnitt. Bei einem großen multimodalen End-to-End-Modell wäre dagegen die gesamte dicht beschriebene Seite die Eingabe.[1]

In der ersten Stufe kommt erstmals PP-DocLayoutV4 zum Einsatz. Das Modell sagt viereckige Begrenzungsrahmen voraus und schätzt die Seitengeometrie, damit sich Verzerrungen bei Bedarf korrigieren lassen. Die Reihenfolge der Layoutelemente bestimmt es in einem einzigen Vorwärtsdurchlauf, indem es direkte Nachfolger und die relative Reihenfolge der Elemente gemeinsam modelliert.[2][6] Bei mehrseitigen Dokumenten kann die Pipeline Tabellen über Seitengrenzen hinweg zusammenführen, die Überschriftenhierarchie rekonstruieren und getrennte Absatzteile wieder verbinden.[6]

## Erkennung seltener Fälle und unterstützte Schriften in PaddleOCR-VL-1.8

PaddleOCR-VL-1.8 zielt auf Erkennungsprobleme ab, die bei Scans und Fotos aus der Praxis weiterhin auftreten. Dazu gehören seltene chinesische Schriftzeichen, Schriften ethnischer Minderheiten, alte Bücher, komplexe Tabellen und mathematische Formeln.[1][2] Laut dem technischen Bericht (arXiv:2612.04209) stellte das Entwicklungsteam die Trainingsdaten für das Erkennungsmodell neu zusammen. Es gewann Daten unter Ausschluss von Überschneidungen mit Evaluationsdaten, vergab Labels im Konsens, erzeugte gezielt synthetische Beispiele und überarbeitete die Daten wiederholt anhand beobachteter Fehler.[2]

In den Versionshinweisen zu PaddleOCR v3.8.0 gibt das Team an, dass die Erkennungsgenauigkeit bei seltenen chinesischen Schriftzeichen von 47,92 % auf 98,91 % gestiegen sei.[6] Auf CMLOCRBench, das acht Schriften ethnischer Minderheiten in China abdeckt, erreicht PaddleOCR-VL-1.8 einen Wert von 0,868 (1 − CER, entsprechend einer durchschnittlichen Genauigkeit von 86,8 %). Das Modell unterstützt jetzt auch die traditionelle mongolische Schrift und die Standardschrift der Liangshan-Yi direkt.[2][6]

## Benchmarks der Entwickler und Inferenzdurchsatz von PaddleOCR-VL-1.8

Das PaddlePaddle-Team bewertete PaddleOCR-VL-1.8 anhand von vier öffentlichen Benchmarks zur Dokumentenanalyse. Mit einem Mittelwert von 93,58 erzielte es das beste Gesamtergebnis unter den spezialisierten OCR-Modellen und den universell einsetzbaren multimodalen Modellen, die das Team testete.[1][2]

| Benchmark | Ergebnis laut Entwicklerteam |
| --- | --- |
| OmniDocBench v1.6 | 97,44 |
| Real5-OmniDocBench | 94,67 |
| Wild-OmniDocBench | 91,18 |
| MDPBench (17 Sprachen) | 91,02 |

Für den Serverbetrieb mit vielen parallelen Anfragen gibt das PaddlePaddle-Team auf einer einzelnen NVIDIA-A100-GPU einen Durchsatz von 4,34 Seiten pro Sekunde an.[1] Alle Benchmark-Ergebnisse und Geschwindigkeitsmessungen stammen vom Entwicklerteam. Die Veröffentlichungsdokumentation enthält keine unabhängige Reproduktion durch Dritte und keine Angaben zur Leistung bei unterschiedlichen Scanqualitäten, Sprachen und Hardwarekonfigurationen.[1][2]

## Bereitstellung von PaddleOCR-VL-1.8 und Integration in PaddleOCR 3.8.0

PaddleOCR-VL-1.8 wurde mit PaddleOCR v3.8.0 zur Standardpipeline für die Dokumentenanalyse. Diese Version erschien am 3. Dezember 2026 unter der Apache-2.0-Lizenz.[3][5][6] Die Pipeline setzt Python ab Version 3.9 und PaddleX 3.8.x voraus.[6]

Laut Versionshinweisen und Dokumentation stehen mehrere Betriebsarten zur Verfügung. Dazu zählen lokale Inferenz, die Erkennung einzelner Dokumentbereiche mit Transformers, Online- und Offline-Docker-Images für gängige NVIDIA-GPUs und SM120-GPUs, die dieselben Server-Images mit vLLM 0.19.0 nutzen, sowie ein auf hohe Stabilität ausgelegter Serverbetrieb (HPS) mit den passenden Images und dem SDK von PaddleX 3.8.[4][5][6]

## Häufig gestellte Fragen

### Was ist PaddleOCR-VL-1.8?

PaddleOCR-VL-1.8 ist ein zweistufiges Bild-Sprach-System zur Dokumentenanalyse, das das PaddlePaddle-Team im Dezember 2026 veröffentlichte. Es kombiniert das Layoutanalysemodell PP-DocLayoutV4 mit einem Bild-Sprach-Erkennungsmodell mit 0,9 Milliarden Parametern und ist die Standardpipeline für die Dokumentenanalyse in PaddleOCR 3.8.0. [1][2][6]

### Warum trennt PaddleOCR-VL-1.8 die Layoutanalyse von der Texterkennung?

Durch die Trennung kann PP-DocLayoutV4 in einem Durchlauf die Bereiche mit viereckigen Rahmen lokalisieren, die Lesereihenfolge bestimmen und bei Bedarf die Seitengeometrie entzerren. Das kompakte Bild-Sprach-Erkennungsmodell mit 0,9 Milliarden Parametern verarbeitet jeweils einen einzelnen Ausschnitt. [1][2][6]

### Welche Benchmark-Ergebnisse meldeten die Entwickler für PaddleOCR-VL-1.8?

Das PaddlePaddle-Team meldete 97,44 Punkte auf OmniDocBench v1.6, 94,67 auf Real5-OmniDocBench, 91,18 auf Wild-OmniDocBench und 91,02 auf MDPBench mit 17 Sprachen. Der Mittelwert betrug 93,58. Auf einer einzelnen A100-GPU gab das Team einen Durchsatz von 4,34 Seiten pro Sekunde an. [1][2]

### Welche Schriften unterstützt PaddleOCR-VL-1.8 neu und was wurde bei der Erkennung seltener Fälle verbessert?

Laut Entwicklerteam stieg die Erkennungsgenauigkeit bei seltenen chinesischen Schriftzeichen von 47,92 % auf 98,91 %. Auf CMLOCRBench lag die durchschnittliche Genauigkeit über acht Schriften ethnischer Minderheiten in China bei 86,8 % (0,868 für 1 − CER). Hinzu kommt die direkte Unterstützung der traditionellen mongolischen Schrift und der Standardschrift der Liangshan-Yi. [2][6]

## Zitierfähige Sätze

- PaddleOCR-VL-1.8 kombiniert das Layoutmodell PP-DocLayoutV4 und ein Bild-Sprach-Erkennungsmodell mit 0,9 Milliarden Parametern in einer zweistufigen Pipeline zur Dokumentenanalyse. [1][2]
- PaddleOCR-VL-1.8 wurde mit PaddleOCR v3.8.0, das am 3. Dezember 2026 erschien, zur Standardpipeline für die Dokumentenanalyse. [5][6]
- In den Tests des Entwicklerteams erzielte PaddleOCR-VL-1.8 97,44 Punkte auf OmniDocBench v1.6, 94,67 auf Real5-OmniDocBench, 91,18 auf Wild-OmniDocBench und 91,02 auf MDPBench. [1][2]
- Das PaddlePaddle-Team gibt für PaddleOCR-VL-1.8 auf einer einzelnen NVIDIA-A100-GPU einen Durchsatz von 4,34 Seiten pro Sekunde bei der Dokumentenanalyse an. [1]
- PaddleOCR-VL-1.8 erreicht auf CMLOCRBench über acht Schriften ethnischer Minderheiten in China einen Wert von 0,868 (1 − CER) und unterstützt die traditionelle mongolische Schrift und die Standardschrift der Liangshan-Yi direkt. [2][6]

## Zeitleiste

- 2026-12-02: Das PaddlePaddle-Team veröffentlicht den technischen Bericht zu PaddleOCR-VL-1.8 auf arXiv (arXiv:2612.04209). [2]
- 2026-12-03: PaddleOCR v3.8.0 erscheint auf GitHub mit PaddleOCR-VL-1.8 und PP-DocLayoutV4 als Standardpipeline für die Dokumentenanalyse. [6][5]
- 2026-12-04: Das PaddlePaddle-Team veröffentlicht auf Hugging Face einen Beitrag zur Veröffentlichung von PaddleOCR-VL-1.8. [1]
- 2026-12-06: Die Modellkarte zu PaddlePaddle/PaddleOCR-VL-1.8 wird auf Hugging Face unter der Apache-2.0-Lizenz aktualisiert. [3]

## Quellen

1. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference & Broader Language Coverage for Document Parsing. PaddlePaddle (via Hugging Face Blog). veröffentlicht 2026-12-04. https://huggingface.co/blog/PaddlePaddle/paddleocr-vl-18-higher-accuracy-faster-inference-b (geprüft 2026-12-07; tier 3: official site)
2. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing. arXiv (Cheng Cui et al.). veröffentlicht 2026-12-02. https://arxiv.org/abs/2612.04209 (geprüft 2026-12-07; tier 2: academic or news)
3. PaddlePaddle/PaddleOCR-VL-1.8 model card. PaddlePaddle (via Hugging Face). veröffentlicht 2026-12-06. https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 (geprüft 2026-12-07; tier 3: official site)
4. PaddleOCR-VL-1.8 Introduction. PaddleOCR Documentation. https://www.paddleocr.ai/main/en/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.html (geprüft 2026-12-07; tier 3: official site)
5. PaddleOCR release update log. PaddlePaddle (via GitHub). https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/update/update.en.md (geprüft 2026-12-07; tier 3: official site)
6. PaddleOCR Releases (v3.8.0). PaddlePaddle (via GitHub). veröffentlicht 2026-12-03. https://github.com/PaddlePaddle/PaddleOCR/releases (geprüft 2026-12-07; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "PaddleOCR-VL-1.8." Version d722de18, 2026-12-07. https://mimirwiki.com/de/wiki/paddleocr-vl-1-8
---

Canonical page: [https://mimirwiki.com/de/wiki/paddleocr-vl-1-8](https://mimirwiki.com/de/wiki/paddleocr-vl-1-8)
