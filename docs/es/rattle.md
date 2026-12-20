---
title: "Rattle"
subtitle: "Lenguaje de programación de Anthropic en vista previa de investigación para binarios de Linux x86-64 verificados formalmente"
canonical_url: https://mimirwiki.com/es/wiki/rattle
language: es
page_class: entity
revision_sha256: 5050400ee8dcde1cb1c44ac5373d69295d6ebc535816a871a6e2f3841070177d
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/rattle.md
  txt: https://mimirwiki.com/es/wiki/rattle.txt
  json: https://mimirwiki.com/es/wiki/rattle.json
  jsonld: https://mimirwiki.com/es/wiki/rattle.jsonld
translations:
  en: https://mimirwiki.com/wiki/rattle
  ko: https://mimirwiki.com/ko/wiki/rattle
  ja: https://mimirwiki.com/ja/wiki/rattle
  zh: https://mimirwiki.com/zh/wiki/rattle
  de: https://mimirwiki.com/de/wiki/rattle
  fr: https://mimirwiki.com/fr/wiki/rattle
  pt: https://mimirwiki.com/pt/wiki/rattle
  ru: https://mimirwiki.com/ru/wiki/rattle
  it: https://mimirwiki.com/it/wiki/rattle
  hi: https://mimirwiki.com/hi/wiki/rattle
  ar: https://mimirwiki.com/ar/wiki/rattle
---

> Canonical page: [https://mimirwiki.com/es/wiki/rattle](https://mimirwiki.com/es/wiki/rattle)

# Rattle

> Rattle es el lenguaje y el conjunto de herramientas de verificación de Anthropic, publicado bajo la Licencia Apache 2.0 en GitHub el 17 de diciembre de 2026 como vista previa de investigación. Combina una sintaxis similar a Rust con demostraciones matemáticas en AnTT y modelos formales de x86 y Linux. Su backend verificado demuestra la preservación desde la representación intermedia (MIR) hasta binarios x86-64 de Linux, pero el frontend que va del código fuente a MIR sigue siendo de confianza, y el proyecto no ha sido auditado para uso en producción.

Rattle es un lenguaje de código abierto, de estilo Rust y con tipos dependientes, publicado por Anthropic en diciembre de 2026 como vista previa de investigación para verificar binarios de Linux x86-64. Incluye el compilador de Rattle, el asistente de demostraciones AnTT y modelos formales de x86 y de procesos de Linux. Anthropic advierte que Rattle no tiene mantenimiento y que no ha sido sometido a una auditoría de seguridad.

**También conocido como:** anthropics/rattle, AnTT

## Datos clave

- **Repositorio publicado:** 2026-12-17 (Apache-2.0) (al 2026-12-19) [1]
- **Estado de la publicación:** Vista previa de investigación, sin mantenimiento, sin auditoría [1]
- **Plataforma objetivo compatible:** Solo x86-64 Linux [2]
- **Asistente de demostraciones:** AnTT (teoría de tipos cúbica cartesiana) [3]
- **Frontera verificada:** De MIR a binario x86-64 (frontend de confianza) [1]

## Datos básicos

- **Desarrollador:** Anthropic PBC [1]
- **Repositorio:** github.com/anthropics/rattle [1]
- **Publicado en GitHub:** 17 de diciembre de 2026 [8]
- **Licencia:** Licencia Apache 2.0 [1]
- **Estado:** Vista previa de investigación (sin mantenimiento) [1]
- **Plataforma objetivo:** Linux x86-64 (sin glibc) [1]
- **Linaje sintáctico:** Similar a Rust, con verificador de préstamos al estilo Polonius [1]
- **Sistema de demostración:** AnTT (teoría de tipos cúbica cartesiana) [3]
- **Modelo de máquina:** Procesos x86 y Linux (en Lean y AnTT) [4]
- **Estrellas en GitHub:** ~20,1 mil estrellas, ~1,4 mil bifurcaciones (al 19 de diciembre de 2026) (al 2026-12-19) [1]
- **Auditoría de seguridad:** Ninguna (no apto para producción) [1]

## Visión general de Rattle y contexto de investigación

Rattle es un lenguaje experimental de programación de sistemas publicado bajo la Licencia Apache en el repositorio de GitHub `anthropics/rattle` el 17 de diciembre de 2026.[1][8] Anthropic afirma que construyó Rattle porque la verificación formal pasa a ser central para la corrección y la seguridad del software cuando los grandes modelos de lenguaje escriben la mayor parte del código, lo que permite que modelos más capaces mecanicen demostraciones para programas cada vez más complejos.[1]

Dos meses antes, el 22 de octubre de 2026, el Frontier Red Team de Anthropic y Theorem publicaron una investigación que muestra a Claude generando demostraciones de seguridad a nivel de ensamblador RISC-V en más de 100 bibliotecas de código abierto, y que encontró errores no detectados anteriormente.[6] A diferencia de ese trabajo previo sobre bibliotecas RISC-V, Rattle empaqueta un conjunto completo de herramientas de investigación que se declara explícitamente sin mantenimiento, que no acepta contribuciones y que no ha sido auditado en seguridad.[1] El repositorio también incluye dos archivos de habilidades para agentes de IA en el formato Agent Skills.[1]

## Arquitectura de Rattle: compilador, AnTT y modelo x86

El repositorio `anthropics/rattle` organiza el proyecto en tres artefactos principales.[1]

| Carpeta | Función | Detalles clave |
| --- | --- | --- |
| `rattle/` | Lenguaje, compilador, biblioteca estándar, ejemplos | Sintaxis similar a Rust, contratos `requires`/`ensures`, backend O3 autoalojado [1][2] |
| `antt/` | Asistente de demostraciones (AnTT) | Teoría de tipos cúbica cartesiana predicativa, verificación paralela con caché, biblioteca en Rust [3] |
| `x86-model/` | Modelo del procesador y de procesos de Linux | Semántica operacional de procesos x86 y Linux en Lean y AnTT [4] |

Las funciones de Rattle anotan precondiciones y postcondiciones mediante las cláusulas `requires` y `ensures`, escritas en AnTT.[1] Por ejemplo, un accesor `Vec::at` omite las comprobaciones de límites en tiempo de ejecución porque quien lo llama debe demostrar en tiempo de compilación que el índice está dentro de los límites.[1] Incluso los bloques `unsafe` se verifican junto con el código seguro.[2] Para compilar desde el código fuente el compilador autoalojado de Rattle, Cargo construye AnTT (en Rust), AnTT ejecuta un compilador de referencia de Rattle más pequeño escrito en AnTT, y el compilador se reconstruye a sí mismo, terminando con dos compilaciones O3 que deben coincidir byte a byte.[2] Anthropic indica como objetivos de diseño que las compilaciones de depuración sean 10 veces más rápidas que las de Rust y que las recompilaciones incrementales tarden menos de 100 ms.[1][8]

## Demostraciones y artefactos del repositorio de Rattle

El README del repositorio destaca demostraciones de los tres componentes.[1]

- **`zlib` verificado:** Tres implementaciones satisfacen la misma especificación de 500 líneas, incluido ensamblador AVX-512 en línea escrito a mano.[1] Anthropic informa que la descompresión de archivos completos es aproximadamente 1,5 veces más rápida que `libdeflate` en benchmarks preliminares; TokenPost señala que esto provino de una autoprueba inicial ajustada a un único chip AMD.[1][7]
- **Compilador de expresiones y trazador de rayos verificados:** Incluye un pequeño compilador de un lenguaje de expresiones, demostrado de principio a fin frente a un intérprete, además de un trazador de rayos verificado desde la física de números reales hasta SIMD de punto flotante e hilos.[1]
- **Demostraciones a gran escala en AnTT:** Anthropic informa que tradujo y verificó más de 230.000 teoremas de Mathlib de Lean, junto con una traducción a AnTT de 1,4 GB de una demostración en Lean de la Hipótesis de Riemann Generalizada, y señala explícitamente que dicha demostración aún no ha sido revisada por pares.[1]
- **Modelo ejecutable de procesador x86:** Construido en Lean (`x86-run`), el modelo formal arranca Linux desde el reinicio hasta una shell en cuatro procesadores virtuales y ejecuta software de espacio de usuario que incluye GCC, Python, Java con JIT, nginx y Doom.[1][4]

## Frontera de verificación de Rattle, modelo de amenazas y elementos no confirmados

Rattle define semántica formal sobre su representación intermedia de nivel medio (MIR), y sus backends verificados demuestran que la transformación de MIR a un ejecutable x86-64 de Linux preserva la semántica del programa.[1][2] Sin embargo, el lenguaje de superficie carece actualmente de semántica formal, por lo que la compilación del frontend, desde el código fuente de Rattle hasta MIR, es **de confianza y no verificada**.[1][5] Como destacó TokenPost, un error en ese primer paso de compilación puede hacer que las demostraciones se apliquen a un programa distinto del que pretendía el desarrollador.[7]

El modelo de amenazas enumera componentes de confianza adicionales y limitaciones conocidas: el kernel rápido y el elaborador de AnTT no han sido leídos línea por línea por una persona; el arranque (bootstrapping) confía en la compilación no verificada de AnTT en Rust y enlaza estáticamente AnTT y musl en el ejecutable `rattle` (aunque las demostraciones de los backends son revalidadas únicamente por AnTT); y los modelos de x86 y de Linux se prueban contra hardware, en lugar de demostrarse equivalentes a procesadores físicos o núcleos reales.[1][2][5] Rattle supone que no hay depurador adjunto, ni archivos de compilación hostiles o cachés compartidas, ni modificación de la memoria propia a través de `/proc`, y no ofrece garantías frente a abortos de pila o de montículo, canales laterales de temporización, ni compilaciones ejecutadas sin demostraciones.[1][5] La verificación de extremo a extremo, desde el código fuente de superficie hasta los bytes de máquina, las auditorías de seguridad independientes, los objetivos distintos de Linux o x86-64, y cualquier hoja de ruta hacia producción siguen sin confirmarse a fecha del 19 de diciembre de 2026.[1][2][5]

## Preguntas frecuentes

### ¿Qué es Rattle?

Rattle es un lenguaje de programación de sistemas de código abierto, de estilo Rust y con tipos dependientes, publicado por Anthropic como vista previa de investigación en diciembre de 2026. Combina el código con contratos y demostraciones matemáticas en AnTT, orientados a verificar binarios frente a modelos formales de x86 y Linux. [1][3][4]

### ¿Rattle verifica formalmente el código desde el fuente hasta el ejecutable?

No. El backend verificado de Rattle demuestra la preservación de la semántica desde su representación intermedia (MIR) hasta binarios x86-64 de Linux, pero el paso del frontend que traduce el código fuente de Rattle a MIR es de confianza y no está verificado. [1][5][7]

### ¿Se puede usar Rattle en producción hoy?

No. Anthropic advierte explícitamente que Rattle es una vista previa de investigación sin mantenimiento, con agujeros conocidos tanto en Rattle como en AnTT, que no ha pasado una auditoría de seguridad y que no debe usarse en despliegues de producción ni con código no confiable. [1][5]

### ¿Qué es AnTT dentro del repositorio de Rattle?

AnTT es el asistente de demostraciones de Anthropic, que implementa teoría de tipos cúbica cartesiana predicativa, inspirada en Cubical Agda y cooltt. Verifica los contratos y las demostraciones de Rattle, y en el repositorio también se usó para comprobar más de 230.000 teoremas traducidos de Mathlib de Lean. [1][3]

## Frases citables

- Anthropic publicó el repositorio anthropics/rattle bajo la Licencia Apache 2.0 en GitHub el 17 de diciembre de 2026. [1][8]
- Rattle incluye tres directorios principales: el compilador de Rattle y la biblioteca estándar, el asistente de demostraciones AnTT y x86-model para procesos x86 y Linux. [1]
- El backend verificado de Rattle demuestra la preservación desde MIR hasta ejecutables x86-64 de Linux, mientras que el frontend de código fuente a MIR sigue siendo de confianza y no verificado. [1][2][7]
- Anthropic califica a Rattle como una vista previa de investigación sin mantenimiento, sin auditoría y con agujeros conocidos, y desaconseja su uso en producción. [1][5]
- Las demostraciones del repositorio incluyen un zlib verificado, con un rendimiento aproximadamente 1,5 veces superior al de libdeflate en una autoprueba preliminar, y más de 230.000 teoremas de Mathlib comprobados en AnTT. [1][7]
- Rattle actualmente solo tiene como objetivo Linux x86-64, sin glibc. [1][2]

## Cronología

- 2026-10-22: El Frontier Red Team de Anthropic publica una investigación sobre el uso de Claude para la verificación formal a nivel de ensamblador RISC-V en más de 100 bibliotecas de código abierto. [6]
- 2026-12-17: Anthropic publica en GitHub el repositorio de vista previa de investigación anthropics/rattle bajo la Licencia Apache 2.0. [1][8]

## Fuentes

1. GitHub - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle (consultado 2026-12-19; tier 3: official site)
2. rattle/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/README.md (consultado 2026-12-19; tier 3: official site)
3. antt/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/antt/README.md (consultado 2026-12-19; tier 3: official site)
4. x86-model/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/x86-model/README.md (consultado 2026-12-19; tier 3: official site)
5. rattle/docs/THREAT_MODEL.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md (consultado 2026-12-19; tier 3: official site)
6. LLMs are making formal software verification feasible at a much larger scale. Anthropic. publicado 2026-10-22. https://www.anthropic.com/research/formal-verification (consultado 2026-12-19; tier 3: official site)
7. Anthropic’s Rattle Preview Verifies Only the Second Compilation Step. TokenPost. publicado 2026-12-19. https://www.tokenpost.com/news/technology/78715 (consultado 2026-12-19; tier 2: academic or news)
8. Anthropic's Rattle: A Language for Proven AI Code. CellCog. publicado 2026-12-18. https://cellcog.ai/blog/anthropic-rattle-language/ (consultado 2026-12-19; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Rattle." Versión 5050400e, 2026-12-19. https://mimirwiki.com/es/wiki/rattle
---

Canonical page: [https://mimirwiki.com/es/wiki/rattle](https://mimirwiki.com/es/wiki/rattle)
