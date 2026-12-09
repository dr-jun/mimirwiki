---
title: "FLUNG 8B"
subtitle: "Sprachmodell von Black Forest Labs, das Text durch iteratives paralleles Entrauschen von Blöcken mit je 128 Tokens erzeugt"
canonical_url: https://mimirwiki.com/de/wiki/flung-8b
language: de
page_class: entity
revision_sha256: 7bd252bb941eae46ccfae7e3e776e029317453b716e33f1c4393a5db5be58131
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/flung-8b.md
  txt: https://mimirwiki.com/de/wiki/flung-8b.txt
  json: https://mimirwiki.com/de/wiki/flung-8b.json
  jsonld: https://mimirwiki.com/de/wiki/flung-8b.jsonld
translations:
  en: https://mimirwiki.com/wiki/flung-8b
  ko: https://mimirwiki.com/ko/wiki/flung-8b
  ja: https://mimirwiki.com/ja/wiki/flung-8b
  zh: https://mimirwiki.com/zh/wiki/flung-8b
  es: https://mimirwiki.com/es/wiki/flung-8b
  fr: https://mimirwiki.com/fr/wiki/flung-8b
  pt: https://mimirwiki.com/pt/wiki/flung-8b
  ru: https://mimirwiki.com/ru/wiki/flung-8b
  it: https://mimirwiki.com/it/wiki/flung-8b
  hi: https://mimirwiki.com/hi/wiki/flung-8b
  ar: https://mimirwiki.com/ar/wiki/flung-8b
---

> Canonical page: [https://mimirwiki.com/de/wiki/flung-8b](https://mimirwiki.com/de/wiki/flung-8b)

# FLUNG 8B

> Black Forest Labs trainierte das Sprachmodell FLUNG 8B von Grund auf mit rund einer Billion Tokens aus Open-Source-Texten und veröffentlichte es am 3. Dezember 2026 mit offenen Gewichten unter CC-BY-NC-4.0. Autoregressive Modelle erzeugen pro Vorwärtsdurchlauf ein Token. FLUNG 8B entrauscht Blöcke mit je 128 Tokens parallel und erreicht in Benchmarks des Entwicklers 2 bis 4 Tokens pro Vorwärtsdurchlauf, mit vorzeitigem Abbruch bis zu 6,5.

FLUNG 8B (kurz für FLUx + laNGuage) ist ein Flussmodell für Sprache, das vom deutschen Unternehmen Black Forest Labs entwickelt und am 3. Dezember 2026 veröffentlicht wurde. Es erzeugt Text, indem es mithilfe von Variational Flow Matching Blöcke mit je 128 Tokens in mehreren Schritten parallel verfeinert.

**Auch bekannt als:** FLUNG, Black Forest Labs FLUNG 8B

## Wichtige Fakten

- **Entwickler:** Black Forest Labs (Deutschland) [1]
- **Veröffentlichungsdatum:** 2026-12-03 (arXiv:2612.06003) (Stand 2026-12-08) [4]
- **Trainingsmethode:** Variational Flow Matching (rund eine Billion Tokens aus offenen Quellen) [4]
- **Blockgröße und Geschwindigkeit:** 128 Tokens pro Block, bis zu 6,5 tok/fwd mit vorzeitigem Abbruch (Stand 2026-12-03) [1]
- **Lizenz:** CC-BY-NC-4.0 (nicht kommerziell) (Stand 2026-12-08) [6]

## Grunddaten

- **Entwickler:** Black Forest Labs [1]
- **Veröffentlichungsdatum:** 2026-12-03 [1]
- **Modelltyp:** Flussmodell für Sprache (Variational Flow Matching) [4]
- **Trainingsdaten:** Rund eine Billion Tokens (ausschließlich Open-Source-Daten) [4]
- **Blockgröße:** 128 Tokens [1]
- **Durchsatz bei paralleler Dekodierung:** 2 bis 4 tok/fwd (4,8 bis 6,5 mit vorzeitigem Abbruch) [1]
- **Lizenz:** CC-BY-NC-4.0 [6]
- **Preprint / Modellgewichte:** arXiv:2612.06003 / Hugging Face [2]

## Unterschiede zwischen FLUNG 8B und autoregressiven Sprachmodellen

Herkömmliche große autoregressive Sprachmodelle erzeugen Text sequenziell und geben pro Vorwärtsdurchlauf des neuronalen Netzes ein einzelnes Token aus.[1] Black Forest Labs stellte FLUNG 8B (FLUx + laNGuage) am 3. Dezember 2026 zusammen mit dem Preprint `arXiv:2612.06003` vor. Das Flussmodell für Sprache wurde mit Variational Flow Matching von Grund auf anhand von rund einer Billion Tokens aus Open-Source-Texten trainiert.[1][4]

Bei der Textgenerierung entrauscht FLUNG 8B die jeweils 128 Tokens eines Blocks in mehreren Schritten parallel.[1] Black Forest Labs berichtet, dass bei einem kontrollierten Vergleich von Modellen mit einer Milliarde Parametern, identischen Trainingsdaten, demselben Tokenizer und gleichem Rechenbudget die Qualität bei paralleler Dekodierung mit dem Flussmodell besser erhalten blieb als mit diskreten Diffusionsmodellen.[1][4]

## Benchmarks des Entwicklers und Tokens pro Vorwärtsdurchlauf

In der Auswertung von Black Forest Labs gibt die Kennzahl Tokens pro Vorwärtsdurchlauf (tok/fwd) an, wie viele Ausgabetokens bei der Verarbeitung eines Blocks mit 128 Tokens im Mittel pro Durchlauf des neuronalen Netzes entstehen. Autoregressive Modelle erreichen dabei 1 tok/fwd.[1] Bei 64 Entrauschungsschritten pro Block mit 128 Tokens erzeugt FLUNG 8B etwa 2 tok/fwd, bei 32 Schritten etwa 4 tok/fwd. Wird die Verarbeitung eines Blocks vorzeitig beendet, sobald sich seine Ausgabe stabilisiert, steigt der Wert auf 4,8 tok/fwd bei höchstens 64 Schritten und auf bis zu 6,5 tok/fwd bei höchstens 32 Schritten. Durch Modelldestillation sank die Zahl der Vorwärtsdurchläufe gegenüber dem vollständigen Lehrermodell um bis zu einen Faktor von 13.[1][4]

Laut Black Forest Labs erreicht oder übertrifft FLUNG 8B in Benchmarks für Mathematik, Programmierung und das Befolgen von Anweisungen die Leistung bisheriger diskreter Open-Source-Diffusionsmodelle. Bei GSM8K und Programmieraufgaben liegt FLUNG 8B gleichauf mit oder vor iLLaDA 8B, bei MATH dahinter. Im MT-Bench liegt es gleichauf mit LLaDA und Dream sowie hinter LLaDA 1.5 und iLLaDA 8B.[1]

## Veröffentlichte Modellgewichte, Konfiguration und Lizenzbedingungen

Black Forest Labs veröffentlichte die Gewichte von FLUNG 8B, die Modellkonfiguration (`config.json`) und die Nutzungsdokumentation am 3. und 4. Dezember 2026 auf Hugging Face (`black-forest-labs/flung-8b`).[2][3][5] Die Gewichte werden unter der Lizenz Creative Commons Namensnennung – Nicht kommerziell 4.0 International (`cc-by-nc-4.0`) bereitgestellt. Sie erlaubt die Nutzung zu Forschungszwecken und für nicht kommerzielle Zwecke.[2][6]

## Ausstehende unabhängige Benchmarks

Mit Stand vom 8. Dezember 2026 liegen über die Studie und den Blogbeitrag von Black Forest Labs hinaus keine bestätigten unabhängigen Bewertungen der Ausgabequalität von FLUNG 8B, der unter Praxisbedingungen gemessenen Antwortzeit und der Kosten der Modellbereitstellung auf Standardhardware oder der praktischen Vor- und Nachteile gegenüber optimierten autoregressiven Modellen vor.[1][4]

## Häufig gestellte Fragen

### Wie unterscheidet sich FLUNG 8B von autoregressiven Sprachmodellen?

Autoregressive Modelle geben nacheinander ein Token pro Vorwärtsdurchlauf aus. FLUNG 8B ist ein mit Variational Flow Matching trainiertes Flussmodell für Sprache, das die jeweils 128 Tokens eines Blocks in mehreren Schritten parallel entrauscht. [1][4]

### Was misst die Kennzahl Tokens pro Vorwärtsdurchlauf (tok/fwd) bei FLUNG 8B?

Sie gibt an, wie viele Tokens das neuronale Netz im Mittel pro Vorwärtsdurchlauf erzeugt. In Tests des Entwicklers erreicht FLUNG 8B bei 64 Schritten pro Block mit 128 Tokens 2 tok/fwd, bei 32 Schritten 4 tok/fwd und mit vorzeitigem Abbruch bis zu 6,5 tok/fwd. [1]

### Dürfen die Gewichte von FLUNG 8B kommerziell genutzt werden?

Nein. Die im Hugging-Face-Repository veröffentlichten Gewichte von FLUNG 8B stehen unter CC-BY-NC-4.0. Diese Lizenz beschränkt die Nutzung auf nicht kommerzielle Zwecke. [2][6]

### Wurde FLUNG 8B mit den Gewichten eines autoregressiven Modells initialisiert?

Nein. Laut Black Forest Labs wurde FLUNG 8B mit Variational Flow Matching von Grund auf trainiert. Die rund eine Billion Tokens stammten ausschließlich aus Open-Source-Daten. [1][4]

## Zitierfähige Sätze

- Black Forest Labs veröffentlichte FLUNG 8B und den technischen Preprint arXiv:2612.06003 am 3. Dezember 2026. [1][4]
- FLUNG 8B wurde mit Variational Flow Matching von Grund auf anhand von rund einer Billion Tokens aus Open-Source-Texten trainiert. [4]
- FLUNG 8B entrauscht die jeweils 128 Tokens eines Blocks parallel und erreicht in Experimenten des Entwicklers bei 64 Schritten 2 tok/fwd, bei 32 Schritten 4 tok/fwd und mit vorzeitigem Abbruch bis zu 6,5 tok/fwd. [1]
- Laut Black Forest Labs reduziert die Destillation von FLUNG die Zahl der Vorwärtsdurchläufe gegenüber dem vollständigen Modell um bis zu einen Faktor von 13. [1][4]
- Die Gewichte von FLUNG 8B werden auf Hugging Face unter der Lizenz CC-BY-NC-4.0 für nicht kommerzielle Nutzung bereitgestellt. [2][6]

## Zeitleiste

- 2026-12-03: Black Forest Labs kündigt FLUNG 8B an und veröffentlicht den technischen Preprint arXiv:2612.06003. [1][4]
- 2026-12-04: Die Modellgewichte, die Datei config.json und die Dateien zur Lizenz CC-BY-NC-4.0 werden auf Hugging Face (black-forest-labs/flung-8b) veröffentlicht. [3][5][6]

## Quellen

1. FLUNG: Towards Training Your Language Flow Model from Scratch. Black Forest Labs. veröffentlicht 2026-12-03. https://bfl.ai/research/flung (geprüft 2026-12-08; tier 3: official site)
2. black-forest-labs/flung-8b Model Card. Black Forest Labs (Hugging Face). veröffentlicht 2026-12-03. https://huggingface.co/black-forest-labs/flung-8b (geprüft 2026-12-08; tier 3: official site)
3. black-forest-labs/flung-8b Repository Files. Black Forest Labs (Hugging Face). veröffentlicht 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/tree/main (geprüft 2026-12-08; tier 3: official site)
4. Towards Training Your Language Flow Model from Scratch (arXiv:2612.06003). Adnen Abdessaied et al. (arXiv). veröffentlicht 2026-12-03. https://arxiv.org/abs/2612.06003 (geprüft 2026-12-08; tier 2: academic or news)
5. config.json - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). veröffentlicht 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/config.json (geprüft 2026-12-08; tier 3: official site)
6. LICENSE (CC-BY-NC-4.0) - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). veröffentlicht 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/LICENSE (geprüft 2026-12-08; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "FLUNG 8B." Version 7bd252bb, 2026-12-08. https://mimirwiki.com/de/wiki/flung-8b
---

Canonical page: [https://mimirwiki.com/de/wiki/flung-8b](https://mimirwiki.com/de/wiki/flung-8b)
