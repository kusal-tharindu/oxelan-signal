---
title: ClickFix chains stage payloads through the browser cache
date: 2026-12-03T18:53:21.879Z
format: news
summary: According to BleepingComputer, a ClickFix page saved a file into the
  browser cache and a pasted command copied it to Temp as a batch file to launch
  second-stage payloads.
description: According to BleepingComputer, ClickFix was high severity in
  Huntress EDR nearly 99% of the time this year.
tags:
  - malware
  - phishing
impact: high
action: review
status: current
briefing:
  changed: According to BleepingComputer, a ClickFix page on a compromised dental
    site saved a 17,635-byte file into the browser cache, and a command then
    copied it to Temp as a batch file and ran it.
  why: The cache-and-batch-file step gives the chain a way to launch several
    second-stage payloads after the user pastes a command, and the report says
    ClickFix was high severity in Huntress EDR nearly 99% of the time this year.
  action: Train users never to paste commands into a Run dialog, terminal, or
    PowerShell at a web page's request, and use application control or
    allowlisting for untrusted executables.
sources:
  - title: "BleepingComputer: How Attackers Are Adapting ClickFix Into Longer Attack
      Chains"
    url: https://www.bleepingcomputer.com/news/security/how-attackers-are-adapting-clickfix-into-longer-attack-chains/
---

According to BleepingComputer, a ClickFix page on a compromised dental site saved a 17,635-byte file into the browser cache before the pasted command ran. The command then searched the cache for a file of exactly that size, copied it to the Temp folder as a batch file, and ran it, launching several second-stage payloads.

## Why it matters

The report says ClickFix was high severity in Huntress EDR (endpoint detection and response) nearly 99% of the time this year. It does not say how many of those detections involved a confirmed compromise. For defenders, the practical issue is the user action the chain depends on: a person pasting a command at a web page's request.

## What to do

The report recommends training users never to paste commands into a Run dialog, terminal, or PowerShell at a web page's request. It also recommends application control or allowlisting for untrusted executables to control what runs. The report does not name a product version to patch; its guidance includes the user-training and execution-control steps above.
