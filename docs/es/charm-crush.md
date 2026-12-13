---
title: "Crush (Charm)"
subtitle: "Agente de programación con IA multiplataforma en terminal de Charmbracelet compatible con múltiples LLM, LSP y MCP"
canonical_url: https://mimirwiki.com/es/wiki/charm-crush
language: es
page_class: entity
revision_sha256: 7169efd89132ace9ef8d918329f76b1a70ea2b09f6c6cdf2d9c429838be96f31
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/charm-crush.md
  txt: https://mimirwiki.com/es/wiki/charm-crush.txt
  json: https://mimirwiki.com/es/wiki/charm-crush.json
  jsonld: https://mimirwiki.com/es/wiki/charm-crush.jsonld
translations:
  en: https://mimirwiki.com/wiki/charm-crush
  ko: https://mimirwiki.com/ko/wiki/charm-crush
  ja: https://mimirwiki.com/ja/wiki/charm-crush
  zh: https://mimirwiki.com/zh/wiki/charm-crush
  de: https://mimirwiki.com/de/wiki/charm-crush
  fr: https://mimirwiki.com/fr/wiki/charm-crush
  pt: https://mimirwiki.com/pt/wiki/charm-crush
  ru: https://mimirwiki.com/ru/wiki/charm-crush
  it: https://mimirwiki.com/it/wiki/charm-crush
  hi: https://mimirwiki.com/hi/wiki/charm-crush
  ar: https://mimirwiki.com/ar/wiki/charm-crush
---

> Canonical page: [https://mimirwiki.com/es/wiki/charm-crush](https://mimirwiki.com/es/wiki/charm-crush)

# Crush (Charm)

> Distribuido como un binario enlazado estáticamente para sistemas macOS, Linux, Windows, Android y BSD, Crush se ejecuta de forma predeterminada en una interfaz de usuario de terminal (TUI) y admite automatización sin interfaz (headless), cambio de modelo a mitad de sesión y múltiples sesiones por proyecto. Lanzado en su versión v1.0.0 el 10 de diciembre de 2026 (UTC), Crush incorporó un panel de terminal interactivo con cesión del teclado al usuario (ctrl+t), compactación de contexto con preservación de la cola reciente y un sitio de documentación dedicado bajo la licencia FSL-1.1-MIT.

Crush es un agente de programación con IA basado en terminal desarrollado por Charmbracelet, Inc. que conecta los modelos de lenguaje grandes (LLM), los protocolos de servidor de lenguaje (LSP) y las herramientas del protocolo de contexto de modelo (MCP) elegidos por el desarrollador directamente con los repositorios locales y los flujos de trabajo en shell.

**También conocido como:** Crush, Charm Crush, charmbracelet/crush

## Datos clave

- **Desarrollador:** Charmbracelet, Inc. [6]
- **Lanzamiento v1.0.0:** 10 de diciembre de 2026 (15:43 UTC) [1]
- **Licencia:** FSL-1.1-MIT (MIT tras 2 años) [6]
- **Extensiones:** LSP, MCP (http/stdio/sse), Channels [2]
- **Plataformas:** macOS, Linux, Windows, BSD, Android [2]

## Datos básicos

- **Desarrollador:** Charmbracelet, Inc. [6]
- **Categoría:** Agente de programación con IA en terminal (TUI / CLI) [1]
- **Versión 1.0.0:** 10 de diciembre de 2026 UTC [1]
- **Licencia:** FSL-1.1-MIT [6]
- **Compatibilidad de modelos:** Multimodelo; API de OpenAI/Anthropic [2]
- **Documentación:** crush.charm.land [1]

## Diseño principal y ecosistema

Construido sobre el ecosistema de terminal Charm, Crush es un agente de programación enlazado estáticamente que funciona de forma predeterminada en una interfaz de usuario de terminal completa (TUI) y también permite la ejecución sin interfaz gráfica (headless).[1][2] En lugar de restringir a los desarrolladores a un único proveedor, Crush admite múltiples proveedores de LLM y API personalizadas compatibles con OpenAI o Anthropic, permitiendo cambiar de modelo en medio de una sesión sin perder el contexto de la conversación y mantener varias sesiones por proyecto.[2][3]

Crush integra protocolos de servidor de lenguaje (LSP) para ofrecer inteligencia de código, amplía sus capacidades mediante servidores del protocolo de contexto de modelo (MCP) a través de `http`, `stdio` y `sse`, y admite el envío de eventos en tiempo real a las sesiones mediante Claude Channels.[2] Cuenta con compatibilidad oficial para macOS, Linux, Windows (PowerShell y WSL), Android, FreeBSD, OpenBSD y NetBSD, con paquetes disponibles mediante Homebrew, npm, Winget, Arch AUR, FreeBSD pkg y `go install`.[2][7]

## Versión 1.0.0: terminales interactivos y compactación

Publicada el 10 de diciembre de 2026 (15:43 UTC), la versión Crush v1.0.0 introdujo un sitio de documentación dedicado (`crush.charm.land`) y un terminal interactivo acoplado sobre el editor.[1][3] A diferencia de la ejecución de comandos no interactiva anterior que podía quedar bloqueada ante solicitudes de entrada, el terminal interactivo permite que el agente opere programas como `git commit`, un REPL de Python, `gh auth login` o aplicaciones TUI a pantalla completa bajo la supervisión del usuario, o bien ceder el control del teclado al usuario mediante `ctrl+t` para introducir contraseñas, códigos de autenticación en dos pasos o mensajes de confirmación antes de devolver el control al agente.[1]

La versión 1.0.0 también renovó la compactación de contexto para sesiones prolongadas: Crush conserva literalmente la parte más reciente de la conversación (configurable mediante `compaction tail-tokens`, con un valor predeterminado del 15 % de la ventana de contexto), resume únicamente los mensajes anteriores, recorta las salidas de herramientas antiguas, muestra una tarjeta de resumen mientras guarda la transcripción completa en un archivo local y ofrece memoria opcional entre compactaciones (`observe-memory`).[1][4]

## Permisos de herramientas y licencia

De manera predeterminada, Crush solicita aprobación al usuario antes de ejecutar herramientas, y su comportamiento de permisos puede ajustarse mediante opciones de configuración para que equipos e individuos equilibren la automatización con la seguridad.[4][5]

Crush v1.0.0 se distribuye bajo la licencia Functional Source License, versión 1.1, MIT Future License (`FSL-1.1-MIT`), con derechos de autor 2025-2026 de Charmbracelet, Inc.[6] Bajo los términos de FSL-1.1-MIT, cada versión publicada pasa a estar licenciada adicionalmente bajo la licencia MIT dos años después de su fecha de lanzamiento.[6]

## Factores de rendimiento no confirmados

Las notas de lanzamiento y la documentación oficiales describen la arquitectura, las opciones de configuración y los métodos de instalación multiplataforma de Crush.[1][2][4][7] A fecha de 13 de diciembre de 2026, siguen sin confirmarse tanto los resultados de pruebas comparativas independientes de finalización de tareas entre sistemas operativos y proveedores de LLM conectados como el impacto cuantitativo de la compactación con preservación de cola en grandes bases de código multiarchivo.[1][4]

## Preguntas frecuentes

### ¿Qué es Crush de Charm?

Crush es un agente de programación con IA basado en terminal desarrollado por Charmbracelet que conecta los LLM, LSP y servidores MCP elegidos por el desarrollador con bases de código locales en macOS, Linux, Windows, Android y BSD. [1][2]

### ¿Cómo funciona el terminal interactivo en Crush v1.0.0?

Crush v1.0.0 añade un terminal interactivo real acoplado sobre el editor donde el agente puede ejecutar programas interactivos (como git commit o gh auth login) y los usuarios pueden pulsar ctrl+t en cualquier momento para asumir o devolver el control del teclado. [1]

### ¿Cómo gestiona Crush las sesiones de programación largas?

Su compactación en la versión v1.0.0 conserva literalmente la parte más reciente de la conversación (por defecto el 15 % de la ventana de contexto), resume los turnos anteriores, recorta las salidas de herramientas antiguas y guarda la transcripción completa en un archivo. [1][4]

### ¿Qué licencia utiliza Crush v1.0.0?

Crush v1.0.0 utiliza la licencia Functional Source License 1.1 con MIT Future License (FSL-1.1-MIT), bajo la cual cada versión publicada pasa a permitir adicionalmente los términos de la licencia MIT dos años después de su lanzamiento. [6]

## Frases citables

- Charmbracelet lanzó Crush v1.0.0 el 10 de diciembre de 2026 (15:43 UTC) como un agente de programación con IA multiplataforma en terminal enlazado estáticamente. [1][2]
- Crush v1.0.0 introdujo un terminal interactivo acoplado sobre el editor con cesión de teclado mediante ctrl+t entre el agente de programación y el usuario. [1]
- Crush admite el cambio de modelo a mitad de sesión entre múltiples proveedores, contexto LSP, servidores MCP (http, stdio, sse) y compactación de sesión con preservación de la cola. [1][2][4]
- Crush v1.0.0 se distribuye bajo la licencia FSL-1.1-MIT, que otorga los términos de la licencia MIT a cada versión dos años después de su publicación. [6]

## Cronología

- 2026-12-10: Charmbracelet publica Crush v1.0.0 en GitHub (15:43 UTC), incorporando terminales interactivos, compactación con preservación de cola y el sitio de documentación crush.charm.land. [1][3]

## Fuentes

1. Release v1.0.0 (charmbracelet/crush). GitHub (Charmbracelet). publicado 2026-12-10. https://github.com/charmbracelet/crush/releases/tag/v1.0.0 (consultado 2026-12-13; tier 3: official site)
2. Crush v1.0.0 README.md. GitHub (Charmbracelet). publicado 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/README.md (consultado 2026-12-13; tier 3: official site)
3. Getting Started with Crush. Charmbracelet Documentation. https://crush.charm.land/getting-started/ (consultado 2026-12-13; tier 3: official site)
4. Configuration Options and Compaction. Charmbracelet Documentation. https://crush.charm.land/configuration/options/ (consultado 2026-12-13; tier 3: official site)
5. Tool Permissions. Charmbracelet Documentation. https://crush.charm.land/configuration/permissions/ (consultado 2026-12-13; tier 3: official site)
6. Crush v1.0.0 LICENSE.md (FSL-1.1-MIT). GitHub (Charmbracelet). publicado 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/LICENSE.md (consultado 2026-12-13; tier 3: official site)
7. Installation Guide. Charmbracelet Documentation. https://crush.charm.land/installation/ (consultado 2026-12-13; tier 3: official site)

## Citar esta página

Mimirwiki. "Crush (Charm)." Versión 7169efd8, 2026-12-13. https://mimirwiki.com/es/wiki/charm-crush
---

Canonical page: [https://mimirwiki.com/es/wiki/charm-crush](https://mimirwiki.com/es/wiki/charm-crush)
