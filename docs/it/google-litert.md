---
title: "Google LiteRT"
subtitle: "Runtime multipiattaforma di Google per ML e IA generativa on-device, aggiornato con acceleratori desktop il 17 dicembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/google-litert
language: it
page_class: entity
revision_sha256: a8de25942632505adea266cd7c0096e42af8a60e14b9c9a5fb7fd6bb24ede89d
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/google-litert.md
  txt: https://mimirwiki.com/it/wiki/google-litert.txt
  json: https://mimirwiki.com/it/wiki/google-litert.json
  jsonld: https://mimirwiki.com/it/wiki/google-litert.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-litert
  ko: https://mimirwiki.com/ko/wiki/google-litert
  ja: https://mimirwiki.com/ja/wiki/google-litert
  zh: https://mimirwiki.com/zh/wiki/google-litert
  es: https://mimirwiki.com/es/wiki/google-litert
  de: https://mimirwiki.com/de/wiki/google-litert
  fr: https://mimirwiki.com/fr/wiki/google-litert
  pt: https://mimirwiki.com/pt/wiki/google-litert
  ru: https://mimirwiki.com/ru/wiki/google-litert
  hi: https://mimirwiki.com/hi/wiki/google-litert
  ar: https://mimirwiki.com/ar/wiki/google-litert
---

> Canonical page: [https://mimirwiki.com/it/wiki/google-litert](https://mimirwiki.com/it/wiki/google-litert)

# Google LiteRT

> Il 17 dicembre 2026 Google ha introdotto in LiteRT tre acceleratori hardware desktop nativi per eseguire localmente Gemma 4: NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI sulla Apple Neural Engine (macOS) e Intel OpenVINO sulle NPU Intel (Windows). Secondo i benchmark interni di Google, su dispositivi selezionati si registrano prefill e decode più rapidi su contesti lunghi e forti riduzioni del consumo energetico rispetto ai percorsi di riferimento. Test indipendenti su più tipi di hardware non hanno ancora confermato quanto questi miglioramenti siano generalizzabili.

Google LiteRT è un runtime per il machine learning e l'IA generativa on-device, sviluppato da Google AI Edge per un deployment ad alte prestazioni su piattaforme mobili, desktop ed edge.

**Noto anche come:** LiteRT, LiteRT-LM, Google AI Edge LiteRT

## Fatti chiave

- **Sviluppatore:** Google AI Edge [4]
- **Data dell'aggiornamento desktop:** 17 dicembre 2026 [1]
- **Nuovi backend:** NVIDIA TensorRT RTX, Apple Core AI, Intel OpenVINO [1]
- **Modelli dimostrativi principali:** Gemma 4 26B-A4B, Gemma 4 E2B, Gemma 4 12B [1]
- **Repository sorgente:** github.com/google-ai-edge/LiteRT & LiteRT-LM [6]

## Dati essenziali

- **Sviluppatore:** Google AI Edge [4]
- **Categoria:** Runtime di inferenza per ML e IA generativa on-device [6]
- **Componente complementare per LLM:** LiteRT-LM [7]
- **Backend desktop (dic. 2026):** TensorRT RTX 1.7, Core AI, OpenVINO [1]
- **Sistemi operativi target:** Windows, Linux, macOS, dispositivi mobili ed edge [1]
- **Avvertenza sui benchmark:** Esecuzioni interne di Google (dic. 2026); i risultati variano in base al carico di lavoro [1]

## Cosa fanno LiteRT e LiteRT-LM

LiteRT è il runtime on-device di Google per eseguire modelli di machine learning e di IA generativa su piattaforme edge. Offre un'API portabile che evita codice di compilazione specifico per ciascun fornitore.[1][6] Accanto alla documentazione generale del runtime, Google mantiene LiteRT-LM, dedicato all'esecuzione locale di modelli linguistici di grandi dimensioni.[7]

Il 17 dicembre 2026 Google ha annunciato acceleratori hardware desktop nativi, sviluppati in collaborazione con NVIDIA, Apple e Intel, per accelerare l'esecuzione locale dei modelli Gemma 4 a pesi aperti su GPU e NPU.[1]

## Tre backend desktop introdotti il 17 dicembre 2026

| Backend | Sistema operativo / target hardware | Modello Gemma 4 testato | Dichiarazione del benchmark interno di Google |
| --- | --- | --- | --- |
| NVIDIA TensorRT RTX 1.7 | Windows e Linux (GPU RTX, ad es. RTX 5080 / RTX Spark) | Gemma 4 26B-A4B (MoE) | Prefill a 64k di 7.157 tok/s (1,6x rispetto a llama.cpp; TTFT da 15,1 s a 9,0 s), decode di 159,8 tok/s (1,4x / +48%) [1] |
| Apple Core AI (ANE) | macOS (Neural Engine del MacBook Pro M4 Pro) | Gemma 4 E2B | Riassunto 1,5x più veloce con consumo energetico 13,2x inferiore (circa il 92% in meno) rispetto al backend GPU predefinito di LiteRT [1][2] |
| Intel OpenVINO toolkit | Windows (NPU Core Ultra Series 3, ad es. 386H) | Gemma 4 12B | Decode circa 1,3x più veloce con circa la metà dell'energia per token di decode della SoC rispetto alla GPU integrata (WebGPU) [1] |

Ciascun backend è destinato a una diversa classe di dispositivi e a una diversa variante del modello, compilando o specializzando i modelli al primo caricamento e memorizzandoli nella cache locale.[1]

## Note su memoria per contesti lunghi e portabilità

Per Gemma 4 26B-A4B su una NVIDIA GeForce RTX 5080 con 16 GB di VRAM, Google ha osservato che i pesi degli esperti occupano circa 11,6 GB. LiteRT mantiene quindi le cache KV nella VRAM e trasferisce in streaming i pesi in eccesso tramite la memoria mappata sull'host CUDA, per supportare fino a 256k di contesto (128k e 256k richiedono almeno 20 GiB di memoria host libera).[1] Su un Microsoft Surface Laptop Ultra con NVIDIA RTX Spark, con contesto da 32k, Google ha riportato un prefill di 3.687 tok/s (con il tempo al primo token ridotto del 42%, da 14,8 s a 8,6 s) e un decode di 72,7 tok/s.[1]

Google ha inoltre indicato che TensorRT RTX è disponibile come backend opzionale all'interno del suo toolkit per agenti di programmazione Antigravity SDK, insieme a guide di integrazione standalone per Windows e Linux.[1]

## Ambito dei benchmark e fattori non verificati

Tutte le cifre di accelerazione ed efficienza energetica riportate il 17 dicembre 2026 provengono dai benchmark interni di Google, eseguiti con configurazioni specifiche di hardware, piano di alimentazione di Windows 11, quantizzazione e cache calda (ad esempio, LiteRT-LM TensorRT RTX 1.7 con INT4 QAT a blocchi rispetto a llama.cpp v1.1.1 Unsloth QAT UD-Q4_K_XL senza il drafter MTP).[1] Resta non confermato se risultati simili valgano per altre GPU, driver, sistemi operativi, carichi di lavoro ed esecuzioni con cache fredda, in attesa di benchmark indipendenti più ampi.

## Domande frequenti

### Quali acceleratori desktop ha aggiunto Google a LiteRT nel dicembre 2026?

Google ha aggiunto NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI rivolto alla Apple Neural Engine (macOS) e Intel OpenVINO rivolto alle NPU Intel Core Ultra Series 3 (Windows). [1]

### Tutti e tre i backend puntano allo stesso modello Gemma 4?

No. Google ha mostrato Gemma 4 26B-A4B su NVIDIA TensorRT RTX, Gemma 4 E2B su Apple Core AI e Neural Engine, e Gemma 4 12B su Intel OpenVINO e NPU. [1]

### La accelerazione di 1,6x e la riduzione energetica di 13,2x sono verificate in modo indipendente?

No. Queste cifre provengono dai benchmark interni di Google del dicembre 2026, eseguiti con modelli, formati di quantizzazione, impostazioni di alimentazione e hardware specifici. I risultati variano in base al carico di lavoro e al dispositivo. [1]

### Quanta memoria di sistema serve per un contesto da 256k su RTX 5080?

La nota a piè di pagina del benchmark di Google indica che eseguire contesti da 128k e 256k sulla RTX 5080 con 16 GB di VRAM richiede almeno 20 GiB di memoria host libera. [1]

## Frasi citabili

- Google LiteRT è un runtime per ML e IA generativa on-device, abbinato a LiteRT-LM per il deployment locale di LLM. [6][7]
- Il 17 dicembre 2026 Google ha annunciato per LiteRT i backend acceleratori desktop NVIDIA TensorRT RTX, Apple Core AI e Intel OpenVINO. [1]
- Nel benchmark interno di Google su RTX 5080 con contesto da 64k per Gemma 4 26B-A4B, TensorRT RTX 1.7 ha raggiunto 7.157 tok/s di prefill (TTFT 9,0 s contro 15,1 s su llama.cpp) e 159,8 tok/s di decode (+48%). [1]
- Su MacBook Pro con M4 Pro, Google ha riportato che Gemma 4 E2B sulla Apple Neural Engine tramite Core AI è 1,5x più veloce e consuma 13,2x meno energia rispetto al backend GPU predefinito di LiteRT. [1][2]
- Sulla NPU Intel Core Ultra 9 386H tramite OpenVINO, Google ha riportato che Gemma 4 12B raggiunge un decode circa 1,3x più veloce con circa la metà dell'energia per token della SoC rispetto alla GPU integrata (WebGPU). [1]
- Google ha indicato che tutte le cifre desktop di dicembre 2026 riflettono benchmark interni in condizioni specifiche di quantizzazione e cache calda. [1]

## Cronologia

- 2026-12-17: Il blog per sviluppatori di Google ha annunciato gli acceleratori TensorRT RTX, Apple Core AI e Intel OpenVINO per LiteRT, che eseguono Gemma 4 su desktop. [1]
- 2026-12-18: La stampa di settore ha evidenziato le cifre riportate sulla latenza della RTX 5080 e sulla riduzione del consumo energetico della Neural Engine dell'M4 Pro. [2]

## Fonti

1. Run Gemma 4 faster on desktop with new LiteRT accelerators. Google Developers Blog. pubblicato 2026-12-17. https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (verificato 2026-12-19; tier 3: official site)
2. Google says Gemma 4 skips the MacBook Pro GPU and summarizes with 92% less energy. MACCUS. pubblicato 2026-12-18. https://maccus.fr/en/gemma-4-litert-accelerators/ (verificato 2026-12-19; tier 2: academic or news)
3. Getting started with LiteRT | Google AI Edge. Google for Developers. https://developers.google.com/edge/litert/overview (verificato 2026-12-19; tier 3: official site)
4. LiteRT: High-Performance On-Device Machine Learning Framework. Google for Developers. https://developers.google.com/edge/litert (verificato 2026-12-19; tier 3: official site)
5. LLM inference on the Raspberry Pi 5 (LiteRT-LM slides). Igalia. https://www.igalia.com/downloads/slides/JoseMariaCasanovaCrespo-LLMinferenceontheRaspberryPi5.pdf (verificato 2026-12-19; tier 2: academic or news)
6. google-ai-edge/LiteRT README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT/main/README.md (verificato 2026-12-19; tier 3: official site)
7. google-ai-edge/LiteRT-LM README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT-LM/main/README.md (verificato 2026-12-19; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Google LiteRT." Versione a8de2594, 2026-12-19. https://mimirwiki.com/it/wiki/google-litert
---

Canonical page: [https://mimirwiki.com/it/wiki/google-litert](https://mimirwiki.com/it/wiki/google-litert)
