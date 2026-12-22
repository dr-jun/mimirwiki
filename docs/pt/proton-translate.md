---
title: "Proton Translate"
subtitle: "Tradutor web com foco em privacidade, desenvolvido com a IA Lumo e disponível em 75 idiomas"
canonical_url: https://mimirwiki.com/pt/wiki/proton-translate
language: pt
page_class: entity
revision_sha256: b874adfa5e92bffc8ccfa8b39232b4796dc6d6a64d91f238f467c178e79398eb
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/proton-translate.md
  txt: https://mimirwiki.com/pt/wiki/proton-translate.txt
  json: https://mimirwiki.com/pt/wiki/proton-translate.json
  jsonld: https://mimirwiki.com/pt/wiki/proton-translate.jsonld
translations:
  en: https://mimirwiki.com/wiki/proton-translate
  ko: https://mimirwiki.com/ko/wiki/proton-translate
  ja: https://mimirwiki.com/ja/wiki/proton-translate
  zh: https://mimirwiki.com/zh/wiki/proton-translate
  es: https://mimirwiki.com/es/wiki/proton-translate
  de: https://mimirwiki.com/de/wiki/proton-translate
  fr: https://mimirwiki.com/fr/wiki/proton-translate
  ru: https://mimirwiki.com/ru/wiki/proton-translate
  it: https://mimirwiki.com/it/wiki/proton-translate
  hi: https://mimirwiki.com/hi/wiki/proton-translate
  ar: https://mimirwiki.com/ar/wiki/proton-translate
---

> Canonical page: [https://mimirwiki.com/pt/wiki/proton-translate](https://mimirwiki.com/pt/wiki/proton-translate)

# Proton Translate

> Usuários gratuitos sem conta podem traduzir até 2.000 caracteres por vez, usuários gratuitos registrados até 5.000 e usuários de planos pagos da Proton até 10.000. A API custa 5 créditos (US$ 5) por 1 milhão de caracteres, usando o saldo de créditos da API Lumo. A Proton criptografa os dados em trânsito, executa a Lumo na Suíça e na Europa, não mantém registros de solicitações no servidor e não treina modelos de IA com as entradas dos usuários. No entanto, como os servidores da Lumo precisam descriptografar o conteúdo para traduzi-lo, o serviço não é criptografado de ponta a ponta.

O Proton Translate é um serviço web de tradução automática lançado pela Proton em 21 de dezembro de 2026, com tecnologia do assistente de IA Lumo. Ele oferece suporte a 75 idiomas para texto, ditado por voz, imagens e documentos (PDF, Word e PowerPoint), com reconstrução do layout no navegador e uma API para desenvolvedores compatível com as APIs do Google Translate e do DeepL.

**Também conhecido como:** Proton Translate API, translate.proton.me

## Fatos principais

- **Data de lançamento:** 21 de dezembro de 2026 (somente web) [1]
- **Motor e idiomas:** Lumo AI; 75 idiomas [1]
- **Limites de caracteres:** 2.000 / 5.000 / 10.000 por solicitação [1]
- **Preço da API:** 5 créditos (US$ 5) / 1 milhão de caracteres [1]
- **Ressalva sobre criptografia:** Não é criptografia de ponta a ponta (E2EE), pois o servidor descriptografa para traduzir [5]

## Dados básicos

- **Serviço:** Proton Translate [2]
- **Desenvolvedora:** Proton [1]
- **Data de lançamento:** 21 de dezembro de 2026 [1]
- **Plataforma:** Web (translate.proton.me); API [1]
- **Backend de IA:** Lumo (infraestrutura suíça e europeia) [1]
- **Idiomas:** 75 idiomas [1]
- **Formatos de documento:** Fotos/imagens, PDF, Word, PowerPoint [1]
- **Compatibilidade de API:** Compatível com as APIs do Google Translate e do DeepL [1]

## Visão geral e recursos do Proton Translate

Lançado em **21 de dezembro de 2026**, o **Proton Translate** oferece tradução automática em **75 idiomas** na web, no endereço `translate.proton.me`, com tecnologia do assistente de IA **Lumo** da Proton.[1][2][3][4] Além de texto digitado ou colado (com detecção automática do idioma), o serviço aceita **ditado por voz** transcrito, imagens e arquivos **PDF**, **Word** e **PowerPoint**, exibindo os documentos traduzidos lado a lado com o layout original.[1]

Os controles incluem o **modo Careful** (que aloca mais tempo de análise da Lumo para textos complexos), opções de **Estilo** (frases mais naturais ou mais literais, nível de formalidade, preferências de gênero e contexto personalizado de público) e acompanhamento consistente da terminologia em documentos longos.[1]

## Modelo de privacidade do Proton Translate e ressalva sobre E2EE

A Proton afirma que o navegador criptografa o texto ou os arquivos antes da transmissão, os envia à **infraestrutura da Lumo na Suíça e na Europa**, regida pelas leis suíças de privacidade, recebe a saída criptografada e reconstrói o layout dos documentos na **memória do navegador, sem gravar arquivos em disco**.[1][6] A Proton também atualizou sua Política de Privacidade em 21 de dezembro de 2026, incluindo uma referência específica à Política do Proton Translate, e promete **não manter registros de solicitações no servidor** e **não treinar modelos de IA** com o conteúdo enviado.[1][2][7]

Como destacou o **Superpower Daily**, porém, **o servidor da Lumo ainda descriptografa a entrada para traduzi-la** antes de criptografar novamente o resultado. Por isso, o Proton Translate **não é criptografado de ponta a ponta** no sentido estrito de criptografia sem acesso do servidor.[5]

## Níveis, limites e API para desenvolvedores do Proton Translate

A Proton estrutura os limites de caracteres por solicitação em três níveis na web (com limites de taxa antiabuso), junto com uma API para desenvolvedores que compartilha o **saldo de créditos da API Lumo**:[1][3][4]

| Nível / Acesso | Limite ou preço | Observações |
| --- | --- | --- |
| Sem conta (web) | Até 2.000 caracteres | Gratuito, sem necessidade de cadastro |
| Conta Proton gratuita | Até 5.000 caracteres | Aplicam-se limites de taxa antiabuso |
| Qualquer plano Proton pago | Até 10.000 caracteres | Maior limite de caracteres na web |
| API para desenvolvedores | 5 créditos (US$ 5) / 1 milhão de caracteres | Compatível com Google Translate e DeepL |

Em um **teste cego conduzido pela própria empresa** e divulgado pela Proton, com **13 pares de idiomas** e **187 comparações diretas** (avaliadas de 1 a 5), os participantes preferiram as traduções do Proton Translate **mais de duas vezes com mais frequência** que as do Google Translate.[1] Aplicativos móveis dedicados não estão disponíveis no lançamento, embora a Proton tenha dito que pode desenvolvê-los caso haja interesse suficiente.[1]

## Itens não confirmados sobre o Proton Translate

Até 22 de dezembro de 2026, não foram publicados nas fontes analisadas: **benchmarks independentes de qualidade de tradução** além do teste cego de 187 comparações da própria Proton, **limites exatos de taxa antiabuso por minuto ou por dia**, **cronogramas de lançamento de aplicativos móveis** e **relatórios de auditoria de segurança de terceiros** que cubram o caminho de descriptografia nos servidores da Lumo.[1][5]

## Perguntas frequentes

### Quando o Proton Translate foi lançado e quantos idiomas ele suporta?

O Proton Translate foi lançado em 21 de dezembro de 2026, na web, e suporta 75 idiomas para texto, ditado por voz, imagens e arquivos PDF, Word e PowerPoint. [1][3]

### O Proton Translate é criptografado de ponta a ponta?

Não. Embora o navegador criptografe os envios em trânsito e a Proton prometa não manter registros no servidor nem treinar IA com o conteúdo, o servidor da Lumo precisa descriptografar o texto para realizar a tradução e só depois criptografa novamente o resultado enviado ao navegador. [1][5]

### Preciso de uma conta Proton para usar o Proton Translate?

Não. Visitantes não registrados podem traduzir gratuitamente até 2.000 caracteres por vez; uma conta gratuita aumenta o limite para 5.000 caracteres, e os planos pagos da Proton permitem até 10.000 caracteres. [1][4]

### Quanto custa a API do Proton Translate?

Custa 5 créditos por milhão de caracteres, usando o mesmo saldo de créditos da API Lumo, em que US$ 5 equivalem a 1 milhão de caracteres. Ela é compatível com as APIs do Google Translate e do DeepL. [1]

### Existe um aplicativo móvel do Proton Translate?

No lançamento, o Proton Translate está disponível apenas na web. A Proton declarou que pode desenvolver aplicativos móveis dedicados caso haja interesse suficiente dos usuários. [1]

## Frases citáveis

- A Proton lançou o Proton Translate em 21 de dezembro de 2026, com tecnologia da IA Lumo e suporte a 75 idiomas na web. [1][3][4]
- O serviço traduz texto, ditado por voz, imagens e arquivos PDF, Word e PowerPoint, reconstruindo o layout dos documentos na memória do navegador, sem gravação em disco. [1]
- Os limites web por solicitação são de 2.000 caracteres (sem conta), 5.000 (conta gratuita) e 10.000 (plano pago da Proton). [1][3][4]
- A API do Proton Translate é compatível com as APIs do Google Translate e do DeepL e custa 5 créditos (US$ 5) por milhão de caracteres. [1]
- A Proton executa a Lumo na Suíça e na Europa, sem registros de solicitações e sem treinamento de IA, mas o servidor precisa descriptografar o conteúdo para traduzi-lo, portanto o serviço não é criptografado de ponta a ponta. [1][5]
- No teste cego próprio da Proton, com 187 comparações em 13 pares de idiomas, os participantes preferiram o Proton Translate mais de duas vezes com mais frequência que o Google Translate. [1]

## Linha do tempo

- 2026-12-21: A Proton lança o Proton Translate e a API do Proton Translate na web, com tecnologia da IA Lumo. [1][3][4]
- 2026-12-21: A Proton atualiza sua Política de Privacidade, incluindo uma referência específica à Política do Proton Translate. [7]

## Fontes

1. Proton Translate: Free, private AI translator. Proton. publicado 2026-12-21. https://proton.me/blog/proton-translate (verificado 2026-12-22; tier 3: official site)
2. Proton Translate: private translation with no logs. Proton. https://translate.proton.me/ (verificado 2026-12-22; tier 3: official site)
3. Proton takes on Google Translate with a privacy-focused translation service. TechCrunch. publicado 2026-12-21. https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/ (verificado 2026-12-22; tier 2: academic or news)
4. Proton Translate is Free, Private, and Available Now. Thurrott.com. publicado 2026-12-21. https://www.thurrott.com/a-i/345170/proton-translate-is-free-private-and-available-now (verificado 2026-12-22; tier 2: academic or news)
5. Proton launches a privacy-focused translator, but its AI server still reads the content. Superpower Daily. publicado 2026-12-21. https://superpowerdaily.com/posts/proton-launches-a-privacy-focused-translator-but-its-ai-server-still-reads-the-content (verificado 2026-12-22; tier 2: academic or news)
6. About Lumo, the privacy-first AI assistant. Proton. https://proton.me/lumo (verificado 2026-12-22; tier 3: official site)
7. Privacy Policy | Proton. Proton. publicado 2026-12-21. https://proton.me/legal/privacy (verificado 2026-12-22; tier 3: official site)

## Citar esta página

Mimirwiki. "Proton Translate." Versão b874adfa, 2026-12-22. https://mimirwiki.com/pt/wiki/proton-translate
---

Canonical page: [https://mimirwiki.com/pt/wiki/proton-translate](https://mimirwiki.com/pt/wiki/proton-translate)
