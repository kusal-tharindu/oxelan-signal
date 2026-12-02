---
title: Mistral adds output marking and detection in its products and inference layer
date: 2026-12-02T14:45:18.302Z
format: news
summary: Mistral has added generative output marking and detection using
  watermarking and signed metadata; Vibe enables it for hosted models except
  optical character recognition and speech transcription.
description: Mistral adds watermarking and signed metadata for generated output,
  plus detection tools; marking is off by default in Studio.
tags:
  - ai-governance
  - inference
impact: info
action: review
status: current
briefing:
  changed: Mistral announced generative output marking and detection in its
    products and inference layer, using watermarking and metadata.
  why: "The defaults differ by surface: Vibe has marking always on for hosted
    models except optical character recognition and speech transcription, while
    Studio leaves marking off by default."
  action: Teams that need marking in Studio will not get it by default; detection
    is available through the detection tools and mistral.ai/verify.
sources:
  - title: Content authenticity and detection tools for generative AI transparency |
      Mistral
    url: https://mistral.ai/news/content-authenticity/
---

Mistral announced the availability of generative output marking and detection in its products and inference layer. The marking relies on two complementary but independent techniques: watermarking and metadata. The metadata includes a digital signature and timestamp and follows the C2PA (Coalition for Content Provenance and Authenticity) specification.

On Mistral Private Cloud, the marking and detection rollout is in progress. Vibe users now also have output marking always on, and the solution applies to all Mistral and third-party models hosted in Vibe, except OCR (optical character recognition) models and speech transcription models.

## Why it matters

Mistral says the output marking features are aimed at compliance with regulations including the EU AI Act (the European Union's artificial intelligence regulation). Marking is off by default on the API (application programming interface) and in Studio.

## Detection tools

These two marks can be detected by detection tools, including an API and a detection UI (user interface) that Mistral created and is making available. Mistral offers its API detection tool and its public detection page at mistral.ai/verify.
