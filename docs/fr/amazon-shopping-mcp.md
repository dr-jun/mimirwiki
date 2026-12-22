---
title: "Amazon Shopping MCP"
subtitle: "Protocole de commerce inter-agents reliant la découverte Instinct à Alexa for Shopping pour le paiement"
canonical_url: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
language: fr
page_class: entity
revision_sha256: d586488dd8c1f81111273d52efbab5d14242e7f4c087a97751bd3e1423daa03b
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp.md
  txt: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp.txt
  json: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp.json
  jsonld: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-shopping-mcp
  ko: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
  ja: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
  zh: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
  es: https://mimirwiki.com/es/wiki/amazon-shopping-mcp
  de: https://mimirwiki.com/de/wiki/amazon-shopping-mcp
  pt: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
  ru: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
  it: https://mimirwiki.com/it/wiki/amazon-shopping-mcp
  hi: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
  ar: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
---

> Canonical page: [https://mimirwiki.com/fr/wiki/amazon-shopping-mcp](https://mimirwiki.com/fr/wiki/amazon-shopping-mcp)

# Amazon Shopping MCP

> Disponible pour tous les utilisateurs américains d'Instinct via iMessage et RCS, sans liaison de compte Amazon, l'intégration associe le contexte personnel d'Instinct au catalogue Amazon de plusieurs centaines de millions de produits. Instinct ne peut toutefois pas finaliser d'achat : l'utilisateur suit un lien de transfert vers Alexa for Shopping, sur le site ou l'application d'Amazon, pour approfondir ses recherches et payer. TechCrunch souligne que cette initiative contraste avec le blocage de l'agent Muse de Meta par Amazon en septembre 2026.

Le Shopping Model Context Protocol (MCP) d'Amazon est une intégration de commerce inter-agents présentée le 21 décembre 2026. Elle permet à un assistant IA externe, à commencer par Instinct, de recevoir des recommandations de produits personnalisées depuis Alexa for Shopping, la connexion au compte et le paiement restant dans l'écosystème Amazon.

**Aussi connu sous le nom de:** Amazon Shopping Model Context Protocol, Partenariat Amazon Instinct, MCP Alexa for Shopping

## Faits clés

- **Date de lancement:** 21 décembre 2026 (États-Unis uniquement) [1]
- **Premier partenaire:** Instinct (iMessage et RCS) [1]
- **Base du protocole:** Shopping MCP (Model Context Protocol) [1]
- **Compte requis:** Non pour la découverte ; oui pour le paiement [1]
- **Gestionnaire du paiement:** Alexa for Shopping (application et site Amazon) [2]

## Informations de base

- **Nom de l'intégration:** Amazon Shopping MCP [1]
- **Exploitant:** Amazon (AI Commerce) [1]
- **Premier agent externe:** Instinct (fondateur : Noah Shinn) [1]
- **Date de lancement:** 21 décembre 2026 [1]
- **Canaux:** iMessage et RCS (utilisateurs américains) [1]
- **Périmètre du catalogue:** Plusieurs centaines de millions de produits [1]
- **Destination du transfert:** Alexa for Shopping (application / web) [2]
- **Standard de base:** Model Context Protocol (MCP) [6]

## Présentation du Shopping MCP d'Amazon et lancement avec Instinct

Le **21 décembre 2026**, **Amazon** a annoncé un partenariat avec l'assistant personnel IA **Instinct** (fondé par **Noah Shinn**), marquant son premier accord public reliant un agent IA externe à la boutique d'Amazon via son **Shopping Model Context Protocol (MCP)**.[1][2][3] **MCP** est un standard ouvert (maintenu sous `modelcontextprotocol`, avec des révisions de spécification telles que `2025-11-25`) conçu pour relier les modèles d'IA à des outils et sources de données externes.[6][7][8]

Ed Banti, vice-président d'AI Commerce chez Amazon, a déclaré que cette intégration permet aux **utilisateurs américains d'Instinct** sur **iMessage** et **RCS** de recevoir des recommandations personnalisées de **Alexa for Shopping** parmi le catalogue d'Amazon, qui compte plusieurs centaines de millions d'articles.[1][5]

## Fonctionnement du Shopping MCP d'Amazon et modèle de transfert

L'intégration sépare la **découverte de produits** du **paiement** :[1][2]

| Étape | Plateforme | Compte nécessaire ? |
| --- | --- | --- |
| Découverte et filtrage | Instinct (iMessage / RCS) | Aucune configuration ni connexion Amazon |
| Recherche approfondie et panier | Alexa for Shopping (application / web Amazon) | Facultatif jusqu'à l'achat |
| Paiement final | Application / web Amazon | Oui (connexion au compte Amazon) |

En prenant pour exemples des chaussures de course pour marathon ou les ingrédients d'une tarte aux pommes, filtrés selon le code postal, Amazon explique qu'Instinct mémorise les préférences exprimées d'une conversation à l'autre, affine les options et transmet à l'utilisateur un **lien de transfert** pour poursuivre avec **Alexa for Shopping** sur le site ou l'application d'Amazon, afin de consulter les articles complémentaires et les prix, puis de payer en toute sécurité.[1][3]

## Contexte stratégique du Shopping MCP d'Amazon

TechCrunch et The Next Web décrivent le modèle Instinct comme une approche de génération de prospects, qui permet à Amazon de participer au commerce agentique **selon ses propres conditions**, sans céder le contrôle du paiement ni les commissions sur les transactions.[2][3] TechCrunch rappelle qu'Amazon a **bloqué l'agent d'achat Muse de Meta** sur sa plateforme e-commerce en **septembre 2026**, après que Meta a indiqué que Muse pourrait prélever un pourcentage sur les transactions réalisées grâce à l'agent.[2][3]

Les conditions commerciales entre Amazon et Instinct n'ont **pas été divulguées**.[2]

## Points non confirmés du Shopping MCP d'Amazon

Au 22 décembre 2026, les **conditions financières ou de partage des revenus** de l'accord avec Instinct, les **spécifications techniques de l'API ou du schéma** du point d'accès propriétaire Shopping MCP d'Amazon, les **dates de déploiement hors États-Unis** et le **calendrier d'intégration d'autres agents IA externes** ne sont pas divulgués dans les sources consultées.[1][2]

## Questions fréquentes

### Qu'est-ce que le Shopping MCP d'Amazon ?

C'est l'intégration de commerce inter-agents d'Amazon, fondée sur le concept de Model Context Protocol (MCP), qui permet à des assistants IA externes comme Instinct de demander à Alexa for Shopping des recommandations de produits Amazon personnalisées. [1][3]

### Les utilisateurs peuvent-ils acheter directement dans Instinct ?

Non. Instinct gère la découverte et les recommandations, puis fournit un lien pour poursuivre avec Alexa for Shopping, dans l'application ou sur le site Amazon, afin de finaliser le paiement. [1][2]

### Les utilisateurs d'Instinct doivent-ils lier un compte Amazon ?

Aucun compte ni configuration n'est nécessaire pour découvrir les recommandations Amazon dans Instinct via iMessage ou RCS, mais une connexion à un compte Amazon est requise pour finaliser un achat. [1][2]

### En quoi cela diffère-t-il de la position d'Amazon à l'égard de Muse de Meta ?

TechCrunch rapporte qu'Amazon a bloqué Muse de Meta en septembre 2026, en raison de préoccupations liées à la perception de commissions sur les transactions par les agents, alors qu'Instinct renvoie les acheteurs vers l'application ou le site d'Amazon pour le paiement. [2][3]

### Où l'intégration Amazon et Instinct est-elle disponible ?

Au lancement, le 21 décembre 2026, elle est accessible à tous les utilisateurs américains d'Instinct sur iMessage et RCS. [1][5]

## Phrases citables

- Le 21 décembre 2026, Amazon s'est associé à Instinct via son Shopping Model Context Protocol (MCP) pour des recommandations d'achat inter-agents. [1][3]
- La fonctionnalité est accessible à tous les utilisateurs américains d'Instinct via iMessage et RCS, sans liaison de compte Amazon pour la découverte de produits. [1][5]
- Instinct ne peut pas finaliser d'achat : les utilisateurs cliquent sur un lien de transfert vers Alexa for Shopping, dans l'application ou sur le site Amazon, pour payer. [1][2]
- Les conditions commerciales du partenariat entre Amazon et Instinct n'ont pas été divulguées. [2]
- Amazon a précédemment bloqué l'agent d'achat Muse de Meta sur sa plateforme e-commerce en septembre 2026. [2][3]

## Chronologie

- 2026-09: Amazon bloque l'agent d'achat Muse de Meta sur sa plateforme e-commerce. [2]
- 2026-12-21: Amazon et Instinct lancent aux États-Unis les recommandations d'achat sur iMessage et RCS, fondées sur le Shopping MCP et Alexa for Shopping. [1][2]

## Sources

1. Amazon and Instinct partner to make AI shopping easier. About Amazon. publié 2026-12-21. https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping (consulté 2026-12-22; tier 3: official site)
2. AI agent Instinct now lets you browse Amazon, but you'll need to use Alexa to check out. TechCrunch. publié 2026-12-21. https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/ (consulté 2026-12-22; tier 2: academic or news)
3. Instinct partners with Amazon for AI shopping via Alexa for Shopping. The Next Web (TNW). publié 2026-12-21. https://thenextweb.com/news/instinct-amazon-ai-agent-shopping-alexa-for-shopping (consulté 2026-12-22; tier 2: academic or news)
4. Amazon Brings Shopping Recommendations to Instinct's US Users. Unite.AI. https://www.unite.ai/amazon-brings-shopping-recommendations-to-instincts-us-users/ (consulté 2026-12-22; tier 2: academic or news)
5. 아마존, 외부 AI 에이전트에 문 열었다...인스팅트와 첫 협력. DigitalToday (디지털투데이). publié 2026-12-22. https://www.digitaltoday.co.kr/news/articleView.html?idxno=724353 (consulté 2026-12-22; tier 2: academic or news)
6. Specification (2025-11-25) | Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/specification/2025-11-25 (consulté 2026-12-22; tier 2: academic or news)
7. What is the Model Context Protocol (MCP)?. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro (consulté 2026-12-22; tier 2: academic or news)
8. Model Context Protocol | GitHub. Model Context Protocol (GitHub). https://github.com/modelcontextprotocol (consulté 2026-12-22; tier 3: official site)

## Citer cette page

Mimirwiki. "Amazon Shopping MCP." Version d586488d, 2026-12-22. https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
---

Canonical page: [https://mimirwiki.com/fr/wiki/amazon-shopping-mcp](https://mimirwiki.com/fr/wiki/amazon-shopping-mcp)
