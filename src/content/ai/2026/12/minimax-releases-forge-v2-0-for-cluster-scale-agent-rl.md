---
title: MiniMax releases Forge V2.0 for cluster-scale agent RL
date: 2026-12-10T10:47:57.525Z
format: news
summary: MiniMax released Forge V2.0, a native agent RL framework targeting 3T
  parameters, a 1M context window, and 10,000-accelerator clusters, alongside
  the open-weight MiniMax M4.
description: Forge V2.0 adds AFlow, checkpointing and hot-switching for
  large-scale agent RL; MiniMax M4 is the open-weight model behind the runs.
tags:
  - ai-agents
  - open-weights
  - inference
impact: info
action: review
status: current
briefing:
  changed: MiniMax released Forge V2.0, a native agent RL framework that targets
    RL scaling at 3T parameters, a 1M context window, and 10,000-accelerator
    cluster scale.
  why: MiniMax reports throughput gains from predictive rollout scheduling and
    faster long-tail inference, plus checkpointing and expert hot-switching for
    large runs.
  action: Review the Forge V2.0 write-up for the scheduling, checkpointing and
    hot-switching details before evaluating it.
sources:
  - title: "Forge V2.0: Cluster-Scale Agentic RL Systems and Algorithms Behind
      MiniMax M4 - MiniMax Research"
    url: https://www.minimax.io/blog/forge-v2
---

MiniMax has released Forge V2.0, a native reinforcement-learning (RL) framework for agent training. The company says Forge V2.0 tackles RL scaling at 3T parameters, a 1M context window, and 10,000-accelerator cluster scale.

## What changed

MiniMax also released MiniMax M4, which the company describes as a new state of the art among open-weight models across coding, long-horizon agentic tasks, and multimodal reasoning. During M4 development, dozens of Domain-Expert RL and Multi-Teacher On-Policy Distillation (MOPD) runs executed in parallel across a 10,000-accelerator cluster.

Forge V2.0 keeps the colocated rollout-and-training design with Partial Rollout. It also spins out agent-harness integration, wire protocols, and upper-layer task orchestration into an independent framework called AFlow.

## Performance and scale

MiniMax reports that predictive rollout scheduling boosts effective rollout throughput by 51% versus a fixed prefill-decode (P/D) split, and by 13% versus lagging reactive switching. On M4, Forge performs in-place P/D hot-switching in 5–10 seconds.

Fast MegaEngine exceeds 835 tokens per second (tok/s) for a single request at a DSpark acceptance length of 5, and reaches 4,550 tok/s aggregate throughput at 32 concurrent requests. MiniMax says it cuts long-tail trajectory inference time by roughly 60% on production long-horizon agent workloads and speeds up end-to-end rollout by 1.2×–1.3×.

## Why it matters

A single M4 MOPD run may have 40+ domain-specialized expert models scoring student-generated trajectories at once. Forge V2.0 adds a unified Checkpoint Service and a cluster-wide standby node pool, plus Delta-Based Expert Hot-Switching. The Forge V2.0 write-up documents the scheduling, checkpointing and hot-switching details.

<!-- cspell:words checkpointing multimodal MOPD -->
