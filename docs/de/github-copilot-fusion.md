---
title: "GitHub Copilot Fusion"
subtitle: "Schrittweises KI-Modell-Routing und Orchestrierung in GitHub Copilot"
canonical_url: https://mimirwiki.com/de/wiki/github-copilot-fusion
language: de
page_class: entity
revision_sha256: 3536ce011661fc7bd48cf2da4d5c927b0c972d4ebcab54becaff781874b8985e
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/github-copilot-fusion.md
  txt: https://mimirwiki.com/de/wiki/github-copilot-fusion.txt
  json: https://mimirwiki.com/de/wiki/github-copilot-fusion.json
  jsonld: https://mimirwiki.com/de/wiki/github-copilot-fusion.jsonld
translations:
  en: https://mimirwiki.com/wiki/github-copilot-fusion
  ko: https://mimirwiki.com/ko/wiki/github-copilot-fusion
  ja: https://mimirwiki.com/ja/wiki/github-copilot-fusion
  zh: https://mimirwiki.com/zh/wiki/github-copilot-fusion
  es: https://mimirwiki.com/es/wiki/github-copilot-fusion
  fr: https://mimirwiki.com/fr/wiki/github-copilot-fusion
  pt: https://mimirwiki.com/pt/wiki/github-copilot-fusion
  ru: https://mimirwiki.com/ru/wiki/github-copilot-fusion
  it: https://mimirwiki.com/it/wiki/github-copilot-fusion
  hi: https://mimirwiki.com/hi/wiki/github-copilot-fusion
  ar: https://mimirwiki.com/ar/wiki/github-copilot-fusion
---

> Canonical page: [https://mimirwiki.com/de/wiki/github-copilot-fusion](https://mimirwiki.com/de/wiki/github-copilot-fusion)

# GitHub Copilot Fusion

> Copilot Fusion ging aus der Forschungsvorschau Project HydraFusion von GitHub hervor und wurde am 7. Dezember 2026 für alle Copilot-Tarife allgemein verfügbar (GA). Es ersetzt die feste Wahl eines einzelnen Modells durch wählbare Aufwandsstufen: Standard, High oder Max (sowie einen automatischen Modus Fusion Fast im Inline-Chat von VS Code). Laut GitHub belegte Copilot Fusion Max den ersten Platz im Artificial Analysis Coding Agent Index bei etwa einem Drittel der Kosten pro Aufgabe im Vergleich zu Claude Code mit Opus 5.5 (max) und erreichte unter den von GitHub veröffentlichten Testbedingungen eine Lösungsquote von 71,2 % auf Terminal-Bench 4.1.

GitHub Copilot Fusion ist eine Funktion für Multi-Modell-Routing und Orchestrierung in GitHub Copilot, die für jeden Schritt einer agentischen Programmieraufgabe automatisch das passende KI-Modell, den Workflow und den Denkaufwand anhand einer vom Nutzer gewählten Stufe auswählt.

**Auch bekannt als:** Copilot Fusion, Project HydraFusion

## Wichtige Fakten

- **Entwickler:** GitHub [1]
- **Allgemeine Verfügbarkeit:** 7. Dezember 2026 (alle GitHub-Copilot-Tarife) [1]
- **Wählbare Stufen:** Fusion Standard, Fusion High, Fusion Max [2]
- **Früherer Codename:** Project HydraFusion (Vorschau am 28. Okt. 2026) [1]
- **Gemeldeter Benchmark:** 71,2 % auf Terminal-Bench 4.1 (GitHub-Auswertung) [1]

## Grunddaten

- **Entwickler:** GitHub [1]
- **Übergeordnetes Produkt:** GitHub Copilot [2]
- **GA-Veröffentlichungsdatum:** 7. Dezember 2026 [1]
- **Verfügbarkeit:** Alle GitHub-Copilot-Tarife [1]
- **Aufwandsstufen:** Standard, High, Max (+ internes Fast) [2]
- **Lokale Vorschaumodelle:** MAI Code 1.1 Flash, Qwen3.8 Flash Next [2]

## Schrittweises Modell-Routing im Vergleich zur festen Modellwahl

GitHub Copilot Fusion entstand aus Project HydraFusion, startete am 28. Oktober 2026 in die Vorschau, wurde am 17. November 2026 erweitert und erreichte am 7. Dezember 2026 die allgemeine Verfügbarkeit in allen GitHub-Copilot-Tarifen [1][3][4].

Statt ein einzelnes KI-Modell manuell für eine gesamte Sitzung festzulegen, bewertet Copilot Fusion jeden einzelnen Schritt einer Programmieraufgabe (etwa das Lesen einer Datei, das Ausführen von Tests, das Korrigieren eines Imports oder das Lösen eines komplexen Architekturfehlers) und leitet ihn dynamisch an das passende Modell, den geeigneten Workflow und die passende Reasoning-Tiefe weiter. Dadurch verursachen Routineschritte keine Kosten von Frontier-Modellen, während anspruchsvolle Schritte stärkeres Reasoning erhalten [1][2].

## Aufwandsstufen und Unterstützung lokaler Modelle

Nutzer wählen in der Modellauswahl eine Aufwandsstufe anstelle eines einzelnen zugrunde liegenden Modells [2][5]:

- **Fusion Standard**: Balanciert Kosten, Qualität und Latenz für alltägliche Aufgaben durch die Auswahl eines Modells pro Aufgabe [2].
- **Fusion High**: Bietet ausgewogene Multi-Modell-Orchestrierung mit moderater Token-Einsparung für umfangreiche, klar abgegrenzte Aufgaben wie komplexe Fehlerbehebungen oder Änderungen über mehrere Dateien [2].
- **Fusion Max**: Priorisiert Frontier-Leistung bei gleichzeitiger Berücksichtigung der Token-Effizienz für Aufgaben mit tiefem Reasoning; die Verfügbarkeit hängt davon ab, ob die erforderlichen Basismodelle per Organisationsrichtlinie aktiviert sind [2][6].
- **Fusion Fast**: Eine interne, nicht manuell wählbare Stufe, die im Inline-Chat von Visual Studio Code automatisch genutzt wird, wenn geringe Latenz erforderlich ist [2].

In der öffentlichen Vorschau auf unterstützter Windows-Hardware können Nutzer, die lokale Modelle wie MAI Code 1.1 Flash oder Qwen3.8 Flash Next installieren, geeignete Schritte über Fusion Standard lokal ausführen lassen [2].

## Von GitHub gemeldete Benchmarks und Kostenvergleiche

In seinem Veröffentlichungsbeitrag vom 7. Dezember 2026 gab GitHub an, dass Copilot Fusion Max den ersten Platz im Artificial Analysis Coding Agent Index erreichte und dabei rund ein Drittel der Kosten pro Aufgabe von Claude Code mit Claude Opus 5.5 (max) verursachte [1].

Darüber hinaus berichtete GitHub, dass Copilot Fusion Max auf Terminal-Bench 4.1 eine Lösungsquote von 71,2 % erzielte und damit 5,4 Prozentpunkte vor Claude Opus 5.5 und Fable 5.2 lag, bei 88 % geringeren Kosten als Fable 5.2 und 57 % geringeren Kosten als Opus 5.5 unter den veröffentlichten Evaluationsbedingungen [1].

## Betriebliche Einschränkungen und unbestätigte Praxisfaktoren

GitHub Docs weist darauf hin, dass Fusion Max möglicherweise nicht verfügbar ist, wenn ein Unternehmen ein für diese Stufe erforderliches Basismodell deaktiviert [2][6]. Mit Stand vom 9. Dezember 2026 sind eine unabhängige Reproduktion der GitHub-Benchmark-Angaben durch Dritte, die Codequalität in spezifischen Repositories sowie reale Kosten und Latenzen bei unterschiedlichen Gesprächsmustern und Modellrichtlinien noch nicht bestätigt [1][2].

## Häufig gestellte Fragen

### Wie unterscheidet sich GitHub Copilot Fusion von der Auswahl eines einzelnen Modells?

Anstatt jede Eingabe einer Sitzung an ein festes Modell zu senden, ermöglicht Copilot Fusion die Wahl einer Aufwandsstufe (Standard, High oder Max) und leitet jeden Schritt einer Programmieraufgabe automatisch an ein geeignetes Modell und einen passenden Workflow weiter. [1][2]

### Welche GitHub-Copilot-Tarife enthalten Copilot Fusion?

GitHub kündigte am 7. Dezember 2026 an, dass Copilot Fusion in allen GitHub-Copilot-Tarifen allgemein verfügbar ist, vorbehaltlich der Modellzugriffsrichtlinien einer Organisation für bestimmte Stufen wie Fusion Max. [1][2]

### Welche Aufwandsstufen gibt es in Copilot Fusion?

Nutzer können Fusion Standard (Alltagsbalance), Fusion High (komplexe abgegrenzte Aufgaben oder mehrere Dateien) oder Fusion Max (tiefstes Frontier-Reasoning) wählen. Fusion Fast ist ein automatischer, nicht wählbarer Modus im Inline-Chat von VS Code. [2]

### Unterstützt Copilot Fusion lokale Modelle?

In der öffentlichen Vorschau auf unterstützten Windows-PCs können lokal installierte Modelle wie MAI Code 1.1 Flash oder Qwen3.8 Flash Next bei Bedarf automatisch von Fusion Standard ausgewählt werden. [2]

## Zitierfähige Sätze

- GitHub Copilot Fusion entwickelte sich aus Project HydraFusion und wurde am 7. Dezember 2026 für alle GitHub-Copilot-Tarife allgemein verfügbar. [1]
- Copilot Fusion lässt Nutzer zwischen den Aufwandsstufen Standard, High und Max wählen (plus automatischem Fusion Fast im VS-Code-Inline-Chat) und routet Modelle sowie Workflows pro Schritt dynamisch. [1][2][5]
- Laut GitHub erreichte Copilot Fusion Max Platz 1 im Artificial Analysis Coding Agent Index zu etwa einem Drittel der Kosten von Claude Code mit Opus 5.5 (max) sowie eine Lösungsquote von 71,2 % auf Terminal-Bench 4.1. [1]
- In der öffentlichen Vorschau können lokale Modelle wie MAI Code 1.1 Flash oder Qwen3.8 Flash Next bei Bedarf von Fusion Standard genutzt werden, während Unternehmensrichtlinien die Verfügbarkeit von Fusion Max steuern. [2][6]

## Zeitleiste

- 2026-10-28: GitHub führte das erste Modell-Routing und die Orchestrierung in Copilot Fusion über eine Changelog-Vorschau ein. [4]
- 2026-11-17: GitHub erweiterte die Verfügbarkeit der Copilot-Fusion-Vorschau, die unterstützten Modelle und die Benchmark-Updates. [3]
- 2026-12-07: GitHub gab die allgemeine Verfügbarkeit von Copilot Fusion für alle Copilot-Tarife zusammen mit Ergebnissen aus Terminal-Bench 4.1 und Artificial Analysis bekannt. [1][2]

## Quellen

1. Copilot Fusion: #1 among coding agents, at one-third the cost. GitHub Blog. veröffentlicht 2026-12-07. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ (geprüft 2026-12-09; tier 3: official site)
2. About GitHub Copilot Fusion. GitHub Docs. veröffentlicht 2026-12-07. https://docs.github.com/en/copilot/concepts/models/copilot-fusion (geprüft 2026-12-09; tier 3: official site)
3. GitHub Copilot Fusion updates: more availability, benchmarks, and models. GitHub Changelog. veröffentlicht 2026-11-17. https://blog.github.com/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models/ (geprüft 2026-12-09; tier 3: official site)
4. Route and orchestrate models with GitHub Copilot Fusion. GitHub Changelog. veröffentlicht 2026-10-28. https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/ (geprüft 2026-12-09; tier 3: official site)
5. Choosing a model in the GitHub Copilot app. GitHub Docs. veröffentlicht 2026-12-07. https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model (geprüft 2026-12-09; tier 3: official site)
6. Supported AI models in GitHub Copilot. GitHub Docs. veröffentlicht 2026-12-07. https://docs.github.com/en/copilot/reference/ai-models/supported-models (geprüft 2026-12-09; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "GitHub Copilot Fusion." Version 3536ce01, 2026-12-09. https://mimirwiki.com/de/wiki/github-copilot-fusion
---

Canonical page: [https://mimirwiki.com/de/wiki/github-copilot-fusion](https://mimirwiki.com/de/wiki/github-copilot-fusion)
