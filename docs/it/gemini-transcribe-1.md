---
title: "Gemini Transcribe 1"
subtitle: "Famiglia di modelli Google di riconoscimento vocale automatico per audio registrato e dal vivo"
canonical_url: https://mimirwiki.com/it/wiki/gemini-transcribe-1
language: it
page_class: entity
revision_sha256: 4fbeb2a98c0149a9d0d14e5fd03f1dbebd968feee7ee41a2d926aa46096d33a7
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/gemini-transcribe-1.md
  txt: https://mimirwiki.com/it/wiki/gemini-transcribe-1.txt
  json: https://mimirwiki.com/it/wiki/gemini-transcribe-1.json
  jsonld: https://mimirwiki.com/it/wiki/gemini-transcribe-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-transcribe-1
  ko: https://mimirwiki.com/ko/wiki/gemini-transcribe-1
  ja: https://mimirwiki.com/ja/wiki/gemini-transcribe-1
  zh: https://mimirwiki.com/zh/wiki/gemini-transcribe-1
  es: https://mimirwiki.com/es/wiki/gemini-transcribe-1
  de: https://mimirwiki.com/de/wiki/gemini-transcribe-1
  fr: https://mimirwiki.com/fr/wiki/gemini-transcribe-1
  pt: https://mimirwiki.com/pt/wiki/gemini-transcribe-1
  ru: https://mimirwiki.com/ru/wiki/gemini-transcribe-1
  hi: https://mimirwiki.com/hi/wiki/gemini-transcribe-1
  ar: https://mimirwiki.com/ar/wiki/gemini-transcribe-1
---

> Canonical page: [https://mimirwiki.com/it/wiki/gemini-transcribe-1](https://mimirwiki.com/it/wiki/gemini-transcribe-1)

# Gemini Transcribe 1

> Gemini Transcribe 1 è la famiglia di modelli di riconoscimento vocale automatico (ASR) lanciata da Google il 2026-12-10 (17:00 UTC), che affianca Gemini Transcribe 1 per l'audio registrato (fino a 8 ore per input, timestamp per parola, 93 lingue) e Gemini Transcribe Live 1 per lo streaming audio in tempo reale (fino a 10 minuti per connessione con ripresa della sessione, 88 lingue). La diarizzazione dei parlanti supporta fino a 8 parlanti su clip brevi entro i limiti documentati.

Gemini Transcribe 1 è una famiglia di modelli di riconoscimento vocale automatico (ASR) annunciata da Google il 2026-12-10 alle 17:00 UTC. Gemini Transcribe 1 trascrive audio preregistrato fino a 8 ore per input con marcature temporali a livello di parola, mentre Gemini Transcribe Live 1 trasmette trascrizioni provvisorie e definitive per audio dal vivo. I modelli supportano 93 lingue in registrazione e 88 dal vivo, incluso il coreano.

**Noto anche come:** Gemini Transcribe Live 1, Google Gemini Transcribe 1

## Fatti chiave

- **Sviluppatore:** Google / Google DeepMind [1]
- **Data di rilascio:** 2026-12-10 17:00 UTC (12-11 02:00 KST) [1]
- **Durata massima di input:** 8 ore (registrato); 10 min/conn. (dal vivo) (al 2026-12-11) [2]
- **Copertura linguistica:** 93 registrato / 88 dal vivo (incl. coreano) (al 2026-12-11) [3]

## Dati essenziali

- **Famiglia di modelli:** Gemini Transcribe 1 / Live 1 [1]
- **Sviluppatore:** Google / Google DeepMind [3]
- **Attività:** Riconoscimento vocale automatico (ASR) [1]
- **Annunciato:** 2026-12-10 17:00 UTC [1]
- **Limite input registrato:** Fino a 8 ore per input (al 2026-12-11) [2]
- **Limite connessione live:** Fino a 10 minuti per connessione (al 2026-12-11) [2]
- **Lingue supportate:** 93 (registrato), 88 (dal vivo) (al 2026-12-11) [3]
- **Canali di distribuzione:** Google Cloud e Gemini API [7]

## Panoramica di Gemini Transcribe 1

Gemini Transcribe 1 è la famiglia di modelli di riconoscimento vocale automatico (ASR) di Google annunciata il 2026-12-10 alle 17:00 UTC (2026-12-11 alle 02:00 KST).[1][7] La famiglia comprende due varianti specializzate: Gemini Transcribe 1 per file audio preregistrati e Gemini Transcribe Live 1 per il parlato in streaming in tempo reale.[1][7]

Google distribuisce i modelli tramite Google Cloud e la Gemini API, con documentazione separata che disciplina la disponibilità per piattaforma, gli identificatori dei modelli e i prezzi API per input audio e output testuale.[2][4][7]

## Audio registrato e diarizzazione dei parlanti in Gemini Transcribe 1

Gemini Transcribe 1 elabora singoli input audio registrati fino a 8 ore e genera marcature temporali a livello di parola.[2] Secondo la model card e la documentazione di Google, il modello registrato supporta 93 lingue incluso il coreano, sebbene un sottoinsieme di lingue rimanga sperimentale.[2][3]

La diarizzazione dei parlanti (separazione degli interventi per parlante) supporta fino a 8 parlanti solo su registrazioni brevi.[1][2][3] Il post di lancio e la model card di Google indicano un limite inferiore a 15 minuti, mentre la documentazione di Google Cloud specifica fino a 15 minuti e contrassegna la diarizzazione per tre o più parlanti come funzionalità sperimentale.[1][2][3]

## Trascrizione in tempo reale con Gemini Transcribe Live 1

Gemini Transcribe Live 1 trascrive il parlato in corso in tempo reale, restituendo risultati sia provvisori sia definitivi mentre i parlanti intervengono.[1][2] Il modello live supporta 88 lingue incluso il coreano, con alcune lingue classificate come sperimentali.[3]

La documentazione di Google Cloud specifica una durata massima di 10 minuti per connessione di streaming, insieme ai requisiti di ripresa della sessione per sessioni in tempo reale più lunghe.[2]

## Valutazione esterna e ambito non verificato di Gemini Transcribe 1

L'osservatorio indipendente Artificial Analysis inserisce Gemini Transcribe 1 nella propria classifica speech-to-text non streaming e pubblica la relativa metodologia di valutazione speech-to-text, inclusi gli ambiti di test sul tasso di errore delle parole (WER).[5][6]

Al 2026-12-11, l'accuratezza effettiva di trascrizione in tutte le lingue, accenti e condizioni telefoniche, nonché gli importi reali fatturati ai clienti nei diversi percorsi di distribuzione, non possono essere generalizzati unicamente sulla base di dataset di benchmark o ipotesi di prezzi di listino.[4][6]

## Domande frequenti

### Qual è la differenza tra Gemini Transcribe 1 e Gemini Transcribe Live 1?

Gemini Transcribe 1 trascrive audio preregistrato fino a 8 ore per input con marcature temporali per parola in 93 lingue, mentre Gemini Transcribe Live 1 gestisce audio in streaming dal vivo con risultati provvisori e definitivi in 88 lingue. [1][2][3]

### Quali sono i limiti della diarizzazione dei parlanti in Gemini Transcribe 1?

La diarizzazione fino a 8 parlanti si applica solo a registrazioni brevi (meno di 15 minuti nel post sul blog e nella model card; fino a 15 minuti nella documentazione Google Cloud) e la diarizzazione per tre o più parlanti è indicata come sperimentale nella documentazione Cloud. [1][2][3]

### Quanto può durare una connessione di streaming di Gemini Transcribe Live 1?

La documentazione Google Cloud specifica fino a 10 minuti per connessione, con requisiti di ripresa della sessione per proseguire oltre tale intervallo. [2]

### Gemini Transcribe 1 supporta il coreano?

Sì. Il coreano è incluso tra le 93 lingue supportate da Gemini Transcribe 1 e le 88 lingue supportate da Gemini Transcribe Live 1, sebbene alcune lingue supportate siano sperimentali. [3]

## Frasi citabili

- Google ha annunciato i modelli di riconoscimento vocale automatico Gemini Transcribe 1 e Gemini Transcribe Live 1 il 2026-12-10 alle 17:00 UTC. [1][7]
- Gemini Transcribe 1 supporta fino a 8 ore di audio registrato per singolo input con marcature temporali a livello di parola in 93 lingue, incluso il coreano. [2][3]
- La diarizzazione fino a 8 parlanti si applica solo a clip brevi (meno di 15 minuti nella model card, fino a 15 minuti nella documentazione Cloud), con 3 o più parlanti indicati come sperimentali nella documentazione Cloud. [1][2][3]
- Gemini Transcribe Live 1 restituisce trascrizioni in streaming provvisorie e definitive in 88 lingue, con Google Cloud che documenta un limite di 10 minuti per connessione e regole di ripresa della sessione. [2][3]
- Artificial Analysis elenca Gemini Transcribe 1 nella propria classifica speech-to-text non streaming secondo la metodologia di valutazione ASR pubblicata. [5][6]

## Cronologia

- 2026-12-10: Google annuncia Gemini Transcribe 1 e Gemini Transcribe Live 1 alle 17:00 UTC e aggiorna la documentazione Google Cloud e il changelog della Gemini API. [1][2][7]

## Fonti

1. Gemini Transcribe 1 launch announcement. Google. pubblicato 2026-12-10. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/ (verificato 2026-12-11; tier 3: official site)
2. Gemini Transcribe 1 model documentation. Google Cloud. pubblicato 2026-12-10. https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1 (verificato 2026-12-11; tier 3: official site)
3. Gemini Transcribe 1 Model Card. Google DeepMind. https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf (verificato 2026-12-11; tier 3: official site)
4. Gemini API Pricing. Google AI Studio. https://aistudio.google.com/docs/pricing.md (verificato 2026-12-11; tier 3: official site)
5. Non-Streaming Speech-to-Text Leaderboard. Artificial Analysis. https://artificialanalysis.ai/speech-to-text/non-streaming (verificato 2026-12-11; tier 2: academic or news)
6. Speech-to-Text Evaluation Methodology. Artificial Analysis. https://artificialanalysis.ai/methodology/speech-to-text (verificato 2026-12-11; tier 2: academic or news)
7. Gemini API Changelog (2026-12-10). Google AI Studio. pubblicato 2026-12-10. https://aistudio.google.com/docs/changelog (verificato 2026-12-11; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Gemini Transcribe 1." Versione 4fbeb2a9, 2026-12-11. https://mimirwiki.com/it/wiki/gemini-transcribe-1
---

Canonical page: [https://mimirwiki.com/it/wiki/gemini-transcribe-1](https://mimirwiki.com/it/wiki/gemini-transcribe-1)
