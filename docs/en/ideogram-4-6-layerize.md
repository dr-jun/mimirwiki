---
title: "Ideogram 4.6 Layerize"
subtitle: "Image-decomposition model and API that splits flat designs into editable layers"
canonical_url: https://mimirwiki.com/wiki/ideogram-4-6-layerize
language: en
page_class: entity
revision_sha256: 9f57565e0396097a55a0e85bbc558a60c642112c81f04b3aa0ee4d1000996016
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/wiki/ideogram-4-6-layerize.md
  txt: https://mimirwiki.com/wiki/ideogram-4-6-layerize.txt
  json: https://mimirwiki.com/wiki/ideogram-4-6-layerize.json
  jsonld: https://mimirwiki.com/wiki/ideogram-4-6-layerize.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize
  ja: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize
  zh: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize
  es: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize
  de: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize
  fr: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize
  pt: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize
  ru: https://mimirwiki.com/ru/wiki/ideogram-4-6-layerize
  it: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize
  hi: https://mimirwiki.com/hi/wiki/ideogram-4-6-layerize
  ar: https://mimirwiki.com/ar/wiki/ideogram-4-6-layerize
---

> Canonical page: [https://mimirwiki.com/wiki/ideogram-4-6-layerize](https://mimirwiki.com/wiki/ideogram-4-6-layerize)

# Ideogram 4.6 Layerize

> Ideogram 4.6 Layerize is an image-decomposition model and API from Ideogram, released on 2026-12-22, that breaks a flat JPEG, PNG, or WebP image (up to 50 MB) into a filled-in background and transparent object layers with coordinates and stacking order. Optional `editable_text=true` extracts supported lettering as editable text layers, though full-design SVG output is not guaranteed.

Ideogram 4.6 Layerize is an image-decomposition model and API released by Toronto-based generative AI company Ideogram on 2026-12-22. It splits a single flattened raster image (JPEG, PNG, or WebP, up to 50 MB) into a reconstructed background and separate transparent foreground object layers with positional metadata. Text remains embedded in image layers by default, while setting `editable_text=true` extracts reconstructible lettering as editable text layers. Ideogram also distributes the model through its web application and third-party API platforms such as Runware.

**Also known as:** Ideogram Layerize, Ideogram 4.6

## Key facts

- **Release date:** 2026-12-22 [6]
- **API endpoint:** POST /v2/design/layerize/ideogram-4-6 [2]
- **Maximum input file:** 50 MB (JPEG, PNG, or WebP) [2]
- **API pricing (api-pricing table):** Not listed on /features/api-pricing (as of 2026-12-24); model page states $0.04 + $0.03 per foreground layer, capped at $0.94 (as of 2026-12-24) [1]
- **Editable text default:** false (text stays in image layers unless enabled) [2]

## Basic facts

- **Developer:** Ideogram, Inc. (Toronto, Canada) [1]
- **Type:** Image-decomposition model and API [2]
- **Released:** 2026-12-22 [6]
- **API endpoint:** POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6 [2]
- **Input formats & limit:** JPEG, PNG, WebP (maximum 50 MB) [2]
- **HTML export endpoint:** GET /v2/design/html/{layerize_id} [2]
- **SVG output:** Per-text-layer svg_url when available; full-design SVG not guaranteed [2]
- **API pricing status:** No 4.6 Layerize row on api-pricing page; model page lists $0.04/image + $0.03/foreground layer (cap $0.94) (as of 2026-12-24) [4]
- **Third-party availability:** Runware model API catalog (as of 2026-12-24) [5]

## Overview of Ideogram 4.6 Layerize and Ideogram

Ideogram 4.6 Layerize is an image-decomposition model released by Ideogram, Inc. on 2026-12-22 for splitting finished flat graphics into structured layers without requiring the original layered source file.[1][6] Ideogram positions the model for workflows such as adapting advertising assets, translating headlines, rearranging poster elements, and separating objects from flat artwork.[1] Alongside Ideogram's own web application and API, the model appears in third-party model API documentation including Runware.[1][5]

Ideogram was launched in Toronto in August 2023 by former Google Brain researchers led by chief executive Mohammad Norouzi.[8] In August 2023, Andreessen Horowitz and Index Ventures led Ideogram's seed financing, with AIX Ventures, Golden Ventures, and Two Small Fish Ventures also participating; law firm Osler, Hoskin & Harcourt and Semiconductor Reports reported the seed round at $22.3 million, while Private Equity International reported a $16.5 million seed deal.[7][8][9] In March 2024, Semiconductor Reports reported that Ideogram closed an $80 million Series A led by Andreessen Horowitz alongside Index Ventures, Redpoint Ventures, Pear VC, and SV Angel.[8]

## Ideogram 4.6 Layerize API specification and outputs

According to the Ideogram v2 API reference, requests are sent as `multipart/form-data` to `POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6` with an `Api-Key` authentication header.[2] Source files may be supplied as JPEG, PNG, or WebP images up to 50 MB.[2] An optional `prompt` field instructs the model on which objects or effects to separate or keep grouped (such as keeping a bottle label attached to the bottle or keeping a bicycle's shadow), and omitting `prompt` lets the model choose layers automatically.[1][2]

The API specification documents the following core parameters and output behaviors:[2]

- **Editable text (`editable_text`):** Defaults to `false`, leaving all lettering inside raster image layers. Setting `editable_text=true` returns reconstructible text as editable text layers containing words, font details, layout, fill color, and coordinates; lettering that cannot be rebuilt stays inside an image layer.[2]
- **Synchronous and asynchronous modes:** By default, the endpoint waits and returns the layered design in `data[0]`. Setting `async=true` or supplying an HTTPS `webhook_url` (signed with Ed25519) returns a `generation_id` for polling `GET /v2/generations/{generation_id}`. A `dry_run=true` query parameter validates and prices a request without generating or billing.[2]
- **Structured layer document (`schema_version: 1`):** Each completed response describes canvas pixel dimensions (`canvas.width`, `canvas.height`) and an ordered `layers` array drawn from back to front (`image`, `text`, and `container` types) using pixel bounding boxes (`box.x`, `box.y`, `box.width`, `box.height`) and optional rotation degrees.[2]
- **HTML and SVG exports:** Passing `data[0].layerize_id` to `GET /v2/design/html/{layerize_id}` downloads a standalone HTML file containing images and fonts. Individual `text` layers may include an expiring `svg_url` for that text layer alone; while a separate `data[0].svg_url` may appear for the full design, Ideogram's API documentation explicitly states that Ideogram 4.6 does not guarantee a full-design SVG.[2]

Ideogram also maintains a separate Studio documentation page for `Layerize text`, which explicitly refers to beta text-only extraction powered by Ideogram 3.0 in the API rather than the full object-and-background decomposition of Ideogram 4.6 Layerize.[3]

## Ideogram 4.6 Layerize pricing information

As of 2026-12-24, Ideogram's centralized API pricing table (`ideogram.ai/features/api-pricing`) does not list a row for `/v2/design/layerize/ideogram-4-6`.[4] That pricing table lists only earlier Layerize endpoints.[4]

| Endpoint / listing | Source page | Listed rate (as of 2026-12-24) | Scope |
| --- | --- | --- | --- |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/features/api-pricing` | Not listed in table | Ideogram 4.6 Layerize (unconfirmed on centralized pricing table) [4] |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/models/ideogram-4.6-layerize/` | $0.04 per image + $0.03 per foreground layer, capped at $0.94 | Same stated rate at 1K and 2K; stops billing after 30 foreground layers [1] |
| `/v2/design/layerize/ideogram-3` (`Layerize Text`) | `ideogram.ai/features/api-pricing` | US $0.09 | Earlier Ideogram 3.0 text-layer endpoint [4] |
| `Layerize (v1 endpoint)` | `ideogram.ai/features/api-pricing` | US $0.09 | Legacy v1 endpoint [4] |

On the Ideogram 4.6 Layerize model page, Ideogram also illustrates a 1,000-ad scenario with eight foreground layers each at $280 ($0.28 per image), compared against its own estimates for Nano Banana 3 ($0.4536+) and Seedream 5.5 ($0.323).[1] Because those comparisons rely on Ideogram's stated per-layer formula and assumptions about competing models' billing units, independent billing verification for Ideogram 4.6 Layerize across all workloads is not listed in the centralized pricing table.[1][4]

## Reported benchmarks and independent testing of Ideogram 4.6 Layerize

On its official product page, Ideogram reports several internal and cited metrics for Ideogram 4.6 Layerize at 2K resolution.[1] Those figures are company-reported or company-cited rather than independently replicated under uniform conditions:[1]

- **Reliability and latency (Ideogram internal test):** Across 75 2K test images, Ideogram reports that Layerize returned layers for 75 requests (100%), compared with 72 for Nano Banana 3 (96%) and 70 for Seedream 5.5 (93.3%).[1] Ideogram notes that its stated ~37-second Layerize processing time comes from a separate post-optimization update and cautions that the timings do not establish a head-to-head speed ratio against the earlier competitor medians (111.6 seconds for Nano Banana 3 and 112.8 seconds for Seedream 5.5 across 67 shared images).[1]
- **Human preference (Rapidata benchmark cited by Ideogram):** Ideogram cites a 2026-12-21 Rapidata evaluation of roughly 125,000 responses across seven models, reporting an overall score of 1117 (±16) for Layerize versus 1085 (±16) for Seedream 5.0 Pro.[1]
- **Internal poster example:** In a single railway poster selected from 57 internal images, Ideogram reports 26 extracted layers and a reconstruction score of 4.33 out of 5.[1]

Outside Ideogram, developer Ivan Murzak published hands-on game-art tests on AI Game Dev on 2026-12-23, running six 2K calls across four flat images generated with Ideogram 4.6.[6] Each run took 42 to 99 seconds including upload, queue, and download, totaling $1.71 at list price.[6] A game menu mockup separated cleanly into 13 foreground layers, with all seven text items read accurately and six matched to the Cinzel font, while a side-scroller scene yielded a usable two-plane parallax split (0.44% of pixels differed by more than roughly 10% after restacking).[6] On finer requested cuts, however, the cliff planes tore with holes, and a character-rig test was reported as unusable due to ragged edges, flat hidden patches, a missing arm behind a shield, and a neck gap.[6] The test also noted that a 2048 × 1152 input returned on a 2730 × 1536 output canvas, and that matched fonts (such as Lilita One on a banner) approximate rather than recover the original logo font.[6]

## Known limitations of Ideogram 4.6 Layerize

Ideogram's own documentation notes that hidden background regions revealed when an object moves are AI-estimated fills rather than recovered original pixels, advising manual review of fine details and shadows especially under heavy occlusion.[1] Likewise, text extraction with `editable_text=true` leaves stylized or unrecoverable lettering baked into raster image layers rather than guaranteeing conversion of every character.[2]

The independent AI Game Dev review adds that Ideogram 4.6 Layerize handled objects with clear outlines more reliably than invented cuts across soft edges or mist, and noted small stray artifacts on a plain background during its character test.[6] It also emphasized reading canvas dimensions from the API response rather than assuming they match input pixel dimensions.[6] As of 2026-12-24, broad multi-model third-party benchmark results specifically testing Ideogram 4.6 Layerize beyond Ideogram's cited Rapidata summary and single-author trials have not been confirmed.[1][6]

## Frequently asked questions

### What does Ideogram 4.6 Layerize do?

Ideogram 4.6 Layerize takes a single flattened JPEG, PNG, or WebP image (up to 50 MB) and splits it into an AI-reconstructed background plus separate transparent foreground layers with pixel coordinates and paint order. With `editable_text=true`, reconstructible lettering is also returned as editable text layers. [1][2]

### Does Ideogram 4.6 Layerize keep text editable by default?

No. In the v2 API, `editable_text` defaults to `false`, meaning text stays inside image layers unless you explicitly set `editable_text=true`. Lettering that the model cannot reconstruct stays in image layers even when the option is enabled. [2]

### Can Ideogram 4.6 Layerize export a full layered design as SVG or HTML?

Yes for HTML: you can download a standalone HTML file via `GET /v2/design/html/{layerize_id}`. For SVG, individual text layers can provide an expiring `svg_url`, but Ideogram's API documentation explicitly states that Ideogram 4.6 does not guarantee a full-design SVG. [2]

### What is the official API price for Ideogram 4.6 Layerize?

As of 2026-12-24, `/v2/design/layerize/ideogram-4-6` is not listed on Ideogram's centralized API pricing table (`ideogram.ai/features/api-pricing`), which only lists older `ideogram-3` and v1 Layerize entries at $0.09. Separately, Ideogram's official model page states $0.04 per image plus $0.03 per foreground layer, capped at $0.94 after 30 foreground layers. [1][4]

### How well does Ideogram 4.6 Layerize handle complex edits like character rigging?

In independent game-art tests published on AI Game Dev on 2026-12-23, the model separated clear UI mockups and simple foreground objects effectively, but produced unusable results when asked to cut a character into riggable parts or split mist-covered cliffs into multiple planes. [6]

## Quotable sentences

- Ideogram released Ideogram 4.6 Layerize on 2026-12-22 to split flat images into a reconstructed background and transparent foreground layers. [1][6]
- The Ideogram 4.6 Layerize API endpoint (`POST /v2/design/layerize/ideogram-4-6`) accepts JPEG, PNG, or WebP files up to 50 MB. [2]
- In the Ideogram 4.6 Layerize API, `editable_text` defaults to `false`, leaving text in raster image layers unless explicitly enabled. [2]
- Ideogram's API documentation states that Ideogram 4.6 Layerize supports standalone HTML download via `GET /v2/design/html/{layerize_id}` and per-text-layer SVG links, but does not guarantee a full-design SVG. [2]
- As of 2026-12-24, `/v2/design/layerize/ideogram-4-6` does not appear on `ideogram.ai/features/api-pricing`, while the official model page states $0.04 per image plus $0.03 per foreground layer up to $0.94. [1][4]
- Ideogram reports that a 2026-12-21 Rapidata evaluation (~125,000 responses across seven models) scored Ideogram 4.6 Layerize at 1117 (±16). [1]

## Timeline

- 2023-08-24: Ideogram launches its generative AI platform in Toronto with seed funding led by Andreessen Horowitz and Index Ventures. [7][9]
- 2024-03-01: Semiconductor Reports covers Ideogram closing an $80 million Series A round led by Andreessen Horowitz. [8]
- 2026-12-21: Date cited by Ideogram for the Rapidata human evaluation comparing seven image-layering models. [1]
- 2026-12-22: Ideogram introduces Ideogram 4.6 Layerize. [6]
- 2026-12-23: AI Game Dev publishes hands-on game-art tests of Ideogram 4.6 Layerize at 2K resolution. [6]

## Sources

1. Ideogram 4.6 Layerize | Scale creative production. Ideogram. https://ideogram.ai/models/ideogram-4.6-layerize/ (checked 2026-12-24; tier 3: official site)
2. Layerize a design with Ideogram 4.6 Layerize | Ideogram API Docs. Ideogram. https://developer.ideogram.ai/v2/api-reference/images/layerize/ideogram-4-6 (checked 2026-12-24; tier 3: official site)
3. Text and Layers | Ideogram Docs. Ideogram. https://docs.ideogram.ai/edit/text-and-layers (checked 2026-12-24; tier 3: official site)
4. Ideogram API Pricing: Per-Image Rates for Every Model | Ideogram. Ideogram. https://ideogram.ai/features/api-pricing (checked 2026-12-24; tier 3: official site)
5. Ideogram 4.6 Layerize API | Runware Docs. Runware. published 2026-12-22. https://runware.ai/docs/models/ideogram-4-6-layerize (checked 2026-12-24; tier 3: official site)
6. Ideogram 4.6 Layerize: Turn Flat Game Art into Layers for Parallax, UI and Banners. AI Game Dev. published 2026-12-23. https://ai-game.dev/blog/ideogram-4-6-layerize-game-art-layers (checked 2026-12-24; tier 2: academic or news)
7. Generative AI startup Ideogram AI launches, closes $16.5m seed deal. Private Equity International. published 2023-08-25. https://www.privateequityinternational.com/generative-ai-startup-ideogram-ai-inks-16-5m-seed/ (checked 2026-12-24; tier 2: academic or news)
8. Toronto based Ideogram Closes Huge $80 Million Series A. Semiconductor Reports. published 2024-03-01. https://www.semiconductorreports.com/p/toronto-based-ideogram-closes-huge (checked 2026-12-24; tier 2: academic or news)
9. Ideogram (Seed Financing Summary). Osler, Hoskin & Harcourt LLP. published 2023-08-24. https://www.osler.com/en/about-us/representative-work/ideogram/ (checked 2026-12-24; tier 2: academic or news)

## Cite this page

Mimirwiki. "Ideogram 4.6 Layerize." Version 9f57565e, 2026-12-24. https://mimirwiki.com/wiki/ideogram-4-6-layerize
---

Canonical page: [https://mimirwiki.com/wiki/ideogram-4-6-layerize](https://mimirwiki.com/wiki/ideogram-4-6-layerize)
