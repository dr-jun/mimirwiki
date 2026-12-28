---
title: "AI cryptanalysis safeguards"
subtitle: "Rules that stop Claude, ChatGPT and Gemini from helping to break widely used encryption"
canonical_url: https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards
language: en
page_class: concept
revision_sha256: 3cdf4918f168c63ffec395fb0519e52e2fffe8388da8d2a699baa77e043f2c09
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards.md
  txt: https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards.txt
  json: https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards.json
  jsonld: https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards
  ja: https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards
  zh: https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards
  es: https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards
  de: https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards
  fr: https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards
  pt: https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards
  ru: https://mimirwiki.com/ru/wiki/ai-cryptanalysis-safeguards
  it: https://mimirwiki.com/it/wiki/ai-cryptanalysis-safeguards
  hi: https://mimirwiki.com/hi/wiki/ai-cryptanalysis-safeguards
  ar: https://mimirwiki.com/ar/wiki/ai-cryptanalysis-safeguards
---

> Canonical page: [https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards)

# AI cryptanalysis safeguards

> In December 2026, Anthropic (December 8), OpenAI (December 17), and Google (December 27) separately restricted their AI models from assisting with new attacks on widely used encryption or the math behind them. The safeguards followed disclosures that unreleased models helped find weaknesses in some existing cryptography, while government agencies and the companies said the findings posed no immediate threat to the public.

AI cryptanalysis safeguards are usage rules and automated filters that Anthropic, OpenAI, and Google introduced in December 2026 so that their AI models do not help anyone find new ways to break the encryption that protects banking, messaging, and other online systems. Cryptanalysis is the study of how to break encryption without the key. The rules ban this kind of request, and the filters block it or pass it to an earlier model. Learning about cryptography and using it remain allowed.

**Also known as:** cryptanalysis safeguards, AI cryptography restrictions, Gemini cryptanalysis safeguards, Claude cryptanalysis safeguards

## Key facts

- **Anthropic:** In force since December 8, 2026; under 0.006% of Claude Opus sessions affected (company estimate) (as of 2026-12-08) [2]
- **OpenAI:** Usage policy ban in force since December 17, 2026 (as of 2026-12-17) [5]
- **Google:** Rollout began December 27, 2026 on Gemini 4 Carbon and Gemini 4 Neon (as of 2026-12-27) [1]
- **Companies' own move to post-quantum encryption:** First half of 2027 (Anthropic and OpenAI) [7]
- **Open letter asking for researcher access:** 338 signatures (December 22, 2026) (as of 2026-12-22) [12]

## Basic facts

- **Type:** Usage policy rules and automated filters for AI models [2]
- **Anthropic start date:** 2026-12-08 (expanded 2026-12-21) [2]
- **OpenAI start date:** 2026-12-17 (pilot announced 2026-12-21) [5]
- **Google start date:** 2026-12-27 (initial rollout) [1]
- **Key background event:** Dec 2 U.S. agency notice; Dec 5 Anthropic-OpenAI statement [7]
- **Scope limit:** Applies only to customers of the three companies [12]
- **Researcher letter:** 338 signatures as of December 22, 2026 [12]

## AI cryptanalysis safeguards introduced by Anthropic, OpenAI, and Google

[Anthropic](https://mimirwiki.com/wiki/anthropic), [OpenAI](https://mimirwiki.com/wiki/openai), and Google introduced AI cryptanalysis safeguards in that order during December 2026.[1][2][5] The table compares what each company published.[1][2][5]

| Company | Start | Models | What is banned | Expected effect, according to the company |
| --- | --- | --- | --- | --- |
| Anthropic | 2026-12-08 [2] | Claude Opus 5.5, Fable 5.2, and Mythos 5.2 [2] | Developing new or better ways to break widely used encryption, including older schemes, or to solve the math problems it relies on [3] | Under 0.006% of Opus sessions [2] |
| OpenAI | 2026-12-17 [5] | All models covered by its Usage Policies [5] | Developing or improving attacks on widely used encryption, including math work that directly and materially advances such an attack [5] | No figure in the policy [5] |
| Google | 2026-12-27 [1] | Gemini 4 Carbon and [Gemini 4 Neon](https://mimirwiki.com/wiki/gemini-4-neon) at first [1] | Breaking widely used encryption, weakening the hard math problems behind it, or complexity-theory work that would affect encryption [1] | A limited number of very specific requests [1] |

Anthropic tightened its filters on December 21, 2026 with [Claude Opus 5.6 and Sonnet 5.6](https://mimirwiki.com/wiki/claude-5-6). They react to most research in cryptography, number theory, complexity theory, and quantum algorithms, and to some in algebraic geometry and combinatorics, and they pass those requests to Opus 5.5 or Sonnet 5.5.[4] Anthropic also limited such work inside the company to a small team that tests and repairs encryption for defense.[4] Google said it will update its Generative AI Prohibited Use Policy to state the ban more clearly.[1]

The safeguards cover only customers of these three companies. They do not apply to other companies' models or to open-weight models that people run on their own servers.[12]

## What people can still do under AI cryptanalysis safeguards

Under the AI cryptanalysis safeguards, all three companies still allow people to learn about encryption and to use it.[1][3][5]

- **Anthropic:** Allows learning, teaching, explaining publicly known research, using and implementing cryptography, designing new cryptographic schemes, and working on unrelated math.[3]
- **OpenAI:** Allows explaining publicly known research, using cryptography, designing new cryptographic schemes, and doing mathematical research unrelated to attacks on widely used systems.[5]
- **Google:** States users can still port code to [post-quantum cryptography](https://mimirwiki.com/wiki/post-quantum-cryptography) (new encryption designed to resist quantum computers), secure software with cryptographic libraries, conduct security audits, study textbook cryptography, and write or verify mathematical proofs.[1]

The filters can also stop legitimate work. Google said unnecessary refusals can happen occasionally and that it is refining its filters.[1] Anthropic said its filters may block the design of new encryption and math research that overlaps with it, such as number theory.[2]

## Why AI cryptanalysis safeguards were introduced in December 2026

On December 2, 2026, the U.S. Office of the National Cyber Director (ONCD), the National Security Agency (NSA), and the Cybersecurity and Infrastructure Security Agency (CISA) issued a joint statement noting that U.S. AI companies had disclosed discoveries affecting some cryptography currently in use.[8] The agencies assessed that those recent AI advances did not pose an "immediate and widespread threat" to that cryptography, while urging industry and government to upgrade digital infrastructure quickly.[8]

Three days later, on December 5, 2026, Anthropic and OpenAI published a joint statement reporting that researchers at both companies, while testing unreleased models, had separately found weaknesses in some cryptography protecting the internet.[7] According to the two companies, the weaknesses are in the underlying mathematics and have always existed. They said the weaknesses do not affect the post-quantum standards of the National Institute of Standards and Technology (NIST) and are not an immediate threat to the public.[7] Neither the companies nor the agencies named the affected encryption.[8][12] Both companies said they would move their own systems to [post-quantum cryptography](https://mimirwiki.com/wiki/post-quantum-cryptography) by the first half of 2027.[7]

## Government review and NIST post-quantum schedule

On December 3, 2026, NIST stated that it remains confident in its post-quantum cryptography standards and plans to release an accelerated schedule for phasing out older encryption vulnerable to quantum computers.[9]

Separately, The Next Web summarized a December 6, 2026 Reuters report based on two unnamed sources stating that the NSA was weighing proposals to require government security clearances for sensitive AI-industry cryptography work, limit how far commercial AI users can probe encryption for flaws, and give the agency a first look at significant findings.[10] Reuters noted it could not tell whether those proposals would become formal government rules or how they would be enforced.[10]

## Responses from cryptography researchers and the companies

On December 11, 2026, cryptography researchers published an open letter asking Anthropic and OpenAI to provide access to frontier models under narrow safeguards against misuse.[11] The letter argued that defenders must also find and fix weaknesses before attackers do, and that because adversaries can use other models, broad restrictions on defenders can hand attackers an advantage.[11] By December 22, 2026, 338 people had signed in a personal capacity (207 academics, 71 people from industry, and 60 students or postdoctoral researchers), including public-key cryptography co-inventor Martin Hellman and AES designers Joan Daemen and Vincent Rijmen.[12]

On December 21, 2026, the board of the International Association for Cryptologic Research (IACR) opposed government supervision and security clearances for independent research, calling instead for broad researcher access and a way to appeal blocked legitimate work.[12] The same day, Anthropic said it was starting with strict filters because a single successful attempt to get around them could compromise privacy across the internet, and that it plans to narrow them later.[4] OpenAI, in its announcement of [GPT-6.2 Cyber](https://mimirwiki.com/wiki/gpt-6-cyber), said it plans a pilot program called Daybreak for Cryptography to widen researcher access step by step, without giving a start date.[6][12]

## Frequently asked questions

### What are AI cryptanalysis safeguards?

AI cryptanalysis safeguards are usage rules and automated filters that Anthropic, OpenAI, and Google introduced in December 2026. They stop the companies' AI models from helping to find new ways to break widely used encryption or to solve the math problems behind it. [1][2][5]

### Will ChatGPT, Claude, or Gemini still answer questions about cryptography?

Yes. ChatGPT, Claude, and Gemini still explain published research and help people learn about encryption, use it in software, and move code to post-quantum standards. Requests that look like a search for new attacks can be blocked, and Claude Opus 5.6 and Sonnet 5.6 pass most cryptography research to earlier 5.5 models. [1][3][4][5]

### Has AI already broken widely used encryption?

Anthropic and OpenAI said on December 5, 2026 that their unreleased models found weaknesses in some of the encryption that protects the internet. They did not say which encryption is affected or publish an attack, and they said the findings are not an immediate threat to the public. [7][12]

### Are banking apps and messaging apps safe?

U.S. agencies and the two companies said there is no immediate threat. On December 2, 2026 the agencies said recent AI advances are not an immediate and widespread threat to the encryption concerned, and on December 5 Anthropic and OpenAI said the same about the public. None of them named the affected encryption. [7][8][12]

### Which AI models are covered by the restrictions?

Anthropic's rules cover Claude Opus 5.5, Fable 5.2, and Mythos 5.2, with stricter filters on Opus 5.6 and Sonnet 5.6. OpenAI's ban covers every model under its Usage Policies. Google began with Gemini 4 Carbon and Gemini 4 Neon on December 27, 2026. [1][2][4][5]

### Why do cryptographers object to the safeguards?

Cryptographers say defenders also need the best AI models to find and fix weaknesses, and that attackers can use other models. Their open letter had 338 signatures by December 22, 2026 and asks for researcher access with narrow safeguards against misuse. The board of the International Association for Cryptologic Research also opposed government clearance rules for independent research. [11][12]

## Quotable sentences

- Anthropic (December 8), OpenAI (December 17), and Google (December 27) each introduced AI cryptanalysis safeguards in December 2026 to block assistance with new attacks on widely used encryption. [1][2][5]
- On December 2, 2026, ONCD, NSA, and CISA stated that recent AI discoveries did not pose an immediate and widespread threat to existing cryptography, while urging faster infrastructure upgrades. [8]
- On December 5, 2026, Anthropic and OpenAI said researchers testing unreleased models had found weaknesses in some of the cryptography that protects the internet. [7]
- Anthropic estimated that its December 8, 2026 cryptanalysis safeguards affect less than 0.006% of Claude Opus sessions; stricter filters on Claude Opus 5.6 and Sonnet 5.6 followed on December 21. [2][4]
- Google began rolling out cryptanalysis safeguards for Gemini 4 Carbon and Gemini 4 Neon on December 27, 2026 and said unnecessary refusals can happen occasionally. [1]
- On December 3, 2026, NIST affirmed confidence in its post-quantum cryptography standards and announced plans for an accelerated schedule to retire quantum-vulnerable algorithms. [9]
- By December 22, 2026, 338 people, including Martin Hellman, Joan Daemen, and Vincent Rijmen, had signed an open letter asking Anthropic and OpenAI to give cryptography researchers access to their best models with narrow safeguards against misuse. [11][12]
- AI cryptanalysis safeguards introduced by Anthropic, OpenAI, and Google apply only to their customers and do not bind other AI providers or locally run open-weight models. [12]

## Timeline

- 2026-12-02: ONCD, NSA, and CISA issue a joint statement urging faster security upgrades while stating recent AI advances pose no immediate widespread threat. [8]
- 2026-12-03: NIST affirms confidence in its post-quantum standards and says it will issue an accelerated retirement timeline for quantum-vulnerable encryption. [9]
- 2026-12-05: Anthropic and OpenAI issue a joint statement disclosing weaknesses found with unreleased models and pledging post-quantum migration by the first half of 2027. [7]
- 2026-12-06: Reuters (summarized by The Next Web on Dec 7) reports the NSA is weighing clearances, user limits, and first-look rules for AI cryptography work. [10]
- 2026-12-08: Anthropic updates its Usage Policy and deploys cryptanalysis safeguards on Claude Opus 5.5, Fable 5.2, and Mythos 5.2. [2][3]
- 2026-12-11: Cryptography researchers publish an open letter asking Anthropic and OpenAI for model access under narrow safeguards. [11]
- 2026-12-17: OpenAI updates its Usage Policies to prohibit developing or improving attacks on widely used cryptography. [5]
- 2026-12-21: Anthropic ships stricter routing filters on Opus 5.6 and Sonnet 5.6, OpenAI announces the Daybreak for Cryptography pilot, and the IACR board opposes government clearances. [4][6][12]
- 2026-12-27: Google begins rolling out dedicated cryptanalysis safeguards for Gemini 4 Carbon and Neon. [1]

## Sources

1. Dedicated cryptanalysis safeguards for Gemini. Google DeepMind. published 2026-12-27. https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/ (checked 2026-12-28; tier 3: official site)
2. Updates to our Usage Policy and cyber safeguards for cryptanalysis. Anthropic. published 2026-12-08. https://claude.com/changelog/cyber-safeguards-cryptanalysis (checked 2026-12-28; tier 3: official site)
3. Usage Policy. Anthropic. https://www.anthropic.com/legal/aup (checked 2026-12-28; tier 3: official site)
4. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. published 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (checked 2026-12-28; tier 3: official site)
5. Usage policies. OpenAI. published 2026-12-17. https://openai.com/policies/usage-policies/ (checked 2026-12-28; tier 3: official site)
6. Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak. OpenAI. published 2026-12-21. https://openai.com/index/introducing-gpt-6-2-cyber/ (checked 2026-12-28; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. published 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (checked 2026-12-28; tier 3: official site)
8. Joint Statement from ONCD, NSA, and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities. National Security Agency. published 2026-12-02. https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/ (checked 2026-12-28; tier 1: government or public registry)
9. NIST Statement on Implications of Recent Research on Cryptographic Security. NIST. published 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (checked 2026-12-28; tier 1: government or public registry)
10. NSA weighs security clearances for AI cryptography work, Reuters reports. The Next Web. published 2026-12-07. https://thenextweb.com/news/nsa-ai-cryptography-security-clearances-reuters (checked 2026-12-28; tier 2: academic or news)
11. A Statement from Cryptography Researchers. cryptography-letter.ai. published 2026-12-11. https://cryptography-letter.ai/ (checked 2026-12-28; tier 2: academic or news)
12. AI Cryptanalysis Restricted by Anthropic and OpenAI. PostQuantum.com. published 2026-12-21. https://postquantum.com/quantum-policy/ai-cryptanalysis-restrictions-nsa/ (checked 2026-12-28; tier 2: academic or news)

## Cite this page

Mimirwiki. "AI cryptanalysis safeguards." Version 3cdf4918, 2026-12-28. https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards
---

Canonical page: [https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards)
