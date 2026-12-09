---
title: "MedGemma 2"
subtitle: "Familia de modelos fundacionales multimodales de IA para la salud con pesos abiertos, lanzada por Google en diciembre de 2026"
canonical_url: https://mimirwiki.com/es/wiki/medgemma-2
language: es
page_class: entity
revision_sha256: bfb9bdee5d092e2799d59e193476fafeae6da1db1dc9f255b6cc465cce6bf41f
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/medgemma-2.md
  txt: https://mimirwiki.com/es/wiki/medgemma-2.txt
  json: https://mimirwiki.com/es/wiki/medgemma-2.json
  jsonld: https://mimirwiki.com/es/wiki/medgemma-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/medgemma-2
  ko: https://mimirwiki.com/ko/wiki/medgemma-2
  ja: https://mimirwiki.com/ja/wiki/medgemma-2
  zh: https://mimirwiki.com/zh/wiki/medgemma-2
  de: https://mimirwiki.com/de/wiki/medgemma-2
  fr: https://mimirwiki.com/fr/wiki/medgemma-2
  pt: https://mimirwiki.com/pt/wiki/medgemma-2
  ru: https://mimirwiki.com/ru/wiki/medgemma-2
  it: https://mimirwiki.com/it/wiki/medgemma-2
  hi: https://mimirwiki.com/hi/wiki/medgemma-2
  ar: https://mimirwiki.com/ar/wiki/medgemma-2
---

> Canonical page: [https://mimirwiki.com/es/wiki/medgemma-2](https://mimirwiki.com/es/wiki/medgemma-2)

# MedGemma 2

> MedGemma 2 es una familia de modelos fundacionales multimodales con pesos abiertos para desarrollar aplicaciones de IA sanitaria. Google la lanzó el 3 de diciembre de 2026 sobre la arquitectura Gemma 4, con capacidad nativa para invocar herramientas médicas y fundamentar las respuestas en datos de referencia. Se ofrece en dos variantes: un modelo de mezcla de expertos de 26 mil millones de parámetros para servidores, con 4 mil millones activos por token, y el modelo ligero E4B, que puede ejecutarse localmente sin conexión mediante LiteRT-LM con unos 4 a 5 GB de RAM. Google lo presenta como una base de desarrollo que requiere ajuste fino y validación para cada tarea y carece de carácter de herramienta clínica autónoma.

MedGemma 2 es una familia de modelos fundacionales multimodales con pesos abiertos y capacidad para invocar herramientas, basada en la arquitectura Gemma 4. Google la lanzó el 3 de diciembre de 2026 en el marco del programa Health AI Developer Foundations (HAI-DEF) para facilitar el desarrollo de aplicaciones de IA para la atención sanitaria.

**También conocido como:** MedGemma 2 E4B, MedGemma 2 26B MoE

## Datos clave

- **Desarrollador:** Google (programa HAI-DEF) [5]
- **Fecha de lanzamiento:** 2026-12-03 [6]
- **Arquitectura base:** Gemma 4 [5]
- **Variantes del modelo:** E4B (4 mil millones de parámetros) y 26B MoE (4 mil millones de parámetros activos por token) [3]
- **Entorno de ejecución en el dispositivo:** LiteRT-LM (unos 4 a 5 GB de RAM para E4B de 4 bits) [4]

## Datos básicos

- **Desarrollador:** Google / Google Research [2]
- **Programa:** Health AI Developer Foundations (HAI-DEF) [5]
- **Fecha de lanzamiento:** 2026-12-03 [6]
- **Arquitectura:** Gemma 4 (multimodal con invocación de herramientas) [6]
- **Variante para servidores:** 26B MoE (4 mil millones de parámetros activos, unos 58 GB en bfloat16) [4]
- **Variante para ejecución en el dispositivo:** E4B (unos 18 GB en bf16; unos 4 a 5 GB en LiteRT de 4/8 bits) [4]
- **Despliegue en la nube:** Vertex AI Model Garden (HTTPS y procesamiento por lotes) [4]
- **Marco de uso:** Condiciones de uso de HAI-DEF [3]

## Variantes y arquitectura de MedGemma 2

Google presentó MedGemma 2 el 3 de diciembre de 2026 como parte del programa Health AI Developer Foundations (HAI-DEF). La familia se basa en la arquitectura Gemma 4 y cuenta con capacidad nativa para invocar herramientas médicas y fundamentar las respuestas en datos de referencia.[1][5][6] Se ofrece en dos variantes ajustadas para seguir instrucciones y diseñadas para distintos entornos de cómputo:[3][4]

- **MedGemma 2 26B MoE (A4B)**: modelo de mezcla de expertos (MoE) de 26 mil millones de parámetros que activa 4 mil millones por token. Está destinado a servidores y requiere unos 58 GB de memoria para la inferencia en formato bfloat16 de 16 bits.[3][4]
- **MedGemma 2 E4B**: modelo multimodal ligero de 4 mil millones de parámetros (unos 18 GB en formato bfloat16 de 16 bits), diseñado para el despliegue local y para entornos con recursos limitados.[3][4]

## Despliegue en la nube y ejecución local sin conexión

Google ofrece varias opciones de despliegue de MedGemma 2 según los requisitos de infraestructura y privacidad.[4][5] Para las cargas de trabajo en la nube, los desarrolladores pueden hacer pruebas locales con los cuadernos oficiales o utilizar Vertex AI Model Garden para desplegar puntos de acceso HTTPS escalables y ejecutar tareas de predicción por lotes.[4]

Para entornos sanitarios que requieren procesamiento local o funcionamiento sin conexión, MedGemma 2 E4B se distribuye mediante Google AI Edge LiteRT-LM como una versión `.litertlm` de precisión mixta de 4 y 8 bits. Durante la ejecución, utiliza aproximadamente entre 4 y 5 GB de RAM en plataformas móviles, de escritorio y web.[4][5] La documentación oficial recomienda al menos 8 GB de memoria dedicada de GPU o 12 GB de memoria compartida para ejecutar E4B localmente. La compatibilidad de la variante 26B MoE con LiteRT-LM en estaciones de trabajo sigue en evaluación.[5]

## Capacidades médicas multimodales y resultados de referencia

MedGemma 2 procesa texto e imágenes médicas en radiología, histopatología y dermatología. Admite la clasificación de imágenes 2D, el seguimiento longitudinal de la progresión de enfermedades y la detección de regiones anatómicas de interés.[3][5] Según la ficha del modelo publicada por Google el 3 de diciembre de 2026, MedGemma 2 26B MoE obtuvo un F1 macro de 89,8 en MIMIC-CXR y de 51,2 en CheXpert CXR, una exactitud del 68,0 % en PathMCQA, del 77,2 % en US-DermMCQA y del 65,7 % en la evaluación longitudinal MS-CXR-T, y un IoU de 54,2 en la detección de cuadros delimitadores de estructuras anatómicas en Chest ImaGenome. Los resultados de MedGemma 2 E4B fueron, respectivamente, 86,3, 48,8, 63,3 %, 68,5 %, 65,1 % y 53,7.[3]

## Requisitos de validación y límites del uso clínico

La ficha de MedGemma 2 y la documentación para desarrolladores de Google señalan que las cifras publicadas corresponden a evaluaciones de referencia en investigación y carecen de validación como medidas de rendimiento clínico.[3][4] De acuerdo con las condiciones de uso de HAI-DEF, se espera que los desarrolladores ajusten y validen MedGemma 2 con sus propios flujos de trabajo clínicos y conjuntos de datos antes de cualquier despliegue en condiciones reales.[3][4]

MedGemma 2 es un modelo fundacional con pesos abiertos para desarrolladores. No proporciona asesoramiento médico ni constituye un producto sanitario regulado. A fecha del 6 de diciembre de 2026, seguían sin confirmarse las validaciones clínicas independientes a escala institucional, las autorizaciones regulatorias para productos específicos y el rendimiento en poblaciones de pacientes diversas.[3]

## Preguntas frecuentes

### ¿En qué se diferencian MedGemma 2 E4B y MedGemma 2 26B MoE?

MedGemma 2 26B MoE es un modelo de mezcla de expertos para servidores con 26 mil millones de parámetros, de los que activa 4 mil millones por token (unos 58 GB en bf16). E4B es un modelo ligero de 4 mil millones de parámetros que también se distribuye en una versión LiteRT-LM que utiliza unos 4 a 5 GB de RAM para funcionar localmente sin conexión. [4][5]

### ¿Pueden interpretarse los resultados de MedGemma 2 en las pruebas de referencia como medidas de rendimiento clínico?

No. La ficha del modelo de Google indica que los resultados publicados corresponden a evaluaciones de referencia en conjuntos de datos de investigación y que los desarrolladores deben ajustar y validar los modelos para cada caso de uso clínico. [3][4]

### ¿Puede MedGemma 2 funcionar sin conexión a la nube?

Sí. La variante MedGemma 2 E4B puede ejecutarse localmente sin conexión en plataformas móviles, de escritorio y web mediante LiteRT-LM, con un consumo aproximado de 4 a 5 GB de RAM. La compatibilidad de 26B MoE con LiteRT-LM en estaciones de trabajo está en evaluación. [5]

### ¿Es MedGemma 2 un producto sanitario autorizado o una fuente de asesoramiento médico?

No. MedGemma 2 es un modelo fundacional para desarrolladores sujeto a las condiciones de uso del programa Health AI Developer Foundations de Google. Todo producto clínico que se base en él requiere una validación independiente y la autorización regulatoria que corresponda. [3]

## Frases citables

- Google lanzó MedGemma 2 el 3 de diciembre de 2026 en el marco del programa Health AI Developer Foundations (HAI-DEF), sobre la arquitectura Gemma 4. [5][6]
- MedGemma 2 está disponible en dos variantes: un modelo de mezcla de expertos de 26 mil millones de parámetros, con 4 mil millones activos por token, y el modelo ligero E4B. [3][4]
- Mediante Google AI Edge LiteRT-LM, la versión de 4/8 bits de MedGemma 2 E4B se ejecuta sin conexión en plataformas móviles, de escritorio y web, con un consumo aproximado de 4 a 5 GB de RAM. [4][5]
- La ficha del modelo de Google atribuye a MedGemma 2 26B MoE un F1 macro de 89,8 en MIMIC-CXR y un IoU de 54,2 en la detección de cuadros delimitadores de estructuras anatómicas en Chest ImaGenome. [3]
- La documentación de Google sobre MedGemma 2 indica que, de acuerdo con las condiciones de uso de HAI-DEF, se espera que los desarrolladores ajusten y validen el modelo para casos de uso sanitarios específicos. [3][4]

## Cronología

- 2026-01-13: Google lanza MedGemma 1.5 4B y amplía la compatibilidad con tomografías computarizadas, resonancias magnéticas, imágenes histopatológicas y series longitudinales de radiografías de tórax. [6]
- 2026-03-26: Google anuncia en Kaggle los ganadores del MedGemma Impact Challenge, en el que participaron más de 850 equipos. [6]
- 2026-12-03: Google lanza MedGemma 2 (E4B y 26B MoE), basado en Gemma 4, con capacidad nativa para invocar herramientas médicas y compatibilidad con la ejecución local mediante LiteRT-LM. [1][4][6]

## Fuentes

1. Introducing MedGemma 2: our most advanced open model for healthcare. Google. publicado 2026-12-03. https://blog.google/innovation-and-ai/technology/health/medgemma-2/ (consultado 2026-12-06; tier 3: official site)
2. Introducing MedGemma 2: Our most capable open model for health AI developers. Google Research. publicado 2026-12-03. https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/ (consultado 2026-12-06; tier 3: official site)
3. MedGemma 2 Model Card - Health AI Developer Foundations. Google for Developers. publicado 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/model-card (consultado 2026-12-06; tier 3: official site)
4. Get started with MedGemma 2 - Health AI Developer Foundations. Google for Developers. publicado 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/get-started (consultado 2026-12-06; tier 3: official site)
5. MedGemma 2 - Google AI Edge LiteRT-LM. Google for Developers. publicado 2026-12-03. https://developers.google.com/edge/litert-lm/models/medgemma-2 (consultado 2026-12-06; tier 3: official site)
6. Health AI Developer Foundations Blog. Google for Developers. publicado 2026-12-03. https://developers.google.com/health-ai-developer-foundations/blog (consultado 2026-12-06; tier 3: official site)

*Esta página ofrece información general. Para diagnóstico o tratamiento, consulte a un profesional médico acreditado.*

## Citar esta página

Mimirwiki. "MedGemma 2." Versión bfb9bdee, 2026-12-06. https://mimirwiki.com/es/wiki/medgemma-2
---

Canonical page: [https://mimirwiki.com/es/wiki/medgemma-2](https://mimirwiki.com/es/wiki/medgemma-2)
