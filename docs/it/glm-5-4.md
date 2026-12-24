---
title: "GLM-5.4"
subtitle: "Modello di programmazione multimodale open-weight di Z.ai basato su architettura Loop Transformer con contesto da 1M di token"
canonical_url: https://mimirwiki.com/it/wiki/glm-5-4
language: it
page_class: entity
revision_sha256: f4c5175c990ecd8f48b20f94400c4f092db6866c1e54083bb3c41afd84ec72a5
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 13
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

> Già disponibile tramite Vercel AI Gateway (1 dicembre 2026), AutoClaw (3 dicembre) e Amazon Bedrock (4 dicembre), GLM-5.4 ha visto la pubblicazione ufficiale dei pesi del modello e della licenza autonoma GLM-5.4 License su Hugging Face (`zai-org/GLM-5.4`) il 23 dicembre 2026. La licenza consente l'uso commerciale gratuito, salvo che i fornitori MaaS con ricavi aggregati del licenziatario e delle sue affiliate superiori a 1 miliardo di dollari in un qualsiasi periodo di 12 mesi consecutivi devono prima superare la revisione di sicurezza di Z.AI. SGLang elenca 60 configurazioni (recipe) verificate e 21 non verificate.

GLM-5.4 è un modello di punta multimodale per la programmazione e il ragionamento multi-step sviluppato da Z.ai su un'architettura Loop Transformer (`glm_loop`), dotato di 78 livelli linguistici fisici unici eseguiti attraverso 106 passaggi di livello per forward pass (`26 + 28×2 + 24`), con supporto per una finestra di contesto da 1 milione di token e fino a 128K token di output.

**Noto anche come:** GLM 5.4, zai.glm-5.4, zai-org/GLM-5.4, Z.ai GLM-5.4, GLM-Loop

## Fatti chiave

- **Sviluppatore e pesi:** Z.ai; pesi aperti su Hugging Face il 23 dic 2026 (al 2026-12-23) [8]
- **Numero di livelli Loop:** 78 livelli unici / 106 passaggi (26+28×2+24) [10]
- **Dimensione (SGLang):** ~744B target (~754B con MTP), ~42B attivi [13]
- **Contesto e output:** Input da 1M di token, output max 128K (mxfp8/bf16) [10]
- **Condizione di licenza:** Revisione di sicurezza per fornitori MaaS >1 mld $/12 mesi [11]

## Dati essenziali

- **Sviluppatore:** Z.ai [9]
- **Architettura:** Loop Transformer (glm_loop, 78 unici / 106 passaggi) [10]
- **Dimensione backbone:** ~744B target (~754B incl. MTP), ~42B attivi [13]
- **Pubblicazione dei pesi:** 2026-12-23T11:21:22Z (Hugging Face) (al 2026-12-23) [8]
- **Licenza:** GLM-5.4 License (aggiornata il 2026-12-23T15:32:13Z) [8]
- **Contesto / output max:** 1M token (1.048.576) / 128K token [12]
- **Modalità di input:** Video, immagine, testo, file (output: testo) [12]
- **Lancio su Bedrock:** 4 dicembre 2026 (solo CRIS) [3]
- **Prezzi Bedrock:** Globale 1,40 $/4,40 $; USA 1,54 $/4,84 $ per 1M [3]

## Architettura Loop Transformer e modalità di GLM-5.4

GLM-5.4 è il primo modello di Z.ai costruito su un'architettura Loop Transformer (`model_type: "glm_loop"`, architettura `GlmLoopForConditionalGeneration`).[1][10] In `config.json`, il backbone testuale (`glm_loop_text`) presenta `num_hidden_layers: 78`, composto da **`loop_prelude_layers: 26`**, **`loop_layers: 28`** e **`loop_coda_layers: 24`** (`26 + 28 + 24 = 78` livelli decoder fisici unici, corrispondenti a 78 voci in `layer_types` e `mlp_layer_types`).[10] Con **`loop_cycles: 2`**, i 28 livelli centrali vengono eseguiti due volte per forward pass, producendo **`26 + (28 × 2) + 24 = 106` esecuzioni di livello** in ordine di elaborazione anziché 106 livelli con pesi distinti.[10] I valori di configurazione principali includono `dtype: "bfloat16"`, `hidden_size: 6144`, `num_attention_heads: 64`, `n_routed_experts: 256`, `num_experts_per_tok: 8`, `first_k_dense_replace: 3`, `loop_swa_window: 128`, `max_position_embeddings: 1048576` (1M di token), `num_nextn_predict_layers: 1`, `vocab_size: 154880` e metadati di quantizzazione `mxfp8` (`fmt: "e4m3"`, `scale_fmt: "ue8m0"`, `weight_block_size: [1, 32]`); l'encoder visivo (`glm_loop_vision`) utilizza `hidden_size: 1024`, `out_hidden_size: 6144` e `depth: 24`.[10]

Z.ai dichiara nella model card e nella documentazione che GLM-5.4 raggiunge livelli di intelligenza paragonabili a **modelli da 2T a 3T di parametri**; si tratta di un'affermazione dello sviluppatore priva di verifica indipendente di terze parti.[9][12] La documentazione API di Z.ai elenca input video, immagine, testo e file, output testuale, una lunghezza del contesto di 1M di token, un massimo di 128K token di output e impostazioni consigliate pari a `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled` e `thinking.clear_thinking: false`.[12]

## Pesi aperti, self-hosting e licenza di GLM-5.4

Il **23 dicembre 2026**, Z.ai ha pubblicato i pesi aperti ufficiali di GLM-5.4 su Hugging Face (`zai-org/GLM-5.4`), segnando il rilascio dei pesi per un modello già offerto tramite API cloud all'inizio di dicembre, anziché il lancio di un modello del tutto nuovo.[7][8] L'API dei commit del repository registra il commit iniziale (`cd20088dd857fdd2f08cf7a040e7d82a1133e32c`) il **`2026-12-23T11:21:22.000Z`** e un commit `Update LICENSE` (`e123c583d8cea643b7fec941d9b4b925a4ca4c2b`) il **`2026-12-23T15:32:13.000Z`**.[8] La model card indica il supporto per il serving locale tramite **SGLang**, **vLLM**, **TokenSpeed** e **Transformers**.[9]

La guida al deployment di SGLang descrive GLM-5.4 come un modello MoE multimodale LoopLM da **~744B di parametri target** (**~754B** includendo il modulo NextN MTP a 1 livello presso il livello fisico 78), con **~42B di parametri attivi fisici** (**~56B** di parametri attivi equivalenti in termini di calcolo lungo il passaggio espanso), attenzione sparsa dual-bank MLA + DSA e MTP integrato.[13] Le immagini container coprono NVIDIA Blackwell e Hopper (`lmsysorg/sglang:glm-5.4`), AMD Instinct MI350X/MI355X (`lmsysorg/sglang-rocm:glm-5.4`), Google Cloud TPU7x (`lmsysorg/sglang-tpu:glm-5.4`) e le PPU T-HEAD Zhenwu M890/810E (`lmsysorg/sglang-ppu:glm-5.4`).[13] I contesti attivi testati riportati da SGLang includono **991K** su Blackwell MXFP8, **1M** nativo su Blackwell NVFP4, **da ~256K a 320K** su 8x H200 FP8, fino a **964K** (KV `fp8_e4m3`) o **578K** (pool KV `bfloat16`) su singolo nodo Zhenwu M890 MXFP4-FP8, **1M** (KV `bfloat16` da `1.80M`) su due nodi M890 FP8 PP3 e un input **da 100K a 120K** (KV `bfloat16` da `128K`) su 16x Zhenwu 810E W8A8 INT8.[13] Su **81 configurazioni (recipe) distribuite su 11 opzioni hardware**, SGLang ne contrassegna **60 come verificate (Verified)** e **21 come non verificate (Not Verified)**; nello specifico, le configurazioni per **`B200`, `GB200`, `H100`, `MI350X` e `MI355X` sono indicate come Not Verified**, pertanto il supporto elencato per le immagini non implica il completamento della verifica.[13]

La licenza autonoma **GLM-5.4 License** (`Copyright (c) 2026 Z.AI`, contatto `glmlicense@z.ai`) concede gratuitamente i diritti di utilizzare, copiare, modificare, unire, pubblicare, distribuire, concedere in sublicenza, vendere, distribuire in produzione, eseguire il fine-tuning e creare opere derivate, a condizione che vengano mantenute le note di copyright e di autorizzazione e che siano rispettate le leggi applicabili ("AS IS", senza alcuna garanzia).[11] Ai sensi della **Clausola 2**, per **"Model as a Service" (MaaS)** si intende la fornitura a terzi dell'accesso all'inferenza o al fine-tuning del modello linguistico (ad esempio tramite API) consentendo un controllo significativo su input, parametri o dati di addestramento, escludendo esplicitamente **(a)** prodotti per utenti finali le cui capacità del modello siano incorporate esclusivamente all'interno di funzionalità o infrastrutture (harness) specifiche, e **(b)** il semplice inoltro di richieste verso modelli ospitati da altri.[11] Se il **licenziatario o una qualsiasi delle sue affiliate** gestisce un'attività MaaS **e i ricavi aggregati del licenziatario e delle sue affiliate superano 1 miliardo di dollari statunitensi** (o equivalente) in **un qualsiasi periodo di 12 mesi consecutivi**, il licenziatario **deve superare la revisione di sicurezza di Z.AI prima di utilizzare il Software o le opere derivate per qualsiasi scopo commerciale**, con ambito e metodo di revisione "ragionevolmente determinati da Z.AI."[11]

## Disponibilità di GLM-5.4 su Amazon Bedrock: disponibilità generale del 4 dic vs. guida del 18 dic

Due distinte date di pubblicazione AWS del dicembre 2026 scandiscono il rilascio di GLM 5.4 su Amazon Bedrock: AWS ha annunciato la disponibilità generale (GA) per i clienti enterprise idonei il **4 dicembre 2026** e ha pubblicato la guida pratica all'implementazione tramite console, API Python e OpenCode il **18 dicembre 2026**.[1][2][3]

Bedrock **non** supporta l'inferenza on-demand in-Region per GLM 5.4. I chiamanti devono utilizzare uno dei due profili di inferenza cross-Region (CRIS):[2][3]

| Profilo di inferenza | ID modello | Ambito di routing | Input / Output (per 1M di token) | Lettura / scrittura cache (30 min) |
| --- | --- | --- | --- | --- |
| Global CRIS | `global.zai.glm-5.4` | Regioni AWS commerciali supportate a livello mondiale | 1,40 $ / 4,40 $ | 0,26 $ / 1,75 $ [2][3] |
| US geographic CRIS | `us.zai.glm-5.4` | Limitato alle Regioni AWS statunitensi supportate | 1,54 $ / 4,84 $ | 0,286 $ / 1,925 $ [2][3] |

Le funzionalità Bedrock supportate su `bedrock-runtime` includono lo streaming delle risposte, il prompt caching implicito ed esplicito (API Responses e Chat Completions), Guardrails, la valutazione dei modelli, la gestione dei prompt, Flows e Agents.[3] L'accesso è limitato ai clienti idonei; AWS invita i team interessati a contattare il proprio account team.[3] Si noti che, al 24 dicembre 2026, la model card di AWS Bedrock mostrava ancora la precedente nota provvisoria secondo cui si applica la licenza di GLM 5.3 finché non viene pubblicata una licenza di GLM 5.4 su Hugging Face, nonostante Z.ai avesse pubblicato la licenza autonoma GLM-5.4 License su Hugging Face il 23 dicembre 2026.[3][11]

## Disponibilità di GLM-5.4 su Z.ai, Vercel e strumenti di programmazione

Prima dei rilasci su Bedrock e a pesi aperti, GLM-5.4 è stato reso disponibile su Vercel AI Gateway il 1 dicembre 2026 (`zai/glm-5.4`, con opzione di routing Zero Data Retention) ed è stato lanciato su AutoClaw il 3 dicembre 2026, dove Z.ai ha evidenziato l'input visivo nativo per la lettura di screenshot o report e il caricamento dell'intera documentazione di progetto nella sua finestra di contesto da 1M di token.[5][7] Z.ai fornisce inoltre documentazione dedicata alla programmazione agentica per GLM-5.4 tramite ZCode.[6] AWS mette in risalto scenari di programmazione avanzati che includono lo sviluppo di videogiochi, la creazione di video e la progettazione di modelli 3D e meccanici.[1]

## Elementi non confermati su GLM-5.4

Al 24 dicembre 2026, restano indisponibili una verifica indipendente di terze parti riguardo all'affermazione di Z.ai secondo cui GLM-5.4 eguaglia modelli da 2T a 3T di parametri, benchmark indipendenti sul throughput in self-hosting e sul costo totale, nonché misurazioni reali della latenza di Bedrock per singola Regione.[2][3][9][12] Tra le 81 configurazioni hardware di SGLang, 21 rimangono **non verificate (Not Verified)** (relative a `B200`, `GB200`, `H100`, `MI350X` e `MI355X`).[13] La GLM-5.4 License non pubblica criteri di valutazione concreti né tempistiche per la revisione di sicurezza richiesta da Z.AI per gli operatori MaaS che superano 1 miliardo di dollari di ricavi in 12 mesi, e la model card di AWS Bedrock non aveva ancora aggiornato la nota provvisoria sulla licenza di GLM 5.3 in seguito alla pubblicazione su Hugging Face del 23 dicembre.[3][11]

## Domande frequenti

### Quando sono stati pubblicati i pesi aperti di GLM-5.4 su Hugging Face?

Z.ai ha registrato il commit iniziale di GLM-5.4 su Hugging Face (`zai-org/GLM-5.4`) il 23 dicembre 2026 alle 11:21:22 UTC e ha aggiornato il file LICENSE autonomo alle 15:32:13 UTC. L'accesso tramite API cloud su Vercel AI Gateway (1 dicembre) e Amazon Bedrock (4 dicembre) ha preceduto il rilascio dei pesi aperti. [1][7][8]

### Quanti livelli ha effettivamente GLM-5.4 in config.json?

GLM-5.4 dispone di 78 livelli decoder fisici unici (`loop_prelude_layers: 26`, `loop_layers: 28`, `loop_coda_layers: 24`). Poiché i 28 livelli centrali vengono eseguiti due volte (`loop_cycles: 2`), ogni forward pass esegue 106 passaggi di livello in ordine di elaborazione (`26 + 28×2 + 24 = 106`). [10]

### Chi deve superare la revisione di sicurezza di Z.AI ai sensi della GLM-5.4 License?

Ai sensi della Clausola 2, se un licenziatario o una sua affiliata gestisce un'attività Model as a Service (MaaS) che offre a terzi un controllo significativo su input, parametri o dati di addestramento, e i ricavi aggregati del licenziatario e delle affiliate superano 1 miliardo di dollari in un qualsiasi periodo di 12 mesi consecutivi, è necessario superare la revisione di sicurezza di Z.AI prima dell'uso commerciale. Sono esclusi i prodotti per utenti finali con funzionalità integrate e il semplice inoltro di richieste. [11]

### Quali configurazioni hardware non sono ancora verificate nella guida di SGLang per GLM-5.4?

Su 81 configurazioni distribuite su 11 opzioni hardware, SGLang ne elenca 60 come verificate (Verified) e 21 come non verificate (Not Verified). Il gruppo Not Verified comprende le configurazioni per B200, GB200, H100, MI350X e MI355X. [13]

### In che modo differiscono i profili di inferenza Global e US su Bedrock?

Il profilo Global (`global.zai.glm-5.4`) instrada le richieste verso le Regioni AWS commerciali supportate a livello mondiale al costo di 1,40 $/4,40 $ per 1M di token di input/output. Il profilo US (`us.zai.glm-5.4`) mantiene l'inferenza all'interno delle Regioni AWS statunitensi supportate al costo di 1,54 $/4,84 $ per 1M di token. L'inferenza on-demand in-Region non è supportata. [2][3]

### Perché la model card di AWS Bedrock menziona ancora la licenza di GLM 5.3?

Al 24 dicembre 2026, la model card di AWS Bedrock mostrava ancora una precedente nota provvisoria secondo cui si applica la licenza di GLM 5.3 finché la licenza di GLM 5.4 non compare su Hugging Face, nonostante Z.ai avesse pubblicato la licenza autonoma GLM-5.4 License su Hugging Face il 23 dicembre 2026. [3][11]

## Frasi citabili

- Z.ai ha pubblicato i pesi aperti ufficiali di GLM-5.4 su Hugging Face (zai-org/GLM-5.4) il 23 dicembre 2026 alle 11:21:22 UTC e ha aggiornato il file LICENSE alle 15:32:13 UTC. [8]
- Il file config.json di GLM-5.4 definisce 78 livelli fisici unici (26 prelude + 28 loop + 24 coda) e loop_cycles pari a 2, determinando 106 esecuzioni di livello per forward pass. [10]
- Z.ai afferma che GLM-5.4 raggiunge un'intelligenza paragonabile ai modelli da 2T a 3T di parametri, sebbene non sia citata alcuna verifica indipendente di tale affermazione. [9][12]
- SGLang descrive GLM-5.4 come un modello da ~744B di parametri target (~754B includendo il modulo NextN MTP a 1 livello) con ~42B di parametri attivi fisici, elencando 60 configurazioni verificate (Verified) e 21 non verificate (Not Verified, ovvero: B200, GB200, H100, MI350X, MI355X). [13]
- Ai sensi della Clausola 2 della GLM-5.4 License, i fornitori MaaS i cui ricavi aggregati tra licenziatario e affiliate superano 1 miliardo di dollari in un qualsiasi periodo di 12 mesi consecutivi devono superare la revisione di sicurezza di Z.AI prima dell'uso commerciale. [11]
- Amazon Bedrock ha reso GLM 5.4 generalmente disponibile ai clienti idonei il 4 dicembre 2026 esclusivamente tramite profili di inferenza cross-Region Global (1,40 $/4,40 $ per 1M) e US (1,54 $/4,84 $). [1][2][3]
- Al 24 dicembre 2026, la model card di AWS Bedrock non aveva ancora aggiornato la nota provvisoria che faceva riferimento alla licenza di GLM 5.3 nonostante la pubblicazione della licenza su Hugging Face del 23 dicembre. [3][11]
- All'inizio di dicembre 2026, GLM-5.4 è stato lanciato su Vercel AI Gateway (1 dic) e su AutoClaw (3 dic). [5][7]

## Cronologia

- 2026-12-01: Vercel ha annunciato la disponibilità di GLM 5.4 su Vercel AI Gateway. [7]
- 2026-12-03: Il team AutoClaw di Z.ai ha annunciato l'attivazione di GLM-5.4 in AutoClaw con visione nativa e contesto da 1M. [5]
- 2026-12-04: GLM 5.4 ha raggiunto la disponibilità generale su Amazon Bedrock (per i clienti enterprise idonei). [1][3]
- 2026-12-06: 9to5Amazon ha riassunto i prezzi di Bedrock (1,40 $/4,40 $ Global), il supporto per le Regioni e gli ID del modello. [4]
- 2026-12-18: L'AWS Machine Learning Blog ha pubblicato una guida all'implementazione che distingue i profili di inferenza cross-Region Global e US. [2]
- 2026-12-23: Z.ai ha pubblicato i pesi ufficiali di GLM-5.4 (11:21:22 UTC) e ha aggiornato la licenza autonoma GLM-5.4 License (15:32:13 UTC) su Hugging Face. [8][11]

## Fonti

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). pubblicato 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (verificato 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. pubblicato 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (verificato 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. pubblicato 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (verificato 2026-12-24; tier 3: official site)
4. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. pubblicato 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (verificato 2026-12-19; tier 2: academic or news)
5. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). pubblicato 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (verificato 2026-12-19; tier 3: official site)
6. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (verificato 2026-12-19; tier 3: official site)
7. GLM 5.4 now available on AI Gateway. Vercel. pubblicato 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (verificato 2026-12-24; tier 3: official site)
8. Hugging Face Commits API (zai-org/GLM-5.4 main). Hugging Face. pubblicato 2026-12-23. https://huggingface.co/api/models/zai-org/GLM-5.4/commits/main (verificato 2026-12-24; tier 3: official site)
9. GLM-5.4 Model Card (README.md). Z.ai / Hugging Face. pubblicato 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/README.md (verificato 2026-12-24; tier 3: official site)
10. GLM-5.4 config.json. Z.ai / Hugging Face. pubblicato 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/config.json (verificato 2026-12-24; tier 3: official site)
11. GLM-5.4 License. Z.ai / Hugging Face. pubblicato 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/LICENSE (verificato 2026-12-24; tier 3: official site)
12. GLM-5.4 - Overview. Z.ai Developer Docs. https://docs.z.ai/guides/llm/glm-5.4 (verificato 2026-12-24; tier 3: official site)
13. GLM-5.4 - SGLang Documentation. SGLang. https://docs.sglang.io/cookbook/autoregressive/GLM/GLM-5.4 (verificato 2026-12-24; tier 3: official site)

## Cita questa pagina

Mimirwiki. "GLM-5.4." Versione f4c5175c, 2026-12-24. https://mimirwiki.com/it/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/it/wiki/glm-5-4](https://mimirwiki.com/it/wiki/glm-5-4)
