---
title: "Meta Muse"
subtitle: "Metas Ökosystem persönlicher KI-Agenten mit den Muse-Apps, der Realtime-Voice-API und den Glimmer-1.5-Modellen"
canonical_url: https://mimirwiki.com/de/wiki/meta-muse
language: de
page_class: entity
revision_sha256: e0372844270860fa50dda0dcb092f6a3c39340896eb192825e9fe0d0a42722ca
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 19
alternates:
  md: https://mimirwiki.com/de/wiki/meta-muse.md
  txt: https://mimirwiki.com/de/wiki/meta-muse.txt
  json: https://mimirwiki.com/de/wiki/meta-muse.json
  jsonld: https://mimirwiki.com/de/wiki/meta-muse.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse
  ko: https://mimirwiki.com/ko/wiki/meta-muse
  ja: https://mimirwiki.com/ja/wiki/meta-muse
  zh: https://mimirwiki.com/zh/wiki/meta-muse
  es: https://mimirwiki.com/es/wiki/meta-muse
  fr: https://mimirwiki.com/fr/wiki/meta-muse
  pt: https://mimirwiki.com/pt/wiki/meta-muse
  ru: https://mimirwiki.com/ru/wiki/meta-muse
  it: https://mimirwiki.com/it/wiki/meta-muse
  hi: https://mimirwiki.com/hi/wiki/meta-muse
  ar: https://mimirwiki.com/ar/wiki/meta-muse
---

> Canonical page: [https://mimirwiki.com/de/wiki/meta-muse](https://mimirwiki.com/de/wiki/meta-muse)

# Meta Muse

> Meta Muse startete im September 2026 als persönlicher KI-Agent auf Basis von Muse Spark. Es wurde am 23. November auf das Vereinigte Königreich und am 7. Dezember auf die EU (ab 18 Jahren) ausgeweitet. Am 17. Dezember 2026 veröffentlichte Meta die Speech-to-Speech-API Muse Realtime Voice mit Unterstützung für 11 Sprachen, darunter Koreanisch, über 200 voreingestellte Stimmen und einem Preis von $0.02 pro Minute Sitzungszeit. Im selben Monat veröffentlichte Meta die Gewichte von Muse Glimmer 1.5 30B unter Apache 2.0, gefolgt von 2-Bit- und 3-Bit-GGUF-Quantisierungen von Magnitude.

Meta Muse ist ein Ökosystem persönlicher KI-Agenten und eine Modellfamilie, die Meta am 8. September 2026 vorstellte. Vom Nutzer genehmigte Aufgaben werden in isolierten virtuellen Cloud-Computern ausgeführt. Im Dezember 2026 weitete Meta Muse auf die Europäische Union aus, startete die Muse-Realtime-Voice-API und veröffentlichte das Open-Weight-Modell Muse Glimmer 1.5 30B.

**Auch bekannt als:** Muse, Muse Realtime Voice, 메타 뮤즈

## Wichtige Fakten

- **Erster Start:** 2026-09-08 (USA); Vereinigtes Königreich 2026-11-23; EU 2026-12-07 [6]
- **Realtime-Voice-API:** Gestartet am 2026-12-17 ($0.02 pro Minute Sitzungszeit) (Stand 2026-12-21) [12]
- **Sprachen / Preset-Stimmen:** 11 Sprachen, darunter Koreanisch; über 200 Stimmen [13]
- **Open-Weight-Modell:** Muse Glimmer 1.5 30B (Apache 2.0, Dezember 2026) [17]
- **Lokale GGUF-Version (Magnitude):** IQ3_XXS 11.29 GB / IQ2_XXS 8.63 GB [19]

## Grunddaten

- **Entwickler:** Meta (Meta Superintelligence Labs) [6]
- **Erster Start:** 8. September 2026 (Vereinigte Staaten) [1]
- **Ausrollung:** Vereinigtes Königreich (23. Nov. 2026), EU (7. Dez. 2026, ab 18 Jahren) [6]
- **Realtime-Voice-API:** 17. Dezember 2026 (WebSocket S2S) [12]
- **Preis für Voice:** $0.02 pro Minute (Wanduhrzeit, sekundengenau abgerechnet) [14]
- **Sprachen für Voice:** 11 (EN, FR, DE, ES, PT, IT, ZH, JA, KO, HI, MS) [13]
- **Open-Weight-Veröffentlichung:** Muse Glimmer 1.5 30B (29,6 Mrd. Parameter dicht, Kontext über 1 Mio. Token) [17]
- **Integration im Einzelhandel:** Walmart Agent Gateway (24. Nov. 2026), Gopuff [5]

## Start des persönlichen Muse-Agenten von Meta und globale Ausweitung

Meta stellte **Muse** am 8. September 2026 als persönlichen KI-Agenten vor. Er läuft pro Nutzer in einem isolierten virtuellen Cloud-Computer und führt genehmigte Aufgaben über verbundene Apps und Websites aus, ohne dass Klartext-Passwörter oder Kartendaten offengelegt werden.[1][7][9] Am 23. November wurde Muse im Vereinigten Königreich eingeführt. Am 24. November folgte die Integration des Black-Friday-Shoppings über das Agent Gateway von Walmart und Gopuff. Am 7. Dezember 2026 startete Muse in der **Europäischen Union** für Erwachsene ab 18 Jahren auf iOS, Android, `muse.ai` und WhatsApp. Meta erklärt dazu, dass Muse-Unterhaltungen und VM-Daten nicht mit den Werbesystemen von Meta geteilt werden.[2][3][5][6][10][11]

## Muse Realtime Voice API (17. Dezember 2026)

Am **17. Dezember 2026** stellte Meta **Muse Realtime Voice** vor, ein Speech-to-Speech-Modell über WebSocket in der Meta Model API. Es unterstützt die asynchrone Delegation an Backend-Agenten, entweder auf Client- oder auf Serverseite, während das Gespräch weiterläuft.[12][13] Unterstützt werden **11 validierte Sprachen** (Englisch, Französisch, Deutsch, Spanisch, Portugiesisch, Italienisch, Mandarin, Japanisch, **Koreanisch**, Hindi und Malaiisch), **mehr als 200 voreingestellte Stimmen**, konfigurierbare Persona und Pausenzeiten sowie offizielle Cookbooks für LiveKit und Pipecat.[12][13][15]

Im Standardmodus der Meta Model API (kein Training mit Nutzerinhalten) kostet die Sitzungszeit **$0.02 pro Minute**. Abgerechnet wird sekundengenau, einschließlich Stille. Vom Server delegierte Token von Textmodellen und Websuchen werden separat berechnet.[13][14] Zum Vergleich: Laut der Preisdokumentation kostet Muse Image 2 $0.01 pro Bild. Der **Contributor-Modus**, der Meta erlaubt, mit Prompts, Code und Kontext zu trainieren, ist nur mit einem Muse-Code-Abonnement verfügbar.[14]

## Muse Glimmer 1.5 30B und GGUF-Quantisierungen von Magnitude

Meta Superintelligence Labs veröffentlichte **[Muse Glimmer 1.5 30B](https://mimirwiki.com/de/wiki/muse-glimmer-1-5)** im Dezember 2026 unter Apache 2.0. Es handelt sich um einen kausalen Transformer mit 29,6 Mrd. dichten Parametern, 52 Schichten, wiederkehrender Aufmerksamkeit im Verhältnis 3:1 (lokal/global mit Gating), GQA im Verhältnis 16:1 (32 Q- / 2 KV-Köpfe), einem Kontext von über 1 Mio. Token und nativer Unterstützung für Bilder und Video.[17] Das Modell reiht sich in verwandte multimodale Veröffentlichungen wie [Muse Video 2](https://mimirwiki.com/de/wiki/muse-video-2) ein.

Der unabhängige Entwickler **Magnitude** veröffentlichte GGUF-Quantisierungen der 59,2 GB großen BF16-Gewichte von Meta. Verwendet wurden Block-GPTQ und eine skalenbasierte QAD mit BF16-Lehrermodell. Zusammen damit erschienen Metas Spekulativ-Drafter DFlash-2 (`1.88 GB`) und der ViT-G/14-Vision-Projektor (`1.66 GB`). Lokale Endpunkte sind OpenAI- und Anthropic-kompatibel und laufen auf Port `10100`.[19]

| Variante | Größe | Forward-KL gegenüber BF16 | Top-1-Übereinstimmung | EAR |
| --- | --- | --- | --- | --- |
| BF16-Original | 59.2 GB | 0 | 100 % | 100 % |
| Meta `Q4_K` (QAT-Referenz) | 15.69 GB | 0.09468 | 90.26 % | 90.78 % |
| Magnitude `IQ3_XXS` (3 Bit) | 11.29 GB | 0.06468 | 92.48 % | 92.71 % |
| Magnitude `IQ2_XXS` (2 Bit) | 8.63 GB | 0.13810 | 88.45 % | 88.51 % |

## Meta Muse: Stand 21. Dezember 2026 nicht bestätigte Punkte

Stand 21. Dezember 2026 liegen keine unabhängigen Drittbewertungen der koreanischen Gesprächsqualität und Latenz von Muse Realtime Voice vor. Ebenso fehlen unabhängige Benchmarks, die die selbst angegebenen Übereinstimmungswerte der GGUF-Versionen von Magnitude überprüfen.[12][19] Nicht bestätigt sind außerdem die kommerziellen Transaktionsvolumina der Walmart-Integration, die genauen bezahlten Abonnementkontingente in der EU und ein etwaiger Starttermin für den Consumer-Agenten Muse in Südkorea.[3][6][10]

## Häufig gestellte Fragen

### Was ist Muse Realtime Voice und was kostet es?

Muse Realtime Voice ist Metas WebSocket-API für Speech-to-Speech, die am 17. Dezember 2026 startete. Sie unterstützt 11 Sprachen (darunter Koreanisch), über 200 voreingestellte Stimmen und die asynchrone Delegation von Aufgaben. Im Standardmodus kostet eine Minute verbundene Sitzungszeit (einschließlich Stille) $0.02, sekundengenau abgerechnet. Delegierte Modellaufrufe werden separat berechnet. [12][13][14]

### Wird Koreanisch von Muse Realtime Voice unterstützt?

Ja. Metas offizieller Startbeitrag und die Dokumentation der Model API führen Koreanisch unter den 11 validierten Sprachen auf, zusammen mit Englisch, Französisch, Deutsch, Spanisch, Portugiesisch, Italienisch, Mandarin, Japanisch, Hindi und Malaiisch. [12][13]

### Wo ist der Contributor-Modus auf Metas Plattform verfügbar?

Laut Metas Preisdokumentation ist der Contributor-Modus, der das Training künftiger Meta-Modelle mit Nutzerinhalten erlaubt, nur mit einem Muse-Code-Abonnement verfügbar. [14]

### Wie schneiden die GGUF-Versionen von Magnitude für Muse Glimmer 1.5 im Vergleich zu Metas Q4_K ab?

Laut der Modellkarte von Magnitude ist IQ3_XXS (11.29 GB) um 28 % kleiner als Metas Q4_K (15.69 GB). Gegenüber BF16 erreicht es 0.06468 Forward-KL und 92.48 % Top-1-Übereinstimmung, Meta Q4_K dagegen 0.09468 und 90.26 %. IQ2_XXS ist 8.63 GB groß und erreicht 88.45 % Top-1. Dies sind selbst angegebene Messwerte. [19]

## Zitierfähige Sätze

- Meta brachte Muse am 8. September 2026 in den Vereinigten Staaten, am 23. November im Vereinigten Königreich und am 7. Dezember 2026 in der EU (ab 18 Jahren) auf den Markt. [1][2][6][10]
- Am 17. Dezember 2026 veröffentlichte Meta die Speech-to-Speech-API Muse Realtime Voice mit 11 Sprachen, darunter Koreanisch, und über 200 voreingestellten Stimmen. [12][13]
- Muse Realtime Voice kostet $0.02 pro Minute verbundene Sitzungszeit (einschließlich Stille). Vom Server delegierte Aufrufe werden separat berechnet. [13][14]
- Laut Metas Preisdokumentation ist der Contributor-Modus nur mit einem Muse-Code-Abonnement verfügbar. [14]
- Muse Glimmer 1.5 30B ist ein kausaler Transformer mit 29,6 Mrd. dichten Parametern, 52 Schichten, GQA im Verhältnis 16:1, einem Kontext von über 1 Mio. Token und nativer Unterstützung für Vision und Video. Lizenz: Apache 2.0. [17]
- Die README von Magnitude nennt IQ3_XXS (11.29 GB, 92.48 % Top-1) und IQ2_XXS (8.63 GB, 88.45 % Top-1) sowie die Dateien DFlash-2 (1.88 GB) und ViT-G/14 (1.66 GB). [19]
- Stand 21. Dezember 2026 fehlen unabhängige Bewertungen der koreanischen Sprachqualität von Muse Realtime Voice und unabhängige Überprüfungen der GGUF-Messwerte von Magnitude. [12][19]

## Zeitleiste

- 2026-09-08: Meta stellt Muse als persönlichen KI-Agenten in den Vereinigten Staaten vor. [1][7]
- 2026-11-23: Meta rollt Muse im Vereinigten Königreich aus. [2]
- 2026-11-24: Walmart kündigt die Black-Friday-Shopping-Integration über das Walmart Agent Gateway an. [3][4]
- 2026-12-07: Meta startet Muse in der gesamten Europäischen Union für Erwachsene ab 18 Jahren. [6][10]
- 2026-12-17: Meta stellt die Speech-to-Speech-API Muse Realtime Voice vor ($0.02/Min., 11 Sprachen, darunter Koreanisch). [12][13][14]

## Quellen

1. Introducing Muse: The World's First Personal AI Agent Built for Everyone. Meta Newsroom. veröffentlicht 2026-09-08. https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/ (geprüft 2026-12-08; tier 3: official site)
2. Introducing Muse in the UK: A Personal AI Agent You Control. Meta Newsroom. veröffentlicht 2026-11-23. https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/ (geprüft 2026-12-08; tier 3: official site)
3. Walmart's Black Friday Deals Continue. Meta's Muse Can Now Shop Them, Too.. Walmart Corporate News. veröffentlicht 2026-11-24. https://corporate.walmart.com/news/2026/11/black-friday-deals-with-meta-muse (geprüft 2026-12-08; tier 3: official site)
4. Walmart teams up with Meta to bring Black Friday deals to AI agent Muse. TechCrunch. veröffentlicht 2026-11-24. https://techcrunch.com/2026/11/24/walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse/ (geprüft 2026-12-08; tier 2: academic or news)
5. Gopuff Joins Walmart In Letting Meta's Muse AI Agent Shop For Customers. The Shelby Report. veröffentlicht 2026-11-24. https://theshelbyreport.com/2026/11/24/gopuff-joins-walmart-in-letting-metas-muse-ai-agent-shop-for-customers/ (geprüft 2026-12-08; tier 2: academic or news)
6. Meet Muse: Your Personal AI Agent, Now in the EU. Meta Newsroom. veröffentlicht 2026-12-07. https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/ (geprüft 2026-12-08; tier 3: official site)
7. How We Designed Muse. Meta (Muse Blog). veröffentlicht 2026-09-08. https://muse.ai/blog/how-we-designed-muse (geprüft 2026-12-08; tier 3: official site)
8. Muse Is Rolling Out to More People Around the World: Muse Does the Work. You Stay in Control.. Meta Newsroom. veröffentlicht 2026-11-24. https://about.fb.com/news/2026/11/muse-is-rolling-out-to-more-people-around-the-world-muse-does-the-work-you-stay-in-control/ (geprüft 2026-12-08; tier 3: official site)
9. How We Built Safety Into Muse. Meta (Muse Blog). veröffentlicht 2026-09-08. https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse (geprüft 2026-12-08; tier 3: official site)
10. Meta launches Muse AI agent in EU. Reuters (via Euronext). veröffentlicht 2026-12-07. https://live.euronext.com/en/financial-news/meta-launches-muse-ai-agent-eu (geprüft 2026-12-08; tier 2: academic or news)
11. Llega a Espana Muse: el agente personal de IA que tu controlas. Meta Newsroom Spain. veröffentlicht 2026-12-07. https://about.fb.com/es/news/2026/12/llega-a-espana-muse-el-agente-personal-de-ia-que-tu-controlas/ (geprüft 2026-12-08; tier 3: official site)
12. Introducing Muse Realtime Voice. Meta AI Research. veröffentlicht 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (geprüft 2026-12-21; tier 3: official site)
13. Speech to speech with Muse Realtime Voice - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/muse-realtime-voice (geprüft 2026-12-21; tier 3: official site)
14. Pricing and rate limits - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/pricing-rate-limits (geprüft 2026-12-21; tier 3: official site)
15. Build voice agents with LiveKit and Pipecat - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/cookbook/livekit-and-pipecat (geprüft 2026-12-21; tier 3: official site)
16. meta-models/Muse-Glimmer-1.5-30B Model Card. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (geprüft 2026-12-21; tier 3: official site)
17. meta-models/Muse-Glimmer-1.5-30B README. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/README.md (geprüft 2026-12-21; tier 3: official site)
18. magnitudedev/Muse-Glimmer-1.5-30B-GGUF Model Card. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF (geprüft 2026-12-21; tier 2: academic or news)
19. magnitudedev/Muse-Glimmer-1.5-30B-GGUF README. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF/raw/main/README.md (geprüft 2026-12-21; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Meta Muse." Version e0372844, 2026-12-21. https://mimirwiki.com/de/wiki/meta-muse
---

Canonical page: [https://mimirwiki.com/de/wiki/meta-muse](https://mimirwiki.com/de/wiki/meta-muse)
