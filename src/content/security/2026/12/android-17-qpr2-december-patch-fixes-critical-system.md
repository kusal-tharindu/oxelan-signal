---
title: Android 17 QPR2 December patch fixes critical System privilege bypass
date: 2026-12-02T18:41:47.272Z
format: news
summary: Google's December 2026 Android 17 QPR2 bulletin fixes CVE-2026-45530, a
  critical permission bypass in the System component, and other flaws.
description: Android 17 QPR2 devices with a 2026-12-01 security patch level or
  later are protected from CVE-2026-45530 and the other issues in the bulletin.
tags:
  - cve
  - security-updates
impact: critical
action: review
status: current
affects:
  - Android 17-qpr2
briefing:
  changed: Google published the Android 17 QPR2 security release notes on December
    1, 2026, including CVE-2026-45530, a critical elevation of privilege in the
    System component.
  why: The issue is a permission bypass caused by improper input validation in
    ParseManifest, and exploitation needs no user interaction and no additional
    execution privileges, though Google reports no active exploitation.
  action: Install the Android 17 QPR2 build with a security patch level of
    2026-12-01 or later; the CVE-2026-45530 fix carries bug reference
    A-512102686.
sources:
  - title: "NVD: CVE-2026-45530"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-45530
  - title: "NVD: CVE-2026-49928"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-49928
  - title: "NVD: CVE-2026-55259"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-55259
  - title: "NVD: CVE-2026-59024"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-59024
  - title: "NVD: CVE-2026-59027"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-59027
  - title: "NVD: CVE-2026-59039"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-59039
  - title: Android 17 QPR2 Security Release Notes  |  Android Open Source Project
    url: https://source.android.com/docs/security/bulletin/android-17-qpr2
---

Google published the Android 17 QPR2 security release notes on December 1, 2026, and the bulletin includes CVE-2026-45530, a critical elevation of privilege (EoP, gaining access rights an attacker should not have) in the System component. The weakness behind it is a permission bypass due to improper input validation in ParseManifest of apex_manifest.cpp.

## What is affected

The CVE record lists Android version 17-qpr2 as affected. Per that record, the flaw could lead to local escalation of privilege with no additional execution privileges needed, and exploitation does not require user interaction. The CVE carries a CVSS (Common Vulnerability Scoring System) v3.1 base score of 8.4, rated High, while Google's bulletin rates the issue Critical.

## Other fixes in the bulletin

The release notes list additional System and runtime issues. CVE-2026-49928 is a remote code execution (RCE) flaw in System rated High, an out-of-bounds write due to an integer overflow that could lead to remote (proximal/adjacent) code execution without user interaction, and it scores 8.8 on CVSS v3.1. CVE-2026-59024 is also RCE in System and is rated High by Google, but scores 9.8 Critical: it is an out-of-bounds write due to a logic error in impeg2d_dec_i_mb_params of impeg2d_i_pic.c. CVE-2026-59039 is a memory corruption issue due to a race condition in the IP Multimedia Subsystem that could lead to remote code execution, rated High at 8.1. The bulletin also lists CVE-2026-55259 (physical escalation of privilege, 6.8 Medium) and CVE-2026-59027 (information disclosure in the Android runtime, 5.3 Medium).

## Why it matters

Google states it has had no reports of active customer exploitation or abuse of these newly reported issues. A device that stays behind the December 2026 patch level keeps a permission bypass that needs no user interaction to exploit.

## What to do

Install the Android 17 QPR2 update: devices with a security patch level of 2026-12-01 or later are protected against these issues. The fixes are tracked by Android bug references: A-512102686 for CVE-2026-45530, A-503546329 for CVE-2026-49928, A-517378352 for CVE-2026-55259, A-514726345 for CVE-2026-59024, A-514743145 for CVE-2026-59027, and A-517375564 for CVE-2026-59039. Check the patch level on the device after updating and follow the vendor advisory for the build your hardware receives.

<!-- cspell:words impeg -->
