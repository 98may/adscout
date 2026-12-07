---
title: 'OmniPreRank: Progressive Computation Reuse for Pre-Ranking as a Step towards
  Unified Ranking'
source_url: https://arxiv.org/abs/2611.40289v1
company: bytedance
date: '2026-11-30'
evidence_tier: 1
language: en
track: modeling
full_text: complete
---

# Computer Science > Information Retrieval

# Title: OmniPreRank: Progressive Computation Reuse for Pre-Ranking as a Step towards Unified Ranking

Abstract: Unified ranking, which replaces the retrieval-and-ranking cascade with one model, is gaining attention in recommendation, but industrial advertising systems tightly couple each stage with bidding, candidate filtering, and business rules, making wholesale replacement costly. We pursue an incremental path: stages retain their decision roles while their models and computation are progressively merged, so later stages continue earlier computation rather than restarting. We instantiate this design as OmniPreRank, a multitask Transformer that merges computation across a filter within pre-ranking. Shallow and Deep heads at two depths of a shared backbone each predict a ranking signal and the transaction value used for bidding. The shallow round scores all candidates; after bidding and engine-side filtering, the deep round resumes from retained candidates' intermediate states. GPU state caching and request routing enable continuation across requests, while lowlatency data exchange between the prediction and GPU bidding services keeps the second bidding call within the latency budget. Deployed with a 16,000 $\to$ 2,000 $\to$ 400 funnel, OmniPreRank improves consistency with fine-ranking at both depths and increases RPM by 2.14%, retaining 91.1% of the RPM gain of full-candidate deep scoring, with 36.7% fewer prediction machines than the complete production fleet serving separate LTR and GMV models under equal request load. Fully deployed in production, OmniPreRank represents a practical step toward unified ranking, enabling successive decisions to share one model and progressively reuse computation.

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
