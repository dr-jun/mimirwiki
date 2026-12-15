---
title: "DRAM 3D vertical"
subtitle: "Arquitectura de memoria DRAM de próxima generación que apila celdas de memoria verticalmente en varias capas dentro de un solo chip de silicio"
canonical_url: https://mimirwiki.com/es/wiki/vertical-3d-dram
language: es
page_class: concept
revision_sha256: 98b7d095a3fe78daca37993214c3479c24d1a0d55207cda4ba8b1e0eda1aa343
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/vertical-3d-dram.md
  txt: https://mimirwiki.com/es/wiki/vertical-3d-dram.txt
  json: https://mimirwiki.com/es/wiki/vertical-3d-dram.json
  jsonld: https://mimirwiki.com/es/wiki/vertical-3d-dram.jsonld
translations:
  en: https://mimirwiki.com/wiki/vertical-3d-dram
  ko: https://mimirwiki.com/ko/wiki/vertical-3d-dram
  ja: https://mimirwiki.com/ja/wiki/vertical-3d-dram
  zh: https://mimirwiki.com/zh/wiki/vertical-3d-dram
  de: https://mimirwiki.com/de/wiki/vertical-3d-dram
  fr: https://mimirwiki.com/fr/wiki/vertical-3d-dram
  pt: https://mimirwiki.com/pt/wiki/vertical-3d-dram
  ru: https://mimirwiki.com/ru/wiki/vertical-3d-dram
  it: https://mimirwiki.com/it/wiki/vertical-3d-dram
  hi: https://mimirwiki.com/hi/wiki/vertical-3d-dram
  ar: https://mimirwiki.com/ar/wiki/vertical-3d-dram
---

> Canonical page: [https://mimirwiki.com/es/wiki/vertical-3d-dram](https://mimirwiki.com/es/wiki/vertical-3d-dram)

# DRAM 3D vertical

> En la 72.ª edición del IEEE International Electron Devices Meeting (IEDM 2026) en San Francisco, Samsung Electronics programó una presentación en la Sesión 11 para el 15 de diciembre de 2026 en la que dio a conocer un prototipo de DRAM 3D apilada verticalmente de 16 capas. En la misma sesión sobre DRAM de próxima generación, SK hynix presentó un prototipo separado de DRAM 4F2 sin condensador, destacando enfoques arquitectónicos competidores para superar los límites del escalado planar de la DRAM en memoria para IA.

La DRAM 3D vertical (Vertical 3D DRAM) es una arquitectura de memoria dinámica de acceso aleatorio (DRAM) que apila celdas de memoria verticalmente en múltiples capas directamente sobre una oblea de silicio durante la fabricación front-end para aumentar la capacidad por unidad de área a medida que el escalado planar por debajo de 10 nm se acerca a sus límites físicos. Se diferencia de la memoria de alto ancho de banda (HBM), que apila dados DRAM separados y ya terminados durante el empaquetado.

**También conocido como:** Vertical 3D DRAM, 3D DRAM, DRAM 3D apilada verticalmente

## Datos clave

- **Concepto central:** Apilamiento vertical de celdas de memoria DRAM sobre la oblea [3]
- **Diferencia frente a HBM:** Apilamiento de celdas a nivel de oblea frente a apilamiento de dados en empaquetado [3]
- **Hito en IEDM 2026:** Artículo de Samsung sobre DRAM 3D de 16 capas (15 de dic. de 2026) (al 2026-12-15) [1]
- **Enfoque competidor:** DRAM 4F2 sin condensador de SK hynix (misma sesión) (al 2026-12-15) [3]
- **Estado de madurez:** Prototipo de investigación (no producción en masa) (al 2026-12-15) [3]

## Datos básicos

- **Concepto:** DRAM 3D vertical (Vertical 3D DRAM) [3]
- **Ámbito:** Arquitectura de memoria semiconductora [1]
- **Etapa de fabricación:** Apilamiento de celdas en oblea front-end (dentro de un dado) [3]
- **Conferencia clave:** 72.º IEEE IEDM 2026 (San Francisco, 12-16 de dic.) [1]
- **Presentación de Samsung:** DRAM 3D apilada verticalmente de 16 capas (Sesión 11) [1]
- **Contraste con HBM:** HBM apila dados terminados separados en el empaquetado [3]
- **Estado comercial:** Etapa de I+D / prototipo (producción en masa por determinar) [3]

## Apilamiento de celdas en Vertical 3D DRAM frente al apilamiento de dados en HBM

La DRAM planar convencional reduce transistores y condensadores sobre una única capa plana, un enfoque que enfrenta límites físicos por debajo de los 10 nanómetros a medida que las cargas de trabajo de IA intensifican los cuellos de botella de memoria (con investigadores de NVIDIA señalando en un resumen de IEDM 2026 que aproximadamente el 91 % de la energía durante la decodificación de LLM se destina al movimiento de datos en lugar de al cómputo).[3][4]

La DRAM 3D vertical aborda los límites de densidad apilando celdas de memoria verticalmente en múltiples niveles dentro de un solo chip durante la fabricación de obleas, en lugar de reducir únicamente las dimensiones planares.[2][3] Esto es estructuralmente distinto de la memoria de alto ancho de banda (HBM), que apila varios chips DRAM terminados uno sobre otro en la etapa de empaquetado back-end; los dados de Vertical 3D DRAM podrían combinarse potencialmente más adelante con el apilamiento HBM para ampliar la capacidad por paquete.[3]

## La DRAM 3D de 16 capas de Samsung en IEDM 2026 y vías competidoras

En la Sesión 11 de la 72.ª edición del IEEE International Electron Devices Meeting (IEDM 2026, del 12 al 16 de diciembre en San Francisco), Samsung Electronics presentó el 15 de diciembre de 2026 un prototipo de DRAM 3D apilada verticalmente de 16 capas.[1][2][3] En el mismo programa, SK hynix presentó un diseño separado de próxima generación e impartió una ponencia plenaria en IEDM 2026 centrada en plataformas integradas de memoria para IA.[3][6]

| Arquitectura (Contexto IEDM 2026) | Enfoque estructural | Estado reportado / Distinción | Fuente |
| --- | --- | --- | --- |
| Vertical 3D DRAM de Samsung | Apila celdas de memoria verticalmente en 16 capas dentro de un solo dado en fabricación de obleas | Divulgación de investigación en Sesión 11 el 15 de dic. de 2026 | [1][2][3] |
| DRAM 4F2 sin condensador de SK hynix | Elimina el condensador de la celda 1T1C y almacena carga en el cuerpo del transistor (celda ~1/3 más pequeña frente a 6F2, retención de 170 s a 85 C) | Prototipo de investigación separado en Sesión 11 | [3] |
| Trabajo en circuitos periféricos y plataforma | Samsung y SK hynix también investigan innovaciones en circuitos periféricos y plataformas integradas de memoria para IA | I+D complementaria junto al escalado de celdas | [5][6] |

## Distinción entre prototipos de investigación de IEDM y DRAM comercial

Los artículos sobre dispositivos semiconductores presentados en IEEE IEDM demuestran estructuras de celdas experimentales y viabilidad de fabricación, más que productos comerciales de memoria listos para distribución.[1][3][4] La cobertura del sector señaló que, si bien la Vertical 3D DRAM y la DRAM 4F2 sin condensador marcan un giro estructural frente a la reducción puramente planar, la adopción comercial depende del coste de fabricación, la complejidad del proceso y los rendimientos de oblea.[3][5]

## Alcance de la información sobre Vertical 3D DRAM y elementos no verificados

Este artículo recoge el programa técnico de IEEE IEDM 2026, el comunicado de la ponencia plenaria de SK hynix en IEDM y reportajes de la prensa coreana especializada en semiconductores del 14 y 15 de diciembre de 2026.[1][2][3][4][5][6]

Al 15 de diciembre de 2026, no se han confirmado los rendimientos de fabricación, la durabilidad y retención de celdas a largo plazo en condiciones comerciales de operación, los plazos de producción en masa ni las métricas de ancho de banda o consumo energético del producto final para Vertical 3D DRAM.[2][3]

## Preguntas frecuentes

### ¿En qué se diferencia Vertical 3D DRAM de High Bandwidth Memory (HBM)?

HBM apila múltiples chips DRAM terminados durante el empaquetado, mientras que Vertical 3D DRAM apila celdas de memoria verticalmente en varias capas dentro de un solo chip durante la fabricación de obleas. [3]

### ¿Qué presentó Samsung Electronics en IEDM 2026 el 15 de diciembre de 2026?

Según el programa técnico de IEEE IEDM 2026 y la cobertura de la prensa coreana, Samsung Electronics presentó en la Sesión 11 un prototipo de investigación de DRAM 3D apilada verticalmente de 16 capas. [1][2][3]

### ¿En qué se diferencia el artículo de DRAM de SK hynix en IEDM 2026 de la DRAM 3D de Samsung?

En lugar del apilamiento vertical de celdas de 16 capas, SK hynix presentó un prototipo separado de DRAM 4F2 sin condensador que elimina el condensador tradicional y almacena datos en el cuerpo del transistor para reducir el área de la celda en aproximadamente un tercio frente a 6F2. [3]

### ¿Está lista la Vertical 3D DRAM de 16 capas para la producción comercial en masa?

No. La presentación en IEDM 2026 corresponde a un prototipo de investigación; el rendimiento de fabricación, la durabilidad a largo plazo, el calendario de producción en masa y el desempeño del producto comercial siguen sin confirmarse. [2][3]

## Frases citables

- La Vertical 3D DRAM apila celdas de memoria verticalmente en varias capas dentro de un solo chip durante la fabricación de obleas, a diferencia del apilamiento de dados separados a nivel de empaquetado propio de HBM. [2][3]
- El 15 de diciembre de 2026, en IEEE IEDM 2026 (Sesión 11), Samsung Electronics presentó un prototipo de investigación de DRAM 3D apilada verticalmente de 16 capas. [1][2][3]
- En la misma sesión de IEDM 2026, SK hynix presentó un prototipo separado de DRAM 4F2 sin condensador que logra 170 segundos de retención de datos a 85 C con un área de celda aproximadamente un tercio menor que 6F2. [3]
- Tanto la DRAM 3D de 16 capas de Samsung como la DRAM 4F2 sin condensador de SK hynix son prototipos de investigación cuyos rendimientos y plazos de producción en masa aún no están confirmados. [2][3]

## Cronología

- 2026-12-12: Comienza en San Francisco la 72.ª edición del IEEE International Electron Devices Meeting (IEDM 2026), que se extiende hasta el 16 de diciembre con alrededor de 280 artículos. [1][3][4]
- 2026-12-15: Samsung Electronics presenta su prototipo de DRAM 3D apilada verticalmente de 16 capas en la Sesión 11 de IEDM 2026 junto con el artículo de SK hynix sobre DRAM 4F2 sin condensador. [1][2][3]

## Fuentes

1. IEDM 2026 Technical Program. IEEE International Electron Devices Meeting. publicado 2026-11-30. https://ieee-iedm.org/wp-content/uploads/2026/11/2026_IEDM_Program_v3.pdf (consultado 2026-12-15; tier 2: academic or news)
2. 평면에서 수직으로 … 삼성 '3D D램' 기술 공개. Maeil Business Newspaper. publicado 2026-12-15. https://www.mk.co.kr/news/business/12234871 (consultado 2026-12-15; tier 2: academic or news)
3. 삼성 '수직 적층' vs SK '무(無)커패시터'…IEDM 2026서 미래 D램 표준 진검승부. Electronic Times. publicado 2026-12-14. https://www.etnews.com/20261214000360 (consultado 2026-12-15; tier 2: academic or news)
4. IEDM 2026 개막: 소자가 아니라 시스템이 첫날의 메시지였다. VLSI.kr. publicado 2026-12-14. https://www.vlsi.kr/ko/iedm-2026-opening-flash-ko/ (consultado 2026-12-15; tier 2: academic or news)
5. “D램 미세화 한계 넘자”…삼성·SK, ‘주변회로’서 AI 메모리 해법 찾는다. Herald Business. publicado 2026-12-15. https://mbiz.heraldcorp.com/article/10970311 (consultado 2026-12-15; tier 2: academic or news)
6. 'Memory performance is AI performance': SK hynix presents vision for integrated AI memory platform in IEDM 2026 plenary keynote. SK hynix Newsroom. https://news.skhynix.com/en/keynote-speech-in-iedm-2026/ (consultado 2026-12-15; tier 3: official site)

## Citar esta página

Mimirwiki. "DRAM 3D vertical." Versión 98b7d095, 2026-12-15. https://mimirwiki.com/es/wiki/vertical-3d-dram
---

Canonical page: [https://mimirwiki.com/es/wiki/vertical-3d-dram](https://mimirwiki.com/es/wiki/vertical-3d-dram)
