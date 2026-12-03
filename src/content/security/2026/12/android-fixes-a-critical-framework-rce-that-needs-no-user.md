---
title: Android fixes a critical Framework RCE that needs no user interaction
date: 2026-12-02T17:39:27.461Z
format: news
summary: CVE-2026-58868 is a heap buffer overflow in Android's Framework
  component that can lead to remote code execution without user interaction;
  security patch levels of 2026-11-05 or later fix it.
description: CVE-2026-58868 is a critical Android Framework RCE needing no user
  interaction; patch level 2026-11-05 addresses it.
tags:
  - cve
  - security-updates
impact: critical
action: review
status: current
affects:
  - Android 14, 15, 16, 16-qpr2 and 17
briefing:
  changed: Google's November 2026 Android Security Bulletin, published November 2,
    2026, includes CVE-2026-58868, an out-of-bounds write in onOutputReceived of
    FrameDecoder.cpp that can lead to remote code execution without user
    interaction.
  why: The issue is rated Critical in the Android Framework component and carries
    a CVSS 3.1 base score of 9.8; it affects Android 14, 15, 16, 16-qpr2 and 17.
  action: Update to a security patch level of 2026-11-05 or later, which addresses
    CVE-2026-58868 and the other issues in the November 2026 bulletin.
sources:
  - title: Android Security Bulletin—November 2026  |  Android Open Source Project
    url: https://source.android.com/docs/security/bulletin/2026/2026-11-01
  - title: "NVD: CVE-2026-58868"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-58868
  - title: "The Hacker News: Google Fixes Android Video Decoder and IMS Flaws That
      Could Allow RCE Without User Interaction"
    url: https://thehackernews.com/2026/12/google-fixes-android-video-decoder-and.html
---

Google published the Android Security Bulletin for November 2026 on November 2, 2026, and it lists CVE-2026-58868, an out-of-bounds write caused by a heap buffer overflow in `onOutputReceived` of `FrameDecoder.cpp`. The bulletin rates the flaw a Critical remote code execution (RCE) vulnerability in the Android Framework component.

## What is affected

The flaw affects Android versions 14, 15, 16, 16-qpr2 and 17. Exploiting it requires no additional execution privileges and no user interaction. It carries a CVSS (Common Vulnerability Scoring System) 3.1 base score of 9.8, in the CRITICAL band.

## Why it matters

No user interaction is needed for exploitation, so nothing in the attack path depends on a person opening a file or approving a prompt. The bulletin files the issue under the Android Framework component. According to The Hacker News, the November bulletin fixed 216 flaws, including CVE-2026-58868.

## What to do

Security patch levels of 2026-11-05 or later address CVE-2026-58868 and the other issues in the November 2026 bulletin. Confirm the patch level a build reports against the bulletin before treating the device as fixed.
