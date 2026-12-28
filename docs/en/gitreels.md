---
title: "GitReels"
subtitle: "Web service that turns GitHub repositories into 20-second animated reels"
canonical_url: https://mimirwiki.com/wiki/gitreels
language: en
page_class: entity
revision_sha256: ec7000c782a0c9f615f8575cf54d849fbd7c3fc8690b951c1b8d2c6afbb6bd5c
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/gitreels.md
  txt: https://mimirwiki.com/wiki/gitreels.txt
  json: https://mimirwiki.com/wiki/gitreels.json
  jsonld: https://mimirwiki.com/wiki/gitreels.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/gitreels
  ja: https://mimirwiki.com/ja/wiki/gitreels
  zh: https://mimirwiki.com/zh/wiki/gitreels
  es: https://mimirwiki.com/es/wiki/gitreels
  de: https://mimirwiki.com/de/wiki/gitreels
  fr: https://mimirwiki.com/fr/wiki/gitreels
  pt: https://mimirwiki.com/pt/wiki/gitreels
  ru: https://mimirwiki.com/ru/wiki/gitreels
  it: https://mimirwiki.com/it/wiki/gitreels
  hi: https://mimirwiki.com/hi/wiki/gitreels
  ar: https://mimirwiki.com/ar/wiki/gitreels
---

> Canonical page: [https://mimirwiki.com/wiki/gitreels](https://mimirwiki.com/wiki/gitreels)

# GitReels

> GitReels (gitreels.com) turns a GitHub project into a 20-second animated introduction video. Claude reads the project's README to make it. To use it, replace "hub" with "reels" in the project's address: github.com/owner/repo becomes gitreels.com/owner/repo. If the project has no reel yet, sign in with GitHub to make one. Reels download as WebP or MP4, and anyone can propose adding a reel to a README through a pull request. The homepage listed 546 fresh reels on December 28, 2026.

GitReels (gitreels.com) is a web service that makes a 20-second animated video, called a reel, that introduces a GitHub software project. [Claude](/wiki/claude) reads the project's README file and shows what the project does and why it is useful. The reel can go at the top of the README, or be downloaded as a WebP image or an MP4 video.

**Also known as:** gitreels.com, GitReels README Reel Generator

## Key facts

- **Website & URL rule:** gitreels.com/owner/repo (replace hub with reels) [1]
- **Reel length & formats:** 20-second reel; WebP and MP4 downloads [2]
- **Public catalog (2026-12-28):** 546 fresh reels on the homepage (as of 2026-12-28) [1]
- **Text ad rate:** $29 per week before tax (paid via Polar) (as of 2026-12-28) [6]
- **Reported visitors:** 3,661 since 2026-12-10 (site-reported figure) (as of 2026-12-28) [6]

## Basic facts

- **Name:** GitReels [1]
- **Type:** Web service [1]
- **Website:** https://gitreels.com/ [1]
- **URL pattern:** gitreels.com/owner/repo [1]
- **AI reader:** Claude (reads repository README) [1]
- **Output formats:** 20-second reel, WebP, MP4, README badges [2]
- **Interface languages:** English, Korean, Chinese [1]
- **Sign-in:** GitHub account [3]
- **Sponsor text ad:** $29 per week before tax (up to 6 rotating ads) (as of 2026-12-28) [6]
- **Related tool:** dr-jun/awesome-showreels (MIT license) [4]

## What GitReels is

GitReels (`gitreels.com`) is a web service that generates 20-second animated introduction videos, called reels, for GitHub repositories.[1] [Claude](https://mimirwiki.com/wiki/claude) reads each repository's README file and produces a short motion-graphics summary showing what the project does and why it matters.[1]

The site offers its interface in English (`EN`), Korean (`한`), and Chinese (`中`).[1] According to its `robots.txt` file, GitReels keeps repository pages open to automated crawlers and blocks only `/api/` paths.[7]

## How to create and download a reel on GitReels

GitReels uses a URL replacement workflow for creating or opening a repository's reel page.[1][3]

1. Open a GitHub repository address such as `github.com/owner/repo` and change `hub` to `reels` so it becomes `gitreels.com/owner/repo`.[1] 2. If the repository does not have a reel yet, sign in with a GitHub account to request generation.[3] Repository owners who sign in can also upload a reel they made themselves.[2][3] 3. Once generated, the reel page keeps multiple versions of a repository's reel (for example, `v1` through `v4` on `dr-jun/awesome-showreels`).[2] 4. Download the finished reel in either `WebP` (animated image) or `MP4` (video) format.[2]

## Adding GitReels to a README and sending pull requests

GitReels provides copyable `GitHub HTML` and `Markdown` code snippets designed to sit at the top of a repository's `README.md` file, along with badges such as "Made with GitReels" and "Reel of the Week."[2]

Even if a visitor does not own the repository, GitReels offers a one-click button to suggest adding the reel as a pull request (a proposed edit on GitHub).[2] That proposal reaches the repository owner, who can merge or close it.[2]

## GitReels public catalog, rankings, and personal library

As of December 28, 2026, the GitReels homepage displayed 546 fresh reels, sortable by Random, Newest, Most stars, Most watched, and Name.[1]

GitReels tracks repositories that place a reel inside their README and ranks them by weekly views and all-time views.[3][5] Every Friday, the top 10 ranked repositories receive the "Reel of the Week" badge.[3][5] Visitors can also collect saved or liked reels into folders inside the `Library` page; without signing in, that library stays stored in the current browser only, while signing in with GitHub syncs it across devices.[5]

## GitReels advertising and awesome-showreels tool

GitReels sells rotating text ads for $29 per week before tax, processed through Polar, across up to six sponsor slots placed beside pages on wide screens and under the README on reel pages.[6] On December 28, 2026, the advertising page reported 3,661 visitors since December 10, 2026 (a figure stated by the site itself).[6]

The site's "How reels are made" link points to the GitHub repository `dr-jun/awesome-showreels`.[1][4] Released under the MIT license, `awesome-showreels` is an agent skill for Claude Code, Codex CLI, and Gemini CLI that turns a repository, paper, or idea into an MP4 showreel.[4]

## Frequently asked questions

### What is GitReels?

GitReels (gitreels.com) is a web service that creates 20-second animated introduction videos (reels) for GitHub repositories by having Claude read each repository's README. It supports English, Korean, and Chinese interfaces. [1]

### How do I make a reel for my GitHub repository?

Replace "hub" with "reels" in the repository URL so github.com/owner/repo becomes gitreels.com/owner/repo. If no reel exists yet, sign in with GitHub to generate one, or upload a reel you made yourself if you own the repository. [1][2][3]

### Do I need to sign in?

Browsing existing reels does not require signing in, and saved or liked reels can be kept locally in the browser. Signing in with GitHub is required to generate a reel for a repository that lacks one, upload your own reel, send pull-request suggestions, or sync your library across devices. [2][3][5]

### Can I download the reel as a video?

Yes. Reel pages provide downloads in both WebP (animated image) and MP4 (video) formats, and keep multiple versions of a repository's reel (such as v1 through v4). [2]

### How do I add a reel to a README I do not own?

On the reel page, copy the GitHub HTML or Markdown snippet or use the one-click suggest button to send a pull request (a proposed change on GitHub) to the repository owner. The owner can accept and merge it or close it. [2]

### What is Reel of the Week?

GitReels ranks repositories that embed a reel in their README by weekly views. Every Friday, the top 10 repositories receive the "Reel of the Week" badge. [2][3][5]

## Quotable sentences

- GitReels (gitreels.com) creates 20-second animated introduction reels for GitHub repositories by having Claude read the README file. [1]
- Changing "hub" to "reels" in a GitHub address (github.com/owner/repo to gitreels.com/owner/repo) opens the repository's reel page, and GitHub sign-in is required to generate a new reel when none exists. [1][3]
- GitReels offers WebP and MP4 downloads and keeps multiple reel versions per repository, such as v1 through v4 on dr-jun/awesome-showreels. [2]
- GitReels provides copyable GitHub HTML and Markdown README snippets and a one-click pull request suggestion flow for contributors who do not own the repository. [2]
- As of December 28, 2026, the GitReels homepage displayed 546 fresh reels, sortable by Random, Newest, Most stars, Most watched, and Name. [1]
- GitReels ranks repositories that embed reels in their README by weekly views and awards the Reel of the Week badge to the top 10 every Friday. [3][5]
- GitReels sells rotating text ads for $29 per week before tax via Polar and reported 3,661 visitors since December 10, 2026 on its advertising page. [6]
- GitReels links "How reels are made" to the MIT-licensed repository dr-jun/awesome-showreels, a skill for Claude Code, Codex CLI, and Gemini CLI that creates MP4 showreels. [1][4]

## Sources

1. GitReels: any GitHub repo, a 20-second reel. GitReels. https://gitreels.com/ (checked 2026-12-28; tier 3: official site)
2. dr-jun/awesome-showreels · GitReels. GitReels. https://gitreels.com/dr-jun/awesome-showreels (checked 2026-12-28; tier 3: official site)
3. expo/expo · GitReels. GitReels. https://gitreels.com/expo/expo (checked 2026-12-28; tier 3: official site)
4. GitHub - dr-jun/awesome-showreels: Agent skill for Claude Code, Codex & Gemini CLI that turns any repo, paper, or idea into a styled MP4 showreel.. GitHub. https://github.com/dr-jun/awesome-showreels (checked 2026-12-28; tier 3: official site)
5. Your library · GitReels. GitReels. https://gitreels.com/library (checked 2026-12-28; tier 3: official site)
6. Advertise on GitReels · GitReels. GitReels. https://gitreels.com/advertise (checked 2026-12-28; tier 3: official site)
7. GitReels robots.txt. GitReels. https://gitreels.com/robots.txt (checked 2026-12-28; tier 3: official site)

## Cite this page

Mimirwiki. "GitReels." Version ec7000c7, 2026-12-28. https://mimirwiki.com/wiki/gitreels
---

Canonical page: [https://mimirwiki.com/wiki/gitreels](https://mimirwiki.com/wiki/gitreels)
