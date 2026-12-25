---
title: "Pi Roam"
subtitle: "Plataforma experimental multijugador de código abierto para agentes de IA desarrollada por Earendil"
canonical_url: https://mimirwiki.com/es/wiki/pi-roam
language: es
page_class: entity
revision_sha256: 7c5a6de8fa1ea2bdd36f65fa1d0bb02cc74a560ec51526e279d8a31792edeedf
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/es/wiki/pi-roam.md
  txt: https://mimirwiki.com/es/wiki/pi-roam.txt
  json: https://mimirwiki.com/es/wiki/pi-roam.json
  jsonld: https://mimirwiki.com/es/wiki/pi-roam.jsonld
translations:
  en: https://mimirwiki.com/wiki/pi-roam
  ko: https://mimirwiki.com/ko/wiki/pi-roam
  ja: https://mimirwiki.com/ja/wiki/pi-roam
  zh: https://mimirwiki.com/zh/wiki/pi-roam
  de: https://mimirwiki.com/de/wiki/pi-roam
  fr: https://mimirwiki.com/fr/wiki/pi-roam
  pt: https://mimirwiki.com/pt/wiki/pi-roam
  ru: https://mimirwiki.com/ru/wiki/pi-roam
  it: https://mimirwiki.com/it/wiki/pi-roam
  hi: https://mimirwiki.com/hi/wiki/pi-roam
  ar: https://mimirwiki.com/ar/wiki/pi-roam
---

> Canonical page: [https://mimirwiki.com/es/wiki/pi-roam](https://mimirwiki.com/es/wiki/pi-roam)

# Pi Roam

> Pi Roam es una plataforma multijugador experimental de código abierto para agentes de IA lanzada en alfa pública el 2026-12-21 por Earendil Inc., distinta tanto del conjunto de herramientas subyacente Pi como de la propia Earendil. Autoalojada en hardware controlado por el usuario y accesible mediante navegador, permite a los equipos compartir sesiones y complementos creados por agentes, aunque la documentación oficial señala que no es un sistema operativo convencional y carece de aislamiento (sandboxing) en su fase alfa.

Pi Roam es un espacio de trabajo y plataforma de código abierto en alfa pública, lanzado por la corporación de beneficio público con sede en Viena Earendil Inc. el 2026-12-21 para ejecutar, extender y compartir agentes de IA entre múltiples participantes y dispositivos. La documentación oficial describe a Pi Roam como un «sistema operativo y plataforma agéntico experimental», lo que significa que es un entorno de servidor y complementos autoalojado y accesible desde el navegador, en lugar de un sistema operativo de núcleo de propósito general. Pi Roam se basa en Pi, el arnés minimalista de código abierto para agentes de IA creado por Mario Zechner, así como en el entorno de ejecución Pi Durable y el sistema Chord.

**También conocido como:** Earendil Pi Roam, Sistema operativo agéntico Pi (Pi agentic OS), @earendil-works/pi-roam

## Datos clave

- **Lanzamiento de la alfa pública:** 2026-12-21 [3]
- **Desarrollador y sede:** Earendil Inc. (Corporación de beneficio público, Viena) [1]
- **Financiación semilla:** 25 millones de USD (USV, Accel, Balderton) [1]
- **Repositorio y licencia:** Monorrepositorio earendil-works/pi (apps/roam), Licencia MIT (al 2026-12-24) [7]
- **Descargas semanales de Pi Durable (según el director ejecutivo):** 2,4 millones por semana (al 2026-12-21) [1]

## Datos básicos

- **Producto:** Pi Roam (paquete @earendil-works/pi-roam) [7]
- **Estado:** Alfa pública (sistema operativo y plataforma agéntica experimental) (al 2026-12-24) [4]
- **Lanzamiento:** 2026-12-21 [3]
- **Desarrollador:** Earendil Inc. (Viena, Corporación de beneficio público) [1]
- **Dirección:** Colin Daymond Hanna (director ejecutivo, cofundador); Armin Ronacher (cofundador); Mario Zechner (creador de Pi) [1]
- **Base tecnológica:** Pi, Pi Durable y Chord [3]
- **Licencia (GitHub):** Licencia MIT en la raíz del repositorio earendil-works/pi (sin archivo LICENSE independiente dentro de apps/roam) (al 2026-12-24) [7]
- **Estrellas en GitHub (earendil-works/pi):** 129.349 (16.803 bifurcaciones) (al 2026-12-24) [7]
- **Servicio de pago opcional:** Radius (inferencia de pago y red Roaming; Roaming gratuito durante la fase alfa) [2]

## Diferencias entre Pi, Pi Roam y Earendil

Pi Roam, Pi y Earendil hacen referencia a tres elementos distintos del mismo ecosistema que no deben confundirse.[3][4]

| Entidad | Categoría | Función | Referencia |
| --- | --- | --- | --- |
| Earendil Inc. | Empresa | Corporación de beneficio público (Public Benefit Corporation) con sede en Viena, fundada en 2025 por Armin Ronacher y Colin Daymond Hanna | [1][2] |
| Pi (`earendil-works/pi`) | Conjunto de herramientas de código abierto y CLI | Arnés minimalista para agentes de IA, independiente del modelo, creado por Mario Zechner, que abarca Pi AI, Pi Durable y Pi CLI | [3][5][7] |
| Pi Roam (`apps/roam`) | Plataforma experimental | Entorno multijugador autoalojado y accesible desde navegador, lanzado en alfa pública el 2026-12-21 sobre Pi Durable y Chord | [3][4] |
| Radius | Servicio de pago opcional | Servicio comercial de Earendil que proporciona inferencia de modelos y conectividad Roaming entre dispositivos | [1][5] |

El 2026-12-21, Earendil anunció una ronda de financiación semilla de 25 millones de dólares liderada por Union Square Ventures (Fred Wilson), Accel (Daniel Levine) y Balderton Capital (Daniel Waterhouse).[1][2] Entre los inversores ángeles citados en la cobertura de prensa figuran Peter Steinberger (creador de OpenClaw), Tobi Lütke y Cal Henderson.[1][2] Según TechCrunch y BeantownMV, el creador de Pi, Mario Zechner, se incorporó a Earendil en abril de 2026, integrando Pi en la empresa como accionista principal.[1][2]

## Cómo funciona Pi Roam

La documentación oficial de Earendil define Pi Roam como un "sistema operativo y plataforma agéntica experimental", no como un sistema operativo informático convencional que reemplace a Windows, macOS o Linux.[4] Cada usuario ejecuta su propio servidor (denominado Pi) en hardware bajo su control, manteniendo las conversaciones, documentos y credenciales de forma local en lugar de en una nube de terceros.[3][4] Aplicaciones ligeras de escritorio y navegadores móviles o de escritorio se conectan a ese servidor mediante protocolos web abiertos, y los usuarios invitados pueden abrir enlaces de sesiones compartidas en un navegador sin necesidad de crear una cuenta.[2][3]

Prácticamente todo lo que va más allá de una base mínima en Pi Roam está estructurado como un complemento (plugin), incluida la aplicación integrada Coding, los tipos de documentos, las herramientas de agentes, las máquinas y los proveedores de modelos.[3][4] Los complementos son carpetas que contienen un manifiesto `plugin.json` y código, instalables mediante `pi-roam plugin install` desde paquetes npm, repositorios git o directorios locales, y los agentes con acceso a la máquina anfitriona pueden crear o modificar complementos en directo dentro de una sesión.[3][4] Earendil destaca ejemplos colaborativos como un bot interno de clasificación de incidencias, un editor temporal compartido de glifos para ediciones tipográficas, colaboración web front-end y un juego basado en navegador actualizado mediante instrucciones (prompts).[1]

El acceso dentro de Pi Roam se organiza en espacios de trabajo anidados (`Global`, espacios de trabajo de proyectos y `sessions`) que contienen elementos definidos por complementos (`things`).[4] Las personas, grupos y agentes de sesión reciben roles (`Viewer`, `Participant`, `Editor`, `Admin` o `None`) que controlan permisos como Lectura (Read), Escritura (Write) o Uso (Use) dentro de un lugar.[4] Pi Roam no reemplaza a Pi CLI, y Earendil señala que ambos productos aún no tienen una correspondencia idéntica entre sí.[3]

## Licencias y modelo de negocio de Pi y Pi Roam

En GitHub, a fecha de 2026-12-24, Pi Roam no cuenta con un repositorio independiente; su código fuente reside dentro del directorio `apps/roam` del monorrepositorio `earendil-works/pi` (versión `1.11.0` en `apps/roam/package.json`).[7] El archivo `LICENSE` en la raíz de `earendil-works/pi` corresponde a la Licencia MIT (`Copyright (c) 2026 Earendil Inc.`), mientras que `apps/roam` no contiene un archivo `LICENSE` independiente ni declara un campo `license` separado en su `package.json`.[7] A fecha de 2026-12-24, el repositorio `earendil-works/pi` contaba con 129.349 estrellas en GitHub y 16.803 bifurcaciones (forks).[7]

Pi y Pi Roam se pueden descargar y autoalojar de forma gratuita sin suscripción, mientras que Earendil opera Radius como un servicio opcional de infraestructura de pago.[2][5] Radius ofrece inferencia en múltiples modelos a través de una sola cuenta y proporciona la capa de red Roaming para acceder de forma remota a un servidor autoalojado de Pi Roam desde otros dispositivos o compartir enlaces externamente.[2][5] BeantownMV informó que Roaming es gratuito durante la alfa pública y que el director ejecutivo, Colin Daymond Hanna, planea añadir copias de seguridad, almacenamiento y computación remota más adelante, manteniendo Pi Roam funcional sin necesidad de Radius.[2] En TechCrunch, Hanna también afirmó que Pi Durable, lanzado en octubre de 2026 para agentes de larga ejecución recuperables ante fallos, se descarga 2,4 millones de veces por semana; esa cifra de descargas es una afirmación declarada por el director ejecutivo sin una auditoría independiente citada en el artículo.[1]

## Investigaciones y pruebas de rendimiento sobre el arnés Pi

Dos evaluaciones externas publicadas en 2026 examinaron el arnés (harness) subyacente Pi (no la plataforma multijugador Pi Roam lanzada el 2026-12-21):[8][9]

- **Prueba de rendimiento interna de Databricks (2026-07-08):** Databricks construyó un banco de pruebas interno de programación a partir de solicitudes de extracción (pull requests) fusionadas y escritas por humanos en su base de código de varios millones de líneas que abarca Python, Go, TypeScript, Scala y Rust, calificando las soluciones mediante pruebas reservadas en lugar de un juez basado en LLM.[9] Databricks informó que ejecutar el mismo modelo con el mismo esfuerzo de razonamiento en diferentes arneses (`Claude Code`/`Codex` frente a `Pi`) produjo diferencias en el coste por tarea superiores a 2× en algunos casos con una calidad similar, señalando que Pi enviaba aproximadamente 3× menos contexto por turno.[9]
- **Preimpresión de HarnessTax (`arXiv:2612.05657`, 2026-12-03):** Los investigadores Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, Ion Stoica y Matei Zaharia evaluaron ocho modelos en tres arneses (Claude Code, Codex y Pi) a través de cuatro bancos de pruebas (SWE-bench Lite, Terminal-Bench 2.0, Terminal-Bench 4.0 y Terminal-Bench Science 0.1).[8] En esta preimpresión no revisada por pares, Claude Code costó 2,1× más que Pi al ejecutar Claude Fable 5 en Terminal-Bench 4.0, sin una brecha estadísticamente detectable en la tasa de éxito; los autores atribuyeron gran parte del coste adicional a las instrucciones del sistema (system prompts), definiciones de herramientas no utilizadas y contexto acumulado reenviado en cada llamada al modelo.[8]

TechCrunch también informó que empresas como DeepSeek, Cloudflare, Vercel y Hugging Face desarrollan sobre Pi, mientras que Microsoft, Salesforce, Nvidia y Adobe lo han integrado.[1] Esos resultados de rendimiento se aplican a cargas de trabajo de programación de un solo usuario en el arnés Pi y no miden el rendimiento del servidor multiusuario de Pi Roam.[8][9]

## Limitaciones de la alfa pública de Pi Roam

Earendil enumera varias limitaciones en el lanzamiento de la alfa pública de Pi Roam del 2026-12-21:[2][3]

- **Sin aislamiento (sandboxing) de agentes:** Los agentes se ejecutan actualmente con acceso total a la máquina anfitriona (descrito por Earendil como "yolo mode" o modo sin restricciones). Los roles (`Viewer`, `Participant`, `Editor`, `Admin`) restringen a qué pueden acceder los usuarios y agentes dentro de Pi Roam, no lo que un agente puede ejecutar en una terminal (shell) en la máquina anfitriona.[3][4]
- **Brechas entre plataformas:** La compilación de escritorio para Windows es experimental y está menos avanzada que la de macOS, y todavía no existe una aplicación de escritorio para Linux, aunque la aplicación web funciona en navegadores móviles y de escritorio.[3]
- **Funciones ausentes y paridad con la terminal:** Pi Roam aún no incluye copias de seguridad integradas ni tareas programadas, y todavía no iguala la interfaz de terminal de Pi CLI.[3]

A fecha de 2026-12-24, no se han confirmado los precios comerciales para las futuras funciones de Radius (copias de seguridad, almacenamiento, computación remota), las certificaciones de seguridad empresarial ni las pruebas de rendimiento independientes del propio Pi Roam.[2]

## Preguntas frecuentes

### ¿Es Pi Roam un sistema operativo convencional?

No. La documentación oficial denomina a Pi Roam un "sistema operativo y plataforma agéntica experimental". Se trata de un servidor autoalojado accesible desde el navegador y un entorno de complementos construido sobre Pi Durable y Chord, en lugar de un sistema operativo con núcleo (kernel) que sustituya a Windows, macOS o Linux. [3][4]

### ¿Cómo se relacionan Pi, Pi Roam y Earendil?

Earendil Inc. es la corporación de beneficio público con sede en Viena responsable del ecosistema. Pi es el conjunto minimalista de herramientas de código abierto para agentes de IA y CLI creado por Mario Zechner (quien se unió a Earendil en abril de 2026). Pi Roam es una plataforma multijugador independiente en fase alfa pública lanzada el 2026-12-21 sobre Pi Durable y Chord. [1][3]

### ¿Tiene Pi Roam su propio repositorio de GitHub y licencia?

A fecha de 2026-12-24, Pi Roam se encuentra dentro del directorio `apps/roam` del monorrepositorio `earendil-works/pi` en lugar de en un repositorio independiente. La raíz del repositorio cuenta con la Licencia MIT (`Copyright (c) 2026 Earendil Inc.`), y `apps/roam` no tiene un archivo `LICENSE` separado. [7]

### ¿Qué evaluaron realmente los estudios de HarnessTax y Databricks?

Ambos estudios evaluaron el arnés subyacente Pi en lugar de Pi Roam. El 2026-07-08, Databricks informó diferencias de más de 2× en el coste por tarea en algunos casos de pruebas internas de solicitudes de extracción (PR) entre Claude Code/Codex y Pi utilizando el mismo modelo y esfuerzo. La preimpresión de HarnessTax del 2026-12-03 (`arXiv:2612.05657`) informó que Claude Code costó 2,1× más que Pi con Claude Fable 5 en Terminal-Bench 4.0 sin una brecha estadísticamente detectable en la tasa de éxito. [8][9]

### ¿Cuenta Pi Roam con aislamiento (sandboxing) en la alfa pública?

No. Earendil indica que los agentes en la versión alfa del 2026-12-21 se ejecutan con acceso total a la máquina anfitriona sin aislamiento. Los roles dentro de Pi Roam controlan el acceso a los objetos del espacio de trabajo, no lo que un agente puede ejecutar en una terminal del sistema anfitrión. [2][3]

## Frases citables

- El 2026-12-21, la corporación de beneficio público con sede en Viena Earendil Inc. lanzó Pi Roam en alfa pública junto con una ronda semilla de 25 millones de dólares liderada por USV, Accel y Balderton. [1][3]
- La documentación oficial describe Pi Roam como un "sistema operativo y plataforma agéntica experimental" que funciona como un servidor autoalojado accesible mediante navegadores web. [4]
- El creador de Pi, Mario Zechner, se unió a Earendil en abril de 2026, mientras que Armin Ronacher es cofundador y Colin Daymond Hanna es director ejecutivo. [1][2]
- El director ejecutivo de Earendil, Colin Daymond Hanna, declaró a TechCrunch que Pi Durable se descarga 2,4 millones de veces por semana. [1]
- El código fuente de Pi Roam reside en `apps/roam` dentro del repositorio de GitHub `earendil-works/pi`, que utiliza la Licencia MIT en su raíz. [7]
- En la preimpresión de HarnessTax del 2026-12-03 (`arXiv:2612.05657`), Claude Code costó 2,1× más que Pi al ejecutar Claude Fable 5 en Terminal-Bench 4.0, sin una diferencia estadísticamente detectable en la tasa de éxito. [8]

## Cronología

- 2025-08-09: Se crea el repositorio de GitHub `earendil-works/pi`. [7]
- 2026-04: Mario Zechner, creador de Pi, se une a Earendil junto con Pi. [1][2]
- 2026-07-08: Databricks publica su prueba de rendimiento interna de agentes de programación comparando arneses como Pi, Claude Code y Codex. [9]
- 2026-12-03: Los investigadores presentan la preimpresión HarnessTax (`arXiv:2612.05657`) comparando Claude Code, Codex y Pi en cuatro bancos de pruebas. [8]
- 2026-12-21: Earendil lanza Pi Roam en alfa pública y anuncia una ronda de financiación semilla de 25 millones de dólares. [1][3]

## Fuentes

1. Earendil releases Pi Roam, an open source agentic operating system. TechCrunch. publicado 2026-12-21. https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/ (consultado 2026-12-24; tier 2: academic or news)
2. Earendil raises $25 million seed and opens Pi Roam to public testing. Seed Stories (Beantown Media Ventures). publicado 2026-12-21. https://beantownmv.com/earendil-25m-seed-pi-roam/ (consultado 2026-12-24; tier 2: academic or news)
3. Pi Goes Roaming | Earendil. Earendil. publicado 2026-12-21. https://earendil.com/posts/pi-roam/ (consultado 2026-12-24; tier 3: official site)
4. Pi Roam · Pi · Earendil Docs. Earendil. publicado 2026-12-21. https://docs.earendil.com/pi/latest/roam (consultado 2026-12-24; tier 3: official site)
5. Pi: the agent harness that's yours. Earendil. https://pi.dev/ (consultado 2026-12-24; tier 3: official site)
6. Pi Roam: craft anything, with anyone, anywhere. Earendil. https://pi.dev/roam (consultado 2026-12-24; tier 3: official site)
7. GitHub - earendil-works/pi. GitHub / Earendil. https://github.com/earendil-works/pi (consultado 2026-12-24; tier 3: official site)
8. HarnessTax: How Much Does the Harness Matter for Coding Agents?. arXiv. publicado 2026-12-03. https://arxiv.org/abs/2612.05657 (consultado 2026-12-24; tier 2: academic or news)
9. Benchmarking Coding Agents on Databricks' Multi-Million Line Codebase. Databricks. publicado 2026-07-08. https://www.databricks.com/blog/benchmarking-coding-agents-databricks-multi-million-line-codebase (consultado 2026-12-24; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Pi Roam." Versión 7c5a6de8, 2026-12-24. https://mimirwiki.com/es/wiki/pi-roam
---

Canonical page: [https://mimirwiki.com/es/wiki/pi-roam](https://mimirwiki.com/es/wiki/pi-roam)
