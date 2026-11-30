---
title: GreedyRat botnet sells bandwidth from hijacked Android TV boxes
date: 2026-11-30T17:48:57.711Z
format: news
summary: According to The Hacker News, XLab has documented GreedyRat, a botnet
  that hijacks cheap Android TV boxes and sells their bandwidth, running 6 to 8
  bandwidth-sharing programs per box.
description: XLab documented GreedyRat, a botnet on Android TV boxes that runs
  bandwidth-sharing apps; the cited sources give no fixed firmware version.
tags:
  - malware
  - incident-response
impact: medium
action: review
status: current
affects:
  - T95MAX, T95N, MXQ PRO, A95X F3, and HK1 RBOX TV boxes
  - hy320 projectors running TXCZ firmware
briefing:
  changed: According to The Hacker News, XLab disclosed GreedyRat, a botnet that
    hijacks cheap Android TV boxes and sells their owners' internet bandwidth.
  why: An infected box quietly runs 6 to 8 bandwidth-sharing programs, and the
    researchers conservatively put the botnet at more than 100,000 daily active
    nodes.
  action: "Inventory the listed models: T95MAX, T95N, MXQ PRO, A95X F3 and HK1
    RBOX TV boxes, plus hy320 projectors on TXCZ firmware. The cited sources
    give no fixed firmware version."
sources:
  - title: "The Hacker News: GreedyRat Botnet Turns Hijacked Android TV Boxes Into
      Cash via Legitimate Bandwidth-Sharing Apps"
    url: https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html
---

## What happened

According to The Hacker News, a botnet called GreedyRat has spent years hijacking cheap Android TV boxes and selling their owners' internet bandwidth. XLab, the threat research team of QiAnXin, disclosed the operation. The report's investigation started on July 14, 2026, when telemetry flagged a sample called daemon12138. The earliest known samples, however, date to August 2023.

## What is affected

Devices the researchers saw infected include T95MAX, T95N, MXQ PRO, A95X F3, and HK1 RBOX TV boxes, as well as hy320 projectors running TXCZ firmware. Of the MAC addresses the team collected, 83.4% fall under four address-block prefixes, known as OUIs (organizationally unique identifiers). One control domain has resolved since November 2022, which the team uses as the basis for an estimate of at least four years of activity.

## Why it matters

An infected box quietly runs 6 to 8 bandwidth-sharing programs from legitimate platforms such as Pawns.app, Honeygain, and Repocket, drawn from 15 different bandwidth-sharing SDKs (software development kits). The platforms pay about $0.20 per gigabyte of traffic routed through an infected device's connection, and the researchers conservatively put the botnet at more than 100,000 daily active nodes. The report estimates that the operation earns its operator around 500,000 RMB a month across bandwidth sales, ad clicks, proxy resale, and cloud phone rentals.

The group also runs a storefront at nas-lh[.]com that sells Android boxes with GreedyRat preinstalled. The malware's control channel supports 24 commands, including launching distributed denial-of-service (DDoS) attacks, installing and removing apps, and opening Android Debug Bridge access to the device.

A core botnet domain, aibigdatausa[.]com, was taken over on November 9, temporarily cutting the operator's control. The report warns that the attackers can push new malware through the boxes' firmware update channel and regain control at any time.

## What to do

Inventory the models listed above. The cited sources do not name a fixed firmware version or a configuration-only mitigation for them, so there is no patch level to recommend here.

<!-- cspell:words RBOX TXCZ Honeygain Repocket aibigdatausa -->
