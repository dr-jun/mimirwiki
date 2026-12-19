---
title: "GLM-5.4"
subtitle: "Modelo multimodal de programación a escala de 750.000 millones de parámetros, con arquitectura Loop Transformer de Z.ai, ahora disponible en Amazon Bedrock"
canonical_url: https://mimirwiki.com/es/wiki/glm-5-4
language: es
page_class: entity
revision_sha256: 10ff0093af23f282154adf5c913bdfbf027df4bb44b46c54c7967ac021298b18
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/glm-5-4.md
  txt: https://mimirwiki.com/es/wiki/glm-5-4.txt
  json: https://mimirwiki.com/es/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/es/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/es/wiki/glm-5-4](https://mimirwiki.com/es/wiki/glm-5-4)

# GLM-5.4

> Tras los despliegues de principios de diciembre en ZCode, AutoClaw y Vercel AI Gateway, AWS puso GLM 5.4 a disposición general de los clientes empresariales elegibles en Amazon Bedrock el 4 de diciembre de 2026, y publicó una guía de implementación detallada el 18 de diciembre de 2026. En Bedrock, GLM 5.4 funciona únicamente mediante perfiles de inferencia entre regiones: Global (`global.zai.glm-5.4`, $1.40/$4.40 por millón de tokens de entrada/salida) y de EE. UU. (`us.zai.glm-5.4`, $1.54/$4.84). La latencia real por región y las comparaciones de costo frente al autoalojamiento siguen sin confirmarse.

GLM-5.4 es un modelo insignia multimodal de programación y razonamiento de varios pasos, desarrollado por Z.ai sobre una arquitectura Loop Transformer que ejecuta 28 capas del modelo base GLM-5 en dos iteraciones, a una escala de 750.000 millones de parámetros. Admite una ventana de contexto de 1 millón de tokens y hasta 128K tokens de salida.

**También conocido como:** GLM 5.4, zai.glm-5.4, Z.ai GLM-5.4

## Datos clave

- **Desarrollador y arquitectura:** Z.ai; Loop Transformer (28 capas de GLM-5 x 2, escala de 750.000 millones) [3]
- **Contexto y salida:** Entrada de 1M tokens, salida máxima de 128K; entrada de texto, imagen y video [3]
- **Fecha de disponibilidad general en Bedrock:** 4 de diciembre de 2026 (la guía de AWS se publicó el 18 de diciembre de 2026) [1]
- **Perfiles de inferencia en Bedrock:** Solo Global (global.zai.glm-5.4) y EE. UU. (us.zai.glm-5.4) [3]
- **Precios estándar en Bedrock:** Global $1.40/$4.40; EE. UU. $1.54/$4.84 por millón de tokens [3]

## Datos básicos

- **Desarrollador:** Z.ai [1]
- **Arquitectura:** Loop Transformer (escala de 750.000 millones de parámetros) [1]
- **Contexto / salida máxima:** 1M tokens / 128K tokens [3]
- **Modalidades de entrada:** Texto, imagen, video (salida: texto) [3]
- **Esfuerzo de razonamiento:** low, high, max (predeterminado: max) [3]
- **Lanzamiento en Bedrock:** 4 de diciembre de 2026 (clientes elegibles) [3]
- **Endpoint de Bedrock:** bedrock-runtime (solo inferencia entre regiones) [3]
- **Actualización de la guía:** 18 de diciembre de 2026 [2]

## Arquitectura Loop Transformer y modalidades

GLM-5.4 es el primer modelo de Z.ai construido sobre una arquitectura Loop Transformer. Ejecuta 28 capas del modelo base GLM-5 en dos iteraciones por pase hacia adelante, a una escala de 750.000 millones de parámetros, sin añadir parámetros.[1][3] Z.ai informa de una inteligencia comparable a modelos de 2 a 3 billones de parámetros, junto con una ventana de contexto de 1 millón de tokens, hasta 128K tokens de salida y un esfuerzo de razonamiento configurable (`low`, `high` o `max`, con `max` como predeterminado).[1][3]

En Amazon Bedrock, GLM 5.4 acepta entradas de texto, imagen y video, y produce salida de texto. Admite las APIs Responses, Chat Completions, Converse e Invoke en `bedrock-runtime`.[3] La documentación de AWS indica que, hasta que se publique una licencia específica de GLM 5.4 en Hugging Face, se aplica la licencia de GLM 5.3.[3]

## Disponibilidad en Amazon Bedrock: GA del 4 de diciembre frente a la guía del 18 de diciembre

Dos fechas de publicación distintas de diciembre de 2026 marcan el despliegue de GLM 5.4 en Amazon Bedrock: AWS anunció la disponibilidad general para clientes empresariales elegibles el **4 de diciembre de 2026**, y publicó su guía práctica de consola, API de Python y OpenCode el **18 de diciembre de 2026**.[1][2][3]

De forma crucial, Bedrock **no** admite inferencia bajo demanda dentro de una misma región para GLM 5.4. Quienes realicen las llamadas deben usar uno de dos perfiles de inferencia entre regiones (CRIS):[2][3]

| Perfil de inferencia | ID del modelo | Alcance del enrutamiento | Entrada / salida (por millón de tokens) | Lectura / escritura de caché (30 min) |
| --- | --- | --- | --- | --- |
| CRIS global | `global.zai.glm-5.4` | Regiones comerciales de AWS compatibles en todo el mundo | $1.40 / $4.40 | $0.26 / $1.75 [2][3] |
| CRIS geográfico de EE. UU. | `us.zai.glm-5.4` | Limitado a regiones de AWS compatibles en EE. UU. | $1.54 / $4.84 | $0.286 / $1.925 [2][3] |

Las funciones compatibles de Bedrock en `bedrock-runtime` incluyen streaming de respuestas, caché de prompts implícita y explícita (APIs Responses y Chat Completions), Guardrails, evaluación de modelos, gestión de prompts, Flows y Agents.[3] El acceso está limitado a clientes elegibles; AWS pide a los equipos interesados que contacten a su equipo de cuentas.[3]

## Disponibilidad en Z.ai, Vercel y herramientas de programación

Antes del lanzamiento en Bedrock, GLM-5.4 se desplegó en Vercel AI Gateway el 1 de diciembre de 2026 y se lanzó en AutoClaw el 3 de diciembre de 2026. En AutoClaw, Z.ai destacó la entrada visual nativa para leer capturas de pantalla o informes, y la carga de documentación completa de proyectos en su ventana de contexto de 1 millón de tokens.[6][8] Z.ai también ofrece documentación específica de programación agéntica para GLM-5.4 a través de ZCode.[7] AWS destaca escenarios de programación ampliados, como la creación de juegos, la generación de videos y el diseño de modelos 3D y mecánicos.[1]

## Puntos no confirmados

Los anuncios de AWS y la ficha del modelo revisados no publican mediciones de latencia real por región, los criterios completos de calificación de clientes elegibles, ni una comparación de costo total frente a un despliegue autoalojado.[2][3] Además, la ficha del modelo de AWS indica que, a diciembre de 2026, todavía no se había publicado un archivo de licencia independiente de GLM 5.4 en Hugging Face.[3]

## Preguntas frecuentes

### ¿Cuándo se lanzó GLM 5.4 en Amazon Bedrock frente a la guía del blog de AWS?

La disponibilidad general en Amazon Bedrock comenzó el 4 de diciembre de 2026 (registrada tanto en What's New de AWS como en la ficha del modelo de Bedrock), mientras que la guía de implementación del AWS Machine Learning Blog se publicó el 18 de diciembre de 2026. [1][2][3]

### ¿En qué se diferencian los perfiles de inferencia Global y de EE. UU. en Bedrock?

Global (`global.zai.glm-5.4`) enruta las solicitudes a regiones comerciales de AWS compatibles en todo el mundo, a $1.40/$4.40 por millón de tokens de entrada/salida. EE. UU. (`us.zai.glm-5.4`) mantiene la inferencia dentro de regiones de AWS compatibles en EE. UU., a $1.54/$4.84 por millón de tokens. La inferencia bajo demanda dentro de una misma región no es compatible. [2][3]

### ¿Cuál es la escala del modelo y la ventana de contexto de GLM 5.4?

AWS describe GLM 5.4 como un Loop Transformer que ejecuta 28 capas de GLM-5 en dos iteraciones, a una escala de 750.000 millones de parámetros, con una ventana de contexto de 1 millón de tokens y hasta 128K tokens de salida. [1][3]

### ¿Qué licencia se aplica actualmente en Amazon Bedrock?

La ficha del modelo de Bedrock indica que, hasta que la licencia de GLM 5.4 se publique en Hugging Face, se aplica la licencia de GLM 5.3. [3]

## Frases citables

- GLM-5.4 es el primer modelo Loop Transformer de Z.ai, que reutiliza 28 capas del modelo base GLM-5 en dos iteraciones, a una escala de 750.000 millones de parámetros, con una ventana de contexto de 1 millón de tokens y 128K de salida máxima. [1][3]
- Amazon Bedrock puso GLM 5.4 a disposición general de clientes elegibles el 4 de diciembre de 2026, y AWS publicó una guía de implementación para consola, Python y OpenCode el 18 de diciembre de 2026. [1][2][3]
- Bedrock admite GLM 5.4 exclusivamente mediante perfiles de inferencia entre regiones: global.zai.glm-5.4 (regiones comerciales de todo el mundo) y us.zai.glm-5.4 (solo regiones de EE. UU.). [2][3]
- El precio estándar en Bedrock es de $1.40 de entrada / $4.40 de salida por millón de tokens en CRIS global, y de $1.54 / $4.84 en CRIS de EE. UU. [3]
- La ficha del modelo de Bedrock indica que se aplica la licencia de GLM 5.3 hasta que se publique una licencia de GLM 5.4 en Hugging Face. [3]
- A principios de diciembre de 2026, GLM-5.4 se lanzó en Vercel AI Gateway (1 de diciembre) y en AutoClaw (3 de diciembre). [6][8]

## Cronología

- 2026-12-01: Vercel anunció la disponibilidad de GLM 5.4 en Vercel AI Gateway. [8]
- 2026-12-03: El equipo de AutoClaw de Z.ai anunció GLM-5.4 disponible en AutoClaw, con visión nativa y contexto de 1 millón. [6]
- 2026-12-04: GLM 5.4 pasó a estar disponible de forma general en Amazon Bedrock (clientes empresariales elegibles). [1][3]
- 2026-12-06: 9to5Amazon resumió los precios de Bedrock ($1.40/$4.40 en Global), el soporte de regiones y los ID de modelo. [5]
- 2026-12-18: El AWS Machine Learning Blog publicó una guía de implementación que distingue los perfiles de inferencia entre regiones Global y de EE. UU. [2]

## Fuentes

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). publicado 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (consultado 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. publicado 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (consultado 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. publicado 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (consultado 2026-12-19; tier 3: official site)
4. Z.AI - Amazon Bedrock User Guide. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html (consultado 2026-12-19; tier 3: official site)
5. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. publicado 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (consultado 2026-12-19; tier 2: academic or news)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). publicado 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (consultado 2026-12-19; tier 3: official site)
7. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (consultado 2026-12-19; tier 3: official site)
8. GLM 5.4 now available on AI Gateway. Vercel. publicado 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (consultado 2026-12-19; tier 3: official site)

## Citar esta página

Mimirwiki. "GLM-5.4." Versión 10ff0093, 2026-12-19. https://mimirwiki.com/es/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/es/wiki/glm-5-4](https://mimirwiki.com/es/wiki/glm-5-4)
