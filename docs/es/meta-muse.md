---
title: "Meta Muse"
subtitle: "Ecosistema de agentes de IA personales de Meta que abarca las apps de Muse, la API de voz en tiempo real y los modelos Glimmer 1.5"
canonical_url: https://mimirwiki.com/es/wiki/meta-muse
language: es
page_class: entity
revision_sha256: 35a79b9fda2bd0480f80e89d632e2062f1377da951fa6a747a3cb6c30784e970
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 19
alternates:
  md: https://mimirwiki.com/es/wiki/meta-muse.md
  txt: https://mimirwiki.com/es/wiki/meta-muse.txt
  json: https://mimirwiki.com/es/wiki/meta-muse.json
  jsonld: https://mimirwiki.com/es/wiki/meta-muse.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse
  ko: https://mimirwiki.com/ko/wiki/meta-muse
  ja: https://mimirwiki.com/ja/wiki/meta-muse
  zh: https://mimirwiki.com/zh/wiki/meta-muse
  de: https://mimirwiki.com/de/wiki/meta-muse
  fr: https://mimirwiki.com/fr/wiki/meta-muse
  pt: https://mimirwiki.com/pt/wiki/meta-muse
  ru: https://mimirwiki.com/ru/wiki/meta-muse
  it: https://mimirwiki.com/it/wiki/meta-muse
  hi: https://mimirwiki.com/hi/wiki/meta-muse
  ar: https://mimirwiki.com/ar/wiki/meta-muse
---

> Canonical page: [https://mimirwiki.com/es/wiki/meta-muse](https://mimirwiki.com/es/wiki/meta-muse)

# Meta Muse

> Meta Muse comenzó en septiembre de 2026 como un agente de IA personal impulsado por Muse Spark y se amplió al Reino Unido (23 de noviembre) y a la UE (7 de diciembre, para mayores de 18 años). El 17 de diciembre de 2026, Meta lanzó la API speech-to-speech Muse Realtime Voice, compatible con 11 idiomas, incluido el coreano, más de 200 voces predefinidas y un precio de $0.02 por minuto de sesión. Ese mismo mes, Meta publicó los pesos de Muse Glimmer 1.5 30B bajo licencia Apache 2.0, seguidos de las cuantizaciones GGUF de 2 y 3 bits de Magnitude.

Meta Muse es un ecosistema de agentes de IA personales y una familia de modelos presentados por Meta el 8 de septiembre de 2026, que ejecuta tareas aprobadas por el usuario dentro de máquinas virtuales aisladas en la nube. En diciembre de 2026, Meta amplió Muse a la Unión Europea, lanzó la API Muse Realtime Voice y publicó el modelo de pesos abiertos Muse Glimmer 1.5 30B.

**También conocido como:** Muse, Muse Realtime Voice, 메타 뮤즈

## Datos clave

- **Lanzamiento inicial:** 2026-09-08 (EE. UU.); Reino Unido 2026-11-23; UE 2026-12-07 [6]
- **API Realtime Voice:** Lanzada el 2026-12-17 ($0.02/min de tiempo de sesión) (al 2026-12-21) [12]
- **Idiomas de voz / voces predefinidas:** 11 idiomas, incluido el coreano; más de 200 voces [13]
- **Modelo de pesos abiertos:** Muse Glimmer 1.5 30B (Apache 2.0, dic. 2026) [17]
- **GGUF local (Magnitude):** IQ3_XXS 11.29 GB / IQ2_XXS 8.63 GB [19]

## Datos básicos

- **Desarrollador:** Meta (Meta Superintelligence Labs) [6]
- **Lanzamiento inicial:** 8 de septiembre de 2026 (Estados Unidos) [1]
- **Despliegues:** Reino Unido (23 de nov. de 2026), UE (7 de dic. de 2026, 18+) [6]
- **API de voz en tiempo real:** 17 de diciembre de 2026 (S2S por WebSocket) [12]
- **Precio de voz:** $0.02 por minuto (tiempo de reloj, por segundo) [14]
- **Idiomas de voz:** 11 (EN, FR, DE, ES, PT, IT, ZH, JA, KO, HI, MS) [13]
- **Lanzamiento de pesos abiertos:** Muse Glimmer 1.5 30B (29.6B densos, contexto de más de 1M) [17]
- **Integración minorista:** Walmart Agent Gateway (24 de nov. de 2026), Gopuff [5]

## Lanzamiento del agente personal Meta Muse y expansión global

Meta presentó **Muse** el 8 de septiembre de 2026 como un agente de IA personal que se ejecuta en una máquina virtual en la nube aislada para cada usuario, con el fin de llevar a cabo tareas aprobadas en aplicaciones y sitios web conectados sin exponer contraseñas en texto plano ni datos de tarjetas.[1][7][9] Se amplió al Reino Unido el 23 de noviembre, integró las compras del Black Friday mediante el Agent Gateway de Walmart y Gopuff el 24 de noviembre, y se lanzó en la **Unión Europea el 7 de diciembre de 2026**, para adultos de 18 años o más, en iOS, Android, `muse.ai` y WhatsApp (indicando que las conversaciones de Muse y los datos de las máquinas virtuales no se comparten con los sistemas publicitarios de Meta).[2][3][5][6][10][11]

## API Muse Realtime Voice (17 de diciembre de 2026)

El **17 de diciembre de 2026**, Meta presentó **Muse Realtime Voice**, un modelo speech-to-speech por WebSocket dentro de la Meta Model API que admite la delegación asíncrona, desde el cliente o desde el servidor, en agentes de backend mientras la conversación continúa.[12][13] Es compatible con **11 idiomas validados** (inglés, francés, alemán, español, portugués, italiano, mandarín, japonés, **coreano**, hindi y malayo), **más de 200 voces predefinidas**, persona y tiempos de pausa configurables, y cuenta con cookbooks oficiales de LiveKit y Pipecat.[12][13][15]

Con el modo Standard de la Meta Model API (sin entrenamiento con contenido del usuario), el tiempo de sesión cuesta **$0.02 por minuto** (medido por segundo, incluidos los silencios), mientras que los tokens de modelos de texto delegados en el servidor y las búsquedas web se facturan por separado.[13][14] En comparación, la documentación de precios indica que Muse Image 2 cuesta $0.01 por imagen, y especifica que el **modo Contributor** (que permite a Meta entrenar con prompts, código o contexto) solo está disponible con una suscripción a Muse Code.[14]

## Muse Glimmer 1.5 30B y cuantizaciones GGUF de Magnitude

Meta Superintelligence Labs publicó **[Muse Glimmer 1.5 30B](https://mimirwiki.com/es/wiki/muse-glimmer-1-5)** en diciembre de 2026 bajo licencia Apache 2.0: un transformador causal denso de 29.6B parámetros con 52 capas, atención con compuertas local/global en un patrón repetido 3:1, GQA 16:1 (32 cabezas Q / 2 KV), contexto de más de 1M de tokens y soporte nativo de imagen y vídeo.[17] Se une a otras versiones multimodales hermanas, como [Muse Video 2](https://mimirwiki.com/es/wiki/muse-video-2).

El desarrollador independiente **Magnitude** publicó cuantizaciones GGUF Block-GPTQ con maestro BF16 y QAD de solo escala sobre los pesos BF16 de 59.2 GB de Meta, junto con el drafter especulativo DFlash-2 de Meta (`1.88 GB`) y el proyector de visión ViT-G/14 (`1.66 GB`), que sirven endpoints locales compatibles con OpenAI y Anthropic en el puerto `10100`:[19]

| Variante | Tamaño | KL directa vs. BF16 | Coincidencia Top-1 | EAR |
| --- | --- | --- | --- | --- |
| BF16 original | 59.2 GB | 0 | 100% | 100% |
| Meta `Q4_K` (referencia QAT) | 15.69 GB | 0.09468 | 90.26% | 90.78% |
| Magnitude `IQ3_XXS` (3 bits) | 11.29 GB | 0.06468 | 92.48% | 92.71% |
| Magnitude `IQ2_XXS` (2 bits) | 8.63 GB | 0.13810 | 88.45% | 88.51% |

## Elementos de Meta Muse no confirmados al 21 de diciembre de 2026

Al 21 de diciembre de 2026, siguen sin estar disponibles las evaluaciones independientes de terceros sobre la calidad conversacional en coreano y la latencia de Muse Realtime Voice, así como los benchmarks independientes que verifiquen las métricas de concordancia GGUF autoinformadas por Magnitude.[12][19] Tampoco se han confirmado los volúmenes de transacciones comerciales de la integración con Walmart, las cuotas exactas de suscripción de pago en la UE ni ningún calendario de despliegue en Corea del Sur del agente Muse para consumidores.[3][6][10]

## Preguntas frecuentes

### ¿Qué es Muse Realtime Voice y cuánto cuesta?

Lanzada el 17 de diciembre de 2026, Muse Realtime Voice es la API speech-to-speech por WebSocket de Meta. Admite 11 idiomas (incluido el coreano), más de 200 voces predefinidas y la delegación asíncrona de tareas. El modo Standard cuesta $0.02 por minuto de tiempo de sesión conectada (incluidos los silencios), facturado por segundo; las llamadas delegadas a modelos se facturan por separado. [12][13][14]

### ¿Es compatible el coreano con Muse Realtime Voice?

Sí. La publicación oficial de lanzamiento de Meta y la documentación de la Model API incluyen el coreano entre los 11 idiomas validados, junto con inglés, francés, alemán, español, portugués, italiano, mandarín, japonés, hindi y malayo. [12][13]

### ¿Dónde está disponible el modo Contributor en la plataforma de Meta?

La documentación de precios de Meta especifica que el modo Contributor (que permite entrenar futuros modelos de Meta con contenido del usuario) solo está disponible con una suscripción a Muse Code. [14]

### ¿Cómo se comparan las versiones GGUF de Muse Glimmer 1.5 de Magnitude con el Q4_K de Meta?

Según la ficha del modelo de Magnitude, IQ3_XXS (11.29 GB) es un 28% más pequeño que el Q4_K de Meta (15.69 GB), con una KL directa de 0.06468 y una coincidencia Top-1 de 92.48% frente a BF16 (frente a 0.09468 y 90.26% del Q4_K de Meta). IQ2_XXS ocupa 8.63 GB (88.45% Top-1). Son métricas autoinformadas. [19]

## Frases citables

- Meta lanzó Muse en Estados Unidos el 8 de septiembre de 2026, en el Reino Unido el 23 de noviembre y en la UE (mayores de 18 años) el 7 de diciembre de 2026. [1][2][6][10]
- El 17 de diciembre de 2026, Meta publicó la API speech-to-speech Muse Realtime Voice con 11 idiomas, incluido el coreano, y más de 200 voces predefinidas. [12][13]
- Muse Realtime Voice cuesta $0.02 por minuto de tiempo de sesión conectada (incluidos los silencios), y las llamadas delegadas en el servidor se facturan por separado. [13][14]
- La documentación de precios de Meta indica que el modo Contributor solo está disponible con una suscripción a Muse Code. [14]
- Muse Glimmer 1.5 30B es un transformador causal denso de 29.6B parámetros bajo Apache 2.0, con 52 capas, GQA 16:1, contexto de más de 1M y soporte nativo de visión y vídeo. [17]
- El README de Magnitude informa de IQ3_XXS (11.29 GB, 92.48% Top-1) e IQ2_XXS (8.63 GB, 88.45% Top-1), junto con los archivos DFlash-2 de 1.88 GB y ViT-G/14 de 1.66 GB. [19]
- Al 21 de diciembre de 2026, siguen sin estar disponibles las evaluaciones independientes de la calidad de voz en coreano ni las verificaciones independientes de las métricas GGUF de Magnitude. [12][19]

## Cronología

- 2026-09-08: Meta presenta Muse como agente de IA personal en Estados Unidos. [1][7]
- 2026-11-23: Meta despliega Muse en el Reino Unido. [2]
- 2026-11-24: Walmart anuncia la integración de compras del Black Friday mediante Walmart Agent Gateway. [3][4]
- 2026-12-07: Meta lanza Muse en la Unión Europea para mayores de 18 años. [6][10]
- 2026-12-17: Meta presenta la API speech-to-speech Muse Realtime Voice ($0.02/min, 11 idiomas, incluido el coreano). [12][13][14]

## Fuentes

1. Introducing Muse: The World's First Personal AI Agent Built for Everyone. Meta Newsroom. publicado 2026-09-08. https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/ (consultado 2026-12-08; tier 3: official site)
2. Introducing Muse in the UK: A Personal AI Agent You Control. Meta Newsroom. publicado 2026-11-23. https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/ (consultado 2026-12-08; tier 3: official site)
3. Walmart's Black Friday Deals Continue. Meta's Muse Can Now Shop Them, Too.. Walmart Corporate News. publicado 2026-11-24. https://corporate.walmart.com/news/2026/11/black-friday-deals-with-meta-muse (consultado 2026-12-08; tier 3: official site)
4. Walmart teams up with Meta to bring Black Friday deals to AI agent Muse. TechCrunch. publicado 2026-11-24. https://techcrunch.com/2026/11/24/walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse/ (consultado 2026-12-08; tier 2: academic or news)
5. Gopuff Joins Walmart In Letting Meta's Muse AI Agent Shop For Customers. The Shelby Report. publicado 2026-11-24. https://theshelbyreport.com/2026/11/24/gopuff-joins-walmart-in-letting-metas-muse-ai-agent-shop-for-customers/ (consultado 2026-12-08; tier 2: academic or news)
6. Meet Muse: Your Personal AI Agent, Now in the EU. Meta Newsroom. publicado 2026-12-07. https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/ (consultado 2026-12-08; tier 3: official site)
7. How We Designed Muse. Meta (Muse Blog). publicado 2026-09-08. https://muse.ai/blog/how-we-designed-muse (consultado 2026-12-08; tier 3: official site)
8. Muse Is Rolling Out to More People Around the World: Muse Does the Work. You Stay in Control.. Meta Newsroom. publicado 2026-11-24. https://about.fb.com/news/2026/11/muse-is-rolling-out-to-more-people-around-the-world-muse-does-the-work-you-stay-in-control/ (consultado 2026-12-08; tier 3: official site)
9. How We Built Safety Into Muse. Meta (Muse Blog). publicado 2026-09-08. https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse (consultado 2026-12-08; tier 3: official site)
10. Meta launches Muse AI agent in EU. Reuters (via Euronext). publicado 2026-12-07. https://live.euronext.com/en/financial-news/meta-launches-muse-ai-agent-eu (consultado 2026-12-08; tier 2: academic or news)
11. Llega a Espana Muse: el agente personal de IA que tu controlas. Meta Newsroom Spain. publicado 2026-12-07. https://about.fb.com/es/news/2026/12/llega-a-espana-muse-el-agente-personal-de-ia-que-tu-controlas/ (consultado 2026-12-08; tier 3: official site)
12. Introducing Muse Realtime Voice. Meta AI Research. publicado 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (consultado 2026-12-21; tier 3: official site)
13. Speech to speech with Muse Realtime Voice - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/muse-realtime-voice (consultado 2026-12-21; tier 3: official site)
14. Pricing and rate limits - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/pricing-rate-limits (consultado 2026-12-21; tier 3: official site)
15. Build voice agents with LiveKit and Pipecat - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/cookbook/livekit-and-pipecat (consultado 2026-12-21; tier 3: official site)
16. meta-models/Muse-Glimmer-1.5-30B Model Card. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (consultado 2026-12-21; tier 3: official site)
17. meta-models/Muse-Glimmer-1.5-30B README. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/README.md (consultado 2026-12-21; tier 3: official site)
18. magnitudedev/Muse-Glimmer-1.5-30B-GGUF Model Card. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF (consultado 2026-12-21; tier 2: academic or news)
19. magnitudedev/Muse-Glimmer-1.5-30B-GGUF README. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF/raw/main/README.md (consultado 2026-12-21; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Meta Muse." Versión 35a79b9f, 2026-12-21. https://mimirwiki.com/es/wiki/meta-muse
---

Canonical page: [https://mimirwiki.com/es/wiki/meta-muse](https://mimirwiki.com/es/wiki/meta-muse)
