---
title: "Proton Translate"
subtitle: "Traduttore web orientato alla privacy, basato su Lumo AI e disponibile in 75 lingue"
canonical_url: https://mimirwiki.com/it/wiki/proton-translate
language: it
page_class: entity
revision_sha256: 72cbdaeb853560a4137127a0bc1be3d1f844b8371c74649086107ac3b94efb09
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/proton-translate.md
  txt: https://mimirwiki.com/it/wiki/proton-translate.txt
  json: https://mimirwiki.com/it/wiki/proton-translate.json
  jsonld: https://mimirwiki.com/it/wiki/proton-translate.jsonld
translations:
  en: https://mimirwiki.com/wiki/proton-translate
  ko: https://mimirwiki.com/ko/wiki/proton-translate
  ja: https://mimirwiki.com/ja/wiki/proton-translate
  zh: https://mimirwiki.com/zh/wiki/proton-translate
  es: https://mimirwiki.com/es/wiki/proton-translate
  de: https://mimirwiki.com/de/wiki/proton-translate
  fr: https://mimirwiki.com/fr/wiki/proton-translate
  pt: https://mimirwiki.com/pt/wiki/proton-translate
  ru: https://mimirwiki.com/ru/wiki/proton-translate
  hi: https://mimirwiki.com/hi/wiki/proton-translate
  ar: https://mimirwiki.com/ar/wiki/proton-translate
---

> Canonical page: [https://mimirwiki.com/it/wiki/proton-translate](https://mimirwiki.com/it/wiki/proton-translate)

# Proton Translate

> Gli utenti gratuiti senza account possono tradurre fino a 2.000 caratteri alla volta, quelli con un account gratuito fino a 5.000 e quelli con un piano Proton a pagamento fino a 10.000. L'API costa 5 crediti (5 dollari) per 1 milione di caratteri tramite i crediti dell'API Lumo. Proton cifra i dati in transito, esegue Lumo in Svizzera e in Europa, non conserva log delle richieste lato server e non addestra modelli AI sui dati degli utenti. Tuttavia, poiché i server di Lumo devono decifrare il contenuto per tradurlo, il servizio non è cifrato end-to-end.

Proton Translate è un servizio web di traduzione automatica lanciato da Proton il 21 dicembre 2026, basato sull'assistente AI Lumo. Supporta 75 lingue per testo, dettatura vocale, immagini e documenti (PDF, Word, PowerPoint), con ricostruzione dei layout lato browser e un'API per sviluppatori compatibile con Google Translate e DeepL.

**Noto anche come:** API di Proton Translate, translate.proton.me

## Fatti chiave

- **Data di lancio:** 21 dicembre 2026 (solo web) [1]
- **Motore e lingue:** Lumo AI; 75 lingue [1]
- **Limiti di caratteri:** 2.000 / 5.000 / 10.000 per richiesta [1]
- **Prezzo API:** 5 crediti (5 dollari) / 1 milione di caratteri [1]
- **Avvertenza sulla cifratura:** Non E2EE (il server decifra per tradurre) [5]

## Dati essenziali

- **Servizio:** Proton Translate [2]
- **Sviluppatore:** Proton [1]
- **Data di lancio:** 21 dicembre 2026 [1]
- **Piattaforma:** Web (translate.proton.me); API [1]
- **Backend AI:** Lumo (infrastruttura svizzera ed europea) [1]
- **Lingue:** 75 lingue [1]
- **Formati dei documenti:** Foto/immagini, PDF, Word, PowerPoint [1]
- **Compatibilità API:** Compatibile con le API di Google Translate e DeepL [1]

## Panoramica e funzionalità di Proton Translate

Lanciato il **21 dicembre 2026**, **Proton Translate** offre la traduzione automatica in **75 lingue** sul web all'indirizzo `translate.proton.me`, basata sull'assistente AI **Lumo** di Proton.[1][2][3][4] Oltre al testo digitato o incollato (con rilevamento automatico della lingua), supporta la **dettatura vocale** trascritta, immagini e file **PDF**, **Word** e **PowerPoint**, mostrando i documenti tradotti affiancati al layout originale.[1]

I controlli includono la **modalità Careful** (che assegna a Lumo più tempo di analisi per i testi complessi), le opzioni di **Stile** (fraseggio naturale o letterale, livello di formalità, preferenze di genere e contesto personalizzato del pubblico) e il monitoraggio coerente della terminologia nei documenti più lunghi.[1]

## Modello di privacy di Proton Translate e avvertenza sulla cifratura E2EE

Proton dichiara che il browser cifra testi o file prima della trasmissione, li invia all'**infrastruttura Lumo in Svizzera ed Europa**, soggetta alle leggi svizzere sulla privacy, riceve l'output cifrato e ricostruisce i layout dei documenti **nella memoria del browser, senza scrivere file su disco**.[1][6] Proton ha inoltre aggiornato la propria Informativa sulla privacy il 21 dicembre 2026, aggiungendo un riferimento dedicato alla Policy di Proton Translate, e promette **nessun log delle richieste lato server** e **nessun addestramento dei modelli AI** sui contenuti inviati.[1][2][7]

Come evidenziato da **Superpower Daily**, tuttavia, **il server di Lumo decifra comunque l'input per tradurlo** prima di cifrare nuovamente il risultato. Ciò significa che Proton Translate **non è cifrato end-to-end** nel senso rigoroso di una crittografia senza alcun accesso da parte del server.[5]

## Livelli di utilizzo, limiti e API per sviluppatori di Proton Translate

Proton suddivide i limiti di caratteri per richiesta su tre livelli web (con limiti anti-abuso), insieme a un'API per sviluppatori che condivide il **saldo dei crediti API Lumo**:[1][3][4]

| Livello / Accesso | Limite o prezzo | Note |
| --- | --- | --- |
| Senza account (web) | Fino a 2.000 caratteri | Gratuito, senza registrazione |
| Account Proton gratuito | Fino a 5.000 caratteri | Si applicano limiti anti-abuso |
| Qualsiasi piano Proton a pagamento | Fino a 10.000 caratteri | Livello di caratteri più alto sul web |
| API per sviluppatori | 5 crediti (5 dollari) / 1 milione di caratteri | Compatibile con Google Translate e DeepL |

In un **test alla cieca condotto internamente** da Proton su **13 coppie linguistiche** e **187 confronti diretti** (valutati da 1 a 5), i partecipanti hanno preferito gli output di Proton Translate **più del doppio delle volte** rispetto a Google Translate.[1] Al lancio non sono disponibili app mobili dedicate, anche se Proton ha dichiarato che potrebbe svilupparle se l'interesse lo giustificherà.[1]

## Elementi non confermati su Proton Translate

Al 22 dicembre 2026, nelle fonti esaminate non risultano pubblicati **benchmark indipendenti di terze parti sulla qualità della traduzione** oltre al test alla cieca di Proton con 187 confronti, **limiti di frequenza esatti per minuto o per giorno** dei sistemi anti-abuso, **tempistiche di rilascio delle app mobili** e **report di audit di sicurezza di terze parti** che coprano il percorso di decifratura sui server di Lumo.[1][5]

## Domande frequenti

### Quando è stato lanciato Proton Translate e quante lingue supporta?

Proton Translate è stato lanciato il 21 dicembre 2026 sul web e supporta 75 lingue per testo, dettatura vocale, immagini e file PDF, Word e PowerPoint. [1][3]

### Proton Translate è cifrato end-to-end?

No. Anche se il browser cifra i dati inviati durante il trasferimento e Proton promette l'assenza di log lato server e di addestramento AI, il server di Lumo deve decifrare il testo per eseguire la traduzione, prima di cifrare nuovamente l'output verso il browser. [1][5]

### Serve un account Proton per usare Proton Translate?

No. I visitatori non registrati possono tradurre gratuitamente fino a 2.000 caratteri alla volta; un account gratuito porta il limite a 5.000 caratteri e i piani Proton a pagamento consentono fino a 10.000 caratteri. [1][4]

### Quanto costa l'API di Proton Translate?

Costa 5 crediti per milione di caratteri, usando lo stesso saldo di crediti dell'API Lumo, dove 5 dollari equivalgono a 1 milione di caratteri. È compatibile sia con l'API di Google Translate sia con quella di DeepL. [1]

### Esiste un'app mobile di Proton Translate?

Al lancio Proton Translate è disponibile solo sul web. Proton ha dichiarato che potrebbe sviluppare app mobili dedicate se gli utenti dimostrassero interesse sufficiente. [1]

## Frasi citabili

- Proton ha lanciato Proton Translate il 21 dicembre 2026, basato su Lumo AI e disponibile sul web in 75 lingue. [1][3][4]
- Il servizio traduce testo, dettatura vocale, immagini e file PDF, Word e PowerPoint, ricostruendo i layout dei documenti nella memoria del browser senza scrittura su disco. [1]
- I limiti web per richiesta sono 2.000 caratteri (senza account), 5.000 (account gratuito) e 10.000 (piano Proton a pagamento). [1][3][4]
- L'API di Proton Translate è compatibile con le API di Google Translate e DeepL e costa 5 crediti (5 dollari) per milione di caratteri. [1]
- Proton esegue Lumo in Svizzera e in Europa senza log delle richieste e senza addestramento AI, ma il server deve decifrare il contenuto per tradurlo, quindi il servizio non è cifrato end-to-end. [1][5]
- Nel test alla cieca interno di Proton, con 187 confronti su 13 coppie linguistiche, i partecipanti hanno preferito Proton Translate più del doppio delle volte rispetto a Google Translate. [1]

## Cronologia

- 2026-12-21: Proton lancia Proton Translate e l'API di Proton Translate sul web, basati su Lumo AI. [1][3][4]
- 2026-12-21: Proton aggiorna l'Informativa sulla privacy, aggiungendo un riferimento dedicato alla Policy di Proton Translate. [7]

## Fonti

1. Proton Translate: Free, private AI translator. Proton. pubblicato 2026-12-21. https://proton.me/blog/proton-translate (verificato 2026-12-22; tier 3: official site)
2. Proton Translate: private translation with no logs. Proton. https://translate.proton.me/ (verificato 2026-12-22; tier 3: official site)
3. Proton takes on Google Translate with a privacy-focused translation service. TechCrunch. pubblicato 2026-12-21. https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/ (verificato 2026-12-22; tier 2: academic or news)
4. Proton Translate is Free, Private, and Available Now. Thurrott.com. pubblicato 2026-12-21. https://www.thurrott.com/a-i/345170/proton-translate-is-free-private-and-available-now (verificato 2026-12-22; tier 2: academic or news)
5. Proton launches a privacy-focused translator, but its AI server still reads the content. Superpower Daily. pubblicato 2026-12-21. https://superpowerdaily.com/posts/proton-launches-a-privacy-focused-translator-but-its-ai-server-still-reads-the-content (verificato 2026-12-22; tier 2: academic or news)
6. About Lumo, the privacy-first AI assistant. Proton. https://proton.me/lumo (verificato 2026-12-22; tier 3: official site)
7. Privacy Policy | Proton. Proton. pubblicato 2026-12-21. https://proton.me/legal/privacy (verificato 2026-12-22; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Proton Translate." Versione 72cbdaeb, 2026-12-22. https://mimirwiki.com/it/wiki/proton-translate
---

Canonical page: [https://mimirwiki.com/it/wiki/proton-translate](https://mimirwiki.com/it/wiki/proton-translate)
