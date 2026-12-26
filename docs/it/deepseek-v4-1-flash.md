---
title: "DeepSeek-V4.1-Flash"
subtitle: "Famiglia di modelli multimodali Mixture-of-Experts a pesi aperti di DeepSeek, aggiornata a DeepSeek-V4.1-Flash-1214 e in testa per volume di modelli open-weight su OpenRouter e nella classifica DeepSWE v1.1 di Fireworks nel dicembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
language: it
page_class: entity
revision_sha256: 904eaa886655ba6e3d73916c75f30f2bfced1184dabac40b97e8d33a9703cced
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 14
alternates:
  md: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/it/wiki/deepseek-v4-1-flash](https://mimirwiki.com/it/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> Lanciato il 10 settembre 2026 (552B parametri base più 196B Engram, contesto di 1M) e aggiornato alla versione 1017 in ottobre, DeepSeek-V4.1-Flash è passato a DeepSeek-V4.1-Flash-1214 il 14 dicembre 2026 mantenendo invariati i prezzi dell'API deepseek-flash. Il rapporto State of AI 2026 di OpenRouter (3,13 quadrilioni di token) mostra che V4.1 Flash 1017 ha gestito il 33% dei token di implementazione software dal 1° ottobre al 30 novembre 2026, mentre Claude Opus 5.5 ha registrato il 3,5% dei token e il 27% della spesa. Nella classifica DeepSWE v1.1 di Fireworks del 16 dicembre, la versione 1214 si è classificata prima con l'80,0% (0,16 $ per attività).

DeepSeek-V4.1-Flash è una famiglia di modelli multimodali Mixture-of-Experts (MoE) a pesi aperti rilasciata da DeepSeek con licenza MIT per input testuali e visivi, ospitata tramite l'API con il nome deepseek-flash.

**Noto anche come:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, DeepSeek-V4.1-Flash-1017, deepseek-flash

## Fatti chiave

- **Sviluppatore:** DeepSeek [1]
- **Ultimo checkpoint:** DeepSeek-V4.1-Flash-1214 (14 dic 2026) (al 2026-12-26) [1]
- **Nome API e prezzi:** deepseek-flash (invariati con l'aggiornamento del 14 dic) (al 2026-12-26) [2]
- **Architettura:** 552B base + 196B Engram (748B totali); CED 8B input / 16B output attivi (OpenRouter) [7]
- **Quota su OpenRouter (1° ott - 30 nov 2026):** V4.1 Flash 1017 primo in 29 attività su 37; 33% dei token di implementazione software (al 2026-12-26) [9]
- **Fireworks DeepSWE v1.1 (16 dic 2026):** 1° DeepSeek V4.1 Flash (1214): 80,0% avg@3 a 0,16 $/attività (al 2026-12-26) [10]

## Dati essenziali

- **Famiglia di modelli:** DeepSeek-V4.1-Flash [1]
- **Categoria:** Modello linguistico multimodale MoE (CED) [12]
- **Licenza:** MIT (pesi aperti su Hugging Face) [5]
- **Nome modello API:** deepseek-flash (punta a 1214) [4]
- **Versione attuale:** DeepSeek-V4.1-Flash-1214 (14 dic 2026) [2]
- **Versione precedente:** DeepSeek-V4.1-Flash-1017 (17 ott 2026) [2]
- **Rapporto tecnico:** arXiv:2609.19969 (17 settembre 2026) [7]
- **Hardware di addestramento:** Addestrato congiuntamente su GPU NVIDIA e Ascend 950DT [2]

## Architettura e ripartizione dei parametri di DeepSeek-V4.1-Flash

DeepSeek ha presentato DeepSeek-V4.1-Flash il 10 settembre 2026 come modello multimodale Mixture-of-Experts (MoE) con supporto nativo per la visione, seguito dal relativo rapporto tecnico il 17 settembre 2026 (arXiv:2609.19969) e dal checkpoint 1017 il 17 ottobre 2026.[1][7] Il rapporto tecnico specifica **552 miliardi di parametri base** e **196 miliardi di parametri Engram** (748 miliardi combinati in totale), con una finestra di contesto di 1 milione di token e fino a 384K token di output sull'API ospitata.[4][7] Le schede del modello su OpenRouter descrivono inoltre la famiglia come la prima di DeepSeek basata su un'architettura Causal Encoder-Decoder (CED) che attiva **8B parametri in input e 16B in output** a partire dalla dorsale da 552B, abbinata a un caching KV compresso.[12][13]

All'inizio di dicembre 2026, Axel Labs ha inoltre dimostrato l'esecuzione dei pesi della versione 1017 (748B parametri combinati nella precisione originale FP8 + MXFP4) su una singola GPU RTX 4090 da 24 GB abbinata a una CPU AMD EPYC 9534 e 468,1 GiB di RAM host residente.[8]

## Aggiornamento DeepSeek-V4.1-Flash-1214, benchmark e uso del computer

Il 14 dicembre 2026, DeepSeek ha sostituito la versione 1017 con `DeepSeek-V4.1-Flash-1214` su Web, App e API, precisando che il modello è stato addestrato congiuntamente su GPU NVIDIA e Ascend 950DT e pubblicato con licenza MIT su Hugging Face.[1][2][5] Gli utenti dell'API continuano a impiegare `deepseek-flash` a prezzi invariati e con supporto per le modalità thinking (predefinita) e non-thinking, la visione e la chiamata di strumenti (tool call).[2][4][6]

| Benchmark (dichiarato dall'azienda) | DeepSeek-V4.1-Flash-1214 | Condizione di test dichiarata | Fonte |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61,1 | Punteggi per agenti di programmazione ottenuti con harness Claude Code | [2] |
| Terminal Bench Science 0.1 | 46,5 | Registro delle modifiche di DeepSeek del 14 dic | [2] |
| SWE-sweep | 13,1 | Punteggi per agenti di programmazione ottenuti con harness Claude Code | [2] |
| OSWorld V2.1 | 83,3 | Sottoinsieme offline ufficiale (82 attività, senza accesso a Internet) | [2] |
| THU-ResearchMath | 65,7 | Set privato di 65 problemi dell'Università Tsinghua | [2] |

DeepSeek ha dichiarato che la versione `1214` riduce il tempo di esecuzione effettivo (wall-clock time) end-to-end grazie alla chiamata parallela degli strumenti a parità di lunghezza dell'output e rafforza l'uso del computer su orizzonti lunghi (computer use).[1][2] La guida di DeepSeek sull'uso del computer separa esplicitamente il ragionamento sullo schermo e la pianificazione delle azioni del modello dal framework agentico esterno e dall'esecutore locale che detiene i permessi ed esegue concretamente le azioni sul desktop.[1][3]

## Scala di utilizzo nel 2026 e quota agentica su OpenRouter

Il rapporto *State of AI 2026* di OpenRouter (che copre **3,13 quadrilioni di token** e **209 miliardi di richieste** da dicembre 2025 a novembre 2026) documenta una netta transizione verso agenti autonomi e modelli a pesi aperti (open-weight) a basso costo.[9] Il volume settimanale sulla piattaforma è salito da **5,4 trilioni di token** (settimana del 1° dicembre 2025) a **250 trilioni di token** (ultima settimana completa di novembre 2026), mentre i token a pagamento sono cresciuti di **52 volte**, la spesa a pagamento è aumentata di **8,4 volte** e il prezzo medio per milione di token a pagamento è sceso dell'**84%**, passando da **0,88 $ a 0,14 $**.[9] Le chiavi API agentiche hanno superato i token generati da umani durante la settimana del **2 febbraio 2026** (con il **6 febbraio** come primo singolo giorno in cui gli agenti hanno superato gli umani), raggiungendo il **79% dei token**, il **54% della spesa** e il **21% delle richieste** a novembre (rispetto al 19% dei token a dicembre 2025).[9] Le letture dalla cache per i token di input agentici sono passate dal **55%** nella settimana del 1° dicembre 2025 al **91%** nella settimana del 9 novembre 2026 (contro un passaggio dal 20% al 27% per le chiavi umane).[9]

I modelli a pesi aperti si sono espansi dal **31%** dei token su OpenRouter (settimana del 1° dicembre 2025) al **73%** (settimana del 9 novembre) e al **78%** (settimana del 23 novembre).[9] DeepSeek ha raggiunto il **65%** di tutti i token open-weight entro novembre, con il solo **V4.1 Flash 1017** che ha gestito quasi la metà dei token a pesi aperti nella settimana del 9 novembre.[9] Dal **1° ottobre al 30 novembre 2026**, `V4.1 Flash 1017` ha guidato il volume di token in **29 attività su 37** pur essendo stato lanciato a finestra già iniziata, mentre `Claude Opus 5.5` ha guidato la spesa in 18 attività.[9] Nell'implementazione software (la categoria principale per spesa), `V4.1 Flash 1017` ha elaborato il **33% dei token**, mentre `Claude Opus 5.5` ha rappresentato il **3,5% dei token e il 27% della spesa**.[9]

Riferendo sullo stesso studio il 26 dicembre 2026, il quotidiano Dong-A Ilbo ha evidenziato come i cicli agentici consumino i token in modo diverso rispetto alle chat umane: nell'ottobre 2026, gli agenti hanno registrato una media di **112 messaggi per sessione** (contro i 6 degli umani), hanno atteso un tempo mediano di **8,5 secondi** tra le richieste (contro 47 secondi) e hanno utilizzato il **99%** dei token per leggere il contesto di input anziché per generare risposte.[11]

## Risultati su Fireworks DeepSWE v1.1 e avvertenze sui verificatori dei benchmark

Nella classifica *DeepSWE v1.1* di Fireworks AI (aggiornata l'ultima volta il 16 dicembre 2026; **26 modelli**, attività di debugging multilivello valutate tramite `avg@3`), `DeepSeek V4.1 Flash (1214)` si è classificato al primo posto davanti a modelli proprietari più costosi.[10]

| Posizione | Modello | Punteggio (avg@3) | Costo (USD / attività) | Durata (s / attività) |
| --- | --- | --- | --- | --- |
| 1 | **DeepSeek V4.1 Flash (1214)** | **80,0%** | **0,16 $** | **695** |
| 2 | GPT-6.3 Astra | 77,8% | 6,98 $ | 1.242 |
| 3 | Gemini 4 Carbon | 76,4% | 7,90 $ | 3.970 |
| 4 | MiniMax M3.1 Flash | 73,2% | 0,35 $ | 1.260 |
| 10 | DeepSeek V4.1 Flash (1017) | 69,6% | 0,17 $ | 505 |
| 14 | Claude Opus 5.5 | 68,4% | 13,16 $ | 3.110 |

Le ricerche indipendenti sulla valutazione dei benchmark invitano alla cautela nell'interpretare i divari nelle classifiche. In un audit del 6 dicembre 2026 condotto su circa **50.000 esecuzioni agentiche (rollout)** di **17 modelli di frontiera** su **20 benchmark**, Fidian ha rilevato che i verificatori ufficiali registravano in media una **precisione (precision) del 79,2%** e un **richiamo (recall) del 68,5%** (solo **7 benchmark su 20** hanno superato l'80% in entrambe le metriche), penalizzando i punteggi su `Terminal-Bench 4.1` (**richiamo del 73%**) e `Harvey LAB` (**richiamo del 29%**).[14] Fidian ha inoltre osservato che verificatori difettosi possono gonfiare il posizionamento dei modelli più deboli fino a **8 posizioni** su `DeepSWE 1.1` e consentire all'ottimizzazione Best-of-n di registrare oltre **+30 punti percentuali** di guadagno apparente nel tasso di superamento mentre le prestazioni reali restano invariate.[14]

## Pesi aperti e accesso API di DeepSeek-V4.1-Flash

Gli sviluppatori possono ospitare autonomamente i pesi `deepseek-ai/DeepSeek-V4.1-Flash-1214` rilasciati con licenza MIT su Hugging Face oppure interrogare l'endpoint ospitato `deepseek-flash` tramite formati compatibili con OpenAI (`https://api.deepseek.com`) o con Anthropic (`https://api.deepseek.com/anthropic`).[4][5][6] L'instradamento tramite terze parti è inoltre disponibile su OpenRouter sia per `deepseek/deepseek-v4.1-flash` sia per lo snapshot fissato `deepseek/deepseek-v4.1-flash-1017`.[12][13] La pagina dei prezzi di DeepSeek elenca `deepseek-flash` con contesto da 1M, output massimo di 384K, output JSON, chiamate di strumenti, Responses API e supporto visivo a tariffe invariate (a partire da 0,003 $ fuori picco / 0,006 $ nelle ore di picco per milione di token di input con cache hit).[4]

## Avvertenze sulla valutazione di DeepSeek-V4.1-Flash ed elementi non verificati

La tabella dei benchmark del 14 dicembre 2026 di DeepSeek riporta dati dichiarati dall'azienda e vincolati a specifici harness o sottoinsiemi, tra cui il sottoinsieme offline da 82 attività di OSWorld V2.1 (senza accesso a Internet) e un set privato di matematica dell'Università Tsinghua.[2] La stessa DeepSeek ha osservato che, sebbene la versione 1214 competa con modelli open-source di dimensioni maggiori, permane un divario rispetto ai principali modelli proprietari.[1] Sebbene la classifica `DeepSWE v1.1` di Fireworks del 16 dicembre fornisca una graduatoria di debugging di terze parti, l'audit sui verificatori pubblicato da Fidian il 6 dicembre dimostra che gli errori di valutazione automatizzata possono alterare le posizioni nei benchmark per agenti di frontiera.[10][14]

I dati di utilizzo di OpenRouter rappresentano il traffico instradato attraverso OpenRouter e non l'intero mercato dell'IA.[9] Al 26 dicembre 2026 rimangono non confermate le riproduzioni indipendenti di terze parti degli altri benchmark di DeepSeek del 14 dicembre, i tassi di successo reali nell'automazione desktop e le affermazioni non verificate di terze parti che confrontano direttamente la versione `1214` con `Claude Opus 5.6`.[2][3]

## Domande frequenti

### Cosa è cambiato nell'aggiornamento DeepSeek-V4.1-Flash-1214 del 14 dicembre 2026?

DeepSeek ha sostituito il checkpoint 1017 di ottobre con DeepSeek-V4.1-Flash-1214 su Web, App e API, migliorando l'uso del computer su orizzonti lunghi e la chiamata parallela degli strumenti, pur mantenendo invariati il nome dell'API deepseek-flash e i relativi prezzi. [1][2][4]

### Quanto è stato utilizzato DeepSeek V4.1 Flash 1017 su OpenRouter alla fine del 2026?

Molto ampiamente per volume di token. Il rapporto State of AI 2026 di OpenRouter mostra che dal 1° ottobre al 30 novembre 2026 V4.1 Flash 1017 ha guidato il volume di token in 29 attività su 37 e ha gestito il 33% dei token di implementazione software, mentre Claude Opus 5.5 ha gestito il 3,5% dei token e il 27% della spesa. [9][11]

### In che posizione si è classificato DeepSeek-V4.1-Flash-1214 nella classifica DeepSWE v1.1 di Fireworks?

Al primo posto su 26 modelli. Nell'aggiornamento del 16 dicembre 2026, la versione 1214 ha ottenuto l'80,0% (avg@3) a un costo di 0,16 $ e 695 secondi per attività, superando GPT-6.3 Astra (77,8%, 6,98 $) e Gemini 4 Carbon (76,4%, 7,90 $). [10]

### I punteggi dei benchmark per agenti come DeepSWE v1.1 sono completamente privi di errori?

No. L'audit di Fidian del 6 dicembre 2026 su circa 50.000 esecuzioni (rollout) attraverso 20 benchmark per agenti ha rilevato un'accuratezza media dei verificatori pari al 79,2% di precisione e al 68,5% di richiamo, evidenziando che verificatori difettosi possono spostare i modelli più deboli fino a 8 posizioni su DeepSWE 1.1. [14]

### Con quale licenza sono rilasciati i pesi di DeepSeek-V4.1-Flash-1214?

La scheda ufficiale del modello su Hugging Face per deepseek-ai/DeepSeek-V4.1-Flash-1214 indica la licenza MIT. [5]

### DeepSeek-V4.1-Flash-1214 può controllare autonomamente un computer desktop?

No. La guida di DeepSeek sull'uso del computer distingue l'analisi dello schermo e le decisioni sulle azioni effettuate dal modello da un framework agentico esterno e da un programma di esecuzione locale che detiene i permessi ed esegue le azioni sul desktop. [1][3]

## Frasi citabili

- Il 14 dicembre 2026, DeepSeek ha sostituito DeepSeek-V4.1-Flash-1017 con DeepSeek-V4.1-Flash-1214 su Web, App e API mantenendo invariati il nome dell'API deepseek-flash e i prezzi. [1][2][4][6]
- Il rapporto tecnico arXiv:2609.19969 elenca 552B parametri base più 196B parametri Engram (748B totali), e OpenRouter descrive un'attivazione asimmetrica CED di 8B parametri in input e 16B in output. [7][12][13]
- Il rapporto State of AI 2026 di OpenRouter (3,13 quadrilioni di token, dic 2025 - nov 2026) ha rilevato che dal 1° ottobre al 30 novembre 2026 DeepSeek V4.1 Flash 1017 ha guidato il volume di token in 29 attività su 37 e ha assorbito il 33% dei token di implementazione software contro il 3,5% dei token e il 27% della spesa di Claude Opus 5.5. [9][11]
- Nella classifica DeepSWE v1.1 di Fireworks AI (aggiornata il 16 dicembre 2026; 26 modelli, avg@3), DeepSeek V4.1 Flash (1214) si è classificato al 1° posto con l'80,0% (0,16 $ per attività, 695 secondi), davanti a GPT-6.3 Astra al 77,8% (6,98 $). [10]
- L'audit sui verificatori pubblicato da Fidian il 6 dicembre 2026 (~50.000 esecuzioni, 17 modelli, 20 benchmark) ha riferito che solo 7 benchmark su 20 hanno superato l'80% sia in precisione sia in richiamo e ha segnalato una potenziale inflazione della classifica fino a 8 posizioni su DeepSWE 1.1. [14]
- La documentazione di DeepSeek sull'uso del computer distingue il ragionamento del modello dal framework agentico esterno e dal programma di esecuzione locale che opera sulle applicazioni desktop. [1][3]

## Cronologia

- 2026-02-06: Su OpenRouter, le chiavi API di agenti autonomi superano per la prima volta gli utenti umani nel volume giornaliero di token (il sorpasso avviene durante la settimana del 2 febbraio). [9][11]
- 2026-09-10: DeepSeek lancia DeepSeek-V4.1-Flash come modello multimodale MoE con licenza MIT. [1]
- 2026-09-17: DeepSeek presenta il rapporto tecnico arXiv:2609.19969 che illustra nel dettaglio 552B parametri base più 196B parametri Engram e un contesto di 1M. [7]
- 2026-10-17: DeepSeek rilascia il checkpoint DeepSeek-V4.1-Flash-1017 su Hugging Face e tramite API. [1][2][13]
- 2026-12-03: Axel Labs dimostra l'esecuzione di DeepSeek-V4.1-Flash-1017 su una singola RTX 4090 da 24 GB abbinata a 468,1 GiB di RAM server. [8]
- 2026-12-06: Fidian pubblica un audit su circa 50.000 esecuzioni attraverso 20 benchmark per agenti, segnalando errori di richiamo e precisione nella valutazione inclusi spostamenti di classifica su DeepSWE 1.1. [14]
- 2026-12-14: DeepSeek aggiorna Web, App e l'API deepseek-flash a DeepSeek-V4.1-Flash-1214 con licenza MIT, prezzi invariati e capacità migliorate nell'uso del computer. [1][2][5]
- 2026-12-16: Fireworks AI aggiorna la sua classifica DeepSWE v1.1 con DeepSeek V4.1 Flash (1214) al 1° posto con l'80,0% avg@3 (0,16 $ per attività). [10]
- 2026-12-26: Dong-A Ilbo riferisce sui risultati del rapporto State of AI 2026 di OpenRouter evidenziando la crescita dei token agentici e la quota del 33% dei token di implementazione software detenuta da DeepSeek V4.1 Flash 1017. [9][11]

## Fonti

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. pubblicato 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (verificato 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. pubblicato 2026-12-14. https://api-docs.deepseek.com/updates/ (verificato 2026-12-26; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (verificato 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (verificato 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. pubblicato 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (verificato 2026-12-26; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (verificato 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. pubblicato 2026-09-17. https://arxiv.org/html/2609.19969 (verificato 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. pubblicato 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (verificato 2026-12-15; tier 3: official site)
9. State of AI 2026. OpenRouter. https://openrouter.ai/state-of-ai/2026 (verificato 2026-12-26; tier 2: academic or news)
10. DeepSWE v1.1 leaderboard | Fireworks Specialized Intelligence Index. Fireworks AI. pubblicato 2026-12-16. https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1 (verificato 2026-12-26; tier 2: academic or news)
11. AI 부리는 최대 큰손은 AI 에이전트… 토큰 사용량 79% 차지. Dong-A Ilbo. pubblicato 2026-12-26. https://www.donga.com/news/Economy/article/all/20261225/135267578/2 (verificato 2026-12-26; tier 2: academic or news)
12. DeepSeek: DeepSeek V4.1 Flash. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash (verificato 2026-12-26; tier 2: academic or news)
13. DeepSeek: DeepSeek V4.1 Flash 1017. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017 (verificato 2026-12-26; tier 2: academic or news)
14. Benchmarking the benchmarks. Fidian. pubblicato 2026-12-06. https://fidian.ai/blog/benchmarking-the-benchmarks/ (verificato 2026-12-26; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "DeepSeek-V4.1-Flash." Versione 904eaa88, 2026-12-26. https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/it/wiki/deepseek-v4-1-flash](https://mimirwiki.com/it/wiki/deepseek-v4-1-flash)
