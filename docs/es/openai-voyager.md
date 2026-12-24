---
title: "OpenAI Voyager"
subtitle: "Programa empresarial y de investigación solo por invitación que ofrece acceso restringido a GPT-Ada"
canonical_url: https://mimirwiki.com/es/wiki/openai-voyager
language: es
page_class: entity
revision_sha256: 8a259cdf8815c6cc1feddbc22add330fca3b48c50cc87c8c180da50b38c16735
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/es/wiki/openai-voyager.md
  txt: https://mimirwiki.com/es/wiki/openai-voyager.txt
  json: https://mimirwiki.com/es/wiki/openai-voyager.json
  jsonld: https://mimirwiki.com/es/wiki/openai-voyager.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-voyager
  ko: https://mimirwiki.com/ko/wiki/openai-voyager
  ja: https://mimirwiki.com/ja/wiki/openai-voyager
  zh: https://mimirwiki.com/zh/wiki/openai-voyager
  de: https://mimirwiki.com/de/wiki/openai-voyager
  fr: https://mimirwiki.com/fr/wiki/openai-voyager
  pt: https://mimirwiki.com/pt/wiki/openai-voyager
  ru: https://mimirwiki.com/ru/wiki/openai-voyager
  it: https://mimirwiki.com/it/wiki/openai-voyager
  hi: https://mimirwiki.com/hi/wiki/openai-voyager
  ar: https://mimirwiki.com/ar/wiki/openai-voyager
---

> Canonical page: [https://mimirwiki.com/es/wiki/openai-voyager](https://mimirwiki.com/es/wiki/openai-voyager)

# OpenAI Voyager

> A través de Voyager, OpenAI restringe el acceso a GPT-Ada, un modelo de razonamiento de largo horizonte que iguala las calificaciones de riesgo Crítico en ciberseguridad y Alto en capacidades biológicas, químicas y de automejora de la IA de GPT-6.3 Astra según el Marco de Preparación (Preparedness Framework) de OpenAI. Las demostraciones abarcan el diseño de silicio, la optimización de kernels de GPU, prototipos de videojuegos jugables (21 de diciembre), el motor experimental en Rust jillclimb y estudios de animación 3D editables en Animating worlds (23 de diciembre), todo ello sin precios públicos ni disponibilidad general anunciados.

OpenAI Voyager es un programa de asociación y acceso anticipado solo por invitación lanzado el 21 de diciembre de 2026, que otorga a empresas y organizaciones de investigación preseleccionadas acceso restringido a capacidades de IA de frontera retenidas de los niveles públicos generales. Su modelo inaugural es GPT-Ada.

**También conocido como:** GPT-Ada, acceso restringido de Voyager

## Datos clave

- **Fecha de lanzamiento:** 21 de diciembre de 2026 (al 2026-12-21) [1]
- **Última demostración:** Animating worlds (23 de dic. de 2026, asistido por humanos) (al 2026-12-23) [9]
- **Modelo inaugural:** GPT-Ada (restringido, sin precio de API pública) [8]
- **Primeros socios:** AMD, Shopify, Higgsfield, Epic Games, Diode [1]
- **Repositorio jillclimb:** 674 estrellas / 47 bifurcaciones (Apache 2.0, Rust) (al 2026-12-22) [6]

## Datos básicos

- **Programa:** OpenAI Voyager [1]
- **Operador:** OpenAI [1]
- **Fecha de lanzamiento:** 21 de diciembre de 2026 [1]
- **Modelo de acceso:** Solo por invitación, evaluación caso por caso [2]
- **Primer modelo:** GPT-Ada (nombrado en honor a Ada Lovelace) [8]
- **Socios iniciales:** AMD, Shopify, Higgsfield, Epic Games, Diode Computers [1]
- **Avance de animación:** Animating worlds (23 de dic. de 2026) [9]
- **Demostración de código abierto:** openai/jillclimb (motor JS/Wasm en Rust) [4]
- **Disponibilidad general:** No anunciada (sin precios públicos) [8]

## Descripción general y acceso restringido de OpenAI Voyager

Presentado el **21 de diciembre de 2026**, **OpenAI Voyager** es un programa solo por invitación diseñado para brindar a empresas e instituciones de investigación preseleccionadas un acceso temprano y controlado a modelos de frontera que aún no se ofrecen en ChatGPT ni en la API pública.[1][8] Las organizaciones presentan su solicitud mediante un formulario de interés empresarial especificando los problemas de I+D que desean abordar.[2] Entre los socios de la primera fase citados por OpenAI se incluyen **AMD**, **Shopify**, **Higgsfield**, **Epic Games** y **Diode Computers**.[1]

OpenAI enmarca explícitamente a Voyager en torno a la gobernanza de la seguridad: al igual que GPT-6.3 Astra, **GPT-Ada** (nombrado en honor a la matemática Ada Lovelace) alcanza el umbral **Crítico** (Critical) de OpenAI para ciberseguridad y los umbrales **Altos** (High) para capacidades biológicas y químicas y automejora de la IA bajo el Marco de Preparación (Preparedness Framework).[1][8] VentureBeat señaló que mantener a GPT-Ada fuera de los niveles públicos a pesar de igualar las calificaciones formales de riesgo de GPT-6.3 Astra suscita preocupaciones sobre una economía de IA de dos niveles que favorece a las grandes corporaciones frente a los desarrolladores independientes.[8]

## Capacidades y pruebas de rendimiento de GPT-Ada en OpenAI Voyager

VentureBeat informa que GPT-Ada acepta entradas de texto, imagen, audio y video, genera texto y opera con presupuestos de razonamiento configurables además de un modo Persistente (Persistent) en tiempo simulado diseñado para ciclos de ingeniería de varios días.[8] Entre los aspectos destacados de las evaluaciones de OpenAI y las verificaciones de SemiAnalysis se incluyen el diseño de un núcleo de procesador **RISC-V (RV64GC)** de 64 bits con ejecución fuera de orden que inicia Linux en simulación (el 90 % de las ejecuciones de máximo esfuerzo cumplieron todos los criterios con un rendimiento estimado de 5,0× respecto a la referencia, frente a 2,1× de GPT-6.3 Astra), la reescritura de kernels de GPU en Kimi K3.1-Pro (SemiAnalysis estimó que los costos de hardware para tráfico equivalente caerían de 100 millones de dólares a tan solo 28 millones de dólares) y el aumento del rendimiento de procesamiento de Codex en GPT-6.3 Astra en más de un 30 % con una latencia comparable.[8]

En una publicación complementaria sobre desarrollo de videojuegos fechada el 21 de diciembre de 2026, OpenAI describió la creación de dos prototipos jugables en dos semanas con GPT-Ada: una adaptación interactiva de la película animada **CRITTERZ** (junto con Native Foreign y Amersia, lanzada como vistas previas de investigación para Mac y Windows) y un prototipo original de objetos destructibles en **Unreal Engine** (**Bite Size Town**, según CellCog) asesorado por especialistas de Epic Games.[3][11] Las citas seleccionadas de los socios en la página de lanzamiento de OpenAI incluyeron a AMD destacando resultados de diseño de silicio previamente imposibles y a un ingeniero principal de Shopify informando que el progreso de dos horas superó lo que llevaba días con modelos anteriores.[1]

## OpenAI Voyager y el motor en Rust jillclimb

Como demostración pública de ingeniería, OpenAI publicó **`openai/jillclimb`** en GitHub (creado el **16 de diciembre de 2026**; licencia Apache 2.0; **674 estrellas** y **47 bifurcaciones** al 22 de diciembre de 2026).[4][6] Construido con `#![forbid(unsafe_code)]` y `#![no_std]` sin dependencias externas, el repositorio integra intérpretes tanto de **jillclimb** (JavaScript) como de **willclimb** (WebAssembly) que cuentan con presupuestos de memoria y ejecución (fuel), futuros `Send` reanudables e instantáneas de estado versionadas.[5] OpenAI advierte que es experimental, se proporciona "tal cual" ("as is") y está excluido de su programa de recompensas por errores (bug bounty).[5]

Según OpenAI, aproximadamente **70 agentes concurrentes de GPT-Ada** colaboraron durante dos días, consumiendo **3.000 horas-agente acumuladas**, un promedio de ~270 CPU y más de 1 TiB de RAM (>12.000 horas de vCPU y casi 50.000 horas de GiB de RAM), guiados por un ingeniero que envió 2.130 palabras en 88 mensajes según VentureBeat.[1][8] Apenas tres días antes (18 de diciembre), un estudio de supervisión independiente de OpenAI advirtió que las decisiones internas de diseño de investigación de Codex se multiplicaron por 16 entre abril y noviembre, mientras que los investigadores identificaron correctamente lo que hizo su agente en decisiones importantes solo el 51 % de las veces (frente a una base aleatoria del 33 %).[7]

## Vista previa de Animating worlds de OpenAI Voyager (23 de diciembre de 2026)

El **23 de diciembre de 2026**, OpenAI publicó **Animating worlds**, una vista previa de investigación independiente de su muestra de desarrollo de videojuegos del 21 de diciembre, acompañada de un video de dos minutos publicado en X.[9][10] La página abre explícitamente con el aviso: "Lo que está a punto de ver fue creado por humanos utilizando uno de nuestros modelos Voyager" ("What you are about to see was created by humans using one of our Voyager models"), presentando las escenas como obras colaborativas entre humanos y modelos en lugar de resultados automatizados a partir de una sola instrucción.[9][10] En lugar de devolver únicamente un clip de video plano y terminado, GPT-Ada escribe código y opera herramientas 3D profesionales para construir personajes, entornos, iluminación y trayectorias de cámara como elementos editables de forma independiente que los artistas pueden revisar mediante conversación o manualmente.[9][11]

Los breves estudios de animación presentados en la página incluyen: una simulación continua de física de telas que lleva una bufanda roja desde un puesto de mercado hasta los cuernos de una cabra montés (denominada "Provenance" por Inven Global; CellCog informa de 7.488 puntos simulados); una simulación de corrientes submarinas a través de **9 millones de celdas de cuadrícula** bajo una ciudad de hielo con reflexión y refracción en superficies de cristal ("Linea"); una gota de lluvia que se desprende de una hoja simulada a una resolución de **0,14 milímetros** considerando gravedad, tensión superficial y curvatura por el viento; un nido de pájaro modelado con **cuatro tipos de fibras simuladas** dentro de una máquina oxidada; y una estación espacial en caída ("Fall") donde GPT-Ada calculó más de **12 millones de trayectorias de luz simuladas** para renderizar cómo los relámpagos iluminaban las nubes, así como la velocidad y el giro de la vela tras desprenderse.[9][10][11] Otra secuencia lleva una escena de un dinosaurio a través de **11 pasos iterativos** desde un valle al atardecer y una tormenta de lluvia hasta una cresta emplumada, un cuerno curvo, un primer plano del ojo y una armadura metálica, mientras que un estudio de audio (**The Manta Express**, 30 segundos) sincroniza efectos de sonido con los tiempos y la física en pantalla para su ajuste fino manual.[9][10]

## Elementos no confirmados de OpenAI Voyager

Al 24 de diciembre de 2026, OpenAI no ha anunciado un cronograma de disponibilidad general, precios de API pública, cantidad de parámetros ni especificaciones de ventana de contexto para GPT-Ada, ni ha finalizado los criterios públicos de elegibilidad para unirse a Voyager.[1][8][9] Tanto los prototipos de videojuegos del 21 de diciembre (cuyas vistas previas descargables son independientes del acceso al modelo GPT-Ada) como las escenas de **Animating worlds** del 23 de diciembre son vistas previas de investigación guiadas por humanos y seleccionadas por OpenAI, no evaluaciones independientes de terceros; no se han divulgado el total de horas invertidas por los artistas ni las tasas de fallo del modelo antes de producir las tomas publicadas.[3][9][11] Los testimonios de los socios y las afirmaciones anteriores sobre pruebas de rendimiento (incluidos los resultados de RISC-V, las estimaciones de costos de kernels de GPU y los resultados de FrontierMath Erdős reportados como 25/68 por VentureBeat) tampoco cuentan con una reproducción externa amplia.[1][8]

## Preguntas frecuentes

### ¿Qué es OpenAI Voyager?

OpenAI Voyager es un programa de asociación y acceso anticipado solo por invitación lanzado el 21 de diciembre de 2026 que proporciona a empresas y equipos de investigación preseleccionados acceso restringido a GPT-Ada. [1][2]

### ¿Qué mostró OpenAI en Animating worlds el 23 de diciembre de 2026?

Animating worlds muestra un adelanto de cómo los artistas colaboran con GPT-Ada para construir escenas 3D, simulaciones físicas y efectos de sonido sincronizados, manteniendo los personajes, la iluminación, las cámaras y el audio editables de forma independiente a mano o mediante instrucciones de seguimiento. [9][10]

### ¿Se crearon automáticamente las escenas de Animating worlds a partir de una sola instrucción?

No. OpenAI afirma explícitamente que las escenas mostradas fueron creadas por humanos utilizando uno de sus modelos Voyager, y que los artistas pueden revisar elementos individuales mediante conversación o edición manual. [9]

### ¿Pueden los desarrolladores adquirir acceso a GPT-Ada a través de la API pública?

No. Al 24 de diciembre de 2026, GPT-Ada no está disponible en ChatGPT ni en los niveles de la API pública, sin precios publicados ni fecha de disponibilidad general; las organizaciones deben postularse a través del formulario de interés de Voyager de OpenAI. [2][8][9]

### ¿Qué es openai/jillclimb?

Es un motor experimental de código abierto de JavaScript (jillclimb) y WebAssembly (willclimb) escrito en Rust 100 % seguro y no_std bajo licencia Apache 2.0, creado por ~70 agentes concurrentes de GPT-Ada durante dos días. Está excluido del programa de recompensas por errores de OpenAI. [1][5][6]

### ¿Qué umbrales del Marco de Preparación alcanza GPT-Ada?

OpenAI afirma que, al igual que GPT-6.3 Astra, GPT-Ada alcanza el umbral Crítico (Critical) en ciberseguridad y los umbrales Altos (High) en capacidades biológicas y químicas y en automejora de la IA. [1]

## Frases citables

- OpenAI lanzó Voyager el 21 de diciembre de 2026 como un programa solo por invitación que ofrece acceso restringido a su modelo inaugural GPT-Ada. [1][8]
- OpenAI afirma que GPT-Ada alcanza los umbrales Crítico en ciberseguridad y Alto en capacidades biológicas, químicas y de automejora de la IA bajo su Marco de Preparación (Preparedness Framework), igualando a GPT-6.3 Astra. [1]
- El 23 de diciembre de 2026, OpenAI publicó Animating worlds mostrando a GPT-Ada construyendo escenas 3D editables, simulaciones físicas y efectos de sonido sincronizados mediante código y herramientas 3D. [9][10]
- La página de Animating worlds señala explícitamente que sus escenas fueron creadas por humanos utilizando uno de los modelos Voyager de OpenAI, sin revelar precios públicos ni disponibilidad general. [9][11]
- Aproximadamente 70 agentes concurrentes de GPT-Ada construyeron openai/jillclimb durante dos días, utilizando 3.000 horas-agente, >12.000 horas de vCPU y casi 50.000 horas de GiB de RAM. [1]
- Al 22 de diciembre de 2026, el repositorio de GitHub bajo licencia Apache 2.0 openai/jillclimb (creado el 16 de diciembre de 2026) contaba con 674 estrellas y 47 bifurcaciones. [6]
- VentureBeat informó que GPT-Ada diseñó un núcleo RISC-V RV64GC capaz de iniciar Linux en simulación y SemiAnalysis estimó que las optimizaciones de kernels podrían reducir una factura de hardware de 100 millones de dólares a 28 millones de dólares. [8]
- En el estudio de supervisión de OpenAI del 18 de diciembre de 2026, los investigadores respondieron correctamente preguntas de opción múltiple sobre las decisiones clave de sus agentes el 51 % de las veces, frente a una base aleatoria del 33 %. [7]

## Cronología

- 2026-12-16: Se crea el repositorio de GitHub openai/jillclimb. [6]
- 2026-12-18: OpenAI publica su estudio de investigación sobre la supervisión humana de la investigación mediada por agentes. [7]
- 2026-12-21: OpenAI anuncia Voyager, GPT-Ada y prototipos complementarios de desarrollo de videojuegos (CRITTERZ y Unreal Engine). [1][3][8]
- 2026-12-23: OpenAI publica Animating worlds presentando estudios de sonido y animación 3D editables asistidos por humanos con GPT-Ada. [9][10]

## Fuentes

1. Introducing OpenAI Voyager. OpenAI. publicado 2026-12-21. https://openai.com/index/voyager/ (consultado 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (consultado 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. publicado 2026-12-21. https://openai.com/index/next-generation-game-development/ (consultado 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). publicado 2026-12-16. https://github.com/openai/jillclimb (consultado 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (consultado 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (consultado 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. publicado 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (consultado 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. publicado 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (consultado 2026-12-22; tier 2: academic or news)
9. Animating worlds. OpenAI. publicado 2026-12-23. https://openai.com/index/animating-worlds/ (consultado 2026-12-24; tier 3: official site)
10. "Make the dinosaur mechanical": OpenAI shows how GPT-Ada animates editable worlds. Inven Global. publicado 2026-12-23. https://www.invenglobal.com/articles/30422/make-the-dinosaur-mechanical-openai-shows-how-gpt-ada-animates-editable-worlds (consultado 2026-12-24; tier 2: academic or news)
11. GPT-Ada Makes Films You Can Still Edit. CellCog. publicado 2026-12-23. https://cellcog.ai/blog/gpt-ada-animation-film/ (consultado 2026-12-24; tier 2: academic or news)

## Citar esta página

Mimirwiki. "OpenAI Voyager." Versión 8a259cdf, 2026-12-24. https://mimirwiki.com/es/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/es/wiki/openai-voyager](https://mimirwiki.com/es/wiki/openai-voyager)
