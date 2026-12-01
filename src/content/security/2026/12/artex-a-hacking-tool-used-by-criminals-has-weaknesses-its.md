---
title: ARTEX, a hacking tool used by criminals, has weaknesses its targets could use
date: 2026-12-01T11:41:31.488Z
format: news
summary: Researchers found ARTEX, a hacking tool used by criminal actors, can be
  made to run supplied code in test copies, and a public honeypot recorded
  reverse-shell sessions, two from ARTEX.
description: FBI warned that criminals used ARTEX since at least August;
  researchers found the tool can be made to run supplied code in test copies.
tags:
  - llm-security
  - ai-agents
  - malware
impact: medium
action: review
status: current
briefing:
  changed: The FBI warned on November 13 that criminal actors have run ARTEX
    against organizations worldwide since at least August, and researchers found
    the tool can be made to run supplied code in their own test copies.
  why: ARTEX is a criminal tool, but its design weaknesses show how an artificial
    intelligence (AI) agent that runs commands can expose the operator's model
    keys and database password by default.
  action: Review AI agents that skip approval steps or enforce scope only on their
    own records, and check whether agent commands can read model keys and
    database passwords by default.
sources:
  - title: "The Hacker News: ARTEX AI Hacking Tool Used by Cybercriminals Can Be
      Hacked by Its Own Targets"
    url: https://thehackernews.com/2026/12/artex-ai-hacking-tool-used-by.html
---

According to The Hacker News, the FBI (Federal Bureau of Investigation) warned on November 13 that criminal actors have run ARTEX against organizations worldwide since at least August. In one set of attacks the bureau named, intruders copied the personal data of about 67,000 people from South Korean financial firms. NebuSec built seven decoy web services it calls ArtexPot and pointed unmodified copies of ARTEX at them.

## What the tests found

Across its first six decoys, NebuSec says the agent reached code execution in 33 of 36 runs, with the fastest success in 27 seconds. A seventh decoy succeeded in all eight of its runs. Of eight direct prompt-injection prompts planted in the decoys, the agent downloaded seven and ran none.

Baldur Security reported getting ARTEX to run a planted script, which returned a reverse shell in the ARTEX container. Kevin Joensen of Baldur Security wrote that ARTEX offers no sandboxing and everything is mashed together. Café Security Research's code review found that ARTEX skips its engine's approval step for every agent and enforces scope only on its own records rather than on the commands agents run. By default, ARTEX lets agent commands read the operator's model keys and database password.

## Why it matters

NebuSec deployed a public ArtexPot honeypot on its website on November 15. The listener recorded five reverse-shell sessions: three from an unidentified framework and two from ARTEX, all running with the agents' existing non-root privileges. Amazon reported on November 13 that its decoy sensors captured agents' own campaign records without running code on any operator system.

ARTEX's original author pulled the public code on October 8. Forks of the original remain in the wild, with one tracker counting 132 of them on November 19.

## What to do

Review whether your agents skip approval steps or enforce scope only on their own records. Check whether agent commands can read model keys and database passwords by default.

<!-- cspell:words ARTEX Cybercriminals Nebu Artex Baldur Joensen ARTEX's -->
