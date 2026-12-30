---
title: "MiniCPM-o 5.5"
subtitle: "Offenes KI-Modell, das gleichzeitig zuhört, zusieht und spricht"
canonical_url: https://mimirwiki.com/de/wiki/minicpm-o-5-5
language: de
page_class: entity
revision_sha256: 5379048046b07cc564467286e1e53ff3eb6d638affdc68d5e9244f5ad914e7f0
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/minicpm-o-5-5.md
  txt: https://mimirwiki.com/de/wiki/minicpm-o-5-5.txt
  json: https://mimirwiki.com/de/wiki/minicpm-o-5-5.json
  jsonld: https://mimirwiki.com/de/wiki/minicpm-o-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/minicpm-o-5-5
  ko: https://mimirwiki.com/ko/wiki/minicpm-o-5-5
  ja: https://mimirwiki.com/ja/wiki/minicpm-o-5-5
  zh: https://mimirwiki.com/zh/wiki/minicpm-o-5-5
  es: https://mimirwiki.com/es/wiki/minicpm-o-5-5
  fr: https://mimirwiki.com/fr/wiki/minicpm-o-5-5
  pt: https://mimirwiki.com/pt/wiki/minicpm-o-5-5
  ru: https://mimirwiki.com/ru/wiki/minicpm-o-5-5
  it: https://mimirwiki.com/it/wiki/minicpm-o-5-5
  hi: https://mimirwiki.com/hi/wiki/minicpm-o-5-5
  ar: https://mimirwiki.com/ar/wiki/minicpm-o-5-5
---

> Canonical page: [https://mimirwiki.com/de/wiki/minicpm-o-5-5](https://mimirwiki.com/de/wiki/minicpm-o-5-5)

# MiniCPM-o 5.5

> MiniCPM-o 5.5 ist ein offenes KI-Modell, das gleichzeitig zuhört und spricht; seine kostenlosen Modellgewichte wurden am 29. Dezember 2026 unter Apache 2.0 veröffentlicht. Es reagiert sofort, wenn Nutzende unterbrechen oder eine Anfrage ändern, und ruft noch während des Sprechens Werkzeuge wie eine Suche auf. Das Modell umfasst 35 Milliarden Parameter (angelernte interne Zahlenwerte) und aktiviert davon etwa 3 Milliarden gleichzeitig. Laut den Entwicklern kann MiniCPM-o 5.5 lokal auf einem iPad mit M4-Chip ausgeführt werden. In den offiziellen Sprachkennzeichnungen sind nur Englisch und Chinesisch aufgeführt.

MiniCPM-o 5.5 ist ein offenes KI-Modell, das Live-Kameravideos und Audiosignale kontinuierlich verarbeitet, während es gleichzeitig spricht und externe Werkzeuge nutzt. Forschende der THUNLP-Gruppe der Tsinghua-Universität und das chinesische KI-Unternehmen ModelBest entwickelten MiniCPM-o 5.5 als neue Version innerhalb der Modellreihe MiniCPM-o. ModelBest stellte am 23. Dezember 2026 zunächst den API-Zugang bereit, und OpenBMB veröffentlichte am 29. Dezember 2026 die herunterladbaren Modellgewichte unter der Apache License 2.0.

**Auch bekannt als:** MiniCPM-o-5_5, OpenBMB MiniCPM-o, ModelBest MiniCPM-o 5.5, 미니CPM-o 5.5

## Wichtige Fakten

- **API-Veröffentlichung:** 23. Dezember 2026 [1]
- **Veröffentlichung der Modellgewichte:** 29. Dezember 2026 (Hugging Face und ModelScope) [1]
- **Lizenz:** Apache License 2.0 (freier Code und freie Modellgewichte) [2]
- **Modellgröße:** 35 Milliarden Parameter insgesamt, etwa 3 Milliarden pro Schritt aktiv (35B-A3B MoE) [6]
- **Offizielle Sprachkennzeichnungen:** Ausschließlich Englisch und Chinesisch (Stand 2026-12-30) [2]
- **Gewichtsformate:** BF16, GGUF, GPTQ, AWQ und INT4 [2]

## Grunddaten

- **Entwickler:** THUNLP der Tsinghua-Universität und ModelBest (OpenBMB) [6]
- **Datum der API-Veröffentlichung:** 23.12.2026 [1]
- **Veröffentlichungsdatum der Modellgewichte:** 29.12.2026 [1]
- **Lizenz:** Apache License 2.0 [2]
- **Architektur:** 35B-A3B Mixture-of-Experts (MoE) [1]
- **Parameter insgesamt:** 35 Milliarden [6]
- **Aktive Parameter:** Etwa 3 Milliarden pro Inferenzschritt [6]
- **Kontextfenster:** 256K Token (laut Bericht von Sina) [7]
- **Offizielle Sprachkennzeichnungen:** Englisch, Chinesisch [2]
- **Veröffentlichte Formate:** BF16, GGUF, GPTQ, AWQ, INT4 [2]
- **Zielwert für Gerätespeicher:** 7,58 GiB nach Optimierung (reduziert von 42,4 GiB, Entwicklerangabe) [1]
- **Begleitende Desktop-App:** CPM-o Desktop (Apache 2.0) [5]

## Was MiniCPM-o 5.5 ist

MiniCPM-o 5.5 ist ein offenes multimodales KI-Modell, das gleichzeitig Live-Videos betrachtet, Audio anhört, spricht und externe Werkzeuge aufruft.[1][2] Das Labor für Verarbeitung natürlicher Sprache der Tsinghua-Universität (THUNLP) und das chinesische KI-Unternehmen ModelBest entwickelten das Modell im Rahmen des Projekts OpenBMB.[1][6] Die Entwickler bezeichnen MiniCPM-o 5.5 nach eigener Aussage als das weltweit erste native Vollduplex-Agentenmodell für alle Modalitäten (native full-duplex omni-modal agent model).[1][6]

ModelBest stellte MiniCPM-o 5.5 am 23. Dezember 2026 auf seiner Veranstaltung TechDay vor und schaltete eine Online-Demo sowie eine API für Entwickler frei.[1][6] Sechs Tage später, am 29. Dezember 2026, veröffentlichte OpenBMB die herunterladbaren Modellgewichte, die Dokumentation und Bereitstellungsanleitungen als Open Source.[1] Frühere Berichte von Pandaily und Sina vom 24. Dezember behandelten den Start der API, noch bevor die herunterladbaren Dateien öffentlich zugänglich waren.[6][7] Die folgende Tabelle fasst die Kernspezifikationen zusammen, die bis zum 30. Dezember 2026 auf den GitHub- und Hugging-Face-Seiten von OpenBMB sowie in Presseberichten veröffentlicht wurden.[1][2][6]

| Merkmal | Details |
| --- | --- |
| API-Veröffentlichung | 23. Dezember 2026 |
| Veröffentlichung der Modellgewichte | 29. Dezember 2026 |
| Lizenz | Apache 2.0 |
| Größe | 35 Milliarden Parameter insgesamt, etwa 3 Milliarden gleichzeitig aktiv |
| Aufgeführte Sprachen | Englisch, Chinesisch |
| Dateiformate | BF16, GGUF, GPTQ, AWQ, INT4 |

Parameter sind die angelernten internen Zahlenwerte, die ein KI-Modell nutzt, um Eingaben zu verstehen und Antworten zu erzeugen.[6] MiniCPM-o 5.5 nutzt einen Mixture-of-Experts-Aufbau (MoE), der insgesamt 35 Milliarden Parameter speichert, bei jedem Schritt jedoch nur etwa 3 Milliarden aktiviert.[6][7] Sina berichtete, dass MiniCPM-o 5.5 ein Kontextfenster von 256K Token unterstützt, was festlegt, wie viel Gesprächsverlauf das Modell aktiv behalten kann.[7]

## Wie MiniCPM-o 5.5 zuhört, spricht und handelt

MiniCPM-o 5.5 nutzt Vollduplex-Interaktion, einen wechselseitigen Kommunikationsmodus ähnlich einem Telefongespräch, bei dem beide Seiten gleichzeitig sprechen und zuhören können.[1][2] Ältere Sprachsysteme warten in der Regel darauf, dass eine Person aufhört zu sprechen, bevor sie eine Antwort verarbeiten.[2][7] MiniCPM-o 5.5 liest hingegen fortlaufend Live-Kamerabilder und Mikrofon-Audiosignale ein, selbst während es spricht oder externe Werkzeuge ausführt.[1][2]

OpenBMB erläutert, dass MiniCPM-o 5.5 auf einem Framework namens OmniAgent-Flow läuft.[1][2] OmniAgent-Flow verwendet Zeitmultiplexverfahren (time-division multiplexing, TDM), eine Planungstechnik, die jede Sekunde in schnelle Zeitfenster für Video, Audio, Sprachausgabe, logisches Schließen und Werkzeugaufrufe unterteilt.[1][2] Da sich alle Datenströme eine gemeinsame Zeitleiste teilen, passt sich das Modell sofort an, wenn Nutzende unterbrechen oder Anweisungen ändern.[1][2] Pandaily merkte an, dass bereits das Vorgängermodell MiniCPM-o 4.5 gleichzeitig zusehen, zuhören und sprechen konnte, während MiniCPM-o 5.5 logisches Schließen in Echtzeit und die Nutzung von Werkzeugen mitten im Gespräch ergänzt.[6]

Entwickler können MiniCPM-o 5.5 zudem über eine Schicht namens DuFlex anpassen.[1][2] Mit DuFlex lässt sich konfigurieren, worauf das Modell in Video- oder Bildschirmübertragungen achtet, wann es schweigt und ob Antworten als Sprachausgabe oder als visuelle Karten erscheinen.[2][6] Für längere Aufgaben veröffentlichte OpenBMB eine Open-Source-Anwendung namens CPM-o Desktop.[5] CPM-o Desktop lässt MiniCPM-o 5.5 das Live-Gespräch im Vordergrund führen, während langwierige Aufgaben in den Hintergrund verlagert werden.[1][5] Über einen Nachrichtenbus namens AgentBus koordiniert die App im Hintergrund laufende Programmierwerkzeuge wie Codex und Claude Code.[1][5]

## Ausführung von MiniCPM-o 5.5 auf Endgeräten oder Servern

OpenBMB hat MiniCPM-o 5.5 so konzipiert, dass es sowohl auf lokalen Endgeräten als auch auf Server-Inferenz-Engines ausgeführt werden kann.[1][2] Quantisierung ist ein Komprimierungsverfahren, das die Zahlenwerte eines Modells mit geringerer Genauigkeit speichert, sodass es weniger Arbeitsspeicher benötigt und schneller läuft.[2][3] Laut OpenBMB senken die Software Lookahead Expert Scheduling 2.0 (LES 2.0) und Quantisierungsoptimierungen den Speicherbedarf auf dem Endgerät um 82 Prozent, von 42,4 GiB auf 7,58 GiB.[1][2]

OpenBMB berichtet, dass diese Optimierungen die P95-Entscheidungslatenz, also die benötigte Zeit für die langsamsten 5 Prozent der Einzelbildentscheidungen, von 2,28 Sekunden auf 0,88 Sekunden verringern.[1][2] Auf Grundlage dieser Änderungen gibt OpenBMB an, dass MiniCPM-o 5.5 lokal auf einem iPad mit M4-Chip eine Vollduplex-Interaktion in Echtzeit ausführen kann.[1][2] Für Macs mit Apple Silicon verweist das Repository von CPM-o Desktop auf eine lokale Ein-Klick-Einrichtung mit Q4_K_M, für die 32 GB gemeinsamer Arbeitsspeicher und rund 23 GiB für den Download empfohlen werden.[5] Das GGUF-Repository auf Hugging Face führt komprimierte Dateien auf, darunter 21,2 GB für 4-Bit-Q4_K_M und 36,9 GB für 8-Bit-Q8_0.[3] Die unkomprimierte 16-Bit-F16-Datei ist 69,4 GB groß.[3]

Für Entwickler, die lokale Server oder Cloud-Server betreiben, nennt OpenBMB Unterstützung für vLLM, vLLM-Omni, SGLang-Omni, llama.cpp, llama.cpp-omni und Hugging Face Transformers.[1][2] Auf der offiziellen vLLM-Seite der unterstützten Modelle ist openbmb/MiniCPM-o-5_5 unter der Architektur MiniCPMO mit einem Hinweis zur Textausgabe aufgeführt.[4] OpenBMB gibt außerdem an, dass das Modell seit dem Tag der Veröffentlichung auf Chips von Huawei Ascend, Intel, AMD, MetaX, Houmo AI und Calculet läuft, wobei weitere Chips über FlagOS unterstützt werden.[1]

## Von den Entwicklern gemeldete Testergebnisse für MiniCPM-o 5.5

OpenBMB veröffentlichte Benchmark-Ergebnisse für MiniCPM-o 5.5 auf seinen GitHub- und Hugging-Face-Seiten.[1][2] Jeder Wert in der folgenden Tabelle wurde direkt von den Entwicklern gemessen und gemeldet, und OpenBMB bezeichnet die Ergebnisse als führend (state-of-the-art) unter den omnimodalen Modellen mit weniger als 100 Milliarden Parametern.[1][2]

| Test | MiniCPM-o 5.5 | Vergleichsmodell |
| --- | --- | --- |
| Omni-StreamingEval | 76,6 | Doubao-Seed-Realtime-1.0 61,5 |
| FDB v1.5 | 86,4 | GPT-Live-1 80,1 |
| FDB v3 | 60,0 | Gemini 4 Live 59,0 |

Die zuvor am 23. Dezember auf der Veranstaltung TechDay von ModelBest präsentierten Werte wichen bei zwei Benchmarks leicht ab.[6][7] Pandaily und Sina berichteten von auf dem TechDay präsentierten Werten von 75,1 bei Omni-StreamingEval und 88,3 bei FDB v1.5 sowie 60 Prozent bei FDB v3.[6][7] Pandaily berichtete zudem von Entwicklerwerten von 37 bei OmniLiveAct, einem eigenen Test von ModelBest zur Werkzeugnutzung während Live-Streams, und 87,7 beim Sprachagenten-Test tau-Voice.[6]

Sina berichtete über weitere Auswertungszahlen von ModelBest, in denen MiniCPM-o 5.5 mit dem Bild-Sprach-Modell MiniCPM-V 4.7 35B-A3B verglichen wurde.[7] In diesen Entwicklertests erzielte MiniCPM-o 5.5 im Durchschnitt 70,8 Punkte beim Bildverständnis und 79,4 Punkte bei Sprachaufgaben.[7] ModelBest präsentierte diese Ergebnisse als Beleg dafür, dass die Ergänzung von Live-Sprachfunktionen die grundlegenden Fähigkeiten bei Text und Bild bewahrt hat.[7]

## Lizenz, Downloads und Sprachunterstützung von MiniCPM-o 5.5

OpenBMB vertreibt den Programmcode und die Modellgewichte von MiniCPM-o 5.5 unter der Apache License 2.0.[1][2] Eine Softwarelizenz legt die rechtlichen Bedingungen für die Nutzung von Code oder Modelldateien fest, und Apache 2.0 erlaubt die kostenlose persönliche, wissenschaftliche und kommerzielle Nutzung bei Nennung der Urheber.[1][2] Die begleitende Anwendung CPM-o Desktop von OpenBMB wird ebenfalls unter der Apache License 2.0 veröffentlicht.[5]

Nutzende können die Dateien von MiniCPM-o 5.5 über Hugging Face und ModelScope herunterladen, während Dokumentation und Einrichtungscode auf GitHub bereitstehen.[1][2] OpenBMB stellt auf Hugging Face und ModelScope fünf Gewichtsformate zur Verfügung: BF16 für volle Genauigkeit sowie quantisierte Versionen in GGUF, GPTQ, AWQ und INT4.[2][3] Darüber hinaus veröffentlicht OpenBMB ein optionales Entwurfsmodell (draft model) namens DSpark im BF16-Format für eine schnellere Text- und Bilddekodierung, weist jedoch darauf hin, dass DSpark den Vollduplex-Modus nicht unterstützt.[2]

Auf der offiziellen Hugging-Face-Modellkarte für openbmb/MiniCPM-o-5_5 umfassen die aufgeführten Sprachmetadaten ausschließlich Englisch und Chinesisch.[2] Koreanisch taucht in den offiziellen Sprachkennzeichnungen des Modells nicht auf.[2] Unabhängig davon wird die Benutzeroberfläche von CPM-o Desktop mit sechs integrierten Menüsprachen ausgeliefert: Vereinfachtes Chinesisch, Englisch, Französisch, Russisch, Japanisch und Koreanisch.[5]

## Häufig gestellte Fragen

### Was ist MiniCPM-o 5.5?

MiniCPM-o 5.5 ist ein offenes KI-Modell der THUNLP-Gruppe der Tsinghua-Universität und von ModelBest, das gleichzeitig zusieht, zuhört, spricht und Werkzeuge aufruft. Es verwendet eine Mixture-of-Experts-Architektur mit 35 Milliarden Parametern, die pro Schritt etwa 3 Milliarden Parameter aktiviert. [1][6]

### Ist die Nutzung von MiniCPM-o 5.5 kostenlos?

Die Modellgewichte und der Programmcode von MiniCPM-o 5.5 können unter der Apache License 2.0 kostenlos heruntergeladen und genutzt werden, was sowohl die private als auch die kommerzielle Nutzung abdeckt. OpenBMB veröffentlichte die Modelldateien am 29. Dezember 2026 als Open Source, nachdem ModelBest am 23. Dezember die API gestartet hatte. [1][2]

### Wo kann ich MiniCPM-o 5.5 herunterladen?

Die Modellgewichte von MiniCPM-o 5.5 lassen sich über Hugging Face unter openbmb/MiniCPM-o-5_5 und openbmb/MiniCPM-o-5_5-gguf oder über ModelScope herunterladen. Quellcode, Einrichtungsanleitungen und API-Links sind im GitHub-Repository OpenBMB/MiniCPM-o veröffentlicht, und die Desktop-App wird unter OpenBMB/CPM-o-Desktop bereitgestellt. [1][2][3][5]

### Kann MiniCPM-o 5.5 auf einem iPad oder Laptop ausgeführt werden?

Laut OpenBMB läuft MiniCPM-o 5.5 mithilfe von LES 2.0 und Quantisierung, wodurch der Speicherbedarf auf 7,58 GiB gesenkt wird, lokal und in Echtzeit auf einem iPad mit M4-Chip. Für Macs mit Apple Silicon empfiehlt das Repository von CPM-o Desktop 32 GB gemeinsamen Arbeitsspeicher für die lokale Einrichtung mit Q4_K_M. [1][2][5]

### Wie schneidet MiniCPM-o 5.5 im Vergleich zu GPT-Live-1 und Gemini 4 Live ab?

In von OpenBMB veröffentlichten Entwicklertests erzielte MiniCPM-o 5.5 bei FDB v1.5 einen Wert von 86,4 gegenüber 80,1 für GPT-Live-1. In denselben Tests von OpenBMB erreichte MiniCPM-o 5.5 bei FDB v3 60,0 gegenüber 59,0 für Gemini 4 Live und bei Omni-StreamingEval 76,6 gegenüber 61,5 für Doubao-Seed-Realtime-1.0. [1][2]

### Unterstützt MiniCPM-o 5.5 Koreanisch?

Die offizielle Hugging-Face-Modellkarte für MiniCPM-o 5.5 führt in ihren Sprachkennzeichnungen nur Englisch und Chinesisch auf, nicht jedoch Koreanisch. Die separate Begleit-App CPM-o Desktop enthält Koreanisch unter ihren sechs integrierten Oberflächensprachen. [2][5]

## Zitierfähige Sätze

- ModelBest veröffentlichte die API für MiniCPM-o 5.5 am 23. Dezember 2026, und OpenBMB stellte die herunterladbaren Modellgewichte am 29. Dezember 2026 als Open Source bereit. [1][6]
- MiniCPM-o 5.5 wurde von der THUNLP-Gruppe der Tsinghua-Universität und ModelBest entwickelt und unter der Apache License 2.0 veröffentlicht. [1][2][6]
- MiniCPM-o 5.5 nutzt eine 35B-A3B-Mixture-of-Experts-Architektur mit insgesamt 35 Milliarden Parametern, von denen während der Inferenz etwa 3 Milliarden aktiv sind. [1][6]
- Laut OpenBMB senken On-Device-Optimierungen mit LES 2.0 den Speicherbedarf von MiniCPM-o 5.5 von 42,4 GiB auf 7,58 GiB und die P95-Entscheidungslatenz von 2,28 Sekunden auf 0,88 Sekunden, was die lokale Ausführung auf einem iPad mit M4-Chip ermöglicht. [1][2]
- In selbst gemeldeten Entwickler-Benchmarks auf GitHub und Hugging Face erzielte MiniCPM-o 5.5 Werte von 76,6 bei Omni-StreamingEval, 86,4 bei FDB v1.5 und 60,0 bei FDB v3. [1][2]
- OpenBMB veröffentlicht die Modellgewichte von MiniCPM-o 5.5 in den Formaten BF16, GGUF, GPTQ, AWQ und INT4 auf Hugging Face und ModelScope. [2][3]
- Die offizielle vLLM-Seite der unterstützten Modelle führt openbmb/MiniCPM-o-5_5 unter der Architektur MiniCPMO mit Unterstützung für Textausgabe auf. [4]
- Die Hugging-Face-Modellkarte für openbmb/MiniCPM-o-5_5 führt in ihren offiziellen Sprachmetadaten ausschließlich Englisch und Chinesisch auf. [2]

## Zeitleiste

- 2026-12-23: ModelBest stellt MiniCPM-o 5.5 auf seiner Veranstaltung TechDay vor und öffnet den Zugang zur API sowie zur Online-Demo. [1][6][7]
- 2026-12-24: Pandaily und Sina veröffentlichen Berichte über die Vorstellung von MiniCPM-o 5.5 auf dem TechDay und die selbst gemeldeten Benchmark-Werte. [6][7]
- 2026-12-29: OpenBMB veröffentlicht die Modellgewichte von MiniCPM-o 5.5 unter der Apache License 2.0 als Open Source auf Hugging Face und ModelScope. [1][2][5]
- 2026-12-30: CPM-o Desktop ergänzt eine lokale Ein-Klick-Einrichtung mit Q4_K_M für Macs mit Apple Silicon sowie die macOS-Computersteuerung LivePilot. [5]

## Quellen

1. GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while thinking and acting.. OpenBMB. https://github.com/OpenBMB/MiniCPM-o (geprüft 2026-12-30; tier 3: official site)
2. openbmb/MiniCPM-o-5_5. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5 (geprüft 2026-12-30; tier 3: official site)
3. openbmb/MiniCPM-o-5_5-gguf. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf (geprüft 2026-12-30; tier 3: official site)
4. Supported Models. vLLM. https://docs.vllm.ai/en/latest/models/supported_models/ (geprüft 2026-12-30; tier 3: official site)
5. GitHub - OpenBMB/CPM-o-Desktop: CPM-o Desktop: an open-source full-duplex omni agent harness for MiniCPM-o 5.5 and other omni models.. OpenBMB. https://github.com/OpenBMB/CPM-o-Desktop (geprüft 2026-12-30; tier 3: official site)
6. ModelBest Unveils MiniCPM-o 5.5, a Native Full-Duplex Omnimodal Agent With Mid-Conversation Tool Use. Pandaily. veröffentlicht 2026-12-24. https://pandaily.com/modelbest-minicpm-o-5-5-native-full-duplex-omnimodal-agent (geprüft 2026-12-30; tier 2: academic or news)
7. 面壁智能MiniCPM-o 5.5亮相，全双工AI迈入原生智能体时代. Sina. veröffentlicht 2026-12-24. https://cj.sina.com.cn/articles/view/3996876140/ee3b7d6c001018dck (geprüft 2026-12-30; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "MiniCPM-o 5.5." Version 53790480, 2026-12-30. https://mimirwiki.com/de/wiki/minicpm-o-5-5
---

Canonical page: [https://mimirwiki.com/de/wiki/minicpm-o-5-5](https://mimirwiki.com/de/wiki/minicpm-o-5-5)
