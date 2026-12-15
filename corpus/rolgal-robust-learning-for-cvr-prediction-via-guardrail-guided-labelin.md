---
title: 'RoLGaL: Robust Learning for CVR Prediction via Guardrail-Guided Labeling'
source_url: https://arxiv.org/abs/2612.15876v1
company: bytedance
date: '2026-12-09'
evidence_tier: 1
language: en
track: modeling
full_text: complete
---

# Computer Science > Machine Learning

# Title: RoLGaL: Robust Learning for CVR Prediction via Guardrail-Guided Labeling

Abstract: Modern ads ranking systems update models daily or hourly to track shifting user behavior. However, continual training exposes CVR prediction to heterogeneous and non-stationary label noise from accidental clicks, delayed attribution, and system artifacts. Such noisy updates can overwrite stable user preference patterns, leading to catastrophic forgetting. We introduce RoLGaL (Robust Learning with Guardrail-Guided Labeling), a framework for robust continual CVR training. RoLGaL combines label diffusion, guardrail-guided correction, and a multi-head auxiliary architecture to construct adjusted labels for auxiliary supervision. Rather than replacing the serving target, RoLGaL applies these adjusted labels solely to an auxiliary task, improving representation robustness while preserving primary-head calibration and adding zero inference latency. On the Criteo Attribution dataset, RoLGaL improves AUC by 0.25% and reduces LogLoss by 0.55%. Under simulated label corruption, it achieves 0.31% and 0.34% AUC lifts at 1% and 5% noise, respectively. In large-scale A/B testing at a leading advertising platform, RoLGaL achieves a statistically significant 0.23% lift in a primary revenue-related business metric with zero inference overhead, and has since been deployed across 10+ production CVR models.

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
