---
title: "Guide sud-coréen sur la protection des données personnelles pour l'IA agentique"
subtitle: "Application du droit de la protection de la vie privée aux assistants d'IA, 2026"
canonical_url: https://mimirwiki.com/fr/wiki/korea-pipc-agentic-ai-guidelines
language: fr
page_class: entity
revision_sha256: 7c1e10d1430fab68650b259c794ef18ef57359d8b6c7a6a9f3f27afe9a32497d
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/korea-pipc-agentic-ai-guidelines.md
  txt: https://mimirwiki.com/fr/wiki/korea-pipc-agentic-ai-guidelines.txt
  json: https://mimirwiki.com/fr/wiki/korea-pipc-agentic-ai-guidelines.json
  jsonld: https://mimirwiki.com/fr/wiki/korea-pipc-agentic-ai-guidelines.jsonld
translations:
  en: https://mimirwiki.com/wiki/korea-pipc-agentic-ai-guidelines
  ko: https://mimirwiki.com/ko/wiki/korea-pipc-agentic-ai-guidelines
  ja: https://mimirwiki.com/ja/wiki/korea-pipc-agentic-ai-guidelines
  zh: https://mimirwiki.com/zh/wiki/korea-pipc-agentic-ai-guidelines
  es: https://mimirwiki.com/es/wiki/korea-pipc-agentic-ai-guidelines
  de: https://mimirwiki.com/de/wiki/korea-pipc-agentic-ai-guidelines
  pt: https://mimirwiki.com/pt/wiki/korea-pipc-agentic-ai-guidelines
  ru: https://mimirwiki.com/ru/wiki/korea-pipc-agentic-ai-guidelines
  it: https://mimirwiki.com/it/wiki/korea-pipc-agentic-ai-guidelines
  hi: https://mimirwiki.com/hi/wiki/korea-pipc-agentic-ai-guidelines
  ar: https://mimirwiki.com/ar/wiki/korea-pipc-agentic-ai-guidelines
---

> Canonical page: [https://mimirwiki.com/fr/wiki/korea-pipc-agentic-ai-guidelines](https://mimirwiki.com/fr/wiki/korea-pipc-agentic-ai-guidelines)

# Guide sud-coréen sur la protection des données personnelles pour l'IA agentique

> Le guide sud-coréen sur l'IA agentique précise que l'entreprise qui fournit ou utilise un assistant d'IA porte la responsabilité juridique même lorsque l'assistant traite seul des données personnelles. Lorsqu'un utilisateur demande de réserver un hôtel, un nouveau consentement n'est pas requis à chaque transfert si les conditions légales sont remplies. La PIPC recommande de confirmer au préalable les actions irréversibles comme les paiements ou les suppressions, ou de respecter des limites préapprouvées. En cas de demande de suppression, l'opérateur doit aussi vérifier les résumés de mémoire, les conversations originales et les caches. Ce guide interprète le droit existant sans créer de nouvelles obligations légales.

Le guide sud-coréen sur la protection des données personnelles pour l'IA agentique explique comment la législation sur la vie privée s'applique lorsqu'un assistant d'IA réserve des services ou effectue des achats pour des utilisateurs. La Commission de protection des données personnelles (Personal Information Protection Commission, PIPC) l'a publié le 28 décembre 2026 pour encadrer les systèmes d'IA agentique qui planifient des tâches et utilisent des services externes.

**Aussi connu sous le nom de:** Guide de la PIPC sur l'IA agentique, Lignes directrices sud-coréennes sur la vie privée pour les agents d'IA, 에이전틱 AI 개인정보 처리 안내서, 에이전틱 AI 안내서, AI 에이전트 개인정보 가이드라인

## Faits clés

- **Organisme émetteur et date:** Commission de protection des données personnelles (PIPC), 28 décembre 2026 [1]
- **Nature juridique:** Interprétation pratique de la législation existante sur la vie privée ; ne crée aucune nouvelle obligation [1]
- **Partie responsable:** Fournisseur de services ou opérateur commercial, selon le contrôle effectif et la finalité [1]
- **Transferts de données de réservation:** Aucun consentement répété requis lorsque les critères de l'article 17(4) ou un consentement initial s'appliquent [1]
- **Règle de suppression de la mémoire:** Désactiver la mémoire arrête tout nouvel enregistrement ; la suppression doit effacer les résumés, discussions et caches [1]
- **Cycle de révision et contact:** Révisé tous les trois ans ; équipe AI Privacy de la PIPC au 02-2100-3072 [1]

## Informations de base

- **Autorité émettrice:** Commission de protection des données personnelles (PIPC), Corée du Sud [1]
- **Date de publication:** 28 décembre 2026 [1]
- **Loi de référence:** Loi sur la protection des données personnelles (Personal Information Protection Act, Corée du Sud) [1]
- **Statut juridique:** Guide d'interprétation et recommandations pratiques [1]
- **Mise à jour connexe:** Modèle de gestion des risques liés à la vie privée pour l'IA (AI Privacy Risk Management Model, révisé le 28 décembre 2026) [3]
- **Processus de consultation:** Conseil d'orientation à partir de février 2026 ; 16 entreprises et organisations interrogées [3]
- **Intervalle de révision:** Tous les 3 ans [1]
- **Contact:** Équipe AI Privacy de la PIPC (02-2100-3072) [1]

## Qui porte la responsabilité juridique des assistants d'IA

La Commission de protection des données personnelles (PIPC) explique qu'un agent d'IA est un outil technique dépourvu de personnalité juridique indépendante.[1] Les entreprises qui développent, exploitent ou utilisent un assistant d'IA assument donc les obligations légales, selon l'entité qui décide effectivement de l'utilisation des données.[1][4] Un responsable du traitement des données personnelles décide comment et pourquoi les données sont utilisées, tandis qu'un sous-traitant exécute uniquement les tâches qui lui sont confiées par ce responsable.[1] Le tableau ci-dessous présente l'exemple illustratif d'un assistant d'achat fourni par la PIPC concernant les rôles que les entreprises peuvent occuper.[1]

| Entreprise | Rôle dans l'assistant d'achat | Rôle juridique possible |
| --- | --- | --- |
| Entreprise A | Développe et exploite l'assistant d'achat | Responsable du traitement des données personnelles |
| Entreprise B | Fournit le modèle d'IA via une API | Sous-traitant des données |
| Galerie marchande C | Reçoit les commandes pour vendre et expédier des biens | Responsable du traitement distinct |

Si un fournisseur de modèle externe utilise les données d'utilisateurs reçues pour entraîner son propre modèle, ce transfert peut être considéré comme une communication à un tiers nécessitant une base juridique distincte.[1] Kyunghyang Shinmun et BizWatch ont rapporté que la responsabilité peut être évaluée différemment lorsqu'un utilisateur ordonne intentionnellement à un assistant d'enfreindre la législation sur la vie privée.[2][5]

## Règles de consentement lorsqu'une IA réserve ou achète

La section questions-réponses de la PIPC précise qu'un assistant d'IA réservant un hôtel n'a pas toujours besoin d'une nouvelle demande de consentement avant d'envoyer le nom et les coordonnées d'un utilisateur.[1] En vertu de l'article 17(4) de la Loi sur la protection des données personnelles de Corée du Sud, les entreprises peuvent partager des données sans consentement supplémentaire lorsque quatre critères sont remplis.[1] Ces critères vérifient le lien avec la finalité initiale, la prévisibilité pour l'utilisateur, l'absence d'atteinte injustifiée aux intérêts de l'utilisateur et les garanties de sécurité.[1]

Lorsque de tels transferts ont lieu de manière continue, l'opérateur doit publier ses critères d'évaluation dans sa politique de confidentialité et faire contrôler la conformité par son délégué à la protection des données.[1] À titre d'alternative, les opérateurs peuvent informer les utilisateurs des catégories de destinataires lors de l'inscription et obtenir un consentement initial pour les transferts récurrents.[1] L'évaluation préalable d'une liste approuvée d'outils externes permet aux opérateurs d'éviter de répéter les examens juridiques à chaque appel, sauf en cas d'apparition d'un nouvel outil ou d'une nouvelle finalité.[1]

## Actions que la PIPC recommande de confirmer auprès des utilisateurs

La PIPC distingue tout au long du guide les obligations juridiques contraignantes des pratiques recommandées.[1] Pour les opérations irréversibles ou à fort impact telles que les paiements, les suppressions ou l'envoi d'informations sensibles, la PIPC recommande d'obtenir la confirmation préalable de l'utilisateur ou d'agir dans des limites préapprouvées.[1] Le tableau ci-dessous résume l'exemple de réservation d'hôtel de la PIPC, que les opérateurs peuvent adapter au niveau de risque de chaque service.[1]

| Tâche de l'assistant d'IA | Exemple d'approche de confirmation |
| --- | --- |
| Vérification des horaires, recherche d'hôtels | S'exécute de manière autonome dans le périmètre autorisé |
| Rédaction d'un message de demande de réservation | Rédige de manière autonome ; l'utilisateur vérifie le résultat |
| Envoi du nom et des coordonnées à un hôtel | Confirme avant l'envoi, ou agit dans un périmètre préapprouvé |
| Appel téléphonique à un hôtel | Nécessite une approbation préalable ; limite les détails communiqués oralement |
| Confirmation des réservations et exécution des paiements | Confirme au préalable, ou respecte des limites préapprouvées |
| Annulation des réservations et suppression des dossiers | Confirme au préalable selon le caractère réversible |

Pour les agents d'IA qui contrôlent directement des navigateurs Web, la PIPC recommande de redonner la main aux utilisateurs lors de la saisie de mots de passe ou d'identifiants de paiement.[1] La PIPC met également en garde contre l'injection de requête (prompt injection), par laquelle des instructions malveillantes cachées dans une page Web trompent une IA afin qu'elle divulgue des données personnelles.[1]

## Stockage en mémoire, droits de suppression et accès aux courriels

La PIPC cite des exemples distinguant les préférences à long terme des données ponctuelles.[1] Un assistant peut conserver des préférences telles qu'un siège côté hublot ou une chambre non-fumeurs pour de futures réservations, tout en supprimant les coordonnées de paiement et le texte des courriels consultés une fois la tâche terminée.[1]

La section questions-réponses de la PIPC indique que le simple fait de proposer un bouton de désactivation de la mémoire ne satisfait pas à une demande légale de suppression d'un utilisateur, car la désactivation de la mémoire interrompt uniquement le stockage futur.[1] Lorsqu'un utilisateur demande une suppression, l'opérateur doit vérifier les résumés de mémoire, les conversations originales, les index de recherche et les caches, puis retirer les données visées.[1] Même lorsqu'un utilisateur accorde un accès complet à sa messagerie ou à son calendrier, l'assistant doit s'en tenir à la finalité déclarée de la tâche et n'utiliser que le strict minimum de données nécessaires.[1][4]

## Portée, services étrangers et futures mises à jour législatives

La PIPC précise que le guide du 28 décembre 2026 interprète la législation existante sur la protection de la vie privée pour l'IA agentique et n'impose aucune nouvelle obligation légale.[1][7] Electronic Times a rapporté que la PIPC a élaboré le guide par l'intermédiaire d'un conseil d'orientation public-privé lancé en février 2026, après avoir interrogé 16 entreprises et institutions nationales et étrangères.[3] Le même jour, la PIPC a également révisé son Modèle de gestion des risques liés à la vie privée pour l'IA.[3]

Kyunghyang Shinmun a indiqué que les mêmes normes coréennes de confidentialité s'appliquent aux opérateurs étrangers proposant leurs services à des utilisateurs coréens, tels que Meta et Pickle.[2] BizWatch a cité un directeur de la PIPC déclarant que pour des services comme Muse de Meta ou Pickle, l'entreprise exploitant l'agent assume la responsabilité principale.[5] La PIPC prévoit de réviser le guide tous les trois ans, et Nocut News a rapporté que la PIPC engagera des modifications législatives pour les questions que le droit actuel ne peut pas résoudre entièrement.[1][6] Les demandes de renseignements s'adressent à l'équipe AI Privacy de la PIPC au 02-2100-3072.[1]

## Questions fréquentes

### Qui est responsable selon le guide sud-coréen sur l'IA agentique lorsqu'un assistant d'IA utilise abusivement des données ?

Selon le guide sud-coréen sur la protection des données personnelles pour l'IA agentique, l'entreprise qui fournit, exploite ou déploie l'assistant d'IA porte la responsabilité au regard du droit de la vie privée, même lorsque l'IA décide de ses étapes de manière autonome. La responsabilité suit le contrôle effectif des données et la finalité du traitement, bien que des instructions illicites intentionnelles données par un utilisateur puissent être évaluées différemment. [1][2][5]

### Le guide sud-coréen sur l'IA agentique exige-t-il un consentement pour chaque réservation ?

Le guide sud-coréen sur la protection des données personnelles pour l'IA agentique explique qu'un assistant d'IA n'a pas besoin d'un nouveau consentement pour chaque réservation d'hôtel ou achat lorsque les conditions légales sont remplies. Les services peuvent partager un minimum d'informations de réservation en vertu des critères de l'article 17(4) ou d'un consentement initial couvrant des catégories de destinataires. [1]

### Un assistant d'IA peut-il payer sans demander selon le guide sud-coréen sur l'IA agentique ?

Le guide sud-coréen sur la protection des données personnelles pour l'IA agentique recommande d'exiger la confirmation de l'utilisateur avant tout paiement ou de s'en tenir strictement à des limites préapprouvées en matière de montant, de destinataire et de fréquence. Pour les agents pilotant un navigateur, la PIPC recommande également de laisser les utilisateurs saisir directement leurs mots de passe et coordonnées de paiement. [1]

### Puis-je supprimer ce qu'un assistant d'IA mémorise selon le guide sud-coréen sur l'IA agentique ?

Les utilisateurs peuvent demander la suppression des données personnelles stockées dans la mémoire d'un assistant d'IA, explique le guide sud-coréen sur l'IA agentique. La désactivation de la mémoire arrête uniquement le stockage futur ; l'opérateur doit donc vérifier les résumés, les conversations originales, les index de recherche et les caches, puis supprimer les données demandées. [1]

### Le guide sud-coréen sur l'IA agentique est-il une nouvelle loi ?

Le guide sud-coréen sur la protection des données personnelles pour l'IA agentique n'ajoute aucune nouvelle loi ni obligation ; il explique comment la Loi sur la protection des données personnelles existante s'applique aux agents d'IA. La PIPC prévoit de réviser ce guide tous les trois ans, et Nocut News a rapporté qu'elle cherchera à faire modifier la loi là où le cadre actuel s'avère insuffisant. [1][6]

### Le guide sud-coréen sur l'IA agentique s'applique-t-il aux services étrangers tels que Muse de Meta ?

Kyunghyang Shinmun a rapporté que les critères du guide sud-coréen sur l'IA agentique s'appliquent également aux fournisseurs étrangers desservant des utilisateurs en Corée du Sud, notamment Meta et Pickle. BizWatch a cité un directeur de la PIPC affirmant que l'entreprise exploitant des services tels que Muse ou Pickle assume la responsabilité principale. [2][5]

## Phrases citables

- La Commission de protection des données personnelles de Corée du Sud a publié le guide sur la protection des données personnelles pour l'IA agentique le 28 décembre 2026 afin d'interpréter le droit existant sans créer de nouvelles obligations légales. [1][7]
- Selon le guide de la PIPC, les entreprises fournissant ou déployant un assistant d'IA portent la responsabilité juridique même lorsque l'IA agit de manière autonome, en fonction du contrôle effectif et de la finalité. [1][4]
- Un assistant d'IA partageant un minimum de données personnelles pour effectuer une réservation n'a pas besoin d'un consentement répété lorsque les critères de l'article 17(4) ou un consentement initial par catégories de destinataires s'appliquent. [1]
- La PIPC recommande une confirmation de l'utilisateur ou des limites préapprouvées pour les actions à fort impact telles que les paiements et les suppressions, et conseille que les utilisateurs saisissent eux-mêmes leurs mots de passe lorsqu'un agent d'IA contrôle un navigateur Web. [1]
- La PIPC explique que la désactivation de la mémoire ne supprime pas les enregistrements existants et qu'une demande de suppression implique de vérifier les résumés, les conversations originales, les index de recherche et les caches. [1]
- Kyunghyang Shinmun et BizWatch ont rapporté que les critères de confidentialité de la PIPC s'appliquent aux opérateurs étrangers d'assistants d'IA desservant des utilisateurs coréens, tels que Muse de Meta et Pickle. [2][5]
- La PIPC a élaboré le guide avec un conseil d'orientation public-privé à partir de février 2026 après avoir interrogé 16 organisations, et prévoit de le réviser tous les trois ans. [1][3]

## Chronologie

- 2026-02: La PIPC entame la rédaction des normes de confidentialité pour l'IA agentique par l'intermédiaire d'un conseil d'orientation public-privé et interroge 16 organisations nationales et étrangères. [3]
- 2026-12-28: La PIPC publie le Guide sur le traitement des données personnelles pour l'IA agentique (Agentic AI Personal Information Processing Guide) et révise son Modèle de gestion des risques liés à la vie privée pour l'IA. [1][3][7]

## Sources

1. [현재 안내서] 에이전틱 AI 개인정보 처리 안내서. Personal Information Protection Commission. publié 2026-12-28. https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS217&mCode=G010030000&nttId=12765 (consulté 2026-12-30; tier 1: government or public registry)
2. AI 비서에 쇼핑·예약 맡길 때 매번 개인정보 동의 필요 없다. Kyunghyang Shinmun. publié 2026-12-28. https://www.khan.co.kr/article/202612282047005 (consulté 2026-12-30; tier 2: academic or news)
3. 개인정보위, AI 에이전트 개인정보 처리기준 마련…사업자 책임 명확화. Electronic Times. publié 2026-12-28. https://www.etnews.com/20261228000266 (consulté 2026-12-30; tier 2: academic or news)
4. 개보위 "AI비서 개인정보 책임은 사업자에…최소 정보만 써야". Herald Business. publié 2026-12-28. https://biz.heraldcorp.com/article/10981333 (consulté 2026-12-30; tier 2: academic or news)
5. 개보위 "AI비서 사업자 개인정보 보호 책임". BizWatch. publié 2026-12-28. https://news.bizwatch.co.kr/article/mobile/2026/12/28/0014 (consulté 2026-12-30; tier 2: academic or news)
6. AI가 대신 예약·쇼핑…정부, 개인정보 보호 기준 마련. Nocut News. publié 2026-12-28. https://www.nocutnews.co.kr/news/6627873 (consulté 2026-12-30; tier 2: academic or news)
7. 개인정보위, '에이전틱 AI' 맞춤형 개인정보 처리 기준 마련. YTN. publié 2026-12-28. https://www.ytn.co.kr/_ln/0115_202612281222581171 (consulté 2026-12-30; tier 2: academic or news)

*Cette page fournit des informations générales. Pour une question juridique précise, consultez un avocat agréé.*

## Citer cette page

Mimirwiki. "Guide sud-coréen sur la protection des données personnelles pour l'IA agentique." Version 7c1e10d1, 2026-12-30. https://mimirwiki.com/fr/wiki/korea-pipc-agentic-ai-guidelines
---

Canonical page: [https://mimirwiki.com/fr/wiki/korea-pipc-agentic-ai-guidelines](https://mimirwiki.com/fr/wiki/korea-pipc-agentic-ai-guidelines)
