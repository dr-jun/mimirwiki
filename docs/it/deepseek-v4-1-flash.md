---
title: "DeepSeek-V4.1-Flash"
subtitle: "Famiglia di modelli multimodali MoE a pesi aperti di DeepSeek, aggiornata a DeepSeek-V4.1-Flash-1214 il 14 dicembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
language: it
page_class: entity
revision_sha256: 781a0ba9cf465ceca1369e36f247e16c661f16644f0ed131c79be394a2780f1e
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> Lanciato il 10 settembre 2026 (con 552B parametri base più 196B Engram e finestra di contesto da 1M di token) e aggiornato al checkpoint 1017 a ottobre, DeepSeek-V4.1-Flash è passato il 14 dicembre 2026 a DeepSeek-V4.1-Flash-1214 su Web, App e API mantenendo invariati il nome API deepseek-flash e i prezzi. La versione 1214 con licenza MIT migliora l'uso prolungato del computer e le chiamate parallele di strumenti, riportando 83.3 sul sottoinsieme offline da 82 attività di OSWorld V2.1.

DeepSeek-V4.1-Flash è una famiglia di modelli multimodali Mixture-of-Experts (MoE) a pesi aperti rilasciata da DeepSeek con licenza MIT per input testuali e visivi, offerta tramite il nome API deepseek-flash.

**Noto anche come:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, deepseek-flash

## Fatti chiave

- **Sviluppatore:** DeepSeek [1]
- **Ultimo checkpoint:** DeepSeek-V4.1-Flash-1214 (14 dic 2026) (al 2026-12-15) [1]
- **Nome API e prezzi:** deepseek-flash (invariati con l'aggiornamento del 14 dic) (al 2026-12-15) [2]
- **Architettura:** 552B base + 196B Engram (748B totali), MoE [7]
- **Licenza e contesto:** Licenza MIT / contesto 1M, output max 384K (al 2026-12-15) [4]

## Dati essenziali

- **Famiglia di modelli:** DeepSeek-V4.1-Flash [1]
- **Categoria:** Modello linguistico multimodale MoE [4]
- **Licenza:** MIT (pesi aperti su Hugging Face) [5]
- **Nome modello API:** deepseek-flash (punta a 1214) [4]
- **Versione attuale:** DeepSeek-V4.1-Flash-1214 (14 dic 2026) [2]
- **Versione precedente:** DeepSeek-V4.1-Flash-1017 (17 ott 2026) [2]
- **Rapporto tecnico:** arXiv:2609.19969 (17 settembre 2026) [7]
- **Hardware di addestramento:** Addestrato congiuntamente su GPU NVIDIA e Ascend 950DT [2]

## Architettura e ripartizione dei parametri di DeepSeek-V4.1-Flash

DeepSeek ha introdotto DeepSeek-V4.1-Flash il 10 settembre 2026 come modello multimodale Mixture-of-Experts (MoE) con supporto nativo alla visione, seguito dal rapporto tecnico il 17 settembre 2026 (arXiv:2609.19969) e dal checkpoint 1017 il 17 ottobre 2026.[1][7] Il rapporto tecnico specifica **552 miliardi di parametri base** e **196 miliardi di parametri Engram** (748 miliardi complessivi), con una finestra di contesto di 1 milione di token e fino a 384K token di output sull'API ospitata.[4][7]

All'inizio di dicembre 2026, Axel Labs ha inoltre dimostrato l'esecuzione dei pesi 1017 (748B parametri combinati nella precisione originale FP8 + MXFP4) su una singola GPU RTX 4090 da 24 GB abbinata a una CPU AMD EPYC 9534 e a 468.1 GiB di RAM residente sull'host.[8]

## Aggiornamento DeepSeek-V4.1-Flash-1214, benchmark e uso del computer

Il 14 dicembre 2026, DeepSeek ha sostituito la versione 1017 con `DeepSeek-V4.1-Flash-1214` su Web, App e API, indicando che il modello è stato addestrato congiuntamente su GPU NVIDIA e Ascend 950DT e pubblicato con licenza MIT su Hugging Face.[1][2][5] Chi chiama l'API continua a usare `deepseek-flash` a prezzi invariati e con supporto sia alla modalità di ragionamento (predefinita) sia a quella senza ragionamento, oltre a visione e chiamate di strumenti.[2][4][6]

| Benchmark (dichiarato dall'azienda) | DeepSeek-V4.1-Flash-1214 | Condizione di test riportata | Fonte |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | Punteggi di agente di codice ottenuti con l'harness Claude Code | [2] |
| Terminal Bench Science 0.1 | 46.5 | Registro modifiche DeepSeek del 14 dicembre | [2] |
| SWE-sweep | 13.1 | Punteggi di agente di codice ottenuti con l'harness Claude Code | [2] |
| OSWorld V2.1 | 83.3 | Sottoinsieme offline ufficiale (82 attività, senza accesso internet) | [2] |
| THU-ResearchMath | 65.7 | Set privato di 65 problemi dell'Università Tsinghua | [2] |

DeepSeek ha dichiarato che `1214` riduce il tempo effettivo end-to-end tramite chiamate parallele di strumenti a parità di lunghezza dell'output e potenzia l'uso prolungato del computer.[1][2] La guida all'uso del computer di DeepSeek separa esplicitamente il ragionamento sullo schermo e la pianificazione delle azioni del modello dal framework di agente esterno e dall'esecutore locale che detiene i permessi ed esegue le azioni reali sul desktop.[1][3]

## Pesi aperti e accesso API di DeepSeek-V4.1-Flash

Gli sviluppatori possono ospitare in proprio i pesi con licenza MIT `deepseek-ai/DeepSeek-V4.1-Flash-1214` da Hugging Face oppure chiamare l'endpoint ospitato `deepseek-flash` tramite formati compatibili con OpenAI (`https://api.deepseek.com`) o Anthropic (`https://api.deepseek.com/anthropic`).[4][5][6] La pagina dei prezzi di DeepSeek elenca `deepseek-flash` con contesto 1M, output massimo 384K, output JSON, chiamate di strumenti, Responses API e supporto alla visione a tariffe invariate (a partire da $0.003 fuori punta / $0.006 in fascia di punta per 1M di token di input con cache hit).[4]

## Avvertenze di valutazione ed elementi non verificati di DeepSeek-V4.1-Flash

Tutti i dati dei benchmark del 14 dicembre 2026 provengono dalle note di rilascio di DeepSeek e riflettono harness o sottoinsiemi specifici, tra cui il sottoinsieme offline da 82 attività di OSWorld V2.1 (senza accesso internet) e un set privato di matematica dell'Università Tsinghua.[2] La stessa DeepSeek ha riconosciuto che, pur competendo 1214 con modelli open source più grandi, resta un divario rispetto ai principali modelli proprietari.[1]

Al 15 dicembre 2026, riproduzioni indipendenti di terze parti dei benchmark 1214, confronti su suite complete con modelli concorrenti, tassi reali di successo nell'automazione desktop e compatibilità tra framework di agenti di terze parti non sono stati verificati.[2][3]

## Domande frequenti

### Che cosa è cambiato nell'aggiornamento DeepSeek-V4.1-Flash-1214 del 14 dicembre 2026?

DeepSeek ha sostituito il checkpoint 1017 di ottobre con DeepSeek-V4.1-Flash-1214 su Web, App e API, introducendo un uso del computer a lungo orizzonte più solido e chiamate parallele di strumenti, mantenendo invariati il nome API deepseek-flash e i prezzi. [1][2][4]

### Con quale licenza sono rilasciati i pesi di DeepSeek-V4.1-Flash-1214?

La scheda ufficiale del modello su Hugging Face per deepseek-ai/DeepSeek-V4.1-Flash-1214 riporta la licenza MIT. [5]

### Come è stato valutato il punteggio dichiarato di 83.3 su OSWorld V2.1?

Il registro delle modifiche di DeepSeek specifica che il punteggio di 83.3 è stato valutato sul sottoinsieme offline ufficiale di 82 attività senza accesso internet, e non è stata verificata una riproduzione indipendente di terze parti. [2]

### DeepSeek-V4.1-Flash-1214 può controllare un computer desktop da solo?

No. La guida all'uso del computer di DeepSeek distingue l'analisi dello schermo e le decisioni di azione del modello da un framework di agente esterno e un programma di esecuzione locale che detiene i permessi ed esegue le azioni sul desktop. [1][3]

## Frasi citabili

- Il 14 dicembre 2026, DeepSeek ha sostituito DeepSeek-V4.1-Flash-1017 con DeepSeek-V4.1-Flash-1214 su Web, App e API mantenendo invariati il nome API deepseek-flash e i prezzi. [1][2][4][6]
- DeepSeek-V4.1-Flash-1214 è stato addestrato congiuntamente su GPU NVIDIA e Ascend 950DT e pubblicato su Hugging Face con licenza MIT. [2][5]
- DeepSeek ha riferito che 1214 usa chiamate parallele di strumenti per ridurre il tempo effettivo delle attività e ha ottenuto 83.3 sul sottoinsieme offline da 82 attività di OSWorld V2.1 e 61.1 su Terminal Bench 4.1. [1][2]
- La documentazione sull'uso del computer di DeepSeek distingue il ragionamento del modello dal framework di agente esterno e dal programma di esecuzione locale che opera le applicazioni desktop. [1][3]
- Il rapporto tecnico arXiv:2609.19969 specifica 552B parametri base e 196B parametri Engram (748B totali), e l'API ospitata supporta una finestra di contesto 1M e un output massimo di 384K. [4][7]

## Cronologia

- 2026-09-10: DeepSeek lancia DeepSeek-V4.1-Flash come modello multimodale MoE con licenza MIT. [1]
- 2026-09-17: DeepSeek pubblica il rapporto tecnico arXiv:2609.19969 con 552B parametri base più 196B Engram e contesto 1M. [7]
- 2026-10-17: DeepSeek rilascia il checkpoint DeepSeek-V4.1-Flash-1017 su Hugging Face e API. [1][2]
- 2026-12-03: Axel Labs dimostra l'esecuzione di DeepSeek-V4.1-Flash-1017 su una RTX 4090 da 24 GB più 468.1 GiB di RAM server. [8]
- 2026-12-14: DeepSeek aggiorna Web, App e l'API deepseek-flash a DeepSeek-V4.1-Flash-1214 con licenza MIT, prezzi invariati e uso del computer migliorato. [1][2][5]

## Fonti

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. pubblicato 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (verificato 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. pubblicato 2026-12-14. https://api-docs.deepseek.com/updates/ (verificato 2026-12-15; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (verificato 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (verificato 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. pubblicato 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (verificato 2026-12-15; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (verificato 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. pubblicato 2026-09-17. https://arxiv.org/html/2609.19969 (verificato 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. pubblicato 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (verificato 2026-12-15; tier 3: official site)

## Cita questa pagina

Mimirwiki. "DeepSeek-V4.1-Flash." Versione 781a0ba9, 2026-12-15. https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/it/wiki/deepseek-v4-1-flash](https://mimirwiki.com/it/wiki/deepseek-v4-1-flash)
