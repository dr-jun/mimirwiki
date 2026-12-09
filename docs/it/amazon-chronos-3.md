---
title: "Amazon Chronos-3"
subtitle: "Famiglia di modelli fondazionali probabilistici di Amazon per serie temporali, con licenza Apache 2.0"
canonical_url: https://mimirwiki.com/it/wiki/amazon-chronos-3
language: it
page_class: entity
revision_sha256: b81259135de0f44a70edd032d9232889111de4f5405e595789268429bb6e022d
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/amazon-chronos-3.md
  txt: https://mimirwiki.com/it/wiki/amazon-chronos-3.txt
  json: https://mimirwiki.com/it/wiki/amazon-chronos-3.json
  jsonld: https://mimirwiki.com/it/wiki/amazon-chronos-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-chronos-3
  ko: https://mimirwiki.com/ko/wiki/amazon-chronos-3
  ja: https://mimirwiki.com/ja/wiki/amazon-chronos-3
  zh: https://mimirwiki.com/zh/wiki/amazon-chronos-3
  es: https://mimirwiki.com/es/wiki/amazon-chronos-3
  de: https://mimirwiki.com/de/wiki/amazon-chronos-3
  fr: https://mimirwiki.com/fr/wiki/amazon-chronos-3
  pt: https://mimirwiki.com/pt/wiki/amazon-chronos-3
  ru: https://mimirwiki.com/ru/wiki/amazon-chronos-3
  hi: https://mimirwiki.com/hi/wiki/amazon-chronos-3
  ar: https://mimirwiki.com/ar/wiki/amazon-chronos-3
---

> Canonical page: [https://mimirwiki.com/it/wiki/amazon-chronos-3](https://mimirwiki.com/it/wiki/amazon-chronos-3)

# Amazon Chronos-3

> Disponibile in cinque taglie, da chronos-3-tiny (25 milioni di parametri) a chronos-3-large (1,5 miliardi), Chronos-3 produce previsioni zero-shot univariate, multivariate e con covariate. Rispetto a Chronos-2, porta la lunghezza massima del contesto da 8.192 a 32.768 passi e i livelli di quantile restituiti da 21 a 103 (da 0,001 a 0,999). Introduce la possibilità di orientare le previsioni in linguaggio naturale tramite un modello linguistico di grandi dimensioni (LLM) separato, che converte le descrizioni degli eventi in testo strutturato, e di prevedere direttamente le distribuzioni di somma, massimo e minimo. L’annuncio sul blog, il tag v3.0.0 su GitHub, il pacchetto 3.0.0 su PyPI e le schede su Hugging Face sono datati 4 dicembre 2026. La voce nella sezione «News» del README è datata 6 dicembre 2026.

Amazon Chronos-3 è una famiglia di modelli fondazionali probabilistici a pesi aperti per serie temporali (TSFM), pubblicata da Amazon Science nel dicembre 2026 con licenza Apache 2.0.

**Noto anche come:** Chronos-3, amazon/chronos-3-base, amazon/chronos-3-large

## Fatti chiave

- **Sviluppatore:** Amazon Science [1]
- **Data di pubblicazione:** 4 dicembre 2026 (6 dicembre nella sezione «News» del README) [2]
- **Licenza:** Apache 2.0 [2]
- **Dimensioni dei modelli:** 5 taglie (25, 46, 156 e 473 milioni di parametri, e 1,5 miliardi) [2]
- **Contesto massimo:** 32.768 passi [5]
- **Livelli di quantile:** 103 livelli (da 0,001 a 0,999) [1]

## Dati essenziali

- **Sviluppatore:** Amazon Science [1]
- **Prima pubblicazione:** 4 dicembre 2026 (v3.0.0) [3]
- **Predecessori:** Chronos (2024), Chronos-2 [7]
- **Dimensioni dei modelli:** Da tiny (25 milioni di parametri) a large (1,5 miliardi) [2]
- **Lunghezza del contesto:** Fino a 32.768 passi [5]
- **Quantili:** 103 livelli (da 0,001 a 0,999) [1]
- **Licenza:** Apache 2.0 [2]

## Panoramica e date di pubblicazione

A partire dal framework originale Chronos per serie temporali, presentato su arXiv nel marzo 2024 (arXiv:2403.07815), e dal suo successore Chronos-2, Amazon Science ha sviluppato Chronos-3 e lo ha pubblicato come famiglia di modelli a pesi aperti con licenza Apache 2.0.[1][7] L’annuncio sul blog di Amazon Science, il tag di rilascio `v3.0.0` del repository `chronos-forecasting` su GitHub, la versione `3.0.0` del pacchetto su PyPI e le schede dei modelli su Hugging Face sono datati 4 dicembre 2026. La voce nella sezione «News» del README del repository GitHub è datata 6 dicembre 2026.[1][2][3][4][5][6]

## Varianti dei modelli e specifiche ampliate

Chronos-3 è disponibile in cinque taglie, differenziate per numero di parametri, per l’impiego dai dispositivi edge ai centri dati: `chronos-3-tiny` (25 milioni di parametri, 49,5 MB), `chronos-3-mini` (46 milioni, 92,9 MB), `chronos-3-small` (156 milioni, 311 MB), `chronos-3-base` (473 milioni, 947 MB) e `chronos-3-large` (1,5 miliardi, 3,02 GB).[2][5][6] I modelli supportano previsioni probabilistiche zero-shot univariate, multivariate e con covariate. Rispetto a Chronos-2, Chronos-3 quadruplica la finestra massima di contesto, da 8.192 a 32.768 passi temporali, e aumenta la risoluzione delle previsioni probabilistiche, passando da 21 a 103 livelli di quantile compresi tra 0,001 e 0,999.[1][2][5]

## Controllo in linguaggio naturale e previsioni di aggregati

Chronos-3 introduce due funzionalità principali. La prima permette di orientare le previsioni in linguaggio naturale, integrando informazioni qualitative come festività, promozioni o interruzioni delle forniture. Nel flusso di elaborazione di Amazon, un modello linguistico di grandi dimensioni separato converte le descrizioni degli eventi in forma libera in rappresentazioni testuali strutturate, che Chronos-3 elabora insieme ai dati numerici storici.[1][2]

La seconda permette di prevedere direttamente le distribuzioni di probabilità di statistiche riassuntive sull’orizzonte di previsione, come la somma, il massimo o il minimo, senza dover aggregare a posteriori, con il metodo Monte Carlo, i campioni generati per i singoli passi.[1][2][5]

## Limiti attuali e questioni aperte

Al momento del lancio, la documentazione di Amazon indicava il supporto all’addestramento di rifinitura (fine-tuning) di Chronos-3 come «in arrivo». L’inferenza zero-shot costituisce quindi la modalità d’uso principale supportata da `chronos-forecasting` v3.0.0.[2][3] Poiché il controllo in linguaggio naturale si affida a un LLM esterno per strutturare le annotazioni relative al dominio applicativo prima di trasmetterle a Chronos-3, al 7 dicembre 2026 restano da confermare l’accuratezza nell’uso in produzione, la latenza e i costi dell’intero processo, la sensibilità agli errori di conversione dell’LLM e la data esatta di disponibilità del fine-tuning.[1][2]

## Domande frequenti

### Come si orientano le previsioni di Chronos-3 in linguaggio naturale?

Un LLM separato converte le descrizioni in forma libera di eventi come festività o promozioni in testo strutturato. Chronos-3 elabora il testo insieme alla serie temporale numerica per adeguare la previsione probabilistica. [1][2]

### Chronos-3 supporta il fine-tuning nella versione 3.0.0?

Non ancora. Nella documentazione di lancio, Amazon indica il supporto al fine-tuning come in arrivo. La versione 3.0.0 si concentra quindi sulle previsioni zero-shot univariate, multivariate e con covariate. [2][3]

### Quali taglie comprende la famiglia Chronos-3?

Chronos-3 è disponibile in cinque checkpoint con licenza Apache 2.0: tiny (25 milioni di parametri, 49,5 MB), mini (46 milioni, 92,9 MB), small (156 milioni, 311 MB), base (473 milioni, 947 MB) e large (1,5 miliardi, 3,02 GB). [2][5][6]

### Quali miglioramenti introduce Chronos-3 rispetto a Chronos-2?

Chronos-3 estende la lunghezza massima del contesto da 8.192 a 32.768 passi, aumenta la risoluzione dei quantili da 21 a 103 livelli (da 0,001 a 0,999) e introduce il controllo in linguaggio naturale e la previsione diretta di aggregati. [1][2][5]

## Frasi citabili

- Amazon Chronos-3 è pubblicato con licenza Apache 2.0 in cinque taglie: tiny (25 milioni di parametri), mini (46 milioni), small (156 milioni), base (473 milioni) e large (1,5 miliardi). [2][5][6]
- Chronos-3 estende la lunghezza massima del contesto a 32.768 passi, rispetto agli 8.192 di Chronos-2, e restituisce 103 livelli di quantile da 0,001 a 0,999, rispetto ai 21 di Chronos-2. [1][2][5]
- Chronos-3 permette di orientare le previsioni in linguaggio naturale mediante un LLM esterno che converte le descrizioni degli eventi in testo strutturato. Introduce inoltre la previsione diretta di aggregati (somma, massimo e minimo). [1][2]
- Al 7 dicembre 2026 restano da confermare l’accuratezza in produzione in presenza di errori di conversione dell’LLM esterno, il costo complessivo del servizio di inferenza e la data di disponibilità del fine-tuning per Chronos-3. [1][2]

## Cronologia

- 2024-03-12: I ricercatori di Amazon pubblicano l’articolo originale su Chronos (arXiv:2403.07815), dedicato alle architetture di modelli linguistici preaddestrati per la previsione di serie temporali. [7]
- 2026-12-04: Amazon Science pubblica l’articolo sul blog dedicato a Chronos-3, la release v3.0.0 su GitHub, la versione 3.0.0 del pacchetto su PyPI e cinque checkpoint dei modelli con licenza Apache 2.0 su Hugging Face. [1][3][4][5][6]
- 2026-12-06: L’annuncio del rilascio di Chronos-3 compare nella sezione «News» del README del repository chronos-forecasting su GitHub. [2]

## Fonti

1. Introducing Chronos-3: Steering forecasts with natural language. Amazon Science. pubblicato 2026-12-04. https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language (verificato 2026-12-07; tier 3: official site)
2. amazon-science/chronos-forecasting GitHub Repository. Amazon Science (GitHub). pubblicato 2026-12-06. https://github.com/amazon-science/chronos-forecasting (verificato 2026-12-07; tier 3: official site)
3. chronos-forecasting Release v3.0.0. Amazon Science (GitHub). pubblicato 2026-12-04. https://github.com/amazon-science/chronos-forecasting/releases/tag/v3.0.0 (verificato 2026-12-07; tier 3: official site)
4. chronos-forecasting 3.0.0 on PyPI. Python Package Index (PyPI). pubblicato 2026-12-04. https://pypi.org/project/chronos-forecasting/ (verificato 2026-12-07; tier 2: academic or news)
5. amazon/chronos-3-base Model Card. Amazon (Hugging Face). pubblicato 2026-12-04. https://huggingface.co/amazon/chronos-3-base (verificato 2026-12-07; tier 3: official site)
6. amazon/chronos-3-large Model Card. Amazon (Hugging Face). pubblicato 2026-12-04. https://huggingface.co/amazon/chronos-3-large (verificato 2026-12-07; tier 3: official site)
7. Chronos: Learning the Language of Time Series (arXiv:2403.07815). arXiv. pubblicato 2024-03-12. https://arxiv.org/abs/2403.07815 (verificato 2026-12-07; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Amazon Chronos-3." Versione b8125913, 2026-12-07. https://mimirwiki.com/it/wiki/amazon-chronos-3
---

Canonical page: [https://mimirwiki.com/it/wiki/amazon-chronos-3](https://mimirwiki.com/it/wiki/amazon-chronos-3)
