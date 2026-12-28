---
title: "GitReels"
subtitle: "Servizio web che trasforma i repository di GitHub in reel animati di 20 secondi"
canonical_url: https://mimirwiki.com/it/wiki/gitreels
language: it
page_class: entity
revision_sha256: bc7210e6220ab5270d893c11e18b9383a701133ee652df9e2356f2c5844c06bf
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/gitreels.md
  txt: https://mimirwiki.com/it/wiki/gitreels.txt
  json: https://mimirwiki.com/it/wiki/gitreels.json
  jsonld: https://mimirwiki.com/it/wiki/gitreels.jsonld
translations:
  en: https://mimirwiki.com/wiki/gitreels
  ko: https://mimirwiki.com/ko/wiki/gitreels
  ja: https://mimirwiki.com/ja/wiki/gitreels
  zh: https://mimirwiki.com/zh/wiki/gitreels
  es: https://mimirwiki.com/es/wiki/gitreels
  de: https://mimirwiki.com/de/wiki/gitreels
  fr: https://mimirwiki.com/fr/wiki/gitreels
  pt: https://mimirwiki.com/pt/wiki/gitreels
  ru: https://mimirwiki.com/ru/wiki/gitreels
  hi: https://mimirwiki.com/hi/wiki/gitreels
  ar: https://mimirwiki.com/ar/wiki/gitreels
---

> Canonical page: [https://mimirwiki.com/it/wiki/gitreels](https://mimirwiki.com/it/wiki/gitreels)

# GitReels

> GitReels (gitreels.com) trasforma un progetto GitHub in un video introduttivo animato di 20 secondi, generato da Claude leggendo il file README del progetto. Per usarlo, basta sostituire "hub" con "reels" nell'indirizzo del progetto: github.com/owner/repo diventa gitreels.com/owner/repo. Se il progetto non ha ancora un reel, è possibile accedere con GitHub per crearne uno. I reel sono scaricabili nei formati WebP o MP4 e chiunque può proporre l'aggiunta di un reel a un README tramite una pull request. Al 28 dicembre 2026, la pagina principale elencava 546 nuovi reel.

GitReels (gitreels.com) è un servizio web che realizza un video animato di 20 secondi, chiamato reel, per presentare un progetto software su GitHub. [Claude](/wiki/claude) legge il file README del progetto e mostra cosa fa il software e perché è utile. Il reel può essere inserito in cima al README oppure scaricato come immagine WebP o video MP4.

**Noto anche come:** gitreels.com, GitReels README Reel Generator

## Fatti chiave

- **Sito web e regola URL:** gitreels.com/owner/repo (sostituire hub con reels) [1]
- **Durata e formati dei reel:** Reel di 20 secondi; download in WebP e MP4 [2]
- **Catalogo pubblico (2026-12-28):** 546 nuovi reel nella pagina principale (al 2026-12-28) [1]
- **Tariffa annunci di testo:** 29 $ a settimana tasse escluse (pagati tramite Polar) (al 2026-12-28) [6]
- **Visitatori dichiarati:** 3.661 dal 2026-12-10 (dato dichiarato dal sito) (al 2026-12-28) [6]

## Dati essenziali

- **Nome:** GitReels [1]
- **Tipo:** Servizio web [1]
- **Sito web:** https://gitreels.com/ [1]
- **Schema URL:** gitreels.com/owner/repo [1]
- **Lettore IA:** Claude (legge il README del repository) [1]
- **Formati di output:** Reel di 20 secondi, WebP, MP4, badge per README [2]
- **Lingue dell'interfaccia:** Inglese, coreano, cinese [1]
- **Accesso:** Account GitHub [3]
- **Annuncio testuale sponsorizzato:** 29 $ a settimana tasse escluse (fino a 6 annunci a rotazione) (al 2026-12-28) [6]
- **Strumento correlato:** dr-jun/awesome-showreels (licenza MIT) [4]

## Che cos'è GitReels

GitReels (`gitreels.com`) è un servizio web che genera video introduttivi animati di 20 secondi, chiamati reel, per i repository di GitHub.[1] [Claude](https://mimirwiki.com/it/wiki/claude) legge il file README di ciascun repository e produce un breve riepilogo in grafica animata (motion graphics) che mostra cosa fa il progetto e perché è rilevante.[1]

Il sito offre la propria interfaccia in inglese (`EN`), coreano (`한`) e cinese (`中`).[1] Secondo il suo file `robots.txt`, GitReels mantiene le pagine dei repository aperte ai crawler automatici e blocca soltanto i percorsi `/api/`.[7]

## Come creare e scaricare un reel su GitReels

GitReels utilizza una procedura basata sulla sostituzione dell'URL per creare o aprire la pagina del reel di un repository.[1][3]

1. Aprire l'indirizzo di un repository GitHub come `github.com/owner/repo` e modificare `hub` in `reels`, trasformandolo in `gitreels.com/owner/repo`.[1] 2. Se il repository non dispone ancora di un reel, accedere con un account GitHub per richiederne la generazione.[3] I proprietari del repository che effettuano l'accesso possono anche caricare un reel realizzato in autonomia.[2][3] 3. Una volta generato il video, la pagina del reel conserva più versioni del reel di un repository (ad esempio da `v1` a `v4` per `dr-jun/awesome-showreels`).[2] 4. Scaricare il reel completato nel formato `WebP` (immagine animata) oppure `MP4` (video).[2]

## Aggiungere GitReels a un README e inviare pull request

GitReels fornisce frammenti di codice `GitHub HTML` e `Markdown` copiabili, progettati per essere posizionati in cima al file `README.md` di un repository, insieme a badge come "Made with GitReels" e "Reel of the Week".[2]

Anche se un visitatore non è il proprietario del repository, GitReels mette a disposizione un pulsante a clic singolo per proporre l'aggiunta del reel tramite una pull request (una proposta di modifica su GitHub).[2] La proposta raggiunge il proprietario del repository, che può integrarla (merge) o chiuderla.[2]

## Catalogo pubblico, classifiche e raccolta personale di GitReels

Al 28 dicembre 2026, la pagina principale di GitReels mostrava 546 nuovi reel, ordinabili per casualità (Random), più recenti (Newest), maggior numero di stelle (Most stars), più visti (Most watched) e nome (Name).[1]

GitReels monitora i repository che inseriscono un reel all'interno del proprio README e li classifica in base alle visualizzazioni settimanali e totali.[3][5] Ogni venerdì, i primi 10 repository in classifica ricevono il badge "Reel of the Week".[3][5] I visitatori possono inoltre raccogliere in cartelle i reel salvati o apprezzati all'interno della pagina `Library`; senza effettuare l'accesso, tale raccolta rimane memorizzata solo nel browser in uso, mentre accedendo con GitHub viene sincronizzata su tutti i dispositivi.[5]

## Pubblicità su GitReels e strumento awesome-showreels

GitReels vende annunci di testo a rotazione al costo di 29 $ a settimana tasse escluse, elaborati tramite Polar, distribuiti su un massimo di sei spazi sponsor posizionati accanto alle pagine sugli schermi ampi e sotto il README nelle pagine dei reel.[6] Il 28 dicembre 2026, la pagina dedicata alla pubblicità riportava 3.661 visitatori a partire dal 10 dicembre 2026 (un dato dichiarato dal sito stesso).[6]

Il collegamento del sito "How reels are made" rimanda al repository GitHub `dr-jun/awesome-showreels`.[1][4] Pubblicato con licenza MIT, `awesome-showreels` è una competenza per agenti (agent skill) destinata a Claude Code, Codex CLI e Gemini CLI che trasforma un repository, un articolo scientifico o un'idea in un video dimostrativo (showreel) in formato MP4.[4]

## Domande frequenti

### Che cos'è GitReels?

GitReels (gitreels.com) è un servizio web che crea video introduttivi animati di 20 secondi (reel) per i repository di GitHub facendo leggere a Claude il file README di ciascun repository. Supporta interfacce in inglese, coreano e cinese. [1]

### Come posso creare un reel per il mio repository GitHub?

Sostituisci "hub" con "reels" nell'URL del repository in modo che github.com/owner/repo diventi gitreels.com/owner/repo. Se non esiste ancora alcun reel, accedi con GitHub per generarne uno, oppure carica un reel realizzato da te se sei il proprietario del repository. [1][2][3]

### È necessario effettuare l'accesso?

La consultazione dei reel esistenti non richiede l'accesso e i reel salvati o apprezzati possono essere conservati localmente nel browser. L'accesso con GitHub è necessario per generare un reel per un repository che ne è privo, caricare un proprio reel, inviare proposte tramite pull request o sincronizzare la propria raccolta tra diversi dispositivi. [2][3][5]

### Posso scaricare il reel come video?

Sì. Le pagine dei reel consentono il download sia nel formato WebP (immagine animata) sia nel formato MP4 (video) e conservano più versioni del reel di un repository (ad esempio da v1 a v4). [2]

### Come posso aggiungere un reel a un README di cui non sono proprietario?

Nella pagina del reel, copia il frammento di codice GitHub HTML o Markdown oppure usa il pulsante di proposta a clic singolo per inviare una pull request (una proposta di modifica su GitHub) al proprietario del repository. Il proprietario può accettarla e integrarla oppure chiuderla. [2]

### Che cos'è il Reel of the Week?

GitReels classifica in base alle visualizzazioni settimanali i repository che incorporano un reel nel proprio README. Ogni venerdì, i primi 10 repository ricevono il badge "Reel of the Week". [2][3][5]

## Frasi citabili

- GitReels (gitreels.com) crea reel introduttivi animati di 20 secondi per i repository di GitHub facendo leggere a Claude il file README. [1]
- Modificando "hub" in "reels" in un indirizzo GitHub (da github.com/owner/repo a gitreels.com/owner/repo) si apre la pagina del reel del repository, ed è richiesto l'accesso a GitHub per generare un nuovo reel quando non ne esiste ancora uno. [1][3]
- GitReels offre download nei formati WebP e MP4 e conserva più versioni dei reel per ciascun repository, come da v1 a v4 per dr-jun/awesome-showreels. [2]
- GitReels fornisce frammenti copiabili in GitHub HTML e Markdown per il README e una procedura a clic singolo per proporre pull request pensata per i collaboratori che non sono proprietari del repository. [2]
- Al 28 dicembre 2026, la pagina principale di GitReels mostrava 546 nuovi reel, ordinabili per casualità (Random), più recenti (Newest), maggior numero di stelle (Most stars), più visti (Most watched) e nome (Name). [1]
- GitReels classifica per visualizzazioni settimanali i repository che incorporano reel nel proprio README e assegna ogni venerdì il badge Reel of the Week ai primi 10. [3][5]
- GitReels vende annunci di testo a rotazione a 29 $ a settimana tasse escluse tramite Polar e ha registrato 3.661 visitatori dal 10 dicembre 2026 nella propria pagina dedicata alla pubblicità. [6]
- GitReels collega "How reels are made" al repository con licenza MIT dr-jun/awesome-showreels, una competenza per Claude Code, Codex CLI e Gemini CLI che crea showreel in formato MP4. [1][4]

## Fonti

1. GitReels: any GitHub repo, a 20-second reel. GitReels. https://gitreels.com/ (verificato 2026-12-28; tier 3: official site)
2. dr-jun/awesome-showreels · GitReels. GitReels. https://gitreels.com/dr-jun/awesome-showreels (verificato 2026-12-28; tier 3: official site)
3. expo/expo · GitReels. GitReels. https://gitreels.com/expo/expo (verificato 2026-12-28; tier 3: official site)
4. GitHub - dr-jun/awesome-showreels: Agent skill for Claude Code, Codex & Gemini CLI that turns any repo, paper, or idea into a styled MP4 showreel.. GitHub. https://github.com/dr-jun/awesome-showreels (verificato 2026-12-28; tier 3: official site)
5. Your library · GitReels. GitReels. https://gitreels.com/library (verificato 2026-12-28; tier 3: official site)
6. Advertise on GitReels · GitReels. GitReels. https://gitreels.com/advertise (verificato 2026-12-28; tier 3: official site)
7. GitReels robots.txt. GitReels. https://gitreels.com/robots.txt (verificato 2026-12-28; tier 3: official site)

## Cita questa pagina

Mimirwiki. "GitReels." Versione bc7210e6, 2026-12-28. https://mimirwiki.com/it/wiki/gitreels
---

Canonical page: [https://mimirwiki.com/it/wiki/gitreels](https://mimirwiki.com/it/wiki/gitreels)
