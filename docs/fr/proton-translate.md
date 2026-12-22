---
title: "Proton Translate"
subtitle: "Traducteur web axé sur la confidentialité, propulsé par l'IA Lumo et couvrant 75 langues"
canonical_url: https://mimirwiki.com/fr/wiki/proton-translate
language: fr
page_class: entity
revision_sha256: 4897299bd1076b76d3be03c9a31bc3ce117ffe76eac008732d3c702f284b33d2
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/proton-translate.md
  txt: https://mimirwiki.com/fr/wiki/proton-translate.txt
  json: https://mimirwiki.com/fr/wiki/proton-translate.json
  jsonld: https://mimirwiki.com/fr/wiki/proton-translate.jsonld
translations:
  en: https://mimirwiki.com/wiki/proton-translate
  ko: https://mimirwiki.com/ko/wiki/proton-translate
  ja: https://mimirwiki.com/ja/wiki/proton-translate
  zh: https://mimirwiki.com/zh/wiki/proton-translate
  es: https://mimirwiki.com/es/wiki/proton-translate
  de: https://mimirwiki.com/de/wiki/proton-translate
  pt: https://mimirwiki.com/pt/wiki/proton-translate
  ru: https://mimirwiki.com/ru/wiki/proton-translate
  it: https://mimirwiki.com/it/wiki/proton-translate
  hi: https://mimirwiki.com/hi/wiki/proton-translate
  ar: https://mimirwiki.com/ar/wiki/proton-translate
---

> Canonical page: [https://mimirwiki.com/fr/wiki/proton-translate](https://mimirwiki.com/fr/wiki/proton-translate)

# Proton Translate

> Les utilisateurs gratuits sans compte peuvent traduire jusqu'à 2 000 caractères à la fois, les utilisateurs gratuits inscrits jusqu'à 5 000 et les utilisateurs payants de Proton jusqu'à 10 000. L'API coûte 5 crédits (5 $) par million de caractères, via le solde de crédits de l'API Lumo. Proton chiffre les données en transit, exécute Lumo en Suisse et en Europe, ne conserve aucun journal de requêtes côté serveur et n'utilise pas les contenus soumis pour entraîner ses modèles d'IA. Toutefois, les serveurs de Lumo doivent déchiffrer le contenu pour le traduire : le service n'est donc pas un chiffrement de bout en bout.

Proton Translate est un service web de traduction automatique lancé par Proton le 21 décembre 2026, propulsé par son assistant IA Lumo. Il prend en charge 75 langues pour le texte, la dictée vocale, les images et les documents (PDF, Word, PowerPoint), avec reconstruction de la mise en page dans le navigateur, ainsi qu'une API pour développeurs compatible avec Google Translate et DeepL.

**Aussi connu sous le nom de:** API Proton Translate, translate.proton.me

## Faits clés

- **Date de lancement:** 21 décembre 2026 (web uniquement) [1]
- **Moteur et langues:** IA Lumo ; 75 langues [1]
- **Limites de caractères:** 2 000 / 5 000 / 10 000 par requête [1]
- **Tarif de l'API:** 5 crédits (5 $) / 1 M de caractères [1]
- **Réserve sur le chiffrement:** Pas de chiffrement de bout en bout (le serveur déchiffre pour traduire) [5]

## Informations de base

- **Service:** Proton Translate [2]
- **Développeur:** Proton [1]
- **Date de lancement:** 21 décembre 2026 [1]
- **Plateforme:** Web (translate.proton.me) ; API [1]
- **Moteur d'IA:** Lumo (infrastructure suisse et européenne) [1]
- **Langues:** 75 langues [1]
- **Formats de documents:** Photos et images, PDF, Word, PowerPoint [1]
- **Compatibilité API:** Compatible avec les API Google Translate et DeepL [1]

## Présentation et fonctionnalités de Proton Translate

Lancé le **21 décembre 2026**, **Proton Translate** apporte la traduction automatique à **75 langues** sur le web, à l'adresse `translate.proton.me`, propulsé par l'assistant IA **Lumo** de Proton.[1][2][3][4] Outre le texte saisi ou collé (avec détection automatique de la langue), il prend en charge la **dictée vocale**, les images et les fichiers **PDF**, **Word** et **PowerPoint**, et affiche les documents traduits côte à côte avec leur mise en page d'origine.[1]

Les commandes comprennent le **mode prudent** (Careful mode, qui alloue du temps d'analyse Lumo supplémentaire aux textes complexes), des options de **style** (formulation naturelle ou littérale, niveau de formalité, préférences de genre et contexte de public personnalisé), ainsi qu'un suivi cohérent de la terminologie dans les documents longs.[1]

## Modèle de confidentialité de Proton Translate et réserve sur le chiffrement de bout en bout

Proton indique que le navigateur chiffre le texte ou les fichiers avant leur transmission, les envoie à l'**infrastructure Lumo en Suisse et en Europe**, régie par les lois suisses sur la protection de la vie privée, puis renvoie le résultat chiffré. La mise en page des documents est reconstruite **dans la mémoire du navigateur, sans écriture de fichiers sur le disque**.[1][6] Proton a également mis à jour sa politique de confidentialité le 21 décembre 2026, en ajoutant une référence dédiée à la politique de Proton Translate. Proton promet **aucun journal de requêtes côté serveur** et **aucun entraînement de modèles d'IA** sur les contenus soumis.[1][2][7]

Comme l'a souligné **Superpower Daily**, le serveur de **Lumo déchiffre toutefois l'entrée pour la traduire** avant de rechiffrer le résultat. Proton Translate **n'est donc pas un chiffrement de bout en bout** au sens strict, c'est-à-dire une cryptographie où le serveur n'a aucun accès aux données.[5]

## Niveaux d'utilisation et API pour développeurs de Proton Translate

Proton définit des limites de caractères par requête selon trois niveaux sur le web (assorties de limites anti-abus), ainsi qu'une API pour développeurs qui partage le **solde de crédits de l'API Lumo** :[1][3][4]

| Niveau / Accès | Limite ou prix | Remarques |
| --- | --- | --- |
| Sans compte (web) | Jusqu'à 2 000 caractères | Gratuit, inscription non requise |
| Compte Proton gratuit | Jusqu'à 5 000 caractères | Limites anti-abus applicables |
| Tout forfait Proton payant | Jusqu'à 10 000 caractères | Niveau de caractères le plus élevé sur le web |
| API pour développeurs | 5 crédits (5 $) / 1 M de caractères | Compatible avec Google Translate et DeepL |

Dans un **test à l'aveugle mené par Proton lui-même** sur **13 paires de langues** et **187 comparaisons directes** (notées de 1 à 5), les participants ont préféré les traductions de Proton Translate **plus de deux fois plus souvent** que celles de Google Translate.[1] Aucune application mobile dédiée n'est disponible au lancement, bien que Proton ait indiqué qu'il pourrait en développer si l'intérêt le justifie.[1]

## Points non confirmés concernant Proton Translate

Au 22 décembre 2026, les **évaluations indépendantes de la qualité de traduction** allant au-delà du test à l'aveugle de 187 comparaisons réalisé par Proton, les **limites exactes de débit par minute ou par jour** des mesures anti-abus, le **calendrier de sortie des applications mobiles** et les **rapports d'audit de sécurité indépendants** portant sur le chemin de déchiffrement des serveurs Lumo n'ont pas été publiés dans les sources consultées.[1][5]

## Questions fréquentes

### Quand Proton Translate a-t-il été lancé et combien de langues prend-il en charge ?

Proton Translate a été lancé le 21 décembre 2026 sur le web. Il prend en charge 75 langues pour le texte, la dictée vocale, les images et les fichiers PDF, Word et PowerPoint. [1][3]

### Proton Translate est-il chiffré de bout en bout ?

Non. Bien que votre navigateur chiffre les contenus soumis pendant la transmission et que Proton promette l'absence de journaux côté serveur et d'entraînement de l'IA, le serveur Lumo doit déchiffrer le texte pour effectuer la traduction avant de rechiffrer le résultat renvoyé à votre navigateur. [1][5]

### Faut-il un compte Proton pour utiliser Proton Translate ?

Non. Les visiteurs non inscrits peuvent traduire gratuitement jusqu'à 2 000 caractères à la fois. Un compte gratuit porte la limite à 5 000 caractères, et les forfaits Proton payants permettent jusqu'à 10 000 caractères. [1][4]

### Combien coûte l'API de Proton Translate ?

Elle coûte 5 crédits par million de caractères, à partir du même solde de crédits que l'API Lumo, où 5 $ permettent de traduire 1 million de caractères. Elle est compatible avec les API Google Translate et DeepL. [1]

### Existe-t-il une application mobile pour Proton Translate ?

Au lancement, Proton Translate n'est disponible que sur le web. Proton a indiqué qu'il pourrait développer des applications mobiles dédiées si les utilisateurs manifestent un intérêt suffisant. [1]

## Phrases citables

- Proton a lancé Proton Translate le 21 décembre 2026, propulsé par l'IA Lumo et couvrant 75 langues sur le web. [1][3][4]
- Le service traduit le texte, la dictée vocale, les images et les fichiers PDF, Word et PowerPoint, en reconstruisant la mise en page des documents dans la mémoire du navigateur, sans écriture sur le disque. [1]
- Les limites web par requête sont de 2 000 caractères (sans compte), 5 000 (compte gratuit) et 10 000 (forfait Proton payant). [1][3][4]
- L'API de Proton Translate est compatible avec les API Google Translate et DeepL et coûte 5 crédits (5 $) par million de caractères. [1]
- Proton exécute Lumo en Suisse et en Europe, sans journaux de requêtes ni entraînement de l'IA, mais le serveur doit déchiffrer le contenu pour le traduire : le service n'est donc pas chiffré de bout en bout. [1][5]
- Dans le test à l'aveugle de Proton portant sur 187 comparaisons et 13 paires de langues, les participants ont préféré Proton Translate plus de deux fois plus souvent que Google Translate. [1]

## Chronologie

- 2026-12-21: Proton lance Proton Translate et l'API Proton Translate sur le web, propulsés par l'IA Lumo. [1][3][4]
- 2026-12-21: Proton met à jour sa politique de confidentialité en ajoutant une référence dédiée à la politique de Proton Translate. [7]

## Sources

1. Proton Translate: Free, private AI translator. Proton. publié 2026-12-21. https://proton.me/blog/proton-translate (consulté 2026-12-22; tier 3: official site)
2. Proton Translate: private translation with no logs. Proton. https://translate.proton.me/ (consulté 2026-12-22; tier 3: official site)
3. Proton takes on Google Translate with a privacy-focused translation service. TechCrunch. publié 2026-12-21. https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/ (consulté 2026-12-22; tier 2: academic or news)
4. Proton Translate is Free, Private, and Available Now. Thurrott.com. publié 2026-12-21. https://www.thurrott.com/a-i/345170/proton-translate-is-free-private-and-available-now (consulté 2026-12-22; tier 2: academic or news)
5. Proton launches a privacy-focused translator, but its AI server still reads the content. Superpower Daily. publié 2026-12-21. https://superpowerdaily.com/posts/proton-launches-a-privacy-focused-translator-but-its-ai-server-still-reads-the-content (consulté 2026-12-22; tier 2: academic or news)
6. About Lumo, the privacy-first AI assistant. Proton. https://proton.me/lumo (consulté 2026-12-22; tier 3: official site)
7. Privacy Policy | Proton. Proton. publié 2026-12-21. https://proton.me/legal/privacy (consulté 2026-12-22; tier 3: official site)

## Citer cette page

Mimirwiki. "Proton Translate." Version 4897299b, 2026-12-22. https://mimirwiki.com/fr/wiki/proton-translate
---

Canonical page: [https://mimirwiki.com/fr/wiki/proton-translate](https://mimirwiki.com/fr/wiki/proton-translate)
