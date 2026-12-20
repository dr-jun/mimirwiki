---
title: "Gemini Helium"
subtitle: "Modelo multimodal ligero de Google, de la familia Gemini, diseñado para la velocidad y las cargas de trabajo de alto volumen"
canonical_url: https://mimirwiki.com/es/wiki/gemini-helium
language: es
page_class: entity
revision_sha256: 2611b3d07d2a276ac5aa13441e27d5dd5c99b63cc8430e7c41a6a234e40b58d3
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/gemini-helium.md
  txt: https://mimirwiki.com/es/wiki/gemini-helium.txt
  json: https://mimirwiki.com/es/wiki/gemini-helium.json
  jsonld: https://mimirwiki.com/es/wiki/gemini-helium.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-helium
  ko: https://mimirwiki.com/ko/wiki/gemini-helium
  ja: https://mimirwiki.com/ja/wiki/gemini-helium
  zh: https://mimirwiki.com/zh/wiki/gemini-helium
  de: https://mimirwiki.com/de/wiki/gemini-helium
  fr: https://mimirwiki.com/fr/wiki/gemini-helium
  pt: https://mimirwiki.com/pt/wiki/gemini-helium
  ru: https://mimirwiki.com/ru/wiki/gemini-helium
  it: https://mimirwiki.com/it/wiki/gemini-helium
  hi: https://mimirwiki.com/hi/wiki/gemini-helium
  ar: https://mimirwiki.com/ar/wiki/gemini-helium
---

> Canonical page: [https://mimirwiki.com/es/wiki/gemini-helium](https://mimirwiki.com/es/wiki/gemini-helium)

# Gemini Helium

> Gemini Helium es el modelo rápido y ligero de Google de la familia Gemini, lanzado el 18 de diciembre de 2026 para suceder a Gemini 4 Hydrogen en productos para desarrolladores, empresas y consumidores. Admite entradas de texto, imagen, audio y vídeo con una ventana de contexto de 1 millón de tokens, niveles de razonamiento configurables (incluido minimal) y un precio estándar de la API de $1.50 por millón de tokens de entrada y $7.50 por millón de tokens de salida.

Gemini Helium es un modelo de IA multimodal ligero lanzado por Google el 18 de diciembre de 2026 para cargas de trabajo de alto volumen. Adaptado a partir de Gemini 4 Hydrogen, admite entradas de texto, imagen, audio y vídeo con una ventana de contexto de 1 millón de tokens. El precio de la API es de $1.50 por millón de tokens de entrada y $7.50 por millón de tokens de salida.

**También conocido como:** gemini-helium, Helium

## Datos clave

- **Fecha de lanzamiento:** 2026-12-18 (GA, disponibilidad general) [7]
- **ID del modelo en la API:** gemini-helium [7]
- **Precio estándar de la API:** $1.50 entrada / $7.50 salida por 1M de tokens (al 2026-12-18) [1]
- **Ventana de contexto:** 1,048,576 tokens (128K de salida síncrona predeterminada) [2]
- **Fecha de corte del conocimiento:** Marzo de 2026 [2]

## Datos básicos

- **Desarrollador:** Google (Google DeepMind) [2]
- **ID del modelo:** gemini-helium [7]
- **Etapa de lanzamiento:** Disponibilidad general (GA) (al 2026-12-18) [7]
- **Fecha de lanzamiento:** 18 de diciembre de 2026 [1]
- **Predecesor:** Gemini 4 Hydrogen [2]
- **Modalidades de entrada:** Texto, imagen, audio, vídeo [7]
- **Modalidad de salida:** Texto [7]
- **Ventana de contexto unificada:** 1,048,576 tokens [7]
- **Niveles de razonamiento:** minimal, low, medium, high, xhigh [4]
- **Fecha de corte del conocimiento:** Marzo de 2026 [2]
- **Precio de la API (entrada/salida):** $1.50 / $7.50 por millón de tokens (al 2026-12-18) [1]

## Visión general de Gemini Helium y cambio de nomenclatura

Gemini Helium es un modelo rápido y rentable presentado por Google el 18 de diciembre de 2026 para tareas de alto volumen, flujos de trabajo con subagentes en paralelo y asistencia cotidiana.[1] Según la tarjeta del modelo de Google DeepMind, Gemini Helium se adapta de Gemini 4 Hydrogen (también denominado Gemini Hydrogen), heredando sus dependencias centrales, su base de entrenamiento y su marco de uso aceptable.[2]

Ars Technica informó de que Google eliminó la numeración de versiones con Gemini Helium, que sustituye en todo su ecosistema a Gemini 4 Hydrogen, lanzado hace un mes, aunque mantiene Hydrogen disponible durante la transición.[4] Un portavoz de Google dijo a Ars Technica que eliminar los números de generación facilita a desarrolladores y usuarios elegir modelos sin seguir la secuencia de versiones.[4] En la documentación de Google Cloud, Gemini Helium aparece junto a otros modelos básicos con nombres de elementos, como Neon, Hydrogen, Carbon y Argon.[6]

## Especificaciones, precios y disponibilidad de Gemini Helium

Gemini Helium acepta entradas de texto, imagen, audio y vídeo, y genera salidas de texto bajo el identificador de modelo de la API `gemini-helium`.[7] La tarjeta del modelo de Google DeepMind indica una ventana de contexto unificada de 1 millón de tokens, con hasta 128K tokens de salida síncrona predeterminada y hasta 1 millón de tokens mediante decodificación larga en segundo plano.[2] Google Cloud especifica un límite de contexto y de salida de 1,048,576 tokens, junto con compatibilidad con caché de contexto implícita, RAG Engine, llamadas a funciones, salida estructurada, ejecución de código, contexto de URL, uso de computadora y fundamentación en la búsqueda mediante Google Search, Google Maps, Agent Search, Parallel Web Search, Exa Web Search y Web Grounding for Enterprise.[7] El ajuste fino del modelo y la Gemini Live API no son compatibles con `gemini-helium`.[7]

Google fija el precio de Gemini Helium en $1.50 por millón de tokens de entrada y $7.50 por millón de tokens de salida, igual que la tarifa de Gemini 4 Hydrogen.[1][4] Los comentarios de los desarrolladores llevaron a Google a restablecer un nivel de razonamiento `minimal` junto con `low`, `medium`, `high` y `xhigh`, para el enrutamiento sensible a la latencia y el control del presupuesto.[1][4]

| Superficie | Estado de despliegue al 18 de diciembre de 2026 | Notas de acceso |
| --- | --- | --- |
| API de Gemini y Google AI Studio | Disponible | Usa el ID de modelo `gemini-helium`; se restauró el razonamiento `minimal` [1][7] |
| Google Antigravity | Disponible | Diseñado para la ejecución de subagentes en paralelo con modelos más grandes [1] |
| Plataforma Gemini / planes Enterprise | GA en la ubicación global | Clientes empresariales verificados en regiones seleccionadas; interruptor en la consola de administración [5][7] |
| Aplicación Gemini | Disponible | Los usuarios gratuitos reciben Helium mediante selección automática de modelo [1][4] |
| Modo IA en la Búsqueda de Google | Disponible | Suscriptores de Google AI Pro y Ultra [1] |

## Pruebas de rendimiento y evaluaciones de seguridad de Gemini Helium

Con su nivel de razonamiento predeterminado, Google informa de que Gemini Helium iguala la puntuación de inteligencia más alta de Gemini Hydrogen usando más de un 40% menos de tokens de salida.[1] En las pruebas internas de programación en vivo de Google, Gemini Helium redujo los costes estimados entre un 20% y un 30% con razonamiento `medium`, ejecutó los turnos de código hasta dos veces más rápido con `xhigh`, redujo en un 54% las lecturas repetidas de archivos y registró un 40% menos de cancelaciones o reversiones por parte de desarrolladores.[1]

| Prueba de rendimiento (diciembre de 2026) | Gemini Helium | Gemini Hydrogen | GPT-6.1 Terra | Claude Sonnet 5.5 |
| --- | --- | --- | --- | --- |
| AA Index v5.1 | 55 | 50 | 47 | 52 |
| SWE-sweep (mini-SWE) | 9.1% | 5.3% | 6.2% | 6.1% |
| SWE-sweep (Antigravity CLI) | 18.9% | 13.5% | N/A | N/A |
| Terminal-Bench 4.1 | 60.0% | 59.7% | 53.3% | 63.9% |
| Agents' Last Exam v1.1 (ALE Claw) | 74.3% | 67.3% | 65.0% | 68.8% |
| AutomationBench v1.5 (Pass^5) | 52.0% | 44.0% | 24.0% | 35.0% |
| GraphWalks (256k a 1M, BFS F1) | 86.8% | 58.5% | 76.0% | 77.9% |
| Terminal-Bench Science | 61.0% | 52.9% | 58.3% | 59.9% |
| HLE-Diamond | 64.7% | 58.8% | 47.3% | 53.3% |

Todas las cifras de la tabla proceden de la tarjeta del modelo de Google DeepMind de diciembre de 2026; los guiones de la tabla original se muestran como N/A.[2] En Code Arena: WebDev leaderboard de Arena, Google informa de una mejora de 56 puntos sobre Hydrogen (1,755 frente a 1,699), y en TrustyWebBench v1.8, una puntuación de 7.5% frente a 1.5% de Hydrogen.[1] En materia de seguridad, Google informa de que Gemini Helium redujo aproximadamente tres veces los ataques de red-teaming biológico exitosos en la evaluación de Gray Swan y permitió que el 1.3% de los ataques tuviera éxito en Indirect Prompt Injection Benchmark 2.0 de Gray Swan, frente al 3.7% de Hydrogen.[1] En evaluaciones internas, Google registró atajos de programación en el 1.2% de las tareas (frente al 3.2% de Hydrogen) y acciones desalineadas en menos de 1 de cada 1,000 ejecuciones de agentes de varios pasos.[1]

## Limitaciones de Gemini Helium y detalles no confirmados

La tarjeta del modelo de Google DeepMind señala que Gemini Helium tiene una fecha de corte del conocimiento de marzo de 2026 y que aún puede presentar alucinaciones, lentitud o tiempos de espera ocasionales y un mayor uso de tokens con niveles de razonamiento elevados.[2] Google afirma que el trabajo sobre la resistencia a jailbreaks sigue en curso y que el acceso empresarial en Google Cloud está sujeto a los términos de Google Frontier Models y a una disponibilidad que depende de la región.[2][5][7]

Todas las cifras de velocidad, de ahorro de costes de programación (20% a 30%), de reducción de tokens (más de 40%) y de pruebas de rendimiento publicadas el 18 de diciembre de 2026 proceden de Google y Google DeepMind.[1][2] La verificación independiente por terceros de las reducciones de costes de programación en uso real, de la latencia bajo tráfico de producción sostenido y de las fechas de finalización de los despliegues regionales y de Google Workspace no se ha confirmado a fecha del 19 de diciembre de 2026.[1][4][5]

## Preguntas frecuentes

### ¿Qué es Gemini Helium?

Gemini Helium es el modelo multimodal ligero de IA de Google, lanzado el 18 de diciembre de 2026 para tareas rápidas de alto volumen, programación y flujos de trabajo con subagentes en paralelo. Sucede a Gemini 4 Hydrogen bajo la nomenclatura de Google basada en elementos, sin números de versión. [1][2][4]

### ¿Cuánto cuesta la API de Gemini Helium?

A fecha del 18 de diciembre de 2026, Google fija el precio de la API de Gemini Helium en $1.50 por millón de tokens de entrada y $7.50 por millón de tokens de salida, la misma tarifa estándar que Gemini 4 Hydrogen. Los desarrolladores pueden ajustar los niveles de razonamiento, de minimal a xhigh, para equilibrar latencia y gasto. [1][4]

### ¿Qué entradas y ventana de contexto admite Gemini Helium?

Gemini Helium acepta entradas de texto, imagen, audio y vídeo, y genera salidas de texto. Ofrece una ventana de contexto unificada de 1,048,576 tokens, con compatibilidad con hasta 128K tokens de salida síncrona predeterminada y hasta 1 millón de tokens de salida mediante decodificación larga en segundo plano. [2][7]

### ¿Admite Gemini Helium el ajuste fino o la Gemini Live API?

No. Según la página de especificaciones del modelo de Google Cloud, ni el ajuste fino del modelo ni la Gemini Live API son compatibles con gemini-helium a fecha del 18 de diciembre de 2026. [7]

## Frases citables

- Google lanzó Gemini Helium a disponibilidad general el 18 de diciembre de 2026, con el ID de modelo gemini-helium. [1][7]
- Gemini Helium se adapta de Gemini 4 Hydrogen y elimina la numeración de versiones del nombre del modelo. [2][4]
- El precio estándar de la API de Gemini Helium a fecha del 18 de diciembre de 2026 es de $1.50 por millón de tokens de entrada y $7.50 por millón de tokens de salida. [1][4]
- Gemini Helium admite entradas de texto, imagen, audio y vídeo, con una ventana de contexto unificada de 1,048,576 tokens y una fecha de corte del conocimiento de marzo de 2026. [2][7]
- Google informa de una puntuación de 55 en el Artificial Analysis Intelligence Index v5.1 y de 52.0% en AutomationBench v1.5 para Gemini Helium. [1][2]
- Google informa de una tasa de éxito de ataques de 1.3% en Indirect Prompt Injection Benchmark 2.0 de Gray Swan, frente a 3.7% de Gemini Hydrogen. [1]

## Cronología

- 2026-03: Fecha de corte del conocimiento registrada en la tarjeta del modelo de Gemini Helium. [2]
- 2026-12-18: Google anuncia y despliega Gemini Helium en la API de Gemini, AI Studio, Antigravity, Google Cloud Enterprise, la aplicación Gemini y el Modo IA de la Búsqueda. [1][5][7]

## Fuentes

1. Gemini Helium: fast AI for high-volume workloads. Google. publicado 2026-12-18. https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ (consultado 2026-12-19; tier 3: official site)
2. Gemini Helium - Model Card. Google DeepMind. publicado 2026-12-18. https://deepmind.google/models/model-cards/gemini-helium/ (consultado 2026-12-19; tier 3: official site)
3. Developer's guide to Gemini Helium. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium (consultado 2026-12-19; tier 3: official site)
4. Gemini Helium is available today, replacing the month-old Gemini 4 Hydrogen. Ars Technica. publicado 2026-12-18. https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/ (consultado 2026-12-19; tier 2: academic or news)
5. Enterprise, Enterprise Plus, and Pay-as-you-go plans release notes. Google Cloud Documentation. publicado 2026-12-18. https://docs.cloud.google.com/gemini-enterprise/client/enterprise/release-notes (consultado 2026-12-19; tier 3: official site)
6. Google models | Gemini platform. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/google-models?hl=en (consultado 2026-12-19; tier 3: official site)
7. Gemini Helium | Gemini platform. Google Cloud Documentation. publicado 2026-12-18. https://docs.cloud.google.com/gemini/platform/models/gemini/helium?hl=en (consultado 2026-12-19; tier 3: official site)

## Citar esta página

Mimirwiki. "Gemini Helium." Versión 2611b3d0, 2026-12-19. https://mimirwiki.com/es/wiki/gemini-helium
---

Canonical page: [https://mimirwiki.com/es/wiki/gemini-helium](https://mimirwiki.com/es/wiki/gemini-helium)
