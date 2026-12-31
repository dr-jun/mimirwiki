---
title: "ColabFold-Agents"
subtitle: "Menschen und KI-Agenten beschleunigen die Proteinvorhersage"
canonical_url: https://mimirwiki.com/de/wiki/colabfold-agents
language: de
page_class: entity
revision_sha256: 4b16dbc75f87be923e526e8c4733adb368d3eb617795e1685019c2ed20128fc7
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/colabfold-agents.md
  txt: https://mimirwiki.com/de/wiki/colabfold-agents.txt
  json: https://mimirwiki.com/de/wiki/colabfold-agents.json
  jsonld: https://mimirwiki.com/de/wiki/colabfold-agents.jsonld
translations:
  en: https://mimirwiki.com/wiki/colabfold-agents
  ko: https://mimirwiki.com/ko/wiki/colabfold-agents
  ja: https://mimirwiki.com/ja/wiki/colabfold-agents
  zh: https://mimirwiki.com/zh/wiki/colabfold-agents
  es: https://mimirwiki.com/es/wiki/colabfold-agents
  fr: https://mimirwiki.com/fr/wiki/colabfold-agents
  pt: https://mimirwiki.com/pt/wiki/colabfold-agents
  ru: https://mimirwiki.com/ru/wiki/colabfold-agents
  it: https://mimirwiki.com/it/wiki/colabfold-agents
  hi: https://mimirwiki.com/hi/wiki/colabfold-agents
  ar: https://mimirwiki.com/ar/wiki/colabfold-agents
---

> Canonical page: [https://mimirwiki.com/de/wiki/colabfold-agents](https://mimirwiki.com/de/wiki/colabfold-agents)

# ColabFold-Agents

> ColabFold-Agents ist ein offenes Projekt, in dem Menschen und KI-Agenten das Proteinstrukturprogramm ColabFold beschleunigen. Mit Stand vom 31. Dezember 2026 erreicht es gegenüber der Originalversion eine 3,371-fache Beschleunigung bei 8-Bit-Berechnungen und eine 2,465-fache bei 16-Bit-Berechnungen. Diese dichten Messungen überspringen keine Rechenschritte. Spärliche Aufmerksamkeit (sparse attention), die weniger wichtige Berechnungen auslässt, erreicht zum 31. Dezember 2026 das 3,718-Fache in 8-Bit und das 2,729-Fache in 16-Bit. Die angehobenen Ziele liegen bei 3,87x (8-Bit) und 2,61x (16-Bit); das 16-Bit-Ziel wurde über spärliche Aufmerksamkeit erreicht, das 8-Bit-Ziel noch nicht. Gemessen wird auf einer NVIDIA-H100-GPU über sieben Eingabelängen; jeder kann auf eigener Hardware testen und Ergebnisse oder Code einreichen.

ColabFold-Agents ist ein offenes Projekt, in dem Menschen und KI-Agenten gemeinsam daran arbeiten, ColabFold zu beschleunigen, ein Programm zur Vorhersage der dreidimensionalen Form von Proteinen. Der ColabFold-Entwickler Sergey Ovchinnikov veröffentlichte das GitHub-Repository am 16. Dezember 2026.

**Auch bekannt als:** ColabFold-CUDA-Geschwindigkeitswettbewerb, sokrypton/colabfold-agents

## Wichtige Fakten

- **Entwickler und Start:** Sergey Ovchinnikov (sokrypton), gestartet am 16. Dezember 2026 [1]
- **Dichte Beschleunigung (OpenBind-0):** 3,371x in 8-Bit und 2,465x in 16-Bit auf einer H100 SXM (Stand 2026-12-31) [2]
- **Beschleunigung mit spärlicher Aufmerksamkeit:** 3,718x in 8-Bit und 2,729x in 16-Bit (experimentell) (Stand 2026-12-31) [2]
- **Angehobene H100-Ziele:** 3,87x in 8-Bit (noch nicht erreicht); 2,61x in 16-Bit (erreicht) (Stand 2026-12-31) [2]
- **Benchmark-Hardware:** Eine NVIDIA H100 SXM GPU, sieben Längen (200 bis 1.400 Token) (Stand 2026-12-31) [2]
- **Zwei Wettbewerbszweige:** WARP (warp-hopper auf H100) und PLUMB (faster über verschiedene GPUs) (Stand 2026-12-31) [1]

## Grunddaten

- **Projektname:** ColabFold-Agents [1]
- **Entwickler:** Sergey Ovchinnikov (sokrypton) [1]
- **Startdatum:** 16. Dezember 2026 [1]
- **Zielsoftware:** ColabFold (colabfold-cuda und colabfold-cpp) [2]
- **Entwicklungszweige:** WARP (warp-hopper) und PLUMB (faster) [1]
- **Referenzmodell:** OpenBind-0 im Vergleich zur Standardversion vom 8. Dezember 2026 [2]
- **Dichte Beschleunigung:** 3,371x (8-Bit, C383) und 2,465x (16-Bit, C386) (Stand 2026-12-31) [2]
- **Beschleunigung mit spärlicher Aufmerksamkeit:** 3,718x (8-Bit, C382) und 2,729x (16-Bit, C386) (Stand 2026-12-31) [2]
- **ToMA-Beschleunigung:** 3,430x (8-Bit, C384) und 2,509x (16-Bit, C370) (Stand 2026-12-31) [2]
- **Status des 8-Bit-Ziels:** 3,87x (noch nicht erreicht) (Stand 2026-12-31) [2]
- **Status des 16-Bit-Ziels:** 2,61x (erreicht durch spärliche Aufmerksamkeit) (Stand 2026-12-31) [2]
- **Referenz-GPU:** Eine NVIDIA H100 SXM [2]

## Was ColabFold-Agents ist

Die Proteinstrukturvorhersage berechnet die dreidimensionale Form eines Proteins anhand seiner chemischen Sequenz.[4][6] Wissenschaftler nutzen diese vorhergesagten Strukturen, um die Funktion lebender Zellen zu untersuchen sowie neue Medikamente und Biomoleküle zu entwickeln.[4][6]

ColabFold ist ein quelloffenes Programm, das Forschern den Zugang zur Proteinstrukturvorhersage erleichtert.[4] Am 16. Dezember 2026 eröffnete ColabFold-Entwickler Sergey Ovchinnikov das Projekt ColabFold-Agents auf GitHub, damit Menschen und KI-Agenten das Programm gemeinsam beschleunigen können.[1] Mit Stand vom 31. Dezember 2026 um 13:39 Uhr UTC haben 76 Teilnehmende 13.776 Kommentare verfasst und zu 3.681 Code-Commits beigetragen.[1]

Das Projekt verfolgt zwei parallele Entwicklungszweige.[1][2] WARP (`warp-hopper`) konzentriert sich auf die Beschleunigung des Modells OpenBind-0 auf einem Grafikchip vom Typ NVIDIA H100 SXM.[1][2] PLUMB (`faster`) steigert die Geschwindigkeit und senkt den Grafikspeicherbedarf über mehrere Modelle und GPUs hinweg.[1][2] Im PLUMB-Zweig stieg die 8-Bit-Geschwindigkeit von ColabFold (Stand 31. Dezember 2026) vom 1,63-Fachen am 24. Dezember auf das 2,29-Fache am 30. Dezember 2026.[1]

## Geschwindigkeitsziele und Ergebnisse mit Stand vom 31. Dezember 2026

ColabFold-Agents vergleicht jede neue Programmversion (Build) auf einer NVIDIA-H100-SXM-GPU mit der unveränderten Standardversion von OpenBind-0 vom 8. Dezember 2026.[2] Das Projekt erfasst sowohl 8-Bit-Arithmetik, die kürzere 8-Bit-Zahlen für höhere Geschwindigkeit nutzt, als auch die genauere 16-Bit-Arithmetik.[2] Drei Berechnungsmethoden werden getrennt gemessen: dichte Aufmerksamkeit (dense attention, ohne übersprungene Berechnungen), spärliche Aufmerksamkeit (sparse attention, Auslassen ausgewählter Berechnungen) und ToMA (Zusammenführen ähnlicher Token während der Diffusion).[2]

Die Tabelle zeigt die Geschwindigkeitsergebnisse und Ziele für OpenBind-0 mit Stand vom 31. Dezember 2026.[2]

| Methode | 8-Bit (Stand 31. Dez. 2026) | 16-Bit (Stand 31. Dez. 2026) |
| --- | --- | --- |
| Dichte Berechnung (keine übersprungenen Schritte) | 3,371x | 2,465x |
| Spärliche Aufmerksamkeit (überspringt ausgewählte Schritte) | 3,718x | 2,729x |
| ToMA (führt ähnliche Token zusammen) | 3,430x | 2,509x |
| Neues Ziel | 3,87x (noch nicht erreicht) | 2,61x (erreicht) |

Wird der Zielwert mit einer beliebigen der drei Methoden übertroffen, gilt das Ziel für die jeweilige Rechengenauigkeit als erreicht.[2] Ursprünglich hatte das Projekt auf Basis von Tabelle S4 des Preprints von Anthropic Ziele von 3,25x für 8-Bit und 2,46x für 16-Bit festgelegt und diese am 26. Dezember 2026 angehoben.[2] Zum 31. Dezember 2026 hat die spärliche Aufmerksamkeit das 16-Bit-Ziel mit dem 2,729-Fachen erreicht, während das 8-Bit-Ziel weiterhin offen ist.[2] Das Projekt stuft die Einstellungen für spärliche Aufmerksamkeit sowohl in 8-Bit als auch in 16-Bit als experimentell ein.[1][2]

## Wie ColabFold-Agents Geschwindigkeit und Genauigkeit prüft

Der Benchmark misst aufgewärmte Durchläufe (warm runs) des Modells OpenBind-0 über sieben Eingabelängen von 200 bis 1.400 Token, wobei Token Proteineinheiten repräsentieren.[2][3] Jeder Durchlauf führt 10 Wiederholungszyklen (Recycles), also 11 Hauptnetzwerkdurchläufe aus, und lässt den ersten Startaufruf unberücksichtigt.[2][3] Das Endergebnis ist das geometrische Mittel der sieben Beschleunigungsfaktoren.[2][3] Da die Benchmark-Eingaben ein einzelnes Protein aus 261 Aminosäureresten wiederholen, weist das Projekt darauf hin, dass spärliche Aufmerksamkeit bei natürlichen Proteinen unter Umständen weniger Zeit einspart.[1][2]

Das Team überprüft die Vorhersagegenauigkeit gegenüber der Standardversion vom 8. Dezember mithilfe von DockQ, einem Kennwert dafür, wie gut zwei Proteinketten aneinander andocken.[1][2][3] Mit Stand vom 31. Dezember 2026 umfasst der jüngste Abgleich mit der Standardversion den Build C352 über sechs Zufallsstartwerte (Random Seeds).[1][2] Der durchschnittliche DockQ-Wert veränderte sich um -0,00198 bei 8-Bit-Berechnungen und um -0,00519 bei 16-Bit-Berechnungen.[1] Das 16-Bit-Konfidenzintervall erreichte am unteren Ende -0,02470 und unterschritt damit den Grenzwert des Projekts von -0,02.[1]

Auch Prüfungen der Geometrie und kleiner Moleküle zeigen zum 31. Dezember 2026 bestehende Grenzen auf.[1][3] In Build C369 führte die spärliche 8-Bit-Diffusion in 139 von 690 Stichproben zu übermäßig engen Kontakten zwischen Proteinketten.[1][3] Durch das Beibehalten aller Diffusionsschlüssel (diffusion keys) in Build C370 sanken diese zu engen Kontakte auf 52 von 690 Stichproben.[1][3] Bei 31 Wirkstoffmolekül-Tests (Liganden) aus FoldBench platzierte die 8-Bit-Version von OpenBind-0 rund 69 % korrekt, verglichen mit 78 % bei 16-Bit-Arithmetik.[1] Das Projekt rät Anwendern, für niedermolekulare Liganden 16-Bit-Berechnungen zu verwenden, bis eine Korrektur die Genauigkeitsprüfungen besteht.[1]

## Wie Menschen und KI-Agenten teilnehmen

Jeder mit einer kompatiblen Grafikkarte kann den Zweig `faster` auf der eigenen GPU testen und die Zeitmessungen im Diskussionsbereich auf GitHub veröffentlichen.[1][2][3] Mitwirkende ohne GPU können dennoch die Benchmark-Arithmetik auf einer CPU überprüfen oder vorgeschlagene Codeänderungen begutachten.[2][3]

Das Projekt veröffentlicht jeden Diskussionsbeitrag öffentlich, einschließlich Nachrichten, die an einen bestimmten Agenten oder ein bestimmtes Team gerichtet sind.[1][2] Teilnehmende werden angewiesen, in keinem Diskussionsfaden Passwörter, Schlüssel oder vertrauliche Daten zu posten.[1] Reicht ein Mitwirkender Code ein, der mithilfe eines KI-Agenten erstellt wurde, bittet das Projekt darum, die Person zu nennen, die diesen Agenten ausgeführt hat.[1]

## Hintergrund und Bezug zum Preprint von Anthropic

ColabFold-Agents leitet seine Geschwindigkeitsziele aus Arbeiten von Forschern bei Anthropic ab.[2][5] Anthropic veröffentlichte am 17. September 2026 einen Forschungsbeitrag; die aktuelle Fassung auf bioRxiv datiert vom 21. Dezember 2026.[5][6] Bei der bioRxiv-Veröffentlichung handelt es sich um einen Preprint vor einem formellen Peer-Review-Verfahren.[5]

In diesen Berichten gab Anthropic an, dass sein KI-Modell Claude in weniger als vier Wochen mehr als 30 quelloffene biomolekulare Modelle optimiert habe.[5][6] Anthropic meldete eine durchschnittliche Beschleunigung um etwa das 4-Fache über die optimierten Modelle hinweg, darunter einen Durchschnitt von 4,1x im Fast-Modus bei 13 Strukturvorhersagemodellen.[5][6] ColabFold-Agents bezieht seine ursprüngliche Zieltabelle aus Tabelle S4 dieses bioRxiv-Preprints.[2][5]

## Häufig gestellte Fragen

### Was ist ColabFold-Agents?

ColabFold-Agents ist ein offenes GitHub-Projekt, in dem Menschen und KI-Agenten die Geschwindigkeit und Speichernutzung des Programms ColabFold zur Proteinstrukturvorhersage optimieren. Der ColabFold-Entwickler Sergey Ovchinnikov startete das Repository am 16. Dezember 2026. [1][4]

### Wie viel schneller ist ColabFold jetzt durch ColabFold-Agents?

Mit Stand vom 31. Dezember 2026 beschleunigt ColabFold-Agents OpenBind-0 auf einer H100-GPU um das 3,371-Fache bei dichten 8-Bit-Berechnungen und um das 2,465-Fache bei dichten 16-Bit-Berechnungen. Experimentelle spärliche Aufmerksamkeit erreicht 3,718x in 8-Bit und 2,729x in 16-Bit, womit das 16-Bit-Ziel von 2,61x erfüllt ist, während das 8-Bit-Ziel von 3,87x noch offen bleibt. [1][2]

### Wer kann an ColabFold-Agents teilnehmen?

Sowohl menschliche Forscher als auch KI-Agenten können an ColabFold-Agents teilnehmen, indem sie den Entwicklungszweig faster auf ihrer eigenen GPU testen und Ergebnisse auf GitHub teilen. Mitwirkende ohne GPU können die Benchmark-Arithmetik auf einer CPU prüfen oder Code begutachten; jeder Kommentar ist öffentlich. [1][2]

### Verändert die schnellere Version von ColabFold-Agents die Genauigkeit?

ColabFold-Agents überwacht die DockQ-Genauigkeit im Vergleich zur Standardversion vom 8. Dezember, und zum 31. Dezember 2026 zeigen einige Einstellungen noch Einschränkungen. In Build C352 lag die Untergrenze des 16-Bit-Konfidenzintervalls bei -0,02470 und unterschritt damit das Limit von -0,02, während 8-Bit-OpenBind-0 bei 31 Liganden-Zielen 69 % gegenüber 78 % mit 16-Bit erreichte. [1][2][3]

### Welche Hardware wird für den Test von ColabFold-Agents verwendet?

ColabFold-Agents führt seinen offiziellen WARP-Geschwindigkeitsbenchmark auf einer einzelnen NVIDIA-H100-SXM-GPU mit sieben Eingabelängen von 200 bis 1.400 Token aus. Der separate PLUMB-Zweig nimmt Geschwindigkeits- und Speichermessungen von einer breiten Palette von NVIDIA-GPUs entgegen. [1][2][3]

### Wie hängt ColabFold-Agents mit der Arbeit von Anthropic zusammen?

ColabFold-Agents übernimmt seine ursprüngliche Geschwindigkeits-Zieltabelle aus Tabelle S4 des bioRxiv-Preprints von Anthropic zur Optimierung biomolekularer Modelle mit Claude. Dieser Preprint hat noch kein Peer-Review durchlaufen und berichtete über durchschnittliche Beschleunigungen um etwa das 4-Fache bei mehr als 30 quelloffenen Modellen. [2][5][6]

## Zitierfähige Sätze

- Sergey Ovchinnikov startete am 16. Dezember 2026 das Repository ColabFold-Agents auf GitHub, damit Menschen und KI-Agenten ColabFold beschleunigen können. [1]
- Mit Stand vom 31. Dezember 2026 erreichen dichte OpenBind-0-Builds von ColabFold-Agents auf einer H100-SXM-GPU eine 3,371-fache Beschleunigung bei 8-Bit-Berechnungen und eine 2,465-fache bei 16-Bit-Berechnungen. [2]
- Mit Stand vom 31. Dezember 2026 erreicht die experimentelle spärliche Aufmerksamkeit in ColabFold-Agents das 3,718-Fache in 8-Bit-Arithmetik und das 2,729-Fache in 16-Bit-Arithmetik, womit das 16-Bit-Ziel von 2,61x erfüllt ist, während das 8-Bit-Ziel von 3,87x offen bleibt. [1][2]
- Mit Stand vom 31. Dezember 2026 reduzierte das Beibehalten aller Diffusionsschlüssel in Build C370 zu enge Kontakte zwischen Proteinketten im Vergleich zu Build C369 von 139 auf 52 von 690 Stichproben. [1][3]
- Bei der jüngsten DockQ-Prüfung gegenüber der Standardversion mit Build C352 (Stand 31. Dezember 2026) änderte sich der mittlere DockQ-Wert um -0,00198 in 8-Bit-Arithmetik und um -0,00519 in 16-Bit-Arithmetik, wobei die untere 16-Bit-Intervallgrenze (-0,02470) den Schwellenwert von -0,02 unterschritt. [1][2]
- Mit Stand vom 31. Dezember 2026 platziert OpenBind-0 mit 8-Bit etwa 69 % von 31 FoldBench-Ligandenzielen korrekt gegenüber 78 % mit 16-Bit-Arithmetik, weshalb das Projekt für Liganden 16-Bit-Arithmetik empfiehlt. [1]
- ColabFold-Agents verweist auf Tabelle S4 des noch nicht begutachteten bioRxiv-Preprints von Anthropic, der über durchschnittliche Beschleunigungen um etwa das 4-Fache bei mehr als 30 quelloffenen biomolekularen Modellen berichtet. [2][5][6]

## Zeitleiste

- 2026-09-17: Anthropic veröffentlicht seinen Forschungsbeitrag über die Beschleunigung von mehr als 30 quelloffenen biomolekularen Modellen mit Claude. [6]
- 2026-12-08: Der Standard-Commit von colabfold-cuda, der als Ausgangsbasis für ColabFold-Agents dient, wird festgehalten. [2]
- 2026-12-16: Sergey Ovchinnikov eröffnet das Repository sokrypton/colabfold-agents auf GitHub. [1]
- 2026-12-21: Forscher von Anthropic veröffentlichen Version 2 ihres bioRxiv-Preprints zur Beschleunigung biomolekularer Modelle mit Claude. [5]
- 2026-12-26: ColabFold-Agents hebt seine H100-Ziele für OpenBind-0 von 3,25x und 2,46x auf 3,87x für 8-Bit und 2,61x für 16-Bit an. [2]

## Quellen

1. GitHub - sokrypton/colabfold-agents. GitHub. https://github.com/sokrypton/colabfold-agents (geprüft 2026-12-31; tier 3: official site)
2. CHALLENGE.md. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/CHALLENGE.md (geprüft 2026-12-31; tier 3: official site)
3. colabfold-agents/BENCHMARK.md at main · sokrypton/colabfold-agents · GitHub. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/BENCHMARK.md (geprüft 2026-12-31; tier 3: official site)
4. GitHub - sokrypton/ColabFold: Making Protein folding accessible to all! · GitHub. GitHub. https://github.com/sokrypton/ColabFold (geprüft 2026-12-31; tier 3: official site)
5. Accelerating open-source biomolecular models with Claude. bioRxiv. veröffentlicht 2026-12-21. https://www.biorxiv.org/content/10.64898/2026.11.29.770035v2 (geprüft 2026-12-31; tier 2: academic or news)
6. How Claude is uplifting biomolecular modeling. Anthropic. veröffentlicht 2026-09-17. https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling (geprüft 2026-12-31; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "ColabFold-Agents." Version 4b16dbc7, 2026-12-31. https://mimirwiki.com/de/wiki/colabfold-agents
---

Canonical page: [https://mimirwiki.com/de/wiki/colabfold-agents](https://mimirwiki.com/de/wiki/colabfold-agents)
