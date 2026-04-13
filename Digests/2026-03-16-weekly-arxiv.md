---
title: "Weekly arXiv Digest — 2026-03-16"
type: digest
source: "arXiv, Semantic Scholar, HuggingFace Papers"
date: 2026-03-16
tags:
  - contrastive-learning
  - self-supervised
  - object-centric
  - weather-ml
  - remote-sensing
  - foundation-model
---

## Scope

Recent papers across all tracked keywords and arXiv categories, collected 2026-03-16.

## Contrastive / Self-Supervised Learning

### 1) A Survey on Self-supervised Contrastive Learning for Multimodal Text-Image Analysis
- **arXiv**: https://arxiv.org/abs/2503.11101
- **Date**: March 2025
- **Summary**: Comprehensive survey on SSL contrastive methods for multimodal text-image analysis, covering feature extraction from unlabeled data without manual labeling.
- **Relevance**: Broad overview of the CL+multimodal intersection, useful reference for your research.

### 2) Self-Supervised Contrastive Learning is Approximately Supervised Contrastive Learning
- **arXiv**: https://arxiv.org/abs/2506.04411
- **Date**: 2025
- **Summary**: Shows standard CL objectives implicitly approximate a supervised variant (negatives-only SCL), and the gap vanishes as the number of semantic classes increases.
- **Relevance**: Theoretical insight into why contrastive learning works — connects SSL and supervised CL.

### 3) A Generalized Learning Framework for Self-Supervised Contrastive Learning
- **arXiv**: https://arxiv.org/abs/2508.13596
- **Date**: August 2025
- **Summary**: Generalizes SSCL to a framework with aligning + constraining parts. Analyzes BYOL, Barlow Twins, and SwAV under this lens.
- **Relevance**: Unifying framework for CL methods you're studying.

### 4) An Augmentation Overlap Theory of Contrastive Learning
- **arXiv**: https://arxiv.org/abs/2511.03114
- **Date**: November 2025
- **Summary**: Relaxes the conditional independence assumption to augmentation overlap; proposes that aggressive augmentations increase intra-class overlap.
- **Relevance**: New theoretical perspective on data augmentation in CL.

### 5) Self-Supervised Contrastive Learning for Long-term Forecasting
- **arXiv**: https://arxiv.org/abs/2402.02023
- **Date**: 2024
- **Summary**: Applies SSL contrastive methods to long-term time-series forecasting.
- **Relevance**: Bridges CL + time-series, directly relevant to weather ML.

## Object-Centric / Slot Attention

### 6) Identifiable Object-Centric Representation Learning via Probabilistic Slot Attention
- **arXiv**: https://arxiv.org/abs/2406.07141
- **Date**: June 2024
- **Summary**: Probabilistic slot attention with aggregate mixture prior, providing slot identifiability guarantees without supervision.
- **Relevance**: Advances slot attention with theoretical identifiability.

### 7) Temporally Consistent Object-Centric Learning by Contrasting Slots
- **arXiv**: https://arxiv.org/abs/2412.14295
- **Date**: December 2024
- **Summary**: Maintains temporal consistency in object-centric models using contrastive learning between slots across frames.
- **Relevance**: Combines CL + slot attention for video — intersects two of your research areas.

### 8) SOLD: Reinforcement Learning with Slot Object-Centric Latent Dynamics
- **arXiv**: https://arxiv.org/abs/2410.08822
- **Date**: October 2024
- **Summary**: Combines model-based RL with slot attention for object-centric latent dynamics.
- **Relevance**: Slot attention applied to dynamics modeling.

## Weather ML

### 9) FourCastNet 3: Geometric Approach to Probabilistic ML Weather Forecasting
- **arXiv**: https://arxiv.org/abs/2507.12144
- **Date**: July 2025
- **Summary**: Surpasses leading conventional ensemble models, rivals diffusion-based methods, 8-60x faster, calibrated up to 60-day lead times.
- **Relevance**: State-of-the-art in ML weather prediction.

### 10) Seasonal Forecasting using GenCast
- **arXiv**: https://arxiv.org/abs/2509.06457
- **Date**: September 2025
- **Summary**: Extends Google DeepMind's GenCast to seasonal timescales with prescribed SST.
- **Relevance**: Pushing ML weather models from medium-range to seasonal.

### 11) Improving Severe Weather Prediction through Transformer Post-processing
- **arXiv**: https://arxiv.org/abs/2505.11750
- **Date**: May 2025
- **Summary**: Decoder-only transformers for post-processing Pangu-Weather output for severe weather guidance. First study using transformers for this task.
- **Relevance**: Practical deployment of ML in severe weather forecasting.

### 12) Modernizing CNN-based Weather Forecast Model (KAI)
- **arXiv**: https://arxiv.org/abs/2507.10893
- **Date**: July 2025
- **Summary**: Competitive accuracy with only 1 Nvidia L40s GPU in 12 hours training. Focus on computational efficiency.
- **Relevance**: Efficient weather ML — important for practical adoption.

## Remote Sensing Foundation Models

### 13) Any Model, Any Place, Any Time: RS Foundation Model Embeddings On Demand
- **arXiv**: https://arxiv.org/abs/2602.23678
- **Date**: February 2026
- **Summary**: Addresses practical adoption and fair comparison challenges in RS foundation models by providing embeddings on demand.
- **Relevance**: Very recent, directly on RS foundation models.

### 14) Foundation Models in Remote Sensing: From Unimodality to Multimodality
- **arXiv**: https://arxiv.org/abs/2603.00988
- **Date**: March 2026
- **Summary**: Comprehensive survey on the evolution of RS foundation models toward multimodal approaches.
- **Relevance**: Latest survey — essential reading for RS foundation model research.

### 15) Any-Optical-Model: A Universal Foundation Model for Optical Remote Sensing
- **arXiv**: https://arxiv.org/abs/2512.17224
- **Date**: December 2025
- **Summary**: Handles arbitrary band compositions, sensor types, and resolution scales. SOTA on 10+ datasets under band-missing, cross-sensor, and cross-resolution conditions.
- **Relevance**: Universal RS model, addresses real-world deployment challenges.

### 16) SkyMoE: Vision-Language Foundation Model for Geospatial Interpretation
- **arXiv**: https://arxiv.org/abs/2512.02517
- **Date**: December 2025
- **Summary**: MoE vision-language model for multimodal, multi-task RS interpretation.
- **Relevance**: VLM + MoE + remote sensing intersection.

### 17) How Much of a Model Do We Need? Redundancy in RS Foundation Models
- **arXiv**: https://arxiv.org/abs/2601.22841
- **Date**: January 2026
- **Summary**: Measures representational redundancy across 6 RS foundation models using post-hoc slimming.
- **Relevance**: Efficiency analysis of RS foundation models.

## Worth Reading

- [[Papers/2412.14295]] — Contrasting slots: combines your CL + object-centric interests
- [[Papers/2603.00988]] — Latest RS foundation model survey (March 2026)
- [[Papers/2507.12144]] — FourCastNet 3: new SOTA in ML weather
- [[Papers/2402.02023]] — SSL contrastive for time-series forecasting
