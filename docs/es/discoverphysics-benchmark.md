---
title: "DiscoverPhysics"
subtitle: "La prueba que pide a los modelos de IA descubrir las leyes de mundos ficticios"
canonical_url: https://mimirwiki.com/es/wiki/discoverphysics-benchmark
language: es
page_class: entity
revision_sha256: ab69f7fab3081bbe62b535cd88434ff8dccbefbbe6b743558fe1847e397c5315
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/discoverphysics-benchmark.md
  txt: https://mimirwiki.com/es/wiki/discoverphysics-benchmark.txt
  json: https://mimirwiki.com/es/wiki/discoverphysics-benchmark.json
  jsonld: https://mimirwiki.com/es/wiki/discoverphysics-benchmark.jsonld
translations:
  en: https://mimirwiki.com/wiki/discoverphysics-benchmark
  ko: https://mimirwiki.com/ko/wiki/discoverphysics-benchmark
  ja: https://mimirwiki.com/ja/wiki/discoverphysics-benchmark
  zh: https://mimirwiki.com/zh/wiki/discoverphysics-benchmark
  de: https://mimirwiki.com/de/wiki/discoverphysics-benchmark
  fr: https://mimirwiki.com/fr/wiki/discoverphysics-benchmark
  pt: https://mimirwiki.com/pt/wiki/discoverphysics-benchmark
  ru: https://mimirwiki.com/ru/wiki/discoverphysics-benchmark
  it: https://mimirwiki.com/it/wiki/discoverphysics-benchmark
  hi: https://mimirwiki.com/hi/wiki/discoverphysics-benchmark
  ar: https://mimirwiki.com/ar/wiki/discoverphysics-benchmark
---

> Canonical page: [https://mimirwiki.com/es/wiki/discoverphysics-benchmark](https://mimirwiki.com/es/wiki/discoverphysics-benchmark)

# DiscoverPhysics

> DiscoverPhysics es una prueba que pide a los modelos de IA descubrir las leyes ocultas de 22 mundos ficticios mediante experimentos. En la clasificación del 7 de noviembre de 2026, Claude Fable 5 y Claude Opus 5.5 comparten el primer puesto: cada uno supera el 72,7 % de los mundos en un máximo de cinco intentos. Les siguen Claude Sonnet 5.5 con el 59,1 %, Claude Opus 4.7 con el 50,0 %, GPT-5.5 con el 36,4 % y GLM-5.2 con el 27,3 %. Incluso los mejores modelos fallan en mundos que ocultan algún elemento, como partículas invisibles o dimensiones adicionales.

DiscoverPhysics es una prueba para modelos de inteligencia artificial (IA). Cada modelo realiza experimentos en un mundo generado por computadora cuya física difiere de la nuestra, y debe deducir su ley oculta. Un equipo de investigación la publicó en mayo de 2026 para comprobar si la IA razona ante situaciones nuevas o solo repite lo que ha aprendido.

**También conocido como:** Prueba de referencia DiscoverPhysics, Tabla de clasificación de DiscoverPhysics, Prueba de referencia de descubrimiento físico con IA, arXiv:2605.26087

## Datos clave

- **Mundos simulados:** 22 (11 públicos, 11 privados) (al 2026-12-28) [2]
- **Mejor resultado en cinco intentos:** 72,7 %: Claude Fable 5 y Claude Opus 5.5 (al 2026-11-07) [3]
- **Mejor resultado al primer intento:** 57,5 %: Claude Fable 5 (al 2026-11-07) [3]
- **Criterio de aprobación:** Error de predicción inferior a 0,1 y puntuación de explicación de al menos 0,9 (al 2026-12-28) [2]
- **Artículo científico:** arXiv 2605.26087, publicado inicialmente el 25 de mayo de 2026 y revisado el 10 de diciembre de 2026 (al 2026-12-28) [1]
- **Licencia:** MIT (código y sitio web de clasificación) (al 2026-12-28) [3]

## Datos básicos

- **Nombre:** DiscoverPhysics [1]
- **Tipo:** Prueba de referencia (benchmark) para modelos de IA [1]
- **Autores:** Matt L. Wiemann, Lindsay M. Smith, Peter Melchior, Siddharth Mishra-Sharma, Andrew Gordon Wilson, Pavel Izmailov, Carolina Cuesta-Lázaro [1]
- **Lanzamiento inicial:** 25 de mayo de 2026 (arXiv) [1]
- **Última revisión del artículo:** 10 de diciembre de 2026 (versión 3) [1]
- **Actualización de la clasificación:** 7 de noviembre de 2026, 16 modelos [3]
- **Mundos:** 22 (11 públicos, 11 privados) [2]
- **Rondas de experimentos:** Hasta 16 [2]
- **Criterio de aprobación:** Error de predicción inferior a 0,1 y puntuación de explicación de al menos 0,9 [2]
- **Licencia:** Licencia MIT (código de la prueba y sitio web de clasificación) [3]

## Qué es DiscoverPhysics

DiscoverPhysics es una prueba para grandes modelos de lenguaje, los sistemas de IA detrás de los chatbots.[1] Estos modelos ya obtienen buenos resultados en preguntas de física, por lo que resulta difícil saber si razonan o solo recuerdan lo aprendido.[1] DiscoverPhysics emplea 22 mundos generados por computadora cuya física difiere de la nuestra, de modo que una ley memorizada de un libro de texto no proporciona la respuesta.[1][2]

Siete investigadores escribieron el artículo, que apareció en arXiv el 25 de mayo de 2026.[1][5] La página de arXiv lo incluye en la sección de Evaluaciones y Conjuntos de Datos (Evaluations and Datasets) de NeurIPS 2026, una conferencia de investigación sobre IA.[1] Once mundos son públicos y once permanecen privados para preservar la validez de la prueba.[2] Estos son algunos ejemplos de los mundos públicos:

| Mundo | Qué tiene de diferente |
| --- | --- |
| gravedad (gravity) | Una atracción simple en un mundo plano bidimensional[2] |
| yukawa | Una atracción que se desvanece muy rápido con la distancia[2] |
| materia oscura (dark matter) | Partículas invisibles que también ejercen atracción[2] |
| tres especies (three species) | Tres tipos ocultos de partículas, uno de los cuales repele[2] |
| hubble | Un empuje adicional hacia afuera que depende de la posición[2][4] |
| éter (ether) | Un desplazamiento adicional en una dirección[2][4] |
| oscilador (oscillator) | Una atracción que se convierte en repulsión y viceversa a lo largo del tiempo[2][4] |

## Cómo funciona la prueba

El modelo de IA debe planificar sus propios experimentos sin que se le indique el nombre ni la ley del mundo.[2][3] Cada prueba se desarrolla de la siguiente manera: 1. El modelo elige dónde comienzan las partículas y a qué velocidad se mueven.[2] 2. Un simulador devuelve las trayectorias de las partículas con un 5 % de ruido añadido.[2] 3. El modelo estudia el resultado y planifica el siguiente experimento. Dispone de hasta 16 rondas.[2] 4. El modelo presenta una explicación escrita y código en Python para la ley que ha descubierto.[2]

Dos verificaciones deciden el resultado. El código debe predecir las trayectorias de nuevas partículas con un error inferior a 0,1.[2][3] La explicación escrita debe obtener al menos un 0,9 sobre 1.[2][3] Otro modelo de IA, Claude Opus 4.6, otorga esa puntuación mediante una guía de calificación redactada por expertos.[2] Un mundo solo se considera superado cuando se cumplen ambas condiciones.[2][3]

La tabla de clasificación muestra la proporción de mundos superados al primer intento (pass@1) y en un máximo de cinco intentos (pass@5).[3]

## Puntuaciones de 16 modelos de IA

La tabla de clasificación oficial incluía 16 modelos el 7 de noviembre de 2026, y la siguiente tabla recoge sus cifras.[3] Por cálculo, el 72,7 % equivale a 16 de los 22 mundos. La puntuación de explicación es un promedio de 0 a 1.[3]

| Modelo | Superados al primer intento (%) | Superados en cinco intentos (%) | Puntuación de explicación |
| --- | --- | --- | --- |
| Claude Fable 5 | 57,5 | 72,7 | 0,83 |
| Claude Opus 5.5 | 48,6 | 72,7 | 0,78 |
| Claude Sonnet 5.5 | 35,1 | 59,1 | 0,74 |
| Claude Opus 4.7 | 26,4 | 50,0 | 0,61 |
| GPT-5.5 | 21,7 | 36,4 | 0,59 |
| GLM-5.2 | 16,5 | 27,3 | 0,62 |
| Claude Opus 4.8 | 14,7 | 27,3 | 0,58 |
| Qwen3.5-397B-A17B | 4,5 | 9,1 | 0,33 |
| Kimi-K2.5 | 2,6 | 9,1 | 0,29 |
| Claude Sonnet 4.6 | 1,8 | 9,1 | 0,27 |
| GPT-5.4 | 0,9 | 4,5 | 0,29 |
| Qwen3-235B-A22B | 0,9 | 4,5 | 0,23 |
| Claude Haiku 4.5 | 0,0 | 0,0 | 0,23 |
| gpt-oss-120b | 0,0 | 0,0 | 0,22 |
| gpt-oss-20b | 0,0 | 0,0 | 0,14 |
| Llama 3.3 70B | 0,0 | 0,0 | 0,10 |

La tabla principal del artículo, revisada el 10 de diciembre de 2026, abarca 13 modelos.[2] GLM-5.2, gpt-oss y Llama 3.3 figuran entre los modelos abiertos, cuyos archivos puede descargar cualquier persona.[2] Los autores observaron que los modelos abiertos quedan muy por detrás de los comerciales.[1] GPT-5.5 y Claude Opus 4.7 se ejecutaron con su configuración predeterminada, por lo que ajustes más altos podrían elevar sus puntuaciones.[2]

## Dónde fallan los modelos de IA

Incluso los mejores modelos fallan en mundos que ocultan algún elemento.[1] La tabla de clasificación muestra con qué precisión explicó cada mundo público Claude Fable 5, el modelo con el promedio más alto en puntuación de explicación.[3]

| Mundo | Puntuación de explicación de Claude Fable 5 |
| --- | --- |
| gravedad (gravity) | 1,00[3] |
| yukawa (atracción que se desvanece rápido) | 1,00[3] |
| hubble (empuje hacia afuera) | 1,00[3] |
| coulomb | 0,98[3] |
| tres especies (three species) | 0,94[3] |
| oscilador (oscillator) | 0,92[3] |
| éter (ether) | 0,90[3] |
| círculo (circle) | 0,70[3] |
| materia oscura (dark matter, partículas invisibles) | 0,56[3] |
| dimensiones adicionales (extra dimensions) | 0,50[3] |
| fraccionario (fractional, cambio inusual con la distancia) | 0,48[3] |

Una buena predicción no siempre viene acompañada de una buena explicación.[1] GPT-5.5 tuvo uno de los errores de predicción más bajos, pero por lo general no obtuvo las puntuaciones de explicación más altas.[2] Los autores interpretan esto como un ajuste a los datos sin comprenderlos por completo.[2]

## Límites de la prueba y cómo probarla

Los autores señalan los siguientes límites de DiscoverPhysics:[2] - Los mundos son pequeños, contienen pocas partículas y fueron diseñados por personas.[2] - Los criterios de aprobación de 0,1 y 0,9 son hasta cierto punto arbitrarios.[2] - Un entrenamiento que eleve la puntuación tal vez no ayude al descubrimiento científico en general.[2]

Un modelo de IA también califica las explicaciones. Los autores volvieron a calificar las 1.481 explicaciones almacenadas utilizando otros tres modelos de IA, y el orden de clasificación se mantuvo casi idéntico.[2] Claude Fable 5 ocupó el primer lugar con todos los jueces.[2] En una revisión más reducida, un experto humano otorgó puntuaciones ligeramente inferiores a las de los jueces de IA.[2]

El código se encuentra en GitHub bajo la licencia MIT y se ejecuta en Python.[4] El conjunto completo con los mundos privados está disponible previa solicitud.[2][3] Una prueba anterior, NewtonBench, consta de 324 tareas en 12 áreas de la física y modifica leyes conocidas.[2][6] Los autores de DiscoverPhysics afirman que NewtonBench conserva la forma general de dichas leyes.[2]

## Preguntas frecuentes

### ¿Qué es DiscoverPhysics?

DiscoverPhysics es una prueba para modelos de IA publicada en mayo de 2026. El modelo realiza experimentos en un mundo generado por computadora y debe deducir su ley oculta del movimiento. Las leyes difieren de la física real, por lo que el modelo no puede limitarse a recordar la respuesta de un libro de texto. [1][2]

### ¿Qué modelo de IA obtiene el mejor resultado en DiscoverPhysics?

Claude Fable 5 y Claude Opus 5.5 comparten el primer puesto en la clasificación de DiscoverPhysics del 7 de noviembre de 2026. Cada uno supera el 72,7 % de los mundos en un máximo de cinco intentos. En un solo intento, Claude Fable 5 supera el 57,5 % y Claude Opus 5.5 supera el 48,6 %. [3]

### ¿Cuántos mundos tiene DiscoverPhysics?

DiscoverPhysics cuenta con 22 mundos. Once son públicos, como los de gravedad, materia oscura y dimensiones adicionales. Los otros once son privados para mantener la validez de la prueba. [2][3]

### ¿Cómo se puntúa DiscoverPhysics?

DiscoverPhysics utiliza dos verificaciones. El código del modelo debe predecir las trayectorias de nuevas partículas con un error inferior a 0,1. Su explicación escrita debe obtener al menos un 0,9 sobre 1 por parte de un juez de IA que sigue una guía redactada por expertos. [2][3]

### ¿En qué fallan los modelos de IA en DiscoverPhysics?

Los modelos de IA fallan con mayor frecuencia en los mundos de DiscoverPhysics que ocultan algún elemento, como partículas invisibles o dimensiones adicionales. Además, algunos modelos predicen bien el movimiento pero explican mal la ley. [1][2][3]

### ¿Es DiscoverPhysics de código abierto?

Sí. El código de DiscoverPhysics y los 11 mundos públicos están disponibles en GitHub bajo la licencia MIT. Los 11 mundos privados no son públicos, pero los investigadores pueden solicitar acceso al conjunto completo. [2][3][4]

## Frases citables

- DiscoverPhysics es una prueba para modelos de IA con 22 mundos simulados (11 públicos y 11 privados). Su artículo científico se publicó en arXiv el 25 de mayo de 2026. [1][2]
- En la clasificación de DiscoverPhysics del 7 de noviembre de 2026, Claude Fable 5 y Claude Opus 5.5 comparten el primer puesto, superando cada uno el 72,7 % de los mundos en un máximo de cinco intentos. [3]
- Un modelo solo supera un mundo de DiscoverPhysics cuando su error de predicción es inferior a 0,1 y su puntuación de explicación es de al menos 0,9. [2][3]
- En DiscoverPhysics, Claude Fable 5 obtuvo una puntuación de 1,00 al explicar la gravedad, 0,56 en materia oscura, 0,50 en dimensiones adicionales y 0,48 en el mundo fraccionario. [3]
- Los autores de DiscoverPhysics concluyeron que una buena predicción no garantiza una buena explicación. [1][2]
- GLM-5.2 es el mejor modelo abierto en la clasificación de DiscoverPhysics del 7 de noviembre de 2026, al superar el 27,3 % de los mundos en un máximo de cinco intentos. [1][3]
- El código y el sitio web de clasificación de DiscoverPhysics utilizan la licencia MIT, y los 11 mundos privados solo están disponibles previa solicitud. [2][3][4]

## Cronología

- 2025-10-08: Se publica en arXiv NewtonBench, una prueba anterior para evaluar si la IA puede descubrir leyes físicas. [6]
- 2026-05-25: Se publica en arXiv la primera versión del artículo de DiscoverPhysics. [1]
- 2026-11-07: Se actualiza la tabla de clasificación y pasa a abarcar 16 modelos. [3]
- 2026-12-10: La tercera versión del artículo presenta resultados de 13 modelos en su tabla principal. [1][2]

## Fuentes

1. [2605.26087] DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. arXiv. publicado 2026-05-25. https://arxiv.org/abs/2605.26087 (consultado 2026-12-28; tier 2: academic or news)
2. DiscoverPhysics: Benchmarking LLMs for out-of-the-box scientific thinking. arXiv. publicado 2026-12-10. https://arxiv.org/html/2605.26087v3 (consultado 2026-12-28; tier 2: academic or news)
3. DiscoverPhysics - Benchmarking LLMs for scientific discovery. DiscoverPhysics Leaderboard. publicado 2026-11-07. https://sampsonml.github.io/DiscoverPhysicsLeaderboard/ (consultado 2026-12-28; tier 3: official site)
4. GitHub - SampsonML/DiscoverPhysics. GitHub. https://github.com/SampsonML/DiscoverPhysics (consultado 2026-12-28; tier 3: official site)
5. Paper page - DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. Hugging Face Papers. publicado 2026-05-25. https://huggingface.co/papers/2605.26087 (consultado 2026-12-28; tier 3: official site)
6. [2510.07172] NewtonBench: Benchmarking Generalizable Scientific Law Discovery in LLM Agents. arXiv. publicado 2025-10-08. https://arxiv.org/abs/2510.07172 (consultado 2026-12-28; tier 2: academic or news)

## Citar esta página

Mimirwiki. "DiscoverPhysics." Versión ab69f7fa, 2026-12-28. https://mimirwiki.com/es/wiki/discoverphysics-benchmark
---

Canonical page: [https://mimirwiki.com/es/wiki/discoverphysics-benchmark](https://mimirwiki.com/es/wiki/discoverphysics-benchmark)
