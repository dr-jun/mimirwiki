---
title: "FLUNG 8B"
subtitle: "Modelo de flujo para el lenguaje de Black Forest Labs que genera texto mediante la eliminación iterativa de ruido en bloques de 128 tokens procesados en paralelo"
canonical_url: https://mimirwiki.com/es/wiki/flung-8b
language: es
page_class: entity
revision_sha256: 79a7231d633d5ea54f553e05de797b2259944a87618dce59696ff3bc1795f3b6
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/flung-8b.md
  txt: https://mimirwiki.com/es/wiki/flung-8b.txt
  json: https://mimirwiki.com/es/wiki/flung-8b.json
  jsonld: https://mimirwiki.com/es/wiki/flung-8b.jsonld
translations:
  en: https://mimirwiki.com/wiki/flung-8b
  ko: https://mimirwiki.com/ko/wiki/flung-8b
  ja: https://mimirwiki.com/ja/wiki/flung-8b
  zh: https://mimirwiki.com/zh/wiki/flung-8b
  de: https://mimirwiki.com/de/wiki/flung-8b
  fr: https://mimirwiki.com/fr/wiki/flung-8b
  pt: https://mimirwiki.com/pt/wiki/flung-8b
  ru: https://mimirwiki.com/ru/wiki/flung-8b
  it: https://mimirwiki.com/it/wiki/flung-8b
  hi: https://mimirwiki.com/hi/wiki/flung-8b
  ar: https://mimirwiki.com/ar/wiki/flung-8b
---

> Canonical page: [https://mimirwiki.com/es/wiki/flung-8b](https://mimirwiki.com/es/wiki/flung-8b)

# FLUNG 8B

> FLUNG 8B es un modelo de flujo para el lenguaje con pesos abiertos, entrenado desde cero por Black Forest Labs con aproximadamente un billón de tokens de texto de fuentes abiertas. Se publicó el 3 de diciembre de 2026 bajo la licencia CC-BY-NC-4.0. Los modelos autorregresivos emiten un token por pasada hacia delante. FLUNG 8B elimina ruido en paralelo en bloques de 128 tokens y, en las pruebas del desarrollador, genera entre 2 y 4 tokens por pasada, con un máximo de 6,5 mediante parada temprana.

FLUNG 8B (nombre derivado de FLUx + laNGuage) es un modelo de flujo para el lenguaje desarrollado por la empresa alemana Black Forest Labs y publicado el 3 de diciembre de 2026. Genera texto refinando de forma iterativa y en paralelo bloques de 128 tokens mediante el ajuste variacional de flujos (variational flow matching).

**También conocido como:** FLUNG, Black Forest Labs FLUNG 8B

## Datos clave

- **Desarrollador:** Black Forest Labs (Alemania) [1]
- **Fecha de publicación:** 2026-12-03 (arXiv:2612.06003) (al 2026-12-08) [4]
- **Método de entrenamiento:** Ajuste variacional de flujos (aprox. un billón de tokens de fuentes abiertas) [4]
- **Tamaño del bloque y velocidad:** Bloques de 128 tokens, hasta 6,5 tok/fwd con parada temprana (al 2026-12-03) [1]
- **Licencia:** CC-BY-NC-4.0 (uso no comercial) (al 2026-12-08) [6]

## Datos básicos

- **Desarrollador:** Black Forest Labs [1]
- **Fecha de publicación:** 2026-12-03 [1]
- **Tipo de modelo:** Modelo de flujo para el lenguaje (ajuste variacional de flujos) [4]
- **Datos de entrenamiento:** Aproximadamente un billón de tokens (solo datos de fuentes abiertas) [4]
- **Tamaño del bloque:** 128 tokens [1]
- **Rendimiento en paralelo:** De 2 a 4 tok/fwd (de 4,8 a 6,5 con parada temprana) [1]
- **Licencia:** CC-BY-NC-4.0 [6]
- **Prepublicación y pesos:** arXiv:2612.06003 / Hugging Face [2]

## Diferencias entre FLUNG 8B y los modelos de lenguaje autorregresivos

Los grandes modelos de lenguaje autorregresivos convencionales generan texto de forma secuencial y emiten un solo token por cada pasada hacia delante de la red neuronal.[1] Black Forest Labs presentó FLUNG 8B (FLUx + laNGuage) el 3 de diciembre de 2026 junto con la prepublicación `arXiv:2612.06003`. Se trata de un modelo de flujo para el lenguaje entrenado desde cero mediante ajuste variacional de flujos con aproximadamente un billón de tokens de texto de fuentes abiertas.[1][4]

Durante la generación, FLUNG 8B elimina ruido de forma iterativa en bloques de 128 tokens procesados en paralelo, en lugar de predecir un token a la vez.[1] Black Forest Labs informa de que, en una comparación controlada entre modelos de mil millones de parámetros con los mismos datos, el mismo tokenizador y el mismo presupuesto de cómputo, el modelo de flujo conservó mejor la calidad durante la decodificación en paralelo que los modelos de referencia de difusión discreta.[1][4]

## Pruebas del desarrollador y tokens por pasada hacia delante

En la evaluación de Black Forest Labs, la métrica de tokens por pasada hacia delante (tok/fwd) indica cuántos tokens de salida produce en promedio cada pasada de la red neuronal al procesar un bloque de 128 tokens. Los modelos autorregresivos producen 1 tok/fwd.[1] Con 64 pasos de eliminación de ruido por bloque de 128 tokens, FLUNG 8B genera unos 2 tok/fwd, cifra que sube a unos 4 tok/fwd con 32 pasos. Si se activa la parada temprana cuando se estabiliza la salida del bloque, la cifra aumenta a 4,8 tok/fwd con un máximo de 64 pasos y hasta 6,5 tok/fwd con un máximo de 32 pasos. La destilación llegó a reducir el número de pasadas hacia delante a una treceava parte del que requería el modelo maestro completo.[1][4]

En las pruebas de matemáticas, programación y seguimiento de instrucciones, Black Forest Labs informa de que FLUNG 8B iguala o supera el rendimiento de modelos anteriores de difusión discreta de código abierto. En GSM8K y en las pruebas de programación, iguala o supera a iLLaDA 8B, y en MATH queda por detrás. En MT-Bench iguala a LLaDA y Dream y queda por detrás de LLaDA 1.5 e iLLaDA 8B.[1]

## Pesos publicados, configuración y condiciones de la licencia

Black Forest Labs publicó los pesos de FLUNG 8B, la configuración del modelo (`config.json`) y la documentación de uso en Hugging Face (`black-forest-labs/flung-8b`) entre el 3 y el 4 de diciembre de 2026.[2][3][5] Los pesos se distribuyen bajo la licencia Creative Commons Atribución-NoComercial 4.0 Internacional (`cc-by-nc-4.0`), que permite la investigación y el uso no comercial y excluye el despliegue comercial sin restricciones.[2][6]

## Evaluaciones independientes pendientes de confirmación

Al 8 de diciembre de 2026, seguía pendiente la confirmación mediante evaluaciones independientes de la calidad de las respuestas de FLUNG 8B, la latencia efectiva y el coste de ofrecer el modelo en producción con hardware estándar, así como de sus ventajas y desventajas prácticas frente a modelos autorregresivos optimizados. La información disponible procede del artículo y de la entrada de blog de Black Forest Labs.[1][4]

## Preguntas frecuentes

### ¿En qué se diferencia FLUNG 8B de los modelos de lenguaje autorregresivos?

Los modelos autorregresivos emiten un token por pasada hacia delante de forma secuencial. FLUNG 8B es un modelo de flujo para el lenguaje entrenado mediante ajuste variacional de flujos que elimina ruido de bloques de 128 tokens en paralelo a lo largo de varios pasos. [1][4]

### ¿Qué mide la métrica de tokens por pasada hacia delante (tok/fwd) en FLUNG 8B?

Mide el número medio de tokens generados en cada pasada de la red neuronal. En las pruebas del desarrollador, FLUNG 8B genera 2 tok/fwd con 64 pasos por bloque de 128 tokens, 4 con 32 pasos y hasta 6,5 tok/fwd con parada temprana. [1]

### ¿Se pueden usar comercialmente los pesos de FLUNG 8B?

No. El repositorio publicado en Hugging Face distribuye los pesos de FLUNG 8B bajo la licencia CC-BY-NC-4.0, que limita su uso a fines no comerciales. [2][6]

### ¿Se inicializó FLUNG 8B a partir de un modelo autorregresivo?

No. Black Forest Labs afirma que FLUNG 8B se entrenó desde cero mediante ajuste variacional de flujos, usando exclusivamente datos de fuentes abiertas que sumaban aproximadamente un billón de tokens. [1][4]

## Frases citables

- Black Forest Labs publicó FLUNG 8B y la prepublicación técnica arXiv:2612.06003 el 3 de diciembre de 2026. [1][4]
- FLUNG 8B se entrenó desde cero mediante ajuste variacional de flujos con aproximadamente un billón de tokens de texto de fuentes abiertas. [4]
- FLUNG 8B elimina ruido en paralelo en bloques de 128 tokens y, en los experimentos del desarrollador, alcanza 2 tok/fwd con 64 pasos, 4 tok/fwd con 32 pasos y hasta 6,5 tok/fwd con parada temprana. [1]
- Black Forest Labs informa de que, tras la destilación de FLUNG, el número de pasadas hacia delante llegó a reducirse a una treceava parte del que requería el modelo completo. [1][4]
- Los pesos de FLUNG 8B en Hugging Face se distribuyen bajo la licencia CC-BY-NC-4.0, que limita su uso a fines no comerciales. [2][6]

## Cronología

- 2026-12-03: Black Forest Labs anuncia FLUNG 8B y publica la prepublicación técnica arXiv:2612.06003. [1][4]
- 2026-12-04: Se publican en Hugging Face (black-forest-labs/flung-8b) los pesos del modelo, el archivo config.json y los archivos de la licencia CC-BY-NC-4.0. [3][5][6]

## Fuentes

1. FLUNG: Towards Training Your Language Flow Model from Scratch. Black Forest Labs. publicado 2026-12-03. https://bfl.ai/research/flung (consultado 2026-12-08; tier 3: official site)
2. black-forest-labs/flung-8b Model Card. Black Forest Labs (Hugging Face). publicado 2026-12-03. https://huggingface.co/black-forest-labs/flung-8b (consultado 2026-12-08; tier 3: official site)
3. black-forest-labs/flung-8b Repository Files. Black Forest Labs (Hugging Face). publicado 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/tree/main (consultado 2026-12-08; tier 3: official site)
4. Towards Training Your Language Flow Model from Scratch (arXiv:2612.06003). Adnen Abdessaied et al. (arXiv). publicado 2026-12-03. https://arxiv.org/abs/2612.06003 (consultado 2026-12-08; tier 2: academic or news)
5. config.json - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). publicado 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/config.json (consultado 2026-12-08; tier 3: official site)
6. LICENSE (CC-BY-NC-4.0) - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). publicado 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/LICENSE (consultado 2026-12-08; tier 3: official site)

## Citar esta página

Mimirwiki. "FLUNG 8B." Versión 79a7231d, 2026-12-08. https://mimirwiki.com/es/wiki/flung-8b
---

Canonical page: [https://mimirwiki.com/es/wiki/flung-8b](https://mimirwiki.com/es/wiki/flung-8b)
