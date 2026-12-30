---
title: "MAGI-2"
subtitle: "Open-Weight-Modell von Sand AI zur Generierung von Videos mit Ton"
canonical_url: https://mimirwiki.com/de/wiki/sand-ai-magi-2
language: de
page_class: entity
revision_sha256: 32b0ef36784266ab408350f1a08f6345aba1f3f45aeb28e6e8826df16ffaab7a
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/sand-ai-magi-2.md
  txt: https://mimirwiki.com/de/wiki/sand-ai-magi-2.txt
  json: https://mimirwiki.com/de/wiki/sand-ai-magi-2.json
  jsonld: https://mimirwiki.com/de/wiki/sand-ai-magi-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/sand-ai-magi-2
  ko: https://mimirwiki.com/ko/wiki/sand-ai-magi-2
  ja: https://mimirwiki.com/ja/wiki/sand-ai-magi-2
  zh: https://mimirwiki.com/zh/wiki/sand-ai-magi-2
  es: https://mimirwiki.com/es/wiki/sand-ai-magi-2
  fr: https://mimirwiki.com/fr/wiki/sand-ai-magi-2
  pt: https://mimirwiki.com/pt/wiki/sand-ai-magi-2
  ru: https://mimirwiki.com/ru/wiki/sand-ai-magi-2
  it: https://mimirwiki.com/it/wiki/sand-ai-magi-2
  hi: https://mimirwiki.com/hi/wiki/sand-ai-magi-2
  ar: https://mimirwiki.com/ar/wiki/sand-ai-magi-2
---

> Canonical page: [https://mimirwiki.com/de/wiki/sand-ai-magi-2](https://mimirwiki.com/de/wiki/sand-ai-magi-2)

# MAGI-2

> MAGI-2 ist ein Open-Weight-KI-Modell von Sand AI, das aus Text oder Referenzmedien gemeinsam Video und Stereo-Audio erzeugt und nur für die nichtkommerzielle Nutzung kostenlos lizenziert ist. Eine kommerzielle Nutzung, wozu jede Verwendung durch ein gewinnorientiertes Unternehmen zählt, erfordert unabhängig von Größe oder Umsatz eine schriftliche Lizenz von Sand AI. Die veröffentlichten Gewichte generieren 540p- oder 720p-Videos mit 44,1-kHz-Stereoton bei insgesamt 482 Milliarden Parametern und rund 27 Milliarden aktiven Parametern pro Token. Die Ausführung des 965 GB großen Modells mit dem Standardcode erfordert acht GPUs mit jeweils etwa 240 GB Speicher. Mit dem separaten Werkzeug vLLM-Omni lässt es sich auf acht 80-GB-GPUs betreiben.

MAGI-2 ist ein KI-Modell, das Video und synchronisierten Ton in einem einzigen Durchgang aus Text- oder Medieneingaben (Prompts) erzeugt. Sand AI hat MAGI-2 als Modell mit offenen Gewichten (Open-Weight-Modell) veröffentlicht, sodass jeder die Dateien mit den Modellgewichten herunterladen kann.

**Auch bekannt als:** Sand AI MAGI-2, sand-ai/MAGI-2

## Wichtige Fakten

- **Entwickler:** Sand AI (SANDAI PTE. LIMITED) [3]
- **Parameter (offene Gewichte):** 482 Mrd. insgesamt, etwa 27 Mrd. aktiv pro Token [1]
- **Ausgabe (offene Gewichte):** 540p- oder 720p-Video (25 oder 12,5 fps) + 44,1-kHz-Stereo-Audio [1]
- **Dateigröße:** 965 GB für das Modell plus 56 GB für den Text-Encoder Qwen3.5-27B [1]
- **Standard-GPU-Anforderung:** 8 GPUs mit je ~240 GB Speicher (~195 GB bis ~233 GB Spitzenauslastung) [2]
- **Lizenz:** MAGI Model Community License v1.0 (ohne Vertrag nur nichtkommerziell) [3]

## Grunddaten

- **Modellname:** MAGI-2 [1]
- **Entwickler:** Sand AI (SANDAI PTE. LIMITED) [3]
- **Ankündigungsdatum:** 24. November 2026 [4]
- **Open-Weight-Veröffentlichung:** 29. Dezember 2026 [1]
- **Parameter (veröffentlicht):** 482 Mrd. insgesamt, ~27 Mrd. aktiv pro Token [1]
- **Architektur:** 40-schichtiger Mixture-of-Experts-Diffusion-Transformer [1]
- **Ausgabe (offene Gewichte):** 540p oder 720p (25 oder 12,5 fps), 44,1-kHz-Stereo-Audio [1]
- **Hauptmodelldateien:** 965 GB (bf16) + Qwen3.5-27B (56 GB) und VAEs [1]
- **Standard-Hardware:** 8 GPUs mit je ~240 GB Speicher [2]
- **Alternative Laufzeitumgebung:** vLLM-Omni (0.34.0+) unterstützt acht 80-GB-H100-GPUs über FP8 [8]
- **Lizenz:** MAGI Model Community License v1.0 (29. Dez. 2026) [3]
- **Vorgänger:** MAGI-1 (Apache 2.0), MAGI-2 Preview (114 Mrd., Aug. 2026) [4]

## Was MAGI-2 ist

MAGI-2 ist ein von Sand AI entwickeltes KI-Modell, das Video und synchronisiertes Stereo-Audio gemeinsam in einem Durchgang erzeugt.[1][2] Am 29. Dezember 2026 veröffentlichte Sand AI die Modelldateien auf Hugging Face und den zugehörigen Ausführungscode auf GitHub.[1][2]

Nutzer können MAGI-2 reinen Text, Text zusammen mit einem Startbild oder Text mit Referenzbildern, Videoclips und Audiodateien übergeben.[1] Das Modell verarbeitet Video, Ton und Text gemeinsam auf einer einheitlichen Zeitleiste.[1]

Die am 24. November 2026 von Sand AI angekündigte Version unterscheidet sich von den im Dezember veröffentlichten Dateien.[1][4]

- **Angekündigte Version:** Sie verfügt über 480 Milliarden Parameter, von denen etwa 28 Milliarden aktiv sind, und erstellt Clips von bis zu 30 Sekunden Länge in 1080p bei 25 fps.[4][9] Sie akzeptiert bis zu 20 Referenzdateien: 10 Bilder, 5 Videos und 5 Audioclips.[4][9] Das 1080p-Bild entsteht durch einen zusätzlichen Schritt, der das Video hochskaliert.[4]
- **Veröffentlichte Dateien:** Sie umfassen 482 Milliarden Parameter, wovon etwa 27 Milliarden aktiv sind. Sie erzeugen 540p- oder 720p-Videos direkt ohne zusätzlichen Vergrößerungsschritt.[1][2]

## Spezifikationen des Open-Weight-Modells

Die Tabelle führt die grundlegenden technischen Spezifikationen auf, die in der Modellkarte (Model Card) auf Hugging Face und im GitHub-Inferenz-Repository von Sand AI für die veröffentlichten MAGI-2-Gewichte dokumentiert sind.[1][2]

| Spezifikation | Wert |
| --- | --- |
| Parameter | 482 Milliarden insgesamt, etwa 27 Milliarden aktiv pro Token |
| Unterstützte Eingaben | Text / Text plus Startbild (First-Frame-Bild) / Text plus Referenzbilder, -videos und -audio |
| Ausgabeformat | 540p oder 720p, 25 oder 12,5 fps, 44,1-kHz-Stereo-Audio |
| Seitenverhältnisse | 16:9, 9:16, 4:3, 3:4, 1:1, 21:9 |
| Modelldateien | 965 GB für das Modell; der 56 GB große Text-Encoder Qwen3.5-27B und weitere Komponenten sind separat |

MAGI-2 erstellt jeden Clip in 16 Schritten.[1] Es nutzt eine Expertenmischungs-Architektur (Mixture-of-Experts), bei der jeweils nur wenige von vielen spezialisierten Teilnetzen an einem Abschnitt der Eingabe arbeiten.[1] Deshalb sind jeweils nur etwa 27 Milliarden seiner 482 Milliarden Parameter gleichzeitig aktiv.[1] Der Video-Decoder (0,4 GB), der Video-Encoder (2,8 GB) und der Audio-Encoder (0,6 GB) stehen ebenfalls als separate Downloads bereit.[1]

## Hardwareanforderungen für den Betrieb von MAGI-2

Der eigene Code von Sand AI benötigt acht GPUs mit jeweils etwa 240 GB Speicher.[1][2] Jede GPU hält rund 146 GB des Modells, und der Speicherbedarf erreicht beim Einlesen des Textes einen Spitzenwert von etwa 195 GB.[2] Ein 30-sekündiger 720p-Clip mit 25 fps treibt die Spitzenauslastung auf rund 233 GB.[2]

GPUs mit 80 GB oder 141 GB können das Modell auf diese Weise nicht aufnehmen.[1][2] Das separate Open-Source-Werkzeug vLLM-Omni (ab vLLM 0.34.0) führt MAGI-2 auf acht NVIDIA-H100-GPUs mit je 80 GB aus.[7][8] Es speichert das Modell in einem kompakteren Zahlenformat (FP8) und lädt 32 der 40 Schichten aus dem Arbeitsspeicher des Computers nach.[7][8] SGLang, ein weiteres Open-Source-Werkzeug, unterstützt MAGI-2 ebenfalls.[1]

In einem Blogbeitrag vom 29. Dezember 2026 maß das vLLM-Team die Berechnungszeit für einen 10-sekündigen 720p-Clip auf acht NVIDIA-B300-GPUs.[7] Über vier Genauigkeitseinstellungen hinweg dauerte die Generierung rund zwei Minuten (111,58 bis 116,05 Sekunden).[7] Die vLLM-Autoren wiesen darauf hin, dass jede Konfiguration nur einmalig statt über mehrere Wiederholungen gemessen wurde.[7]

## Lizenzbedingungen und kommerzielle Einschränkungen

Sand AI hat MAGI-2 unter seiner eigenen Lizenzvereinbarung, dem MAGI Model Community License Agreement v1.0 vom 29. Dezember 2026, veröffentlicht.[1][3] Privatpersonen und gemeinnützige Organisationen dürfen das Modell für nichtkommerzielle Zwecke kostenlos herunterladen, ausführen, verändern und weitergeben.[3]

Jede kommerzielle Nutzung von MAGI-2, darauf basierenden abgeleiteten Modellen oder deren Ausgaben erfordert vorab eine separate schriftliche Lizenz von Sand AI.[3] Die Lizenz stuft jegliche Nutzung durch ein gewinnorientiertes Unternehmen als kommerziell ein, einschließlich interner Tests.[1][3] Es gibt keine Ausnahmeregelung für geringen Umsatz, wenige Nutzer oder kleinen Umfang.[3]

Darüber hinaus untersagt die Lizenz die Verwendung von MAGI-2 oder seinen Ausgaben zum Trainieren anderer KI-Modelle.[3] Das frühere Modell MAGI-1 erschien unter der Apache-2.0-Lizenz, welche die kommerzielle Nutzung erlaubt.[10]

## Veröffentlichungsverlauf und verwandte MAGI-Versionen

Sand AI hatte zuvor MAGI-1 unter der Apache-2.0-Lizenz veröffentlicht.[10] Am 5. August 2026 stellte Sand AI MAGI-2 Preview mit rund 114 Milliarden Gesamtparametern und etwa 6 Milliarden aktiven Parametern vor.[4][5] Am 24. November 2026 kündigte Sand AI das vollständige MAGI-2 an und stellte die Veröffentlichung offener Gewichte in Aussicht.[4][9]

Sand AI legte am 20. Dezember 2026 das Hugging-Face-Repository für MAGI-2 an und veröffentlichte am 29. Dezember 2026 die Modellgewichte, den Inferenzcode sowie die Community License v1.0.[1][2][3] Am selben Tag stellte das vLLM-Team eine sofortige Bereitstellungsunterstützung (Day-Zero Serving Support) für MAGI-2 in vLLM-Omni bereit.[7]

Auf seiner Webseite hebt Sand AI zudem ein neueres Modell namens MAGI-2.5 hervor, das Nutzer auf VidMuse ausprobieren können.[6] Laut Sand AI generiert MAGI-2.5 in einem Durchgang bis zu 30 Sekunden lange 1080p-Videos mit Ton.[6]

## Häufig gestellte Fragen

### Was ist MAGI-2?

MAGI-2 ist ein Open-Weight-KI-Modell von Sand AI, das aus Text oder Referenzmedien in einem einzigen Durchgang gemeinsam Video und synchronisiertes Stereo-Audio erzeugt. Sand AI hat die offenen Gewichte mit 482 Milliarden Parametern am 29. Dezember 2026 auf Hugging Face veröffentlicht. [1][2]

### Darf ich MAGI-2 kommerziell nutzen?

Nur mit einer separaten schriftlichen Lizenz von Sand AI. Die MAGI Model Community License v1.0 gestattet die kostenlose Nutzung zu nichtkommerziellen Zwecken und wertet jede Verwendung durch ein gewinnorientiertes Unternehmen als kommerziell, selbst interne Tests. Diese Regel gilt unabhängig vom Umsatz oder der Nutzerzahl. [1][3]

### Welche Hardware benötigt MAGI-2?

Der eigene Code von Sand AI erfordert acht GPUs mit jeweils etwa 240 GB Speicher. Die Speicherauslastung erreicht in der Spitze rund 195 GB beziehungsweise 233 GB bei einem 30-sekündigen 720p-Clip. Mit vLLM-Omni läuft MAGI-2 auch auf acht H100-GPUs mit je 80 GB. [2][7][8]

### Welche Auflösung erzeugt MAGI-2?

Die veröffentlichten MAGI-2-Dateien erzeugen direkt 540p- oder 720p-Videos mit 25 oder 12,5 Bildern pro Sekunde. Die im November 2026 von Sand AI angekündigte Version erstellt Clips von bis zu 30 Sekunden Länge in 1080p, wobei ein zusätzlicher Schritt das Video hochskaliert. [1][4][9]

### Erzeugt MAGI-2 auch Ton?

Ja. MAGI-2 generiert 44,1-kHz-Stereo-Audio zusammen mit dem Video in einem einzigen Durchgang und verarbeitet beides auf einer gemeinsamen Zeitleiste. [1][2]

### Wie unterscheidet sich MAGI-2 von MAGI-1?

MAGI-2 erzeugt synchronisiertes Stereo-Audio zusammen mit Video in einem Mixture-of-Experts-Modell mit 482 Milliarden Parametern und nutzt die nichtkommerzielle MAGI Model Community License v1.0. Im Vergleich dazu veröffentlichte Sand AI MAGI-1 unter der Apache-2.0-Lizenz, die eine kommerzielle Nutzung erlaubte. [1][3][10]

## Zitierfähige Sätze

- Sand AI veröffentlichte das Open-Weight-Audio-Video-Modell MAGI-2 am 29. Dezember 2026 auf Hugging Face und GitHub. [1][2]
- Der veröffentlichte MAGI-2-Checkpoint verfügt über insgesamt 482 Milliarden Parameter (etwa 27 Milliarden aktiv pro Token) und gibt 540p- oder 720p-Videos mit 44,1-kHz-Stereo-Audio aus. [1]
- Die am 24. November 2026 von Sand AI angekündigte MAGI-2-Version hat 480 Milliarden Parameter (etwa 28 Milliarden aktiv), erstellt bis zu 30 Sekunden lange Clips in hochskaliertem 1080p und akzeptiert bis zu 20 Referenzdateien. [4][9]
- Die Ausführung von MAGI-2 mit dem standardmäßigen bf16-Code von Sand AI erfordert acht GPUs mit jeweils etwa 240 GB Speicher sowie das Herunterladen von 965 GB an Hauptgewichten und einem 56 GB großen Qwen3.5-27B-Text-Encoder. [1][2]
- vLLM-Omni (vLLM 0.34.0+) unterstützt MAGI-2 auf acht 80-GB-H100-GPUs mittels FP8-Genauigkeit und der Auslagerung (Host Offloading) von 32 der 40 Schichten in den Arbeitsspeicher; in Einzeldurchlauf-Tests auf B300-GPUs wurden 10-sekündige 720p-Clips in 111,58 bis 116,05 Sekunden generiert. [7][8]
- Unter der MAGI Model Community License v1.0 ist MAGI-2 ausschließlich für die nichtkommerzielle Nutzung kostenlos, erfordert unabhängig vom Umfang einen schriftlichen Vertrag für jede kommerzielle Nutzung und verbietet das Trainieren anderer KI-Modelle mit seinen Ausgaben. [3]
- Sand AI veröffentlichte zuvor MAGI-1 unter Apache 2.0, führte am 5. August 2026 das 114B-Modell MAGI-2 Preview ein und bewirbt auf seiner Webseite MAGI-2.5 für den gehosteten Zugriff über VidMuse. [4][5][6][10]

## Zeitleiste

- 2026-08-05: Sand AI stellte MAGI-2 Preview mit rund 114 Milliarden Gesamtparametern und etwa 6 Milliarden aktiven Parametern vor. [4][5]
- 2026-11-24: Sand AI kündigte das vollständige MAGI-2 mit 480 Milliarden Parametern an und stellte offene Gewichte in Aussicht. [4][9]
- 2026-12-20: Sand AI erstellte das Repository sand-ai/MAGI-2 auf Hugging Face. [1]
- 2026-12-29: Sand AI veröffentlichte den Open-Weight-Checkpoint von MAGI-2 mit 482 Mrd. Parametern unter der Community License v1.0, begleitet von sofortiger Unterstützung (Day-Zero Support) durch vLLM-Omni. [1][3][7]

## Quellen

1. sand-ai/MAGI-2. Hugging Face. veröffentlicht 2026-12-29. https://huggingface.co/sand-ai/MAGI-2 (geprüft 2026-12-29; tier 3: official site)
2. SandAI-org/MAGI-2. GitHub. https://github.com/SandAI-org/MAGI-2 (geprüft 2026-12-29; tier 3: official site)
3. MAGI Model Community License Agreement v1.0. Sand AI. veröffentlicht 2026-12-29. https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE (geprüft 2026-12-29; tier 3: official site)
4. MAGI-2: A 480B Frontier Video Generation Model. Sand.ai. veröffentlicht 2026-11-24. https://sand.ai/blog/magi-2/ (geprüft 2026-12-29; tier 3: official site)
5. Research. Sand.ai. https://sand.ai/research (geprüft 2026-12-29; tier 3: official site)
6. Sand.ai. Sand.ai. https://sand.ai/ (geprüft 2026-12-29; tier 3: official site)
7. MAGI-2 on vLLM-Omni: Day-0 Support. vLLM Blog. veröffentlicht 2026-12-29. https://vllm.ai/blog/2026-12-29-magi2-day0 (geprüft 2026-12-29; tier 3: official site)
8. sand-ai/MAGI-2 vLLM Recipes. vLLM. https://recipes.vllm.ai/sand-ai/MAGI-2 (geprüft 2026-12-29; tier 3: official site)
9. Sand.ai Launches Full MAGI-2 Video Model, With Open Weights Still Promised. Pandaily. veröffentlicht 2026-11-25. https://pandaily.com/sand-ai-full-magi-2-video-model-open-weights-planned (geprüft 2026-12-29; tier 2: academic or news)
10. SandAI-org/MAGI-1. GitHub. https://github.com/SandAI-org/MAGI-1 (geprüft 2026-12-29; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "MAGI-2." Version 32b0ef36, 2026-12-29. https://mimirwiki.com/de/wiki/sand-ai-magi-2
---

Canonical page: [https://mimirwiki.com/de/wiki/sand-ai-magi-2](https://mimirwiki.com/de/wiki/sand-ai-magi-2)
