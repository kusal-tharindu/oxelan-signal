---
title: Veeam Service Provider Console flaws are under active exploitation
date: 2026-12-10T11:52:52.277Z
format: news
summary: Canada's cyber security center warned that two patched Veeam Service
  Provider Console flaws are under active exploitation, and Veeam shipped the
  fixes in 9.3.0.35057.
description: Canada's cyber center warned two patched Veeam Service Provider
  Console flaws are being exploited; Veeam fixed them in 9.3.0.35057.
tags:
  - incident-response
  - security-updates
action: review
status: current
affects:
  - Veeam Service Provider Console 9.2.1.33875 and all earlier version 9 builds
briefing:
  changed: According to The Hacker News, the Canadian Centre for Cyber Security
    warned that two patched Veeam Service Provider Console flaws are under
    active exploitation.
  why: Veeam Service Provider Console 9.2.1.33875 and all earlier version 9 builds
    are affected, and the fixes shipped in version 9.3.0.35057.
  action: Upgrade to Veeam Service Provider Console 9.3.0.35057, which carries the
    fixes, and follow the vendor advisory for the deployment steps.
sources:
  - title: "KB4893: Vulnerabilities Resolved in Veeam Service Provider Console 9.3"
    url: https://www.veeam.com/kb4893
  - title: "The Hacker News: Hackers Exploit 10 Veeam and OpenEMR Vulnerabilities in
      Active Cyberattacks"
    url: https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html
---

According to The Hacker News, the Canadian Centre for Cyber Security warned that two patched Veeam Service Provider Console flaws are under active exploitation. The report said Veeam patched the two Service Provider Console vulnerabilities in August 2026 in version 9.3.0.35057.

## What is affected

Veeam Service Provider Console 9.2.1.33875 and all earlier version 9 builds are affected by the vulnerabilities in the Veeam advisory. The fixed release is version 9.3.0.35057, which Veeam shipped in August 2026.

## Why it matters

A flaw that is patched and already being exploited leaves the decision with the operators who have not applied the update. The warning came from a national cyber security center, which places these flaws among the issues treated as actively attacked rather than theoretical. The advisory scope is version-specific, so the exposure depends on which build is running in your environment.

## What to do

Upgrade Veeam Service Provider Console to 9.3.0.35057, the version that carries the fixes. Installations on 9.2.1.33875 and all earlier version 9 builds are in scope for this update. Follow the vendor advisory for the deployment steps and for any guidance specific to your environment.

<!-- cspell:words Veeam -->
