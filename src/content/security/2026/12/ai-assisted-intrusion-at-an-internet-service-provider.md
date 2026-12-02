---
title: AI-assisted intrusion at an internet service provider reached subscriber
  records
date: 2026-12-02T23:45:33.900Z
format: news
summary: Microsoft investigated an intrusion at an internet service provider
  where rapid activity across Linux systems was consistent with AI-assisted
  orchestration; subscriber records were queried minutes later.
description: Microsoft describes an ISP intrusion with AI-assisted
  orchestration, a CyberStrikeAI console and subscriber-record queries.
tags:
  - incident-response
  - data-breach
impact: critical
action: review
status: current
affects:
  - Linux systems at an internet service provider
  - WebLogic in a government organization
briefing:
  changed: Microsoft investigated an intrusion at an internet service provider
    where rapid, adaptive activity across Linux systems was consistent with
    AI-assisted orchestration.
  why: The operation queried subscriber records minutes into the intrusion, moved
    to peer servers, and Microsoft assesses that AI capabilities assisted
    portions of the operation.
  action: Contain suspicious application-origin shell activity promptly, rotate
    exposed credentials and tokens, and review downstream databases, identity
    systems, and altered application state.
sources:
  - title: Threat actors use AI-assisted framework to target Linux systems |
      Microsoft Security Blog
    url: https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/
  - title: "BleepingComputer: AI pentest tool used to breach ISP’s Linux servers,
      steal customer data"
    url: https://www.bleepingcomputer.com/news/security/ai-pentest-tool-used-to-breach-isps-linux-servers-steal-customer-data/
---

Microsoft investigated an intrusion at an internet service provider where rapid, adaptive activity across Linux systems was consistent with AI-assisted orchestration. The operation queried subscriber records about seven minutes after the first recovered command, and within 13 minutes it uploaded PHP shells (server-side scripts used to run commands) to three peer servers.

## What happened

The queried records contained telephone numbers, account identifiers, names, addresses, connection locations, and network identifiers associated with subscriber equipment. Compromised hosts communicated with 2[.]26[.]80[.]51, whose web interface and associated domain, internet-money[.]xyz, was a CyberStrikeAI console. Within the past month, the operator replaced the CyberStrikeAI console on the same infrastructure with a modified version of ARTEX, rebranded as "Hounded".

The operation later configured an internal relay after direct outbound connections failed. It diagnosed a blocked connection and rerouted around it within minutes.

## Why it matters

Microsoft assesses that AI capabilities assisted portions of the operation, but the evidence does not establish complete autonomy or a continuous end-to-end command-and-control session. Microsoft observed seven additional intrusions sharing a common task-ID naming and shell command patterns along with high-tempo, iterative tradecraft. Microsoft could not link those intrusions to a known AI console, and no shared infrastructure has been identified. They are not confirmed CyberStrikeAI operations or one campaign.

According to BleepingComputer, the seven additional intrusions targeted a government organization, a telecommunications and payments provider, a national rail transport provider, a university, a hosting provider, a business school, and a retailer. The report adds that in the government intrusion the attacker gained command execution through WebLogic, then shifted to remote administration and authentication relaying in pursuit of access to identity infrastructure.

## What to do

Microsoft recommends containing suspicious application-origin shell activity promptly and rotating exposed credentials and tokens. It also recommends reviewing downstream databases, identity systems, and altered application state.

<!-- cspell:words pentest ARTEX rebranded tradecraft -->
