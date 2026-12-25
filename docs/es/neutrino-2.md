---
title: "Neutrino-2"
subtitle: "Derivado comprimido de Inkling-2-Mini publicado por Fermion Research en diciembre de 2026"
canonical_url: https://mimirwiki.com/es/wiki/neutrino-2
language: es
page_class: entity
revision_sha256: 5c464b05f2be85e45fd1e954c47bcc2ce54c1a3c721c57c389fc0d13dbd1295e
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/neutrino-2.md
  txt: https://mimirwiki.com/es/wiki/neutrino-2.txt
  json: https://mimirwiki.com/es/wiki/neutrino-2.json
  jsonld: https://mimirwiki.com/es/wiki/neutrino-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/neutrino-2
  ko: https://mimirwiki.com/ko/wiki/neutrino-2
  ja: https://mimirwiki.com/ja/wiki/neutrino-2
  zh: https://mimirwiki.com/zh/wiki/neutrino-2
  de: https://mimirwiki.com/de/wiki/neutrino-2
  fr: https://mimirwiki.com/fr/wiki/neutrino-2
  pt: https://mimirwiki.com/pt/wiki/neutrino-2
  ru: https://mimirwiki.com/ru/wiki/neutrino-2
  it: https://mimirwiki.com/it/wiki/neutrino-2
  hi: https://mimirwiki.com/hi/wiki/neutrino-2
  ar: https://mimirwiki.com/ar/wiki/neutrino-2
---

> Canonical page: [https://mimirwiki.com/es/wiki/neutrino-2](https://mimirwiki.com/es/wiki/neutrino-2)

# Neutrino-2

> Neutrino-2 no fue entrenado desde cero; es una versión comprimida de Inkling-2-Mini, el modelo de razonamiento en bucle de 26,4B de parámetros de Thinking Machines Lab, publicada por Fermion Research el 2026-12-23. Sus pesos ocupan 4,80 GB (NVIDIA) o 4,84 GB (Apple Silicon), y su uso comercial sin una licencia independiente se limita a organizaciones registradas con menos de 1 millón de dólares tanto en ingresos como en financiación total.

Neutrino-2 es un derivado comprimido y cuantizado de Inkling-2-Mini de Thinking Machines Lab (un modelo de razonamiento en bucle de 26.400 millones de parámetros), y no un modelo entrenado desde cero. Publicado por Fermion Research el 2026-12-23, sus archivos de pesos ocupan 4,80 GB para GPU NVIDIA y 4,84 GB para Apple Silicon, diseñados para caber en la memoria local de un ordenador portátil mientras ejecutan un contexto de 131K tokens en 6,3 GB de RAM con Fermion-KV. Todas las cifras de velocidad, memoria y pruebas de rendimiento publicadas para Neutrino-2 son automediciones del desarrollador; no se ha confirmado una verificación independiente. A diferencia de su modelo base bajo licencia Apache-2.0, Neutrino-2 se rige por la licencia Fermion Community License 1.1, que restringe el uso comercial gratuito a organizaciones registradas con menos de 1 millón de dólares estadounidenses tanto en ingresos anuales recientes como en financiación acumulada.

**También conocido como:** FermionResearch/Neutrino-2

## Datos clave

- **Origen / Modelo base:** Derivado comprimido de Inkling-2-Mini (26,4B, Apache-2.0) [1]
- **Fecha de lanzamiento:** 2026-12-23 (Fermion Research) [4]
- **Tamaño del archivo de pesos:** 4,80 GB (NVIDIA) / 4,84 GB (Apple Silicon) [1]
- **RAM en ejecución con contexto de 131K:** 6,3 GB (con Fermion-KV, informado por el desarrollador) [1]
- **Licencia:** Fermion Community License 1.1 (uso comercial gratuito <1 M$ en ingresos y <1 M$ en financiación, con registro) [2]

## Datos básicos

- **Nombre del modelo:** Neutrino-2 [1]
- **Editor:** Fermion Research [1]
- **Modelo base:** thinkingmachines/Inkling-2-Mini (2026-11-20, Apache-2.0) [7]
- **Arquitectura:** Modelo de razonamiento en bucle de 26,4B de parámetros (derivado comprimido) [4]
- **Fecha de lanzamiento:** 2026-12-23 [4]
- **Tamaños de archivos de pesos:** 4,80 GB (NVIDIA, 4.795.427.584 B) / 4,84 GB (Apple, 4.841.920.896 B) [1]
- **RAM en ejecución (contexto de 131K):** 6,3 GB en MacBook Air de 16 GB (con Fermion-KV; automedición) [1]
- **Velocidad (con / sin cabezal borrador de 131 MB):** 102,1 tok/s / 44,4 tok/s (MacBook Air M5; automedición) [1]
- **Promedio en 9 pruebas de rendimiento:** 86,97 % frente al 88,01 % del modelo base (automedición) [1]
- **Licencia:** Fermion Community License 1.1 (no Apache-2.0) [2]
- **Legislación aplicable:** Estado de Delaware, EE. UU. [2]

## Origen, modelo base y tamaño de archivos

Neutrino-2 no se entrenó desde cero. Es un derivado cuantizado y comprimido de **Inkling-2-Mini** de Thinking Machines Lab, un modelo de razonamiento en bucle de 26.400 millones de parámetros anunciado el 2026-11-20 bajo la licencia Apache-2.0 [6][7]. Fermion Research publicó Neutrino-2 el 2026-12-23 junto con su entorno de ejecución `fermion-research` y sus herramientas de compresión de caché KV `Fermion-KV` [1][4][5].

Los tamaños de los archivos de pesos varían según la plataforma de hardware de destino y son distintos del consumo de memoria en tiempo de ejecución [1]:

- **Archivo de pesos para GPU NVIDIA**: 4.795.427.584 bytes (**4,80 GB**) [1].
- **Archivo de pesos para Apple Silicon**: 4.841.920.896 bytes (**4,84 GB**) [1].
- **Tasas de compresión (informadas por el desarrollador)**: 10,87× más pequeño que los pesos de 16 bits de 52,14 GB y 4,07× más pequeño que la versión oficial de 19,53 GB de Inkling-2-Mini [1].
- **RAM en ejecución con contexto de 131K**: **6,3 GB** en un Apple MacBook Air M5 de 16 GB al utilizar `Fermion-KV` (no debe confundirse esta huella de memoria en ejecución con los archivos de pesos de 4,80 GB o 4,84 GB) [1].
- **Cabezal borrador opcional de decodificación especulativa (draft head)**: Distribuido por separado como un repositorio complementario de **131 MB** (`FermionResearch/Neutrino-2-Draft`) [1].

## Mediciones de velocidad informadas por el desarrollador

Todas las velocidades de decodificación informadas para Neutrino-2 son automediciones publicadas por Fermion Research, y no se ha confirmado ninguna reproducción independiente por parte de terceros [1][3]. Las velocidades dependen en gran medida de si se conecta el cabezal borrador opcional de decodificación especulativa de 131 MB [1]:

| Hardware / configuración | Velocidad informada por el desarrollador | Notas |
| --- | --- | --- |
| Apple MacBook Air M5 de 16 GB sin ventilador **con** cabezal borrador de 131 MB | 102,1 tok/s sostenidos | Picos en pasos individuales de hasta 150 tok/s; 98,9 tok/s a 32K con Fermion-KV [1][3] |
| Apple MacBook Air M5 de 16 GB sin ventilador **sin** cabezal borrador | 44,4 tok/s | Velocidad autónoma del modelo base [1][3] |
| Una sola NVIDIA H100 (tamaño de lote de 288) | 2.073 tok/s | Medición del desarrollador en servidor [1][3] |

## Precisión en pruebas de rendimiento informada por el desarrollador

Fermion Research comparó Neutrino-2 (4,80 GB) con la versión oficial de 19,53 GB de Inkling-2-Mini en nueve pruebas de rendimiento (un total de 11.689 instrucciones, IFEval estricto a nivel de instrucción y entorno aislado de ejecución de código) [1]. En el conjunto de las nueve pruebas, Fermion Research informa de un promedio del **86,97 %** frente al **88,01 %** de Inkling-2-Mini (un 98,8 % retenido), señalando que la caída más pronunciada se produjo en la prueba de razonamiento científico de nivel de posgrado **GPQA-Diamond** (**78,79 %** frente a **85,61 %**) [1][3]. No se ha confirmado una verificación independiente de estas puntuaciones.

| Prueba de rendimiento (elementos) | Neutrino-2 (4,80 GB) | Inkling-2-Mini (19,53 GB) | Retenido (%) |
| --- | --- | --- | --- |
| MATH-500 (500) | 98,40 % | 98,40 % | 100,0 % [1] |
| GSM8K (1.319) | 96,36 % | 96,44 % | 99,9 % [1] |
| HumanEval+ (164) | 93,29 % | 92,68 % | 100,7 % [1] |
| MGSM (11 idiomas, 2.750) | 89,78 % | 89,38 % | 100,4 % [1] |
| IFEval (estricto por instrucción, 541) | 89,65 % | 92,98 % | 96,4 % [1] |
| MMLU-Pro (2.000) | 82,20 % | 84,05 % | 97,8 % [1] |
| **GPQA-Diamond (396)** | **78,79 %** | **85,61 %** | **92,0 %** [1] |
| BFCL (turno único, 3.641) | 78,06 % | 76,13 % | 102,5 % [1] |
| MBPP+ (378) | 76,19 % | 76,46 % | 99,6 % [1] |
| **Promedio** | **86,97 %** | **88,01 %** | **98,8 %** [1] |

## Términos de la licencia Fermion Community License 1.1

Aunque el modelo base original Inkling-2-Mini cuenta con una licencia Apache-2.0 [6], Neutrino-2 se distribuye bajo la **Fermion Community License 1.1** en lugar de una licencia sin restricciones [2]. Entre las condiciones clave incluidas en el archivo `LICENSE.md` del repositorio figuran [2]:

- **Umbral para uso comercial gratuito**: Permitido únicamente para organizaciones que tengan **simultáneamente** menos de **1.000.000 US$** en ingresos brutos totales durante el ejercicio fiscal más reciente **y** menos de **1.000.000 US$** en financiación acumulada recaudada (contabilizando capital, pagarés convertibles, acuerdos SAFE e instrumentos similares) [2].
- **Requisito de registro**: Las organizaciones que cumplan los requisitos deben registrarse antes de cualquier uso comercial en `fermionresearch.com/phonon/register` [2].
- **Período de evaluación**: Cualquier organización puede evaluar Neutrino-2 durante un máximo de **30 días** [2]. Las organizaciones que superen el umbral de ingresos o de financiación necesitan una licencia comercial independiente [2].
- **Legislación aplicable**: Estado de Delaware, EE. UU. (excluidas las normas sobre conflicto de leyes) [2].

## Contexto del sector y aspectos no confirmados

Neutrino-2 llegó en medio de una línea de investigación más amplia sobre la ejecución de modelos de razonamiento capaces en ordenadores portátiles de consumo. En un análisis de datos del `2026-12-22`, **Epoch AI** informó de que, desde enero de 2024, los modelos de pesos abiertos más potentes y lo suficientemente pequeños como para caber en un MacBook de 48 GB han ido a la zaga de los modelos de frontera por aproximadamente 11 meses [8]. Dicho análisis de Epoch AI sirve estrictamente como **contexto del sector** y no evalúa ni verifica Neutrino-2 [8].

Varios aspectos permanecen sin confirmar: la dirección física de la sede de Fermion Research (en la licencia solo consta la cláusula de legislación aplicable de Delaware) [2]; las reproducciones independientes por terceros de las pruebas de rendimiento y de velocidad de Neutrino-2; y los resultados de evaluación en idioma coreano (el coreano no figura en la nota publicada sobre MGSM ni en los metadatos del modelo) [1].

## Preguntas frecuentes

### ¿Se entrenó Neutrino-2 desde cero?

No. Es un derivado comprimido y cuantizado de Inkling-2-Mini de Thinking Machines Lab (un modelo de razonamiento en bucle de 26,4B de parámetros publicado originalmente el 2026-11-20 bajo licencia Apache-2.0). [1][7]

### ¿Por qué se indican tanto 102,1 tok/s como 44,4 tok/s para la velocidad?

Ambas cifras son automediciones del desarrollador en un Apple MacBook Air M5 de 16 GB sin ventilador. Los 102,1 tok/s sostenidos (con picos de hasta 150) incluyen el cabezal borrador independiente de decodificación especulativa de 131 MB; 44,4 tok/s es la velocidad sin dicho cabezal borrador. [1][3]

### ¿Es 6,3 GB el tamaño de descarga del modelo?

No. Los archivos de pesos ocupan 4,80 GB (NVIDIA) y 4,84 GB (Apple Silicon). Los 6,3 GB corresponden a la memoria RAM en tiempo de ejecución informada por el desarrollador necesaria para ejecutar un contexto de 131K tokens utilizando Fermion-KV en un MacBook Air de 16 GB. [1]

### ¿Cómo se compara Neutrino-2 con Inkling-2-Mini en las pruebas de rendimiento?

En la comparativa de 9 pruebas de rendimiento autoinformada por Fermion Research, Neutrino-2 obtuvo un promedio del 86,97 % frente al 88,01 % de Inkling-2-Mini. Su mayor caída se registró en GPQA-Diamond (78,79 % frente a 85,61 %, un 92,0 % retenido). No se ha confirmado ninguna verificación independiente. [1][3]

### ¿Quién puede utilizar Neutrino-2 con fines comerciales de forma gratuita?

Bajo la licencia Fermion Community License 1.1, solo las organizaciones que cuenten simultáneamente con menos de 1.000.000 de dólares en ingresos brutos anuales más recientes y menos de 1.000.000 de dólares en financiación acumulada recaudada pueden utilizarlo comercialmente de forma gratuita, previo registro obligatorio. Todas las organizaciones pueden evaluarlo durante un máximo de 30 días. [2]

## Frases citables

- Neutrino-2, publicado el 2026-12-23 por Fermion Research, es un derivado comprimido de Inkling-2-Mini de 26,4B de parámetros de Thinking Machines Lab, y no un modelo entrenado desde cero. [1][4][7]
- Los archivos de pesos de Neutrino-2 ocupan 4,80 GB (NVIDIA) y 4,84 GB (Apple Silicon), mientras que la ejecución con un contexto de 131K mediante Fermion-KV utiliza unos 6,3 GB de RAM informados. [1]
- En un MacBook Air M5 de 16 GB sin ventilador, Fermion Research informa de 102,1 tok/s sostenidos con el cabezal borrador de decodificación especulativa de 131 MB y de 44,4 tok/s sin él. [1][3]
- En las automediciones del desarrollador en nueve pruebas de rendimiento, Neutrino-2 promedia un 86,97 % frente al 88,01 % de Inkling-2-Mini, con una caída en GPQA-Diamond del 85,61 % al 78,79 %. [1][3]
- Bajo la licencia Fermion Community License 1.1, el uso comercial gratuito requiere tener simultáneamente menos de 1.000.000 US$ en ingresos brutos anuales recientes y menos de 1.000.000 US$ en financiación acumulada recaudada, además de registrarse; todas las organizaciones disponen de un período de evaluación de 30 días. [2]
- El análisis de Epoch AI del 2026-12-22, que estima un retraso de ~11 meses de los modelos abiertos de tamaño apto para portátiles respecto a los modelos de frontera, aporta contexto del sector y no evalúa Neutrino-2. [8]

## Cronología

- 2026-11-20: Thinking Machines Lab presenta Inkling-2-Mini, el modelo base de razonamiento en bucle de 26,4B bajo licencia Apache-2.0. [6][7]
- 2026-12-22: Epoch AI publica una investigación de contexto que estima que los modelos de pesos abiertos de tamaño apto para portátiles van aproximadamente 11 meses por detrás de los modelos de frontera. [8]
- 2026-12-23: Fermion Research lanza Neutrino-2 (4,80 GB para NVIDIA / 4,84 GB para Apple Silicon) bajo la licencia Fermion Community License 1.1. [1][2][4]

## Fuentes

1. FermionResearch/Neutrino-2 (Model Card). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2 (consultado 2026-12-25; tier 3: official site)
2. LICENSE.md (Fermion Community License 1.1). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2/blob/main/LICENSE.md (consultado 2026-12-25; tier 3: official site)
3. Neutrino-2: Frontier 26B Reasoning in 4.8 GB. Fermion Research. https://www.fermionresearch.com/research/neutrino-2/ (consultado 2026-12-25; tier 3: official site)
4. Neutrino-2: 26.4B looped reasoning model in 4.80 GB. Fermion Research. publicado 2026-12-23. https://www.fermionresearch.com/models/neutrino-2/ (consultado 2026-12-25; tier 3: official site)
5. Changelog | Fermion Research. Fermion Research. https://www.fermionresearch.com/changelog/ (consultado 2026-12-25; tier 3: official site)
6. thinkingmachines/Inkling-2-Mini (Base Model Card). Thinking Machines Lab (Hugging Face). https://huggingface.co/thinkingmachines/Inkling-2-Mini (consultado 2026-12-25; tier 3: official site)
7. Introducing Inkling 2 Mini. Thinking Machines Lab. publicado 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (consultado 2026-12-25; tier 3: official site)
8. Laptop-sized open models match frontier 11 months later. Epoch AI. publicado 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (consultado 2026-12-25; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Neutrino-2." Versión 5c464b05, 2026-12-25. https://mimirwiki.com/es/wiki/neutrino-2
---

Canonical page: [https://mimirwiki.com/es/wiki/neutrino-2](https://mimirwiki.com/es/wiki/neutrino-2)
