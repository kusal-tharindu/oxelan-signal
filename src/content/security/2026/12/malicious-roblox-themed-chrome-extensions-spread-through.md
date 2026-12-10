---
title: Malicious Roblox-themed Chrome extensions spread through 820 YouTube videos
date: 2026-12-10T10:46:04.167Z
format: news
summary: A campaign promoted malicious Chrome extensions through 820 YouTube
  videos across 253 channels, delivering information-stealing malware to Roblox
  users.
description: A campaign used 820 YouTube videos across 253 channels to push
  Chrome extensions that delivered information-stealing malware.
tags:
  - malware
  - phishing
impact: high
action: review
status: current
briefing:
  changed: According to BleepingComputer, a campaign targeting Roblox users
    promoted malicious Chrome extensions through 820 videos on 253 channels,
    which accumulated at least 3 million views.
  why: The extensions target session cookies, email, messaging, social media and
    AI service accounts, and some can capture passwords, card details and wallet
    recovery phrases entered on forms.
  action: Avoid software linked in YouTube comments and video descriptions,
    install Chrome extensions only from the Chrome Web Store, and avoid
    unofficial game tools, cracks, hacks and add-ons.
sources:
  - title: "BleepingComputer: Hackers use 820 YouTube videos to spread Roblox-themed
      malware"
    url: https://www.bleepingcomputer.com/news/security/hackers-use-820-youtube-videos-to-spread-roblox-themed-malware/
---

According to BleepingComputer, a campaign targeting Roblox users promoted malicious Chrome extensions through hundreds of YouTube videos, leading viewers to download extensions that delivered information-stealing malware. The report says the malware was distributed through 820 videos posted across 253 channels, which collectively accumulated at least 3 million views. The videos advertised tools for running multiple Roblox accounts, adding shaders, or copying games and character clothing to trick players into installing the Chrome extension.

Links to the distribution sites appeared in video descriptions or pinned comments, and operators updated the links when the domains were flagged as malicious. Users who landed on the sites were instructed to enable Developer mode and install the Chrome extension from outside the Chrome Web Store. The report also said that about a third of the channels used in the campaign had been compromised and featured content unrelated to gaming, according to Check Point researchers. The report lists eight malicious extensions hosted on Roblox-themed domains, including Multi Roblox Account 1.0.0, Multi Roblox Manager 2.4.8, OMNIRBX 3.1.0, BloxShade 1.0.0, Rbxnity 2.5.0, and RoMulti.

## Why it matters

The extensions target session cookies, email accounts, messaging data, social media accounts and artificial intelligence (AI) service accounts, and can capture data entered on website forms. Among the service types targeted are email, social media, messaging and AI, including ChatGPT, Claude and Gemini. Some extensions could capture passwords, payment card details and cryptocurrency wallet recovery phrases entered on website forms. All 62 samples that Check Point researchers analyzed contained code for exfiltrating cookies, and 14 of them focused only on Roblox cookies.

Some extensions could execute commands on the victim's browser issued directly from the command-and-control server and return results to the attacker. A Windows launcher variant delivered through the 'Multi Roblox Manager' extension uses the ClickFix tactic to trick the user into executing a command that installs an additional component. The same launcher may also download infostealer malware from rbxroblox[.]net, which targets browser data, takes screenshots and replaces cryptocurrency addresses copied to the clipboard. Check Point also found signs of AI use in the campaign, such as an 'AGENTS.md' file bundled with one extension that contained instructions for an AI coding agent.

## What to do

Avoid downloading software from sites linked in YouTube comments and video descriptions. Install Chrome extensions only from the Chrome Web Store. Avoid unofficial game tools, cracks, hacks and add-ons.

<!-- cspell:words OMNIRBX Blox Rbxnity exfiltrating rbxroblox -->
