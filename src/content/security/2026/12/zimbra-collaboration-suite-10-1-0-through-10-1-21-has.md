---
title: Zimbra Collaboration Suite 10.1.0 through 10.1.21 has authorization and
  cross-site scripting flaws
date: 2026-12-10T08:52:54.068Z
format: news
summary: Zimbra Collaboration Suite 10.1.0 through 10.1.21 is affected by an
  authorization flaw and a stored cross-site scripting (XSS) flaw; The Hacker
  News reports that loginAs access survives password changes.
description: Zimbra Collaboration Suite 10.1.0 through 10.1.21 is affected by
  CVE-2026-137843 and CVE-2026-93648.
tags:
  - cve
  - authentication
impact: critical
action: review
status: current
affects:
  - Zimbra Collaboration Suite 10.1.0 through 10.1.21
briefing:
  changed: CVE-2026-137843 is an authorization flaw in the legacy
    GrantPermissionRequest handler, and CVE-2026-93648 is a stored XSS flaw in
    the Classic Web Client; both affect ZCS 10.1.0 through 10.1.21.
  why: The authorization flaw lets a caller with authority over a mailbox grant
    another local account the loginAs right, and according to The Hacker News,
    that access survives password changes and session revocation.
  action: According to The Hacker News, administrators should review each
    mailbox's access control list for loginAs grants and remove any not
    deliberately assigned.
sources:
  - title: "NVD: CVE-2026-137843"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-137843
  - title: "NVD: CVE-2026-93648"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-93648
  - title: "The Hacker News: New Unpatched Zimbra Flaw Lets Hackers Keep Mailbox
      Access Even After Password Resets"
    url: https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html
---

Zimbra Collaboration Suite (ZCS) 10.1.0 through 10.1.21 is affected by CVE-2026-137843, an authorization vulnerability in the legacy GrantPermissionRequest handler. The same range is affected by CVE-2026-93648, a stored cross-site scripting (XSS) flaw in the Classic Web Client. The authorization flaw carries a CVSS (Common Vulnerability Scoring System) 3.1 base score of 8.1 (High), and the Common Weakness Enumeration (CWE) classifies it as CWE-863. The XSS flaw carries a CVSS 3.1 base score of 9.3 (Critical), and the CWE classifies it as CWE-79.

## Why it matters

The authorization flaw allows a caller with authority over a mailbox to grant another local account the loginAs right, giving persistent mailbox access. According to The Hacker News, CVE-2026-93648 fires when a recipient with Group Calendar enabled opens an invitation and selects Propose New Time. The report says the loginAs grant survives password changes and session revocation. No attacks using the new Zimbra vulnerabilities have been reported so far, the report says.

## Timeline and exposure

CVE-2026-137843 and CVE-2026-93648 were published on December 3, 2026. The report says Zimbra blocked the main loginAs grant path in the 10.1.20 release on July 20, and fixed three of the four XSS flaws in the 10.1.21 release on September 24. The report says five of the nine vulnerabilities have no public fix listed, and proof-of-concept code for all nine findings is public in the researchers' GitHub tracker.

## What to do

The report says Zimbra released version 10.1.22, which covers five flaws in the bundled NGINX proxy and none of the outstanding findings. The report says administrators should review each mailbox's access control list for loginAs grants and remove any not deliberately assigned.
