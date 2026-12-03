---
title: Fake Meta Ads Manager apps on the App Store stole Facebook accounts
date: 2026-12-03T22:45:45.903Z
format: news
summary: Apple removed 19 lookalike ad-management apps that showed a
  Meta-branded Facebook sign-in and could read session cookies, according to
  BleepingComputer.
description: Apple removed 19 fake Meta Ads Manager lookalike apps that used a
  branded login screen to reach Facebook session cookies.
tags:
  - phishing
  - malware
  - authentication
impact: high
action: review
status: current
affects:
  - Facebook accounts
  - Meta ad accounts and business portfolios
briefing:
  changed: Apple removed 19 App Store apps that posed as Meta's ad management tool
    and switched to a Meta-branded Facebook sign-in screen once launched.
  why: The apps read Facebook's session cookies, and two-factor authentication
    does not help. A test account was hijacked within hours.
  action: Download business tools only from the vendor's official page, and avoid
    products from unknown publishers or those with few reviews.
sources:
  - title: 19 Fake Meta Ads Manager Apps Passed App Store Review in 12 Days. Apple
      Sold Two of Them Its Top Ad Slot
    url: https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/
  - title: "BleepingComputer: Fake Meta Ads Manager apps in App Store stole Facebook
      accounts"
    url: https://www.bleepingcomputer.com/news/security/fake-meta-ads-manager-apps-in-app-store-stole-facebook-accounts/
---

## What changed

According to BleepingComputer, Apple removed 19 fake ad management apps from the App Store that impersonated Meta's Ad Manager to steal Facebook accounts. The apps were released over 12 days, November 18–30, 2026, from 19 different developer accounts. Apple removed all 19 a day after the investigation was published.

## How the apps worked

The listings resembled ordinary business tools, but once launched they switched to a Meta-branded Facebook sign-in screen. The malicious behavior was built into the apps and required no post-install updates. The apps opened Facebook's genuine login page inside a browser they controlled, and at least three of them contained code and strings consistent with session-cookie theft. With airplane mode on, the app Ads Manager Offer Lap worked as a harmless business tool; seconds after an internet connection appeared it turned into Meta Ads Manager and showed the Facebook login.

## Why it matters

Saleh logged in with a test account, and the threat actors hijacked it within hours, using it to promote risky destinations. The apps read Facebook's session cookies, and two-factor authentication does not help. In a 2025 test, an ad account and business portfolio vanished within two to four hours, and posts promoting dangerous organizations appeared under his name. Two of the apps appeared as paid App Store search results above Meta's official app for more than one day.

## What to do

Download business tools only from the vendor's official page, and avoid products from unknown publishers or those with few reviews. Saleh said that removing the malicious apps does not address the problem, because they return under different names and publishing accounts. Apple removed the 19 apps shortly after Saleh shared his findings with the publication but did not answer questions.

<!-- cspell:words Saleh -->
