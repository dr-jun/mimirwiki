---
title: "Bitcoin"
subtitle: "Rete di pagamento decentralizzata peer-to-peer e relativo asset digitale nativo, protetti dalla prova di lavoro e dalle firme digitali"
canonical_url: https://mimirwiki.com/it/wiki/bitcoin
language: it
page_class: concept
revision_sha256: 3530c0c13eace09ff7d2d81a9f7de7956cc9874419b9b79ca51b1593e2a3e1d3
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/bitcoin.md
  txt: https://mimirwiki.com/it/wiki/bitcoin.txt
  json: https://mimirwiki.com/it/wiki/bitcoin.json
  jsonld: https://mimirwiki.com/it/wiki/bitcoin.jsonld
translations:
  en: https://mimirwiki.com/wiki/bitcoin
  ko: https://mimirwiki.com/ko/wiki/bitcoin
  ja: https://mimirwiki.com/ja/wiki/bitcoin
  zh: https://mimirwiki.com/zh/wiki/bitcoin
  es: https://mimirwiki.com/es/wiki/bitcoin
  de: https://mimirwiki.com/de/wiki/bitcoin
  fr: https://mimirwiki.com/fr/wiki/bitcoin
  pt: https://mimirwiki.com/pt/wiki/bitcoin
  ru: https://mimirwiki.com/ru/wiki/bitcoin
  hi: https://mimirwiki.com/hi/wiki/bitcoin
  ar: https://mimirwiki.com/ar/wiki/bitcoin
---

> Canonical page: [https://mimirwiki.com/it/wiki/bitcoin](https://mimirwiki.com/it/wiki/bitcoin)

# Bitcoin

> Bitcoin (BTC) è una rete di pagamento decentralizzata peer-to-peer e un asset digitale presentati nel 2008. La rete impedisce la doppia spesa con la prova di lavoro basata su hash e autentica le spese con firme digitali su curva ellittica (ECDSA e firme di Schnorr secondo BIP 340, entrambe su secp256k1). Nel dicembre 2026, Bitcoin ha subito un forte ribasso per i timori del mercato legati a debolezze crittografiche individuate dall'IA. Né OpenAI né Anthropic hanno indicato lo schema di firma di Bitcoin tra quelli interessati. Gli sviluppatori continuano a discutere proposte di mitigazione mediante soft fork, tra cui BIP 360.

Bitcoin (BTC) indica una rete decentralizzata di pagamenti elettronici peer-to-peer e il suo asset digitale nativo. Satoshi Nakamoto li ha proposti in un white paper del 31 ottobre 2008 per consentire transazioni dirette online senza un emittente centrale o un intermediario di fiducia.

**Noto anche come:** BTC, Rete Bitcoin

## Fatti chiave

- **Pubblicazione del white paper:** 2008-10-31 (Satoshi Nakamoto) [1]
- **Meccanismo di consenso:** Prova di lavoro basata su hash [1]
- **Schemi di firma:** ECDSA e firme di Schnorr secondo BIP 340 (secp256k1) [3]
- **Standard Taproot:** BIP 341 (SegWit v1, attivato) [4]
- **Proposta per mitigare il rischio quantistico:** BIP 360 P2MR (bozza, assegnata il 2024-12-18) [5]

## Dati essenziali

- **Simbolo / unità:** BTC (sottomultiplo: satoshi) [2]
- **Autore originario:** Satoshi Nakamoto [1]
- **Data del white paper:** 2008-10-31 [1]
- **Modello contabile:** Output di transazione non spesi (Unspent Transaction Outputs, UTXO) [2]
- **Curva ellittica:** secp256k1 [3]
- **BIP attivati relativi alle firme:** BIP 340 (Schnorr), BIP 341 (Taproot) [3]
- **Bozza di BIP per la mitigazione:** BIP 360 (Pay-to-Merkle-Root, P2MR) [5]
- **Procedura di aggiornamento:** Soft fork delle regole di consenso definiti tramite BIP [4]

## Architettura di Bitcoin, prova di lavoro e modello UTXO

Il 31 ottobre 2008, Satoshi Nakamoto ha proposto Bitcoin come sistema di contante elettronico peer-to-peer che si affida a prove crittografiche anziché a intermediari finanziari.[1] Per impedire la doppia spesa senza un'autorità centrale, la rete assegna una marca temporale alle transazioni registrandole in una catena di blocchi in continua estensione, protetta da una prova di lavoro basata su hash. Per modificare la catena occorre ripetere il lavoro di calcolo.[1]

A livello di protocollo, le transazioni Bitcoin spendono satoshi utilizzando come input gli output non spesi di transazioni precedenti (UTXO) e creando nuovi output vincolati dalle condizioni definite negli script di chiave pubblica.[2] Chi spende sblocca un output fornendo uno script di firma valido che soddisfa le condizioni di spesa. Un numero di versione della transazione, di quattro byte, consente di introdurre nuove regole di convalida senza invalidare le transazioni precedenti.[2]

## Firme su curva ellittica di Bitcoin e regole Taproot

Bitcoin ha tradizionalmente autenticato le transazioni mediante firme ECDSA sulla curva ellittica secp256k1 e hash SHA-256.[3] Per migliorare le garanzie di sicurezza dimostrabili, la resistenza alla malleabilità e l'efficienza, la proposta di miglioramento di Bitcoin (Bitcoin Improvement Proposal, BIP) 340, assegnata il 19 gennaio 2020 e oggi attiva, ha standardizzato le firme di Schnorr da 64 byte su secp256k1.[3]

BIP 341 (Taproot, attivato) ha introdotto mediante un soft fork delle regole di consenso le condizioni di spesa di SegWit versione 1. Combina le firme di Schnorr di BIP 340 con i rami degli alberi di Merkle, così che gli output delle transazioni rivelino sulla blockchain il minimo di informazioni sulle condizioni di spesa.[4]

## Aggiornamenti delle regole di consenso e BIP 360 (Pay-to-Merkle-Root)

Modificare le regole di spesa o le regole crittografiche di Bitcoin richiede un aggiornamento delle regole di consenso a livello di rete, in genere sotto forma di soft fork definito in una proposta di miglioramento di Bitcoin (BIP).[4][5] L'algoritmo di Shor, eseguito su un futuro computer quantistico rilevante per la crittografia (Cryptographically Relevant Quantum Computer, CRQC), potrebbe risolvere il problema del logaritmo discreto su curve ellittiche e ricavare le chiavi private dalle chiavi pubbliche esposte. Per questo gli sviluppatori hanno redatto BIP 360 (Pay-to-Merkle-Root, P2MR), una proposta in stato di bozza a cui è stato assegnato il numero il 18 dicembre 2024.[5]

BIP 360 propone di introdurre con un soft fork un tipo di output simile a Pay-to-Taproot (P2TR), ma privo del percorso di spesa tramite chiave (key path), per proteggere le chiavi pubbliche su curva ellittica esposte sulla blockchain dagli attacchi a esposizione prolungata.[5] La bozza di BIP 360 precisa che la proposta non protegge dagli attacchi a esposizione breve durante l'attesa di conferma di una transazione nella mempool. Precisa inoltre che non introduce firme digitali post-quantistiche, per le quali occorrerebbe una futura proposta separata.[5]

## Forte ribasso del dicembre 2026 e affermazioni non confermate sulla sicurezza

All'inizio di dicembre 2026, Bitcoin ha attirato maggiore attenzione sui mercati dopo che un forte calo del prezzo è coinciso con avvertimenti pubblici sulla sicurezza crittografica da parte di agenzie di sicurezza statunitensi e laboratori di ricerca sull'IA.[6][7] Il 5 dicembre 2026, NPR ha intervistato il giornalista di Bloomberg News David Pan sul calo di Bitcoin, che aveva perso quasi metà del suo valore rispetto ai livelli di ottobre, tra i timori che i progressi dell'IA potessero minacciare la crittografia delle criptovalute. Bitcoin Magazine ha riferito che Bitcoin è brevemente risalito verso i 45.000 dollari dopo la dichiarazione congiunta di OpenAI e Anthropic del 5 dicembre.[6][7]

Né OpenAI né Anthropic hanno indicato quali algoritmi crittografici fossero interessati o dichiarato che le firme di Bitcoin sulla curva ellittica secp256k1 ne risentissero.[7] Al 6 dicembre 2026, restavano da confermare un eventuale nesso diretto tra le debolezze crittografiche non divulgate e il sistema di firma di Bitcoin, l'esatta incidenza dei timori per la sicurezza sul ribasso di dicembre e le eventuali tempistiche di adozione di BIP 360.[5][7]

## Domande frequenti

### Quali algoritmi di firma digitale usa Bitcoin?

Bitcoin usa tradizionalmente ECDSA sulla curva ellittica secp256k1 con SHA-256. Supporta anche firme di Schnorr da 64 byte su secp256k1 in base agli standard attivi BIP 340 e BIP 341 (Taproot). [3][4]

### Nel dicembre 2026 OpenAI e Anthropic hanno dichiarato che la crittografia di Bitcoin era stata violata?

No. Nella dichiarazione congiunta del 5 dicembre 2026, nessuna delle due aziende ha indicato gli algoritmi interessati o chiarito se fossero coinvolte le firme di Bitcoin su curva ellittica. Entrambe hanno dichiarato che i risultati non costituivano una minaccia immediata per il pubblico. [7]

### Che cos'è BIP 360 (Pay-to-Merkle-Root) ed è già attivo su Bitcoin?

BIP 360 è una proposta di soft fork in stato di bozza, a cui è stato assegnato il numero il 18 dicembre 2024. La proposta elimina il percorso di spesa tramite chiave di Taproot per mitigare gli attacchi a esposizione prolungata contro le chiavi pubbliche. Non è ancora attiva e di per sé non introduce firme post-quantistiche. [5]

### Come vengono modificate le regole crittografiche o di spesa di Bitcoin?

Modificare le regole di convalida delle transazioni di Bitcoin richiede aggiornamenti delle regole di consenso definiti nelle proposte di miglioramento di Bitcoin (BIP), come il soft fork che ha attivato Taproot (BIP 341). [4][5]

## Frasi citabili

- Il 31 ottobre 2008, Satoshi Nakamoto ha pubblicato il white paper di Bitcoin, proponendo un sistema di contante elettronico peer-to-peer basato sulla prova di lavoro con hash. [1]
- Le transazioni Bitcoin spendono satoshi utilizzando output di transazione non spesi (UTXO) e verificando firme digitali sulla curva ellittica secp256k1. [2][3]
- Gli standard attivi BIP 340 e BIP 341 hanno introdotto, tramite un soft fork, le firme di Schnorr da 64 byte e le regole di spesa di Taproot (SegWit versione 1). [3][4]
- BIP 360 (Pay-to-Merkle-Root) è una bozza di proposta di soft fork volta a mitigare gli attacchi a esposizione prolungata contro le chiavi pubbliche su curva ellittica, senza introdurre un sistema completo di firme post-quantistiche. [5]
- Il 5 dicembre 2026, Bitcoin Magazine ha riferito che né OpenAI né Anthropic, nella loro dichiarazione congiunta sulla crittografia, avevano indicato le firme di Bitcoin su curva ellittica tra quelle interessate. [7]

## Cronologia

- 2008-10-31: Satoshi Nakamoto pubblica il white paper di Bitcoin, in cui presenta un sistema di contante elettronico peer-to-peer. [1]
- 2020-01-19: Vengono assegnati i numeri BIP 340 (firme di Schnorr per secp256k1) e BIP 341 (regole di spesa Taproot per SegWit v1). [3][4]
- 2024-12-18: Alla bozza Pay-to-Merkle-Root (P2MR), che affronta gli attacchi a esposizione prolungata contro le chiavi su curva ellittica, viene assegnato il numero BIP 360. [5]
- 2026-12-05: NPR e Bitcoin Magazine riferiscono del forte ribasso di Bitcoin tra i timori per la sicurezza crittografica e della risalita verso i 45.000 dollari dopo la dichiarazione congiunta di OpenAI e Anthropic. [6][7]

## Fonti

1. Bitcoin: A Peer-to-Peer Electronic Cash System. Satoshi Nakamoto (bitcoin.org). pubblicato 2008-10-31. https://bitcoin.org/bitcoin.pdf (verificato 2026-12-06; tier 3: official site)
2. Transactions - Bitcoin Developer Guide. Bitcoin.org Developer Documentation. https://developer.bitcoin.org/devguide/transactions.html (verificato 2026-12-06; tier 3: official site)
3. BIP 340: Schnorr Signatures for secp256k1. Bitcoin Improvement Proposals (bips.dev). pubblicato 2020-01-19. https://bips.dev/340/ (verificato 2026-12-06; tier 2: academic or news)
4. BIP 341: Taproot: SegWit version 1 spending rules. Bitcoin Improvement Proposals (bips.dev). pubblicato 2020-01-19. https://bips.dev/341/ (verificato 2026-12-06; tier 2: academic or news)
5. BIP 360: Pay-to-Merkle-Root (P2MR). Bitcoin Improvement Proposals (bips.dev). pubblicato 2024-12-18. https://bips.dev/360/ (verificato 2026-12-06; tier 2: academic or news)
6. Bloomberg News' David Pan on Bitcoin's crash and AI threats to crypto security. NPR. pubblicato 2026-12-05. https://www.npr.org/2026/12/05/nx-s1-6064065/bloomberg-news-david-pan-on-bitcoins-crash-and-ai-threats-to-crypto-security (verificato 2026-12-06; tier 2: academic or news)
7. Anthropic, OpenAI Say AI-Found Encryption Flaws Pose No Immediate Threat. Bitcoin Magazine. pubblicato 2026-12-05. https://bitcoinmagazine.com/news/anthropic-openai-encryption-no-threat (verificato 2026-12-06; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Bitcoin." Versione 3530c0c1, 2026-12-06. https://mimirwiki.com/it/wiki/bitcoin
---

Canonical page: [https://mimirwiki.com/it/wiki/bitcoin](https://mimirwiki.com/it/wiki/bitcoin)
