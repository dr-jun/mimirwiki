---
title: "GitHub Copilot Fusion"
subtitle: "Funzionalità di instradamento e orchestrazione di modelli IA turno per turno in GitHub Copilot"
canonical_url: https://mimirwiki.com/it/wiki/github-copilot-fusion
language: it
page_class: entity
revision_sha256: b18553589a68b880d49ae9538ae8b8fbd6a6f60a8ec6f406e5ab4f2236964a3d
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/github-copilot-fusion.md
  txt: https://mimirwiki.com/it/wiki/github-copilot-fusion.txt
  json: https://mimirwiki.com/it/wiki/github-copilot-fusion.json
  jsonld: https://mimirwiki.com/it/wiki/github-copilot-fusion.jsonld
translations:
  en: https://mimirwiki.com/wiki/github-copilot-fusion
  ko: https://mimirwiki.com/ko/wiki/github-copilot-fusion
  ja: https://mimirwiki.com/ja/wiki/github-copilot-fusion
  zh: https://mimirwiki.com/zh/wiki/github-copilot-fusion
  es: https://mimirwiki.com/es/wiki/github-copilot-fusion
  de: https://mimirwiki.com/de/wiki/github-copilot-fusion
  fr: https://mimirwiki.com/fr/wiki/github-copilot-fusion
  pt: https://mimirwiki.com/pt/wiki/github-copilot-fusion
  ru: https://mimirwiki.com/ru/wiki/github-copilot-fusion
  hi: https://mimirwiki.com/hi/wiki/github-copilot-fusion
  ar: https://mimirwiki.com/ar/wiki/github-copilot-fusion
---

> Canonical page: [https://mimirwiki.com/it/wiki/github-copilot-fusion](https://mimirwiki.com/it/wiki/github-copilot-fusion)

# GitHub Copilot Fusion

> Evolutosi dall'anteprima di ricerca Project HydraFusion di GitHub e rilasciato in disponibilità generale per tutti i piani Copilot il 7 dicembre 2026, Copilot Fusion sostituisce la scelta fissa di un singolo modello con livelli di impegno selezionabili dall'utente: Standard, High o Max (oltre a una modalità automatica Fusion Fast nella chat inline di VS Code). GitHub ha riferito che Copilot Fusion Max si è classificato al primo posto nell'Artificial Analysis Coding Agent Index a circa un terzo del costo per attività di Claude Code con Opus 5.5 (max), raggiungendo un tasso di risoluzione del 71,2% su Terminal-Bench 4.1 nelle condizioni di valutazione pubblicate da GitHub.

GitHub Copilot Fusion è una funzionalità di instradamento e orchestrazione multi-modello in GitHub Copilot che seleziona automaticamente il modello IA, il flusso di lavoro e il livello di ragionamento per ogni turno di un'attività di programmazione agentica in base al livello di impegno scelto dall'utente.

**Noto anche come:** Copilot Fusion, Project HydraFusion

## Fatti chiave

- **Sviluppatore:** GitHub [1]
- **Disponibilità generale:** 7 dicembre 2026 (tutti i piani GitHub Copilot) [1]
- **Livelli selezionabili:** Fusion Standard, Fusion High, Fusion Max [2]
- **Nome in codice precedente:** Project HydraFusion (anteprima il 28 ott. 2026) [1]
- **Benchmark dichiarato:** 71,2% su Terminal-Bench 4.1 (valutazione GitHub) [1]

## Dati essenziali

- **Sviluppatore:** GitHub [1]
- **Prodotto principale:** GitHub Copilot [2]
- **Data di rilascio GA:** 7 dicembre 2026 [1]
- **Disponibilità:** Tutti i piani GitHub Copilot [1]
- **Livelli di impegno:** Standard, High, Max (+ Fast interno) [2]
- **Modelli locali in anteprima:** MAI Code 1.1 Flash, Qwen3.8 Flash Next [2]

## Instradamento turno per turno rispetto alla selezione fissa del modello

GitHub Copilot Fusion trae origine da Project HydraFusion, entrato in anteprima il 28 ottobre 2026, ampliato il 17 novembre 2026 e reso disponibile in generale per tutti i piani GitHub Copilot il 7 dicembre 2026 [1][3][4].

A differenza della scelta manuale di un unico modello IA fisso per l'intera sessione, Copilot Fusion valuta ogni turno di un'attività di codifica (come la lettura di un file, l'esecuzione di test, la correzione di un'importazione o la risoluzione di un bug architetturale complesso) e indirizza dinamicamente il turno al modello, al flusso di lavoro e alla profondità di ragionamento più idonei, evitando i costi dei modelli di frontiera per i passaggi di routine e riservando un ragionamento più approfondito ai passaggi critici [1][2].

## Livelli di impegno e supporto ai modelli locali

Nel selettore dei modelli gli utenti scelgono un livello di impegno anziché un singolo modello sottostante [2][5]:

- **Fusion Standard**: Bilancia costo, qualità e latenza per le attività quotidiane selezionando un modello per attività [2].
- **Fusion High**: Offre un'orchestrazione multi-modello bilanciata con un risparmio moderato di token per attività consistenti e ben delimitate, come correzioni di bug complessi o modifiche su più file [2].
- **Fusion Max**: Privilegia le capacità di frontiera tenendo conto dell'efficienza dei token per attività che richiedono ragionamento profondo; la disponibilità dipende dall'abilitazione dei modelli sottostanti richiesti tramite i criteri dell'organizzazione [2][6].
- **Fusion Fast**: Un livello interno non selezionabile utilizzato automaticamente nella chat inline di Visual Studio Code quando è richiesta bassa latenza [2].

In anteprima pubblica su hardware Windows supportato, gli utenti che installano modelli locali come MAI Code 1.1 Flash o Qwen3.8 Flash Next possono far instradare localmente i turni appropriati da Fusion Standard [2].

## Benchmark e confronti di costo dichiarati da GitHub

Nel post di lancio del 7 dicembre 2026, GitHub ha riferito che Copilot Fusion Max si è posizionato al primo posto nell'Artificial Analysis Coding Agent Index a circa un terzo del costo per attività di Claude Code con Claude Opus 5.5 (max) [1].

GitHub ha inoltre dichiarato che Copilot Fusion Max ha ottenuto un tasso di risoluzione del 71,2% su Terminal-Bench 4.1, superando di 5,4 punti percentuali Claude Opus 5.5 e Fable 5.2, con un costo inferiore dell'88% rispetto a Fable 5.2 e del 57% rispetto a Opus 5.5 nella configurazione di valutazione pubblicata [1].

## Vincoli operativi e fattori reali non ancora confermati

GitHub Docs segnala che Fusion Max potrebbe non essere disponibile se un'azienda disabilita uno qualsiasi dei modelli sottostanti necessari per quel livello [2][6]. Al 9 dicembre 2026 restano non confermati la riproduzione indipendente da parte di terzi dei benchmark dichiarati da GitHub, la qualità del codice su repository specifici e i costi o le latenze reali con modelli di conversazione e configurazioni di policy differenti [1][2].

## Domande frequenti

### In cosa si differenzia GitHub Copilot Fusion dalla scelta di un singolo modello?

Invece di inviare ogni prompt della sessione a un unico modello fisso, Copilot Fusion permette di scegliere un livello di impegno (Standard, High o Max) e instrada automaticamente ogni turno di un'attività di programmazione verso il modello e il flusso di lavoro adeguati. [1][2]

### Quali piani GitHub Copilot includono Copilot Fusion?

GitHub ha annunciato il 7 dicembre 2026 che Copilot Fusion è disponibile in generale su tutti i piani GitHub Copilot, nel rispetto delle policy di accesso ai modelli dell'organizzazione per livelli specifici come Fusion Max. [1][2]

### Quali sono i livelli di impegno di Copilot Fusion?

Gli utenti possono selezionare Fusion Standard (equilibrio quotidiano), Fusion High (attività complesse delimitate o su più file) o Fusion Max (ragionamento di frontiera più approfondito). Fusion Fast è una modalità automatica non selezionabile usata nella chat inline di VS Code. [2]

### Copilot Fusion supporta modelli locali?

In anteprima pubblica su PC Windows supportati, modelli installati localmente come MAI Code 1.1 Flash o Qwen3.8 Flash Next possono essere selezionati automaticamente da Fusion Standard quando opportuno. [2]

## Frasi citabili

- GitHub Copilot Fusion si è evoluto da Project HydraFusion e ha raggiunto la disponibilità generale in tutti i piani GitHub Copilot il 7 dicembre 2026. [1]
- Copilot Fusion consente agli utenti di scegliere i livelli di impegno Standard, High o Max (oltre alla modalità automatica Fusion Fast nella chat inline di VS Code) instradando dinamicamente modelli e flussi di lavoro a ogni turno. [1][2][5]
- GitHub ha riferito che Copilot Fusion Max si è classificato al 1° posto nell'Artificial Analysis Coding Agent Index a circa un terzo del costo di Claude Code con Opus 5.5 (max) e ha raggiunto il 71,2% di risoluzione su Terminal-Bench 4.1. [1]
- In anteprima pubblica, modelli locali come MAI Code 1.1 Flash o Qwen3.8 Flash Next possono essere utilizzati da Fusion Standard quando appropriato, mentre le policy aziendali sui modelli regolano la disponibilità di Fusion Max. [2][6]

## Cronologia

- 2026-10-28: GitHub ha introdotto l'instradamento e l'orchestrazione iniziali dei modelli in Copilot Fusion tramite un'anteprima nel changelog. [4]
- 2026-11-17: GitHub ha ampliato la disponibilità dell'anteprima di Copilot Fusion, i modelli supportati e gli aggiornamenti dei benchmark. [3]
- 2026-12-07: GitHub ha annunciato la disponibilità generale di Copilot Fusion su tutti i piani Copilot insieme ai risultati su Terminal-Bench 4.1 e Artificial Analysis. [1][2]

## Fonti

1. Copilot Fusion: #1 among coding agents, at one-third the cost. GitHub Blog. pubblicato 2026-12-07. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ (verificato 2026-12-09; tier 3: official site)
2. About GitHub Copilot Fusion. GitHub Docs. pubblicato 2026-12-07. https://docs.github.com/en/copilot/concepts/models/copilot-fusion (verificato 2026-12-09; tier 3: official site)
3. GitHub Copilot Fusion updates: more availability, benchmarks, and models. GitHub Changelog. pubblicato 2026-11-17. https://blog.github.com/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models/ (verificato 2026-12-09; tier 3: official site)
4. Route and orchestrate models with GitHub Copilot Fusion. GitHub Changelog. pubblicato 2026-10-28. https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/ (verificato 2026-12-09; tier 3: official site)
5. Choosing a model in the GitHub Copilot app. GitHub Docs. pubblicato 2026-12-07. https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model (verificato 2026-12-09; tier 3: official site)
6. Supported AI models in GitHub Copilot. GitHub Docs. pubblicato 2026-12-07. https://docs.github.com/en/copilot/reference/ai-models/supported-models (verificato 2026-12-09; tier 3: official site)

## Cita questa pagina

Mimirwiki. "GitHub Copilot Fusion." Versione b1855358, 2026-12-09. https://mimirwiki.com/it/wiki/github-copilot-fusion
---

Canonical page: [https://mimirwiki.com/it/wiki/github-copilot-fusion](https://mimirwiki.com/it/wiki/github-copilot-fusion)
