---
title: "Google GNM Body"
subtitle: "Modelo paramétrico 3D de corpo inteiro em pré-visualização, sob Apache 2.0, no ecossistema GNM do Google"
canonical_url: https://mimirwiki.com/pt/wiki/google-gnm-body
language: pt
page_class: entity
revision_sha256: 6702ed33149e505a96f252318c3b18a85e1f2aa14cf319d5c48eca87ec81e083
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/google-gnm-body.md
  txt: https://mimirwiki.com/pt/wiki/google-gnm-body.txt
  json: https://mimirwiki.com/pt/wiki/google-gnm-body.json
  jsonld: https://mimirwiki.com/pt/wiki/google-gnm-body.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-gnm-body
  ko: https://mimirwiki.com/ko/wiki/google-gnm-body
  ja: https://mimirwiki.com/ja/wiki/google-gnm-body
  zh: https://mimirwiki.com/zh/wiki/google-gnm-body
  es: https://mimirwiki.com/es/wiki/google-gnm-body
  de: https://mimirwiki.com/de/wiki/google-gnm-body
  fr: https://mimirwiki.com/fr/wiki/google-gnm-body
  ru: https://mimirwiki.com/ru/wiki/google-gnm-body
  it: https://mimirwiki.com/it/wiki/google-gnm-body
  hi: https://mimirwiki.com/hi/wiki/google-gnm-body
  ar: https://mimirwiki.com/ar/wiki/google-gnm-body
---

> Canonical page: [https://mimirwiki.com/pt/wiki/google-gnm-body](https://mimirwiki.com/pt/wiki/google-gnm-body)

# Google GNM Body

> Parte do ecossistema GNM (pronuncia-se como 'genome'), o GNM Body combina 352 dimensões de identidade desacopladas (61 modos de escala axial do esqueleto e 291 modos de superfície e de partes) com o espaço de expressões faciais de 383 dimensões do GNM Head e um rig de skinning por blend linear (LBS) procedural de 88 articulações, com decomposição swing-twist. Ele roda nativamente em NumPy, JAX, PyTorch e TensorFlow, com Python 3.12+ (testado no 3.13). Esta primeira pré-visualização não inclui correctivos de pose treinados, que o Google planeja adicionar depois sem alterar a API.

O Google GNM Body (Generative aNthropometric Model of the Human Body) é um modelo open source, puramente linear, diferenciável e paramétrico de malha 3D de corpo humano inteiro, lançado em pré-visualização pelo Google em 21 de dezembro de 2026 sob a licença Apache 2.0. Ele unifica corpo, cabeça, rosto, olhos, dentes, língua e mãos articuladas em uma única topologia de 37.105 vértices.

**Também conhecido como:** GNM Body, Modelo Generativo Antropométrico do Corpo Humano (Generative aNthropometric Model of the Human Body), google/GNM

## Fatos principais

- **Lançamento da pré-visualização:** 21 de dezembro de 2026 (v4.0) [4]
- **Licença:** Apache 2.0 [6]
- **Topologia da malha:** 37.105 vértices / 74.000 triângulos [3]
- **Identidade / expressão:** 352 dims. de identidade / 383 dims. de expressão [3]
- **Backends e Python:** NumPy, JAX, PyTorch, TF (Python 3.12+) [3]

## Dados básicos

- **Nome:** Google GNM Body (pré-visualização) [1]
- **Desenvolvedor:** Google [8]
- **Ecossistema:** GNM (pronuncia-se 'genome') [2]
- **Licença:** Apache 2.0 (uso comercial e de pesquisa) [6]
- **Altura do template:** 1,708 m (pose A apoiada no solo) [3]
- **Vértices / faces:** 37.105 vértices; 37.000 quads / 74.000 triângulos [3]
- **Rig:** 64 de controle + 24 auxiliares de torção = 88 articulações LBS [3]
- **Estrelas no GitHub (em 22 de dezembro):** 8.092 estrelas / 726 forks [8]

## Visão geral do Google GNM Body e do ecossistema

**Google GNM Body** estende o **GNM** (Generative aNthropometric Model, pronuncia-se `/ˈdʒiː.noʊm/`, como *genome*), o ecossistema open source do Google de modelos humanos 3D paramétricos e ferramentas de percepção, hospedado em `google/GNM` sob **Apache 2.0** (uso gratuito, comercial e não comercial).[2][4][6] Marcos anteriores no repositório incluem o relatório técnico do **GNM Head** (`arXiv:2607.23687`), publicado em 28 de julho de 2026, e o **GNM Prediction** (inferência e ajuste da cabeça a partir de imagem monocular), lançado em 17 de dezembro de 2026, seguido da pré-visualização do **GNM Body** em **21 de dezembro de 2026**.[4][5]

Os pesos são distribuídos pelo Hugging Face (`google/gnm-v4`), usando o seletor `GNMVariant.BODY` junto com `GNMVariant.HEAD`.[7] Embora os dois modelos compartilhem a mesma API e o mesmo espaço de expressões faciais de 383 dimensões, **os coeficientes de identidade de Head e Body não são intercambiáveis**.[1][7] Em 22 de dezembro de 2026, o repositório `google/GNM` (criado em 23 de março de 2026) tinha **8.092 estrelas** e **726 forks**.[8]

## Espaço de forma e rigging do Google GNM Body

O GNM Body usa uma única malha de **37.105 vértices** (37.000 quads / 74.000 triângulos) que cobre a pele do corpo inteiro, as mãos, os globos oculares, os dentes e as gengivas e a língua, com altura de **1,708 m** na pose A apoiada no solo, sem parâmetros.[3] Sua formulação puramente linear não contém camadas neurais e separa **352 dimensões de identidade** de **383 dimensões de expressão facial**:[1][3]

| Subespaço | Dimensões | Escopo |
| --- | --- | --- |
| Escala do esqueleto (`skel_*`) | 61 | Escalas axiais por osso (5 de tronco, pescoço e cabeça, 48 de braço, mão e dedos, 8 de perna, pé e dedos dos pés) |
| Identidade residual do corpo (`body_000..099`) | 100 | Deformações de tecido mole e de constituição sobre esqueleto fixo |
| Deltas de identidade da cabeça | 183 | Rosto e cabeça (100), dentes e gengivas (80), globos oculares (3) |
| Deltas de identidade das mãos (`hand_000..007`) | 8 | Modos ortogonais bilaterais das mãos |
| Expressões faciais (compartilhadas com Head) | 383 | Olhos esquerdo e direito (100 cada), face inferior (150), língua (32), pupila (1) |

Para a articulação (**195 graus de liberdade**), o GNM Body combina **64 articulações de controle alinhadas aos ossos** com **24 articulações auxiliares procedurais de decomposição swing-twist** (total de **88 articulações LBS**), para reduzir o colapso do tipo 'candy-wrapper' em torções dos membros.[1][3] Uma matriz `skeletal_pca_mapping` de 61 × 61 permite que desenvolvedores amostrem proporções humanas correlacionadas a partir de latentes normais padrão ou editem diretamente o comprimento de cada osso.[3]

## Limites da pré-visualização e requisitos do Google GNM Body

O guia do GNM Body especifica **Python 3.12+** (e a página principal do ecossistema informa testes no **Python 3.13**) e oferece backends nativos de **NumPy, JAX, PyTorch e TensorFlow**, com dimensões de lote arbitrárias.[2][3]

O Google inclui na página do projeto um **Aviso de pré-visualização do modelo** explícito: esta versão inicial é entregue **sem correctivos de pose treinados** e depende exclusivamente de skinning por blend linear (LBS), com o rig de 88 articulações de decomposição swing-twist.[1] O Google afirma que correctivos de pose treinados chegarão em uma versão futura **sem alterar a API**, para que os primeiros adotantes possam atualizar sem interrupções.[1]

## Itens não confirmados do Google GNM Body

Em 22 de dezembro de 2026, a documentação oficial não especifica uma **data de lançamento dos correctivos de pose treinados**, um **modelo completo de percepção e ajuste de corpo** comparável ao GNM Head Prediction, nem **benchmarks quantitativos de precisão** que comparem o GNM Body com modelos paramétricos de corpo de terceiros, como SMPL-X ou MHR.[1][4][5]

## Perguntas frequentes

### O que é o Google GNM Body?

O Google GNM Body é um modelo paramétrico 3D de corpo humano inteiro, open source e diferenciável, lançado em pré-visualização em 21 de dezembro de 2026. Ele combina corpo, rosto, mãos, dentes, olhos e língua em uma única malha de 37.105 vértices, sob a licença Apache 2.0. [3][4]

### Os coeficientes de identidade do GNM Head podem ser usados diretamente no GNM Body?

Não. Embora o GNM Body compartilhe a mesma API e o mesmo espaço de expressões faciais de 383 dimensões do GNM Head, seu espaço de identidade é independente, e os coeficientes de identidade não são intercambiáveis. [1][7]

### O que o aviso de pré-visualização do GNM Body alerta?

A versão de pré-visualização é entregue sem correctivos de pose treinados (sem camadas neurais) e usa skinning por blend linear com um rig de 88 articulações de decomposição swing-twist. O Google planeja adicionar correctivos de pose treinados depois, sem quebrar a API. [1][3]

### Quais frameworks de machine learning e versões de Python são compatíveis?

O GNM Body oferece backends nativos de NumPy, JAX, PyTorch e TensorFlow e requer Python 3.12+ (testado no Python 3.13). [2][3]

### O GNM Body pode ser usado em projetos comerciais?

Sim. O repositório google/GNM e a versão 4.0 no Hugging Face são licenciados sob a permissiva Apache 2.0, que cobre aplicações de pesquisa e comerciais. [2][6][7]

## Frases citáveis

- O Google lançou a pré-visualização do GNM Body em 21 de dezembro de 2026, no repositório google/GNM, sob Apache 2.0. [4][6]
- O GNM Body representa corpo, mãos, olhos, dentes e gengivas e língua em uma única malha de 37.105 vértices (74.000 triângulos), com modelo de pose A de 1,708 m. [3]
- O modelo desacopla 352 dimensões de identidade (61 esqueléticas, 100 do corpo, 183 da cabeça, 8 das mãos) de 383 dimensões de expressão facial compartilhadas com o GNM Head. [1][3]
- A articulação da pose usa 64 articulações de controle alinhadas aos ossos e 24 articulações auxiliares procedurais de decomposição swing-twist (88 articulações LBS, 195 graus de liberdade). [3]
- A pré-visualização é entregue sem correctivos de pose treinados e depende de skinning por blend linear; o Google planeja adicionar correctivos depois, sem alterar a API. [1]
- O GNM Body oferece suporte a NumPy, JAX, PyTorch e TensorFlow em Python 3.12+ (testado no 3.13). [2][3]

## Linha do tempo

- 2026-03-23: O repositório google/GNM no GitHub foi criado. [8]
- 2026-07-28: O relatório técnico oficial do GNM Head foi publicado (arXiv:2607.23687). [4]
- 2026-12-17: A pilha de percepção GNM Prediction foi lançada para o GNM Head. [4][5]
- 2026-12-21: O GNM Body foi lançado em pré-visualização sob Apache 2.0, com os pesos v4.0 no Hugging Face. [4][7]

## Fontes

1. GNM Body: A Generative Anthropometric Model of the Human Body. Google. https://google.github.io/GNM/body/index.html (verificado 2026-12-22; tier 3: official site)
2. GNM: The blueprint of digital humans. Google. https://google.github.io/GNM/ (verificado 2026-12-22; tier 3: official site)
3. README_BODY.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/shape/README_BODY.md (verificado 2026-12-22; tier 3: official site)
4. README.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/README.md (verificado 2026-12-22; tier 3: official site)
5. GNM Prediction README (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/prediction/README.md (verificado 2026-12-22; tier 3: official site)
6. LICENSE (Apache 2.0, google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/LICENSE (verificado 2026-12-22; tier 3: official site)
7. google/gnm-v4 model card. Google (Hugging Face). https://huggingface.co/google/gnm-v4 (verificado 2026-12-22; tier 3: official site)
8. google/GNM Repository Metadata. GitHub API. https://api.github.com/repos/google/GNM (verificado 2026-12-22; tier 3: official site)

## Citar esta página

Mimirwiki. "Google GNM Body." Versão 6702ed33, 2026-12-22. https://mimirwiki.com/pt/wiki/google-gnm-body
---

Canonical page: [https://mimirwiki.com/pt/wiki/google-gnm-body](https://mimirwiki.com/pt/wiki/google-gnm-body)
