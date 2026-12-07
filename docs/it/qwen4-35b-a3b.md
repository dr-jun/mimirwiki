---
title: "Qwen4-35B-A3B"
subtitle: "Modello multimodale a pesi aperti del team Qwen di Alibaba, con architettura MoE e attenzione ibrida"
canonical_url: https://mimirwiki.com/it/wiki/qwen4-35b-a3b
language: it
page_class: entity
revision_sha256: 0d75d390395dd5add7aeb9bcba137b9e770e15651dcbdd76592dc8fc383059bf
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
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

# Qwen4-35B-A3B

> Distribuito tramite Hugging Face, ModelScope, GitHub e QwenCloud, Qwen4-35B-A3B accetta testo, immagini e video e genera testo con una finestra di contesto nativa di un milione di token. L'architettura ibrida comprende 30 strati di attenzione lineare Gated DeltaNet, 10 strati di Qwen Sparse Attention, 256 esperti selezionabili (8 attivi per token) e 1 esperto condiviso. La documentazione ufficiale indica circa 35 miliardi di parametri principali (circa 3 miliardi attivi), 20 miliardi per gli embedding di n-grammi e 2 miliardi per la predizione di più token (MTP). Il blog tecnico di Hugging Face riporta circa 3,8 miliardi di parametri attivi e circa 56 miliardi complessivi, includendo gli embedding per strato.

Qwen4-35B-A3B è un modello linguistico a pesi aperti, nativamente multimodale, basato su un'architettura a miscela di esperti (Mixture-of-Experts, MoE). È stato pubblicato dal team Qwen di Alibaba il 4 dicembre 2026 con licenza Apache 2.0.

**Noto anche come:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## Fatti chiave

- **Sviluppatore:** Team Qwen di Alibaba [1]
- **Data di pubblicazione:** 4 dicembre 2026 [2]
- **Licenza:** Apache 2.0 [2]
- **Finestra di contesto:** 1.000.000 di token (nativa) [2]
- **Architettura:** MoE ibrida a 40 strati (rapporto 3:1 tra attenzione lineare e sparsa) [4]
- **Tariffe API:** 0,06 USD in ingresso e 0,36 USD in uscita per milione di token [5]

## Dati essenziali

- **Sviluppatore:** Team Qwen di Alibaba [1]
- **Prima pubblicazione:** 4 dicembre 2026 [2]
- **Architettura:** MoE con Gated DeltaNet e Qwen Sparse Attention [4]
- **Parametri (dati ufficiali):** Circa 35 miliardi di parametri principali (circa 3 miliardi attivi), 20 miliardi per gli embedding di n-grammi e 2 miliardi per la MTP [2]
- **Esperti:** 256 esperti selezionabili (8 attivi) e 1 esperto condiviso [2]
- **Modalità:** Testo, immagini e video in ingresso, testo in uscita [2]
- **Licenza:** Apache 2.0 [3]

## Panoramica e pubblicazione

Il team Qwen di Alibaba ha presentato Qwen4-35B-A3B il 4 dicembre 2026, pubblicando su Hugging Face i pesi aperti in formato standard e FP8 e rendendo disponibili il repository `QwenLM/Qwen4` su GitHub e gli endpoint dell'API gestita su QwenCloud.[1][2][3][6] Distribuito con licenza Apache 2.0, è un modello di base nativamente multimodale che elabora testo, immagini e video per generare testo, sia in modalità di risposta standard sia in modalità di ragionamento esteso.[2][5]

## Architettura e conteggio dei parametri

Qwen4-35B-A3B adotta un'architettura di attenzione ibrida a 40 strati, con 30 strati di attenzione lineare Gated DeltaNet intercalati con 10 strati di attenzione sparsa Qwen Sparse Attention (QSA), in rapporto 3:1. Questa configurazione consente una finestra di contesto nativa di un milione di token.[1][2][4] In ogni blocco MoE, ciascun token viene instradato a 8 dei 256 esperti selezionabili ed elaborato anche da 1 esperto condiviso.[2]

Le fonti ufficiali adottano criteri di conteggio leggermente diversi. La scheda del modello su Hugging Face e la pagina di QwenCloud indicano circa 35 miliardi di parametri principali (circa 3 miliardi attivi), a cui si aggiungono 20 miliardi di parametri per gli embedding di n-grammi e 2 miliardi per la predizione di più token (Multi-Token Prediction, MTP). L'articolo tecnico di accompagnamento su Hugging Face indica circa 3,8 miliardi di parametri attivi, 20,5 miliardi di parametri per gli embedding per strato (Per-Layer Embeddings, PLE) e circa 56 miliardi di parametri complessivi.[2][4][5]

## Distribuzione e tariffe API

Per l'inferenza su infrastruttura propria, Alibaba mette a disposizione su Hugging Face sia i pesi standard sia un checkpoint ufficiale `Qwen4-35B-A3B-FP8`. Il supporto per l'esecuzione del modello è documentato per framework come vLLM e SGLang.[2][3] Tramite l'API gestita di QwenCloud, il modello supporta un massimo di 991.000 token in ingresso, 128.000 token in uscita in modalità standard e 256.000 token in uscita in modalità di ragionamento. Le tariffe per milione di token sono di 0,06 USD in ingresso, 0,36 USD in uscita e 0,003 USD per i token in ingresso già in cache.[5][6]

## Quantizzazioni della comunità e questioni aperte

Il 6 dicembre 2026, ISTA-DASLab ha pubblicato versioni di Qwen4-35B-A3B quantizzate a bassa precisione in formato GGUF con il proprio metodo GSQ-RCO, tra cui le varianti `IQ2_S`, `Q2_K_XL`, `IQ3_XXS` e `IQ3_S`.[7] Nella configurazione `IQ3_XXS`, i pesi occupano 14,03 GB di memoria sulla GPU, mentre gli embedding dei token e degli n-grammi vengono trasferiti nella RAM di sistema. Ciò consente l'esecuzione su GPU di fascia consumer con 16 GB di memoria.[7]

Fonti giornalistiche coreane specializzate in IA hanno citato per `IQ3_XXS` un recupero medio delle prestazioni del 99,6% su cinque compiti. La scheda del modello attualmente pubblicata da ISTA-DASLab riporta invece il 100,2% sui cinque compiti di benchmark.[7] Al 7 dicembre 2026, restano da confermare sia la revisione esatta del file su cui si basava il primo dato sia la riproducibilità di entrambi i risultati da parte di soggetti indipendenti.

## Domande frequenti

### Perché alcune fonti indicano 35 miliardi di parametri per Qwen4-35B-A3B e altre 56 miliardi?

La differenza dipende da come vengono conteggiate le tabelle dei parametri ausiliari. La scheda del modello di Alibaba e QwenCloud riportano circa 35 miliardi di parametri principali (circa 3 miliardi attivi) separatamente dai 20 miliardi per gli embedding di n-grammi e dai 2 miliardi per la predizione di più token. L'articolo tecnico di Hugging Face somma i parametri principali ai 20,5 miliardi di parametri degli embedding per strato, per un totale di circa 56 miliardi (circa 3,8 miliardi attivi). [2][4][5]

### Qwen4-35B-A3B può essere eseguito su una GPU di fascia consumer con 16 GB di memoria?

Sì, usando versioni GGUF quantizzate a bassa precisione come la variante IQ3_XXS di ISTA-DASLab, che mantiene 14,03 GB di pesi sulla GPU e trasferisce gli embedding dei token e degli n-grammi nella RAM di sistema. Le verifiche indipendenti delle prestazioni e della qualità su diversi carichi di lavoro sono ancora limitate. [7]

### Con quale licenza è distribuito Qwen4-35B-A3B?

Sia Qwen4-35B-A3B sia Qwen4-35B-A3B-FP8 sono distribuiti con licenza Apache 2.0. [1][2][3]

### Quali sono i limiti e le tariffe dell'API QwenCloud per Qwen4-35B-A3B?

QwenCloud indica un massimo di 991.000 token in ingresso, 128.000 token in uscita in modalità standard e 256.000 token in uscita in modalità di ragionamento. Le tariffe per milione di token sono di 0,06 USD in ingresso, 0,36 USD in uscita e 0,003 USD per i token in ingresso già in cache. [5][6]

## Frasi citabili

- Qwen4-35B-A3B combina 30 strati di attenzione lineare Gated DeltaNet e 10 strati di Qwen Sparse Attention, per un totale di 40 strati in rapporto 3:1, con una finestra di contesto nativa di un milione di token. [1][2][4]
- La documentazione ufficiale indica circa 35 miliardi di parametri principali (circa 3 miliardi attivi), più 20 miliardi per gli embedding di n-grammi e 2 miliardi per la MTP. Il blog di Hugging Face riporta circa 3,8 miliardi di parametri attivi e circa 56 miliardi complessivi. [2][4][5]
- QwenCloud indica per l'API di Qwen4-35B-A3B tariffe per milione di token di 0,06 USD in ingresso, 0,36 USD in uscita e 0,003 USD per i token in ingresso già in cache. [5][6]
- La variante GGUF IQ3_XXS di ISTA-DASLab occupa 14,03 GB di memoria sulla GPU per i pesi e colloca gli embedding nella RAM di sistema. La scheda del modello riporta un recupero medio delle prestazioni del 100,2% su cinque compiti. La riproducibilità indipendente del risultato resta da confermare. [7]

## Cronologia

- 2026-12-04: Il team Qwen di Alibaba pubblica Qwen4-35B-A3B e Qwen4-35B-A3B-FP8 con licenza Apache 2.0 su Hugging Face, GitHub e QwenCloud. [1][2][3][6]
- 2026-12-04: Hugging Face pubblica una panoramica tecnica che descrive l'architettura a 40 strati con Gated DeltaNet e Qwen Sparse Attention e gli embedding per strato. [4]
- 2026-12-06: ISTA-DASLab pubblica le versioni GGUF quantizzate con GSQ-RCO (IQ2_S, Q2_K_XL, IQ3_XXS, IQ3_S), i cui pesi possono essere caricati su GPU con 16 GB di memoria mantenendo gli embedding nella RAM di sistema. [7]

## Fonti

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). pubblicato 2026-12-04. https://github.com/QwenLM/Qwen4 (verificato 2026-12-07; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. pubblicato 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (verificato 2026-12-07; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. pubblicato 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (verificato 2026-12-07; tier 3: official site)
4. Qwen4 Technical Overview. Hugging Face Blog. pubblicato 2026-12-04. https://huggingface.co/blog/qwen4 (verificato 2026-12-07; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. pubblicato 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (verificato 2026-12-07; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. pubblicato 2026-12-04. https://docs.qwencloud.com/changelog/models (verificato 2026-12-07; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). pubblicato 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (verificato 2026-12-07; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Qwen4-35B-A3B." Versione 0d75d390, 2026-12-07. https://mimirwiki.com/it/wiki/qwen4-35b-a3b
