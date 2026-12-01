---
title: Xerox replaces UK printer QR labels after legacy domain expires
date: 2026-12-01T07:40:40.460Z
format: news
summary: Xerox is replacing QR code service labels on certain UK printers after
  a legacy domain expired and now points to an adult website.
description: Xerox is replacing service labels with QR codes on certain UK
  printers after a legacy domain expired and now directs to adult content.
tags:
  - incident-response
  - supply-chain
impact: medium
action: review
status: current
affects:
  - Xerox printers in the UK with legacy service labels
briefing:
  changed: Xerox is replacing service labels on certain printers in the UK after a
    legacy web domain referenced by QR codes expired and became unaffiliated
    with the company.
  why: The QR codes are intended to help customers access support, but they now
    direct users to unrelated content; Xerox says this was not a compromise of
    its systems.
  action: Affected customers should not use the QR code on legacy labels and
    should contact Xerox for replacement labels.
sources:
  - title: "BleepingComputer: Xerox replacing UK printer QR labels after old domain
      serves porn"
    url: https://www.bleepingcomputer.com/news/security/xerox-replacing-uk-printer-qr-labels-after-old-domain-serves-porn/
---

## What happened

According to BleepingComputer, Xerox is replacing service labels on certain printers in the UK after a legacy web domain referenced by QR (quick response) codes expired and became unaffiliated with the company. The QR codes are printed on service labels attached to printers and are intended to help customers quickly access support or raise service tickets. The report says readers emailed BleepingComputer claiming that QR codes attached to Xerox printers in their organizations were redirecting users to an adult website. The misdirection means customers seeking support may instead reach unrelated content.

The report found that an older Arena Group support domain, arenagroupservice[.]net, referenced in several legacy PDF manuals, currently displays Chinese-language adult content. Public WHOIS records (the domain registration directory) show the domain was registered on October 12, 2026, with the registrant's identity masked by a privacy service. Xerox acquired Arena Group in 2020, making the legacy web address part of infrastructure associated with its historical UK operations. The domain had previously redirected to Arena Group's official website arenagroup.net via an HTTP 301 redirect (a permanent redirect) before being allowed to expire and registered by a new owner in October 2026.

Xerox confirmed it identified an issue involving a legacy Arena Group web address referenced on service labels attached to certain Xerox devices in the UK. Xerox stated the legacy domain expired and is no longer associated with Xerox or its services, and that this was not the result of a compromise of Xerox systems or accounts.

## What to do

Xerox is advising affected customers not to use the QR code on legacy labels and has initiated a replacement-label program.

<!-- cspell:words arenagroupservice WHOIS arenagroup -->
