---
title: "Perplexity Guardian 1 Decider"
subtitle: "Modelo de decisión de ciberseguridad que evalúa registros y sesiones de agentes de IA en busca de infracciones de políticas"
canonical_url: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
language: es
page_class: entity
revision_sha256: d8911243061648a039f45e43372306ed27234b716e7f6de99e11e523c325ac74
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider.md
  txt: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider.txt
  json: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider.json
  jsonld: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-guardian-1-decider
  ko: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
  ja: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
  zh: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
  de: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
  fr: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
  pt: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
  ru: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
  it: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
  hi: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
  ar: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
---

> Canonical page: [https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider)

# Perplexity Guardian 1 Decider

> Lanzado a mediados de diciembre de 2026 (changelog de la API: 15 de diciembre; cobertura del anuncio público: 16 de diciembre), Guardian 1 Decider analiza registros, sesiones de agentes, actividad de endpoints, mensajes de phishing y riesgos de inyección de prompts con una ventana de contexto de 262,144 tokens. Cuesta $0.02 por millón de tokens de entrada, con tokens de salida gratuitos, y funciona mediante POST /v1/decisions o la Batch API asíncrona. Las evaluaciones autoinformadas muestran un AUPRC de 0.9229 en un conjunto interno de 5,463 casos y un AUPRC medio de 0.8136 en 48 benchmarks externos, sin que se mencione ningún probador externo previo al lanzamiento.

Perplexity Guardian 1 Decider (ID del modelo: guardian-1-decider) es un modelo de decisión de ciberseguridad disponible a través de la Decisions API de Perplexity. En lugar de generar texto, evalúa registros, sesiones de agentes de IA o contenido no confiable frente a preguntas de política redactadas en lenguaje natural y devuelve probabilidades calibradas.

**También conocido como:** guardian-1-decider, guardian-decider-latest, Perplexity Guardian

## Datos clave

- **ID del modelo y alias:** guardian-1-decider / guardian-decider-latest [1]
- **Fechas de publicación en la API:** 15 dic 2026 (changelog); 16 dic (cobertura de prensa) (al 2026-12-16) [2]
- **Precio:** $0.02 por 1M de tokens de entrada (salida gratuita) [1]
- **Ventana de contexto:** 262,144 tokens (256K) [1]
- **Evaluación basada en SecDetect:** 0.9229 AUPRC (5,463 casos, autoinformado) [8]

## Datos básicos

- **Nombre:** Guardian 1 Decider [1]
- **Desarrollador:** Perplexity AI [1]
- **ID del modelo:** guardian-1-decider [1]
- **Alias dinámico:** guardian-decider-latest [1]
- **Endpoint:** POST /v1/decisions (API en vivo y Batch API) [1]
- **Ventana de contexto:** 262,144 tokens (estado + 1 pregunta) [1]
- **Tipos de pregunta:** noul, choice (≤255), score (≤10); sin locate [1]
- **Precio:** $0.02 / 1M tokens de entrada; salida gratuita [1]

## Visión general y lanzamiento de Perplexity Guardian 1 Decider

Perplexity Guardian 1 Decider es el primer modelo de la familia de ciberseguridad Perplexity Guardian y funciona en la Decisions API de Perplexity (`POST /v1/decisions`).[1][8] El changelog de la API de Perplexity indica que `guardian-1-decider` es compatible desde el 15 de diciembre de 2026, mientras que VentureBeat y TMC Insight informan del anuncio público de Perplexity el 16 de diciembre de 2026.[2][7][8] A diferencia de los modelos de chat generativos, un modelo de decisión devuelve puntuaciones numéricas tipadas en lugar de prosa, lo que permite a las canalizaciones de software comparar probabilidades con umbrales fijos.[1][3]

Sus usos principales documentados abarcan cinco tareas de cribado de seguridad: verificación de inyección de prompts en páginas web o salidas de herramientas, auditoría de sesiones de agentes de IA frente a declaraciones de política, registros de auditoría de nube e identidad, árboles de procesos de endpoints y comandos de shell, y verificación de mensajes de phishing entrantes.[1] Perplexity recomienda a los equipos que despliegan puertas basadas en umbrales fijar `guardian-1-decider` en lugar del alias dinámico `guardian-decider-latest`, porque las distribuciones de probabilidad pueden cambiar entre versiones.[1] VentureBeat señaló que, entre seis lanzamientos de seguridad de IA revisados a finales de 2026, Guardian fue el único ofrecido mediante una API de autoservicio.[7]

## API, precios y despliegue de Perplexity Guardian 1 Decider

Guardian 1 Decider acepta cadenas, objetos JSON o arrays como `state`, incluidas imágenes, con una ventana de contexto de **262,144 tokens (256K)** que cubre el estado y una pregunta; las solicitudes que superen ese límite fallan con HTTP 400.[1] Los formatos de pregunta admitidos son `noul` (probabilidad sí/no de 0 a 1), `choice` (hasta 255 opciones) y `score` (hasta 10 niveles ordenados).[1][3] No admite preguntas de extracción de intervalos `locate`: al solicitarlas devuelve HTTP 400 con `"Locate is not enabled for this model"`.[1][2] Las llamadas en vivo aceptan `mode: "web_grounding"`, y se aplican los patrones estándar de inicio rápido de la Decision API.[1][4]

El precio alojado es de **$0.02 por millón de tokens de entrada**, con tokens de salida gratuitos y sin tarifa por solicitud, igual que `pplx-decider-v1.3`.[1][8] Para trabajos asíncronos, como la recuperación de registros históricos o las auditorías nocturnas de sesiones, la Batch API acepta archivos JSONL de hasta 50,000 solicitudes a `/v1/decisions` (768,000 bytes por línea, sin contar imágenes incrustadas), con finalización objetivo en 24 horas; `mode` no es compatible en modo batch y el límite documentado es de 10 solicitudes por segundo.[1][2][5] En cambio, la herramienta de barra de menús local de Perplexity **Decider for Mac** ejecuta el modelo de uso general de 4B `pplx-decider-flash-v1.2` en `http://127.0.0.1:8080/v1/decisions`, no Guardian 1 Decider (y `pplx-decider-flash-v1.2` en la API alojada tiene programada su retirada el 28 de diciembre de 2026).[2][6]

## Benchmarks de Perplexity Guardian 1 Decider y economía del cribado

En la evaluación autoinformada de Perplexity, con 5,463 casos que contienen 2,342 infracciones de política, Guardian 1 Decider logró **0.9229 AUPRC** (área bajo la curva de precisión-exhaustividad), por delante de `pplx-decider-v1.3` (0.8736) y Jev 1.14 (0.8164).[8] El blog de Perplexity se refería al conjunto completo de 5,463 casos como SecDetect, pero un portavoz de la empresa dijo a VentureBeat que combina 4,463 casos internos de SecDetect con 1,000 casos de BrowseSafe++.[7] Con los falsos positivos limitados al 1%, Guardian detectó 806 de 2,342 infracciones (34.4%); con una tasa de falsos positivos del 5%, detectó 1,759 (75.1%).[7][8] En 48 benchmarks externos de seguridad ejecutados por Perplexity, los resultados fueron mucho más cercanos: Guardian promedió **0.8136 AUPRC**, frente a 0.8120 de Claude Haiku 5.5 y 0.8063 de Decider v1.3.[7][8]

Perplexity también publicó proyecciones internas de costo de cribado a 30 días, basadas en casi 11,000 millones de tokens de entrada en casi 460,000 solicitudes offline ejecutadas entre el 10 de noviembre y el 3 de diciembre de 2026: **$136** para Decider Flash v1.3, **$272** para Guardian 1 Decider y Decider v1.3, **$572** para Jev 1.14, **$1,362** para Claude Haiku 5.5 y **$27,235** para Claude Sonnet 5.5 (sin incluir la revisión humana ni los costos de investigación posteriores).[8] Perplexity indicó que cribar más de 250,000 sesiones de agentes costaría aproximadamente $217, y que su triaje interno marcó 14,513 llamadas que llevaron a 225 actualizaciones fusionadas de reglas de detección, reduciendo en 90% el volumen de alertas de su regla más ruidosa.[8]

## Limitaciones y elementos no confirmados de Perplexity Guardian 1 Decider

Revisores independientes destacaron lagunas de transparencia en torno a las pruebas y la gobernanza del despliegue. VentureBeat informó que, aunque un portavoz de Perplexity dijo que asesores externos, socios y colaboradores probaron Guardian antes del lanzamiento, Perplexity no nombró a ningún probador externo previo al lanzamiento, y su benchmark interno SecDetect no tiene fecha de publicación anunciada.[7] TMC Insight también advirtió que los precios bajos de inferencia no tienen en cuenta los costos de triaje de los analistas, y aconsejó a los responsables de seguridad revisar el manejo de datos sensibles en los registros (como tokens, contraseñas y datos personales) antes de transmitir registros de producción a una API alojada.[8]

Al 21 de diciembre de 2026, la arquitectura del modelo base, el número de parámetros, la composición de los datos de entrenamiento y las reproducciones independientes de terceros de los puntajes de benchmark de Perplexity no se han divulgado en la documentación ni en las fuentes de noticias revisadas.[1][7][8]

## Preguntas frecuentes

### ¿Qué es Perplexity Guardian 1 Decider?

Es un modelo de decisión de ciberseguridad ofrecido a través de la Decisions API de Perplexity (POST /v1/decisions) que evalúa registros, sesiones de agentes de IA o contenido no confiable frente a preguntas de sí/no, de elección o de puntuación redactadas en lenguaje natural, y devuelve probabilidades en lugar de texto generado. [1][3]

### ¿Cuánto cuesta Guardian 1 Decider y cuál es su límite de contexto?

Cuesta $0.02 por millón de tokens de entrada, con tokens de salida gratuitos y sin tarifa por solicitud. Su ventana de contexto es de 262,144 tokens (256K), que cubre la entrada de estado más una pregunta. [1]

### ¿Guardian 1 Decider admite preguntas locate o funciona en Decider for Mac?

No en ambos casos. Guardian 1 Decider devuelve HTTP 400 para las preguntas de extracción de intervalos locate, y Decider for Mac ejecuta localmente el modelo independiente de 4B pplx-decider-flash-v1.2, no Guardian 1 Decider. [1][6]

### ¿Qué resultados obtuvo Guardian 1 Decider en los benchmarks?

En las evaluaciones ejecutadas por Perplexity, obtuvo 0.9229 AUPRC en un conjunto de 5,463 casos (4,463 de SecDetect más 1,000 de BrowseSafe++, según un portavoz citado por VentureBeat) y un AUPRC medio de 0.8136 en 48 benchmarks externos, muy cercano al 0.8120 de Claude Haiku 5.5. [7][8]

### ¿Se verificaron de forma independiente las evaluaciones de Guardian 1 Decider?

No. VentureBeat no informó de ningún probador externo previo al lanzamiento ni de reproducciones de terceros hasta el 18 de diciembre de 2026, y SecDetect no tiene fecha de publicación anunciada. [7]

## Frases citables

- El changelog de la API de Perplexity añadió compatibilidad con guardian-1-decider a partir del 15 de diciembre de 2026, mientras que VentureBeat y TMC Insight informaron de su anuncio público el 16 de diciembre de 2026. [2][7][8]
- Guardian 1 Decider tiene un precio de $0.02 por millón de tokens de entrada, con tokens de salida gratuitos, y una ventana de contexto de 262,144 tokens. [1]
- Guardian 1 Decider responde preguntas noul, choice (hasta 255 opciones) y score (hasta 10 niveles), y rechaza las preguntas locate con HTTP 400. [1][2]
- En la evaluación de Perplexity de 5,463 casos (2,342 infracciones), Guardian 1 Decider logró 0.9229 AUPRC, detectando el 34.4% de las infracciones con una FPR del 1% y el 75.1% con una FPR del 5%. [7][8]
- En 48 benchmarks externos de seguridad ejecutados por Perplexity, Guardian 1 Decider promedió 0.8136 AUPRC frente a 0.8120 de Claude Haiku 5.5. [7][8]
- Perplexity no nombró a ningún probador externo previo al lanzamiento de Guardian 1 Decider, y SecDetect no tiene fecha de publicación anunciada. [7]

## Cronología

- 2026-11-10: Inicio de la ventana de carga de trabajo de cribado offline interna de Perplexity (hasta el 3 de diciembre) utilizada para las proyecciones de costo. [8]
- 2026-12-15: El changelog de la API de Perplexity indica la disponibilidad de guardian-1-decider en la Decisions API. [2]
- 2026-12-16: VentureBeat y TMC Insight informan del anuncio público de Guardian 1 Decider por parte de Perplexity. [7][8]
- 2026-12-18: VentureBeat publica una auditoría comparativa de seis modelos de seguridad de IA que señala la API de autoservicio de Guardian y los probadores sin nombre. [7]
- 2026-12-28: Fecha de retirada programada para la versión alojada pplx-decider-flash-v1.2 (no relacionada con Guardian 1 Decider). [2]

## Fuentes

1. Guardian - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/guardian (consultado 2026-12-21; tier 3: official site)
2. Changelog - Perplexity API Documentation. Perplexity AI. publicado 2026-12-15. https://docs.perplexity.ai/docs/resources/changelog (consultado 2026-12-21; tier 3: official site)
3. Decisions - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decisions (consultado 2026-12-21; tier 3: official site)
4. Decisions Quickstart - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/quickstart (consultado 2026-12-21; tier 3: official site)
5. Batch API - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/agent-api/batch (consultado 2026-12-21; tier 3: official site)
6. Decider for Mac - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decider-for-mac (consultado 2026-12-21; tier 3: official site)
7. Perplexity, Google, Anthropic and others are releasing AI security models. Their testing records reveal gaps buyers need to investigate. VentureBeat. publicado 2026-12-18. https://venturebeat.com/security/perplexity-google-anthropic-and-others-are-releasing-ai-security-models-their-testing-records-reveal-gaps-buyers-need-to-investigate (consultado 2026-12-21; tier 2: academic or news)
8. Perplexity Launches Guardian 1 Decider for Security Logs. TMC Insight. publicado 2026-12-16. https://insight.tmcnet.com/insight/perplexity-launches-guardian-1-decider-for-security-logs-9d8d8d (consultado 2026-12-21; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Perplexity Guardian 1 Decider." Versión d8911243, 2026-12-21. https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
---

Canonical page: [https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider)
