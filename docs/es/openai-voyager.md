---
title: "OpenAI Voyager"
subtitle: "Programa de acceso restringido solo por invitación para empresas e investigación, que ofrece acceso controlado a GPT-Ada"
canonical_url: https://mimirwiki.com/es/wiki/openai-voyager
language: es
page_class: entity
revision_sha256: 790a8e397e127d961618b2ca9737436acdc6606930be2a598b8b57e10c46bb71
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> A través de Voyager, OpenAI restringe el acceso a GPT-Ada, un modelo de razonamiento de horizonte largo que se evaluó junto con GPT-6.3 Astra en los umbrales Critical de ciberseguridad y High de capacidades biológicas, químicas y de automejora de la IA, según su Marco de Preparación (Preparedness Framework). Entre las demostraciones de lanzamiento figuran el diseño de silicio, la optimización de kernels de GPU, prototipos de videojuegos 3D (CRITTERZ y Unreal Engine) y jillclimb, un motor experimental de JavaScript en Rust seguro, creado por unos 70 agentes concurrentes en dos días.

OpenAI Voyager es un programa de colaboración y acceso anticipado solo por invitación, lanzado el 21 de diciembre de 2026, que concede a empresas y organizaciones de investigación previamente evaluadas acceso restringido a capacidades de IA de vanguardia que no se ofrecen en los niveles de uso público. Su modelo inaugural es GPT-Ada.

**También conocido como:** GPT-Ada, Acceso restringido de Voyager

## Datos clave

- **Fecha de lanzamiento:** 21 de diciembre de 2026 (al 2026-12-21) [1]
- **Modelo inaugural:** GPT-Ada (restringido, sin precio público de API) [8]
- **Socios iniciales:** AMD, Shopify, Higgsfield, Epic Games, Diode [1]
- **Repositorio jillclimb:** 674 estrellas / 47 bifurcaciones (Apache 2.0, Rust) (al 2026-12-22) [6]
- **Umbrales de riesgo:** Critical en ciberseguridad; High en capacidades biológicas/químicas y automejora recursiva (RSI) [1]

## Datos básicos

- **Programa:** OpenAI Voyager [1]
- **Operador:** OpenAI [1]
- **Fecha de lanzamiento:** 21 de diciembre de 2026 [1]
- **Modelo de acceso:** Solo por invitación, con evaluación caso por caso [2]
- **Primer modelo:** GPT-Ada (en honor a Ada Lovelace) [8]
- **Socios iniciales:** AMD, Shopify, Higgsfield, Epic Games, Diode Computers [1]
- **Demostración de código abierto:** openai/jillclimb (motor Rust para JS/Wasm) [4]
- **Disponibilidad general:** No anunciada (sin precios públicos) [8]

## Visión general de OpenAI Voyager y acceso restringido

Presentado el **21 de diciembre de 2026**, **OpenAI Voyager** es un programa solo por invitación diseñado para dar a empresas e instituciones de investigación previamente evaluadas acceso anticipado y controlado a modelos de vanguardia que todavía no se ofrecen en ChatGPT ni en la API pública.[1][8] Las organizaciones solicitan participar mediante un formulario de interés empresarial en el que especifican los problemas de I+D que quieren abordar.[2] Entre los socios de la primera oleada que cita OpenAI figuran **AMD**, **Shopify**, **Higgsfield**, **Epic Games** y **Diode Computers**.[1]

OpenAI enmarca explícitamente Voyager en la gobernanza de la seguridad: al igual que GPT-6.3 Astra, **GPT-Ada** (nombrado en honor a la matemática Ada Lovelace) alcanza el umbral **Critical** en ciberseguridad y los umbrales **High** en capacidades biológicas y químicas y en automejora de la IA, según el Marco de Preparación de OpenAI.[1][8] VentureBeat señaló que mantener GPT-Ada fuera de los niveles públicos, pese a igualar las calificaciones formales de riesgo de GPT-6.3 Astra, suscita preocupaciones sobre una economía de la IA de dos niveles que favorece a las grandes corporaciones frente a los desarrolladores independientes.[8]

## Capacidades y evaluaciones comparativas de GPT-Ada en OpenAI Voyager

VentureBeat informa de que GPT-Ada acepta entradas de texto, imagen, audio y vídeo, genera texto y opera con presupuestos de razonamiento configurables, además de un modo Persistent de tiempo simulado diseñado para ciclos de ingeniería de varios días.[8] Entre los resultados destacados de las evaluaciones de OpenAI y de las comprobaciones de SemiAnalysis figuran el diseño de un núcleo de procesador **RISC-V (RV64GC)** de 64 bits con ejecución fuera de orden que arranca Linux en simulación (el 90 % de las ejecuciones con máximo esfuerzo cumplió todos los criterios, con un rendimiento estimado de 5,0× la referencia, frente a 2,1× de GPT-6.3 Astra); la reescritura de kernels de GPU sobre Kimi K3.1-Pro (SemiAnalysis estimó que el coste equivalente del hardware de tráfico bajaría de 100 millones de dólares a tan solo 28 millones); y un aumento de más del 30 % en el rendimiento de Codex con GPT-6.3 Astra, con una latencia comparable.[8]

En una publicación complementaria sobre desarrollo de videojuegos, OpenAI describió la creación, en dos semanas y con GPT-Ada, de dos prototipos jugables: una adaptación interactiva de la película animada **CRITTERZ** (con Native Foreign y Amersia, publicada como vistas previas de investigación para Mac y Windows) y un prototipo original de objetos destructibles en **Unreal Engine**, basado en la orientación de especialistas de Epic Games.[3] Entre las citas de socios que aparecen en la página de lanzamiento de OpenAI figuran la de AMD, que destacó resultados de diseño de silicio antes imposibles, y la de un ingeniero de Shopify, que indicó que dos horas de progreso superaron a días de trabajo con modelos anteriores.[1]

## OpenAI Voyager y el motor Rust jillclimb

Como demostración técnica pública, OpenAI publicó **`openai/jillclimb`** en GitHub (creado el **16 de diciembre de 2026**; licencia Apache 2.0; **674 estrellas** y **47 bifurcaciones** a 22 de diciembre de 2026).[4][6] Desarrollado con `#![forbid(unsafe_code)]` y `#![no_std]`, y sin dependencias externas, el repositorio incluye los intérpretes **jillclimb** (JavaScript) y **willclimb** (WebAssembly), con presupuestos de combustible y memoria, futuros `Send` reanudables e instantáneas de estado versionadas.[5] OpenAI advierte que se trata de un proyecto experimental, ofrecido «tal cual» y excluido de su programa de recompensas por errores.[5]

Según OpenAI, unos **70 agentes GPT-Ada concurrentes** colaboraron durante dos días, consumiendo **3000 horas-agente acumuladas**, con una media de unas 270 CPU y más de 1 TiB de RAM (más de 12 000 horas-vCPU y casi 50 000 horas-GiB de RAM), guiados por un ingeniero que envió 2130 palabras en 88 mensajes, según VentureBeat.[1][8] Apenas tres días antes (18 de diciembre), un estudio de supervisión separado de OpenAI advirtió que las decisiones internas de diseño de investigación de Codex crecieron 16 veces entre abril y noviembre, y que los investigadores identificaron correctamente lo que hizo su agente en decisiones importantes solo en el 51 % de los casos (frente a una referencia aleatoria del 33 %).[7]

## Elementos no confirmados de OpenAI Voyager

A 22 de diciembre de 2026, OpenAI no ha anunciado un calendario de disponibilidad general, precios de API pública, número de parámetros ni especificación de ventana de contexto para GPT-Ada.[1][8] Los testimonios de AMD, Shopify, Higgsfield, Epic Games y Diode Computers aparecen en la página promocional de lanzamiento de OpenAI y no son auditorías independientes de evaluaciones de terceros.[1] La reproducción externa de las afirmaciones sobre el RISC-V, la reducción de costes de los kernels de GPU y los resultados de Erdős en FrontierMath (que VentureBeat informa como 25/68) sigue siendo limitada fuera de las divulgaciones de los proveedores citadas y de los comentarios de SemiAnalysis.[8]

## Preguntas frecuentes

### ¿Qué es OpenAI Voyager?

OpenAI Voyager es un programa de colaboración y acceso anticipado solo por invitación, lanzado el 21 de diciembre de 2026, que ofrece a empresas y equipos de investigación previamente evaluados acceso restringido a GPT-Ada. [1][2]

### ¿Pueden los desarrolladores comprar GPT-Ada a través de la API pública?

No. A 22 de diciembre de 2026, GPT-Ada no está disponible en ChatGPT ni en los niveles de API pública, y no se han publicado precios ni una fecha de disponibilidad general. Las organizaciones deben solicitar acceso mediante el formulario de interés de Voyager de OpenAI. [2][8]

### ¿Qué es openai/jillclimb?

Es un motor experimental de código abierto para JavaScript (jillclimb) y WebAssembly (willclimb), escrito en Rust 100 % seguro y no_std bajo licencia Apache 2.0, y creado por unos 70 agentes GPT-Ada concurrentes durante dos días. Está excluido del programa de recompensas por errores de OpenAI. [1][5][6]

### ¿Qué umbrales del Marco de Preparación cumple GPT-Ada?

OpenAI afirma que, al igual que GPT-6.3 Astra, GPT-Ada cumple el umbral Critical en ciberseguridad y los umbrales High en capacidades biológicas y químicas y en automejora de la IA. [1]

### ¿Quiénes son los socios iniciales del lanzamiento de Voyager?

La página de lanzamiento de OpenAI cita a AMD, Shopify, Higgsfield, Epic Games y Diode Computers como participantes tempranos de Voyager. [1]

## Frases citables

- OpenAI lanzó Voyager el 21 de diciembre de 2026 como un programa solo por invitación que ofrece acceso restringido a su modelo inaugural, GPT-Ada. [1][8]
- OpenAI afirma que GPT-Ada cumple los umbrales Critical en ciberseguridad y High en capacidades biológicas, químicas y de automejora de la IA según su Marco de Preparación, igualando a GPT-6.3 Astra. [1]
- Unos 70 agentes GPT-Ada concurrentes construyeron openai/jillclimb en dos días, usando 3000 horas-agente, más de 12 000 horas-vCPU y casi 50 000 horas-GiB de RAM. [1]
- A 22 de diciembre de 2026, el repositorio de GitHub openai/jillclimb, con licencia Apache 2.0 y creado el 16 de diciembre de 2026, tenía 674 estrellas y 47 bifurcaciones. [6]
- VentureBeat informó que GPT-Ada diseñó en simulación un núcleo RISC-V RV64GC capaz de arrancar Linux, y SemiAnalysis estimó que las optimizaciones de kernels podrían reducir una factura de hardware de 100 millones de dólares a 28 millones. [8]
- En el estudio de supervisión de OpenAI del 18 de diciembre de 2026, los investigadores respondieron correctamente el 51 % de las preguntas de opción múltiple sobre las decisiones clave de sus agentes, frente a una referencia aleatoria del 33 %. [7]

## Cronología

- 2026-12-16: Se crea el repositorio de GitHub openai/jillclimb. [6]
- 2026-12-18: OpenAI publica su estudio de investigación sobre la supervisión humana de la investigación mediada por agentes. [7]
- 2026-12-21: OpenAI anuncia Voyager, GPT-Ada y los prototipos complementarios de desarrollo de videojuegos (CRITTERZ y Unreal Engine). [1][3][8]

## Fuentes

1. Introducing OpenAI Voyager. OpenAI. publicado 2026-12-21. https://openai.com/index/voyager/ (consultado 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (consultado 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. publicado 2026-12-21. https://openai.com/index/next-generation-game-development/ (consultado 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). publicado 2026-12-16. https://github.com/openai/jillclimb (consultado 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (consultado 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (consultado 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. publicado 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (consultado 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. publicado 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (consultado 2026-12-22; tier 2: academic or news)

## Citar esta página

Mimirwiki. "OpenAI Voyager." Versión 790a8e39, 2026-12-22. https://mimirwiki.com/es/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/es/wiki/openai-voyager](https://mimirwiki.com/es/wiki/openai-voyager)
