---
title: "Dither (lenguaje de programación)"
subtitle: "Lenguaje para dibujo y sonido en CPU y GPU"
canonical_url: https://mimirwiki.com/es/wiki/dither-lang
language: es
page_class: entity
revision_sha256: 21eba16e6307ca55f149122673b28b43af7d4ba5d51f58d861df4b740fd7abd4
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/dither-lang.md
  txt: https://mimirwiki.com/es/wiki/dither-lang.txt
  json: https://mimirwiki.com/es/wiki/dither-lang.json
  jsonld: https://mimirwiki.com/es/wiki/dither-lang.jsonld
translations:
  en: https://mimirwiki.com/wiki/dither-lang
  ko: https://mimirwiki.com/ko/wiki/dither-lang
  ja: https://mimirwiki.com/ja/wiki/dither-lang
  zh: https://mimirwiki.com/zh/wiki/dither-lang
  de: https://mimirwiki.com/de/wiki/dither-lang
  fr: https://mimirwiki.com/fr/wiki/dither-lang
  pt: https://mimirwiki.com/pt/wiki/dither-lang
  ru: https://mimirwiki.com/ru/wiki/dither-lang
  it: https://mimirwiki.com/it/wiki/dither-lang
  hi: https://mimirwiki.com/hi/wiki/dither-lang
  ar: https://mimirwiki.com/ar/wiki/dither-lang
---

> Canonical page: [https://mimirwiki.com/es/wiki/dither-lang](https://mimirwiki.com/es/wiki/dither-lang)

# Dither (lenguaje de programación)

> Dither es un lenguaje de programación creado por Lingdong Huang en el MIT Media Lab para hacer programas de gráficos y sonido que se ejecutan tanto en CPU como en GPU. Los programadores pueden ejecutar el mismo código directamente en modo interpretado o convertirlo a C o JavaScript al terminar. Dither compila el código directamente en sombreadores (shaders), que son pequeños programas ejecutados en una tarjeta gráfica, y es compatible con Windows, macOS, Linux y navegadores web. Cualquier persona puede probar Dither sin instalarlo mediante un editor en línea para navegador, y el desarrollador indica que Dither sigue en desarrollo activo con partes incompletas.

Dither es un lenguaje de programación diseñado para la programación creativa, es decir, escribir programas que dibujan imágenes y generan sonido. Lingdong Huang, del grupo Future Sketches en el MIT Media Lab, desarrolla Dither desde 2025. Los programadores pueden ejecutar código de Dither directamente sin compilar o convertirlo a C, JavaScript o sombreadores (shaders) de tarjeta gráfica.

**También conocido como:** dither-lang, lenguaje Dither, LingDong Dither

## Datos clave

- **Creador:** Lingdong Huang (MIT Media Lab, grupo Future Sketches) [7]
- **Primera versión binaria:** v0.0.1 (11 de agosto de 2025) [3]
- **Última versión:** v0.0.4 (5 de octubre de 2026) (al 2026-12-30) [3]
- **Plataformas compatibles:** Windows, macOS, Linux y navegadores web [2]
- **Destinos de ejecución:** Máquina virtual de Dither, C, JavaScript/HTML y sombreadores de GPU [2]
- **Estado de desarrollo:** En desarrollo activo; algunos componentes no funcionan por completo (al 2026-12-30) [2]

## Datos básicos

- **Nombre:** Dither (dither-lang) [2]
- **Desarrollador:** Lingdong Huang [1]
- **Grupo de investigación:** Grupo Future Sketches, MIT Media Lab [7]
- **Propósito:** Programación creativa para gráficos visuales y sonido [1]
- **Primera versión binaria:** v0.0.1 (11 de agosto de 2025) [3]
- **Última versión:** v0.0.4 (5 de octubre de 2026) (al 2026-12-30) [3]
- **Extensión de archivo:** .dh [2]
- **Modos de ejecución:** Interpretado (Dither VM) y compilado (C, JavaScript) [2]
- **Soporte de GPU:** Compila código de Dither directamente a sombreadores (shaders) [2]
- **Plataformas:** Windows, macOS, Linux y navegadores web [2]
- **Herramientas en navegador:** Editor de texto en línea y editor basado en bloques [1]
- **Licencia del repositorio:** Ninguna indicada en GitHub (al 2026-12-30) [2]

## Qué es Dither

Dither es un lenguaje de programación creado para la programación creativa (creative coding), lo que significa crear arte visual, gráficos interactivos y sonido mediante código.[1][2] Lingdong Huang desarrolla Dither como estudiante de primer año de maestría en el grupo Future Sketches del MIT Media Lab.[1][7] Huang obtuvo una licenciatura en ciencias de la computación y arte por la Universidad Carnegie Mellon (Carnegie Mellon University) en 2019.[7]

El grupo Future Sketches estudia el software como un material para el arte y el diseño, y construye herramientas para la programación creativa.[8] Según el sitio web de Dither, los programadores pueden ejecutar código de Dither de inmediato sin un paso de compilación, o convertir el código terminado a C o JavaScript.[1][2] Los programadores también pueden escribir sombreadores (shaders), que son pequeños programas que se ejecutan en una tarjeta gráfica (GPU), en el mismo lenguaje.[1][2]

El sitio web oficial de Dither afirma que la sintaxis resulta familiar para quienes provienen de lenguajes similares a C.[1] El sitio presenta Dither con el ejemplo de salida de una línea `io.println("hello world from dither!")`.[1]

## Características de Dither

La documentación de Dither enumera cinco decisiones principales de diseño del lenguaje tomadas por su creador.[1][2]

- **Opción interpretada o compilada:** Los programadores pueden ejecutar código directamente en modo interpretado mientras editan y luego traducirlo a C o JavaScript al terminar.[2]
- **Inferencia de tipos:** Dither detecta automáticamente el tipo de datos de cada variable, por lo que los programadores no tienen que escribir etiquetas de tipo en cada una.[1][2]
- **Matemática integrada de vectores y matrices:** Las operaciones con vectores y matrices (cuadrículas numéricas usadas para posiciones en 2D y 3D) están integradas en la sintaxis.[1][2]
- **Bibliotecas de píxeles y sonido:** Las bibliotecas estándar se centran en mostrar píxeles en una pantalla y enviar audio a los altavoces.[1][2]
- **Editores en el navegador:** El sitio oficial ofrece un editor de código en línea y un editor al estilo de Scratch donde los usuarios arrastran y conectan bloques.[1]

A nivel interno, Dither convierte primero el código fuente en una representación intermedia de nivel inferior.[2] Luego, Dither traduce ese código intermedio a C o JavaScript, o lo ejecuta directamente dentro de la máquina virtual de Dither (un programa que ejecuta el código paso a paso).[2]

## Cómo ejecutar Dither

Los usuarios pueden probar Dither sin instalar software abriendo el editor de código en línea o el editor de bloques en el sitio web oficial de Dither.[1][2] Para uso local, el creador distribuye herramientas de línea de comandos para macOS, Windows y Linux, además de una aplicación de escritorio para macOS llamada `DitherIDE`.[3]

La siguiente tabla enumera las cuatro opciones principales de línea de comandos documentadas en el repositorio de Dither.[2]

| Comando | Qué hace |
| --- | --- |
| `dither -x file.dh` | Se ejecuta directamente en modo interpretado en la máquina virtual de Dither |
| `dither -xvt c file.dh` | Traduce a C y ejecuta (requiere un compilador de C como GCC, Clang o MSVC) |
| `dither -xvt html file.dh` | Traduce a JavaScript e inicia un servidor local para ejecutarse en un navegador web |
| `dither -i` | Abre una consola interactiva para ingresar código línea por línea |

Compilar Dither desde el código fuente requiere un compilador de C/C++ (GCC, Clang o MSVC) y Node.js versión 18 o superior, según la guía de desarrollo del repositorio.[4] Ejecutar aplicaciones gráficas locales desde el código fuente también requiere compilar un motor de ventanas (windowing backend) de la plataforma, como Cocoa en macOS o X11/GLX en Linux.[4]

## Gráficos y sonido en Dither

Dither vincula funciones de hardware como gráficos y audio con las interfaces de programación nativas de cada sistema operativo, manteniendo al mismo tiempo una interfaz uniforme en Dither.[2] El sitio web oficial muestra cuatro módulos creativos principales: dibujo 2D (`std/drw`), salida directa de audio (`std/snd`), renderizado 3D acelerado por GPU (`std/rdr`) y sombreadores de fragmentos (fragment shaders) en GPU (`std/frag`).[1] El sitio web señala que su módulo de dibujo 2D utiliza comandos similares a los de Processing, otra herramienta creada para la programación visual.[1]

El repositorio de Dither incluye archivos `.dh` de muestra en su carpeta `examples` que abarcan dibujo interactivo (`mousepaint.dh`), sonido (`piano.dh`), iluminación (`light2d.dh`) y tramado digital (`odither.dh`, del inglés dithering).[5] El creador Lingdong Huang también mantiene un repositorio separado en GitHub llamado `dither-sketches` que contiene escenas en 3D, juegos y paisajes generativos escritos en Dither.[2][6]

## Estado de desarrollo y versiones de Dither

Lingdong Huang indica al inicio del archivo README de Dither que el lenguaje se encuentra en desarrollo activo y que algunos componentes aún no funcionan por completo.[2] La página de lanzamientos en GitHub registra cuatro versiones binarias entre agosto de 2025 y octubre de 2026.[3]

- **v0.0.1 (11 de agosto de 2025):** Primera versión experimental de línea de comandos para macOS, Windows y Linux.[3]
- **v0.0.2 (13 de noviembre de 2025):** Añadió la consola interactiva `-i`, renombró las bibliotecas estándar y amplió las macros.[3]
- **v0.0.3 (3 de abril de 2026):** Introdujo un paquete experimental de 8 MB con un IDE de escritorio para macOS y herramientas de línea de comandos.[3]
- **v0.0.4 (5 de octubre de 2026):** Última versión binaria al 30 de diciembre de 2026, que incluye herramientas CLI para macOS, Windows y Linux, así como `DitherIDE` para macOS.[3]

Al 30 de diciembre de 2026, el repositorio de GitHub de Dither no indica ninguna licencia de software.[2]

## Preguntas frecuentes

### ¿Qué es Dither?

Dither es un lenguaje de programación creado para la programación creativa que permite a los usuarios escribir programas para dibujar imágenes y producir sonido. Admite la ejecución directa de código en modo interpretado, la compilación a C o JavaScript y la compilación de código en sombreadores (shaders) de GPU. [1][2]

### ¿Quién creó Dither?

Lingdong Huang creó Dither como estudiante de primer año de maestría en el grupo Future Sketches del MIT Media Lab. Huang se graduó de la Universidad Carnegie Mellon (Carnegie Mellon University) en 2019 con un título en ciencias de la computación y arte. [1][7][8]

### ¿Cómo puedo probar Dither sin instalarlo?

Cualquier persona puede probar Dither en un navegador web usando el editor en línea (Online Editor) o el editor de bloques al estilo de Scratch (Blocks Editor) en el sitio web oficial de Dither. Los usuarios pueden editar programas de muestra y ejecutarlos directamente en la página sin descargar archivos. [1][2]

### ¿Puede Dither ejecutarse en la GPU?

Sí, Dither compila el código escrito en Dither directamente en sombreadores (shaders), que son pequeños programas que se ejecutan en una tarjeta gráfica (GPU). El sitio web oficial también muestra renderizado 3D acelerado por GPU junto con sombreadores de fragmentos. [1][2]

### ¿Con qué sistemas es compatible Dither?

Dither y sus bibliotecas estándar se ejecutan en Windows, macOS, Linux y navegadores web. La versión v0.0.4 del 5 de octubre de 2026 ofrece ejecutables binarios de línea de comandos para Windows, macOS y Linux, así como la aplicación de escritorio DitherIDE para macOS. [2][3]

### ¿Está terminado Dither?

No, el desarrollador indica en la página de GitHub de Dither que el lenguaje está en desarrollo activo y todavía tiene componentes que no funcionan por completo. Al 30 de diciembre de 2026, la última versión es la v0.0.4 del 5 de octubre de 2026. [2][3]

## Frases citables

- Dither es un lenguaje de programación para programación creativa desarrollado por Lingdong Huang en el grupo Future Sketches del MIT Media Lab. [1][7]
- Dither traduce el código fuente a una forma intermedia que puede ejecutarse directamente en la máquina virtual de Dither o compilarse a C o JavaScript. [2]
- Dither compila código de Dither directamente en sombreadores (shaders) de tarjeta gráfica y se ejecuta con sus bibliotecas estándar en Windows, macOS, Linux y navegadores web. [1][2]
- Dither incluye inferencia automática de tipos, operaciones integradas de vectores y matrices, bibliotecas de píxeles y audio, y editores de texto y de bloques basados en navegador. [1][2]
- La primera versión binaria de Dither, v0.0.1, se publicó el 11 de agosto de 2025, y la última versión, v0.0.4, apareció el 5 de octubre de 2026. [3]
- Compilar Dither desde el código fuente requiere un compilador de C/C++ (GCC, Clang o MSVC) y Node.js v18 o superior. [4]
- El desarrollador de Dither indica que el lenguaje está en desarrollo activo con componentes incompletos, y el repositorio de GitHub no indica ninguna licencia al 30 de diciembre de 2026. [2]

## Cronología

- 2025-08-11: Lingdong Huang publica v0.0.1, la primera versión binaria experimental de línea de comandos de Dither. [3]
- 2025-11-13: Dither v0.0.2 añade la consola interactiva -i y bibliotecas estándar actualizadas. [3]
- 2026-04-03: Dither v0.0.3 introduce un paquete experimental con un IDE de escritorio para macOS y CLI. [3]
- 2026-10-05: Dither v0.0.4 ofrece ejecutables binarios de línea de comandos para macOS, Windows y Linux junto con DitherIDE para macOS. [3]

## Fuentes

1. Dither: a programming language for creative coding. Lingdong Huang. https://dither-lang.netlify.app/ (consultado 2026-12-30; tier 3: official site)
2. LingDong-/dither-lang: A New Language for Creative Coding. GitHub. publicado 2026-12-29. https://github.com/LingDong-/dither-lang (consultado 2026-12-30; tier 3: official site)
3. Releases · LingDong-/dither-lang. GitHub. publicado 2026-10-05. https://github.com/LingDong-/dither-lang/releases (consultado 2026-12-30; tier 3: official site)
4. dither-lang/DEVELOPMENT.md. GitHub. https://github.com/LingDong-/dither-lang/blob/main/DEVELOPMENT.md (consultado 2026-12-30; tier 3: official site)
5. dither-lang/examples. GitHub. https://github.com/LingDong-/dither-lang/tree/main/examples (consultado 2026-12-30; tier 3: official site)
6. LingDong-/dither-sketches: Sketches in the Dither Programming Language. GitHub. https://github.com/LingDong-/dither-sketches (consultado 2026-12-30; tier 3: official site)
7. Overview, Lingdong Huang. MIT Media Lab. https://www.media.mit.edu/people/lingdong/overview/ (consultado 2026-12-30; tier 2: academic or news)
8. Overview, Future Sketches. MIT Media Lab. https://www.media.mit.edu/groups/future-sketches/overview/ (consultado 2026-12-30; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Dither (lenguaje de programación)." Versión 21eba16e, 2026-12-30. https://mimirwiki.com/es/wiki/dither-lang
---

Canonical page: [https://mimirwiki.com/es/wiki/dither-lang](https://mimirwiki.com/es/wiki/dither-lang)
