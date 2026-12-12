---
title: "Tinker Serving"
subtitle: "Servizio di inferenza serverless gestito da Thinking Machines Lab per i modelli personalizzati tramite fine-tuning su Tinker"
canonical_url: https://mimirwiki.com/it/wiki/tinker-serving
language: it
page_class: entity
revision_sha256: 76f2637f7ce23a6cdd881e221487f3b4d42aa438a1af1ad01c12cc450a0432ed
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/tinker-serving.md
  txt: https://mimirwiki.com/it/wiki/tinker-serving.txt
  json: https://mimirwiki.com/it/wiki/tinker-serving.json
  jsonld: https://mimirwiki.com/it/wiki/tinker-serving.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinker-serving
  ko: https://mimirwiki.com/ko/wiki/tinker-serving
  ja: https://mimirwiki.com/ja/wiki/tinker-serving
  zh: https://mimirwiki.com/zh/wiki/tinker-serving
  es: https://mimirwiki.com/es/wiki/tinker-serving
  de: https://mimirwiki.com/de/wiki/tinker-serving
  fr: https://mimirwiki.com/fr/wiki/tinker-serving
  pt: https://mimirwiki.com/pt/wiki/tinker-serving
  ru: https://mimirwiki.com/ru/wiki/tinker-serving
  hi: https://mimirwiki.com/hi/wiki/tinker-serving
  ar: https://mimirwiki.com/ar/wiki/tinker-serving
---

> Canonical page: [https://mimirwiki.com/it/wiki/tinker-serving](https://mimirwiki.com/it/wiki/tinker-serving)

# Tinker Serving

> Tinker Serving è il servizio di inferenza gestito di Thinking Machines Lab per l’uso in produzione di modelli personalizzati su Tinker, disponibile in beta pubblica dal 9 dicembre 2026. Usa endpoint statunitensi con capacità predisposta in anticipo e isolata dai picchi di addestramento. Supporta API compatibili con OpenAI e Anthropic e un Inference SDK di basso livello con streaming. Al lancio supportava sette modelli con una finestra di contesto di 256K e puntava a una disponibilità di almeno il 99,9% durante la beta.

Tinker Serving è un servizio di inferenza serverless gestito, lanciato in beta pubblica da Thinking Machines Lab il 9 dicembre 2026 per eseguire inferenze con modelli personalizzati tramite fine-tuning sulla piattaforma Tinker. Consente agli sviluppatori di indirizzare le richieste di produzione ai checkpoint LoRA salvati tramite endpoint dedicati, senza esportare i pesi dei modelli né gestire l’infrastruttura di distribuzione.

**Noto anche come:** Tinker Serving (beta pubblica)

## Fatti chiave

- **Sviluppatore:** Thinking Machines Lab [1]
- **Lancio della beta pubblica:** 2026-12-09 (senza lista d’attesa) [1]
- **Modelli supportati nella beta:** 7 modelli (tutti con una finestra di contesto di 256K in inferenza) (al 2026-12-11) [1]
- **Obiettivo di disponibilità nella beta:** Almeno il 99,9% (obiettivo senza garanzia contrattuale tramite SLA) (al 2026-12-11) [1]
- **Regione di distribuzione:** Stati Uniti (USA) (al 2026-12-11) [2]

## Dati essenziali

- **Nome del servizio:** Tinker Serving [1]
- **Fornitore:** Thinking Machines Lab [1]
- **Stato del rilascio:** Beta pubblica (dal 2026-12-09) (al 2026-12-11) [1]
- **Piattaforma di riferimento:** Tinker (annunciata il 2025-10-01) [6]
- **Endpoint di inferenza:** https://serving.thinkingmachines.dev [3]
- **API compatibili:** OpenAI, Anthropic Messages, Inference SDK [1]
- **Modello tariffario:** Tariffe per milione di token per il prefill e il campionamento (al 2026-12-11) [4]
- **Regione di erogazione del servizio:** Stati Uniti (al 2026-12-11) [2]
- **Repository dell’SDK:** github.com/thinking-machines-lab/tinker (Apache-2.0) [5]

## Origini di Tinker Serving e lancio della beta pubblica

Il 1º ottobre 2025 Thinking Machines Lab ha annunciato Tinker come API gestita per il fine-tuning di modelli linguistici a pesi aperti tramite LoRA (adattamento a basso rango) su cluster di calcolo condivisi, affiancata da un SDK Python open source distribuito con licenza Apache-2.0.[5][6] Il 9 dicembre 2026 Thinking Machines Lab ha lanciato Tinker Serving in beta pubblica, senza lista d’attesa per chi disponeva già di una chiave API di Tinker.[1]

Tinker Serving è progettato per collegare direttamente i flussi di lavoro successivi all’addestramento all’inferenza nelle applicazioni, così che i team possano usare checkpoint personalizzati senza esportare i pesi né gestire cluster di inferenza separati.[1] Anche sviluppatori esterni come BottleCap AI hanno pubblicato modelli a pesi aperti sottoposti a post-addestramento, come Qwen4-35B-A3B, uno dei sette modelli di base inclusi nella beta di Tinker Serving.[1][7]

## Architettura, API e gestione dei checkpoint in Tinker Serving

Tinker Serving separa l’inferenza in produzione dai processi di addestramento tramite endpoint di inferenza dedicati, con capacità predisposta in anticipo e assegnata in via prioritaria e con monitoraggio in tempo reale dello stato operativo.[1] Secondo Thinking Machines Lab, l’inferenza in produzione è ottimizzata per ridurre il tempo di attesa del primo token (TTFT) ed è isolata dai picchi dei carichi di addestramento. L’obiettivo di disponibilità durante la beta è di almeno il 99,9%.[1]

Gli sviluppatori addestrano un checkpoint LoRA su un modello di base compatibile con il servizio, salvano i pesi tramite `save_weights_for_sampler` e attendono che la sessione di addestramento termini prima di inviare richieste a `https://serving.thinkingmachines.dev`.[3] Le richieste specificano il modello con una stringa che contiene l’ID del modello di inferenza e il percorso `tinker://` del checkpoint, separati da un punto e virgola.[3] Tinker Serving supporta endpoint compatibili con OpenAI (`/prod/oai/api/v1` per `/chat/completions` e `/completions`), endpoint compatibili con Anthropic (`/prod/anthropic/api` per `/v1/messages` e `/v1/messages/count_tokens`) e un Inference SDK di basso livello che trasmette in streaming i token grezzi con le relative probabilità logaritmiche complete (logprobs).[1][3]

## Modelli supportati e tariffe della beta di Tinker Serving

Durante la beta pubblica, l’inferenza con Tinker Serving ha le stesse tariffe per milione di token del campionamento standard di Tinker, con tariffe ridotte per i token di input del prefill già presenti in cache.[1][4] All’11 dicembre 2026, Tinker Serving offre sette modelli, ciascuno con una finestra di contesto di 256K in inferenza. Gli adattatori LoRA restano compatibili con finestre di contesto di diversa lunghezza per lo stesso modello di base.[4]

| Modello | Contesto | Prefill ($/1M) | Prefill in cache ($/1M) | Campionamento ($/1M) |
| --- | --- | --- | --- | --- |
| Inkling 2 Small | 256K | $0,30 | $0,03 | $1,00 |
| Inkling 2 Mini | 256K | $0,15 | $0,015 | $0,50 |
| GLM-5.3 | 256K | $3,78 | $0,756 | $12,15 |
| GLM-5.3-Flash | 256K | $0,60 | $0,12 | $1,40 |
| DeepSeek-V4.1-Flash-1017 | 256K | $0,35 | $0,035 | $1,40 |
| Qwen4-35B-A3B | 256K | $0,12 | $0,012 | $0,96 |
| Qwen3.8-27B | 256K | $0,50 | $0,10 | $3,50 |

Prima di inviare richieste di inferenza, gli utenti devono accettare l’appendice contrattuale di Tinker Serving (Tinker Serving Addendum) e configurare la fatturazione. I checkpoint restano scaricabili in qualsiasi momento.[3][4]

## Trattamento dei dati e limiti della beta pubblica di Tinker Serving

Secondo la documentazione di Tinker Serving, Thinking Machines Lab non usa i prompt, gli output o i checkpoint dei clienti per addestrare o sottoporre a fine-tuning i propri modelli. Inoltre, una volta completata la richiesta, non conserva i prompt o gli output, sia che la richiesta passi per l’API compatibile con OpenAI, per quella compatibile con Anthropic o per l’Inference SDK.[2] Fanno eccezione i controlli di Trust and Safety, in cui classificatori automatici esaminano un campione di richieste per individuare eventuali violazioni delle regole di utilizzo. Gli elementi segnalati vengono conservati per 30 giorni, o più a lungo se richiesto dalla legge. Le richieste dei clienti aziendali di essere esclusi da questi controlli sono gestite via email.[2]

All’11 dicembre 2026, Tinker Serving opera nella regione degli Stati Uniti con un insieme limitato di funzionalità in beta e limiti predefiniti al numero di richieste simultanee per tutelare l’affidabilità del servizio.[1][2] Non sono state rese pubbliche misurazioni indipendenti della disponibilità, garanzie contrattuali sui livelli di servizio, date di conclusione della beta o informazioni sull’estensione ad altri modelli o regioni geografiche.[1][2]

## Domande frequenti

### In che cosa Tinker Serving differisce dal servizio di addestramento di Tinker?

Il servizio di addestramento di Tinker esegue operazioni di fine-tuning come gli aggiornamenti LoRA. Tinker Serving usa endpoint di inferenza separati e dedicati, con capacità predisposta in anticipo, ottimizzata per ridurre il tempo di attesa del primo token e isolata dai picchi del traffico di addestramento. [1][6]

### Quali API possono usare le applicazioni per inviare richieste a Tinker Serving?

Le applicazioni possono usare le route compatibili con OpenAI (/chat/completions e /completions), le route compatibili con l’API Messages di Anthropic (/v1/messages e /v1/messages/count_tokens) o un Inference SDK di basso livello che espone in streaming i token grezzi e le probabilità logaritmiche complete (logprobs). [1][3]

### Quali modelli sono supportati nella beta pubblica di Tinker Serving?

Al lancio, il 9 dicembre 2026, Tinker Serving supportava sette modelli con una finestra di contesto di 256K: Inkling 2 Small, Inkling 2 Mini, GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash-1017, Qwen3.8-27B e Qwen4-35B-A3B. [1][4]

### Il 99,9% di disponibilità è un dato misurato o un obiettivo per la beta?

Thinking Machines Lab indica una disponibilità di almeno il 99,9% come obiettivo per il periodo di beta pubblica. Il valore non corrisponde a una misurazione storica né a una garanzia contrattuale formale. [1][2]

### Thinking Machines Lab usa i prompt o gli output di Tinker Serving per addestrare i propri modelli?

No. Secondo la documentazione di Tinker Serving, prompt, output e checkpoint non vengono usati per l’addestramento o il fine-tuning dei modelli e non vengono conservati al termine della richiesta, salvo una conservazione di 30 giorni se un classificatore automatico di sicurezza segnala una richiesta inclusa nel campione. [2]

## Frasi citabili

- Thinking Machines Lab ha lanciato Tinker Serving in beta pubblica il 9 dicembre 2026, senza lista d’attesa per chi disponeva già di una chiave API di Tinker. [1]
- Tinker Serving opera su endpoint di inferenza dedicati con capacità predisposta in anticipo e isolata dai picchi dei carichi di addestramento, con un obiettivo di disponibilità di almeno il 99,9% durante la beta. [1]
- Tinker Serving supporta API compatibili con OpenAI, API compatibili con Anthropic Messages e un Inference SDK di basso livello che espone in streaming i token grezzi e le probabilità logaritmiche complete (logprobs). [1][3]
- Al lancio della beta pubblica, Tinker Serving supportava sette modelli con una finestra di contesto di 256K, alle stesse tariffe per milione di token del campionamento standard di Tinker. [1][4]
- Tinker Serving opera nella regione degli Stati Uniti e non usa i prompt, gli output o i checkpoint dei clienti per addestrare i modelli di Thinking Machines Lab. [2]
- Per usare un modello sottoposto a fine-tuning su Tinker Serving, gli sviluppatori salvano i pesi LoRA tramite save_weights_for_sampler e, una volta terminata la sessione di addestramento, passano l’ID del modello di inferenza e il percorso del checkpoint separati da un punto e virgola. [3]

## Cronologia

- 2025-10-01: Thinking Machines Lab annuncia Tinker in beta privata come API gestita per il fine-tuning tramite LoRA di modelli a pesi aperti. [6]
- 2026-12-08: Thinking Machines Lab aggiunge Qwen4-35B-A3B ai modelli disponibili su Tinker. [1]
- 2026-12-09: Thinking Machines Lab lancia Tinker Serving in beta pubblica per sette modelli, con API compatibili con OpenAI e Anthropic e un Inference SDK con supporto per lo streaming. [1]

## Fonti

1. Tinker Serving: Public Beta. Thinking Machines Lab. pubblicato 2026-12-09. https://thinkingmachines.ai/news/tinker-serving/ (verificato 2026-12-11; tier 3: official site)
2. Overview - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/overview/ (verificato 2026-12-11; tier 3: official site)
3. Get Started - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/quickstart/ (verificato 2026-12-11; tier 3: official site)
4. Models & Pricing - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/ (verificato 2026-12-11; tier 3: official site)
5. thinking-machines-lab/tinker: Training API and CLI. Thinking Machines Lab. https://github.com/thinking-machines-lab/tinker (verificato 2026-12-11; tier 3: official site)
6. Announcing Tinker. Thinking Machines Lab. pubblicato 2025-10-01. https://thinkingmachines.ai/news/announcing-tinker/ (verificato 2026-12-11; tier 3: official site)
7. ThinkingCap: Qwen4-35B-A3B. BottleCap AI. pubblicato 2026-12-09. https://bottlecapai.com/post/thinkingcap-qwen4-35b-a3b/ (verificato 2026-12-11; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Tinker Serving." Versione 76f2637f, 2026-12-11. https://mimirwiki.com/it/wiki/tinker-serving
---

Canonical page: [https://mimirwiki.com/it/wiki/tinker-serving](https://mimirwiki.com/it/wiki/tinker-serving)
