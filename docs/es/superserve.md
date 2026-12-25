---
title: "Superserve"
subtitle: "Plataforma de entornos aislados (sandbox) basada en microVMs de Firecracker con SDKs, CLI y servidor MCP de código abierto bajo licencia Apache-2.0 para agentes de IA de larga duración"
canonical_url: https://mimirwiki.com/es/wiki/superserve
language: es
page_class: entity
revision_sha256: b5f4213d6c1eecca537babcfa8f5745d3f7502cac82acf094d9258fd69652dd6
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/superserve.md
  txt: https://mimirwiki.com/es/wiki/superserve.txt
  json: https://mimirwiki.com/es/wiki/superserve.json
  jsonld: https://mimirwiki.com/es/wiki/superserve.jsonld
translations:
  en: https://mimirwiki.com/wiki/superserve
  ko: https://mimirwiki.com/ko/wiki/superserve
  ja: https://mimirwiki.com/ja/wiki/superserve
  zh: https://mimirwiki.com/zh/wiki/superserve
  de: https://mimirwiki.com/de/wiki/superserve
  fr: https://mimirwiki.com/fr/wiki/superserve
  pt: https://mimirwiki.com/pt/wiki/superserve
  ru: https://mimirwiki.com/ru/wiki/superserve
  it: https://mimirwiki.com/it/wiki/superserve
  hi: https://mimirwiki.com/hi/wiki/superserve
  ar: https://mimirwiki.com/ar/wiki/superserve
---

> Canonical page: [https://mimirwiki.com/es/wiki/superserve](https://mimirwiki.com/es/wiki/superserve)

# Superserve

> Según el sitio web y el repositorio de GitHub de Superserve, la plataforma está dirigida a entornos de agentes como Claude Code, Codex, Cursor, OpenCode, Hermes y OpenClaw mediante máquinas virtuales aisladas facturadas como un servicio gestionado desde $20/mes (además de una prueba gratuita limitada). El repositorio Apache-2.0 abarca los SDKs de cliente, la CLI, el servidor MCP y el código de la consola, pero no el entorno de ejecución del servidor Firecracker alojado. Las pruebas de rendimiento y las afirmaciones de cumplimiento normativo provienen de materiales del proyecto y no han sido auditadas de forma independiente en las fuentes revisadas.

Superserve es una plataforma de entorno aislado en la nube basada en microVM de Firecracker para agentes de inteligencia artificial (IA) de larga duración, que ofrece discos persistentes, pausa y reanudación con conservación del estado de la máquina virtual, bifurcación de instantáneas, reglas de salida y un intermediario de secretos con intercambio de credenciales. Su repositorio público de GitHub (superserve-ai/superserve) está licenciado bajo Apache-2.0 y distribuye los SDK de TypeScript y Python, la interfaz de línea de comandos (CLI), el servidor del Protocolo de Contexto de Modelos (MCP), la consola web y la documentación.

**También conocido como:** superserve-ai/superserve, @superserve/sdk, @superserve/cli, @superserve/mcp

## Datos clave

- **Alcance de código abierto / Licencia:** Apache-2.0 (SDKs, CLI, servidor MCP, consola, documentación; no incluye el entorno de ejecución del servidor) [1]
- **Lenguajes de SDK compatibles:** TypeScript (@superserve/sdk 0.15.0) y Python (superserve 0.15.0, Python >=3.9) [2]
- **Paquetes de CLI / MCP:** @superserve/cli (2.0.0) y @superserve/mcp (0.8.0) [1]
- **Precios gestionados (sitio web):** Prueba gratuita limitada; planes de pago desde $20/mes ($20 de uso incluidos) (al 2026-12-23) [3]
- **Despliegue en VPC:** VPC en AWS, GCP o Azure (incorporación para socios iniciales; sin entorno de ejecución público autoalojado) [3]
- **Repositorio de GitHub:** 533 estrellas, 63 bifurcaciones (creado el 10 de oct. de 2025; última actualización el 22 de dic. de 2026) (al 2026-12-23) [1]

## Datos básicos

- **Nombre del proyecto:** Superserve [3]
- **Repositorio:** github.com/superserve-ai/superserve [1]
- **Licencia del repositorio:** Apache License 2.0 [1]
- **Pila tecnológica del monorrepositorio:** Espacios de trabajo de Bun, Turborepo, uv, consola en Next.js 16, documentación con Mintlify [2]
- **SDKs:** TypeScript (@superserve/sdk), Python (superserve) [2]
- **Virtualización (según el sitio):** MicroVMs de Firecracker en servidores físicos (bare-metal) con almacenamiento NVMe [3]
- **Integraciones de agentes (sitio):** Claude Code, Codex, Cursor, LangChain, OpenCode, Kilo Code, Hermes, OpenClaw, Agno [3]
- **Estado de cumplimiento (según el sitio):** Declara cumplimiento con HIPAA; SOC 2 Tipo II en auditoría (al 2026-12-23) [3]
- **Sitio web:** https://www.superserve.ai/ [3]

## Descripción general y alcance del código abierto

**Superserve** es una plataforma de entornos aislados (sandbox) en la nube diseñada para agentes de inteligencia artificial (IA) de larga duración que requieren entornos persistentes a lo largo de interacciones, días o semanas.[3] Según el sitio web del proyecto y su ficha en directorios de productos, cada entorno aislado se ejecuta como una **microVM de Firecracker** (una tecnología de virtualización ligera) sobre servidores físicos (bare-metal) respaldados por almacenamiento NVMe, separándolo de otros entornos aislados y del equipo local del desarrollador.[3][7]

La inspección del repositorio público de GitHub (`superserve-ai/superserve`, creado el 10 de octubre de 2025; con 533 estrellas y 63 bifurcaciones al 23 de diciembre de 2026) muestra una distinción importante en su alcance:[1][2] - **Qué es código abierto (Apache-2.0)**: `packages/` contiene `cli` (`@superserve/cli`), `mcp` (`@superserve/mcp`), `python-sdk` (`superserve`, Python >=3.9), `sdk` (`@superserve/sdk`), `ui`, `tailwind-config` y `typescript-config`; `apps/` contiene `console` (panel de control en Next.js 16), `mcp` y `ui-docs`; además de `docs/` (Mintlify) y pruebas de extremo a extremo, todo gestionado con espacios de trabajo de Bun, Turborepo y uv.[1][2] Asimismo, el sitio web del proyecto indica que los "SDKs de TypeScript y Python, la CLI y el servidor MCP están en GitHub bajo licencia Apache-2.0".[3] - **Qué no está en el repositorio público**: El hipervisor alojado de microVMs de Firecracker y el entorno de ejecución del servidor del plano de control no figuran en el repositorio.[1] Para infraestructura privada, el sitio web describe la opción **"Desplegar en su propia VPC"** ("Deploy in your own VPC") en AWS, GCP o Azure para un grupo reducido de socios iniciales, en lugar de ofrecer documentación de código abierto para el autoalojamiento.[3]

## Características, servidor MCP y controles de seguridad (afirmaciones del proyecto)

Según el sitio web de Superserve, anuncios en su blog y resúmenes en directorios de terceros, la plataforma ofrece las siguientes capacidades:[3][4][6][7] - **Pausa, reanudación y bifurcación de instantáneas**: Al pausar, se guarda un punto de control en disco de la memoria, los procesos en ejecución y el estado del sistema de archivos, y se detiene la facturación de cómputo durante la inactividad; los comandos posteriores o las llamadas a `connect()` reanudan el entorno aislado. Las instantáneas permiten crear bifurcaciones independientes a partir de un estado preparado compartido para ejecuciones o evaluaciones en paralelo.[3][7] - **Redes programables**: Admite listas de permiso y denegación de salida (egress) por CIDR y dominio, registro de solicitudes HTTP/HTTPS salientes (permitidas, bloqueadas o fallidas) y URLs de vista previa públicas o protegidas mediante tokens.[3][7] - **Intermediario de secretos (secrets broker)**: Las descripciones del blog del proyecto y de mercados digitales indican que las claves de API no se colocan directamente dentro del entorno aislado; en su lugar, las variables de entorno contienen tokens proxy, y las credenciales reales se intercambian en el borde de la red únicamente para hosts salientes aprobados, auditando su uso.[4][7] - **Interfaces e integraciones**: Admite TypeScript, Python, API REST, CLI (`superserve mcp serve`) y `@superserve/mcp` (documentado en CorpusIQ para configuraciones MCP por stdio mediante `SUPERSERVE_API_KEY` o inicio de sesión con la CLI a través de `~/.superserve/config.json`).[3][6] Las publicaciones del blog realizadas entre mayo y noviembre de 2026 describen integraciones con evaluaciones de Harbor/Terminal-Bench, Cursor Cloud Agents, Phaser, Claude Managed Agents, Hermes y OpenClaw.[4] - **Declaraciones de precios y cumplimiento**: Superserve señala que los usuarios pueden comenzar con una prueba gratuita limitada (sin necesidad de tarjeta), con planes de pago a partir de **$20/mes** que incluyen $20 de uso, además de los niveles Pro y Enterprise.[3] Su sitio web afirma que **"cumple con HIPAA"** ("HIPAA compliant"), tiene **"SOC 2 Tipo II en auditoría"** ("SOC 2 Type II in audit") y enlaza a un centro de confianza.[3]

## Versiones de paquetes y comparaciones no verificadas

Al 23 de diciembre de 2026, la rama `main` del repositorio de GitHub registra `@superserve/sdk` **0.15.0**, `superserve` para Python **0.15.0**, `@superserve/cli` **2.0.0** y `@superserve/mcp` **0.8.0**.[1] Una publicación comunitaria anterior en daily.dev (14 de mayo de 2026) hacía referencia a una versión anterior del SDK, la `0.6.0`.[5]

La página principal de Superserve muestra un gráfico de latencia de arranque atribuido a **"ComputeSDK, 23 de oct. de 2026"** ("ComputeSDK, Oct 23, 2026") que indica la mediana de tiempo desde `create()` hasta el primer comando en 100 entornos aislados concurrentes (`0.41 s` para Superserve, en comparación con los valores listados para Cloudflare `0.68 s`, Vercel `0.72 s`, Modal `1.07 s`, Daytona `1.09 s`, E2B `1.44 s` y Google Cloud Run `3.12 s`).[3] Dado que la metodología de prueba subyacente de ComputeSDK, la configuración de hardware y el conjunto de datos sin procesar no fueron abiertos ni verificados de forma independiente en esta revisión, estas cifras se registran únicamente como **afirmaciones mostradas por el proyecto**, y no como una clasificación de rendimiento establecida de manera independiente.[3]

## Limitaciones y elementos no confirmados

Al 23 de diciembre de 2026, los siguientes elementos no fueron confirmados en las fuentes revisadas:[1][3] - Auditorías de seguridad independientes realizadas por terceros sobre el aislamiento de los entornos, la resistencia a canales laterales o la certificación SOC 2 Tipo II completada (indicada por el sitio como "en auditoría").[3] - Tablas completas de precios para los niveles Pro y Enterprise, límites exactos de crédito en la prueba gratuita y términos del acuerdo de nivel de servicio (SLA).[3] - Reproducción independiente o metodología detallada detrás del gráfico de latencia de ComputeSDK mostrado en la página principal de Superserve.[3] - Código público de despliegue autoalojado o instrucciones para ejecutar el backend de Firecracker fuera del servicio gestionado de Superserve o de su modalidad de VPC para socios iniciales.[1][3]

## Preguntas frecuentes

### ¿Es de código abierto todo el backend de Superserve?

No. El repositorio de GitHub bajo licencia Apache-2.0 (superserve-ai/superserve) contiene los SDKs de TypeScript y Python, la CLI, el servidor MCP, la consola en Next.js, los paquetes de interfaz de usuario, la documentación y las pruebas. El entorno de ejecución alojado de microVMs de Firecracker y el plano de control no están incluidos en ese repositorio; el uso en nube privada se ofrece mediante la incorporación a VPC para socios iniciales. [1][2][3]

### ¿Qué lenguajes de SDK y herramientas proporciona Superserve?

El repositorio incluye TypeScript (@superserve/sdk 0.15.0), Python (superserve 0.15.0, que requiere Python 3.9 o superior), una CLI (@superserve/cli 2.0.0), un servidor MCP (@superserve/mcp 0.8.0) y una API REST. [1][2][3]

### ¿Cómo funciona el intermediario de secretos de Superserve según los materiales del proyecto?

Según el blog de Superserve y su ficha en mercados digitales, las claves de API no se almacenan directamente dentro del entorno aislado. Las variables de entorno contienen tokens proxy, y la plataforma intercambia la credencial real en el borde de la red únicamente para hosts salientes aprobados, registrando su uso. [4][7]

### ¿Se ha verificado de forma independiente que Superserve sea más rápido que E2B, Modal o Daytona?

La página principal de Superserve cita un gráfico de ComputeSDK fechado el 23 de octubre de 2026 que indica una mediana de tiempo de arranque de 0.41 s para 100 entornos aislados concurrentes. Debido a que la metodología de prueba subyacente y los datos sin procesar no fueron verificados de forma independiente en las fuentes revisadas, no está confirmado que Superserve sea más rápido que las plataformas competidoras. [3]

### ¿Qué detalles sobre precios y cumplimiento normativo declara Superserve?

Su sitio web indica una prueba gratuita limitada sin necesidad de tarjeta y planes de pago desde $20/mes (que incluyen $20 de uso), con niveles Pro y Enterprise para entornos aislados de mayor tamaño. Declara que cumple con HIPAA y que cuenta con SOC 2 Tipo II actualmente en auditoría. [3]

## Frases citables

- El repositorio de GitHub superserve-ai/superserve tiene licencia Apache-2.0 y distribuye los SDKs de TypeScript (@superserve/sdk 0.15.0) y Python (superserve 0.15.0, >=3.9), @superserve/cli (2.0.0), @superserve/mcp (0.8.0), la interfaz de la consola y la documentación, pero no el entorno de ejecución alojado del servidor Firecracker. [1][2]
- Superserve describe sus entornos aislados como microVMs de Firecracker que admiten pausa y reanudación (preservando memoria, procesos y disco), bifurcación de instantáneas, reglas de tráfico de salida por CIDR y dominio, registro de solicitudes e intercambio de credenciales en el borde. [3][4][7]
- El sitio web de Superserve indica que los planes de pago comienzan en $20/mes ($20 de uso incluidos), que el despliegue en nube privada se realiza mediante la incorporación a VPC en AWS, GCP o Azure para socios iniciales, y afirma cumplir con HIPAA además de tener SOC 2 Tipo II en auditoría. [3]
- La página principal de Superserve muestra un gráfico de latencia de arranque atribuido a ComputeSDK (23 de oct. de 2026) que registra 0.41 s para Superserve, aunque no se revisaron la metodología original ni una verificación independiente. [3]
- CorpusIQ documenta la configuración de @superserve/mcp mediante SUPERSERVE_API_KEY o inicio de sesión por CLI (~/.superserve/config.json) utilizando transporte stdio. [6]

## Cronología

- 2025-10-10: Se creó el repositorio público de GitHub superserve-ai/superserve. [1]
- 2026-05-14: daily.dev destacó el repositorio, citando la versión anterior 0.6.0 del SDK. [5]
- 2026-06-19: Superserve publicó una entrada de blog presentando el intercambio de credenciales en el borde de Superserve Secrets (tras una publicación del 12 de junio sobre la integración con Claude Managed Agents). [4]
- 2026-10-01: Superserve publicó una entrada sobre la integración para ejecutar Cursor Cloud Agents en entornos aislados de Superserve. [4]
- 2026-11-04: Superserve publicó una guía sobre la ejecución de evaluaciones de Harbor y Terminal-Bench en entornos aislados en la nube en paralelo. [4]
- 2026-12-22: Confirmación (commit) más reciente enviada a la rama main de superserve-ai/superserve (observada el 23 de dic. de 2026). [1]

## Fuentes

1. superserve-ai/superserve: Sandbox infrastructure for AI Agents. GitHub / Superserve. https://github.com/superserve-ai/superserve (consultado 2026-12-23; tier 3: official site)
2. Superserve README.md. GitHub / Superserve. https://raw.githubusercontent.com/superserve-ai/superserve/main/README.md (consultado 2026-12-23; tier 3: official site)
3. Superserve | Virtual machines for long-running agents. Superserve. https://www.superserve.ai/ (consultado 2026-12-23; tier 3: official site)
4. Blog | Superserve - Virtual machines for long-horizon agents. Superserve. https://www.superserve.ai/blog/ (consultado 2026-12-23; tier 3: official site)
5. GitHub - superserve-ai/superserve: Sandbox infrastructure for AI Agents. daily.dev. publicado 2026-05-14. https://daily.dev/posts/yba8xuinv (consultado 2026-12-23; tier 2: academic or news)
6. Superserve MCP - Sandbox Infrastructure for AI Agents. CorpusIQ Docs. https://www.corpusiq.io/docs/hermes/mcp/servers/external/superserve-mcp (consultado 2026-12-23; tier 2: academic or news)
7. Superserve: Firecracker VM Sandboxes for AI Agents, Pricing. The AI Agent Marketplace. https://theaiagentmarketplace.ai/launches/superserve (consultado 2026-12-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Superserve." Versión b5f4213d, 2026-12-23. https://mimirwiki.com/es/wiki/superserve
---

Canonical page: [https://mimirwiki.com/es/wiki/superserve](https://mimirwiki.com/es/wiki/superserve)
