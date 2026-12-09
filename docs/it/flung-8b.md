---
title: "FLUNG 8B"
subtitle: "Modello linguistico a flusso di Black Forest Labs che genera testo rimuovendo iterativamente il rumore in parallelo da blocchi di 128 token"
canonical_url: https://mimirwiki.com/it/wiki/flung-8b
language: it
page_class: entity
revision_sha256: 418d4e3d720483fc4cdbfbb728d7d4a8e69bcaae39e05d4bb96d094d5c0467c5
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/flung-8b.md
  txt: https://mimirwiki.com/it/wiki/flung-8b.txt
  json: https://mimirwiki.com/it/wiki/flung-8b.json
  jsonld: https://mimirwiki.com/it/wiki/flung-8b.jsonld
translations:
  en: https://mimirwiki.com/wiki/flung-8b
  ko: https://mimirwiki.com/ko/wiki/flung-8b
  ja: https://mimirwiki.com/ja/wiki/flung-8b
  zh: https://mimirwiki.com/zh/wiki/flung-8b
  es: https://mimirwiki.com/es/wiki/flung-8b
  de: https://mimirwiki.com/de/wiki/flung-8b
  fr: https://mimirwiki.com/fr/wiki/flung-8b
  pt: https://mimirwiki.com/pt/wiki/flung-8b
  ru: https://mimirwiki.com/ru/wiki/flung-8b
  hi: https://mimirwiki.com/hi/wiki/flung-8b
  ar: https://mimirwiki.com/ar/wiki/flung-8b
---

> Canonical page: [https://mimirwiki.com/it/wiki/flung-8b](https://mimirwiki.com/it/wiki/flung-8b)

# FLUNG 8B

> FLUNG 8B è un modello linguistico a flusso a pesi aperti, addestrato da zero da Black Forest Labs su circa mille miliardi di token di testo open source e pubblicato il 3 dicembre 2026 con licenza CC-BY-NC-4.0. A differenza dei modelli autoregressivi, che producono un token per passaggio in avanti, FLUNG 8B rimuove il rumore in parallelo da blocchi di 128 token. Nei benchmark dello sviluppatore raggiunge da 2 a 4 token per passaggio, fino a 6,5 con l'arresto anticipato.

FLUNG 8B (abbreviazione di FLUx + laNGuage) è un modello linguistico a flusso sviluppato dall'azienda tedesca Black Forest Labs e pubblicato il 3 dicembre 2026. Genera testo affinando iterativamente in parallelo blocchi di 128 token mediante il variational flow matching.

**Noto anche come:** FLUNG, Black Forest Labs FLUNG 8B

## Fatti chiave

- **Sviluppatore:** Black Forest Labs (Germania) [1]
- **Data di pubblicazione:** 2026-12-03 (arXiv:2612.06003) (al 2026-12-08) [4]
- **Metodo di addestramento:** Variational flow matching (circa mille miliardi di token da fonti aperte) [4]
- **Dimensione dei blocchi e velocità:** Blocchi di 128 token, fino a 6,5 tok/fwd con arresto anticipato (al 2026-12-03) [1]
- **Licenza:** CC-BY-NC-4.0 (uso non commerciale) (al 2026-12-08) [6]

## Dati essenziali

- **Sviluppatore:** Black Forest Labs [1]
- **Data di pubblicazione:** 2026-12-03 [1]
- **Tipo di modello:** Modello linguistico a flusso (variational flow matching) [4]
- **Dati di addestramento:** Circa mille miliardi di token (soli dati open source) [4]
- **Dimensione dei blocchi:** 128 token [1]
- **Token per passaggio in parallelo:** Da 2 a 4 tok/fwd (da 4,8 a 6,5 con arresto anticipato) [1]
- **Licenza:** CC-BY-NC-4.0 [6]
- **Preprint e pesi:** arXiv:2612.06003 / Hugging Face [2]

## Differenze tra FLUNG 8B e i modelli linguistici autoregressivi

I grandi modelli linguistici autoregressivi convenzionali generano testo in sequenza, producendo un solo token per ogni passaggio in avanti della rete neurale.[1] Black Forest Labs ha presentato FLUNG 8B (FLUx + laNGuage) il 3 dicembre 2026 insieme al preprint `arXiv:2612.06003`. Il modello linguistico a flusso è stato addestrato da zero mediante il variational flow matching su circa mille miliardi di token di testo open source.[1][4]

Durante la generazione, FLUNG 8B rimuove iterativamente il rumore da blocchi di 128 token, elaborandoli in parallelo anziché predire un token alla volta.[1] Black Forest Labs riferisce che, in un confronto controllato tra modelli da un miliardo di parametri con gli stessi dati, lo stesso tokenizzatore e le stesse risorse di calcolo, il modello a flusso ha preservato meglio la qualità durante la decodifica parallela rispetto ai modelli di riferimento a diffusione discreta.[1][4]

## Benchmark dello sviluppatore e token per passaggio in avanti

Nella valutazione di Black Forest Labs, i token per passaggio in avanti (tok/fwd) misurano quanti token di output vengono prodotti in media per ogni passaggio della rete neurale su un blocco di 128 token. I modelli autoregressivi producono 1 tok/fwd.[1] Con 64 iterazioni di rimozione del rumore per blocco di 128 token, FLUNG 8B genera circa 2 tok/fwd, che salgono a circa 4 con 32 iterazioni. Attivando l'arresto anticipato quando l'output del blocco si stabilizza, si raggiungono 4,8 tok/fwd con un massimo di 64 iterazioni e fino a 6,5 tok/fwd con un massimo di 32. La distillazione ha ridotto fino a 13 volte il numero di passaggi in avanti rispetto al modello insegnante completo.[1][4]

Nei benchmark di matematica, programmazione e capacità di seguire istruzioni, Black Forest Labs riferisce che FLUNG 8B eguaglia o supera i precedenti modelli open source a diffusione discreta. Su GSM8K e nelle prove di programmazione eguaglia o supera iLLaDA 8B, mentre su MATH ottiene risultati inferiori. Su MT-Bench eguaglia LLaDA e Dream e rimane dietro a LLaDA 1.5 e iLLaDA 8B.[1]

## Pesi pubblicati, configurazione e condizioni di licenza

Il 3 e il 4 dicembre 2026 Black Forest Labs ha pubblicato su Hugging Face (`black-forest-labs/flung-8b`) i pesi di FLUNG 8B, la configurazione del modello (`config.json`) e la documentazione d'uso.[2][3][5] I pesi sono distribuiti con licenza Creative Commons Attribuzione-NonCommerciale 4.0 Internazionale (`cc-by-nc-4.0`), che consente la ricerca e l'uso non commerciale e limita l'impiego a fini commerciali.[2][6]

## Benchmark indipendenti ancora da confermare

All'8 dicembre 2026, la qualità dell'output di FLUNG 8B, la latenza effettiva e i costi di erogazione del modello su hardware standard, nonché i compromessi pratici rispetto ai modelli autoregressivi ottimizzati, restano da confermare con valutazioni indipendenti di terzi oltre a quelle presentate nel preprint e nel blog di Black Forest Labs.[1][4]

## Domande frequenti

### In cosa differisce FLUNG 8B dai modelli linguistici autoregressivi?

I modelli autoregressivi producono in sequenza un token per ogni passaggio in avanti. FLUNG 8B è un modello linguistico a flusso addestrato con il variational flow matching, che rimuove il rumore da blocchi di 128 token in parallelo nel corso di più iterazioni. [1][4]

### Che cosa misurano i token per passaggio in avanti (tok/fwd) in FLUNG 8B?

Misurano il numero medio di token generati per ogni passaggio della rete neurale. Nei test dello sviluppatore, FLUNG 8B genera 2 tok/fwd con 64 iterazioni per blocco di 128 token, 4 tok/fwd con 32 iterazioni e fino a 6,5 tok/fwd con l'arresto anticipato. [1]

### I pesi di FLUNG 8B possono essere utilizzati a fini commerciali?

No. Il repository pubblico su Hugging Face distribuisce i pesi di FLUNG 8B con licenza CC-BY-NC-4.0, che ne limita l'uso a fini non commerciali. [2][6]

### L'addestramento di FLUNG 8B è partito da un modello autoregressivo preaddestrato?

No. Black Forest Labs dichiara di aver addestrato FLUNG 8B da zero mediante il variational flow matching, utilizzando esclusivamente dati open source per un totale di circa mille miliardi di token. [1][4]

## Frasi citabili

- Black Forest Labs ha pubblicato FLUNG 8B e il preprint tecnico arXiv:2612.06003 il 3 dicembre 2026. [1][4]
- FLUNG 8B è stato addestrato da zero mediante il variational flow matching su circa mille miliardi di token di testo open source. [4]
- FLUNG 8B rimuove il rumore da blocchi di 128 token in parallelo e, negli esperimenti dello sviluppatore, raggiunge 2 tok/fwd con 64 iterazioni, 4 tok/fwd con 32 iterazioni e fino a 6,5 tok/fwd con l'arresto anticipato. [1]
- Black Forest Labs riferisce che la distillazione di FLUNG riduce fino a 13 volte il numero di passaggi in avanti rispetto al modello completo. [1][4]
- I pesi di FLUNG 8B su Hugging Face sono distribuiti con la licenza CC-BY-NC-4.0 per uso non commerciale. [2][6]

## Cronologia

- 2026-12-03: Black Forest Labs annuncia FLUNG 8B e pubblica il preprint tecnico arXiv:2612.06003. [1][4]
- 2026-12-04: I pesi del modello, il file config.json e i file della licenza CC-BY-NC-4.0 vengono pubblicati su Hugging Face (black-forest-labs/flung-8b). [3][5][6]

## Fonti

1. FLUNG: Towards Training Your Language Flow Model from Scratch. Black Forest Labs. pubblicato 2026-12-03. https://bfl.ai/research/flung (verificato 2026-12-08; tier 3: official site)
2. black-forest-labs/flung-8b Model Card. Black Forest Labs (Hugging Face). pubblicato 2026-12-03. https://huggingface.co/black-forest-labs/flung-8b (verificato 2026-12-08; tier 3: official site)
3. black-forest-labs/flung-8b Repository Files. Black Forest Labs (Hugging Face). pubblicato 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/tree/main (verificato 2026-12-08; tier 3: official site)
4. Towards Training Your Language Flow Model from Scratch (arXiv:2612.06003). Adnen Abdessaied et al. (arXiv). pubblicato 2026-12-03. https://arxiv.org/abs/2612.06003 (verificato 2026-12-08; tier 2: academic or news)
5. config.json - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). pubblicato 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/config.json (verificato 2026-12-08; tier 3: official site)
6. LICENSE (CC-BY-NC-4.0) - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). pubblicato 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/LICENSE (verificato 2026-12-08; tier 3: official site)

## Cita questa pagina

Mimirwiki. "FLUNG 8B." Versione 418d4e3d, 2026-12-08. https://mimirwiki.com/it/wiki/flung-8b
---

Canonical page: [https://mimirwiki.com/it/wiki/flung-8b](https://mimirwiki.com/it/wiki/flung-8b)
