---
title: "Consumo di energia e acqua nell'inferenza IA"
subtitle: "Elettricità e acqua consumate nell'esecuzione di un modello di IA addestrato sui prompt degli utenti"
canonical_url: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use
language: it
page_class: concept
revision_sha256: 7adff3f9798d49034e091aeda2209c8bb9c6e405a5a8f5b1a90a0f315093a484
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use.md
  txt: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use.txt
  json: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use.json
  jsonld: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use
  ko: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use
  ja: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use
  zh: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use
  es: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use
  de: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use
  fr: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use
  pt: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use
  ru: https://mimirwiki.com/ru/wiki/ai-inference-energy-and-water-use
  hi: https://mimirwiki.com/hi/wiki/ai-inference-energy-and-water-use
  ar: https://mimirwiki.com/ar/wiki/ai-inference-energy-and-water-use
---

> Canonical page: [https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use)

# Consumo di energia e acqua nell'inferenza IA

> Il consumo di energia e acqua nell'inferenza IA misura l'elettricità e l'acqua necessarie per eseguire un modello di IA addestrato sulle richieste degli utenti. In un rapporto tecnico datato 2026-12-09 che ha analizzato un campione dello 0,1% delle richieste ChatGPT e Codex di luglio 2026 con dati di impianto di tre fornitori cloud, OpenAI ha stimato l'elettricità per richiesta a una mediana di 0,33 Wh (media 2,9 Wh), l'acqua diretta negli impianti a una mediana di 0,002 mL (media 0,97 mL) e l'acqua indiretta legata alla generazione elettrica a una mediana di 0,91 mL (media 11 mL). Poiché l'utilizzo è fortemente sbilanciato verso attività onerose, mediana e media rispondono a domande diverse e i confronti tra aziende richiedono confini di misurazione coerenti.

Il consumo di energia e acqua nell'inferenza IA indica l'elettricità e l'acqua consumate quando un modello di IA addestrato elabora un input dell'utente e calcola un output. La domanda di calcolo varia notevolmente in base all'attività, quindi una breve richiesta e una lunga sessione di programmazione consumano risorse diverse pur contando ciascuna come una singola richiesta.

**Noto anche come:** Consumo energetico dell'inferenza IA, Impronta idrica dell'inferenza IA

## Fatti chiave

- **Elettricità per richiesta:** 0,33 Wh mediana / 2,9 Wh media (stima OpenAI lug. 2026) (al 2026-12-09) [2]
- **Acqua diretta per richiesta:** 0,002 mL mediana / 0,97 mL media (impianto) (al 2026-12-09) [2]
- **Acqua indiretta per richiesta:** 0,91 mL mediana / 11 mL media (stima elettrica USA) (al 2026-12-09) [2]
- **Base campionaria:** 0,1% delle richieste ChatGPT e Codex di luglio 2026 (al 2026-12-09) [2]

## Dati essenziali

- **Categoria:** Metrica di infrastruttura e sostenibilità IA [1]
- **Ambito:** Inferenza operativa del modello (runtime) [2]
- **Data del rapporto OpenAI:** 2026-12-09 [2]
- **Elettricità (mediana / media):** 0,33 Wh / 2,9 Wh per richiesta (al 2026-12-09) [2]
- **Acqua diretta (mediana / media):** 0,002 mL / 0,97 mL per richiesta (al 2026-12-09) [2]
- **Acqua indiretta (mediana / media):** 0,91 mL / 11 mL per richiesta (al 2026-12-09) [2]
- **Copertura dati degli impianti:** 3 fornitori cloud (>25% dell'inferenza OpenAI) (al 2026-12-09) [2]

## Definizione di consumo di energia e acqua nell'inferenza IA

Il consumo di energia e acqua nell'inferenza IA descrive l'elettricità e l'acqua richieste nella fase di inferenza, quando un modello di IA già addestrato riceve un prompt dell'utente e calcola una risposta.[1][2] Anche se due interazioni contano ciascuna come una singola richiesta, una breve ricerca testuale e un lungo flusso di programmazione richiedono quantità di calcolo molto diverse.[1][3]

Il consumo d'acqua nei data center è generalmente distinto tra acqua diretta utilizzata in loco per il raffreddamento degli impianti e acqua indiretta associata alla generazione dell'elettricità che alimenta i server.[1][6] Secondo le linee guida del Dipartimento dell'Energia degli Stati Uniti sui data center federali, la scelta dell'architettura di raffreddamento modifica in modo significativo la quantità di acqua diretta consumata da un impianto.[6]

## Stime per richiesta di OpenAI per luglio 2026

In un rapporto tecnico e in un articolo esplicativo datati 2026-12-09, OpenAI ha pubblicato stime per richiesta del consumo di energia e acqua per l'uso di ChatGPT e Codex nel luglio 2026.[1][2] Secondo la Tabella 1 a pagina 11 del rapporto, il consumo elettrico è stato stimato a una mediana di 0,33 Wh e una media di 2,9 Wh per richiesta, mentre il consumo diretto di acqua negli impianti è stato stimato a una mediana di 0,002 mL e una media di 0,97 mL per richiesta.[2]

Il consumo indiretto di acqua derivante dalla generazione elettrica è stato stimato separatamente usando dati del settore elettrico statunitense, ottenendo una mediana di 0,91 mL e una media di 11 mL per richiesta.[2] Poiché la distribuzione del calcolo tra le richieste è fortemente asimmetrica per effetto dei carichi intensivi, la mediana rispecchia un tipico prompt leggero mentre la media coglie la spinta verso l'alto delle richieste onerose; le due statistiche rispondono quindi a domande diverse.[1][3]

## Metodologia di misurazione e confini di confronto

I ricercatori di OpenAI hanno analizzato un campione dello 0,1% delle richieste ChatGPT e Codex di luglio 2026, combinando tali dati di telemetria con i dati di impianto di tre fornitori cloud che rappresentano oltre un quarto della capacità di inferenza di OpenAI.[2] I valori si concentrano sull'inferenza operativa e non includono il traffico API né gli impatti dell'intero ciclo di vita come la produzione di hardware e la costruzione dei data center, mentre le stime sul pre-addestramento sono trattate separatamente nel rapporto.[2]

Le analisi metodologiche esterne di Watershed e precedenti ricerche sulla misurazione dell'inferenza pubblicate da ricercatori di Google (arXiv:2508.15734, agosto 2025) evidenziano che le statistiche di fornitori diversi non possono essere confrontate direttamente senza allineare i confini di sistema.[4][5] Le principali differenze riguardano i tipi di richieste campionate, l'allocazione della capacità server inattiva, i sistemi di raffreddamento adottati e l'inclusione o meno dell'acqua indiretta legata alla produzione elettrica.[4][5][6]

## Ambito non verificato e questioni aperte

Al 2026-12-11, diverse questioni aggregate e di verifica restano al di fuori della divulgazione pubblica. Il rapporto di OpenAI non rivela il consumo totale aziendale di elettricità o acqua, un aspetto rilevato anche dall'inchiesta indipendente di WIRED.[2][3]

Inoltre, resta non verificato quanto il campione di luglio 2026 di ChatGPT e Codex sia rappresentativo di altri periodi o di altri prodotti IA, nonché se ricercatori indipendenti possano riprodurre i risultati a partire dai dati operativi grezzi.[2][4]

## Domande frequenti

### Perché mediana e media sono così diverse per il consumo di energia e acqua nell'inferenza IA?

I carichi di lavoro per richiesta sono fortemente asimmetrici: la maggior parte dei prompt è breve e leggera, mentre attività complesse di programmazione o ragionamento richiedono molta più capacità di calcolo. La mediana rappresenta una richiesta tipica, mentre la media è spostata verso l'alto dalle richieste ad alta intensità di calcolo. [1][2][3]

### Qual è la differenza tra uso diretto e indiretto di acqua nell'inferenza IA?

L'acqua diretta viene consumata in loco nel data center, principalmente per i sistemi di raffreddamento. L'acqua indiretta viene consumata fuori sito durante la generazione dell'elettricità che alimenta il data center. [1][2][6]

### Che cosa esclude il rapporto sull'inferenza di OpenAI del dicembre 2026?

Le stime per richiesta riguardano l'inferenza operativa per un campione dello 0,1% delle richieste ChatGPT e Codex di luglio 2026. Escludono il traffico API, la produzione di hardware e la costruzione degli impianti, mentre il pre-addestramento è gestito separatamente. [2]

### I valori per richiesta di diverse aziende di IA possono essere confrontati direttamente?

Non senza verificare i confini di misurazione. I confronti dipendono dai tipi di richieste, dall'inclusione della capacità inattiva, dalla tecnologia locale di raffreddamento e dal conteggio dell'acqua indiretta derivante dalla generazione elettrica. [4][5][6]

## Frasi citabili

- Il rapporto OpenAI del 2026-12-09 (p. 11, Tabella 1) ha stimato l'elettricità per richiesta di ChatGPT e Codex a luglio 2026 a una mediana di 0,33 Wh e una media di 2,9 Wh. [1][2]
- Lo stesso rapporto ha stimato l'uso diretto di acqua negli impianti a una mediana di 0,002 mL e una media di 0,97 mL per richiesta, e l'acqua indiretta da generazione elettrica (con dati USA) a una mediana di 0,91 mL e una media di 11 mL. [1][2]
- OpenAI ha basato la propria analisi su un campione dello 0,1% delle richieste di luglio 2026 combinato con dati di impianto di tre fornitori cloud che rappresentano oltre un quarto della sua capacità di inferenza. [2]
- Le stime per richiesta di OpenAI coprono solo l'inferenza operativa ed escludono traffico API, produzione di hardware e costruzione di impianti, mentre il pre-addestramento è trattato separatamente. [2]
- I confronti tra aziende delle metriche di energia e acqua dell'inferenza IA richiedono l'allineamento di confini quali mix di richieste, capacità inattiva, sistemi di raffreddamento e acqua indiretta da generazione elettrica. [4][5][6]

## Cronologia

- 2025-08-21: Ricercatori di Google pubblicano arXiv:2508.15734 illustrando una metodologia di misurazione e un perimetro per il consumo di energia e acqua nell'inferenza IA in produzione. [5]
- 2026-12-09: OpenAI pubblica l'articolo esplicativo e il rapporto tecnico 'Inference Water and Energy Use' con le stime per richiesta di ChatGPT e Codex per luglio 2026; WIRED e Watershed pubblicano copertura indipendente e analisi metodologica. [1][2][3][4]

## Fonti

1. How much water and electricity does AI use?. OpenAI. pubblicato 2026-12-09. https://openai.com/index/how-much-water-and-electricity-does-ai-use/ (verificato 2026-12-11; tier 3: official site)
2. Inference Water and Energy Use. OpenAI. pubblicato 2026-12-09. https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf (verificato 2026-12-11; tier 3: official site)
3. OpenAI power users water and energy use report. WIRED. pubblicato 2026-12-09. https://www.wired.com/story/openai-power-users-water-and-energy-use/ (verificato 2026-12-11; tier 2: academic or news)
4. Methodology analysis of OpenAI emissions and inference metrics. Watershed. pubblicato 2026-12-09. https://watershed.com/blog/openai-emissions (verificato 2026-12-11; tier 2: academic or news)
5. Measuring the environmental impact of delivering AI at Google scale (arXiv:2508.15734). Google Researchers / arXiv. pubblicato 2025-08-21. https://arxiv.org/abs/2508.15734 (verificato 2026-12-11; tier 2: academic or news)
6. Cooling Water Efficiency Opportunities for Federal Data Centers. U.S. Department of Energy. https://www.energy.gov/cmei/femp/cooling-water-efficiency-opportunities-federal-data-centers (verificato 2026-12-11; tier 1: government or public registry)

## Cita questa pagina

Mimirwiki. "Consumo di energia e acqua nell'inferenza IA." Versione 7adff3f9, 2026-12-11. https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use
---

Canonical page: [https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use)
