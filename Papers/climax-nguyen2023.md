---
title: "ClimaX: A Foundation Model for Weather and Climate"
aliases: [ClimaX]
citekey:
authors: [Tung Nguyen, Johannes Brandstetter, Ashish Kapoor, Jayesh K. Gupta, Aditya Grover]
year: 2023
venue: "ICML 2023"
arxiv: "2301.10343"
url: "https://proceedings.mlr.press/v202/nguyen23a.html"
pdf: "[[Assets/PDFs/climax-nguyen2023.pdf]]"
html:
tags:
  - weather-ml
  - foundation-model
  - vision
arxiv_categories:
  - cs.LG
  - physics.ao-ph
keywords:
  - foundation model
  - variable tokenization
  - cross-attention
  - weather forecasting
  - climate projection
  - downscaling
  - CMIP6
  - ERA5
  - WeatherBench
status: unread
rating:
date_added: 2026-03-17
---

## Summary

First weather/climate foundation model. Uses ViT with variable-specific tokenization and cross-attention to handle heterogeneous climate variables. Pretrained on CMIP6, fine-tuned on ERA5 for forecasting, downscaling, and climate projection.

## Method


## Key Results


## Relevance

Pioneering work — defines the weather FM paradigm. Variable tokenization idea is important for multi-variable weather data. No contrastive objective — opportunity for our work to show CL adds value on top of this architecture.

## Related Papers

- [[2304.08754]] — W-MAE: MAE-specific pretraining
- [[2409.13598]] — Prithvi WxC: scaled up approach
- [[2507.12144]] — FourCastNet 3: different architecture
