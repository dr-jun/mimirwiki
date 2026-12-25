---
title: "Neutrino-2"
subtitle: "Derivato compresso di Inkling-2-Mini rilasciato da Fermion Research nel dicembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/neutrino-2
language: it
page_class: entity
revision_sha256: 4b5001db84eb861c6c79d74a953fa4cef44b21675f545599ea01febde4215598
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/neutrino-2.md
  txt: https://mimirwiki.com/it/wiki/neutrino-2.txt
  json: https://mimirwiki.com/it/wiki/neutrino-2.json
  jsonld: https://mimirwiki.com/it/wiki/neutrino-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/neutrino-2
  ko: https://mimirwiki.com/ko/wiki/neutrino-2
  ja: https://mimirwiki.com/ja/wiki/neutrino-2
  zh: https://mimirwiki.com/zh/wiki/neutrino-2
  es: https://mimirwiki.com/es/wiki/neutrino-2
  de: https://mimirwiki.com/de/wiki/neutrino-2
  fr: https://mimirwiki.com/fr/wiki/neutrino-2
  pt: https://mimirwiki.com/pt/wiki/neutrino-2
  ru: https://mimirwiki.com/ru/wiki/neutrino-2
  hi: https://mimirwiki.com/hi/wiki/neutrino-2
  ar: https://mimirwiki.com/ar/wiki/neutrino-2
---

> Canonical page: [https://mimirwiki.com/it/wiki/neutrino-2](https://mimirwiki.com/it/wiki/neutrino-2)

# Neutrino-2

> Neutrino-2 non è addestrato da zero; è una versione compressa del modello di ragionamento ricorrente da 26,4 miliardi di parametri Inkling-2-Mini di Thinking Machines Lab, rilasciata da Fermion Research il 23 dicembre 2026. I suoi pesi misurano 4,80 GB (NVIDIA) o 4,84 GB (Apple Silicon), e l'uso commerciale senza una licenza separata è limitato alle organizzazioni registrate al di sotto di 1 milione di dollari sia per ricavi sia per finanziamenti totali.

Neutrino-2 è un modello derivato compresso e quantizzato di Inkling-2-Mini di Thinking Machines Lab (un modello di ragionamento ricorrente da 26,4 miliardi di parametri), anziché un modello addestrato da zero. Rilasciato da Fermion Research il 23 dicembre 2026, i file dei suoi pesi misurano 4,80 GB per le GPU NVIDIA e 4,84 GB per Apple Silicon, progettati per adattarsi alla memoria locale dei laptop eseguendo al contempo un contesto di 131K token in 6,3 GB di RAM tramite Fermion-KV. Tutti i dati relativi a velocità, memoria e benchmark pubblicati per Neutrino-2 sono misurazioni interne dello sviluppatore; non è stata confermata alcuna verifica indipendente. A differenza del suo modello di base con licenza Apache-2.0, Neutrino-2 è disciplinato dalla Fermion Community License 1.1, che limita l'uso commerciale gratuito alle organizzazioni registrate con meno di 1 milione di dollari sia di ricavi annuali recenti sia di finanziamenti cumulativi.

**Noto anche come:** FermionResearch/Neutrino-2

## Fatti chiave

- **Origine / Modello di base:** Derivato compresso di Inkling-2-Mini (26,4B, Apache-2.0) [1]
- **Data di rilascio:** 2026-12-23 (Fermion Research) [4]
- **Dimensione dei file dei pesi:** 4,80 GB (NVIDIA) / 4,84 GB (Apple Silicon) [1]
- **RAM di runtime con contesto da 131K:** 6,3 GB (con Fermion-KV, dichiarato dallo sviluppatore) [1]
- **Licenza:** Fermion Community License 1.1 (uso commerciale gratuito <1 M$ di ricavi e <1 M$ di finanziamenti, previa registrazione) [2]

## Dati essenziali

- **Nome del modello:** Neutrino-2 [1]
- **Editore:** Fermion Research [1]
- **Modello di base:** thinkingmachines/Inkling-2-Mini (2026-11-20, Apache-2.0) [7]
- **Architettura:** Modello di ragionamento ricorrente (looped reasoning) da 26,4B di parametri (derivato compresso) [4]
- **Data di rilascio:** 2026-12-23 [4]
- **Dimensioni dei file dei pesi:** 4,80 GB (NVIDIA, 4.795.427.584 B) / 4,84 GB (Apple, 4.841.920.896 B) [1]
- **RAM di runtime (contesto da 131K):** 6,3 GB su MacBook Air da 16 GB (con Fermion-KV; misurazione interna) [1]
- **Velocità (con / senza draft head da 131 MB):** 102,1 tok/s / 44,4 tok/s (MacBook Air M5; misurazione interna) [1]
- **Media su 9 benchmark:** 86,97% contro 88,01% del modello di base (misurazione interna) [1]
- **Licenza:** Fermion Community License 1.1 (non Apache-2.0) [2]
- **Legge applicabile:** Stato del Delaware, USA [2]

## Origine, modello di base e ingombro dei file

Neutrino-2 non è stato addestrato da zero. Si tratta di un derivato quantizzato e compresso di **Inkling-2-Mini** di Thinking Machines Lab, un modello di ragionamento ricorrente (*looped reasoning*) da 26,4 miliardi di parametri annunciato il 20 novembre 2026 con licenza Apache-2.0 [6][7]. Fermion Research ha rilasciato Neutrino-2 il 23 dicembre 2026 insieme al proprio ambiente di runtime `fermion-research` e agli strumenti di compressione della cache KV `Fermion-KV` [1][4][5].

Le dimensioni dei file dei pesi variano in base alla piattaforma hardware di destinazione e si distinguono dal consumo di memoria in fase di esecuzione [1]:

- **File dei pesi per GPU NVIDIA**: 4.795.427.584 byte (**4,80 GB**) [1].
- **File dei pesi per Apple Silicon**: 4.841.920.896 byte (**4,84 GB**) [1].
- **Rapporti di compressione (dichiarati dallo sviluppatore)**: 10,87× più piccolo rispetto ai pesi a 16 bit da 52,14 GB e 4,07× più piccolo rispetto alla versione ufficiale da 19,53 GB di Inkling-2-Mini [1].
- **RAM di runtime con contesto da 131K**: **6,3 GB** su un Apple MacBook Air M5 da 16 GB utilizzando `Fermion-KV` (questo ingombro di memoria in esecuzione non va confuso con i file dei pesi da 4,80 GB o 4,84 GB) [1].
- **Draft head opzionale per la decodifica speculativa**: distribuito separatamente come repository aggiuntivo da **131 MB** (`FermionResearch/Neutrino-2-Draft`) [1].

## Misurazioni di velocità dichiarate dallo sviluppatore

Tutte le velocità di decodifica riportate per Neutrino-2 sono misurazioni interne pubblicate da Fermion Research e non è stata confermata alcuna riproduzione indipendente da parte di terzi [1][3]. Le velocità dipendono in modo significativo dall'impiego del modulo aggiuntivo opzionale da 131 MB per la decodifica speculativa (*draft head*) [1]:

| Hardware / configurazione | Velocità dichiarata dallo sviluppatore | Note |
| --- | --- | --- |
| Apple MacBook Air M5 da 16 GB senza ventola **con** draft head da 131 MB | 102,1 tok/s sostenuti | Picchi su singoli passaggi fino a 150 tok/s; 98,9 tok/s a 32K con Fermion-KV [1][3] |
| Apple MacBook Air M5 da 16 GB senza ventola **senza** draft head | 44,4 tok/s | Velocità autonoma del modello di base [1][3] |
| Singola NVIDIA H100 (dimensione batch 288) | 2.073 tok/s | Misurazione lato server dello sviluppatore [1][3] |

## Accuratezza nei benchmark dichiarata dallo sviluppatore

Fermion Research ha confrontato Neutrino-2 (4,80 GB) con la versione ufficiale da 19,53 GB di Inkling-2-Mini su nove benchmark (per un totale di 11.689 prompt, IFEval in modalità prompt-strict e sandbox di esecuzione del codice) [1]. Sull'insieme dei nove benchmark, Fermion Research riporta una media dell'**86,97%** rispetto all'**88,01%** di Inkling-2-Mini (98,8% mantenuto), segnalando che il calo più marcato si è registrato nel benchmark di ragionamento scientifico di livello post-laurea **GPQA-Diamond** (**78,79%** contro **85,61%**) [1][3]. La verifica indipendente di questi punteggi non è stata confermata.

| Benchmark (elementi) | Neutrino-2 (4,80 GB) | Inkling-2-Mini (19,53 GB) | Mantenuto (%) |
| --- | --- | --- | --- |
| MATH-500 (500) | 98,40% | 98,40% | 100,0% [1] |
| GSM8K (1.319) | 96,36% | 96,44% | 99,9% [1] |
| HumanEval+ (164) | 93,29% | 92,68% | 100,7% [1] |
| MGSM (11 lingue, 2.750) | 89,78% | 89,38% | 100,4% [1] |
| IFEval (prompt-strict, 541) | 89,65% | 92,98% | 96,4% [1] |
| MMLU-Pro (2.000) | 82,20% | 84,05% | 97,8% [1] |
| **GPQA-Diamond (396)** | **78,79%** | **85,61%** | **92,0%** [1] |
| BFCL (turno singolo, 3.641) | 78,06% | 76,13% | 102,5% [1] |
| MBPP+ (378) | 76,19% | 76,46% | 99,6% [1] |
| **Media** | **86,97%** | **88,01%** | **98,8%** [1] |

## Termini della Fermion Community License 1.1

Sebbene il modello di base a monte Inkling-2-Mini adotti una licenza Apache-2.0 [6], Neutrino-2 è distribuito secondo i termini della **Fermion Community License 1.1** anziché con una licenza senza restrizioni [2]. Le condizioni principali indicate nel file `LICENSE.md` del repository includono [2]:

- **Soglia per l'uso commerciale gratuito**: consentito esclusivamente alle organizzazioni con **sia** meno di **1.000.000 US$** di ricavi lordi totali nell'esercizio fiscale più recente **sia** meno di **1.000.000 US$** di finanziamenti cumulativi raccolti (calcolando capitale azionario, obbligazioni convertibili, SAFE e strumenti analoghi) [2].
- **Requisito di registrazione**: le organizzazioni idonee devono registrarsi prima dell'utilizzo commerciale all'indirizzo `fermionresearch.com/phonon/register` [2].
- **Periodo di valutazione**: qualsiasi organizzazione può valutare Neutrino-2 fino a **30 giorni** [2]. Le organizzazioni che superano la soglia di ricavi o di finanziamenti necessitano di una licenza commerciale separata [2].
- **Legge applicabile**: Stato del Delaware, USA (escluse le norme sul conflitto di leggi) [2].

## Contesto del settore ed elementi non confermati

Neutrino-2 si inserisce nel più ampio filone di ricerca volto all'esecuzione di modelli di ragionamento avanzati su laptop di fascia consumer. In un'analisi dei dati pubblicata il `2026-12-22`, **Epoch AI** ha rilevato che dal gennaio 2024 i più performanti modelli a pesi aperti (*open-weight*) sufficientemente compatti da essere eseguiti su un MacBook da 48 GB hanno registrato un ritardo di circa 11 mesi rispetto ai modelli di frontiera [8]. Tale analisi di Epoch AI funge esclusivamente da **contesto di settore** e non valuta né verifica Neutrino-2 [8].

Diversi elementi restano privi di conferma: l'indirizzo della sede fisica di Fermion Research (nella licenza è indicata solo la clausola relativa alla legge applicabile del Delaware) [2]; riproduzioni indipendenti di terze parti dei benchmark e della velocità di Neutrino-2; e risultati di valutazione per la lingua coreana (il coreano è assente dalla nota pubblicata su MGSM e dai metadati del modello) [1].

## Domande frequenti

### Neutrino-2 è stato addestrato da zero?

No. È un derivato compresso e quantizzato di Inkling-2-Mini di Thinking Machines Lab (un modello di ragionamento ricorrente da 26,4 miliardi di parametri rilasciato originariamente il 20 novembre 2026 con licenza Apache-2.0). [1][7]

### Perché per la velocità sono indicati sia 102,1 tok/s sia 44,4 tok/s?

Entrambi i valori sono misurazioni interne dello sviluppatore su un Apple MacBook Air M5 da 16 GB senza ventola. Il valore sostenuto di 102,1 tok/s (con picchi fino a 150) include il modulo separato da 131 MB per la decodifica speculativa (draft head); 44,4 tok/s è la velocità senza il draft head. [1][3]

### 6,3 GB corrisponde alla dimensione di download del modello?

No. I file dei pesi misurano 4,80 GB (NVIDIA) e 4,84 GB (Apple Silicon). 6,3 GB è la RAM di runtime dichiarata dallo sviluppatore necessaria per eseguire un contesto di 131K token utilizzando Fermion-KV su un MacBook Air da 16 GB. [1]

### Come si confronta Neutrino-2 rispetto a Inkling-2-Mini nei benchmark?

Nel confronto interno su 9 benchmark pubblicato da Fermion Research, Neutrino-2 ha ottenuto una media dell'86,97% rispetto all'88,01% di Inkling-2-Mini. Il calo più ampio si è verificato su GPQA-Diamond (78,79% contro 85,61%, con il 92,0% delle prestazioni mantenuto). Non è stata confermata alcuna verifica indipendente. [1][3]

### Chi può utilizzare Neutrino-2 gratuitamente per scopi commerciali?

Ai sensi della Fermion Community License 1.1, solo le organizzazioni con meno di 1.000.000 $ di ricavi lordi annui più recenti e contemporaneamente meno di 1.000.000 $ di finanziamenti cumulativi raccolti possono utilizzarlo gratuitamente a fini commerciali, previa registrazione obbligatoria. Tutte le organizzazioni possono valutarlo fino a un massimo di 30 giorni. [2]

## Frasi citabili

- Neutrino-2, rilasciato il 23 dicembre 2026 da Fermion Research, è un derivato compresso del modello da 26,4 miliardi di parametri Inkling-2-Mini di Thinking Machines Lab, anziché un modello addestrato da zero. [1][4][7]
- I file dei pesi di Neutrino-2 misurano 4,80 GB (NVIDIA) e 4,84 GB (Apple Silicon), mentre l'esecuzione con contesto da 131K tramite Fermion-KV utilizza un valore dichiarato di 6,3 GB di RAM. [1]
- Su un MacBook Air M5 da 16 GB senza ventola, Fermion Research dichiara 102,1 tok/s sostenuti con il draft head di decodifica speculativa da 131 MB e 44,4 tok/s senza di esso. [1][3]
- Nelle misurazioni interne dello sviluppatore su nove benchmark, Neutrino-2 ottiene una media dell'86,97% contro l'88,01% di Inkling-2-Mini, con GPQA-Diamond che scende dall'85,61% al 78,79%. [1][3]
- Ai sensi della Fermion Community License 1.1, l'uso commerciale gratuito richiede sia ricavi lordi annui recenti inferiori a 1.000.000 US$ sia finanziamenti cumulativi raccolti inferiori a 1.000.000 US$, oltre alla registrazione; tutte le organizzazioni dispongono di una finestra di valutazione di 30 giorni. [2]
- L'analisi di Epoch AI del 22 dicembre 2026, che rileva un ritardo di circa 11 mesi dei modelli aperti eseguibili su laptop rispetto ai modelli di frontiera, fornisce un contesto di settore e non testa Neutrino-2. [8]

## Cronologia

- 2026-11-20: Thinking Machines Lab presenta Inkling-2-Mini, il modello di base per il ragionamento ricorrente da 26,4B con licenza Apache-2.0. [6][7]
- 2026-12-22: Epoch AI pubblica una ricerca di contesto stimando che i modelli a pesi aperti eseguibili su laptop abbiano un ritardo di circa 11 mesi rispetto ai modelli di frontiera. [8]
- 2026-12-23: Fermion Research rilascia Neutrino-2 (4,80 GB per NVIDIA / 4,84 GB per Apple Silicon) con licenza Fermion Community License 1.1. [1][2][4]

## Fonti

1. FermionResearch/Neutrino-2 (Model Card). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2 (verificato 2026-12-25; tier 3: official site)
2. LICENSE.md (Fermion Community License 1.1). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2/blob/main/LICENSE.md (verificato 2026-12-25; tier 3: official site)
3. Neutrino-2: Frontier 26B Reasoning in 4.8 GB. Fermion Research. https://www.fermionresearch.com/research/neutrino-2/ (verificato 2026-12-25; tier 3: official site)
4. Neutrino-2: 26.4B looped reasoning model in 4.80 GB. Fermion Research. pubblicato 2026-12-23. https://www.fermionresearch.com/models/neutrino-2/ (verificato 2026-12-25; tier 3: official site)
5. Changelog | Fermion Research. Fermion Research. https://www.fermionresearch.com/changelog/ (verificato 2026-12-25; tier 3: official site)
6. thinkingmachines/Inkling-2-Mini (Base Model Card). Thinking Machines Lab (Hugging Face). https://huggingface.co/thinkingmachines/Inkling-2-Mini (verificato 2026-12-25; tier 3: official site)
7. Introducing Inkling 2 Mini. Thinking Machines Lab. pubblicato 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (verificato 2026-12-25; tier 3: official site)
8. Laptop-sized open models match frontier 11 months later. Epoch AI. pubblicato 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (verificato 2026-12-25; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Neutrino-2." Versione 4b5001db, 2026-12-25. https://mimirwiki.com/it/wiki/neutrino-2
---

Canonical page: [https://mimirwiki.com/it/wiki/neutrino-2](https://mimirwiki.com/it/wiki/neutrino-2)
