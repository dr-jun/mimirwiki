---
title: "Qwen-Image-3.5"
subtitle: "Alibaba's AI model for making and editing images: price and limits"
canonical_url: https://mimirwiki.com/wiki/qwen-image-3-5
language: en
page_class: entity
revision_sha256: 3e971f1c4464d635424b21c62ab7587d23d826ad648fc9c331bbab8de7472c8c
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/qwen-image-3-5.md
  txt: https://mimirwiki.com/wiki/qwen-image-3-5.txt
  json: https://mimirwiki.com/wiki/qwen-image-3-5.json
  jsonld: https://mimirwiki.com/wiki/qwen-image-3-5.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/qwen-image-3-5
  ja: https://mimirwiki.com/ja/wiki/qwen-image-3-5
  zh: https://mimirwiki.com/zh/wiki/qwen-image-3-5
  es: https://mimirwiki.com/es/wiki/qwen-image-3-5
  de: https://mimirwiki.com/de/wiki/qwen-image-3-5
  fr: https://mimirwiki.com/fr/wiki/qwen-image-3-5
  pt: https://mimirwiki.com/pt/wiki/qwen-image-3-5
  ru: https://mimirwiki.com/ru/wiki/qwen-image-3-5
  it: https://mimirwiki.com/it/wiki/qwen-image-3-5
  hi: https://mimirwiki.com/hi/wiki/qwen-image-3-5
  ar: https://mimirwiki.com/ar/wiki/qwen-image-3-5
---

> Canonical page: [https://mimirwiki.com/wiki/qwen-image-3-5](https://mimirwiki.com/wiki/qwen-image-3-5)

# Qwen-Image-3.5

> Qwen-Image-3.5 is an image generation and editing AI model released by Alibaba on December 30, 2026, priced on Alibaba Cloud's Singapore International tier at $0.012 per 1K output image and $0.008 per input photo. Users can combine up to 10 photos in one request and output transparent backgrounds. Alibaba claims unedited regions stay unchanged across more than 100 edits, which has no independent verification yet. Alibaba has not released model weights, so users cannot install it locally.

Qwen-Image-3.5 is an AI model released by Alibaba on December 30, 2026, for creating and editing images. Users describe a scene in text to create a new image or pass existing photos with written instructions to modify them. Alibaba Cloud offers Qwen-Image-3.5 as a hosted API rather than a downloadable file.

**Also known as:** Qwen Image 3.5, qwen-image-3.5

## Key facts

- **Release date:** December 30, 2026 [1]
- **Developer:** Alibaba (Alibaba Cloud Model Studio) [1]
- **Singapore International price:** $0.008 input, $0.012 per 1K output, $0.024 per 2K output (as of 2026-12-30) [1]
- **Maximum reference inputs:** Up to 10 input images per request (as of 2026-12-30) [1]
- **Open weights:** Closed API only; weights not publicly released (as of 2026-12-31) [5]
- **Launch-day editing rank:** 5th on Artificial Analysis (Elo 1,197); tied 3rd on Arena (1,481) (as of 2026-12-30) [6]

## Basic facts

- **Developer:** Alibaba (Qwen team) [5]
- **Service platform:** Alibaba Cloud Model Studio [1]
- **Release date:** December 30, 2026 [1]
- **Model ID:** qwen-image-3.5 [1]
- **Distribution:** Hosted API only (weights not released) (as of 2026-12-31) [5]
- **Input price (Singapore International):** $0.008 per input image (as of 2026-12-30) [1]
- **Output price (Singapore International):** $0.012 (1K) / $0.024 (2K) per image (as of 2026-12-30) [1]
- **Output price (Global & Beijing):** $0.011307 (1K) / $0.022613 (2K) per image (as of 2026-12-30) [1]
- **Maximum output tier:** 2K (about 2,048 pixels) (as of 2026-12-30) [2]
- **Reference images per call:** 1 to 10 images (as of 2026-12-30) [2]
- **Transparent background:** Supported via force_rgba (mutually exclusive with consistent_edit) (as of 2026-12-30) [2]
- **Negative prompt:** Not supported (as of 2026-12-30) [1]
- **Rate limits:** 60 requests per minute; 10 concurrent async tasks (as of 2026-12-30) [1]
- **Output URL retention:** 24 hours (as of 2026-12-30) [2]

## What Qwen-Image-3.5 is

Qwen-Image-3.5 is a unified image generation and editing AI model released by Alibaba on December 30, 2026.[1] Users give written descriptions to generate a new picture, or supply existing photos with text instructions to edit them.[1][2]

Alibaba added Qwen-Image-3.5 to the Alibaba Cloud Model Studio newly released models list on December 30, 2026.[3] Developers call the model through an API, which is a way for other software to send requests to a hosted model.[2] Output resolution comes in 1K (about 1,024 pixels per side) and 2K (about 2,048 pixels per side) tiers.[1][2]

## Qwen-Image-3.5 API pricing and cost examples

Alibaba Cloud Model Studio charges separately for each input photo and each generated output image as of December 30, 2026.[1] The table below lists official per-image rates by deployment scope.[1]

| Scope | Input photo (per image) | 1K output (per image) | 2K output (per image) |
| --- | --- | --- | --- |
| Singapore, International | $0.008 | $0.012 | $0.024 |
| Global (Singapore, Virginia, Hong Kong, Frankfurt, Tokyo) | $0.007067 | $0.011307 | $0.022613 |
| China (Beijing) | $0.007067 | $0.011307 | $0.022613 |

Because each editing round sends an input image back into the model, repeated edits bill the input fee every turn.[2][6] The table below shows sample totals calculated by OrcaRouter using Singapore International rates as of December 30, 2026.[6]

| Task | Estimated cost |
| --- | --- |
| Generate one 1K image from text | $0.012 |
| Edit one photo to a 1K output | $0.020 |
| Combine 10 photos into one 2K output | $0.104 |
| Edit one photo 100 times in sequence (1K) | About $2.00 |

Third-party platforms also offer Qwen-Image-3.5 at separate rates.[5] Venice.ai charges from $0.02 for a 1K output image and $0.03 for a 2K image, adding $0.01 per input photo on edits.[5]

## What Qwen-Image-3.5 can do

Alibaba Cloud documentation lists five main features for Qwen-Image-3.5 in image creation and editing.[1][2]

- **Multi-image fusion:** Users can submit 1 to 10 reference photos in one request to combine people, products, backgrounds, and styles.[1][2]
- **Targeted editing controls:** Users can specify edited areas through region selection, masks, and brush annotations.[1]
- **Transparent backgrounds:** Turning on `force_rgba` produces transparent backgrounds, meaning empty backdrops so products, logos, or icons sit cleanly over other graphics.[1][2]
- **Iterative editing:** Turning on `consistent_edit` switches the model to iterative editing, for changing the same picture several times in a row.[2]
- **Multilingual in-image text:** The model renders text inside images across dozens of languages.[1]

Launch coverage reported by OrcaRouter named ten languages for in-image text: Chinese, English, Japanese, Korean, Spanish, Portuguese, German, French, Arabic, and Hindi.[6] Alibaba claims Qwen-Image-3.5 preserves pixel-level consistency across more than 100 rounds of sequential edits, though no independent verification has been published yet.[1][6]

Both `force_rgba` and `consistent_edit` are turned off by default, and users cannot enable both options in the same request.[2] Generated image URLs stay active for 24 hours, so users must download files promptly.[2] Visible watermarks are off by default.[2]

## Qwen-Image-3.5 limits and how to access it

Qwen-Image-3.5 has several technical and access limits documented by Alibaba Cloud and third-party reviewers as of December 31, 2026.[1][5][6] The largest output tier is 2K, so the model does not produce 4K outputs.[1][5][6] Qwen-Image-3.5 also does not support negative prompts, which are separate instructions telling an AI what to leave out.[1][2]

Alibaba Cloud sets rate limits of 60 requests per minute and 10 concurrent asynchronous tasks across all listed regions.[1] OrcaRouter noted on launch day that Alibaba released no parameter count and no technical report for Qwen-Image-3.5.[6]

Alibaba has not released model weights, the files needed to run a model locally, so users cannot download Qwen-Image-3.5 onto their own computers.[5][6] By contrast, Alibaba's Qwen team previously released weights for Qwen-Image-2.1 on Hugging Face under the Qwen Research License.[4] Users currently access Qwen-Image-3.5 through Alibaba Cloud Model Studio or third-party API hosts such as Venice.ai.[1][3][5]

## Qwen-Image-3.5 launch-day rankings

Independent blind-voting leaderboards published initial rankings for Qwen-Image-3.5 on December 30, 2026, where voters compared unlabeled images side by side.[6] OrcaRouter, an AI model routing service that stated it does not sell Qwen-Image-3.5, reported the launch-day figures below as of December 30, 2026.[6]

| Leaderboard | Category | Rank | Score |
| --- | --- | --- | --- |
| Artificial Analysis | Image Editing | 5th | 1,197 |
| Artificial Analysis | Object-Level Edit (add, remove, replace) | 1st | 1,231 |
| Artificial Analysis | Text-to-Image | 8th | 1,190 |
| Arena | Single-Image Edit | Tied 3rd | 1,481 |
| Arena | Multi-Image Edit | 4th | 1,476 |
| Arena | Text-to-Image | 8th | - |

Scores from Artificial Analysis and Arena use different voter pools and scales, so readers cannot compare their numerical scores directly.[6] On Artificial Analysis, the launch-day image editing rank rested on roughly 6,000 votes, about one-third of older leaders' vote counts, meaning rankings can shift as more votes arrive.[6]

## Frequently asked questions

### What is Qwen-Image-3.5?

Qwen-Image-3.5 is a hosted AI model released by Alibaba on December 30, 2026, for generating images from text and editing existing photos. Users can submit up to 10 reference photos in one request and generate images with transparent backgrounds through Alibaba Cloud Model Studio. [1][2]

### How much does Qwen-Image-3.5 cost per image?

On Alibaba Cloud's Singapore International scope as of December 30, 2026, Qwen-Image-3.5 costs $0.012 per 1K output image, $0.024 per 2K output image, and $0.008 per input photo. Editing one photo to 1K costs $0.020, and Global or Beijing scopes charge $0.007067 per input and $0.011307 per 1K output. [1][6]

### Can Qwen-Image-3.5 make transparent backgrounds?

Qwen-Image-3.5 can generate transparent backgrounds by enabling the force_rgba option for four-channel RGBA output. Users cannot turn on force_rgba and the consistent_edit option in the same API request, and both options default to off. [1][2]

### Can I download Qwen-Image-3.5 and run it on my own computer?

Users cannot download Qwen-Image-3.5 to run locally because Alibaba has not publicly released its model weights as of December 31, 2026. The model is available only through hosted APIs such as Alibaba Cloud Model Studio and Venice.ai, unlike the earlier Qwen-Image-2.1 model. [4][5][6]

### Does Qwen-Image-3.5 keep the rest of a photo unchanged after many edits?

Alibaba claims that Qwen-Image-3.5 keeps untouched areas consistent across more than 100 sequential editing rounds when using consistent_edit. That figure is Alibaba's own claim from launch demos, and no independent multi-round benchmark has verified it as of December 30, 2026. [1][2][6]

### How does Qwen-Image-3.5 rank against other image editors?

As of December 30, 2026, Qwen-Image-3.5 ranked 5th in Artificial Analysis Image Editing (1,197) and 1st in Object-Level Edit (1,231). On Arena, Qwen-Image-3.5 tied for 3rd in Single-Image Edit (1,481). Those launch-day ranks drew about 6,000 votes on Artificial Analysis and may shift as more votes arrive. [6]

## Quotable sentences

- Alibaba released Qwen-Image-3.5 on December 30, 2026, on Alibaba Cloud Model Studio as a unified image generation and editing API. [1][3]
- On Alibaba Cloud's Singapore International scope as of December 30, 2026, Qwen-Image-3.5 charges $0.008 per input image, $0.012 per 1K output image, and $0.024 per 2K output image. [1]
- Qwen-Image-3.5 accepts 1 to 10 reference images per request, caps output at 2K resolution, does not support negative prompts, and limits accounts to 60 requests per minute. [1][2]
- Qwen-Image-3.5 supports transparent RGBA output via force_rgba and sequential editing via consistent_edit, but the two parameters are mutually exclusive and generated URLs expire after 24 hours. [2]
- Alibaba claims Qwen-Image-3.5 maintains pixel-level consistency across more than 100 rounds of sequential edits, a vendor claim without independent verification as of December 30, 2026. [1][6]
- As of December 31, 2026, Alibaba has not released weights for Qwen-Image-3.5, whereas the earlier Qwen-Image-2.1 weights were released on Hugging Face under the Qwen Research License. [4][5][6]
- As of December 30, 2026, OrcaRouter reported Qwen-Image-3.5 at 5th in Artificial Analysis Image Editing (1,197), 1st in Object-Level Edit (1,231), tied 3rd in Arena Single-Image Edit (1,481), and 8th in text-to-image on both leaderboards. [6]

## Timeline

- 2026-12-30: Alibaba releases Qwen-Image-3.5 on Alibaba Cloud Model Studio and third-party APIs. [1][3][5]

## Sources

1. qwen-image-3.5. Alibaba Cloud. published 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5 (checked 2026-12-31; tier 3: official site)
2. Qwen-Image image generation and editing text-to-image image-to-image API calling methods. Alibaba Cloud. published 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-generation-and-editing-api-reference (checked 2026-12-31; tier 3: official site)
3. Explore Qwen3, Wan2.6 & Latest Models on Model Studio. Alibaba Cloud. published 2026-12-31. https://www.alibabacloud.com/help/en/model-studio/newly-released-models (checked 2026-12-31; tier 3: official site)
4. Qwen/Qwen-Image-2.1 · Hugging Face. Qwen. https://huggingface.co/Qwen/Qwen-Image-2.1 (checked 2026-12-31; tier 3: official site)
5. Qwen Image 3.5: Pricing, Specs & Access | Venice. Venice.ai. https://venice.ai/models/qwen-image-3-5 (checked 2026-12-31; tier 2: academic or news)
6. Qwen-Image-3.5 Lands at #5 in Image Editing on Artificial Analysis. OrcaRouter. published 2026-12-30. https://www.orcarouter.ai/blog/qwen-image-3-5-launch-image-editing-rank (checked 2026-12-31; tier 2: academic or news)

## Cite this page

Mimirwiki. "Qwen-Image-3.5." Version 3e971f1c, 2026-12-31. https://mimirwiki.com/wiki/qwen-image-3-5
---

Canonical page: [https://mimirwiki.com/wiki/qwen-image-3-5](https://mimirwiki.com/wiki/qwen-image-3-5)
