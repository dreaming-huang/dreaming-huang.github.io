---
title: "BuildingBlock: A Hybrid Approach for Structured Building Generation"
collection: publications
category: conferences
permalink: /publication/BuildingBlock
venue: 'ACM SIGGRAPH 2025'
date: 2025-04-01
paperurl: 'https://arxiv.org/pdf/2505.04051'
oralpresentationurl: 'https://www.youtube.com/watch?v=iqTd2-4jPDs'
projecturl: 'https://dreaming-huang.github.io/BuildingBlock-page/'
codeurl: 'https://github.com/Tencent/BuildingBlock'
ppturl: '/files/BuildingBlock-slides.pdf'
teaser: buildingblock_teaser.png
alt: "BuildingBlock teaser showing two-phase building generation from a text description and incremental layout editing."
blurb: "A hybrid method that integrates generative models, procedural content generation, and large language models to produce diverse, structured, and hierarchically coherent 3D buildings."
author_note: "*Junming Huang and Chi Wang are co-first authors."
author: [Junming Huang*, Chi Wang*, Letian Li, Changxin Huang, Qiang Dai, Weiwei Xu]
---

Three-dimensional building generation is vital for applications in gaming, virtual reality, and digital twins, yet current methods face challenges in producing diverse, structured, and hierarchically coherent buildings. We propose a hybrid approach that integrates generative models, procedural content generation (PCG), and large language models (LLMs) to address these limitations. Specifically, our method introduces a two-phase pipeline: the Layout Generation Phase (LGP) and the Building Construction Phase (BCP).

LGP reframes box-based layout generation as a point-cloud generation task, utilizing a newly constructed architectural dataset and a Transformer-based diffusion model to create globally consistent layouts. With LLMs, these layouts are extended into rule-based hierarchical designs, seamlessly incorporating component styles and spatial structures.

The BCP leverages these layouts to guide PCG, enabling local-customizable, high-quality structured building generation. Experimental results demonstrate our method’s effectiveness in generating diverse and hierarchically structured buildings, achieving state-of-the-art results on multiple benchmarks, and paving the way for scalable and intuitive architectural workflows.
