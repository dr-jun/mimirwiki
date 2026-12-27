---
title: "Modelo de mundo y acción (WAM)"
subtitle: "Tipo de modelo de IA para robots que predice cómo cambiará una escena y qué debe hacer el robot"
canonical_url: https://mimirwiki.com/es/wiki/world-action-model
language: es
page_class: concept
revision_sha256: d195ac8ea457150dec5f3b3fa35e79a0c5fe74e085288ea8c26f407181d40399
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/es/wiki/world-action-model.md
  txt: https://mimirwiki.com/es/wiki/world-action-model.txt
  json: https://mimirwiki.com/es/wiki/world-action-model.json
  jsonld: https://mimirwiki.com/es/wiki/world-action-model.jsonld
translations:
  en: https://mimirwiki.com/wiki/world-action-model
  ko: https://mimirwiki.com/ko/wiki/world-action-model
  ja: https://mimirwiki.com/ja/wiki/world-action-model
  zh: https://mimirwiki.com/zh/wiki/world-action-model
  de: https://mimirwiki.com/de/wiki/world-action-model
  fr: https://mimirwiki.com/fr/wiki/world-action-model
  pt: https://mimirwiki.com/pt/wiki/world-action-model
  ru: https://mimirwiki.com/ru/wiki/world-action-model
  it: https://mimirwiki.com/it/wiki/world-action-model
  hi: https://mimirwiki.com/hi/wiki/world-action-model
  ar: https://mimirwiki.com/ar/wiki/world-action-model
---

> Canonical page: [https://mimirwiki.com/es/wiki/world-action-model](https://mimirwiki.com/es/wiki/world-action-model)

# Modelo de mundo y acción (WAM)

> Un modelo de mundo y acción (WAM) es un modelo de IA para robots que predice cómo cambiará una escena junto con las acciones que el robot debe ejecutar. La mayoría de los WAM parten de un modelo de generación de video, mientras que los modelos de visión-lenguaje-acción (VLA) parten de un modelo entrenado con imágenes y texto. En una prepublicación de diciembre de 2026, un WAM superó a un modelo VLA diseñado y entrenado de forma equivalente en 62 de 114 tareas simuladas. En el mismo estudio, otro modelo VLA, π0.5, superó a ambos en un robot real, con 93 de 100 ensayos completados frente a 78 y 72. Generar video futuro también hace que muchos WAM sean lentos.

Un modelo de mundo y acción (WAM, por sus siglas en inglés: world action model) es un modelo de inteligencia artificial para robots que predice cómo cambiará la escena frente al robot y qué acciones debe realizar este. La mayoría se construye sobre modelos entrenados para generar video, por lo que aprenden cómo se mueven los objetos a partir de grandes volúmenes de grabaciones. Suelen compararse con los modelos de visión-lenguaje-acción (VLA), que se basan en modelos entrenados con imágenes y texto y pasan directamente de la vista actual y una instrucción a una acción. La mayor parte de las comparaciones publicadas datan de 2026 y no todas favorecen el mismo enfoque.

**También conocido como:** WAM, World Action Model, Modelo de mundo y acción

## Datos clave

- **Qué predice:** Escenas futuras y acciones del robot [1]
- **Tipos principales:** En cascada (primero el futuro, luego la acción) y conjunto (ambos a la vez) [2]
- **Modelos de NVIDIA:** DreamZero y GR00T 2 (al 2026-12-27) [1]
- **Costo de generar video futuro, en una prueba:** 399,91 ms por predicción en lugar de 83,25 ms [8]
- **Ensayos en robot real completados, en un estudio:** WAM 78, VLA equivalente 72, π0.5 (VLA) 93, de 100 cada uno [8]

## Datos básicos

- **Sigla:** WAM [1]
- **Campo:** Robótica, IA corporizada [2]
- **Predice:** Estados futuros del mundo y acciones del robot [2]
- **Tipos:** En cascada, conjunto [2]
- **Punto de partida habitual:** Modelo de video preentrenado [9]
- **Ejemplo temprano de la idea:** UniPi (2023) [4]
- **Modelos de NVIDIA:** DreamZero, GR00T 2 [1]
- **Otros modelos en pruebas publicadas:** LingBot-VA, Cosmos-Policy, Fast-WAM [9]
- **Comparado habitualmente con:** Modelos de visión-lenguaje-acción (VLA) [9]

## Qué es un modelo de mundo y acción y en qué se diferencia de un modelo VLA

El glosario de NVIDIA describe un modelo de mundo y acción como un modelo de IA para robótica que predice estados futuros del mundo junto con las acciones del robot.[1] Un artículo de revisión publicado en mayo de 2026 ofrece una definición similar y distingue dos tipos. Los modelos **en cascada** primero predicen el futuro y luego calculan las acciones a partir de él. Los modelos **conjuntos** predicen el futuro y las acciones de manera simultánea.[2]

Un **modelo del mundo** convencional predice cómo cambiará una escena, pero no controla un robot. Un modelo de mundo y acción vincula esa predicción con acciones que el robot puede llevar a cabo.[12]

|  | Modelo de visión-lenguaje-acción (VLA) | Modelo de mundo y acción (WAM) |
| --- | --- | --- |
| Parte de | Un modelo entrenado con imágenes y texto[1][9] | Un modelo entrenado con video[1][9] |
| Aprende | A pasar de la vista actual y una instrucción a una acción[1][2] | Cómo cambiará la escena, junto con la acción[1][2] |
| Cuando el robot opera | Predice la acción directamente[1] | Predice también imágenes futuras, u omite ese paso para ahorrar tiempo, como hace Fast-WAM[7] |
| Puntos débiles señalados | Nuevos movimientos físicos en lugares desconocidos[3] | Lento al generar el futuro; más débil cuando cambian la cámara o la posición inicial del robot[9] |

La frontera entre ambos no es nítida. Los autores de JAM, una prepublicación de octubre de 2026, sostienen que el debate mezcla tres decisiones distintas: de qué modelo preentrenado partir, si entrenar o no en la predicción del futuro, y si mantener esa predicción cuando el robot está en funcionamiento.[11]

## Historia de los modelos de mundo y acción y ejemplos conocidos

La idea de controlar un robot mediante video generado surgió antes que el nombre. **UniPi**, publicado en arXiv el 2023-01-31 y presentado en la conferencia NeurIPS 2023, generaba un video del objetivo descrito en una instrucción de texto y luego extraía de ese video las acciones del robot.[4]

- **DreamZero** (investigadores de NVIDIA, 2026-02-17) se basa en un modelo de video de 14 000 millones de parámetros y controla un robot 7 veces por segundo. En las pruebas con robots realizadas por los propios autores, generalizó a nuevas tareas y entornos más del doble de bien que los modelos VLA existentes.[3]
- **Fast-WAM** (2026-03-17) aprende a partir de video futuro durante el entrenamiento, pero no lo genera cuando el robot opera. Sus autores informan de 190 ms por predicción, una velocidad más de 4 veces superior a la de los WAM que imaginan primero el futuro.[7]
- **GR00T 2** (NVIDIA, noviembre de 2026) predice de forma conjunta el video futuro y las acciones del robot. NVIDIA había presentado un adelanto el 2026-03-16 con el nombre de GR00T N2.[5][6] Fue entrenado con 402 730 horas de video grabado por personas desde su propio punto de vista, 10 184 horas de demostraciones con una pinza manual y 23 500 horas de trabajo con robots controlados a distancia.[5] En 50 tareas que el robot nunca había practicado, NVIDIA informa de un 40 % de éxito sin demostración previa y de un 95 % tras cinco demostraciones por tarea.[5] A fecha de 2026-12-27, la página del proyecto indica que el código está disponible en diciembre.[5]

## Pruebas comparativas entre modelos de mundo y acción y modelos VLA

Dos prepublicaciones comparan ambos enfoques directamente. Las cifras que siguen proceden de los propios autores, y ninguna de las páginas de arXiv menciona su aceptación por parte de una revista o conferencia.[8][9] LIBERO, RoboTwin y RoboCasa son colecciones de tareas simuladas para evaluar cómo manipulan objetos los robots. LIBERO-Plus y RoboTwin 2.0-Plus añaden variaciones como cambios en la iluminación, los fondos o la redacción de las instrucciones.[8][9]

| Prueba | WAM | VLA |
| --- | --- | --- |
| 114 tareas simuladas, modelos equivalentes (diciembre de 2026)[8] | W-WAM ganó en 62 tareas, con 20 empates | Q-VLA ganó en el resto |
| Brazo robótico real, 4 tareas, 100 ensayos por modelo[8] | W-WAM: 78 completados | Q-VLA: 72; **π0.5: 93** |
| Mismo robot con objetos distractores, 120 ensayos por modelo[8] | W-WAM: 40,0 % | Q-VLA: 26,7 %; **π0.5: 68,3 %** |
| RoboTwin 2.0-Plus (versión de julio de 2026)[9] | **LingBot-VA: 74,2 %**; Fast-WAM: 72,7 % | π0.5: 58,6 % |
| LIBERO-Plus (versión de julio de 2026)[9] | Cosmos-Policy: 82,2 % | **π0.5: 85,7 %** |

En el estudio de diciembre, W-WAM y Q-VLA se entrenaron con los mismos datos robóticos y con el mismo tipo de módulo de acción, de modo que pueden compararse de forma directa. El otro modelo VLA, π0.5, contaba con su propio entrenamiento robótico previo, y los autores lo emplean como referencia externa.[8] Cuando eliminaron la parte de video del entrenamiento de W-WAM, este quedó por detrás de Q-VLA en las seis configuraciones evaluadas.[8]

Otros trabajos buscan simplificar los WAM. JAM conserva la predicción del futuro únicamente durante el entrenamiento y obtuvo un 64,5 % en LIBERO-Plus, frente al 55,3 % de Fast-WAM.[11] FAR predice acciones directamente a partir de características de imagen fijas y registró un 98,50 % en LIBERO.[10]

## Velocidad y otras limitaciones de los modelos de mundo y acción

Generar el futuro lleva tiempo. En el estudio de diciembre de 2026, permitir que W-WAM generara video futuro elevó su tasa de éxito en LIBERO-Plus del 87,17 % al 90,31 %, pero cada predicción tardó 399,91 ms en lugar de 83,25 ms, es decir, 4,8 veces más.[8] El estudio de julio de 2026 halló que los WAM que predicen estados futuros durante su ejecución eran al menos 4,8 veces más lentos que π0.5, el cual requería 63 ms. Fast-WAM, que omite ese paso, fue 3,0 veces más lento según las mediciones de sus propios autores.[9]

Los WAM respondieron bien ante cambios en la iluminación, el ruido de imagen o la disposición de los objetos, pero siguieron mostrándose débiles cuando cambiaban el ángulo de la cámara o la posición inicial del robot.[9] NVIDIA señala otros dos problemas: los modelos entrenados con video plano pueden calcular mal la profundidad, y trasladar un modelo a un robot con una morfología diferente sigue requiriendo entrenamiento adicional.[1]

## Preguntas frecuentes

### ¿Qué es un modelo de mundo y acción?

Un modelo de mundo y acción (WAM) es un modelo de IA para robots que predice cómo cambiará la escena y qué acciones debe realizar el robot. La mayoría se construye sobre modelos entrenados para generar video. [1][2][9]

### ¿Cuál es la diferencia entre un modelo del mundo y un modelo de mundo y acción?

Un modelo del mundo predice cómo cambiará una escena. Un modelo de mundo y acción proporciona además las acciones que debe ejecutar un robot, por lo que puede utilizarse para controlarlo. [12]

### ¿Cuál es la diferencia entre un WAM y un modelo VLA?

Un modelo VLA parte de un modelo entrenado con imágenes y texto y pasa directamente de la vista actual a una acción. Un WAM suele partir de un modelo de video y aprende cómo cambiará la escena junto con la acción. [1][9]

### ¿Son los modelos de mundo y acción mejores que los modelos VLA?

Depende de la prueba. En una prepublicación de diciembre de 2026, un WAM superó a un modelo VLA entrenado de forma equivalente en 62 de 114 tareas simuladas. El modelo VLA π0.5 superó a ambos en un robot real, al completar 93 de 100 ensayos frente a los 78 del WAM. [8]

### ¿Por qué son lentos los modelos de mundo y acción?

Muchos de ellos generan imágenes del futuro antes de que el robot se mueva, lo cual requiere mucha capacidad de cómputo. En una prueba, cada predicción tomó 399,91 ms con video futuro y 83,25 ms sin él. Fast-WAM y diseños similares omiten ese paso cuando el robot está en funcionamiento. [7][8]

### ¿Es GR00T 2 de NVIDIA un modelo de mundo y acción?

Sí. NVIDIA describe GR00T 2, presentado en noviembre de 2026, como un modelo de mundo y acción que predice video futuro y acciones del robot de forma conjunta. NVIDIA había mostrado un adelanto en marzo de 2026 bajo el nombre de GR00T N2. [5][6]

## Frases citables

- Un modelo de mundo y acción es un modelo de IA para robots que predice estados futuros del mundo junto con las acciones del robot. [1][2]
- Un artículo de revisión de mayo de 2026 divide los modelos de mundo y acción en modelos en cascada, que predicen primero el futuro, y modelos conjuntos, que predicen el futuro y las acciones a la vez. [2]
- UniPi, publicado en enero de 2023, generaba un video del objetivo y extraía de ese video las acciones del robot. [4]
- NVIDIA presentó GR00T 2, un modelo de mundo y acción entrenado con 402 730 horas de video humano en primera persona, en noviembre de 2026. [5]
- En una prepublicación de diciembre de 2026, el modelo de mundo y acción W-WAM superó al modelo VLA equivalente Q-VLA en 62 de 114 tareas simuladas, con 20 empates. [8]
- En un brazo robótico real dentro de la misma prepublicación, el modelo VLA π0.5 completó 93 de 100 ensayos, W-WAM 78 y Q-VLA 72. [8]
- Generar video futuro aumentó el tiempo por predicción de W-WAM de 83,25 ms a 399,91 ms en una prepublicación de diciembre de 2026. [8]

## Cronología

- 2023-01-31: Se publica en arXiv UniPi, que controla un robot mediante video generado. [4]
- 2026-02-17: Investigadores de NVIDIA publican DreamZero, un modelo de mundo y acción de 14 000 millones de parámetros. [3]
- 2026-03-16: NVIDIA presenta un adelanto de GR00T N2, posteriormente denominado GR00T 2. [6]
- 2026-03-17: Se publica Fast-WAM en arXiv. [7]
- 2026-05-12: Un artículo de revisión define los modelos de mundo y acción y los divide en tipos en cascada y conjuntos. [2]
- 2026-11: NVIDIA presenta GR00T 2. [5]
- 2026-12-24: Una prepublicación compara un WAM y un modelo VLA diseñados y entrenados de forma equivalente. [8]

## Fuentes

1. What Is a World Action Model (WAM)? | NVIDIA Glossary. NVIDIA. https://www.nvidia.com/en-us/glossary/world-action-model/ (consultado 2026-12-27; tier 3: official site)
2. [2605.12090] World Action Models: The Next Frontier in Embodied AI. arXiv (preprint). publicado 2026-05-12. https://arxiv.org/abs/2605.12090 (consultado 2026-12-27; tier 2: academic or news)
3. [2602.15922] World Action Models are Zero-shot Policies. arXiv (preprint). publicado 2026-02-17. https://arxiv.org/abs/2602.15922 (consultado 2026-12-27; tier 2: academic or news)
4. [2302.00111] Learning Universal Policies via Text-Guided Video Generation. arXiv (NeurIPS 2023). publicado 2023-01-31. https://arxiv.org/abs/2302.00111 (consultado 2026-12-27; tier 2: academic or news)
5. GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation. NVIDIA Research. publicado 2026-11. https://research.nvidia.com/labs/gear/gr00t-2/ (consultado 2026-12-27; tier 3: official site)
6. NVIDIA and Global Robotics Leaders Take Physical AI to the Real World | NVIDIA Newsroom. NVIDIA Newsroom. publicado 2026-03-16. https://nvidianews.nvidia.com/news/nvidia-and-global-robotics-leaders-take-physical-ai-to-the-real-world (consultado 2026-12-27; tier 3: official site)
7. [2603.16666] Fast-WAM: Do World Action Models Need Test-time Future Imagination?. arXiv (preprint). publicado 2026-03-17. https://arxiv.org/abs/2603.16666 (consultado 2026-12-27; tier 2: academic or news)
8. [2612.41454] WAM Beats VLA on Most Tasks in a Controlled Comparison. arXiv (preprint). publicado 2026-12-24. https://arxiv.org/abs/2612.41454 (consultado 2026-12-27; tier 2: academic or news)
9. [2603.22078] Do World Action Models Generalize Better than VLAs? A Robustness Study. arXiv (preprint). publicado 2026-07-30. https://arxiv.org/abs/2603.22078 (consultado 2026-12-27; tier 2: academic or news)
10. [2612.07966] A Simple World Action Model. arXiv (preprint). publicado 2026-12-04. https://arxiv.org/abs/2612.07966 (consultado 2026-12-27; tier 2: academic or news)
11. [2610.37219] Vision-Language-Action or World-Action? Just Action Models. arXiv (preprint). publicado 2026-10-27. https://arxiv.org/abs/2610.37219 (consultado 2026-12-27; tier 2: academic or news)
12. [2607.00836] From World Models to World Action Models: A Concise Tutorial for Robotics. arXiv (preprint). publicado 2026-07-01. https://arxiv.org/abs/2607.00836 (consultado 2026-12-27; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Modelo de mundo y acción (WAM)." Versión d195ac8e, 2026-12-27. https://mimirwiki.com/es/wiki/world-action-model
---

Canonical page: [https://mimirwiki.com/es/wiki/world-action-model](https://mimirwiki.com/es/wiki/world-action-model)
