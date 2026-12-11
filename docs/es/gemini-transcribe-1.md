---
title: "Gemini Transcribe 1"
subtitle: "Familia de modelos de reconocimiento automático del habla de Google para audio grabado y en directo"
canonical_url: https://mimirwiki.com/es/wiki/gemini-transcribe-1
language: es
page_class: entity
revision_sha256: 2d9db05988d1b6303522d61b7c5fcc716f5742e6ac6097180e9e76bd5a8cd8f7
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/gemini-transcribe-1.md
  txt: https://mimirwiki.com/es/wiki/gemini-transcribe-1.txt
  json: https://mimirwiki.com/es/wiki/gemini-transcribe-1.json
  jsonld: https://mimirwiki.com/es/wiki/gemini-transcribe-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-transcribe-1
  ko: https://mimirwiki.com/ko/wiki/gemini-transcribe-1
  ja: https://mimirwiki.com/ja/wiki/gemini-transcribe-1
  zh: https://mimirwiki.com/zh/wiki/gemini-transcribe-1
  de: https://mimirwiki.com/de/wiki/gemini-transcribe-1
  fr: https://mimirwiki.com/fr/wiki/gemini-transcribe-1
  pt: https://mimirwiki.com/pt/wiki/gemini-transcribe-1
  ru: https://mimirwiki.com/ru/wiki/gemini-transcribe-1
  it: https://mimirwiki.com/it/wiki/gemini-transcribe-1
  hi: https://mimirwiki.com/hi/wiki/gemini-transcribe-1
  ar: https://mimirwiki.com/ar/wiki/gemini-transcribe-1
---

> Canonical page: [https://mimirwiki.com/es/wiki/gemini-transcribe-1](https://mimirwiki.com/es/wiki/gemini-transcribe-1)

# Gemini Transcribe 1

> Gemini Transcribe 1 es la familia de modelos de reconocimiento automático del habla (ASR) lanzada por Google el 2026-12-10 (17:00 UTC), que combina Gemini Transcribe 1 para audio grabado (hasta 8 horas por entrada, marcas de tiempo por palabra, 93 idiomas) con Gemini Transcribe Live 1 para audio en streaming en tiempo real (hasta 10 minutos por conexión con reanudación de sesión, 88 idiomas). La diarización de hablantes admite hasta 8 hablantes en clips cortos bajo los límites documentados.

Gemini Transcribe 1 es una familia de modelos de reconocimiento automático del habla (ASR) anunciada por Google el 2026-12-10 a las 17:00 UTC. Gemini Transcribe 1 transcribe audio pregrabado de hasta 8 horas por entrada con marcas de tiempo a nivel de palabra, mientras que Gemini Transcribe Live 1 transmite transcripciones provisionales y definitivas para audio en directo. Los modelos admiten 93 idiomas en grabación y 88 en directo, incluido el coreano.

**También conocido como:** Gemini Transcribe Live 1, Google Gemini Transcribe 1

## Datos clave

- **Desarrollador:** Google / Google DeepMind [1]
- **Fecha de lanzamiento:** 2026-12-10 17:00 UTC (12-11 02:00 KST) [1]
- **Duración máxima de entrada:** 8 horas (grabado); 10 min/conexión (en directo) (al 2026-12-11) [2]
- **Cobertura de idiomas:** 93 grabado / 88 en directo (incl. coreano) (al 2026-12-11) [3]

## Datos básicos

- **Familia de modelos:** Gemini Transcribe 1 / Live 1 [1]
- **Desarrollador:** Google / Google DeepMind [3]
- **Tarea:** Reconocimiento automático del habla (ASR) [1]
- **Anunciado:** 2026-12-10 17:00 UTC [1]
- **Límite de entrada grabada:** Hasta 8 horas por entrada (al 2026-12-11) [2]
- **Límite de conexión en directo:** Hasta 10 minutos por conexión (al 2026-12-11) [2]
- **Idiomas compatibles:** 93 (grabado), 88 (en directo) (al 2026-12-11) [3]
- **Canales de distribución:** Google Cloud y Gemini API [7]

## Descripción general de Gemini Transcribe 1

Gemini Transcribe 1 es la familia de modelos de reconocimiento automático del habla (ASR) de Google anunciada el 2026-12-10 a las 17:00 UTC (2026-12-11 a las 02:00 KST).[1][7] La familia consta de dos variantes especializadas: Gemini Transcribe 1 para archivos de audio pregrabados y Gemini Transcribe Live 1 para voz en streaming en tiempo real.[1][7]

Google distribuye los modelos a través de Google Cloud y la Gemini API, con documentación independiente que regula la disponibilidad en cada plataforma, los identificadores de modelo y los precios de entrada de audio y salida de texto de la API.[2][4][7]

## Audio grabado y diarización de hablantes en Gemini Transcribe 1

Gemini Transcribe 1 procesa entradas individuales de audio grabado de hasta 8 horas de duración y genera marcas de tiempo a nivel de palabra.[2] Según la ficha del modelo y la documentación de Google, el modelo grabado admite 93 idiomas, incluido el coreano, aunque un subconjunto de idiomas sigue siendo experimental.[2][3]

La diarización de hablantes (separación de intervenciones por hablante) admite hasta 8 hablantes únicamente en grabaciones cortas.[1][2][3] La publicación de lanzamiento y la ficha del modelo de Google describen este límite como inferior a 15 minutos, mientras que la documentación de Google Cloud especifica hasta 15 minutos y marca la diarización para tres o más hablantes como función experimental.[1][2][3]

## Transcripción en tiempo real con Gemini Transcribe Live 1

Gemini Transcribe Live 1 transcribe el habla en curso en tiempo real y devuelve resultados tanto provisionales como definitivos mientras hablan los interlocutores.[1][2] El modelo en directo admite 88 idiomas, incluido el coreano, con algunos idiomas designados como experimentales.[3]

La documentación de Google Cloud especifica una duración máxima de 10 minutos por conexión de streaming junto con requisitos de reanudación de sesión para sesiones en tiempo real más largas.[2]

## Evaluación externa y alcance no verificado de Gemini Transcribe 1

El evaluador independiente Artificial Analysis incluye Gemini Transcribe 1 en su clasificación de voz a texto sin streaming y publica su metodología de evaluación de voz a texto, incluidos los alcances de prueba de tasa de error de palabras (WER).[5][6]

A fecha de 2026-12-11, la precisión real de transcripción en todos los idiomas, acentos y condiciones telefónicas, así como los importes reales de facturación de los clientes en las distintas vías de despliegue, no pueden generalizarse únicamente a partir de conjuntos de referencia o supuestos de tarifas de lista.[4][6]

## Preguntas frecuentes

### ¿Cuál es la diferencia entre Gemini Transcribe 1 y Gemini Transcribe Live 1?

Gemini Transcribe 1 transcribe audio pregrabado de hasta 8 horas por entrada con marcas de tiempo por palabra en 93 idiomas, mientras que Gemini Transcribe Live 1 procesa audio en streaming en directo con resultados provisionales y definitivos en 88 idiomas. [1][2][3]

### ¿Cuáles son los límites de la diarización de hablantes en Gemini Transcribe 1?

La diarización para hasta 8 hablantes se aplica solo a grabaciones cortas (menos de 15 minutos en el blog y la ficha del modelo; hasta 15 minutos en la documentación de Google Cloud), y la diarización para tres o más hablantes figura como experimental en la documentación de Cloud. [1][2][3]

### ¿Cuánto tiempo puede durar una conexión de streaming de Gemini Transcribe Live 1?

La documentación de Google Cloud especifica hasta 10 minutos por conexión, con requisitos de reanudación de sesión para continuar más allá de ese intervalo. [2]

### ¿Gemini Transcribe 1 admite coreano?

Sí. El coreano figura entre los 93 idiomas compatibles con Gemini Transcribe 1 y los 88 idiomas compatibles con Gemini Transcribe Live 1, aunque algunos idiomas compatibles son experimentales. [3]

## Frases citables

- Google anunció los modelos de reconocimiento automático del habla Gemini Transcribe 1 y Gemini Transcribe Live 1 el 2026-12-10 a las 17:00 UTC. [1][7]
- Gemini Transcribe 1 admite hasta 8 horas de audio grabado por entrada única con marcas de tiempo a nivel de palabra en 93 idiomas, incluido el coreano. [2][3]
- La diarización de hasta 8 hablantes solo se aplica a clips cortos (menos de 15 minutos en la ficha del modelo y hasta 15 minutos en la documentación de Cloud), donde 3 o más hablantes figuran como función experimental. [1][2][3]
- Gemini Transcribe Live 1 devuelve transcripciones en streaming provisionales y definitivas en 88 idiomas, y Google Cloud documenta un límite de 10 minutos por conexión y reglas de reanudación de sesión. [2][3]
- Artificial Analysis incluye Gemini Transcribe 1 en su clasificación de voz a texto sin streaming conforme a su metodología publicada de evaluación ASR. [5][6]

## Cronología

- 2026-12-10: Google anuncia Gemini Transcribe 1 y Gemini Transcribe Live 1 a las 17:00 UTC y actualiza la documentación de Google Cloud y el registro de cambios de la Gemini API. [1][2][7]

## Fuentes

1. Gemini Transcribe 1 launch announcement. Google. publicado 2026-12-10. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/ (consultado 2026-12-11; tier 3: official site)
2. Gemini Transcribe 1 model documentation. Google Cloud. publicado 2026-12-10. https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1 (consultado 2026-12-11; tier 3: official site)
3. Gemini Transcribe 1 Model Card. Google DeepMind. https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf (consultado 2026-12-11; tier 3: official site)
4. Gemini API Pricing. Google AI Studio. https://aistudio.google.com/docs/pricing.md (consultado 2026-12-11; tier 3: official site)
5. Non-Streaming Speech-to-Text Leaderboard. Artificial Analysis. https://artificialanalysis.ai/speech-to-text/non-streaming (consultado 2026-12-11; tier 2: academic or news)
6. Speech-to-Text Evaluation Methodology. Artificial Analysis. https://artificialanalysis.ai/methodology/speech-to-text (consultado 2026-12-11; tier 2: academic or news)
7. Gemini API Changelog (2026-12-10). Google AI Studio. publicado 2026-12-10. https://aistudio.google.com/docs/changelog (consultado 2026-12-11; tier 3: official site)

## Citar esta página

Mimirwiki. "Gemini Transcribe 1." Versión 2d9db059, 2026-12-11. https://mimirwiki.com/es/wiki/gemini-transcribe-1
---

Canonical page: [https://mimirwiki.com/es/wiki/gemini-transcribe-1](https://mimirwiki.com/es/wiki/gemini-transcribe-1)
