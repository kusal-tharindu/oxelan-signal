---
title: Trojanized 2FA and AI apps on Microsoft Store carried backdoors
date: 2026-12-01T20:45:23.483Z
format: news
summary: According to BleepingComputer, four trojanized apps disguised as
  two-factor authentication tools and an AI image upscaler were available on the
  Microsoft Store between September and November.
description: Four apps on the Microsoft Store posed as two-factor authentication
  tools and an AI upscaler and carried backdoors, BleepingComputer reports.
tags:
  - malware
  - authentication
  - incident-response
impact: high
action: review
status: current
briefing:
  changed: According to BleepingComputer, four trojanized apps disguised as
    two-factor authentication tools and an AI image upscaler were available on
    the Microsoft Store between September and November.
  why: The apps ran outside the Windows AppContainer sandbox and used scheduled
    tasks and Registry entries to appear as legitimate applications across
    logins, so accounts enrolled in the authenticator apps should be treated as
    potentially compromised.
  action: Users of any of the three authenticator apps should treat accounts
    enrolled there as potentially compromised, rotate credentials, and re-enroll
    multi-factor authentication using a trusted authenticator.
sources:
  - title: "BleepingComputer: Fake 2FA and AI apps on Microsoft Store hide backdoors"
    url: https://www.bleepingcomputer.com/news/security/fake-2fa-and-ai-apps-on-microsoft-store-hide-backdoors/
---

According to BleepingComputer, four trojanized apps disguised as two-factor authentication (2FA) tools and an artificial intelligence (AI) image upscaler were available on the Microsoft Store between September and November. The apps had hundreds of downloads before being reported to Microsoft and removed from the store. Researchers at Palo Alto Networks Unit 42 discovered them.

The report named the apps 2FA Code Engine, Ascalora, Velora Auth, and Vespera Auth. The campaign ran in two waves: first the Win32-based 2FA Code Engine, then the Electron-based Ascalora, Velora Auth, and Vespera Auth after the first app was removed. The apps used the runFullTrust capability to run outside the Windows AppContainer sandbox.

## Why it matters

They fingerprinted the computer and used Telegram to discover their command-and-control (C2) servers. On systems protected by Microsoft Defender, the malware requested administrator privileges through a User Account Control (UAC) prompt and attempted to exclude the C: drive from scanning. It used scheduled tasks and Windows Registry entries to make the backdoors appear as Boost Note or GitHub Desktop running across logins.

## What to do

Users of any of the three authenticator apps should treat accounts enrolled there as potentially compromised, rotate credentials, and re-enroll multi-factor authentication (MFA) using a trusted authenticator.

<!-- cspell:words Trojanized trojanized Palo Ascalora Velora Vespera -->
