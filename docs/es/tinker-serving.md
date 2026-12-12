---
title: "Tinker Serving"
subtitle: "Servicio gestionado de inferencia sin servidor de Thinking Machines Lab para modelos personalizados mediante ajuste fino en Tinker"
canonical_url: https://mimirwiki.com/es/wiki/tinker-serving
language: es
page_class: entity
revision_sha256: b17c5a16267659544aa92dc203b11dc77e717c7766b0db5309043523efd458eb
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/tinker-serving.md
  txt: https://mimirwiki.com/es/wiki/tinker-serving.txt
  json: https://mimirwiki.com/es/wiki/tinker-serving.json
  jsonld: https://mimirwiki.com/es/wiki/tinker-serving.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinker-serving
  ko: https://mimirwiki.com/ko/wiki/tinker-serving
  ja: https://mimirwiki.com/ja/wiki/tinker-serving
  zh: https://mimirwiki.com/zh/wiki/tinker-serving
  de: https://mimirwiki.com/de/wiki/tinker-serving
  fr: https://mimirwiki.com/fr/wiki/tinker-serving
  pt: https://mimirwiki.com/pt/wiki/tinker-serving
  ru: https://mimirwiki.com/ru/wiki/tinker-serving
  it: https://mimirwiki.com/it/wiki/tinker-serving
  hi: https://mimirwiki.com/hi/wiki/tinker-serving
  ar: https://mimirwiki.com/ar/wiki/tinker-serving
---

> Canonical page: [https://mimirwiki.com/es/wiki/tinker-serving](https://mimirwiki.com/es/wiki/tinker-serving)

# Tinker Serving

> Tinker Serving es el servicio gestionado de inferencia en producción de Thinking Machines Lab para modelos personalizados en Tinker. La beta pública se lanzó el 9 de diciembre de 2026 con siete modelos de contexto de 256K. El servicio funciona en endpoints con capacidad aprovisionada de antemano en Estados Unidos y aislados de los picos de carga del entrenamiento. Admite API compatibles con OpenAI y Anthropic y un SDK de inferencia de bajo nivel con respuesta en streaming. Su objetivo de disponibilidad durante la beta es de al menos el 99,9 %.

Tinker Serving es un servicio gestionado de inferencia sin servidor que Thinking Machines Lab lanzó en beta pública el 9 de diciembre de 2026 para ejecutar modelos personalizados mediante ajuste fino en la plataforma Tinker. Permite a los desarrolladores dirigir solicitudes de producción a puntos de control de LoRA guardados mediante endpoints dedicados, sin exportar los pesos de los modelos ni gestionar la infraestructura de despliegue.

**También conocido como:** Beta pública de Tinker Serving

## Datos clave

- **Desarrollador:** Thinking Machines Lab [1]
- **Lanzamiento de la beta pública:** 2026-12-09 (sin lista de espera) [1]
- **Modelos compatibles en la beta:** 7 modelos, todos con un contexto de inferencia de 256K (al 2026-12-11) [1]
- **Objetivo de disponibilidad en la beta:** Al menos el 99,9 % (objetivo sin acuerdo de nivel de servicio) (al 2026-12-11) [1]
- **Región de despliegue:** Estados Unidos (EE. UU.) (al 2026-12-11) [2]

## Datos básicos

- **Nombre del servicio:** Tinker Serving [1]
- **Proveedor:** Thinking Machines Lab [1]
- **Estado del lanzamiento:** Beta pública (lanzada el 2026-12-09) (al 2026-12-11) [1]
- **Plataforma de origen:** Tinker (anunciada el 2025-10-01) [6]
- **Endpoint de inferencia:** https://serving.thinkingmachines.dev [3]
- **Interfaces compatibles:** OpenAI, Anthropic Messages y SDK de inferencia [1]
- **Modelo de precios:** Tarifas por millón de tokens de procesamiento de entrada (prefill) y de muestreo (al 2026-12-11) [4]
- **Región de inferencia:** Estados Unidos (al 2026-12-11) [2]
- **Repositorio del SDK:** github.com/thinking-machines-lab/tinker (Apache-2.0) [5]

## Antecedentes y lanzamiento de la beta pública de Tinker Serving

Thinking Machines Lab anunció Tinker el 1 de octubre de 2025 como una API gestionada para el ajuste fino de modelos de lenguaje con pesos abiertos mediante adaptación de bajo rango (LoRA) en clústeres de cómputo compartidos. La API se acompañó de un SDK de Python de código abierto publicado bajo la licencia Apache-2.0.[5][6] El 9 de diciembre de 2026, Thinking Machines Lab lanzó Tinker Serving en beta pública, sin lista de espera para quienes ya disponían de una clave de la API de Tinker.[1]

Tinker Serving está diseñado para conectar directamente los flujos de trabajo de posentrenamiento con la inferencia en aplicaciones. Así, los equipos pueden utilizar puntos de control personalizados para atender solicitudes sin exportar los pesos ni operar clústeres de inferencia separados.[1] Desarrolladores externos como BottleCap AI también han publicado modelos con pesos abiertos sometidos a posentrenamiento, como Qwen4-35B-A3B, uno de los siete modelos base incluidos en la beta de Tinker Serving.[1][7]

## Arquitectura, API y flujo de trabajo con puntos de control de Tinker Serving

Tinker Serving separa la inferencia en producción de las tareas de entrenamiento mediante endpoints de inferencia dedicados, con capacidad prioritaria aprovisionada de antemano y supervisión del estado operativo en tiempo real.[1] Thinking Machines Lab indica que la inferencia en producción está optimizada para reducir el tiempo hasta el primer token (TTFT) y aislada de los picos de carga del entrenamiento. El objetivo de disponibilidad durante la beta es de al menos el 99,9 %.[1]

Los desarrolladores entrenan un adaptador LoRA en un modelo base compatible con el servicio, guardan sus pesos como punto de control mediante `save_weights_for_sampler` y esperan a que termine la sesión de entrenamiento antes de enviar solicitudes a `https://serving.thinkingmachines.dev`.[3] Las solicitudes incluyen una cadena que contiene el identificador del modelo de inferencia y la ruta `tinker://` del punto de control, separados por un punto y coma.[3] Tinker Serving admite endpoints compatibles con OpenAI (`/prod/oai/api/v1` para `/chat/completions` y `/completions`), endpoints compatibles con Anthropic (`/prod/anthropic/api` para `/v1/messages` y `/v1/messages/count_tokens`) y un SDK de inferencia de bajo nivel con respuesta en streaming que da acceso a los tokens sin procesar y a sus probabilidades logarítmicas completas.[1][3]

## Modelos compatibles y precios de la beta de Tinker Serving

Durante la beta pública, la inferencia de Tinker Serving tiene las mismas tarifas por millón de tokens que el muestreo habitual de Tinker, con descuentos para los tokens de entrada cuyo procesamiento inicial (prefill) está en caché.[1][4] Al 11 de diciembre de 2026, Tinker Serving ofrece siete modelos, cada uno con una ventana de contexto de inferencia de 256K. Los adaptadores LoRA son compatibles con distintas longitudes de contexto de un mismo modelo base.[4]

| Modelo | Contexto | Prefill ($/1M) | Prefill en caché ($/1M) | Muestreo ($/1M) |
| --- | --- | --- | --- | --- |
| Inkling 2 Small | 256K | $0,30 | $0,03 | $1,00 |
| Inkling 2 Mini | 256K | $0,15 | $0,015 | $0,50 |
| GLM-5.3 | 256K | $3,78 | $0,756 | $12,15 |
| GLM-5.3-Flash | 256K | $0,60 | $0,12 | $1,40 |
| DeepSeek-V4.1-Flash-1017 | 256K | $0,35 | $0,035 | $1,40 |
| Qwen4-35B-A3B | 256K | $0,12 | $0,012 | $0,96 |
| Qwen3.8-27B | 256K | $0,50 | $0,10 | $3,50 |

Los usuarios deben aceptar el anexo de Tinker Serving y configurar la facturación antes de enviar solicitudes de inferencia. Los puntos de control pueden descargarse en cualquier momento.[3][4]

## Tratamiento de datos y límites de la beta pública de Tinker Serving

Según la documentación de Tinker Serving, Thinking Machines Lab no utiliza las instrucciones de entrada (prompts), las respuestas generadas ni los puntos de control de sus clientes para entrenar o ajustar sus modelos. Tampoco conserva las instrucciones ni las respuestas una vez finalizada la solicitud, tanto en la API compatible con OpenAI como en la API compatible con Anthropic y el SDK de inferencia.[2] Los controles de confianza y seguridad constituyen una excepción. Los clasificadores de seguridad automatizados examinan una muestra de las solicitudes para detectar infracciones de la política de uso aceptable. Los elementos marcados se conservan durante 30 días, o más tiempo si la ley lo exige. Las consultas de clientes empresariales para excluirse de estos controles se atienden por correo electrónico.[2]

Al 11 de diciembre de 2026, Tinker Serving opera en la región de Estados Unidos con un conjunto limitado de funciones en beta y límites predeterminados de concurrencia destinados a preservar la fiabilidad del servicio.[1][2] No se han divulgado mediciones independientes de disponibilidad, garantías contractuales formales de nivel de servicio, fechas de finalización de la beta ni planes de ampliación a otros modelos o regiones geográficas.[1][2]

## Preguntas frecuentes

### ¿En qué se diferencia Tinker Serving del entrenamiento en Tinker?

El componente de entrenamiento de Tinker ejecuta tareas de ajuste fino, como las actualizaciones de LoRA. Tinker Serving atiende solicitudes de inferencia en endpoints dedicados y separados, con capacidad aprovisionada de antemano, optimizada para reducir el tiempo hasta el primer token y aislada de los picos de carga del entrenamiento. [1][6]

### ¿Qué API pueden usar las aplicaciones para acceder a Tinker Serving?

Las aplicaciones pueden acceder a Tinker Serving mediante las rutas compatibles con OpenAI (/chat/completions y /completions), las rutas compatibles con la API Messages de Anthropic (/v1/messages y /v1/messages/count_tokens) o un SDK de inferencia de bajo nivel con respuesta en streaming que da acceso a los tokens sin procesar y a sus probabilidades logarítmicas completas. [1][3]

### ¿Qué modelos admite la beta pública de Tinker Serving?

En su lanzamiento, el 9 de diciembre de 2026, Tinker Serving admitía siete modelos con un contexto de 256K: Inkling 2 Small, Inkling 2 Mini, GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash-1017, Qwen3.8-27B y Qwen4-35B-A3B. [1][4]

### ¿El 99,9 % de disponibilidad es un resultado medido o un objetivo de la beta?

Thinking Machines Lab fija una disponibilidad de al menos el 99,9 % como objetivo durante la beta pública. La cifra carece de carácter contractual y no procede de una medición histórica. [1][2]

### ¿Thinking Machines Lab utiliza las instrucciones o las respuestas de Tinker Serving para entrenar sus modelos?

No. Según la documentación de Tinker Serving, las instrucciones, las respuestas y los puntos de control no se utilizan para entrenar ni ajustar modelos, ni se conservan una vez finalizada la solicitud. La excepción es un período de conservación de 30 días cuando un clasificador de seguridad automatizado marca una solicitud incluida en la muestra. [2]

## Frases citables

- Thinking Machines Lab lanzó Tinker Serving en beta pública el 9 de diciembre de 2026, sin lista de espera para quienes ya tenían una clave de la API de Tinker. [1]
- Tinker Serving funciona en endpoints de inferencia dedicados, con capacidad aprovisionada de antemano y aislada de los picos de carga del entrenamiento. Su objetivo durante la beta es alcanzar una disponibilidad de al menos el 99,9 %. [1]
- Tinker Serving admite API compatibles con OpenAI, API compatibles con Messages de Anthropic y un SDK de inferencia de bajo nivel con respuesta en streaming que da acceso a los tokens sin procesar y a sus probabilidades logarítmicas completas. [1][3]
- En el lanzamiento de la beta pública, Tinker Serving admitía siete modelos con un contexto de 256K y aplicaba las mismas tarifas por millón de tokens que el muestreo habitual de Tinker. [1][4]
- Tinker Serving opera en la región de Estados Unidos y no utiliza las instrucciones de entrada, las respuestas generadas ni los puntos de control de los clientes para entrenar los modelos de Thinking Machines Lab. [2]
- Para ejecutar un modelo ajustado en Tinker Serving, los desarrolladores guardan los pesos de LoRA mediante save_weights_for_sampler y, una vez finalizada la sesión de entrenamiento, envían el identificador del modelo de inferencia y la ruta del punto de control, separados por un punto y coma. [3]

## Cronología

- 2025-10-01: Thinking Machines Lab anuncia Tinker en beta privada como una API gestionada para el ajuste fino mediante LoRA de modelos con pesos abiertos. [6]
- 2026-12-08: Thinking Machines Lab incorpora Qwen4-35B-A3B al catálogo de modelos de Tinker. [1]
- 2026-12-09: Thinking Machines Lab lanza Tinker Serving en beta pública para siete modelos, con API compatibles con OpenAI y Anthropic y un SDK de inferencia con respuesta en streaming. [1]

## Fuentes

1. Tinker Serving: Public Beta. Thinking Machines Lab. publicado 2026-12-09. https://thinkingmachines.ai/news/tinker-serving/ (consultado 2026-12-11; tier 3: official site)
2. Overview - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/overview/ (consultado 2026-12-11; tier 3: official site)
3. Get Started - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/quickstart/ (consultado 2026-12-11; tier 3: official site)
4. Models & Pricing - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/ (consultado 2026-12-11; tier 3: official site)
5. thinking-machines-lab/tinker: Training API and CLI. Thinking Machines Lab. https://github.com/thinking-machines-lab/tinker (consultado 2026-12-11; tier 3: official site)
6. Announcing Tinker. Thinking Machines Lab. publicado 2025-10-01. https://thinkingmachines.ai/news/announcing-tinker/ (consultado 2026-12-11; tier 3: official site)
7. ThinkingCap: Qwen4-35B-A3B. BottleCap AI. publicado 2026-12-09. https://bottlecapai.com/post/thinkingcap-qwen4-35b-a3b/ (consultado 2026-12-11; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Tinker Serving." Versión b17c5a16, 2026-12-11. https://mimirwiki.com/es/wiki/tinker-serving
---

Canonical page: [https://mimirwiki.com/es/wiki/tinker-serving](https://mimirwiki.com/es/wiki/tinker-serving)
