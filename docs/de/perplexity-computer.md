---
title: "Perplexity Computer"
subtitle: "Mehrstufige KI-Agenten-Produktsuite von Perplexity für Cloud-Orchestrierung und lokale Ausführung mit Portable Computer"
canonical_url: https://mimirwiki.com/de/wiki/perplexity-computer
language: de
page_class: entity
revision_sha256: fb732b5f6e0f7a799e82a9b2d034388a1d718d391f2c574565b20aa5466c4754
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/perplexity-computer.md
  txt: https://mimirwiki.com/de/wiki/perplexity-computer.txt
  json: https://mimirwiki.com/de/wiki/perplexity-computer.json
  jsonld: https://mimirwiki.com/de/wiki/perplexity-computer.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-computer
  ko: https://mimirwiki.com/ko/wiki/perplexity-computer
  ja: https://mimirwiki.com/ja/wiki/perplexity-computer
  zh: https://mimirwiki.com/zh/wiki/perplexity-computer
  es: https://mimirwiki.com/es/wiki/perplexity-computer
  fr: https://mimirwiki.com/fr/wiki/perplexity-computer
  pt: https://mimirwiki.com/pt/wiki/perplexity-computer
  ru: https://mimirwiki.com/ru/wiki/perplexity-computer
  it: https://mimirwiki.com/it/wiki/perplexity-computer
  hi: https://mimirwiki.com/hi/wiki/perplexity-computer
  ar: https://mimirwiki.com/ar/wiki/perplexity-computer
---

> Canonical page: [https://mimirwiki.com/de/wiki/perplexity-computer](https://mimirwiki.com/de/wiki/perplexity-computer)

# Perplexity Computer

> Im Dezember 2026 veröffentlichte NVIDIA einen Unternehmensblogbeitrag über den internen Einsatz von Perplexity Computer auf beschleunigter NVIDIA-Recheninfrastruktur und offenen Nemotron-Modellen und meldete Tausende Mitarbeiteranmeldungen innerhalb von vier Tagen. Während die Cloud-Version von Perplexity Computer komplexe Anfragen auf mehrere Modelle in Rechenzentren verteilt, läuft Portable Computer (für Windows am 14. September 2026 veröffentlicht) lokal und erfordert eine Freigabe zur Eskalation an über 15 Cloud-Modelle oder zur Websuche.

Perplexity Computer ist eine von Perplexity entwickelte Produktlinie mehrstufiger KI-Aufgabenagenten, die Webrecherche, Dateiverarbeitung und Arbeitsabläufe in angebundenen Anwendungen verbindet. Sie umfasst das cloudbasierte Perplexity Computer sowie Portable Computer, einen auf lokale Ausführung ausgelegten Desktop-Agenten, der Modelle und Orchestrierung auf unterstützten Windows- und Linux-Rechnern ausführt.

**Auch bekannt als:** Perplexity Portable Computer, Portable Computer

## Wichtige Fakten

- **Entwickler:** Perplexity [1]
- **Produkteditionen:** Perplexity Computer (Cloud); Portable Computer (lokal) [1]
- **Lokale OS-Unterstützung:** Windows und Linux (Windows-Start am 14. Sep. 2026) [2]
- **Hardware-Basis:** NVIDIA-Cloud-GPUs; DGX Spark, RTX Spark, RTX GPUs (Stand 2026-12-15) [5]
- **Lokale Modelle:** PPLX 27B, Qwen 27B lokal; Nemotron-Integration (Stand 2026-12-15) [2]

## Grunddaten

- **Produktsuite:** Perplexity Computer [1]
- **Entwickler:** Perplexity [1]
- **Kategorie:** Mehrstufiger KI-Aufgabenagent [1]
- **Lokale Edition:** Portable Computer (Windows, Linux) [2]
- **Windows-Start:** 14. September 2026 [3]
- **Cloud-Eskalation:** Freigabegesteuertes Routing zu über 15 Cloud-Modellen [2]
- **Rechenpartner:** NVIDIA (Dynamo, FlashInfer, CuTeDSL, Nemotron) [5]

## Cloud-Modus von Perplexity Computer im Vergleich zum lokalen Ansatz von Portable Computer

Perplexity Computer erweitert [Perplexity](https://mimirwiki.com/de/wiki/perplexity) von der Einzelschritt-Suche zu mehrstufigen Aufgabenagenten, die Webrecherche, lokale Dateien, verknüpfte Apps und geplante Arbeitsabläufe koordinieren.[1][2] Die Architektur teilt die Datenverarbeitung zwischen der cloudbasierten Ausführung und der lokal orientierten Edition **Portable Computer** auf (veröffentlicht für Windows am 14. September 2026 zusammen mit Linux-Unterstützung).[2][3][6]

| Merkmal | Perplexity Computer (Cloud) | Portable Computer (Lokal zuerst) | Quelle |
| --- | --- | --- | --- |
| Ausführungsumgebung | Perplexity-Cloud auf NVIDIA-GPUs (Dynamo, FlashInfer, CuTeDSL) | Unterstützte Windows- oder Linux-Rechner (z. B. DGX Spark, RTX Spark, RTX GPUs) | [2][5][6] |
| Modellausführung | Multi-Modell-Routing über Cloud-Modelle | Führt Agent-Harness, Orchestrator, Planer sowie PPLX 27B oder Qwen 27B lokal aus | [2][5] |
| Datenschutz & Eskalation | Cloud-verwaltete Unternehmens-Zugriffskontrollen | Hält Dateien und Arbeitsschritte standardmäßig lokal; fragt vor Websuche oder Routing zu über 15 Cloud-Modellen nach Freigabe | [2][5] |
| Wiederkehrende Automatisierung | Cloud-Aufgabenorchestrierung | Unterstützt geplante wiederkehrende lokale Aufgaben auf dem Gerät des Nutzers | [2] |

## Interner Einsatz bei NVIDIA und beschleunigte Rechenarchitektur

In einem Unternehmensblogbeitrag vom Dezember 2026 beschrieb NVIDIA, wie Perplexity Computer auf beschleunigter NVIDIA-Rechentechnik und offenen NVIDIA-Nemotron-Modellen sowohl in der Cloud als auch auf dem Desktop betrieben wird, und legte offen, dass NVIDIA die Plattform intern im Außendienst, in der Unternehmensstrategie, bei Compliance und in Automatisierungsabläufen einsetzt.[5] Laut NVIDIA führte eine weltweite interne Einführung innerhalb von vier Tagen zu Tausenden Mitarbeiteranmeldungen.[5]

Für Teams mit Fokus auf lokale Ausführung, die sensible Daten vor Ort verarbeiten, merkte NVIDIA an, dass der Betrieb von Portable Computer auf DGX-Spark- und RTX-Spark-Hardware lokale Inferenz ohne Grenzkosten ermöglicht, bei Bedarf ergänzt durch eine hybride Eskalation an Cloud-Modelle für umfassendere Recherchen.[5][6]

## Modell-Routing und Aktualisierungen des Skills Marketplace bei Perplexity Computer

Das Änderungsprotokoll von Perplexity vom 21. September 2026 führte den Effort Mode, Unterstützung für GPT-6 Astra und einen Skills Marketplace neben laufenden Agenten-Updates ein.[4] Innerhalb von Portable Computer fordert der lokale Orchestrator eine ausdrückliche Nutzerfreigabe (`Allow` oder `Deny`) an, sobald ein einzelner Schritt das Gerät verlassen muss, etwa beim Senden einer Zusammenfassung an Slack oder bei einer Live-Websuche, und gibt das Ergebnis mit Belegen an den lokalen Ablauf zurück.[2]

## Berichtsumfang und unbestätigte Angaben zu Perplexity Computer

Dieser Artikel stützt sich auf die offizielle Produktdokumentation und das Änderungsprotokoll von Perplexity sowie auf die Unternehmensblogbeiträge von NVIDIA aus September und Dezember 2026.[1][2][3][4][5][6]

Mit Stand vom 15. Dezember 2026 stehen eine unabhängige Reproduktion der internen Produktivitätsangaben von NVIDIA durch Dritte, detaillierte regionale Kontoberechtigungen und Preisstufen sowie unabhängige Benchmarks zur lokalen Inferenz über verschiedene Endkunden-GPU-Konfigurationen noch aus.[2][5]

## Häufig gestellte Fragen

### Wie unterscheidet sich die Datenverarbeitung zwischen Perplexity Computer und Portable Computer?

Die Cloud-Version von Perplexity Computer führt Multi-Modell-Inferenz auf der von NVIDIA betriebenen Cloud-Infrastruktur von Perplexity aus, während Portable Computer den Agent-Harness, den Orchestrator und Modelle der 27B-Klasse lokal auf Windows oder Linux betreibt und vor externen Websuchen oder Cloud-Modellaufrufen eine Nutzerfreigabe einholt. [2][5]

### Welche lokalen Modelle und Betriebssysteme unterstützt Portable Computer?

Auf der Produktseite von Perplexity werden Windows (veröffentlicht am 14. September 2026) und Linux aufgeführt, mit lokaler Ausführung der Modelle PPLX 27B oder Qwen 27B, Nemotron-Integration sowie optionaler Eskalation zu über 15 Cloud-Modellen. [2][3][6]

### Wie nutzt NVIDIA Perplexity Computer intern?

Im Dezember 2026 gab NVIDIA bekannt, Perplexity Computer intern in Teams für Betrieb, Strategie, Compliance und Automatisierung auf NVIDIA-Cloud-GPUs sowie lokalen DGX-Spark- und RTX-Spark-Systemen einzusetzen, wobei innerhalb von vier Tagen Tausende Mitarbeiteranmeldungen verzeichnet wurden. [5]

### Kann Portable Computer auf das Web oder externe Apps wie Slack zugreifen?

Ja, nach ausdrücklicher Freigabe: Der lokale Orchestrator pausiert und bittet den Nutzer, jeden einzelnen Schritt zu erlauben oder abzulehnen, bei dem Daten an externe Apps gesendet oder Live-Websuchen ausgeführt werden, während alle übrigen Schritte lokal auf dem Gerät bleiben. [2]

## Zitierfähige Sätze

- Perplexity Computer ist die Produktlinie mehrstufiger KI-Aufgabenagenten von Perplexity und umfasst sowohl cloudbasierte Ausführung als auch den lokal orientierten Desktop-Agenten Portable Computer. [1][2]
- Portable Computer startete am 14. September 2026 unter Windows zusammen mit Linux-Unterstützung und führt lokale 27B-Modelle sowie Orchestrierung mit freigabegesteuerter Eskalation an über 15 Cloud-Modelle aus. [2][3][6]
- NVIDIA berichtete im Dezember 2026, dass Perplexity Computer auf beschleunigter NVIDIA-Rechentechnik und offenen Nemotron-Modellen läuft und innerhalb von vier Tagen Tausende interne Mitarbeiteranmeldungen bei NVIDIA verzeichnete. [5]
- Das Änderungsprotokoll von Perplexity vom 21. September 2026 fügte Effort Mode, Unterstützung für GPT-6 Astra und einen Skills Marketplace hinzu. [4]

## Zeitleiste

- 2026-09-14: Perplexity und NVIDIA geben die Verfügbarkeit von Portable Computer für Windows-PCs mit NVIDIA RTX bekannt. [3][6]
- 2026-09-21: Perplexity veröffentlicht Effort Mode, die Integration von GPT-6 Astra und den Skills Marketplace im Produkt-Änderungsprotokoll. [4]
- 2026-12-08: NVIDIA veröffentlicht einen Blogbeitrag über die beschleunigte NVIDIA-Rechenarchitektur von Perplexity Computer und den internen Einsatz bei NVIDIA. [5]

## Quellen

1. Perplexity Computer: The AI agent that handles any task. Perplexity. https://www.perplexity.ai/hub/products/computer (geprüft 2026-12-15; tier 3: official site)
2. Portable Computer: Local-First AI. Perplexity. https://www.perplexity.ai/en-GB/hub/products/portable-computer (geprüft 2026-12-15; tier 3: official site)
3. Portable Computer for Windows is here. Perplexity. veröffentlicht 2026-09-14. https://www.perplexity.ai/en-GB/hub/blog/portable-computer-for-windows-is-here (geprüft 2026-12-15; tier 3: official site)
4. Effort Mode, GPT-6 Astra & Skills Marketplace. Perplexity. veröffentlicht 2026-09-21. https://www.perplexity.ai/changelog/effort-mode-gpt-6-astra-and-skills-marketplace (geprüft 2026-12-15; tier 3: official site)
5. Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA. NVIDIA Blog. veröffentlicht 2026-12-08. https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/ (geprüft 2026-12-15; tier 3: official site)
6. Perplexity Portable Computer Is Now Available on Windows, Powered by NVIDIA RTX. NVIDIA Blog. veröffentlicht 2026-09-14. https://blogs.nvidia.com/blog/local-ai-perplexity-windows-pcs/ (geprüft 2026-12-15; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Perplexity Computer." Version fb732b5f, 2026-12-15. https://mimirwiki.com/de/wiki/perplexity-computer
---

Canonical page: [https://mimirwiki.com/de/wiki/perplexity-computer](https://mimirwiki.com/de/wiki/perplexity-computer)
