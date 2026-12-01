---
title: React2Keys campaign steals credentials from 400 organizations
date: 2026-11-30T12:44:42.034Z
format: news
summary: According to BleepingComputer, the React2Keys campaign stole more than
  50,000 credentials from at least 19,000 hosts at 400 organizations and
  exploited the React2Shell flaw.
description: React2Keys stole more than 50,000 credentials from at least 19,000
  hosts at 400 organizations by exploiting the React2Shell flaw.
tags:
  - cve
  - incident-response
  - nextjs
action: review
status: current
affects:
  - React Server Components
  - servers hosting Next.js applications
briefing:
  changed: According to BleepingComputer, the React2Keys campaign stole more than
    50,000 credentials from at least 19,000 hosts at 400 organizations and
    exploited the React2Shell (CVE-2025-55182) flaw.
  why: Stolen credentials and planted SSH access can remain usable after the flaw
    is patched, so revoking secrets and removing keys is a separate task from
    upgrading.
  action: Patch affected systems, rotate exposed credentials, audit cloud identity
    and AI-platform usage, and check for unauthorized SSH keys, as CloudSEK
    recommends.
sources:
  - title: "BleepingComputer: AI-powered React2Keys campaign steals secrets from 400
      organizations"
    url: https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/
---

According to BleepingComputer, the React2Keys campaign stole more than 50,000 credentials from at least 19,000 hosts at 400 organizations. The report says the campaign exploited React2Shell (CVE-2025-55182), a critical remote code execution (RCE) vulnerability.

## What is affected

React2Shell is a critical flaw in React Server Components that lets remote attackers run code on vulnerable servers, including those hosting Next.js applications, without authenticating. Researchers at CloudSEK uncovered the campaign after gaining access to the attacker's infrastructure and mapping its full activity, according to the report. CloudSEK identified a ten-day campaign running from November 9 to 19, during which attackers stole cloud credentials, AI service tokens, API keys, and database access credentials.

## How the campaign worked

The attacker polled six public Certificate Transparency logs every three minutes, so a new TLS (Transport Layer Security) certificate could become a scan target within minutes of deployment, according to the report. The scanner flagged roughly 3% of the unique domains it checked as likely running Next.js. CloudSEK recovered a 1.9-million-line exfiltration log and a toolkit comprising over 900,000 files, and found that stolen cloud credentials were used to expand the scanning.

OpenRouter was used to test stolen API keys against four Claude models, and Gemini was used to verify stolen Google API keys, the report says. Stolen Claude Code OAuth (Open Authorization) tokens were used to run AI requests billed to victims, the researchers said.

## Why it matters

Revoking access is a separate job from patching. Stolen credentials and planted SSH (Secure Shell) access can remain usable after the flaw is patched, so exposed secrets must be revoked and SSH keys removed from compromised environments.

## What to do

CloudSEK recommends that companies patch affected systems, rotate exposed credentials, audit cloud identity and AI-platform usage, and check for unauthorized SSH keys, according to the report. The cited sources do not list fixed React Server Components versions, so check the vendor advisory for the release that addresses CVE-2025-55182.
