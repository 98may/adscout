---
title: Scenario- and Value-Aware Model Scaling for Ad Ranking on Heterogeneous Traffic
source_url: https://arxiv.org/abs/2612.00834v1
company: bytedance
date: '2026-12-01'
evidence_tier: 1
language: en
track: modeling
full_text: complete
---

# Computer Science > Information Retrieval

# Title: Scenario- and Value-Aware Model Scaling for Ad Ranking on Heterogeneous Traffic

Abstract: Scaling up dense parameters has become an effective way to improve industrial ranking models. In advertising, however, a single ranking model often serves highly heterogeneous traffic: in Tencent's advertising system, over ten thousand ad slots span diverse platforms, scenarios, and media, and the top 20% of requests account for over 80% of revenue. Under such traffic, uniform scaling is both costly, because inference cost grows across all requests while incremental revenue concentrates in a few slots, and less effective, because weakly represented scenario signals are diluted as the model grows. We propose Moira, a framework that co-designs model expressiveness and inference-resource allocation. Its Multi-Scenario Mixer (MoMixer) injects scenario information at tokenization and into every block through scenario-aware gating and token prefixes, and sparsifies token mixing to keep sparse scenario features from being dominated. Moira jointly trains a full and a lite branch over a shared embedding table and routes each request by the commercial value of its ad slot, reserving the full branch's capacity for high-value requests while serving low-value traffic at low cost. Offline, MoMixer outperforms RankMixer and RankUp at comparable parameters and floating-point operations (FLOPs) and yields token representations of higher effective rank. Online, Moira scales the ranking model to 16.7 times the parameters of the production baseline while increasing total serving resources by only 11.7%, and a 12-day A/B test shows a 1.96% gain in overall gross merchandise value (GMV). Moira is now fully deployed in production.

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
