---
title: "Modelos de redes eléctricas CANOS (CANOS power grid models)"
subtitle: "Familia de redes neuronales de grafos de Google DeepMind para el flujo de potencia en corriente alterna rápido y la optimización de la congestión de la red"
canonical_url: https://mimirwiki.com/es/wiki/canos-power-grid
language: es
page_class: concept
revision_sha256: d407de5e6a8f5e3c2cf70f8e6877a197d9a7f22ff9a528a0643d41201f760399
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/canos-power-grid.md
  txt: https://mimirwiki.com/es/wiki/canos-power-grid.txt
  json: https://mimirwiki.com/es/wiki/canos-power-grid.json
  jsonld: https://mimirwiki.com/es/wiki/canos-power-grid.jsonld
translations:
  en: https://mimirwiki.com/wiki/canos-power-grid
  ko: https://mimirwiki.com/ko/wiki/canos-power-grid
  ja: https://mimirwiki.com/ja/wiki/canos-power-grid
  zh: https://mimirwiki.com/zh/wiki/canos-power-grid
  de: https://mimirwiki.com/de/wiki/canos-power-grid
  fr: https://mimirwiki.com/fr/wiki/canos-power-grid
  pt: https://mimirwiki.com/pt/wiki/canos-power-grid
  ru: https://mimirwiki.com/ru/wiki/canos-power-grid
  it: https://mimirwiki.com/it/wiki/canos-power-grid
  hi: https://mimirwiki.com/hi/wiki/canos-power-grid
  ar: https://mimirwiki.com/ar/wiki/canos-power-grid
---

> Canonical page: [https://mimirwiki.com/es/wiki/canos-power-grid](https://mimirwiki.com/es/wiki/canos-power-grid)

# Modelos de redes eléctricas CANOS (CANOS power grid models)

> CANOS es la familia de redes neuronales de grafos con restricciones físicas de Google DeepMind para la optimización de redes eléctricas. Publicada originalmente en marzo de 2024 para el flujo de potencia óptimo en corriente alterna (AC-OPF), se amplió en diciembre de 2026 con CANOS-PST (control de transformadores desfasadores, con una reducción de sobrecargas del 31% en pruebas sintéticas) y CANOS-Switch (reconfiguración de interruptores de subestación, con una reducción de sobrecargas del 21% en pruebas sintéticas), con aceleraciones a escala de milisegundos.

CANOS es una familia de modelos de investigación basados en redes neuronales de grafos de Google DeepMind que resuelve la optimización de redes eléctricas de corriente alterna respetando la física de la red. Ampliando el solucionador AC-OPF de 2024, DeepMind presentó CANOS-PST y CANOS-Switch el 11 de diciembre de 2026 para reducir la congestión de líneas mediante transformadores desfasadores e interruptores de subestación.

**También conocido como:** CANOS, CANOS-PST, CANOS-Switch

## Datos clave

- **Artículo original de CANOS:** 26 de marzo de 2024 (arXiv:2403.17660) [4]
- **Publicación del blog de CANOS-PST / Switch:** 11 de diciembre de 2026 (Google DeepMind) [1]
- **Dispositivo de control de CANOS-PST:** Transformadores desfasadores (PST) [1]
- **Dispositivo de control de CANOS-Switch:** Interruptores de subestación (topología) [1]
- **Reducción de sobrecargas en pruebas sintéticas:** 31% (PST) / 21% (Switch) (al 2026-12-11) [1]

## Datos básicos

- **Desarrollador:** Google DeepMind [1]
- **Tipo de modelo:** Red neuronal de grafos + flujo de potencia diferenciable [1]
- **Modelo base (2024):** CANOS (AC-OPF, hasta 10.000 barras) [4]
- **Artículo de CANOS-PST:** arXiv:2612.08029 (enviado el 15 de octubre de 2026) [2]
- **Artículo de CANOS-Switch:** arXiv:2612.11860 (enviado el 7 de diciembre de 2026) [3]
- **Anuncio de DeepMind:** 11 de diciembre de 2026 [1]
- **Costo de congestión en EE. UU. citado:** Más de 17.000 millones de dólares en 2025 (artículo de Switch) [3]
- **Conjuntos de datos de evaluación:** Redes sintéticas modeladas a partir de EE. UU. y datos de ARPA-E GO [1]

## Antecedentes de los modelos CANOS y base AC-OPF de 2024

La congestión en la red de transmisión se produce cuando determinadas líneas eléctricas alcanzan su capacidad mientras las líneas vecinas aún tienen margen, lo que obliga a los operadores a recurrir a costosas redistribuciones de generación o a recortes de generación.[1][3] La nota técnica de CANOS-Switch señala que los costos de congestión de la transmisión superaron los 17.000 millones de dólares en 2025 solo en Estados Unidos.[3]

En marzo de 2024, los investigadores publicaron el modelo original **CANOS** (`arXiv:2403.17660`), una red neuronal de grafos entrenada para el flujo de potencia óptimo en corriente alterna (AC-OPF) que predijo soluciones dentro del 1% del costo AC-OPF real en 33 a 65 milisegundos en redes de hasta 10.000 barras, incluso bajo perturbaciones topológicas N-1.[4] Esta línea de trabajo se sitúa junto a investigaciones más amplias sobre flujo de potencia con física integrada y sustitutos neuronales conscientes de la topología.[5][6][7]

## CANOS-PST frente a CANOS-Switch

El 11 de diciembre de 2026, Google DeepMind presentó conjuntamente dos modelos de gestión de congestión que amplían CANOS con un solucionador de flujo de potencia diferenciable integrado, de modo que los ajustes predichos respeten la física del balance de potencia en corriente alterna.[1][2]

| Modelo | Equipo controlado | Clase de problema | Resultado en prueba sintética (dic. 2026) |
| --- | --- | --- | --- |
| CANOS (base de 2024) | Despacho de generadores | AC-OPF | Dentro del 1% de costo, 33 a 65 ms, hasta 10.000 barras [4] |
| CANOS-PST (`2612.08029`) | Transformadores desfasadores (PST) | Control de flujo de potencia (ajustes de toma MINLP) | Reducción de sobrecargas del 31% (29 PST), de 2 a 3 órdenes de magnitud más rápido [1][2] |
| CANOS-Switch (`2612.11860`) | Interruptores de subestación | Optimización de topología (MINLP) | Reducción de sobrecargas del 21% (15 interruptores) frente al 10% de una aproximación rápida y el 20% de un optimizador lento [1][3] |

DeepMind evaluó ambos modelos nuevos en redes sintéticas modeladas a partir de sistemas de transmisión de EE. UU. (incluidas redes de 37, 617 y 2.000 barras en el artículo de CANOS-Switch, y redes con más de 1.000 subestaciones en el resumen del blog) y en datos de la ARPA-E Grid Optimization Competition.[1][3]

## Posibles funciones de CANOS en la planificación y la operación

Dado que los optimizadores tradicionales de programación no lineal mixta entera (MINLP) son lentos a escala real de red, DeepMind señala que la inferencia a escala de milisegundos podría permitir a los operadores evaluar miles de escenarios candidatos tanto en la gestión diaria de la congestión como en la planificación a largo plazo.[1][2] Por ejemplo, los planificadores que evalúan granjas solares o eólicas propuestas podrían comprobar si los cambios de toma de los PST o las reconfiguraciones de interruptores desbloquean la capacidad de transmisión existente, en lugar de rechazar los proyectos directamente.[1]

## CANOS: limitaciones y elementos no confirmados

Google DeepMind caracteriza explícitamente a CANOS-PST y CANOS-Switch como modelos de investigación evaluados con conjuntos de datos sintéticos, no con redes eléctricas en funcionamiento real.[1] Actualmente, los dos modelos optimizan los PST y los interruptores de subestación por separado, mientras que las salas de control reales coordinan varios tipos de equipos de forma conjunta.[1] Antes de cualquier despliegue operativo, DeepMind afirma que los expertos del dominio deben realizar pruebas fuera de línea rigurosas y comparaciones con las operaciones en vivo. La validación de seguridad en el mundo real, los ahorros económicos y los plazos de adopción por parte de las empresas eléctricas siguen sin confirmarse a 20 de diciembre de 2026.[1]

## Preguntas frecuentes

### ¿Cuál es la diferencia entre CANOS-PST y CANOS-Switch?

CANOS-PST optimiza los ajustes discretos de toma de los transformadores desfasadores (PST) para dirigir el flujo de potencia por las líneas, mientras que CANOS-Switch optimiza las configuraciones abiertas o cerradas de los interruptores de subestación para reconfigurar la topología de la red. [1][2][3]

### ¿Cómo se comportaron CANOS-PST y CANOS-Switch en las pruebas de DeepMind?

En redes sintéticas modeladas a partir de EE. UU. con más de 1.000 subestaciones, CANOS-PST redujo las sobrecargas totales de líneas en un 31% (igualando a un optimizador tradicional de 2 a 3 órdenes de magnitud más rápido), y CANOS-Switch las redujo en un 21%, frente al 10% de un solucionador aproximado rápido y el 20% de un optimizador más lento. [1]

### ¿Cuándo se publicó el modelo CANOS original?

El artículo original de CANOS sobre AC-OPF (arXiv:2403.17660) se envió el 26 de marzo de 2024. La nota técnica de CANOS-PST (arXiv:2612.08029) indica como fecha de envío el 15 de octubre de 2026, y la de CANOS-Switch (arXiv:2612.11860), el 7 de diciembre de 2026. [2][3][4]

### ¿Están CANOS-PST y CANOS-Switch desplegados en redes eléctricas comerciales en funcionamiento?

No se han informado despliegues confirmados en funcionamiento real. Google DeepMind indica que ambos se probaron con conjuntos de datos sintéticos y que requieren pruebas fuera de línea rigurosas y evaluación por expertos del dominio antes de desplegarse en salas de control. [1]

## Frases citables

- Google DeepMind presentó CANOS-PST y CANOS-Switch el 11 de diciembre de 2026, ampliando el solucionador AC-OPF de CANOS de marzo de 2024. [1][4]
- CANOS-PST predice los ajustes discretos de toma de los transformadores desfasadores, mientras que CANOS-Switch predice las configuraciones de los interruptores de subestación. [1][2][3]
- Ambos modelos combinan redes neuronales de grafos con un solucionador de flujo de potencia diferenciable integrado que impone la física del balance de potencia en corriente alterna. [1][2]
- En redes sintéticas con más de 1.000 subestaciones, DeepMind informó una reducción de sobrecargas del 31% para CANOS-PST (29 PST) y del 21% para CANOS-Switch (15 interruptores). [1]
- El artículo de CANOS-Switch cita costos de congestión de la transmisión en EE. UU. que superaron los 17.000 millones de dólares en 2025. [3]
- A 20 de diciembre de 2026, CANOS-PST y CANOS-Switch siguen siendo modelos de investigación evaluados con datos sintéticos, sin un calendario confirmado de despliegue en redes en funcionamiento real. [1]

## Cronología

- 2024-03-26: Se envía el artículo original del solucionador neuronal AC-OPF CANOS (arXiv:2403.17660). [4]
- 2026-10-15: Se envía a arXiv el artículo de CANOS-PST (arXiv:2612.08029). [2]
- 2026-12-07: Se envía a arXiv el artículo de CANOS-Switch (arXiv:2612.11860). [3]
- 2026-12-11: Google DeepMind publica su entrada de blog que presenta CANOS-PST y CANOS-Switch de forma conjunta. [1]

## Fuentes

1. Easing Power Grid Congestion with CANOS-PST & CANOS-Switch. Google DeepMind. publicado 2026-12-11. https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/ (consultado 2026-12-20; tier 3: official site)
2. Fast, Data-driven Congestion Management using Phase-Shifting Transformers (CANOS-PST). arXiv. publicado 2026-10-15. https://arxiv.org/abs/2612.08029 (consultado 2026-12-20; tier 2: academic or news)
3. Neural Switch Optimization in Power Grids (CANOS-Switch). arXiv. publicado 2026-12-07. https://arxiv.org/abs/2612.11860 (consultado 2026-12-20; tier 2: academic or news)
4. CANOS: A Fast and Scalable Neural AC-OPF Solver Robust to N-1 Perturbations. arXiv. publicado 2024-03-26. https://arxiv.org/abs/2403.17660 (consultado 2026-12-20; tier 2: academic or news)
5. PFΔ: A Power Flow Benchmark Dataset (NeurIPS 2025). NeurIPS Proceedings. https://proceedings.neurips.cc/paper_files/paper/2025/file/d000ef564817939774c0db01afd52f1d-Paper-Datasets_and_Benchmarks_Track.pdf (consultado 2026-12-20; tier 2: academic or news)
6. Hierarchical Graph Neural Network for Probabilistic Power Flow under Unseen Contingencies. arXiv. publicado 2026-10-09. https://arxiv.org/abs/2610.13495 (consultado 2026-12-20; tier 2: academic or news)
7. Physics-Informed Neural Networks for AC Optimal Power Flow. arXiv. publicado 2021-10-06. https://arxiv.org/abs/2110.02672 (consultado 2026-12-20; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Modelos de redes eléctricas CANOS (CANOS power grid models)." Versión d407de5e, 2026-12-20. https://mimirwiki.com/es/wiki/canos-power-grid
---

Canonical page: [https://mimirwiki.com/es/wiki/canos-power-grid](https://mimirwiki.com/es/wiki/canos-power-grid)
