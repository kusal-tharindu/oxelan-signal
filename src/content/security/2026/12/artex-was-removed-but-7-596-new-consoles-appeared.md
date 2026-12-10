---
title: ARTEX was removed, but 7,596 new consoles appeared
date: 2026-12-10T09:55:54.750Z
format: news
summary: According to The Hacker News, 7,596 ARTEX consoles first appeared after
  the project was pulled from GitHub, and attacks linked to the framework
  included data theft and encryption.
description: 7,596 ARTEX consoles first appeared after the project left GitHub,
  according to The Hacker News, which also links the framework to data theft and
  encryption.
tags:
  - malware
  - incident-response
impact: critical
action: review
status: current
briefing:
  changed: The developer behind ARTEX pulled the project from GitHub on October 8,
    2026, but researchers counted 8,427 exposed consoles and 7,596 that first
    appeared after the repository was gone.
  why: The report links ARTEX to password spray and to an intrusion that moved
    from valid logins to data theft and full encryption.
  action: The cited report gives no fixed version or vendor advisory for ARTEX;
    review the incidents it describes and follow your incident-response process.
sources:
  - title: "The Hacker News: ARTEX Was Taken Down But 7,596 New Consoles Showed Up
      Anyway"
    url: https://thehackernews.com/2026/12/artex-was-taken-down-but-7596-new.html
---

According to The Hacker News, the developer behind ARTEX pulled the project from GitHub on October 8, 2026, and said it would go closed source. That did not end the framework's reach: researchers counted 8,427 publicly exposed ARTEX consoles in Validin crawl data from June 1 to November 24, 2026, and 7,596 of them first appeared after the repository was gone. About three-quarters of the exposed consoles sat on the default port 8787. New consoles per week went from fewer than 10 in August to between 900 and 1,300 a week after the repository came down.

## Why it matters

The report says an English translation appeared on GitHub the same day the original was removed and had passed 6,900 forks and nearly 18,500 stars by November 24. About 4,200 consoles were online in the final week of the data, and the median console stayed reachable for 8 days, while 1,458 stayed up for 30 days or more. ReversingLabs analyzed 184 operator builds from 11 forks, a sign that operators were rebuilding the framework rather than only running the original copy.

The report traces the framework's malicious use back at least to August 2026, when the FBI dates the first malicious use of ARTEX. A TrustedSec client was hit by more than 30 agents at once that went from valid logins to data theft and full encryption in 14 minutes. Storm-0940's ARTEX-driven password spray generated more than 151,000 failed sign-ins against 327 accounts at eight organizations, peaking at 2,900 a minute.

## What to do

The cited report describes no fixed version or vendor advisory for ARTEX. Review the incidents it describes with your security team and follow your incident-response process. Do not treat the repository's removal as remediation.

<!-- cspell:words ARTEX Validin -->
