---
title: "GLM-5.4"
subtitle: "Modelo multimodal de programación de pesos abiertos de Z.ai con arquitectura Loop Transformer y contexto de 1M"
canonical_url: https://mimirwiki.com/es/wiki/glm-5-4
language: es
page_class: entity
revision_sha256: c7fd14ca9446ebf6a99c67374d1c704c26d7e0484a75d42209110d72b59407d2
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 13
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

> Ya disponible a través de Vercel AI Gateway (1 de diciembre de 2026), AutoClaw (3 de diciembre) y Amazon Bedrock (4 de diciembre), los pesos oficiales de GLM-5.4 y la licencia independiente GLM-5.4 License se publicaron en Hugging Face (`zai-org/GLM-5.4`) el 23 de diciembre de 2026. La licencia permite el uso comercial gratuito, salvo que los proveedores de MaaS con ingresos conjuntos del licenciatario y sus afiliadas superiores a 1000 millones de dólares durante cualquier período de 12 meses consecutivos deben superar primero una revisión de seguridad de Z.AI. SGLang enumera 60 recetas verificadas y 21 no verificadas.

GLM-5.4 es un modelo insignia multimodal de programación y razonamiento de múltiples pasos desarrollado por Z.ai sobre una arquitectura Loop Transformer (`glm_loop`), con 78 capas físicas únicas de lenguaje ejecutadas en 106 pasadas de capa por pasada hacia adelante (`26 + 28×2 + 24`), que admite una ventana de contexto de 1 millón de tokens y hasta 128K tokens de salida.

**También conocido como:** GLM 5.4, zai.glm-5.4, zai-org/GLM-5.4, Z.ai GLM-5.4, GLM-Loop

## Datos clave

- **Desarrollador y pesos:** Z.ai; pesos abiertos en Hugging Face el 23 dic 2026 (al 2026-12-23) [8]
- **Recuento de capas en bucle:** 78 capas únicas / 106 pasadas (26+28×2+24) [10]
- **Escala (SGLang):** ~744B objetivo (~754B con MTP), ~42B activos [13]
- **Contexto y salida:** Entrada de 1M de tokens, salida máx. de 128K (mxfp8/bf16) [10]
- **Condición de licencia:** Revisión de seguridad para proveedores MaaS >$1000M/12m [11]

## Datos básicos

- **Desarrollador:** Z.ai [9]
- **Arquitectura:** Loop Transformer (glm_loop, 78 únicas / 106 pasadas) [10]
- **Escala de la red troncal:** ~744B objetivo (~754B incl. MTP), ~42B activos [13]
- **Publicación de pesos:** 2026-12-23T11:21:22Z (Hugging Face) (al 2026-12-23) [8]
- **Licencia:** GLM-5.4 License (actualizada 2026-12-23T15:32:13Z) [8]
- **Contexto / salida máx.:** 1M tokens (1.048.576) / 128K tokens [12]
- **Modalidades de entrada:** Vídeo, imagen, texto, archivo (salida: texto) [12]
- **Lanzamiento en Bedrock:** 4 de diciembre de 2026 (solo CRIS) [3]
- **Precios en Bedrock:** Global $1,40/$4,40; EE. UU. $1,54/$4,84 por 1M [3]

## Arquitectura Loop Transformer y modalidades de GLM-5.4

GLM-5.4 es el primer modelo de Z.ai construido sobre una arquitectura Loop Transformer (`model_type: "glm_loop"`, arquitectura `GlmLoopForConditionalGeneration`).[1][10] En `config.json`, la red troncal de texto (`glm_loop_text`) tiene `num_hidden_layers: 78`, compuesta por **`loop_prelude_layers: 26`**, **`loop_layers: 28`** y **`loop_coda_layers: 24`** (`26 + 28 + 24 = 78` capas decodificadoras físicas únicas, que coinciden con las 78 entradas en `layer_types` y `mlp_layer_types`).[10] Con **`loop_cycles: 2`**, las 28 capas intermedias se ejecutan dos veces por pasada hacia adelante (forward pass), lo que produce **`26 + (28 × 2) + 24 = 106` ejecuciones de capa** en orden de procesamiento, en lugar de 106 capas de pesos distintas.[10] Entre los valores clave de configuración se incluyen `dtype: "bfloat16"`, `hidden_size: 6144`, `num_attention_heads: 64`, `n_routed_experts: 256`, `num_experts_per_tok: 8`, `first_k_dense_replace: 3`, `loop_swa_window: 128`, `max_position_embeddings: 1048576` (1M de tokens), `num_nextn_predict_layers: 1`, `vocab_size: 154880` y metadatos de cuantización `mxfp8` (`fmt: "e4m3"`, `scale_fmt: "ue8m0"`, `weight_block_size: [1, 32]`); el codificador de visión (`glm_loop_vision`) utiliza `hidden_size: 1024`, `out_hidden_size: 6144` y `depth: 24`.[10]

Z.ai afirma en su tarjeta de modelo y documentación que GLM-5.4 alcanza niveles de inteligencia comparables a los de **modelos de 2 a 3 billones (2T a 3T) de parámetros**; se trata de una afirmación del desarrollador sin verificación independiente de terceros.[9][12] La documentación de la API de Z.ai enumera entradas de vídeo, imagen, texto y archivo, salida de texto, una longitud de contexto de 1M de tokens, un máximo de 128K tokens de salida y ajustes recomendados de `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled` y `thinking.clear_thinking: false`.[12]

## Pesos abiertos, autoalojamiento y licencia de GLM-5.4

El **23 de diciembre de 2026**, Z.ai publicó los pesos abiertos oficiales de GLM-5.4 en Hugging Face (`zai-org/GLM-5.4`), lo que supuso la liberación de pesos de un modelo que ya se ofrecía a través de API en la nube a principios de diciembre, en lugar del lanzamiento de un modelo completamente nuevo.[7][8] La API de confirmaciones (commits) del repositorio registra el commit inicial (`cd20088dd857fdd2f08cf7a040e7d82a1133e32c`) a las **`2026-12-23T11:21:22.000Z`** y un commit `Update LICENSE` (`e123c583d8cea643b7fec941d9b4b925a4ca4c2b`) a las **`2026-12-23T15:32:13.000Z`**.[8] La tarjeta del modelo indica compatibilidad con despliegue local mediante **SGLang**, **vLLM**, **TokenSpeed** y **Transformers**.[9]

La guía de despliegue de SGLang caracteriza a GLM-5.4 como un modelo MoE multimodal LoopLM de **~744B parámetros objetivo** (**~754B** incluyendo el módulo NextN MTP de 1 capa en la capa física 78), con **~42B parámetros activos físicos** (**~56B** parámetros activos equivalentes en cómputo a lo largo de la pasada expandida), atención dispersa MLA + DSA de doble banco y MTP integrado.[13] Las imágenes de contenedor cubren NVIDIA Blackwell y Hopper (`lmsysorg/sglang:glm-5.4`), AMD Instinct MI350X/MI355X (`lmsysorg/sglang-rocm:glm-5.4`), Google Cloud TPU7x (`lmsysorg/sglang-tpu:glm-5.4`) y las PPU Zhenwu M890/810E de T-HEAD (`lmsysorg/sglang-ppu:glm-5.4`).[13] Los contextos activos probados y reportados por SGLang incluyen **991K** en Blackwell MXFP8, **1M** nativo en Blackwell NVFP4, **~256K a 320K** en 8x H200 FP8, hasta **964K** (`fp8_e4m3` KV) o **578K** (grupo KV `bfloat16`) en un único nodo Zhenwu M890 MXFP4-FP8, **1M** (`1.80M` KV `bfloat16`) en dos nodos M890 FP8 PP3, y **100K a 120K** de entrada (`128K` KV `bfloat16`) en 16x Zhenwu 810E W8A8 INT8.[13] De un total de **81 recetas en 11 opciones de hardware**, SGLang marca **60 como Verificadas (Verified)** y **21 como No verificadas (Not Verified)**; en concreto, **las recetas para `B200`, `GB200`, `H100`, `MI350X` y `MI355X` figuran como No verificadas**, por lo que la compatibilidad de imagen indicada no significa que la verificación esté completa.[13]

La licencia independiente **GLM-5.4 License** (`Copyright (c) 2026 Z.AI`, contacto `glmlicense@z.ai`) otorga derechos gratuitos para usar, copiar, modificar, fusionar, publicar, distribuir, sublicenciar, vender, desplegar, ajustar (fine-tune) y crear obras derivadas, siempre que se conserven los avisos de derechos de autor y permisos y se cumplan las leyes aplicables ("TAL CUAL" ["AS IS"], sin garantía).[11] Según la **Cláusula 2**, **"Modelo como Servicio" ("Model as a Service", MaaS)** significa dar acceso a un tercero a la inferencia o al ajuste fino de un modelo de lenguaje (por ejemplo, mediante una API) permitiéndole un control significativo sobre las entradas, los parámetros o los datos de entrenamiento, excluyendo explícitamente **(a)** productos para usuarios finales cuyas capacidades del modelo estén únicamente integradas en funciones o entornos específicos, y **(b)** la mera retransmisión de solicitudes a modelos alojados por terceros.[11] Si el **licenciatario o cualquiera de sus afiliadas** opera un negocio de MaaS **y los ingresos agregados del licenciatario y sus afiliadas superan los 1000 millones de dólares estadounidenses** (o su equivalente) durante **cualquier período de 12 meses consecutivos**, el licenciatario **debe superar la revisión de seguridad de Z.AI antes de utilizar el Software o las obras derivadas para cualquier fin comercial**, con un alcance y método de revisión "determinados razonablemente por Z.AI".[11]

## Disponibilidad de GLM-5.4 en Amazon Bedrock: lanzamiento general del 4 dic frente a guía del 18 dic

Dos fechas distintas de publicación de AWS en diciembre de 2026 marcan el despliegue de GLM 5.4 en Amazon Bedrock: AWS anunció la disponibilidad general (GA) para clientes empresariales elegibles el **4 de diciembre de 2026**, y publicó su guía práctica de implementación para consola, API de Python y OpenCode el **18 de diciembre de 2026**.[1][2][3]

Bedrock **no** admite inferencia bajo demanda dentro de una misma Región (in-Region) para GLM 5.4. Los usuarios deben emplear uno de los dos perfiles de inferencia entre Regiones (CRIS, cross-Region inference):[2][3]

| Perfil de inferencia | ID del modelo | Alcance de enrutamiento | Entrada / Salida (por 1M de tokens) | Lectura / escritura de caché (30 min) |
| --- | --- | --- | --- | --- |
| CRIS Global | `global.zai.glm-5.4` | Regiones comerciales de AWS admitidas en todo el mundo | $1,40 / $4,40 | $0,26 / $1,75 [2][3] |
| CRIS geográfico de EE. UU. | `us.zai.glm-5.4` | Restringido a las Regiones de AWS admitidas en EE. UU. | $1,54 / $4,84 | $0,286 / $1,925 [2][3] |

Las funciones de Bedrock admitidas en `bedrock-runtime` incluyen transmisión de respuestas (streaming), almacenamiento en caché de prompts implícito y explícito (API de Responses y Chat Completions), Guardrails, evaluación de modelos, gestión de prompts, Flows y Agents.[3] El acceso está limitado a clientes elegibles; AWS indica a los equipos interesados que se pongan en contacto con su equipo de cuentas.[3] Cabe señalar que, a fecha del 24 de diciembre de 2026, la tarjeta del modelo en AWS Bedrock seguía mostrando su nota provisional anterior que indicaba que se aplica la licencia de GLM 5.3 hasta que se publique una licencia de GLM 5.4 en Hugging Face, a pesar de que Z.ai publicó la licencia independiente GLM-5.4 License en Hugging Face el 23 de diciembre de 2026.[3][11]

## Disponibilidad de GLM-5.4 en Z.ai, Vercel y herramientas de programación

Antes de los lanzamientos en Bedrock y de pesos abiertos, GLM-5.4 se desplegó en Vercel AI Gateway el 1 de diciembre de 2026 (`zai/glm-5.4`, con opción de enrutamiento Zero Data Retention [cero retención de datos]) y se lanzó en AutoClaw el 3 de diciembre de 2026, donde Z.ai destacó la entrada de visión nativa para leer capturas de pantalla o informes y cargar la documentación completa de proyectos en su ventana de contexto de 1M de tokens.[5][7] Z.ai también ofrece documentación específica de programación agéntica para GLM-5.4 a través de ZCode.[6] AWS destaca escenarios avanzados de programación que incluyen el desarrollo de videojuegos, la creación de vídeos y el diseño de modelos 3D y mecánicos.[1]

## Aspectos no confirmados de GLM-5.4

A fecha del 24 de diciembre de 2026, siguen sin estar disponibles verificaciones independientes de terceros sobre la afirmación de Z.ai de que GLM-5.4 iguala a modelos de 2T a 3T de parámetros, pruebas de rendimiento (benchmarks) independientes de caudal y coste total en autoalojamiento, y mediciones de latencia en condiciones reales por Región en Bedrock.[2][3][9][12] De las 81 recetas de hardware de SGLang, 21 siguen figurando como **No verificadas (Not Verified)** (que abarcan `B200`, `GB200`, `H100`, `MI350X` y `MI355X`).[13] La licencia GLM-5.4 License no publica criterios de evaluación concretos ni plazos para la revisión de seguridad exigida por Z.AI a los operadores de MaaS que superen los 1000 millones de dólares en ingresos de 12 meses, y la tarjeta del modelo de AWS Bedrock aún no había actualizado su nota provisional sobre la licencia de GLM 5.3 tras la publicación del 23 de diciembre en Hugging Face.[3][11]

## Preguntas frecuentes

### ¿Cuándo se publicaron los pesos abiertos de GLM-5.4 en Hugging Face?

Z.ai registró el commit inicial de GLM-5.4 en Hugging Face (`zai-org/GLM-5.4`) el 23 de diciembre de 2026 a las 11:21:22 UTC y actualizó el archivo independiente LICENSE a las 15:32:13 UTC. El acceso mediante API en la nube en Vercel AI Gateway (1 de diciembre) y Amazon Bedrock (4 de diciembre) precedió al lanzamiento de los pesos abiertos. [1][7][8]

### ¿Cuántas capas tiene realmente GLM-5.4 en config.json?

GLM-5.4 tiene 78 capas decodificadoras físicas únicas (`loop_prelude_layers: 26`, `loop_layers: 28`, `loop_coda_layers: 24`). Dado que las 28 capas intermedias se ejecutan dos veces (`loop_cycles: 2`), cada pasada hacia adelante ejecuta 106 pasadas de capa en orden de procesamiento (`26 + 28×2 + 24 = 106`). [10]

### ¿Quién debe superar la revisión de seguridad de Z.AI bajo la licencia GLM-5.4 License?

Según la Cláusula 2, si un licenciatario o cualquier afiliada opera un negocio de Modelo como Servicio (MaaS) que otorgue a terceros un control significativo sobre entradas, parámetros o datos de entrenamiento, y los ingresos agregados del licenciatario y sus afiliadas superan los 1000 millones de dólares durante cualquier período de 12 meses consecutivos, debe superar la revisión de seguridad de Z.AI antes de su uso comercial. Quedan excluidos los productos integrados para usuarios finales y la simple retransmisión. [11]

### ¿Qué recetas de hardware siguen sin verificarse en la guía de GLM-5.4 de SGLang?

De 81 recetas en 11 opciones de hardware, SGLang enumera 60 Verificadas (Verified) y 21 No verificadas (Not Verified). El grupo de No verificadas abarca las recetas para B200, GB200, H100, MI350X y MI355X. [13]

### ¿En qué se diferencian los perfiles de inferencia Global y de EE. UU. en Bedrock?

El perfil Global (`global.zai.glm-5.4`) enruta las solicitudes a las Regiones comerciales de AWS admitidas en todo el mundo a un precio de $1,40/$4,40 por cada millón de tokens de entrada/salida. El perfil de EE. UU. (`us.zai.glm-5.4`) mantiene la inferencia dentro de las Regiones de AWS admitidas en EE. UU. a $1,54/$4,84 por millón de tokens. No se admite la inferencia bajo demanda dentro de una única Región (in-Region). [2][3]

### ¿Por qué la tarjeta del modelo de AWS Bedrock sigue mencionando la licencia de GLM 5.3?

A fecha del 24 de diciembre de 2026, la tarjeta del modelo de AWS Bedrock seguía mostrando una nota provisional anterior que indicaba que se aplica la licencia de GLM 5.3 hasta que aparezca la licencia de GLM 5.4 en Hugging Face, a pesar de que Z.ai publicó la licencia independiente GLM-5.4 License en Hugging Face el 23 de diciembre de 2026. [3][11]

## Frases citables

- Z.ai publicó los pesos abiertos oficiales de GLM-5.4 en Hugging Face (zai-org/GLM-5.4) el 23 de diciembre de 2026 a las 11:21:22 UTC y actualizó su archivo LICENSE a las 15:32:13 UTC. [8]
- El archivo config.json de GLM-5.4 define 78 capas físicas únicas (26 de preludio + 28 de bucle + 24 de coda) y loop_cycles 2, lo que da como resultado 106 ejecuciones de capa por pasada hacia adelante. [10]
- Z.ai afirma que GLM-5.4 alcanza una inteligencia comparable a la de modelos de 2T a 3T de parámetros, aunque no se cita ninguna verificación independiente de dicha afirmación. [9][12]
- SGLang caracteriza a GLM-5.4 con ~744B parámetros objetivo (~754B incluyendo NextN MTP de 1 capa) y ~42B parámetros activos físicos, enumerando 60 recetas Verificadas y 21 No verificadas (no verificadas: B200, GB200, H100, MI350X, MI355X). [13]
- Según la Cláusula 2 de la licencia GLM-5.4 License, los proveedores de MaaS cuyos ingresos agregados entre licenciatario y afiliadas superen los 1000 millones de dólares en cualquier período de 12 meses consecutivos deben superar la revisión de seguridad de Z.AI antes de su uso comercial. [11]
- Amazon Bedrock puso GLM 5.4 en disponibilidad general para clientes elegibles el 4 de diciembre de 2026 estrictamente mediante perfiles de inferencia entre Regiones Global ($1,40/$4,40 por 1M) y de EE. UU. ($1,54/$4,84). [1][2][3]
- A fecha del 24 de diciembre de 2026, la tarjeta del modelo de AWS Bedrock aún no había actualizado su nota provisional que hacía referencia a la licencia de GLM 5.3, a pesar de la publicación de la licencia en Hugging Face el 23 de diciembre. [3][11]
- A principios de diciembre de 2026, GLM-5.4 se lanzó en Vercel AI Gateway (1 dic) y en AutoClaw (3 dic). [5][7]

## Cronología

- 2026-12-01: Vercel anunció la disponibilidad de GLM 5.4 en Vercel AI Gateway. [7]
- 2026-12-03: El equipo de AutoClaw de Z.ai anunció la disponibilidad de GLM-5.4 en AutoClaw con visión nativa y contexto de 1M. [5]
- 2026-12-04: GLM 5.4 pasó a estar disponible con carácter general en Amazon Bedrock (clientes empresariales elegibles). [1][3]
- 2026-12-06: 9to5Amazon resumió los precios de Bedrock ($1,40/$4,40 Global), la compatibilidad por Regiones y los ID de modelo. [4]
- 2026-12-18: El blog de Machine Learning de AWS publicó una guía de implementación que distingue entre los perfiles de inferencia entre Regiones Global y de EE. UU. [2]
- 2026-12-23: Z.ai publicó los pesos oficiales de GLM-5.4 (11:21:22 UTC) y actualizó la licencia independiente GLM-5.4 License (15:32:13 UTC) en Hugging Face. [8][11]

## Fuentes

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). publicado 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (consultado 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. publicado 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (consultado 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. publicado 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (consultado 2026-12-24; tier 3: official site)
4. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. publicado 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (consultado 2026-12-19; tier 2: academic or news)
5. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). publicado 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (consultado 2026-12-19; tier 3: official site)
6. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (consultado 2026-12-19; tier 3: official site)
7. GLM 5.4 now available on AI Gateway. Vercel. publicado 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (consultado 2026-12-24; tier 3: official site)
8. Hugging Face Commits API (zai-org/GLM-5.4 main). Hugging Face. publicado 2026-12-23. https://huggingface.co/api/models/zai-org/GLM-5.4/commits/main (consultado 2026-12-24; tier 3: official site)
9. GLM-5.4 Model Card (README.md). Z.ai / Hugging Face. publicado 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/README.md (consultado 2026-12-24; tier 3: official site)
10. GLM-5.4 config.json. Z.ai / Hugging Face. publicado 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/config.json (consultado 2026-12-24; tier 3: official site)
11. GLM-5.4 License. Z.ai / Hugging Face. publicado 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/LICENSE (consultado 2026-12-24; tier 3: official site)
12. GLM-5.4 - Overview. Z.ai Developer Docs. https://docs.z.ai/guides/llm/glm-5.4 (consultado 2026-12-24; tier 3: official site)
13. GLM-5.4 - SGLang Documentation. SGLang. https://docs.sglang.io/cookbook/autoregressive/GLM/GLM-5.4 (consultado 2026-12-24; tier 3: official site)

## Citar esta página

Mimirwiki. "GLM-5.4." Versión c7fd14ca, 2026-12-24. https://mimirwiki.com/es/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/es/wiki/glm-5-4](https://mimirwiki.com/es/wiki/glm-5-4)
