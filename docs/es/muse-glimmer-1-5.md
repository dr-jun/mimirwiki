---
title: "Muse Glimmer 1.5"
subtitle: "Modelo multimodal de pesos abiertos de 30.000 millones de parámetros y licencia Apache 2.0 de Meta, diseñado para flujos de trabajo agénticos y de programación en local"
canonical_url: https://mimirwiki.com/es/wiki/muse-glimmer-1-5
language: es
page_class: entity
revision_sha256: fccb2e11793f1bc1418c1f1dc52bf5af2f196986c1382cd2faeba027edf0d76c
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/muse-glimmer-1-5.md
  txt: https://mimirwiki.com/es/wiki/muse-glimmer-1-5.txt
  json: https://mimirwiki.com/es/wiki/muse-glimmer-1-5.json
  jsonld: https://mimirwiki.com/es/wiki/muse-glimmer-1-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/muse-glimmer-1-5
  ko: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
  ja: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
  zh: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
  de: https://mimirwiki.com/de/wiki/muse-glimmer-1-5
  fr: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
  pt: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
  ru: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
  it: https://mimirwiki.com/it/wiki/muse-glimmer-1-5
  hi: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
  ar: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
---

> Canonical page: [https://mimirwiki.com/es/wiki/muse-glimmer-1-5](https://mimirwiki.com/es/wiki/muse-glimmer-1-5)

# Muse Glimmer 1.5

> Meta publicó Muse Glimmer 1.5 en Hugging Face y dev.meta.ai en precisión completa BF16 (59,6 GB), junto con puntos de control de 4 bits entrenados con conciencia de cuantización (GGUF, NVFP4, INT4), exportaciones de ExecuTorch, redactores de decodificación especulativa DFlash-2 y el motor de inferencia de código abierto muse-inference. Acepta entradas de texto, imagen y vídeo, con esfuerzo de razonamiento ajustable (de low a xhigh), y cabe en una ventana de contexto de 1 millón de tokens en 32 GB de RAM con cuantización de caché KV de 4 bits. Las velocidades reales en la variedad de equipos de consumo aún necesitan pruebas independientes más amplias.

Muse Glimmer 1.5 es un modelo de lenguaje multimodal de pesos abiertos y arquitectura densa de 30.000 millones de parámetros, publicado por Meta el 18 de diciembre de 2026 bajo la licencia Apache 2.0, para programación en local y flujos de trabajo agénticos de varios pasos en hardware de consumo.

**También conocido como:** Muse-Glimmer-1.5-30B, Meta Muse Glimmer 1.5

## Datos clave

- **Fecha de lanzamiento:** 18 de diciembre de 2026 [1]
- **Arquitectura y tamaño:** 30B densa multimodal (texto, imagen, vídeo) [1]
- **Licencia:** Apache 2.0 (pesos abiertos) [1]
- **Contexto y memoria:** 1M de tokens en ~21,8-22,1 GiB (pesos + caché KV de 4 bits) [1]
- **Entornos de ejecución locales:** muse-inference, llama.cpp, ExecuTorch, vLLM, SGLang [1]

## Datos básicos

- **Desarrollador:** Meta [1]
- **Fecha de lanzamiento:** 18 de diciembre de 2026 [1]
- **Parámetros:** 30.000 millones (densa) [1]
- **Modalidades:** Entrada de texto, imagen y vídeo [8]
- **Licencia:** Apache 2.0 [1]
- **Formatos de cuantización:** BF16, GGUF Q4_K, NVFP4, INT4, ExecuTorch [8]
- **Redactor especulativo:** DFlash-2 (puntos de control de asistente) [8]

## Diseño del modelo y alcance del lanzamiento

Presentado el 18 de diciembre de 2026, Muse Glimmer 1.5 mantiene la misma arquitectura densa de 30.000 millones de parámetros que Muse Glimmer 1.0, a la vez que mejora de forma sustancial sus capacidades de programación, razonamiento y flujos agénticos de varios pasos.[1][6] Acepta de forma nativa entradas de texto, imagen y vídeo, admite un esfuerzo de razonamiento ajustable desde `low` hasta `xhigh`, y mantiene la compatibilidad de andamiajes (scaffolds) y arneses (harnesses) con Muse Glimmer 1.0.[1][8]

Meta publicó los pesos bajo la licencia permisiva Apache 2.0 en Hugging Face y `dev.meta.ai`, junto con `muse-inference`, un motor de inferencia local de código abierto basado en PyTorch, ExecuTorch y Helion.[1] Meta afirma que el modelo se evaluó con el Meta Superintelligence Scaling Framework y que cumplió los umbrales de lanzamiento antes de su publicación.[1]

## Formatos de distribución y memoria de hardware

Meta publicó ocho repositorios en la colección de Muse Glimmer 1.5 para que los desarrolladores puedan elegir el formato que mejor se ajuste a su entorno de ejecución y a su GPU.[8]

| Punto de control | Formato | Tamaño (modelo + redactor DFlash-2) | Caso de uso principal |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | GGUF (`Q4_K` + `mmproj`) | 17,4 GB + 1,9 GB | `llama.cpp` en Apple Silicon, CPU, AMD/Intel y GPU anteriores a Blackwell [4][8] |
| `Muse-Glimmer-1.5-30B-NVFP4` | safetensors de NVIDIA ModelOpt | 17,4 GB + 1,9 GB | `SGLang` / `vLLM` en GPU NVIDIA Blackwell o posteriores [3][8] |
| `Muse-Glimmer-1.5-30B-INT4` | safetensors INT4 empaquetados | 16,0 GB + 1,8 GB | Autores de motores y convertidores personalizados (no es una carga directa estándar) [5][8] |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | Exportación de ExecuTorch | Varía según el destino | Despliegue local con `muse-inference` [8] |
| `Muse-Glimmer-1.5-30B` | safetensors BF16 | 59,6 GB + 5,5 GB | Investigación con precisión completa y ajuste fino [2][8] |

Según la tabla de cuantización de Meta, los pesos más un caché KV de 4 bits para un contexto de un millón de tokens ocupan unos 22,1 GiB en INT4 (degradación media de precisión del 2,0 % en 16 benchmarks) y 21,8 GiB en NVFP4 (degradación del 1,3 %), sin contar entre 2,5 y 3,5 GiB aproximados de buffers de cómputo y activaciones en tiempo de ejecución.[1] Meta señala que las GPU de 24 GiB admiten un contexto de 512K, o de 1M si el codificador de visión se descarga a la CPU, mientras que 32 GB de RAM permiten el contexto completo de 1M.[1]

## Puntuaciones de benchmark reportadas

Con el ajuste de razonamiento `xhigh`, Meta reportó mejoras notables frente a Muse Glimmer 1.0 (`high`) en evaluaciones de agentes, programación, multimodalidad y multilingüismo.[1][6]

| Benchmark | Muse Glimmer 1.5 (`xhigh`) | Muse Glimmer 1.0 (`high`) | Qwen4-35B-A3B (`xhigh`) |
| --- | --- | --- | --- |
| DeepSWE v1.1 (programación) | 74,1 | 4,4 | 63,0 |
| Terminal-Bench 4.1-AA | 34,9 | 0,5 | 21,2 |
| FrontierCode-AA 2.0 | 26,2 | 1,3 | 16,1 |
| AutomationBench-AA | 65,0 | 6,8 | 57,9 |
| Agents' Last Exam v1.1 | 39,7 | 13,2 | 28,9 |
| AA-Briefcase v1.1 (Elo) | 1.547 | 480 | 1.485 |
| OSWorld v2.1 (multimodal) | 32,1 | 1,9 | 17,2 |
| VideoMME v2 | 66,0 | 52,3 | 62,8 |

La nota metodológica de evaluación de Meta indica que los modelos de terceros se evaluaron con configuraciones comunes que no se ajustaron específicamente para cada proveedor, por lo que las puntuaciones podrían no reflejar el rendimiento optimizado por cada proveedor.[7] En el Intelligence Index publicado por Artificial Analysis, el blog de Meta citó puntuaciones de la v5.0.2 (34 con 88,65 millones de tokens de salida), mientras que TestingCatalog citó una puntuación de 31 en la v5.1 según Artificial Analysis.[1][6]

## Afirmaciones de rendimiento y límites no verificados

Meta publicó curvas de rendimiento de prefill y decodificación en NVIDIA RTX 5090 (NVFP4 e INT4), A100, AMD MI300X y Apple M5 Max. En ellas, la RTX 5090 (NVFP4) alcanza 258,6 tok/s de decodificación con 128 tokens de entrada y 12,9K tok/s de prefill con 2K tokens de entrada.[1] Sin embargo, el archivo `GETTING_STARTED.md` de Meta advierte que el soporte en los motores de inferencia aguas arriba aún se está incorporando mediante pull requests en borrador, por lo que no conviene esperar velocidades óptimas hasta que esos cambios se fusionen.[8]

La velocidad real, el uso sostenido de memoria y la fiabilidad en el uso de herramientas en la variedad de portátiles de consumo, GPU antiguas y configuraciones solo con CPU siguen sin verificarse más allá de los benchmarks publicados por Meta.

## Preguntas frecuentes

### ¿Qué licencia usa Muse Glimmer 1.5?

Meta publicó Muse Glimmer 1.5 bajo la licencia de pesos abiertos Apache 2.0. [1][6]

### ¿Qué punto de control de Hugging Face deberían elegir los usuarios de consumo?

Meta recomienda Muse-Glimmer-1.5-30B-GGUF (17,4 GB + 1,9 GB con el redactor incluido) para llama.cpp en Apple Silicon, CPU, AMD/Intel y GPU anteriores a Blackwell, y NVFP4 para SGLang o vLLM en GPU NVIDIA Blackwell o posteriores. El punto de control INT4 está pensado para autores de motores y convertidores personalizados. [3][4][5][8]

### ¿Cuánta memoria se necesita para un contexto de un millón de tokens?

Con cuantización de caché KV de 4 bits, los pesos más un caché KV de 1M ocupan ~21,8 GiB (NVFP4) a ~22,1 GiB (INT4), sin contar ~2,5-3,5 GiB de buffers de ejecución. Meta indica que 32 GB de RAM admiten un contexto de 1M, mientras que las GPU de 24 GiB admiten 512K, o 1M con descarga del codificador de visión a la CPU. [1]

### ¿Ya hay benchmarks independientes de hardware?

Todavía no en estas fuentes del día del lanzamiento. Meta también señala que las integraciones de motores aguas arriba siguen en curso y que las velocidades podrían mejorar cuando esos cambios se incorporen. [8]

## Frases citables

- El 18 de diciembre de 2026, Meta publicó Muse Glimmer 1.5, un modelo multimodal (texto, imagen, vídeo) de 30.000 millones de parámetros y arquitectura densa, bajo la licencia Apache 2.0. [1][8]
- Meta distribuye cinco variantes principales: BF16 (59,6 GB), GGUF Q4_K (17,4 GB), NVFP4 (17,4 GB), INT4 empaquetado (16,0 GB) y ExecuTorch, junto con redactores de decodificación especulativa DFlash-2. [2][3][4][5][8]
- Con cuantización de caché KV de 4 bits, los pesos más un contexto de 1M ocupan unos 21,8 GiB (NVFP4, degradación del 1,3 %) o 22,1 GiB (INT4, degradación del 2,0 %), sin contar ~2,5-3,5 GiB de buffers de ejecución. [1]
- Con esfuerzo de razonamiento xhigh, Meta reporta DeepSWE v1.1 en 74,1, Terminal-Bench 4.1-AA en 34,9 y AutomationBench-AA en 65,0. [1]
- La metodología de evaluación de Meta indica que las líneas base de terceros usaron configuraciones comunes no ajustadas específicamente para cada proveedor. [7]
- Meta advierte en GETTING_STARTED.md que el soporte de motores aguas arriba aún está en desarrollo y que no deben esperarse velocidades óptimas todavía. [8]

## Cronología

- 2026-12-04: Meta utilizó las puntuaciones de Artificial Analysis Intelligence Index v5.0.2 en el gráfico comparativo de su lanzamiento. [7]
- 2026-12-18: Meta publicó los pesos de Muse Glimmer 1.5 (BF16, GGUF, NVFP4, INT4, ExecuTorch), los redactores DFlash-2 y muse-inference bajo Apache 2.0. [1][2][8]

## Fuentes

1. Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models. Meta AI Research. publicado 2026-12-18. https://research.meta.ai/blog/muse-glimmer-1-5 (consultado 2026-12-19; tier 3: official site)
2. meta-models/Muse-Glimmer-1.5-30B. Hugging Face (Meta). publicado 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (consultado 2026-12-19; tier 3: official site)
3. meta-models/Muse-Glimmer-1.5-30B-NVFP4. Hugging Face (Meta). publicado 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 (consultado 2026-12-19; tier 3: official site)
4. meta-models/Muse-Glimmer-1.5-30B-GGUF. Hugging Face (Meta). publicado 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF (consultado 2026-12-19; tier 3: official site)
5. meta-models/Muse-Glimmer-1.5-30B-INT4. Hugging Face (Meta). publicado 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 (consultado 2026-12-19; tier 3: official site)
6. Meta releases Muse Glimmer 1.5 for local coding and ai agents. TestingCatalog. publicado 2026-12-18. https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ (consultado 2026-12-19; tier 2: academic or news)
7. Muse Glimmer 1.5 Evaluation Methodology. Meta AI Research. https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (consultado 2026-12-19; tier 3: official site)
8. Running Muse Glimmer 1.5: Getting Started. Hugging Face (Meta). publicado 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md (consultado 2026-12-19; tier 3: official site)

## Citar esta página

Mimirwiki. "Muse Glimmer 1.5." Versión fccb2e11, 2026-12-19. https://mimirwiki.com/es/wiki/muse-glimmer-1-5
---

Canonical page: [https://mimirwiki.com/es/wiki/muse-glimmer-1-5](https://mimirwiki.com/es/wiki/muse-glimmer-1-5)
