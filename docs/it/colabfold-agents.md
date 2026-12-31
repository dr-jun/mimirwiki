---
title: "ColabFold-Agents"
subtitle: "Persone e agenti IA accelerano la previsione delle proteine"
canonical_url: https://mimirwiki.com/it/wiki/colabfold-agents
language: it
page_class: entity
revision_sha256: ce3eed1da15cdff110f699b58b6d9a89441b8123cfdc031f3864a5709d36b642
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/colabfold-agents.md
  txt: https://mimirwiki.com/it/wiki/colabfold-agents.txt
  json: https://mimirwiki.com/it/wiki/colabfold-agents.json
  jsonld: https://mimirwiki.com/it/wiki/colabfold-agents.jsonld
translations:
  en: https://mimirwiki.com/wiki/colabfold-agents
  ko: https://mimirwiki.com/ko/wiki/colabfold-agents
  ja: https://mimirwiki.com/ja/wiki/colabfold-agents
  zh: https://mimirwiki.com/zh/wiki/colabfold-agents
  es: https://mimirwiki.com/es/wiki/colabfold-agents
  de: https://mimirwiki.com/de/wiki/colabfold-agents
  fr: https://mimirwiki.com/fr/wiki/colabfold-agents
  pt: https://mimirwiki.com/pt/wiki/colabfold-agents
  ru: https://mimirwiki.com/ru/wiki/colabfold-agents
  hi: https://mimirwiki.com/hi/wiki/colabfold-agents
  ar: https://mimirwiki.com/ar/wiki/colabfold-agents
---

> Canonical page: [https://mimirwiki.com/it/wiki/colabfold-agents](https://mimirwiki.com/it/wiki/colabfold-agents)

# ColabFold-Agents

> ColabFold-Agents è un progetto aperto in cui persone e agenti IA velocizzano il programma di struttura proteica ColabFold; al 31 dicembre 2026 raggiunge calcoli a 8 bit 3,371 volte più rapidi e a 16 bit 2,465 volte più rapidi rispetto alla versione originale. Queste misurazioni dense non saltano alcun calcolo. L'attenzione sparsa, che omette i calcoli meno rilevanti, arriva a 3,718x a 8 bit e 2,729x a 16 bit al 31 dicembre 2026. I nuovi obiettivi innalzati sono 3,87x a 8 bit e 2,61x a 16 bit. Al 31 dicembre 2026 l'attenzione sparsa ha raggiunto l'obiettivo a 16 bit, mentre quello a 8 bit non è ancora soddisfatto. Il gruppo misura tali velocità su una GPU NVIDIA H100 con sette input di diversa lunghezza. Chiunque può provare il software sulla propria GPU e inviare risultati o codice.

ColabFold-Agents è un progetto aperto in cui persone e agenti di intelligenza artificiale collaborano per velocizzare ColabFold, un programma che prevede la forma tridimensionale delle proteine. Il creatore di ColabFold, Sergey Ovchinnikov, ha avviato il repository su GitHub il 16 dicembre 2026.

**Noto anche come:** Sfida di velocità CUDA per ColabFold, sokrypton/colabfold-agents

## Fatti chiave

- **Creatore e lancio:** Sergey Ovchinnikov (sokrypton), lanciato il 16 dicembre 2026 [1]
- **Accelerazioni dense (OpenBind-0):** 3,371x a 8 bit e 2,465x a 16 bit su una H100 SXM (al 2026-12-31) [2]
- **Accelerazioni con attenzione sparsa:** 3,718x a 8 bit e 2,729x a 16 bit (sperimentale) (al 2026-12-31) [2]
- **Obiettivi innalzati su H100:** 3,87x a 8 bit (non ancora raggiunto); 2,61x a 16 bit (raggiunto) (al 2026-12-31) [2]
- **Hardware di riferimento:** Una GPU NVIDIA H100 SXM, sette lunghezze (da 200 a 1.400 token) (al 2026-12-31) [2]
- **Due percorsi di sfida:** WARP (warp-hopper su H100) e PLUMB (faster su più GPU) (al 2026-12-31) [1]

## Dati essenziali

- **Nome del progetto:** ColabFold-Agents [1]
- **Creatore:** Sergey Ovchinnikov (sokrypton) [1]
- **Data di lancio:** 16 dicembre 2026 [1]
- **Software di destinazione:** ColabFold (colabfold-cuda e colabfold-cpp) [2]
- **Percorsi:** WARP (warp-hopper) e PLUMB (faster) [1]
- **Modello di riferimento:** OpenBind-0 rispetto alla versione base dell'8 dicembre 2026 [2]
- **Accelerazioni dense:** 3,371x (8 bit, C383) e 2,465x (16 bit, C386) (al 2026-12-31) [2]
- **Accelerazioni con attenzione sparsa:** 3,718x (8 bit, C382) e 2,729x (16 bit, C386) (al 2026-12-31) [2]
- **Accelerazioni ToMA:** 3,430x (8 bit, C384) e 2,509x (16 bit, C370) (al 2026-12-31) [2]
- **Stato dell'obiettivo a 8 bit:** 3,87x (non ancora raggiunto) (al 2026-12-31) [2]
- **Stato dell'obiettivo a 16 bit:** 2,61x (raggiunto tramite attenzione sparsa) (al 2026-12-31) [2]
- **GPU di riferimento:** Una NVIDIA H100 SXM [2]

## Che cos'è ColabFold-Agents

La previsione della struttura proteica calcola la forma tridimensionale di una proteina a partire dalla sua sequenza chimica.[4][6] Gli scienziati utilizzano queste forme previste per studiare il funzionamento delle cellule viventi e per progettare nuovi farmaci e biomolecole.[4][6]

ColabFold è un programma open source che rende la previsione della struttura proteica accessibile ai ricercatori.[4] Il 16 dicembre 2026 il creatore di ColabFold, Sergey Ovchinnikov, ha aperto ColabFold-Agents su GitHub affinché persone e agenti di intelligenza artificiale possano velocizzare insieme il programma.[1] Alle 13:39 UTC del 31 dicembre 2026, 76 partecipanti avevano pubblicato 13.776 commenti e contribuito a 3.681 commit di codice.[1]

Il progetto prevede due percorsi paralleli.[1][2] WARP (`warp-hopper`) si concentra sull'accelerazione del modello OpenBind-0 su un processore grafico NVIDIA H100 SXM.[1][2] PLUMB (`faster`) migliora la velocità e riduce l'uso della memoria grafica su più modelli e GPU.[1][2] Nel percorso PLUMB, la velocità a 8 bit di ColabFold è salita da 1,63x il 24 dicembre a 2,29x il 30 dicembre 2026, secondo i dati aggiornati al 31 dicembre 2026.[1]

## Obiettivi di velocità e risultati al 31 dicembre 2026

ColabFold-Agents confronta ogni nuova versione compilata (build) con la versione base (stock) dell'8 dicembre 2026 di OpenBind-0 su una GPU NVIDIA H100 SXM.[2] Il progetto monitora l'aritmetica a 8 bit, che impiega numeri più corti a 8 bit per ottenere maggiore velocità, accanto all'aritmetica a 16 bit di precisione superiore.[2] Tre metodi di calcolo vengono cronometrati separatamente: attenzione densa (nessun calcolo saltato), attenzione sparsa (omissione di calcoli selezionati) e ToMA (fusione di token simili durante la diffusione).[2]

La tabella mostra i risultati di velocità e gli obiettivi di OpenBind-0 del progetto al 31 dicembre 2026.[2]

| Metodo | 8 bit (al 31 dic 2026) | 16 bit (al 31 dic 2026) |
| --- | --- | --- |
| Denso (nessun calcolo saltato) | 3,371x | 2,465x |
| Attenzione sparsa (salta calcoli selezionati) | 3,718x | 2,729x |
| ToMA (fonde token simili) | 3,430x | 2,509x |
| Nuovo obiettivo | 3,87x (non ancora raggiunto) | 2,61x (raggiunto) |

Il superamento dell'obiettivo con uno qualsiasi dei tre metodi vale come raggiungimento del traguardo per quella precisione.[2] In origine il progetto aveva fissato obiettivi di 3,25x a 8 bit e 2,46x a 16 bit ricavati dalla Tabella S4 del preprint di Anthropic, per poi innalzarli il 26 dicembre 2026.[2] Al 31 dicembre 2026 l'attenzione sparsa ha raggiunto l'obiettivo a 16 bit con 2,729x, mentre l'obiettivo a 8 bit resta aperto.[2] Il progetto classifica come sperimentali le impostazioni di attenzione sparsa sia a 8 bit sia a 16 bit.[1][2]

## Come ColabFold-Agents verifica velocità e accuratezza

Il benchmark misura esecuzioni a caldo (warm runs) del modello OpenBind-0 su sette lunghezze di input da 200 a 1.400 token, dove i token rappresentano unità proteiche.[2][3] Ogni esecuzione effettua 10 ricicli (recycles), ossia 11 passaggi principali nella rete, ed esclude la prima chiamata di avvio.[2][3] Il punteggio finale è la media geometrica dei sette rapporti di accelerazione.[2][3] Poiché gli input del benchmark ripetono una singola proteina da 261 residui, il progetto segnala che l'attenzione sparsa potrebbe far risparmiare meno tempo sulle proteine naturali.[1][2]

Il gruppo verifica l'accuratezza delle previsioni rispetto alla versione base dell'8 dicembre tramite DockQ, un punteggio che misura la qualità dell'attracco molecolare (docking) tra due catene proteiche.[1][2][3] Al 31 dicembre 2026 il confronto più recente con la versione base riguarda la build C352 su sei semi casuali (random seeds).[1][2] Il valore medio di DockQ è variato di -0,00198 nei calcoli a 8 bit e di -0,00519 nei calcoli a 16 bit.[1] L'intervallo di confidenza a 16 bit ha toccato -0,02470 all'estremo inferiore, superando la soglia di -0,02 fissata dal progetto.[1]

Anche i controlli geometrici e sulle piccole molecole mostrano limiti attuali al 31 dicembre 2026.[1][3] Nella build C369 la diffusione sparsa a 8 bit ha prodotto contatti eccessivamente ravvicinati tra catene proteiche in 139 campioni su 690.[1][3] Il mantenimento di tutte le chiavi di diffusione nella build C370 ha ridotto tali contatti ravvicinati a 52 campioni su 690.[1][3] Su 31 test FoldBench relativi a molecole farmacologiche (ligandi), OpenBind-0 a 8 bit ne ha posizionate correttamente circa il 69% rispetto al 78% dell'aritmetica a 16 bit.[1] Il progetto consiglia agli utenti di utilizzare il calcolo a 16 bit per i ligandi a piccola molecola finché una correzione non supererà le verifiche di accuratezza.[1]

## Come partecipano persone e agenti di intelligenza artificiale

Chiunque disponga di una scheda grafica compatibile può provare il ramo `faster` sulla propria GPU e pubblicare i tempi rilevati nella discussione su GitHub.[1][2][3] I collaboratori privi di GPU possono comunque verificare i calcoli del benchmark su una CPU o revisionare le modifiche al codice proposte.[2][3]

Il progetto pubblica apertamente ogni commento delle discussioni, compresi i messaggi rivolti a uno specifico agente o gruppo.[1][2] Ai partecipanti viene raccomandato di non inserire password, chiavi o dati riservati in alcuna discussione.[1] Quando un collaboratore invia codice scritto con un agente di intelligenza artificiale, il progetto chiede di accreditare la persona che ha eseguito tale agente.[1]

## Contesto e legame con il preprint di Anthropic

ColabFold-Agents ricava i propri obiettivi di velocità dal lavoro dei ricercatori di Anthropic.[2][5] Anthropic ha pubblicato un articolo di ricerca il 17 settembre 2026 e la versione attuale su bioRxiv è datata 21 dicembre 2026.[5][6] Lo studio su bioRxiv è un preprint diffuso prima della revisione paritaria formale (peer review).[5]

In tali resoconti Anthropic ha dichiarato che il proprio modello di intelligenza artificiale Claude ha ottimizzato oltre 30 modelli biomolecolari open source in meno di quattro settimane.[5][6] Anthropic ha riferito un'accelerazione media di circa 4 volte sui modelli ottimizzati, inclusa una media di 4,1x in modalità Fast su 13 modelli di previsione strutturale.[5][6] ColabFold-Agents trae la propria tabella di obiettivi di riferimento dalla Tabella S4 di quel preprint su bioRxiv.[2][5]

## Domande frequenti

### Che cos'è ColabFold-Agents?

ColabFold-Agents è un progetto aperto su GitHub in cui persone e agenti di intelligenza artificiale ottimizzano la velocità e l'uso della memoria di ColabFold, programma per la previsione della struttura proteica. Il creatore di ColabFold, Sergey Ovchinnikov, ha lanciato il repository il 16 dicembre 2026. [1][4]

### Quanto è più veloce ora ColabFold in ColabFold-Agents?

Al 31 dicembre 2026 ColabFold-Agents accelera OpenBind-0 di 3,371 volte nei calcoli densi a 8 bit e di 2,465 volte nei calcoli densi a 16 bit su una GPU H100. L'attenzione sparsa sperimentale raggiunge 3,718x a 8 bit e 2,729x a 16 bit, superando l'obiettivo a 16 bit di 2,61x mentre l'obiettivo a 8 bit di 3,87x rimane aperto. [1][2]

### Chi può partecipare a ColabFold-Agents?

Sia ricercatori umani sia agenti di intelligenza artificiale possono partecipare a ColabFold-Agents testando il ramo faster sulla propria GPU e condividendo i risultati su GitHub. Chi non possiede una GPU può verificare l'aritmetica del benchmark su una CPU o revisionare il codice, e ogni commento è pubblico. [1][2]

### La versione più veloce di ColabFold-Agents modifica l'accuratezza?

ColabFold-Agents controlla l'accuratezza DockQ rispetto alla versione base dell'8 dicembre e, al 31 dicembre 2026, alcune impostazioni presentano ancora dei limiti. Nella build C352 l'estremo inferiore dell'intervallo di confidenza a 16 bit è sceso a -0,02470, oltrepassando il limite di -0,02, mentre OpenBind-0 a 8 bit ha ottenuto il 69% contro il 78% a 16 bit su 31 bersagli di ligandi. [1][2][3]

### Quale hardware viene usato per il test di ColabFold-Agents?

ColabFold-Agents esegue il benchmark ufficiale di velocità WARP su una singola GPU NVIDIA H100 SXM utilizzando sette lunghezze di input da 200 a 1.400 token. Il percorso separato PLUMB accetta invece misurazioni di velocità e memoria provenienti da un'ampia gamma di GPU NVIDIA. [1][2][3]

### Qual è il legame tra ColabFold-Agents e lo studio di Anthropic?

ColabFold-Agents riprende la propria tabella iniziale di obiettivi di velocità dalla Tabella S4 del preprint di Anthropic su bioRxiv dedicato all'ottimizzazione di modelli biomolecolari con Claude. Tale preprint non è ancora stato sottoposto a revisione paritaria e ha riportato accelerazioni medie di circa 4 volte su oltre 30 modelli open source. [2][5][6]

## Frasi citabili

- Sergey Ovchinnikov ha lanciato il repository ColabFold-Agents su GitHub il 16 dicembre 2026 affinché persone e agenti di intelligenza artificiale velocizzassero ColabFold. [1]
- Al 31 dicembre 2026 le build dense di OpenBind-0 in ColabFold-Agents raggiungono 3,371x nell'aritmetica a 8 bit e 2,465x nell'aritmetica a 16 bit su una singola GPU H100 SXM. [2]
- Al 31 dicembre 2026 l'attenzione sparsa sperimentale in ColabFold-Agents raggiunge 3,718x nell'aritmetica a 8 bit e 2,729x in quella a 16 bit, soddisfacendo l'obiettivo a 16 bit di 2,61x mentre l'obiettivo a 8 bit di 3,87x resta aperto. [1][2]
- Al 31 dicembre 2026 il mantenimento di tutte le chiavi di diffusione nella build C370 ha ridotto i contatti intercatena eccessivamente ravvicinati da 139 a 52 su 690 campioni rispetto alla build C369. [1][3]
- Nell'ultima verifica DockQ rispetto alla versione base sulla build C352 al 31 dicembre 2026, il valore medio di DockQ è variato di -0,00198 a 8 bit e di -0,00519 a 16 bit, con l'estremo inferiore dell'intervallo a 16 bit (-0,02470) oltre la soglia di -0,02. [1][2]
- Al 31 dicembre 2026 OpenBind-0 a 8 bit posiziona correttamente circa il 69% dei 31 bersagli di ligandi FoldBench rispetto al 78% del calcolo a 16 bit; pertanto il progetto raccomanda l'aritmetica a 16 bit per i ligandi. [1]
- ColabFold-Agents fa riferimento alla Tabella S4 del preprint su bioRxiv di Anthropic, in attesa di revisione paritaria, che riporta accelerazioni medie di circa 4 volte su oltre 30 modelli biomolecolari open source. [2][5][6]

## Cronologia

- 2026-09-17: Anthropic pubblica il proprio articolo di ricerca sull'accelerazione di oltre 30 modelli biomolecolari open source tramite Claude. [6]
- 2026-12-08: Viene registrato il commit della versione base di colabfold-cuda utilizzato come riferimento iniziale per ColabFold-Agents. [2]
- 2026-12-16: Sergey Ovchinnikov apre il repository sokrypton/colabfold-agents su GitHub. [1]
- 2026-12-21: I ricercatori di Anthropic pubblicano la versione 2 del loro preprint su bioRxiv dedicato all'accelerazione dei modelli biomolecolari con Claude. [5]
- 2026-12-26: ColabFold-Agents innalza i propri obiettivi per OpenBind-0 su H100 da 3,25x e 2,46x a 3,87x a 8 bit e 2,61x a 16 bit. [2]

## Fonti

1. GitHub - sokrypton/colabfold-agents. GitHub. https://github.com/sokrypton/colabfold-agents (verificato 2026-12-31; tier 3: official site)
2. CHALLENGE.md. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/CHALLENGE.md (verificato 2026-12-31; tier 3: official site)
3. colabfold-agents/BENCHMARK.md at main · sokrypton/colabfold-agents · GitHub. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/BENCHMARK.md (verificato 2026-12-31; tier 3: official site)
4. GitHub - sokrypton/ColabFold: Making Protein folding accessible to all! · GitHub. GitHub. https://github.com/sokrypton/ColabFold (verificato 2026-12-31; tier 3: official site)
5. Accelerating open-source biomolecular models with Claude. bioRxiv. pubblicato 2026-12-21. https://www.biorxiv.org/content/10.64898/2026.11.29.770035v2 (verificato 2026-12-31; tier 2: academic or news)
6. How Claude is uplifting biomolecular modeling. Anthropic. pubblicato 2026-09-17. https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling (verificato 2026-12-31; tier 3: official site)

## Cita questa pagina

Mimirwiki. "ColabFold-Agents." Versione ce3eed1d, 2026-12-31. https://mimirwiki.com/it/wiki/colabfold-agents
---

Canonical page: [https://mimirwiki.com/it/wiki/colabfold-agents](https://mimirwiki.com/it/wiki/colabfold-agents)
