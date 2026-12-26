---
title: "Ling-3.3-flash"
subtitle: "Modelo de lenguaje MoE multimodal nativo de 560 mil millones de parámetros (25 mil millones activos) bajo licencia MIT de inclusionAI (Ant Group) con ventana de contexto de 1M de tokens"
canonical_url: https://mimirwiki.com/es/wiki/ling-3-3-flash
language: es
page_class: entity
revision_sha256: c3cd824d9812a5a7b67bbf3dfd300f28e7308b51a252b882fd7d8a74c481fa1c
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/ling-3-3-flash.md
  txt: https://mimirwiki.com/es/wiki/ling-3-3-flash.txt
  json: https://mimirwiki.com/es/wiki/ling-3-3-flash.json
  jsonld: https://mimirwiki.com/es/wiki/ling-3-3-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/ling-3-3-flash
  ko: https://mimirwiki.com/ko/wiki/ling-3-3-flash
  ja: https://mimirwiki.com/ja/wiki/ling-3-3-flash
  zh: https://mimirwiki.com/zh/wiki/ling-3-3-flash
  de: https://mimirwiki.com/de/wiki/ling-3-3-flash
  fr: https://mimirwiki.com/fr/wiki/ling-3-3-flash
  pt: https://mimirwiki.com/pt/wiki/ling-3-3-flash
  ru: https://mimirwiki.com/ru/wiki/ling-3-3-flash
  it: https://mimirwiki.com/it/wiki/ling-3-3-flash
  hi: https://mimirwiki.com/hi/wiki/ling-3-3-flash
  ar: https://mimirwiki.com/ar/wiki/ling-3-3-flash
---

> Canonical page: [https://mimirwiki.com/es/wiki/ling-3-3-flash](https://mimirwiki.com/es/wiki/ling-3-3-flash)

# Ling-3.3-flash

> Lanzado el 24 de diciembre de 2026 bajo licencia MIT, Ling-3.3-flash sucede a Ling-3.2-flash (7 de diciembre de 2026) a la misma escala de parámetros con atención dispersa comprimida, una arquitectura base MoE de 72 capas (512 expertos enrutados, 8 activos) y decodificación especulativa DSpark opcional. En la tarjeta del modelo del desarrollador, las puntuaciones autodeclaradas subieron notablemente frente a Ling-3.2-flash en Artificial Analysis Intelligence Index v5.1.1 (de 30 a 41), Terminal-Bench-Science 0.1 (de 19,1% a 39,0%), HLE Diamond (de 18,5 a 37,1) y AutomationBench-AA (de 64,4 a 78,7). Las configuraciones oficiales de despliegue en vLLM y SGLang cubren las GPU H200, B200, B300 y GB300.

Ling-3.3-flash es un modelo de lenguaje multimodal nativo de pesos abiertos con arquitectura de mezcla de expertos (Mixture-of-Experts, MoE) lanzado por inclusionAI (Ant Group) el 24 de diciembre de 2026 bajo la licencia MIT, con 560 mil millones de parámetros totales (descritos como ~564 mil millones en la documentación de SGLang) y 25 mil millones activos por token. Acepta entradas de texto, imagen y video a lo largo de una ventana de contexto de 1.048.576 tokens con pesos en formato FP8 por bloques.

**También conocido como:** inclusionAI/Ling-3.3-flash, Ling 3.3 Flash

## Datos clave

- **Desarrollador y licencia:** inclusionAI (Ant Group), licencia MIT [3]
- **Fecha de lanzamiento:** 24 de diciembre de 2026 (17 días después de Ling-3.2-flash) [3]
- **Parámetros:** 560B totales (~564B según SGLang), 25B activos por token [5]
- **Contexto y modalidades:** 1.048.576 tokens; entrada de texto, imagen y video [4]
- **Resultados destacados en la tarjeta del modelo:** AAII v5.1.1: 41 (+11 frente a 3.2-flash); AutomationBench-AA: 78,7 (autodeclarado) [5]
- **Mejora con DSpark en SGLang (4× GB300):** Aceleración media geométrica de 1,36× en transmisión continua (1K c=1: de 124,9 a 201,7 tok/s) (al 2026-12-25) [2]

## Datos básicos

- **ID del modelo:** inclusionAI/Ling-3.3-flash [3]
- **Arquitectura:** BailingMoeV3VLForConditionalGeneration (bailing_moe_v3_vl) [4]
- **Especificaciones de la red troncal:** 72 capas, 512 expertos (8 activos), 1 experto compartido, dimensión oculta de 4.096 [4]
- **Codificador visual:** qwen3_moe_vit (27 capas, dimensión oculta de 1.152, salida de 4.608) [4]
- **Formato de pesos:** FP8 (e4m3, tamaño de bloque de 128×128), ~567 GB en disco [2]
- **Licencia:** MIT [3]
- **Predecesor:** inclusionAI/Ling-3.2-flash (7 de diciembre de 2026) [6]
- **Actividad en Hugging Face:** 1.283 descargas, 293 «me gusta» (al 26 de diciembre de 2026) [3]

## Arquitectura y configuración de parámetros de Ling-3.3-flash

Publicado en Hugging Face el 24 de diciembre de 2026 bajo la **licencia MIT** (`en`, `zh`, `image-text-to-text`), `inclusionAI/Ling-3.3-flash` llega 17 días después de `Ling-3.2-flash` (7 de diciembre de 2026) con la misma escala nominal de parámetros.[3][6] Su tarjeta de modelo (model card) indica **560 mil millones de parámetros totales** (560B) y **25 mil millones de parámetros activos por token** (25B), mientras que la documentación de despliegue de SGLang del 25 de diciembre cita aproximadamente **564 mil millones de parámetros totales** y cerca de **567 GB** de espacio en disco para los pesos.[2][5]

El archivo oficial `config.json` define `BailingMoeV3VLForConditionalGeneration` (`bailing_moe_v3_vl`), que combina una red troncal de texto `bailing_hybrid` (**72 capas**, 4 capas densas iniciales, **tamaño oculto de 4.096**, **512 expertos enrutados** con **8 activos por token** más 1 experto compartido, vocabulario de **157.184** y contexto de **1.048.576 tokens**) con un codificador visual `qwen3_moe_vit` (**27 capas**, tamaño oculto de 1.152, tamaño oculto de salida de 4.608).[4] Los pesos utilizan cuantización dinámica **FP8 por bloques** (`e4m3`, bloques de `[128, 128]`), dejando sin cuantizar las capas visuales, las incrustaciones (embeddings), `lm_head` y determinadas proyecciones del indexador y enrutador.[4] Debido a que el procesador multimodal (`BailingMM2Processor`) se distribuye como código personalizado, las configuraciones tanto de vLLM como de SGLang incluyen el parámetro `--trust-remote-code`.[1][2]

## Mejoras autodeclaradas en pruebas de rendimiento frente a Ling-3.2-flash

Todas las comparaciones de precisión y razonamiento publicadas hasta el 26 de diciembre de 2026 provienen de la tarjeta oficial del modelo `Ling-3.3-flash` (`README.md`) de inclusionAI y no de tablas de clasificación verificadas por terceros.[5]

| Prueba de rendimiento (autodeclarada en la tarjeta del modelo) | Ling-3.2-flash | Ling-3.3-flash | Variación |
| --- | --- | --- | --- |
| Artificial Analysis Intelligence Index v5.1.1 | 30 | **41** | +11 ptos. |
| Terminal-Bench-Science 0.1 | 19,1% | **39,0%** | +19,9 pp |
| HLE Diamond | 18,5 | **37,1** | +18,6 ptos. |
| AutomationBench-AA | 64,4 | **78,7** | +14,3 ptos. |
| GDP.pdf (todos los requisitos cumplidos) | 24,8% | **38,0%** | +13,2 pp |
| Tasa de alucinación en AA-Omniscience (menor es mejor) | 34,7% | **20,8%** | -40% rel. |
| Precisión en AA-Omniscience | 31,8% | **34,0%** | +2,2 pp |

El archivo README señala ajustes personalizados en el entorno de pruebas (harness) para algunas evaluaciones secundarias incluidas en la tarjeta del modelo (por ejemplo, el refinamiento de rúbricas o entornos en subconjuntos de `SkillsBench` y `Toolathlon`, y la ejecución de `ProgramBench`, `SWE-Marathon v1.2` y `FrontierSWE v2` con Claude Code).[5]

## Recetas de despliegue en vLLM y SGLang y decodificación DSpark

Los dos principales motores de inferencia de código abierto publicaron recetas de despliegue específicas inmediatamente después del lanzamiento.[1][2]

- **vLLM Recipes**: Se orienta a configuraciones de **8× H200** GPU con paralelismo de tensores y de expertos (Tensor + Expert Parallelism) en la versión nocturna (`nightly`) de `vllm`, con soporte para atención dispersa comprimida, pesos FP8 por bloques, entradas de imagen y video, almacenamiento en caché de prefijos (prefix caching), prellenado fragmentado (chunked prefill) y decodificación especulativa DSpark opcional.[1]
- **SGLang Cookbook (actualizado el 25 de diciembre de 2026)**: Proporciona la imagen de Docker `lmsysorg/sglang:ling-3.3-flash` compatible con las GPU NVIDIA **GB300, B300, B200 y H200**, analizadores automáticos `ling3` de razonamiento y llamadas a herramientas, HiCache, desagregación de prellenado y decodificación (prefill/decode disaggregation) y decodificación especulativa **DSpark** opcional mediante el punto de control borrador independiente `inclusionAI/Ling-3.3-flash-dspark`.[2]

## Mediciones de rendimiento en 4× GB300 (TP4) y GSM8K con SGLang

La documentación de SGLang del 25 de diciembre informa mediciones en un solo nodo con **4× NVIDIA GB300** GPU usando paralelismo de tensores 4 (TP4), comparando la decodificación estándar frente a **DSpark** (512 tokens generados, cero tokens de entrada en caché).[2]

| Tokens de entrada | Clientes concurrentes | Estándar (tok/s de salida) | DSpark (tok/s de salida) | Aceleración |
| --- | --- | --- | --- | --- |
| 1K | 1 | 124,9 | **201,7** | 1,61× |
| 1K | 8 | 729,1 | **925,5** | 1,27× |
| 1K | 16 | 1.163,4 | **1.438,0** | 1,24× |
| 1K | 32 | 1.776,0 | **2.105,6** | 1,19× |
| 8K | 1 | 122,1 | **204,4** | 1,67× |
| 8K | 4 | 365,4 | **495,7** | 1,36× |
| 32K | 1 | 103,0 | **151,6** | 1,47× |
| 32K | 4 | 236,6 | **279,5** | 1,18× |

En estas ocho cargas de trabajo, DSpark registró una **aceleración media geométrica de 1,36×**.[2] En GSM8K (decodificación voraz, modo de pensamiento desactivado, 32 solicitudes concurrentes, límite de 768 tokens), la decodificación estándar obtuvo **1.275/1.319 (96,66%)** y DSpark alcanzó **1.273/1.319 (96,51%)**.[2]

## Estado de verificación y elementos no confirmados

Hasta el 26 de diciembre de 2026, no se ha confirmado ninguna **verificación independiente en clasificaciones de terceros** (como en la propia plataforma de Artificial Analysis) para las puntuaciones reportadas de `Ling-3.3-flash` en v5.1.1, `AutomationBench-AA`, `GDP.pdf`, `AA-Omniscience` y `HLE Diamond`, por lo que todas las métricas de la tarjeta del modelo siguen siendo autodeclaraciones del desarrollador.[5] El lanzamiento no estuvo acompañado de ningún artículo revisado por pares ni de un enlace a un informe técnico independiente.[3][5]

Los usuarios que habiliten la decodificación especulativa DSpark deben verificar el acceso al repositorio borrador separado `inclusionAI/Ling-3.3-flash-dspark`, y SGLang señala explícitamente que las modificaciones no predeterminadas en Playground fuera de sus dos recetas verificadas de un solo nodo para GB300 carecen de verificación.[2] Cabe señalar también que el archivo README de `Ling-3.3-flash` describe 560 mil millones de parámetros totales, mientras que la guía (cookbook) de SGLang redondea el recuento a aproximadamente 564 mil millones.[2][5]

## Preguntas frecuentes

### ¿Cuáles son el número de parámetros y la licencia de Ling-3.3-flash?

Su tarjeta de modelo indica 560 mil millones de parámetros totales (la documentación de SGLang señala ~564 mil millones) con 25 mil millones activos por token, lanzado el 24 de diciembre de 2026 bajo la licencia permisiva MIT con pesos en formato FP8 por bloques (~567 GB en disco). [2][3][5]

### ¿Cuánto mejoró Ling-3.3-flash respecto a Ling-3.2-flash?

Según los datos autodeclarados por el desarrollador en la tarjeta del modelo, Ling-3.3-flash subió de 30 a 41 en Artificial Analysis Intelligence Index v5.1.1, de 19,1% a 39,0% en Terminal-Bench-Science 0.1, de 18,5 a 37,1 en HLE Diamond, de 64,4 a 78,7 en AutomationBench-AA y de 24,8% a 38,0% en GDP.pdf, además de reducir las alucinaciones en AA-Omniscience de 34,7% a 20,8%. La verificación independiente aún no ha sido confirmada. [5]

### ¿Qué GPU son compatibles con las recetas oficiales de vLLM y SGLang?

La receta nocturna de vLLM utiliza por defecto 8× H200 con paralelismo de tensores y de expertos, mientras que la guía de SGLang del 25 de diciembre cubre las GPU NVIDIA GB300, B300, B200 y H200 (con pruebas de rendimiento verificadas en un solo nodo sobre 4× GB300 con TP4). [1][2]

### ¿Qué es DSpark en Ling-3.3-flash?

DSpark es una configuración opcional de decodificación especulativa que utiliza el punto de control borrador independiente inclusionAI/Ling-3.3-flash-dspark. En 4× GPU GB300, SGLang midió una aceleración media geométrica de 1,36× en transmisión continua a lo largo de ocho cargas de trabajo, manteniendo una precisión casi idéntica en GSM8K (96,51% frente a 96,66%). [2]

### ¿Puede Ling-3.3-flash procesar imágenes y entradas de video extensas?

Sí. Es un modelo multimodal nativo que combina un codificador visual de 27 capas con una ventana de contexto de 1.048.576 tokens, admitiendo entradas de texto, imagen y video (requiere --trust-remote-code para BailingMM2Processor). [2][4][5]

## Frases citables

- inclusionAI (Ant Group) lanzó Ling-3.3-flash el 24 de diciembre de 2026 bajo la licencia MIT para entradas de texto, imagen y video con una ventana de contexto de 1.048.576 tokens. [3][4][5]
- El archivo config.json define una red troncal MoE bailing_hybrid de 72 capas (512 expertos, 8 activos por token, tamaño oculto de 4.096) con cuantización FP8 por bloques (e4m3, 128×128) y un codificador visual qwen3_moe_vit de 27 capas. [4]
- La tarjeta del modelo autodeclara mejoras sobre Ling-3.2-flash en Artificial Analysis Intelligence Index v5.1.1 (de 30 a 41), Terminal-Bench-Science 0.1 (de 19,1% a 39,0%), HLE Diamond (de 18,5 a 37,1), AutomationBench-AA (de 64,4 a 78,7) y en la tasa de alucinación de AA-Omniscience (de 34,7% a 20,8%). [5]
- En 4× GPU NVIDIA GB300 con TP4, SGLang informa que la decodificación especulativa DSpark logró una aceleración media geométrica de 1,36× en transmisión continua a través de ocho cargas de trabajo (pasando de 124,9 a 201,7 tokens de salida/s con entrada de 1K y concurrencia 1). [2]
- vLLM Recipes ofrece una configuración de despliegue nocturna para 8× GPU H200 mediante paralelismo de tensores y de expertos, FP8, atención dispersa comprimida y decodificación DSpark opcional. [1]

## Cronología

- 2026-12-07: inclusionAI publica Ling-3.2-flash en Hugging Face. [6]
- 2026-12-24: inclusionAI lanza Ling-3.3-flash en Hugging Face bajo la licencia MIT con especificaciones MoE de 560B/25B y contexto de 1M de tokens. [3][4][5]
- 2026-12-25: SGLang actualiza su guía (cookbook) de Ling-3.3-flash con métricas de rendimiento en 4× GB300 TP4 y evaluaciones en GSM8K junto con soporte para DSpark. [2]

## Fuentes

1. inclusionAI/Ling-3.3-flash | vLLM Recipes. vLLM. https://recipes.vllm.ai/inclusionAI/Ling-3.3-flash (consultado 2026-12-26; tier 2: academic or news)
2. Ling-3.3-flash - SGLang Documentation. SGLang. publicado 2026-12-25. https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash (consultado 2026-12-26; tier 2: academic or news)
3. inclusionAI/Ling-3.3-flash on Hugging Face. inclusionAI (Hugging Face). publicado 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash (consultado 2026-12-26; tier 3: official site)
4. Ling-3.3-flash config.json. inclusionAI (Hugging Face). publicado 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/config.json (consultado 2026-12-26; tier 3: official site)
5. Ling-3.3-flash README.md (Model Card). inclusionAI (Hugging Face). publicado 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/README.md (consultado 2026-12-26; tier 3: official site)
6. inclusionAI/Ling-3.2-flash on Hugging Face. inclusionAI (Hugging Face). publicado 2026-12-07. https://huggingface.co/inclusionAI/Ling-3.2-flash (consultado 2026-12-26; tier 3: official site)

## Citar esta página

Mimirwiki. "Ling-3.3-flash." Versión c3cd824d, 2026-12-26. https://mimirwiki.com/es/wiki/ling-3-3-flash
---

Canonical page: [https://mimirwiki.com/es/wiki/ling-3-3-flash](https://mimirwiki.com/es/wiki/ling-3-3-flash)
