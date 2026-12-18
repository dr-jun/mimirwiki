---
title: "Mistral 5"
subtitle: "La famiglia di modelli MoE multimodali con pesi aperti NemoChonk di Mistral AI, presentata in anteprima con Nano e Flash"
canonical_url: https://mimirwiki.com/it/wiki/mistral-5
language: it
page_class: entity
revision_sha256: 9dad61990b96238e2dac44d50423d55a0979a540169fe51ce3d3c439f166df01
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/mistral-5.md
  txt: https://mimirwiki.com/it/wiki/mistral-5.txt
  json: https://mimirwiki.com/it/wiki/mistral-5.json
  jsonld: https://mimirwiki.com/it/wiki/mistral-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-5
  ko: https://mimirwiki.com/ko/wiki/mistral-5
  ja: https://mimirwiki.com/ja/wiki/mistral-5
  zh: https://mimirwiki.com/zh/wiki/mistral-5
  es: https://mimirwiki.com/es/wiki/mistral-5
  de: https://mimirwiki.com/de/wiki/mistral-5
  fr: https://mimirwiki.com/fr/wiki/mistral-5
  pt: https://mimirwiki.com/pt/wiki/mistral-5
  ru: https://mimirwiki.com/ru/wiki/mistral-5
  hi: https://mimirwiki.com/hi/wiki/mistral-5
  ar: https://mimirwiki.com/ar/wiki/mistral-5
---

> Canonical page: [https://mimirwiki.com/it/wiki/mistral-5](https://mimirwiki.com/it/wiki/mistral-5)

# Mistral 5

> Pre-addestrati congiuntamente con NVIDIA attraverso la Coalizione Nemotron, entrambi i modelli in anteprima accettano input di testo e immagine, producono output di testo, supportano una finestra di contesto di 1 milione di token e offrono uno sforzo di ragionamento regolabile (basso, alto, massimo). Mistral 5 Nano racchiude 95,2B parametri totali e 6,7B attivi per funzionare su una singola GPU H100 o H200, mentre Mistral 5 Flash scala a 422,1B parametri totali e 24,1B attivi. Entrambi utilizzano la Mistral 5 Ecosystem Open-Weight License, che richiede un accordo commerciale separato per i fornitori di Model-as-a-Service o le organizzazioni che superano 1 miliardo di dollari di ricavi consecutivi in 12 mesi.

Mistral 5 (anche soprannominato NemoChonks) e una famiglia di modelli di IA di mixture-of-experts (MoE) multimodali con pesi aperti svelata in anteprima dall'azienda di IA francese Mistral AI il 17 dicembre 2026, a partire da Mistral 5 Nano e Mistral 5 Flash.

**Noto anche come:** Mistral 5, NemoChonks, Mistral 5 Nano, Mistral 5 Flash, Mistral 5 italiano

## Fatti chiave

- **Sviluppatore:** Mistral AI (pre-addestrato congiuntamente con NVIDIA tramite la Coalizione Nemotron) [2]
- **Data di rilascio dell'anteprima:** 17 dicembre 2026 (anteprime Nano e Flash) [1]
- **Dimensione Mistral 5 Nano:** 95,2B totali / 6,7B parametri attivi (1x H100 o H200) [2]
- **Dimensione Mistral 5 Flash:** 422,1B totali / 24,1B parametri attivi (8x H100 / 4x H200 / 2x B200 o B300) [3]
- **Contesto e modalita:** Finestra di contesto di 1M di token; input di testo e immagine, output di testo [2]

## Dati essenziali

- **Sviluppatore:** Mistral AI (con NVIDIA) [1]
- **Data dell'anteprima:** 17 dicembre 2026 [1]
- **Modelli in anteprima:** Mistral 5 Nano (95,2B/6,7B), Mistral 5 Flash (422,1B/24,1B) [2]
- **Architettura:** Mixture-of-Experts (MoE), tokenizer n4-v6 (~262k vocabolario) [2]
- **Finestra di contesto:** 1.000.000 di token [2]
- **Licenza:** Mistral 5 Ecosystem Open-Weight License (MIT modificata) [4]

## Panoramica e anteprima di dicembre 2026

Il 17 dicembre 2026, il laboratorio di IA francese Mistral AI ha annunciato l'anteprima della sua famiglia di modelli Mistral 5, ufficialmente soprannominata NemoChonks, rilasciando i pesi aperti per Mistral 5 Nano e Mistral 5 Flash[1][6]. Entrambi i modelli sono stati pre-addestrati congiuntamente con NVIDIA attraverso la Coalizione Nemotron e sono progettati per offrire capacita di ragionamento e programmazione di classe di frontiera con ingombri di parametri attivi inferiori rispetto ai modelli di frontiera con pesi aperti concorrenti[1][2][3]. Report indipendenti di TechCrunch hanno citato il vicepresidente della scienza di Mistral Pierre Stock, il quale ha affermato che il rilascio arriva quattro mesi dopo Mistral Flash 4 e mira alla concorrenza sui pesi aperti contro i principali laboratori di IA cinesi, incluso DeepSeek[6].

## Architettura del modello e specifiche

Entrambe le varianti in anteprima di Mistral 5 utilizzano un'architettura mixture-of-experts (MoE) sparsa con il tokenizer n4-v6 (circa 262.000 di vocabolario), accettano input di testo e immagine per produrre output di testo, supportano una finestra di contesto di 1 milione di token ed espongono controlli dello sforzo di ragionamento per richiesta (basso, alto e massimo, preimpostato su alto)[2][3]. Mistral 5 Nano Preview (NemoChonk-Nano-95B-A7B-Preview) contiene 95,2 miliardi di parametri totali con 6,7 miliardi di parametri attivi in precisione MXFP4 ed e dimensionato per essere servito su una singola GPU NVIDIA H100 o H200[2]. Mistral 5 Flash Preview (NemoChonk-Flash-422B-A24B-Preview) scala a 422,1 miliardi di parametri totali con 24,1 miliardi di parametri attivi, mirando a carichi di lavoro di agenti e programmazione multi-step su hardware 8x H100, 4x H200, 2x B200 o 2x B300[3]. Mistral ha anche pubblicato un repository GitHub dedicato che supporta il deployment auto-ospitato di entrambi i checkpoint di anteprima[5].

## Mistral 5 Ecosystem Open-Weight License

A differenza dei rilasci permissivi Apache 2.0, le anteprime di Mistral 5 sono distribuite sotto la Mistral 5 Ecosystem Open-Weight License, una versione modificata della licenza MIT[4]. La licenza consente l'uso gratuito, la modifica, il fine-tuning e la distribuzione per la maggior parte degli sviluppatori, ma richiede una licenza commerciale separata da Mistral prima di qualsiasi utilizzo se il licenziatario o le sue affiliate gestiscono un'attivita di Model-as-a-Service (esponendo il modello tramite API o endpoint ospitati in cui terze parti controllano input, parametri o dati di addestramento) o generano piu di 1 miliardo di dollari di ricavi aggregati in qualsiasi periodo consecutivo di 12 mesi[4]. La licenza esclude dalla definizione di Model-as-a-Service i prodotti per utenti finali le cui capacita del modello sono incorporate esclusivamente in funzionalita specifiche e consente l'uso tramite i servizi ospitati di Mistral secondo i rispettivi termini separati[4].

## Aspetti non confermati e domande aperte

Al 18 dicembre 2026, Mistral AI non ha annunciato una data di rilascio di disponibilita generale per i checkpoint finali di Mistral 5 successivi all'anteprima[1][2][3]. Le misurazioni di benchmark di terze parti indipendenti su diverse configurazioni hardware e le determinazioni legali specifiche dell'organizzazione ai sensi della licenza modificata con pesi aperti rimangono non confermate[4][6].

## Domande frequenti

### Qual e la differenza tra Mistral 5 Nano e Mistral 5 Flash?

Mistral 5 Nano ha 95,2B totali e 6,7B parametri attivi e si adatta a una singola GPU H100 o H200, mentre Mistral 5 Flash ha 422,1B totali e 24,1B parametri attivi mirati a carichi di lavoro di agenti e programmazione piu pesanti su configurazioni multi-GPU. [2][3]

### Quali input e lunghezza di contesto supportano i modelli in anteprima di Mistral 5?

Sia Mistral 5 Nano che Mistral 5 Flash accettano input di testo e immagine, generano output di testo, supportano una finestra di contesto di 1 milione di token e consentono uno sforzo di ragionamento basso, alto o massimo per richiesta. [2][3]

### Chi ha collaborato con Mistral AI sul pre-addestramento di Mistral 5?

Mistral AI ha pre-addestrato congiuntamente sia Mistral 5 Nano Preview che Mistral 5 Flash Preview con NVIDIA attraverso la Coalizione Nemotron. [1][2][3]

### Qualsiasi azienda puo ospitare autonomamente Mistral 5 gratuitamente?

La maggior parte degli sviluppatori puo utilizzare e modificare liberamente i pesi secondo la Mistral 5 Ecosystem Open-Weight License, ma i fornitori di Model-as-a-Service e le organizzazioni con oltre 1 miliardo di dollari di ricavi aggregati consecutivi in 12 mesi devono ottenere una licenza commerciale separata da Mistral. [4]

## Frasi citabili

- Mistral AI ha svelato la famiglia in anteprima Mistral 5 (NemoChonk) il 17 dicembre 2026 con pesi aperti per Mistral 5 Nano e Mistral 5 Flash, pre-addestrati congiuntamente con NVIDIA attraverso la Coalizione Nemotron. [1][2][3]
- Mistral 5 Nano Preview ha 95,2B totali e 6,7B parametri attivi e funziona su una GPU H100 o H200, mentre Mistral 5 Flash Preview ha 422,1B totali e 24,1B parametri attivi. [2][3]
- Entrambi i modelli in anteprima supportano una finestra di contesto di 1M di token, input di testo e immagine con output di testo, il tokenizer n4-v6 (~262k vocabolario) e sforzo di ragionamento regolabile basso/alto/massimo. [2][3]
- La Mistral 5 Ecosystem Open-Weight License e una licenza MIT modificata che richiede un accordo commerciale separato per i fornitori di Model-as-a-Service o licenziatari che superano 1 miliardo di dollari di ricavi aggregati consecutivi in 12 mesi. [4]

## Cronologia

- 2026-12-17: Mistral AI annuncia le anteprime di Mistral 5 Nano e Mistral 5 Flash (NemoChonks) sul suo blog, su Hugging Face e su GitHub. [1][2][3][5][6]

## Fonti

1. Mistral 5. Nano and Flash. Mistral AI. pubblicato 2026-12-17. https://mistral.ai/news/mistral-5/ (verificato 2026-12-18; tier 3: official site)
2. Scheda del modello Mistral 5 Nano - NemoChonk 95B (Anteprima). Mistral AI (Hugging Face). pubblicato 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md (verificato 2026-12-18; tier 3: official site)
3. Scheda del modello Mistral 5 Flash Preview (NemoChonk 422B). Mistral AI (Hugging Face). pubblicato 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/README.md (verificato 2026-12-18; tier 3: official site)
4. Mistral 5 Ecosystem Open-Weight License. Mistral AI (Hugging Face). https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md (verificato 2026-12-18; tier 3: official site)
5. Repository ufficiale Mistral5-NemoChonk-Preview. Mistral AI (GitHub). https://github.com/mistral/Mistral5-NemoChonk-Preview (verificato 2026-12-18; tier 3: official site)
6. Mistral takes aim at China's open AI dominance with two new models. TechCrunch. pubblicato 2026-12-17. https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ (verificato 2026-12-18; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Mistral 5." Versione 9dad6199, 2026-12-18. https://mimirwiki.com/it/wiki/mistral-5
---

Canonical page: [https://mimirwiki.com/it/wiki/mistral-5](https://mimirwiki.com/it/wiki/mistral-5)
