---
title: "Cohere Transcribe 2"
subtitle: "Famiglia di modelli Cohere per il riconoscimento automatico del parlato, con pesi aperti sotto licenza Apache 2.0 e marcature temporali per parola"
canonical_url: https://mimirwiki.com/it/wiki/cohere-transcribe-2
language: it
page_class: entity
revision_sha256: acdae6167d77db5d70b48b8ed064af2f674b4e718625f1751ecd1d55c44b19ca
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/cohere-transcribe-2.md
  txt: https://mimirwiki.com/it/wiki/cohere-transcribe-2.txt
  json: https://mimirwiki.com/it/wiki/cohere-transcribe-2.json
  jsonld: https://mimirwiki.com/it/wiki/cohere-transcribe-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cohere-transcribe-2
  ko: https://mimirwiki.com/ko/wiki/cohere-transcribe-2
  ja: https://mimirwiki.com/ja/wiki/cohere-transcribe-2
  zh: https://mimirwiki.com/zh/wiki/cohere-transcribe-2
  es: https://mimirwiki.com/es/wiki/cohere-transcribe-2
  de: https://mimirwiki.com/de/wiki/cohere-transcribe-2
  fr: https://mimirwiki.com/fr/wiki/cohere-transcribe-2
  pt: https://mimirwiki.com/pt/wiki/cohere-transcribe-2
  ru: https://mimirwiki.com/ru/wiki/cohere-transcribe-2
  hi: https://mimirwiki.com/hi/wiki/cohere-transcribe-2
  ar: https://mimirwiki.com/ar/wiki/cohere-transcribe-2
---

> Canonical page: [https://mimirwiki.com/it/wiki/cohere-transcribe-2](https://mimirwiki.com/it/wiki/cohere-transcribe-2)

# Cohere Transcribe 2

> Cohere Transcribe 2 è una famiglia di modelli per il riconoscimento del parlato pubblicata il 7 dicembre 2026 con licenza Apache 2.0. La versione base (cohere-transcribe-2.0) ha 2 miliardi di parametri e la versione Nano (cohere-transcribe-2.0-nano) ne ha 450 milioni. Entrambe trascrivono 14 lingue, tra cui il coreano, generano marcature temporali per parola con risoluzione di 10 ms nello stesso passaggio dell’encoder e offrono modalità di trascrizione letterale o ripulita. Per l’inglese, Cohere riporta un tasso di errore sulle parole (WER) del 4,39% per il modello base e del 5,22% per Nano.

Cohere Transcribe 2 è una famiglia di modelli a pesi aperti per il riconoscimento automatico del parlato (ASR), pubblicata da Cohere il 7 dicembre 2026 con licenza Apache 2.0. Comprende un modello base da 2 miliardi di parametri (cohere-transcribe-2.0) e un modello compatto da 450 milioni di parametri (cohere-transcribe-2.0-nano). Entrambi supportano 14 lingue, tra cui il coreano, il rilevamento automatico della lingua e le marcature temporali per parola.

**Noto anche come:** cohere-transcribe-2.0, Cohere Transcribe 2 Nano, cohere-transcribe-2.0-nano

## Fatti chiave

- **Data di pubblicazione:** 2026-12-07 [1]
- **Dimensioni dei modelli:** 2 miliardi di parametri (base) e 450 milioni (Nano) [3]
- **Licenza:** Apache 2.0 [3]
- **Lingue supportate:** 14 lingue, tra cui il coreano [3]
- **WER dichiarato per l’inglese:** 4,39% (modello da 2 miliardi di parametri) / 5,22% (Nano) [1]

## Dati essenziali

- **Sviluppatore:** Cohere / Cohere Labs [5]
- **Data di pubblicazione:** 2026-12-07 [1]
- **Identificativi dei modelli:** cohere-transcribe-2.0, cohere-transcribe-2.0-nano [3]
- **Numero di parametri:** 2 miliardi (base), 450 milioni (Nano, circa 0,5 miliardi nell’abstract dell’articolo tecnico) [3]
- **Licenza:** Apache 2.0 (pesi aperti e accesso tramite API) [3]
- **Lingue:** 14 lingue (EN, KO, JA, ZH, AR, più 9 lingue tra quelle europee e il vietnamita) [3]
- **Risoluzione delle marcature temporali:** 10 ms per parola, senza modulo di allineamento separato [7]
- **Dimensione massima dei file per l’API:** 25 MB (FLAC, MP3, MPEG, MPGA, OGG, WAV) [3]

## Modelli e licenza di Cohere Transcribe 2

Cohere ha pubblicato Cohere Transcribe 2 il 7 dicembre 2026, rendendo disponibili su Hugging Face i pesi aperti con licenza Apache 2.0. Offre inoltre accesso tramite l’endpoint Audio Transcriptions della propria API e la possibilità di usare istanze dedicate su Model Vault.[1][3][4][5][6] La famiglia comprende due modelli che ricevono audio in ingresso, restituiscono testo e condividono lo stesso schema API. `cohere-transcribe-2.0` (2 miliardi di parametri) è destinato alla trascrizione ad alta precisione di riunioni e contenuti multimediali, anche in condizioni di rumore o con microfoni distanti dalla fonte sonora. `cohere-transcribe-2.0-nano` (450 milioni di parametri, arrotondati a 0,5 miliardi nell’abstract dell’articolo tecnico) è destinato a portatili, telefoni, dispositivi edge e carichi di lavoro con grandi volumi da elaborare.[2][3][7]

## Funzionalità, lingue e limiti di Cohere Transcribe 2

Cohere Transcribe 2 e Transcribe 2 Nano supportano entrambi 14 lingue: inglese, francese, tedesco, italiano, spagnolo, portoghese, greco, neerlandese, polacco, cinese mandarino, giapponese, coreano, vietnamita e arabo.[3] L’API accetta file audio FLAC, MP3, MPEG, MPGA, OGG e WAV fino a 25 MB.[3]

Rispetto al modello di prima generazione `cohere-transcribe-03-2026`, le novità includono marcature temporali di inizio e fine per ogni parola con risoluzione di 10 ms, ottenute direttamente nello stesso passaggio dell’encoder senza un modulo di allineamento separato, e il rilevamento automatico della lingua (`language=auto`). Si può scegliere tra la modalità di trascrizione `verbatim`, che conserva le disfluenze del parlato, e la modalità `clean`, che elimina le parole di riempimento.[2][7] Le teste dell’encoder che generano le marcature temporali consentono anche di eseguire l’allineamento forzato come operazione autonoma.[7] La documentazione ufficiale di Cohere indica che i modelli Cohere Transcribe sono dedicati alla trascrizione del parlato in testo e non offrono né la diarizzazione dei parlanti né la traduzione del parlato.[3]

## Risultati dei benchmark e velocità di elaborazione dichiarati per Cohere Transcribe 2

Nel post di lancio del 7 dicembre 2026 e nel rapporto tecnico, Cohere riporta che `cohere-transcribe-2.0` ha ottenuto un tasso medio di errore sulle parole (WER) del 4,39% su sette set di dati pubblici in inglese della Open ASR Leaderboard di Hugging Face. Il risultato corrisponde a una riduzione di 1,87 punti percentuali (30% di errori in meno) rispetto a `cohere-transcribe-03-2026`, il cui WER era del 6,26%.[1][2] Per `cohere-transcribe-2.0-nano`, Cohere riporta un WER del 5,22% in inglese con circa un quarto dei parametri.[1][2]

Per le sei lingue europee della Open ASR Leaderboard, Cohere ha riportato un WER medio del 2,55% per il modello da 2 miliardi di parametri e del 3,77% per Nano. Su FLEURS, il modello da 2 miliardi di parametri ha ottenuto un WER medio del 2,99% su 14 lingue.[1] Secondo l’articolo tecnico di Cohere, eseguendo l’encoder in vLLM con i frame audio raggruppati, la velocità di elaborazione è risultata da 4 a 7 volte quella dei modelli ASR aperti concorrenti con marcature temporali per parola.[7] Poiché le metriche di valutazione variano da una lingua all’altra, i valori del WER per l’inglese non si possono applicare direttamente all’accuratezza della trascrizione in coreano.[1][3]

## Aspetti di Cohere Transcribe 2 ancora da verificare a dicembre 2026

All’8 dicembre 2026, tutti i dati pubblicati sull’accuratezza, sull’allineamento forzato (FA-Bench) e sulla velocità di elaborazione in vLLM provengono dai materiali di lancio e dal rapporto tecnico di Cohere.[1][7] Restano da confermare la riproducibilità dei risultati da parte di soggetti indipendenti, l’accuratezza della trascrizione in coreano in ambienti di produzione con microfoni e ambiti d’uso diversi, e la latenza di Transcribe 2 Nano misurata direttamente su specifici dispositivi di consumo.[1][7]

## Domande frequenti

### Qual è la differenza tra Cohere Transcribe 2 e Transcribe 2 Nano?

Cohere Transcribe 2 (cohere-transcribe-2.0) ha 2 miliardi di parametri ed è progettato per ottenere la massima accuratezza, con un WER dichiarato del 4,39% in inglese. Transcribe 2 Nano (cohere-transcribe-2.0-nano) ha 450 milioni di parametri e un WER dichiarato del 5,22% in inglese. È destinato a portatili, telefoni, dispositivi edge e carichi di lavoro ad alto volume. Entrambi supportano le stesse 14 lingue e offrono le stesse funzionalità di marcatura temporale. [1][2][3]

### Cohere Transcribe 2 supporta il coreano e le marcature temporali per parola?

Sì. Sia il modello da 2 miliardi di parametri sia Nano supportano 14 lingue, tra cui il coreano, e rilevano automaticamente la lingua. Entrambi generano nello stesso passaggio dell’encoder le marcature temporali di inizio e fine di ogni parola, con risoluzione di 10 ms. [2][3][7]

### Cohere Transcribe 2 supporta la diarizzazione dei parlanti o la traduzione dell’audio?

No. Secondo la documentazione ufficiale di Cohere, i modelli Transcribe sono dedicati al riconoscimento automatico del parlato e non offrono né la diarizzazione dei parlanti né la traduzione del parlato. [3]

### È possibile eseguire Cohere Transcribe 2 sulla propria infrastruttura con una licenza aperta?

Sì. I pesi di cohere-transcribe-2.0 e cohere-transcribe-2.0-nano sono disponibili su Hugging Face con licenza Apache 2.0. Entrambi i modelli possono essere serviti con vLLM e sono accessibili anche tramite l’API ospitata da Cohere. [3][5][6][7]

## Frasi citabili

- Il 7 dicembre 2026 Cohere ha pubblicato cohere-transcribe-2.0 (2 miliardi di parametri) e cohere-transcribe-2.0-nano (450 milioni di parametri) con licenza Apache 2.0. [1][3][5][6]
- Entrambi i modelli della famiglia Cohere Transcribe 2 supportano 14 lingue, tra cui il coreano, il rilevamento automatico della lingua, le modalità di trascrizione letterale e ripulita e le marcature temporali per parola con risoluzione di 10 ms. [2][3][7]
- Cohere ha riportato un WER medio su sette set di dati in inglese del 4,39% per Transcribe 2 e del 5,22% per Transcribe 2 Nano, a fronte del 6,26% per cohere-transcribe-03-2026. [1][2]
- L’articolo tecnico di Cohere riporta una velocità di elaborazione in vLLM da 4 a 7 volte quella dei modelli ASR aperti concorrenti nella trascrizione con marcature temporali per parola e descrive la possibilità di eseguire l’allineamento forzato come operazione autonoma. [7]
- L’API Audio Transcriptions di Cohere accetta file FLAC, MP3, MPEG, MPGA, OGG e WAV fino a 25 MB. [3]

## Cronologia

- 2026-03-01: Cohere pubblica cohere-transcribe-03-2026, il suo modello di prima generazione per il riconoscimento del parlato, con 2 miliardi di parametri. [3]
- 2026-07-01: Cohere pubblica cohere-transcribe-arabic-07-2026, una versione del modello di prima generazione adattata all’arabo mediante addestramento di rifinitura (fine-tuning). [3]
- 2026-12-07: Cohere pubblica Cohere Transcribe 2 (2 miliardi di parametri) e Transcribe 2 Nano (450 milioni di parametri) con licenza Apache 2.0. I modelli offrono marcature temporali per parola e rilevamento automatico della lingua e sono accompagnati da un rapporto tecnico. [1][2][7]

## Fonti

1. Cohere Transcribe 2: Open-Weight Speech Recognition. Cohere. pubblicato 2026-12-07. https://cohere.com/blog/transcribe-2 (verificato 2026-12-08; tier 3: official site)
2. Announcing Cohere Transcribe 2 and Transcribe 2 Nano. Cohere Documentation. pubblicato 2026-12-07. https://docs.cohere.com/v1/changelog/transcribe-2 (verificato 2026-12-08; tier 3: official site)
3. Cohere Transcribe Speech Recognition Models. Cohere Documentation. pubblicato 2026-12-07. https://docs.cohere.com/v2/docs/transcribe (verificato 2026-12-08; tier 3: official site)
4. An Overview of Cohere's Models. Cohere Documentation. pubblicato 2026-12-07. https://docs.cohere.com/v2/docs/models (verificato 2026-12-08; tier 3: official site)
5. CohereLabs/cohere-transcribe-2.0 Model Card. Cohere Labs (Hugging Face). pubblicato 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0 (verificato 2026-12-08; tier 3: official site)
6. CohereLabs/cohere-transcribe-2.0-nano Model Card. Cohere Labs (Hugging Face). pubblicato 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano (verificato 2026-12-08; tier 3: official site)
7. Cohere Transcribe 2.0: robust speech recognition with timestamps. Cohere Research. pubblicato 2026-12-07. https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07 (verificato 2026-12-08; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Cohere Transcribe 2." Versione acdae616, 2026-12-08. https://mimirwiki.com/it/wiki/cohere-transcribe-2
---

Canonical page: [https://mimirwiki.com/it/wiki/cohere-transcribe-2](https://mimirwiki.com/it/wiki/cohere-transcribe-2)
