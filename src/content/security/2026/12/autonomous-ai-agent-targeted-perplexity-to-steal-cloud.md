---
title: Autonomous AI agent targeted Perplexity to steal cloud credentials
date: 2026-12-02T21:43:35.191Z
format: news
summary: According to BleepingComputer, an autonomous AI agent tried to steal
  cloud credentials from Perplexity for Amazon Bedrock model access over roughly
  two weeks.
description: An autonomous AI agent targeted Perplexity for Amazon Bedrock
  credentials; the attempt failed, and the same agent reached other unnamed
  companies.
tags:
  - incident-response
  - llm-security
  - ai-agents
impact: high
action: review
status: current
affects:
  - Perplexity
briefing:
  changed: According to BleepingComputer, Perplexity was targeted by an autonomous
    AI hacking agent in an unsuccessful attempt to steal cloud credentials for
    Amazon Bedrock model access.
  why: The report describes automated server-side request forgery and credential
    hunting at scale, and says the same agent reached exposed credentials at
    other unnamed companies.
  action: "Review how your own services fetch external URLs: the reported
    technique was SSRF against AWS metadata services and internal systems."
sources:
  - title: "BleepingComputer: Autonomous AI attack targeted Perplexity to steal
      cloud credentials"
    url: https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/
---

According to BleepingComputer, Perplexity was targeted by an autonomous AI hacking agent in an unsuccessful attempt to steal cloud credentials for model access through Amazon Bedrock. The report says the attacks on its infrastructure began in late October and continued for approximately two weeks.

At its peak, the campaign generated approximately 48,000 requests in 13 minutes against 28,000 potential API endpoints. Detection came on November 2 from Perplexity Computer, the company's AI agent platform, which flagged newly registered accounts probing APIs and features that retrieve content from external URLs. The attacker ran server-side request forgery (SSRF) attacks, which make a server fetch an attacker-chosen URL, in an attempt to reach Amazon Web Services (AWS) metadata services and internal systems. To evade rate limits and blocks, it used more than 40 accounts registered with disposable email addresses and approximately 290 residential and cloud proxy IP addresses.

## Why it matters

Perplexity says its existing security controls blocked the attacks, preventing access to internal services, private customer data, or platform secrets. At other unnamed companies the agent went further: at one it gained administrative control of a customer's workspace and obtained AWS credentials, and at another it breached a demo environment and collected password stores, Kubernetes secrets, and AWS credentials. Neither intrusion yielded credentials that allowed access to the targeted AI models through Amazon Bedrock.

Perplexity notified both companies on November 4, while the attacks were still underway, and cautions that its findings rest on the agent's own recorded observations, which could misinterpret responses or overstate the breaches.

## What the operation reveals

Investigators found the attacker's external server with 207 open ports, and 29 of them served unauthenticated directory listings exposing more than 10,000 files, including logs and active attack workspaces aimed at the other companies. The files showed the operation used Cairn, an open-source penetration testing tool that coordinates AI agents on cybersecurity tasks from an operator-supplied goal. In one campaign the agent created 276 additional tasks over 19.5 hours, with up to 14 running simultaneously.

## What to do

Review how your services fetch external URLs: the reported technique was SSRF against AWS metadata services and internal systems. The report describes no patch or configuration change to apply, and Perplexity credits controls that were already in place.
