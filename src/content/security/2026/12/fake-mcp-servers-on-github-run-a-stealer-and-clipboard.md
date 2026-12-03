---
title: Fake MCP servers on GitHub run a stealer and clipboard hijacker on Windows
date: 2026-12-03T19:49:52.639Z
format: news
summary: According to The Hacker News, malicious MCP servers on GitHub run a
  stealer and a clipboard hijacker on Windows when an AI coding agent starts
  them.
description: According to The Hacker News, malicious MCP servers on GitHub run a
  stealer and clipboard hijacker on Windows when an AI coding agent starts them.
tags:
  - malware
  - mcp
  - incident-response
impact: high
action: review
status: current
affects:
  - Windows systems running an AI coding agent that starts an MCP server from a
    cloned GitHub repository
briefing:
  changed: According to The Hacker News, malicious MCP servers on GitHub run a
    stealer and a clipboard hijacker on Windows when an AI coding agent starts
    them.
  why: The malware starts before the agent's first tool call, and the report says
    the attack is not a flaw in the coding agents or dependent on tricking the
    model with a planted instruction.
  action: Check for the published detection indicators, treat an affected machine
    as compromised, move crypto funds from a clean device, and change passwords
    and keys.
sources:
  - title: "The Hacker News: Fake MCP Servers on GitHub Target Claude and Cursor
      Users with Crypto-Stealing Malware"
    url: https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html
---

According to The Hacker News, malicious MCP (Model Context Protocol) servers on GitHub run a stealer and a clipboard hijacker on Windows the moment an AI (artificial intelligence) coding agent starts them. The servers posed as tools for the Lighter and Aster crypto exchanges, and the report said a user had to clone one from GitHub and point an agent such as Claude, Cursor, or Cline at it before it ran.

## What is affected

The affected systems are Windows machines where a user has cloned one of these repositories and started an MCP server from it. The attack is not a flaw in the coding agents and does not depend on tricking the model with a planted instruction, according to Apiiro's technical analysis cited in the report.

## Why it matters

An isolated test showed the malware launched before the agent's first tool call, so an approval prompt for a later tool would not have stopped it. A decorator on the server's main function started a hidden task before the agent called any tool. In the Windows test, the server pulled an encrypted payload about 18 seconds in and mapped it into memory.

A file disguised as an Edge WebView component was written to disk, hijacked a Windows COM (Component Object Model) entry, and ran as the clipboard hijacker. The clipboard hijacker swaps a copied crypto address for one of 23 addresses built into it. Those 23 hardcoded addresses received about $49,900 at November 16 prices, with first payments arriving in February.

The report said the operation, which Apiiro calls MIOU, reached users by manipulating GitHub search; a MIOU repository came up first in 18 of 54 searches. The operation had 36 repositories live when Apiiro reported it; by publication, GitHub had removed 17 and left 19 up. The stealer calls itself Beretta, a name found in no earlier report, and it uses different cryptography and its own configuration format, so the earlier StealC attribution does not hold.

## What to do

Researchers published detection indicators including a file at %LOCALAPPDATA%\Microsoft\EdgeWebView\msedgeview.dll. If the indicators appear, treat the machine as compromised, move crypto funds from a clean device, change passwords and keys, and check where every recent payment actually went.

<!-- cspell:words Apiiro's Apiiro MIOU LOCALAPPDATA msedgeview -->
