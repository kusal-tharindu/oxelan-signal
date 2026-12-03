---
title: macOS Tahoe 26.6 fixes a race condition that could give an app root
date: 2026-12-02T23:42:35.329Z
format: news
summary: Apple fixed CVE-2026-43783, a race condition in macOS that may let a
  malicious app gain root privileges, in macOS Tahoe 26.6.
description: CVE-2026-43783 is a race condition in macOS before 26.6 that may
  let an app gain root privileges; Apple fixed it in macOS Tahoe 26.6.
tags:
  - cve
  - security-updates
impact: high
action: review
status: current
affects:
  - macOS before 26.6
briefing:
  changed: Apple addressed CVE-2026-43783, a race condition in macOS, with
    improved locking, and the fix ships in macOS Tahoe 26.6.
  why: "The recorded impact is privilege escalation: an app may be able to gain
    root privileges on macOS Tahoe."
  action: Update to macOS Tahoe 26.6.
sources:
  - title: About the security content of macOS Tahoe 26.6 - Apple Support
    url: https://support.apple.com/en-us/128067
  - title: "NVD: CVE-2026-43783"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-43783
---

A race condition in macOS may allow a malicious app to gain root privileges, and Apple addressed it with improved locking. The flaw is tracked as CVE-2026-43783, an identifier in the Common Vulnerabilities and Exposures (CVE) catalog. The weakness is classified as CWE-362, the category for race conditions, in which the result depends on the timing of concurrent operations.

CVE-2026-43783 has a CVSS (Common Vulnerability Scoring System) v3.1 base score of 7.8, rated high. The record was published on 2026-09-14.

## What is affected

macOS versions before 26.6 are affected by CVE-2026-43783. Apple fixed the issue in macOS Tahoe 26.6.

## Why it matters

Apple's advisory records the impact as an app possibly gaining root privileges. That is a privilege-escalation outcome: code running as a normal user may end up with the highest level of access on the system.

## What to do

Update to macOS Tahoe 26.6. Apple released that security update on July 27, 2026. Treat hosts still on a version before 26.6 as affected until they are updated.
