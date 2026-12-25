---
title: "INTELLECT-4"
subtitle: "Modello linguistico ricorsivo da 284 miliardi di parametri (13 miliardi attivi) con licenza MIT rilasciato da Prime Intellect"
canonical_url: https://mimirwiki.com/it/wiki/intellect-4
language: it
page_class: entity
revision_sha256: 8d7903cb3805c6c663f9c5b4cb32362662b140333bb54b9d234153b999f68069
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/intellect-4.md
  txt: https://mimirwiki.com/it/wiki/intellect-4.txt
  json: https://mimirwiki.com/it/wiki/intellect-4.json
  jsonld: https://mimirwiki.com/it/wiki/intellect-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/intellect-4
  ko: https://mimirwiki.com/ko/wiki/intellect-4
  ja: https://mimirwiki.com/ja/wiki/intellect-4
  zh: https://mimirwiki.com/zh/wiki/intellect-4
  es: https://mimirwiki.com/es/wiki/intellect-4
  de: https://mimirwiki.com/de/wiki/intellect-4
  fr: https://mimirwiki.com/fr/wiki/intellect-4
  pt: https://mimirwiki.com/pt/wiki/intellect-4
  ru: https://mimirwiki.com/ru/wiki/intellect-4
  hi: https://mimirwiki.com/hi/wiki/intellect-4
  ar: https://mimirwiki.com/ar/wiki/intellect-4
---

> Canonical page: [https://mimirwiki.com/it/wiki/intellect-4](https://mimirwiki.com/it/wiki/intellect-4)

# INTELLECT-4

> INTELLECT-4 è un modello MoE esclusivamente testuale da 284 miliardi di parametri (13 miliardi attivi) con licenza MIT, rilasciato il 18 dicembre 2026 da Prime Intellect per attività agentiche di lunga durata, dotato di una finestra di contesto da 1 milione di token, pesi in MXFP8 e tre livelli di sforzo di ragionamento (low, high, max). Nella tabella di valutazione su 14 benchmark pubblicata da Prime Intellect stessa (utilizzando harness differenti per ciascun modello), INTELLECT-4 ottiene una media complessiva del 54,3% e risulta primo in 7 righe (incluso un pareggio), ma registra una media del 43,2% nella programmazione, dietro a Inkling 2 Small (45,8%) e GLM-5.3 Flash (45,0%).

INTELLECT-4 (scritto anche PrimeIntellect/INTELLECT-4) è un modello linguistico ricorsivo (RLM, Recursive Language Model) di tipo Mixture-of-Experts (MoE) da 284 miliardi di parametri, con 13 miliardi di parametri attivi per token e una finestra di contesto da 1 milione di token, rilasciato da Prime Intellect il 18 dicembre 2026 sotto licenza MIT. Sottoposto a post-addestramento a partire da DeepSeek-V4-Flash-Base sullo stack Model Factory di Prime Intellect, INTELLECT-4 supporta esclusivamente testo, è distribuito principalmente in precisione MXFP8 ed è co-progettato con l'infrastruttura di esecuzione (harness) Prime Agent per scrivere ed eseguire codice Python in un kernel persistente, invocare strumenti tramite codice, compattare il proprio contesto e delegare sotto-attività a sub-agenti. Il relativo rapporto tecnico (arXiv:2612.35428) è stato inviato il 21 dicembre 2026 e aggiornato alla versione v2 il 22 dicembre 2026.

**Noto anche come:** PrimeIntellect/INTELLECT-4, arXiv:2612.35428, 인텔렉트-4

## Fatti chiave

- **Date di rilascio / rapporto:** Modello rilasciato il 2026-12-18; arXiv:2612.35428 v1 2026-12-21, v2 2026-12-22 [3]
- **Architettura / Scala:** MoE da 284B totali, 13B attivi; contesto da 1M di token; solo testo; MXFP8 [2]
- **Modello di base / Licenza:** DeepSeek-V4-Flash-Base; licenza MIT [2]
- **Ciclo di addestramento RL:** 1.130 passaggi in 9,5 giorni su 456 GPU B200 (>5 milioni di rollout) [1]
- **Media complessiva / Programmazione:** 54,3% complessiva (primo in 7/14 righe, 1 pareggio); 43,2% programmazione (autodichiarata, harness misti) (al 2026-12-18) [1]

## Dati essenziali

- **Sviluppatore:** Prime Intellect [1]
- **Data di rilascio del modello:** 2026-12-18 [1]
- **Rapporto tecnico:** arXiv:2612.35428 (v1 2026-12-21, v2 2026-12-22; 53 pagine) [3]
- **Architettura:** Mixture-of-Experts (DeepSeek-V4-Flash) [2]
- **Parametri:** 284B totali / 13B attivi per token [2]
- **Modello di base:** deepseek-ai/DeepSeek-V4-Flash-Base [8]
- **Finestra di contesto / Modalità:** 1M di token / Solo testo [2]
- **Precisione / Pesi:** MXFP8 (collegato anche un repository BF16 separato) [2]
- **Livelli di ragionamento:** low, high, max (predefinito: max) [2]
- **Licenza:** MIT [2]
- **Serving (vLLM):** Previsto in vLLM 0.37.0 (in precedenza richiesta una nightly build) (al 2026-12-25) [2]

## Panoramica, date e specifiche tecniche di INTELLECT-4

Prime Intellect ha rilasciato INTELLECT-4 il 18 dicembre 2026 sul proprio blog e su Hugging Face (`PrimeIntellect/INTELLECT-4`), pubblicando successivamente il rapporto tecnico di 53 pagine `INTELLECT-4: Technical Report` (`arXiv:2612.35428`), con la versione 1 inviata il 21 dicembre 2026 e la versione 2 revisionata il 22 dicembre 2026.[1][2][3] Il modello è stato sottoposto a post-addestramento a partire da `deepseek-ai/DeepSeek-V4-Flash-Base`, un checkpoint di base pubblicato per la prima volta su Hugging Face il 22 aprile 2026, ed è distinto da altre versioni della famiglia DeepSeek come DeepSeek-V4-Flash-0731 (il modello di confronto che condivide lo stesso checkpoint di base).[2][8]

Secondo la scheda ufficiale del modello (model card), INTELLECT-4 utilizza un'architettura Mixture-of-Experts con 284 miliardi di parametri totali e 13 miliardi di parametri attivi per token, supporta una finestra di contesto da 1 milione di token, accetta input esclusivamente testuali ed è distribuito sotto licenza MIT.[2] I pesi sono pubblicati in precisione MXFP8, con un repository BF16 separato (`PrimeIntellect/INTELLECT-4-BF16`) collegato dalla scheda del modello; inoltre, il sistema supporta tre modalità di sforzo di ragionamento: `low`, `high` e `max` (con `max` come impostazione predefinita).[2] INTELLECT-4 omette un template di chat Jinja e richiede invece la libreria personalizzata `renderers` di Prime Intellect per costruire i prompt e analizzare le chiamate agli strumenti e le tracce di ragionamento.[2]

## Ricetta di addestramento e architettura del modello linguistico ricorsivo

INTELLECT-4 è stato addestrato nativamente come modello linguistico ricorsivo (RLM) co-progettato con l'harness Prime Agent.[1][2] Invece di basarsi unicamente su cicli di turni in testo semplice, il modello opera all'interno di un kernel Python REPL persistente in cui tratta il contesto come variabili, invoca strumenti in modo programmatico dal codice, compatta il proprio contesto per proseguire oltre la finestra di contesto nominale e genera sub-agenti per le sotto-attività.[1][2][6]

Prime Intellect riferisce di aver eseguito l'intera pipeline di post-addestramento sulla propria piattaforma Model Factory, combinando generazione dei dati, fine-tuning supervisionato (SFT), apprendimento per rinforzo (RL) asincrono e valutazione.[1] Data Factory ha prodotto 5,2 milioni di sequenze SFT e circa 21.400 compiti RL nei settori dell'ingegneria del software, delle operazioni da terminale, del lavoro cognitivo aziendale (enterprise knowledge work) e della scienza.[1] L'apprendimento per rinforzo asincrono è stato eseguito per 1.130 passaggi nell'arco di 9,5 giorni su 456 GPU NVIDIA B200, generando oltre 5 milioni di rollout con più di 20.000 rollout simultanei e oltre 60.000 microVM isolate di Prime Sandboxes attive nei momenti di picco, poiché i singoli rollout possono durare fino a 48 ore.[1][3] Tutti e tre i livelli di sforzo di ragionamento sono stati addestrati in un unico ciclo RL; sul benchmark DeepSWE durante la fase RL, il livello `max` è salito dal 38,0% al 56,6% (media degli ultimi cinque checkpoint), mentre il livello `low` ha concluso al di sopra del punteggio iniziale di `max` utilizzando il 33% di token in meno.[1]

## Risultati dei benchmark e avvertenze sulla valutazione

Tutti i dati dei benchmark riportati di seguito sono i numeri pubblicati direttamente da Prime Intellect nel post sul blog del 18 dicembre 2026, nella scheda del modello e nel rapporto tecnico, relativi a 14 suite agentiche.[1][2][3] Il confronto non ha mantenuto costanti gli harness degli agenti: Prime Intellect ha valutato INTELLECT-4 in Prime Agent, GLM-5.3 Flash in Claude Code, DeepSeek-V4-Flash-0731 in DeepSeek Harness, e Inkling 2 e Beam 1.0 in Pi, riportando per ciascuna cella il valore più alto tra un punteggio già pubblicato e la valutazione condotta da Prime Intellect stessa.[1][2]

| Benchmark | INTELLECT-4 (13B/284B) | GLM-5.3 Flash (18B/320B) | DS-V4-Flash-0731 (13B/284B) | Inkling 2 Small (17B/594B) | Inkling 2 Mini (3.4B/26.4B) | Beam 1.0 (23.4B/501B) |
| --- | --- | --- | --- | --- | --- | --- |
| DeepSWE 1.1 | 58.0 | 63.7 | 54.4 | **72.1** | 48.2 | 44.4 |
| SWE-sweep | **2.35** | 0.76 | 0.47 | 2.24 | 0.54 | 0.47 |
| ProgramBench (alm. res.) | **16.5** | 16.0 | 6.5 | 14.5 | 1.0 | 2.0 |
| Terminal-Bench 2.1 | 81.0 | **84.3** | 82.7 | 81.3 | 71.6 | 80.2 |
| AutomationBench v1.0.6 | **74.5** | 70.0 | 65.3 | 64.1 | 60.0 | 64.9 |
| PI-AutomationBench | **89.5** | 87.6 | 86.9 | 85.8 | 83.9 | 82.8 |
| EnterpriseOps-Gym | 45.0 | 39.9 | 42.7 | **46.8** | 42.0 | 43.3 |
| APEX-Agents 1.1 (pass@1) | **64.3** | 52.8 | 55.3 | 56.2 | 51.9 | 48.8 |
| GDP.pdf 1.0 | 16.3 | 15.4 | 11.0 | **25.2** | 10.5 | 11.6 |
| PI-OfficeQA v2 | **76.3** | 73.1 | 70.8 | **76.3** | 49.0 | 58.7 |
| HLE-Diamond (text only) | **68.3** | 42.9 | 63.9 | 64.3 | 42.9 | 40.3 |
| RuneScapeBench (30m log-skill) | 5.19 | 3.83 | 4.20 | 5.01 | 3.93 | **5.26** |
| FutureSim (Brier Skill) | 0.117 | 0.111 | 0.074 | **0.126** | 0.024 | 0.111 |
| GameDevBench | 58.1 | **60.4** | 44.7 | 58.9 | 33.9 | 45.9 |

Complessivamente, Prime Intellect riporta una media non ponderata del 54,3% per INTELLECT-4, davanti a Inkling 2 Small (54,0%), GLM-5.3 Flash (49,3%), DeepSeek-V4-Flash-0731 (48,0%), Beam 1.0 (45,3%) e Inkling 2 Mini (40,9%), con INTELLECT-4 in testa in 7 delle 14 righe (sei in solitaria e un pareggio con Inkling 2 Small su PI-OfficeQA v2 a 76,3) e superiore a DeepSeek-V4-Flash-0731 (basato sullo stesso modello di partenza) in 13 delle 14 suite.[1][2][3] Nella medesima suddivisione per categorie, tuttavia, INTELLECT-4 registra una media nella programmazione del 43,2%, posizionandosi dietro sia a Inkling 2 Small (45,8%) sia a GLM-5.3 Flash (45,0%), mentre guida la categoria del lavoro cognitivo (knowledge work) al 62,0% contro il 59,8% di Inkling 2 Small.[1] La scheda del modello precisa che PI-AutomationBench e PI-OfficeQA v2 sono varianti verificate internamente da Prime Intellect con specifiche dei compiti corrette, e che su GDP.pdf il modello esclusivamente testuale legge il testo estratto tramite LiteParse.[2] Una revisione indipendente condotta da P.K. Sharma il 19 dicembre 2026 ha calcolato che il divario complessivo non arrotondato rispetto a Inkling 2 Small è di 0,35 punti (il che significa che uno scostamento di 4,9 punti su una singola riga potrebbe invertire il primato) e ha segnalato che né Artificial Analysis né Vals Index includevano INTELLECT-4 in quel momento.[7]

## Stack open source e requisiti di serving con vLLM

Accanto ai pesi del modello, Prime Intellect elenca cinque repository open source associati a INTELLECT-4: `prime-rl`, `verifiers`, `prime-agent`, `nano-rlm` e `renderers`.[2] Il repository `prime-rl` (Apache 2.0) fornisce un'infrastruttura asincrona per RL e SFT che supporta FSDP2, vLLM, parallelismo degli esperti e del contesto, addestramento in FP8/MXFP8/NVFP4 e una ricetta `intellect-4`.[4] La libreria `verifiers` gestisce gli ambienti RL e le valutazioni collegate all'Environments Hub di Prime Intellect e a `prime-rl`.[5] `prime-agent` (licenza MIT) implementa l'harness Python REPL persistente con sub-agenti tramite `rlm.spawn(...)`, continuità basata su demone, aggiornamenti continui dello stato dell'harness con `/refine`, e le modalità `/goal` e `/autonomous`; la relativa documentazione avverte che i suoi processi worker e kernel non costituiscono una sandbox di sicurezza, poiché il codice Python e i comandi shell generati dal modello vengono eseguiti con i permessi dell'utente.[6]

Per il self-hosting, la scheda del modello specifica il serving tramite vLLM utilizzando i flag `--tokenizer-mode intellect4`, `--reasoning-parser intellect4`, `--tool-call-parser intellect4` e `--enable-auto-tool-choice`, oltre a un esempio che impiega `--tensor-parallel-size 4` e `--kv-cache-dtype fp8`.[2] Il supporto risiede sul ramo `main` di vLLM ed è previsto nella versione `0.37.0` di vLLM; fino al rilascio di tale versione, gli utenti devono installare una nightly build di vLLM.[2] Prime Intellect raccomanda parametri di campionamento con temperatura `1.0` e top-p `0.95`.[2] Secondo il post di annuncio sul blog, INTELLECT-4 è accessibile anche tramite Prime Inference e OpenRouter.[1]

## Dettagli non confermati e ambito di copertura

Al 25 dicembre 2026, nelle fonti citate non risultano confermate riproduzioni indipendenti di terze parti dei punteggi sui 14 benchmark di INTELLECT-4, risultati di valutazione in lingua coreana, né i budget computazionali completi per la fase SFT o i costi di addestramento in dollari.[1][2][3][7] La scheda ufficiale del modello osserva che l'elenco completo delle lingue supportate oltre all'inglese deve ancora essere finalizzato, e Prime Intellect non ha rilasciato i 5,2 milioni di sequenze SFT né i circa 21.400 compiti RL generati da Data Factory.[1][2] Nella tabella pubblica di rilascio non è stabilito se tutti i modelli concorrenti otterrebbero punteggi diversi all'interno di Prime Agent, né come INTELLECT-4 si comporti rispetto ai rivali utilizzando un singolo harness standardizzato su tutte le 14 suite.[1][2][3]

## Domande frequenti

### Che cos'è INTELLECT-4 e quando è stato rilasciato?

INTELLECT-4 è un modello linguistico ricorsivo da 284 miliardi di parametri (13 miliardi attivi) con licenza MIT, rilasciato da Prime Intellect il 18 dicembre 2026. Il relativo rapporto tecnico (arXiv:2612.35428) è stato inviato il 21 dicembre 2026 e aggiornato alla versione v2 il 22 dicembre 2026. [1][2][3]

### Quali sono il numero di parametri, la finestra di contesto e il modello di base di INTELLECT-4?

INTELLECT-4 conta 284 miliardi di parametri totali con 13 miliardi attivi per token in un'architettura Mixture-of-Experts, una finestra di contesto da 1 milione di token, input esclusivamente testuale, pesi in formato MXFP8 (oltre a un repository BF16 collegato) e tre modalità di sforzo di ragionamento (low, high e max). È sottoposto a post-addestramento a partire da deepseek-ai/DeepSeek-V4-Flash-Base. [2][8]

### INTELLECT-4 è superiore a Inkling 2 Small e GLM-5.3 Flash?

Nella tabella su 14 benchmark pubblicata da Prime Intellect (utilizzando harness differenti per ciascun modello), INTELLECT-4 si classifica al primo posto complessivo con il 54,3%, davanti a Inkling 2 Small (54,0%) e GLM-5.3 Flash (49,3%), primeggiando in 7 delle 14 righe incluso un pareggio. Tuttavia, nei benchmark di programmazione INTELLECT-4 ottiene una media del 43,2%, dietro sia a Inkling 2 Small (45,8%) sia a GLM-5.3 Flash (45,0%), e non sono state confermate riproduzioni indipendenti dei benchmark. [1][2][7]

### Come si esegue INTELLECT-4 in locale con vLLM?

Il self-hosting di INTELLECT-4 richiede vLLM con i flag intellect4 per la modalità del tokenizzatore, il parser di ragionamento e il parser delle chiamate agli strumenti; il supporto è previsto in vLLM 0.37.0 (richiedendo in precedenza una nightly build di vLLM). La scheda del modello utilizza un parallelismo tensoriale a 4 vie, cache KV in FP8 e impostazioni di campionamento consigliate con temperatura 1.0 e top-p 0.95. [2]

### Quali strumenti open source ha rilasciato Prime Intellect insieme a INTELLECT-4?

Prime Intellect affianca ai pesi del modello con licenza MIT i repository prime-rl (framework asincrono RL/SFT sotto licenza Apache 2.0), verifiers (libreria di ambienti RL), prime-agent (harness RLM con licenza MIT), nano-rlm e renderers. Il dataset di addestramento vero e proprio non risulta rilasciato. [1][2][4][5][6]

### Come è stato addestrato INTELLECT-4?

INTELLECT-4 è stato sottoposto a fine-tuning supervisionato su 5,2 milioni di sequenze generate da Data Factory, seguito da apprendimento per rinforzo asincrono per 1.130 passaggi in 9,5 giorni su 456 GPU B200. Il ciclo RL ha elaborato circa 21.400 compiti e generato oltre 5 milioni di rollout su un massimo di oltre 60.000 microVM isolate. [1][3]

## Frasi citabili

- Prime Intellect ha rilasciato INTELLECT-4 il 18 dicembre 2026 sotto licenza MIT e ha inviato il rapporto tecnico arXiv:2612.35428 il 21 dicembre 2026 (revisionato alla v2 il 22 dicembre 2026). [1][2][3]
- INTELLECT-4 è un modello Mixture-of-Experts esclusivamente testuale con 284 miliardi di parametri totali e 13 miliardi attivi, una finestra di contesto da 1 milione di token, pesi MXFP8 e impostazioni di sforzo di ragionamento low, high e max, sottoposto a post-addestramento a partire da DeepSeek-V4-Flash-Base. [2][8]
- L'apprendimento per rinforzo asincrono per INTELLECT-4 è stato eseguito per 1.130 passaggi nell'arco di 9,5 giorni su 456 GPU NVIDIA B200 con oltre 5 milioni di rollout. [1][3]
- Nel confronto su 14 benchmark autopubblicato da Prime Intellect utilizzando harness diversi per ciascun modello, INTELLECT-4 registra una media complessiva del 54,3% (primeggiando in 7 delle 14 righe incluso un pareggio a 76,3 su PI-OfficeQA v2) e del 62,0% nel lavoro cognitivo (knowledge work). [1][2][3]
- Nella stessa analisi dei benchmark di Prime Intellect, INTELLECT-4 registra una media del 43,2% nei benchmark di programmazione, posizionandosi dietro a Inkling 2 Small (45,8%) e GLM-5.3 Flash (45,0%). [1]
- Il self-hosting di INTELLECT-4 con vLLM richiede la modalità tokenizzatore, il parser di ragionamento e il parser delle chiamate agli strumenti impostati su intellect4; il supporto è previsto in vLLM 0.37.0, con la necessità di una nightly build prima di tale rilascio. [2]

## Cronologia

- 2026-04-22: Il checkpoint DeepSeek-V4-Flash-Base viene pubblicato su Hugging Face da deepseek-ai. [8]
- 2026-12-18: Prime Intellect rilascia i pesi del modello INTELLECT-4 (licenza MIT) insieme al post di annuncio sul proprio blog. [1][2]
- 2026-12-21: Prime Intellect invia INTELLECT-4: Technical Report (arXiv:2612.35428 v1). [3]
- 2026-12-22: INTELLECT-4: Technical Report viene aggiornato alla versione 2 (arXiv:2612.35428v2). [3]

## Fonti

1. INTELLECT-4. Prime Intellect. pubblicato 2026-12-18. https://www.primeintellect.ai/blog/intellect-4 (verificato 2026-12-25; tier 3: official site)
2. PrimeIntellect/INTELLECT-4 · Hugging Face. Prime Intellect (Hugging Face). pubblicato 2026-12-18. https://huggingface.co/PrimeIntellect/INTELLECT-4 (verificato 2026-12-25; tier 3: official site)
3. [2612.35428] INTELLECT-4: Technical Report. arXiv. pubblicato 2026-12-21. https://arxiv.org/abs/2612.35428 (verificato 2026-12-25; tier 2: academic or news)
4. GitHub - PrimeIntellect-ai/prime-rl: Agentic RL Training at Scale. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-rl (verificato 2026-12-25; tier 3: official site)
5. GitHub - PrimeIntellect-ai/verifiers: Our library for RL environments and evaluations. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/verifiers (verificato 2026-12-25; tier 3: official site)
6. GitHub - PrimeIntellect-ai/prime-agent: A self-improving RLM agent for general and long-running work. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-agent (verificato 2026-12-25; tier 3: official site)
7. Prime Intellect: INTELLECT-4 leads 7 of 14 rows of its own table | P.K. Sharma. P.K. Sharma. pubblicato 2026-12-19. https://www.pk-sharma.com/briefing/prime-intellect-says-intellect-4-284b-open-model-leads-7-of-14-rows-of-its-own-table-one-a-tie (verificato 2026-12-25; tier 2: academic or news)
8. deepseek-ai/DeepSeek-V4-Flash-Base · Hugging Face. DeepSeek (Hugging Face). pubblicato 2026-04-22. https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Base (verificato 2026-12-25; tier 3: official site)

## Cita questa pagina

Mimirwiki. "INTELLECT-4." Versione 8d7903cb, 2026-12-25. https://mimirwiki.com/it/wiki/intellect-4
---

Canonical page: [https://mimirwiki.com/it/wiki/intellect-4](https://mimirwiki.com/it/wiki/intellect-4)
