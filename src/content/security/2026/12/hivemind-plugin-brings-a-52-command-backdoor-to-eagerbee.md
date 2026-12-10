---
title: HiveMind plugin brings a 52-command backdoor to EAGERBEE intrusions
date: 2026-12-10T10:58:16.636Z
format: news
summary: According to The Hacker News, Kaspersky found a HiveMind plugin tied to
  the EAGERBEE backdoor, with a function inside it that supports 52 commands and
  use against Russian organizations since at least July 2024.
description: Kaspersky found HiveMind, a plugin tied to the EAGERBEE backdoor
  whose Transfile function supports 52 commands, per The Hacker News.
tags:
  - cve
  - malware
  - incident-response
impact: high
action: review
status: current
affects:
  - Organizations in Russia and Belarus
briefing:
  changed: According to The Hacker News, Kaspersky discovered a previously
    undocumented plugin called HiveMind that is associated with the EAGERBEE
    backdoor, and a function inside it supports 52 commands.
  why: EAGERBEE is designed for system reconnaissance and next-stage payload
    delivery, and the report assesses the combined use of ShadowRelay, EAGERBEE
    and PhantomNet to be unique to CoughingDown.
  action: The report describes no fixed version, detection signature or mitigation
    step, and the exact initial infection vector remains unknown, so there is
    nothing to patch from this reporting alone.
sources:
  - title: "The Hacker News: Hackers Target Russia and Belarus With EAGERBEE
      Backdoor Featuring 52-Command Spy Plugin"
    url: https://thehackernews.com/2026/12/hackers-target-russia-and-belarus-with.html
---

## What Kaspersky found

According to The Hacker News, Kaspersky discovered a previously undocumented plugin called HiveMind that is associated with a backdoor named EAGERBEE. The report says the plugin supports more than 50 commands, and that a function inside it called Transfile implements a full-featured backdoor with support for 52 commands.

## Who was affected

The same reporting says HiveMind has been used in attacks on Russian organizations since at least July 2024 and is still in use today. Dozens of organizations in Russia and Belarus were identified as affected in connection with attacks involving EAGERBEE and ShadowRelay, including government, education and science, large enterprises, and small and midsize businesses. In about a third of EAGERBEE-infected hosts, the operator also deployed ShadowRelay, a modular implant that can conceal its activity through network packet injection.

## Why it matters

EAGERBEE, also known as Donnect, HDMan and Thumtais, was first documented in late 2023 and is designed to carry out system reconnaissance and deliver next-stage payloads. The report says the backdoor shares overlaps with Cotx, a backdoor used by a China-linked threat actor tracked as IronHusky and TA428. It also says the earliest known EAGERBEE sample is believed to have been deployed as early as April 2022.

PhantomNet is the third implant described in the report: also referred to as SManager, DOWNTOWN and CoughingDown Core Module, it has been used by multiple Chinese hacking groups since March 2017, including CoughingDown. The report assesses the use of ShadowRelay, EAGERBEE and PhantomNet to be unique to CoughingDown, and separately links EAGERBEE to CoughingDown, Obstinate Mogwai, REF5961 and Worok.

## What to do

The report describes no fixed version, detection signature or mitigation step for HiveMind, and states that the exact initial infection vector remains unknown.

<!-- cspell:words EAGERBEE Kaspersky Transfile Donnect Thumtais Cotx Mogwai Worok -->
