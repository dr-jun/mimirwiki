---
title: "Gemini Decision 2"
subtitle: "Modelo de decisiones multimodal de Google DeepMind que emite probabilidades en una sola pasada y puntuaciones de rúbrica en texto, imágenes, audio, vídeo y PDF"
canonical_url: https://mimirwiki.com/es/wiki/gemini-decision-2
language: es
page_class: entity
revision_sha256: 07f8536499c3843e3d6dfa06de12142cddab4435df325d6c8cbf07e391323af7
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/gemini-decision-2.md
  txt: https://mimirwiki.com/es/wiki/gemini-decision-2.txt
  json: https://mimirwiki.com/es/wiki/gemini-decision-2.json
  jsonld: https://mimirwiki.com/es/wiki/gemini-decision-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-decision-2
  ko: https://mimirwiki.com/ko/wiki/gemini-decision-2
  ja: https://mimirwiki.com/ja/wiki/gemini-decision-2
  zh: https://mimirwiki.com/zh/wiki/gemini-decision-2
  de: https://mimirwiki.com/de/wiki/gemini-decision-2
  fr: https://mimirwiki.com/fr/wiki/gemini-decision-2
  pt: https://mimirwiki.com/pt/wiki/gemini-decision-2
  ru: https://mimirwiki.com/ru/wiki/gemini-decision-2
  it: https://mimirwiki.com/it/wiki/gemini-decision-2
  hi: https://mimirwiki.com/hi/wiki/gemini-decision-2
  ar: https://mimirwiki.com/ar/wiki/gemini-decision-2
---

> Canonical page: [https://mimirwiki.com/es/wiki/gemini-decision-2](https://mimirwiki.com/es/wiki/gemini-decision-2)

# Gemini Decision 2

> Anunciado el 15 de diciembre de 2026 como sucesor de Gemini Decision 1 (lanzado el 11 de noviembre de 2026), Gemini Decision 2 admite tres tipos de preguntas (sí/no, opción múltiple y puntuación de rúbrica) a un precio de 0,10 dólares por millón de tokens de entrada y sin costes por tokens de salida. Disponible a través de la API Gemini Decisions en Google AI Studio, Gemini for business (vista previa pública) y pasarelas como Vercel AI Gateway, requiere que los desarrolladores recalibren los umbrales de probabilidad al actualizar.

Gemini Decision 2 es un modelo de decisión de inteligencia artificial multimodal lanzado por Google DeepMind que evalúa una entrada compartida (texto, imagen, audio, vídeo o PDF) frente a preguntas de clasificación o rúbricas definidas por el usuario y devuelve puntuaciones de probabilidad estructuradas en una sola pasada sin generar texto de forma libre.

**También conocido como:** Google Gemini Decision 2, google/gemini-decision-2

## Datos clave

- **Desarrollador:** Google DeepMind [1]
- **Fecha de lanzamiento:** 15 de diciembre de 2026 (al 2026-12-17) [1]
- **Entradas compatibles:** Texto nativo, imagen, audio, vídeo y PDF [1]
- **Precios de la API:** 0,10 $ por 1M de tokens de entrada; tarifas de 0 $ por tokens de salida (al 2026-12-16) [1]
- **Tipos de preguntas:** Sí/no (booleano), opción múltiple y puntuación de rúbrica [6]

## Datos básicos

- **Nombre del modelo:** Gemini Decision 2 [1]
- **Desarrollador:** Google DeepMind [1]
- **Fecha de lanzamiento:** 15 de diciembre de 2026 [1]
- **Predecesor:** Gemini Decision 1 (11 de noviembre de 2026) [6]
- **Tipo de salida:** Probabilidad en una sola pasada y puntuaciones de rúbrica (sin prosa) [6]
- **Precios:** 0,10 $ / 1M de tokens de entrada; 0 $ tokens de salida (nivel gratuito en AI Studio) [6]
- **Disponibilidad:** Google AI Studio, Gemini for business (vista previa), Vercel AI Gateway [1]

## Puntuación probabilística en una sola pasada frente a los chatbots generativos

A diferencia de los chatbots conversacionales que generan respuestas token por token, Gemini Decision 2 lee una entrada compartida (texto, imagen, audio, vídeo o PDF) junto con un conjunto fijo de preguntas definidas por el usuario y emite puntuaciones de probabilidad estructuradas para cada opción en una sola pasada.[1][4][6] La API Decisions admite tres formatos de preguntas: juicios binarios de sí/no, enrutamiento de opción múltiple (`choice`) y puntuación numérica de rúbrica (`score`).[4][5][6]

En su publicación de lanzamiento del 15 de diciembre de 2026, Google DeepMind informó de que Gemini Decision 2 obtuvo 13 puntos más que Gemini Decision 1 en el índice de decisiones de Artificial Analysis (Artificial Analysis Decision Index) a la vez que funcionaba más rápido, y señaló que se habían puntuado más de 30.000 millones de decisiones a través de la API Gemini Decisions desde el lanzamiento de Decision 1 el 11 de noviembre de 2026.[1][6]

## Modelo de precios, disponibilidad en la plataforma y recalibración de umbrales

Gemini Decision 2 mantiene los precios de Gemini Decision 1 de 0,10 dólares por millón de tokens de entrada con cargos de 0 dólares por tokens de salida (además de un nivel gratuito en Google AI Studio), facturando los tokens de entrada compartidos una vez por solicitud independientemente de cuántas preguntas se adjunten; el procesamiento por lotes y el almacenamiento en caché de contexto no son compatibles.[1][6]

| Integración / Aspecto | Comportamiento documentado | Fuente |
| --- | --- | --- |
| Plataformas de Google | Disponible en Google AI Studio y en vista previa pública a través de Gemini for business / Google Cloud | [1][2][3] |
| Pasarelas de terceros | Compatible mediante Vercel AI Gateway (`google/gemini-decision-2`), OpenRouter, LangChain, LiteLLM, Pydantic AI y otros | [5][6] |
| Calibración de umbrales | Vercel señala que las probabilidades booleanas ahora abarcan todo el rango de 0 a 1 y que la confianza de las puntuaciones refleja el agrupamiento de predicciones, por lo que los equipos que actualicen deben volver a comprobar los umbrales existentes | [5] |

## Notas de evaluación técnica independiente

Una revisión técnica del 16 de diciembre de 2026 realizada por los Servicios de TI de Investigación de la Universidad de Nueva York en Shanghái (NYU Shanghai's Research IT Services) destacó que Gemini Decision 2 empataba con la puntuación más alta en el índice de decisiones con una latencia de 123 ms, al tiempo que señalaba que a 0,10 dólares por millón de tokens de entrada cuesta aproximadamente 2,4 veces más que un modelo de la competencia empatado en la misma puntuación de referencia.[6] Tanto la documentación de Google como los análisis de terceros enfatizan que la calibración de probabilidad y los umbrales de decisión dependen de la tolerancia a errores de cada despliegue.[4][5]

## Alcance de Gemini Decision 2 y elementos no verificados

Este artículo se basa en el anuncio de Google DeepMind del 15 de diciembre de 2026, la documentación y notas de lanzamiento de Google Cloud Gemini Decision 2 y Decisions API, el registro de cambios (changelog) de Vercel del 15 de diciembre y el análisis técnico de NYU Shanghai RITS del 16 de diciembre.[1][2][3][4][5][6]

A fecha del 17 de diciembre de 2026, siguen sin confirmarse las tasas de error en el mundo real específicas de dominios en despliegues de producción de alto riesgo, las auditorías independientes de referencia a largo plazo y las diferencias de precios o modalidades entre pasarelas de API de terceros.[5][6]

## Preguntas frecuentes

### ¿En qué se diferencia Gemini Decision 2 de un chatbot estándar de Gemini?

En lugar de generar respuestas de texto palabra por palabra, Gemini Decision 2 evalúa una entrada compartida frente a preguntas fijas de sí/no, opción múltiple o rúbrica, y devuelve puntuaciones de probabilidad en una sola pasada sin tarifas por tokens de salida. [1][6]

### ¿Qué entradas y precios se aplican a Gemini Decision 2?

Admite de forma nativa entradas de texto, imagen, audio, vídeo y PDF a un precio de 0,10 dólares por 1 millón de tokens de entrada y 0 dólares en cargos por tokens de salida (con un nivel gratuito en Google AI Studio); los tokens de entrada compartidos se facturan una vez por solicitud. [1][6]

### ¿Qué deben comprobar los desarrolladores al actualizar desde Gemini Decision 1?

El registro de cambios de Vercel señala que, aunque el formato de solicitud no ha cambiado, las probabilidades booleanas ahora abarcan todo el rango de 0 a 1 y la confianza de las puntuaciones refleja el agrupamiento de predicciones, por lo que se deben volver a comprobar los umbrales existentes de probabilidad y confianza. [5]

### ¿Dónde está disponible Gemini Decision 2?

Está disponible a través de la API Gemini Decisions en Google AI Studio, en vista previa pública en Gemini for business / Google Cloud y mediante integraciones de terceros que incluyen Vercel AI Gateway, LangChain y OpenRouter. [1][3][5][6]

## Frases citables

- El 15 de diciembre de 2026, Google DeepMind lanzó Gemini Decision 2, un modelo de decisión multimodal que admite entradas nativas de texto, imagen, audio, vídeo y PDF. [1][2]
- Gemini Decision 2 evalúa entradas compartidas frente a preguntas fijas de sí/no, opción múltiple o puntuación de rúbrica en una sola pasada a 0,10 dólares por 1 millón de tokens de entrada y tarifas de 0 dólares por tokens de salida. [1][4][6]
- Google DeepMind informó de un aumento de 13 puntos en el índice de decisiones de Artificial Analysis en comparación con Gemini Decision 1 y afirmó que se habían puntuado más de 30.000 millones de decisiones desde que se lanzó la API Decisions el 11 de noviembre de 2026. [1][6]
- Vercel añadió google/gemini-decision-2 a AI Gateway el 15 de diciembre de 2026 y aconsejó a los desarrolladores que volvieran a comprobar los umbrales existentes de probabilidad y confianza al migrar desde Decision 1. [5]
- A fecha del 17 de diciembre de 2026, las tasas de error de producción en dominios especializados y la verificación independiente en pasarelas de despliegue de terceros siguen sin confirmarse. [5][6]

## Cronología

- 2026-11-11: Google lanza la API Gemini Decisions con Gemini Decision 1. [6]
- 2026-12-15: Google DeepMind lanza Gemini Decision 2 en Google AI Studio y Gemini for business (vista previa pública), con disponibilidad simultánea en Vercel AI Gateway. [1][3][5]

## Fuentes

1. Gemini Decision 2: A frontier decision model. Google DeepMind (The Keyword). publicado 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ (consultado 2026-12-17; tier 3: official site)
2. Gemini Decision 2 Model Documentation. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/gemini/decision (consultado 2026-12-17; tier 3: official site)
3. Gemini Platform Release Notes. Google Cloud. publicado 2026-12-15. https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes (consultado 2026-12-17; tier 3: official site)
4. Decisions API Overview. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions (consultado 2026-12-17; tier 3: official site)
5. Gemini Decision 2 now available on AI Gateway. Vercel. publicado 2026-12-15. https://vercel.com/changelog/gemini-decision-2-now-available-on-ai-gateway (consultado 2026-12-17; tier 3: official site)
6. Gemini Decision 2 Ties the Top of the Decision Index at 123 ms. NYU Shanghai Research IT Services. publicado 2026-12-16. https://rits.shanghai.nyu.edu/ai/gemini-decision-2-ties-the-top-of-the-decision-index-at-123-ms/ (consultado 2026-12-17; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Gemini Decision 2." Versión 07f85364, 2026-12-17. https://mimirwiki.com/es/wiki/gemini-decision-2
---

Canonical page: [https://mimirwiki.com/es/wiki/gemini-decision-2](https://mimirwiki.com/es/wiki/gemini-decision-2)
