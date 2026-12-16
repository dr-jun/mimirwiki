---
title: "Lyria 4"
subtitle: "Modello generativo musicale di Google DeepMind per pianificare, creare e modificare brani da input testuali e audio"
canonical_url: https://mimirwiki.com/it/wiki/lyria-4
language: it
page_class: entity
revision_sha256: 4a6da6817ee63c0077ba4f40a3ee427a8bee1bdb1474aa50e2f36f4a891c080d
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/lyria-4.md
  txt: https://mimirwiki.com/it/wiki/lyria-4.txt
  json: https://mimirwiki.com/it/wiki/lyria-4.json
  jsonld: https://mimirwiki.com/it/wiki/lyria-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/lyria-4
  ko: https://mimirwiki.com/ko/wiki/lyria-4
  ja: https://mimirwiki.com/ja/wiki/lyria-4
  zh: https://mimirwiki.com/zh/wiki/lyria-4
  es: https://mimirwiki.com/es/wiki/lyria-4
  de: https://mimirwiki.com/de/wiki/lyria-4
  fr: https://mimirwiki.com/fr/wiki/lyria-4
  pt: https://mimirwiki.com/pt/wiki/lyria-4
  ru: https://mimirwiki.com/ru/wiki/lyria-4
  hi: https://mimirwiki.com/hi/wiki/lyria-4
  ar: https://mimirwiki.com/ar/wiki/lyria-4
---

> Canonical page: [https://mimirwiki.com/it/wiki/lyria-4](https://mimirwiki.com/it/wiki/lyria-4)

# Lyria 4

> Annunciato il 15 dicembre 2026 come successore di Lyria 3.5, Lyria 4 supporta la generazione e la modifica di tracce audio da 45 secondi fino a circa 5 minuti (con una durata predefinita di uscita fino a 3 minuti) e incorpora la filigrana SynthID di Google. È stato distribuito su Google Flow Music, Gemini API, Google AI Studio, l'app Gemini per gli abbonati idonei a Google AI Ultra e Gemini per le aziende in anteprima privata.

Lyria 4 è un modello generativo musicale sviluppato da Google DeepMind che crea e modifica brani musicali a partire da prompt testuali e input audio. A differenza dei generatori di clip a passaggio singolo, definisce prima una struttura organizzata del brano precedente alla sintesi, consentendo agli utenti di modificare sezioni specifiche o singole tracce strumentali (stem) senza rigenerare l'intero brano.

**Noto anche come:** Google DeepMind Lyria 4, Google Lyria 4

## Fatti chiave

- **Sviluppatore:** Google DeepMind (addestrato su TPU con JAX e ML Pathways) [2]
- **Data di rilascio:** 15 dicembre 2026 (al 2026-12-16) [1]
- **Durata del brano:** Da 45 secondi a ~5 minuti (predefinito fino a 3 minuti) (al 2026-12-16) [2]
- **Input supportati:** Solo testo e audio (nessun input immagine o video) [2]
- **Filigrana digitale:** SynthID integrata nell'audio generato [2]

## Dati essenziali

- **Nome del modello:** Lyria 4 [1]
- **Sviluppatore:** Google DeepMind [1]
- **Data di annuncio:** 15 dicembre 2026 [1]
- **Predecessore:** Lyria 3.5 (luglio 2026) [2]
- **Modalità di input:** Testo e audio (melodie canticchiate, voci, riff) [2]
- **Durata di uscita:** Da 45 secondi a ~5 minuti (predefinito fino a 3 minuti) [2]
- **Canali di distribuzione:** Google Flow Music, Gemini API, AI Studio, app Gemini [2]

## Pianificazione del brano, input audio e modifica mirata in Lyria 4

Google DeepMind ha presentato Lyria 4 il 15 dicembre 2026, descrivendolo come un passaggio dalla generazione musicale in un solo passaggio alla co-produzione iterativa in studio.[1][4] Prima di sintetizzare l'audio, Lyria 4 elabora una scaletta strutturata del brano con marcatori temporali che comprende intro, build-up, strofa, ritornello, bridge e outro, insieme a tempo (BPM), strumentazione, stile e testo.[1][5]

Poiché la generazione è ancorata a questa struttura, gli utenti possono caricare proprie melodie canticchiate, tracce vocali, loop di batteria o riff strumentali e costruire attorno a essi arrangiamenti completi.[1][3][5][6] Lyria 4 supporta inoltre l'inpainting mirato di sezioni, la generazione e la sostituzione di stem (come batteria, basso, tastiere o voce) e la traduzione dei testi in altre lingue o l'adattamento di genere senza rigenerare l'intera traccia.[1][3][6]

## Specifiche della scheda modello, stack di addestramento e controlli di sicurezza

Secondo la Model Card ufficiale di Lyria 4 pubblicata da Google DeepMind, il modello è stato addestrato su Google Tensor Processing Unit (TPU) tramite JAX e ML Pathways.[2] Nelle valutazioni interne umane e automatizzate rispetto a Lyria 3.5, DeepMind ha segnalato miglioramenti nella preferenza complessiva, nella fedeltà audio e nella coerenza, oltre a una riduzione delle allucinazioni vocali e degli errori di pronuncia.[2]

| Specifica | Dettaglio della Model Card ufficiale | Fonte |
| --- | --- | --- |
| Lunghezza del brano | Da 45 secondi a circa 5 minuti (uscita predefinita fino a 3 minuti) | [2] |
| Modalità di input | Solo testo e audio (immagini e video attualmente non supportati) | [2] |
| Politica di caricamento vocale | Il caricamento di voci umane può essere limitato in base alla regione e alle norme di sicurezza, incluse le restrizioni per voci di minori | [2] |
| Provenienza | Filigrana SynthID per l'identificazione dell'audio generato | [2] |

## Distribuzione su Google Flow Music, Gemini e API per sviluppatori

Al lancio del 15 dicembre 2026, Google ha avviato la distribuzione di Lyria 4 su cinque canali: Google Flow Music (accompagnato da una riprogettazione del prodotto), Gemini API, Google AI Studio, l'app Gemini per gli abbonati idonei a Google AI Ultra e Gemini per le aziende in anteprima privata tramite API.[1][2][3][5] I resoconti indipendenti di 9to5Google e Android Authority hanno evidenziato il ritmo rapido dopo Lyria 3 Pro a marzo 2026 e Lyria 3.5 a luglio 2026, indicando la creazione ancorata all'audio e la modifica degli stem come le novità principali.[5][6]

## Ambito di Lyria 4 ed elementi non verificati

Questo articolo si basa sull'annuncio di Google DeepMind del 15 dicembre 2026, sulla Model Card ufficiale di Lyria 4, sulla panoramica del prodotto, sull'annuncio di Google Labs per Flow Music e sui resoconti indipendenti di 9to5Google e Android Authority.[1][2][3][4][5][6]

Al 16 dicembre 2026 restano non confermati l'esatta copertura regionale per singolo prodotto Google, i benchmark indipendenti di ascolto alla cieca di terze parti e i tassi reali di successo nella modifica di sezioni o stem.[1][2]

## Domande frequenti

### Quanto possono durare i brani generati da Lyria 4?

Secondo la Model Card di Google DeepMind, Lyria 4 supporta la generazione e la modifica di tracce di durata compresa tra 45 secondi e circa 5 minuti, con una durata predefinita di uscita fino a 3 minuti. [2][5]

### Cosa rende Lyria 4 diverso dalle versioni precedenti di Lyria?

Lyria 4 pianifica una scaletta del brano con marcatori temporali prima di generare l'audio, accetta registrazioni audio dell'utente come melodie canticchiate o riff e supporta l'inpainting mirato e la sostituzione di stem strumentali senza rigenerare l'intera canzone. [1][5][6]

### Dove è disponibile Lyria 4?

Al lancio del 15 dicembre 2026, Lyria 4 è stato distribuito in Google Flow Music, Gemini API, Google AI Studio, l'app Gemini per gli abbonati idonei a Google AI Ultra e Gemini per le aziende in anteprima privata. [1][2][3]

### Quali restrizioni di input e sicurezza si applicano a Lyria 4?

Lyria 4 accetta esclusivamente input testuali e audio (non immagini o video), integra la filigrana SynthID e limita il caricamento di voci umane in base alla regione e alle politiche di sicurezza, incluse le tutele relative alle voci di minori. [2]

## Frasi citabili

- Il 15 dicembre 2026 Google DeepMind ha annunciato Lyria 4, un modello di generazione e co-produzione musicale che pianifica una struttura del brano prima di sintetizzare l'audio. [1][5]
- La Model Card di Google DeepMind indica che Lyria 4 genera e modifica tracce audio tra 45 secondi e circa 5 minuti, con una durata predefinita di uscita fino a 3 minuti. [2]
- Lyria 4 supporta input audio di riferimento come melodie canticchiate o registrazioni vocali, inpainting mirato di sezioni, sostituzione di stem e traduzione dei testi tra lingue senza rigenerare l'intero brano. [1][3][6]
- Lyria 4 è stato addestrato su TPU Google utilizzando JAX e ML Pathways, integra filigrane SynthID e accetta esclusivamente input di testo e audio. [2]
- Al lancio, Lyria 4 ha iniziato a essere distribuito su Google Flow Music, Gemini API, Google AI Studio, l'app Gemini per gli abbonati idonei a Google AI Ultra e Gemini per le aziende in anteprima privata. [1][2][3]

## Cronologia

- 2026-07: Google lancia Lyria 3.5 in Google Flow Music come predecessore di Lyria 4. [5][6]
- 2026-12-15: Google DeepMind e Google Labs pubblicano Lyria 4 con pianificazione del brano, input audio e modifica degli stem su Flow Music, Gemini API, AI Studio e app Gemini. [1][2][3][5][6]

## Fonti

1. Lyria 4: Evolving music generation into co-production. Google DeepMind (The Keyword). pubblicato 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/ (verificato 2026-12-16; tier 3: official site)
2. Lyria 4 - Model Card. Google DeepMind. pubblicato 2026-12-15. https://deepmind.google/models/model-cards/lyria-4/ (verificato 2026-12-16; tier 3: official site)
3. Introducing Lyria 4 in Google Flow Music. Google Labs (The Keyword). pubblicato 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/ (verificato 2026-12-16; tier 3: official site)
4. Lyria 4. Google DeepMind. https://deepmind.google/models/lyria/ (verificato 2026-12-16; tier 3: official site)
5. Lyria 4 lets you start songs with hummed melody, vocal sample as Google Flow Music gets redesign. 9to5Google. pubblicato 2026-12-15. https://9to5google.com/2026/12/15/lyria-4-music/ (verificato 2026-12-16; tier 2: academic or news)
6. Google's new Lyria 4 lets you turn an audio sample into a full song. Android Authority. pubblicato 2026-12-15. https://www.androidauthority.com/google-lyria-4-released-flow-music-3746731/ (verificato 2026-12-16; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Lyria 4." Versione 4a6da681, 2026-12-16. https://mimirwiki.com/it/wiki/lyria-4
---

Canonical page: [https://mimirwiki.com/it/wiki/lyria-4](https://mimirwiki.com/it/wiki/lyria-4)
