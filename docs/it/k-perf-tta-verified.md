---
title: "K-Perf TTA Verified"
subtitle: "Servizio di test e certificazione accreditato dalla TTA (Corea del Sud) per le prestazioni reali dei semiconduttori IA"
canonical_url: https://mimirwiki.com/it/wiki/k-perf-tta-verified
language: it
page_class: entity
revision_sha256: 176bce7a7a6dbab4114693f2d8e0bf3a46a4415b0dbd9b5a919f4ef68a02131e
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/k-perf-tta-verified.md
  txt: https://mimirwiki.com/it/wiki/k-perf-tta-verified.txt
  json: https://mimirwiki.com/it/wiki/k-perf-tta-verified.json
  jsonld: https://mimirwiki.com/it/wiki/k-perf-tta-verified.jsonld
translations:
  en: https://mimirwiki.com/wiki/k-perf-tta-verified
  ko: https://mimirwiki.com/ko/wiki/k-perf-tta-verified
  ja: https://mimirwiki.com/ja/wiki/k-perf-tta-verified
  zh: https://mimirwiki.com/zh/wiki/k-perf-tta-verified
  es: https://mimirwiki.com/es/wiki/k-perf-tta-verified
  de: https://mimirwiki.com/de/wiki/k-perf-tta-verified
  fr: https://mimirwiki.com/fr/wiki/k-perf-tta-verified
  pt: https://mimirwiki.com/pt/wiki/k-perf-tta-verified
  ru: https://mimirwiki.com/ru/wiki/k-perf-tta-verified
  hi: https://mimirwiki.com/hi/wiki/k-perf-tta-verified
  ar: https://mimirwiki.com/ar/wiki/k-perf-tta-verified
---

> Canonical page: [https://mimirwiki.com/it/wiki/k-perf-tta-verified](https://mimirwiki.com/it/wiki/k-perf-tta-verified)

# K-Perf TTA Verified

> Presentato alla Conferenza sulle tecnologie future dei semiconduttori IA 2026 a Seoul il 16 dicembre 2026, K-Perf TTA Verified sottopone a test 38 voci relative a throughput, efficienza energetica e accuratezza, su 12 modelli IA e 9 tipologie di carico di lavoro, imponendo una soglia minima di conservazione dell'accuratezza del 99% rispetto ai modelli di riferimento. I primi risultati di certificazione dei server riguardano il Rebel Server di Rebellions e un server basato su RNGD di FuriosaAI, a supporto degli appalti pubblici e dell'adozione da parte delle imprese. Il testo del comunicato ufficiale della TTA, le tabelle complete dei test per ciascun prodotto e le regole dettagliate di divulgazione restano non confermati.

K-Perf TTA Verified è un servizio accreditato di test e certificazione delle prestazioni, lanciato nel dicembre 2026 dalla Telecommunications Technology Association (TTA) della Corea del Sud per valutare le NPU IA nazionali in condizioni di carico di lavoro reali, utilizzando il framework di benchmark K-Perf.

**Noto anche come:** K-Perf, K-Perf TTA Verified, 국산 AI 반도체 성능 인증

## Fatti chiave

- **Ente responsabile:** Telecommunications Technology Association (TTA), Corea del Sud [2]
- **Lancio ufficiale:** 16-17 dicembre 2026 (Conferenza sulle tecnologie future dei semiconduttori IA 2026, Seoul) [2]
- **Ambito di valutazione:** 38 voci (prestazioni, consumi, accuratezza); 12 modelli IA; 9 tipologie di carico di lavoro; soglia minima di accuratezza del 99% [2]
- **Primi prodotti verificati:** Rebel Server di Rebellions e server basato su RNGD di FuriosaAI (superati i 12 scenari obbligatori) [2]
- **Contesto politico (distinto):** Separato dal budget governativo per R&S sui semiconduttori IA 2027, pari a 425,6 miliardi di KRW [1]

## Dati essenziali

- **Nome del programma:** K-Perf TTA Verified [2]
- **Ente di certificazione:** Telecommunications Technology Association (TTA) [2]
- **Paese:** Corea del Sud [2]
- **Framework di riferimento:** K-Perf (creato congiuntamente nel dicembre 2025 da governo e industria dei semiconduttori IA) [2]
- **Metriche di test:** 38 voci su prestazioni, efficienza energetica e accuratezza pari o superiore al 99% [2]
- **Obiettivo standard per NPU edge:** Primo trimestre 2027 (progetto pilota con DeepX e Mobilint) [2]

## Contesto del lancio e progettazione della valutazione delle NPU in condizioni reali

Annunciato a Seoul il 16 dicembre 2026 e riportato dai media tecnologici coreani tra il 16 e il 17 dicembre, K-Perf TTA Verified è un servizio di test e certificazione accreditato, gestito dalla Telecommunications Technology Association (TTA) sulla base di K-Perf, un framework di valutazione delle prestazioni creato congiuntamente nel dicembre 2025 dal governo sudcoreano e dalle aziende di domanda e offerta di semiconduttori IA.[2][3][4] La TTA ha osservato che i benchmark tradizionali, incentrati sulle GPU (unità di elaborazione grafica), rendevano difficile una valutazione equa delle NPU (unità di elaborazione neurale).[2] Per riflettere le condizioni dei servizi in produzione, la TTA ha intervistato più di 12 operatori di telecomunicazioni, cloud e modelli IA e ha analizzato oltre 70 servizi attivi per definire nove profili di carico di lavoro; dopo il progetto pilota di giugno 2026, la copertura è passata da 4 a 12 modelli IA, inclusi modelli visione-linguaggio (VLM) e IA agentica.[2][5] In condizioni di test uniformi, con strumenti e ambienti identici, la TTA verifica 38 voci che coprono prestazioni, efficienza energetica e accuratezza, richiedendo la conservazione di almeno il 99% dell'accuratezza rispetto agli output di riferimento, in modo che i guadagni di velocità non vadano a scapito della qualità.[2]

## Primi risultati di verifica dei server e ampliamento alle NPU edge

Al lancio, la TTA ha pubblicato i risultati di verifica per i server basati sugli acceleratori Rebel Server di Rebellions e RNGD di FuriosaAI.[2][3][5] Secondo le cronache della conferenza, entrambi i sistemi hanno completato tutti i 12 scenari di test obbligatori senza errori in tutti i livelli di concorrenza, migliorando le prestazioni per watt all'aumentare del carico concorrente; in un test simulato di chatbot per l'assistenza clienti basato su IA, con 128 richieste simultanee per server, le risposte sono iniziate entro 1,1 secondi, con una capacità di circa 32.000 richieste all'ora.[2] La TTA prevede inoltre di finalizzare entro il primo trimestre 2027 una specifica per semiconduttori IA edge destinata a carichi di lavoro per CCTV, robotica e automotive, citando un progetto pilota con DeepX e Mobilint in cui le NPU nazionali hanno registrato un assorbimento medio di 5,05 W, contro i 21,1 W della Jetson Orin Nano di NVIDIA.[2]

## Ruolo negli appalti pubblici rispetto al più ampio budget nazionale per i chip IA

La TTA ha dichiarato che i certificati K-Perf TTA Verified saranno utilizzati per la designazione di prodotti innovativi negli appalti pubblici, per la verifica dei risultati di R&S governativa nell'ambito dei progetti dimostrativi IITP e NIPA e per le valutazioni di adozione da parte delle imprese, osservando che KEPCO, Korea Financial Telecommunications and Clearings Institute (KFTC), Upstage e SK Telecom hanno già adottato K-Perf in una fase iniziale.[2][4][6] I risultati di certificazione dei singoli prodotti nell'ambito di K-Perf TTA Verified sono distinti dal più ampio piano di investimenti del governo sudcoreano per i semiconduttori IA nel 2027, pari a 425,6 miliardi di KRW, annunciato separatamente il 16 dicembre 2026.[1]

## Testo della comunicazione non confermato e divulgazione dei test dettagliati

Alla data del 18 dicembre 2026, il comunicato web ufficiale autonomo della TTA su K-Perf TTA Verified non era stato recuperato pubblicamente, pertanto questa panoramica si basa su resoconti concordi della conferenza, riportati da più testate mediatiche coreane.[2][3][4] Parametri di test granulari, schede complete dei modelli per tutte le 38 voci e politiche pubbliche di divulgazione per i prodotti certificati futuri restano non confermati.[2][5]

## Domande frequenti

### Che cosa certifica K-Perf TTA Verified?

Si tratta di un servizio accreditato di test e certificazione della TTA che valuta i semiconduttori IA (NPU) su 38 voci di prestazioni, consumi e accuratezza, utilizzando 12 modelli IA e 9 tipologie di carico di lavoro reali, con una soglia minima di conservazione dell'accuratezza del 99%. [2][3]

### Quali prodotti nazionali per semiconduttori IA sono stati verificati al lancio?

La TTA ha reso noti i risultati di verifica per il Rebel Server di Rebellions e per il server basato su RNGD di FuriosaAI, che hanno completato entrambi tutti i 12 scenari di test obbligatori senza errori in tutti i livelli di concorrenza. [2][5]

### Dove possono essere utilizzati i certificati K-Perf TTA Verified?

I risultati sono destinati alla designazione di prodotti innovativi negli appalti pubblici, alla convalida della R&S governativa e dei progetti dimostrativi (IITP e NIPA) e alle valutazioni di adozione da parte delle imprese. [2][4]

### Qual è il rapporto tra K-Perf TTA Verified e il budget sudcoreano da 425,6 miliardi di KRW per i chip IA nel 2027?

K-Perf TTA Verified è uno specifico servizio di test e certificazione delle prestazioni gestito dalla TTA, distinto dal più ampio piano nazionale di investimenti per i semiconduttori IA da 425,6 miliardi di KRW per il 2027, annunciato il 16 dicembre 2026. [1][2]

## Frasi citabili

- La TTA ha lanciato ufficialmente K-Perf TTA Verified nel dicembre 2026, durante la Conferenza sulle tecnologie future dei semiconduttori IA 2026 a Seoul, sulla base del framework di benchmark K-Perf del dicembre 2025. [2][3][4]
- Il servizio valuta 38 voci su prestazioni, efficienza energetica e accuratezza, su 12 modelli IA (inclusi VLM e IA agentica) e 9 tipologie di carico di lavoro dei servizi, richiedendo una conservazione dell'accuratezza di almeno il 99%. [2][5]
- I risultati iniziali resi noti riguardano il Rebel Server di Rebellions e il server basato su RNGD di FuriosaAI, che hanno superato 12 scenari obbligatori, mentre la TTA prevede di finalizzare nel primo trimestre 2027 una specifica per chip IA edge. [2][5][6]
- I certificati K-Perf TTA Verified supportano gli appalti pubblici, la verifica della R&S IITP/NIPA e le valutazioni delle imprese, distinti dal più ampio budget governativo da 425,6 miliardi di KRW per i semiconduttori IA nel 2027. [1][2][4]

## Cronologia

- 2025-12: Il governo sudcoreano e le aziende di domanda e offerta di semiconduttori IA stabiliscono congiuntamente lo standard di benchmark K-Perf. [2]
- 2026-06: La TTA conduce la prima verifica pilota di K-Perf su quattro modelli IA. [2]
- 2026-12-16: La TTA presenta K-Perf TTA Verified e i primi risultati di verifica di Rebellions e FuriosaAI a Seoul; il governo annuncia l'investimento da 425,6 miliardi di KRW per i chip IA nel 2027. [1][2][5]

## Fonti

1. Government to invest KRW 425.6 billion in AI semiconductors next year. Yonhap News Agency. pubblicato 2026-12-16. https://www.yna.co.kr/view/AKR20261216042400017 (verificato 2026-12-18; tier 2: academic or news)
2. Verifying Rebellions and FuriosaAI performance: Domestic AI chip certification 'K-Perf' launches. Yonhap Infomax. pubblicato 2026-12-16. https://news.einfomax.co.kr/news/articleView.html?idxno=4449881 (verificato 2026-12-18; tier 2: academic or news)
3. TTA launches domestic AI semiconductor performance evaluation certification service. DataNet. pubblicato 2026-12-17. https://www.datanet.co.kr/news/articleView.html?idxno=301405 (verificato 2026-12-18; tier 2: academic or news)
4. TTA begins domestic AI semiconductor performance certification to support public market entry. ETNews. pubblicato 2026-12-17. https://m.etnews.com/20261217000223 (verificato 2026-12-18; tier 2: academic or news)
5. TTA officially initiates domestic AI semiconductor certification 'K-Perf'. DigitalToday. pubblicato 2026-12-17. https://www.digitaltoday.co.kr/news/articleView.html?idxno=723285 (verificato 2026-12-18; tier 2: academic or news)
6. TTA launches domestic AI semiconductor performance certification service. IT Chosun. pubblicato 2026-12-17. https://it.chosun.com/news/articleView.html?idxno=3000000003591 (verificato 2026-12-18; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "K-Perf TTA Verified." Versione 176bce7a, 2026-12-18. https://mimirwiki.com/it/wiki/k-perf-tta-verified
---

Canonical page: [https://mimirwiki.com/it/wiki/k-perf-tta-verified](https://mimirwiki.com/it/wiki/k-perf-tta-verified)
