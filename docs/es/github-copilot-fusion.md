---
title: "GitHub Copilot Fusion"
subtitle: "Función de enrutamiento y orquestación de modelos de IA turno por turno en GitHub Copilot"
canonical_url: https://mimirwiki.com/es/wiki/github-copilot-fusion
language: es
page_class: entity
revision_sha256: 03bd4fb67351d6dd8d23c30d080341337a01042594b587e52b84bed16df5c2d6
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/github-copilot-fusion.md
  txt: https://mimirwiki.com/es/wiki/github-copilot-fusion.txt
  json: https://mimirwiki.com/es/wiki/github-copilot-fusion.json
  jsonld: https://mimirwiki.com/es/wiki/github-copilot-fusion.jsonld
translations:
  en: https://mimirwiki.com/wiki/github-copilot-fusion
  ko: https://mimirwiki.com/ko/wiki/github-copilot-fusion
  ja: https://mimirwiki.com/ja/wiki/github-copilot-fusion
  zh: https://mimirwiki.com/zh/wiki/github-copilot-fusion
  de: https://mimirwiki.com/de/wiki/github-copilot-fusion
  fr: https://mimirwiki.com/fr/wiki/github-copilot-fusion
  pt: https://mimirwiki.com/pt/wiki/github-copilot-fusion
  ru: https://mimirwiki.com/ru/wiki/github-copilot-fusion
  it: https://mimirwiki.com/it/wiki/github-copilot-fusion
  hi: https://mimirwiki.com/hi/wiki/github-copilot-fusion
  ar: https://mimirwiki.com/ar/wiki/github-copilot-fusion
---

> Canonical page: [https://mimirwiki.com/es/wiki/github-copilot-fusion](https://mimirwiki.com/es/wiki/github-copilot-fusion)

# GitHub Copilot Fusion

> Evolucionado a partir de la vista previa de investigación Project HydraFusion de GitHub y lanzado con disponibilidad general para todos los planes de Copilot el 7 de diciembre de 2026, Copilot Fusion sustituye la selección fija de un solo modelo por niveles de esfuerzo elegidos por el usuario: Standard, High o Max (además de un modo automático Fusion Fast en el chat en línea de VS Code). GitHub informó que Copilot Fusion Max ocupó el primer lugar en el Artificial Analysis Coding Agent Index con aproximadamente un tercio del costo por tarea de Claude Code con Opus 5.5 (max), y alcanzó una tasa de resolución del 71,2 % en Terminal-Bench 4.1 bajo las condiciones de evaluación publicadas por GitHub.

GitHub Copilot Fusion es una función de enrutamiento y orquestación multimodelo en GitHub Copilot que selecciona automáticamente el modelo de IA, el flujo de trabajo y el nivel de razonamiento en cada turno de una tarea de programación agéntica según el nivel de esfuerzo elegido por el usuario.

**También conocido como:** Copilot Fusion, Project HydraFusion

## Datos clave

- **Desarrollador:** GitHub [1]
- **Disponibilidad general:** 7 de diciembre de 2026 (todos los planes de GitHub Copilot) [1]
- **Niveles seleccionables:** Fusion Standard, Fusion High, Fusion Max [2]
- **Nombre clave anterior:** Project HydraFusion (vista previa el 28 de octubre de 2026) [1]
- **Referencia publicada:** 71,2 % en Terminal-Bench 4.1 (evaluación de GitHub) [1]

## Datos básicos

- **Desarrollador:** GitHub [1]
- **Producto principal:** GitHub Copilot [2]
- **Fecha de lanzamiento general:** 7 de diciembre de 2026 [1]
- **Disponibilidad:** Todos los planes de GitHub Copilot [1]
- **Niveles de esfuerzo:** Standard, High, Max (+ Fast interno) [2]
- **Modelos locales en vista previa:** MAI Code 1.1 Flash, Qwen3.8 Flash Next [2]

## Enrutamiento de modelos turno por turno frente a selección de modelo fijo

GitHub Copilot Fusion surgió de Project HydraFusion, entró en vista previa el 28 de octubre de 2026, amplió su alcance el 17 de noviembre de 2026 y alcanzó disponibilidad general en todos los planes de GitHub Copilot el 7 de diciembre de 2026 [1][3][4].

A diferencia de elegir manualmente un único modelo de IA fijo para toda una sesión, Copilot Fusion evalúa cada turno de una tarea de programación (como leer un archivo, ejecutar pruebas, corregir una importación o resolver un error arquitectónico complejo) y enruta dinámicamente el turno hacia el modelo, el flujo de trabajo y la profundidad de razonamiento adecuados, de modo que los pasos rutinarios no generen costos de modelos de frontera mientras los pasos críticos reciben un razonamiento más sólido [1][2].

## Niveles de esfuerzo y compatibilidad con modelos locales

Los usuarios seleccionan un nivel de esfuerzo en el selector de modelos en lugar de un modelo subyacente individual [2][5]:

- **Fusion Standard**: Equilibra costo, calidad y latencia para tareas cotidianas seleccionando un modelo por tarea [2].
- **Fusion High**: Ofrece orquestación multimodelo equilibrada con ahorro moderado de tokens para tareas amplias y bien delimitadas, como correcciones de errores complejos o cambios en múltiples archivos [2].
- **Fusion Max**: Prioriza la capacidad de frontera considerando la eficiencia de tokens para tareas que exigen razonamiento profundo; su disponibilidad depende de que la política de la organización habilite los modelos subyacentes requeridos [2][6].
- **Fusion Fast**: Un nivel interno no seleccionable que se utiliza automáticamente en el chat en línea de Visual Studio Code cuando se requiere baja latencia [2].

En vista previa pública para hardware Windows compatible, los usuarios que instalen modelos locales como MAI Code 1.1 Flash o Qwen3.8 Flash Next pueden permitir que Fusion Standard enrute localmente los turnos adecuados [2].

## Benchmarks y comparaciones de costos reportados por GitHub

En su publicación de lanzamiento del 7 de diciembre de 2026, GitHub informó que Copilot Fusion Max ocupó el primer puesto en el Artificial Analysis Coding Agent Index con aproximadamente un tercio del costo por tarea de Claude Code ejecutando Claude Opus 5.5 (max) [1].

GitHub también señaló que Copilot Fusion Max logró una tasa de resolución del 71,2 % en Terminal-Bench 4.1, 5,4 puntos porcentuales por delante de Claude Opus 5.5 y Fable 5.2, con un costo un 88 % menor que Fable 5.2 y un 57 % menor que Opus 5.5 bajo la configuración de evaluación publicada [1].

## Restricciones operativas y factores reales no confirmados

GitHub Docs indica que Fusion Max puede no estar disponible si una empresa deshabilita cualquier modelo subyacente requerido para ese nivel [2][6]. Al 9 de diciembre de 2026, siguen sin confirmarse la reproducción independiente por terceros de los benchmarks publicados por GitHub, la calidad del código en repositorios específicos y el costo o la latencia reales en diversos patrones de conversación y configuraciones de políticas de modelos [1][2].

## Preguntas frecuentes

### ¿En qué se diferencia GitHub Copilot Fusion de elegir un solo modelo?

En lugar de enviar cada solicitud de una sesión a un único modelo fijo, Copilot Fusion permite elegir un nivel de esfuerzo (Standard, High o Max) y enruta automáticamente cada turno de una tarea de programación al modelo y flujo de trabajo adecuados. [1][2]

### ¿Qué planes de GitHub Copilot incluyen Copilot Fusion?

GitHub anunció el 7 de diciembre de 2026 que Copilot Fusion está disponible de forma general en todos los planes de GitHub Copilot, sujeto a las políticas de acceso a modelos de cada organización para niveles específicos como Fusion Max. [1][2]

### ¿Cuáles son los niveles de esfuerzo en Copilot Fusion?

Los usuarios pueden seleccionar Fusion Standard (equilibrio cotidiano), Fusion High (tareas complejas delimitadas o de múltiples archivos) o Fusion Max (razonamiento de frontera más profundo). Fusion Fast es un modo automático no seleccionable usado en el chat en línea de VS Code. [2]

### ¿Copilot Fusion admite modelos locales?

En vista previa pública en equipos Windows compatibles, Fusion Standard puede seleccionar automáticamente modelos instalados localmente como MAI Code 1.1 Flash o Qwen3.8 Flash Next cuando sea apropiado. [2]

## Frases citables

- GitHub Copilot Fusion evolucionó a partir de Project HydraFusion y alcanzó disponibilidad general en todos los planes de GitHub Copilot el 7 de diciembre de 2026. [1]
- Copilot Fusion permite a los usuarios elegir niveles de esfuerzo Standard, High o Max (además de un modo automático Fusion Fast en el chat en línea de VS Code) mientras enruta dinámicamente modelos y flujos de trabajo por turno. [1][2][5]
- GitHub informó que Copilot Fusion Max ocupó el puesto n.º 1 en el Artificial Analysis Coding Agent Index a aproximadamente un tercio del costo de Claude Code con Opus 5.5 (max) y alcanzó una tasa de resolución del 71,2 % en Terminal-Bench 4.1. [1]
- En vista previa pública, Fusion Standard puede utilizar modelos locales como MAI Code 1.1 Flash o Qwen3.8 Flash Next cuando resulte adecuado, y las políticas empresariales de modelos determinan la disponibilidad de Fusion Max. [2][6]

## Cronología

- 2026-10-28: GitHub presentó el enrutamiento y la orquestación inicial de modelos en Copilot Fusion mediante una vista previa en el registro de cambios. [4]
- 2026-11-17: GitHub amplió la disponibilidad de la vista previa de Copilot Fusion, los modelos compatibles y las actualizaciones de benchmarks. [3]
- 2026-12-07: GitHub anunció la disponibilidad general de Copilot Fusion en todos los planes de Copilot junto con los resultados de Terminal-Bench 4.1 y Artificial Analysis. [1][2]

## Fuentes

1. Copilot Fusion: #1 among coding agents, at one-third the cost. GitHub Blog. publicado 2026-12-07. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ (consultado 2026-12-09; tier 3: official site)
2. About GitHub Copilot Fusion. GitHub Docs. publicado 2026-12-07. https://docs.github.com/en/copilot/concepts/models/copilot-fusion (consultado 2026-12-09; tier 3: official site)
3. GitHub Copilot Fusion updates: more availability, benchmarks, and models. GitHub Changelog. publicado 2026-11-17. https://blog.github.com/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models/ (consultado 2026-12-09; tier 3: official site)
4. Route and orchestrate models with GitHub Copilot Fusion. GitHub Changelog. publicado 2026-10-28. https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/ (consultado 2026-12-09; tier 3: official site)
5. Choosing a model in the GitHub Copilot app. GitHub Docs. publicado 2026-12-07. https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model (consultado 2026-12-09; tier 3: official site)
6. Supported AI models in GitHub Copilot. GitHub Docs. publicado 2026-12-07. https://docs.github.com/en/copilot/reference/ai-models/supported-models (consultado 2026-12-09; tier 3: official site)

## Citar esta página

Mimirwiki. "GitHub Copilot Fusion." Versión 03bd4fb6, 2026-12-09. https://mimirwiki.com/es/wiki/github-copilot-fusion
---

Canonical page: [https://mimirwiki.com/es/wiki/github-copilot-fusion](https://mimirwiki.com/es/wiki/github-copilot-fusion)
