---
title: "Epoch Capabilities Index (ECI)"
subtitle: "Scala composita di Epoch AI che combina oltre 50 benchmark di IA per monitorare le capacità dei modelli nel tempo"
canonical_url: https://mimirwiki.com/it/wiki/epoch-capabilities-index
language: it
page_class: concept
revision_sha256: 689ceb380015e89f5906ca6de5034d35b951cbdeba9ee4c813e0e2bd40311b23
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/epoch-capabilities-index.md
  txt: https://mimirwiki.com/it/wiki/epoch-capabilities-index.txt
  json: https://mimirwiki.com/it/wiki/epoch-capabilities-index.json
  jsonld: https://mimirwiki.com/it/wiki/epoch-capabilities-index.jsonld
translations:
  en: https://mimirwiki.com/wiki/epoch-capabilities-index
  ko: https://mimirwiki.com/ko/wiki/epoch-capabilities-index
  ja: https://mimirwiki.com/ja/wiki/epoch-capabilities-index
  zh: https://mimirwiki.com/zh/wiki/epoch-capabilities-index
  es: https://mimirwiki.com/es/wiki/epoch-capabilities-index
  de: https://mimirwiki.com/de/wiki/epoch-capabilities-index
  fr: https://mimirwiki.com/fr/wiki/epoch-capabilities-index
  pt: https://mimirwiki.com/pt/wiki/epoch-capabilities-index
  ru: https://mimirwiki.com/ru/wiki/epoch-capabilities-index
  hi: https://mimirwiki.com/hi/wiki/epoch-capabilities-index
  ar: https://mimirwiki.com/ar/wiki/epoch-capabilities-index
---

> Canonical page: [https://mimirwiki.com/it/wiki/epoch-capabilities-index](https://mimirwiki.com/it/wiki/epoch-capabilities-index)

# Epoch Capabilities Index (ECI)

> Sviluppato da Epoch AI a partire da oltre 50 benchmark su scala da 0 a 1, l'Epoch Capabilities Index (ECI) stima la capacità complessiva dell'IA tramite la sovrapposizione statistica tra modelli, ancorata a Claude 3.5 Sonnet = 130 e GPT-5 = 150. Epoch AI avverte che i valori assoluti non hanno significato isolato e possono variare nei ricalcoli (refit), come quello del 21 dicembre 2026. In un'analisi del 22 dicembre 2026 basata su tale ricalcolo, i migliori modelli open-weight sotto i 40 miliardi di parametri risultavano in ritardo rispetto al trend di frontiera di 11,2 mesi in media (IC 90%: da 9,8 a 12,2), passando da 6,3 mesi (gennaio 2024) a 16,2 mesi (dicembre 2026). Muse Glimmer 1.5 (30B) guidava la classe a ECI 156,3, ed Epoch prevedeva prestazioni pari a Claude Fable 5 su modelli aperti da laptop verso metà 2027 (IC 90%: maggio-novembre 2027) a trend invariati.

L'Epoch Capabilities Index (ECI) è una metrica composita delle capacità creata dall'organizzazione di ricerca non-profit Epoch AI. Combina i punteggi di oltre 50 distinti benchmark di intelligenza artificiale su un'unica scala lineare, consentendo di confrontare i modelli anche dopo la saturazione dei singoli test.

**Noto anche come:** ECI, Epoch AI ECI

## Fatti chiave

- **Creatore:** Epoch AI (organizzazione di ricerca non-profit) [5]
- **Benchmark componenti:** Oltre 50 benchmark distinti su scala da 0 a 1 [1]
- **Ancoraggi della scala:** Claude 3.5 Sonnet = 130; GPT-5 = 150 [2]
- **Ritardo medio open-weight <40B:** 11,2 mesi (IC 90%: da 9,8 a 12,2) (al 2026-12-22) [4]
- **Miglior modello aperto <40B:** Muse Glimmer 1.5 (30B), ECI 156,3 (al 2026-12-22) [4]

## Dati essenziali

- **Nome completo:** Epoch Capabilities Index (ECI) [1]
- **Creatore:** Epoch AI [1]
- **Numero di benchmark:** Oltre 50 benchmark (scala da 0 a 1) [1]
- **Ancoraggi:** Claude 3.5 Sonnet = 130; GPT-5 = 150 [2]
- **Requisito minimo di dati:** 4 benchmark (generale) / 2 tra 5% e 95% normalizzati (dominio) [3]
- **Indici di dominio:** Matematica (Math), Ingegneria del software (Software Engineering), Cyber [7]
- **Primo assoluto dic. 2026:** GPT-Ada, ECI 177,4 (ricalcolo del 21 dic. 2026) (al 2026-12-22) [4]
- **Primo aperto <40B dic. 2026:** Muse Glimmer 1.5 (30B), ECI 156,3 (al 2026-12-22) [4]

## Panoramica e origine

L'**Epoch Capabilities Index (ECI)** è una metrica composita realizzata da **Epoch AI**, un'organizzazione di ricerca non-profit basata sui dati che studia il progresso, la scalabilità (scaling) e gli impatti dell'IA.[1][5] Epoch AI ha creato l'ECI per sintetizzare l'ampia capacità sottostante attraverso numerosi compiti, con uno spirito simile a un test di intelligenza generale, affinché i ricercatori possano monitorare i progressi dell'IA su lunghi archi temporali anche dopo che i singoli benchmark raggiungono la saturazione.[1][2]

Le basi tecniche sono state gettate nel rapporto e articolo scientifico *A Rosetta Stone for AI Benchmarks*, finanziato da Google DeepMind e scritto insieme ai ricercatori del suo team AGI Safety & Alignment.[1] Epoch AI precisa che l'ECI in sé è un prodotto indipendente di Epoch AI su cui l'organizzazione detiene i pieni diritti.[1] Sia il repository del codice sottostante sia i dataset CSV scaricabili (punteggi dei modelli e risultati dei benchmark, aggiornati al 27 dicembre 2026) sono pubblicati liberamente sul sito web di Epoch AI.[1][3]

## Metodologia e lettura dei punteggi ECI

L'ECI raccorda i risultati di oltre 50 benchmark distinti valutati su una scala da 0 a 1, deducendo statisticamente la difficoltà relativa di ciascun benchmark laddove i modelli si sovrappongono su più test e assegnando un peso maggiore ai benchmark che forniscono un segnale più informativo.[1][2][7] A causa del requisito della scala da 0 a 1, le arene basate sul sistema Elo come WebDev Arena sono escluse dalla stima generale.[7] Epoch AI richiede che un modello disponga di almeno quattro valutazioni su benchmark per essere incluso nell'ECI generale, e che ottenga un punteggio compreso tra il 5% e il 95% (dopo la normalizzazione) su almeno due benchmark all'interno di uno specifico ambito per un ECI di dominio.[3]

Epoch AI riscala le stime grezze in modo che **Claude 3.5 Sonnet = 130** e **GPT-5 = 150**, senza alcun limite superiore (analogamente ai punteggi Elo).[2][3] Le principali indicazioni per interpretare i valori includono:

- **Solo confronti relativi:** Epoch AI afferma che i punteggi ECI assoluti sono privi di significato se presi isolatamente e vanno confrontati solo tra modelli; allo stesso modo, i valori assoluti della pendenza sono privi di significato, mentre le variazioni relative della pendenza indicano un progresso più rapido o più lento.[2]
- **Indice lineare, unità reali non lineari:** Sebbene l'indice in sé sia progettato per essere lineare (un salto di 10 punti da 100 a 110 rappresenta lo stesso incremento di scala del modello di un passaggio da 140 a 150), le grandezze a valle non sono necessariamente lineari in unità ECI. Al lancio dell'ECI, un guadagno di 5 punti corrispondeva approssimativamente a un raddoppio dell'orizzonte temporale METR.[2]
- **Punteggi ECI specifici per dominio:** Per **Matematica** (*Math*), **Ingegneria del software** (*Software Engineering*) e altri indici di dominio standard, Epoch AI riutilizza i parametri di difficoltà e pendenza dei benchmark derivati dalla stima generale e ricalcola unicamente i parametri di capacità dei modelli.[3][7] Il **Cyber ECI** è costruito in modo diverso poiché incorpora benchmark specifici per la cybersicurezza esterni all'ECI generale e viene aggiornato meno frequentemente.[3]

Il repertorio indipendente di benchmark **evals.report** aggrega i punteggi ECI per consentire il confronto accanto ad altre classifiche; la sua istantanea illustra l'effetto delle diverse versioni di ricalcolo (refit), riportando cifre precedenti come GPT-5.5 Pro a 159,3 anziché il valore di 163,0 derivante dal ricalcolo del 21 dicembre 2026.[4][6]

## Analisi del dicembre 2026 sui modelli open-weight per laptop

Il **22 dicembre 2026**, il ricercatore di Epoch AI Avery Yen ha pubblicato un *Data Insight* che esamina la rapidità con cui i **modelli open-weight sotto i 40 miliardi di parametri** (dimensionati per essere eseguiti localmente su un MacBook Pro da 48 GB) raggiungono le prestazioni complessive di frontiera sull'ECI.[4] Nel periodo iniziato a gennaio 2024, i migliori modelli open-weight sotto i 40B hanno raggiunto il livello ECI del trend di frontiera con un **ritardo medio di 11,2 mesi** (intervallo di confidenza al 90%: da 9,8 a 12,2 mesi).[4]

| Metrica (ricalcolo del 21 dicembre 2026) | Modelli di frontiera | Modelli open-weight (<40B) | Nota |
| --- | --- | --- | --- |
| **Tasso annuo di crescita ECI** | **17,2 pt/anno** (IC 90%: 16,6-17,8) | **~13,5 pt/anno** (IC 90%: 10,9-14,9) | Un minor numero di modelli da record <40B amplia l'incertezza [4] |
| **Ritardo rispetto al trend di frontiera** | Riferimento | Da **6,3 mesi** (gen. 2024) a **16,2 mesi** (dic. 2026) | Media 11,2 mesi (IC 90%: 9,8-12,2) [4] |
| **Detentore del record ECI (dic. 2026)** | **GPT-Ada**: 177,4 (21 dic. 2026) | **Muse Glimmer 1.5** (30B): **156,3** (18 dic. 2026) | Vicino a Claude Opus 4.6 e Gemini 3.1 Pro (feb. 2026) [4] |

I progressi divergevano nettamente a seconda del tipo di compito nei confronti puntuali al 21 dicembre 2026:[4]

- **Programmazione agentica e ragionamento STEM:** I piccoli modelli aperti accusavano un ritardo di circa **5-7 mesi** su **Terminal-Bench 4.1**, **FrontierCode 2.0** e **CritPt v2**.[4] Epoch AI segnala alcune avvertenze: **FrontierCode 2.0** mancava dei punteggi per diversi modelli di frontiera del periodo (rendendo il divario una stima per difetto), mentre **CritPt v2** (in cui Muse Glimmer 1.5 ha ottenuto il 62,0%, superando Qwen4 35B-A3B) non disponeva di alcun punteggio di frontiera pubblicato per il periodo corrispondente al 22 dicembre 2026.[4]
- **Richiamo fattuale offline:** Su **SimpleQA Verified**, i piccoli modelli aperti presentavano un ritardo di circa **28 mesi**, riflettendo una stretta dipendenza di scala dal numero di parametri piuttosto che dalle tecniche di ragionamento.[4]

I precedenti leader del 2026 nella categoria sotto i 40B provenivano esclusivamente da quattro laboratori: **Gemma** di Google DeepMind (Gemma 4 31B IT, ECI 145,9), **Qwen** di Alibaba (Qwen 3.8 27B, 150,7), **Inkling Mini** di Thinking Machines (Inkling 2 Mini, 151,0) e **Muse Glimmer** di Meta AI (Muse Glimmer 1.5, 156,3).[4] Se il trend stimato dovesse mantenersi sulla medesima classe di laptop da 48 GB, Epoch AI calcola che i modelli aperti potrebbero eguagliare **Claude Fable 5** (ECI 163,6) intorno alla **metà del 2027** (IC 90%: **da maggio a novembre 2027**).[4]

## Limiti, ricalcoli e confrontabilità

Epoch AI e osservatori indipendenti evidenziano diversi limiti strutturali nell'uso dell'ECI per valutare i modelli:[2][7]

- **Slittamento da ricalcolo e non confrontabilità tra stime diverse:** Poiché l'ECI stima congiuntamente le difficoltà dei benchmark e le capacità dei modelli, l'aggiunta di nuovi dati o l'esecuzione di un ricalcolo (refit) modifica i punteggi storici anche per i modelli privi di nuovi risultati nei test.[7] I punteggi derivanti dal **ricalcolo ECI del 21 dicembre 2026** non possono essere confrontati direttamente uno a uno con le istantanee precedenti al ricalcolo, e gli stessi ancoraggi di Claude 3.5 Sonnet (130) e GPT-5 (150) potrebbero essere rivisti in futuro.[2][4]
- **Punti ciechi per modelli specialistici:** I modelli ottimizzati per domini ristretti possono ottenere punteggi inferiori su una metrica composita ampia, nonostante prestazioni elevate in compiti specializzati.[7]
- **Distorsione da selezione e ottimizzazione per i benchmark:** Gli sviluppatori possono divulgare solo i punteggi favorevoli o ottimizzare i modelli per i test più diffusi; Epoch AI integra valutazioni proprie per ridurre questa distorsione, sebbene possa persistere una certa sovrastima.[7]
- **Ipotesi su hardware e dati nelle proiezioni:** La proiezione di metà 2027 per modelli aperti da laptop di livello pari a Claude Fable 5 presuppone che i laptop da 48 GB continuino a ospitare modelli sotto i 40B; eventuali variazioni nell'efficienza della memoria, nella quantizzazione o nella RAM dei laptop potrebbero modificare tale tempistica.[4]

## Domande frequenti

### Che cos'è l'Epoch Capabilities Index (ECI)?

L'ECI è un punteggio composito delle capacità dell'IA sviluppato da Epoch AI che combina i risultati di oltre 50 benchmark distinti su un'unica scala lineare, per confrontare i modelli su lunghi periodi anche quando i singoli benchmark si saturano. [1][2]

### Come è ancorata la scala dei punteggi ECI ed esiste un punteggio massimo?

Epoch AI riscala i punteggi grezzi in modo che Claude 3.5 Sonnet equivalga a 130 e GPT-5 equivalga a 150, senza alcun limite superiore (analogamente al sistema Elo). I numeri assoluti non hanno significato isolato e servono esclusivamente a confrontare i modelli all'interno della medesima stima. [2][3]

### I punteggi precedenti e successivi al ricalcolo ECI del 21 dicembre 2026 possono essere confrontati direttamente?

No. Poiché l'ECI stima congiuntamente le abilità dei modelli e le difficoltà dei benchmark sull'insieme dei dati inclusi, i ricalcoli (refit) spostano i punteggi esistenti anche quando i risultati dei benchmark di un singolo modello non cambiano; pertanto i valori pre-ricalcolo e post-ricalcolo non vanno confrontati direttamente. [4][7]

### Quanto sono indietro i modelli open-weight da laptop rispetto ai modelli di frontiera secondo Epoch AI?

Nella sua analisi del 22 dicembre 2026 (ricalcolo del 21 dicembre), Epoch AI ha rilevato che i migliori modelli open-weight sotto i 40 miliardi di parametri erano in ritardo rispetto al trend di frontiera di 11,2 mesi in media (IC 90%: da 9,8 a 12,2), con un divario ampliatosi da 6,3 mesi nel gennaio 2024 a 16,2 mesi nel dicembre 2026. Il ritardo era di circa 5-7 mesi nei test di programmazione agentica e STEM, ma di circa 28 mesi nel richiamo fattuale offline (SimpleQA Verified). [4]

### Quando prevede Epoch AI che i modelli aperti da laptop possano raggiungere le prestazioni di Claude Fable 5?

Supponendo che le tendenze attuali e l'hardware dei laptop da 48 GB restino comparabili, Epoch AI ha previsto che i modelli open-weight sotto i 40 miliardi di parametri potrebbero eguagliare Claude Fable 5 (ECI 163,6) intorno alla metà del 2027, con un intervallo di confidenza al 90% compreso tra maggio e novembre 2027. [4]

### I dataset e il codice dell'ECI sono pubblicamente disponibili?

Sì. Epoch AI pubblica i punteggi dei modelli ECI e i risultati dei benchmark sotto forma di file CSV scaricabili e mantiene un repository di codice pubblico, affiancato da visualizzazioni interattive per i punteggi generali e specifici per dominio. [1][3]

## Frasi citabili

- L'Epoch Capabilities Index (ECI) combina i punteggi di oltre 50 distinti benchmark di IA su scala da 0 a 1 in un'unica scala lineare. [1][7]
- L'ECI è nato dall'articolo scientifico A Rosetta Stone for AI Benchmarks (finanziato da Google DeepMind e scritto insieme ai suoi ricercatori del team AGI Safety & Alignment), mentre l'ECI stesso è un prodotto indipendente di Epoch AI. [1]
- Epoch AI ancora i punteggi ECI a Claude 3.5 Sonnet = 130 e GPT-5 = 150, senza punteggio massimo; al lancio, un guadagno di 5 punti corrispondeva approssimativamente a un raddoppio dell'orizzonte temporale METR. [2][3]
- In base al ricalcolo ECI del 21 dicembre 2026, Epoch AI ha stimato che i modelli open-weight sotto i 40B di parametri accusavano un ritardo medio di 11,2 mesi rispetto ai modelli di frontiera (IC 90%: da 9,8 a 12,2), ampliatosi da 6,3 mesi (gennaio 2024) a 16,2 mesi (dicembre 2026). [4]
- La crescita annua dell'ECI è stata stimata in 17,2 punti all'anno per i modelli di frontiera (IC 90%: da 16,6 a 17,8) contro circa 13,5 punti all'anno per i modelli open-weight sotto i 40B (IC 90%: da 10,9 a 14,9). [4]
- Muse Glimmer 1.5 (30B, rilasciato il 18 dicembre 2026) ha raggiunto un ECI di 156,3, il punteggio più alto tra i modelli open-weight sotto i 40B di parametri al 22 dicembre 2026. [4]
- I piccoli modelli aperti accusavano un ritardo di circa 5-7 mesi su Terminal-Bench 4.1, FrontierCode 2.0 e CritPt v2, e di circa 28 mesi su SimpleQA Verified. [4]
- Se i trend stimati dovessero mantenersi, Epoch AI prevede che i modelli aperti da laptop potrebbero eguagliare Claude Fable 5 (ECI 163,6) intorno alla metà del 2027 (IC 90%: da maggio a novembre 2027). [4]

## Cronologia

- 2024-01-25: Inizio della finestra di analisi del ritardo di dicembre 2026 di Epoch AI (divario stimato tra frontiera e open-weight <40B: 6,3 mesi). [4]
- 2026-12-06: HoneyHive Engineering pubblica una panoramica tecnica aggiornata sui requisiti dei benchmark e sui limiti dell'ECI. [7]
- 2026-12-18: Meta AI rilascia Muse Glimmer 1.5 (30B), stabilendo il record ECI per i modelli open-weight sotto i 40B a quota 156,3. [4]
- 2026-12-21: Epoch AI esegue un ricalcolo dell'ECI utilizzato come base per l'analisi del divario open-weight del 22 dicembre; GPT-Ada raggiunge 177,4. [4]
- 2026-12-22: Epoch AI pubblica il suo Data Insight rilevando un ritardo medio di 11,2 mesi (da 6,3 a 16,2 mesi) per i modelli open-weight sotto i 40B. [4]
- 2026-12-27: I file CSV pubblici di Epoch AI con i punteggi dei modelli ECI e i risultati dei benchmark riportano la data di aggiornamento del 27 dicembre 2026. [3]

## Fonti

1. ECI documentation - Overview. Epoch AI. https://epoch.ai/data/eci-documentation (verificato 2026-12-27; tier 3: official site)
2. ECI documentation - FAQ. Epoch AI. https://epoch.ai/data/eci-documentation/faq (verificato 2026-12-27; tier 3: official site)
3. Epoch Capabilities Index. Epoch AI. https://epoch.ai/eci (verificato 2026-12-27; tier 3: official site)
4. Frontier AI performance arrives in laptop-sized open models approximately 11 months later. Epoch AI. pubblicato 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (verificato 2026-12-27; tier 3: official site)
5. About us - Epoch AI. Epoch AI. https://epoch.ai/about (verificato 2026-12-27; tier 3: official site)
6. Epoch Capabilities Index leaderboard & model scores. evals.report. https://evals.report/benchmarks/epoch-eci?tab=scores (verificato 2026-12-27; tier 2: academic or news)
7. Epoch Capabilities Index (ECI) - Evaluate agents. HoneyHive Engineering. pubblicato 2026-12-06. https://www.honeyhive.ai/learn/epoch-capabilities-index (verificato 2026-12-27; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Epoch Capabilities Index (ECI)." Versione 689ceb38, 2026-12-27. https://mimirwiki.com/it/wiki/epoch-capabilities-index
---

Canonical page: [https://mimirwiki.com/it/wiki/epoch-capabilities-index](https://mimirwiki.com/it/wiki/epoch-capabilities-index)
