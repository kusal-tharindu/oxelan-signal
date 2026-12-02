---
title: Gemini 4 Live cuts voice latency as Live Translate speeds translation
date: 2026-12-02T17:42:52.903Z
format: news
summary: Gemini 4 Live cuts initial latency to 0.39 seconds; Gemini 4 Live
  Translate reduces live translation wait times to under two seconds across more
  than 70 languages.
description: Gemini 4 Live cuts initial latency to 0.39 seconds; Gemini 4 Live
  Translate reduces live translation wait times to under two seconds.
tags:
  - inference
  - ai-agents
impact: info
action: review
status: current
briefing:
  changed: Google's Gemini 4 Live and Gemini 4 Live Translate deliver real-time
    audio with live translation across 70+ languages and over 2,000 expressive
    voices.
  why: Gemini 4 Live cuts time to first audio by over 3x compared to Gemini 3.8
    Live and initial latency to 0.39 seconds; Gemini 4 Live Translate drops wait
    times from over three seconds to under two seconds.
  action: Test both models in Google AI Studio and the Gemini Live API, where they
    are rolling out.
sources:
  - title: Introducing Gemini 4 Live and Gemini 4 Live Translate
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
---

## What changed

Google's Gemini 4 Live and Gemini 4 Live Translate deliver real-time audio with live translation across 70+ languages and over 2,000 expressive voices. Gemini 4 Live cuts time to first audio by over 3x compared to Gemini 3.8 Live.

## Why it matters in production

Initial latency falls to 0.39 seconds, from over a second in the previous generation. Gemini 4 Live Translate cuts initial live translation start time nearly in half across more than 70 languages. Translation wait times drop from over three seconds to under two seconds. At high thinking, Gemini 4 Live reaches a 79.6% Tau Voice v2 score, up from 65.1% on Gemini 3.8 Live. Separately, Google ran automated benchmarks across 1,500 speech segments spanning 12 language pairs from FLORAS, ACL 60/60, and MCIF.

## Availability

Gemini 4 Live is already available in Antigravity and the Gemini app, and is rolling out in Search. Gemini 4 Live Translate is rolling out in Google Translate and Google Meet. Both models are rolling out in Google AI Studio and the Gemini Live API. In Search Live, Gemini 4 Live brings multimodal output to voice conversations, rolling out globally over the coming weeks. In Antigravity, it powers native voice mode across the desktop app and CLI. In the Gemini app, Gemini 4 Live adds voices with local accents from the U.S., U.K., India, Indonesia, South Korea, and Brazil.

## Developer features

More than 2,000 production-ready voices are available to developers in Google AI Studio and the Gemini Live API for both models. Custom voice replication is available to Tier 3 projects in the Gemini API, backed by verbal consent verification and safety guardrails. Proactive video lets Gemini 4 Live analyze a live camera or screen feed and speak up when the scene changes. It is available via a toggle in Google AI Studio and in preview in the Gemini Live API.

<!-- cspell:words MCIF multimodal -->
