---
title: "TinyASR"
subtitle: "Telegram's free speech-to-text model that runs on the device"
canonical_url: https://mimirwiki.com/wiki/tinyasr
language: en
page_class: entity
revision_sha256: a8452b32cadbed8185d7568272fc555d49443e365e33a4d78fe37fd743bebd7e
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/tinyasr.md
  txt: https://mimirwiki.com/wiki/tinyasr.txt
  json: https://mimirwiki.com/wiki/tinyasr.json
  jsonld: https://mimirwiki.com/wiki/tinyasr.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/tinyasr
  ja: https://mimirwiki.com/ja/wiki/tinyasr
  zh: https://mimirwiki.com/zh/wiki/tinyasr
  es: https://mimirwiki.com/es/wiki/tinyasr
  de: https://mimirwiki.com/de/wiki/tinyasr
  fr: https://mimirwiki.com/fr/wiki/tinyasr
  pt: https://mimirwiki.com/pt/wiki/tinyasr
  ru: https://mimirwiki.com/ru/wiki/tinyasr
  it: https://mimirwiki.com/it/wiki/tinyasr
  hi: https://mimirwiki.com/hi/wiki/tinyasr
  ar: https://mimirwiki.com/ar/wiki/tinyasr
---

> Canonical page: [https://mimirwiki.com/wiki/tinyasr](https://mimirwiki.com/wiki/tinyasr)

# TinyASR

> TinyASR is Telegram's free on-device speech-to-text program that keeps voice audio off remote servers. Each pack is about 30 to 38 MiB (Korean is 36.0 MiB) for 75 languages, using about 120 MiB of RAM. It runs on phones, computers, and web browsers. Licensed under Apache License 2.0 (switched from GPL-3.0 on December 29, 2026), it works in commercial apps. All published accuracy and speed figures come from the creator's own tests.

TinyASR is a free speech recognition program released by Telegram that turns spoken words into text directly on a phone or computer. Because it runs locally on the device, it does not send voice audio to a remote server. Its compressed language packs are about 30 to 38 MiB each and cover 75 languages and script variants.

**Also known as:** tinyasr, TelegramMessenger/TinyASR, dkaraush/tinyasr, tinylid

## Key facts

- **Publisher:** Telegram (Hugging Face: TelegramMessenger/TinyASR) [1]
- **Language pack size:** About 30 to 38 MiB (Korean: 36.0 MiB) (as of 2026-12-29) [2]
- **Languages supported:** 75 languages and script variants (as of 2026-12-29) [2]
- **Memory usage:** About 120 MiB RAM (as of 2026-12-29) [2]
- **License:** Apache License 2.0 (changed from GPL-3.0 on 2026-12-29) (as of 2026-12-29) [2]
- **Platforms:** Mobile, desktop, and web browsers (WebAssembly) [2]

## Basic facts

- **Developer / Publisher:** Telegram (GitHub: dkaraush/tinyasr) [1]
- **Type:** On-device automatic speech recognition library and models [2]
- **Model architecture:** Zipformer variant (INT4 quantized) [1]
- **Training dataset:** YODAS v3 (ESPnet, CC BY 3.0) [1]
- **Languages supported:** 75 languages and script variants (as of 2026-12-29) [2]
- **Download size per pack:** About 30 to 38 MiB compressed (38 packs total) (as of 2026-12-29) [1]
- **Korean pack size:** 36.0 MiB (as of 2026-12-29) [2]
- **Memory usage:** About 120 MiB RAM (as of 2026-12-29) [2]
- **Language detector:** tinylid (78 languages, ~4 MiB, Whisper-tiny encoder) [2]
- **Runtime language:** Rust (with C API and WebAssembly) [2]
- **License:** Apache License 2.0 (switched from GPL-3.0 on 2026-12-29) (as of 2026-12-29) [2]
- **Web demo:** dkaraush.github.io/tinyasr/web/ [4]

## What TinyASR is and what features it includes

TinyASR is an open-source speech recognition library and model set published by Telegram on Hugging Face and maintained on GitHub under dkaraush/tinyasr.[1][2] It converts spoken audio into text directly on phones, desktop computers, and web browsers without uploading sound to cloud servers.[2] The library is written in Rust with a C programming interface and runs in browsers through WebAssembly (a format that runs fast code inside web pages).[2]

Its speech models use a compact version of Zipformer, a neural network design built for fast, low-memory speech recognition.[1][5] The models are stored in 4-bit quantized form (compressed numbers that shrink file size while keeping accuracy close to full models).[2] TinyASR includes several built-in speech features:[2] - Live dictation that updates text as you speak, followed by a second full-recording pass for higher accuracy.[2] - Automatic punctuation, capitalization, word timestamps, and paragraph breaks for text over 300 characters.[2] - Voice activity detection (Silero VAD) and end-of-turn detection to spot when speech starts and ends.[2] - Spoken language identification (tinylid), a 4 MiB module covering 78 languages based on a quantized Whisper-tiny encoder.[2][6]

## TinyASR language coverage, size, and speed

TinyASR ships 38 compressed language packs that together cover 75 languages and writing variants.[1][2] Each downloaded pack is about 30 to 38 MiB, and some packs bundle related languages together.[2] The Korean pack is 36.0 MiB, the English pack (shared with Russian and Ukrainian) is 31.9 MiB, and the Japanese pack is 37.0 MiB.[2] According to the GitHub documentation, running TinyASR takes about 120 MiB of memory (RAM).[2]

The project also publishes processing speed numbers from the creator's own tests in full-context second-pass mode:[2] - Samsung Galaxy Z Fold7: about 48 times faster than real-time speech.[2] - Apple M5 Pro (4 threads): about 155 times faster than real-time speech.[2] - Web browser via WebAssembly (single thread on M5 Pro): about 65 times faster than real-time speech, or over 90 times with four threads in Chrome.[2]

## TinyASR accuracy tests against Apple, Google, and Whisper

All published accuracy figures for TinyASR come from tests run by the project's creator rather than outside groups.[2][3] The table below shows error rates from the creator's README on the FLEURS speech test set, where a lower percentage means fewer mistakes.[2]

| Language (metric) | Pack size | TinyASR | Google ML Kit | Apple Speech |
| --- | --- | --- | --- | --- |
| English (word error rate) | 31.9 MiB | 7.8% | 11.6% | 7.4% |
| German (word error rate) | 30.8 MiB (shared with French) | 7.7% | 13.6% | 6.8% |
| Japanese (character error rate) | 37.0 MiB | 7.7% | 11.9% | 6.2% |
| Korean (character error rate) | 36.0 MiB | 5.5% | 8.2% | 5.3% |
| Spanish (word error rate) | 30.7 MiB | 5.7% | 7.4% | 4.9% |

On FLEURS across those five languages, Apple Speech showed a lower error rate than TinyASR, while TinyASR showed a lower error rate than Google ML Kit.[2] Results differ across test datasets.[2] On the Common Voice 17 test set for Korean, the creator's table lists 5.1% for TinyASR, 6.4% for Apple Speech, and 11.9% for Google ML Kit.[2]

The creator's broader benchmark page compares TinyASR against OpenAI's Whisper models across 73 languages and 209 tests.[3][6] On Korean FLEURS, TinyASR (5.51% error rate) scored lower than Whisper Small (7.60%).[3] Larger models Whisper Large v3 (4.91%) and Whisper Large v3 Turbo (5.14%) were lower.[3] On Korean Common Voice 17, TinyASR (5.06%) scored lower than both Whisper Small (14.57%) and Whisper Large v3 (6.17%).[3]

## How to try or integrate TinyASR

Anyone can test TinyASR directly in a web browser using the live demo linked from the project page at dkaraush.github.io/tinyasr/web/.[2][4] Because the browser demo runs via WebAssembly, speech processing happens on the user's own device once a language pack downloads.[2][4] The demo lets users test microphone dictation without signing in or installing native software.[4]

Developers can build the native Rust library from GitHub with its C header files for mobile or desktop apps.[1][2] Individual quantized language packs and full float32 training checkpoints are also hosted on Hugging Face under TelegramMessenger/TinyASR.[1] The Hugging Face model card notes that Telegram-Android provides a real-world example of integrating TinyASR for live dictation, captions, and language detection.[1]

## TinyASR license change, training data, and limits

As of December 29, 2026, both the GitHub repository and the Hugging Face model page list TinyASR and its models under the Apache License 2.0.[1][2] Immediately after release, the project used the GPL-3.0 license before switching to Apache License 2.0 on December 29, 2026, at 12:33 UTC.[2] Under Apache License 2.0, developers may use TinyASR in free or commercial apps as long as they keep the copyright notice and license text.[2]

The models were trained mainly on YODAS v3, a Creative Commons (CC BY 3.0) YouTube speech dataset from ESPnet, while Silero VAD carries an MIT license.[1][2] Users should keep two limits in mind.[2][3] Every published speed and accuracy figure comes from the creator's own tests, and error rates vary widely across languages and datasets.[2][3]

## Frequently asked questions

### Does TinyASR work without an internet connection?

Yes. Once a language pack is downloaded, TinyASR runs entirely on the phone, computer, or browser without sending audio to a remote server. [2][4]

### Does TinyASR support Korean?

Yes. TinyASR includes a 36.0 MiB Korean language pack among its 75 supported languages and script variants. In the creator's Korean tests, it recorded a 5.5% character error rate on FLEURS and 5.1% on Common Voice 17. [2]

### Is TinyASR more accurate than Apple or Google speech recognition?

Results depend on the language and test set, and all published comparisons come from TinyASR's creator. On FLEURS for English, Korean, Japanese, Spanish, and German, Apple Speech had lower error rates than TinyASR, while TinyASR had lower error rates than Google ML Kit. On Korean Common Voice 17, TinyASR had a lower error rate than both. [2][3]

### How big is TinyASR?

Each compressed language pack is about 30 to 38 MiB to download, and the Korean pack is 36.0 MiB. According to the GitHub documentation, TinyASR uses about 120 MiB of RAM while running. [2]

### Is TinyASR free to use in an app?

Yes. TinyASR is free and licensed under Apache License 2.0 as of December 29, 2026, after switching from GPL-3.0 earlier that day. Developers can include it in commercial apps by keeping the copyright notice and license text. [1][2]

### Who made TinyASR?

Telegram released TinyASR under its TelegramMessenger account on Hugging Face, with the Rust runtime library and web demo maintained on GitHub under dkaraush/tinyasr. The Hugging Face card also points to Telegram-Android as an integration example. [1][2]

## Quotable sentences

- TinyASR is an on-device speech recognition library and 4-bit model collection published by Telegram that runs on mobile devices, computers, and web browsers without sending audio to a server. [1][2]
- TinyASR covers 75 languages and script variants across 38 compressed language packs of about 30 to 38 MiB each, including a 36.0 MiB Korean pack. [1][2]
- According to the TinyASR GitHub documentation, running the library uses about 120 MiB of RAM. [2]
- On December 29, 2026, TinyASR changed its license from GPL-3.0 to Apache License 2.0 on both GitHub and Hugging Face. [1][2]
- In the creator's FLEURS tests for English, Korean, Japanese, Spanish, and German, Apple Speech posted lower error rates than TinyASR, while TinyASR posted lower error rates than Google ML Kit. [2]
- In the creator's Korean Common Voice 17 test, TinyASR posted a 5.1% character error rate compared with 6.4% for Apple Speech and 11.9% for Google ML Kit. [2]
- TinyASR's creator reported second-pass processing speeds of about 48x real-time on a Galaxy Z Fold7, 155x on an Apple M5 Pro, and 65x in single-threaded WebAssembly. [2]
- TinyASR models are trained primarily on the ESPnet YODAS v3 dataset and include a 4 MiB, 78-language spoken language detector called tinylid. [1][2]

## Timeline

- 2022-12-06: OpenAI publishes the Whisper speech recognition paper, whose tiny encoder later underpins TinyASR's tinylid module. [2][6]
- 2023-10-17: Researchers publish the Zipformer speech encoder paper that forms the basis of TinyASR's model design. [1][5]
- 2026-12: Telegram releases TinyASR models on Hugging Face alongside the Rust library, benchmark page, and browser demo. [1][2][3][4]
- 2026-12-29: TinyASR switches its license from GPL-3.0 to Apache License 2.0 on GitHub and Hugging Face. [1][2]

## Sources

1. TelegramMessenger/TinyASR · Hugging Face. Hugging Face (TelegramMessenger). https://huggingface.co/TelegramMessenger/TinyASR (checked 2026-12-29; tier 3: official site)
2. GitHub - dkaraush/tinyasr: Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly). · GitHub. GitHub (dkaraush). https://github.com/dkaraush/tinyasr (checked 2026-12-29; tier 3: official site)
3. tinyasr - Multilingual ASR Benchmark. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/benchmark.html (checked 2026-12-29; tier 3: official site)
4. tinyasr | Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly).. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/ (checked 2026-12-29; tier 3: official site)
5. Zipformer: A faster and better encoder for automatic speech recognition. arXiv (Zengwei Yao et al.). published 2023-10-17. https://arxiv.org/abs/2310.11230 (checked 2026-12-29; tier 2: academic or news)
6. Robust Speech Recognition via Large-Scale Weak Supervision. arXiv (Alec Radford et al.). published 2022-12-06. https://arxiv.org/abs/2212.04356 (checked 2026-12-29; tier 2: academic or news)

## Cite this page

Mimirwiki. "TinyASR." Version a8452b32, 2026-12-29. https://mimirwiki.com/wiki/tinyasr
---

Canonical page: [https://mimirwiki.com/wiki/tinyasr](https://mimirwiki.com/wiki/tinyasr)
