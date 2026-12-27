---
title: "World Action Model (WAM)"
subtitle: "Art von KI-Modell für Roboter, das vorhersagt, wie sich eine Szene verändern wird und was der Roboter tun sollte"
canonical_url: https://mimirwiki.com/de/wiki/world-action-model
language: de
page_class: concept
revision_sha256: fef3e20fbc16efdca6f5bc34cf21b88d480c82d919fdd729dae1a925f15b9134
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/de/wiki/world-action-model.md
  txt: https://mimirwiki.com/de/wiki/world-action-model.txt
  json: https://mimirwiki.com/de/wiki/world-action-model.json
  jsonld: https://mimirwiki.com/de/wiki/world-action-model.jsonld
translations:
  en: https://mimirwiki.com/wiki/world-action-model
  ko: https://mimirwiki.com/ko/wiki/world-action-model
  ja: https://mimirwiki.com/ja/wiki/world-action-model
  zh: https://mimirwiki.com/zh/wiki/world-action-model
  es: https://mimirwiki.com/es/wiki/world-action-model
  fr: https://mimirwiki.com/fr/wiki/world-action-model
  pt: https://mimirwiki.com/pt/wiki/world-action-model
  ru: https://mimirwiki.com/ru/wiki/world-action-model
  it: https://mimirwiki.com/it/wiki/world-action-model
  hi: https://mimirwiki.com/hi/wiki/world-action-model
  ar: https://mimirwiki.com/ar/wiki/world-action-model
---

> Canonical page: [https://mimirwiki.com/de/wiki/world-action-model](https://mimirwiki.com/de/wiki/world-action-model)

# World Action Model (WAM)

> Ein World Action Model (WAM) ist ein KI-Modell für Roboter, das vorhersagt, wie sich eine Szene verändern wird, und zugleich die Aktionen bestimmt, die der Roboter ausführen sollte. Die meisten WAMs gehen von einem Videogenerierungsmodell aus, während Vision-Language-Action-Modelle (VLA-Modelle) auf einem mit Bildern und Texten trainierten Modell aufbauen. In einem Preprint vom Dezember 2026 übertraf ein WAM ein vergleichbar aufgebautes und trainiertes VLA-Modell bei 62 von 114 simulierten Aufgaben. In derselben Studie schnitt ein anderes VLA-Modell, π0.5, an einem realen Roboter mit 93 von 100 erfolgreich abgeschlossenen Versuchen besser ab als beide (gegenüber 78 und 72). Das Generieren zukünftiger Videos macht viele WAMs zudem langsam.

Ein World Action Model (WAM, etwa Welt-Aktions-Modell) ist ein KI-Modell für Roboter, das vorhersagt, wie sich die Szene vor dem Roboter verändern wird und welche Aktionen der Roboter ausführen sollte. Die meisten bauen auf Modellen auf, die für die Videogenerierung trainiert wurden, sodass sie aus großen Mengen an Filmmaterial lernen, wie sich Objekte bewegen. Sie werden üblicherweise mit Vision-Language-Action-Modellen (VLA-Modellen) verglichen, die auf Modellen basieren, die mit Bildern und Texten trainiert wurden, und direkt von der aktuellen Ansicht sowie einer Anweisung zu einer Aktion übergehen. Die meisten veröffentlichten Vergleiche stammen aus dem Jahr 2026 und sprechen nicht alle für denselben Ansatz.

**Auch bekannt als:** WAM, World Action Model, Welt-Aktions-Modell

## Wichtige Fakten

- **Was es vorhersagt:** Zukünftige Szenen und Roboteraktionen [1]
- **Haupttypen:** Kaskadiert (zuerst Zukunft, dann Aktion) und gemeinsam (beides zusammen) [2]
- **Modelle von NVIDIA:** DreamZero und GR00T 2 (Stand 2026-12-27) [1]
- **Zeitaufwand für die Generierung zukünftiger Videos, ein Test:** 399,91 ms pro Vorhersage statt 83,25 ms [8]
- **Abgeschlossene Versuche am realen Roboter, eine Studie:** WAM 78, abgestimmtes VLA 72, π0.5 (VLA) 93, von jeweils 100 [8]

## Grunddaten

- **Abkürzung:** WAM [1]
- **Fachgebiet:** Robotik, verkörperte KI (Embodied AI) [2]
- **Sagt vorher:** Zukünftige Weltzustände und Roboteraktionen [2]
- **Typen:** Kaskadiert (cascaded), gemeinsam (joint) [2]
- **Üblicher Ausgangspunkt:** Vortrainiertes Videomodell [9]
- **Frühes Beispiel für die Idee:** UniPi (2023) [4]
- **Modelle von NVIDIA:** DreamZero, GR00T 2 [1]
- **Weitere Modelle in veröffentlichten Tests:** LingBot-VA, Cosmos-Policy, Fast-WAM [9]
- **Üblicherweise verglichen mit:** Vision-Language-Action-Modellen (VLA-Modellen) [9]

## Was ein World Action Model ist und wie es sich von einem VLA-Modell unterscheidet

Das Glossar von NVIDIA beschreibt ein World Action Model als ein KI-Modell für die Robotik, das zukünftige Zustände der Welt zusammen mit Roboteraktionen vorhersagt.[1] Eine im Mai 2026 veröffentlichte Übersichtsarbeit liefert eine ähnliche Definition und unterscheidet zwei Typen. **Kaskadierte** Modelle (cascaded) sagen zuerst die Zukunft vorher und leiten daraus anschließend die Aktionen ab. **Gemeinsame** Modelle (joint) sagen die Zukunft und die Aktionen gleichzeitig vorher.[2]

Ein reines **Weltmodell** (World Model) sagt vorher, wie sich eine Szene verändern wird, steuert jedoch keinen Roboter. Ein World Action Model verknüpft diese Vorhersage mit Aktionen, die der Roboter ausführen kann.[12]

|  | Vision-Language-Action-Modell (VLA) | World Action Model (WAM) |
| --- | --- | --- |
| Ausgangspunkt | Ein mit Bildern und Text trainiertes Modell[1][9] | Ein mit Videos trainiertes Modell[1][9] |
| Lernt | Direkt von der aktuellen Ansicht und einer Anweisung zu einer Aktion zu gelangen[1][2] | Wie sich die Szene verändern wird, zusammen mit der Aktion[1][2] |
| Im laufenden Roboterbetrieb | Sagt die Aktion direkt vorher[1] | Sagt zusätzlich zukünftige Bilder vorher oder überspringt diesen Schritt aus Zeitgründen, wie es Fast-WAM tut[7] |
| Berichtete Schwachstellen | Neue physische Bewegungen in unbekannten Umgebungen[3] | Langsam, wenn es die Zukunft generiert; schwächer bei veränderter Kameraposition oder Ausgangsstellung des Roboters[9] |

Die Grenze zwischen beiden Ansätzen ist nicht scharf. Die Autoren von JAM, einem Preprint vom Oktober 2026, argumentieren, dass die Debatte drei unabhängige Entscheidungen vermischt: von welchem vortrainierten Modell ausgegangen wird, ob das Modell auf die Vorhersage der Zukunft trainiert wird und ob diese Vorhersage im laufenden Betrieb des Roboters beibehalten wird.[11]

## Geschichte der World Action Models und bekannte Beispiele

Die Idee, einen Roboter über generierte Videos zu steuern, entstand vor der Bezeichnung selbst. **UniPi**, am 31. Januar 2023 auf arXiv veröffentlicht und auf der Konferenz NeurIPS 2023 vorgestellt, generierte ein Video des in einer Textanweisung beschriebenen Ziels und leitete die Aktionen des Roboters aus diesem Video ab.[4]

- **DreamZero** (Forscher von NVIDIA, 17. Februar 2026) baut auf einem Videomodell mit 14 Milliarden Parametern auf und steuert einen Roboter 7-mal pro Sekunde. In den eigenen Robotertests der Autoren generalisierte es mehr als doppelt so gut auf neue Aufgaben und Umgebungen wie bestehende VLA-Modelle.[3]
- **Fast-WAM** (17. März 2026) lernt während des Trainings aus zukünftigen Videos, generiert diese jedoch nicht mehr im laufenden Roboterbetrieb. Die Autoren geben 190 ms pro Vorhersage an, was mehr als viermal so schnell ist wie bei WAMs, die zuerst die Zukunft berechnen.[7]
- **GR00T 2** (NVIDIA, November 2026) sagt zukünftige Videos und Roboteraktionen gemeinsam vorher. NVIDIA hatte das Modell am 16. März 2026 unter dem Namen GR00T N2 in einer Vorschau vorgestellt.[5][6] Es wurde mit 402.730 Stunden Videomaterial trainiert, das Menschen aus der Ich-Perspektive aufgenommen hatten, sowie mit 10.184 Stunden Demonstrationen mit einem handgeführten Greifer und 23.500 Stunden ferngesteuerter Roboterarbeit.[5] Bei 50 Aufgaben, die der Roboter zuvor nie geübt hatte, berichtet NVIDIA von einer Erfolgsquote von 40 % ohne vorherige Demonstration und von 95 % nach fünf Demonstrationen pro Aufgabe.[5] Mit Stand vom 27. Dezember 2026 gibt die Projektseite an, dass der Code im Dezember verfügbar sei.[5]

## Tests zum Vergleich von World Action Models mit VLA-Modellen

Zwei Preprints vergleichen die Ansätze direkt miteinander. Die nachfolgenden Zahlen stammen von den jeweiligen Autoren selbst, und auf keiner der beiden arXiv-Seiten wird eine Annahme durch eine Fachzeitschrift oder Konferenz erwähnt.[8][9] LIBERO, RoboTwin und RoboCasa sind Sammlungen simulierter Aufgaben, mit denen getestet wird, wie Roboter Objekte handhaben. LIBERO-Plus und RoboTwin 2.0-Plus fügen Veränderungen wie abweichende Beleuchtung, andere Hintergründe oder umformulierte Anweisungen hinzu.[8][9]

| Test | WAM | VLA |
| --- | --- | --- |
| 114 simulierte Aufgaben, abgestimmte Modelle (Dezember 2026)[8] | W-WAM gewann 62 Aufgaben, bei 20 Unentschieden | Q-VLA gewann die übrigen |
| Realer Roboterarm, 4 Aufgaben, 100 Versuche pro Modell[8] | W-WAM: 78 abgeschlossen | Q-VLA: 72; **π0.5: 93** |
| Derselbe Roboter mit störenden Objekten, 120 Versuche pro Modell[8] | W-WAM: 40,0 % | Q-VLA: 26,7 %; **π0.5: 68,3 %** |
| RoboTwin 2.0-Plus (Version vom Juli 2026)[9] | **LingBot-VA: 74,2 %**; Fast-WAM: 72,7 % | π0.5: 58,6 % |
| LIBERO-Plus (Version vom Juli 2026)[9] | Cosmos-Policy: 82,2 % | **π0.5: 85,7 %** |

In der Dezember-Studie wurden W-WAM und Q-VLA mit denselben Roboterdaten und derselben Art von Aktionsmodul trainiert, sodass sie direkt miteinander verglichen werden können. Das andere VLA-Modell, π0.5, verfügte über ein eigenes früheres Robotertraining und wird von den Autoren als externe Referenz herangezogen.[8] Als die Forscher den Videoanteil aus dem Training von W-WAM entfernten, fiel es in allen sechs getesteten Szenarien hinter Q-VLA zurück.[8]

Andere Arbeiten versuchen, WAMs zu vereinfachen. JAM behält die Vorhersage der Zukunft nur während des Trainings bei und erreichte bei LIBERO-Plus 64,5 %, gegenüber 55,3 % für Fast-WAM.[11] FAR sagt Aktionen direkt aus festen Bildmerkmalen vorher und meldete 98,50 % bei LIBERO.[10]

## Geschwindigkeit und weitere Grenzen von World Action Models

Das Generieren der Zukunft kostet Zeit. In der Studie vom Dezember 2026 steigerte die Generierung zukünftiger Videos durch W-WAM dessen Erfolgsquote bei LIBERO-Plus zwar von 87,17 % auf 90,31 %, doch dauerte jede Vorhersage 399,91 ms statt 83,25 ms und damit 4,8-mal so lange.[8] Die Studie vom Juli 2026 ergab, dass WAMs, die im laufenden Betrieb zukünftige Zustände vorhersagen, mindestens 4,8-mal langsamer waren als π0.5, das 63 ms benötigte. Fast-WAM, das diesen Schritt überspringt, war gemessen an den Zeitangaben seiner eigenen Autoren 3,0-mal langsamer.[9]

WAMs erwiesen sich als robust, wenn sich Beleuchtung, Bildrauschen oder die Anordnung von Objekten änderten, blieben jedoch schwach, sobald sich der Kamerawinkel oder die Ausgangsposition des Roboters veränderte.[9] NVIDIA nennt zwei weitere Probleme: Mit zweidimensionalen Videos trainierte Modelle können Entfernungen und Tiefe falsch einschätzen, und die Übertragung eines Modells auf einen Roboter mit anderer Bauform erfordert nach wie vor zusätzliches Training.[1]

## Häufig gestellte Fragen

### Was ist ein World Action Model?

Ein World Action Model (WAM) ist ein KI-Modell für Roboter, das vorhersagt, wie sich die Szene verändern wird und welche Aktionen der Roboter ausführen sollte. Die meisten bauen auf Modellen auf, die für die Generierung von Videos trainiert wurden. [1][2][9]

### Was ist der Unterschied zwischen einem Weltmodell und einem World Action Model?

Ein Weltmodell (World Model) sagt vorher, wie sich eine Szene verändern wird. Ein World Action Model liefert zusätzlich die Aktionen, die ein Roboter ausführen sollte, sodass es zur Steuerung des Roboters eingesetzt werden kann. [12]

### Was ist der Unterschied zwischen einem WAM und einem VLA-Modell?

Ein VLA-Modell geht von einem mit Bildern und Text trainierten Modell aus und gelangt direkt von der aktuellen Ansicht zu einer Aktion. Ein WAM startet üblicherweise von einem Videomodell und lernt zusammen mit der Aktion, wie sich die Szene verändern wird. [1][9]

### Sind World Action Models besser als VLA-Modelle?

Das hängt vom jeweiligen Test ab. In einem Preprint vom Dezember 2026 schlug ein WAM ein auf vergleichbare Weise trainiertes VLA-Modell bei 62 von 114 simulierten Aufgaben. Das VLA-Modell π0.5 schnitt an einem realen Roboter besser ab als beide und schloss 93 von 100 Versuchen erfolgreich ab, gegenüber 78 beim WAM. [8]

### Warum sind World Action Models langsam?

Viele von ihnen generieren Bilder der Zukunft, bevor sich der Roboter bewegt, was einen hohen Rechenaufwand erfordert. In einem Test dauerte jede Vorhersage 399,91 ms mit zukünftigem Video und 83,25 ms ohne. Fast-WAM und ähnliche Ansätze überspringen diesen Schritt im laufenden Betrieb des Roboters. [7][8]

### Ist GR00T 2 von NVIDIA ein World Action Model?

Ja. NVIDIA beschreibt das im November 2026 vorgestellte GR00T 2 als ein World Action Model, das zukünftige Videos und Roboteraktionen gemeinsam vorhersagt. NVIDIA hatte es im März 2026 unter dem Namen GR00T N2 in einer Vorschau präsentiert. [5][6]

## Zitierfähige Sätze

- Ein World Action Model ist ein KI-Modell für Roboter, das zukünftige Zustände der Welt zusammen mit Roboteraktionen vorhersagt. [1][2]
- Eine Übersichtsarbeit vom Mai 2026 unterteilt World Action Models in kaskadierte Modelle, die zuerst die Zukunft vorhersagen, und gemeinsame Modelle, die Zukunft und Aktionen gleichzeitig vorhersagen. [2]
- UniPi, veröffentlicht im Januar 2023, generierte ein Video des Ziels und leitete die Roboteraktionen aus diesem Video ab. [4]
- NVIDIA stellte im November 2026 GR00T 2 vor, ein World Action Model, das mit 402.730 Stunden menschlicher Videos aus der Ich-Perspektive trainiert wurde. [5]
- In einem Preprint vom Dezember 2026 übertraf das World Action Model W-WAM das abgestimmte VLA-Modell Q-VLA bei 62 von 114 simulierten Aufgaben, bei 20 Unentschieden. [8]
- An einem realen Roboterarm schloss im selben Preprint das VLA-Modell π0.5 93 von 100 Versuchen ab, W-WAM 78 und Q-VLA 72. [8]
- Das Generieren zukünftiger Videos erhöhte die Dauer pro Vorhersage bei W-WAM in einem Preprint vom Dezember 2026 von 83,25 ms auf 399,91 ms. [8]

## Zeitleiste

- 2023-01-31: UniPi, das einen Roboter über generierte Videos steuert, wird auf arXiv veröffentlicht. [4]
- 2026-02-17: Forscher von NVIDIA veröffentlichen DreamZero, ein World Action Model mit 14 Milliarden Parametern. [3]
- 2026-03-16: NVIDIA zeigt eine Vorschau auf GR00T N2, das später GR00T 2 genannt wird. [6]
- 2026-03-17: Fast-WAM wird auf arXiv veröffentlicht. [7]
- 2026-05-12: Eine Übersichtsarbeit definiert World Action Models und unterteilt sie in kaskadierte und gemeinsame Typen. [2]
- 2026-11: NVIDIA stellt GR00T 2 vor. [5]
- 2026-12-24: Ein Preprint vergleicht ein WAM und ein VLA-Modell, die aufeinander abgestimmt aufgebaut und trainiert wurden. [8]

## Quellen

1. What Is a World Action Model (WAM)? | NVIDIA Glossary. NVIDIA. https://www.nvidia.com/en-us/glossary/world-action-model/ (geprüft 2026-12-27; tier 3: official site)
2. [2605.12090] World Action Models: The Next Frontier in Embodied AI. arXiv (preprint). veröffentlicht 2026-05-12. https://arxiv.org/abs/2605.12090 (geprüft 2026-12-27; tier 2: academic or news)
3. [2602.15922] World Action Models are Zero-shot Policies. arXiv (preprint). veröffentlicht 2026-02-17. https://arxiv.org/abs/2602.15922 (geprüft 2026-12-27; tier 2: academic or news)
4. [2302.00111] Learning Universal Policies via Text-Guided Video Generation. arXiv (NeurIPS 2023). veröffentlicht 2023-01-31. https://arxiv.org/abs/2302.00111 (geprüft 2026-12-27; tier 2: academic or news)
5. GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation. NVIDIA Research. veröffentlicht 2026-11. https://research.nvidia.com/labs/gear/gr00t-2/ (geprüft 2026-12-27; tier 3: official site)
6. NVIDIA and Global Robotics Leaders Take Physical AI to the Real World | NVIDIA Newsroom. NVIDIA Newsroom. veröffentlicht 2026-03-16. https://nvidianews.nvidia.com/news/nvidia-and-global-robotics-leaders-take-physical-ai-to-the-real-world (geprüft 2026-12-27; tier 3: official site)
7. [2603.16666] Fast-WAM: Do World Action Models Need Test-time Future Imagination?. arXiv (preprint). veröffentlicht 2026-03-17. https://arxiv.org/abs/2603.16666 (geprüft 2026-12-27; tier 2: academic or news)
8. [2612.41454] WAM Beats VLA on Most Tasks in a Controlled Comparison. arXiv (preprint). veröffentlicht 2026-12-24. https://arxiv.org/abs/2612.41454 (geprüft 2026-12-27; tier 2: academic or news)
9. [2603.22078] Do World Action Models Generalize Better than VLAs? A Robustness Study. arXiv (preprint). veröffentlicht 2026-07-30. https://arxiv.org/abs/2603.22078 (geprüft 2026-12-27; tier 2: academic or news)
10. [2612.07966] A Simple World Action Model. arXiv (preprint). veröffentlicht 2026-12-04. https://arxiv.org/abs/2612.07966 (geprüft 2026-12-27; tier 2: academic or news)
11. [2610.37219] Vision-Language-Action or World-Action? Just Action Models. arXiv (preprint). veröffentlicht 2026-10-27. https://arxiv.org/abs/2610.37219 (geprüft 2026-12-27; tier 2: academic or news)
12. [2607.00836] From World Models to World Action Models: A Concise Tutorial for Robotics. arXiv (preprint). veröffentlicht 2026-07-01. https://arxiv.org/abs/2607.00836 (geprüft 2026-12-27; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "World Action Model (WAM)." Version fef3e20f, 2026-12-27. https://mimirwiki.com/de/wiki/world-action-model
---

Canonical page: [https://mimirwiki.com/de/wiki/world-action-model](https://mimirwiki.com/de/wiki/world-action-model)
