---
title: "Theta (Weight Space Labs)"
subtitle: "Famiglia di autoencoder variazionali basati su transformer addestrata direttamente sui pesi di reti neurali"
canonical_url: https://mimirwiki.com/it/wiki/weight-space-labs-theta
language: it
page_class: entity
revision_sha256: 78b7cb914468d81a03b0bbfa5a8bfb691e5a736fcad1216162708551d530f4fa
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/weight-space-labs-theta.md
  txt: https://mimirwiki.com/it/wiki/weight-space-labs-theta.txt
  json: https://mimirwiki.com/it/wiki/weight-space-labs-theta.json
  jsonld: https://mimirwiki.com/it/wiki/weight-space-labs-theta.jsonld
translations:
  en: https://mimirwiki.com/wiki/weight-space-labs-theta
  ko: https://mimirwiki.com/ko/wiki/weight-space-labs-theta
  ja: https://mimirwiki.com/ja/wiki/weight-space-labs-theta
  zh: https://mimirwiki.com/zh/wiki/weight-space-labs-theta
  es: https://mimirwiki.com/es/wiki/weight-space-labs-theta
  de: https://mimirwiki.com/de/wiki/weight-space-labs-theta
  fr: https://mimirwiki.com/fr/wiki/weight-space-labs-theta
  pt: https://mimirwiki.com/pt/wiki/weight-space-labs-theta
  ru: https://mimirwiki.com/ru/wiki/weight-space-labs-theta
  hi: https://mimirwiki.com/hi/wiki/weight-space-labs-theta
  ar: https://mimirwiki.com/ar/wiki/weight-space-labs-theta
---

> Canonical page: [https://mimirwiki.com/it/wiki/weight-space-labs-theta](https://mimirwiki.com/it/wiki/weight-space-labs-theta)

# Theta (Weight Space Labs)

> Theta è una famiglia di autoencoder transformer a pesi aperti (200M, 1B e 3B parametri) rilasciata da Weight Space Labs l'8 dicembre 2026 con MIT License. Addestrata su 50.000 reti neurali selezionate di Hugging Face per un totale di circa 170 miliardi di token da 256 pesi, Theta comprime i pesi di un fattore 2x in uno spazio latente differenziabile per embedding di modelli, ricostruzione e ottimizzazione nello spazio latente.

Theta è una famiglia di autoencoder variazionali basati su transformer sviluppata da Weight Space Labs che codifica i pesi di reti neurali addestrate in uno spazio latente compatto e differenziabile e li decodifica di nuovo in pesi funzionali. Rilasciata l'8 dicembre 2026 con MIT License nelle taglie 200M, 1B e 3B, Theta-3B è stata addestrata su 50.000 modelli selezionati di Hugging Face.

**Noto anche come:** Theta-3B, Theta-1B, Theta-200M, Weight Space Labs Theta

## Fatti chiave

- **Sviluppatore:** Weight Space Labs (con l'Univ. di San Gallo) [1]
- **Data di rilascio:** 2026-12-08 [1]
- **Taglie dei modelli:** Theta-200M, Theta-1B, Theta-3B [3]
- **Dataset di addestramento:** 50.000 modelli Hugging Face selezionati (~170B token) [1]
- **Licenza:** MIT License [2]

## Dati essenziali

- **Sviluppatore:** Weight Space Labs (cofondatori Damian Borth, Boris Knyazev) [4]
- **Partner di ricerca:** University of St.Gallen [1]
- **Data di rilascio:** 2026-12-08 [1]
- **Checkpoint:** Theta-200M, Theta-1B, Theta-3B [3]
- **Architettura:** Autoencoder variazionale transformer (cVAE) con LAPE [1]
- **Tokenizzazione:** 256 pesi per token; latente 128-d (compressione 2x) [1]
- **Dati di addestramento:** 50.000 modelli selezionati (~170B token di pesi) da 3,2M+ [1]
- **Licenza:** MIT License (codice e checkpoint) [2]
- **Distribuzione:** GitHub (weightspacelabs/theta) e Hugging Face [2]

## Panoramica di Theta e contesto del weight space learning

Theta è una famiglia di modelli fondazionali per i pesi di reti neurali rilasciata l'8 dicembre 2026 da Weight Space Labs, una startup fondata nel 2026 dal CEO Damian Borth (University of St.Gallen) e dal CTO Boris Knyazev (University of Montreal), in collaborazione con ricercatori della University of St.Gallen.[1][4] Weight Space Labs ha dichiarato di aver ricevuto supporto computazionale da Lyceum, DCAI e Nebius, oltre a finanziamenti dalla Next Frontier AI Challenge di SPRIND, e ha pubblicato il codice (`wsl-theta`) e i checkpoint (Theta-200M, Theta-1B e Theta-3B) con MIT License su GitHub e Hugging Face.[2][3][4]

Theta si fonda sul weight space learning, un ambito di ricerca che tratta i pesi dei modelli addestrati come una modalità di dati.[1][4] Tra i suoi precursori accademici diretti figurano SANE (Schurholt et al., inviato ad arXiv il 14 giugno 2024 e accettato a ICML 2024), che ha introdotto iper-rappresentazioni sequenziali basate su token dei pesi di rete, e uno studio successivo di Falk et al. (arXiv, 2 ottobre 2025) che ha mostrato come gli encoder di pesi possano essere addestrati su modelli eterogenei provenienti da hub pubblici come Hugging Face anziché su raccolte generate in laboratorio.[1][5][6] Tali studi precedenti definiscono la genealogia scientifica ma non costituiscono una verifica indipendente dei benchmark propri di Theta.[1]

## Architettura di Theta, tokenizzazione dei pesi e LAPE

Theta impiega un'architettura simmetrica di autoencoder variazionale transformer pre-norm (cVAE) che opera su finestre di 2.048 token di pesi (524.288 pesi per finestra).[1] Ogni matrice di pesi viene suddivisa riga per riga (neurone per neurone) in token di pesi a 256 dimensioni, con riempimento a zeri quando una riga non completa l'ultimo token; in questo schema, una ResNet-50 da 25,6 milioni di parametri corrisponde a circa 100.000 token.[1] L'encoder comprime ciascun token da 256 pesi in un vettore latente gaussiano a 128 dimensioni (compressione 2x dei pesi grezzi), e il decoder ricostruisce i pesi dallo spazio latente.[1]

Per gestire 2.345 classi architetturali distinte nel dataset di addestramento senza strati equivarianti alle permutazioni progettati manualmente, Theta combina indici sinusoidali `[row, column]` con un embedding posizionale aumentato dal linguaggio (LAPE) che codifica il nome del modulo e la forma di ciascun tensore mediante un encoder testuale.[1] Un embedding testuale a 512 dimensioni della descrizione del modello modula inoltre ogni blocco del decoder tramite LayerNorm adattiva (AdaLN), omessa nel 10% dei campioni di addestramento per supportare la decodifica incondizionata.[1]

## Dataset di addestramento e scala computazionale di Theta

Weight Space Labs ha selezionato il dataset di addestramento di Theta a partire da un'istantanea dell'11 novembre 2026 comprendente oltre 3,2 milioni di repository Hugging Face.[1] Su 934.000 modelli con pesi in formato safetensors e metadati sul numero di parametri, il team ha valutato i candidati secondo quattro criteri di pari peso (popolarità, originalità, influenza e documentazione) escludendo duplicati ricaricati, checkpoint quantizzati e checkpoint superiori a 200 GB.[1]

Il dataset risultante comprende 50.000 modelli selezionati per circa 170 miliardi di token di pesi distribuiti in quattro domini bilanciati: testo, visione, visione-linguaggio (VLM) e altro (inclusi parlato, audio, policy di apprendimento per rinforzo e serie temporali), coprendo 55 delle 57 attività ufficiali delle pipeline di Hugging Face con una dimensione mediana di 282 milioni di parametri (esclusi i checkpoint LLM da 7B-70B).[1] Secondo l'articolo tecnico pubblicato il 9 dicembre 2026 dai cofondatori su Nebius Science, ogni backbone Theta è stato addestrato per 80.000 passi su 170 miliardi di token su un singolo nodo GPU 8xH100, con Theta-3B che ha richiesto circa nove giorni e mezzo in FP8.[4]

## Valutazioni riportate e limiti documentati di Theta

Weight Space Labs ha valutato i checkpoint preaddestrati di Theta su tre attività: embedding di modelli, ricostruzione di pesi compressi 2x con raffinamento e ottimizzazione nello spazio latente.[1][3] Nei 50.000 modelli di addestramento, il vicino più prossimo di un modello nello spazio latente di Theta apparteneva allo stesso dominio nel 94% dei casi senza etichette.[1][4] Su sei classificatori di visione con un'accuratezza top-1 media originale del 77,7%, Theta-3B ha raggiunto il 55,0% di accuratezza top-1 media subito dopo la decodifica e il 65,3% dopo 10 passi di raffinamento latente (per ImageNet ResNet-50, 60,4% dopo decodifica e 67,4% dopo 10 passi rispetto al 76,3% originale; per ImageNet ViT-S, 0,8% dopo decodifica e 30,6% dopo 10 passi rispetto al 79,4% originale).[3]

Nell'ottimizzazione latente (eseguendo Adam sulle variabili latenti anziché sui pesi grezzi), Theta-3B ha ottenuto un'accelerazione media geometrica di 1,46x in numero di passi rispetto ad Adam su una CNN per CIFAR-10 (2,11x; 2,81x per Theta-200M con vincolo di guscio), un piccolo ViT su CIFAR-10 (1,20x) e un Higgs MLP (1,24x).[3] Gli autori segnalano esplicitamente che la ricostruzione non è ancora priva di perdite, che le accelerazioni di addestramento non scalano ancora in modo uniforme con la dimensione del modello e che i benchmark di valutazione nello spazio dei pesi restano frammentati.[4] La qualità di ricostruzione per grandi modelli linguistici, i costi operativi in produzione e riproduzioni indipendenti di terze parti non sono stati verificati.[1][3][4]

## Domande frequenti

### Che cos'è Theta di Weight Space Labs?

Theta è una famiglia di autoencoder variazionali transformer a pesi aperti (Theta-200M, Theta-1B e Theta-3B) rilasciata l'8 dicembre 2026 con MIT License. Codifica i pesi di reti neurali addestrate in uno spazio latente compatto compresso 2x e li decodifica di nuovo in pesi funzionali. [1][2][3]

### Su quali dati è stata addestrata Theta-3B?

Theta-3B è stata addestrata su 50.000 reti neurali a pesi aperti per un totale di circa 170 miliardi di token da 256 pesi, selezionate da un'istantanea dell'11 novembre 2026 di oltre 3,2 milioni di modelli Hugging Face tra testo, visione, visione-linguaggio e altri domini. [1]

### Theta ricostruisce le reti neurali senza perdita di accuratezza?

No. Nella valutazione pubblicata da Weight Space Labs su sei modelli di visione (77,7% di accuratezza top-1 media originale), Theta-3B ha raggiunto il 55,0% subito dopo la decodifica e il 65,3% dopo 10 passi di raffinamento latente, mostrando una perdita di compressione misurabile. [3][4]

### Come gestisce Theta architetture di reti neurali diverse?

Theta divide le matrici di pesi riga per riga in token da 256 pesi e abbina indici sinusoidali riga-colonna a LAPE (embedding posizionale aumentato dal linguaggio), che codifica nome e forma di ciascun tensore con un encoder testuale per riconoscere i tipi di strato tra 2.345 classi architetturali. [1]

### Qual è il legame tra Theta, SANE e HuggingSANE?

Theta deriva direttamente da SANE (2024), che ha introdotto iper-rappresentazioni sequenziali di token di pesi, e da Falk et al. (2025, HuggingSANE), che ha addestrato encoder di pesi su modelli eterogenei di Hugging Face, scalando l'approccio a 50.000 modelli multidominio, 3B parametri, uno spazio latente variazionale e condizionamento testuale. [1][5][6]

## Frasi citabili

- Weight Space Labs ha rilasciato Theta-200M, Theta-1B e Theta-3B con MIT License l'8 dicembre 2026 su GitHub e Hugging Face. [1][2][3]
- Theta-3B è stata addestrata su 50.000 modelli selezionati di Hugging Face per circa 170 miliardi di token da 256 pesi, scelti tra oltre 3,2 milioni di repository. [1]
- Theta comprime token di pesi a 256 dimensioni in vettori latenti gaussiani a 128 dimensioni (compressione 2x) tramite un autoencoder variazionale transformer con embedding posizionali aumentati dal linguaggio (LAPE). [1]
- Nella valutazione di Weight Space Labs su sei classificatori di visione (77,7% di accuratezza top-1 media originale), Theta-3B ha raggiunto il 55,0% dopo la decodifica e il 65,3% dopo 10 passi di raffinamento latente. [3][4]
- Theta-3B è stata addestrata per 80.000 passi su 170 miliardi di token di pesi in circa nove giorni e mezzo in FP8 su un singolo nodo GPU 8xH100. [4]
- Nei test di ottimizzazione latente di Weight Space Labs, Theta-3B ha raggiunto un'accelerazione media geometrica di 1,46x in passi rispetto ad Adam su una CNN CIFAR-10, un piccolo ViT e un Higgs MLP. [3]

## Cronologia

- 2024-06-14: Schurholt, Mahoney e Borth inviano l'articolo SANE ad arXiv, introducendo rappresentazioni sequenziali basate su token dello spazio dei pesi. [5]
- 2025-10-02: Falk et al. inviano ad arXiv uno studio successivo che dimostra l'apprendimento di rappresentazioni nello spazio dei pesi su modelli eterogenei provenienti da hub pubblici come Hugging Face. [6]
- 2026-12-08: Weight Space Labs rilascia checkpoint e codice di Theta-200M, Theta-1B e Theta-3B con MIT License su GitHub e Hugging Face. [1][2][3]
- 2026-12-09: I cofondatori di Weight Space Labs, Damian Borth e Boris Knyazev, pubblicano una panoramica tecnica su Nebius Science descrivendo l'addestramento FP8 di Theta e i limiti ancora aperti. [4]

## Fonti

1. Introducing Theta. Weight Space Labs. pubblicato 2026-12-08. https://weightspacelabs.ai/theta/ (verificato 2026-12-10; tier 3: official site)
2. GitHub - weightspacelabs/theta: Theta - a foundation model of neural networks. Weight Space Labs (GitHub). https://github.com/weightspacelabs/theta (verificato 2026-12-10; tier 3: official site)
3. weightspacelabs/theta-3B - Hugging Face. Weight Space Labs (Hugging Face). https://huggingface.co/weightspacelabs/theta-3B (verificato 2026-12-10; tier 3: official site)
4. Just Weight For It. Nebius Science (Damian Borth and Boris Knyazev). pubblicato 2026-12-09. https://nebius.science/stories/theta-foundation-model (verificato 2026-12-10; tier 3: official site)
5. [2406.09997] Towards Scalable and Versatile Weight Space Learning. arXiv (Schurholt, Mahoney, Borth). pubblicato 2024-06-14. https://arxiv.org/abs/2406.09997 (verificato 2026-12-10; tier 2: academic or news)
6. [2510.02096] Learning Model Representations Using Publicly Available Model Hubs. arXiv (Falk et al.). pubblicato 2025-10-02. https://arxiv.org/abs/2510.02096 (verificato 2026-12-10; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Theta (Weight Space Labs)." Versione 78b7cb91, 2026-12-10. https://mimirwiki.com/it/wiki/weight-space-labs-theta
---

Canonical page: [https://mimirwiki.com/it/wiki/weight-space-labs-theta](https://mimirwiki.com/it/wiki/weight-space-labs-theta)
