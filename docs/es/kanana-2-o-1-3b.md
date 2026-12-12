---
title: "Kanana-2-o-1.3b"
subtitle: "Modelo de IA omnimodal compacto de Kakao que se ejecuta en el dispositivo y genera respuestas de texto a partir de texto, imágenes y audio"
canonical_url: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b
language: es
page_class: entity
revision_sha256: 1cf607b9d225abac21a2d1f7b6c3108e8ea84e237b4c4cc5bda3e1295f7a1381
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b.md
  txt: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b.txt
  json: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b.json
  jsonld: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/kanana-2-o-1-3b
  ko: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b
  ja: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b
  zh: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b
  de: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b
  fr: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b
  pt: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b
  ru: https://mimirwiki.com/ru/wiki/kanana-2-o-1-3b
  it: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b
  hi: https://mimirwiki.com/hi/wiki/kanana-2-o-1-3b
  ar: https://mimirwiki.com/ar/wiki/kanana-2-o-1-3b
---

> Canonical page: [https://mimirwiki.com/es/wiki/kanana-2-o-1-3b](https://mimirwiki.com/es/wiki/kanana-2-o-1-3b)

# Kanana-2-o-1.3b

> Kanana-2-o-1.3b es un modelo omnimodal ligero de Kakao diseñado para ejecutarse en el dispositivo. Se publicó el 11 de diciembre de 2026 junto con una variante W4A16 cuantizada a 4 bits y un modelo auxiliar DFlash2 para decodificación especulativa. Combina un modelo de lenguaje de 1.290 millones de parámetros con codificadores compactos de visión y audio, para un total de 1.530 millones. Bajo la licencia abierta Kanana, admite transcripción y traducción de voz en tiempo real en coreano e inglés, diarización de hasta 7 hablantes en audios de hasta 20 minutos y llamadas a herramientas.

Kanana-2-o-1.3b es un modelo de IA omnimodal compacto diseñado para ejecutarse en el dispositivo. Kakao lo publicó el 11 de diciembre de 2026 en Hugging Face bajo la licencia abierta Kanana. Sus componentes de lenguaje, visión y audio suman alrededor de 1.530 millones de parámetros. El modelo admite entradas combinadas de texto, imágenes y audio en coreano e inglés y genera salidas de texto.

**También conocido como:** kanana-2-o-1.3b, Kakao Kanana-2-o-1.3b

## Datos clave

- **Desarrollador:** Kakao Corp. [1]
- **Fecha de lanzamiento:** 2026-12-11 (Hugging Face) [1]
- **Parámetros totales:** 1.530 millones (LLM de 1.290 millones más codificadores de visión y audio) [3]
- **Modalidades:** Entrada de texto, imágenes y audio; salida de texto [3]
- **Licencia:** Licencia abierta Kanana (uso comercial sujeto a condiciones) [4]

## Datos básicos

- **Nombre del modelo:** Kanana-2-o-1.3b [3]
- **Desarrollador:** Kakao Corp. [1]
- **Fecha de lanzamiento:** 2026-12-11 [1]
- **Idiomas:** Coreano e inglés [3]
- **Parámetros totales:** 1.530 millones (LLM de 1.290 millones, codificadores de 238,5 millones) [3]
- **Variantes publicadas:** Base (BF16), W4A16 de 4 bits y modelo auxiliar DFlash2 [1]
- **Reconocimiento automático del habla con varios hablantes:** Hasta 7 hablantes y hasta 20 minutos [3]
- **Licencia:** Licencia abierta Kanana (fechada el 17 de julio de 2025) [4]
- **Repositorio:** huggingface.co/kakaocorp/kanana-2-o-1.3b [3]

## Arquitectura y variantes publicadas de Kanana-2-o-1.3b

Tras presentar su hoja de ruta en if(kakao)26 en octubre de 2026 y publicar por separado sus codificadores de visión (octubre de 2026) y audio (diciembre de 2026), Kakao publicó Kanana-2-o-1.3b el 11 de diciembre de 2026 en Hugging Face.[1][2][3] El modelo está diseñado para ejecutarse localmente en teléfonos inteligentes y otros dispositivos con recursos limitados, sin enviar fotografías ni grabaciones de voz a servidores externos. Combina cinco módulos que suman 1.530 millones de parámetros.[1][3]

| Componente | Nombre del módulo | Parámetros |
| --- | --- | --- |
| Modelo de lenguaje | kanana-2-1.3b-instruct | 1.290 millones |
| Codificador de visión | kanana-2-vision-encoder-tiny | 98,7 millones |
| Proyector de visión | Fusión de parches de 2 × 2 (MLP) | 6,8 millones |
| Codificador de audio | kanana-2-audio-encoder-tiny | 122 millones |
| Proyector de audio | C-Abstractor unidimensional | 11 millones |
| Total | Kanana-2-o-1.3b | 1.530 millones |

Junto con los pesos base en formato BF16, Kakao publicó una rama cuantizada a 4 bits (`w4a16`) que reduce el consumo de memoria a aproximadamente un tercio y una rama auxiliar (`dflash2`) que incluye un modelo de borrador para acelerar la generación mediante decodificación especulativa.[1][3][5][6]

## Capacidades omnimodales y funciones de voz de Kanana-2-o-1.3b

Kanana-2-o-1.3b procesa texto, imágenes y audio conjuntamente en una sola solicitud y genera respuestas de texto en coreano e inglés.[1][3] Por ejemplo, se puede enviar la fotografía de un aviso junto con una pregunta oral para que el modelo interprete ambas entradas en conjunto, o dar instrucciones escritas que hagan referencia a un fragmento de audio.[1][3]

Según la ficha oficial del modelo en Hugging Face, Kanana-2-o-1.3b admite la transcripción de voz a texto (STT) y la traducción entre coreano e inglés en tiempo real, con salidas de texto en bloques breves mientras sigue llegando el audio. También admite el reconocimiento automático del habla (ASR) con etiquetas de hablante y marcas de tiempo para hasta 7 hablantes y hasta 20 minutos de audio, así como llamadas a funciones o herramientas a partir de solicitudes escritas u orales mediante la interfaz de herramientas de OpenAI.[3] El modelo puede cargarse con Hugging Face Transformers (`trust_remote_code=True`) o desplegarse con vLLM.[3]

## Resultados de evaluación de Kanana-2-o-1.3b y pruebas de referencia sobre el habla en coreano

En su anuncio del 11 de diciembre de 2026, Kakao informó que había evaluado Kanana-2-o-1.3b en 52 pruebas de referencia agrupadas en 6 ámbitos. Según Kakao, el modelo obtuvo una puntuación media de 74,1 en comprensión de imágenes en coreano (13,1 puntos por encima de HyperCLOVAX-SEED-Omni-8B de Naver en la comparación de Kakao) y de 65,6 en comprensión de audio en coreano (0,3 puntos por encima de Raon-Speech-9B de Krafton).[1]

La ficha oficial del modelo cita dos trabajos sobre la evaluación del habla en coreano. El primero presenta KVoiceBench, KOpenAudioBench y KMMAU (arXiv:2605.27984, con 12.345 muestras de preguntas y respuestas orales en coreano y de comprensión de audio). El segundo presenta KoALa-Bench (arXiv:2604.19782, publicado en EMNLP 2026), que abarca seis tareas sobre comprensión del habla en coreano, fidelidad y preguntas de comprensión auditiva sobre la cultura coreana y del examen de acceso a la universidad (CSAT).[3][7][8]

## Condiciones de la licencia de Kanana-2-o-1.3b y aspectos pendientes de verificación

Kanana-2-o-1.3b se distribuye bajo el Acuerdo de Licencia Abierta de Kanana, fechado el 17 de julio de 2025. El acuerdo concede una licencia limitada, no exclusiva, de alcance mundial y libre de regalías para usar, modificar y redistribuir el modelo. Exige cumplir las directrices de Kakao sobre IA responsable, conservar los avisos, identificar las modificaciones y mostrar «Powered by Kanana» en las interfaces o la documentación correspondientes.[4] La sección 4.1 exige una licencia comercial independiente de Kakao para ofrecer o revender acceso a terceros mediante una API o servicios en la nube, incorporar el modelo a soluciones de integración de sistemas o de instalación local para terceros, u ofrecerlo o revenderlo integrado en productos de terceros que lo ejecuten en el dispositivo. Fuera de los casos previstos en la sección 4.1, la sección 4.2 permite utilizar el modelo para desarrollar y operar servicios propios sin una licencia comercial independiente.[4] Kakao no reivindica derechos sobre los resultados generados.[4]

Al 12 de diciembre de 2026, seguían pendientes de verificación las mediciones independientes de la velocidad de inferencia, el uso de memoria y el consumo de batería en distintos teléfonos inteligentes, la calidad en condiciones reales con grabaciones largas y dialectos regionales del coreano, y la determinación, caso por caso, de los requisitos de licencia comercial para modelos de negocio específicos.[1][3][4]

## Preguntas frecuentes

### ¿Qué tipos de entrada y salida admite Kanana-2-o-1.3b?

Kanana-2-o-1.3b admite texto, imágenes y audio por separado o combinados en una misma solicitud, en coreano e inglés, y responde mediante texto. Puede interpretar documentos y fotografías, transcribir y traducir voz en tiempo real, transcribir audios con varios hablantes y llamar a herramientas a partir de instrucciones escritas u orales. [1][3]

### ¿Qué variantes de Kanana-2-o-1.3b se ofrecen para su despliegue en dispositivos?

Además de los pesos base en formato BF16, con 1.530 millones de parámetros, Kakao publicó una rama W4A16 cuantizada a 4 bits que reduce el uso de memoria a aproximadamente un tercio y una rama DFlash2 que incluye un modelo de borrador para acelerar la generación mediante decodificación especulativa. [1][5][6]

### ¿Cuáles son los límites de la transcripción con varios hablantes en Kanana-2-o-1.3b?

Según la ficha oficial del modelo publicada por Kakao, Kanana-2-o-1.3b admite el reconocimiento automático del habla en conversaciones de hasta 20 minutos con hasta 7 hablantes, e incluye etiquetas de hablante y marcas de tiempo. [3]

### ¿Se puede usar Kanana-2-o-1.3b con fines comerciales bajo la licencia abierta Kanana?

Sí, con condiciones. La sección 4.2 permite utilizar Kanana-2-o-1.3b para desarrollar y operar servicios propios sin una licencia comercial independiente si se cumplen las normas de atribución y de IA responsable. La sección 4.1 exige una licencia comercial independiente de Kakao para ofrecer o revender el modelo a terceros mediante una API o la nube, mediante soluciones de integración de sistemas o de instalación local, o integrado en productos que lo ejecuten en el dispositivo. [4]

### ¿Qué pruebas de referencia se citaron para evaluar el audio en coreano en Kanana-2-o-1.3b?

Kakao informó que había realizado 52 pruebas de referencia en 6 ámbitos, con puntuaciones de 74,1 en comprensión de imágenes y de 65,6 en comprensión de audio, ambas en coreano. En la ficha del modelo en Hugging Face citó KVoiceBench, KOpenAudioBench, KMMAU (arXiv:2605.27984) y KoALa-Bench (arXiv:2604.19782). [1][3][7][8]

## Frases citables

- Kakao publicó Kanana-2-o-1.3b en Hugging Face el 11 de diciembre de 2026 como modelo omnimodal diseñado para ejecutarse en el dispositivo, con entradas de texto, imágenes y audio y salidas de texto. [1][3]
- Kanana-2-o-1.3b suma 1.530 millones de parámetros. Combina el modelo de lenguaje kanana-2-1.3b-instruct, de 1.290 millones de parámetros, con codificadores compactos de visión (98,7 millones) y audio (122 millones), además de los proyectores. [3]
- Junto con los pesos base en formato BF16, Kakao publicó una rama W4A16 cuantizada a 4 bits que reduce el uso de memoria a aproximadamente un tercio y una rama DFlash2 con un modelo de borrador para decodificación especulativa. [1][5][6]
- Kanana-2-o-1.3b admite la transcripción y traducción de voz en tiempo real en coreano e inglés, así como la diarización de hasta 7 hablantes en audios de hasta 20 minutos. [3]
- En la evaluación de Kakao, que abarcó 52 pruebas de referencia en 6 ámbitos, Kanana-2-o-1.3b obtuvo puntuaciones medias de 74,1 en comprensión de imágenes en coreano y de 65,6 en comprensión de audio en coreano. [1]
- La licencia abierta Kanana permite operar un servicio propio sin una licencia comercial independiente. Para ofrecer o revender el modelo a terceros mediante una API o servicios en la nube, soluciones de integración de sistemas o de instalación local, o integrado en productos que lo ejecuten en el dispositivo, se requiere una licencia comercial independiente de Kakao. [4]

## Cronología

- 2025-07-17: Kakao fecha el Acuerdo de Licencia Abierta de Kanana, que rige la publicación de los modelos Kanana. [4]
- 2026-10: Kakao presenta en if(kakao)26 su hoja de ruta para el desarrollo omnimodal de código abierto y publica su codificador de visión. [1]
- 2026-12: Kakao publica su codificador de audio por separado antes de lanzar el modelo omnimodal integrado. [1]
- 2026-12-11: Kakao publica Kanana-2-o-1.3b en Hugging Face en las ramas BF16, W4A16 y DFlash2, junto con un artículo técnico en su blog. [1][2][3]

## Fuentes

1. 카카오, 온디바이스 옴니모달 AI 모델 오픈소스 공개…기기에서 텍스트·이미지·음성 이해. Kakao Corp.. publicado 2026-12-11. https://www.kakaocorp.com/page/detail/12224?lang=KOR (consultado 2026-12-12; tier 3: official site)
2. 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기. Kakao Tech. publicado 2026-12-11. https://tech.kakao.com/posts/853 (consultado 2026-12-12; tier 3: official site)
3. kakaocorp/kanana-2-o-1.3b Model Card. Kakao Corp. (Hugging Face). publicado 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b (consultado 2026-12-12; tier 3: official site)
4. Kanana Open License Agreement. Kakao Corp.. publicado 2025-07-17. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/raw/main/LICENSE (consultado 2026-12-12; tier 3: official site)
5. kakaocorp/kanana-2-o-1.3b (w4a16 branch). Kakao Corp. (Hugging Face). publicado 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/w4a16 (consultado 2026-12-12; tier 3: official site)
6. kakaocorp/kanana-2-o-1.3b (dflash2 branch). Kakao Corp. (Hugging Face). publicado 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/dflash2 (consultado 2026-12-12; tier 3: official site)
7. KVoiceBench, KOpenAudioBench, and KMMAU: Agent-Driven Korean Speech Benchmarks for Evaluating SpeechLMs. arXiv. publicado 2026-05-27. https://arxiv.org/abs/2605.27984 (consultado 2026-12-12; tier 2: academic or news)
8. KoALa-Bench: Evaluating Large Audio Language Models on Korean Speech Understanding and Faithfulness. arXiv. publicado 2026-03-30. https://arxiv.org/abs/2604.19782 (consultado 2026-12-12; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Kanana-2-o-1.3b." Versión 1cf607b9, 2026-12-12. https://mimirwiki.com/es/wiki/kanana-2-o-1-3b
---

Canonical page: [https://mimirwiki.com/es/wiki/kanana-2-o-1-3b](https://mimirwiki.com/es/wiki/kanana-2-o-1-3b)
