---
title: "Nanolize (NVlabs/nanolize)"
subtitle: "Marco de código abierto bajo licencia Apache-2.0 de NVIDIA Research para reducir bases de código destinadas a agentes de programación con IA y producir películas 3D mediante Nano Code2Video"
canonical_url: https://mimirwiki.com/es/wiki/nanolize
language: es
page_class: entity
revision_sha256: 7f8f4c1321d3d6cf473a263ffeb5a08e3165d3348472a1357a104f705dc459c7
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/nanolize.md
  txt: https://mimirwiki.com/es/wiki/nanolize.txt
  json: https://mimirwiki.com/es/wiki/nanolize.json
  jsonld: https://mimirwiki.com/es/wiki/nanolize.jsonld
translations:
  en: https://mimirwiki.com/wiki/nanolize
  ko: https://mimirwiki.com/ko/wiki/nanolize
  ja: https://mimirwiki.com/ja/wiki/nanolize
  zh: https://mimirwiki.com/zh/wiki/nanolize
  de: https://mimirwiki.com/de/wiki/nanolize
  fr: https://mimirwiki.com/fr/wiki/nanolize
  pt: https://mimirwiki.com/pt/wiki/nanolize
  ru: https://mimirwiki.com/ru/wiki/nanolize
  it: https://mimirwiki.com/it/wiki/nanolize
  hi: https://mimirwiki.com/hi/wiki/nanolize
  ar: https://mimirwiki.com/ar/wiki/nanolize
---

> Canonical page: [https://mimirwiki.com/es/wiki/nanolize](https://mimirwiki.com/es/wiki/nanolize)

# Nanolize (NVlabs/nanolize)

> Publicado por NVIDIA Research (NVlabs) en diciembre de 2026 bajo licencia Apache-2.0, Nanolize separa la reescritura del repositorio de su verificación congelando comprobaciones de comportamiento sobre el código original antes de evaluar las versiones compactas. En la preimpresión de arXiv del 7 de diciembre de 2026 (arXiv:2612.10354, aún sin revisión por pares), los autores informan una reducción media del 45,3 % en tokens de código en nueve repositorios (715 comprobaciones congeladas) y del 58,8 % en 14 repositorios adicionales en siete lenguajes (603 comprobaciones), además de un 36,0 % en la demostración de Detectron2 (222 comprobaciones). Al 26 de diciembre de 2026, el repositorio de GitHub contaba con 3.363 estrellas, 249 bifurcaciones y ninguna versión etiquetada.

Nanolize (NVlabs/nanolize) es un marco de trabajo de código abierto bajo licencia Apache-2.0 publicado por NVIDIA Research en diciembre de 2026 que utiliza agentes de IA para reescribir repositorios de software en bases de código más pequeñas y que preservan su comportamiento, con el fin de reducir el costo en tokens y la carga cognitiva de los agentes de programación. El mismo repositorio incluye también Nano Code2Video, una habilidad (skill) y un entorno de ejecución multiagente para Slurm que genera películas 3D en Blender a partir de guiones o instrucciones escritas.

**También conocido como:** nanolize, NVlabs/nanolize, Nano Code2Video

## Datos clave

- **Desarrollador y licencia:** NVIDIA Research (NVlabs), Apache-2.0 [5]
- **Informe técnico:** arXiv:2612.10354 (preimpresión del 7 de dic. de 2026, sin revisión por pares) [1]
- **Métricas del repositorio:** 3.363 estrellas, 249 bifurcaciones, 0 versiones etiquetadas (al 26 de dic. de 2026) (al 2026-12-26) [3]
- **Reducción de tokens informada por los autores:** 45,3 % prom. (9 repos.), 58,8 % prom. (14 repos.); demo de Detectron2 -36,0 % (222 comprobaciones) [1]
- **Herramientas complementarias incluidas:** nano-skill y Nano Code2Video (skill + arnés multiagente para Slurm) [4]

## Datos básicos

- **Nombre:** Nanolize (NVlabs/nanolize) [3]
- **Organización:** NVIDIA Research (NVlabs) [5]
- **Licencia:** Apache License 2.0 [5]
- **Lenguaje principal:** Python [3]
- **Creación del repositorio:** 4 de diciembre de 2026 [3]
- **Versiones etiquetadas:** Ninguna publicada (al 26 de diciembre de 2026) [7]
- **Preimpresión:** arXiv:2612.10354v1 (7 de diciembre de 2026) [2]
- **Autor principal:** Yukang Chen (con 13 coautores, entre ellos Song Han) [1]

## Descripción general de Nanolize y separación entre reescritura y verificación

Nanolize (`NVlabs/nanolize`) fue creado en GitHub el 4 de diciembre de 2026 bajo la licencia **Apache License 2.0** (copyright NVIDIA Corporation & Affiliates) para reducir el exceso de volumen en el software que incrementa los costos de tokens cuando los agentes de programación con IA leen, modifican y ejecutan repositorios.[3][5] La preimpresión complementaria *Nanolize Code with Agents* (`arXiv:2612.10354`, enviada el 7 de diciembre de 2026 por Yukang Chen, Weian Mao, Yi Ge y 11 coautores, incluido Song Han) sostiene que limitarse a reducir el número de líneas conserva capas de compatibilidad, ramificaciones opcionales y abstracciones dispersas.[1][2]

En su lugar, Nanolize separa la **reescritura** de la **verificación**.[1] Un agente reconstruye desde cero el repositorio objetivo siguiendo una especificación funcional derivada de la base de código original (conservando todas las funcionalidades o un subconjunto seleccionado), mientras que las pruebas y las salidas de referencia del repositorio original se refuerzan y congelan como comprobaciones de comportamiento antes de evaluar cualquier código reescrito.[1] El repositorio incluye además `nano-skill`, descrita como una utilidad que ayuda a los agentes a escribir código conciso desde el principio.[4]

## Reducción de código informada por los autores y resultados en Detectron2

Todos los resultados cuantitativos publicados provienen de la preimpresión de arXiv de los autores del 7 de diciembre de 2026 y de la página oficial del proyecto, y no de evaluaciones independientes de terceros.[1][6]

- **Nueve repositorios de código abierto**: El tamaño medio del código medido en tokens disminuyó un **45,3 %**, superando las **715 comprobaciones de comportamiento congeladas**.[1]
- **14 repositorios adicionales (siete lenguajes, incluidos C, C++, Rust y Go)**: El tamaño medio del código disminuyó un **58,8 %**, superando las **603 comprobaciones de comportamiento congeladas**.[1]
- **Demostración del proyecto Detectron2**: En la página oficial del proyecto, la reescritura de Detectron2 redujo los **576.472** tokens originales en un **36,0 %** y superó **222** comprobaciones de comportamiento.[6]
- **Comprensión posterior por parte de agentes**: En tareas independientes de comprensión de Detectron2, la preimpresión señala que los agentes de programación consumieron un **36,5 % menos de tokens** al utilizar la base de código reescrita en comparación con la original.[1]

## Habilidad, arnés de ejecución y costos de producción informados de Nano Code2Video

Junto con la simplificación de código, el repositorio `NVlabs/nanolize` incluye **Nano Code2Video**, que convierte un resumen o guion escrito en una película renderizada con Blender mediante una habilidad de agente único (`nano-code2video/skill/`) o un arnés multiagente para Slurm (`nano-code2video/harness/`).[4] El archivo README del proyecto publica las siguientes cifras declaradas por los propios autores correspondientes a siete producciones individuales de demostración.[4]

| Película | Duración | Sesiones de agente | Tokens (M) | Costo del modelo (USD) | Horas de GPU |
| --- | --- | --- | --- | --- | --- |
| Apollo 11 | 232s | 14.271 | 23.381 | $14.660,39 | 500,43 |
| Rally in the Rain | 40s | 515 | 6.281 | $4.518,60 | 731,30 |
| Space Elevator | 28s | 1.103 | 1.833 | $1.211,43 | 39,44 |
| Nano Interstellar | 30s | 761 | 1.039 | $703,72 | 25,40 |
| The Last Bowl | 30s | 364 | 1.088 | $691,30 | 41,18 |
| Relay Station | 15s | 172 | 598 | $376,60 | 22,81 |
| The Watchmaker | 15s | 181 | 548 | $358,44 | 25,08 |

El README matiza explícitamente que estas cifras corresponden a **producciones individuales**: el recuento de agentes registra sesiones con consumo contabilizado, el costo del modelo utiliza tarifas históricas de API y **excluye los cargos de GPU**, y las horas de GPU miden la capacidad asignada, incluido el tiempo de inactividad entre renderizados.[4]

## Licencia, estado del repositorio y versiones

El repositorio `NVlabs/nanolize` se distribuye bajo la licencia **Apache License 2.0**, que permite el uso comercial, la modificación y la redistribución conforme a las condiciones estándar de aviso y atribución de Apache-2.0.[5] Al 26 de diciembre de 2026, el repositorio de GitHub indicaba Python como su lenguaje principal y registraba **3.363 estrellas**, **249 bifurcaciones** y **13 incidencias abiertas**.[3] La página oficial de lanzamientos (releases) de GitHub **no contenía versiones etiquetadas**, por lo que los usuarios siguen la rama continua `main` y ramas de demostración individuales como `code2video-apollo-11` y `code2video-rally`.[4][7]

## Advertencias de investigación y elementos no verificados

El informe técnico adjunto (`arXiv:2612.10354v1`) es una **preimpresión**, y no se ha confirmado su aceptación en ninguna conferencia o revista con revisión por pares.[1][2] Al 26 de diciembre de 2026, no se habían publicado ni verificado reproducciones independientes de terceros sobre los porcentajes de reducción de tokens informados (45,3 %, 58,8 %, 36,0 % y 36,5 %) ni sobre las cifras de costos y horas de GPU de Nano Code2Video.[1][4][6] Los recuentos de estrellas, bifurcaciones e incidencias en GitHub fluctúan con el tiempo y reflejan una instantánea tomada el 26 de diciembre de 2026.[3]

## Preguntas frecuentes

### ¿En qué se diferencia Nanolize de la compresión o refactorización ordinaria de código?

Nanolize reescribe un repositorio desde cero a partir de una especificación funcional en lugar de limitarse a acortar las líneas existentes. Congela las comprobaciones de comportamiento derivadas de la base de código original antes de evaluar la reescritura, con el objetivo de eliminar capas opcionales y abstracciones dispersas que inflan el costo en tokens de los agentes de programación con IA. [1]

### ¿Cuánto reduce los tokens Nanolize y están verificadas las cifras de forma independiente?

En la preimpresión de arXiv del 7 de diciembre de 2026 y en la página del proyecto, los autores informan una reducción media del 45,3 % en nueve repositorios (715 comprobaciones), del 58,8 % en 14 repositorios en siete lenguajes (603 comprobaciones) y del 36,0 % en la demostración de Detectron2 (222 comprobaciones). Todas las cifras son declaradas por los autores y no se han confirmado reproducciones independientes. [1][6]

### ¿Puede utilizarse Nanolize de forma gratuita en proyectos comerciales?

Sí, conforme a los términos de la licencia Apache License 2.0 del repositorio, que permiten el uso comercial, la modificación y la redistribución cumpliendo los requisitos estándar de atribución y aviso. [5]

### ¿Qué es Nano Code2Video dentro del repositorio de Nanolize?

Es una habilidad complementaria de agente único y un arnés multiagente para Slurm que convierte instrucciones escritas en películas 3D renderizadas con Blender. El archivo README informa cifras de producciones individuales de demostración como Apollo 11 (232 segundos, un costo de modelo de $14.660,39 excluyendo cargos de GPU y 500,43 horas de GPU asignadas). [4]

### ¿Cuenta Nanolize con una versión estable etiquetada o un artículo revisado por pares?

No. Al 26 de diciembre de 2026, la página de lanzamientos de GitHub no incluía versiones etiquetadas y arXiv:2612.10354v1 es una preimpresión sin aceptación confirmada mediante revisión por pares. [1][7]

## Frases citables

- NVlabs/nanolize se distribuye bajo la licencia Apache License 2.0 (copyright 2026 NVIDIA Corporation & Affiliates) y no contaba con versiones etiquetadas en GitHub al 26 de diciembre de 2026. [5][7]
- La preimpresión del 7 de diciembre de 2026 arXiv:2612.10354 separa la reescritura de la verificación congelando las comprobaciones de comportamiento sobre la base de código original antes de poner a prueba las implementaciones reescritas. [1][2]
- Los autores informan reducciones medias de tokens de código del 45,3 % en nueve repositorios (715 comprobaciones congeladas) y del 58,8 % en 14 repositorios adicionales en siete lenguajes (603 comprobaciones), además de un 36,5 % menos de tokens posteriores en tareas de comprensión de Detectron2. [1]
- La página oficial del proyecto indica que la demostración de reescritura de Detectron2 redujo 576.472 tokens originales en un 36,0 % superando 222 comprobaciones de comportamiento. [6]
- Los costos de demostración de Nano Code2Video en el README (como Apollo 11 con un costo de modelo de $14.660,39 y 500,43 horas de GPU) son registros de producciones individuales calculados con tarifas históricas y que excluyen los cargos de GPU. [4]

## Cronología

- 2026-12-04: NVIDIA Research crea el repositorio de GitHub NVlabs/nanolize bajo la licencia Apache-2.0. [3][5]
- 2026-12-07: Yukang Chen y 13 coautores envían la preimpresión "Nanolize Code with Agents" (arXiv:2612.10354v1). [1][2]
- 2026-12-26: NVlabs/nanolize registra 3.363 estrellas, 249 bifurcaciones y 0 versiones etiquetadas en GitHub. [3][7]

## Fuentes

1. Nanolize Code with Agents (arXiv:2612.10354). arXiv. publicado 2026-12-07. https://arxiv.org/abs/2612.10354 (consultado 2026-12-26; tier 2: academic or news)
2. Nanolize Code with Agents (HTML v1). arXiv. publicado 2026-12-07. https://arxiv.org/html/2612.10354v1 (consultado 2026-12-26; tier 2: academic or news)
3. NVlabs/nanolize repository. GitHub. https://github.com/NVlabs/nanolize (consultado 2026-12-26; tier 3: official site)
4. NVlabs/nanolize README.md. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/README.md (consultado 2026-12-26; tier 3: official site)
5. NVlabs/nanolize Apache-2.0 LICENSE. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/LICENSE (consultado 2026-12-26; tier 3: official site)
6. Nanolize Project Page. NVIDIA Research (NVlabs). https://nvlabs.github.io/nanolize/ (consultado 2026-12-26; tier 3: official site)
7. NVlabs/nanolize Releases. GitHub. https://github.com/NVlabs/nanolize/releases (consultado 2026-12-26; tier 3: official site)

## Citar esta página

Mimirwiki. "Nanolize (NVlabs/nanolize)." Versión 7f8f4c13, 2026-12-26. https://mimirwiki.com/es/wiki/nanolize
---

Canonical page: [https://mimirwiki.com/es/wiki/nanolize](https://mimirwiki.com/es/wiki/nanolize)
