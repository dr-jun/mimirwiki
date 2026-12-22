---
title: "Claude Opus 5.6 y Claude Sonnet 5.6"
subtitle: "Los modelos de lenguaje insignia y de gama media de Anthropic, lanzados con precios de tokens de API sin cambios"
canonical_url: https://mimirwiki.com/es/wiki/claude-5-6
language: es
page_class: entity
revision_sha256: f15c406c0e0b46fc1076860975b2538848e9c4e8b4f85e20c44a6dd1dfd05a8e
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/claude-5-6.md
  txt: https://mimirwiki.com/es/wiki/claude-5-6.txt
  json: https://mimirwiki.com/es/wiki/claude-5-6.json
  jsonld: https://mimirwiki.com/es/wiki/claude-5-6.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-5-6
  ko: https://mimirwiki.com/ko/wiki/claude-5-6
  ja: https://mimirwiki.com/ja/wiki/claude-5-6
  zh: https://mimirwiki.com/zh/wiki/claude-5-6
  de: https://mimirwiki.com/de/wiki/claude-5-6
  fr: https://mimirwiki.com/fr/wiki/claude-5-6
  pt: https://mimirwiki.com/pt/wiki/claude-5-6
  ru: https://mimirwiki.com/ru/wiki/claude-5-6
  it: https://mimirwiki.com/it/wiki/claude-5-6
  hi: https://mimirwiki.com/hi/wiki/claude-5-6
  ar: https://mimirwiki.com/ar/wiki/claude-5-6
---

> Canonical page: [https://mimirwiki.com/es/wiki/claude-5-6](https://mimirwiki.com/es/wiki/claude-5-6)

# Claude Opus 5.6 y Claude Sonnet 5.6

> Lanzados el 21 de diciembre de 2026 en las plataformas de Anthropic, Claude Duet y AWS Bedrock, Opus 5.6 y Sonnet 5.6 ofrecen una ventana de contexto de 1 millón de tokens con precios fijos por token estándar ($4/$20 y $2/$10 por MTok; 50% de descuento mediante la Batch API). Sonnet 5.6 pasó a ser el modelo predeterminado del plan gratuito de claude.ai. Ambos aplican el pensamiento preservado, Opus 5.6 está sujeto a la retención de datos de 30 días para los Covered Model, y las salvaguardas conservadoras de redirección de solicitudes cubren la ciberseguridad, la criptografía y la investigación de preentrenamiento de LLM.

Claude Opus 5.6 y Claude Sonnet 5.6 son los modelos de lenguaje de gran tamaño insignia y de gama media de Anthropic, publicados el 21 de diciembre de 2026. Mantienen los precios estándar de la API de la generación 5.5 anterior ($4/$20 y $2/$10 por millón de tokens) y amplían sus capacidades en programación, investigación científica, razonamiento espacial y salvaguardas de seguridad.

**También conocido como:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6

## Datos clave

- **Fecha de lanzamiento:** 21 de diciembre de 2026 (al 2026-12-21) [1]
- **Precio de la API de Opus 5.6:** $4 de entrada / $20 de salida por MTok [3]
- **Precio de la API de Sonnet 5.6:** $2 de entrada / $10 de salida por MTok [3]
- **AAII v5.1 (AI Times):** Opus 5.6: 65 (n.º 1) / Sonnet 5.6: 59 (al 2026-12-22) [7]
- **Ventana de contexto:** 1 millón de tokens a precio estándar [3]

## Datos básicos

- **Modelos:** Claude Opus 5.6 y Claude Sonnet 5.6 [1]
- **Desarrollador:** Anthropic [1]
- **Fecha de lanzamiento:** 21 de diciembre de 2026 [1]
- **IDs de AWS Bedrock:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Modo rápido de Opus 5.6:** $8 / $40 por MTok (hasta 2,5 veces más rápido, GCP) [1]
- **Descuento de la Batch API:** 50% de descuento en tokens de entrada y salida [3]
- **Retención de Opus 5.6:** Retención de seguridad de 30 días para Covered Model [6]
- **Predeterminado del plan gratuito:** Claude Sonnet 5.6 en claude.ai [1]

## Descripción general y lanzamiento de Claude Opus 5.6 y Claude Sonnet 5.6

El 21 de diciembre de 2026, Anthropic lanzó simultáneamente **Claude Opus 5.6** (insignia) y **Claude Sonnet 5.6** (gama media) en claude.ai, la Claude Platform API, **Claude Duet** y Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` y `global.anthropic.claude-sonnet-5-6`).[1][2] Anthropic convirtió a **Sonnet 5.6** en el nuevo modelo predeterminado del **plan gratuito** de claude.ai y presentó **Claude 3D Builds**, un nuevo tipo de artefacto que aprovecha el razonamiento espacial mejorado para crear y refinar modelos 3D a partir de indicaciones en lenguaje natural.[1][7]

Junto con el lanzamiento, Anthropic anunció una promoción navideña que ofrece hasta el doble de límites de uso en los planes elegibles Pro, Max, Ultra, Team y Enterprise por asiento, desde el 21 de diciembre de 2026 hasta el 3 de enero de 2027 a las 4 p. m. PT (para cuentas creadas antes del 21 de diciembre a las 10 a. m. PT), además de un restablecimiento único y gratuito del uso que puede canjearse hasta el 24 de diciembre.[1]

## Precios, retención y cambios de la API de Claude 5.6

Los precios estándar de los tokens de la API se mantienen sin cambios respecto a la generación 5.5, incluida toda la **ventana de contexto de 1 millón de tokens** (facturada a la misma tarifa por token por encima de 200K tokens).[3][7] **Claude Opus 5.6** cuesta **4 dólares por millón de tokens de entrada** y **20 dólares por millón de tokens de salida**, mientras que **Claude Sonnet 5.6** cuesta **2 dólares de entrada** y **10 dólares de salida**.[3] La **Batch API** asíncrona aplica un **descuento del 50%** tanto a los tokens de entrada como a los de salida.[3] El **modo rápido** opcional de Opus 5.6 funciona hasta 2,5 veces más rápido a **8 dólares de entrada / 40 dólares de salida por millón de tokens** (disponible en Google Cloud desde el lanzamiento y próximamente en la Claude Platform nativa; incompatible con la Batch API).[1][3]

Dos detalles técnicos de migración afectan a los desarrolladores. Primero, la **guía de migración** de Anthropic para `claude-sonnet-5-6` indica que el pensamiento no puede desactivarse, que el esfuerzo predeterminado pasa de `high` a `medium` y que las ediciones de turnos anteriores de la conversación devuelven errores de forma predeterminada, junto con comprobaciones de **pensamiento preservado** en los bloques de pensamiento anteriores.[4][5] Segundo, Anthropic designa a **Claude Opus 5.6** como **Covered Model** conforme a su política de seguridad del 9 de junio de 2026, lo que exige una **retención de 30 días** de los prompts y las salidas en todas las plataformas (los planes de consumo web, de escritorio y móvil ya tenían retención y no se ven afectados).[6]

## Benchmarks y capacidades de Claude 5.6

En los resultados de benchmark citados por AI Times (que hace referencia al Artificial Analysis Intelligence Index, **AAII v5.1**, con esfuerzo de razonamiento máximo), **Claude Opus 5.6** quedó primero con **65 puntos**, por delante de Claude Fable 5.2 (62), GPT-6.3 Astra (61) y Opus 5.5 (55).[7] **Claude Sonnet 5.6** subió 7 puntos respecto a Sonnet 5.5 (52) hasta **59 puntos**, empatando con Google Gemini 4 Neon.[7] AI Times también informó de que Opus 5.6 lideró el índice de agentes de programación de Artificial Analysis (60 puntos frente a 59 de Gemini 4 Neon y 58 de Opus 5.5), elevó **FrontierPhysics** del 24% al 34% y redujo las alucinaciones de **AA-Omniscience** del 50% al 31%, mientras que quedó por detrás de Gemini 4 Neon en AutomationBench 1.5 (63% frente a 71%).[7]

En las tablas publicadas por Anthropic, Opus 5.6 obtuvo **73,0%** en Terminal-Bench 4.1 y **79,3%** en Terminal-Bench-Science 0.1 (frente al 58,7% anterior, superando ligeramente a GPT-6.3 Astra con 78,9%).[1][7] Anthropic señaló que en Claude Code, Opus 5.6 puede costar aproximadamente un 10% más con la configuración predeterminada porque incorpora más herramientas al contexto, mientras que Sonnet 5.6 con esfuerzo bajo reduce el costo y supera a Sonnet 5.5.[1] AI Times añadió que Sonnet 5.6 detectó el 94% de los errores plantados intencionadamente en una prueba con un documento de 540 páginas (frente al 65% de su predecesor).[7]

## Salvaguardas y elementos no confirmados de Claude 5.6

Basándose en una publicación de política del **18 de diciembre de 2026** del cofundador y Responsible Scaling Officer, Sam McCandlish, Anthropic aplica salvaguardas ampliadas que bloquean la **investigación de preentrenamiento de modelos de lenguaje de gran tamaño (LLM)** a partir de Opus 5.6, junto con ajustes de entrenamiento desde Fable 5.2 destinados a evitar que las capacidades de I+D de LLM avancen de forma sustancial más allá de Opus 5.5.[8] La ingeniería de software ordinaria y el aprendizaje automático no basado en LLM (como los sistemas de recomendación o la prevención del fraude) no están afectados.[8] En el lanzamiento, Anthropic señaló que las salvaguardas que cubren la ciberseguridad, la investigación de IA restringida y la criptografía, en general, **redirigen determinadas solicitudes a un modelo anterior**, y reconoció que son conservadoras y que al principio pueden generar falsos positivos.[1]

A fecha del 22 de diciembre de 2026, el acceso directo al artículo de lanzamiento original de Artificial Analysis devolvió HTTP 404 durante la verificación, por lo que AAII v5.1 y las comparaciones de costo por tarea se basan en el informe de AI Times que cita a Artificial Analysis.[7] La tasa real de falsos positivos del bloqueo de preentrenamiento de LLM en tareas de ajuste fino o de investigación en casos límite, así como la fecha exacta en que el modo rápido llegará a la Claude Platform nativa, siguen sin confirmarse en las fuentes citadas.[1][8]

## Preguntas frecuentes

### ¿Cuándo se lanzaron Claude Opus 5.6 y Claude Sonnet 5.6?

Anthropic lanzó ambos modelos de forma simultánea el 21 de diciembre de 2026 en claude.ai, la Claude Platform API, Claude Duet y AWS Bedrock. [1][2]

### ¿Cuánto cuestan Claude Opus 5.6 y Sonnet 5.6 en la API?

Los precios estándar no cambian respecto a la 5.5: Opus 5.6 cuesta 4 dólares por millón de tokens de entrada y 20 dólares por millón de tokens de salida, y Sonnet 5.6 cuesta 2 dólares de entrada y 10 dólares de salida en toda la ventana de contexto de 1 millón de tokens. La Batch API ofrece un 50% de descuento tanto en los tokens de entrada como en los de salida. [3]

### ¿Cuál es ahora el modelo predeterminado del plan gratuito de claude.ai?

Claude Sonnet 5.6 es el nuevo modelo predeterminado del plan gratuito de claude.ai. [1]

### ¿Claude Opus 5.6 requiere retención de datos de 30 días en la API?

Sí. Anthropic designa a Claude Opus 5.6 como Covered Model conforme a su política de seguridad del 9 de junio de 2026, lo que exige la retención de prompts y salidas durante 30 días en todas las plataformas donde se ofrece. [6]

### ¿Qué salvaguardas de investigación en IA se aplican a Opus 5.6?

A partir de Opus 5.6, Anthropic bloquea la investigación de preentrenamiento de LLM y redirige determinadas solicitudes de ciberseguridad, investigación de IA restringida y criptografía a un modelo anterior. La programación general y el aprendizaje automático no basado en LLM no se ven afectados. [1][8]

## Frases citables

- Anthropic lanzó Claude Opus 5.6 y Claude Sonnet 5.6 el 21 de diciembre de 2026 en las plataformas de Anthropic, Claude Duet y AWS Bedrock. [1][2]
- El precio estándar de la API es de $4/$20 por millón de tokens para Opus 5.6 y de $2/$10 para Sonnet 5.6 en toda la ventana de contexto de 1 millón de tokens, con un 50% de descuento mediante la Batch API. [3]
- El modo rápido de Opus 5.6 funciona hasta 2,5 veces más rápido a $8 de entrada y $40 de salida por millón de tokens en Google Cloud. [1]
- Según AI Times, citando AAII v5.1, Opus 5.6 obtuvo 65 puntos (n.º 1) y Sonnet 5.6 obtuvo 59, empatando con Gemini 4 Neon. [7]
- Claude Opus 5.6 está designado como Covered Model y sujeto a una retención de seguridad de 30 días de prompts y salidas en todas las plataformas. [6]
- A partir de Opus 5.6, Anthropic aplica salvaguardas que bloquean la investigación de preentrenamiento de LLM y redirigen las solicitudes marcadas de ciberseguridad, criptografía e investigación de IA a un modelo anterior. [1][8]

## Cronología

- 2026-06-09: Entra en vigor la política de retención de datos de 30 días para los Covered Model de Anthropic. [6]
- 2026-12-18: Anthropic anuncia salvaguardas ampliadas que bloquean la investigación de preentrenamiento de LLM a partir del próximo modelo Opus. [8]
- 2026-12-21: Claude Opus 5.6 y Claude Sonnet 5.6 se lanzan en Anthropic, Claude Duet y AWS Bedrock. [1][2]
- 2027-01-03: Fin programado de la promoción navideña de Anthropic con doble límite de uso (4 p. m. PT). [1]

## Fuentes

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. publicado 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (consultado 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. publicado 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (consultado 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (consultado 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (consultado 2026-12-22; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (consultado 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (consultado 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). publicado 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (consultado 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. publicado 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (consultado 2026-12-22; tier 3: official site)

## Citar esta página

Mimirwiki. "Claude Opus 5.6 y Claude Sonnet 5.6." Versión f15c406c, 2026-12-22. https://mimirwiki.com/es/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/es/wiki/claude-5-6](https://mimirwiki.com/es/wiki/claude-5-6)
