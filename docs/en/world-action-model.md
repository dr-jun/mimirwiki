---
title: "World action model (WAM)"
subtitle: "Type of AI model for robots that predicts how a scene will change and what the robot should do"
canonical_url: https://mimirwiki.com/wiki/world-action-model
language: en
page_class: concept
revision_sha256: 6cead6e3b0a807219771019e79fead2a6087c4e59e2f642007001035da9f2923
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/wiki/world-action-model.md
  txt: https://mimirwiki.com/wiki/world-action-model.txt
  json: https://mimirwiki.com/wiki/world-action-model.json
  jsonld: https://mimirwiki.com/wiki/world-action-model.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/world-action-model
  ja: https://mimirwiki.com/ja/wiki/world-action-model
  zh: https://mimirwiki.com/zh/wiki/world-action-model
  es: https://mimirwiki.com/es/wiki/world-action-model
  de: https://mimirwiki.com/de/wiki/world-action-model
  fr: https://mimirwiki.com/fr/wiki/world-action-model
  pt: https://mimirwiki.com/pt/wiki/world-action-model
  ru: https://mimirwiki.com/ru/wiki/world-action-model
  it: https://mimirwiki.com/it/wiki/world-action-model
  hi: https://mimirwiki.com/hi/wiki/world-action-model
  ar: https://mimirwiki.com/ar/wiki/world-action-model
---

> Canonical page: [https://mimirwiki.com/wiki/world-action-model](https://mimirwiki.com/wiki/world-action-model)

# World action model (WAM)

> A world action model (WAM) is an AI model for robots that predicts how a scene will change together with the actions the robot should take. Most WAMs start from a video-generation model, while vision-language-action (VLA) models start from a model trained on images and text. In a December 2026 preprint, a WAM beat a VLA model built and trained in a matching way on 62 of 114 simulated tasks. In the same study, another VLA model, π0.5, did better than both on a real robot, with 93 of 100 trials completed against 78 and 72. Generating future video also makes many WAMs slow.

A world action model (WAM) is an AI model for robots that predicts how the scene in front of the robot will change and which actions the robot should take. Most are built on models trained to generate video, so they learn how objects move from large amounts of footage. They are usually compared with vision-language-action (VLA) models, which are built on models trained on images and text and go straight from the current view and an instruction to an action. Most of the published comparisons date from 2026, and they do not all favor the same approach.

**Also known as:** WAM, World Action Model, world-action model

## Key facts

- **What it predicts:** Future scenes and robot actions [1]
- **Main types:** Cascaded (future first, then action) and joint (both together) [2]
- **NVIDIA's models:** DreamZero and GR00T 2 (as of 2026-12-27) [1]
- **Cost of generating future video, one test:** 399.91 ms per prediction instead of 83.25 ms [8]
- **Real-robot trials completed, one study:** WAM 78, matched VLA 72, π0.5 (VLA) 93, out of 100 each [8]

## Basic facts

- **Abbreviation:** WAM [1]
- **Field:** Robotics, embodied AI [2]
- **Predicts:** Future states of the world and robot actions [2]
- **Types:** Cascaded, joint [2]
- **Usual starting point:** Pretrained video model [9]
- **Early example of the idea:** UniPi (2023) [4]
- **NVIDIA models:** DreamZero, GR00T 2 [1]
- **Other models in published tests:** LingBot-VA, Cosmos-Policy, Fast-WAM [9]
- **Usually compared with:** Vision-language-action (VLA) models [9]

## What a world action model is and how it differs from a VLA model

NVIDIA's glossary describes a world action model as a robotics AI model that predicts future states of the world together with robot actions.[1] A survey posted in May 2026 gives a similar definition and separates two types. **Cascaded** models first predict the future and then work out the actions from it. **Joint** models predict the future and the actions together.[2]

A plain **world model** predicts how a scene will change but does not control a robot. A world action model links that prediction to actions the robot can carry out.[12]

|  | Vision-language-action (VLA) model | World action model (WAM) |
| --- | --- | --- |
| Starts from | A model trained on images and text[1][9] | A model trained on video[1][9] |
| Learns | To go from the current view and an instruction to an action[1][2] | How the scene will change, along with the action[1][2] |
| When the robot runs | Predicts the action directly[1] | Predicts future images as well, or skips that step to save time, as Fast-WAM does[7] |
| Reported weak points | New physical motions in unfamiliar places[3] | Slow when it generates the future; weaker when the camera or the robot's starting position changes[9] |

The line between the two is not sharp. The authors of JAM, a preprint from October 2026, argue that the debate mixes three separate choices: which pretrained model to start from, whether to train on predicting the future, and whether to keep that prediction when the robot runs.[11]

## History of world action models and well-known examples

The idea of controlling a robot through generated video came before the name. **UniPi**, posted on arXiv on 2023-01-31 and presented at the NeurIPS 2023 conference, generated a video of the goal described in a text instruction and then took the robot's actions from that video.[4]

- **DreamZero** (NVIDIA researchers, 2026-02-17) is built on a video model with 14 billion parameters and controls a robot 7 times per second. In the authors' own robot tests, it generalized to new tasks and places more than twice as well as existing VLA models.[3]
- **Fast-WAM** (2026-03-17) learns from future video during training but does not generate it when the robot runs. Its authors report 190 ms per prediction, more than 4 times faster than WAMs that imagine the future first.[7]
- **GR00T 2** (NVIDIA, November 2026) predicts future video and robot actions together. NVIDIA had previewed it on 2026-03-16 under the name GR00T N2.[5][6] It was trained on 402,730 hours of video filmed by people from their own point of view, 10,184 hours of demonstrations with a handheld gripper and 23,500 hours of remote-controlled robot work.[5] On 50 tasks the robot had never practiced, NVIDIA reports 40% success without a demonstration and 95% after five demonstrations per task.[5] As of 2026-12-27 its project page lists the code as available in December.[5]

## Tests comparing world action models with VLA models

Two preprints compare the approaches directly. The figures below are the authors' own, and neither arXiv page mentions acceptance by a journal or conference.[8][9] LIBERO, RoboTwin and RoboCasa are collections of simulated tasks for testing how robots handle objects. LIBERO-Plus and RoboTwin 2.0-Plus add changes such as different lighting, backgrounds or wording.[8][9]

| Test | WAM | VLA |
| --- | --- | --- |
| 114 simulated tasks, matched models (December 2026)[8] | W-WAM won 62 tasks, with 20 ties | Q-VLA won the rest |
| Real robot arm, 4 tasks, 100 trials per model[8] | W-WAM: 78 completed | Q-VLA: 72; **π0.5: 93** |
| Same robot with distracting objects, 120 trials per model[8] | W-WAM: 40.0% | Q-VLA: 26.7%; **π0.5: 68.3%** |
| RoboTwin 2.0-Plus (version of July 2026)[9] | **LingBot-VA: 74.2%**; Fast-WAM: 72.7% | π0.5: 58.6% |
| LIBERO-Plus (version of July 2026)[9] | Cosmos-Policy: 82.2% | **π0.5: 85.7%** |

In the December study, W-WAM and Q-VLA were trained on the same robot data with the same kind of action module, so they can be compared directly. The other VLA model, π0.5, had its own earlier robot training, and the authors use it as an outside reference.[8] When they removed the video part of W-WAM's training, it fell behind Q-VLA in all six settings tested.[8]

Other work tries to simplify WAMs. JAM keeps the prediction of the future only during training and scored 64.5% on LIBERO-Plus, against 55.3% for Fast-WAM.[11] FAR predicts actions directly from fixed image features and reported 98.50% on LIBERO.[10]

## Speed and other limits of world action models

Generating the future takes time. In the December 2026 study, letting W-WAM generate future video raised its success rate on LIBERO-Plus from 87.17% to 90.31%, but each prediction took 399.91 ms instead of 83.25 ms, 4.8 times as long.[8] The July 2026 study found that WAMs that predict future states while running were at least 4.8 times slower than π0.5, which needed 63 ms. Fast-WAM, which skips that step, was 3.0 times slower going by its authors' own timing.[9]

WAMs held up well when lighting, image noise or the arrangement of objects changed, but they remained weak when the camera angle or the robot's starting position changed.[9] NVIDIA lists two more problems: models trained on flat video can misjudge depth, and moving a model to a robot with a different shape still needs extra training.[1]

## Frequently asked questions

### What is a world action model?

A world action model (WAM) is an AI model for robots that predicts how the scene will change and which actions the robot should take. Most are built on models trained to generate video. [1][2][9]

### What is the difference between a world model and a world action model?

A world model predicts how a scene will change. A world action model also gives the actions that a robot should carry out, so it can be used to control the robot. [12]

### What is the difference between a WAM and a VLA model?

A VLA model starts from a model trained on images and text and goes straight from the current view to an action. A WAM usually starts from a video model and learns how the scene will change along with the action. [1][9]

### Are world action models better than VLA models?

It depends on the test. In a December 2026 preprint, a WAM beat a VLA model trained in a matching way on 62 of 114 simulated tasks. The VLA model π0.5 did better than both on a real robot, completing 93 of 100 trials against 78 for the WAM. [8]

### Why are world action models slow?

Many of them generate images of the future before the robot moves, and that takes a lot of computing. In one test each prediction took 399.91 ms with future video and 83.25 ms without it. Fast-WAM and similar designs skip that step when the robot runs. [7][8]

### Is NVIDIA's GR00T 2 a world action model?

Yes. NVIDIA describes GR00T 2, introduced in November 2026, as a world action model that predicts future video and robot actions together. NVIDIA previewed it in March 2026 as GR00T N2. [5][6]

## Quotable sentences

- A world action model is an AI model for robots that predicts future states of the world together with robot actions. [1][2]
- A May 2026 survey divides world action models into cascaded models, which predict the future first, and joint models, which predict the future and the actions together. [2]
- UniPi, posted in January 2023, generated a video of the goal and took the robot actions from that video. [4]
- NVIDIA introduced GR00T 2, a world action model trained on 402,730 hours of first-person human video, in November 2026. [5]
- In a December 2026 preprint, the world action model W-WAM beat the matched VLA model Q-VLA on 62 of 114 simulated tasks, with 20 ties. [8]
- On a real robot arm in the same preprint, the VLA model π0.5 completed 93 of 100 trials, W-WAM 78 and Q-VLA 72. [8]
- Generating future video raised the time per prediction of W-WAM from 83.25 ms to 399.91 ms in a December 2026 preprint. [8]

## Timeline

- 2023-01-31: UniPi, which controls a robot through generated video, is posted on arXiv. [4]
- 2026-02-17: NVIDIA researchers post DreamZero, a world action model with 14 billion parameters. [3]
- 2026-03-16: NVIDIA previews GR00T N2, later named GR00T 2. [6]
- 2026-03-17: Fast-WAM is posted on arXiv. [7]
- 2026-05-12: A survey defines world action models and divides them into cascaded and joint types. [2]
- 2026-11: NVIDIA introduces GR00T 2. [5]
- 2026-12-24: A preprint compares a WAM and a VLA model built and trained in a matching way. [8]

## Sources

1. What Is a World Action Model (WAM)? | NVIDIA Glossary. NVIDIA. https://www.nvidia.com/en-us/glossary/world-action-model/ (checked 2026-12-27; tier 3: official site)
2. [2605.12090] World Action Models: The Next Frontier in Embodied AI. arXiv (preprint). published 2026-05-12. https://arxiv.org/abs/2605.12090 (checked 2026-12-27; tier 2: academic or news)
3. [2602.15922] World Action Models are Zero-shot Policies. arXiv (preprint). published 2026-02-17. https://arxiv.org/abs/2602.15922 (checked 2026-12-27; tier 2: academic or news)
4. [2302.00111] Learning Universal Policies via Text-Guided Video Generation. arXiv (NeurIPS 2023). published 2023-01-31. https://arxiv.org/abs/2302.00111 (checked 2026-12-27; tier 2: academic or news)
5. GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation. NVIDIA Research. published 2026-11. https://research.nvidia.com/labs/gear/gr00t-2/ (checked 2026-12-27; tier 3: official site)
6. NVIDIA and Global Robotics Leaders Take Physical AI to the Real World | NVIDIA Newsroom. NVIDIA Newsroom. published 2026-03-16. https://nvidianews.nvidia.com/news/nvidia-and-global-robotics-leaders-take-physical-ai-to-the-real-world (checked 2026-12-27; tier 3: official site)
7. [2603.16666] Fast-WAM: Do World Action Models Need Test-time Future Imagination?. arXiv (preprint). published 2026-03-17. https://arxiv.org/abs/2603.16666 (checked 2026-12-27; tier 2: academic or news)
8. [2612.41454] WAM Beats VLA on Most Tasks in a Controlled Comparison. arXiv (preprint). published 2026-12-24. https://arxiv.org/abs/2612.41454 (checked 2026-12-27; tier 2: academic or news)
9. [2603.22078] Do World Action Models Generalize Better than VLAs? A Robustness Study. arXiv (preprint). published 2026-07-30. https://arxiv.org/abs/2603.22078 (checked 2026-12-27; tier 2: academic or news)
10. [2612.07966] A Simple World Action Model. arXiv (preprint). published 2026-12-04. https://arxiv.org/abs/2612.07966 (checked 2026-12-27; tier 2: academic or news)
11. [2610.37219] Vision-Language-Action or World-Action? Just Action Models. arXiv (preprint). published 2026-10-27. https://arxiv.org/abs/2610.37219 (checked 2026-12-27; tier 2: academic or news)
12. [2607.00836] From World Models to World Action Models: A Concise Tutorial for Robotics. arXiv (preprint). published 2026-07-01. https://arxiv.org/abs/2607.00836 (checked 2026-12-27; tier 2: academic or news)

## Cite this page

Mimirwiki. "World action model (WAM)." Version 6cead6e3, 2026-12-27. https://mimirwiki.com/wiki/world-action-model
---

Canonical page: [https://mimirwiki.com/wiki/world-action-model](https://mimirwiki.com/wiki/world-action-model)
