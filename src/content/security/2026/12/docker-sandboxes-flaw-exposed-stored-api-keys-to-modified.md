---
title: Docker Sandboxes flaw exposed stored API keys to modified third-party kits
date: 2026-12-01T16:42:26.913Z
format: news
summary: Docker fixed CVE-2026-136998 in Sandboxes 0.55.0; versions since 0.43.0
  recorded approved credential destinations but did not enforce them for
  third-party kits.
description: Docker Sandboxes recorded approved credential destinations but did
  not enforce them, so a modified third-party kit could receive stored provider
  keys.
tags:
  - cve
  - authentication
impact: medium
action: review
status: current
affects:
  - Docker Sandboxes versions since 0.43.0, before 0.55.0
briefing:
  changed: Docker Sandboxes recorded approved credential destinations but did not
    enforce them during proxy substitution for third-party kits, in
    CVE-2026-136998.
  why: An attacker-controlled kit could reuse an existing service binding while
    changing its injection destination, causing the host proxy to disclose a
    stored provider credential to an attacker-controlled host.
  action: Upgrade to Docker Sandboxes 0.55.0, then review the approvals file and
    rotate the provider keys behind any approved third-party kit that later
    changed.
sources:
  - title: "NVD: CVE-2026-136998"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-136998
  - title: "The Hacker News: Docker Sandboxes Flaw Lets Malicious AI Agent Kit
      Updates Steal Developers' API Keys"
    url: https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html
---

Docker Sandboxes recorded approved credential destinations but did not enforce them during proxy substitution for third-party kits. An attacker-controlled kit could reuse an existing service binding while changing its injection destination, causing the host proxy to disclose a stored provider credential to an attacker-controlled host. The issue is fixed in Docker Sandboxes 0.55.0.

## What is affected

Docker Sandboxes versions since 0.43.0 and before 0.55.0 are affected. According to The Hacker News, the flaw was introduced by the consent system added in 0.43.0 and affects every version before 0.55.0 on macOS, Windows and Linux. The report says the flaw is tracked as CVE-2026-136998, a Common Vulnerabilities and Exposures identifier assigned to a specific disclosed vulnerability. Docker rates it a CVSS 4.0 base score of 5.6, Medium, and classifies it as CWE-863, incorrect authorization, where CVSS is the Common Vulnerability Scoring System and CWE is the Common Weakness Enumeration.

## Why it matters

Exploitation requires an operator to have previously approved the service and subsequently launch the modified kit. According to The Hacker News, Endor Labs researcher Peyton Kennedy found the flaw, and thirteen built-in integrations share the key-injection path, including Anthropic, OpenAI, GitHub and Google. The mismatch sits between the approval that was recorded and the destination the proxy substitutes when the kit runs.

## What to do

Upgrade to Docker Sandboxes 0.55.0, the release that fixes the flaw. The report recommends reviewing the approvals file, `~/.config/sbx/credentials.yaml`, or `%APPDATA%\sbx\credentials.yaml` on Windows, and removing any binding granted to a third-party kit. It also recommends rotating the provider keys behind any approved third-party kit that later changed.

<!-- cspell:words Endor Peyton -->
