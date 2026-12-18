---
title: "Gemini Live Duplex 1"
subtitle: "Modelo de IA conversacional audiovisual de doble vía (full-duplex) de Google"
canonical_url: https://mimirwiki.com/es/wiki/gemini-live-duplex-1
language: es
page_class: entity
revision_sha256: 093b3758760cea8e126f2577c9b9c9911ce33efb30804228febba0d0722dab6a
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/gemini-live-duplex-1.md
  txt: https://mimirwiki.com/es/wiki/gemini-live-duplex-1.txt
  json: https://mimirwiki.com/es/wiki/gemini-live-duplex-1.json
  jsonld: https://mimirwiki.com/es/wiki/gemini-live-duplex-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-live-duplex-1
  ko: https://mimirwiki.com/ko/wiki/gemini-live-duplex-1
  ja: https://mimirwiki.com/ja/wiki/gemini-live-duplex-1
  zh: https://mimirwiki.com/zh/wiki/gemini-live-duplex-1
  de: https://mimirwiki.com/de/wiki/gemini-live-duplex-1
  fr: https://mimirwiki.com/fr/wiki/gemini-live-duplex-1
  pt: https://mimirwiki.com/pt/wiki/gemini-live-duplex-1
  ru: https://mimirwiki.com/ru/wiki/gemini-live-duplex-1
  it: https://mimirwiki.com/it/wiki/gemini-live-duplex-1
  hi: https://mimirwiki.com/hi/wiki/gemini-live-duplex-1
  ar: https://mimirwiki.com/ar/wiki/gemini-live-duplex-1
---

> Canonical page: [https://mimirwiki.com/es/wiki/gemini-live-duplex-1](https://mimirwiki.com/es/wiki/gemini-live-duplex-1)

# Gemini Live Duplex 1

> Lanzado como una vista previa de investigación v1beta a través de la API de interacciones en directo (Live Interactions API) de Google junto con Gemini Live 1, Duplex 1 elimina los límites rígidos de turnos para que los usuarios puedan dar retroalimentación verbal breve (backchanneling), interrumpir sin problemas y colaborar mediante transmisiones en directo de cámara o pantalla a 1 fotograma por segundo (FPS). Está optimizado para inglés y se ofrece en los niveles gratuito y de pago de Google AI Studio con límites de sesiones concurrentes, así como a través de la pasarela de IA de Vercel (Vercel AI Gateway). Google advierte contra el uso continuo o permanente porque la escucha constante puede capturar audio y vídeo de terceros presentes.

Gemini Live Duplex 1 (gemini-live-duplex-1) es un modelo de IA conversacional audiovisual de doble vía (full-duplex) anunciado por Google el 16 de diciembre de 2026, capaz de recibir entradas de voz y vídeo en directo mientras habla simultáneamente en una línea de tiempo continua.

**También conocido como:** gemini-live-duplex-1, Google Gemini Live Duplex 1

## Datos clave

- **Desarrollador:** Google / Google DeepMind [1]
- **Fecha de lanzamiento:** 16 de diciembre de 2026 (vista previa de investigación v1beta) [1]
- **Modo principal:** Audio en directo en doble vía y entrada de cámara o pantalla a 1 FPS [3]
- **Acceso a la API:** Live Interactions API (Google AI Studio) y Vercel AI Gateway [3]
- **Enfoque de idioma:** Vista previa de investigación optimizada para inglés [3]

## Datos básicos

- **Desarrollador:** Google / Google DeepMind [2]
- **ID del modelo:** gemini-live-duplex-1 [3]
- **Fecha de lanzamiento:** 16 de diciembre de 2026 [1]
- **Fase de la API:** v1beta (Live Interactions API) [3]
- **Modalidades:** Audio simultáneo más entrada de cámara o pantalla en directo a 1 FPS y salida de voz [3]
- **Pasarela de terceros:** Vercel AI Gateway (añadido el 16 de diciembre de 2026) [5]

## Arquitectura de doble vía y diferencia con los turnos conversacionales

Los asistentes de voz tradicionales operan en un bucle basado en turnos en el que el usuario termina de hablar antes de que el modelo procese y responda. Gemini Live Duplex 1 (gemini-live-duplex-1), anunciado por Google el 16 de diciembre de 2026 junto con Gemini Live 1, opera en una línea de tiempo continua que escucha, ve, piensa y habla simultáneamente.[1][3] Este diseño de doble vía (full-duplex) permite a los usuarios ofrecer breves confirmaciones verbales (backchanneling), interrumpir o redirigir a mitad de una frase (barge-in) y colaborar a través de transmisiones de cámara o pantalla en directo a 1 fotograma por segundo (1 FPS) sin límites de turnos rígidos.[3][4] Su comportamiento de doble vía y su optimización de idioma deben comprobarse por separado del modelo asociado Gemini Live 1.[1][2]

## Acceso para desarrolladores y compatibilidad con pasarelas

Google ofrece Gemini Live Duplex 1 en v1beta a través de la API de interacciones en directo y Google AI Studio, con compatibilidad para los niveles gratuito y de pago sujetos a límites de sesiones concurrentes por niveles.[3][4] Las guías para desarrolladores documentan inicios rápidos de WebRTC, keepalive por silencio de WebSocket, patrones de interfaz de usuario de subtítulos deslizantes (Rolling Captions) y parámetros de ajuste para el comportamiento de interrupción y retroalimentación verbal.[3][4] El 16 de diciembre de 2026, Vercel también añadió tanto Gemini Live 1 como Gemini Live Duplex 1 a su pasarela de IA, aunque los precios y los términos de las funciones pueden variar según el proveedor de la plataforma.[5][6]

## Restricciones documentadas y advertencias de privacidad

La documentación oficial del modelo en Google AI Studio destaca restricciones operativas explícitas para la vista previa v1beta. Se advierte a los desarrolladores que no implementen gemini-live-duplex-1 en aplicaciones de escucha permanente o constante (always-on), ya que la escucha continua puede capturar audio y vídeo de personas cercanas, lo que requiere un aviso claro al usuario final y el consentimiento requerido por ley.[3] La documentación también señala que el modelo está optimizado para inglés, aplica límites de sesiones concurrentes y no admite funciones como la clonación de voz o la reanudación entre sesiones.[3][4]

## Detalles de la hoja de ruta sin confirmar

Dado que Gemini Live Duplex 1 se lanzó como una vista previa de investigación en v1beta optimizada para inglés el 16 de diciembre de 2026, aún no se han confirmado las evaluaciones de calidad independientes en otros idiomas que no sean el inglés, el calendario de lanzamiento para disponibilidad general (GA) ni el alcance de la migración o integración en los servicios de consumo existentes de Google.[1][2][3]

## Preguntas frecuentes

### ¿En qué se diferencia Gemini Live Duplex 1 de los modelos de voz estándar basados en turnos?

En lugar de esperar a que se cumplan estrictos límites de turnos, Gemini Live Duplex 1 escucha, ve, piensa y habla simultáneamente en una sola línea de tiempo continua, lo que permite un backchanneling natural e interrupciones a mitad de frase. [1][3][4]

### ¿Dónde pueden acceder los desarrolladores a Gemini Live Duplex 1?

Los desarrolladores pueden acceder a gemini-live-duplex-1 en v1beta a través de la API de interacciones en directo de Google y Google AI Studio (en niveles gratuito y de pago con límites de sesiones concurrentes), así como mediante la pasarela de IA de Vercel. [3][5][6]

### ¿Por qué advierte Google en contra de las implementaciones permanentes o de escucha continua de Duplex 1?

Debido a que el modelo escucha de forma continua y puede capturar audio y vídeo de terceros presentes, Google aconseja no utilizarlo de forma permanente y afirma que los desarrolladores deben notificar a los usuarios finales y obtener el consentimiento requerido por la ley. [3]

### ¿Está Gemini Live Duplex 1 optimizado para todos los idiomas?

No. Google describe la vista previa de investigación v1beta como optimizada para inglés, y todavía no se han establecido evaluaciones de calidad independientes para otros idiomas. [2][3]

## Frases citables

- Google anunció Gemini Live Duplex 1 (gemini-live-duplex-1) junto con Gemini Live 1 el 16 de diciembre de 2026 como un modelo conversacional audiovisual de doble vía. [1][2]
- Gemini Live Duplex 1 procesa audio en directo y transmisiones de cámara o pantalla a 1 FPS en una línea de tiempo continua para que los usuarios puedan realizar backchanneling e interrumpir sin límites estrictos de turnos. [3][4]
- Google ofrece gemini-live-duplex-1 en v1beta a través de la API de interacciones en directo en sus niveles gratuito y de pago con límites de sesiones concurrentes, y advierte en contra de su uso permanente. [3]
- Vercel añadió tanto Gemini Live 1 como Gemini Live Duplex 1 a su pasarela de IA el 16 de diciembre de 2026. [5][6]

## Cronología

- 2026-12-16: Google anuncia Gemini Live Duplex 1 y Gemini Live 1, y publica la tarjeta del modelo de DeepMind y la documentación de v1beta en AI Studio. [1][2][3]
- 2026-12-16: Vercel añade Gemini Live 1 y Gemini Live Duplex 1 a la pasarela de IA de Vercel (Vercel AI Gateway). [5][6]

## Fuentes

1. Gemini Live 1 and Gemini Live Duplex 1. Google. publicado 2026-12-16. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/ (consultado 2026-12-17; tier 3: official site)
2. Gemini Live Duplex 1 - Model Card. Google DeepMind. publicado 2026-12-16. https://deepmind.google/models/model-cards/gemini-live-duplex-1/ (consultado 2026-12-17; tier 3: official site)
3. Gemini Live Duplex 1 Developer Documentation. Google AI Studio. https://aistudio.google.com/docs/models/gemini-live-duplex-1.md (consultado 2026-12-17; tier 3: official site)
4. Full-duplex audio and video with Duplex 1. Google AI Studio. https://aistudio.google.com/docs/live-api/duplex.md (consultado 2026-12-17; tier 3: official site)
5. Gemini Live 1 and Gemini Live Duplex 1 now available on AI Gateway. Vercel. publicado 2026-12-16. https://vercel.com/changelog/gemini-live-1-and-gemini-live-duplex-1-now-available-on-ai-gateway (consultado 2026-12-17; tier 2: academic or news)
6. Gemini Live Duplex 1 API, Pricing & Playground. Vercel AI Gateway. publicado 2026-12-16. https://vercel.com/ai-gateway/models/google/gemini-live-duplex-1 (consultado 2026-12-17; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Gemini Live Duplex 1." Versión 093b3758, 2026-12-17. https://mimirwiki.com/es/wiki/gemini-live-duplex-1
---

Canonical page: [https://mimirwiki.com/es/wiki/gemini-live-duplex-1](https://mimirwiki.com/es/wiki/gemini-live-duplex-1)
