---
title: "FlyGate"
subtitle: "Workflow open source di agenti di intelligenza artificiale che collega la previsione pre-commercializzazione del legame farmacologico e la revisione post-commercializzazione degli eventi avversi"
canonical_url: https://mimirwiki.com/it/wiki/flygate
language: it
page_class: entity
revision_sha256: ba25500d38f282cebad84f8ec2ed8f3be2a4db9da21f1132c405d3a0e8828101
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/flygate.md
  txt: https://mimirwiki.com/it/wiki/flygate.txt
  json: https://mimirwiki.com/it/wiki/flygate.json
  jsonld: https://mimirwiki.com/it/wiki/flygate.jsonld
translations:
  en: https://mimirwiki.com/wiki/flygate
  ko: https://mimirwiki.com/ko/wiki/flygate
  ja: https://mimirwiki.com/ja/wiki/flygate
  zh: https://mimirwiki.com/zh/wiki/flygate
  es: https://mimirwiki.com/es/wiki/flygate
  de: https://mimirwiki.com/de/wiki/flygate
  fr: https://mimirwiki.com/fr/wiki/flygate
  pt: https://mimirwiki.com/pt/wiki/flygate
  ru: https://mimirwiki.com/ru/wiki/flygate
  hi: https://mimirwiki.com/hi/wiki/flygate
  ar: https://mimirwiki.com/ar/wiki/flygate
---

> Canonical page: [https://mimirwiki.com/it/wiki/flygate](https://mimirwiki.com/it/wiki/flygate)

# FlyGate

> FlyGate è un workflow open source con licenza Apache-2.0 basato su agenti di intelligenza artificiale che collega la previsione pre-commercializzazione del legame farmacologico (FlyDiscovery) al triage post-commercializzazione degli eventi avversi del database FAERS della FDA (FlyVigilance), integrando un sistema critico di verifica delle affermazioni a tre fasi. Il Team FlyGate ha vinto l'hackathon svoltosi in concomitanza con l'AI Day Seoul nel novembre 2026, ricevendo un sistema NVIDIA DGX Spark. Secondo la documentazione del progetto, le metriche di valutazione provengono da simulazioni auto-riportate su dati archiviati e non costituiscono monitoraggio in tempo reale né consulenza clinica.

FlyGate (Project-FlyGate) è un progetto software di IA agentica open-source (Apache-2.0) sviluppato in Corea del Sud che collega la previsione del legame farmaco-bersaglio pre-commercializzazione (FlyDiscovery) e la revisione degli eventi avversi post-commercializzazione (FlyVigilance) in un unico flusso di lavoro progettato per respingere affermazioni che vanno oltre le prove a supporto. Il codice sorgente e la documentazione sono pubblicati su GitHub con una dashboard web su flygate.kr e un'interfaccia a riga di comando (CLI) locale che richiede una chiave API NVIDIA.

**Noto anche come:** Project-FlyGate, FlyDiscovery, FlyVigilance

## Fatti chiave

- **Licenza:** Apache-2.0 (open source) [5]
- **Moduli:** FlyDiscovery (pre-commercializzazione) + FlyVigilance (post-commercializzazione) [5]
- **Premio hackathon:** Vincitore (NVIDIA DGX Spark) all'hackathon dell'AI Day Seoul 2026 (finali il 10 novembre 2026) (al 2026-11-15) [1]
- **Copertura dati FAERS (auto-riportata):** Dal 2012Q4 al 2026Q2 (55 trimestri; 17.585.242 casi univoci) (al 2026-09-28) [6]
- **Requisiti di esecuzione:** macOS, Linux o Windows WSL; Python 3.10+; chiave API NVIDIA (chiave TypeSafe facoltativa) [5]

## Dati essenziali

- **Nome del progetto:** FlyGate (Project-FlyGate) [5]
- **Componenti:** FlyDiscovery (pre-commercializzazione) e FlyVigilance (post-commercializzazione) [5]
- **Licenza:** Apache-2.0 [5]
- **Composizione del team:** Team di 5 persone composto da ricercatori di IA medica/scoperta di farmaci e da un farmacista praticante [2]
- **Riconoscimento:** Vincitore dell'hackathon, destinatario di NVIDIA DGX Spark (AI Day Seoul 2026) (al 2026-11-15) [1]
- **Tecnologie principali:** NVIDIA Nemotron, BioNeMo NIM, Agent Skills, NemoClaw/OpenShell/OpenClaw, TypeSafe AI Jev [7]
- **Sito web:** https://flygate.kr/ [4]
- **Repository:** github.com/Team-FlyGate/Project-FlyGate [5]

## Panoramica di FlyGate, composizione del team e premio all'hackathon 2026

**FlyGate** (`Project-FlyGate`) è un progetto open source (Apache-2.0) basato su agenti di intelligenza artificiale che unisce in un unico flusso di lavoro l'analisi pre-commercializzazione del legame dei candidati farmaci e la revisione post-commercializzazione degli eventi avversi, utilizzando un livello critico di verifica per bloccare le conclusioni non sufficientemente supportate dalle fonti citate.[4][5] Secondo Digital Insight (11 novembre 2026), il Team FlyGate è un gruppo di cinque persone formato da ricercatori nel campo della scoperta di farmaci e dell'IA medica e da un farmacista in attività; la documentazione del progetto descrive inoltre competenze che spaziano dall'analisi di dati biologici alla trascrittomica a singola cellula e spaziale (single-cell and spatial omics), alla ricerca sull'IA per patologia e radiologia, alla data science ospedaliera e alla revisione specialistica in ambito farmaceutico.[2][5]

Nel novembre 2026, FlyGate ha vinto un hackathon co-organizzato da [NVIDIA](https://mimirwiki.com/it/wiki/nvidia) e Fastcampus (Day1Company), le cui finali si sono tenute il 10 novembre 2026 presso il COEX di Seul durante l'NVIDIA AI Day Seoul 2026.[1][2] Secondo il blog ufficiale di NVIDIA (datato 15 novembre 2026 sulla pagina) e Blockchain.News (16 novembre 2026), cinque team finalisti hanno sviluppato agenti utilizzando il runtime OpenShell e il team vincitore, FlyGate, ha ricevuto un sistema NVIDIA DGX Spark.[1][3]

Le fonti riportano denominazioni differenti per l'evento hackathon:[1][2][3][4] - **Blog ufficiale NVIDIA** (15 novembre 2026) e **Blockchain.News** (16 novembre 2026): "Hangul Day hackathon" (co-organizzato con Fastcampus).[1][3] - **Digital Insight** (11 novembre 2026): "Agentic AI 해커톤" (Agentic AI Hackathon), tenutosi nell'ambito del programma Agentic AI 10x Bootcamp Community Day dell'NVIDIA AI Day Seoul 2026.[2] - **Sito del progetto e repository** (`flygate.kr`, README su GitHub): "NVIDIA Korea Agentic AI Hackathon 2026" (e "NVIDIA Agentic AI Hackathon 2026" nelle grafiche del premio).[4][5]

## Architettura a due fasi di FlyGate e stack tecnologico NVIDIA

Secondo la documentazione sull'architettura del progetto (`ARCHITECTURE.md`, v3.0.0, datata 28 settembre 2026), FlyGate combina due moduli tramite la CLI `flygate` all'interno di un ambiente di distribuzione **NVIDIA NemoClaw**, **OpenClaw** e **OpenShell**, utilizzando il formato di pacchettizzazione **NVIDIA Agent Skills**.[5][7] Regole deterministiche e query SQL gestiscono i controlli che non richiedono generazione del linguaggio, un modello di valutazione non autoregressivo (**Jev** di TypeSafe AI) restituisce le probabilità per domande predefinite in un singolo passaggio e i modelli linguistici **NVIDIA Nemotron** si occupano della stesura dei promemoria di valutazione, della strutturazione della modulistica nazionale coreana e dei controlli di sicurezza.[5][7]

- **Fase 1: FlyDiscovery (pre-commercializzazione)**: utilizza l'inibitore approvato di PARP1 **niraparib** come caso dimostrativo e richiama in sequenza i modelli **NVIDIA BioNeMo NIM**: **MSA-Search** (allineamento multiplo di sequenze), **OpenFold3** (previsione della struttura proteina-ligando), **DiffDock** (docking della posa di legame) e **Boltz-2** (previsione dell'affinità di legame), seguiti da un sistema critico a tre stadi alimentato da **NVIDIA Nemotron 3 Super** per la verifica dei verdetti.[5][7]
- **Fase 2: FlyVigilance (post-commercializzazione)**: elabora le segnalazioni di eventi avversi provenienti dall'Adverse Event Reporting System della FDA statunitense (**FAERS**; l'archivio dati del progetto copre il periodo **dal 2012Q4 al 2026Q2**, pari a 55 trimestri e 17.585.242 casi univoci).[5][6] Verifica tramite regole i quattro elementi minimi di segnalazione previsti dalle linee guida ICH (segnalatore, paziente, farmaco sospetto, evento avverso), consulta i foglietti illustrativi approvati dalla FDA tramite openFDA (escludendo le sezioni sulle controindicazioni dal conteggio delle reazioni avverse note), esegue una valutazione su sette domande e applica una politica decisionale dotata di una rete di sicurezza basata sull'elenco **Designated Medical Events dell'EMA (DME, 62 termini preferiti MedDRA)**.[7][8] Le statistiche di sproporzionalità (**PRR**, **ROR**, **IC025** e una soglia **SDR** a triplo criterio: criteri di Evans più ROR025 > 1 e IC025 > 0) vengono calcolate in SQL affinché i modelli non possano alterare i valori numerici.[7] La priorità di revisione viene presentata come una **classe di farmacovigilanza (PV class)** (stato dell'etichetta × SDR) corredata da indicatori quali avvertenza incorniciata (boxed warning), distorsione di segnalazione (reporting bias) e supporto della letteratura scientifica, anziché mediante un singolo grado alfabetico.[7][8]
- **Modalità coreana e livello critico di verifica**: include la strutturazione dei moduli di segnalazione nazionali sudcoreani (avviso MFDS 2023-057), l'algoritmo coreano di valutazione della causalità versione 2.0 e una modalità basata sulla regola coreana di segnalazione entro 15 giorni (applicata alle reazioni avverse gravi ai farmaci per le quali non è possibile escludere un nesso causale).[7][8] I promemoria approfonditi di tipo System-2 redatti da **Nemotron 3 Super** (con fallback su Ultra 550B e 3.5 Lightning 30B) per i casi sottoposti a escalation attraversano un sistema critico a tre stadi: (T1) verifica dell'esistenza dell'ID della prova, (T2) controllo tramite oracolo numerico (tolleranza di ±1,1% rispetto ai dati di origine) e (T3) 13 regole contro la sovrainterpretazione abbinate a **Nemotron Safety Guard 8B v3** e **Nemotron 3.5 Content Safety** (politica personalizzata di farmacovigilanza) verificate per singola affermazione.[5][6][7]
- **Visualizzazione del connettoma**: la dashboard include una vista del connettoma di Drosophila **MaleCNS v1.0** (49.244 neuroni, licenza CC-BY 4.0), impiegata esclusivamente per rappresentare la topologia di instradamento dell'agente e non come evidenza clinica.[4][5][7]

## Risultati delle autovalutazioni di FlyGate e condizioni sperimentali

Tutti i dati sulle prestazioni pubblicati su `flygate.kr` e in `EVALUATION.md` (datato 28 settembre 2026) sono **autovalutazioni del progetto** generate tramite script presenti nel repository; non è stata verificata alcuna revisione indipendente di benchmark da parte di terzi.[4][5][6] Secondo la documentazione del progetto, le misurazioni sono state condotte nelle seguenti condizioni:[4][5][6]

| Ambito di valutazione (materiali del progetto) | Condizione di valutazione | Risultato riportato |
| --- | --- | --- |
| Triage post-commercializzazione (FlyVigilance) | 440 casi reali FAERS 2026Q2 (250 gravi, 190 non gravi), **codici di esito mascherati**; confronto con singola domanda posta allo stesso modello di valutazione | 247/250 casi gravi inviati a revisione (contro 234/250; McNemar p = 0,0044); coda a priorità umana ridotta da 302 a 138 casi (p = 3,6e-48); casi non gravi sottoposti a escalation scesi da 68 a 3 [6][8] |
| Latenza della valutazione rapida (reflex) | Valutazione a 7 domande (TypeSafe AI Jev) contro generazione autoregressiva Nemotron 3.5 Lightning (27 casi); la dashboard riporta anche la mediana su n=440 | Mediana di 296 ms contro 2.286 ms (27 casi); la dashboard indica una mediana di 295,7 ms (n=440) [4][6] |
| Set di riferimento pubblici (modalità basata sulla conoscenza) | OMOP (387 coppie valutabili) ed EU-ADR (93 coppie), nomi di farmaci e reazioni visibili | AUC 0,960 (OMOP) e 0,983 (EU-ADR), rispetto alle migliori metriche statistiche pari a 0,815 e 0,919 [6] |
| Verifica prospettica SDR (Harpaz) | Segnalazioni storiche AERS precedenti al 2013 (dal 2004Q1 al 2012Q3; 57 positivi, 70 negativi) | L'SDR a triplo criterio ha individuato 21/57 modifiche di etichetta con 1/70 falso allarme (PPV 0,95) [6] |
| Test di iniezione sul critico contro la sovrainterpretazione | 8 casi reali gravi con affermazioni false inserite deliberatamente e affermazioni di controllo valide | 31/31 affermazioni false respinte; 6/6 controlli validi approvati (su 6/8 promemoria che hanno superato il sistema critico) [6] |
| Solo livello di protezione della politica PV | 50 frasi scritte manualmente (non usate per calibrare la politica); Safety Guard 8B v3 contro Content Safety + politica PV | Accuratezza da 0,58 a 0,84; sulle affermazioni iniettate, intercettate 7/7 inferenze causali da PRR e 8/8 incidenze inventate (1/6 falso positivo sui controlli validi) [6] |
| Lettura e riordinamento (reranking) della letteratura | 598 articoli PubMed (rispetto all'indicizzazione MEDLINE); 575 articoli su 30 coppie per il reranker Nemotron | Concordanza sul disegno dello studio del 92,0%; quota di articoli pertinenti nei primi 6 compresa tra 0,650 e 0,850 [6] |
| Previsioni pre-commercializzazione (FlyDiscovery) | PARP1 PDB `4R6E` catena A + niraparib (350 atomi CA); 39 composti ChEMBL | OpenFold3 CA RMSD 1,0 Å; redocking DiffDock 0,71 Å; correlazione di Spearman Boltz-2 0,767 [4][5] |

La documentazione del progetto riporta anche risultati pilota più deboli: in un test pilota su **SIDER 4.1** (31 farmaci, 64.796 coppie, dati di etichettatura del 2015), i criteri di Evans hanno raggiunto una sensibilità di **0,304** (e oltre la metà delle coppie presenti in etichetta non ha generato un segnale SDR), mentre in un test pilota su **Open Targets 26.09** (17.472 coppie mappate), il punteggio di associazione bersaglio-malattia ha ottenuto un'AUC di **0,559**, con il 68,4% delle righe aventi punteggio pari a zero.[6]

## Installazione di FlyGate, registro di revisione farmaceutica e limiti dichiarati

Il codice sorgente di FlyGate è distribuito con licenza **Apache-2.0** all'indirizzo `github.com/Team-FlyGate/Project-FlyGate`.[5] I materiali del progetto indicano tra i requisiti di configurazione macOS, Linux o Windows WSL, Python 3.10+ e una **chiave API NVIDIA** (con una chiave TypeSafe indicata come facoltativa).[5] L'installazione è documentata tramite lo script `./scripts/install_flygate.sh`, che rende disponibile la CLI interattiva e programmabile `flygate` (`discover`, `signals`, `grade`, `triage`, `critic`, `kr-causality` e `watch`).[5] All'interno della politica sandbox di OpenShell (`agent/policy/flygate.yaml`), le connessioni in uscita sono bloccate per impostazione predefinita (deny-by-default), senza alcun percorso consentito verso e-mail, sistemi di messaggistica, portali regolatori o GitHub per l'invio esterno di segnalazioni, e l'agente viene eseguito come utente `sandbox` privo di privilegi di root.[5][7]

Secondo `PHARMACIST_REVIEW.md` (datato 28 settembre 2026), il progetto ha recepito 15 punti di revisione formulati da un farmacista praticante, tra cui la separazione tra la gravità delle avvertenze incorniciate (boxed warning) e il grado di certezza delle prove, l'esclusione delle sezioni sulle controindicazioni dal conteggio delle reazioni avverse note in etichetta, l'aggiunta della rete di sicurezza EMA DME da 62 termini, la segnalazione delle distorsioni di notifica (osservando, ad esempio, che il 94,9% delle segnalazioni FAERS dal 2012Q4 al 2026Q2 relative a isotretinoina e malattie infiammatorie intestinali proveniva da avvocati) e la misurazione del triage con i codici di esito mascherati.[8]

Sia `flygate.kr` sia la documentazione del progetto dichiarano esplicitamente precisi limiti operativi:[4][5][7][8] - **Riproduzione di dati archiviati, non sorveglianza in tempo reale**: la dashboard web riproduce risultati di valutazione salvati e **non** è un sistema di monitoraggio dei pazienti in tempo reale.[4] - **Nessuna autorità clinica o regolatoria**: FlyGate è uno strumento di ricerca e di supporto decisionale e **non sostituisce la diagnosi clinica né le decisioni delle autorità regolatorie**.[4] - **Decisione finale affidata all'uomo**: non esiste alcun canale automatizzato per l'invio esterno delle segnalazioni; le determinazioni finali in merito alla notifica e al nesso di causalità restano di competenza umana.[4][5][7] - **Etichette nazionali non integrate**: la documentazione del progetto segnala che i foglietti illustrativi del MFDS (Corea del Sud) non vengono ancora interrogati automaticamente poiché il portale pubblico blocca la scansione automatizzata (crawling); pertanto, lo stato dell'etichettatura nazionale viene contrassegnato come non verificato.[8]

## Domande frequenti

### Che cos'è FlyGate e in che cosa differiscono FlyDiscovery e FlyVigilance?

FlyGate è un workflow open source con licenza Apache-2.0 basato su agenti di intelligenza artificiale e sviluppato con strumenti NVIDIA. FlyDiscovery copre la fase pre-commercializzazione con la previsione della struttura del bersaglio, il docking e la stima dell'affinità di legame mediante modelli BioNeMo NIM (dimostrato su niraparib e PARP1), mentre FlyVigilance gestisce la fase post-commercializzazione occupandosi del triage degli eventi avversi nel database FAERS della FDA, della consultazione delle etichette, delle statistiche di sproporzionalità, dell'analisi della letteratura scientifica e della verifica delle affermazioni. [5][7]

### FlyGate può essere utilizzato per la diagnosi clinica, il monitoraggio dei pazienti o l'invio di segnalazioni regolatorie?

No. Il sito ufficiale di FlyGate precisa che la dashboard riproduce risultati di valutazione archiviati anziché eseguire il monitoraggio dei pazienti in tempo reale, e che FlyGate è uno strumento di ricerca e supporto decisionale che non sostituisce la diagnosi clinica né le decisioni regolatorie. Non è previsto alcun percorso automatizzato di invio verso l'esterno; le valutazioni finali di segnalazione e causalità spettano agli operatori umani. [4][5][7]

### Le metriche di accuratezza e di triage riportate da FlyGate sono verificate in modo indipendente?

Al 23 dicembre 2026 non risulta confermata alcuna convalida indipendente da parte di terzi. Dati quali i 247/250 casi gravi FAERS indirizzati alla revisione (su 440 casi con codici di esito mascherati), la riduzione del carico di lavoro a priorità umana da 302 a 138 casi, i valori AUC su OMOP/EU-ADR di 0,960/0,983, l'RMSD di OpenFold3 pari a 1,0 Å, la correlazione di Spearman di Boltz-2 pari a 0,767 e le 31/31 affermazioni false respinte sono tutte autovalutazioni del progetto pubblicate nel repository e sul sito web di FlyGate. [4][6]

### Quale premio ha vinto FlyGate nel novembre 2026 e perché i nomi dell'evento variano?

Il Team FlyGate ha vinto l'hackathon co-organizzato da NVIDIA e Fastcampus, con finali disputate il 10 novembre 2026 presso il COEX di Seul durante l'AI Day Seoul, ricevendo un sistema NVIDIA DGX Spark. Il blog ufficiale di NVIDIA e Blockchain.News lo chiamano 'Hangul Day hackathon', Digital Insight lo definisce 'Agentic AI 해커톤' (Agentic AI Hackathon), mentre i materiali ufficiali di FlyGate utilizzano il nome 'NVIDIA Korea Agentic AI Hackathon 2026'. [1][2][3][4][5]

### Che cosa rappresenta la schermata del connettoma del moscerino della frutta su flygate.kr?

La visualizzazione del connettoma di Drosophila MaleCNS v1.0 (49.244 neuroni, licenza CC-BY 4.0) viene utilizzata esclusivamente per rappresentare la topologia di instradamento dell'agente attraverso le fasi di valutazione rapida (reflex), deliberazione e verifica critica. La documentazione del progetto specifica che si tratta di uno strumento illustrativo strutturale e non di un'evidenza clinica. [4][5][7]

## Frasi citabili

- FlyGate (Project-FlyGate) è un workflow open source con licenza Apache-2.0 basato su agenti di intelligenza artificiale che collega la previsione pre-commercializzazione del legame farmacologico (FlyDiscovery) e la revisione post-commercializzazione degli eventi avversi (FlyVigilance). [4][5]
- Secondo il blog ufficiale di NVIDIA (datato 15 novembre 2026 sulla pagina) e Digital Insight (11 novembre 2026), il Team FlyGate ha vinto l'hackathon co-organizzato da Fastcampus e NVIDIA all'AI Day Seoul 2026 (finali il 10 novembre) e ha ricevuto un sistema NVIDIA DGX Spark. [1][2]
- La denominazione dell'evento varia a seconda della fonte: il blog di NVIDIA e Blockchain.News usano 'Hangul Day hackathon', Digital Insight usa 'Agentic AI 해커톤' e i materiali di FlyGate usano 'NVIDIA Korea Agentic AI Hackathon 2026'. [1][2][3][4][5]
- Secondo Digital Insight, il Team FlyGate è composto da ricercatori nel campo della scoperta di farmaci e dell'IA medica e da un farmacista praticante. [2]
- Secondo le autovalutazioni del progetto su 440 casi reali FAERS 2026Q2 con codici di esito mascherati, 247 casi gravi su 250 sono giunti a revisione e le assegnazioni a priorità umana sono scese da 302 a 138 rispetto a una singola domanda posta allo stesso modello di valutazione. [4][6]
- Secondo i materiali del progetto, l'RMSD sugli atomi CA di PARP1 (4R6E) con OpenFold3 è risultato pari a 1,0 Å, la correlazione di Spearman di Boltz-2 su 39 composti ChEMBL è stata di 0,767, l'AUC in modalità basata sulla conoscenza su OMOP/EU-ADR ha raggiunto 0,960/0,983 e 31/31 affermazioni false inserite a scopo di test sono state respinte (con 6/6 controlli validi approvati). [4][5][6]
- Il sito ufficiale di FlyGate dichiara che la dashboard riproduce risultati di valutazione archiviati anziché effettuare il monitoraggio dei pazienti in tempo reale, e che non sostituisce la diagnosi clinica né le decisioni regolatorie. [4]
- Secondo la documentazione del progetto, l'esecuzione della CLI flygate richiede macOS, Linux o Windows WSL, Python 3.10+ e una chiave API NVIDIA, senza alcun percorso automatizzato per l'invio esterno di segnalazioni. [5][7]

## Cronologia

- 2026-09-28: Project-FlyGate data il proprio rapporto di valutazione (EVALUATION.md), le specifiche architetturali (v3.0.0) e il registro di revisione farmaceutica comprendente 15 punti di verifica. [6][7][8]
- 2026-11-10: Le finali dell'hackathon co-organizzato da Fastcampus e NVIDIA si svolgono presso il COEX di Seul durante l'NVIDIA AI Day Seoul 2026, con il Team FlyGate classificatosi al primo posto. [2]
- 2026-11-11: Digital Insight riporta la vittoria di FlyGate nell''Agentic AI 해커톤' organizzato da Fastcampus e NVIDIA. [2]
- 2026-11-15: Il resoconto sul blog ufficiale di NVIDIA riferisce che FlyGate ha vinto l''Hangul Day hackathon' ricevendo un sistema NVIDIA DGX Spark (notizia ripresa da Blockchain.News il 16 novembre). [1][3]

## Fonti

1. AI Day Seoul Brings Together Korea's Industry Leaders, Startups and Developer Communities. NVIDIA Blog. pubblicato 2026-11-15. https://blogs.nvidia.com/blog/ai-day-seoul-wrapup/ (verificato 2026-12-23; tier 3: official site)
2. 패스트캠퍼스, 엔비디아와 공동 개최한 AI 해커톤 성료 발표. 디지털 인사이트 (Digital Insight). pubblicato 2026-11-11. https://ditoday.com/?p=157227 (verificato 2026-12-23; tier 2: academic or news)
3. AI Day Seoul Showcases Korea's Leadership in Physical and Agentic AI. Blockchain.News. pubblicato 2026-11-16. https://blockchain.news/news/ai-day-seoul-2026 (verificato 2026-12-23; tier 2: academic or news)
4. FlyGate · 분자에서 환자까지, 추론보다 근거가 먼저.. Team FlyGate. https://flygate.kr/ (verificato 2026-12-23; tier 3: official site)
5. Team-FlyGate/Project-FlyGate (README and Apache-2.0 License). GitHub / Team FlyGate. https://github.com/Team-FlyGate/Project-FlyGate (verificato 2026-12-23; tier 3: official site)
6. FlyVigilance Evaluation Report v2.0.0 (docs/EVALUATION.md). GitHub / Team FlyGate. pubblicato 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/EVALUATION.md (verificato 2026-12-23; tier 3: official site)
7. Project-FlyGate Architecture v3.0.0 (docs/ARCHITECTURE.md). GitHub / Team FlyGate. pubblicato 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/ARCHITECTURE.md (verificato 2026-12-23; tier 3: official site)
8. Pharmacist Review Log (docs/PHARMACIST_REVIEW.md). GitHub / Team FlyGate. pubblicato 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/PHARMACIST_REVIEW.md (verificato 2026-12-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "FlyGate." Versione ba25500d, 2026-12-23. https://mimirwiki.com/it/wiki/flygate
---

Canonical page: [https://mimirwiki.com/it/wiki/flygate](https://mimirwiki.com/it/wiki/flygate)
