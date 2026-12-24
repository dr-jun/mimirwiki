---
title: "Claude Opus 5.6 y Claude Sonnet 5.6"
subtitle: "Modelos de lenguaje insignia y de nivel intermedio de Anthropic lanzados sin cambios en los precios por token de la API"
canonical_url: https://mimirwiki.com/es/wiki/claude-5-6
language: es
page_class: entity
revision_sha256: 1540619d2c22af2cbed356abc58e684bffdd972804810121850c7ec064b3c47f
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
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

> Lanzados el 21 de diciembre de 2026 en las plataformas de Anthropic, Claude Duet y AWS Bedrock, Opus 5.6 y Sonnet 5.6 admiten una ventana de contexto de 1 millón de tokens a tarifas planas por token ($4/$20 y $2/$10 por MTok; 50 % de descuento mediante Batch API). Ambos adoptan Structured Outputs v2, que ya no garantiza la coincidencia con el esquema y usa el motivo de detención `schema_enforcement_failed` (HTTP 200 en Claude API; error 400 en Bedrock por ahora). Opus 5.6 también requiere una retención de 30 días como Modelo Cubierto (Covered Model).

Claude Opus 5.6 y Claude Sonnet 5.6 son los grandes modelos de lenguaje insignia y de nivel intermedio de Anthropic lanzados el 21 de diciembre de 2026. Mantienen los precios estándar de la API de la generación 5.5 anterior ($4/$20 y $2/$10 por millón de tokens) mientras introducen capacidades ampliadas de programación, científicas y espaciales junto con Structured Outputs v2 (Salidas estructuradas v2).

**También conocido como:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6, Structured Outputs v2

## Datos clave

- **Fecha de lanzamiento:** 21 de diciembre de 2026 (al 2026-12-21) [1]
- **Precio de API de Opus 5.6:** $4 entrada / $20 salida por MTok [3]
- **Precio de API de Sonnet 5.6:** $2 entrada / $10 salida por MTok [3]
- **Structured Outputs v2:** schema_enforcement_failed (API 200 / Bedrock 400) (al 2026-12-21) [9]
- **AAII v5.1 (AI Times):** Opus 5.6: 65 (n.º 1) / Sonnet 5.6: 59 (al 2026-12-22) [7]

## Datos básicos

- **Modelos:** Claude Opus 5.6 y Claude Sonnet 5.6 [1]
- **Desarrollador:** Anthropic [1]
- **Fecha de lanzamiento:** 21 de diciembre de 2026 [1]
- **ID en AWS Bedrock:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Modo rápido de Opus 5.6:** $8 / $40 por MTok (hasta 2.5x de velocidad, GCP) [1]
- **Descuento de Batch API:** 50 % de descuento en tokens de entrada y salida [3]
- **Structured Outputs v2:** Sin garantía de esquema; schema_enforcement_failed [9]
- **Retención de Opus 5.6:** Retención de seguridad de 30 días (Covered Model) [6]
- **Predeterminado del plan gratuito:** Claude Sonnet 5.6 en claude.ai [1]

## Descripción general y lanzamiento de Claude Opus 5.6 y Claude Sonnet 5.6

El 21 de diciembre de 2026, Anthropic lanzó simultáneamente **Claude Opus 5.6** (modelo insignia) y **Claude Sonnet 5.6** (nivel intermedio) en claude.ai, la API de Claude Platform, **Claude Duet** y Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` y `global.anthropic.claude-sonnet-5-6`).[1][2] Anthropic convirtió a **Sonnet 5.6** en el nuevo modelo predeterminado del **plan gratuito (Free plan)** de claude.ai e introdujo **Claude 3D Builds**, un nuevo tipo de artefacto que aprovecha el razonamiento espacial mejorado para crear y perfeccionar modelos 3D a partir de instrucciones en lenguaje natural.[1][7]

Junto con el lanzamiento, Anthropic anunció una promoción de fin de año que ofrece hasta el doble de límites de uso en planes elegibles Pro, Max, Ultra, Team y Enterprise basados en licencias desde el 21 de diciembre de 2026 hasta el 3 de enero de 2027 a las 4 p. m. PT (para cuentas creadas antes del 21 de diciembre a las 10 a. m. PT), además de un restablecimiento gratuito único del uso canjeable hasta el 24 de diciembre.[1]

## Precios, retención y cambios en la API de Claude 5.6

Los precios estándar por token de la API se mantienen sin cambios respecto a la generación 5.5, incluso en toda la **ventana de contexto de 1 millón de tokens** (facturada a la misma tarifa por token por encima de los 200K tokens).[3][7] **Claude Opus 5.6** cuesta **$4 por millón de tokens de entrada** y **$20 por millón de tokens de salida**, mientras que **Claude Sonnet 5.6** cuesta **$2 de entrada** y **$10 de salida**.[3] La **Batch API** asíncrona aplica un **descuento del 50 %** tanto a los tokens de entrada como a los de salida.[3] Un **modo rápido (fast mode)** opcional para Opus 5.6 funciona hasta 2.5 veces más rápido a **$8 de entrada / $40 de salida por millón de tokens** (disponible en Google Cloud en el lanzamiento y próximamente en Claude Platform nativa; incompatible con Batch API).[1][3]

Diversos detalles de migración afectan a los desarrolladores que actualizan a Claude 5.6. La **guía de migración** de Anthropic para `claude-sonnet-5-6` señala que el pensamiento (thinking) no se puede desactivar, el esfuerzo predeterminado pasa de `high` a `medium`, las ediciones en turnos anteriores de la conversación devuelven errores de forma predeterminada y se aplican comprobaciones de **pensamiento preservado (preserved thinking)** a los bloques de pensamiento previos.[4][5] Por separado, una entrada del registro de cambios del 21 de diciembre de 2026 indica que **los resúmenes de pensamiento ya no se transmiten en continuo (streaming)** en Opus 5.6 y Sonnet 5.6; cada resumen llega completo una vez que finaliza el razonamiento.[4][9] Además, Anthropic designa a **Claude Opus 5.6** como un **Modelo Cubierto (Covered Model)** conforme a su política de seguridad del 9 de junio de 2026, lo que exige una **retención de 30 días** de las instrucciones (prompts) y salidas en todas las plataformas (los planes de consumo web, de escritorio y móviles ya contaban con retención y no se ven afectados).[6]

## Cambio incompatible de Structured Outputs v2 en Claude 5.6

El 21 de diciembre de 2026, Anthropic anunció **Structured Outputs v2** (Salidas estructuradas v2) como un cambio incompatible con versiones anteriores para **Claude Opus 5.6** y **Claude Sonnet 5.6**, que abarca tanto las **salidas JSON** como el **uso estricto de herramientas (`strict: true`)**.[9] A diferencia de las generaciones anteriores, la API **ya no garantiza** que una respuesta coincida con el esquema JSON proporcionado; en los raros casos en que no puede ajustarse a él, finaliza con el nuevo motivo de detención **`schema_enforcement_failed`**.[9][11]

| Plataforma o función | Comportamiento ante discrepancia de esquema | Notas de facturación y reintentos |
| --- | --- | --- |
| Claude API (directa) | **HTTP 200** (no es un error); `stop_reason: "schema_enforcement_failed"`, `stop_details: null`; entregado mediante `message_delta` en flujos (streams); `content` puede estar vacío o truncado [11] | Se factura la respuesta; los SDK oficiales **no** reintentan automáticamente [10][11] |
| Amazon Bedrock | **Error 400** ("por ahora"), o transmisión que finaliza con error; el JSON 400 indica "the response could not be completed to match the schema" (los errores de transmisión pueden omitir el motivo) [9][11] | Manejar tanto el motivo de detención como el error 400 [9] |
| Resultados de Batch API | El tipo de resultado es **`succeeded`** [11] | Comprobar `stop_reason` dentro de cada resultado antes de analizarlo [11] |
| Compatibilidad con el SDK de OpenAI | `finish_reason` se asigna a **`length`** [11] | El mismo valor utilizado al alcanzar el límite de tokens [11] |
| Hilos de mensajes | La respuesta puede permanecer en el hilo [11] | Iniciar un nuevo hilo sin el mensaje fallido [11] |

La guía de solución de problemas de Anthropic indica a los desarrolladores que analicen el JSON únicamente cuando `stop_reason` sea `end_turn` (seleccionando el último bloque `text`) y que ejecuten herramientas estrictas solo en `tool_use`, señalando que las llamadas a herramientas estrictas que no coincidan y las llamadas posteriores se omiten, mientras que las llamadas anteriores pueden conservarse.[11] Ante un resultado `schema_enforcement_failed`, los desarrolladores deben descartar la respuesta y reintentar desde el código de la aplicación, teniendo en cuenta que **las herramientas del servidor ya podrían haberse ejecutado y pueden volver a ejecutarse** al reintentar.[11] Las funciones auxiliares de los SDK oficiales como `parse()` y los asistentes de transmisión generan `pydantic.ValidationError` (Python) o `AnthropicError` (TypeScript) ante un JSON truncado sin nombrar el motivo de detención.[11] La documentación oficial también aconseja dejar aproximadamente el doble de la salida esperada en `max_tokens` (incluido el pensamiento), marcar los valores potencialmente ausentes como obligatorios y anulables (`{"type": "null"}` en `anyOf`), descartar las llamadas a herramientas transmitidas que carezcan de `content_block_stop` y aumentar los tiempos de espera de inactividad cortos porque los eventos `ping` de transmisión y los fragmentos de salida pueden estar **separados por hasta 30 segundos**.[4][10][11]

Por el contrario, **Claude Mythos Preview y los modelos con numeración 5.5 o inferior** **no** devuelven `schema_enforcement_failed`.[12] La documentación oficial señala que esos modelos anteriores pueden alterar el uso de mayúsculas y minúsculas en `enum`/`const`, omitir propiedades opcionales enumeradas antes de las obligatorias, transmitir en fragmentos más pequeños y aceptar palabras clave no estándar como `nullable` de OpenAPI (que los modelos posteriores rechazan con un error).[12]

## Pruebas de rendimiento y capacidades de Claude 5.6

En los informes de pruebas de rendimiento citados por AI Times (en referencia al Artificial Analysis Intelligence Index, **AAII v5.1**, con el máximo esfuerzo de razonamiento), **Claude Opus 5.6** ocupó el primer puesto con **65 puntos**, por delante de Claude Fable 5.2 (62), GPT-6.3 Astra (61) y Opus 5.5 (55).[7] **Claude Sonnet 5.6** subió 7 puntos desde Sonnet 5.5 (52) hasta **59 puntos**, empatando con Google Gemini 4 Neon.[7] AI Times también informó que Opus 5.6 lideró el índice de agentes de programación de Artificial Analysis (60 puntos frente a 59 de Gemini 4 Neon y 58 de Opus 5.5), elevó **FrontierPhysics** del 24 % al 34 % y redujo las alucinaciones en **AA-Omniscience** del 50 % al 31 %, aunque quedó por detrás de Gemini 4 Neon en AutomationBench 1.5 (63 % frente a 71 %).[7]

En las tablas publicadas por Anthropic, Opus 5.6 obtuvo un **73.0 %** en Terminal-Bench 4.1 y un **79.3 %** en Terminal-Bench-Science 0.1 (frente al 58.7 % anterior, superando ligeramente a GPT-6.3 Astra con un 78.9 %).[1][7] Anthropic señaló que en Claude Code, Opus 5.6 puede costar aproximadamente un 10 % más con la configuración predeterminada porque incorpora más herramientas al contexto, mientras que Sonnet 5.6 con esfuerzo bajo (Low) reduce el costo a la vez que supera a Sonnet 5.5.[1] AI Times añadió que Sonnet 5.6 detectó el 94 % de los errores introducidos intencionadamente en una prueba con un documento de 540 páginas (frente al 65 % de su predecesor).[7]

## Salvaguardas y aspectos no confirmados de Claude 5.6

A partir de una publicación sobre políticas del **18 de diciembre de 2026** del cofundador y director de escalamiento responsable (Responsible Scaling Officer), Sam McCandlish, Anthropic aplica salvaguardas ampliadas que bloquean la **investigación sobre preentrenamiento de grandes modelos de lenguaje (LLM)** comenzando con Opus 5.6, junto con ajustes de entrenamiento desde Fable 5.2 destinados a evitar que las capacidades de I+D en LLM avancen sustancialmente más allá de Opus 5.5.[8] La ingeniería de software convencional y el aprendizaje automático no relacionado con LLM (como los sistemas de recomendación o la prevención de fraudes) no son objeto de estas medidas.[8] En el lanzamiento, Anthropic señaló que las salvaguardas que cubren ciberseguridad, investigación restringida de IA y criptografía generalmente **redirigen ciertas solicitudes a un modelo anterior**, y reconoció que son conservadoras y pueden generar falsos positivos inicialmente.[1]

Al 24 de diciembre de 2026, Anthropic no ha publicado la tasa de aparición en entornos reales de `schema_enforcement_failed`, los costos promedio de reintento ni si el actual comportamiento de error 400 de Amazon Bedrock cambiará más adelante para coincidir con el motivo de detención de la API de Claude (el registro de cambios especifica "por ahora").[9][11] Las tasas reales de falsos positivos para el bloqueo de preentrenamiento de LLM y la fecha exacta de lanzamiento del modo rápido en Claude Platform nativa tampoco se han confirmado.[1][8]

## Preguntas frecuentes

### ¿Cuándo se lanzaron Claude Opus 5.6 y Claude Sonnet 5.6?

Anthropic lanzó ambos modelos simultáneamente el 21 de diciembre de 2026 en claude.ai, la API de Claude Platform, Claude Duet y AWS Bedrock. [1][2]

### ¿Cómo gestiona Structured Outputs v2 las discrepancias de esquema en Claude 5.6?

En la API directa de Claude, una discrepancia poco frecuente devuelve HTTP 200 con stop_reason "schema_enforcement_failed" (con cargo y sin reintento automático del SDK). En Amazon Bedrock, actualmente devuelve un error 400 o un error de transmisión. Los modelos anteriores (5.5 e inferiores) no devuelven schema_enforcement_failed. [9][11][12]

### ¿Cuánto cuestan Claude Opus 5.6 y Sonnet 5.6 en la API?

Los precios estándar no cambian respecto a la versión 5.5: Opus 5.6 cuesta $4 por millón de tokens de entrada y $20 por millón de tokens de salida, y Sonnet 5.6 cuesta $2 de entrada y $10 de salida en toda la ventana de contexto de 1 millón de tokens. La Batch API ofrece un descuento del 50 % tanto en tokens de entrada como de salida. [3]

### ¿Cuál es ahora el modelo predeterminado en el plan gratuito de claude.ai?

Claude Sonnet 5.6 es el nuevo modelo predeterminado en el plan gratuito (Free plan) de claude.ai. [1]

### ¿Claude Opus 5.6 requiere una retención de datos de 30 días en la API?

Sí. Anthropic designa a Claude Opus 5.6 como un Modelo Cubierto (Covered Model) en virtud de su política de seguridad del 9 de junio de 2026, lo que exige una retención de 30 días para instrucciones y salidas en todas las plataformas donde se ofrece. [6]

### ¿Qué salvaguardas de investigación de IA se aplican a Opus 5.6?

A partir de Opus 5.6, Anthropic bloquea la investigación de preentrenamiento de LLM y redirige ciertas solicitudes de ciberseguridad, investigación restringida de IA y criptografía a un modelo anterior. La programación general y el aprendizaje automático ajeno a los LLM no se ven afectados. [1][8]

## Frases citables

- Anthropic lanzó Claude Opus 5.6 y Claude Sonnet 5.6 el 21 de diciembre de 2026 en las plataformas de Anthropic, Claude Duet y AWS Bedrock. [1][2]
- El precio estándar de la API es de $4/$20 por millón de tokens para Opus 5.6 y de $2/$10 para Sonnet 5.6 en toda la ventana de contexto de 1 millón de tokens, con un 50 % de descuento mediante la Batch API. [3]
- Structured Outputs v2 en Claude Opus 5.6 y Sonnet 5.6 ya no garantiza la coincidencia con el esquema; la API directa de Claude devuelve HTTP 200 con stop_reason schema_enforcement_failed (facturado, sin reintento del SDK), mientras que Amazon Bedrock devuelve actualmente un error 400. [9][11]
- En la documentación oficial de solución de problemas de Claude, los resultados de la Batch API para schema_enforcement_failed llevan el tipo de resultado succeeded, y las herramientas del servidor pueden haberse ejecutado ya antes de reintentar. [11]
- Claude Mythos Preview y los modelos con numeración 5.5 o inferior no devuelven el motivo de detención schema_enforcement_failed. [12]
- El modo rápido de Opus 5.6 funciona hasta 2.5 veces más rápido a $8 de entrada y $40 de salida por millón de tokens en Google Cloud. [1]
- Según AI Times citando a AAII v5.1, Opus 5.6 obtuvo 65 puntos (n.º 1) y Sonnet 5.6 obtuvo 59, empatando con Gemini 4 Neon. [7]
- Claude Opus 5.6 está designado como Modelo Cubierto (Covered Model) sujeto a una retención de seguridad de 30 días de instrucciones y salidas en todas las plataformas. [6]

## Cronología

- 2026-06-09: Entra en vigor la política de retención de datos de 30 días de Anthropic para Modelos Cubiertos (Covered Models). [6]
- 2026-12-18: Anthropic anuncia salvaguardas ampliadas que bloquean la investigación de preentrenamiento de LLM a partir del próximo modelo Opus. [8]
- 2026-12-21: Claude Opus 5.6 y Claude Sonnet 5.6 se lanzan junto con Structured Outputs v2 (schema_enforcement_failed) y resúmenes de pensamiento sin transmisión en continuo. [1][2][9]
- 2027-01-03: Finalización programada de la promoción de fin de año de doble límite de uso de Anthropic (4 p. m. PT). [1]

## Fuentes

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. publicado 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (consultado 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. publicado 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (consultado 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (consultado 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (consultado 2026-12-24; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (consultado 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (consultado 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). publicado 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (consultado 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. publicado 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (consultado 2026-12-22; tier 3: official site)
9. Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. publicado 2026-12-21. https://claude.com/changelog/structured-outputs-v2 (consultado 2026-12-24; tier 3: official site)
10. Structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md (consultado 2026-12-24; tier 3: official site)
11. Troubleshooting structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting.md (consultado 2026-12-24; tier 3: official site)
12. Structured outputs on Claude 5.5 and earlier - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models.md (consultado 2026-12-24; tier 3: official site)

## Citar esta página

Mimirwiki. "Claude Opus 5.6 y Claude Sonnet 5.6." Versión 1540619d, 2026-12-24. https://mimirwiki.com/es/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/es/wiki/claude-5-6](https://mimirwiki.com/es/wiki/claude-5-6)
