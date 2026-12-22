---
title: "Google GNM Body"
subtitle: "Apache 2.0 preview 3D parametric full-body human model in Google's GNM ecosystem"
canonical_url: https://mimirwiki.com/wiki/google-gnm-body
language: en
page_class: entity
revision_sha256: fa679a665d1ae93cecc312f0bea6f0971d4058db7904ad5463ed6f0bbe336c2f
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/google-gnm-body.md
  txt: https://mimirwiki.com/wiki/google-gnm-body.txt
  json: https://mimirwiki.com/wiki/google-gnm-body.json
  jsonld: https://mimirwiki.com/wiki/google-gnm-body.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/google-gnm-body
  ja: https://mimirwiki.com/ja/wiki/google-gnm-body
  zh: https://mimirwiki.com/zh/wiki/google-gnm-body
  es: https://mimirwiki.com/es/wiki/google-gnm-body
  de: https://mimirwiki.com/de/wiki/google-gnm-body
  fr: https://mimirwiki.com/fr/wiki/google-gnm-body
  pt: https://mimirwiki.com/pt/wiki/google-gnm-body
  ru: https://mimirwiki.com/ru/wiki/google-gnm-body
  it: https://mimirwiki.com/it/wiki/google-gnm-body
  hi: https://mimirwiki.com/hi/wiki/google-gnm-body
  ar: https://mimirwiki.com/ar/wiki/google-gnm-body
---

> Canonical page: [https://mimirwiki.com/wiki/google-gnm-body](https://mimirwiki.com/wiki/google-gnm-body)

# Google GNM Body

> Part of the GNM ecosystem (pronounced like 'genome'), GNM Body pairs 352 decoupled identity dimensions (61 skeletal axial scale modes plus 291 surface and part modes) with GNM Head's 383-dimensional facial expression space and an 88-joint procedural swing-twist linear blend skinning (LBS) rig. It runs natively on NumPy, JAX, PyTorch, and TensorFlow with Python 3.12+ (tested on 3.13). This initial preview ships without trained pose correctives, which Google plans to add later without changing the API.

Google GNM Body (Generative aNthropometric Model of the Human Body) is an open-source, purely linear, differentiable 3D parametric full-body human mesh model released in preview by Google on December 21, 2026 under the Apache 2.0 license. It unifies body, head, face, eyes, teeth, tongue, and articulated hands in a single 37,105-vertex topology.

**Also known as:** GNM Body, Generative aNthropometric Model of the Human Body, google/GNM

## Key facts

- **Preview release:** December 21, 2026 (v4.0) [4]
- **License:** Apache 2.0 [6]
- **Mesh topology:** 37,105 vertices / 74,000 triangles [3]
- **Identity / expr.:** 352 identity dims / 383 expression dims [3]
- **Backends & Python:** NumPy, JAX, PyTorch, TF (Python 3.12+) [3]

## Basic facts

- **Name:** Google GNM Body (preview) [1]
- **Developer:** Google [8]
- **Ecosystem:** GNM (pronounced 'genome') [2]
- **License:** Apache 2.0 (commercial & research) [6]
- **Template height:** 1.708 m (ground-planted A-pose) [3]
- **Vertices / faces:** 37,105 verts; 37,000 quads / 74,000 tris [3]
- **Rig:** 64 control + 24 twist helper = 88 LBS joints [3]
- **GitHub stars (as of Dec 22):** 8,092 stars / 726 forks [8]

## Google GNM Body overview and ecosystem

**Google GNM Body** extends **GNM** (Generative aNthropometric Model, pronounced `/ˈdʒiː.noʊm/` like *genome*), Google's open-source ecosystem of parametric 3D human models and perception tools hosted at `google/GNM` under **Apache 2.0** (free for commercial and non-commercial use).[2][4][6] Earlier milestones in the repository include the **GNM Head** technical report (`arXiv:2607.23687`) on July 28, 2026, and **GNM Prediction** (monocular head inference and fitting) on December 17, 2026, followed by the **GNM Body** preview on **December 21, 2026**.[4][5]

Weights are distributed via Hugging Face (`google/gnm-v4`) using the `GNMVariant.BODY` selector alongside `GNMVariant.HEAD`.[7] While both models share the same API and 383-dimensional facial expression space, **Head and Body identity coefficients are not interchangeable**.[1][7] As of December 22, 2026, the `google/GNM` repository (created March 23, 2026) listed **8,092 stars** and **726 forks**.[8]

## Google GNM Body shape space and rigging

GNM Body uses a single **37,105-vertex** mesh (37,000 quads / 74,000 triangles) covering full-body skin, hands, eyeballs, teeth/gums, and tongue, with a zero-parameter ground-planted A-pose height of **1.708 m**.[3] Its purely linear formulation contains zero neural layers and separates **352 identity dimensions** from **383 facial expression dimensions**:[1][3]

| Subspace | Dimensions | Scope |
| --- | --- | --- |
| Skeleton scale (`skel_*`) | 61 | Per-bone axial scales (5 torso/neck/head, 48 arm/hand/finger, 8 leg/foot/toe) |
| Residual body identity (`body_000..099`) | 100 | Soft-tissue and build deformations on fixed skeleton |
| Head identity deltas | 183 | Face/head (100), teeth & gums (80), eyeballs (3) |
| Hand identity deltas (`hand_000..007`) | 8 | Bilateral orthogonal hand modes |
| Facial expressions (shared w/ Head) | 383 | Left/right eyes (100 each), lower face (150), tongue (32), pupil (1) |

For articulation (**195 DoFs**), GNM Body pairs **64 bone-aligned control joints** with **24 procedural swing-twist helper joints** (total **88 LBS joints**) to reduce candy-wrapper collapse at limb twists.[1][3] A 61 × 61 `skeletal_pca_mapping` matrix lets developers sample correlated human proportions from standard normal latents or edit individual bone lengths directly.[3]

## Google GNM Body preview limits and setup

The GNM Body guide specifies **Python 3.12+** (with the main ecosystem page noting testing on **Python 3.13**) and provides native **NumPy, JAX, PyTorch, and TensorFlow** backends with arbitrary batch dimensions.[2][3]

Google includes an explicit **Model Preview Disclaimer** on the project page: this initial release ships **without trained pose correctives** and relies solely on linear blend skinning (LBS) with the 88-joint swing-twist rig.[1] Google states trained pose correctives will arrive in a future release **without changing the API**, allowing early adopters to upgrade seamlessly.[1]

## Google GNM Body unconfirmed items

As of December 22, 2026, official documentation does not specify a **release date for trained pose correctives**, a **full-body perception/fitting model** comparable to GNM Head Prediction, or **quantitative accuracy benchmarks** comparing GNM Body against third-party parametric body models such as SMPL-X or MHR.[1][4][5]

## Frequently asked questions

### What is Google GNM Body?

Google GNM Body is an open-source, differentiable 3D parametric full-body human model released in preview on December 21, 2026, combining body, face, hands, teeth, eyes, and tongue in a single 37,105-vertex mesh under the Apache 2.0 license. [3][4]

### Can GNM Head identity coefficients be used directly in GNM Body?

No. While GNM Body shares the same API and 383-dimensional facial expression space as GNM Head, its identity space is independent and identity coefficients are not interchangeable. [1][7]

### What does the GNM Body preview disclaimer warn about?

The preview ships without trained pose correctives (zero neural layers) and uses linear blend skinning with an 88-joint swing-twist rig. Google plans to add trained pose correctives later without breaking the API. [1][3]

### Which machine learning frameworks and Python versions are supported?

GNM Body provides native NumPy, JAX, PyTorch, and TensorFlow backends and requires Python 3.12+ (tested on Python 3.13). [2][3]

### Is GNM Body allowed for commercial projects?

Yes. The google/GNM repository and Hugging Face v4.0 release are licensed under the permissive Apache 2.0 license, covering both research and commercial applications. [2][6][7]

## Quotable sentences

- Google released the GNM Body preview on December 21, 2026, inside the Apache 2.0 google/GNM repository. [4][6]
- GNM Body represents the full body, hands, eyes, teeth/gums, and tongue in a single 37,105-vertex (74,000-triangle) mesh with a 1.708 m A-pose template. [3]
- The model decouples 352 identity dimensions (61 skeletal, 100 body, 183 head, 8 hand) from 383 facial expression dimensions shared with GNM Head. [1][3]
- Pose articulation uses 64 bone-aligned control joints and 24 procedural swing-twist helper joints (88 LBS joints, 195 DoFs). [3]
- The preview ships without trained pose correctives and relies on linear blend skinning; Google plans to add pose correctives later without changing the API. [1]
- GNM Body supports NumPy, JAX, PyTorch, and TensorFlow on Python 3.12+ (tested on 3.13). [2][3]

## Timeline

- 2026-03-23: google/GNM GitHub repository created. [8]
- 2026-07-28: Official technical report for GNM Head released (arXiv:2607.23687). [4]
- 2026-12-17: GNM Prediction perception stack released for GNM Head. [4][5]
- 2026-12-21: GNM Body preview released under Apache 2.0 with v4.0 weights on Hugging Face. [4][7]

## Sources

1. GNM Body: A Generative Anthropometric Model of the Human Body. Google. https://google.github.io/GNM/body/index.html (checked 2026-12-22; tier 3: official site)
2. GNM: The blueprint of digital humans. Google. https://google.github.io/GNM/ (checked 2026-12-22; tier 3: official site)
3. README_BODY.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/shape/README_BODY.md (checked 2026-12-22; tier 3: official site)
4. README.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/README.md (checked 2026-12-22; tier 3: official site)
5. GNM Prediction README (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/prediction/README.md (checked 2026-12-22; tier 3: official site)
6. LICENSE (Apache 2.0, google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/LICENSE (checked 2026-12-22; tier 3: official site)
7. google/gnm-v4 model card. Google (Hugging Face). https://huggingface.co/google/gnm-v4 (checked 2026-12-22; tier 3: official site)
8. google/GNM Repository Metadata. GitHub API. https://api.github.com/repos/google/GNM (checked 2026-12-22; tier 3: official site)

## Cite this page

Mimirwiki. "Google GNM Body." Version fa679a66, 2026-12-22. https://mimirwiki.com/wiki/google-gnm-body
---

Canonical page: [https://mimirwiki.com/wiki/google-gnm-body](https://mimirwiki.com/wiki/google-gnm-body)
