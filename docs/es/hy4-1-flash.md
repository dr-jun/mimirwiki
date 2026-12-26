---
title: "Tencent Hy4.1 Flash"
subtitle: "Modelo multimodal MoE de pesos abiertos de 220B de Tencent Hunyuan con memoria Engram de 63,5B y contexto de 1M"
canonical_url: https://mimirwiki.com/es/wiki/hy4-1-flash
language: es
page_class: entity
revision_sha256: 67b9e4e790eafb1f021656f62a3bf8bc44bea014fea5edfd7077617f19d066a9
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/es/wiki/hy4-1-flash.md
  txt: https://mimirwiki.com/es/wiki/hy4-1-flash.txt
  json: https://mimirwiki.com/es/wiki/hy4-1-flash.json
  jsonld: https://mimirwiki.com/es/wiki/hy4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hy4-1-flash
  ko: https://mimirwiki.com/ko/wiki/hy4-1-flash
  ja: https://mimirwiki.com/ja/wiki/hy4-1-flash
  zh: https://mimirwiki.com/zh/wiki/hy4-1-flash
  de: https://mimirwiki.com/de/wiki/hy4-1-flash
  fr: https://mimirwiki.com/fr/wiki/hy4-1-flash
  pt: https://mimirwiki.com/pt/wiki/hy4-1-flash
  ru: https://mimirwiki.com/ru/wiki/hy4-1-flash
  it: https://mimirwiki.com/it/wiki/hy4-1-flash
  hi: https://mimirwiki.com/hi/wiki/hy4-1-flash
  ar: https://mimirwiki.com/ar/wiki/hy4-1-flash
---

> Canonical page: [https://mimirwiki.com/es/wiki/hy4-1-flash](https://mimirwiki.com/es/wiki/hy4-1-flash)

# Tencent Hy4.1 Flash

> Tencent Hy4.1 Flash (Hy4.1-flash) es un modelo multimodal MoE de pesos abiertos lanzado por Tencent Hunyuan el 24 de diciembre de 2026 para edición ofimática, desarrollo frontend y uso de computadoras. Suma ~220B de parámetros (red troncal de 155,5B, tabla Engram de 63,5B, ViT de 0,43B y generador de borradores DFly2.1 de 0,85B), con ~12B activos por token y ventana de contexto de 1.048.576 tokens (salida máxima de 65.536 en OpenRouter). El precio estándar de API en OpenRouter es de $0,07 de entrada, $0,281 de salida y $0,003 de lectura en caché por 1M de tokens. Tencent reporta un 74,9% de éxito en OSWorld 2.1 (+6,8 puntos sobre Hy4 flash), aún sin verificación independiente. Usa Tencent Hy License 1.0 (no Apache-2.0): negocios MaaS con >US$50M de ingresos anuales o >100M de MAU requieren licencia comercial aparte, salvo uso interno.

Tencent Hy4.1 Flash (tencent/Hy4.1-flash) es un modelo de inteligencia artificial multimodal de pesos abiertos basado en mezcla de expertos (Mixture-of-Experts, MoE), lanzado por Tencent Hunyuan el 24 de diciembre de 2026. Admite entradas de texto e imagen para producir texto, suma aproximadamente 220.000 millones de parámetros (incluidos 63,5B de parámetros de memoria de n-gramas Engram) con unos 12B de parámetros activos por token y una ventana de contexto de 1M de tokens, y se distribuye bajo la licencia personalizada Tencent Hy License, Version 1.0.

**También conocido como:** Hy4.1 Flash, Hy4.1-flash, tencent/Hy4.1-flash, 텐센트 Hy4.1 플래시

## Datos clave

- **Desarrollador / Lanzamiento:** Tencent Hunyuan; 24 de diciembre de 2026 [7]
- **Arquitectura:** MoE de 220B (troncal 155,5B + Engram 63,5B + ViT 0,43B + DFly2.1 0,85B); ~12B activos [5]
- **Contexto / Salida máxima:** 1M de tokens (1.048.576); 65.536 de salida máxima (OpenRouter) [3]
- **Precio de lista API (OpenRouter):** $0,07 entrada / $0,281 salida / $0,003 lectura en caché por 1M de tokens (al 2026-12-26) [3]
- **Licencia:** Tencent Hy License 1.0 (MaaS con ingresos >$50M o >100M de MAU requiere licencia aparte) [6]

## Datos básicos

- **Nombre del modelo:** Tencent Hy4.1 Flash (tencent/Hy4.1-flash) [7]
- **Desarrollador:** Tencent Hunyuan [4]
- **Fecha de lanzamiento:** 24 de diciembre de 2026 [3]
- **Modalidades:** Entrada de texto e imagen -> salida de texto [5]
- **Desglose de parámetros:** MoE 155,5B + Engram 63,5B + ViT 0,43B + DFly2.1 0,85B (~220B en total) [5]
- **Parámetros activos:** 11,3B texto + 0,43B visión (~12B/token; 16 de 512 enrutados + 1 compartido) [5]
- **Ventana de contexto:** 1.048.576 tokens (la receta de vLLM prueba 131.072 tokens) [1]
- **Precio de lista de API:** $0,07 entrada / $0,281 salida / $0,003 lectura en caché por 1M de tokens [3]
- **Cuantización oficial:** BF16 e INT4 (tencent/Hy4.1-flash-INT4); compilaciones GGUF de AngelSlim [8]
- **Licencia:** Tencent Hy License, Version 1.0 (personalizada; no Apache-2.0) [6]

## Lanzamiento, modalidades y ecosistema de despliegue

Tencent Hunyuan lanzó **Tencent Hy4.1 Flash** (`tencent/Hy4.1-flash`) el **24 de diciembre de 2026**, actualizando el modelo previo Hy4 flash para tareas cotidianas de edición ofimática, desarrollo frontend y uso de computadoras (navegación web, llenado de formularios y organización de archivos).[3][5][7][10] Admite de forma nativa entradas de texto e imagen, genera salidas de texto y permite activar o desactivar el razonamiento junto con llamadas a herramientas (tool calling) y salidas estructuradas.[3][5]

Junto con los pesos en BF16 y la versión oficial en INT4 (`tencent/Hy4.1-flash-INT4`) en Hugging Face, Tencent y desarrolladores de la comunidad publicaron compilaciones en formato GGUF (`AngelSlim/Hy4.1-flash-GGUF`), una receta de despliegue para **vLLM** y una guía práctica (cookbook) para **SGLang**.[1][2][8][9]

## Arquitectura, memoria Engram y requisitos de ejecución local

Según los archivos oficiales `README.md` y `config.json` en GitHub, Hy4.1 Flash conserva una **red troncal de lenguaje de 42 capas** (1 capa densa feed-forward + 41 capas MoE, tamaño oculto de 3.072 y tamaño de vocabulario de 120.832) conectadas mediante hiperconexiones de identidad (identity Hyper-Connections, `iHC`).[5][10] En comparación con Hy4, Tencent enumera tres elementos clave de diseño: **atención híbrida** (atención dispersa comprimida IndexPool intercalada en proporción 1:3 con atención de ventana deslizante), **LatentMoE** (**16 expertos activos de 512 enrutados** más 1 experto compartido) e **incrustaciones (embeddings) de n-gramas Engram** recuperadas mediante búsquedas hash multicabezal.[5]

| Componente | Parámetros reportados | Función / Nota |
| --- | --- | --- |
| **Red troncal de lenguaje (MoE)** | 155,5B | 42 capas (1 densa + 41 MoE); **11,3B activos** por token [5] |
| **Memoria de n-gramas Engram** | 63,5B | Redondeado a 64B en la introducción del README; **tablas de ~127 GB** mantenidas en la RAM del host por defecto en vLLM [1][5] |
| **Codificador de visión (ViT)** | 0,43B | Adaptado de `SigLIP2-So400m-Patch16-Res512` (activo para entradas visuales) [5] |
| **Generador de borradores DFly2.1** | 0,85B | Modelo integrado de 5 capas para decodificación especulativa que reutiliza la caché KV y los índices dispersos [5] |

Aunque el punto de control (checkpoint) admite una ventana de contexto de **1.048.576 tokens** (`config.json` y OpenRouter), la **receta de vLLM** señala que `131.072` tokens es el contexto más largo probado en su ejemplo de servicio, que se requiere **una imagen de Docker dedicada `vllm/vllm-openai:hy41-flash`** (ningún paquete wheel publicado de vLLM es compatible aún con el modelo) y que las **tablas Engram de 127 GB** residen en la **RAM del host por defecto**, además de la memoria de GPU.[1][10] Para la cuantización local, `AngelSlim/Hy4.1-flash-GGUF` incluye `Q4_K_M` (`156,79 GiB`, 6,05 bpw en total / 5,27 bpw excluyendo Engram), `SPARK-4Bit` (`151,3 GiB`), `SPARK-4Bit-Fast` (`148,6 GiB`), `Q3_K` (`144,70 GiB`) e `IQ2-AH` (`125,73 GiB`).[9]

## Precios de API y pruebas de rendimiento reportadas por la empresa

En **OpenRouter** (verificado el 26 de diciembre de 2026), el precio de lista estándar de la API para `tencent/hy4.1-flash` coincide con el de Hy4 flash: **$0,07 por 1M de tokens de entrada**, **$0,281 por 1M de tokens de salida** y **$0,003 por 1M de tokens de lectura de entrada en caché** (con descuentos promocionales temporales ofrecidos por proveedores, como Tencent Cloud a `$0,035 / $0,1405 / $0,0015` y DeepInfra a `$0,056 / $0,2248 / $0,0024`).[3][11] OpenRouter indica una ventana de contexto de `1.048.576` tokens y hasta **`65.536` tokens de finalización (salida)**.[3]

En su `README.md` de GitHub, **Tencent reporta internamente** la integración del entorno de pruebas `WorkBuddy` en el aprendizaje por refuerzo y la obtención de una **tasa de éxito en tareas del `74,9%` en `OSWorld 2.1`**, descrita como **+6,8 puntos porcentuales** por encima de Hy4 flash.[5][11] Todavía no se han confirmado reproducciones independientes de pruebas de rendimiento (benchmarks) por parte de terceros (como evaluaciones de Vals AI o Artificial Analysis).[11]

## Tencent Hy License, Version 1.0 (no Apache-2.0)

Hy4.1 Flash **no** se publica bajo las licencias Apache-2.0 ni MIT. Su archivo `LICENSE` establece explícitamente que **`Tencent Hy License, Version 1.0`** "no es la Apache License, Version 2.0, y no está respaldada por ni afiliada a la Apache Software Foundation".[6]

Conforme a la **Sección 10 (Términos Comerciales Adicionales)**, los operadores de un negocio de **Modelo como Servicio (Model-as-a-Service, MaaS)** (que otorguen a terceros acceso remoto a inferencia o ajuste fino, por ejemplo, mediante una API) deben obtener una **licencia independiente por escrito** de Tencent (`hy_partners@tencent.com`) antes de utilizar o continuar utilizando el modelo o sus obras derivadas si se cumple **cualquiera** de los siguientes umbrales:[6]

- **Umbral de ingresos (Sec. 10.2(a)):** Los ingresos brutos mundiales acumulados superan los **US$50 millones** (o su equivalente) en cualquier período consecutivo de 12 meses, independientemente de si provienen o no del modelo.[6]
- **Umbral de usuarios (Sec. 10.2(b)):** Cualquier producto o servicio ofrecido por el operador cuenta con más de **100 millones de usuarios activos mensuales (MAU)** en cualquier mes natural.[6]

La **Sección 10.3 (Uso Interno)** exime el uso exclusivamente interno cuando ni el modelo, ni las obras derivadas, ni sus salidas se ponen a disposición de terceros.[6]

## Aspectos no confirmados

Al 26 de diciembre de 2026, los siguientes aspectos permanecen sin confirmar en las fuentes citadas:

- **Pruebas de rendimiento independientes:** El resultado en `OSWorld 2.1` (`74,9%`), las afirmaciones sobre desarrollo frontend y las mejoras de velocidad de DFly2.1 provienen únicamente de los materiales de lanzamiento de la propia Tencent; aún no se ha confirmado ninguna puntuación en clasificaciones independientes.[5][11]
- **Hardware exacto para servir el contexto de 1M:** Aunque el modelo anuncia un contexto de 1M, la receta publicada de vLLM prueba hasta `131.072` tokens; los perfiles de memoria y latencia con el contexto completo de 1M no están confirmados.[1]
- **Duración de los precios promocionales:** La duración de los descuentos temporales de los proveedores en OpenRouter (50% de descuento en Tencent Cloud y 20% en DeepInfra) no se especifica en el resumen citado.[3]

## Preguntas frecuentes

### ¿Tencent Hy4.1 Flash se publica bajo licencia Apache-2.0 o MIT?

No. Utiliza la licencia personalizada Tencent Hy License, Version 1.0, la cual declara explícitamente no ser Apache-2.0. La Sección 10 exige una licencia independiente por escrito para proveedores MaaS que superen los US$50 millones en ingresos brutos mundiales en 12 meses o los 100 millones de usuarios activos mensuales, salvo para uso exclusivamente interno (Sección 10.3). [6]

### ¿Cuánto cuesta Tencent Hy4.1 Flash mediante API?

El precio de lista estándar de la API en OpenRouter es de $0,07 por millón de tokens de entrada, $0,281 por millón de tokens de salida y $0,003 por millón de tokens de lectura en caché, sin cambios respecto a Hy4 flash. Algunos proveedores ofrecían descuentos promocionales temporales en OpenRouter al 26 de diciembre de 2026. [3][11]

### ¿Cuál es el número de parámetros y la longitud de contexto de Hy4.1 Flash?

Cuenta con aproximadamente 220B de parámetros totales (red troncal MoE de 155,5B, memoria Engram de 63,5B, ViT de 0,43B y generador de borradores DFly2.1 de 0,85B), con unos 12B activos por token (11,3B en texto + 0,43B en visión). Admite una ventana de contexto de 1M de tokens (1.048.576), aunque la receta de despliegue publicada para vLLM prueba 131.072 tokens. [1][5][10]

### ¿Qué memoria de hardware se necesita para ejecutar Hy4.1 Flash de forma local?

En la configuración predeterminada de vLLM, las tablas Engram de 127 GB permanecen en la RAM del host por separado de la memoria de GPU, y se requiere una imagen de Docker dedicada (vllm/vllm-openai:hy41-flash). Las compilaciones GGUF de la comunidad oscilan entre 125,73 GiB (IQ2-AH) y 156,79 GiB (Q4_K_M). [1][9]

### ¿La puntuación del 74,9% en OSWorld 2.1 está verificada de forma independiente?

No. La tasa de éxito en tareas del 74,9% en OSWorld 2.1 (+6,8 puntos sobre Hy4 flash) es una cifra reportada por la propia empresa en el README de GitHub de Tencent; las evaluaciones independientes de terceros aún no están confirmadas. [5][11]

## Frases citables

- Tencent Hunyuan lanzó Hy4.1 Flash (tencent/Hy4.1-flash) el 24 de diciembre de 2026 como un modelo multimodal MoE de pesos abiertos (~220B en total: red troncal de 155,5B, Engram de 63,5B, ViT de 0,43B y DFly2.1 de 0,85B; ~12B activos por token) con un contexto de 1.048.576 tokens. [5][7][10]
- OpenRouter publica un precio estándar de API de $0,07 de entrada, $0,281 de salida y $0,003 de lectura en caché por cada 1M de tokens (máximo de 65.536 tokens de salida), igualando las tarifas de Hy4 flash. [3][11]
- Tencent reporta internamente una tasa de éxito en tareas del 74,9% en OSWorld 2.1 (+6,8 puntos porcentuales sobre Hy4 flash); aún no se ha confirmado una reproducción independiente de la prueba. [5][11]
- La receta de vLLM señala que Hy4.1 Flash requiere la imagen de Docker dedicada vllm/vllm-openai:hy41-flash, prueba hasta 131.072 tokens de contexto y mantiene las tablas Engram de 127 GB en la RAM del host por defecto. [1]
- Tencent Hy License, Version 1.0 (no Apache-2.0) exige una licencia comercial independiente para negocios MaaS que superen los US$50 millones en ingresos brutos globales en 12 meses o los 100 millones de MAU, con una exención para el uso exclusivamente interno. [6]

## Cronología

- 2026-12-24: Tencent Hunyuan lanzó Hy4.1 Flash de pesos abiertos (BF16 e INT4) en Hugging Face y GitHub bajo la licencia Tencent Hy License 1.0. [3][6][7][8]
- 2026-12-26: OpenRouter publicó las tarifas estándar de API ($0,07/$0,281/$0,003) y se difundieron recetas de despliegue (vLLM, SGLang y compilaciones GGUF de AngelSlim). [1][2][3][9]

## Fuentes

1. tencent/Hy4.1-flash vLLM Recipe. vLLM Recipes. https://recipes.vllm.ai/tencent/Hy4.1-flash (consultado 2026-12-26; tier 2: academic or news)
2. Hy4.1-flash Cookbook. SGLang Documentation. https://docs.sglang.io/cookbook/autoregressive/Tencent/Hy4.1-flash (consultado 2026-12-26; tier 2: academic or news)
3. Tencent: Hy4.1 flash - API Pricing & Providers. OpenRouter. publicado 2026-12-24. https://openrouter.ai/tencent/hy4.1-flash (consultado 2026-12-26; tier 2: academic or news)
4. Tencent-Hunyuan/Hy4.1-flash (GitHub Repository). GitHub (Tencent Hunyuan). https://github.com/Tencent-Hunyuan/Hy4.1-flash (consultado 2026-12-26; tier 3: official site)
5. Tencent-Hunyuan/Hy4.1-flash README.md. GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/README.md (consultado 2026-12-26; tier 3: official site)
6. Tencent-Hunyuan/Hy4.1-flash LICENSE (Tencent Hy License, Version 1.0). GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/LICENSE (consultado 2026-12-26; tier 3: official site)
7. tencent/Hy4.1-flash (Model Card). Hugging Face (Tencent). publicado 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash (consultado 2026-12-26; tier 3: official site)
8. tencent/Hy4.1-flash-INT4 (Model Card). Hugging Face (Tencent). publicado 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash-INT4 (consultado 2026-12-26; tier 3: official site)
9. AngelSlim/Hy4.1-flash-GGUF (Quantized GGUF Builds). Hugging Face (AngelSlim). https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF (consultado 2026-12-26; tier 3: official site)
10. tencent/Hy4.1-flash config.json. Hugging Face (Tencent). https://huggingface.co/tencent/Hy4.1-flash/raw/main/config.json (consultado 2026-12-26; tier 3: official site)
11. Tencent gives developers a new office AI model at the same usage prices. Superpower Daily. publicado 2026-12-24. https://superpowerdaily.com/posts/tencent-gives-developers-a-new-office-ai-model-at-the-same-usage-prices (consultado 2026-12-26; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Tencent Hy4.1 Flash." Versión 67b9e4e7, 2026-12-26. https://mimirwiki.com/es/wiki/hy4-1-flash
---

Canonical page: [https://mimirwiki.com/es/wiki/hy4-1-flash](https://mimirwiki.com/es/wiki/hy4-1-flash)
