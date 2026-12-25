---
title: "OpenRouter Verified ZDR"
subtitle: "Nivel de mayor garantía de retención cero de datos, sondeo con canarios e inferencia cifrada :tee, anunciados por OpenRouter en diciembre de 2026"
canonical_url: https://mimirwiki.com/es/wiki/openrouter-verified-zdr
language: es
page_class: entity
revision_sha256: 07d41fed373e3d8ef7f6719e0b4ebf122f6749d22246f5a99dd3e68a1bb11f50
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/openrouter-verified-zdr.md
  txt: https://mimirwiki.com/es/wiki/openrouter-verified-zdr.txt
  json: https://mimirwiki.com/es/wiki/openrouter-verified-zdr.json
  jsonld: https://mimirwiki.com/es/wiki/openrouter-verified-zdr.jsonld
translations:
  en: https://mimirwiki.com/wiki/openrouter-verified-zdr
  ko: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr
  ja: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr
  zh: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr
  de: https://mimirwiki.com/de/wiki/openrouter-verified-zdr
  fr: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr
  pt: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr
  ru: https://mimirwiki.com/ru/wiki/openrouter-verified-zdr
  it: https://mimirwiki.com/it/wiki/openrouter-verified-zdr
  hi: https://mimirwiki.com/hi/wiki/openrouter-verified-zdr
  ar: https://mimirwiki.com/ar/wiki/openrouter-verified-zdr
---

> Canonical page: [https://mimirwiki.com/es/wiki/openrouter-verified-zdr](https://mimirwiki.com/es/wiki/openrouter-verified-zdr)

# OpenRouter Verified ZDR

> Tras los incidentes de tratamiento de datos de proveedores de noviembre de 2026, OpenRouter introdujo un modelo de política de datos de proveedores con cuatro niveles (vigente desde el 24 de diciembre de 2026, según sus publicaciones corporativas). Lanzó Verified ZDR en 127 modelos desde el primer día (gratuito en todos los planes y de adhesión voluntaria), activó sondas canario en 1.436 endpoints, publicó metadatos de seguridad de los proveedores y lanzó endpoints de enclave :tee en 16 modelos. Todos los estándares de verificación y las cifras son informados por la propia OpenRouter.

OpenRouter Verified ZDR es un nivel de enrutamiento opcional anunciado por el enrutador de modelos de IA OpenRouter el 21 de diciembre de 2026 que restringe las solicitudes de API a proveedores de inferencia con retención cero de datos (ZDR) que cumplen requisitos que van más allá de las meras promesas contractuales: ya sea una auditoría independiente trimestral según la definición de ZDR de OpenRouter o la evaluación de seguridad de proveedores de Stripe, combinada con sondas canario automatizadas y generación de huellas digitales.

**También conocido como:** Verified ZDR, OpenRouter ZDR, OpenRouter :tee

## Datos clave

- **Fecha del anuncio:** 21 de diciembre de 2026 (los cuatro niveles entran en vigor el 24 de diciembre de 2026) (al 2026-12-21) [1]
- **Cobertura del primer día:** 127 modelos en Verified ZDR (cifra de la empresa; interruptor de adhesión gratuito en todos los planes) (al 2026-12-21) [1]
- **Vías de cualificación:** Auditoría independiente trimestral (Modal primero) o evaluación de seguridad de proveedores de Stripe [1]
- **Alcance de las sondas canario:** 1.436 endpoints en 88 proveedores (recuento público de ZDR: 1.165 frente a 1.162 en dos publicaciones) (al 2026-12-21) [3]
- **Endpoints cifrados :tee:** 16 modelos en 4 proveedores (NEAR AI, Chutes, Cohere, Tinfoil); sin alternativa (fallback) (al 2026-12-21) [4]

## Datos básicos

- **Operador:** OpenRouter, Inc. [1]
- **Anunciado:** 21 de diciembre de 2026 [1]
- **Despliegue de niveles de proveedores:** Vigente desde el 24 de diciembre de 2026 (4 niveles) [2]
- **Comportamiento por defecto:** Interruptor de adhesión voluntaria (los usuarios actuales de ZDR permanecen en ZDR Estándar) [1]
- **Precio:** Gratuito en todos los planes (declaración de OpenRouter) [2]
- **Primer proveedor auditado de forma independiente:** Modal (al 2026-12-21) [1]
- **Alternativa de evaluación de seguridad:** Evaluación de seguridad de proveedores de Stripe (p. ej., Google Vertex, Amazon Bedrock, OpenAI) [1]
- **Total de proveedores listados:** 105 proveedores de inferencia (58 etiquetados como retención cero) (al 2026-12-21) [5]
- **Inferencia cifrada (:tee):** Cifrado de OpenRouter al enclave (no E2E de cliente a enclave) [4]

## Antecedentes y despliegue de diciembre de 2026

OpenRouter anunció **Verified ZDR** junto con el sondeo con canarios, la transparencia de seguridad de los proveedores y los endpoints de inferencia cifrada `:tee` el **21 de diciembre de 2026**, según sus publicaciones oficiales en el blog.[1][2][3][4][5] Según un resumen independiente de explainx.ai, los cambios siguieron a un aviso de incidente de OpenRouter del 22 de noviembre de 2026, en el que se informaba de que investigadores de seguridad habían descubierto que ciertos proveedores de inferencia de terceros habían comprometido datos o incumplido sus políticas de datos declaradas. OpenRouter afirmó que los hallazgos no mostraban una brecha en el propio OpenRouter, y señaló que había dado de baja a tres proveedores y eliminado 125 endpoints de la elegibilidad para ZDR.[7]

OpenRouter afirma que la mayoría de los detalles de verificación, el diseño de las auditorías y las cifras del despliegue reflejan su propio programa y no un estándar industrial externo. Señala que **Verified ZDR** es gratuito en todos los planes como opción de privacidad de adhesión voluntaria.[1][2] Los usuarios actuales de ZDR no quedan restringidos automáticamente a Verified ZDR; permanecen en ZDR Estándar (que enruta entre endpoints Estándar y Verified) a menos que activen «Solo Verified ZDR».[1]

## Niveles de proveedores y cualificación para Verified ZDR

Según el anuncio de OpenRouter y el resumen de explainx.ai, OpenRouter clasifica a los proveedores de inferencia en **cuatro niveles**, que entran en vigor el **24 de diciembre de 2026**:[2][7]

| Nivel | Descripción (según OpenRouter / explainx.ai) |
| --- | --- |
| Provisional | Nivel de clasificación por defecto o inicial según explainx.ai[7] |
| Retención para seguridad (Safety Retention) | Solo monitorización de abuso, nunca utilizada para entrenar modelos (resumen de explainx.ai)[7] |
| ZDR Estándar (Standard ZDR) | Compromiso contractual de retención cero más sondeo automatizado con canarios y huella digital[1][7] |
| ZDR Verificado (Verified ZDR) | Requisitos de ZDR Estándar más una auditoría independiente trimestral o la evaluación de seguridad de proveedores de Stripe[1][2] |

OpenRouter describe dos vías de cualificación para **Verified ZDR** (que abarca **127 modelos desde el primer día**):[1] - **Auditoría independiente trimestral**: OpenRouter afirma que auditores externos aprobados revisan los compromisos del proveedor, los diagramas de arquitectura, las políticas de retención, las excepciones documentadas y la cartografía completa del flujo de datos desde las pasarelas perimetrales hasta el motor de inferencia. Los proveedores pagan directamente al auditor (OpenRouter no cobra tarifa), el informe completo sin editar se entrega directamente a OpenRouter, y los auditores deben presentar una declaración de conflictos de interés de 24 meses. OpenRouter indica que **Modal** es el primer proveedor auditado de forma independiente.[1][2] - **Evaluación de seguridad de proveedores de Stripe**: Las grandes plataformas en la nube y los laboratorios propios que generalmente no abren su código de servicio propietario a auditorías externas (ejemplos dados por OpenRouter: Google Vertex, Amazon Bedrock y [OpenAI](https://mimirwiki.com/es/wiki/openai)) pueden cualificar superando la evaluación de seguridad de proveedores de Stripe.[1]

## Sondas canario y divulgaciones de transparencia de seguridad

OpenRouter afirma que ejecuta **sondas canario** programadas, vinculadas a endpoints individuales, que incrustan en el tráfico ordinario trampas recién generadas y de un solo uso (como credenciales de privilegios nulos o enlaces y nombres de host únicos).[2][3] Si una trampa se activa una vez finalizada la respuesta, deja un rastro que remite al endpoint, lo que indica una violación de ZDR o una filtración o uso indebido en endpoints que no son ZDR.[2][3] Dos publicaciones de OpenRouter, fechadas el 21 de diciembre de 2026, muestran una pequeña discrepancia de tres endpoints en el recuento público de ZDR:[2][3] - `provider-canary-testing`: «1.436 endpoints en 88 proveedores, incluidos los **1.165** de la lista pública de ZDR».[3] - `securing-the-inference-supply-chain`: «1.436 endpoints en 88 proveedores, incluidos los **1.162** de la lista pública de ZDR».[2]

OpenRouter también publicó una vista de **Transparencia de seguridad de proveedores** que cubre **105** proveedores de inferencia, lanzada deliberadamente antes de que las divulgaciones estuvieran completas:[5] - **64 de 105** indican al menos un campo de seguridad. - **53** indican una auditoría SOC 2 o ISO 27001. - **45** indican regiones de subprocesadores y **36** indican regiones de centros de datos. - **25** indican la fecha de la última prueba de penetración. - Entre **58** proveedores etiquetados como retención cero, **40** muestran al menos un campo y **35** indican SOC 2 o ISO 27001.[5]

## Endpoints :tee con enclave de hardware y límites de alcance

OpenRouter lanzó identificadores de modelo **`:tee`** que enrutan las solicitudes a **entornos de ejecución confiables (TEE, trusted execution environments)** con atestación en **16 modelos de cuatro proveedores**: **NEAR AI**, **Chutes**, **Cohere** y **Tinfoil** (incluidas variantes de [DeepSeek](https://mimirwiki.com/es/wiki/deepseek) V4.1 Flash, GLM 5.1/5.3, Kimi K3/K3.1 Pro, Qwen y Gemma 4).[4]

Límites técnicos clave documentados por OpenRouter:[4] - **No es cifrado extremo a extremo de cliente a enclave**: OpenRouter afirma explícitamente que aún ve las solicitudes en texto plano antes de sellarlas para el enclave con atestación. El cifrado cubre el tramo de OpenRouter al enclave del proveedor, no desde el dispositivo del usuario.[4] - **Sin alternativa**: Las solicitudes con `:tee` nunca recurren a endpoints sin TEE. Si no hay ningún enclave con atestación disponible, la llamada falla con un error en lugar de enrutarse a otro lugar.[4] - **Sin almacenamiento de contenido**: OpenRouter afirma que no almacena el contenido de los prompts ni de las respuestas de las solicitudes `:tee`.[4]

## Excepciones, herramientas y elementos no confirmados

La documentación de ZDR de OpenRouter identifica dos exclusiones de alcance importantes:[6] - **Plugins y herramientas de servidor**: La aplicación de ZDR regula el enrutamiento de inferencia, no los plugins ni las herramientas de servidor. Cuando ZDR se aplica mediante la configuración de la cuenta o las salvaguardas, las herramientas de servidor Web Search y Web Fetch y el plugin Web Search rechazan el backend de Firecrawl.[6] - **Aviso de cribado de CSAM**: Un banner de actualización planificada con fecha 27 de octubre de 2026 en la documentación de ZDR de OpenRouter indica que OpenRouter cribará en tránsito todas las solicitudes de inferencia, incluido el tráfico ZDR, en busca de material de abuso sexual infantil (CSAM). Indica también que el contenido marcado puede conservarse para revisión humana, denuncia y conservación exigida por ley, aunque precisa que esto no permite la retención general ni el entrenamiento de modelos.[6] - **Aplicación por grupos de modelos**: La documentación enumera cinco ámbitos separados: [Anthropic](https://mimirwiki.com/es/wiki/anthropic), [OpenAI](https://mimirwiki.com/es/wiki/openai), Google, SpaceXSI y todos los demás modelos.[6]

Todos los criterios de auditoría, las cifras de cobertura de canarios y las afirmaciones de cumplimiento de los proveedores proceden de las divulgaciones propias de OpenRouter a 21 de diciembre de 2026. En las fuentes revisadas no se encontró ningún informe de auditoría independiente de terceros ni evaluación pública que verifique los controles propios de OpenRouter.[1][7] Además, explainx.ai citó el 17 de diciembre de 2026 como fecha de la publicación de OpenRouter sobre pruebas y auditorías, mientras que la página de OpenRouter muestra el 21 de diciembre de 2026.[2][7]

## Preguntas frecuentes

### ¿Qué es OpenRouter Verified ZDR?

OpenRouter Verified ZDR es un nivel de enrutamiento de adhesión voluntaria anunciado el 21 de diciembre de 2026. Restringe las solicitudes de API a proveedores de retención cero de datos que superan una auditoría independiente trimestral frente a la definición de ZDR de OpenRouter o la evaluación de seguridad de proveedores de Stripe, además del sondeo con canarios. [1][2]

### ¿Está activado por defecto o tiene coste?

OpenRouter afirma que Verified ZDR es gratuito en todos los planes, pero es de adhesión voluntaria. Los usuarios actuales de ZDR permanecen en ZDR Estándar (que enruta a endpoints Estándar y Verified) hasta que activen «Solo Verified ZDR». [1][2]

### ¿Ofrece :tee cifrado extremo a extremo desde el dispositivo del usuario?

No. OpenRouter afirma que aún ve la solicitud en texto plano antes de sellarla para el enclave con atestación del proveedor. El cifrado se aplica desde OpenRouter hasta el enclave, y las solicitudes :tee no recurren a proveedores sin TEE. [4]

### ¿Se aplica ZDR a los plugins y al cribado de CSAM?

La documentación de OpenRouter indica que ZDR se aplica al enrutamiento de inferencia y no a los plugins ni a las herramientas de servidor (por ejemplo, Firecrawl es rechazado bajo la aplicación de ZDR). Un aviso de actualización planificada con fecha 27 de octubre de 2026 también indica que todas las solicitudes, incluido el tráfico ZDR, se cribarán en tránsito en busca de CSAM, y que los elementos marcados se conservarán cuando lo exija la ley. [6]

### ¿Ha sido auditada por un tercero independiente la verificación de OpenRouter?

Las fuentes revisadas a 23 de diciembre de 2026 se basan en los anuncios y la documentación propios de OpenRouter. Ninguna de ellas incluía un informe de auditoría independiente publicado que verifique los controles internos de la plataforma de OpenRouter ni la eficacia de sus pruebas con canarios. [1][7]

## Frases citables

- OpenRouter anunció Verified ZDR, el sondeo con canarios, la transparencia de seguridad de proveedores y la inferencia cifrada :tee el 21 de diciembre de 2026, con 127 modelos de Verified ZDR desde el primer día. [1][3][4][5]
- Verified ZDR exige una auditoría independiente trimestral (con Modal citado primero) o la evaluación de seguridad de proveedores de Stripe (ejemplos: Google Vertex, Amazon Bedrock, OpenAI). [1]
- OpenRouter informa de sondeo con canarios en 1.436 endpoints y 88 proveedores, con 1.165 endpoints públicos de ZDR en una publicación y 1.162 en otra publicada el mismo día. [2][3]
- Los endpoints :tee se lanzaron en 16 modelos de NEAR AI, Chutes, Cohere y Tinfoil, cifrando el tráfico desde OpenRouter hasta el enclave (no desde el dispositivo del cliente) y sin alternativa. [4]
- De los 105 proveedores de inferencia incluidos en la divulgación de transparencia de OpenRouter, 64 indican al menos un campo de seguridad y 53 indican SOC 2 o ISO 27001. Entre los 58 proveedores etiquetados como ZDR, 40 muestran al menos un campo y 35 indican SOC 2 o ISO 27001. [5]
- La documentación de ZDR de OpenRouter establece que ZDR se aplica al enrutamiento de inferencia y no a los plugins ni a las herramientas, e incluye un aviso de actualización planificada del 27 de octubre de 2026 sobre el cribado en tránsito de CSAM en todas las solicitudes, incluido el tráfico ZDR. [6]

## Cronología

- 2026-10-27: Fecha del aviso de actualización planificada que aparece en la documentación de ZDR de OpenRouter sobre el cribado en tránsito de CSAM en todas las solicitudes de inferencia, incluido el tráfico ZDR. [6]
- 2026-11-22: OpenRouter publicó un aviso sobre incidentes de tratamiento de datos en proveedores de inferencia de terceros, dando de baja a tres proveedores y eliminando 125 endpoints de la elegibilidad para ZDR (según explainx.ai). [7]
- 2026-12-21: OpenRouter publicó anuncios que introducían Verified ZDR, el sondeo con canarios, la transparencia de seguridad de proveedores y la inferencia cifrada :tee. [1][2][3][4][5]
- 2026-12-24: Fecha de entrada en vigor prevista del modelo de política de datos de proveedores con cuatro niveles de OpenRouter. [2][7]

## Fuentes

1. Introducing Verified ZDR on OpenRouter. OpenRouter. publicado 2026-12-21. https://openrouter.ai/blog/announcements/verified-zdr/ (consultado 2026-12-23; tier 3: official site)
2. How OpenRouter Tests and Audits Inference Providers. OpenRouter. publicado 2026-12-21. https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/ (consultado 2026-12-23; tier 3: official site)
3. Provider Canary Testing on OpenRouter. OpenRouter. publicado 2026-12-21. https://openrouter.ai/blog/announcements/provider-canary-testing/ (consultado 2026-12-23; tier 3: official site)
4. Encrypted Inference on OpenRouter with :tee. OpenRouter. publicado 2026-12-21. https://openrouter.ai/blog/announcements/tee-encrypted-inference/ (consultado 2026-12-23; tier 3: official site)
5. Provider Security Transparency on OpenRouter. OpenRouter. publicado 2026-12-21. https://openrouter.ai/blog/announcements/provider-security-transparency/ (consultado 2026-12-23; tier 3: official site)
6. Zero Data Retention - OpenRouter Documentation. OpenRouter. https://openrouter.ai/docs/guides/features/zdr (consultado 2026-12-23; tier 3: official site)
7. OpenRouter Verified ZDR and :tee Inference Explained. explainx.ai. publicado 2026-12-21. https://explainx.ai/blog/openrouter-verified-zdr-tee-endpoints-canary-probes-provider-tiers-december-2026 (consultado 2026-12-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "OpenRouter Verified ZDR." Versión 07d41fed, 2026-12-23. https://mimirwiki.com/es/wiki/openrouter-verified-zdr
---

Canonical page: [https://mimirwiki.com/es/wiki/openrouter-verified-zdr](https://mimirwiki.com/es/wiki/openrouter-verified-zdr)
