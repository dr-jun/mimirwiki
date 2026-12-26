---
title: "Nanolize (NVlabs/nanolize)"
subtitle: "Framework open source con licenza Apache-2.0 di NVIDIA Research per ridurre le codebase per agenti di codifica IA e produrre film 3D tramite Nano Code2Video"
canonical_url: https://mimirwiki.com/it/wiki/nanolize
language: it
page_class: entity
revision_sha256: 32b5cb9705b9141778b7e54f9bb69f7ff90e6334fc51a42e53216d884f85fedd
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/nanolize.md
  txt: https://mimirwiki.com/it/wiki/nanolize.txt
  json: https://mimirwiki.com/it/wiki/nanolize.json
  jsonld: https://mimirwiki.com/it/wiki/nanolize.jsonld
translations:
  en: https://mimirwiki.com/wiki/nanolize
  ko: https://mimirwiki.com/ko/wiki/nanolize
  ja: https://mimirwiki.com/ja/wiki/nanolize
  zh: https://mimirwiki.com/zh/wiki/nanolize
  es: https://mimirwiki.com/es/wiki/nanolize
  de: https://mimirwiki.com/de/wiki/nanolize
  fr: https://mimirwiki.com/fr/wiki/nanolize
  pt: https://mimirwiki.com/pt/wiki/nanolize
  ru: https://mimirwiki.com/ru/wiki/nanolize
  hi: https://mimirwiki.com/hi/wiki/nanolize
  ar: https://mimirwiki.com/ar/wiki/nanolize
---

> Canonical page: [https://mimirwiki.com/it/wiki/nanolize](https://mimirwiki.com/it/wiki/nanolize)

# Nanolize (NVlabs/nanolize)

> Rilasciato da NVIDIA Research (NVlabs) nel dicembre 2026 con licenza Apache-2.0, Nanolize separa la riscrittura dei repository dalla verifica, congelando i controlli comportamentali sulla codebase originale prima di testare le riscritture compatte. Nel preprint arXiv del 7 dicembre 2026 (arXiv:2612.10354, non ancora sottoposto a revisione paritaria), gli autori riportano una riduzione media dei token di codice del 45,3% su nove repository (715 controlli congelati) e del 58,8% su altri 14 repository in sette linguaggi (603 controlli), oltre a un taglio del 36,0% nella demo su Detectron2 (222 controlli). Al 26 dicembre 2026, il repository GitHub registrava 3.363 stelle, 249 fork e nessuna release taggata.

Nanolize (NVlabs/nanolize) è un framework open source con licenza Apache-2.0 rilasciato da NVIDIA Research nel dicembre 2026 che utilizza agenti di intelligenza artificiale per riscrivere repository software in codebase più compatte e conformi al comportamento originale, riducendo il costo in token e il carico cognitivo per gli agenti di programmazione. Lo stesso repository distribuisce anche Nano Code2Video, una skill e un harness multi-agente basato su Slurm che genera film 3D in Blender a partire da istruzioni scritte (brief).

**Noto anche come:** nanolize, NVlabs/nanolize, Nano Code2Video

## Fatti chiave

- **Sviluppatore e licenza:** NVIDIA Research (NVlabs), Apache-2.0 [5]
- **Rapporto tecnico:** arXiv:2612.10354 (preprint del 7 dic 2026, non sottoposto a peer review) [1]
- **Metriche del repository:** 3.363 stelle, 249 fork, 0 release taggate (al 26 dic 2026) (al 2026-12-26) [3]
- **Riduzione dei token dichiarata dagli autori:** Media 45,3% (9 repo), media 58,8% (14 repo); demo Detectron2 -36,0% (222 controlli) [1]
- **Strumenti complementari inclusi:** nano-skill e Nano Code2Video (skill + harness Slurm multi-agente) [4]

## Dati essenziali

- **Nome:** Nanolize (NVlabs/nanolize) [3]
- **Organizzazione:** NVIDIA Research (NVlabs) [5]
- **Licenza:** Apache License 2.0 [5]
- **Linguaggio principale:** Python [3]
- **Creazione del repository:** 4 dicembre 2026 [3]
- **Release taggate:** Nessuna pubblicata (al 26 dicembre 2026) [7]
- **Preprint:** arXiv:2612.10354v1 (7 dicembre 2026) [2]
- **Autore principale:** Yukang Chen (con 13 coautori, tra cui Song Han) [1]

## Panoramica di Nanolize e separazione tra riscrittura e verifica

Nanolize (`NVlabs/nanolize`) è stato creato su GitHub il 4 dicembre 2026 con licenza **Apache License 2.0** (copyright NVIDIA Corporation & Affiliates) per contrastare l'eccesso di codice (software bloat) che fa aumentare i costi in token quando gli agenti di codifica IA leggono, modificano ed eseguono i repository.[3][5] Il preprint associato *Nanolize Code with Agents* (`arXiv:2612.10354`, presentato il 7 dicembre 2026 da Yukang Chen, Weian Mao, Yi Ge e 11 coautori tra cui Song Han) sostiene che la semplice riduzione del numero di righe lascia intatti livelli di compatibilità, diramazioni opzionali e astrazioni frammentate.[1][2]

Al contrario, Nanolize separa la **riscrittura** dalla **verifica**.[1] Un agente ricostruisce da zero il repository di destinazione basandosi su una specifica comportamentale derivata dalla codebase originale (mantenendo tutte le funzionalità o un sottoinsieme selezionato), mentre i test e gli output di riferimento del repository originale vengono rafforzati e congelati come controlli comportamentali prima che qualsiasi codice riscritto venga testato.[1] Il repository include inoltre `nano-skill`, descritto come uno strumento per aiutare gli agenti a scrivere codice snello fin dall'inizio.[4]

## Riduzione del codice dichiarata dagli autori e risultati su Detectron2

Tutti i risultati quantitativi pubblicati provengono dal preprint arXiv degli autori del 7 dicembre 2026 e dalla pagina ufficiale del progetto, e non da valutazioni indipendenti di terze parti.[1][6]

- **Nove repository open source**: la dimensione media del codice misurata in token è diminuita del **45,3%**, superando tutti i **715 controlli comportamentali congelati**.[1]
- **14 repository aggiuntivi (sette linguaggi, tra cui C, C++, Rust e Go)**: la dimensione media del codice è scesa del **58,8%**, superando tutti i **603 controlli comportamentali congelati**.[1]
- **Demo del progetto su Detectron2**: nella pagina ufficiale del progetto, la riscrittura di Detectron2 ha ridotto i **576.472** token originali del **36,0%**, superando **222** controlli comportamentali.[6]
- **Comprensione a valle da parte degli agenti**: in compiti separati di comprensione del codice su Detectron2, il preprint riporta che gli agenti di programmazione hanno consumato il **36,5% di token in meno** utilizzando la codebase riscritta rispetto all'originale.[1]

## Skill e harness Nano Code2Video e costi di produzione dichiarati

Accanto alla semplificazione del codice, il repository `NVlabs/nanolize` include **Nano Code2Video**, che trasforma una descrizione scritta (brief) in un film renderizzato con Blender tramite una skill ad agente singolo (`nano-code2video/skill/`) o un harness Slurm multi-agente (`nano-code2video/harness/`).[4] Il file README del progetto pubblica i seguenti dati autodichiarati per sette singole produzioni dimostrative.[4]

| Film | Durata | Sessioni agente | Token (M) | Costo modello (USD) | Ore GPU |
| --- | --- | --- | --- | --- | --- |
| Apollo 11 | 232s | 14.271 | 23.381 | $14.660,39 | 500,43 |
| Rally in the Rain | 40s | 515 | 6.281 | $4.518,60 | 731,30 |
| Space Elevator | 28s | 1.103 | 1.833 | $1.211,43 | 39,44 |
| Nano Interstellar | 30s | 761 | 1.039 | $703,72 | 25,40 |
| The Last Bowl | 30s | 364 | 1.088 | $691,30 | 41,18 |
| Relay Station | 15s | 172 | 598 | $376,60 | 22,81 |
| The Watchmaker | 15s | 181 | 548 | $358,44 | 25,08 |

Il README precisa esplicitamente che tali cifre si riferiscono a **singole produzioni**: il conteggio degli agenti traccia le sessioni con utilizzo registrato, il costo del modello applica tariffe API storiche ed **esclude i costi delle GPU**, mentre le ore GPU conteggiano la capacità allocata includendo i tempi di inattività tra un rendering e l'altro.[4]

## Licenza, stato del repository e rilasci

Il repository `NVlabs/nanolize` è distribuito sotto licenza **Apache License 2.0**, che consente l'uso commerciale, la modifica e la ridistribuzione alle consuete condizioni Apache-2.0 di avviso e attribuzione.[5] Al 26 dicembre 2026, il repository GitHub indicava Python come linguaggio principale, **3.363 stelle**, **249 fork** e **13 issue aperte**.[3] La pagina ufficiale dei rilasci su GitHub non conteneva **alcuna release taggata**, pertanto gli utenti seguono il branch principale in continuo aggiornamento (`main`) e i singoli branch dimostrativi come `code2video-apollo-11` e `code2video-rally`.[4][7]

## Avvertenze sulla ricerca ed elementi non verificati

Il rapporto tecnico di accompagnamento (`arXiv:2612.10354v1`) è un **preprint** e non è stata confermata l'accettazione presso conferenze o riviste sottoposte a revisione paritaria.[1][2] Al 26 dicembre 2026, non risultano pubblicate né verificate riproduzioni indipendenti di terze parti delle percentuali dichiarate di riduzione dei token (45,3%, 58,8%, 36,0% e 36,5%) o dei dati sui costi e sulle ore GPU di Nano Code2Video.[1][4][6] Il numero di stelle, fork e issue su GitHub varia nel tempo e riflette una rilevazione del 26 dicembre 2026.[3]

## Domande frequenti

### In che modo Nanolize si differenzia dalla normale compressione o dal refactoring del codice?

Nanolize riscrive un repository da zero sulla base di una specifica comportamentale anziché accorciare le righe esistenti. Congela i controlli comportamentali derivati dalla codebase originale prima di testare la riscrittura, puntando a eliminare livelli opzionali e astrazioni frammentate che gonfiano i costi in token degli agenti di programmazione IA. [1]

### Di quanto Nanolize riduce i token e i dati sono verificati in modo indipendente?

Nel preprint arXiv del 7 dicembre 2026 e nella pagina del progetto, gli autori riportano una riduzione media del 45,3% su nove repository (715 controlli), del 58,8% su 14 repository in sette linguaggi (603 controlli) e del 36,0% nella demo su Detectron2 (222 controlli). Tutti i dati sono dichiarati dagli autori e non sono state confermate riproduzioni indipendenti. [1][6]

### Nanolize può essere utilizzato gratuitamente in progetti commerciali?

Sì, secondo i termini della licenza Apache License 2.0 presente nel repository, che consentono l'uso commerciale, la modifica e la ridistribuzione nel rispetto dei normali requisiti di attribuzione e avviso. [5]

### Che cos'è Nano Code2Video all'interno del repository Nanolize?

È uno strumento complementare composto da una skill ad agente singolo e da un harness Slurm multi-agente che trasforma istruzioni scritte (brief) in film 3D renderizzati con Blender. Il README riporta i dati di singole produzioni dimostrative, come Apollo 11 (232 secondi, 14.660,39 $ di costo del modello esclusi i costi GPU e 500,43 ore GPU allocate). [4]

### Nanolize dispone di una release stabile taggata o di un articolo sottoposto a peer review?

No. Al 26 dicembre 2026, la pagina dei rilasci di GitHub non elencava alcuna release taggata e arXiv:2612.10354v1 è un preprint senza accettazione confermata tramite revisione paritaria. [1][7]

## Frasi citabili

- NVlabs/nanolize è distribuito con licenza Apache License 2.0 (copyright 2026 NVIDIA Corporation & Affiliates) e non aveva alcuna release taggata su GitHub al 26 dicembre 2026. [5][7]
- Il preprint del 7 dicembre 2026 arXiv:2612.10354 separa la riscrittura dalla verifica congelando i controlli comportamentali sulla codebase originale prima di testare le implementazioni riscritte. [1][2]
- Gli autori riportano riduzioni medie dei token di codice del 45,3% su nove repository (715 controlli congelati) e del 58,8% su altri 14 repository in sette linguaggi (603 controlli), oltre al 36,5% di token in meno a valle nei compiti di comprensione su Detectron2. [1]
- La pagina ufficiale del progetto indica che la demo di riscrittura di Detectron2 riduce i 576.472 token originali del 36,0% superando 222 controlli comportamentali. [6]
- I costi dimostrativi di Nano Code2Video nel README (come Apollo 11 con 14.660,39 $ di costo del modello e 500,43 ore GPU) rappresentano log di singole produzioni calcolati con tariffe storiche ed escludendo i costi delle GPU. [4]

## Cronologia

- 2026-12-04: NVIDIA Research crea il repository GitHub NVlabs/nanolize con licenza Apache-2.0. [3][5]
- 2026-12-07: Yukang Chen e 13 coautori presentano il preprint "Nanolize Code with Agents" (arXiv:2612.10354v1). [1][2]
- 2026-12-26: NVlabs/nanolize raggiunge 3.363 stelle, 249 fork e 0 release taggate su GitHub. [3][7]

## Fonti

1. Nanolize Code with Agents (arXiv:2612.10354). arXiv. pubblicato 2026-12-07. https://arxiv.org/abs/2612.10354 (verificato 2026-12-26; tier 2: academic or news)
2. Nanolize Code with Agents (HTML v1). arXiv. pubblicato 2026-12-07. https://arxiv.org/html/2612.10354v1 (verificato 2026-12-26; tier 2: academic or news)
3. NVlabs/nanolize repository. GitHub. https://github.com/NVlabs/nanolize (verificato 2026-12-26; tier 3: official site)
4. NVlabs/nanolize README.md. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/README.md (verificato 2026-12-26; tier 3: official site)
5. NVlabs/nanolize Apache-2.0 LICENSE. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/LICENSE (verificato 2026-12-26; tier 3: official site)
6. Nanolize Project Page. NVIDIA Research (NVlabs). https://nvlabs.github.io/nanolize/ (verificato 2026-12-26; tier 3: official site)
7. NVlabs/nanolize Releases. GitHub. https://github.com/NVlabs/nanolize/releases (verificato 2026-12-26; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Nanolize (NVlabs/nanolize)." Versione 32b5cb97, 2026-12-26. https://mimirwiki.com/it/wiki/nanolize
---

Canonical page: [https://mimirwiki.com/it/wiki/nanolize](https://mimirwiki.com/it/wiki/nanolize)
