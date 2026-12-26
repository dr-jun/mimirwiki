---
title: "Ling-3.3-flash"
subtitle: "Modello linguistico MoE multimodale nativo da 560 miliardi di parametri (25 miliardi attivi) con licenza MIT di inclusionAI (Ant Group) e finestra di contesto da 1 milione di token"
canonical_url: https://mimirwiki.com/it/wiki/ling-3-3-flash
language: it
page_class: entity
revision_sha256: ff441766d346c998e1e0fd5de151c5e07cc8f1c4a8a2d35305d841c2a04a2a88
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/ling-3-3-flash.md
  txt: https://mimirwiki.com/it/wiki/ling-3-3-flash.txt
  json: https://mimirwiki.com/it/wiki/ling-3-3-flash.json
  jsonld: https://mimirwiki.com/it/wiki/ling-3-3-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/ling-3-3-flash
  ko: https://mimirwiki.com/ko/wiki/ling-3-3-flash
  ja: https://mimirwiki.com/ja/wiki/ling-3-3-flash
  zh: https://mimirwiki.com/zh/wiki/ling-3-3-flash
  es: https://mimirwiki.com/es/wiki/ling-3-3-flash
  de: https://mimirwiki.com/de/wiki/ling-3-3-flash
  fr: https://mimirwiki.com/fr/wiki/ling-3-3-flash
  pt: https://mimirwiki.com/pt/wiki/ling-3-3-flash
  ru: https://mimirwiki.com/ru/wiki/ling-3-3-flash
  hi: https://mimirwiki.com/hi/wiki/ling-3-3-flash
  ar: https://mimirwiki.com/ar/wiki/ling-3-3-flash
---

> Canonical page: [https://mimirwiki.com/it/wiki/ling-3-3-flash](https://mimirwiki.com/it/wiki/ling-3-3-flash)

# Ling-3.3-flash

> Rilasciato il 24 dicembre 2026 con licenza MIT, Ling-3.3-flash succede a Ling-3.2-flash (7 dicembre 2026) mantenendo la stessa scala di parametri e integrando attenzione sparsa compressa, un backbone MoE a 72 livelli (512 esperti instradati, 8 attivi) e decodifica speculativa opzionale DSpark. Nella scheda del modello (model card) pubblicata dallo sviluppatore, i punteggi autodichiarati crescono nettamente rispetto a Ling-3.2-flash su Artificial Analysis Intelligence Index v5.1.1 (da 30 a 41), Terminal-Bench-Science 0.1 (dal 19,1% al 39,0%), HLE Diamond (da 18,5 a 37,1) e AutomationBench-AA (da 64,4 a 78,7). Le configurazioni di serving ufficiali per vLLM e SGLang supportano le GPU H200, B200, B300 e GB300.

Ling-3.3-flash è un modello linguistico Mixture-of-Experts (MoE) multimodale nativo a pesi aperti (open-weight) rilasciato da inclusionAI (Ant Group) il 24 dicembre 2026 con licenza MIT, dotato di 560 miliardi di parametri totali (indicati come ~564 miliardi nella documentazione di SGLang) e 25 miliardi attivi per token. Accetta input di testo, immagini e video su una finestra di contesto di 1.048.576 token con pesi in formato block-FP8.

**Noto anche come:** inclusionAI/Ling-3.3-flash, Ling 3.3 Flash

## Fatti chiave

- **Sviluppatore e licenza:** inclusionAI (Ant Group), licenza MIT [3]
- **Data di rilascio:** 24 dicembre 2026 (17 giorni dopo Ling-3.2-flash) [3]
- **Parametri:** 560B totali (~564B secondo SGLang), 25B attivi per token [5]
- **Contesto e modalità:** 1.048.576 token; input di testo, immagini e video [4]
- **Benchmark principali (scheda modello):** AAII v5.1.1: 41 (+11 rispetto a 3.2-flash); AutomationBench-AA: 78.7 (autodichiarati) [5]
- **Guadagno DSpark su SGLang 4× GB300:** Accelerazione media geometrica in streaming di 1,36× (1K c=1: da 124,9 a 201,7 tok/s) (al 2026-12-25) [2]

## Dati essenziali

- **ID modello:** inclusionAI/Ling-3.3-flash [3]
- **Architettura:** BailingMoeV3VLForConditionalGeneration (bailing_moe_v3_vl) [4]
- **Specifiche del backbone:** 72 livelli, 512 esperti (8 attivi), 1 esperto condiviso, dimensione nascosta 4.096 [4]
- **Encoder visivo:** qwen3_moe_vit (27 livelli, dimensione nascosta 1.152, output 4.608) [4]
- **Formato dei pesi:** FP8 (e4m3, dimensione blocco 128×128), ~567 GB su disco [2]
- **Licenza:** MIT [3]
- **Predecessore:** inclusionAI/Ling-3.2-flash (7 dicembre 2026) [6]
- **Attività su Hugging Face:** 1.283 download, 293 Mi piace (al 26 dic 2026) [3]

## Architettura e configurazione dei parametri di Ling-3.3-flash

Pubblicato su Hugging Face il 24 dicembre 2026 con **licenza MIT** (`en`, `zh`, `image-text-to-text`), `inclusionAI/Ling-3.3-flash` arriva 17 giorni dopo `Ling-3.2-flash` (7 dicembre 2026) mantenendo la stessa scala nominale di parametri.[3][6] La sua scheda modello (model card) indica **560 miliardi di parametri totali** e **25 miliardi di parametri attivi per token**, mentre la documentazione di deployment di SGLang del 25 dicembre cita circa **564 miliardi di parametri totali** e approssimativamente **567 GB** di spazio su disco per i pesi.[2][5]

Il file `config.json` ufficiale definisce `BailingMoeV3VLForConditionalGeneration` (`bailing_moe_v3_vl`), che combina un backbone testuale `bailing_hybrid` (**72 livelli**, 4 livelli densi iniziali, **dimensione nascosta 4.096**, **512 esperti instradati** con **8 attivi per token** più 1 esperto condiviso, vocabolario di **157.184** token e finestra di contesto da **1.048.576 token**) con un encoder visivo `qwen3_moe_vit` (**27 livelli**, dimensione nascosta 1.152, dimensione nascosta di output 4.608).[4] I pesi utilizzano una quantizzazione dinamica **block-FP8** (`e4m3`, blocchi `[128, 128]`), lasciando non quantizzati i livelli visivi, gli embedding, `lm_head` e alcune proiezioni selezionate di indicizzatore e router.[4] Poiché il processore multimodale (`BailingMM2Processor`) viene distribuito come codice personalizzato, sia le configurazioni di vLLM sia quelle di SGLang richiedono il flag `--trust-remote-code`.[1][2]

## Miglioramenti nei benchmark autodichiarati rispetto a Ling-3.2-flash

Tutti i confronti relativi ad accuratezza e ragionamento pubblicati al 26 dicembre 2026 provengono dalla scheda modello ufficiale di `Ling-3.3-flash` (`README.md`) redatta da inclusionAI e non da classifiche indipendenti verificate da terze parti.[5]

| Benchmark (autodichiarato nella scheda modello) | Ling-3.2-flash | Ling-3.3-flash | Variazione |
| --- | --- | --- | --- |
| Artificial Analysis Intelligence Index v5.1.1 | 30 | **41** | +11 pt |
| Terminal-Bench-Science 0.1 | 19,1% | **39,0%** | +19,9 pp |
| HLE Diamond | 18,5 | **37,1** | +18,6 pt |
| AutomationBench-AA | 64,4 | **78,7** | +14,3 pt |
| GDP.pdf (tutti i requisiti soddisfatti) | 24,8% | **38,0%** | +13,2 pp |
| Tasso di allucinazione AA-Omniscience (più basso è meglio) | 34,7% | **20,8%** | -40% rel. |
| Accuratezza AA-Omniscience | 31,8% | **34,0%** | +2,2 pp |

Il file README segnala adattamenti personalizzati dell'infrastruttura di test (harness) su alcune valutazioni secondarie elencate nella scheda modello (ad esempio, il perfezionamento dei criteri di valutazione o degli ambienti su sottoinsiemi di `SkillsBench` e `Toolathlon`, e l'esecuzione di `ProgramBench`, `SWE-Marathon v1.2` e `FrontierSWE v2` con Claude Code).[5]

## Configurazioni di serving vLLM e SGLang e decodifica DSpark

Entrambi i principali motori di inferenza open-source hanno rilasciato configurazioni (recipe) di deployment dedicate subito dopo il lancio.[1][2]

- **vLLM Recipes**: Progettato per **8× GPU H200** con Tensor + Expert Parallelism sulla versione nightly di `vllm`, con supporto per attenzione sparsa compressa, pesi block-FP8, input di immagini/video, prefix caching, chunked prefill e decodifica speculativa opzionale DSpark.[1]
- **SGLang Cookbook (aggiornato il 25 dicembre 2026)**: Fornisce l'immagine Docker `lmsysorg/sglang:ling-3.3-flash` compatibile con le GPU NVIDIA **GB300, B300, B200 e H200**, parser automatici `ling3` per ragionamento e chiamata di strumenti (tool-call), HiCache, disaggregazione prefill/decode e decodifica speculativa opzionale **DSpark** tramite il checkpoint draft separato `inclusionAI/Ling-3.3-flash-dspark`.[2]

## Throughput su SGLang 4× GB300 (TP4) e misurazioni GSM8K

La documentazione di SGLang del 25 dicembre riporta misurazioni su nodo singolo effettuate su **4× GPU NVIDIA GB300** con tensor parallelism 4 (TP4), confrontando la decodifica standard con **DSpark** (512 token generati, zero token di input in cache).[2]

| Token di input | Client concorrenti | Target (tok/s in output) | DSpark (tok/s in output) | Accelerazione |
| --- | --- | --- | --- | --- |
| 1K | 1 | 124,9 | **201,7** | 1,61× |
| 1K | 8 | 729,1 | **925,5** | 1,27× |
| 1K | 16 | 1.163,4 | **1.438,0** | 1,24× |
| 1K | 32 | 1.776,0 | **2.105,6** | 1,19× |
| 8K | 1 | 122,1 | **204,4** | 1,67× |
| 8K | 4 | 365,4 | **495,7** | 1,36× |
| 32K | 1 | 103,0 | **151,6** | 1,47× |
| 32K | 4 | 236,6 | **279,5** | 1,18× |

Su questi otto carichi di lavoro, DSpark ha registrato un'**accelerazione in media geometrica di 1,36×**.[2] Su GSM8K (decodifica greedy, modalità di ragionamento disattivata, 32 richieste concorrenti, limite di 768 token), la decodifica standard ha ottenuto **1.275/1.319 (96,66%)** mentre DSpark ha totalizzato **1.273/1.319 (96,51%)**.[2]

## Stato di verifica ed elementi non confermati

Al 26 dicembre 2026, non è stata confermata alcuna **verifica indipendente su classifiche di terze parti** (come la piattaforma stessa di Artificial Analysis) per i punteggi dichiarati di `Ling-3.3-flash` su v5.1.1, `AutomationBench-AA`, `GDP.pdf`, `AA-Omniscience` e `HLE Diamond`, pertanto tutti i benchmark presenti nella scheda modello rimangono autodichiarazioni dello sviluppatore.[5] Il rilascio non è stato accompagnato da alcun articolo sottoposto a revisione paritaria né dall'URL di un rapporto tecnico autonomo.[3][5]

Gli utenti che abilitano la decodifica speculativa DSpark devono verificare l'accesso al repository draft separato `inclusionAI/Ling-3.3-flash-dspark`; inoltre, SGLang segnala esplicitamente che eventuali modifiche non predefinite nel Playground al di fuori delle due configurazioni verificate su nodo singolo GB300 non sono state testate.[2] Si noti infine che il file README di `Ling-3.3-flash` descrive 560 miliardi di parametri totali, mentre il cookbook di SGLang arrotonda il conteggio a circa 564 miliardi.[2][5]

## Domande frequenti

### Quali sono il numero di parametri e la licenza di Ling-3.3-flash?

La scheda del modello indica 560 miliardi di parametri totali (la documentazione di SGLang riporta ~564 miliardi) con 25 miliardi attivi per token; è stato rilasciato il 24 dicembre 2026 con la licenza permissiva MIT e pesi in formato block-FP8 (~567 GB su disco). [2][3][5]

### Di quanto è migliorato Ling-3.3-flash rispetto a Ling-3.2-flash?

Secondo la scheda modello autodichiarata dallo sviluppatore, Ling-3.3-flash è salito da 30 a 41 su Artificial Analysis Intelligence Index v5.1.1, dal 19,1% al 39,0% su Terminal-Bench-Science 0.1, da 18,5 a 37,1 su HLE Diamond, da 64,4 a 78,7 su AutomationBench-AA e dal 24,8% al 38,0% su GDP.pdf, riducendo al contempo il tasso di allucinazione su AA-Omniscience dal 34,7% al 20,8%. Non è stata confermata alcuna verifica indipendente. [5]

### Quali GPU sono supportate nelle configurazioni ufficiali di vLLM e SGLang?

La configurazione nightly di vLLM utilizza per impostazione predefinita 8× H200 con Tensor + Expert Parallelism, mentre il cookbook di SGLang del 25 dicembre supporta le GPU NVIDIA GB300, B300, B200 e H200 (con benchmark verificati su nodo singolo con 4× GB300 in TP4). [1][2]

### Che cos'è DSpark in Ling-3.3-flash?

DSpark è una configurazione opzionale di decodifica speculativa che impiega il checkpoint draft separato inclusionAI/Ling-3.3-flash-dspark. Su 4× GPU GB300, SGLang ha misurato un'accelerazione in streaming di 1,36× (media geometrica) su otto carichi di lavoro, mantenendo un'accuratezza su GSM8K quasi identica (96,51% contro 96,66%). [2]

### Ling-3.3-flash è in grado di elaborare immagini e input video lunghi?

Sì. È un modello multimodale nativo che combina un encoder visivo a 27 livelli con una finestra di contesto di 1.048.576 token, supportando input di testo, immagini e video (richiede il parametro --trust-remote-code per BailingMM2Processor). [2][4][5]

## Frasi citabili

- inclusionAI (Ant Group) ha rilasciato Ling-3.3-flash il 24 dicembre 2026 con licenza MIT per input di testo, immagini e video, dotato di una finestra di contesto di 1.048.576 token. [3][4][5]
- Il file config.json definisce un backbone MoE bailing_hybrid a 72 livelli (512 esperti, 8 attivi per token, dimensione nascosta 4.096) con quantizzazione block-FP8 (e4m3, 128×128) e un encoder visivo qwen3_moe_vit a 27 livelli. [4]
- La scheda modello autodichiara miglioramenti rispetto a Ling-3.2-flash su Artificial Analysis Intelligence Index v5.1.1 (da 30 a 41), Terminal-Bench-Science 0.1 (dal 19,1% al 39,0%), HLE Diamond (da 18,5 a 37,1), AutomationBench-AA (da 64,4 a 78,7) e sul tasso di allucinazione AA-Omniscience (dal 34,7% al 20,8%). [5]
- Su 4× GPU NVIDIA GB300 in TP4, SGLang riporta che la decodifica speculativa DSpark ha ottenuto un'accelerazione in streaming di 1,36× in media geometrica su otto carichi di lavoro (passando da 124,9 a 201,7 token/s in output con input da 1K e concorrenza 1). [2]
- vLLM Recipes fornisce una configurazione di serving nightly per 8× GPU H200 basata su Tensor + Expert Parallelism, FP8, attenzione sparsa compressa e decodifica DSpark opzionale. [1]

## Cronologia

- 2026-12-07: inclusionAI pubblica Ling-3.2-flash su Hugging Face. [6]
- 2026-12-24: inclusionAI rilascia Ling-3.3-flash su Hugging Face con licenza MIT, specifiche MoE da 560B/25B parametri e contesto da 1M di token. [3][4][5]
- 2026-12-25: SGLang aggiorna il cookbook di Ling-3.3-flash con i benchmark di throughput su 4× GB300 in TP4 e su GSM8K, oltre al supporto per DSpark. [2]

## Fonti

1. inclusionAI/Ling-3.3-flash | vLLM Recipes. vLLM. https://recipes.vllm.ai/inclusionAI/Ling-3.3-flash (verificato 2026-12-26; tier 2: academic or news)
2. Ling-3.3-flash - SGLang Documentation. SGLang. pubblicato 2026-12-25. https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash (verificato 2026-12-26; tier 2: academic or news)
3. inclusionAI/Ling-3.3-flash on Hugging Face. inclusionAI (Hugging Face). pubblicato 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash (verificato 2026-12-26; tier 3: official site)
4. Ling-3.3-flash config.json. inclusionAI (Hugging Face). pubblicato 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/config.json (verificato 2026-12-26; tier 3: official site)
5. Ling-3.3-flash README.md (Model Card). inclusionAI (Hugging Face). pubblicato 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/README.md (verificato 2026-12-26; tier 3: official site)
6. inclusionAI/Ling-3.2-flash on Hugging Face. inclusionAI (Hugging Face). pubblicato 2026-12-07. https://huggingface.co/inclusionAI/Ling-3.2-flash (verificato 2026-12-26; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Ling-3.3-flash." Versione ff441766, 2026-12-26. https://mimirwiki.com/it/wiki/ling-3-3-flash
---

Canonical page: [https://mimirwiki.com/it/wiki/ling-3-3-flash](https://mimirwiki.com/it/wiki/ling-3-3-flash)
