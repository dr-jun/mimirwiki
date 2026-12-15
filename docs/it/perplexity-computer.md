---
title: "Perplexity Computer"
subtitle: "Suite di agenti IA multi-step di Perplexity tra orchestrazione cloud ed esecuzione locale con Portable Computer"
canonical_url: https://mimirwiki.com/it/wiki/perplexity-computer
language: it
page_class: entity
revision_sha256: 9a2e8574c9772b05f4f461cd68f0c5f79c57b6cfcf9e2b6008cb0ffce50b944f
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/perplexity-computer.md
  txt: https://mimirwiki.com/it/wiki/perplexity-computer.txt
  json: https://mimirwiki.com/it/wiki/perplexity-computer.json
  jsonld: https://mimirwiki.com/it/wiki/perplexity-computer.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-computer
  ko: https://mimirwiki.com/ko/wiki/perplexity-computer
  ja: https://mimirwiki.com/ja/wiki/perplexity-computer
  zh: https://mimirwiki.com/zh/wiki/perplexity-computer
  es: https://mimirwiki.com/es/wiki/perplexity-computer
  de: https://mimirwiki.com/de/wiki/perplexity-computer
  fr: https://mimirwiki.com/fr/wiki/perplexity-computer
  pt: https://mimirwiki.com/pt/wiki/perplexity-computer
  ru: https://mimirwiki.com/ru/wiki/perplexity-computer
  hi: https://mimirwiki.com/hi/wiki/perplexity-computer
  ar: https://mimirwiki.com/ar/wiki/perplexity-computer
---

> Canonical page: [https://mimirwiki.com/it/wiki/perplexity-computer](https://mimirwiki.com/it/wiki/perplexity-computer)

# Perplexity Computer

> Nel dicembre 2026, NVIDIA ha pubblicato un articolo sul blog aziendale illustrando la propria adozione interna di Perplexity Computer su calcolo accelerato NVIDIA e modelli aperti Nemotron, segnalando migliaia di iscrizioni di dipendenti in quattro giorni. Mentre Perplexity Computer in cloud instrada le richieste complesse tra più modelli nei data center, Portable Computer (lanciato per Windows il 14 settembre 2026) viene eseguito in locale con escalation soggetta ad approvazione verso oltre 15 modelli cloud o ricerca web.

Perplexity Computer è una linea di prodotti di agenti IA per attività multi-step sviluppata da Perplexity, che combina ricerca web, gestione di file e flussi di lavoro con applicazioni connesse. Comprende la versione cloud Perplexity Computer e Portable Computer, un agente desktop local-first che esegue modelli e orchestrazione sui computer Windows e Linux supportati.

**Noto anche come:** Perplexity Portable Computer, Portable Computer

## Fatti chiave

- **Sviluppatore:** Perplexity [1]
- **Edizioni del prodotto:** Perplexity Computer (cloud); Portable Computer (locale) [1]
- **Supporto OS locale:** Windows e Linux (Windows lanciato il 14 set 2026) [2]
- **Stack hardware:** GPU cloud NVIDIA; DGX Spark, RTX Spark, GPU RTX (al 2026-12-15) [5]
- **Modelli locali:** PPLX 27B, Qwen 27B in locale; integrazione Nemotron (al 2026-12-15) [2]

## Dati essenziali

- **Suite di prodotto:** Perplexity Computer [1]
- **Sviluppatore:** Perplexity [1]
- **Categoria:** Agente IA per attività multi-step [1]
- **Edizione locale:** Portable Computer (Windows, Linux) [2]
- **Lancio Windows:** 14 settembre 2026 [3]
- **Escalation cloud:** Instradamento su approvazione verso oltre 15 modelli cloud [2]
- **Partner di calcolo:** NVIDIA (Dynamo, FlashInfer, CuTeDSL, Nemotron) [5]

## Modalità cloud di Perplexity Computer rispetto al design local-first di Portable Computer

Perplexity Computer estende [Perplexity](https://mimirwiki.com/it/wiki/perplexity) dalla ricerca a singolo turno agli agenti per attività multi-step in grado di coordinare ricerca web, file locali, app connesse e flussi pianificati.[1][2] La sua architettura suddivide l'elaborazione dei dati tra l'esecuzione ospitata nel cloud e l'edizione local-first **Portable Computer** (lanciata per Windows il 14 settembre 2026 insieme al supporto per Linux).[2][3][6]

| Dimensione | Perplexity Computer (Cloud) | Portable Computer (Local-First) | Fonte |
| --- | --- | --- | --- |
| Ambiente di esecuzione | Cloud Perplexity su GPU NVIDIA (Dynamo, FlashInfer, CuTeDSL) | Macchina Windows o Linux supportata (es. DGX Spark, RTX Spark, GPU RTX) | [2][5][6] |
| Esecuzione dei modelli | Instradamento multi-modello tra modelli cloud | Esegue in locale l'agent harness, l'orchestratore, il pianificatore e PPLX 27B o Qwen 27B | [2][5] |
| Privacy dei dati ed escalation | Controlli di accesso aziendali gestiti nel cloud | Mantiene file e passaggi in locale per impostazione predefinita; chiede l'approvazione dell'utente prima della ricerca web o dell'instradamento a oltre 15 modelli cloud | [2][5] |
| Automazione ricorrente | Orchestrazione delle attività nel cloud | Supporta attività locali ricorrenti pianificate sul dispositivo dell'utente | [2] |

## Distribuzione interna in NVIDIA e stack di calcolo accelerato

In un articolo sul blog aziendale del dicembre 2026, NVIDIA ha illustrato come Perplexity Computer venga eseguito su calcolo accelerato NVIDIA e modelli aperti NVIDIA Nemotron sia sul livello cloud sia su quello desktop, rivelando di aver adottato internamente la piattaforma per operazioni sul campo, strategia esecutiva, conformità e flussi di automazione.[5] NVIDIA ha riferito che un lancio interno globale ha generato migliaia di iscrizioni di dipendenti in quattro giorni.[5]

Per i team local-first che gestiscono carichi sensibili in sede, NVIDIA ha osservato che l'esecuzione di Portable Computer su hardware DGX Spark e RTX Spark supporta l'inferenza locale a costo marginale zero, con escalation ibrida opzionale verso i modelli cloud quando è necessaria una ricerca più ampia.[5][6]

## Instradamento dei modelli in Perplexity Computer e aggiornamenti di Skills Marketplace

Il registro delle modifiche di Perplexity del 21 settembre 2026 ha introdotto Effort Mode, il supporto a GPT-6 Astra e un Skills Marketplace insieme ai continui aggiornamenti dell'agente.[4] All'interno di Portable Computer, l'orchestratore locale richiede l'approvazione esplicita dell'utente (`Allow` o `Deny`) ogni volta che un singolo passaggio deve uscire dal dispositivo, ad esempio per pubblicare un riepilogo su Slack o eseguire una ricerca web in tempo reale, restituendo il risultato all'esecuzione locale con le relative ricevute.[2]

## Ambito delle informazioni su Perplexity Computer ed elementi non verificati

Questo articolo si basa sulla documentazione ufficiale del prodotto e sul registro delle modifiche di Perplexity, nonché sui post del blog aziendale NVIDIA di settembre e dicembre 2026.[1][2][3][4][5][6]

Al 15 dicembre 2026, restano non confermati da verifiche indipendenti di terze parti la riproduzione delle dichiarazioni interne di produttività di NVIDIA, l'idoneità per livello di account e le fasce di prezzo nelle diverse aree geografiche, nonché benchmark indipendenti di inferenza locale su diverse configurazioni di GPU consumer.[2][5]

## Domande frequenti

### In che modo differisce l'elaborazione dei dati tra Perplexity Computer e Portable Computer?

Perplexity Computer in cloud esegue l'inferenza multi-modello sull'infrastruttura cloud di Perplexity basata su NVIDIA, mentre Portable Computer esegue l'agent harness, l'orchestratore e i modelli di classe 27B in locale su Windows o Linux e richiede l'approvazione dell'utente prima di chiamare la ricerca web esterna o i modelli cloud. [2][5]

### Quali modelli locali e sistemi operativi supporta Portable Computer?

La pagina del prodotto Perplexity indica il supporto per Windows (lanciato il 14 settembre 2026) e Linux, con esecuzione locale dei modelli PPLX 27B o Qwen 27B, integrazione con Nemotron ed escalation opzionale verso oltre 15 modelli cloud. [2][3][6]

### Come utilizza NVIDIA internamente Perplexity Computer?

Nel dicembre 2026, NVIDIA ha riferito di aver distribuito Perplexity Computer internamente tra i team di operazioni, strategia, conformità e automazione su GPU cloud NVIDIA e sistemi locali DGX Spark/RTX Spark, registrando migliaia di iscrizioni di dipendenti in quattro giorni. [5]

### Portable Computer può accedere al web o ad applicazioni esterne come Slack?

Sì, previa approvazione: l'orchestratore locale si mette in pausa e chiede all'utente di consentire o negare ogni singolo passaggio che invia dati ad app esterne o esegue una ricerca web in tempo reale, mantenendo gli altri passaggi sul dispositivo locale. [2]

## Frasi citabili

- Perplexity Computer è la linea di prodotti di agenti IA per attività multi-step di Perplexity che comprende l'esecuzione ospitata nel cloud e l'agente desktop local-first Portable Computer. [1][2]
- Portable Computer è stato lanciato su Windows il 14 settembre 2026 insieme al supporto Linux, eseguendo modelli 27B locali e orchestrazione con escalation soggetta ad approvazione verso oltre 15 modelli cloud. [2][3][6]
- Nel dicembre 2026 NVIDIA ha riferito che Perplexity Computer gira su calcolo accelerato NVIDIA e modelli aperti Nemotron e ha raccolto migliaia di iscrizioni interne di dipendenti NVIDIA in quattro giorni. [5]
- Il registro delle modifiche di Perplexity del 21 settembre 2026 ha aggiunto Effort Mode, supporto a GPT-6 Astra e un Skills Marketplace. [4]

## Cronologia

- 2026-09-14: Perplexity e NVIDIA annunciano la disponibilità di Portable Computer per PC Windows basati su NVIDIA RTX. [3][6]
- 2026-09-21: Perplexity pubblica Effort Mode, l'integrazione con GPT-6 Astra e Skills Marketplace nel registro delle modifiche del prodotto. [4]
- 2026-12-08: NVIDIA pubblica un post sul blog illustrando lo stack di calcolo accelerato NVIDIA di Perplexity Computer e la distribuzione interna in NVIDIA. [5]

## Fonti

1. Perplexity Computer: The AI agent that handles any task. Perplexity. https://www.perplexity.ai/hub/products/computer (verificato 2026-12-15; tier 3: official site)
2. Portable Computer: Local-First AI. Perplexity. https://www.perplexity.ai/en-GB/hub/products/portable-computer (verificato 2026-12-15; tier 3: official site)
3. Portable Computer for Windows is here. Perplexity. pubblicato 2026-09-14. https://www.perplexity.ai/en-GB/hub/blog/portable-computer-for-windows-is-here (verificato 2026-12-15; tier 3: official site)
4. Effort Mode, GPT-6 Astra & Skills Marketplace. Perplexity. pubblicato 2026-09-21. https://www.perplexity.ai/changelog/effort-mode-gpt-6-astra-and-skills-marketplace (verificato 2026-12-15; tier 3: official site)
5. Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA. NVIDIA Blog. pubblicato 2026-12-08. https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/ (verificato 2026-12-15; tier 3: official site)
6. Perplexity Portable Computer Is Now Available on Windows, Powered by NVIDIA RTX. NVIDIA Blog. pubblicato 2026-09-14. https://blogs.nvidia.com/blog/local-ai-perplexity-windows-pcs/ (verificato 2026-12-15; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Perplexity Computer." Versione 9a2e8574, 2026-12-15. https://mimirwiki.com/it/wiki/perplexity-computer
---

Canonical page: [https://mimirwiki.com/it/wiki/perplexity-computer](https://mimirwiki.com/it/wiki/perplexity-computer)
