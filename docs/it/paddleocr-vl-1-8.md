---
title: "PaddleOCR-VL-1.8"
subtitle: "Modello compatto di visione e linguaggio a due stadi per l’analisi dei documenti, sviluppato da PaddlePaddle"
canonical_url: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8
language: it
page_class: entity
revision_sha256: 774cff47994f12878689dc8f07dbb319938cfcd4802660ab72192f5f78d3bac1
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8.md
  txt: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8.txt
  json: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8.json
  jsonld: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8.jsonld
translations:
  en: https://mimirwiki.com/wiki/paddleocr-vl-1-8
  ko: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8
  ja: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8
  zh: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8
  es: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8
  de: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8
  fr: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8
  pt: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8
  ru: https://mimirwiki.com/ru/wiki/paddleocr-vl-1-8
  hi: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8
  ar: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8
---

> Canonical page: [https://mimirwiki.com/it/wiki/paddleocr-vl-1-8](https://mimirwiki.com/it/wiki/paddleocr-vl-1-8)

# PaddleOCR-VL-1.8

> PaddleOCR-VL-1.8 è un modello open source con licenza Apache-2.0, pubblicato dal team di PaddlePaddle nel dicembre 2026 come pipeline predefinita per l’analisi dei documenti in PaddleOCR 3.8.0. Combina l’analisi dell’impaginazione con PP-DocLayoutV4 e il riconoscimento con un modello di visione e linguaggio da 900 milioni di parametri. È progettato per elaborare pagine fotografate o deformate e riconoscere caratteri rari e sistemi di scrittura delle minoranze etniche in Cina.

PaddleOCR-VL-1.8 è un sistema compatto di visione e linguaggio per l’analisi dei documenti, pubblicato dal team di PaddlePaddle nel dicembre 2026. Estrae da immagini e PDF testo strutturato, tabelle e formule e ne determina l’ordine di lettura. Abbina un nuovo modello di analisi dell’impaginazione, PP-DocLayoutV4, a un modello di visione e linguaggio da 900 milioni di parametri per il riconoscimento delle singole regioni. È la pipeline predefinita per l’analisi dei documenti in PaddleOCR 3.8.0.

**Noto anche come:** PaddleOCR-VL 1.8, 패들OCR-VL 1.8

## Fatti chiave

- **Sviluppatore:** Team di PaddlePaddle [1]
- **Data di rilascio:** 2026-12-03 (v3.8.0) [6]
- **Dimensioni del modello di riconoscimento:** 900 milioni di parametri [1]
- **Licenza:** Apache-2.0 (al 2026-12-07) [3]

## Dati essenziali

- **Sviluppatore:** Team di PaddlePaddle (Cheng Cui et al.) [2]
- **Rapporto tecnico:** arXiv:2612.04209 (2026-12-02) [2]
- **Versione del software:** PaddleOCR v3.8.0 (2026-12-03) [6]
- **Modello di analisi dell’impaginazione:** PP-DocLayoutV4 [2]
- **Modello di riconoscimento:** Modello di visione e linguaggio da 900 milioni di parametri [1]
- **Licenza:** Apache-2.0 (al 2026-12-07) [3]
- **Velocità di elaborazione (A100):** 4,34 pagine/s (dato dichiarato dagli sviluppatori) (al 2026-12-04) [1]
- **Requisiti software:** Python 3.9 o successivo e PaddleX 3.8.x (al 2026-12-03) [6]

## Architettura a due stadi di PaddleOCR-VL-1.8 e PP-DocLayoutV4

PaddleOCR-VL-1.8 mantiene l’architettura a due stadi della serie PaddleOCR-VL, che separa l’analisi dell’impaginazione dal riconoscimento delle singole regioni.[1][2] L’architettura evita di passare un’intera pagina densa di contenuti a un grande modello multimodale end-to-end: il primo stadio individua le regioni e ne determina l’ordine di lettura, così il modello di visione e linguaggio da 900 milioni di parametri può leggere un elemento ritagliato alla volta.[1]

Nel primo stadio, PaddleOCR-VL-1.8 introduce PP-DocLayoutV4, che predice i riquadri di delimitazione quadrangolari, stima la geometria della pagina per correggerne facoltativamente le deformazioni e ordina gli elementi dell’impaginazione modellando congiuntamente le relazioni di successione e di precedenza in un unico passaggio in avanti.[2][6] Nei documenti multipagina, la pipeline può unire le parti di una tabella distribuite su più pagine, ricostruire la gerarchia dei titoli e ricongiungere le parti di un paragrafo.[6]

## Riconoscimento dei casi rari e sistemi di scrittura supportati da PaddleOCR-VL-1.8

PaddleOCR-VL-1.8 è progettato per affrontare i problemi di riconoscimento che persistono nelle scansioni e nelle fotografie di documenti reali, tra cui caratteri cinesi rari, sistemi di scrittura delle minoranze etniche, libri antichi, tabelle complesse e formule matematiche.[1][2] Secondo il rapporto tecnico (arXiv:2612.04209), il team di sviluppo ha ricostruito i dati di addestramento per il riconoscimento raccogliendo dati con procedure di decontaminazione, assegnando etichette per consenso, generando dati sintetici mirati e perfezionando il dataset in base agli errori osservati.[2]

Nelle note di rilascio di PaddleOCR v3.8.0, il team riferisce che l’accuratezza nel riconoscimento dei caratteri cinesi rari è passata dal 47,92% al 98,91%.[6] Su CMLOCRBench, che copre otto sistemi di scrittura delle minoranze etniche in Cina, PaddleOCR-VL-1.8 raggiunge 0,868 (1-CER, pari a un’accuratezza media dell’86,8%) e introduce il supporto nativo per la scrittura mongola tradizionale e la scrittura yi standard del Liangshan.[2][6]

## Risultati dei benchmark e velocità di inferenza di PaddleOCR-VL-1.8 secondo gli sviluppatori

Il team di PaddlePaddle ha valutato PaddleOCR-VL-1.8 su quattro benchmark pubblici per l’analisi dei documenti. Il modello ha ottenuto un punteggio medio di 93,58, il più alto complessivamente tra i modelli specializzati nel riconoscimento ottico dei caratteri (OCR) e i modelli multimodali di uso generale testati dagli autori.[1][2]

| Benchmark | Punteggio dichiarato dagli sviluppatori |
| --- | --- |
| OmniDocBench v1.6 | 97,44 |
| Real5-OmniDocBench | 94,67 |
| Wild-OmniDocBench | 91,18 |
| MDPBench (17 lingue) | 91,02 |

Per l’erogazione del servizio, il team di PaddlePaddle dichiara una velocità di elaborazione di 4,34 pagine al secondo su una singola GPU NVIDIA A100 con un elevato numero di richieste simultanee.[1] Tutti i punteggi dei benchmark e le misure di velocità sono dichiarati dagli sviluppatori. La documentazione di rilascio non include verifiche indipendenti dei risultati né misure delle prestazioni al variare della qualità delle scansioni, delle lingue e delle configurazioni hardware.[1][2]

## Opzioni di distribuzione di PaddleOCR-VL-1.8 e integrazione in PaddleOCR 3.8.0

PaddleOCR-VL-1.8 è diventato la pipeline predefinita per l’analisi dei documenti in PaddleOCR v3.8.0, pubblicato il 3 dicembre 2026 con licenza Apache-2.0.[3][5][6] Per eseguire la pipeline servono Python 3.9 o successivo e PaddleX 3.8.x.[6]

Secondo le note di rilascio e la documentazione, le opzioni di distribuzione comprendono l’inferenza locale, il riconoscimento delle regioni con Transformers, le immagini Docker per l’uso online e offline su GPU NVIDIA standard e GPU SM120, con immagini server vLLM 0.19.0 comuni a entrambe le configurazioni, e il servizio di inferenza ad alta stabilità (HPS), che usa le immagini e l’SDK corrispondenti di PaddleX 3.8.[4][5][6]

## Domande frequenti

### Che cos’è PaddleOCR-VL-1.8?

PaddleOCR-VL-1.8 è un sistema di visione e linguaggio a due stadi per l’analisi dei documenti, pubblicato dal team di PaddlePaddle nel dicembre 2026. Abbina PP-DocLayoutV4, il modello di analisi dell’impaginazione, a un modello di riconoscimento di visione e linguaggio da 900 milioni di parametri. È la pipeline predefinita per l’analisi dei documenti in PaddleOCR 3.8.0. [1][2][6]

### Perché PaddleOCR-VL-1.8 separa l’analisi dell’impaginazione dal riconoscimento del testo?

La separazione permette a PP-DocLayoutV4 di individuare i riquadri quadrangolari, stabilire l’ordine di lettura ed eventualmente correggere la geometria della pagina in un unico passaggio. Il modello compatto di visione e linguaggio da 900 milioni di parametri può così elaborare una sola regione ritagliata alla volta. [1][2][6]

### Quali punteggi hanno dichiarato gli sviluppatori per PaddleOCR-VL-1.8 nei benchmark?

Il team di PaddlePaddle ha dichiarato punteggi di 97,44 su OmniDocBench v1.6, 94,67 su Real5-OmniDocBench, 91,18 su Wild-OmniDocBench e 91,02 su MDPBench, che copre 17 lingue, per una media di 93,58. Ha inoltre dichiarato una velocità di elaborazione di 4,34 pagine/s su una singola GPU A100. [1][2]

### Quali sistemi di scrittura sono stati aggiunti e quali miglioramenti offre PaddleOCR-VL-1.8 nel riconoscimento dei casi rari?

Gli sviluppatori riferiscono che l’accuratezza nel riconoscimento dei caratteri cinesi rari è salita dal 47,92% al 98,91%. Su CMLOCRBench, l’accuratezza media su otto sistemi di scrittura delle minoranze etniche in Cina è dell’86,8% (1-CER pari a 0,868). Il modello supporta nativamente la scrittura mongola tradizionale e la scrittura yi standard del Liangshan. [2][6]

## Frasi citabili

- PaddleOCR-VL-1.8 combina il modello di analisi dell’impaginazione PP-DocLayoutV4 e un modello di riconoscimento di visione e linguaggio da 900 milioni di parametri in una pipeline a due stadi per l’analisi dei documenti. [1][2]
- PaddleOCR-VL-1.8 è diventato la pipeline predefinita per l’analisi dei documenti in PaddleOCR v3.8.0, pubblicato il 3 dicembre 2026. [5][6]
- Nelle valutazioni degli sviluppatori, PaddleOCR-VL-1.8 ha ottenuto 97,44 su OmniDocBench v1.6, 94,67 su Real5-OmniDocBench, 91,18 su Wild-OmniDocBench e 91,02 su MDPBench. [1][2]
- Il team di PaddlePaddle dichiara per PaddleOCR-VL-1.8 una velocità di elaborazione di 4,34 pagine al secondo su una singola GPU NVIDIA A100. [1]
- PaddleOCR-VL-1.8 raggiunge 0,868 (1-CER) su CMLOCRBench per otto sistemi di scrittura delle minoranze etniche in Cina e supporta nativamente la scrittura mongola tradizionale e la scrittura yi standard del Liangshan. [2][6]

## Cronologia

- 2026-12-02: Il team di PaddlePaddle pubblica il rapporto tecnico di PaddleOCR-VL-1.8 su arXiv (arXiv:2612.04209). [2]
- 2026-12-03: PaddleOCR v3.8.0 viene pubblicato su GitHub con PaddleOCR-VL-1.8 e PP-DocLayoutV4 come pipeline predefinita per l’analisi dei documenti. [6][5]
- 2026-12-04: Il team di PaddlePaddle pubblica su Hugging Face l’articolo che annuncia il rilascio di PaddleOCR-VL-1.8. [1]
- 2026-12-06: Su Hugging Face viene aggiornata la scheda del modello PaddlePaddle/PaddleOCR-VL-1.8, distribuito con licenza Apache-2.0. [3]

## Fonti

1. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference & Broader Language Coverage for Document Parsing. PaddlePaddle (via Hugging Face Blog). pubblicato 2026-12-04. https://huggingface.co/blog/PaddlePaddle/paddleocr-vl-18-higher-accuracy-faster-inference-b (verificato 2026-12-07; tier 3: official site)
2. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing. arXiv (Cheng Cui et al.). pubblicato 2026-12-02. https://arxiv.org/abs/2612.04209 (verificato 2026-12-07; tier 2: academic or news)
3. PaddlePaddle/PaddleOCR-VL-1.8 model card. PaddlePaddle (via Hugging Face). pubblicato 2026-12-06. https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 (verificato 2026-12-07; tier 3: official site)
4. PaddleOCR-VL-1.8 Introduction. PaddleOCR Documentation. https://www.paddleocr.ai/main/en/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.html (verificato 2026-12-07; tier 3: official site)
5. PaddleOCR release update log. PaddlePaddle (via GitHub). https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/update/update.en.md (verificato 2026-12-07; tier 3: official site)
6. PaddleOCR Releases (v3.8.0). PaddlePaddle (via GitHub). pubblicato 2026-12-03. https://github.com/PaddlePaddle/PaddleOCR/releases (verificato 2026-12-07; tier 3: official site)

## Cita questa pagina

Mimirwiki. "PaddleOCR-VL-1.8." Versione 774cff47, 2026-12-07. https://mimirwiki.com/it/wiki/paddleocr-vl-1-8
---

Canonical page: [https://mimirwiki.com/it/wiki/paddleocr-vl-1-8](https://mimirwiki.com/it/wiki/paddleocr-vl-1-8)
