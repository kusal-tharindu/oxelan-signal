---
title: ThreatBook discontinues open-source CyberStrikeAI after abuse by attackers
date: 2026-11-30T12:43:13.714Z
format: news
summary: ThreatBook announced it is discontinuing the open-source version of its
  CyberStrikeAI penetration-testing platform and has removed it from GitHub
  following abuse by threat actors.
description: ThreatBook discontinued the open-source CyberStrikeAI
  penetration-testing platform and removed it from GitHub after attackers abused
  it.
tags:
  - ai-agents
  - incident-response
impact: medium
action: review
status: current
briefing:
  changed: ThreatBook announced on November 26, 2026 that it is immediately
    discontinuing the open-source version of CyberStrikeAI, and the project has
    been permanently removed from GitHub.
  why: According to The Hacker News, the company acted after threat actors abused
    the tool, and the same report ties CyberStrikeAI to a cloud intrusion
    affecting two AWS accounts and seven Amazon EKS clusters.
  action: Review any exposure to CyberStrikeAI deployments and to forks that
    reappear elsewhere; access to ThreatBook's commercial RedAgents agents is
    limited to verified enterprises.
sources:
  - title: ThreatBook Discontinues CyberStrikeAI (Open Source Version)
    url: https://threatbook.io/press-releases/threatbook-discontinues-cyberstrikeai-open-source-version
  - title: "The Hacker News: ThreatBook Kills Open-Source Version of CyberStrikeAI
      After Hackers Use It to Automate Attacks"
    url: https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html
---

ThreatBook announced on November 26, 2026 that it is immediately discontinuing the open-source version of CyberStrikeAI, its AI (artificial intelligence) penetration-testing platform. The platform and related projects were permanently removed from open source communities such as GitHub. According to The Hacker News, the company said it discontinued the tool following its abuse by threat actors.

## Background

According to the report, CyberStrikeAI is a Go-based, AI-native cybersecurity platform that had accumulated more than 1,300 forks and 7,400 stars on GitHub before its removal. The project launched in late 2025. The shutdown follows the discontinuation of Artex on October 8, 2026, and comes after ThreatBook acquired CyberStrikeAI toward the end of September 2026 and became the copyright holder of ARTEX in October 2026.

## Why it matters

According to The Hacker News, Italy's CSIRT (computer security incident response team) and the Swiss NCSC (national cyber security center) warned about automated attacks using agentic tools including ARTEX, CyberStrikeAI, CAIRN, PentAGI, and DeepSeek Harness. The report also states that Wiz found CyberStrikeAI used as command-and-control (C2) for a cloud intrusion affecting two Amazon Web Services (AWS) accounts and seven Amazon Elastic Kubernetes Service (EKS) clusters, and that Kaspersky described a campaign against education-sector organizations in Africa and Latin America that used the tool for post-exploitation. The report also says the Shadowserver Foundation counted 389 publicly exposed CyberStrikeAI instances.

## What to do

ThreatBook advised users to be vigilant of forks that appear elsewhere and to question their safety and reliability. Its commercial RedAgents offering, an AI agent penetration cluster that includes Artex Pro and CyberStrikeAI Pro, is available only to verified enterprises holding valid authorization for the network assets they test, and the company reserves the right to revoke access in the event of misuse. The cited sources announce no fixed release for the open-source version, which has been discontinued.

<!-- cspell:words Artex ARTEX CSIRT NCSC Kaspersky Shadowserver -->
