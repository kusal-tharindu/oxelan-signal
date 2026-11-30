---
title: Google Authenticator 5.2.2 crashes at launch on iOS 27
date: 2026-11-30T23:41:41.777Z
format: news
summary: Google Authenticator 5.2.2 crashes immediately upon launch on iPhones
  running iOS 27, and users who have not updated are told to hold off.
description: Google Authenticator 5.2.2 crashes at launch on iPhones running iOS
  27; Google has not confirmed the cause, according to reports.
tags:
  - authentication
  - security-updates
impact: high
action: review
status: current
affects:
  - Google Authenticator 5.2.2 on iPhones running iOS 27
  - iPhone models running iOS 27.0, iOS 27.2.1, and the iOS 27.3 beta
briefing:
  changed: Google released Google Authenticator version 5.2.2 on the Apple App
    Store, and the app crashes immediately upon launch on iPhones running iOS
    27.
  why: Users on the affected iOS versions cannot open the app, and Google has not
    confirmed the cause of the crashes.
  action: Users who have not yet installed 5.2.2 should hold off on updating, and
    anyone already affected should not delete the app, because locally stored
    and unsynced two-factor authentication codes could be lost.
sources:
  - title: "BleepingComputer: New Google Authenticator update locks iOS 27 users out
      of accounts"
    url: https://www.bleepingcomputer.com/news/security/google-authenticator-app-crashes-on-ios-blocks-access-to-2fa-codes/
---

According to BleepingComputer, Google released Google Authenticator version 5.2.2 on the Apple App Store. The report says the update crashes immediately upon launch on iPhones running iOS 27.

## What is affected

The report says users describe the same crash across iPhone models running iOS 27.0, iOS 27.2.1, and the iOS 27.3 beta, so the reports span several iOS versions. More than 300 users reported the same issue in one Google support topic, according to the report. Google has not confirmed the cause of the crashes.

## Why it matters

The failure happens at launch, so the app cannot be opened on the affected phones, and the report names no fixed release to move to. BleepingComputer says it contacted Google about the crashes and will update the story if it receives a response.

## What to do

Users who have not yet installed 5.2.2 should hold off on updating until the issue is resolved. Users who have already updated should avoid deleting the app: the report says doing so could result in the loss of locally stored and unsynced two-factor authentication (2FA) codes.
