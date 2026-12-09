---
title: "MedGemma 2"
subtitle: "Famiglia di modelli fondazionali multimodali a pesi aperti per l'intelligenza artificiale in sanità, rilasciata da Google nel dicembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/medgemma-2
language: it
page_class: entity
revision_sha256: 9c040ebe398e49c8bd028b8a3d05034ab610ffa7024a911f428ca0c39622e9c3
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/medgemma-2.md
  txt: https://mimirwiki.com/it/wiki/medgemma-2.txt
  json: https://mimirwiki.com/it/wiki/medgemma-2.json
  jsonld: https://mimirwiki.com/it/wiki/medgemma-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/medgemma-2
  ko: https://mimirwiki.com/ko/wiki/medgemma-2
  ja: https://mimirwiki.com/ja/wiki/medgemma-2
  zh: https://mimirwiki.com/zh/wiki/medgemma-2
  es: https://mimirwiki.com/es/wiki/medgemma-2
  de: https://mimirwiki.com/de/wiki/medgemma-2
  fr: https://mimirwiki.com/fr/wiki/medgemma-2
  pt: https://mimirwiki.com/pt/wiki/medgemma-2
  ru: https://mimirwiki.com/ru/wiki/medgemma-2
  hi: https://mimirwiki.com/hi/wiki/medgemma-2
  ar: https://mimirwiki.com/ar/wiki/medgemma-2
---

> Canonical page: [https://mimirwiki.com/it/wiki/medgemma-2](https://mimirwiki.com/it/wiki/medgemma-2)

# MedGemma 2

> MedGemma 2 è una famiglia di modelli fondazionali multimodali a pesi aperti per lo sviluppo di applicazioni sanitarie, rilasciata da Google il 3 dicembre 2026. Si basa su Gemma 4 e integra la chiamata nativa a strumenti medici e funzionalità di ancoraggio agli input (grounding). Comprende una variante Mixture-of-Experts da 26 miliardi di parametri per server, di cui 4 miliardi attivi per token, e una variante leggera E4B, eseguibile offline sul dispositivo con LiteRT-LM e circa 4-5 GB di RAM. Google la presenta come una base per lo sviluppo che richiede messa a punto e validazione per ciascun compito, senza costituire uno strumento clinico autonomo.

MedGemma 2 è una famiglia di modelli fondazionali multimodali a pesi aperti, con supporto all'uso di strumenti, basata sull'architettura Gemma 4. Google l'ha rilasciata il 3 dicembre 2026 nell'ambito del programma Health AI Developer Foundations (HAI-DEF) per aiutare gli sviluppatori a creare applicazioni di intelligenza artificiale in ambito sanitario.

**Noto anche come:** MedGemma 2 E4B, MedGemma 2 26B MoE

## Fatti chiave

- **Sviluppatore:** Google (programma HAI-DEF) [5]
- **Data di rilascio:** 2026-12-03 [6]
- **Architettura di base:** Gemma 4 [5]
- **Varianti del modello:** E4B (4 miliardi di parametri) e 26B MoE (4 miliardi di parametri attivi per token) [3]
- **Ambiente di esecuzione sul dispositivo:** LiteRT-LM (circa 4-5 GB di RAM per E4B a 4 bit) [4]

## Dati essenziali

- **Sviluppatore:** Google / Google Research [2]
- **Programma:** Health AI Developer Foundations (HAI-DEF) [5]
- **Data di rilascio:** 2026-12-03 [6]
- **Architettura:** Gemma 4 (multimodalità e chiamata a strumenti) [6]
- **Variante per server:** 26B MoE (4 miliardi di parametri attivi, circa 58 GB in bfloat16) [4]
- **Variante per dispositivi edge:** E4B (circa 18 GB in bf16, circa 4-5 GB in LiteRT a 4/8 bit) [4]
- **Distribuzione nel cloud:** Vertex AI Model Garden (HTTPS e predizioni in batch) [4]
- **Condizioni d'uso:** Condizioni d'uso di HAI-DEF [3]

## Varianti e architettura di MedGemma 2

Google ha presentato MedGemma 2 il 3 dicembre 2026 nell'ambito del programma Health AI Developer Foundations (HAI-DEF). La famiglia si basa sull'architettura Gemma 4 e integra la chiamata nativa a strumenti medici e funzionalità di ancoraggio agli input (grounding).[1][5][6] È disponibile in due varianti addestrate a seguire istruzioni e progettate per ambienti di calcolo diversi:[3][4]

- **MedGemma 2 26B MoE (A4B)**: modello a miscela di esperti (Mixture-of-Experts) con 26 miliardi di parametri, di cui 4 miliardi attivati per token. È destinato all'esecuzione su server e richiede circa 58 GB di memoria per l'inferenza in formato bfloat16 a 16 bit.[3][4]
- **MedGemma 2 E4B**: modello multimodale leggero da 4 miliardi di parametri, progettato per l'esecuzione locale e per ambienti con risorse limitate. Richiede circa 18 GB in formato bfloat16 a 16 bit.[3][4]

## Distribuzione nel cloud ed esecuzione offline sul dispositivo

Google offre diverse modalità di distribuzione di MedGemma 2 in funzione dei requisiti di infrastruttura e riservatezza.[4][5] Per i carichi di lavoro nel cloud, gli sviluppatori possono sperimentare in locale con i notebook ufficiali oppure distribuire endpoint HTTPS scalabili e avviare processi di predizione in batch tramite Vertex AI Model Garden.[4]

Per l'impiego sanitario su dispositivi edge e in assenza di connessione, MedGemma 2 E4B è distribuito tramite Google AI Edge LiteRT-LM in formato `.litertlm` a precisione mista di 4/8 bit. Richiede circa 4-5 GB di RAM durante l'esecuzione su piattaforme mobili, desktop e web.[4][5] Per eseguire E4B in locale, la documentazione ufficiale raccomanda sistemi con almeno 8 GB di memoria GPU dedicata oppure 12 GB di memoria condivisa. Il supporto di LiteRT-LM per la variante 26B MoE su workstation è ancora in fase di valutazione.[5]

## Funzionalità mediche multimodali e risultati di riferimento nei benchmark

MedGemma 2 elabora testi e immagini mediche in radiologia, istopatologia e dermatologia. Supporta la classificazione di immagini 2D, il monitoraggio nel tempo della progressione delle malattie e il rilevamento di regioni anatomiche di interesse.[3][5] Nella scheda del modello pubblicata da Google il 3 dicembre 2026, MedGemma 2 26B MoE ha ottenuto un punteggio Macro F1 di 89,8 su MIMIC-CXR e di 51,2 su CheXpert CXR, un'accuratezza del 68,0% su PathMCQA, del 77,2% su US-DermMCQA e del 65,7% sul benchmark longitudinale MS-CXR-T, nonché un punteggio IoU di 54,2 nel rilevamento di riquadri di delimitazione anatomici su Chest ImaGenome. I valori corrispondenti per MedGemma 2 E4B sono 86,3, 48,8, 63,3%, 68,5%, 65,1% e 53,7.[3]

## Requisiti di validazione e limiti di impiego clinico

La scheda di MedGemma 2 e la documentazione di Google per gli sviluppatori precisano che i risultati dei benchmark sono valutazioni di riferimento condotte a fini di ricerca e non dimostrano prestazioni cliniche validate.[3][4] Prima di qualsiasi impiego in contesti reali, gli sviluppatori sono tenuti a eseguire la messa a punto (fine-tuning) e la validazione di MedGemma 2 sui propri flussi di lavoro clinici e sui set di dati previsti per l'applicazione, nel rispetto delle condizioni d'uso di HAI-DEF.[3][4]

MedGemma 2 è un modello fondazionale a pesi aperti destinato agli sviluppatori. Non fornisce consulenza medica né costituisce un dispositivo medico soggetto a regolamentazione. Al 6 dicembre 2026 restavano da confermare le validazioni cliniche indipendenti a livello di singole istituzioni, le autorizzazioni regolatorie per prodotti specifici e le prestazioni in popolazioni di pazienti eterogenee.[3]

## Domande frequenti

### Quali sono le differenze tra MedGemma 2 E4B e MedGemma 2 26B MoE?

MedGemma 2 26B MoE è un modello a miscela di esperti destinato ai server, con 26 miliardi di parametri, di cui 4 miliardi attivi per token, e richiede circa 58 GB in bf16. E4B è un modello leggero da 4 miliardi di parametri, disponibile anche in una versione LiteRT-LM da circa 4-5 GB per l'esecuzione offline su dispositivi edge. [4][5]

### I punteggi di MedGemma 2 nei benchmark misurano le prestazioni cliniche?

No. La scheda del modello di Google specifica che i punteggi pubblicati derivano da valutazioni di riferimento su set di dati di ricerca. Gli sviluppatori devono mettere a punto e validare i modelli per gli specifici casi d'uso clinici. [3][4]

### MedGemma 2 può funzionare offline senza connessione al cloud?

Sì. La variante MedGemma 2 E4B può essere eseguita offline sul dispositivo tramite LiteRT-LM su piattaforme mobili, desktop e web, utilizzando circa 4-5 GB di RAM. Il supporto di LiteRT-LM per la variante 26B MoE su workstation è in fase di valutazione. [5]

### MedGemma 2 è un dispositivo medico autorizzato o una fonte di consulenza medica?

No. MedGemma 2 è un modello fondazionale per sviluppatori disciplinato dalle condizioni d'uso del programma Health AI Developer Foundations di Google. Qualsiasi prodotto clinico che lo utilizzi richiede una validazione indipendente e le autorizzazioni regolatorie applicabili. [3]

## Frasi citabili

- Google ha rilasciato MedGemma 2 il 3 dicembre 2026 nell'ambito del programma Health AI Developer Foundations (HAI-DEF). La famiglia si basa sull'architettura Gemma 4. [5][6]
- MedGemma 2 è disponibile in due varianti: un modello a miscela di esperti da 26 miliardi di parametri, di cui 4 miliardi attivi per token, e il modello leggero E4B. [3][4]
- Tramite Google AI Edge LiteRT-LM, la versione a 4/8 bit di MedGemma 2 E4B viene eseguita offline su piattaforme mobili, desktop e web, utilizzando circa 4-5 GB di RAM. [4][5]
- Nella scheda del modello di Google, MedGemma 2 26B MoE ha ottenuto un punteggio Macro F1 di 89,8 su MIMIC-CXR e un punteggio IoU di 54,2 nel rilevamento di riquadri di delimitazione anatomici su Chest ImaGenome. [3]
- La documentazione di Google per MedGemma 2 specifica che gli sviluppatori sono tenuti a mettere a punto e validare il modello per specifici casi d'uso sanitari, nel rispetto delle condizioni d'uso di HAI-DEF. [3][4]

## Cronologia

- 2026-01-13: Google lancia MedGemma 1.5 4B, ampliando il supporto per tomografia computerizzata (TC), risonanza magnetica (RM), istopatologia e radiografie del torace eseguite in momenti diversi. [6]
- 2026-03-26: Google annuncia i vincitori della MedGemma Impact Challenge su Kaggle, a cui hanno partecipato oltre 850 squadre. [6]
- 2026-12-03: Google rilascia MedGemma 2 (E4B e 26B MoE), basato su Gemma 4, con chiamata nativa a strumenti medici e supporto all'esecuzione su dispositivi edge tramite LiteRT-LM. [1][4][6]

## Fonti

1. Introducing MedGemma 2: our most advanced open model for healthcare. Google. pubblicato 2026-12-03. https://blog.google/innovation-and-ai/technology/health/medgemma-2/ (verificato 2026-12-06; tier 3: official site)
2. Introducing MedGemma 2: Our most capable open model for health AI developers. Google Research. pubblicato 2026-12-03. https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/ (verificato 2026-12-06; tier 3: official site)
3. MedGemma 2 Model Card - Health AI Developer Foundations. Google for Developers. pubblicato 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/model-card (verificato 2026-12-06; tier 3: official site)
4. Get started with MedGemma 2 - Health AI Developer Foundations. Google for Developers. pubblicato 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/get-started (verificato 2026-12-06; tier 3: official site)
5. MedGemma 2 - Google AI Edge LiteRT-LM. Google for Developers. pubblicato 2026-12-03. https://developers.google.com/edge/litert-lm/models/medgemma-2 (verificato 2026-12-06; tier 3: official site)
6. Health AI Developer Foundations Blog. Google for Developers. pubblicato 2026-12-03. https://developers.google.com/health-ai-developer-foundations/blog (verificato 2026-12-06; tier 3: official site)

*Questa pagina fornisce informazioni generali. Per diagnosi o trattamenti, consulta un medico abilitato.*

## Cita questa pagina

Mimirwiki. "MedGemma 2." Versione 9c040ebe, 2026-12-06. https://mimirwiki.com/it/wiki/medgemma-2
---

Canonical page: [https://mimirwiki.com/it/wiki/medgemma-2](https://mimirwiki.com/it/wiki/medgemma-2)
