---
title: Mistral releases Clipstral, an open-weight multimodal embedding model
date: 2026-11-30T14:41:16.530Z
format: news
summary: Mistral's Mistral Multimodal Embed, also called Clipstral, maps images,
  video and multilingual text into one embedding space under Apache 2.0.
description: Clipstral is an open-weight multimodal embedding model from Mistral
  that maps images, video and multilingual text into one shared space.
tags:
  - open-weights
  - inference
impact: info
action: review
status: current
briefing:
  changed: Mistral released Mistral Multimodal Embed, also known as Clipstral, an
    open-weight model that embeds images, videos and multilingual text into one
    shared embedding space.
  why: One shared embedding space lets a single index answer image, video and text
    queries, and the weights are published on Hugging Face under Apache 2.0.
  action: Read the technical report that ships with the weights, then time
    inference on your own hardware; the published latency was measured on a
    single NVIDIA H200 GPU.
sources:
  - title: Mistral Multimodal Embed, aka Clipstral | Mistral
    url: https://mistral.ai/news/mistral-multimodal-embed/
---

Mistral released Mistral Multimodal Embed, also known as Clipstral, an open-weight model that embeds images, videos and multilingual text into one shared embedding space. Its weights and inference code are on Hugging Face under the Apache 2.0 license, together with the technical report.

## What was released

Clipstral has 1.24B parameters: a 409M vision transformer, a 50M spatio-temporal encoder for video and a 783M text encoder. It processes images and video clips at their native resolution and aspect ratio, and multilingual text of any length. Its performance remains consistent across input resolutions from 224 to 1036 pixels.

## Why it matters in production

One shared embedding space lets a single index answer image, video and text queries instead of running a separate model per modality. Mistral compared Clipstral with 14 open-weight encoders across 37 benchmarks covering image and video retrieval and classification. On the XM3600 benchmark, with captions in 36 languages, it reaches 59.7 recall at 1 (R@1).

## What to do

Start with the technical report published alongside the weights, then re-measure latency on your own hardware. Mistral timed every model on a single NVIDIA H200 graphics processing unit (GPU) in bfloat16 with torch.compile at 448 px, so those figures are a starting point rather than a forecast for your deployment. Teams already running separate text and image encoders can compare both approaches on their own retrieval data before committing to an index format.

<!-- cspell:words Clipstral multimodal Multimodal spatio bfloat -->
