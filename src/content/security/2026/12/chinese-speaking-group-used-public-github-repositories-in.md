---
title: Chinese-speaking group used public GitHub repositories in two-year
  espionage campaign
date: 2026-12-03T18:57:52.129Z
format: news
summary: According to SecurityWeek, a Chinese-speaking threat actor targeted
  organizations in 23 countries in a two-year espionage campaign that used
  public GitHub repositories for implant management.
description: SecurityWeek reports a two-year espionage campaign that used public
  GitHub repositories for implant management across 23 countries.
tags:
  - incident-response
  - malware
impact: high
action: review
status: current
briefing:
  changed: According to SecurityWeek, a Chinese-speaking threat actor targeted
    organizations in 23 countries over two years and used public GitHub
    repositories for implant management.
  why: The report says the group abused Microsoft SharePoint, GitHub, and Ably to
    hide command-and-control traffic and infected victims with the GraphDoor and
    GitDoor backdoors.
  action: Review exposure to Microsoft SharePoint, GitHub, and Ably and check for
    the GraphDoor and GitDoor backdoors named in the report.
sources:
  - title: "SecurityWeek: GitHub History Exposes Two Years of Chinese Espionage
      Orders"
    url: https://www.securityweek.com/github-history-exposes-two-years-of-chinese-espionage-orders/
---

## What happened

According to SecurityWeek, a Chinese-speaking threat actor targeted organizations in 23 countries in a two-year espionage campaign. The report says the campaign relied on public GitHub repositories for implant management. Apiiro reported the campaign, and Kaspersky exposed it in November as Operation ShadowCloud.

The report says the threat actor abused Microsoft SharePoint, GitHub, and Ably to hide command-and-control traffic. Victims were infected with the GraphDoor and GitDoor backdoors, and Sophos tracks the hacking group as Bronze Sandcastle. The group's activities are aligned with People's Republic of China interests, mainly intelligence gathering in Asia and Africa, and Kaspersky pointed to operational overlaps with FamousSparrow and CopperTurtle.

## Why it matters

The report says the GitDoor implant used two GitHub repositories for command-and-control communication. Apiiro decoded over 80,000 commands from the repositories' public commit histories and identified 104 repositories used in the campaign, including 92 connected to victim machines. The report says many of the organizations it likely hit are in the United States, Taiwan, and the Philippines.

In the United States, the group targeted a company that builds websites, the information technology (IT) headquarters of a large industrial union, and a federal contractor's accounting database and software vendor. In the Philippines it targeted the Coast Guard, and in Taiwan it targeted the three main parties.

The report says that after Kaspersky published its Operation ShadowCloud report on November 17, the operators continued activity against the KMT opposition party. On November 20, the group targeted another Philippine government entity. On November 23, it opened a session to a KMT machine holding the party's website and payment-site folders.

Other victims include a foreign-policy think tank in Italy, Argentina's foreign ministry, Eswatini's national data center, and a help-desk account at Peru's Ministry of Defense. Apiiro uncovered 494 Windows programs used by the attackers, and the group has used 170 side-loading DLLs (dynamic-link libraries) and at least 87 distinct versions of the GitDoor implant. The log places the attackers in mainland China, keeping Beijing office hours and mainland China's holiday calendar.

## What to do

The cited reporting does not name a fixed version or a mitigation step. The report's details are the abuse of Microsoft SharePoint, GitHub, and Ably for command-and-control traffic and the GraphDoor and GitDoor backdoors.

<!-- cspell:words Apiiro Kaspersky Sophos Eswatini's -->
