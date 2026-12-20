---
title: "Lumo Code"
subtitle: "Agente de programación con IA de código abierto para terminal, centrado en la privacidad y desarrollado por Proton, con sede en Suiza"
canonical_url: https://mimirwiki.com/es/wiki/lumo-code
language: es
page_class: entity
revision_sha256: 677a639279fda9ba1ad3e7cfa890010aca068e76bedb31dc5e73d1b476b976ef
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/lumo-code.md
  txt: https://mimirwiki.com/es/wiki/lumo-code.txt
  json: https://mimirwiki.com/es/wiki/lumo-code.json
  jsonld: https://mimirwiki.com/es/wiki/lumo-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/lumo-code
  ko: https://mimirwiki.com/ko/wiki/lumo-code
  ja: https://mimirwiki.com/ja/wiki/lumo-code
  zh: https://mimirwiki.com/zh/wiki/lumo-code
  de: https://mimirwiki.com/de/wiki/lumo-code
  fr: https://mimirwiki.com/fr/wiki/lumo-code
  pt: https://mimirwiki.com/pt/wiki/lumo-code
  ru: https://mimirwiki.com/ru/wiki/lumo-code
  it: https://mimirwiki.com/it/wiki/lumo-code
  hi: https://mimirwiki.com/hi/wiki/lumo-code
  ar: https://mimirwiki.com/ar/wiki/lumo-code
---

> Canonical page: [https://mimirwiki.com/es/wiki/lumo-code](https://mimirwiki.com/es/wiki/lumo-code)

# Lumo Code

> Proton presentó Lumo Code el 10 de diciembre de 2026. Es un agente de programación con IA de código abierto para terminal que utiliza infraestructura en Suiza y la UE, sincroniza las sesiones con cifrado de acceso cero y aplica controles estrictos de permisos. Admite el modelo predeterminado Lumo 2.0 Max de Proton, con 50 dólares mensuales en créditos de API en Lumo Ultra, así como claves de API externas (OpenAI, OpenRouter) y servidores locales (Ollama, LM Studio).

Lumo Code es un agente de programación con IA de código abierto para terminal que Proton, con sede en Suiza, presentó el 10 de diciembre de 2026 junto con la API de Lumo compatible con OpenAI. En macOS, Windows y Linux, lee, modifica y prueba el código de un proyecto. Ofrece modos de aprobación, verificación de sesiones mediante firmas y sincronización cifrada con la cuenta.

**También conocido como:** Proton Lumo Code, 루모 코드

## Datos clave

- **Desarrollador:** Proton AG (Suiza) [1]
- **Fecha del anuncio:** 2026-12-10 [1]
- **Plataformas:** macOS, Windows y Linux (terminal y editores compatibles con ACP) [1]
- **Modelo predeterminado:** Lumo 2.0 Max (también admite claves de API propias y servidores locales) [1]
- **Modos de permisos:** ask (predeterminado), auto-edit, plan, yolo [5]

## Datos básicos

- **Nombre del producto:** Lumo Code [2]
- **Desarrollador:** Proton AG (Suiza) [1]
- **Fecha de lanzamiento:** 10 de diciembre de 2026 [1]
- **Distribución:** Código abierto (instalador de línea de comandos) [2]
- **Infraestructura (modelos Lumo):** Suiza y la Unión Europea [1]
- **Proveedores integrados:** lumo, openai, openrouter, ollama, lmstudio, mock [3]
- **Créditos de API incluidos:** 50 dólares al mes con Lumo Ultra [1]
- **Verificación de sesiones:** Registro encadenado mediante hashes y firmado con Ed25519 (lumo verify) [7]

## Descripción general de Lumo Code y lanzamiento en diciembre de 2026

Proton, empresa suiza especializada en privacidad, lanzó **Lumo Code** y la **API de Lumo** el 10 de diciembre de 2026. La empresa publicó sus herramientas internas de desarrollo como software de código abierto para macOS, Windows y Linux.[1] Lumo Code funciona dentro del directorio de un proyecto y en editores compatibles con el protocolo de cliente de agentes (Agent Client Protocol, ACP), como Zed. Lee archivos, modifica código, ejecuta comandos y pruebas, consulta las instrucciones del proyecto en `AGENTS.md` o `CLAUDE.md` y se conecta a herramientas externas como GitHub, Slack, Jira, Sentry y Proton Mail mediante servidores del protocolo de contexto de modelos (Model Context Protocol, MCP).[1] Se suma a otros agentes de programación como [OpenAI Codex](https://mimirwiki.com/es/wiki/openai-codex), [Cursor](https://mimirwiki.com/es/wiki/cursor) y [Sakana Code](https://mimirwiki.com/es/wiki/sakana-code).

Proton ofrece Lumo Code junto con la API de Lumo, compatible con OpenAI, e indica que **Lumo Ultra** incluye **50 dólares mensuales en créditos de API** que se comparten entre Lumo Code y las aplicaciones personalizadas.[1][2]

## Proveedores de modelos, planes y cifrado de Lumo Code

Proton afirma que las solicitudes que atienden los modelos Lumo (por defecto, `Lumo 2.0 Max`) se procesan en infraestructura situada en Suiza y la UE, nunca se usan para entrenar modelos y se protegen con el cifrado de extremo a extremo U2L de Proton entre el cliente y Lumo.[1][3] El inicio de sesión directo con Proton está disponible en los planes compatibles (Lumo Ultra, los planes empresariales de Lumo o Proton Visionary). Todos los planes de Lumo permiten configurar claves propias de proveedores o servidores locales. Las opciones incluyen `openai`, `openrouter`, `ollama`, `lmstudio` y un modo sin conexión denominado `mock`.[3]

Las solicitudes enviadas a proveedores externos **no** están protegidas por el cifrado U2L y se rigen por las condiciones de privacidad del proveedor correspondiente.[3] El **modo de privacidad** opcional sustituye localmente datos sensibles, como direcciones de correo electrónico, números de tarjeta y claves, por marcadores antes de enviar las solicitudes y restaura los valores originales al recibir las respuestas.[2][3]

## Modos de permisos y requisitos de aprobación de Lumo Code

Lumo Code limita la lectura y la escritura de archivos a la carpeta desde la que se inició el proyecto y ofrece cuatro modos de permisos que se alternan con `Shift+Tab`:[1][5]

| Modo | Lee archivos | Modifica archivos | Ejecuta comandos |
| --- | --- | --- | --- |
| `ask` (predeterminado) | Sí | Pide autorización | Pide autorización |
| `auto-edit` | Sí | Sí | Pide autorización |
| `plan` | Sí | No | No |
| `yolo` | Sí | Sí | Sí |

Según Proton, los comandos de alto riesgo, como `rm -rf`, `sudo`, `doas`, `curl ... \| sh`, `git push --force`, `git reset --hard`, `git clean -fdx`, `git checkout .`, `dd`, `mkfs` y `chmod 777`, siempre requieren aprobación, incluso en el modo `yolo` o después de pulsar `a` para conceder permiso durante la sesión.[5] Cuando una sesión lee contenido externo, como una página web, un resultado de MCP, una búsqueda web o la salida de un comando de red, Lumo Code pasa a solicitar confirmación antes de ejecutar comandos en la terminal, acceder a URL, efectuar llamadas MCP que no sean de solo lectura o modificar archivos. Esta medida se aplica durante el resto de la sesión para reducir el riesgo de inyección de instrucciones, con la excepción de que se pueden volver a solicitar, hasta 20 veces, los enlaces tal como aparecen en una página consultada.[5] Proton recomienda ejecutar Lumo Code en un entorno aislado, como un contenedor, una máquina virtual o un contenedor de desarrollo.[5]

## Sesiones, revisión de código y verificación mediante firmas en Lumo Code

Los registros locales de sesión se guardan en **texto plano** en `~/.lumo/sessions/<project>/`, por lo que puede leerlos cualquier persona con permiso de lectura en la carpeta personal del usuario.[6] Si el usuario ha iniciado sesión en una cuenta de Lumo y no utiliza `--no-sync`, `LUMO_NO_SYNC=1` ni `LUMO_API_KEY`, los mensajes completados se cifran en el equipo con una clave del proyecto antes de sincronizarse con la cuenta para que se puedan consultar en las aplicaciones de Lumo. Las salidas de herramientas que superan los 8 KB se recortan en las copias sincronizadas y se conservan completas en el equipo.[6] Los usuarios pueden reanudar sesiones (`lumo -c`, `lumo -r`), ramificarlas (`/fork`, `/rewind`) e intercambiar mensajes entre sesiones locales activas (`/peers`).[6]

Al pulsar `Ctrl+R` o ejecutar `/review`, se abre una vista unificada o en paralelo de los cambios realizados por el agente, con opciones para comentar en línea y revertir cambios.[7] Cada sesión mantiene un registro cuyas entradas se encadenan mediante hashes y se firman con una clave Ed25519 local (`~/.lumo/keys/device.ed25519`). El registro puede comprobarse con `lumo verify` o `/verify`. La verificación abarca los registros vinculados de los subagentes y comprueba si los archivos escritos siguen coincidiendo con lo que produjo el agente.[7]

## Aspectos de Lumo Code pendientes de confirmación

Al 20 de diciembre de 2026, todos los detalles técnicos, de cifrado y de los planes que se citan proceden exclusivamente del blog oficial de Proton, sus páginas de asistencia y sus guías para desarrolladores.[1][2][3] Siguen sin confirmarse las auditorías independientes de seguridad o privacidad que verifiquen las afirmaciones de Proton sobre el cifrado, las evaluaciones comparativas de la calidad del código frente a otros agentes en tareas reales y los posibles cambios futuros en los requisitos de acceso según la suscripción o en los niveles de créditos de API.[1][3]

## Preguntas frecuentes

### ¿Qué es Lumo Code?

Lumo Code es un agente de programación con IA de código abierto para terminal que Proton, con sede en Suiza, lanzó el 10 de diciembre de 2026 junto con la API de Lumo compatible con OpenAI. Funciona en macOS, Windows y Linux. [1]

### ¿Cómo se almacenan las sesiones de Lumo Code en el equipo y cómo se sincronizan con la cuenta?

Los registros locales de sesión se guardan en texto plano en ~/.lumo/sessions/<project>/. Las copias que se sincronizan con la cuenta se cifran en el equipo con una clave del proyecto antes de subirse. En esas copias se recortan las salidas de herramientas que superan los 8 KB. Usar --no-sync, LUMO_NO_SYNC=1 o LUMO_API_KEY desactiva la sincronización con la cuenta. [6]

### ¿Qué ocurre después de que Lumo Code lee una página web o un resultado externo de MCP?

Para reducir el riesgo de inyección de instrucciones, Lumo Code pide confirmación al usuario antes de ejecutar comandos, acceder a URL, llamar a herramientas MCP que no sean de solo lectura o modificar archivos durante el resto de la sesión, incluso en los modos auto-edit o yolo. Se pueden volver a solicitar hasta 20 veces los enlaces tal como aparecen en la página consultada. [5]

### ¿Cómo funciona lumo verify?

Cada sesión guarda entradas enlazadas mediante hashes y firmadas con una clave Ed25519 local (~/.lumo/keys/device.ed25519). Al ejecutar lumo verify, el programa comprueba si se modificaron o reordenaron las entradas, revisa los registros vinculados de los subagentes y verifica si los archivos modificados siguen coincidiendo con lo que escribió el agente. [7]

## Frases citables

- El 10 de diciembre de 2026, Proton presentó Lumo Code y la API de Lumo compatible con OpenAI como herramientas de código abierto para macOS, Windows y Linux. [1]
- Lumo Ultra incluye 50 dólares mensuales en créditos de API que se comparten entre Lumo Code y las aplicaciones personalizadas. Los planes compatibles permiten iniciar sesión directamente con Proton. [1][3]
- Proton afirma que las solicitudes a los modelos Lumo se procesan en Suiza y la UE, no se usan para entrenar modelos y están protegidas con cifrado U2L. Las solicitudes a proveedores externos se rigen por las políticas de esos proveedores. [1][3]
- Lumo Code ofrece cuatro modos de permisos (ask, auto-edit, plan y yolo) y siempre pide aprobación para comandos destructivos como rm -rf, sudo y git push --force. [5]
- Los registros locales de sesión en ~/.lumo/sessions/<project>/ se guardan en texto plano. Las copias sincronizadas con la cuenta se cifran localmente y las salidas de herramientas se limitan a 8 KB en esas copias. [6]
- Cada sesión mantiene un registro encadenado mediante hashes y firmado con una clave Ed25519 local del dispositivo. El registro se puede verificar con lumo verify. [7]
- Al 20 de diciembre de 2026, siguen sin confirmarse las auditorías independientes de privacidad, las evaluaciones comparativas de programación frente a otros agentes y los cambios futuros en los planes. [1][3]

## Cronología

- 2026-12-10: Proton anuncia Lumo Code y la API de Lumo como productos de código abierto junto con Lumo Ultra, que incluye 50 dólares al mes en créditos de API. [1]

## Fuentes

1. Lumo Code and API: Private AI for coding and building. Proton. publicado 2026-12-10. https://proton.me/blog/lumo-code-api (consultado 2026-12-20; tier 3: official site)
2. Lumo Code: Private AI coding for your terminal. Proton. https://proton.me/lumo/code (consultado 2026-12-20; tier 3: official site)
3. Lumo Code: Signing in, plans, and API keys. Proton Support. https://proton.me/support/lumo-code-signing-in-plans-and-api-keys (consultado 2026-12-20; tier 3: official site)
4. Get started with Lumo Code. Proton for Developers. https://developer.proton.me/lumo-code/guides/get-started (consultado 2026-12-20; tier 3: official site)
5. Permission modes and approvals | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/permissions (consultado 2026-12-20; tier 3: official site)
6. Resume, branch and sync sessions | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/sessions (consultado 2026-12-20; tier 3: official site)
7. Review and verify what the agent did | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/review-and-verify (consultado 2026-12-20; tier 3: official site)

## Citar esta página

Mimirwiki. "Lumo Code." Versión 677a6392, 2026-12-20. https://mimirwiki.com/es/wiki/lumo-code
---

Canonical page: [https://mimirwiki.com/es/wiki/lumo-code](https://mimirwiki.com/es/wiki/lumo-code)
