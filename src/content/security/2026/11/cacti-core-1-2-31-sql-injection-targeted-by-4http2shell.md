---
title: Cacti Core 1.2.31 SQL injection targeted by 4HTTP2SHELL
date: 2026-11-30T18:43:58.153Z
format: news
summary: SecurityWeek reports that exploitation attempts are targeting a
  high-severity SQL injection in Cacti Core 1.2.31, and patches are available.
description: Cacti Core 1.2.31 has a high-severity SQL injection. Exploitation
  attempts began after PoC code appeared; patches are available.
tags:
  - cve
  - incident-response
  - authentication
impact: high
action: patch-now
status: current
affects:
  - Cacti Core 1.2.31
briefing:
  changed: Cacti Core 1.2.31 carries a high-severity SQL injection, and
    exploitation attempts targeting 4HTTP2SHELL began on November 27.
  why: The exploit was tested on Cacti Core 1.2.31 with the guest account enabled
    and allows unauthenticated OS command execution.
  action: Apply patches for the 1.2.31, 1.2.x, and develop branches, which are to
    be included in version 1.2.32, and disable the guest account.
sources:
  - title: "SecurityWeek: ‘4HTTP2SHELL’ Cacti Vulnerability Exploited in Attacks"
    url: https://www.securityweek.com/4http2shell-cacti-vulnerability-exploited-in-attacks/
---

According to SecurityWeek, Cacti Core 1.2.31 is vulnerable to a high-severity SQL injection (structured query language injection, a database-query flaw) that could allow an authenticated attacker with "Normal User" permissions to gain administrator rights and arbitrary operating system (OS) command execution. The report says no CVE (Common Vulnerabilities and Exposures) identifier has been assigned to the flaw. Cacti is an open source network monitoring and graphing tool built on RRDtool (round-robin database tool).

## What changed

The exploit, initially called 4HTTP2ROOT and later renamed 4HTTP2SHELL, allows an unauthenticated attacker to execute OS commands on the Cacti server. It involves four HTTP (Hypertext Transfer Protocol) requests that turn the SQL injection into a shell.

DevOps engineer Amdadul Bari privately reported the security defect on November 19. On November 26, another researcher published proof-of-concept (PoC) exploit code chaining the vulnerability with "guest" access and real-time graph handling. The first in-the-wild exploitation attempts targeting 4HTTP2SHELL occurred on November 27.

## Why it matters

The report says Previdian observed nearly 1,800 attempts. The exploit was tested on Cacti Core 1.2.31 with the guest account enabled, and Cacti has had that account disabled by default since version 0.8.7.

## What to do

The report says the maintainers released patches for the 1.2.31, 1.2.x, and "develop" branches, to be included in version 1.2.32. Apply those patches for your branch and move to 1.2.32 once it is released. Disable the guest account in Cacti deployments and restrict the platform to trusted networks. Review unexpected changes to user settings and enforce least privilege policies.

<!-- cspell:words Dtool Amdadul Previdian -->
