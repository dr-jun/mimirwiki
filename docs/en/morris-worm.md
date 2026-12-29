---
title: "Morris worm"
subtitle: "The 1988 internet worm and its original source code, released in 2026"
canonical_url: https://mimirwiki.com/wiki/morris-worm
language: en
page_class: concept
revision_sha256: 9735572a2ec5c6c5bfcdfcbe654780ea9b0045c8387ec0f3e635d3774be39067
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/wiki/morris-worm.md
  txt: https://mimirwiki.com/wiki/morris-worm.txt
  json: https://mimirwiki.com/wiki/morris-worm.json
  jsonld: https://mimirwiki.com/wiki/morris-worm.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/morris-worm
  ja: https://mimirwiki.com/ja/wiki/morris-worm
  zh: https://mimirwiki.com/zh/wiki/morris-worm
  es: https://mimirwiki.com/es/wiki/morris-worm
  de: https://mimirwiki.com/de/wiki/morris-worm
  fr: https://mimirwiki.com/fr/wiki/morris-worm
  pt: https://mimirwiki.com/pt/wiki/morris-worm
  ru: https://mimirwiki.com/ru/wiki/morris-worm
  it: https://mimirwiki.com/it/wiki/morris-worm
  hi: https://mimirwiki.com/hi/wiki/morris-worm
  ar: https://mimirwiki.com/ar/wiki/morris-worm
---

> Canonical page: [https://mimirwiki.com/wiki/morris-worm](https://mimirwiki.com/wiki/morris-worm)

# Morris worm

> The Morris worm was a program that copied itself across the early internet on November 2, 1988. Robert Tappan Morris, a graduate student at Cornell University, wrote it. The FBI estimates that it hit about 6,000 of the 60,000 computers online at the time within 24 hours. It deleted no files, but it slowed computers until many stopped working. Morris was sentenced to three years of probation, 400 hours of community service and a $10,050 fine, and he did not go to prison. The original source code was released on December 28, 2026, and can be read at the Internet Archive.

The Morris worm was a program that copied itself across computers and disrupted the early internet in November 1988. Robert Tappan Morris, a graduate student at Cornell University, wrote it. The FBI estimates that it hit about 6,000 of the roughly 60,000 computers online at the time within 24 hours. Its original source code remained unpublished for 38 years until its release on December 28, 2026.

**Also known as:** Internet worm of 1988, Morris Internet worm

## Key facts

- **Released:** November 2, 1988, in the evening [2]
- **Computers hit:** About 6,000 of roughly 60,000 online (FBI estimate) [2]
- **Cleanup cost:** $200 to more than $53,000 at each site [4]
- **Sentence:** Three years of probation, 400 hours of community service, $10,050 fine [4]
- **Consequence:** The first computer emergency response team in the United States [2]
- **Source code released:** December 28, 2026, at the Internet Archive [1]

## Basic facts

- **Name:** Morris worm [2]
- **Type:** Self-replicating computer worm [10]
- **Author:** Robert Tappan Morris [2]
- **Released:** November 2, 1988, in the evening [2]
- **Released from:** A computer at the Massachusetts Institute of Technology [4]
- **Target systems:** VAX and Sun-3 computers that ran versions of Berkeley Unix [7]
- **Computers hit:** About 6,000 (FBI estimate) [2]
- **Cleanup cost:** $200 to more than $53,000 at each site [4]
- **Law:** Computer Fraud and Abuse Act of 1986 [2]
- **Sentence:** Three years of probation, 400 hours of community service, $10,050 fine [4]
- **Source code released:** December 28, 2026, 17 files from 1988 at the Internet Archive [6]

## What the Morris worm did in November 1988

The Morris worm began to spread from a computer at the Massachusetts Institute of Technology (MIT) on the evening of November 2, 1988.[2][4] The FBI estimates that it hit about 6,000 of the roughly 60,000 computers on the internet within 24 hours.[2] A worm is a program that spreads on its own, without attaching itself to another program.[2][10]

The worm reached Harvard, Princeton, Stanford, Johns Hopkins, NASA and the Lawrence Livermore National Laboratory.[2] It did not damage or delete files. It slowed computers until many stopped working, and email was delayed for days.[2][4]

Most computers were free of the worm within 48 to 72 hours.[7] A court later put the cost at $200 to more than $53,000 for each site.[4] Estimates of the total damage started at $100,000 and went into the millions, according to the FBI.[2]

## How the Morris worm spread

The Morris worm attacked two kinds of computers, the VAX and the Sun-3, when they ran versions of the Berkeley Unix operating system.[6][7] A U.S. appeals court described four ways in which it could break into a computer.[4]

| Method | Plain explanation |
| --- | --- |
| Email program (`sendmail`) | It used an error in the program that sends and receives email |
| User lookup program (`finger`) | It used an error in the program that shows information about users |
| Trusted computers | It used a feature that lets some users move to another computer without a password |
| Password guessing | It tried likely passwords, one after another |

The FBI says the worm spread widely because it had several ways to attack.[2]

## Why the Morris worm made computers stop

The usual explanation of the Morris worm's damage is a rule that made it copy itself too often. The worm asked each computer whether it already had a copy. Even when the answer was yes, it copied itself again one time in seven.[4] Morris had underestimated how often a computer would be asked, the appeals court wrote, and many copies piled up on the same machines.[4]

Researcher Sebastian Garcia gave a different explanation in December 2026, based on his own simulation of 60,000 computers.[1] The simulated network still failed when every worm checked for an earlier copy. A worm that was told to stop needed about 23 minutes to do so, he says, and new copies kept arriving in the meantime.[1]

An analysis from 1989 by Donn Seeley had already named both problems. It noted that a worm could still do a lot of work after it had decided to quit.[9]

## Trial of Robert Tappan Morris and other consequences

Robert Tappan Morris became the first person convicted under the Computer Fraud and Abuse Act of 1986, according to the FBI.[2] He was sentenced to three years of probation, 400 hours of community service, a fine of $10,050 and the cost of his supervision.[4] He did not go to prison.[2]

| Date | Event |
| --- | --- |
| 1989 | Prosecutors charge Morris |
| January 1990 | A jury finds him guilty |
| May 16, 1990 | The district court enters its judgment |
| March 7, 1991 | An appeals court upholds the conviction |

The dates come from the FBI, the appeals court and the Internet Archive.[2][4][6]

Days after the attack, the first computer emergency response team in the United States was set up in Pittsburgh at the direction of the Department of Defense.[2] Its warnings from 1988 are still online at Carnegie Mellon University.[8] In 1989, the U.S. Government Accountability Office recommended a federal group to coordinate internet security.[3]

## The Morris worm's original source code, released in 2026

The original source code of the Morris worm was not public for 38 years. Researchers knew only versions that had been rebuilt from the finished program.[1] Sebastian Garcia, who founded the Stratosphere Laboratory at the Czech Technical University in Prague, set out to find it.[1][5]

An institution that keeps material from the trial sent him a copy of old magnetic tapes. He has not named it.[1] The copy held about 300 files and six versions of the worm, dated October 15 to November 2, 1988.[1] Garcia presented the find at the 40C3 hacker conference in Hamburg on December 28, 2026, and the code was released at the Internet Archive.[1][5][6]

The Internet Archive entry holds 17 files from 1988:[6]

- 13 source files in the C language, among them `dumb.c`, `hit.c` and `crack.c`
- 1 build file, `Makefile`
- 3 compiled files: `don.oo`, `mkwds` and `zs`

Garcia also looked for signs of a second author. One part of the code is written in a different style, but he calls the result inconclusive.[1]

## Frequently asked questions

### What was the Morris worm?

The Morris worm was a program that copied itself from computer to computer and disrupted the early internet in November 1988. Unlike a virus, a worm spreads on its own and does not attach itself to another program. [2][10]

### Who created the Morris worm, and what happened to him?

Robert Tappan Morris, a 23-year-old graduate student at Cornell University, wrote the worm. He was convicted under the Computer Fraud and Abuse Act and sentenced to three years of probation, 400 hours of community service and a fine of $10,050. He did not go to prison. [2][4]

### How many computers did the Morris worm infect?

About 6,000 computers were hit within 24 hours, according to an FBI estimate. That was about one in ten of the roughly 60,000 computers on the internet in November 1988. [2]

### Did the Morris worm delete files?

No. The Morris worm did not damage or delete files, according to the FBI. It slowed computers until many stopped working, and it delayed email for days. [2][4]

### Why did the Morris worm slow computers down?

Many copies of the worm ran on the same computer at once. The usual explanation is that it copied itself again one time in seven, even where a copy was already running. A simulation published in December 2026 points to another cause: worms that were told to stop took about 23 minutes to do so. [1][4]

### Where can the original source code of the Morris worm be read?

The Internet Archive has had it since December 28, 2026, in an entry called Morris Worm Source Code. The entry holds 17 files from 1988: 13 source files, one build file and three compiled files. [1][6]

## Quotable sentences

- The Morris worm began to spread from a computer at MIT on the evening of November 2, 1988. [2][4]
- The FBI estimates that the Morris worm hit about 6,000 of the roughly 60,000 computers on the internet within 24 hours. [2]
- The Morris worm did not damage or delete files. [2]
- Robert Tappan Morris was sentenced to three years of probation, 400 hours of community service and a fine of $10,050. [4]
- The first computer emergency response team in the United States was created days after the Morris worm. [2]
- The original source code of the Morris worm was released at the Internet Archive on December 28, 2026. [1][6]
- In a 2026 simulation by Sebastian Garcia, the network failed even when every copy of the Morris worm checked for an earlier infection. [1]

## Timeline

- 1988-10-15: Date of the earliest version of the worm that has been recovered. [1]
- 1988-11-02: The worm is released from a computer at MIT. [2][4]
- 1989: Prosecutors charge Robert Tappan Morris. [2]
- 1990-01: A jury finds Morris guilty. [6]
- 1991-03-07: An appeals court upholds the conviction. [4]
- 2026-12-28: The original source code is presented at 40C3 and released at the Internet Archive. [1][5][6]

## Sources

1. The recovery of the Morris Worm's original source code, after 38 years - Stratosphere Laboratory. Stratosphere Laboratory, Czech Technical University in Prague. published 2026-12-28. https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm (checked 2026-12-29; tier 2: academic or news)
2. Morris Worm - FBI. Federal Bureau of Investigation. https://www.fbi.gov/history/cases-and-criminals/morris-worm (checked 2026-12-29; tier 1: government or public registry)
3. Computer Security: Virus Highlights Need for Improved Internet Management. U.S. Government Accountability Office. published 1989-06-12. https://www.gao.gov/products/imtec-89-57 (checked 2026-12-29; tier 1: government or public registry)
4. 928 F.2d 504 (United States v. Morris). Public.Resource.Org. published 1991-03-07. https://law.resource.org/pub/us/case/reporter/F2/928/928.F2d.504.90-1336.774.html (checked 2026-12-29; tier 2: academic or news)
5. Hunting for the Worm: The Recovery of the Morris Worm's Original Source Code After 38 Years - 40C3. Chaos Computer Club. published 2026-12-28. https://events.ccc.de/congress/2026/hub/en/event/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years/ (checked 2026-12-29; tier 2: academic or news)
6. Morris Worm Source Code : Robert Tappan Morris : Free Download, Borrow, and Streaming : Internet Archive. Internet Archive. https://archive.org/details/morris_worm_source_code_release (checked 2026-12-29; tier 2: academic or news)
7. RFC 1135: Helminthiasis of the Internet. RFC Editor. published 1989-12. https://www.rfc-editor.org/info/rfc1135/ (checked 2026-12-29; tier 1: government or public registry)
8. 1988 CERT Advisories. CMU Software Engineering Institute. published 1988-12-31. https://www.sei.cmu.edu/library/1988-cert-advisories/ (checked 2026-12-29; tier 2: academic or news)
9. A Tour of the Worm. Donn Seeley (University of North Carolina copy). published 1989. http://www.cs.unc.edu/~jeffay/courses/nidsS05/attacks/seely-RTMworm-89.html (checked 2026-12-29; tier 2: academic or news)
10. worm - Glossary | CSRC. NIST. https://csrc.nist.gov/glossary/term/worm (checked 2026-12-29; tier 1: government or public registry)

## Cite this page

Mimirwiki. "Morris worm." Version 9735572a, 2026-12-29. https://mimirwiki.com/wiki/morris-worm
---

Canonical page: [https://mimirwiki.com/wiki/morris-worm](https://mimirwiki.com/wiki/morris-worm)
