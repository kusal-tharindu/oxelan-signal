---
title: JetBrains TeamCity authentication bypass allowed build agent takeover
date: 2026-12-03T07:39:47.901Z
format: news
summary: CVE-2026-136858 is a critical authentication bypass during TeamCity
  agent registration that allowed takeover of authorized build agents.
description: "CVE-2026-136858: a critical authentication bypass in JetBrains
  TeamCity agent registration. Patched versions are available."
tags:
  - cve
  - ci-cd
impact: critical
action: review
status: current
affects:
  - JetBrains TeamCity before 2026.3, 2026.2.3, 2026.1.7
  - JetBrains TeamCity On-Premises, all versions
briefing:
  changed: CVE-2026-136858 is an authentication bypass in JetBrains TeamCity
    during agent registration, affecting versions before 2026.3, 2026.2.3, and
    2026.1.7.
  why: Exploitation could let an unauthenticated attacker who can reach a TeamCity
    server over HTTP(S) impersonate an existing authorized build agent.
  action: Upgrade to TeamCity 2026.3.
sources:
  - title: "NVD: CVE-2026-136858"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-136858
  - title: "The Hacker News: Critical JetBrains TeamCity Flaw Lets Attackers Hijack
      Build Agents Without Authentication"
    url: https://thehackernews.com/2026/12/critical-jetbrains-teamcity-flaw-lets.html
---

## What changed

CVE-2026-136858 is an authentication bypass in JetBrains TeamCity that occurred during agent registration and allowed takeover of authorized build agents. The vulnerability record assigns it a CVSS (Common Vulnerability Scoring System) base score of 9.1, rated critical, and classifies it as CWE-639 (Common Weakness Enumeration).

## What is affected

TeamCity versions before 2026.3, 2026.2.3, and 2026.1.7 are affected. According to The Hacker News, all TeamCity On-Premises versions are vulnerable, and JetBrains disclosed the flaw on Wednesday, December 2, 2026. The report also credits security researcher Jiawei Guo with responsibly disclosing the issue on November 24, 2026.

## Why it matters

According to The Hacker News, exploitation could let an unauthenticated attacker who can reach a TeamCity server over HTTP(S) impersonate an existing authorized build agent. JetBrains said there is no evidence of active exploitation of the flaw, the report adds.

## What to do

The report says the flaw is patched in versions 2026.1.7, 2026.2.3, and 2026.3; upgrading to 2026.3 is the recommended fix. Administrators who cannot apply the update without restarting the TeamCity server can use the security patch plugin the vendor made available. The report says JetBrains advises configuring the reverse proxy to allow requests to /app/agents and its subpaths only from IP addresses where legitimate build agents are expected to originate. TeamCity Cloud users need take no action, according to the report.

<!-- cspell:words Jiawei subpaths -->
