---
title: "FTLC (Faster Than Light Compiler)"
subtitle: "Compilador de C23 y C++23 de un solo proceso lanzado por Rysana, Inc. en diciembre de 2026"
canonical_url: https://mimirwiki.com/es/wiki/ftlc
language: es
page_class: entity
revision_sha256: 67ae49eda619da71d12e921328ef40b54c002a4d6bf4cbbb972269c3b37b9ac4
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/es/wiki/ftlc.md
  txt: https://mimirwiki.com/es/wiki/ftlc.txt
  json: https://mimirwiki.com/es/wiki/ftlc.json
  jsonld: https://mimirwiki.com/es/wiki/ftlc.jsonld
translations:
  en: https://mimirwiki.com/wiki/ftlc
  ko: https://mimirwiki.com/ko/wiki/ftlc
  ja: https://mimirwiki.com/ja/wiki/ftlc
  zh: https://mimirwiki.com/zh/wiki/ftlc
  de: https://mimirwiki.com/de/wiki/ftlc
  fr: https://mimirwiki.com/fr/wiki/ftlc
  pt: https://mimirwiki.com/pt/wiki/ftlc
  ru: https://mimirwiki.com/ru/wiki/ftlc
  it: https://mimirwiki.com/it/wiki/ftlc
  hi: https://mimirwiki.com/hi/wiki/ftlc
  ar: https://mimirwiki.com/ar/wiki/ftlc
---

> Canonical page: [https://mimirwiki.com/es/wiki/ftlc](https://mimirwiki.com/es/wiki/ftlc)

# FTLC (Faster Than Light Compiler)

> FTLC (Faster Than Light Compiler) es un compilador gratuito de C23 y C++23 bajo licencia MIT de Rysana, Inc. que convierte código fuente en un ejecutable estático en un solo proceso, leyendo las cabeceras una vez y omitiendo etapas separadas de ensamblado y enlazado. Rysana informa compilaciones 405 veces más rápidas que GCC 16 con `-O3` en promedio (media geométrica) en proyectos seleccionados por la empresa, mientras que el profesor de informática Daniel Lemire midió de forma independiente compilaciones 41 veces más rápidas que GCC en un núcleo y código generado un 8 % más lento de media en 13 bibliotecas. Al 2026-12-27 solo Linux x86-64 es estable, y no admite el enlazado de bibliotecas precompiladas ni AddressSanitizer.

FTLC (Faster Than Light Compiler) es un compilador de código abierto para C23 y C++23 publicado por Rysana, Inc. bajo la licencia MIT con una excepción en tiempo de ejecución. Compila conjuntamente todos los archivos fuente en un solo comando, lee cada archivo de cabecera una única vez, incluye sus propias bibliotecas estándar de C y C++ y genera un ejecutable estático dentro de un solo proceso sin requerir un ensamblador ni un enlazador independientes. La primera versión pública, 0.4.22, apareció el 2026-12-25, seguida de la 0.4.28 el 2026-12-27. Al 2026-12-27, únicamente Linux x86-64 figura como plataforma estable, mientras que otros cuatro destinos permanecen en estado experimental.

**También conocido como:** FTLC, Faster Than Light Compiler

## Datos clave

- **Desarrollador:** Rysana, Inc. [10]
- **Primera y última versión:** 0.4.22 (2026-12-25); 0.4.28 (2026-12-27) (al 2026-12-27) [5]
- **Licencia:** MIT con excepción en tiempo de ejecución (partes matemáticas bajo Apache-2.0 WITH LLVM-exception) [10]
- **Plataforma estable:** Solo Linux x86-64 (otros 4 destinos experimentales) (al 2026-12-27) [4]
- **Prueba de compilación externa (Lemire, 13 bibliotecas):** 4,1 s frente a 169 s en GCC 16.2 (1 núcleo, 41x) [7]

## Datos básicos

- **Nombre completo:** Faster Than Light Compiler (FTLC) [1]
- **Entidad legal:** Rysana, Inc. [10]
- **Repositorio:** github.com/rysana-os/ftlc [2]
- **Primera versión pública:** 0.4.22 (2026-12-25) [5]
- **Última versión:** 0.4.28 (2026-12-27) (al 2026-12-27) [5]
- **Lenguajes:** C23 (gnu23 por defecto) y C++23 [3]
- **Optimización por defecto:** -O3 (base Haswell en x86-64) [11]
- **Licencia:** MIT con excepción en tiempo de ejecución [10]
- **Destino estable:** Linux x86-64 (al 2026-12-27) [4]
- **Destinos experimentales:** Linux arm64, macOS (Apple silicon), Windows (x64), WebAssembly (WASI) (al 2026-12-27) [4]

## Arquitectura, desarrollador y licencia de FTLC

FTLC es publicado por Rysana, Inc. a través de su repositorio de GitHub `rysana-os/ftlc`, con su primera etiqueta pública (`0.4.22`) fechada el 2026-12-25 y la versión `0.4.28` publicada el 2026-12-27.[2][5][10] Su documentación incluye una guía para agentes de programación con inteligencia artificial, y el compilador acepta la sintaxis de opciones de GCC (`CC=ftlc`, `CXX=ftlc`) y puede imprimir errores en formato JSON mediante `--diagnostics-format=json`.[6]

Las cadenas de herramientas convencionales de C y C++ vuelven a analizar los archivos de cabecera por cada unidad de traducción y pasan archivos intermedios a través de ejecutables separados para el preprocesador, el compilador, el ensamblador y el enlazador.[1] FTLC compila todos los archivos fuente juntos en una sola invocación, lee cada cabecera una vez, incorpora sus propias bibliotecas de C y C++ y escribe código máquina directamente como un ejecutable estático en Linux (o enlazado únicamente a bibliotecas del sistema en macOS y Windows).[1][3] Aunque la página de producto de Rysana describe el flujo de trabajo como libre de "archivos objeto" ("no object files"), el profesor de la Universidad de Quebec (University of Quebec) Daniel Lemire observó que al pasar la opción `-c` se escribe código fuente dentro de los archivos `.o`, por lo que la generación de código máquina sigue posponiéndose hasta el momento del enlazado.[1][7] La optimización predeterminada es `-O3`, y los programas compilados para x86-64 apuntan a procesadores Haswell (2013) o posteriores, a menos que se indique otro valor en `-march`.[11]

FTLC se distribuye bajo la licencia MIT con una excepción en tiempo de ejecución que establece que los programas compilados no están sujetos a ningún aviso ni condición derivados de la licencia de FTLC.[10] Determinadas funciones matemáticas del entorno de ejecución proceden de LLVM libc y de Arm Optimized Routines bajo `Apache-2.0 WITH LLVM-exception`, la cual también exime a los binarios compilados de incluir avisos de atribución.[10]

## Comparación de mediciones de compilación y tiempo de ejecución de FTLC

Las cifras de velocidad publicadas sobre FTLC varían ampliamente según el código compilado, la versión de FTLC, el procesador y el número de hilos asignados a los demás compiladores.[1][7][8] Rysana informa medias geométricas en su propio conjunto de proyectos seleccionados y muestra la compilación de RocksDB en 1,98 segundos frente a GCC 16 y Clang 23 ejecutados en un solo hilo.[1] Los evaluadores independientes Daniel Lemire (Universidad de Quebec) y Sean Pedersen realizaron pruebas por separado el 2026-12-26 utilizando las versiones 0.4.24 y 0.4.22 respectivamente.[7][8]

| Fuente | Versión y opciones de FTLC | Compilador comparado y CPU | Configuración de hilos | Resultado en tiempo de compilación | Velocidad del código generado |
| --- | --- | --- | --- | --- | --- |
| Página de producto de Rysana[1] | Versión no indicada, `-O3` | GCC 16 (`-O3`), Clang 23 (RocksDB); CPU no indicada | GCC y Clang en 1 hilo (RocksDB); media geométrica del conjunto de proyectos | 405x más rápido que GCC 16 (media geométrica); RocksDB: 1,98 s frente a GCC 19 min 7 s y Clang 15 min 57 s | 1,21x más rápido que GCC 16; binarios 1,74x más pequeños (media geométrica) |
| Daniel Lemire[7] | `0.4.24`, `-O3 -march=native` | GCC 16.2 (`-O3 -march=native`); Intel Xeon Gold 6548N (Linux) | 1 núcleo (13 bibliotecas en total); también probado con todos los núcleos | 1 núcleo: 4,1 s frente a 169 s (41x; por biblioteca de 15x a 72x); todos los núcleos: 2,4 s frente a 75 s | Promedio 8 % más lento que GCC 16.2; fallo en CRoaring ~20x más lento |
| Sean Pedersen[8] | `0.4.22`, `-O3 -march=haswell` | GCC 16.2, Clang 23.1; contenedor en portátil Intel i7-8550U | GCC y Clang en 1 hilo (5 programas) | SQLite: 1,0 s frente a GCC 68 s y Clang 23 s; rango de 23x a 128x frente a GCC y de 13x a 58x frente a Clang | Mixto, en general similar (p. ej., manejo de cadenas en Lua 144 ms frente a 208 ms; LZ4 412 frente a 406 MB/s) |

Lemire también probó GCC 16.2 con la optimización desactivada (`-O0`) en las mismas 13 bibliotecas, donde GCC tardó 78 segundos mientras que FTLC con optimización completa siguió siendo 19 veces más rápido.[7] Concluyó: "Hoy no distribuiría software compilado con FTLC" ("I would not ship software compiled with FTLC today"), y calificó de "impresionante" un compilador que construye 40 veces más rápido que GCC generando código solo un 8 % más lento en promedio.[7] El sitio de noticias MACCUS comparó ambas pruebas externas con las cifras de Rysana el 2026-12-27.[9]

## Compatibilidad de plataformas y arquitecturas en FTLC

Aunque el titular promocional de Rysana menciona x86-64, arm64 y WebAssembly en Linux, macOS y Windows, el documento `docs/targets.md` del repositorio asigna distintos niveles de estabilidad a cada plataforma.[1][4] Cada destino se distribuye como un binario de compilador independiente, sin opción `-target` para compilación cruzada.[4] La documentación define "experimental" como aquel destino que supera la batería de pruebas interna de FTLC pero que cuenta con un uso limitado en entornos reales.[4]

| Plataforma de destino | Estado (al 2026-12-27) | Método de distribución |
| --- | --- | --- |
| Linux x86-64 | Estable | Binario publicado[4] |
| Linux arm64 | Experimental | Binario publicado[4] |
| macOS (Apple silicon) | Experimental | Binario publicado[4] |
| Windows (x64) | Experimental | Binario publicado[4] |
| WebAssembly (WASI) | Experimental | Compilado desde `src/`[4] |

## Funciones no admitidas, compatibilidad y errores en FTLC

FTLC documenta omisiones deliberadas respecto a GCC y Clang en `docs/differences.md`.[3] No es posible enlazar bibliotecas precompiladas `.o`, `.a` ni `.so` (por lo que opciones de dependencias como `-lz` o `-lssl` fallan a menos que los archivos fuente de las dependencias se pasen en la línea de comandos), y no se admiten bibliotecas compartidas (`dlopen` devuelve nulo).[3][6] Tampoco están presentes OpenMP, la cobertura de código (`--coverage`) ni los analizadores dinámicos distintos de `-fsanitize=undefined` (lo que implica la ausencia de AddressSanitizer).[3] Las carencias en el lenguaje y en la biblioteca estándar incluyen `std::wregex` (error de compilación), módulos de C++20 más allá de `import std;` e `import std.compat;`, funciones de Bessel, `iconv`, gramáticas de expresiones regulares POSIX (que lanzan una excepción en tiempo de ejecución), resolución DNS mediante `getaddrinfo` en Linux (limitada a direcciones numéricas, `localhost` y `/etc/hosts`) y ejecutables sin aleatorización PIE en Linux y Windows.[3]

En las pruebas de Daniel Lemire del 2026-12-26, cinco de sus bibliotecas se compilaron sin ningún cambio: `EWAHBoolArray`, `fast_double_parser`, `fastmod`, `streamvbyte` y `xor_singleheader`; las demás requirieron un pequeño script envoltorio o la edición de unas pocas líneas.[7] Los recuentos de pruebas superadas informados por Lemire fueron 19 de 19 en `fast_float`, 386 de 462 en `ada`, 93 de 96 en `simdutf`, 156 de 180 en `simdjson` y 15 de 27 en `CRoaring`.[7] La mayoría de las pruebas ausentes se debieron a que FTLC rechazó compilar los programas de prueba correspondientes (por ejemplo, dos programas no compilados de `ada` representaban 76 pruebas).[7] Una prueba de `simdjson` que simulaba un fallo de asignación de memoria llegó a compilarse y devolvió un resultado incorrecto, mientras que dos pruebas destinadas a verificar el rechazo de código no válido fallaron.[7] Por otra parte, una prueba de rendimiento sobre el tamaño de intersección en `CRoaring` se ejecutó aproximadamente 20 veces más lento con FTLC (33 ms frente a 1,6 ms en GCC 16.2) debido a un error en la forma en que FTLC codifica instrucciones de 128 bits.[7] Lemire escribió un parche experimental para solucionarlo, con lo que `CRoaring` en su conjunto pasó de ser un 20 % más lento que GCC a un 4 % más rápido.[7]

## Preguntas frecuentes

### ¿Por qué FTLC compila más rápido que GCC o Clang?

FTLC compila conjuntamente todos los archivos fuente de un comando dentro de un solo proceso, lee cada archivo de cabecera una única vez y omite etapas separadas de ensamblado y enlazado. Con ello evita analizar repetidamente las cabeceras compartidas y escribir archivos objeto intermedios. [1][3]

### ¿En qué condiciones se obtuvo la cifra de velocidad de compilación de 405x de FTLC?

La página de producto de Rysana presenta 405x como la media geométrica sobre su propio conjunto de proyectos en comparación con GCC 16 usando `-O3`, sin especificar el procesador ni la versión de FTLC. Su ejemplo con RocksDB (1,98 segundos en FTLC, 19 minutos y 7 segundos en GCC 16, y 15 minutos y 57 segundos en Clang 23) ejecutó GCC y Clang en un solo hilo. En la prueba independiente de un solo núcleo realizada por Daniel Lemire sobre 13 bibliotecas, la mejora frente a GCC fue de 41x. [1][7]

### ¿Está FTLC listo para software en producción?

Daniel Lemire, quien probó la versión 0.4.24 el 2026-12-26, escribió: "Hoy no distribuiría software compilado con FTLC" ("I would not ship software compiled with FTLC today"). FTLC rechazó compilar algunos de sus programas de prueba, una prueba de `simdjson` produjo un resultado erróneo y una operación de `CRoaring` se ejecutó unas 20 veces más lento debido a un error. Al 2026-12-27 solo Linux x86-64 está catalogado como estable, y no se admiten AddressSanitizer ni bibliotecas compartidas. [3][4][7]

### ¿Qué sistemas operativos y procesadores admite FTLC?

Al 2026-12-27, Linux x86-64 es el único destino estable. Linux arm64, macOS en Apple silicon, Windows (x64) y WebAssembly (WASI, compilado desde el código fuente) están etiquetados como experimentales, lo que significa que superan las pruebas internas de FTLC pero tienen un uso limitado en casos reales. Cada destino utiliza su propio binario sin opción `-target`. [4]

### ¿Es gratuito el uso de FTLC?

Sí. FTLC es publicado bajo la licencia MIT por Rysana, Inc. con una excepción en tiempo de ejecución para que los programas compilados no lleven avisos ni condiciones de licencia. El código matemático integrado procedente de LLVM libc y Arm Optimized Routines utiliza `Apache-2.0 WITH LLVM-exception`, que aplica la misma exención al código compilado resultante. [10]

### ¿Puede FTLC enlazar bibliotecas precompiladas?

No. FTLC enlaza únicamente código que compila por sí mismo, de modo que los archivos precompilados `.o`, `.a` y `.so`, así como opciones como `-lz` o `-lssl`, generan errores. Las bibliotecas de dependencias deben compilarse desde su código fuente junto con el programa. [3][6]

## Frases citables

- La primera versión pública de FTLC, 0.4.22, se publicó el 2026-12-25, y la versión 0.4.28 apareció el 2026-12-27. [5]
- FTLC se distribuye bajo la licencia MIT por Rysana, Inc. con una excepción en tiempo de ejecución que exime a los ejecutables compilados de los requisitos de aviso. [10]
- Al 2026-12-27, Linux x86-64 es el único destino estable de FTLC, mientras que Linux arm64, macOS en Apple silicon, Windows x64 y WebAssembly WASI son experimentales. [4]
- Rysana informa una compilación 405x más rápida en media geométrica y una ejecución 1,21x más rápida frente a GCC 16 con `-O3`, además de una compilación de RocksDB en 1,98 segundos frente a GCC 16 en un solo hilo (19 min 7 s). [1]
- Daniel Lemire midió FTLC 0.4.24 en 4,1 segundos frente a 169 segundos de GCC 16.2 (41x) en un núcleo Intel Xeon Gold 6548N a lo largo de 13 bibliotecas, con un código generado un 8 % más lento en promedio. [7]
- Sean Pedersen midió FTLC 0.4.22 compilando SQLite en 1,0 segundo frente a 68 segundos de GCC 16.2 en un hilo y 23 segundos de Clang 23.1 en un hilo en un portátil i7-8550U. [8]
- FTLC no puede enlazar archivos precompilados `.o`, `.a` o `.so` y carece de OpenMP, AddressSanitizer, `std::wregex`, generación de bibliotecas compartidas y resolución DNS en Linux. [3]
- Cinco de las bibliotecas de Daniel Lemire se compilaron con FTLC 0.4.24 sin ningún cambio; las demás requirieron un script envoltorio o pequeñas ediciones. [7]

## Cronología

- 2026-12-25: Rysana, Inc. publica FTLC 0.4.22, la primera versión pública en GitHub. [5]
- 2026-12-26: Se lanza FTLC 0.4.24; Daniel Lemire y Sean Pedersen publican pruebas de rendimiento independientes del compilador. [5][7][8]
- 2026-12-27: Se publica FTLC 0.4.28 en GitHub y MACCUS informa sobre los resultados de las pruebas externas. [5][9]

## Fuentes

1. FTLC - Rysana. Rysana, Inc.. https://rysana.com/ftlc (consultado 2026-12-27; tier 3: official site)
2. rysana-os/ftlc repository README. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc (consultado 2026-12-27; tier 3: official site)
3. How FTLC differs from GCC and Clang. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/differences.md (consultado 2026-12-27; tier 3: official site)
4. Targets. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/targets.md (consultado 2026-12-27; tier 3: official site)
5. FTLC releases. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/releases (consultado 2026-12-27; tier 3: official site)
6. FTLC for coding agents. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/agents.md (consultado 2026-12-27; tier 3: official site)
7. A C++ compiler that is 40 times faster than GCC. Daniel Lemire's blog. publicado 2026-12-26. https://lemire.me/blog/2026/12/26/a-c-compiler-that-is-40-times-faster-than-gcc/ (consultado 2026-12-27; tier 2: academic or news)
8. C++. Sean's Blog. publicado 2026-12-26. https://seanpedersen.github.io/posts/c-plus-plus/ (consultado 2026-12-27; tier 2: academic or news)
9. FTLC compiles C++ 41 times faster than GCC because AI agents kept waiting. MACCUS. publicado 2026-12-27. https://maccus.fr/en/ftlc-compiler-ai-agents/ (consultado 2026-12-27; tier 2: academic or news)
10. FTLC LICENSE. Rysana, Inc. (GitHub). https://raw.githubusercontent.com/rysana-os/ftlc/master/LICENSE (consultado 2026-12-27; tier 3: official site)
11. Start here. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/start-here.md (consultado 2026-12-27; tier 3: official site)

## Citar esta página

Mimirwiki. "FTLC (Faster Than Light Compiler)." Versión 67ae49ed, 2026-12-27. https://mimirwiki.com/es/wiki/ftlc
---

Canonical page: [https://mimirwiki.com/es/wiki/ftlc](https://mimirwiki.com/es/wiki/ftlc)
