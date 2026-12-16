---
title: "Lyria 4"
subtitle: "Modelo generativo de música de Google DeepMind para planificar, crear y editar pistas a partir de entradas de texto y audio"
canonical_url: https://mimirwiki.com/es/wiki/lyria-4
language: es
page_class: entity
revision_sha256: f0e39beb89632f22851ab452eea781cc038f49adb9dc99acab4c1a1b0cab9322
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/lyria-4.md
  txt: https://mimirwiki.com/es/wiki/lyria-4.txt
  json: https://mimirwiki.com/es/wiki/lyria-4.json
  jsonld: https://mimirwiki.com/es/wiki/lyria-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/lyria-4
  ko: https://mimirwiki.com/ko/wiki/lyria-4
  ja: https://mimirwiki.com/ja/wiki/lyria-4
  zh: https://mimirwiki.com/zh/wiki/lyria-4
  de: https://mimirwiki.com/de/wiki/lyria-4
  fr: https://mimirwiki.com/fr/wiki/lyria-4
  pt: https://mimirwiki.com/pt/wiki/lyria-4
  ru: https://mimirwiki.com/ru/wiki/lyria-4
  it: https://mimirwiki.com/it/wiki/lyria-4
  hi: https://mimirwiki.com/hi/wiki/lyria-4
  ar: https://mimirwiki.com/ar/wiki/lyria-4
---

> Canonical page: [https://mimirwiki.com/es/wiki/lyria-4](https://mimirwiki.com/es/wiki/lyria-4)

# Lyria 4

> Anunciado el 15 de diciembre de 2026 como sucesor de Lyria 3.5, Lyria 4 permite generar y editar pistas de audio de entre 45 segundos y aproximadamente 5 minutos (con una duración predeterminada de salida de hasta 3 minutos) e incorpora la marca de agua SynthID de Google. Su despliegue comenzó en Google Flow Music, la API de Gemini, Google AI Studio, la aplicación Gemini para suscriptores elegibles de Google AI Ultra y Gemini for Business en vista previa privada.

Lyria 4 es un modelo generativo de música desarrollado por Google DeepMind que crea y edita pistas musicales a partir de indicaciones de texto y entradas de audio. A diferencia de los generadores de clips en un solo paso, traza primero una estructura organizada de la canción antes de la síntesis, de modo que los usuarios pueden modificar secciones concretas o pistas instrumentales (stems) sin volver a generar la pieza completa.

**También conocido como:** Google DeepMind Lyria 4, Google Lyria 4

## Datos clave

- **Desarrollador:** Google DeepMind (entrenado en TPU con JAX y ML Pathways) [2]
- **Fecha de lanzamiento:** 15 de diciembre de 2026 (al 2026-12-16) [1]
- **Duración de la pista:** De 45 segundos a ~5 minutos (predeterminado hasta 3 minutos) (al 2026-12-16) [2]
- **Entradas admitidas:** Solo texto y audio (sin entrada de imagen ni video) [2]
- **Marca de agua:** SynthID integrada en el audio generado [2]

## Datos básicos

- **Nombre del modelo:** Lyria 4 [1]
- **Desarrollador:** Google DeepMind [1]
- **Fecha de anuncio:** 15 de diciembre de 2026 [1]
- **Predecesor:** Lyria 3.5 (julio de 2026) [2]
- **Modalidades de entrada:** Texto y audio (melodías tarareadas, voces, riffs) [2]
- **Duración de salida:** De 45 segundos a ~5 minutos (predeterminado hasta 3 minutos) [2]
- **Canales de distribución:** Google Flow Music, API de Gemini, AI Studio, app de Gemini [2]

## Planificación de canciones, entrada de audio y edición dirigida en Lyria 4

Google DeepMind presentó Lyria 4 el 15 de diciembre de 2026 como un cambio desde la generación musical en un solo intento hacia la coproducción iterativa de estudio.[1][4] Antes de sintetizar audio, Lyria 4 elabora un esquema estructurado de la canción con marcas de tiempo que abarca introducción, subida, estrofa, estribillo, puente y cierre, junto con el tempo (BPM), la instrumentación, el estilo y la letra.[1][5]

Dado que la generación se apoya en esa estructura, los usuarios pueden subir sus propias melodías tarareadas, tomas vocales, bucles de batería o riffs de instrumentos y construir arreglos completos alrededor de ellos.[1][3][5][6] Lyria 4 también admite relleno selectivo por secciones (inpainting), generación e intercambio de stems (como sustituir batería, bajo, teclados o voces) y traducción de letras entre idiomas o adaptación de género sin regenerar toda la pista.[1][3][6]

## Especificaciones de la ficha del modelo, pila de entrenamiento y controles de seguridad

Según la ficha técnica oficial (Model Card) de Lyria 4 de Google DeepMind, el modelo fue entrenado en unidades de procesamiento tensorial (TPU) de Google mediante JAX y ML Pathways.[2] En evaluaciones internas humanas y automatizadas frente a Lyria 3.5, DeepMind informó mejoras en preferencia general, fidelidad de audio y coherencia, junto con menos alucinaciones vocales y errores de pronunciación.[2]

| Especificación | Detalle de la ficha oficial del modelo | Fuente |
| --- | --- | --- |
| Duración de la pista | De 45 segundos a aproximadamente 5 minutos (salida predeterminada de hasta 3 minutos) | [2] |
| Modalidades de entrada | Solo texto y audio (actualmente no admite imagen ni video) | [2] |
| Política de carga de voces | La carga de voz humana puede estar restringida según la región y normas de seguridad, incluidas restricciones para voces de menores | [2] |
| Procedencia | Marca de agua SynthID para la identificación de audio generado | [2] |

## Despliegue en Google Flow Music, Gemini y APIs para desarrolladores

En su lanzamiento el 15 de diciembre de 2026, Google comenzó a desplegar Lyria 4 en cinco canales: Google Flow Music (acompañado de un rediseño del producto), la API de Gemini, Google AI Studio, la aplicación Gemini para suscriptores elegibles de Google AI Ultra y Gemini for Business en vista previa privada mediante API.[1][2][3][5] La cobertura independiente de 9to5Google y Android Authority destacó el ritmo acelerado tras Lyria 3 Pro en marzo de 2026 y Lyria 3.5 en julio de 2026, señalando la creación basada en audio y la edición por stems como los principales cambios.[5][6]

## Alcance de Lyria 4 y elementos sin confirmar

Este artículo se basa en el anuncio de Google DeepMind del 15 de diciembre de 2026, la ficha oficial del modelo Lyria 4, la descripción general del producto, el anuncio de Google Labs sobre Flow Music y los reportes independientes de 9to5Google y Android Authority.[1][2][3][4][5][6]

Al 16 de diciembre de 2026, siguen sin confirmarse la cobertura regional exacta por cada producto de Google, las pruebas independientes de escucha a ciegas realizadas por terceros y las tasas reales de éxito al editar secciones o stems.[1][2]

## Preguntas frecuentes

### ¿Qué duración pueden tener las canciones generadas por Lyria 4?

Según la ficha del modelo de Google DeepMind, Lyria 4 admite la generación y edición de pistas de entre 45 segundos y aproximadamente 5 minutos de duración, con una salida predeterminada de hasta 3 minutos. [2][5]

### ¿En qué se diferencia Lyria 4 de las versiones anteriores de Lyria?

Lyria 4 planifica un esquema de canción con marcas de tiempo antes de generar el audio, acepta grabaciones de audio del usuario como melodías tarareadas o riffs, y permite el relleno dirigido por secciones y el reemplazo de stems instrumentales sin regenerar toda la canción. [1][5][6]

### ¿Dónde está disponible Lyria 4?

En su lanzamiento del 15 de diciembre de 2026, Lyria 4 se desplegó en Google Flow Music, la API de Gemini, Google AI Studio, la aplicación Gemini para suscriptores elegibles de Google AI Ultra y Gemini for Business en vista previa privada. [1][2][3]

### ¿Qué restricciones de entrada y seguridad se aplican a Lyria 4?

Lyria 4 acepta únicamente entradas de texto y audio (no imagen ni video), incorpora la marca de agua SynthID y restringe la carga de voces humanas según la región y las políticas de seguridad, incluida la protección frente a voces de menores. [2]

## Frases citables

- El 15 de diciembre de 2026, Google DeepMind anunció Lyria 4, un modelo de generación y coproducción musical que planifica una estructura de canción antes de sintetizar el audio. [1][5]
- La ficha del modelo de Google DeepMind indica que Lyria 4 genera y edita pistas de audio de entre 45 segundos y aproximadamente 5 minutos, con una duración predeterminada de salida de hasta 3 minutos. [2]
- Lyria 4 admite entradas de audio de referencia como melodías tarareadas o grabaciones vocales, edición dirigida de secciones (inpainting), reemplazo de stems y traducción de letras entre idiomas sin regenerar la pista completa. [1][3][6]
- Lyria 4 fue entrenado en TPU de Google con JAX y ML Pathways, incorpora marcas de agua SynthID y acepta únicamente entradas de texto y audio. [2]
- En su lanzamiento, Lyria 4 comenzó a desplegarse en Google Flow Music, la API de Gemini, Google AI Studio, la aplicación Gemini para suscriptores elegibles de Google AI Ultra y Gemini for Business en vista previa privada. [1][2][3]

## Cronología

- 2026-07: Google lanza Lyria 3.5 en Google Flow Music como predecesor de Lyria 4. [5][6]
- 2026-12-15: Google DeepMind y Google Labs publican Lyria 4 con planificación de canciones, entrada de audio y edición por stems en Flow Music, la API de Gemini, AI Studio y la aplicación Gemini. [1][2][3][5][6]

## Fuentes

1. Lyria 4: Evolving music generation into co-production. Google DeepMind (The Keyword). publicado 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/ (consultado 2026-12-16; tier 3: official site)
2. Lyria 4 - Model Card. Google DeepMind. publicado 2026-12-15. https://deepmind.google/models/model-cards/lyria-4/ (consultado 2026-12-16; tier 3: official site)
3. Introducing Lyria 4 in Google Flow Music. Google Labs (The Keyword). publicado 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/ (consultado 2026-12-16; tier 3: official site)
4. Lyria 4. Google DeepMind. https://deepmind.google/models/lyria/ (consultado 2026-12-16; tier 3: official site)
5. Lyria 4 lets you start songs with hummed melody, vocal sample as Google Flow Music gets redesign. 9to5Google. publicado 2026-12-15. https://9to5google.com/2026/12/15/lyria-4-music/ (consultado 2026-12-16; tier 2: academic or news)
6. Google's new Lyria 4 lets you turn an audio sample into a full song. Android Authority. publicado 2026-12-15. https://www.androidauthority.com/google-lyria-4-released-flow-music-3746731/ (consultado 2026-12-16; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Lyria 4." Versión f0e39beb, 2026-12-16. https://mimirwiki.com/es/wiki/lyria-4
---

Canonical page: [https://mimirwiki.com/es/wiki/lyria-4](https://mimirwiki.com/es/wiki/lyria-4)
