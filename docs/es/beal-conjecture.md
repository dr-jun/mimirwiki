---
title: "Conjetura de Beal"
subtitle: "Conjetura de teoría de números que generaliza el último teorema de Fermat y afirma que las soluciones enteras positivas de x^i + y^j = z^k con i, j, k >= 3 comparten un factor primo común"
canonical_url: https://mimirwiki.com/es/wiki/beal-conjecture
language: es
page_class: entity
revision_sha256: 3a0a97959b95976b482bbe7a0fc28e8859175117e516e5f1bf964ee3bfbed6b5
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/beal-conjecture.md
  txt: https://mimirwiki.com/es/wiki/beal-conjecture.txt
  json: https://mimirwiki.com/es/wiki/beal-conjecture.json
  jsonld: https://mimirwiki.com/es/wiki/beal-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/beal-conjecture
  ko: https://mimirwiki.com/ko/wiki/beal-conjecture
  ja: https://mimirwiki.com/ja/wiki/beal-conjecture
  zh: https://mimirwiki.com/zh/wiki/beal-conjecture
  de: https://mimirwiki.com/de/wiki/beal-conjecture
  fr: https://mimirwiki.com/fr/wiki/beal-conjecture
  pt: https://mimirwiki.com/pt/wiki/beal-conjecture
  ru: https://mimirwiki.com/ru/wiki/beal-conjecture
  it: https://mimirwiki.com/it/wiki/beal-conjecture
  hi: https://mimirwiki.com/hi/wiki/beal-conjecture
  ar: https://mimirwiki.com/ar/wiki/beal-conjecture
---

> Canonical page: [https://mimirwiki.com/es/wiki/beal-conjecture](https://mimirwiki.com/es/wiki/beal-conjecture)

# Conjetura de Beal

> El 14 de diciembre de 2026, OpenAI publicó un preimpreso de 45 páginas ('Beal's conjecture and primes of order three') y archivos de formalización en Lean en su repositorio openai/math afirmando haber demostrado la conjetura de Beal. Para el 15 de diciembre de 2026, el matemático del MIT Andrew Sutherland publicó comprobaciones que confirman que los módulos Lean de OpenAI compilan y superan las pruebas automáticas de exportación, señalando al mismo tiempo que la demostración en Lean difiere de la del artículo y que la revisión independiente por pares y la evaluación del premio siguen pendientes.

La conjetura de Beal es una conjetura de teoría de números que afirma que si x^i + y^j = z^k para enteros positivos x, y, z y exponentes enteros i, j, k >= 3, entonces x, y y z deben compartir un divisor primo común. Formulada en 1993 por Andrew Beal (e independientemente por Tijdeman y Zagier en 1994), generaliza el último teorema de Fermat y cuenta con un premio de 1 millón de dólares para una demostración revisada por pares o un contraejemplo.

**También conocido como:** Beal Conjecture, Conjetura de Tijdeman-Zagier, Conjetura de Mauldin

## Datos clave

- **Enunciado:** Si x^i + y^j = z^k (i,j,k >= 3), entonces mcd(x,y,z) > 1 [1]
- **Origen:** Andrew Beal (1993; anunciada en 1997); Tijdeman y Zagier (1994) [1]
- **Premio Beal:** 1 millón de dólares por una demostración revisada por pares o contraejemplo [5]
- **Preimpreso del 14 dic. 2026:** Manuscrito de OpenAI de 45 páginas + formalización en Lean en openai/math (al 2026-12-16) [1]
- **Estado de revisión del MIT:** Compilación aislada en Lean v4.34.1 y pruebas de exportación superadas (15 dic.) (al 2026-12-15) [4]

## Datos básicos

- **Nombre del problema:** Conjetura de Beal (Beal Conjecture) [1]
- **Campo:** Teoría de números (ecuaciones diofánticas) [1]
- **Ecuación:** x^i + y^j = z^k (enteros positivos; i, j, k >= 3) [1]
- **Formulación:** 1993 (Andrew Beal); 1994 (Tijdeman-Zagier) [1]
- **Premio:** 1.000.000 de dólares (Premio Beal, requiere demostración revisada por pares) [5]
- **Preimpreso reciente:** OpenAI (14 de diciembre de 2026; 45 páginas + código Lean) [1]
- **Estado de revisión por pares:** En espera de revisión matemática independiente por pares (al 16 de dic. de 2026) [6]

## Enunciado de la conjetura de Beal y relación con el último teorema de Fermat

La conjetura de Beal sostiene que si los enteros positivos x, y y z satisfacen x^i + y^j = z^k con exponentes enteros i, j, k >= 3, entonces algún número primo divide a las tres bases x, y y z.[1][5] De manera equivalente, la ecuación no tiene solución en enteros positivos coprimos dos a dos cuando los tres exponentes son al menos 3.[1][5] Por ejemplo, 3^3 + 6^3 = 3^5 (27 + 216 = 243) y 2^3 + 2^3 = 2^4 (8 + 8 = 16) comparten cada uno un factor primo común (3 y 2, respectivamente).[5]

En el caso particular de exponentes iguales (i = j = k >= 3), la conjetura es equivalente al último teorema de Fermat.[1] Andrew Beal formuló el problema en el verano de 1993 y lo anunció en 1997 con un premio monetario (elevado posteriormente a 1 millón de dólares) para una demostración revisada por pares o un contraejemplo; la misma conjetura fue atribuida de forma independiente a Robert Tijdeman y Don Zagier en 1994.[1][5][6]

## Preimpreso de OpenAI de diciembre de 2026 y resultados afirmados

El 14 de diciembre de 2026, OpenAI publicó un preimpreso de 45 páginas titulado *Beal's conjecture and primes of order three* junto con materiales de formalización y verificación en Lean en su repositorio público `openai/math` en GitHub.[1][2][3] En el resumen, OpenAI afirma presentar una demostración de la conjetura de Beal (y, en consecuencia, una nueva demostración del último teorema de Fermat), así como soluciones a la ecuación de Nagell-Ljunggren en enteros positivos y a la ecuación de Catalan con signo sobre los racionales.[1] El manuscrito articula su paso analítico central en torno a cotas para primos que aparecen con orden tres en sumas primitivas de enteros 3-llenos (3-full).[1]

## Comprobaciones de verificación en Lean del MIT y estado de revisión por pares

El 15 de diciembre de 2026, el matemático del MIT Andrew Sutherland publicó un registro público de verificación para la confirmación `d8a83e95f278` de `openai/math` (Lean v4.34.1), distinguiendo entre la formalización verificada automáticamente en Lean y el manuscrito legible por humanos.[4]

| Aspecto de verificación | Estado registrado (15-16 de diciembre de 2026) | Fuente |
| --- | --- | --- |
| Compilación aislada en Lean | Superada (Lean v4.34.1, 194 segundos, 0 errores, 0 fallos críticos) | [4] |
| Comprobadores de exportación | Superados de forma secuencial (tras agotar la memoria en una ejecución paralela inicial); depende de grandes cálculos finitos en el núcleo | [4] |
| Correspondencia artículo vs. Lean | El documento de alcance de OpenAI señala que la demostración en Lean de la conjetura de Beal difiere de la demostración del artículo adjunto | [4] |
| Revisión independiente por pares | Aún no completada; AFP/Omni señalaron que la demostración afirmada aguarda revisión independiente de matemáticos | [6] |

## Alcance de la conjetura de Beal y elementos sin verificar

Este artículo se basa en el preimpreso de OpenAI del 14 de diciembre de 2026, el repositorio `openai/math` y su README de verificación, la página de estado de verificación del MIT publicada por Andrew Sutherland el 15 de diciembre, la explicación matemática de Maths Spelled Out y la información de Omni del 16 de diciembre citando a AFP.[1][2][3][4][5][6]

A fecha de 16 de diciembre de 2026, siguen sin confirmarse la revisión matemática independiente por pares del artículo completo y la formalización, la verificación de cómo corresponden el enunciado formal y los axiomas con la conjetura publicada, y cualquier adjudicación formal del Premio Beal.[4][6]

## Preguntas frecuentes

### ¿Qué afirma la conjetura de Beal?

Afirma que si x^i + y^j = z^k se cumple en enteros positivos con exponentes i, j, k todos al menos iguales a 3, entonces x, y y z deben compartir un factor primo común. [1][5]

### ¿Cómo se relaciona la conjetura de Beal con el último teorema de Fermat?

Cuando los tres exponentes son iguales (i = j = k >= 3), la conjetura de Beal implica y es equivalente al último teorema de Fermat. [1][4]

### ¿Qué publicó OpenAI el 14 de diciembre de 2026?

OpenAI publicó un preimpreso de 45 páginas ('Beal's conjecture and primes of order three') y código de formalización en Lean en su repositorio openai/math de GitHub afirmando haber demostrado la conjetura. [1][2][3]

### ¿Qué confirmó el registro de verificación del MIT del 15 de diciembre de 2026 y qué queda pendiente?

El matemático del MIT Andrew Sutherland informó que la compilación aislada en Lean v4.34.1 y las pruebas secuenciales de exportación se superaron, señalando que la demostración en Lean difiere de la del artículo y depende de grandes cálculos finitos en el núcleo; la revisión independiente por pares y la evaluación del premio aún no se han realizado. [4][6]

## Frases citables

- La conjetura de Beal establece que si los enteros positivos x, y, z satisfacen x^i + y^j = z^k con enteros i, j, k >= 3, entonces x, y y z comparten un divisor primo común. [1][5]
- Formulada por Andrew Beal en 1993 (e independientemente por Tijdeman y Zagier en 1994), la conjetura generaliza el último teorema de Fermat y ofrece un premio de 1 millón de dólares por una demostración revisada por pares o un contraejemplo. [1][5][6]
- El 14 de diciembre de 2026, OpenAI publicó un preimpreso de 45 páginas ('Beal's conjecture and primes of order three') y archivos de verificación en Lean en github.com/openai/math afirmando tener una demostración. [1][2][3]
- El 15 de diciembre de 2026, el matemático del MIT Andrew Sutherland informó que los módulos Lean v4.34.1 de OpenAI superaron la compilación aislada y las pruebas secuenciales de exportación, señalando que la demostración en Lean difiere del artículo adjunto. [4]
- A fecha de 16 de diciembre de 2026, la supuesta demostración de OpenAI aún no había completado la revisión matemática independiente por pares ni ninguna adjudicación del Premio Beal. [6]

## Cronología

- 1993: Andrew Beal formula la conjetura (anunciada públicamente en 1997 con un premio monetario; Tijdeman y Zagier formulan la misma conjetura en 1994). [1][5]
- 2026-12-14: OpenAI publica el preimpreso de 45 páginas 'Beal's conjecture and primes of order three' y archivos de formalización en Lean en github.com/openai/math. [1][2][3]
- 2026-12-15: El matemático del MIT Andrew Sutherland publica resultados de verificación que confirman la compilación aislada en Lean v4.34.1 y las pruebas de exportación, señalando diferencias respecto al artículo. [4]

## Fuentes

1. Beal's conjecture and primes of order three (Preprint PDF). OpenAI (via alphaXiv). publicado 2026-12-14. https://www.alphaxiv.org/abs/2612.beals-conjecture-and-primes-of-order-three.pdf (consultado 2026-12-16; tier 2: academic or news)
2. openai/math Public Repository. OpenAI (GitHub). https://github.com/openai/math (consultado 2026-12-16; tier 3: official site)
3. Verification README: Beal's conjecture and primes of order three. OpenAI (GitHub). https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/verification/README.md (consultado 2026-12-16; tier 3: official site)
4. Beal's conjecture and Fermat's Last Theorem: verification status. Andrew Sutherland, Massachusetts Institute of Technology (MIT). publicado 2026-12-15. https://math.mit.edu/~drew/beal/ (consultado 2026-12-16; tier 2: academic or news)
5. Beal conjecture. Maths Spelled Out. publicado 2026-12-15. https://www.matweb.cz/en/beal-conjecture/ (consultado 2026-12-16; tier 2: academic or news)
6. Open AI pastar sig ha lost ett kant matteproblem igen. Omni (citing AFP). publicado 2026-12-16. https://omni.se/openai-pastar-sig-ha-lost-ett-kant-matteproblem-igen/a/8PBp5d (consultado 2026-12-16; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Conjetura de Beal." Versión 3a0a9795, 2026-12-16. https://mimirwiki.com/es/wiki/beal-conjecture
---

Canonical page: [https://mimirwiki.com/es/wiki/beal-conjecture](https://mimirwiki.com/es/wiki/beal-conjecture)
