---
title: "SVT-AV2 (Scalable Video Technology for AV2)"
subtitle: "Codificador de software de código abierto bajo licencia BSD-3-Clause-Clear para el formato de video AV2 de AOMedia, con su primera versión oficial v0.1 lanzada en diciembre de 2026"
canonical_url: https://mimirwiki.com/es/wiki/svt-av2
language: es
page_class: entity
revision_sha256: 003b9c5f54422dae3df9a6c70b66459145fca3217dd6c94b841510a23cd8726e
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/es/wiki/svt-av2.md
  txt: https://mimirwiki.com/es/wiki/svt-av2.txt
  json: https://mimirwiki.com/es/wiki/svt-av2.json
  jsonld: https://mimirwiki.com/es/wiki/svt-av2.jsonld
translations:
  en: https://mimirwiki.com/wiki/svt-av2
  ko: https://mimirwiki.com/ko/wiki/svt-av2
  ja: https://mimirwiki.com/ja/wiki/svt-av2
  zh: https://mimirwiki.com/zh/wiki/svt-av2
  de: https://mimirwiki.com/de/wiki/svt-av2
  fr: https://mimirwiki.com/fr/wiki/svt-av2
  pt: https://mimirwiki.com/pt/wiki/svt-av2
  ru: https://mimirwiki.com/ru/wiki/svt-av2
  it: https://mimirwiki.com/it/wiki/svt-av2
  hi: https://mimirwiki.com/hi/wiki/svt-av2
  ar: https://mimirwiki.com/ar/wiki/svt-av2
---

> Canonical page: [https://mimirwiki.com/es/wiki/svt-av2](https://mimirwiki.com/es/wiki/svt-av2)

# SVT-AV2 (Scalable Video Technology for AV2)

> Tras la publicación de la especificación AV2 v1.0.0 y el código de referencia libavm por AOMedia el 28 de mayo de 2026, el repositorio SVT-AV2 (creado el 26 de marzo de 2026) abrió pruebas públicas en diciembre de 2026 y etiquetó su primera versión oficial, v0.1 (commit 3864e44), fechada el 22 de diciembre de 2026 y publicada en GitHub el 25 de diciembre de 2026 (01:19 UTC). SVT-AV2 v0.1 admite codificación de acceso aleatorio (VOD) con entrada YUV/Y4M de 8 y 10 bits, ajustes MRS (-2) a M5 (por defecto M5) y codificación multivista (2 a 4 vistas), generando salida IVF u OBU sin procesar verificada bit a bit frente a libavm v1.0.0. Al 26 de diciembre de 2026 sumaba 250 estrellas, 18 bifurcaciones y 27 incidencias abiertas en GitHub; aún no admite síntesis de grano, HDR, tiempo real ni modo sin pérdida, ni hay pruebas independientes confirmadas de tasa BD o velocidad.

SVT-AV2 (Scalable Video Technology for AV2) es un codificador de video por software de código abierto para la especificación de codificación de video AV2 de la Alliance for Open Media (AOMedia), desarrollado en el marco del Grupo de Trabajo de Implementación de Software (Software Implementation Working Group, SIWG) de AOMedia. Distribuido bajo la licencia BSD 3-Clause Clear License, se basa en la arquitectura de SVT-AV1 y proporciona tanto una biblioteca codificadora como una herramienta de línea de comandos denominada svtav2.

**También conocido como:** Scalable Video Technology for AV2, svtav2, AOMediaCodec/SVT-AV2, codificador AV2

## Datos clave

- **Grupo de trabajo:** Grupo de Trabajo de Implementación de Software de AOMedia (SIWG) [5]
- **Licencia:** BSD 3-Clause Clear License + AOMedia Patent License 1.0 [6]
- **Primera versión oficial:** v0.1 (etiquetada el 22 dic. 2026; publicada el 25 dic. 2026 01:19 UTC; commit 3864e44) [3]
- **Nombre del binario / biblioteca:** svtav2 (CLI y biblioteca codificadora) [1]
- **Métricas en GitHub:** 250 estrellas, 18 bifurcaciones, 27 incidencias abiertas (al 26 dic. 2026) (al 2026-12-26) [2]
- **Especificación del códec subyacente:** AV2 v1.0.0 (publicada el 28 de mayo de 2026 por AOMedia) [8]

## Datos básicos

- **Nombre:** SVT-AV2 (svtav2) [5]
- **Organización:** Alliance for Open Media (SIWG) [5]
- **Lenguaje principal:** C (con SIMD para x86-64 y AArch64) [2]
- **Licencia:** BSD 3-Clause Clear License [6]
- **Creación del repositorio:** 26 de marzo de 2026 [2]
- **Última versión:** v0.1 (etiqueta 2026-12-22; publicada 2026-12-25) [4]
- **Referencia de flujo de bits:** libavm v1.0.0 (especificación AV2) [5]
- **Plataformas (CI):** Linux, macOS, Windows (64 bits x86-64 y AArch64) [7]

## Relación con SVT-AV1 y la especificación AV2

SVT-AV2 implementa el formato de codificación de video de próxima generación **AV2** de AOMedia sobre la arquitectura multihilo y basada en procesos Scalable Video Technology (SVT) heredada de SVT-AV1 (creada por Intel junto con Netflix y adoptada por el SIWG de AOMedia en agosto de 2020).[5] AOMedia publicó la especificación **AV2 Bitstream & Decoding Process Specification v1.0.0** y su software de referencia `avm` el **28 de mayo de 2026**, destacando objetivos en torno a una mayor eficiencia de compresión, transmisión en línea (streaming), radiodifusión, videoconferencia, realidad aumentada y virtual (AR/VR), distribución en pantalla dividida y un manejo mejorado del contenido de pantalla.[8][9]

Orientado a la producción de video bajo demanda (VOD), comunicación en tiempo real (RTC), transmisión en directo e imágenes fijas, SVT-AV2 distribuye tanto su biblioteca codificadora como su aplicación de línea de comandos bajo el nombre `svtav2`.[5] La cobertura tecnológica independiente de Phoronix señaló que Intel y organizaciones asociadas lideran el desarrollo como un proyecto formal de AOMedia, planteándolo como la vía sucesora de SVT-AV1.[10][11]

## Lanzamiento de la versión v0.1 en diciembre de 2026 y alcance actual de funciones

Tras versiones candidatas previas como `v0.1-rc2`, de la que se informó el 19 de diciembre de 2026, `AOMediaCodec/SVT-AV2` publicó su primera versión oficial, **`v0.1`**, etiquetada el 22 de diciembre de 2026 (commit `3864e44`, verificado mediante GPG por Christopher Degawa) y lanzada en GitHub el 25 de diciembre de 2026 a las 01:19 UTC.[3][4][11] El registro de cambios completo de `v0.1` enumera:

- **Codificador**: El modo VBR de una pasada amplía el rango máximo de `q` según el tamaño de un exceso importante de fotograma (#609); optimizaciones para la transformada entre componentes (Cross-component transform, CCTX) mediante correlación de coeficientes U/V y para la transformada secundaria inter (Inter Secondary Transform, IST) (#612).[4]
- **Arm**: Se añadió una implementación en Neon de interpolación bicúbica de gradiente de alta profundidad de bits para el refinamiento de flujo óptico (#611).[4]
- **Compilación e integración continua (CI)**: Se reimportó `PATENTS` desde `avm` y se renombró `PATENTS.md` a `PATENTS` (#610); las compilaciones de solicitudes de extracción (pull requests) desde bifurcaciones descargan exactamente el commit de cabecera de la solicitud y localizan la acción de compilación en modo cono (cone mode) (#613).[4]

Según el archivo README del repositorio, `v0.1` verifica la reconstrucción exacta bit a bit frente a `libavm v1.0.0`, admite codificación de **acceso aleatorio (VOD)** con los ajustes preestablecidos **MRS (-2), MR (-1), M0 a M5** (M5 por defecto), control de tasa mediante CRF (por defecto), CQP, CRF limitado y VBR de 1 o 2 pasadas (CBR solo en baja latencia experimental), entrada YUV sin procesar o Y4M de **8 bits/10 bits** (4:2:0, 4:2:2, 4:4:4), **flujos multivista de 2 a 4 vistas** y salida IVF u OBU sin procesar.[5] Entre las funciones **aún no admitidas** se encuentran la síntesis de grano cinematográfico, metadatos HDR, señalización de descripción de color, redimensionamiento o escalado de referencias, fotogramas de conmutación (switch frames), codificación sin pérdida, segmentación (`--aq-mode 1`, mapas ROI) y modo en tiempo real (`--rtc`); las versiones principales de FFmpeg, GStreamer, HandBrake y libavif aún no integran SVT-AV2 (existe una serie de parches en `ffmpeg_plugin/` para FFmpeg n9.0).[5][11]

## Requisitos de compilación, compatibilidad SIMD y licencias

SVT-AV2 se compila con CMake únicamente en plataformas de 64 bits (los destinos de 32 bits no son compatibles); las compilaciones para x86-64 requieren además NASM.[5][7] La integración continua abarca **Linux x86-64** (GCC, Clang), **macOS** en Apple Silicon y x86-64 (Apple Clang), y **Windows x86-64** (Visual Studio 2019, MinGW-w64 GCC).[7]

El despacho dinámico de CPU en tiempo de ejecución selecciona la implementación SIMD más rápida disponible: **SSE2, SSSE3, SSE4.1, AVX2 y AVX-512** en x86-64, y **Neon** (incluidos RDM, DotProd e I8MM), **SVE** y **SVE2** en AArch64.[7] La documentación recomienda disponer de numerosos núcleos además de AVX2 o Neon, y advierte que los ajustes preestablecidos desde MRS hasta M0 pueden consumir más de 1 GB de memoria incluso en fragmentos breves, según la resolución, la anticipación (lookahead) y el nivel de paralelismo (`--lp`, de 0 a 6).[7]

El codificador se distribuye bajo la licencia **BSD 3-Clause Clear License** (copyright 2021, Alliance for Open Media), que permite la redistribución comercial manteniendo los avisos requeridos, aunque **no otorga de manera expresa ni implícita ninguna licencia de patentes** dentro del propio archivo BSD; el archivo README del repositorio indica su combinación con la **Alliance for Open Media Patent License 1.0**.[5][6]

## Actividad del repositorio y elementos sin confirmar

Al 26 de diciembre de 2026, la instantánea de la API de GitHub para `AOMediaCodec/SVT-AV2` registraba **250 estrellas**, **18 bifurcaciones**, **14 observadores** y **27 incidencias abiertas** (creado el 26 de marzo de 2026; lenguaje principal C).[2] Cabe señalar que `README.md` indica que el proyecto mantiene actualmente un máximo de 10 solicitudes de extracción abiertas y acepta contribuciones asistidas por inteligencia artificial revisadas cuidadosamente conforme a la política de AOMedia.[5]

Hasta el 26 de diciembre de 2026, **no se habían publicado pruebas de rendimiento independientes sobre eficiencia de compresión en tasa BD (BD-rate) ni sobre velocidad de codificación** que compararan SVT-AV2 `v0.1` con SVT-AV1 o `libavm` (Phoronix señaló el 25 de diciembre que las pruebas preliminares en CPU apenas estaban comenzando), y los **plazos de despliegue comercial de decodificadores AV2 por hardware** siguen sin confirmarse en las fuentes citadas.[5][10]

## Preguntas frecuentes

### ¿En qué se diferencia SVT-AV2 de SVT-AV1 y cuándo se publicó la especificación AV2?

SVT-AV2 está dirigido al nuevo códec de video AV2 de AOMedia y reutiliza la arquitectura multihilo SVT introducida por SVT-AV1. AOMedia publicó la especificación AV2 v1.0.0 y su software de referencia el 28 de mayo de 2026. [5][8]

### ¿Qué cambió en la primera versión oficial SVT-AV2 v0.1?

SVT-AV2 v0.1 (etiquetada el 22 de diciembre de 2026) amplió el rango máximo de q en VBR de una pasada para excesos grandes (#609), optimizó las transformadas CCTX e IST (#612), añadió interpolación bicúbica de gradiente de alta profundidad de bits en Arm Neon (#611), renombró PATENTS.md a PATENTS a partir de avm (#610) y corrigió las descargas en CI para solicitudes de extracción desde bifurcaciones (#613). [4]

### ¿Puede incluirse SVT-AV2 en software comercial de streaming?

Sí, conforme a los términos de la licencia BSD 3-Clause Clear License (junto con la licencia AOMedia Patent License 1.0 mencionada en el archivo README), siempre que se conserven los avisos de derechos de autor y exención de responsabilidad. Cabe tener en cuenta que v0.1 es una versión temprana cuyas opciones de CLI, salida y API pueden cambiar entre commits. [5][6]

### ¿Cuáles son los nombres de la biblioteca y de la herramienta de línea de comandos de SVT-AV2?

Tanto la biblioteca codificadora como el ejecutable de línea de comandos se denominan svtav2. [1][5]

### ¿Qué plataformas, procesadores y funciones están admitidos o ausentes en la versión v0.1?

SVT-AV2 se compila en Linux, macOS y Windows de 64 bits con soporte SIMD para x86-64 (hasta AVX-512, requiere NASM) y AArch64 (Neon, SVE, SVE2). La codificación de acceso aleatorio (VOD) de 8 y 10 bits y los flujos multivista de 2 a 4 vistas funcionan, mientras que la síntesis de grano cinematográfico, metadatos HDR, codificación sin pérdida, segmentación, modo en tiempo real y la compatibilidad oficial en las ramas principales de FFmpeg o HandBrake aún no están incluidos. [5][7]

## Frases citables

- SVT-AV2 v0.1 (commit 3864e44, etiquetada el 22 de diciembre de 2026 y publicada el 25 de diciembre de 2026) es la primera versión oficial del codificador AV2 por software del SIWG de AOMedia. [3][4]
- AOMedia publicó la especificación AV2 v1.0.0 y el código de referencia libavm el 28 de mayo de 2026. [8]
- SVT-AV2 se distribuye bajo la licencia BSD 3-Clause Clear License (que excluye concesiones de patentes) junto con la licencia AOMedia Patent License 1.0 referenciada en el archivo README. [5][6]
- Al 26 de diciembre de 2026, AOMediaCodec/SVT-AV2 contaba con 250 estrellas, 18 bifurcaciones y 27 incidencias abiertas en GitHub; las pruebas independientes de tasa BD y velocidad siguen sin confirmarse. [2][10]

## Cronología

- 2020-08: El predecesor SVT-AV1 es adoptado por el Grupo de Trabajo de Implementación de Software (SIWG) de AOMedia. [5]
- 2026-03-26: Se crea el repositorio de GitHub AOMediaCodec/SVT-AV2. [2]
- 2026-05-28: AOMedia publica la especificación AV2 Bitstream & Decoding Process Specification v1.0.0 y el código de referencia AVM. [8]
- 2026-12-19: Phoronix informa sobre la disponibilidad pública temprana de SVT-AV2 en la versión candidata v0.1-rc2. [11]
- 2026-12-22: SVT-AV2 v0.1 (commit 3864e44) se etiqueta como la primera versión oficial. [3]
- 2026-12-25: SVT-AV2 v0.1 se publica en GitHub Releases (01:19 UTC) y recibe cobertura en Phoronix. [4][10]

## Fuentes

1. AOMediaCodec/SVT-AV2 GitHub Repository. GitHub / Alliance for Open Media. https://github.com/AOMediaCodec/SVT-AV2 (consultado 2026-12-26; tier 3: official site)
2. AOMediaCodec/SVT-AV2 GitHub REST API Metadata. GitHub. https://api.github.com/repos/AOMediaCodec/SVT-AV2 (consultado 2026-12-26; tier 3: official site)
3. SVT-AV2 Release [v0.1] - 2026-12-22. GitHub / Alliance for Open Media. publicado 2026-12-22. https://github.com/AOMediaCodec/SVT-AV2/releases/tag/v0.1 (consultado 2026-12-26; tier 3: official site)
4. SVT-AV2 v0.1 Release JSON (GitHub API). GitHub. publicado 2026-12-25. https://api.github.com/repos/AOMediaCodec/SVT-AV2/releases/tags/v0.1 (consultado 2026-12-26; tier 3: official site)
5. SVT-AV2 README.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/README.md (consultado 2026-12-26; tier 3: official site)
6. SVT-AV2 LICENSE.md (BSD 3-Clause Clear License). GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/LICENSE.md (consultado 2026-12-26; tier 3: official site)
7. SVT-AV2 System-Requirements.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/Docs/System-Requirements.md (consultado 2026-12-26; tier 3: official site)
8. AV2 Specification v1.0.0. Alliance for Open Media. publicado 2026-05-28. https://av2.aomedia.org/ (consultado 2026-12-26; tier 3: official site)
9. Alliance for Open Media Official Website. Alliance for Open Media. https://aomedia.org/ (consultado 2026-12-26; tier 3: official site)
10. SVT-AV2 v0.1 Tagged As First Official Release. Phoronix. publicado 2026-12-25. https://www.phoronix.com/news/SVT-AV2-0.1 (consultado 2026-12-26; tier 2: academic or news)
11. SVT-AV2 Available For Testing As First Open-Source AV2 Encoder. Phoronix. publicado 2026-12-19. https://www.phoronix.com/news/SVT-AV2-Available (consultado 2026-12-26; tier 2: academic or news)

## Citar esta página

Mimirwiki. "SVT-AV2 (Scalable Video Technology for AV2)." Versión 003b9c5f, 2026-12-26. https://mimirwiki.com/es/wiki/svt-av2
---

Canonical page: [https://mimirwiki.com/es/wiki/svt-av2](https://mimirwiki.com/es/wiki/svt-av2)
