---
title: "Gusano Morris"
subtitle: "El gusano de Internet de 1988 y su código fuente, publicado en 2026"
canonical_url: https://mimirwiki.com/es/wiki/morris-worm
language: es
page_class: concept
revision_sha256: 0cdf5a08b969b107b74d923915abc2e2fbc0aa8439e99f2448c2779a8ffaf0cb
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/es/wiki/morris-worm.md
  txt: https://mimirwiki.com/es/wiki/morris-worm.txt
  json: https://mimirwiki.com/es/wiki/morris-worm.json
  jsonld: https://mimirwiki.com/es/wiki/morris-worm.jsonld
translations:
  en: https://mimirwiki.com/wiki/morris-worm
  ko: https://mimirwiki.com/ko/wiki/morris-worm
  ja: https://mimirwiki.com/ja/wiki/morris-worm
  zh: https://mimirwiki.com/zh/wiki/morris-worm
  de: https://mimirwiki.com/de/wiki/morris-worm
  fr: https://mimirwiki.com/fr/wiki/morris-worm
  pt: https://mimirwiki.com/pt/wiki/morris-worm
  ru: https://mimirwiki.com/ru/wiki/morris-worm
  it: https://mimirwiki.com/it/wiki/morris-worm
  hi: https://mimirwiki.com/hi/wiki/morris-worm
  ar: https://mimirwiki.com/ar/wiki/morris-worm
---

> Canonical page: [https://mimirwiki.com/es/wiki/morris-worm](https://mimirwiki.com/es/wiki/morris-worm)

# Gusano Morris

> El gusano Morris fue un programa que se copió a sí mismo a través de la red inicial de Internet el 2 de noviembre de 1988. Lo escribió Robert Tappan Morris, estudiante de posgrado de la Universidad Cornell. El FBI estima que en 24 horas afectó a unos 6.000 de los 60.000 ordenadores conectados en aquel momento. No borró archivos, pero ralentizó los equipos hasta que muchos dejaron de funcionar. Morris fue condenado a tres años de libertad condicional, 400 horas de servicio comunitario y una multa de 10.050 dólares, y no ingresó en prisión. El código fuente original se publicó el 28 de diciembre de 2026 y puede consultarse en Internet Archive.

El gusano Morris fue un programa que se copió a sí mismo entre ordenadores e interrumpió la red de Internet en sus inicios en noviembre de 1988. Lo escribió Robert Tappan Morris, un estudiante de posgrado de la Universidad Cornell. El FBI estima que en 24 horas afectó a unos 6.000 de los aproximadamente 60.000 ordenadores conectados en ese momento. Su código fuente original permaneció inédito durante 38 años hasta su publicación el 28 de diciembre de 2026.

**También conocido como:** Gusano de Internet de 1988, Gusano de Internet de Morris

## Datos clave

- **Lanzamiento:** 2 de noviembre de 1988, por la tarde-noche [2]
- **Ordenadores afectados:** Unos 6.000 de aproximadamente 60.000 conectados (estimación del FBI) [2]
- **Coste de limpieza:** De 200 a más de 53.000 dólares en cada institución [4]
- **Condena:** Tres años de libertad condicional, 400 horas de servicio comunitario y multa de 10.050 dólares [4]
- **Consecuencia:** El primer equipo de respuesta ante emergencias informáticas de Estados Unidos [2]
- **Publicación del código fuente:** 28 de diciembre de 2026, en Internet Archive [1]

## Datos básicos

- **Nombre:** Gusano Morris [2]
- **Tipo:** Gusano informático autorreplicante [10]
- **Autor:** Robert Tappan Morris [2]
- **Lanzamiento:** 2 de noviembre de 1988, por la tarde-noche [2]
- **Lanzado desde:** Un ordenador del Instituto Tecnológico de Massachusetts [4]
- **Sistemas afectados:** Ordenadores VAX y Sun-3 con versiones de Unix de Berkeley [7]
- **Ordenadores afectados:** Unos 6.000 (estimación del FBI) [2]
- **Coste de limpieza:** De 200 a más de 53.000 dólares en cada institución [4]
- **Ley aplicada:** Ley de Fraude y Abuso Informático de 1986 (Computer Fraud and Abuse Act of 1986) [2]
- **Condena:** Tres años de libertad condicional, 400 horas de servicio comunitario y multa de 10.050 dólares [4]
- **Publicación del código fuente:** 28 de diciembre de 2026, 17 archivos de 1988 en Internet Archive [6]

## Qué hizo el gusano Morris en noviembre de 1988

El gusano Morris comenzó a propagarse desde un ordenador del Instituto Tecnológico de Massachusetts (MIT) durante la tarde-noche del 2 de noviembre de 1988.[2][4] El FBI estima que en 24 horas afectó a unos 6.000 de los aproximadamente 60.000 ordenadores conectados a Internet.[2] Un gusano es un programa que se propaga por sí solo, sin adjuntarse a otro programa.[2][10]

El gusano llegó a Harvard, Princeton, Stanford, Johns Hopkins, la NASA y el Laboratorio Nacional Lawrence Livermore (Lawrence Livermore National Laboratory).[2] No dañó ni eliminó archivos. Ralentizó los ordenadores hasta que muchos dejaron de funcionar, y el correo electrónico sufrió retrasos durante días.[2][4]

La mayoría de los ordenadores quedaron libres del gusano en un plazo de 48 a 72 horas.[7] Un tribunal situó posteriormente el coste entre 200 y más de 53.000 dólares para cada institución.[4] Las estimaciones de los daños totales partieron de los 100.000 dólares y alcanzaron varios millones, según el FBI.[2]

## Cómo se propagó el gusano Morris

El gusano Morris atacó dos tipos de ordenadores, el VAX y el Sun-3, cuando ejecutaban versiones del sistema operativo Unix de Berkeley.[6][7] Un tribunal de apelaciones de Estados Unidos describió cuatro formas mediante las cuales podía infiltrarse en un ordenador.[4]

| Método | Explicación sencilla |
| --- | --- |
| Programa de correo electrónico (`sendmail`) | Aprovechaba un error en el programa que envía y recibe correos electrónicos |
| Programa de consulta de usuarios (`finger`) | Aprovechaba un error en el programa que muestra información sobre los usuarios |
| Ordenadores de confianza | Aprovechaba una función que permite a algunos usuarios pasar a otro ordenador sin contraseña |
| Adivinación de contraseñas | Probaba contraseñas probables, una tras otra |

El FBI afirma que el gusano se propagó ampliamente porque disponía de varias vías de ataque.[2]

## Por qué el gusano Morris hizo que los ordenadores se detuvieran

La explicación habitual de los daños causados por el gusano Morris es una regla que lo hacía copiarse a sí mismo con demasiada frecuencia. El gusano preguntaba a cada ordenador si ya tenía una copia. Incluso cuando la respuesta era afirmativa, volvía a copiarse una de cada siete veces.[4] Morris había subestimado la frecuencia con la que se consultaría a un ordenador, escribió el tribunal de apelaciones, y muchas copias se acumularon en las mismas máquinas.[4]

El investigador Sebastian Garcia ofreció una explicación diferente en diciembre de 2026, basada en su propia simulación de 60.000 ordenadores.[1] La red simulada seguía fallando incluso cuando cada gusano comprobaba si existía una copia previa. Según afirma, un gusano que recibía la orden de detenerse necesitaba unos 23 minutos para hacerlo, y mientras tanto seguían llegando copias nuevas.[1]

Un análisis de 1989 realizado por Donn Seeley ya había señalado ambos problemas. Indicaba que un gusano aún podía realizar una gran cantidad de trabajo después de haber decidido detenerse.[9]

## El juicio de Robert Tappan Morris y otras consecuencias

Robert Tappan Morris se convirtió en la primera persona condenada en virtud de la Ley de Fraude y Abuso Informático de 1986 (Computer Fraud and Abuse Act of 1986), según el FBI.[2] Fue condenado a tres años de libertad condicional, 400 horas de servicio comunitario, una multa de 10.050 dólares y el pago del coste de su supervisión.[4] No ingresó en prisión.[2]

| Fecha | Acontecimiento |
| --- | --- |
| 1989 | La fiscalía presenta cargos contra Morris |
| Enero de 1990 | Un jurado lo declara culpable |
| 16 de mayo de 1990 | El tribunal de distrito dicta sentencia |
| 7 de marzo de 1991 | Un tribunal de apelaciones ratifica la condena |

Las fechas proceden del FBI, del tribunal de apelaciones y de Internet Archive.[2][4][6]

Días después del ataque, se creó en Pittsburgh el primer equipo de respuesta ante emergencias informáticas de Estados Unidos por orden del Departamento de Defensa.[2] Sus avisos de 1988 siguen disponibles en línea en la Universidad Carnegie Mellon.[8] En 1989, la Oficina de Rendición de Cuentas del Gobierno de Estados Unidos (U.S. Government Accountability Office) recomendó crear un grupo federal para coordinar la seguridad de Internet.[3]

## El código fuente original del gusano Morris, publicado en 2026

El código fuente original del gusano Morris no fue público durante 38 años. Los investigadores solo conocían versiones reconstruidas a partir del programa terminado.[1] Sebastian Garcia, fundador del Laboratorio Stratosphere (Stratosphere Laboratory) de la Universidad Técnica Checa en Praga, se propuso encontrarlo.[1][5]

Una institución que conserva material del juicio le envió una copia de antiguas cintas magnéticas. No ha revelado su nombre.[1] La copia contenía unos 300 archivos y seis versiones del gusano, fechadas entre el 15 de octubre y el 2 de noviembre de 1988.[1] Garcia presentó el hallazgo en la conferencia de hackers 40C3 en Hamburgo el 28 de diciembre de 2026, y el código se publicó en Internet Archive.[1][5][6]

La entrada en Internet Archive contiene 17 archivos de 1988:[6]

- 13 archivos de código fuente en lenguaje C, entre ellos `dumb.c`, `hit.c` y `crack.c`
- 1 archivo de compilación, `Makefile`
- 3 archivos compilados: `don.oo`, `mkwds` y `zs`

Garcia también buscó indicios de un segundo autor. Una parte del código está escrita con un estilo diferente, pero califica el resultado de no concluyente.[1]

## Preguntas frecuentes

### ¿Qué fue el gusano Morris?

El gusano Morris fue un programa que se copiaba a sí mismo de un ordenador a otro e interrumpió la red inicial de Internet en noviembre de 1988. A diferencia de un virus, un gusano se propaga por sí solo y no se adjunta a otro programa. [2][10]

### ¿Quién creó el gusano Morris y qué le ocurrió?

Robert Tappan Morris, un estudiante de posgrado de 23 años de la Universidad Cornell, escribió el gusano. Fue condenado en virtud de la Ley de Fraude y Abuso Informático (Computer Fraud and Abuse Act) a tres años de libertad condicional, 400 horas de servicio comunitario y una multa de 10.050 dólares. No ingresó en prisión. [2][4]

### ¿Cuántos ordenadores infectó el gusano Morris?

Unos 6.000 ordenadores se vieron afectados en 24 horas, según una estimación del FBI. Eso representaba aproximadamente uno de cada diez de los cerca de 60.000 ordenadores conectados a Internet en noviembre de 1988. [2]

### ¿El gusano Morris eliminó archivos?

No. El gusano Morris no dañó ni eliminó archivos, según el FBI. Ralentizó los ordenadores hasta que muchos dejaron de funcionar y retrasó el correo electrónico durante días. [2][4]

### ¿Por qué el gusano Morris ralentizó los ordenadores?

Muchas copias del gusano se ejecutaban al mismo tiempo en el mismo ordenador. La explicación habitual es que volvía a copiarse una de cada siete veces, incluso donde ya se estaba ejecutando una copia. Una simulación publicada en diciembre de 2026 apunta a otra causa: los gusanos que recibían la orden de detenerse tardaban unos 23 minutos en hacerlo. [1][4]

### ¿Dónde se puede consultar el código fuente original del gusano Morris?

Internet Archive lo conserva desde el 28 de diciembre de 2026 en una entrada llamada Morris Worm Source Code. La entrada contiene 17 archivos de 1988: 13 archivos de código fuente, un archivo de compilación y tres archivos compilados. [1][6]

## Frases citables

- El gusano Morris comenzó a propagarse desde un ordenador del MIT durante la tarde-noche del 2 de noviembre de 1988. [2][4]
- El FBI estima que el gusano Morris afectó a unos 6.000 de los aproximadamente 60.000 ordenadores conectados a Internet en un plazo de 24 horas. [2]
- El gusano Morris no dañó ni eliminó archivos. [2]
- Robert Tappan Morris fue condenado a tres años de libertad condicional, 400 horas de servicio comunitario y una multa de 10.050 dólares. [4]
- El primer equipo de respuesta ante emergencias informáticas de Estados Unidos se creó días después del gusano Morris. [2]
- El código fuente original del gusano Morris se publicó en Internet Archive el 28 de diciembre de 2026. [1][6]
- En una simulación de 2026 realizada por Sebastian Garcia, la red falló incluso cuando cada copia del gusano Morris comprobaba si existía una infección previa. [1]

## Cronología

- 1988-10-15: Fecha de la versión más antigua del gusano que se ha recuperado. [1]
- 1988-11-02: El gusano se lanza desde un ordenador del MIT. [2][4]
- 1989: La fiscalía presenta cargos contra Robert Tappan Morris. [2]
- 1990-01: Un jurado declara culpable a Morris. [6]
- 1991-03-07: Un tribunal de apelaciones ratifica la condena. [4]
- 2026-12-28: El código fuente original se presenta en 40C3 y se publica en Internet Archive. [1][5][6]

## Fuentes

1. The recovery of the Morris Worm's original source code, after 38 years - Stratosphere Laboratory. Stratosphere Laboratory, Czech Technical University in Prague. publicado 2026-12-28. https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm (consultado 2026-12-29; tier 2: academic or news)
2. Morris Worm - FBI. Federal Bureau of Investigation. https://www.fbi.gov/history/cases-and-criminals/morris-worm (consultado 2026-12-29; tier 1: government or public registry)
3. Computer Security: Virus Highlights Need for Improved Internet Management. U.S. Government Accountability Office. publicado 1989-06-12. https://www.gao.gov/products/imtec-89-57 (consultado 2026-12-29; tier 1: government or public registry)
4. 928 F.2d 504 (United States v. Morris). Public.Resource.Org. publicado 1991-03-07. https://law.resource.org/pub/us/case/reporter/F2/928/928.F2d.504.90-1336.774.html (consultado 2026-12-29; tier 2: academic or news)
5. Hunting for the Worm: The Recovery of the Morris Worm's Original Source Code After 38 Years - 40C3. Chaos Computer Club. publicado 2026-12-28. https://events.ccc.de/congress/2026/hub/en/event/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years/ (consultado 2026-12-29; tier 2: academic or news)
6. Morris Worm Source Code : Robert Tappan Morris : Free Download, Borrow, and Streaming : Internet Archive. Internet Archive. https://archive.org/details/morris_worm_source_code_release (consultado 2026-12-29; tier 2: academic or news)
7. RFC 1135: Helminthiasis of the Internet. RFC Editor. publicado 1989-12. https://www.rfc-editor.org/info/rfc1135/ (consultado 2026-12-29; tier 1: government or public registry)
8. 1988 CERT Advisories. CMU Software Engineering Institute. publicado 1988-12-31. https://www.sei.cmu.edu/library/1988-cert-advisories/ (consultado 2026-12-29; tier 2: academic or news)
9. A Tour of the Worm. Donn Seeley (University of North Carolina copy). publicado 1989. http://www.cs.unc.edu/~jeffay/courses/nidsS05/attacks/seely-RTMworm-89.html (consultado 2026-12-29; tier 2: academic or news)
10. worm - Glossary | CSRC. NIST. https://csrc.nist.gov/glossary/term/worm (consultado 2026-12-29; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "Gusano Morris." Versión 0cdf5a08, 2026-12-29. https://mimirwiki.com/es/wiki/morris-worm
---

Canonical page: [https://mimirwiki.com/es/wiki/morris-worm](https://mimirwiki.com/es/wiki/morris-worm)
