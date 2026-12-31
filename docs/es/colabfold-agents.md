---
title: "ColabFold-Agents"
subtitle: "Personas y agentes de IA aceleran la predicción de proteínas"
canonical_url: https://mimirwiki.com/es/wiki/colabfold-agents
language: es
page_class: entity
revision_sha256: f71104dd8e1db063021c664d1fbf31d7c4c4db9f1235411356ed251453934f3c
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/colabfold-agents.md
  txt: https://mimirwiki.com/es/wiki/colabfold-agents.txt
  json: https://mimirwiki.com/es/wiki/colabfold-agents.json
  jsonld: https://mimirwiki.com/es/wiki/colabfold-agents.jsonld
translations:
  en: https://mimirwiki.com/wiki/colabfold-agents
  ko: https://mimirwiki.com/ko/wiki/colabfold-agents
  ja: https://mimirwiki.com/ja/wiki/colabfold-agents
  zh: https://mimirwiki.com/zh/wiki/colabfold-agents
  de: https://mimirwiki.com/de/wiki/colabfold-agents
  fr: https://mimirwiki.com/fr/wiki/colabfold-agents
  pt: https://mimirwiki.com/pt/wiki/colabfold-agents
  ru: https://mimirwiki.com/ru/wiki/colabfold-agents
  it: https://mimirwiki.com/it/wiki/colabfold-agents
  hi: https://mimirwiki.com/hi/wiki/colabfold-agents
  ar: https://mimirwiki.com/ar/wiki/colabfold-agents
---

> Canonical page: [https://mimirwiki.com/es/wiki/colabfold-agents](https://mimirwiki.com/es/wiki/colabfold-agents)

# ColabFold-Agents

> ColabFold-Agents es un proyecto abierto donde personas y agentes de IA aceleran el programa de estructura proteica ColabFold, alcanzando al 31 de diciembre de 2026 una velocidad 3,371x mayor en cálculo de 8 bits y 2,465x mayor en 16 bits frente a la compilación original. Esas mediciones densas no omiten cálculos. La atención dispersa, que omite cálculos menos relevantes, alcanza 3,718x en 8 bits y 2,729x en 16 bits al 31 de diciembre de 2026. Los objetivos ampliados son 3,87x en 8 bits y 2,61x en 16 bits. A esa fecha, la atención dispersa cumplió la meta de 16 bits, mientras que la de 8 bits sigue pendiente. El equipo mide estas velocidades en una GPU NVIDIA H100 con siete entradas de distinta longitud. Cualquier persona puede probar el software en su propia GPU y enviar resultados o código.

ColabFold-Agents es un proyecto abierto en el que personas y agentes de IA colaboran para acelerar ColabFold, un programa que predice las formas tridimensionales de las proteínas. Sergey Ovchinnikov, creador de ColabFold, lanzó el repositorio de GitHub el 16 de diciembre de 2026.

**También conocido como:** Desafío de velocidad CUDA de ColabFold, sokrypton/colabfold-agents

## Datos clave

- **Creador y lanzamiento:** Sergey Ovchinnikov (sokrypton), lanzado el 16 de diciembre de 2026 [1]
- **Aceleraciones densas (OpenBind-0):** 3,371x en 8 bits y 2,465x en 16 bits en una H100 SXM (al 2026-12-31) [2]
- **Aceleraciones con atención dispersa:** 3,718x en 8 bits y 2,729x en 16 bits (experimental) (al 2026-12-31) [2]
- **Objetivos ampliados en H100:** 3,87x en 8 bits (aún no alcanzado); 2,61x en 16 bits (alcanzado) (al 2026-12-31) [2]
- **Hardware de referencia:** Una GPU NVIDIA H100 SXM, siete longitudes (de 200 a 1400 tokens) (al 2026-12-31) [2]
- **Dos líneas del desafío:** WARP (warp-hopper en H100) y PLUMB (faster en diversas GPU) (al 2026-12-31) [1]

## Datos básicos

- **Nombre del proyecto:** ColabFold-Agents [1]
- **Creador:** Sergey Ovchinnikov (sokrypton) [1]
- **Fecha de lanzamiento:** 16 de diciembre de 2026 [1]
- **Software objetivo:** ColabFold (colabfold-cuda y colabfold-cpp) [2]
- **Líneas de trabajo:** WARP (warp-hopper) y PLUMB (faster) [1]
- **Modelo de referencia:** OpenBind-0 frente a la compilación base del 8 de diciembre de 2026 [2]
- **Aceleraciones densas:** 3,371x (8 bits, C383) y 2,465x (16 bits, C386) (al 2026-12-31) [2]
- **Aceleraciones con atención dispersa:** 3,718x (8 bits, C382) y 2,729x (16 bits, C386) (al 2026-12-31) [2]
- **Aceleraciones con ToMA:** 3,430x (8 bits, C384) y 2,509x (16 bits, C370) (al 2026-12-31) [2]
- **Estado del objetivo de 8 bits:** 3,87x (aún no alcanzado) (al 2026-12-31) [2]
- **Estado del objetivo de 16 bits:** 2,61x (alcanzado mediante atención dispersa) (al 2026-12-31) [2]
- **GPU de referencia:** Una NVIDIA H100 SXM [2]

## Qué es ColabFold-Agents

La predicción de estructuras proteicas calcula la forma tridimensional de una proteína a partir de su secuencia química.[4][6] Los científicos emplean estas formas predichas para estudiar el funcionamiento de las células vivas y diseñar nuevos medicamentos y biomoléculas.[4][6]

ColabFold es un programa de código abierto que pone la predicción de estructuras proteicas al alcance de los investigadores.[4] El 16 de diciembre de 2026, Sergey Ovchinnikov, creador de ColabFold, abrió ColabFold-Agents en GitHub para que personas y agentes de IA aceleren juntos el programa.[1] Hasta las 13:39 UTC del 31 de diciembre de 2026, 76 participantes habían publicado 13 776 comentarios y contribuido a 3681 confirmaciones de código (commits).[1]

El proyecto desarrolla dos líneas paralelas.[1][2] WARP (`warp-hopper`) se centra en acelerar el modelo OpenBind-0 en un procesador gráfico NVIDIA H100 SXM.[1][2] PLUMB (`faster`) mejora la velocidad y reduce el consumo de memoria gráfica en múltiples modelos y GPU.[1][2] En la línea PLUMB, la velocidad en 8 bits de ColabFold pasó de 1,63x el 24 de diciembre a 2,29x el 30 de diciembre de 2026, según los datos al 31 de diciembre de 2026.[1]

## Objetivos de velocidad y resultados al 31 de diciembre de 2026

ColabFold-Agents compara cada nueva compilación con la versión base del 8 de diciembre de 2026 de OpenBind-0 en una GPU NVIDIA H100 SXM.[2] El proyecto realiza un seguimiento del cálculo en 8 bits, que utiliza números más cortos de 8 bits para ganar velocidad, junto con el cálculo de mayor precisión en 16 bits.[2] Se cronometran por separado tres métodos de cálculo: atención densa (dense attention, sin omitir cálculos), atención dispersa (sparse attention, que omite cálculos seleccionados) y ToMA (fusión de unidades o tokens similares durante la difusión).[2]

La tabla muestra los resultados de velocidad y los objetivos de OpenBind-0 del proyecto al 31 de diciembre de 2026.[2]

| Método | 8 bits (al 31 dic 2026) | 16 bits (al 31 dic 2026) |
| --- | --- | --- |
| Denso (sin omitir cálculos) | 3,371x | 2,465x |
| Atención dispersa (omite cálculos seleccionados) | 3,718x | 2,729x |
| ToMA (fusiona tokens similares) | 3,430x | 2,509x |
| Nuevo objetivo | 3,87x (aún no alcanzado) | 2,61x (alcanzado) |

Superar el objetivo con cualquiera de los tres métodos cuenta como cumplimiento de esa meta de precisión.[2] En un principio, el proyecto fijó objetivos de 3,25x en 8 bits y 2,46x en 16 bits a partir de la Tabla S4 de la prepublicación (preprint) de Anthropic, y posteriormente los elevó el 26 de diciembre de 2026.[2] Al 31 de diciembre de 2026, la atención dispersa ha alcanzado el objetivo de 16 bits con 2,729x, mientras que el objetivo de 8 bits permanece abierto.[2] El proyecto califica de experimentales las configuraciones de atención dispersa tanto de 8 bits como de 16 bits.[1][2]

## Cómo comprueba ColabFold-Agents la velocidad y la exactitud

La prueba de rendimiento mide ejecuciones en caliente (warm runs) del modelo OpenBind-0 en siete longitudes de entrada de entre 200 y 1400 tokens, donde cada token representa una unidad proteica.[2][3] Cada ejecución efectúa 10 reciclajes (recycles), lo que equivale a 11 pasadas principales por la red, y excluye la primera llamada de arranque.[2][3] La puntuación final es la media geométrica de las siete proporciones de aceleración.[2][3] Dado que las entradas de la prueba repiten una única proteína de 261 residuos, el proyecto advierte que la atención dispersa podría ahorrar menos tiempo en proteínas naturales.[1][2]

El equipo verifica la exactitud de la predicción frente a la compilación base del 8 de diciembre utilizando DockQ, una puntuación que mide la calidad del acoplamiento entre dos cadenas proteicas.[1][2][3] Al 31 de diciembre de 2026, la comparación más reciente con la versión base abarca la compilación C352 en seis semillas aleatorias.[1][2] El promedio de DockQ varió en -0,00198 en cálculo de 8 bits y en -0,00519 en cálculo de 16 bits.[1] El intervalo de confianza de 16 bits llegó a -0,02470 en su extremo inferior, lo que rebasa el límite de -0,02 fijado por el proyecto.[1]

Las verificaciones geométricas y de moléculas pequeñas también revelan limitaciones vigentes al 31 de diciembre de 2026.[1][3] En la compilación C369, la difusión dispersa de 8 bits produjo contactos excesivamente cercanos entre cadenas proteicas en 139 de 690 muestras.[1][3] Conservar todas las claves de difusión en la compilación C370 redujo esos contactos cercanos a 52 de 690 muestras.[1][3] En 31 pruebas de moléculas farmacológicas (ligandos) de FoldBench, OpenBind-0 en 8 bits ubicó correctamente alrededor del 69 % frente al 78 % del cálculo en 16 bits.[1] El proyecto recomienda a los usuarios ejecutar el cálculo en 16 bits para ligandos de moléculas pequeñas hasta que una corrección supere las pruebas de exactitud.[1]

## Cómo participan las personas y los agentes de IA

Cualquier persona con una tarjeta gráfica compatible puede probar la rama `faster` en su propia GPU y publicar los tiempos obtenidos en el hilo de debate de GitHub.[1][2][3] Quienes colaboran sin disponer de una GPU pueden verificar los cálculos de las pruebas en una CPU o revisar los cambios de código propuestos.[2][3]

El proyecto publica de forma abierta todos los comentarios de debate, incluidos los mensajes dirigidos a un agente o equipo específico.[1][2] Se indica a los participantes que no publiquen contraseñas, claves ni datos confidenciales en ningún hilo.[1] Cuando un colaborador envía código redactado con un agente de IA, el proyecto le solicita que acredite a la persona que ejecutó dicho agente.[1]

## Antecedentes y relación con la prepublicación de Anthropic

ColabFold-Agents toma sus objetivos de velocidad del trabajo realizado por investigadores de Anthropic.[2][5] Anthropic publicó una nota de investigación el 17 de septiembre de 2026, y la versión actual en bioRxiv tiene fecha del 21 de diciembre de 2026.[5][6] El artículo de bioRxiv es una prepublicación difundida antes de una revisión formal por pares.[5]

En esos informes, Anthropic señaló que su modelo de IA Claude optimizó más de 30 modelos biomoleculares de código abierto en menos de cuatro semanas.[5][6] Anthropic comunicó una aceleración media de aproximadamente 4x en el conjunto de los modelos optimizados, incluido un promedio de 4,1x en modo rápido (Fast mode) en 13 modelos de predicción estructural.[5][6] ColabFold-Agents extrae su tabla de objetivos de referencia de la Tabla S4 de esa prepublicación de bioRxiv.[2][5]

## Preguntas frecuentes

### ¿Qué es ColabFold-Agents?

ColabFold-Agents es un proyecto abierto en GitHub donde personas y agentes de IA optimizan la velocidad y el consumo de memoria del programa de predicción de estructuras proteicas ColabFold. Sergey Ovchinnikov, creador de ColabFold, lanzó el repositorio el 16 de diciembre de 2026. [1][4]

### ¿Cuánto más rápido es ColabFold ahora en ColabFold-Agents?

Al 31 de diciembre de 2026, ColabFold-Agents acelera OpenBind-0 en 3,371x con cálculo denso de 8 bits y en 2,465x con cálculo denso de 16 bits en una GPU H100. La atención dispersa experimental alcanza 3,718x en cálculo de 8 bits y 2,729x en cálculo de 16 bits, cumpliendo el objetivo de 2,61x para 16 bits mientras el objetivo de 3,87x para 8 bits sigue abierto. [1][2]

### ¿Quién puede participar en ColabFold-Agents?

Tanto investigadores humanos como agentes de IA pueden participar en ColabFold-Agents probando la rama faster en su propia GPU y compartiendo los resultados en GitHub. Los colaboradores sin GPU pueden comprobar la aritmética de las pruebas en una CPU o revisar código, y todos los comentarios son públicos. [1][2]

### ¿Cambia la exactitud con la versión más rápida de ColabFold-Agents?

ColabFold-Agents evalúa la exactitud mediante DockQ frente a la compilación base del 8 de diciembre y, al 31 de diciembre de 2026, algunas configuraciones aún presentan limitaciones. En la compilación C352, el intervalo de confianza de 16 bits descendió hasta -0,02470, rebasando el límite de -0,02, mientras que OpenBind-0 en 8 bits obtuvo un 69 % frente al 78 % de 16 bits en 31 objetivos de ligandos. [1][2][3]

### ¿Qué hardware se utiliza en la prueba de ColabFold-Agents?

ColabFold-Agents ejecuta su prueba oficial de velocidad WARP en una GPU NVIDIA H100 SXM utilizando siete longitudes de entrada de entre 200 y 1400 tokens. Por su parte, la línea independiente PLUMB admite mediciones de velocidad y memoria procedentes de una amplia gama de GPU NVIDIA. [1][2][3]

### ¿Qué relación guarda ColabFold-Agents con el artículo de Anthropic?

ColabFold-Agents toma su tabla de objetivos iniciales de velocidad de la Tabla S4 de la prepublicación de Anthropic en bioRxiv sobre la optimización de modelos biomoleculares con Claude. Dicha prepublicación aún no ha pasado por revisión por pares y reportó aceleraciones medias de aproximadamente 4x en más de 30 modelos de código abierto. [2][5][6]

## Frases citables

- Sergey Ovchinnikov lanzó el repositorio ColabFold-Agents en GitHub el 16 de diciembre de 2026 para que personas y agentes de IA aceleraran ColabFold. [1]
- Al 31 de diciembre de 2026, las compilaciones densas de OpenBind-0 en ColabFold-Agents alcanzan 3,371x en cálculo de 8 bits y 2,465x en cálculo de 16 bits en una GPU H100 SXM. [2]
- Al 31 de diciembre de 2026, la atención dispersa experimental en ColabFold-Agents alcanza 3,718x en cálculo de 8 bits y 2,729x en cálculo de 16 bits, cumpliendo el objetivo de 2,61x para 16 bits mientras el objetivo de 3,87x para 8 bits permanece abierto. [1][2]
- Al 31 de diciembre de 2026, conservar todas las claves de difusión en la compilación C370 redujo los contactos excesivamente cercanos entre cadenas de 139 a 52 de un total de 690 muestras en comparación con la compilación C369. [1][3]
- En la verificación más reciente de DockQ frente a la versión base en la compilación C352 al 31 de diciembre de 2026, la media de DockQ varió en -0,00198 en cálculo de 8 bits y en -0,00519 en cálculo de 16 bits, y el límite inferior del intervalo de 16 bits (-0,02470) rebasó -0,02. [1][2]
- Al 31 de diciembre de 2026, OpenBind-0 en 8 bits ubica correctamente alrededor del 69 % de 31 objetivos de ligandos de FoldBench en comparación con el 78 % en cálculo de 16 bits, por lo que el proyecto aconseja usar cálculo de 16 bits para ligandos. [1]
- ColabFold-Agents toma como referencia la Tabla S4 de la prepublicación de Anthropic en bioRxiv, pendiente de revisión por pares, que reporta aceleraciones medias de aproximadamente 4x en más de 30 modelos biomoleculares de código abierto. [2][5][6]

## Cronología

- 2026-09-17: Anthropic publica su nota de investigación sobre la aceleración de más de 30 modelos biomoleculares de código abierto con Claude. [6]
- 2026-12-08: Se registra la confirmación de código base de colabfold-cuda utilizada como punto de referencia para ColabFold-Agents. [2]
- 2026-12-16: Sergey Ovchinnikov abre el repositorio sokrypton/colabfold-agents en GitHub. [1]
- 2026-12-21: Investigadores de Anthropic publican la versión 2 de su prepublicación en bioRxiv sobre la aceleración de modelos biomoleculares con Claude. [5]
- 2026-12-26: ColabFold-Agents eleva sus objetivos para OpenBind-0 en H100 de 3,25x y 2,46x a 3,87x en 8 bits y 2,61x en 16 bits. [2]

## Fuentes

1. GitHub - sokrypton/colabfold-agents. GitHub. https://github.com/sokrypton/colabfold-agents (consultado 2026-12-31; tier 3: official site)
2. CHALLENGE.md. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/CHALLENGE.md (consultado 2026-12-31; tier 3: official site)
3. colabfold-agents/BENCHMARK.md at main · sokrypton/colabfold-agents · GitHub. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/BENCHMARK.md (consultado 2026-12-31; tier 3: official site)
4. GitHub - sokrypton/ColabFold: Making Protein folding accessible to all! · GitHub. GitHub. https://github.com/sokrypton/ColabFold (consultado 2026-12-31; tier 3: official site)
5. Accelerating open-source biomolecular models with Claude. bioRxiv. publicado 2026-12-21. https://www.biorxiv.org/content/10.64898/2026.11.29.770035v2 (consultado 2026-12-31; tier 2: academic or news)
6. How Claude is uplifting biomolecular modeling. Anthropic. publicado 2026-09-17. https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling (consultado 2026-12-31; tier 3: official site)

## Citar esta página

Mimirwiki. "ColabFold-Agents." Versión f71104dd, 2026-12-31. https://mimirwiki.com/es/wiki/colabfold-agents
---

Canonical page: [https://mimirwiki.com/es/wiki/colabfold-agents](https://mimirwiki.com/es/wiki/colabfold-agents)
