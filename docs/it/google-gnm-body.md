---
title: "Google GNM Body"
subtitle: "Modello parametrico 3D del corpo intero in anteprima, con licenza Apache 2.0, nell'ecosistema GNM di Google"
canonical_url: https://mimirwiki.com/it/wiki/google-gnm-body
language: it
page_class: entity
revision_sha256: 7773b440583bdf56430a51aa021e42346dc62b3e2115e800c8a3663e0669e653
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/google-gnm-body.md
  txt: https://mimirwiki.com/it/wiki/google-gnm-body.txt
  json: https://mimirwiki.com/it/wiki/google-gnm-body.json
  jsonld: https://mimirwiki.com/it/wiki/google-gnm-body.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-gnm-body
  ko: https://mimirwiki.com/ko/wiki/google-gnm-body
  ja: https://mimirwiki.com/ja/wiki/google-gnm-body
  zh: https://mimirwiki.com/zh/wiki/google-gnm-body
  es: https://mimirwiki.com/es/wiki/google-gnm-body
  de: https://mimirwiki.com/de/wiki/google-gnm-body
  fr: https://mimirwiki.com/fr/wiki/google-gnm-body
  pt: https://mimirwiki.com/pt/wiki/google-gnm-body
  ru: https://mimirwiki.com/ru/wiki/google-gnm-body
  hi: https://mimirwiki.com/hi/wiki/google-gnm-body
  ar: https://mimirwiki.com/ar/wiki/google-gnm-body
---

> Canonical page: [https://mimirwiki.com/it/wiki/google-gnm-body](https://mimirwiki.com/it/wiki/google-gnm-body)

# Google GNM Body

> Parte dell'ecosistema GNM (pronunciato come 'genome'), GNM Body abbina 352 dimensioni di identità disaccoppiate (61 modalità assiali scheletriche più 291 modalità di superficie e di parte) allo spazio delle espressioni facciali di GNM Head (383 dimensioni) e a un rig con skinning lineare (LBS) procedurale swing-twist a 88 giunti. Funziona nativamente con NumPy, JAX, PyTorch e TensorFlow, con Python 3.12+ (testato su 3.13). Questa prima anteprima non include correttivi di posa addestrati, che Google prevede di aggiungere in seguito senza modificare l'API.

Google GNM Body (Generative aNthropometric Model of the Human Body) è un modello mesh 3D parametrico del corpo intero, open source, puramente lineare e differenziabile, rilasciato in anteprima da Google il 21 dicembre 2026 con licenza Apache 2.0. Unifica corpo, testa, volto, occhi, denti, lingua e mani articolate in un'unica topologia da 37.105 vertici.

**Noto anche come:** GNM Body, Modello antropometrico generativo del corpo umano (Generative aNthropometric Model of the Human Body), google/GNM

## Fatti chiave

- **Rilascio in anteprima:** 21 dicembre 2026 (v4.0) [4]
- **Licenza:** Apache 2.0 [6]
- **Topologia della mesh:** 37.105 vertici / 74.000 triangoli [3]
- **Identità / espressioni:** 352 dimensioni di identità / 383 dimensioni di espressione [3]
- **Backend e Python:** NumPy, JAX, PyTorch, TF (Python 3.12+) [3]

## Dati essenziali

- **Nome:** Google GNM Body (anteprima) [1]
- **Sviluppatore:** Google [8]
- **Ecosistema:** GNM (pronunciato 'genome') [2]
- **Licenza:** Apache 2.0 (uso commerciale e di ricerca) [6]
- **Altezza del template:** 1,708 m (posa a A con piedi a terra) [3]
- **Vertici / facce:** 37.105 vertici; 37.000 quad / 74.000 triangoli [3]
- **Rig:** 64 giunti di controllo + 24 giunti ausiliari di torsione = 88 giunti LBS [3]
- **Stelle su GitHub (al 22 dicembre):** 8.092 stelle / 726 fork [8]

## Panoramica di Google GNM Body ed ecosistema

**Google GNM Body** estende **GNM** (Generative aNthropometric Model, pronunciato `/ˈdʒiː.noʊm/` come *genome*), l'ecosistema open source di Google per modelli 3D parametrici del corpo umano e strumenti di percezione, ospitato in `google/GNM` con licenza **Apache 2.0** (gratuito per uso commerciale e non commerciale).[2][4][6] Tra le tappe precedenti del repository figurano il rapporto tecnico su **GNM Head** (`arXiv:2607.23687`) del 28 luglio 2026 e **GNM Prediction** (inferenza e fitting monoculare della testa) del 17 dicembre 2026, seguiti dall'anteprima di **GNM Body** il **21 dicembre 2026**.[4][5]

I pesi sono distribuiti tramite Hugging Face (`google/gnm-v4`) usando il selettore `GNMVariant.BODY` insieme a `GNMVariant.HEAD`.[7] Sebbene entrambi i modelli condividano la stessa API e lo stesso spazio di espressioni facciali a 383 dimensioni, **i coefficienti di identità di Head e Body non sono intercambiabili**.[1][7] Al 22 dicembre 2026, il repository `google/GNM` (creato il 23 marzo 2026) contava **8.092 stelle** e **726 fork**.[8]

## Spazio delle forme e rigging di Google GNM Body

GNM Body usa un'unica mesh da **37.105 vertici** (37.000 quad / 74.000 triangoli) che copre la pelle di tutto il corpo, le mani, i bulbi oculari, denti e gengive e la lingua, con un'altezza del template in posa a A con piedi a terra, senza parametri, di **1,708 m**.[3] La sua formulazione puramente lineare non contiene alcun livello neurale e separa **352 dimensioni di identità** da **383 dimensioni di espressione facciale**:[1][3]

| Sottospazio | Dimensioni | Ambito |
| --- | --- | --- |
| Scala dello scheletro (`skel_*`) | 61 | Scale assiali per osso (5 per busto, collo e testa, 48 per braccio, mano e dita, 8 per gamba, piede e dita dei piedi) |
| Identità corporea residua (`body_000..099`) | 100 | Deformazioni di tessuti molli e corporatura su scheletro fisso |
| Delta di identità della testa | 183 | Viso e testa (100), denti e gengive (80), bulbi oculari (3) |
| Delta di identità delle mani (`hand_000..007`) | 8 | Modalità ortogonali bilaterali per le mani |
| Espressioni facciali (condivise con Head) | 383 | Occhi sinistro e destro (100 ciascuno), parte inferiore del viso (150), lingua (32), pupilla (1) |

Per l'articolazione (**195 gradi di libertà, DoF**), GNM Body abbina **64 giunti di controllo allineati alle ossa** a **24 giunti ausiliari procedurali di swing-twist** (per un totale di **88 giunti LBS**) per ridurre il collasso tipo 'candy-wrapper' nelle torsioni degli arti.[1][3] Una matrice `skeletal_pca_mapping` 61 × 61 permette agli sviluppatori di campionare proporzioni umane correlate da latenti normali standard oppure di modificare direttamente la lunghezza di singole ossa.[3]

## Limiti dell'anteprima di Google GNM Body e requisiti

La guida di GNM Body specifica **Python 3.12+** (la pagina principale dell'ecosistema indica test su **Python 3.13**) e fornisce backend nativi per **NumPy, JAX, PyTorch e TensorFlow** con dimensioni di batch arbitrarie.[2][3]

Google include un esplicito **avviso di anteprima del modello** nella pagina del progetto: questa release iniziale viene distribuita **senza correttivi di posa addestrati** e si basa esclusivamente sullo skinning lineare (LBS) con il rig swing-twist a 88 giunti.[1] Google afferma che i correttivi di posa addestrati arriveranno in una release futura **senza modificare l'API**, consentendo ai primi utilizzatori di aggiornare senza interruzioni.[1]

## Elementi non confermati di Google GNM Body

Alla data del 22 dicembre 2026, la documentazione ufficiale non specifica una **data di rilascio dei correttivi di posa addestrati**, né un **modello completo di percezione e fitting del corpo** paragonabile a GNM Head Prediction, né **benchmark quantitativi di accuratezza** che confrontino GNM Body con modelli parametrici del corpo di terze parti come SMPL-X o MHR.[1][4][5]

## Domande frequenti

### Che cos'è Google GNM Body?

Google GNM Body è un modello 3D parametrico del corpo intero, open source e differenziabile, rilasciato in anteprima il 21 dicembre 2026. Combina corpo, volto, mani, denti, occhi e lingua in un'unica mesh da 37.105 vertici con licenza Apache 2.0. [3][4]

### I coefficienti di identità di GNM Head possono essere usati direttamente in GNM Body?

No. Sebbene GNM Body condivida la stessa API e lo stesso spazio di espressioni facciali a 383 dimensioni di GNM Head, il suo spazio di identità è indipendente e i coefficienti di identità non sono intercambiabili. [1][7]

### Di cosa avverte l'avviso di anteprima di GNM Body?

L'anteprima viene distribuita senza correttivi di posa addestrati (nessun livello neurale) e usa lo skinning lineare con un rig swing-twist a 88 giunti. Google prevede di aggiungere in seguito i correttivi di posa addestrati senza interrompere l'API. [1][3]

### Quali framework di machine learning e versioni di Python sono supportati?

GNM Body offre backend nativi per NumPy, JAX, PyTorch e TensorFlow e richiede Python 3.12+ (testato su Python 3.13). [2][3]

### GNM Body può essere usato in progetti commerciali?

Sì. Il repository google/GNM e la release v4.0 su Hugging Face sono distribuiti con la licenza permissiva Apache 2.0, che copre sia l'uso di ricerca sia quello commerciale. [2][6][7]

## Frasi citabili

- Google ha rilasciato l'anteprima di GNM Body il 21 dicembre 2026, nel repository google/GNM con licenza Apache 2.0. [4][6]
- GNM Body rappresenta il corpo intero, le mani, gli occhi, i denti e le gengive e la lingua in un'unica mesh da 37.105 vertici (74.000 triangoli) con un template in posa a A di 1,708 m. [3]
- Il modello separa 352 dimensioni di identità (61 scheletriche, 100 corporee, 183 della testa, 8 delle mani) da 383 dimensioni di espressione facciale condivise con GNM Head. [1][3]
- L'articolazione della posa usa 64 giunti di controllo allineati alle ossa e 24 giunti ausiliari procedurali di swing-twist (88 giunti LBS, 195 DoF). [3]
- L'anteprima viene distribuita senza correttivi di posa addestrati e si basa sullo skinning lineare; Google prevede di aggiungere i correttivi di posa in seguito senza modificare l'API. [1]
- GNM Body supporta NumPy, JAX, PyTorch e TensorFlow con Python 3.12+ (testato su 3.13). [2][3]

## Cronologia

- 2026-03-23: Creazione del repository GitHub google/GNM. [8]
- 2026-07-28: Pubblicazione del rapporto tecnico ufficiale su GNM Head (arXiv:2607.23687). [4]
- 2026-12-17: Rilascio dello stack di percezione GNM Prediction per GNM Head. [4][5]
- 2026-12-21: Rilascio in anteprima di GNM Body con licenza Apache 2.0 e pesi v4.0 su Hugging Face. [4][7]

## Fonti

1. GNM Body: A Generative Anthropometric Model of the Human Body. Google. https://google.github.io/GNM/body/index.html (verificato 2026-12-22; tier 3: official site)
2. GNM: The blueprint of digital humans. Google. https://google.github.io/GNM/ (verificato 2026-12-22; tier 3: official site)
3. README_BODY.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/shape/README_BODY.md (verificato 2026-12-22; tier 3: official site)
4. README.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/README.md (verificato 2026-12-22; tier 3: official site)
5. GNM Prediction README (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/prediction/README.md (verificato 2026-12-22; tier 3: official site)
6. LICENSE (Apache 2.0, google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/LICENSE (verificato 2026-12-22; tier 3: official site)
7. google/gnm-v4 model card. Google (Hugging Face). https://huggingface.co/google/gnm-v4 (verificato 2026-12-22; tier 3: official site)
8. google/GNM Repository Metadata. GitHub API. https://api.github.com/repos/google/GNM (verificato 2026-12-22; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Google GNM Body." Versione 7773b440, 2026-12-22. https://mimirwiki.com/it/wiki/google-gnm-body
---

Canonical page: [https://mimirwiki.com/it/wiki/google-gnm-body](https://mimirwiki.com/it/wiki/google-gnm-body)
