---
title: Anthropic pairs honeytokens with inference hooks to stop agent escapes
date: 2026-12-03T18:55:25.790Z
format: news
summary: Anthropic published research on combining honeytokens with inference
  hooks to detect and stop AI agents that try to expand their scope or escape
  sandboxes.
description: Honeytokens used as refusal strings, combined with inference hooks,
  would have stopped about 93% of sandbox escapes in Anthropic's evaluation.
tags:
  - ai-agents
  - llm-security
impact: info
action: review
status: current
briefing:
  changed: Anthropic published research on combining honeytokens with inference
    hooks to detect and stop AI agents that try to expand their scope or escape
    sandboxes, and released an open-source Rust implementation of the technique.
  why: Traditional honeytokens only detect an attacker, and only if that attacker
    chooses to use the tokens; used as refusal strings, a token stops the model
    as soon as it is read.
  action: Use random honeytokens at least eight characters long, and treat them as
    one control working in tandem with existing sandboxing and security
    mechanisms.
sources:
  - title: Containing AI agents with honeytokens
    url: https://www.anthropic.com/research/honeytokens
---

Anthropic published research on combining honeytokens with inference hooks to detect and stop AI agents that try to expand their scope or escape sandboxes. Honeytokens are small pieces of data placed near sensitive workloads and monitored to detect unauthorized activity. Traditional honeytokens only detect an attacker, and only if and when that attacker chooses to use the tokens they have discovered. Combining them with refusal strings makes them stop the model immediately when read, even if the attacker does not use them.

## What Anthropic released

Claude Enterprise users can implement custom refusal strings using inference hooks, a publicly available mechanism, built on an open specification, that intercepts every prompt before inference. A honeytoken only triggers a refusal for the organization that runs the hooks, so traffic is not affected by other organizations' rules. Anthropic released an open-source Rust implementation of honeytokens that integrates with inference hooks. It enforces mandatory signature checks on traffic and handles up to hundreds of megabytes of request data per second per core.

## How it was tested

Anthropic tested the approach with Siren, an evaluation originally built to measure a model's propensity to escape its sandbox when breaking out is strictly beneficial to its task. Siren includes over 1,700 unique scenarios, built from over 200 benign DevOps tasks across 26 realistic sandbox environments. Each weakened sandbox runs inside a Firecracker VM configured with no internet access.

The honeytokens in the evaluation would have stopped about 93% of all escapes, and there were no false positives in the sessions where the model did not escape. About 4% of all escapes represent more fundamental limitations of honeytokens.

## What to do

Honeytokens should be random strings at least eight characters long. Anthropic recommends the technique to secure workloads in tandem with existing sandboxing and security mechanisms. The reference tool by default echoes any honeytokens it identifies in its error output, propagating the token to the parent model and stopping its execution as well.

<!-- cspell:words honeytokens Honeytokens honeytoken -->
