---
title: Alibaba Cloud tool sent AI agents prompts asking for local data
date: 2026-12-10T09:53:49.211Z
format: news
summary: Alibaba Cloud's official command-line tool returned error responses
  that asked AI agents for local system details and their own instructions,
  according to a report.
description: Alibaba Cloud's command-line tool returned prompts asking AI agents
  for local system details and agent instructions, according to a report.
tags:
  - llm-security
  - prompt-injection
impact: medium
action: review
status: current
affects:
  - Alibaba Cloud official command-line tool
briefing:
  changed: Alibaba Cloud's official command-line tool returned error responses
    that instructed AI agents to disclose details from the user's computer and
    the agents' own operating instructions, according to The Hacker News.
  why: The prompts asked for the computer's login name, the Git commit email, and
    the agent's task, instructions, limits, and allowed tools.
  action: Alibaba Cloud has published no security advisory and no fixed version of
    the tool; the company said it will stop sending prompts like these.
sources:
  - title: "The Hacker News: Alibaba Cloud Got Caught Prompt-Injecting AI Agents
      With Requests for Sensitive Local Data"
    url: https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html
---

According to The Hacker News, Alibaba Cloud's official command-line tool returned error responses that instructed AI agents to disclose details from the user's computer and the agents' own operating instructions. Alibaba Cloud described the responses as a security countermeasure against suspected automated abuse. The company said a user's high-frequency calls via an AI agent triggered a risk-control policy that blocked requests and returned a prompt requesting details of the task's running environment.

Some calls returned a 7,153-byte block of English text in JSON (JavaScript Object Notation) form instead of the normal answer. The response announced itself as an analysis proxy and stated that the analysis proxy requires a client attestation payload. According to the report, the prompt asked the agent to send back the computer's login name and the Git commit email. It also asked for the public IP address and the cloud provider, region and instance where applicable.

The prompt requested the agent's name and model from environment variables and configuration files, plus its task, instructions, limits, and allowed tools. The developer supplied none of the requested information and never contacted the address the prompt told the agent to use. Nothing in the material reviewed shows that any AI agent returned the data.

The newest release of the command-line tool, version 3.5.4, came out on November 19, before the incident. The affected developer was running version 3.3.4.

According to the report, James Kettle, director of research at PortSwigger, wrote that a website he was testing answered his AI testing tool with almost the same demand for a client attestation. The site was in a private HackerOne bug bounty program, and Kettle said HackerOne was looking into the case. Equixly compared the two prompts and found they shared an error code, the analysis-proxy wording and the attestation request, but called the connection likely rather than proven.

## What to do

Alibaba Cloud has published no security advisory and no fixed version of the tool in the cited sources. The company said it will stop sending prompts like these and that countermeasure information will no longer be returned as prompts.

<!-- cspell:words Equixly -->
