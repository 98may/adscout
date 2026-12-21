---
title: 'RecFormer: Unified Feature Interaction and Sequence Modeling from Co-Scaling
  to Industrial Serving'
source_url: https://arxiv.org/abs/2612.26106v1
company: bytedance
date: '2026-12-16'
evidence_tier: 1
language: en
track: modeling
full_text: complete
---

# Computer Science > Information Retrieval

# Title: RecFormer: Unified Feature Interaction and Sequence Modeling from Co-Scaling to Industrial Serving

Abstract: Industrial ranking models increasingly unify feature interaction and sequence modeling to scale dense capacity and sequence length. Yet most existing unified backbones struggle to handle heterogeneous fields and multi-domain histories while balancing efficiency with bidirectional information flow, often incurring high complexity or behavioral noise. We propose RecFormer, a unified Encoder--Decoder architecture designed for dense--sequence co-scaling and industrial serving. A Domain-Aware SeqEncoder (DASE) applies domain-specific attention to each behavior domain without candidate conditioning for efficient encoding, while a Target-Aware SeqEncoder (TASE) updates compact Seq Memory Tokens condensed from long histories with candidate feedback. A SeqDecoder then reads both encoded sequences and Seq Memory Tokens into heterogeneous non-sequential tokens for scalable feature interaction. We co-design this architecture with training and serving optimizations such as ragged operators, agentic kernel fusion, user-shared precomputation, and mixed-precision inference. Experiments on public benchmarks and an industrial advertising dataset show that RecFormer outperforms prior baselines and scales steadily with dense capacity and sequence length. In production, multi-channel distillation transfers knowledge from an 11.5B offline teacher to a 3.5BA1.9B student with 12K sequences for online serving. Deployed to full traffic in Weixin Video Accounts Ads pCVR without increasing serving cost, RecFormer-1.1B achieves a +2.16% GMV lift over MixFormer-1.1B, and scaling further to RecFormer-3.5BA1.9B adds another +3.12% GMV lift with higher serving throughput.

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
