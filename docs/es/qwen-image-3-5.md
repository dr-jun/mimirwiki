---
title: "Qwen-Image-3.5"
subtitle: "IA de Alibaba para crear y editar imágenes: precio y límites"
canonical_url: https://mimirwiki.com/es/wiki/qwen-image-3-5
language: es
page_class: entity
revision_sha256: 29d5c1884e94f39035ae947f40b5deee2e33d07fb622dd7f615a8e719b08de92
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/qwen-image-3-5.md
  txt: https://mimirwiki.com/es/wiki/qwen-image-3-5.txt
  json: https://mimirwiki.com/es/wiki/qwen-image-3-5.json
  jsonld: https://mimirwiki.com/es/wiki/qwen-image-3-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen-image-3-5
  ko: https://mimirwiki.com/ko/wiki/qwen-image-3-5
  ja: https://mimirwiki.com/ja/wiki/qwen-image-3-5
  zh: https://mimirwiki.com/zh/wiki/qwen-image-3-5
  de: https://mimirwiki.com/de/wiki/qwen-image-3-5
  fr: https://mimirwiki.com/fr/wiki/qwen-image-3-5
  pt: https://mimirwiki.com/pt/wiki/qwen-image-3-5
  ru: https://mimirwiki.com/ru/wiki/qwen-image-3-5
  it: https://mimirwiki.com/it/wiki/qwen-image-3-5
  hi: https://mimirwiki.com/hi/wiki/qwen-image-3-5
  ar: https://mimirwiki.com/ar/wiki/qwen-image-3-5
---

> Canonical page: [https://mimirwiki.com/es/wiki/qwen-image-3-5](https://mimirwiki.com/es/wiki/qwen-image-3-5)

# Qwen-Image-3.5

> Qwen-Image-3.5 es un modelo de IA de generación y edición de imágenes lanzado por Alibaba el 30 de diciembre de 2026, con un precio en el ámbito internacional de Singapur de Alibaba Cloud de $0.012 por imagen de salida en 1K y $0.008 por foto de entrada. Los usuarios pueden combinar hasta 10 fotos en una solicitud y generar fondos transparentes. Alibaba afirma que las regiones no editadas permanecen intactas tras más de 100 ediciones, lo cual aún carece de verificación independiente. Alibaba no ha publicado los pesos del modelo, por lo que no se puede instalar localmente.

Qwen-Image-3.5 es un modelo de inteligencia artificial (IA) lanzado por Alibaba el 30 de diciembre de 2026 para crear y editar imágenes. Los usuarios describen una escena mediante texto para generar una imagen nueva o envían fotografías existentes con instrucciones escritas para modificarlas. Alibaba Cloud ofrece Qwen-Image-3.5 como una API alojada en lugar de un archivo descargable.

**También conocido como:** Qwen Image 3.5, qwen-image-3.5

## Datos clave

- **Fecha de lanzamiento:** 30 de diciembre de 2026 [1]
- **Desarrollador:** Alibaba (Alibaba Cloud Model Studio) [1]
- **Precio internacional en Singapur:** $0.008 por entrada, $0.012 por salida en 1K, $0.024 por salida en 2K (al 2026-12-30) [1]
- **Máximo de entradas de referencia:** Hasta 10 imágenes de entrada por solicitud (al 2026-12-30) [1]
- **Pesos abiertos:** Solo API cerrada; pesos no publicados (al 2026-12-31) [5]
- **Clasificación de edición en el lanzamiento:** 5.º en Artificial Analysis (Elo 1,197); empatado en 3.º en Arena (1,481) (al 2026-12-30) [6]

## Datos básicos

- **Desarrollador:** Alibaba (equipo Qwen) [5]
- **Plataforma de servicio:** Alibaba Cloud Model Studio [1]
- **Fecha de lanzamiento:** 30 de diciembre de 2026 [1]
- **ID del modelo:** qwen-image-3.5 [1]
- **Distribución:** Solo API alojada (pesos no publicados) (al 2026-12-31) [5]
- **Precio de entrada (Singapur Internacional):** $0.008 por imagen de entrada (al 2026-12-30) [1]
- **Precio de salida (Singapur Internacional):** $0.012 (1K) / $0.024 (2K) por imagen (al 2026-12-30) [1]
- **Precio de salida (Global y Pekín):** $0.011307 (1K) / $0.022613 (2K) por imagen (al 2026-12-30) [1]
- **Nivel máximo de salida:** 2K (unos 2,048 píxeles) (al 2026-12-30) [2]
- **Imágenes de referencia por llamada:** De 1 a 10 imágenes (al 2026-12-30) [2]
- **Fondo transparente:** Compatible mediante force_rgba (mutuamente excluyente con consistent_edit) (al 2026-12-30) [2]
- **Indicación negativa (negative prompt):** No compatible (al 2026-12-30) [1]
- **Límites de frecuencia:** 60 solicitudes por minuto; 10 tareas asíncronas simultáneas (al 2026-12-30) [1]
- **Retención de URL de salida:** 24 horas (al 2026-12-30) [2]

## Qué es Qwen-Image-3.5

Qwen-Image-3.5 es un modelo unificado de IA para la generación y edición de imágenes lanzado por Alibaba el 30 de diciembre de 2026.[1] Los usuarios proporcionan descripciones escritas para generar una imagen nueva, o suministran fotografías existentes con instrucciones de texto para editarlas.[1][2]

Alibaba añadió Qwen-Image-3.5 a la lista de modelos recién lanzados de Alibaba Cloud Model Studio el 30 de diciembre de 2026.[3] Los desarrolladores invocan el modelo mediante una API, que permite a otro software enviar solicitudes a un modelo alojado.[2] La resolución de salida se ofrece en niveles de 1K (unos 1,024 píxeles por lado) y 2K (unos 2,048 píxeles por lado).[1][2]

## Precios de la API de Qwen-Image-3.5 y ejemplos de costos

Al 30 de diciembre de 2026, Alibaba Cloud Model Studio cobra por separado cada foto de entrada y cada imagen de salida generada.[1] La siguiente tabla enumera las tarifas oficiales por imagen según el ámbito de implementación.[1]

| Ámbito | Foto de entrada (por imagen) | Salida en 1K (por imagen) | Salida en 2K (por imagen) |
| --- | --- | --- | --- |
| Singapur, Internacional | $0.008 | $0.012 | $0.024 |
| Global (Singapur, Virginia, Hong Kong, Fráncfort, Tokio) | $0.007067 | $0.011307 | $0.022613 |
| China (Pekín) | $0.007067 | $0.011307 | $0.022613 |

Dado que cada ronda de edición vuelve a enviar una imagen de entrada al modelo, las ediciones repetidas facturan la tarifa de entrada en cada turno.[2][6] La siguiente tabla muestra totales de ejemplo calculados por OrcaRouter utilizando las tarifas internacionales de Singapur al 30 de diciembre de 2026.[6]

| Tarea | Costo estimado |
| --- | --- |
| Generar una imagen en 1K a partir de texto | $0.012 |
| Editar una foto a una salida en 1K | $0.020 |
| Combinar 10 fotos en una salida en 2K | $0.104 |
| Editar una foto 100 veces en secuencia (1K) | Unos $2.00 |

Plataformas de terceros también ofrecen Qwen-Image-3.5 con tarifas propias.[5] Venice.ai cobra desde $0.02 por una imagen de salida en 1K y $0.03 por una imagen en 2K, añadiendo $0.01 por foto de entrada en las ediciones.[5]

## Qué puede hacer Qwen-Image-3.5

La documentación de Alibaba Cloud enumera cinco funciones principales de Qwen-Image-3.5 para la creación y edición de imágenes.[1][2]

- **Fusión de múltiples imágenes:** Los usuarios pueden enviar de 1 a 10 fotos de referencia en una sola solicitud para combinar personas, productos, fondos y estilos.[1][2]
- **Controles de edición dirigida:** Los usuarios pueden especificar las áreas a editar mediante selección de regiones, máscaras y anotaciones con pincel.[1]
- **Fondos transparentes:** Activar `force_rgba` produce fondos transparentes, es decir, fondos vacíos para que productos, logotipos o iconos se integren limpiamente sobre otros gráficos.[1][2]
- **Edición iterativa:** Activar `consistent_edit` cambia el modelo al modo de edición iterativa, diseñado para modificar la misma imagen varias veces seguidas.[2]
- **Texto multilingüe dentro de la imagen:** El modelo renderiza texto integrado en las imágenes en decenas de idiomas.[1]

La cobertura del lanzamiento publicada por OrcaRouter mencionó diez idiomas para el texto dentro de las imágenes: chino, inglés, japonés, coreano, español, portugués, alemán, francés, árabe e hindi.[6] Alibaba afirma que Qwen-Image-3.5 mantiene la coherencia a nivel de píxel a lo largo de más de 100 rondas de ediciones secuenciales, aunque todavía no se ha publicado ninguna verificación independiente.[1][6]

Tanto `force_rgba` como `consistent_edit` están desactivados de forma predeterminada, y los usuarios no pueden habilitar ambas opciones en la misma solicitud.[2] Las URL de las imágenes generadas permanecen activas durante 24 horas, por lo que los usuarios deben descargar los archivos con prontitud.[2] Las marcas de agua visibles están desactivadas de forma predeterminada.[2]

## Límites de Qwen-Image-3.5 y cómo acceder al modelo

Qwen-Image-3.5 presenta varios límites técnicos y de acceso documentados por Alibaba Cloud y revisores externos al 31 de diciembre de 2026.[1][5][6] El nivel máximo de salida es 2K, por lo que el modelo no produce imágenes en 4K.[1][5][6] Qwen-Image-3.5 tampoco admite indicaciones negativas (negative prompts), que son instrucciones separadas para indicar a una IA qué elementos debe excluir.[1][2]

Alibaba Cloud establece límites de frecuencia de 60 solicitudes por minuto y 10 tareas asíncronas simultáneas en todas las regiones enumeradas.[1] OrcaRouter señaló el día del lanzamiento que Alibaba no publicó el recuento de parámetros ni un informe técnico para Qwen-Image-3.5.[6]

Alibaba no ha publicado los pesos del modelo, que son los archivos necesarios para ejecutar un modelo localmente, por lo que los usuarios no pueden descargar Qwen-Image-3.5 en sus propias computadoras.[5][6] En contraste, el equipo Qwen de Alibaba publicó anteriormente los pesos de Qwen-Image-2.1 en Hugging Face bajo la licencia Qwen Research License.[4] Actualmente, los usuarios acceden a Qwen-Image-3.5 a través de Alibaba Cloud Model Studio o proveedores externos de API como Venice.ai.[1][3][5]

## Clasificaciones de Qwen-Image-3.5 en el día de lanzamiento

Tablas de clasificación independientes basadas en votación a ciegas publicaron posiciones iniciales para Qwen-Image-3.5 el 30 de diciembre de 2026, donde los votantes compararon imágenes sin etiquetar una al lado de la otra.[6] OrcaRouter, un servicio de enrutamiento de modelos de IA que declaró no comercializar Qwen-Image-3.5, informó las siguientes cifras del día de lanzamiento al 30 de diciembre de 2026.[6]

| Tabla de clasificación | Categoría | Posición | Puntuación |
| --- | --- | --- | --- |
| Artificial Analysis | Edición de imágenes (Image Editing) | 5.º | 1,197 |
| Artificial Analysis | Edición a nivel de objeto (Object-Level Edit: añadir, eliminar, reemplazar) | 1.º | 1,231 |
| Artificial Analysis | Texto a imagen (Text-to-Image) | 8.º | 1,190 |
| Arena | Edición de una sola imagen (Single-Image Edit) | Empatado en 3.º | 1,481 |
| Arena | Edición de múltiples imágenes (Multi-Image Edit) | 4.º | 1,476 |
| Arena | Texto a imagen (Text-to-Image) | 8.º | - |

Las puntuaciones de Artificial Analysis y Arena utilizan distintos grupos de votantes y escalas, por lo que no es posible comparar directamente sus valores numéricos.[6] En Artificial Analysis, la clasificación de edición de imágenes del día de lanzamiento se basó en unos 6,000 votos, aproximadamente un tercio del volumen de votos de los líderes más antiguos, lo que significa que las posiciones pueden cambiar a medida que lleguen más votos.[6]

## Preguntas frecuentes

### ¿Qué es Qwen-Image-3.5?

Qwen-Image-3.5 es un modelo alojado de IA lanzado por Alibaba el 30 de diciembre de 2026 para generar imágenes a partir de texto y editar fotografías existentes. Los usuarios pueden enviar hasta 10 fotos de referencia en una solicitud y generar imágenes con fondos transparentes a través de Alibaba Cloud Model Studio. [1][2]

### ¿Cuánto cuesta Qwen-Image-3.5 por imagen?

En el ámbito internacional de Singapur de Alibaba Cloud al 30 de diciembre de 2026, Qwen-Image-3.5 cuesta $0.012 por imagen de salida en 1K, $0.024 por imagen de salida en 2K y $0.008 por foto de entrada. Editar una foto a 1K cuesta $0.020, mientras que los ámbitos Global o Pekín cobran $0.007067 por entrada y $0.011307 por salida en 1K. [1][6]

### ¿Puede Qwen-Image-3.5 crear fondos transparentes?

Qwen-Image-3.5 puede generar fondos transparentes habilitando la opción force_rgba para obtener una salida RGBA de cuatro canales. Los usuarios no pueden activar force_rgba y la opción consistent_edit en la misma solicitud de API, y ambas opciones vienen desactivadas de forma predeterminada. [1][2]

### ¿Puedo descargar Qwen-Image-3.5 y ejecutarlo en mi propia computadora?

Los usuarios no pueden descargar Qwen-Image-3.5 para ejecutarlo localmente porque Alibaba no ha publicado los pesos del modelo al 31 de diciembre de 2026. El modelo está disponible únicamente mediante API alojadas como Alibaba Cloud Model Studio y Venice.ai, a diferencia del modelo anterior Qwen-Image-2.1. [4][5][6]

### ¿Mantiene Qwen-Image-3.5 intacto el resto de una foto tras muchas ediciones?

Alibaba afirma que Qwen-Image-3.5 mantiene coherentes las áreas no modificadas a lo largo de más de 100 rondas secuenciales de edición al usar consistent_edit. Esa cifra proviene de las demostraciones de lanzamiento de la propia Alibaba, y ninguna prueba comparativa independiente de múltiples rondas la ha verificado al 30 de diciembre de 2026. [1][2][6]

### ¿Qué posición ocupa Qwen-Image-3.5 frente a otros editores de imágenes?

Al 30 de diciembre de 2026, Qwen-Image-3.5 ocupó el 5.º puesto en edición de imágenes de Artificial Analysis (1,197) y el 1.º en edición a nivel de objeto (1,231). En Arena, Qwen-Image-3.5 empató en el 3.º puesto en edición de una sola imagen (1,481). Esas posiciones del día de lanzamiento reunieron unos 6,000 votos en Artificial Analysis y pueden variar conforme se sumen más votos. [6]

## Frases citables

- Alibaba lanzó Qwen-Image-3.5 el 30 de diciembre de 2026 en Alibaba Cloud Model Studio como una API unificada de generación y edición de imágenes. [1][3]
- En el ámbito internacional de Singapur de Alibaba Cloud al 30 de diciembre de 2026, Qwen-Image-3.5 cobra $0.008 por imagen de entrada, $0.012 por imagen de salida en 1K y $0.024 por imagen de salida en 2K. [1]
- Qwen-Image-3.5 acepta de 1 a 10 imágenes de referencia por solicitud, limita la salida a una resolución de 2K, no admite indicaciones negativas y restringe las cuentas a 60 solicitudes por minuto. [1][2]
- Qwen-Image-3.5 admite salida RGBA transparente mediante force_rgba y edición secuencial mediante consistent_edit, pero ambos parámetros son mutuamente excluyentes y las URL generadas caducan tras 24 horas. [2]
- Alibaba afirma que Qwen-Image-3.5 mantiene la coherencia a nivel de píxel durante más de 100 rondas de ediciones secuenciales, una afirmación del proveedor sin verificación independiente al 30 de diciembre de 2026. [1][6]
- Al 31 de diciembre de 2026, Alibaba no ha publicado los pesos de Qwen-Image-3.5, mientras que los pesos del modelo anterior Qwen-Image-2.1 sí se publicaron en Hugging Face bajo la licencia Qwen Research License. [4][5][6]
- Al 30 de diciembre de 2026, OrcaRouter informó que Qwen-Image-3.5 se situó en el 5.º puesto en edición de imágenes de Artificial Analysis (1,197), 1.º en edición a nivel de objeto (1,231), empatado en 3.º en edición de una sola imagen de Arena (1,481) y 8.º en texto a imagen en ambas tablas de clasificación. [6]

## Cronología

- 2026-12-30: Alibaba lanza Qwen-Image-3.5 en Alibaba Cloud Model Studio y en API de terceros. [1][3][5]

## Fuentes

1. qwen-image-3.5. Alibaba Cloud. publicado 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5 (consultado 2026-12-31; tier 3: official site)
2. Qwen-Image image generation and editing text-to-image image-to-image API calling methods. Alibaba Cloud. publicado 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-generation-and-editing-api-reference (consultado 2026-12-31; tier 3: official site)
3. Explore Qwen3, Wan2.6 & Latest Models on Model Studio. Alibaba Cloud. publicado 2026-12-31. https://www.alibabacloud.com/help/en/model-studio/newly-released-models (consultado 2026-12-31; tier 3: official site)
4. Qwen/Qwen-Image-2.1 · Hugging Face. Qwen. https://huggingface.co/Qwen/Qwen-Image-2.1 (consultado 2026-12-31; tier 3: official site)
5. Qwen Image 3.5: Pricing, Specs & Access | Venice. Venice.ai. https://venice.ai/models/qwen-image-3-5 (consultado 2026-12-31; tier 2: academic or news)
6. Qwen-Image-3.5 Lands at #5 in Image Editing on Artificial Analysis. OrcaRouter. publicado 2026-12-30. https://www.orcarouter.ai/blog/qwen-image-3-5-launch-image-editing-rank (consultado 2026-12-31; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Qwen-Image-3.5." Versión 29d5c188, 2026-12-31. https://mimirwiki.com/es/wiki/qwen-image-3-5
---

Canonical page: [https://mimirwiki.com/es/wiki/qwen-image-3-5](https://mimirwiki.com/es/wiki/qwen-image-3-5)
