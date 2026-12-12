---
title: "Kanana-2-o-1.3b"
subtitle: "Modello omnimodale compatto di Kakao per l’esecuzione sul dispositivo, in grado di elaborare testo, immagini e audio e di generare risposte testuali"
canonical_url: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b
language: it
page_class: entity
revision_sha256: 15ebe32001e1adedbdb21837495597a59489c98ac35b2147e67e020fd4ab1514
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b.md
  txt: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b.txt
  json: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b.json
  jsonld: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/kanana-2-o-1-3b
  ko: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b
  ja: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b
  zh: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b
  es: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b
  de: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b
  fr: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b
  pt: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b
  ru: https://mimirwiki.com/ru/wiki/kanana-2-o-1-3b
  hi: https://mimirwiki.com/hi/wiki/kanana-2-o-1-3b
  ar: https://mimirwiki.com/ar/wiki/kanana-2-o-1-3b
---

> Canonical page: [https://mimirwiki.com/it/wiki/kanana-2-o-1-3b](https://mimirwiki.com/it/wiki/kanana-2-o-1-3b)

# Kanana-2-o-1.3b

> Kanana-2-o-1.3b è un modello omnimodale leggero di Kakao per l’esecuzione sul dispositivo, pubblicato l’11 dicembre 2026 con la Kanana Open License insieme alla variante W4A16 quantizzata a 4 bit e al modello ausiliario DFlash2 per la decodifica speculativa. Combina un modello linguistico da 1,29 miliardi di parametri con codificatori visivi e audio compatti, per un totale di 1,53 miliardi. Supporta la trascrizione e la traduzione in streaming tra coreano e inglese, la diarizzazione fino a 7 parlanti e 20 minuti e la chiamata a strumenti.

Kanana-2-o-1.3b è un modello di IA omnimodale compatto progettato per l’esecuzione sul dispositivo, pubblicato da Kakao l’11 dicembre 2026 su Hugging Face con la Kanana Open License. Con circa 1,53 miliardi di parametri distribuiti tra le componenti linguistiche, visive e audio, accetta input combinati di testo, immagini e audio in coreano e inglese e produce risposte testuali.

**Noto anche come:** kanana-2-o-1.3b, Kakao Kanana-2-o-1.3b

## Fatti chiave

- **Sviluppatore:** Kakao Corp. [1]
- **Data di pubblicazione:** 2026-12-11 (Hugging Face) [1]
- **Parametri totali:** 1,53 miliardi (LLM da 1,29 miliardi e codificatori visivi e audio) [3]
- **Modalità:** Testo, immagini e audio in ingresso, testo in uscita [3]
- **Licenza:** Kanana Open License (uso commerciale soggetto a condizioni) [4]

## Dati essenziali

- **Nome del modello:** Kanana-2-o-1.3b [3]
- **Sviluppatore:** Kakao Corp. [1]
- **Data di pubblicazione:** 2026-12-11 [1]
- **Lingue:** Coreano, inglese [3]
- **Parametri totali:** 1,53 miliardi (LLM da 1,29 miliardi, codificatori da 238,5 milioni) [3]
- **Varianti pubblicate:** Base (BF16), W4A16 a 4 bit, modello ausiliario DFlash2 [1]
- **Riconoscimento vocale con più parlanti (ASR):** Fino a 7 parlanti e 20 minuti [3]
- **Licenza:** Kanana Open License (datata 2025-07-17) [4]
- **Repository:** huggingface.co/kakaocorp/kanana-2-o-1.3b [3]

## Architettura e varianti pubblicate di Kanana-2-o-1.3b

Dopo aver presentato il proprio piano di sviluppo a if(kakao)26 nell’ottobre 2026 e aver pubblicato separatamente il codificatore visivo nell’ottobre 2026 e quello audio nel dicembre 2026, Kakao ha pubblicato Kanana-2-o-1.3b su Hugging Face l’11 dicembre 2026.[1][2][3] Progettato per funzionare localmente su smartphone e dispositivi con risorse limitate senza trasmettere fotografie o registrazioni vocali a server esterni, il modello combina cinque moduli per un totale di 1,53 miliardi di parametri.[1][3]

| Componente | Nome del modulo | Parametri |
| --- | --- | --- |
| Modello linguistico | kanana-2-1.3b-instruct | 1,29 miliardi |
| Codificatore visivo | kanana-2-vision-encoder-tiny | 98,7 milioni |
| Proiettore visivo | Fusione di patch 2×2 (MLP) | 6,8 milioni |
| Codificatore audio | kanana-2-audio-encoder-tiny | 122 milioni |
| Proiettore audio | 1-D C-Abstractor | 11 milioni |
| Totale | Kanana-2-o-1.3b | 1,53 miliardi |

Oltre ai pesi del modello base in BF16, Kakao ha pubblicato un ramo quantizzato a 4 bit (`w4a16`), che riduce l’uso della memoria a circa un terzo, e un ramo ausiliario (`dflash2`) che contiene un modello di bozza per accelerare la generazione tramite decodifica speculativa.[1][3][5][6]

## Capacità omnimodali e funzioni vocali di Kanana-2-o-1.3b

Kanana-2-o-1.3b elabora congiuntamente testo, immagini e audio in un’unica richiesta e genera risposte testuali in coreano e inglese.[1][3] Per esempio, l’utente può fornire la fotografia di un avviso insieme a una domanda a voce, così che il modello interpreti congiuntamente l’immagine e il parlato, oppure può digitare istruzioni che fanno riferimento a una clip audio.[1][3]

Secondo la scheda ufficiale del modello su Hugging Face, Kanana-2-o-1.3b supporta la trascrizione del parlato in testo (STT) e la traduzione tra coreano e inglese in streaming, producendo brevi blocchi di testo mentre riceve ancora l’audio. Supporta inoltre il riconoscimento automatico del parlato (ASR) con identificativi dei parlanti e riferimenti temporali per un massimo di 7 parlanti e 20 minuti di audio, nonché la chiamata a funzioni o strumenti tramite l’interfaccia OpenAI per gli strumenti, a partire da richieste digitate o vocali.[3] Il modello può essere caricato tramite Hugging Face Transformers (`trust_remote_code=True`) o distribuito con vLLM.[3]

## Risultati della valutazione di Kanana-2-o-1.3b e benchmark sul parlato coreano

Nell’annuncio dell’11 dicembre 2026, Kakao ha dichiarato di aver valutato Kanana-2-o-1.3b su 52 benchmark raggruppati in 6 ambiti. Secondo Kakao, il modello ha ottenuto un punteggio medio di 74,1 nella comprensione di immagini in coreano (13,1 punti in più rispetto a HyperCLOVAX-SEED-Omni-8B di Naver nel confronto condotto da Kakao) e di 65,6 nella comprensione di audio in coreano (0,3 punti in più rispetto a Raon-Speech-9B di Krafton).[1]

La scheda ufficiale del modello cita due studi sulla valutazione del parlato coreano. Il primo riguarda KVoiceBench, KOpenAudioBench e KMMAU (arXiv:2605.27984, 12.345 campioni per quesiti orali in coreano, SpokenQA, e compiti di comprensione audio). Il secondo riguarda KoALa-Bench (arXiv:2604.19782, pubblicato a EMNLP 2026), che comprende sei compiti relativi alla comprensione del parlato coreano, alla fedeltà e ai quesiti di ascolto sulla cultura coreana e del CSAT.[3][7][8]

## Condizioni di licenza e aspetti da verificare di Kanana-2-o-1.3b

Kanana-2-o-1.3b è distribuito secondo il Kanana Open License Agreement, datato 17 luglio 2025. L’accordo concede una licenza limitata, non esclusiva, valida in tutto il mondo e senza royalty per usare, modificare e ridistribuire il modello, a condizione di rispettare le linee guida di Kakao per l’IA responsabile (Guidelines for Responsible AI), conservare gli avvisi, segnalare le modifiche e mostrare la dicitura "Powered by Kanana" nelle interfacce o nella documentazione pertinenti.[4] La sezione 4.1 richiede una licenza commerciale separata di Kakao per offrire o rivendere a terzi l’accesso tramite API o servizi cloud, incorporare il modello in soluzioni di integrazione di sistemi o di installazione in sede (on-premises) destinate a terzi, oppure offrirlo o rivenderlo integrato in prodotti di terzi che lo eseguono sul dispositivo. Al di fuori dei casi previsti dalla sezione 4.1, la sezione 4.2 consente di usare il modello per sviluppare e gestire i propri servizi senza una licenza commerciale separata.[4] Kakao non rivendica alcun diritto sui contenuti generati.[4]

Al 12 dicembre 2026 restano da verificare le misurazioni indipendenti della velocità di inferenza, della memoria occupata e del consumo di batteria sui singoli modelli di smartphone, la qualità nell’uso reale con registrazioni lunghe e dialetti regionali coreani, e le condizioni di licenza commerciale applicabili caso per caso a specifici modelli di business.[1][3][4]

## Domande frequenti

### Quali input e output supporta Kanana-2-o-1.3b?

Kanana-2-o-1.3b accetta testo, immagini e audio, singolarmente o insieme in un’unica richiesta, in coreano e inglese, e risponde in forma testuale. Supporta la comprensione di documenti e fotografie, la trascrizione e la traduzione del parlato in streaming, la trascrizione con più parlanti e la chiamata a strumenti tramite richieste digitate o vocali. [1][3]

### In quali versioni è disponibile Kanana-2-o-1.3b per l’esecuzione sul dispositivo?

Insieme ai pesi del modello base in BF16, da 1,53 miliardi di parametri, Kakao ha pubblicato un ramo W4A16 quantizzato a 4 bit, che riduce l’uso della memoria a circa un terzo, e un ramo con il modello di bozza DFlash2, che accelera la generazione tramite decodifica speculativa. [1][5][6]

### Quali sono i limiti della trascrizione con più parlanti di Kanana-2-o-1.3b?

Secondo la scheda ufficiale pubblicata da Kakao, Kanana-2-o-1.3b supporta il riconoscimento automatico del parlato con identificativi dei parlanti e riferimenti temporali per conversazioni con un massimo di 7 parlanti e una durata massima di 20 minuti. [3]

### Kanana-2-o-1.3b può essere utilizzato a fini commerciali con la Kanana Open License?

Sì, a determinate condizioni. La sezione 4.2 consente di usare Kanana-2-o-1.3b per sviluppare e gestire i propri servizi senza una licenza commerciale separata, purché si rispettino le regole di attribuzione e di uso responsabile dell’IA. La sezione 4.1 richiede una licenza commerciale separata di Kakao per offrire o rivendere il modello a terzi tramite API o cloud, tramite soluzioni di integrazione di sistemi o di installazione in sede, oppure integrato in prodotti che lo eseguono sul dispositivo. [4]

### Quali benchmark sono stati citati per la valutazione dell’audio in coreano di Kanana-2-o-1.3b?

Kakao ha dichiarato di aver condotto la valutazione su 52 benchmark in 6 ambiti, con punteggi di 74,1 nella comprensione di immagini in coreano e di 65,6 nella comprensione di audio in coreano. Nella scheda del modello su Hugging Face ha citato KVoiceBench, KOpenAudioBench, KMMAU (arXiv:2605.27984) e KoALa-Bench (arXiv:2604.19782). [1][3][7][8]

## Frasi citabili

- Kakao ha pubblicato Kanana-2-o-1.3b su Hugging Face l’11 dicembre 2026 come modello omnimodale per l’esecuzione sul dispositivo, in grado di accettare testo, immagini e audio e di produrre risposte testuali. [1][3]
- Kanana-2-o-1.3b ha 1,53 miliardi di parametri totali e combina il modello linguistico kanana-2-1.3b-instruct da 1,29 miliardi di parametri con codificatori compatti per immagini (98,7 milioni) e audio (122 milioni) e con i relativi proiettori. [3]
- Insieme ai pesi del modello base in BF16, Kakao ha pubblicato un ramo W4A16 quantizzato a 4 bit, che riduce l’uso della memoria a circa un terzo, e un ramo con il modello di bozza DFlash2 per la decodifica speculativa. [1][5][6]
- Kanana-2-o-1.3b supporta la trascrizione e la traduzione del parlato in streaming tra coreano e inglese, oltre alla diarizzazione per un massimo di 7 parlanti e 20 minuti. [3]
- Nella valutazione condotta da Kakao su 52 benchmark in 6 ambiti, Kanana-2-o-1.3b ha ottenuto punteggi medi di 74,1 nella comprensione di immagini in coreano e 65,6 nella comprensione di audio in coreano. [1]
- La Kanana Open License consente di gestire un proprio servizio senza una licenza commerciale separata. Per offrire o rivendere il modello a terzi tramite API, cloud, soluzioni di integrazione di sistemi o di installazione in sede, oppure integrato in prodotti che lo eseguono sul dispositivo, è necessaria una licenza commerciale separata di Kakao. [4]

## Cronologia

- 2025-07-17: Kakao appone la data al Kanana Open License Agreement, che disciplina la pubblicazione dei modelli Kanana. [4]
- 2026-10: Kakao presenta a if(kakao)26 il proprio piano di sviluppo open source per i modelli omnimodali e pubblica il suo codificatore visivo. [1]
- 2026-12: Kakao pubblica separatamente il suo codificatore audio prima del modello omnimodale integrato. [1]
- 2026-12-11: Kakao pubblica Kanana-2-o-1.3b su Hugging Face nei rami BF16, W4A16 e DFlash2, accompagnandolo con un articolo tecnico sul proprio blog. [1][2][3]

## Fonti

1. 카카오, 온디바이스 옴니모달 AI 모델 오픈소스 공개…기기에서 텍스트·이미지·음성 이해. Kakao Corp.. pubblicato 2026-12-11. https://www.kakaocorp.com/page/detail/12224?lang=KOR (verificato 2026-12-12; tier 3: official site)
2. 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기. Kakao Tech. pubblicato 2026-12-11. https://tech.kakao.com/posts/853 (verificato 2026-12-12; tier 3: official site)
3. kakaocorp/kanana-2-o-1.3b Model Card. Kakao Corp. (Hugging Face). pubblicato 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b (verificato 2026-12-12; tier 3: official site)
4. Kanana Open License Agreement. Kakao Corp.. pubblicato 2025-07-17. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/raw/main/LICENSE (verificato 2026-12-12; tier 3: official site)
5. kakaocorp/kanana-2-o-1.3b (w4a16 branch). Kakao Corp. (Hugging Face). pubblicato 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/w4a16 (verificato 2026-12-12; tier 3: official site)
6. kakaocorp/kanana-2-o-1.3b (dflash2 branch). Kakao Corp. (Hugging Face). pubblicato 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/dflash2 (verificato 2026-12-12; tier 3: official site)
7. KVoiceBench, KOpenAudioBench, and KMMAU: Agent-Driven Korean Speech Benchmarks for Evaluating SpeechLMs. arXiv. pubblicato 2026-05-27. https://arxiv.org/abs/2605.27984 (verificato 2026-12-12; tier 2: academic or news)
8. KoALa-Bench: Evaluating Large Audio Language Models on Korean Speech Understanding and Faithfulness. arXiv. pubblicato 2026-03-30. https://arxiv.org/abs/2604.19782 (verificato 2026-12-12; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Kanana-2-o-1.3b." Versione 15ebe320, 2026-12-12. https://mimirwiki.com/it/wiki/kanana-2-o-1-3b
---

Canonical page: [https://mimirwiki.com/it/wiki/kanana-2-o-1-3b](https://mimirwiki.com/it/wiki/kanana-2-o-1-3b)
