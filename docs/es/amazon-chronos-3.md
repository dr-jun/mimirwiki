---
title: "Amazon Chronos-3"
subtitle: "Familia de modelos fundacionales de Amazon para series temporales probabilísticas, con licencia Apache 2.0"
canonical_url: https://mimirwiki.com/es/wiki/amazon-chronos-3
language: es
page_class: entity
revision_sha256: 94ce989ef460a5c71803564a666477a890f81ebf738626ff0c62deacfae3e6fd
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/amazon-chronos-3.md
  txt: https://mimirwiki.com/es/wiki/amazon-chronos-3.txt
  json: https://mimirwiki.com/es/wiki/amazon-chronos-3.json
  jsonld: https://mimirwiki.com/es/wiki/amazon-chronos-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-chronos-3
  ko: https://mimirwiki.com/ko/wiki/amazon-chronos-3
  ja: https://mimirwiki.com/ja/wiki/amazon-chronos-3
  zh: https://mimirwiki.com/zh/wiki/amazon-chronos-3
  de: https://mimirwiki.com/de/wiki/amazon-chronos-3
  fr: https://mimirwiki.com/fr/wiki/amazon-chronos-3
  pt: https://mimirwiki.com/pt/wiki/amazon-chronos-3
  ru: https://mimirwiki.com/ru/wiki/amazon-chronos-3
  it: https://mimirwiki.com/it/wiki/amazon-chronos-3
  hi: https://mimirwiki.com/hi/wiki/amazon-chronos-3
  ar: https://mimirwiki.com/ar/wiki/amazon-chronos-3
---

> Canonical page: [https://mimirwiki.com/es/wiki/amazon-chronos-3](https://mimirwiki.com/es/wiki/amazon-chronos-3)

# Amazon Chronos-3

> Chronos-3 está disponible en cinco tamaños, desde chronos-3-tiny (25 millones de parámetros) hasta chronos-3-large (1500 millones). Genera pronósticos univariantes, multivariantes y con covariables sin ajuste previo (zero-shot). Frente a Chronos-2, amplía el contexto máximo de 8192 a 32 768 pasos y pasa de 21 a 103 niveles de cuantiles (de 0,001 a 0,999). Permite orientar el pronóstico en lenguaje natural mediante un LLM independiente que convierte las descripciones de eventos en texto estructurado, y pronostica directamente las distribuciones de la suma, el máximo y el mínimo. El anuncio del blog, la etiqueta v3.0.0 de GitHub, el paquete 3.0.0 de PyPI y las fichas de Hugging Face están fechados el 4 de diciembre de 2026. La entrada de novedades del README lleva fecha del 6 de diciembre de 2026.

Amazon Chronos-3 es una familia de modelos fundacionales de pesos abiertos para el pronóstico probabilístico de series temporales (TSFM, por sus siglas en inglés), publicada por Amazon Science en diciembre de 2026 con la licencia Apache 2.0.

**También conocido como:** Chronos-3, amazon/chronos-3-base, amazon/chronos-3-large

## Datos clave

- **Desarrollador:** Amazon Science [1]
- **Fecha de lanzamiento:** 4 de diciembre de 2026 (6 de diciembre en las novedades del README) [2]
- **Licencia:** Apache 2.0 [2]
- **Tamaños de los modelos:** 5 tamaños (25, 46, 156, 473 y 1500 millones de parámetros) [2]
- **Contexto máximo:** 32 768 pasos [5]
- **Niveles de cuantiles:** 103 niveles (de 0,001 a 0,999) [1]

## Datos básicos

- **Desarrollador:** Amazon Science [1]
- **Lanzamiento inicial:** 4 de diciembre de 2026 (v3.0.0) [3]
- **Predecesores:** Chronos (2024), Chronos-2 [7]
- **Tamaños de los modelos:** De tiny (25 millones de parámetros) a large (1500 millones) [2]
- **Longitud del contexto:** Hasta 32 768 pasos [5]
- **Cuantiles:** 103 niveles (de 0,001 a 0,999) [1]
- **Licencia:** Apache 2.0 [2]

## Descripción general y fechas de lanzamiento

A partir del marco original Chronos para series temporales, presentado en arXiv en marzo de 2024 (arXiv:2403.07815), y de su sucesor Chronos-2, Amazon Science publicó Chronos-3 como una familia de modelos de pesos abiertos con la licencia Apache 2.0.[1][7] El anuncio en el blog de Amazon Science, la etiqueta de lanzamiento `v3.0.0` de `chronos-forecasting` en GitHub, la versión `3.0.0` del paquete de PyPI y las fichas de los modelos en Hugging Face están fechados el 4 de diciembre de 2026. La sección de novedades del README del repositorio de GitHub indica el 6 de diciembre de 2026.[1][2][3][4][5][6]

## Tamaños de los modelos y especificaciones ampliadas

Chronos-3 se distribuye en cinco tamaños para su despliegue tanto en dispositivos periféricos como en centros de datos: `chronos-3-tiny` (25 millones de parámetros, 49,5 MB), `chronos-3-mini` (46 millones, 92,9 MB), `chronos-3-small` (156 millones, 311 MB), `chronos-3-base` (473 millones, 947 MB) y `chronos-3-large` (1500 millones, 3,02 GB).[2][5][6] Los modelos generan pronósticos probabilísticos univariantes, multivariantes y con covariables sin ajuste previo (zero-shot). En comparación con Chronos-2, Chronos-3 cuadruplica la ventana de contexto máxima, de 8192 a 32 768 pasos temporales, y aumenta la resolución de la salida probabilística de 21 a 103 niveles de cuantiles, que abarcan de 0,001 a 0,999.[1][2][5]

## Orientación en lenguaje natural y pronósticos de valores agregados

Chronos-3 incorpora dos funciones principales. La primera permite orientar el pronóstico en lenguaje natural añadiendo contexto cualitativo, como días festivos, promociones o interrupciones del suministro. En el flujo de trabajo de Amazon, un modelo de lenguaje de gran tamaño (LLM) independiente convierte las descripciones de eventos en formato libre en representaciones de texto estructurado, que Chronos-3 procesa junto con el historial de datos numéricos.[1][2]

La segunda permite pronosticar directamente las distribuciones de probabilidad de estadísticos de resumen como la suma, el máximo o el mínimo a lo largo del horizonte de pronóstico. Así se evita tener que aplicar después una agregación de Monte Carlo a las muestras generadas para cada paso.[1][2][5]

## Limitaciones actuales y cuestiones pendientes

En el momento del lanzamiento, la documentación de Amazon indicaba que la compatibilidad con el ajuste fino de Chronos-3 estaría disponible próximamente. La inferencia sin ajuste previo (zero-shot) era el flujo de trabajo principal admitido por `chronos-forecasting` v3.0.0.[2][3] La orientación en lenguaje natural depende de un LLM externo que estructura las notas del ámbito de aplicación antes de pasárselas a Chronos-3. A fecha del 7 de diciembre de 2026, seguían sin confirmarse la precisión en condiciones reales de producción, la latencia y el coste de extremo a extremo, la sensibilidad a los errores de conversión del LLM y el calendario exacto de incorporación del ajuste fino.[1][2]

## Preguntas frecuentes

### ¿Cómo funciona la orientación en lenguaje natural en Chronos-3?

Un LLM independiente convierte las descripciones en formato libre de eventos, como días festivos o promociones, en texto estructurado. Chronos-3 procesa ese texto junto con la serie temporal numérica para ajustar su pronóstico probabilístico. [1][2]

### ¿Se puede aplicar un ajuste fino a Chronos-3 en la versión 3.0.0?

Todavía no. La documentación de lanzamiento de Amazon indica que el ajuste fino estará disponible próximamente. La versión 3.0.0 se centra en pronósticos univariantes, multivariantes y con covariables sin ajuste previo (zero-shot). [2][3]

### ¿Qué tamaños de modelo incluye la familia Chronos-3?

Chronos-3 ofrece cinco conjuntos de pesos (checkpoints) con licencia Apache 2.0: tiny (25 millones de parámetros, 49,5 MB), mini (46 millones, 92,9 MB), small (156 millones, 311 MB), base (473 millones, 947 MB) y large (1500 millones, 3,02 GB). [2][5][6]

### ¿En qué aspectos mejora Chronos-3 a Chronos-2?

Chronos-3 amplía el contexto máximo de 8192 a 32 768 pasos, aumenta la resolución de los cuantiles de 21 a 103 niveles (de 0,001 a 0,999) e incorpora la orientación en lenguaje natural y los pronósticos directos de valores agregados. [1][2][5]

## Frases citables

- Amazon Chronos-3 se publica con la licencia Apache 2.0 en cinco tamaños: tiny (25 millones de parámetros), mini (46 millones), small (156 millones), base (473 millones) y large (1500 millones). [2][5][6]
- Chronos-3 amplía el contexto máximo a 32 768 pasos, frente a los 8192 de Chronos-2, y genera 103 niveles de cuantiles de 0,001 a 0,999, frente a los 21 de Chronos-2. [1][2][5]
- Chronos-3 incorpora la orientación en lenguaje natural mediante un LLM externo que convierte las descripciones de eventos en texto estructurado, además de pronósticos directos de valores agregados (suma, máximo y mínimo). [1][2]
- A fecha del 7 de diciembre de 2026, seguían sin confirmarse la precisión en producción ante errores de conversión del LLM externo, el coste total de servir los pronósticos y la fecha en que estaría disponible el ajuste fino de Chronos-3. [1][2]

## Cronología

- 2024-03-12: Investigadores de Amazon publican el artículo original sobre Chronos (arXiv:2403.07815), dedicado al uso de arquitecturas de modelos de lenguaje preentrenados para el pronóstico de series temporales. [7]
- 2026-12-04: Amazon Science publica la entrada del blog sobre Chronos-3, la versión v3.0.0 en GitHub, el paquete 3.0.0 en PyPI y cinco conjuntos de pesos de los modelos en Hugging Face con la licencia Apache 2.0. [1][3][4][5][6]
- 2026-12-06: La sección de novedades del README de chronos-forecasting en GitHub publica la entrada que anuncia el lanzamiento de Chronos-3. [2]

## Fuentes

1. Introducing Chronos-3: Steering forecasts with natural language. Amazon Science. publicado 2026-12-04. https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language (consultado 2026-12-07; tier 3: official site)
2. amazon-science/chronos-forecasting GitHub Repository. Amazon Science (GitHub). publicado 2026-12-06. https://github.com/amazon-science/chronos-forecasting (consultado 2026-12-07; tier 3: official site)
3. chronos-forecasting Release v3.0.0. Amazon Science (GitHub). publicado 2026-12-04. https://github.com/amazon-science/chronos-forecasting/releases/tag/v3.0.0 (consultado 2026-12-07; tier 3: official site)
4. chronos-forecasting 3.0.0 on PyPI. Python Package Index (PyPI). publicado 2026-12-04. https://pypi.org/project/chronos-forecasting/ (consultado 2026-12-07; tier 2: academic or news)
5. amazon/chronos-3-base Model Card. Amazon (Hugging Face). publicado 2026-12-04. https://huggingface.co/amazon/chronos-3-base (consultado 2026-12-07; tier 3: official site)
6. amazon/chronos-3-large Model Card. Amazon (Hugging Face). publicado 2026-12-04. https://huggingface.co/amazon/chronos-3-large (consultado 2026-12-07; tier 3: official site)
7. Chronos: Learning the Language of Time Series (arXiv:2403.07815). arXiv. publicado 2024-03-12. https://arxiv.org/abs/2403.07815 (consultado 2026-12-07; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Amazon Chronos-3." Versión 94ce989e, 2026-12-07. https://mimirwiki.com/es/wiki/amazon-chronos-3
---

Canonical page: [https://mimirwiki.com/es/wiki/amazon-chronos-3](https://mimirwiki.com/es/wiki/amazon-chronos-3)
