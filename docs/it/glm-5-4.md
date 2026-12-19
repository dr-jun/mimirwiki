---
title: "GLM-5.4"
subtitle: "Modello di programmazione multimodale di Z.ai da 750B di parametri con architettura Loop Transformer, ora disponibile su Amazon Bedrock"
canonical_url: https://mimirwiki.com/it/wiki/glm-5-4
language: it
page_class: entity
revision_sha256: 8610e13992eb1d8e2f9b95307a7b96cfe9cf78c79c2fee46e9a87e3bb82de595
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/glm-5-4.md
  txt: https://mimirwiki.com/it/wiki/glm-5-4.txt
  json: https://mimirwiki.com/it/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/it/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/it/wiki/glm-5-4](https://mimirwiki.com/it/wiki/glm-5-4)

# GLM-5.4

> Dopo i rilasci di inizio dicembre su ZCode, AutoClaw e Vercel AI Gateway, AWS ha reso GLM 5.4 generalmente disponibile per i clienti enterprise idonei su Amazon Bedrock il 4 dicembre 2026, e ha pubblicato un articolo tecnico dettagliato sull'implementazione il 18 dicembre 2026. Su Bedrock, GLM 5.4 funziona esclusivamente tramite profili di inferenza cross-Region: Global (`global.zai.glm-5.4`, 1,40 $/4,40 $ per milione di token di input/output) e geografico US (`us.zai.glm-5.4`, 1,54 $/4,84 $). La latenza reale per Regione e i confronti di costo con il self-hosting non sono ancora confermati.

GLM-5.4 è un modello di punta multimodale per la programmazione e il ragionamento multi-step sviluppato da Z.ai su architettura Loop Transformer. Riutilizza 28 livelli del modello base GLM-5 per due iterazioni, su una scala di 750 miliardi di parametri, e supporta una finestra di contesto da 1 milione di token e fino a 128K token in output.

**Noto anche come:** GLM 5.4, zai.glm-5.4, Z.ai GLM-5.4

## Fatti chiave

- **Sviluppatore e architettura:** Z.ai; Loop Transformer (28 livelli GLM-5 x 2, scala 750B) [3]
- **Contesto e output:** Input da 1M di token, output massimo di 128K; input di testo, immagini e video [3]
- **Data di GA su Bedrock:** 4 dicembre 2026 (guida AWS pubblicata il 18 dicembre 2026) [1]
- **Profili di inferenza su Bedrock:** Solo Global (global.zai.glm-5.4) e US (us.zai.glm-5.4) [3]
- **Prezzi standard su Bedrock:** Global 1,40 $/4,40 $; US 1,54 $/4,84 $ per milione di token [3]

## Dati essenziali

- **Sviluppatore:** Z.ai [1]
- **Architettura:** Loop Transformer (scala 750B parametri) [1]
- **Contesto / output massimo:** 1M token / 128K token [3]
- **Modalità di input:** Testo, immagini, video (output: testo) [3]
- **Sforzo di ragionamento:** low, high, max (predefinito: max) [3]
- **Lancio su Bedrock:** 4 dicembre 2026 (clienti idonei) [3]
- **Endpoint su Bedrock:** bedrock-runtime (solo inferenza cross-Region) [3]
- **Aggiornamento della guida su Bedrock:** 18 dicembre 2026 [2]

## Architettura Loop Transformer e modalità

GLM-5.4 è il primo modello di Z.ai costruito su architettura Loop Transformer. Riutilizza 28 livelli del modello base GLM-5 con due iterazioni per passaggio in avanti, su una scala di 750 miliardi di parametri, senza aggiungere parametri.[1][3] Z.ai dichiara prestazioni paragonabili a modelli da 2 a 3 trilioni di parametri, con una finestra di contesto da 1 milione di token, fino a 128K token in output e uno sforzo di ragionamento configurabile (`low`, `high` o `max`, con `max` come predefinito).[1][3]

Su Amazon Bedrock, GLM 5.4 accetta input di testo, immagini e video e produce output di testo, supportando le API Responses, Chat Completions, Converse e Invoke su `bedrock-runtime`.[3] La documentazione AWS indica che, finché non verrà pubblicata una licenza specifica per GLM 5.4 su Hugging Face, si applica la licenza di GLM 5.3.[3]

## Disponibilità su Amazon Bedrock: GA del 4 dicembre e guida del 18 dicembre

Due date di pubblicazione distinte di AWS, entrambe di dicembre 2026, segnano il rollout di GLM 5.4 su Amazon Bedrock: AWS ha annunciato la disponibilità generale per i clienti enterprise idonei il **4 dicembre 2026**, e ha pubblicato la sua guida pratica per console, API Python e OpenCode il **18 dicembre 2026**.[1][2][3]

Da notare che Bedrock **non** supporta l'inferenza on-demand all'interno della stessa Regione per GLM 5.4. I chiamanti devono usare uno dei due profili di inferenza cross-Region (CRIS):[2][3]

| Profilo di inferenza | ID modello | Ambito di instradamento | Input / Output (per milione di token) | Lettura / scrittura cache (30 min) |
| --- | --- | --- | --- | --- |
| CRIS Global | `global.zai.glm-5.4` | Regioni AWS commerciali supportate in tutto il mondo | 1,40 $ / 4,40 $ | 0,26 $ / 1,75 $ [2][3] |
| CRIS geografico US | `us.zai.glm-5.4` | Limitato alle Regioni AWS statunitensi supportate | 1,54 $ / 4,84 $ | 0,286 $ / 1,925 $ [2][3] |

Tra le funzionalità di Bedrock supportate su `bedrock-runtime` figurano lo streaming delle risposte, il caching dei prompt implicito ed esplicito (API Responses e Chat Completions), Guardrails, la valutazione dei modelli, la gestione dei prompt, Flows e Agents.[3] L'accesso è riservato ai clienti idonei; AWS invita i team interessati a contattare il proprio account team.[3]

## Disponibilità tra Z.ai, Vercel e strumenti di programmazione

Prima del lancio su Bedrock, GLM-5.4 è stato reso disponibile su Vercel AI Gateway il 1° dicembre 2026 e lanciato in AutoClaw il 3 dicembre 2026. In quest'ultimo caso Z.ai ha evidenziato l'input visivo nativo, utile per leggere screenshot o report, e il caricamento della documentazione completa di un progetto nella finestra di contesto da 1 milione di token.[6][8] Z.ai offre inoltre una documentazione dedicata alla programmazione agentica con GLM-5.4 tramite ZCode.[7] AWS mette in evidenza scenari di programmazione più ampi, tra cui la creazione di giochi, la realizzazione di video e la progettazione di modelli 3D e meccanici.[1]

## Elementi non confermati

Gli annunci AWS e la scheda del modello esaminati non pubblicano misure di latenza reale per Regione, criteri completi di idoneità dei clienti né un confronto del costo totale con un'implementazione self-hosted.[2][3] Inoltre, la scheda del modello AWS segnala che, al dicembre 2026, non era ancora stato pubblicato un file di licenza autonomo per GLM 5.4 su Hugging Face.[3]

## Domande frequenti

### Quando GLM 5.4 è stato lanciato su Amazon Bedrock rispetto alla guida sul blog AWS?

La disponibilità generale su Amazon Bedrock è avvenuta il 4 dicembre 2026 (registrata sia in AWS What's New sia nella scheda del modello su Bedrock), mentre la guida all'implementazione sull'AWS Machine Learning Blog è stata pubblicata il 18 dicembre 2026. [1][2][3]

### In cosa differiscono i profili di inferenza Global e US su Bedrock?

Global (`global.zai.glm-5.4`) instrada le richieste verso le Regioni AWS commerciali supportate in tutto il mondo, a 1,40 $/4,40 $ per milione di token di input/output. US (`us.zai.glm-5.4`) mantiene l'inferenza all'interno delle Regioni AWS statunitensi supportate, a 1,54 $/4,84 $ per milione di token. L'inferenza on-demand all'interno della stessa Regione non è supportata. [2][3]

### Quali sono la scala del modello e la finestra di contesto di GLM 5.4?

AWS descrive GLM 5.4 come un Loop Transformer che esegue 28 livelli GLM-5 su due iterazioni, su una scala di 750 miliardi di parametri, con una finestra di contesto da 1 milione di token e fino a 128K token in output. [1][3]

### Quale licenza si applica attualmente su Amazon Bedrock?

La scheda del modello su Bedrock segnala che, finché la licenza di GLM 5.4 non sarà pubblicata su Hugging Face, si applica la licenza di GLM 5.3. [3]

## Frasi citabili

- GLM-5.4 è il primo modello Loop Transformer di Z.ai: riutilizza 28 livelli del modello base GLM-5 per due iterazioni, su una scala di 750 miliardi di parametri, con una finestra di contesto da 1 milione di token e 128K token di output massimi. [1][3]
- Amazon Bedrock ha reso GLM 5.4 generalmente disponibile per i clienti idonei il 4 dicembre 2026, e AWS ha pubblicato una guida all'implementazione per console, Python e OpenCode il 18 dicembre 2026. [1][2][3]
- Bedrock supporta GLM 5.4 esclusivamente tramite profili di inferenza cross-Region: global.zai.glm-5.4 (Regioni commerciali di tutto il mondo) e us.zai.glm-5.4 (solo Regioni statunitensi). [2][3]
- Il prezzo standard su Bedrock è di 1,40 $ in input / 4,40 $ in output per milione di token con CRIS Global, e di 1,54 $ / 4,84 $ con CRIS US. [3]
- La scheda del modello su Bedrock segnala che si applica la licenza di GLM 5.3 finché la licenza di GLM 5.4 non sarà pubblicata su Hugging Face. [3]
- Nei primi giorni di dicembre 2026, GLM-5.4 è stato lanciato su Vercel AI Gateway (1° dicembre) e in AutoClaw (3 dicembre). [6][8]

## Cronologia

- 2026-12-01: Vercel ha annunciato la disponibilità di GLM 5.4 su Vercel AI Gateway. [8]
- 2026-12-03: Il team AutoClaw di Z.ai ha annunciato GLM-5.4 disponibile in AutoClaw con input visivo nativo e contesto da 1M. [6]
- 2026-12-04: GLM 5.4 è diventato generalmente disponibile su Amazon Bedrock per i clienti enterprise idonei. [1][3]
- 2026-12-06: 9to5Amazon ha riassunto i prezzi di Bedrock ($1,40/$4,40 Global), il supporto alle Regioni e gli ID dei modelli. [5]
- 2026-12-18: L'AWS Machine Learning Blog ha pubblicato la guida all'implementazione che distingue i profili di inferenza cross-Region Global e US. [2]

## Fonti

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). pubblicato 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (verificato 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. pubblicato 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (verificato 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. pubblicato 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (verificato 2026-12-19; tier 3: official site)
4. Z.AI - Amazon Bedrock User Guide. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html (verificato 2026-12-19; tier 3: official site)
5. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. pubblicato 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (verificato 2026-12-19; tier 2: academic or news)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). pubblicato 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (verificato 2026-12-19; tier 3: official site)
7. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (verificato 2026-12-19; tier 3: official site)
8. GLM 5.4 now available on AI Gateway. Vercel. pubblicato 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (verificato 2026-12-19; tier 3: official site)

## Cita questa pagina

Mimirwiki. "GLM-5.4." Versione 8610e139, 2026-12-19. https://mimirwiki.com/it/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/it/wiki/glm-5-4](https://mimirwiki.com/it/wiki/glm-5-4)
