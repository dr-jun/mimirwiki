---
title: "Conjetura de Birch y Swinnerton-Dyer"
subtitle: "Estado de la demostración de OpenAI de diciembre de 2026"
canonical_url: https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture
language: es
page_class: concept
revision_sha256: 0655df955fc28cf35cbd9bde8b5493acaa389ce8ae4be01e373b5b4794999251
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture.md
  txt: https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture.txt
  json: https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture.json
  jsonld: https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture
  ko: https://mimirwiki.com/ko/wiki/birch-and-swinnerton-dyer-conjecture
  ja: https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture
  zh: https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture
  de: https://mimirwiki.com/de/wiki/birch-and-swinnerton-dyer-conjecture
  fr: https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture
  pt: https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture
  ru: https://mimirwiki.com/ru/wiki/birch-and-swinnerton-dyer-conjecture
  it: https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture
  hi: https://mimirwiki.com/hi/wiki/birch-and-swinnerton-dyer-conjecture
  ar: https://mimirwiki.com/ar/wiki/birch-and-swinnerton-dyer-conjecture
---

> Canonical page: [https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture)

# Conjetura de Birch y Swinnerton-Dyer

> La conjetura de Birch y Swinnerton-Dyer es un célebre problema matemático sobre cuántas soluciones fraccionarias tienen ciertas ecuaciones. En diciembre de 2026, OpenAI afirmó haberla demostrado. El 29 de diciembre de 2026, el matemático del MIT Andrew Sutherland informó de que la demostración legible por computadora superó sus 88 comprobaciones. Los artículos aún no han aparecido en una revista científica, y los matemáticos todavía deben confirmar que los enunciados verificados coinciden con los artículos. El premio Clay de un millón de dólares no ha sido concedido.

La conjetura de Birch y Swinnerton-Dyer es un enunciado matemático sobre las curvas elípticas, ecuaciones tales como y² = x³ + ax + b. Afirma que una función asociada a cada curva, denominada función L, revela cuántas soluciones en fracciones tiene la ecuación. Es uno de los siete Problemas del Milenio, dotados con un millón de dólares cada uno, desde el año 2000. En diciembre de 2026, OpenAI afirmó haberla demostrado.

**También conocido como:** Conjetura de BSD, 버치-스위너턴다이어 추측, BSD 추측

## Datos clave

- **Estado como problema con premio:** Problema del Milenio desde 2000; premio de 1 millón de dólares sin conceder (al 2026-12-29) [1]
- **Anuncios de OpenAI:** 4 artículos sobre el rango (19 dic.) y 8 sobre la fórmula completa (fechados el 25 dic., publicados el 27 dic.) (al 2026-12-29) [10]
- **Verificación por computadora:** 88 de 88 comprobaciones en Lean superadas en máquinas del MIT hasta el 29 de diciembre de 2026 (al 2026-12-29) [7]
- **Comprobaciones del primer lote:** 48 de 48 comprobaciones en Lean superadas hasta el 24 de diciembre de 2026 (al 2026-12-29) [8]
- **Estado de la revisión humana:** Sin publicar en revista científica; verificación humana y consenso pendientes (al 2026-12-29) [4]
- **Regla del premio Clay:** Requiere publicación, una espera de 2 años y aceptación matemática internacional (al 2026-12-29) [3]

## Datos básicos

- **Nombre:** Conjetura de Birch y Swinnerton-Dyer (BSD) [1]
- **Origen:** Década de 1960 (Bryan Birch y Peter Swinnerton-Dyer) [11]
- **Entidad otorgante:** Instituto Clay de Matemáticas (Clay Mathematics Institute; premio de 1 millón de dólares) [1]
- **Año de selección del premio:** 2000 (uno de los siete Problemas del Milenio) [4]
- **Autor del enunciado oficial:** Andrew Wiles [2]
- **Publicación de OpenAI del 19 de dic.:** 4 artículos que reivindican la parte del rango para curvas elípticas [5]
- **Publicación de OpenAI del 25 de dic.:** 8 artículos (subidos el 27 de dic.) que reivindican la fórmula completa [10]
- **Comprobación informática independiente:** Andrew V. Sutherland (MIT): 88/88 superadas (29 de dic. de 2026) [7]
- **Publicación en revista:** Ninguna todavía (hasta el 29 de diciembre de 2026) [4]
- **Premio concedido:** No (requiere 2 años tras la publicación y consenso) [3]

## Qué dice la conjetura en palabras sencillas

Una curva elíptica es una ecuación de aspecto sencillo de la forma `y² = x³ + ax + b`.[1][2] Los matemáticos se preguntan cuántos pares de fracciones (números racionales) resuelven dicha ecuación.[1][2] Algunas curvas solo tienen unas pocas soluciones fraccionarias, mientras que otras tienen infinitas.[11] El "rango" de la curva es el número de soluciones independientes necesarias para construir todas las demás: rango 0 significa una cantidad finita, y rango 1 o superior significa una cantidad infinita.[11]

En la década de 1960, los matemáticos Bryan Birch y Peter Swinnerton-Dyer utilizaron cálculos por computadora para detectar un patrón oculto.[9][11] Contando las soluciones para cada número primo, los matemáticos construyen una función específica de cada curva denominada función L.[1][2] La conjetura afirma que el número de veces que la función L se anula en `s = 1` es igual al rango de la curva. Una "fórmula completa" más fuerte también predice el primer valor distinto de cero de la función.[2][10] En el año 2000, el Instituto Clay de Matemáticas (Clay Mathematics Institute) la convirtió en uno de los Problemas del Milenio dotados con un millón de dólares, con Andrew Wiles como autor del enunciado oficial que aborda la cuestión del rango.[1][2][9]

## Las dos publicaciones de OpenAI de diciembre de 2026

En diciembre de 2026, OpenAI publicó dos lotes de prepublicaciones y código verificable por máquina en su repositorio público `openai/math`.[5][6][10]

| Característica | Publicación del 19 de diciembre | Publicación fechada el 25 de diciembre |
| --- | --- | --- |
| Manuscritos | 4 artículos | 8 artículos |
| Alcance reivindicado | Parte del rango para todas las curvas elípticas sobre fracciones | Fórmula completa para variedades abelianas sobre cuerpos de números |
| Relación con el premio | Cubre el enunciado del Premio del Milenio | Más amplio que el enunciado original del premio |
| Comprobaciones por computadora | 48 de 48 superadas (24 de diciembre de 2026) | 88 de 88 superadas (29 de diciembre de 2026) |

Los ocho manuscritos fechados el 25 de diciembre se subieron al repositorio público de OpenAI el domingo 27 de diciembre de 2026.[10] Las variedades abelianas son equivalentes de dimensión superior de las curvas elípticas, y los cuerpos de números son sistemas numéricos más amplios construidos a partir de fracciones.[6] La documentación de OpenAI del 25 de diciembre también señala que algunas cuestiones generales relacionadas permanecen abiertas.[6][10]

## Qué verificaron las comprobaciones informáticas y qué queda pendiente

OpenAI escribió sus demostraciones en Lean, un lenguaje de programación que permite que una computadora verifique cada paso lógico.[7][11] El matemático del MIT Andrew V. Sutherland descargó las demostraciones exportadas y ejecutó comprobaciones independientes en computadoras aisladas.[7] Los archivos de la publicación del 19 de diciembre superaron la totalidad de sus 48 comprobaciones el 24 de diciembre.[8]

Hasta el 29 de diciembre de 2026 (06:46 UTC), las 88 comprobaciones correspondientes a 11 enunciados objetivo fueron superadas, lo que actualizó los informes previos del 28 de diciembre que citaban 70 de 88.[7][10] Dos enunciados superaron las pruebas con el código publicado tal cual, mientras que nueve lo hicieron tras aplicar dos pequeños parches de OpenAI (31 líneas añadidas y 12 eliminadas) sin alterar los enunciados.[7] En la versión sin modificar (commit), el propio verificador de Lean se quedó sin memoria antes de finalizar esas nueve exportaciones.[7]

Sutherland señaló una cuestión fundamental que la verificación por máquina no resuelve: los humanos aún deben comprobar que los enunciados verificados por computadora coincidan con las afirmaciones matemáticas de los artículos.[7] En una actualización del 23 de diciembre de 2026, el Instituto Clay de Matemáticas calificó la publicación del 19 de diciembre como de importancia histórica. Añadió que alcanzar una comprensión humana rigurosa será una tarea ardua.[4]

## Estado del premio Clay de un millón de dólares

Hasta el 29 de diciembre de 2026, el Instituto Clay de Matemáticas no ha concedido el premio de un millón de dólares.[3][4] Según las reglas oficiales del instituto, no se aceptan envíos directos y la revisión formal solo comienza una vez que se cumplen tres condiciones.[3]

- La demostración debe publicarse en un medio que cumpla las normas del instituto.
- Deben transcurrir al menos dos años desde la publicación.
- La demostración debe obtener aceptación general en la comunidad matemática mundial.

The Verge también informó de que el presidente del Instituto Clay de Matemáticas, Martin Bridson, había declarado previamente que no está claro si una solución producida con IA cumple los requisitos para optar al premio.[9]

## Por qué importa el problema

Las curvas elípticas aparecen en muchas áreas de las matemáticas, incluida la demostración del último teorema de Fermat.[1] También se utilizan para descomponer números grandes en factores primos y en criptografía, la rama matemática que protege los datos.[1]

En su actualización del 23 de diciembre de 2026, el Instituto Clay de Matemáticas situó el anuncio del 19 de diciembre sobre la conjetura de BSD junto a dos acontecimientos anteriores de 2026 relacionados con afirmaciones matemáticas asistidas por IA.[4] Se trató de un comunicado de septiembre de 2026 acerca de afirmaciones sobre el problema de Navier-Stokes y de un anuncio del 20 de noviembre de 2026 sobre una demostración verificada formalmente de la hipótesis de Riemann.[4]

## Preguntas frecuentes

### ¿Se ha demostrado la conjetura de Birch y Swinnerton-Dyer?

No de manera oficial, hasta el 29 de diciembre de 2026. OpenAI afirmó en diciembre de 2026 que había demostrado la conjetura, y su demostración legible por computadora superó las 88 comprobaciones ejecutadas por un matemático del MIT. Los artículos no han aparecido en una revista científica, y los matemáticos aún no han alcanzado un consenso general. [4][7][10]

### ¿Qué dice en términos sencillos la conjetura de Birch y Swinnerton-Dyer?

Predice que una función auxiliar llamada función L indica si la ecuación de una curva elíptica tiene una cantidad finita o infinita de soluciones en fracciones. Una versión más fuerte también predice el primer valor distinto de cero de la función. [1][2][11]

### ¿Quién verificó la demostración de OpenAI de la conjetura de Birch y Swinnerton-Dyer?

El matemático del MIT Andrew V. Sutherland comprobó de forma independiente los archivos de demostración en Lean de OpenAI en máquinas aisladas. Su página del 24 de diciembre registró 48 de 48 comprobaciones superadas para la demostración del rango, y su actualización del 29 de diciembre registró 88 de 88 superadas para la publicación de la fórmula completa. [7][8]

### ¿Recibirá OpenAI el premio de un millón de dólares por la conjetura de Birch y Swinnerton-Dyer?

Hasta el 29 de diciembre de 2026 no se ha concedido ningún premio. Las normas del Instituto Clay exigen publicación, un período de espera de dos años y una amplia aceptación por parte de los matemáticos; además, el presidente del instituto, Martin Bridson, ha señalado que no está claro si la IA puede optar al premio. [3][9]

### ¿Cuál es la diferencia entre los artículos de OpenAI del 19 de diciembre y del 25 de diciembre sobre la conjetura de Birch y Swinnerton-Dyer?

El lote del 19 de diciembre contiene cuatro artículos que abordan la parte del rango de la conjetura para curvas elípticas sobre fracciones. El lote fechado el 25 de diciembre (subido el 27 de diciembre) contiene ocho artículos que reivindican la fórmula completa, más general, para variedades abelianas sobre cuerpos de números. [5][6][10]

### ¿Qué falta todavía para que se acepte una demostración de la conjetura de Birch y Swinnerton-Dyer?

Los matemáticos deben comprobar que los enunciados en Lean verificados por computadora se correspondan con exactitud con las afirmaciones de los artículos, además de revisar los argumentos redactados para humanos. Asimismo, el trabajo debe publicarse en un medio acreditado y superar al menos dos años de escrutinio. [3][4][7]

## Frases citables

- El Instituto Clay de Matemáticas seleccionó la conjetura de Birch y Swinnerton-Dyer en el año 2000 como uno de los siete Problemas del Milenio dotados con un millón de dólares. [1][4]
- OpenAI publicó cuatro artículos el 19 de diciembre de 2026 en los que reivindicaba la parte del rango de la conjetura, y el 27 de diciembre subió ocho artículos fechados el 25 de diciembre en los que reivindicaba la fórmula completa. [5][6][10]
- El matemático del MIT Andrew V. Sutherland informó el 24 de diciembre de 2026 de que se habían superado 48 de 48 comprobaciones en Lean para la publicación sobre el rango. [8]
- Hasta el 29 de diciembre de 2026 (06:46 UTC), Sutherland informó de 88 de 88 comprobaciones en Lean superadas para la publicación sobre la fórmula completa, incluidas nueve que utilizaron dos pequeños parches de los autores. [7]
- Sutherland señaló que la verificación por máquina no confirma por sí sola que los enunciados formalizados coincidan con las afirmaciones de los artículos. [7]
- El 23 de diciembre de 2026, el Instituto Clay de Matemáticas afirmó que el camino desde el anuncio hasta una comprensión humana rigurosa será arduo. [4]
- Según las reglas del Instituto Clay, la revisión para el premio exige una publicación acreditada, una espera de dos años y la aceptación general de la comunidad matemática internacional. [3]

## Cronología

- 2000: El Instituto Clay de Matemáticas designa la conjetura como uno de los siete Problemas del Milenio dotados con un millón de dólares. [1][4]
- 2026-12-19: OpenAI publica cuatro prepublicaciones y archivos en Lean en los que reivindica una demostración de la parte del rango de la conjetura. [5][9]
- 2026-12-23: El Instituto Clay de Matemáticas publica una actualización en la que toma nota del anuncio y de la ardua revisión humana pendiente. [4]
- 2026-12-24: El matemático del MIT Andrew V. Sutherland informa de 48 de 48 comprobaciones en Lean superadas para la publicación del 19 de diciembre. [8]
- 2026-12-27: OpenAI sube ocho manuscritos fechados el 25 de diciembre en los que reivindica la fórmula completa para variedades abelianas sobre cuerpos de números. [6][10]
- 2026-12-29: Sutherland actualiza su página de verificación en el MIT mostrando la totalidad de 88 de 88 comprobaciones en Lean superadas a las 06:46 UTC. [7]

## Fuentes

1. Birch and Swinnerton-Dyer Conjecture. Clay Mathematics Institute. https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/ (consultado 2026-12-29; tier 2: academic or news)
2. The Birch and Swinnerton-Dyer Conjecture (Andrew Wiles). Clay Mathematics Institute. https://www.claymath.org/wp-content/uploads/2022/05/birchswin.pdf (consultado 2026-12-29; tier 2: academic or news)
3. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (consultado 2026-12-29; tier 2: academic or news)
4. Millennium Prize Problems Update. Clay Mathematics Institute. publicado 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (consultado 2026-12-29; tier 2: academic or news)
5. History (openai/math). OpenAI. https://github.com/openai/math/blob/main/history.md (consultado 2026-12-29; tier 3: official site)
6. The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields. OpenAI. publicado 2026-12-25. https://github.com/openai/math/blob/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026/README.md (consultado 2026-12-29; tier 3: official site)
7. Verification files for Lean proofs of the Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields and related results. Andrew V. Sutherland, MIT. publicado 2026-12-29. https://math.mit.edu/~drew/full-bsd/ (consultado 2026-12-29; tier 2: academic or news)
8. Verification files for Lean proofs of the weak Birch and Swinnerton-Dyer conjecture and related results. Andrew V. Sutherland, MIT. publicado 2026-12-24. https://math.mit.edu/~drew/openai-bsd/index.html (consultado 2026-12-29; tier 2: academic or news)
9. OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics. The Verge. publicado 2026-12-20. https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem (consultado 2026-12-29; tier 2: academic or news)
10. OpenAI Claims the Full Birch and Swinnerton-Dyer Formula, and Mathematicians Must Now Test It. Latin Times. publicado 2026-12-28. https://www.latintimes.com/openai-claims-full-birch-swinnerton-dyer-proof-603553 (consultado 2026-12-29; tier 2: academic or news)
11. OpenAI says its AI proved the Birch and Swinnerton-Dyer rank conjecture. TNW. publicado 2026-12-20. https://thenextweb.com/news/openai-birch-swinnerton-dyer-rank-conjecture-proof (consultado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Conjetura de Birch y Swinnerton-Dyer." Versión 0655df95, 2026-12-29. https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture
---

Canonical page: [https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture)
