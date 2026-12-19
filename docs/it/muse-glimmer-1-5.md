---
title: "Muse Glimmer 1.5"
subtitle: "Modello multimodale open-weights da 30B di Meta con licenza Apache 2.0, progettato per flussi di lavoro agentici e di programmazione in locale"
canonical_url: https://mimirwiki.com/it/wiki/muse-glimmer-1-5
language: it
page_class: entity
revision_sha256: ebc19d501f1ab51f07a5952300b77ff154c644f8c1459c4e15095266857125c1
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/muse-glimmer-1-5.md
  txt: https://mimirwiki.com/it/wiki/muse-glimmer-1-5.txt
  json: https://mimirwiki.com/it/wiki/muse-glimmer-1-5.json
  jsonld: https://mimirwiki.com/it/wiki/muse-glimmer-1-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/muse-glimmer-1-5
  ko: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
  ja: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
  zh: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
  es: https://mimirwiki.com/es/wiki/muse-glimmer-1-5
  de: https://mimirwiki.com/de/wiki/muse-glimmer-1-5
  fr: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
  pt: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
  ru: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
  hi: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
  ar: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
---

> Canonical page: [https://mimirwiki.com/it/wiki/muse-glimmer-1-5](https://mimirwiki.com/it/wiki/muse-glimmer-1-5)

# Muse Glimmer 1.5

> Meta ha rilasciato Muse Glimmer 1.5 su Hugging Face e dev.meta.ai in precisione piena BF16 (59,6 GB), insieme a checkpoint a 4 bit addestrati con consapevolezza della quantizzazione (GGUF, NVFP4, INT4), esportazioni ExecuTorch, drafter per lo speculative decoding DFlash-2 e il motore di inferenza open source muse-inference. Accetta input di testo, immagini e video, con sforzo di ragionamento regolabile da low a xhigh, e con una cache KV quantizzata a 4 bit entra in 32 GB di RAM con una finestra di contesto da 1 milione di token. Le velocità reali su macchine di consumo diverse attendono però test indipendenti più ampi.

Muse Glimmer 1.5 è un modello linguistico multimodale open-weights denso da 30 miliardi di parametri, rilasciato da Meta il 18 dicembre 2026 con licenza Apache 2.0 per la programmazione in locale e i flussi di lavoro agentici a più passaggi su hardware di consumo.

**Noto anche come:** Muse-Glimmer-1.5-30B, Meta Muse Glimmer 1.5

## Fatti chiave

- **Release date:** 18 dicembre 2026 [1]
- **Architecture & size:** Denso multimodale da 30B (testo, immagini, video) [1]
- **License:** Apache 2.0 (pesi aperti) [1]
- **Context & memory:** 1M di token in circa 21,8-22,1 GiB (pesi + cache KV a 4 bit) [1]
- **Local runtimes:** muse-inference, llama.cpp, ExecuTorch, vLLM, SGLang [1]

## Dati essenziali

- **Developer:** Meta [1]
- **Release date:** 18 dicembre 2026 [1]
- **Parameters:** 30 miliardi (densi) [1]
- **Modalities:** Input di testo, immagini, video [8]
- **License:** Apache 2.0 [1]
- **Quantization formats:** BF16, GGUF Q4_K, NVFP4, INT4, ExecuTorch [8]
- **Speculative drafter:** DFlash-2 (checkpoint assistant) [8]

## Design del modello e ambito del rilascio

Introdotto il 18 dicembre 2026, Muse Glimmer 1.5 mantiene la stessa architettura densa da 30 miliardi di parametri di Muse Glimmer 1.0, migliorando in modo sostanziale le capacità di programmazione, ragionamento e flusso agentico a più passaggi.[1][6] Accetta nativamente input di testo, immagini e video, supporta un ragionamento regolabile da `low` a `xhigh` e mantiene la compatibilità di scaffold e harness con Muse Glimmer 1.0.[1][8]

Meta ha rilasciato i pesi con la licenza permissiva Apache 2.0 su Hugging Face e `dev.meta.ai`, insieme a `muse-inference`, un motore di inferenza locale open source basato su PyTorch, ExecuTorch e Helion.[1] Meta afferma che il modello è stato valutato secondo il Meta Superintelligence Scaling Framework e che ha superato le soglie di rilascio prima della pubblicazione.[1]

## Formati di distribuzione e memoria hardware

Meta ha pubblicato otto repository nella collezione Muse Glimmer 1.5, così che gli sviluppatori possano scegliere il formato più adatto al proprio runtime e alla propria GPU.[8]

| Checkpoint | Formato | Dimensione (modello + drafter DFlash-2) | Caso d'uso principale |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | GGUF (`Q4_K` + `mmproj`) | 17,4 GB + 1,9 GB | `llama.cpp` su Apple Silicon, CPU, AMD/Intel e GPU precedenti a Blackwell [4][8] |
| `Muse-Glimmer-1.5-30B-NVFP4` | Safetensors NVIDIA ModelOpt | 17,4 GB + 1,9 GB | `SGLang` / `vLLM` su GPU NVIDIA Blackwell o successive [3][8] |
| `Muse-Glimmer-1.5-30B-INT4` | Safetensors INT4 compattati | 16,0 GB + 1,8 GB | Autori di motori e convertitori personalizzati (non un caricamento diretto standard) [5][8] |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | Esportazione ExecuTorch | Varia in base al target | Distribuzione locale con `muse-inference` [8] |
| `Muse-Glimmer-1.5-30B` | Safetensors BF16 | 59,6 GB + 5,5 GB | Ricerca e fine-tuning a precisione piena [2][8] |

Secondo la tabella di quantizzazione di Meta, i pesi più una cache KV a 4 bit da 1 milione di token occupano circa 22,1 GiB in INT4 (degradazione media dell'accuratezza del 2,0% su 16 benchmark) e 21,8 GiB in NVFP4 (degradazione dell'1,3%), escludendo circa 2,5-3,5 GiB di buffer di calcolo e attivazione del runtime.[1] Meta osserva che le GPU da 24 GiB supportano un contesto da 512K, oppure da 1M scaricando su CPU il vision encoder, mentre 32 GB di RAM consentono il contesto completo da 1M.[1]

## Punteggi dei benchmark riportati

Con l'impostazione di ragionamento `xhigh`, Meta ha riportato forti miglioramenti rispetto a Muse Glimmer 1.0 (`high`) nelle valutazioni agentiche, di programmazione, multimodali e multilingue.[1][6]

| Benchmark | Muse Glimmer 1.5 (`xhigh`) | Muse Glimmer 1.0 (`high`) | Qwen4-35B-A3B (`xhigh`) |
| --- | --- | --- | --- |
| DeepSWE v1.1 (programmazione) | 74,1 | 4,4 | 63,0 |
| Terminal-Bench 4.1-AA | 34,9 | 0,5 | 21,2 |
| FrontierCode-AA 2.0 | 26,2 | 1,3 | 16,1 |
| AutomationBench-AA | 65,0 | 6,8 | 57,9 |
| Agents' Last Exam v1.1 | 39,7 | 13,2 | 28,9 |
| AA-Briefcase v1.1 (Elo) | 1.547 | 480 | 1.485 |
| OSWorld v2.1 (multimodale) | 32,1 | 1,9 | 17,2 |
| VideoMME v2 | 66,0 | 52,3 | 62,8 |

La nota metodologica di valutazione di Meta afferma che i modelli di terze parti sono stati valutati con impostazioni comuni, non specificamente ottimizzate per ciascun fornitore, quindi i punteggi potrebbero non riflettere le prestazioni ottimizzate dal fornitore.[7] Nell'Intelligence Index pubblicato da Artificial Analysis, il blog di Meta cita i punteggi della v5.0.2 (34 con 88,65M token di output), mentre TestingCatalog riporta un punteggio di 31 sulla v5.1 secondo Artificial Analysis.[1][6]

## Dichiarazioni sulla velocità e limiti non verificati

Meta ha pubblicato le curve di throughput di prefill e decode su NVIDIA RTX 5090 (NVFP4 e INT4), A100, AMD MI300X e Apple M5 Max, mostrando che la RTX 5090 (NVFP4) raggiunge 258,6 token/s in decode con 128 token di input e 12,9K token/s in prefill con 2K token di input.[1] Tuttavia, il file `GETTING_STARTED.md` di Meta avverte che il supporto upstream nei motori di inferenza è ancora in fase di integrazione tramite pull request in bozza, quindi gli utenti non dovrebbero aspettarsi velocità ottimali finché tali modifiche non saranno unite.[8]

La velocità reale, l'uso sostenuto della memoria e l'affidabilità nell'uso degli strumenti su laptop di consumo diversi, GPU meno recenti e configurazioni solo CPU restano non verificati al di fuori dei benchmark pubblicati da Meta.

## Domande frequenti

### Quale licenza usa Muse Glimmer 1.5?

Meta ha rilasciato Muse Glimmer 1.5 con la licenza open-weights Apache 2.0. [1][6]

### Quale checkpoint Hugging Face dovrebbero scegliere gli utenti consumer?

Meta consiglia Muse-Glimmer-1.5-30B-GGUF (17,4 GB + 1,9 GB del drafter incluso) per llama.cpp su Apple Silicon, CPU, AMD/Intel e GPU precedenti a Blackwell, e NVFP4 per SGLang o vLLM su GPU NVIDIA Blackwell o successive. Il checkpoint INT4 è destinato ad autori di motori e convertitori personalizzati. [3][4][5][8]

### Quanta memoria serve per un contesto da 1 milione di token?

Con la quantizzazione della cache KV a 4 bit, i pesi più una cache KV da 1M occupano circa 21,8 GiB (NVFP4) o circa 22,1 GiB (INT4), escludendo circa 2,5-3,5 GiB di buffer del runtime. Meta afferma che 32 GB di RAM supportano un contesto da 1M, mentre le GPU da 24 GiB supportano un contesto da 512K, oppure da 1M con lo scaricamento del vision encoder su CPU. [1]

### Sono già disponibili benchmark hardware indipendenti?

Non ancora, in queste fonti del giorno del rilascio. Meta osserva inoltre che le integrazioni upstream nei motori sono ancora in corso e che le velocità potrebbero migliorare quando tali modifiche saranno integrate. [8]

## Frasi citabili

- Il 18 dicembre 2026 Meta ha rilasciato Muse Glimmer 1.5, un modello multimodale denso da 30 miliardi di parametri (testo, immagini, video) con licenza Apache 2.0. [1][8]
- Meta distribuisce cinque varianti principali: BF16 (59,6 GB), GGUF Q4_K (17,4 GB), NVFP4 (17,4 GB), INT4 compattato (16,0 GB) ed ExecuTorch, abbinate ai drafter per lo speculative decoding DFlash-2. [2][3][4][5][8]
- Con la quantizzazione della cache KV a 4 bit, i pesi più un contesto da 1M occupano circa 21,8 GiB (NVFP4, degradazione dell'1,3%) o 22,1 GiB (INT4, degradazione del 2,0%), escludendo circa 2,5-3,5 GiB di buffer del runtime. [1]
- Con sforzo di ragionamento xhigh, Meta riporta 74,1 su DeepSWE v1.1, 34,9 su Terminal-Bench 4.1-AA e 65,0 su AutomationBench-AA. [1]
- La metodologia di valutazione di Meta indica che le baseline di terze parti sono state usate con impostazioni comuni, non specificamente ottimizzate per ciascun fornitore. [7]
- Meta avverte nel file GETTING_STARTED.md che il supporto upstream nei motori è ancora in fase di integrazione e che non si dovrebbero ancora attendere velocità ottimali. [8]

## Cronologia

- 2026-12-04: Meta ha ricavato i punteggi dell'Artificial Analysis Intelligence Index v5.0.2 utilizzati nel grafico di confronto del rilascio. [7]
- 2026-12-18: Meta ha rilasciato i pesi di Muse Glimmer 1.5 (BF16, GGUF, NVFP4, INT4, ExecuTorch), i drafter DFlash-2 e muse-inference con licenza Apache 2.0. [1][2][8]

## Fonti

1. Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models. Meta AI Research. pubblicato 2026-12-18. https://research.meta.ai/blog/muse-glimmer-1-5 (verificato 2026-12-19; tier 3: official site)
2. meta-models/Muse-Glimmer-1.5-30B. Hugging Face (Meta). pubblicato 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (verificato 2026-12-19; tier 3: official site)
3. meta-models/Muse-Glimmer-1.5-30B-NVFP4. Hugging Face (Meta). pubblicato 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 (verificato 2026-12-19; tier 3: official site)
4. meta-models/Muse-Glimmer-1.5-30B-GGUF. Hugging Face (Meta). pubblicato 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF (verificato 2026-12-19; tier 3: official site)
5. meta-models/Muse-Glimmer-1.5-30B-INT4. Hugging Face (Meta). pubblicato 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 (verificato 2026-12-19; tier 3: official site)
6. Meta releases Muse Glimmer 1.5 for local coding and ai agents. TestingCatalog. pubblicato 2026-12-18. https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ (verificato 2026-12-19; tier 2: academic or news)
7. Muse Glimmer 1.5 Evaluation Methodology. Meta AI Research. https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (verificato 2026-12-19; tier 3: official site)
8. Running Muse Glimmer 1.5: Getting Started. Hugging Face (Meta). pubblicato 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md (verificato 2026-12-19; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Muse Glimmer 1.5." Versione ebc19d50, 2026-12-19. https://mimirwiki.com/it/wiki/muse-glimmer-1-5
---

Canonical page: [https://mimirwiki.com/it/wiki/muse-glimmer-1-5](https://mimirwiki.com/it/wiki/muse-glimmer-1-5)
