---
title: Microsoft releases patches for ReLeak flaws in 365 Copilot
date: 2026-12-03T22:43:58.496Z
format: news
summary: Microsoft 365 Copilot's Business Chat carries CVE-2026-78501, rated
  HIGH at 8.6; according to BleepingComputer, Microsoft patches address the
  ReLeak attack paths.
description: CVE-2026-78501 in Microsoft 365 Copilot Business Chat scores 8.6
  HIGH; Microsoft patches address ReLeak zero-click data-theft paths.
tags:
  - cve
  - llm-security
  - prompt-injection
impact: high
action: patch-now
status: current
affects:
  - Microsoft 365 Copilot
  - Microsoft 365 Copilot's Business Chat
briefing:
  changed: Microsoft 365 Copilot's Business Chat carries CVE-2026-78501, a command
    injection flaw with a CVSS v3.1 base score of 8.6; according to
    BleepingComputer, Microsoft released patches on September 17, November 11,
    and November 15 for all three ReLeak attack paths.
  why: According to BleepingComputer, the ReLeak attacks bypass prompt injection
    protections and could let an attacker extract confidential information from
    internal emails without any interaction from the target.
  action: Apply the Microsoft patches that BleepingComputer reports were released
    on September 17, November 11, and November 15 for all three ReLeak attack
    paths.
sources:
  - title: "NVD: CVE-2026-78501"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-78501
  - title: "BleepingComputer: Zero-Click attacks in Microsoft 365 Copilot enabled
      data theft"
    url: https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/
---

Microsoft 365 Copilot's Business Chat contains CVE-2026-78501, a Common Vulnerabilities and Exposures (CVE) identifier for a command injection vulnerability that allows an unauthorized attacker to disclose information over a network. The CVE record was published on September 17, 2026. Its CVSS (Common Vulnerability Scoring System) v3.1 base score is 8.6, rated HIGH. According to BleepingComputer, ReLeak is a set of three zero-click attacks that bypass prompt injection protections in Microsoft 365 Copilot and could let an attacker extract confidential information from internal emails without any interaction from the target.

## What is affected

The affected product is Microsoft 365 Copilot, and the CVE names its Business Chat component.

## Why it matters in production

The production risk is disclosure of confidential internal email content. The attack path is zero-click, so a target does not need to click a link or approve an action.

## What to do

Apply the Microsoft patches released on September 17, November 11, and November 15, which the report says address all three ReLeak attack paths.

## Disclosure and exploitation status

According to BleepingComputer, Cato AI Labs reported all three ReLeak findings to Microsoft between July 29 and August 20. Cato AI Labs stated it is unaware of any exploitation of the ReLeak flaws in the wild, according to the report.
