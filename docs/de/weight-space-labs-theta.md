---
title: "Theta (Weight Space Labs)"
subtitle: "Familie von Transformer-Variations-Autoencodern, direkt auf Gewichten neuronaler Netze trainiert"
canonical_url: https://mimirwiki.com/de/wiki/weight-space-labs-theta
language: de
page_class: entity
revision_sha256: 88938e85d04e7ba1d42f89afb9fbb0b9d66e5719e27f59cdc7a92da72b5130ff
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/weight-space-labs-theta.md
  txt: https://mimirwiki.com/de/wiki/weight-space-labs-theta.txt
  json: https://mimirwiki.com/de/wiki/weight-space-labs-theta.json
  jsonld: https://mimirwiki.com/de/wiki/weight-space-labs-theta.jsonld
translations:
  en: https://mimirwiki.com/wiki/weight-space-labs-theta
  ko: https://mimirwiki.com/ko/wiki/weight-space-labs-theta
  ja: https://mimirwiki.com/ja/wiki/weight-space-labs-theta
  zh: https://mimirwiki.com/zh/wiki/weight-space-labs-theta
  es: https://mimirwiki.com/es/wiki/weight-space-labs-theta
  fr: https://mimirwiki.com/fr/wiki/weight-space-labs-theta
  pt: https://mimirwiki.com/pt/wiki/weight-space-labs-theta
  ru: https://mimirwiki.com/ru/wiki/weight-space-labs-theta
  it: https://mimirwiki.com/it/wiki/weight-space-labs-theta
  hi: https://mimirwiki.com/hi/wiki/weight-space-labs-theta
  ar: https://mimirwiki.com/ar/wiki/weight-space-labs-theta
---

> Canonical page: [https://mimirwiki.com/de/wiki/weight-space-labs-theta](https://mimirwiki.com/de/wiki/weight-space-labs-theta)

# Theta (Weight Space Labs)

> Theta ist eine Open-Weight-Familie von Transformer-Autoencodern (200M, 1B und 3B Parameter), die Weight Space Labs am 8. Dezember 2026 unter der MIT License veröffentlicht hat. Trainiert auf 50.000 kuratierten Hugging-Face-Netzen mit insgesamt rund 170 Milliarden Tokens zu je 256 Gewichten, komprimiert Theta Gewichte um den Faktor 2 in einen differenzierbaren latenten Raum für Modell-Embeddings, Rekonstruktion und Optimierung im latenten Raum.

Theta ist eine von Weight Space Labs entwickelte Familie von Transformer-Variations-Autoencodern, die trainierte Gewichte neuronaler Netze in einen kompakten, differenzierbaren latenten Raum kodiert und wieder in funktionsfähige Gewichte dekodiert. Am 8. Dezember 2026 unter der MIT License in den Größen 200M, 1B und 3B veröffentlicht, wurde Theta-3B auf 50.000 kuratierten Hugging-Face-Modellen trainiert.

**Auch bekannt als:** Theta-3B, Theta-1B, Theta-200M, Weight Space Labs Theta

## Wichtige Fakten

- **Entwickler:** Weight Space Labs (mit Univ. St.Gallen) [1]
- **Veröffentlichungsdatum:** 2026-12-08 [1]
- **Modellgrößen:** Theta-200M, Theta-1B, Theta-3B [3]
- **Trainingsdatensatz:** 50.000 kuratierte Hugging-Face-Modelle (~170 Mrd. Tokens) [1]
- **Lizenz:** MIT License [2]

## Grunddaten

- **Entwickler:** Weight Space Labs (Mitgründer Damian Borth, Boris Knyazev) [4]
- **Forschungspartner:** University of St.Gallen [1]
- **Veröffentlichungsdatum:** 2026-12-08 [1]
- **Checkpoints:** Theta-200M, Theta-1B, Theta-3B [3]
- **Architektur:** Transformer-Variations-Autoencoder (cVAE) mit LAPE [1]
- **Tokenisierung:** 256 Gewichte pro Token; 128-dim. Latenzraum (2x Kompression) [1]
- **Trainingsdaten:** 50.000 kuratierte Modelle (~170 Mrd. Gewichtstokens) aus 3,2 Mio.+ Pool [1]
- **Lizenz:** MIT License (Code und Checkpoints) [2]
- **Verbreitung:** GitHub (weightspacelabs/theta) und Hugging Face [2]

## Überblick zu Theta und Hintergrund des Weight Space Learning

Theta ist eine Familie von Basismodellen für Gewichte neuronaler Netze, die am 8. Dezember 2026 von Weight Space Labs veröffentlicht wurde, einem 2026 von CEO Damian Borth (University of St.Gallen) und CTO Boris Knyazev (University of Montreal) gegründeten Startup in Zusammenarbeit mit Forschenden der University of St.Gallen.[1][4] Weight Space Labs berichtete über Rechenkapazitäten von Lyceum, DCAI und Nebius sowie Fördermittel aus der Next Frontier AI Challenge von SPRIND und stellte den Code (`wsl-theta`) sowie die Checkpoints (Theta-200M, Theta-1B und Theta-3B) unter der MIT License auf GitHub und Hugging Face bereit.[2][3][4]

Theta baut auf dem Weight Space Learning auf, einem Forschungsfeld, das trainierte Modellgewichte als eigene Datenmodalität behandelt.[1][4] Zu den direkten akademischen Vorläufern zählen SANE (Schurholt et al., am 14. Juni 2024 auf arXiv eingereicht und bei ICML 2024 angenommen), das sequenzielle tokenbasierte Hyperrepräsentationen von Netzwerkgewichten einführte, sowie eine Folgestudie von Falk et al. (arXiv, 2. Oktober 2025), die zeigte, dass Gewichts-Encoder auf heterogenen Modellen öffentlicher Modell-Hubs wie Hugging Face statt auf im Labor erzeugten Modellzoos trainiert werden können.[1][5][6] Diese früheren Arbeiten belegen die Forschungslinie, liefern jedoch keine unabhängige Überprüfung der eigenen Benchmarks von Theta.[1]

## Architektur von Theta, Gewichtstokenisierung und LAPE

Theta nutzt eine symmetrische Pre-Norm-Transformer-Variations-Autoencoder-Architektur (cVAE), die auf Fenstern von 2.048 Gewichtstokens (524.288 Gewichte pro Fenster) arbeitet.[1] Jede Gewichtsmatrix wird zeilenweise (Neuron für Neuron) in 256-dimensionale Gewichtstokens zerlegt, wobei unvollständige Zeilen am Ende mit Nullen aufgefüllt werden; in diesem Schema entspricht ein ResNet-50 mit 25,6 Millionen Parametern etwa 100.000 Tokens.[1] Der Encoder komprimiert jedes 256-Gewichte-Token in einen 128-dimensionalen gaußschen Latenzvektor (eine zweifache Kompression der Rohgewichte), und der Decoder rekonstruiert daraus wieder die Gewichte.[1]

Um 2.345 verschiedene Architekturklassen im Trainingsdatensatz ohne manuell entworfene permutationsäquivariante Schichten zu verarbeiten, kombiniert Theta sinusförmige `[row, column]`-Indizes mit einer sprachgestützten Positionskodierung (LAPE), die Modulnamen und Form jedes Tensors mithilfe eines Text-Encoders einbettet.[1] Zudem moduliert ein 512-dimensionales Text-Embedding der Modellbeschreibung jeden Decoder-Block über adaptive LayerNorm (AdaLN), wobei diese Bedingung bei 10% der Trainingsbeispiele weggelassen wird, um unbedingtes Dekodieren zu ermöglichen.[1]

## Trainingsdatensatz und Rechenskala von Theta

Weight Space Labs stellte den Trainingsdatensatz von Theta aus einem Schnappschuss vom 11. November 2026 mit mehr als 3,2 Millionen Hugging-Face-Repositories zusammen.[1] Aus 934.000 Modellen im safetensors-Format mit Metadaten zur Parameterzahl bewertete das Team Kandidaten anhand von vier gleich gewichteten Kriterien (Popularität, Originalität, Einfluss und Dokumentation) und schloss doppelte Re-Uploads, quantisierte Checkpoints sowie Checkpoints über 200 GB aus.[1]

Der resultierende Datensatz umfasst 50.000 kuratierte Modelle mit insgesamt rund 170 Milliarden Gewichtstokens über vier ausgewogene Domänen: Text, Vision, Vision-Language (VLM) und Sonstiges (einschließlich Sprache, Audio, Reinforcement-Learning-Policies und Zeitreihen). Er deckt 55 von 57 offiziellen Hugging-Face-Pipeline-Aufgaben ab, bei einer mittleren Modellgröße (Median) von 282 Millionen Parametern (ohne 7B-70B-LLM-Checkpoints).[1] Laut dem technischen Beitrag der Mitgründer vom 9. Dezember 2026 auf Nebius Science wurde jedes Theta-Backbone 80.000 Schritte lang auf 170 Milliarden Tokens auf einem einzelnen 8xH100-GPU-Knoten trainiert, wobei Theta-3B in FP8 rund neuneinhalb Tage benötigte.[4]

## Berichtete Evaluationen und dokumentierte Grenzen von Theta

Weight Space Labs evaluierte die vortrainierten Theta-Checkpoints in drei Aufgaben: Modell-Embedding, 2x komprimierte Gewichtsrekonstruktion mit Verfeinerung und Optimierung im latenten Raum.[1][3] Über alle 50.000 Trainingsmodelle hinweg teilte der nächste Nachbar eines Modells im latenten Raum von Theta ohne Labels in 94% der Fälle dieselbe Domäne.[1][4] Bei sechs Vision-Klassifikatoren mit einer ursprünglichen durchschnittlichen Top-1-Genauigkeit von 77,7% erreichte Theta-3B direkt nach dem Dekodieren 55,0% durchschnittliche Top-1-Genauigkeit und 65,3% nach 10 Verfeinerungsschritten im latenten Raum (bei ImageNet ResNet-50: 60,4% dekodiert und 67,4% nach 10 Schritten gegenüber 76,3% Original; bei ImageNet ViT-S: 0,8% dekodiert und 30,6% nach 10 Schritten gegenüber 79,4% Original).[3]

Bei der latenten Optimierung (Ausführung von Adam auf Latenzvariablen statt auf Rohgewichten) erzielte Theta-3B eine geometrisch gemittelte Schrittbeschleunigung von 1,46x gegenüber Adam über ein CIFAR-10-CNN (2,11x; 2,81x für Theta-200M mit Schalenbeschränkung), ein kleines ViT auf CIFAR-10 (1,20x) und ein Higgs-MLP (1,24x).[3] Die Autoren weisen ausdrücklich darauf hin, dass die Rekonstruktion noch nicht verlustfrei ist, Trainingsbeschleunigungen noch nicht gleichmäßig mit der Modellgröße skalieren und Benchmarks für den Gewichtsraum fragmentiert bleiben.[4] Die Rekonstruktionsqualität für große Sprachmodelle, Betriebskosten in der Produktion und unabhängige Reproduktionen durch Dritte sind bislang nicht verifiziert.[1][3][4]

## Häufig gestellte Fragen

### Was ist Theta von Weight Space Labs?

Theta ist eine am 8. Dezember 2026 unter der MIT License veröffentlichte Open-Weight-Familie von Transformer-Variations-Autoencodern (Theta-200M, Theta-1B und Theta-3B). Sie kodiert Gewichte trainierter neuronaler Netze in einen kompakten, 2x komprimierten latenten Raum und dekodiert sie zurück in funktionsfähige Gewichte. [1][2][3]

### Auf welchen Daten wurde Theta-3B trainiert?

Theta-3B wurde auf 50.000 Open-Weight-Netzen mit insgesamt rund 170 Milliarden Tokens zu je 256 Gewichten trainiert, kuratiert aus einem Schnappschuss vom 11. November 2026 mit über 3,2 Millionen Hugging-Face-Modellen aus Text, Vision, Vision-Language und weiteren Bereichen. [1]

### Rekonstruiert Theta neuronale Netze ohne Genauigkeitsverlust?

Nein. In der veröffentlichten Evaluation von Weight Space Labs an sechs Vision-Modellen (77,7% ursprüngliche mittlere Top-1-Genauigkeit) erreichte Theta-3B direkt nach dem Dekodieren 55,0% Top-1-Genauigkeit und nach 10 latenten Verfeinerungsschritten 65,3%, was einen messbaren Kompressionsverlust zeigt. [3][4]

### Wie geht Theta mit unterschiedlichen neuronalen Netzarchitekturen um?

Theta zerlegt Gewichtsmatrizen zeilenweise in 256-Gewichte-Tokens und kombiniert sinusförmige Zeilen-Spalten-Indizes mit LAPE (language-augmented positional embedding), das Namen und Form jedes Tensors über einen Text-Encoder einbettet, sodass Schichttypen über 2.345 Architekturklassen hinweg erkannt werden. [1]

### Wie hängt Theta mit SANE und HuggingSANE zusammen?

Theta baut direkt auf SANE (2024), das sequenzielle Gewichts-Token-Hyperrepräsentationen einführte, sowie auf Falk et al. (2025, HuggingSANE) auf, das Gewichts-Encoder auf heterogenen Hugging-Face-Modellen trainierte, und skaliert diesen Ansatz auf 50.000 domänenübergreifende Modelle, 3B Parameter, einen variationalen Latenzraum und Textkonditionierung. [1][5][6]

## Zitierfähige Sätze

- Weight Space Labs veröffentlichte Theta-200M, Theta-1B und Theta-3B am 8. Dezember 2026 unter der MIT License über GitHub und Hugging Face. [1][2][3]
- Theta-3B wurde auf 50.000 kuratierten Hugging-Face-Modellen mit rund 170 Milliarden Tokens zu je 256 Gewichten trainiert, die aus über 3,2 Millionen Repositories ausgewählt wurden. [1]
- Theta komprimiert 256-dimensionale Gewichtstokens mithilfe eines Transformer-Variations-Autoencoders mit sprachgestützter Positionskodierung (LAPE) im Verhältnis 2:1 in 128-dimensionale gaußsche Latenzvektoren. [1]
- In der Evaluation von Weight Space Labs auf sechs Vision-Klassifikatoren (77,7% ursprüngliche mittlere Top-1-Genauigkeit) erreichte Theta-3B 55,0% nach dem Dekodieren und 65,3% nach 10 latenten Verfeinerungsschritten. [3][4]
- Theta-3B trainierte 80.000 Schritte auf 170 Milliarden Gewichtstokens in etwa neuneinhalb Tagen in FP8 auf einem einzelnen 8xH100-GPU-Knoten. [4]
- In den Tests von Weight Space Labs zur latenten Optimierung erreichte Theta-3B eine geometrisch gemittelte Schrittbeschleunigung von 1,46x gegenüber Adam auf einem CIFAR-10-CNN, einem kleinen ViT und einem Higgs-MLP. [3]

## Zeitleiste

- 2024-06-14: Schurholt, Mahoney und Borth reichen das SANE-Paper auf arXiv ein und stellen sequenzielle tokenbasierte Gewichtsraum-Repräsentationen vor. [5]
- 2025-10-02: Falk et al. reichen ein Folgepaper auf arXiv ein, das Gewichtsraum-Repräsentationslernen auf heterogenen Modellen öffentlicher Hubs wie Hugging Face demonstriert. [6]
- 2026-12-08: Weight Space Labs veröffentlicht Checkpoints und Code von Theta-200M, Theta-1B und Theta-3B unter der MIT License auf GitHub und Hugging Face. [1][2][3]
- 2026-12-09: Die Weight-Space-Labs-Mitgründer Damian Borth und Boris Knyazev veröffentlichen auf Nebius Science eine technische Übersicht zum FP8-Training und den offenen Grenzen von Theta. [4]

## Quellen

1. Introducing Theta. Weight Space Labs. veröffentlicht 2026-12-08. https://weightspacelabs.ai/theta/ (geprüft 2026-12-10; tier 3: official site)
2. GitHub - weightspacelabs/theta: Theta - a foundation model of neural networks. Weight Space Labs (GitHub). https://github.com/weightspacelabs/theta (geprüft 2026-12-10; tier 3: official site)
3. weightspacelabs/theta-3B - Hugging Face. Weight Space Labs (Hugging Face). https://huggingface.co/weightspacelabs/theta-3B (geprüft 2026-12-10; tier 3: official site)
4. Just Weight For It. Nebius Science (Damian Borth and Boris Knyazev). veröffentlicht 2026-12-09. https://nebius.science/stories/theta-foundation-model (geprüft 2026-12-10; tier 3: official site)
5. [2406.09997] Towards Scalable and Versatile Weight Space Learning. arXiv (Schurholt, Mahoney, Borth). veröffentlicht 2024-06-14. https://arxiv.org/abs/2406.09997 (geprüft 2026-12-10; tier 2: academic or news)
6. [2510.02096] Learning Model Representations Using Publicly Available Model Hubs. arXiv (Falk et al.). veröffentlicht 2025-10-02. https://arxiv.org/abs/2510.02096 (geprüft 2026-12-10; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Theta (Weight Space Labs)." Version 88938e85, 2026-12-10. https://mimirwiki.com/de/wiki/weight-space-labs-theta
---

Canonical page: [https://mimirwiki.com/de/wiki/weight-space-labs-theta](https://mimirwiki.com/de/wiki/weight-space-labs-theta)
