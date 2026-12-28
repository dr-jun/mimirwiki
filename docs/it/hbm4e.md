---
title: "HBM4E"
subtitle: "Memoria ad alta larghezza di banda di settima generazione per processori per IA"
canonical_url: https://mimirwiki.com/it/wiki/hbm4e
language: it
page_class: concept
revision_sha256: eb38a7537c4ace5ad579e55f3811ecdcae21c541aa366518b0834997ea6c7ac4
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/it/wiki/hbm4e.md
  txt: https://mimirwiki.com/it/wiki/hbm4e.txt
  json: https://mimirwiki.com/it/wiki/hbm4e.json
  jsonld: https://mimirwiki.com/it/wiki/hbm4e.jsonld
translations:
  en: https://mimirwiki.com/wiki/hbm4e
  ko: https://mimirwiki.com/ko/wiki/hbm4e
  ja: https://mimirwiki.com/ja/wiki/hbm4e
  zh: https://mimirwiki.com/zh/wiki/hbm4e
  es: https://mimirwiki.com/es/wiki/hbm4e
  de: https://mimirwiki.com/de/wiki/hbm4e
  fr: https://mimirwiki.com/fr/wiki/hbm4e
  pt: https://mimirwiki.com/pt/wiki/hbm4e
  ru: https://mimirwiki.com/ru/wiki/hbm4e
  hi: https://mimirwiki.com/hi/wiki/hbm4e
  ar: https://mimirwiki.com/ar/wiki/hbm4e
---

> Canonical page: [https://mimirwiki.com/it/wiki/hbm4e](https://mimirwiki.com/it/wiki/hbm4e)

# HBM4E

> L'HBM4E è la memoria ad alta larghezza di banda di settima generazione per processori per IA. L'azienda di tecnologie di memoria Rambus la indica a 16 Gbps per pin e circa 4,1 TB/s per pila, il doppio della velocità standard dell'HBM4. Samsung Electronics ha spedito i primi campioni il 29 maggio 2026. SK hynix ha annunciato il 27 dicembre 2026 di aver avviato la produzione in serie di una versione a 8 strati da 32 GB.

L'HBM4E è la settima generazione della memoria ad alta larghezza di banda (High Bandwidth Memory, HBM), un tipo di memoria che impila chip DRAM l'uno sull'altro ed è collocata subito accanto a un processore per l'intelligenza artificiale (IA). Invia dati al processore più velocemente rispetto alla generazione precedente, HBM4. Alla base di ciascuna pila si trova un chip di base (base die), un circuito integrato che controlla il traffico tra la memoria e il processore. SK hynix, Samsung Electronics e Micron sviluppano o producono l'HBM4E per i processori per IA previsti a partire dal 2027.

**Noto anche come:** High Bandwidth Memory 4E, HBM di settima generazione

## Fatti chiave

- **Velocità (confronto Rambus):** 16 Gbps per pin; 4.096 GB/s per pila [7]
- **Primi campioni:** Samsung Electronics, 12 strati 48 GB, 29 maggio 2026 (al 2026-05-29) [5]
- **Campioni SK hynix:** 12 strati 48 GB, 18 giugno 2026 (al 2026-06-18) [2]
- **Produzione in serie SK hynix:** 8 strati 32 GB, annunciata il 27 dicembre 2026 (al 2026-12-27) [1]
- **Standard della generazione precedente:** HBM4, standard JEDEC JESD270-4A (dicembre 2025) [6]

## Dati essenziali

- **Generazione:** HBM di settima generazione (segue HBM4) [11]
- **Tipo di memoria:** Chip DRAM impilati su un chip di base (base die) [1]
- **Ampiezza dell'interfaccia:** 2.048 bit, come l'HBM4 [7]
- **Velocità (confronto Rambus):** 16 Gbps per pin; 4.096 GB/s per pila [7]
- **Capacità annunciate:** 8 strati 32 GB, 12 strati 48 GB, 16 strati 64 GB (prevista) [5]
- **Standard della generazione precedente:** JEDEC JESD270-4A, versione 1.1 (dicembre 2025) [6]
- **Principali produttori:** SK hynix, Samsung Electronics, Micron [9]
- **Ultimo traguardo:** SK hynix avvia la produzione in serie della versione a 8 strati da 32 GB (2026-12-27) (al 2026-12-27) [1]

## Come funziona l'HBM4E e perché i chip per IA la utilizzano

L'HBM4E, come le precedenti memorie ad alta larghezza di banda, impila i chip DRAM l'uno sull'altro e posiziona la pila subito accanto al processore.[6][7] I due componenti sono collegati da un percorso molto ampio di 2.048 linee dati, consentendo il trasferimento simultaneo di una grande quantità di informazioni.[7] I processori per IA ne hanno bisogno perché la larghezza di banda della memoria è diventata uno dei principali colli di bottiglia per i carichi di lavoro dell'intelligenza artificiale.[7]

Il chip di base (base die) sul fondo della pila controlla il movimento dei dati tra i chip DRAM impilati e il sistema esterno.[1] Gli spazi tra i chip vengono riempiti per proteggere i circuiti. SK hynix chiama il proprio metodo Advanced MR-MUF: un materiale protettivo liquido viene iniettato tra i chip e fatto indurire.[1]

## Confronto tra HBM4E, HBM3E e HBM4

L'HBM4 ha raddoppiato l'ampiezza dell'interfaccia rispetto all'HBM3E e l'HBM4E raddoppia la velocità standard per pin dell'HBM4, secondo Rambus, un'azienda che commercializza progetti di controller di memoria.[7] Lo standard HBM4 pubblicato dall'organismo di settore JEDEC è il JESD270-4A (versione 1.1, dicembre 2025).[6]

| Generazione | Velocità per pin | Ampiezza dell'interfaccia | Larghezza di banda per pila |
| --- | --- | --- | --- |
| HBM3E | 9,6 Gbps [7] | 1.024 bit [7] | 1.229 GB/s [7] |
| HBM4 | 8,0 Gbps [7] | 2.048 bit [7] | 2.048 GB/s [7] |
| HBM4E | 16,0 Gbps [7] | 2.048 bit [7] | 4.096 GB/s [7] |

Gbps indica gigabit al secondo. I prodotti reali differiscono da queste velocità di riferimento. Samsung Electronics, ad esempio, ha dichiarato 11,7 Gbps per la propria HBM4 nei test.[5]

## Sviluppo dell'HBM4E presso SK hynix, Samsung Electronics e Micron

SK hynix, Samsung Electronics e Micron hanno annunciato prodotti o piani relativi all'HBM4E a dicembre 2026.[1][5][9]

| Azienda | Strati e capacità | Velocità dichiarata dall'azienda | Chip di base | Stato |
| --- | --- | --- | --- | --- |
| [SK hynix](https://mimirwiki.com/it/wiki/sk-hynix) | 8 strati 32 GB e 12 strati 48 GB [1] | Oltre 16 Gbps per pin (8 strati) [1] | Processo a 12 nm [1] | Campioni a 12 strati a giugno 2026; 8 strati in produzione in serie, annunciata il 27 dicembre 2026 [1][2] |
| [Samsung Electronics](https://mimirwiki.com/it/wiki/samsung-foundry) | 12 strati 48 GB; 8 strati 32 GB e 16 strati 64 GB previste [5] | 14 Gbps per pin, fino a 16 Gbps; fino a 3,6 TB/s per pila [5] | Processo a 4 nm, realizzato da Samsung Foundry [5] | Campioni a 12 strati a maggio 2026; produzione in serie prevista per la prima metà del 2027, possibilmente a marzo, secondo SamMobile [5][8] |
| [Micron Technology](https://mimirwiki.com/it/wiki/micron-technology) | Non annunciati | Non annunciata | Versioni personalizzate prodotte da TSMC [10] | Produzione in serie prevista per il 2027 [9] |

Sia SK hynix sia Samsung producono i chip DRAM con il processo di sesta generazione della classe a 10 nm, noto come 1c.[1][5] Samsung afferma che la propria HBM4E a 12 strati è del 16% più efficiente dal punto di vista energetico rispetto all'HBM4 e offre una resistenza termica migliore di oltre il 14%.[5]

## Annuncio della produzione in serie dell'HBM4E a 8 strati di SK hynix

SK hynix ha annunciato il 27 dicembre 2026 di aver completato lo sviluppo dell'HBM4E e avviato la produzione in serie della versione a 8 strati. Ciascuna pila contiene otto chip DRAM da 32 gigabit, per un totale di 32 GB.[1] Yonhap News Agency ha riferito che nessun'altra azienda aveva mai prodotto in serie memorie HBM4E a 8 strati in precedenza.[11] Secondo SK hynix, il prodotto opera a oltre 16 Gbps per pin e garantisce un'efficienza energetica superiore di oltre il 20% rispetto all'HBM4. Il dato mette a confronto diretto i due prodotti di memoria.[1]

SK hynix aveva spedito campioni di una versione a 12 strati da 48 GB nel giugno 2026.[2] Ha scelto di avviare la produzione in serie partendo dalla versione a 8 strati perché i clienti richiedono un numero maggiore di pile HBM per assemblare più acceleratori per IA e la loro domanda si è spostata verso le pile a 8 strati da 32 GB, ha dichiarato l'azienda.[1] *The Hankyoreh* ha riportato che la produzione iniziale è destinata principalmente ai test da parte dei clienti.[3] La fornitura su larga scala seguirà il calendario di lancio dei prodotti dei clienti, secondo SK hynix.[1]

## Acceleratori per IA previsti e prospettive di fornitura per l'HBM4E

L'HBM4E è progettata per gli acceleratori per IA, i processori che addestrano ed eseguono i modelli di intelligenza artificiale. *The Korea Times* ha riferito nel giugno 2026 che Vera Rubin Ultra di [Nvidia](https://mimirwiki.com/it/wiki/nvidia), prevista per il 2027, utilizzerà probabilmente 12 pile HBM4E per GPU, rispetto alle otto pile HBM4 presenti in Vera Rubin.[4]

La diffusione delle memorie HBM incide anche sulle apparecchiature per la produzione di semiconduttori. Il gruppo di ricerca Epoch AI ha stimato nel dicembre 2026 che l'HBM ha rappresentato circa il 60% della crescita registrata dal 2023 al 2026 nell'impiego della [litografia ultravioletta estrema (EUV)](https://mimirwiki.com/it/wiki/euv-lithography) per i chip per IA di Nvidia.[12]

## Domande frequenti

### Che cos'è l'HBM4E?

L'HBM4E è la settima generazione della memoria ad alta larghezza di banda. Impila chip DRAM l'uno sull'altro ed è posizionata accanto a un processore per IA, affinché i dati raggiungano il processore più velocemente rispetto alla generazione precedente, HBM4. [1][7][11]

### In che cosa differisce l'HBM4E dall'HBM4?

L'HBM4E trasmette i dati più rapidamente utilizzando la stessa interfaccia a 2.048 bit dell'HBM4. In un confronto realizzato da Rambus, l'HBM4E opera a 16 Gbps per pin e 4.096 GB/s per pila, il doppio della velocità standard dell'HBM4 pari a 8 Gbps e 2.048 GB/s. I prodotti effettivi variano: l'HBM4 di Samsung ha raggiunto 11,7 Gbps nei test. [5][7]

### Qual è la velocità dell'HBM4E?

L'HBM4E è valutata a 16 Gbps per pin, ovvero 4.096 GB/s per pila, in un confronto di Rambus. SK hynix dichiara che il suo prodotto a 8 strati supera i 16 Gbps per pin. Samsung Electronics afferma che i suoi campioni a 12 strati operano a 14 Gbps e possono raggiungere i 16 Gbps. [1][5][7]

### Quando SK hynix ha avviato la produzione in serie dell'HBM4E?

SK hynix ha annunciato l'avvio della produzione in serie dell'HBM4E il 27 dicembre 2026 con la versione a 8 strati da 32 GB. Yonhap News Agency ha riferito che si tratta della prima HBM4E a 8 strati prodotta in serie. La fornitura su larga scala seguirà il calendario di lancio dei prodotti dei clienti. [1][11]

### Perché SK hynix ha prodotto in serie l'HBM4E a 8 strati prima di quella a 12 strati?

SK hynix ha affermato che la domanda dei clienti si è spostata sulla versione a 8 strati da 32 GB perché la realizzazione di un maggior numero di acceleratori per IA richiede più pile HBM. L'azienda aveva spedito campioni a 12 strati da 48 GB nel giugno 2026. The Hankyoreh ha riportato che la prima produzione a 8 strati è destinata soprattutto ai test dei clienti. [1][2][3]

### Quando Samsung Electronics e Micron produrranno in serie l'HBM4E?

Samsung Electronics aveva pianificato la produzione in serie per la prima metà del 2027, e SamMobile ha riferito il 14 dicembre 2026, citando un quotidiano sudcoreano, che la data è stata anticipata a marzo 2027. Micron prevede di produrre in serie l'HBM4E nel 2027, secondo TrendForce. [8][9]

## Frasi citabili

- L'HBM4E è la settima generazione della memoria ad alta larghezza di banda, che impila chip DRAM su un chip di base (base die) accanto a un processore per IA. [1][11]
- In un confronto di Rambus, l'HBM4E opera a 16 Gbps per pin su un'interfaccia a 2.048 bit, per 4.096 GB/s per pila, il doppio della velocità standard dell'HBM4. [7]
- JEDEC ha pubblicato lo standard JESD270-4A (versione 1.1) per la generazione precedente HBM4 nel dicembre 2025. [6]
- SK hynix ha annunciato il 27 dicembre 2026 di aver avviato la produzione in serie dell'HBM4E a 8 strati da 32 GB, indicata da Yonhap News Agency come un primato nel settore. [1][11]
- Secondo SK hynix, la propria HBM4E a 8 strati opera a oltre 16 Gbps per pin ed è più efficiente dal punto di vista energetico di oltre il 20% rispetto all'HBM4. [1]
- Samsung Electronics ha iniziato a spedire campioni di HBM4E a 12 strati da 48 GB il 29 maggio 2026 e indica una velocità di 14 Gbps per pin, con la possibilità di raggiungere fino a 16 Gbps. [5]
- Micron prevede di produrre in serie l'HBM4E nel 2027 e TSMC realizzerà i suoi chip di base personalizzati. [9][10]
- The Korea Times ha riferito nel giugno 2026 che Vera Rubin Ultra di Nvidia, prevista per il 2027, utilizzerà probabilmente 12 pile HBM4E per GPU. [4]

## Cronologia

- 2024-12-20: Tom's Hardware riferisce che TSMC produrrà chip di base HBM4E personalizzati per Micron. [10]
- 2025-12-01: JEDEC pubblica lo standard HBM4 JESD270-4A (versione 1.1, datata dicembre 2025). [6]
- 2026-05-29: Samsung Electronics spedisce ai clienti campioni di HBM4E a 12 strati da 48 GB. [5]
- 2026-06-18: SK hynix spedisce ai clienti campioni di HBM4E a 12 strati da 48 GB. [2]
- 2026-12-14: SamMobile riferisce che Samsung Electronics ha anticipato la produzione in serie dell'HBM4E a marzo 2027. [8]
- 2026-12-27: SK hynix annuncia l'avvio della produzione in serie dell'HBM4E a 8 strati da 32 GB. [1][11]

## Fonti

1. SK hynix Completes Development and Begins Mass Production of 'HBM4E'. SK hynix. pubblicato 2026-12-27. https://news.skhynix.com/en/mass-production-hbm4e/ (verificato 2026-12-28; tier 3: official site)
2. SK hynix Ships Samples of 12-Layer Next-Gen 'HBM4E'. SK hynix. pubblicato 2026-06-18. https://news.skhynix.com/en/sk-hynix-ships-samples-of-12-layer-next-gen-hbm4e-2/ (verificato 2026-12-28; tier 3: official site)
3. SK하이닉스, 차세대 메모리 'HBM4E' 8단 양산 개시. 한겨레. pubblicato 2026-12-27. https://www.hani.co.kr/arti/economy/marketing/1293787.html (verificato 2026-12-28; tier 2: academic or news)
4. SK hynix ships 12-high HBM4E samples to customers. The Korea Times. pubblicato 2026-06-18. https://www.koreatimes.co.kr/business/tech-science/20260618/sk-hynix-ships-12-high-hbm4e-samples-to-customers (verificato 2026-12-28; tier 2: academic or news)
5. Samsung Electronics Begins Shipment of Industry-First HBM4E Samples. Samsung Electronics. pubblicato 2026-05-29. https://news.samsung.com/global/samsung-electronics-begins-shipment-of-industry-first-hbm4e-samples (verificato 2026-12-28; tier 3: official site)
6. High Bandwidth Memory (HBM4) DRAM. JEDEC. pubblicato 2025-12-01. https://www.jedec.org/standards-documents/docs/jesd270-4a (verificato 2026-12-28; tier 2: academic or news)
7. High Bandwidth Memory (HBM): Everything You Need to Know. Rambus. pubblicato 2026-03-04. https://www.rambus.com/blogs/hbm3-everything-you-need-to-know/ (verificato 2026-12-28; tier 3: official site)
8. Samsung could become the world's first company to mass-produce HBM4E chips. SamMobile. pubblicato 2026-12-14. https://www.sammobile.com/news/samsung-become-world-first-company-make-hbm4e-chips/ (verificato 2026-12-28; tier 2: academic or news)
9. [News] Samsung Starts Shipping Industry-First HBM4E Samples 3 Months After HBM4 Ramp; Performance Up 20%+. TrendForce. pubblicato 2026-05-29. https://www.trendforce.com/news/2026/05/29/news-samsung-starts-shipping-industry-first-hbm4e-samples-three-months-after-hbm4-mass-production-performance-up-over-20/ (verificato 2026-12-28; tier 2: academic or news)
10. Micron's HBM4E heralds a new era of customized memory for AI GPUs and beyond. Tom's Hardware. pubblicato 2024-12-20. https://www.tomshardware.com/pc-components/gpus/microns-hbm4e-heralds-a-new-era-of-customized-memory-for-ai-gpus-and-beyond (verificato 2026-12-28; tier 2: academic or news)
11. SK하이닉스, 7세대 HBM4E 개발 완료…세계 최초 8단 양산 개시(종합). 연합뉴스. pubblicato 2026-12-27. https://www.yna.co.kr/view/AKR20261227012800003 (verificato 2026-12-28; tier 2: academic or news)
12. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. pubblicato 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (verificato 2026-12-28; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "HBM4E." Versione eb38a753, 2026-12-28. https://mimirwiki.com/it/wiki/hbm4e
---

Canonical page: [https://mimirwiki.com/it/wiki/hbm4e](https://mimirwiki.com/it/wiki/hbm4e)
