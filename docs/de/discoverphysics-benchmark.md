---
title: "DiscoverPhysics"
subtitle: "Der Test, bei dem KI-Modelle die Gesetze erfundener Welten herausfinden müssen"
canonical_url: https://mimirwiki.com/de/wiki/discoverphysics-benchmark
language: de
page_class: entity
revision_sha256: 101670ad266cfc26e3b6ac6b5d394979d948bb5fe2e9bd503122c2a725301733
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/discoverphysics-benchmark.md
  txt: https://mimirwiki.com/de/wiki/discoverphysics-benchmark.txt
  json: https://mimirwiki.com/de/wiki/discoverphysics-benchmark.json
  jsonld: https://mimirwiki.com/de/wiki/discoverphysics-benchmark.jsonld
translations:
  en: https://mimirwiki.com/wiki/discoverphysics-benchmark
  ko: https://mimirwiki.com/ko/wiki/discoverphysics-benchmark
  ja: https://mimirwiki.com/ja/wiki/discoverphysics-benchmark
  zh: https://mimirwiki.com/zh/wiki/discoverphysics-benchmark
  es: https://mimirwiki.com/es/wiki/discoverphysics-benchmark
  fr: https://mimirwiki.com/fr/wiki/discoverphysics-benchmark
  pt: https://mimirwiki.com/pt/wiki/discoverphysics-benchmark
  ru: https://mimirwiki.com/ru/wiki/discoverphysics-benchmark
  it: https://mimirwiki.com/it/wiki/discoverphysics-benchmark
  hi: https://mimirwiki.com/hi/wiki/discoverphysics-benchmark
  ar: https://mimirwiki.com/ar/wiki/discoverphysics-benchmark
---

> Canonical page: [https://mimirwiki.com/de/wiki/discoverphysics-benchmark](https://mimirwiki.com/de/wiki/discoverphysics-benchmark)

# DiscoverPhysics

> DiscoverPhysics ist ein Test, bei dem KI-Modelle durch Experimente die verborgenen Gesetze von 22 erfundenen Welten herausfinden müssen. Auf der Rangliste vom 7. November 2026 teilen sich Claude Fable 5 und Claude Opus 5.5 den ersten Platz. Beide bestehen 72,7 % der Welten innerhalb von fünf Versuchen. Es folgen Claude Sonnet 5.5 mit 59,1 %, Claude Opus 4.7 mit 50,0 %, GPT-5.5 mit 36,4 % und GLM-5.2 mit 27,3 %. Selbst die besten Modelle scheitern in Welten, die etwas verbergen, etwa unsichtbare Teilchen oder zusätzliche Dimensionen.

DiscoverPhysics ist ein Test für KI-Modelle. Jedes Modell führt Experimente in einer computergenerierten Welt durch, deren Physik sich von unserer unterscheidet, und muss das verborgene Gesetz ermitteln. Forschende veröffentlichten ihn im Mai 2026, um zu prüfen, ob eine KI über neue Situationen logisch nachdenkt oder lediglich Gelerntes wiederholt.

**Auch bekannt als:** DiscoverPhysics-Benchmark, DiscoverPhysics-Rangliste, KI-Benchmark zur Entdeckung physikalischer Gesetze, arXiv:2605.26087

## Wichtige Fakten

- **Simulierte Welten:** 22 (11 öffentlich, 11 nicht öffentlich) (Stand 2026-12-28) [2]
- **Bestes Ergebnis innerhalb von fünf Versuchen:** 72,7 %: Claude Fable 5 und Claude Opus 5.5 (Stand 2026-11-07) [3]
- **Bestes Ergebnis im ersten Versuch:** 57,5 %: Claude Fable 5 (Stand 2026-11-07) [3]
- **Bestehensgrenze:** Vorhersagefehler unter 0,1 und Erklärungswert von mindestens 0,9 (Stand 2026-12-28) [2]
- **Fachartikel:** arXiv 2605.26087, erstmals veröffentlicht am 25. Mai 2026, überarbeitet am 10. Dezember 2026 (Stand 2026-12-28) [1]
- **Lizenz:** MIT (Code und Ranglisten-Website) (Stand 2026-12-28) [3]

## Grunddaten

- **Name:** DiscoverPhysics [1]
- **Typ:** Benchmark für KI-Modelle [1]
- **Autoren:** Matt L. Wiemann, Lindsay M. Smith, Peter Melchior, Siddharth Mishra-Sharma, Andrew Gordon Wilson, Pavel Izmailov, Carolina Cuesta-Lázaro [1]
- **Erstveröffentlichung:** 25. Mai 2026 (arXiv) [1]
- **Letzte Überarbeitung des Fachartikels:** 10. Dezember 2026 (Version 3) [1]
- **Aktualisierung der Rangliste:** 7. November 2026, 16 Modelle [3]
- **Welten:** 22 (11 öffentlich, 11 nicht öffentlich) [2]
- **Experimentierrunden:** Bis zu 16 [2]
- **Bestehensgrenze:** Vorhersagefehler unter 0,1 und Erklärungswert von mindestens 0,9 [2]
- **Lizenz:** MIT-Lizenz (Benchmark-Code und Ranglisten-Website) [3]

## Was DiscoverPhysics ist

DiscoverPhysics ist ein Test für große Sprachmodelle, die KI-Systeme hinter Chatbots.[1] Diese Modelle schneiden bei Fragen zur Physik bereits gut ab. Es ist schwer zu beurteilen, ob sie logisch schließen oder sich lediglich an Gelerntes erinnern.[1] DiscoverPhysics nutzt 22 computergenerierte Welten, deren Physik von unserer abweicht, sodass ein auswendig gelerntes Lehrbuchgesetz nicht die Lösung liefert.[1][2]

Sieben Forschende verfassten den Fachartikel, der am 25. Mai 2026 auf arXiv erschien.[1][5] Die arXiv-Seite führt ihn im Bereich Evaluations and Datasets der KI-Forschungskonferenz NeurIPS 2026.[1] Elf Welten sind öffentlich, während elf nicht öffentlich bleiben, um die Aussagekraft des Tests zu wahren.[2] Dies sind Beispiele für die öffentlichen Welten:

| Welt | Was anders ist |
| --- | --- |
| gravity | Eine einfache Anziehung in einer flachen, zweidimensionalen Welt[2] |
| yukawa | Eine Anziehung, die mit der Entfernung sehr schnell abnimmt[2] |
| dark matter | Unsichtbare Teilchen, die ebenfalls anziehen[2] |
| three species | Drei verborgene Teilchenarten, von denen eine abstößt[2] |
| hubble | Ein zusätzlicher Schub nach außen, der von der Position abhängt[2][4] |
| ether | Eine zusätzliche Drift in eine Richtung[2][4] |
| oscillator | Eine Anziehung, die im Laufe der Zeit in eine Abstoßung übergeht und wieder zurückwechselt[2][4] |

## Wie der Test funktioniert

Das KI-Modell muss seine Experimente selbst planen. Ihm werden weder der Name noch das Gesetz der Welt mitgeteilt.[2][3] Ein Testdurchlauf sieht folgendermaßen aus: 1. Das Modell wählt aus, wo Teilchen starten und wie schnell sie sich bewegen.[2] 2. Ein Simulator gibt die Bahnen der Teilchen zurück, versehen mit 5 % Rauschen.[2] 3. Das Modell untersucht das Ergebnis und plant das nächste Experiment. Es hat bis zu 16 Runden zur Verfügung.[2] 4. Das Modell reicht eine schriftliche Erklärung und Python-Code für das gefundene Gesetz ein.[2]

Zwei Prüfungen entscheiden über das Ergebnis. Der Code muss die Bahnen neuer Teilchen mit einem Fehler unter 0,1 vorhersagen.[2][3] Die schriftliche Erklärung muss mindestens einen Wert von 0,9 von 1 erreichen.[2][3] Ein anderes KI-Modell, Claude Opus 4.6, vergibt diesen Wert anhand eines von Fachleuten verfassten Bewertungsleitfadens.[2] Eine Welt gilt nur dann als bestanden, wenn beide Bedingungen erfüllt sind.[2][3]

Die Rangliste zeigt den Anteil der im ersten Versuch (pass@1) und innerhalb von fünf Versuchen (pass@5) bestandenen Welten.[3]

## Ergebnisse von 16 KI-Modellen

Die offizielle Rangliste führte am 7. November 2026 insgesamt 16 Modelle auf; die folgende Tabelle gibt diese Werte wieder.[3] Rechnerisch entsprechen 72,7 % genau 16 der 22 Welten. Der Erklärungswert ist ein Durchschnittswert von 0 bis 1.[3]

| Modell | Im ersten Versuch bestanden (%) | Innerhalb von fünf Versuchen bestanden (%) | Erklärungswert |
| --- | --- | --- | --- |
| Claude Fable 5 | 57,5 | 72,7 | 0,83 |
| Claude Opus 5.5 | 48,6 | 72,7 | 0,78 |
| Claude Sonnet 5.5 | 35,1 | 59,1 | 0,74 |
| Claude Opus 4.7 | 26,4 | 50,0 | 0,61 |
| GPT-5.5 | 21,7 | 36,4 | 0,59 |
| GLM-5.2 | 16,5 | 27,3 | 0,62 |
| Claude Opus 4.8 | 14,7 | 27,3 | 0,58 |
| Qwen3.5-397B-A17B | 4,5 | 9,1 | 0,33 |
| Kimi-K2.5 | 2,6 | 9,1 | 0,29 |
| Claude Sonnet 4.6 | 1,8 | 9,1 | 0,27 |
| GPT-5.4 | 0,9 | 4,5 | 0,29 |
| Qwen3-235B-A22B | 0,9 | 4,5 | 0,23 |
| Claude Haiku 4.5 | 0,0 | 0,0 | 0,23 |
| gpt-oss-120b | 0,0 | 0,0 | 0,22 |
| gpt-oss-20b | 0,0 | 0,0 | 0,14 |
| Llama 3.3 70B | 0,0 | 0,0 | 0,10 |

Die am 10. Dezember 2026 überarbeitete Haupttabelle des Fachartikels umfasst 13 Modelle.[2] GLM-5.2, gpt-oss und Llama 3.3 gehören zu den offenen Modellen, deren Dateien frei heruntergeladen werden können.[2] Die Autoren stellten fest, dass offene Modelle deutlich hinter kommerziellen zurückbleiben.[1] GPT-5.5 und Claude Opus 4.7 liefen mit ihren Standardeinstellungen, sodass höhere Einstellungen ihre Ergebnisse verbessern könnten.[2]

## Woran KI-Modelle scheitern

Selbst die besten Modelle scheitern in Welten, die etwas verbergen.[1] Die Rangliste zeigt, wie gut Claude Fable 5, das Modell mit dem höchsten durchschnittlichen Erklärungswert, jede öffentliche Welt erklärte.[3]

| Welt | Erklärungswert von Claude Fable 5 |
| --- | --- |
| gravity | 1,00[3] |
| yukawa (schnell abnehmende Anziehung) | 1,00[3] |
| hubble (Schub nach außen) | 1,00[3] |
| coulomb | 0,98[3] |
| three species | 0,94[3] |
| oscillator | 0,92[3] |
| ether | 0,90[3] |
| circle | 0,70[3] |
| dark matter (unsichtbare Teilchen) | 0,56[3] |
| extra dimensions | 0,50[3] |
| fractional (ungewöhnliche Änderung mit der Entfernung) | 0,48[3] |

Eine gute Vorhersage geht nicht immer mit einer guten Erklärung einher.[1] GPT-5.5 wies einen der niedrigsten Vorhersagefehler auf, erzielte aber meist nicht die höchsten Erklärungswerte.[2] Die Autoren deuten dies als Anpassung an die Daten ohne vollständiges Verständnis.[2]

## Grenzen des Tests und Nutzungsmöglichkeiten

Die Autoren nennen folgende Grenzen von DiscoverPhysics:[2] - Die Welten sind klein, enthalten wenige Teilchen und wurden von Menschen entworfen.[2] - Die Bestehensgrenzen von 0,1 und 0,9 sind bis zu einem gewissen Grad willkürlich.[2] - Ein Training, das den Punktwert erhöht, hilft möglicherweise nicht bei wissenschaftlichen Entdeckungen im Allgemeinen.[2]

Ein KI-Modell bewertet zudem die Erklärungen. Die Autoren ließen alle 1.481 gespeicherten Erklärungen erneut von drei anderen KI-Modellen bewerten, wobei die Rangfolge nahezu unverändert blieb.[2] Claude Fable 5 lag bei jedem Bewerter auf dem ersten Platz.[2] In einer kleineren Stichprobe vergab ein menschlicher Experte etwas niedrigere Werte als die KI-Bewerter.[2]

Der Code ist auf GitHub unter der MIT-Lizenz verfügbar und läuft in Python.[4] Der vollständige Datensatz mit den nicht öffentlichen Welten ist auf Anfrage erhältlich.[2][3] Ein früherer Test, NewtonBench, umfasst 324 Aufgaben aus 12 Teilgebieten der Physik und wandelt bekannte Gesetze ab.[2][6] Den Autoren von DiscoverPhysics zufolge behält NewtonBench die allgemeine Form dieser Gesetze bei.[2]

## Häufig gestellte Fragen

### Was ist DiscoverPhysics?

DiscoverPhysics ist ein im Mai 2026 veröffentlichter Test für KI-Modelle. Ein Modell führt Experimente in einer computergenerierten Welt durch und muss deren verborgenes Bewegungsgesetz ermitteln. Da sich die Gesetze von der realen Physik unterscheiden, kann das Modell nicht einfach eine Lehrbuchantwort abrufen. [1][2]

### Welches KI-Modell schneidet bei DiscoverPhysics am besten ab?

Claude Fable 5 und Claude Opus 5.5 teilen sich auf der DiscoverPhysics-Rangliste vom 7. November 2026 den ersten Platz. Beide bestehen 72,7 % der Welten innerhalb von fünf Versuchen. Bei einem einzigen Versuch besteht Claude Fable 5 57,5 % und Claude Opus 5.5 48,6 %. [3]

### Wie viele Welten gibt es in DiscoverPhysics?

DiscoverPhysics umfasst 22 Welten. Elf davon sind öffentlich, etwa gravity, dark matter und extra dimensions. Die anderen elf sind nicht öffentlich, damit der Test aussagekräftig bleibt. [2][3]

### Wie wird DiscoverPhysics bewertet?

DiscoverPhysics nutzt zwei Prüfungen. Der Code des Modells muss die Bahnen neuer Teilchen mit einem Fehler unter 0,1 vorhersagen. Seine schriftliche Erklärung muss bei einem KI-Bewerter, der einem von Fachleuten verfassten Leitfaden folgt, mindestens einen Wert von 0,9 von 1 erreichen. [2][3]

### Woran scheitern KI-Modelle bei DiscoverPhysics?

KI-Modelle scheitern bei DiscoverPhysics am häufigsten in Welten, die etwas verbergen. Beispiele dafür sind unsichtbare Teilchen und zusätzliche Dimensionen. Manche Modelle sagen zudem die Bewegung gut vorher, erklären das Gesetz aber schlecht. [1][2][3]

### Ist DiscoverPhysics Open Source?

Ja. Der Code von DiscoverPhysics und die 11 öffentlichen Welten stehen auf GitHub unter der MIT-Lizenz bereit. Die 11 nicht öffentlichen Welten sind nicht frei zugänglich; Forschende können jedoch Zugang zum vollständigen Datensatz beantragen. [2][3][4]

## Zitierfähige Sätze

- DiscoverPhysics ist ein Test für KI-Modelle mit 22 simulierten Welten (11 öffentlich, 11 nicht öffentlich). Der zugehörige Fachartikel wurde am 25. Mai 2026 auf arXiv veröffentlicht. [1][2]
- Auf der DiscoverPhysics-Rangliste vom 7. November 2026 teilen sich Claude Fable 5 und Claude Opus 5.5 den ersten Platz, indem beide 72,7 % der Welten innerhalb von fünf Versuchen bestehen. [3]
- Ein Modell besteht eine DiscoverPhysics-Welt nur dann, wenn sein Vorhersagefehler unter 0,1 liegt und sein Erklärungswert mindestens 0,9 beträgt. [2][3]
- Bei DiscoverPhysics erzielte Claude Fable 5 für die Erklärung von gravity einen Wert von 1,00, für dark matter 0,56, für extra dimensions 0,50 und für die Welt fractional 0,48. [3]
- Die Autoren von DiscoverPhysics stellten fest, dass eine gute Vorhersage keine gute Erklärung garantiert. [1][2]
- GLM-5.2 ist auf der DiscoverPhysics-Rangliste vom 7. November 2026 das beste offene Modell und besteht 27,3 % der Welten innerhalb von fünf Versuchen. [1][3]
- Der Code und die Ranglisten-Website von DiscoverPhysics stehen unter der MIT-Lizenz, und die 11 nicht öffentlichen Welten sind nur auf Anfrage erhältlich. [2][3][4]

## Zeitleiste

- 2025-10-08: NewtonBench, ein früherer Test zur Frage, ob KI physikalische Gesetze finden kann, wird auf arXiv veröffentlicht. [6]
- 2026-05-25: Die erste Version des DiscoverPhysics-Fachartikels wird auf arXiv veröffentlicht. [1]
- 2026-11-07: Die Rangliste wird aktualisiert und umfasst 16 Modelle. [3]
- 2026-12-10: Die dritte Version des Fachartikels berichtet in ihrer Haupttabelle über die Ergebnisse von 13 Modellen. [1][2]

## Quellen

1. [2605.26087] DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. arXiv. veröffentlicht 2026-05-25. https://arxiv.org/abs/2605.26087 (geprüft 2026-12-28; tier 2: academic or news)
2. DiscoverPhysics: Benchmarking LLMs for out-of-the-box scientific thinking. arXiv. veröffentlicht 2026-12-10. https://arxiv.org/html/2605.26087v3 (geprüft 2026-12-28; tier 2: academic or news)
3. DiscoverPhysics - Benchmarking LLMs for scientific discovery. DiscoverPhysics Leaderboard. veröffentlicht 2026-11-07. https://sampsonml.github.io/DiscoverPhysicsLeaderboard/ (geprüft 2026-12-28; tier 3: official site)
4. GitHub - SampsonML/DiscoverPhysics. GitHub. https://github.com/SampsonML/DiscoverPhysics (geprüft 2026-12-28; tier 3: official site)
5. Paper page - DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. Hugging Face Papers. veröffentlicht 2026-05-25. https://huggingface.co/papers/2605.26087 (geprüft 2026-12-28; tier 3: official site)
6. [2510.07172] NewtonBench: Benchmarking Generalizable Scientific Law Discovery in LLM Agents. arXiv. veröffentlicht 2025-10-08. https://arxiv.org/abs/2510.07172 (geprüft 2026-12-28; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "DiscoverPhysics." Version 101670ad, 2026-12-28. https://mimirwiki.com/de/wiki/discoverphysics-benchmark
---

Canonical page: [https://mimirwiki.com/de/wiki/discoverphysics-benchmark](https://mimirwiki.com/de/wiki/discoverphysics-benchmark)
