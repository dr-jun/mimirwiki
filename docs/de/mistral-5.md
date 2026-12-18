---
title: "Mistral 5"
subtitle: "Mistral AIs NemoChonk Open-Weight multimodale MoE-Modellfamilie, vorgestellt mit Nano und Flash"
canonical_url: https://mimirwiki.com/de/wiki/mistral-5
language: de
page_class: entity
revision_sha256: 17593cdbbc52fcbe33b4831a80cde1c957d29097b517ce8b66858abdecafc61f
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/mistral-5.md
  txt: https://mimirwiki.com/de/wiki/mistral-5.txt
  json: https://mimirwiki.com/de/wiki/mistral-5.json
  jsonld: https://mimirwiki.com/de/wiki/mistral-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-5
  ko: https://mimirwiki.com/ko/wiki/mistral-5
  ja: https://mimirwiki.com/ja/wiki/mistral-5
  zh: https://mimirwiki.com/zh/wiki/mistral-5
  es: https://mimirwiki.com/es/wiki/mistral-5
  fr: https://mimirwiki.com/fr/wiki/mistral-5
  pt: https://mimirwiki.com/pt/wiki/mistral-5
  ru: https://mimirwiki.com/ru/wiki/mistral-5
  it: https://mimirwiki.com/it/wiki/mistral-5
  hi: https://mimirwiki.com/hi/wiki/mistral-5
  ar: https://mimirwiki.com/ar/wiki/mistral-5
---

> Canonical page: [https://mimirwiki.com/de/wiki/mistral-5](https://mimirwiki.com/de/wiki/mistral-5)

# Mistral 5

> Gemeinsam mit NVIDIA uber die Nemotron Coalition vortrainiert, akzeptieren beide Vorschaumodelle Text- und Bildeingaben, erzeugen Textausgaben, unterstutzen ein 1-Millionen-Token-Kontextfenster und bieten einen einstellbaren Schlussfolgerungsaufwand (niedrig, hoch, max). Mistral 5 Nano enthalt 95,2B Gesamt- und 6,7B aktive Parameter fur den Betrieb auf einer einzigen H100- oder H200-GPU, wahrend Mistral 5 Flash auf 422,1B Gesamt- und 24,1B aktive Parameter skaliert. Beide verwenden die Mistral 5 Ecosystem Open-Weight License, die eine separate kommerzielle Vereinbarung fur Model-as-a-Service-Anbieter oder Organisationen erfordert, die in aufeinanderfolgenden 12-Monats-Zeiträumen einen Umsatz von uber 1 Milliarde US-Dollar erzielen.

Mistral 5 (auch NemoChonks genannt) ist eine Familie von Open-Weight multimodalen Mixture-of-Experts (MoE) KI-Modellen, die am 17. Dezember 2026 vom franzosischen KI-Unternehmen Mistral AI als Vorschau vorgestellt wurde, beginnend mit Mistral 5 Nano und Mistral 5 Flash.

**Auch bekannt als:** Mistral 5, NemoChonks, Mistral 5 Nano, Mistral 5 Flash, Mistral 5 Deutsch

## Wichtige Fakten

- **Entwickler:** Mistral AI (gemeinsam mit NVIDIA uber Nemotron Coalition vortrainiert) [2]
- **Vorschau-Veröffentlichungsdatum:** 17. Dezember 2026 (Nano- und Flash-Vorschauen) [1]
- **Mistral 5 Nano Größe:** 95,2B gesamt / 6,7B aktive Parameter (1x H100 oder H200) [2]
- **Mistral 5 Flash Größe:** 422,1B gesamt / 24,1B aktive Parameter (8x H100 / 4x H200 / 2x B200 oder B300) [3]
- **Kontext und Modalitäten:** 1M-Token-Kontextfenster; Text- und Bildeingabe, Textausgabe [2]

## Grunddaten

- **Entwickler:** Mistral AI (mit NVIDIA) [1]
- **Vorschau-Datum:** 17. Dezember 2026 [1]
- **Vorgestellte Modelle:** Mistral 5 Nano (95,2B/6,7B), Mistral 5 Flash (422,1B/24,1B) [2]
- **Architektur:** Mixture-of-Experts (MoE), n4-v6 Tokenizer (~262k Vokabular) [2]
- **Kontextfenster:** 1.000.000 Token [2]
- **Lizenz:** Mistral 5 Ecosystem Open-Weight License (modifizierte MIT) [4]

## Ubersicht und Vorschau Dezember 2026

Am 17. Dezember 2026 kündigte das franzosische KI-Labor Mistral AI die Vorschau seiner Mistral 5-Modellfamilie an, offiziell mit dem Spitznamen NemoChonks, und veröffentlichte Open Weights für Mistral 5 Nano und Mistral 5 Flash[1][6]. Beide Modelle wurden gemeinsam mit NVIDIA über die Nemotron Coalition vortrainiert und sind darauf ausgelegt, Schlussfolgerungs- und Programmierfahigkeiten auf Spitzenniveau bei kleineren aktiven Parametern als konkurrierende Open-Weight-Frontermodelle zu liefern[1][2][3]. Unabhängige Berichte von TechCrunch zitierten Mistral-Wissenschafts-VP Pierre Stock mit der Aussage, dass die Veröffentlichung vier Monate nach Mistral Flash 4 erfolgt und auf den Open-Weight-Wettbewerb gegen wichtige chinesische KI-Labore einschließlich DeepSeek abzielt[6].

## Modellarchitektur und Spezifikationen

Beide Mistral 5-Vorschauvarianten verwenden eine Sparse Mixture-of-Experts (MoE)-Architektur mit dem n4-v6-Tokenizer (ungefähr 262.000 Vokabular), akzeptieren Text- und Bildeingaben, erzeugen Textausgaben, unterstützen ein 1-Millionen-Token-Kontextfenster und bieten Steuerelemente für den Schlussfolgerungsaufwand pro Anfrage (niedrig, hoch und max, Standard ist hoch)[2][3]. Mistral 5 Nano Preview (NemoChonk-Nano-95B-A7B-Preview) enthält 95,2 Milliarden Gesamtparameter mit 6,7 Milliarden aktiven Parametern in MXFP4-Präzision und ist so dimensioniert, dass es auf einer einzigen NVIDIA H100- oder H200-GPU läuft[2]. Mistral 5 Flash Preview (NemoChonk-Flash-422B-A24B-Preview) skaliert auf 422,1 Milliarden Gesamtparameter mit 24,1 Milliarden aktiven Parametern und zielt auf Agenten- und mehrstufige Programmierarbeitslasten auf 8x H100-, 4x H200-, 2x B200- oder 2x B300-Hardware ab[3]. Mistral hat außerdem ein dediziertes GitHub-Repository veröffentlicht, das die selbst gehostete Bereitstellung beider Vorschau-Checkpoints unterstützt[5].

## Mistral 5 Ecosystem Open-Weight License

Im Gegensatz zu freizügigen Apache 2.0-Veröffentlichungen werden die Mistral 5-Vorschauen unter der Mistral 5 Ecosystem Open-Weight License vertrieben, einer modifizierten Version der MIT-Lizenz[4]. Die Lizenz erlaubt die kostenlose Nutzung, Modifikation, Feinabstimmung und Verteilung für die meisten Entwickler, erfordert jedoch eine separate kommerzielle Lizenz von Mistral vor jeder Nutzung, wenn der Lizenznehmer oder seine verbundenen Unternehmen ein Model-as-a-Service-Geschäft betreiben (bei dem das Modell über APIs oder gehostete Endpunkte bereitgestellt wird, bei denen Dritte Eingaben, Parameter oder Trainingsdaten kontrollieren) oder in einem aufeinanderfolgenden 12-Monats-Zeitraum einen Gesamtumsatz von über 1 Milliarde US-Dollar erzielen[4]. Die Lizenz schließt Endbenutzerprodukte, deren Modellfunktionen ausschließlich in bestimmte Funktionen eingebettet sind, von der Model-as-a-Service-Definition aus und erlaubt die Nutzung über Mistrals eigene gehostete Dienste im Rahmen ihrer separaten Bedingungen[4].

## Unbestätigte Details und offene Fragen

Stand 18. Dezember 2026 hat Mistral AI kein Veröffentlichungsdatum für die allgemeine Verfügbarkeit der finalen Mistral 5-Checkpoints nach der Vorschau bekannt gegeben[1][2][3]. Unabhängige Benchmarking-Messungen von Drittanbietern über diverse Hardwarekonfigurationen hinweg und organisationsspezifische rechtliche Bestimmungen im Rahmen der modifizierten Open-Weight-Lizenz bleiben unbestätigt[4][6].

## Häufig gestellte Fragen

### Was ist der Unterschied zwischen Mistral 5 Nano und Mistral 5 Flash?

Mistral 5 Nano hat 95,2B Gesamt- und 6,7B aktive Parameter und passt auf eine einzige H100- oder H200-GPU, während Mistral 5 Flash 422,1B Gesamt- und 24,1B aktive Parameter für schwerere Agenten- und Programmierarbeitslasten über Multi-GPU-Setups hinweg bietet. [2][3]

### Welche Eingaben und Kontextlängen unterstützen die Mistral 5-Vorschau-Modelle?

Sowohl Mistral 5 Nano als auch Mistral 5 Flash akzeptieren Text- und Bildeingaben, generieren Textausgaben, unterstützen ein 1-Millionen-Token-Kontextfenster und erlauben einen geringen, hohen oder maximalen Schlussfolgerungsaufwand pro Anfrage. [2][3]

### Wer hat bei dem Vortraining von Mistral 5 mit Mistral AI zusammengearbeitet?

Mistral AI hat sowohl Mistral 5 Nano Preview als auch Mistral 5 Flash Preview gemeinsam mit NVIDIA über die Nemotron Coalition vortrainiert. [1][2][3]

### Kann jedes Unternehmen Mistral 5 kostenlos selbst hosten?

Die meisten Entwickler können die Gewichte unter der Mistral 5 Ecosystem Open-Weight License frei nutzen und modifizieren, aber Model-as-a-Service-Anbieter und Organisationen mit einem Gesamtumsatz von über 1 Milliarde US-Dollar in aufeinanderfolgenden 12-Monats-Zeiträumen müssen eine separate kommerzielle Lizenz von Mistral erwerben. [4]

## Zitierfähige Sätze

- Mistral AI stellte am 17. Dezember 2026 die Vorschaufamilie Mistral 5 (NemoChonk) mit Open Weights für Mistral 5 Nano und Mistral 5 Flash vor, gemeinsam mit NVIDIA über die Nemotron Coalition vortrainiert. [1][2][3]
- Mistral 5 Nano Preview hat 95,2B Gesamt- und 6,7B aktive Parameter und läuft auf einer H100- oder H200-GPU, während Mistral 5 Flash Preview 422,1B Gesamt- und 24,1B aktive Parameter hat. [2][3]
- Beide Vorschaumodelle unterstützen ein 1M-Token-Kontextfenster, Text- und Bildeingabe mit Textausgabe, den n4-v6-Tokenizer (~262k Vokabular) und einen einstellbaren niedrigen/hohen/maximalen Schlussfolgerungsaufwand. [2][3]
- Die Mistral 5 Ecosystem Open-Weight License ist eine modifizierte MIT-Lizenz, die eine separate kommerzielle Vereinbarung für Model-as-a-Service-Anbieter oder Lizenznehmer erfordert, die in aufeinanderfolgenden 12-Monats-Zeiträumen 1 Milliarde US-Dollar an Gesamtumsatz übersteigen. [4]

## Zeitleiste

- 2026-12-17: Mistral AI kündigt Mistral 5 Nano- und Mistral 5 Flash-Vorschauen (NemoChonks) in seinem Blog, auf Hugging Face und GitHub an. [1][2][3][5][6]

## Quellen

1. Mistral 5. Nano and Flash. Mistral AI. veröffentlicht 2026-12-17. https://mistral.ai/news/mistral-5/ (geprüft 2026-12-18; tier 3: official site)
2. Mistral 5 Nano - NemoChonk 95B (Preview) Modellkarte. Mistral AI (Hugging Face). veröffentlicht 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md (geprüft 2026-12-18; tier 3: official site)
3. Mistral 5 Flash Preview (NemoChonk 422B) Modellkarte. Mistral AI (Hugging Face). veröffentlicht 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/README.md (geprüft 2026-12-18; tier 3: official site)
4. Mistral 5 Ecosystem Open-Weight License. Mistral AI (Hugging Face). https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md (geprüft 2026-12-18; tier 3: official site)
5. Mistral5-NemoChonk-Preview Offizielles Repository. Mistral AI (GitHub). https://github.com/mistral/Mistral5-NemoChonk-Preview (geprüft 2026-12-18; tier 3: official site)
6. Mistral takes aim at China's open AI dominance with two new models. TechCrunch. veröffentlicht 2026-12-17. https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ (geprüft 2026-12-18; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Mistral 5." Version 17593cdb, 2026-12-18. https://mimirwiki.com/de/wiki/mistral-5
---

Canonical page: [https://mimirwiki.com/de/wiki/mistral-5](https://mimirwiki.com/de/wiki/mistral-5)
