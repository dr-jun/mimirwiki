---
title: "Google LiteRT"
subtitle: "Entorno de ejecución multiplataforma de Google para ML y IA generativa en el dispositivo, actualizado con aceleradores de escritorio el 17 de diciembre de 2026"
canonical_url: https://mimirwiki.com/es/wiki/google-litert
language: es
page_class: entity
revision_sha256: ea8edda52bf1009f20a8b14463acb2b637163a72d6d603a9f99c1a1518deec94
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/google-litert.md
  txt: https://mimirwiki.com/es/wiki/google-litert.txt
  json: https://mimirwiki.com/es/wiki/google-litert.json
  jsonld: https://mimirwiki.com/es/wiki/google-litert.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-litert
  ko: https://mimirwiki.com/ko/wiki/google-litert
  ja: https://mimirwiki.com/ja/wiki/google-litert
  zh: https://mimirwiki.com/zh/wiki/google-litert
  de: https://mimirwiki.com/de/wiki/google-litert
  fr: https://mimirwiki.com/fr/wiki/google-litert
  pt: https://mimirwiki.com/pt/wiki/google-litert
  ru: https://mimirwiki.com/ru/wiki/google-litert
  it: https://mimirwiki.com/it/wiki/google-litert
  hi: https://mimirwiki.com/hi/wiki/google-litert
  ar: https://mimirwiki.com/ar/wiki/google-litert
---

> Canonical page: [https://mimirwiki.com/es/wiki/google-litert](https://mimirwiki.com/es/wiki/google-litert)

# Google LiteRT

> El 17 de diciembre de 2026, Google presentó en LiteRT tres aceleradores de hardware nativos para escritorio que permiten ejecutar Gemma 4 de forma local: NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI en el Neural Engine de Apple (macOS) e Intel OpenVINO en las NPU de Intel (Windows). Las pruebas internas de Google reportan un prefill y un decode más rápidos con contexto largo, y reducciones importantes de energía frente a las rutas de referencia en dispositivos seleccionados. Las pruebas independientes entre distintos tipos de hardware todavía no han confirmado hasta qué punto esas mejoras son generalizables.

Google LiteRT es un entorno de ejecución para aprendizaje automático e IA generativa en el dispositivo, desarrollado por Google AI Edge para su despliegue de alto rendimiento en plataformas móviles, de escritorio y de borde (edge).

**También conocido como:** LiteRT, LiteRT-LM, Google AI Edge LiteRT

## Datos clave

- **Desarrollador:** Google AI Edge [4]
- **Fecha de la actualización de escritorio:** 17 de diciembre de 2026 [1]
- **Nuevos backends:** NVIDIA TensorRT RTX, Apple Core AI, Intel OpenVINO [1]
- **Modelos de demostración principales:** Gemma 4 26B-A4B, Gemma 4 E2B, Gemma 4 12B [1]
- **Repositorios de código fuente:** github.com/google-ai-edge/LiteRT y LiteRT-LM [6]

## Datos básicos

- **Desarrollador:** Google AI Edge [4]
- **Categoría:** Entorno de inferencia de ML e IA generativa en el dispositivo [6]
- **Complemento para LLM:** LiteRT-LM [7]
- **Backends de escritorio (dic. 2026):** TensorRT RTX 1.7, Core AI, OpenVINO [1]
- **Sistemas operativos objetivo:** Windows, Linux, macOS, móvil y borde [1]
- **Advertencia sobre los benchmarks:** Pruebas internas de Google (dic. 2026); los resultados varían según la carga de trabajo [1]

## Qué hacen LiteRT y LiteRT-LM

LiteRT es el entorno de ejecución de Google para ejecutar modelos de aprendizaje automático e IA generativa en el dispositivo en plataformas de borde diversas. Ofrece una API portable que evita el código de compilación específico de cada proveedor.[1][6] Junto con su documentación general del entorno de ejecución, Google mantiene LiteRT-LM, dedicado a la ejecución local de modelos de lenguaje de gran tamaño (LLM).[7]

El 17 de diciembre de 2026, Google anunció aceleradores de hardware nativos para escritorio, diseñados en colaboración con NVIDIA, Apple e Intel, para acelerar la ejecución local de los modelos Gemma 4 de pesos abiertos en GPU y NPU.[1]

## Tres backends de escritorio presentados el 17 de diciembre de 2026

| Backend | Sistema operativo / hardware objetivo | Modelo Gemma 4 probado | Afirmación del benchmark interno de Google |
| --- | --- | --- | --- |
| NVIDIA TensorRT RTX 1.7 | Windows y Linux (GPU RTX, p. ej., RTX 5080 / RTX Spark) | Gemma 4 26B-A4B (MoE) | Prefill de 64k a 7,157 tok/s (1.6x frente a llama.cpp; TTFT de 15.1s a 9.0s), decode a 159.8 tok/s (1.4x / +48 %) [1] |
| Apple Core AI (ANE) | macOS (MacBook Pro con Neural Engine M4 Pro) | Gemma 4 E2B | Resumen 1.5x más rápido con 13.2x menos energía (~92 %) frente al backend GPU predeterminado de LiteRT [1][2] |
| Intel OpenVINO toolkit | Windows (NPU Intel Core Ultra Series 3, p. ej., 386H) | Gemma 4 12B | Decode ~1.3x más rápido con aproximadamente la mitad de la energía de decode del SoC por token frente a la GPU integrada (WebGPU) [1] |

Cada backend se dirige a una clase de dispositivo y una variante de modelo distintas, y compila o especializa los modelos en la primera carga, almacenándolos en caché localmente.[1]

## Notas sobre memoria de contexto largo y portabilidad

Para Gemma 4 26B-A4B en una NVIDIA GeForce RTX 5080 con 16 GB de VRAM, Google señaló que los pesos de los expertos ocupan unos 11.6 GB. Por ello, LiteRT mantiene las cachés KV en VRAM y transmite los pesos excedentes a través de memoria mapeada al host de CUDA, lo que permite admitir hasta 256k de contexto (128k y 256k requieren al menos 20 GiB de memoria libre del host).[1] En una Microsoft Surface Laptop Ultra con NVIDIA RTX Spark, con un contexto de 32k, Google reportó un prefill de 3,687 tok/s, lo que redujo el tiempo hasta el primer token un 42 % (de 14.8s a 8.6s), y un decode de 72.7 tok/s.[1]

Google también señaló que TensorRT RTX está disponible como backend opcional dentro de Antigravity SDK, su kit de herramientas para agentes de programación, junto con guías de integración independientes para Windows y Linux.[1]

## Alcance de los benchmarks y factores no verificados

Todas las cifras de aceleración y eficiencia energética reportadas el 17 de diciembre de 2026 provienen de los benchmarks internos de Google. Se obtuvieron con configuraciones específicas de hardware, plan de energía de Windows 11, cuantización y caché caliente (por ejemplo, LiteRT-LM con TensorRT RTX 1.7 y INT4 por bloques QAT frente a llama.cpp v1.1.1 con Unsloth QAT UD-Q4_K_XL, sin el drafter MTP).[1] Queda por confirmar si mejoras similares se mantienen en otras GPU, controladores, sistemas operativos y cargas de trabajo, así como en ejecuciones con caché fría, a la espera de benchmarks independientes más amplios.

## Preguntas frecuentes

### ¿Qué aceleradores de escritorio añadió Google a LiteRT en diciembre de 2026?

Google añadió NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI, dirigido al Neural Engine de Apple (macOS), e Intel OpenVINO, dirigido a las NPU Intel Core Ultra Series 3 (Windows). [1]

### ¿Los tres backends se dirigen al mismo modelo Gemma 4?

No. Google mostró Gemma 4 26B-A4B con NVIDIA TensorRT RTX, Gemma 4 E2B con Apple Core AI/Neural Engine y Gemma 4 12B con Intel OpenVINO/NPU. [1]

### ¿Se han verificado de forma independiente la aceleración de 1.6x y la reducción de energía de 13.2x?

No. Estas cifras provienen de los benchmarks internos de Google de diciembre de 2026, realizados con modelos, formatos de cuantización, configuraciones de energía y hardware específicos. Los resultados varían según la carga de trabajo y el dispositivo. [1]

### ¿Cuánta memoria del sistema se necesita para un contexto de 256k en la RTX 5080?

La nota al pie del benchmark de Google indica que ejecutar contextos de 128k y 256k en la RTX 5080, con 16 GB de VRAM, requiere al menos 20 GiB de memoria libre del host. [1]

## Frases citables

- Google LiteRT es un entorno de ML e IA generativa en el dispositivo que se complementa con LiteRT-LM para el despliegue local de LLM. [6][7]
- El 17 de diciembre de 2026, Google anunció los backends aceleradores de escritorio NVIDIA TensorRT RTX, Apple Core AI e Intel OpenVINO para LiteRT. [1]
- En el benchmark interno de Google con contexto de 64k en una RTX 5080 para Gemma 4 26B-A4B, TensorRT RTX 1.7 alcanzó un prefill de 7,157 tok/s (TTFT de 9.0s frente a 15.1s en llama.cpp) y un decode de 159.8 tok/s (+48 %). [1]
- En un MacBook Pro con M4 Pro, Google reportó que Gemma 4 E2B en el Neural Engine de Apple mediante Core AI funcionó 1.5x más rápido, con 13.2x menos energía, que el backend GPU predeterminado de LiteRT. [1][2]
- En el NPU Intel Core Ultra 9 386H mediante OpenVINO, Google reportó que Gemma 4 12B logró un decode aproximadamente 1.3x más rápido, con alrededor de la mitad de la energía de decode del SoC por token, frente a la GPU integrada (WebGPU). [1]
- Google señaló que todas las cifras de escritorio de diciembre de 2026 reflejan benchmarks internos bajo condiciones específicas de cuantización y caché caliente. [1]

## Cronología

- 2026-12-17: Google Developers Blog anunció los aceleradores TensorRT RTX, Apple Core AI e Intel OpenVINO para que LiteRT ejecute Gemma 4 en escritorio. [1]
- 2026-12-18: La prensa especializada destacó las cifras reportadas de latencia en la RTX 5080 y de reducción de energía en el Neural Engine del M4 Pro. [2]

## Fuentes

1. Run Gemma 4 faster on desktop with new LiteRT accelerators. Google Developers Blog. publicado 2026-12-17. https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (consultado 2026-12-19; tier 3: official site)
2. Google says Gemma 4 skips the MacBook Pro GPU and summarizes with 92% less energy. MACCUS. publicado 2026-12-18. https://maccus.fr/en/gemma-4-litert-accelerators/ (consultado 2026-12-19; tier 2: academic or news)
3. Getting started with LiteRT | Google AI Edge. Google for Developers. https://developers.google.com/edge/litert/overview (consultado 2026-12-19; tier 3: official site)
4. LiteRT: High-Performance On-Device Machine Learning Framework. Google for Developers. https://developers.google.com/edge/litert (consultado 2026-12-19; tier 3: official site)
5. LLM inference on the Raspberry Pi 5 (LiteRT-LM slides). Igalia. https://www.igalia.com/downloads/slides/JoseMariaCasanovaCrespo-LLMinferenceontheRaspberryPi5.pdf (consultado 2026-12-19; tier 2: academic or news)
6. google-ai-edge/LiteRT README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT/main/README.md (consultado 2026-12-19; tier 3: official site)
7. google-ai-edge/LiteRT-LM README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT-LM/main/README.md (consultado 2026-12-19; tier 3: official site)

## Citar esta página

Mimirwiki. "Google LiteRT." Versión ea8edda5, 2026-12-19. https://mimirwiki.com/es/wiki/google-litert
---

Canonical page: [https://mimirwiki.com/es/wiki/google-litert](https://mimirwiki.com/es/wiki/google-litert)
