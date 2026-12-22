---
title: "Proton Translate"
subtitle: "Privacy-focused web translator powered by Lumo AI across 75 languages"
canonical_url: https://mimirwiki.com/wiki/proton-translate
language: en
page_class: entity
revision_sha256: 4049e8899363733385d4618b6ddb0a53c51fded5b7e3180636c268e942defd83
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/proton-translate.md
  txt: https://mimirwiki.com/wiki/proton-translate.txt
  json: https://mimirwiki.com/wiki/proton-translate.json
  jsonld: https://mimirwiki.com/wiki/proton-translate.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/proton-translate
  ja: https://mimirwiki.com/ja/wiki/proton-translate
  zh: https://mimirwiki.com/zh/wiki/proton-translate
  es: https://mimirwiki.com/es/wiki/proton-translate
  de: https://mimirwiki.com/de/wiki/proton-translate
  fr: https://mimirwiki.com/fr/wiki/proton-translate
  pt: https://mimirwiki.com/pt/wiki/proton-translate
  ru: https://mimirwiki.com/ru/wiki/proton-translate
  it: https://mimirwiki.com/it/wiki/proton-translate
  hi: https://mimirwiki.com/hi/wiki/proton-translate
  ar: https://mimirwiki.com/ar/wiki/proton-translate
---

> Canonical page: [https://mimirwiki.com/wiki/proton-translate](https://mimirwiki.com/wiki/proton-translate)

# Proton Translate

> Free users without an account can translate up to 2,000 characters at a time, registered free users up to 5,000, and paid Proton users up to 10,000, while the API costs 5 credits ($5) per 1 million characters via Lumo API credits. Proton encrypts data in transit, runs Lumo in Switzerland and Europe, keeps no server-side request logs, and does not train AI models on user inputs. However, because Lumo's servers must decrypt content to translate it, the service is not end-to-end encrypted.

Proton Translate is a web-based machine translation service launched by Proton on December 21, 2026, powered by its Lumo AI assistant. It supports 75 languages across text, voice dictation, images, and documents (PDF, Word, PowerPoint) with browser-side layout rebuilding and a developer API compatible with Google Translate and DeepL.

**Also known as:** Proton Translate API, translate.proton.me

## Key facts

- **Launch date:** December 21, 2026 (web only) [1]
- **Engine & languages:** Lumo AI; 75 languages [1]
- **Char limits:** 2,000 / 5,000 / 10,000 per request [1]
- **API pricing:** 5 credits ($5) / 1M characters [1]
- **Encryption caveat:** Not E2EE (server decrypts to translate) [5]

## Basic facts

- **Service:** Proton Translate [2]
- **Developer:** Proton [1]
- **Launch date:** December 21, 2026 [1]
- **Platform:** Web (translate.proton.me); API [1]
- **AI backend:** Lumo (Swiss & European infrastructure) [1]
- **Languages:** 75 languages [1]
- **Document formats:** Photos/images, PDF, Word, PowerPoint [1]
- **API compatibility:** Google Translate & DeepL API compatible [1]

## Proton Translate overview and features

Launched on **December 21, 2026**, **Proton Translate** brings machine translation to **75 languages** on the web at `translate.proton.me`, powered by Proton's **Lumo** AI assistant.[1][2][3][4] Beyond typed or pasted text (with automatic language detection), it supports **voice dictation** transcription, images, **PDF**, **Word**, and **PowerPoint** files, displaying translated documents side by side in their original layout.[1]

Controls include **Careful mode** (allocating extra Lumo analysis time for complex text), **Style** options (natural vs. literal phrasing, formality level, gender preferences, and custom audience context), and consistent terminology tracking across longer documents.[1]

## Proton Translate privacy model and E2EE caveat

Proton states that the browser encrypts text or files before transmission, sends them to **Lumo infrastructure in Switzerland and Europe** governed by Swiss privacy laws, returns encrypted output, and rebuilds document layouts in **browser memory without writing files to disk**.[1][6] Proton also updated its Privacy Policy on December 21, 2026, adding a dedicated Proton Translate Policy reference, promising **no server-side request logs** and **no AI model training** on submitted content.[1][2][7]

As **Superpower Daily** highlighted, however, **Lumo's server still decrypts the input to translate it** before re-encrypting the result, meaning Proton Translate is **not end-to-end encrypted** in the strict sense of zero-server-access cryptography.[5]

## Proton Translate tiers and developer API

Proton structures per-request character limits across three web tiers (with anti-abuse rate limits), alongside a developer API sharing the **Lumo API credit balance**:[1][3][4]

| Tier / Access | Limit or price | Notes |
| --- | --- | --- |
| No account (web) | Up to 2,000 chars | Free, no sign-up required |
| Free Proton account | Up to 5,000 chars | Anti-abuse rate limits apply |
| Any paid Proton plan | Up to 10,000 chars | Highest web character tier |
| Developer API | 5 credits ($5) / 1M chars | Google Translate & DeepL compatible |

In a **self-conducted blind test** reported by Proton across **13 language pairs** and **187 head-to-head comparisons** (rated 1 to 5), participants preferred Proton Translate outputs **more than twice as often** as Google Translate.[1] Dedicated mobile apps are not available at launch, though Proton said it may build them if interest warrants.[1]

## Proton Translate unconfirmed items

As of December 22, 2026, **independent third-party translation quality benchmarks** beyond Proton's own 187-comparison blind test, **exact per-minute or daily anti-abuse rate limits**, **mobile app release timelines**, and **third-party security audit reports** covering the Lumo server decryption path have not been published in the reviewed sources.[1][5]

## Frequently asked questions

### When did Proton Translate launch and how many languages does it support?

Proton Translate launched on December 21, 2026, on the web and supports 75 languages across text, voice dictation, images, PDF, Word, and PowerPoint files. [1][3]

### Is Proton Translate end-to-end encrypted?

No. Although your browser encrypts submissions in transit and Proton promises no server-side logs or AI training, Lumo's server must decrypt the text to perform translation before re-encrypting the output back to your browser. [1][5]

### Do I need a Proton account to use Proton Translate?

No. Unregistered visitors can translate up to 2,000 characters at a time for free; a free account raises the limit to 5,000 characters, and paid Proton plans allow up to 10,000 characters. [1][4]

### How much does the Proton Translate API cost?

It costs 5 credits per million characters using the same credit balance as the Lumo API, where $5 translates 1 million characters. It is compatible with both the Google Translate and DeepL APIs. [1]

### Is there a Proton Translate mobile app?

At launch, Proton Translate is web-only. Proton stated it may build dedicated mobile apps if there is sufficient user interest. [1]

## Quotable sentences

- Proton launched Proton Translate on December 21, 2026, powered by Lumo AI across 75 languages on the web. [1][3][4]
- The service translates text, voice dictation, images, PDF, Word, and PowerPoint files, rebuilding document layouts in browser memory without writing to disk. [1]
- Per-request web limits are 2,000 characters (no account), 5,000 (free account), and 10,000 (paid Proton plan). [1][3][4]
- The Proton Translate API is compatible with Google Translate and DeepL APIs and costs 5 credits ($5) per million characters. [1]
- Proton runs Lumo in Switzerland and Europe with no request logs or AI training, but the server must decrypt content to translate it, so it is not end-to-end encrypted. [1][5]
- In Proton's own blind test of 187 comparisons across 13 language pairs, participants preferred Proton Translate more than twice as often as Google Translate. [1]

## Timeline

- 2026-12-21: Proton launches Proton Translate and the Proton Translate API on the web powered by Lumo AI. [1][3][4]
- 2026-12-21: Proton updates its Privacy Policy adding a dedicated Proton Translate Policy reference. [7]

## Sources

1. Proton Translate: Free, private AI translator. Proton. published 2026-12-21. https://proton.me/blog/proton-translate (checked 2026-12-22; tier 3: official site)
2. Proton Translate: private translation with no logs. Proton. https://translate.proton.me/ (checked 2026-12-22; tier 3: official site)
3. Proton takes on Google Translate with a privacy-focused translation service. TechCrunch. published 2026-12-21. https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/ (checked 2026-12-22; tier 2: academic or news)
4. Proton Translate is Free, Private, and Available Now. Thurrott.com. published 2026-12-21. https://www.thurrott.com/a-i/345170/proton-translate-is-free-private-and-available-now (checked 2026-12-22; tier 2: academic or news)
5. Proton launches a privacy-focused translator, but its AI server still reads the content. Superpower Daily. published 2026-12-21. https://superpowerdaily.com/posts/proton-launches-a-privacy-focused-translator-but-its-ai-server-still-reads-the-content (checked 2026-12-22; tier 2: academic or news)
6. About Lumo, the privacy-first AI assistant. Proton. https://proton.me/lumo (checked 2026-12-22; tier 3: official site)
7. Privacy Policy | Proton. Proton. published 2026-12-21. https://proton.me/legal/privacy (checked 2026-12-22; tier 3: official site)

## Cite this page

Mimirwiki. "Proton Translate." Version 4049e889, 2026-12-22. https://mimirwiki.com/wiki/proton-translate
---

Canonical page: [https://mimirwiki.com/wiki/proton-translate](https://mimirwiki.com/wiki/proton-translate)
