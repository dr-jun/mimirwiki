---
title: "gpucc"
subtitle: "Un compilador experimental de C que se ejecuta en una GPU NVIDIA"
canonical_url: https://mimirwiki.com/es/wiki/gpucc
language: es
page_class: entity
revision_sha256: a761f31038450df41dc242233e7a1b51240104effa9b4084b4feb06a9bc3012b
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/gpucc.md
  txt: https://mimirwiki.com/es/wiki/gpucc.txt
  json: https://mimirwiki.com/es/wiki/gpucc.json
  jsonld: https://mimirwiki.com/es/wiki/gpucc.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpucc
  ko: https://mimirwiki.com/ko/wiki/gpucc
  ja: https://mimirwiki.com/ja/wiki/gpucc
  zh: https://mimirwiki.com/zh/wiki/gpucc
  de: https://mimirwiki.com/de/wiki/gpucc
  fr: https://mimirwiki.com/fr/wiki/gpucc
  pt: https://mimirwiki.com/pt/wiki/gpucc
  ru: https://mimirwiki.com/ru/wiki/gpucc
  it: https://mimirwiki.com/it/wiki/gpucc
  hi: https://mimirwiki.com/hi/wiki/gpucc
  ar: https://mimirwiki.com/ar/wiki/gpucc
---

> Canonical page: [https://mimirwiki.com/es/wiki/gpucc](https://mimirwiki.com/es/wiki/gpucc)

# gpucc

> gpucc es un compilador experimental de C de código abierto para GPU NVIDIA que compiló las 1,46 millones de líneas del núcleo Linux 6.12.6 en 0,57 segundos en pruebas del desarrollador con una RTX 3090 precalentada (1,10 segundos en arranque en frío), frente a los 27,60 segundos obtenidos con gcc -O2. Dado que gpucc aplica una optimización mínima (equivalente al nivel -O0 a -O1), los programas compilados se ejecutan entre 2 y 7 veces más lento que con gcc -O2 en bucles de cálculo intensivo. El desarrollador advierte que no se debe utilizar gpucc para compilaciones en entornos de producción.

gpucc es un compilador de C de código abierto que convierte código fuente en C en código máquina ejecutable dentro de una unidad de procesamiento gráfico (GPU) de NVIDIA. El usuario de GitHub kklemon lo publicó el 25 de diciembre de 2026 bajo la licencia MIT.

**También conocido como:** compilador gpucc, kklemon/gpucc

## Datos clave

- **Desarrollador y lanzamiento:** Usuario de GitHub kklemon (creado el 25 de diciembre de 2026; licencia MIT) (al 2026-12-27) [3]
- **Compilación de Linux 6.12.6 SMP:** 567 ms con proceso residente activo (warm daemon) / 1,10 s en arranque en frío (RTX 3090) [2]
- **Comparación de referencia:** 27,60 s con gcc 13.3.0 -O2 -j32 (EPYC 7H12 con 31 vCPU) [2]
- **Velocidad de los binarios compilados:** De 2 a 7 veces más lento que gcc -O2 en bucles de cálculo intensivo [1]
- **Requisitos:** Linux (x86_64), GPU NVIDIA, CUDA Toolkit (nvcc), cc/gcc [1]
- **Estado de madurez:** Prueba de concepto experimental temprana; no apto para producción [1]

## Datos básicos

- **Nombre del proyecto:** gpucc (kklemon/gpucc) [1]
- **Tipo:** Compilador experimental de C alojado en GPU [1]
- **Primera publicación:** 2026-12-25 (última actualización: 2026-12-27) [3]
- **Licencia:** Licencia MIT [3]
- **Implementación:** CUDA (genera archivos objeto ELF64 para x86-64) [1]
- **Sistema operativo requerido:** Linux (x86_64) [1]
- **Hardware requerido:** GPU NVIDIA con CUDA Toolkit (nvcc) [1]
- **Linux 6.12.6 SMP (1,46M de líneas):** 567 ms precalentado / 1,10 s en frío (prueba del desarrollador) [2]
- **Aptitud para producción:** Experimental; el desarrollador desaconseja su uso en producción [1]

## Qué es gpucc

Un compilador traduce el código fuente escrito por personas en instrucciones máquina que una computadora puede ejecutar. gpucc es un compilador de C de código abierto escrito en CUDA que ejecuta casi toda la cadena de compilación en una GPU NVIDIA.[1][4]

El usuario de GitHub kklemon publicó el repositorio el 25 de diciembre de 2026 bajo la licencia MIT, con confirmaciones de código hasta el 27 de diciembre de 2026.[1][3][5] En las pruebas publicadas por el desarrollador, los resultados obtenidos para zlib, Lua 5.4, zstd, mbedTLS y SQLite coincidieron con los de gcc -O2, y los núcleos Linux 6.12.6 compilados arrancaron en la máquina virtual QEMU.[1][2]

Se trata de un proyecto distinto al GPUCC de Google de 2016, que es un compilador de código abierto diseñado para compilar programas que se ejecutan en GPU.[7]

## Pruebas de tiempos de compilación del desarrollador

Todas las pruebas de rendimiento siguientes proceden del repositorio del desarrollador y comparan una NVIDIA RTX 3090 frente a gcc 13.3.0 (-j32) en 31 CPU virtuales de un procesador AMD EPYC 7H12.[1][2][4]

| Código base | Líneas de código | Arranque en frío de gpucc | Proceso residente activo de gpucc | gcc (-j32) |
| --- | --- | --- | --- | --- |
| SQLite 3.47 | 294.000 | 212 ms | 62,8 ms | 3.839 ms (-O0) |
| FFmpeg 7.1 (C puro) | 905.000 | 426 ms | 215 ms | 7,49 s (-O0) |
| Linux 6.12.6 (monoprocesador) | 614.000 | 544 ms | 246 ms | 11,55 s (-O2) |
| Linux 6.12.6 (multiprocesador) | 1.460.000 | 1,10 s | 567 ms | 27,60 s (-O2) |

Linux 6.12.6 no se puede compilar con gcc -O0, por lo que las filas del núcleo comparan gpucc con gcc -O2.[2] Debido a que ambos compiladores operan con distintos niveles de optimización, las proporciones brutas de aceleración no se pueden comparar directamente.[2]

## Velocidad de los programas compilados

Actualmente, gpucc aplica una optimización mínima del código (aproximadamente equivalente al nivel -O0 a -O1), por lo que los programas que compila se ejecutan más despacio que los optimizados con gcc -O2.[1][2] En bucles de cálculo intensivo, las pruebas de rendimiento del desarrollador muestran que los binarios generados por gpucc se ejecutan aproximadamente entre 2 y 7 veces más lento que con gcc -O2.[1]

| Carga de trabajo | gpucc | gcc -O0 | gcc -O2 |
| --- | --- | --- | --- |
| Compresión de 4 MB con zlib | 0,093 s | 0,112 s | 0,036 s |
| Lua 5.4 fib(32) | 0,908 s | 0,497 s | 0,198 s |
| Compresión de 4 MB con zstd | 0,059 s | 0,033 s | 0,019 s |
| SHA-256 de 16 MB con mbedTLS | 0,674 s | 0,176 s | 0,093 s |
| 10.000 filas SQL en SQLite | 0,095 s | 0,061 s | 0,038 s |

Todos los binarios de esta tabla produjeron resultados idénticos a los de gcc -O2 en las pruebas de verificación del desarrollador.[2]

## Requisitos del sistema y limitaciones actuales

Para compilar y ejecutar gpucc se requiere Linux en hardware x86_64, una GPU NVIDIA y el paquete CUDA Toolkit (nvcc).[1] También se necesita un compilador en el sistema anfitrión, como cc o gcc, para realizar el enlazado final.[1]

El desarrollador advierte que gpucc es una prueba de concepto temprana y no debe utilizarse para compilaciones en entornos de producción.[1]

- **Cobertura del lenguaje**: la compatibilidad con C99 y GNU C está incompleta.[1]
- **Mensajes de error**: los diagnósticos de errores de sintaxis son mínimos.[1]
- **Ensamblador en línea**: cerca del 8 % de las funciones del núcleo Linux con código ensamblador en línea complejo delegan su compilación en la CPU anfitriona.[1]
- **Funciones pendientes**: los símbolos de depuración (-g) y el enlazado nativo en GPU siguen en la hoja de ruta.[1]

## Cómo compila gpucc código en C en una GPU

En primer lugar, la CPU anfitriona copia una sola vez los archivos fuente sin duplicados en la memoria de la GPU.[1][6] A continuación, los núcleos CUDA en la GPU se encargan del preprocesamiento, la división del texto en componentes léxicos (tokens), el emparejamiento de llaves, el análisis sintáctico y la generación de código máquina x86-64.[1][6]

Los archivos de cabecera comunes se procesan una sola vez y se comparten entre los distintos archivos fuente dentro de la memoria de la GPU.[1] Por último, la GPU genera archivos objeto ELF64 (.o), que la CPU anfitriona guarda en disco y enlaza mediante cc o gcc.[1] En modo de proceso en segundo plano (daemon), gpucc permanece en ejecución continua y ahorra los aproximadamente 150 ms que CUDA necesita para iniciarse.[1]

## Preguntas frecuentes

### ¿Qué es gpucc?

gpucc es un compilador experimental de C de código abierto que ejecuta su cadena de compilación en una GPU NVIDIA mediante CUDA. El usuario de GitHub kklemon lo publicó el 25 de diciembre de 2026 bajo la licencia MIT. [1][3]

### ¿Con qué rapidez compila gpucc el núcleo Linux?

En pruebas del desarrollador en una RTX 3090, gpucc compiló el núcleo Linux 6.12.6 SMP de 1,46 millones de líneas en 567 ms (con el proceso residente activo) o 1,10 segundos (en arranque en frío). Por su parte, gcc 13.3.0 -O2 -j32 tardó 27,60 segundos en 31 CPU virtuales, aunque Linux requiere -O2 en gcc, por lo que los niveles de optimización difieren. [2][4]

### ¿Son los programas compilados con gpucc tan rápidos como los compilados con GCC?

No. Actualmente, gpucc realiza una optimización mínima, por lo que sus binarios compilados se ejecutan aproximadamente entre 2 y 7 veces más lento que con gcc -O2 en bucles de cálculo intensivo. Por ejemplo, la prueba SHA-256 de 16 MB con mbedTLS se ejecutó en 0,674 segundos con gpucc frente a los 0,093 segundos obtenidos con gcc -O2. [1][2]

### ¿Qué hardware necesita gpucc?

gpucc requiere un sistema Linux x86_64, una GPU NVIDIA, el paquete CUDA Toolkit (nvcc) y un compilador de C en el sistema anfitrión, como cc o gcc, para el enlazado. [1]

### ¿Puedo usar gpucc en producción?

No, no está diseñado para compilaciones en entornos de producción. El desarrollador describe gpucc como una prueba de concepto temprana con compatibilidad incompleta con C99 y GNU C, además de mensajes de error mínimos. [1]

### ¿Es gpucc lo mismo que el GPUCC de Google?

No, son proyectos diferentes. El gpucc de kklemon se ejecuta en una GPU NVIDIA y compila programas en C para procesadores x86-64. El GPUCC de Google de 2016 es un compilador que genera programas CUDA para ejecutarse en GPU. [1][7]

## Frases citables

- El usuario de GitHub kklemon publicó gpucc el 25 de diciembre de 2026 bajo la licencia MIT como un compilador experimental de C basado en CUDA que se ejecuta en GPU NVIDIA. [1][3]
- En pruebas del desarrollador en una NVIDIA RTX 3090, gpucc compiló el núcleo Linux 6.12.6 SMP de 1,46 millones de líneas en 567 ms (proceso residente activo) o 1,10 s (arranque en frío), en comparación con los 27,60 s de gcc 13.3.0 -O2 -j32. [2][4]
- Linux 6.12.6 no se puede compilar con gcc -O0, por lo que los tiempos de compilación del núcleo comparan la optimización mínima de gpucc frente a gcc -O2. [2]
- Los programas compilados por gpucc se ejecutan aproximadamente entre 2 y 7 veces más lento que con gcc -O2 en bucles de cálculo intensivo, como muestra el resultado de 0,674 s frente a 0,093 s en SHA-256 de 16 MB con mbedTLS. [1][2]
- Las pruebas del desarrollador verificaron resultados idénticos a los de gcc -O2 en zlib, Lua 5.4, zstd, mbedTLS y SQLite, y arrancaron núcleos Linux 6.12.6 compilados en QEMU. [1][2]
- gpucc requiere Linux (x86_64), una GPU NVIDIA, CUDA Toolkit (nvcc) y cc/gcc para el enlazado, mientras que cerca del 8 % de las funciones del núcleo con ensamblador en línea complejo delegan su procesamiento en la CPU anfitriona. [1]
- El desarrollador desaconseja el uso de gpucc para compilaciones en producción. Es un proyecto distinto al GPUCC de Google de 2016, un compilador que genera programas para GPU. [1][7]

## Cronología

- 2026-12-25: El usuario de GitHub kklemon publica el repositorio de gpucc bajo la licencia MIT. [3]
- 2026-12-27: Se publican las últimas actualizaciones de documentación y pruebas de rendimiento en kklemon/gpucc. [1][3]
- 2026-12-29: MyDrivers, un sitio chino de noticias tecnológicas, informa sobre la prueba de compilación de Linux 6.12.6 en 0,57 segundos en una RTX 3090. [4]

## Fuentes

1. GitHub - kklemon/gpucc. GitHub (kklemon). publicado 2026-12-27. https://github.com/kklemon/gpucc (consultado 2026-12-29; tier 3: official site)
2. gpucc benchmarks. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/benchmarks.md (consultado 2026-12-29; tier 3: official site)
3. GitHub API: kklemon/gpucc. GitHub API. https://api.github.com/repos/kklemon/gpucc (consultado 2026-12-29; tier 3: official site)
4. 显卡抢了CPU的活！RTX 3090又被玩出新花样：146万行代码0.5秒编译完. MyDrivers (快科技). publicado 2026-12-29. https://news.mydrivers.com/1/1176/1176712.htm (consultado 2026-12-29; tier 2: academic or news)
5. gpucc/LICENSE (MIT License). GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/LICENSE (consultado 2026-12-29; tier 3: official site)
6. gpucc architecture documentation. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/architecture.md (consultado 2026-12-29; tier 3: official site)
7. GPUCC - An Open-Source GPGPU Compiler. Google Research. publicado 2016. https://research.google/pubs/gpucc-an-open-source-gpgpu-compiler/ (consultado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "gpucc." Versión a761f310, 2026-12-29. https://mimirwiki.com/es/wiki/gpucc
---

Canonical page: [https://mimirwiki.com/es/wiki/gpucc](https://mimirwiki.com/es/wiki/gpucc)
