---
title: "Mistral 5"
subtitle: "La familia de modelos MoE multimodales de pesos abiertos NemoChonk de Mistral AI, presentada con Nano y Flash"
canonical_url: https://mimirwiki.com/es/wiki/mistral-5
language: es
page_class: entity
revision_sha256: a122f4251a1520111af630b2942081b63ca3aab67fc8aaec9f3f97ff6a6c88db
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/mistral-5.md
  txt: https://mimirwiki.com/es/wiki/mistral-5.txt
  json: https://mimirwiki.com/es/wiki/mistral-5.json
  jsonld: https://mimirwiki.com/es/wiki/mistral-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-5
  ko: https://mimirwiki.com/ko/wiki/mistral-5
  ja: https://mimirwiki.com/ja/wiki/mistral-5
  zh: https://mimirwiki.com/zh/wiki/mistral-5
  de: https://mimirwiki.com/de/wiki/mistral-5
  fr: https://mimirwiki.com/fr/wiki/mistral-5
  pt: https://mimirwiki.com/pt/wiki/mistral-5
  ru: https://mimirwiki.com/ru/wiki/mistral-5
  it: https://mimirwiki.com/it/wiki/mistral-5
  hi: https://mimirwiki.com/hi/wiki/mistral-5
  ar: https://mimirwiki.com/ar/wiki/mistral-5
---

> Canonical page: [https://mimirwiki.com/es/wiki/mistral-5](https://mimirwiki.com/es/wiki/mistral-5)

# Mistral 5

> Preentrenados conjuntamente con NVIDIA a traves de la Coalicion Nemotron, ambos modelos de vista previa aceptan entradas de texto e imagen, producen salidas de texto, admiten una ventana de contexto de 1 millon de tokens y ofrecen un esfuerzo de razonamiento ajustable (bajo, alto, maximo). Mistral 5 Nano reune 95.2B parametros totales y 6.7B activos para ejecutarse en una sola GPU H100 o H200, mientras que Mistral 5 Flash escala a 422.1B parametros totales y 24.1B activos. Ambos utilizan la Licencia de Pesos Abiertos del Ecosistema Mistral 5, que requiere un acuerdo comercial separado para proveedores de Model-as-a-Service u organizaciones que superen los 1 mil millones de dolares en ingresos consecutivos de 12 meses.

Mistral 5 (tambien apodada NemoChonks) es una familia de modelos de IA de mezcla de expertos (MoE) multimodal de pesos abiertos presentada en vista previa por la empresa francesa de IA Mistral AI el 17 de diciembre de 2026, comenzando con Mistral 5 Nano y Mistral 5 Flash.

**También conocido como:** Mistral 5, NemoChonks, Mistral 5 Nano, Mistral 5 Flash, Mistral 5 espanol

## Datos clave

- **Desarrollador:** Mistral AI (preentrenado conjuntamente con NVIDIA via Coalicion Nemotron) [2]
- **Fecha de vista previa:** 17 de diciembre de 2026 (vistas previas de Nano y Flash) [1]
- **Tamano de Mistral 5 Nano:** 95.2B totales / 6.7B parametros activos (1x H100 o H200) [2]
- **Tamano de Mistral 5 Flash:** 422.1B totales / 24.1B parametros activos (8x H100 / 4x H200 / 2x B200 o B300) [3]
- **Contexto y modalidades:** Ventana de contexto de 1M de tokens; entrada de texto e imagen, salida de texto [2]

## Datos básicos

- **Desarrollador:** Mistral AI (con NVIDIA) [1]
- **Fecha de vista previa:** 17 de diciembre de 2026 [1]
- **Modelos en vista previa:** Mistral 5 Nano (95.2B/6.7B), Mistral 5 Flash (422.1B/24.1B) [2]
- **Arquitectura:** Mezcla de Expertos (MoE), tokenizador n4-v6 (~262k vocabulario) [2]
- **Ventana de contexto:** 1.000.000 de tokens [2]
- **Licencia:** Licencia de Pesos Abiertos del Ecosistema Mistral 5 (MIT modificada) [4]

## Resumen y vista previa de diciembre de 2026

El 17 de diciembre de 2026, el laboratorio frances de IA Mistral AI anuncio la vista previa de su familia de modelos Mistral 5, apodada oficialmente NemoChonks, lanzando los pesos abiertos para Mistral 5 Nano y Mistral 5 Flash[1][6]. Ambos modelos fueron preentrenados conjuntamente con NVIDIA a traves de la Coalicion Nemotron y estan diseniados para ofrecer capacidades de razonamiento y programacion de clase de frontera con huellas de parametros activos mas pequenias que los modelos de frontera de pesos abiertos competidores[1][2][3]. Informes independientes de TechCrunch citaron al vicepresidente de ciencia de Mistral, Pierre Stock, afirmando que el lanzamiento llega cuatro meses despues de Mistral Flash 4 y apunta a la competencia de pesos abiertos contra los principales laboratorios chinos de IA, incluido DeepSeek[6].

## Arquitectura y especificaciones del modelo

Ambas variantes de vista previa de Mistral 5 utilizan una arquitectura de mezcla de expertos (MoE) dispersa con el tokenizador n4-v6 (aproximadamente 262,000 de vocabulario), aceptan entradas de texto e imagen para producir salidas de texto, admiten una ventana de contexto de 1 millon de tokens y exponen controles de esfuerzo de razonamiento por solicitud (bajo, alto y maximo, predeterminado en alto)[2][3]. Mistral 5 Nano Preview (NemoChonk-Nano-95B-A7B-Preview) contiene 95.2 mil millones de parametros totales con 6.7 mil millones de parametros activos en precision MXFP4 y esta dimensionado para servir en una sola GPU NVIDIA H100 o H200[2]. Mistral 5 Flash Preview (NemoChonk-Flash-422B-A24B-Preview) escala a 422.1 mil millones de parametros totales con 24.1 mil millones de parametros activos, apuntando a cargas de trabajo de agentes y programacion de multiples pasos en hardware 8x H100, 4x H200, 2x B200 o 2x B300[3]. Mistral tambien publico un repositorio de GitHub dedicado que admite el despliegue autohospedado de ambos puntos de control de vista previa[5].

## Licencia de Pesos Abiertos del Ecosistema Mistral 5

A diferencia de las versiones permisivas de Apache 2.0, las vistas previas de Mistral 5 se distribuyen bajo la Licencia de Pesos Abiertos del Ecosistema Mistral 5, una version modificada de la licencia MIT[4]. La licencia permite el uso gratuito, modificacion, ajuste fino y distribucion para la mayoria de los desarrolladores, pero requiere una licencia comercial separada de Mistral antes de cualquier uso si el licenciatario o sus afiliadas operan un negocio de Model-as-a-Service (exponiendo el modelo a traves de API o puntos finales alojados donde terceros controlan entradas, parametros o datos de entrenamiento) o generan mas de mil millones de dolares en ingresos agregados durante cualquier periodo consecutivo de 12 meses[4]. La licencia excluye de la definicion de Model-as-a-Service a los productos de usuarios finales cuyas capacidades de modelo estan incrustadas unicamente en caracteristicas especificas y permite su uso a traves de los propios servicios alojados de Mistral bajo sus terminos separados[4].

## Aspectos no confirmados y preguntas abiertas

A 18 de diciembre de 2026, Mistral AI no ha anunciado una fecha de lanzamiento de disponibilidad general para los puntos de control finales de Mistral 5 posteriores a la vista previa[1][2][3]. Las mediciones de puntos de referencia de terceros independientes en diversas configuraciones de hardware y las determinaciones legales especificas de la organizacion bajo la licencia modificada de pesos abiertos siguen sin confirmarse[4][6].

## Preguntas frecuentes

### Cual es la diferencia entre Mistral 5 Nano y Mistral 5 Flash?

Mistral 5 Nano tiene 95.2B totales y 6.7B parametros activos y cabe en una sola GPU H100 o H200, mientras que Mistral 5 Flash tiene 422.1B totales y 24.1B parametros activos dirigidos a cargas de trabajo mas pesadas de agentes y programacion en configuraciones de multiples GPU. [2][3]

### Que entradas y longitud de contexto admiten los modelos de vista previa de Mistral 5?

Tanto Mistral 5 Nano como Mistral 5 Flash aceptan entradas de texto e imagen, generan salidas de texto, admiten una ventana de contexto de 1 millon de tokens y permiten un esfuerzo de razonamiento bajo, alto o maximo por solicitud. [2][3]

### Quien colaboro con Mistral AI en el preentrenamiento de Mistral 5?

Mistral AI preentreno conjuntamente tanto Mistral 5 Nano Preview como Mistral 5 Flash Preview con NVIDIA a traves de la Coalicion Nemotron. [1][2][3]

### Puede cualquier empresa alojar por si misma Mistral 5 de forma gratuita?

La mayoria de los desarrolladores pueden usar y modificar los pesos libremente bajo la Licencia de Pesos Abiertos del Ecosistema Mistral 5, pero los proveedores de Model-as-a-Service y las organizaciones con mas de mil millones de dolares en ingresos agregados consecutivos de 12 meses deben obtener una licencia comercial separada de Mistral. [4]

## Frases citables

- Mistral AI presento la familia de vista previa Mistral 5 (NemoChonk) el 17 de diciembre de 2026 con pesos abiertos para Mistral 5 Nano y Mistral 5 Flash, preentrenados conjuntamente con NVIDIA a traves de la Coalicion Nemotron. [1][2][3]
- Mistral 5 Nano Preview tiene 95.2B totales y 6.7B parametros activos y se ejecuta en una GPU H100 o H200, mientras que Mistral 5 Flash Preview tiene 422.1B totales y 24.1B parametros activos. [2][3]
- Ambos modelos de vista previa admiten una ventana de contexto de 1M de tokens, entrada de texto e imagen con salida de texto, el tokenizador n4-v6 (~262k vocabulario) y un esfuerzo de razonamiento ajustable bajo/alto/maximo. [2][3]
- La Licencia de Pesos Abiertos del Ecosistema Mistral 5 es una licencia MIT modificada que requiere un acuerdo comercial separado para proveedores de Model-as-a-Service o licenciatarios que superen los mil millones de dolares en ingresos agregados consecutivos de 12 meses. [4]

## Cronología

- 2026-12-17: Mistral AI anuncia las vistas previas de Mistral 5 Nano y Mistral 5 Flash (NemoChonks) en su blog, Hugging Face y GitHub. [1][2][3][5][6]

## Fuentes

1. Mistral 5. Nano and Flash. Mistral AI. publicado 2026-12-17. https://mistral.ai/news/mistral-5/ (consultado 2026-12-18; tier 3: official site)
2. Tarjeta del modelo Mistral 5 Nano - NemoChonk 95B (Vista previa). Mistral AI (Hugging Face). publicado 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md (consultado 2026-12-18; tier 3: official site)
3. Tarjeta del modelo Mistral 5 Flash Preview (NemoChonk 422B). Mistral AI (Hugging Face). publicado 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/README.md (consultado 2026-12-18; tier 3: official site)
4. Mistral 5 Ecosystem Open-Weight License. Mistral AI (Hugging Face). https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md (consultado 2026-12-18; tier 3: official site)
5. Repositorio oficial Mistral5-NemoChonk-Preview. Mistral AI (GitHub). https://github.com/mistral/Mistral5-NemoChonk-Preview (consultado 2026-12-18; tier 3: official site)
6. Mistral takes aim at China's open AI dominance with two new models. TechCrunch. publicado 2026-12-17. https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ (consultado 2026-12-18; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Mistral 5." Versión a122f425, 2026-12-18. https://mimirwiki.com/es/wiki/mistral-5
---

Canonical page: [https://mimirwiki.com/es/wiki/mistral-5](https://mimirwiki.com/es/wiki/mistral-5)
