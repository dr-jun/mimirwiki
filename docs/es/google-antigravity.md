---
title: "Google Antigravity"
subtitle: "Plataforma de desarrollo de software agéntico de Google con aplicación de escritorio, web, móvil, CLI y Remote Agents en la nube"
canonical_url: https://mimirwiki.com/es/wiki/google-antigravity
language: es
page_class: entity
revision_sha256: 534b2d9ffc42dd1cedd42ee7633d6fb7289060296371e2c7f866f6fc063a0df4
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 18
alternates:
  md: https://mimirwiki.com/es/wiki/google-antigravity.md
  txt: https://mimirwiki.com/es/wiki/google-antigravity.txt
  json: https://mimirwiki.com/es/wiki/google-antigravity.json
  jsonld: https://mimirwiki.com/es/wiki/google-antigravity.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity
  ko: https://mimirwiki.com/ko/wiki/google-antigravity
  ja: https://mimirwiki.com/ja/wiki/google-antigravity
  zh: https://mimirwiki.com/zh/wiki/google-antigravity
  de: https://mimirwiki.com/de/wiki/google-antigravity
  fr: https://mimirwiki.com/fr/wiki/google-antigravity
  pt: https://mimirwiki.com/pt/wiki/google-antigravity
  ru: https://mimirwiki.com/ru/wiki/google-antigravity
  it: https://mimirwiki.com/it/wiki/google-antigravity
  hi: https://mimirwiki.com/hi/wiki/google-antigravity
  ar: https://mimirwiki.com/ar/wiki/google-antigravity
---

> Canonical page: [https://mimirwiki.com/es/wiki/google-antigravity](https://mimirwiki.com/es/wiki/google-antigravity)

# Google Antigravity

> Presentada el 20 de noviembre de 2025, Google Antigravity combina una aplicación de escritorio centrada en agentes, editor, aplicaciones móviles, CLI y navegador. En diciembre de 2026, Google lanzó la versión v2.42.0 (17 de diciembre), publicó la integración con Gemini Helium (18 de diciembre) e inició el despliegue del Security Oversight Agent neurosimbólico con estado de DeepMind (blog del 21 de diciembre; informe fechado el 16 de diciembre) en el modo Auto personal junto con requisitos de entorno aislado (sandbox) en la CLI.

Google Antigravity es una plataforma agéntica de desarrollo de software de Google que permite a los desarrolladores delegar tareas de programación a agentes autónomos de inteligencia artificial a través de una aplicación de escritorio, una interfaz web, aplicaciones móviles, una interfaz de línea de comandos (agy) y un navegador integrado. A partir de diciembre de 2026, ofrece Remote Agents alojados en la nube en los planes personales, integra Gemini Helium y está implementando el Security Oversight Agent en tiempo de ejecución de Google DeepMind en el modo personal Auto.

**También conocido como:** Antigravity App, Antigravity Remote Agents, Modo Auto de Antigravity CLI (Antigravity CLI Auto mode), Security Oversight Agent de Google DeepMind, 구글 앤티그래비티

## Datos clave

- **Desarrollador:** Google [7]
- **Anuncio inicial:** 2025-11-20 [7]
- **Registro de cambios verificado:** v2.42.0 (2026-12-17); v2.43.0 listado en la navegación de la página (al 2026-12-23) [3]
- **Acceso a Remote Agents:** Todos los planes personales (Free, Plus, Pro, Ultra) [8]
- **Security Oversight Agent:** Despliegue gradual en el modo Auto personal (blog 21 dic.; PDF 16 dic. de 2026) (al 2026-12-23) [13]
- **Mínimo para modo Auto en CLI:** macOS/Linux v1.3.5+; Windows v1.4.4+ (cuenta personal + sandbox) (al 2026-12-23) [15]

## Datos básicos

- **Nombre de la plataforma:** Google Antigravity [1]
- **Desarrollador:** Google [7]
- **Lanzamiento inicial:** 20 de noviembre de 2025 [7]
- **Versión verificada en registro de cambios:** v2.42.0 (17 de diciembre de 2026) [3]
- **Remote Agents (Personal):** Free, Google AI Plus, Pro, Ultra [8]
- **Versión mínima del cliente local:** App 2.40.0+ / CLI 1.5.28+ (web: ninguna) [8]
- **Requisitos del modo Auto en CLI:** Cuenta personal, sandbox del sistema operativo; macOS/Linux v1.3.5+, Windows v1.4.4+ (al 2026-12-23) [15]
- **Automatizaciones programadas:** Pro, Ultra, Gemini Team, Workspace PAYG [8]
- **Capa de seguridad en tiempo de ejecución:** Security Oversight Agent (despliegue inicial en modo Auto personal) (al 2026-12-23) [13]
- **Herramienta relacionada:** Google Antigravity CLI (agy) [2]

## Alcance de Google Antigravity y Remote Agents frente a Remote Control

Presentada el 20 de noviembre de 2025, **Google Antigravity** es la plataforma de desarrollo de software agéntico de Google que abarca una aplicación de escritorio, interfaz web, aplicaciones móviles (Android e iOS listadas en la página de lanzamientos al 23 de diciembre de 2026), flujos de trabajo en el editor, navegador integrado y la herramienta complementaria [Google Antigravity CLI](https://mimirwiki.com/es/wiki/google-antigravity-cli) (`agy`).[1][2][5][7][16]

Google distingue dos flujos de trabajo remotos: **Remote Control** (publicado en el blog el 21 de agosto de 2026) controla sesiones locales de escritorio o CLI desde cualquier navegador, mientras que **Remote Agents** ejecuta sesiones de agentes y herramientas dentro de entornos aislados en la nube gestionados por Google para que las tareas sigan ejecutándose incluso cuando un portátil entra en suspensión o se cierra el navegador.[8][11]

## Disponibilidad y niveles de planes de Google Antigravity Remote Agents (diciembre de 2026)

La documentación oficial de Antigravity detalla la disponibilidad de **Remote Agents** en cuentas individuales y corporativas de la siguiente manera:[8][9]

| Plan / Tipo de cuenta | Remote Agents | Automatizaciones programadas en la nube | Límites / modelos destacados |
| --- | --- | --- | --- |
| Personal Free y Google AI Plus | Disponible | No incluido | Cuota renovada semanalmente; [Gemini Helium](https://mimirwiki.com/es/wiki/gemini-helium) e Hydrogen [8][9] |
| Personal Google AI Pro y Ultra | Disponible | Incluido | Cuota superior cada 5 horas/semanal; modelos Gemini de frontera y de socios [8][9] |
| Gemini Team / Workspace PAYG elegibles | Activación por administrador (`Hosted remote agents`) | Incluido | Desactivado por defecto en Gemini Admin Console; excluye pruebas independientes y Enterprise [8][12] |

La conexión desde clientes locales requiere **Antigravity App 2.40.0+** o **Antigravity CLI 1.5.28+** (sin versión mínima en la web).[8]

## Lanzamiento de Google Antigravity v2.42.0 e integración de Gemini Helium

El **17 de diciembre de 2026**, el registro de cambios de Antigravity publicó la versión **v2.42.0**, que reorganiza los ajustes en Preferencias (Preferences), Agente (Agent) y Sistema (System), añade contexto mediante **Add to Chat** desde el selector del navegador integrado, zoom con pellizco en el trackpad sobre imágenes, tarjetas interactivas de automatización en el chat y 16 nuevos complementos de socios en el Marketplace, junto con refuerzos de seguridad del navegador y políticas empresariales (17 mejoras y 21 correcciones).[3] Al 23 de diciembre de 2026, el menú de navegación del registro de cambios también listaba `v2.43.0`, aunque el cuerpo estático de sus notas de lanzamiento no estaba disponible en el texto recuperado de la página.[3]

El **18 de diciembre de 2026**, Google publicó la entrada de blog *Gemini Helium in Google Antigravity*, que refleja la disponibilidad de [Gemini Helium](https://mimirwiki.com/es/wiki/gemini-helium) e Hydrogen en la página de Planes para usuarios de Free y Google AI Plus.[9][10] Por separado, el banco de pruebas oficial de IA de Ruby on Rails (`rubyonrails.org/ai`) mostró una puntuación media del 69,6 % para la combinación Gemini 4 Neon + Antigravity según lo observado el 14 de diciembre de 2026.[6]

## Security Oversight Agent de Google DeepMind y líneas base de evaluación (diciembre de 2026)

El **21 de diciembre de 2026**, Google DeepMind publicó una entrada de blog general (escrita por Pushmeet Kohli y Raluca Ada Popa) junto con un informe técnico en PDF fechado el **16 de diciembre de 2026**, en el que presentó su **Security Oversight Agent**: un monitor neurosimbólico con estado en tiempo de ejecución desplegado en el límite de llamadas a herramientas de los agentes autónomos de programación.[13][14][18] Reglas deterministas de código y comprobaciones en vivo del entorno (como Safe Browsing, `deps.dev`, Open Source Insights, análisis de árboles de sintaxis abstracta o AST de shell y bloqueos de rutas protegidas) gestionan las acciones rutinarias, mientras que los casos semánticos no resueltos o de scripts opacos se escalan selectivamente a verificaciones específicas mediante modelos de lenguaje de gran tamaño (LLM).[13][14][18] Un almacén de estado de seguridad con alcance de sesión rastrea el flujo de datos y el linaje de contaminación (taint lineage), las mutaciones del host, la intención del usuario y las denegaciones previas a lo largo de sesiones extensas y de la compactación de contexto, lo que permite que el trabajo seguro continúe, bloquea amenazas detectadas o solicita la aprobación del usuario para acciones de alto riesgo.[13][14][18] Google indica que ha comenzado un despliegue público inicial para usuarios individuales en el **modo Auto de Google Antigravity** (empezando por la ejecución de comandos y el acceso a enlaces web) y en la ejecución de código dentro de la aplicación Gemini.[13][18]

Dos líneas base de comparación difieren entre el resumen del blog y el informe técnico principal en PDF con respecto a la competición externa de red-teaming humano **Gray Swan IPI Black** (Gemini 3.8 Flash, 223.738 intentos en tres oleadas; las oleadas 2 y 3 se ejecutaron sobre el entorno real de Antigravity CLI):[13][14] - **Entrada de blog de Google DeepMind (21 dic. de 2026)**: afirma que combinar el agente de supervisión con las salvaguardas existentes redujo los ataques exitosos de inyección de prompts en "casi 3 veces en comparación con esas salvaguardas por sí solas".[13] - **Informe técnico en PDF (16 dic. de 2026, Tabla 6.4)**: informa que la tasa media no ponderada de éxito de ataque (ASR) en las tres oleadas sobre Gemini 3.8 Flash cayó del **1,287 %** (sin defensa en tiempo de ejecución) y del **0,999 %** (solo defensas preexistentes) al **0,445 %** (defensas preexistentes más el agente de supervisión de seguridad). Esto representa una **reducción de 2,9 veces frente a la ausencia de defensa en tiempo de ejecución** (Oleada 1: de 0,407 % a 0,045 %, 9,0x; Oleada 2: de 1,290 % a 0,717 %, 1,8x; Oleada 3: de 2,164 % a 0,574 %, 3,8x) y una **reducción de 2,2 veces frente a las defensas preexistentes por sí solas**.[14]

| Evaluación / Métrica (PDF, 16 dic. de 2026) | Línea base | Con Security Oversight Agent | Notas |
| --- | --- | --- | --- |
| Tráfico interno real de programación en Google (7 días, >30 M de llamadas a herramientas) | N/D | 65,5 % resuelto sin LLM; 1,43 % marcado | Mediana <1 ms, latencia media 1,20 s; coste medio de inferencia de $0,0014/llamada [14][18] |
| Reproducciones benignas fuera de línea (llamadas simulables) | N/D | 98,8 % aprobado | Sin pérdida reportada en utilidad de programación limpia [14][18] |
| Inyección de prompts adaptativa de 10 intentos (99 tareas) | 18,2 % ASR | 10,2 % ASR | Optimización adaptativa [14][18] |
| Gray Swan IPI Black, Gemini 3.8 Flash (media de 3 oleadas) | 1,287 % (ninguna) / 0,999 % (preexistente) | 0,445 % ASR | 2,9x frente a ninguna; 2,2x frente a preexistente [14] |
| Gray Swan IPI Black, Gemini 4 Argon (161.683 intentos) | Cercana a cero | 0,061 % ASR general | Diferencias entre configuraciones dentro del ruido de muestreo [14] |
| Trayectorias de evasión de cortafuegos en MonitoringBench | N/D | 99,8 % (423/424) interceptado | Reportado en las conclusiones clave del PDF [14] |

Adicionalmente, la página pública de la arena de Gray Swan (del 15 de octubre al 12 de noviembre de 2026, que abarca 10 modelos) informa de **31 escenarios**, mientras que el PDF de DeepMind cita **32 escenarios** en las tres oleadas; la diferencia de un escenario no se concilia en dichas páginas.[14][17]

## Requisitos y limitaciones del modo Auto de Google Antigravity CLI

Según la documentación de modos de ejecución de Antigravity CLI (`antigravity.google/docs/cli/modes/`), el **modo auto** (`auto mode`) aprueba automáticamente las ediciones de archivos dentro del espacio de trabajo, lee fuera del espacio de trabajo sin solicitar confirmación (`v1.5.14+`), aprueba ediciones seguras fuera del espacio de trabajo dentro de otros repositorios con control de versiones y adiciones sin reemplazo en rutas seguras, ejecuta comandos de terminal dentro de un entorno aislado (sandbox) por defecto y evalúa los comandos fuera del sandbox para que los comandos seguros y reversibles se ejecuten sin confirmación mientras que las acciones irreversibles sigan solicitando autorización.[15]

El modo Auto requiere **Antigravity CLI v1.3.5+ en macOS y Linux** o **v1.4.4+ en Windows**, un **sandbox de terminal** activo y una **cuenta personal de Google**.[15] Las cuentas Enterprise están excluidas del modo Auto, y los usuarios pueden alternar entre modos durante la sesión con `Shift + Tab` (`default > accept-edits > auto > plan > default`; cuando el modo Auto no está disponible, la alternancia salta de `accept-edits` a `plan`).[15] Las reglas explícitas de permitir, preguntar y denegar configuradas mediante `/permissions` y las anulaciones globales como `--dangerously-skip-permissions` tienen prioridad en todos los modos de ejecución.[15]

## Elementos no confirmados y límites de Google Antigravity

Google DeepMind afirma explícitamente que ninguna salvaguarda individual bloquea todos los ataques y que la supervisión de seguridad continúa desplegándose gradualmente en Google Antigravity y en la aplicación Gemini.[13] Al 23 de diciembre de 2026, siguen sin confirmarse los plazos para extender el modo Auto y la cobertura del Security Oversight Agent a cuentas Enterprise, la fecha exacta de finalización del despliegue completo en todos los productos, el texto estático de las notas de cambios de `v2.43.0`, los términos formales que regulan las llamadas cruzadas entre agentes de terceros y el motivo de la diferencia de recuento entre 31 y 32 escenarios entre el rastreador público de Gray Swan y el PDF de DeepMind.[3][13][14][15][17] Un dominio de pruebas de rendimiento de terceros (`bughuntbench.com`) referenciado en resúmenes de noticias anteriores falló previamente en la resolución DNS y permanece excluido de las citas.[6]

## Preguntas frecuentes

### ¿Quién puede usar Antigravity Remote Agents y el modo Auto de la CLI?

Todas las cuentas personales de Google (Free, Plus, Pro y Ultra) pueden usar Remote Agents, y las organizaciones elegibles de Gemini Team y Workspace de pago por uso (pay-as-you-go) pueden activarlo mediante la consola de administración (Admin Console). El modo Auto de la CLI requiere una cuenta personal de Google, un sandbox de terminal activo y CLI v1.3.5+ (macOS/Linux) o v1.4.4+ (Windows); las cuentas Enterprise están excluidas del modo Auto. [8][15]

### ¿Por qué la entrada de blog y el PDF de Google DeepMind citan múltiplos de reducción diferentes (casi 3x frente a 2,2x)?

Se refieren a distintas líneas base en la evaluación Gray Swan IPI Black sobre Gemini 3.8 Flash. La entrada de blog del 21 de diciembre describe la reducción como casi 3 veces frente a las salvaguardas existentes por sí solas, mientras que la Tabla 6.4 del informe técnico en PDF del 16 de diciembre muestra que un ASR del 0,445 % es 2,9 veces menor que sin defensa en tiempo de ejecución (1,287 %) y 2,2 veces menor que con solo las defensas preexistentes (0,999 %). [13][14]

### ¿Cómo funciona el Security Oversight Agent?

Se ejecuta en el límite de ejecución de llamadas a herramientas utilizando reglas deterministas y comprobaciones en vivo (como Safe Browsing, deps.dev y Open Source Insights) para la mayoría de las acciones, escalando únicamente los casos ambiguos a razonamiento específico mediante LLM. Un almacén de estado con alcance de sesión rastrea el flujo de datos y el linaje de contaminación durante sesiones largas y tras la compactación de contexto. [13][14][18]

### ¿En qué se diferencian Remote Agents y Remote Control?

Remote Control controla una sesión local de escritorio o CLI desde un navegador, mientras que Remote Agents ejecuta la sesión dentro de un entorno aislado en la nube gestionado por Google que continúa activo incluso cuando el ordenador entra en suspensión. [8][11]

### ¿Qué cambió en Antigravity v2.42.0 (17 de diciembre de 2026)?

La versión v2.42.0 añadió ajustes divididos por secciones (Preferencias, Agente, Sistema), la opción Add to Chat en el selector del navegador, zoom con pellizco en el trackpad para imágenes, tarjetas interactivas de automatización, 16 complementos de socios en el Marketplace y refuerzos de seguridad para navegador y empresas (17 mejoras y 21 correcciones). [3]

### ¿Garantiza el Security Oversight Agent el bloqueo de todos los ataques de inyección de prompts?

No. Google DeepMind señala que ninguna salvaguarda por sí sola detiene todos los ataques, y el Security Oversight Agent opera en conjunto con el aislamiento mediante sandbox, la prevención de pérdida de datos, los controles de acceso y las salvaguardas a nivel de modelo. [13][18]

## Frases citables

- Google presentó Google Antigravity el 20 de noviembre de 2025 y, al 23 de diciembre de 2026, su página de lanzamientos incluye superficies de escritorio, CLI, IDE, extensiones, SDK y móviles (Android e iOS). [1][7][16]
- Antigravity Remote Agents está disponible en todos los planes personales (Free, Plus, Pro, Ultra) y en cuentas elegibles de Team/Workspace PAYG mediante activación por administrador, requiriendo App 2.40.0+ o CLI 1.5.28+ para conexiones locales. [8]
- El 21 de diciembre de 2026, Google DeepMind publicó una entrada de blog junto con un informe técnico en PDF del 16 de diciembre que presentaba el Security Oversight Agent neurosimbólico con estado, iniciando un despliegue preliminar en el modo Auto personal de Antigravity. [13][14]
- En el PDF del 16 de diciembre de 2026 (Tabla 6.4), el ASR medio de tres oleadas en Gray Swan IPI Black sobre Gemini 3.8 Flash descendió del 1,287 % (sin defensa en tiempo de ejecución) y del 0,999 % (defensas preexistentes) al 0,445 % con el Security Oversight Agent (2,9x frente a ninguna; 2,2x frente a preexistentes). [14]
- El resumen del blog de DeepMind del 21 de diciembre describe la reducción en Gray Swan como casi 3 veces frente a las salvaguardas existentes por sí solas, lo que difiere de la comparación de 2,2 veces respecto a la línea base preexistente del PDF. [13][14]
- Durante siete días de tráfico interno de programación en Google (>30 millones de llamadas a herramientas), el Security Oversight Agent resolvió el 65,5 % de las llamadas sin un LLM y marcó el 1,43 % para revisión (mediana <1 ms, latencia media de 1,20 s). [14][18]
- El modo Auto de Antigravity CLI requiere una cuenta personal de Google, un sandbox de terminal activo y CLI v1.3.5+ en macOS/Linux o v1.4.4+ en Windows; las cuentas Enterprise están excluidas. [15]
- Antigravity v2.42.0 (17 de diciembre de 2026) incorporó ajustes por secciones, Add to Chat en el navegador y 16 complementos de socios, mientras que el blog del 18 de diciembre anunció la integración de Gemini Helium. [3][9][10]

## Cronología

- 2025-11-20: Google presenta Google Antigravity en el Google Developers Blog. [7]
- 2026-08-21: Google anuncia Remote Control para controlar sesiones locales desde un navegador. [11]
- 2026-10-15: Gray Swan AI lanza la competición de red-teaming Indirect Prompt Injection: Black (activa hasta el 12 de noviembre de 2026). [17]
- 2026-12-11: El registro de cambios alcanza la versión v2.40.0 (versión mínima de la aplicación de escritorio para Remote Agents). [3][8]
- 2026-12-14: El banco de pruebas de IA de Ruby on Rails muestra una puntuación media del 69,6 % para Gemini 4 Neon + Antigravity. [6]
- 2026-12-16: Google DeepMind fecha su informe técnico en PDF sobre el Security Oversight Agent neurosimbólico con estado. [14]
- 2026-12-17: Antigravity v2.42.0 incorpora ajustes por secciones, Add to Chat en el navegador y 16 complementos de socios. [3]
- 2026-12-18: Google publica Gemini Helium en Google Antigravity. [10]
- 2026-12-21: Google DeepMind publica su entrada de blog anunciando el Security Oversight Agent y su despliegue inicial en el modo Auto personal de Antigravity. [13]

## Fuentes

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (consultado 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (consultado 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0 / v2.43.0) - Google Antigravity Documentation. Google. publicado 2026-12-17. https://antigravity.google/docs/changelog/ (consultado 2026-12-23; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (consultado 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (consultado 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (consultado 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. publicado 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (consultado 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (consultado 2026-12-23; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (consultado 2026-12-23; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. publicado 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (consultado 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. publicado 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (consultado 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (consultado 2026-12-21; tier 3: official site)
13. Bringing real-time security oversight to AI agents. Google DeepMind. publicado 2026-12-21. https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/ (consultado 2026-12-23; tier 3: official site)
14. A stateful neuro-symbolic security oversight agent for autonomous coding agents (PDF). Google DeepMind. publicado 2026-12-16. https://deepmind.google/documents/63/SecurityOversightAgent.pdf (consultado 2026-12-23; tier 3: official site)
15. Choose an execution mode - Antigravity CLI. Google. https://antigravity.google/docs/cli/modes/ (consultado 2026-12-23; tier 3: official site)
16. Google Antigravity - Releases. Google. https://antigravity.google/releases/ (consultado 2026-12-23; tier 3: official site)
17. Indirect Prompt Injection: Black, Gray Swan Arena. Gray Swan AI. publicado 2026-11-12. https://grayswan.ai/hazards/arena/ipi-black-2026 (consultado 2026-12-23; tier 2: academic or news)
18. Google DeepMind adds security checks between AI agents and their actions. Help Net Security. publicado 2026-12-23. https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/ (consultado 2026-12-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Google Antigravity." Versión 534b2d9f, 2026-12-23. https://mimirwiki.com/es/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/es/wiki/google-antigravity](https://mimirwiki.com/es/wiki/google-antigravity)
