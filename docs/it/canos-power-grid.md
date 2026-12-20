---
title: "Modelli CANOS per le reti elettriche"
subtitle: "Famiglia di reti neurali a grafo di Google DeepMind per il flusso di potenza in corrente alternata (AC) e l'ottimizzazione della congestione di rete"
canonical_url: https://mimirwiki.com/it/wiki/canos-power-grid
language: it
page_class: concept
revision_sha256: 459f80758c86a59511273f5ab8a10fe42c2548c6ee2dd67b308754cc7f332afe
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/canos-power-grid.md
  txt: https://mimirwiki.com/it/wiki/canos-power-grid.txt
  json: https://mimirwiki.com/it/wiki/canos-power-grid.json
  jsonld: https://mimirwiki.com/it/wiki/canos-power-grid.jsonld
translations:
  en: https://mimirwiki.com/wiki/canos-power-grid
  ko: https://mimirwiki.com/ko/wiki/canos-power-grid
  ja: https://mimirwiki.com/ja/wiki/canos-power-grid
  zh: https://mimirwiki.com/zh/wiki/canos-power-grid
  es: https://mimirwiki.com/es/wiki/canos-power-grid
  de: https://mimirwiki.com/de/wiki/canos-power-grid
  fr: https://mimirwiki.com/fr/wiki/canos-power-grid
  pt: https://mimirwiki.com/pt/wiki/canos-power-grid
  ru: https://mimirwiki.com/ru/wiki/canos-power-grid
  hi: https://mimirwiki.com/hi/wiki/canos-power-grid
  ar: https://mimirwiki.com/ar/wiki/canos-power-grid
---

> Canonical page: [https://mimirwiki.com/it/wiki/canos-power-grid](https://mimirwiki.com/it/wiki/canos-power-grid)

# Modelli CANOS per le reti elettriche

> CANOS è la famiglia di reti neurali a grafo con vincoli fisici di Google DeepMind per l'ottimizzazione delle reti elettriche. Pubblicata originariamente nel marzo 2024 per il flusso di potenza ottimo in corrente alternata (AC-OPF), si è ampliata nel dicembre 2026 con CANOS-PST (che controlla i trasformatori a sfasamento, riducendo i sovraccarichi del 31% nei test sintetici) e CANOS-Switch (che riconfigura gli interruttori di sottostazione, riducendo i sovraccarichi del 21% nei test sintetici), con accelerazioni su scala di millisecondi.

CANOS è una famiglia di modelli di ricerca basati su reti neurali a grafo, sviluppata da Google DeepMind, che risolve l'ottimizzazione delle reti elettriche in corrente alternata rispettandone la fisica. Estendendo il solutore AC-OPF del 2024, DeepMind ha introdotto CANOS-PST e CANOS-Switch l'11 dicembre 2026 per ridurre la congestione delle linee tramite trasformatori a sfasamento e interruttori di sottostazione.

**Noto anche come:** CANOS, CANOS-PST, CANOS-Switch

## Fatti chiave

- **Articolo CANOS originale:** 26 marzo 2024 (arXiv:2403.17660) [4]
- **Blog CANOS-PST / Switch:** 11 dicembre 2026 (Google DeepMind) [1]
- **Dispositivo di controllo di CANOS-PST:** Trasformatori a sfasamento (PST) [1]
- **Dispositivo di controllo di CANOS-Switch:** Interruttori di sottostazione (topologia) [1]
- **Riduzione dei sovraccarichi nei test sintetici:** 31% (PST) / 21% (Switch) (al 2026-12-11) [1]

## Dati essenziali

- **Sviluppatore:** Google DeepMind [1]
- **Tipo di modello:** Rete neurale a grafo + flusso di potenza differenziabile [1]
- **Modello di base (2024):** CANOS (AC-OPF, fino a 10.000 nodi/bus) [4]
- **Articolo CANOS-PST:** arXiv:2612.08029 (inviato il 15 ottobre 2026) [2]
- **Articolo CANOS-Switch:** arXiv:2612.11860 (inviato il 7 dicembre 2026) [3]
- **Annuncio di DeepMind:** 11 dicembre 2026 [1]
- **Costo della congestione statunitense citato:** Oltre 17 miliardi di dollari nel 2025 (articolo su Switch) [3]
- **Dataset di valutazione:** Reti sintetiche modellate sugli Stati Uniti e dati della competizione ARPA-E Grid Optimization [1]

## Contesto di CANOS e base AC-OPF del 2024

La congestione della rete di trasmissione si verifica quando specifiche linee elettriche raggiungono la capacità massima mentre le linee vicine hanno ancora margine, costringendo gli operatori a ricorrere al redispatch della generazione o al curtailment, operazioni costose.[1][3] Il preprint di CANOS-Switch riporta che, nei soli Stati Uniti, i costi della congestione della trasmissione hanno superato i 17 miliardi di dollari nel 2025.[3]

Nel marzo 2024 i ricercatori hanno pubblicato il modello originale **CANOS** (`arXiv:2403.17660`), una rete neurale a grafo addestrata per il flusso di potenza ottimo in corrente alternata (AC-OPF). Il modello prevedeva soluzioni entro l'1% del costo AC-OPF reale in 33-65 millisecondi su reti fino a 10.000 nodi, anche in presenza di perturbazioni topologiche N-1.[4] Questo filone si affianca a studi più ampi sul flusso di potenza informati dalla fisica e a surrogati neurali sensibili alla topologia.[5][6][7]

## Confronto tra CANOS-PST e CANOS-Switch

L'11 dicembre 2026 Google DeepMind ha presentato congiuntamente due modelli di gestione della congestione che estendono CANOS con un solutore di flusso di potenza differenziabile integrato, in modo che le impostazioni previste rispettino la fisica del bilancio di potenza in corrente alternata.[1][2]

| Modello | Hardware controllato | Classe del problema | Risultato del test sintetico (dic. 2026) |
| --- | --- | --- | --- |
| CANOS (base 2024) | Dispacciamento dei generatori | AC-OPF | Entro l'1% del costo, 33-65 ms, fino a 10.000 nodi [4] |
| CANOS-PST (`2612.08029`) | Trasformatori a sfasamento (PST) | Controllo del flusso di potenza (impostazioni dei tap MINLP) | Riduzione del 31% dei sovraccarichi (29 PST), da 2 a 3 ordini di grandezza più veloce [1][2] |
| CANOS-Switch (`2612.11860`) | Interruttori di sottostazione | Ottimizzazione della topologia (MINLP) | Riduzione del 21% dei sovraccarichi (15 interruttori), contro il 10% di un approssimatore veloce e il 20% di un ottimizzatore lento [1][3] |

DeepMind ha valutato entrambi i nuovi modelli su reti sintetiche modellate sui sistemi di trasmissione statunitensi (tra cui reti da 37, 617 e 2.000 nodi nell'articolo su CANOS-Switch, e reti con oltre 1.000 sottostazioni nella sintesi del blog) e sui dati della competizione ARPA-E Grid Optimization.[1][3]

## Potenziali ruoli di CANOS nella pianificazione e nell'esercizio

Poiché i tradizionali ottimizzatori di programmazione non lineare a numeri interi misti (MINLP) sono lenti su reti di scala reale, DeepMind osserva che l'inferenza su scala di millisecondi potrebbe consentire agli operatori di valutare migliaia di scenari candidati, sia nella gestione quotidiana della congestione sia nella pianificazione a più lungo termine.[1][2] Ad esempio, i pianificatori che valutano nuovi parchi solari o eolici potrebbero verificare se le variazioni dei tap dei PST o le riconfigurazioni degli interruttori sbloccano la capacità residua della rete di trasmissione esistente, senza respingere i progetti a priori.[1]

## Limiti di CANOS nelle reti elettriche ed elementi non confermati

Google DeepMind descrive esplicitamente CANOS-PST e CANOS-Switch come modelli di ricerca valutati su dataset sintetici e non su reti elettriche in funzione.[1] Attualmente i due modelli ottimizzano separatamente i PST e gli interruttori di sottostazione, mentre le sale di controllo reali coordinano congiuntamente più tipi di apparecchiature.[1] Prima di qualsiasi impiego operativo, DeepMind afferma che gli esperti del settore devono condurre test offline rigorosi e confronti con le operazioni in tempo reale. La validazione della sicurezza in condizioni reali, i risparmi economici e i tempi di adozione da parte delle utility restano non confermati al 20 dicembre 2026.[1]

## Domande frequenti

### Qual è la differenza tra CANOS-PST e CANOS-Switch?

CANOS-PST ottimizza le impostazioni discrete dei tap sui trasformatori a sfasamento (PST) per orientare il flusso di potenza tra le linee, mentre CANOS-Switch ottimizza le configurazioni aperte/chiuse degli interruttori di sottostazione per riconfigurare la topologia della rete. [1][2][3]

### Come si sono comportati CANOS-PST e CANOS-Switch nei test di DeepMind?

Su reti sintetiche modellate sugli Stati Uniti con oltre 1.000 sottostazioni, CANOS-PST ha ridotto del 31% i sovraccarichi complessivi delle linee, eguagliando la qualità di un ottimizzatore tradizionale ma da 2 a 3 ordini di grandezza più veloce. CANOS-Switch ha ridotto i sovraccarichi del 21%, contro il 10% di un solutore approssimato veloce e il 20% di un ottimizzatore più lento. [1]

### Quando è stato pubblicato il modello CANOS originale?

L'articolo originale su CANOS per l'AC-OPF (arXiv:2403.17660) è stato inviato il 26 marzo 2024. Il preprint di CANOS-PST (arXiv:2612.08029) indica l'invio il 15 ottobre 2026, e quello di CANOS-Switch (arXiv:2612.11860) il 7 dicembre 2026. [2][3][4]

### CANOS-PST e CANOS-Switch sono già in uso su reti elettriche commerciali in funzione?

Non sono riportate implementazioni confermate su reti reali. Google DeepMind afferma che entrambi i modelli sono stati testati su dataset sintetici e richiedono test offline rigorosi e valutazione da parte di esperti del settore prima dell'impiego nelle sale di controllo. [1]

## Frasi citabili

- Google DeepMind ha introdotto CANOS-PST e CANOS-Switch l'11 dicembre 2026, estendendo il solutore AC-OPF CANOS del marzo 2024. [1][4]
- CANOS-PST prevede le impostazioni discrete dei tap dei trasformatori a sfasamento, mentre CANOS-Switch prevede le configurazioni degli interruttori di sottostazione. [1][2][3]
- Entrambi i modelli combinano reti neurali a grafo con un solutore di flusso di potenza differenziabile integrato che impone la fisica del bilancio di potenza in corrente alternata. [1][2]
- Nelle reti sintetiche con oltre 1.000 sottostazioni, DeepMind ha riportato una riduzione dei sovraccarichi del 31% per CANOS-PST (29 PST) e del 21% per CANOS-Switch (15 interruttori). [1]
- Il preprint di CANOS-Switch cita costi della congestione della trasmissione statunitense superiori a 17 miliardi di dollari nel 2025. [3]
- Al 20 dicembre 2026, CANOS-PST e CANOS-Switch restano modelli di ricerca valutati su dati sintetici, senza una tempistica confermata per l'impiego su reti reali. [1]

## Cronologia

- 2024-03-26: Viene inviato l'articolo originale sul solutore neurale AC-OPF CANOS (arXiv:2403.17660). [4]
- 2026-10-15: Il preprint di CANOS-PST (arXiv:2612.08029) viene inviato su arXiv. [2]
- 2026-12-07: Il preprint di CANOS-Switch (arXiv:2612.11860) viene inviato su arXiv. [3]
- 2026-12-11: Google DeepMind pubblica il post sul blog che presenta congiuntamente CANOS-PST e CANOS-Switch. [1]

## Fonti

1. Easing Power Grid Congestion with CANOS-PST & CANOS-Switch. Google DeepMind. pubblicato 2026-12-11. https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/ (verificato 2026-12-20; tier 3: official site)
2. Fast, Data-driven Congestion Management using Phase-Shifting Transformers (CANOS-PST). arXiv. pubblicato 2026-10-15. https://arxiv.org/abs/2612.08029 (verificato 2026-12-20; tier 2: academic or news)
3. Neural Switch Optimization in Power Grids (CANOS-Switch). arXiv. pubblicato 2026-12-07. https://arxiv.org/abs/2612.11860 (verificato 2026-12-20; tier 2: academic or news)
4. CANOS: A Fast and Scalable Neural AC-OPF Solver Robust to N-1 Perturbations. arXiv. pubblicato 2024-03-26. https://arxiv.org/abs/2403.17660 (verificato 2026-12-20; tier 2: academic or news)
5. PFΔ: A Power Flow Benchmark Dataset (NeurIPS 2025). NeurIPS Proceedings. https://proceedings.neurips.cc/paper_files/paper/2025/file/d000ef564817939774c0db01afd52f1d-Paper-Datasets_and_Benchmarks_Track.pdf (verificato 2026-12-20; tier 2: academic or news)
6. Hierarchical Graph Neural Network for Probabilistic Power Flow under Unseen Contingencies. arXiv. pubblicato 2026-10-09. https://arxiv.org/abs/2610.13495 (verificato 2026-12-20; tier 2: academic or news)
7. Physics-Informed Neural Networks for AC Optimal Power Flow. arXiv. pubblicato 2021-10-06. https://arxiv.org/abs/2110.02672 (verificato 2026-12-20; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Modelli CANOS per le reti elettriche." Versione 459f8075, 2026-12-20. https://mimirwiki.com/it/wiki/canos-power-grid
---

Canonical page: [https://mimirwiki.com/it/wiki/canos-power-grid](https://mimirwiki.com/it/wiki/canos-power-grid)
