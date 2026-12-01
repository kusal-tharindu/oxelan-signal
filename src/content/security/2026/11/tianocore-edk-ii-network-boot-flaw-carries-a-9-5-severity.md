---
title: TianoCore EDK II network-boot flaw carries a 9.5 severity score
date: 2026-11-30T16:46:57.219Z
format: news
summary: CVE-2026-97631 is a critical remote code execution flaw in the
  TianoCore EDK II network-boot driver, and TianoCore has merged a fix into the
  reference code.
description: CVE-2026-97631 is a critical remote code execution flaw in
  TianoCore EDK II network boot; a fix is merged into the reference code.
tags:
  - cve
  - security-updates
impact: critical
action: review
status: current
affects:
  - TianoCore EDK2 NetworkPkg up to and including edk2-stable202608
briefing:
  changed: TianoCore merged a fix for CVE-2026-97631 into the EDK II reference
    code on October 15; the vulnerable code dates back to April 2008 and was
    present in every EDK II release until the patch was merged.
  why: The flaw is a remote code execution issue with a Common Vulnerability
    Scoring System (CVSS) 4.0 base score of 9.5 and affects NetworkPkg versions
    up to and including edk2-stable202608; Anthropic coordinated with TianoCore
    and vendors including AMI, Insyde, AMD, Intel, Dell, and Supermicro on the
    fix.
  action: Follow the TianoCore advisory published a week after the fix and upgrade
    to fixed firmware when it is available; systems that boot exclusively from
    local disk remain unaffected.
sources:
  - title: "NVD: CVE-2026-97631"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-97631
  - title: Finding and fixing an 18-year-old vulnerability in server firmware
    url: https://www.anthropic.com/research/server-firmware-vulnerability
---

The Common Vulnerabilities and Exposures (CVE) entry CVE-2026-97631 describes a remote code execution flaw in the EDK II network-boot driver that Anthropic and Google discovered independently at around the same time. The record was published on 2026-10-22 and carries a Common Vulnerability Scoring System (CVSS) 4.0 base score of 9.5.

## What is affected

CVE-2026-97631 affects TianoCore EDK2 NetworkPkg versions up to and including edk2-stable202608. The CVE record associates the flaw with Common Weakness Enumeration (CWE) identifiers CWE-120, CWE-131, and CWE-787. The vulnerable code was present in every EDK II release until the patch was merged. Systems that boot exclusively from local disk remain unaffected.

## Why it matters

A 9.5 CVSS 4.0 score and remote code execution in the network-boot driver make this a critical firmware issue. TianoCore rates the flaw 9.5 out of 10 under CVSS 4.0. Anthropic coordinated with TianoCore and vendors including AMI, Insyde, AMD, Intel, Dell, and Supermicro on the fix.

## What to do

The cited sources do not name a fixed EDK II release version; TianoCore merged a fix into the reference code on October 15. Follow the TianoCore advisory published a week after the fix and upgrade to the fixed firmware when it is available.

<!-- cspell:words Tiano Insyde Supermicro -->
