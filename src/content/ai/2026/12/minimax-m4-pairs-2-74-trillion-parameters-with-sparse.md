---
title: MiniMax M4 pairs 2.74 trillion parameters with sparse attention
date: 2026-12-10T10:48:55.035Z
format: news
summary: MiniMax's M4 model carries 2.74 trillion total parameters and activates
  66 billion per token, with MSA2 sparse attention across all 68 attention
  layers and a 1-million-token context window.
description: "MiniMax M4: 2.74 trillion total parameters, 66 billion active per
  token, MSA2 sparse attention across 68 layers, and a 1-million-token context."
tags:
  - inference
  - ai-governance
impact: info
action: review
status: current
briefing:
  changed: MiniMax published details of M4, a natively multimodal model with 2.74
    trillion total parameters, 66 billion active parameters per token, and a
    1-million-token context window.
  why: Sparse attention across all 68 attention layers is claimed to cut per-token
    KV cache by 4× and raise prefilling and decoding throughput by 4.48× and 8×,
    which is where long-context serving cost is set.
  action: Note that the general-purpose release has attenuated cybersecurity
    capabilities, and that a separate Cyber edition is planned for compliant
    security research institutions.
sources:
  - title: "MiniMax M4: The Intelligence Frontier Under Compute Constraints -
      MiniMax Research"
    url: https://www.minimax.io/blog/m4
---

## What changed

MiniMax has published technical details of M4, which it describes as natively multimodal with 2.74 trillion total parameters and 66 billion active parameters per token. The model carries a 1-million-token context window. The architectural centerpiece is MSA2 (MiniMax Sparse Attention 2), a sparse attention mechanism that MiniMax says all 68 attention layers of M4 adopt.

## Why it matters in production

MiniMax reports that MSA2 reduces per-token KV (key-value) cache requirements by 4× compared with the previous version. The KV cache is the per-token memory a serving stack keeps so earlier context does not have to be recomputed, so that reduction changes how much context fits inside a given memory budget. MiniMax also reports prefilling throughput up 4.48× and decoding throughput up 8×.

## Training, price and comparisons

MiniMax says it spent the equivalent of 20% of pre-training compute on M4's reinforcement learning. It trained specialist models across 28 distinct domains and merged them into a single unified model. List pricing is $0.80 per million input tokens, $3.10 per million output tokens, and $0.05 per million cached input tokens. At an output speed of 100 tokens per second (TPS), MiniMax reports that M4 on Huawei's 950DT delivers 3× the throughput of Kimi K3.1 on NVIDIA's GB300.

## Benchmarks and demonstrations

M4 scores 38.2 on Posttrain Bench v1.2, which evaluates post-training capability. In one demonstration, MiniMax says M4 wrote 120,000 lines of pure Rust across more than 4,000 tool calls to build a graphical desktop browser. The model's zero-dependency JavaScript engine spans 32,000 lines and supports core language features through ES2022.

## What to do

MiniMax says it attenuated certain cybersecurity capabilities in the publicly released general-purpose version of M4. A dedicated Cyber edition will be offered separately to compliant security research institutions. Teams budgeting a deployment should check the input, output and cached-input price points against their own token mix. Capacity planning should start from the reported KV cache reduction and throughput figures rather than a general assumption about long-context cost.

<!-- cspell:words multimodal Kimi Posttrain -->
