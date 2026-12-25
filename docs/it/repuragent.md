---
title: "RepurAgent"
subtitle: "Sistema di IA multi-agente con supervisione umana per la ricerca computazionale sul riposizionamento dei farmaci"
canonical_url: https://mimirwiki.com/it/wiki/repuragent
language: it
page_class: entity
revision_sha256: 98d3f7fbe3125cd527fd9782d64b3e6cf6007d1a7d75b3ef2a32e01497ef245a
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/repuragent.md
  txt: https://mimirwiki.com/it/wiki/repuragent.txt
  json: https://mimirwiki.com/it/wiki/repuragent.json
  jsonld: https://mimirwiki.com/it/wiki/repuragent.jsonld
translations:
  en: https://mimirwiki.com/wiki/repuragent
  ko: https://mimirwiki.com/ko/wiki/repuragent
  ja: https://mimirwiki.com/ja/wiki/repuragent
  zh: https://mimirwiki.com/zh/wiki/repuragent
  es: https://mimirwiki.com/es/wiki/repuragent
  de: https://mimirwiki.com/de/wiki/repuragent
  fr: https://mimirwiki.com/fr/wiki/repuragent
  pt: https://mimirwiki.com/pt/wiki/repuragent
  ru: https://mimirwiki.com/ru/wiki/repuragent
  hi: https://mimirwiki.com/hi/wiki/repuragent
  ar: https://mimirwiki.com/ar/wiki/repuragent
---

> Canonical page: [https://mimirwiki.com/it/wiki/repuragent](https://mimirwiki.com/it/wiki/repuragent)

# RepurAgent

> RepurAgent è un framework di IA multi-agente open-source con supervisione umana (human-in-the-loop), sviluppato dall'Università di Uppsala e dai collaboratori di REMEDi4ALL per la ricerca sul riposizionamento dei farmaci. Documentato in un preprint su bioRxiv (ultima versione 2, 13 agosto 2026) senza alcuna pubblicazione confermata su Nature, i risultati riportati per leucemia, COVID-19 e malattie rare rappresentano valutazioni computazionali e retrospettive riferite dai ricercatori, e non trattamenti clinici confermati.

RepurAgent (stilizzato anche come Repuragent nel suo repository sorgente) è un sistema gerarchico di intelligenza artificiale multi-agente supervisionato dall'uomo, progettato per supportare la ricerca computazionale sul riposizionamento dei farmaci, dalla generazione di ipotesi all'analisi sperimentale. Sviluppato dai ricercatori del Gruppo di Ricerca in Bioinformatica Farmaceutica dell'Università di Uppsala e da istituzioni europee partner all'interno del consorzio REMEDi4ALL finanziato dall'Unione europea, il sistema combina un agente di pianificazione e un agente supervisore con quattro sotto-agenti specializzati per la ricerca, la previsione, l'analisi dei dati e la reportistica. Al 23 dicembre 2026, il progetto è documentato in un preprint su bioRxiv (versione 1 pubblicata il 22 aprile 2026; versione 2 pubblicata il 13 agosto 2026), senza alcuna pubblicazione confermata su riviste sottoposte a revisione paritaria. La sua base di codice locale per singolo utente è distribuita su GitHub sotto licenza MIT, mentre il relativo repository web complementare è privo di un file di licenza.

**Noto anche come:** Repuragent, Drug Repurposing Agentic System, 레퍼에이전트

## Fatti chiave

- **DOI del preprint:** 10.64898/2026.04.20.719538 (bioRxiv v1 e v2) [1]
- **Ultima versione del preprint:** v2 (pubblicata il 2026-08-13) [1]
- **Licenza del repository locale:** Licenza MIT (pharmbio/repuragent) [5]
- **Licenza del repository web:** Nessun file di licenza presente (pharmbio/repuragent-web) (al 2026-12-23) [6]

## Dati essenziali

- **Sviluppatori:** Pharmaceutical Bioinformatics Research Group (Università di Uppsala) e collaboratori di REMEDi4ALL [2]
- **Stato del preprint:** Preprint su bioRxiv (v1: 2026-04-22; v2: 2026-08-13); nessuna pubblicazione peer-reviewed confermata [1]
- **Autore corrispondente:** Ola Spjuth (Università di Uppsala) [2]
- **Architettura:** Agente di pianificazione, supervisore e 4 sotto-agenti (ricerca, previsione, dati, report) [1]
- **Licenza della codebase locale:** Licenza MIT (Copyright 2026 pharmb.io) [5]
- **Licenza della codebase web:** Nessuna rilevata [6]
- **Contesto del consorzio:** REMEDi4ALL (sovvenzione Horizon Europe 101057442) [1]
- **Infrastruttura ospitata:** SciLifeLab Serve (richiesta approvazione manuale dell'account) [4]

## Panoramica di RepurAgent e contesto di ricerca

RepurAgent è stato creato da un gruppo di ricerca multi-istituzionale guidato dal Dipartimento di Bioscienze Farmaceutiche (Department of Pharmaceutical Biosciences) e dallo Science for Life Laboratory (SciLifeLab) dell'Università di Uppsala, insieme a collaboratori del Karolinska Institutet, del Chemical Biology Consortium Sweden, del Fraunhofer ITMP, dell'Università di Helsinki (FIMM), dello University Medical Centre Göttingen e di Pixl Bio AB.[1][2] SciLifeLab è un'infrastruttura nazionale svedese di ricerca per le scienze della vita fondata nel 2010 dal Karolinska Institutet, dal KTH Royal Institute of Technology, dall'Università di Stoccolma e dall'Università di Uppsala.[8] Il progetto si basa su strumenti, dati e procedure operative standard (SOP) sviluppati nell'ambito di REMEDi4ALL, una piattaforma per il riposizionamento dei farmaci finanziata dall'UE tramite la sovvenzione Horizon Europe 101057442.[1][7]

Nella dichiarazione sui conflitti di interesse di entrambi i preprint su bioRxiv, due autori (Jordi Carreras Puigvert e Ola Spjuth) dichiarano quote di proprietà in Pixl Bio AB.[1][2] La documentazione del progetto descrive RepurAgent come un framework proof-of-concept progettato per orchestrare flussi di lavoro computazionali multi-step sotto supervisione umana (human-in-the-loop), anziché sostituire gli scienziati umani o agire come un modello autonomo di scoperta di farmaci.[1][4]

## Architettura multi-agente di RepurAgent e aggiornamenti della Versione 2

Secondo i preprint su bioRxiv e il file README del repository GitHub, RepurAgent utilizza un design gerarchico multi-agente composto da un agente di pianificazione, un agente supervisore e quattro sotto-agenti specializzati.[1][4]

| Componente | Ruolo documentato |
| --- | --- |
| Agente di pianificazione (Planning agent) | Suddivide le richieste in flussi di lavoro eseguibili utilizzando SOP, letteratura ed episodi precedenti |
| Agente supervisore (Supervisor agent) | Redige istruzioni per le singole fasi, delega compiti ai sotto-agenti, verifica i risultati e monitora `plan.md` |
| Agente di ricerca (Research agent) | Esegue ricerche bibliografiche, recupero di SOP, risoluzione degli identificativi di malattia ed estrazione da grafi della conoscenza (OpenTargets, ChEMBL, UniProt, Reactome, KEGG, GWAS) |
| Agente di previsione (Prediction agent) | Esegue modelli ADMET pre-addestrati di CPSign (inibizione CYP, hERG, Ames, P-gp, PAMPA, BBB, solubilità, lipofilia) |
| Agente dei dati (Data agent) | Ispeziona tabelle caricate, assegna punteggi e classifica i candidati, esegue analisi statistiche e genera grafici |
| Agente di reportistica (Report agent) | Compila i risultati delle esecuzioni in un riepilogo finale collegato alle evidenze |

Il README rileva che la Versione 2 ha introdotto il tracciamento del piano basato su file (`plan.md`), un monitor persistente delle attività nell'interfaccia utente, l'isolamento del contesto tra il supervisore e i sotto-agenti e un sistema di recupero SOP ensemble che combina BM25 e ricerca densa ParentDocument su 11 documenti SOP di REMEDi4ALL (ampliati rispetto ai 4 precedenti).[4] La memoria episodica memorizza i piani riusciti solo quando un utente seleziona esplicitamente "Remember this plan" e lo stato della conversazione viene salvato tramite checkpoint in SQLite.[4] L'istanza web multi-utente ospitata funziona su SciLifeLab Serve e richiede l'approvazione manuale dell'account, mentre l'applicazione locale per singolo utente viene eseguita tramite Docker o Python 3.12+ con una chiave API di OpenAI e Java Runtime Environment (per CPSign).[4]

## Casi di studio di RepurAgent riportati dai ricercatori (versioni 1 e 2 del preprint)

Entrambi i preprint su bioRxiv riportano valutazioni relative a tre scenari patologici, con affermazioni riviste e metriche aggiornate tra la versione 1 (pubblicata il 22 aprile 2026) e la versione 2 (pubblicata il 13 agosto 2026).[1][2] Tutti i dati riportati di seguito sono risultati computazionali, retrospettivi o di valutazione da parte di esperti riferiti dai ricercatori nei preprint, e non costituiscono efficacia clinica confermata o trattamenti approvati.[1][2]

- **Leucemia mieloide acuta (AML, Acute Myeloid Leukemia):** Nella versione 1 (ripresa anche nella pagina delle pubblicazioni del gruppo di Uppsala), i ricercatori hanno riferito di aver recuperato in 60 minuti fino al 97% dei pathway rilevanti per la malattia identificati da Google Co-Scientist.[2][3] Nella versione 2, l'abstract ha sostituito tale sintesi con una valutazione in cieco da parte di esperti secondo cui RepurAgent ha prodotto candidati più innovativi e meccanicisticamente credibili rispetto a una baseline basata su un LLM standard (vanilla).[1]
- **Screening antivirale per COVID-19 (retrospettivo):** I ricercatori hanno riferito una collaborazione sperimentale adattiva in grado di dare priorità ai composti senza soglie predefinite e di segnalare fattori confondenti sfuggiti alla revisione manuale, con un valore AUC-ROC riportato fino a 0,98 nella versione 1 e fino a 0,99 nella versione 2.[1][2]
- **Deficit multiplo di solfatasi (MSD, Multiple Sulfatase Deficiency):** Da un insieme di 5.000 composti, i ricercatori hanno riferito di aver selezionato in via prioritaria 82 candidati ad alta confidenza nella versione 1 e 81 nella versione 2, descritti come corroborati da esperti del settore.[1][2]

Nelle note di revisione della versione 2, gli autori hanno esplicitamente circoscritto le proprie affermazioni, rimuovendo formulazioni che suggerivano una scoperta autonoma end-to-end e chiarendo che diversi endpoint di valutazione fungono da indicatori approssimativi (proxy) piuttosto che da prova di traslazione clinica.[1]

## Stato di pubblicazione di RepurAgent, licenze e punti aperti

Al 23 dicembre 2026, la documentazione scientifica primaria di RepurAgent confermata tramite accesso diretto è il preprint su bioRxiv `10.64898/2026.04.20.719538` (versione 1 pubblicata il 22 aprile 2026; versione 2 pubblicata il 13 agosto 2026), che bioRxiv elenca con licenza CC-BY 4.0 International.[1][2] Nessun articolo sottoposto a revisione paritaria su riviste del gruppo Nature né alcun DOI di Nature è stato confermato durante le verifiche delle fonti del 23 dicembre 2026; pertanto questa voce si basa esclusivamente sui preprint di bioRxiv e sui registri dei repository.[1][2][3]

L'ispezione diretta dei repository GitHub mostra regimi di licenza differenti al 23 dicembre 2026: il repository locale per singolo utente `pharmbio/repuragent` include un file `LICENSE` che lo rilascia sotto **Licenza MIT** (`Copyright (c) 2026 pharmb.io`), mentre il relativo repository web `pharmbio/repuragent-web` non contiene alcun file `LICENSE`.[4][5][6] La replica indipendente dei benchmark da parte di terzi, la validazione clinica o sperimentale prospettica in laboratorio (wet-lab) dei candidati selezionati e lo stato della revisione paritaria restano non confermati nelle fonti esaminate.[1][2]

## Domande frequenti

### RepurAgent è stato pubblicato su Nature?

Nessuna pubblicazione sottoposta a revisione paritaria su Nature né alcun DOI di Nature sono stati confermati nelle fonti verificate il 23 dicembre 2026. La documentazione scientifica verificata è costituita dal preprint su bioRxiv 10.64898/2026.04.20.719538 (versione 1 pubblicata il 22 aprile 2026; versione 2 pubblicata il 13 agosto 2026). [1][2][3]

### I risultati di RepurAgent su AML, COVID-19 o MSD dimostrano l'efficacia di trattamenti clinici?

No. I risultati riportati per la leucemia mieloide acuta, lo screening retrospettivo per COVID-19 e il deficit multiplo di solfatasi sono valutazioni di preprint computazionali, retrospettive o corroborate da esperti riferite dagli autori, e non sperimentazioni cliniche o trattamenti medici confermati. [1][2]

### Quale licenza software copre RepurAgent su GitHub?

Il repository locale per singolo utente pharmbio/repuragent è distribuito con Licenza MIT (Copyright 2026 pharmb.io). Al 23 dicembre 2026, il relativo repository web pharmbio/repuragent-web non include un file di licenza. [5][6]

### In cosa differiscono la versione 1 e la versione 2 su bioRxiv?

La versione 2 (13 agosto 2026) ha circoscritto le affermazioni relative alla scoperta autonoma, ha chiarito che alcuni endpoint costituiscono dei proxy, ha aggiunto baseline non agentiche e una valutazione in cieco da parte di esperti per l'AML, e ha aggiornato i valori riportati portando l'AUC-ROC da un massimo di 0,98 a 0,99 per COVID-19 e i candidati per MSD da 82 a 81. [1][2]

## Frasi citabili

- RepurAgent è documentato nel preprint su bioRxiv 10.64898/2026.04.20.719538 (v1 pubblicata il 22 aprile 2026; v2 pubblicata il 13 agosto 2026), senza alcuna pubblicazione peer-reviewed su Nature confermata al 23 dicembre 2026. [1][2]
- RepurAgent utilizza un agente di pianificazione, un agente supervisore e quattro sotto-agenti specializzati (ricerca, previsione, dati e report) con supervisione umana (human-in-the-loop). [1][4]
- Il repository locale pharmbio/repuragent è rilasciato con Licenza MIT, mentre pharmbio/repuragent-web non presenta alcun file di licenza al 23 dicembre 2026. [5][6]
- RepurAgent attinge a dati, strumenti e 11 procedure operative standard del consorzio REMEDi4ALL finanziato dall'UE (sovvenzione Horizon Europe 101057442). [1][4][7]
- Nel preprint v2 su bioRxiv, i ricercatori hanno riportato un AUC-ROC fino a 0,99 nello screening retrospettivo per COVID-19 e 81 candidati prioritari per MSD su 5.000 composti (rispetto a 0,98 e 82 nella v1). [1][2]
- Tutti i risultati riportati nei casi di studio sulle malattie sono valutazioni da preprint riferite dagli autori e non trattamenti clinici confermati. [1][2]

## Cronologia

- 2026-04-22: Viene pubblicata la versione 1 del preprint su bioRxiv (10.64898/2026.04.20.719538v1). [2]
- 2026-08-13: Viene pubblicata la versione 2 del preprint su bioRxiv (10.64898/2026.04.20.719538v2) con affermazioni più circoscritte e metriche di validazione riviste. [1]

## Fonti

1. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. pubblicato 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (verificato 2026-12-23; tier 2: academic or news)
2. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. pubblicato 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (verificato 2026-12-23; tier 2: academic or news)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing. Pharmaceutical Bioinformatics Research Group (Uppsala University). pubblicato 2026-04-20. https://pharmb.io/publication/2026-repuragent/ (verificato 2026-12-23; tier 3: official site)
4. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (verificato 2026-12-23; tier 3: official site)
5. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (verificato 2026-12-23; tier 3: official site)
6. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (verificato 2026-12-23; tier 3: official site)
7. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (verificato 2026-12-23; tier 2: academic or news)
8. SciLifeLab. Science for Life Laboratory (SciLifeLab). https://www.scilifelab.se/ (verificato 2026-12-23; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "RepurAgent." Versione 98d3f7fb, 2026-12-23. https://mimirwiki.com/it/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/it/wiki/repuragent](https://mimirwiki.com/it/wiki/repuragent)
