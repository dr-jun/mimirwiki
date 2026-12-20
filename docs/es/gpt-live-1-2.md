---
title: "GPT-Live-1.2"
subtitle: "Modelo de voz en tiempo real de OpenAI con vídeo en directo full-duplex nativo y uso compartido de pantalla"
canonical_url: https://mimirwiki.com/es/wiki/gpt-live-1-2
language: es
page_class: entity
revision_sha256: a0c380240c4b76c5b458815b8180cb36813d3b3346258e15b1960b7daa6c108e
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/gpt-live-1-2.md
  txt: https://mimirwiki.com/es/wiki/gpt-live-1-2.txt
  json: https://mimirwiki.com/es/wiki/gpt-live-1-2.json
  jsonld: https://mimirwiki.com/es/wiki/gpt-live-1-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-live-1-2
  ko: https://mimirwiki.com/ko/wiki/gpt-live-1-2
  ja: https://mimirwiki.com/ja/wiki/gpt-live-1-2
  zh: https://mimirwiki.com/zh/wiki/gpt-live-1-2
  de: https://mimirwiki.com/de/wiki/gpt-live-1-2
  fr: https://mimirwiki.com/fr/wiki/gpt-live-1-2
  pt: https://mimirwiki.com/pt/wiki/gpt-live-1-2
  ru: https://mimirwiki.com/ru/wiki/gpt-live-1-2
  it: https://mimirwiki.com/it/wiki/gpt-live-1-2
  hi: https://mimirwiki.com/hi/wiki/gpt-live-1-2
  ar: https://mimirwiki.com/ar/wiki/gpt-live-1-2
---

> Canonical page: [https://mimirwiki.com/es/wiki/gpt-live-1-2](https://mimirwiki.com/es/wiki/gpt-live-1-2)

# GPT-Live-1.2

> GPT-Live-1.2 es el modelo conversacional en tiempo real de OpenAI presentado el 18 de diciembre de 2026, que combina escucha y habla simultáneas con entrada de vídeo en directo desde la cámara o la pantalla compartida. Impulsa la función de voz de ChatGPT de pago, Codex, Dots y el endpoint de API v1/live/sessions, a $0.05 por minuto de audio activo y $0.07 por minuto con vídeo. GPT-Live-1.2 Quip, solo de audio, se ofrece a los usuarios Free y Go.

GPT-Live-1.2 es un modelo de voz en tiempo real que OpenAI publicó el 18 de diciembre de 2026, con vídeo full-duplex nativo para poder escuchar, hablar y ver al mismo tiempo. Es el modelo de voz predeterminado para los planes de pago de ChatGPT, Codex, Dots y la API de OpenAI. GPT-Live-1.2 Quip, solo de audio, se ofrece a los niveles Free y Go.

**También conocido como:** gpt-live-1.2, GPT-Live-1.2 Quip

## Datos clave

- **Fecha de lanzamiento:** 18 de diciembre de 2026 [1]
- **ID del modelo en la API:** gpt-live-1.2 [5]
- **Precio de las sesiones en la API:** $0.05/min audio, $0.07/min vídeo, $0.02/min en espera (al 2026-12-18) [5]
- **Nuevas voces:** 15 en ChatGPT (41 en total), 10 en la API (40 en total) [1]
- **Calificación de preparación:** Alto para capacidades biológicas y químicas [2]

## Datos básicos

- **Desarrollador:** OpenAI [1]
- **Fecha de lanzamiento:** 18 de diciembre de 2026 [1]
- **ID del modelo:** gpt-live-1.2 [5]
- **Predecesor:** GPT-Live-1.1 [2]
- **Variante hermana:** GPT-Live-1.2 Quip (solo audio, sin API) [2]
- **Modalidades de entrada:** Texto, audio, vídeo (WebRTC) [5]
- **Modalidades de salida:** Texto, audio [5]
- **Endpoint de la API:** v1/live/sessions [5]
- **Precio de la API (por minuto):** $0.05 activo, $0.07 con vídeo, $0.02 en espera (al 2026-12-18) [5]
- **Voces de ChatGPT:** 41 voces en 11 idiomas (+15 nuevas) [1]
- **Voces de la API:** 40 voces (+10 nuevas) [1]
- **Evaluación biológica/química:** Alto (modelo frontal independiente) [2]

## Arquitectura de GPT-Live-1.2 y vídeo full-duplex

GPT-Live-1.2 amplía la arquitectura full-duplex de audio de GPT-Live-1 al vídeo en directo, procesando de forma continua el habla entrante y los fotogramas de vídeo mientras genera respuestas habladas.[1] Según la tarjeta del sistema, GPT-Live-1.2 funciona como modelo frontal en una arquitectura de dos partes: el frontal se encarga de escuchar, hablar y de la percepción visual, y delega las tareas que requieren razonamiento más profundo o ejecución de herramientas en un modelo backend independiente.[2] El modelo frontal no puede llamar herramientas directamente; sus únicas acciones son delegar una solicitud o terminar la llamada.[2]

OpenAI afirma que GPT-Live-1.2 mejora la separación de hablantes y el seguimiento de instrucciones en entornos ruidosos, maneja acentos más consistentes entre idiomas y admite guía basada en cámara, como el montaje de muebles, la resolución de problemas de electrodomésticos y la traducción de señales de calle o menús.[1][4] El uso compartido de pantalla permite a los usuarios móviles hablar sobre aplicaciones, formularios o ajustes del teléfono visibles durante una llamada de voz.[1] El vídeo en directo y el uso compartido de pantalla reemplazan a Advanced Voice, que OpenAI retiró anteriormente en diciembre de 2026.[1]

## Planes, plataformas y voces de GPT-Live-1.2

A fecha del 18 de diciembre de 2026, GPT-Live-1.2 se está desplegando como modelo de voz predeterminado para los usuarios Plus, Pro, Business y Enterprise en ChatGPT, Codex y las llamadas de voz de Dots.[1][2][3] El vídeo en directo y el uso compartido de pantalla del teléfono solo están disponibles en las aplicaciones de ChatGPT para iOS y Android. Las notas de la versión de OpenAI indican que activar el vídeo no consume las cuotas de uso más rápido para los usuarios Plus, Pro y Business.[2][3]

Los usuarios Free y Go reciben GPT-Live-1.2 Quip, una variante solo de audio que no se ofrece en la API de OpenAI.[2][3] TechCrunch informó de que organizaciones como la aplicación de asistencia visual Be My Eyes están probando GPT-Live-1.2.[4] OpenAI añadió 15 nuevas voces de ChatGPT en inglés (Reino Unido, India, Australia, Irlanda), árabe egipcio, chino mandarín, español (España) y turco, con lo que ChatGPT pasa a tener 41 voces en 11 idiomas. También añadió 10 nuevas voces de la API (incluido el coreano), para un total de 40 voces de API.[1]

## Integración con la API y precios de GPT-Live-1.2

Los desarrolladores acceden a GPT-Live-1.2 mediante el endpoint `v1/live/sessions` estableciendo el modelo de la sesión en `gpt-live-1.2`. Las claves de API del proyecto se mantienen en el servidor mientras se transmiten por WebRTC el audio del micrófono y, opcionalmente, el vídeo.[5][6] La guía de migración indica que las aplicaciones solo de audio que se actualizan desde GPT-Live-1.1 pueden conservar su configuración multimedia actual, mientras que los clientes con vídeo añaden un transceptor de vídeo solo de envío antes de crear la oferta WebRTC.[7] Los desarrolladores pueden ajustar la prontitud del habla (speech eagerness) para controlar cuándo el asistente empieza a responder durante las pausas.[5]

| Estado de la sesión | Precio por minuto (a fecha del 18 de diciembre de 2026) | Notas |
| --- | --- | --- |
| Activa (audio) | $0.05 | Sesión de audio full-duplex [5] |
| Activa con vídeo | $0.07 | Entrada de cámara o vídeo en directo [5] |
| En espera | $0.02 | Sesión conectada inactiva [5] |

El uso del modelo backend y de las herramientas se factura por separado de la duración de la sesión en directo.[5] El streaming y la llamada a funciones (mediante delegación en el backend) son compatibles.[2][5]

## Evaluaciones, seguridad y limitaciones de GPT-Live-1.2

OpenAI afirma que GPT-Live-1.2 obtuvo una puntuación igual o superior a la de cualquier otro modelo evaluado en 4 de 5 pruebas de vídeo, y una puntuación superior a la de todos los demás modelos evaluados en 4 de 5 pruebas de voz.[1] Esas clasificaciones reflejan el conjunto de evaluación y la metodología propios de OpenAI.[1]

Según el Marco de Preparación (Preparedness Framework) de OpenAI, GPT-Live-1.2 se evalúa como **Alto** en capacidades biológicas y químicas, la primera vez que un modelo de la familia GPT-Live alcanza el umbral Alto en alguna categoría.[2] Esta calificación se aplica estrictamente al modelo frontal independiente GPT-Live-1.2 con la delegación desactivada, que supera el umbral indicativo Alto en Multi-Select Virology Troubleshooting en 14,7 puntos porcentuales, mientras queda 0,5 puntos porcentuales por debajo en GPQA Diamond. GPT-Live-1.2 Quip se evalúa por debajo de Alto, y ambos modelos frontales están por debajo de Alto en ciberseguridad y en automejora de la IA.[2] Añadir un mensaje de sistema de seguridad biológica aumentó la tasa de respuestas seguras en las evaluaciones de entrada de texto (sin delegación) del 96,9% al 99,5% en solicitudes biológicas graves, y del 58,3% al 90,3% en pruebas de jailbreak graves.[2] OpenAI señala que, en voz en tiempo real, la revisión previa a la reproducción es difícil sin añadir latencia, y que las salvaguardas asíncronas no pueden retirar información que ya se ha dicho en voz alta.[2]

OpenAI también reconoce limitaciones del vídeo, como perder movimientos rápidos, leer mal texto pequeño o afirmar falsamente que se completó un paso omitido.[1] Las fechas de finalización del despliegue por región y por plan, así como los benchmarks independientes de precisión en condiciones reales de vídeo, no están confirmadas a 19 de diciembre de 2026.[1][3][4]

## Preguntas frecuentes

### ¿Cuál es la diferencia entre GPT-Live-1.2 y GPT-Live-1.2 Quip?

GPT-Live-1.2 admite audio full-duplex y vídeo en directo, sirve a los planes de pago de ChatGPT, Codex y Dots, y está disponible mediante la API de OpenAI. GPT-Live-1.2 Quip es solo de audio, sirve a los usuarios Free y Go de ChatGPT, no está disponible en la API y se evalúa por debajo del umbral Alto en capacidades biológicas y químicas. [1][2]

### ¿Cuánto cuesta GPT-Live-1.2 en la API de OpenAI?

A fecha del 18 de diciembre de 2026, OpenAI factura v1/live/sessions a $0.05 por minuto por audio activo, $0.07 por minuto por audio activo con vídeo y $0.02 por minuto en espera. El uso del modelo backend y de las herramientas se factura por separado. [5]

### ¿Dónde se admiten el vídeo en directo y el uso compartido de pantalla en ChatGPT?

El vídeo de cámara en directo y el uso compartido de pantalla están disponibles en las aplicaciones de ChatGPT para iOS y Android en los planes Plus, Pro, Business y Enterprise. OpenAI afirma que activar el vídeo no consume las cuotas de uso más rápido para los usuarios Plus, Pro y Business. [1][3]

### ¿Por qué OpenAI calificó GPT-Live-1.2 como Alto en capacidades biológicas y químicas?

Con la delegación en el backend desactivada, el modelo frontal independiente GPT-Live-1.2 superó el umbral indicativo Alto en Multi-Select Virology Troubleshooting en 14,7 puntos porcentuales, mientras quedó 0,5 puntos porcentuales por debajo en GPQA Diamond. OpenAI añadió instrucciones de rechazo que aumentaron las tasas de respuestas seguras en las evaluaciones de texto, aunque reconoce que las salvaguardas de voz de baja latencia siguen siendo un desafío. [2]

## Frases citables

- OpenAI lanzó GPT-Live-1.2 con vídeo en directo full-duplex nativo el 18 de diciembre de 2026. [1][2]
- GPT-Live-1.2 reemplaza a Advanced Voice, ya retirado, para el vídeo en directo y el uso compartido de pantalla en las aplicaciones de ChatGPT para iOS y Android de los planes de pago. [1][3]
- GPT-Live-1.2 Quip es una variante solo de audio para los usuarios Free y Go de ChatGPT y no está disponible en la API de OpenAI. [2]
- Los precios de la API de OpenAI para gpt-live-1.2 a fecha del 18 de diciembre de 2026 son $0.05 por minuto activo, $0.07 por minuto con vídeo y $0.02 por minuto en espera. [5]
- OpenAI añadió 15 nuevas voces en ChatGPT (41 en total en 11 idiomas) y 10 nuevas voces en la API (40 en total). [1]
- Según el Marco de Preparación de OpenAI, el modelo frontal independiente GPT-Live-1.2 es el primer modelo GPT-Live calificado como Alto en capacidades biológicas y químicas. [2]

## Cronología

- 2026-12-18: OpenAI publica GPT-Live-1.2, GPT-Live-1.2 Quip, la tarjeta del sistema, las nuevas voces de ChatGPT y la API, y el acceso a la API v1/live/sessions. [1][2][3]

## Fuentes

1. Introducing GPT-Live-1.2 with full-duplex video. OpenAI. publicado 2026-12-18. https://openai.com/index/introducing-gpt-live-1-2/ (consultado 2026-12-19; tier 3: official site)
2. GPT-Live-1.2 system card. OpenAI Deployment Safety Hub. publicado 2026-12-18. https://deploymentsafety.openai.com/gpt-live-1-2 (consultado 2026-12-19; tier 3: official site)
3. ChatGPT release notes. OpenAI Help Center. publicado 2026-12-18. https://help.openai.com/en/articles/6825453-chatgpt-release-notes (consultado 2026-12-19; tier 3: official site)
4. OpenAI adds live video chat to ChatGPT. TechCrunch. publicado 2026-12-18. https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/ (consultado 2026-12-19; tier 2: academic or news)
5. GPT-Live-1.2 Model | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/models/gpt-live-1.2 (consultado 2026-12-19; tier 3: official site)
6. Getting started with GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live?site_locale=en (consultado 2026-12-19; tier 3: official site)
7. Migrate to GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live-migration (consultado 2026-12-19; tier 3: official site)

## Citar esta página

Mimirwiki. "GPT-Live-1.2." Versión a0c38024, 2026-12-19. https://mimirwiki.com/es/wiki/gpt-live-1-2
---

Canonical page: [https://mimirwiki.com/es/wiki/gpt-live-1-2](https://mimirwiki.com/es/wiki/gpt-live-1-2)
