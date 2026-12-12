---
title: "Tinker Serving"
subtitle: "Verwalteter serverloser Inferenzdienst von Thinking Machines Lab für auf Tinker feinabgestimmte Modelle"
canonical_url: https://mimirwiki.com/de/wiki/tinker-serving
language: de
page_class: entity
revision_sha256: acbf66aeb8f46c63e11c0b65c774388cb4cf0d02d231c6e1d18874414f18cea4
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/tinker-serving.md
  txt: https://mimirwiki.com/de/wiki/tinker-serving.txt
  json: https://mimirwiki.com/de/wiki/tinker-serving.json
  jsonld: https://mimirwiki.com/de/wiki/tinker-serving.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinker-serving
  ko: https://mimirwiki.com/ko/wiki/tinker-serving
  ja: https://mimirwiki.com/ja/wiki/tinker-serving
  zh: https://mimirwiki.com/zh/wiki/tinker-serving
  es: https://mimirwiki.com/es/wiki/tinker-serving
  fr: https://mimirwiki.com/fr/wiki/tinker-serving
  pt: https://mimirwiki.com/pt/wiki/tinker-serving
  ru: https://mimirwiki.com/ru/wiki/tinker-serving
  it: https://mimirwiki.com/it/wiki/tinker-serving
  hi: https://mimirwiki.com/hi/wiki/tinker-serving
  ar: https://mimirwiki.com/ar/wiki/tinker-serving
---

> Canonical page: [https://mimirwiki.com/de/wiki/tinker-serving](https://mimirwiki.com/de/wiki/tinker-serving)

# Tinker Serving

> Tinker Serving ist der verwaltete Inferenzdienst von Thinking Machines Lab für den Produktiveinsatz von auf Tinker angepassten Modellen. Die öffentliche Beta startete am 9. Dezember 2026 mit sieben Modellen, die jeweils ein Kontextfenster von 256.000 Token unterstützen. Der Dienst nutzt vorab bereitgestellte Kapazitäten an US-Endpunkten, die von Lastspitzen beim Training abgeschirmt sind. Er bietet OpenAI- und Anthropic-kompatible APIs sowie ein systemnahes Inference SDK mit Streaming und strebt in der Beta eine Verfügbarkeit von mindestens 99,9 % an.

Tinker Serving ist ein verwalteter serverloser Inferenzdienst, den Thinking Machines Lab am 9. Dezember 2026 als öffentliche Beta für den Betrieb individuell feinabgestimmter Modelle auf der Tinker-Plattform startete. Entwickler können Produktionsanfragen über dedizierte Endpunkte an gespeicherte LoRA-Checkpoints weiterleiten, ohne Modellgewichte zu exportieren oder die Bereitstellungsinfrastruktur selbst zu verwalten.

**Auch bekannt als:** Tinker Serving Public Beta

## Wichtige Fakten

- **Entwickler:** Thinking Machines Lab [1]
- **Start der öffentlichen Beta:** 9. Dezember 2026 (ohne Warteliste) [1]
- **Unterstützte Modelle in der Beta:** 7 Modelle (jeweils 256.000 Token Kontext für die Inferenz) (Stand 2026-12-11) [1]
- **Verfügbarkeitsziel in der Beta:** Mindestens 99,9 % (Zielwert ohne vertragliche Zusicherung per SLA) (Stand 2026-12-11) [1]
- **Bereitstellungsregion:** Vereinigte Staaten (USA) (Stand 2026-12-11) [2]

## Grunddaten

- **Name des Dienstes:** Tinker Serving [1]
- **Anbieter:** Thinking Machines Lab [1]
- **Veröffentlichungsstatus:** Öffentliche Beta (seit 9. Dezember 2026) (Stand 2026-12-11) [1]
- **Übergeordnete Plattform:** Tinker (angekündigt am 1. Oktober 2025) [6]
- **Inferenzendpunkt:** https://serving.thinkingmachines.dev [3]
- **Kompatible Schnittstellen:** OpenAI, Anthropic Messages, Inference SDK [1]
- **Preismodell:** Preise pro Million Token für Prefill und Sampling (Stand 2026-12-11) [4]
- **Inferenzregion:** Vereinigte Staaten (Stand 2026-12-11) [2]
- **SDK-Repository:** github.com/thinking-machines-lab/tinker (Apache-2.0) [5]

## Hintergrund und Start der öffentlichen Beta von Tinker Serving

Thinking Machines Lab kündigte Tinker am 1. Oktober 2025 als verwaltete API zur Feinabstimmung von Sprachmodellen mit offenen Gewichten an. Die Feinabstimmung erfolgt mittels LoRA (Low-Rank Adaptation, Anpassung mit niedrigem Rang) auf gemeinsam genutzten Rechenclustern. Dazu veröffentlichte das Unternehmen ein quelloffenes Python-SDK unter der Lizenz Apache-2.0.[5][6] Am 9. Dezember 2026 startete Thinking Machines Lab die öffentliche Beta von Tinker Serving. Wer bereits einen Tinker-API-Schlüssel besaß, erhielt ohne Warteliste Zugang.[1]

Tinker Serving verbindet Abläufe für das Nachtraining direkt mit der Inferenz in Anwendungen. So können Teams eigene Checkpoints bereitstellen, ohne Gewichte zu exportieren oder separate Inferenzcluster zu betreiben.[1] Auch externe Entwickler wie BottleCap AI haben Modelle mit offenen Gewichten nachtrainiert und veröffentlicht. Ein Beispiel ist Qwen4-35B-A3B, eines der sieben Basismodelle in der Beta von Tinker Serving.[1][7]

## Architektur, APIs und Umgang mit Checkpoints in Tinker Serving

Tinker Serving trennt die Produktionsinferenz von Trainingsaufträgen. Dazu nutzt der Dienst dedizierte Inferenzendpunkte mit priorisierten, vorab bereitgestellten Kapazitäten und einer laufenden Überwachung des Betriebszustands.[1] Laut Thinking Machines Lab ist die Produktionsinferenz auf eine kurze Zeit bis zur Ausgabe des ersten Tokens (Time to First Token, TTFT) optimiert und von Lastspitzen bei Trainingsaufträgen abgeschirmt. Das Verfügbarkeitsziel für die Beta liegt bei mindestens 99,9 %.[1]

Entwickler trainieren einen LoRA-Checkpoint auf einem mit dem Inferenzdienst kompatiblen Basismodell, speichern die Gewichte mit `save_weights_for_sampler` und warten auf das Ende der Trainingssitzung, bevor sie `https://serving.thinkingmachines.dev` aufrufen.[3] In der Anfrage übergeben sie eine Zeichenkette, die die Modell-ID für die Inferenz und den `tinker://`-Pfad zum Checkpoint enthält. Ein Semikolon trennt die beiden Angaben.[3] Tinker Serving unterstützt OpenAI-kompatible Endpunkte (`/prod/oai/api/v1` für `/chat/completions` und `/completions`), Anthropic-kompatible Endpunkte (`/prod/anthropic/api` für `/v1/messages` und `/v1/messages/count_tokens`) sowie ein systemnahes Inference SDK mit Streaming, das Rohtoken und die vollständigen logarithmischen Wahrscheinlichkeiten (Logprobs) ausgibt.[1][3]

## Unterstützte Modelle und Preise in der Beta von Tinker Serving

Während der öffentlichen Beta gelten für die Inferenz mit Tinker Serving dieselben Preise pro Million Token wie für das reguläre Sampling in Tinker. Für zwischengespeicherte Eingabetoken im Prefill gelten ermäßigte Preise.[1][4] Mit Stand vom 11. Dezember 2026 stehen in Tinker Serving sieben Modelle mit einem Kontextfenster von jeweils 256.000 Token für die Inferenz zur Verfügung. LoRA-Adapter bleiben beim selben Basismodell über verschiedene Kontextlängen hinweg kompatibel.[4]

| Modell | Kontext (Token) | Prefill (USD/Mio. Token) | Prefill aus dem Cache (USD/Mio. Token) | Sampling (USD/Mio. Token) |
| --- | --- | --- | --- | --- |
| Inkling 2 Small | 256.000 | 0,30 | 0,03 | 1,00 |
| Inkling 2 Mini | 256.000 | 0,15 | 0,015 | 0,50 |
| GLM-5.3 | 256.000 | 3,78 | 0,756 | 12,15 |
| GLM-5.3-Flash | 256.000 | 0,60 | 0,12 | 1,40 |
| DeepSeek-V4.1-Flash-1017 | 256.000 | 0,35 | 0,035 | 1,40 |
| Qwen4-35B-A3B | 256.000 | 0,12 | 0,012 | 0,96 |
| Qwen3.8-27B | 256.000 | 0,50 | 0,10 | 3,50 |

Nutzer müssen die Zusatzvereinbarung für Tinker Serving (Tinker Serving Addendum) akzeptieren und die Abrechnung einrichten, bevor sie Inferenzanfragen senden können. Checkpoints lassen sich jederzeit herunterladen.[3][4]

## Datenverarbeitung und Einschränkungen der öffentlichen Beta von Tinker Serving

Laut der Dokumentation zu Tinker Serving verwendet Thinking Machines Lab keine Prompts, Ausgaben oder Checkpoints von Kunden, um eigene Modelle zu trainieren oder feinabzustimmen. Prompts und Ausgaben werden nach Abschluss einer Anfrage weder bei der Nutzung der OpenAI-kompatiblen API noch bei der Nutzung der Anthropic-kompatiblen API oder des Inference SDK aufbewahrt.[2] Eine Ausnahme gilt für Prüfungen im Bereich Trust and Safety. Automatisierte Sicherheitsklassifikatoren prüfen stichprobenartig Anfragen auf Verstöße gegen die Richtlinien zur zulässigen Nutzung. Markierte Inhalte werden 30 Tage lang aufbewahrt, bei gesetzlicher Verpflichtung auch länger. Anfragen von Unternehmenskunden zur Abmeldung von dieser Prüfung werden per E-Mail bearbeitet.[2]

Mit Stand vom 11. Dezember 2026 wird Tinker Serving in den Vereinigten Staaten betrieben. Die Beta bietet einen begrenzten Funktionsumfang und standardmäßige Obergrenzen für gleichzeitige Anfragen, die die Zuverlässigkeit des Dienstes sichern sollen.[1][2] Unabhängige Messungen der Verfügbarkeit, formelle vertragliche Garantien zur Dienstgüte, Termine für das Ende der Beta und Pläne zur Erweiterung um zusätzliche Modelle oder Regionen wurden bislang nicht bekannt gegeben.[1][2]

## Häufig gestellte Fragen

### Wie unterscheidet sich Tinker Serving vom Training mit Tinker?

Beim Training mit Tinker werden Feinabstimmungsaufträge wie LoRA-Updates ausgeführt. Tinker Serving nutzt eigene Inferenzendpunkte mit vorab bereitgestellter Kapazität. Diese Endpunkte sind auf eine kurze Zeit bis zur Ausgabe des ersten Tokens optimiert und von Lastspitzen beim Training abgeschirmt. [1][6]

### Über welche Schnittstellen können Anwendungen Tinker Serving aufrufen?

Anwendungen können Tinker Serving über OpenAI-kompatible Routen (/chat/completions und /completions), Anthropic-kompatible Messages-Routen (/v1/messages und /v1/messages/count_tokens) oder ein systemnahes Inference SDK mit Streaming aufrufen, das Rohtoken und die vollständigen logarithmischen Wahrscheinlichkeiten (Logprobs) ausgibt. [1][3]

### Welche Modelle unterstützt die öffentliche Beta von Tinker Serving?

Zum Start am 9. Dezember 2026 unterstützte Tinker Serving sieben Modelle mit jeweils 256.000 Token Kontext: Inkling 2 Small, Inkling 2 Mini, GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash-1017, Qwen3.8-27B und Qwen4-35B-A3B. [1][4]

### Sind die 99,9 % Verfügbarkeit ein Messwert oder ein Ziel für die Beta?

Thinking Machines Lab nennt mindestens 99,9 % Verfügbarkeit als Ziel für die öffentliche Beta. Die Angabe ist weder ein historischer Messwert noch eine formelle vertragliche Garantie. [1][2]

### Trainiert Thinking Machines Lab Modelle mit Prompts oder Ausgaben aus Tinker Serving?

Nein. Laut der Dokumentation zu Tinker Serving dienen Prompts, Ausgaben und Checkpoints weder zum Training noch zur Feinabstimmung von Modellen. Nach Abschluss einer Anfrage werden sie laut Dokumentation nicht aufbewahrt. Markiert ein automatisierter Sicherheitsklassifikator eine stichprobenartig geprüfte Anfrage, gilt eine Aufbewahrungsfrist von 30 Tagen. [2]

## Zitierfähige Sätze

- Thinking Machines Lab startete Tinker Serving am 9. Dezember 2026 als öffentliche Beta. Wer bereits einen Tinker-API-Schlüssel besaß, erhielt ohne Warteliste Zugang. [1]
- Tinker Serving nutzt dedizierte Inferenzendpunkte mit vorab bereitgestellter Kapazität, die von Lastspitzen beim Training abgeschirmt sind. Der Dienst strebt während der Beta eine Verfügbarkeit von mindestens 99,9 % an. [1]
- Tinker Serving unterstützt OpenAI-kompatible APIs, Anthropic-kompatible Messages-APIs und ein systemnahes Inference SDK mit Streaming, das Rohtoken und die vollständigen logarithmischen Wahrscheinlichkeiten (Logprobs) ausgibt. [1][3]
- Zum Start der öffentlichen Beta unterstützte Tinker Serving sieben Modelle mit jeweils 256.000 Token Kontext. Es galten dieselben Preise pro Million Token wie beim regulären Sampling in Tinker. [1][4]
- Tinker Serving wird in den Vereinigten Staaten betrieben. Prompts, Ausgaben und Checkpoints von Kunden werden für das Training von Modellen von Thinking Machines Lab nicht verwendet. [2]
- Um ein feinabgestimmtes Modell in Tinker Serving bereitzustellen, speichern Entwickler die LoRA-Gewichte mit save_weights_for_sampler. Nach dem Ende der Trainingssitzung übergeben sie die Modell-ID für die Inferenz und den Checkpoint-Pfad in einer durch ein Semikolon getrennten Zeichenkette. [3]

## Zeitleiste

- 2025-10-01: Thinking Machines Lab kündigt Tinker als verwaltete API zur LoRA-Feinabstimmung von Modellen mit offenen Gewichten in einer privaten Beta an. [6]
- 2026-12-08: Thinking Machines Lab nimmt Qwen4-35B-A3B in das Modellangebot von Tinker auf. [1]
- 2026-12-09: Thinking Machines Lab startet Tinker Serving als öffentliche Beta für sieben Modelle mit OpenAI- und Anthropic-kompatiblen Schnittstellen sowie einem Inference SDK mit Streaming. [1]

## Quellen

1. Tinker Serving: Public Beta. Thinking Machines Lab. veröffentlicht 2026-12-09. https://thinkingmachines.ai/news/tinker-serving/ (geprüft 2026-12-11; tier 3: official site)
2. Overview - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/overview/ (geprüft 2026-12-11; tier 3: official site)
3. Get Started - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/quickstart/ (geprüft 2026-12-11; tier 3: official site)
4. Models & Pricing - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/ (geprüft 2026-12-11; tier 3: official site)
5. thinking-machines-lab/tinker: Training API and CLI. Thinking Machines Lab. https://github.com/thinking-machines-lab/tinker (geprüft 2026-12-11; tier 3: official site)
6. Announcing Tinker. Thinking Machines Lab. veröffentlicht 2025-10-01. https://thinkingmachines.ai/news/announcing-tinker/ (geprüft 2026-12-11; tier 3: official site)
7. ThinkingCap: Qwen4-35B-A3B. BottleCap AI. veröffentlicht 2026-12-09. https://bottlecapai.com/post/thinkingcap-qwen4-35b-a3b/ (geprüft 2026-12-11; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Tinker Serving." Version acbf66ae, 2026-12-11. https://mimirwiki.com/de/wiki/tinker-serving
---

Canonical page: [https://mimirwiki.com/de/wiki/tinker-serving](https://mimirwiki.com/de/wiki/tinker-serving)
