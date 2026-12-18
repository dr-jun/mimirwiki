---
title: "Congettura di Beal"
subtitle: "Congettura di teoria dei numeri che generalizza l'ultimo teorema di Fermat, secondo cui le soluzioni intere positive di x^i + y^j = z^k con i, j, k >= 3 condividono un fattore primo comune"
canonical_url: https://mimirwiki.com/it/wiki/beal-conjecture
language: it
page_class: entity
revision_sha256: c36292ad6db8290a1968c3992d0f5740e2c0707c25b099dfccb6fe21836ac731
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/beal-conjecture.md
  txt: https://mimirwiki.com/it/wiki/beal-conjecture.txt
  json: https://mimirwiki.com/it/wiki/beal-conjecture.json
  jsonld: https://mimirwiki.com/it/wiki/beal-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/beal-conjecture
  ko: https://mimirwiki.com/ko/wiki/beal-conjecture
  ja: https://mimirwiki.com/ja/wiki/beal-conjecture
  zh: https://mimirwiki.com/zh/wiki/beal-conjecture
  es: https://mimirwiki.com/es/wiki/beal-conjecture
  de: https://mimirwiki.com/de/wiki/beal-conjecture
  fr: https://mimirwiki.com/fr/wiki/beal-conjecture
  pt: https://mimirwiki.com/pt/wiki/beal-conjecture
  ru: https://mimirwiki.com/ru/wiki/beal-conjecture
  hi: https://mimirwiki.com/hi/wiki/beal-conjecture
  ar: https://mimirwiki.com/ar/wiki/beal-conjecture
---

> Canonical page: [https://mimirwiki.com/it/wiki/beal-conjecture](https://mimirwiki.com/it/wiki/beal-conjecture)

# Congettura di Beal

> Il 14 dicembre 2026, OpenAI ha pubblicato un preprint di 45 pagine ('Beal's conjecture and primes of order three') e i relativi file di formalizzazione in Lean nel proprio repository openai/math rivendicando una dimostrazione della congettura di Beal. Entro il 15 dicembre 2026, il matematico del MIT Andrew Sutherland ha pubblicato verifiche che confermano che i moduli Lean di OpenAI compilano e superano i controlli automatici di esportazione, osservando al contempo che la dimostrazione in Lean differisce da quella dell'articolo e che la revisione paritaria indipendente e la valutazione per il premio restano in sospeso.

La congettura di Beal è una congettura di teoria dei numeri secondo cui, se x^i + y^j = z^k per interi positivi x, y, z ed esponenti interi i, j, k >= 3, allora x, y e z devono condividere un divisore primo comune. Formulata nel 1993 da Andrew Beal (e indipendentemente da Tijdeman e Zagier nel 1994), generalizza l'ultimo teorema di Fermat ed è dotata di un premio di 1 milione di dollari per una dimostrazione sottoposta a revisione paritaria o un controesempio.

**Noto anche come:** Beal Conjecture, Congettura di Tijdeman-Zagier, Congettura di Mauldin

## Fatti chiave

- **Enunciato:** Se x^i + y^j = z^k (i,j,k >= 3), allora MCD(x,y,z) > 1 [1]
- **Origine:** Andrew Beal (1993; annunciata nel 1997); Tijdeman e Zagier (1994) [1]
- **Premio Beal:** 1 milione di dollari per una dimostrazione sottoposta a revisione paritaria o un controesempio [5]
- **Preprint del 14 dic. 2026:** Manoscritto OpenAI di 45 pagine + formalizzazione Lean in openai/math (al 2026-12-16) [1]
- **Stato verifica MIT:** Compilazione isolata in Lean v4.34.1 e controlli di esportazione superati (15 dic.) (al 2026-12-15) [4]

## Dati essenziali

- **Nome del problema:** Congettura di Beal (Beal Conjecture) [1]
- **Campo:** Teoria dei numeri (equazioni diofantee) [1]
- **Equazione:** x^i + y^j = z^k (interi positivi; i, j, k >= 3) [1]
- **Formulazione:** 1993 (Andrew Beal); 1994 (Tijdeman-Zagier) [1]
- **Premio:** 1.000.000 di dollari (Premio Beal, richiede dimostrazione con revisione paritaria) [5]
- **Preprint recente:** OpenAI (14 dicembre 2026; 45 pagine + codice Lean) [1]
- **Stato revisione paritaria:** In attesa di revisione matematica indipendente tra pari (al 16 dic. 2026) [6]

## Enunciato della congettura di Beal e rapporto con l'ultimo teorema di Fermat

La congettura di Beal afferma che se gli interi positivi x, y e z soddisfano x^i + y^j = z^k con esponenti interi i, j, k >= 3, allora qualche numero primo divide tutte e tre le basi x, y e z.[1][5] In modo equivalente, l'equazione non ha soluzioni in interi positivi coprimi a due a due quando tutti e tre gli esponenti sono almeno 3.[1][5] Ad esempio, 3^3 + 6^3 = 3^5 (27 + 216 = 243) e 2^3 + 2^3 = 2^4 (8 + 8 = 16) condividono ciascuna un fattore primo comune (rispettivamente 3 e 2).[5]

Nel caso particolare di esponenti uguali (i = j = k >= 3), la congettura è equivalente all'ultimo teorema di Fermat.[1] Andrew Beal formulò il problema nell'estate del 1993 e lo annunciò nel 1997 con un premio in denaro (successivamente portato a 1 milione di dollari) per una dimostrazione sottoposta a revisione paritaria o un controesempio; la stessa congettura fu attribuita indipendentemente a Robert Tijdeman e Don Zagier nel 1994.[1][5][6]

## Preprint di OpenAI di dicembre 2026 e risultati rivendicati

Il 14 dicembre 2026, OpenAI ha pubblicato un preprint di 45 pagine intitolato *Beal's conjecture and primes of order three* insieme ai materiali di formalizzazione e verifica in Lean nel proprio repository pubblico GitHub `openai/math`.[1][2][3] Nell'abstract, OpenAI rivendica una dimostrazione della congettura di Beal (e di conseguenza una nuova dimostrazione dell'ultimo teorema di Fermat), nonché soluzioni per l'equazione di Nagell-Ljunggren negli interi positivi e per l'equazione di Catalan con segno sui razionali.[1] Il manoscritto impernia il proprio passaggio analitico centrale su limiti per i numeri primi che compaiono di ordine tre nelle somme primitive di interi 3-pieni (3-full).[1]

## Controlli di verifica Lean del MIT e stato della revisione paritaria

Il 15 dicembre 2026, il matematico del MIT Andrew Sutherland ha pubblicato un registro pubblico di verifica per il commit `d8a83e95f278` di `openai/math` (Lean v4.34.1), distinguendo tra la formalizzazione verificata automaticamente in Lean e il manoscritto leggibile da esseri umani.[4]

| Aspetto di verifica | Stato registrato (15-16 dicembre 2026) | Fonte |
| --- | --- | --- |
| Compilazione Lean in sandbox | Superata (Lean v4.34.1, 194 secondi, 0 errori, 0 panic) | [4] |
| Verificatori di esportazione | Superati in sequenza (dopo che una prima esecuzione parallela aveva esaurito la memoria); si basa su ampi calcoli finiti del kernel | [4] |
| Allineamento articolo vs. Lean | Il documento di ambito di OpenAI segnala che la dimostrazione Lean della congettura di Beal differisce dalla dimostrazione dell'articolo allegato | [4] |
| Revisione paritaria indipendente | Non ancora completata; AFP/Omni hanno riferito che la dimostrazione rivendicata attende una revisione indipendente da parte di matematici | [6] |

## Ambito della congettura di Beal ed elementi non verificati

Questo articolo si basa sul preprint di OpenAI del 14 dicembre 2026, sul repository `openai/math` e relativo README di verifica, sulla pagina sullo stato di verifica del MIT di Andrew Sutherland del 15 dicembre, sulla spiegazione matematica di Maths Spelled Out e sul resoconto di Omni del 16 dicembre che cita AFP.[1][2][3][4][5][6]

Al 16 dicembre 2026, restano non confermate la revisione matematica indipendente tra pari dell'articolo completo e della formalizzazione, la verifica della corrispondenza tra l'enunciato formale con gli assiomi e la congettura pubblicata, nonché qualsiasi assegnazione formale del Premio Beal.[4][6]

## Domande frequenti

### Che cosa afferma la congettura di Beal?

Afferma che se x^i + y^j = z^k vale negli interi positivi con esponenti i, j, k tutti almeno pari a 3, allora x, y e z devono condividere un fattore primo comune. [1][5]

### In che modo la congettura di Beal è collegata all'ultimo teorema di Fermat?

Quando tutti e tre gli esponenti sono uguali (i = j = k >= 3), la congettura di Beal implica ed è equivalente all'ultimo teorema di Fermat. [1][4]

### Che cosa ha pubblicato OpenAI il 14 dicembre 2026?

OpenAI ha pubblicato un preprint di 45 pagine ('Beal's conjecture and primes of order three') e codice di formalizzazione in Lean nel proprio repository GitHub openai/math rivendicando una dimostrazione della congettura. [1][2][3]

### Che cosa ha confermato il registro di verifica del MIT del 15 dicembre 2026 e che cosa resta aperto?

Il matematico del MIT Andrew Sutherland ha riferito che la compilazione in sandbox con Lean v4.34.1 e i controlli sequenziali di esportazione sono stati superati, osservando però che la dimostrazione Lean differisce da quella dell'articolo e si basa su grandi calcoli finiti del kernel; la revisione paritaria indipendente e la valutazione del premio non sono ancora avvenute. [4][6]

## Frasi citabili

- La congettura di Beal afferma che se gli interi positivi x, y, z soddisfano x^i + y^j = z^k con interi i, j, k >= 3, allora x, y e z condividono un divisore primo comune. [1][5]
- Formulata da Andrew Beal nel 1993 (e indipendentemente da Tijdeman e Zagier nel 1994), la congettura generalizza l'ultimo teorema di Fermat e prevede un premio di 1 milione di dollari per una dimostrazione sottoposta a revisione paritaria o un controesempio. [1][5][6]
- Il 14 dicembre 2026, OpenAI ha pubblicato un preprint di 45 pagine ('Beal's conjecture and primes of order three') e file di verifica in Lean su github.com/openai/math rivendicando una dimostrazione. [1][2][3]
- Il 15 dicembre 2026, il matematico del MIT Andrew Sutherland ha riferito che i moduli Lean v4.34.1 di OpenAI hanno superato la compilazione in sandbox e i controlli sequenziali di esportazione, precisando che la dimostrazione Lean differisce dall'articolo allegato. [4]
- Al 16 dicembre 2026, la dimostrazione rivendicata da OpenAI non aveva ancora completato una revisione matematica indipendente tra pari né alcuna aggiudicazione del Premio Beal. [6]

## Cronologia

- 1993: Andrew Beal formula la congettura (annunciata pubblicamente nel 1997 con un premio in denaro; Tijdeman e Zagier formulano la stessa congettura nel 1994). [1][5]
- 2026-12-14: OpenAI pubblica il preprint di 45 pagine 'Beal's conjecture and primes of order three' e i file di formalizzazione in Lean su github.com/openai/math. [1][2][3]
- 2026-12-15: Il matematico del MIT Andrew Sutherland pubblica risultati di verifica che confermano il superamento della compilazione in sandbox di Lean v4.34.1 e dei controlli di esportazione, segnalando differenze rispetto all'articolo. [4]

## Fonti

1. Beal's conjecture and primes of order three (Preprint PDF). OpenAI (via alphaXiv). pubblicato 2026-12-14. https://www.alphaxiv.org/abs/2612.beals-conjecture-and-primes-of-order-three.pdf (verificato 2026-12-16; tier 2: academic or news)
2. openai/math Public Repository. OpenAI (GitHub). https://github.com/openai/math (verificato 2026-12-16; tier 3: official site)
3. Verification README: Beal's conjecture and primes of order three. OpenAI (GitHub). https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/verification/README.md (verificato 2026-12-16; tier 3: official site)
4. Beal's conjecture and Fermat's Last Theorem: verification status. Andrew Sutherland, Massachusetts Institute of Technology (MIT). pubblicato 2026-12-15. https://math.mit.edu/~drew/beal/ (verificato 2026-12-16; tier 2: academic or news)
5. Beal conjecture. Maths Spelled Out. pubblicato 2026-12-15. https://www.matweb.cz/en/beal-conjecture/ (verificato 2026-12-16; tier 2: academic or news)
6. Open AI pastar sig ha lost ett kant matteproblem igen. Omni (citing AFP). pubblicato 2026-12-16. https://omni.se/openai-pastar-sig-ha-lost-ett-kant-matteproblem-igen/a/8PBp5d (verificato 2026-12-16; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Congettura di Beal." Versione c36292ad, 2026-12-16. https://mimirwiki.com/it/wiki/beal-conjecture
---

Canonical page: [https://mimirwiki.com/it/wiki/beal-conjecture](https://mimirwiki.com/it/wiki/beal-conjecture)
