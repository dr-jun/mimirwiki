---
title: "Bazel"
subtitle: "Sistema de compilación y pruebas multilenguaje de código abierto derivado de la herramienta interna Blaze de Google"
canonical_url: https://mimirwiki.com/es/wiki/bazel
language: es
page_class: entity
revision_sha256: 3119bc1d86a029e32d20920189d8d265518bce0703d8c48337ecd52f99b50b33
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/es/wiki/bazel.md
  txt: https://mimirwiki.com/es/wiki/bazel.txt
  json: https://mimirwiki.com/es/wiki/bazel.json
  jsonld: https://mimirwiki.com/es/wiki/bazel.jsonld
translations:
  en: https://mimirwiki.com/wiki/bazel
  ko: https://mimirwiki.com/ko/wiki/bazel
  ja: https://mimirwiki.com/ja/wiki/bazel
  zh: https://mimirwiki.com/zh/wiki/bazel
  de: https://mimirwiki.com/de/wiki/bazel
  fr: https://mimirwiki.com/fr/wiki/bazel
  pt: https://mimirwiki.com/pt/wiki/bazel
  ru: https://mimirwiki.com/ru/wiki/bazel
  it: https://mimirwiki.com/it/wiki/bazel
  hi: https://mimirwiki.com/hi/wiki/bazel
  ar: https://mimirwiki.com/ar/wiki/bazel
---

> Canonical page: [https://mimirwiki.com/es/wiki/bazel](https://mimirwiki.com/es/wiki/bazel)

# Bazel

> Bazel automatiza compilaciones y pruebas en grandes monorrepositorios y proyectos multirrepositorio en lenguajes como Java, C++, Go, Android e iOS sobre Linux, macOS y Windows. Su modelo dual combina versiones continuas quincenales (Bazel 10) con soporte a largo plazo (LTS) encabezado por la versión activa 9.4.0 (con soporte hasta diciembre de 2028), junto con 8.9.0 y 7.7.3 en mantenimiento; en octubre de 2026, en BazelCon se anunció la BUILD Foundation, neutral respecto a proveedores, bajo la Linux Foundation. En el issue #32824 de GitHub (19 de noviembre de 2026), los mantenedores presentaron Project Skymetal, una migración incremental de Java a Rust para eliminar finalmente la JVM. Según prototipos iniciales con uso intensivo de caché remota, fija metas (no resultados logrados) de más del 50 % de ahorro en RSS pico y más del 25 % menos de CPU y tiempo total, sin fecha confirmada.

Bazel es una herramienta de código abierto para la automatización de compilación y pruebas de software lanzada originalmente por Google y derivada de su sistema de compilación interno, Blaze. Bajo la licencia Apache-2.0 y escrita principalmente en Java, admite compilaciones multilenguaje y multiplataforma mediante archivos de configuración en Starlark, análisis incremental de dependencias, almacenamiento en caché y ejecución remota.

**También conocido como:** bazelbuild/bazel, Project Skymetal

## Datos clave

- **Licencia:** Apache-2.0 [6]
- **Lenguaje principal:** Java (archivos BUILD escritos en Starlark) [2]
- **Versión LTS activa:** Bazel 9.4.0 (fin de soporte en dic. de 2028) (al 2026-12-27) [4]
- **Repositorio de GitHub:** 26.251 estrellas / 4.750 forks (creado el 12 de junio de 2014) (al 2026-12-27) [6]
- **Objetivos de Project Skymetal:** 50 %+ de ahorro en RSS pico, 25 %+ menos de CPU y tiempo total (metas, no resultados logrados) (al 2026-12-27) [7]

## Datos básicos

- **Proyecto:** Bazel (bazelbuild/bazel) [5]
- **Linaje interno:** Google Blaze [3]
- **Lenguaje de compilación:** Starlark [2]
- **Licencia:** Apache-2.0 [6]
- **Lenguaje principal de implementación:** Java [6]
- **Plataformas:** Linux, macOS, Windows [1]
- **Creación del repositorio:** 12 de junio de 2014 [6]
- **Ramas LTS con soporte:** 9.4.0 (Activa), 8.9.0 y 7.7.3 (Mantenimiento) [4]

## Descripción general, linaje de Blaze y características principales

**Bazel** es una herramienta de compilación y pruebas de código abierto que ejecuta compiladores, enlazadores y empaquetadores en bases de código multilenguaje y multiplataforma, desde proyectos pequeños hasta enormes monorrepositorios.[1][3] Evolucionó a partir de **Blaze**, la herramienta de compilación interna de Google, cuyo nombre aún aparece en partes del código fuente, aunque la documentación del proyecto pide a los usuarios referirse a la herramienta de código abierto como Bazel.[3] Su repositorio de GitHub (`bazelbuild/bazel`) fue creado el **12 de junio de 2014**, cuenta con una licencia **Apache-2.0**, está implementado principalmente en **Java** y registraba **26.251 estrellas**, **4.750 forks** y **2.549 issues y pull requests abiertos** al 27 de diciembre de 2026.[5][6]

Los conceptos fundamentales en el flujo de trabajo de Bazel incluyen:[1][2][3]

- **Archivos BUILD en Starlark:** Los desarrolladores declaran objetivos de compilación, entradas, dependencias y reglas de compilación en archivos `BUILD` mediante **Starlark**, un lenguaje de extensión específico de dominio diseñado para una configuración determinista y estructurada.[2]
- **Tubería de compilación en tres fases:** Bazel carga los archivos `BUILD` pertinentes, analiza las entradas y dependencias para construir un grafo de acciones y ejecuta las acciones de compilación reconstruyendo de manera incremental únicamente los objetivos afectados.[1][2]
- **Almacenamiento en caché y ejecución remota:** El almacenamiento en caché local y distribuido integrado, junto con la ejecución remota opcional, permite a los equipos delegar compilaciones y pruebas a clústeres de compilación remotos en **Linux, macOS y Windows**.[1][3]
- **Reglas multilenguaje:** Las reglas integradas y las mantenidas por la comunidad abarcan lenguajes y ecosistemas como **Java, C++, Go, Android e iOS**.[1][3]

## Modelo de lanzamientos y versiones con soporte

Desde Bazel 4.0, el proyecto ha mantenido dos líneas de lanzamiento paralelas: **lanzamientos continuos** (*rolling releases*) publicados aproximadamente cada dos semanas (alineados con la línea base interna de Blaze en Google, sin *backports*) y **lanzamientos de soporte a largo plazo (LTS)**.[4]

| Rama | Etapa de soporte | Última versión | Fin de soporte |
| --- | --- | --- | --- |
| **Bazel 10** | Continua (*Rolling*) | Página de lanzamientos continuos | N/D [4] |
| **Bazel 9** | **Activa** | **`9.4.0`** | **Diciembre de 2028** [4] |
| **Bazel 8** | Mantenimiento | `8.9.0` | Diciembre de 2027 [4] |
| **Bazel 7** | Mantenimiento | `7.7.3` | Diciembre de 2026 [4] |
| **Bazel 6 / 5 / 4** | Obsoleta (*Deprecated*) | `6.6.0` / `5.4.1` / `4.2.4` | Dic. 2025 / Ene. 2025 / Ene. 2024 [4] |

## BUILD Foundation y BazelCon 2026

En **BazelCon 2026** en Ámsterdam (con más de 500 ingenieros de compilación, según el resumen de EngFlow del 20 de octubre), los ponentes anunciaron la **BUILD Foundation** bajo el paraguas de la **Linux Foundation** para ofrecer un espacio neutral respecto a proveedores destinado a financiar herramientas para desarrolladores y coordinar hojas de ruta del ecosistema a largo plazo junto con el equipo central de Bazel en Google.[8][9]

Los resúmenes de la conferencia también destacaron cambios en las cargas de trabajo de desarrollo: múltiples agentes de programación con IA ejecutándose en paralelo dentro de árboles de trabajo (*worktrees*) de Git inician servidores concurrentes de Bazel, lo que intensifica la presión sobre la memoria y la CPU tanto en máquinas locales como en sistemas de integración continua (CI).[8][9]

## Project Skymetal: propuesta de migración incremental a Rust

El **19 de noviembre de 2026**, el mantenedor de Bazel `meisterT` abrió el issue **`#32824`** en GitHub (*Project Skymetal: Incrementally Porting Bazel from Java to Rust*, con 10 comentarios al 27 de diciembre de 2026), donde detalló un plan exploratorio de migración incremental presentado inicialmente en BazelCon 2026.[7][8] La propuesta busca una adaptación que preserve en gran medida el comportamiento existente, manteniendo intactas la Build API y la semántica de Starlark, con el objetivo de llegar finalmente a **eliminar la JVM por completo**, suprimiendo así la latencia de arranque, **entre 150 y 300 MB de metaspace** y la sobrecarga de puente entre dos montículos (*dual-heap bridging*).[7]

Sobre la base de prototipos iniciales, la propuesta establece **objetivos** (no resultados logrados ni desplegados en producción) para compilaciones en las que la mayoría de las acciones aciertan en la caché remota:[7]

- **Objetivo de memoria:** **50 %+ de ahorro en el pico de RSS del proceso** (objetivo, aún no alcanzado).[7]
- **Objetivo de rendimiento:** **25 %+ de reducción en uso de CPU y tiempo total de ejecución (*wall-time*)** (objetivo, aún no alcanzado), acumulándose a medida que migren subsistemas adicionales.[7]

El issue explica por qué se eligieron **Rust** y un diseño **incremental dentro del mismo proceso** (*in-process*) frente a otras alternativas: **Go** conserva la sobrecarga de recolección de basura en grandes montículos (*heaps*) y rutas con uso intensivo de protobuf; **Zig** se consideró aún no lo bastante estable para la escala y vida útil de Bazel; y **C++** complica la evaluación concurrente del grafo acíclico dirigido (DAG) de Skyframe debido a riesgos de condiciones de carrera de datos y gestión del ciclo de vida.[7] Rust ofrece liberación determinista de recursos y seguridad de memoria e hilos en tiempo de compilación, además de aprovechar antecedentes como **`buck2`** y **`starlark-rust`**.[7] Citando veinte años de la **Ley de Hyrum** (*Hyrum's Law*) acumulados en reglas de compilación e integraciones, el equipo descartó una reescritura desde cero para que Java pueda servir como oráculo continuo, publicando partes migradas detrás de **indicadores de funcionalidades por niveles** (*tiered feature flags*) y compartiendo tipos centrales como `PathFragment` mediante una **disposición en memoria fuera del montículo (*off-heap*) `#[repr(C)]` de copia única** leída directamente por ambos lenguajes.[7]

Al 27 de diciembre de 2026, Project Skymetal sigue siendo una **propuesta de seguimiento abierta**, sin cronograma de finalización confirmado, sin una decisión aún sobre cuándo comenzar a trasladar el propio motor Skyframe y sin pruebas de rendimiento verificadas de extremo a extremo en producción.[7]

## Preguntas frecuentes

### ¿Para qué sirve Bazel?

Bazel es una herramienta de código abierto para la automatización de compilación y pruebas derivada del sistema interno Blaze de Google. Admite compilaciones incrementales, almacenables en caché y ejecutables de forma remota en lenguajes como Java, C++, Go, Android e iOS sobre Linux, macOS y Windows. [1][3]

### ¿En qué lenguaje se escriben los archivos BUILD de Bazel?

Los archivos BUILD de Bazel y las reglas de compilación personalizadas se escriben en Starlark, un lenguaje estructurado de extensión específico de dominio. [2]

### ¿Qué versiones de Bazel cuentan actualmente con soporte?

Bazel 9.4.0 es la versión LTS activa (con soporte hasta diciembre de 2028), mientras que Bazel 8.9.0 (hasta diciembre de 2027) y Bazel 7.7.3 (hasta diciembre de 2026) se encuentran en mantenimiento. Bazel 10 sigue la rama de lanzamientos continuos quincenales. [4]

### ¿Qué es Project Skymetal?

Project Skymetal es una propuesta de Bazel (issue #32824 de GitHub, abierto el 19 de noviembre de 2026) para migrar Bazel incrementalmente de Java a Rust dentro del mismo proceso, preservando la Build API y la semántica de Starlark con la meta de eliminar finalmente la JVM. [7]

### ¿Ha logrado ya Project Skymetal un ahorro del 50 % en memoria y del 25 % en CPU?

No. En el issue #32824 de GitHub, el ahorro de más del 50 % en el pico de RSS del proceso y las reducciones de más del 25 % en CPU y tiempo total de ejecución se presentan explícitamente como objetivos basados en prototipos iniciales para compilaciones con uso intensivo de caché remota, no como resultados obtenidos en producción. No se ha confirmado ninguna fecha de finalización. [7]

### ¿Por qué la propuesta de Bazel eligió Rust en lugar de Go, Zig o C++?

El issue #32824 señala que Go mantiene la sobrecarga del recolector de basura en montículos grandes, que Zig se consideró aún no lo bastante estable para la escala de esta base de código y que C++ plantea riesgos de condiciones de carrera de datos y gestión de ciclos de vida en la evaluación concurrente del DAG de Skyframe. Rust ofrece liberación determinista, seguridad en tiempo de compilación y antecedentes como buck2 y starlark-rust. [7]

## Frases citables

- Bazel es una herramienta de compilación y pruebas de código abierto bajo licencia Apache-2.0 derivada del sistema interno Blaze de Google, que utiliza Starlark para archivos BUILD y reglas. [2][3][6]
- Al 27 de diciembre de 2026, bazelbuild/bazel en GitHub (creado el 12 de junio de 2014) contaba con 26.251 estrellas, 4.750 forks y 2.549 issues y pull requests abiertos, con Java como lenguaje principal. [6]
- La matriz de soporte de Bazel clasifica a Bazel 10 como versión continua (Rolling), Bazel 9.4.0 como LTS activa (fin de soporte en dic. de 2028), Bazel 8.9.0 en mantenimiento (fin de soporte en dic. de 2027) y Bazel 7.7.3 en mantenimiento (fin de soporte en dic. de 2026). [4]
- En BazelCon 2026 en Ámsterdam, se anunció la BUILD Foundation de la Linux Foundation como una organización neutral respecto a proveedores para la financiación y coordinación del ecosistema. [8][9]
- El issue #32824 de GitHub (Project Skymetal, abierto el 19 de noviembre de 2026) propone una migración incremental en el mismo proceso de Java a Rust con la meta de eliminar finalmente la JVM (incluidos entre 150 y 300 MB de metaspace) sin cambiar la Build API ni la semántica de Starlark. [7]
- Project Skymetal establece objetivos (no resultados alcanzados) de más del 50 % de ahorro en el pico de RSS del proceso y más del 25 % de reducción en uso de CPU y tiempo total en compilaciones con alto uso de caché remota, según prototipos iniciales. [7]
- Project Skymetal utiliza una disposición de memoria fuera del montículo (off-heap) #[repr(C)] de copia única (como PathFragment) compartida entre Java y Rust durante la migración detrás de indicadores de funcionalidades por niveles. [7]

## Cronología

- 2014-06-12: Se crea el repositorio de GitHub bazelbuild/bazel. [6]
- 2026-10-20: EngFlow publica su resumen de BazelCon 2026 sobre el anuncio de la BUILD Foundation y la exploración inicial de Skymetal por parte de Google. [8]
- 2026-10-21: El blog System/5 de Julio Merino publica un resumen de BazelCon 2026 destacando la BUILD Foundation, la presión de concurrencia generada por agentes de IA y Project Skymetal. [9]
- 2026-11-19: El mantenedor de Bazel meisterT abre el issue #32824 en GitHub describiendo el plan de migración incremental de Java a Rust y los objetivos de rendimiento de Project Skymetal. [7]
- 2026-12-27: El issue #32824 de GitHub recibe una actualización (10 comentarios en total); bazelbuild/bazel alcanza 26.251 estrellas y 4.750 forks. [6][7]

## Fuentes

1. Bazel official homepage. Bazel Project. https://bazel.build/ (consultado 2026-12-27; tier 3: official site)
2. About Bazel. Bazel Documentation. https://bazel.build/about (consultado 2026-12-27; tier 3: official site)
3. FAQ - Bazel Documentation. Bazel Documentation. https://bazel.build/about/faq (consultado 2026-12-27; tier 3: official site)
4. Release Model - Bazel Documentation. Bazel Documentation. https://bazel.build/release (consultado 2026-12-27; tier 3: official site)
5. bazelbuild/bazel repository. GitHub. https://github.com/bazelbuild/bazel (consultado 2026-12-27; tier 3: official site)
6. GitHub REST API metadata: bazelbuild/bazel. GitHub API. https://api.github.com/repos/bazelbuild/bazel (consultado 2026-12-27; tier 3: official site)
7. Project Skymetal: Incrementally Porting Bazel from Java to Rust (Issue #32824). GitHub (bazelbuild/bazel). publicado 2026-11-19. https://github.com/bazelbuild/bazel/issues/32824 (consultado 2026-12-27; tier 3: official site)
8. BazelCon 2026 Mega-Recap: Scale in the Age of AI, Building the Future of Developer Experience, and Unlimited Coffee. EngFlow Blog. publicado 2026-10-20. https://blog.engflow.com/2026/10/20/bazelcon-2026-mega-recap-scale-in-the-age-of-ai-building-the-future-of-developer-experience-and-unlimited-coffee/ (consultado 2026-12-27; tier 3: official site)
9. BazelCon 2026 recap. Blog System/5 (Julio Merino). publicado 2026-10-21. https://blogsystem5.substack.com/p/bazelcon-2026-recap (consultado 2026-12-27; tier 3: official site)

## Citar esta página

Mimirwiki. "Bazel." Versión 3119bc1d, 2026-12-27. https://mimirwiki.com/es/wiki/bazel
---

Canonical page: [https://mimirwiki.com/es/wiki/bazel](https://mimirwiki.com/es/wiki/bazel)
