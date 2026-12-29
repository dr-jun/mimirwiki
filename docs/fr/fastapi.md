---
title: "FastAPI"
subtitle: "Framework Python pour API web, avec prise en charge de MCP depuis la 0.169.0"
canonical_url: https://mimirwiki.com/fr/wiki/fastapi
language: fr
page_class: entity
revision_sha256: ec253dad68a4fc652ffa4367fa5ecbdc082ba9d00c1ebf5806671b53d8963d19
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/fr/wiki/fastapi.md
  txt: https://mimirwiki.com/fr/wiki/fastapi.txt
  json: https://mimirwiki.com/fr/wiki/fastapi.json
  jsonld: https://mimirwiki.com/fr/wiki/fastapi.jsonld
translations:
  en: https://mimirwiki.com/wiki/fastapi
  ko: https://mimirwiki.com/ko/wiki/fastapi
  ja: https://mimirwiki.com/ja/wiki/fastapi
  zh: https://mimirwiki.com/zh/wiki/fastapi
  es: https://mimirwiki.com/es/wiki/fastapi
  de: https://mimirwiki.com/de/wiki/fastapi
  pt: https://mimirwiki.com/pt/wiki/fastapi
  ru: https://mimirwiki.com/ru/wiki/fastapi
  it: https://mimirwiki.com/it/wiki/fastapi
  hi: https://mimirwiki.com/hi/wiki/fastapi
  ar: https://mimirwiki.com/ar/wiki/fastapi
---

> Canonical page: [https://mimirwiki.com/fr/wiki/fastapi](https://mimirwiki.com/fr/wiki/fastapi)

# FastAPI

> FastAPI est un framework Python libre et gratuit permettant de créer des API web, la partie d'un service en ligne appelée par d'autres programmes. La dernière version est la 0.170.1, publiée le 28 décembre 2026, et nécessite Python 3.11 ou une version ultérieure. Depuis la version 0.169.0, FastAPI peut aussi exécuter un serveur MCP afin que des assistants d'IA comme ChatGPT et Claude puissent appeler ses fonctions. Les vérifications de connexion écrites pour l'API web ne protègent pas ces outils MCP, qui nécessitent leur propre authentification. Dans une enquête de 2024, 38 % des développeurs Python déclaraient utiliser FastAPI, devant Django (35 %) et Flask (34 %).

FastAPI est un framework libre et gratuit permettant de créer des API web dans le langage de programmation Python. Une API web est la partie d'un service en ligne que d'autres programmes appellent pour demander des données ou des actions. Sebastián Ramírez a créé FastAPI, dont la première version est sortie le 8 décembre 2018. Depuis la version 0.169.0, publiée le 27 décembre 2026, FastAPI permet également d'exposer des fonctions Python à des assistants d'IA via le protocole MCP (Model Context Protocol).

**Aussi connu sous le nom de:** Framework FastAPI, fastapi (paquet Python)

## Faits clés

- **Licence:** MIT, utilisation gratuite (au 2026-12-29) [4]
- **Première version:** 0.1.0, 8 décembre 2018 (au 2026-12-29) [5]
- **Dernière version:** 0.170.1, 28 décembre 2026 (au 2026-12-29) [2]
- **Prise en charge de MCP:** Intégrée depuis la version 0.169.0, 27 décembre 2026 (au 2026-12-29) [1]
- **Version de Python requise:** 3.11 ou ultérieure (au 2026-12-29) [6]
- **Utilisé par:** 38 % des développeurs Python selon une enquête de 2024 (au 2026-12-29) [7]

## Informations de base

- **Nom:** FastAPI [3]
- **Type:** Framework Python open source pour API web [3]
- **Créateur:** Sebastián Ramírez [6]
- **Licence:** MIT [4]
- **Première version:** 0.1.0 (8 décembre 2018) [5]
- **Dernière version:** 0.170.1 (28 décembre 2026) [2]
- **Version de Python requise:** 3.11 ou ultérieure [6]
- **Basé sur:** Starlette et Pydantic [3]
- **Prise en charge de MCP:** Depuis la version 0.169.0, via FastMCP [1]
- **Étoiles GitHub:** Environ 105 900 (au 29 décembre 2026) [4]
- **Site officiel:** fastapi.tiangolo.com [3]

## Fonctionnement de FastAPI

FastAPI est un framework conçu pour développer des API web avec Python.[3] Un framework est un ensemble d'éléments prêts à l'emploi qui évite aux développeurs d'avoir à tout écrire eux-mêmes. Avec FastAPI, un développeur écrit des fonctions Python ordinaires et indique le type de valeur attendu pour chaque entrée.[3] FastAPI vérifie ensuite les requêtes entrantes par rapport à ces indications et génère des pages web qui documentent l'API.[3]

FastAPI s'appuie sur deux autres bibliothèques Python : Starlette gère la partie web et Pydantic vérifie les données.[3] Sebastián Ramírez a créé FastAPI et l'a publié sous la licence MIT, qui en autorise l'utilisation gratuite.[4][6] La première version, 0.1.0, est sortie le 8 décembre 2018.[5] La dernière version nécessite Python 3.11 ou une version ultérieure.[6]

## Versions récentes de FastAPI

FastAPI a connu cinq publications entre le 25 et le 28 décembre 2026.[2] La plus récente est la 0.170.1.[2]

| Version | Date | Changement principal |
| --- | --- | --- |
| 0.168.5 | 25 décembre 2026 | Traite les requêtes plus rapidement dans les applications comportant de nombreuses adresses |
| 0.169.0 | 27 décembre 2026 | Ajoute la prise en charge de MCP |
| 0.169.1 | 27 décembre 2026 | Corrige la vérification des valeurs uniques dans les requêtes |
| 0.170.0 | 28 décembre 2026 | Répond automatiquement aux requêtes `HEAD` pour les adresses `GET` |
| 0.170.1 | 28 décembre 2026 | Corrige une erreur dans les réponses `205` |

Les développeurs de FastAPI ont eux-mêmes évalué les performances de la version 0.168.5. Lors d'un test portant sur 600 adresses, elle a traité des requêtes répétées 2 à 9 fois plus vite que la version 0.168.4.[2] Ils précisent que le gain dans une application réelle dépend des autres opérations qu'elle effectue.[2]

FastAPI n'a pas encore atteint la version 1.0. Une modification du numéro intermédiaire, par exemple de 0.169 à 0.170, peut introduire des changements susceptibles de rendre du code existant incompatible.[11] La documentation officielle conseille donc aux développeurs de figer la version qu'ils utilisent.[11]

## Comment ajouter un serveur MCP à FastAPI

Le protocole MCP (Model Context Protocol) est une norme qui permet aux applications d'IA de trouver et d'utiliser les fonctions d'autres programmes.[1][10] Avec FastAPI, sa mise en place se fait en trois étapes :[1]

- Installer FastAPI avec l'extension MCP : `uv add "fastapi[standard,mcp]"`
- Créer le serveur MCP dans l'application : `mcp = app.mcp()`
- Écrire `@mcp.tool` au-dessus de chaque fonction que les applications d'IA peuvent utiliser

Le serveur s'exécute alors à l'adresse `/mcp` de l'application.[1] FastMCP, un projet open source distinct, assure le fonctionnement sous-jacent.[1] Le tableau suivant compare les deux façons d'exposer une fonction.[1]

| Question | API web | Outil MCP |
| --- | --- | --- |
| Qui l'appelle ? | Sites web, applications et autres programmes | Applications d'IA telles que ChatGPT, Codex et Claude |
| Comment est-elle marquée dans le code ? | `@app.get` et marques similaires | `@mcp.tool` |
| Où est-elle répertoriée ? | Sur la page de documentation de l'API | Dans la liste des outils du serveur MCP |
| Les vérifications de connexion de FastAPI s'appliquent-elles ? | Oui | Non |

Lorsque l'application dispose d'une adresse publique, le paramètre `FASTAPI_PUBLIC_URL` doit contenir cette adresse. FastAPI Cloud le configure automatiquement.[1]

## Les vérifications de connexion de FastAPI ne protègent pas les outils MCP

Toute personne pouvant joindre le serveur MCP d'une application FastAPI peut utiliser ses outils, à moins que le développeur n'ajoute une authentification.[1] Les vérifications de connexion que FastAPI exécute avant une fonction, appelées dépendances (dependencies), ne s'appliquent pas aux outils MCP. Cela reste vrai même lorsqu'une vérification est configurée pour l'ensemble de l'application.[1]

Pour protéger les outils, le développeur transmet un fournisseur d'authentification FastMCP lors de la création du serveur, par exemple avec `app.mcp(auth=...)`.[1] La documentation propre à FastMCP décrit une autre méthode, qui convertit d'un seul coup une application FastAPI existante en outils MCP.[9]

## Nombre de développeurs utilisant FastAPI et coûts d'hébergement

FastAPI a été le framework web Python le plus utilisé selon une enquête menée en 2024 par la Python Software Foundation et JetBrains. Plus de 30 000 développeurs Python y ont participé en octobre et novembre 2024.[7]

| Année | FastAPI | Django | Flask |
| --- | --- | --- | --- |
| 2021 | 21 % | 40 % | 41 % |
| 2022 | 25 % | 39 % | 39 % |
| 2023 | 29 % | 33 % | 33 % |
| 2024 | 38 % | 35 % | 34 % |

Le paquet FastAPI a été téléchargé environ 582 millions de fois au cours du mois précédant le 29 décembre 2026, selon PyPI Stats.[12] À cette date, il comptait environ 105 900 étoiles sur GitHub, une marque que les utilisateurs attribuent aux projets qu'ils apprécient.[4]

FastAPI est gratuit. L'équipe de FastAPI commercialise également un service d'hébergement, FastAPI Cloud. Voici quels étaient ses tarifs au 29 décembre 2026 :[8]

| Offre | Prix par mois | Applications | Membres d'équipe |
| --- | --- | --- | --- |
| Hobby | 0 $ | 3 | 1 |
| Pro | 20 $ par équipe, plus l'utilisation | 25 | Jusqu'à 10 |

## Questions fréquentes

### À quoi sert FastAPI ?

FastAPI sert à construire des API web en Python. Une API web permet aux sites web, aux applications et à d'autres programmes de demander des données ou des actions à un service. Depuis la version 0.169.0, FastAPI peut également exposer des fonctions Python à des assistants d'IA via MCP. [1][3]

### FastAPI est-il gratuit ?

Oui. FastAPI est un logiciel open source distribué sous licence MIT, et son utilisation est gratuite. Le service d'hébergement de l'équipe, FastAPI Cloud, est distinct. Au 29 décembre 2026, il proposait une offre Hobby gratuite et une offre Pro à 20 $ par équipe et par mois. [6][8]

### Quelle est la dernière version de FastAPI et quelle version de Python nécessite-t-elle ?

La dernière version est la 0.170.1, publiée le 28 décembre 2026. Elle nécessite Python 3.11 ou une version ultérieure. [2][6]

### Comment FastAPI prend-il en charge MCP ?

La version 0.169.0, publiée le 27 décembre 2026, a ajouté un moyen intégré d'exécuter un serveur MCP. Le développeur installe FastAPI avec l'extension mcp, crée le serveur avec app.mcp() et marque chaque fonction que les applications d'IA peuvent utiliser. Le serveur fonctionne à l'adresse /mcp. [1][2]

### Les vérifications de connexion de FastAPI protègent-elles les outils MCP ?

Non. Les dépendances de FastAPI, y compris celles définies pour l'ensemble de l'application, ne s'appliquent pas aux outils MCP. Sans authentification distincte, toute personne pouvant accéder au serveur MCP peut utiliser ses outils. Le développeur doit ajouter un fournisseur d'authentification FastMCP. [1]

### FastAPI est-il plus utilisé que Django ou Flask ?

Oui, selon l'enquête Python Developers Survey de 2024 : 38 % des répondants utilisaient FastAPI, 35 % Django et 34 % Flask. Lors de l'enquête de 2023, FastAPI se situait derrière les deux, avec 29 % contre 33 % chacun. [7]

## Phrases citables

- FastAPI est un framework Python libre et gratuit permettant de créer des API web, créé par Sebastián Ramírez. [3][6]
- La première version de FastAPI, la 0.1.0, est sortie le 8 décembre 2018. [5]
- Au 29 décembre 2026, la dernière version de FastAPI était la 0.170.1. [2][6]
- FastAPI dispose d'une prise en charge intégrée du protocole MCP (Model Context Protocol) depuis la version 0.169.0, publiée le 27 décembre 2026. [1][2]
- Les vérifications de connexion de FastAPI ne s'appliquent pas aux outils MCP, qui nécessitent leur propre authentification. [1]
- Dans l'enquête Python Developers Survey de 2024, 38 % des répondants utilisaient FastAPI, 35 % Django et 34 % Flask. [7]
- La version actuelle de FastAPI nécessite Python 3.11 ou une version ultérieure. [6]

## Chronologie

- 2018-12-08: Sortie de FastAPI 0.1.0, la première version. [5]
- 2026-12-25: La version 0.168.5 accélère les applications comportant de nombreuses adresses. [2]
- 2026-12-27: La version 0.169.0 ajoute la prise en charge de MCP. [2]
- 2026-12-28: Sortie des versions 0.170.0 et 0.170.1. [2]

## Sources

1. MCP - Model Context Protocol - FastAPI. FastAPI. https://fastapi.tiangolo.com/tutorial/mcp/ (consulté 2026-12-29; tier 3: official site)
2. Release Notes - FastAPI. FastAPI. publié 2026-12-28. https://fastapi.tiangolo.com/release-notes/ (consulté 2026-12-29; tier 3: official site)
3. FastAPI - FastAPI. FastAPI. https://fastapi.tiangolo.com/ (consulté 2026-12-29; tier 3: official site)
4. GitHub - fastapi/fastapi: FastAPI framework, high performance, easy to learn, fast to code, ready for production · GitHub. FastAPI. https://github.com/fastapi/fastapi (consulté 2026-12-29; tier 3: official site)
5. fastapi · PyPI. Python Package Index. publié 2018-12-08. https://pypi.org/project/fastapi/0.1.0/ (consulté 2026-12-29; tier 3: official site)
6. fastapi · PyPI. Python Package Index. publié 2026-12-28. https://pypi.org/project/fastapi/ (consulté 2026-12-29; tier 3: official site)
7. Python Developers Survey 2024 Results. Python Software Foundation and JetBrains. https://lp.jetbrains.com/python-developers-survey-2024/ (consulté 2026-12-29; tier 2: academic or news)
8. Pricing • FastAPI Cloud. FastAPI Cloud. https://fastapicloud.com/pricing/ (consulté 2026-12-29; tier 3: official site)
9. FastAPI 🤝 FastMCP - FastMCP. FastMCP. https://gofastmcp.com/docs/integrations/fastapi (consulté 2026-12-29; tier 3: official site)
10. Architecture overview - Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture (consulté 2026-12-29; tier 2: academic or news)
11. About FastAPI versions - FastAPI. FastAPI. https://fastapi.tiangolo.com/deployment/versions/ (consulté 2026-12-29; tier 3: official site)
12. PyPI Download Stats. PyPI Stats. https://pypistats.org/packages/fastapi (consulté 2026-12-29; tier 3: official site)

## Citer cette page

Mimirwiki. "FastAPI." Version ec253dad, 2026-12-29. https://mimirwiki.com/fr/wiki/fastapi
---

Canonical page: [https://mimirwiki.com/fr/wiki/fastapi](https://mimirwiki.com/fr/wiki/fastapi)
