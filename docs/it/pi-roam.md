---
title: "Pi Roam"
subtitle: "Piattaforma multigiocatore open source sperimentale per agenti IA sviluppata da Earendil"
canonical_url: https://mimirwiki.com/it/wiki/pi-roam
language: it
page_class: entity
revision_sha256: a93b75c1e0f15e92fbbb4d0a4e55e07b87076580346692729ed02ae38885cc86
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/it/wiki/pi-roam.md
  txt: https://mimirwiki.com/it/wiki/pi-roam.txt
  json: https://mimirwiki.com/it/wiki/pi-roam.json
  jsonld: https://mimirwiki.com/it/wiki/pi-roam.jsonld
translations:
  en: https://mimirwiki.com/wiki/pi-roam
  ko: https://mimirwiki.com/ko/wiki/pi-roam
  ja: https://mimirwiki.com/ja/wiki/pi-roam
  zh: https://mimirwiki.com/zh/wiki/pi-roam
  es: https://mimirwiki.com/es/wiki/pi-roam
  de: https://mimirwiki.com/de/wiki/pi-roam
  fr: https://mimirwiki.com/fr/wiki/pi-roam
  pt: https://mimirwiki.com/pt/wiki/pi-roam
  ru: https://mimirwiki.com/ru/wiki/pi-roam
  hi: https://mimirwiki.com/hi/wiki/pi-roam
  ar: https://mimirwiki.com/ar/wiki/pi-roam
---

> Canonical page: [https://mimirwiki.com/it/wiki/pi-roam](https://mimirwiki.com/it/wiki/pi-roam)

# Pi Roam

> Pi Roam è una piattaforma multigiocatore open source sperimentale per agenti IA rilasciata in public alpha il 21 dicembre 2026 da Earendil Inc., distinta sia dal toolkit sottostante Pi sia dalla stessa Earendil. Ospitata autonomamente (self-hosted) su hardware controllato dall'utente e accessibile via browser, consente ai team di condividere sessioni e plugin creati dagli agenti, sebbene la documentazione ufficiale precisi che non si tratta di un sistema operativo convenzionale e che nella versione alpha non dispone di sandboxing.

Pi Roam è uno spazio di lavoro e una piattaforma open source in versione alfa pubblica, rilasciati il 2026-12-21 dalla società di pubblico beneficio con sede a Vienna Earendil Inc. per eseguire, estendere e condividere agenti di IA tra più partecipanti e dispositivi. La documentazione ufficiale descrive Pi Roam come un "sistema operativo e piattaforma agentica sperimentale", il che significa che si tratta di un ambiente server e di plugin auto-ospitato e accessibile tramite browser, piuttosto che di un sistema operativo con kernel per uso generico. Pi Roam si basa su Pi, l'infrastruttura minimale open source per agenti di IA creata da Mario Zechner, nonché sul runtime Pi Durable e sul sistema Chord.

**Noto anche come:** Earendil Pi Roam, Pi agentic OS, @earendil-works/pi-roam

## Fatti chiave

- **Rilascio della public alpha:** 2026-12-21 [3]
- **Sviluppatore e sede:** Earendil Inc. (Public Benefit Corporation, Vienna) [1]
- **Finanziamento seed:** 25 milioni di dollari (USV, Accel, Balderton) [1]
- **Repository e licenza:** Monorepo earendil-works/pi (apps/roam), Licenza MIT (al 2026-12-24) [7]
- **Download settimanali di Pi Durable (dichiarazione del CEO):** 2,4 milioni a settimana (al 2026-12-21) [1]

## Dati essenziali

- **Prodotto:** Pi Roam (pacchetto @earendil-works/pi-roam) [7]
- **Stato:** Public alpha (sistema operativo e piattaforma agentica sperimentale) (al 2026-12-24) [4]
- **Data di rilascio:** 2026-12-21 [3]
- **Sviluppatore:** Earendil Inc. (Vienna, Public Benefit Corporation) [1]
- **Dirigenza:** Colin Daymond Hanna (CEO, cofondatore); Armin Ronacher (cofondatore); Mario Zechner (creatore di Pi) [1]
- **Base tecnologica:** Pi, Pi Durable e Chord [3]
- **Licenza (GitHub):** Licenza MIT nella radice del repository earendil-works/pi (nessun file LICENSE separato in apps/roam) (al 2026-12-24) [7]
- **Stelle su GitHub (earendil-works/pi):** 129.349 (16.803 fork) (al 2026-12-24) [7]
- **Servizio opzionale a pagamento:** Radius (inferenza a pagamento e rete Roaming; Roaming gratuito durante l'alpha) [2]

## Distinzione tra Pi, Pi Roam ed Earendil

Pi Roam, Pi ed Earendil indicano tre elementi distinti dello stesso ecosistema che non vanno confusi tra loro.[3][4]

| Entità | Categoria | Ruolo | Riferimento |
| --- | --- | --- | --- |
| Earendil Inc. | Azienda | Public Benefit Corporation con sede a Vienna fondata nel 2025 da Armin Ronacher e Colin Daymond Hanna | [1][2] |
| Pi (`earendil-works/pi`) | Toolkit open source e CLI | Harness minimale e indipendente dal modello per agenti IA creato da Mario Zechner, che comprende Pi AI, Pi Durable e Pi CLI | [3][5][7] |
| Pi Roam (`apps/roam`) | Piattaforma sperimentale | Ambiente multigiocatore self-hosted accessibile via browser rilasciato in public alpha il 2026-12-21 su Pi Durable e Chord | [3][4] |
| Radius | Servizio opzionale a pagamento | Servizio commerciale di Earendil che fornisce inferenza dei modelli e connettività Roaming tra dispositivi | [1][5] |

Il 21 dicembre 2026 Earendil ha annunciato un round di finanziamento seed da 25 milioni di dollari guidato da Union Square Ventures (Fred Wilson), Accel (Daniel Levine) e Balderton Capital (Daniel Waterhouse).[1][2] Tra i business angel citati dalla stampa figurano Peter Steinberger (creatore di OpenClaw), Tobi Lütke e Cal Henderson.[1][2] Secondo TechCrunch e BeantownMV, il creatore di Pi Mario Zechner è entrato in Earendil nell'aprile 2026, portando Pi nell'azienda in qualità di azionista di rilievo.[1][2]

## Come funziona Pi Roam

La documentazione ufficiale di Earendil definisce Pi Roam come un "sistema operativo e piattaforma agentica sperimentale", e non come un sistema operativo convenzionale destinato a sostituire Windows, macOS o Linux.[4] Ogni utente esegue il proprio server (chiamato Pi) su hardware sotto il proprio controllo, conservando conversazioni, documenti e credenziali in locale anziché su un cloud di terze parti.[3][4] Applicazioni desktop leggere e browser mobili o desktop si connettono a tale server tramite protocolli web aperti, e gli ospiti invitati possono aprire i link delle sessioni condivise in un browser senza dover creare un account.[2][3]

In Pi Roam, quasi tutto ciò che va oltre una base minimale è strutturato come plugin, inclusi l'app integrata Coding, le tipologie di documenti, gli strumenti per gli agenti, le macchine e i fornitori di modelli.[3][4] I plugin sono cartelle contenenti un manifesto `plugin.json` e del codice, installabili tramite `pi-roam plugin install` da pacchetti npm, repository git o directory locali; inoltre, gli agenti con accesso alla macchina host possono creare o modificare i plugin in tempo reale all'interno di una sessione.[3][4] Earendil cita esempi di utilizzo collaborativo quali un bot interno per lo smistamento delle segnalazioni (issue triage), un editor condiviso temporaneo di glifi per la modifica di font, la collaborazione web front-end e un gioco basato su browser aggiornato tramite prompt.[1]

L'accesso all'interno di Pi Roam è organizzato in spazi di lavoro annidati (`Global`, spazi di lavoro di progetto e `sessions`) che contengono elementi definiti dai plugin (`things`).[4] Persone, gruppi e agenti di sessione ricevono ruoli (`Viewer`, `Participant`, `Editor`, `Admin` o `None`) che regolano permessi quali lettura (Read), scrittura (Write) o utilizzo (Use) all'interno di uno spazio.[4] Pi Roam non sostituisce la Pi CLI, ed Earendil precisa che i due prodotti non hanno ancora una corrispondenza identica tra loro.[3]

## Licenze e modello di business per Pi e Pi Roam

Su GitHub, alla data del 24 dicembre 2026, Pi Roam non dispone di un repository autonomo; il suo codice sorgente risiede nella directory `apps/roam` del monorepo `earendil-works/pi` (versione `1.11.0` in `apps/roam/package.json`).[7] Il file `LICENSE` nella radice di `earendil-works/pi` è la Licenza MIT (`Copyright (c) 2026 Earendil Inc.`), mentre `apps/roam` non contiene un file `LICENSE` separato né dichiara un campo `license` distinto nel proprio `package.json`.[7] Al 24 dicembre 2026, il repository `earendil-works/pi` contava 129.349 stelle su GitHub e 16.803 fork.[7]

Pi e Pi Roam possono essere scaricati e ospitati autonomamente in modo gratuito senza abbonamento, mentre Earendil gestisce Radius come servizio infrastrutturale opzionale a pagamento.[2][5] Radius offre inferenza su più modelli tramite un unico account e fornisce il livello di rete Roaming per raggiungere da remoto un server Pi Roam self-hosted da altri dispositivi o condividere link all'esterno.[2][5] BeantownMV ha riferito che Roaming è gratuito durante la public alpha e che il CEO Colin Daymond Hanna prevede di aggiungere in seguito backup, archiviazione e calcolo remoto, mantenendo comunque Pi Roam funzionante anche senza Radius.[2] Su TechCrunch, Hanna ha inoltre dichiarato che Pi Durable, rilasciato nell'ottobre 2026 per agenti a lunga esecuzione con ripristino da crash, viene scaricato 2,4 milioni di volte a settimana; tale dato sui download è una dichiarazione riferita dal CEO priva di verifica indipendente citata nell'articolo.[1]

## Ricerche e benchmark di valutazione dell'harness Pi

Due valutazioni esterne pubblicate nel 2026 hanno esaminato l'harness sottostante Pi (non la piattaforma multigiocatore Pi Roam rilasciata il 21 dicembre 2026):[8][9]

- **Benchmark interno di Databricks (2026-07-08):** Databricks ha realizzato un benchmark interno di programmazione a partire da pull request scritte da esseri umani e integrate nella propria base di codice multimilionaria in Python, Go, TypeScript, Scala e Rust, valutando i completamenti tramite test riservati (held-out tests) anziché con un giudice LLM.[9] Databricks ha riferito che l'esecuzione dello stesso modello con il medesimo impegno di ragionamento (thinking effort) su harness diversi (`Claude Code`/`Codex` rispetto a `Pi`) ha prodotto in alcuni casi differenze di costo per attività superiori a 2× a parità di qualità simile, osservando che Pi inviava circa 3× meno contesto per turno.[9]
- **Preprint HarnessTax (`arXiv:2612.05657`, 2026-12-03):** I ricercatori Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, Ion Stoica e Matei Zaharia hanno valutato otto modelli in tre harness (Claude Code, Codex e Pi) su quattro benchmark (SWE-bench Lite, Terminal-Bench 2.0, Terminal-Bench 4.0 e Terminal-Bench Science 0.1).[8] In questo preprint non sottoposto a revisione paritaria, Claude Code è costato 2,1× rispetto a Pi nell'esecuzione di Claude Fable 5 su Terminal-Bench 4.0, senza alcun divario statisticamente rilevabile nel tasso di successo; gli autori hanno attribuito gran parte del costo aggiuntivo ai prompt di sistema, alle definizioni di strumenti inutilizzati e al contesto accumulato reinviato a ogni chiamata del modello.[8]

TechCrunch ha inoltre riferito che aziende quali DeepSeek, Cloudflare, Vercel e Hugging Face sviluppano su Pi, mentre Microsoft, Salesforce, Nvidia e Adobe lo hanno integrato.[1] Questi risultati dei benchmark si applicano a carichi di lavoro di programmazione a singolo utente sull'harness Pi e non misurano le prestazioni del server multiutente di Pi Roam.[8][9]

## Limitazioni della public alpha di Pi Roam

Earendil elenca diverse limitazioni nella versione public alpha di Pi Roam rilasciata il 21 dicembre 2026:[2][3]

- **Assenza di sandboxing degli agenti:** Gli agenti vengono attualmente eseguiti con pieno accesso alla macchina host (modalità descritta da Earendil come "yolo mode"). I ruoli (`Viewer`, `Participant`, `Editor`, `Admin`) limitano ciò a cui utenti e agenti possono accedere all'interno di Pi Roam, non ciò che un agente può eseguire in una shell sulla macchina host.[3][4]
- **Divari tra piattaforme:** La build desktop per Windows è sperimentale ed è indietro rispetto a macOS, e non esiste ancora un'app desktop per Linux, sebbene l'applicazione web funzioni su browser desktop e mobili.[3]
- **Funzionalità mancanti e parità con il terminale:** Pi Roam non include ancora backup integrati o attività pianificate, e non eguaglia ancora l'interfaccia da terminale della Pi CLI.[3]

Al 24 dicembre 2026 non sono stati confermati i prezzi commerciali per le future funzionalità di Radius (backup, archiviazione, calcolo remoto), le certificazioni di sicurezza aziendali e benchmark indipendenti relativi allo stesso Pi Roam.[2]

## Domande frequenti

### Pi Roam è un sistema operativo convenzionale?

No. La documentazione ufficiale definisce Pi Roam un "sistema operativo e piattaforma agentica sperimentale". Si tratta di un ambiente server e di plugin self-hosted accessibile via browser, costruito su Pi Durable e Chord, piuttosto che di un sistema operativo basato su kernel destinato a sostituire Windows, macOS o Linux. [3][4]

### Qual è la relazione tra Pi, Pi Roam ed Earendil?

Earendil Inc. è la società di pubblico beneficio (Public Benefit Corporation) con sede a Vienna alla base dell'ecosistema. Pi è il toolkit minimale open source per agenti IA e relativa CLI creato da Mario Zechner (entrato in Earendil nell'aprile 2026). Pi Roam è una piattaforma multigiocatore separata in public alpha, rilasciata il 21 dicembre 2026 su Pi Durable e Chord. [1][3]

### Pi Roam ha un proprio repository GitHub e una propria licenza?

Al 24 dicembre 2026, Pi Roam si trova all'interno della directory `apps/roam` del monorepo `earendil-works/pi` anziché in un repository autonomo. La radice del repository adotta la Licenza MIT (`Copyright (c) 2026 Earendil Inc.`), mentre `apps/roam` non presenta un file `LICENSE` separato. [7]

### Che cosa hanno testato effettivamente gli studi HarnessTax e Databricks?

Entrambi gli studi hanno testato l'harness sottostante Pi e non Pi Roam. L'8 luglio 2026 Databricks ha segnalato differenze di costo per attività superiori a 2× in alcuni casi di benchmark interni su pull request tra Claude Code/Codex e Pi utilizzando lo stesso modello e lo stesso livello di impegno. Il preprint HarnessTax del 3 dicembre 2026 (`arXiv:2612.05657`) ha rilevato che Claude Code costava 2,1× rispetto a Pi con Claude Fable 5 su Terminal-Bench 4.0, senza alcun divario statisticamente rilevabile nel tasso di successo. [8][9]

### Pi Roam dispone di sandboxing nella public alpha?

No. Earendil dichiara che nella versione alpha del 21 dicembre 2026 gli agenti operano con pieno accesso alla macchina host senza sandboxing. I ruoli all'interno di Pi Roam regolano l'accesso agli oggetti dello spazio di lavoro, non ciò che un agente può eseguire in una shell della macchina host. [2][3]

## Frasi citabili

- Il 21 dicembre 2026 Earendil Inc., società di pubblico beneficio con sede a Vienna, ha rilasciato Pi Roam in public alpha insieme a un round seed da 25 milioni di dollari guidato da USV, Accel e Balderton. [1][3]
- La documentazione ufficiale descrive Pi Roam come un "sistema operativo e piattaforma agentica sperimentale" che funziona come un server self-hosted accessibile tramite browser web. [4]
- Il creatore di Pi Mario Zechner è entrato in Earendil nell'aprile 2026, mentre Armin Ronacher è cofondatore e Colin Daymond Hanna è CEO. [1][2]
- Il CEO di Earendil Colin Daymond Hanna ha dichiarato a TechCrunch che Pi Durable viene scaricato 2,4 milioni di volte a settimana. [1]
- Il codice sorgente di Pi Roam risiede in `apps/roam` all'interno del repository GitHub `earendil-works/pi`, che utilizza la Licenza MIT nella propria directory principale. [7]
- Nel preprint HarnessTax del 3 dicembre 2026 (`arXiv:2612.05657`), Claude Code è costato 2,1× rispetto a Pi eseguendo Claude Fable 5 su Terminal-Bench 4.0, senza alcuna differenza statisticamente rilevabile nel tasso di successo. [8]

## Cronologia

- 2025-08-09: Viene creato il repository GitHub `earendil-works/pi`. [7]
- 2026-04: Mario Zechner, creatore di Pi, entra in Earendil portando con sé Pi. [1][2]
- 2026-07-08: Databricks pubblica il proprio benchmark interno sugli agenti di programmazione confrontando diversi harness, tra cui Pi, Claude Code e Codex. [9]
- 2026-12-03: I ricercatori presentano il preprint HarnessTax (`arXiv:2612.05657`) che confronta Claude Code, Codex e Pi su quattro benchmark. [8]
- 2026-12-21: Earendil rilascia Pi Roam in public alpha e annuncia un round di finanziamento seed da 25 milioni di dollari. [1][3]

## Fonti

1. Earendil releases Pi Roam, an open source agentic operating system. TechCrunch. pubblicato 2026-12-21. https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/ (verificato 2026-12-24; tier 2: academic or news)
2. Earendil raises $25 million seed and opens Pi Roam to public testing. Seed Stories (Beantown Media Ventures). pubblicato 2026-12-21. https://beantownmv.com/earendil-25m-seed-pi-roam/ (verificato 2026-12-24; tier 2: academic or news)
3. Pi Goes Roaming | Earendil. Earendil. pubblicato 2026-12-21. https://earendil.com/posts/pi-roam/ (verificato 2026-12-24; tier 3: official site)
4. Pi Roam · Pi · Earendil Docs. Earendil. pubblicato 2026-12-21. https://docs.earendil.com/pi/latest/roam (verificato 2026-12-24; tier 3: official site)
5. Pi: the agent harness that's yours. Earendil. https://pi.dev/ (verificato 2026-12-24; tier 3: official site)
6. Pi Roam: craft anything, with anyone, anywhere. Earendil. https://pi.dev/roam (verificato 2026-12-24; tier 3: official site)
7. GitHub - earendil-works/pi. GitHub / Earendil. https://github.com/earendil-works/pi (verificato 2026-12-24; tier 3: official site)
8. HarnessTax: How Much Does the Harness Matter for Coding Agents?. arXiv. pubblicato 2026-12-03. https://arxiv.org/abs/2612.05657 (verificato 2026-12-24; tier 2: academic or news)
9. Benchmarking Coding Agents on Databricks' Multi-Million Line Codebase. Databricks. pubblicato 2026-07-08. https://www.databricks.com/blog/benchmarking-coding-agents-databricks-multi-million-line-codebase (verificato 2026-12-24; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Pi Roam." Versione a93b75c1, 2026-12-24. https://mimirwiki.com/it/wiki/pi-roam
---

Canonical page: [https://mimirwiki.com/it/wiki/pi-roam](https://mimirwiki.com/it/wiki/pi-roam)
