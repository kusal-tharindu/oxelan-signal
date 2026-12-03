---
title: Keyrings adds a diversity-preserving LLM watermark, and TextOrca sharpens
  detection
date: 2026-12-02T14:43:18.178Z
format: news
summary: A new sampling-time watermark, Keyrings, aims to keep repeated prompts
  diverse while its TextOrca detector reports a conservative p-value and finds
  more watermarked TextSeal outputs.
description: Keyrings pairs a sampling-time LLM watermark with TextOrca, a
  detector that reports a conservative p-value and detects more watermarked
  TextSeal outputs.
tags:
  - llm-security
  - inference
impact: info
action: review
status: current
briefing:
  changed: Keyrings is a sampling-time watermark for LLM text, and TextOrca is its
    detector.
  why: The design samples one hidden keyring per request to restore diversity
    across repeated prompts, while TextOrca reports a grounded conservative
    p-value and, on the same TextSeal outputs, detects more watermarked
    responses than TextSeal's official entropy-weighted detector.
  action: Evaluate the detection claims against your own outputs; the cited claims
    do not list fixed versions or a mitigation step.
sources:
  - title: "Keyrings and TextOrca: a diversity-preserving, distortion-free watermark
      and a stronger detector, served under speculative decoding | Mistral"
    url: https://mistral.ai/news/keyrings-textorca-watermark/
---

## What changed

Keyrings is a sampling-time watermark for large language model (LLM) text, and TextOrca is its detector. Keyrings holds L keyrings of m keys and samples one hidden keyring per request, restoring diversity across repeated prompts. Each token is drawn with the Gumbel-max trick, using Gumbel noise from a secret pseudorandom function (PRF) keyed on the previous tokens, so every individual step is exactly distributed as the model's next-token law. As an option, Keyrings can mix the keyed Gaussian with private noise at correlation rho, the Gaussian copula of AutoMark.

## Diversity controls

A short bootstrap buffer samples the first 3 response tokens without watermarking so repeated requests can diverge from the start. Context deduplication skips watermarking whenever a context window repeats within the same response. Keyrings is deterministic given the keyring and context window; two requests that draw the same keyring and context window receive identical Gumbel noise, and the probability two requests for the same prompt draw the same keyring is 1/L.

## Detection and benchmarks

TextOrca returns a grounded conservative p-value: a weighted sum of exponentials with a closed-form tail. On the same TextSeal outputs, TextOrca detects more watermarked responses than TextSeal's official entropy-weighted detector. At matched diversity cost on 256-token ML4 outputs and a 0.1% false positive rate (FPR) target, Keyrings and Keyrings + Copula detect 91–95% of watermarked responses. Keyrings and Keyrings + Copula outperform comparable SynthID-Text, textGrain, and TextSeal-2 detectors. The detection lead holds on Qwen3.6-27B and Qwen3.5-9B. On served quality and agentic benchmarks, the claims report no significant difference. The method's guarantees are machine-checked in Lean 4 + Mathlib.

## What to do

Teams should evaluate the detection claims against their own outputs. The cited claims do not list fixed versions or a mitigation step.

<!-- cspell:words Keyrings keyrings exponentials Qwen Mathlib -->
