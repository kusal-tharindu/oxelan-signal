---
title: Malicious PyPI packages unlock their payload only when Python
  dependencies match
date: 2026-12-03T19:46:54.499Z
format: news
summary: A PyPI campaign spanning four waves and eight packages hides its
  payload across two accounts and unlocks it only when an expected Python
  dependency is loaded.
description: The DevGating technique unlocks malware only when expected Python
  dependencies are loaded, and the payload is split across packages.
tags:
  - supply-chain
  - malware
impact: high
action: review
status: current
briefing:
  changed: A PyPI malware campaign reported by The Hacker News has run since
    September 25, 2026, spanning four waves and eight packages, and uses a
    technique the report calls DevGating to unlock its payload.
  why: The payload is split across two packages from different accounts and the
    malicious code sits in a pickle file disguised as a configuration, so
    scanning a single package in isolation can miss it.
  action: Review installed packages and lockfiles for the named packages and
    versions; the cited sources publish no fixed versions or mitigation step.
sources:
  - title: "The Hacker News: 8 Malicious PyPI Packages Use Python Dependencies as
      Keys to Unlock Hidden Malware"
    url: https://thehackernews.com/2026/12/8-malicious-pypi-packages-use-python.html
---

According to The Hacker News, an active and evolving malware campaign on the Python Package Index (PyPI), the registry that Python's package installer pulls from, has been running since September 25, 2026, and spans four waves and eight packages.

The report names mailreader versions 2.7.1 and 2.7.2, confext version 0.7.2, colook version 1.1.3, and basic-crypt versions 1.5.2 and 1.5.3. It also lists webreader, pafer, resion and pafex. According to the report, three earlier waves came first: webreader and pafer; resion and pafex; and colook and basic-crypt.

The report describes a technique it calls DevGating, which uses the victim's Python dependencies as a key to unlock the payload. The malware checks whether the running Python process has already loaded requests.packages.urllib3.util.connection and uses it to derive the decryption key. The colook package implements the same idea by searching for a different module, requests.packages.urllib3.util.request.

## Why it matters

A package can pass static analysis, sandbox detonation and functional testing, yet execute malicious code when imported into a real project, according to the report. The payload is split across two packages from two different PyPI accounts, so a scanner that analyzes either one in isolation does not see the malicious behavior. The malicious code itself sits in a pickle file, a serialized Python object format, disguised as a configuration named default.config inside mailreader.

Once running, the malware sets up a .pth file that runs on every Python start. It retrieves code from npoint.io, a one-way JSON store the operator can rewrite at any time. An earlier wave is said to have delivered a remote access trojan (RAT).

## What to do

Review installed packages and lockfiles for the names and versions above: mailreader 2.7.1 and 2.7.2, confext 0.7.2, colook 1.1.3, basic-crypt 1.5.2 and 1.5.3, plus webreader, pafer, resion and pafex. The cited sources publish no fixed versions and no mitigation step, so there is no release to upgrade to. Watch the reporting source and PyPI for a fixed version or further guidance.

<!-- cspell:words mailreader confext colook webreader pafer resion pafex npoint -->
