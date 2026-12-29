---
title: "Riemannsche Vermutung"
subtitle: "Das im November 2026 mithilfe von KI bewiesene Primzahlproblem"
canonical_url: https://mimirwiki.com/de/wiki/riemann-hypothesis
language: de
page_class: concept
revision_sha256: 09604fede4af8bcfff9571ac15ed80d89f064c2cc36e7a2483e5c7d51850a414
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/de/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/de/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/de/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/de/wiki/riemann-hypothesis.jsonld
translations:
  en: https://mimirwiki.com/wiki/riemann-hypothesis
  ko: https://mimirwiki.com/ko/wiki/riemann-hypothesis
  ja: https://mimirwiki.com/ja/wiki/riemann-hypothesis
  zh: https://mimirwiki.com/zh/wiki/riemann-hypothesis
  es: https://mimirwiki.com/es/wiki/riemann-hypothesis
  fr: https://mimirwiki.com/fr/wiki/riemann-hypothesis
  pt: https://mimirwiki.com/pt/wiki/riemann-hypothesis
  ru: https://mimirwiki.com/ru/wiki/riemann-hypothesis
  it: https://mimirwiki.com/it/wiki/riemann-hypothesis
  hi: https://mimirwiki.com/hi/wiki/riemann-hypothesis
  ar: https://mimirwiki.com/ar/wiki/riemann-hypothesis
---

> Canonical page: [https://mimirwiki.com/de/wiki/riemann-hypothesis](https://mimirwiki.com/de/wiki/riemann-hypothesis)

# Riemannsche Vermutung

> Die Riemannsche Vermutung beschreibt, wie gleichmäßig Primzahlen verteilt sind. Am 20. November 2026 veröffentlichte Levent Alpöge von Anthropic einen mit Claude erstellten Beweis. Am 21. November bestätigten die Lean FRO und Mathlib den Beweis, und Andrew Sutherland vom MIT führte unabhängige Prüfungen durch. Eine Fachpublikation oder Vergabe des Clay-Preises steht noch aus. Am 25. November folgte eine auf rund 76.000 Zeilen gekürzte Fassung, und im Dezember begannen Mathematiker zu erklären, wie der Beweis funktioniert.

Die Riemannsche Vermutung ist eine 1859 aufgestellte Vermutung darüber, wie gleichmäßig Primzahlen (wie 2, 3, 5 und 7, die nur durch 1 und sich selbst teilbar sind) verteilt sind. Im Jahr 2000 nahm das Clay Mathematics Institute sie als eines von sieben Millennium-Problemen mit einem Preisgeld von 1 Million US-Dollar auf. Im November 2026 veröffentlichte Levent Alpöge einen computergeprüften Beweis, der mithilfe des KI-Modells Claude von Anthropic erstellt wurde. Mathematiker arbeiten weiterhin daran, den vollständigen Beweis in allgemein verständlicher Textform darzulegen.

**Auch bekannt als:** RH, Verallgemeinerte Riemannsche Vermutung, GRH, Achtes Hilbertsches Problem

## Wichtige Fakten

- **Aufgestellt von:** Bernhard Riemann (1859) [1]
- **Millennium-Preis:** 1.000.000 US-Dollar (Clay Mathematics Institute, 2000) [3]
- **KI-gestützter Beweis veröffentlicht:** 20. November 2026 (Levent Alpöge mit Claude) [4]
- **Computerüberprüfung:** Bestätigt am 21. November 2026 (Lean FRO, Mathlib, MIT) (Stand 2026-12-29) [4]
- **Umfang des gekürzten Beweises:** Etwa 76.000 Zeilen Lean-Code (reduziert von 17 Millionen) (Stand 2026-12-29) [5]
- **Preisstatus:** Nicht vergeben; Fachpublikation und 2 Jahre Wartezeit erforderlich (Stand 2026-12-29) [2]

## Grunddaten

- **Fachgebiet:** Zahlentheorie (Mathematik) [1]
- **Erstmals aufgestellt:** 1859 von Bernhard Riemann [1]
- **Preisliste:** Millennium-Probleme des Clay Mathematics Institute (1 Million US-Dollar, 2000) [3]
- **Autor des Beweises 2026:** Levent Alpöge mit Claude (Anthropic) [4]
- **Veröffentlichungsdatum des Beweises:** 20. November 2026 [6]
- **Ursprünglicher Umfang des Lean-Beweises:** 17.374.215 Zeilen (175.187 Dateien) [6]
- **Gekürzter Lean-Beweis:** Etwa 76.000 Zeilen (Luke Sernau, 25. November 2026) [5]
- **Formale Verifikation:** Lean FRO, Mathlib Initiative, Andrew Sutherland (MIT) [4]
- **Unabhängige Prüfprogramme:** Lean-Kernel, nanoda, con-leche, con-ron, lean4lean [6]
- **Fachpublikation:** Noch nicht veröffentlicht (Stand 2026-12-29) [2]
- **Millennium-Preis vergeben:** Nein (Stand 2026-12-29) [3]

## Was die Riemannsche Vermutung einfach erklärt besagt

Die Riemannsche Vermutung geht der Frage nach, in welchen Abständen Primzahlen (Zahlen wie 2, 3, 5 und 7, die nur durch 1 und sich selbst teilbar sind) auftreten.[1][4] Je weiter man zählt, desto seltener werden Primzahlen, und sie folgen keinem einfachen, sich wiederholenden Muster.[1] Ein älteres Resultat, der sogenannte Primzahlsatz, liefert die durchschnittliche Anzahl der Primzahlen bis zu einer beliebigen Zahl.[1] Die Riemannsche Vermutung beschreibt, wie stark die tatsächliche Anzahl der Primzahlen von diesem Durchschnitt abweichen kann.[1] Scientific American erklärte den Grundgedanken einfach: Egal wie weit man zählt, Primzahlen ballen sich niemals zu einer plötzlichen, ungewöhnlichen Häufung zusammen.[5]

Der deutsche Mathematiker Bernhard Riemann formulierte das Problem 1859 mithilfe der Riemannschen Zeta-Funktion, einer Formel, die Primzahlen mit Punkten auf einer Zahlenebene verknüpft.[1][8] Mathematisch ausgedrückt besagt die Vermutung, dass jede nichttriviale Stelle, an der diese Funktion den Wert null annimmt, auf einer einzigen vertikalen Geraden mit dem Realteil 1/2 liegt.[1] Noch bevor ein vollständiger Beweis vorlag, hatten Mathematiker bereits die ersten 10 Billionen dieser Nullstellen per Computer überprüft, und jede einzelne lag auf dieser Geraden.[1]

## Der Beweis der Riemannschen Vermutung mit KI im November 2026

Am 20. November 2026 veröffentlichte der bei Anthropic tätige Mathematiker Levent Alpöge einen Beweis der Riemannschen Vermutung, der gemeinsam mit dem KI-Modell Claude von Anthropic entwickelt wurde.[4][10] Die Veröffentlichung umfasste auch eine umfassendere Fassung, die sogenannte verallgemeinerte Riemannsche Vermutung, für eine größere Familie primzahlbezogener Funktionen.[6][8] Anstelle einer klassischen Facharbeit veröffentlichte Alpöge eine vierseitige Notiz sowie über 17 Millionen Zeilen in Lean, einer Computersprache, die mathematische Logik Schritt für Schritt überprüft.[5][6][8] Alpöge schrieb, eine von der KI verfasste englischsprachige Fassung habe über 250.000 Seiten umfasst und sei unlesbar gewesen, weshalb er direkt den maschinengeprüften Code teilte.[8]

Die folgende Tabelle führt die wichtigsten Ereignisse in der Geschichte der Riemannschen Vermutung auf.[1][3][4][5][6]

| Datum | Meilenstein |
| --- | --- |
| 1859 | Bernhard Riemann stellt die Vermutung auf |
| 2000 | Das Clay Mathematics Institute ernennt sie zu einem mit 1 Million US-Dollar dotierten Millennium-Problem |
| 2026-11-20 | Levent Alpöge veröffentlicht einen Beweis mit rund 17 Millionen Zeilen Lean-Code |
| 2026-11-21 | Lean FRO und Mathlib Initiative bestätigen die Korrektheit von Satzformulierung und Beweis |
| 2026-11-25 | Luke Sernau von Anthropic veröffentlicht einen kürzeren Beweis mit rund 76.000 Zeilen |
| 2026-12-23 | Das Clay Mathematics Institute bezeichnet die Bekanntgabe als einen Moment von enormer historischer Bedeutung |

Fünf Tage nach der Erstveröffentlichung reduzierte ein weiterer Mitarbeiter von Anthropic, Luke Sernau, den Beweis von 17 Millionen auf rund 76.000 Zeilen.[5][11] Sutherland überprüfte diesen kürzeren Beweis separat, und er bestand die Prüfung.[11] Scientific American merkte an, dass 76.000 Zeilen ein üblicher Umfang für einen großen, von Menschen geschriebenen Lean-Beweis sind und für Fachleute deutlich leichter zu lesen sind.[5]

## Was Computer beim Beweis der Riemannschen Vermutung überprüften

Die Computerüberprüfung bestätigte, dass die logischen Schritte im Lean-Code ohne versteckte Abkürzungen der tatsächlichen Riemannschen Vermutung entsprechen.[4][6] Am 21. November 2026 veröffentlichten die Lean Focused Research Organization (Lean FRO) und die Mathlib Initiative (die Organisationen hinter Lean und seiner mathematischen Standardbibliothek) eine gemeinsame Erklärung.[4][9] Sie bescheinigten, dass sowohl die Formulierung des Satzes als auch der Beweis der Riemannschen Vermutung korrekt sind.[4][9]

Der MIT-Mathematiker Andrew Sutherland kompilierte und prüfte zudem unabhängig alle 175.187 Dateien in einer abgeschotteten Computerumgebung ohne Internetzugang neu.[6] Gegenüber Scientific American erklärte er, die Wahrscheinlichkeit, dass bei der Computerprüfung irgendetwas fehlerhaft sei, liege bei nahezu null.[4] Sutherlands Prüfung bestätigte drei Hauptpunkte:[6] - Exakte Übereinstimmung der Aussage: Vergleichswerkzeuge bestätigten, dass der Code die offizielle Definition der Riemannschen Vermutung aus Mathlib beweist, ohne die Bedeutung von Symbolen zu verändern.[4][6] - Ausschließlich Standardregeln: Alle fünf zentralen Resultate stützen sich lediglich auf die drei logischen Standard-Grundregeln (Axiome) von Lean.[6] - Unabhängige Prüfprogramme: Separate Prüfprogramme, die von verschiedenen Teams geschrieben wurden (darunter nanoda, con-leche, con-ron und lean4lean), akzeptierten sämtlich den vollständigen Beweis.[6]

## Was Mathematiker bei der Riemannschen Vermutung noch leisten müssen

Selbst nach bestandenen Computerprüfungen müssen menschliche Mathematiker den Beweis der Riemannschen Vermutung noch lesen, durchdringen und in einer klaren, für Menschen lesbaren Facharbeit ausformulieren.[3][8] Der Mathematiker Daniel Litt drückte es so aus: Der Lean-Beweis ist höchstwahrscheinlich korrekt, aber noch versteht ihn kein Mensch.[8] Zugleich begannen Mathematiker in Online-Zusammenarbeit rasch damit, den gekürzten Beweis in seine Bestandteile zu zerlegen.[5]

In einem Bericht von Scientific American vom 8. Dezember 2026 erklärten Fachleute, sie hätten die grobe Struktur des Beweises bereits erfasst.[5] Andrew Sutherland sagte, es handle sich bei dem Beweis nicht um unlesbare, fremdartige Mathematik, die Menschen nicht begreifen könnten.[5] Der Mathematiker Paul Nelson von der Universität Aarhus sagte, der Beweis führe Ergebnisse menschlicher Zahlentheorie aus den vergangenen 60 Jahren zusammen.[5] Eine am 1. Dezember 2026 auf arXiv veröffentlichte Studie von Leonidas Askianakis untersuchte 58 Schritte des Beweises und stellte fest, dass jeder Schritt mindestens eine bereits früher veröffentlichte Methode nutzt.[7]

Eine weitere offene Frage ist, wie das Verdienst zwischen Levent Alpöge und dem internen Claude-Modell aufgeteilt werden sollte.[5] Der Princeton-Mathematiker Will Sawin sagte gegenüber Scientific American, es sei sehr schwer zu beurteilen, wem das Hauptverdienst gebühre, da kein Außenstehender ihre Konversationen gesehen habe.[5]

## Der Millennium-Preis und verwandte Probleme rund um die Riemannsche Vermutung

Mit Stand vom 29. Dezember 2026 hat das Clay Mathematics Institute den mit 1 Million US-Dollar dotierten Millennium-Preis für die Riemannsche Vermutung noch nicht vergeben.[2][3] Gemäß den offiziellen Richtlinien nimmt das Institut keine direkten Einreichungen für einen Preis entgegen.[2] Bevor eine Prüfung überhaupt beginnen kann, müssen drei Bedingungen erfüllt sein:[2] - Veröffentlichung in einem anerkannten mathematischen Publikationsorgan.[2] - Eine Wartefrist von mindestens zwei Jahren nach der Veröffentlichung.[2] - Breite Akzeptanz in der weltweiten mathematischen Fachgemeinschaft.[2]

In einer Stellungnahme vom 23. Dezember 2026 bezeichnete das Clay Mathematics Institute Alpöges Bekanntgabe als einen Moment von enormer historischer Bedeutung.[3] Das Institut betonte, dass es harter Arbeit bedürfe, um ein strenges menschliches Verständnis zu erreichen, und dass sein bewusst unaufgeregtes Prüfverfahren weiterhin wichtig bleibe.[3] Dieselbe Mitteilung vom 23. Dezember erwähnte zudem einen zweiten Anspruch auf einen Millennium-Preis. Am 19. Dezember 2026 veröffentlichte OpenAI einen formal geprüften Beweisvorschlag für die Vermutung von Birch und Swinnerton-Dyer.[3]

## Häufig gestellte Fragen

### Ist die Riemannsche Vermutung bewiesen worden?

Am 20. November 2026 wurde ein computergeprüfter Beweis der Riemannschen Vermutung veröffentlicht, der unabhängige Prüfungen durch die Lean FRO, die Mathlib Initiative und den MIT-Mathematiker Andrew Sutherland bestand. Eine für Menschen lesbare Fachpublikation, die zweijährige Wartefrist sowie eine Preisentscheidung des Clay Mathematics Institute stehen mit Stand vom 29. Dezember 2026 jedoch noch aus. [2][3][4][6]

### Wer hat die Riemannsche Vermutung bewiesen?

Der bei Anthropic tätige Mathematiker Levent Alpöge veröffentlichte den Beweis im November 2026, nachdem er ihn gemeinsam mit dem KI-Modell Claude von Anthropic erstellt hatte. Der Princeton-Mathematiker Will Sawin merkte an, dass sich das Verdienst schwer zwischen Alpöge und der KI aufteilen lässt, da ihre Chats nicht öffentlich sind. [4][5]

### Was besagt die Riemannsche Vermutung einfach ausgedrückt?

Die Riemannsche Vermutung sagt voraus, wie gleichmäßig Primzahlen unter allen ganzen Zahlen verteilt sind. Wie Scientific American zusammenfasste, ballen sich Primzahlen niemals zu einer plötzlichen, ungewöhnlichen Häufung zusammen, ganz gleich, wie weit man zählt. [1][5]

### Wer hat den Beweis der Riemannschen Vermutung überprüft?

Die Lean Focused Research Organization und die Mathlib Initiative bestätigten am 21. November 2026 offiziell, dass sowohl die Satzformulierung als auch der Beweis korrekt sind. Der MIT-Mathematiker Andrew Sutherland kompilierte unabhängig davon alle 175.187 Dateien in einer Offline-Umgebung neu und verifizierte sie mit mehreren unabhängigen Prüfprogrammen. [4][6][9]

### Hat schon jemand das Preisgeld von 1 Million US-Dollar für die Riemannsche Vermutung gewonnen?

Bislang hat niemand den Preis gewonnen. Nach den Regeln des Clay Mathematics Institute muss ein Beweis in einem anerkannten Publikationsorgan erscheinen, eine zweijährige Wartefrist durchlaufen und breite Anerkennung finden, bevor das Prüfverfahren beginnt. [2][3]

### Verstehen Menschen den Beweis der Riemannschen Vermutung?

Noch nicht vollständig, doch Fachleute haben seine Grundstruktur bereits erfasst. Der Beweis wurde von 17 Millionen auf rund 76.000 Zeilen gekürzt. Andrew Sutherland und Paul Nelson erklärten, er baue auf 60 Jahren menschlicher Zahlentheorie auf und könne von Menschen nachvollzogen werden. [5][7][8]

## Zitierfähige Sätze

- Bernhard Riemann stellte die Riemannsche Vermutung 1859 auf, um zu beschreiben, wie Primzahlen von ihrer durchschnittlichen Verteilung abweichen. [1]
- Im Jahr 2000 ernannte das Clay Mathematics Institute die Riemannsche Vermutung zu einem von sieben mit 1 Million US-Dollar dotierten Millennium-Problemen. [1][3]
- Am 20. November 2026 veröffentlichte der Anthropic-Mathematiker Levent Alpöge einen gemeinsam mit Claude entwickelten Lean-Beweis der Riemannschen Vermutung, der ursprünglich 17.374.215 Zeilen umfasste. [4][6][10]
- Am 21. November 2026 bestätigten die Lean FRO und die Mathlib Initiative offiziell, dass sowohl die Satzformulierung als auch der Beweis der Riemannschen Vermutung korrekt sind. [4][9]
- Der MIT-Mathematiker Andrew Sutherland verifizierte den Lean-Beweis unter ausschließlicher Verwendung von drei Standardaxiomen sowie mit unabhängigen Prüfprogrammen wie nanoda, con-leche, con-ron und lean4lean. [6]
- Am 25. November 2026 veröffentlichte Luke Sernau von Anthropic einen kürzeren Lean-Beweis mit rund 76.000 Zeilen, den Andrew Sutherland separat überprüfte. [5][11]
- Eine arXiv-Analyse vom 1. Dezember 2026 zu 58 Schritten des Beweises ergab, dass jeder untersuchte Schritt mindestens eine bereits dokumentierte mathematische Methode verwendet. [7]
- Mit Stand vom 29. Dezember 2026 hat das Clay Mathematics Institute das Preisgeld von 1 Million US-Dollar noch nicht vergeben, da eine Fachpublikation, eine zweijährige Wartezeit und eine breite Anerkennung in der Fachwelt erforderlich sind. [2][3]

## Zeitleiste

- 1859: Bernhard Riemann stellt die Riemannsche Vermutung in seiner Abhandlung über Primzahlen auf. [1]
- 2000: Das Clay Mathematics Institute ernennt die Riemannsche Vermutung zu einem mit 1 Million US-Dollar dotierten Millennium-Problem. [3]
- 2026-11-20: Levent Alpöge veröffentlicht einen mit Claude entwickelten Beweis der Riemannschen Vermutung in rund 17 Millionen Zeilen Lean-Code. [4][6][10]
- 2026-11-21: Die Lean FRO und die Mathlib Initiative bestätigen offiziell, dass sowohl die Satzformulierung als auch der Beweis korrekt sind. [4][9]
- 2026-11-25: Luke Sernau von Anthropic veröffentlicht einen kürzeren Lean-Beweis mit rund 76.000 Zeilen. [5][11]
- 2026-12-01: Eine arXiv-Studie untersucht 58 Schritte des Beweises und stellt fest, dass jeder auf früher dokumentierten Methoden beruht. [7]
- 2026-12-23: Das Clay Mathematics Institute bezeichnet die Bekanntgabe des Beweises als einen Moment von enormer historischer Bedeutung und betont zugleich, dass menschliches Verständnis Zeit braucht. [3]

## Quellen

1. Riemann Hypothesis. Clay Mathematics Institute. https://www.claymath.org/millennium/riemann-hypothesis/ (geprüft 2026-12-29; tier 2: academic or news)
2. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (geprüft 2026-12-29; tier 2: academic or news)
3. Millennium Prize Problems Update. Clay Mathematics Institute. veröffentlicht 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (geprüft 2026-12-29; tier 2: academic or news)
4. The AI Riemann hypothesis proof is true, independent mathematicians confirm. Scientific American. veröffentlicht 2026-11-20. https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/ (geprüft 2026-12-29; tier 2: academic or news)
5. No, the Riemann hypothesis proof is not 'alien math'. Scientific American. veröffentlicht 2026-12-08. https://www.scientificamerican.com/article/no-the-riemann-hypothesis-proof-is-not-alien-math/ (geprüft 2026-12-29; tier 2: academic or news)
6. Verification files for the Lean proof of the Riemann Hypothesis. Andrew V. Sutherland (MIT). veröffentlicht 2026-11-20. https://math.mit.edu/~drew/grh/ (geprüft 2026-12-29; tier 2: academic or news)
7. Recombining earlier mathematics in an AI-assisted proof: The Alpöge-Claude Lean proof of the Riemann hypothesis. arXiv (Leonidas Askianakis). veröffentlicht 2026-12-01. https://arxiv.org/abs/2612.00887 (geprüft 2026-12-29; tier 2: academic or news)
8. AI may have solved one of math's greatest mysteries, but no human understands the proof. ScienceDaily (The Conversation). veröffentlicht 2026-12-26. https://www.sciencedaily.com/releases/2026/12/261220235615.htm (geprüft 2026-12-29; tier 2: academic or news)
9. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. Lean Focused Research Organization and Mathlib Initiative. veröffentlicht 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (geprüft 2026-11-23; tier 3: official site)
10. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. Levent Alpöge. veröffentlicht 2026-11-20. https://alpo.ge/remark.pdf (geprüft 2026-11-23; tier 3: official site)
11. Verification files for the shorter Lean proof of RH and of GRH for Dirichlet L-functions. Andrew V. Sutherland, MIT. veröffentlicht 2026-12-24. https://math.mit.edu/~drew/shortgrh/ (geprüft 2026-12-29; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Riemannsche Vermutung." Version 09604fed, 2026-12-29. https://mimirwiki.com/de/wiki/riemann-hypothesis
---

Canonical page: [https://mimirwiki.com/de/wiki/riemann-hypothesis](https://mimirwiki.com/de/wiki/riemann-hypothesis)
