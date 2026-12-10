---
title: Anthropic and OpenAI trade loss curves as a frontier pacing metric
date: 2026-12-10T11:04:39.837Z
format: news
summary: Anthropic's Jared Kaplan published the lab's pretraining loss curve
  after OpenAI's Jakub Pachocki published his, and released models show loss and
  a separate capability score diverging.
description: Anthropic and OpenAI have both published pretraining loss curves,
  and released models show loss and capability scores parting ways.
tags:
  - ai-governance
  - threat-model
action: review
status: current
briefing:
  changed: Anthropic's Jared Kaplan published Anthropic's pretraining loss curve
    in response to OpenAI's Jakub Pachocki, who had published OpenAI's
    pretraining loss trend going back to GPT-3.5.
  why: "Released models show loss and capability scores moving apart: GPT-4.5 had
    a lower loss than o3 but a lower AECI score, and a loss-based limit would
    have blocked the weaker model first."
  action: Treat a single loss threshold as partial and read it next to capability
    evaluations such as the AECI when assessing how a lab measures its models.
sources:
  - title: Measuring model capabilities for pacing the frontier
    url: https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
---

Anthropic co-founder and Chief Science Officer Jared Kaplan published Anthropic's pretraining loss curve in response to OpenAI's Jakub Pachocki, who had published OpenAI's pretraining loss trend going back to GPT-3.5. Pachocki had proposed that labs adopt common limits based on loss and other measurements, with a commitment not to cross each limit until their ability to understand and monitor AI behavior reaches a particular milestone.

## What the metric measures

Pretraining loss, often expressed as perplexity, measures the ability of raw pretrained large language models (LLMs) to compress information in text. It does not depend on the second stage of training, reinforcement learning (RL). The post holds that loss is still a far better metric for model capabilities than total training compute.

## Where loss and capability diverge

GPT-4o and o1 were presented as a single point with a loss of about 0.904, and o3's loss was slightly lower at 0.902. For those models the AECI, an index score reported in the post, rose from 127 for GPT-4o to 142.5 for o1 and 149 for o3. GPT-4.5 had a loss of about 0.876, lower than o3's 0.902, but an AECI score of only 137. Claude 3.5, 3.6, and 3.7 Sonnet had near-identical pretraining losses but AECI scores of 130, 133, and 140.

## Why it matters

A policy limit based on loss would have blocked GPT-4.5 before it blocked o3, even though o3 was more capable according to the AECI. Making loss look worse is effectively free, because loss is not what customers or lab employees benefit from. If pretraining is capped and RL is not, the post expects labs to do more RL, with swarms of small, cheap models optimized very hard with RL as the natural result.

## What to watch

The two labs' best released models have stayed within about 10 points of each other on the AECI, and both Anthropic and OpenAI have already committed to embedded evaluators. Most Claude models Anthropic released this year, including ones that pushed the capability frontier, were trained with less compute than 1e26 FLOPs (floating-point operations).

<!-- cspell:words Kaplan pretraining Jakub Pachocki AECI Pretraining pretrained -->
