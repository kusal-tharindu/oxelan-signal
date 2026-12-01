---
title: New Protopterus Windows spyware targets families of jailed Azerbaijani
  dissidents
date: 2026-12-01T11:47:12.851Z
format: news
summary: Access Now, the Citizen Lab, and Qurium documented Protopterus, Windows
  spyware sent by spear-phishing to spouses of imprisoned Azerbaijani dissidents
  and to a think tank in 2025 and 2026.
description: New Windows spyware called Protopterus was sent by spear-phishing
  to families of imprisoned Azerbaijani dissidents and a research center.
tags:
  - malware
  - phishing
impact: medium
action: review
status: current
briefing:
  changed: Access Now's Digital Security Helpline, the Citizen Lab, and Qurium's
    DIE Project published an investigation into Protopterus, new Windows malware
    sent by spear-phishing to spouses of imprisoned Azerbaijani dissidents and
    to the Khazar Research and Analysis Center in 2025 and 2026.
  why: Once installed, the malware can capture keystrokes and screenshots, make
    unauthorized audio recordings, log clipboard contents and steal files, and
    Access Now believes the attacks were likely conducted by an
    Azerbaijan-sponsored actor.
  action: No fixed version applies; review exposure to the delivery path, which
    used email attachments, Facebook Messenger and WhatsApp, behind lures that
    impersonated CPJ and EED.
sources:
  - title: "Protopterus: Surfacing Malware Targeting Azerbaijani Civil Society - The
      Citizen Lab"
    url: https://citizenlab.ca/research/surfacing-malware-targeting-azerbaijani-civil-society/
  - title: "Protopterus: new Windows malware targets families and colleagues of
      Azerbaijani political prisoners - Access Now"
    url: https://www.accessnow.org/press-release/protopterus-new-windows-malware-targets-azerbaijan/
  - title: "The Hacker News: New Protopterus Windows Spyware Found Targeting
      Families of Azerbaijani Political Prisoners"
    url: https://thehackernews.com/2026/12/new-protopterus-windows-spyware-found.html
---

## What happened

Access Now's Digital Security Helpline, the Citizen Lab, and Qurium's DIE Project published an investigation uncovering new Windows malware they call Protopterus. Protopterus was used to target members of Azerbaijani civil society in 2025 and 2026. The malware was sent through spear-phishing attacks to two spouses of imprisoned dissidents and to the Khazar Research and Analysis Center (KharCenter).

Targets received it through email, Facebook Messenger, and WhatsApp. Lures impersonated the Committee to Protect Journalists (CPJ) and the European Endowment for Democracy (EED), and a malicious file attached to the emails redirected victims to the hacked website of the Caucasus branch of CARE International. According to The Hacker News, payloads were served from care-caucasus.org[.]ge, a real domain operated by the Caucasus branch of CARE International.

## What the malware does

Once installed, Protopterus captures keystrokes and screenshots and can make unauthorized audio recordings. The Citizen Lab describes a family that also steals files and logs clipboard contents, with application audio recording in the most recent version. It reaches its command-and-control (C2) server through HTTPS POST requests that use standard Windows APIs. According to The Hacker News, it is written in C++ and points at m.needtowatchthelist[.]com, sets persistence with a Windows RunOnce registry key, and deletes itself 2.5 hours after data is exfiltrated.

## Why it matters

The Citizen Lab describes a multi-year campaign that selectively targeted the Khar Center and spouses of Azerbaijani political prisoners. Access Now believes the attacks were likely conducted by an Azerbaijan-sponsored actor. According to The Hacker News, named targets include journalist Samira Gasimli, whose husband Azer Gasimli was sentenced to 12 years in prison.

## What to do

No patch applies here: the cited sources describe espionage malware, not a vulnerable product with a fixed release. Review should cover exposure to the delivery path, since the malware arrived through email attachments, Facebook Messenger, and WhatsApp, behind lures that impersonated CPJ and EED.

<!-- cspell:words Protopterus Qurium Qurium's Khar needtowatchthelist exfiltrated Samira Gasimli Azer -->
