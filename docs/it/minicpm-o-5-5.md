---
title: "MiniCPM-o 5.5"
subtitle: "Modello di IA aperto che ascolta, osserva e parla contemporaneamente"
canonical_url: https://mimirwiki.com/it/wiki/minicpm-o-5-5
language: it
page_class: entity
revision_sha256: fae382f80b0b071e6a23cffb7d5bc62d7f3379d486094301c66deb7fbc4c2750
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/minicpm-o-5-5.md
  txt: https://mimirwiki.com/it/wiki/minicpm-o-5-5.txt
  json: https://mimirwiki.com/it/wiki/minicpm-o-5-5.json
  jsonld: https://mimirwiki.com/it/wiki/minicpm-o-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/minicpm-o-5-5
  ko: https://mimirwiki.com/ko/wiki/minicpm-o-5-5
  ja: https://mimirwiki.com/ja/wiki/minicpm-o-5-5
  zh: https://mimirwiki.com/zh/wiki/minicpm-o-5-5
  es: https://mimirwiki.com/es/wiki/minicpm-o-5-5
  de: https://mimirwiki.com/de/wiki/minicpm-o-5-5
  fr: https://mimirwiki.com/fr/wiki/minicpm-o-5-5
  pt: https://mimirwiki.com/pt/wiki/minicpm-o-5-5
  ru: https://mimirwiki.com/ru/wiki/minicpm-o-5-5
  hi: https://mimirwiki.com/hi/wiki/minicpm-o-5-5
  ar: https://mimirwiki.com/ar/wiki/minicpm-o-5-5
---

> Canonical page: [https://mimirwiki.com/it/wiki/minicpm-o-5-5](https://mimirwiki.com/it/wiki/minicpm-o-5-5)

# MiniCPM-o 5.5

> MiniCPM-o 5.5 è un modello di IA aperto che ascolta e parla contemporaneamente, con pesi gratuiti rilasciati sotto licenza Apache 2.0 il 29 dicembre 2026. MiniCPM-o 5.5 reagisce subito quando un utente interrompe o modifica una richiesta e richiama strumenti come la ricerca mentre sta ancora parlando. Il modello conta 35 miliardi di parametri (valori numerici interni appresi) e ne attiva circa 3 miliardi alla volta. Gli sviluppatori dichiarano che MiniCPM-o 5.5 può funzionare localmente su un iPad con chip M4. I tag linguistici ufficiali indicano solo l'inglese e il cinese.

MiniCPM-o 5.5 è un modello di intelligenza artificiale (IA) aperto che elabora in modo continuo audio e video in diretta dalla fotocamera mentre parla e utilizza strumenti esterni. I ricercatori del gruppo THUNLP dell'Università Tsinghua (Tsinghua University) e l'azienda cinese di IA ModelBest hanno sviluppato MiniCPM-o 5.5 come nuova versione della serie MiniCPM-o. ModelBest ha aperto per la prima volta l'accesso tramite API il 23 dicembre 2026, mentre OpenBMB ha pubblicato i pesi del modello scaricabili con licenza Apache License 2.0 il 29 dicembre 2026.

**Noto anche come:** MiniCPM-o-5_5, OpenBMB MiniCPM-o, ModelBest MiniCPM-o 5.5, 미니CPM-o 5.5

## Fatti chiave

- **Rilascio dell'API:** 23 dicembre 2026 [1]
- **Rilascio dei pesi del modello:** 29 dicembre 2026 (Hugging Face e ModelScope) [1]
- **Licenza:** Apache License 2.0 (codice e pesi del modello gratuiti) [2]
- **Dimensione del modello:** 35 miliardi di parametri totali, circa 3 miliardi attivi per passaggio (MoE 35B-A3B) [6]
- **Tag linguistici ufficiali:** Solo inglese e cinese (al 2026-12-30) [2]
- **Formati dei pesi:** BF16, GGUF, GPTQ, AWQ e INT4 [2]

## Dati essenziali

- **Sviluppatore:** THUNLP dell'Università Tsinghua e ModelBest (OpenBMB) [6]
- **Data di rilascio dell'API:** 2026-12-23 [1]
- **Data di rilascio dei pesi del modello:** 2026-12-29 [1]
- **Licenza:** Apache License 2.0 [2]
- **Architettura:** Miscela di esperti (Mixture-of-Experts, MoE) 35B-A3B [1]
- **Parametri totali:** 35 miliardi [6]
- **Parametri attivi:** Circa 3 miliardi per passaggio di inferenza [6]
- **Finestra di contesto:** 256K token (riportato da Sina) [7]
- **Tag linguistici ufficiali:** Inglese, cinese [2]
- **Formati pubblicati:** BF16, GGUF, GPTQ, AWQ, INT4 [2]
- **Obiettivo di memoria sul dispositivo:** 7,58 GiB dopo l'ottimizzazione (ridotti da 42,4 GiB, dato degli sviluppatori) [1]
- **Applicazione desktop associata:** CPM-o Desktop (Apache 2.0) [5]

## Che cos'è MiniCPM-o 5.5

MiniCPM-o 5.5 è un modello di IA multimodale aperto che osserva video in diretta, ascolta l'audio, parla e richiama strumenti esterni contemporaneamente.[1][2] Il laboratorio di elaborazione del linguaggio naturale dell'Università Tsinghua (THUNLP) e l'azienda cinese di IA ModelBest hanno realizzato il modello nell'ambito del progetto OpenBMB.[1][6] Gli sviluppatori descrivono MiniCPM-o 5.5 come quello che definiscono il primo modello agente omnimodale full-duplex nativo al mondo (native full-duplex omni-modal agent model).[1][6]

ModelBest ha presentato MiniCPM-o 5.5 durante il proprio evento TechDay il 23 dicembre 2026, rendendo disponibili una demo online e un'API per gli sviluppatori.[1][6] Sei giorni dopo, il 29 dicembre 2026, OpenBMB ha pubblicato come open source i pesi del modello scaricabili, la documentazione e le guide per la distribuzione.[1] Articoli precedenti pubblicati da Pandaily e Sina il 24 dicembre avevano trattato il lancio dell'API prima che i file scaricabili diventassero pubblici.[6][7] La tabella seguente riassume le specifiche principali pubblicate sulle pagine GitHub e Hugging Face di OpenBMB e nei resoconti della stampa al 30 dicembre 2026.[1][2][6]

| Voce | Dettagli |
| --- | --- |
| Rilascio dell'API | 23 dicembre 2026 |
| Rilascio dei pesi del modello | 29 dicembre 2026 |
| Licenza | Apache 2.0 |
| Dimensione | 35 miliardi di parametri totali, circa 3 miliardi attivi contemporaneamente |
| Lingue elencate | Inglese, cinese |
| Formati dei file | BF16, GGUF, GPTQ, AWQ, INT4 |

I parametri sono i valori numerici interni appresi che un modello di IA utilizza per comprendere gli input e generare risposte.[6] MiniCPM-o 5.5 adotta un'architettura a miscela di esperti (Mixture-of-Experts, MoE) che conserva 35 miliardi di parametri in totale attivandone solo circa 3 miliardi a ogni passaggio.[6][7] Sina ha riferito che MiniCPM-o 5.5 supporta una finestra di contesto da 256K token, che stabilisce quanta cronologia della conversazione il modello può mantenere attiva.[7]

## Come MiniCPM-o 5.5 ascolta, parla e agisce

MiniCPM-o 5.5 utilizza l'interazione full-duplex, una modalità di comunicazione bidirezionale simile a una telefonata in cui entrambe le parti possono parlare e ascoltare nello stesso momento.[1][2] I sistemi vocali precedenti attendono solitamente che l'utente smetta di parlare prima di elaborare una risposta.[2][7] MiniCPM-o 5.5 continua a leggere i fotogrammi in diretta della fotocamera e l'audio del microfono anche mentre parla o esegue strumenti esterni.[1][2]

OpenBMB spiega che MiniCPM-o 5.5 si basa su un framework denominato OmniAgent-Flow.[1][2] OmniAgent-Flow impiega la multiplazione a divisione di tempo (time-division multiplexing, TDM), una tecnica di pianificazione che suddivide ogni secondo in rapidi intervalli dedicati a video, audio, voce, ragionamento e chiamate agli strumenti.[1][2] Poiché tutti i flussi condividono un'unica linea temporale, il modello si adatta immediatamente quando un utente interrompe o modifica le istruzioni.[1][2] Pandaily ha osservato che il precedente modello MiniCPM-o 4.5 era in grado di osservare, ascoltare e parlare contemporaneamente, mentre MiniCPM-o 5.5 aggiunge il ragionamento in tempo reale e l'uso di strumenti durante la conversazione.[6]

Gli sviluppatori possono inoltre personalizzare MiniCPM-o 5.5 tramite un livello software chiamato DuFlex.[1][2] DuFlex consente agli sviluppatori di configurare ciò che il modello monitora nei flussi video o dello schermo, quando rimane in silenzio e se le risposte vengono fornite sotto forma di voce o di schede visive.[2][6] Per le attività più lunghe, OpenBMB ha rilasciato un'applicazione open source chiamata CPM-o Desktop.[5] CPM-o Desktop mantiene MiniCPM-o 5.5 impegnato nella gestione della conversazione dal vivo in primo piano mentre invia le operazioni prolungate in background.[1][5] Attraverso un bus di messaggi denominato AgentBus, l'applicazione coordina in background strumenti di programmazione come Codex e Claude Code.[1][5]

## Esecuzione di MiniCPM-o 5.5 su un dispositivo o server

OpenBMB ha progettato MiniCPM-o 5.5 per funzionare sia su dispositivi locali sia su motori di inferenza per server.[1][2] La quantizzazione è un metodo di compressione che memorizza i valori numerici di un modello con una precisione ridotta, in modo da occupare meno memoria ed essere eseguito più velocemente.[2][3] OpenBMB dichiara che il proprio software di pianificazione predittiva degli esperti Lookahead Expert Scheduling 2.0 (LES 2.0) e le ottimizzazioni di quantizzazione riducono l'uso di memoria sul dispositivo dell'82 percento, passando da 42,4 GiB a 7,58 GiB.[1][2]

OpenBMB riferisce che tali ottimizzazioni abbassano la latenza decisionale P95, ossia il tempo necessario per il 5 percento più lento delle decisioni sui fotogrammi, da 2,28 secondi a 0,88 secondi.[1][2] Sulla base di queste modifiche, OpenBMB afferma che MiniCPM-o 5.5 può eseguire interazioni full-duplex in tempo reale localmente su un iPad con chip M4.[1][2] Per i Mac con Apple Silicon, il repository di CPM-o Desktop segnala una configurazione locale Q4_K_M con un clic che raccomanda 32 GB di memoria unificata e richiede circa 23 GiB per il download.[5] Il repository GGUF su Hugging Face elenca file compressi come quello da 21,2 GB per il formato Q4_K_M a 4 bit e quello da 36,9 GB per il formato Q8_0 a 8 bit.[3] Il file F16 non compresso a 16 bit misura 69,4 GB.[3]

Per gli sviluppatori che gestiscono server locali o in cloud, OpenBMB indica il supporto per vLLM, vLLM-Omni, SGLang-Omni, llama.cpp, llama.cpp-omni e Hugging Face Transformers.[1][2] Nella pagina ufficiale dei modelli supportati da vLLM (Supported Models), openbmb/MiniCPM-o-5_5 compare sotto l'architettura MiniCPMO con una nota relativa all'output testuale.[4] OpenBMB afferma inoltre che fin dal giorno del rilascio il modello è stato eseguito su chip Huawei Ascend, Intel, AMD, MetaX, Houmo AI e Calculet, con ulteriori chip supportati tramite FlagOS.[1]

## Punteggi dei test di MiniCPM-o 5.5 riportati dagli sviluppatori

OpenBMB ha pubblicato i punteggi dei benchmark di MiniCPM-o 5.5 sulle proprie pagine GitHub e Hugging Face.[1][2] Ogni punteggio nella tabella seguente è stato misurato e riportato direttamente dagli sviluppatori, e OpenBMB descrive i risultati come lo stato dell'arte tra i modelli omnimodali con meno di 100 miliardi di parametri.[1][2]

| Test | MiniCPM-o 5.5 | Modello di confronto |
| --- | --- | --- |
| Omni-StreamingEval | 76,6 | Doubao-Seed-Realtime-1.0 61,5 |
| FDB v1.5 | 86,4 | GPT-Live-1 80,1 |
| FDB v3 | 60,0 | Gemini 4 Live 59,0 |

I punteggi presentati in precedenza all'evento TechDay di ModelBest del 23 dicembre differivano leggermente in due benchmark.[6][7] Pandaily e Sina hanno riportato i dati della presentazione TechDay pari a 75,1 su Omni-StreamingEval e 88,3 su FDB v1.5, insieme al 60 percento su FDB v3.[6][7] Pandaily ha inoltre riferito punteggi degli sviluppatori pari a 37 su OmniLiveAct, il test interno di ModelBest sull'uso degli strumenti durante i flussi in diretta, e 87,7 sul test per agenti vocali tau-Voice.[6]

Sina ha riportato ulteriori dati di valutazione di ModelBest che mettevano a confronto MiniCPM-o 5.5 con il modello visione-linguaggio MiniCPM-V 4.7 35B-A3B.[7] In tali test degli sviluppatori, MiniCPM-o 5.5 ha ottenuto una media di 70,8 nella comprensione visiva e di 79,4 nei compiti linguistici.[7] ModelBest ha presentato questi risultati come prova del fatto che l'aggiunta della voce in tempo reale ha preservato le capacità fondamentali relative a testo e immagini.[7]

## Licenza, download e supporto linguistico di MiniCPM-o 5.5

OpenBMB distribuisce il codice e i pesi del modello MiniCPM-o 5.5 con licenza Apache License 2.0.[1][2] Una licenza software stabilisce i termini legali per l'utilizzo del codice o dei file del modello, e la licenza Apache 2.0 consente l'uso gratuito a scopo personale, di ricerca e commerciale con obbligo di attribuzione.[1][2] Anche l'applicazione associata CPM-o Desktop di OpenBMB è pubblicata con licenza Apache License 2.0.[5]

Gli utenti possono scaricare i file di MiniCPM-o 5.5 da Hugging Face e ModelScope, mentre la documentazione e il codice di configurazione si trovano su GitHub.[1][2] OpenBMB mette a disposizione cinque formati dei pesi su Hugging Face e ModelScope: BF16 a piena precisione, oltre alle versioni quantizzate GGUF, GPTQ, AWQ e INT4.[2][3] OpenBMB pubblica anche un modello bozza opzionale (draft model) chiamato DSpark in formato BF16 per una decodifica più rapida di testo e visione, precisando che DSpark non supporta la modalità full-duplex.[2]

Sulla scheda ufficiale del modello (model card) su Hugging Face per openbmb/MiniCPM-o-5_5, i metadati relativi alle lingue elencate includono esclusivamente l'inglese e il cinese.[2] Il coreano non compare nei tag linguistici ufficiali del modello.[2] Separatamente, l'interfaccia utente di CPM-o Desktop viene distribuita con sei lingue di menu integrate: cinese semplificato, inglese, francese, russo, giapponese e coreano.[5]

## Domande frequenti

### Che cos'è MiniCPM-o 5.5?

MiniCPM-o 5.5 è un modello di IA aperto sviluppato dal gruppo THUNLP dell'Università Tsinghua e da ModelBest che osserva, ascolta, parla e richiama strumenti contemporaneamente. Utilizza un'architettura a miscela di esperti (Mixture-of-Experts) da 35 miliardi di parametri che attiva circa 3 miliardi di parametri per passaggio. [1][6]

### L'uso di MiniCPM-o 5.5 è gratuito?

I pesi del modello e il codice di MiniCPM-o 5.5 possono essere scaricati e utilizzati gratuitamente con licenza Apache License 2.0, che copre sia l'uso personale sia quello commerciale. OpenBMB ha rilasciato come open source i file del modello il 29 dicembre 2026, in seguito al lancio dell'API da parte di ModelBest il 23 dicembre. [1][2]

### Dove posso scaricare MiniCPM-o 5.5?

È possibile scaricare i pesi del modello MiniCPM-o 5.5 da Hugging Face agli indirizzi openbmb/MiniCPM-o-5_5 e openbmb/MiniCPM-o-5_5-gguf, oppure da ModelScope. Il codice sorgente, le guide di configurazione e i collegamenti all'API sono pubblicati nel repository GitHub OpenBMB/MiniCPM-o, mentre l'applicazione desktop è ospitata su OpenBMB/CPM-o-Desktop. [1][2][3][5]

### MiniCPM-o 5.5 può funzionare su un iPad o un laptop?

OpenBMB dichiara che MiniCPM-o 5.5 funziona localmente in tempo reale su un iPad con chip M4 grazie a LES 2.0 e alla quantizzazione, che riducono la memoria richiesta a 7,58 GiB. Per i Mac con Apple Silicon, il repository di CPM-o Desktop raccomanda 32 GB di memoria unificata per la configurazione locale Q4_K_M. [1][2][5]

### Come si confronta MiniCPM-o 5.5 con GPT-Live-1 e Gemini 4 Live?

Nei test degli sviluppatori pubblicati da OpenBMB, MiniCPM-o 5.5 ha ottenuto 86,4 su FDB v1.5 contro 80,1 di GPT-Live-1. Negli stessi test di OpenBMB, MiniCPM-o 5.5 ha totalizzato 60,0 su FDB v3 contro 59,0 di Gemini 4 Live, e 76,6 su Omni-StreamingEval contro 61,5 di Doubao-Seed-Realtime-1.0. [1][2]

### MiniCPM-o 5.5 supporta il coreano?

La scheda ufficiale del modello MiniCPM-o 5.5 su Hugging Face elenca solo l'inglese e il cinese nei propri tag linguistici, senza includere il coreano. L'applicazione associata separata CPM-o Desktop include invece il coreano tra le sue sei lingue integrate dell'interfaccia. [2][5]

## Frasi citabili

- ModelBest ha rilasciato l'API di MiniCPM-o 5.5 il 23 dicembre 2026 e OpenBMB ha pubblicato come open source i pesi del modello scaricabili il 29 dicembre 2026. [1][6]
- MiniCPM-o 5.5 è stato sviluppato dal gruppo THUNLP dell'Università Tsinghua e da ModelBest ed è distribuito con licenza Apache License 2.0. [1][2][6]
- MiniCPM-o 5.5 utilizza un'architettura a miscela di esperti (Mixture-of-Experts) 35B-A3B con 35 miliardi di parametri totali e circa 3 miliardi attivi durante l'inferenza. [1][6]
- OpenBMB dichiara che le ottimizzazioni sul dispositivo con LES 2.0 riducono l'uso di memoria di MiniCPM-o 5.5 da 42,4 GiB a 7,58 GiB e la latenza decisionale P95 da 2,28 secondi a 0,88 secondi, consentendo l'esecuzione locale su un iPad con chip M4. [1][2]
- Nei benchmark autodichiarati dagli sviluppatori su GitHub e Hugging Face, MiniCPM-o 5.5 ha ottenuto un punteggio di 76,6 su Omni-StreamingEval, 86,4 su FDB v1.5 e 60,0 su FDB v3. [1][2]
- OpenBMB pubblica i pesi di MiniCPM-o 5.5 nei formati BF16, GGUF, GPTQ, AWQ e INT4 su Hugging Face e ModelScope. [2][3]
- La pagina ufficiale dei modelli supportati da vLLM elenca openbmb/MiniCPM-o-5_5 sotto l'architettura MiniCPMO con supporto per l'output testuale. [4]
- La scheda del modello su Hugging Face per openbmb/MiniCPM-o-5_5 elenca esclusivamente l'inglese e il cinese nei metadati linguistici ufficiali. [2]

## Cronologia

- 2026-12-23: ModelBest presenta MiniCPM-o 5.5 al proprio evento TechDay e apre l'accesso all'API e alla demo online. [1][6][7]
- 2026-12-24: Pandaily e Sina pubblicano articoli sul lancio di MiniCPM-o 5.5 al TechDay e sui punteggi dei benchmark autodichiarati. [6][7]
- 2026-12-29: OpenBMB pubblica come open source i pesi del modello MiniCPM-o 5.5 con licenza Apache License 2.0 su Hugging Face e ModelScope. [1][2][5]
- 2026-12-30: CPM-o Desktop aggiunge la configurazione locale Q4_K_M con un clic per i Mac con Apple Silicon e il controllo del computer macOS tramite LivePilot. [5]

## Fonti

1. GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while thinking and acting.. OpenBMB. https://github.com/OpenBMB/MiniCPM-o (verificato 2026-12-30; tier 3: official site)
2. openbmb/MiniCPM-o-5_5. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5 (verificato 2026-12-30; tier 3: official site)
3. openbmb/MiniCPM-o-5_5-gguf. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf (verificato 2026-12-30; tier 3: official site)
4. Supported Models. vLLM. https://docs.vllm.ai/en/latest/models/supported_models/ (verificato 2026-12-30; tier 3: official site)
5. GitHub - OpenBMB/CPM-o-Desktop: CPM-o Desktop: an open-source full-duplex omni agent harness for MiniCPM-o 5.5 and other omni models.. OpenBMB. https://github.com/OpenBMB/CPM-o-Desktop (verificato 2026-12-30; tier 3: official site)
6. ModelBest Unveils MiniCPM-o 5.5, a Native Full-Duplex Omnimodal Agent With Mid-Conversation Tool Use. Pandaily. pubblicato 2026-12-24. https://pandaily.com/modelbest-minicpm-o-5-5-native-full-duplex-omnimodal-agent (verificato 2026-12-30; tier 2: academic or news)
7. 面壁智能MiniCPM-o 5.5亮相，全双工AI迈入原生智能体时代. Sina. pubblicato 2026-12-24. https://cj.sina.com.cn/articles/view/3996876140/ee3b7d6c001018dck (verificato 2026-12-30; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "MiniCPM-o 5.5." Versione fae382f8, 2026-12-30. https://mimirwiki.com/it/wiki/minicpm-o-5-5
---

Canonical page: [https://mimirwiki.com/it/wiki/minicpm-o-5-5](https://mimirwiki.com/it/wiki/minicpm-o-5-5)
