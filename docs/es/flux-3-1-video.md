---
title: "FLUX 3.1 Video"
subtitle: "Modelo multimodal de IA de Black Forest Labs para generar y editar videos a partir de referencias"
canonical_url: https://mimirwiki.com/es/wiki/flux-3-1-video
language: es
page_class: entity
revision_sha256: 1dc550b2f787aead9b12349c6cb732ede35c2523556dbd35de1d4d2841749dd7
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/flux-3-1-video.md
  txt: https://mimirwiki.com/es/wiki/flux-3-1-video.txt
  json: https://mimirwiki.com/es/wiki/flux-3-1-video.json
  jsonld: https://mimirwiki.com/es/wiki/flux-3-1-video.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-video
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-video
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-video
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-video
  de: https://mimirwiki.com/de/wiki/flux-3-1-video
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-video
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-video
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-video
  it: https://mimirwiki.com/it/wiki/flux-3-1-video
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-video
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-video
---

> Canonical page: [https://mimirwiki.com/es/wiki/flux-3-1-video](https://mimirwiki.com/es/wiki/flux-3-1-video)

# FLUX 3.1 Video

> FLUX 3.1 Video es el modelo de IA para video que Black Forest Labs lanzó el 9 de diciembre de 2026. Sucede a FLUX 3 Video (agosto de 2026) y es un producto distinto de FLUX 3.1 Image. Un único punto de acceso de la API permite generar videos a partir de hasta ocho referencias de imagen, video y audio, generar videos desde texto o imágenes, transferir movimiento desde un video guía y editar videos mediante instrucciones de texto. Todos los videos incluyen sonido. La tarifa de la API parte de 0,05 USD por segundo con el descuento de lanzamiento, vigente hasta el 23 de diciembre de 2026.

FLUX 3.1 Video es un modelo multimodal de inteligencia artificial para la generación y edición de videos a partir de referencias, lanzado por Black Forest Labs el 9 de diciembre de 2026. Admite combinaciones de imágenes, clips de video y pistas de audio en una sola solicitud para generar videos de 5 a 20 segundos con sonido sincronizado y resoluciones de 720p a 4K.

**También conocido como:** FLUX 3.1 Video de Black Forest Labs, API de FLUX 3.1 Video

## Datos clave

- **Desarrollador:** Black Forest Labs [1]
- **Fecha de lanzamiento:** 2026-12-09 [5]
- **Duración y resolución de los clips:** De 5 a 20 segundos en 720p, 1080p, 1440p/2K o 4K [2]
- **Entradas de referencia:** Hasta 8 referencias en total, entre imágenes, clips de video y pistas de audio [2]
- **Tarifa promocional de la API:** De 0,05 a 0,22 USD por segundo (50 % de descuento hasta el 23 de diciembre de 2026) (al 2026-12-11) [2]

## Datos básicos

- **Nombre del modelo:** FLUX 3.1 Video [1]
- **Desarrollador:** Black Forest Labs [1]
- **Fecha de lanzamiento:** 2026-12-09 [5]
- **Predecesor:** FLUX 3 Video (lanzado el 4 de agosto de 2026) [4]
- **Modalidades de entrada:** Texto, imagen, video y audio (hasta 8 referencias) [2]
- **Formato de salida:** Video MP4 con sonido (de 5 a 20 segundos) [2]
- **Resoluciones admitidas:** 720p, 1080p, 1440p/2K y 4K [2]
- **Relaciones de aspecto:** 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1, 9:21 [3]
- **Canales de distribución:** API de BFL, fal, OpenRouter y Havincy [2]
- **Generación de audio:** Siempre incluida (no se puede desactivar en Havincy) [6]

## Lanzamiento y antecedentes de FLUX 3.1 Video

Black Forest Labs lanzó FLUX 3.1 Video el 9 de diciembre de 2026 a través de su API y de plataformas asociadas como fal, OpenRouter y Havincy.[1][2][5][6] El modelo sucede a FLUX 3 Video, que pasó a estar disponible de forma general el 4 de agosto de 2026 e introdujo la generación de videos de 20 segundos con audio nativo a partir de texto o imágenes. Es un producto distinto de [FLUX 3.1 Image](https://mimirwiki.com/es/wiki/flux-3-1-image).[4][6]

FLUX 3.1 Video reúne la generación y la edición en un único punto de acceso de la API, donde las entradas proporcionadas determinan la tarea que se ejecuta.[1][2] Admite la generación de video a partir de múltiples referencias, texto o imágenes, la prueba virtual de prendas para catálogos de comercio electrónico, la transferencia de movimiento desde un video guía y la edición de video mediante instrucciones de texto.[1][2]

## Entradas de referencia y especificaciones técnicas de FLUX 3.1 Video

FLUX 3.1 Video admite hasta ocho entradas de referencia en total, entre imágenes, clips de video y pistas de audio, en una sola solicitud. Las instrucciones de texto pueden aludir directamente a estos elementos como «imagen 1», «video 1» o «audio 1».[2][6] Black Forest Labs afirma que el modelo conserva los rostros y la vestimenta de los personajes y el aspecto de los productos entre planos. También puede extraer el movimiento y la dinámica temporal de un video guía y sustituir al intérprete o el entorno por los que aparecen en las imágenes de referencia.[1][2]

Los clips generados duran de 5 a 20 segundos, en incrementos de un segundo. Se ofrecen en ocho relaciones de aspecto (21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1 y 9:21) y en resoluciones de 720p, 1080p, 1440p (2K) y 4K.[2][3] La documentación de Havincy indica que los videos de 1080p y 4K se generan primero a 720p y luego se reescalan a la resolución final, que solo se usan los primeros 20 segundos de cada clip de referencia y que siempre se genera audio.[6]

## Tarifas de FLUX 3.1 Video y rendimiento comunicado por el proveedor

Al 11 de diciembre de 2026, fal y OpenRouter facturaban FLUX 3.1 Video por segundo de video generado, sin cargos adicionales por las imágenes, los clips de video o el audio de referencia. En fal se aplicaba un descuento de lanzamiento del 50 % hasta el 23 de diciembre de 2026.[2][3] Las tarifas de lista de fal van de 0,10 a 0,44 USD por segundo, según la tarea, el modo y la resolución.[2][6]

| Modo y tarea | 720p (promoción / lista) | 1080p (promoción / lista) | 1440p / 2K (promoción / lista) | 4K (promoción / lista) |
| --- | --- | --- | --- | --- |
| Video a partir de texto o imagen (rápido) | 0,05 / 0,10 USD | 0,10 / 0,20 USD | 0,13 / 0,26 USD | 0,195 / 0,39 USD |
| Video a partir de texto o imagen (calidad) | 0,06 / 0,12 USD | 0,11 / 0,22 USD | 0,14 / 0,28 USD | 0,205 / 0,41 USD |
| Video a partir de referencias (rápido) | 0,055 / 0,11 USD | 0,105 / 0,21 USD | 0,14 / 0,28 USD | 0,21 / 0,42 USD |
| Video a partir de referencias (calidad) | 0,065 / 0,13 USD | 0,115 / 0,23 USD | 0,15 / 0,30 USD | 0,22 / 0,44 USD |

En Havincy, el precio parte de 90 créditos por un clip de 5 segundos a 720p.[6] En su anuncio de lanzamiento, Black Forest Labs informó que, al 9 de diciembre de 2026, FLUX 3.1 Video había debutado en el primer puesto de las dos clasificaciones de Design Arena by Intelligence para la generación de video a partir de referencias. En el modo de calidad, generó en 28,1 segundos un video de 5 segundos a 720p a partir de dos imágenes de referencia. Según la empresa, esa velocidad superaba en más de 2,4 veces la media de los modelos.[1]

## Condiciones de la API de FLUX 3.1 Video y aspectos sin confirmar

En un informe del 10 de diciembre de 2026, la Asociación Europea de Cine Generativo (European Generative Film Association, EuGFA) señaló que la generación de video a partir de referencias exige subir fotografías de producción, material filmado o grabaciones de voz. También remitió a la sección 2(b) de las condiciones de servicio de la API de Black Forest Labs para la UE, revisadas el 26 de agosto de 2026. Esa sección otorga a la empresa una licencia perpetua, irrevocable, mundial, no exclusiva y sublicenciable sobre las entradas y los resultados, incluido el derecho a utilizarlos para entrenar y mejorar sus modelos de IA.[5] EuGFA observó además que la página de lanzamiento no especificaba cómo se identifican los resultados como contenido generado por IA conforme al artículo 50 del Reglamento de Inteligencia Artificial de la UE. Por su parte, OpenRouter indica «No prompt training: Yes» en la ficha comparativa del acceso a la API a través de su plataforma, lo que indica que las instrucciones de texto no se usan para el entrenamiento.[3][5]

Black Forest Labs afirma que las empresas pueden obtener licencias para usar los pesos de FLUX en tareas de ajuste fino. Al 11 de diciembre de 2026, la documentación pública no detallaba si los pesos de FLUX 3.1 Video estaban disponibles para alojar el modelo en infraestructura propia ni cuáles eran sus condiciones de licencia comercial. Tampoco se habían publicado evaluaciones de calidad independientes y reproducibles más allá de la clasificación de Design Arena citada por el proveedor.[1][5]

## Preguntas frecuentes

### ¿Qué entradas puede combinar FLUX 3.1 Video en una sola solicitud?

FLUX 3.1 Video puede combinar hasta ocho referencias en una sola solicitud, entre imágenes, clips de video y pistas de audio, junto con instrucciones de texto que identifican cada entrada como «imagen 1», «video 1» o «audio 1». [1][2]

### ¿Cuánto cuesta FLUX 3.1 Video por segundo?

Al 11 de diciembre de 2026, las tarifas promocionales de lanzamiento en fal y OpenRouter iban de 0,05 USD por segundo (video a partir de texto o imagen en modo rápido a 720p) a 0,22 USD por segundo (video a partir de referencias en modo de calidad a 4K). Estas tarifas reflejan un descuento del 50 % hasta el 23 de diciembre de 2026 sobre los precios de lista, que van de 0,10 a 0,44 USD por segundo. [2][3]

### ¿En qué se diferencia FLUX 3.1 Video de FLUX 3 Video y FLUX 3.1 Image?

FLUX 3.1 Video sucede a FLUX 3 Video, lanzado el 4 de agosto de 2026, y añade en un único punto de acceso de la API la generación de video a partir de múltiples referencias, la transferencia de movimiento desde un video guía, la edición de video y la salida reescalada a 4K. Es un modelo de video distinto de FLUX 3.1 Image. [1][4][6]

### ¿Qué señaló EuGFA sobre las condiciones de la API de Black Forest Labs para FLUX 3.1 Video en la UE?

El 10 de diciembre de 2026, EuGFA informó que la sección 2(b) de las condiciones de servicio de la API de Black Forest Labs para la UE, revisadas el 26 de agosto de 2026, permite a la empresa usar las entradas cargadas y los resultados generados para entrenar y mejorar sus modelos de IA. Esas condiciones no mencionan una opción para excluirse de ese uso. [5]

## Frases citables

- Black Forest Labs lanzó FLUX 3.1 Video el 9 de diciembre de 2026 como un modelo que reúne la generación de video a partir de referencias, texto o imágenes y la edición de video. [1][5]
- FLUX 3.1 Video admite hasta ocho referencias en total por solicitud, entre imágenes, video y audio, y genera videos de 5 a 20 segundos con sonido en resoluciones de 720p a 4K. [2][6]
- Al 11 de diciembre de 2026, fal cobraba entre 0,05 y 0,22 USD por segundo de video generado con FLUX 3.1 Video. El descuento de lanzamiento del 50 % se aplicaba hasta el 23 de diciembre de 2026 sobre tarifas de lista de 0,10 a 0,44 USD por segundo. [2]
- Black Forest Labs informó que, al 9 de diciembre de 2026, FLUX 3.1 Video ocupaba el primer puesto en las clasificaciones de Design Arena para la generación de video a partir de referencias y que había generado en 28,1 segundos un clip de 5 segundos a 720p a partir de dos referencias. [1]
- EuGFA destacó que las condiciones de servicio de la API de Black Forest Labs para la UE, con fecha del 26 de agosto de 2026, otorgan una licencia para utilizar las entradas cargadas y los resultados generados en el entrenamiento de modelos de IA. [5]

## Cronología

- 2026-08-04: Black Forest Labs pone FLUX 3 Video a disposición general para generar videos con audio nativo a partir de texto e imágenes. [4]
- 2026-08-26: Black Forest Labs revisa las condiciones de servicio de su API para la UE, que EuGFA cita posteriormente en relación con la carga de referencias en FLUX 3.1 Video. [5]
- 2026-12-09: Black Forest Labs lanza FLUX 3.1 Video en su API y en plataformas asociadas como fal. [5][6]
- 2026-12-10: EuGFA publica un informe sobre las tarifas de FLUX 3.1 Video y las condiciones de la API para la UE, y Havincy anuncia la disponibilidad del modelo en su estudio de video. [5][6]

## Fuentes

1. FLUX 3.1 Video: Ranked #1 for reference-to-video | Black Forest Labs. Black Forest Labs. https://bfl.ai/blog/flux-3-1-video (consultado 2026-12-11; tier 3: official site)
2. FLUX 3.1 AI Video Generator by Black Forest Labs | fal. fal. https://fal.ai/flux-3.1-video (consultado 2026-12-11; tier 3: official site)
3. FLUX 3.1 Video vs FLUX Video Edit - AI Model Comparison | OpenRouter. OpenRouter. https://openrouter.ai/compare/black-forest-labs/flux-3-1-video/black-forest-labs/flux-video-edit (consultado 2026-12-11; tier 3: official site)
4. FLUX 3 Video, Part 1: Generation | Black Forest Labs. Black Forest Labs. publicado 2026-08-04. https://bfl.ai/blog/flux-3-video (consultado 2026-12-11; tier 3: official site)
5. Black Forest Labs' FLUX 3.1 Video builds shots from makers' own references. EuGFA. publicado 2026-12-10. https://eugfa.org/briefing/flux-3-1-video-terms (consultado 2026-12-11; tier 2: academic or news)
6. FLUX 3.1 Video is live on Havincy: Black Forest Labs' newest. Havincy. publicado 2026-12-10. https://havincy.com/blog/flux-3-1-video-live-on-havincy (consultado 2026-12-11; tier 3: official site)

## Citar esta página

Mimirwiki. "FLUX 3.1 Video." Versión 1dc550b2, 2026-12-11. https://mimirwiki.com/es/wiki/flux-3-1-video
---

Canonical page: [https://mimirwiki.com/es/wiki/flux-3-1-video](https://mimirwiki.com/es/wiki/flux-3-1-video)
