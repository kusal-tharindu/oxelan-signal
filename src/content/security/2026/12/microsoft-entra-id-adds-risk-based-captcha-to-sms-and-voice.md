---
title: Microsoft Entra ID adds risk-based CAPTCHA to SMS and voice MFA sign-ins
date: 2026-12-01T12:44:20.085Z
format: news
summary: According to BleepingComputer, Microsoft Entra ID will require a
  risk-based CAPTCHA before SMS or voice MFA codes from mid-November 2026, and
  administrators must allow the verification endpoints.
description: Microsoft Entra ID adds risk-based CAPTCHA before SMS and voice MFA
  codes from mid-November 2026. Administrators must allow the verification
  endpoints.
tags:
  - authentication
  - security-updates
impact: info
action: review
status: current
affects:
  - Microsoft Entra ID tenants using SMS or voice multi-factor authentication
  - Microsoft Entra ID workforce tenant authentication scenarios
briefing:
  changed: Microsoft Entra ID will add risk-based CAPTCHA checks for SMS and voice
    MFA starting in mid-November 2026.
  why: A sign-in flagged as potential automated fraud now depends on the user's
    device reaching the arkoselabs.com verification endpoints, and SMS and voice
    authentication are due to be retired in February 2027.
  action: Allow outbound HTTPS on TCP port 443 from user devices to the
    arkoselabs.com endpoints, and plan the move off SMS and voice before the
    February 2027 retirement.
sources:
  - title: "BleepingComputer: Microsoft rolls out Entra ID MFA checks to block
      automated fraud"
    url: https://www.bleepingcomputer.com/news/microsoft/microsoft-entra-id-gets-mfa-anti-bot-checks-to-block-automated-fraud/
---

According to BleepingComputer, Microsoft Entra ID will require a risk-based CAPTCHA (a challenge meant to separate people from automated scripts) before it delivers SMS (text message) or voice multi-factor authentication (MFA, a second sign-in check) codes, starting in mid-November 2026.

## What is affected

For users who authenticate with SMS or voice, the check may appear before Microsoft sends a code or places a verification call. The challenge fires only for MFA attempts flagged as potential automated fraud, according to the report. Administrators must allow outbound HTTPS traffic on TCP port 443 from user devices to the required arkoselabs.com endpoints for the challenge to complete.

## Why it matters in production

Teams that restrict outbound traffic must open the verification endpoints before the rollout, because the challenge appears only for users the service flags. The change also lands in the middle of a longer move away from phone-based factors: Microsoft retired SMS first-factor sign-in for Entra ID Free tenants in August, made passkeys the default authentication experience for the Entra ID enterprise identity service in September, and plans to retire SMS and voice authentication in February 2027. That retirement applies only to Microsoft Entra ID workforce tenant authentication scenarios, not to Azure AD B2C (business-to-consumer) or Microsoft Entra External ID customer identity scenarios.

## What to do

- Add the arkoselabs.com endpoints to egress allowlists for outbound HTTPS on TCP port 443.
- Treat the February 2027 retirement as a deadline for moving your sign-in methods off SMS and voice.
- Note that passkeys are now the default authentication experience for the Entra ID enterprise identity service.
- Confirm which of your sign-ins run in workforce tenant authentication scenarios; the retirement does not cover Azure AD B2C or Microsoft Entra External ID customer identity scenarios.

<!-- cspell:words arkoselabs -->
