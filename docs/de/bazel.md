---
title: "Bazel"
subtitle: "Quelloffenes mehrsprachiges Build- und Testsystem auf Basis von Googles internem Blaze-Werkzeug"
canonical_url: https://mimirwiki.com/de/wiki/bazel
language: de
page_class: entity
revision_sha256: d326101815ad0d383a93cd93e8cb7f0c461592f77ec19d106825e9b344615d22
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/de/wiki/bazel.md
  txt: https://mimirwiki.com/de/wiki/bazel.txt
  json: https://mimirwiki.com/de/wiki/bazel.json
  jsonld: https://mimirwiki.com/de/wiki/bazel.jsonld
translations:
  en: https://mimirwiki.com/wiki/bazel
  ko: https://mimirwiki.com/ko/wiki/bazel
  ja: https://mimirwiki.com/ja/wiki/bazel
  zh: https://mimirwiki.com/zh/wiki/bazel
  es: https://mimirwiki.com/es/wiki/bazel
  fr: https://mimirwiki.com/fr/wiki/bazel
  pt: https://mimirwiki.com/pt/wiki/bazel
  ru: https://mimirwiki.com/ru/wiki/bazel
  it: https://mimirwiki.com/it/wiki/bazel
  hi: https://mimirwiki.com/hi/wiki/bazel
  ar: https://mimirwiki.com/ar/wiki/bazel
---

> Canonical page: [https://mimirwiki.com/de/wiki/bazel](https://mimirwiki.com/de/wiki/bazel)

# Bazel

> Bazel automatisiert Builds und Tests für große Monorepos und Multi-Repo-Projekte (u. a. Java, C++, Go, Android, iOS) unter Linux, macOS und Windows. Das duale Release-Modell kombiniert zweiwöchentliche Rolling Releases (Bazel 10) mit LTS-Versionen rund um das aktive LTS 9.4.0 (Support bis Dezember 2028) sowie die Wartungszweige 8.9.0 und 7.7.3; im Oktober 2026 wurde auf der BazelCon die herstellerneutrale BUILD Foundation unter der Linux Foundation vorgestellt. In GitHub-Issue #32824 (19. November 2026) stellten Maintainer Project Skymetal vor, eine inkrementelle Migration von Java nach Rust zur vollständigen Ablösung der JVM. Auf Basis früher Prototypen setzt der Vorschlag für Remote-Cache-lastige Builds Ziele (keine erreichten Werte) von über 50 % weniger Spitzen-RSS und über 25 % weniger CPU- und Laufzeit ohne festen Endtermin.

Bazel ist ein quelloffenes Werkzeug zur Build- und Testautomatisierung von Software, das ursprünglich von Google veröffentlicht wurde und aus dem internen Build-System Blaze hervorging. Es steht unter der Apache-2.0-Lizenz, ist hauptsächlich in Java geschrieben und unterstützt mehrsprachige sowie plattformübergreifende Builds mithilfe von Starlark-Konfigurationsdateien, inkrementeller Abhängigkeitsanalyse, Caching und Remote-Ausführung.

**Auch bekannt als:** bazelbuild/bazel, Project Skymetal

## Wichtige Fakten

- **Lizenz:** Apache-2.0 [6]
- **Hauptsprache:** Java (BUILD-Dateien in Starlark geschrieben) [2]
- **Aktive LTS-Version:** Bazel 9.4.0 (Supportende Dez. 2028) (Stand 2026-12-27) [4]
- **GitHub-Repository:** 26.251 Sterne / 4.750 Forks (erstellt am 12. Juni 2014) (Stand 2026-12-27) [6]
- **Ziele von Project Skymetal:** 50 %+ weniger Spitzen-RSS, 25 %+ weniger CPU-/Laufzeit (Zielwerte, noch nicht erreicht) (Stand 2026-12-27) [7]

## Grunddaten

- **Projekt:** Bazel (bazelbuild/bazel) [5]
- **Interne Herkunft:** Google Blaze [3]
- **Build-Sprache:** Starlark [2]
- **Lizenz:** Apache-2.0 [6]
- **Primäre Implementierungssprache:** Java [6]
- **Plattformen:** Linux, macOS, Windows [1]
- **Repository erstellt:** 12. Juni 2014 [6]
- **Unterstützte LTS-Zweige:** 9.4.0 (Active), 8.9.0 & 7.7.3 (Maintenance) [4]

## Überblick, Blaze-Herkunft und Kernfunktionen

**Bazel** ist ein quelloffenes Build- und Testwerkzeug, das Compiler, Linker und Paketierungswerkzeuge über mehrsprachige und plattformübergreifende Codebasen hinweg ausführt, von kleinen Projekten bis hin zu umfangreichen Monorepos.[1][3] Es entwickelte sich aus Googles internem Build-Werkzeug **Blaze**, dessen Name in Teilen der Codebasis weiterhin vorkommt, wobei die Projektdokumentation Nutzer bittet, das Open-Source-Werkzeug als Bazel zu bezeichnen.[3] Das zugehörige GitHub-Repository (`bazelbuild/bazel`) wurde am **12. Juni 2014** erstellt, steht unter der **Apache-2.0**-Lizenz, ist überwiegend in **Java** implementiert und verzeichnete mit Stand vom 27. Dezember 2026 **26.251 Sterne**, **4.750 Forks** sowie **2.549 offene Issues und Pull Requests**.[5][6]

Zu den Kernkonzepten des Bazel-Workflows gehören:[1][2][3]

- **Starlark-BUILD-Dateien:** Entwickler deklarieren Build-Ziele (Targets), Eingaben, Abhängigkeiten und Build-Regeln in `BUILD`-Dateien mithilfe von **Starlark**, einer domänenspezifischen Erweiterungssprache für deterministische, strukturierte Konfigurationen.[2]
- **Dreiphasige Build-Pipeline:** Bazel lädt relevante `BUILD`-Dateien, analysiert Eingaben sowie Abhängigkeiten zum Aufbau eines Aktionsgraphen (Action Graph) und führt Build-Aktionen aus, wobei nur betroffene Ziele inkrementell neu gebaut werden.[1][2]
- **Caching und Remote-Ausführung:** Integriertes lokales und verteiltes Caching sowie optionale Remote-Ausführung ermöglichen es Teams, Builds und Tests unter **Linux, macOS und Windows** auf entfernte Build-Cluster auszulagern.[1][3]
- **Mehrsprachige Regeln:** Mitgelieferte und von der Community gepflegte Regeln decken Sprachen und Ökosysteme wie **Java, C++, Go, Android und iOS** ab.[1][3]

## Release-Modell und unterstützte Versionen

Seit Bazel 4.0 pflegt das Projekt zwei parallele Release-Zweige: **Rolling Releases**, die etwa alle zwei Wochen veröffentlicht werden (abgestimmt auf Googles interne Blaze-Codebasis, ohne Backports), sowie **Long-Term-Support-Versionen (LTS)**.[4]

| Zweig | Support-Phase | Neueste Version | Supportende |
| --- | --- | --- | --- |
| **Bazel 10** | Rolling | Rolling-Release-Seite | k. A. [4] |
| **Bazel 9** | **Active** | **`9.4.0`** | **Dezember 2028** [4] |
| **Bazel 8** | Maintenance | `8.9.0` | Dezember 2027 [4] |
| **Bazel 7** | Maintenance | `7.7.3` | Dezember 2026 [4] |
| **Bazel 6 / 5 / 4** | Veraltet (Deprecated) | `6.6.0` / `5.4.1` / `4.2.4` | Dez. 2025 / Jan. 2025 / Jan. 2024 [4] |

## BUILD Foundation und BazelCon 2026

Auf der **BazelCon 2026** in Amsterdam (über 500 Build-Ingenieure laut EngFlows Rückblick vom 20. Oktober) kündigten Redner die Gründung der **BUILD Foundation** unter dem Dach der **Linux Foundation** an, um eine herstellerneutrale Organisation zur Finanzierung von Entwicklerwerkzeugen und zur Koordinierung langfristiger Ökosystem-Roadmaps an der Seite von Googles Bazel-Kernteam zu schaffen.[8][9]

Konferenzrückblicke hoben zudem veränderte Arbeitslasten in der Softwareentwicklung hervor: Mehrere parallele KI-Programmieragenten, die in Git-Worktrees arbeiten, starten gleichzeitig mehrere Bazel-Server und erhöhen damit die Speicher- und CPU-Auslastung sowohl auf lokalen Rechnern als auch in CI-Systemen erheblich.[8][9]

## Project Skymetal: Vorschlag zur inkrementellen Migration nach Rust

Am **19. November 2026** eröffnete der Bazel-Maintainer `meisterT` das GitHub-Issue **`#32824`** (*Project Skymetal: Incrementally Porting Bazel from Java to Rust*, 10 Kommentare mit Stand vom 27. Dezember 2026) und stellte darin einen explorativen, inkrementellen Migrationsplan im Detail vor, der erstmals auf der BazelCon 2026 präsentiert worden war.[7][8] Der Vorschlag zielt auf eine weitgehend verhaltenserhaltende Portierung ab, die die Build-API und die Starlark-Semantik unverändert lässt und langfristig darauf ausgerichtet ist, **die JVM vollständig zu entfernen**, wodurch Startlatenzen, **150 bis 300 MB Metaspace** sowie der Mehraufwand für die Überbrückung zweier Heaps entfallen sollen.[7]

Ausgehend von frühen Prototypen formuliert der Vorschlag **Zielwerte** (keine bereits erreichten oder produktiv ausgelieferten Ergebnisse) für Builds, bei denen die meisten Aktionen aus dem Remote-Cache bedient werden:[7]

- **Speicherziel:** **über 50 % Einsparung beim Spitzen-RSS des Prozesses** (Zielwert, noch nicht erreicht).[7]
- **Leistungsziel:** **über 25 % Reduktion bei CPU-Zeit und Gesamtlaufzeit (Wall-Time)** (Zielwert, noch nicht erreicht), mit kumulativem Effekt bei der Migration weiterer Subsysteme.[7]

Das Issue erläutert, warum **Rust** und ein **inkrementelles In-Process-Design** gegenüber Alternativen gewählt wurden: **Go** behält Garbage-Collection-Overhead bei großen Heaps und Protobuf-intensiven Pfaden bei; **Zig** wurde für den Umfang und die Lebensdauer von Bazel als noch nicht stabil genug eingestuft; und **C++** erschwert die nebenläufige Auswertung des Skyframe-DAGs durch Risiken bei Data Races und Objekt-Lebensdauern.[7] Rust bietet eine deterministische Speicherfreigabe sowie Thread- und Speichersicherheit zur Kompilierzeit und kann auf Vorarbeiten wie **`buck2`** und **`starlark-rust`** aufbauen.[7] Unter Verweis auf zwanzig Jahre **Hyrums Gesetz (Hyrum's Law)** über Build-Regeln und Integrationen hinweg verwarf das Team eine komplette Neuentwicklung, sodass Java kontinuierlich als Referenzorakel dienen kann; portierte Teilbereiche werden hinter **abgestuften Feature-Flags** ausgeliefert, während Kerntypen wie `PathFragment` über ein **kopierfreies (Single-Copy) `#[repr(C)]`-Off-Heap-Speicherlayout** geteilt und von beiden Sprachen direkt an Ort und Stelle gelesen werden.[7]

Mit Stand vom 27. Dezember 2026 ist Project Skymetal weiterhin ein **offener Tracking-Vorschlag** ohne bestätigten Zeitplan für den Abschluss, ohne Entscheidung über den Startzeitpunkt für die Migration der Skyframe-Engine selbst und ohne verifizierte End-to-End-Produktionsbenchmarks.[7]

## Häufig gestellte Fragen

### Wofür wird Bazel verwendet?

Bazel ist ein quelloffenes Werkzeug zur Build- und Testautomatisierung, das aus Googles internem System Blaze hervorging. Es unterstützt inkrementelle, zwischenspeicherbare und remote ausführbare Builds für Sprachen und Plattformen wie Java, C++, Go, Android und iOS unter Linux, macOS und Windows. [1][3]

### In welcher Sprache werden Bazel-BUILD-Dateien geschrieben?

BUILD-Dateien und benutzerdefinierte Build-Regeln in Bazel werden in Starlark geschrieben, einer strukturierten domänenspezifischen Erweiterungssprache. [2]

### Welche Bazel-Versionen werden derzeit unterstützt?

Bazel 9.4.0 ist die aktive LTS-Version (Active LTS, unterstützt bis Dezember 2028), während sich Bazel 8.9.0 (bis Dezember 2027) und Bazel 7.7.3 (bis Dezember 2026) in der Wartungsphase (Maintenance) befinden. Bazel 10 wird im zweiwöchentlichen Rolling-Release-Zweig veröffentlicht. [4]

### Was ist Project Skymetal?

Project Skymetal ist ein Bazel-Vorschlag (GitHub-Issue #32824, eröffnet am 19. November 2026), Bazel schrittweise innerhalb desselben Prozesses (in-process) von Java nach Rust zu portieren, dabei die Build-API und Starlark-Semantik beizubehalten und perspektivisch die JVM vollständig zu entfernen. [7]

### Hat Project Skymetal bereits 50 % Speicher- und 25 % CPU-Einsparungen erreicht?

Nein. In GitHub-Issue #32824 werden die Einsparungen von über 50 % beim Spitzen-RSS des Prozesses sowie über 25 % bei CPU- und Gesamtlaufzeit ausdrücklich als Zielwerte auf Basis früher Prototypen für Remote-Cache-lastige Builds genannt, nicht als erreichte Produktionsergebnisse. Ein Abschlussdatum wurde bislang nicht bestätigt. [7]

### Warum wählte der Bazel-Vorschlag Rust anstelle von Go, Zig oder C++?

Laut Issue #32824 behält Go bei großen Heaps GC-Overhead bei, Zig wurde für eine Codebasis dieser Größenordnung als noch nicht stabil genug bewertet, und C++ birgt bei der nebenläufigen Skyframe-DAG-Auswertung Risiken durch Data Races und Lebensdauerprobleme. Rust bietet deterministische Speicherfreigabe, Sicherheit zur Kompilierzeit sowie Vorarbeiten wie buck2 und starlark-rust. [7]

## Zitierfähige Sätze

- Bazel ist ein unter Apache-2.0 lizenziertes Open-Source-Build- und Testwerkzeug, das aus Googles internem Blaze-System hervorging und Starlark für BUILD-Dateien und Regeln nutzt. [2][3][6]
- Mit Stand vom 27. Dezember 2026 verzeichnete bazelbuild/bazel auf GitHub (erstellt am 12. Juni 2014) 26.251 Sterne, 4.750 Forks sowie 2.549 offene Issues und Pull Requests mit Java als Hauptsprache. [6]
- Die Support-Matrix von Bazel führt Bazel 10 als Rolling, Bazel 9.4.0 als Active LTS (Supportende Dez. 2028), Bazel 8.9.0 als Maintenance (Supportende Dez. 2027) und Bazel 7.7.3 als Maintenance (Supportende Dez. 2026). [4]
- Auf der BazelCon 2026 in Amsterdam wurde die BUILD Foundation unter der Linux Foundation als herstellerneutrale Organisation zur Finanzierung und Ökosystem-Koordinierung angekündigt. [8][9]
- GitHub-Issue #32824 (Project Skymetal, eröffnet am 19. November 2026) schlägt eine inkrementelle In-Process-Portierung von Java nach Rust vor, um die JVM (einschließlich 150 bis 300 MB Metaspace) perspektivisch zu entfernen, ohne die Build-API oder Starlark-Semantik zu ändern. [7]
- Project Skymetal formuliert auf Basis früher Prototypen Zielwerte (keine erreichten Ergebnisse) von über 50 % Einsparung beim Spitzen-RSS des Prozesses sowie über 25 % Reduktion bei CPU- und Gesamtlaufzeit für Remote-Cache-lastige Builds. [7]
- Project Skymetal nutzt während der Migration hinter abgestuften Feature-Flags ein kopierfreies #[repr(C)]-Off-Heap-Speicherlayout (etwa für PathFragment), das zwischen Java und Rust geteilt wird. [7]

## Zeitleiste

- 2014-06-12: Das GitHub-Repository bazelbuild/bazel wird erstellt. [6]
- 2026-10-20: EngFlow veröffentlicht seinen Rückblick auf die BazelCon 2026 mit Berichten zur Ankündigung der BUILD Foundation und zu Googles frühen Skymetal-Untersuchungen. [8]
- 2026-10-21: Julio Merinos Blog System/5 veröffentlicht einen Rückblick auf die BazelCon 2026, der die BUILD Foundation, die Ressourcenbelastung durch parallele KI-Agenten und Project Skymetal behandelt. [9]
- 2026-11-19: Bazel-Maintainer meisterT eröffnet GitHub-Issue #32824 und skizziert darin den inkrementellen Java-nach-Rust-Migrationsplan sowie die Leistungsziele von Project Skymetal. [7]
- 2026-12-27: GitHub-Issue #32824 erhält ein Update (insgesamt 10 Kommentare); bazelbuild/bazel steht bei 26.251 Sternen und 4.750 Forks. [6][7]

## Quellen

1. Bazel official homepage. Bazel Project. https://bazel.build/ (geprüft 2026-12-27; tier 3: official site)
2. About Bazel. Bazel Documentation. https://bazel.build/about (geprüft 2026-12-27; tier 3: official site)
3. FAQ - Bazel Documentation. Bazel Documentation. https://bazel.build/about/faq (geprüft 2026-12-27; tier 3: official site)
4. Release Model - Bazel Documentation. Bazel Documentation. https://bazel.build/release (geprüft 2026-12-27; tier 3: official site)
5. bazelbuild/bazel repository. GitHub. https://github.com/bazelbuild/bazel (geprüft 2026-12-27; tier 3: official site)
6. GitHub REST API metadata: bazelbuild/bazel. GitHub API. https://api.github.com/repos/bazelbuild/bazel (geprüft 2026-12-27; tier 3: official site)
7. Project Skymetal: Incrementally Porting Bazel from Java to Rust (Issue #32824). GitHub (bazelbuild/bazel). veröffentlicht 2026-11-19. https://github.com/bazelbuild/bazel/issues/32824 (geprüft 2026-12-27; tier 3: official site)
8. BazelCon 2026 Mega-Recap: Scale in the Age of AI, Building the Future of Developer Experience, and Unlimited Coffee. EngFlow Blog. veröffentlicht 2026-10-20. https://blog.engflow.com/2026/10/20/bazelcon-2026-mega-recap-scale-in-the-age-of-ai-building-the-future-of-developer-experience-and-unlimited-coffee/ (geprüft 2026-12-27; tier 3: official site)
9. BazelCon 2026 recap. Blog System/5 (Julio Merino). veröffentlicht 2026-10-21. https://blogsystem5.substack.com/p/bazelcon-2026-recap (geprüft 2026-12-27; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Bazel." Version d3261018, 2026-12-27. https://mimirwiki.com/de/wiki/bazel
---

Canonical page: [https://mimirwiki.com/de/wiki/bazel](https://mimirwiki.com/de/wiki/bazel)
