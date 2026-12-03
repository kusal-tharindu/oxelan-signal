---
title: Iran-linked group targets exposed PLCs at U.S. and U.K. water and energy
  organizations
date: 2026-12-03T06:39:53.205Z
format: news
summary: A group tracked as TGR-STA-1128 targeted internet-exposed PLCs at
  water, wastewater and energy organizations in the U.S. and the U.K. CISA and
  partners published an updated advisory on Iranian-affiliated PLC attacks.
description: TGR-STA-1128 targeted internet-exposed PLCs at water, wastewater
  and energy organizations in the U.S. and U.K.; CISA updated its advisory.
tags:
  - security-updates
  - incident-response
impact: critical
action: review
status: current
affects:
  - internet-exposed PLCs, including Rockwell Automation/Allen-Bradley,
    Schneider Electric and Siemens
  - Rockwell Automation CompactLogix and Micro850 PLCs
  - Schneider Electric BMX P34/Modicon M340 PLCs
  - Siemens S7-1200 series PLCs
briefing:
  changed: Unit 42 tracks the group as TGR-STA-1128, also known as CyberAv3ngers
    and Storm-0784; the campaign targeted internet-exposed industrial control
    systems (ICS) at water, wastewater and energy organizations in the U.S. and
    the U.K.
  why: The actor modified and rewrote control and safety logic, degrading alarms
    and causing loss of view and control; the activity disrupted PLCs across
    several U.S. critical infrastructure sectors, with operational disruption
    and financial loss.
  action: Remove PLCs from direct internet exposure via a secure gateway and
    firewall; for Rockwell Automation devices, place the physical mode switch on
    the controller into run position; and check OT logs for suspicious traffic
    on ports 44818, 2222, 102 and 502.
sources:
  - title: Iranian-Affiliated Cyber Actors Exploit Programmable Logic Controllers
      Across US Critical Infrastructure | CISA
    url: https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-097a
  - title: CISA, FBI, EPA and U.S. Government Partners Update Warning of
      Iran-Affiliated Threat Actors Targeting Critical Infrastructure
      Programmable Logic Controllers | CISA
    url: https://www.cisa.gov/news-events/news/cisa-fbi-epa-and-us-government-partners-update-warning-iran-affiliated-threat-actors-targeting
  - title: The Evolution of CyberAv3ngers Water and Wastewater Systems Targeting
    url: https://unit42.paloaltonetworks.com/cyberav3ngers-ics-attacks/
  - title: "The Hacker News: Iran-Linked Hackers Escalate Campaign Targeting U.S.
      and U.K. Water and Energy Systems"
    url: https://thehackernews.com/2026/12/iran-linked-hackers-escalate-campaign.html
---

Unit 42 tracks the group behind the campaign as TGR-STA-1128, also known as CyberAv3ngers and Storm-0784. The campaign targeted internet-exposed industrial control systems (ICS) at water, wastewater and energy organizations in the U.S. and the U.K.. CISA (Cybersecurity and Infrastructure Security Agency) and partners published an updated joint advisory on Iranian-affiliated actors exploiting programmable logic controllers (PLCs) across U.S. critical infrastructure.

According to The Hacker News, the group is also tracked as Bauxite, Cyber Av3ngers, GreenJuliett, Hydro Kitten, Shahid Kaveh Group and UNC5691. The report said recent activity marks a significant escalation from late-2023 opportunistic splash-screen defacement attacks. The report also said the actor now employs a methodical, multi-vendor campaign targeting internet-exposed devices across major manufacturers.

## What is affected

Potentially all internet-exposed PLCs are affected, including Rockwell Automation/Allen-Bradley, Schneider Electric and Siemens. Targeted devices include Rockwell Automation CompactLogix and Micro850 PLCs, Schneider Electric BMX P34/Modicon M340 PLCs and Siemens S7-1200 series PLCs. The authoring agencies say inbound malicious traffic targeted PLC devices on ports 44818, 2222, 102 and 502, and modems on port 22.

## Why it matters

The actor modified and rewrote control and safety logic, degrading alarms and causing loss of view and control. CISA says the Iranian-affiliated activity disrupted PLCs across several U.S. critical infrastructure sectors, resulting in operational disruption and financial loss. The authoring agencies assess a group of Iranian-affiliated advanced persistent threat (APT) actors is conducting this activity to cause disruptive effects within the United States.

## What to do

Remove PLCs from direct internet exposure via a secure gateway and firewall. For Rockwell Automation devices, place the physical mode switch on the controller into run position. Query logs for suspicious traffic on operational technology (OT) ports including 44818, 2222, 102 and 502, especially from foreign hosting providers.

<!-- cspell:words Logix Modicon ngers Juliett Shahid Kaveh -->
