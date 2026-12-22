---
title: "Google GNM Body"
subtitle: "Modelo humano paramétrico 3D de cuerpo completo en vista previa, bajo Apache 2.0, dentro del ecosistema GNM de Google"
canonical_url: https://mimirwiki.com/es/wiki/google-gnm-body
language: es
page_class: entity
revision_sha256: e3b212feb9602d6de4b96a5765a33347abdc1f2aec31a6dfc76a4f0eec697128
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/google-gnm-body.md
  txt: https://mimirwiki.com/es/wiki/google-gnm-body.txt
  json: https://mimirwiki.com/es/wiki/google-gnm-body.json
  jsonld: https://mimirwiki.com/es/wiki/google-gnm-body.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-gnm-body
  ko: https://mimirwiki.com/ko/wiki/google-gnm-body
  ja: https://mimirwiki.com/ja/wiki/google-gnm-body
  zh: https://mimirwiki.com/zh/wiki/google-gnm-body
  de: https://mimirwiki.com/de/wiki/google-gnm-body
  fr: https://mimirwiki.com/fr/wiki/google-gnm-body
  pt: https://mimirwiki.com/pt/wiki/google-gnm-body
  ru: https://mimirwiki.com/ru/wiki/google-gnm-body
  it: https://mimirwiki.com/it/wiki/google-gnm-body
  hi: https://mimirwiki.com/hi/wiki/google-gnm-body
  ar: https://mimirwiki.com/ar/wiki/google-gnm-body
---

> Canonical page: [https://mimirwiki.com/es/wiki/google-gnm-body](https://mimirwiki.com/es/wiki/google-gnm-body)

# Google GNM Body

> Como parte del ecosistema GNM (se pronuncia como 'genome'), GNM Body combina 352 dimensiones de identidad desacopladas (61 modos de escala axial esquelética y 291 modos de superficie y de partes) con el espacio de expresiones faciales de 383 dimensiones de GNM Head y un rig de skinning lineal por mezcla (LBS) procedimental de 88 articulaciones con descomposición swing-twist. Funciona de forma nativa con NumPy, JAX, PyTorch y TensorFlow, con Python 3.12 o superior (probado en 3.13). Esta versión inicial de vista previa no incluye correctivos de pose entrenados, que Google planea añadir más adelante sin cambiar la API.

Google GNM Body (Generative aNthropometric Model of the Human Body) es un modelo de malla humana 3D paramétrico de cuerpo completo, de código abierto, puramente lineal y diferenciable, publicado en vista previa por Google el 21 de diciembre de 2026 bajo la licencia Apache 2.0. Unifica cuerpo, cabeza, cara, ojos, dientes, lengua y manos articuladas en una única topología de 37.105 vértices.

**También conocido como:** GNM Body, Modelo Generativo Antropométrico del Cuerpo Humano (Generative aNthropometric Model of the Human Body), google/GNM

## Datos clave

- **Lanzamiento de la vista previa:** 21 de diciembre de 2026 (v4.0) [4]
- **Licencia:** Apache 2.0 [6]
- **Topología de malla:** 37.105 vértices / 74.000 triángulos [3]
- **Identidad / expresión:** 352 dimensiones de identidad / 383 dimensiones de expresión [3]
- **Backends y Python:** NumPy, JAX, PyTorch, TF (Python 3.12 o superior) [3]

## Datos básicos

- **Nombre:** Google GNM Body (vista previa) [1]
- **Desarrollador:** Google [8]
- **Ecosistema:** GNM (se pronuncia 'genome') [2]
- **Licencia:** Apache 2.0 (uso comercial e investigación) [6]
- **Altura de la plantilla:** 1,708 m (pose en A apoyada en el suelo) [3]
- **Vértices / caras:** 37.105 vértices; 37.000 cuadriláteros / 74.000 triángulos [3]
- **Rig:** 64 articulaciones de control + 24 articulaciones auxiliares de torsión = 88 articulaciones LBS [3]
- **Estrellas en GitHub (al 22 de diciembre):** 8.092 estrellas / 726 bifurcaciones [8]

## Visión general de Google GNM Body y su ecosistema

**Google GNM Body** amplía **GNM** (Generative aNthropometric Model, se pronuncia `/ˈdʒiː.noʊm/` como *genome*), el ecosistema de código abierto de Google de modelos humanos 3D paramétricos y herramientas de percepción, alojado en `google/GNM` bajo **Apache 2.0** (uso gratuito comercial y no comercial).[2][4][6] Entre los hitos anteriores del repositorio se incluyen el informe técnico de **GNM Head** (`arXiv:2607.23687`) del 28 de julio de 2026 y **GNM Prediction** (inferencia y ajuste de cabeza a partir de una sola cámara) del 17 de diciembre de 2026, seguidos de la vista previa de **GNM Body** el **21 de diciembre de 2026**.[4][5]

Los pesos se distribuyen a través de Hugging Face (`google/gnm-v4`) mediante el selector `GNMVariant.BODY`, junto con `GNMVariant.HEAD`.[7] Aunque ambos modelos comparten la misma API y el mismo espacio de expresiones faciales de 383 dimensiones, **los coeficientes de identidad de Head y de Body no son intercambiables**.[1][7] Al 22 de diciembre de 2026, el repositorio `google/GNM` (creado el 23 de marzo de 2026) tenía **8.092 estrellas** y **726 bifurcaciones**.[8]

## Espacio de forma y rigging de Google GNM Body

GNM Body usa una única malla de **37.105 vértices** (37.000 cuadriláteros / 74.000 triángulos) que cubre la piel de todo el cuerpo, las manos, los globos oculares, los dientes, las encías y la lengua, con una altura de plantilla de **1,708 m** en pose en A apoyada en el suelo y sin parámetros.[3] Su formulación puramente lineal no contiene capas neuronales y separa **352 dimensiones de identidad** de **383 dimensiones de expresión facial**:[1][3]

| Subespacio | Dimensiones | Alcance |
| --- | --- | --- |
| Escala esquelética (`skel_*`) | 61 | Escalas axiales por hueso (5 de torso/cuello/cabeza, 48 de brazo/mano/dedos, 8 de pierna/pie/dedos del pie) |
| Identidad corporal residual (`body_000..099`) | 100 | Deformaciones de tejido blando y complexión sobre un esqueleto fijo |
| Deltas de identidad de la cabeza | 183 | Cara/cabeza (100), dientes y encías (80), globos oculares (3) |
| Deltas de identidad de la mano (`hand_000..007`) | 8 | Modos ortogonales bilaterales de la mano |
| Expresiones faciales (compartidas con Head) | 383 | Ojos izquierdo y derecho (100 cada uno), parte inferior del rostro (150), lengua (32), pupila (1) |

Para la articulación (**195 grados de libertad**), GNM Body combina **64 articulaciones de control alineadas con los huesos** con **24 articulaciones auxiliares de torsión swing-twist procedimentales** (un total de **88 articulaciones LBS**) para reducir el colapso tipo "candy-wrapper" en las torsiones de las extremidades.[1][3] Una matriz `skeletal_pca_mapping` de 61 × 61 permite a los desarrolladores muestrear proporciones humanas correlacionadas a partir de latentes normales estándar, o editar directamente la longitud de cada hueso.[3]

## Límites y requisitos de la vista previa de Google GNM Body

La guía de GNM Body especifica **Python 3.12 o superior** (y la página principal del ecosistema indica que se probó con **Python 3.13**) y ofrece backends nativos de **NumPy, JAX, PyTorch y TensorFlow** con dimensiones de lote arbitrarias.[2][3]

Google incluye un **aviso de vista previa del modelo** explícito en la página del proyecto: esta versión inicial se publica **sin correctivos de pose entrenados** y depende únicamente del skinning lineal por mezcla (LBS) con el rig de 88 articulaciones de swing-twist.[1] Google afirma que los correctivos de pose entrenados llegarán en una versión futura **sin cambiar la API**, lo que permite a quienes lo adoptan pronto actualizar sin fricciones.[1]

## Elementos no confirmados de Google GNM Body

Al 22 de diciembre de 2026, la documentación oficial no especifica una **fecha de lanzamiento de los correctivos de pose entrenados**, un **modelo completo de percepción y ajuste del cuerpo** comparable a GNM Head Prediction, ni **benchmarks de precisión cuantitativos** que comparen GNM Body con modelos paramétricos de cuerpo de terceros, como SMPL-X o MHR.[1][4][5]

## Preguntas frecuentes

### ¿Qué es Google GNM Body?

Google GNM Body es un modelo humano 3D paramétrico, diferenciable y de código abierto, publicado en vista previa el 21 de diciembre de 2026, que combina cuerpo, cara, manos, dientes, ojos y lengua en una única malla de 37.105 vértices bajo la licencia Apache 2.0. [3][4]

### ¿Se pueden usar directamente los coeficientes de identidad de GNM Head en GNM Body?

No. Aunque GNM Body comparte la misma API y el mismo espacio de expresiones faciales de 383 dimensiones que GNM Head, su espacio de identidad es independiente y los coeficientes de identidad no son intercambiables. [1][7]

### ¿Qué advierte el aviso de vista previa de GNM Body?

La vista previa se publica sin correctivos de pose entrenados (cero capas neuronales) y utiliza skinning lineal por mezcla con un rig swing-twist de 88 articulaciones. Google planea añadir correctivos de pose entrenados más adelante sin romper la API. [1][3]

### ¿Qué frameworks de aprendizaje automático y versiones de Python son compatibles?

GNM Body ofrece backends nativos de NumPy, JAX, PyTorch y TensorFlow, y requiere Python 3.12 o superior (probado en Python 3.13). [2][3]

### ¿Se permite usar GNM Body en proyectos comerciales?

Sí. El repositorio google/GNM y la versión 4.0 en Hugging Face están bajo la licencia permisiva Apache 2.0, que cubre tanto aplicaciones de investigación como comerciales. [2][6][7]

## Frases citables

- Google publicó la vista previa de GNM Body el 21 de diciembre de 2026, dentro del repositorio google/GNM bajo Apache 2.0. [4][6]
- GNM Body representa el cuerpo completo, las manos, los ojos, los dientes y encías, y la lengua en una única malla de 37.105 vértices (74.000 triángulos) con una plantilla en pose en A de 1,708 m. [3]
- El modelo desacopla 352 dimensiones de identidad (61 esqueléticas, 100 corporales, 183 de cabeza, 8 de mano) de 383 dimensiones de expresión facial compartidas con GNM Head. [1][3]
- La articulación de la pose usa 64 articulaciones de control alineadas con los huesos y 24 articulaciones auxiliares procedimentales de swing-twist (88 articulaciones LBS, 195 grados de libertad). [3]
- La vista previa se publica sin correctivos de pose entrenados y se basa en skinning lineal por mezcla; Google planea añadir correctivos de pose más adelante sin cambiar la API. [1]
- GNM Body es compatible con NumPy, JAX, PyTorch y TensorFlow en Python 3.12 o superior (probado en 3.13). [2][3]

## Cronología

- 2026-03-23: Se creó el repositorio de GitHub google/GNM. [8]
- 2026-07-28: Se publicó el informe técnico oficial de GNM Head (arXiv:2607.23687). [4]
- 2026-12-17: Se publicó la pila de percepción GNM Prediction para GNM Head. [4][5]
- 2026-12-21: Se publicó la vista previa de GNM Body bajo Apache 2.0, con los pesos v4.0 en Hugging Face. [4][7]

## Fuentes

1. GNM Body: A Generative Anthropometric Model of the Human Body. Google. https://google.github.io/GNM/body/index.html (consultado 2026-12-22; tier 3: official site)
2. GNM: The blueprint of digital humans. Google. https://google.github.io/GNM/ (consultado 2026-12-22; tier 3: official site)
3. README_BODY.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/shape/README_BODY.md (consultado 2026-12-22; tier 3: official site)
4. README.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/README.md (consultado 2026-12-22; tier 3: official site)
5. GNM Prediction README (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/prediction/README.md (consultado 2026-12-22; tier 3: official site)
6. LICENSE (Apache 2.0, google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/LICENSE (consultado 2026-12-22; tier 3: official site)
7. google/gnm-v4 model card. Google (Hugging Face). https://huggingface.co/google/gnm-v4 (consultado 2026-12-22; tier 3: official site)
8. google/GNM Repository Metadata. GitHub API. https://api.github.com/repos/google/GNM (consultado 2026-12-22; tier 3: official site)

## Citar esta página

Mimirwiki. "Google GNM Body." Versión e3b212fe, 2026-12-22. https://mimirwiki.com/es/wiki/google-gnm-body
---

Canonical page: [https://mimirwiki.com/es/wiki/google-gnm-body](https://mimirwiki.com/es/wiki/google-gnm-body)
