---
title: "Memoria de GPU respaldada por SSD"
subtitle: "Cómo los servidores de IA permiten a las GPU leer datos directamente desde unidades SSD cuando se agota la memoria rápida"
canonical_url: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
language: es
page_class: concept
revision_sha256: ab61646b9edef4238ec2b813af28f6b9967f9aff2c6ef2b45d0e8d1248c09906
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

> Canonical page: [https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory)

# Memoria de GPU respaldada por SSD

> La memoria de GPU respaldada por SSD permite que las GPU de los servidores de IA lean datos directamente desde unidades SSD cuando su memoria rápida (HBM) resulta insuficiente, sin reemplazarla. Un software de NVIDIA llamado SCADA permite a la GPU obtener solo los datos necesarios, en bloques de 512 bytes, sin pasar cada solicitud por la CPU. En noviembre de 2026, Kioxia y NVIDIA demostraron el concepto con 144 unidades SSD que sumaban cerca de 1,1 petabytes. La unidad GP1 de Kioxia, diseñada para este uso, está en fase de prueba con socios seleccionados, y se prevén muestras de evaluación de la versión más rápida GP2 para finales de 2027. No se ha anunciado una fecha de lanzamiento comercial.

La memoria de GPU respaldada por SSD (SSD-backed GPU memory) es un método que permite a los procesadores gráficos (GPU) de los servidores de inteligencia artificial (IA) leer datos directamente desde unidades de estado sólido (SSD) cuando su propia memoria rápida resulta insuficiente. Esa memoria rápida, denominada memoria de gran ancho de banda (HBM), se sitúa justo al lado de la GPU. El método no elimina la HBM, sino que amplía el volumen de datos al que puede acceder una GPU. Kioxia y NVIDIA lo demostraron en noviembre de 2026 con un bastidor de servidores equipado con 144 unidades SSD, equivalente a cerca de 1,1 petabytes.

**También conocido como:** Expansión de memoria de GPU respaldada por SSD, SSD로 넓히는 GPU 메모리, SSD 기반 GPU 메모리 확장

## Datos clave

- **Función en servidores de IA:** Amplía la memoria utilizable de la GPU mediante unidades SSD; no reemplaza la HBM (al 2026-12-28) [4]
- **Software de NVIDIA:** SCADA (Scaled Accelerated Data Access), lecturas granulares de 512 bytes (al 2026-12-28) [2]
- **Demostración en bastidor de nov. de 2026:** 144 unidades SSD Kioxia XD8 de 7,68 TB (1.105,92 TB calculados, aprox. 1,1 PB) en un sistema GB200 NVL72 (al 2026-11-25) [2]
- **Participantes de Storage-Next:** Más de 40 empresas de almacenamiento, memoria flash y controladores (al 2026-08-19) [7]
- **Hoja de ruta de SSD dedicados:** Kioxia GP1 en pruebas con socios seleccionados; muestras de evaluación de GP2 para finales de 2027 (al 2026-11-27) [4]

## Datos básicos

- **Concepto:** Memoria de GPU respaldada por SSD [2]
- **Memoria principal complementada:** Memoria de gran ancho de banda (HBM) [2]
- **Marco de software central:** NVIDIA SCADA (Scaled Accelerated Data Access) [2]
- **Iniciativa del sector:** NVIDIA Storage-Next (más de 40 participantes hasta agosto de 2026) (al 2026-08-19) [7]
- **Tamaño del bloque de lectura:** 512 bytes (frente a las lecturas NVMe habituales de 4 KB) [6]
- **Capacidad de la demostración de nov. de 2026:** 144 unidades SSD de 7,68 TB (aprox. 1,1 PB brutos; 1.105,92 TB calculados) (al 2026-11-25) [2]
- **Ejemplos de SSD dedicados:** Kioxia GP1 (hasta 10 millones de IOPS), GP2 (>18 millones de IOPS) (al 2026-11-27) [4]
- **Estado comercial:** Prueba de concepto y ensayos con socios; sin fecha de lanzamiento anunciada (al 2026-12-28) [4]

## Qué es la memoria de GPU respaldada por SSD y por qué la necesitan los servidores de IA

Con la memoria de GPU respaldada por SSD, un servidor de IA almacena grandes conjuntos de datos en unidades de estado sólido (SSD) y sus GPU leen directamente de esas unidades los pequeños fragmentos que necesitan.[1][2] Los aceleradores de IA modernos dependen de la **memoria de gran ancho de banda (HBM)**, chips de memoria muy rápidos apilados justo al lado de la GPU, como la próxima generación [HBM4E](https://mimirwiki.com/es/wiki/hbm4e), mientras que los servidores de mayor tamaño conservan terabytes de datos en un almacenamiento más lento construido con [memoria flash 3D NAND](https://mimirwiki.com/es/wiki/3d-nand-flash).[2][4]

A medida que los modelos de IA procesan entradas más extensas y consultan bases de conocimiento masivas, los conjuntos de datos suelen superar lo que cabe únicamente en la HBM o en la DRAM del sistema.[2][7] Operar solo dentro de la HBM obliga al software a dividir las tareas en fragmentos más pequeños y a mover datos repetidamente de un lado a otro entre la memoria rápida y el almacenamiento más lento.[2] Según TrendForce, que cita a Nikkei, la memoria de GPU respaldada por SSD permite que las unidades SSD asuman parte de la carga de capacidad sin eliminar la HBM, dado que esta sigue siendo mucho más veloz que el almacenamiento flash.[4]

## Cómo funciona NVIDIA SCADA en comparación con GPUDirect Storage

Los servidores tradicionales enrutan las solicitudes de almacenamiento de la GPU a través del procesador central (CPU), el sistema de archivos del sistema operativo y la memoria de la CPU antes de llegar a una unidad SSD.[7][8] [NVIDIA](https://mimirwiki.com/es/wiki/nvidia) emplea dos enfoques de software relacionados para acortar ese recorrido: **GPUDirect Storage (GDS)** y **SCADA (Scaled Accelerated Data Access)**, presentados formalmente en la conferencia Future of Memory and Storage (FMS 2026) en agosto de 2026 junto con la publicación como código abierto de `cuFile`.[7][8]

| Característica | GPUDirect Storage (GDS) | NVIDIA SCADA | Fuente |
| --- | --- | --- | --- |
| Ruta de datos | Ruta de acceso directo a memoria entre el almacenamiento y la memoria de la GPU, evitando un búfer intermedio en la CPU | Permite a la GPU iniciar y gestionar directamente las lecturas de almacenamiento sin pasar cada solicitud por la CPU ni por el sistema de archivos | [7][8] |
| Granularidad de lectura | Transferencias de E/S estándar por archivos y bloques | Lecturas granulares de 512 bytes para que las GPU obtengan solo los fragmentos necesarios | [2][6][8] |
| Objetivo principal | Aliviar los cuellos de botella de ancho de banda y reducir la carga de la CPU durante las transferencias de almacenamiento | Permitir que las GPU accedan a datos alojados en SSD con altas tasas de lectura aleatoria como memoria extendida | [2][7][8] |

La lectura en unidades de **512 bytes** es importante porque las unidades SSD NVMe estándar para centros de datos suelen leer en bloques de 4 kilobytes, lo que desperdicia ancho de banda del bus cuando una tarea de IA solo requiere una consulta diminuta.[6] En FMS 2026, Micron demostró SCADA conectando 44 unidades SSD Micron 9650 PCIe 6.0 (PCIe es el canal de datos de alta velocidad dentro de un servidor) a tres GPU NVIDIA H100 a través de tres conmutadores Broadcom, alcanzando aproximadamente 230 millones de **IOPS** (operaciones de entrada/salida por segundo, una medida de cuántas lecturas pequeñas procesa una unidad por segundo) de lectura aleatoria de 512 bytes en un solo servidor.[7]

## Demostración a escala de bastidor de Kioxia y NVIDIA en noviembre de 2026

El 25 y 26 de noviembre de 2026, Kioxia y NVIDIA anunciaron una demostración de prueba de concepto a escala de bastidor que combinaba el software NVIDIA SCADA con unidades SSD NVMe de la serie Kioxia XD8 en un bastidor **NVIDIA GB200 NVL72** (que conecta 36 CPU Grace y 72 GPU Blackwell distribuidas en 18 nodos de servidor).[1][2][3]

| Elemento | Especificación de la demostración | Fuente |
| --- | --- | --- |
| Plataforma de servidor | Bastidor NVIDIA GB200 NVL72 (18 nodos de servidor, 72 GPU Blackwell) | [2][3] |
| Hardware SSD | 144 unidades SSD NVMe E1.S Kioxia XD8 Series de 7,68 TB (8 por nodo) | [2] |
| Capacidad bruta de SSD (bastidor) | Aprox. 1,1 PB anunciados (1.105,92 TB calculados a partir de 144 x 7,68 TB) | [2] |
| Capacidad bruta de SSD (por nodo) | Anunciada como casi 60 TB (61,44 TB calculados a partir de 8 x 7,68 TB) | [2] |
| Software y unidad de acceso | Software NVIDIA SCADA, lecturas de 512 bytes | [2] |
| Escala objetivo mostrada | Potencial para admitir 2 billones de vectores de 512 bytes en toda la arquitectura | [1][2] |

Ambas compañías describieron el trabajo como una demostración de prueba de concepto que evidencia el potencial técnico, y declararon que siguen evaluando la viabilidad técnica y el rendimiento de SCADA y de la arquitectura Storage-Next.[1][2] La cifra de 2 billones de vectores (2 trillion en la escala corta anglosajona) representa un nivel de capacidad que la arquitectura podría admitir, más que una prueba comparativa completada de velocidad de consulta, y TrendForce señaló que Kioxia no había publicado la capacidad utilizable por GPU, la latencia de búsqueda, las métricas de caudal de datos ni un calendario de lanzamiento comercial.[2][4]

## Cargas de trabajo de IA adecuadas para la memoria de GPU respaldada por SSD

La memoria de GPU respaldada por SSD está orientada a cargas de trabajo de inferencia de IA con uso intensivo de datos que generan enormes cantidades de consultas pequeñas y aleatorias en conjuntos de datos demasiado grandes para caber solo en la HBM.[2][6][7]

- **Bases de datos vectoriales**: Los sistemas de búsqueda por IA almacenan el significado de textos o imágenes en forma de **vectores** (listas de números) y recuperan elementos coincidentes durante la generación aumentada por recuperación (retrieval-augmented generation); Kioxia y NVIDIA citaron las bases de datos de múltiples billones de vectores como un objetivo principal.[1][2][7]
- **Redes neuronales de grafos (GNN)**: Los modelos de IA que analizan relaciones representadas como puntos y líneas conectados requieren recorrer grandes conjuntos de datos enlazados que pueden superar la memoria de la GPU.[1][2]
- **Caché KV para IA de contexto largo y agéntica**: Durante una conversación, un modelo de IA conserva valores de cálculo intermedios denominados **caché de clave-valor (KV)** para no volver a calcular palabras anteriores; a medida que las ventanas de contexto crecen hasta millones de tokens y numerosos agentes de IA se ejecutan de forma simultánea, la caché KV desborda la HBM y la DRAM hacia niveles de memoria flash de alta resistencia, como Context Memory Storage (CMX) de NVIDIA y las unidades SSD CM9 de Kioxia.[5][6][7]

## Iniciativa Storage-Next y unidades SSD dedicadas al acceso por GPU

Para fabricar unidades optimizadas para lecturas pequeñas iniciadas por la GPU en lugar del almacenamiento convencional para servidores, NVIDIA lidera la colaboración **Storage-Next**, que en agosto de 2026 incluía a más de 40 proveedores de almacenamiento, memoria flash y controladores, tales como DDN, Kioxia y Micron.[5][7] El desarrollo relacionado de unidades SSD empresariales de Kioxia también se detalla en [Kioxia Leo SSD](https://mimirwiki.com/es/wiki/kioxia-leo-ssd).

- **Anuncio de la serie Kioxia GP (16 de marzo de 2026)**: Kioxia anunció su serie Super High IOPS GP basada en memoria de clase de almacenamiento XL-FLASH para lecturas de 512 bytes iniciadas por GPU, indicando en su presentación que las muestras de evaluación llegarían a clientes seleccionados hacia finales de 2026.[5]
- **GP1 (agosto de 2026)**: Presentada en FMS 2026 con XL-FLASH de segunda generación y PCIe 6.0, la unidad GP1 ofrece hasta 10 millones de IOPS de lectura aleatoria por SSD.[7] TrendForce informó en noviembre de 2026 que Kioxia había comenzado a suministrar prototipos de GP1 a socios seleccionados para ensayos de prueba de concepto.[4]
- **GP2 (26 de noviembre de 2026)**: Con XL-FLASH de tercera generación, la unidad GP2 ofrece más de 18 millones de IOPS de lectura aleatoria, casi el doble que GP1, con muestras de evaluación previstas para clientes seleccionados hacia finales de 2027.[4]
- **Objetivo para 2028**: TrendForce informó que Kioxia aspira a alcanzar hasta 100 millones de IOPS de lectura aleatoria en 2028 con una unidad SSD de nueva generación de la serie GP que combinará PCIe 7.0, XL-FLASH de tercera generación y un controlador mejorado.[4]
- **CM9 para caché KV**: Junto con la serie GP, Kioxia presentó la unidad SSD PCIe 5.0 CM9 (25,6 TB, clasificada para 3 escrituras completas de unidad por día) destinada al almacenamiento de caché KV, cuyo envío de muestras estaba programado para comenzar en el tercer trimestre de 2026.[5][6]

## Preguntas frecuentes

### ¿Qué es la memoria de GPU respaldada por SSD?

Es un método que permite a las GPU de los servidores de IA leer datos directamente desde unidades de estado sólido, en fragmentos tan pequeños como 512 bytes, cuando su propia memoria rápida (HBM) está llena. Se está desarrollando para realizar búsquedas en bases de datos vectoriales muy grandes, para redes neuronales de grafos y para almacenar la caché KV que los modelos de IA utilizan durante conversaciones extensas. [1][2][6]

### ¿La memoria de GPU respaldada por SSD reemplaza a la HBM?

No. La HBM permanece junto a la GPU y sigue encargándose de las operaciones más rápidas, mientras que las unidades SSD alojan los grandes conjuntos de datos que no caben en la HBM. [2][4]

### ¿Qué es NVIDIA SCADA?

NVIDIA SCADA (Scaled Accelerated Data Access) es un marco de software presentado en agosto de 2026 que permite a las GPU iniciar y gestionar directamente lecturas granulares de 512 bytes desde unidades SSD NVMe sin enrutar cada solicitud a través de una CPU y un sistema de archivos. A pesar de compartir la sigla, no guarda relación con los sistemas industriales de control SCADA. [2][7]

### ¿En qué se diferencia NVIDIA SCADA de GPUDirect Storage?

GPUDirect Storage crea una ruta de datos directa entre el almacenamiento y la memoria de la GPU para que las transferencias eviten el paso temporal por la memoria de la CPU. SCADA va más allá al permitir que la propia GPU inicie y gestione directamente lecturas diminutas de almacenamiento de 512 bytes, omitiendo la intervención de la CPU y del sistema de archivos en cada solicitud. [7][8]

### ¿Qué demostraron Kioxia y NVIDIA con la memoria de GPU respaldada por SSD?

En noviembre de 2026, Kioxia y NVIDIA realizaron una prueba de concepto que combinaba un bastidor NVIDIA GB200 NVL72 (18 nodos de servidor) con 144 unidades SSD Kioxia XD8 de 7,68 TB (cerca de 1,1 petabytes brutos, o 1.105,92 TB calculados) y el software SCADA. La demostración evidenció el potencial de admitir 2 billones de vectores de 512 bytes, mientras ambas empresas continúan evaluando su viabilidad y rendimiento. [1][2][4]

### ¿Cuándo estarán disponibles las unidades SSD fabricadas para la memoria de GPU respaldada por SSD?

Para noviembre de 2026, Kioxia ya había comenzado a suministrar prototipos de GP1 (hasta 10 millones de IOPS) a socios seleccionados para pruebas, y prevé entregar muestras de evaluación de GP2 (más de 18 millones de IOPS) a clientes seleccionados hacia finales de 2027. Para 2028 se proyecta una unidad de nueva generación de la serie GP con un objetivo de 100 millones de IOPS, y no se ha publicado ninguna fecha de lanzamiento comercial o minorista general. [4][5][7]

## Frases citables

- La memoria de GPU respaldada por SSD permite a las GPU de servidores de IA leer datos directamente desde unidades SSD NVMe en incrementos de 512 bytes para ampliar la capacidad efectiva de memoria sin eliminar la HBM. [2][4]
- NVIDIA presentó formalmente SCADA (Scaled Accelerated Data Access) en FMS 2026 en agosto de 2026 para que las GPU puedan iniciar y gestionar directamente lecturas de almacenamiento sin enrutar cada solicitud a través de una CPU y un sistema de archivos. [7]
- En una prueba de concepto de noviembre de 2026, Kioxia y NVIDIA equiparon un bastidor NVIDIA GB200 NVL72 (18 nodos de servidor) con 144 unidades SSD Kioxia XD8 de 7,68 TB, proporcionando cerca de 1,1 PB de capacidad bruta (1.105,92 TB calculados) y mostrando el potencial de admitir 2 billones de vectores de 512 bytes. [1][2]
- En FMS 2026, Micron ejecutó NVIDIA SCADA en 44 unidades SSD Micron 9650 PCIe 6.0 y tres GPU NVIDIA H100 para alcanzar aproximadamente 230 millones de IOPS de lectura aleatoria de 512 bytes desde un solo servidor. [7]
- La iniciativa Storage-Next de NVIDIA para unidades SSD de acceso directo desde GPU contaba con más de 40 empresas de almacenamiento, memoria flash y controladores hasta agosto de 2026. [7]
- Kioxia presentó la unidad SSD PCIe 6.0 GP1 (hasta 10 millones de IOPS de lectura aleatoria) en agosto de 2026 y la unidad SSD GP2 (más de 18 millones de IOPS, con muestras de evaluación previstas para finales de 2027) el 26 de noviembre de 2026. [4][7]
- TrendForce informó que Kioxia aspira a alcanzar hasta 100 millones de IOPS de lectura aleatoria en 2028 con una unidad SSD PCIe 7.0 de la serie GP, y que el ensayo en bastidor de Kioxia y NVIDIA permanece en fase de validación técnica sin métricas de latencia publicadas ni fecha de comercialización. [4]

## Cronología

- 2026-03-16: Kioxia anuncia la serie de unidades SSD Super High IOPS GP para cargas de trabajo de IA de 512 bytes iniciadas por GPU dentro de la iniciativa NVIDIA Storage-Next, con el objetivo de entregar las primeras muestras de evaluación a finales de 2026. [5]
- 2026-08: En FMS 2026, NVIDIA presenta SCADA y amplía Storage-Next a más de 40 participantes, Kioxia revela la unidad SSD GP1 de 10 millones de IOPS y Micron demuestra cerca de 230 millones de IOPS de 512 bytes en un solo servidor. [7]
- 2026-11-25: Kioxia y NVIDIA anuncian una prueba de concepto en bastidor GB200 NVL72 con 144 unidades SSD XD8 (aprox. 1,1 PB) que muestra el potencial de admitir 2 billones de vectores. [1][2]
- 2026-11-26: Kioxia presenta la unidad SSD GP2 con más de 18 millones de IOPS de lectura aleatoria y muestras de evaluación para clientes seleccionados previstas para finales de 2027. [4]

## Fuentes

1. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA Japan. Kioxia Corporation. publicado 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (consultado 2026-12-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA America. Kioxia America. publicado 2026-11-25. https://americas.kioxia.com/en-us/business/news/2026/ssd-20261125-1.html (consultado 2026-12-28; tier 3: official site)
3. GB200 NVL72 - NVIDIA. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (consultado 2026-12-28; tier 3: official site)
4. [News] Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. publicado 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (consultado 2026-12-28; tier 2: academic or news)
5. KIOXIA Announces New SSD Model Optimized for AI GPU-Initiated Workloads. Kioxia America. publicado 2026-03-16. https://americas.kioxia.com/en-us/business/news/2026/ssd-20260316-1.html (consultado 2026-12-28; tier 3: official site)
6. KIOXIA GP Series and CM9 Launched for the Era of Agentic AI Storage - ServeTheHome. ServeTheHome. publicado 2026-03-18. https://www.servethehome.com/kioxia-gp-series-and-cm9-launched-for-the-era-of-agentic-ai-storage/ (consultado 2026-12-28; tier 2: academic or news)
7. FMS 2026: AI Moving Boundaries Between Memory & Storage - NAND Research. NAND Research. publicado 2026-08-19. https://nand-research.com/fms-2026-ai-moving-boundaries-between-memory-storage/ (consultado 2026-12-28; tier 2: academic or news)
8. Overview Guide - GPUDirect Storage Overview Guide. NVIDIA. publicado 2026-11-17. https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html (consultado 2026-12-28; tier 3: official site)

## Citar esta página

Mimirwiki. "Memoria de GPU respaldada por SSD." Versión ab61646b, 2026-12-28. https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
---

Canonical page: [https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory)
