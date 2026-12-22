---
title: "Google GNM Body"
subtitle: "Parametrisches 3D-Ganzkörpermodell in der Apache-2.0-Vorschau, Teil des GNM-Ökosystems von Google"
canonical_url: https://mimirwiki.com/de/wiki/google-gnm-body
language: de
page_class: entity
revision_sha256: a8ffa40801a7c4846df0fb3d4f0945f2d6e5618c0da86f32dfbd5d68c712ef81
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/google-gnm-body.md
  txt: https://mimirwiki.com/de/wiki/google-gnm-body.txt
  json: https://mimirwiki.com/de/wiki/google-gnm-body.json
  jsonld: https://mimirwiki.com/de/wiki/google-gnm-body.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-gnm-body
  ko: https://mimirwiki.com/ko/wiki/google-gnm-body
  ja: https://mimirwiki.com/ja/wiki/google-gnm-body
  zh: https://mimirwiki.com/zh/wiki/google-gnm-body
  es: https://mimirwiki.com/es/wiki/google-gnm-body
  fr: https://mimirwiki.com/fr/wiki/google-gnm-body
  pt: https://mimirwiki.com/pt/wiki/google-gnm-body
  ru: https://mimirwiki.com/ru/wiki/google-gnm-body
  it: https://mimirwiki.com/it/wiki/google-gnm-body
  hi: https://mimirwiki.com/hi/wiki/google-gnm-body
  ar: https://mimirwiki.com/ar/wiki/google-gnm-body
---

> Canonical page: [https://mimirwiki.com/de/wiki/google-gnm-body](https://mimirwiki.com/de/wiki/google-gnm-body)

# Google GNM Body

> Als Teil des GNM-Ökosystems (ausgesprochen wie „Genom“) kombiniert GNM Body 352 entkoppelte Identitätsdimensionen (61 skelettale Achsenskalierungen sowie 291 Oberflächen- und Teilmodi) mit dem 383-dimensionalen Gesichtsausdrucksraum von GNM Head und einem prozeduralen Skelett mit 88 Gelenken für lineares Blend-Skinning (LBS) mit Swing-Twist-Zerlegung. Es läuft nativ auf NumPy, JAX, PyTorch und TensorFlow mit Python 3.12 oder neuer (getestet mit 3.13). Diese erste Vorschau enthält keine trainierten Pose-Korrektive; Google plant, sie später ohne Änderung der API nachzuliefern.

Google GNM Body (Generative aNthropometric Model of the Human Body) ist ein quelloffenes, rein lineares, differenzierbares parametrisches 3D-Netzmodell des menschlichen Körpers. Google hat es am 21. Dezember 2026 unter der Apache-2.0-Lizenz als Vorschau veröffentlicht. Es vereint Körper, Kopf, Gesicht, Augen, Zähne, Zunge und gelenkige Hände in einer einzigen Topologie mit 37.105 Eckpunkten (Vertices).

**Auch bekannt als:** GNM Body, Generatives aNthropometrisches Modell des menschlichen Körpers (Generative aNthropometric Model of the Human Body), google/GNM

## Wichtige Fakten

- **Vorschau-Veröffentlichung:** 21. Dezember 2026 (v4.0) [4]
- **Lizenz:** Apache 2.0 [6]
- **Netztopologie:** 37.105 Vertices / 74.000 Dreiecke [3]
- **Identität / Ausdruck:** 352 Identitätsdimensionen / 383 Ausdrucksdimensionen [3]
- **Backends und Python:** NumPy, JAX, PyTorch, TF (Python 3.12+) [3]

## Grunddaten

- **Name:** Google GNM Body (Vorschau) [1]
- **Entwickler:** Google [8]
- **Ökosystem:** GNM (ausgesprochen „Genom“) [2]
- **Lizenz:** Apache 2.0 (kommerziell und Forschung) [6]
- **Vorlagenhöhe:** 1,708 m (bodenständige A-Pose) [3]
- **Vertices / Flächen:** 37.105 Vertices; 37.000 Vierecke / 74.000 Dreiecke [3]
- **Rig:** 64 Steuergelenke + 24 Twist-Hilfsgelenke = 88 LBS-Gelenke [3]
- **GitHub-Sterne (Stand 22. Dez.):** 8.092 Sterne / 726 Forks [8]

## Google GNM Body: Überblick und Ökosystem

**Google GNM Body** erweitert **GNM** (Generative aNthropometric Model, ausgesprochen `/ˈdʒiː.noʊm/` wie *Genom*), das quelloffene Ökosystem von Google für parametrische 3D-Menschmodelle und Wahrnehmungswerkzeuge. Es wird unter `google/GNM` unter **Apache 2.0** bereitgestellt (kostenlos für kommerzielle und nichtkommerzielle Nutzung).[2][4][6] Frühere Meilensteine im Repository sind der technische Bericht zu **GNM Head** (`arXiv:2607.23687`) am 28. Juli 2026 und **GNM Prediction** (monokulare Kopfinferenz und Anpassung) am 17. Dezember 2026, gefolgt von der **GNM-Body-Vorschau** am **21. Dezember 2026**.[4][5]

Die Gewichte werden über Hugging Face (`google/gnm-v4`) verteilt und mit dem Selektor `GNMVariant.BODY` neben `GNMVariant.HEAD` geladen.[7] Beide Modelle teilen dieselbe API und den 383-dimensionalen Gesichtsausdrucksraum, doch **die Identitätskoeffizienten von Head und Body sind nicht austauschbar**.[1][7] Stand 22. Dezember 2026 wies das Repository `google/GNM` (erstellt am 23. März 2026) **8.092 Sterne** und **726 Forks** aus.[8]

## Google GNM Body: Formraum und Rigging

GNM Body verwendet ein einziges Netz mit **37.105 Vertices** (37.000 Vierecke / 74.000 Dreiecke), das die Hautflächen des gesamten Körpers, Hände, Augäpfel, Zähne/Zahnfleisch und Zunge abdeckt. Die Höhe in der bodenständigen A-Pose ohne Parameter beträgt **1,708 m**.[3] Seine rein lineare Formulierung enthält keine neuronalen Schichten und trennt **352 Identitätsdimensionen** von **383 Gesichtsausdrucksdimensionen**:[1][3]

| Teilraum | Dimensionen | Geltungsbereich |
| --- | --- | --- |
| Skelettskalierung (`skel_*`) | 61 | Achsenskalierung je Knochen (5 für Rumpf, Hals und Kopf, 48 für Arm, Hand und Finger, 8 für Bein, Fuß und Zehen) |
| Restliche Körperidentität (`body_000..099`) | 100 | Weichteil- und Körperbauverformungen auf festem Skelett |
| Kopf-Identitätsdeltas | 183 | Gesicht und Kopf (100), Zähne und Zahnfleisch (80), Augäpfel (3) |
| Hand-Identitätsdeltas (`hand_000..007`) | 8 | Bilaterale, orthogonale Handmodi |
| Gesichtsausdrücke (mit Head geteilt) | 383 | Linkes und rechtes Auge (je 100), untere Gesichtshälfte (150), Zunge (32), Pupille (1) |

Für die Artikulation (**195 Freiheitsgrade**) kombiniert GNM Body **64 knochenausgerichtete Steuergelenke** mit **24 prozedural berechneten Swing-Twist-Hilfsgelenken** (insgesamt **88 LBS-Gelenke**), um den Bonbonpapier-Effekt (candy-wrapper collapse) bei Gliedmaßendrehungen zu verringern.[1][3] Eine Matrix `skeletal_pca_mapping` mit 61 × 61 erlaubt Entwicklern, korrelierte menschliche Proportionen aus standardnormalverteilten Latenzvariablen zu ziehen oder einzelne Knochenlängen direkt zu bearbeiten.[3]

## Einschränkungen der Google-GNM-Body-Vorschau und Einrichtung

Die GNM-Body-Anleitung legt **Python 3.12+** fest (die Hauptseite des Ökosystems vermerkt Tests mit **Python 3.13**) und bietet native Backends für **NumPy, JAX, PyTorch und TensorFlow** mit beliebigen Batch-Dimensionen.[2][3]

Google enthält auf der Projektseite einen ausdrücklichen **Hinweis zur Modellvorschau**: Diese erste Veröffentlichung kommt **ohne trainierte Pose-Korrektive** aus und stützt sich allein auf lineares Blend-Skinning (LBS) mit dem Rig aus 88 Gelenken mit Swing-Twist-Zerlegung.[1] Google erklärt, trainierte Pose-Korrektive sollen in einer künftigen Version **ohne Änderung der API** folgen, sodass frühe Anwender problemlos aktualisieren können.[1]

## Nicht bestätigte Punkte zu Google GNM Body

Die offizielle Dokumentation vom 22. Dezember 2026 nennt weder einen **Veröffentlichungstermin für trainierte Pose-Korrektive** noch ein **Wahrnehmungs- und Anpassungsmodell für den gesamten Körper** (vergleichbar mit GNM Head Prediction) noch **quantitative Genauigkeitsbenchmarks** im Vergleich zu Drittanbieter-Körpermodellen wie SMPL-X oder MHR.[1][4][5]

## Häufig gestellte Fragen

### Was ist Google GNM Body?

Google GNM Body ist ein quelloffenes, differenzierbares parametrisches 3D-Modell des gesamten menschlichen Körpers. Es erschien am 21. Dezember 2026 als Vorschau unter der Apache-2.0-Lizenz und vereint Körper, Gesicht, Hände, Zähne, Augen und Zunge in einem einzigen Netz mit 37.105 Vertices. [3][4]

### Können Identitätskoeffizienten von GNM Head direkt in GNM Body verwendet werden?

Nein. GNM Body teilt sich zwar dieselbe API und den 383-dimensionalen Gesichtsausdrucksraum mit GNM Head, sein Identitätsraum ist jedoch unabhängig, weshalb die Identitätskoeffizienten nicht austauschbar sind. [1][7]

### Wovor warnt der Hinweis zur GNM-Body-Vorschau?

Die Vorschau enthält keine trainierten Pose-Korrektive (und somit keine neuronalen Schichten) und verwendet lineares Blend-Skinning mit einem Rig aus 88 Gelenken mit Swing-Twist-Zerlegung. Google plant, trainierte Pose-Korrektive später hinzuzufügen, ohne die API zu brechen. [1][3]

### Welche Frameworks und Python-Versionen werden unterstützt?

GNM Body bietet native Backends für NumPy, JAX, PyTorch und TensorFlow und setzt Python 3.12 oder neuer voraus (getestet mit Python 3.13). [2][3]

### Ist GNM Body für kommerzielle Projekte zulässig?

Ja. Das Repository google/GNM und die Hugging-Face-Veröffentlichung v4.0 stehen unter der freizügigen Apache-2.0-Lizenz, die sowohl Forschung als auch kommerzielle Anwendungen abdeckt. [2][6][7]

## Zitierfähige Sätze

- Google hat die GNM-Body-Vorschau am 21. Dezember 2026 im Apache-2.0-Repository google/GNM veröffentlicht. [4][6]
- GNM Body stellt Körper, Hände, Augen, Zähne/Zahnfleisch und Zunge in einem einzigen Netz mit 37.105 Vertices (74.000 Dreiecke) und einer A-Pose-Vorlage von 1,708 m dar. [3]
- Das Modell entkoppelt 352 Identitätsdimensionen (61 skelettale, 100 Körper, 183 Kopf, 8 Hand) von 383 Gesichtsausdrucksdimensionen, die mit GNM Head geteilt werden. [1][3]
- Die Posenartikulation nutzt 64 knochenausgerichtete Steuergelenke und 24 prozedurale Swing-Twist-Hilfsgelenke (88 LBS-Gelenke, 195 Freiheitsgrade). [3]
- Die Vorschau kommt ohne trainierte Pose-Korrektive aus und stützt sich auf lineares Blend-Skinning; Google plant, Pose-Korrektive später ohne Änderung der API hinzuzufügen. [1]
- GNM Body unterstützt NumPy, JAX, PyTorch und TensorFlow unter Python 3.12+ (getestet mit 3.13). [2][3]

## Zeitleiste

- 2026-03-23: Das GitHub-Repository google/GNM wurde erstellt. [8]
- 2026-07-28: Der offizielle technische Bericht zu GNM Head wurde veröffentlicht (arXiv:2607.23687). [4]
- 2026-12-17: Die Wahrnehmungs-Pipeline GNM Prediction wurde für GNM Head veröffentlicht. [4][5]
- 2026-12-21: Die GNM-Body-Vorschau wurde unter Apache 2.0 mit den v4.0-Gewichten auf Hugging Face veröffentlicht. [4][7]

## Quellen

1. GNM Body: A Generative Anthropometric Model of the Human Body. Google. https://google.github.io/GNM/body/index.html (geprüft 2026-12-22; tier 3: official site)
2. GNM: The blueprint of digital humans. Google. https://google.github.io/GNM/ (geprüft 2026-12-22; tier 3: official site)
3. README_BODY.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/shape/README_BODY.md (geprüft 2026-12-22; tier 3: official site)
4. README.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/README.md (geprüft 2026-12-22; tier 3: official site)
5. GNM Prediction README (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/prediction/README.md (geprüft 2026-12-22; tier 3: official site)
6. LICENSE (Apache 2.0, google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/LICENSE (geprüft 2026-12-22; tier 3: official site)
7. google/gnm-v4 model card. Google (Hugging Face). https://huggingface.co/google/gnm-v4 (geprüft 2026-12-22; tier 3: official site)
8. google/GNM Repository Metadata. GitHub API. https://api.github.com/repos/google/GNM (geprüft 2026-12-22; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Google GNM Body." Version a8ffa408, 2026-12-22. https://mimirwiki.com/de/wiki/google-gnm-body
---

Canonical page: [https://mimirwiki.com/de/wiki/google-gnm-body](https://mimirwiki.com/de/wiki/google-gnm-body)
