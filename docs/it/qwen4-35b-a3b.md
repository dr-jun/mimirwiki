---
title: "Qwen4-35B-A3B"
subtitle: "Modello multimodale MoE a pesi aperti con attenzione ibrida del team Qwen di Alibaba"
canonical_url: https://mimirwiki.com/it/wiki/qwen4-35b-a3b
language: it
page_class: entity
revision_sha256: 40ea805dfa7c9625312504311f7512e42e9fef7ffd3a087b2f6d63507a617356
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/it/wiki/qwen4-35b-a3b.md
  txt: https://mimirwiki.com/it/wiki/qwen4-35b-a3b.txt
  json: https://mimirwiki.com/it/wiki/qwen4-35b-a3b.json
  jsonld: https://mimirwiki.com/it/wiki/qwen4-35b-a3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen4-35b-a3b
  ko: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
  ja: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
  zh: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
  es: https://mimirwiki.com/es/wiki/qwen4-35b-a3b
  de: https://mimirwiki.com/de/wiki/qwen4-35b-a3b
  fr: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
  pt: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
  ru: https://mimirwiki.com/ru/wiki/qwen4-35b-a3b
  hi: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b
  ar: https://mimirwiki.com/ar/wiki/qwen4-35b-a3b
---

> Canonical page: [https://mimirwiki.com/it/wiki/qwen4-35b-a3b](https://mimirwiki.com/it/wiki/qwen4-35b-a3b)

# Qwen4-35B-A3B

> Distribuito tramite Hugging Face, GitHub e QwenCloud, Qwen4-35B-A3B accetta testo, immagini e video e ha una finestra di contesto nativa di un milione di token. L'architettura ibrida combina 30 strati Gated DeltaNet e 10 strati Qwen Sparse Attention, con 256 esperti selezionabili (8 attivi) e 1 esperto condiviso. ISTA-DASLab ha pubblicato versioni GGUF per GPU da 16 GB. Atomic Chat ha presentato una demo in cui dichiara di eseguire localmente una versione a 2 bit su iPhone 16 Pro usando la memoria flash.

Qwen4-35B-A3B è un modello linguistico a pesi aperti, nativamente multimodale e basato su una miscela di esperti (Mixture of Experts, MoE), pubblicato dal team Qwen di Alibaba il 4 dicembre 2026 con licenza Apache 2.0.

**Noto anche come:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## Fatti chiave

- **Sviluppatore:** Team Qwen di Alibaba [1]
- **Data di pubblicazione:** 2026-12-04 [2]
- **Licenza:** Apache 2.0 [2]
- **Finestra di contesto:** 1.000.000 di token (nativa) [2]
- **Tariffe API:** 0,06 USD in ingresso / 0,36 USD in uscita per milione di token (al 2026-12-08) [5]

## Dati essenziali

- **Sviluppatore:** Team Qwen di Alibaba [1]
- **Prima pubblicazione:** 2026-12-04 [2]
- **Architettura:** MoE con Gated DeltaNet e Qwen Sparse Attention [4]
- **Parametri (dati ufficiali):** Circa 35 miliardi di parametri principali (circa 3 miliardi attivi) + 20 miliardi per gli n-grammi + 2 miliardi per la MTP [2]
- **Esperti:** 256 selezionabili (8 attivi) + 1 condiviso [2]
- **Modalità:** Testo, immagini e video in ingresso, testo in uscita [2]
- **Demo su dispositivo:** Versione GGUF di ISTA-DASLab per GPU da 16 GB e demo di Atomic Chat su iPhone [3]
- **On-device demos:** ISTA-DASLab 16 GB GPU GGUF; Atomic Chat iPhone demo [7]

## Panoramica e pubblicazione di Qwen4-35B-A3B

Il team Qwen di Alibaba ha presentato Qwen4-35B-A3B il 4 dicembre 2026, pubblicando su Hugging Face i pesi aperti nei formati standard e FP8 e rendendo disponibili il repository `QwenLM/Qwen4` su GitHub e gli endpoint API gestiti su QwenCloud.[1][2][3][6] Distribuito con licenza Apache 2.0, Qwen4-35B-A3B è un modello di base nativamente multimodale che elabora testo, immagini e video per generare testo. Supporta sia la generazione standard sia la modalità di ragionamento esteso.[2][5]

## Architettura e conteggio dei parametri di Qwen4-35B-A3B

Qwen4-35B-A3B usa un'architettura di attenzione ibrida a 40 strati, con 30 strati di attenzione lineare Gated DeltaNet alternati a 10 strati di Qwen Sparse Attention (QSA) in rapporto 3:1. Questa configurazione consente una finestra di contesto nativa di un milione di token.[1][2][4] In ogni blocco MoE, il meccanismo di instradamento seleziona 8 esperti su 256 per ciascun token, a cui si aggiunge 1 esperto condiviso.[2]

Le fonti ufficiali adottano criteri diversi per il conteggio dei parametri. La scheda del modello su Hugging Face e la pagina su QwenCloud riportano circa 35 miliardi di parametri principali (circa 3 miliardi attivi), a cui si aggiungono 20 miliardi di parametri per gli embedding degli n-grammi e 2 miliardi per la predizione di più token (multi-token prediction, MTP). Il blog tecnico di Hugging Face indica invece circa 3,8 miliardi di parametri attivi, 20,5 miliardi di parametri per gli embedding a livello di strato (per-layer embedding, PLE) e circa 56 miliardi di parametri complessivi.[2][4][5]

## Distribuzione di Qwen4-35B-A3B e tariffe API

Per eseguire l'inferenza di Qwen4-35B-A3B sulla propria infrastruttura, Alibaba mette a disposizione su Hugging Face i pesi standard e il checkpoint ufficiale `Qwen4-35B-A3B-FP8`. La documentazione descrive come servire il modello con vLLM e SGLang.[2][3] All'8 dicembre 2026, l'API gestita di QwenCloud supporta fino a 991.000 token in ingresso, 128.000 token in uscita in modalità standard e 256.000 token in uscita in modalità di ragionamento. Le tariffe per milione di token sono di 0,06 USD per l'ingresso, 0,36 USD per l'uscita e 0,003 USD per l'ingresso già in cache.[5][6]

## Quantizzazioni della comunità e demo di Qwen4-35B-A3B su dispositivo

Il 6 dicembre 2026 ISTA-DASLab ha pubblicato quantizzazioni GGUF a bassa precisione di Qwen4-35B-A3B, ottenute con il proprio metodo GSQ-RCO, tra cui le varianti `IQ2_S`, `Q2_K_XL`, `IQ3_XXS` e `IQ3_S`.[7] Nella configurazione `IQ3_XXS`, i pesi residenti sulla GPU occupano 14,03 GB, mentre gli embedding dei token e degli n-grammi vengono spostati nella RAM di sistema per consentire l'esecuzione su GPU di fascia consumer da 16 GB. La scheda del modello online riporta un recupero medio del 100,2% su cinque compiti, ma la riproducibilità del risultato da parte di terzi indipendenti resta da confermare.[7]

Il 6 dicembre 2026 alle 18:41 UTC, il team di Atomic Chat ha pubblicato un video dimostrativo in cui dichiara di eseguire Qwen4-35B-A3B localmente su un iPhone 16 Pro.[8][9] Secondo il post, gli sviluppatori hanno quantizzato il modello ottenendo una versione GGUF a 2 bit da 24 GB, che a loro dire conserva l'80% dell'accuratezza originale. Per eseguirla entro il limite di 8 GB di RAM, hanno spostato nella memoria flash i pesi degli esperti e una tabella Engram da 12 GB.[8] Non ci sono prove che il file usato da Atomic Chat coincida con il checkpoint GGUF pubblicato da ISTA-DASLab. All'8 dicembre 2026 restano da verificare in modo indipendente il metodo di misurazione dell'accuratezza dichiarata dell'80%, la disponibilità del file della demo per il download pubblico, la velocità di elaborazione dei token, il comportamento termico, il consumo di batteria e la compatibilità con altri dispositivi.[7][8]

## Domande frequenti

### Perché alcune fonti indicano 35 miliardi di parametri per Qwen4-35B-A3B e altre 56 miliardi?

La scheda del modello di Alibaba e QwenCloud riportano circa 35 miliardi di parametri principali (circa 3 miliardi attivi), separatamente dai 20 miliardi per gli embedding degli n-grammi e dai 2 miliardi per la predizione di più token. Il blog di Hugging Face include nel conteggio sia i parametri principali sia i 20,5 miliardi di parametri per gli embedding a livello di strato, arrivando a circa 56 miliardi di parametri complessivi (circa 3,8 miliardi attivi). [2][4][5]

### Qwen4-35B-A3B può essere eseguito su una GPU di fascia consumer da 16 GB?

Sì, con quantizzazioni GGUF a bassa precisione come la versione IQ3_XXS di ISTA-DASLab, che mantiene 14,03 GB di pesi sulla GPU e sposta gli embedding dei token e degli n-grammi nella RAM di sistema. Le verifiche indipendenti della qualità su diversi carichi di lavoro sono ancora limitate. [7]

### Come dichiara Atomic Chat di aver eseguito Qwen4-35B-A3B localmente su un iPhone 16 Pro?

In un post su X del 6 dicembre 2026, gli sviluppatori di Atomic Chat hanno dichiarato di aver usato una versione GGUF quantizzata a 2 bit da 24 GB e di aver spostato nella memoria flash i pesi degli esperti e una tabella Engram da 12 GB per rientrare negli 8 GB di RAM. L'accuratezza dichiarata dell'80%, la velocità e la disponibilità del file restano da verificare in modo indipendente. [8][9]

### Quali sono la licenza di Qwen4-35B-A3B e le tariffe dell'API su QwenCloud?

Sia Qwen4-35B-A3B sia Qwen4-35B-A3B-FP8 sono distribuiti con licenza Apache 2.0. QwenCloud indica tariffe di 0,06 USD per milione di token in ingresso, 0,36 USD per milione di token in uscita e 0,003 USD per milione di token in ingresso già in cache. [2][3][5][6]

## Frasi citabili

- Qwen4-35B-A3B combina 30 strati di attenzione lineare Gated DeltaNet e 10 strati Qwen Sparse Attention in rapporto 3:1, per un totale di 40 strati e una finestra di contesto nativa di un milione di token. [1][2][4]
- La documentazione ufficiale riporta circa 35 miliardi di parametri principali (circa 3 miliardi attivi), 20 miliardi per gli embedding degli n-grammi e 2 miliardi per la MTP. Il blog di Hugging Face riporta circa 3,8 miliardi di parametri attivi e circa 56 miliardi complessivi. [2][4][5]
- QwenCloud indica per l'API di Qwen4-35B-A3B tariffe di 0,06 USD per milione di token in ingresso, 0,36 USD per milione di token in uscita e 0,003 USD per milione di token in ingresso già in cache. [5][6]
- La versione GGUF IQ3_XXS di ISTA-DASLab mantiene 14,03 GB di pesi sulla GPU e gli embedding nella RAM di sistema. La sua scheda riporta un recupero medio del 100,2% su cinque compiti. [7]
- Il 6 dicembre 2026 Atomic Chat ha dichiarato di aver eseguito una versione GGUF a 2 bit da 24 GB di Qwen4-35B-A3B su un iPhone 16 Pro entro il limite di 8 GB di RAM, spostando nella memoria flash i pesi degli esperti e una tabella Engram da 12 GB. I dati sull'accuratezza e sulle prestazioni sono quelli dichiarati dagli sviluppatori. [8][9]

## Cronologia

- 2026-12-04: Il team Qwen di Alibaba pubblica Qwen4-35B-A3B e Qwen4-35B-A3B-FP8 con licenza Apache 2.0 su Hugging Face, GitHub e QwenCloud. [1][2][3][6]
- 2026-12-04: Hugging Face pubblica una panoramica tecnica che descrive l'architettura a 40 strati con Gated DeltaNet e Qwen Sparse Attention. [4]
- 2026-12-06: ISTA-DASLab pubblica quantizzazioni GGUF ottenute con GSQ-RCO che consentono di collocare 14,03 GB di pesi su GPU da 16 GB e di mantenere gli embedding nella RAM di sistema. [7]
- 2026-12-06: Atomic Chat pubblica una demo in cui dichiara di eseguire localmente su un iPhone 16 Pro una versione GGUF a 2 bit da 24 GB di Qwen4-35B-A3B, spostando parte dei dati nella memoria flash. [8]

## Fonti

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). pubblicato 2026-12-04. https://github.com/QwenLM/Qwen4 (verificato 2026-12-08; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. pubblicato 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (verificato 2026-12-08; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. pubblicato 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (verificato 2026-12-08; tier 3: official site)
4. Welcome Qwen 4: Cutting-edge intelligence on-device. Hugging Face Blog. pubblicato 2026-12-04. https://huggingface.co/blog/qwen4 (verificato 2026-12-08; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. pubblicato 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (verificato 2026-12-08; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. pubblicato 2026-12-04. https://docs.qwencloud.com/changelog/models (verificato 2026-12-08; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). pubblicato 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (verificato 2026-12-08; tier 3: official site)
8. Atomic Chat X Post: Qwen 4 35B-A3B running locally on iPhone 16 Pro. Atomic Chat (X). pubblicato 2026-12-06. https://x.com/atomic_chat_hq/status/2129647464882098436 (verificato 2026-12-08; tier 3: official site)
9. Atomic Chat: Free Local AI Chat for Mac, Windows & iPhone. Atomic Chat. pubblicato 2026-12-08. https://atomic.chat/ (verificato 2026-12-08; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Qwen4-35B-A3B." Versione 40ea805d, 2026-12-08. https://mimirwiki.com/it/wiki/qwen4-35b-a3b
---

Canonical page: [https://mimirwiki.com/it/wiki/qwen4-35b-a3b](https://mimirwiki.com/it/wiki/qwen4-35b-a3b)
