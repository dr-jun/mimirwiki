---
title: "Hydra 1 Flash (Perplexity)"
subtitle: "Modello di ricerca multi-agente MoE open-weight da 321B con post-addestramento basato su GLM-5.3-Flash"
canonical_url: https://mimirwiki.com/it/wiki/hydra-1-flash
language: it
page_class: entity
revision_sha256: d641a62e9e5e716c5f9aa80450f633de0068fa0e88895ae5c9d24d8b0be33970
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/it/wiki/hydra-1-flash.md
  txt: https://mimirwiki.com/it/wiki/hydra-1-flash.txt
  json: https://mimirwiki.com/it/wiki/hydra-1-flash.json
  jsonld: https://mimirwiki.com/it/wiki/hydra-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hydra-1-flash
  ko: https://mimirwiki.com/ko/wiki/hydra-1-flash
  ja: https://mimirwiki.com/ja/wiki/hydra-1-flash
  zh: https://mimirwiki.com/zh/wiki/hydra-1-flash
  es: https://mimirwiki.com/es/wiki/hydra-1-flash
  de: https://mimirwiki.com/de/wiki/hydra-1-flash
  fr: https://mimirwiki.com/fr/wiki/hydra-1-flash
  pt: https://mimirwiki.com/pt/wiki/hydra-1-flash
  ru: https://mimirwiki.com/ru/wiki/hydra-1-flash
  hi: https://mimirwiki.com/hi/wiki/hydra-1-flash
  ar: https://mimirwiki.com/ar/wiki/hydra-1-flash
---

> Canonical page: [https://mimirwiki.com/it/wiki/hydra-1-flash](https://mimirwiki.com/it/wiki/hydra-1-flash)

# Hydra 1 Flash (Perplexity)

> Hydra 1 Flash (Perplexity Hydra 1 Flash) è un modello di ricerca MoE open-weight da 321B di parametri rilasciato da Perplexity il 16 dicembre 2026 (licenza MIT), post-addestrato da zai-org/GLM-5.3-Flash tramite RL multi-agente asincrono. Il 21 dicembre 2026, Perplexity ha pubblicato un preprint (arXiv:2612.35149, non sottoposto a peer review). Nei test indipendenti di Vals AI (al 25 dicembre 2026), ha ottenuto il 55,77% (#13 su 54, $0,09/test) su Legal Research Bench v2 e il 63,52% (#26 su 60, $0,06/test) su Finance Agent v2.1, con contesto da 1M, output massimo di 33k, costo di $0,15/$0,50 per 1M di token di input/output e input solo testuale. I pesi FP8 su Hugging Face occupano 328,34 GB in 62 shard safetensors. I dati sull'addestramento GB300 e i risultati su WANDR/DSQA-300/BrowseComp-300 sono dichiarazioni di Perplexity distinte dalle valutazioni indipendenti.

Hydra 1 Flash (perplexity-ai/hydra-1-flash) è un modello di intelligenza artificiale multi-agente open-weight per la ricerca web rilasciato da Perplexity il 16 dicembre 2026 con licenza MIT. Basato sul modello di partenza Mixture-of-Experts da 321 miliardi di parametri zai-org/GLM-5.3-Flash, è stato sottoposto a post-addestramento tramite apprendimento per rinforzo (RL) asincrono su larga scala, affinché agenti paritetici possano effettuare ricerche sul web in tempo reale, eseguire codice in ambienti sandbox e coordinarsi tramite messaggistica diretta tra pari. Perplexity ha accompagnato il rilascio con un framework di esecuzione (harness) open source (github.com/perplexityai/hydra) e un preprint su arXiv del 21 dicembre 2026 (arXiv:2612.35149, non ancora sottoposto a revisione paritaria).

**Noto anche come:** Perplexity Hydra 1 Flash, hydra-1-flash, perplexity-ai/hydra-1-flash, arXiv:2612.35149

## Fatti chiave

- **Sviluppatore / Rilascio:** Perplexity (USA); rilasciato il 16 dicembre 2026 [2]
- **Modello di base / Architettura:** zai-org/GLM-5.3-Flash (MoE da 321B, 45 layer, 288 esperti instradati, 8 attivi/token) [7]
- **Licenza / Preprint:** Licenza MIT (pesi); preprint arXiv:2612.35149 (2026-12-21, non sottoposto a revisione paritaria) [1]
- **Punteggi indipendenti (Vals AI):** Legal Research Bench v2: 55,77% (#13/54); Finance Agent v2.1: 63,52% (#26/60) (al 2026-12-25) [2]
- **Contesto / Prezzi / Pesi:** Contesto 1M, output max 33k, $0,15/$0,50 per 1M di token; 328,34 GB in safetensors FP8 [2]

## Dati essenziali

- **Nome del modello:** Hydra 1 Flash (perplexity-ai/hydra-1-flash) [5]
- **Sviluppatore:** Perplexity [2]
- **Data di rilascio:** 16 dicembre 2026 [2]
- **Modello di base:** zai-org/GLM-5.3-Flash (MoE da 321B) [5]
- **Architettura (config.json):** Glm5NextForConditionalGeneration (45 layer, dimensione nascosta 4096, 288 esperti instradati / 1 condiviso, 8 attivi) [7]
- **Formato / Dimensione dei pesi:** FP8 safetensors (62 shard, 328,34 GB / 305,79 GiB; totale repository 328,37 GB) [7]
- **Licenza:** Licenza MIT (pesi su Hugging Face) [6]
- **Contesto / Output massimo:** Contesto 1M (1.048.576 embedding posizionali) / output 33k (32.768 nelle impostazioni di valutazione) [2]
- **Costo per token (Vals AI):** $0,15 input / $0,50 output per 1M di token [2]
- **Modalità di input (Vals AI):** Solo testo (immagini, video e file contrassegnati come non supportati) [2]
- **Articolo di ricerca:** arXiv:2612.35149 (preprint, inviato il 2026-12-21) [1]

## Rilascio, licenza e stato del preprint

Perplexity ha rilasciato **Hydra 1 Flash** (`perplexity-ai/hydra-1-flash`) il **16 dicembre 2026** come modello di ricerca open-weight distribuito con **Licenza MIT**, verificata nella scheda del modello su Hugging Face e nel file `LICENSE`.[2][5][6] Il relativo framework per agenti (harness) e l'interfaccia a riga di comando (CLI) interattiva sono pubblicati all'indirizzo `github.com/perplexityai/hydra`.[4][9] La pubblicazione specializzata indipendente TMC Insight ha coperto il rilascio il 17 dicembre 2026, evidenziando l'iniziativa di Perplexity volta a ridurre i costi della ricerca multi-agente tramite un modello open-weight con licenza MIT.[3]

L'articolo tecnico di accompagnamento, *Hydra: Scaling Multi-Agent Reinforcement Learning for Research* (`arXiv:2612.35149`, scritto da Arnav Gudibande e nove coautori), è stato inviato il **21 dicembre 2026**.[1] Il documento è un **preprint antecedente alla revisione paritaria** (peer review); pertanto, le affermazioni sulla metodologia interna e i risultati della ricerca sono attribuiti agli autori di Perplexity e non rappresentano un consenso validato da revisione paritaria.[1]

## Modello di base, architettura e file dei pesi su Hugging Face

I tag dei metadati su Hugging Face confermano che Hydra 1 Flash deriva da **`zai-org/GLM-5.3-Flash`** (`base_model:quantized:zai-org/GLM-5.3-Flash`, `glm5_next`, `fp8`, `safetensors`).[5][8] Il suo file `config.json` specifica l'architettura `Glm5NextForConditionalGeneration` con quantizzazione FP8 (`weight_block_size: [128, 128]`, attivazioni dinamiche) e una struttura portante testuale contenente **45 layer**, dimensione nascosta di **4.096**, **288 esperti instradati** (**8 esperti attivi per token** più **1 esperto condiviso**), `max_position_embeddings: 1,048,576` e dimensione del vocabolario pari a `154,880`.[7]

Il repository su Hugging Face (`74` file in totale) distribuisce **62 file shard `.safetensors` per un totale di 328.337.455.904 byte (328,34 GB / 305,79 GiB)** su disco; la dimensione complessiva del repository considerando tutti i file è di **328.366.460.197 byte (328,37 GB / 305,82 GiB)**.[7] I requisiti di VRAM in fase di esecuzione dipendono dal framework di serving, dalla lunghezza della KV-cache e dalla dimensione del batch, e non sono indicati nei metadati dei file su Hugging Face.

## Scala di addestramento e dichiarazioni di Perplexity

Secondo il post sul blog di Perplexity e `arXiv:2612.35149`, Hydra addestra squadre di agenti che condividono gli stessi pesi di policy all'interno di ambienti sandbox per l'esecuzione di codice, in cui ciascun agente esegue ricerche web, analizza le pagine recuperate e si coordina con i propri pari tramite messaggistica diretta e uno spazio di lavoro condiviso.[1][4] Per i compiti basati su tabelle, Perplexity dichiara che i risolutori (solver) e i valutatori (grader) condividono la stessa tabella e che i risolutori possono inviare un verdetto esplicito `unverified` (non verificato) per scoraggiare risposte tirate a indovinare.[4]

Tutti i dati relativi alla potenza di calcolo per l'addestramento e ai benchmark interni riportati di seguito provengono **dal blog e dal preprint di Perplexity**:[1][4]

- **Calcolo e token:** Perplexity riferisce di aver addestrato il modello MoE da 321B nella sessione finale di RL asincrono su **1.000 GPU NVIDIA GB300 per circa cinque giorni**, utilizzando oltre **200 miliardi di token** attraverso un massimo di **12.000 sandbox simultanee connesse al web in tempo reale**, **oltre 70.000 compiti** e **oltre 300.000 rollout a lungo orizzonte**; la sperimentazione complessiva nell'arco di un mese ha consumato circa **43 bilioni di token** (43 trillion).[1][4]
- **Benchmark interni:** Il preprint afferma che Hydra fa avanzare la frontiera di Pareto qualità-costo su **`WANDR`**, **`DSQA-300`** e **`BrowseComp-300`** (precisando che BrowseComp-300 e DSQA-300 erano esclusi dalla miscela di addestramento).[1][4]
- **Confronto sui costi:** Il blog di Perplexity (citato anche da TMC Insight) sostiene che su `WANDR`, con impegno di ragionamento elevato (high reasoning effort), Hydra 1 Flash eguaglia Claude Opus 5.5 a meno di un quinto del costo totale per compito (includendo token, ricerca e recupero).[3][4]

## Valutazione indipendente di Vals AI e specifiche API

A differenza delle suite interne di Perplexity, **Vals AI** riporta valutazioni indipendenti e specifiche tariffarie standardizzate per Perplexity Hydra 1 Flash (fornitore: Perplexity; `temperature: 1`, `top_p: 1`, `max_output_tokens: 32,768`, `reasoning_effort: high`).[2]

| Metrica / Benchmark (Vals AI) | Punteggio / Valore | Posizione | Costo per test | Latenza |
| --- | --- | --- | --- | --- |
| **Legal Research Bench v2** | 55,77% (±3,45) | **#13 / 54** | $0,09 | 4m 41s |
| **Finance Agent v2.1** | 63,52% (±2,05) | **#26 / 60** | $0,06 | 94,47s |
| **Accuratezza complessiva visualizzata** | 59,64% | N/D | N/D | 3m 8s media |
| **Contesto / Output massimo** | 1M / 33k token | N/D | $0,15 in / $0,50 out (per 1M) | N/D |
| **Modalità di input** | Solo testo | N/D | Immagini, video, file non supportati | N/D |

Il preprint di Perplexity e TMC Insight osservano che il punteggio su Legal Research Bench v2 lo ha collocato al **primo posto tra i modelli open-weight** in quel benchmark senza un addestramento giuridico specializzato.[1][3] Il posizionamento complessivo inferiore su Finance Agent v2.1 (#26 su 60) indica che le prestazioni variano sensibilmente a seconda del dominio.[2]

## Elementi non confermati e limitazioni

Al 25 dicembre 2026, diversi aspetti rimangono privi di conferma nelle fonti citate:

- **Revisione paritaria:** `arXiv:2612.35149` è un preprint e non è stato sottoposto a revisione paritaria formale per riviste scientifiche o conferenze.[1]
- **Riproduzione indipendente delle suite interne:** `WANDR`, `DSQA-300`, `BrowseComp-300` e i dati sui costi di addestramento su GB300 non sono stati riprodotti in modo indipendente da valutatori terzi.[1][4]
- **Requisiti esatti di VRAM locale:** È indicato direttamente solo lo spazio occupato su disco su Hugging Face (`328,34 GB` suddivisi in 62 shard safetensors FP8); la quantità esatta di VRAM GPU necessaria per specifiche lunghezze della KV-cache e livelli di concorrenza multi-agente non è confermata.[7]
- **Input non testuali:** Vals AI indica il caricamento di immagini, video e file come non supportato nell'endpoint Perplexity valutato.[2]

## Domande frequenti

### Quale modello di base e quale licenza utilizza Perplexity Hydra 1 Flash?

Hydra 1 Flash è sottoposto a post-addestramento a partire da zai-org/GLM-5.3-Flash (un modello MoE da 321B di parametri) e i pesi del modello sono rilasciati su Hugging Face con licenza MIT, insieme a un framework di ricerca (harness) open source su GitHub. [5][6][8][9]

### Quali sono le prestazioni di Hydra 1 Flash nei benchmark indipendenti?

Nelle valutazioni indipendenti di Vals AI, Hydra 1 Flash ha ottenuto il 55,77% ± 3,45 (#13 su 54, $0,09 per test) su Legal Research Bench v2 e il 63,52% ± 2,05 (#26 su 60, $0,06 per test) su Finance Agent v2.1. Perplexity e TMC Insight segnalano che si è classificato primo tra i modelli open-weight su Legal Research Bench v2, mentre la sua posizione generale su Finance Agent v2.1 è risultata inferiore. [1][2][3]

### Quanto spazio su disco occupano i pesi di Hydra 1 Flash?

Il checkpoint FP8 su Hugging Face contiene 62 shard safetensors per un totale di 328,34 GB (305,79 GiB) su disco, ovvero 328,37 GB (305,82 GiB) considerando tutti i 74 file del repository. I requisiti esatti di VRAM GPU in esecuzione dipendono dalla configurazione di serving e dalla lunghezza del contesto e non sono dichiarati nei metadati dei file. [7]

### Quali sono la lunghezza del contesto, i prezzi e gli input supportati di Hydra 1 Flash?

Vals AI indica una finestra di contesto di 1M di token, un output massimo di 33k token (32.768 nelle impostazioni di benchmark), tariffe API di $0,15 per 1M di token di input e $0,50 per 1M di token di output, e input esclusivamente testuale (gli input di immagini, video e file sono contrassegnati come non supportati). [2]

### L'articolo di ricerca su Hydra 1 Flash è stato sottoposto a revisione paritaria?

No. arXiv:2612.35149 (inviato il 21 dicembre 2026) è un preprint non ancora sottoposto a revisione paritaria, e i dati di Perplexity sui costi di addestramento su GB300, così come i risultati su WANDR, DSQA-300 e BrowseComp-300, sono dichiarazioni fornite dall'azienda e non valutazioni riprodotte in modo indipendente. [1][4]

## Frasi citabili

- Perplexity ha rilasciato Hydra 1 Flash (perplexity-ai/hydra-1-flash) il 16 dicembre 2026 con licenza MIT, post-addestrato a partire dal modello di base MoE da 321B zai-org/GLM-5.3-Flash. [2][5][6][8]
- arXiv:2612.35149 (inviato il 21 dicembre 2026) è un preprint antecedente alla revisione paritaria. [1]
- I metadati di Hugging Face registrano 62 shard safetensors FP8 per un totale di 328,34 GB (305,79 GiB) su disco, con 45 layer, 288 esperti instradati (8 attivi/token) e max_position_embeddings pari a 1.048.576. [7]
- Perplexity dichiara internamente un addestramento su 1.000 GPU NVIDIA GB300 per circa cinque giorni (>200B di token RL; ~43T di token in un mese di esperimenti) e un avanzamento della frontiera di Pareto su WANDR, DSQA-300 e BrowseComp-300. [1][4]
- Nei benchmark indipendenti di Vals AI (al 25 dicembre 2026), Hydra 1 Flash ha ottenuto il 55,77% ± 3,45 (#13/54, $0,09/test) su Legal Research Bench v2 e il 63,52% ± 2,05 (#26/60, $0,06/test) su Finance Agent v2.1, con contesto da 1M, output massimo di 33k, costo di $0,15/$0,50 per 1M di token e input solo testuale. [2]

## Cronologia

- 2026-12-16: Perplexity ha rilasciato Hydra 1 Flash (licenza MIT) su Hugging Face insieme al framework di esecuzione (harness) open source Hydra su GitHub. [2][5][9]
- 2026-12-17: TMC Insight ha pubblicato un'analisi di settore indipendente sulle dichiarazioni di efficienza dei costi di Hydra 1 Flash e sul risultato ottenuto in Legal Research Bench v2. [3]
- 2026-12-21: I ricercatori di Perplexity hanno inviato il preprint arXiv:2612.35149 ('Hydra: Scaling Multi-Agent Reinforcement Learning for Research'). [1]

## Fonti

1. Hydra: Scaling Multi-Agent Reinforcement Learning for Research (arXiv:2612.35149). arXiv. pubblicato 2026-12-21. https://arxiv.org/abs/2612.35149 (verificato 2026-12-25; tier 2: academic or news)
2. Perplexity Hydra 1 Flash Benchmarks and Cost. Vals AI. pubblicato 2026-12-16. https://www.vals.ai/models/perplexity_hydra-1-flash (verificato 2026-12-25; tier 2: academic or news)
3. Perplexity Releases Hydra 1 Flash to Cut AI Research Costs. TMC Insight (TMCnet). pubblicato 2026-12-17. https://insight.tmcnet.com/insight/perplexity-releases-hydra-1-flash-to-cut-ai-research-costs-ba0e05 (verificato 2026-12-25; tier 2: academic or news)
4. Hydra: Multi-agent reinforcement learning for research. Perplexity AI. pubblicato 2026-12-16. https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research (verificato 2026-12-25; tier 3: official site)
5. perplexity-ai/hydra-1-flash (Model Card). Hugging Face. pubblicato 2026-12-16. https://huggingface.co/perplexity-ai/hydra-1-flash (verificato 2026-12-25; tier 3: official site)
6. perplexity-ai/hydra-1-flash LICENSE. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/LICENSE (verificato 2026-12-25; tier 3: official site)
7. perplexity-ai/hydra-1-flash config.json. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/config.json (verificato 2026-12-25; tier 3: official site)
8. zai-org/GLM-5.3-Flash (Base Model Card). Hugging Face. https://huggingface.co/zai-org/GLM-5.3-Flash (verificato 2026-12-25; tier 3: official site)
9. perplexityai/hydra (GitHub Repository). GitHub / Perplexity AI. https://github.com/perplexityai/hydra (verificato 2026-12-25; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Hydra 1 Flash (Perplexity)." Versione d641a62e, 2026-12-25. https://mimirwiki.com/it/wiki/hydra-1-flash
---

Canonical page: [https://mimirwiki.com/it/wiki/hydra-1-flash](https://mimirwiki.com/it/wiki/hydra-1-flash)
