---
title: "Ideogram 4.6 Layerize"
subtitle: "Modelo y API de descomposición de imágenes que divide diseños planos en capas editables"
canonical_url: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize
language: es
page_class: entity
revision_sha256: 97ce5201a85d8265b6a0188cb1652d4087ee12753dd65b42d8d7a058c0f6ad2c
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize.md
  txt: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize.txt
  json: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize.json
  jsonld: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize.jsonld
translations:
  en: https://mimirwiki.com/wiki/ideogram-4-6-layerize
  ko: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize
  ja: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize
  zh: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize
  de: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize
  fr: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize
  pt: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize
  ru: https://mimirwiki.com/ru/wiki/ideogram-4-6-layerize
  it: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize
  hi: https://mimirwiki.com/hi/wiki/ideogram-4-6-layerize
  ar: https://mimirwiki.com/ar/wiki/ideogram-4-6-layerize
---

> Canonical page: [https://mimirwiki.com/es/wiki/ideogram-4-6-layerize](https://mimirwiki.com/es/wiki/ideogram-4-6-layerize)

# Ideogram 4.6 Layerize

> Ideogram 4.6 Layerize es un modelo y API de descomposición de imágenes de Ideogram, lanzado el 2026-12-22, que divide una imagen plana JPEG, PNG o WebP (hasta 50 MB) en un fondo rellenado y capas de objetos transparentes con coordenadas y orden de apilamiento. El parámetro opcional `editable_text=true` extrae las letras compatibles como capas de texto editables, aunque no se garantiza la salida en SVG del diseño completo.

Ideogram 4.6 Layerize es un modelo de descomposición de imágenes y una API lanzados el 22 de diciembre de 2026 por Ideogram, una empresa de inteligencia artificial generativa con sede en Toronto. Divide una única imagen rasterizada aplanada (JPEG, PNG o WebP, de hasta 50 MB) en un fondo reconstruido y capas separadas de objetos en primer plano transparentes con metadatos de posición. Por defecto, el texto permanece incrustado en las capas de imagen, mientras que al configurar `editable_text=true` se extraen las letras reconstruibles como capas de texto editables. Ideogram también distribuye el modelo a través de su aplicación web y plataformas de API de terceros como Runware.

**También conocido como:** Ideogram Layerize, Ideogram 4.6

## Datos clave

- **Fecha de lanzamiento:** 2026-12-22 [6]
- **Punto de conexión de la API:** POST /v2/design/layerize/ideogram-4-6 [2]
- **Archivo de entrada máximo:** 50 MB (JPEG, PNG o WebP) [2]
- **Precios de la API (tabla api-pricing):** No figura en /features/api-pricing (al 2026-12-24); la página del modelo indica $0.04 + $0.03 por capa de primer plano, con un tope de $0.94 (al 2026-12-24) [1]
- **Texto editable por defecto:** false (el texto permanece en las capas de imagen salvo que se habilite) [2]

## Datos básicos

- **Desarrollador:** Ideogram, Inc. (Toronto, Canadá) [1]
- **Tipo:** Modelo y API de descomposición de imágenes [2]
- **Lanzamiento:** 2026-12-22 [6]
- **Punto de conexión de la API:** POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6 [2]
- **Formatos de entrada y límite:** JPEG, PNG, WebP (máximo 50 MB) [2]
- **Punto de conexión de exportación HTML:** GET /v2/design/html/{layerize_id} [2]
- **Salida SVG:** svg_url por capa de texto cuando está disponible; no se garantiza el SVG del diseño completo [2]
- **Estado de precios de la API:** Sin fila para 4.6 Layerize en la página api-pricing; la página del modelo indica $0.04/imagen + $0.03/capa de primer plano (tope de $0.94) (al 2026-12-24) [4]
- **Disponibilidad mediante terceros:** Catálogo de API de modelos de Runware (al 2026-12-24) [5]

## Descripción general de Ideogram 4.6 Layerize e Ideogram

Ideogram 4.6 Layerize es un modelo de descomposición de imágenes lanzado por Ideogram, Inc. el 2026-12-22 para dividir gráficos planos terminados en capas estructuradas sin requerir el archivo fuente original por capas.[1][6] Ideogram posiciona el modelo para flujos de trabajo como la adaptación de recursos publicitarios, la traducción de titulares, la reorganización de elementos de carteles y la separación de objetos a partir de ilustraciones planas.[1] Además de la aplicación web y la API propias de Ideogram, el modelo aparece en la documentación de API de modelos de terceros, incluido Runware.[1][5]

Ideogram se lanzó en Toronto en agosto de 2023 por exinvestigadores de Google Brain liderados por su director ejecutivo, Mohammad Norouzi.[8] En agosto de 2023, Andreessen Horowitz e Index Ventures lideraron la ronda de financiación semilla de Ideogram, con la participación también de AIX Ventures, Golden Ventures y Two Small Fish Ventures; la firma de abogados Osler, Hoskin & Harcourt y Semiconductor Reports informaron que la ronda semilla fue de $22.3 millones, mientras que Private Equity International informó de un acuerdo semilla de $16.5 millones.[7][8][9] En marzo de 2024, Semiconductor Reports informó que Ideogram cerró una Serie A de $80 millones liderada por Andreessen Horowitz junto con Index Ventures, Redpoint Ventures, Pear VC y SV Angel.[8]

## Especificación y salidas de la API de Ideogram 4.6 Layerize

Según la referencia de la API v2 de Ideogram, las solicitudes se envían como `multipart/form-data` a `POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6` con un encabezado de autenticación `Api-Key`.[2] Los archivos de origen pueden suministrarse como imágenes JPEG, PNG o WebP de hasta 50 MB.[2] Un campo opcional `prompt` indica al modelo qué objetos o efectos separar o mantener agrupados (como mantener la etiqueta de una botella unida a la botella o conservar la sombra de una bicicleta), y omitir `prompt` permite que el modelo elija las capas automáticamente.[1][2]

La especificación de la API documenta los siguientes parámetros principales y comportamientos de salida:[2]

- **Texto editable (`editable_text`):** Su valor predeterminado es `false`, lo que deja todas las letras dentro de capas de imagen rasterizada. Establecer `editable_text=true` devuelve el texto reconstruible como capas de texto editables que contienen palabras, detalles tipográficos, diseño, color de relleno y coordenadas; las letras que no pueden reconstruirse permanecen dentro de una capa de imagen.[2]
- **Modos síncrono y asíncrono:** De forma predeterminada, el punto de conexión espera y devuelve el diseño por capas en `data[0]`. Establecer `async=true` o proporcionar una `webhook_url` HTTPS (firmada con Ed25519) devuelve un `generation_id` para consultar mediante `GET /v2/generations/{generation_id}`. Un parámetro de consulta `dry_run=true` valida y calcula el precio de una solicitud sin generar resultados ni facturar.[2]
- **Documento de capas estructurado (`schema_version: 1`):** Cada respuesta completada describe las dimensiones en píxeles del lienzo (`canvas.width`, `canvas.height`) y un arreglo ordenado `layers` dibujado de atrás hacia adelante (tipos `image`, `text` y `container`) utilizando cuadros delimitadores en píxeles (`box.x`, `box.y`, `box.width`, `box.height`) y grados de rotación opcionales.[2]
- **Exportaciones en HTML y SVG:** Pasar `data[0].layerize_id` a `GET /v2/design/html/{layerize_id}` descarga un archivo HTML independiente que contiene imágenes y fuentes. Las capas individuales de tipo `text` pueden incluir una `svg_url` temporal únicamente para esa capa de texto; si bien puede aparecer una `data[0].svg_url` independiente para el diseño completo, la documentación de la API de Ideogram establece explícitamente que Ideogram 4.6 no garantiza un SVG del diseño completo.[2]

Ideogram también mantiene una página de documentación independiente de Studio para `Layerize text`, la cual se refiere explícitamente a la extracción beta exclusiva de texto impulsada por Ideogram 3.0 en la API, en lugar de la descomposición completa de objetos y fondo de Ideogram 4.6 Layerize.[3]

## Información de precios de Ideogram 4.6 Layerize

Al 2026-12-24, la tabla centralizada de precios de la API de Ideogram (`ideogram.ai/features/api-pricing`) no incluye una fila para `/v2/design/layerize/ideogram-4-6`.[4] Dicha tabla de precios enumera únicamente puntos de conexión anteriores de Layerize.[4]

| Punto de conexión / registro | Página de origen | Tarifa indicada (al 2026-12-24) | Alcance |
| --- | --- | --- | --- |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/features/api-pricing` | No figura en la tabla | Ideogram 4.6 Layerize (sin confirmar en la tabla centralizada de precios) [4] |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/models/ideogram-4.6-layerize/` | $0.04 por imagen + $0.03 por capa de primer plano, con un tope de $0.94 | La misma tarifa declarada en 1K y 2K; deja de facturar después de 30 capas de primer plano [1] |
| `/v2/design/layerize/ideogram-3` (`Layerize Text`) | `ideogram.ai/features/api-pricing` | US $0.09 | Punto de conexión anterior de capas de texto de Ideogram 3.0 [4] |
| `Layerize (v1 endpoint)` | `ideogram.ai/features/api-pricing` | US $0.09 | Punto de conexión heredado v1 [4] |

En la página del modelo Ideogram 4.6 Layerize, Ideogram también ilustra un escenario de 1,000 anuncios con ocho capas de primer plano cada uno a $280 ($0.28 por imagen), en comparación con sus propias estimaciones para Nano Banana 3 ($0.4536+) y Seedream 5.5 ($0.323).[1] Dado que esas comparaciones se basan en la fórmula por capa declarada por Ideogram y en suposiciones sobre las unidades de facturación de los modelos competidores, en la tabla centralizada de precios no figura una verificación independiente de facturación para Ideogram 4.6 Layerize en todas las cargas de trabajo.[1][4]

## Evaluaciones comparativas reportadas y pruebas independientes de Ideogram 4.6 Layerize

En su página oficial de producto, Ideogram informa varias métricas internas y citadas para Ideogram 4.6 Layerize a resolución 2K.[1] Esas cifras son reportadas o citadas por la propia empresa, en lugar de replicadas de forma independiente bajo condiciones uniformes:[1]

- **Fiabilidad y latencia (prueba interna de Ideogram):** En 75 imágenes de prueba a 2K, Ideogram informa que Layerize devolvió capas en 75 solicitudes (100%), en comparación con 72 para Nano Banana 3 (96%) y 70 para Seedream 5.5 (93.3%).[1] Ideogram señala que su tiempo de procesamiento declarado de ~37 segundos para Layerize proviene de una actualización independiente posterior a una optimización, y advierte que los tiempos no establecen una proporción directa de velocidad frente a las medianas anteriores de los competidores (111.6 segundos para Nano Banana 3 y 112.8 segundos para Seedream 5.5 en 67 imágenes compartidas).[1]
- **Preferencia humana (evaluación de Rapidata citada por Ideogram):** Ideogram cita una evaluación de Rapidata del 2026-12-21 de aproximadamente 125,000 respuestas entre siete modelos, informando una puntuación general de 1117 (±16) para Layerize frente a 1085 (±16) para Seedream 5.0 Pro.[1]
- **Ejemplo interno de cartel:** En un único cartel ferroviario seleccionado entre 57 imágenes internas, Ideogram informa de 26 capas extraídas y una puntuación de reconstrucción de 4.33 sobre 5.[1]

Fuera de Ideogram, el desarrollador Ivan Murzak publicó pruebas prácticas con arte para videojuegos en AI Game Dev el 2026-12-23, ejecutando seis llamadas a 2K sobre cuatro imágenes planas generadas con Ideogram 4.6.[6] Cada ejecución tardó entre 42 y 99 segundos, incluidos la carga, la cola y la descarga, con un costo total de $1.71 a precio de lista.[6] Una maqueta de menú de videojuego se separó limpiamente en 13 capas de primer plano, con los siete elementos de texto leídos con precisión y seis asociados a la fuente Cinzel, mientras que una escena de desplazamiento lateral (side-scroller) produjo una división de paralaje utilizable en dos planos (el 0.44% de los píxeles difirió en más de aproximadamente un 10% tras volver a apilarlos).[6] Sin embargo, al solicitar cortes más finos, los planos de los acantilados se desgarraron con agujeros, y una prueba de articulación de personajes (character-rig) se calificó como inutilizable debido a bordes irregulares, parches ocultos planos, la falta de un brazo detrás de un escudo y una separación en el cuello.[6] La prueba también observó que una entrada de 2048 × 1152 se devolvió en un lienzo de salida de 2730 × 1536, y que las fuentes asociadas (como Lilita One en un estandarte) se aproximan a la fuente original del logotipo en lugar de recuperarla.[6]

## Limitaciones conocidas de Ideogram 4.6 Layerize

La propia documentación de Ideogram señala que las regiones ocultas del fondo que quedan al descubierto cuando se mueve un objeto son rellenos estimados mediante IA en lugar de píxeles originales recuperados, y aconseja revisar manualmente los detalles finos y las sombras, especialmente en casos de fuerte oclusión.[1] Asimismo, la extracción de texto con `editable_text=true` deja las letras estilizadas o irrecuperables integradas en las capas de imagen rasterizada en lugar de garantizar la conversión de cada carácter.[2]

El análisis independiente de AI Game Dev añade que Ideogram 4.6 Layerize manejó de forma más fiable los objetos con contornos claros que los cortes inventados a través de bordes suaves o niebla, y observó pequeños artefactos aislados sobre un fondo liso durante su prueba de personaje.[6] También hizo hincapié en leer las dimensiones del lienzo desde la respuesta de la API en lugar de asumir que coinciden con las dimensiones en píxeles de la entrada.[6] Al 2026-12-24, no se han confirmado resultados amplios de evaluaciones comparativas de terceros entre múltiples modelos que prueben específicamente Ideogram 4.6 Layerize más allá del resumen de Rapidata citado por Ideogram y los ensayos de un solo autor.[1][6]

## Preguntas frecuentes

### ¿Qué hace Ideogram 4.6 Layerize?

Ideogram 4.6 Layerize toma una única imagen aplanada en formato JPEG, PNG o WebP (de hasta 50 MB) y la divide en un fondo reconstruido por IA más capas independientes transparentes de primer plano con coordenadas de píxeles y orden de pintado. Con `editable_text=true`, las letras reconstruibles también se devuelven como capas de texto editables. [1][2]

### ¿Mantiene Ideogram 4.6 Layerize el texto editable de forma predeterminada?

No. En la API v2, `editable_text` tiene el valor predeterminado `false`, lo que significa que el texto permanece dentro de las capas de imagen a menos que se establezca explícitamente `editable_text=true`. Las letras que el modelo no puede reconstruir permanecen en las capas de imagen incluso cuando la opción está habilitada. [2]

### ¿Puede Ideogram 4.6 Layerize exportar un diseño completo por capas como SVG o HTML?

Sí en el caso de HTML: se puede descargar un archivo HTML independiente mediante `GET /v2/design/html/{layerize_id}`. En el caso de SVG, las capas de texto individuales pueden proporcionar una `svg_url` temporal, pero la documentación de la API de Ideogram establece explícitamente que Ideogram 4.6 no garantiza un SVG del diseño completo. [2]

### ¿Cuál es el precio oficial de la API de Ideogram 4.6 Layerize?

Al 2026-12-24, `/v2/design/layerize/ideogram-4-6` no figura en la tabla centralizada de precios de la API de Ideogram (`ideogram.ai/features/api-pricing`), la cual solo incluye registros anteriores de `ideogram-3` y Layerize v1 a $0.09. Por separado, la página oficial del modelo de Ideogram indica $0.04 por imagen más $0.03 por capa de primer plano, con un tope de $0.94 a partir de 30 capas de primer plano. [1][4]

### ¿Qué tan bien maneja Ideogram 4.6 Layerize ediciones complejas como la articulación de personajes (character rigging)?

En pruebas independientes con arte para videojuegos publicadas en AI Game Dev el 2026-12-23, el modelo separó eficazmente maquetas de interfaz de usuario claras y objetos sencillos en primer plano, pero produjo resultados inutilizables cuando se le pidió dividir un personaje en partes articulables o separar acantilados cubiertos de niebla en múltiples planos. [6]

## Frases citables

- Ideogram lanzó Ideogram 4.6 Layerize el 2026-12-22 para dividir imágenes planas en un fondo reconstruido y capas transparentes de primer plano. [1][6]
- El punto de conexión de la API de Ideogram 4.6 Layerize (`POST /v2/design/layerize/ideogram-4-6`) acepta archivos JPEG, PNG o WebP de hasta 50 MB. [2]
- En la API de Ideogram 4.6 Layerize, `editable_text` tiene el valor predeterminado `false`, dejando el texto en capas de imagen rasterizada a menos que se habilite explícitamente. [2]
- La documentación de la API de Ideogram establece que Ideogram 4.6 Layerize admite la descarga de HTML independiente mediante `GET /v2/design/html/{layerize_id}` y enlaces SVG por capa de texto, pero no garantiza un SVG del diseño completo. [2]
- Al 2026-12-24, `/v2/design/layerize/ideogram-4-6` no aparece en `ideogram.ai/features/api-pricing`, mientras que la página oficial del modelo indica $0.04 por imagen más $0.03 por capa de primer plano hasta $0.94. [1][4]
- Ideogram informa que una evaluación de Rapidata del 2026-12-21 (~125,000 respuestas entre siete modelos) otorgó a Ideogram 4.6 Layerize una puntuación de 1117 (±16). [1]

## Cronología

- 2023-08-24: Ideogram lanza su plataforma de IA generativa en Toronto con financiación semilla liderada por Andreessen Horowitz e Index Ventures. [7][9]
- 2024-03-01: Semiconductor Reports cubre el cierre por parte de Ideogram de una ronda de Serie A de $80 millones liderada por Andreessen Horowitz. [8]
- 2026-12-21: Fecha citada por Ideogram para la evaluación humana de Rapidata que compara siete modelos de separación de imágenes en capas. [1]
- 2026-12-22: Ideogram presenta Ideogram 4.6 Layerize. [6]
- 2026-12-23: AI Game Dev publica pruebas prácticas con arte para videojuegos de Ideogram 4.6 Layerize a resolución 2K. [6]

## Fuentes

1. Ideogram 4.6 Layerize | Scale creative production. Ideogram. https://ideogram.ai/models/ideogram-4.6-layerize/ (consultado 2026-12-24; tier 3: official site)
2. Layerize a design with Ideogram 4.6 Layerize | Ideogram API Docs. Ideogram. https://developer.ideogram.ai/v2/api-reference/images/layerize/ideogram-4-6 (consultado 2026-12-24; tier 3: official site)
3. Text and Layers | Ideogram Docs. Ideogram. https://docs.ideogram.ai/edit/text-and-layers (consultado 2026-12-24; tier 3: official site)
4. Ideogram API Pricing: Per-Image Rates for Every Model | Ideogram. Ideogram. https://ideogram.ai/features/api-pricing (consultado 2026-12-24; tier 3: official site)
5. Ideogram 4.6 Layerize API | Runware Docs. Runware. publicado 2026-12-22. https://runware.ai/docs/models/ideogram-4-6-layerize (consultado 2026-12-24; tier 3: official site)
6. Ideogram 4.6 Layerize: Turn Flat Game Art into Layers for Parallax, UI and Banners. AI Game Dev. publicado 2026-12-23. https://ai-game.dev/blog/ideogram-4-6-layerize-game-art-layers (consultado 2026-12-24; tier 2: academic or news)
7. Generative AI startup Ideogram AI launches, closes $16.5m seed deal. Private Equity International. publicado 2023-08-25. https://www.privateequityinternational.com/generative-ai-startup-ideogram-ai-inks-16-5m-seed/ (consultado 2026-12-24; tier 2: academic or news)
8. Toronto based Ideogram Closes Huge $80 Million Series A. Semiconductor Reports. publicado 2024-03-01. https://www.semiconductorreports.com/p/toronto-based-ideogram-closes-huge (consultado 2026-12-24; tier 2: academic or news)
9. Ideogram (Seed Financing Summary). Osler, Hoskin & Harcourt LLP. publicado 2023-08-24. https://www.osler.com/en/about-us/representative-work/ideogram/ (consultado 2026-12-24; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Ideogram 4.6 Layerize." Versión 97ce5201, 2026-12-24. https://mimirwiki.com/es/wiki/ideogram-4-6-layerize
---

Canonical page: [https://mimirwiki.com/es/wiki/ideogram-4-6-layerize](https://mimirwiki.com/es/wiki/ideogram-4-6-layerize)
