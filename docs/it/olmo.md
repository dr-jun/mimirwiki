---
title: "Olmo (Open Language Model, OLMo)"
subtitle: "Famiglia di modelli linguistici aperti dell'Allen Institute for AI che rilascia pesi, dati di addestramento e codice"
canonical_url: https://mimirwiki.com/it/wiki/olmo
language: it
page_class: entity
revision_sha256: 139e1019352c070c3a28aa693e9fb3bfef82505b492a8876d1710266660967b3
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/olmo.md
  txt: https://mimirwiki.com/it/wiki/olmo.txt
  json: https://mimirwiki.com/it/wiki/olmo.json
  jsonld: https://mimirwiki.com/it/wiki/olmo.jsonld
translations:
  en: https://mimirwiki.com/wiki/olmo
  ko: https://mimirwiki.com/ko/wiki/olmo
  ja: https://mimirwiki.com/ja/wiki/olmo
  zh: https://mimirwiki.com/zh/wiki/olmo
  es: https://mimirwiki.com/es/wiki/olmo
  de: https://mimirwiki.com/de/wiki/olmo
  fr: https://mimirwiki.com/fr/wiki/olmo
  pt: https://mimirwiki.com/pt/wiki/olmo
  ru: https://mimirwiki.com/ru/wiki/olmo
  hi: https://mimirwiki.com/hi/wiki/olmo
  ar: https://mimirwiki.com/ar/wiki/olmo
---

> Canonical page: [https://mimirwiki.com/it/wiki/olmo](https://mimirwiki.com/it/wiki/olmo)

# Olmo (Open Language Model, OLMo)

> Presentata per la prima volta in un articolo di ricerca del febbraio 2024, la famiglia Olmo è sviluppata da Ai2 con pesi aperti, dati di addestramento Dolma e codice di addestramento. Il 10 dicembre 2026, a NeurIPS, Ai2 e Google Cloud hanno offerto un'anticipazione della prossima generazione di Olmo, un modello mixture-of-experts con 72,6 miliardi di parametri totali e 4,1 miliardi di parametri attivi, pre-addestrato su 14 trilioni di token in 17,8 giorni utilizzando 3.072 chip Google Cloud TPU v4, con il post-addestramento in corso e il rilascio previsto per l'inizio del 2027.

Olmo (Open Language Model, originariamente stilizzato OLMo) è una famiglia di modelli linguistici aperti sviluppata dall'Allen Institute for AI (Ai2) che pubblica i pesi del modello insieme ai dati di addestramento, al codice di addestramento e alle procedure di valutazione per sostenere la ricerca riproducibile sui modelli linguistici.

**Noto anche come:** Olmo, OLMo, Open Language Model

## Fatti chiave

- **Sviluppatore:** Allen Institute for AI (Ai2) [1]
- **Primo articolo:** 1 febbraio 2024 (arXiv:2402.00838) [4]
- **Nuova architettura:** MoE da 72,6B totali / 4,1B attivi (al 2026-12-10) [1]
- **Pre-training su TPU:** 14T di token in 17,8 giorni (3.072 TPU v4) [1]
- **Rilascio previsto:** Inizio 2027 (post-training in corso) (al 2026-12-13) [1]

## Dati essenziali

- **Sviluppatore:** Allen Institute for AI (Ai2) [1]
- **Rilascio iniziale:** Febbraio 2024 (articolo OLMo) [4]
- **Artefatti aperti:** Pesi, dati Dolma, codice di training [1]
- **Parametri (prossimo):** 72,6B totali / 4,1B attivi per token [1]
- **Hardware di training:** 3.072 chip Google Cloud TPU v4 [1]
- **Fase attuale:** Post-addestramento (obiettivo inizio 2027) (al 2026-12-13) [1]

## Missione di scienza aperta e lignaggio del modello

L'Allen Institute for AI (Ai2) ha introdotto OLMo (Open Language Model) in un articolo del 1 febbraio 2024 (`arXiv:2402.00838`) per contrastare la crescente chiusura dei modelli linguistici commerciali, rilasciando i pesi insieme ai dati di addestramento (Dolma), al codice di addestramento e alle suite di valutazione.[1][3][4] Ogni rilascio di Olmo dal febbraio 2024 include tali artefatti affinché i ricercatori esterni possano verificare i dati, riprodurre le esecuzioni e studiare direttamente il comportamento del modello.[1][3]

Prima di addestrare una nuova generazione su TPU, nel settembre 2026 Google Cloud ha dimostrato di poter riprodurre il pre-addestramento e l'addestramento intermedio di Olmo 3 7B su Cloud TPU utilizzando MaxText, ottenendo risultati equivalenti a quelli originali di Ai2 in PyTorch e confermando la portabilità della procedura Olmo.[1][7]

## Architettura MoE di nuova generazione di dicembre 2026

Il 10 dicembre 2026, a NeurIPS ad Atlanta, Ai2 e Google Cloud hanno condiviso i dettagli preliminari della prossima versione di Olmo.[1][2][6] Il modello adotta un'architettura mixture-of-experts (MoE) con 72,6 miliardi di parametri totali e 4,1 miliardi di parametri attivi per token: ogni strato MoE instrada ciascun token verso 8 dei 256 esperti instradati più un esperto condiviso che elabora ogni token.[1]

Basandosi su Olmo Hybrid, l'architettura combina due meccanismi di attenzione in un rapporto di attenzione ibrida 7:1, in cui ogni ottavo strato applica attenzione completa sui token precedenti.[1] Nelle valutazioni preliminari di Ai2, il modello pre-addestrato ha ottenuto prestazioni pari o superiori a Olmo 3 32B impiegando circa il 70% in meno di calcolo di addestramento.[1]

## Esecuzione del pre-addestramento su Google Cloud TPU v4

Ai2 ha progettato l'architettura del modello, i dati di addestramento Dolma, la ricetta e le valutazioni, mentre Google Cloud ha fornito l'hardware TPU v4 e ha collaborato alla co-progettazione orientata all'hardware tra JAX, MaxText, Cloud Pathways (controller singolo su 768 host), kernel personalizzati Pallas e Google Kubernetes Engine (GKE).[1][5]

Utilizzando un singolo slice di 3.072 chip Google Cloud TPU v4, il team ha pre-addestrato il modello su 14 trilioni di token in 17,8 giorni (422 ore effettive).[1] Di queste 422 ore, 406,5 ore (96,3%) sono state impiegate nei passi di addestramento, 7,0 ore (1,7%) nel salvataggio dei checkpoint e nella valutazione, e 8,4 ore (2,0%) nel ripristino da riavvii imprevisti, con un utilizzo massimo dei FLOP del modello (MFU) pari a circa il 30%.[1]

## Tempistiche di rilascio e dettagli non confermati

Ai2 ha completato il pre-addestramento nel novembre 2026 e il 10 dicembre 2026 ha riferito che il post-addestramento era ancora in corso, con una finestra di rilascio prevista per l'inizio del 2027.[1][6]

Al 13 dicembre 2026, il nome definitivo del modello di nuova generazione, la data esatta di pubblicazione e i risultati completi nei benchmark al termine del post-addestramento non sono ancora stati confermati, e la riduzione di circa il 70% nel calcolo di addestramento riflette un confronto interno preliminare di Ai2 rispetto a Olmo 3 32B.[1][6]

## Domande frequenti

### Cosa distingue Olmo dai modelli che rilasciano solo i pesi aperti?

Sin dal primo rilascio nel febbraio 2024, la famiglia Olmo di Ai2 pubblica non soltanto i pesi del modello, ma anche i dati di addestramento (Dolma), il codice di addestramento e le procedure di valutazione, consentendo ai ricercatori di riprodurre e verificare l'intera pipeline. [1][3][4]

### Quali sono i conteggi dei parametri dell'Olmo di nuova generazione annunciato nel dicembre 2026?

È un modello mixture-of-experts con 72,6 miliardi di parametri totali e 4,1 miliardi di parametri attivi per token, che instrada ciascun token verso 8 dei 256 esperti instradati più un esperto condiviso. [1]

### Come è stato pre-addestrato l'Olmo di nuova generazione?

Ai2 e Google Cloud lo hanno pre-addestrato su 14 trilioni di token in 17,8 giorni (422 ore) usando un singolo slice di 3.072 chip Google Cloud TPU v4 con JAX, MaxText, Cloud Pathways, Pallas e GKE. [1][5]

### Il modello Olmo di nuova generazione è già stato rilasciato?

No. Al 13 dicembre 2026 il post-addestramento è ancora in corso; l'inizio del 2027 è la finestra di rilascio prevista da Ai2, mentre il nome definitivo del modello e i punteggi completi di valutazione non sono ancora stati confermati. [1][6]

## Frasi citabili

- Ai2 ha introdotto OLMo per la prima volta in un articolo del 1 febbraio 2024 (arXiv:2402.00838) e ha rilasciato pesi, dati di addestramento Dolma e codice di addestramento in tutta la famiglia Olmo. [1][3][4]
- Il 10 dicembre 2026 Ai2 ha presentato i primi risultati di pre-addestramento del suo modello mixture-of-experts Olmo di nuova generazione con 72,6 miliardi di parametri totali e 4,1 miliardi di parametri attivi per token. [1][2][6]
- L'Olmo di nuova generazione è stato pre-addestrato su 14 trilioni di token in 17,8 giorni utilizzando 3.072 chip Google Cloud TPU v4 con JAX, MaxText e Cloud Pathways. [1][5]
- Nelle valutazioni preliminari Ai2 ha riportato prestazioni pari o superiori a Olmo 3 32B con circa il 70% di calcolo di addestramento in meno, mentre il post-addestramento prosegue verso l'obiettivo di inizio 2027. [1][6]

## Cronologia

- 2024-02-01: Ai2 pubblica l'articolo originale su OLMo (arXiv:2402.00838), avviando la propria famiglia di modelli linguistici aperti con pesi, dati e codice. [4]
- 2026-09-24: Google Cloud pubblica uno studio di caso che riproduce il pre-addestramento e l'addestramento intermedio di Olmo 3 7B su TPU tramite MaxText. [7]
- 2026-12-10: Ai2 e Google Cloud condividono a NeurIPS i primi risultati del nuovo Olmo MoE 72,6B/4,1B pre-addestrato su 14 trilioni di token su 3.072 chip TPU v4. [1][2][6]

## Fonti

1. Training the next Olmo with Google Cloud TPUs. Allen Institute for AI (Ai2). pubblicato 2026-12-10. https://allenai.org/blog/google-cloud-neurips (verificato 2026-12-13; tier 2: academic or news)
2. Google at NeurIPS 2026 Atlanta. Google Research. https://research.google/conferences-and-events/google-at-neurips-2026-atlanta/ (verificato 2026-12-13; tier 3: official site)
3. Olmo Open Language Models. Allen Institute for AI (Ai2). https://allenai.org/olmo (verificato 2026-12-13; tier 2: academic or news)
4. OLMo: Accelerating the Science of Language Models (arXiv:2402.00838). arXiv (Allen Institute for AI et al.). pubblicato 2024-02-01. https://arxiv.org/abs/2402.00838 (verificato 2026-12-13; tier 2: academic or news)
5. TPU v4 Architecture Documentation. Google Cloud Documentation. pubblicato 2026-12-03. https://docs.cloud.google.com/tpu/docs/v4 (verificato 2026-12-13; tier 3: official site)
6. Ai2 discloses next-generation Olmo training on Google Cloud TPUs. Data Phoenix. pubblicato 2026-12-10. https://dataphoenix.info/news/ai2-olmo-google-cloud-tpu-training-disclosure (verificato 2026-12-13; tier 2: academic or news)
7. Reproducing Olmo 3 7B pre-training in MaxText: Case study of large-scale training on TPUs. Google Developers Blog. pubblicato 2026-09-24. https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/ (verificato 2026-12-13; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Olmo (Open Language Model, OLMo)." Versione 139e1019, 2026-12-13. https://mimirwiki.com/it/wiki/olmo
---

Canonical page: [https://mimirwiki.com/it/wiki/olmo](https://mimirwiki.com/it/wiki/olmo)
