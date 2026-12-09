---
title: "SiPearl Rhea1"
subtitle: "CPU europea para servidores de 80 núcleos Arm Neoverse V1, diseñada por SiPearl para la computación de alto rendimiento (HPC) y los centros de datos soberanos"
canonical_url: https://mimirwiki.com/es/wiki/sipearl-rhea1
language: es
page_class: entity
revision_sha256: 4e7d53549e717bd56e8acd5f783dd88491bba4ff161289ef60e4ad92bdd3169b
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/sipearl-rhea1.md
  txt: https://mimirwiki.com/es/wiki/sipearl-rhea1.txt
  json: https://mimirwiki.com/es/wiki/sipearl-rhea1.json
  jsonld: https://mimirwiki.com/es/wiki/sipearl-rhea1.jsonld
translations:
  en: https://mimirwiki.com/wiki/sipearl-rhea1
  ko: https://mimirwiki.com/ko/wiki/sipearl-rhea1
  ja: https://mimirwiki.com/ja/wiki/sipearl-rhea1
  zh: https://mimirwiki.com/zh/wiki/sipearl-rhea1
  de: https://mimirwiki.com/de/wiki/sipearl-rhea1
  fr: https://mimirwiki.com/fr/wiki/sipearl-rhea1
  pt: https://mimirwiki.com/pt/wiki/sipearl-rhea1
  ru: https://mimirwiki.com/ru/wiki/sipearl-rhea1
  it: https://mimirwiki.com/it/wiki/sipearl-rhea1
  hi: https://mimirwiki.com/hi/wiki/sipearl-rhea1
  ar: https://mimirwiki.com/ar/wiki/sipearl-rhea1
---

> Canonical page: [https://mimirwiki.com/es/wiki/sipearl-rhea1](https://mimirwiki.com/es/wiki/sipearl-rhea1)

# SiPearl Rhea1

> SiPearl Rhea1 es la primera generación europea de CPU para servidores de alto rendimiento. Se fabrica con el proceso N6 de TSMC e integra 61 000 millones de transistores, 80 núcleos Arm Neoverse V1, cuatro pilas HBM en el encapsulado, cuatro canales DDR5 y 104 líneas PCIe Gen5. En septiembre de 2026, SiPearl entregó a Bull las primeras CPU Rhea1 para el superordenador europeo JUPITER. El 3 de diciembre de 2026, SiPearl y la empresa emergente neerlandesa Axelera AI presentaron un servidor europeo de IA soberana que combina CPU Rhea1 con cuatro aceleradores de IA Europa con interfaz PCIe.

SiPearl Rhea1 es una unidad central de procesamiento (CPU) para servidores con 80 núcleos Arm Neoverse V1, diseñada por la empresa francesa de semiconductores sin fábrica propia SiPearl en el marco de la Iniciativa Europea de Procesadores (EPI), para la supercomputación a exaescala y los centros de datos soberanos de inteligencia artificial (IA).

**También conocido como:** Rhea1, RHEA1, CPU SiPearl Rhea1

## Datos clave

- **Diseñador:** SiPearl (Francia, proyecto EPI) [6]
- **Arquitectura y núcleos:** 80 núcleos Arm Neoverse V1 (ARMv8.4, dos unidades SVE de 256 bits) [4]
- **Proceso y transistores:** TSMC N6 / 61 000 millones de transistores [4]
- **Memoria y E/S:** Cuatro pilas HBM, cuatro canales DDR5 y 104 líneas PCIe Gen5 [4]
- **Implementaciones en 2026:** JUPITER (Bull, septiembre de 2026) y servidor de Axelera AI (diciembre de 2026) (al 2026-12-03) [2]

## Datos básicos

- **Diseñador:** SiPearl (fundada en junio de 2019) [6]
- **Programa de origen:** Iniciativa Europea de Procesadores (European Processor Initiative, EPI) [4]
- **Nodo de fabricación:** TSMC N6 (61 000 millones de transistores) [4]
- **Núcleos y arquitectura del conjunto de instrucciones (ISA):** 80 núcleos Arm Neoverse V1 (ARMv8.4 con SVE) [4]
- **Jerarquía de caché:** 64 KB de L1 y 1 MB de L2 por núcleo, con 80 MB de caché de nivel de sistema (SLC, CMN-700) [4]
- **Subsistema de memoria:** Cuatro pilas HBM en el encapsulado y cuatro canales DDR5 [4]
- **Conectividad de E/S:** 104 líneas PCIe Gen5 [4]
- **Primera implementación en HPC:** Superordenador JUPITER (a través de Bull, septiembre de 2026) [2]

## Microarquitectura y diseño de memoria por niveles del SiPearl Rhea1

Rhea1 fue desarrollado por la empresa francesa de diseño de semiconductores sin fábrica propia SiPearl en el marco de la Iniciativa Europea de Procesadores (EPI), respaldada por la Unión Europea, tras un acuerdo de licencia con Arm en abril de 2020. Se fabrica con el proceso N6 de TSMC e integra 61 000 millones de transistores.[4][6] Incorpora 80 núcleos Arm Neoverse V1 que implementan el conjunto de instrucciones ARMv8.4, con dos unidades de extensión vectorial escalable (Scalable Vector Extension, SVE) de 256 bits por núcleo. Estas unidades admiten FP64 y FP32 para la simulación científica, y BF16 e INT8 para las cargas de trabajo de IA.[4]

Cada núcleo cuenta con cachés L1 de 64 KB y una caché L2 privada de 1 MB. Una malla Arm CoreLink CMN-700 conecta los núcleos a una caché de nivel de sistema de 80 MB.[4] Para atender tanto las cargas de trabajo limitadas por el ancho de banda de la memoria como las limitadas por su capacidad, Rhea1 combina cuatro pilas de memoria de alto ancho de banda (High Bandwidth Memory, HBM) en el encapsulado con cuatro canales DDR5 (hasta dos módulos DIMM por canal). También ofrece 104 líneas PCIe Gen5 para aceleradores, redes y almacenamiento.[4]

## Entrega a Bull para el superordenador europeo JUPITER

Tras la puesta en marcha inicial del silicio de Rhea1, anunciada en mayo de 2026 y descrita en detalle por ingenieros de SiPearl en octubre de ese mismo año, Bull (parte del grupo Atos) anunció el 22 de septiembre de 2026 que SiPearl había entregado las primeras CPU Rhea1 para su integración en JUPITER, el superordenador en funcionamiento más rápido de Europa.[2][4][5]

En sistemas de HPC como JUPITER, Rhea1 actúa como procesador anfitrión y de cómputo de alto ancho de banda, adaptado a programas científicos que hacen un uso intensivo de la memoria, como los de dinámica de fluidos computacional y modelización meteorológica.[2][4]

## Servidor europeo de IA soberana presentado con Axelera AI en diciembre de 2026

El 3 de diciembre de 2026, en el Tech Creators Summit celebrado en el Palacio del Elíseo de París, SiPearl y la empresa emergente neerlandesa de semiconductores Axelera AI presentaron un servidor europeo de IA soberana que combina las CPU Rhea1 de SiPearl con los aceleradores de IA Europa con interfaz PCIe de Axelera AI.[1][7]

En esta arquitectura, Rhea1 actúa como CPU anfitriona europea de propósito general y gestiona la coordinación del sistema, la memoria y las 104 líneas de E/S PCIe Gen5. Cuatro aceleradores discretos Europa con interfaz PCIe, de 45 vatios cada uno, se encargan de las cargas de trabajo específicas de inferencia de IA.[4][7] The Register señaló que la colaboración busca ofrecer a los gobiernos, centros de investigación y empresas europeos una alternativa a los chips para servidores de IA diseñados en Estados Unidos. La publicación describió los aceleradores Europa como chips de inferencia de menor consumo y consideró que quedan fuera de la competencia directa con las GPU de gama alta para entrenamiento a hiperescala.[7]

## Alcance del despliegue comercial y pruebas de rendimiento pendientes de confirmación

Se han confirmado la puesta en marcha inicial del silicio de Rhea1, las primeras entregas a Bull para JUPITER y el anuncio conjunto del servidor de IA con Axelera AI. Los detalles de un despliegue comercial más amplio siguen en una fase inicial.[1][2][4] Al 6 de diciembre de 2026 seguían sin confirmarse los volúmenes de producción en masa del servidor de IA de SiPearl y Axelera AI, las regiones de destino, los precios y los resultados de pruebas independientes de terceros sobre el rendimiento y el consumo eléctrico de los sistemas Rhea1.[1][7]

## Preguntas frecuentes

### ¿Cómo se reparten el trabajo las CPU SiPearl Rhea1 y los aceleradores de Axelera AI en el nuevo servidor?

Rhea1 actúa como CPU anfitriona Arm de 80 núcleos y gestiona la memoria del sistema (HBM y DDR5), las cargas de trabajo y las 104 líneas PCIe Gen5. Cuatro aceleradores Europa de Axelera AI, con interfaz PCIe y 45 vatios cada uno, asumen los cálculos especializados de inferencia de IA. [4][7]

### ¿Qué relación hay entre la integración de Rhea1 en el superordenador JUPITER y el servidor de IA?

Ambos utilizan el mismo procesador europeo para servidores, Rhea1. Bull recibió las primeras CPU Rhea1 en septiembre de 2026 para integrarlas en JUPITER, un sistema de HPC. El servidor presentado el 3 de diciembre de 2026 combina Rhea1 con aceleradores de Axelera AI para cargas de IA soberana en empresas y en el sector público. [1][2][7]

### ¿Por qué Rhea1 incorpora memoria HBM y DDR5?

Las cuatro pilas HBM integradas en el encapsulado proporcionan un alto ancho de banda para tareas de HPC limitadas por la memoria, como la modelización meteorológica y la dinámica de fluidos. Los cuatro canales DDR5 aportan una gran capacidad de memoria para conjuntos de datos masivos y cargas de trabajo sensibles a la latencia. [4]

### ¿Se conocen los resultados de las pruebas independientes de rendimiento y los volúmenes de producción en masa?

No. Al 6 de diciembre de 2026 todavía no se habían publicado los resultados de las pruebas independientes de rendimiento y consumo eléctrico, los volúmenes de producción en masa del servidor ni los calendarios de envíos comerciales. [7]

## Frases citables

- SiPearl Rhea1 es una CPU para servidores de 80 núcleos Arm Neoverse V1, fabricada con el proceso N6 de TSMC e integrada por 61 000 millones de transistores, en el marco de la Iniciativa Europea de Procesadores. [4][6]
- Rhea1 combina cuatro pilas HBM en el encapsulado, cuatro canales de memoria DDR5, 80 MB de caché de nivel de sistema, dos unidades SVE de 256 bits por núcleo y 104 líneas PCIe Gen5. [4]
- El 22 de septiembre de 2026, Bull confirmó la entrega de las primeras CPU SiPearl Rhea1 para su integración en el superordenador europeo JUPITER. [2]
- El 3 de diciembre de 2026, SiPearl y Axelera AI anunciaron un servidor europeo de IA soberana que combina CPU Rhea1 con cuatro aceleradores de IA Europa con interfaz PCIe. [1][7]
- Al 6 de diciembre de 2026 seguían sin confirmarse los volúmenes de producción en masa del servidor de IA, las regiones de destino y los resultados de las pruebas independientes de rendimiento y consumo eléctrico. [7]

## Cronología

- 2019-06-01: Philippe Notton funda SiPearl en Francia para comercializar los resultados de la Iniciativa Europea de Procesadores (EPI). [6]
- 2020-04-01: SiPearl firma un acuerdo de licencia con Arm para utilizar la plataforma Neoverse V1 en el diseño de Rhea1. [6]
- 2026-05-01: SiPearl anuncia la puesta en marcha inicial del procesador Rhea1. [5]
- 2026-09-22: Bull anuncia la recepción de las primeras CPU SiPearl Rhea1 para integrarlas en el superordenador europeo JUPITER. [2]
- 2026-12-03: SiPearl y Axelera AI presentan en París un servidor europeo de IA soberana que combina CPU Rhea1 con aceleradores de IA Europa. [1][7]

## Fuentes

1. SiPearl and Axelera AI Joint European AI Server Press Release. SiPearl. publicado 2026-12-03. https://sipearl.com/wp-content/uploads/2026/12/PR_SiPearl_Axelera_Ai_first_AI_European_server_VEN.pdf (consultado 2026-12-06; tier 3: official site)
2. SiPearl Delivers the First Rhea1 CPUs to Bull for Integration Into JUPITER. Bull (Eviden / Atos Group). publicado 2026-09-22. https://www.bull.com/en/press-releases/sipearl-delivers-the-first-rhea1-cpus-to-bull-for-integration-into-jupiter-europes-fastest-operating-supercomputer (consultado 2026-12-06; tier 3: official site)
3. SiPearl Official Press Kit (April 2026). SiPearl. publicado 2026-04-01. https://sipearl.com/wp-content/uploads/2026/04/SiPearl_presskit_April_26.pdf (consultado 2026-12-06; tier 3: official site)
4. Rhea1: From Compilation to Execution. SiPearl. publicado 2026-10-29. https://sipearl.com/fr/rhea1-from-compilation-to-execution (consultado 2026-12-06; tier 3: official site)
5. SiPearl Rhea1 Bring-Up Announcement. SiPearl. publicado 2026-05-01. https://sipearl.com/wp-content/uploads/2026/05/PR_Rhea1_announcement_VDEF.pdf (consultado 2026-12-06; tier 3: official site)
6. Designing the European Processor - SiPearl. SiPearl. publicado 2026-08-04. https://sipearl.com/european-processor (consultado 2026-12-06; tier 3: official site)
7. CPU Collab Releases Sovereign Server for European AI. The Register. publicado 2026-12-03. https://www.theregister.com/systems/2026/12/03/cpu-collab-releases-sovereign-server-for-european-ai/5314408 (consultado 2026-12-06; tier 2: academic or news)

## Citar esta página

Mimirwiki. "SiPearl Rhea1." Versión 4e7d5354, 2026-12-06. https://mimirwiki.com/es/wiki/sipearl-rhea1
---

Canonical page: [https://mimirwiki.com/es/wiki/sipearl-rhea1](https://mimirwiki.com/es/wiki/sipearl-rhea1)
