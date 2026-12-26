---
title: "Freenet (Freenet 1.0)"
subtitle: "Piattaforma web peer-to-peer decentralizzata basata su Rust, rilasciata come v1.0.0 il 25 dicembre 2026 e distinta dal progetto legacy in Java Hyphanet"
canonical_url: https://mimirwiki.com/it/wiki/freenet
language: it
page_class: entity
revision_sha256: 7acda151c11eab088b8f54e740297f190434258b4723a36ccf6e544279cbb059
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/freenet.md
  txt: https://mimirwiki.com/it/wiki/freenet.txt
  json: https://mimirwiki.com/it/wiki/freenet.json
  jsonld: https://mimirwiki.com/it/wiki/freenet.jsonld
translations:
  en: https://mimirwiki.com/wiki/freenet
  ko: https://mimirwiki.com/ko/wiki/freenet
  ja: https://mimirwiki.com/ja/wiki/freenet
  zh: https://mimirwiki.com/zh/wiki/freenet
  es: https://mimirwiki.com/es/wiki/freenet
  de: https://mimirwiki.com/de/wiki/freenet
  fr: https://mimirwiki.com/fr/wiki/freenet
  pt: https://mimirwiki.com/pt/wiki/freenet
  ru: https://mimirwiki.com/ru/wiki/freenet
  hi: https://mimirwiki.com/hi/wiki/freenet
  ar: https://mimirwiki.com/ar/wiki/freenet
---

> Canonical page: [https://mimirwiki.com/it/wiki/freenet](https://mimirwiki.com/it/wiki/freenet)

# Freenet (Freenet 1.0)

> Rilasciata il 25 dicembre 2026 (freenet-core v1.0.0), Freenet 1.0 consente ai nodi gestiti dagli utenti di condividere larghezza di banda, archiviazione e potenza di calcolo per ospitare applicazioni dinamiche accessibili via browser senza server centralizzati. Le app dell'ecosistema presenti al lancio includono River (chat di gruppo), Atlas (directory con oltre 180 app e pubblicazioni), Delta, freenet-git, Fora, Freebird e FreeHole. A differenza di Hyphanet (la Freenet originale), la nuova architettura in Rust non garantisce un forte anonimato a livello di rete. I gateway web come river.freenet.org e atlas.freenet.org avvertono che le chiavi ospitate sono salvate cifrate sul server gateway, mentre la privacy completa richiede un nodo locale. Audit di sicurezza indipendenti e benchmark su larga scala restano non confermati.

Freenet (v1.0.0, repository principale freenet/freenet-core) è una piattaforma peer-to-peer decentralizzata basata su Rust e distribuita con licenza AGPL, lanciata il 25 dicembre 2026 da Ian Clarke come alternativa senza server al World Wide Web per applicazioni in tempo reale. Sostituisce il precedente nome in codice Locutus ed è separata dall'originale archivio dati anonimo del 1999 basato su Java, che prosegue in modo indipendente con il nome Hyphanet.

**Noto anche come:** Freenet 1.0, freenet-core, Locutus

## Fatti chiave

- **Ultima versione:** v1.0.0 (25 dicembre 2026, fine della fase alpha) [6]
- **Linguaggio e licenza:** Rust / AGPLv3 (le app su Freenet non sono vincolate alla licenza AGPL) [1]
- **Diffusione su GitHub:** 3.229 stelle, 205 fork, 44 watcher (al 26 dicembre 2026) (al 2026-12-26) [5]
- **App principali:** River, Atlas (>180 elencate), Delta, freenet-git [3]
- **Separazione dal progetto legacy:** La Freenet originale in Java del 1999 è stata rinominata Hyphanet nel 2023 [10]
- **Piattaforme:** Windows, macOS, Linux, Docker, Nix (nessuna app mobile al momento) [6]

## Dati essenziali

- **Fondatore:** Ian Clarke (Freenet Project Inc., organizzazione non profit 501(c)(3)) [3]
- **Repository principale:** github.com/freenet/freenet-core [5]
- **Precedente nome in codice:** Locutus (fino al 2023) [1]
- **Licenza principale:** GNU Affero General Public License (AGPLv3) [1]
- **Rilascio v1.0.0:** 25 dicembre 2026 (15:58 UTC) [6]
- **Controparte legacy:** Hyphanet (Freenet originale basata su Java) [10]
- **Client supportati:** Browser web o app native tramite API di Freenet [3]
- **Supporto mobile:** Non ancora disponibile (alla v1.0.0) [6]

## Lancio di Freenet 1.0 e architettura peer-to-peer senza server

Il **25 dicembre 2026**, il fondatore Ian Clarke ha annunciato il rilascio di **Freenet 1.0** (`freenet/freenet-core` `v1.0.0`, concludendo la fase alpha dopo un anno di test sulla rete attiva).[3][6] Ricostruita in **Rust** con licenza **AGPLv3** (`freenet-core` contava **3.229 stelle**, **205 fork** e **44 watcher** il 26 dicembre 2026, affiancata da `freenet/web` con 369 stelle), Freenet opera come un livello decentralizzato di calcolo e applicazioni piuttosto che come un archivio di file statici.[1][2][5][7]

Ogni utente che esegue un nodo contribuisce con una piccola quota di larghezza di banda, spazio di archiviazione e potenza di calcolo, affinché le applicazioni rimangano distribuite tra i peer senza alcun server centrale o operatore proprietario.[3] Gli utenti accedono alle applicazioni tramite normali browser web o client nativi che richiamano le API di Freenet, e la versione `1.0` garantisce la **retrocompatibilità** per le interfacce di contratti e delegati già distribuite.[3] Il rilascio `v1.0.0` include programmi di installazione desktop per **Windows (`freenet.exe`), macOS (`Freenet.dmg`) e Linux**, oltre a guide per Docker e Nix, specificando che **non esiste ancora un'app mobile**.[6]

## Applicazioni (River, Atlas, Delta, freenet-git) e perimetro di fiducia dei gateway

Il sito ufficiale di Freenet e l'annuncio di lancio mettono in evidenza applicazioni peer-to-peer già attive sulla rete:[3][4]

- **River**: chat di gruppo decentralizzata progettata per offrire un'esperienza simile a Signal o WhatsApp senza un operatore centrale.[3][4]
- **Atlas**: directory di esplorazione interna alla rete che elenca **oltre 180** applicazioni, blog e pubblicazioni.[3]
- **Delta e freenet-git**: segnalati insieme ad applicazioni della comunità tra cui forum/imageboard (`Fora`), giochi (`FreeChess`, `VoxRedux`), lavagne collaborative (`FreePlace`), trasferimento di file cifrati (`FreeHole`), microblogging (`Freebird`) e motori di ricerca (`clover-search`).[3][4]

I gateway web ospitati consentono ai visitatori di provare le applicazioni prima di installare un nodo, ma sia **`atlas.freenet.org`** sia **`river.freenet.org`** mostrano avvisi espliciti secondo cui i dati e le chiavi di accesso agli account sono **"conservati in forma cifrata su questo server; installare Freenet per una privacy completa"** (*"Stored encrypted on this server. Install Freenet for full privacy."*), con Atlas che precisa che chiunque controlli il gateway può leggere la chiave di accesso memorizzata sul server.[6][8][9]

## Distinzione dalla Freenet storica (Hyphanet)

La stampa tecnologica indipendente (OpenNET) e il sito web del team storico sottolineano che **Freenet 1.0** e **Hyphanet** sono sistemi distinti e separati che condividono una genealogia storica.[1][10]

| Dimensione | Hyphanet (Freenet originale, 1999) | Freenet 1.0 (ex nome in codice Locutus) |
| --- | --- | --- |
| Linguaggio | Java [1] | Rust (`freenet-core`, AGPLv3) [1][2] |
| Obiettivo principale | Archivio dati anonimo resistente alla censura e siti statici (Opennet / friend-to-friend) [1][10] | Applicazioni web decentralizzate in tempo reale e calcolo distribuito [1][3] |
| Transizione del nome | Rinominata Hyphanet nel 2023 [10] | Ha assunto il nome Freenet sostituendo Locutus nel 2023 [1][10] |
| Modello di anonimato | Forti protezioni di privacy e anonimato [10] | **Non** garantisce un forte anonimato a livello di rete [1] |

## Stato sperimentale, audit di sicurezza e benchmark non confermati

Sia il post sul blog del 25 dicembre sia le note di rilascio della `v1.0.0` avvertono esplicitamente che la versione `1.0` segna la fine della fase alpha e non un software definitivo: Freenet **"presenta ancora bug"** (*"still has bugs"*), rimane **"sperimentale"** (*"experimental"*) sotto molti aspetti e necessita di un utilizzo reale più ampio per far emergere problemi di instradamento e sincronizzazione.[3][6] Al 26 dicembre 2026, il completamento di un **audit di sicurezza indipendente di terze parti** e di **benchmark su larga scala relativi alle prestazioni di rete o alla latenza** resta non confermato.[3][6]

## Domande frequenti

### In che modo Freenet 1.0 si differenzia dalla precedente Freenet (ora Hyphanet)?

Si tratta di basi di codice e architetture separate. L'originale archivio dati anonimo del 1999 basato su Java è stato rinominato Hyphanet nel 2023, mentre Freenet 1.0 (in precedenza nota con il nome in codice Locutus) è una riscrittura in Rust progettata per applicazioni web decentralizzate in tempo reale che non garantisce un forte anonimato a livello di rete. [1][10]

### Come funzionano applicazioni come River senza server centrali?

Ogni utente che esegue un nodo Freenet contribuisce con larghezza di banda, spazio di archiviazione e potenza di calcolo, in modo che le applicazioni risiedano sui peer partecipanti anziché su server cloud aziendali. La versione 1.0 si impegna a mantenere la retrocompatibilità per le interfacce di contratti e delegati già distribuite. [3]

### Qual è la differenza in termini di privacy tra i gateway web e l'installazione di un nodo Freenet locale?

I gateway ospitati come river.freenet.org e atlas.freenet.org memorizzano la chiave di accesso dell'utente in forma cifrata sul server del gateway, perciò l'operatore del gateway controlla tale perimetro di sicurezza. Per ottenere una privacy peer-to-peer completa è necessario installare Freenet localmente. [6][8][9]

### Cosa sono River, Atlas, Delta e freenet-git?

Sono applicazioni e componenti di punta dell'ecosistema Freenet: River è una chat di gruppo decentralizzata, Atlas è una directory interna alla rete che elenca oltre 180 applicazioni e pubblicazioni, mentre Delta e freenet-git figurano insieme ad applicazioni della comunità come Fora, Freebird e FreeHole. [3][4]

### Freenet 1.0 è pronta per ambienti di produzione critici ed è disponibile su dispositivi mobili?

No. La versione v1.0.0 conclude la fase alpha per Windows, macOS, Linux, Docker e Nix, ma non esiste ancora un'applicazione mobile; Ian Clarke descrive la piattaforma come ancora sperimentale e con bug, e sia gli audit di sicurezza indipendenti sia i benchmark su larga scala restano non confermati. [3][6]

## Frasi citabili

- Freenet 1.0 (freenet/freenet-core v1.0.0) è stata lanciata il 25 dicembre 2026 come piattaforma peer-to-peer decentralizzata basata su Rust e con licenza AGPLv3 per applicazioni in tempo reale senza server. [1][2][3][6]
- Freenet 1.0 (precedentemente nota con il nome in codice Locutus) è separata dalla Freenet originale in Java del 1999, che prosegue come Hyphanet; Freenet 1.0 non garantisce l'anonimato a livello di rete. [1][10]
- Le applicazioni dell'ecosistema elencate al lancio includono River (chat di gruppo), Atlas (directory con oltre 180 app e pubblicazioni), Delta e freenet-git, accessibili tramite browser o client API nativi. [3][4]
- I gateway ospitati river.freenet.org e atlas.freenet.org avvertono che le chiavi degli account sono memorizzate in forma cifrata sul server gateway e invitano gli utenti a installare Freenet localmente per una privacy completa. [6][8][9]
- Al 26 dicembre 2026, Freenet 1.0 non offre alcuna applicazione mobile, continua a essere descritta dal suo fondatore come sperimentale e con bug, e non dispone di audit di sicurezza indipendenti o benchmark prestazionali su larga scala confermati. [3][6]

## Cronologia

- 1999: Il progetto Freenet originale viene lanciato come archivio dati anonimo e decentralizzato. [1][10]
- 2023: Il team originale di Freenet in Java rinomina la propria rete Hyphanet, mentre la nuova riscrittura in Rust (nome in codice Locutus) adotta il nome Freenet. [1][10]
- 2026-12-25: Ian Clarke rilascia Freenet 1.0 (freenet/freenet-core v1.0.0), concludendo la fase alpha e impegnandosi alla retrocompatibilità dei contratti. [3][6]
- 2026-12-26: OpenNET e XERJ dedicano articoli a Freenet 1.0; freenet-core raggiunge 3.229 stelle su GitHub. [1][2][5]

## Fonti

1. Freenet 1.0 release news. OpenNET. pubblicato 2026-12-26. https://opennet.ru/opennews/art.shtml?num=67019 (verificato 2026-12-26; tier 2: academic or news)
2. Freenet 1.0: Rust peer-to-peer web. XERJ. pubblicato 2026-12-26. https://xerj.org/rust/freenet-1-0-rust-p2p-web (verificato 2026-12-26; tier 2: academic or news)
3. Freenet 1.0. Freenet Project Inc.. pubblicato 2026-12-25. https://freenet.org/about/news/freenet-1-0/ (verificato 2026-12-26; tier 3: official site)
4. Freenet official homepage. Freenet Project Inc.. https://freenet.org/ (verificato 2026-12-26; tier 3: official site)
5. freenet/freenet-core repository. GitHub. https://github.com/freenet/freenet-core (verificato 2026-12-26; tier 3: official site)
6. freenet-core v1.0.0 release. GitHub. pubblicato 2026-12-25. https://github.com/freenet/freenet-core/releases/tag/v1.0.0 (verificato 2026-12-26; tier 3: official site)
7. freenet/web repository. GitHub. https://github.com/freenet/web (verificato 2026-12-26; tier 3: official site)
8. Atlas web gateway (Freenet). Freenet Project Inc.. https://atlas.freenet.org/ (verificato 2026-12-26; tier 3: official site)
9. River web gateway (Freenet). Freenet Project Inc.. https://river.freenet.org/ (verificato 2026-12-26; tier 3: official site)
10. Hyphanet (original Freenet). Hyphanet Project. https://www.hyphanet.org/ (verificato 2026-12-26; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Freenet (Freenet 1.0)." Versione 7acda151, 2026-12-26. https://mimirwiki.com/it/wiki/freenet
---

Canonical page: [https://mimirwiki.com/it/wiki/freenet](https://mimirwiki.com/it/wiki/freenet)
