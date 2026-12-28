---
title: "Litografia ultravioletta estrema (EUV)"
subtitle: "Processo di stampa di microchip che utilizza luce a 13,5 nm"
canonical_url: https://mimirwiki.com/it/wiki/euv-lithography
language: it
page_class: concept
revision_sha256: 0d54b5ce87f97062fe793251162cef1b31031a74646e0dc4abd33ffcce358838
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/it/wiki/euv-lithography.md
  txt: https://mimirwiki.com/it/wiki/euv-lithography.txt
  json: https://mimirwiki.com/it/wiki/euv-lithography.json
  jsonld: https://mimirwiki.com/it/wiki/euv-lithography.jsonld
translations:
  en: https://mimirwiki.com/wiki/euv-lithography
  ko: https://mimirwiki.com/ko/wiki/euv-lithography
  ja: https://mimirwiki.com/ja/wiki/euv-lithography
  zh: https://mimirwiki.com/zh/wiki/euv-lithography
  es: https://mimirwiki.com/es/wiki/euv-lithography
  de: https://mimirwiki.com/de/wiki/euv-lithography
  fr: https://mimirwiki.com/fr/wiki/euv-lithography
  pt: https://mimirwiki.com/pt/wiki/euv-lithography
  ru: https://mimirwiki.com/ru/wiki/euv-lithography
  hi: https://mimirwiki.com/hi/wiki/euv-lithography
  ar: https://mimirwiki.com/ar/wiki/euv-lithography
---

> Canonical page: [https://mimirwiki.com/it/wiki/euv-lithography](https://mimirwiki.com/it/wiki/euv-lithography)

# Litografia ultravioletta estrema (EUV)

> La litografia ultravioletta estrema (EUV) stampa gli strati più complessi dei chip avanzati usando luce a 13,5 nm. Solo ASML produce queste macchine, che secondo Tom's Hardware costano circa 180 milioni di dollari ciascuna, o circa 380 milioni per la più recente variante ad alta apertura numerica (High-NA). Non sono mai state vendute alla Cina. Il gruppo di ricerca Epoch AI stima che nel 2026 la produzione dei chip per l'IA di Nvidia abbia assorbito tra il 5,8% e l'8,9% della capacità EUV mondiale.

La litografia ultravioletta estrema (EUV) è un processo di fabbricazione di semiconduttori che stampa schemi circuitali su wafer di silicio tramite luce a lunghezza d'onda molto corta, pari a 13,5 nanometri. I produttori di microchip la impiegano per tracciare le linee più sottili nei chip avanzati per l'intelligenza artificiale e per gli smartphone. Poiché anche l'aria assorbe questa radiazione, i macchinari operano sottovuoto e utilizzano specchi al posto delle lenti. L'azienda olandese ASML è l'unico produttore al mondo di sistemi EUV.

**Noto anche come:** EUV, EUVL, Litografia EUV, EUV High-NA

## Fatti chiave

- **Lunghezza d'onda:** 13,5 nm, oltre 14 volte inferiore alla luce a 193 nm dei macchinari precedenti [2]
- **Produttore:** Esclusivamente ASML; 48 sistemi EUV consegnati nel 2025 [7]
- **Prezzo (Tom's Hardware):** Circa 180 milioni di dollari (NXE:3800E); circa 380 milioni di dollari (EXE:5200B, High-NA) (al 2026-05-01) [7]
- **Risoluzione:** 13 nm (EUV standard); 8 nm (EUV High-NA) [3]
- **Quota usata per i chip IA di Nvidia (stima Epoch AI):** 5,8-8,9% della capacità EUV mondiale nel 2026 (al 2026-12-22) [1]

## Dati essenziali

- **Lunghezza d'onda:** 13,5 nm [2]
- **Sorgente luminosa:** Plasma indotto da laser su gocce di stagno (50.000 volte al secondo) [2]
- **Ottica:** Percorso sottovuoto, specchi multistrato, reticolo riflettente [3]
- **EUV standard (NXE):** 0,33 NA, risoluzione 13 nm [3]
- **EUV High-NA (EXE):** 0,55 NA, risoluzione 8 nm [3]
- **Produttore:** ASML (unico al mondo) [1]
- **Consegne nel 2025:** 48 macchinari EUV (Tom's Hardware) [7]
- **Prezzi riportati:** Circa 180 milioni di dollari (NXE:3800E); circa 380 milioni di dollari (EXE:5200B) (al 2026-05-01) [7]

## Come la litografia ultravioletta estrema genera la luce e stampa i circuiti

Per generare luce a 13,5 nm, secondo [ASML](https://mimirwiki.com/it/wiki/asml) la litografia EUV commerciale spara gocce di stagno fuso del diametro di circa 25 micrometri a una velocità di 70 metri al secondo.[2] Un primo impulso laser più debole appiattisce ciascuna goccia, mentre un secondo impulso più potente la vaporizza trasformandola in plasma che emette radiazione nell'ultravioletto estremo; questo processo si ripete 50.000 volte al secondo.[2]

Poiché l'aria assorbe la luce a 13,5 nm, l'intero percorso ottico è mantenuto sottovuoto.[3] Al posto delle lenti in vetro, i sistemi EUV fanno rimbalzare la luce su specchi multistrato per rimpicciolire di quattro volte il disegno del circuito proveniente da un reticolo riflettente (la fotomaschera principale) e proiettarlo sul wafer di silicio.[3] I produttori di semiconduttori non stampano ogni strato con la tecnologia EUV: solo i livelli più complessi la richiedono, mentre per quelli più semplici si usano ancora i precedenti strumenti nell'ultravioletto profondo (DUV).[3]

## Confronto tra DUV, EUV ed EUV High-NA

Una lunghezza d'onda più corta consente di tracciare linee più sottili. I macchinari precedenti nell'ultravioletto profondo (DUV) con laser a fluoruro di argon impiegano luce a 193 nm, mentre la lunghezza d'onda della luce EUV è oltre 14 volte inferiore.[2] L'apertura numerica (NA) indica la quantità di luce che il sistema ottico riesce a raccogliere; anche un valore di NA più elevato permette di ottenere tracciati più fini.[3][6]

| Metodo | Lunghezza d'onda | NA | Dimensione minima | Macchinario d'esempio |
| --- | --- | --- | --- | --- |
| DUV (fluoruro di argon) | 193 nm [2] | 1,35 (a immersione NXT:2100i) [7] | 38 nm (ASML) [2] | TWINSCAN NXT:2100i [7] |
| EUV (low-NA) | 13,5 nm [2] | 0,33 [3] | 13 nm [3] | NXE:3800E [7] |
| EUV High-NA | 13,5 nm [2] | 0,55 [3] | 8 nm [3] | EXE:5200B [7] |

Secondo *Semiconductor Engineering*, la tecnologia EUV ad alta apertura numerica (High-NA EUV) comporta nuove difficoltà tecniche. L'immagine rimane nitida entro un intervallo verticale più ristretto (minore profondità di fuoco) e l'area stampata in una singola esposizione risulta ridotta lungo una direzione; di conseguenza, i progetti di grandi dimensioni potrebbero richiedere l'unione di due esposizioni distinte (*stitching*).[6]

## Storia della litografia EUV dal laboratorio alla fabbrica

Secondo la ricostruzione storica di ASML, il ricercatore giapponese Hiroo Kinoshita proiettò le prime immagini EUV a metà degli anni Ottanta e presentò i risultati durante una conferenza nel 1986.[4] ASML avviò lo sviluppo di sistemi EUV nel 1997 e consegnò i primi prototipi nel 2006 al centro di ricerca belga imec e alla State University of New York di Albany.[4]

Nel 2010 ASML spedì il primo macchinario di pre-produzione, denominato `NXE:3100`, a un laboratorio di ricerca di Samsung. Furono necessari altri nove anni prima che i clienti immettessero sul mercato prodotti realizzati tramite litografia EUV.[4] ASML dichiara di aver investito oltre 6 miliardi di euro nell'arco di 17 anni per portare l'EUV alla produzione industriale.[3]

## Produttore dei macchinari EUV, prezzi, utilizzatori e restrizioni all'esportazione verso la Cina

L'azienda olandese ASML è l'unica al mondo a fabbricare macchinari EUV.[1][7] Secondo *Tom's Hardware* (1º maggio 2026), nel 2025 ASML ha consegnato 48 sistemi EUV, a un prezzo indicativo di 180 milioni di dollari per un modello `NXE:3800E` e di circa 380 milioni di dollari per un sistema High-NA `EXE:5200B`.[7] Il 17 luglio 2025 TrendForce ha riferito che ASML aveva confermato la prima consegna di un sistema High-NA `EXE:5200`, secondo le indiscrezioni destinato ai preparativi per il processo produttivo `14A` di Intel.[9]

- **Intel:** prevede di impiegare l'EUV High-NA nel proprio processo `14A`, puntando ad avviare la produzione di prova (*risk production*) nel 2027 (*Tom's Hardware*).[7]
- **SK hynix:** ha installato un sistema commerciale High-NA nel proprio stabilimento M16 a Icheon, in Corea del Sud, nel settembre 2025 (*Tom's Hardware*).[7]
- **[Samsung Electronics](https://mimirwiki.com/it/wiki/samsung-foundry):** ha ricevuto il suo primo sistema `EXE:5200B` nell'ottobre 2025 (*Tom's Hardware*).[7]
- **TSMC:** ha dichiarato che non utilizzerà la litografia EUV High-NA per i propri nodi produttivi `A16` e `A14` (*Tom's Hardware*).[7]
- **imec:** ha annunciato l'arrivo di un sistema ASML `EXE:5200` High-NA il 18 marzo 2026.[5]

I macchinari EUV non sono mai stati venduti alla Cina. Come riportato da *Tom's Hardware*, le vendite sono bloccate dal 2019 su pressione degli Stati Uniti, nonostante alcuni clienti cinesi avessero già effettuato ordini.[7] Secondo BBC News, la legge statunitense [Export Controls Modernization Act](https://mimirwiki.com/it/wiki/export-controls-modernization-act), approvata dal Congresso nel dicembre 2026, qualora entrasse in vigore potrebbe avere ripercussioni anche sui macchinari meno avanzati e sui servizi di manutenzione.[8]

## Capacità EUV stimata per la produzione dei chip IA di Nvidia

Il 22 dicembre 2026 il gruppo di ricerca Epoch AI ha pubblicato una stima basata su modelli matematici riguardante la quota della capacità globale di stampa EUV su wafer impiegata per fabbricare i chip per l'IA di [Nvidia](https://mimirwiki.com/it/wiki/nvidia).[1] Con una singola esposizione si intende il passaggio di un wafer di silicio attraverso un macchinario EUV una volta per stampare un singolo strato circuitale.[1]

| Anno | Quota della capacità EUV mondiale (intervallo stimato) | Esposizioni (stima) |
| --- | --- | --- |
| 2023 | 0,6-1,2% [1] | 0,73 milioni [1] |
| 2025 | 4,1-6,6% [1] | 7,4 milioni [1] |
| 2026 | 5,8-8,9% [1] | 12,6 milioni [1] |

Secondo Epoch AI, circa il 60% dell'incremento è derivato dalle [memorie ad alta larghezza di banda (HBM)](https://mimirwiki.com/it/wiki/hbm4e) abbinate ai chip.[1] Nel 2026 le esposizioni destinate ai chip di Nvidia sono cresciute di circa il 72%, a fronte di un aumento della capacità EUV mondiale compreso tra il 24% e il 25%.[1] Le stime partono dal presupposto che i microchip vengano stampati due trimestri prima della vendita; pertanto, i valori a partire dal secondo trimestre del 2026 si basano in parte sulle previsioni commerciali.[1] Nvidia e i suoi fornitori divulgano pochi dei dati sottostanti.[1]

## Domande frequenti

### Che cos'è la litografia ultravioletta estrema (EUV)?

La litografia ultravioletta estrema (EUV) è un processo di fabbricazione di semiconduttori che stampa circuiti su wafer di silicio utilizzando luce con lunghezza d'onda di 13,5 nanometri. I produttori la impiegano per gli strati più complessi dei microchip avanzati, ricorrendo ai precedenti macchinari nell'ultravioletto profondo (DUV) per i livelli restanti. [2][3]

### Chi produce i macchinari per la litografia EUV?

L'azienda olandese ASML è l'unica al mondo a produrre macchinari EUV. Secondo Tom's Hardware, nel 2025 ne ha consegnati 48 esemplari. [1][7]

### Quanto costa un macchinario EUV?

Secondo quanto riportato da Tom's Hardware nel maggio 2026, un macchinario EUV costa circa 180 milioni di dollari (modello NXE:3800E di ASML), mentre il più recente modello ad alta apertura numerica (High-NA) EXE:5200B costa circa 380 milioni di dollari. [7]

### In che cosa differisce l'EUV High-NA dall'EUV standard?

L'EUV High-NA impiega la stessa luce a 13,5 nm ma ne raccoglie una quantità maggiore: l'apertura numerica (NA) sale infatti da 0,33 a 0,55. Ciò consente di stampare strutture da 8 nm, rispetto ai 13 nm dell'EUV standard. In contropartita, l'area stampata in una singola esposizione risulta ridotta lungo una direzione. [3][6]

### La Cina può acquistare macchinari per la litografia EUV?

No. Secondo Tom's Hardware, i macchinari EUV non sono mai stati venduti alla Cina e le esportazioni sono bloccate dal 2019 su pressione degli Stati Uniti. Anche l'Export Controls Modernization Act statunitense, approvato dal Congresso nel dicembre 2026, potrebbe incidere sui macchinari meno avanzati e sulla manutenzione qualora diventasse legge. [7][8]

### Quanta parte della capacità EUV mondiale viene utilizzata per i chip IA di Nvidia?

Secondo le stime di Epoch AI, nel 2026 la fabbricazione dei chip per l'intelligenza artificiale di Nvidia ha assorbito tra il 5,8% e l'8,9% della capacità EUV mondiale, in crescita rispetto allo 0,6-1,2% del 2023. Circa il 60% di questo aumento è dovuto alle memorie ad alta larghezza di banda collegate ai chip. [1]

## Frasi citabili

- La litografia ultravioletta estrema (EUV) stampa i circuiti dei microchip usando luce a 13,5 nm, una lunghezza d'onda oltre 14 volte più corta rispetto ai 193 nm dei sistemi DUV a fluoruro di argon. [2]
- Secondo ASML, la luce EUV viene generata 50.000 volte al secondo colpendo gocce di stagno fuso (larghe circa 25 micrometri e in movimento a 70 m/s) con due impulsi laser sottovuoto. [2][3]
- ASML realizza due fasce di sistemi EUV: i modelli NXE con apertura numerica 0,33 (risoluzione di 13 nm) e i modelli EXE High-NA con apertura numerica 0,55 (risoluzione di 8 nm). [3]
- ASML ha avviato il proprio programma EUV nel 1997, ha consegnato i primi prototipi nel 2006 e ha spedito a Samsung il macchinario di pre-produzione NXE:3100 nel 2010. [4]
- Secondo Tom's Hardware, ASML è l'unico produttore di macchinari EUV; nel 2025 ne ha consegnati 48 e il loro costo è di circa 180 milioni di dollari (NXE:3800E) o 380 milioni di dollari (EXE:5200B High-NA). [1][7]
- Intel prevede di usare l'EUV High-NA per il processo 14A, SK hynix e Samsung Electronics hanno ricevuto macchinari High-NA nel 2025, mentre TSMC ha dichiarato che non userà l'High-NA per i processi A16 e A14. [7]
- Epoch AI stima che nel 2026 la produzione dei chip per l'IA di Nvidia abbia impiegato il 5,8-8,9% della capacità EUV mondiale, rispetto allo 0,6-1,2% del 2023. [1]
- Secondo Tom's Hardware, i macchinari EUV non sono mai stati venduti alla Cina; le vendite sono bloccate dal 2019 su pressione degli Stati Uniti. [7]

## Cronologia

- 1986: Hiroo Kinoshita presenta durante una conferenza le prime immagini proiettate tramite luce EUV. [4]
- 1997: ASML avvia lo sviluppo commerciale della litografia EUV. [4]
- 2006: ASML consegna i primi prototipi EUV al centro imec in Belgio e alla State University of New York di Albany. [4]
- 2010: ASML spedisce il suo primo macchinario EUV di pre-produzione, l'NXE:3100, a un laboratorio di ricerca di Samsung. [4]
- 2025-07-17: TrendForce riferisce che ASML ha confermato la prima consegna di un sistema EUV High-NA EXE:5200, secondo le indiscrezioni legata ai preparativi per il processo 14A di Intel. [9]
- 2025-09: SK hynix installa un sistema commerciale EUV High-NA nel proprio stabilimento M16 a Icheon (Tom's Hardware). [7]
- 2025-10: Samsung Electronics riceve il suo primo sistema EUV High-NA EXE:5200B (Tom's Hardware). [7]
- 2026-03-18: Il centro imec annuncia l'arrivo di un sistema ASML EXE:5200 EUV High-NA. [5]
- 2026-12-22: Epoch AI stima che nel 2026 la fabbricazione dei chip per l'IA di Nvidia abbia assorbito il 5,8-8,9% della capacità EUV mondiale. [1]

## Fonti

1. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. pubblicato 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (verificato 2026-12-28; tier 2: academic or news)
2. Light & lasers - Lithography principles. ASML. https://www.asml.com/en/technology/lithography-principles/light-and-lasers (verificato 2026-12-28; tier 3: official site)
3. EUV lithography systems - Products. ASML. https://www.asml.com/en/products/euv-lithography-systems (verificato 2026-12-28; tier 3: official site)
4. Making EUV: from lab to fab. ASML. pubblicato 2022-03-30. https://www.asml.com/en/company/stories/2022/making-euv-lab-to-fab (verificato 2026-12-28; tier 3: official site)
5. Imec receives the world's most advanced High NA EUV system. imec. pubblicato 2026-03-18. https://www.imec-int.com/en/press/imec-receives-worlds-most-advanced-high-na-euv-system (verificato 2026-12-28; tier 3: official site)
6. EUV: Extreme Ultraviolet Lithography. Semiconductor Engineering. https://semiengineering.com/knowledge_centers/manufacturing/lithography/euv/ (verificato 2026-12-28; tier 2: academic or news)
7. ASML's roadmap for chipmaking lithography tools examined - from DUV to Low-NA, High-NA, Hyper-NA, and beyond. Tom's Hardware. pubblicato 2026-05-01. https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na (verificato 2026-12-28; tier 2: academic or news)
8. China warns of global economic chaos over US chip law. BBC News. pubblicato 2026-12-25. https://www.bbc.co.uk/news/articles/c9x22ny8pjpno (verificato 2026-12-28; tier 2: academic or news)
9. [News] ASML Confirms First High-NA EUV EXE:5200 Shipment, Reportedly Prepping for Intel's 14A in 2027. TrendForce. pubblicato 2025-07-17. https://www.trendforce.com/news/2025/07/17/news-asml-confirms-first-high-na-euv-exe5200-shipment-reportedly-prepping-for-intels-14a-in-2027/ (verificato 2026-12-28; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Litografia ultravioletta estrema (EUV)." Versione 0d54b5ce, 2026-12-28. https://mimirwiki.com/it/wiki/euv-lithography
---

Canonical page: [https://mimirwiki.com/it/wiki/euv-lithography](https://mimirwiki.com/it/wiki/euv-lithography)
