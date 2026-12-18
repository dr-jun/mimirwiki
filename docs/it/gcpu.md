---
title: "GCPU"
subtitle: "Runtime open source che esegue la pianificazione degli agenti IA, i filesystem virtuali e gli strumenti all'interno della VRAM delle GPU NVIDIA"
canonical_url: https://mimirwiki.com/it/wiki/gcpu
language: it
page_class: entity
revision_sha256: ccbaf13dde22c97d5c282f48a0a0aa6814ac38b8383ae540097fa7c40c3d1037
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/gcpu.md
  txt: https://mimirwiki.com/it/wiki/gcpu.txt
  json: https://mimirwiki.com/it/wiki/gcpu.json
  jsonld: https://mimirwiki.com/it/wiki/gcpu.jsonld
translations:
  en: https://mimirwiki.com/wiki/gcpu
  ko: https://mimirwiki.com/ko/wiki/gcpu
  ja: https://mimirwiki.com/ja/wiki/gcpu
  zh: https://mimirwiki.com/zh/wiki/gcpu
  es: https://mimirwiki.com/es/wiki/gcpu
  de: https://mimirwiki.com/de/wiki/gcpu
  fr: https://mimirwiki.com/fr/wiki/gcpu
  pt: https://mimirwiki.com/pt/wiki/gcpu
  ru: https://mimirwiki.com/ru/wiki/gcpu
  hi: https://mimirwiki.com/hi/wiki/gcpu
  ar: https://mimirwiki.com/ar/wiki/gcpu
---

> Canonical page: [https://mimirwiki.com/it/wiki/gcpu](https://mimirwiki.com/it/wiki/gcpu)

# GCPU

> Ampiamente riportato dai media tecnologici a metà dicembre 2026, GCPU mantiene gli spazi di lavoro degli agenti e gli strumenti in VRAM per evitare i passaggi di andata e ritorno con la CPU dell'host. I suoi benchmark su A100 riportano un tempo al primo token (TTFT) di 80 ms con 16 utenti (contro 193 ms di vLLM) e 0,72 s contro 94,0 s per 1.000 turni sequenziali di strumenti. Analisi indipendenti rilevano che il confronto «130 volte più veloce» mette a confronto un sandbox persistente in VRAM con l'avvio di un nuovo sandbox bwrap Linux per ogni turno, si riduce a circa 3,5x su attività Python e non include la crittografia hardware della memoria sulle GPU A100. La sede dello sviluppatore e le accelerazioni generali restano non confermate.

GCPU è un runtime sperimentale open source con licenza Apache 2.0, sviluppato da Generated Computers, progettato per eseguire in un unico grafo CUDA persistente su una GPU NVIDIA un modello IA, uno scheduler degli agenti, un filesystem virtuale e strumenti per sviluppatori (bash, git, python3, sqlite3), congelando il processo di boot della CPU dopo l'avvio.

**Noto anche come:** Generated Computers GCPU, GCPU GPU agent OS

## Fatti chiave

- **Progetto / Licenza:** Generated Computers / Apache 2.0 (Python, CUDA, C++) [1]
- **Meccanismo principale:** Grafo CUDA persistente che contiene modello, scheduler, VFS in VRAM e strumenti (bash/git/python3/sqlite3) [1]
- **Hardware testato:** NVIDIA A100-SXM4-80GB (CUDA 12.8; processo di boot della CPU sospeso tramite SIGSTOP) [2]
- **Benchmark A100 riportati:** 80 ms contro 193 ms di TTFT (16 utenti); 0,72 s contro 94,0 s (1.000 turni di strumenti) [1]
- **Avvertenza sulla sicurezza:** L'utente root dell'host può leggere gli spazi di lavoro sulle A100; MIG hardware e CC non sono stati testati [3]

## Dati essenziali

- **Nome:** GCPU [1]
- **Sviluppatore:** Generated Computers [1]
- **Licenza:** Apache 2.0 [1]
- **Linguaggi principali:** Python, CUDA, C++ [6]
- **Piattaforma di destinazione:** GPU NVIDIA (testata principalmente su A100-SXM4-80GB) [1]
- **Overhead di memoria:** ~160 MiB per agente (oltre ai pesi del modello) [2]

## Architettura residente in GPU e ciclo di esecuzione

Gli stack convenzionali per agenti IA invocano il modello sulla GPU, poi trasferiscono i risultati tramite la memoria host alla CPU per eseguire comandi shell, ispezionare file o eseguire test, prima di rimandare gli output alla GPU.[1][4] GCPU sposta lo scheduler, la memoria per agente, un filesystem virtuale in VRAM (sbx_vfs.h) e versioni residenti in GPU di bash, git, python3 e sqlite3 all'interno di un unico grafo CUDA persistente su una GPU NVIDIA.[1][2][6] Dopo l'avvio del sistema e il caricamento dei pesi del modello (basato su un flusso di lavoro vLLM 0.32, che richiede per impostazione predefinita circa 160 MiB per agente), il processo di boot dell'host viene sospeso tramite SIGSTOP mentre la GPU esegue internamente la pianificazione degli agenti, la decodifica e i turni di strumenti.[1][2]

## Benchmark riportati e contesto indipendente

Su una NVIDIA A100-SXM4-80GB, il README di GCPU riporta un tempo al primo token (TTFT) di 80 ms con 16 utenti simultanei, contro i 193 ms di vLLM, una ripresa multi-turno in 37,5 ms contro 58,0 ms, un utilizzo della CPU di 0,00 core con 2.471 token/s durante il servizio, e 0,72 secondi contro 94,0 secondi per 1.000 turni sequenziali di strumenti (circa 130 volte più veloce).[1] Analisi indipendenti pubblicate da Tokenstrom e TechMeasured tra il 16 e il 17 dicembre 2026 hanno chiarito che il titolo «130 volte più veloce» misura il sovraccarico di avvio del sandbox: GCPU riutilizza un sandbox VRAM già aperto, mentre il confronto avvia un nuovo sandbox bwrap Linux per ogni comando.[5][6] Tokenstrom ha osservato che, con carichi di lavoro Python più pesanti, il vantaggio si riduce a 3,5x su 8 core CPU, che la sola decodifica resta entro circa l'1% di vLLM e che un test su H100 con Qwen4-35B-A3B ha mostrato GCPU più lento del 14,9% rispetto a vLLM con batch 1 e più veloce del 27,1% con batch 64.[5]

## Limiti di isolamento e dell'hardware

La documentazione di sicurezza di GCPU osserva che, sebbene i controlli software isolino lessicalmente gli spazi di lavoro degli agenti all'interno del filesystem in VRAM e utilizzino una gabbia host bwrap/seccomp quando è abilitata l'esecuzione esterna, le GPU NVIDIA A100 non dispongono della modalità hardware Confidential Computing (CC) e sono state testate con MIG disabilitato.[3] Di conseguenza, l'utente root della macchina host può comunque leggere lo spazio di lavoro di ogni agente anche in modalità software crittografata.[3][5][6] L'esecuzione su GPU non A100 richiede la sovrascrittura delle impostazioni ARCH, le GPU consumer non sono ufficialmente testate e la chiamata di strumenti basata su token-id di GCPU è accoppiata ai formati di tokenizer Qwen3.5 e Qwen4 per la modalità agente completa in GPU.[2][5]

## Dettagli non confermati sull'organizzazione e sulla generalizzabilità

Al 18 dicembre 2026, restano non confermate la sede geografica e la struttura societaria di Generated Computers, le prestazioni su scala di produzione per la codifica generica e i carichi di lavoro aziendali al di fuori di script controllati, e l'isolamento imposto dall'hardware tramite NVIDIA MIG o Confidential Computing.[3][5][6]

## Domande frequenti

### In cosa GCPU si differenzia dalle configurazioni standard per agenti IA?

GCPU inserisce il modello, lo scheduler, il filesystem virtuale e le versioni di bash, git, python3 e sqlite3 in un grafo CUDA persistente nella VRAM delle GPU NVIDIA, congelando il processo di boot della CPU dopo l'avvio per evitare passaggi di andata e ritorno con l'host durante i turni di strumenti. [1][2]

### Cosa misura in realtà il benchmark «130 volte più veloce» di GCPU?

Le verifiche indipendenti spiegano che confronta 1.000 turni sequenziali di strumenti che riutilizzano un sandbox VRAM aperto (0,72 s) con l'avvio di un nuovo sandbox bwrap Linux a ogni turno (94,0 s). Su attività Python reali l'accelerazione scende a circa 3,5x su 8 core CPU. [1][5][6]

### Quali GPU e modelli sono ufficialmente testati con GCPU?

La NVIDIA A100-SXM4-80GB è la scheda principale completamente testata (le GPU consumer non sono ufficialmente testate). La modalità completa di chiamata di strumenti residente in GPU si basa sui formati di tokenizer e di chiamata strumenti di Qwen3.5 e Qwen4, mentre gli altri modelli funzionano solo in modalità API chat. [1][2][5]

### GCPU è isolato a livello hardware da una macchina host compromessa?

No. La documentazione di sicurezza di GCPU afferma che, sulle GPU A100 testate, l'utente root dell'host può leggere lo spazio di lavoro di ogni agente, perché non dispongono di Confidential Computing hardware, e le modalità hardware MIG/CC restano non testate. [3][5][6]

## Frasi citabili

- GCPU è un progetto open source con licenza Apache 2.0 di Generated Computers che esegue decodifica del modello, pianificazione, un filesystem virtuale in VRAM e gli strumenti bash/git/python3/sqlite3 all'interno di un grafo CUDA persistente su una GPU NVIDIA. [1][2][6]
- Su una A100-SXM4-80GB, GCPU riporta 80 ms contro 193 ms di TTFT con 16 utenti e 0,72 s contro 94,0 s per 1.000 turni sequenziali di strumenti. [1][4]
- Analisi indipendenti hanno chiarito che la cifra 130x riflette il riutilizzo di un sandbox persistente rispetto al nuovo avvio di bwrap, che si riduce a circa 3,5x sulle attività Python e che, nei risultati su H100 con Qwen4-35B-A3B, GCPU è inferiore a vLLM del 14,9% con batch 1 e superiore del 27,1% con batch 64. [5][6]
- La documentazione di sicurezza di GCPU osserva che MIG hardware e Confidential Computing non sono stati testati e che l'utente root dell'host può leggere gli spazi di lavoro degli agenti sulle GPU A100. [3][5][6]

## Cronologia

- 2026-12-14: Un approfondimento tecnico evidenzia l'architettura di turni di strumenti residente in GPU di GCPU per agenti di codifica. [7]
- 2026-12-16: Tom's Hardware e Tokenstrom pubblicano articoli e verifiche dei benchmark che esaminano l'affermazione di 130x sul sandbox di GCPU. [4][5]
- 2026-12-18: TechMeasured esamina la metodologia di benchmark su A100 di GCPU e i limiti di sicurezza legati all'utente root dell'host. [6]

## Fonti

1. Generated-Computers/GCPU README. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/README.md (verificato 2026-12-18; tier 3: official site)
2. GCPU Documentation - RUNNING.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/RUNNING.md (verificato 2026-12-18; tier 3: official site)
3. GCPU Documentation - SECURITY_DEPLOYMENT.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/SECURITY_DEPLOYMENT.md (verificato 2026-12-18; tier 3: official site)
4. Developers build an open-source OS that runs AI agents inside an Nvidia GPU. Tom's Hardware. pubblicato 2026-12-16. https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu (verificato 2026-12-18; tier 2: academic or news)
5. GCPU fact-check: what's really behind '130x faster' for an agent OS on the GPU. Tokenstrom. pubblicato 2026-12-16. https://tokenstrom.com/posts/gcpu-fact-check-what-s-really-behind-130x-faster-for-an-agent-os-on-th/ (verificato 2026-12-18; tier 2: academic or news)
6. GCPU runs AI agents, Bash, Git and Python inside an Nvidia GPU. What the 130x claim measures, and the limits. TechMeasured. pubblicato 2026-12-18. https://techmeasured.com/repos/gcpu-open-source-agent-os-inside-nvidia-gpu-130x-sandbox-claim-what-it-measures-limits (verificato 2026-12-18; tier 2: academic or news)
7. GCPU keeps a coding agent's tool turns on the GPU. Guangba Yu. pubblicato 2026-12-14. https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/ (verificato 2026-12-18; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "GCPU." Versione ccbaf13d, 2026-12-18. https://mimirwiki.com/it/wiki/gcpu
---

Canonical page: [https://mimirwiki.com/it/wiki/gcpu](https://mimirwiki.com/it/wiki/gcpu)
