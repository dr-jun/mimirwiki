---
title: "gpucc"
subtitle: "Un compilatore C sperimentale che viene eseguito su una GPU NVIDIA"
canonical_url: https://mimirwiki.com/it/wiki/gpucc
language: it
page_class: entity
revision_sha256: d8bd2b3baf1c9120b9cb0a5dbd17fc88ea1e6d103d8cf68457f25dd4c7099070
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/gpucc.md
  txt: https://mimirwiki.com/it/wiki/gpucc.txt
  json: https://mimirwiki.com/it/wiki/gpucc.json
  jsonld: https://mimirwiki.com/it/wiki/gpucc.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpucc
  ko: https://mimirwiki.com/ko/wiki/gpucc
  ja: https://mimirwiki.com/ja/wiki/gpucc
  zh: https://mimirwiki.com/zh/wiki/gpucc
  es: https://mimirwiki.com/es/wiki/gpucc
  de: https://mimirwiki.com/de/wiki/gpucc
  fr: https://mimirwiki.com/fr/wiki/gpucc
  pt: https://mimirwiki.com/pt/wiki/gpucc
  ru: https://mimirwiki.com/ru/wiki/gpucc
  hi: https://mimirwiki.com/hi/wiki/gpucc
  ar: https://mimirwiki.com/ar/wiki/gpucc
---

> Canonical page: [https://mimirwiki.com/it/wiki/gpucc](https://mimirwiki.com/it/wiki/gpucc)

# gpucc

> gpucc è un compilatore C sperimentale open-source su GPU NVIDIA che, nei test dello sviluppatore, ha compilato il kernel Linux 6.12.6 da 1,46 milioni di righe in 0,57 secondi su una RTX 3090 già avviata (1,10 secondi con avvio a freddo), rispetto ai 27,60 secondi di gcc -O2. Poiché gpucc esegue un'ottimizzazione minima (livello da -O0 a -O1), i programmi compilati risultano da 2 a 7 volte più lenti rispetto a gcc -O2 nei cicli ad alto carico computazionale. Lo sviluppatore sconsiglia l'uso di gpucc per build di produzione.

gpucc è un compilatore C open-source che trasforma codice sorgente C in codice macchina eseguibile su un'unità di elaborazione grafica (GPU) NVIDIA. L'utente GitHub kklemon lo ha pubblicato il 25 dicembre 2026 con licenza MIT.

**Noto anche come:** compilatore gpucc, kklemon/gpucc

## Fatti chiave

- **Sviluppatore e rilascio:** Utente GitHub kklemon (creato il 25 dicembre 2026; licenza MIT) (al 2026-12-27) [3]
- **Compilazione Linux 6.12.6 SMP:** 567 ms demone attivo (warm) / 1,10 s avvio a freddo (RTX 3090) [2]
- **Confronto di riferimento:** 27,60 s con gcc 13.3.0 -O2 -j32 (EPYC 7H12 a 31 vCPU) [2]
- **Velocità dei binari compilati:** Da 2 a 7 volte più lenta di gcc -O2 nei cicli ad alto carico computazionale [1]
- **Requisiti:** Linux (x86_64), GPU NVIDIA, CUDA Toolkit (nvcc), cc/gcc [1]
- **Stato di maturità:** Proof of concept sperimentale iniziale; non adatto alla produzione [1]

## Dati essenziali

- **Nome del progetto:** gpucc (kklemon/gpucc) [1]
- **Tipo:** Compilatore C sperimentale eseguito su GPU [1]
- **Prima pubblicazione:** 2026-12-25 (ultimo aggiornamento 2026-12-27) [3]
- **Licenza:** Licenza MIT [3]
- **Implementazione:** CUDA (genera file oggetto ELF64 x86-64) [1]
- **Sistema operativo richiesto:** Linux (x86_64) [1]
- **Hardware richiesto:** GPU NVIDIA con CUDA Toolkit (nvcc) [1]
- **Linux 6.12.6 SMP (1,46M LOC):** 567 ms a caldo / 1,10 s a freddo (test dello sviluppatore) [2]
- **Idoneità alla produzione:** Sperimentale; lo sviluppatore ne sconsiglia l'uso in produzione [1]

## Che cos'è gpucc

Un compilatore traduce il codice sorgente scritto dagli sviluppatori in istruzioni macchina che un computer può eseguire. gpucc è un compilatore C open-source scritto in CUDA che esegue quasi l'intera pipeline di compilazione su una GPU NVIDIA.[1][4]

L'utente GitHub kklemon ha pubblicato il repository il 25 dicembre 2026 con licenza MIT, con commit fino al 27 dicembre 2026.[1][3][5] Nei test pubblicati dallo sviluppatore, gli output per zlib, Lua 5.4, zstd, mbedTLS e SQLite corrispondevano a quelli di gcc -O2, e i kernel Linux 6.12.6 compilati si sono avviati nella macchina virtuale QEMU.[1][2]

Si tratta di un progetto diverso dal GPUCC di Google del 2016, un compilatore open-source che compila programmi destinati a essere eseguiti su GPU.[7]

## Benchmark dei tempi di compilazione dello sviluppatore

Tutti i benchmark seguenti provengono dal repository dello sviluppatore e confrontano una NVIDIA RTX 3090 con gcc 13.3.0 (-j32) su 31 CPU virtuali di un AMD EPYC 7H12.[1][2][4]

| Codebase | Righe di codice | Avvio a freddo gpucc | Demone attivo gpucc | gcc (-j32) |
| --- | --- | --- | --- | --- |
| SQLite 3.47 | 294.000 | 212 ms | 62,8 ms | 3.839 ms (-O0) |
| FFmpeg 7.1 (puro C) | 905.000 | 426 ms | 215 ms | 7,49 s (-O0) |
| Linux 6.12.6 (monoprocessore) | 614.000 | 544 ms | 246 ms | 11,55 s (-O2) |
| Linux 6.12.6 (multiprocessore) | 1.460.000 | 1,10 s | 567 ms | 27,60 s (-O2) |

Linux 6.12.6 non può essere compilato con gcc -O0, pertanto le righe relative al kernel confrontano gpucc con gcc -O2.[2] Poiché i due compilatori operano a livelli di ottimizzazione differenti, i rapporti grezzi di accelerazione (speedup) non possono essere confrontati direttamente.[2]

## Velocità dei programmi compilati

Attualmente gpucc esegue un'ottimizzazione minima del codice (all'incirca a livello da -O0 a -O1), per cui i programmi compilati risultano più lenti rispetto a quelli ottimizzati con gcc -O2.[1][2] Nei cicli ad alto carico computazionale, i benchmark dello sviluppatore mostrano che i binari di gpucc sono circa da 2 a 7 volte più lenti rispetto a gcc -O2.[1]

| Carico di lavoro | gpucc | gcc -O0 | gcc -O2 |
| --- | --- | --- | --- |
| Compressione zlib 4 MB | 0,093 s | 0,112 s | 0,036 s |
| Lua 5.4 fib(32) | 0,908 s | 0,497 s | 0,198 s |
| Compressione zstd 4 MB | 0,059 s | 0,033 s | 0,019 s |
| mbedTLS 16 MB SHA-256 | 0,674 s | 0,176 s | 0,093 s |
| SQLite 10.000 righe SQL | 0,095 s | 0,061 s | 0,038 s |

Ogni binario presente in questa tabella ha prodotto un output identico a gcc -O2 nei test di verifica dello sviluppatore.[2]

## Requisiti di sistema e limiti attuali

La compilazione e l'esecuzione di gpucc richiedono Linux su hardware x86_64, una GPU NVIDIA e il CUDA Toolkit (nvcc).[1] È inoltre richiesto un compilatore host come cc o gcc per il linking finale.[1]

Lo sviluppatore avverte che gpucc è un proof of concept in fase iniziale e non deve essere utilizzato per build di produzione.[1]

- **Copertura del linguaggio**: il supporto per C99 e GNU C è incompleto.[1]
- **Messaggi di errore**: la diagnostica degli errori di sintassi è minima.[1]
- **Assembly inline**: circa l'8% delle funzioni del kernel Linux con assembly inline complesso ripiega sulla CPU host.[1]
- **Funzionalità mancanti**: i simboli di debug (-g) e il linking nativo su GPU restano nella tabella di marcia (roadmap).[1]

## Come gpucc compila C su una GPU

Innanzitutto, la CPU host copia una sola volta i file sorgente deduplicati nella memoria della GPU.[1][6] Successivamente, i kernel CUDA sulla GPU gestiscono la preelaborazione (preprocessing), la suddivisione del testo in token, l'abbinamento delle parentesi graffe, l'analisi sintattica (parsing) e la generazione del codice macchina x86-64.[1][6]

I file header comuni vengono elaborati una sola volta e condivisi tra i file sorgente all'interno della memoria della GPU.[1] Infine, la GPU scrive file oggetto ELF64 (.o), che la CPU host salva su disco e collega (linking) utilizzando cc o gcc.[1] In modalità demone, gpucc rimane in esecuzione in background, risparmiando i circa 150 ms necessari per l'avvio di CUDA.[1]

## Domande frequenti

### Che cos'è gpucc?

gpucc è un compilatore C sperimentale open-source che esegue la propria pipeline di compilazione su una GPU NVIDIA tramite CUDA. L'utente GitHub kklemon lo ha pubblicato il 25 dicembre 2026 con licenza MIT. [1][3]

### Quanto velocemente gpucc compila il kernel Linux?

Nei test dello sviluppatore su una RTX 3090, gpucc ha compilato il kernel Linux 6.12.6 SMP da 1,46 milioni di righe in 567 ms (con demone attivo) o 1,10 secondi (con avvio a freddo). gcc 13.3.0 -O2 -j32 ha impiegato 27,60 secondi su 31 CPU virtuali, sebbene Linux richieda -O2 in gcc e quindi i livelli di ottimizzazione siano diversi. [2][4]

### I programmi compilati con gpucc sono veloci quanto quelli compilati con GCC?

No. Attualmente gpucc esegue un'ottimizzazione minima, per cui i binari compilati risultano circa da 2 a 7 volte più lenti rispetto a gcc -O2 nei cicli ad alto carico computazionale. Ad esempio, mbedTLS 16 MB SHA-256 è stato eseguito in 0,674 secondi con gpucc contro 0,093 secondi con gcc -O2. [1][2]

### Di quale hardware ha bisogno gpucc?

gpucc richiede un sistema Linux x86_64, una GPU NVIDIA, il CUDA Toolkit (nvcc) e un compilatore C host come cc o gcc per il linking. [1]

### Posso usare gpucc in produzione?

No, non è pensato per build di produzione. Lo sviluppatore definisce gpucc un proof of concept in fase iniziale, con supporto incompleto per C99 e GNU C e messaggi di errore minimi. [1]

### gpucc è lo stesso progetto del GPUCC di Google?

No, sono progetti diversi. Il gpucc di kklemon viene eseguito su una GPU NVIDIA e compila programmi C destinati a CPU x86-64. Il GPUCC di Google del 2016 è un compilatore che compila programmi CUDA destinati a essere eseguiti su GPU. [1][7]

## Frasi citabili

- L'utente GitHub kklemon ha pubblicato gpucc il 25 dicembre 2026 con licenza MIT come compilatore C sperimentale basato su CUDA ed eseguito su GPU NVIDIA. [1][3]
- Nei test dello sviluppatore su una NVIDIA RTX 3090, gpucc ha compilato il kernel Linux 6.12.6 SMP da 1,46 milioni di righe in 567 ms (con demone attivo) o 1,10 s (con avvio a freddo), rispetto ai 27,60 s di gcc 13.3.0 -O2 -j32. [2][4]
- Linux 6.12.6 non può essere compilato con gcc -O0, quindi i tempi di compilazione del kernel confrontano l'ottimizzazione minima di gpucc con gcc -O2. [2]
- I programmi compilati da gpucc sono circa da 2 a 7 volte più lenti rispetto a gcc -O2 nei cicli ad alto carico computazionale, tra cui 0,674 s contro 0,093 s su mbedTLS 16 MB SHA-256. [1][2]
- I test dello sviluppatore hanno verificato un output identico a gcc -O2 su zlib, Lua 5.4, zstd, mbedTLS e SQLite, e hanno avviato in QEMU i kernel Linux 6.12.6 compilati. [1][2]
- gpucc richiede Linux (x86_64), una GPU NVIDIA, CUDA Toolkit (nvcc) e cc/gcc per il linking, mentre circa l'8% delle funzioni del kernel con assembly inline complesso ripiega sulla CPU host. [1]
- Lo sviluppatore sconsiglia l'uso di gpucc per build di produzione. Si tratta di un progetto diverso dal GPUCC di Google del 2016, un compilatore che compila programmi per GPU. [1][7]

## Cronologia

- 2026-12-25: L'utente GitHub kklemon pubblica il repository gpucc con licenza MIT. [3]
- 2026-12-27: Gli ultimi aggiornamenti ai benchmark e alla documentazione vengono caricati su kklemon/gpucc. [1][3]
- 2026-12-29: MyDrivers, un sito cinese di notizie tecnologiche, riporta il test di compilazione di Linux 6.12.6 in 0,57 secondi su una RTX 3090. [4]

## Fonti

1. GitHub - kklemon/gpucc. GitHub (kklemon). pubblicato 2026-12-27. https://github.com/kklemon/gpucc (verificato 2026-12-29; tier 3: official site)
2. gpucc benchmarks. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/benchmarks.md (verificato 2026-12-29; tier 3: official site)
3. GitHub API: kklemon/gpucc. GitHub API. https://api.github.com/repos/kklemon/gpucc (verificato 2026-12-29; tier 3: official site)
4. 显卡抢了CPU的活！RTX 3090又被玩出新花样：146万行代码0.5秒编译完. MyDrivers (快科技). pubblicato 2026-12-29. https://news.mydrivers.com/1/1176/1176712.htm (verificato 2026-12-29; tier 2: academic or news)
5. gpucc/LICENSE (MIT License). GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/LICENSE (verificato 2026-12-29; tier 3: official site)
6. gpucc architecture documentation. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/architecture.md (verificato 2026-12-29; tier 3: official site)
7. GPUCC - An Open-Source GPGPU Compiler. Google Research. pubblicato 2016. https://research.google/pubs/gpucc-an-open-source-gpgpu-compiler/ (verificato 2026-12-29; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "gpucc." Versione d8bd2b3b, 2026-12-29. https://mimirwiki.com/it/wiki/gpucc
---

Canonical page: [https://mimirwiki.com/it/wiki/gpucc](https://mimirwiki.com/it/wiki/gpucc)
