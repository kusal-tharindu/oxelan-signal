---
title: Fake game-cheat pages on Hugging Face and GitHub deliver an information stealer
date: 2026-12-01T13:41:46.836Z
format: news
summary: JFrog identified 3,501 Hugging Face Spaces linked to 1,559 GitHub
  repositories promoting supposed game cheats and bots, according to The Hacker
  News.
description: JFrog found 3,501 Hugging Face Spaces and 1,559 GitHub repositories
  promoting fake game cheats that lead to an information stealer.
tags:
  - malware
  - supply-chain
  - incident-response
impact: high
action: review
status: current
briefing:
  changed: According to The Hacker News, JFrog identified 3,501 Hugging Face
    Spaces linked to 1,559 GitHub repositories promoting supposed game cheats
    and bots, and GitHub had already taken down an earlier wave of about 500
    repositories, along with their accounts.
  why: The lures use ClickFix and a ZIP protected with the PIN 5852 to install a
    Go program that runs an information stealer in memory; the stealer is
    designed to collect browser passwords, cookies, and Roblox and Steam session
    data.
  action: Anyone who ran an installer or command should disconnect the machine,
    seek incident response help, and revoke sessions and change passwords and
    tokens from a clean device.
sources:
  - title: "The Hacker News: Hackers Flood Hugging Face and GitHub With 5,000+ Fake
      Game Cheat Malware Lures"
    url: https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html
---

According to The Hacker News, JFrog identified 3,501 Hugging Face Spaces linked to 1,559 GitHub repositories that promoted supposed game cheats, bots, and similar tools. The report describes fake game-cheat pages that steer users toward malware. The 1,559 repositories sit on 1,557 GitHub accounts registered in mid-November. On Hugging Face, 175 older accounts, most created in 2025, carry the Spaces, about 20 per account.

The accounts behind the repositories traded around 340,000 GitHub stars among themselves, about 200 per repository. The newest wave went up between Sunday evening and Monday morning, one new repository roughly every half minute for about 11 hours. The analyzed lure was a supposed Roblox tool called Peroxide Script GUI (graphical user interface). Its install command uses the ClickFix technique: visitors copy a command, press Win+R, paste it, and hit Enter, which passes the command to PowerShell to fetch and run remote code.

Visitors who skip the command get a ZIP protected with the PIN 5852 that holds an installer. That installer is a Go program that decodes a hidden native Windows executable and runs it in memory. The recovered payload is an information stealer not matched to any known family. It is designed to collect browser passwords, cookies, history, autofill data, and extension storage, as well as Roblox and Steam session data, clipboard text, and screenshots.

The stealer reads its current control server address from a smart contract, a small program stored on the Ethereum blockchain, through a legitimate public gateway, an approach called EtherHiding. The contract has been changed 14 times. On Friday, a transaction replaced the stored domain voltolse[.]com with tefhvibe[.]com. The stealer's command-and-control domain is buggergame[.]onl.

## What to do

Anyone who ran an installer or command should disconnect the machine, seek incident response help, and revoke sessions and change passwords and tokens from a clean device, the researchers advise. The network has been reported to both platforms, which are investigating. GitHub had already taken down an earlier wave of about 500 repositories, along with their accounts.

<!-- cspell:words voltolse tefhvibe buggergame -->
