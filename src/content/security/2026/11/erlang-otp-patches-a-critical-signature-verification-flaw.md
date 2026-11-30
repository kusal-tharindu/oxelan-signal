---
title: Erlang/OTP patches a critical signature-verification flaw in ssl
date: 2026-11-30T06:43:42.844Z
format: news
summary: Erlang/OTP has fixed CVE-2026-124286, a critical cryptographic
  signature-verification flaw in the ssl application's handshake module, with
  patched OTP and ssl releases listed.
description: CVE-2026-124286 is a critical signature-verification flaw in
  Erlang/OTP's ssl handshake module. Patched OTP and ssl releases are available.
tags:
  - cve
  - authentication
impact: critical
action: review
status: current
affects:
  - Erlang OTP from OTP 17.0 before OTP 27.3.4.14, OTP 28.5.0.9, and OTP 29.0.3
  - Erlang OTP ssl from 5.3.4 before 11.2.12.10, 11.6.0.8, and 11.7.3
briefing:
  changed: CVE-2026-124286 is an improper verification of cryptographic signature
    vulnerability in the Erlang OTP ssl application, rated CVSS v4.0 9.1
    (critical).
  why: The flaw impacts Erlang applications acting as TLS clients, so teams
    running Erlang services that make TLS connections need to confirm which OTP
    and ssl versions they ship.
  action: Upgrade to OTP 29.0.3, 28.5.0.9, or 27.3.4.14, or the matching ssl release.
sources:
  - title: "NVD: CVE-2026-124286"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-124286
  - title: "The Hacker News: Critical Erlang/OTP TLS Flaw Could Let Attackers
      Impersonate Servers and Intercept Encrypted Traffic"
    url: https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html
---

Erlang/OTP has published a fix for CVE-2026-124286, an improper verification of cryptographic signature vulnerability in the ssl application's ssl_handshake module. The CVE record assigns a CVSS (Common Vulnerability Scoring System) v4.0 base score of 9.1, critical, and classifies the flaw as CWE-347, improper verification of cryptographic signature. The record was published on November 24, 2026.

## What is affected

The advisory gives ranges for both the OTP release and the ssl application that ships with it. OTP is affected from OTP 17.0 before OTP 27.3.4.14, OTP 28.5.0.9, and OTP 29.0.3, and ssl is affected from 5.3.4 before 11.2.12.10, 11.6.0.8, and 11.7.3.

## Why it matters

According to The Hacker News, the flaw impacts Erlang applications acting as TLS (Transport Layer Security) clients. The report says the maintainers' advisory was released last week, and credits security researcher Philip Calvin with discovering and reporting the vulnerability.

## What to do

The report lists the fixed releases as OTP 29.0.3, 28.5.0.9, and 27.3.4.14, with matching ssl fixes in 11.7.3, 11.6.0.8, and 11.2.12.10. Upgrade to the fixed release for the OTP line you run. As a workaround, the report recommends using TLS 1.3 only, because TLS 1.3 connections are not affected.
