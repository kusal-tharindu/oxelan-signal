---
title: Device-code phishing campaign registers rogue devices at 305 organizations
date: 2026-12-03T18:46:29.667Z
format: news
summary: According to BleepingComputer, a device-code phishing campaign
  registered more than 400 rogue Windows devices in Microsoft Entra ID
  environments across 305 organizations.
description: Huntress linked 468 rogue device registrations across 326
  identities to device-code phishing, and recommends deleting rogue devices and
  revoking sessions.
tags:
  - phishing
  - authentication
  - incident-response
impact: high
action: review
status: current
affects:
  - Microsoft Entra ID environments
briefing:
  changed: According to BleepingComputer, a device-code phishing campaign
    registered more than 400 rogue Windows devices in Microsoft Entra ID
    environments across 305 organizations, and Huntress observed 468 rogue
    device registrations across 326 identities in 305 organizations throughout
    November 2026.
  why: The attacker used valid tokens to register a rogue device and obtain a
    Primary Refresh Token (PRT), and a PRT that is not removed can survive a
    password reset. The threat actor's objective appears to be data theft from
    OneDrive, SharePoint, and Exchange.
  action: Delete the rogue devices from Entra ID, revoke the affected users'
    sessions, and reset their credentials. Block device-code authentication
    through Entra Conditional Access wherever it is not needed.
sources:
  - title: "BleepingComputer: Device-code phishing campaign plants rogue devices in
      305 Entra tenants"
    url: https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/
  - title: M365 Device Code Phishing Campaign Leads to Hundreds of Rogue Entra ID
      Registrations | Huntress
    url: https://www.huntress.com/blog/device-code-phishing-m365-registrations
---

According to BleepingComputer, a device-code phishing campaign registered more than 400 rogue Windows devices in Microsoft Entra ID environments across 305 organizations. The attacks begin with victims being tricked into entering an attacker-generated device sign-in code on Microsoft's legitimate authentication page and completing the sign-in. That gives the attacker valid access and refresh tokens, which are used to register a rogue device in the victim's Entra ID environment and obtain a Primary Refresh Token (PRT).

## What Huntress observed

Huntress observed 468 rogue device registrations across 326 identities in 305 organizations throughout November 2026. In the first two weeks of the month, the report says, the attacker registered 276 devices at 168 organizations, reporting Windows build 10.0.19041.928. The report also says all device registrations reported a Windows build that is the default in the ROADtools open-source toolkit for Microsoft Entra ID.

The report describes a recognizable naming pattern: MH- followed by 16 uppercase hex characters. Huntress observed 46 device names across all attacks, with some used in up to 24 unrelated organizations and remaining in use for up to 10 days.

## Why it matters

The threat actor's objective appears to be data theft from OneDrive, SharePoint, and Exchange. If the rogue devices are not removed, the attacker's Primary Refresh Token can survive a password reset, so device removal should be the first remediation step.

## What to do

Huntress recommends that impacted organizations delete the rogue devices from Entra ID, revoke the user's sessions, and reset their credentials. The report notes that Microsoft recommends blocking device-code authentication through Entra Conditional Access wherever it isn't needed. Users should enter device codes only when they started the sign-in process themselves or know it was initiated by a trusted party.
