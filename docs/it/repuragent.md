---
title: "RepurAgent"
subtitle: "Agenti di IA che cercano nuovi impieghi per farmaci esistenti"
canonical_url: https://mimirwiki.com/it/wiki/repuragent
language: it
page_class: entity
revision_sha256: 0369fa08bc9b2047339db120a8ec3ee1827cbdef14f09c664b22b34929c97868
date_modified: 2026-12-29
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

> RepurAgent è un sistema di IA dell'Università di Uppsala per il riposizionamento dei farmaci che ha ristretto 5.159 composti a 81 candidati ad alta affidabilità per una malattia rara in un articolo pubblicato su npj Digital Medicine il 23 dicembre 2026. Sei agenti di IA specializzati si dividono i compiti di ricerca, mentre uno scienziato umano approva ogni piano prima dell'avvio dell'esecuzione. In un test in cieco sulla leucemia mieloide acuta, il 18% dei candidati di RepurAgent è risultato nuovo e plausibile, rispetto al 3% di un modello linguistico standard. Sui dati pubblicati di screening per COVID-19, la sua classifica ha replicato fedelmente le scelte degli esperti (AUC-ROC 0,987, dove 1 è la corrispondenza perfetta). I farmaci proposti devono ancora essere testati in laboratorio. Il codice locale è gratuito con licenza MIT.

RepurAgent è un sistema di intelligenza artificiale open source che aiuta gli scienziati a cercare nuovi usi medici per farmaci già approvati (riposizionamento dei farmaci o drug repurposing). I ricercatori dell'Università di Uppsala (Uppsala University), in Svezia, hanno sviluppato RepurAgent insieme al consorzio europeo REMEDi4ALL.

**Noto anche come:** Repuragent, Sistema agentico per il riposizionamento dei farmaci (Drug Repurposing Agentic System)

## Fatti chiave

- **Sviluppatori:** Università di Uppsala con il consorzio europeo REMEDi4ALL [1]
- **Articolo sottoposto a revisione paritaria:** Pubblicato il 23 dicembre 2026 su npj Digital Medicine [1]
- **Architettura degli agenti:** 6 agenti di IA coordinati con approvazione umana obbligatoria del piano [1]
- **Risultato del test sulla leucemia:** 18% di candidati nuovi e plausibili contro il 3% per GPT-5.2 [1]
- **Screening per malattia rara:** 81 scelte ad alta affidabilità su 5.159 composti per il MSD [1]
- **Licenza e accesso:** Codice locale gratuito con licenza MIT; app web soggetta ad approvazione [6]

## Dati essenziali

- **Nome del sistema:** RepurAgent (Drug Repurposing Agentic System) [5]
- **Sviluppatori:** Università di Uppsala (Bioinformatica farmaceutica) e REMEDi4ALL [1]
- **Pubblicazione scientifica:** npj Digital Medicine (23 dicembre 2026) [1]
- **DOI:** 10.1038/s41746-026-03749-1 [1]
- **Architettura:** 6 agenti (Pianificazione, Supervisore, Ricerca, Previsione, Dati, Report) [1]
- **Supervisione umana:** Uno scienziato deve approvare un piano esplicito prima dell'esecuzione [1]
- **Test LMA (nuovi + plausibili):** RepurAgent 18%, GPT-5.2 3%, Google Co-Scientist 12,5% [1]
- **Classifica COVID-19 (AUC-ROC):** 0,987 senza regole preimpostate; 1,00 con regole preimpostate [1]
- **Prioritizzazione MSD:** 81 candidati ad alta affidabilità su 5.159 composti [1]
- **Licenza:** Licenza MIT (codice locale su GitHub) [6]
- **App web ospitata:** repuragent.serve.scilifelab.se (approvazione manuale dell'account) [5]

## Che cos'è RepurAgent

RepurAgent è un sistema di intelligenza artificiale multi-agente open source creato per supportare il riposizionamento dei farmaci, ovvero la ricerca di nuovi usi medici per medicinali già approvati.[1][5] I ricercatori dell'Università di Uppsala, in Svezia, hanno sviluppato RepurAgent utilizzando strumenti, dataset e procedure operative standard del consorzio europeo REMEDi4ALL.[1][8]

Molti strumenti computazionali si fermano dopo aver generato un elenco iniziale di farmaci candidati.[2] L'Università di Uppsala ha progettato RepurAgent per fornire assistenza lungo l'intero ciclo di ricerca, comprese le ricerche bibliografiche, la previsione della sicurezza, l'analisi dei dati dei saggi sperimentali e la stesura di report basati su evidenze.[1][2]

Gli autori hanno pubblicato la versione 1 del preprint su bioRxiv il 22 aprile 2026 e l'hanno aggiornata il 13 agosto 2026.[3][4] Dinh Long Huynh ha poi presentato RepurAgent durante un workshop di NeurIPS 2026 a Parigi il 13 dicembre 2026.[2] La rivista sottoposta a revisione paritaria npj Digital Medicine ha accettato l'articolo il 17 dicembre 2026 e lo ha pubblicato il 23 dicembre 2026.[1]

## Come funzionano i sei agenti di IA e la revisione umana

RepurAgent suddivide una richiesta di ricerca tra sei agenti di IA, ovvero programmi che decidono il passo successivo e utilizzano strumenti per completare un compito.[1][5] Uno scienziato umano esamina, modifica e approva un piano esplicito prima che gli agenti eseguano qualsiasi analisi.[1]

| Agente | Ruolo principale |
| --- | --- |
| Pianificazione (Planning) | Suddivide la richiesta dell'utente in passaggi eseguibili utilizzando protocolli ed esecuzioni passate |
| Supervisore (Supervisor) | Assegna ogni passaggio a un agente specializzato, controlla i risultati e monitora l'avanzamento |
| Ricerca (Research) | Cerca articoli scientifici e costruisce grafi che collegano geni, proteine, vie metaboliche e farmaci |
| Previsione (Prediction) | Esegue modelli pre-addestrati per stimare il movimento dei farmaci nell'organismo e la possibile tossicità |
| Analisi dei dati (Data analysis) | Unisce tabelle sperimentali, assegna punteggi ai composti e classifica i farmaci candidati |
| Report | Compila la sintesi finale collegata direttamente alle evidenze raccolte |

Nella versione 2 del codice sorgente locale, il supervisore salva il flusso di lavoro attivo all'interno di un file di piano e isola il contesto di ciascuno specialista.[5] Il sistema conserva inoltre una memoria episodica delle precedenti esecuzioni riuscite ed effettua ricerche in 11 documenti di procedure operative standard di REMEDi4ALL.[5]

## Risultati di valutazione pubblicati su tre malattie

L'articolo del 23 dicembre 2026 su npj Digital Medicine ha valutato RepurAgent in tre scenari patologici che spaziano dalla generazione di ipotesi all'analisi di dati sperimentali.[1]

| Malattia | Compito | Risultato riportato |
| --- | --- | --- |
| Leucemia mieloide acuta (tumore del sangue) | Esperti in cieco hanno valutato i candidati senza conoscere il sistema di origine | Scelte nuove e plausibili: RepurAgent 18%, GPT-5.2 3%, Google Co-Scientist 12,5% |
| COVID-19 | Rianalisi di un dataset pubblicato di screening antivirale | Stretta corrispondenza con le scelte degli esperti senza regole preimpostate (AUC-ROC 0,987) e corrispondenza esatta con regole preimpostate (1,00) |
| Deficit multiplo di solfatasi (malattia genetica ultra-rara) | Classificazione di 5.159 composti in base al potenziale di riposizionamento | Segnalati 81 candidati ad alta affidabilità; esperti esterni hanno confermato indipendentemente 1 candidato promettente |

Nella valutazione sulla leucemia, il modello linguistico standard (GPT-5.2) ha ottenuto punteggi più alti rispetto a RepurAgent per plausibilità (0,79 contro 0,57) e sviluppabilità (0,58 contro 0,40).[1] Gli autori spiegano che il 37% dei principali suggerimenti del modello standard riguardava farmaci già utilizzati per la leucemia mieloide acuta, rispetto al 7% di RepurAgent.[1]

I ricercatori non hanno potuto rieseguire Google Co-Scientist esternamente e hanno confrontato RepurAgent con l'unico insieme pubblicato di candidati di Co-Scientist.[1] L'articolo osserva che questo confronto non può determinare la superiorità complessiva di un sistema.[1] L'indice AUC-ROC misura l'accuratezza di una classifica su una scala da 0 a 1. L'articolo riferisce che RepurAgent ha riprodotto le classifiche degli esperti in pochi minuti, rispetto a diverse settimane di analisi manuale.[1]

## Limiti dello studio e conflitti di interesse

L'articolo definisce i test di laboratorio sui farmaci proposti il passo successivo più importante.[1] I candidati per la leucemia non sono stati testati sperimentalmente e il caso del COVID-19 ha rianalizzato dati già pubblicati.[1]

Per il deficit multiplo di solfatasi, esperti esterni hanno individuato come promettente uno degli 81 candidati. L'articolo non ne indica il nome per vincoli legati alla proprietà intellettuale.[1] I suggerimenti di RepurAgent sono ipotesi che devono ancora essere verificate.[1]

Nelle dichiarazioni etiche dell'articolo, due autori (Jordi Carreras Puigvert e Ola Spjuth) dichiarano quote di partecipazione nella società svedese Pixl Bio AB.[1]

## Come i ricercatori accedono a RepurAgent e lo eseguono

L'Università di Uppsala distribuisce la versione locale a singolo utente di RepurAgent su GitHub con licenza MIT (MIT License), consentendone il download gratuito e l'esecuzione in locale.[5][6] L'esecuzione locale di RepurAgent richiede Docker Desktop oppure Python 3.12 o versioni successive con un ambiente di esecuzione Java per i modelli predittivi CPSign, insieme a una chiave API di OpenAI.[5]

Le esecuzioni locali archiviano conversazioni, file caricati e database direttamente sul computer dell'utente e rendono disponibile l'ambiente di lavoro solo sulla macchina locale.[5] L'Università di Uppsala ospita anche una versione accessibile tramite browser all'indirizzo repuragent.serve.scilifelab.se che non richiede installazione locale, sebbene il personale verifichi e approvi manualmente le richieste di nuovi account.[1][5] Gli sviluppatori possono esaminare il codice sorgente della versione web ospitata nel repository separato pharmbio/repuragent-web su GitHub.[1][5][7]

## Domande frequenti

### Che cos'è RepurAgent?

RepurAgent è un sistema di intelligenza artificiale multi-agente open source creato dall'Università di Uppsala e dal consorzio REMEDi4ALL per aiutare gli scienziati a trovare nuovi usi medici per farmaci esistenti. Sei agenti specializzati gestiscono la pianificazione, la ricerca bibliografica, la previsione della sicurezza, l'analisi dei dati e la stesura di report sotto supervisione umana. [1][5][8]

### RepurAgent ha scoperto un nuovo farmaco?

No. RepurAgent ha classificato farmaci candidati e nessuno di essi è diventato una terapia. Ha ristretto 5.159 composti a 81 candidati per il deficit multiplo di solfatasi e l'articolo afferma che sono ancora necessari esperimenti di laboratorio. [1]

### RepurAgent è stato pubblicato su una rivista sottoposta a revisione paritaria?

Sì, la rivista sottoposta a revisione paritaria npj Digital Medicine ha accettato lo studio su RepurAgent il 17 dicembre 2026 e lo ha pubblicato il 23 dicembre 2026. In precedenza gli autori avevano pubblicato due versioni preprint su bioRxiv nell'aprile e nell'agosto del 2026. [1][3][4]

### Come si colloca RepurAgent rispetto a Google Co-Scientist?

Nella valutazione sulla leucemia mieloide acuta, esperti in cieco hanno giudicato nuovo e plausibile il 18% dei candidati di RepurAgent, rispetto al 12,5% per Google Co-Scientist e al 3% per GPT-5.2. Gli autori precisano di aver valutato Co-Scientist su un unico elenco pubblicato di candidati, pertanto il confronto non stabilisce la superiorità complessiva di un sistema. [1]

### L'uso di RepurAgent è gratuito?

L'Università di Uppsala fornisce gratuitamente il codice sorgente locale di RepurAgent con licenza MIT, anche se gli utenti locali devono utilizzare una propria chiave API di OpenAI. I ricercatori possono inoltre richiedere l'accesso alla versione web ospitata presso SciLifeLab, dove il personale approva gli account manualmente. [5][6][7]

### RepurAgent ha bisogno dell'intervento umano?

Sì, RepurAgent richiede la supervisione umana all'inizio di ogni attività. Uno scienziato deve esaminare e approvare un piano di esecuzione esplicito prima che i sei agenti di IA eseguano ricerche, previsioni o analisi dei dati. [1][5]

## Frasi citabili

- I ricercatori dell'Università di Uppsala hanno pubblicato lo studio sottoposto a revisione paritaria su RepurAgent in npj Digital Medicine il 23 dicembre 2026, dopo l'accettazione avvenuta il 17 dicembre 2026. [1]
- RepurAgent utilizza sei agenti di IA specializzati e richiede che uno scienziato umano approvi un piano esplicito prima dell'esecuzione dei compiti. [1][5]
- In un test in cieco sulla leucemia mieloide acuta, il 18% dei candidati di RepurAgent è stato valutato sia nuovo sia plausibile, rispetto al 3% per GPT-5.2 e al 12,5% per Google Co-Scientist. [1]
- GPT-5.2 ha ottenuto punteggi superiori a RepurAgent per plausibilità complessiva (0,79 contro 0,57) e sviluppabilità (0,58 contro 0,40), soprattutto perché il 37% delle scelte di GPT-5.2 era costituito da farmaci noti per la leucemia contro il 7% di RepurAgent. [1]
- Su dati retrospettivi di screening per COVID-19, RepurAgent ha riprodotto le classifiche dei composti stilate dagli esperti con un AUC-ROC di 0,987 senza regole preimpostate e di 1,00 con regole preimpostate. [1]
- Per il deficit multiplo di solfatasi, RepurAgent ha ristretto 5.159 composti a 81 candidati ad alta affidabilità ed esperti esterni hanno confermato un candidato promettente il cui nome non è stato divulgato per ragioni di proprietà intellettuale. [1]
- L'Università di Uppsala distribuisce il codice locale di RepurAgent con licenza MIT e ospita una versione web ad approvazione manuale il cui codice sorgente è pubblicato su GitHub. [5][6][7]

## Cronologia

- 2026-04-22: I ricercatori dell'Università di Uppsala hanno pubblicato la versione 1 del preprint di RepurAgent su bioRxiv. [4]
- 2026-08-13: Gli autori hanno rilasciato la versione 2 del preprint di RepurAgent su bioRxiv. [3]
- 2026-12-13: Dinh Long Huynh ha presentato RepurAgent al workshop ML4Molecules di NeurIPS 2026 a Parigi. [2]
- 2026-12-17: La rivista sottoposta a revisione paritaria npj Digital Medicine ha accettato il manoscritto di RepurAgent. [1]
- 2026-12-23: npj Digital Medicine ha pubblicato online l'articolo sottoposto a revisione paritaria su RepurAgent con DOI 10.1038/s41746-026-03749-1. [1]

## Fonti

1. Human-supervised agentic AI for hypothesis generation and experimental assistance in drug repurposing. npj Digital Medicine. pubblicato 2026-12-23. https://www.nature.com/articles/s41746-026-03749-1 (verificato 2026-12-29; tier 2: academic or news)
2. RepurAgent presented at NeurIPS 2026 in Paris. Uppsala University. pubblicato 2026-12-13. https://pharmb.io/news/2026-12-13-repuragent-neurips-2026/ (verificato 2026-12-29; tier 3: official site)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. pubblicato 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (verificato 2026-12-29; tier 2: academic or news)
4. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. pubblicato 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (verificato 2026-12-29; tier 2: academic or news)
5. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (verificato 2026-12-29; tier 3: official site)
6. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (verificato 2026-12-29; tier 3: official site)
7. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (verificato 2026-12-29; tier 3: official site)
8. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (verificato 2026-12-29; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "RepurAgent." Versione 0369fa08, 2026-12-29. https://mimirwiki.com/it/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/it/wiki/repuragent](https://mimirwiki.com/it/wiki/repuragent)
