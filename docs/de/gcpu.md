---
title: "GCPU"
subtitle: "Open-Source-Laufzeitumgebung, die KI-Agenten-Scheduling, virtuelle Dateisysteme und Werkzeuge im VRAM von NVIDIA-GPUs ausführt"
canonical_url: https://mimirwiki.com/de/wiki/gcpu
language: de
page_class: entity
revision_sha256: ddc5e0dc6c2360110dfeab5602bb73cbd44b36d24f2479ec4fb62233e674068d
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/gcpu.md
  txt: https://mimirwiki.com/de/wiki/gcpu.txt
  json: https://mimirwiki.com/de/wiki/gcpu.json
  jsonld: https://mimirwiki.com/de/wiki/gcpu.jsonld
translations:
  en: https://mimirwiki.com/wiki/gcpu
  ko: https://mimirwiki.com/ko/wiki/gcpu
  ja: https://mimirwiki.com/ja/wiki/gcpu
  zh: https://mimirwiki.com/zh/wiki/gcpu
  es: https://mimirwiki.com/es/wiki/gcpu
  fr: https://mimirwiki.com/fr/wiki/gcpu
  pt: https://mimirwiki.com/pt/wiki/gcpu
  ru: https://mimirwiki.com/ru/wiki/gcpu
  it: https://mimirwiki.com/it/wiki/gcpu
  hi: https://mimirwiki.com/hi/wiki/gcpu
  ar: https://mimirwiki.com/ar/wiki/gcpu
---

> Canonical page: [https://mimirwiki.com/de/wiki/gcpu](https://mimirwiki.com/de/wiki/gcpu)

# GCPU

> Mitte Dezember 2026 in Tech-Medien breit aufgegriffen, hält GCPU Agenten-Arbeitsbereiche und Werkzeuge im VRAM, um Round Trips zur Host-CPU zu vermeiden. Die Benchmarks auf A100 melden 80 ms TTFT bei 16 Nutzern (vs. 193 ms bei vLLM) sowie 0,72 s vs. 94,0 s für 1.000 sequenzielle Werkzeugdurchläufe. Unabhängige Analysen weisen darauf hin, dass die Behauptung „130x schneller“ eine persistente VRAM-Sandbox mit dem Start einer neuen Linux-bwrap-Sandbox pro Durchlauf vergleicht, dass sich der Vorsprung bei Python-Aufgaben auf etwa 3,5x verringert und dass auf A100-GPUs keine hardwareseitige Speicherverschlüsselung vorhanden ist. Der Standort der Entwickler und allgemeine Beschleunigungen bleiben unbestätigt.

GCPU ist eine experimentelle Laufzeitumgebung unter der Apache-2.0-Lizenz von Generated Computers. Sie führt ein KI-Modell, einen Agenten-Scheduler, ein virtuelles Dateisystem und Entwicklerwerkzeuge (bash, git, python3, sqlite3) innerhalb eines einzigen persistenten CUDA-Graphen auf einer NVIDIA-GPU aus und friert den CPU-Bootprozess nach dem Start ein.

**Auch bekannt als:** Generated Computers GCPU, GCPU GPU-Agenten-OS

## Wichtige Fakten

- **Projekt / Lizenz:** Generated Computers / Apache 2.0 (Python, CUDA, C++) [1]
- **Kernmechanismus:** Persistenter CUDA-Graph mit Modell, Scheduler, VRAM-VFS und Werkzeugen (bash/git/python3/sqlite3) [1]
- **Getestete Hardware:** NVIDIA A100-SXM4-80GB (CUDA 12.8; CPU-Bootprozess per SIGSTOP angehalten) [2]
- **Gemeldete A100-Benchmarks:** 80 ms vs. 193 ms TTFT (16 Nutzer); 0,72 s vs. 94,0 s (1.000 Werkzeugdurchläufe) [1]
- **Sicherheitshinweis:** Root auf dem Host kann A100-Arbeitsbereiche lesen; hardwarebasiertes MIG und CC sind nicht getestet [3]

## Grunddaten

- **Name:** GCPU [1]
- **Entwickler:** Generated Computers [1]
- **Lizenz:** Apache 2.0 [1]
- **Hauptsprachen:** Python, CUDA, C++ [6]
- **Zielplattform:** NVIDIA-GPUs (hauptsächlich auf A100-SXM4-80GB getestet) [1]
- **Speicherbedarf:** ca. 160 MiB pro Agent (zuzüglich Modellgewichte) [2]

## GPU-residente Architektur und Ausführungsschleife

Herkömmliche KI-Agenten-Stacks führen das Modell auf der GPU aus und übergeben die Ergebnisse dann über den Host-Speicher an die CPU, um Shell-Befehle auszuführen, Dateien zu prüfen oder Tests durchzuführen, bevor die Ausgaben zurück an die GPU gehen.[1][4] GCPU verlagert den Scheduler, den Speicher pro Agent, ein virtuelles Dateisystem im VRAM (sbx_vfs.h) sowie GPU-residente Versionen von bash, git, python3 und sqlite3 in einen einzigen persistenten CUDA-Graphen auf einer NVIDIA-GPU.[1][2][6] Nach dem Booten des Systems und dem Laden der Modellgewichte (auf Basis eines vLLM-0.32-Workflows, der standardmäßig etwa 160 MiB pro Agent benötigt) wird der Host-Bootprozess per SIGSTOP angehalten, während die GPU Agenten-Scheduling, Decodierung und Werkzeugdurchläufe intern ausführt.[1][2]

## Gemeldete Benchmarks im Vergleich mit unabhängigem Kontext

Auf einer NVIDIA A100-SXM4-80GB meldet das README von GCPU 80 ms Time-to-first-Token (TTFT) bei 16 gleichzeitigen Nutzern gegenüber 193 ms bei vLLM, 37,5 ms beim Fortsetzen eines Mehrrunden-Dialogs gegenüber 58,0 ms, 0,00 CPU-Kerne bei 2.471 Tokens/s während der Bereitstellung sowie 0,72 Sekunden gegenüber 94,0 Sekunden für 1.000 sequenzielle Werkzeugdurchläufe (rund 130-fach schneller).[1] Unabhängige Analysen von Tokenstrom und TechMeasured vom 16. bis 17. Dezember 2026 stellten klar, dass sich die Schlagzeile „130x schneller“ auf den Overhead beim Start der Sandbox bezieht: GCPU nutzt eine bereits geöffnete VRAM-Sandbox weiter, während die Vergleichsbasis für jeden Befehl eine neue Linux-bwrap-Sandbox startet.[5][6] Tokenstrom merkte an, dass sich der Vorsprung bei aufwendigeren Python-Workloads auf den Faktor 3,5 über 8 CPU-Kerne verringert, die reine Decodierung innerhalb von etwa 1 % von vLLM bleibt und ein Test von Qwen4-35B-A3B auf einer H100 zeigte, dass GCPU bei Batch-Größe 1 um 14,9 % langsamer und bei Batch-Größe 64 um 27,1 % schneller war.[5]

## Isolationsgrenzen und Hardwarebeschränkungen

Die eigene Sicherheitsdokumentation von GCPU weist darauf hin, dass Softwareprüfungen die Arbeitsbereiche der Agenten lexikalisch innerhalb des VRAM-Dateisystems isolieren und bei aktivierter externer Ausführung einen bwrap/seccomp-Host-Jail verwenden. NVIDIA-A100-GPUs besitzen jedoch keinen hardwareseitigen Confidential-Computing-(CC-)Modus und wurden mit deaktiviertem MIG getestet.[3] Folglich kann Root auf dem Host-Rechner auch im verschlüsselten Softwaremodus den Arbeitsbereich jedes Agenten lesen.[3][5][6] Der Betrieb von Nicht-A100-GPUs erfordert das Überschreiben der ARCH-Einstellungen, Consumer-GPUs sind nicht offiziell getestet, und der tokenbasierte Werkzeugaufruf von GCPU ist für den vollständigen GPU-residenten Agentenmodus an die Tokenizer-Formate von Qwen3.5 und Qwen4 gekoppelt.[2][5]

## Unbestätigte Angaben zur Organisation und Verallgemeinerbarkeit

Stand 18. Dezember 2026 sind der Standort und die Unternehmensstruktur von Generated Computers, die Leistung im Produktionsmaßstab bei allgemeinen Programmier- und Unternehmensworkloads außerhalb kontrollierter Skripte sowie die hardwaregestützte Isolation mittels NVIDIA MIG oder Confidential Computing unbestätigt.[3][5][6]

## Häufig gestellte Fragen

### Was macht GCPU anders als gängige KI-Agenten-Setups?

GCPU legt das Modell, den Scheduler, das virtuelle Dateisystem sowie Versionen von bash, git, python3 und sqlite3 in einen persistenten CUDA-Graphen im VRAM einer NVIDIA-GPU. Der CPU-Bootprozess wird nach dem Start eingefroren, damit während der Werkzeugdurchläufe keine Round Trips zum Host anfallen. [1][2]

### Was misst der Benchmark „130x schneller“ von GCPU eigentlich?

Unabhängige Faktenchecks erklären, dass er 1.000 sequenzielle Werkzeugdurchläufe vergleicht, bei denen eine offene VRAM-Sandbox wiederverwendet wird (0,72 s), mit dem Start einer neuen Linux-bwrap-Sandbox bei jedem Durchlauf (94,0 s). Bei echten Python-Aufgaben sinkt der Geschwindigkeitsvorteil auf etwa 3,5x über 8 CPU-Kerne. [1][5][6]

### Welche GPUs und Modelle sind mit GCPU offiziell getestet?

Die NVIDIA A100-SXM4-80GB ist die wichtigste vollständig getestete Karte (Consumer-GPUs sind nicht offiziell getestet). Der vollständige GPU-residente Werkzeugmodus setzt auf die Tokenizer- und Werkzeugaufruf-Formate von Qwen3.5 und Qwen4, während andere Modelle nur im reinen Chat-API-Modus laufen. [1][2][5]

### Ist GCPU hardwareseitig gegen einen kompromittierten Host-Rechner isoliert?

Nein. Laut der Sicherheitsdokumentation von GCPU kann Root auf dem Host auf getesteten A100-GPUs den Arbeitsbereich jedes Agenten lesen, weil diese kein hardwareseitiges Confidential Computing unterstützen. Die Hardwaremodi MIG und CC sind nicht getestet. [3][5][6]

## Zitierfähige Sätze

- GCPU ist ein Open-Source-Projekt unter Apache-2.0-Lizenz von Generated Computers, das Modelldecodierung, Scheduling, ein virtuelles Dateisystem im VRAM sowie die Werkzeuge bash, git, python3 und sqlite3 innerhalb eines persistenten CUDA-Graphen auf einer NVIDIA-GPU ausführt. [1][2][6]
- Auf einer A100-SXM4-80GB meldet GCPU 80 ms vs. 193 ms TTFT bei 16 Nutzern sowie 0,72 s vs. 94,0 s für 1.000 sequenzielle Werkzeugdurchläufe. [1][4]
- Unabhängige Analysen stellten klar, dass die Zahl 130x die Wiederverwendung einer persistenten Sandbox im Vergleich zum Neustart einer bwrap-Sandbox widerspiegelt. Der Vorsprung verringert sich bei Python-Aufgaben auf etwa 3,5x, und die Ergebnisse von Qwen4-35B-A3B auf einer H100 liegen bei Batch-Größe 1 um 14,9 % hinter vLLM und bei Batch-Größe 64 um 27,1 % davor. [5][6]
- Die Sicherheitsdokumentation von GCPU weist darauf hin, dass hardwareseitiges MIG und Confidential Computing nicht getestet sind und dass Root auf dem Host auf A100-GPUs die Arbeitsbereiche der Agenten lesen kann. [3][5][6]

## Zeitleiste

- 2026-12-14: Ein technischer Beitrag hebt die GPU-residente Werkzeugdurchlauf-Architektur von GCPU für Coding-Agenten hervor. [7]
- 2026-12-16: Tom's Hardware und Tokenstrom veröffentlichen Berichte und Benchmark-Faktenchecks zur 130x-Behauptung von GCPU bezüglich der Sandbox. [4][5]
- 2026-12-18: TechMeasured prüft die Methodik der A100-Benchmarks von GCPU und die Grenzen des Host-Root-Zugriffs im Hinblick auf die Sicherheit. [6]

## Quellen

1. Generated-Computers/GCPU README. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/README.md (geprüft 2026-12-18; tier 3: official site)
2. GCPU Documentation - RUNNING.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/RUNNING.md (geprüft 2026-12-18; tier 3: official site)
3. GCPU Documentation - SECURITY_DEPLOYMENT.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/SECURITY_DEPLOYMENT.md (geprüft 2026-12-18; tier 3: official site)
4. Developers build an open-source OS that runs AI agents inside an Nvidia GPU. Tom's Hardware. veröffentlicht 2026-12-16. https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu (geprüft 2026-12-18; tier 2: academic or news)
5. GCPU fact-check: what's really behind '130x faster' for an agent OS on the GPU. Tokenstrom. veröffentlicht 2026-12-16. https://tokenstrom.com/posts/gcpu-fact-check-what-s-really-behind-130x-faster-for-an-agent-os-on-th/ (geprüft 2026-12-18; tier 2: academic or news)
6. GCPU runs AI agents, Bash, Git and Python inside an Nvidia GPU. What the 130x claim measures, and the limits. TechMeasured. veröffentlicht 2026-12-18. https://techmeasured.com/repos/gcpu-open-source-agent-os-inside-nvidia-gpu-130x-sandbox-claim-what-it-measures-limits (geprüft 2026-12-18; tier 2: academic or news)
7. GCPU keeps a coding agent's tool turns on the GPU. Guangba Yu. veröffentlicht 2026-12-14. https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/ (geprüft 2026-12-18; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "GCPU." Version ddc5e0dc, 2026-12-18. https://mimirwiki.com/de/wiki/gcpu
---

Canonical page: [https://mimirwiki.com/de/wiki/gcpu](https://mimirwiki.com/de/wiki/gcpu)
