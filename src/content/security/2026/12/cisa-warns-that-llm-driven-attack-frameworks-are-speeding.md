---
title: CISA warns that LLM-driven attack frameworks are speeding up intrusions
date: 2026-12-01T11:49:27.510Z
format: news
summary: CISA published an alert on agentic offensive frameworks, saying it has
  responded to incidents across federal agencies, state and local governments
  and critical infrastructure.
description: CISA alert covers LLM-driven agentic offensive frameworks and
  recommends exposure limits, faster patching and incident response planning.
tags:
  - llm-security
  - incident-response
  - ai-agents
impact: high
action: review
status: current
briefing:
  changed: CISA published an alert on defending against malicious use of agentic
    offensive frameworks on November 30, 2026, naming ARTEX, Cairn, PentAGI,
    HexStrike and Cyber Strike AI as examples.
  why: CISA says it has observed and responded to incidents involving these
    frameworks across federal civilian agencies, state, local, tribal and
    territorial governments, and critical infrastructure; the alert frames them
    as a speed and scale problem rather than a new set of techniques.
  action: CISA recommends limiting internet-facing assets and adding compensating
    controls where exposure cannot be removed, applying security updates
    promptly with priority on the highest-risk vulnerabilities, and adopting
    phishing-resistant multifactor authentication.
sources:
  - title: Defending Against Malicious Use of Agentic Offensive Frameworks | CISA
    url: https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks
  - title: "BleepingComputer: CISA warns of hackers using AI tools to target federal
      agencies"
    url: https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/
---

CISA published an alert on defending against malicious use of agentic offensive frameworks (AOFs) on November 30, 2026. The alert describes AOFs as large language model (LLM)-driven offensive frameworks that use what it calls super intelligence (SI) agents to automate stages of offensive cyber activities. The Canadian Centre for Cyber Security contributed to the alert.

## What the alert covers

CISA names ARTEX, Cairn, PentAGI, HexStrike and Cyber Strike AI as examples of AOFs. As of November 2026, the agency said it had observed and responded to numerous incidents involving AOFs in the United States across Federal Civilian Executive Branch (FCEB) agencies, state, local, tribal and territorial (SLTT) governments, and critical infrastructure organizations.

## Why it matters in production

AOFs do not change the tactics, techniques and procedures (TTPs) threat actors use or the vulnerabilities they target; what they change is speed and scale. According to BleepingComputer, the FBI issued a November FLASH advisory warning that threat actors have been using the ARTEX AI-powered penetration testing framework in attacks worldwide. The report said the FBI stated that ARTEX reduces the time to chain attack techniques, with some intrusions progressing from initial targeting to privileged access in under three hours. The report also said the European Commission disclosed that attackers breached its EU Academy online learning hub using the ARTEX AI-assisted tool.

## What to do

CISA recommends limiting internet-facing assets and implementing compensating controls where it is not feasible to remove internet exposure. It also calls for effective patch management, with security updates applied promptly and priority given to the highest-risk vulnerabilities, and points to Binding Operational Directive 26-04 as a framework for prioritizing remediation. The alert recommends adopting phishing-resistant multifactor authentication (MFA) and eliminating legacy authentication methods. It asks defenders to centralize security and operational logs in a separate security information and event management (SIEM) platform that is monitored and protected from tampering. CISA also recommends monitoring for high-volume bursts of activity and disabled security tools consistent with AOF-enabled compromise. Organizations should create and rehearse incident response plans for AOF-enabled incidents.

<!-- cspell:words ARTEX FCEB SLTT SIEM -->
