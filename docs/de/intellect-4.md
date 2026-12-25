---
title: "INTELLECT-4"
subtitle: "Von Prime Intellect veröffentlichtes rekursives Sprachmodell mit 284 Mrd. Parametern (13 Mrd. aktiv) unter MIT-Lizenz"
canonical_url: https://mimirwiki.com/de/wiki/intellect-4
language: de
page_class: entity
revision_sha256: d7977647bb9e73be41dd95c185ec42e888604aa69a211ba1b29c28bd156d5f1b
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/intellect-4.md
  txt: https://mimirwiki.com/de/wiki/intellect-4.txt
  json: https://mimirwiki.com/de/wiki/intellect-4.json
  jsonld: https://mimirwiki.com/de/wiki/intellect-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/intellect-4
  ko: https://mimirwiki.com/ko/wiki/intellect-4
  ja: https://mimirwiki.com/ja/wiki/intellect-4
  zh: https://mimirwiki.com/zh/wiki/intellect-4
  es: https://mimirwiki.com/es/wiki/intellect-4
  fr: https://mimirwiki.com/fr/wiki/intellect-4
  pt: https://mimirwiki.com/pt/wiki/intellect-4
  ru: https://mimirwiki.com/ru/wiki/intellect-4
  it: https://mimirwiki.com/it/wiki/intellect-4
  hi: https://mimirwiki.com/hi/wiki/intellect-4
  ar: https://mimirwiki.com/ar/wiki/intellect-4
---

> Canonical page: [https://mimirwiki.com/de/wiki/intellect-4](https://mimirwiki.com/de/wiki/intellect-4)

# INTELLECT-4

> INTELLECT-4 ist ein unter der MIT-Lizenz stehendes, rein textbasiertes MoE-Modell mit 284 Mrd. Parametern (13 Mrd. aktiv), das am 18. Dezember 2026 von Prime Intellect für langlaufende agentische Aufgaben veröffentlicht wurde. Es bietet ein Kontextfenster von 1 Mio. Token, MXFP8-Gewichte und drei Stufen für den Denkaufwand (low, high, max). In der von Prime Intellect selbst veröffentlichten Tabelle über 14 Benchmarks (unter Verwendung unterschiedlicher Harnesses je Modell) erreicht INTELLECT-4 im Gesamtdurchschnitt 54,3 % und belegt in 7 Zeilen den ersten Platz (einschließlich eines Gleichstands), kommt bei Programmieraufgaben jedoch im Schnitt nur auf 43,2 % und liegt damit hinter Inkling 2 Small (45,8 %) und GLM-5.3 Flash (45,0 %).

INTELLECT-4 (auch geschrieben als PrimeIntellect/INTELLECT-4) ist ein rekursives Sprachmodell (Recursive Language Model, RLM) auf Basis einer Mixture-of-Experts-Architektur (MoE) mit insgesamt 284 Milliarden Parametern, 13 Milliarden aktiven Parametern pro Token und einem Kontextfenster von 1 Million Token, das am 18. Dezember 2026 von Prime Intellect unter der MIT-Lizenz veröffentlicht wurde. INTELLECT-4 wurde ausgehend von DeepSeek-V4-Flash-Base auf dem Model-Factory-Stack von Prime Intellect nachtrainiert (Post-Training), verarbeitet ausschließlich Text, wird primär in MXFP8-Präzision bereitgestellt und wurde gemeinsam mit der Laufzeitumgebung (Harness) Prime Agent entwickelt, um Python-Code in einem persistenten Kernel zu schreiben und auszuführen, Werkzeuge programmatisch aufzurufen, den eigenen Kontext zu komprimieren und Teilaufgaben an Sub-Agenten zu delegieren. Der zugehörige technische Bericht (arXiv:2612.35428) wurde am 21. Dezember 2026 eingereicht und am 22. Dezember 2026 in einer überarbeiteten Version (v2) veröffentlicht.

**Auch bekannt als:** PrimeIntellect/INTELLECT-4, arXiv:2612.35428, 인텔렉트-4

## Wichtige Fakten

- **Veröffentlichung / Berichtsdaten:** Modell veröffentlicht am 18.12.2026; arXiv:2612.35428 v1 am 21.12.2026, v2 am 22.12.2026 [3]
- **Architektur / Größe:** 284 Mrd. gesamt, 13 Mrd. aktiv (MoE); 1 Mio. Token Kontext; nur Text; MXFP8 [2]
- **Basismodell / Lizenz:** DeepSeek-V4-Flash-Base; MIT-Lizenz [2]
- **RL-Trainingslauf:** 1.130 Schritte über 9,5 Tage auf 456 B200-GPUs (>5 Mio. Rollouts) [1]
- **Gesamt- / Coding-Schnitt:** 54,3 % gesamt (7/14 Zeilen führend, 1 Gleichstand); 43,2 % Coding (eigene Angaben, gemischte Harnesses) (Stand 2026-12-18) [1]

## Grunddaten

- **Entwickler:** Prime Intellect [1]
- **Veröffentlichungsdatum:** 2026-12-18 [1]
- **Technischer Bericht:** arXiv:2612.35428 (v1 2026-12-21, v2 2026-12-22; 53 Seiten) [3]
- **Architektur:** Mixture-of-Experts (DeepSeek-V4-Flash) [2]
- **Parameter:** 284 Mrd. gesamt / 13 Mrd. aktiv pro Token [2]
- **Basismodell:** deepseek-ai/DeepSeek-V4-Flash-Base [8]
- **Kontextfenster / Modalität:** 1 Mio. Token / Nur Text [2]
- **Präzision / Gewichte:** MXFP8 (separates BF16-Repository ebenfalls verlinkt) [2]
- **Denkaufwand-Stufen:** low, high, max (Standard: max) [2]
- **Lizenz:** MIT [2]
- **Bereitstellung (vLLM):** vLLM 0.37.0 erwartet (zuvor Nightly-Build erforderlich) (Stand 2026-12-25) [2]

## INTELLECT-4: Überblick, Daten und technische Spezifikationen

Prime Intellect veröffentlichte INTELLECT-4 am 18. Dezember 2026 in seinem Blog sowie auf Hugging Face (`PrimeIntellect/INTELLECT-4`) und publizierte anschließend den 53-seitigen technischen Bericht `INTELLECT-4: Technical Report` (`arXiv:2612.35428`), dessen Version 1 am 21. Dezember 2026 eingereicht und am 22. Dezember 2026 als Version 2 überarbeitet wurde.[1][2][3] Das Modell wurde durch Post-Training auf Basis von `deepseek-ai/DeepSeek-V4-Flash-Base` entwickelt, einem Basis-Checkpoint, der erstmals am 22. April 2026 auf Hugging Face veröffentlicht wurde, und unterscheidet sich von anderen Veröffentlichungen der DeepSeek-Familie wie DeepSeek-V4-Flash-0731 (dem Vergleichsmodell, das auf demselben Basis-Checkpoint aufbaut).[2][8]

Laut der offiziellen Model Card nutzt INTELLECT-4 eine Mixture-of-Experts-Architektur mit insgesamt 284 Milliarden Parametern und 13 Milliarden aktiven Parametern pro Token, unterstützt ein Kontextfenster von 1 Million Token, akzeptiert ausschließlich Texteingaben und steht unter der MIT-Lizenz.[2] Die Modellgewichte werden in MXFP8-Präzision veröffentlicht, wobei in der Model Card zusätzlich ein separates BF16-Repository (`PrimeIntellect/INTELLECT-4-BF16`) verlinkt ist; zudem unterstützt das Modell drei Modi für den Denkaufwand (Reasoning Effort): `low`, `high` und `max` (Standardeinstellung ist `max`).[2] INTELLECT-4 verzichtet auf ein Jinja-Chat-Template und erfordert stattdessen die eigene Bibliothek `renderers` von Prime Intellect, um Prompts zu erstellen sowie Werkzeugaufrufe (Tool Calls) und Denkspuren (Reasoning Traces) zu parsen.[2]

## Trainingsverfahren und Design als rekursives Sprachmodell

INTELLECT-4 wurde nativ als rekursives Sprachmodell (Recursive Language Model, RLM) trainiert und gemeinsam mit der Laufzeitumgebung Prime Agent konzipiert.[1][2] Anstatt sich ausschließlich auf reine Text-Antwort-Schleifen zu stützen, arbeitet das Modell innerhalb eines persistenten Python-REPL-Kernels, in dem es Kontext als Variablen behandelt, Werkzeuge programmatisch aus dem Code heraus aufruft, seinen eigenen Kontext komprimiert, um über das nominelle Kontextfenster hinaus weiterzuarbeiten, und Sub-Agenten für Teilaufgaben erzeugt.[1][2][6]

Nach Angaben von Prime Intellect lief die gesamte Post-Training-Pipeline auf der eigenen Plattform Model Factory, die Datengenerierung, überwachtes Feintuning (Supervised Fine-Tuning, SFT), asynchrones bestärkendes Lernen (Reinforcement Learning, RL) und Evaluierung vereint.[1] Data Factory erzeugte 5,2 Millionen SFT-Sequenzen und rund 21.400 RL-Aufgaben aus den Bereichen Softwareentwicklung, Terminal-Arbeit, Wissensarbeit in Unternehmen und Wissenschaft.[1] Das asynchrone RL erstreckte sich über 1.130 Schritte in 9,5 Tagen auf 456 NVIDIA-B200-GPUs und generierte mehr als 5 Millionen Rollouts, wobei in der Spitze über 20.000 Rollouts gleichzeitig liefen und mehr als 60.000 isolierte Prime-Sandboxes-MicroVMs aktiv waren, da einzelne Rollouts bis zu 48 Stunden dauern können.[1][3] Alle drei Denkaufwand-Stufen wurden in einem einzigen RL-Durchlauf trainiert; beim Benchmark DeepSWE stieg die Stufe `max` während des RL-Trainings von 38,0 % auf 56,6 % (Durchschnitt der letzten fünf Checkpoints), während die Stufe `low` am Ende den ursprünglichen `max`-Wert übertraf und dabei 33 % weniger Token verbrauchte.[1]

## Benchmark-Ergebnisse und Einschränkungen bei der Evaluierung

Alle nachfolgenden Benchmark-Werte sind die von Prime Intellect selbst veröffentlichten Zahlen aus dem Blogbeitrag vom 18. Dezember 2026, der Model Card und dem technischen Bericht über 14 agentische Testsuiten hinweg.[1][2][3] Bei diesem Vergleich wurden die Agenten-Harnesses nicht konstant gehalten: Prime Intellect evaluierte INTELLECT-4 in Prime Agent, GLM-5.3 Flash in Claude Code, DeepSeek-V4-Flash-0731 im DeepSeek Harness sowie Inkling 2 und Beam 1.0 in Pi, wobei für jede Tabellenzelle jeweils der höhere Wert aus einem bereits veröffentlichten Ergebnis und der eigenen Evaluierung durch Prime Intellect angegeben wurde.[1][2]

| Benchmark | INTELLECT-4 (13B/284B) | GLM-5.3 Flash (18B/320B) | DS-V4-Flash-0731 (13B/284B) | Inkling 2 Small (17B/594B) | Inkling 2 Mini (3.4B/26.4B) | Beam 1.0 (23.4B/501B) |
| --- | --- | --- | --- | --- | --- | --- |
| DeepSWE 1.1 | 58.0 | 63.7 | 54.4 | **72.1** | 48.2 | 44.4 |
| SWE-sweep | **2.35** | 0.76 | 0.47 | 2.24 | 0.54 | 0.47 |
| ProgramBench (alm. res.) | **16.5** | 16.0 | 6.5 | 14.5 | 1.0 | 2.0 |
| Terminal-Bench 2.1 | 81.0 | **84.3** | 82.7 | 81.3 | 71.6 | 80.2 |
| AutomationBench v1.0.6 | **74.5** | 70.0 | 65.3 | 64.1 | 60.0 | 64.9 |
| PI-AutomationBench | **89.5** | 87.6 | 86.9 | 85.8 | 83.9 | 82.8 |
| EnterpriseOps-Gym | 45.0 | 39.9 | 42.7 | **46.8** | 42.0 | 43.3 |
| APEX-Agents 1.1 (pass@1) | **64.3** | 52.8 | 55.3 | 56.2 | 51.9 | 48.8 |
| GDP.pdf 1.0 | 16.3 | 15.4 | 11.0 | **25.2** | 10.5 | 11.6 |
| PI-OfficeQA v2 | **76.3** | 73.1 | 70.8 | **76.3** | 49.0 | 58.7 |
| HLE-Diamond (nur Text) | **68.3** | 42.9 | 63.9 | 64.3 | 42.9 | 40.3 |
| RuneScapeBench (30m log-skill) | 5.19 | 3.83 | 4.20 | 5.01 | 3.93 | **5.26** |
| FutureSim (Brier Skill) | 0.117 | 0.111 | 0.074 | **0.126** | 0.024 | 0.111 |
| GameDevBench | 58.1 | **60.4** | 44.7 | 58.9 | 33.9 | 45.9 |

Insgesamt meldet Prime Intellect für INTELLECT-4 einen ungewichteten Mittelwert von 54,3 %, womit es vor Inkling 2 Small (54,0 %), GLM-5.3 Flash (49,3 %), DeepSeek-V4-Flash-0731 (48,0 %), Beam 1.0 (45,3 %) und Inkling 2 Mini (40,9 %) liegt. INTELLECT-4 führt dabei in 7 von 14 Zeilen (sechs alleinige Spitzenplätze und ein Gleichstand mit Inkling 2 Small bei PI-OfficeQA v2 mit 76,3) und übertrifft das auf demselben Basismodell beruhende DeepSeek-V4-Flash-0731 in 13 von 14 Testsuiten.[1][2][3] In derselben Aufschlüsselung nach Kategorien verzeichnet INTELLECT-4 bei Programmieraufgaben (Coding) jedoch einen Mittelwert von 43,2 % und liegt damit sowohl hinter Inkling 2 Small (45,8 %) als auch hinter GLM-5.3 Flash (45,0 %), während es im Bereich Wissensarbeit (Knowledge Work) mit 62,0 % gegenüber 59,8 % von Inkling 2 Small führt.[1] In der Model Card wird darauf hingewiesen, dass es sich bei PI-AutomationBench und PI-OfficeQA v2 um von Prime Intellect selbst geprüfte Varianten mit korrigierten Aufgabenspezifikationen handelt und dass das reine Textmodell bei GDP.pdf mittels LiteParse extrahierten Text liest.[2] Eine unabhängige Analyse von P.K. Sharma vom 19. Dezember 2026 ergab, dass der ungerundete Gesamtvorsprung gegenüber Inkling 2 Small lediglich 0,35 Punkte beträgt (sodass eine Verschiebung um 4,9 Punkte in einer einzigen Zeile die Führung umkehren könnte), und berichtete zudem, dass zu diesem Zeitpunkt weder Artificial Analysis noch der Vals Index INTELLECT-4 führten.[7]

## Open-Source-Stack und Anforderungen für die Bereitstellung mit vLLM

Neben den Modellgewichten nennt Prime Intellect fünf Open-Source-Repositories im Umfeld von INTELLECT-4: `prime-rl`, `verifiers`, `prime-agent`, `nano-rlm` und `renderers`.[2] Das Repository `prime-rl` (Apache 2.0) stellt eine Infrastruktur für asynchrones RL und SFT bereit, die FSDP2, vLLM, Experten- und Kontextparallelität, Training in FP8/MXFP8/NVFP4 sowie ein `intellect-4`-Rezept unterstützt.[4] Die Bibliothek `verifiers` verwaltet RL-Umgebungen und Evaluierungen, die an den Environments Hub von Prime Intellect und an `prime-rl` angebunden sind.[5] `prime-agent` (MIT-Lizenz) implementiert das persistente Python-REPL-Harness mit über `rlm.spawn(...)` erzeugten Sub-Agenten, Daemon-gestützter Kontinuität, fortlaufenden Harness-Zustandsaktualisierungen über `/refine` sowie den Modi `/goal` und `/autonomous`; die zugehörige Dokumentation warnt davor, dass die Worker- und Kernel-Prozesse keine Sicherheits-Sandbox darstellen, da vom Modell generierter Python-Code und Shell-Befehle mit den Berechtigungen des Benutzers ausgeführt werden.[6]

Für das Self-Hosting gibt die Model Card die Bereitstellung über vLLM mit den Flags `--tokenizer-mode intellect4`, `--reasoning-parser intellect4`, `--tool-call-parser intellect4` und `--enable-auto-tool-choice` vor, ergänzt durch ein Beispiel mit `--tensor-parallel-size 4` und `--kv-cache-dtype fp8`.[2] Die Unterstützung befindet sich im `main`-Zweig von vLLM und wird für vLLM `0.37.0` erwartet; bis zum Erscheinen dieser Version müssen Nutzer einen Nightly-Build von vLLM installieren.[2] Prime Intellect empfiehlt als Sampling-Parameter eine Temperatur von `1.0` und einen Top-p-Wert von `0.95`.[2] Laut dem Blogbeitrag zur Veröffentlichung ist INTELLECT-4 darüber hinaus über Prime Inference und OpenRouter zugänglich.[1]

## Unbestätigte Details und Abgrenzung

Mit Stand vom 25. Dezember 2026 sind in den zitierten Quellen weder unabhängige Reproduktionen der 14 Benchmark-Werte von INTELLECT-4 durch Dritte noch Evaluierungsergebnisse für die koreanische Sprache oder das vollständige SFT-Rechenbudget beziehungsweise die Trainingskosten in US-Dollar bestätigt.[1][2][3][7] In der offiziellen Model Card wird vermerkt, dass der vollständige Umfang der unterstützten Sprachen über Englisch hinaus noch nicht abschließend festgelegt ist, und Prime Intellect hat weder die 5,2 Millionen SFT-Sequenzen noch die rund 21.400 von Data Factory generierten RL-Aufgaben veröffentlicht.[1][2] Ob alle Konkurrenzmodelle innerhalb von Prime Agent andere Werte erzielen würden oder wie INTELLECT-4 im Vergleich zu Mitbewerbern unter einem einzigen standardisierten Harness über alle 14 Testsuiten hinweg abschneidet, geht aus der öffentlich publizierten Ergebnistabelle nicht hervor.[1][2][3]

## Häufig gestellte Fragen

### Was ist INTELLECT-4 und wann wurde es veröffentlicht?

INTELLECT-4 ist ein unter der MIT-Lizenz stehendes rekursives Sprachmodell mit 284 Mrd. Parametern (davon 13 Mrd. aktiv), das am 18. Dezember 2026 von Prime Intellect veröffentlicht wurde. Der zugehörige technische Bericht (arXiv:2612.35428) wurde am 21. Dezember 2026 eingereicht und am 22. Dezember 2026 in der überarbeiteten Version v2 vorgelegt. [1][2][3]

### Wie lauten Parameteranzahl, Kontextfenster und Basismodell von INTELLECT-4?

INTELLECT-4 verfügt in einer Mixture-of-Experts-Architektur über insgesamt 284 Milliarden Parameter bei 13 Milliarden aktiven Parametern pro Token, ein Kontextfenster von 1 Million Token, reine Texteingabe, MXFP8-Gewichte (sowie ein verlinktes BF16-Repository) und drei Modi für den Denkaufwand (low, high und max). Es wurde per Post-Training aus deepseek-ai/DeepSeek-V4-Flash-Base entwickelt. [2][8]

### Ist INTELLECT-4 besser als Inkling 2 Small und GLM-5.3 Flash?

In der von Prime Intellect selbst veröffentlichten Tabelle mit 14 Benchmarks (in der für jedes Modell unterschiedliche Harnesses verwendet wurden) belegt INTELLECT-4 mit 54,3 % insgesamt den ersten Platz vor Inkling 2 Small (54,0 %) und GLM-5.3 Flash (49,3 %) und führt in 7 von 14 Zeilen einschließlich eines Gleichstands. Bei den Programmier-Benchmarks erreicht INTELLECT-4 im Schnitt jedoch nur 43,2 % und liegt damit sowohl hinter Inkling 2 Small (45,8 %) als auch hinter GLM-5.3 Flash (45,0 %); unabhängige Reproduktionen der Benchmarks sind bislang nicht bestätigt. [1][2][7]

### Wie führt man INTELLECT-4 lokal mit vLLM aus?

Für das Self-Hosting von INTELLECT-4 ist vLLM mit den intellect4-Flags für Tokenizer-Modus, Reasoning-Parser und Tool-Call-Parser erforderlich; die offizielle Unterstützung wird in vLLM 0.37.0 erwartet (vorher wird ein Nightly-Build von vLLM benötigt). Die Model Card nutzt 4-fache Tensorparallelität, einen FP8-KV-Cache sowie empfohlene Sampling-Einstellungen mit einer Temperatur von 1,0 und einem Top-p-Wert von 0,95. [2]

### Welche Open-Source-Werkzeuge hat Prime Intellect zusammen mit INTELLECT-4 veröffentlicht?

Prime Intellect ergänzt die unter der MIT-Lizenz stehenden Modellgewichte um prime-rl (asynchrones RL/SFT-Framework unter Apache 2.0), verifiers (Bibliothek für RL-Umgebungen), prime-agent (MIT-lizenziertes RLM-Harness), nano-rlm und renderers. Der Trainingsdatensatz selbst wird nicht als veröffentlicht aufgeführt. [1][2][4][5][6]

### Wie wurde INTELLECT-4 trainiert?

INTELLECT-4 durchlief zunächst ein überwachtes Feintuning (SFT) auf 5,2 Millionen Sequenzen aus Data Factory und anschließend ein asynchrones Reinforcement Learning über 1.130 Schritte in 9,5 Tagen auf 456 B200-GPUs. Der RL-Lauf verarbeitete rund 21.400 Aufgaben und erzeugte mehr als 5 Millionen Rollouts auf zeitweise über 60.000 isolierten MicroVMs. [1][3]

## Zitierfähige Sätze

- Prime Intellect veröffentlichte INTELLECT-4 am 18. Dezember 2026 unter der MIT-Lizenz und reichte am 21. Dezember 2026 den technischen Bericht arXiv:2612.35428 ein (überarbeitet als v2 am 22. Dezember 2026). [1][2][3]
- INTELLECT-4 ist ein rein textbasiertes Mixture-of-Experts-Modell mit insgesamt 284 Mrd. und 13 Mrd. aktiven Parametern, einem Kontextfenster von 1 Mio. Token, MXFP8-Gewichten sowie den Denkaufwand-Einstellungen low, high und max, das per Post-Training aus DeepSeek-V4-Flash-Base hervorging. [2][8]
- Das asynchrone Reinforcement Learning für INTELLECT-4 lief über 1.130 Schritte in 9,5 Tagen auf 456 NVIDIA-B200-GPUs mit mehr als 5 Millionen Rollouts. [1][3]
- In dem von Prime Intellect selbst veröffentlichten Vergleich über 14 Benchmarks mit unterschiedlichen Harnesses je Modell erzielt INTELLECT-4 im Gesamtschnitt 54,3 % (führend in 7 von 14 Zeilen einschließlich eines Gleichstands bei 76,3 in PI-OfficeQA v2) und 62,0 % im Bereich Wissensarbeit. [1][2][3]
- In derselben Benchmark-Aufschlüsselung von Prime Intellect erreicht INTELLECT-4 bei Programmier-Benchmarks im Durchschnitt 43,2 % und liegt damit hinter Inkling 2 Small (45,8 %) und GLM-5.3 Flash (45,0 %). [1]
- Das Self-Hosting von INTELLECT-4 mit vLLM erfordert den intellect4-Tokenizer-Modus, -Reasoning-Parser und -Tool-Call-Parser; Unterstützung wird für vLLM 0.37.0 erwartet, wobei vor diesem Release ein Nightly-Build erforderlich ist. [2]

## Zeitleiste

- 2026-04-22: Der Checkpoint DeepSeek-V4-Flash-Base wird von deepseek-ai auf Hugging Face veröffentlicht. [8]
- 2026-12-18: Prime Intellect veröffentlicht die Modellgewichte von INTELLECT-4 (MIT-Lizenz) zusammen mit einem Ankündigungs-Blogbeitrag. [1][2]
- 2026-12-21: Prime Intellect reicht INTELLECT-4: Technical Report (arXiv:2612.35428 v1) ein. [3]
- 2026-12-22: INTELLECT-4: Technical Report wird auf Version 2 überarbeitet (arXiv:2612.35428v2). [3]

## Quellen

1. INTELLECT-4. Prime Intellect. veröffentlicht 2026-12-18. https://www.primeintellect.ai/blog/intellect-4 (geprüft 2026-12-25; tier 3: official site)
2. PrimeIntellect/INTELLECT-4 · Hugging Face. Prime Intellect (Hugging Face). veröffentlicht 2026-12-18. https://huggingface.co/PrimeIntellect/INTELLECT-4 (geprüft 2026-12-25; tier 3: official site)
3. [2612.35428] INTELLECT-4: Technical Report. arXiv. veröffentlicht 2026-12-21. https://arxiv.org/abs/2612.35428 (geprüft 2026-12-25; tier 2: academic or news)
4. GitHub - PrimeIntellect-ai/prime-rl: Agentic RL Training at Scale. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-rl (geprüft 2026-12-25; tier 3: official site)
5. GitHub - PrimeIntellect-ai/verifiers: Our library for RL environments and evaluations. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/verifiers (geprüft 2026-12-25; tier 3: official site)
6. GitHub - PrimeIntellect-ai/prime-agent: A self-improving RLM agent for general and long-running work. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-agent (geprüft 2026-12-25; tier 3: official site)
7. Prime Intellect: INTELLECT-4 leads 7 of 14 rows of its own table | P.K. Sharma. P.K. Sharma. veröffentlicht 2026-12-19. https://www.pk-sharma.com/briefing/prime-intellect-says-intellect-4-284b-open-model-leads-7-of-14-rows-of-its-own-table-one-a-tie (geprüft 2026-12-25; tier 2: academic or news)
8. deepseek-ai/DeepSeek-V4-Flash-Base · Hugging Face. DeepSeek (Hugging Face). veröffentlicht 2026-04-22. https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Base (geprüft 2026-12-25; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "INTELLECT-4." Version d7977647, 2026-12-25. https://mimirwiki.com/de/wiki/intellect-4
---

Canonical page: [https://mimirwiki.com/de/wiki/intellect-4](https://mimirwiki.com/de/wiki/intellect-4)
