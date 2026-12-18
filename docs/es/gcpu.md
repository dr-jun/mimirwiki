---
title: "GCPU"
subtitle: "Runtime de código abierto que ejecuta la planificación de agentes de IA, sistemas de archivos virtuales y herramientas dentro de la VRAM de GPU NVIDIA"
canonical_url: https://mimirwiki.com/es/wiki/gcpu
language: es
page_class: entity
revision_sha256: 6754cfc2414861aebc7eac1aa2b5d6d6076b9401eb74398c4c9f2a89923ad5f7
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/gcpu.md
  txt: https://mimirwiki.com/es/wiki/gcpu.txt
  json: https://mimirwiki.com/es/wiki/gcpu.json
  jsonld: https://mimirwiki.com/es/wiki/gcpu.jsonld
translations:
  en: https://mimirwiki.com/wiki/gcpu
  ko: https://mimirwiki.com/ko/wiki/gcpu
  ja: https://mimirwiki.com/ja/wiki/gcpu
  zh: https://mimirwiki.com/zh/wiki/gcpu
  de: https://mimirwiki.com/de/wiki/gcpu
  fr: https://mimirwiki.com/fr/wiki/gcpu
  pt: https://mimirwiki.com/pt/wiki/gcpu
  ru: https://mimirwiki.com/ru/wiki/gcpu
  it: https://mimirwiki.com/it/wiki/gcpu
  hi: https://mimirwiki.com/hi/wiki/gcpu
  ar: https://mimirwiki.com/ar/wiki/gcpu
---

> Canonical page: [https://mimirwiki.com/es/wiki/gcpu](https://mimirwiki.com/es/wiki/gcpu)

# GCPU

> Ampliamente cubierto por los medios tecnológicos a mediados de diciembre de 2026, GCPU mantiene los espacios de trabajo de los agentes y sus herramientas en la VRAM para evitar los viajes de ida y vuelta a la CPU del host. Sus benchmarks en A100 reportan 80 ms de TTFT con 16 usuarios (frente a 193 ms de vLLM) y 0,72 s frente a 94,0 s para 1.000 turnos secuenciales de herramientas. Análisis independientes señalan que la afirmación de « 130 veces más rápido » compara un sandbox persistente en VRAM con el lanzamiento de un sandbox bwrap de Linux nuevo en cada turno, que se reduce a unas 3,5 veces en tareas de Python, y que las GPU A100 carecen de cifrado de memoria por hardware. La ubicación de la empresa desarrolladora y las mejoras de velocidad generales siguen sin confirmarse.

GCPU es un runtime experimental de código abierto bajo licencia Apache 2.0, desarrollado por Generated Computers, diseñado para ejecutar un modelo de IA, un planificador de agentes, un sistema de archivos virtual y herramientas de desarrollo (bash, git, python3, sqlite3) dentro de un único grafo CUDA persistente en una GPU NVIDIA, congelando el proceso de arranque de la CPU tras la inicialización.

**También conocido como:** Generated Computers GCPU, GCPU, sistema operativo de agentes para GPU

## Datos clave

- **Proyecto / Licencia:** Generated Computers / Apache 2.0 (Python, CUDA, C++) [1]
- **Mecanismo central:** Grafo CUDA persistente que aloja el modelo, el planificador, el sistema de archivos virtual en VRAM y las herramientas (bash/git/python3/sqlite3) [1]
- **Hardware probado:** NVIDIA A100-SXM4-80GB (CUDA 12.8; proceso de arranque de la CPU pausado mediante SIGSTOP) [2]
- **Benchmarks reportados en A100:** 80 ms frente a 193 ms de TTFT (16 usuarios); 0,72 s frente a 94,0 s (1.000 turnos de herramientas) [1]
- **Advertencia de seguridad:** El root del host puede leer los espacios de trabajo en A100; los modos de hardware MIG y CC no se han probado [3]

## Datos básicos

- **Nombre:** GCPU [1]
- **Desarrollador:** Generated Computers [1]
- **Licencia:** Apache 2.0 [1]
- **Lenguajes principales:** Python, CUDA, C++ [6]
- **Plataforma objetivo:** GPU NVIDIA (probado principalmente en A100-SXM4-80GB) [1]
- **Sobrecarga de memoria:** ~160 MiB por agente (más los pesos del modelo) [2]

## Arquitectura residente en GPU y bucle de ejecución

Las pilas convencionales de agentes de IA invocan el modelo en la GPU y luego devuelven los resultados a la CPU a través de la memoria del host para ejecutar comandos de shell, inspeccionar archivos o correr pruebas, antes de transferir las salidas de nuevo a la GPU.[1][4] GCPU traslada el planificador, la memoria por agente, un sistema de archivos virtual en VRAM (sbx_vfs.h) y versiones residentes en GPU de bash, git, python3 y sqlite3 dentro de un único grafo CUDA persistente en una GPU NVIDIA.[1][2][6] Tras arrancar el sistema y cargar los pesos del modelo (basado en un flujo de trabajo de vLLM 0.32, que requiere unos 160 MiB por agente por defecto), el proceso de arranque del host se pausa mediante SIGSTOP mientras la GPU ejecuta internamente la planificación de agentes, la decodificación y los turnos de herramientas.[1][2]

## Benchmarks reportados frente a contexto independiente

En una NVIDIA A100-SXM4-80GB, el README de GCPU reporta 80 ms de tiempo hasta el primer token (TTFT) con 16 usuarios concurrentes frente a 193 ms de vLLM, reanudación multiturno de 37,5 ms frente a 58,0 ms, 0,00 núcleos de CPU usados a 2.471 tokens/s durante el servicio, y 0,72 segundos frente a 94,0 segundos para 1.000 turnos secuenciales de herramientas (unas 130 veces más rápido).[1] Análisis independientes publicados por Tokenstrom y TechMeasured entre el 16 y el 17 de diciembre de 2026 aclararon que el titular de « 130 veces más rápido » mide la sobrecarga de arranque del sandbox: GCPU reutiliza un sandbox de VRAM ya abierto, mientras que la referencia lanza un sandbox bwrap de Linux nuevo por cada comando.[5][6] Tokenstrom señaló que, en cargas de trabajo de Python más pesadas, la ventaja se redujo a 3,5 veces sobre 8 núcleos de CPU, que la decodificación pura se mantuvo a menos de aproximadamente un 1 % de vLLM, y que una prueba en H100 con Qwen4-35B-A3B mostró a GCPU un 14,9 % más lento que vLLM con lote 1 y un 27,1 % más rápido con lote 64.[5]

## Límites de aislamiento y de hardware

La propia documentación de seguridad de GCPU indica que, si bien las comprobaciones de software aíslan léxicamente los espacios de trabajo de los agentes dentro del sistema de archivos en VRAM y utilizan una jaula bwrap/seccomp en el host cuando la ejecución externa está habilitada, las GPU A100 de NVIDIA carecen del modo de Computación Confidencial (CC) por hardware y se probaron con MIG desactivado.[3] En consecuencia, el root de la máquina host puede seguir leyendo el espacio de trabajo de cada agente incluso en el modo de cifrado por software.[3][5][6] Ejecutar GPU que no sean A100 requiere sobrescribir la configuración de ARCH, las GPU de consumo no están oficialmente probadas, y la llamada a herramientas basada en token-id de GCPU está acoplada a los formatos de tokenizador de Qwen3.5 y Qwen4 para el modo completo de agente dentro de la GPU.[2][5]

## Detalles no confirmados de la organización y generalización

A fecha del 18 de diciembre de 2026, la ubicación geográfica y la estructura corporativa de Generated Computers, el rendimiento a escala de producción en programación general y en cargas de trabajo empresariales fuera de scripts controlados, y el aislamiento garantizado por hardware mediante MIG de NVIDIA o Computación Confidencial, siguen sin confirmarse.[3][5][6]

## Preguntas frecuentes

### ¿En qué se diferencia GCPU de las configuraciones estándar de agentes de IA?

GCPU coloca el modelo, el planificador, el sistema de archivos virtual y las versiones de bash, git, python3 y sqlite3 dentro de un grafo CUDA persistente en la VRAM de una GPU NVIDIA, y congela el proceso de arranque de la CPU tras la inicialización para evitar viajes de ida y vuelta al host durante los turnos de herramientas. [1][2]

### ¿Qué mide realmente el benchmark de « 130 veces más rápido » de GCPU?

Las verificaciones independientes explican que compara 1.000 turnos secuenciales de herramientas reutilizando un sandbox de VRAM abierto (0,72 s) frente a lanzar un sandbox bwrap de Linux nuevo en cada turno (94,0 s). En tareas reales de Python, la aceleración baja a unas 3,5 veces sobre 8 núcleos de CPU. [1][5][6]

### ¿Qué GPU y modelos están oficialmente probados con GCPU?

La NVIDIA A100-SXM4-80GB es la tarjeta principal con pruebas completas (las GPU de consumo no están oficialmente probadas). El modo completo de herramientas residente en GPU depende de los formatos de tokenizador y de llamada a herramientas de Qwen3.5 y Qwen4, mientras que otros modelos se ejecutan solo en modo de API de chat. [1][2][5]

### ¿Está GCPU aislado por hardware frente a una máquina host comprometida?

No. La documentación de seguridad de GCPU indica que el root del host puede leer el espacio de trabajo de cada agente en las A100 probadas, porque carecen de Computación Confidencial por hardware, y los modos de hardware MIG y CC siguen sin probarse. [3][5][6]

## Frases citables

- GCPU es un proyecto de código abierto bajo licencia Apache 2.0, de Generated Computers, que ejecuta la decodificación del modelo, la planificación, un sistema de archivos virtual en VRAM y las herramientas bash/git/python3/sqlite3 dentro de un grafo CUDA persistente en una GPU NVIDIA. [1][2][6]
- En una A100-SXM4-80GB, GCPU reporta 80 ms frente a 193 ms de TTFT con 16 usuarios, y 0,72 s frente a 94,0 s para 1.000 turnos secuenciales de herramientas. [1][4]
- Análisis independientes aclararon que la cifra de 130 veces refleja la reutilización de sandbox persistente frente al arranque de bwrap nuevo, que se reduce a unas 3,5 veces en tareas de Python, y que los resultados de Qwen4-35B-A3B en H100 quedan un 14,9 % por detrás de vLLM con lote 1 y un 27,1 % por delante con lote 64. [5][6]
- La documentación de seguridad de GCPU indica que los modos MIG y Computación Confidencial de hardware siguen sin probarse y que el root del host puede leer los espacios de trabajo de los agentes en las GPU A100. [3][5][6]

## Cronología

- 2026-12-14: Un artículo técnico destaca la arquitectura de turnos de herramientas residente en GPU de GCPU para agentes de programación. [7]
- 2026-12-16: Tom's Hardware y Tokenstrom publican cobertura y verificaciones de benchmarks que examinan la afirmación de sandbox de 130 veces de GCPU. [4][5]
- 2026-12-18: TechMeasured revisa la metodología de benchmarks en A100 de GCPU y los límites de seguridad frente al root del host. [6]

## Fuentes

1. Generated-Computers/GCPU README. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/README.md (consultado 2026-12-18; tier 3: official site)
2. GCPU Documentation - RUNNING.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/RUNNING.md (consultado 2026-12-18; tier 3: official site)
3. GCPU Documentation - SECURITY_DEPLOYMENT.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/SECURITY_DEPLOYMENT.md (consultado 2026-12-18; tier 3: official site)
4. Developers build an open-source OS that runs AI agents inside an Nvidia GPU. Tom's Hardware. publicado 2026-12-16. https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu (consultado 2026-12-18; tier 2: academic or news)
5. GCPU fact-check: what's really behind '130x faster' for an agent OS on the GPU. Tokenstrom. publicado 2026-12-16. https://tokenstrom.com/posts/gcpu-fact-check-what-s-really-behind-130x-faster-for-an-agent-os-on-th/ (consultado 2026-12-18; tier 2: academic or news)
6. GCPU runs AI agents, Bash, Git and Python inside an Nvidia GPU. What the 130x claim measures, and the limits. TechMeasured. publicado 2026-12-18. https://techmeasured.com/repos/gcpu-open-source-agent-os-inside-nvidia-gpu-130x-sandbox-claim-what-it-measures-limits (consultado 2026-12-18; tier 2: academic or news)
7. GCPU keeps a coding agent's tool turns on the GPU. Guangba Yu. publicado 2026-12-14. https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/ (consultado 2026-12-18; tier 2: academic or news)

## Citar esta página

Mimirwiki. "GCPU." Versión 6754cfc2, 2026-12-18. https://mimirwiki.com/es/wiki/gcpu
---

Canonical page: [https://mimirwiki.com/es/wiki/gcpu](https://mimirwiki.com/es/wiki/gcpu)
