---
title: "EmbeddingGemma for Biomedicine"
subtitle: "El modelo de embedding biomédico multimodal de pesos abiertos de Google para búsqueda médica local, clasificación y RAG"
canonical_url: https://mimirwiki.com/es/wiki/embeddinggemma-biomed
language: es
page_class: entity
revision_sha256: 317a7e0713b984985c78fc9d48d53fa613110794814a635960ada47ebf048112
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/embeddinggemma-biomed.md
  txt: https://mimirwiki.com/es/wiki/embeddinggemma-biomed.txt
  json: https://mimirwiki.com/es/wiki/embeddinggemma-biomed.json
  jsonld: https://mimirwiki.com/es/wiki/embeddinggemma-biomed.jsonld
translations:
  en: https://mimirwiki.com/wiki/embeddinggemma-biomed
  ko: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed
  ja: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed
  zh: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed
  de: https://mimirwiki.com/de/wiki/embeddinggemma-biomed
  fr: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed
  pt: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed
  ru: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed
  it: https://mimirwiki.com/it/wiki/embeddinggemma-biomed
  hi: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed
  ar: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed
---

> Canonical page: [https://mimirwiki.com/es/wiki/embeddinggemma-biomed](https://mimirwiki.com/es/wiki/embeddinggemma-biomed)

# EmbeddingGemma for Biomedicine

> Construido sobre EmbeddingGemma 2 (basado en Gemma 4), el punto de control unificado de 740M parámetros permite a los desarrolladores cargar 270M de parámetros activos para solo texto (~550 MB de memoria) o 440M para texto y visión (~880 MB en bfloat16), admitiendo una ventana de contexto de 8192 tokens, truncamiento Matryoshka a 512 o 256 dimensiones y ejecución local con LiteRT-LM. Google informa de victorias en 32 de 33 tareas biomédicas principales frente a líneas base especialistas, señalando que los pesos están sujetos a los términos de uso de HAI-DEF y requieren validación específica antes de cualquier uso clínico. La reproducibilidad hospitalaria independiente sigue sin confirmarse.

EmbeddingGemma for Biomedicine es un modelo de embedding multimodal compacto de pesos abiertos lanzado por Google el 17 de diciembre de 2026 bajo los fundamentos de desarrollador de IA en salud (HAI-DEF) que mapea imágenes médicas, texto clínico y perfiles de expresión génica de célula única en un espacio vectorial compartido de 768 dimensiones.

**También conocido como:** EmbeddingGemma for Biomedicine, EmbeddingGemma Biomed, 임베딩젬마 생의학 모델

## Datos clave

- **Desarrollador:** Google (Health AI Developer Foundations / HAI-DEF) [1]
- **Fecha de lanzamiento:** 17 de diciembre de 2026 [1]
- **Arquitectura y tamaño:** EmbeddingGemma 2 / base Gemma 4; 740M unificados (270M texto, 440M texto+visión) [2]
- **Salida y contexto:** Vectores de 768d (truncables a 512d/256d vía MRL); contexto de 8192 tokens [2]
- **Términos de uso:** Términos de uso de Health AI Developer Foundations (HAI-DEF) [6]

## Datos básicos

- **Desarrollador:** Google Health / Google [1]
- **Fecha de lanzamiento:** 17 de diciembre de 2026 [1]
- **Arquitectura base:** EmbeddingGemma 2 (construido sobre Gemma 4) [2]
- **Modalidades:** Imágenes médicas (2D/multivista), texto clínico, expresión génica de célula única [2]
- **Dimensión vectorial:** 768d (truncamiento MRL a 512d o 256d) [2]
- **Soporte en dispositivo:** Paquetes LiteRT-LM (270M, 440M, 740M) [3]

## Resumen y alcance multimodal

El 17 de diciembre de 2026, Google lanzó EmbeddingGemma for Biomedicine como parte de su conjunto Health AI Developer Foundations (HAI-DEF)[1][2]. En lugar de generar respuestas en prosa directamente, el modelo produce embeddings numéricos para que los desarrolladores puedan construir flujos de trabajo de búsqueda local y privada, clasificación y generación aumentada por recuperación (RAG) en datos de salud heterogéneos sin transmitir registros de pacientes a servidores externos[2]. Proyecta imágenes médicas 2D y multivista (radiología, mamografía, dermatología, oftalmología, histopatología), texto clínico (registros médicos electrónicos, notas, guías, literatura biomédica) y perfiles de expresión génica de célula única serializados en un único espacio vectorial de 768 dimensiones[2]

## Diseño modular, ventana de contexto y ejecución en dispositivo

Construido sobre EmbeddingGemma 2 (que utiliza Gemma 4), el punto de control unificado de 740M parámetros es modular: los desarrolladores pueden cargar 270M de parámetros activos para cargas de trabajo de solo texto (aproximadamente 550 MB de memoria activa en bfloat16) o 440M de parámetros activos para texto y visión (aproximadamente 880 MB en bfloat16), proyectando todas las variantes en el mismo espacio vectorial[2]. El modelo admite una ventana de contexto de 8192 tokens capaz de codificar informes de radiología completos, resúmenes de pacientes FHIR multirecurso o mamografías de cribado de cuatro vistas en una sola pasada, y admite el truncamiento Matryoshka Representation Learning (MRL) de 768 a 512 o 256 dimensiones para índices vectoriales más pequeños[2]. Google distribuye los pesos a través de Google Cloud Model Garden, Hugging Face, Kaggle, un repositorio de GitHub de Google Health y paquetes en dispositivo LiteRT-LM documentados en Google AI Edge[3][4][5]

## Evaluaciones de desarrolladores y términos de uso

En su documentación para desarrolladores, Google informa que EmbeddingGemma for Biomedicine supera a las líneas base especialistas en 32 de 33 tareas biomédicas principales, incluyendo 26 de 27 evaluaciones de imagen y texto clínico frente a MedSigLIP y las 6 evaluaciones de sonda lineal de célula única humana frente a scFoundation[2]. La fusión de mamografías multivista elevó el AUROC BI-RADS zero-shot en VinDr-Mammo de 63.91 (vista única) a 75.29 (cuatro vistas), y emparejar el modelo con MedGemma 2 26B A4B mejoró el rendimiento en las 10 evaluaciones de RAG clínico y multimodal[2]. Los pesos del modelo se rigen por los Términos de Uso de Health AI Developer Foundations, y la tarjeta de modelo de Google señala que las puntuaciones reflejan evaluaciones específicas y que las aplicaciones posteriores requieren validación dedicada para cada tarea[3][6]

## Aspectos clínicos no confirmados y limitaciones

A fecha del 18 de diciembre de 2026, la reproducibilidad en entornos hospitalarios independientes para búsqueda y clasificación, los costos computacionales operativos reales en diversos entornos de TI clínica y la aprobación regulatoria de cualquier producto comercial de usuario final construido sobre EmbeddingGemma for Biomedicine siguen sin confirmarse[2][3][6]

## Preguntas frecuentes

### ¿Qué emite EmbeddingGemma for Biomedicine?

Emite vectores numéricos de 768 dimensiones (truncables a 512 o 256 dimensiones mediante Matryoshka Representation Learning) para búsqueda de similitud, clasificación y recuperación RAG en lugar de generar texto clínico de forma libre. [2]

### ¿Qué tipos de datos biomédicos puede embeber conjuntamente?

Codifica imágenes médicas 2D y multivista (radiología, mamografía, dermatología, oftalmología, histopatología), texto clínico (HRE, notas, directrices, literatura) y perfiles de expresión génica de célula única serializados en un espacio vectorial compartido. [2]

### ¿Puede EmbeddingGemma for Biomedicine ejecutarse localmente o en el dispositivo?

Sí. Utiliza alrededor de 550 MB (270M solo texto) u 880 MB (440M texto y visión) en bfloat16 y se distribuye con paquetes LiteRT-LM en el dispositivo para flujos de trabajo locales hospitalarios o perimetrales. [2][3][4]

### ¿Qué licencia o términos rigen los pesos del modelo?

El uso de los pesos de EmbeddingGemma for Biomedicine se rige por los Términos de Uso de Health AI Developer Foundations (HAI-DEF) de Google, y los productos médicos derivados requieren validación independiente específica de la tarea. [3][6]

## Frases citables

- Google lanzó EmbeddingGemma for Biomedicine el 17 de diciembre de 2026 bajo los términos de HAI-DEF para mapear imágenes médicas, texto clínico y perfiles de célula única en un espacio vectorial compartido de 768 dimensiones. [1][2]
- El punto de control modular de 740M parámetros permite cargar 270M de parámetros activos para texto (~550 MB) o 440M para texto y visión (~880 MB en bfloat16), con una ventana de contexto de 8192 tokens y truncamiento MRL a 512 o 256 dimensiones. [2]
- Google informa de victorias en 32 de 33 tareas biomédicas principales sobre líneas base especialistas (incluyendo 26 de 27 frente a MedSigLIP y 6 de 6 frente a scFoundation) y mejoras en 10 evaluaciones RAG con MedGemma 2 26B A4B. [2]
- Los pesos se distribuyen a través de Model Garden, Hugging Face, Kaggle, GitHub y LiteRT-LM bajo los Términos de Uso de HAI-DEF, requiriendo validación específica de la tarea antes de la implementación clínica. [3][4][5][6]

## Cronología

- 2024-11-15: Google actualiza los Términos de Uso de Health AI Developer Foundations (HAI-DEF) que rigen sus pesos de modelos de IA de salud abiertos. [6]
- 2026-12-17: Google anuncia EmbeddingGemma for Biomedicine y publica documentación para desarrolladores, tarjeta de modelo y pesos abiertos. [1][2][3]
- 2026-12-18: Google AI Edge actualiza la documentación de implementación en dispositivo LiteRT-LM para EmbeddingGemma for Biomedicine. [4]

## Fuentes

1. EmbeddingGemma for Biomedicine Official Announcement. Google. publicado 2026-12-17. https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/ (consultado 2026-12-18; tier 3: official site)
2. EmbeddingGemma for Biomedicine Overview. Google for Developers. publicado 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed (consultado 2026-12-18; tier 3: official site)
3. EmbeddingGemma for Biomedicine Model Card. Google for Developers. publicado 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card (consultado 2026-12-18; tier 3: official site)
4. EmbeddingGemma for Biomedicine - LiteRT-LM On-Device Guide. Google AI Edge. publicado 2026-12-18. https://developers.google.com/edge/litert-lm/models/embeddinggemma-biomed (consultado 2026-12-18; tier 3: official site)
5. Google-Health/embeddinggemma-biomed Official Repository. Google Health (GitHub). https://github.com/Google-Health/embeddinggemma-biomed (consultado 2026-12-18; tier 3: official site)
6. Health AI Developer Foundations Terms of Use. Google for Developers. publicado 2024-11-15. https://developers.google.com/health-ai-developer-foundations/terms (consultado 2026-12-18; tier 3: official site)

## Citar esta página

Mimirwiki. "EmbeddingGemma for Biomedicine." Versión 317a7e07, 2026-12-18. https://mimirwiki.com/es/wiki/embeddinggemma-biomed
---

Canonical page: [https://mimirwiki.com/es/wiki/embeddinggemma-biomed](https://mimirwiki.com/es/wiki/embeddinggemma-biomed)
