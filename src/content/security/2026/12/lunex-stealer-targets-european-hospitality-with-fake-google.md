---
title: Lunex Stealer targets European hospitality with fake Google Translate extension
date: 2026-12-03T18:43:14.618Z
format: news
summary: A new Lunex Stealer delivery chain targets hospitality firms in Europe
  and loads a Chrome extension that masquerades as Google Translate, according
  to The Hacker News.
description: New Lunex Stealer campaign targets European hospitality and loads a
  fake Google Translate Chrome extension, The Hacker News reports.
tags:
  - malware
  - authentication
impact: high
action: review
status: current
affects:
  - Windows systems
  - Google Chrome
  - Microsoft Edge
briefing:
  changed: The Hacker News reported on December 3, 2026 that ThreatDown published
    research on a new Lunex Stealer delivery chain targeting hospitality firms
    in Europe.
  why: The stealer uploads browser passwords, cookies and tokens, wallet data and
    other credentials, and uses a fake Google Translate extension plus a native
    messaging host for Chrome and Edge.
  action: Review Windows endpoints for the loader files and check Chrome and Edge
    for the fake extension and native messaging host named in the report.
sources:
  - title: "The Hacker News: Lunex Stealer Targets European Hospitality Firms With
      Fake Google Translate Extension"
    url: https://thehackernews.com/2026/12/lunex-stealer-targets-european.html
---

According to The Hacker News, ThreatDown published research on December 3, 2026 on a new Lunex Stealer delivery chain that targets hospitality firms in Europe. Instead of a bogus MSI (Microsoft Installer) file, the report says the infostealer now arrives as a heavily obfuscated JScript file. That file unpacks a PowerShell stager, a small loader, a custom-encrypted DLL (dynamic-link library) and finally the stealer.

## What is affected

The report describes attacks on the hospitality sector in Europe and names Windows in the loader's User Account Control (UAC) bypass. LunexLoader is designed to bypass UAC on Windows and to use a bring your own vulnerable driver (BYOVD) technique to disarm security solutions running on the host. The stealer loads a Google Chrome extension that masquerades as Google Translate, and a PowerShell-based Native Messaging Host named com.lunex.explorer for Chrome and Microsoft Edge.

## Why it matters

Lunex Stealer uploads browser passwords, cookies and tokens, cryptocurrency wallet data, Telegram data, autofill data and payment cards, and FTP (file transfer protocol) client configuration. The fake extension strips Content Security Policy (CSP) headers on every web page. The report says the obfuscated JavaScript has been observed hosted on Dropbox, while the exact initial access vector is unknown.

The report notes that Ontinue previously documented Lunex in September 2026 as a malware-as-a-service (MaaS) offering delivered via ClickFix-style Cloudflare verification checks. It also says Lunex Stealer has been in circulation since at least June 2026. The report says the stealer retrieves its command-and-control (C2) server from an Ethereum smart contract, a technique known as EtherHiding.

## What to do

Review Windows endpoints for the loader files named in the report, printspoolngv.exe and printspoolngv.db. Check Chrome and Edge for the Google Translate extension that strips CSP headers and for the com.lunex.explorer native messaging host. The cited reporting does not list fixed versions or a vendor advisory, so the action is review rather than patch.

<!-- cspell:words Lunex BYOVD lunex Ontinue printspoolngv -->
