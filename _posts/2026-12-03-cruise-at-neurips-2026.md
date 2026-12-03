---
title: "CRUISE @ NeurIPS 2026"
categories: newblog
header-img: images/people/cruise_group_nov2025.jpeg
description: "Sydney, 4–12 December: nine papers, talks at ML4H, the Australia–Korea AI Workshop and FMTS, and the events we're hosting around NeurIPS 2026."
---

<style>
  .nips26 h2 { margin-top: 2.5rem; }
  .nips26 h3 { margin-top: 2rem; font-size: 1.05rem; }
  .nips26 .toc { font-size: .8rem; }
  .nips26 .toc a { white-space: nowrap; }
  .nips26 table td:first-child { white-space: nowrap; }
  .nips26 .when { display: block; font-size: .8rem; color: #333; font-weight: 600; margin-bottom: .2rem; }
  .nips26 .links { font-size: .8rem; margin-bottom: .2rem; }
  .nips26 .links a { margin-right: .9rem; white-space: nowrap; }
  .nips26 .authors { font-style: italic; margin-bottom: .5rem; }
  .nips26 .backtotop { font-size: .75rem; }
  /* this post ends with "Find us" instead of the default share buttons and comments */
  .post .share-buttons, #disqus_thread, #disqus_recommendations { display: none !important; }
</style>

<div class="nips26" markdown="1">

NeurIPS comes to Sydney this year, and the CRUISE Lab at UNSW is at the conference all week. We have nine papers in the main conference: seven in the research track and two in the Evaluations & Datasets track. Flora Salim is also speaking at the UNSW Engineering breakfast before the conference, at ML4H on Sunday, at the Australia–Korea AI Workshop on Monday and at the FMTS workshop on Friday. On Tuesday evening, UNSW is hosting drinks on the harbour.

The table below has everything with a date. Times are Sydney time (AEDT).

<p class="toc"><a href="#the-week">The week</a> · <a href="#papers">Papers</a> · <a href="#minds-and-machines">Minds and Machines</a> · <a href="#ml4h">ML4H</a> · <a href="#australia-korea">Australia–Korea AI Workshop</a> · <a href="#latent-space">Latent Space</a> · <a href="#fmts">FMTS</a> · <a href="#paris">Paris</a> · <a href="#find-us">Find us</a></p>

## The week
{: #the-week}

| When | What | Where |
|---|---|---|
| Fri 4 Dec, 7:30–9:30am | [Minds and Machines](#minds-and-machines): UNSW Engineering breakfast panel on AGI and Physical AI | Hilton Sydney |
| Sun 6 Dec, 10:20am | [ML4H 2026](#ml4h): Flora's perspective talk | Sydney Masonic Centre |
| Mon 7 Dec, 8:30am–1:15pm | [Australia–Korea AI Workshop](#australia-korea), Session 1: Research Exchange | UNSW Kensington |
| Tue 8 Dec, 10am–1pm | Posters: [FOGO](#fogo), [MAGE](#mage) | ICC Sydney, Hall 1–4 |
| Tue 8 Dec, 5–8pm | Posters: [DecompRCA](#decomprca), [PPL-TSC](#ppl-tsc) | ICC Sydney, Hall 1–4 |
| Tue 8 Dec, 6:30–10:30pm | [Latent Space](#latent-space): NeurIPS drinks on the harbour | Pyrmont |
| Wed 9 Dec, 10am–1pm | Poster: [Imperfectly Imperfect](#cogsuite) | ICC Sydney, Hall 1–4 |
| Wed 9 Dec, 5–8pm | Poster: [CRC](#crc) | ICC Sydney, Hall 1–4 |
| Thu 10 Dec, 8:30–11:30am | Poster: [GlucoFM](#glucofm), at the Atlanta site | Atlanta, Hall C1 |
| Thu 10 Dec, 10am–1pm | Poster: [AnyMo](#anymo) | ICC Sydney, Hall 1–4 |
| Thu 10 Dec, 5–8pm | Poster: [OOD detection in continual learning](#ood-cl) | ICC Sydney, Hall 1–4 |
| Fri 11 Dec | [FMTS workshop](#fmts): Flora's invited talk | ICC Sydney, Room C4.5 |
| Sat 12 Dec, 8:30am–6:30pm Paris time | [Grounded User Simulation workshop](#paris), co-organised by Flora | Paris, Palais des congrès |

## Papers
{: #papers}

### FOGO: Forgetting-aware Orthogonalization Optimizer
{: #fogo}

<span class="when">Tuesday 8 December, 10am–1pm · Hall 1–4, poster #S4726</span>
<p class="links"><a href="https://arxiv.org/abs/2606.10406">arXiv</a> <a href="https://neurips.cc/virtual/2026/poster/152816">NeurIPS</a> <a href="https://cruiseresearchgroup.github.io/FOGO/">Project page</a> <a href="https://github.com/cruiseresearchgroup/FOGO">Code</a></p>
<p class="authors">Toan Nguyen, Yang Liu, Trung Le, Celso de Melo, Flora Salim</p>

Forgetting is usually treated as a continual-learning problem, but it happens in ordinary training too: at every step, dominant mini-batch gradients suppress rare but useful update directions, and if that knowledge is never revisited the losses compound. FOGO is an optimizer that handles both cases. It spectrally orthogonalizes momentum updates so dominant directions cannot monopolise the step, and keeps a compact random-projection codebook of past directions so it can resolve conflicts with a lightweight orthogonal correction, without storing any raw data. Across class-imbalanced classification, continual visual learning, continual fine-tuning of LLaVA-7B and GPT-2 pretraining, FOGO improves convergence and knowledge retention over Adam and Muon.

### MAGE: Multi-Agent Self-Evolution with Co-Evolutionary Knowledge Graphs
{: #mage}

<span class="when">Tuesday 8 December, 10am–1pm · Hall 1–4, poster #S2805</span>
<p class="links"><a href="https://arxiv.org/abs/2605.10064">arXiv</a> <a href="https://neurips.cc/virtual/2026/poster/150998">NeurIPS</a> <a href="https://ruiyiyang01.github.io/mage-demo/">Project page</a> <a href="https://github.com/RuiyiYang01/mage-alg">Code</a></p>
<p class="authors">Ruiyi Yang, Zechen Li, Hao Xue, Imran Razzak, Flora Salim</p>

A self-evolving agent has to decide what to learn next and keep what it has already learned. MAGE stores that self-knowledge outside the model, in a knowledge graph of four co-evolving subgraphs. Its experience subgraph holds teacher-written corrections of past failures alongside the learner's own correct reasoning traces, and these are retrieved as task-specific guidance for a frozen execution model. The graph, a task-level search bandit and a skill-level routing bandit all update from the same reward stream while the backbone stays fixed. Across nine benchmarks, from mathematical reasoning and multi-hop question answering to financial reasoning, web navigation and an open-world survival game, MAGE performs strongly against prompt-based frozen-backbone baselines.

### Where Root Cause Analysis Fails: A Retrieval-Reranking Decomposition
{: #decomprca}

<span class="when">Tuesday 8 December, 5–8pm · Hall 1–4, poster #S2717 · Evaluations & Datasets track</span>
<p class="links"><a href="https://arxiv.org/abs/2609.36686">arXiv</a> <a href="https://neurips.cc/virtual/2026/poster/139698">NeurIPS</a> <a href="https://cruiseresearchgroup.github.io/DecompRCA/">Project page</a> <a href="https://github.com/cruiseresearchgroup/DecompRCA">Code</a></p>
<p class="authors">Hada Melino Muhammad, Luan Pham, Laure Barrière, Sachin Shetty, Leonardo Pulga, Flora Salim</p>

Root cause analysis (RCA) methods are scored with top@k accuracy, which mixes up two different failures: retrieval failure, where the true cause is never considered, and reranking failure, where it is considered but ranked too low. We separate the two and audit four widely used benchmarks. On industrial cyber-physical benchmarks, the statistical baseline that scores every sensor mis-ranks the true cause 79–100% of the time, and graph-based methods never clearly beat the best statistical baseline. On microservice benchmarks, retrieval is close to solved (98–100%). Guided by the decomposition, a two-stage pipeline with a multi-signal retriever and an LLM reranker matches or beats the best baseline's top@1 accuracy on all six benchmark suites, by up to 12 points, without a causal graph or labelled data.

### Discovering Programmatic Policies from Reinforcement Learning-Based Traffic Signal Controllers
{: #ppl-tsc}

<span class="when">Tuesday 8 December, 5–8pm · Hall 1–4, poster #S3205</span>
<p class="links"><a href="https://arxiv.org/abs/2611.19951">arXiv</a> <a href="https://neurips.cc/virtual/2026/poster/148335">NeurIPS</a> <a href="https://github.com/ForrestXie9/PPL-TSC">Code</a></p>
<p class="authors">Lindong Xie, Yang Zhang, Beiyu Song, Zeren Xing, Flora Salim, Edward Chung</p>

Deep reinforcement learning controls traffic signals well, but the learned controllers are opaque and hard to carry over to new intersections. PPL-TSC distils them into compact, human-readable programs. It runs an evolutionary search over phase utility functions, which score each candidate signal phase, with an LLM proposing and refining candidates. Each candidate is checked for validity and consistency with traffic-control principles, calibrated to match the reinforcement-learning teacher, and scored on both fidelity and traffic performance. The resulting policies are competitive with most teacher families, transfer better across scenarios and cost far less to compute.

### Imperfectly Imperfect: Evaluating Graded Cognitive Diversity in LLM Persona Simulations
{: #cogsuite}

<span class="when">Wednesday 9 December, 10am–1pm · Hall 1–4, poster #S2303 · Evaluations & Datasets track</span>
<p class="links"><a href="https://arxiv.org/abs/2611.10508">arXiv</a> <a href="https://neurips.cc/virtual/2026/poster/138966">NeurIPS</a> <a href="https://github.com/cruiseresearchgroup/CogSuite">Code</a></p>
<p class="authors">Sion Weatherhead, Ben R. Newell, Aaron Belbasis, Flora Salim</p>

LLM agents are increasingly used as synthetic participants in social and behavioural research. We test whether agents given different cognitive profiles actually reason and behave differently in the way people do, comparing them with 473 adults on two new tests, a Cognitive Reflection Test and a Behavioural Reflection Test, alongside established trait questionnaires. Across seven runs of four models, agents reproduce the human distributions of self-reported traits but not the spread in task performance: 49–100% of agents score full marks on the reflection tests, against under 10% of people. In the behavioural scenarios, every run over-produces 8 to 11 of 15 coded behaviours by at least 20 percentage points.

### Robust Residual Correction via Selective Deployment for Time Series Forecasting
{: #crc}

<span class="when">Wednesday 9 December, 5–8pm · Hall 1–4, poster #S2512</span>
<p class="links"><a href="https://arxiv.org/abs/2512.22428">arXiv</a> <a href="https://neurips.cc/virtual/2026/poster/154644">NeurIPS</a> <a href="https://github.com/cruiseresearchgroup/CRC">Code</a></p>
<p class="authors">Jianxiang Xie, Yuncheng Hua, Mingyue Cheng, Flora Salim, Hao Xue</p>

Correcting a forecaster's residuals after the fact can reduce error, but a corrector that is always on tends to overfit when the residual signal is weak, and can make forecasts worse. CRC pairs a conservative ridge corrector, with optional nonlinear refinement, with a deployment rule calibrated on validation data. It applies a correction only when held-out evidence shows a net error reduction over the frozen base forecaster. Across standard long-horizon benchmarks and several backbones, CRC lowers MSE and MAE for most dataset–backbone pairs, including a relative MSE reduction of more than 20% on Traffic.

### GlucoFM: A Dual-Stream Foundation Model for Continuous Glucose Monitoring
{: #glucofm}

<span class="when">Atlanta site · Wednesday 9 December, 4:30–7:30pm EST (Thursday 10 December, 8:30–11:30am Sydney) · Hall C1, poster #A1027</span>
<p class="links"><a href="https://arxiv.org/abs/2605.30865">arXiv</a> <a href="https://neurips.cc/virtual/2026/poster/152461">NeurIPS</a> <a href="https://github.com/Google-Health/consumer-health-research/tree/main/glucofm">Code</a></p>
<p class="authors">Zechen Li, Keerthana Natarajan, Weizhi Zhang, Menglian Zhou, Simon Lee, Yuwei Zhang, Max Xu, Zeinab Esmaeilpour, Flora Salim, Mark Malhotra, Lindsey Sunden, Shwetak Patel, Yuzhe Yang, Ahmed Metwally</p>

A collaboration with Google. GlucoFM is a lightweight foundation model for continuous glucose monitoring (CGM). It aligns irregular recordings to a 24-hour grid, keeps track of missing readings, and splits glucose dynamics into two streams: a slow glycemic trend and short-term deviations. It is pretrained on 109,066 hours of unlabelled CGM data from 477 people. Across four cohorts and seven phenotype-classification tasks, it gives the strongest linear-probing results among the models evaluated, improving average PR-AUC by 4.1 points over the best CGM-specific foundation model. The same frozen encoder also gives the lowest errors when predicting the two-hour glucose response to a meal.

### AnyMo: Geometry-Aware Setup-Agnostic Modeling of Human Motion in the Wild
{: #anymo}

<span class="when">Thursday 10 December, 10am–1pm · Hall 1–4, poster #S1120</span>
<p class="links"><a href="https://arxiv.org/abs/2605.22715">arXiv</a> <a href="https://neurips.cc/virtual/2026/poster/154127">NeurIPS</a> <a href="https://anymo-project.github.io/">Project page</a></p>
<p class="authors">Baiyu Chen, Zechen Li, Wilson Wongso, Lihuan Li, Xiachong Lin, Hao Xue, Benjamin Tag, Flora Salim</p>

Signals from wearable motion sensors (IMUs) depend heavily on the setup: where the sensor sits on the body, how it is mounted and oriented, the hardware and the sampling rate. That makes it hard to learn motion representations that transfer across devices and datasets. AnyMo simulates physically grounded IMU signals over dense placements on the body surface, pre-trains a graph encoder on them, turns readings from multiple positions into full-body motion tokens, and aligns those tokens with an LLM. In zero-shot activity recognition across 14 unseen datasets, it improves average accuracy by 11.7% and F1 by 11.6%. It also raises zero-shot IMU-to-text and text-to-IMU retrieval MRR by 15.9% and 28.6%.

### Out-of-Distribution Detection in Continual Learning
{: #ood-cl}

<span class="when">Thursday 10 December, 5–8pm · Hall 1–4, poster #S3903</span>
<p class="links"><a href="https://arxiv.org/abs/2610.25901">arXiv</a> <a href="https://neurips.cc/virtual/2026/poster/149012">NeurIPS</a> <a href="https://github.com/hdnugit/TAKAN/">Code</a></p>
<p class="authors">Nimeshika Udayangani Hewa Dehigahawattage, Flora Salim, Christopher Leckie, Sarah Erfani</p>

A collaboration with the University of Melbourne. A continual learner has to pick up new tasks without forgetting old ones, and also flag inputs it has never seen, without access to data from past tasks. Standard confidence-based OOD scores degrade in this setting. We propose a rehearsal-free framework inspired by Kolmogorov-Arnold Networks, whose local plasticity limits forgetting. A task-adaptive classifier, TA-KAN, controls activation locality per task to reduce recency bias and separate in-distribution from OOD inputs, and a geometry-guided OOD score complements its confidence without needing past data. The method reaches state-of-the-art OOD detection in continual learning while keeping in-distribution accuracy strong.

## Minds and Machines: People + Artificial General Intelligence
{: #minds-and-machines}

<span class="when">Friday 4 December, 7:30–9:30am · Hilton Sydney, 488 George St</span>

Before the conference starts, UNSW Engineering is hosting a breakfast on AGI and Physical AI, with support from NVIDIA. The panel will look at how AI models perceive, reason and act in the real world, and how people will work alongside them. Flora is on the panel with Meredith Ringel Morris (Google DeepMind), Fabio Ramos (NVIDIA and the University of Sydney) and Alexander Long (Pluralis Research). Sue Keay of the UNSW AI Institute moderates, and Julien Epps, Dean of UNSW Engineering, opens. [Event page](https://www.eventbrite.com.au/e/minds-and-machines-people-artificial-general-intelligence-tickets-2004932435887).

## ML4H 2026
{: #ml4h}

<span class="when">Sunday 6 December, 10:20am · Sydney Masonic Centre, Banquet Hall</span>

At [Machine Learning for Health](https://ml4h.ahli.cc), Flora gives a perspective talk, *Wearables as Sentinels: Connecting Personal Sensing with Infectious Disease Spread Modelling and Public Health*. It covers how data from personal wearables can feed into models of how infectious diseases spread, and into public health decisions. [Schedule](https://ml4h.ahli.cc/attend/schedule/).

## Australia–Korea AI Workshop
{: #australia-korea}

<span class="when">Monday 7 December, 8:30am–1:15pm · Michael Crouch Innovation Centre, UNSW Kensington</span>

Session 1 is a research exchange between UNSW and KAIST. It is run by the UNSW AI Institute, KAIST, the Australia–Korea Business Council and UNSW Founders, with funding from the Australia–Korea Foundation of the Department of Foreign Affairs and Trade. Flora speaks on agentic decision-making, with talks from Toby Walsh, Erik Meijering and Vinayak Dixit from UNSW, and Jong Chul Ye, Jaegul Choo, Seong Joon Oh, Se-Young Yun and Juho Lee from KAIST. The session is invite-only. [Event page](https://luma.com/7rtt6joo).

## Latent Space
{: #latent-space}

<span class="when">Tuesday 8 December, 6:30–10:30pm · Pyrmont</span>

UNSW Engineering and the UNSW AI Institute are hosting an evening on the harbour for NeurIPS attendees, with food, drinks and live music, and no talks. Flora is one of the hosts. Entry needs host approval, and the venue is shared once you're registered. [Register](https://luma.com/l9q2l215).

## FMTS workshop
{: #fmts}

<span class="when">Friday 11 December · ICC Sydney, Room C4.5</span>

Flora is an invited speaker at *Foundation Models for Temporal Systems: From Forecasting to World Modeling*. The workshop asks how time-series and foundation models should be trained, evaluated and deployed when temporal data is multimodal, irregular and shifting, with applications from climate to healthcare. [Workshop website](https://fmts-workshop.github.io).

## Grounded User Simulation, Paris
{: #paris}

<span class="when">Saturday 12 December, 8:30am–6:30pm Paris time · Palais des congrès, Room 352B</span>

At the Paris site, Flora co-organises *Grounded User Simulation for Model Evaluation and Training: Diversity, Fidelity, and Validity* with Yevgeniy Meyer, Krisztian Balog, Victor Barres and Preethi Seshadri. The workshop is about making simulated users realistic enough to train and evaluate models on. [Workshop page](https://neurips.cc/virtual/2026/workshop/137636).

## Find us
{: #find-us}

If you work on time series, spatio-temporal data, multimodal sensing, agents or trustworthy AI, come and talk to us at a poster or at one of the events above. Our code is on [GitHub](https://github.com/cruiseresearchgroup) and our models and datasets are on [Hugging Face](https://huggingface.co/CRUISEResearchGroup).

<p class="backtotop"><a href="#page-top">Back to top</a></p>

</div>
