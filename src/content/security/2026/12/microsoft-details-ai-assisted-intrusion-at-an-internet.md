---
title: Microsoft details AI-assisted intrusion at an internet service provider
date: 2026-12-02T07:39:46.699Z
format: news
summary: According to The Hacker News, Microsoft disclosed a rapid intrusion at
  an internet service provider that placed PHP shells on three peer servers
  within 13 minutes and queried subscriber records minutes later.
description: Microsoft detailed an AI-assisted intrusion at an internet service
  provider that placed PHP shells on three peer servers in 13 minutes.
tags:
  - incident-response
  - ai-agents
impact: high
action: review
status: current
briefing:
  changed: According to The Hacker News, Microsoft disclosed a rapid, adaptive
    intrusion at an unspecified internet service provider involving the
    AI-native security testing platform CyberStrikeAI. The report said the
    operation placed PHP shells on three peer servers within 13 minutes.
  why: The Cybersecurity and Infrastructure Security Agency (CISA) stated that
    agentic offensive frameworks enable threat actors to operate at greater
    speed and scale. The reported operation queried subscriber records about
    seven minutes after the first recovered command.
  action: Microsoft recommends organizations contain suspicious application-origin
    shell activity promptly and rotate exposed credentials and tokens.
sources:
  - title: Threat actors use AI-assisted framework to target Linux systems |
      Microsoft Security Blog
    url: https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/
  - title: "The Hacker News: Microsoft Details AI-Assisted ISP Attack That
      Compromised Three Peer Servers in 13 Minutes"
    url: https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html
---

According to The Hacker News, Microsoft disclosed details of a rapid, adaptive intrusion at an unspecified internet service provider (ISP) involving the artificial intelligence (AI)-native security testing platform CyberStrikeAI. The report said the operation placed PHP (a server-side scripting language) shells on three peer servers within 13 minutes and repeatedly adjusted credentials, tools, and routes after failures. It also said the operation queried subscriber records containing telephone numbers, account identifiers, names, addresses, connection locations, and network identifiers about seven minutes after the first recovered command.

Compromised hosts communicated with the Internet Protocol (IP) address 2.26.80[.]51, and the web interface at that address and its associated domain internet-money[.]xyz served a CyberStrikeAI console. The threat actor replaced that console on the same infrastructure with a modified version of ARTEX rebranded as Hounded, according to the report.

The reported timeline compresses the time available for containment. Microsoft assessed that AI capabilities assisted specific portions of the operation but found no evidence it was completely autonomous, the report said. Microsoft said it observed seven additional intrusions that share task-ID naming and shell command patterns, and it could not link them to a known AI console or shared infrastructure. The report said those additional intrusions targeted a government entity, a retail organization, a telecommunication services provider, a payment provider, a national rail transport provider, a business school, a university, and a shared hosting provider.

ThreatBook, which acquired the open-source CyberStrikeAI platform toward the end of September 2026, said it is immediately discontinuing the tool following its abuse by threat actors, according to the report. The Cybersecurity and Infrastructure Security Agency (CISA) stated that agentic offensive frameworks enable threat actors to operate at greater speed and scale, the report said.

## What to do

Microsoft recommends organizations contain suspicious application-origin shell activity promptly and rotate exposed credentials and tokens. It also recommends reviewing downstream databases, identity systems, and altered application state. The Federal Bureau of Investigation (FBI) launched a 90-day defense and resilience campaign called Countershift to help organizations defend against faster, AI-driven cyber attacks, according to the report.

<!-- cspell:words ARTEX rebranded Countershift -->
