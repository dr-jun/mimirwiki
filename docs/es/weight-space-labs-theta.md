---
title: "Theta (Weight Space Labs)"
subtitle: "Familia de autocodificadores variacionales basados en transformadores entrenada directamente con pesos de redes neuronales"
canonical_url: https://mimirwiki.com/es/wiki/weight-space-labs-theta
language: es
page_class: entity
revision_sha256: addb1594fb513a82120cfa053eaab5c800160b35ec44497f13abb47d6ef51356
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/weight-space-labs-theta.md
  txt: https://mimirwiki.com/es/wiki/weight-space-labs-theta.txt
  json: https://mimirwiki.com/es/wiki/weight-space-labs-theta.json
  jsonld: https://mimirwiki.com/es/wiki/weight-space-labs-theta.jsonld
translations:
  en: https://mimirwiki.com/wiki/weight-space-labs-theta
  ko: https://mimirwiki.com/ko/wiki/weight-space-labs-theta
  ja: https://mimirwiki.com/ja/wiki/weight-space-labs-theta
  zh: https://mimirwiki.com/zh/wiki/weight-space-labs-theta
  de: https://mimirwiki.com/de/wiki/weight-space-labs-theta
  fr: https://mimirwiki.com/fr/wiki/weight-space-labs-theta
  pt: https://mimirwiki.com/pt/wiki/weight-space-labs-theta
  ru: https://mimirwiki.com/ru/wiki/weight-space-labs-theta
  it: https://mimirwiki.com/it/wiki/weight-space-labs-theta
  hi: https://mimirwiki.com/hi/wiki/weight-space-labs-theta
  ar: https://mimirwiki.com/ar/wiki/weight-space-labs-theta
---

> Canonical page: [https://mimirwiki.com/es/wiki/weight-space-labs-theta](https://mimirwiki.com/es/wiki/weight-space-labs-theta)

# Theta (Weight Space Labs)

> Theta es una familia de autocodificadores transformadores de pesos abiertos (200M, 1B y 3B de parámetros) publicada por Weight Space Labs el 8 de diciembre de 2026 bajo la MIT License. Entrenada con 50.000 redes neuronales seleccionadas de Hugging Face que suman unos 170.000 millones de tokens de 256 pesos, Theta comprime los pesos 2x en un espacio latente diferenciable para representación de modelos, reconstrucción y optimización en el espacio latente.

Theta es una familia de autocodificadores variacionales basados en transformadores desarrollada por Weight Space Labs que codifica los pesos de redes neuronales entrenadas en un espacio latente compacto y diferenciable y los decodifica de nuevo en pesos funcionales. Publicada el 8 de diciembre de 2026 bajo la MIT License en tamaños de 200M, 1B y 3B, Theta-3B se entrenó con 50.000 modelos seleccionados de Hugging Face.

**También conocido como:** Theta-3B, Theta-1B, Theta-200M, Weight Space Labs Theta

## Datos clave

- **Desarrollador:** Weight Space Labs (con la Univ. de San Galo) [1]
- **Fecha de lanzamiento:** 2026-12-08 [1]
- **Tamaños de modelo:** Theta-200M, Theta-1B, Theta-3B [3]
- **Conjunto de entrenamiento:** 50.000 modelos seleccionados de Hugging Face (~170B tokens) [1]
- **Licencia:** MIT License [2]

## Datos básicos

- **Desarrollador:** Weight Space Labs (cofundadores Damian Borth, Boris Knyazev) [4]
- **Colaborador de investigación:** University of St.Gallen [1]
- **Fecha de lanzamiento:** 2026-12-08 [1]
- **Checkpoints:** Theta-200M, Theta-1B, Theta-3B [3]
- **Arquitectura:** Autocodificador variacional transformador (cVAE) con LAPE [1]
- **Tokenización:** 256 pesos por token; latente de 128 dimensiones (compresión 2x) [1]
- **Datos de entrenamiento:** 50.000 modelos seleccionados (~170B tokens de pesos) de un conjunto de 3,2M+ [1]
- **Licencia:** MIT License (código y checkpoints) [2]
- **Distribución:** GitHub (weightspacelabs/theta) y Hugging Face [2]

## Descripción general de Theta y contexto del aprendizaje en el espacio de pesos

Theta es una familia de modelos fundacionales para pesos de redes neuronales publicada el 8 de diciembre de 2026 por Weight Space Labs, una empresa emergente fundada en 2026 por el director ejecutivo Damian Borth (University of St.Gallen) y el director de tecnología Boris Knyazev (University of Montreal), en colaboración con investigadores de la University of St.Gallen.[1][4] Weight Space Labs informó haber recibido apoyo de cómputo de Lyceum, DCAI y Nebius, junto con financiación del Next Frontier AI Challenge de SPRIND, y publicó el código (`wsl-theta`) y los checkpoints (Theta-200M, Theta-1B y Theta-3B) bajo la MIT License en GitHub y Hugging Face.[2][3][4]

Theta se apoya en el aprendizaje en el espacio de pesos (weight space learning), un área de investigación que trata los pesos de modelos entrenados como una modalidad de datos.[1][4] Sus predecesores académicos directos incluyen SANE (Schurholt et al., enviado a arXiv el 14 de junio de 2024 y aceptado en ICML 2024), que introdujo hiperrepresentaciones secuenciales basadas en tokens para pesos de redes, y un estudio posterior de Falk et al. (arXiv, 2 de octubre de 2025) que demostró que los codificadores de pesos pueden entrenarse con modelos heterogéneos de repositorios públicos como Hugging Face en lugar de conjuntos generados en laboratorio.[1][5][6] Esos trabajos previos establecen el linaje de investigación y no constituyen una verificación independiente de las pruebas de referencia propias de Theta.[1]

## Arquitectura de Theta, tokenización de pesos y LAPE

Theta emplea una arquitectura simétrica de autocodificador variacional transformador pre-norm (cVAE) que opera sobre ventanas de 2.048 tokens de pesos (524.288 pesos por ventana).[1] Cada matriz de pesos se divide fila por fila (neurona por neurona) en tokens de pesos de 256 dimensiones, con relleno de ceros cuando una fila no completa su último token; bajo este esquema, una ResNet-50 de 25,6 millones de parámetros se convierte en unos 100.000 tokens.[1] El codificador comprime cada token de 256 pesos en un vector latente gaussiano de 128 dimensiones (una compresión 2x de los pesos originales), y el decodificador reconstruye los pesos a partir del espacio latente.[1]

Para manejar 2.345 clases de arquitecturas distintas en su conjunto de entrenamiento sin capas equivariantes a permutaciones diseñadas manualmente, Theta combina índices sinusoidales `[row, column]` con una incrustación posicional aumentada por lenguaje (LAPE) que codifica el nombre de módulo y la forma de cada tensor mediante un codificador de texto.[1] Una incrustación textual de 512 dimensiones de la descripción del modelo también modula cada bloque del decodificador mediante LayerNorm adaptativa (AdaLN), omitida en el 10% de las muestras de entrenamiento para admitir decodificación incondicional.[1]

## Conjunto de entrenamiento de Theta y escala de cómputo

Weight Space Labs seleccionó el conjunto de entrenamiento de Theta a partir de una instantánea del 11 de noviembre de 2026 con más de 3,2 millones de repositorios de Hugging Face.[1] De 934.000 modelos que almacenaban pesos en formato safetensors con metadatos de recuento de parámetros, el equipo puntuó a los candidatos según cuatro criterios con igual peso (popularidad, originalidad, influencia y documentación) y excluyó duplicados resubidos, checkpoints cuantizados y checkpoints de más de 200 GB.[1]

El conjunto resultante reúne 50.000 modelos seleccionados que suman aproximadamente 170.000 millones de tokens de pesos en cuatro dominios equilibrados: texto, visión, visión-lenguaje (VLM) y otros (incluidos habla, audio, políticas de aprendizaje por refuerzo y series temporales), abarcando 55 de las 57 tareas oficiales de pipelines de Hugging Face con un tamaño mediano de 282 millones de parámetros (excluyendo checkpoints de LLM de 7B-70B).[1] Según el artículo técnico publicado el 9 de diciembre de 2026 por los cofundadores en Nebius Science, cada arquitectura base de Theta se entrenó durante 80.000 pasos con 170.000 millones de tokens en un solo nodo GPU 8xH100, y Theta-3B tardó alrededor de nueve días y medio en FP8.[4]

## Evaluaciones comunicadas y limitaciones documentadas de Theta

Weight Space Labs evaluó los checkpoints preentrenados de Theta en tres tareas: representación de modelos, reconstrucción de pesos comprimidos 2x con refinamiento y optimización en el espacio latente.[1][3] Entre los 50.000 modelos de entrenamiento, el vecino más cercano de un modelo en el espacio latente de Theta perteneció al mismo dominio el 94% de las veces sin etiquetas.[1][4] En seis clasificadores de visión cuya precisión top-1 media original era del 77,7%, Theta-3B obtuvo una precisión top-1 media del 55,0% inmediatamente después de la decodificación y del 65,3% tras 10 pasos de refinamiento en el espacio latente (en ImageNet ResNet-50, 60,4% tras decodificar y 67,4% tras 10 pasos frente al 76,3% original; en ImageNet ViT-S, 0,8% tras decodificar y 30,6% tras 10 pasos frente al 79,4% original).[3]

En la optimización latente (ejecutar Adam sobre variables latentes en lugar de pesos directos), Theta-3B logró una aceleración media geométrica de 1,46x en pasos respecto a Adam en una CNN para CIFAR-10 (2,11x; 2,81x en Theta-200M con restricción de capa esférica), un pequeño ViT en CIFAR-10 (1,20x) y un Higgs MLP (1,24x).[3] Los autores señalan explícitamente que la reconstrucción aún no es sin pérdida, que las aceleraciones de entrenamiento no escalan todavía de forma uniforme con el tamaño del modelo y que las pruebas de referencia para el espacio de pesos siguen fragmentadas.[4] La calidad de reconstrucción en grandes modelos de lenguaje, los costes operativos en producción y las reproducciones independientes de terceros no han sido verificados.[1][3][4]

## Preguntas frecuentes

### ¿Qué es Theta de Weight Space Labs?

Theta es una familia de autocodificadores variacionales transformadores de pesos abiertos (Theta-200M, Theta-1B y Theta-3B) publicada el 8 de diciembre de 2026 bajo la MIT License. Codifica los pesos de redes neuronales entrenadas en un espacio latente compacto con compresión 2x y los decodifica de nuevo en pesos funcionales. [1][2][3]

### ¿Con qué datos se entrenó Theta-3B?

Theta-3B se entrenó con 50.000 redes neuronales de pesos abiertos que suman alrededor de 170.000 millones de tokens de 256 pesos, seleccionadas de una instantánea del 11 de noviembre de 2026 de más de 3,2 millones de modelos de Hugging Face en dominios de texto, visión, visión-lenguaje y otros. [1]

### ¿Reconstruye Theta redes neuronales sin pérdida de precisión?

No. En la evaluación publicada por Weight Space Labs sobre seis modelos de visión (77,7% de precisión top-1 media original), Theta-3B alcanzó un 55,0% de precisión top-1 directamente tras decodificar y un 65,3% tras 10 pasos de refinamiento latente, lo que muestra una pérdida de compresión apreciable. [3][4]

### ¿Cómo gestiona Theta distintas arquitecturas de redes neuronales?

Theta divide las matrices de pesos fila por fila en tokens de 256 pesos y combina índices sinusoidales de fila y columna con LAPE (incrustación posicional aumentada por lenguaje), que codifica el nombre y la forma de cada tensor mediante un codificador de texto para identificar tipos de capas en 2.345 clases de arquitecturas. [1]

### ¿Qué relación tiene Theta con SANE y HuggingSANE?

Theta parte directamente de SANE (2024), que introdujo hiperrepresentaciones secuenciales de tokens de pesos, y de Falk et al. (2025, HuggingSANE), que entrenó codificadores de pesos con modelos heterogéneos de Hugging Face, escalando el enfoque a 50.000 modelos multidominio, 3B de parámetros, un espacio latente variacional y condicionamiento textual. [1][5][6]

## Frases citables

- Weight Space Labs publicó Theta-200M, Theta-1B y Theta-3B bajo la MIT License el 8 de diciembre de 2026 a través de GitHub y Hugging Face. [1][2][3]
- Theta-3B se entrenó con 50.000 modelos seleccionados de Hugging Face que suman unos 170.000 millones de tokens de 256 pesos, elegidos entre más de 3,2 millones de repositorios. [1]
- Theta comprime tokens de pesos de 256 dimensiones en variables latentes gaussianas de 128 dimensiones (compresión 2x) mediante un autocodificador variacional transformador con incrustaciones posicionales aumentadas por lenguaje (LAPE). [1]
- En la evaluación de Weight Space Labs sobre seis clasificadores de visión (77,7% de precisión top-1 media original), Theta-3B alcanzó el 55,0% al decodificar y el 65,3% tras 10 pasos de refinamiento latente. [3][4]
- Theta-3B se entrenó durante 80.000 pasos con 170.000 millones de tokens de pesos en unos nueve días y medio en FP8 sobre un único nodo GPU 8xH100. [4]
- En las pruebas de optimización latente de Weight Space Labs, Theta-3B logró una aceleración media geométrica de 1,46x en pasos respecto a Adam en una CNN para CIFAR-10, un pequeño ViT y un Higgs MLP. [3]

## Cronología

- 2024-06-14: Schurholt, Mahoney y Borth envían el artículo de SANE a arXiv, introduciendo representaciones del espacio de pesos basadas en tokens secuenciales. [5]
- 2025-10-02: Falk et al. envían a arXiv un artículo posterior que demuestra el aprendizaje de representaciones en el espacio de pesos con modelos heterogéneos de repositorios públicos como Hugging Face. [6]
- 2026-12-08: Weight Space Labs publica los checkpoints y el código de Theta-200M, Theta-1B y Theta-3B bajo la MIT License en GitHub y Hugging Face. [1][2][3]
- 2026-12-09: Los cofundadores de Weight Space Labs, Damian Borth y Boris Knyazev, publican un resumen técnico en Nebius Science detallando el entrenamiento en FP8 de Theta y sus limitaciones abiertas. [4]

## Fuentes

1. Introducing Theta. Weight Space Labs. publicado 2026-12-08. https://weightspacelabs.ai/theta/ (consultado 2026-12-10; tier 3: official site)
2. GitHub - weightspacelabs/theta: Theta - a foundation model of neural networks. Weight Space Labs (GitHub). https://github.com/weightspacelabs/theta (consultado 2026-12-10; tier 3: official site)
3. weightspacelabs/theta-3B - Hugging Face. Weight Space Labs (Hugging Face). https://huggingface.co/weightspacelabs/theta-3B (consultado 2026-12-10; tier 3: official site)
4. Just Weight For It. Nebius Science (Damian Borth and Boris Knyazev). publicado 2026-12-09. https://nebius.science/stories/theta-foundation-model (consultado 2026-12-10; tier 3: official site)
5. [2406.09997] Towards Scalable and Versatile Weight Space Learning. arXiv (Schurholt, Mahoney, Borth). publicado 2024-06-14. https://arxiv.org/abs/2406.09997 (consultado 2026-12-10; tier 2: academic or news)
6. [2510.02096] Learning Model Representations Using Publicly Available Model Hubs. arXiv (Falk et al.). publicado 2025-10-02. https://arxiv.org/abs/2510.02096 (consultado 2026-12-10; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Theta (Weight Space Labs)." Versión addb1594, 2026-12-10. https://mimirwiki.com/es/wiki/weight-space-labs-theta
---

Canonical page: [https://mimirwiki.com/es/wiki/weight-space-labs-theta](https://mimirwiki.com/es/wiki/weight-space-labs-theta)
