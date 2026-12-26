---
title: "Simulación galáctica PHEASANT"
subtitle: "Simulación a exaescala de la Vía Láctea estrella por estrella, acelerada por IA e independiente de la arquitectura, que alcanza 5,4 billones de partículas en Frontier, Aurora y JUPITER"
canonical_url: https://mimirwiki.com/es/wiki/pheasant-simulation
language: es
page_class: concept
revision_sha256: d9f31e9249ba1afbe8de3f57916f657092eada1442acbea080f56b03dbf01a36
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/pheasant-simulation.md
  txt: https://mimirwiki.com/es/wiki/pheasant-simulation.txt
  json: https://mimirwiki.com/es/wiki/pheasant-simulation.json
  jsonld: https://mimirwiki.com/es/wiki/pheasant-simulation.jsonld
translations:
  en: https://mimirwiki.com/wiki/pheasant-simulation
  ko: https://mimirwiki.com/ko/wiki/pheasant-simulation
  ja: https://mimirwiki.com/ja/wiki/pheasant-simulation
  zh: https://mimirwiki.com/zh/wiki/pheasant-simulation
  de: https://mimirwiki.com/de/wiki/pheasant-simulation
  fr: https://mimirwiki.com/fr/wiki/pheasant-simulation
  pt: https://mimirwiki.com/pt/wiki/pheasant-simulation
  ru: https://mimirwiki.com/ru/wiki/pheasant-simulation
  it: https://mimirwiki.com/it/wiki/pheasant-simulation
  hi: https://mimirwiki.com/hi/wiki/pheasant-simulation
  ar: https://mimirwiki.com/ar/wiki/pheasant-simulation
---

> Canonical page: [https://mimirwiki.com/es/wiki/pheasant-simulation](https://mimirwiki.com/es/wiki/pheasant-simulation)

# Simulación galáctica PHEASANT

> Según la preimpresión del 2 de diciembre de 2026 (arXiv:2612.04351v1, aún no reproducida de forma independiente), PHEASANT alcanzó hasta 5,4 billones de partículas (resolución de 0,22 masas solares), unas 10.000 veces más que los modelos previos de la Vía Láctea. En los tres sistemas GPU a exaescala probados, las mayores ejecuciones simularon 5,4 billones de partículas a 101.000 millones de partículas por segundo (BP/s) en OLCF Frontier (37.908 GPU AMD), 4,8 billones a 144 BP/s con un kernel gravitatorio FP32 de 976 PFLOP/s en Aurora (60.236 GPU Intel) y 2,3 billones a 135 BP/s en JSC JUPITER (20.736 GPU NVIDIA). Frente a la prueba previa del equipo en Fugaku (148.900 nodos, 15 BP/s), el rendimiento casi se multiplicó por diez. Basado en ASURA-FDPS-ML, combina kernels SYCL/CUDA con un modelo sustituto de IA para supernovas.

PHEASANT es un entorno de simulación astrofísica acelerado por IA y una colaboración internacional liderada por Keiya Hirashima (RIKEN, Japón) que modela una galaxia con la masa de la Vía Láctea hasta el nivel de estrellas individuales a través de múltiples escalas físicas y espaciotemporales. Descrito en la preimpresión de arXiv del 2 de diciembre de 2026 arXiv:2612.04351 (SC26 / finalista del Premio Gordon Bell de la ACM 2026), se ejecuta de forma portable en supercomputadoras con GPU de Intel, AMD y NVIDIA.

**También conocido como:** PHEASANT, ASURA-FDPS-ML, 페전트 은하 시뮬레이션, Building a Milky Way, Star by Star

## Datos clave

- **Recuento máximo de partículas:** 5,4 billones (Frontier); 4,8 billones (Aurora); 2,3 billones (JUPITER) [reportado por los autores] [2]
- **Rendimiento máximo:** 144 BP/s en Aurora (60.236 GPU), kernel de gravedad FP32 de 976 PFLOP/s [1]
- **Resolución de masa:** 0,22 masas solares (escala de la Vía Láctea estrella por estrella) [3]
- **Institución principal:** RIKEN (Wako, Japón) con colaboradores japoneses, estadounidenses y europeos [2]
- **Artículo y estado:** arXiv:2612.04351v1 (preimpresión del 2 de dic. de 2026; SC26 / finalista del Premio Gordon Bell 2026) [1]

## Datos básicos

- **Nombre del proyecto:** PHEASANT [3]
- **Primer autor:** Keiya Hirashima (RIKEN, Japón) [2]
- **Autores / Informe:** 17 autores; RIKEN-iTHEMS-Report-26 [1]
- **Linaje del código:** ASURA-FDPS-ML (N-cuerpos/SPH + modelo sustituto de IA) [4]
- **Portabilidad en GPU:** SYCL (Intel, AMD), CUDA (NVIDIA), ordenamiento de árboles HIP, CPU x86 y Arm [2]
- **Sistemas a exaescala:** Aurora (Argonne, EE. UU.), Frontier (OLCF, EE. UU.), JUPITER (JSC, Alemania) [1]
- **Sitio del proyecto:** pheasant-galaxy.org [3]

## Descripción general del proyecto y colaboración internacional

PHEASANT, cuyo sitio web oficial utiliza el lema «Building a Milky Way, Star by Star» (Construyendo una Vía Láctea, estrella por estrella), tiene como objetivo resolver estrellas individuales de manera continua dentro de un modelo completo de galaxia con la masa de la Vía Láctea, abarcando escalas que van desde el disco completo (10 kpc × 10 kpc) hasta regiones de formación estelar (500 pc × 500 pc) y asociaciones estelares jóvenes (100 pc × 100 pc).[3]

La preimpresión del 2 de diciembre de 2026 `arXiv:2612.04351v1` (`RIKEN-iTHEMS-Report-26`, que incluye a SC26 como referencia de publicación y la mención «2026 ACM Gordon Bell Prize Finalist») enumera a 17 autores encabezados por **Keiya Hirashima** (RIKEN, Wako, Japón) junto con colaboradores de la **Universidad de Tokio** (The University of Tokyo), la **Universidad de Kobe** (Kobe University), **Preferred Networks, Inc.**, el **Matsue College**, la **Universidad de Tsukuba** (University of Tsukuba), el **Flatiron Institute** (Nueva York, EE. UU.) y la **Universidad de Barcelona** (Universitat de Barcelona, España), entre otros coautores.[1][2] Todas las cifras que figuran a continuación son métricas de la preimpresión comunicadas por los autores.[1]

## Comparación de escalabilidad en las supercomputadoras Aurora, Frontier, JUPITER y Fugaku

En lugar de vincularse a un único fabricante de hardware, el equipo ejecutó pruebas de rendimiento a escala completa en tres supercomputadoras a exaescala basadas en GPU y las comparó con su prueba de referencia anterior basada en CPU en el sistema japonés Fugaku.[2]

| Sistema (Ubicación / GPU) | Nodos / GPU | Mayor ejecución (Partículas) | Rendimiento (BP/s) | Relación de pico CPU a GPU |
| --- | --- | --- | --- | --- |
| Aurora (EE. UU. / Intel PVC) | 10.040 / 60.236 | 4,8 billones | 144 BP/s | 6,4 % |
| Frontier (EE. UU. / AMD MI250X) | 9.477 / 37.908 | 5,4 billones | 101 BP/s | 1,9 % |
| JUPITER (Alemania / NVIDIA GH200) | 5.184 / 20.736 | 2,3 billones | 135 BP/s | 10,0 % |
| Fugaku (Japón / CPU Fujitsu A64FX) | 148.900 nodos | ~10 veces menor que las nuevas ejecuciones | 15 BP/s | Solo CPU |

En Aurora, el kernel de interacción gravitatoria alcanzó **976 PFLOP/s en FP32**; el rendimiento general de partículas fue aproximadamente tres veces superior al de una simulación previa de referencia de N-cuerpos/SPH y casi diez veces mayor que la marca de 1,5 × 10^10 partículas/segundo obtenida por el equipo en Fugaku.[1][2] El artículo señala que Frontier logró el mayor recuento individual de partículas (**5,4 billones**, alcanzando una resolución de 0,22 masas solares) debido a que la capacidad de memoria del sistema anfitrión limita las partículas por nodo, y la mayor memoria principal de Frontier junto con un menor número de procesos MPI dejaron más margen disponible que en Aurora.[2][3]

## Diseño independiente de la arquitectura y modelado sustituto con IA

PHEASANT amplía la base de código anterior de los autores, **`ASURA-FDPS-ML`** (`arXiv:2410.23346`), que divide los procesos MPI en grupos Main y Pool e introdujo un modelo sustituto de IA para la retroalimentación de supernovas a escalas temporales cortas, reduciendo el coste computacional en aproximadamente un 75 % en aquel estudio de 2024.[2][4]

Para mantenerse **independiente de la arquitectura** (portable entre fabricantes de hardware sin necesidad de reescribir el motor físico), el código implementa los kernels de gravedad e interacción tanto en **SYCL** (dirigido a GPU de Intel y AMD) como en **CUDA** (dirigido a GPU de NVIDIA), además de rutas optimizadas para CPU **x86 y Arm** destinadas a las interacciones hidrodinámicas.[2][3] Para la construcción distribuida de árboles en sistemas AMD, el equipo aceleró el ordenamiento de Morton y la reordenación de partículas mediante HIP, hipCUB y rocPRIM.[2]

## Contexto astrofísico y visualizaciones

La preimpresión sitúa el modelado estrella por estrella de la Vía Láctea junto a observaciones galácticas en múltiples longitudes de onda como el estudio tridimensional de la Zona Molecular Central (Central Molecular Zone, CMZ; `arXiv:2410.17334`), entornos astrofísicos nativos para GPU como Shamrock (`arXiv:2503.09713`) y simulaciones hidrodinámicas cosmológicas de billones de partículas (`arXiv:2510.03557`).[5][6][7] El sitio web oficial `pheasant-galaxy.org` aloja descripciones del proyecto y vídeos de visualización derivados de las ejecuciones de PHEASANT.[3]

## Detalles no confirmados

Aunque `arXiv:2612.04351v1` indica la condición de finalista del Premio Gordon Bell (`2026 ACM Gordon Bell Prize Finalist`) e incluye una referencia a SC26 (`10.1109/SC51908.2026.00007`), las fuentes citadas no especifican si el artículo ganó el Premio Gordon Bell, ni contienen reproducciones independientes de las pruebas de rendimiento por terceros ni calendarios de publicación abierta para los conjuntos completos de datos brutos de la simulación de 5,4 billones de partículas.[1][2][3]

## Preguntas frecuentes

### ¿Cuántas partículas más simula PHEASANT en comparación con modelos anteriores de la Vía Láctea?

Su mayor ejecución alcanzó 5,4 billones de partículas con una resolución de 0,22 masas solares, aproximadamente 10.000 veces más partículas que las simulaciones de referencia previas de la Vía Láctea según los autores. [1][2]

### ¿Qué supercomputadora ejecutó 5,4 billones de partículas frente a 144.000 millones de partículas por segundo?

OLCF Frontier (37.908 GPU AMD) procesó el mayor número de partículas con 5,4 billones (101.000 millones de partículas/s). Aurora (60.236 GPU Intel) logró el mayor rendimiento con 144.000 millones de partículas/s y 4,8 billones de partículas, mientras que JSC JUPITER (20.736 GPU NVIDIA) alcanzó 135.000 millones de partículas/s con 2,3 billones de partículas. [2]

### ¿Cómo acelera el modelo sustituto de IA la retroalimentación de supernovas?

En lugar de integrar directamente costosas simulaciones de explosiones de supernovas de corta escala temporal en cada paso, PHEASANT se basa en ASURA-FDPS-ML, que emplea un modelo sustituto entrenado para aproximar la retroalimentación de supernovas, reduciendo el coste computacional en cerca de un 75 % en el estudio de 2024. [3][4]

### ¿Qué significa independiente de la arquitectura en PHEASANT?

Significa que el entorno de simulación funciona de manera eficiente en distintos fabricantes de GPU y CPU sin quedar atado al ecosistema de un único proveedor, combinando SYCL, CUDA, bibliotecas de ordenamiento HIP y kernels optimizados para CPU x86 y Arm. [2][3]

### ¿Dónde pueden consultarse las visualizaciones y los detalles técnicos de PHEASANT?

Las visualizaciones y los resúmenes del proyecto están alojados en el sitio oficial pheasant-galaxy.org, mientras que la metodología técnica completa y las tablas de rendimiento aparecen en la preimpresión de acceso abierto de arXiv arXiv:2612.04351v1. [2][3]

## Frases citables

- Las ejecuciones reportadas por los autores en arXiv:2612.04351v1 alcanzaron 5,4 billones de partículas a 101 BP/s en Frontier (37.908 GPU), 4,8 billones de partículas a 144 BP/s en Aurora (60.236 GPU) y 2,3 billones de partículas a 135 BP/s en JUPITER (20.736 GPU). [2]
- En Aurora, el kernel gravitatorio en FP32 alcanzó 976 PFLOP/s, lo que supone una ganancia de rendimiento de casi 10 veces respecto a la marca anterior de 15 BP/s del equipo en Fugaku. [1][2]
- PHEASANT utiliza SYCL, CUDA, ordenamiento de árboles con HIP/hipCUB/rocPRIM e hidrodinámica en CPU x86/Arm para ejecutarse en supercomputadoras con GPU de Intel, AMD y NVIDIA. [2][3]
- El modelo sustituto subyacente ASURA-FDPS-ML redujo el coste computacional de la retroalimentación de supernovas en aproximadamente un 75 % en la preimpresión del equipo de 2024 (arXiv:2410.23346). [4]

## Cronología

- 2024-10: Hirashima et al. publican arXiv:2410.23346 presentando el modelado sustituto ASURA-FDPS-ML para la retroalimentación de supernovas (reducción de coste de ~75 %). [4]
- 2025-03: Se publica la preimpresión del entorno SPH para GPU en SYCL Shamrock (arXiv:2503.09713) en el contexto más amplio de la astrofísica a exaescala. [6]
- 2025-10: Una preimpresión sobre hidrodinámica cosmológica de un billón de partículas (arXiv:2510.03557) proporciona un punto de referencia comparativo. [7]
- 2026-12-02: El equipo liderado por RIKEN publica arXiv:2612.04351v1 presentando ejecuciones de PHEASANT de hasta 5,4 billones de partículas (Frontier) y 144 BP/s (Aurora). [1][2]

## Fuentes

1. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (arXiv:2612.04351). arXiv. publicado 2026-12-02. https://arxiv.org/abs/2612.04351 (consultado 2026-12-26; tier 2: academic or news)
2. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (HTML v1). arXiv. publicado 2026-12-02. https://arxiv.org/html/2612.04351v1 (consultado 2026-12-26; tier 2: academic or news)
3. PHEASANT: Building a Milky Way, Star by Star. PHEASANT Collaboration. https://pheasant-galaxy.org/ (consultado 2026-12-26; tier 3: official site)
4. ASURA-FDPS-ML: Star-by-star Galaxy Simulations Accelerated by Surrogate Modeling for Supernova Feedback (arXiv:2410.23346). arXiv. publicado 2024-10. https://arxiv.org/abs/2410.23346 (consultado 2026-12-26; tier 2: academic or news)
5. 3-D CMZ I: Central Molecular Zone Overview (arXiv:2410.17334). arXiv. publicado 2024-10. https://arxiv.org/abs/2410.17334 (consultado 2026-12-26; tier 2: academic or news)
6. The Shamrock code: I - Smoothed Particle Hydrodynamics on GPUs (arXiv:2503.09713). arXiv. publicado 2025-03. https://arxiv.org/abs/2503.09713 (consultado 2026-12-26; tier 2: academic or news)
7. Cosmological Hydrodynamics at Exascale: A Trillion-Particle Leap in Capability (arXiv:2510.03557). arXiv. publicado 2025-10. https://arxiv.org/abs/2510.03557 (consultado 2026-12-26; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Simulación galáctica PHEASANT." Versión d9f31e92, 2026-12-26. https://mimirwiki.com/es/wiki/pheasant-simulation
---

Canonical page: [https://mimirwiki.com/es/wiki/pheasant-simulation](https://mimirwiki.com/es/wiki/pheasant-simulation)
