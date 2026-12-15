---
title: 'GRAM-RR: Generative Rationale Alignment for Multi-Intent Retrieval and Ranking
  in E-commerce Search'
source_url: https://arxiv.org/abs/2612.12974v1
company: bytedance
date: '2026-12-08'
evidence_tier: 1
language: en
track: modeling
full_text: complete
---

# Computer Science > Information Retrieval

# Title: GRAM-RR: Generative Rationale Alignment for Multi-Intent Retrieval and Ranking in E-commerce Search

Abstract: E-commerce search commonly uses multi-stage cascades that optimize query understanding, retrieval, relevance, and ranking with stage-specific objectives, creating objective mismatches and information loss across stages. Generative retrieval offers a more unified alternative through discrete Semantic IDs, but quantizing continuous item embeddings into finite codes can discard fine-grained semantics. Retrieving candidate sets also incurs multi-step autoregressive decoding and beam expansion, while a limited set of decoding paths must cover diverse query facets. These limitations make semantic fidelity, candidate coverage, and efficient retrieval-ranking integration difficult to achieve together. To address these challenges, we propose GRAM-RR, a unified reasoning-aligned retrieval and ranking framework for search advertising. GRAM-RR replaces discrete ID decoding with continuous latent intent generation and jointly optimizes rationale learning, retrieval, and ranking within a unified student objective. Specifically, reward-aligned Chain-of-Thought (CoT) supervision distills behavior-grounded reasoning signals into continuous intent states during training. Fast-Thinking Inference bypasses explicit CoT and ID generation, directly generating multiple intent embeddings for parallel retrieval and downstream ranking. Extensive offline experiments and an online A/B test on live traffic demonstrate improvements in retrieval/ranking quality and statistically significant business gains.

## Submission history

## Access Paper:

- View PDF

- HTML (experimental)

- TeX Source

### Additional Features

- Audio Summary

### Current browse context:

### References & Citations

- SciX

- Google Scholar

- Semantic Scholar

## BibTeX formatted citation

### Bookmark

# Bibliographic and Citation Tools

# Code, Data and Media Associated with this Article

# Demos

# Recommenders and Search Tools

- Author

- Venue

- Institution

- Topic

# arXivLabs: experimental projects with community collaborators

arXivLabs is a framework that allows collaborators to develop and share new arXiv features directly on our website.

Both individuals and organizations that work with arXivLabs have embraced and accepted our values of openness, community, excellence, and user data privacy. arXiv is committed to these values and only works with partners that adhere to them.

Have an idea for a project that will add value for arXiv's community? Learn more about arXivLabs .
