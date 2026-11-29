---
title: New Balance Japan says breach came through KARTE analytics service
date: 2026-11-29T15:42:19.444Z
format: news
summary: New Balance Japan says a breach at KARTE, the customer analytics
  service it uses, exposed customer data from its online store, and it will
  notify affected customers by email.
description: A breach at analytics provider KARTE exposed New Balance Japan
  customer records; the company says names and card data were not included.
tags:
  - data-breach
  - incident-response
impact: high
action: review
status: current
affects:
  - New Balance Japan online store
  - KARTE customer analytics platform from PLAID
briefing:
  changed: PLAID told New Balance Japan that a third party had gained unauthorized
    access to its KARTE service, and an investigation found that some customer
    information shared with the service was affected.
  why: The company's notice describes up to approximately 3.74 million affected
    records, and the report cites a November 20 PLAID update saying the KARTE
    breach impacts 570 companies in Japan.
  action: Watch for New Balance Japan's notification email; the company says it
    will contact customers whose information may have leaked.
sources:
  - title: NB公式 - ニュースリリース - 外部サービスにおける不正アクセスによる個人情報漏えいに関するお詫びとお知らせ New Balance【公式通販】
    url: https://company.newbalance.jp/press/2026/p-74134
  - title: "BleepingComputer: New Balance Japan suffers breach exposing 3.7 million
      customer records"
    url: https://www.bleepingcomputer.com/news/security/new-balance-japan-suffers-breach-exposing-37-million-customer-records/
---

## What happened

According to BleepingComputer, New Balance Japan suffered a third-party data breach exposing 3.74 million customer records from its online store. The report attributes the compromise to a breach at KARTE, a customer analytics and marketing platform from Japanese software company PLAID that New Balance Japan uses. New Balance Japan is a subsidiary of Boston-based athletic footwear and apparel firm New Balance.

According to the report, PLAID informed New Balance Japan that a third party had gained unauthorized access to its KARTE service. A subsequent investigation found that some of the customer information the company had shared with the service was affected.

## What was exposed

The company's notice says approximately 120,000 email addresses were affected, converted into hashed values in a non-restorable special string. According to the report, New Balance says those hashed addresses cannot be decrypted.

## Why it matters

A store that hands customer data to a marketing analytics platform is relying on that provider's security for records it still has to disclose itself. The report cites a November 20 update from PLAID saying the KARTE breach impacts 570 companies in Japan.

## What to do

New Balance Japan says it will notify customers whose information may have leaked, sequentially by email, and the report says the company would email affected customers directly. The notice lists customer numbers, gender, dates of birth, and last purchased product names as the affected data, while stating that names, phone numbers, credit card information, and login passwords are not included.

<!-- cspell:words KARTE -->
