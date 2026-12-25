---
title: "n8n Werk"
subtitle: "Espacio de trabajo de escritorio de código abierto (Apache-2.0) para codificación con agentes (vista previa de investigación) de n8n Labs"
canonical_url: https://mimirwiki.com/es/wiki/n8n-werk
language: es
page_class: entity
revision_sha256: a5535ec66c1ebea04ecb5708fe032a981bd5735e4abb37f6de7c0f0047a033ea
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/n8n-werk.md
  txt: https://mimirwiki.com/es/wiki/n8n-werk.txt
  json: https://mimirwiki.com/es/wiki/n8n-werk.json
  jsonld: https://mimirwiki.com/es/wiki/n8n-werk.jsonld
translations:
  en: https://mimirwiki.com/wiki/n8n-werk
  ko: https://mimirwiki.com/ko/wiki/n8n-werk
  ja: https://mimirwiki.com/ja/wiki/n8n-werk
  zh: https://mimirwiki.com/zh/wiki/n8n-werk
  de: https://mimirwiki.com/de/wiki/n8n-werk
  fr: https://mimirwiki.com/fr/wiki/n8n-werk
  pt: https://mimirwiki.com/pt/wiki/n8n-werk
  ru: https://mimirwiki.com/ru/wiki/n8n-werk
  it: https://mimirwiki.com/it/wiki/n8n-werk
  hi: https://mimirwiki.com/hi/wiki/n8n-werk
  ar: https://mimirwiki.com/ar/wiki/n8n-werk
---

> Canonical page: [https://mimirwiki.com/es/wiki/n8n-werk](https://mimirwiki.com/es/wiki/n8n-werk)

# n8n Werk

> n8n Werk (n8n-io/werk) es un espacio de trabajo de escritorio gratuito y de código abierto (Apache-2.0) en vista previa de investigación de n8n Labs, independiente de la plataforma principal de n8n y de n8n Assistant. Creado el 10 de diciembre de 2026, el repositorio en TypeScript alcanzó 750 estrellas, 65 forks y 1.785 commits al 25 de diciembre de 2026, con la versión v0.1.103 (2026-12-25). Incluye hilos paralelos con Git worktrees, revisión humana previa a la fusión, diagramas visuales y prototipos interactivos, bots autónomos en segundo plano y uso de modelos propios. El PR #246 para Windows x64 y WSL 2 se fusionó el 24 de diciembre de 2026, y v0.1.103 ofrece instaladores para macOS, Linux AppImage y Windows setup.exe. Los Términos de uso oficiales indican que no restringen los derechos de Apache-2.0.

n8n Werk (github.com/n8n-io/werk) es un espacio de trabajo de escritorio de código abierto para agentes de codificación desarrollado por n8n Labs (n8n GmbH, Berlín) y lanzado en diciembre de 2026 bajo la licencia Apache License 2.0 como una vista previa temprana de investigación. Independiente de la plataforma principal de automatización de flujos de trabajo basada en nodos de n8n, Werk ejecuta su propio arnés de agentes (agent harness) personalizable, hilos paralelos de codificación basados en árboles de trabajo de Git (Git worktrees), resultados visuales de diagramas y prototipos, y bots autónomos recurrentes utilizando las propias claves o suscripciones de proveedores de modelos del usuario.

**También conocido como:** Werk, n8n-io/werk, 엔에이트엔 워크

## Datos clave

- **Desarrollador / Estado:** n8n Labs (n8n GmbH, Berlín); vista previa temprana de investigación [5]
- **Licencia / Términos:** Apache License 2.0; los Términos de Werk no restringen los derechos de Apache-2.0 [5]
- **Última versión (2026-12-25):** v0.1.103 (2026-12-25T13:24Z; macOS, Linux AppImage, Windows setup.exe) (al 2026-12-25) [2]
- **Métricas en GitHub (2026-12-25):** 750 estrellas, 65 forks, 1.785 commits, 30 incidencias abiertas (TypeScript) (al 2026-12-25) [1]
- **Windows x64 (PR #246):** Fusionado el 2026-12-24T22:15Z (incluido a partir de v0.1.102) (al 2026-12-25) [6]

## Datos básicos

- **Nombre del producto:** n8n Werk (repositorio: n8n-io/werk) [1]
- **Desarrollador:** n8n Labs / n8n GmbH (Novalisstr. 10, Berlín, Alemania) [5]
- **Etapa de desarrollo:** Vista previa de investigación (research preview) [5]
- **Creación del repositorio:** 10 de diciembre de 2026 [1]
- **Lenguaje principal:** TypeScript [1]
- **Licencia del código fuente:** Apache License 2.0 [1]
- **Última versión:** v0.1.103 (25 de diciembre de 2026) (al 2026-12-25) [2]
- **Instantánea de GitHub (2026-12-25):** 750 estrellas, 65 forks, 1.785 commits (al 2026-12-25) [1]
- **Artefactos de versión (v0.1.103):** macOS (.dmg/.zip), Linux x86_64 (.AppImage), Windows x64 (-setup.exe), CLI (.tgz) [2]

## Distinción respecto a la plataforma principal de automatización de n8n

n8n Werk es un **producto independiente** de la plataforma consolidada de automatización de flujos de trabajo basada en nodos de n8n y de `n8n Assistant` (que construye, ejecuta y corrige flujos de trabajo de n8n a partir de instrucciones en lenguaje natural para equipos Enterprise autoalojados).[8] Desarrollado por **n8n Labs** como una **vista previa de investigación** temprana, Werk es un espacio de trabajo de escritorio autónomo centrado en la ingeniería de software y la codificación con agentes, en lugar de nodos de flujo de trabajo de arrastrar y soltar.[5][7][8]

El repositorio de GitHub `n8n-io/werk` lo describe como "un espacio de trabajo de agentes de código abierto con su propio arnés SoTA y bots autónomos" ("an open-source agent workspace with its own SoTA harness and autonomous bots").[1] ("SoTA" es una descripción propia del proyecto y no una afirmación evaluada mediante pruebas comparativas independientes).

## Capacidades clave y enfoque de traer el propio modelo

Según el repositorio del proyecto y la cobertura independiente de Create With (`2026-12-21`) y AIAgentsList, Werk combina varias capacidades dentro de una sola aplicación de escritorio:[1][7][8]

- **Hilos paralelos con árboles de trabajo de Git (Git worktrees):** Los usuarios pueden ejecutar múltiples tareas de codificación en paralelo dentro de árboles de trabajo de Git aislados y revisar los cambios propuestos antes de aceptarlos en la base de código.[7][8]
- **Arnés de agentes personalizable:** A diferencia de las envolturas (wrappers) vinculadas estrictamente a agentes externos de línea de comandos (CLI), Werk ejecuta su propio arnés de agentes que los desarrolladores pueden modificar.[1][7][8]
- **Artefactos visuales y bots autónomos:** Los hilos pueden generar diagramas y prototipos interactivos junto con el código, y las tareas recurrentes pueden delegarse a bots autónomos en segundo plano.[1][7][8]
- **Trae tu propio modelo (bring your own model):** Los usuarios conectan sus propias claves de API o suscripciones de proveedores de modelos (como acceso a Claude o ChatGPT).[7][8]

## Licencia Apache-2.0 y Términos de uso de Werk

El código fuente de `n8n-io/werk` se distribuye bajo la licencia **Apache License 2.0**.[1] Junto a ella, n8n GmbH mantiene los **Términos de uso de Werk** (*Werk Terms of Use*, actualizados por última vez el **21 de diciembre de 2026**), que rigen el uso de Werk tal como lo distribuye n8n y cualquier servicio que n8n opere para él.[5] Los Términos establecen explícitamente que **"nada en estos Términos restringe los derechos que otorga dicha licencia"** ("nothing in these Terms restricts the rights that licence grants"), confirmando que los derechos sobre el código fuente bajo Apache-2.0 permanecen sin restricciones.[5]

## Lanzamientos de diciembre de 2026, métricas del repositorio y PR #246

Al **25 de diciembre de 2026** (`23:00 UTC`), el repositorio `n8n-io/werk` (creado el 10 de diciembre de 2026) registra **750 estrellas**, **65 forks**, **30 incidencias abiertas** y **1.785 commits**, publicando versiones diarias a un ritmo rápido:[1][2]

| Hito / Versión | Marca de tiempo (UTC) | Detalles destacados |
| --- | --- | --- |
| **v0.1.100** | 2026-12-23 09:52 | Corrección del menú contextual de diagramas, perfil de AppArmor para Linux AppImage en Ubuntu 24.04+, telemetría `worktree_created` [4] |
| **v0.1.101** | 2026-12-24 12:49 | Actualizaciones continuas de escritorio y núcleo previas a la fusión de soporte para Windows [3] |
| **PR #246 fusionado** | 2026-12-24 22:15 | Fusión de la **base para Windows x64**, adaptadores de plataforma, prueba de humo de CI, entorno aislado restringido (restricted sandbox) de Windows y núcleo de WSL 2 [6] |
| **v0.1.102** | 2026-12-24 22:39 | Primera versión que incorpora los archivos instaladores para Windows x64 del PR #246 [2] |
| **v0.1.103 (última)** | 2026-12-25 13:24 | Mejoras en la experiencia de desarrollo (DX) para creación de mods y acceso MCP de solo lectura, optimizaciones de rendimiento multiplataforma, activador de revisión en tablero; incluye `mac.dmg`, `linux-x86_64.AppImage` y `setup.exe` [2] |

Cabe señalar que algunos listados anteriores en directorios de terceros (como AIAgentsList) aún describen a Werk como limitado a equipos Mac con Apple Silicon y Linux sin soporte para Windows, lo cual refleja el estado previo a la fusión del PR #246 el 24 de diciembre de 2026 y a las versiones posteriores con instalador para Windows.[2][6][7]

## Elementos no confirmados y limitaciones de la vista previa de investigación

Al 25 de diciembre de 2026, los siguientes aspectos permanecen sin confirmar en las fuentes citadas:

- **Hoja de ruta alojada o empresarial:** No hay un calendario de lanzamiento ni precios confirmados para una edición alojada, en la nube o empresarial gestionada de n8n Werk.[7]
- **Auditorías de seguridad y pruebas comparativas independientes:** No se ha confirmado ninguna auditoría de seguridad de terceros ni pruebas comparativas (benchmarks) independientes de codificación que evalúen el arnés de Werk frente a agentes de codificación competidores.[7]
- **Estabilidad en producción:** Tanto los Términos oficiales como los listados independientes designan a Werk como una **vista previa de investigación** temprana, y no como una versión estable con soporte para producción.[5][7][8]

## Preguntas frecuentes

### ¿En qué se diferencia n8n Werk de la plataforma principal de automatización de n8n?

n8n Werk es un espacio de trabajo de escritorio independiente diseñado para la codificación paralela con agentes de IA, arneses personalizados, prototipos visuales y bots autónomos, a diferencia de la herramienta de automatización de flujos de trabajo basada en nodos de n8n o de n8n Assistant. [1][8]

### ¿Qué licencia utiliza n8n Werk y la restringen los Términos de uso?

El código fuente está licenciado bajo Apache License 2.0. Los Términos de uso de Werk de n8n GmbH (actualizados el 21 de diciembre de 2026) establecen explícitamente que nada en los Términos restringe los derechos otorgados por la licencia Apache-2.0. [1][5]

### ¿Es n8n Werk compatible con Windows?

Sí. El PR #246, que añade la base para Windows x64, adaptadores de plataforma, un entorno aislado restringido y soporte central para WSL 2, se fusionó el 24 de diciembre de 2026, y la versión v0.1.103 (25 de diciembre de 2026) distribuye un instalador setup.exe para Windows junto con las compilaciones para macOS y Linux AppImage. [2][6]

### ¿Cuál es la última versión y la actividad en GitHub de n8n Werk al 25 de diciembre de 2026?

Al 25 de diciembre de 2026 (23:00 UTC), la última versión es la v0.1.103 (publicada a las 13:24 UTC), y el repositorio registra 750 estrellas, 65 forks, 30 incidencias abiertas y 1.785 commits. [1][2]

### ¿Está n8n Werk listo para su uso empresarial en producción?

No; tanto los términos oficiales de n8n como las reseñas independientes describen a Werk como una vista previa temprana de investigación. Aún no se ha confirmado ningún calendario de lanzamiento comercial alojado para equipos ni una auditoría de seguridad de terceros. [5][7][8]

## Frases citables

- n8n Werk (github.com/n8n-io/werk) es un espacio de trabajo de escritorio de código abierto bajo Apache-2.0 para codificación con agentes (en vista previa de investigación) de n8n Labs, independiente de la plataforma principal de automatización de flujos de trabajo de n8n. [1][5][8]
- Los Términos de uso de Werk de n8n (actualizados el 21 de diciembre de 2026) establecen explícitamente que nada en los Términos restringe los derechos otorgados por Apache License 2.0. [5]
- Al 25 de diciembre de 2026, n8n-io/werk cuenta con 750 estrellas, 65 forks, 1.785 commits y su última versión es la v0.1.103 (publicada el 2026-12-25T13:24Z). [1][2]
- El PR #246 (base para Windows x64, adaptadores de plataforma, prueba de humo de CI y núcleo de WSL 2) se fusionó el 24 de diciembre de 2026, y la versión v0.1.103 incluye instaladores para macOS, Linux x86_64 AppImage y Windows setup.exe. [2][6]
- Al 25 de diciembre de 2026, no se ha confirmado ninguna auditoría de seguridad independiente de terceros, prueba comparativa de codificación ni calendario de lanzamiento de una versión comercial alojada para n8n Werk. [7]

## Cronología

- 2026-12-10: Se creó el repositorio en TypeScript n8n-io/werk en GitHub bajo la licencia Apache-2.0. [1]
- 2026-12-21: Create With cubrió el lanzamiento de código abierto de n8n Werk y n8n actualizó los Términos de uso de Werk. [5][8]
- 2026-12-23: Se publicó la versión v0.1.100 con soporte AppArmor para Linux AppImage y correcciones de interfaz; se abrió el PR #246 para Windows x64. [4][6]
- 2026-12-24: Se publicó la versión v0.1.101 (12:49 UTC), se fusionó el PR #246 (base para Windows x64 y WSL 2) (22:15 UTC) y se lanzó la versión v0.1.102 (22:39 UTC). [2][3][6]
- 2026-12-25: Se publicó la versión v0.1.103 (13:24 UTC) con mejoras en la creación de mods, acceso MCP de solo lectura e instaladores multiplataforma. [2]

## Fuentes

1. n8n-io/werk Repository. GitHub (n8n Labs). publicado 2026-12-10. https://github.com/n8n-io/werk (consultado 2026-12-25; tier 3: official site)
2. Releases (latest v0.1.103) · n8n-io/werk. GitHub (n8n Labs). publicado 2026-12-25. https://github.com/n8n-io/werk/releases (consultado 2026-12-25; tier 3: official site)
3. Release n8n Werk 0.1.101. GitHub (n8n Labs). publicado 2026-12-24. https://github.com/n8n-io/werk/releases/tag/v0.1.101 (consultado 2026-12-25; tier 3: official site)
4. Release n8n Werk 0.1.100. GitHub (n8n Labs). publicado 2026-12-23. https://github.com/n8n-io/werk/releases/tag/v0.1.100 (consultado 2026-12-25; tier 3: official site)
5. n8n Werk Terms of Use. n8n GmbH. publicado 2026-12-21. https://n8n.io/legal/werk-terms-of-use/ (consultado 2026-12-25; tier 3: official site)
6. PR #246: Windows x64 foundation, platform adapters, CI smoke test, and WSL 2 core. GitHub (n8n Labs). publicado 2026-12-24. https://github.com/n8n-io/werk/pull/246 (consultado 2026-12-25; tier 3: official site)
7. n8n Werk: Open-Source Agent Workspace (Research Preview). AIAgentsList. https://www.aiagentslist.io/agents/n8n-werk (consultado 2026-12-25; tier 2: academic or news)
8. n8n Open-Sources n8n Werk for Parallel Agent Coding. Create With. publicado 2026-12-21. https://createwith.com/tool/n8n/updates/n8n-open-sources-n8n-werk-for-parallel-agent-coding (consultado 2026-12-25; tier 2: academic or news)

## Citar esta página

Mimirwiki. "n8n Werk." Versión a5535ec6, 2026-12-25. https://mimirwiki.com/es/wiki/n8n-werk
---

Canonical page: [https://mimirwiki.com/es/wiki/n8n-werk](https://mimirwiki.com/es/wiki/n8n-werk)
