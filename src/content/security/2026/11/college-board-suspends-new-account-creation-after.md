---
title: College Board suspends new account creation after unauthorized access
date: 2026-11-30T18:47:15.188Z
format: news
summary: College Board says unauthorized activity reached the systems for
  creating accounts and submitting CSS Profile financial aid applications, and
  it now requires a password reset before users can sign in again.
description: College Board reports unauthorized access to account and CSS
  Profile systems, resets passwords, and says it notified federal law
  enforcement.
tags:
  - incident-response
  - data-breach
  - authentication
impact: high
action: review
status: current
affects:
  - College Board user accounts
  - CSS Profile
briefing:
  changed: College Board identified unauthorized activity affecting certain user
    accounts and products, including the systems used to create new accounts and
    to submit CSS Profile applications for financial aid.
  why: The access allowed the actors to obtain basic account information for a
    subset of users and to initiate password resets in some cases, while new
    account creation and CSS Profile are temporarily unavailable.
  action: College Board said it notified federal law enforcement authorities.
    Users must now enter a one-time code at every sign-in and complete a
    password reset before signing in again.
sources:
  - title: Security Incident Updates
    url: https://newsroom.collegeboard.org/securityupdate
  - title: "SecurityWeek: SAT Administrator College Board Breached in AI-Assisted
      Attack"
    url: https://www.securityweek.com/sat-administrator-college-board-breached-in-ai-assisted-attack/
---

## What happened

College Board has identified unauthorized activity affecting certain user accounts and College Board products. The organization said the activity involved access to the systems students and professionals use to create new College Board accounts and to submit CSS Profile applications for financial aid.

According to SecurityWeek, College Board suspended account creation in response to an AI-assisted cyberattack. The report said the organization immediately activated incident response, notified law enforcement, and disabled the accounts impacted by the unauthorized activity.

## What is affected

College Board's preliminary assessment is that the activity involved sophisticated AI tools that have recently been leveraged to gain access to the systems of other major institutions worldwide. The access allowed the actors to obtain basic account information for a subset of users and to initiate password resets in some cases. New accounts cannot be created, and CSS Profile is temporarily unavailable. College Board said it has no evidence of improper access to its repository of test scores and content.

## Why it matters

The response reaches every sign-in, not just the accounts that were touched: College Board added a one-time security code sent by email or text message in addition to the password at every sign-in. It also signed out active sessions and requires a password reset before users can sign in again. According to SecurityWeek, the incident occurred amid a wave of AI-assisted cyberattacks and outages that hit government, defense, and private organizations over the past several weeks, including the US Air Force.

## What to do

College Board said it notified federal law enforcement authorities about the incident and will continue to work with them. According to SecurityWeek, the organization proactively reset user passwords and implemented two-factor authentication as an additional security layer. Users should expect a password reset followed by a one-time code at each sign-in before access is restored.
